# `git-build` — Understanding CI Builds

A practical guide to **Continuous Integration (CI) builds**: what they are, how a pipeline executes from commit to green check, and how to design fast, reproducible builds with GitHub Actions.

---

## 1. What Is a CI Build?

A **CI build** is an automated, repeatable process triggered whenever code changes are pushed or proposed (for example, via a Pull Request). Instead of relying on a developer's local machine—which accumulates cached packages, global tools, and hidden environment variables—CI checks out the repository in a **clean, ephemeral environment**, builds the project, and verifies it passes every automated check.

A reliable CI build answers one question on every commit:

> *Does this exact revision still compile, pass its checks, and produce a valid artifact from scratch?*

---

## 2. Anatomy of a CI Build Pipeline

Most CI build pipelines follow a predictable sequence designed to **fail fast** (cheap checks run first, expensive steps run later):

```text
git push / PR
     │
     ▼
1. Trigger ─────────► Event matches workflow rules (push, pull_request, manual)
     │
     ▼
2. Provision ───────► Fresh runner boots (Linux/macOS/Windows container or VM)
     │
     ▼
3. Checkout & Deps ─► Clone commit SHA, restore cache, install locked dependencies
     │
     ▼
4. Lint / Format ───► Catch syntax, style, and static analysis errors in seconds
     │
     ▼
5. Build / Compile ─► Compile source, bundle assets, or assemble package/binary
     │
     ▼
6. Test ────────────► Run unit and integration tests against the build
     │
     ▼
7. Report / Publish ► Upload build artifacts and report pass/fail status to Git
```

### Core Building Blocks

| Concept | Role in the Build |
| :--- | :--- |
| **Trigger (`on`)** | Defines *when* the build runs (`push`, `pull_request`, `workflow_dispatch`, cron). |
| **Runner (`runs-on`)** | The clean machine or container executing the job. Destroyed after the run. |
| **Job** | A logical unit of work running on a runner. Independent jobs run in parallel; dependent jobs use `needs:`. |
| **Step** | An individual shell command (`run:`) or reusable action (`uses:`) executed sequentially inside a job. |
| **Cache** | Persists dependency stores (e.g., `~/.cache/pip`, `~/.npm`, `target/`) across runs keyed by lockfile hash. |
| **Artifact** | Files produced by a build (binaries, bundles, test reports, logs) uploaded for inspection or deployment. |
| **Matrix** | Runs the same job across multiple OSes, architectures, or runtime versions automatically. |

---

## 3. Annotated Example: GitHub Actions CI Build

Place workflow files in `.github/workflows/` (for example, `.github/workflows/ci.yml`). Here is a complete, minimal CI build pattern you can adapt to any language:

```yaml
name: CI Build

# 1. Triggers: run on pushes to main, all pull requests, or manual dispatch
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

# Cancel outdated runs when new commits are pushed to the same PR/branch
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build-and-test:
    # 2. Runner environment (use a matrix to test multiple platforms/versions)
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        python-version: ["3.11", "3.12"]

    steps:
      # 3. Check out the exact commit that triggered the workflow
      - name: Checkout repository
        uses: actions/checkout@v4

      # 4. Install the pinned toolchain and enable dependency caching
      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
          cache: "pip"

      # 5. Install dependencies deterministically from a lockfile/manifest
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      # 6. Static checks first (fast failure before heavier work)
      - name: Lint
        run: ruff check .

      # 7. Build the distributable artifact
      - name: Build package
        run: python -m build

      # 8. Execute automated test suite
      - name: Run tests
        run: pytest -q

      # 9. Persist the build output for download or downstream deploy jobs
      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: dist-py${{ matrix.python-version }}
          path: dist/
```

### Adapting Steps Across Toolchains

The workflow structure stays identical regardless of language—only the dependency, build, and test commands change:

| Ecosystem | Deterministic Install | Build Command | Test Command |
| :--- | :--- | :--- | :--- |
| **Node.js** | `npm ci` | `npm run build` | `npm test` |
| **Python (`uv`)** | `uv sync --frozen` | `uv build` | `uv run pytest` |
| **Rust** | `cargo fetch --locked` | `cargo build --release --locked` | `cargo test --locked` |
| **Go** | `go mod download` | `go build ./...` | `go test -race ./...` |
| **C / CMake** | System packages / vcpkg | `cmake -B build && cmake --build build` | `ctest --test-dir build --output-on-failure` |

---

## 4. Principles of a Reliable CI Build

1. **Pin everything.** Lock dependency versions (`package-lock.json`, `uv.lock`, `Cargo.lock`, `go.sum`) and pin toolchain versions so a build that passed yesterday still passes tomorrow.
2. **Keep it fast.** Use `concurrency` to cancel superseded runs, cache package managers by lockfile hash, and put linting before compilation. Developers ignore slow CI.
3. **Make builds self-contained.** Never depend on pre-installed host state or undocumented environment variables. Every prerequisite should be declared in the repo or workflow.
4. **Enforce status checks.** Protect `main` with branch protection rules requiring the CI job to pass before merge—green builds should be a gate, not a suggestion.
5. **Protect secrets.** Pass credentials via encrypted CI secrets (`${{ secrets.TOKEN }}`), grant minimal `permissions:` to `GITHUB_TOKEN`, and never print or commit secrets.
6. **Separate build from deploy.** Build once and promote the verified artifact through staging/production rather than rebuilding from source at deploy time.

---

## 5. Local Pre-Flight Habit

CI works best as a **verification safety net**, not your only compiler. Before committing and pushing, mirror the CI steps locally:

```bash
# 1. Run the same lint, build, and test commands defined in CI
# 2. Verify a clean working tree and inspect your diff
git status
git diff

# 3. Stage only the intended files and commit atomically
git add <files>
git commit -m "Short imperative summary" -m "One-line explanation of why."
git push
```

---

## 6. Debugging a Failed CI Build

When a build turns red:

1. **Read the first failing step**, not the trailing summary error.
2. **Check environment drift** — compare your local runtime/compiler version and OS against `runs-on` and the matrix values.
3. **Check untracked or ignored files** — a build that works locally but fails in CI often relies on a file missing from Git (e.g., an uncommitted asset or local `.env`).
4. **Reproduce cleanly** — run the exact CI command in a fresh checkout or container before pushing a fix, rather than using commit history to trial-and-error YAML syntax.
