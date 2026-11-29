# Lesson 8 — The Sync Lifecycle

Once Rhiza is set up, you largely stop thinking about it — until it is time to pull in a new template version. This lesson explains what drives an update, what the resulting PR contains, and how to handle it.

## How updates reach your project

There are three routes, and all of them end in the same kind of PR: the bumped `ref:` plus the changed template-owned files, and nothing else. They share the same sync code, so they differ only in who starts the sync.

**1. You run `/rhiza:update` yourself**

`/rhiza:update` is the update mechanism. When you run it in Claude Code, it:

1. Bumps your `ref:` to the latest (or a given) rhiza release.
2. Materialises the changed template files into your repo.
3. Resolves conflicts against the template upstream.
4. Opens a pull request containing **only** template-owned files — the paths `.rhiza/template.lock` records, never a blanket `git add --all`.

You can run it whenever you like. To check first whether you are behind the latest release, run `/rhiza:status --check` — it compares your pinned `ref:` against the latest upstream release.

Note what is *not* on that list: `/rhiza:update` runs no quality gates, produces no scorecard, and files no issues. The sync stays single-purpose so that exactly one code path writes template files. When you want the repo scored — before or after an update — run `/rhiza:quality`, which is built for it.

**2. The daily sync workflow opens the PR for you (GitHub)**

Since template v1.12.0 the `github` bundle ships `.github/workflows/rhiza_sync.yml`. Once a day it compares your `ref:` with the template's newest release. If you are behind, it runs the same sync scripts `/rhiza:update` uses and opens a PR from `rhiza/sync-<tag>`. That PR is a full update, not a reminder. Major version bumps are left for you to run by hand, and an existing branch for the same release is never duplicated. The workflow needs a `GH_PAT` secret, because `GITHUB_TOKEN` can neither push workflow changes nor trigger CI on the PR it opens. [Lesson 9](./09-renovate.md) covers the setup.

> **Older material describes a Renovate "notification" PR here.** Up to template v1.11.x the `renovate` bundle watched the `ref:` line and opened a one-line PR that applied no files, which you then followed with `/rhiza:update`. That manager was removed when the sync workflow arrived. If you still see such PRs, your `renovate.json` predates v1.12.0.

**3. Neither: `rhiza-task update`**

The sync itself does not belong to either of the above. Since `rhiza-task` v1.5.0 the same four steps are a task, so a `Makefile`, a shell script or a CI job can drive them with no LLM in the loop. On GitLab, which has no sync workflow yet, this is the piece to schedule:

```bash
TEMPLATE_REF=v1.14.2 uv run rhiza-task update
```

It bumps the pointer if you gave it a ref, syncs, resolves conflicts by taking the template's side, and stages exactly the delivered paths — then stops, leaving the commit to you and printing the command that commits precisely that set. This is the *same code path* `/rhiza:update` drives; what the command adds on top is working out which ref to move to and writing the PR body. [Lesson 11](./11-the-rhiza-ecosystem.md) covers the task, and the plugin's headless guide covers the underlying scripts.

## Reading a `/rhiza:update` PR

A `/rhiza:update` PR shows you a standard git diff of the template files that changed, and nothing else. Here is how to read it:

- **Added lines (green)**: New content in the template that your project does not have yet. Usually safe to accept.
- **Removed lines (red)**: Content removed from the template. Check whether you depend on anything being removed.
- **Changed lines**: Modifications to existing files. Read these carefully — they may update a workflow version, change a lint rule, or fix a bug.

The PR branch's own CI tells you whether the update leaves your project green. For a fuller picture — lint, types, docs, deps, security, tests, test-layout, complexity, architecture — run `/rhiza:quality` on the branch; the update itself will not tell you. If you bumped across several versions, check the template repo's changelog for the versions you are upgrading through.

## When to accept, modify, or reject

