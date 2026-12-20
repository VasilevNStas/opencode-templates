# OKF Project Template

A complete guide to `.opencode/` — a local OKF v0.3 knowledge bundle for AI coding agents (OpenCode, Claude Code, Codex, Cursor, Copilot, and others).

---
## Table of contents

- [What it is and why](#what-it-is-and-why)
- [Key concepts](#key-concepts)
- [How it works](#how-it-works)
- [Bundle structure](#bundle-structure)
- [Template files](#template-files)
- [Dynamic artifacts](#dynamic-artifacts)
- [How files relate](#how-files-relate)
- [OKF and this template](#okf-and-this-template)
- [`type` dictionary](#type-dictionary)
- [Installation](#installation)
- [Usage](#usage)
- [Workflow scenarios](#workflow-scenarios)
- [init-okf](#init-okf)
- [Caveats](#caveats)
- [FAQ](#faq)
- [Philosophy](#philosophy)

---
## What it is and why

When an AI coding agent works on a project, it loads project instructions from `AGENTS.md` or a harness-specific file. The problem: developers dump **everything** there — architecture, code style, CI tables, file lists, decision history. The file grows to 500–600 lines, of which 50 are needed at any given moment.
The rest is noise — it burns tokens and distracts the agent.

This template solves the problem through **lazy loading**:
- `AGENTS.md` — only the core: what the project is, how to build it, key components, where to go next;
- Everything detailed — in topical files (`_*.md`) that are read only when the task requires it;
- Dynamic artifacts (issue, playbook, PR, analysis, runbooks) — in separate directories;

**Key principle:** `AGENTS.md` is not an encyclopedia, it's a table of contents. The encyclopedia lives in `_*.md` files.

---
## Key concepts

### Bundle

**Bundle** is an OKF term. It's a **directory of concept documents** organized by specific rules: frontmatter, cross-linking, reserved names.

In this template, the bundle is `.opencode/` at the project root.

```
my-project/
├── .opencode/          ← ← ← the bundle
│   ├── AGENTS.md
│   ├── _concepts.md
│   └── ...
├── src/
└── README.md
```

The bundle is **local by default** — `init-okf` adds `.opencode/` to your local `.git/info/exclude` when run inside a git repository, so nothing is committed automatically. It is your personal knowledge base and working tool.
### Lazy loading

`_*.md` files are **not loaded automatically**. The agent reads them only when it decides the task matches a description in `AGENTS.md`.

Example:
- You say: "CI is red, figure it out";
- The agent sees in `AGENTS.md`: `_ci.md — when CI fails`;
- It reads `_ci.md` and diagnoses;

This saves context: the agent doesn't spend tokens on files that aren't relevant right now.
### OKF

**Open Knowledge Format** — an open standard (originally introduced by Google Cloud; maintained by the open-knowledge-format project) for representing knowledge as markdown files with YAML frontmatter.

A `.md` file is a **concept document** when it has YAML frontmatter with a non-empty `type`. A `.md` file without frontmatter or `type` is not a concept (for example subdirectory `index.md` and `log.md`); non-`.md` files are assets. Concept documents have two parts:
1. **Frontmatter** — metadata (required field `type`);
2. **Body** — markdown content;

The bundle follows OKF v0.3 **with extensions** (see [OKF and this template](#okf-and-this-template)).
### Lazy vs eager

| Eager (everything at once)   | Lazy (on demand)            |
| ---------------------------- | --------------------------- |
| One large AGENTS.md          | Core + topical files        |
| 500+ lines always in context | ~100 lines + files on demand |
| Agent drowns in noise        | Agent stays focused         |

---
## How it works

### Agent entry points

OpenCode reads `.opencode/AGENTS.md` and merges `AGENTS.md` files from every level up the directory tree (including `~/.config/opencode/AGENTS.md` as global rules) automatically.

Other harnesses use their own entry files:
- Codex, Copilot, Cursor/Grok Build, and other AGENTS.md-aware tools read root `AGENTS.md`;
- Claude Code reads `CLAUDE.md` (and `.claude/CLAUDE.md`); when no CLAUDE file exists on the path, it reads root `AGENTS.md`;
- Gemini CLI reads `GEMINI.md` by default; add `AGENTS.md` to `context.fileName` in its settings.

`init-okf --adapters <project>` creates optional managed blocks in root `AGENTS.md` and `CLAUDE.md` so these agents discover the bundle. On an existing `.opencode/` bundle it changes only adapters; use `--update --adapters` to refresh the bundle too. Without `--adapters`, only OpenCode is auto-wired and the project root is untouched.
### How the bundle is read

1. `AGENTS.md` is opened — the entry point;
2. The agent gets minimal context: what the project is, stack, build;
3. Using the reference files table, the agent decides what to read next;
4. Reads the relevant `_*.md` files;
5. Works;
### Your role

You **don't manage file loading manually**. You state a task in natural language. The agent decides which files it needs.

Examples:

| What you say             | What the agent reads                         |
| ------------------------ | -------------------------------------------- |
| "Add a new component"    | `_concepts.md`, `_codestyle.md`, `_files.md` |
| "CI is red"              | `_ci.md`, `_troubleshooting.md`              |
| "Working on issue #123"  | `_templates.md`, `_concepts.md`              |
| "I need a deep analysis" | `_concepts.md`, creates `analysis/*`         |

---
## Bundle structure

Full structure of `.opencode/`:

```
.opencode/
├── .gitignore                    ← bundle-local ignore rules
├── .template-version             ← template version (machine-readable)
│
├── index.md                      ← OKF bundle metadata + table of contents
├── log.md                        ← OKF chronological log (user-owned)
├── AGENTS.md                     ← main file
├── SPEC_REFERENCE.md             ← extract of OKF v0.3
│
├── _concepts.md                  ← architecture
├── _setup.md                     ← local setup
├── _env.md                       ← environment map
├── _codestyle.md                 ← style and conventions
├── _commands.md                  ← command cheat sheet
├── _files.md                     ← file map
├── _glossary.md                  ← domain terms
├── _security.md                  ← secrets handling
├── _troubleshooting.md           ← local problems
├── _decisions.md                 ← ADR log
├── _backlog.md                   ← future work
├── _worklog.md                   ← WORK_LOG template
├── _templates.md                 ← issue/PR templates
├── _testing.md                   ← testing practice (fixtures, mocking, coverage)
├── _api.md                       ← API reference (endpoints, methods)
├── _release.md                   ← release process and rollback
├── _performance.md               ← benchmarks, profiling, SLO targets
├── _ci.md                        ← CI workflows and failures
├── _meta.md                      ← bundle meta
│
├── WORK_LOG.md                   ← seeded from template, filled during sessions
│
├── issue/                        ← active PROJECT_SUMMARY
├── playbook/                     ← active PLAYBOOK
├── pr/                           ← PR description drafts
├── analysis/                     ← analysis findings
│   ├── index.md
│   └── _finding.md
├── runbooks/                     ← incident procedures
│   ├── index.md
│   └── _runbook.md
└── archive/                      ← completed issue/playbook/pr
```

---
## Template files

### Core

| File        | Role                                      | Length      |
| ----------- | ----------------------------------------- | ----------- |
| `AGENTS.md` | Entry point. Project context + navigation | ~100 lines |
| `index.md`  | OKF bundle metadata + index                | ~45 lines   |
| `log.md`    | OKF chronological log (user-owned)         | ~10 lines   |

### Onboarding — understanding the project

| File           | When to read                      |
| -------------- | --------------------------------- |
| `_setup.md`    | First run from scratch            |
| `_concepts.md` | Architecture, patterns, data flow |
| `_glossary.md` | Unfamiliar domain term            |

### Daily work — everyday tasks

| File            | When to read                                                 |
| --------------- | ------------------------------------------------------------ |
| `_templates.md` | New issue — SUMMARY, PLAYBOOK, PR                            |
| `_worklog.md`   | Starting/continuing a session                                |
| `_testing.md`   | Testing practice — fixtures, mocking, golden files, coverage |
| `_backlog.md`   | Planning, ideas, tech debt                                   |
| `_decisions.md` | "Why is it like this" — ADR                                  |
| `_codestyle.md` | Writing code — SPDX, lint, conventions                       |
| `_commands.md`  | Need a command — build/test/run                              |

### When things break — diagnostics

| File                  | When to read             |
| --------------------- | ------------------------ |
| `_ci.md`              | CI failed                |
| `_troubleshooting.md` | Local environment broken |
| `runbooks/`           | Incident in prod         |

### Navigation & safety — reference and safety

| File              | When to read                                                         |
| ----------------- | -------------------------------------------------------------------- |
| `_files.md`       | Looking for where things live                                        |
| `_env.md`         | Environment map — dev, staging, prod                                 |
| `_security.md`    | Secrets, vulnerabilities                                             |
| `analysis/`       | Deep analysis findings                                               |
| `_meta.md`        | How the bundle itself is organized                                   |
| `_api.md`         | Public API — methods, commands, endpoints (optional)                 |
| `_release.md`     | Release process — versioning, publishing, rollback (optional)        |
| `_performance.md` | Performance tracking — benchmarks, profiling, SLO targets (optional) |

### Utility

| File                | Role                |
| ------------------- | ------------------- |
| `SPEC_REFERENCE.md` | Extract of OKF v0.3 |
| `.gitignore`        | Bundle-local ignore rules |
| `.template-version` | Template version          |

---
## Dynamic artifacts

These directories **fill up as you work**. Their contents are unique to each project and each issue.
### `issue/`

Active `PROJECT_SUMMARY_<N>.md` — issue snapshots.
Created at the start of work on an issue. After the PR is merged — moved to `archive/`.
### `playbook/`

Active `PLAYBOOK_<N>.md` — issue solution strategy.
Created when the solution isn't obvious. May be absent for simple tasks.
### `pr/`

`PR_<N>.md` drafts — pull request descriptions.
Created before opening the PR. After merge — moved to `archive/`.
### `analysis/`

Deep analysis findings: audit, performance, tech debt.
- `index.md` — summary table;
- `_finding.md` — single finding template;
- `F-001-xxx.md`, `F-002-xxx.md` — specific findings;

Findings are **not tasks** — they're reports on state. To act, create a task in `_backlog.md`.
### `runbooks/`

Incident response procedures for prod.
- `index.md` — index of all runbooks;
- `_runbook.md` — template;
- `db-failover.md`, `rollback-release.md` — specific procedures;

Read **under pressure**. Format: command + Expected + "if it doesn't work".
### `archive/`

Completed issue/playbook/pr. Moved here after PR merge.
Can be organized by date or by issue number.

---
## How files relate

```text
                    AGENTS.md
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
    Onboarding      Daily work     When things break
        │               │               │
        ├─_setup        ├─_templates    ├─_ci
        ├─_concepts     ├─_worklog      ├─_troubleshooting
        └─_glossary     ├─_backlog      └─runbooks/
                        ├─_decisions
                        ├─_codestyle
                        └─_commands

                        Navigation & safety
                        │
                        ├─_files
                        ├─_env
                        ├─_security
                        ├─analysis/
                        └─_meta
```

Key relationships between files:

```text
_setup.md ─────────→ _env.md          (non-local envs)
_setup.md ─────────→ _security.md     (secrets rules)
_setup.md ─────────→ _troubleshooting.md (if verify fails)

_codestyle.md ─────→ _commands.md     (commands)
_codestyle.md ─────→ _concepts.md     (testing strategy)

_ci.md ────────────→ _troubleshooting.md (local issues)
_ci.md ────────────→ runbooks/         (prod incidents)

_worklog.md ───────→ _decisions.md     (significant decisions)
_worklog.md ───────→ _backlog.md       (Next → tasks)

_templates.md ─────→ issue/            (PROJECT_SUMMARY)
_templates.md ─────→ playbook/         (PLAYBOOK)
_templates.md ─────→ pr/               (PR description)

analysis/ ─────────→ _backlog.md       (finding → task)
_decisions.md ─────→ _backlog.md       (Follow-up → task)
```

**Rule "link, don't duplicate":** if something appears in two files, link instead of copy.

---
## OKF and this template

### What OKF is

**Open Knowledge Format v0.3** — an open standard for representing knowledge as markdown files with YAML frontmatter. Minimalism: no central schema registry, no mandatory tooling.

Full spec:
[SPEC.md](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md)
Local extract: [`SPEC_REFERENCE.md`](template/SPEC_REFERENCE.md)

### What we use from OKF

| OKF concept       | In this template |
| ----------------- | ---------------- |
| Bundle            | The whole `.opencode/` directory |
| Concept document  | Any `.md` with frontmatter and non-empty `type` (non-concept `.md` and assets are allowed) |
| YAML frontmatter  | `---` block, YAML 1.2 core schema, `type` required for concepts |
| Trust & lifecycle | `generated`, current `verified` events, `status`, `stale_after` |
| Provenance        | `sources:` in frontmatter plus Markdown footnotes keyed by `sources[].id`; no body `# Citations` |
| Paths & links     | Bare path resolves from the containing file; leading `/` resolves from bundle root; URL schemes are absolute |
| Reserved files    | Root `index.md` may carry bundle metadata (`okf_version: "0.3"`); subdirectory `index.md` and `log.md` have no frontmatter |
| `sources:`        | Provenance with required `resource` and optional credibility signals / `usage_window` |
| Extensions        | `x-<producer>-<name>` keys; we use `x-okf-bundle-*` |

### What we added on top of OKF

| Extension | Why |
| --- | --- |
| `AGENTS.md` as project context entry point | OpenCode reads it at startup; optional root adapters expose it to other agents |
| `_*.md` prefix | Visually marks reference files |
| Lazy loading | Saves agent context |
| `WORK_LOG.md` | Local session chronology, separate from the OKF `log.md` |
| `x-okf-bundle-*` keys | Namespaced state, severity, issue, last-tested |
| Directories `issue/`, `playbook/`, `pr/` | Dynamic workflow artifacts |
| `analysis/` | Structured analysis output |
| `runbooks/` | Incident procedures |
| Extended `type` dictionary | Types specific to our tasks |

### OKF v0.3 conformance and tolerance

A bundle conforms to OKF v0.3 when every frontmatter block parses as a YAML mapping and each reserved file (`index.md`, `log.md`) matches the specification's structure when present.

Consumers **must not reject** a bundle because of:
- Missing optional frontmatter fields;
- Unknown `type` values;
- Unknown additional frontmatter keys;
- Broken cross-links;
- Missing `index.md`.

Unknown `status` values are not stable; consumers keep and display them. Unparseable `stale_after` is never treated as fresh. Consumers derive trust tiers only from current `verified` events (`at >= generated.at`, or all events when `generated` is absent). We follow this tolerance principle: the bundle stays useful as it grows, gets refactored, and is partially generated by agents.

---
## `type` dictionary

OKF does not register `type` centrally, but for consistency within a single project it's useful to stick to a fixed set.

| `type`            | File                           |
| ----------------- | ------------------------------ |
| `project-context` | `AGENTS.md`                    |
| `meta`            | `_meta.md`                     |
| `spec-reference`  | `SPEC_REFERENCE.md`            |
| `architecture`    | `_concepts.md`                 |
| `setup`           | `_setup.md`                    |
| `env`             | `_env.md`                      |
| `codestyle`       | `_codestyle.md`                |
| `commands`        | `_commands.md`                 |
| `files`           | `_files.md`                    |
| `glossary`        | `_glossary.md`                 |
| `security`        | `_security.md`                 |
| `troubleshooting` | `_troubleshooting.md`          |
| `ci`              | `_ci.md`                       |
| `decision-log`    | `_decisions.md`                |
| `backlog`         | `_backlog.md`                  |
| `worklog`         | `_worklog.md`, `WORK_LOG.md`   |
| `templates`       | `_templates.md`                |
| `testing`         | `_testing.md`                  |
| `api`             | `_api.md`                      |
| `release`         | `_release.md`                  |
| `performance`     | `_performance.md`              |
| `finding`         | `analysis/F-*.md`              |
| `runbook`         | `runbooks/*.md`                |
| `project-summary` | `issue/PROJECT_SUMMARY_<N>.md` |
| `playbook`        | `playbook/PLAYBOOK_<N>.md`     |
| `pr`              | `pr/PR_<N>.md`                 |

Reserved `index.md` and `log.md` files (root, subdirectory, or nested) are not concept documents and have no `type`. A `.md` file without frontmatter or `type` is not a concept.

Consumers (including the agent) must **tolerate** unknown `type` values — this is an OKF requirement. But producers (us) try not to multiply new ones without need.

---
## Installation

The template repository must be cloned: `init-okf` reads `template/` from
that clone. Downloading only the script is not enough.

```bash
git clone https://github.com/VasilevNStas/opencode-templates \
  ~/Projects/opencode-templates

mkdir -p ~/.local/bin
ln -sf ~/Projects/opencode-templates/bin/init-okf ~/.local/bin/init-okf
chmod +x ~/.local/bin/init-okf

# Optional legacy aliases (init-opencode / OPENCODE_TEMPLATE_REPO still work)
ln -sf ~/Projects/opencode-templates/bin/init-opencode ~/.local/bin/init-opencode
chmod +x ~/.local/bin/init-opencode

# Make sure ~/.local/bin is on PATH, then verify:
init-okf --help
```

If the template clone is elsewhere, set `OKF_TEMPLATE_REPO` (or the legacy
`OPENCODE_TEMPLATE_REPO`). With a symlink, `init-okf` resolves the link and
auto-detects the template repository root, so the clone can live anywhere.
Precedence: `OKF_TEMPLATE_REPO` → `OPENCODE_TEMPLATE_REPO` → auto-detected
from the script/symlink location → `~/Projects/opencode-templates`. A copy
instead of a symlink has no link back to the clone: `cp
~/Projects/opencode-templates/bin/init-okf ~/.local/bin/` and `chmod +x
~/.local/bin/init-okf` works with the fallback path or `OKF_TEMPLATE_REPO`.

Detailed installer reference (Russian): [bin/instructions.md](bin/instructions.md).

---
## Usage

### Quick start

```bash
# Install template into a new project (OpenCode auto-discovers .opencode/AGENTS.md)
mkdir -p ~/Projects/my-app
init-okf ~/Projects/my-app

# Install into an existing project
init-okf --analyze ~/Projects/existing-repo

# Add root adapters for Claude Code, Codex, Cursor, Copilot, etc.
# (on an existing bundle this changes only root adapters; it does not reinstall)
init-okf --adapters ~/Projects/my-app
```
### What to do after initialization

**New project:** tell the agent — "starting a new project, help me fill in the template". The agent will ask questions and fill files.

**Existing project:** tell it — "analyze the repository and fill in the template". The agent will study the code, CI, and structure and fill all templates.
### Updating

```bash
# Preview what will change
init-okf --diff ~/Projects/my-app

# Apply the update
init-okf --update ~/Projects/my-app
```

**Never overwritten (user-owned):** `WORK_LOG.md`, `_backlog.md`, `_concepts.md`, `_decisions.md`, `log.md`.

**Always overwritten (template-owned):** `.gitignore`, `AGENTS.md`, `index.md`, `SPEC_REFERENCE.md`, `_api.md`, `_ci.md`, `_codestyle.md`, `_commands.md`, `_env.md`, `_files.md`, `_glossary.md`, `_meta.md`, `_performance.md`, `_release.md`, `_security.md`, `_setup.md`, `_templates.md`, `_testing.md`, `_troubleshooting.md`, `_worklog.md`, `analysis/index.md`, `analysis/_finding.md`, `runbooks/index.md`, `runbooks/_runbook.md`.

Dynamic files you create in `issue/`, `playbook/`, `pr/`, `archive/`, and additional files in `analysis/` or `runbooks/` are not touched by `--update`. The existing frontmatter of the bundle-root `index.md` is preserved (OKF v0.3 requirement); the body comes from the template.

---
## Workflow scenarios

### Scenario 1: new project

```markdown
1. init-okf ~/Projects/my-app
2. Open OpenCode or another coding agent in my-app/
3. Say: "starting a new project, help me fill in the template"
4. Agent asks questions, fills files
5. You refine
6. Agent commits the result
```
### Scenario 2: existing project

```markdown
1. init-okf --analyze ~/Projects/existing-repo
2. Open OpenCode or another coding agent
3. Say: "analyze the repository and fill in the template"
4. Agent studies structure, code, CI
5. Fills all files
6. Optionally: creates analysis/ with findings
```
### Scenario 3: working on an issue

```markdown
1. Say: "working on issue #123"
2. Agent creates issue/PROJECT_SUMMARY_123.md and playbook/PLAYBOOK_123.md
3. Reads _concepts.md (understands the architecture)
4. You discuss the approach
5. Agent writes code, following _codestyle.md
6. Runs commands from _commands.md
7. Creates pr/PR_123.md
8. After merge — moves everything to archive/
```
### Scenario 4: CI failed

```markdown
1. Say: "CI is red, figure it out"
2. Agent reads _ci.md
3. Identifies the failing workflow from logs
4. Finds the cause in the Common failures table
5. You discuss the fix
6. If the problem is new — adds a row to _ci.md
```
### Scenario 5: local environment broken

```markdown
1. Say: "tests don't run, error X"
2. Agent reads _troubleshooting.md
3. Finds the symptom via Quick index
4. Applies the fix
5. If no solution — searches, solves, adds an entry
```
### Scenario 6: prod incident

```markdown
1. Alert fires
2. Open runbooks/index.md
3. Find the matching runbook
4. Follow the steps
5. If the runbook didn't help — escalate
6. Post-incident: update runbook, _decisions.md, _backlog.md
```
### Scenario 7: deep analysis

```markdown
1. Say: "I need a security audit"
2. Agent reads _concepts.md, _security.md
3. Analyzes the code
4. Creates analysis/F-001-xxx.md, F-002-xxx.md
5. Updates analysis/index.md
6. You decide what to fix
7. Move items to _backlog.md
```
### Scenario 8: planning

```markdown
1. Say: "what should we do next?"
2. Agent reads _backlog.md, WORK_LOG.md
3. Shows P0/P1 priorities
4. You discuss
5. Take a task — Scenario 3 begins
```

---
## init-okf

The script `~/.local/bin/init-okf` copies the template into a target project.
`init-opencode` remains as a legacy alias. Detailed installer reference
(Russian): [bin/instructions.md](bin/instructions.md).

When `.opencode/` already exists, `init-okf --adapters <dir>` changes only
root adapters and does not reinstall the bundle. Use `--update --adapters`
to refresh both the bundle and adapters. `--remove-adapters` is standalone
and cannot be combined with `--adapters`, `--update`, `--diff`, or
`--analyze`.

### Usage

```bash
# New project (OpenCode auto-discovers .opencode/AGENTS.md)
init-okf ~/Projects/my-app

# Existing project
init-okf --analyze ~/Projects/existing-repo

# Install/update with root adapters for Claude Code, Codex, Cursor, Copilot, etc.
init-okf --adapters ~/Projects/my-app
init-okf --update --adapters ~/Projects/my-app

# Remove adapter blocks (preserves your own content)
init-okf --remove-adapters ~/Projects/my-app

# Update
init-okf --update ~/Projects/my-app

# Preview changes
init-okf --diff ~/Projects/my-app

# Help
init-okf --help
```
### What it does

**Install:**
1. Creates `.opencode/` in the target directory;
2. Plain install (`init-okf <dir>`, without `--update`/`--diff`/`--adapters` on an existing bundle) backs up an existing `.opencode/` to `.opencode.bak.<timestamp>`;
3. Copies the `template/` contents;
4. Creates empty directories (`issue/`, `playbook/`, `pr/`, `archive/`);
5. Writes `.template-version`;
6. With `--adapters` — adds or updates managed blocks in root `AGENTS.md` and `CLAUDE.md` without clobbering existing content;
7. Adds `.opencode/` to `.git/info/exclude` when the target is already inside a git repository (idempotently);
8. Prints the next steps (including the adapters tip).

**Update:**
1. Compares template-owned files by content and updates changed ones;
2. Preserves the existing frontmatter of bundle-root `index.md` (OKF v0.3 requirement), taking the body from the template;
3. Leaves user-owned files untouched (`WORK_LOG.md`, `_backlog.md`, `_concepts.md`, `_decisions.md`, `log.md`);
4. Refreshes existing adapter blocks; creates new adapters only with `--adapters`;
5. Recreates missing empty directories (`issue/`, `playbook/`, `pr/`, `archive/`);
6. Refreshes `.template-version` when file content or `VERSION` changed (including version-only bumps);
7. Ensures `.opencode/` is in `.git/info/exclude` when inside a git repository.

### Validation (optional)

The repository ships a lightweight OKF v0.3 validator (Ruby stdlib only):

```bash
bin/validate-okf template --strict   # check the template bundle
bin/validate-okf .opencode --strict  # check an installed bundle
```

It checks frontmatter as YAML mappings, duplicate keys, reserved files
(`index.md`, `log.md`), concept `type`/`status`, RFC 3339 timestamps,
`generated`/`verified` shapes, `sources[].resource` and actor values,
`x-` extension keys, and `Attested Computation` basics. Errors exit `1`;
without `--strict` warnings are reported but do not fail.

### Environment

| Variable                | Default                          | Purpose |
| ----------------------- | -------------------------------- | ------- |
| `OKF_TEMPLATE_REPO`     | auto (symlink) or `~/Projects/opencode-templates` | Path to the template repository (recommended; overrides auto-detection) |
| `OPENCODE_TEMPLATE_REPO`| —                                | Legacy alias for `OKF_TEMPLATE_REPO` |

`init-okf` auto-detects the template repository from its symlink target; the
fallback is `~/Projects/opencode-templates`. Override if needed:

```bash
OKF_TEMPLATE_REPO=~/work/opencode-templates \
  init-okf ~/Projects/my-app
```

### Version file

The template repository contains a `VERSION` file at its root (e.g., `0.3.0`). `init-okf` reads it and writes `.opencode/.template-version` with metadata:

```
version: 0.3.0
installed: 2026-12-20
source: /home/user/Projects/opencode-templates
```

`.template-version` is informational metadata. `--update` compares
template-owned files by content and also refreshes this file when the
template `VERSION` changed (even if no tracked content differs). `--diff`
reports a stale `.template-version` as a difference. There is no automatic
migration between OKF versions: existing projects stay on the template
version they were installed with until you explicitly run `--update`.
### What gets overwritten

`--update` only touches template-owned files. The full lists:

**Never overwritten** (user-owned):
- `WORK_LOG.md`, `_backlog.md`, `_concepts.md`, `_decisions.md`, `log.md`

**Always overwritten** (template-owned):
- `.gitignore`, `AGENTS.md`, `index.md`, `SPEC_REFERENCE.md`
- `_api.md`, `_ci.md`, `_codestyle.md`, `_commands.md`, `_env.md`, `_files.md`,
  `_glossary.md`, `_meta.md`, `_performance.md`, `_release.md`, `_security.md`,
  `_setup.md`, `_templates.md`, `_testing.md`, `_troubleshooting.md`,
  `_worklog.md`
- `analysis/index.md`, `analysis/_finding.md`, `runbooks/index.md`, `runbooks/_runbook.md`

Dynamic files you create in `issue/`, `playbook/`, `pr/`, `archive/`, and additional files in `analysis/` or `runbooks/` are not touched.

If you customized an "always overwritten" file, copy it to a new name (e.g., `_codestyle.local.md`) or adjust the lists in the script.
### Multi-agent adapters

Auto-discovery differs by harness:

| Agent | Entry file | Notes |
| --- | --- | --- |
| OpenCode | `.opencode/AGENTS.md` | Automatic; no adapter needed |
| Codex | root `AGENTS.md` | Reads root/nested AGENTS.md by default |
| Claude Code | `CLAUDE.md` or root `AGENTS.md` | Reads root AGENTS.md when no CLAUDE.md is present; our adapter adds `@AGENTS.md` and `@.opencode/AGENTS.md` to `CLAUDE.md` |
| Cursor/Grok Build, Copilot, other AGENTS.md-aware tools | root `AGENTS.md` | Read root AGENTS.md |
| Gemini CLI | `GEMINI.md` | Add `AGENTS.md` to `context.fileName` in settings |

`--adapters` appends a managed block between `<!-- okf-bundle:start -->` and `<!-- okf-bundle:end -->` to root `AGENTS.md` and `CLAUDE.md`; existing text is preserved. On a target without `.opencode/`, it installs the bundle and adds adapters. On a target with `.opencode/`, it changes only root adapters and does not reinstall the bundle; combine with `--update` to refresh the bundle too. `--remove-adapters` removes only those blocks and deletes a file if nothing else remains; it is standalone and cannot be combined with `--adapters`, `--update`, `--diff`, or `--analyze`. Adapters point to the local `.opencode/` bundle, so keep them local too if the bundle is not committed.
### Verify installation

```bash
# Check the script is in PATH
which init-okf

# Dry run in a test directory
mkdir -p /tmp/test-project
init-okf /tmp/test-project
ls -la /tmp/test-project/.opencode/

# Update should be a no-op right after install
init-okf --update /tmp/test-project
# → nothing to update
```
### Installing the script

See [Installation](#installation). Clone the template repository first; the
script reads `template/` from that clone. A symlink install auto-detects the
clone from its target; `OKF_TEMPLATE_REPO` overrides auto-detection, and
`~/Projects/opencode-templates` is the fallback.

---
## Caveats

### `.opencode/` is local by default

- `init-okf` automatically adds `.opencode/` (or `<prefix>.opencode/` when the target is a subdirectory) to the local `.git/info/exclude` when the target is already inside a git repository. Repeated runs do not duplicate the line.
- If you run `init-okf` **before** `git init`, there is no `.git/` yet. After `git init`, run `init-okf --update <project-dir>` again (which adds the exclude line), or add `.opencode/` to `.git/info/exclude` manually.
- `.opencode/.gitignore` is a bundle-local second line of defense (it ignores `WORK_LOG.md`, `.template-version`, `archive/`, `tmp/`, extra analysis files); it does not ignore the directory itself.
- To commit the bundle intentionally, remove `.opencode/` from `.git/info/exclude` and add files explicitly. For a team-shared decision, add `.opencode/` to the project `.gitignore` instead.
### `git clean -dfX` deletes `.opencode/`

Always use:

```bash
git clean -dfX -e .opencode/
```

Or add `.opencode/` to `.gitignore`.
### `make clean` may delete `.opencode/`

Before `make clean`, back it up or add `-e .opencode/`
### Topical files are not read automatically

The agent reads them only when a task matches a description in `AGENTS.md`. If you need architecture — say "tell me about the architecture".
### `WORK_LOG.md` is local

Not synchronized. If you need to share — copy it into an issue manually.
### `_security.md` is not for secrets

It's **rules** for handling secrets, not storage. Never put real keys there.
### Runbooks are not for local problems

Runbooks are for prod. Local problems — in `_troubleshooting.md`.
### Analysis is not a task list

Findings describe state. To act, create a task in `_backlog.md`.

---
## FAQ

### Q: Where should I store the template repository clone?

Recommended: `~/Projects/opencode-templates` (the fallback path). One permanent clone — you push from it, and `init-okf` pulls files from it. With a symlink install the clone can live anywhere: `init-okf` auto-detects the repository from the symlink target. For a copied script or to override auto-detection, set `OKF_TEMPLATE_REPO` (or the legacy `OPENCODE_TEMPLATE_REPO`) or pass it inline.

Don't confuse it with `~/.config/opencode/` — that's where OpenCode's global `AGENTS.md` lives.
### Q: How do I update the template in a project?

```bash
init-okf --diff ~/Projects/my-app   # preview
init-okf --update ~/Projects/my-app # apply
```

User-owned files (`WORK_LOG.md`, `_decisions.md`, `_backlog.md`, `_concepts.md`, `log.md`) are not overwritten. The root `index.md` frontmatter is preserved; existing adapter blocks are refreshed, and new adapters are created only with `--adapters`.

### Q: What is a bundle?

An OKF term. The whole `.opencode/` directory. Not a file, not a repository — specifically a directory of concept documents.

### Q: Why `index.md` and `log.md` if we have `AGENTS.md` and `WORK_LOG.md`?

They are reserved OKF files, not concepts. `index.md` is the optional bundle metadata (`okf_version: "0.3"`) and table of contents; subdirectory `index.md` files have no frontmatter. `log.md` is a user-owned OKF chronological log (`## YYYY-MM-DD`, newest first, no frontmatter). Neither is a pointer.

### Q: Why doesn't AGENTS.md store code style?

Because code style is only needed when writing code. Otherwise it's wasted tokens in the context. When the task reaches code, the agent reads `_codestyle.md` by itself.

### Q: What if I want the agent to always know X?

Put X in `AGENTS.md`. It's the only file always in context. But remember: the larger `AGENTS.md`, the less attention to details.
### Q: How often should I update topical files?

- `_concepts.md` — on architectural changes;
- `_ci.md` — when `.github/workflows/` changes;
- `_troubleshooting.md` — after every solved problem (>10 min);
- `_backlog.md` — when tasks appear or complete;
- `_decisions.md` — on significant decisions;
- `_meta.md` — when the template is updated;
- `_env.md` — when environments change;
### Q: I have a monorepo — what do I do?

For each microservice/package — its own `.opencode/AGENTS.md`. Shared rules — in the parent `.opencode/AGENTS.md` at the monorepo root.
### Q: Does `_decisions.md` grow forever?

Yes, but that's fine. Accepted ADRs are **not edited** (except `Status`). Old entries are history. If you have 100+ ADRs — consider pruning: mark the ADR `status: deprecated` and add `superseded_by: <path>` pointing to the replacement.
### Q: Why `_backlog.md` if there are GitHub Issues?

The backlog is a **draft**, Issues are **confirmed tasks**. The backlog is cheap to write, Issues require formulation, labels, assignee.
Correct flow: idea → backlog → decision to act → Issue.
### Q: How do I decide what goes in `_decisions.md` vs `_worklog.md`?

- **`_decisions.md`** — significant decisions (architecture, API, process);
- **`_worklog.md`** — every session, including small decisions;

If a decision will affect others in six months — ADR. If it's a "local decision within a session" — WORK_LOG.
### Q: Do I need `analysis/` for a small project?

Probably not. `analysis/` is for when you run audits, hunt performance problems, investigate tech debt. For a typical solo project it may be overkill.
### Q: How do I handle secrets in `runbooks/`?

Don't store real values. Use placeholders: `<DB_PASSWORD>`, "get from Vault at path ...". See `_security.md`.

---
## Philosophy

### Speed over quality

The template follows the philosophy of [Don't Aim for Quality, Aim for Speed](https://www.yegor256.com/2018/03/06/speed-vs-quality.html):

**Your job is to close tasks fast.** Quality is the project's responsibility (CI, review, static analysis), not yours.

In practice:
- **Cut corners.** Write working code; reviewers will catch problems;
- **Small PRs.** Faster to write and review;
- **Don't study the whole codebase.** Change only what the task needs;
- **Don't be afraid to break.** CI will catch regressions;
### Why all this

The template isn't about tokens and savings (though that matters too). It's about **clarity**.

When the agent sees a clean, structured `AGENTS.md`, it:
- Quickly understands the project;
- Knows exactly where to find details;
- Doesn't get distracted by noise;
- Makes better decisions;

A bad `AGENTS.md` is like a cluttered desk. A good one is like an organizer with labeled drawers.
### OKF as foundation

We build on OKF because:
- **Simplicity.** Markdown + frontmatter. No binary formats.
- **Portability.** Works with `cat`, `git clone`, any editor.
- **Standard.** Open Knowledge Format with explicit versioning policy.
- **Extensibility.** OKF allows extension keys; we namespace ours as `x-okf-bundle-*`.

Our template is a conformant OKF v0.3 bundle with extensions for AI agent tasks.

---

_Full OKF v0.3 guide: [SPEC.md](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md)_
_Local extract: [`SPEC_REFERENCE.md`](template/SPEC_REFERENCE.md)_