---
type: book
title: "Knowledge Bundles for AI Agents, part V"
description: "A practical guide to OKF and agent-ready codebases"
generated:
  by: human:author
  at: 2026-09-23T00:00:00Z
tags: [okf, agents, opencode, guide]
---

# Part V — Appendices

_[Part I](../textbook_ru/guide_ru_part_I.md), [Part II](../textbook_ru/guide_ru_part_II.md), [Part III](../textbook_ru/guide_ru_part_III.md), [Part IV](../textbook_ru/guide_ru_part_IV.md) — это основное содержание. Appendices — справочники. Их можно читать выборочно, использовать как reference. Не обязательно читать подряд._

_Четыре приложения: словарь типов, полная структура bundle, выдержка из OKF, FAQ._

## Appendix A. Type dictionary

### A.1 Что такое `type`

**`type`** — обязательное поле frontmatter **concept document** (`.md` с
frontmatter). Строка, идентифицирующая **вид концепта**.

```yaml
---
type: architecture
title: "..."
---
```

`.md` без frontmatter или `type` — не concept; reserved-файлы `index.md` и
`log.md` — не concept и не имеют `type`. Агент по `type` понимает, **что за
файл** перед ним, не читая тело.

### A.2 Правила именования

**Используйте:**

- **Существительные.** `architecture`, `finding`, `playbook`; не глаголы
- **Единственное число.** `runbook`, не `runbooks`
- **Нижний регистр.** `project-context`, не `ProjectContext`
- **Дефисы для составных.** `spec-reference`, `project-summary`
- **Короткие имена.** Одно слово где возможно

**Не используйте:**

- Глаголы: `log-decision` — плохо
- Общие слова: `file`, `doc`, `thing`
- Сокращения без причины: `pdca`, `okr` — если они не общеприняты
- Версии: `architecture-v2` — не надо
- Множественное число: `findings` — используйте `finding`

### A.3 Полный словарь

26 типов. Reserved-файлы `index.md` и `log.md` в словарь не входят.

#### Core

| `type`            | File                                                 | Purpose                       |
| ----------------- | ---------------------------------------------------- | ----------------------------- |
| `project-context` | [`AGENTS.md`](../template/AGENTS.md)                 | Точка входа, контекст проекта |
| `meta`            | [`_meta.md`](../template/_meta.md)                   | Метаданные bundle             |
| `spec-reference`  | [`SPEC_REFERENCE.md`](../template/SPEC_REFERENCE.md) | Выдержка из OKF v0.3          |

#### Onboarding

| `type`         | File                                       | Purpose          |
| -------------- | ------------------------------------------ | ---------------- |
| `setup`        | [`_setup.md`](../template/_setup.md)       | Локальный запуск |
| `architecture` | [`_concepts.md`](../template/_concepts.md) | Архитектура      |
| `glossary`     | [`_glossary.md`](../template/_glossary.md) | Доменные термины |

#### Daily work

| `type`         | File                                                                               | Purpose          |
| -------------- | ---------------------------------------------------------------------------------- | ---------------- |
| `templates`    | [`_templates.md`](../template/_templates.md)                                       | Шаблоны issue/PR |
| `worklog`      | [`_worklog.md`](../template/_worklog.md), [`WORK_LOG.md`](../template/WORK_LOG.md) | Сессии           |
| `backlog`      | [`_backlog.md`](../template/_backlog.md)                                           | Будущие задачи   |
| `decision-log` | [`_decisions.md`](../template/_decisions.md)                                       | ADR              |
| `codestyle`    | [`_codestyle.md`](../template/_codestyle.md)                                       | Стиль            |
| `commands`     | [`_commands.md`](../template/_commands.md)                                         | Команды          |
| `testing`      | [`_testing.md`](../template/_testing.md)                                           | Стратегия тестов |

#### Diagnostics

| `type`            | File                                                     | Purpose              |
| ----------------- | -------------------------------------------------------- | -------------------- |
| `ci`              | [`_ci.md`](../template/_ci.md)                           | CI workflows         |
| `troubleshooting` | [`_troubleshooting.md`](../template/_troubleshooting.md) | Локальные проблемы   |
| `runbook`         | `runbooks/*.md`                                          | Процедуры инцидентов |

#### Navigation & safety

| `type`        | File                                             | Purpose              |
| ------------- | ------------------------------------------------ | -------------------- |
| `files`       | [`_files.md`](../template/_files.md)             | Карта файлов         |
| `env`         | [`_env.md`](../template/_env.md)                 | Карта окружений      |
| `security`    | [`_security.md`](../template/_security.md)       | Правила безопасности |
| `api`         | [`_api.md`](../template/_api.md)                 | Публичный API        |
| `release`     | [`_release.md`](../template/_release.md)         | Релизы и откат       |
| `performance` | [`_performance.md`](../template/_performance.md) | Производительность   |
| `finding`     | `analysis/F-*.md`                                | Конкретный finding   |

#### Issue lifecycle

| `type`            | File                           | Purpose           |
| ----------------- | ------------------------------ | ----------------- |
| `project-summary` | `issue/PROJECT_SUMMARY_<N>.md` | Фиксация issue    |
| `playbook`        | `playbook/PLAYBOOK_<N>.md`     | Стратегия решения |
| `pr`              | `pr/PR_<N>.md`                 | Описание PR       |

### A.4 Краткий разбор типов

- **`project-context`** — главный файл проекта (`AGENTS.md`): Overview, Key
  components, Issue workflow, Reference files; не про сам bundle.
- **`meta`** — про bundle (`_meta.md`): структура, версия, расширения,
  правила обновления; не про проект.
- **`spec-reference`** — выдержка из OKF v0.3 (`SPEC_REFERENCE.md`); не про
  конкретный bundle.
- **`setup`** — первый запуск проекта (`_setup.md`); не путать с `env`
  (удалённые окружения) и `commands`.
- **`architecture`** — как устроен проект (`_concepts.md`); не путать с
  `decision-log` («почему так») и `files`.
- **`glossary`** — доменные термины, аббревиатуры, синонимы (`_glossary.md`).
- **`templates`** — формы PROJECT_SUMMARY/PLAYBOOK/PR (`_templates.md`);
  динамические артефакты имеют типы `project-summary`/`playbook`/`pr`.
- **`worklog`** — шаблон и правила (`_worklog.md`) плюс локальные записи
  сессий (`WORK_LOG.md`); не путать с `decision-log` и `log` (OKF-лог bundle).
- **`backlog`** — inbox будущих задач (`_backlog.md`), черновик, не GitHub
  Issues и не roadmap.
- **`decision-log`** — ADR-журнал (`_decisions.md`); старые ADR не
  редактируются (кроме `status`/`superseded_by`).
