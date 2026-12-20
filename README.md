# OKF Project Template

A local OKF v0.3 knowledge bundle for AI coding agents — works with
[OpenCode](https://opencode.ai), Claude Code, Codex, Cursor, Copilot, and
other AGENTS.md-aware tools. Lazy-loaded markdown files, local-only by
default (auto-added to `.git/info/exclude` when the project is already a git
repository).

## What's inside

- **`AGENTS.md`** — entry point, minimal project context + workflow
- **`_*.md`** — topical reference files (architecture, setup, CI, codestyle,
  security, testing, API, performance, release, and more) — loaded on demand
- **Dynamic directories** — `issue/`, `playbook/`, `pr/`, `analysis/`,
  `runbooks/`, `archive/`
- **OKF v0.3** — YAML 1.2 frontmatter with `type`, `generated`, `verified`,
  `status`, `stale_after`, `sources`, and `x-okf-bundle-*` extensions

Result: instead of one 500-line `AGENTS.md`, you get a focused core plus
topical files the agent reads only when needed.

## Installation

Clone the template repository and link the installer:

```bash
git clone https://github.com/VasilevNStas/opencode-templates ~/Projects/opencode-templates
mkdir -p ~/.local/bin
ln -s ~/Projects/opencode-templates/bin/init-okf ~/.local/bin/init-okf
chmod +x ~/.local/bin/init-okf
```

Ensure `~/.local/bin` is in `$PATH`. Then verify:

```bash
init-okf --help
```

The legacy name `init-opencode` is kept as an alias, and
`OPENCODE_TEMPLATE_REPO` as a legacy alias for `OKF_TEMPLATE_REPO`. Prefer
`init-okf` and `OKF_TEMPLATE_REPO` in new setups.

If you prefer a copy over a symlink:

```bash
cp ~/Projects/opencode-templates/bin/init-okf ~/.local/bin/
chmod +x ~/.local/bin/init-okf
```

With a symlink, `init-okf` resolves the link and auto-detects the template
repository (the directory containing `template/` and `VERSION`), so the clone
can live anywhere. `OKF_TEMPLATE_REPO` (or legacy `OPENCODE_TEMPLATE_REPO`)
overrides auto-detection; `~/Projects/opencode-templates` is the fallback. A
copied script cannot auto-detect the clone, so set `OKF_TEMPLATE_REPO` if the
template repository is elsewhere.

## Quick start

```bash
# Install into a new project
mkdir -p ~/Projects/my-app
init-okf ~/Projects/my-app

# Install into an existing project
init-okf --analyze ~/Projects/existing-repo

# Add root adapters for Claude Code, Codex, Cursor, Copilot, etc.
# (on an existing bundle only adapters change — no reinstall)
init-okf --adapters ~/Projects/my-app

# Update an existing bundle
init-okf --update ~/Projects/my-app
```

OpenCode discovers `.opencode/AGENTS.md` automatically. For other agents,
`--adapters` adds managed pointer blocks to root `AGENTS.md` and
`CLAUDE.md` without overwriting existing content. On an existing bundle it
changes only adapters; use `--update --adapters` to refresh the bundle too.
Remove adapters (standalone flag) with:

```bash
init-okf --remove-adapters ~/Projects/my-app
```

Then open your coding agent in the project and say:

> "Analyze the repository and fill in the template"

## Documentation

| Language | File                         |
| -------- | ---------------------------- |
| English  | [README_en.md](README_en.md) |
| Русский  | [README_ru.md](README_ru.md) |

Full guides cover: bundle structure, OKF v0.3 conformance, `type` dictionary,
workflow scenarios, multi-agent adapters, FAQ, and the philosophy behind the
template. Detailed installer instructions are in
[bin/instructions.md](bin/instructions.md). An optional OKF v0.3 validator is
included:

```bash
bin/validate-okf template --strict   # validate the template bundle
bin/validate-okf .opencode --strict  # validate an installed bundle
```

The Russian textbook starts at
[guide_ru_part_I.md](textbook_ru/guide_ru_part_I.md) (English outline:
[textbook_en/guide_en.md](textbook_en/guide_en.md)).

## Structure

```
opencode-templates/
├── README.md              ← this file (summary)
├── README_en.md           ← full guide (EN)
├── README_ru.md           ← full guide (RU)
├── bin/
│   ├── init-okf           ← installer script (canonical)
│   ├── init-opencode      ← legacy alias
│   ├── instructions.md    ← detailed installer guide
│   └── validate-okf       ← optional OKF v0.3 validator (Ruby stdlib)
└── template/              ← what gets copied into projects
    ├── .gitignore         ← bundle-local ignore rules
    ├── AGENTS.md          ← entry point, project context + workflow
    ├── SPEC_REFERENCE.md  ← OKF v0.3 spec extract
    ├── index.md           ← bundle metadata + table of contents (root frontmatter has okf_version)
    ├── log.md             ← OKF chronological log (user-owned; no frontmatter)
    ├── WORK_LOG.md        ← chronological work sessions (local only)
    ├── _concepts.md       ← architecture, patterns, data flow
    ├── _setup.md          ← get the project running locally
    ├── _env.md            ← deployment environments map
    ├── _codestyle.md      ← linting, conventions, SPDX headers
    ├── _commands.md       ← build/test/run command reference
    ├── _files.md          ← key files navigation guide
    ├── _glossary.md       ← domain-specific terms
    ├── _security.md       ← secrets handling, vulnerability reporting (with sources)
    ├── _troubleshooting.md← local (non-CI) problem diagnostics
    ├── _decisions.md      ← ADR log for significant choices
    ├── _backlog.md        ← future work, tech debt, ideas
    ├── _worklog.md        ← work log entry format rules
    ├── _templates.md      ← issue/pr/playbook templates (OKF v0.3)
    ├── _ci.md             ← CI workflows and failure patterns
    ├── _meta.md           ← bundle organization and template version
    ├── _testing.md        ← testing strategy, fixtures, mocking (with sources)
    ├── _api.md            ← endpoints, auth, CLI commands, versioning
    ├── _release.md        ← versioning, changelog, rollback procedures
    ├── _performance.md    ← profiling, benchmarks, SLA/SLO targets (with sources)
    ├── analysis/
    │   ├── index.md       ← analysis findings index (no frontmatter)
    │   └── _finding.md    ← individual finding template
    └── runbooks/
        ├── index.md       ← incident response index (no frontmatter)
        └── _runbook.md    ← single runbook template
```

Subdirectories contain dynamic artifacts: `issue/`, `playbook/`, `pr/`,
`archive/` — generated during issue resolution.

## Key principles

- **Lazy loading** `AGENTS.md` is a table of contents, not an encyclopedia — the agent reads topical files only when needed
- **Local by default** `init-okf` auto-adds `.opencode/` to `.git/info/exclude` when run inside a git repository; commit intentionally only after removing that line
- **OKF v0.3 conformant** YAML 1.2 frontmatter, RFC 3339 timestamps, current `verified` events, `x-okf-bundle-*` extensions, and reserved files (`index.md`, `log.md`) following the v0.3 rules
- **Multi-agent** OpenCode auto-discovers `.opencode/AGENTS.md`; optional root adapters cover Claude Code, Codex, Cursor, Copilot, and other AGENTS.md-aware agents
- **Readable by everyone** If you can `cat` a file, you can read OKF; if you can `git clone`, you can distribute it
- **No tooling required** No build step, no central registry, consumers may add validators but they're optional

## License

MIT. See [LICENSE](LICENSE).
