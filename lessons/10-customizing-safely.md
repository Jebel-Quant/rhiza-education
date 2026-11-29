# Lesson 10 — Customising Safely

Rhiza manages a set of files in your project. This raises an obvious question: what if you need to change something that Rhiza controls? This lesson covers the right ways to customise a Rhiza-managed project without getting into conflicts when you update.

## The core rule

> If you edit a file that Rhiza manages, the next `/rhiza:update` will overwrite your change.

This is intentional. Template-managed files are meant to stay consistent with the template. Since template v1.5.0 it is also *enforced* rather than merely advised: the `check-managed-files` hook refuses a commit that touches a file the lock records, so a local edit fails at commit time instead of surfacing as a surprise revert in the next update PR. (`/rhiza:update`'s own sync commit bypasses it — that commit is the one thing allowed to write those files.)

The right response to needing a customisation is not to edit the file — it is to use one of the extension mechanisms below.

## Option 1: Add your own targets in `local.mk`

The `Makefile` is template-owned and `-include`s **`local.mk`**, which no sync touches and `core` deliberately does not gitignore. Commit it: anything CI invokes has to be in the repository.

```makefile
# local.mk — committed, never synced

seed-db:  ## Seed the local development database
	@uv run python scripts/seed_db.py
```

Targets carrying a `##` comment are listed by `make help` under *Repo-owned targets*, so they stay discoverable next to the template's tasks.

> **`custom-task.mk` and `custom-env.mk` are gone.** They were fragments of the synced make layer that retired in template v1.4.0 (see Lesson 5 and [ADR-0011](https://github.com/Jebel-Quant/rhiza/blob/main/docs/adr/0011-replace-the-synced-make-layer-with-a-pinned-cli.md)). `local.mk` replaces the first; `[tool.rhiza-task]` replaces the second.

### Extending a template task

The old `pre-install::` / `post-install::` hooks are gone too — the tasks now live in the pinned `rhiza-task` CLI, which knows nothing about make targets. The replacement is to **shadow** the target from `local.mk`: an explicit rule always beats the shim's `%:` catch-all, so your rule can call the task and then do the extra work.

```makefile
# local.mk
report: $(UVX)
	@$(UVX) $(RHIZA_TASK) test
	@./scripts/publish-test-report.sh
```

`RHIZA_TASK` and `UVX` are defined by the `Makefile` above the `-include`, so a shadowing rule runs the same pinned CLI as the rest of the project, and naming `$(UVX)` as a prerequisite keeps the bootstrap that installs `uv` on a runner without one.

**Shadowing only reaches a task make itself resolves.** It wins when you type the name, or when another make rule names it as a prerequisite. It does not win when the CLI reaches a task internally — `test` needs `install`, but the shim forwards the goal `test` to `rhiza-task`, which resolves `install` in its own task graph, consulting no make rule. And CI never invokes make at all: every workflow calls `uvx "$RHIZA_TASK" <gate>` directly. So shadowing adds work around a task *you* invoke; work that must happen before every gate belongs in the setup hook below.

## Option 2: Set task behaviour in `[tool.rhiza-task]`

Settings that used to be make variables are now a table in your `pyproject.toml`, which the template never overwrites:

```toml
[tool.rhiza-task]
source-folder = "lib"          # default: "src"
typechecker = "both"           # ty | mypy | both (default: ty)
coverage-fail-under = 85       # default: 90
docs-coverage-fail-under = 90  # default: 100
complexity-max = 20            # default: 15 (radon's number, not its A-F rank)
ty-version = ""                # default: "==0.0.78"; empty means "newest"
test-timeout = 120             # default: 60 seconds per test; 0 turns it off
deploy-pages = false           # default: true
mkdocs-extra-packages = ["mkdocstrings[python]"]
```

> **Both spellings work.** `rhiza-task` normalises `-` to `_` when it reads the table, so `source-folder` and `source_folder` are the same setting. The upstream README documents the snake_case form; this curriculum uses kebab-case, which is the more common TOML convention. Pick one and be consistent — nothing enforces which.

`source-folder` is the load-bearing one. The scoped gates — `typecheck`, `security`, `deps`, `docs-coverage`, `semgrep` — all read it, and if it points at nothing they exit **green having measured nothing**. A standard `src/` layout needs no setting at all; a project whose code lives elsewhere must say so, or its gates quietly stop being gates. Rhiza's own repo hit exactly this and fixed it by naming the folder.

Four of those settings are newer than the table and exist for reasons worth knowing, because each replaces a *worse* workaround:

- **`docs-coverage-fail-under`** was a literal `100` until `rhiza-task` v1.5.0. A codebase arriving at 89% had one gate it could not pass and no way to say so, and the two remaining answers were both worse than a number: write docstrings for every nested helper in one sitting, or shadow the whole recipe in `local.mk` — which CI never invokes, so the gate then passes locally and fails in CI. Both were observed on the same upgrade. Treat a lowered value as **a ratchet to raise again**, not a destination; the default is unchanged, so a repo that says nothing is gated exactly as before.
- **`ty-version`** pins what `typecheck` provisions the checker *as*. `ty` is still 0.0.x and its diagnostics change between patch releases, so an unpinned `--with ty` makes the verdict a fact about the day the job ran: one consumer saw a single warning locally, where the project's lock happened to supply ty 0.0.18 for `--with ty` to reuse, and twenty-four errors on a runner with no ty to reuse — same commit, different checker. `mypy-version` exists too and is deliberately left empty, because mypy is post-1.0 and moves slowly enough that a pin would mostly buy staleness. Set either empty for "whatever is newest". Since `rhiza-task` v1.12.0 `typecheck` also passes `--error-on-warning`, so whether a warning fails the gate no longer depends on which ty version's default you happen to get. On upgrade, a run that used to pass with warnings will fail until you fix them.
- **`test-timeout`** (v1.12.0) is the per-test limit that `test`, `coverage` and `test-lowest` pass to pytest as `--timeout`. It used to be `timeout = 60` in the template's `pytest.ini`, and that was the wrong place for it. Only pytest-timeout understands the key, and only those three tasks install pytest-timeout. A bare `uv run pytest` therefore warned about an unknown option and ran with no timeout at all. It also meant the ini could never adopt `--strict-config`, which turns that warning into an error. Template v1.14.2 now ships `--strict-markers --strict-config` and `xfail_strict = true`, so the flag moved to the code that installs the plugin. If a test legitimately runs longer than a minute, raise this setting; don't add the key back to `pytest.ini`, which is template-owned.
- **`deploy-pages`** turns off the reusable book workflow's publish to GitHub Pages. No task reads it — a *workflow* does, and that is the point. `rhiza_book.yml` takes a `deploy-pages` input, so before this setting the only place to answer was the caller: the `github-book` bundle's workflow stub, a template-owned file. Editing it worked, got reviewed, got merged, and got overwritten by the next sync — and `check-managed-files` now refuses the commit outright. The toggle existed with nowhere to live short of excluding the file from management.

There is also **`template-ref`**, which is not a gate setting at all: it is the ref that the `update` task moves `.rhiza/template.yml` to (see [Lesson 11](./11-the-rhiza-ecosystem.md)). Empty means "re-sync at whatever the file already names".

For per-developer overrides that should not be committed, `.rhiza/.env` still works — and since the template stopped shipping the `.gitignore` negation that kept it tracked, it is now genuinely developer-local: a CI checkout never contains it.

The full resolution order, lowest precedence first, is explicit and testable:

| # | Source | Committed? |
|---|--------|------------|
| 1 | Built-in defaults | — |
| 2 | `.rhiza/.env` | No |
| 3 | `rhiza.toml` | Yes |
| 4 | `[tool.rhiza-task]` in `pyproject.toml` / `Cargo.toml` | Yes |
| 5 | `RHIZA_*` environment variables | — |
| 6 | Command-line flags | — |

Two files at layers 3 and 4 because neither alone covers all three languages: `pyproject.toml` is Python-only, and a Go module has no manifest to hide a table in. **Rust and Go projects use `rhiza.toml`.** It ranks *below* the manifest deliberately, so adding one to a Python repo cannot silently outrank the table already there. Layer 5 is what lets CI override anything without editing a file.

## Option 3: Install system dependencies in `local-setup.sh`

New in template v1.7.0. If your project needs a native binary before any gate can run — graphviz for a docs plugin, `libpq` for psycopg, pandoc — put it in an executable `local-setup.sh` at the repository root:

```bash
#!/usr/bin/env bash
set -euo pipefail

if ! command -v dot >/dev/null 2>&1; then
    sudo apt-get update && sudo apt-get install -y graphviz
fi
```

Every language layer's `install` runs it first, and `install` is a prerequisite of essentially every gate — so one file covers a local `make test`, GitHub Actions, GitLab CI and the devcontainer, with no workflow edit anywhere. Guard the expensive part yourself: the hook runs on every fresh CI job. A hook that exists but is not executable **fails** with a `chmod +x` hint, on the principle that a provisioning step someone believes is running must not pass quietly; having no hook at all simply succeeds.

## Option 4: Plug into the shipped workflows with a repo-owned file

The rule that template-owned workflow stubs are off-limits created a gap: some needs only the repo itself can answer, such as how CI should reach a private package index or where a release should be published. Template v1.10.0–v1.14.0 filled that gap with a pattern rather than more knobs. A workflow looks for a file **at a path no bundle ships**, and runs it if present. You commit the file; the sync never touches it.

| You need | Commit | Switch it on with |
|----------|--------|-------------------|
| Private dependencies in CI (a CodeArtifact login, a private index, a git credential) | `.github/actions/rhiza-setup/action.yml`, a composite action | Actions variable `RHIZA_SETUP_ENABLED=true`, plus the optional `RHIZA_SETUP_CREDENTIALS` secret |
| Publishing somewhere other than PyPI | `.github/actions/release-publish/action.yml` | Actions variable `RELEASE_PUBLISHER=custom` (`none` skips publishing; unset or `pypi` keeps Trusted Publishing) |
| Fewer CI minutes on a private repo | `[tool.rhiza.ci]` in `pyproject.toml` (below) | the table itself |

The setup action runs before `install` in the CI, book, marimo, benchmark, weekly and release jobs. It is the GitHub-side counterpart to `local-setup.sh`: that script provisions what every *gate* needs, and this action provisions what the *runner* needs before the gates can install anything. The publish action receives the already-built, already-validated distributions (`artifacts-dir`, `tag`, `version`). It must upload those rather than rebuild them, and it must fail when publication fails. Both fail closed: an invalid mode or a missing action file stops the release rather than falling back to public PyPI.

> **Why not just edit the workflow stub?** For the same reason `deploy-pages` became a setting: an edit to a managed stub is overwritten by the next sync, and `check-managed-files` refuses to commit it in the first place. Excluding the stub works, but then you stop receiving its updates, including the SHA-pin and permission-hardening fixes that have been landing in most recent releases.

### CI profiles

`[tool.rhiza.ci]` (template v1.12.0, extended in v1.13.0) chooses *how often* the expensive checks run, not *which* checks exist:

```toml
[tool.rhiza.ci]
profile = "lean"   # lean | standard | comprehensive (default)
```

- **`comprehensive`**, the default, is what every repo ran before: the full Python × OS matrix, lowest-direct-dependency tests and separate quality jobs on every PR.
- **`standard`** keeps the full matrix on PRs and moves the lowest-dependency tests to the weekly scheduled run.
- **`lean`** tests only the primary Python version (from `.python-version`) on Ubuntu, and runs the quality gates in one consolidated job.

Under `lean` and `standard`, CodeQL and the marimo notebooks are skipped on PRs and still run on pushes to the default branch. Every profile still runs every gate: formatting, deptry, type checking, the repository checks, docstring coverage, security and licence scanning. What changes is how often the expensive ones run. The Monday schedule, and a manual run with **full-validation** ticked, always run everything. An unknown profile fails CI planning rather than quietly running less.

This is a different setting from the `profiles:` in `template.yml`, and the two are easy to confuse. That one chooses which *files* the template supplies; this one chooses when the workflows those files define actually *run*.

> **Re-apply your ruleset after this update.** Lean runs the five quality gates inside one job, so their old per-job check names never report, and a branch rule that requires them would leave every Lean PR waiting forever. The shipped `.github/rulesets/main-branch-protection.json` now requires only `ci / CI gate`, the aggregate that fails if any selected job fails. GitHub does not read rulesets from the repository, though, so syncing the new file changes nothing until you `PUT` it to the API yourself. Template v1.14.0 added a weekly ruleset-drift check that tells you when the committed and live rulesets disagree.

## Option 5: Write down your own quality bar in `.rhiza/quality.md`

`/rhiza:quality` scores every repo against the same rubric, and some repos have already decided things the rubric doesn't know about: an extra gate they care about, a directory of generated code to leave alone, a deviation already argued through in a review. Since rhiza-claude v0.15.0 a repo can say so in `.rhiza/quality.md`. No sync delivers that file. It is a plain markdown charter that the command reads before running the first gate. Gates it names are added to the run under the same rules as the built-in ones.

The bounds matter as much as the feature. The charter is repo content, so a run that obeyed it without limits would let a repo grade its own work. The charter **cannot lower a threshold, hide a gate result, or authorise the command to change the repo.** It can add gates, focus the scoring and record context; it cannot excuse anything. Having one also doesn't change the run mode: a `.rhiza/` directory that holds only a charter is still an unmanaged repo, scored in degraded mode.

## Option 6: Exclude a file and own it locally

If you need to diverge significantly from a template file — for example, your project needs a custom CI workflow that is incompatible with the template's version — add the file to `exclude:` in `.rhiza/template.yml`:

```yaml
exclude: |
  .github/workflows/rhiza_ci.yml
```

From that point on, `/rhiza:update` will never touch that file. You are responsible for maintaining it, including applying any relevant upstream changes manually.

> **Warning:** Be deliberate here. Excluded files are excluded permanently until you remove them from the list. Security fixes in the template will not reach excluded files automatically.

## Option 7: Fork the template for your organisation

This is the recommended approach for teams. Instead of pointing all your projects at `Jebel-Quant/rhiza`, you fork it into your own organisation:

```
Jebel-Quant/rhiza  →  your-org/rhiza
```

Your fork becomes your org's source of truth. You customise it to reflect your team's standards — different default Python version, additional CI steps, org-specific secrets, whatever you need. All your projects then point their `repository:` at `your-org/rhiza`.

When `Jebel-Quant/rhiza` releases a new version, you decide when and what to pull into your fork. You are in control of what flows downstream.

```yaml
# .rhiza/template.yml in a project from your org
repository: your-org/rhiza
ref: v1.14.2
```

This pattern scales well: one place to manage standards, automated propagation to all consuming repos, and full control over what gets adopted and when.

## What you should never do

**Don't edit template-managed files directly** unless you also add them to `exclude:`. You will lose your changes the next time you run `/rhiza:update`.

**Don't work around updates** to avoid dealing with PRs. The `/rhiza:update` PR is the system working correctly. If an update surfaces too many changes you don't want, the right answer is to use `exclude:` for files you own locally, not to stop updating.

**Don't diverge silently.** If you make a local change and do not exclude the file, the next `/rhiza:update` PR will show the revert of your change. This is confusing for reviewers. Be explicit: if you own a file, exclude it.

## Summary of extension points

| Need | Mechanism | Committed? |
|------|-----------|------------|
| Your own `make` targets, or extending a task you invoke | `local.mk` at the repo root | Yes |
| Change how a template task behaves (folders, typechecker, thresholds, test timeout) | `[tool.rhiza-task]` in `pyproject.toml` | Yes |
| Change what a *reusable workflow* does (e.g. stop publishing to Pages) | `deploy-pages` in `[tool.rhiza-task]` — **not** the workflow stub, which is managed | Yes |
| A native binary every gate needs | Executable `local-setup.sh` at the repo root | Yes |
| Private-dependency access on GitHub's runners | `.github/actions/rhiza-setup/action.yml` + `RHIZA_SETUP_ENABLED` | Yes |
| Publish releases somewhere other than PyPI | `.github/actions/release-publish/action.yml` + `RELEASE_PUBLISHER=custom` | Yes |
| Spend fewer CI minutes per PR | `[tool.rhiza.ci] profile` in `pyproject.toml` | Yes |
| Your own standards for `/rhiza:quality` | `.rhiza/quality.md` | Yes |
| A per-developer override of one setting | `.rhiza/.env` | No — gitignored |
| Permanently own a specific file | Add to `exclude:` in `template.yml` | Yes |
| Customise the template itself for your whole org | Fork the template repo | — |

---

**Next:** [Lesson 11 — The Rhiza Ecosystem](./11-the-rhiza-ecosystem.md)
