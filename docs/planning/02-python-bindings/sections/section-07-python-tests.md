Now I have all the context I need. Let me generate the section content.

# Section 07: Python Integration Tests

## Overview

This section covers the Python-side integration tests for the `imgdl` package. These tests run via `pytest` after the native extension has been built and installed with `maturin develop`. They verify that the PyO3 bindings are correctly exposed, that Python types behave as expected, and that error cases raise appropriate Python exceptions.

**Dependencies:** This section depends on all prior sections being complete:
- section-01-config (Config pyclass)
- section-02-result (DownloadResult pyclass)
- section-03-runtime (Tokio runtime management)
- section-04-download-function (download_images pyfunction)
- section-05-module-registration (module wiring)
- section-06-stubs-and-build (stub generation, build configuration)

**Prerequisites:** Before running these tests, the package must be installed in a virtual environment via `maturin develop` (or `maturin develop --release`). The workspace root already has a Makefile with a `build-python` target, but for development iteration `maturin develop` is faster as it installs directly into the active venv.

---

## Test Infrastructure Setup

### File to create: `/home/alec/github-projects/project-m/rust/dl-images/crates/python/tests/conftest.py`

A pytest conftest file at the test root. This can remain empty initially or contain shared fixtures (e.g., a temporary output directory fixture).

### File to create: `/home/alec/github-projects/project-m/rust/dl-images/crates/python/tests/__init__.py`

Empty file to make the tests directory a Python package (optional but conventional).

### File to modify: `/home/alec/github-projects/project-m/rust/dl-images/crates/python/pyproject.toml`

Add test dependencies. The current `pyproject.toml` is:

```toml
[build-system]
requires = ["maturin>=1.0,<2.0"]
build-backend = "maturin"

[project]
name = "imgdl"
version = "0.1.0"
requires-python = ">=3.10"

[tool.maturin]
features = ["pyo3/extension-module"]
manifest-path = "Cargo.toml"
```

Add the following sections:

```toml
[project.optional-dependencies]
test = ["pytest", "pytest-timeout"]

[tool.pytest.ini_options]
testpaths = ["tests"]
timeout = 30
```

The `pytest-timeout` dependency prevents tests from hanging indefinitely if a download or runtime initialization blocks.

### File to modify: `/home/alec/github-projects/project-m/rust/dl-images/Makefile`

Add a target for running Python tests. Add after the existing `test` target:

```makefile
# Run Python integration tests (requires maturin develop first)
test-python:
	cd crates/python && maturin develop
	cd crates/python && python -m pytest tests/ -v
```

---

## Tests

All Python test files live under `/home/alec/github-projects/project-m/rust/dl-images/crates/python/tests/`.

### File to create: `/home/alec/github-projects/project-m/rust/dl-images/crates/python/tests/test_module_import.py`

Tests that verify the module can be imported and that all expected public API symbols are accessible. These are the most basic smoke tests.

```python
"""Tests for module import and public API accessibility."""


def test_import_imgdl():
    """import imgdl should succeed without error."""
    import imgdl  # noqa: F401


def test_config_accessible():
    """imgdl.Config class should be accessible."""
    import imgdl

    assert imgdl.Config is not None


def test_download_result_accessible():
    """imgdl.DownloadResult class should be accessible."""
    import imgdl

    assert imgdl.DownloadResult is not None


def test_download_images_callable():
    """imgdl.download_images should be a callable function."""
    import imgdl

    assert callable(imgdl.download_images)


def test_module_has_docstring():
    """The imgdl module should have a docstring."""
    import imgdl

    assert imgdl.__doc__ is not None


def test_config_has_docstring():
    """imgdl.Config should have a docstring."""
    import imgdl

    assert imgdl.Config.__doc__ is not None


def test_download_images_has_docstring():
    """imgdl.download_images should have a docstring."""
    import imgdl

    assert imgdl.download_images.__doc__ is not None
```

### File to create: `/home/alec/github-projects/project-m/rust/dl-images/crates/python/tests/test_config.py`

Tests for the `Config` class: default construction, keyword argument construction, naming strategy validation, field immutability, and all four valid naming strategy values.

