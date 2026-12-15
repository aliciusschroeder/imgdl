<!-- PROJECT_CONFIG
runtime: rust-cargo
test_command: cargo test -p imgdl_python
END_PROJECT_CONFIG -->

<!-- SECTION_MANIFEST
section-01-config
section-02-result
section-03-runtime
section-04-download-function
section-05-module-registration
section-06-stubs-and-build
section-07-python-tests
END_MANIFEST -->

# Implementation Sections Index

## Dependency Graph

| Section | Depends On | Blocks | Parallelizable |
|---------|------------|--------|----------------|
| section-01-config | - | 04, 05 | Yes |
| section-02-result | - | 04, 05 | Yes |
| section-03-runtime | - | 04 | Yes |
| section-04-download-function | 01, 02, 03 | 05, 07 | No |
| section-05-module-registration | 01, 02, 04 | 06, 07 | No |
| section-06-stubs-and-build | 05 | 07 | No |
| section-07-python-tests | 04, 05, 06 | - | No |

## Execution Order

1. section-01-config, section-02-result, section-03-runtime (parallel — no dependencies)
2. section-04-download-function (after 01, 02, 03)
3. section-05-module-registration (after 01, 02, 04)
4. section-06-stubs-and-build (after 05)
5. section-07-python-tests (final — after 04, 05, 06)

## Section Summaries

### section-01-config
Config pyclass with all core fields, defaults, NamingStrategy validation, and `python_config_to_core()` conversion function. Rust unit tests for construction, validation, and conversion.

**Plan sections:** 3.1 (Config), 3.3 (Conversion — config part)
**TDD sections:** 3.1 Config tests

### section-02-result
DownloadResult pyclass with all fields, `__repr__`, `to_dict()`, and `core_result_to_python()` conversion function. Rust unit tests for conversion and methods.

**Plan sections:** 3.2 (DownloadResult), 3.3 (Conversion — result part)
**TDD sections:** 3.2 DownloadResult tests

### section-03-runtime
Tokio runtime management with OnceLock, thread count configuration, mismatch warning, and SIGINT handler setup.

**Plan sections:** 5 (Tokio Runtime Management), 6 (Signal Handling)
**TDD sections:** 5 Runtime tests, 6 Signal tests

### section-04-download-function
The `download_images()` pyfunction with input validation, Config conversion, GIL release, block_on, and result conversion. Error mapping from core BatchError to Python exceptions.

**Plan sections:** 4 (Main Function: download_images)
**TDD sections:** 4 download_images tests

### section-05-module-registration
PyO3 module definition in lib.rs registering Config, DownloadResult, and download_images. Docstrings on all public items. Wire up all modules (config, result, runtime).

**Plan sections:** 7.1-7.2 (Module Structure, Registration)
**TDD sections:** 7 Module Structure tests

### section-06-stubs-and-build
pyo3-stub-gen annotations on all types, manual override for to_dict() return type. Verify stub_gen binary works. Update Cargo.toml with new dependencies (tokio, tracing).

**Plan sections:** 7.3 (Dependencies), 8 (Type Stub Generation), 9 (Build and Integration)
**TDD sections:** 8 Stub tests, 9 Build tests

### section-07-python-tests
Python integration tests using pytest: module import, Config construction/validation, DownloadResult inspection, download_images error cases. Requires maturin develop.

**Plan sections:** 10 (Testing Strategy — Python integration tests)
**TDD sections:** All Python integration test stubs
