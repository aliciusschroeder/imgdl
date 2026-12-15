# Research Findings

## Codebase Research

### Project Structure

The project is a Cargo workspace at `/rust/dl-images/` with three crates:

```
crates/
├── core/       (imgdl_core) - Core download engine
├── python/     (imgdl_python) - PyO3 bindings
└── wasm/       (imgdl_wasm) - WebAssembly bindings (deferred)
```

### Current State

**All three crates are scaffolding only** — placeholder `hello()` and `add()` functions with basic tests. No real implementation exists yet.

**Core crate (`crates/core`):**
- Edition 2021, no dependencies yet (all planned deps need to be added)
- Tests are inline with `#[cfg(test)] mod tests` using `assert_eq!`
- No integration test directory, no async test utilities, no mocking libraries

**Python crate (`crates/python`):**
- PyO3 0.28 with `abi3-py310` (stable ABI for Python 3.10+)
- Uses `pyo3-stub-gen` for `.pyi` type stub generation
- Build via maturin, Python venv managed by `uv`
- Module name exposed to Python: `imgdl`

**WASM crate (`crates/wasm`):**
- `wasm-bindgen = "0.2"`, deferred for now

### Build & Tooling

**Makefile targets:**
- `make test` → `cd crates/core && cargo test`
- `make build-python` → stub gen + maturin build
- `make build-wasm` → wasm-pack build
- `make setup` → uv venv, wasm target, wasm-pack install

**Release profile:** `opt-level = "s"` + `lto = true` (size-optimized for container deployment)

**No CI/CD, clippy/rustfmt config, or pre-commit hooks.**

### Planning Documents

Detailed planning already exists:
- `planning/requirements.md` — high-level requirements
- `planning/deep_project_interview.md` — design decision rationale
- `planning/project-manifest.md` — two-split plan (core first, python second)
- `planning/01-core-download-engine/spec.md` — detailed core spec
- `planning/02-python-bindings/spec.md` — python bindings spec

---

## Web Research

### Topic 1: hyper HTTP/2 Client Patterns

#### Establishing an HTTP/2 Connection

The canonical pattern with hyper 1.x:

```rust
use hyper::client::conn::http2;
use hyper_util::rt::{TokioExecutor, TokioIo};

// After TLS handshake:
let io = TokioIo::new(tls_stream);
let (sender, conn) = http2::handshake(TokioExecutor::new(), io).await?;

// CRITICAL: Connection future must be polled continuously
tokio::task::spawn(async move {
    if let Err(e) = conn.await {
        eprintln!("HTTP/2 connection error: {:?}", e);
    }
});
```

**Key crates in the stack:**
- `hyper` — HTTP protocol implementation
- `hyper-util` — `TokioExecutor` and `TokioIo` adapters
- `h2` — Low-level HTTP/2 framing (used by hyper internally)
- `http-body-util` — Body utilities (`Empty`, `Full`, `BodyExt`)

#### HTTP/2 Multiplexing

**`SendRequest` is `Clone`.** This is the key mechanism for concurrent requests over a single connection. Clone the handle and distribute to separate Tokio tasks:

```rust
let sender1 = sender.clone();
let sender2 = sender.clone();
// Each can send_request concurrently — h2 multiplexes as interleaved frames
```

`poll_ready()` respects `MAX_CONCURRENT_STREAMS` — waits if limit is reached.

#### Connection Pooling

HTTP/2 spec recommends 1 connection per host, but for high throughput:
- A single connection can bottleneck at `MAX_CONCURRENT_STREAMS` or TCP-level congestion
- `h2` exposes `current_max_send_streams()` to detect capacity
- Real-world benchmarks: 2x throughput with 4 connections and 256 concurrent streams

**Recommendation:** Build a custom connection pool that opens additional connections when stream capacity is exhausted.

#### Builder Configuration

Key tuning options on `hyper::client::conn::http2::Builder`:

| Method | Recommendation |
|--------|---------------|
| `adaptive_window(true)` | Enable for automatic flow control tuning |
| `initial_stream_window_size(u32)` | 2 MB for image payloads |
| `initial_connection_window_size(u32)` | 4 MB for connection level |
| `keep_alive_interval(Duration)` | 10s — critical for gVisor (see below) |
| `keep_alive_timeout(Duration)` | 20s default is fine |
| `max_send_buf_size(usize)` | Match to typical image size |

#### Body Handling

For small images (<500kB), collecting the full body is acceptable:
```rust
let bytes = body.collect().await?.to_bytes();
```

For memory efficiency, stream chunks directly to disk:
```rust
while let Some(frame) = body.frame().await {
    if let Some(data) = frame.data_ref() {
        file.write_all(data).await?;
    }
}
```

