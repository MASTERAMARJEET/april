# TypeScript Sync Daemon — Implementation Plan

## Overview

This document defines the architecture, module structure, API surface, and implementation roadmap for a **TypeScript Sync Engine Daemon** that runs on the client side (desktop via Node.js/Electron, potentially mobile via React Native or Capacitor). It is functionally equivalent to the Rust daemon but implemented in TypeScript for environments where Rust deployment is impractical or where a single-language stack is preferred.

This daemon communicates with the **File Server** (see `file_server.md`) via HTTP REST + WebSocket.

---

## 1. Architecture

```
ts-daemon/
├── package.json
├── tsconfig.json
├── src/
│   ├── index.ts                # Daemon entry point / library export
│   ├── daemon.ts               # Main daemon orchestrator
│   ├── config.ts               # Configuration types and loading
│   ├── state/
│   │   ├── StateManager.ts     # SQLite state database
│   │   └── schema.sql          # Database schema
│   ├── watcher/
│   │   ├── FileWatcher.ts      # Filesystem monitoring (chokidar)
│   │   └── Debouncer.ts        # Event debouncing
│   ├── sync/
│   │   ├── SyncEngine.ts       # Core sync algorithm
│   │   ├── SyncPlanner.ts      # Plan generation (local vs remote)
│   │   └── SyncReporter.ts     # Report generation
│   ├── network/
│   │   ├── HttpClient.ts       # REST API client (axios/fetch)
│   │   ├── WebSocketClient.ts  # WebSocket connection manager
│   │   └── types.ts            # Server message types
│   ├── lock/
│   │   ├── LockManager.ts      # Distributed lock client
│   │   └── LockHeartbeat.ts    # Background lock refresh
│   ├── queue/
│   │   ├── QueueManager.ts     # Operation queue
│   │   └── QueueProcessor.ts   # Background queue worker
│   ├── crypto/
│   │   └── Hasher.ts           # Blake3 / xxhash3 hashing
│   ├── api/
│   │   ├── restServer.ts       # Local REST API (fastify/express)
│   │   ├── webSocketServer.ts  # Local WebSocket server (ws)
│   │   └── sseServer.ts        # Local SSE endpoint
│   └── utils/
│       ├── logger.ts           # Structured logging (pino)
│       ├── errors.ts           # Error types
│       └── paths.ts            # Path utilities
├── tests/
│   ├── unit/
│   └── integration/
└── scripts/
    └── build.ts                # Build script for different targets
```

---

## 2. Why TypeScript for the Daemon?

| Concern | TypeScript Daemon | Rust Daemon |
|---------|-------------------|-------------|
| **Desktop** | Node.js / Electron — excellent ecosystem | Native binary — smaller, faster |
| **Mobile** | React Native module, Capacitor plugin | FFI bindings (complex) |
| **Web** | Can run in browser (with IndexedDB, Web Locks API) | WASM possible but heavy |
| **Same Language** | Same TS for daemon + server + web | Rust + TS split |
| **Package Size** | Larger (Node.js runtime) | Compact native binary |
| **Performance** | Good (async I/O bound), CPU-intensive ops slower | Excellent across all ops |
| **Memory Safety** | Runtime checks, no borrow checker | Compile-time guarantees |
| **Watch Reliability** | `chokidar` is battle-tested but slower than `notify` | `notify` is faster, more granular |
| **Hashing Speed** | `blake3` Node bindings or `crypto.createHash` | Native blake3, faster |

**Use TypeScript daemon when:**
- You need to share code with a web app or mobile app in the same repo
- Team expertise is primarily TypeScript
- You want to avoid FFI complexity for mobile
- You are building an Electron app (Node.js is already there)
- Rapid prototyping and iteration is priority

**Use Rust daemon when:**
- Maximum performance for large file trees (100k+ files)
- Minimal resource footprint (background daemon should be invisible)
- Memory safety and crash resilience are critical
- You want a single native binary for easy distribution

---

## 3. Core Data Structures

### 3.1 FileMetadata

