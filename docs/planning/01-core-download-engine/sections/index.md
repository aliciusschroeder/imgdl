<!-- PROJECT_CONFIG
runtime: rust-cargo
test_command: cd crates/core && cargo test
END_PROJECT_CONFIG -->

<!-- SECTION_MANIFEST
section-01-setup
section-02-dns
section-03-tls
section-04-output
section-05-pool
section-06-transport
section-07-orchestrator
section-08-integration
END_MANIFEST -->

# Implementation Sections Index

## Dependency Graph

| Section | Depends On | Blocks | Parallelizable With |
|---------|------------|--------|---------------------|
| section-01-setup | - | all others | - |
| section-02-dns | 01 | 05, 07 | 03, 04 |
| section-03-tls | 01 | 05, 07 | 02, 04 |
| section-04-output | 01 | 07, 08 | 02, 03 |
| section-05-pool | 02, 03 | 06, 07 | - |
| section-06-transport | 05 | 07 | - |
| section-07-orchestrator | 02, 03, 04, 05, 06 | 08 | - |
| section-08-integration | all | - | - |

## Execution Order

1. **Batch 1:** section-01-setup (no dependencies)
2. **Batch 2:** section-02-dns, section-03-tls, section-04-output (parallel — all depend only on 01)
3. **Batch 3:** section-05-pool (depends on 02 + 03)
4. **Batch 4:** section-06-transport (depends on 05)
5. **Batch 5:** section-07-orchestrator (depends on all above)
6. **Batch 6:** section-08-integration (depends on all above)

## Section Summaries

### section-01-setup
**Plan sections:** 3 (Module Structure), 4 (Dependencies), 5 (Core Types)

Project scaffolding: add all dependencies to Cargo.toml, create module structure, implement Config struct with defaults, NamingStrategy enum, DownloadResult/DownloadOutcome/DownloadError types, and lib.rs with module declarations and re-exports. This is the foundation everything else builds on.

**Tests:** Config defaults, type derives (Debug, Clone, Serialize), Display impl for DownloadError.

### section-02-dns
**Plan sections:** 6 (DNS Cache)

Async DNS resolver with HashMap-based cache and TTL. Uses `tokio::net::lookup_host()` with `tokio::sync::RwLock` for concurrent access. Includes negative caching (30s TTL for failures) to prevent thundering herd on bad hostnames.

**Tests:** Cache hit/miss, TTL expiry, negative caching, concurrent resolve safety.

### section-03-tls
**Plan sections:** 7 (TLS Configuration)

Factory function that creates a shared `Arc<rustls::ClientConfig>` with ALPN `["h2", "http/1.1"]`, webpki-roots certificate store, and ring crypto backend. Protocol detection helper for checking negotiated ALPN after handshake.

**Tests:** ALPN protocols correct, root store non-empty, no client auth.

### section-04-output
**Plan sections:** 12 (Naming), 13 (Validation), 14 (Writer), 15 (Metadata), 16 (Summary)

All output-layer modules: filename generation (4 naming strategies + collision handling with atomic create_new), content validation (zero-byte, content-length mismatch), async file writing, per-file JSON metadata sidecars (with chrono timestamps), and batch summary.json generation.

**Tests:** Each naming strategy, magic byte detection, collision handling, validation checks, metadata/summary JSON structure.

### section-05-pool
**Plan sections:** 8 (Connection Pool)

Per-host connection pool with `tokio::sync::Mutex` (not RwLock) for race-free acquire-or-create. Supports both HTTP/2 (SendRequest clone, multiplexing) and HTTP/1.1 (exclusive checkout). Auto-scales connections per host up to configurable limit. HTTP/2 builder configured with adaptive_window, keep_alive_interval (gVisor EPOLLHUP workaround), and stream_window_size from config. Uses Notify for waiters when pool is full.

**Tests:** Connection creation, HTTP/2 sender cloning, HTTP/1.1 exclusive checkout, auto-scaling, dead connection removal, no TOCTOU race under concurrent access.

### section-06-transport
**Plan sections:** 9 (Request Execution), 10 (Retry Logic)

Single-request execution with proper headers (Host, User-Agent, Accept: image/*), timeout wrapping, HTTP redirect following (up to max_redirects hops including cross-host redirects), and response body collection. Retry wrapper with exponential backoff + jitter for transient errors (429, 503, timeout, connection failure). Critical: retry re-acquires connections from pool on each attempt.

**Tests:** Request headers, redirect following, TooManyRedirects, timeout, retry for each error type, non-retry for permanent errors, backoff timing, connection re-acquisition on retry.

### section-07-orchestrator
**Plan sections:** 11 (Batch Orchestration), 17 (Tracing), 18 (Public API)

The Downloader struct owning pool/dns/tls/config, and the download_batch() method. URL deduplication with IndexMap, dual-semaphore concurrency control (global + per-host), fan-out via JoinSet, result ordering to match input, batch timeout support, and tracing instrumentation (span hierarchy: batch → download → dns/connect/request/write).

**Tests:** Empty batch, single/multiple downloads, input order preservation, dedup behavior, concurrency limits, batch timeout, error isolation, Downloader reuse across batches.

### section-08-integration
**Plan sections:** 20 (Testing Strategy — Integration Tests)

End-to-end integration tests using wiremock (HTTP/1.1) and in-process hyper HTTP/2 server. Full batch download verification, retry sequences, redirect chains, all naming strategies, metadata/summary output, batch timeout behavior, and Downloader connection reuse.

**Tests:** All integration test scenarios from the TDD plan.
