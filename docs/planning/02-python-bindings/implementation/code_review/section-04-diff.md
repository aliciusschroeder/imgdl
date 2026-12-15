diff --git a/rust/dl-images/crates/python/src/config.rs b/rust/dl-images/crates/python/src/config.rs
index 69366b3..8c3faa9 100644
--- a/rust/dl-images/crates/python/src/config.rs
+++ b/rust/dl-images/crates/python/src/config.rs
@@ -125,6 +125,28 @@ impl Config {
     }
 }
 
+impl Config {
+    /// Create a Config with all default values (crate-internal use).
+    pub(crate) fn with_defaults() -> Self {
+        Self {
+            buffer_size: 524_288,
+            connections_per_host: 1,
+            dns_cache_ttl_secs: 300,
+            max_concurrent: 200,
+            max_concurrent_per_host: 100,
+            max_retries: 3,
+            retry_base_delay_ms: 100,
+            connect_timeout_secs: 10.0,
+            request_timeout_secs: 30.0,
+            batch_timeout_secs: None,
+            naming_strategy: "url_based".to_string(),
+            write_metadata: false,
+            write_summary: false,
+            runtime_threads: 0,
+        }
+    }
+}
+
 /// Convert a Python Config to a core Config.
 /// The naming_strategy string has already been validated at construction time.
 pub(crate) fn python_config_to_core(config: &Config) -> PyResult<imgdl_core::Config> {
diff --git a/rust/dl-images/crates/python/src/lib.rs b/rust/dl-images/crates/python/src/lib.rs
index a3bfe38..b44f9e8 100644
--- a/rust/dl-images/crates/python/src/lib.rs
+++ b/rust/dl-images/crates/python/src/lib.rs
@@ -1,3 +1,6 @@
+use std::path::PathBuf;
+
+use pyo3::exceptions::PyValueError;
 use pyo3::prelude::*;
 use pyo3_stub_gen::define_stub_info_gatherer;
 use pyo3_stub_gen::derive::*;
@@ -5,9 +8,70 @@ use pyo3_stub_gen::derive::*;
 mod config;
 mod result;
 mod runtime;
+
 pub use config::Config;
 pub use result::DownloadResult;
 
+use config::python_config_to_core;
+use result::core_result_to_python;
+use runtime::get_runtime;
+
+/// Download images from URLs to the output directory.
+///
+/// Args:
+///     urls: List of image URLs to download.
+///     output_dir: Directory to save downloaded images. Defaults to current directory.
+///     config: Download configuration. Defaults to Config() with all defaults.
+///
+/// Returns:
+///     List of DownloadResult objects, one per URL, in input order.
+///
+/// Raises:
+///     ValueError: If urls is empty.
+///     OSError: If output directory cannot be created or written to.
+#[pyfunction]
+#[pyo3(signature = (urls, output_dir=".", config=None))]
+fn download_images(
+    py: Python<'_>,
+    urls: Vec<String>,
+    output_dir: &str,
+    config: Option<&Config>,
+) -> PyResult<Vec<DownloadResult>> {
+    // Step 1: Input validation
+    if urls.is_empty() {
+        return Err(PyValueError::new_err("urls list cannot be empty"));
+    }
+
+    // Step 2: Config resolution
+    let py_config;
+    let config_ref = match config {
+        Some(c) => c,
+        None => {
+            py_config = Config::with_defaults();
+            &py_config
+        }
+    };
+    let core_config = python_config_to_core(config_ref)?;
+
+    // Step 3: Path conversion
+    let output_path = PathBuf::from(output_dir);
+
+    // Step 4: Prepare URL references
+    let url_refs: Vec<&str> = urls.iter().map(|s| s.as_str()).collect();
+
+    // Step 5: Runtime acquisition
+    let rt = get_runtime(config_ref.runtime_threads);
+
+    // Step 6: Execute with GIL released
+    let core_results = py.detach(|| {
+        let downloader = imgdl_core::Downloader::new(core_config);
+        rt.block_on(downloader.download_batch(&url_refs, &output_path))
+    });
+
+    // Step 7: Convert results
+    Ok(core_results.into_iter().map(core_result_to_python).collect())
+}
+
 /// Python module definition
 #[pymodule]
 fn imgdl(m: &Bound<'_, PyModule>) -> PyResult<()> {
@@ -15,3 +79,50 @@ fn imgdl(m: &Bound<'_, PyModule>) -> PyResult<()> {
 }
 
 define_stub_info_gatherer!(stub_info);
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+
+    #[test]
+    fn test_empty_urls_rejected() {
+        Python::attach(|py| {
+            let result = download_images(py, vec![], ".", None);
+            assert!(result.is_err());
+        });
+    }
+
+    #[test]
+    fn test_download_images_with_default_config() {
+        Python::attach(|py| {
+            // Use non-existent URLs so the download "fails" but the function works
+            let result = download_images(
+                py,
+                vec!["http://localhost:1/nonexistent.jpg".to_string()],
+                "/tmp",
+                None,
+            );
+            assert!(result.is_ok());
+            let results = result.unwrap();
+            assert_eq!(results.len(), 1);
+            assert!(!results[0].success);
+        });
+    }
+
+    #[test]
+    fn test_download_images_with_explicit_config() {
+        Python::attach(|py| {
+            let config = Config::with_defaults();
+
+            let result = download_images(
+                py,
+                vec!["http://localhost:1/nonexistent.jpg".to_string()],
+                "/tmp",
+                Some(&config),
+            );
+            assert!(result.is_ok());
+            let results = result.unwrap();
+            assert_eq!(results.len(), 1);
+        });
+    }
+}