```typescript
interface FileMetadata {
  path: string;                    // Relative to sync root (POSIX-style)
  localModified: number;           // Unix timestamp (ms)
  serverModified: number | null;
  size: number;
  hash: string;                    // Blake3 hex string
  syncStatus: SyncStatus;
  lockState: LockInfo | null;
  serverEtag: string | null;
}

type SyncStatus =
  | 'synced'
  | 'local_modified'     // Local change not yet uploaded
  | 'remote_modified'    // Server change not yet downloaded
  | 'conflict'           // Both modified
  | 'queued'             // Waiting for lock release
  | 'uploading'
  | 'downloading'
  | 'deleted_locally'
  | 'deleted_remotely';
```

### 3.2 SyncConfig

```typescript
interface SyncConfig {
  syncRoot: string;                  // Absolute path
  serverUrl: string;                // e.g., https://api.example.com
  apiKey: string;
  clientId: string;                  // UUID for this client
  scheduleIntervalMs: number;       // Default: 300000 (5 min)
  realTimeEnabled: boolean;
  excludedPatterns: string[];       // Glob patterns (.git, node_modules)
  maxUploadSize: number;            // Bytes
  chunkSize: number;                // For multipart upload
  lockTtlSeconds: number;           // Default: 30
  maxQueueSize: number;
  stateDbPath: string;
  logLevel: 'debug' | 'info' | 'warn' | 'error';
}

type SyncMode = 'scheduled' | 'realtime' | 'paused';
```

### 3.3 LockInfo

```typescript
interface LockInfo {
  filePath: string;
  clientId: string;
  acquiredAt: number;               // Unix timestamp (ms)
  expiresAt: number;                // Unix timestamp (ms)
  lockToken: string;                // Server-issued token
}

interface LockRequest {
  filePath: string;
  clientId: string;
  durationSeconds: number;
}
```

### 3.4 QueueEntry

```typescript
interface QueueEntry {
  id: string;                       // UUID
  filePath: string;
  operation: Operation;
  enqueuedAt: number;
  retryCount: number;
  error: string | null;
}

type Operation =
  | { type: 'upload' }
  | { type: 'download' }
  | { type: 'delete' }
  | { type: 'rename'; newPath: string };
```

---

## 4. Module Breakdown

### 4.1 `state` — Local State Manager

**Purpose:** Maintain a SQLite database of all tracked files, their hashes, sync status, and server cursors.

**Class:**
```typescript
class StateManager {
  private db: Database;              // better-sqlite3 or sqlite3

  constructor(dbPath: string);

  async getFileState(path: string): Promise<FileMetadata | null>;
  async upsertFile(meta: FileMetadata): Promise<void>;
  async markSynced(path: string, serverHash: string): Promise<void>;
  async deleteFileState(path: string): Promise<void>;
  async getPendingFiles(): Promise<FileMetadata[]>;
  async getSyncCursor(): Promise<string | null>;
  async setSyncCursor(cursor: string): Promise<void>;
  async getAllStates(): Promise<FileMetadata[]>;
  async getFilesByStatus(status: SyncStatus): Promise<FileMetadata[]>;
  async clearAll(): Promise<void>;   // For testing / reset
}
```

**Database Schema (SQLite):**
```sql
CREATE TABLE file_states (
    path TEXT PRIMARY KEY,
    local_modified INTEGER,
    server_modified INTEGER,
    size INTEGER,
    hash TEXT,
    sync_status TEXT,
    server_etag TEXT,
    server_cursor TEXT,
    updated_at INTEGER
);

CREATE INDEX idx_file_states_status ON file_states(sync_status);

CREATE TABLE sync_cursors (
    id INTEGER PRIMARY KEY,
    cursor TEXT,
    updated_at INTEGER
);

CREATE TABLE sync_queue (
    id TEXT PRIMARY KEY,
    file_path TEXT,
    operation TEXT,                    -- JSON serialized
    enqueued_at INTEGER,
    retry_count INTEGER DEFAULT 0,
    error TEXT,
    FOREIGN KEY (file_path) REFERENCES file_states(path)
);

CREATE INDEX idx_queue_path ON sync_queue(file_path);
```

**Library Choice:** `better-sqlite3` for synchronous operations (faster for single-threaded Node.js), or `sqlite3` with `sqlite` wrapper for async.

---

### 4.2 `watcher` — Filesystem Monitor

**Purpose:** Watch the sync root for changes using `chokidar` (cross-platform, battle-tested).

