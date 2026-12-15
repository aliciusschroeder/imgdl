diff --git a/rust/dl-images/crates/python/Cargo.toml b/rust/dl-images/crates/python/Cargo.toml
index 3e2c7bd..4b21747 100644
--- a/rust/dl-images/crates/python/Cargo.toml
+++ b/rust/dl-images/crates/python/Cargo.toml
@@ -11,6 +11,8 @@ crate-type = ["cdylib", "rlib"]
 pyo3 = { version = "0.28", features = ["abi3-py310"] }
 pyo3-stub-gen = "0.18.0"
 imgdl_core = { path = "../core" }
+tokio = { version = "1", features = ["rt-multi-thread", "signal"] }
+tracing = "0.1"
 
 [dev-dependencies]
 pyo3 = { version = "0.28", features = ["auto-initialize"] }
diff --git a/rust/dl-images/crates/python/src/lib.rs b/rust/dl-images/crates/python/src/lib.rs
index 811dffa..a3bfe38 100644
--- a/rust/dl-images/crates/python/src/lib.rs
+++ b/rust/dl-images/crates/python/src/lib.rs
@@ -4,6 +4,7 @@ use pyo3_stub_gen::derive::*;
 
 mod config;
 mod result;
+mod runtime;
 pub use config::Config;
 pub use result::DownloadResult;
 
diff --git a/rust/dl-images/crates/python/src/runtime.rs b/rust/dl-images/crates/python/src/runtime.rs
new file mode 100644
index 0000000..7f82e0e
--- /dev/null
+++ b/rust/dl-images/crates/python/src/runtime.rs
@@ -0,0 +1,127 @@
+use std::sync::atomic::{AtomicBool, Ordering};
+use std::sync::{Arc, OnceLock};
+use tokio::runtime::Runtime;
+
+static RUNTIME: OnceLock<Runtime> = OnceLock::new();
+static RUNTIME_THREADS: OnceLock<usize> = OnceLock::new();
+
+/// Build a new Tokio multi-thread runtime.
+///
+/// - `threads == 0`: Use Tokio defaults (one worker thread per CPU core).
+/// - `threads > 0`: Use exactly that many worker threads.
+fn build_runtime(threads: usize) -> std::io::Result<Runtime> {
+    let mut builder = tokio::runtime::Builder::new_multi_thread();
+    builder.enable_all();
+    if threads > 0 {
+        builder.worker_threads(threads);
+    }
+    builder.build()
+}
+
+/// Get or create the module-level Tokio runtime.
+///
+/// The first call initializes the runtime with the given thread count.
+/// Subsequent calls return the existing runtime. If the requested thread
+/// count differs from the initial one, a warning is logged via `tracing::warn!`.
+///
+/// # Panics
+///
+/// Panics if the Tokio runtime cannot be created (e.g., OS thread limit reached).
+pub(crate) fn get_runtime(threads: usize) -> &'static Runtime {
+    let rt = RUNTIME.get_or_init(|| build_runtime(threads).expect("Failed to create Tokio runtime"));
+    let stored = *RUNTIME_THREADS.get_or_init(|| threads);
+    if stored != threads {
+        tracing::warn!(
+            "Tokio runtime already initialized with {} threads, ignoring requested {}",
+            stored,
+            threads
+        );
+    }
+    rt
+}
+
+/// A simple cancellation flag backed by an AtomicBool.
+#[derive(Clone)]
+pub(crate) struct CancellationFlag(Arc<AtomicBool>);
+
+impl CancellationFlag {
+    pub(crate) fn new() -> Self {
+        Self(Arc::new(AtomicBool::new(false)))
+    }
+
+    pub(crate) fn cancel(&self) {
+        self.0.store(true, Ordering::SeqCst);
+    }
+
+    pub(crate) fn is_cancelled(&self) -> bool {
+        self.0.load(Ordering::SeqCst)
+    }
+}
+
+/// Spawn a background task that listens for SIGINT and cancels the flag.
+/// Returns the CancellationFlag that can be checked by the caller.
+pub(crate) fn spawn_sigint_handler(rt: &Runtime) -> CancellationFlag {
+    let flag = CancellationFlag::new();
+    let flag_clone = flag.clone();
+    rt.spawn(async move {
+        if tokio::signal::ctrl_c().await.is_ok() {
+            flag_clone.cancel();
+        }
+    });
+    flag
+}
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+
+    #[test]
+    fn test_build_runtime_default_threads() {
+        let rt = build_runtime(0);
+        assert!(rt.is_ok());
+        // Verify the runtime works by blocking on a simple future
+        let rt = rt.unwrap();
+        let result = rt.block_on(async { 42 });
+        assert_eq!(result, 42);
+    }
+
+    #[test]
+    fn test_build_runtime_specific_threads() {
+        let rt = build_runtime(2);
+        assert!(rt.is_ok());
+        let rt = rt.unwrap();
+        let result = rt.block_on(async { 42 });
+        assert_eq!(result, 42);
+    }
+
+    #[test]
+    fn test_get_runtime_returns_same_instance() {
+        let rt1 = get_runtime(0);
+        let rt2 = get_runtime(0);
+        assert!(std::ptr::eq(rt1, rt2));
+    }
+
+    #[test]
+    fn test_get_runtime_different_thread_count_no_panic() {
+        // First call initializes with some thread count
+        let _rt1 = get_runtime(0);
+        // Second call with different thread count should not panic
+        let _rt2 = get_runtime(4);
+    }
+
+    #[test]
+    fn test_cancellation_flag() {
+        let flag = CancellationFlag::new();
+        assert!(!flag.is_cancelled());
+        flag.cancel();
+        assert!(flag.is_cancelled());
+    }
+
+    #[test]
+    fn test_cancellation_flag_clone() {
+        let flag = CancellationFlag::new();
+        let flag2 = flag.clone();
+        flag.cancel();
+        assert!(flag2.is_cancelled());
+    }
+}
