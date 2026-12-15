# Complete Specification — Python Bindings (imgdl)

## Overview

Build the PyO3 wrapper (`crates/python`, `imgdl_python`) that exposes the core download engine to Python with a simple batch-oriented API. The Python package is named `imgdl`.

This split wraps the core's public API from `crates/core` (imgdl_core). It depends on the core download engine (split 01) providing: `Config`, `DownloadResult`, `NamingStrategy`, and `download_batch()`.

## Python API Design

### Primary Function

```python
import imgdl

results = imgdl.download_images(
    urls=["https://example.com/img1.jpg", "https://example.com/img2.jpg"],
    output_dir="/path/to/output",  # optional, defaults to "."
    config=imgdl.Config(
        buffer_size=65536,
        max_concurrent=100,
        naming_strategy="content_hash",
        write_metadata=True,
        write_summary=True,
        runtime_threads=4,
    ),
)

for r in results:
    print(r.url, r.success, r.path, r.error)
    print(r.to_dict())
```

### Function Signature

```python
def download_images(
    urls: list[str],
    output_dir: str = ".",
    config: Config | None = None,
) -> list[DownloadResult]: ...
```

- `urls` — required, list of image URLs
- `output_dir` — optional, defaults to current directory `"."`
- `config` — optional, defaults to `Config()` with all defaults

### Config Class

**Frozen (immutable)** pyclass — created once with keyword arguments, cannot be modified after construction.

```python
class Config:
    def __init__(
        self,
        buffer_size: int = 65536,
        max_concurrent: int = 100,
        naming_strategy: str = "content_hash",
        write_metadata: bool = True,
        write_summary: bool = True,
        runtime_threads: int = 0,  # 0 = Tokio default (num CPUs)
        # Additional fields from core Config as needed
    ) -> None: ...
```

Fields (all read-only via `#[pyo3(get)]`):
- `buffer_size` — Pre-allocated download buffer size in bytes
- `max_concurrent` — Maximum concurrent downloads
- `naming_strategy` — String literal: `"content_hash"`, `"url_based"`, `"sequential"`, `"file_header"`
- `write_metadata` — Write per-file metadata JSON sidecars
- `write_summary` — Write summary.json with batch metrics
- `runtime_threads` — Tokio runtime thread count (0 = default)

Implementation notes:
- Use `#[pyclass(frozen)]` for thread safety and no borrow-checking overhead
- Accept `naming_strategy` as a string, validate and convert to core `NamingStrategy` enum internally
- Invalid naming strategy strings → `ValueError`

### DownloadResult Class

**Frozen (immutable)** pyclass with `__repr__` and `to_dict()`.

```python
class DownloadResult:
    url: str
    success: bool
    path: str | None
    error: str | None
    size_bytes: int | None
    elapsed_ms: float | None

    def __repr__(self) -> str: ...
    def to_dict(self) -> dict[str, Any]: ...
```

Implementation notes:
- Use `#[pyclass(frozen)]` — results are immutable once created
- `to_dict()` returns a Python dict for easy JSON serialization
- `__repr__` provides readable string like `DownloadResult(url='...', success=True, path='...')`

### NamingStrategy

Exposed as **string literals only** — no Python enum class. Accepted values:
- `"content_hash"` — SHA-256 hash of image bytes
- `"url_based"` — Derived from URL path
- `"sequential"` — Sequential numbering (0001, 0002, ...)
- `"file_header"` — Based on file magic bytes

Validation happens at Config construction time. Invalid strings raise `ValueError`.

## Tokio Runtime Architecture

### Module-Level Runtime

Use `std::sync::OnceLock` to create a single shared Tokio runtime at module level:

- Runtime persists across `download_images()` calls
- Connection pools, DNS caches survive between calls
- Thread count configurable via `Config.runtime_threads`
- Default: Tokio's default (number of CPUs)

### Runtime Initialization Strategy