**Class:**
```typescript
interface WatcherConfig {
  debounceMs: number;               // Default: 300
  excludedPatterns: string[];         // Already resolved globs
  ignored: RegExp[];                  // Compiled regexes
}

interface DebouncedEvent {
  type: 'create' | 'modify' | 'remove' | 'rename';
  path: string;
  oldPath?: string;                  // For rename events
}

class FileWatcher extends EventEmitter {
  private watcher: chokidar.FSWatcher;
  private syncRoot: string;
  private config: WatcherConfig;
  private debounceMap: Map<string, ReturnType<typeof setTimeout>>;

  constructor(syncRoot: string, config: WatcherConfig);

  start(): void;
  stop(): Promise<void>;
  pause(): void;
  resume(): void;

  // Events emitted:
  // 'event', (event: DebouncedEvent) => void
  // 'error', (error: Error) => void
  // 'ready', () => void
}
```

**Behavior:**
- Uses `chokidar.watch()` with `persistent: true`
- Debounces: if a file is modified multiple times in 300ms, emit one event
- Excludes: `.git/`, `node_modules/`, `*.tmp`, patterns from config
- Emits `ready` when initial scan is complete
- Handles rename events (chokidar provides `unlink` + `add` for renames)
- Graceful error handling for `ENOSPC` (watch limit exceeded on Linux)

---

### 4.3 `sync` — Core Sync Engine

**Purpose:** Compare local state with server state, generate sync plans, execute them.

**Class:**
```typescript
interface SyncPlan {
  items: SyncItem[];
}

interface SyncItem {
  path: string;
  action: SyncAction;
  priority: number;                 // Higher = process first
}

type SyncAction =
  | 'upload'
  | 'download'
  | 'delete_local'
  | 'delete_remote'
  | { type: 'resolve_conflict'; strategy: ConflictStrategy }
  | 'noop';

type ConflictStrategy =
  | 'prefer_local'
  | 'prefer_remote'
  | 'queue';                         // Default

interface SyncReport {
  uploaded: string[];
  downloaded: string[];
  deleted: string[];
  conflicts: string[];
  queued: string[];
  errors: Array<{ path: string; error: string }>;
  durationMs: number;
}

class SyncEngine {
  private state: StateManager;
  private network: NetworkClient;
  private lockManager: LockManager;
  private queue: QueueManager;
  private config: SyncConfig;
  private mode: SyncMode;

  constructor(config: SyncConfig);

  async init(): Promise<void>;
  async runFullSync(): Promise<SyncReport>;
  async syncFile(path: string): Promise<SyncReport>;
  async generatePlan(): Promise<SyncPlan>;
  async executePlan(plan: SyncPlan): Promise<SyncReport>;
  async setMode(mode: SyncMode): Promise<void>;
  getMode(): SyncMode;
  async pause(): Promise<void>;
  async resume(): Promise<void>;
  async shutdown(): Promise<void>;
}
```

**Sync Algorithm:**

1. **Scan Phase:**
   - Walk local filesystem using `fs.promises.readdir` recursively
   - Compute Blake3 hash for each file (using streams for large files)
   - Compare with `file_states` DB
   - Identify: new files, modified files, deleted files

2. **Fetch Phase:**
   - Call `GET /api/v1/sync/manifest?cursor=` to get server manifest
   - Compare server state with DB state
   - Identify: remote new, remote modified, remote deleted

3. **Plan Phase:**
   - For each file, determine action:
     - If locked by another client → queue locally
     - If both local and remote modified → mark conflict, default to 'queue'
     - If server deleted and local modified → queue
     - If local deleted and server modified → download
     - If new locally → upload
     - If new remotely → download
     - If modified locally only → upload
     - If modified remotely only → download

4. **Execute Phase:**
   - Acquire locks for upload/delete operations
   - Upload files (direct to S3 via presigned URL from server)
   - Download files from server (presigned GET URL)
   - Update DB after each successful operation
   - Release locks

**Streaming Hashing for Large Files:**
```typescript
async function hashFile(path: string): Promise<string> {
  const hash = blake3.createHash();
  const stream = fs.createReadStream(path);
  for await (const chunk of stream) {
    hash.update(chunk);
  }
  return hash.digest('hex');
}
```

