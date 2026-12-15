# Section 05: Connection Pool (`pool.rs`)

## Implementation Status: COMPLETE

## Overview

This section implements the per-host connection pool that manages persistent HTTP/2 (and HTTP/1.1 fallback) connections. The pool is keyed by `(host, port)`, supports auto-scaling connections per host, and is designed for concurrent access from many Tokio tasks. It is the central resource management layer of the download engine.

## Dependencies on Other Sections

- **section-01-setup**: Provides `Config`, `DownloadError`, and all Cargo.toml dependencies (hyper, hyper-util, tokio-rustls, rustls, etc.)
- **section-02-dns**: Provides `DnsCache` for hostname resolution during connection establishment
- **section-03-tls**: Provides `build_tls_config()` which returns the `Arc<rustls::ClientConfig>` used by the pool for TLS handshakes

All three sections must be implemented before this one.

## File to Create

`/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/pool.rs`

Also update `/home/alec/github-projects/project-m/rust/dl-images/crates/core/src/lib.rs` to add `mod pool;`.

## Tests First

All tests go in a `#[cfg(test)] mod tests` block at the bottom of `pool.rs`. These tests validate the pool's connection management, auto-scaling, protocol handling, and concurrency safety.

```rust
#[cfg(test)]
mod tests {
    use super::*;

    // Test: acquire() for a new host creates a connection
    //
    // Set up a pool backed by a local TCP+TLS listener (or a mock).
    // Call acquire() for a host not yet in the pool. Verify that a
    // PooledConnection is returned and the host now has an entry in host_pools.

    // Test: acquire() for an existing HTTP/2 host returns a cloned sender
    //
    // After establishing one HTTP/2 connection to a host, call acquire()
    // again. Verify the same HostPool entry is reused (no new TCP connection)
    // and the returned SendRequest handle works independently.

    // Test: acquire() opens a new connection when all HTTP/2 connections
    // are at stream capacity
    //
    // Simulate a situation where poll_ready() on the existing sender
    // returns Pending (stream capacity exhausted). Call acquire() and verify
    // a second connection is opened to the same host.

    // Test: acquire() respects connections_per_host limit
    //
    // Set connections_per_host to 2. Exhaust both connections' stream capacity.
    // Call acquire() again and verify it waits (via Notify) rather than
    // opening a third connection.

    // Test: acquire() waits (via Notify) when pool is full and all
    // connections are busy
    //
    // With connections_per_host = 1 and the single connection at capacity,
    // spawn a task that calls acquire() (it should block). Signal the Notify
    // from another task. Verify the waiting task eventually proceeds.

    // Test: dead HTTP/2 connection is removed from pool, new connection created
    //
    // Establish a connection, then shut down the backing server so the
    // connection dies. On the next acquire() or send_request() failure,
    // verify the dead connection is removed and a fresh one is created.

    // Test: HTTP/1.1 connection is checked out exclusively (not shared)
    //
    // When a host negotiates HTTP/1.1, verify that the SendRequest handle
    // is moved (not cloned) on checkout, preventing concurrent use of
    // the same connection.

    // Test: HTTP/1.1 connection is returned to pool after request completes
    //
    // Check out an HTTP/1.1 connection, complete a request, then return
    // the handle to the pool. Verify a subsequent acquire() reuses it
    // without opening a new TCP connection.

    // Test: concurrent acquire() calls don't exceed connections_per_host
    // (no TOCTOU race)
    //
    // Spawn many tasks that all call acquire() simultaneously for the
    // same host. Verify the total number of connections created never
    // exceeds connections_per_host, even under contention.

    // Test: HTTP/2 builder uses adaptive_window and keep_alive_interval
    //
    // Verify through the builder configuration (or by inspecting behavior)
    // that HTTP/2 connections have adaptive_window(true) and
    // keep_alive_interval(Some(Duration::from_secs(10))).

    // Test: HTTP/2 builder uses stream_window_size from config
    //
    // Create a pool with a custom stream_window_size (e.g., 1MB).
    // Verify the HTTP/2 builder is configured with
    // initial_stream_window_size matching the config value.
}
```

## Implementation Details

### Core Structs and Types

The pool module defines several structs that together manage persistent connections:

```rust
use std::collections::HashMap;
use std::sync::Arc;
use std::time::Duration;

use hyper::client::conn::http2;
use hyper::client::conn::http1;
use hyper_util::rt::TokioExecutor;
use tokio::net::TcpStream;
use tokio::sync::{Mutex, Notify};
use tokio_rustls::TlsConnector;

use crate::config::Config;
use crate::dns::DnsCache;
use crate::types::DownloadError;

/// Composite key for pool lookups.
type HostKey = (String, u16);

/// The negotiated protocol after TLS handshake.
enum NegotiatedProtocol {
    Http2,
    Http1,
}

/// A single pooled connection and its request sender.
struct PooledConnection {
    // For HTTP/2: wraps a Clone-able SendRequest handle
    // For HTTP/1.1: wraps a non-Clone SendRequest handle with availability tracking
}

/// Connections to a single host.
struct HostPool {
    protocol: NegotiatedProtocol,
    connections: Vec<PooledConnection>,
    /// Notifies waiters when a stream becomes available.
    notify: Arc<Notify>,
    /// Tracks in-flight connection creation to prevent over-scaling.
    opening_count: usize,
}

/// The connection pool, shared across all download tasks.
pub struct ConnectionPool {
    tls_config: Arc<rustls::ClientConfig>,
    dns_cache: Arc<DnsCache>,
    host_pools: Mutex<HashMap<HostKey, HostPool>>,
    config: Arc<Config>,
}
```

### PooledConnection Design

The `PooledConnection` struct must handle two fundamentally different connection types:

- **HTTP/2**: `hyper::client::conn::http2::SendRequest<impl Body>` is `Clone`. Multiple tasks can share the same connection by cloning the sender. Each clone represents an independent HTTP/2 stream on the same TCP connection. The pool checks stream capacity via `poll_ready()` before handing out clones.

- **HTTP/1.1**: `hyper::client::conn::http1::SendRequest<impl Body>` is NOT `Clone`. Each connection handles exactly one request at a time. The pool must track whether the connection is currently "checked out" (in use) or "idle" (available).

A practical approach is to use an enum internally:

```rust
enum ConnectionSender {
    H2(http2::SendRequest<hyper::body::Incoming>),
    H1(Option<http1::SendRequest<hyper::body::Incoming>>),
    // H1 uses Option: None means "checked out", Some means "idle"
}
```

Note: The body type for `SendRequest` should match what you send. Since GET requests use an empty body, the generic parameter will be the type returned by `http_body_util::Empty<bytes::Bytes>` or a similar body type. The exact parameterization will depend on the hyper 1.x API you are using. A common approach is to type-erase via `BoxBody` or use `Empty<Bytes>` directly.

### Connection Lifecycle

#### `pub async fn acquire(&self, host: &str, port: u16) -> Result<PoolHandle, DownloadError>`

The `acquire` method is the main entry point. It returns a `PoolHandle` that wraps a sender ready to issue requests.

1. Lock `self.host_pools` (this is a `tokio::sync::Mutex`, so `.lock().await`).
2. Look up `(host.to_string(), port)` in the map.
3. If no entry exists, mark `opening_count = 1` in a new `HostPool`, drop the lock, then call `open_connection()`. After the connection is established, re-lock and insert the connection. Return the sender.
4. If an entry exists:
   - **HTTP/2 path**: Iterate through `connections` looking for one where `poll_ready()` succeeds (has available stream capacity). If found, clone the `SendRequest` handle and return it. If none have capacity and `connections.len() + opening_count < config.connections_per_host`, increment `opening_count`, drop the lock, open a new connection, re-lock, insert it, decrement `opening_count`, and return the new sender.
   - **HTTP/1.1 path**: Look for a connection with `is_idle == true`. If found, mark it as checked out (set the `Option` to `None`) and return the sender. If all connections are busy and `connections.len() + opening_count < config.connections_per_host`, open a new one (same flow as above).
5. If the pool is at max connections and none are available, drop the lock, clone the `notify` Arc, then call `notify.notified().await`. When woken, re-lock and retry from step 2. Use a loop with a reasonable iteration bound.

The use of `tokio::sync::Mutex` (not `std::sync::Mutex`) is intentional: the lock is held across `.await` points only in the wait-for-notify path, which requires an async-aware mutex. The critical sections for lookup/insert are short and do not hold the lock across `.await`.

The use of `Mutex` (not `RwLock`) prevents TOCTOU races in the acquire-or-create path. With `RwLock`, two tasks could both read "no connection exists," upgrade to write, and both open connections, exceeding the limit.

#### `PoolHandle` Return Type

Define a `PoolHandle` that wraps the sender and, for HTTP/1.1 connections, holds a reference to the pool so it can return the sender when dropped:

```rust
pub struct PoolHandle {
    // Contains the sender (either H2 clone or H1 moved-out handle)
    // For H1: On drop or explicit return, puts the sender back into the pool
    // and signals the Notify
}
```

For HTTP/2, the handle is simpler because the sender is cloned and never needs to be "returned" -- stream capacity is freed when the individual request completes.