**Accept the PR as-is** when:
- The changes are CI workflow updates, runner version bumps, or linting rule adjustments that apply cleanly to your project.
- The diff looks correct and your tests pass in the PR branch.

**Modify the PR before merging** when:
- A change applies to your project but needs a small adjustment (e.g. the template added a workflow that references a file your project names differently).
- You want to accept most of the changes but exclude one file going forward — add it to `exclude` in `template.yml` and push to the PR branch.

**Close the PR without merging** when:
- The change is not relevant to your project (e.g. the template added Docker support but your project will never use containers).
- You have intentionally diverged from the template for a file and want to keep your local version.

> **Note:** Closing an update PR is fine — nothing changes until you merge. When you next run `/rhiza:update`, it will produce a fresh PR against the current template. If you want to permanently silence a specific file from updates, add it to `exclude:` in `template.yml`.

## Handling conflicts

Occasionally an update will run into a conflict — usually because you edited a template-managed file locally. `/rhiza:update` resolves conflicts against the template upstream as it builds the PR, but you still decide what to keep. Your options:

1. **Accept the template version**: If the template's version is better, take it and discard your local change.
2. **Keep your local version and exclude the file**: Add the file to `exclude:` in `template.yml` so future updates skip it, then keep your version.
3. **Merge both sets of changes manually**: Edit the file to incorporate what you need from both the template and your local version, then push to the PR branch.

### A file the template wants, but has never owned

A conflict means a file *both* sides changed. A **collision** is something else: the template wants to deliver a path that already exists in your repo and that `.rhiza/template.lock` does not list. This is typical when you adopt an existing project, which may already have its own `ruff.toml` or `.github/workflows/ci.yml`. It also happens when a new template release adds a file you happen to have.

Up to rhiza-claude v0.17.x the sync wrote over such a file. **Since v1.0.0 it refuses.** The check runs against the lock before anything is written. A path absent from the lock counts as unmanaged even when its bytes already match upstream. Every collision is reported together, and the sync stops with no template files and no lock written. Pick one of three ways out:

- **Move your file**, if the template's version should win and yours lives on elsewhere.
- **Exclude the destination** in `template.yml`, if the file is yours to keep (Lesson 10).
- **Transfer ownership explicitly**, with `--adopt-unmanaged` on the headless `sync.py`. It replaces the colliding files and records them in the lock, so later syncs treat them like any other managed file. It is opt-in on purpose and covers every reported collision in that run. Directories that block a template file are never replaced recursively.

The daily sync workflow and `rhiza-task update` drive the same scripts, so they stop on a collision in the same way. A sync PR that never appears for a release, while the workflow log names a set of paths, is usually this.

The cleanest long-term approach is to avoid editing template-managed files directly. Since template v1.5.0 the `check-managed-files` hook makes that hard to do by accident: it refuses a commit that touches a path the lock records, and tells you what to do instead. `/rhiza:update`'s own sync commit bypasses it, since that commit is precisely the one allowed to write those files. If you need custom behaviour, use the extension points described in Lesson 10.

> **Crossing v1.4.0.** An update that spans template v1.3.x → v1.4.0 or later is the one that is not routine. The synced make layer (`Makefile`, `.rhiza/rhiza.mk`, `.rhiza/make.d/`) and the synced check suite (`.rhiza/tests/`) are deleted, and their settings have to be carried across by hand into `[tool.rhiza-task]` — `SOURCE_FOLDER` becomes `source-folder`, `TYPECHECKER` becomes `typechecker`, and so on. Anything a repo had appended to its `Makefile` moves to `local.mk`. Read the diff on that one rather than skimming it; every later update goes back to being routine.

## Running an update

To pull in the latest template version at any time, run in Claude Code:

```
/rhiza:update
```

This bumps your `ref:` to the latest release, syncs the changed files, resolves conflicts, and opens a PR of template-owned files. Review the PR, then merge.

---

**Next:** [Lesson 9 — Staying Current: the Sync Workflow and Renovate](./09-renovate.md)
