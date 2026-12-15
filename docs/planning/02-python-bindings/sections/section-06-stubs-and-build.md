Now I have all the context needed. Let me generate the section content.

# Section 06: Type Stub Generation and Build Configuration

## Implementation Status: COMPLETE

## Overview

This section covers finalizing the Python package for distribution:

1. Adding `pyo3-stub-gen` annotations to all public types and functions so that `.pyi` type stubs are auto-generated. *(Done in sections 01-05)*
2. Adding a manual return-type override for the `to_dict()` method on `DownloadResult`. *(Done in this section)*
3. Updating `crates/python/Cargo.toml` with the new dependencies required by the implementation (tokio, tracing). *(Done in sections 03-04)*
4. Verifying the build pipeline (stub generation followed by maturin build) works end-to-end. *(Verified in this section)*
5. Fixing the Makefile to set `LD_LIBRARY_PATH` so `stub_gen` binary can find `libpython`. *(Unplanned fix done in this section)*

**Depends on:** section-05 (module registration) -- all types and functions must be registered in the module before stub annotations can be verified.

## Deviations from Plan

- **Stub annotations and Cargo.toml deps** were added in prior sections (01-05) rather than waiting for section-06, since they were needed for those sections to compile and pass tests.
- **`#[gen_stub]` override syntax**: Plan specified `imports = ["from typing import Any"]` with bracket syntax and `type_repr = "dict[str, Any]"`. Actual pyo3-stub-gen 0.18.0 API requires parentheses: `imports = ("typing")` with module-qualified `type_repr = "dict[str, typing.Any]"`. Functionally equivalent.
- **Makefile LD_LIBRARY_PATH**: Added unplanned fix so `make test-python` and `make build-python` work (stub_gen binary requires libpython at runtime).

---

## Files to Modify

- `/home/alec/github-projects/project-m/rust/dl-images/crates/python/Cargo.toml` -- add `tokio` and `tracing` dependencies
- `/home/alec/github-projects/project-m/rust/dl-images/crates/python/src/config.rs` -- add stub-gen annotations
- `/home/alec/github-projects/project-m/rust/dl-images/crates/python/src/result.rs` -- add stub-gen annotations with manual override
- `/home/alec/github-projects/project-m/rust/dl-images/crates/python/src/lib.rs` -- add stub-gen annotation on `download_images`
- `/home/alec/github-projects/project-m/rust/dl-images/crates/python/stub_gen.rs` -- no changes needed (already correct)
- `/home/alec/github-projects/project-m/rust/dl-images/Makefile` -- no structural changes needed (existing `build-python` target already runs stub_gen then maturin build)

---

## Tests First

### Build Verification Tests

These tests validate that the stub generation and build pipeline produce correct output. They should be run as shell commands or in a CI script rather than as Rust unit tests.

```bash
# Test: stub_gen binary compiles and runs without error
cargo run --package imgdl_python --bin stub_gen

# Test: Generated .pyi file exists after stub_gen
test -f /home/alec/github-projects/project-m/rust/dl-images/crates/python/imgdl.pyi

# Test: Generated .pyi file contains the Config class definition
grep 'class Config' /home/alec/github-projects/project-m/rust/dl-images/crates/python/imgdl.pyi

# Test: Generated .pyi file contains the DownloadResult class definition
grep 'class DownloadResult' /home/alec/github-projects/project-m/rust/dl-images/crates/python/imgdl.pyi

# Test: Generated .pyi file contains the download_images function
grep 'def download_images' /home/alec/github-projects/project-m/rust/dl-images/crates/python/imgdl.pyi

# Test: to_dict() return type is overridden to dict[str, Any] (not PyObject)
grep 'def to_dict.*dict\[str, Any\]' /home/alec/github-projects/project-m/rust/dl-images/crates/python/imgdl.pyi

# Test: maturin build --release completes successfully
cd /home/alec/github-projects/project-m/rust/dl-images/crates/python && maturin build --release

# Test: maturin develop installs the package and it can be imported
cd /home/alec/github-projects/project-m/rust/dl-images/crates/python && maturin develop
python -c "import imgdl; print(imgdl.__doc__)"

# Test: Built wheel targets ABI3 (check wheel filename contains abi3)
ls /home/alec/github-projects/project-m/rust/dl-images/target/wheels/*.whl | grep abi3
```