---

### 4.4 `network` — Server Communication

**Purpose:** HTTP client for REST API and WebSocket connections to the File Server.

**Class:**
```typescript
interface ServerManifest {
  files: ServerFileEntry[];
  nextCursor: string | null;
  hasMore: boolean;
}

interface ServerFileEntry {
  path: string;
  modified: number;
  size: number;
  hash: string;
  etag: string;
  deleted: boolean;
}

interface PresignedUrl {
  url: string;
  fields?: Record<string, string>;
  expiresAt: number;
}

type ServerMessage =
  | { type: 'realtime_request'; paths: string[] }
  | { type: 'file_changed'; path: string; hash: string }
  | { type: 'file_deleted'; path: string }
  | { type: 'lock_released'; path: string; clientId: string }
  | { type: 'lock_acquired'; path: string; clientId: string }
  | { type: 'heartbeat' };

type ClientMessage =
  | { type: 'subscribe'; paths: string[] }
  | { type: 'unsubscribe'; paths: string[] }
  | { type: 'lock_heartbeat'; lockToken: string }
  | { type: 'status_update'; status: string };

class NetworkClient {
  private httpClient: AxiosInstance;  // or fetch wrapper
  private baseUrl: string;
  private apiKey: string;
  private wsClient: WebSocketClient | null;

  constructor(baseUrl: string, apiKey: string);

  // REST API
  async getManifest(cursor?: string): Promise<ServerManifest>;
  async getPresignedUploadUrl(req: UploadRequest): Promise<PresignedUrl>;
  async getPresignedDownloadUrl(path: string): Promise<string>;
  async notifyUploadComplete(path: string, hash: string): Promise<void>;
  async notifyDelete(path: string): Promise<void>;
  async getServerFile(path: string): Promise<ServerFileEntry | null>;

  // WebSocket
  async connectWebSocket(onMessage: (msg: ServerMessage) => void): Promise<void>;
  async disconnectWebSocket(): Promise<void>;
  async sendWsMessage(msg: ClientMessage): Promise<void>;
}
```

**HTTP Endpoints (client calls server):**

| Method | Endpoint | Purpose |
|--------|----------|---------|
| `GET` | `/api/v1/sync/manifest?cursor=` | Get server file manifest |
| `POST` | `/api/v1/sync/upload-url` | Request presigned S3 upload URL |
| `GET` | `/api/v1/sync/download-url?path=` | Request presigned S3 download URL |
| `POST` | `/api/v1/sync/complete` | Notify server upload is complete |
| `POST` | `/api/v1/sync/delete` | Notify server of local delete |
| `GET` | `/api/v1/sync/file/{path}` | Get server metadata for a file |
| `WebSocket` | `/ws/v1/sync` | Real-time bidirectional channel |

**Library Choice:** `axios` for HTTP (request/response interceptors, automatic retries), `ws` for WebSocket (works in Node.js, browser, and React Native via `react-native-websocket`).

---

### 4.5 `lock` — Lock Manager

**Purpose:** Client-side coordination with server's distributed lock service.

**Class:**
```typescript
class LockManager {
  private network: NetworkClient;
  private activeLocks: Map<string, LockInfo>;
  private heartbeatTimer: ReturnType<typeof setInterval> | null;
  private clientId: string;

  constructor(network: NetworkClient, clientId: string);

  async acquireLock(filePath: string, durationSeconds: number): Promise<LockInfo>;
  async releaseLock(filePath: string): Promise<void>;
  hasLock(filePath: string): boolean;
  startHeartbeat(intervalMs: number): void;
  stopHeartbeat(): void;

  // Handle incoming lock events from server via WebSocket
  async onLockReleased(filePath: string, clientId: string): Promise<void>;
}

type LockError =
  | { type: 'already_locked'; byClient: string; expiresAt: number }
  | { type: 'server_error'; message: string }
  | { type: 'network_error' }
  | { type: 'expired' };
```

**Behavior:**
- Before uploading or deleting a file, acquire a lock
- Lock includes TTL; start background heartbeat to refresh before expiry
- If lock acquisition fails (another client holds it), queue the operation
- On WebSocket `lock_released` event, wake up queue processor

---

### 4.6 `queue` — Operation Queue

