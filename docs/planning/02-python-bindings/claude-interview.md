# Interview Transcript — Python Bindings

## Q1: NamingStrategy API Surface

**Question:** The spec says NamingStrategy should be exposed as "Python enum or string literal". Should Python users pass strings like `naming_strategy='content_hash'` or use enum members like `naming_strategy=imgdl.NamingStrategy.ContentHash`?

**Answer:** String literals. Users will pass `naming_strategy='content_hash'` — simpler, more Pythonic, easier to serialize.

## Q2: Tokio Runtime Configuration

**Question:** For the Tokio runtime, research recommends a module-level runtime via OnceLock for persistent connection pools. Should the runtime be configurable (e.g., custom thread count) or use Tokio defaults?

**Answer:** Configurable via Config. Add a `runtime_threads` field to the Config class so users can control the thread count.

## Q3: Development Strategy (Core Not Yet Implemented)

**Question:** When the core download engine isn't implemented yet (split 01), how should we handle development/testing of the Python bindings?

**Answer:** Implement alongside core. Assume core types exist, plan tests that work once the core is available. No mocking or trait abstraction needed.

## Q4: Exception Strategy

**Question:** For fatal errors (invalid config, filesystem permissions), should we define custom exception classes or map to built-in Python exceptions?

**Answer:** Built-in exceptions only. Use ValueError for config errors, OSError for filesystem errors. Simpler, no learning curve.

## Q5: Config Mutability

**Question:** Should Config be immutable after construction (frozen pyclass) or mutable with setters?

**Answer:** Frozen (immutable). Config is created once with all kwargs at construction time. Thread-safe and simple.

## Q6: Progress Callback

**Question:** Should `download_images()` support a progress callback from Python, or is the batch-and-wait model sufficient?

**Answer:** Batch-and-wait only. Simple: call function, get all results back. Matches spec exactly. No progress callback.

## Q7: output_dir Parameter

**Question:** For the `download_images()` function signature, should `output_dir` be required or optional?

**Answer:** Optional with default. `download_images(urls, output_dir='.', config=...)` — convenient for quick use, defaults to current directory.

## Q8: DownloadResult API Surface

**Question:** Should DownloadResult expose convenience methods beyond basic fields?

**Answer:** Fields + `__repr__` + `to_dict()`. Add a readable string representation and a `to_dict()` method for easy serialization to JSON.