For HTTP/1.1, implement a `return_connection()` method (or use `Drop`) that re-inserts the sender into the pool and calls `notify.notify_one()` to wake a waiter.

#### `async fn open_connection(&self, host: &str, port: u16) -> Result<(PooledConnection, NegotiatedProtocol), DownloadError>`

This private method establishes a new TCP + TLS + HTTP connection:

1. **DNS resolution**: Call `self.dns_cache.resolve(host, port).await`. On failure, return `DownloadError::DnsResolutionFailed`.
2. **TCP connect**: Use `tokio::time::timeout(config.connect_timeout, TcpStream::connect(addr)).await`. Try addresses in order until one succeeds. On failure, return `DownloadError::ConnectionFailed`. On timeout, return `DownloadError::Timeout`.
3. **TLS handshake**: Create a `TlsConnector` from `self.tls_config.clone()`. Call `connector.connect(server_name, tcp_stream).await`. The `server_name` is constructed via `rustls_pki_types::ServerName::try_from(host)`. On failure, return `DownloadError::TlsError`.
4. **Protocol detection**: Check `tls_stream.get_ref().1.alpn_protocol()`:
   - `Some(b"h2")` -> HTTP/2
   - `Some(b"http/1.1")` or `None` -> HTTP/1.1
5. **HTTP handshake**:
   - **HTTP/2**: Call `hyper::client::conn::http2::handshake(TokioExecutor::new(), tls_stream).await`. This returns `(sender, connection)`. Spawn the connection driver: `tokio::spawn(async move { if let Err(e) = connection.await { tracing::error!(...) } })`. Return the sender.
   - **HTTP/1.1**: Call `hyper::client::conn::http1::handshake(tls_stream).await`. Same pattern -- spawn the connection driver, return the sender. Log a `tracing::warn!("HTTP/1.1 fallback for {host}")`.

### HTTP/2 Builder Configuration

When creating the HTTP/2 builder, apply these settings:

```rust
let mut builder = http2::Builder::new(TokioExecutor::new());
builder
    .initial_stream_window_size(config.stream_window_size)  // default 512KB
    .adaptive_window(true)
    .keep_alive_interval(Some(Duration::from_secs(10)))     // gVisor EPOLLHUP workaround
    .keep_alive_timeout(Duration::from_secs(20));
```

- `initial_stream_window_size`: Controls HTTP/2 flow control window for each stream. 512KB is appropriate for small image payloads.
- `adaptive_window(true)`: Lets hyper automatically tune the window size based on observed throughput.
- `keep_alive_interval`: Sends HTTP/2 PING frames every 10 seconds. Critical for detecting dead connections under gVisor, which has an EPOLLHUP bug where socket close events are not reliably delivered.
- `keep_alive_timeout`: If the peer does not acknowledge a PING within 20 seconds, the connection is considered dead.

### Dead Connection Detection

