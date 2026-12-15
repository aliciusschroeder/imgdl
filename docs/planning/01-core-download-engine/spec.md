# Core Download Engine — spec.md

## Overview

Build the foundational Rust library (`crates/core`, `imgdl_core`) implementing a high-performance HTTP/2 image downloader. Downloads hundreds of small (<500kB) images from ~10 hosts per batch, writing results to the local filesystem.

**Reference:** See `planning/requirements.md` for full project requirements.
**Interview context:** See `planning/deep_project_interview.md` for decision rationale.

## Architecture

Three conceptual layers, tightly integrated within a single crate:

### 1. Transport Layer
- **HTTP/2 with hyper (direct):** Use `hyper` and `hyper-util` directly (not reqwest) for maximum control over HTTP/2 stream multiplexing, connection lifecycle, and buffer management.
- **TLS/ALPN:** Use rustls (recommended — pure Rust, no system dependencies, future WASM compatibility). Must negotiate HTTP/2 via ALPN.
- **DNS caching:** In-memory DNS cache to avoid repeated lookups for the same ~10 hosts. Simple HashMap with TTL.
- **Connection pooling:** Maintain persistent HTTP/2 connections per host. HTTP/2 multiplexes requests over a single connection, so pool size per host is small (1-2 connections).

### 2. Orchestration Layer
- **Batch download function:** Core public API: accepts a list of URLs + config, orchestrates concurrent downloads, returns per-URL results.
- **Concurrency control:** Configurable pipeline depth (max concurrent requests per connection and globally). Semaphore-based backpressure.
- **Error handling:** Per-URL error reporting. Failed downloads do not abort the batch. Errors include HTTP status errors, timeouts, connection failures, and write errors.
- **HTTP/1.1 fallback:** If a host doesn't support HTTP/2, fall back to HTTP/1.1 gracefully.

### 3. Output Layer
- **Filesystem writing:** Write downloaded images directly to a specified output directory.
- **Naming strategies** (configurable):
  - URL-based (derived from the URL path)
  - Sequential numbering
  - Content hash (hash of the image bytes)
  - File header detection (infer extension from magic bytes)
- **Per-file metadata:** Optionally write a `.json` sidecar per image with headers, content hash, URL, timing, etc.
- **Summary.json:** Optionally write a batch summary including: configuration used, performance metrics (total time, per-host stats), and per-file success/failure logs.

## Configuration

Expose a configuration struct with sensible defaults for all tunable parameters:
- Buffer size (for pre-allocated download buffers)
- Pipeline depth (max concurrent requests per connection / globally)
- Connection pool size per host
- DNS cache TTL
- Naming strategy selection
- Enable/disable per-file metadata
- Enable/disable summary.json
- Timeout settings (connect, request, total batch)

## Key Constraints

- **gVisor (modal.com):** Must use epoll-based Tokio. No io_uring. No Linux kernel features above 4.4. Be mindful of gVisor's syscall wrapping overhead.
- **Memory efficiency:** Pre-allocate buffers, minimize copying. Write directly from network socket into pre-allocated buffer, then to disk. This is a primary reason for using Rust over Python.
- **Small images (<500kB):** Optimize for request throughput (many small requests) over transfer speed (large files). HTTP/2 multiplexing is key.
- **~10 hosts:** Connection pooling targets a small number of hosts. DNS cache is simple.

## Dependencies & Crate Ecosystem

Expected dependencies (to be validated during deep planning):
- `tokio` (async runtime, epoll-based)
- `hyper` + `hyper-util` (HTTP/2 client)
- `rustls` + `tokio-rustls` (TLS with ALPN)
- `http` (HTTP types)
- `bytes` (buffer management)
- `serde` + `serde_json` (config, metadata, summary serialization)

## Public API Surface

The core crate must expose at minimum:
- `Config` struct (with builder pattern or defaults)
- `DownloadResult` enum/struct (per-URL success/failure with metadata)
- `NamingStrategy` enum
- `async fn download_batch(urls: &[&str], output_dir: &Path, config: &Config) -> Vec<DownloadResult>` (or similar)

These types will be consumed by `crates/python` (PyO3 bindings).

## What This Split Does NOT Cover

- Python bindings (see `02-python-bindings/spec.md`)
- WASM bindings (deferred)
- Integration testing with the Python wrapper
