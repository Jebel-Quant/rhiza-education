# Lesson 9 — Staying Current: the Sync Workflow and Renovate

A Rhiza-managed project pins two different kinds of version, and since template v1.12.0 they are kept current by two different tools:

| What is pinned | Where | Kept current by |
|----------------|-------|-----------------|
| The **template** — CI workflows, the `Makefile` shim and `RHIZA_TASK`, pre-commit hooks, lint config | `ref:` in `.rhiza/template.yml` | the daily **`rhiza_sync.yml`** workflow (GitHub), or you running `/rhiza:update` |
| Your **project's own dependencies**, plus the `pytest-rhiza` pin | `pyproject.toml` / `uv.lock`, `[tool.rhiza-task]` | **Renovate** (or Dependabot) |

Earlier editions of this lesson gave both jobs to Renovate. It used to watch the `ref:` line too and open a one-line "notification" PR when a new template release appeared, which you then had to follow up with `/rhiza:update`. That arrangement is gone. The rest of this lesson explains what replaced it and why the split is cleaner.

## The problem: a pin nobody moves

Say you brought a project onto the template at `ref: v1.8.0`. CI, linting and releases are all wired up. Three months later the template has shipped security fixes, SHA-pinned actions, a stricter pytest configuration and a new release check. Your project is still on `v1.8.0`.

Nothing tells you. Across a handful of projects you can notice by hand. Across twenty or thirty you get the same inconsistency-through-neglect that Rhiza exists to prevent. So *something* has to watch the pin.

## The daily sync workflow

The `github` bundle ships `.github/workflows/rhiza_sync.yml`, a small stub that calls a reusable workflow in the template repo once a day at 06:00 UTC (and on manual dispatch):

```yaml
name: "(RHIZA) SYNC"

on:
  schedule:
    - cron: "0 6 * * *"
  workflow_dispatch:

jobs:
  sync:
    uses: jebel-quant/rhiza/.github/workflows/rhiza_sync.yml@v1.14.2
    permissions:
      contents: write
      pull-requests: write
    secrets:
      GH_PAT: ${{ secrets.GH_PAT }}
```

Each run compares the `ref:` in `.rhiza/template.yml` with the template's newest release tag. If you are behind, it:

1. bumps the `ref:` to that tag,
2. syncs the template files using rhiza-claude's own stdlib-only scripts (`sync.py`, `resolve_conflicts.py`, `stage_synced.py`), pinned to a known rhiza-claude release,
3. resolves conflicts by taking the template's side,
4. stages **only** the paths `.rhiza/template.lock` records, and
5. opens a PR from a branch named `rhiza/sync-<tag>`.

**The PR is the real update.** The old Renovate PR was a one-line notification and merging it applied nothing. A sync PR carries the bumped ref *and* every changed file, the same content `/rhiza:update` would have produced, because it runs the same sync code. You review it the way [Lesson 8](./08-the-sync-lifecycle.md) describes and merge it.

Three things it deliberately does **not** do:

- **Major bumps are never automatic.** A move from `v1.x` to `v2.0.0` produces a warning in the run log and nothing else. You run `/rhiza:update` yourself and read that diff.
- **One PR per release.** If the branch `rhiza/sync-v1.14.2` already exists, later runs leave it alone, so an unmerged sync PR is never duplicated or force-pushed over.
- **Branch refs are skipped.** A project pinned to `main` or a commit SHA has opted out of release-based updates.

### It needs a `GH_PAT`

Set a `GH_PAT` repository secret: a fine-grained token with *Contents*, *Workflows* and *Pull requests* read/write, or a classic token with `repo` + `workflow`. Without it the workflow falls back to `github.token`, which runs into two GitHub rules:

- `GITHUB_TOKEN` **cannot push changes under `.github/workflows/`**, and most template releases touch a workflow.
- GitHub **does not start CI** on a PR opened with `GITHUB_TOKEN`, so the sync PR would sit there with no checks.

Tokens expire. When sync pushes start failing with `refusing to allow ... workflow`, regenerate the token and update the secret. To check right away instead of waiting for 06:00: `gh workflow run rhiza_sync.yml`.

> **The secret is forwarded by name, not with `secrets: inherit`.** GitHub only honours `inherit` when the caller sits in the same organisation or enterprise as the reusable workflow. From any other organisation the secret silently arrived empty. Every rhiza stub now spells its secrets out for that reason.

### What it looks like in practice

The workflow shipped in v1.12.0, and the effect shows in the projects in [Appendix A2](./A2-projects-using-rhiza.md). Template v1.14.2 was tagged on 27 November 2026. By the next morning, jquantstats, jsharpe and rhiza-hooks had each merged a PR from `rhiza/sync-v1.14.2`. Their v1.13.0 updates came from `/rhiza:update`, on branches named `rhiza_v1.13.0_<date>`, so you can tell the two routes apart from the branch name. A repo can use both: the workflow handles routine releases, and a maintainer who wants a release early runs the command.

## What Renovate does now

The `renovate` bundle still ships a `renovate.json`, with a narrower job. Its own description says it outright:

> Consumer repos get update PRs for the Python dependencies in `pyproject.toml` / `uv.lock` only. Workflows, pre-commit hooks, the devcontainer, Dockerfiles and GitLab CI are template-owned: their pins are bumped here in rhiza and arrive through rhiza sync.

The managers it enables are therefore exactly two:

