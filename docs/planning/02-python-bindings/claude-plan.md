# Implementation Plan — Python Bindings (imgdl)

## 1. Context and Goals

This plan covers the PyO3 Python bindings for the `imgdl` image download library. The Python package `imgdl` wraps the Rust core library (`imgdl_core`) to expose a simple, synchronous batch download API.

The project is a Rust workspace at `rust/dl-images/` with three crates:
- `crates/core/` (`imgdl_core`) — the async download engine (split 01, not yet implemented)
- `crates/python/` (`imgdl_python`) — the PyO3 bindings (this plan)
- `crates/wasm/` (`imgdl_wasm`) — WebAssembly bindings (deferred)

The Python crate already has scaffolding: PyO3 0.28 with ABI3-py310, pyo3-stub-gen 0.18.0, a stub generation binary, and a Maturin build configuration. The current code is boilerplate (`hello()`, `add()` wrappers).

**Goal:** Replace the boilerplate with production bindings that expose `Config`, `DownloadResult`, and `download_images()` to Python users.

---

## 2. Architecture Overview

```
Python caller
    │
    ▼
imgdl.download_images(urls, output_dir, config)
    │
    ├─ Validate inputs (Config values, URL list)
    ├─ Convert Python types → Rust types
    ├─ Release GIL (py.allow_threads)
    │   ├─ Get/create module-level Tokio runtime (OnceLock)
    │   ├─ Install SIGINT handler (tokio::signal)
    │   └─ rt.block_on(imgdl_core::download_batch(...))
    ├─ Re-acquire GIL
    └─ Convert Vec<core::DownloadResult> → Vec<python::DownloadResult>
        │
        ▼
    list[DownloadResult] returned to Python
```

The bindings are a thin translation layer. They do not contain business logic — all download logic lives in `imgdl_core`.

---

## 3. Types and Data Structures

### 3.1 Config

A frozen (immutable) Python class wrapping the core `Config` struct. Exposes **all** core Config fields plus the Python-only `runtime_threads` field.

```rust
/// Download configuration. All fields have sensible defaults.
#[pyclass(frozen)]
struct Config {
    // Transport
    buffer_size: usize,              // default: 524_288 (512KB) — matches core
    connections_per_host: usize,     // default: 1
    dns_cache_ttl_secs: u64,        // default: 300

    // Concurrency
    max_concurrent: usize,           // default: 200 — maps to core max_concurrent_global
    max_concurrent_per_host: usize,  // default: 100

    // Retry
    max_retries: u32,                // default: 3
    retry_base_delay_ms: u64,       // default: 100

    // Timeouts
    connect_timeout_secs: f64,       // default: 10.0
    request_timeout_secs: f64,       // default: 30.0
    batch_timeout_secs: Option<f64>, // default: None (no batch timeout)

    // Output
    naming_strategy: String,         // default: "url_based" — matches core
    write_metadata: bool,            // default: false — matches core
    write_summary: bool,             // default: false — matches core

    // Python-only
    runtime_threads: usize,          // default: 0 (Tokio default = num CPUs)
}
```

**Field naming conventions for Python:** Duration fields use `_secs` or `_ms` suffixes with numeric types instead of Rust `Duration`. This is more Pythonic and avoids exposing Rust types.

**Config → Core Config mapping table:**

| Python Field | Core Field | Notes |
|---|---|---|
| `buffer_size` | `buffer_size` | Direct map |
| `connections_per_host` | `connections_per_host` | Direct map |
| `dns_cache_ttl_secs` | `dns_cache_ttl` | `u64` → `Duration::from_secs()` |
| `max_concurrent` | `max_concurrent_global` | Renamed for simplicity |
| `max_concurrent_per_host` | `max_concurrent_per_host` | Direct map |
| `max_retries` | `max_retries` | Direct map |
| `retry_base_delay_ms` | `retry_base_delay` | `u64` → `Duration::from_millis()` |
| `connect_timeout_secs` | `connect_timeout` | `f64` → `Duration::from_secs_f64()` |
| `request_timeout_secs` | `request_timeout` | `f64` → `Duration::from_secs_f64()` |
| `batch_timeout_secs` | `batch_timeout` | `Option<f64>` → `Option<Duration>` |
| `naming_strategy` | `naming_strategy` | String → `NamingStrategy` enum |
| `write_metadata` | `write_metadata` | Direct map |
| `write_summary` | `write_summary` | Direct map |
| `runtime_threads` | *(Python-only)* | Controls Tokio runtime threads |

