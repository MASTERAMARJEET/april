# Rust Sync Engine — Implementation Plan

## Overview

This document defines the architecture, module structure, API surface, and implementation roadmap for the **Rust Sync Engine Core**. This core is a reusable library (`sync_core`) and a daemon (`sync_daemon`) that handles all sync logic on the client side (desktop and mobile via FFI).

---

## 1. Architecture

```
file_sync/
├── Cargo.toml                 # Workspace manifest
├── sync_core/                 # Reusable sync engine library
│   ├── src/
│   │   ├── lib.rs
│   │   ├── state/
│   │   ├── watcher/
│   │   ├── sync/
│   │   ├── network/
│   │   ├── lock/
│   │   ├── queue/
│   │   ├── crypto/
│   │   └── error.rs
│   └── Cargo.toml
├── sync_daemon/               # Long-running desktop daemon
│   ├── src/
│   │   ├── main.rs
│   │   ├── api/
│   │   │   ├── rest.rs        # HTTP REST API (axum)
│   │   │   ├── websocket.rs   # WebSocket handler
│   │   │   └── mod.rs
│   │   └── daemon.rs          # Daemon lifecycle
│   └── Cargo.toml
└── sync_cli/                  # CLI tool for manual ops
    ├── src/
    │   └── main.rs
    └── Cargo.toml
```

---

## 2. Core Data Structures

### 2.1 File Metadata

```rust
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct FileMetadata {
    pub path: PathBuf,                    // Relative to sync root
    pub local_modified: SystemTime,       // Local mtime
    pub server_modified: Option<SystemTime>, // Server mtime
    pub size: u64,
    pub hash: String,                     // Blake3 hash
    pub sync_status: SyncStatus,
    pub lock_state: Option<LockInfo>,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub enum SyncStatus {
    Synced,
    LocalModified,        // Local change not yet uploaded
    RemoteModified,       // Server change not yet downloaded
    Conflict,             // Both modified
    Queued,               // Waiting for lock release
    Uploading,
    Downloading,
    DeletedLocally,
    DeletedRemotely,
}
```

