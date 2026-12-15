# imgdl — notes for AI coding agents

Also read as `AGENTS.md`. Human-facing docs: `README.md`, `CONTRIBUTING.md`,
`docs/architecture.md`.

## Orientation

Rust download engine + PyO3 bindings, shipped as the Python package `imgdl`.

- `crates/imgdl-core` — all logic. No `pyo3`. Change behaviour here.
- `crates/imgdl-py` — conversions and error mapping only. Keep it thin.
- `python/imgdl` — public API (`__init__.py`), generated stub, CLI.
- `tests/` — pytest against the built extension.

## Commands

Use `just`. Do not invent equivalent shell pipelines; the recipes encode
ordering that matters.

```bash
just              # full dev setup (venv, deps, build, stubs)
just test         # cargo nextest + pytest
just ci           # everything CI runs — use this before claiming done
just stubs        # after ANY change to the #[pymodule] surface
just doctor       # diagnose a broken environment
```

## Rules that are not negotiable

1. **`just stubs` after touching `crates/imgdl-py`**, and commit
   `python/imgdl/_imgdl.pyi`. CI fails on drift.
2. **Never add `pyo3/extension-module` to default features.** It unlinks
   libpython and breaks every `cargo test` / `cargo llvm-cov` run. maturin
   enables it through `tool.maturin.features`.
3. **Never remove `rlib` from `crate-type`.** Rust tests for the binding crate
   silently stop existing.
4. **Never commit `.whl`, `.so`, `.pyd` or `.dylib`.** A previous layout did;
   removing it was most of the point of this repo. `.gitignore`, `.gitattributes`
   and a pre-commit hook all guard this.
5. **The version lives in exactly one place** — `[workspace.package] version` in
   the root `Cargo.toml`. Use `just bump X.Y.Z`. Do not add a second copy
   anywhere, for any reason.
6. **No `LD_LIBRARY_PATH` anywhere.** If a binary cannot find libpython, fix
   `crates/imgdl-py/build.rs`, do not add an env var to a Makefile, workflow or
   editor setting.
7. **Never benchmark a debug build.** `just build-release` first; debug is
   20–50× slower and looks like a regression.

## When adding to the Python API

`imgdl-core` (logic + tests) → `imgdl-py` wrapper with `#[gen_stub_*]` →
register in the `#[pymodule]` → re-export in `python/imgdl/__init__.py` and add
to `__all__` → `just stubs` → pytest in `tests/`.

## Performance is the product

The download path is tuned and benchmarked. Do not restructure `transport.rs`,
`pool.rs` or `[profile.release]` for tidiness. If a change touches them, run
`just bench` before and after and put the numbers in the PR.