**Constructor** accepts all fields as keyword arguments with defaults. The `#[new]` method uses `#[pyo3(signature = (...))]` to declare all defaults.

**NamingStrategy validation:** Happens at Config construction time (`__init__`). The string is validated immediately against the known set:
- `"content_hash"` → `NamingStrategy::ContentHash`
- `"url_based"` → `NamingStrategy::UrlBased`
- `"sequential"` → `NamingStrategy::Sequential`
- `"file_header"` → `NamingStrategy::FileHeader`
- Anything else → `ValueError` raised immediately

The validated string is stored in the frozen Config; conversion to the core enum happens again during `python_config_to_core()` but is guaranteed not to fail.

All fields are read-only via `#[pyo3(get)]`. No setters — the class is frozen.

### 3.2 DownloadResult

A frozen (immutable) Python class representing the outcome of a single URL download.

```rust
/// Result of downloading a single URL.
#[pyclass(frozen)]
struct DownloadResult {
    url: String,
    success: bool,
    path: Option<String>,
    error: Option<String>,
    size_bytes: Option<u64>,
    elapsed_ms: Option<f64>,
    content_hash: Option<String>,
    retries_attempted: Option<u32>,
}
```

**Fields:**
- `url` — The original URL
- `success` — Whether the download succeeded
- `path` — Output file path (on success)
- `error` — Error message string (on failure)
- `size_bytes` — Downloaded file size (on success)
- `elapsed_ms` — Duration in milliseconds
- `content_hash` — SHA-256 hash of content (on success) — essential for correlating with content-hash-named files
- `retries_attempted` — Number of retries before final outcome (on failure, 0 on success)

**Methods:**
- `__repr__` — Returns a readable string like `DownloadResult(url='...', success=True, path='...')`
- `to_dict()` — Returns a Python `dict` with all fields. Uses `PyDict::new()` and sets each key-value pair manually. The return type annotation for stubs needs a manual override to `dict[str, Any]`.

All fields are read-only via `#[pyo3(get)]`.

### 3.3 Conversion Functions (Private)

Two internal functions handle type conversion between the Python and core layers:

**`python_config_to_core(config: &Config) -> PyResult<imgdl_core::Config>`**
- Maps Python Config fields to core Config fields (see mapping table in 3.1)
- Converts numeric seconds/milliseconds to `Duration`
- `naming_strategy` string already validated at Config construction, but converts to core enum here
- Returns `ValueError` for any invalid values (negative timeouts, etc.)

**`core_result_to_python(result: imgdl_core::DownloadResult) -> DownloadResult`**
- Pattern matches on `result.outcome`:
  - `DownloadOutcome::Success { path, size_bytes, content_hash, elapsed }` → `DownloadResult { success: true, path: Some(path.display().to_string()), size_bytes: Some(size_bytes), content_hash: Some(content_hash), elapsed_ms: Some(elapsed.as_secs_f64() * 1000.0), error: None, retries_attempted: Some(0) }`
  - `DownloadOutcome::Failure { error, elapsed, retries_attempted }` → `DownloadResult { success: false, error: Some(error.to_string()), elapsed_ms: Some(elapsed.as_secs_f64() * 1000.0), retries_attempted: Some(retries_attempted), path: None, size_bytes: None, content_hash: None }`

---

## 4. Main Function: download_images

### 4.1 Signature

