# Architecture

## The two crates, and why the line is where it is

```
                      python/imgdl/__init__.py      public API, __all__, docstrings
                                 │
                                 ▼
   crates/imgdl-py       ┌───────────────────┐      PyO3: type conversion,
   (thin, ~850 LOC)      │  Config           │      error mapping, GIL release,
                         │  DownloadResult   │      process-global runtime
                         │  download_images  │
                         └─────────┬─────────┘
                                   │  imgdl_core::Downloader
                                   ▼
   crates/imgdl-core     ┌───────────────────────────────────────────┐
   (all logic, ~4.2k)    │ orchestrator  batching, concurrency caps  │
                         │ pool          per-host connection reuse   │
                         │ transport     HTTP/2 multiplex, h1 fall-  │
                         │               back, streaming body reads  │
                         │ dns           in-process cache with TTL   │
                         │ tls           rustls + webpki roots       │
                         │ retry         backoff, classification     │
                         │ output        naming, validation, write,  │
                         │               metadata, summary           │
                         └───────────────────────────────────────────┘
```

`imgdl-core` has no `pyo3` dependency. That is the point: `cargo nextest run
--workspace` never needs a Python interpreter, `cargo llvm-cov` produces numbers
about real logic rather than about binding boilerplate, and the engine stays
usable from a plain Rust binary or a future WASM target.

`imgdl-py` does four things and nothing else: convert a `Config` in and a
`DownloadResult` out, map errors to Python exception types, release the GIL
around the blocking call, and own the process-global Tokio runtime.

## Request path

1. `download_images(urls, output_dir, config)` validates the input and converts
   `Config` to `imgdl_core::Config`.
2. The GIL is released (`py.detach`) for the entire batch — this is why the
   caller can hold other Python threads doing useful work.
3. `Downloader::download_batch` resolves hosts through the DNS cache, acquires
   per-host and global concurrency permits, and dispatches.
4. Each request goes over a pooled HTTP/2 connection where the origin supports
   it (multiplexed, so ~10 hosts need ~10 sockets, not 10 000), falling back to
   HTTP/1.1 otherwise.
5. Response bodies stream into a pre-allocated buffer and are written straight
   to disk. No intermediate `bytes` objects, no copy per chunk.
6. Results come back in **input order**, one per URL, whatever the completion
   order was.

## Process-global state, and its consequence

Both the Tokio runtime and the `Downloader` live in `OnceLock`s in
`crates/imgdl-py/src/runtime.rs`. The first call wins; later calls with a
different `runtime_threads` (or a different pool configuration) log a warning
via `tracing` and reuse the existing instance.

This is a deliberate trade — it avoids rebuilding a thread pool and dropping
warm connections on every call, which is the dominant cost for the intended
workload (many short batches from a long-lived worker process). The cost is
that configuration is effectively first-call-wins. Callers who need different
settings need different processes.

## Environment constraints

The target deployment is Modal, which runs gVisor. That rules out `io_uring`
and other post-4.4 kernel features, and makes syscall count matter more than it
would on bare metal — hence the emphasis on batching, buffer reuse, and
epoll-based readiness (via mio/tokio) rather than newer async I/O interfaces.

## Where to change what

| You want to change… | Go to |
| --- | --- |
| retry policy, backoff | `crates/imgdl-core/src/retry.rs` |
| how many sockets per host | `crates/imgdl-core/src/pool.rs` |
| HTTP version negotiation, body reads | `crates/imgdl-core/src/transport.rs` |
| filename strategies | `crates/imgdl-core/src/output/naming.rs` |
| what counts as a valid image | `crates/imgdl-core/src/output/validation.rs` |
| the shape of `summary.json` | `crates/imgdl-core/src/output/summary.rs` |
| a new Python-visible option | `crates/imgdl-py/src/config.rs`, then `just stubs` |

The original design record — specs, interviews, section-by-section plans and
code reviews — is preserved under [`planning/`](planning/).
