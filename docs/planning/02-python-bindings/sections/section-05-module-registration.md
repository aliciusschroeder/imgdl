# Section 05 -- Module Registration

## Overview

This section covers the PyO3 module definition in `lib.rs` that registers all public types and functions into the `imgdl` Python module. It wires together the `Config` class (section-01), the `DownloadResult` class (section-02), and the `download_images` function (section-04) into a single cohesive Python module. It also establishes the internal module structure (`mod` declarations) for the crate.

## Dependencies

- **section-01-config**: Provides the `Config` pyclass (defined in `config.rs`)
- **section-02-result**: Provides the `DownloadResult` pyclass (defined in `result.rs`)
- **section-04-download-function**: Provides the `download_images` pyfunction (defined in `lib.rs` or imported from a submodule)

All three must be implemented before this section can compile and pass tests.

## Tests First

### Python Integration Tests

These tests verify the module is correctly assembled. They run after `maturin develop` installs the package. The test file is `/home/alec/github-projects/project-m/rust/dl-images/crates/python/tests/test_module.py`.

```python
"""Tests for imgdl module registration and structure."""


def test_import_imgdl():
    """import imgdl succeeds without error."""
    import imgdl


def test_config_accessible():
    """imgdl.Config is accessible as a module-level class."""
    import imgdl

    assert hasattr(imgdl, "Config")
    assert callable(imgdl.Config)


def test_download_result_accessible():
    """imgdl.DownloadResult is accessible as a module-level class."""
    import imgdl

    assert hasattr(imgdl, "DownloadResult")


def test_download_images_callable():
    """imgdl.download_images is accessible and callable."""
    import imgdl

    assert hasattr(imgdl, "download_images")
    assert callable(imgdl.download_images)


def test_module_has_docstring():
    """Module-level docstring is present."""
    import imgdl

    assert imgdl.__doc__ is not None
    assert len(imgdl.__doc__) > 0


def test_config_has_docstring():
    """Config class has a docstring."""
    import imgdl

    assert imgdl.Config.__doc__ is not None


def test_download_images_has_docstring():
    """download_images function has a docstring."""
    import imgdl

    assert imgdl.download_images.__doc__ is not None
```

These are integration tests that require a built wheel. They are not Rust unit tests and cannot be validated via `cargo test`. They should be run with `pytest` after `maturin develop`.

### Rust Compilation Test

There is no dedicated Rust unit test for module registration itself -- the verification is that `cargo test -p imgdl_python` compiles successfully, and the Python integration tests above pass. If the module registration is wrong (e.g., a class is not added), the Python tests will catch it.

## Implementation

### File: `/home/alec/github-projects/project-m/rust/dl-images/crates/python/src/lib.rs`

This is the main crate file. It replaces the existing boilerplate (`hello()`, `add()` functions) with the production module definition.

**What this file must do:**

1. Declare submodules via `mod` statements for the internal crate structure.
2. Re-export the public types so they are accessible within the crate and for stub generation.
3. Define the `#[pymodule]` function that registers all classes and functions.
4. Keep the `define_stub_info_gatherer!(stub_info)` macro call for stub generation support.

**Module declarations:**

```rust
mod config;
mod result;
mod runtime;
```

These correspond to the files:
- `/home/alec/github-projects/project-m/rust/dl-images/crates/python/src/config.rs` (section-01)
- `/home/alec/github-projects/project-m/rust/dl-images/crates/python/src/result.rs` (section-02)
- `/home/alec/github-projects/project-m/rust/dl-images/crates/python/src/runtime.rs` (section-03)

**Re-exports for internal use and stub generation:**

```rust
use config::Config;
use result::DownloadResult;
```

The `download_images` function can either live directly in `lib.rs` or in a submodule. Based on the plan (section 4), it lives in `lib.rs` since it is the primary entry point and ties together all submodules.

**The `#[pymodule]` function:**

```rust
/// High-performance image downloader.
///
/// Download images from URLs concurrently with configurable retry,
/// timeout, and concurrency settings.
#[pymodule]
fn imgdl(m: &Bound<'_, PyModule>) -> PyResult<()> {
    m.add_class::<Config>()?;
    m.add_class::<DownloadResult>()?;
    m.add_function(wrap_pyfunction!(download_images, m)?)?;
    Ok(())
}
```

Key details:

- The module function name `imgdl` must match the library name in `Cargo.toml` (`[lib] name = "imgdl"`). This is already the case.
- `m.add_class::<Config>()?` registers the `Config` class so it is accessible as `imgdl.Config` in Python.
- `m.add_class::<DownloadResult>()?` registers the `DownloadResult` class so it is accessible as `imgdl.DownloadResult`.
- `m.add_function(wrap_pyfunction!(download_images, m)?)` registers the `download_images` function so it is callable as `imgdl.download_images(...)`.
- The doc comment on the `imgdl` function becomes the module-level `__doc__` string in Python.

**Stub info gatherer:**

The macro call `define_stub_info_gatherer!(stub_info)` must remain at the end of `lib.rs`. This macro collects all items annotated with `#[gen_stub_pyclass]`, `#[gen_stub_pymethods]`, and `#[gen_stub_pyfunction]` across the crate. The existing `stub_gen.rs` binary calls `imgdl::stub_info()` to generate `.pyi` files. No changes needed to the binary.

