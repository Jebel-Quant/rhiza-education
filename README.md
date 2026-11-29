<p align="center">
  <img src="lessons/assets/rhiza-logo.svg" width="120" alt="Rhiza logo" />
</p>

# rhiza-education

[![CodeFactor](https://www.codefactor.io/repository/github/jebel-quant/rhiza-education/badge)](https://www.codefactor.io/repository/github/jebel-quant/rhiza-education)
[![Coverage](https://jebel-quant.github.io/rhiza-education/coverage-badge.svg)](https://jebel-quant.github.io/rhiza-education/reports/html-coverage/)

Training for and with [Rhiza](https://github.com/Jebel-Quant/rhiza) — the living template system for software projects.

The companion website (rendered, searchable) is at **https://jebel-quant.github.io/rhiza-education/**.

## Who this is for

Developers who are comfortable with Python, git, and basic CI/CD, and want to adopt Rhiza in a new or existing project.

The curriculum teaches Rhiza through Python, which is where the template is most complete. Since template `v1.3.0` Rhiza is multi-language: `core` is language-neutral and a **language layer** — `python-core`, `rust-core`, or `go-core` — supplies the build and test targets on top of it. Everything about config, bundles, syncing, and the update lifecycle applies unchanged whichever layer you pick; only the toolchain behind the `install` and `test` tasks differs. Hosted CI has not shipped for Rust and Go yet, so those get local-first profiles.

The curriculum is current for **rhiza `v1.14.2`** and **rhiza-claude `v1.0.0`**, alongside `rhiza-task` v1.12.0, `pytest-rhiza` v0.7.1 and `rhiza-hooks` v1.3.2. The change to read first in this edition is **how template updates arrive**. On GitHub a daily `rhiza_sync.yml` workflow opens the update PR itself, ref bump and synced files together, and Renovate's job has narrowed to the project's own Python dependencies (Lessons 8 and 9). Note also that rhiza-claude moved to the **PolyForm Noncommercial** licence at v1.0.0 and gained `/rhiza:fix` (Lesson 11). Lesson 10 picks up the new repo-owned extension points: CI profiles, private-dependency setup, custom release publishers and `.rhiza/quality.md`. If you are coming from material written against v1.3.x, the change to read first is still v1.4.0, which retired the synced make layer in favour of the pinned [`rhiza-task`](https://github.com/Jebel-Quant/rhiza-task) CLI; Lessons 5, 10 and 11 cover it.

## Curriculum

| # | Lesson | What you'll learn |
|---|--------|-------------------|
| — | [Preamble — The Repo Zoo Problem](lessons/preamble-repo-zoo.md) | What goes wrong at scale, why template systems can't fix it, and when Rhiza was born |
| 1 | [CI/CD Concepts](lessons/01-cicd-concepts.md) | Pipelines, jobs, triggers, GitHub Actions, matrix builds — the vocabulary the curriculum assumes |
| 2 | [uv and uvx](lessons/02-uv-and-uvx.md) | The package manager and tool runner that underpins the Rhiza ecosystem |
| 3 | [Python Project Conventions](lessons/03-python-project-conventions.md) | src layout, PEP 621 `pyproject.toml`, and `tests/` structure |
| 4 | [Why Rhiza?](lessons/04-why-rhiza.md) | The problem with one-shot scaffolding and how Rhiza solves it |
| 5 | [Core Concepts](lessons/05-core-concepts.md) | The key abstractions: template repos, syncing, and the sync loop |
| 6 | [Getting Started](lessons/06-getting-started.md) | Install Rhiza, initialise a project, and run your first sync |
| 7 | [Configuring Your Template](lessons/07-configuring-your-template.md) | Anatomy of `template.yml`, bundles, include/exclude patterns |
| 8 | [The Sync Lifecycle](lessons/08-the-sync-lifecycle.md) | How automated sync PRs work and how to review them |
| 9 | [Staying Current](lessons/09-renovate.md) | The daily sync workflow that opens template-update PRs, and what Renovate still does |
| 10 | [Customising Safely](lessons/10-customizing-safely.md) | `local.mk`, `[tool.rhiza-task]`, `local-setup.sh`, repo-owned workflow hooks, CI profiles and `exclude:` — extend a project without fighting the sync |
| 11 | [The Rhiza Ecosystem](lessons/11-the-rhiza-ecosystem.md) | rhiza-claude, rhiza-task, pytest-rhiza, rhiza-hooks, and rhiza-brainbug |
| 12 | [Further Reading](lessons/12-further-reading.md) | Direct links to every doc file across the Rhiza repos, organised by topic |

Work through the lessons in order — each one builds on the last.

## Appendices

| # | Appendix | What you'll learn |
|---|----------|-------------------|
| A1 | [GitLab Users](lessons/A1-gitlab-users.md) | What changes when your project lives on GitLab instead of GitHub |
| A2 | [Projects Using Rhiza](lessons/A2-projects-using-rhiza.md) | Real repos using Rhiza — from Stanford's CVXGRP to Janus Henderson — with annotated `template.yml` files |
| A3 | [Contributors](lessons/A3-contributors.md) | The people who built Rhiza and its ecosystem, with profiles and contribution counts |

Work through the appendices that apply to your setup — each is self-contained.
