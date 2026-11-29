# TypeScript Cloudflare Workers — Implementation Plan

## Overview

This document defines the architecture, module structure, API surface, and implementation roadmap for the **server-side orchestration layer** running on Cloudflare Workers. This is a lightweight control plane — the heavy sync algorithm lives in the Rust client. The Workers handle lock management, presigned URL generation, WebSocket relay, and sync cursor storage.

---

## 1. Architecture

```
cloudflare-workers/
├── wrangler.toml               # Cloudflare Workers config
├── package.json
├── tsconfig.json
├── src/
│   ├── index.ts                # Worker entry point
│   ├── routes/
│   │   ├── sync.ts             # REST API routes for sync
│   │   ├── locks.ts            # Lock management routes
│   │   ├── files.ts            # File metadata routes
│   │   └── health.ts           # Health check
│   ├── services/
│   │   ├── syncService.ts      # Core sync orchestration
│   │   ├── lockService.ts      # Distributed lock management
│   │   ├── fileService.ts      # File metadata CRUD
│   │   ├── s3Service.ts        # Presigned URL generation
│   │   └── websocketService.ts # WebSocket/SSE management
│   ├── models/
│   │   ├── FileEntry.ts        # File metadata model
│   │   ├── Lock.ts             # Lock model
│   │   ├── SyncCursor.ts       # Sync cursor model
│   │   └── Client.ts           # Connected client model
│   ├── database/
│   │   ├── schema.ts           # D1 schema definitions
│   │   └── migrations/         # D1 migrations
│   ├── middleware/
│   │   ├── auth.ts             # API key / JWT validation
│   │   ├── rateLimit.ts        # Rate limiting
│   │   └── cors.ts             # CORS handling
│   └── types/
│       └── index.ts            # Shared TypeScript types
├── tests/
│   ├── unit/
│   └── integration/
└── scripts/
    └── deploy.ts               # Deployment helpers
```

---

## 2. Technology Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Runtime** | Cloudflare Workers | Native, edge-deployed, global |
| **Language** | TypeScript | Same language for mobile if needed later |
| **Database** | Cloudflare D1 | SQLite-compatible, serverless, edge-replicated |
| **Storage** | R2 (S3-compatible) | Object storage for file content |
| **WebSockets** | Cloudflare Durable Objects + WebSocket API | Stateful connections, broadcast capability |
| **Cache** | Cloudflare KV | Short-lived presigned URL metadata, cursor cache |
| **HTTP Framework** | Hono | Lightweight, fast, Workers-native |
| **Validation** | Zod | Runtime schema validation |

---

## 3. Database Schema (D1)

### 3.1 Files Table

```sql
CREATE TABLE files (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    path TEXT NOT NULL UNIQUE,
    hash TEXT NOT NULL,                   -- Blake3 hash
    size INTEGER NOT NULL,
    etag TEXT NOT NULL,                   -- R2 ETag
    content_type TEXT,
    modified_at INTEGER NOT NULL,         -- Unix timestamp (seconds)
    created_at INTEGER NOT NULL,
    deleted INTEGER DEFAULT 0,            -- Soft delete flag
    deleted_at INTEGER,
    sync_cursor INTEGER,                  -- Monotonic sync cursor
    metadata TEXT                           -- JSON blob for extensibility
);

CREATE INDEX idx_files_cursor ON files(sync_cursor);
CREATE INDEX idx_files_deleted ON files(deleted);
CREATE INDEX idx_files_path ON files(path);
```

### 3.2 Locks Table

```sql
CREATE TABLE locks (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    file_path TEXT NOT NULL UNIQUE,
    client_id TEXT NOT NULL,
    lock_token TEXT NOT NULL UNIQUE,
    acquired_at INTEGER NOT NULL,
    expires_at INTEGER NOT NULL,          -- TTL in seconds
    refreshed_at INTEGER,
    FOREIGN KEY (file_path) REFERENCES files(path)
);

CREATE INDEX idx_locks_expires ON locks(expires_at);
CREATE INDEX idx_locks_client ON locks(client_id);
```

### 3.3 Sync Cursors Table

```sql
CREATE TABLE sync_cursors (
    id INTEGER PRIMARY KEY,
    client_id TEXT NOT NULL,
    last_cursor INTEGER DEFAULT 0,
    updated_at INTEGER NOT NULL
);

CREATE INDEX idx_cursors_client ON sync_cursors(client_id);
```

