Now I have all the context needed. Let me produce the section content.

# Section 03: Tokio Runtime Management and Signal Handling

## Overview

This section implements the Tokio runtime management module for the Python bindings. The runtime is a module-level singleton created lazily on the first call to `download_images()` and persists for the lifetime of the Python process. This section also covers SIGINT (Ctrl+C) signal handling during GIL-released async execution.

**File to create:** `/home/alec/github-projects/project-m/rust/dl-images/crates/python/src/runtime.rs`

**File to modify:** `/home/alec/github-projects/project-m/rust/dl-images/crates/python/Cargo.toml` (add `tokio` and `tracing` dependencies)

**Dependencies on other sections:** None. This section can be implemented in parallel with section-01-config and section-02-result.

**Blocks:** section-04-download-function (which calls `get_runtime()` and uses the signal handling setup).

---

## Dependencies to Add

Before writing any code, update `/home/alec/github-projects/project-m/rust/dl-images/crates/python/Cargo.toml` to include the required dependencies:

```toml
[dependencies]
pyo3 = { version = "0.28", features = ["extension-module", "abi3-py310"] }
pyo3-stub-gen = "0.18.0"
imgdl_core = { path = "../core" }
tokio = { version = "1", features = ["rt-multi-thread", "signal"] }
tracing = "0.1"
```

The `rt-multi-thread` feature is required for `Runtime::new()` and `Builder::new_multi_thread()`. The `signal` feature is needed for `tokio::signal::ctrl_c()` used in SIGINT handling.

---

## Tests First

All tests live in a `#[cfg(test)] mod tests` block at the bottom of `/home/alec/github-projects/project-m/rust/dl-images/crates/python/src/runtime.rs`.

**Important note on testing:** Because the runtime uses `OnceLock` (process-global static), tests that exercise `get_runtime()` directly will share state. The first test to run will initialize the runtime, and subsequent tests will get the same instance. This is by design -- the tests verify that behavior. Tests should be written to account for this (e.g., test the "returns same runtime" property rather than assuming a fresh runtime per test). An alternative approach for isolated testing is to have the core logic in a helper function that creates a runtime without caching it, and test that helper separately.

```rust
#[cfg(test)]
mod tests {
    use super::*;

    // Test: build_runtime(0) creates a runtime successfully (Tokio default thread count)
    #[test]
    fn test_build_runtime_default_threads() { ... }

    // Test: build_runtime(4) creates a runtime with specified thread count
    #[test]
    fn test_build_runtime_specific_threads() { ... }

    // Test: get_runtime called twice returns the same runtime instance (pointer equality)
    #[test]
    fn test_get_runtime_returns_same_instance() { ... }

    // Test: get_runtime called with different thread count from initial does not panic
    //       (the warning is emitted via tracing, which is difficult to assert on directly;
    //        this test just verifies no panic or error occurs)
    #[test]
    fn test_get_runtime_different_thread_count_no_panic() { ... }
}
```

The signal handling tests are inherently integration-level (they require a running download with SIGINT delivery) and are covered in section-07-python-tests as manual/pytest-based tests:

```python
# Test: download_images with batch_timeout_secs set returns/raises within reasonable time
# Note: SIGINT handling is difficult to test automatically; verify manually during development
```

---

## Implementation Details

### Module-Level Runtime Singleton

The file `/home/alec/github-projects/project-m/rust/dl-images/crates/python/src/runtime.rs` implements a lazily-initialized, process-global Tokio runtime using `std::sync::OnceLock`.

**Statics:**

```rust
use std::sync::OnceLock;
use tokio::runtime::Runtime;

static RUNTIME: OnceLock<Runtime> = OnceLock::new();
static RUNTIME_THREADS: OnceLock<usize> = OnceLock::new();
```

- `RUNTIME` holds the singleton Tokio `Runtime` instance.
- `RUNTIME_THREADS` records the thread count used when the runtime was first created, enabling the mismatch warning on subsequent calls.

### `build_runtime` Helper

