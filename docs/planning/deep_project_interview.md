# Deep Project Interview Transcript

## Project Summary

High-performance Rust HTTP/2 image downloader with Python bindings (PyO3). Downloads many small (<500kB) images from ~10 hosts as fast as possible. Runs on modal.com instances (gVisor, no io_uring).

## Interview Q&A

### Q1: Core Library Structure

**Question:** How do you think about the natural divisions within the core library?

**Answer:** Three layers — connection/transport layer, download orchestrator, and output/storage layer as separate conceptual units.

### Q2: WASM Priority

**Question:** What is the priority of the WASM/Cloudflare Workers binding?

**Answer:** Python first, WASM later. Focus on core + Python now; WASM is future work.

### Q3: Output Features Integration

**Question:** How important are output features (naming strategies, metadata, summary.json) relative to core download performance?

**Answer:** Integrated into core. Output strategies are tightly coupled to the download pipeline and should be planned together.

### Q4: HTTP Client Choice

**Question:** Use hyper directly or reqwest?

**Answer:** Hyper directly — for maximum control over HTTP/2 streams, connection lifecycle, and buffer management.

### Q5: Python API Pattern

**Question:** How will Python consume this library?

**Answer:** Batch function call — Python passes a list of URLs + config, Rust downloads all and returns results (e.g., `download_images(urls, config)`).

### Q6: Output Target

**Question:** Where do downloaded images go?

**Answer:** Local filesystem — write images to a directory on disk.

### Q7: TLS Stack

**Question:** rustls vs OpenSSL?

**Answer:** No preference — whichever works best with hyper + HTTP/2 in the gVisor environment.

### Q8: Error Handling

**Question:** When one image fails in a batch, what should happen?

**Answer:** Continue + report — skip failed downloads, continue the batch, return per-URL success/failure results.

### Q9: Batch Size

**Question:** How many images per batch?

**Answer:** Hundreds (100-999 images per batch call).

## Key Decisions Captured

- **Stack:** Tokio + Hyper (direct) + rustls (recommended for pure-Rust, no system deps)
- **API:** Batch-oriented: `download_images(urls: List[str], output_dir: str, config: Optional[Config]) -> List[Result]`
- **Error model:** Per-URL success/failure reporting, no batch abort
- **Output:** Filesystem-only, with configurable naming strategies and optional metadata
- **Concurrency:** Designed for hundreds of concurrent small downloads across ~10 hosts
- **Platform:** gVisor on modal.com — epoll-based Tokio, no io_uring
- **Scope:** Core + Python bindings now; WASM deferred

## Architectural Observations

1. **Three conceptual layers in core** (transport, orchestration, output) but tightly integrated — output is part of the download pipeline, not a separate subsystem.
2. **Hyper direct usage** adds complexity (vs reqwest) but gives needed control over HTTP/2 stream multiplexing and buffer management.
3. **gVisor constraint** primarily affects runtime choice (epoll over io_uring) and should be validated early.
4. **Python binding** is a distinct concern: bridging Rust async to Python's sync/async world, GIL management, and result marshalling.
