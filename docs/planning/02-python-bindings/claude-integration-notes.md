# Integration Notes — Opus Review Feedback

## Integrating

### 1. Config Field Mismatch (Critical) — INTEGRATING
The review is correct — the Python Config omits 8 core fields and has conflicting defaults. Will add all core Config fields to the Python Config and align defaults with core. This is a significant oversight.

### 2. NamingStrategy Validation Timing — INTEGRATING
Good point — validating at construction is effectively free and fails fast. Will move validation to `Config.__init__()`.

### 3. OnceLock Runtime Warning — INTEGRATING (partial)
Will add a `tracing::warn!` when thread count differs from existing runtime. Won't separate into `configure_runtime()` — that's over-engineering for this use case.

### 4. Error Type Mapping — INTEGRATING
Will clarify that `download_batch()` returns `Result<Vec<DownloadResult>, BatchError>` per core plan, and specify the From mapping for batch-level errors.

### 5. Missing content_hash in DownloadResult — INTEGRATING
The core's `DownloadOutcome::Success` includes `content_hash`. This is essential for correlating downloads with content-hash-named files.

### 6. Missing retries_attempted in DownloadResult — INTEGRATING
Useful for debugging. Will add.

### 8. Signal Handling / Ctrl+C — INTEGRATING
This is a real usability problem. Will add a section on SIGINT handling using `tokio::signal` on the Rust side to set a cancellation token.

### 11. Testing Strategy — INTEGRATING
Will add a testing section covering Rust unit tests and Python integration tests.

### 16. Docstrings — INTEGRATING
Will note that all public types/functions need Rust doc comments (which become Python docstrings).

## Not Integrating

### 7. to_string_lossy() Path Conversion — NOT INTEGRATING
The core generates filenames from URL paths, sequential numbers, or hex hashes — all guaranteed ASCII/UTF-8. Non-UTF-8 paths are not a practical concern.

### 9. Thread Safety Documentation — NOT INTEGRATING (already covered)
The frozen pyclass + OnceLock design is inherently thread-safe. This is obvious from the architecture and doesn't need a separate section.

### 10. opt-level = "s" — NOT INTEGRATING
This is a workspace-level concern outside the scope of the Python bindings plan. The core plan can address this.

### 12. cdylib + rlib note — NOT INTEGRATING
Already implied by the existing setup. Not worth a plan section.

### 13. stub_gen.rs path — NOT INTEGRATING
Already correct in the file layout.

### 14. Core Not Yet Implemented — NOT INTEGRATING (as separate section)
Already addressed in Section 8.3. The interview confirmed "implement alongside core" — core types must exist first. This is a sequencing concern, not a plan concern.

### 15. __eq__ and __hash__ — NOT INTEGRATING
Config objects aren't used as dict keys or in sets. DownloadResult comparison is not a common pattern. Over-engineering for this use case.