### 3.4 Clients Table (for WebSocket sessions)

```sql
CREATE TABLE clients (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    client_id TEXT NOT NULL UNIQUE,
    durable_object_id TEXT,               -- DO ID for WebSocket routing
    connected_at INTEGER NOT NULL,
    last_seen_at INTEGER NOT NULL,
    subscription_paths TEXT               -- JSON array of paths
);

CREATE INDEX idx_clients_durable ON clients(durable_object_id);
```

---

## 4. Core Data Models

### 4.1 FileEntry

```typescript
interface FileEntry {
  id: number;
  path: string;
  hash: string;
  size: number;
  etag: string;
  contentType: string;
  modifiedAt: number;           // Unix timestamp (seconds)
  createdAt: number;
  deleted: boolean;
  deletedAt?: number;
  syncCursor: number;
  metadata?: Record<string, unknown>;
}

// For API responses
interface FileEntryResponse {
  path: string;
  hash: string;
  size: number;
  modifiedAt: number;
  etag: string;
  deleted: boolean;
}
```

### 4.2 Lock

```typescript
interface Lock {
  id: number;
  filePath: string;
  clientId: string;
  lockToken: string;
  acquiredAt: number;
  expiresAt: number;
  refreshedAt?: number;
}

// For API responses
interface LockResponse {
  filePath: string;
  clientId: string;
  lockToken: string;
  acquiredAt: number;
  expiresAt: number;
}
```

### 4.3 SyncCursor

```typescript
interface SyncCursor {
  clientId: string;
  lastCursor: number;
  updatedAt: number;
}
```

### 4.4 Client (WebSocket)

```typescript
interface Client {
  id: number;
  clientId: string;
  durableObjectId?: string;
  connectedAt: number;
  lastSeenAt: number;
  subscriptionPaths: string[];
}
```

### 4.5 PresignedUrl

```typescript
interface PresignedUrlRequest {
  path: string;
  hash: string;
  size: number;
  contentType: string;
  operation: 'upload' | 'download';
}

interface PresignedUrlResponse {
  url: string;
  fields?: Record<string, string>;    // For multipart POST
  expiresAt: number;
  path: string;
}
```

---

## 5. API Surface

### 5.1 REST API Routes

Base path: `/api/v1`

#### Sync Manifest

```typescript
// GET /api/v1/sync/manifest?cursor={number}&limit={number}
interface GetManifestRequest {
  cursor?: number;            // Last seen sync cursor
  limit?: number;             // Default: 100, Max: 1000
}

interface GetManifestResponse {
  files: FileEntryResponse[];
  nextCursor: number | null;
  hasMore: boolean;
}
```

**Behavior:**
- Returns files where `sync_cursor > request.cursor`
- Ordered by `sync_cursor` ascending
- Includes soft-deleted files (`deleted: true`) so clients know to delete locally

#### Upload URL

```typescript
// POST /api/v1/sync/upload-url
interface UploadUrlRequest {
  path: string;
  hash: string;
  size: number;
  contentType: string;
}

interface UploadUrlResponse {
  presignedUrl: PresignedUrlResponse;
  fileId: number;            // Reference for completion notification
}
```

**Behavior:**
- Validates file doesn't exceed size limits
- Checks if file is locked by requesting client (or if no lock exists, implicit lock)
- Generates R2 presigned PUT URL
- Stores pending upload in KV with TTL (for idempotency)

#### Download URL

```typescript
// GET /api/v1/sync/download-url?path={string}
interface DownloadUrlResponse {
  presignedUrl: PresignedUrlResponse;
  file: FileEntryResponse;
}
```

**Behavior:**
- Looks up file in D1
- Generates R2 presigned GET URL
- Returns metadata alongside URL

#### Upload Complete

```typescript
// POST /api/v1/sync/complete
interface UploadCompleteRequest {
  path: string;
  hash: string;
  size: number;
  etag: string;               // Returned by R2 after upload
}

interface UploadCompleteResponse {
  success: boolean;
  file: FileEntryResponse;
}
```

**Behavior:**
- Verifies file exists in R2 (HEAD request to validate etag)
- Updates/inserts `files` table with new metadata
- Assigns new `sync_cursor` (auto-increment or timestamp)
- Broadcasts `FileChanged` event to subscribed clients via WebSocket
- Releases lock if held by this client

