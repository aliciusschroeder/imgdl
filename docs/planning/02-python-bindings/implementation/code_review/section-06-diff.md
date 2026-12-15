diff --git a/rust/dl-images/Makefile b/rust/dl-images/Makefile
index e993e91..c77a5ca 100644
--- a/rust/dl-images/Makefile
+++ b/rust/dl-images/Makefile
@@ -1,5 +1,8 @@
 .PHONY: setup build-python build-wasm test test-python clean
 
+# Discover the Python library directory for stub_gen runtime linking
+PYTHON_LIBDIR := $(shell .venv/bin/python -c "import sysconfig; print(sysconfig.get_config_var('LIBDIR'))" 2>/dev/null)
+
 # One-time setup: install all required tools
 setup:
 	@if [ -f .venv/pyvenv.cfg ]; then \
@@ -18,13 +21,13 @@ test:
 
 # Run Python tests
 test-python:
-	rm -f crates/python/imgdl.pyi && cargo run --package imgdl_python --bin stub_gen && ls crates/python/imgdl.pyi # Generate the stub file first
+	rm -f crates/python/imgdl.pyi && LD_LIBRARY_PATH=$(PYTHON_LIBDIR):$$LD_LIBRARY_PATH cargo run --package imgdl_python --bin stub_gen && ls crates/python/imgdl.pyi
 	maturin develop --uv -m crates/python/Cargo.toml
 	uv run pytest crates/python/tests/
 
 # Build Python native extension and install into current venv
 build-python:
-	cargo run --package imgdl_python --bin stub_gen
+	LD_LIBRARY_PATH=$(PYTHON_LIBDIR):$$LD_LIBRARY_PATH cargo run --package imgdl_python --bin stub_gen
 	cd crates/python && maturin build --release
 
 # Build WASM package for JS
diff --git a/rust/dl-images/crates/python/src/result.rs b/rust/dl-images/crates/python/src/result.rs
index 7326df7..26ca7c0 100644
--- a/rust/dl-images/crates/python/src/result.rs
+++ b/rust/dl-images/crates/python/src/result.rs
@@ -44,6 +44,7 @@ impl DownloadResult {
         }
     }
 
+    #[gen_stub(override_return_type(type_repr = "dict[str, typing.Any]", imports = ("typing")))]
     fn to_dict<'py>(&self, py: Python<'py>) -> PyResult<Bound<'py, PyDict>> {
         let dict = PyDict::new(py);
         dict.set_item("url", &self.url)?;