If a `send_request()` call (in `transport.rs`, the next section) returns an error indicating the connection is closed (e.g., hyper's "connection was not ready" or "connection reset"), the caller should:

1. Remove the dead connection from the pool.
2. The retry logic (in `transport.rs` / `retry.rs`) will re-acquire a connection, triggering a new `open_connection()`.

The keep-alive PINGs handle proactive dead connection detection for HTTP/2. For HTTP/1.1, dead connections are detected lazily on the next request attempt.

Provide a method on `ConnectionPool` for removing dead connections:

```rust
/// Remove a dead connection from the pool. Called by transport layer
/// when a request fails with a connection error.
pub async fn remove_dead_connection(&self, host: &str, port: u16, connection_id: usize) {
    // Lock, find the host pool entry, remove the connection by ID,
    // and notify waiters (the slot is now free for a new connection).
}
```

### Auto-Scaling Behavior

The pool starts with 0 connections per host (lazy initialization). The first `acquire()` opens 1 connection. Subsequent requests reuse that connection (HTTP/2) or wait for it to become idle (HTTP/1.1).

When all existing connections are at capacity (HTTP/2: all return Pending from `poll_ready()`; HTTP/1.1: all checked out), and `connections.len() + opening_count < connections_per_host`, a new connection is opened. The `opening_count` field prevents the TOCTOU race where multiple tasks simultaneously decide to open a new connection:

1. Task A checks: 1 connection, `connections_per_host` = 2, room for 1 more -> increments `opening_count` to 1
2. Task B checks: 1 connection + 1 opening = 2, at limit -> waits on Notify
3. Task A finishes opening, inserts connection, decrements `opening_count`

### Tracing

Add structured tracing to key pool operations:

- `tracing::debug_span!("connect", host = %host, port = %port)` around `open_connection()`
- `tracing::debug!("pool hit for {host}:{port}, reusing HTTP/2 connection")` on cache hit
- `tracing::debug!("opening new connection to {host}:{port}, current: {count}")` on scaling
- `tracing::warn!("HTTP/1.1 fallback for {host}:{port}")` when ALPN negotiates HTTP/1.1
- `tracing::warn!("dead connection removed for {host}:{port}")` on connection removal

### Module Declaration

Add to `lib.rs`:

```rust
mod pool;
```

The pool module is private -- it is consumed only by `orchestrator.rs` (section-07). The `ConnectionPool` struct and `PoolHandle` type are `pub` within the crate (i.e., `pub(crate)`) so the orchestrator and transport layers can use them, but they are not part of the public API exposed to library consumers.

### Key Design Decisions Summary

| Decision | Rationale |
|----------|-----------|
| `tokio::sync::Mutex` (not RwLock) | Prevents TOCTOU race in acquire-or-create; critical section is short |
| `opening_count` tracking | Prevents multiple tasks from simultaneously opening connections beyond limit |
| `Notify` for waiters | Efficient wake-up when a stream/connection becomes available |
| HTTP/2 sender is `Clone` | Multiple tasks share one TCP connection via multiplexed streams |
| HTTP/1.1 sender uses `Option` | Provides exclusive checkout semantics without additional synchronization |
| Keep-alive PINGs every 10s | gVisor EPOLLHUP workaround -- proactively detects dead connections |
| Lazy connection creation | No connections opened until first request for a host |
| `connections_per_host` default = 1 | Sufficient for HTTP/2 multiplexing; can scale up for high-throughput hosts |

---

## Implementation Notes (Post-Build)

### Files Created/Modified
- **Created**: `crates/core/src/pool.rs` (full implementation)
- **Modified**: `crates/core/Cargo.toml` (added `hyper = { version = "1", features = ["server"] }` to dev-deps for test helpers)
- `lib.rs` already had `mod pool;` from section-01 setup

### Deviations from Plan

1. **`ConnectionSender` body type**: Plan suggested `hyper::body::Incoming` but implementation uses `Empty<Bytes>` (aliased as `ReqBody`) since `SendRequest<B>` is parameterized by the *outgoing* body type, and GET requests use empty bodies.

2. **`PoolHandle` design**: Plan suggested a single struct with Drop-based H1 return. Implementation uses `PoolHandle` with `PoolHandleSender` enum and explicit `return_h1_connection()` method. Drop-based return deferred to transport layer (section-06) to avoid Arc self-reference complexity.

3. **`acquire()` loop bound**: Added `MAX_ACQUIRE_ATTEMPTS = 32` iteration limit and `NOTIFY_WAIT_TIMEOUT = 250ms` timeout on notify waits, per code review recommendation.

4. **`notify_h2_complete()` method**: Added for transport layer to call after each HTTP/2 request finishes, solving the H2 stream capacity wake problem identified in code review.

5. **Static noop waker**: Used `LazyLock`-based static waker instead of per-call `Arc::new(NoopWake)` allocation.

6. **`h2_action` two-pass design**: First pass removes dead connections, second pass finds ready connection. Prevents dead connection leak on early return.

7. **TCP connect timeout**: Continues to next address on timeout instead of returning immediately, enabling proper IPv6/IPv4 fallback.

8. **`open_and_insert` safety**: Uses `let Some(hp) = pools.get_mut(key) else { ... }` instead of `.expect()` to handle pool entry disappearance gracefully.

### Test Count: 13 tests
- `pool_starts_empty` - Pool creation
- `acquire_returns_injected_h2_connection` - H2 acquire from injected connection
- `acquire_reuses_h2_connection` - H2 connection reuse via clone
- `h1_checkout_is_exclusive` - H1 exclusive checkout semantics
- `h1_return_makes_connection_reusable` - H1 return and re-acquire
- `h1_waits_when_all_checked_out` - H1 wait/notify on full pool
- `remove_dead_connection_cleans_pool` - Dead connection removal
- `remove_dead_connection_notifies_waiters` - Notification after removal
- `pool_config_stores_custom_window_size` - Config propagation
- `pool_config_stores_connections_per_host` - Config propagation
- `h2_dead_connection_detected_and_removed` - Auto-detection of dead H2 connections
- `acquire_respects_connections_per_host_limit` - Pool capacity enforcement
- `notify_h2_complete_wakes_waiters` - H2 stream completion notification

### Test Infrastructure
Tests use in-memory `DuplexStream` pairs with hyper server/client handshakes to create real H2/H1 senders without network access. Helper functions: `make_h2_sender()`, `make_h1_sender()`, `insert_h2()`, `insert_h1()`.