```python
"""Tests for the Config class."""

import pytest
import imgdl


def test_config_defaults():
    """Config() with no args should produce correct default values."""
    config = imgdl.Config()
    assert config.buffer_size == 524_288
    assert config.connections_per_host == 1
    assert config.dns_cache_ttl_secs == 300
    assert config.max_concurrent == 200
    assert config.max_concurrent_per_host == 100
    assert config.max_retries == 3
    assert config.retry_base_delay_ms == 100
    assert config.connect_timeout_secs == 10.0
    assert config.request_timeout_secs == 30.0
    assert config.batch_timeout_secs is None
    assert config.naming_strategy == "url_based"
    assert config.write_metadata is False
    assert config.write_summary is False
    assert config.runtime_threads == 0


def test_config_custom_values():
    """Config() with all keyword args should store all values correctly."""
    config = imgdl.Config(
        buffer_size=1024,
        connections_per_host=4,
        dns_cache_ttl_secs=600,
        max_concurrent=50,
        max_concurrent_per_host=10,
        max_retries=5,
        retry_base_delay_ms=200,
        connect_timeout_secs=5.0,
        request_timeout_secs=60.0,
        batch_timeout_secs=120.0,
        naming_strategy="content_hash",
        write_metadata=True,
        write_summary=True,
        runtime_threads=4,
    )
    assert config.buffer_size == 1024
    assert config.connections_per_host == 4
    assert config.dns_cache_ttl_secs == 600
    assert config.max_concurrent == 50
    assert config.max_concurrent_per_host == 10
    assert config.max_retries == 5
    assert config.retry_base_delay_ms == 200
    assert config.connect_timeout_secs == 5.0
    assert config.request_timeout_secs == 60.0
    assert config.batch_timeout_secs == 120.0
    assert config.naming_strategy == "content_hash"
    assert config.write_metadata is True
    assert config.write_summary is True
    assert config.runtime_threads == 4


def test_config_invalid_naming_strategy():
    """Config(naming_strategy="invalid") should raise ValueError."""
    with pytest.raises(ValueError, match="naming_strategy"):
        imgdl.Config(naming_strategy="invalid")


def test_config_empty_naming_strategy():
    """Config(naming_strategy="") should raise ValueError."""
    with pytest.raises(ValueError):
        imgdl.Config(naming_strategy="")


def test_config_naming_strategy_content_hash():
    """Config(naming_strategy="content_hash") should be accepted."""
    config = imgdl.Config(naming_strategy="content_hash")
    assert config.naming_strategy == "content_hash"


def test_config_naming_strategy_url_based():
    """Config(naming_strategy="url_based") should be accepted."""
    config = imgdl.Config(naming_strategy="url_based")
    assert config.naming_strategy == "url_based"


def test_config_naming_strategy_sequential():
    """Config(naming_strategy="sequential") should be accepted."""
    config = imgdl.Config(naming_strategy="sequential")
    assert config.naming_strategy == "sequential"


def test_config_naming_strategy_file_header():
    """Config(naming_strategy="file_header") should be accepted."""
    config = imgdl.Config(naming_strategy="file_header")
    assert config.naming_strategy == "file_header"


def test_config_fields_are_readonly():
    """Setting any Config field should raise AttributeError (frozen class)."""
    config = imgdl.Config()
    with pytest.raises(AttributeError):
        config.buffer_size = 999
    with pytest.raises(AttributeError):
        config.max_concurrent = 999
    with pytest.raises(AttributeError):
        config.naming_strategy = "sequential"
```

### File to create: `/home/alec/github-projects/project-m/rust/dl-images/crates/python/tests/test_download_result.py`

Tests for the `DownloadResult` class. Since `DownloadResult` objects are produced by the binding layer (not constructed directly by users), these tests exercise results returned from `download_images()` calls or, if direct construction is not exposed, verify the API contract through returned objects.

Note: If `DownloadResult` does not expose a Python constructor (it is created internally by the Rust code), then these tests must be run against results from actual `download_images()` calls. The tests below assume results are obtained from real or locally-served downloads.

