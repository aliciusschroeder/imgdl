# TDD Plan — Python Bindings (imgdl)

This companion document mirrors `claude-plan.md` and defines tests to write BEFORE implementing each section.

**Testing frameworks:**
- **Rust unit tests:** Built-in `#[cfg(test)]` with `cargo test`
- **Python integration tests:** `pytest` after `maturin develop`
- **Core dev-dependencies already planned:** `tokio` (test-util), `wiremock`, `tempfile`

---

## 3. Types and Data Structures

### 3.1 Config

**Rust unit tests (`config.rs`):**
```rust
// Test: Config::new() with no args produces correct defaults (buffer_size=524288, max_concurrent=200, naming_strategy="url_based", etc.)
// Test: Config::new() with all keyword args stores all values correctly
// Test: Config::new(naming_strategy="content_hash") stores "content_hash"
// Test: Config::new(naming_strategy="invalid") raises ValueError
// Test: Config::new(naming_strategy="") raises ValueError
// Test: python_config_to_core() maps all fields to correct core Config fields
// Test: python_config_to_core() converts dns_cache_ttl_secs=300 to Duration::from_secs(300)
// Test: python_config_to_core() converts connect_timeout_secs=10.0 to Duration::from_secs_f64(10.0)
// Test: python_config_to_core() converts retry_base_delay_ms=100 to Duration::from_millis(100)
// Test: python_config_to_core() converts batch_timeout_secs=None to None
// Test: python_config_to_core() converts batch_timeout_secs=Some(60.0) to Some(Duration)
// Test: python_config_to_core() maps naming_strategy string to correct NamingStrategy enum variant
```

**Python integration tests:**
```python
# Test: Config() creates config with expected default values
# Test: Config(buffer_size=1024, max_concurrent=50, ...) stores all values
# Test: Config(naming_strategy="invalid") raises ValueError with helpful message
# Test: Config fields are read-only (setting any field raises AttributeError)
# Test: Config(naming_strategy="content_hash") accepted
# Test: Config(naming_strategy="url_based") accepted
# Test: Config(naming_strategy="sequential") accepted
# Test: Config(naming_strategy="file_header") accepted
```

### 3.2 DownloadResult

**Rust unit tests (`result.rs`):**
```rust
// Test: core_result_to_python() maps DownloadOutcome::Success to DownloadResult with success=true, populated path/size_bytes/content_hash/elapsed_ms
// Test: core_result_to_python() maps DownloadOutcome::Failure to DownloadResult with success=false, populated error/retries_attempted/elapsed_ms, None for path/size_bytes/content_hash
// Test: DownloadResult.__repr__() for success case includes url, success=True, path
// Test: DownloadResult.__repr__() for failure case includes url, success=False, error
// Test: DownloadResult.to_dict() returns dict with all 8 keys
// Test: DownloadResult.to_dict() success case has correct types (str, bool, str, None, int, float, str, int)
// Test: DownloadResult.to_dict() failure case has None for path, size_bytes, content_hash
```

**Python integration tests:**
```python
# Test: DownloadResult fields are read-only (setting any field raises AttributeError)
# Test: repr() returns readable string for both success and failure results
# Test: to_dict() returns dict with correct keys
# Test: to_dict() values have correct Python types
```

---

## 4. Main Function: download_images

**Rust unit tests (lib.rs):**
```rust
// Test: download_images with empty urls list raises ValueError
// Test: download_images with config=None uses default Config
// Test: download_images with valid config passes correct core Config to download_batch
// Test: download_images converts output_dir string to PathBuf correctly
```

**Python integration tests:**
```python
# Test: download_images([]) raises ValueError with "urls list cannot be empty"
# Test: download_images(urls, config=None) uses default Config (doesn't error)
# Test: download_images(urls) with default output_dir="." works
# Test: download_images(urls, output_dir="/nonexistent/path") raises OSError (if core returns BatchError)
# Test: download_images return type is list
# Test: Each result in list is a DownloadResult instance
# Test: Results are in same order as input URLs
```

---

## 5. Tokio Runtime Management

**Rust unit tests (`runtime.rs`):**
```rust
// Test: get_runtime(0) creates a runtime (doesn't panic)
// Test: get_runtime(4) creates a runtime with specified threads
// Test: get_runtime called twice returns same runtime instance
// Test: get_runtime called with different thread count logs warning (check tracing output)
```

---

## 6. Signal Handling

**Integration tests (manual or pytest with timeout):**
```python
# Test: download_images with batch_timeout_secs set returns/raises within reasonable time
# Note: SIGINT handling is difficult to test automatically; verify manually during development
```

---

## 7. Module Structure

**Python integration tests:**
```python
# Test: import imgdl succeeds
# Test: imgdl.Config is accessible
# Test: imgdl.DownloadResult is accessible
# Test: imgdl.download_images is callable
# Test: imgdl.__doc__ is not None (module has docstring)
# Test: imgdl.Config.__doc__ is not None
# Test: imgdl.download_images.__doc__ is not None
```

---

## 8. Type Stub Generation

**Build verification tests:**
```bash
# Test: cargo run --package imgdl_python --bin stub_gen succeeds without error
# Test: Generated .pyi file exists
# Test: Generated .pyi file contains Config class
# Test: Generated .pyi file contains DownloadResult class
# Test: Generated .pyi file contains download_images function
# Test: mypy/pyright --strict on a test script using imgdl produces no errors
```

---

## 9. Build and Integration

**Build verification:**
```bash
# Test: maturin build --release completes successfully
# Test: maturin develop installs package that can be imported
# Test: Built wheel targets Python 3.10+ (ABI3)
```