**Sources:**
- [hyper GitHub Discussion #3605](https://github.com/hyperium/hyper/discussions/3605)
- [hyper Issue #3623 — HTTP/2 Max Streams aware pooling](https://github.com/hyperium/hyper/issues/3623)
- [h2::client::SendRequest docs](https://docs.rs/h2/latest/h2/client/struct.SendRequest.html)

---

### Topic 2: rustls + tokio-rustls ALPN Setup

#### Manual Configuration

```rust
use tokio_rustls::rustls;
use tokio_rustls::TlsConnector;

let mut root_cert_store = rustls::RootCertStore::empty();
root_cert_store.extend(webpki_roots::TLS_SERVER_ROOTS.iter().cloned());

let mut config = rustls::ClientConfig::builder()
    .with_root_certificates(root_cert_store)
    .with_no_client_auth();

// ALPN: prefer h2, fallback to http/1.1
config.alpn_protocols = vec![b"h2".to_vec(), b"http/1.1".to_vec()];

let connector = TlsConnector::from(Arc::new(config));
```

For HTTP/2-only mode: `config.alpn_protocols = vec![b"h2".to_vec()];`

#### hyper-rustls Crate

Higher-level integration is available via `hyper-rustls`:
```rust
let https = HttpsConnectorBuilder::new()
    .with_webpki_roots()
    .https_only()
    .enable_http2()
    .build();
```

**Important:** When using `.with_tls_config(custom_config)`, ALPN protocols must be empty — hyper-rustls sets them based on `.enable_http*()` calls.

#### Certificate Handling

| Crate | Use When |
|-------|----------|
| `webpki-roots` | **Best for containers** — embeds Mozilla CAs at compile time, no host dependency |
| `rustls-native-certs` | Need to respect per-machine CA policies |
| `rustls-platform-verifier` | End-user desktop applications |

**Recommendation for Modal deployment: `webpki-roots`** — static embedding avoids filesystem access under gVisor.

#### Crypto Backend

- **`ring`** — Pure-Rust friendly, well-audited, minimal build complexity
- **`aws-lc-rs`** — AWS BoringSSL fork, faster TLS handshakes, may need C compiler

**Recommendation:** `ring` for simpler builds in constrained environments.

#### Direct hyper vs hyper-rustls

**Use hyper directly** (recommended for this project) when you need:
- Custom connection pooling (multiple HTTP/2 connections per host)
- Per-connection flow control tuning
- Direct control over stream multiplexing via `SendRequest::clone()`

**Sources:**
- [rustls ClientConfig docs](https://docs.rs/rustls/latest/rustls/client/struct.ClientConfig.html)
- [hyper-rustls GitHub](https://github.com/rustls/hyper-rustls)
- [webpki-roots GitHub](https://github.com/rustls/webpki-roots)

---

### Topic 3: gVisor + Tokio Compatibility

#### Syscall Support

All epoll syscalls have **full support** in gVisor (amd64):
- `epoll_create`, `epoll_create1`, `epoll_ctl`, `epoll_wait`, `epoll_pwait` — all Full
- `socket`, `connect`, `accept4`, `sendto`, `recvfrom` — all Full

**io_uring is NOT usable** — `io_uring_register` is unimplemented. Standard Tokio (which uses mio → epoll) works correctly.

#### Known Issues

**1. Missing `EPOLLHUP` events on remote close (Issue #7331)**
- gVisor doesn't correctly generate `EPOLLHUP` when a server closes a connection
- Can cause zombie connections, resource leaks, framework-level hanging
- **Mitigation:** Use HTTP/2 keep-alive PINGs (`keep_alive_interval`) to actively detect dead connections

**2. `epoll_wait()` delays with outbound async traffic (Issue #9816)**
- Affects GCP with gVNIC drivers only, and only outbound traffic
- For an image downloader (inbound/GET traffic), this should not apply

#### gVisor Networking Performance

- gVisor runs its own userspace network stack (**netstack**), not the kernel TCP stack
- TCP window sizes capped at half the TCP receive buffer (~512 KB default)
- Expect ~30% network throughput reduction vs bare metal
- 2022 buffer pooling optimization reduced memory allocations by 99%

**Performance workarounds:**
1. Increase TCP buffer sizes if possible
2. Use multiple HTTP/2 connections to work around per-connection throughput limits
3. Ensure GSO is enabled (for kernels >= 4.14.77)
4. Systrap platform (default since mid-2023) improves syscall-heavy workloads

#### Modal-Specific

- Modal uses gVisor for all compute jobs (multi-tenant security)
- Modal's own worker runtime is written in Rust — Rust + gVisor is validated at their scale
- Networking uses netstack (not host networking)

**Recommendations for Modal deployment:**
1. Standard Tokio with epoll — works correctly
2. Configure HTTP/2 keep-alive PINGs — critical for EPOLLHUP workaround
3. Use `webpki-roots` — avoids filesystem overhead under gVisor
4. Consider multiple HTTP/2 connections per host — netstack throughput limits
5. Do NOT use `tokio-uring`

**Sources:**
- [gVisor syscall compatibility](https://gvisor.dev/docs/user_guide/compatibility/linux/amd64/)
- [gVisor Issue #7331 — EPOLLHUP](https://github.com/google/gvisor/issues/7331)
- [gVisor Issue #9816 — epoll_wait delays](https://github.com/google/gvisor/issues/9816)
- [gVisor Networking Architecture](https://gvisor.dev/docs/architecture_guide/networking/)
- [Modal Security Docs](https://modal.com/docs/guide/security)

---

## Recommended Dependencies

```toml
[dependencies]
hyper = { version = "1", features = ["client", "http2"] }
hyper-util = { version = "0.1", features = ["tokio", "http2"] }
http = "1"
http-body-util = "0.1"
bytes = "1"
tokio = { version = "1", features = ["full"] }
tokio-rustls = "0.26"
rustls = { version = "0.23", default-features = false, features = ["ring", "tls12"] }
rustls-pki-types = "1"
webpki-roots = "0.26"
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

## Testing Considerations

- Current tests use inline `#[cfg(test)] mod tests` with `assert_eq!`
- Async tests will need `#[tokio::test]`
- No integration test directory exists yet — will need `tests/` directory
- Consider `wiremock` or similar for HTTP mock server in tests
- No property-based testing or mocking libraries installed
