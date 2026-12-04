# File Sync — Cloudflare Server and Cloud Agents

Companion to the [architecture and delivery plan](architecture.md) and [Rust client plan](rust_daemon.md).

## Responsibilities and storage

- **TypeScript Worker:** routes versioned API requests, authenticates users/devices/agents, checks workspace and operation permissions, enforces byte and request limits, and mediates reads and uploads to private R2. Bindings and R2 credentials stay server-side.
- **SQLite-backed Durable Object per workspace:** owns canonical paths, latest revisions (including tombstones), retained revision history/change feed, upload reservations, and mutation receipts. Compare-and-set, cursor allocation, revision insert, and receipt insert happen in one SQLite transaction; no network or R2 calls inside that transaction. Separate workspaces have independent revision streams.
- **R2:** stores immutable byte objects under server-allocated keys, never under user-supplied filesystem paths. Object storage does not determine the visible version of a file. Clients and agents read through the API, so eventual additions like presigned URLs do not change the mutation contract.

Start with a documented **16 MiB per file** cap and test it on the target Workers plan. Enforce the cap even if the request omits or misstates its length. Stream using an R2-supported integrity check or another bounded verification path; verify declared byte length and SHA-256 against stored bytes before a revision can reference them. Report oversized files to clients without deleting or overwriting either side.

## V1 API

All paths below are relative to `/v1/workspaces/{workspace}`. Specify logical path normalization, case-folding rules, cursor serialization, error codes, and revision preconditions in the wire contract and shared fixtures before exposing the API.

- `GET /manifest`: paginated current file metadata pinned to a workspace cursor that remains stable for the lifetime of the snapshot token. Use retained revision history to reconstruct that view. Return the snapshot cursor after the client has read all pages; subsequent change reads start after it.
- `GET /changes?after=…`: page committed changes in cursor order, including deletes, with a stable upper bound for each traversal. Return a distinct cursor-expired response when history was pruned; the client obtains a fresh manifest and reconciles using its prior baseline.
- `GET /files/metadata?path=…` and `GET /files/content?path=…&revision=…`: look up the current revision or stream a specific retained revision. Pin the revision when downloading from a manifest or change response so a concurrent write cannot substitute new bytes. If a referenced revision has expired, instruct the caller to refresh metadata.
- `PUT /files/content?path=…`: accept bytes, a digest, a required expected revision (or explicit create-only), and an idempotency key. A tombstone counts as absent for create-only; callers that previously observed a tombstone can pin its revision to distinguish intervening writes/deletes.
- `DELETE /files?path=…`: require an expected live revision and an idempotency key; publish a tombstone on success. A stale write or delete returns a conflict and current revision information. Replaying the same operation returns its previous result; reusing the key for different inputs is rejected.

## Upload and recovery

1. Validate permissions, bounds, path, and input metadata. Reserve a unique R2 key for the logical operation via the Durable Object; scope receipts to caller/workspace. If a retry overlaps an in-flight attempt, use a distinct reservation/key or ask it to retry. Never let two attempts replace each other’s stored bytes.
2. Store the object in R2 and verify the bytes. Then ask the Durable Object to finalize the reservation. Finalization verifies that the reservation is live and the expected revision and path constraints still hold, and commits metadata, the change, and the receipt together.
3. Interrupted uploads and stale writes leave no visible file version. Use unique keys, enforce reservation expiry, and mark a reservation abandoned before attempting cleanup so a stale upload cannot later publish an object scheduled for removal. Retry cleanup after in-flight uploads are past their deadline. Retain referenced objects through the advertised history/snapshot window and never delete an object visible from retained metadata.
4. Document retry and retention windows. Clients retry the same logical request with the same key within the receipt window; beyond the window, re-read and reconcile before making another mutation. Initially, retain committed history and referenced bytes while measuring usage; ship pruning only with snapshot expiry and cursor recovery exercised end to end.

## Cloud agents

A Worker agent handles an event or a bounded job: read metadata, fetch a pinned revision, and issue a conditional write or delete through the same API as devices. Persist a cursor or enqueue jobs only if it needs durable incremental processing; checkpoint after work is complete and give retried writes stable idempotency keys. Scope service credentials to the workspace and minimum required operations. Use another runtime, such as a Linux VM, when the job needs a persistent local filesystem, bigger transfers, or long-running computation. Reuse the native CLI there. Build a separate Worker-compatible Rust/Wasm module only if an agent has enough shared logic to justify a second runtime adapter.

## Acceptance cases

Test two writers racing on the same expected revision, lost success responses, idempotency-key mismatches, truncated or corrupt transfers, expired reservations, paginated snapshots during live writes, and cross-workspace authorization. Run critical tests against deployed Worker, Durable Object, and R2 bindings as well as local development tooling.
