Now I have all the context needed. Let me generate the section content.

# Section 04: download_images Function

## Overview

This section implements the `download_images()` pyfunction in `/home/alec/github-projects/project-m/rust/dl-images/crates/python/src/lib.rs`. This is the primary entry point for Python users. It validates inputs, converts Python types to core types, releases the GIL, runs the async download batch on the Tokio runtime, and converts results back to Python types.

## Dependencies

This section depends on the following completed sections:

- **section-01-config** -- Provides the `Config` pyclass, `python_config_to_core()` conversion function, and NamingStrategy validation (in `/home/alec/github-projects/project-m/rust/dl-images/crates/python/src/config.rs`)
- **section-02-result** -- Provides the `DownloadResult` pyclass and `core_result_to_python()` conversion function (in `/home/alec/github-projects/project-m/rust/dl-images/crates/python/src/result.rs`)
- **section-03-runtime** -- Provides `get_runtime()` for Tokio runtime acquisition and signal handling setup (in `/home/alec/github-projects/project-m/rust/dl-images/crates/python/src/runtime.rs`)

It also depends on `imgdl_core` exposing the following public API (from split 01):
- `imgdl_core::download_batch(urls: &[&str], output_dir: &Path, config: &Config) -> Result<Vec<DownloadResult>, BatchError>`
- `imgdl_core::BatchError` enum with variants for output directory failures and other batch-level errors

## Tests (Write First)

### Rust Unit Tests

These tests go in a `#[cfg(test)] mod tests` block at the bottom of `/home/alec/github-projects/project-m/rust/dl-images/crates/python/src/lib.rs`.

Since `download_images` is a `#[pyfunction]` that requires a Python interpreter, unit testing in pure Rust is limited. The validation logic and error mapping can be tested through helper functions and through the Python integration tests (section-07). The Rust-side tests focus on the error translation layer.

```rust
#[cfg(test)]
mod tests {
    use super::*;

    // Test: BatchError conversion to PyErr produces OSError for output directory errors
    // Verify that From<imgdl_core::BatchError> for PyErr maps directory-related errors to
    // pyo3::exceptions::PyOSError.

    // Test: BatchError conversion to PyErr produces RuntimeError for other batch errors
    // Verify that non-directory BatchError variants map to pyo3::exceptions::PyRuntimeError.

    // Test: Empty URL validation (test the validation logic directly)
    // The function should return a ValueError when given an empty Vec<String>.
    // This can be tested by extracting the validation into a helper or by using
    // pyo3::prepare_freethreaded_python() in tests.
}
```

### Python Integration Tests (Reference Only)

The following tests are fully specified in **section-07-python-tests**. They are listed here for awareness of what the function must satisfy:

```python
# Test: download_images([]) raises ValueError with "urls list cannot be empty"
# Test: download_images(urls, config=None) uses default Config (doesn't error)
# Test: download_images(urls) with default output_dir="." works
# Test: download_images(urls, output_dir="/nonexistent/path") raises OSError (if core returns BatchError)
# Test: download_images return type is list
# Test: Each result in list is a DownloadResult instance
# Test: Results are in same order as input URLs
```

## Implementation

### File: `/home/alec/github-projects/project-m/rust/dl-images/crates/python/src/lib.rs`

This file contains the `download_images` pyfunction and the `From<BatchError> for PyErr` implementation. It also re-exports and registers the types from the other modules. The module registration itself is covered in section-05; this section focuses only on the function and error mapping.

### Function Signature

The Rust function signature for `download_images`:

```rust
/// Download images from URLs to the output directory.
///
/// Args:
///     urls: List of image URLs to download.
///     output_dir: Directory to save downloaded images. Defaults to current directory.
///     config: Download configuration. Defaults to Config() with all defaults.
///
/// Returns:
///     List of DownloadResult objects, one per URL, in input order.
///
/// Raises:
///     ValueError: If urls is empty or config has invalid values.
///     OSError: If output directory cannot be created or written to.
///     RuntimeError: If the Tokio runtime fails to initialize.
#[pyfunction]
#[pyo3(signature = (urls, output_dir=".", config=None))]
fn download_images(
    py: Python<'_>,
    urls: Vec<String>,
    output_dir: &str,
    config: Option<&Config>,
) -> PyResult<Vec<DownloadResult>> {
    // ... implementation
}
```

The `py: Python<'_>` parameter is automatically injected by PyO3 and gives access to the GIL token. It is not visible to Python callers.

### Implementation Flow

The function body follows these steps in order:

**Step 1 -- Input validation.** If `urls` is empty, immediately return `Err(PyValueError::new_err("urls list cannot be empty"))`. This fails fast before touching the runtime.

**Step 2 -- Config resolution.** If `config` is `None`, create a default `Config` using `Config::new()` with all default arguments. Then call `python_config_to_core()` (from section-01) to convert the Python `Config` into an `imgdl_core::Config`. This conversion can return `PyResult::Err` with a `ValueError` if any field is invalid (though validation at Config construction should catch most issues).

**Step 3 -- Path conversion.** Convert the `output_dir: &str` to a `std::path::PathBuf`. This is a simple `PathBuf::from(output_dir)` call. No filesystem validation happens here; the core engine handles directory creation.