A private helper function that constructs a new Tokio `Runtime`. This is separate from `get_runtime` to allow isolated unit testing of runtime construction without touching the global `OnceLock`.

```rust
/// Build a new Tokio multi-thread runtime.
///
/// - `threads == 0`: Use Tokio defaults (one worker thread per CPU core).
/// - `threads > 0`: Use exactly that many worker threads.
fn build_runtime(threads: usize) -> std::io::Result<Runtime> { ... }
```

The implementation should use `tokio::runtime::Builder::new_multi_thread()`. When `threads == 0`, call `.build()` without setting `.worker_threads()` (Tokio defaults to the number of CPU cores). When `threads > 0`, call `.worker_threads(threads)` before `.build()`. In both cases, call `.enable_all()` to enable the I/O and time drivers, which are needed for HTTP requests and timeouts.

### `get_runtime` Public Function

The public entry point called by `download_images()` in section-04.

```rust
/// Get or create the module-level Tokio runtime.
///
/// The first call initializes the runtime with the given thread count.
/// Subsequent calls return the existing runtime. If the requested thread
/// count differs from the initial one, a warning is logged via `tracing::warn!`.
///
/// # Panics
///
/// Panics if the Tokio runtime cannot be created (e.g., OS thread limit reached).
pub(crate) fn get_runtime(threads: usize) -> &'static Runtime { ... }
```

The implementation logic:

1. Attempt to `RUNTIME.get()`. If already initialized, compare `threads` against `RUNTIME_THREADS.get()`. If they differ, emit `tracing::warn!("Tokio runtime already initialized with {} threads, ignoring requested {}", stored, threads)`. Return the existing runtime reference.

2. If not yet initialized, call `build_runtime(threads)`. Unwrap with a descriptive panic message like `"Failed to create Tokio runtime"`. Store the result via `RUNTIME.get_or_init(...)`. Also store the thread count in `RUNTIME_THREADS`.

3. There is a subtle race condition: two threads could both see `RUNTIME.get()` as `None` and both call `build_runtime()`. This is safe because `OnceLock::get_or_init` guarantees only one initializer wins; the other's runtime is simply dropped. Use `RUNTIME.get_or_init(|| build_runtime(threads).expect("Failed to create Tokio runtime"))` as the idiomatic pattern.

4. Store the thread count similarly: `RUNTIME_THREADS.get_or_init(|| threads)`. The mismatch check should happen after initialization, comparing the stored value against the requested value.

### Why Module-Level (Design Rationale)

A persistent runtime (rather than creating one per `download_images()` call) provides significant benefits:

- HTTP/2 connection pools survive across batches, reusing TCP and TLS handshakes.
- DNS caches persist between calls.
- The Tokio thread pool stays warm, avoiding startup latency on repeated calls.
- No runtime startup/shutdown overhead on repeated calls.

The trade-off is that the thread count is locked on first use. This is acceptable because changing concurrency is better controlled via `Config.max_concurrent` rather than the runtime thread count.

### Thread Count Immutability

The first `download_images()` call locks the runtime configuration permanently for the process lifetime. If a user passes `Config(runtime_threads=2)` on the first call and `Config(runtime_threads=8)` on the second, the runtime stays at 2 threads. The `tracing::warn!` message surfaces this to the user without breaking the API.

---

## Signal Handling (SIGINT / Ctrl+C)

### The Problem

When the GIL is released during `py.allow_threads()` in `download_images()`, Python's signal handlers (including the default SIGINT handler that raises `KeyboardInterrupt` on Ctrl+C) are not processed. A user pressing Ctrl+C during a long download batch will see no response until the batch completes and the GIL is re-acquired.

### The Solution

The signal handling is integrated into the `block_on` call made by `download_images()` (section-04). The `runtime.rs` module provides the infrastructure. The approach uses `tokio::signal::ctrl_c()` combined with a cancellation mechanism.

