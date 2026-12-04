# TypeScript Sync Daemon — Deferred / Not in Architecture

This document replaces the earlier TypeScript daemon proposal. The project will not build a second TypeScript sync engine or client daemon.

The sync algorithm and native client workflows belong in the shared Rust `sync_core` library and Rust CLI/daemon described in [rust_daemon.md](rust_daemon.md). Android uses Kotlin for its Storage Access Framework integration and WorkManager scheduling, with the shared Rust engine behind a narrow JNI interface. Cloudflare uses TypeScript Workers for the server API and can use a thin request-driven API client for bounded cloud-agent tasks; it does not run the native CLI or a persistent sync daemon.

Revisit a TypeScript client implementation only if Rust cannot be supported on a required target or a concrete product need justifies maintaining a second engine. A Worker-compatible Rust/Wasm adapter is also deferred; it is not equivalent to compiling the native CLI for Workers.