**Purpose:** Queue operations that cannot be executed immediately (lock contention, offline, errors).

**Class:**
```typescript
interface QueueEvent {
  type: 'enqueued' | 'processing' | 'completed' | 'failed' | 'lock_released';
  entry: QueueEntry;
  error?: string;
  lockReleasedPath?: string;
}

class QueueManager extends EventEmitter {
  private state: StateManager;
  private maxSize: number;
  private processor: QueueProcessor | null;

  constructor(state: StateManager, maxSize: number);

  async enqueue(filePath: string, operation: Operation): Promise<void>;
  async getNextExecutable(lockManager: LockManager): Promise<QueueEntry | null>;
  async markFailed(id: string, error: string): Promise<void>;
  async retryFailed(): Promise<QueueEntry[]>;
  async clearPath(filePath: string): Promise<void>;
  async getQueue(): Promise<QueueEntry[]>;
  startProcessing(lockManager: LockManager, syncEngine: SyncEngine): void;
  stopProcessing(): void;

  // Events emitted:
  // 'event', (event: QueueEvent) => void
}
```

**Queue Processing Flow:**
1. Daemon wakes up (scheduled) or receives watcher event (real-time)
2. Operation needs lock → attempt acquire
3. Lock fails → enqueue to `sync_queue` DB table
4. Background `QueueProcessor` listens for `LockReleased` WebSocket events
5. On release, check if head of queue can now be executed
6. Execute → update DB → remove from queue
7. If fails after max retries → mark as permanent error, emit event

---

### 4.7 `crypto` — Hashing

**Purpose:** Fast file hashing for change detection.

```typescript
class Hasher {
  // Compute Blake3 hash of a file (streaming for large files)
  static async hashFile(path: string): Promise<string>;

  // Compute hash of a buffer
  static hashBuffer(data: Buffer): string;
}
```

**Library Choice:** `blake3` npm package (Node.js bindings to the Rust implementation) for maximum speed, or `crypto.createHash('blake3')` if available in your Node version.

---

## 5. Daemon API Surface

The daemon exposes an **HTTP REST + WebSocket + SSE API** on `localhost` for other apps to integrate.

### 5.1 REST Endpoints

Base path: `http://localhost:8765/api/v1`

| Method | Endpoint | Request | Response | Description |
|--------|----------|---------|----------|-------------|
| `POST` | `/sync/start` | `{ path: "/path/to/folder", config?: {...} }` | `{ syncId: "uuid", status: "started" }` | Start syncing a folder |
| `GET` | `/sync/:syncId/status` | — | `SyncStatusResponse` | Get sync status |
| `POST` | `/sync/:syncId/stop` | — | `{ status: "stopped" }` | Stop syncing |
| `POST` | `/sync/:syncId/force` | — | `SyncReport` | Force immediate sync |
| `POST` | `/sync/:syncId/mode` | `{ mode: "scheduled" \| "realtime" \| "paused" }` | `{ mode: "..." }` | Change sync mode |
| `GET` | `/sync/:syncId/files` | `?status=pending` | `FileMetadata[]` | List files |
| `GET` | `/sync/:syncId/queue` | — | `QueueEntry[]` | Get queue |
| `POST` | `/sync/:syncId/queue/clear` | — | `{ cleared: number }` | Clear queue |
| `GET` | `/sync/:syncId/events` | — | SSE stream | Server-Sent Events |
| `GET` | `/health` | — | `{ status: "ok", version: string }` | Health check |

**Request/Response Types:**
```typescript
interface StartSyncRequest {
  path: string;
  config?: Partial<SyncConfig>;
}

interface SyncStatusResponse {
  syncId: string;
  path: string;
  mode: SyncMode;
  status: 'idle' | 'scanning' | 'syncing' | 'error';
  lastSync: string | null;         // ISO 8601
  filesTotal: number;
  filesPending: number;
  queueSize: number;
  errors: string[];
}

interface ChangeModeRequest {
  mode: SyncMode;
}
```

### 5.2 WebSocket Endpoint

```
ws://localhost:8765/ws/v1/events
```

