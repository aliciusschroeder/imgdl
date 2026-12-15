diff --git a/rust/dl-images/crates/python/pyproject.toml b/rust/dl-images/crates/python/pyproject.toml
index 32f6653..f6e8b8a 100644
--- a/rust/dl-images/crates/python/pyproject.toml
+++ b/rust/dl-images/crates/python/pyproject.toml
@@ -7,6 +7,13 @@ name = "imgdl"
 version = "0.1.0"
 requires-python = ">=3.10"
 
+[project.optional-dependencies]
+test = ["pytest", "pytest-timeout"]
+
+[tool.pytest.ini_options]
+testpaths = ["tests"]
+timeout = 30
+
 [tool.maturin]
 features = ["extension-module"]
 manifest-path = "Cargo.toml"
diff --git a/rust/dl-images/crates/python/tests/__init__.py b/rust/dl-images/crates/python/tests/__init__.py
new file mode 100644
index 0000000..e69de29
diff --git a/rust/dl-images/crates/python/tests/conftest.py b/rust/dl-images/crates/python/tests/conftest.py
new file mode 100644
index 0000000..0d0e3ab
--- /dev/null
+++ b/rust/dl-images/crates/python/tests/conftest.py
@@ -0,0 +1 @@
+"""Shared pytest fixtures for imgdl integration tests."""
diff --git a/rust/dl-images/crates/python/tests/test_config.py b/rust/dl-images/crates/python/tests/test_config.py
new file mode 100644
index 0000000..0d29c32
--- /dev/null
+++ b/rust/dl-images/crates/python/tests/test_config.py
@@ -0,0 +1,104 @@
+"""Tests for the Config class."""
+
+import pytest
+import imgdl
+
+
+def test_config_defaults():
+    """Config() with no args should produce correct default values."""
+    config = imgdl.Config()
+    assert config.buffer_size == 524_288
+    assert config.connections_per_host == 1
+    assert config.dns_cache_ttl_secs == 300
+    assert config.max_concurrent == 200
+    assert config.max_concurrent_per_host == 100
+    assert config.max_retries == 3
+    assert config.retry_base_delay_ms == 100
+    assert config.connect_timeout_secs == 10.0
+    assert config.request_timeout_secs == 30.0
+    assert config.batch_timeout_secs is None
+    assert config.naming_strategy == "url_based"
+    assert config.write_metadata is False
+    assert config.write_summary is False
+    assert config.runtime_threads == 0
+
+
+def test_config_custom_values():
+    """Config() with all keyword args should store all values correctly."""
+    config = imgdl.Config(
+        buffer_size=1024,
+        connections_per_host=4,
+        dns_cache_ttl_secs=600,
+        max_concurrent=50,
+        max_concurrent_per_host=10,
+        max_retries=5,
+        retry_base_delay_ms=200,
+        connect_timeout_secs=5.0,
+        request_timeout_secs=60.0,
+        batch_timeout_secs=120.0,
+        naming_strategy="content_hash",
+        write_metadata=True,
+        write_summary=True,
+        runtime_threads=4,
+    )
+    assert config.buffer_size == 1024
+    assert config.connections_per_host == 4
+    assert config.dns_cache_ttl_secs == 600
+    assert config.max_concurrent == 50
+    assert config.max_concurrent_per_host == 10
+    assert config.max_retries == 5
+    assert config.retry_base_delay_ms == 200
+    assert config.connect_timeout_secs == 5.0
+    assert config.request_timeout_secs == 60.0
+    assert config.batch_timeout_secs == 120.0
+    assert config.naming_strategy == "content_hash"
+    assert config.write_metadata is True
+    assert config.write_summary is True
+    assert config.runtime_threads == 4
+
+
+def test_config_invalid_naming_strategy():
+    """Config(naming_strategy="invalid") should raise ValueError."""
+    with pytest.raises(ValueError, match="naming_strategy"):
+        imgdl.Config(naming_strategy="invalid")
+
+
+def test_config_empty_naming_strategy():
+    """Config(naming_strategy="") should raise ValueError."""
+    with pytest.raises(ValueError):
+        imgdl.Config(naming_strategy="")
+
+
+def test_config_naming_strategy_content_hash():
+    """Config(naming_strategy="content_hash") should be accepted."""
+    config = imgdl.Config(naming_strategy="content_hash")
+    assert config.naming_strategy == "content_hash"
+
+
+def test_config_naming_strategy_url_based():
+    """Config(naming_strategy="url_based") should be accepted."""
+    config = imgdl.Config(naming_strategy="url_based")
+    assert config.naming_strategy == "url_based"
+
+
+def test_config_naming_strategy_sequential():
+    """Config(naming_strategy="sequential") should be accepted."""
+    config = imgdl.Config(naming_strategy="sequential")
+    assert config.naming_strategy == "sequential"
+
+
+def test_config_naming_strategy_file_header():
+    """Config(naming_strategy="file_header") should be accepted."""
+    config = imgdl.Config(naming_strategy="file_header")
+    assert config.naming_strategy == "file_header"
+
+
+def test_config_fields_are_readonly():
+    """Setting any Config field should raise AttributeError (frozen class)."""
+    config = imgdl.Config()
+    with pytest.raises(AttributeError):
+        config.buffer_size = 999
+    with pytest.raises(AttributeError):
+        config.max_concurrent = 999
+    with pytest.raises(AttributeError):
+        config.naming_strategy = "sequential"
diff --git a/rust/dl-images/crates/python/tests/test_download_images.py b/rust/dl-images/crates/python/tests/test_download_images.py
new file mode 100644
index 0000000..6238a1f
--- /dev/null
+++ b/rust/dl-images/crates/python/tests/test_download_images.py
@@ -0,0 +1,102 @@
+"""Tests for the download_images function."""
+
+import os
+import tempfile
+import pytest
+import imgdl
+
+
+# Use fast-failing config to avoid slow DNS/connection waits
+_FAST_CONFIG = imgdl.Config(max_retries=0, connect_timeout_secs=1.0, request_timeout_secs=1.0)
+
+
+def test_download_images_empty_urls_raises():
+    """download_images([]) should raise ValueError."""
+    with pytest.raises(ValueError, match="empty"):
+        imgdl.download_images([])
+
+
+def test_download_images_none_config_uses_defaults():
+    """download_images(urls, config=None) should not error on config handling.
+
+    This verifies config=None is accepted. The actual download may fail
+    (invalid URL), but the error should not be about config.
+    """
+    # Use a URL that will fail fast (localhost:1 = connection refused)
+    results = imgdl.download_images(
+        ["http://localhost:1/noimage.jpg"],
+        config=None,
+    )
+    assert isinstance(results, list)
+
+
+def test_download_images_default_output_dir():
+    """download_images(urls) with default output_dir='.' should work."""
+    results = imgdl.download_images(
+        ["http://localhost:1/noimage.jpg"],
+        config=_FAST_CONFIG,
+    )
+    assert isinstance(results, list)
+
+
+def test_download_images_return_type_is_list():
+    """download_images should return a list."""
+    results = imgdl.download_images(
+        ["http://localhost:1/noimage.jpg"],
+        config=_FAST_CONFIG,
+    )
+    assert isinstance(results, list)
+
+
+def test_download_images_results_are_download_result_instances():
+    """Each element in the returned list should be a DownloadResult."""
+    results = imgdl.download_images(
+        ["http://localhost:1/noimage.jpg"],
+        config=_FAST_CONFIG,
+    )
+    for result in results:
+        assert isinstance(result, imgdl.DownloadResult)
+
+
+def test_download_images_result_order_matches_input():
+    """Results should be in the same order as input URLs."""
+    urls = [
+        "http://localhost:1/first.jpg",
+        "http://localhost:1/second.jpg",
+        "http://localhost:1/third.jpg",
+    ]
+    results = imgdl.download_images(urls, config=_FAST_CONFIG)
+    assert len(results) == len(urls)
+    for url, result in zip(urls, results):
+        assert result.url == url
+
+
+def test_download_images_nonexistent_output_dir():
+    """download_images with a nonexistent output_dir.
+
+    Behavior depends on the core engine: it may create the directory
+    or raise OSError. This test documents the actual behavior.
+    """
+    with tempfile.TemporaryDirectory() as tmpdir:
+        output_dir = os.path.join(tmpdir, "deeply", "nested", "subdir")
+        try:
+            results = imgdl.download_images(
+                ["http://localhost:1/noimage.jpg"],
+                output_dir=output_dir,
+                config=_FAST_CONFIG,
+            )
+            # If no error, the core created the directory
+            assert isinstance(results, list)
+        except OSError:
+            # Core raised an error about the directory -- also acceptable
+            pass
+
+
+def test_download_images_with_custom_config():
+    """download_images should accept a custom Config without error."""
+    config = imgdl.Config(max_concurrent=10, max_retries=0, connect_timeout_secs=1.0, request_timeout_secs=1.0)
+    results = imgdl.download_images(
+        ["http://localhost:1/noimage.jpg"],
+        config=config,
+    )
+    assert isinstance(results, list)
diff --git a/rust/dl-images/crates/python/tests/test_download_result.py b/rust/dl-images/crates/python/tests/test_download_result.py
new file mode 100644
index 0000000..f7fa8a1
--- /dev/null
+++ b/rust/dl-images/crates/python/tests/test_download_result.py
@@ -0,0 +1,61 @@
+"""Tests for the DownloadResult class."""
+
+import pytest
+import imgdl
+
+
+# Use fast-failing config to avoid slow DNS lookups
+_FAST_CONFIG = imgdl.Config(max_retries=0, connect_timeout_secs=1.0, request_timeout_secs=1.0)
+
+
+def _get_failed_result():
+    """Get a failed DownloadResult by downloading an invalid URL."""
+    results = imgdl.download_images(
+        ["http://localhost:1/noimage.jpg"],
+        config=_FAST_CONFIG,
+    )
+    return results[0]
+
+
+def test_download_result_fields_are_readonly():
+    """Setting any DownloadResult field should raise AttributeError (frozen class)."""
+    result = _get_failed_result()
+    with pytest.raises(AttributeError):
+        result.url = "other"
+    with pytest.raises(AttributeError):
+        result.success = True
+
+
+def test_download_result_repr():
+    """repr() should return a readable string containing key fields."""
+    result = _get_failed_result()
+    r = repr(result)
+    assert "DownloadResult" in r
+    assert "url=" in r
+    assert "success=" in r
+
+
+def test_download_result_to_dict_keys():
+    """to_dict() should return a dict with all expected keys."""
+    result = _get_failed_result()
+    d = result.to_dict()
+    expected_keys = {
+        "url", "success", "path", "error",
+        "size_bytes", "elapsed_ms", "content_hash", "retries_attempted",
+    }
+    assert set(d.keys()) == expected_keys
+
+
+def test_download_result_to_dict_types():
+    """to_dict() values should have correct Python types."""
+    result = _get_failed_result()
+    d = result.to_dict()
+    assert isinstance(d["url"], str)
+    assert isinstance(d["success"], bool)
+    # For a failed result, path and size_bytes and content_hash should be None
+    # error should be a string
+    if not d["success"]:
+        assert d["path"] is None
+        assert d["size_bytes"] is None
+        assert d["content_hash"] is None
+        assert isinstance(d["error"], str)
diff --git a/rust/dl-images/crates/python/tests/test_stubs.py b/rust/dl-images/crates/python/tests/test_stubs.py
new file mode 100644
index 0000000..20fc3bb
--- /dev/null
+++ b/rust/dl-images/crates/python/tests/test_stubs.py
@@ -0,0 +1,50 @@
+"""Tests for type stub generation."""
+
+import os
+import pytest
+
+
+STUB_PATH = os.path.normpath(
+    os.path.join(os.path.dirname(__file__), "..", "imgdl.pyi")
+)
+
+
+def test_stub_file_exists():
+    """The generated .pyi stub file should exist."""
+    assert os.path.isfile(STUB_PATH), f"Stub file not found at {STUB_PATH}"
+
+
+def test_stub_is_valid_python_syntax():
+    """The .pyi file should be valid Python syntax."""
+    if not os.path.isfile(STUB_PATH):
+        pytest.skip("Stub file not generated yet")
+    with open(STUB_PATH) as f:
+        source = f.read()
+    compile(source, STUB_PATH, "exec")
+
+
+def test_stub_contains_config_class():
+    """The .pyi file should contain a Config class definition."""
+    if not os.path.isfile(STUB_PATH):
+        pytest.skip("Stub file not generated yet")
+    with open(STUB_PATH) as f:
+        source = f.read()
+    assert "class Config" in source
+
+
+def test_stub_contains_download_result_class():
+    """The .pyi file should contain a DownloadResult class definition."""
+    if not os.path.isfile(STUB_PATH):
+        pytest.skip("Stub file not generated yet")
+    with open(STUB_PATH) as f:
+        source = f.read()
+    assert "class DownloadResult" in source
+
+
+def test_stub_contains_download_images_function():
+    """The .pyi file should contain a download_images function definition."""
+    if not os.path.isfile(STUB_PATH):
+        pytest.skip("Stub file not generated yet")
+    with open(STUB_PATH) as f:
+        source = f.read()
+    assert "def download_images" in source