- **`codestyle`** — стиль кода, lint, конвенции (`_codestyle.md`).
- **`commands`** — шпаргалка команд (`_commands.md`).
- **`testing`** — стратегия тестирования, фикстуры, моки (`_testing.md`).
- **`ci`** — диагностика CI-провалов (`_ci.md`).
- **`troubleshooting`** — локальные проблемы (`_troubleshooting.md`).
- **`runbook`** — процедура реагирования на инцидент (`runbooks/<scenario>.md`);
  не путать с `troubleshooting` (локально) и `postmortem` (разбор).
- **`files`** — карта ключевых файлов (`_files.md`).
- **`env`** — карта окружений dev/staging/prod (`_env.md`).
- **`security`** — правила работы с секретами (`_security.md`), не хранилище.
- **`api`** — публичный API (`_api.md`).
- **`release`** — версионирование, публикация, откат (`_release.md`).
- **`performance`** — бенчмарки, профилирование, SLO (`_performance.md`).
- **`finding`** — одна находка анализа (`analysis/F-XXX-*.md`); состояние, не
  задача; `status` — OKF lifecycle, рабочий этап — `x-okf-bundle-state`.
- **`project-summary`** — фиксация issue (`issue/PROJECT_SUMMARY_<N>.md`).
- **`playbook`** — стратегия решения issue (`playbook/PLAYBOOK_<N>.md`).
- **`pr`** — описание pull request (`pr/PR_<N>.md`).

### A.5 Когда добавлять новый тип

**Триггеры:**

1. **Новый файл** в bundle, которому не подходит существующий тип
2. **Новая категория** знаний (например, `postmortem`)
3. **Новая директория** со своими артефактами

**НЕ добавляйте, если:**

- Есть близкий тип. `summary` vs `project-summary` — используйте существующий
- Это разовый файл. Не плодите типы ради одного
- Можно обойтись существующим. `postmortem` vs `finding` — если post-mortem'ов мало

### A.6 Процесс добавления нового типа

**Шаг 1: выбрать имя** (существительное, единственное число, нижний регистр,
дефисы для составных).
**Шаг 2: использовать в frontmatter.**
**Шаг 3: обновить словарь** в README.
**Шаг 4: обновить `_meta.md`** — в таблице `OKF base + extensions`.
**Шаг 5: обновить `VERSION`.** Minor bump.
**Шаг 6: обновить `AGENTS.md`** — если новый файл добавляется в reference files.
**Шаг 7: обновить `bin/init-okf`** — если новый файл.

### A.7 Примеры возможных новых типов

**`deploy`** — для `_deploy.md`. Процесс деплоя.
**`monitoring`** — для `_monitoring.md`. Метрики, алерты.
**`compliance`** — для `_compliance.md`. GDPR, SOC2.
**`postmortem`** — для `incidents/<date>.md`. Разбор инцидента.
**`experiment`** — для `experiments/<name>.md`. A/B-тест.
**`research`** — для `research/<topic>.md`. Исследование.
**`report`** — для `analysis/<audit>.md`. Большой отчёт анализа.

### A.8 Толерантность к неизвестным типам

**OKF требует:** потребители **не должны** отвергать bundle из-за неизвестных
`type` или отсутствующих опциональных полей.

Это значит:

- Если чужой агент увидит `type: my-custom`, он не должен падать
- Он обработает как «неизвестный тип» — прочитает как обычный markdown

**На практике:** большинство агентов толерантны. Но:

- Используйте **осмысленные** имена
- Документируйте типы в `_meta.md`
- Не полагайтесь на специфичные типы для критичной логики

### A.9 Что дальше

В следующем приложении — **Full bundle structure**. Полная карта файлов и
директорий с описанием каждого.

## Appendix B. Full bundle structure

### B.1 Назначение приложения

Это **справочник по структуре**. Полная карта `.opencode/`: что где лежит, для чего, какие размеры.
Используйте как reference. Не для чтения подряд.

### B.2 Полное дерево

```text
.opencode/
│
├── .gitignore                    ← защита от коммита
├── .template-version             ← версия шаблона (machine-readable)
│
├── index.md                      ← OKF metadata bundle + оглавление
├── log.md                        ← OKF лог (user-owned, без frontmatter)
├── AGENTS.md                     ← главный файл
├── SPEC_REFERENCE.md             ← выдержка из OKF v0.3
├── _meta.md                      ← мета о bundle
│
├── _concepts.md                  ← архитектура
├── _setup.md                     ← локальный запуск
├── _env.md                       ← карта окружений
├── _codestyle.md                 ← стиль
├── _commands.md                  ← шпаргалка команд
├── _files.md                     ← карта файлов
├── _glossary.md                  ← доменные термины
├── _security.md                  ← работа с секретами
├── _troubleshooting.md           ← локальные проблемы
├── _decisions.md                 ← ADR-журнал
├── _backlog.md                   ← будущие задачи
├── _worklog.md                   ← шаблон WORK_LOG
├── _templates.md                 ← шаблоны issue/PR
├── _ci.md                        ← CI-workflow
│
├── WORK_LOG.md                   ← создаётся при первой сессии
│
├── issue/                        ← активные PROJECT_SUMMARY
├── playbook/                     ← активные PLAYBOOK
├── pr/                           ← черновики PR-описаний
│
├── analysis/                     ← находки анализа
│   ├── index.md
│   ├── _finding.md
│   └── F-XXX-*.md
│
├── runbooks/                     ← процедуры инцидентов
│   ├── index.md
│   ├── _runbook.md
│   └── <scenario>.md
│
└── archive/                      ← завершённые issue/playbook/pr
    └── <N>/
        ├── PROJECT_SUMMARY_<N>.md
        ├── PLAYBOOK_<N>.md
        └── PR_<N>.md
```

### B.3 Разбор по директориям

#### `.opencode/` — корень bundle

Всё, что внутри — часть bundle. Всё, что снаружи — не часть
**Локальный.** В `.git/info/exclude`
**Самодостаточный.** Содержит всё нужное для работы

#### `issue/` — активные issue

**Что лежит:** `PROJECT_SUMMARY_<N>.md` для issue в работе
**Сколько:** обычно 1–3. Больше — multitasking, плохо
**Когда создаётся:** Start issue lifecycle
**Когда очищается:** после merge PR → `archive/`
**Не коммитится:** в `.opencode/.gitignore`

#### `playbook/` — активные playbook'и

**Что лежит:** `PLAYBOOK_<N>.md` для issue в работе
**Сколько:** столько же, сколько issue. Или меньше — playbook не обязателен
**Когда создаётся:** Start issue lifecycle (если задача нетривиальная)
**Когда очищается:** после merge PR → `archive/`