**Client → Daemon Messages:**
```typescript
interface DaemonWsMessage {
  type: 'subscribe' | 'unsubscribe' | 'ping';
}

type ClientToDaemonMessage =
  | { type: 'subscribe'; syncIds: string[] }
  | { type: 'unsubscribe'; syncIds: string[] }
  | { type: 'ping' };
```

**Daemon → Client Messages:**
```typescript
type DaemonToClientMessage =
  | { type: 'sync_started'; syncId: string; timestamp: string }
  | { type: 'sync_completed'; syncId: string; report: SyncReport; timestamp: string }
  | { type: 'file_changed'; syncId: string; path: string; status: SyncStatus; timestamp: string }
  | { type: 'file_conflict'; syncId: string; path: string; timestamp: string }
  | { type: 'lock_acquired'; syncId: string; path: string; timestamp: string }
  | { type: 'lock_released'; syncId: string; path: string; timestamp: string }
  | { type: 'queue_updated'; syncId: string; size: number; timestamp: string }
  | { type: 'mode_changed'; syncId: string; mode: SyncMode; timestamp: string }
  | { type: 'error'; syncId: string; message: string; timestamp: string }
  | { type: 'pong' };
```

### 5.3 SSE Endpoint

```
GET http://localhost:8765/api/v1/sync/:syncId/events
```

**Event Types:**
- `sync:started` — Sync cycle began
- `sync:completed` — Sync cycle finished (with report)
- `file:changed` — Individual file status update
- `file:conflict` — Conflict detected
- `mode:changed` — Sync mode changed
- `queue:updated` — Queue size changed
- `error` — Error occurred

---

## 6. Daemon Lifecycle

```typescript
class SyncDaemon {
  private syncEngines: Map<string, SyncEngine>;
  private httpServer: FastifyInstance | null;
  private wsServer: WebSocketServer | null;
  private config: DaemonConfig;
  private logger: Logger;

  constructor(config: DaemonConfig);

  async start(): Promise<void>;
  async stop(): Promise<void>;
  async addSync(path: string, config: SyncConfig): Promise<string>;
  async removeSync(syncId: string): Promise<void>;
  getSync(syncId: string): SyncEngine | undefined;
  getAllSyncs(): Array<{ syncId: string; engine: SyncEngine }>;
}

interface DaemonConfig {
  bindAddress: string;                // Default: "127.0.0.1"
  bindPort: number;                  // Default: 8765
  defaultSyncIntervalMs: number;     // Default: 300000
  maxConcurrentSyncs: number;        // Default: 5
  logLevel: string;
}
```

---

## 7. Implementation Roadmap

### Phase 1: Foundation (Week 1-2)
- [ ] Set up TypeScript project (`npm init`, `tsconfig.json`, `esbuild` or `tsup`)
- [ ] Define all core data structures and error types
- [ ] Implement `StateManager` (SQLite with `better-sqlite3`)
- [ ] Implement `Hasher` (Blake3 via npm bindings)
- [ ] Implement basic `NetworkClient` (REST calls only, no WebSocket)

### Phase 2: Sync Engine (Week 3-4)
- [ ] Implement filesystem scanner (recursive `readdir`, respecting excludes)
- [ ] Implement `SyncPlanner.generatePlan()` (compare local vs DB vs server)
- [ ] Implement `SyncEngine.executePlan()` (upload/download/delete)
- [ ] Implement basic sync modes (Scheduled only)
- [ ] Implement `SyncReport` generation

### Phase 3: Watcher & Real-Time (Week 5)
- [ ] Integrate `chokidar` for filesystem watching
- [ ] Implement `Debouncer` for event deduplication
- [ ] Implement `FileWatcher` → `SyncEngine.syncFile()` pipeline
- [ ] Add real-time mode switching (daemon API endpoint)

### Phase 4: Locking & Queueing (Week 6)
- [ ] Implement `LockManager` (acquire/release/heartbeat)
- [ ] Implement `QueueManager` (enqueue/dequeue/retry)
- [ ] Integrate queue processing into sync flow
- [ ] Add lock contention handling (queue when locked)

### Phase 5: Daemon API (Week 7)
- [ ] Implement REST API server (`fastify`)
- [ ] Implement WebSocket server for event broadcasting (`ws`)
- [ ] Implement SSE endpoint
- [ ] Add CLI tool (`commander` or `oclif`)