```python
"""Tests for the DownloadResult class."""

import imgdl


def test_download_result_fields_are_readonly():
    """Setting any DownloadResult field should raise AttributeError (frozen class).

    This test requires obtaining a DownloadResult instance. If download_images
    is not yet functional, this test should be skipped.
    """
    # To test immutability we need a DownloadResult instance.
    # We can get one by calling download_images with a URL that will fail
    # (e.g., an invalid URL), which should still return a DownloadResult.
    import pytest

    try:
        results = imgdl.download_images(["http://invalid.test/noimage.jpg"])
    except Exception:
        pytest.skip("download_images not yet functional")
    result = results[0]
    with pytest.raises(AttributeError):
        result.url = "other"
    with pytest.raises(AttributeError):
        result.success = True


def test_download_result_repr():
    """repr() should return a readable string containing key fields."""
    import pytest

    try:
        results = imgdl.download_images(["http://invalid.test/noimage.jpg"])
    except Exception:
        pytest.skip("download_images not yet functional")
    result = results[0]
    r = repr(result)
    assert "DownloadResult" in r
    assert "url=" in r
    assert "success=" in r


def test_download_result_to_dict_keys():
    """to_dict() should return a dict with all expected keys."""
    import pytest

    try:
        results = imgdl.download_images(["http://invalid.test/noimage.jpg"])
    except Exception:
        pytest.skip("download_images not yet functional")
    result = results[0]
    d = result.to_dict()
    expected_keys = {
        "url",
        "success",
        "path",
        "error",
        "size_bytes",
        "elapsed_ms",
        "content_hash",
        "retries_attempted",
    }
    assert set(d.keys()) == expected_keys


def test_download_result_to_dict_types():
    """to_dict() values should have correct Python types."""
    import pytest

    try:
        results = imgdl.download_images(["http://invalid.test/noimage.jpg"])
    except Exception:
        pytest.skip("download_images not yet functional")
    result = results[0]
    d = result.to_dict()
    assert isinstance(d["url"], str)
    assert isinstance(d["success"], bool)
    # For a failed result, path and size_bytes and content_hash should be None
    # error should be a string
    if not d["success"]:
        assert d["path"] is None
        assert d["size_bytes"] is None
        assert d["content_hash"] is None
        assert isinstance(d["error"], str)
```

### File to create: `/home/alec/github-projects/project-m/rust/dl-images/crates/python/tests/test_download_images.py`

Tests for the `download_images()` function: error cases, argument handling, return type validation.

```python
"""Tests for the download_images function."""

import os
import tempfile
import pytest
import imgdl


def test_download_images_empty_urls_raises():
    """download_images([]) should raise ValueError."""
    with pytest.raises(ValueError, match="empty"):
        imgdl.download_images([])


def test_download_images_none_config_uses_defaults():
    """download_images(urls, config=None) should not error on config handling.

    This verifies config=None is accepted. The actual download may fail
    (invalid URL), but the error should not be about config.
    """
    # Use a URL that will fail but not because of config
    try:
        results = imgdl.download_images(
            ["http://invalid.test/noimage.jpg"],
            config=None,
        )
        # If it returns, results should be a list
        assert isinstance(results, list)
    except ValueError as e:
        # Should not be a config-related ValueError
        assert "config" not in str(e).lower()
    except OSError:
        # OSError from output dir issues is acceptable
        pass


def test_download_images_default_output_dir():
    """download_images(urls) with default output_dir='.' should work."""
    try:
        results = imgdl.download_images(["http://invalid.test/noimage.jpg"])
        assert isinstance(results, list)
    except OSError:
        pass  # Output dir issues are acceptable for this test


def test_download_images_return_type_is_list():
    """download_images should return a list."""
    try:
        results = imgdl.download_images(["http://invalid.test/noimage.jpg"])
        assert isinstance(results, list)
    except (OSError, RuntimeError):
        pytest.skip("download_images not yet fully functional")


def test_download_images_results_are_download_result_instances():
    """Each element in the returned list should be a DownloadResult."""
    try:
        results = imgdl.download_images(["http://invalid.test/noimage.jpg"])
    except (OSError, RuntimeError):
        pytest.skip("download_images not yet fully functional")
    for result in results:
        assert isinstance(result, imgdl.DownloadResult)


def test_download_images_result_order_matches_input():
    """Results should be in the same order as input URLs."""
    urls = [
        "http://invalid.test/first.jpg",
        "http://invalid.test/second.jpg",
        "http://invalid.test/third.jpg",
    ]
    try:
        results = imgdl.download_images(urls)
    except (OSError, RuntimeError):
        pytest.skip("download_images not yet fully functional")
    assert len(results) == len(urls)
    for url, result in zip(urls, results):
        assert result.url == url


def test_download_images_nonexistent_output_dir():
    """download_images with a deeply nested nonexistent output_dir.

    Behavior depends on the core engine: it may create the directory
    or raise OSError. This test documents the actual behavior.
    """
    with tempfile.TemporaryDirectory() as tmpdir:
        output_dir = os.path.join(tmpdir, "deeply", "nested", "subdir")
        try:
            results = imgdl.download_images(
                ["http://invalid.test/noimage.jpg"],
                output_dir=output_dir,
            )
            # If no error, the core created the directory
            assert isinstance(results, list)
        except OSError:
            # Core raised an error about the directory -- also acceptable
            pass


def test_download_images_with_custom_config():
    """download_images should accept a custom Config without error."""
    config = imgdl.Config(max_concurrent=10, max_retries=1)
    try:
        results = imgdl.download_images(
            ["http://invalid.test/noimage.jpg"],
            config=config,
        )
        assert isinstance(results, list)
    except (OSError, RuntimeError):
        pytest.skip("download_images not yet fully functional")
```