### 2.2 Sync Configuration

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct SyncConfig {
    pub sync_root: PathBuf,
    pub server_url: String,              // e.g., https://api.example.com
    pub api_key: String,
    pub schedule_interval: Duration,     // Default: 5 minutes
    pub real_time_enabled: bool,
    pub excluded_patterns: Vec<String>,  // Glob patterns (.git, node_modules)
    pub max_upload_size: u64,            // Bytes
    pub chunk_size: u64,                 // For multipart upload
    pub lock_ttl_seconds: u64,           // Lock expiration
    pub max_queue_size: usize,
    pub state_db_path: PathBuf,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub enum SyncMode {
    Scheduled,
    RealTime,
    Paused,
}
```

### 2.3 Lock Information

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct LockInfo {
    pub file_path: PathBuf,
    pub client_id: String,               // UUID of this client
    pub acquired_at: SystemTime,
    pub expires_at: SystemTime,          // TTL-based
    pub lock_token: String,              // Server-issued token
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct LockRequest {
    pub file_path: PathBuf,
    pub client_id: String,
    pub duration_seconds: u64,
}
```

### 2.3 Queue Entry

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct QueueEntry {
    pub id: String,                      // UUID
    pub file_path: PathBuf,
    pub operation: Operation,
    pub enqueued_at: SystemTime,
    pub retry_count: u32,
    pub error: Option<String>,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub enum Operation {
    Upload,
    Download,
    Delete,
    Rename { new_path: PathBuf },
}
```

---

## 3. Module Breakdown

### 3.1 `state` — Local State Management

**Purpose:** Maintain a SQLite database of all tracked files, their hashes, sync status, and server cursors.

**Key Structures:**

```rust
pub struct StateManager {
    pool: SqlitePool,
}

impl StateManager {
    pub async fn new(db_path: &Path) -> Result<Self, StateError>;
    pub async fn get_file_state(&self, path: &Path) -> Result<Option<FileMetadata>, StateError>;
    pub async fn upsert_file(&self, meta: &FileMetadata) -> Result<(), StateError>;
    pub async fn mark_synced(&self, path: &Path, server_hash: &str) -> Result<(), StateError>;
    pub async fn delete_file_state(&self, path: &Path) -> Result<(), StateError>;
    pub async fn get_pending_files(&self) -> Result<Vec<FileMetadata>, StateError>;
    pub async fn get_sync_cursor(&self) -> Result<Option<String>, StateError>;
    pub async fn set_sync_cursor(&self, cursor: &str) -> Result<(), StateError>;
    pub async fn get_all_states(&self) -> Result<Vec<FileMetadata>, StateError>;
}
```

**Database Schema (SQLite):**

```sql
CREATE TABLE file_states (
    path TEXT PRIMARY KEY,
    local_modified INTEGER,          -- Unix timestamp (nanos)
    server_modified INTEGER,
    size INTEGER,
    hash TEXT,
    sync_status TEXT,
    server_etag TEXT,
    server_cursor TEXT,
    updated_at INTEGER
);

CREATE TABLE sync_cursors (
    id INTEGER PRIMARY KEY,
    cursor TEXT,
    updated_at INTEGER
);

CREATE TABLE sync_queue (
    id TEXT PRIMARY KEY,
    file_path TEXT,
    operation TEXT,
    enqueued_at INTEGER,
    retry_count INTEGER DEFAULT 0,
    error TEXT,
    FOREIGN KEY (file_path) REFERENCES file_states(path)
);
```

---

### 3.2 `watcher` — Filesystem Monitoring

**Purpose:** Watch the sync root for changes using OS-specific APIs (via `notify` crate).

**Key Structures:**

```rust
pub struct FileWatcher {
    watcher: RecommendedWatcher,
    debounce_rx: Receiver<DebouncedEvent>,
    sync_root: PathBuf,
    config: WatcherConfig,
}

#[derive(Debug, Clone)]
pub struct WatcherConfig {
    pub debounce_duration: Duration,     // e.g., 500ms
    pub excluded_patterns: Vec<Pattern>,
}

pub enum DebouncedEvent {
    Create(PathBuf),
    Modify(PathBuf),
    Remove(PathBuf),
    Rename { from: PathBuf, to: PathBuf },
    RescanRequired,                     // Watch buffer overflow
}

impl FileWatcher {
    pub fn new(sync_root: &Path, config: WatcherConfig) -> Result<Self, WatcherError>;
    pub async fn start(&mut self, event_tx: Sender<DebouncedEvent>);
    pub fn stop(&mut self);
}
```

**Behavior:**

- Debounces rapid-fire events (e.g., IDE saving a file 3 times)
- Excludes patterns from config (`.git/`, `node_modules/`, `*.tmp`)
- Emits `RescanRequired` if OS watch buffer overflows (Linux inotify limit)
- Runs in a dedicated `tokio` task

---

### 3.3 `sync` — Core Sync Engine

**Purpose:** The brain of the system. Compares local state with server state, generates sync plans, executes them.

**Key Structures:**

```rust
pub struct SyncEngine {
    state: Arc<StateManager>,
    network: Arc<NetworkClient>,
    lock_manager: Arc<LockManager>,
    queue: Arc<QueueManager>,
    config: SyncConfig,
    mode: Arc<RwLock<SyncMode>>,
}

#[derive(Debug, Clone)]
pub struct SyncPlan {
    pub items: Vec<SyncItem>,
}

#[derive(Debug, Clone)]
pub struct SyncItem {
    pub path: PathBuf,
    pub action: SyncAction,
    pub priority: i32,                   // Higher = process first
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum SyncAction {
    Upload,
    Download,
    DeleteLocal,
    DeleteRemote,
    ResolveConflict(ConflictStrategy),
    NoOp,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ConflictStrategy {
    PreferLocal,          // Last-write-wins (local)
    PreferRemote,       // Last-write-wins (remote)
    Queue,                // Default: queue and retry later
}

impl SyncEngine {
    pub async fn new(config: SyncConfig) -> Result<Self, SyncError>;

    /// Full sync scan (scheduled mode)
    pub async fn run_full_sync(&self) -> Result<SyncReport, SyncError>;

    /// Incremental sync for a single file (real-time mode)
    pub async fn sync_file(&self, path: &Path) -> Result<SyncReport, SyncError>;

    /// Generate sync plan by comparing local FS, local DB, and server manifest
    pub async fn generate_plan(&self) -> Result<SyncPlan, SyncError>;

    /// Execute a sync plan
    pub async fn execute_plan(&self, plan: &SyncPlan) -> Result<SyncReport, SyncError>;

    /// Set sync mode (can be changed at runtime)
    pub async fn set_mode(&self, mode: SyncMode);
    pub async fn get_mode(&self) -> SyncMode;

    /// Pause/resume sync
    pub async fn pause(&self);
    pub async fn resume(&self);
}

#[derive(Debug, Clone)]
pub struct SyncReport {
    pub uploaded: Vec<PathBuf>,
    pub downloaded: Vec<PathBuf>,
    pub deleted: Vec<PathBuf>,
    pub conflicts: Vec<PathBuf>,
    pub queued: Vec<PathBuf>,
    pub errors: Vec<(PathBuf, String)>,
    pub duration: Duration,
}
```

**Sync Algorithm:**

1. **Scan Phase:**
   - Walk local filesystem (respecting excludes)
   - Compute Blake3 hash for each file
   - Compare with `file_states` DB
   - Identify: new files, modified files, deleted files

2. **Fetch Phase:**
   - Call server API to get server manifest (or delta since last cursor)
   - Compare server state with DB state
   - Identify: remote new, remote modified, remote deleted

3. **Plan Phase:**
   - For each file, determine action based on:
     - Local state vs DB state vs Server state
     - Lock availability
     - Queue status
   - Rules:
     - If locked by another client → queue locally
     - If both local and remote modified → mark conflict, default to Queue
     - If server deleted and local modified → queue (ask user later)
     - If local deleted and server modified → download

4. **Execute Phase:**
   - Acquire locks for upload/delete operations
   - Upload files (direct to S3 via presigned URL)
   - Download files from server
   - Update DB after each successful operation
   - Release locks

---

### 3.4 `network` — Server Communication

**Purpose:** HTTP client for REST API and WebSocket connections to the server.

**Key Structures:**

```rust
pub struct NetworkClient {
    http_client: reqwest::Client,
    base_url: String,
    api_key: String,
    websocket_tx: Option<Sender<ServerMessage>>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ServerManifest {
    pub files: Vec<ServerFileEntry>,
    pub cursor: String,                   // Pagination / sync cursor
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ServerFileEntry {
    pub path: String,
    pub modified: u64,                    // Unix timestamp
    pub size: u64,
    pub hash: String,
    pub etag: String,
    pub deleted: bool,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct PresignedUrl {
    pub url: String,                      // PUT URL for S3
    pub fields: HashMap<String, String>,  // Additional form fields
    pub expires_at: u64,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct UploadRequest {
    pub path: String,
    pub hash: String,
    pub size: u64,
    pub content_type: String,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(tag = "type")]
pub enum ServerMessage {
    RealTimeRequest { paths: Vec<String> },
    FileChanged { path: String, hash: String },
    FileDeleted { path: String },
    LockReleased { path: String, client_id: String },
    LockAcquired { path: String, client_id: String },
    Heartbeat,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(tag = "type")]
pub enum ClientMessage {
    Subscribe { paths: Vec<String> },
    LockHeartbeat { token: String },
    StatusUpdate { status: String },
}

impl NetworkClient {
    pub fn new(base_url: &str, api_key: &str) -> Self;

    /// REST API Methods
    pub async fn get_manifest(&self, cursor: Option<&str>) -> Result<ServerManifest, NetworkError>;
    pub async fn get_presigned_upload_url(&self, req: &UploadRequest) -> Result<PresignedUrl, NetworkError>;
    pub async fn get_presigned_download_url(&self, path: &str) -> Result<String, NetworkError>;
    pub async fn notify_upload_complete(&self, path: &str, hash: &str) -> Result<(), NetworkError>;
    pub async fn notify_delete(&self, path: &str) -> Result<(), NetworkError>;
    pub async fn get_server_file(&self, path: &str) -> Result<ServerFileEntry, NetworkError>;

    /// WebSocket Methods
    pub async fn connect_websocket(&mut self, message_tx: Sender<ServerMessage>) -> Result<(), NetworkError>;
    pub async fn disconnect_websocket(&mut self);
    pub async fn send_ws_message(&self, msg: ClientMessage) -> Result<(), NetworkError>;
}
```

**HTTP Endpoints (what the client calls):**

| Method      | Endpoint                          | Purpose                           |
| ----------- | --------------------------------- | --------------------------------- |
| `GET`       | `/api/v1/sync/manifest?cursor=`   | Get server file manifest          |
| `POST`      | `/api/v1/sync/upload-url`         | Request presigned S3 upload URL   |
| `GET`       | `/api/v1/sync/download-url?path=` | Request presigned S3 download URL |
| `POST`      | `/api/v1/sync/complete`           | Notify server upload is complete  |
| `POST`      | `/api/v1/sync/delete`             | Notify server of local delete     |
| `GET`       | `/api/v1/sync/file/{path}`        | Get server metadata for a file    |
| `WebSocket` | `/ws/v1/sync`                     | Real-time bidirectional channel   |

---

### 3.5 `lock` — Lock Manager

**Purpose:** Client-side coordination with server's distributed lock service.

**Key Structures:**

```rust
pub struct LockManager {
    network: Arc<NetworkClient>,
    active_locks: Arc<DashMap<PathBuf, LockInfo>>,  // Concurrent hash map
    heartbeat_handle: Option<JoinHandle<()>>,
    client_id: String,
}

impl LockManager {
    pub fn new(network: Arc<NetworkClient>, client_id: &str) -> Self;

    /// Attempt to acquire a lock on a file
    pub async fn acquire_lock(&self, path: &Path, duration_secs: u64) -> Result<LockInfo, LockError>;

    /// Release a lock
    pub async fn release_lock(&self, path: &Path) -> Result<(), LockError>;

    /// Check if we hold a lock
    pub fn has_lock(&self, path: &Path) -> bool;

    /// Start background heartbeat to refresh locks
    pub fn start_heartbeat(&mut self, interval: Duration);
    pub fn stop_heartbeat(&mut self);

    /// Handle incoming lock events from server
    pub async fn on_lock_released(&self, path: &Path, client_id: &str);
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum LockError {
    AlreadyLocked { by_client: String, expires_at: SystemTime },
    ServerError(String),
    NetworkError,
    Expired,
}
```

**Behavior:**

- Before uploading or deleting a file, acquire a lock
- Lock includes TTL; start background heartbeat to refresh before expiry
- If lock acquisition fails (another client holds it), queue the operation
- On WebSocket `LockReleased` event, wake up queue processor

---

### 3.6 `queue` — Operation Queue

**Purpose:** Queue operations that cannot be executed immediately (lock contention, offline, errors).

**Key Structures:**

```rust
pub struct QueueManager {
    state: Arc<StateManager>,
    queue: Arc<Mutex<VecDeque<QueueEntry>>>,
    notifier: Notify,                          // Tokio Notify for async waiting
    max_size: usize,
}

impl QueueManager {
    pub fn new(state: Arc<StateManager>, max_size: usize) -> Self;

    /// Add operation to queue
    pub async fn enqueue(&self, path: &Path, op: Operation) -> Result<(), QueueError>;

    /// Get next executable operation (checks locks)
    pub async fn dequeue_executable(&self, lock_manager: &LockManager) -> Option<QueueEntry>;

    /// Mark entry as failed (with error message)
    pub async fn mark_failed(&self, id: &str, error: &str);

    /// Retry failed entries (exponential backoff)
    pub async fn retry_failed(&self) -> Vec<QueueEntry>;

    /// Clear queue for a specific path
    pub async fn clear_path(&self, path: &Path);

    /// Listen for queue events (for UI updates)
    pub async fn subscribe(&self) -> Receiver<QueueEvent>;
}

#[derive(Debug, Clone)]
pub enum QueueEvent {
    Enqueued(QueueEntry),
    Processing(QueueEntry),
    Completed(QueueEntry),
    Failed { entry: QueueEntry, error: String },
    LockReleased(String),              // Path that can now be processed
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum QueueError {
    QueueFull,
    AlreadyQueued,
    InvalidOperation,
}
```

**Queue Processing Flow:**

1. Daemon wakes up (scheduled) or receives watcher event (real-time)
2. Operation needs lock → attempt acquire
3. Lock fails → enqueue to `sync_queue` DB table
4. Background task listens for `LockReleased` WebSocket events
5. On release, check if head of queue can now be executed
6. Execute → update DB → remove from queue
7. If fails after max retries → mark as permanent error, notify API subscribers

---

### 3.7 `crypto` — Hashing & Checksumming

**Purpose:** Fast, collision-resistant file hashing.

**Key Structures:**

```rust
pub struct Hasher;

impl Hasher {
    /// Compute Blake3 hash of a file
    pub async fn hash_file(path: &Path) -> Result<String, io::Error>;

    /// Compute Blake3 hash of a buffer
    pub fn hash_buffer(data: &[u8]) -> String;

    /// Stream hash for large files (memory efficient)
    pub async fn hash_file_stream(path: &Path) -> Result<String, io::Error>;
}
```

**Rationale:** Blake3 is extremely fast, parallelizable, and has no known collision attacks. Perfect for change detection.

---

### 3.8 `error` — Error Types

```rust
#[derive(Debug, thiserror::Error)]
pub enum SyncError {
    #[error("IO error: {0}")]
    Io(#[from] io::Error),
    #[error("Network error: {0}")]
    Network(#[from] NetworkError),
    #[error("State database error: {0}")]
    State(#[from] StateError),
    #[error("Lock error: {0}")]
    Lock(#[from] LockError),
    #[error("Queue error: {0}")]
    Queue(#[from] QueueError),
    #[error("Watcher error: {0}")]
    Watcher(#[from] WatcherError),
    #[error("Configuration error: {0}")]
    Config(String),
    #[error("Conflict detected: {0}")]
    Conflict(PathBuf),
    #[error("File too large: {0} ({1} bytes)")]
    FileTooLarge(PathBuf, u64),
    #[error("Unknown error: {0}")]
    Other(String),
}
```

---

## 4. Daemon API Surface

The daemon exposes an **HTTP REST + WebSocket API** on `localhost` for other apps to integrate.

### 4.1 REST Endpoints

```
Base URL: http://localhost:8765/api/v1
```

| Method | Endpoint                      | Request                                            | Response                                     | Description            |
| ------ | ----------------------------- | -------------------------------------------------- | -------------------------------------------- | ---------------------- | ------------------- | ---------------- |
| `POST` | `/sync/start`                 | `{ "path": "/path/to/folder", "config": { ... } }` | `{ "sync_id": "uuid", "status": "started" }` | Start syncing a folder |
| `GET`  | `/sync/{sync_id}/status`      | —                                                  | `SyncStatusResponse`                         | Get sync status        |
| `POST` | `/sync/{sync_id}/stop`        | —                                                  | `{ "status": "stopped" }`                    | Stop syncing           |
| `POST` | `/sync/{sync_id}/force`       | —                                                  | `SyncReport`                                 | Force immediate sync   |
| `POST` | `/sync/{sync_id}/mode`        | `{ "mode": "scheduled                              | realtime                                     | paused" }`             | `{ "mode": "..." }` | Change sync mode |
| `GET`  | `/sync/{sync_id}/files`       | `?status=pending`                                  | `Vec<FileMetadata>`                          | List files             |
| `GET`  | `/sync/{sync_id}/queue`       | —                                                  | `Vec<QueueEntry>`                            | Get queue              |
| `POST` | `/sync/{sync_id}/queue/clear` | —                                                  | `{ "cleared": 5 }`                           | Clear queue            |
| `GET`  | `/sync/{sync_id}/events`      | —                                                  | SSE stream                                   | Server-Sent Events     |
| `GET`  | `/health`                     | —                                                  | `{ "status": "ok", "version": "..." }`       | Health check           |

**Request/Response Types:**

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct StartSyncRequest {
    pub path: String,
    pub config: Option<PartialSyncConfig>,   // Override defaults
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct SyncStatusResponse {
    pub sync_id: String,
    pub path: String,
    pub mode: SyncMode,
    pub status: String,                      // "idle", "scanning", "syncing", "error"
    pub last_sync: Option<String>,           // ISO 8601
    pub files_total: usize,
    pub files_pending: usize,
    pub queue_size: usize,
    pub errors: Vec<String>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ChangeModeRequest {
    pub mode: SyncMode,
}
```

### 4.2 WebSocket Endpoint

```
ws://localhost:8765/ws/v1/events
```

**Client → Daemon Messages:**

```json
{ "type": "subscribe", "sync_ids": ["uuid1", "uuid2"] }
{ "type": "unsubscribe", "sync_ids": ["uuid1"] }
```

**Daemon → Client Messages:**

```json
{ "type": "sync_started", "sync_id": "...", "timestamp": "..." }
{ "type": "sync_completed", "sync_id": "...", "report": { ... } }
{ "type": "file_changed", "sync_id": "...", "path": "...", "status": "uploaded" }
{ "type": "file_conflict", "sync_id": "...", "path": "..." }
{ "type": "lock_acquired", "sync_id": "...", "path": "..." }
{ "type": "lock_released", "sync_id": "...", "path": "..." }
{ "type": "queue_updated", "sync_id": "...", "size": 5 }
{ "type": "mode_changed", "sync_id": "...", "mode": "realtime" }
{ "type": "error", "sync_id": "...", "message": "..." }
```

### 4.3 Daemon Lifecycle

```rust
pub struct SyncDaemon {
    sync_engines: Arc<DashMap<String, Arc<SyncEngine>>>,
    http_server: Option<JoinHandle<()>>,
    ws_server: Option<JoinHandle<()>>,
    scheduler: Option<JoinHandle<()>>,
    config: DaemonConfig,
}

#[derive(Debug, Clone)]
pub struct DaemonConfig {
    pub bind_address: String,              // Default: "127.0.0.1:8765"
    pub default_sync_interval: Duration,   // Default: 5 minutes
    pub max_concurrent_syncs: usize,     // Default: 5
    pub log_level: String,
}

impl SyncDaemon {
    pub async fn new(config: DaemonConfig) -> Result<Self, SyncError>;
    pub async fn start(&mut self) -> Result<(), SyncError>;
    pub async fn stop(&mut self) -> Result<(), SyncError>;
    pub async fn add_sync(&self, path: &Path, config: SyncConfig) -> Result<String, SyncError>;
    pub async fn remove_sync(&self, sync_id: &str) -> Result<(), SyncError>;
    pub async fn get_sync(&self, sync_id: &str) -> Option<Arc<SyncEngine>>;
}
```

---

## 5. Implementation Roadmap

### Phase 1: Foundation (Week 1-2)

- [ ] Set up workspace structure (`sync_core`, `sync_daemon`, `sync_cli`)
- [ ] Define all core data structures and error types
- [ ] Implement `state` module (SQLite schema + basic CRUD)
- [ ] Implement `crypto` module (Blake3 integration)
- [ ] Implement basic `network` HTTP client (REST calls only, no WebSocket)

### Phase 2: Sync Engine (Week 3-4)

- [ ] Implement filesystem scanner (respecting excludes)
- [ ] Implement `generate_plan` (compare local vs DB vs server)
- [ ] Implement `execute_plan` (upload/download/delete operations)
- [ ] Implement basic sync modes (Scheduled only)
- [ ] Implement `SyncReport` generation

### Phase 3: Watcher & Real-Time (Week 5)

- [ ] Integrate `notify` crate for filesystem watching
- [ ] Implement debouncing and event filtering
- [ ] Implement `FileWatcher` → `SyncEngine::sync_file()` pipeline
- [ ] Add real-time mode switching (daemon API endpoint)

### Phase 4: Locking & Queueing (Week 6)

- [ ] Implement `lock` module (acquire/release/heartbeat)
- [ ] Implement `queue` module (enqueue/dequeue/retry)
- [ ] Integrate queue processing into sync flow
- [ ] Add lock contention handling (queue when locked)

### Phase 5: Daemon API (Week 7)

- [ ] Implement REST API server (`axum`)
- [ ] Implement WebSocket server for event broadcasting
- [ ] Implement SSE endpoint for event streaming
- [ ] Add `sync_cli` for manual operations

### Phase 6: Polish & FFI (Week 8+)

- [ ] Add comprehensive logging (`tracing`)
- [ ] Add metrics and telemetry
- [ ] Write integration tests
- [ ] Prepare FFI bindings (C ABI for mobile)
- [ ] Performance optimization (parallel hashing, connection pooling)

---

## 6. Key Dependencies

```toml
[dependencies]
# Async runtime
tokio = { version = "1", features = ["full"] }

# Filesystem watching
notify = "6"

# HTTP client
reqwest = { version = "0.12", features = ["json", "stream", "multipart"] }

# WebSocket client
tokio-tungstenite = { version = "0.21", features = ["rustls-tls-webpki-roots"] }

# HTTP server (daemon API)
axum = { version = "0.7", features = ["ws"] }
tower = "0.4"
tower-http = { version = "0.5", features = ["cors", "trace"] }

# Serialization
serde = { version = "1", features = ["derive"] }
serde_json = "1"

# Database
sqlx = { version = "0.7", features = ["runtime-tokio", "sqlite", "migrate"] }

# Hashing
blake3 = "1"

# Error handling
thiserror = "1"
anyhow = "1"

# Logging
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter"] }

# Concurrent data structures
dashmap = "5"

# UUID
uuid = { version = "1", features = ["v4", "serde"] }

# Time handling
chrono = { version = "0.4", features = ["serde"] }

# Configuration
toml = "0.8"

# CLI (for sync_cli)
clap = { version = "4", features = ["derive"] }

# File path utilities
walkdir = "2"
globset = "0.4"

# Channels / async primitives
tokio-util = { version = "0.7", features = ["codec"] }

# TLS
rustls = { version = "0.23", features = ["ring"] }
rustls-pemfile = "2"
```

---

## 7. Testing Strategy

- **Unit Tests:** Each module tested in isolation with mocked dependencies
- **Integration Tests:** Full sync loop with a mock HTTP server (`wiremock`)
- **Filesystem Tests:** Create temp directories, mutate files, verify sync behavior
- **Concurrency Tests:** Multiple sync engines running simultaneously, verify lock correctness
- **Stress Tests:** Large directories (10k+ files), large files (1GB+), rapid modifications

---

## 8. FFI / Mobile Notes

The `sync_core` library should expose a **C ABI** for mobile integration:

```rust
// c_api.rs
#[no_mangle]
pub extern "C" fn sync_engine_create(config_json: *const c_char) -> *mut SyncEngine;

#[no_mangle]
pub extern "C" fn sync_engine_start(engine: *mut SyncEngine);

#[no_mangle]
pub extern "C" fn sync_engine_stop(engine: *mut SyncEngine);

#[no_mangle]
pub extern "C" fn sync_engine_destroy(engine: *mut SyncEngine);

#[no_mangle]
pub extern "C" fn sync_engine_get_status(engine: *mut SyncEngine) -> *mut c_char; // JSON string
```

- Use `cbindgen` to generate C headers
- Use `cargo-ndk` for Android builds
- Use Swift bridging headers for iOS

---

## 9. Security Considerations

- **API Keys:** Store in OS keychain (macOS Keychain, Windows Credential Manager, Linux Secret Service)
- **TLS:** Enforce HTTPS for all server communication, certificate pinning optional
- **Local API:** Bind to `127.0.0.1` only, consider Unix socket for extra security
- **File Permissions:** Respect existing file permissions, never run as root
- **Path Traversal:** Sanitize all paths, ensure they stay within sync root
- **Hash Verification:** Always verify Blake3 hash after download before writing to disk

---

_Document Version: 1.0_
_Last Updated: 2026-05-01_