```python
def download_images(
    urls: list[str],
    output_dir: str = ".",
    config: Config | None = None,
) -> list[DownloadResult]:
    """Download images from URLs to the output directory.

    Args:
        urls: List of image URLs to download.
        output_dir: Directory to save downloaded images. Defaults to current directory.
        config: Download configuration. Defaults to Config() with all defaults.

    Returns:
        List of DownloadResult objects, one per URL, in input order.

    Raises:
        ValueError: If urls is empty or config has invalid values.
        OSError: If output directory cannot be created or written to.
        RuntimeError: If the Tokio runtime fails to initialize.
    """
```

In Rust, the function takes `py: Python<'_>` as the first parameter (automatic from PyO3), followed by the Python parameters.

### 4.2 Implementation Flow

1. **Input validation:**
   - If `urls` is empty, raise `ValueError("urls list cannot be empty")`
   - If `config` is `None`, create a default `Config`
   - Convert Python `Config` to core `Config` via `python_config_to_core()`
   - Convert `output_dir` string to `PathBuf`

2. **Runtime acquisition:**
   - Call `get_runtime(config.runtime_threads)` to get or create the module-level Tokio runtime
   - First call initializes the runtime; subsequent calls return the existing one (with warning if thread count differs)

3. **Async execution with GIL released:**
   ```rust
   py.allow_threads(|| {
       rt.block_on(async {
           imgdl_core::download_batch(&url_refs, &output_path, &core_config).await
       })
   })
   ```
   - GIL is released for the entire duration of the download batch
   - All Tokio work (HTTP requests, file I/O) happens with GIL released

4. **Result conversion:**
   - GIL is re-acquired (automatic when `allow_threads` returns)
   - Map `Vec<core::DownloadResult>` → `Vec<python::DownloadResult>` via `core_result_to_python()`
   - Return the Python list

### 4.3 Error Handling

The core's `download_batch()` returns `Result<Vec<DownloadResult>, BatchError>`. There are two error categories:

**Batch-level errors** (raised as Python exceptions):

| Error Source | Python Exception | Example |
|-------------|-----------------|---------|
| Empty URL list | `ValueError` | "urls list cannot be empty" |
| Invalid config values | `ValueError` | "buffer_size must be > 0" |
| Core `BatchError` (output dir) | `OSError` | Permission denied creating output_dir |
| Runtime creation failure | `RuntimeError` | "Failed to create Tokio runtime" |

**Per-URL errors** (captured in DownloadResult, not raised):
- `success=False`, `error="HTTP 404: Not Found"`, `path=None`
- Download continues for remaining URLs even if some fail

**Error translation:** Implement `From<imgdl_core::BatchError> for PyErr` in the bindings:
- Output directory creation failure → `OSError`
- Other batch-level failures → `RuntimeError`

The Config validation errors (`ValueError`) are handled directly in the Python binding layer since they come from `python_config_to_core()`.

---

## 5. Tokio Runtime Management

### 5.1 Module-Level Runtime

```rust
static RUNTIME: OnceLock<Runtime> = OnceLock::new();
static RUNTIME_THREADS: OnceLock<usize> = OnceLock::new();

fn get_runtime(threads: usize) -> &'static Runtime { ... }
```

The runtime is created lazily on the first call to `download_images()`. It persists for the lifetime of the Python process.

**Thread count logic:**
- `threads == 0` → `Runtime::new()` (Tokio default, uses all CPUs)
- `threads > 0` → `Builder::new_multi_thread().worker_threads(threads).build()`

**Thread count mismatch warning:** Store the first call's thread count in `RUNTIME_THREADS`. On subsequent calls, if the requested thread count differs from the stored value, emit a warning via `tracing::warn!("Tokio runtime already initialized with {} threads, ignoring requested {}", ...)`. This surfaces the issue without breaking the API.

### 5.2 Why Module-Level

Benefits of a persistent runtime over per-call:
- HTTP/2 connection pools survive across batches (reuse TCP + TLS handshakes)
- DNS caches persist
- Tokio thread pool stays warm
- No runtime startup overhead on repeated calls

