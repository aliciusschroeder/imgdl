# One-time setup after unzipping

Two things, then the repo is live.

## 1. Replace the `aliciusschroeder` placeholder

22 occurrences across `README.md`, `Cargo.toml`, `pyproject.toml`,
`CHANGELOG.md`, `docs/MIGRATION.md`, `.github/CODEaliciusschroederS` and
`python/imgdl/__main__.py`. From the repo root:

```bash
# macOS: sed -i '' instead of sed -i
grep -rl aliciusschroeder . --exclude-dir=.git | xargs sed -i 's|aliciusschroeder|your-github-username|g'
```

Then check `Cargo.toml`'s `repository`/`homepage` and `pyproject.toml`'s
`[project.urls]` point where you want.

## 2. Initialise and push

```bash
git init && git add -A && git commit -m "chore: extract imgdl from monorepo"
git branch -M main
gh repo create imgdl --private --source=. --push
```

## Then

```bash
just doctor    # confirms rustup / uv / just are present
just           # venv + deps + extension + stubs
just test
```

## Repo settings worth doing once

- **Branch protection** on `main`: require the single status check named
  **`CI`** (the `ci-ok` job). Because every other job feeds into it, adding or
  renaming a matrix leg never means editing this setting again.
- **PyPI trusted publishing** — at <https://pypi.org/manage/account/publishing/>,
  add a pending publisher for project `imgdl`, this repo, workflow
  `release.yml`, environment `pypi`. No API token to store or rotate. Create a
  GitHub environment named `pypi` to match.
- **Codecov** — add `CODECOV_TOKEN` as a repository secret. Without it the two
  upload steps are skipped and everything else still passes.
- **`ubuntu-24.04-arm` runners** in `release.yml` are free for public repos and
  billed for private ones. On a private repo either accept the cost or drop the
  two aarch64 legs and cross-compile them from x86 instead.

Delete this file once you have done the above.
