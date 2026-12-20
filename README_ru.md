# OKF Project Template

Полное руководство по `.opencode/` — локальному OKF v0.3 knowledge bundle для AI-агентов (OpenCode, Claude Code, Codex, Cursor, Copilot и других)

---
## Содержание

- [Что это и зачем](#что-это-и-зачем)
- [Ключевые концепции](#ключевые-концепции)
- [Как это работает](#как-это-работает)
- [Структура bundle](#структура-bundle)
- [Файлы шаблона](#файлы-шаблона)
- [Динамические артефакты](#динамические-артефакты)
- [Как файлы связаны](#как-файлы-связаны)
- [OKF и этот шаблон](#okf-и-этот-шаблон)
- [Словарь `type`](#словарь-type)
- [Установка](#установка)
- [Использование](#использование)
- [Сценарии работы](#сценарии-работы)
- [init-okf](#init-okf)
- [Предостережения](#предостережения)
- [FAQ](#faq)
- [Философия](#философия)

---

## Что это и зачем

Когда AI-агент работает с проектом, он читает инструкции из `AGENTS.md` или файла конкретного харнеса (`CLAUDE.md`, `GEMINI.md`).
Проблема в том, что разработчики кладут туда **всё подряд** — архитектуру, code style, CI-таблицы, списки файлов, историю решений. Файл раздувается до 500–600 строк, из которых в каждый момент нужны 50. Остальное — шум, который потребляет токены и отвлекает Агента.

Этот шаблон решает проблему через **ленивую загрузку** (**lazy loading**):
- `AGENTS.md` — только ядро: что за проект, как собрать, ключевые компоненты, куда идти дальше;
- Всё детальное — в тематических файлах (`_*.md`), которые читаются только когда задача требует;
- Динамические артефакты (issue, playbook, PR, analysis, runbooks) — в отдельных директориях;

**Ключевой принцип:** `AGENTS.md` — не энциклопедия, а оглавление.
Энциклопедия — в `_*.md` файлах.

---

## Ключевые концепции

### Bundle

**Bundle** — термин из OKF. Это **директория с markdown-концептами**, организованная по определённым правилам: frontmatter, cross-linking, reserved names.

В этом шаблоне bundle — это `.opencode/` в корне проекта.

```
my-project/
├── .opencode/          ← ← ← bundle
│   ├── AGENTS.md
│   ├── _concepts.md
│   └── ...
├── src/
└── README.md
```

Bundle — **локальный по умолчанию**: `init-okf` добавляет `.opencode/` в локальный `.git/info/exclude`, если проект уже в git-репозитории, поэтому автоматически ничего не коммитится (но при желании bundle можно коммитить).
Он — ваша личная база знаний и рабочий инструмент.
### Lazy loading

Файлы `_*.md` **не загружаются автоматически**. Агент читает их только когда решает, что задача соответствует описанию в `AGENTS.md`

Пример:
- Вы говорите: «CI упал, разберись»;
- Агент видит в `AGENTS.md`: `_ci.md — when CI fails`;
- Читает `_ci.md`, диагностирует;

Это экономит контекст: агент не тратит токены на файлы, которые сейчас не нужны.
### OKF

**Open Knowledge Format** — открытый стандарт (изначально представленный Google Cloud; развивается проектом open-knowledge-format) для представления знаний в виде markdown-файлов с YAML frontmatter.

`.md`-файл является **concept document**, только если у него есть YAML frontmatter с непустым `type`. `.md` без frontmatter или `type` — не concept (например, `index.md` поддиректорий и `log.md`); не-`.md` файлы — assets. У concept document две части:
1. **Frontmatter** — метаданные (обязательное поле `type`);
2. **Body** — markdown с содержимым;

Bundle следует OKF v0.3 **с расширениями** (см. раздел [OKF и этот шаблон](#okf-и-этот-шаблон)).
### Lazy vs eager

| Eager (всё сразу)             | Lazy (по запросу)            |
| ----------------------------- | ---------------------------- |
| Один большой AGENTS.md        | Ядро + тематические файлы    |
| 500+ строк всегда в контексте | ~100 строк + файлы по запросу |
| Агент тонет в шуме            | Агент фокусируется           |

---
## Как это работает

### Точки входа агентов

OpenCode при старте сессии автоматически читает `.opencode/AGENTS.md` и `AGENTS.md` со всех уровней вверх по дереву (включая `~/.config/opencode/AGENTS.md` как глобальные правила).

Другие харнесы используют свои файлы:
- Codex, Copilot, Cursor/Grok Build и другие AGENTS.md-совместимые инструменты читают `AGENTS.md` в корне;
- Claude Code читает `CLAUDE.md` (и `.claude/CLAUDE.md`); если CLAUDE-файла нет на пути — читает `AGENTS.md` в корне;
- Gemini CLI по умолчанию читает `GEMINI.md`; добавьте `AGENTS.md` в `context.fileName` в настройках.

`init-okf --adapters <project>` создаёт опциональные managed-блоки в корневых `AGENTS.md` и `CLAUDE.md`, чтобы эти агенты нашли bundle. В существующем `.opencode/` меняются только адаптеры; для обновления bundle вместе с адаптерами используйте `--update --adapters`. Без `--adapters` автоматически подключён только OpenCode, корень проекта не меняется.
### Как читается bundle

1. Открывается `AGENTS.md` — точка входа;
2. Агент получает минимальный контекст: что за проект, стек, build;
3. По таблице reference files агент решает, что читать дальше;
4. Читает нужные `_*.md` файлы;
5. Работает.
### Роль человека

Вы **не управляете загрузкой файлов вручную**. Вы формулируете задачу естественным языком. Агент сам решает, какие файлы ему нужны.

Примеры:

| Что вы говорите           | Что читает агент                             |
| ------------------------- | -------------------------------------------- |
| «Добавь новый компонент»  | `_concepts.md`, `_codestyle.md`, `_files.md` |
| «CI красный»              | `_ci.md`, `_troubleshooting.md`              |
| «Работаем над issue #123» | `_templates.md`, `_concepts.md`              |
| «Нужен глубокий анализ»   | `_concepts.md`, создаёт `analysis/*`         |

---
## Структура bundle

Полная структура `.opencode/`:

```
.opencode/
├── .gitignore                    ← локальные ignore-правила bundle
├── .template-version             ← версия шаблона (machine-readable)
│
├── index.md                      ← OKF метаданные bundle + оглавление
├── log.md                        ← OKF хронологический лог (user-owned)
├── AGENTS.md                     ← главный файл
├── SPEC_REFERENCE.md             ← выдержка из OKF v0.3
│
├── _concepts.md                  ← архитектура
├── _setup.md                     ← локальный запуск
├── _env.md                       ← карта окружений
├── _codestyle.md                 ← стиль и конвенции
├── _commands.md                  ← шпаргалка команд
├── _files.md                     ← карта файлов
├── _glossary.md                  ← доменные термины
├── _security.md                  ← работа с секретами
├── _troubleshooting.md           ← локальные проблемы
├── _decisions.md                 ← ADR-журнал
├── _backlog.md                   ← будущие задачи
├── _worklog.md                   ← шаблон WORK_LOG
├── _templates.md                 ← шаблоны issue/PR
├── _testing.md                   ← тестирование (фикстуры, моки, покрытия)
├── _api.md                       ← API reference (endpoints, методы)
├── _release.md                   ← процесс релиза и отката
├── _performance.md               ← бенчмарки, профилирование, SLO-цели
├── _ci.md                        ← CI-workflow и ошибки
├── _meta.md                      ← мета о bundle
│
├── WORK_LOG.md                   ← входит в шаблон, заполняется по ходу сессий
│
├── issue/                        ← активные PROJECT_SUMMARY
├── playbook/                     ← активные PLAYBOOK
├── pr/                           ← черновики PR-описаний
├── analysis/                     ← находки анализа
│   ├── index.md
│   └── _finding.md
├── runbooks/                     ← процедуры инцидентов
│   ├── index.md
│   └── _runbook.md
└── archive/                      ← завершённые issue/playbook/pr
```

---
## Файлы шаблона

### Ядро

| Файл        | Роль                                      | Длина       |
| ----------- | ----------------------------------------- | ----------- |
| `AGENTS.md` | Точка входа. Контекст проекта + навигация | ~100 строк |
| `index.md`  | OKF метаданные bundle + индекс             | ~45 строк   |
| `log.md`    | OKF хронологический лог (user-owned)       | ~10 строк   |

### Onboarding — понимание проекта

| Файл           | Когда читать                     |
| -------------- | -------------------------------- |
| `_setup.md`    | Первый запуск с нуля             |
| `_concepts.md` | Архитектура, паттерны, data flow |
| `_glossary.md` | Незнакомый доменный термин       |

### Daily work — ежедневные задачи

| Файл            | Когда читать                                          |
| --------------- | ----------------------------------------------------- |
| `_templates.md` | Новая issue — SUMMARY, PLAYBOOK, PR                   |
| `_worklog.md`   | Начало/продолжение сессии                             |
| `_testing.md`   | Тестирование — фикстуры, моки, golden files, покрытия |
| `_backlog.md`   | Планирование, идеи, техдолг                           |
| `_decisions.md` | «Почему так сделано» — ADR                            |
| `_codestyle.md` | Пишешь код — SPDX, lint, конвенции                    |
| `_commands.md`  | Нужна команда — build/test/run                        |

### When things break — диагностика

| Файл                  | Когда читать                |
| --------------------- | --------------------------- |
| `_ci.md`              | CI упал                     |
| `_troubleshooting.md` | Локальное окружение сломано |
| `runbooks/`           | Инцидент в prod             |

### Navigation & safety — навигация и безопасность

| Файл              | Когда читать                                                      |
| ----------------- | ----------------------------------------------------------------- |
| `_files.md`       | Ищешь, где что лежит                                              |
| `_env.md`         | Карта окружений — dev, staging, prod                              |
| `_security.md`    | Секреты, уязвимости                                               |
| `analysis/`       | Результаты глубокого анализа                                      |
| `_meta.md`        | Как устроен сам bundle                                            |
| `_api.md`         | Публичное API — методы, команды, эндпоинты (опционально)          |
| `_release.md`     | Процесс релиза — версионирование, публикация, откат (опционально) |
| `_performance.md` | Производительность — бенчмарки, профилирование, SLO (опционально) |

### Служебные

| Файл                | Роль                 |
| ------------------- | -------------------- |
| `SPEC_REFERENCE.md` | Выдержка из OKF v0.3 |
| `.gitignore`        | Локальные ignore-правила bundle |
| `.template-version` | Версия шаблона                  |

---
## Динамические артефакты

Эти директории **наполняются по мере работы**. Их содержимое — уникально для каждого проекта и каждой issue.
### `issue/`

Активные `PROJECT_SUMMARY_<N>.md` — фиксация текущих issue;
Создаются в начале работы над issue. После мержа PR — перемещаются
в `archive/`;
### `playbook/`

Активные `PLAYBOOK_<N>.md` — стратегия решения issue;
Создаются, когда решение неочевидно. Могут отсутствовать для простых
задач;
### `pr/`

Черновики `PR_<N>.md` — описания pull request;
Создаются перед открытием PR. После мержа — в `archive/`;
### `analysis/`

Находки глубокого анализа: аудит, performance, техдолг.
- `index.md` — сводная таблица;
- `_finding.md` — шаблон одной находки;
- `F-001-xxx.md`, `F-002-xxx.md` — конкретные findings;

Findings **не являются задачами** — это отчёты о состоянии. Чтобы действовать — создайте задачу в `_backlog.md`.
### `runbooks/`

Процедуры реагирования на инциденты в prod.
- `index.md` — индекс всех runbook'ов;
- `_runbook.md` — шаблон;
- `db-failover.md`, `rollback-release.md` — конкретные процедуры;

Читаются **под давлением**. Формат: команда + Expected + «if it doesn't work»
### `archive/`

Завершённые issue/playbook/pr. Перемещаются после мержа PR.
Может быть организован по датам или по номерам issue.

---
## Как файлы связаны

```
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

Ключевые связи между файлами:

```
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

**Правило «link, don't duplicate»:** если что-то дублируется в другом
файле — ставьте ссылку, а не копию.

---
## OKF и этот шаблон

### Что такое OKF

**Open Knowledge Format v0.3** — открытый стандарт для представления знаний в виде markdown-файлов с YAML frontmatter. Минимализм: нет центрального реестра схем, нет обязательного tooling.

Полная спецификация:
[SPEC.md](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md)
Локальная выдержка: [`SPEC_REFERENCE.md`](template/SPEC_REFERENCE.md)

### Что мы используем из OKF

| Концепция OKF      | В нашем шаблоне |
| ------------------ | --------------- |
| Bundle             | Вся директория `.opencode/` |
| Concept document   | Любой `.md` с frontmatter и непустым `type` (не-concept `.md` и assets допустимы) |
| YAML frontmatter   | Блок `---`, YAML 1.2 core schema, `type` обязателен для concepts |
| Trust и lifecycle  | `generated`, current-события `verified`, `status`, `stale_after` |
| Провенанс          | `sources:` во frontmatter + Markdown footnotes по `sources[].id`; body `# Citations` отсутствует |
| Пути и ссылки      | Bare-путь резолвится от файла-источника; ведущий `/` — от корня bundle; URL-схемы абсолютны |
| Reserved-файлы     | Root `index.md` может нести metadata (`okf_version: "0.3"`); subdir `index.md` и `log.md` без frontmatter |
| `sources:`         | Провенанс: обязательный `resource`, опциональные credibility signals и `usage_window` |
| Расширения         | Ключи `x-<producer>-<name>`; мы используем `x-okf-bundle-*` |

### Что мы добавили поверх OKF

| Расширение | Зачем |
| --- | --- |
| `AGENTS.md` как project context entry point | OpenCode читает его при старте; опциональные root-адаптеры открывают его другим агентам |
| Префикс `_*.md` | Визуально маркирует reference files |
| Ленивая загрузка | Экономия контекста агента |
| `WORK_LOG.md` | Локальная хронология сессий, отдельно от OKF `log.md` |
| Ключи `x-okf-bundle-*` | Namespace для state, severity, issue, last-tested |
| Директории `issue/`, `playbook/`, `pr/` | Динамические артефакты workflow |
| `analysis/` | Структурированный вывод анализа |
| `runbooks/` | Процедуры инцидентов |
| Расширенный словарь `type` | Специфичные для наших задач типы |

### Конформность и толерантность OKF v0.3

Bundle конформен OKF v0.3, если каждый frontmatter-блок парсится как YAML mapping, а каждый reserved-файл (`index.md`, `log.md`) при наличии соответствует структуре спецификации.

Потребители **не должны отвергать** bundle из-за:
- Отсутствия опциональных полей frontmatter;
- Неизвестных значений `type`;
- Неизвестных дополнительных ключей frontmatter;
- Битых cross-ссылок;
- Отсутствующего `index.md`.

Неизвестное значение `status` не считается stable; потребители сохраняют и показывают его. Невалидный `stale_after` никогда не считается fresh. Trust tier выводится только из current-событий `verified` (`at >= generated.at`, либо все события при отсутствии `generated`). Мы следуем принципу толерантности: bundle остаётся полезным по мере роста, рефакторинга и частичной генерации агентами.

---
## Словарь `type`

OKF не регистрирует `type` централизованно, но для консистентности внутри одного проекта полезно придерживаться фиксированного набора.

| `type`            | Файл                           |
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

Reserved-файлы `index.md` и `log.md` (корневые, в поддиректориях или вложенные) — не concept documents и не имеют `type`. `.md` без frontmatter или `type` — тоже не concept.

Потребители (в т.ч. агент) должны **толерантно** относиться к неизвестным `type` — это требование OKF. Но производители (мы) стараются не плодить новые без нужды.

---
## Установка

Репозиторий шаблонов нужно склонировать: `init-okf` читает `template/` из
этого клона. Скачать только сам скрипт недостаточно.

```bash
git clone https://github.com/VasilevNStas/opencode-templates \
  ~/Projects/opencode-templates

mkdir -p ~/.local/bin
ln -sf ~/Projects/opencode-templates/bin/init-okf ~/.local/bin/init-okf
chmod +x ~/.local/bin/init-okf

# Опционально legacy-алиасы (init-opencode / OPENCODE_TEMPLATE_REPO работают)
ln -sf ~/Projects/opencode-templates/bin/init-opencode ~/.local/bin/init-opencode
chmod +x ~/.local/bin/init-opencode

# Убедитесь, что ~/.local/bin есть в PATH, затем проверьте:
init-okf --help
```

Если клон шаблона лежит в другом месте, задайте `OKF_TEMPLATE_REPO` (или
legacy `OPENCODE_TEMPLATE_REPO`). При symlink-установке `init-okf`
разворачивает symlink и сам определяет корень репозитория шаблонов, поэтому
клон может лежать где угодно. Приоритет: `OKF_TEMPLATE_REPO` →
`OPENCODE_TEMPLATE_REPO` → автоопределение по расположению скрипта/symlink →
`~/Projects/opencode-templates`. Вместо symlink можно скопировать скрипт:
`cp ~/Projects/opencode-templates/bin/init-okf ~/.local/bin/` и
`chmod +x ~/.local/bin/init-okf`; копия не знает путь к клону — используйте
fallback-путь или `OKF_TEMPLATE_REPO`.

Подробное руководство по установщику: [bin/instructions.md](bin/instructions.md).

---
## Использование

### Быстрый старт

```bash
# Установка шаблона в новый проект (OpenCode сам читает .opencode/AGENTS.md)
mkdir -p ~/Projects/my-app
init-okf ~/Projects/my-app

# Установка в существующий проект
init-okf --analyze ~/Projects/existing-repo

# Добавить корневые адаптеры для Claude Code, Codex, Cursor, Copilot и др.
# (в существующем bundle меняются только корневые адаптеры, без переустановки)
init-okf --adapters ~/Projects/my-app
```

### Что делать после инициализации

**Новый проект:** скажите агенту — «начинаем новый проект, помоги заполнить шаблон». Агент задаст вопросы и заполнит файлы.

**Существующий проект:** скажите — «проанализируй репозиторий и заполни шаблон». Агент изучит код, CI, структуру и заполнит все шаблоны.

### Переменные окружения

| Переменная               | По умолчанию                    | Назначение |
| ------------------------ | ------------------------------- | ---------- |
| `OKF_TEMPLATE_REPO`      | auto (symlink) или `~/Projects/opencode-templates` | Путь к репозиторию шаблонов (рекомендуется; переопределяет автоопределение) |
| `OPENCODE_TEMPLATE_REPO` | —                               | Legacy-алиас для `OKF_TEMPLATE_REPO` |

`init-okf` автоопределяет репозиторий шаблонов по цели symlink; fallback —
`~/Projects/opencode-templates`. При необходимости переопределите:

```bash
OKF_TEMPLATE_REPO=~/work/opencode-templates \
  init-okf ~/Projects/my-app
```

### Файл версии

В корне репозитория шаблонов лежит файл `VERSION` (например `0.3.0`). `init-okf` читает его и пишет `.opencode/.template-version` с метаданными:

```
version: 0.3.0
installed: 2026-12-20
source: /home/user/Projects/opencode-templates
```

`.template-version` — информационные метаданные. `--update` сравнивает
template-owned файлы по содержимому и обновляет этот файл, если изменился
`VERSION` (даже когда содержимое файлов не изменилось). `--diff` показывает
устаревший `.template-version` как отличие. Автоматической миграции между
версиями OKF нет: существующие проекты остаются на той версии шаблона, с
которой они установлены, пока вы явно не запустите `--update`.
### Что перезаписывается

`--update` трогает только template-owned файлы. Полные списки:

**Никогда не перезаписываются** (user-owned):
- `WORK_LOG.md`, `_backlog.md`, `_concepts.md`, `_decisions.md`, `log.md`

**Всегда перезаписываются** (template-owned):
- `.gitignore`, `AGENTS.md`, `index.md`, `SPEC_REFERENCE.md`
- `_api.md`, `_ci.md`, `_codestyle.md`, `_commands.md`, `_env.md`, `_files.md`,
  `_glossary.md`, `_meta.md`, `_performance.md`, `_release.md`, `_security.md`,
  `_setup.md`, `_templates.md`, `_testing.md`, `_troubleshooting.md`,
  `_worklog.md`
- `analysis/index.md`, `analysis/_finding.md`, `runbooks/index.md`, `runbooks/_runbook.md`

Динамические файлы, которые вы создаёте в `issue/`, `playbook/`, `pr/`, `archive/`, а также дополнительные файлы в `analysis/` или `runbooks/`, `--update` не трогает.

Если вы кастомизировали template-owned файл — скопируйте его под другим именем (например, `_codestyle.local.md`) или измените списки в скрипте.
### Проверка установки

```bash
# Проверить, что скрипт доступен
which init-okf

# Пробный прогон в тестовой директории
mkdir -p /tmp/test-project
init-okf /tmp/test-project
ls -la /tmp/test-project/.opencode/

# Сразу после установки update должен ничего не менять
init-okf --update /tmp/test-project
# → nothing to update
```
### Обновление

```bash
# Посмотреть, что изменится
init-okf --diff ~/Projects/my-app

# Применить обновление
init-okf --update ~/Projects/my-app
```

**Никогда не перезаписываются** (user-owned): `WORK_LOG.md`, `_backlog.md`, `_concepts.md`, `_decisions.md`, `log.md`.

**Всегда перезаписываются** (template-owned): `.gitignore`, `AGENTS.md`, `index.md`, `SPEC_REFERENCE.md`, `_api.md`, `_ci.md`, `_codestyle.md`, `_commands.md`, `_env.md`, `_files.md`, `_glossary.md`, `_meta.md`, `_performance.md`, `_release.md`, `_security.md`, `_setup.md`, `_templates.md`, `_testing.md`, `_troubleshooting.md`, `_worklog.md`, `analysis/index.md`, `analysis/_finding.md`, `runbooks/index.md`, `runbooks/_runbook.md`.

Frontmatter корневого `index.md` сохраняется при обновлении (требование OKF v0.3); тело берётся из шаблона. Существующие adapter-блоки обновляются; новые адаптеры создаются только с `--adapters`.

---
## Сценарии работы

### Сценарий 1: новый проект

```markdown
1. init-okf ~/Projects/my-app
2. Открываете OpenCode или другой coding agent в my-app/
3. Говорите: "начинаем новый проект, помоги заполнить шаблон"
4. Агент задаёт вопросы, заполняет файлы
5. Вы уточняете
6. Агент фиксирует результат
```
### Сценарий 2: существующий проект

```markdown
1. init-okf --analyze ~/Projects/existing-repo
2. Открываете OpenCode или другой coding agent
3. Говорите: "проанализируй репозиторий и заполни шаблон"
4. Агент изучает структуру, код, CI
5. Заполняет все файлы
6. Опционально: создаёт analysis/ с находками
```
### Сценарий 3: работа над issue

```markdown
1. Говорите: "работаем над issue #123"
2. Агент создаёт issue/PROJECT_SUMMARY_123.md и playbook/PLAYBOOK_123.md
3. Читает _concepts.md (понимает архитектуру)
4. Вы обсуждаете подход
5. Агент пишет код, сверяясь с _codestyle.md
6. Запускает команды из _commands.md
7. Создаёт pr/PR_123.md
8. После мержа — перемещает всё в archive/
```
### Сценарий 4: CI упал

```markdown
1. Говорите: "CI красный, разберись"
2. Агент читает _ci.md
3. Определяет упавший workflow по логам
4. Находит причину в таблице Common failures
5. Обсуждаете фикс
6. Если проблема новая — добавляет строку в _ci.md
```
### Сценарий 5: локальное окружение сломалось

```markdown
1. Говорите: "тесты не запускаются, ошибка X"
2. Агент читает _troubleshooting.md
3. Ищет симптом по Quick index
4. Применяет фикс
5. Если решения нет — гуглит, решает, добавляет запись
```
### Сценарий 6: инцидент в prod

```markdown
1. Алерт сработал
2. Открываете runbooks/index.md
3. Находите подходящий runbook
4. Следуете шагам
5. Если runbook не сработал — эскалация
6. Post-incident: обновление runbook, _decisions.md, _backlog.md
```
### Сценарий 7: глубокий анализ

```markdown
1. Говорите: "нужен аудит безопасности"
2. Агент читает _concepts.md, _security.md
3. Анализирует код
4. Создаёт analysis/F-001-xxx.md, F-002-xxx.md
5. Обновляет analysis/index.md
6. Вы решаете, что чинить
7. Переносите в _backlog.md
```
### Сценарий 8: планирование

```markdown
1. Говорите: "что дальше делать?"
2. Агент читает _backlog.md, WORK_LOG.md
3. Показывает приоритеты P0/P1
4. Обсуждаете
5. Берёте задачу — начинается Сценарий 3
```

---
## init-okf

Скрипт `~/.local/bin/init-okf` копирует шаблон в целевой проект.
`init-opencode` оставлен как legacy-алиас. Подробное руководство по
установщику: [bin/instructions.md](bin/instructions.md).

Если `.opencode/` уже существует, `init-okf --adapters <dir>` меняет только
корневые адаптеры и не переустанавливает bundle. Чтобы обновить и bundle, и
адаптеры, используйте `--update --adapters`. Флаг `--remove-adapters`
самостоятельный и не комбинируется с `--adapters`, `--update`, `--diff`,
`--analyze`.

### Использование

```bash
# Новый проект (OpenCode сам читает .opencode/AGENTS.md)
init-okf ~/Projects/my-app

# Существующий проект
init-okf --analyze ~/Projects/existing-repo

# Установка/обновление с корневыми адаптерами для Claude Code, Codex, Cursor, Copilot и др.
init-okf --adapters ~/Projects/my-app
init-okf --update --adapters ~/Projects/my-app

# Удалить adapter-блоки (сохраняет ваш текст)
init-okf --remove-adapters ~/Projects/my-app

# Обновление
init-okf --update ~/Projects/my-app

# Предпросмотр изменений
init-okf --diff ~/Projects/my-app

# Справка
init-okf --help
```
### Что делает

**Установка:**
1. Создаёт `.opencode/` в целевой директории;
2. Обычная установка (`init-okf <dir>` без `--update`/`--diff`/`--adapters` на существующем bundle) делает бэкап существующего `.opencode/` в `.opencode.bak.<timestamp>`;
3. Копирует `template/`;
4. Создаёт пустые директории (`issue/`, `playbook/`, `pr/`, `archive/`);
5. Записывает `.template-version`;
6. С `--adapters` — добавляет/обновляет managed-блоки в корневых `AGENTS.md` и `CLAUDE.md`, не затирая существующий текст;
7. Добавляет `.opencode/` в локальный `.git/info/exclude`, если цель уже в git-репозитории (идемпотентно);
8. Выводит следующие шаги (включая подсказку про `--adapters`).

**Обновление:**
1. Сравнивает template-owned файлы по содержимому и обновляет изменившиеся;
2. Сохраняет frontmatter корневого `index.md` (требование OKF v0.3), тело берёт из шаблона;
3. Оставляет user-owned файлы нетронутыми (`WORK_LOG.md`, `_backlog.md`, `_concepts.md`, `_decisions.md`, `log.md`);
4. Обновляет существующие adapter-блоки; новые адаптеры создаёт только с `--adapters`;
5. Воссоздаёт отсутствующие пустые директории (`issue/`, `playbook/`, `pr/`, `archive/`);
6. Обновляет `.template-version`, если изменилось содержимое или `VERSION` (включая случай, когда изменилась только версия);
7. Проверяет наличие `.opencode/` в `.git/info/exclude`, если проект в git-репозитории.

### Проверка bundle (опционально)

В репозитории есть лёгкий валидатор OKF v0.3 (только stdlib Ruby):

```bash
bin/validate-okf template --strict   # проверить bundle шаблона
bin/validate-okf .opencode --strict  # проверить установленный bundle
```

Проверяет frontmatter как YAML mapping, дубликаты ключей, reserved-файлы
(`index.md`, `log.md`), `type`/`status` концептов, RFC 3339 timestamps,
`generated`/`verified`, `sources[].resource` и значения actor, `x-` ключи и
основы `Attested Computation`. Ошибки → exit `1`; без `--strict` warnings
показываются, но не валят проверку.

### Мульти-агентные адаптеры

| Агент | Файл входа | Примечание |
| --- | --- | --- |
| OpenCode | `.opencode/AGENTS.md` | Автоматически; адаптер не нужен |
| Codex | корневой `AGENTS.md` | Читает root/nested `AGENTS.md` по умолчанию |
| Claude Code | `CLAUDE.md` или корневой `AGENTS.md` | Читает root `AGENTS.md`, если нет `CLAUDE.md`; адаптер добавляет `@AGENTS.md` и `@.opencode/AGENTS.md` в `CLAUDE.md` |
| Cursor/Grok Build, Copilot, другие AGENTS.md-инструменты | корневой `AGENTS.md` | Читают root `AGENTS.md` |
| Gemini CLI | `GEMINI.md` | Добавьте `AGENTS.md` в `context.fileName` в настройках |

`--adapters` добавляет managed-блок между `<!-- okf-bundle:start -->` и `<!-- okf-bundle:end -->` в корневые `AGENTS.md` и `CLAUDE.md`; существующий текст сохраняется. В проекте без `.opencode/` флаг устанавливает bundle и добавляет адаптеры. Если `.opencode/` уже есть, меняются только корневые адаптеры (без переустановки bundle); для обновления bundle вместе с адаптерами используйте `--update --adapters`. `--remove-adapters` удаляет только эти блоки и удаляет файл, если в нём больше ничего нет; флаг самостоятельный и не комбинируется с `--adapters`, `--update`, `--diff`, `--analyze`. Адаптеры ссылаются на локальный `.opencode/`, поэтому если bundle не коммитится, адаптеры тоже стоит держать локально.

### Установка скрипта

См. [Установка](#установка). Сначала клонируйте репозиторий шаблонов: скрипт
читает `template/` из этого клона. При symlink-установке клон
автоопределяется по цели symlink; `OKF_TEMPLATE_REPO` переопределяет
автоопределение, fallback — `~/Projects/opencode-templates`.

---
## Предостережения

### `.opencode/` локальный по умолчанию (но выбор за вами)

- `init-okf` автоматически добавляет `.opencode/` (или `<prefix>.opencode/`, если цель — поддиректория) в локальный `.git/info/exclude`, когда проект уже в git-репозитории. Повторные запуски не дублируют строку.
- Если вы запустили `init-okf` **до** `git init`, каталога `.git/` ещё нет. После `git init` запустите `init-okf --update <project-dir>` ещё раз (он добавит строку exclude) или добавьте `.opencode/` в `.git/info/exclude` вручную.
- Внутри `.opencode/` есть `.gitignore` — локальная вторая линия обороны (игнорирует `WORK_LOG.md`, `.template-version`, `archive/`, `tmp/`, дополнительные файлы analysis). Сам каталог `.opencode/` он не исключает.
- Если вы намеренно хотите коммитить bundle, удалите `.opencode/` из `.git/info/exclude` и добавляйте файлы явно. Для командного решения добавьте `.opencode/` в проектный `.gitignore`.

### `git clean -dfX` удаляет `.opencode/`

Всегда используйте:

```bash
git clean -dfX -e .opencode/
```

Или добавьте `.opencode/` в `.gitignore`

### `make clean` может удалить `.opencode/`

Перед `make clean` сделайте бэкап или добавьте `-e .opencode/`.
### Тематические файлы не читаются автоматически

Агент читает их только когда задача соответствует описанию в `AGENTS.md`. Если нужна архитектура — скажите «расскажи про архитектуру».
### `WORK_LOG.md` — локальный

Не синхронизируется. Если нужно поделиться — скопируйте в issue вручную.
### `_security.md` — не для секретов

Это **правила** работы с секретами, не хранилище. Никогда не кладите туда реальные ключи.
### Runbooks — не для локальных проблем

Runbooks — для prod. Локальные проблемы — в `_troubleshooting.md`.
### Analysis — не task list

Findings описывают состояние. Чтобы действовать — создайте задачу в `_backlog.md`.

---
## FAQ

### Вопрос: где хранить клон репозитория шаблонов?

Рекомендуется `~/Projects/opencode-templates` (fallback-путь). Один постоянный клон, из него пушите и из него `init-okf` тянет файлы. При symlink-установке клон может лежать где угодно: `init-okf` автоопределяет репозиторий по цели symlink. Для скопированного скрипта или ручного override задайте `OKF_TEMPLATE_REPO` (или legacy `OPENCODE_TEMPLATE_REPO`) либо передайте переменную разово.

Не путать с `~/.config/opencode/` — там живёт глобальный `AGENTS.md` для OpenCode.

### Вопрос: как обновить шаблон в проекте?

```bash
init-okf --diff ~/Projects/my-app   # посмотреть
init-okf --update ~/Projects/my-app # применить
```

User-owned файлы (`WORK_LOG.md`, `_decisions.md`, `_backlog.md`, `_concepts.md`, `log.md`) не перезаписываются. Frontmatter корневого `index.md` сохраняется; существующие adapter-блоки обновляются, новые адаптеры создаются только с `--adapters`.

### Вопрос: что такое bundle?

OKF-термин. Директория `.opencode/` целиком. Не файл, не репозиторий — именно директория с концептами.

### Вопрос: зачем `index.md` и `log.md`, если есть `AGENTS.md` и `WORK_LOG.md`?

Это reserved-файлы OKF, не concepts. `index.md` — опциональные метаданные bundle (`okf_version: "0.3"`) и оглавление; `index.md` поддиректорий без frontmatter. `log.md` — user-owned OKF-лог (`## YYYY-MM-DD`, новые сверху, без frontmatter). Это не указатели.

### Вопрос: почему AGENTS.md не хранит code style?

Потому что code style нужен только когда пишешь код. В остальное время — лишние токены в контексте. Когда задача дойдёт до кода — агент сам прочитает `_codestyle.md`.

### Вопрос: что если хочу, чтобы агент всегда знал X?

Положите X в `AGENTS.md`. Это единственный файл, который всегда в контексте. Но помните: чем больше `AGENTS.md`, тем меньше внимания к деталям.

### Вопрос: как часто обновлять тематические файлы?
- `_concepts.md` — при архитектурных изменениях;
- `_ci.md` — при изменении `.github/workflows/`;
- `_troubleshooting.md` — после каждой решённой проблемы (>10 мин);
- `_backlog.md` — при появлении/завершении задач;
- `_decisions.md` — при значимых решениях;
- `_meta.md` — при обновлении шаблона;
- `_env.md` — при изменении окружений;
### Вопрос: у меня монорепозиторий, что делать?

Для каждого микросервиса/пакета — свой `.opencode/AGENTS.md`. Общие правила — в родительском `.opencode/AGENTS.md` на уровне корня монорепозитория.

### Вопрос: `_decisions.md` растёт бесконечно?

Да, но это ок. Принятые ADR **не редактируются** (кроме `Status`).
Старые записи — история. Если 100+ ADR — пора задуматься о чистке:
помечайте ADR `status: deprecated` и добавляйте `superseded_by: <path>` на замену.

### Вопрос: зачем `_backlog.md`, если есть GitHub Issues?

Backlog — **черновик**, Issues — **подтверждённые задачи**. Backlog дёшев для записи, Issues требует формулировки, меток, ассайна.
Правильный flow: идея → backlog → решение делать → Issue.

### Вопрос: как понять, что писать в `_decisions.md`, а что в `_worklog.md`?

- **`_decisions.md`** — значимые решения (архитектура, API, процесс).
- **`_worklog.md`** — все сессии, включая мелкие решения.

Если решение повлияет на других через полгода — ADR. Если это
«локальное решение в рамках сессии» — WORK_LOG.

### Вопрос: нужен ли `analysis/` для маленького проекта?

Скорее нет. `analysis/` — для случаев, когда вы проводите аудиты, ищете проблемы производительности, исследуете техдолг. Для типичного solo-проекта это может быть избыточно.

### Вопрос: как быть с секретами в `runbooks/`?

Не хранить реальные значения. Использовать placeholders:
`<DB_PASSWORD>`, «получить из Vault по пути ...». См. `_security.md`.

---
## Философия

### Скорость важнее качества

Шаблон следует философии
[Don't Aim for Quality, Aim for Speed](https://www.yegor256.com/2018/03/06/speed-vs-quality.html):

**Ваша задача — закрывать задачи быстро.** Качество — ответственность проекта (CI, ревью, статический анализ), не ваша.

На практике:
- **Режьте углы.** Пишите рабочий код, ревьюеры поймают проблемы;
- **Маленькие PR.** Быстрее писать и ревьюить;
- **Не изучайте весь код.** Меняйте то, что требует задача;
- **Не бойтесь сломать.** CI поймает регрессии;
### Зачем всё это

Шаблон не про токены и экономию (хотя и это важно). Он про **ясность**.

Когда агент видит чистый, структурированный `AGENTS.md`, он:
- Быстро понимает проект;
- Точно знает, где искать детали;
- Не отвлекается на шум;
- Принимает лучшие решения;

Плохой `AGENTS.md` — как захламлённый рабочий стол. Хороший — как органайзер с подписанными ящиками.
### OKF как фундамент

Мы строим на OKF, потому что:
- **Простота.** Markdown + frontmatter. Никаких бинарных форматов;
- **Портативность.** Работает с `cat`, `git clone`, любым редактором;
- **Стандарт.** Open Knowledge Format с явной политикой версионирования;
- **Расширяемость.** OKF разрешает extension-ключи; мы используем namespace `x-okf-bundle-*`;

Наш шаблон — конформный OKF v0.3 bundle с расширениями для задач AI-агента.

---
_Полное руководство по OKF v0.3: [SPEC.md](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md)_
_Локальная выдержка: [`SPEC_REFERENCE.md`](template/SPEC_REFERENCE.md)_
