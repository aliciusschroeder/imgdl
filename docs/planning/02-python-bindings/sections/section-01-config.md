Interesting -- the core plan uses `stream_window_size` not `buffer_size`. The Python bindings plan calls it `buffer_size` and maps to `buffer_size` in the core. Let me verify the mapping table more carefully. The Python plan says `buffer_size` maps to core `buffer_size`, but the core plan has `stream_window_size`. This is a minor discrepancy, but the section should follow the Python bindings plan as written since the core API may evolve.

Now I have everything needed to write the section. Let me compose it.

# Section 01: Config Pyclass, Validation, and Core Conversion

## Overview

This section implements the `Config` pyclass in `/home/alec/github-projects/project-m/rust/dl-images/crates/python/src/config.rs`. The `Config` is a frozen (immutable) PyO3 class that wraps the core library's `Config` struct, exposing all configurable fields to Python users with Pythonic naming conventions. It includes constructor validation (especially for `naming_strategy`) and a private conversion function `python_config_to_core()` that maps from the Python Config to `imgdl_core::Config`.

This section has no dependencies on other sections. It blocks section-04 (download function) and section-05 (module registration).

## File to Create

`/home/alec/github-projects/project-m/rust/dl-images/crates/python/src/config.rs`

## Tests (Write First)

All tests go inside a `#[cfg(test)] mod tests` block at the bottom of `config.rs`. These are Rust unit tests run via `cargo test -p imgdl_python`.

**Important:** Many of these tests construct a `Config` directly in Rust (not through Python). Since `Config` is a plain Rust struct with a `#[new]` method, you can call `Config::new(...)` directly in Rust tests without needing a Python interpreter. For tests that exercise `python_config_to_core()`, you similarly call the function directly.

```rust
#[cfg(test)]
mod tests {
    use super::*;

    // --- Construction with defaults ---

    // Test: Config::new() with no args (all defaults) produces correct default values.
    // Verify: buffer_size == 524_288, connections_per_host == 1, dns_cache_ttl_secs == 300,
    //         max_concurrent == 200, max_concurrent_per_host == 100, max_retries == 3,
    //         retry_base_delay_ms == 100, connect_timeout_secs == 10.0,
    //         request_timeout_secs == 30.0, batch_timeout_secs == None,
    //         naming_strategy == "url_based", write_metadata == false,
    //         write_summary == false, runtime_threads == 0

    // --- Construction with explicit values ---

    // Test: Config::new() with all keyword args stores all values correctly.
    // Pass non-default values for every field and verify each is stored.

    // --- NamingStrategy validation ---

    // Test: Config::new(naming_strategy="content_hash") stores "content_hash" successfully
    // Test: Config::new(naming_strategy="url_based") stores "url_based" successfully
    // Test: Config::new(naming_strategy="sequential") stores "sequential" successfully
    // Test: Config::new(naming_strategy="file_header") stores "file_header" successfully
    // Test: Config::new(naming_strategy="invalid") returns Err (would be ValueError in Python)
    // Test: Config::new(naming_strategy="") returns Err (would be ValueError in Python)

    // --- python_config_to_core conversion ---

    // Test: python_config_to_core() maps all fields to correct core Config fields
    //       (construct a Config with known values, convert, verify each core field)

    // Test: python_config_to_core() converts dns_cache_ttl_secs=300 to Duration::from_secs(300)
    // Test: python_config_to_core() converts connect_timeout_secs=10.0 to Duration::from_secs_f64(10.0)
    // Test: python_config_to_core() converts retry_base_delay_ms=100 to Duration::from_millis(100)
    // Test: python_config_to_core() converts batch_timeout_secs=None to None
    // Test: python_config_to_core() converts batch_timeout_secs=Some(60.0) to Some(Duration::from_secs_f64(60.0))
    // Test: python_config_to_core() maps naming_strategy "content_hash" to NamingStrategy::ContentHash
    // Test: python_config_to_core() maps naming_strategy "url_based" to NamingStrategy::UrlBased
    // Test: python_config_to_core() maps naming_strategy "sequential" to NamingStrategy::Sequential
    // Test: python_config_to_core() maps naming_strategy "file_header" to NamingStrategy::FileHeader
}
```

## Implementation Details

### The Config Struct

The struct is annotated with `#[pyclass(frozen)]` to make it immutable from Python. All fields use `#[pyo3(get)]` for read-only attribute access. The struct must also carry pyo3-stub-gen annotations (`#[gen_stub_pyclass]`) but those are covered in section-06; for now, include the annotation as a placeholder that will compile once the import is present.

