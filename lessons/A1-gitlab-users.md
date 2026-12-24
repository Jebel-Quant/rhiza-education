# Appendix A1 — Rhiza on GitLab

Rhiza has full GitLab CI/CD support. If your project lives on GitLab rather than GitHub, this appendix covers what changes and what stays the same.

## What stays the same

Everything in lessons 1–6 applies equally to GitLab:

- The `.rhiza/template.yml` config file works identically.
- The rhiza-claude plugin commands (`/rhiza:init`, `/rhiza:update`) work identically — `/rhiza:init` asks whether your project is on GitHub or GitLab, and picks the matching profile from your answer.
- The `templates:`, `include:`, `exclude:`, and `language:` keys work identically.
- `core` plus one language layer is the base on either platform; only the CI overlays differ.
- The update lifecycle — `/rhiza:update` → diff → review → merge — is the same.
- The extension points (`local.mk`, `[tool.rhiza-task]`, `local-setup.sh`, `exclude:`) are the same.
- The tasks come from the same pinned `rhiza-task` CLI, so `uv run rhiza-task test` means the same thing on either platform.

## What changes: use the `gitlab` bundle

When configuring your `template.yml`, replace the `github` bundle with `gitlab`:

```yaml
# .rhiza/template.yml
repository: Jebel-Quant/rhiza
ref: v1.14.2
language: python

templates:
  - core
  - python-core
  - gitlab       # <-- instead of github
  - gitlab-tests
  - renovate
```

Or, more simply, use the `gitlab-project` profile, which expands to exactly the GitLab shape:

```yaml
repository: Jebel-Quant/rhiza
ref: v1.14.2
language: python

profiles:
  - gitlab-project
```

The `gitlab` bundle provides GitLab CI/CD equivalents for the workflows in the `github` bundle: CI testing, the code-quality gates, documentation, releases, and Renovate.

> **Note:** Do not include both `github` and `gitlab` in the same project. Pick one.

## What you get from the `gitlab` bundle

After syncing, your project will have:

```
.gitlab-ci.yml                   # Main CI entrypoint — includes all workflow files
.gitlab/workflows/
  rhiza_ci.yml                   # Multi-version Python CI
  rhiza_quality.yml              # Code-quality gates (lint, types, deps, security)
  rhiza_book.yml                 # Documentation (deploys to GitLab Pages)
  rhiza_release.yml              # Release and PyPI publishing
  rhiza_renovate.yml             # Renovate dependency updates
  rhiza_weekly.yml               # Weekly dependency-compatibility, link and lock-file advisory checks
```

**There is no `rhiza_sync.yml` here, and this is now a real difference between the platforms.** Since template v1.12.0 the GitHub `github` bundle ships a daily workflow that opens a PR for each new template release ([Lesson 9](./09-renovate.md)). GitLab has no counterpart yet, so template updates on GitLab still start with a person running `/rhiza:update`, or with a scheduled job you write yourself around `rhiza-task update` (see below). Commit hooks run locally via [rhiza-hooks](https://github.com/Jebel-Quant/rhiza-hooks), through `prek`, rather than as a CI workflow.

GitLab also has a `gitlab-quality-review` overlay — an opt-in advisory Claude design review of merge-request diffs, the counterpart to `github-quality-review`. It is in no profile; add the bundle if you want it.

> **Rust and Go are local-only for now.** The template's Rust and Go layers ship no hosted CI on either platform, so there is no `rust-gitlab-project` or `go-gitlab-project`. `/rhiza:init` writes `rust-local` or `go-local` regardless of host.

## Required CI/CD variables

Set these in your GitLab project under **Settings > CI/CD > Variables**:

| Variable | Required for | Notes |
|----------|-------------|-------|
| `RENOVATE_TOKEN` | Renovate MRs | A **Project** Access Token (not a personal one) with `api`, `read_repository` and `write_repository` scopes. GitLab's `CI_JOB_TOKEN` cannot create merge requests, so the `rhiza_renovate.yml` job stops with an error when `RENOVATE_TOKEN` is unset. |
| `PYPI_TOKEN` | Release workflow | Your PyPI API token. GitLab uses token-based authentication; OIDC Trusted Publishing is a GitHub-only feature. |

Mark both as **Masked** in the variable settings so they are not exposed in pipeline logs.

## Keeping the template up to date

GitLab has no scheduled sync pipeline (GitHub has had one since template v1.12.0). To pull the latest template changes into your project, run `/rhiza:update` from Claude Code. It works identically regardless of platform: bumps the `ref:`, applies the changed files, and opens a merge request containing only template-owned files. It produces no scorecard; if you want the repo scored, run `/rhiza:quality` separately. Run `/rhiza:status --check` any time to see whether your pinned `ref:` is behind the latest release.

**Don't wait for a Renovate MR to tell you.** Up to template v1.11.x the `renovate` bundle opened a `ref:` bump merge request as a notification of each new release. That manager was removed when GitHub got its sync workflow, and GitLab lost the notification with it. If you want the reminder back without an agent in the loop, schedule `rhiza-task update` in a pipeline of your own: it bumps the ref, syncs, resolves conflicts upstream-side and stages exactly the delivered files, and leaves the commit and the MR to you. Keep that job in a repo-owned file, not in a template-owned `.gitlab/workflows/` file, or the next sync will overwrite it.

## Key differences from the GitHub setup

**Merge request creation**

On GitHub the automation that opens pull requests, Renovate's app and the daily sync, runs with its own credentials or a `GH_PAT` secret. On GitLab, creating a merge request from CI requires a Project Access Token: the `rhiza_renovate.yml` job reads it as `RENOVATE_TOKEN` and fails fast when it is missing. (Older material, including the template's own GitLab README, calls this `PAT_TOKEN`; no GitLab job reads that name.)

**PyPI publishing**

The GitHub release workflow uses OIDC Trusted Publishing — no token is stored, the trust is established between GitHub Actions and PyPI directly. On GitLab, this mechanism is not available, so you store a `PYPI_TOKEN` as a CI/CD variable instead.

**Documentation pages**

The `book` workflow deploys to GitLab Pages. GitLab requires that the output of the pages job is in a directory called `public/`. This is handled automatically by the `rhiza_book.yml` workflow — you do not need to configure anything extra, but you do need to ensure GitLab Pages is enabled for your project (**Settings > General > Visibility, project features, permissions > Pages**).

**Python version matrix**

The GitHub CI workflow uses a fully dynamic matrix (Python versions are read from `pyproject.toml` at runtime). GitLab has limited support for dynamic matrices, so the GitLab CI workflow uses a static list (`3.12`, `3.13`, `3.14`, `3.15`). If you need to test against a different set of versions, edit `.gitlab/workflows/rhiza_ci.yml` and add the file to `exclude:` in `template.yml` so the sync does not overwrite your change.

## Renovate on GitLab

The `renovate` bundle works on GitLab too, and `renovate.json` does not need to change. Renovate supports GitLab natively and opens merge requests for your project's Python dependencies, along with the `pytest-rhiza` pin in `[tool.rhiza-task]`. It no longer touches `.rhiza/template.yml`, and it deliberately leaves `.gitlab-ci.yml` and the job images alone. Those are template-owned, so their pins are bumped upstream and arrive through the sync. Since v1.14.0 the GitLab job images themselves are pinned to exact versions and digests.

---

**Back to:** [Lesson 10 — Customising Safely](./10-customizing-safely.md) | [README](../README.md)