### Optional: Type Checker Verification

After stubs are generated and the package is installed, a type checker should accept correct usage.

```python
# verify_types.py -- run with: mypy verify_types.py or pyright verify_types.py
import imgdl

config = imgdl.Config(max_concurrent=50)
results: list[imgdl.DownloadResult] = imgdl.download_images(
    ["https://example.com/img.png"],
    output_dir="./out",
    config=config,
)
d: dict[str, object] = results[0].to_dict()
```

Running `mypy --strict verify_types.py` or `pyright --strict verify_types.py` should produce no errors if the stubs are correct.

---

## Implementation Details

### 1. Update Cargo.toml Dependencies

The file `/home/alec/github-projects/project-m/rust/dl-images/crates/python/Cargo.toml` must be updated to add runtime dependencies that the other sections require. This is placed in section-06 because it is the final assembly step, but these dependencies are consumed by code written in sections 03 and 04.

Add under `[dependencies]`:

```toml
[dependencies]
pyo3 = { version = "0.28", features = ["extension-module", "abi3-py310"] }
pyo3-stub-gen = "0.18.0"
imgdl_core = { path = "../core" }
tokio = { version = "1", features = ["rt-multi-thread", "signal"] }
tracing = "0.1"
```

The `tokio` dependency with `rt-multi-thread` is needed for the Tokio runtime created in `runtime.rs`. The `signal` feature is needed for SIGINT handling. The `tracing` crate is used for the runtime thread count mismatch warning in `runtime.rs`.

Note: `serde_json` is NOT needed. The `to_dict()` method builds a Python dict directly using PyO3's dict API.

### 2. Stub-Gen Annotations on Config

In `/home/alec/github-projects/project-m/rust/dl-images/crates/python/src/config.rs`, the `Config` struct and its `impl` block must have the pyo3-stub-gen derive macros placed **before** the PyO3 macros.

The ordering of attributes matters -- `#[gen_stub_pyclass]` must come before `#[pyclass]`, and `#[gen_stub_pymethods]` must come before `#[pymethods]`.

```rust
#[gen_stub_pyclass]
#[pyclass(frozen)]
struct Config {
    // ... all fields with #[pyo3(get)]
}

#[gen_stub_pymethods]
#[pymethods]
impl Config {
    #[new]
    #[pyo3(signature = (...))]
    fn new(/* ... */) -> PyResult<Self> { /* ... */ }
}
```

No manual overrides are needed for Config -- all its fields and constructor parameters map to standard Python types that pyo3-stub-gen handles automatically.

### 3. Stub-Gen Annotations on DownloadResult with Manual Override

In `/home/alec/github-projects/project-m/rust/dl-images/crates/python/src/result.rs`, the `DownloadResult` struct and its `impl` block require the same annotation pattern, **plus** a manual override on the `to_dict()` method.

```rust
#[gen_stub_pyclass]
#[pyclass(frozen)]
struct DownloadResult {
    // ... all fields with #[pyo3(get)]
}

#[gen_stub_pymethods]
#[pymethods]
impl DownloadResult {
    fn __repr__(&self) -> String { /* ... */ }

    /// Return all fields as a Python dictionary.
    #[gen_stub(override_return_type(type_repr = "dict[str, Any]", imports = ["from typing import Any"]))]
    fn to_dict(&self, py: Python<'_>) -> PyResult<PyObject> { /* ... */ }
}
```

The `#[gen_stub(...)]` attribute on `to_dict()` is critical. Without it, the generated stub would show the return type as `PyObject` or `Any`, which is not useful for type checking. The override ensures the `.pyi` file contains:

```python
def to_dict(self) -> dict[str, Any]: ...
```

The `imports` parameter ensures `from typing import Any` is added to the generated stub file.

### 4. Stub-Gen Annotation on download_images

In `/home/alec/github-projects/project-m/rust/dl-images/crates/python/src/lib.rs`, the `download_images` function must have `#[gen_stub_pyfunction]` placed before `#[pyfunction]`:

```rust
#[gen_stub_pyfunction]
#[pyfunction]
#[pyo3(signature = (urls, output_dir=".", config=None))]
fn download_images(
    py: Python<'_>,
    urls: Vec<String>,
    output_dir: &str,
    config: Option<&Config>,
) -> PyResult<Vec<DownloadResult>> {
    // ...
}
```

No manual overrides are needed here -- `Vec<DownloadResult>` maps to `list[DownloadResult]` automatically, and `Option<&Config>` maps to `Config | None`.

### 5. Stub Info Gatherer Macro

The existing `define_stub_info_gatherer!(stub_info);` call at the bottom of `lib.rs` collects all annotated types automatically. It does not need any changes. It scans all items annotated with `#[gen_stub_pyclass]`, `#[gen_stub_pymethods]`, and `#[gen_stub_pyfunction]` across the entire crate (including submodules like `config.rs` and `result.rs`).

### 6. Stub Generation Binary

The existing `/home/alec/github-projects/project-m/rust/dl-images/crates/python/stub_gen.rs` requires no changes:

```rust
use pyo3_stub_gen::Result;

fn main() -> Result<()> {
    let stub = imgdl::stub_info()?;
    stub.generate()?;
    Ok(())
}
```

This binary generates `imgdl.pyi` in the crate root directory (`crates/python/imgdl.pyi`). The file is also cleaned up by `make clean`.

### 7. Build Pipeline

The existing Makefile target at `/home/alec/github-projects/project-m/rust/dl-images/Makefile` handles the correct build order:

```make
build-python:
	cargo run --package imgdl_python --bin stub_gen
	cd crates/python && maturin build --release
```

This runs stub generation first, then builds the wheel. The order is important because the `.pyi` file should be included in the wheel.

### 8. ABI3 Considerations

The project uses `abi3-py310` (set in `Cargo.toml` via the `pyo3` features and in `pyproject.toml` via `requires-python = ">=3.10"`). This means:

- A single compiled `.so`/`.pyd` works with Python 3.10 and all later versions.
- No per-version wheels are needed.
- The frozen `#[pyclass]` pattern is fully compatible with ABI3.
- The stub file is version-independent (no conditional type annotations needed).

### 9. Expected .pyi Output

After running stub generation, the generated `/home/alec/github-projects/project-m/rust/dl-images/crates/python/imgdl.pyi` should contain content shaped like:

```python
from typing import Any


class Config:
    buffer_size: int
    connections_per_host: int
    dns_cache_ttl_secs: int
    max_concurrent: int
    max_concurrent_per_host: int
    max_retries: int
    retry_base_delay_ms: int
    connect_timeout_secs: float
    request_timeout_secs: float
    batch_timeout_secs: float | None
    naming_strategy: str
    write_metadata: bool
    write_summary: bool
    runtime_threads: int

    def __init__(
        self,
        *,
        buffer_size: int = ...,
        connections_per_host: int = ...,
        # ... all other fields with defaults
    ) -> None: ...


class DownloadResult:
    url: str
    success: bool
    path: str | None
    error: str | None
    size_bytes: int | None
    elapsed_ms: float | None
    content_hash: str | None
    retries_attempted: int | None

    def __repr__(self) -> str: ...
    def to_dict(self) -> dict[str, Any]: ...


def download_images(
    urls: list[str],
    output_dir: str = ...,
    config: Config | None = ...,
) -> list[DownloadResult]: ...
```

The exact formatting depends on pyo3-stub-gen's output style, but the types and structure should match. Verify the key elements listed in the test section above.

---

## Verification Checklist

After implementation, confirm:

1. `cargo build -p imgdl_python` compiles without errors (all dependencies resolve).
2. `cargo run --package imgdl_python --bin stub_gen` produces `crates/python/imgdl.pyi` without errors.
3. The generated `.pyi` file contains `class Config`, `class DownloadResult`, and `def download_images`.
4. The `to_dict()` method in the `.pyi` file shows return type `dict[str, Any]`, not `PyObject`.
5. `make build-python` succeeds end-to-end.
6. The resulting wheel filename contains `abi3` confirming ABI3 compatibility.