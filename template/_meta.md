---
type: meta
title: "Bundle Meta"
description: "What this .opencode/ bundle is and how to work with it"
generated: { by: human:creator, at: 2026-12-20T00:00:00Z }
status: stable
tags: [meta, okf]
---

# Bundle Meta

This `.opencode/` directory is an [OKF](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md) v0.3 bundle with extensions. It is **local by default** — `init-okf` adds `.opencode/` to `.git/info/exclude` when the project is already inside a git repository (nothing is committed automatically).

## What's here

- **Project context** — [AGENTS.md](AGENTS.md), entry point
- **Reference files** — `_*.md`, lazy-loaded
- **Dynamic artifacts** — `issue/`, `playbook/`, `pr/`, `analysis/`, `runbooks/`, `archive/`
- **OKF log** — [log.md](log.md), user-owned chronological bundle log
- **Work log** — [WORK_LOG.md](WORK_LOG.md), local session records

Full index: [index.md](index.md)

## Template version

- **Version:** <vX.Y.Z>
- **Installed:** <YYYY-MM-DD>
- **Last updated:** <YYYY-MM-DD>
- **Source:** <repo-url>

Version details are also in `.template-version` (machine-readable tooling metadata; not an OKF concept)

## OKF v0.3 base + extensions

This bundle follows OKF v0.3 with the following extensions:

| Extension                  | What we added                                                                                                      |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `AGENTS.md` as entry point | Project context entry point alongside the reserved `index.md`                                                      |
| `_*.md` naming             | Prefix `_` marks reference files (partials)                                                                        |
| `x-okf-bundle-*` keys      | Namespaced extension keys: state, severity, issue, last-tested                                                     |
| `WORK_LOG.md`              | Local session work log, separate from the OKF log                                                                  |
| `log.md`                   | Valid OKF log, user-owned, date-grouped (`## YYYY-MM-DD`)                                                          |
| Subdirectories             | `issue/`, `playbook/`, `pr/`, `analysis/`, `runbooks/`, `archive/` for dynamic content                             |
| Custom `type` values       | `project-context`, `setup`, `worklog`, `backlog`, `decision-log`, `testing`, `api`, `release`, `performance`, etc. |

The bundle-root [index.md](index.md) declares `okf_version: "0.3"` in its frontmatter. Custom keys use the `x-okf-bundle-<name>` namespace so future OKF versions never collide with them.

Subdirectory `index.md` files and `log.md` have no frontmatter, per OKF v0.3.

Local extract of the spec: [SPEC_REFERENCE.md](SPEC_REFERENCE.md).

## How to update

If this bundle was installed via `init-okf` (legacy alias: `init-opencode`):

```bash
# From the project root
init-okf --update <project-dir>
```

- **Never overwritten (user-owned):** `WORK_LOG.md`, `_backlog.md`,
  `_concepts.md`, `_decisions.md`, `log.md`
- **Always overwritten (template-owned):** `.gitignore`, `AGENTS.md`,
  `index.md`, `SPEC_REFERENCE.md`, `_api.md`, `_ci.md`, `_codestyle.md`,
  `_commands.md`, `_env.md`, `_files.md`, `_glossary.md`, `_meta.md`,
  `_performance.md`, `_release.md`, `_security.md`, `_setup.md`,
  `_templates.md`, `_testing.md`, `_troubleshooting.md`, `_worklog.md`,
  `analysis/index.md`, `analysis/_finding.md`, `runbooks/index.md`,
  `runbooks/_runbook.md`
- Files you create elsewhere (for example `issue/*`, `playbook/*`, `pr/*`,
  `archive/*`, or additional analysis/runbook files) are not touched by
  `--update`.
- `--update` preserves the existing frontmatter of the bundle-root
  `index.md`, as OKF v0.3 requires when an index is regenerated.
- **Diff preview:**

  ```bash
  init-okf --diff <project-dir>
  ```

## Other agent harnesses

OpenCode discovers `.opencode/AGENTS.md` automatically. For Claude Code,
Codex, Cursor, Copilot, and other AGENTS.md-aware tools, create optional
root adapters:

```bash
init-okf --adapters <project-dir>
```

This adds a managed pointer block to root `AGENTS.md` and `CLAUDE.md`
without overwriting existing content. When `.opencode/` already exists,
`--adapters` changes only root adapters; use `--update --adapters` to
refresh the bundle too. Remove adapters with:

```bash
init-okf --remove-adapters <project-dir>
```

## Rules

- **Keep this directory local.** `init-okf` adds `.opencode/` to
  `.git/info/exclude` when run inside a git repository. If you initialize git
  later, add `.opencode/` to `.git/info/exclude` (or re-run
  `init-okf --update <project-dir>`). To commit the bundle intentionally,
  remove that exclude line and add files explicitly.
- **Never put secrets** in any file here. See [_security.md](_security.md)
- **Update `generated.at`** only for meaningful content changes; do not
  change it for formatting, whitespace, or link repair (OKF §5.2)
- **Use `x-okf-bundle-*`** for custom frontmatter keys. Consumers must not
  reject unknown extension keys; producers modifying a file must preserve
  keys they do not know.