#### `pr/` — активные PR

**Что лежит:** `PR_<N>.md` — черновики описаний PR
**Сколько:** столько же, сколько открытых PR
**Когда создаётся:** End issue lifecycle, перед открытием PR
**Когда очищается:** после merge → `archive/`

#### `analysis/` — находки анализа

**Что лежит:**

- `index.md` — сводная таблица
- `_finding.md` — шаблон
- `F-XXX-<name>.md` — конкретные findings

**Сколько:** растёт по мере анализа.
**Особенность:** `index.md` и `_finding.md` — часть bundle, коммитятся. Findings — локальные.

#### `runbooks/` — процедуры инцидентов

**Что лежит:**

- `index.md` — индекс
- `_runbook.md` — шаблон
- `<scenario>.md` — конкретные процедуры

**Сколько:** 5–15 обычно.
**Особенность:** `index.md` и `_runbook.md` — часть bundle, коммитятся. Конкретные runbook'и — обычно локальные, но могут быть публичными.

#### `archive/` — завершённые артефакты

**Что лежит:** `PROJECT_SUMMARY`, `PLAYBOOK`, `PR` для завершённых issue
**Структура:** обычно `<N>/` поддиректория для каждой issue. Или плоско, без поддиректорий — на ваш выбор
**Сколько:** растёт бесконечно. Ревизия раз в год

### B.4 Файлы — сводная таблица

| Файл                  | `type`            | Роль               | Размер  | Коммитится |
| --------------------- | ----------------- | ------------------ | ------- | ---------- |
| `AGENTS.md`           | `project-context` | Точка входа        | 60–90   | Да         |
| `index.md`            | — (reserved)      | OKF metadata + TOC | 45      | Да         |
| `log.md`              | — (reserved)      | OKF-лог            | 10      | Да         |
| `SPEC_REFERENCE.md`   | `spec-reference`  | Выдержка OKF v0.3  | 300     | Да         |
| `_api.md`             | `api`             | Публичный API      | 30–50   | Да         |
| `_testing.md`         | `testing`         | Тестирование       | 40–60   | Да         |
| `_release.md`         | `release`         | Релизы             | 40–60   | Да         |
| `_performance.md`     | `performance`     | Производительность | 40–60   | Да         |
| `_meta.md`            | `meta`            | Мета bundle        | 60–70   | Да         |
| `_concepts.md`        | `architecture`    | Архитектура        | 60–100  | Да         |
| `_setup.md`           | `setup`           | Локальный запуск   | 60      | Да         |
| `_env.md`             | `env`             | Окружения          | 60–80   | Да         |
| `_codestyle.md`       | `codestyle`       | Стиль              | 40–50   | Да         |
| `_commands.md`        | `commands`        | Команды            | 35–45   | Да         |
| `_files.md`           | `files`           | Карта файлов       | 40–60   | Да         |
| `_glossary.md`        | `glossary`        | Термины            | 20–60   | Да         |
| `_security.md`        | `security`        | Секреты            | 60      | Да         |
| `_troubleshooting.md` | `troubleshooting` | Локальные проблемы | 60–100  | Да         |
| `_decisions.md`       | `decision-log`    | ADR                | растёт  | Да         |
| `_backlog.md`         | `backlog`         | Будущие задачи     | 60–100  | Да         |
| `_worklog.md`         | `worklog`         | Шаблон WORK_LOG    | 60–80   | Да         |
| `_templates.md`       | `templates`       | Шаблоны            | 100–130 | Да         |
| `_ci.md`              | `ci`              | CI                 | 60–80   | Да         |
| `WORK_LOG.md`         | `worklog`         | Сессии             | растёт  | Нет        |
| `.gitignore`          | —                 | Защита             | 20      | Да         |
| `.template-version`   | —                 | Версия             | 3       | Нет        |

### B.5 Динамические артефакты — сводная таблица

| Файл                           | `type`            | Роль                            | Где       | Коммитится |
| ------------------------------ | ----------------- | ------------------------------- | --------- | ---------- |
| `issue/PROJECT_SUMMARY_<N>.md` | `project-summary` | Issue snapshot                  | issue/    | Нет        |
| `playbook/PLAYBOOK_<N>.md`     | `playbook`        | Strategy                        | playbook/ | Нет        |
| `pr/PR_<N>.md`                 | `pr`              | PR description                  | pr/       | Нет        |
| `analysis/index.md`            | — (reserved)      | Findings index (no frontmatter) | analysis/ | Да         |
| `analysis/_finding.md`         | `finding`         | Finding template                | analysis/ | Да         |
| `analysis/F-XXX-*.md`          | `finding`         | Specific finding                | analysis/ | Нет        |
| `runbooks/index.md`            | — (reserved)      | Runbooks index (no frontmatter) | runbooks/ | Да         |
| `runbooks/_runbook.md`         | `runbook`         | Runbook template                | runbooks/ | Да         |
| `runbooks/<scenario>.md`       | `runbook`         | Specific runbook                | runbooks/ | Зависит    |
| `archive/<N>/*.md`             | varies            | Archived artifacts              | archive/  | Нет        |

### B.6 Жизненный цикл файлов

#### Создаётся один раз

- `AGENTS.md`
- `index.md`, `log.md`
- `SPEC_REFERENCE.md`
- `_meta.md`
- `_setup.md`, `_concepts.md`, `_glossary.md`
- `_codestyle.md`, `_commands.md`, `_files.md`
- `_env.md`, `_security.md`
- `_troubleshooting.md`, `_ci.md`
- `_worklog.md`, `_templates.md`
- `.gitignore`, `.template-version`
- `analysis/index.md`, `analysis/_finding.md`
- `runbooks/index.md`, `runbooks/_runbook.md`

#### Создаётся при первой сессии

- `WORK_LOG.md`

#### Растёт постоянно

- `WORK_LOG.md` — после каждой сессии
- `_troubleshooting.md` — после каждой проблемы (>10 мин)
- `_ci.md` — после каждой новой CI-ошибки
- `_backlog.md` — при появлении/завершении задач
- `_decisions.md` — при значимых решениях

#### Создаётся на issue

- `issue/PROJECT_SUMMARY_<N>.md` — Start
- `playbook/PLAYBOOK_<N>.md` — Start
- `pr/PR_<N>.md` — End

#### Создаётся при анализе

- `analysis/F-XXX-*.md` — при находке

#### Создаётся при инциденте

- `runbooks/<scenario>.md` — после инцидента (новый runbook)

#### Удаляется / архивируется

- `issue/*` — после merge → `archive/`
- `playbook/*` — после merge → `archive/`
- `pr/*` — после merge → `archive/`
- `analysis/F-XXX-*.md` — после fix → статус `addressed`, может остаться