The runtime thread count comes from Config, but the runtime is created once. Strategy:
- First call to `download_images()` initializes the runtime with the provided Config's `runtime_threads`
- Subsequent calls reuse the same runtime regardless of Config changes
- If `runtime_threads=0`, use Tokio default

### GIL Management

- Release GIL with `py.allow_threads()` before `rt.block_on()`
- All async download work runs with GIL released
- GIL re-acquired only when converting `Vec<DownloadResult>` to Python objects
- No progress callbacks, so no GIL re-acquisition during downloads

## Error Handling

### Fatal Errors (Python Exceptions)

Use **built-in Python exceptions only**:

| Error | Python Exception |
|-------|-----------------|
| Invalid config (bad naming_strategy, negative values) | `ValueError` |
| Filesystem permission denied | `OSError` |
| Runtime creation failure | `RuntimeError` |
| Empty URL list | `ValueError` |

### Per-URL Errors (In Result Objects)

Per-URL failures are captured in `DownloadResult`, not raised as exceptions:
- `success=False`, `error="HTTP 404: Not Found"`, `path=None`
- Download continues for remaining URLs even if some fail

### Error Translation Pattern

Implement `From<CoreError> for PyErr` in the bindings layer, mapping core error types to appropriate built-in Python exceptions.

## Type Stubs

### pyo3-stub-gen Integration

Already scaffolded with pyo3-stub-gen v0.18.0:
- All public types annotated with `#[gen_stub_pyclass]`
- All public methods annotated with `#[gen_stub_pymethods]`
- Functions annotated with `#[gen_stub_pyfunction]`
- `define_stub_info_gatherer!(stub_info)` in lib.rs
- `stub_gen.rs` binary generates `.pyi` files

Stub generation order: `#[gen_stub_*]` macros **before** `#[pyclass]`/`#[pymethods]`/`#[pyfunction]`.

### Type Annotations

All fields use standard Python types in stubs:
- `int`, `float`, `str`, `bool` — automatic mapping
- `list[str]` — from `Vec<String>`
- `str | None` — from `Option<String>`
- `dict[str, Any]` — for `to_dict()` return type (needs manual override)

## Build & Packaging

### Existing Infrastructure

- **Maturin 1.x** build system (pyproject.toml)
- **ABI3 stable ABI** targeting Python 3.10+ (single `.so`)
- **Release profile**: `opt-level = "s"`, LTO enabled
- **Build command**: `make build-python` (runs stub_gen then maturin build)

### Dependencies

Current (`Cargo.toml` for `crates/python`):
- `pyo3 = "0.28"` with `extension-module`, `abi3-py310`
- `pyo3-stub-gen = "0.18.0"`
- `imgdl_core` path dependency

To add:
- `tokio` — for the module-level runtime (features: `rt-multi-thread`)
- `serde_json` — for `to_dict()` implementation (or use PyO3's dict conversion directly)

## Constraints

- **ABI3 (py310+):** Single `.so` for all Python 3.10+ versions
- **Batch-oriented:** No streaming/async Python API. Synchronous function, blocks with GIL released
- **No external Python dependencies:** Single compiled extension module
- **No progress callbacks:** Simple call → wait → results pattern
- **Frozen classes:** Config and DownloadResult are immutable after construction
- **Built-in exceptions only:** No custom Python exception classes
- **String-based naming strategy:** No Python enum for NamingStrategy

## Development Strategy

This split is implemented **alongside the core engine** (split 01). It assumes core types (`Config`, `DownloadResult`, `NamingStrategy`, `download_batch()`) exist. Tests are designed to work once the core API is available.

## What This Split Does NOT Cover

- Core download engine implementation (see `01-core-download-engine/spec.md`)
- WASM bindings (deferred)
- Python packaging/distribution (pip, maturin publish, etc.)
- Async Python API (only synchronous batch API)
- Progress callbacks or streaming results
