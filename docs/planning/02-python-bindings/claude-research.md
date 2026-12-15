# Research Findings — Python Bindings

## Part 1: Codebase Analysis

### Project Structure

The project is a **monorepo workspace** with three crates:

```
rust/dl-images/
├── crates/core/          # Core download engine (imgdl_core)
├── crates/python/        # Python bindings (imgdl_python)
├── crates/wasm/          # WebAssembly bindings (imgdl_wasm)
├── planning/             # Specification and planning docs
├── Cargo.toml           # Workspace manifest
├── Makefile             # Build automation
└── README.md
```

### Core Crate (`crates/core/` — imgdl_core)

**Current state:** Boilerplate scaffold only (`hello()`, `add()` functions, basic tests). No dependencies yet in Cargo.toml.

**Planned public API** (from 01-core-download-engine spec):
- `Config` struct — buffer_size, max_concurrent, naming_strategy, write_metadata, write_summary, timeouts, etc.
- `NamingStrategy` enum — UrlBased, Sequential, ContentHash, FileHeader
- `DownloadResult` struct — url, success, path, error, size_bytes, elapsed_ms
- `async fn download_batch(urls, output_dir, config) -> Vec<DownloadResult>`

**Expected core dependencies** (not yet added): tokio, hyper, hyper-util, rustls, tokio-rustls, http, bytes, serde, serde_json

### Python Crate (`crates/python/` — imgdl_python)

**Current state:** Basic PyO3 scaffolding with stub generation.

**`src/lib.rs`:**
```rust
use pyo3::prelude::*;
use pyo3_stub_gen::define_stub_info_gatherer;
use pyo3_stub_gen::derive::*;

#[gen_stub_pyfunction]
#[pyfunction]
fn hello() -> String { imgdl_core::hello() }

#[gen_stub_pyfunction]
#[pyfunction]
fn add(a: i32, b: i32) -> i32 { imgdl_core::add(a, b) }

#[pymodule]
fn imgdl(m: &Bound<'_, PyModule>) -> PyResult<()> {
    m.add_function(wrap_pyfunction!(hello, m)?)?;
    m.add_function(wrap_pyfunction!(add, m)?)?;
    Ok(())
}

define_stub_info_gatherer!(stub_info);
```

**`Cargo.toml`:**
- `pyo3 = "0.28"` with features `extension-module`, `abi3-py310`
- `pyo3-stub-gen = "0.18.0"`
- `imgdl_core` path dependency
- Library name: `imgdl`, crate-type: `["cdylib", "rlib"]`

**`stub_gen.rs`:** Minimal binary that calls `stub_info()?.generate()?`

**`pyproject.toml`:** Maturin 1.x build system, Python >=3.10

### Build System

```makefile
build-python:
	cargo run --package imgdl_python --bin stub_gen
	cd crates/python && maturin build --release

test:
	cd crates/core && cargo test
```

**Release profile:** `opt-level = "s"`, LTO enabled.

### Testing Setup

- Standard Rust `#[cfg(test)]` module with `assert_eq!` macros
- No external test frameworks yet (no tokio-test, mockito, tempfile, etc.)
- Tests run via `cargo test -p imgdl_core` or `make test`

---

## Part 2: Web Research — PyO3 Best Practices

### PyO3 Python Classes

**Exposing structs as Python classes:**
- Use `#[pyclass]` + `#[pymethods]` with `#[new]` constructor
- Field access: `#[pyo3(get, set)]` for simple fields, `#[getter]`/`#[setter]` methods for validation
- **Frozen classes** (`#[pyclass(frozen)]`): Recommended for immutable result types — uses `Sync` semantics, avoids `RefCell` borrow-checking overhead, thread-safe by default

**Wrapping Rust enums:**
- Simple enums (unit variants only): Use `#[pyclass(eq, eq_int)]` — auto-generates `__richcmp__`, `__int__`, `__repr__`
- Complex enums (struct/tuple variants): Each variant becomes a Python subclass. Limitation: max 12 fields per variant.
- For the `NamingStrategy` enum (unit variants), `#[pyclass(eq, eq_int)]` is appropriate. But the spec wants string-based usage (`"content_hash"`), so a string-accepting approach may be preferred.

**Module organization:**
- Declarative modules with `#[pymodule]` and `#[pymodule_export]` for re-exporting
- Nested `#[pymodule]` blocks create submodules
- `multiple-pymethods` feature allows splitting `#[pymethods]` across `impl` blocks

**Error handling:**
- Return `PyResult<T>` from all fallible functions
- Implement `From<CoreError> for PyErr` in the bindings layer
- Map to appropriate Python exception types (PyValueError, PyOSError, PyConnectionError, etc.)
- Custom exceptions via `create_exception!` macro