#### Delete File

```typescript
// POST /api/v1/sync/delete
interface DeleteFileRequest {
  path: string;
  clientId: string;
}

interface DeleteFileResponse {
  success: boolean;
  file: FileEntryResponse;
}
```

**Behavior:**
- Soft delete: set `deleted = 1`, `deleted_at = now()`
- Update `sync_cursor` for change propagation
- Broadcast `FileDeleted` to subscribers
- Release lock

#### Get File Metadata

```typescript
// GET /api/v1/sync/file/{path}
interface GetFileResponse {
  file: FileEntryResponse | null;
}
```

#### Real-Time Mode Request

```typescript
// POST /api/v1/sync/realtime
interface RealtimeRequest {
  paths: string[];            // Specific paths or ["*"] for all
  durationSeconds: number;    // How long to stay in real-time mode
}

interface RealtimeResponse {
  accepted: boolean;
  websocketUrl: string;       // WSS endpoint for this session
  sessionToken: string;
  expiresAt: number;
}
```

**Behavior:**
- Creates a WebSocket session token
- Returns Durable Object WebSocket URL
- Client connects to WebSocket for real-time push notifications

---

### 5.2 Lock Management Routes

#### Acquire Lock

```typescript
// POST /api/v1/locks/acquire
interface AcquireLockRequest {
  filePath: string;
  clientId: string;
  durationSeconds: number;    // Default: 30
}

interface AcquireLockResponse {
  success: boolean;
  lock?: LockResponse;
  error?: {
    code: 'ALREADY_LOCKED' | 'FILE_NOT_FOUND' | 'INVALID_DURATION';
    message: string;
    lockedBy?: string;
    expiresAt?: number;
  };
}
```

**Behavior:**
- Checks if file is already locked and not expired
- If free: inserts into `locks` table, returns token
- If locked by same client: extends lock (idempotent)
- If locked by other client: returns error with owner info

#### Release Lock

```typescript
// POST /api/v1/locks/release
interface ReleaseLockRequest {
  filePath: string;
  lockToken: string;
}

interface ReleaseLockResponse {
  success: boolean;
  released: boolean;
}
```

**Behavior:**
- Validates token matches the lock
- Deletes from `locks` table
- Broadcasts `LockReleased` to waiting clients via WebSocket

#### Refresh Lock

```typescript
// POST /api/v1/locks/refresh
interface RefreshLockRequest {
  filePath: string;
  lockToken: string;
  additionalSeconds: number;
}

interface RefreshLockResponse {
  success: boolean;
  newExpiresAt: number;
}
```

**Behavior:**
- Updates `expires_at` and `refreshed_at`
- Validates token is still valid (not expired)

#### Get Lock Status

```typescript
// GET /api/v1/locks/{filePath}
interface GetLockResponse {
  locked: boolean;
  lock?: LockResponse;
}
```

#### Cleanup Expired Locks

```typescript
// POST /api/v1/locks/cleanup
// Admin/internal endpoint
// Returns: { cleaned: number }
```

**Behavior:**
- Cron-triggered or manually invoked
- Deletes locks where `expires_at < now()`
- Broadcasts `LockReleased` for each cleaned lock

---

### 5.3 WebSocket API

**Connection:** Clients connect to a Cloudflare Durable Object WebSocket endpoint.

#### Client → Server Messages

```typescript
interface WsMessage {
  type: 'subscribe' | 'unsubscribe' | 'heartbeat' | 'lock_heartbeat' | 'status';
}

interface SubscribeMessage extends WsMessage {
  type: 'subscribe';
  paths: string[];              // ["*"] for all, or specific paths
  clientId: string;
}

interface UnsubscribeMessage extends WsMessage {
  type: 'unsubscribe';
  paths: string[];
  clientId: string;
}

interface HeartbeatMessage extends WsMessage {
  type: 'heartbeat';
  clientId: string;
  timestamp: number;
}

interface LockHeartbeatMessage extends WsMessage {
  type: 'lock_heartbeat';
  lockToken: string;
  filePath: string;
}

interface StatusMessage extends WsMessage {
  type: 'status';
  clientId: string;
  status: 'idle' | 'syncing' | 'realtime' | 'offline';
}
```

#### Server → Client Messages