```json
{
  "extends": [
    "config:recommended",
    ":automergeMinor",
    ":dependencyDashboard",
    ":maintainLockFilesWeekly",
    ":semanticCommits",
    ":pinDevDependencies"
  ],
  "minimumReleaseAge": "7 days",
  "enabledManagers": ["pep621", "custom.regex"]
}
```

### Why Renovate stopped touching template-owned files

Until v1.14.0 the bundle also enabled the `github-actions`, `pre-commit`, `dockerfile`, `devcontainer` and `gitlabci` managers. In a consumer repo every one of those edits a file the template owns. Two things went wrong with that:

- **The bump gets undone.** The next sync writes the template's version of the file over Renovate's edit, so the bump disappears.
- **The bump cannot even be committed.** Since template v1.5.0 the `check-managed-files` hook refuses a commit that touches a path the lock records ([Lesson 10](./10-customizing-safely.md)), so the Renovate PR fails its own checks.

The pins in those files are now bumped once, upstream in the template repo, and reach every consumer through the sync. One PR in one repo replaces one PR per consumer, and no consumer edits a file it does not own. The `github` bundle's `dependabot.yml` was narrowed the same way: only the `uv` ecosystem, with the same reasoning in its header comment.

For the same reason the `ref:` manager was removed when `rhiza_sync.yml` arrived. It bumped `ref:` without syncing any files, and it would now duplicate the sync workflow's PR.

### The one custom manager left: `pytest-rhiza`

The conformance checks are a package pinned in `[tool.rhiza-task]` ([Lesson 11](./11-the-rhiza-ecosystem.md)), and that pin is the consumer's to move:

```toml
[tool.rhiza-task]
pytest-rhiza = "pytest-rhiza==0.7.1"
```

No built-in manager reads that table (`pep621` sees only the dependency arrays), so the bundle keeps one custom regex manager with a `pypi` datasource that matches it. Without it the pin would only ever age.

> **A custom manager whose file pattern matches nothing reports no error.** It quietly stops finding updates. This one used to target `RHIZA_CHECKS_VERSION` in `.rhiza/make.d/quality.mk`. It went silently dead when the make layer retired in v1.4.0: nothing failed, and the pin simply stopped moving until someone noticed. After any update that relocates files, check that your custom managers still match something.

### A week's wait on third-party releases

`minimumReleaseAge: "7 days"` (Dependabot's `cooldown: default-days: 7` is the equivalent) holds every new third-party release back a week before Renovate proposes it. Combined with `:automergeMinor`, that delay is the defence: a compromised release has a week to be noticed and yanked before it could be merged unreviewed. Security updates bypass the wait. Packages released from Jebel-Quant itself, currently `pytest-rhiza`, are exempted with `minimumReleaseAge: "0 days"`. For a package you control, the release-then-bump flow is the normal way a new check reaches its users, and a week's wait would only delay it.

## Enabling Renovate

### Option 1 — The Renovate GitHub App (recommended for most teams)

The quickest way to start is the [Renovate GitHub App](https://github.com/apps/renovate). Install it and grant it access to your repositories. It picks up `renovate.json` on its next run, usually within a few hours. There is nothing to self-host and no token to manage.

On first activation Renovate opens a **Dependency Dashboard** issue listing every pending update, where you can trigger or silence individual PRs. Keep it: it is the easiest place to see the state of all pending dependency updates at a glance.

### Option 2 — Self-hosted Renovate

Organisations that cannot or prefer not to grant third-party app access can self-host Renovate. The standard approach runs the [official Docker image](https://docs.renovatebot.com/getting-started/running/) in a scheduled CI job. You control the token scope, run frequency and log verbosity. The trade-off is that you maintain the workflow and the token yourself.

## Practical configuration options

`renovate.json` is template-owned like any other synced file. If you need different Renovate behaviour, either exclude it in `template.yml` and own it ([Lesson 10](./10-customizing-safely.md)), or change it in your organisation's template fork so every project gets the change. Settings people commonly reach for:

- **`schedule`**, e.g. `["before 5am on Monday"]`, to review updates in a weekly batch rather than as they arrive.
- **`prConcurrentLimit`**, to avoid a flood of PRs on first activation.
- **`packageRules` with `groupName`**, to fold all minor and patch updates into one PR.

Leave `minimumReleaseAge` alone unless you have a better supply-chain defence. Turning it down to get updates sooner also lets a compromised release reach you sooner.

## Why this matters at Rhiza scale

With both pieces in place the lifecycle needs almost no manual scanning:

1. The template repo ships a new release.
2. Within a day, `rhiza_sync.yml` opens a PR carrying the bumped `ref:` and every changed template file in each subscriber repo.
3. A reviewer reads the diff (and, across several releases, the template's changelog) and merges.
4. Renovate meanwhile keeps the project's *own* dependencies moving, a week behind upstream on purpose.

Major template versions and branch-pinned projects are left to a human. Everything else no longer depends on someone remembering to check.

## On GitLab

There is no GitLab counterpart to `rhiza_sync.yml` yet. A GitLab project learns about new template releases from `/rhiza:status --check`, or by running `/rhiza:update` (or `rhiza-task update`) on a schedule of its own choosing. The `renovate` bundle and the `gitlab` bundle's `rhiza_renovate.yml` job still work. Since the change above, they keep your Python dependencies current and **no longer open `ref:` bump merge requests**. See [Appendix A1 — GitLab Users](./A1-gitlab-users.md).

---

**Next:** [Lesson 10 — Customising Safely](./10-customizing-safely.md)
