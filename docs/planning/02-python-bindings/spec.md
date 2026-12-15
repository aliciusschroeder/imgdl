# Python Bindings — spec.md

## Overview

Build the PyO3 wrapper (`crates/python`, `imgdl_python`) that exposes the core download engine to Python with a simple batch-oriented API. The Python package is named `imgdl`.

**Reference:** See `planning/requirements.md` for full project requirements.
**Interview context:** See `planning/deep_project_interview.md` for decision rationale.

## Depends On

- **01-core-download-engine:** This split wraps the core's public API. It needs:
  - `Config` struct → exposed as Python class/dataclass
  - `DownloadResult` type → exposed as Python class or dict
  - `NamingStrategy` enum → exposed as Python enum or string literal
  - `download_batch()` async function → wrapped as synchronous Python function

## Python API Design

### Primary Function

```python
import imgdl

results = imgdl.download_images(
    urls=["https://example.com/img1.jpg", "https://example.com/img2.jpg", ...],
    output_dir="/path/to/output",
    config=imgdl.Config(
        buffer_size=65536,
        max_concurrent=100,
        naming_strategy="content_hash",
        write_metadata=True,
        write_summary=True,
    ),
)

# results is a list of DownloadResult objects
for r in results:
    print(r.url, r.success, r.path, r.error)
```

### Configuration

- Expose `Config` as a Python class with keyword arguments and sensible defaults
- All config fields should be optional (defaults from Rust)
- Use Python-friendly naming (snake_case, not camelCase)

### Results

- Each `DownloadResult` should be inspectable from Python
- Fields: `url`, `success` (bool), `path` (Optional[str]), `error` (Optional[str]), `size_bytes` (Optional[int]), `elapsed_ms` (Optional[float])

## Key Technical Challenges

### 1. Tokio Runtime Bridging
- The core library uses async Tokio. Python calls are synchronous (batch function).
- Must create/manage a Tokio runtime within the Python module.
- Options: create runtime per call, or maintain a module-level runtime.
- Must release the GIL during the Rust async execution so Python threads aren't blocked.

### 2. GIL Management
- Release GIL with `py.allow_threads()` during the actual download work.
- Only hold GIL when converting results back to Python objects.
- This is critical for performance when used alongside Python threading/multiprocessing.

### 3. Error Translation
- Core Rust errors must be translated to Python exceptions or result objects.
- Per-URL errors are part of the result list (not exceptions).
- Fatal errors (invalid config, filesystem permissions) should raise Python exceptions.

### 4. Type Stubs
- Already using `pyo3-stub-gen` for `.pyi` generation.
- Ensure all public types have proper type annotations for IDE support.
- Stub generation binary already exists at `crates/python/stub_gen.rs`.

## Existing Scaffolding

The crate already has:
- PyO3 module setup with `#[pymodule] fn imgdl`
- pyo3-stub-gen integration
- ABI3 stable ABI targeting Python 3.10+
- Stub generation binary

## Constraints

- **ABI3 (py310+):** Already configured. Produces a single `.so` compatible with Python 3.10+.
- **Batch-oriented:** No streaming/async interface from Python side. Python calls the function, blocks (with GIL released), gets all results back.
- **No external Python dependencies:** The binding is a single compiled extension module.

## What This Split Does NOT Cover

- Core download engine implementation (see `01-core-download-engine/spec.md`)
- WASM bindings (deferred)
- Python packaging/distribution (pip, maturin, etc.) — can be addressed separately