```typescript
interface WsServerMessage {
  type: string;
  timestamp: number;
}

interface RealtimeRequestMessage extends WsServerMessage {
  type: 'realtime_request';
  paths: string[];
  requestedBy: string;          // Server or another client
}

interface FileChangedMessage extends WsServerMessage {
  type: 'file_changed';
  path: string;
  hash: string;
  size: number;
  modifiedAt: number;
  etag: string;
}

interface FileDeletedMessage extends WsServerMessage {
  type: 'file_deleted';
  path: string;
  deletedAt: number;
}

interface LockReleasedMessage extends WsServerMessage {
  type: 'lock_released';
  path: string;
  clientId: string;
  lockToken: string;
}

interface LockAcquiredMessage extends WsServerMessage {
  type: 'lock_acquired';
  path: string;
  clientId: string;
}

interface SyncBatchMessage extends WsServerMessage {
  type: 'sync_batch';
  files: FileEntryResponse[];
  cursor: number;
}

interface ErrorMessage extends WsServerMessage {
  type: 'error';
  message: string;
  code: string;
}

interface HeartbeatAckMessage extends WsServerMessage {
  type: 'heartbeat_ack';
}
```

**WebSocket Session Management (Durable Object):**

```typescript
class SyncWebSocket implements DurableObject {
  private clients: Map<WebSocket, ClientInfo>;
  private state: DurableObjectState;

  async fetch(request: Request): Promise<Response> {
    // Handle WebSocket upgrade
    const [client, server] = Object.getOwnPropertyNames(new WebSocketPair()) as unknown as [WebSocket, WebSocket];
    // ... manage connections
  }

  async broadcast(message: WsServerMessage, filter?: (client: ClientInfo) => boolean): Promise<void>;
  async handleSubscribe(ws: WebSocket, paths: string[]): Promise<void>;
  async handleUnsubscribe(ws: WebSocket, paths: string[]): Promise<void>;
  async cleanupStaleClients(): Promise<void>;
}
```

---

## 6. Services Breakdown

### 6.1 SyncService

```typescript
class SyncService {
  constructor(
    private db: D1Database,
    private r2: R2Bucket,
    private kv: KVNamespace,
    private wsService: WebSocketService
  ) {}

  async getManifest(cursor?: number, limit?: number): Promise<GetManifestResponse>;
  async getFile(path: string): Promise<FileEntry | null>;
  async registerUpload(req: UploadUrlRequest, clientId: string): Promise<UploadUrlResponse>;
  async completeUpload(req: UploadCompleteRequest): Promise<UploadCompleteResponse>;
  async deleteFile(path: string, clientId: string): Promise<DeleteFileResponse>;
  async generatePresignedUrl(req: PresignedUrlRequest): Promise<PresignedUrlResponse>;
  async getNextCursor(): Promise<number>;
  async broadcastChange(file: FileEntry): Promise<void>;
}
```

### 6.2 LockService

```typescript
class LockService {
  constructor(
    private db: D1Database,
    private wsService: WebSocketService
  ) {}

  async acquireLock(req: AcquireLockRequest): Promise<AcquireLockResponse>;
  async releaseLock(filePath: string, lockToken: string): Promise<ReleaseLockResponse>;
  async refreshLock(filePath: string, lockToken: string, additionalSeconds: number): Promise<RefreshLockResponse>;
  async getLock(filePath: string): Promise<Lock | null>;
  async cleanupExpiredLocks(): Promise<number>;
  async isLocked(filePath: string): Promise<boolean>;
  async isLockedByClient(filePath: string, clientId: string): Promise<boolean>;
}
```

### 6.3 S3Service (R2)

```typescript
class S3Service {
  constructor(private r2: R2Bucket, private config: R2Config) {}

  async generatePresignedUploadUrl(
    path: string,
    hash: string,
    size: number,
    contentType: string,
    expiresInSeconds: number
  ): Promise<PresignedUrlResponse>;

  async generatePresignedDownloadUrl(
    path: string,
    expiresInSeconds: number
  ): Promise<PresignedUrlResponse>;

  async headObject(path: string): Promise<R2Object | null>;
  async objectExists(path: string): Promise<boolean>;
  async deleteObject(path: string): Promise<void>;
}
```