### Phase 6: Polish & Cross-Platform (Week 8+)
- [ ] Add structured logging (`pino`)
- [ ] Add metrics and telemetry
- [ ] Write integration tests (`vitest` + `msw` for HTTP mocking)
- [ ] Prepare Electron integration (Node.js module)
- [ ] Prepare React Native integration (metro bundler compatibility)
- [ ] Performance optimization (worker threads for hashing, connection pooling)

---

## 8. Key Dependencies

```json
{
  "dependencies": {
    "chokidar": "^3.x",              // Filesystem watching
    "better-sqlite3": "^9.x",         // SQLite database (native module)
    "axios": "^1.x",                  // HTTP client
    "ws": "^8.x",                     // WebSocket client/server
    "fastify": "^4.x",                // HTTP server framework
    "@fastify/websocket": "^8.x",      // Fastify WebSocket plugin
    "blake3": "^2.x",                 // Blake3 hashing (Node.js bindings)
    "pino": "^8.x",                   // Structured logging
    "uuid": "^9.x",                   // UUID generation
    "glob": "^10.x",                  // Glob pattern matching
    "commander": "^12.x",             // CLI framework
    "dotenv": "^16.x"                 // Environment variables
  },
  "devDependencies": {
    "typescript": "^5.x",
    "@types/node": "^20.x",
    "@types/ws": "^8.x",
    "vitest": "^1.x",                 // Testing framework
    "msw": "^2.x",                   // HTTP mocking for tests
    "esbuild": "^0.20.x",            // Bundler (faster than tsc)
    "tsup": "^8.x",                  // Alternative bundler
    "eslint": "^8.x",
    "prettier": "^3.x"
  }
}
```

---

## 9. Testing Strategy

- **Unit Tests:** Each module tested in isolation with mocked dependencies (`vitest` + `mock-fs`)
- **Integration Tests:** Full sync loop with `msw` (Mock Service Worker) for HTTP server mocking
- **Filesystem Tests:** Use `tmp` package to create temp directories, mutate files, verify sync behavior
- **Concurrency Tests:** Multiple sync engines running simultaneously, verify lock correctness
- **Stress Tests:** Large directories (10k+ files), large files (1GB+), rapid modifications using worker threads for parallel I/O

---

## 10. Electron Integration

The TypeScript daemon can be embedded in an Electron app:

```typescript
// main.ts (Electron main process)
import { SyncDaemon } from 'ts-daemon';

const daemon = new SyncDaemon({
  bindAddress: '127.0.0.1',
  bindPort: 8765,
  logLevel: 'info',
});

app.whenReady().then(async () => {
  await daemon.start();
  // Create renderer window...
});

app.on('before-quit', async () => {
  await daemon.stop();
});
```

**Renderer → Main Communication:**
Use Electron's `ipcRenderer` to call daemon API methods from the frontend, or connect directly to the local HTTP API.

---

## 11. React Native Integration

For mobile, use a headless JS task or native module:

```typescript
// React Native — headless JS task
import { SyncDaemon } from 'ts-daemon';

// In a headless JS task or background service
const daemon = new SyncDaemon(config);
await daemon.start();

// Communicate with React Native via NativeModules
// Or use the HTTP API from the RN app
```

**Note:** `better-sqlite3` and `blake3` are native Node.js modules and won't work in React Native directly. Use:
- `react-native-sqlite-storage` instead of `better-sqlite3`
- `react-native-crypto` or pure JS hashing (slower) for React Native
- Consider using the **Rust daemon** compiled to native modules for iOS/Android if performance is critical

---

## 12. Security Considerations

- **API Keys:** Store in OS keychain (macOS `keychain`, Windows `node-keytar`, Linux `libsecret`)
- **TLS:** Enforce HTTPS for all server communication
- **Local API:** Bind to `127.0.0.1` only, never `0.0.0.0`
- **File Permissions:** Respect existing file permissions, never run as root/admin unless necessary
- **Path Traversal:** Sanitize all paths, ensure they stay within sync root (`path.resolve` + `startsWith` check)
- **Hash Verification:** Always verify hash after download before writing to disk
- **SQLite:** Use parameterized queries to prevent injection (ORM or query builder)

---

*Document Version: 1.0*
*Last Updated: 2026-05-01*