**Step 4 -- Prepare URL references.** The core function expects `&[&str]`. Convert the `Vec<String>` to a `Vec<&str>` for passing to the core. This is done before releasing the GIL since it references the Python-owned strings.

**Step 5 -- Runtime acquisition.** Call `get_runtime(config.runtime_threads)` (from section-03) to obtain a `&'static Runtime`. The first call creates the runtime; subsequent calls return the existing one.

**Step 6 -- Execute with GIL released.** Use `py.allow_threads(|| { ... })` to release the Python GIL for the duration of the download. Inside the closure, call `rt.block_on(async { imgdl_core::download_batch(&url_refs, &output_path, &core_config).await })`. This blocks the current thread until the async batch completes, but other Python threads can run because the GIL is released.

The `block_on` call returns `Result<Vec<imgdl_core::DownloadResult>, imgdl_core::BatchError>`. Use the `?` operator (or explicit match) to propagate batch-level errors as Python exceptions via the `From<BatchError> for PyErr` implementation.

**Step 7 -- Convert results.** After `allow_threads` returns (GIL re-acquired automatically), map each `imgdl_core::DownloadResult` to a `python::DownloadResult` using `core_result_to_python()` (from section-02). Collect into a `Vec<DownloadResult>` and return.

### Error Mapping: `From<BatchError> for PyErr`

Implement the `From` trait to translate core batch errors into appropriate Python exceptions. This goes in `lib.rs` (or could go in a separate errors module, but `lib.rs` is simpler given the small scope).

```rust
impl From<imgdl_core::BatchError> for PyErr {
    fn from(err: imgdl_core::BatchError) -> PyErr {
        // Match on the BatchError variant:
        // - Output directory creation/permission failures -> PyOSError
        // - All other batch-level failures -> PyRuntimeError
        // Use the error's Display impl for the message string.
    }
}
```

The exact match arms depend on `imgdl_core::BatchError`'s variant definitions (from split 01). The general pattern is:
- Anything related to filesystem operations (creating output directory, permission denied) maps to `pyo3::exceptions::PyOSError::new_err(err.to_string())`
- Everything else maps to `pyo3::exceptions::PyRuntimeError::new_err(err.to_string())`

### Imports Required in `lib.rs`

The function needs these imports (some may already exist from other sections):

```rust
use std::path::PathBuf;
use pyo3::prelude::*;
use pyo3::exceptions::{PyValueError, PyOSError, PyRuntimeError};

mod config;
mod result;
mod runtime;

use config::{Config, python_config_to_core};
use result::{DownloadResult, core_result_to_python};
use runtime::get_runtime;
```

### Key Design Decisions

**GIL release scope.** The GIL is released for the entire `block_on` call, not per-request. This is simpler and means the GIL is held for the minimum time necessary (only input validation/conversion and output conversion).

**Default Config creation.** When `config=None`, a default `Config` is created inside the function. This uses the same defaults as `Config()` called from Python. The `runtime_threads` field defaults to `0` (Tokio default).

**Result ordering.** The core's `download_batch()` must return results in the same order as the input URLs. The Python bindings do not reorder -- they pass through the core's ordering directly.

**No URL deduplication.** If the same URL appears multiple times, it is downloaded multiple times. Deduplication is the caller's responsibility.

**String ownership.** The `urls: Vec<String>` parameter takes ownership of the strings from Python. The `&str` references for the core call are derived from this owned vec and are valid for the duration of the `allow_threads` closure because the `Vec<String>` is moved into the closure.

### Cargo.toml Changes

No additional dependencies beyond what sections 01-03 already require. The `tokio` dependency (added in section-03 or section-06) provides the runtime. The core dependency `imgdl_core` is already present in `/home/alec/github-projects/project-m/rust/dl-images/crates/python/Cargo.toml`.

## Checklist

1. Write the Rust unit tests for BatchError-to-PyErr conversion in `lib.rs`
2. Implement `From<imgdl_core::BatchError> for PyErr` in `lib.rs`
3. Implement the `download_images` pyfunction in `lib.rs` with the full flow: validation, config conversion, GIL release, block_on, result conversion
4. Verify `cargo test -p imgdl_python` passes (unit tests for error mapping)
5. Verify `cargo check -p imgdl_python` compiles (full function depends on core API being available)

---

## Implementation Notes (Post-Implementation)

### Files Created/Modified
- **Modified:** `crates/python/src/lib.rs` — Added `download_images` pyfunction with full flow
- **Modified:** `crates/python/src/config.rs` — Added `Config::with_defaults()` for internal default construction
- **Modified:** `crates/python/src/runtime.rs` — Added `get_downloader()` for Downloader caching

### Deviations from Plan
1. **No `BatchError` type** — Core API returns `Vec<DownloadResult>` directly (not `Result<..., BatchError>`). The `From<BatchError>` impl and related tests were omitted since `BatchError` doesn't exist.
2. **Uses `py.detach()`** instead of `py.allow_threads()` — PyO3 0.28 renamed this method.
3. **Cached Downloader** — `Downloader::new()` is called once and cached in `OnceLock`, preserving HTTP connection pools across calls. Plan didn't address this.
4. **`Config::with_defaults()`** — Added crate-internal constructor since `Config::new()` is a private pymethod.

### Test Count
3 tests: empty URL rejection, download with default config, download with explicit config.