**Presigned URL Generation:**
- Use AWS Signature V4 (R2 is S3-compatible)
- Generate on-the-fly in the Worker (no server round-trip)
- Cache metadata in KV for quick lookups
- URL TTL: 15 minutes for uploads, 5 minutes for downloads

### 6.4 WebSocketService

```typescript
class WebSocketService {
  constructor(private durableObjectNamespace: DurableObjectNamespace) {}

  async getOrCreateSession(clientId: string): Promise<DurableObjectStub>;
  async broadcast(message: WsServerMessage, targetPaths?: string[]): Promise<void>;
  async sendToClient(clientId: string, message: WsServerMessage): Promise<void>;
  async registerClient(clientId: string, durableObjectId: string): Promise<void>;
  async unregisterClient(clientId: string): Promise<void>;
}
```

**Durable Object Strategy:**
- One Durable Object per "sync space" (e.g., per user/project)
- DO maintains WebSocket connections for all clients in that space
- DO persists subscription state in-memory (and in DO storage for recovery)
- Broadcasts are efficient: single DO loop over all connected sockets

---

## 7. Middleware

### 7.1 Authentication

```typescript
// middleware/auth.ts
interface AuthContext {
  apiKey: string;
  clientId: string;
  userId?: string;
}

async function authMiddleware(c: Context, next: Next): Promise<Response | void> {
  const apiKey = c.req.header('X-API-Key');
  const clientId = c.req.header('X-Client-ID');

  if (!apiKey || !clientId) {
    return c.json({ error: 'Missing API key or Client ID' }, 401);
  }

  // Validate API key against D1 or KV
  const valid = await validateApiKey(apiKey);
  if (!valid) {
    return c.json({ error: 'Invalid API key' }, 401);
  }

  c.set('auth', { apiKey, clientId });
  await next();
}
```

### 7.2 Rate Limiting

```typescript
// middleware/rateLimit.ts
async function rateLimitMiddleware(c: Context, next: Next): Promise<Response | void> {
  const clientId = c.get('auth')?.clientId;
  const key = `rate_limit:${clientId}:${c.req.path}`;

  // Simple KV-based rate limit
  const current = await c.env.KV.get(key);
  if (current && parseInt(current) > RATE_LIMIT) {
    return c.json({ error: 'Rate limit exceeded' }, 429);
  }

  await next();
}
```

### 7.3 CORS

```typescript
// middleware/cors.ts
// Allow any origin (clients are desktop apps)
// Restrict to specific origins in production
app.use('*', cors({
  origin: '*',
  allowMethods: ['GET', 'POST', 'PUT', 'DELETE', 'OPTIONS'],
  allowHeaders: ['Content-Type', 'X-API-Key', 'X-Client-ID'],
}));
```

---

## 8. Implementation Roadmap

### Phase 1: Foundation (Week 1)
- [ ] Set up Workers project (`wrangler init`, TypeScript, Hono)
- [ ] Create D1 database and run initial migrations
- [ ] Set up R2 bucket and test S3-compatible API
- [ ] Implement basic middleware (auth, CORS)
- [ ] Health check endpoint

### Phase 2: File Metadata API (Week 2)
- [ ] Implement `FileEntry` model and D1 queries
- [ ] `GET /api/v1/sync/manifest` (with cursor pagination)
- [ ] `GET /api/v1/sync/file/{path}`
- [ ] `POST /api/v1/sync/complete`
- [ ] `POST /api/v1/sync/delete`
- [ ] Implement sync cursor generation

### Phase 3: Presigned URLs & Upload Flow (Week 3)
- [ ] Implement `S3Service` (R2 presigned URL generation)
- [ ] `POST /api/v1/sync/upload-url`
- [ ] `GET /api/v1/sync/download-url`
- [ ] Verify upload completion (HEAD to R2)
- [ ] Update file metadata on successful upload

### Phase 4: Lock Management (Week 4)
- [ ] Implement `Lock` model and D1 queries
- [ ] `POST /api/v1/locks/acquire`
- [ ] `POST /api/v1/locks/release`
- [ ] `POST /api/v1/locks/refresh`
- [ ] `GET /api/v1/locks/{filePath}`
- [ ] Expired lock cleanup (cron trigger)
- [ ] Lock validation in upload/delete endpoints