### B.7 Что коммитится, что нет

#### Коммитится (шаблонные)

Все статические файлы + `analysis/index.md` + `analysis/_finding.md` + `runbooks/index.md` + `runbooks/_runbook.md`.
**Почему:** это часть bundle-шаблона. Если bundle в git (редкий случай) — они нужны.

#### Не коммитится (пользовательские)

- `WORK_LOG.md` — личная память
- `.template-version` — машинный маркер
- `issue/*` — динамические
- `playbook/*` — динамические
- `pr/*` — динамические
- `archive/*` — динамические
- `analysis/F-XXX-*.md` — конкретные findings
- `runbooks/<scenario>.md` — конкретные runbook'и (по умолчанию)

**Почему:** это ваши данные, уникальные для проекта.
**Тонкость:** `.opencode/` целиком в `.git/info/exclude`. Значит, **ничего** не коммитится по умолчанию. `.gitignore` внутри `.opencode/` — вторая линия обороны.

### B.8 Связи между файлами

```text
                      AGENTS.md
                          │
        ┌─────────────────┼─────────────────┐
        ▼                 ▼                 ▼
   Onboarding        Daily work       Diagnostics
        │                 │                 │
   _setup.md         _templates.md     _ci.md
   _concepts.md      _worklog.md       _troubleshooting.md
   _glossary.md      _backlog.md       runbooks/
                     _decisions.md
                     _codestyle.md
                     _commands.md
                          │
                          ▼
                    Navigation & safety
                          │
                     _files.md
                     _env.md
                     _security.md
                     analysis/
                     _meta.md
                          │
                          ▼
                    Utility
                          │
                     index.md
                     log.md
                     SPEC_REFERENCE.md
                     .gitignore
                     .template-version
```

**Ключевые cross-links:**

- `_setup.md` → `_env.md`, `_security.md`, `_troubleshooting.md`;
- `_codestyle.md` → `_commands.md`, `_concepts.md`;
- `_ci.md` → `_troubleshooting.md`, `runbooks/`;
- `_worklog.md` → `_decisions.md`, `_backlog.md`;
- `_templates.md` → `issue/`, `playbook/`, `pr/`;
- `analysis/` → `_backlog.md`;
- `_decisions.md` → `_backlog.md`;
- `_meta.md` → `AGENTS.md`, `SPEC_REFERENCE.md`;

### B.9 Размеры bundle

**Стандартный bundle:**

- ~24 файла в корне;
- 6 директорий;
- ~1500 строк markdown;

**С динамикой (через месяц):**

- - `WORK_LOG.md` (100–300 строк);
- - 2–5 findings;
- - 2–3 ADR;
- - 1–5 backlog items;
- - записи в `_troubleshooting.md`;
- ~2500 строк markdown;

**С динамикой (через год):**

- - `WORK_LOG.md` (1000–3000 строк);
- - 20–50 findings;
- - 10–30 ADR;
- - 20–50 backlog items;
- - архив issues;
- ~8000–15000 строк markdown;

**Bundle растёт, но остаётся читаемым.** Потому что каждый файл — про своё.

### B.10 Чего в bundle НЕТ

**Важно понимать границы.**

- **Нет кода проекта.** Код в `src/`, `lib/`, `app/`
- **Нет публичной документации.** Она в `docs/`, `README.md`
- **Нет `.git`.** Bundle — не репозиторий
- **Нет CI-конфигов.** Они в `.github/`, `.gitlab-ci.yml`
- **Нет секретов.** Только правила
- **Нет секретов в `_security.md`.** Только правила
- **Нет roadmap.** Отдельный документ
- **Нет диаграмм (обычно).** Только ASCII или ссылки на внешние
- **Нет бинарных файлов.** Только markdown
- **Нет PDF / изображений.** Если нужно — ссылки на внешние

### B.11 Bundle vs repository

| Bundle               | Repository           |
| -------------------- | -------------------- |
| `.opencode/`         | Весь git-репозиторий |
| Markdown             | Код + конфиги + docs |
| Локальный            | Распространяется     |
| Не коммитится        | Коммитится           |
| Один на разработчика | Один на проект       |
| Растёт с вами        | Растёт с командой    |

**Bundle — не часть репозитория.** Он **рядом** с ним.

### B.12 Как выглядит bundle в разных проектах

#### Минимальный (для скрипта, гем'а)

```text
.opencode/
├── AGENTS.md
├── _setup.md
├── _codestyle.md
├── _commands.md
├── _files.md
└── index.md, log.md
```

Может быть без директорий, если нет issue-цикла.

#### Стандартный (для web-приложения)

Полная структура, описанная выше.

#### Расширенный (для сложной системы)

```text
.opencode/
├── ... (стандарт)
├── _api.md
├── _release.md
├── _monitoring.md
├── incidents/
│   ├── index.md
│   └── _postmortem.md
└── metrics/
    ├── index.md
    └── _metric.md
```

Больше файлов, если есть специфика.

---

## Appendix C. OKF spec extract

### C.1 Назначение приложения

Это **выдержка из спецификации OKF v0.3** с комментариями о том, **как она
применена в нашем bundle**.