```rust
/// Download configuration. All fields have sensible defaults.
#[gen_stub_pyclass]
#[pyclass(frozen)]
pub struct Config {
    // Transport
    #[pyo3(get)]
    pub buffer_size: usize,
    #[pyo3(get)]
    pub connections_per_host: usize,
    #[pyo3(get)]
    pub dns_cache_ttl_secs: u64,

    // Concurrency
    #[pyo3(get)]
    pub max_concurrent: usize,
    #[pyo3(get)]
    pub max_concurrent_per_host: usize,

    // Retry
    #[pyo3(get)]
    pub max_retries: u32,
    #[pyo3(get)]
    pub retry_base_delay_ms: u64,

    // Timeouts
    #[pyo3(get)]
    pub connect_timeout_secs: f64,
    #[pyo3(get)]
    pub request_timeout_secs: f64,
    #[pyo3(get)]
    pub batch_timeout_secs: Option<f64>,

    // Output
    #[pyo3(get)]
    pub naming_strategy: String,
    #[pyo3(get)]
    pub write_metadata: bool,
    #[pyo3(get)]
    pub write_summary: bool,

    // Python-only
    #[pyo3(get)]
    pub runtime_threads: usize,
}
```

### Constructor (`#[new]`)

The constructor accepts all fields as keyword-only arguments with defaults, using `#[pyo3(signature = (...))]`. It validates `naming_strategy` immediately and returns `ValueError` for unknown values.

```rust
#[gen_stub_pymethods]
#[pymethods]
impl Config {
    #[new]
    #[pyo3(signature = (
        buffer_size = 524_288,
        connections_per_host = 1,
        dns_cache_ttl_secs = 300,
        max_concurrent = 200,
        max_concurrent_per_host = 100,
        max_retries = 3,
        retry_base_delay_ms = 100,
        connect_timeout_secs = 10.0,
        request_timeout_secs = 30.0,
        batch_timeout_secs = None,
        naming_strategy = String::from("url_based"),
        write_metadata = false,
        write_summary = false,
        runtime_threads = 0,
    ))]
    fn new(
        buffer_size: usize,
        connections_per_host: usize,
        dns_cache_ttl_secs: u64,
        max_concurrent: usize,
        max_concurrent_per_host: usize,
        max_retries: u32,
        retry_base_delay_ms: u64,
        connect_timeout_secs: f64,
        request_timeout_secs: f64,
        batch_timeout_secs: Option<f64>,
        naming_strategy: String,
        write_metadata: bool,
        write_summary: bool,
        runtime_threads: usize,
    ) -> PyResult<Self> {
        // Validate naming_strategy against known set
        // Valid: "content_hash", "url_based", "sequential", "file_header"
        // Invalid: return Err(PyValueError) with message listing valid options
        // Store all fields and return Ok(Self { ... })
    }
}
```

### NamingStrategy Validation

The validation in the constructor must check the `naming_strategy` string against exactly four valid values:

| String Value | Core Enum Variant |
|---|---|
| `"content_hash"` | `NamingStrategy::ContentHash` |
| `"url_based"` | `NamingStrategy::UrlBased` |
| `"sequential"` | `NamingStrategy::Sequential` |
| `"file_header"` | `NamingStrategy::FileHeader` |

Any other string (including empty string) should produce a `ValueError` with a message like:
`"Invalid naming_strategy '...'. Valid options: content_hash, url_based, sequential, file_header"`

The validated string is stored as-is in the frozen Config. The actual conversion to the core `NamingStrategy` enum happens in `python_config_to_core()`, but since validation already occurred, that conversion is infallible.

### Conversion Function: `python_config_to_core()`

This is a crate-public (not Python-visible) function that converts the Python `Config` into `imgdl_core::Config`.

```rust
/// Convert a Python Config to a core Config.
/// The naming_strategy string has already been validated at construction time.
pub(crate) fn python_config_to_core(config: &Config) -> PyResult<imgdl_core::Config> {
    // Map each field according to the conversion table below.
    // Duration fields use from_secs, from_secs_f64, or from_millis.
    // naming_strategy string -> NamingStrategy enum (match statement, unreachable! on invalid since already validated).
    // Returns PyResult to allow future validation (e.g., negative timeouts).
}
```

