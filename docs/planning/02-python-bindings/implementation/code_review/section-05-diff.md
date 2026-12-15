diff --git a/rust/dl-images/Cargo.lock b/rust/dl-images/Cargo.lock
index c45a2f9..9ee87d4 100644
--- a/rust/dl-images/Cargo.lock
+++ b/rust/dl-images/Cargo.lock
@@ -716,6 +716,8 @@ dependencies = [
  "imgdl_core",
  "pyo3",
  "pyo3-stub-gen",
+ "tokio",
+ "tracing",
 ]
 
 [[package]]
diff --git a/rust/dl-images/crates/python/src/lib.rs b/rust/dl-images/crates/python/src/lib.rs
index 11c2e0c..9f12227 100644
--- a/rust/dl-images/crates/python/src/lib.rs
+++ b/rust/dl-images/crates/python/src/lib.rs
@@ -29,6 +29,7 @@ use runtime::{get_downloader, get_runtime};
 /// Raises:
 ///     ValueError: If urls is empty.
 ///     OSError: If output directory cannot be created or written to.
+#[gen_stub_pyfunction]
 #[pyfunction]
 #[pyo3(signature = (urls, output_dir=".", config=None))]
 fn download_images(
@@ -72,9 +73,15 @@ fn download_images(
     Ok(core_results.into_iter().map(core_result_to_python).collect())
 }
 
-/// Python module definition
+/// High-performance image downloader.
+///
+/// Download images from URLs concurrently with configurable retry,
+/// timeout, and concurrency settings.
 #[pymodule]
 fn imgdl(m: &Bound<'_, PyModule>) -> PyResult<()> {
+    m.add_class::<Config>()?;
+    m.add_class::<DownloadResult>()?;
+    m.add_function(wrap_pyfunction!(download_images, m)?)?;
     Ok(())
 }
 
diff --git a/rust/dl-images/crates/python/src/result.rs b/rust/dl-images/crates/python/src/result.rs
index 08cc5a6..7326df7 100644
--- a/rust/dl-images/crates/python/src/result.rs
+++ b/rust/dl-images/crates/python/src/result.rs
@@ -1,7 +1,9 @@
 use pyo3::prelude::*;
 use pyo3::types::PyDict;
+use pyo3_stub_gen::derive::*;
 
 /// Result of downloading a single URL.
+#[gen_stub_pyclass]
 #[pyclass(frozen)]
 #[derive(Debug)]
 pub struct DownloadResult {
@@ -23,6 +25,7 @@ pub struct DownloadResult {
     pub retries_attempted: Option<u32>,
 }
 
+#[gen_stub_pymethods]
 #[pymethods]
 impl DownloadResult {
     fn __repr__(&self) -> String {
diff --git a/rust/dl-images/crates/python/tests/test_module.py b/rust/dl-images/crates/python/tests/test_module.py
new file mode 100644
index 0000000..9fd5235
--- /dev/null
+++ b/rust/dl-images/crates/python/tests/test_module.py
@@ -0,0 +1,45 @@
+"""Tests for imgdl module registration and structure."""
+
+
+def test_import_imgdl():
+    """import imgdl succeeds without error."""
+    import imgdl
+
+
+def test_config_accessible():
+    """imgdl.Config is accessible as a module-level class."""
+    import imgdl
+    assert hasattr(imgdl, "Config")
+    assert callable(imgdl.Config)
+
+
+def test_download_result_accessible():
+    """imgdl.DownloadResult is accessible as a module-level class."""
+    import imgdl
+    assert hasattr(imgdl, "DownloadResult")
+
+
+def test_download_images_callable():
+    """imgdl.download_images is accessible and callable."""
+    import imgdl
+    assert hasattr(imgdl, "download_images")
+    assert callable(imgdl.download_images)
+
+
+def test_module_has_docstring():
+    """Module-level docstring is present."""
+    import imgdl
+    assert imgdl.__doc__ is not None
+    assert len(imgdl.__doc__) > 0
+
+
+def test_config_has_docstring():
+    """Config class has a docstring."""
+    import imgdl
+    assert imgdl.Config.__doc__ is not None
+
+
+def test_download_images_has_docstring():
+    """download_images function has a docstring."""
+    import imgdl
+    assert imgdl.download_images.__doc__ is not None