---

## 6. Signal Handling (SIGINT / Ctrl+C)

### 6.1 The Problem

When the GIL is released during `py.allow_threads()`, Python's signal handlers (including the default SIGINT handler for Ctrl+C) are not processed. A user pressing Ctrl+C during a long download batch will see no response until the batch completes.

### 6.2 Solution: Tokio Signal Handler

In the `block_on` call, spawn a background task that listens for SIGINT using `tokio::signal::ctrl_c()`. When SIGINT is received, set a cancellation flag (e.g., `tokio_util::sync::CancellationToken` or `AtomicBool`) that the core engine checks periodically.

The flow:
1. Before starting the download, create a `CancellationToken`
2. Spawn a task: `tokio::spawn(async { ctrl_c().await; token.cancel(); })`
3. Pass the token to `download_batch()` (the core engine should accept an optional cancellation mechanism)
4. When cancelled, `download_batch()` stops issuing new requests and returns results collected so far
5. After `block_on` returns, check if cancellation occurred and raise `KeyboardInterrupt` in Python

**Note:** This requires the core engine to support cooperative cancellation. If the core does not support this, the fallback is to expose `batch_timeout_secs` in Config (already included) as a stopgap for runaway batches.

---

## 7. Module Structure

### 7.1 File Layout

```
crates/python/
├── Cargo.toml           # Dependencies: pyo3, pyo3-stub-gen, imgdl_core, tokio
├── pyproject.toml       # Maturin config (existing)
├── stub_gen.rs          # Stub generation binary (existing, at crate root)
└── src/
    ├── lib.rs           # Module definition, download_images function
    ├── config.rs        # Config pyclass, validation, conversion to core Config
    ├── result.rs        # DownloadResult pyclass, conversion from core DownloadResult
    └── runtime.rs       # Tokio runtime management (OnceLock + get_runtime + signal handling)
```

### 7.2 Module Registration

The `#[pymodule]` function in `lib.rs` registers:
- `imgdl.Config` class
- `imgdl.DownloadResult` class
- `imgdl.download_images` function

Use `m.add_class::<Config>()?` and `m.add_class::<DownloadResult>()?` for classes, and `m.add_function(wrap_pyfunction!(download_images, m)?)` for the function.

All public items get Rust doc comments (`///`) which PyO3 exposes as Python docstrings.

### 7.3 Dependencies to Add

Add to `crates/python/Cargo.toml`:
```toml
tokio = { version = "1", features = ["rt-multi-thread", "signal"] }
tracing = "0.1"
```

The `signal` feature is needed for SIGINT handling. The `tracing` crate is for the runtime thread count mismatch warning.

The `serde_json` dependency is **not needed** — `to_dict()` builds a Python dict directly using PyO3's dict API.

---

## 8. Type Stub Generation

### 8.1 Annotation Strategy

Every public type and function gets pyo3-stub-gen annotations:

- `Config` → `#[gen_stub_pyclass]` before `#[pyclass]`
- `Config` impl → `#[gen_stub_pymethods]` before `#[pymethods]`
- `DownloadResult` → `#[gen_stub_pyclass]` before `#[pyclass]`
- `DownloadResult` impl → `#[gen_stub_pymethods]` before `#[pymethods]`
- `download_images` → `#[gen_stub_pyfunction]` before `#[pyfunction]`

### 8.2 Manual Overrides Needed

The `to_dict()` method returns `PyResult<PyObject>` in Rust, which doesn't auto-map to a useful Python type. Use `#[gen_stub]` override:

```rust
#[gen_stub(override_return_type(type_repr = "dict[str, Any]", imports = ["from typing import Any"]))]
fn to_dict(&self, py: Python<'_>) -> PyResult<PyObject> { ... }
```

### 8.3 Stub Generation