The flow (orchestrated by section-04's `download_images` but using runtime infrastructure):

1. Before starting the download batch, create a `tokio_util::sync::CancellationToken` (or use a simpler `std::sync::atomic::AtomicBool` if `tokio_util` is not desired as a dependency).
2. Inside the `block_on` future, spawn a background task that awaits `tokio::signal::ctrl_c()`. When SIGINT is received, set the cancellation flag (call `token.cancel()` or set the `AtomicBool` to `true`).
3. Pass the cancellation token/flag to `imgdl_core::download_batch()` so the core engine can check it periodically and stop issuing new requests.
4. When cancelled, `download_batch()` stops issuing new requests and returns results collected so far.
5. After `block_on` returns, check if cancellation occurred. If so, raise `KeyboardInterrupt` in Python.

**Important caveat:** This requires the core engine (`imgdl_core`) to support cooperative cancellation (accepting an optional cancellation mechanism in its `download_batch` API). If the core does not yet support this, the signal handling setup can be deferred. The `batch_timeout_secs` Config field serves as a stopgap for runaway batches in the meantime.

For this section, provide a public helper that section-04 can call:

```rust
/// Spawn a background task that listens for SIGINT and cancels the token.
/// Returns the CancellationToken that can be passed to the core engine.
///
/// If the core does not yet support cancellation, this function can be
/// a no-op that returns a token which is never checked.
pub(crate) fn spawn_sigint_handler(rt: &Runtime) -> CancellationToken { ... }
```

If `tokio_util` is added as a dependency, use `CancellationToken`. Otherwise, use a wrapper around `Arc<AtomicBool>` with a simple API. The choice depends on whether `tokio_util` is already in the dependency tree via `imgdl_core`. If not, `AtomicBool` is simpler and avoids an extra dependency.

A minimal `AtomicBool`-based approach:

```rust
use std::sync::Arc;
use std::sync::atomic::{AtomicBool, Ordering};

/// A simple cancellation flag.
#[derive(Clone)]
pub(crate) struct CancellationFlag(Arc<AtomicBool>);

impl CancellationFlag {
    pub(crate) fn new() -> Self { ... }
    pub(crate) fn cancel(&self) { ... }
    pub(crate) fn is_cancelled(&self) -> bool { ... }
}
```

The `spawn_sigint_handler` function creates a `CancellationFlag`, spawns a Tokio task on the runtime that awaits `tokio::signal::ctrl_c()` and then calls `flag.cancel()`, and returns the flag.

---

## File Structure Summary

After this section is implemented, the file layout relevant to this section is:

```
crates/python/
├── Cargo.toml           # Updated with tokio and tracing dependencies
└── src/
    └── runtime.rs       # NEW: OnceLock runtime, get_runtime(), signal handling
```

The `runtime.rs` module should be declared in `lib.rs` as `mod runtime;` (done in section-05-module-registration), but the file itself can be created now. Until `lib.rs` declares the module, the file will exist but not be compiled. If you want to run `cargo test` during development of this section alone, temporarily add `mod runtime;` to `lib.rs`.

---

## Implementation Notes (Post-Implementation)

### Files Created/Modified
- **Created:** `crates/python/src/runtime.rs` — OnceLock runtime singleton, CancellationFlag, spawn_sigint_handler
- **Modified:** `crates/python/Cargo.toml` — Added tokio (rt-multi-thread, signal) and tracing dependencies
- **Modified:** `crates/python/src/lib.rs` — Added `mod runtime;` (ahead of section-05 schedule, needed for testing)

### Deviations from Plan
1. **Single `OnceLock<RuntimeState>`** instead of two separate OnceLocks. Eliminates race condition where RUNTIME and RUNTIME_THREADS could record mismatched state under concurrent access.
2. **SIGINT handler logs errors** via `tracing::warn!` instead of silently swallowing `ctrl_c()` failures.
3. **`mod runtime` added to lib.rs now** instead of deferring to section-05, to enable testing.

### Test Count
7 tests: 2 build_runtime, 2 get_runtime, 2 CancellationFlag, 1 spawn_sigint_handler smoke test.