Полный текст: [SPEC.md](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md).
Репозиторий: [open-knowledge-format/open-knowledge-format](https://github.com/open-knowledge-format/open-knowledge-format).
Локальная версия в bundle: `SPEC_REFERENCE.md`. Здесь — расширенное объяснение
для читателя книги.

### C.2 Что такое OKF

**Open Knowledge Format (OKF)** — открытый формат для представления знаний в
виде Markdown-файлов с YAML frontmatter.

> OKF takes the position that knowledge is best represented in commonly
> accessible, established formats that are readable by humans without tooling,
> parseable by agents without bespoke SDKs, diffable in version control, and
> portable across tools, organizations, and time.

**Разбор:**

- **Readable by humans without tooling.** `cat file.md` — и содержимое видно.
- **Parseable by agents without bespoke SDKs.** YAML frontmatter + Markdown body.
- **Diffable in version control.** Видно, какая строка изменилась.
- **Portable.** Открывается в любом редакторе, переносится между системами.

### C.3 Ключевой принцип: минимализм

> No central schema registry, no mandatory tooling. If you can `cat` a file, you
> can read OKF. If you can `git clone`, you can distribute it.

**Три следствия:**

1. **Нет реестра схем.** Типы не регистрируются централизованно.
2. **Нет обязательного tooling.** Валидаторы опциональны.
3. **Читается через `cat`.** Знания — обычный текст.

### C.4 Структура bundle

```text
bundle/
├── index.md           # root: metadata + TOC (optional)
├── log.md             # date-grouped change log (optional, no frontmatter)
├── <concept>.md       # concept document
├── <asset>            # non-.md asset
└── <subdirectory>/
    ├── index.md       # TOC only, no frontmatter
    └── <concept>.md
```

`index.md` и `log.md` — reserved-имена и опциональны. Файлы и директории с
точкой в начале не входят в bundle. Не-`.md` файлы — assets.

**Наш bundle — `.opencode/`.** OpenCode читает `.opencode/AGENTS.md`
автоматически. Для Claude Code, Codex, Cursor, Copilot и других агентов
есть опциональные корневые адаптеры (`init-okf --adapters`); они не создаются
по умолчанию и не являются частью bundle.

### C.5 Reserved-имена и concept documents

| File       | Purpose                                          |
| ---------- | ------------------------------------------------ |
| `index.md` | Оглавление директории; root может нести metadata |
| `log.md`   | Хронологический лог (без frontmatter)            |

**Concept document** — это `.md`-файл с YAML frontmatter и непустым `type`.
`.md` без frontmatter или `type` — **не** concept (README, AGENTS, SKILL и
т.п. допустимы); это не ломает conformance. Reserved-файлы не concepts.

**Наша адаптация:** `AGENTS.md` — основной project-context concept; root
`index.md` объявляет `okf_version: "0.3"` и служит оглавлением; subdirectory
`index.md` — только оглавление без frontmatter; `log.md` — user-owned OKF-лог.

### C.6 Frontmatter

YAML 1.2 core schema; файл начинается строкой `---`, блок закрывается
следующей строкой `---`; дубли ключей запрещены; значения, похожие на числа
или булевы, стоит цитировать.

```yaml
---
type: <Type name> # REQUIRED для concept document
title: <Optional display name>
description: <Optional one-line summary>
resource: <Optional canonical URI>
tags: [<tag>, <tag>]
generated:
  by: human:<id> # human:<id> | team:<id> | process:<id> | <producer>/<version>
  at: 2026-06-30T14:00:00Z # RFC 3339 с offset или date-only
verified:
  - by: human:<id>
    at: 2026-07-01T09:00:00Z
status: stable # draft | stable | deprecated
stale_after: 2027-12-31
sources:
  - id: source-id
    resource: https://example.com
    author: team:name
    last_modified: 2026-06-15
    usage_count: 12
usage_window: { from: 2026-06-01, to: 2026-06-30 }
---
```

- **Обязательное поле:** `type` — только для concept document.
- **Recommended:** `title`, `description`, `resource`, `tags`.
- **Timestamps:** RFC 3339; date-time с offset или date-only (= 00:00 UTC);
  date-time без offset невалиден.
- **`generated`:** `by` обязателен внутри блока; `at` — последнее значимое
  изменение.
- **`verified`:** список событий `{by, at}`; голый mapping = список из одного.
  Текущие события (`at >= generated.at`; если `generated` нет — все) задают
  trust tier: нет событий — `unverified`; только не-human — `machine-confirmed`;
  есть `human:<id>` — `human-reviewed`.
- **Акторы:** `human:<id>`, `team:<id>`, `process:<id>`, `<producer>/<version>`
  (например `reference_agent/gemini-2.5-pro`); `agent:<model>` — не схема.
- **`status`:** `draft` | `stable` | `deprecated`; отсутствует = `stable`;
  неизвестное значение не stable.
- **`stale_after`:** абсолютный момент; unparseable не fresh; null/empty =
  отсутствует.
- **`sources`:** `resource` обязателен; опционально `id`, `title`, `author`,
  `usage_count`, `last_modified`; `usage_window: {from, to}` — sibling или
  внутри entry. Per-claim ссылки — Markdown footnotes `[^label]`, label =
  `sources[].id`. Числового credibility score нет.
- **`superseded_by`:** путь к замене, осмыслен со `status: deprecated`.
- **Extension keys:** собственные ключи на любом уровне; SHOULD
  `x-<producer>-<name>`; future OKF never defines `x-`; unknown keys
  сохраняются. В нашем шаблоне: `x-okf-bundle-state`, `x-okf-bundle-severity`,
  `x-okf-bundle-issue`, `x-okf-bundle-last-tested`, `x-okf-bundle-incident-date`.

**Наш словарь типов:** 26 значений; см. Appendix A.

### C.7 Body

Body — CommonMark с GFM-таблицами и footnotes `[^label]`; не полагайтесь на
другие расширения. Структурный markdown рекомендуется.

Conventional headings:

| Heading         | Purpose                                         |
| --------------- | ----------------------------------------------- |
| `# Schema`      | Structured description of fields/columns        |
| `# Examples`    | Usage examples                                  |
| `# Computation` | Sanctioned computation for Attested Computation |

Body-секции `# Citations` в OKF v0.3 нет. Источники — `sources:` во
frontmatter, per-claim — footnotes с label = `sources[].id`.

### C.8 Ссылки и разрешение путей

- **bare path** без ведущего `/` (`./other.md`, `sub/file.md`, `_setup.md`) —
  от директории **содержащего файла**;
- путь с ведущим `/` (`/sub/file.md`) — от **корня bundle**;
- значение со схемой (`https:`) — абсолютный URL.

Обе in-bundle формы допустимы. Цели — URI references (RFC 3986),
percent-encoded, case-sensitive. Значения вне корня bundle считаются
external; потребитель не читает их с локальной ФС.

**Fallback:** bundle, объявивший `okf_version` 0.2 или раньше (или без
версии), MAY повторить разрешение bare path от корня bundle.

Ссылка утверждает наличие отношения; тип передаётся окружающим текстом.
Битые ссылки допустимы. `references/` — конвенциональное место для внешних
материалов, инструкций и кода.

### C.9 Conformance и tolerance

Bundle конформен OKF v0.3, если:

1. каждый frontmatter-блок в `.md` под корнем парсится как YAML mapping;
2. каждый reserved-файл (`index.md`, `log.md`) при наличии соответствует
   своей структуре.

Не-concept `.md` без frontmatter/`type` не ломает conformance.

**Consumers must NOT reject a bundle because of:**

- Missing optional frontmatter fields;
- Unknown `type` values;
- Unknown additional frontmatter keys;
- Broken cross-links;
- Missing `index.md`.

**Обязанности потребителя:** resolve both path forms; не читать external
значения из локальной ФС; не считать `index.md`/`log.md` концептами;
сохранять unknown-ключи; trust tier только по current-событиям `verified`;
staleness только по `stale_after`; не показывать значение как attested без
`runtime` и `attester`; bare `verified` mapping = список из одного элемента.

**Наш bundle conformant v0.3:** все concept-файлы имеют YAML mapping с
непустым `type`; subdirectory `index.md` и `log.md` без frontmatter; root
`index.md` содержит `okf_version: "0.3"`; кастомные ключи — `x-okf-bundle-*`.

### C.10 Versioning

- Версия в формате `<major>.<minor>`; `okf_version: "0.3"` в корневом
  `index.md`.
- До 1.0 minor может содержать breaking changes; они перечисляются в спеке с
  fallback. После 1.0 minor только additive.
- Неизвестная версия — best effort, не отказ.
- Producer, перегенерирующий root `index.md`, MUST сохранять существующий
  frontmatter.

### C.11 Attested Computation

Concept с `type: Attested Computation` описывает санкционированное
вычисление:

- `runtime` — **required**;
- `parameters` — список `{name, type, required}`; `name` и `type` required,
  `required` по умолчанию false;
- `computation` — путь к файлу или (если путь отсутствует) первый fenced
  code block в секции `# Computation` (любой ATX level);
- `executor` — `{resource, receipt: [fields]}`;
- `attester` — `{resource}` с детерминированным кодом (не LLM).

Потребитель не показывает значение как attested без `runtime` и `attester`.
Агент может задавать только значения параметров и не редактирует вычисление.
Attester возвращает mapping с `ok: bool` и опциональным `reason`. Провал
аттестации показывается, а не скрывается.

### C.12 Что мы добавили поверх OKF

- **`AGENTS.md`** как project context; OpenCode читает его автоматически;
  для других агентов — опциональные корневые адаптеры.
- **`_*.md`** — визуальная маркировка reference files.
- **`WORK_LOG.md`** — локальный журнал сессий (не коммитится).
- **`log.md`** — валидный user-owned OKF-лог (`## YYYY-MM-DD`, новые сверху).
- **`x-okf-bundle-*`** — namespaced extension-ключи.
- **Директории** `issue/`, `playbook/`, `pr/`, `analysis/`, `runbooks/`,
  `archive/`.
- **Расширенный словарь `type`** — 26 значений.

### C.13 Цели и non-goals

**Цели OKF:**

1. Универсальный формат для агентов-обогатителей.
2. Потребители понимают, как читать и обходить знания.
3. Знания обмениваются между системами и организациями.
4. Минимальный набор обязательных полей (`type` для concept).

**Non-goals:**

- Фиксированная таксономия типов;
- Предписание storage/query инфраструктуры;
- Замена доменных схем (Avro, Protobuf, OpenAPI).

### C.14 References

- [1] [OKF v0.3 SPEC.md](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md)
- [2] [Open Knowledge Format repository](https://github.com/open-knowledge-format/open-knowledge-format)
- [3] [Introducing OKF v0.3 — Google Cloud blog](https://cloud.google.com/blog/products/data-analytics/introducing-okf-v0-3)

## Appendix D. FAQ

### D.1 О чём это приложение

Частые вопросы, которые возникают при работе с bundle. Сгруппированы по темам.
Если ваш вопрос не здесь — возможно, ответ в одной из глав. См. оглавление.

### D.2 Общие вопросы

#### Q: Что такое bundle?

OKF-термин. **Директория с markdown-концептами**, организованная по правилам OKF.
В нашем шаблоне bundle — это `.opencode/` в корне проекта.
Не файл, не репозиторий — именно директория.
См. Chapter 3.

#### Q: Зачем всё это?

Проблема: `AGENTS.md` разрастается до 500+ строк. Агент тонет в шуме, теряет фокус.
Решение: **ленивая загрузка**. `AGENTS.md` — маленький. Детали — в reference files, читаются по запросу.
Экономия: контекст, токены, внимание.
См. Chapter 1.

#### Q: Чем это отличается от обычной документации?

| Обычная документация | Bundle                  |
| -------------------- | ----------------------- |
| Для людей            | Для людей **и** агентов |
| Публичная            | Локальная               |
| Коммитится           | Не коммитится           |
| Статичная            | Растёт с вами           |
| Один автор           | Вы + агент              |

Bundle — **инструмент**, не артефакт проекта.

#### Q: А если у меня уже есть хороший AGENTS.md?

Отлично. Bundle — не замена, а **расширение**.
Если ваш `AGENTS.md` — 60 строк, и агент справляется — возможно, bundle вам не нужен.
Bundle окупается, когда:

- `AGENTS.md` растёт
- Есть повторяющиеся задачи (issue, CI, troubleshooting)
- Нужны динамические артефакты (analysis, runbooks)

#### Q: Это обязательно?

**Нет.** Bundle — инструмент. Не догма.
OKF сам говорит: минимализм. Если вам хватает одного `AGENTS.md` — используйте один.
Bundle помогает, когда проект сложный. Для скрипта на 100 строк — overkill.
См. Chapter 20 (Philosophy, раздел «Когда философия не работает»).

#### Q: Куда девать bundle в монорепозитории?

Для каждого сервиса/пакета — свой `.opencode/AGENTS.md`.
Общие правила — в родительском `.opencode/AGENTS.md` на уровне корня монорепозитория.
OpenCode склеит все уровни автоматически; для других агентов используйте
корневые адаптеры (`init-okf --adapters`) и/или `AGENTS.md` на уровне пакета.
См. Chapter 5.

### D.3 О структуре

#### Q: Почему `_` в начале имён?

Конвенция из SASS, Jekyll, Ruby (partials). Обозначает **служебный** файл.
Визуально отделяет reference files от основных (`AGENTS.md`, `index.md`, `log.md`).
Не обязательна, но полезна для консистентности.

#### Q: Почему `AGENTS.md`, а не `index.md`?

В OKF root `index.md` — reserved-файл с опциональными метаданными bundle
(`okf_version: "0.3"`) и оглавлением. Он не является concept document.
`AGENTS.md` — наш project-context concept: OpenCode читает его автоматически,
а для других агентов служат опциональные корневые адаптеры.
См. Chapter 5.

#### Q: Почему `_concepts.md` с `s`?

Файл описывает **несколько** компонентов, концепций, паттернов. Множественное число отражает содержание.
Аналогично: `_commands.md`, `_files.md`, `_templates.md`.
Но `_setup.md` — единственное число, потому что это **один** процесс.

#### Q: Что делать, если у меня нет CI?

Удалите `_ci.md` из bundle.
Пустой файл хуже отсутствующего.

#### Q: Что если нет prod?

Удалите `runbooks/` и упростите `_env.md`.
Bundle — не догма. Адаптируйте.

#### Q: Что если нет issue-трекера?

Удалите `issue/`, `playbook/`, `pr/` и `_templates.md`.
Используйте `WORK_LOG.md` для записи работы.

### D.4 О файлах

#### Q: Почему `WORK_LOG.md` не коммитится?

Это **личная память**. Не часть проекта.
Если нужно поделиться — скопируйте в issue вручную.
См. Chapter 7 (`_worklog.md`).

#### Q: Почему `_security.md` не содержит секретов?

Это **правила** работы с секретами, не хранилище.
Если положить реальный секрет — утечёт при первом коммите, передаче коллеге, синхронизации.
См. Chapter 9 (`_security.md`).

#### Q: Почему `_decisions.md` иммутабелен?

Чтобы сохранить историю.
Если редактировать старые ADR, через год никто не поймёт, почему решение менялось.
Иммутабельность = возможность проследить эволюцию.
Аналогия: git-коммиты. Не редактируете старые — делаете новые.
См. Chapter 7 (`_decisions.md`).

#### Q: Зачем `_backlog.md`, если есть GitHub Issues?

Backlog — **черновик**, Issues — **подтверждённые задачи**.
Backlog дёшев для записи. Issues требует формулировки, меток, ассайна.
Workflow: идея → backlog → решение делать → GitHub Issue.
См. Chapter 7 (`_backlog.md`).

#### Q: Почему `runbooks/` отдельно от `_troubleshooting.md`?

| `_troubleshooting.md`       | `runbooks/`               |
| --------------------------- | ------------------------- |
| Локально                    | Прод                      |
| Разработчик                 | On-call                   |
| Не срочно                   | Срочно                    |
| Много проблем в одном файле | Один инцидент = один файл |

Разные аудитории, разная срочность.
См. Chapter 8.

#### Q: Зачем `analysis/`, если findings можно в `_backlog.md`?

Разные сущности:

- **Finding** — «есть проблема». Состояние.
- **Backlog item** — «делаем X». Задача.
  Finding может стать backlog item. Но не обязан.
  См. Chapter 9 (`analysis/`).

#### Q: Что писать в `_decisions.md` vs `WORK_LOG.md`?

- **`_decisions.md`** — значимые решения (архитектура, API, процесс).
- **`WORK_LOG.md`** — все сессии, включая мелкие решения.
  Правило: если решение повлияет на других через полгода — ADR. Если «локальное решение в сессии» — WORK_LOG.
  См. Chapter 7.

### D.5 Об использовании

#### Q: Как часто обновлять файлы?

| Файл                  | Когда                              |
| --------------------- | ---------------------------------- |
| `_concepts.md`        | При архитектурных изменениях       |
| `_ci.md`              | При изменении `.github/workflows/` |
| `_troubleshooting.md` | После каждой проблемы (>10 мин)    |
| `_backlog.md`         | При появлении/завершении задач     |
| `_decisions.md`       | При значимых решениях              |
| `_meta.md`            | При обновлении шаблона             |
| `_env.md`             | При изменении окружений            |
| `_files.md`           | При изменении структуры            |
| `_setup.md`           | При изменении процесса запуска     |

#### Q: Что если я хочу, чтобы агент всегда знал X?

Положите X в `AGENTS.md`. Это единственный файл, который **всегда** в контексте.
Но помните: чем больше `AGENTS.md`, тем меньше внимания к деталям.
Правило: только то, что нужно **каждой** задаче.

#### Q: Как понять, что писать в `AGENTS.md`, а что в reference files?

**Тест:** «Это нужно каждой задаче или только некоторым?»

- Каждой → `AGENTS.md`
- Некоторым → reference file
  Пример:
- «Проект — Ruby gem» → `AGENTS.md` (нужно всегда).
- «Тесты запускаются через `bundle exec rspec`» → `_commands.md` (нужно когда тестируешь)

#### Q: Агент не читает нужный файл. Что делать?

Три причины:

1. **Триггер сформулирован размыто.** «When to read: sometimes useful» — плохо. «When to read: writing code» — хорошо.
2. **Задача неоднозначна.** «Расскажи про проект» — агент не знает, что читать. «Расскажи про архитектуру» — понятно.
3. **Модель ошиблась.** Скажите прямо: «Прочитай `_concepts.md` и объясни X».
   См. Chapter 4.

#### Q: Можно ли использовать bundle без OpenCode?

Да. Bundle — обычный Markdown с OKF v0.3 frontmatter и читается любым
агентом. `init-okf` работает независимо от OpenCode.

Для Claude Code, Codex, Cursor, Copilot и других AGENTS.md-совместимых
инструментов добавьте корневые адаптеры:

```bash
init-okf --adapters ~/Projects/my-app
```

Команда создаёт managed-блоки в корневых `AGENTS.md` и `CLAUDE.md`, не
затирая существующий текст. `init-okf --remove-adapters` удаляет только эти
блоки. Gemini CLI подключается через `context.fileName` (добавьте `AGENTS.md`).
OKF-формат универсален.

#### Q: Что если я работаю в команде?

Bundle — **личный**. У каждого свой.
Если нужно поделиться шаблоном — используйте один репозиторий шаблонов, но **данные**(WORK_LOG, decisions, backlog) остаются личными.
Для команды — публичная документация в `docs/`, а не bundle.
См. Chapter 20 (Philosophy, раздел «Локальность»).

### D.6 Об `init-okf`

#### Q: Где хранить клон репозитория шаблонов?

Рекомендуется `~/Projects/opencode-templates/`
Не путать с `~/.config/opencode/` — там глобальный `AGENTS.md`
См. Chapter 17

#### Q: Что если `init-okf` не в PATH?

```bash
# В ~/.bashrc или ~/.zshrc
export PATH="$HOME/.local/bin:$PATH"
```

Затем `source ~/.bashrc` (или `~/.zshrc`).
Проверка: `which init-okf`.

#### Q: `--update` перезаписал мой файл. Что делать?

Файлы из списка **NEVER_OVERWRITE** не перезаписываются. Если что-то потерялось:

1. Проверьте бэкап: `.opencode.bak.<timestamp>/`
2. Скопируйте файл из бэкапа
3. На будущее: кастомизированные файлы храните как `<file>.local.md`
   См. Chapter 17

#### Q: Как обновить шаблон?

```bash
cd ~/Projects/opencode-templates
git pull
```

Скрипт `init-okf` подхватит изменения автоматически (если symlink).
Для проектов:

```bash
init-okf --diff ~/Projects/my-app # preview
init-okf --update ~/Projects/my-app # apply
```

См. Chapter 17

#### Q: Как добавить новый файл в шаблон?

Семь шагов:

1. Создать `template/_<name>.md`
2. Обновить `template/AGENTS.md`
3. Обновить `bin/init-okf` (списки NEVER/ALWAYS)
4. Обновить `VERSION`
5. Обновить README
6. Обновить `_meta.md`
7. Commit, push
   См. Chapter 18

### D.7 О проблемах

#### Q: Битые ссылки в bundle. Что делать?

OKF **толерантен** к битым ссылкам. Не критично.
Но полезно проверять:

```bash
grep -r '\[._\](._\.md)' .opencode/ | while read line; do
# проверка существования
done
```

Раз в квартал — ревизия

#### Q: Bundle устаревает. Что делать?

**Ревизия раз в квартал.**

- Проверить `generated.at` во всех файлах
- Проверить актуальность содержимого
- Удалить неактуальное
  См. Chapter 19 (Anti-patterns, раздел «Чистка bundle»)

#### Q: Bundle разросся. Что делать?

**Признаки:**

- `AGENTS.md` > 150 строк
- `_backlog.md` > 50 items
- `_troubleshooting.md` > 300 строк
- 10+ findings в `analysis/`

**Что делать:**

- Массовая чистка
- Удалить устаревшее
- Разбить на подфайлы
- Пересмотреть процесс
  См. Chapter 19

#### Q: Секрет попал в git. Что делать?

**Порядок действий:**

1. **Revoke/rotate** секрет немедленно
2. Уведомить security contact
3. **Не пытаться скрыть через `git rebase`** — история уже утекла
4. Записать инцидент в `_decisions.md`
   См. Chapter 9 (`_security.md`)

#### Q: Bundle не помогает. Что делать?

Честно ответить: **«Помогает ли?»**
Если нет:

1. Понять, **почему**. Может, файлы не используются? Может, ритуалы не соблюдаются?
2. Либо исправить процесс
3. Либо удалить bundle. Мёртвый bundle хуже отсутствующего.
   См. Chapter 19 (Anti-patterns)

### D.8 О философии

#### Q: Speed over quality — значит писать плохой код?

**Нет.** Значит — **не блокироваться** на перфекционизме.
Качество — ответственность проекта (CI, ревью). Ваша задача — закрывать задачи быстро.
См. Chapter 20 (Philosophy, раздел «Speed over quality»).

#### Q: Минимализм — значит не документировать?

**Нет.** Значит — документировать **нужное**.
Не «на всякий случай», а «без этого не работает».
См. Chapter 20

#### Q: Ленивая загрузка — значит все файлы маленькие?

**Не обязательно.** `_concepts.md` может быть 80 строк. Это ок.
Но `AGENTS.md` — маленький. Reference files — по запросу.
См. Chapter 4

#### Q: Почему bundle локальный? Я хочу поделиться с командой.

Можно. Но осознанно:

- Скопировать в публичный репозиторий
- Или через issue/PR
  **По умолчанию — не делится.** Потому что bundle — **личный**
  Правила, которые подходят вам — могут не подойти команде
  См. Chapter 20 (Philosophy, раздел «Локальность»)

#### Q: Почему OKF, а не свой формат?

OKF — открытый стандарт с явной политикой версионирования. Даёт:

- **Портативность.** Работает с любым редактором
- **Стандарт.** Открытая спецификация v0.3
- **Расширяемость.** Extension keys через `x-<producer>-<name>`
- **Совместимость.** Другие OKF-инструменты понимают
  Свой формат — изобретение велосипеда
  См. Chapter 2 и Chapter 20

### D.9 О книге

#### Q: Откуда этот материал?

Из серии обсуждений, в которых разбирались:

- OKF-спецификация
- Принципы ленивой загрузки
- Структура bundle
- Каждый файл в отдельности
- Workflows
- Anti-patterns
- Философия
  Материал собирался как учебное пособие для тех, кто внедряет AI-агентов.

#### Q: Как читать эту книгу?

**Линейно** — от начала до конца
**По частям:**

- **Part I (Foundations)** — обязательно
- **Part II (Files)** — справочник. Выборочно
- **Part III (Workflows)** — после основ
- **Part IV (Operations)** — про эксплуатацию
- **Part V (Appendices)** — справочники
  См. Preface

#### Q: Можно ли использовать эту книгу для обучения команды?

Да. Материал самодостаточен
Рекомендуется:

1. Прочитать Part I всем
2. Разобрать Part II по частям (по одному файлу в неделю)
3. Обсудить workflows
4. Задать упражнения из глав

#### Q: Есть ли упражнения?

Да. В каждой главе Part II и Part III — секция «Упражнение»
Практические задания: аудит bundle, ретроспектива, тестирование

#### Q: Где брать обновления?

Книга — часть репозитория шаблонов
Обновления — через `git pull` в репозитории
Версия — в `VERSION`

### D.10 Что если вашего вопроса нет

**Возможные источники:**

1. **Оглавление книги.** Возможно, ответ в одной из глав
2. **Оглавление главы.** Каждая глава структурирована: концепция → применение → anti-patterns → упражнение
3. **`SPEC_REFERENCE.md`** — выдержка из OKF
4. **Сам bundle** — `AGENTS.md` и reference files содержат ответы для конкретного проекта

**Если ничего не подошло:**

- Создайте issue в репозитории шаблонов
- Или напишите в обсуждении

### D.11 Итог книги

Мы прошли:

- **[Part I — Foundations](../textbook_ru/guide_ru_part_I.md)** Зачем bundle, OKF, lazy loading
- **[Part II — Files](../textbook_ru/guide_ru_part_II.md)** Каждый файл по отдельности
- **[Part III — Workflows](../textbook_ru/guide_ru_part_III.md)** Шесть сценариев работы
- **[Part IV — Operations](../textbook_ru/guide_ru_part_IV.md)** Установка, расширение, anti-patterns, философия
- **[Part V — Appendices](../textbook_ru/guide_ru_part_V.md)** Справочники

**Главные идеи:**

1. **`AGENTS.md` — оглавление, не энциклопедия**
2. **Ленивая загрузка экономит контекст**
3. **OKF даёт формат, мы добавляем методологию**
4. **Bundle — инструмент, не цель**
5. **Speed over quality, минимализм, локальность**
6. **Bundle растёт с вами**

**Что делать дальше:**

- Установить bundle в свой проект
- Начать с `AGENTS.md` и `WORK_LOG.md`
- Постепенно добавлять остальное
- Регулярно ревизовать

**Bundle — это долгосрочная инвестиция.** Первые пару недель — непривычно. Через месяц — не сможете без него.

---

## Конец книги

Вы дочитали до конца. Если что-то осталось неясным — вернитесь к соответствующей главе.
Если хотите углубиться:

- [OKF SPEC.md](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md) — полная спецификация
- Репозиторий шаблонов — `README_en.md`, `README_ru.md`
- Сам bundle — `.opencode/` в вашем проекте

**Удачи**

---

_Конец_