The existing `stub_gen.rs` binary works unchanged. Run `cargo run --package imgdl_python --bin stub_gen` to regenerate `.pyi` files after code changes.

The `define_stub_info_gatherer!(stub_info)` macro in `lib.rs` collects all annotated types automatically.

---

## 9. Build and Integration

### 9.1 Build Process

The existing Makefile target works:
```
make build-python
```
This runs: stub generation → maturin build --release

### 9.2 ABI3 Considerations

With `abi3-py310`, the compiled `.so` works with any Python 3.10+. No per-version wheels needed.

The frozen pyclass pattern is fully compatible with ABI3 — no version-specific features required.

### 9.3 Development Workflow

Since this split is implemented alongside the core (split 01), the development sequence is:
1. Core defines the public API types (`Config`, `DownloadResult`, `NamingStrategy`, `BatchError`)
2. Python bindings wrap those types
3. Core implements `download_batch()`
4. Python bindings call `download_batch()` via the Tokio runtime bridge

Steps 1-2 can proceed before the core's download logic is complete, as long as the type signatures are stable. The core's type definitions must be implemented before the Python binding code can compile.

---

## 10. Testing Strategy

### 10.1 Rust Unit Tests

In `crates/python/src/`, test the conversion and validation logic:

**`config.rs` tests:**
- Config construction with all defaults
- Config construction with all keyword arguments specified
- Config construction with invalid `naming_strategy` → `ValueError`
- `python_config_to_core()` maps all fields correctly
- Duration conversions (secs, ms) are accurate

**`result.rs` tests:**
- `core_result_to_python()` maps `DownloadOutcome::Success` correctly
- `core_result_to_python()` maps `DownloadOutcome::Failure` correctly
- `to_dict()` returns dict with all expected keys
- `__repr__()` produces valid output

**`runtime.rs` tests:**
- Runtime creation with default threads
- Runtime creation with specific thread count
- Repeated calls return same runtime

### 10.2 Python Integration Tests

After `maturin develop`, run pytest-based tests:

**Module import test:**
- `import imgdl` succeeds
- `imgdl.Config`, `imgdl.DownloadResult`, `imgdl.download_images` are accessible

**Config tests:**
- `Config()` with defaults has expected field values
- `Config(naming_strategy="invalid")` raises `ValueError`
- All fields are readable via attribute access
- Config is immutable (setting a field raises `AttributeError`)

**DownloadResult tests:**
- `repr()` produces readable output
- `to_dict()` returns dict with correct keys and types

**download_images tests:**
- `download_images([])` raises `ValueError`
- Integration test with real URLs (or mocked via local HTTP server) produces expected results

**Stub verification:**
- Generated `.pyi` file exists and is valid Python syntax
- Type checker (mypy/pyright) can verify usage against stubs

### 10.3 Test Dependencies

Add to `pyproject.toml` or a test requirements file:
- `pytest` — test runner
- `pytest-timeout` — prevent hanging tests

---

## 11. Edge Cases and Design Decisions

### 11.1 Runtime Thread Count Immutability

The first `download_images()` call locks the runtime configuration. If a user passes `runtime_threads=2` on the first call and `runtime_threads=8` on the second, the runtime stays at 2 threads. A `tracing::warn!` is emitted when a different thread count is requested.

### 11.2 Empty URL List

Raising `ValueError` immediately on an empty list prevents a no-op round-trip through Tokio. The core would handle it gracefully (return empty vec), but failing fast is clearer.

### 11.3 Output Directory Creation

The core engine is responsible for creating the output directory if it doesn't exist. The Python bindings pass the path through without filesystem checks.

### 11.4 Unicode Paths

`output_dir` is received as a Python `str` and converted to `PathBuf`. On Unix, this handles UTF-8 paths. Non-UTF-8 paths are not supported (Python str is always UTF-8).

### 11.5 Large URL Lists

No limit on the URL list size from the Python side. The core engine's `max_concurrent` config controls actual parallelism. Memory scales linearly with results (one `DownloadResult` per URL).