### Phase 5: WebSocket & Real-Time (Week 5)
- [ ] Create Durable Object for WebSocket management
- [ ] Implement WebSocket upgrade endpoint
- [ ] Client subscription management
- [ ] Broadcast `FileChanged`, `FileDeleted`, `LockReleased` events
- [ ] Heartbeat handling
- [ ] `POST /api/v1/sync/realtime` endpoint

### Phase 6: Testing & Polish (Week 6)
- [ ] Unit tests for all services (Vitest + Miniflare)
- [ ] Integration tests with mock R2/D1
- [ ] Rate limiting implementation
- [ ] Error handling and logging
- [ ] Deployment scripts and CI/CD

---

## 9. Key Dependencies

```json
{
  "dependencies": {
    "hono": "^4.x",                    // HTTP framework
    "zod": "^3.x",                     // Schema validation
    "@aws-sdk/s3-request-presigner": "^3.x",  // S3 presigned URLs
    "@aws-sdk/client-s3": "^3.x"       // R2/S3 client (for verification)
  },
  "devDependencies": {
    "typescript": "^5.x",
    "wrangler": "^3.x",                // Cloudflare CLI
    "vitest": "^1.x",                  // Testing
    "miniflare": "^3.x",               // Local Workers testing
    "@cloudflare/workers-types": "^4.x" // Type definitions
  }
}
```

---

## 10. Configuration

### wrangler.toml

```toml
name = "file-sync-workers"
main = "src/index.ts"
compatibility_date = "2024-05-01"

# D1 Database
[[d1_databases]]
binding = "DB"
database_name = "file_sync_db"
database_id = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"

# R2 Bucket (S3-compatible storage)
[[r2_buckets]]
binding = "STORAGE"
bucket_name = "file-sync-storage"

# KV Namespace (for caching)
[[kv_namespaces]]
binding = "CACHE"
id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"

# Durable Objects (WebSocket sessions)
[[durable_objects.bindings]]
name = "SYNC_WEBSOCKET"
class_name = "SyncWebSocket"

[[migrations]]
tag = "v1"
new_classes = ["SyncWebSocket"]

# Cron trigger for lock cleanup
[triggers]
crons = ["*/5 * * * *"]
```

### Environment Variables

```bash
# .dev.vars (local) / Cloudflare Dashboard (production)
API_KEY_SECRET=your-secret-for-validating-api-keys
R2_ACCESS_KEY_ID=xxx
R2_SECRET_ACCESS_KEY=xxx
R2_ENDPOINT=https://<account-id>.r2.cloudflarestorage.com
R2_BUCKET=file-sync-storage
```

---

## 11. Security Considerations

- **API Keys:** Stored hashed in D1; validate on every request
- **Presigned URLs:** Short TTL (5-15 min), scope to specific object keys
- **Path Sanitization:** Normalize paths, prevent directory traversal (`../`)
- **File Size Limits:** Enforce max upload size (e.g., 100MB per file, 1GB total)
- **Rate Limiting:** Per-client limits on uploads, lock requests
- **CORS:** Allow any origin for desktop clients, restrict in production if needed
- **Durable Object Isolation:** One DO per sync space to prevent cross-tenant broadcast
- **Lock TTL:** Short expiration (30s default) with heartbeat to prevent deadlocks

---

## 12. Testing Strategy

- **Unit Tests:** Vitest + Miniflare for local Worker simulation
- **Integration Tests:** Full upload/download flow with local R2 emulator
- **WebSocket Tests:** Mock WebSocket clients, verify broadcast behavior
- **Load Tests:** Multiple concurrent clients, verify lock correctness
- **E2E Tests:** Rust client ↔ Workers ↔ R2 full round-trip

---

## 13. Deployment

### Manual

```bash
# Development
wrangler dev

# Deploy
wrangler deploy

# D1 migrations
wrangler d1 migrations apply file_sync_db
```

### CI/CD (GitHub Actions)

```yaml
name: Deploy Workers
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run test
      - run: npm run deploy
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CF_API_TOKEN }}
```

---

## 14. Monitoring & Debugging

- **Cloudflare Analytics:** Built-in request metrics, error rates
- **Structured Logging:** JSON logs with correlation IDs (client_id, sync_id)
- **Logpush:** Export logs to external system for long-term analysis
- **Health Endpoint:** `/health` for load balancer / monitoring checks
- **Debug Mode:** Set header `X-Debug: true` for verbose response headers

---

*Document Version: 1.0*
*Last Updated: 2026-05-01*
