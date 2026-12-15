<!-- SPLIT_MANIFEST
01-core-download-engine
02-python-bindings
END_MANIFEST -->

# Project Manifest: imgdl — High-Performance Rust Image Downloader

## Overview

This project builds a high-performance HTTP/2 image downloader in Rust, consumed primarily via Python bindings (PyO3). It targets modal.com instances running gVisor, downloading hundreds of small (<500kB) images from ~10 hosts per batch.

## Splits

### 01-core-download-engine

**Purpose:** The foundational Rust library implementing the entire download pipeline — from DNS resolution through HTTP/2 connection management to file output.

**Scope:**
- DNS caching (in-memory, per-host)
- TLS/ALPN setup for HTTP/2 negotiation (rustls recommended)
- HTTP/2 connection management using hyper directly (not reqwest)
- Connection pooling to a limited number of hosts (~10)
- Buffer management with pre-allocated buffers to minimize copying
- Concurrency/pipeline depth control per connection
- Batch download orchestration for hundreds of URLs
- Per-URL error handling (continue + report model)
- File output to local filesystem with configurable naming strategies (URL-based, sequential, content hash, file header)
- Optional per-file metadata JSON
- Optional summary.json with performance metrics and per-file logs
- Configuration types for all tunable parameters

**Key Constraints:**
- Must run on gVisor (modal.com) — no io_uring, use epoll-based Tokio
- Use hyper directly for maximum control over HTTP/2 streams and buffer management
- Small images (<500kB), so optimize for request throughput over transfer speed

**Crate:** `crates/core` (imgdl_core)

---

### 02-python-bindings

**Purpose:** PyO3 wrapper exposing the core download engine to Python with a batch-oriented API.

**Scope:**
- Batch API: `download_images(urls, output_dir, config) -> List[Result]`
- Configuration exposure: buffer sizes, pipeline depth, connection pool size, naming strategy
- Bridging Tokio async runtime to Python (GIL management)
- Result marshalling: per-URL success/failure with error details
- Type stubs via pyo3-stub-gen for IDE support

**Key Constraints:**
- Python ABI3 stable ABI (py310+) already configured
- Batch-oriented (not streaming/async from Python's perspective)
- Must handle GIL release during Rust async execution

**Crate:** `crates/python` (imgdl_python)

**Depends on:** 01-core-download-engine (needs core API types and download function signatures)

---

## Dependencies

```
01-core-download-engine
         |
         | (types: Config, DownloadResult, NamingStrategy)
         | (APIs: download_batch function)
         v
02-python-bindings
```

**Dependency type:** APIs + types — Python bindings wrap core's public API directly.

## Execution Order

1. **01-core-download-engine** — Must be planned and implemented first. This is the foundation.
2. **02-python-bindings** — Can be planned in parallel (interface contract is clear), but implementation depends on core's public API being defined.

## Cross-Cutting Concerns

- **Error types:** Core defines error types that Python bindings must translate to Python exceptions or result objects.
- **Configuration:** Core defines config structs that Python bindings expose as Python dataclasses or dicts.
- **gVisor compatibility:** Primarily a core concern, but Python bindings should document any deployment constraints.

## Deferred Work

- **WASM bindings** (`crates/wasm`): Deferred per user decision. Can be planned later using `/deep-plan` once core is stable.

## Next Steps

```bash
/deep-plan @planning/01-core-download-engine/spec.md
/deep-plan @planning/02-python-bindings/spec.md
```