Sources:
- [PyO3 Python Classes Guide](https://pyo3.rs/v0.27.2/class.html)
- [PyO3 Module Guide](https://pyo3.rs/main/module.html)
- [PyO3 Error Handling Guide](https://pyo3.rs/main/function/error-handling.html)

### Tokio Runtime Bridging with PyO3

**Recommended pattern: Module-level runtime with `OnceLock`:**

```rust
use std::sync::OnceLock;
use tokio::runtime::Runtime;

static RUNTIME: OnceLock<Runtime> = OnceLock::new();

fn get_runtime() -> &'static Runtime {
    RUNTIME.get_or_init(|| Runtime::new().expect("Failed to create Tokio runtime"))
}

#[pyfunction]
fn download_images(py: Python<'_>, urls: Vec<String>) -> PyResult<Vec<DownloadResult>> {
    let rt = get_runtime();
    py.allow_threads(|| {
        rt.block_on(async { do_downloads(urls).await })
    })
    .map_err(|e| PyErr::from(e))
}
```

**Why module-level runtime (not per-call):**
- Avoids overhead of creating/destroying runtime per call
- Persistent connection pools, DNS caches across calls
- Warm thread pool

**GIL management critical rules:**
- **Always** release GIL with `py.allow_threads()` before `block_on`
- Only hold GIL when converting results to Python objects
- Re-acquire briefly with `Python::with_gil()` if needed inside async code
- API rename in PyO3 0.26+: `allow_threads()` → `detach()`, `with_gil()` → `attach()` (old names still work)

**Alternative — `experimental-async` feature:**
- PyO3 0.21+ supports `async fn` in `#[pyfunction]` — returns Python `Coroutine`
- Requires Python caller to use `asyncio`
- **Not suitable for our use case** (synchronous batch API)

**Free-threaded Python (3.13t+) considerations:**
- Use `#[pyclass(frozen)]` for thread-safe types
- Use `#[pymodule(gil_used = false)]` if code is thread-safe
- Use `PyOnceLock` instead of `OnceLock` for Python object caching

Sources:
- [Tokio Bridging Guide](https://tokio.rs/tokio/topics/bridging)
- [PyO3 GIL Discussion #3045](https://github.com/PyO3/pyo3/discussions/3045)
- [PyO3 Free-Threading Guide](https://pyo3.rs/v0.27.2/free-threading.html)

### pyo3-stub-gen Type Stub Generation

**Current state:** v0.18.0 (Jan 2025), requires PyO3 >= 0.26.0.

**Available derive macros:**
| Macro | Purpose |
|---|---|
| `#[gen_stub_pyclass]` | Generates stub for `#[pyclass]` |
| `#[gen_stub_pymethods]` | Generates stub for `#[pymethods]` |
| `#[gen_stub_pyfunction]` | Generates stub for `#[pyfunction]` |
| `#[gen_stub(skip)]` | Excludes an item from stubs |
| `#[gen_stub(default = "...")]` | Default value for parameters |
| `#[gen_stub(override_type(...))]` | Manual type override |

**Automatic type mappings work for:** int types → `int`, float → `float`, String → `str`, bool → `bool`, Vec<T> → `list[T]`, HashMap → `dict`, Option<T> → `T | None`, PyResult<T> → `T`.

**Manual overrides needed for:** `Bound<'_, PyAny>`, callbacks/callables, complex generics, lifetime types.

**Important:** `#[gen_stub_*]` macros must appear **before** the corresponding `#[pyclass]`/`#[pymethods]`/`#[pyfunction]` macros.

**Build integration:** Run `cargo run --bin stub_gen` before `maturin build`. Maturin auto-discovers `.pyi` files. Include `py.typed` marker for PEP 561 compliance.

**Alternative:** PyO3 has an `experimental-inspect` feature with `pyo3-introspection` crate, but it's still work-in-progress. Use pyo3-stub-gen for production.

Sources:
- [pyo3-stub-gen on crates.io](https://crates.io/crates/pyo3-stub-gen)
- [pyo3-stub-gen GitHub](https://github.com/Jij-Inc/pyo3-stub-gen)
- [PyO3 Type Stub Guide](https://pyo3.rs/main/type-stub.html)

---

## Key Recommendations for Implementation

1. **Module-level Tokio runtime via `OnceLock`** — persist connection pools and DNS caches across calls
2. **`#[pyclass(frozen)]` for `DownloadResult`** — immutable, thread-safe, no borrow-checking overhead
3. **`Config` as mutable `#[pyclass]`** with `#[pyo3(get, set)]` fields and `#[new]` constructor with defaults
4. **`NamingStrategy` as string-accepting** — accept `"content_hash"`, `"url_based"`, etc. from Python, convert internally
5. **Error translation in bindings layer** — `From<CoreError> for PyErr` mapping to PyValueError, PyOSError, etc.
6. **pyo3-stub-gen annotations on all public types** — `#[gen_stub_pyclass]`, `#[gen_stub_pymethods]`, `#[gen_stub_pyfunction]`
7. **GIL release during all async work** — `py.allow_threads(|| rt.block_on(async { ... }))`
8. **Testing needs:** tokio-test for async, tempfile for filesystem, possibly mockall or wiremock for HTTP mocking
