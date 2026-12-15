I want to build a custom High-Performance Rust client utilizing HTTP/2 Multiplexing using Tokio and Hyper. The library will be consumed via a Python binding (PyO3) and potentially a WebAssembly binding for use in Cloudflare workers or other WASM environments. The main use case is downloading many small (<500kB) images from a limited number (~10) of hosts as fast as possible.

**Known Limitation:** Code will run on modal.com instances, which use gVisor. This means, we can't use features that require Linux Kernel >4.4 (e.g., io_uring) and should always be mindful about gVisor wrapping.

**Why Rust?** We need strict control over memory buffers to minimize copying. In Python, every chunk creates a bytes object. In Rust, you can write directly from the network socket into a pre-allocated buffer or directly to the destination.

**Mitiagte gVisor overhead**: Rust’s epoll implementation (via mio/tokio) is as close to the metal as you get in gVisor (Syscall Batching).

## Optimizations

- **DNS Caching**: Implement a simple in-memory DNS cache to avoid repeated lookups for the same hosts.
- **Connection Pooling**: Maintain a pool of persistent HTTP/2 connections to each host.
- **Buffer Tuning**: Allow users to configure buffer sizes for optimal performance based on their specific use case.
- **Pipeline Depth Control**: Implement a mechanism to control the number of concurrent requests per connection to avoid overwhelming the server or client resources.

## Project Setup

- `./crates/core`: Core library implementing the download logic, connection management, DNS Caching, buffer management, etc.
- `crates/python`: Python bindings using PyO3 to expose the core functionality to Python users (where this client will mainly be used).
- `crates/wasm`: WebAssembly bindings for potential use in Cloudflare workers or other WASM environments.


## Features
- Allow specifying options like buffer sizes, pipeline depth, and connection pool size.
- Support for both HTTP/2 and HTTP/1.1 (fallback).
- Optionally save summary.json including used options, performance metrics, and per-file logs.
- Configurable file naming strategies: based on URL, sequential numbering, based on content hash, based on file header, etc.
- Optionally storing per-file metadata (e.g., headers, content hash) in a separate JSON file for later analysis.