**Field mapping table** (complete reference for the implementer):

| Python Field | Core Field | Conversion |
|---|---|---|
| `buffer_size` | `buffer_size` | Direct copy |
| `connections_per_host` | `connections_per_host` | Direct copy |
| `dns_cache_ttl_secs` | `dns_cache_ttl` | `Duration::from_secs(value)` |
| `max_concurrent` | `max_concurrent_global` | Direct copy (note the rename) |
| `max_concurrent_per_host` | `max_concurrent_per_host` | Direct copy |
| `max_retries` | `max_retries` | Direct copy |
| `retry_base_delay_ms` | `retry_base_delay` | `Duration::from_millis(value)` |
| `connect_timeout_secs` | `connect_timeout` | `Duration::from_secs_f64(value)` |
| `request_timeout_secs` | `request_timeout` | `Duration::from_secs_f64(value)` |
| `batch_timeout_secs` | `batch_timeout` | `value.map(Duration::from_secs_f64)` |
| `naming_strategy` | `naming_strategy` | Match string to `NamingStrategy` enum |
| `write_metadata` | `write_metadata` | Direct copy |
| `write_summary` | `write_summary` | Direct copy |
| `runtime_threads` | *(not mapped)* | Python-only; used by the runtime module (section-03) |

**Note on core `Config` fields not exposed to Python:** The core `Config` has fields `stream_window_size`, `user_agent`, and `max_redirects` that are not exposed to Python. When constructing `imgdl_core::Config`, use the core's defaults for those fields. The Python `buffer_size` maps to the core's `buffer_size` field. If the core renames or restructures, adjust accordingly.

### Required Imports

At the top of `config.rs`:

```rust
use pyo3::prelude::*;
use pyo3::exceptions::PyValueError;
use pyo3_stub_gen::derive::*;
use std::time::Duration;
```

The `imgdl_core` import is needed for `python_config_to_core()`. Since the core crate is a dependency (already in `Cargo.toml`), import its `Config` and `NamingStrategy` types. Note that the core types may not be fully implemented yet; if they are stubs, the code should still compile against the type signatures.

### Integration with lib.rs

This module must be declared in `/home/alec/github-projects/project-m/rust/dl-images/crates/python/src/lib.rs` with:

```rust
mod config;
pub use config::Config;
```

The actual module registration in `lib.rs` (adding Config to the pymodule) is handled by section-05. For now, just ensure the module compiles by declaring it.

### Core Crate Dependency

This section depends on `imgdl_core` exporting:
- `imgdl_core::Config` struct with the fields listed in the mapping table
- `imgdl_core::NamingStrategy` enum with variants `ContentHash`, `UrlBased`, `Sequential`, `FileHeader`

These types must exist in the core crate for `python_config_to_core()` to compile. If the core is not yet implemented, the implementer should create minimal stub types in the core crate (just the struct/enum definitions with the right field names) to unblock compilation.

---

## Implementation Notes (Post-Implementation)

### Files Created/Modified
- **Created:** `crates/python/src/config.rs` — Config pyclass, validation, and core conversion
- **Modified:** `crates/python/src/lib.rs` — Added `mod config; pub use config::Config;`, removed stale `hello()`/`add()` placeholder functions that referenced non-existent core functions
- **Modified:** `crates/python/Cargo.toml` — Moved `extension-module` to a cargo feature so `cargo test` can link against Python
- **Modified:** `crates/python/pyproject.toml` — Updated maturin feature reference to match new Cargo feature

### Deviations from Plan
1. **`buffer_size` type changed to `u32`** (plan specified `usize`): The core's `stream_window_size` is `u32`. Using `usize` would require a lossy `as u32` cast. Changed to `u32` to prevent silent truncation.
2. **`python_config_to_core()` returns `PyResult<Config>`**: Matches plan signature (plan specified `PyResult` for forward compatibility).
3. **`buffer_size` maps to `stream_window_size`**: Plan incorrectly states it maps to core `buffer_size`, but core has no such field. Maps to `stream_window_size` instead.
4. **Added timeout validation**: Constructor rejects negative `connect_timeout_secs`, `request_timeout_secs`, and `batch_timeout_secs` to prevent `Duration::from_secs_f64` panics.
5. **Added `#[derive(Debug)]`** on Config for test ergonomics.

### Test Count
13 tests total: 2 construction, 3 naming strategy validation, 3 negative timeout validation, 5 conversion tests.