### File to create: `/home/alec/github-projects/project-m/rust/dl-images/crates/python/tests/test_stubs.py`

Tests that verify the generated `.pyi` stub file exists and contains the expected type definitions.

```python
"""Tests for type stub generation."""

import os
import pytest


STUB_FILE = os.path.join(
    os.path.dirname(os.path.dirname(__file__)),
    "..",
    "..",
    "crates",
    "python",
    "imgdl.pyi",
)

# Compute the actual path relative to this test file
STUB_PATH = os.path.normpath(os.path.join(os.path.dirname(__file__), "..", "imgdl.pyi"))


def test_stub_file_exists():
    """The generated .pyi stub file should exist."""
    assert os.path.isfile(STUB_PATH), f"Stub file not found at {STUB_PATH}"


def test_stub_is_valid_python_syntax():
    """The .pyi file should be valid Python syntax."""
    if not os.path.isfile(STUB_PATH):
        pytest.skip("Stub file not generated yet")
    with open(STUB_PATH) as f:
        source = f.read()
    compile(source, STUB_PATH, "exec")


def test_stub_contains_config_class():
    """The .pyi file should contain a Config class definition."""
    if not os.path.isfile(STUB_PATH):
        pytest.skip("Stub file not generated yet")
    with open(STUB_PATH) as f:
        source = f.read()
    assert "class Config" in source


def test_stub_contains_download_result_class():
    """The .pyi file should contain a DownloadResult class definition."""
    if not os.path.isfile(STUB_PATH):
        pytest.skip("Stub file not generated yet")
    with open(STUB_PATH) as f:
        source = f.read()
    assert "class DownloadResult" in source


def test_stub_contains_download_images_function():
    """The .pyi file should contain a download_images function definition."""
    if not os.path.isfile(STUB_PATH):
        pytest.skip("Stub file not generated yet")
    with open(STUB_PATH) as f:
        source = f.read()
    assert "def download_images" in source
```

---

## Implementation Notes

### Deviations from plan

- **test_module_import.py not created**: `test_module.py` already existed from section-05 with identical coverage (7 tests for import, API accessibility, docstrings). Creating a duplicate file was skipped.
- **Makefile not modified**: `test-python` target already existed from section-06 with a more robust implementation (includes stub generation, LD_LIBRARY_PATH, `uv run pytest`).
- **`http://localhost:1/` instead of `http://invalid.test/`**: Tests use `localhost:1` (connection refused, instant) instead of `invalid.test` (DNS timeout, slow). Significantly faster test execution.
- **No pytest.skip() guards**: Since all Rust code from prior sections is complete and functional, tests call `download_images()` directly without try/except guards. A crash is the correct signal if something breaks.
- **`_FAST_CONFIG` helper**: Tests share a module-level fast-failing Config (0 retries, 1s timeouts) to keep test runs under 11 seconds total.

### Running the tests

Use `make test-python` from the workspace root. This handles stub generation, maturin develop, and pytest in one command.

### Test isolation considerations

- The Tokio runtime is module-level with `OnceLock`, meaning it persists across all tests in a single pytest session. Tests that depend on specific `runtime_threads` values must be aware that the first test to call `download_images()` locks the runtime configuration.
- Tests that invoke `download_images()` with `http://localhost:1/...` produce failed `DownloadResult` objects (connection refused). This is intentional -- these tests verify the binding layer, not actual download functionality.

### File summary (actual)

| File | Purpose |
|------|---------|
| `crates/python/tests/__init__.py` | Empty package marker |
| `crates/python/tests/conftest.py` | Shared pytest fixtures (initially empty) |
| `crates/python/tests/test_module.py` | Module import and public API accessibility (from section-05) |
| `crates/python/tests/test_config.py` | Config construction, validation, immutability (9 tests) |
| `crates/python/tests/test_download_result.py` | DownloadResult fields, repr, to_dict (4 tests) |
| `crates/python/tests/test_download_images.py` | download_images error cases and return types (8 tests) |
| `crates/python/tests/test_stubs.py` | Type stub file generation verification (5 tests) |
| `crates/python/pyproject.toml` | Added test dependencies and pytest config |