**Complete `lib.rs` structure (skeleton):**

```rust
use pyo3::prelude::*;
use pyo3_stub_gen::define_stub_info_gatherer;

mod config;
mod result;
mod runtime;

use config::Config;
use result::DownloadResult;

// The download_images function is defined here (see section-04).
// It uses config::python_config_to_core, result::core_result_to_python,
// and runtime::get_runtime internally.

/// Download images from URLs to the output directory.
///
/// ... (full docstring from section 4.1)
#[gen_stub_pyfunction]
#[pyfunction]
#[pyo3(signature = (urls, output_dir=".", config=None))]
fn download_images(
    py: Python<'_>,
    urls: Vec<String>,
    output_dir: &str,
    config: Option<&Config>,
) -> PyResult<Vec<DownloadResult>> {
    // Implementation in section-04
    todo!()
}

/// High-performance image downloader.
///
/// Download images from URLs concurrently with configurable retry,
/// timeout, and concurrency settings.
#[pymodule]
fn imgdl(m: &Bound<'_, PyModule>) -> PyResult<()> {
    m.add_class::<Config>()?;
    m.add_class::<DownloadResult>()?;
    m.add_function(wrap_pyfunction!(download_images, m)?)?;
    Ok(())
}

define_stub_info_gatherer!(stub_info);
```

### Docstrings

PyO3 uses Rust doc comments (`///`) as Python docstrings. Every public item registered in the module must have a doc comment:

- The `#[pymodule] fn imgdl(...)` function gets the module-level docstring.
- The `Config` struct gets its docstring from its `///` comment (defined in section-01's `config.rs`).
- The `DownloadResult` struct gets its docstring from its `///` comment (defined in section-02's `result.rs`).
- The `download_images` function gets its docstring from its `///` comment (defined in this file or section-04).

The module docstring should describe what `imgdl` does at a high level. Something like the example shown above in the `#[pymodule]` function.

### Visibility Considerations

The submodule types (`Config`, `DownloadResult`) must be `pub` or `pub(crate)` within their respective files so that `lib.rs` can import and use them. Specifically:

- `config::Config` must be `pub(crate)` or `pub` (PyO3's `#[pyclass]` requires at least `pub` visibility for the struct).
- `result::DownloadResult` must be `pub(crate)` or `pub`.
- `config::python_config_to_core` must be `pub(crate)` so `lib.rs` can call it from `download_images`.
- `result::core_result_to_python` must be `pub(crate)` so `lib.rs` can call it from `download_images`.
- `runtime::get_runtime` must be `pub(crate)` so `lib.rs` can call it from `download_images`.

PyO3's `#[pyclass]` macro requires the struct to be `pub`. The helper functions (`python_config_to_core`, `core_result_to_python`, `get_runtime`) should be `pub(crate)` since they are internal implementation details not exposed to Python.

### Removing Boilerplate

The existing `lib.rs` contains `hello()` and `add()` functions that wrap `imgdl_core::hello()` and `imgdl_core::add()`. These must be entirely removed along with their module registrations. The corresponding core functions (`imgdl_core::hello()`, `imgdl_core::add()`) are boilerplate too but belong to the core crate (split 01) and are out of scope for this section.

### No Changes to `Cargo.toml`

The `Cargo.toml` dependency additions (`tokio`, `tracing`) are handled in section-06 (stubs-and-build). This section only modifies `lib.rs`.

### No Changes to `stub_gen.rs`

The existing stub generation binary at `/home/alec/github-projects/project-m/rust/dl-images/crates/python/stub_gen.rs` already calls `imgdl::stub_info()` and generates stubs. No changes are needed. It will automatically pick up the new types because `define_stub_info_gatherer!` collects all annotated items from the entire crate.

## Verification

After implementation, verify with:

1. `cargo check -p imgdl_python` -- confirms the module compiles (requires sections 01, 02, 03, 04 to be in place).
2. `maturin develop` followed by `pytest tests/test_module.py` -- confirms all classes and functions are accessible from Python with correct docstrings.

## Implementation Notes

**Files modified:**
- `crates/python/src/lib.rs` — Added module registration (`add_class`, `add_function`), improved module docstring, added `#[gen_stub_pyfunction]` annotation
- `crates/python/src/result.rs` — Added `#[gen_stub_pyclass]` and `#[gen_stub_pymethods]` annotations plus `use pyo3_stub_gen::derive::*;` import

**Files created:**
- `crates/python/tests/test_module.py` — Python integration tests (7 tests for module structure)

**Deviations from plan:**
- Plan suggested `pub use` for re-exports; code review identified `use` (crate-private) as sufficient since `stub_gen.rs` only accesses `imgdl::stub_info()`. Changed to `use` during review.
- Stub generation annotations (`#[gen_stub_pyclass]`, `#[gen_stub_pymethods]`) were retroactively added to `result.rs` in this section rather than in section-02, since section-05 is the integration point that wires stub generation together.
- `cargo test -p imgdl_python` could not run due to system Python lacking shared library for PyO3 `auto-initialize`. Verified via `cargo check -p imgdl_python` (lib + stub_gen binary both compile). Full Python integration tests deferred to section-06/07 after `pyproject.toml` and Python env are configured.