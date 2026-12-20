---
type: book
title: "Knowledge Bundles for AI Agents, part II"
description: "A practical guide to OKF and agent-ready codebases"
generated:
  by: human:author
  at: 2026-09-23T00:00:00Z
tags: [okf, agents, opencode, guide]
---

# Part II — The files

_В [Part I](../textbook_ru/guide_ru_part_I.md) мы разобрали, зачем нужен bundle, что такое OKF и как работает ленивая загрузка. В Part II — каждый файл bundle по отдельности. Не как справочник «что писать», а как объяснение «почему так»._

_Порядок глав следует логике first-day reading order: от точки входа к служебным файлам._

## Глава 5. AGENTS.md точка входа

### 5.1 Почему этот файл существует

`AGENTS.md` — **единственный** файл, который агент читает при старте сессии, до того как узнает что-либо о проекте. Это точка входа в bundle.

Три роли, которые он выполняет:

1. **Идентификация** Что это за проект? Тип, стек, назначение

2. **Навигация** Какой файл читать при какой задаче

3. **Контракт** Какие правила действуют (build, CI, license, workflow)

Если `AGENTS.md` плохой — всё остальное в bundle теряет смысл. Агент не будет читать `_concepts.md`, если не поймёт по `AGENTS.md`, на пример что проект — Ruby-gem и в нём есть архитектура.

### 5.2 Что AGENTS.md — НЕ ...

Пять соблазнов, которых надо избежать.

==**Соблазн 1: энциклопедия**== «Давайте опишем всё, чтобы агент точно знал». Результат — 500 строк, из которых 50 нужны. Мы уже разбирали эту проблему в главе 1

==**Соблазн 2: дублирование reference files**== «Положу-ка я сюда краткое содержание `_concepts.md`». Результат — рассинхрон. Обновляете `_concepts.md`, забываете про AGENTS.md. Через месяц они противоречат друг другу.

==**Соблазн 3: changelog**== «Добавлю сюда, что мы сделали в последней сессии». Для этого есть `WORK_LOG.md`, не путайте.

==**Соблазн 4: правила кодирования**== «Пишем тесты с RSpec, SPDX headers обязательны». Это в `_codestyle.md`. Правила нужны, только когда пишете код.

==**Соблазн 5: TODO-список**== «Надо сделать X, Y, Z». Это в `_backlog.md`.

**Правило:** если информацию можно вынести в тематический файл — выносите. В AGENTS.md остаётся только то, что нужно **всегда**, вне зависимости от задачи.

### 5.3 Анатомия

Минимальный `AGENTS.md` состоит из пяти частей:

```markdown
1. Frontmatter ← метаданные
2. Overview ← что за проект
3. Key components ← краткая карта
4. Issue workflow ← как работать с задачами
5. Reference files ← навигация по bundle
6. Footer ← наследование правил
```

Разберём каждую.

### 5.4 Frontmatter

```yaml
---
type: project-context
title: "<org>/<repo>"
description: "<one-line description>"
resource: "<repo-url>"
generated:
  by: human:<id>
  at: 2026-09-21T10:30:00Z
tags: [<language>, <type>]
---
```

**Почему `type: project-context`:** это значение из нашего словаря. Оно говорит агенту: «перед тобой контекст проекта, а не что-то другое». Если вы назовёте тип иначе — `agents`, `context`, `project` — тоже сработает, но потеряется консистентность с другими файлами bundle.

**Почему `title` в формате `<org>/<repo>`:** это универсальный идентификатор проекта. Работает и для GitHub, и для GitLab, и для приватных хостингов. Плюс — сразу видно, о чём речь.

**Почему `resource`:** это ссылка на канонический источник. Полезно, если bundle уедет из проекта — можно будет вернуться к первоисточнику.

**Почему `generated`:** агент по нему понимает актуальность. `by` — идентификатор создателя: `human:<id>`, `team:<id>`, `process:<id>` или `<producer>/<version>` (например `reference_agent/gemini-2.5-pro`); `agent:<model-name>` — не OKF-схема. `at` — RFC 3339 date-time с offset (`2026-09-21T10:30:00Z`) или date-only. Если файл не менялся год — возможно, устарел.

**Почему `tags`:** для фильтрации. Если у вас несколько проектов, можно искать «все Ruby-gem'ы».

### 5.5 Overview

```markdown
## Overview

- **Type:** gem
- **Stack:** Ruby 3.3, RSpec, RuboCop
- **Build:** bundle exec rake
- **CI:** 3 CI workflows (GitHub Actions)
- **License:** MIT
  **First time here?** Start with [_setup.md](_setup.md) to get running locally.
```

Пять строк — квинтэссенция проекта. Разберём каждую.

**`Type`** — тип проекта. Универсальные значения: `gem`, `app`, `cli`, `library`, `service`, `doc`, `action`. Можно добавить свой. От типа зависят многие решения: как собирать, как публиковать, какие конвенции применять.

**`Stack`** — технологии. Языки, фреймворки, базы данных. Одна строка через запятую. Не «Ruby on Rails 7.1 with PostgreSQL 16 and Redis 7.2» — это уже описание. Просто: «Ruby 3.3, Rails 7.1, PostgreSQL 16, Redis 7.2».

**`Build`** — одна команда сборки. `bundle exec rake`, `make build`, `npm run build`. Именно **одна**. Если команд несколько — это pipeline, ему место в `_commands.md`.

**`CI`** — количество workflow'ов и платформа. `3 CI workflows (GitHub Actions)`. Число важно: «3» — небольшая проверка, «15» — серьёзный pipeline.

**`License`** — юридическая информация. Влияет на SPDX-шапки в `_codestyle.md`. Если тут `MIT`, а в шапках `Apache-2.0` — баг.

**`**First time here?**`** — callout для новичков. Направляет в `_setup.md`. Мелочь, но экономит время.

### 5.6 Key components

```markdown
### Key components

| Component  | What it does                |
| ---------- | --------------------------- |
| `Parser`   | Parses input files into AST |
| `Renderer` | Renders AST back to text    |
| `CLI`      | Wraps parsing and rendering |
```

3–7 компонентов верхнего уровня. Не всех — только главных.

**Что считается «ключевым»:**

- То, что часто меняется;
- То, что определяет архитектуру;
- То, с чем работает большинство задач;

**Чего тут быть не должно:**

- Все файлы проекта (это `_files.md`);
- Утилиты и helpers;
- Тесты;

**Почему отдельная секция, а не таблица reference files:** reference files — про **файлы bundle**. Key components — про **компоненты системы**. Это разные вещи.

### 5.7 Issue workflow

```markdown
## Issue workflow

Every issue follows the same lifecycle. Active files live in `.opencode/`
<!-- prettier-ignore -->
| Stage  | File                           | Purpose                           |
| ------ | ------------------------------ | --------------------------------- |
| Start  | `issue/PROJECT_SUMMARY_<N>.md` | Issue overview, problem, solution |
| Start  | `playbook/PLAYBOOK_<N>.md`     | Strategy, patterns, pitfalls      |
| During | `.opencode/WORK_LOG.md`        | Session-by-session progress       |
| During | [_decisions.md](_decisions.md) | Non-obvious choices worth an ADR  |
| End    | `pr/PR_<N>.md`                 | PR description draft              |
| End    | `.opencode/archive/`           | Move completed files here         |
| Templates and full workflow: [_templates.md](_templates.md)                 |
```

Эта секция — **карта процесса**. Не детали (они в `_templates.md`), а именно карта.

**Почему отдельная секция, а не строка в reference files:** workflow — это **процесс**, а не справочный файл. Агент должен понимать жизненный цикл issue, чтобы правильно создавать артефакты.

**Что тут важно:**

- **Пути** (`issue/`, `playbook/`, `pr/`) — агент должен знать, **куда** что класть;
- **Стадии** (Start/During/End) — когда что создавать;
- **Ссылка на `_templates.md`** — где детали;

### 5.8 Reference files table

```markdown
### Reference files (lazy-loaded)

**Onboarding — understanding the project**

| File                         | When to read                          |
| ---------------------------- | ------------------------------------- |
| [_setup.md](_setup.md)       | Getting the project running locally   |
| [_concepts.md](_concepts.md) | Architecture, key patterns, data flow |
| [_glossary.md](_glossary.md) | Unknown domain term                   |

**Daily work — everyday tasks**

| File                           | When to read                  |
| ------------------------------ | ----------------------------- |
| [_templates.md](_templates.md) | Working on an issue           |
| [_worklog.md](_worklog.md)     | Starting/continuing a session |
| ...                            |

**When things break — diagnostics**

| File             | When to read |
| ---------------- | ------------ |
| [_ci.md](_ci.md) | CI fails     |
| ...              |

**Navigation & safety — navigation and safety**

| File                   | When to read                  |
| ---------------------- | ----------------------------- |
| [_files.md](_files.md) | Looking for where things live |
| ...                    |
```

**Самая важная секция файла.** Здесь — вся навигация

**Почему группировка, а не плоский список** Плоский список из 15 строк читается плохо. Группировка по **ситуации** (onboarding, daily, break, navigation) соответствует реальному рабочему циклу.

**Почему «When to read», а не «What's inside»:** агент ищет по **ситуации**, а не по содержанию. «Мне нужна архитектура» → ищет «architecture» в колонке «when». «Мне нужно понять, где файл» → ищет «where things live».

**Почему `(lazy-loaded)` в заголовке:** подсказка, что эти файлы **не загружаются автоматически**. Без неё можно подумать, что они уже в контексте.

### 5.9 Footer

```markdown
---

All shared workflow rules (branch discipline, commits, PR requirements,
mindset) are inherited from `~/.config/opencode/AGENTS.md`
```

OpenCode при старте склеивает `AGENTS.md` со всех уровней иерархии: глобальный + организация + репозиторий. Эта строка говорит: «часть правил — не здесь, они в родительском файле».

**Что обычно живёт в родительском:**

- Branch discipline (как называть ветки);
- Commit conventions (формат сообщений);
- PR requirements (что должно быть в PR);
- Mindset (философия работы);

**Почему эту строку не убрать:** без неё читатель удивляется, почему в `AGENTS.md` нет правил про коммиты. С ней — понимает: «это глобальное, не локальное».

### 5.10 Пример: полный AGENTS.md для gem'а

```markdown
---
type: project-context
title: "acme/json-parser"
description: "A fast JSON parser for Ruby"
resource: "https://github.com/acme/json-parser"
generated:
  by: human:<id>
  at: 2026-09-21T10:30:00Z
tags: [ruby, gem, parser]
---

# Project Context: acme/json-parser

## Overview

- **Type:** gem
- **Stack:** Ruby 4.0.2, RSpec, RuboCop, Racc
- **Build:** bundle exec rake
- **CI:** 3 CI workflows (GitHub Actions)
- **License:** MIT

**First time here?** Start with [_setup.md](_setup.md)

### Key components

| Component  | What it does              |
| ---------- | ------------------------- |
| `Lexer`    | Tokenizes input JSON      |
| `Parser`   | Builds AST from tokens    |
| `Renderer` | Converts AST back to JSON |

---

## Issue workflow

Every issue follows the same lifecycle. Active files live in `.opencode/`

| Stage  | File                           | Purpose              |
| ------ | ------------------------------ | -------------------- |
| Start  | `issue/PROJECT_SUMMARY_<N>.md` | Issue overview       |
| Start  | `playbook/PLAYBOOK_<N>.md`     | Strategy, pitfalls   |
| During | `WORK_LOG.md`                  | Session progress     |
| End    | `pr/PR_<N>.md`                 | PR description       |
| End    | `archive/`                     | Move completed files |

Full workflow: [_templates.md](_templates.md)

---

### Reference files (lazy-loaded)

**Onboarding**

| File                         | When to read    |
| ---------------------------- | --------------- |
| [_setup.md](_setup.md)       | Getting started |
| [_concepts.md](_concepts.md) | Architecture    |
| [_glossary.md](_glossary.md) | Unknown term    |

**Daily work**

| File                           | When to read        |
| ------------------------------ | ------------------- |
| [_templates.md](_templates.md) | New issue           |
| [_worklog.md](_worklog.md)     | Session log         |
| [_backlog.md](_backlog.md)     | Planning            |
| [_decisions.md](_decisions.md) | Why — ADR           |
| [_codestyle.md](_codestyle.md) | Writing code        |
| [_commands.md](_commands.md)   | Build/test commands |

**When things break**

| File                                       | When to read |
| ------------------------------------------ | ------------ |
| [_ci.md](_ci.md)                           | CI failed    |
| [_troubleshooting.md](_troubleshooting.md) | Local broken |

**Navigation & safety**

| File                           | When to read     |
| ------------------------------ | ---------------- |
| [_files.md](_files.md)         | Where things are |
| [_env.md](_env.md)             | Environment map  |
| [_security.md](_security.md)   | Secrets          |
| [analysis/](analysis/index.md) | Deep analysis    |
| [_meta.md](_meta.md)           | Bundle meta      |

---

All shared workflow rules are inherited from
`~/.config/opencode/AGENTS.md`
```

Длина — около 75 строк. Это верхняя граница нормы. Основной объём — таблицы, которые агенту легко сканировать.

### 5.11 Частые ошибки

**Ошибка 1: `AGENTS.md` вырос до 200+ строк**

Что-то из этого — не место в `AGENTS.md`. Чаще всего: CI-таблицы, codestyle, полная карта файлов. Проверьте: если информация нужна «только когда пишешь код» — она не в `AGENTS.md`.

**Ошибка 2: нет секции «When to read»**

Таблица reference files без триггеров — просто список файлов. Агент не знает, когда их читать. Всегда заполняйте колонку.

**Ошибка 3: дублирование `_concepts.md`**

«У нас есть Parser, Renderer и Lexer, которые работают так: Parser парсит...» — это уже concepts. В `AGENTS.md` — только таблица Key components, без пояснений.

**Ошибка 4: устаревший License**

`AGENTS.md` говорит `MIT`, а в `LICENSE` — `Apache-2.0`. Баг. Обновляйте при смене.

**Ошибка 5: CI без платформы**

`CI: 3 workflows` — но где? GitHub Actions? GitLab CI? CircleCI? Уточняйте.

**Ошибка 6: `Build` — несколько команд**

`Build: bundle install, bundle exec rake, bundle exec rspec` — это не одна команда, а pipeline. Одна команда: `bundle exec rake`.

**Ошибка 7: нет ссылки на родительский `AGENTS.md`**

Читатель не понимает, где искать правила про коммиты.

**Ошибка 8: reference files в плоском списке**

15 строк без группировки — каша. Группируйте.

**Ошибка 9: links на несуществующие файлы**

Ссылка на `_api.md`, а файла нет. OKF не падает, но пользы ноль. Проверяйте ссылки.

**Ошибка 10: `generated` не обновлён**

Меняли файл месяц назад, дата старая. Агент считает bundle устаревшим.

### 5.12 Упражнение

Откройте свой текущий `AGENTS.md` (или `CLAUDE.md`, или `.cursorrules`). Посчитайте строки.

- **< 40 строк** — отлично, вы уже близко к правильному размеру
- **40–80 строк** — норма, но проверьте: нет ли дублирования
- **80–150 строк** — пора резать. Что можно вынести в reference files?
- **> 150 строк** — вы делаете что-то не так. Разделите на AGENTS.md (ядро) + `_*.md` (детали)

Для каждого блока спросите: «Это нужно **каждой** задаче или только некоторым?» Если только некоторым — это reference file, не `AGENTS.md`.

### 5.13 Что дальше

`AGENTS.md` — точка входа. Теперь разберём файлы, **куда** он направляет. В следующей главе — три файла onboarding: `_setup.md`, `_concepts.md`, `_glossary.md`.

---

## Глава 6. Введение в: `_setup`, `_concepts`, `_glossary`

### 6.1 Почему три файла в одной главе

`_setup.md`, `_concepts.md`, `_glossary.md` — три файла, которые работают вместе, чтобы **ввести нового человека в проект**

Они связаны общей задачей: дать минимальный контекст для старта. Если вы новый разработчик (или агент, впервые работающий с проектом), вы читаете их в этом порядке:

1. `_setup.md` — как поднять проект у себя
2. `_concepts.md` — как он устроен
3. `_glossary.md` — что означают термины

Первые два — обязательны. Третий — только если в проекте есть специфичный жаргон.

### 6.2 `_setup.md` — getting started (приступаем к работе)

#### Зачем

Отвечает на один вопрос: **«Как поднять проект локально с нуля?»**
Сценарий: чистый клон → рабочий dev-стенд.

Кому нужен:

- **Новому разработчику** — первый день в проекте
- **Агенту** — когда проект не запускается и надо понять, чего не хватает
- **Вам через полгода** — когда вернётесь к проекту и забудете, какую версию Ruby ставить

#### Границы

**Что `_setup.md` делает:**

- Список prerequisites
- Пошаговая инструкция: `clone` → `configure` → `db` → `run` → `verify`

**Что НЕ делает:**

| Не его задача                   | Где это               |
| ------------------------------- | --------------------- |
| Архитектура                     | `_concepts.md`        |
| Карта окружений (staging, prod) | `_env.md`             |
| Управление секретами            | `_security.md`        |
| Локальные проблемы              | `_troubleshooting.md` |
| Команды после setup             | `_commands.md`        |

**Главное правило:** `_setup.md` — **только про local**. Всё про staging и prod — в `_env.md`.
Если `_setup.md` начнёт описывать prod, он превратится в свалку и разъедется с `_env.md`. Границы — единственное, что спасает от деградации.

#### Анатомия

````markdown
---
type: setup
title: "Local Setup"
description: "How to get the project running locally from scratch"
generated:
  by: human:<id>
  at: 2026-09-21T10:30:00Z
tags: [setup, onboarding, dev-env]
---

# Local Setup

Scenario: fresh clone → working dev environment
For non-local environments, see [_env.md](_env.md)
For commands after setup, see [_commands.md](_commands.md)

## Prerequisites

| Tool       | Version | Install                 |
| ---------- | ------- | ----------------------- |
| Ruby       | >= 3.3  | rbenv / asdf            |
| PostgreSQL | >= 16   | brew install postgresql |

## 1. Clone and install dependencies

```bash
git clone <repo-url>
cd <repo>
bundle install
```

## 2. Configuration

Local secrets live in `.env` — see [_security.md](_security.md)

| Env var        | Purpose               | Default | Required |
| -------------- | --------------------- | ------- | -------- |
| `DATABASE_URL` | PostgreSQL connection | —       | yes      |
| `LOG_LEVEL`    | Logging verbosity     | `info`  | no       |

```bash
cp .env.example .env
# edit .env with local values
```

## 3. Database

```bash
bundle exec rake db:create
bundle exec rake db:migrate
bundle exec rake db:seed
```

## 4. Run

```bash
bundle exec rails server
```

Open <http://localhost:3000>

## 5. Verify

```bash
bundle exec rspec
bundle exec rubocop
```

If something fails, see [_troubleshooting.md](_troubleshooting.md)

## First-day reading order

1. [AGENTS.md](AGENTS.md) — what this project is
2. [_concepts.md](_concepts.md) — how it's built
3. [_codestyle.md](_codestyle.md) — how to write code
4. [_commands.md](_commands.md) — common commands
5. [_files.md](_files.md) — where things live
````

Разберём ключевые решения

**`Scenario: fresh clone → working dev environment.`** — явная формулировка сценария. Агент читает это как условие применимости.

**Две строки `For ... see ...`** — критичны для дисциплины. Они сразу говорят: «здесь только local, остальное — по ссылкам».

**Prerequisites — таблица с версиями.** «Ruby» без версии сломается на 3.3 vs 3.2 для некоторых gem'ов, всегда указывайте диапазон.

**Пять шагов, нумерованные H2.** Нумерация подчёркивает: делай по порядку. Шаги: `clone` → `configure` → `db` → `run` → `verify`.

**Verify — критичный шаг.** Без него новичок не понимает, всё ли получилось. Всегда добавляйте. Тесты и линт — минимальная проверка.

**First-day reading order.** Новичок, закончив `setup`, не знает, что читать дальше. Здесь — рекомендуемый порядок.

**Ссылка на `_troubleshooting.md`.** Если verify упал — идём туда. Замыкает логику.

#### Частые ошибки

**Ошибка 1: смешивание local и staging/prod.** Самая частая. Результат — `_setup.md` и `_env.md`дублируют друг друга и разъезжаются. Правило: **в `_setup.md` — только то, что делается на вашей машине**.

**Ошибка 2: `<tool>` без версии.** «Установите PostgreSQL» — не setup, а пожелание. Всегда версия или диапазон.

**Ошибка 3: секреты в примерах.** `.env.example` не должен содержать реальных ключей. Только placeholder'ы.

**Ошибка 4: пропущен шаг Verify.** Без него новичок не понимает, всё ли получилось.

**Ошибка 5: разные окружения в одном блоке кода.** OSX и Linux — либо отдельные блоки, либо сноски.

**Ошибка 6: нет ссылок на `_troubleshooting.md`.** Если verify упал, читатель не знает, куда идти.

#### Варианты для разных типов проектов

| Тип               | Что варьируется                                               |
| ----------------- | ------------------------------------------------------------- |
| **gem / library** | Обычно нет Database. Verify = `bundle exec rake`              |
| **CLI**           | Обычно нет Database. Run = `<binary> --help`                  |
| **app / service** | Все шаги присутствуют                                         |
| **doc**           | Prerequisites минимальные, Database нет, Run = `mkdocs serve` |

### 6.3 `_concepts.md` — architecture

#### Зачем

Отвечает на вопрос: **«Как устроен проект внутри?»**

Сценарии:

- Перед изменением кода — понять, куда вписаться
- При баге — понять, какие компоненты задействованы
- При оценке влияния — какие части затронет правка
- При онбординге — второй шаг после setup

#### Границы

**Что `_concepts.md` делает:**

- Overview архитектуры
- Key components
- Data flow
- Паттерны, deployment, error handling, testing
-

**Что НЕ делает:**

| Не его задача        | Где это         |
| -------------------- | --------------- |
| Локальный запуск     | `_setup.md`     |
| Список файлов        | `_files.md`     |
| Соглашения кода      | `_codestyle.md` |
| Публичный API        | `_api.md`       |
| Окружения            | `_env.md`       |
| Решения «почему так» | `_decisions.md` |

**Ключевое:** `_concepts.md` описывает **что**, а не **почему**. Почему выбрана такая архитектура — в `_decisions.md` (ADR). Здесь — сухая карта.

#### Анатомия

```markdown
---
type: architecture
title: "acme/json-parser — Architecture"
description: "Lexer-parser-renderer pipeline with streaming support"
generated:
  by: human:<id>
  at: 2026-09-21T10:30:00Z
tags: [architecture, ruby]
---

# Architecture

## Overview

Streaming JSON parser built as a three-stage pipeline: lexer tokenizes
input, parser builds AST, renderer converts AST back to JSON. Supports
input files of any size via incremental reading.

## Key components

| Component      | Purpose                   | Dependencies              |
| -------------- | ------------------------- | ------------------------- |
| `Lexer`        | Tokenizes input JSON      | Uses `StringScanner`      |
| `Parser`       | Builds AST from tokens    | Uses `Lexer`, `AST::Node` |
| `Renderer`     | Converts AST to JSON      | Uses `AST::Node`          |
| `StreamReader` | Reads files incrementally | —                         |

## Data flow

[File] → [StreamReader] → [Lexer] → [Parser] → [AST] → [Renderer] → [Output]

text

## Key patterns

- **Pipeline** — data flows through stages
- **Decorator** — renderer wraps AST with formatting options
- **Strategy** — parser selects strategy based on input size

## Deployment

- **Type:** RubyGems
- **Entry:** `require 'json/parser'`
- **Env vars:** none

## Error handling

- Lexer errors → `LexerError` exception with position
- Parser errors → `ParserError` with token context
- All errors inherit from `JSON::Parser::Error`

## Configuration

- `JSON::Parser.configure { |c| c.strict_mode = true }` — configuration DSL
- No env vars

## Testing strategy

- **Unit:** RSpec, 95% coverage target
- **Integration:** full pipeline tests on sample files
- **E2E:** benchmarks on real-world JSON files
```

Разберём ключевые решения.

**Overview — 2–3 предложения** «Лифтовая презентация». Что делает, какой стиль (pipeline, monolith, microservices), как компоненты связаны. Если не укладываетесь в 3 редложения — вы выносите детали в другие секции.

**Key components — 3–7** Три колонки: имя, назначение, зависимости. `Dependencies` показывает граф: по ней можно оценить, что затронет изменение.

**Data flow — ASCII-диаграмма** Не обязательна, но полезна. Показывает путь данных. Особенно важно для pipeline и event-driven.

**Key patterns** 2–5 паттернов. Не все, что есть, а те, что **определяют** архитектуру. `Pipeline`, `Decorator`, `Strategy` — примеры.

**Deployment** — как устроен запуск. Для gem — «публикуется на RubyGems». Для app — «Docker/K8s». Полный процесс релиза — в `_release.md`.

**Error handling** — что происходит при сбое. Retries, fallbacks, типы исключений.

**Configuration** — как настраивается. Env vars, DSL, config files.

**Testing strategy** — **стратегия**: что и зачем. Не тактика. Фреймворк и команды — в `_codestyle.md`.

#### Частые ошибки

**Ошибка 1: слишком много компонентов** → Больше 7 — это `_files.md`. В `_concepts.md` — только верхний уровень.

**Ошибка 2: Overview на полстраницы** → Overview — 2–3 предложения.

**Ошибка 3: дублирование с `_files.md`** → Concepts описывает **логические** компоненты, `_files.md` — **физические** файлы.

**Ошибка 4: нет Data flow** → Без неё непонятно, как компоненты связаны во времени. Даже ASCII-стрелки лучше, чем ничего.

**Ошибка 5: Deployment смешан с release** → Deployment — «как запускается». Release — «как выпускается новая версия», это разные вещи.

**Ошибка 6: тесты описаны дважды** → Здесь — стратегия. В `_codestyle.md` — фреймворк и команды.

#### Варианты для разных типов проектов

| Тип     | Особенности                                                                     |
| ------- | ------------------------------------------------------------------------------- |
| **gem** | Data flow линейный. Deployment = RubyGems. Секции Deploy/Config можно сократить |
| **CLI** | Data flow = argv → parse → execute → stdout. Config = flags + env               |
| **app** | Все секции заполнены. Deployment = Docker/K8s                                   |
| **doc** | Key components = главы/разделы. Data flow не нужна                              |

### 6.4 `_glossary.md` — domain language

#### Зачем

Отвечает на вопрос: **«Что означает этот термин?»**
Сценарии:

- Читаешь код, встретил `HoC` — не знаешь, что это.
- В issue упомянули «crawler» — непонятно, компонент это или роль.
- Новый человек встречает жаргон — теряется.

#### Границы

**Что `_glossary.md` делает:**

- Доменные термины проекта
- Аббревиатуры
- Синонимы

**Что НЕ делает:**

| Не его задача                    | Где это                  |
| -------------------------------- | ------------------------ |
| Описание компонентов             | `_concepts.md`           |
| Технические понятия (HTTP, JSON) | Официальная документация |
| Правила безопасности             | `_security.md`           |

**Ключевой принцип:** только **доменные** термины, специфичные для проекта. `HTTP`, `JSON`, `API`— не сюда. Они ищутся в Google за 5 секунд.

**Правило:** если термин ищется в Google за 5 секунд — не включайте.😔😔

#### Анатомия

```markdown
---
type: glossary
title: "Glossary"
description: "Domain-specific terms, abbreviations, and internal jargon"
generated:
  by: human:<id>
  at: 2026-09-21T10:30:00Z
tags: [glossary, domain]
---

# Glossary

Domain terms specific to this project. Not a technical dictionary — for
general concepts (HTTP, JSON, Ruby), use official docs.

## Terms

<!-- prettier-ignore -->
| Term   |  Definition                    | Where it appears                   |
| ------ | ------------------------------ | ---------------------------------- |
|`Order`|Customer's purchase, stored in DB|`app/models/order.rb`,`POST /orders`|
|`Invoice`|Billing document generated from an Order|`app/models/invoice.rb`    |
|`Tenant`|Isolated customer workspace  | `app/models/tenant.rb`                |

## Abbreviations

| Abbr  | Full form                           | Meaning                        |
| ----- | ----------------------------------- | ------------------------------ |
| `HoC` | Hits of Code                        | Metric for git-diff size       |
| `ADR` | Architecture Decision Record        | Format for design decisions    |
| `PII` | Personally Identifiable Information | User data requiring protection |

## Synonyms and aliases

Same entity is called differently in different contexts.
<!-- prettier-ignore -->
| Alias                      | Canonical | Notes                               |
| -------------------------- | --------- | ----------------------------------- |
|`user / client / customer`  |`User` |Code: `User`; UI: "client"; API:customer`|
| `task / job / worker`      | `Job`     | Code: `Job`; UI: "task"             |
```

Разберём ключевые решения

**Три секции: Terms, Abbreviations, Synonyms** → Обычно все три. Но если какой-то нет — удалите.

**Terms — три колонки** → `Where it appears` критична: связывает термин с кодом. Встретил `HoC` в коде → идёшь в глоссарий → видишь, что это из `hoc` gem.

**Definition — 1–2 фразы** → Не абзац. Больше — превращается в энциклопедию.

**Abbreviations — отдельная секция** → У аббревиатуры есть **расшифровка** (full form) и **значение**(meaning). Две разные вещи.

**Synonyms — если реально есть** → Если в коде `User`, в UI «клиент», в API `customer` — фиксируйте. Иначе никто не поймёт, что это одно и то же.

**Canonical — одно имя на проект** → Все альтернативы в таблице. Канонический — обычно тот, что в коде.

#### Частые ошибки

**Ошибка 1: общеизвестные термины** →`HTTP`, `JSON`, `API` — не надо.
**Ошибка 2: дублирование с `_concepts.md`** → «Parser — компонент, который парсит входные данные в 5 этапов...» — это concepts. В глоссарии — «Parser — модуль парсинга, см. `_concepts.md`».
**Ошибка 3: длинные определения** → Абзац вместо 1–2 фраз.
**Ошибка 4: нет колонки `Where it appears`** →Термин без привязки к коду бесполезен.
**Ошибка 5: глоссарий не растёт** → Стоит 5 терминов, а в проекте их 50.
**Ошибка 6: аббревиатуры в Terms** `HoC` в Terms, а не в Abbreviations. Разделяйте.
**Ошибка 7: Synonyms без Canonical** → Перечислили синонимы, но не указали, какой канонический.
**Ошибка 8: определения устарели** Термин поменял значение — глоссарий не обновлён.

### 6.5 Как они связаны

```markdown
_setup.md ─────→ _concepts.md ─────→ _glossary.md
│ │ │
│ │ │
▼ ▼ ▼
"как запустить" "как устроено" "что значит"
```

Три последовательных шага. Не параллельных — **именно последовательных**.

**Первый**: подними проект
**Второй**: пойми, как он устроен
**Третий**: разберись с терминами

**Связи с другими файлами:**

```markdown
_setup.md ─────→ _env.md (non-local environments)
_setup.md ─────→ _security.md (secrets rules)
_setup.md ─────→ _troubleshooting.md (if verify fails)
_concepts.md ──→ _decisions.md (why — ADR)
_concepts.md ──→ _files.md (where files live)
_concepts.md ──→ _release.md (how releases work)
_concepts.md ──→ _api.md (public API)
_glossary.md ──→ _concepts.md (term → component)
_glossary.md ──→ _files.md (term → file)
```

### 6.6 First-day reading order

Порядок, рекомендованный новому разработчику (или агенту, впервые работающему с проектом):

1. **`AGENTS.md`** — что за проект
2. **`_setup.md`** — как запустить
3. **`_concepts.md`** — как устроен
4. **`_codestyle.md`** — как писать код
5. **`_commands.md`** — основные команды
6. **`_files.md`** — где что лежит

`_glossary.md` не в списке — его читают **по мере необходимости**, когда встречают незнакомый термин.

Этот порядок зафиксирован в `_setup.md` (секция First-day reading order). Почему именно так:

- **AGENTS.md** — сначала понять, о чём вообще речь
- **`_setup.md`** — потом поднять проект, без рабочего окружения остальное бессмысленно
- **`_concepts.md`** — потом понять архитектуру
- **`_codestyle.md`** — потом узнать, как писать код в этом проекте
- **`_commands.md`** — потом освоить команды
- **`_files.md`** — потом разобраться, где что лежит

`_glossary.md` — не в линейном порядке. Это **справочник**, а не учебник.

### 6.7 Частые ошибки (все три файла)

**Ошибка 1: `_setup.md` смешан с `_env.md`** Local и staging/prod в одном файле — рассинхрон.
**Ошибка 2: `_concepts.md` без Data flow** Компоненты перечислены, но как они связаны — неясно.
**Ошибка 3: `_glossary.md` с `HTTP` и `JSON`** Общеизвестные термины.
**Ошибка 4: дублирование между файлами** `_concepts.md` описывает компоненты, `_glossary.md` тоже. Разделяйте: concepts — «что и как», glossary — «что значит».
**Ошибка 5: слишком длинные** `_setup.md` — 100 строк норма. 300 — уже руководство. `_concepts.md` — 80 строк норма. `_glossary.md` — 40 строк норма.
**Ошибка 6: `generated` не обновляется** Файлы устаревают.
**Ошибка 7: ссылки на несуществующие файлы** Проверяйте.

### 6.8 Упражнение

Возьмите свой проект. Ответьте на вопросы:

1. **Может ли новый человек поднять проект за час**, имея только `_setup.md` и репозиторий? Если нет — что пропущено?
2. **Можете ли вы объяснить архитектуру за 2 минуты**, не открывая код? Если нет — `_concepts.md` слабый.
3. **Есть ли в проекте жаргон**, который вы объясняете каждому новому человеку? Если да — этому место в `_glossary.md`.
4. **Все три файла обновлены за последние 3 месяца?** Если нет — проверьте `generated.at`.
5. **Ссылки между файлами работают?** Кликните по каждой.

### 6.9 Что дальше

Мы разобрали три файла onboarding. В следующей главе — **daily work**: `_templates`, `_worklog`, `_backlog`, `_decisions`, `_codestyle`, `_commands`. Это шесть файлов, которые вы используете каждый день.

## Глава 7. Ежедневная работа: `_templates`, `_worklog`, `_backlog`, `_decisions`, `_codestyle`, `_commands`

### 7.1 Почему шесть файлов в одной главе

Эти шесть файлов объединены одним признаком: **вы открываете их почти каждый день**.

- Начинаете issue → `_templates.md`
- Пишете сессию → `_worklog.md`
- Планируете → `_backlog.md`
- Принимаете решение → `_decisions.md`
- Пишете код → `_codestyle.md`
- Нужна команда → `_commands.md`

Это не onboarding (один раз) и не diagnostics (когда что-то сломалось). Это **ежедневный рабочий цикл**.
Порядок разбора — по логике issue lifecycle: как начинается работа, как ведётся, как завершается.

### 7.2 `_templates.md` — issue and PR forms

#### Зачем

Отвечает на вопрос: **«В каком формате оформлять работу над issue?»**

Сценарии:

- Начинаете новую issue — берёте шаблон `PROJECT_SUMMARY` и `PLAYBOOK`
- Пишете PR — берёте шаблон описания
- Завершаете issue — знаете, куда перемещать файлы

`_templates.md` — **каталог форм**, а не инструкция по процессу. Процесс — в `AGENTS.md` (секция Issue workflow).

#### Границы

| Не его задача        | Где это                            |
| -------------------- | ---------------------------------- |
| Жизненный цикл issue | `AGENTS.md`, секция Issue workflow |
| Хронология сессий    | `_worklog.md`                      |
| Значимые решения     | `_decisions.md`                    |
| Правила ревью        | `~/.config/opencode/AGENTS.md`     |
| Список будущих задач | `_backlog.md`                      |

**Ключевое разграничение:**

| `AGENTS.md`                             | `_templates.md`                |
| --------------------------------------- | ------------------------------ |
| **Карта**: какие файлы, в каком порядке | **Формы**: что писать в каждом |
| «Создай `issue/PROJECT_SUMMARY_123.md`» | «Вот что должно быть внутри»   |

#### Три шаблона

`_templates.md` содержит три формы:

1. **PROJECT_SUMMARY** — фиксация issue: что, зачем, как;
2. **PLAYBOOK** — стратегия решения;
3. **PR description** — описание pull request;

Плюс секцию **Lifecycle** — краткое напоминание, куда что класть

#### Анатомия PROJECT_SUMMARY

```markdown
---
type: project-summary
x-okf-bundle-issue: "#123"
title: "Add JSON parser"
status: draft
x-okf-bundle-state: in-progress
generated:
  by: human:<id>
  at: 2026-09-21T10:30:00Z
tags: [feature, parser]
---

# Project Summary: #123 Add JSON parser

## Issue Overview

[Issue link], one-line description

## Problem

What needs to be done and why. The problem statement matters more than
its solution — a well-formulated problem is half the fix.

## Solution

How it was resolved, which files changed

## Verification

- [ ] `bundle exec rubocop` — 0 offenses
- [ ] `bundle exec rspec` — all pass
- [ ] `bundle exec rake build` — passes
- [ ] Manual: parse 10MB file, measure time

## Key Discoveries

What was learned, insights worth remembering

## Files Changed

| File                  | Change               |
| --------------------- | -------------------- |
| `lib/parser.rb`       | Added streaming mode |
| `spec/parser_spec.rb` | 5 new tests          |

## References

- [1] [Issue #123](url)
```

Разберём ключевые решения.

**Frontmatter с `issue: "#123"`** `#` в YAML — комментарий, поэтому номер в кавычках. Это типичная ошибка.
**`status`** — три состояния: `draft`, `in-progress`, `completed`. Меняется по ходу.
**`Problem` важнее `Solution`** Хорошо сформулированная проблема — половина решения. Плохо сформулированная — источник переделок.
**`Key Discoveries`** — что узнали в процессе. Не «что сделали» (Solution), а «какие знания приобрели». Через полгода эти заметки сэкономят время. Также — материал для `_decisions.md`.
**`Verification` — чекбоксы** `- [ ]` рендерится как checkbox. Визуально показывает статус. GitHub тоже поддерживает.
**`Files Changed` дублирует `git diff`** Да, но с пояснениями. `git diff` показывает **что**, но не **зачем**.

#### Анатомия PLAYBOOK

````markdown
---
type: playbook
x-okf-bundle-issue: "#123"
title: "Add JSON parser"
status: draft
x-okf-bundle-state: in-progress
generated:
  by: human:<id>
  at: 2026-09-21T10:30:00Z
tags: [feature, parser]
---

# Playbook #123: Add JSON parser

## Context

Brief problem description, why this approach

## Strategy

Step-by-step plan:

1. Write Lexer for tokenization
2. Build Parser on top of Lexer
3. Add streaming mode for large files
4. Write benchmarks

## Patterns Used

Which patterns applied: pipeline, decorator, strategy

## Known Pitfalls

What to watch out for:

- Streaming requires buffering — don't load whole file
- AST nodes must be immutable

## Verification Commands

```bash
bundle exec rspec spec/parser_spec.rb
bundle exec rake benchmark
```

## References

- [1] [Design doc](url)
````

**`Context` ≠ `Problem`** → Context — «почему такой подход». Problem (в PROJECT_SUMMARY) — «что болит». Разные углы.

**`Strategy` — 3–7 шагов** → Больше — вы декомпозируете задачу, а не описываете стратегию.

**`Patterns Used`** — конкретные паттерны для этой задачи. Связь с `_concepts.md`, где общие паттерны проекта.

**`Known Pitfalls` — самая ценная секция** → Если её нет — вы либо не думали о рисках, либо не знаете проект

**`Verification Commands`** — команды для проверки **этой задачи**. Не общие (они в `_commands.md`), а специфичные.

#### Анатомия PR description

```markdown
---
type: pr
x-okf-bundle-issue: "#123"
title: "Add JSON parser"
status: draft
x-okf-bundle-state: in-review
---

## Description

What was changed and why, 2-3 sentences

## Related Issue

Fixes #123

## Changes

| File            | Change               |
| --------------- | -------------------- |
| `lib/parser.rb` | Added streaming mode |

## Verification

- [ ] Build passes
- [ ] Tests pass
- [ ] Lint passes
- [ ] No unrelated changes

## Notes for Reviewers

What to check especially carefully

## References

- [1] [Related discussion](url)
```

**`Fixes #123`** — магическое слово GitHub. При мерже PR автоматически закроет issue #123. Для GitLab — `Closes #N`. Если PR не закрывает issue полностью — `Related to #N`.

**Checklist без HoC** В старых версиях был `HoC ≤ 133`. Это мнение, не универсальная практика, оставлено как пример.

**`No unrelated changes`** — критично, ревьюер сразу видит, что PR атомарный.

**Frontmatter на GitHub** Если копируете шаблон прямо в GitHub PR — YAML будет виден как текст. Убирайте вручную или оборачивайте в `<!-- -->`.

#### Lifecycle

Краткая секция в конце файла:

```markdown
## Lifecycle

1. **Start** — create `issue/PROJECT_SUMMARY_<N>.md` and
   `playbook/PLAYBOOK_<N>.md` from templates above
2. **During** — update both as work progresses; log sessions in
   `WORK_LOG.md`; record significant decisions in `_decisions.md`
3. **End** — create `pr/PR_<N>.md`; open the PR with the description;
   after merge, move all three files to `archive/`
```

Почему дублирует `AGENTS.md`? Потому что `_templates.md` должен быть **самодостаточным**. Читатель не должен прыгать между файлами.

#### Частые ошибки

**Ошибка 1: слишком длинный PROJECT_SUMMARY** Description на полстраницы — это не summary. Стремитесь к 30–50 строкам.

**Ошибка 2: PLAYBOOK без Known Pitfalls** Если не указали грабли — либо не думали, либо задача тривиальна

**Ошибка 3: `Fixes #N` для PR, который не закрывает issue** Используйте `Related to #N`

**Ошибка 4: Frontmatter в GitHub PR** Убирайте вручную

**Ошибка 5: HoC в checklist** Мнение, не универсально

### 7.3 `_worklog.md` — session memory

#### Зачем

Отвечает на вопрос: **«Что мы делали в прошлой сессии?»**

Это **мета-файл**: инструкция для `WORK_LOG.md`. `WORK_LOG.md` входит в шаблон как seed и заполняется по ходу сессий.

#### `_worklog.md` vs `WORK_LOG.md`

| `_worklog.md`              | `WORK_LOG.md`                   |
| -------------------------- | ------------------------------- |
| Шаблон и правила           | Сами записи                     |
| В шаблоне как seed         | Локально, не коммитится по умолчанию |
| Не меняется                | Растёт с каждой сессией         |
| Копируется во все проекты  | Уникален для проекта            |

#### Анатомия записи

```markdown
## 2026-09-21

### Session 47 — Add streaming mode

<!-- prettier-ignore -->
| #   | What             | Files                    | Status | Complexity  |
| --- | ---------------- | ------------------------ | ------ | ----------- |
| 123 | Streaming parser | `lib/parser.rb`, `spec/` | merged | medium      |
| **Decision:** Used decorator for renderer. Alternative — separate class, |
| but would duplicate formatting logic.                                    |
| **Problem:** Streaming required buffering; initial approach loaded whole |
| file. Fixed with `Enumerator`.                                           |
| **Next:** Benchmark on 100MB file, then open PR.                         |

---
```

**Структура:**

- **`## YYYY-MM-DD`** — H2 для даты;
- **`### Session N — title`** — H3 для сессии, номер сквозной;
- **Таблица** — что делали;
- **`Decision`** — неочевидные решения;
- **`Problem`** — что пошло не так и как решили;
- **`Next`** — что делать дальше;
- **`---`** — разделитель;

**Три обязательные секции:** Decision, Problem, Next. Даже если пишете `—`, оставляйте секцию — она напоминает, что нужно подумать.

#### Trivial sessions

Для мелких сессий таблица избыточна. Упрощённый формат:

```markdown
## 2026-09-21

### Session 48 — Typo fix

Fixed typo in README.
**Next:** Continue issue #123.
---
```

Без таблицы, просто параграф.

#### Правила

Из `_worklog.md`:

> - **Newest first** Insert new entries right after the intro, before  
>   the first `## <date>` heading;
> - **One entry per session**;
> - **Log:** PRs, CI fixes, discoveries, blockers, decisions;
> - **Note WHY,** not just what;
> - **Link, don't duplicate**;
> - Significant decisions → `_decisions.md`;
> - Future tasks → `_backlog.md`;
> - Issue details → `issue/PROJECT_SUMMARY_<N>.md`;
> - **Local only** Never committed;

**Правило «Newest first»** — самое важное. Нарушение = каша. Вставка идёт **после intro, перед первым `## <date>`**. Не в конец файла.

**Правило «Link, don't duplicate»** — против разъезда. Если что-то дублируется — ставьте ссылку.

#### Частые ошибки

**Ошибка 1: `cat >> WORK_LOG.md`** Добавляет в **конец**. Правило — «newest first». Нужно вставлять после intro.

**Ошибка 2: разнобой в `type`** `worklog` vs `work-log`. Приводите к одному.

**Ошибка 3: нет `Next`** Через месяц непонятно, где остановились.

**Ошибка 4: таблица для тривиальной сессии** «Исправил опечатку» в таблице с колонками Files/Complexity — абсурд.

**Ошибка 5: значимые решения только в WORK_LOG** Если решение архитектурное — оно в `_decisions.md`. В WORK_LOG — короткая ссылка.

**Ошибка 6: WORK_LOG в git** Это локальный файл. `.gitignore` внутри `.opencode/` должен его содержать.

### 7.4 `_backlog.md` — future work (будущая работа)

#### Зачем

Отвечает на вопрос: **«Что делать дальше?»**
Это **inbox** для будущих задач. Не GitHub Issues — они для подтверждённых. Backlog — для черновиков.

#### Ключевой нюанс: backlog ≠ GitHub Issues

| `_backlog.md`    | GitHub Issues        |
| ---------------- | -------------------- |
| Локальный        | Публичный            |
| Личный           | Командный            |
| Черновик         | Официальный          |
| Дёшев для записи | Требует формулировки |
| Inbox для идей   | Трекер для задач     |

**Workflow:**

```markdown
Идея → backlog (черновик) → [решение делать] → GitHub Issue → работа
```

Backlog — **буфер** между «пришло в голову» и «официально взял в работу».

#### Анатомия

```markdown
---
type: backlog
title: "Backlog — Future Work"
description: "Planned and unplanned work items, ideas, and tech debt"
generated:
  by: human:<id>
  at: 2026-09-21T10:30:00Z
tags: [backlog, planning]
---

# Backlog

Future work — **not yet** started. For work already done, see
`WORK_LOG.md`. For confirmed tasks, use GitHub Issues.
Backlog is a **local draft**, not an official tracker. Cheap to write,
cheap to delete. Promote items to real issues when you decide to act.

## Priorities

| Priority | Meaning                           |
| -------- | --------------------------------- |
| P0       | Critical — breaks prod/CI, do now |
| P1       | Important — current cycle         |
| P2       | Desirable — when there's time     |
| P3       | Idea / tech debt / nice-to-have   |

## Items

<!-- prettier-ignore -->
| ID    |Priority| Item               | Issue | Blocked by | Next action     |
| ----- | ------ | ------------------ | ----- | ---------- | --------------- |
| B-001 | P1     | Add streaming mode | #123  | —    | Read Enumerator docs |
| B-002 | P2     | Refactor Lexer     | —     | B-001| Wait for B-001       |

## Ideas (unprioritized)

- Try Elixir for a small service.
- What if we used GraphQL instead of REST?

## Tech debt

<!-- prettier-ignore -->
| Item                 | Why it hurts                          |Effort|Priority|
| -------------------- | ------------------------------------- | -- | -------- |
| Duplicate validators | Fixes applied twice; drift inevitable | S  | P2       |

## References

- [1] [Project board](url)
```

#### Три секции

**Priorities** — расшифровка P0–P3. P0 = «горит». Если у вас 5 P0-задач — приоритезация сломана.

**Items** — главная таблица. Шесть колонок:

- `ID` — стабильный, не переиспользуется. `B-001`, `B-002`
- `Priority` — P0–P3
- `Item` — 3–7 слов
- `Issue` — ссылка на GitHub Issue (`#123`) или `—`
- `Blocked by` — что мешает
- `Next action` — первый конкретный шаг

**Почему `Blocked by` и `Next action` критичны:** без них пункты «висят». Через месяц непонятно, с чего начать.

**Ideas** — сырые идеи без приоритета. Список, не таблица. Приоритет пока не нужен.

**Tech debt** — отдельная категория. У него своя метрика: насколько больно. `Why it hurts` — самая важная колонка.

#### Частые ошибки

**Ошибка 1: дублирование с GitHub Issues** → Если задача уже там — удалите из backlog.

**Ошибка 2: backlog как свалка** → Записываете всё, никогда не удаляете. Правило: **cheap to write, cheap to delete**. Раз в месяц чистите.

**Ошибка 3: P0 слишком много** → P0 = «горит». Больше 2-3 одновременно — сломанная приоритезация.

**Ошибка 4: нет `Next action`** → Через месяц непонятно, с чего начать.

**Ошибка 5: Tech debt без `Why it hurts`** → «Refactor User model» — не задача. «Refactor User model: 800 строк, тесты идут 2 минуты» — задача.

**Ошибка 6: Backlog коммитится** → Нет, локальный файл. В `.gitignore`.

**Ошибка 7: Backlog = roadmap** → Backlog — не roadmap. Roadmap — отдельный документ.

### 7.5 `_decisions.md` — ADR log

#### Зачем

Отвечает на вопрос: **«Почему система устроена именно так?»**

Это **журнал архитектурных решений (ADR)**

#### Ключевой принцип: иммутабельность

Принятое ADR **не редактируется**. Если устарело — создаётся новое, а старое помечается `superseded by ADR-XXX`.

**Почему:** если можно редактировать старые ADR, история теряется. Через год никто не поймёт, почему решение менялось.

**Аналогия:** git-коммиты. Вы не редактируете старые — вы делаете новые.

#### Что попадает в ADR

**Значимые решения**, влияющие на:

- Архитектуру
- Публичный API
- Процесс разработки

**НЕ попадают:**

- Мелкие решения в рамках сессии (→ `WORK_LOG.md`)
- Баг-фиксы
- Рефакторинг без изменения поведения

**Правило:** если решение повлияет на других через полгода — ADR. Если «локальное решение в сессии» — WORK_LOG.

#### Анатомия

```markdown
---
type: decision-log
title: "Architecture Decision Records"
description: "Chronological log of significant decisions and rationale"
generated:
  by: human:<id>
  at: 2026-09-21T10:30:00Z
tags: [adr, architecture, decisions]
---

# Architecture Decisions

Each significant decision gets its own entry. **Newest first.**
Small decisions stay in `WORK_LOG.md`; this file is for choices that
affect architecture, public API, or development process.

## Index

| #                                  | Date       | Decision       | Status   |
| ---------------------------------- | ---------- | -------------- | -------- |
| [ADR-003](#adr-003-use-clickhouse) | 2026-09-21 | Use ClickHouse | accepted |
| [ADR-002](#adr-002-drop-ruby-2)    | 2026-08-15 | Drop Ruby 2.x  | accepted |
| [ADR-001](#adr-001-choose-rspec)   | 2026-07-01 | Choose RSpec   | accepted |

---

## ADR-003: Use ClickHouse for event storage

- **Date:** 2026-09-21
- **Status:** accepted
- **Issue:** #215
- **Deciders:** @team

### Context

Service writes ~10k events/sec. PostgreSQL in single-node mode can't
keep up. Need a DB with horizontal sharding. Team has experience with
Cassandra and ClickHouse, not MongoDB.

### Decision

We will use ClickHouse for event storage. PostgreSQL remains for
transactional data.

### Alternatives considered

- **Cassandra** — team has experience, but no SQL aggregations for
  reports
- **MongoDB** — has sharding, but team has no experience; high risk
- **PostgreSQL + Citus** — works, but requires separate infra and
  training

### Consequences

- **Positive:** up to 100k events/sec per node; built-in aggregation
- **Negative:** no transactions, no foreign keys; needs new migration
  tooling
- **Follow-up:** train team on ClickHouse; add task to `_backlog.md` to
  migrate existing events

### References

- [1] [Issue #215](url)
- [2] [PR #220](url)

---
```

#### Ключевые секции

**Index** — сводная таблица. При 5+ ADR без него невозможно ориентироваться. Anchor-ссылки: `#adr-003-title`. GitHub создаёт их автоматически из заголовков.
**`## ADR-XXX: title`** — H2. Заголовок никогда не меняется после публикации, иначе ломаются anchor-ссылки.
**Метаданные записи:** Date, Status, Issue, Deciders. Только `Status` можно менять после публикации.
**Context** — что вынудило принять решение. 2–5 предложений.
**Decision** — что решили. Одна-две фразы. Не смешивать с Context.
**Alternatives considered** — что отвергли и **почему**. Без «почему» — бесполезно.
**Consequences** — **обязательно** Positive, Negative, Follow-up. Если Negative пустой — плохо искали. Решений без минусов не бывает.
**Follow-up → `_backlog.md`.** ADR порождает задачи.

#### Триггеры для ADR

- Выбор технологии (БД, фреймворк)
- Изменение публичного API
- Изменение процесса (деплой, ревью)
- Отказ от технологии/паттерна
- Структурное изменение (monolith → microservices)
- Изменение схемы данных (breaking changes)

#### Частые ошибки

**Ошибка 1: пихать сюда всё** «Использовал `each` вместо `map`» — не ADR
**Ошибка 2: редактировать принятые ADR** Единственное, что можно менять — `Status`
**Ошибка 3: пустой Negative** «У решения нет минусов» — самообман
**Ошибка 4: Alternatives без объяснения** «Отвергли Cassandra» без причины — бесполезно
**Ошибка 5: нет Index** При 5+ ADR невозможно ориентироваться
**Ошибка 6: ADR описывает состояние, а не решение** «Мы используем PostgreSQL» — факт. «Выбрали PostgreSQL вместо MongoDB, потому что...» — ADR.

### 7.6 `_codestyle.md` — code conventions

#### Зачем

Отвечает на вопрос: **«Как писать код в этом проекте?»**

#### Две тонкие границы

**Граница 1: `_codestyle.md` vs `_commands.md`**
Оба содержат команды. Разница:

- `_codestyle.md` — команда линта нужна, потому что это **верификация стиля**
- `_commands.md` — все команды вместе, для быстрого доступа

**Решение:** команда линта живёт в `_codestyle.md` (по смыслу). В `_commands.md` — короткая ссылка или дублирование одной строкой.

**Граница 2: `_codestyle.md` vs `_concepts.md` (тесты)**

- `_concepts.md` — **стратегия**: что тестируем (unit, integration, e2e), зачем.
- `_codestyle.md` — **тактика**: фреймворк, как запустить один тест, паттерны.

**Правило:** «почему и что» — в concepts, «чем и как» — в codestyle

#### Анатомия

````markdown
---
type: codestyle
title: "Code Style Conventions"
description: "SPDX headers, linting, language conventions, testing setup"
generated:
  by: human:<id>
  at: 2026-09-21T10:30:00Z
tags: [codestyle, ruby]
---

# Code Style

## SPDX headers

Required on all **source code** files. Markdown, YAML, JSON, and
generated files are exempt unless the project explicitly requires
otherwise.

```ruby
# SPDX-FileCopyrightText: Copyright (c) 2026 Acme Inc.
# SPDX-License-Identifier: MIT
```

`<SPDX-ID>` must match the license declared in `AGENTS.md`

## Lint — 0 offenses

```bash
bundle exec rubocop
```

Lint must pass with **zero offenses** before any commit

## Language conventions

- Frozen string literals in every file
- Prefer `each` over `for`
- No global variables
- Maximum method length: 15 lines
- Double quotes for strings

## Testing

- **Framework:** RSpec
- **Run all:** `bundle exec rspec`
- **Single test:** `bundle exec rspec spec/foo_spec.rb:42`
- **Patterns:** FactoryBot for fixtures, VCR for HTTP, stubbed Time

Testing **strategy** — see `_concepts.md`

## References

- [1] [Ruby Style Guide](url)
- [2] [RuboCop config](.rubocop.yml)
````

#### Ключевые решения

**SPDX — только на source code.** Markdown, YAML, JSON — exempt. Иначе SPDX-комментарий сломает frontmatter.

**«Lint must pass with zero offenses»** — правило, не рекомендация. Связь с PR checklist в `_templates.md`.

**Language conventions — только то, что линтер не ловит.** «Use `each` instead of `for`» — если RuboCop это ловит, не пишите здесь. Пишите только то, что линтер **не может** проверить.

**Testing — тактика.** Framework, команды (all/single), паттерны. Стратегия — не здесь.

**Single test обязателен.** Без него разработка замедляется.

#### Частые ошибки

**Ошибка 1: «SPDX required on ALL files».** Буквально. `Markdown/YAML` с frontmatter ломаются.
**Ошибка 2: дублирование `_commands.md`.** Полный build, test, lint — это копия.
**Ошибка 3: дублирование `_concepts.md` (тесты).** «Unit тесты покрывают 80%» — это стратегия.
**Ошибка 4: правила, которые линтер уже проверяет.** Не пишите их.
**Ошибка 5: нет команды для одного теста.** Критично.
**Ошибка 6: SPDX без соответствия License в AGENTS.md.** Баг.

### 7.7 `_commands.md` — command cheat sheet

#### Зачем

Отвечает на вопрос: **«Какую команду запустить прямо сейчас?»**
Это **шпаргалка**, не обучение, читается за 10 секунд

#### Границы

**Граница 1: `_commands.md` vs `_setup.md`**

| `_setup.md`          | `_commands.md`           |
| -------------------- | ------------------------ |
| Пошаговая инструкция | Каталог команд           |
| Порядок важен        | Порядок не важен         |
| Первый запуск        | Постоянное использование |

**Граница 2: `_commands.md` vs `_ci.md`**
`_commands.md` — общие команды
`_ci.md` — команды для воспроизведения CI-проверок локально

#### Анатомия

````markdown
---
type: commands
title: "Quick Commands"
description: "Build, test, run, and utility command reference"
generated:
  by: human:<id>
  at: 2026-09-21T10:30:00Z
tags: [commands, reference]
---

# Quick Commands

Copy-paste ready. For setup order, see `_setup.md`. For lint rules,
see `_codestyle.md`

## Build

```bash
bundle exec rake
```

## Test

```bash
# All tests
bundle exec rspec
# Single test
bundle exec rspec spec/foo_spec.rb:42
# With coverage
COVERAGE=true bundle exec rspec
```

## Lint

```bash
bundle exec rubocop
```

## Run locally

```bash
bundle exec rails server
```

## Branch for an issue

Adjust to your workflow (GitHub flow, GitFlow, trunk-based).

```bash
git checkout master
git pull
git checkout -b <issue-number>
```

## References

- [1] [Project contributing guide](url)
````

#### Ключевые решения

**Copy-paste ready** → Команды можно скопировать без редактирования. Единственное исключение — `<issue-number>`.

**Один блок с комментариями** → для Test. `# All tests`, `# Single test` — разделители. Не три отдельных блока.

**`Adjust to your workflow`** → Не диктуем workflow. Branch discipline может быть разной.

**Никаких HoC** Это мнение, не универсально. Если используете — добавьте локально.

**Секции удаляются, если не нужны** → Для gem'а нет Database, для doc'а нет Build.

#### Частые ошибки

**Ошибка 1: дублирование `_setup.md`** → «Шаг 1, шаг 2, шаг 3» — это setup.
**Ошибка 2: дублирование правил `_codestyle.md`** → «Lint must pass 0 offenses» — правило, ему место там.
**Ошибка 3: нет single test** Критично.
**Ошибка 4: команды без комментариев** → Неочевидные команды — с пояснением.
**Ошибка 5: устаревшие команды** Проект перешёл с `rake` на `make` — `_commands.md` не знает.

### 7.8 Как они связаны

```markdown
                        issue lifecycle
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
      Start                 During                 End
        │                     │                     │

_templates _worklog _templates
(SUMMARY, (session) (PR)
PLAYBOOK) │
│ ├─→ _decisions ─→ archive/
│ │ (significant)
│ ├─→ _backlog
│ │ (Next → task)
│ │
└────────────────────┴───→ _codestyle
(writing code)
│
▼
_commands
(run/test/lint)
```

Ключевые связи:

- **`_worklog.md` → `_decisions.md`**: значимые решения из сессии
- **`_worklog.md` → `_backlog.md`**: «Next» становится задачей
- **`_templates.md` → `_codestyle.md`**: PR checklist ссылается на lint
- **`_templates.md` → `_commands.md`**: verify-команды
- **`_decisions.md` → `_backlog.md`**: Follow-up → задача

**Правило «link, don't duplicate»** — ключевое для всех шести файлов.

### 7.9 Частые ошибки (все шесть файлов)

**Ошибка 1: дублирование** → Одна и та же информация в двух файлах. Расинхрон неизбежен. Ссылайтесь.
**Ошибка 2: `generated` не обновляется** → Файл менялся — дата старая. Обновляйте.
**Ошибка 3: нет границ** → Файлы разрастаются, пересекаются. Проверяйте: «это в другом файле?».
**Ошибка 4: секции, которые не используются** → Пустые заголовки хуже отсутствующих. Удаляйте.
**Ошибка 5: cross-links не работают** → Ссылки на несуществующие файлы. Проверяйте.
**Ошибка 6: файлы не растут** → `_troubleshooting.md` пополняется после каждой проблемы. `_backlog.md` — после каждой идеи. Если файл не растёт — вы им не пользуетесь.
**Ошибка 7: файлы растут бесконтрольно** → `_decisions.md` с 100+ ADR — пора чистить. `_backlog.md` с 50+ пунктами — свалка.

### 7.10 Упражнение

Возьмите свой проект. Пройдитесь по шести файлам:

1. **`_templates.md`** — есть ли шаблон для PROJECT_SUMMARY, PLAYBOOK, PR? Попробуйте заполнить по одной текущей задаче.
2. **`_worklog.md`** — ведёте ли `WORK_LOG.md`? Если нет — почему?
3. **`_backlog.md`** — сколько пунктов? Есть ли P0? Есть ли `Next action` для каждого?
4. **`_decisions.md`** — есть ли ADR? Какие решения вы принимали за последние 3 месяца, которые заслуживают ADR?
5. **`_codestyle.md`** — есть ли команда single test? Есть ли SPDX-шаблон?
6. **`_commands.md`** — все команды работают? Copy-paste ready?

Для каждого файла: **«Если я не пользуюсь этим файлом — он мне нужен?»** Если нет — удалите. Пустой файл хуже отсутствующего.

### 7.11 Что дальше

В следующей главе — **diagnostics**: `_ci.md`, `_troubleshooting.md`, `runbooks/`. Это файлы, которые читаются, когда что-то сломалось.

## Глава 8. Диагностики: `_ci`, `_troubleshooting`, `runbooks/`

### 8.1 Почему три файла в одной главе

Эти три файла объединены одним признаком: **их открывают, когда что-то сломалось**.

- CI красный → `_ci.md`
- Локально не работает → `_troubleshooting.md`
- Прод упал → `runbooks/`

Но различаются они **характером проблемы**: где сломалось, насколько критично, кто чинит.

**Спектр диагностики:**

```markdown
локально → CI → prod
│ │ │
│ │ └─ runbooks/ (P0, on-call, под давлением)
│ └───────── _ci.md (P2, разработчик, спокойно)
└───────────────────── _troubleshooting.md (P3, разработчик, спокойно)
```

Слева направо:

- **Растёт критичность**
- **Растёт срочность**
- **Меняется аудитория**: от разработчика к on-call
- **Меняется стиль**: от «поищи похожий симптом» к «следуй пошаговой процедуре»

### 8.2 Три границы

**Граница 1: `_troubleshooting.md` vs `_ci.md`**

| `_troubleshooting.md`                | `_ci.md`                |
| ------------------------------------ | ----------------------- |
| Локально                             | На CI                   |
| «У меня не работает»                 | «CI красный»            |
| Личное окружение                     | Платформенное окружение |
| Порт занят, миграции не накатываются | Workflow упал, timeout  |
| Вы решаете                           | Вы диагностируете       |

Тест: «Проблема воспроизводится, если запустить команду локально?» Да → `_troubleshooting.md`. Только на CI → `_ci.md`. И там, и там → в оба, но с разных углов.

**Граница 2: `_ci.md` vs `runbooks/`**

| `_ci.md`             | `runbooks/`             |
| -------------------- | ----------------------- |
| Падение CI           | Инцидент в prod         |
| Влияет на разработку | Влияет на пользователей |
| Чинит разработчик    | Чинит on-call           |
| Не срочно            | Срочно                  |
| P2–P3                | P0–P1                   |

Тест: «Пользователи заметят?» Да → runbook. Только разработчики → `_ci.md`.

**Граница 3: `_troubleshooting.md` vs `runbooks/`**

| `_troubleshooting.md`              | `runbooks/`                      |
| ---------------------------------- | -------------------------------- |
| «У меня локально что-то сломалось» | «Прод горит»                     |
| Много мелких проблем в одном файле | Один инцидент = один файл        |
| Симптом-first                      | Процедура-first                  |
| Пишет любой разработчик            | Пишет тот, кто разбирал инцидент |

Тест: «Серьёзность P0?» Да → runbook. Нет → troubleshooting.

### 8.3 `_ci.md` — CI diagnostics

#### Зачем

Отвечает на вопрос: **«CI упал — почему и что делать?»**

`_ci.md` — инструмент **диагностики**, не документация платформы. Как `_troubleshooting.md`, но для CI.

#### Анатомия

````markdown
---
type: ci
title: "CI Workflows"
description: "CI workflow reference and common failure patterns"
generated:
  by: human:<id>
  at: 2026-09-21T10:30:00Z
tags: [ci, workflows]
---

# CI Workflows

Diagnostics for CI failures. For local problems, see
`_troubleshooting.md`

**All workflows must pass** before a PR can be merged

## Workflows

| Workflow    | What it checks              | Reproduce locally     |
| ----------- | --------------------------- | --------------------- |
| `test.yml`  | Unit and integration tests  | `bundle exec rspec`   |
| `lint.yml`  | RuboCop style, 0 offenses   | `bundle exec rubocop` |
| `build.yml` | Gem builds without warnings | `gem build *.gemspec` |

## Common failures

| Failure                        | Likely cause               | Fix                                |
| ------------------------------ | -------------------------- | ---------------------------------- |
| `Lint: 3 offenses`             | Style violations           | `bundle exec rubocop -a`           |
| `Could not find 'bundler'`     | CI cache stale             | Clear cache in CI settings         |
| `Timeout: job exceeded 60 min` | Slow test or infinite loop | Reproduce locally with `--timeout` |

## Local reproduction

Full CI simulation:

```bash
act -j <job-name>          # GitHub Actions
gitlab-runner exec shell <job-name>   # GitLab CI
```

Faster: run individual commands from `Workflows` above.

## When CI passes locally but fails remotely

1. **Check versions** Local may differ from CI (Ruby, Node, PostgreSQL)
2. **Check environment variables** CI has its own set
3. **Check parallelism** CI may run tests in parallel — race conditions
4. **Check caching** Stale cache causes strange errors
5. **Re-run with debug logging**

## References

- [1] [CI platform documentation](url)
- [2] [Repository workflow files](url)
````

#### Ключевые решения

**`title: "CI Workflows"`, не «CI/CD»** Внутри — только CI. CD (deploy) — в `_env.md` и runbooks.

**Колонка `Reproduce locally`** — критична. Без неё `_ci.md` — просто список. С ней — actionable: «CI проверяет X → проверю X локально».

**Таблица `Common failures`** — **растёт** по мере решения проблем. Правило: CI упал → нашёл причину → добавил строку. Через полгода большинство проблем решаются за 30 секунд.

**`Failure` — точное сообщение** Не «Lint failed», а `Lint: 3 offenses`. Пользователь ищет через Ctrl+F.

**Секция «When CI passes locally but fails remotely»** Самая частая боль. Пять проверок покрывают 95% случаев.

**Правило «All workflows must pass»** Gate для PR. Связь с `_templates.md` (PR checklist).

#### Частые ошибки

**Ошибка 1: дублирование YAML.** Копирование `.github/workflows/*.yml` в `_ci.md`. Не надо — YAML источник правды.
**Ошибка 2: нет `Reproduce locally`.** Без неё диагностика — это push-and-wait.
**Ошибка 3: слишком общие `Failures`.** «Tests failed» без конкретики. Уточняйте.
**Ошибка 4: смешивание с `runbooks/`.** «Прод упал» — не здесь.
**Ошибка 5: не обновляется после изменения workflows.** Через месяц описывает то, чего нет.

### 8.4 `_troubleshooting.md` — local problems

#### Зачем

Отвечает на вопрос: **«Проект не работает локально — что делать?»**

#### Ключевой принцип: симптом-first

Люди приходят **с симптомом**, а не с диагнозом.

- Плохо: «Port conflicts» → «Решение: kill процесс»
- Хорошо: «`Address already in use`» → «Причина: порт занят. Фикс: kill»

В `_troubleshooting.md` секции называются **симптомами**, потому что именно их ищет человек. Причина — внутри секции.

#### Особенность: файл растёт

В отличие от `_concepts.md` (пишется один раз), `_troubleshooting.md` **обогащается** после каждой решённой проблемы.

**Правило:** решил проблему — добавь её сюда. Если проблема заняла больше 10 минут — она заслуживает записи.

Число **10 минут** — не догма, но полезный ориентир. Меньше — не стоит записи. Больше — заслуживает.

#### Анатомия

````markdown
---
type: troubleshooting
title: "Troubleshooting"
description: "Local (non-CI) problems and their fixes"
generated:
  by: human:<id>
  at: 2026-09-21T10:30:00Z
tags: [troubleshooting, dev-env]
---

# Troubleshooting

Local development problems. For CI failures, see `_ci.md`. For initial
setup, see `_setup.md`.

**Rule:** every time you spend more than 10 minutes solving a local
problem, add it here. Future you will thank present you

## Quick index

| Symptom                   | Section                                               |
| ------------------------- | ----------------------------------------------------- |
| `Address already in use`  | [Port already in use](#port-already-in-use)           |
| `database does not exist` | [Database errors](#database-errors)                   |
| `bundle install` fails    | [Dependency install fails](#dependency-install-fails) |

---

## Port already in use

**Symptom:**

```
Error: listen EADDRINUSE: address already in use :::3000
```

**Cause:** another process (or previous run) is holding the port
**Fix:**

```bash
# Find the process
lsof -i :3000
# Kill it
kill -9 <PID>
# Or change the port
PORT=3001 <run command>
```

---

## Database errors

**Symptom:**

```
PG::ConnectionBad: FATAL: database "myapp_dev" does not exist
```

**Cause:** database hasn't been created, or connection config points to
the wrong database
**Fix:**

```bash
bundle exec rake db:create
bundle exec rake db:migrate
```

If still fails, check `.env` — `DATABASE_URL` might be wrong
---

## Still stuck?

1. Check `_setup.md` — maybe a step was skipped
2. Check `_ci.md` — maybe it's not a local problem
3. Search the project issue tracker
4. **After solving — add the fix here**
````

#### Ключевые решения

**Quick index** — таблица симптомов в начале. При 5+ секциях обязателен. Симптом в первой колонке, потому что пользователь ищет **по симптому**.

**Три части в каждой секции: Symptom, Cause, Fix** Единый формат.

**Symptom — буквальный текст ошибки** Не «ошибка про порт», а точный текст. Пользователь копирует текст из терминала и ищет через Ctrl+F.

**Cause — почему** Одна-две фразы. Без понимания причины пользователь не сможет адаптировать фикс.

**Fix — что делать** Блок кода, с комментариями.

**Секция «Still stuck?»** — для случая «ничего не помогло». Четыре шага: `_setup.md` → `_ci.md` → issue tracker → **записать решение**.

**Правило 10 минут** — в вводной, жирным. Без него файл не растёт.

#### Частые ошибки

**Ошибка 1: секции по причине, а не по симптому** «Проблемы с портами» вместо `Address already in use`.
**Ошибка 2: нет буквального текста ошибки** «Ошибка про порт» не помогает.
**Ошибка 3: нет секции Cause.** Только фикс. Если проблема повторится в другой форме — растеряетесь.
**Ошибка 4: нет Quick index** При 10+ секциях файл нечитаем.
**Ошибка 5: правило «записать решение» не прописано** Файл не растёт.
**Ошибка 6: записано слишком много** «Исправил опечатку» не заслуживает записи.
**Ошибка 7: смешано с `_ci.md`** «CI упал с ошибкой X» — не здесь.
**Ошибка 8: устаревшие решения** Если фикс больше не работает — обновите или удалите.

### 8.5 `runbooks/` — incident response

#### Зачем

Отвечает на вопрос: **«Прод упал — что делать?»**

Runbook — процедура реагирования на конкретный инцидент. Не «что делать, если что-то не работает», а «что делать, если прод упал с ошибкой X».

#### Ключевой принцип: под давлением

Автор runbook должен представить: **человек в 3 часа ночи, разбуженный алертом, с трудом соображает**.

Все решения — из этого состояния:

- Нумерованные шаги, а не абзацы
- Копипастные команды, а не «используйте что-то вроде»
- Проверки после каждого шага
- Что делать, если не сработало
- Кого звать

**Правило:** если шаг требует «подумать» — он сформулирован плохо

#### Структура директории

```markdown
runbooks/
├── index.md ← индекс
├── _runbook.md ← шаблон
├── db-failover.md ← конкретные процедуры
├── rollback-release.md
└── rotate-api-key.md

#### `runbooks/index.md`
```

```markdown
# Runbooks

Step-by-step procedures for production and infrastructure incidents
For local development problems, see `_troubleshooting.md`
**If you're in the middle of an incident:** find the matching runbook
below, open it, follow the steps in order

## Index

| Scenario         | Runbook                                    | Severity | Last tested |
| ---------------- | ------------------------------------------ | -------- | ----------- |
| DB failover      | [db-failover.md](db-failover.md)           | P0       | 2026-09-15  |
| Rollback release | [rollback-release.md](rollback-release.md) | P0       | 2026-09-01  |
| Rotate API key   | [rotate-api-key.md](rotate-api-key.md)     | P1       | 2026-08-20  |

## Creating a new runbook

1. Copy `_runbook.md` to `<scenario>.md`
2. Fill in all sections
3. Test the procedure (in staging if possible)
4. Add a row to the Index above
```

**Режим тревоги** Строка `**If you're in the middle of an incident:**` — жирная, прямое обращение. В момент инцидента человек не читает вводные абзацы. Он должен сразу знать: «вот сюда, вот так».

**Колонка `Last tested`** — критична. Runbooks устаревают. «Не тестировали год» — красный флаг. Правило: раз в квартал — тестовый прогон в staging.

#### `runbooks/_runbook.md`

````markdown
---
type: runbook
title: "<scenario>"
description: "<one-line summary of when to use this runbook>"
status: draft
x-okf-bundle-severity: P0
x-okf-bundle-last-tested: 2026-09-21
generated:
  by: human:<id>
  at: 2026-09-21T10:30:00Z
tags: [runbook, area]
---

# Runbook: <scenario>

## When to use

<Exact trigger — what alert, error, or event means this runbook applies>

## Prerequisites

- <Access / credentials needed>
- <Tools that must be installed>
- <People to notify before starting>

## Steps

1. **<Step title>**
   ```bash
   <command>
   ```
   Expected: <what you should see>.
2. **<Step title>**
   ...

## Verification

- [ ] <check 1>
- [ ] <check 2>
- [ ] <check 3>

## If it doesn't work

1. **Stop.** Do not improvise
2. Escalate to <contact / channel>
3. Capture logs: `<command>`

## Rollback

<How to undo the changes made by this runbook, if needed>

## Post-incident

- Record the incident in `_decisions.md` if it changed a process
- Update this runbook if the procedure differed
- Add follow-up tasks to `_backlog.md`

## References

- [1] [Related dashboard](url)
````

#### Ключевые секции

**`last-tested` в frontmatter** — отдельно от `generated.at`.
`generated.at` — когда файл менялся.
.
`last-tested` — когда проверяли процедуру

**`When to use` — точный триггер.** Не «если что-то не работает», а «если пришёл alert `DBLatencyHigh`». В 3 часа ночи on-call должен мгновенно понять, что этот runbook подходит.

**`Prerequisites` — три типа:** Access, Tools, People to notify. «People to notify» — критична: если операция затрагивает прод, команда должна знать.

**Каждый шаг: команда + Expected**

- Команда — копипастная
- `Expected: <value>` — что должно быть в выводе. Не «правильно» / «ок», а точное значение или диапазон

**`If it doesn't work` — правило №1: `Stop. Do not improvise.`**

Это **самое важное правило** runbook. Под давлением хочется «попробовать ещё что-то». Не надо. Импровизация в проде без понимания — путь к ещё большей аварии. Runbook даёт «официальное разрешение» остановиться.

**`Verification` — чекбоксы** Под давлением легко забыть проверить критерии. Чекбоксы — визуальная память.

**`Rollback`** — как откатить. Если процедура не помогла или ухудшила — вернуться в исходное состояние.

**`Post-incident`** — обязательная секция. Инцидент — источник знаний. Без post-incident runbook не улучшается.

#### Когда создавать runbook

Три триггера:

1. **Произошёл инцидент** Решили — записали процедуру. **Обязательно**
2. **Планируется операция** Миграция, релиз, ротация ключа. Пишем **до** операции.
3. **Есть регулярная процедура** Бэкап, restore, failover. Пишем один раз.

**Правило:** если операция требует больше двух шагов и её выполняют вручную — это runbook.

#### Частые ошибки

**Ошибка 1: runbook в свободной форме** Абзацы вместо шагов
**Ошибка 2: нет `Expected`** Запустил команду, не понял вывод
**Ошибка 3: нет `If it doesn't work`** Runbook, который работает только в идеальных условиях — не runbook
**Ошибка 4: нет `Do not improvise`** On-call начнёт экспериментировать
**Ошибка 5: нет `Rollback`** On-call застревает в полусостоянии
**Ошибка 6: нет `Last tested`** Runbook устарел, никто не заметил
**Ошибка 7: смешано с `_troubleshooting.md`** «Порт занят» — не runbook
**Ошибка 8: runbook слишком длинный** 500 строк, нечитаемо под давлением, дробите
**Ошибка 9: нет конкретных контактов** `<contact>` — плейсхолдер, не заменён

### 8.6 Как они связаны

```text
              _troubleshooting.md         _ci.md              runbooks/
                     │                       │                    │
                     │                       │                    │
   Локально ─────────┤                       │                    │
                     │                       │                    │
   CI ───────────────┼───────────────────────┤                    │
                     │                       │                    │
   Prod ─────────────┼───────────────────────┼────────────────────┤
                     │                       │                    │
                     ▼                       ▼                    ▼
              "симптом-first"         "workflow-first"      "процедура-first"

```

**Цикл эскалации:**

```text

Локальная проблема
    │
    ├─→ troubleshooting.md
    │       │
    │       └─ не решается ─→ ci.md (если это CI)
    │                            │
    │                            └─ не решается ─→ runbook (если prod)
    │
    └─→ решается ─→ записать в troubleshooting.md
```

**Связи:**

- `_setup.md` → `_troubleshooting.md`: если verify упал
- `_troubleshooting.md` → `_ci.md`: если проблема не локальная
- `_ci.md` → `runbooks/`: если CI деплоит в prod и там инцидент
- `runbooks/` → `_decisions.md`: post-incident ADR
- `runbooks/` → `_backlog.md`: follow-up tasks

### 8.7 Что общего у трёх файлов

Несмотря на различия, три файла разделяют **общие принципы**:

**Принцип 1: симптом/триггер-first** Не «тема», а «что видит пользователь»

**Принцип 2: единый формат секции** У troubleshooting — Symptom/Cause/Fix. У runbook — When/Prerequisites/Steps/Verification. У CI — Failure/Cause/Fix.

**Принцип 3: файлы растут** `troubleshooting.md` после каждой проблемы. `_ci.md` после каждого CI-провала. `runbooks/` после каждого инцидента

**Принцип 4: ссылки на смежные** Troubleshooting → `_ci.md`. `_ci.md` → `runbooks/`, Runbook → `_backlog.md`

**Принцип 5: буквальные тексты** Точные сообщения об ошибках. Точные команды. Точные expected values.

### 8.8 Частые ошибки (все три файла)

**Ошибка 1: смешение уровней** «Локально упало» в `_ci.md`, «CI упал» в `runbooks/`
**Ошибка 2: не растут** Файл создан и не пополняется
**Ошибка 3: нет точных текстов** «Ошибка про X» — не диагностика
**Ошибка 4: нет fix** Проблема описана, решения нет
**Ошибка 5: нет post-incident** Инцидент разобрали, забыли
**Ошибка 6: устаревают** Инфра меняется, файлы нет
**Ошибка 7: не тестируются** Особенно runbooks
**Ошибка 8: смешение аудиторий** Runbook пишется для on-call. Если он непонятен on-call — плохой runbook

### 8.9 Упражнение

Возьмите свой проект. Пройдитесь по трём файлам:

1. **`_ci.md`** — сколько workflow'ов? Для каждого есть `Reproduce locally`? Запишите 2-3 типичные ошибки в `Common failures`.
2. **`_troubleshooting.md`** — когда вы последний раз решали локальную проблему дольше 10 минут? Запишите её по формату Symptom/Cause/Fix.
3. **`runbooks/`** — какие инциденты были за последний год? Для каждого есть runbook? Какой runbook самый важный — начните с него.

**Тест:** покажите `_troubleshooting.md` коллеге. Спросите: «Если у тебя проблема X, найдёшь ли ты решение за минуту?»

### 8.10 Что дальше

В следующей главе — **navigation & safety**: `_files.md`, `_env.md`, `_security.md`, `analysis/`, `_meta.md`. Это файлы для ориентации и защиты.

## Глава 9. Навигация и безопасность: `_files`, `_env`, `_security`, `analysis/`, `_meta`

### 9.1 Почему пять файлов в одной главе

Эти пять файлов объединены **навигацией и защитой**. Их открывают, чтобы:

- **Ориентироваться** — где что лежит (`_files.md`)
- **Понять окружения** — dev, staging, prod (`_env.md`)
- **Обезопасить** — не навредить, не утечь (`_security.md`)
- **Оценить состояние** — что нашли при анализе (`analysis/`)
- **Понять сам bundle** — что это и как устроено (`_meta.md`)

**Три роли:**

| Файл           | Роль                 |
| -------------- | -------------------- |
| `_files.md`    | Карта проекта        |
| `_env.md`      | Карта окружений      |
| `_security.md` | Правила безопасности |
| `analysis/`    | Архив находок        |
| `_meta.md`     | Паспорт bundle       |

Первые два — **география**
Третий — **правила**
Четвёртый — **архив**
Пятый — **мета**

### 9.2 `_files.md` — file map

#### Зачем

Отвечает на вопрос: **«Где искать X и какой файл менять для Y?»**

#### Ключевой принцип: curated, не полный

`_files.md` — это **карта верхнего уровня**, не телефонная книга. Полный список файлов всегда можно получить:

```bash

git ls-files
find . -name '*.rb' -not -path './vendor/*'
```

`_files.md` — **curated** список: только то, что важно знать. **Правило 15–30 файлов.**

#### Три ключевые границы

**Граница 1: `_files.md` vs `_concepts.md`**

| `_concepts.md`        | `_files.md`                |
| --------------------- | -------------------------- |
| **Что** за компоненты | **Где** они лежат          |
| Логический уровень    | Физический уровень         |
| «Есть парсер»         | «Парсер в `lib/parser.rb`» |
| 3–7 компонентов       | 15–30 файлов               |

**Граница 2: `_files.md` vs полный список.** Curated vs `git ls-files`

**Граница 3: `_files.md` vs `_codestyle.md`**

- `_codestyle.md` — **как** называть файлы.
- `_files.md` — **какие** файлы есть.

#### Анатомия

```markdown
---
type: files
title: "Key Files Map"
description: "Navigation guide to the codebase — what lives where"
generated:
  by: human:<id>
  at: 2026-09-21T10:30:00Z
tags: [files, navigation]
---

# Key Files

Curated map, not an exhaustive listing. For the full list, use
`git ls-files`. For logical components, see `_concepts.md`

## Entry points

| File                 | Purpose             | When to touch       |
| -------------------- | ------------------- | ------------------- |
| `bin/json-parser`    | CLI entry point     | Adding CLI commands |
| `lib/json/parser.rb` | Library entry point | Public API changes  |

## Core modules

| File                        | Purpose                  | When to touch         |
| --------------------------- | ------------------------ | --------------------- |
| `lib/json/lexer.rb`         | Tokenizes input          | New token types       |
| `lib/json/parser.rb`        | Builds AST               | Grammar changes       |
| `lib/json/renderer.rb`      | AST → JSON               | Output format changes |
| `lib/json/stream_reader.rb` | Incremental file reading | Buffer tuning         |

## Configuration

| File                  | Purpose      | When to touch         |
| --------------------- | ------------ | --------------------- |
| `json-parser.gemspec` | Gem metadata | Dependencies, version |
| `.rubocop.yml`        | Lint rules   | Style changes         |
| `Rakefile`            | Build tasks  | New tasks             |

## Tests

| File                  | Purpose      | When to touch         |
| --------------------- | ------------ | --------------------- |
| `spec/spec_helper.rb` | Test config  | Global test setup     |
| `spec/support/`       | Test helpers | Shared test utilities |
| `spec/json/`          | Test suites  | New tests             |

## References

- [1] [Repository tree](url)
```

#### Ключевые решения

**Вводная строка — критична** `Curated map, not an exhaustive listing` — сразу говорит: это не всё. `For the full list, use git ls-files` — куда идти за полным. `For logical components, see _concepts.md` — разграничение.

**Группировка** Entry points / Core modules / Configuration / Tests. Универсальный скелет. Для проектов с БД добавляется Data layer. Для больших — группировка по фичам.

**Три колонки: File, Purpose, When to touch**

Третья колонка — **критична**. Без неё таблица — просто список. С ней — actionable: «Мне нужно добавить парсинг JSON → ищу в `When to touch` слово parsing → нахожу `lib/json/parser.rb`».

**Backticks в первой колонке** Пути — код, визуально отличаются от текста.

**Проверка:** «Если я новый контрибьютор, поможет ли мне это найти нужный файл за 30 секунд?»

#### Частые ошибки

**Ошибка 1: полный список файлов** 200 строк — это `git ls-files`
**Ошибка 2: нет колонки `When to touch`** Без неё таблица — просто список
**Ошибка 3: группировка по алфавиту** Глаз не найдёт нужное
**Ошибка 4: дублирование с `_concepts.md`** «Parser — парсит входные данные» в обоих
**Ошибка 5: устаревшие пути** Файл переехал — карта не обновилась
**Ошибка 6: все тесты по списку** 50 тестовых файлов. Не надо — указывайте структуру
**Ошибка 7: generated файлы** `dist/bundle.js` — там нет логики
**Ошибка 8: имена классов/методов в описании** `_files.md` не описывает содержимое, только роль

### 9.3 `_env.md` — environment map

#### Зачем

Отвечает на вопросы: «Какой URL у staging?», «Кто владелец prod-базы?», «Как задеплоить в staging?»

#### Ключевой принцип: карта, не руководство

`_env.md` — **карта окружений**. Говорит **что где**, но не **как устроено** (это `_concepts.md`) и не **как локально настроить** (это `_setup.md`).

#### Три границы

**Граница 1: `_env.md` vs `_setup.md`**

| `_setup.md`                | `_env.md`               |
| -------------------------- | ----------------------- |
| **Локальная** машина       | **Удалённые** окружения |
| Один сценарий: clone → run | Много окружений         |
| `localhost:3000`           | `staging.example.com`   |

**Граница 2: `_env.md` vs `_security.md`**

- `_env.md` — **что** где развёрнуто
- `_security.md` — **как** обращаться с секретами

**Граница 3: `_env.md` vs `runbooks/`**

- `_env.md` — **что где находится**
- `runbooks/` — **что делать** при инциденте

#### Анатомия

```markdown
---
type: env
title: "Environments"
description: "Map of deployment environments — URLs, ownership, access"
generated:
  by: human:<id>
  at: 2026-09-21T10:30:00Z
tags: [env, infrastructure]
---

# Environments

Non-local environments. For local setup, see `_setup.md`. For secrets
handling, see `_security.md`

## Overview

| Environment | Purpose          | URL                         | Owner    |
| ----------- | ---------------- | --------------------------- | -------- |
| Staging     | Pre-prod testing | https://staging.example.com | @backend |
| Prod        | Live users       | https://example.com         | @backend |

## Where things live

| Component      | Staging           | Prod                         |
| -------------- | ----------------- | ---------------------------- |
| Database       | AWS RDS eu-west-1 | AWS RDS eu-west-1 + replicas |
| Cache          | Shared Redis      | Dedicated Redis cluster      |
| Logs           | Datadog           | Datadog                      |
| Monitoring     | Datadog           | Datadog                      |
| Error tracking | Sentry            | Sentry                       |

## Access

| Environment | How to get access                                        |
| ----------- | -------------------------------------------------------- |
| Staging     | SSO group `devs@example.com`, VPN auto                   |
| Prod        | On-call only. Request via `#access`, approval from @lead |

## Deploy

<!-- prettier-ignore -->
| Environment  | How to deploy        | Trigger                    |
| ------------ | -------------------- | -------------------------- |
| Staging      | `deploy-staging.yml` | Push to `master`           |
| Prod         | `deploy-prod.yml`    | Tag `v*` + manual approval |
| For incident procedures, see `runbooks/`                         |

## Prod restrictions

- **Never** modify prod data directly — use migrations or scripts
- **Never** deploy outside the process — see Deploy above
- **Never** share prod credentials — see `_security.md`
- **Always** announce changes in `#prod-changes` before running
```

#### Ключевые решения

**`Non-local environments`** в вводной — сразу определяет область

**Overview — четыре колонки** Environment, Purpose, URL, Owner. `Owner` — критичен: кто отвечает за окружение

**Where things live — компоненты × окружения** Позволяет сравнивать staging vs prod. Легко добавлять новые окружения

**Пять компонентов по умолчанию:** Database, Cache, Logs, Monitoring, Error tracking. Плюс — Object storage, Queue, Search по мере необходимости.

**Access — конкретные каналы** Не «свяжитесь с командой», а «SSO group `devs@example.com`, VPN auto»

**Deploy — workflow + триггер** Детали — в `runbooks/` или `_release.md`

**Prod restrictions — 4 правила**

- **Never modify prod data directly**;
- **Never deploy outside the process**;
- **Never share prod credentials**;
- **Always announce changes;**

Это **самая важная секция**. Без неё прод уязвим.

#### Частые ошибки

**Ошибка 1: дублирование `_setup.md`** «Как установить Ruby» — не здесь
**Ошибка 2: секреты в `_env.md`** Токены, пароли — никогда. Только URL'ы и провайдеры
**Ошибка 3: нет Access** Пользователь видит URL, но не знает, как получить доступ
**Ошибка 4: нет Prod restrictions** Без правил кто-то сломает прод
**Ошибка 5: устаревшие URL'ы** Окружение переехало — env не обновлён
**Ошибка 6: нет Owner** Непонятно, к кому идти
**Ошибка 7: Access без конкретики** «Обратитесь к команде» — не инструкция
**Ошибка 8: Prod restrictions общие** «Будьте осторожны» — не правило

### 9.4 `_security.md` — secrets & safety

#### Зачем

Отвечает на вопросы: «Где взять секреты?», «Что нельзя коммитить?», «Куда сообщать об уязвимости?», «Что делать, если секрет утёк?»

#### Главная ловушка: файл НЕ для секретов

**`_security.md` не содержит секретов** Никогда. Это **правила** работы с секретами, не хранилище.

Правило: **`_security.md` = «что делать», не «что хранить»**

#### Ключевое разграничение: `_security.md` vs `SECURITY.md` в корне

| `.opencode/_security.md`         | `SECURITY.md` (корень)     |
| -------------------------------- | -------------------------- |
| **Внутренний**                   | **Публичный**              |
| Не коммитится                    | Коммитится                 |
| Правила: где секреты, что нельзя | Как сообщить об уязвимости |
| Содержит внутренние контакты     | Публичные контакты         |

#### Анатомия

```markdown
---
type: security
title: "Security & Secrets"
description: "How secrets are handled and what must never be committed"
generated:
  by: human:<id>
  at: 2026-09-21T10:30:00Z
tags: [security, secrets]
---

# Security & Secrets

## Hard rules

- **Never commit** real secrets, keys, tokens, or passwords
- **Never log** PII or credentials
- **Never paste** secrets into issues, PRs, or chat
- Secrets come from environment variables or a secret manager
- Files with secrets are listed in `.gitignore` and `.git/info/exclude`

## Where secrets live

<!-- prettier-ignore -->
| Environment   | Source                 | How to get            |
| ------------- | ---------------------- | --------------------- |
| Local dev     | `.env` (not committed) | From teammate / vault |
| CI            | GitHub Secrets         | Repo settings         |
| Staging       | AWS Secrets Manager    | Request access        |
| Prod          | AWS Secrets Manager    | On-call only          |
| For environment details, see `_env.md`                         |

## What's safe to commit

- `.env.example` with placeholder values only
- Public keys (never private keys)
- Configuration without secrets

## What must NEVER be committed

- `.env`, `.env.*` (except `.env.example`)
- `*.pem`, `*.key`, `id_rsa*`, `*.p12`
- Database dumps with real data
- Credentials in test fixtures or docs
- Screenshots containing credentials or tokens

## If a secret leaked

1. **Revoke/rotate** the secret at its source immediately
2. Notify `<security contact>`
3. Do not try to hide it with `git rebase` — history is already out
4. Record the incident in `_decisions.md` as an ADR
   Full procedure: see `runbooks/`

## Reporting vulnerabilities

<Internal channel — email, Slack, ticket system>
For public reporting (external researchers), see `SECURITY.md` in the
repository root if present

## References

- [1] [OWASP Secrets Management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [2] [GitHub: removing sensitive data](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
```

#### Ключевые решения

**Hard rules — 5 правил** Четыре с «Never», одно про источник

- **Never commit** — самое частое нарушение;
- **Never log** — логи утекают (Sentry, Datadog);
- **Never paste** — Slack тоже публичное;
- **Secrets from env/vault** — не хардкодить;
- **`.gitignore` + `.git/info/exclude`** — где защита;

**Where secrets live — 4 окружения** local / CI / staging / prod

**Белый список + красный список** Первый разрешает, второй запрещает, оба нужны

**If a secret leaked — 4 шага**

- **Порядок критичен.** Первый шаг — **revoke**, не «удалить коммит»;
- **`Do not try to hide with git rebase`** — самая частая ошибка, история уже утекла;
- **`runbooks/`** — полная процедура;

**Reporting vulnerabilities — два канала** Внутренний + публичный (`SECURITY.md`)

#### Частые ошибки

**Ошибка 1: секреты в `_security.md`** Абсурдно, но встречается
**Ошибка 2: `_security.md` коммитится** Локальный файл
**Ошибка 3: нет «If a secret leaked»** При инциденте — паника и `git rebase`
**Ошибка 4: неправильный порядок при утечке** «Сначала rebase, потом revoke» — ошибка
**Ошибка 5: `.env.example` с реальными ключами**
**Ошибка 6: нет контакта для уязвимостей** `<security contact>` — плейсхолдер
**Ошибка 7: слишком много правил** 50 пунктов никто не прочитает

### 9.5 `analysis/` — analysis findings

#### Зачем

Отвечает на вопрос: **«Что мы узнали при глубоком анализе проекта?»**

#### Отличие от других файлов

`analysis/` — **архив находок**, а не журнал работы или список задач

| `analysis/`   | `_backlog.md`   | `_decisions.md` | `WORK_LOG.md`  |
| ------------- | --------------- | --------------- | -------------- |
| Что **нашли** | Что **сделать** | Что **решили**  | Что **делали** |
| Отчёт         | Задача          | Обоснование     | Хронология     |

**Связь:** finding → задача в `_backlog.md` → работа → решение в `_decisions.md`

#### Структура

```text
analysis/
├── index.md              ← сводная таблица
├── _finding.md           ← шаблон
├── F-001-slow-parser.md  ← конкретные находки
├── F-002-n-plus-one.md
└── ...
```

#### `analysis/index.md`

```markdown
# Analysis

Results of deep analysis: findings, risks, refactoring ideas
Analysis is **not** a task list. Findings describe current state; to act
on one, create an entry in `_backlog.md`

## Reports

| Date       | Report                                | Scope       | Status |
| ---------- | ------------------------------------- | ----------- | ------ |
| 2026-09-15 | [Security audit](./security-audit.md) | Auth module | open   |

## Findings summary

| ID    | Severity | Finding              | Report             | Status      |
| ----- | -------- | -------------------- | ------------------ | ----------- |
| F-001 | high     | Slow JSON parser     | [link](./F-001.md) | todo        |
| F-002 | medium   | N+1 in User#posts    | [link](./F-002.md) | in-progress |
| F-003 | low      | Duplicate validators | [link](./F-003.md) | wontfix     |
```

#### `analysis/_finding.md`

```markdown
---
type: finding
title: "<short title>"
description: "<one-line>"
status: draft
x-okf-bundle-severity: high
x-okf-bundle-state: open
generated:
  by: human:<id>
  at: 2026-09-21T10:30:00Z
tags: [finding, <area>]
---

# Finding: <title>

## Summary

<One or two sentences: what was found>

## Evidence

<Files, line numbers, metrics, links to code>

## Impact

<What happens if not fixed — bugs, performance, security>

## Recommendation

<What to do>

## Effort estimate

<S / M / L>

## Related

- Issue: #<number>
- ADR: ADR-<number>
- Report: [<parent report>](./<file>.md)
```

#### Ключевые решения

**`analysis/` — не task list.** Явно прописано в `index.md`. Findings описывают **состояние**, не действие.

**Severity vs Priority**

- **Severity** — насколько серьёзна проблема (объективно);
- **Priority** — когда её чинить (субъективно);

Finding может быть severity=high, но priority=P3

**Evidence — критично** Без него finding — гипотеза. С ним — доказанный факт. Files, line numbers, metrics, links.

**Impact — «что будет если не чинить»** Без impact finding — «ну, нашли что-то»

**Recommendation — конкретное действие** Не «надо подумать», а «добавить `.includes(:posts)`».

**S/M/L — оценка усилий.** Не часы (фикция), а порядок величины

**ID стабильные, не переиспользуются** `F-001`, `F-002`, ... Удалили F-003 — следующий
F-004

#### Частые ошибки

**Ошибка 1: finding без evidence** «Похоже, тут медленно» — не finding
**Ошибка 2: finding без impact**
**Ошибка 3: finding без recommendation**
**Ошибка 4: Recommendation — «надо подумать»**
**Ошибка 5: Severity = Priority**
**Ошибка 6: все findings — high** Приоритезация не работает
**Ошибка 7: нет ID** Невозможно сослаться
**Ошибка 8: ID переиспользуются**
**Ошибка 9: findings в `index.md`, а не в отдельных файлах**
**Ошибка 10: дублирование с `_backlog.md`**
**Ошибка 11: статус не обновляется**
**Ошибка 12: нет `generated`**

### 9.6 `_meta.md` — bundle meta

#### Зачем

Отвечает на вопрос: **«Что это за `.opencode/`, откуда он взялся и как им пользоваться?»**

#### Ключевое отличие от AGENTS.md

| `AGENTS.md`              | `_meta.md`                |
| ------------------------ | ------------------------- |
| Про **проект**           | Про **bundle**            |
| «Этот проект — Ruby gem» | «Этот bundle — OKF v0.3»  |
| Уникален для проекта     | Одинаков во всех проектах |

Тест: «Это про код проекта или про файлы `.opencode/`?» → код → `AGENTS.md`, файлы → `_meta.md`

#### Анатомия

````markdown
---
type: meta
title: "Bundle Meta"
description: "What this .opencode/ bundle is and how to work with it"
generated:
  by: human:<id>
  at: 2026-09-21T10:30:00Z
tags: [meta, okf]
---

# Bundle Meta

# Bundle Meta

This `.opencode/` directory is an OKF v0.3 bundle with extensions. It is
**local by default** — `init-okf` adds `.opencode/` to the local
`.git/info/exclude` when run inside a git repository.

## What's here

- **Project context** — `AGENTS.md`, entry point
- **Reference files** — `_*.md`, lazy-loaded
- **Dynamic artifacts** — `issue/`, `playbook/`, `pr/`, `analysis/`,
  `runbooks/`, `archive/`
- **OKF log** — `log.md`, user-owned chronology
- **Work log** — `WORK_LOG.md`, local only

Full index: `index.md`

## Template version

- **Version:** 0.3.0
- **Installed:** 2026-12-20
- **Last updated:** 2026-12-20
- **Source:** https://github.com/you/opencode-templates
  Version details also in `.template-version` (machine-readable)

## OKF base + extensions

This bundle follows OKF v0.3 with the following extensions:

| Extension                                                                                                       | What we added                                                   |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| `AGENTS.md` as entry point                                                                                      | Project context entry point alongside the reserved `index.md`   |
| `_*.md` naming                                                                                                  | Prefix `_` marks reference files                                |
| `x-okf-bundle-*` keys                                                                                           | Namespaced state, severity, issue, last-tested                  |
| `WORK_LOG.md`                                                                                                   | Local work log, separate from the OKF `log.md`                  |
| `log.md`                                                                                                        | Valid user-owned OKF log (`## YYYY-MM-DD`, newest first)        |
| Subdirectories                                                                                                  | `issue/`,`playbook/`,`pr/`, `analysis/`, `runbooks/`,`archive/` |
| Custom `type` values                                                                                            | `project-context`, `setup`, `worklog`, etc.                     |
| Full spec: [OKF v0.3 SPEC.md](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md) |
| Local extract: `SPEC_REFERENCE.md`                                                                              |

## How to update

If this bundle was installed via `init-okf`:

```bash
init-okf --update <project-dir>
```

- **Never overwritten (user-owned):** `WORK_LOG.md`, `_decisions.md`,
  `_backlog.md`, `_concepts.md`, `log.md`

- **Always overwritten (template-owned):** `.gitignore`, `AGENTS.md`, `index.md`,
  `SPEC_REFERENCE.md`, `_api.md`, `_ci.md`, `_codestyle.md`, `_commands.md`,
  `_env.md`, `_files.md`, `_glossary.md`, `_meta.md`, `_performance.md`,
  `_release.md`, `_security.md`, `_setup.md`, `_templates.md`, `_testing.md`,
  `_troubleshooting.md`, `_worklog.md`, `analysis/index.md`,
  `analysis/_finding.md`, `runbooks/index.md`, `runbooks/_runbook.md`

- **Diff preview:**

  ```bash
  init-okf --diff <project-dir>
  ```

## Rules

- **Keep this directory local by default** (auto-added to `.git/info/exclude` when in a git repo; see the caveat about running `init-okf` before `git init`)
- **Never put secrets** in any file here
- **Update `generated.at`** only for meaningful content changes (not formatting, whitespace, or link repair)
- **Use `x-okf-bundle-*`** for custom frontmatter keys; consumers must not reject unknown keys and producers must preserve keys they do not know

## References

- [1] [OKF v0.3 spec](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md)
- [2] [Template repository](https://github.com/VasilevNStas/opencode-templates)
````

#### Ключевые решения

**`What's here` — четыре категории** Не перечисляем каждый файл, только категории. Полный список — в `index.md`;
**`Template version` — четыре поля** Version, Installed, Last updated, Source. `Last updated` отдельно от `Installed` — обновление и установка разные события;
**`OKF base + extensions` — самая важная секция** Таблица: что стандартное → что наше. Список должен **обновляться** при добавлении расширений;
**`How to update` — три категории** Never / Always / Diff. Критично, чтобы `--update` не затирал пользовательские данные;
**`Rules` — 3 правила** Never commit, never secrets, update `generated.at`;
**`_meta.md` почти не меняется.** При первичной установке — заполняется. При обновлении — версия. В остальное время — статичен;

#### Частые ошибки

**Ошибка 1: дублирование с AGENTS.md** «Этот проект — Ruby gem» — это в AGENTS.md.
**Ошибка 2: нет версии** Непонятно, что за bundle.
**Ошибка 3: версия не совпадает с `.template-version`**
**Ошибка 4: нет списка расширений над OKF**
**Ошибка 5: расширения устарели**
**Ошибка 6: нет правил обновления**
**Ошибка 7: `_meta.md` редактируется слишком часто** Должен меняться редко.
**Ошибка 8: `_meta.md` содержит секреты**
**Ошибка 9: нет `generated`**

### 9.7 Как они связаны

```text
навигация          защита
─────────          ──────
_files.md        _security.md
│                     │
│                     │
▼                     ▼
«где что»         «что можно»
│                     │
├─────────────────────┬───────────────┤
│                     │               │
▼                     ▼               ▼
_env.md           analysis/        _meta.md
«где развёрнуто»  «что нашли»       «что это»
```

**Связи:**

- `_setup.md` → `_env.md`: local vs non-local
- `_setup.md` → `_security.md`: правила `.env`
- `_security.md` → `_env.md`: где какие секреты
- `_files.md` → `_concepts.md`: файлы vs компоненты
- `_files.md` → `_codestyle.md`: какие файлы vs как называть
- `analysis/` → `_backlog.md`: finding → задача
- `_meta.md` → `AGENTS.md`: bundle vs проект
- `_meta.md` → `.template-version`: human vs machine

### 9.8 Общие принципы

**Принцип 1: разграничение уровней**

- `_files.md` — где файлы
- `_concepts.md` — что за компоненты
- `_env.md` — где окружения
- `_meta.md` — что за bundle

**Принцип 2: карты, не энциклопедии** `_files.md` и `_env.md` — curated. 15–30 записей, не 200.

**Принцип 3: безопасность — правила, не хранилище** `_security.md` не содержит секретов

**Принцип 4: находки — состояние, не задачи** `analysis/` описывает **что нашли**, не **что делать**

**Принцип 5: мета — отдельно от контента** `_meta.md` — про bundle, не про проект

### 9.9 Частые ошибки (все пять)

**Ошибка 1: смешение уровней** Файлы vs компоненты. Окружения vs setup. Bundle vs проект.
**Ошибка 2: файлы не растут** `_files.md` устарел. `analysis/` пуст. `_env.md` не обновлён.
**Ошибка 3: файлы растут бесконтрольно** `_files.md` с 100+ файлов.
**Ошибка 4: секреты в неправильном месте** В `_security.md`, `_env.md`, `_meta.md`.
**Ошибка 5: нет границ** `_files.md` дублирует `_concepts.md`. `_env.md` дублирует `_setup.md`.
**Ошибка 6: нет ссылок на связанные** `_security.md` без ссылки на `_env.md`. `analysis/` без ссылки на `_backlog.md`.

### 9.10 Упражнение

Возьмите свой проект. Пройдитесь по пяти файлам:

1. **`_files.md`** — сколько файлов? 15–30 или 100+? Каждый имеет `When to touch`?
2. **`_env.md`** — сколько окружений? Есть ли `Prod restrictions`? Все URL'ы рабочие?
3. **`_security.md`** — есть ли реальные секреты (проверьте срочно)? Порядок шагов при утечке правильный (revoke первым)?
4. **`analysis/`** — есть ли findings? Каждый имеет evidence, impact, recommendation?
5. **`_meta.md`** — версия совпадает с `.template-version`? Список расширений актуален?

**Тест:** покажите `_security.md` коллеге. Спросите: «Если ты случайно закоммитил токен — что делать?» Если ответ не совпадает с разделом «If a secret leaked» — перепишите.

## Глава 10. Польза: `index.md`, `log.md`, `SPEC_REFERENCE.md`, `.gitignore`, `.template-version`

### 10.1 Почему пять файлов в одной главе

Эти пять файлов объединены одним признаком: **их никто не читает при обычной работе**.

- `index.md` — OKF metadata bundle (root) + оглавление
- `log.md` — OKF хронологический лог
- `SPEC_REFERENCE.md` — выдержка из OKF v0.3
- `.gitignore` — защита от коммита
- `.template-version` — машинные метаданные

Ни один из них не участвует в повседневном цикле «issue → работа → PR». Но
они делают bundle целостным:

- `index.md` несёт `okf_version: "0.3"` и оглавление (recommended; при
  отсутствии `index.md` bundle всё ещё конформен)
- `log.md` хранит хронологию изменений bundle (опционален; наш шаблон
  включает валидный лог, user-owned)
- `SPEC_REFERENCE.md` даёт офлайн-доступ к спеке и нашим расширениям
- `.gitignore` снижает риск утечки
- `.template-version` использует `init-okf --update`

Это **фундамент**, на котором стоят остальные файлы: невидимый, но полезный.

### 10.2 `index.md` — OKF bundle metadata + оглавление

#### Зачем

`index.md` — **резервированное имя в OKF**. Он может быть на любом уровне:

- **bundle-root `index.md`** может иметь frontmatter с метаданными:
  `okf_version: "0.3"` (строка в кавычках), `title`, `description`,
  `license` (SPDX или путь к файлу лицензии); producer, перегенерирующий
  root `index.md`, **обязан сохранить** существующий frontmatter (включая
  неизвестные/`x-` ключи);
- **subdirectory `index.md`** frontmatter **не имеет** — только оглавление
  содержимого директории.

В чистом OKF `index.md` — оглавление; в нашем шаблоне основной контекст
проекта лежит в `AGENTS.md` (OpenCode читает его автоматически). Root
`index.md` объявляет версию OKF и даёт оглавление bundle. Отсутствие
`index.md` не нарушает конформность: reserved-файлы проверяются только когда
присутствуют.

#### Анатомия

```markdown
---
okf_version: "0.3"
title: "Knowledge Bundle Index"
description: "Entry point for the .opencode/ OKF bundle"
---

# Index

This directory is an OKF bundle. See `_meta.md` for what it is and how
to work with it.

## Entry point

- **Project context:** `AGENTS.md` — start here

## Reference files

See the full list in `AGENTS.md` (section "Reference files")

## Dynamic artifacts

- **Issues:** `issue/`
- **Playbooks:** `playbook/`
- **Pull requests:** `pr/`
- **Analysis findings:** `analysis/index.md`
- **Runbooks:** `runbooks/index.md`
- **Archive:** `archive/`

## Work log

- `WORK_LOG.md` — chronological sessions (local only)

## OKF spec

- `SPEC_REFERENCE.md` — extract of OKF v0.3

## Log

- `log.md` — chronological OKF log (`## YYYY-MM-DD`, newest first)
```

Тело `index.md` состоит из секций; каждая секция — заголовок и bullet-список
вида `* [Title](relative-url) - short description`. Записи SHOULD включать
краткое описание концепта. Producer MAY генерировать `index.md`
автоматически; consumer MAY синтезировать его при отсутствии.

#### Ключевые решения

- **`okf_version: "0.3"`** — рекомендованное объявление версии bundle.
- **Frontmatter сохраняется при регенерации** — требование OKF v0.3: не
  удаляйте пользовательские ключи (title, description, license, `x-*`).
- **Subdirectory `index.md` без frontmatter** — иначе это нарушение
  структуры reserved-файла.
- **Вводная строка `This directory is an OKF bundle`** — что это.
- **Ссылка на `_meta.md`** — для тех, кто хочет понять bundle глубже.
- **Секции `Entry point`, `Reference files`, `Dynamic artifacts`, `Work log`,
  `OKF spec`, `Log`** — навигация; не дублируют таблицу из `AGENTS.md`,
  а ссылаются на неё (правило «link, don't duplicate»).

#### Частые ошибки

**Ошибка 1: дублирование `AGENTS.md`** — список reference files в
`index.md` и `AGENTS.md` неизбежно рассинхронизируется. Только ссылка.
**Ошибка 2: `index.md` содержит контент** — это оглавление, не энциклопедия.
**Ошибка 3: frontmatter у subdirectory `index.md`** — запрещён в v0.3.
**Ошибка 4: `type: index` у root `index.md`** — reserved-файл не является
concept document; его frontmatter — метаданные, а не `type`.
**Ошибка 5: генератор затирает frontmatter root `index.md`** — производитель
обязан сохранять существующие метаданные.

### 10.3 `log.md` — OKF log (user-owned)

#### Зачем

`log.md` — **второе резервированное имя в OKF**. Он существует на любом
уровне и описывает хронологию изменений bundle.

- **Frontmatter отсутствует**.
- Записи сгруппированы по датам, **новые сверху**.
- Заголовок даты — `## YYYY-MM-DD` (ISO 8601).
- Записи — проза; ведущее жирное слово (`**Update**`, `**Creation**`,
  `**Deprecation**`) — конвенция, не требование.

В нашем шаблоне `log.md` — **настоящий OKF-лог**, который пользователь ведёт
для истории изменений bundle. Он лежит в `NEVER_OVERWRITE`, поэтому
`--update` его не затирает. Это не указатель на другие логи.

#### Анатомия

```markdown
# Log

## 2026-09-22

**Update** Added streaming mode docs to `_concepts.md`.

## 2026-09-21

**Creation** Bundle initialized from the opencode-templates starter.
For session-level records, see `WORK_LOG.md`; for decisions, see
`_decisions.md`.
```

#### Ключевые решения

**Без frontmatter** — reserved-файл `log.md` не имеет YAML-шапки.

**Даты `## YYYY-MM-DD`** — новые сверху; так работает хронология.

**Не указатель** — OKF v0.3 ожидает хронологический лог, а не отсылку на
другие файлы. Отдельные журналы (`WORK_LOG.md`, `_decisions.md`, `_meta.md`)
остаются на своих местах, а `log.md` хранит историю самого bundle.

**User-owned** — файл перенесён в `NEVER_OVERWRITE`, чтобы история не
терялась при обновлении шаблона.

#### Если `log.md` не нужен

`log.md` **опционален** в OKF v0.3. Если вы его не используете:

1. Удалите `log.md`.
2. Уберите ссылки на него из `index.md`, `AGENTS.md` и `_meta.md`.
3. Bundle останется conformant: отсутствие `log.md` не нарушает проверку
   reserved-файлов.

#### Частые ошибки

**Ошибка 1: frontmatter в `log.md`** — запрещён.
**Ошибка 2: записи без дат** — нужны заголовки `## YYYY-MM-DD`, новые сверху.
**Ошибка 3: `log.md` вместо хронологии — указатель** — так больше нельзя:
ссылки на другие файлы оставляйте в `_meta.md`/`index.md`.
**Ошибка 4: файл в списке template-owned** — лог должен быть user-owned,
иначе история затрётся при `--update`.
**Ошибка 5: нет ссылки из `index.md`/`AGENTS.md`** — читатель не найдёт лог.

### 10.4 `SPEC_REFERENCE.md` — OKF v0.3 extract

#### Зачем

Отвечает на вопрос: **«Что такое OKF v0.3?»** — не выходя в Интернет.

Полная спецификация живёт в
[`open-knowledge-format/open-knowledge-format`](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md).
Но:

- не всегда есть доступ к интернету;
- полная спека большая;
- в нашем шаблоне есть расширения и конвенции, которых нет в оригинале.

Поэтому — **локальная выдержка** с пометками о наших особенностях.

#### Анатомия

````markdown
---
type: spec-reference
title: "OKF v0.3 — Open Knowledge Format"
description: "Extract of the Open Knowledge Format specification for representing knowledge as markdown files"
resource: "https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md"
generated: { by: human:creator, at: 2026-09-22T00:00:00Z }
status: stable
stale_after: 2027-12-31
tags: [okf, meta, spec]
sources:
  - id: okf-spec
    resource: https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md
    title: OKF v0.3 specification
    author: team:open-knowledge-format
    last_modified: 2026-11-18
  - id: okf-blog-v03
    resource: https://cloud.google.com/blog/products/data-analytics/introducing-okf-v0-3
    title: Introducing OKF v0.3
    author: team:google-cloud
    last_modified: 2026-11-18
---

> **This is an extract, not the full specification.** Original:
> [SPEC.md](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md)
> For how this bundle uses OKF, see [_meta.md](_meta.md)

## What OKF is

An open format for representing knowledge — metadata, context, and analytics
around data and systems. Designed to be created by humans, generated by
agents, exchanged across organizations, and consumed by both.

**Key principle:** minimalism. No central schema registry, no mandatory
tooling. If you can `cat` a file, you can read OKF. If you can `git clone`,
you can distribute it.

**Bundle** — the OKF term for a directory of concept documents. In this
project the bundle is `.opencode/`.

## Bundle structure

```
bundle/
├── index.md           # optional bundle metadata + table of contents
├── log.md             # optional date-grouped change history
├── <concept>.md       # concept document
├── <asset>            # any non-.md asset
└── <subdirectory>/
    ├── index.md       # table of contents, NO frontmatter
    ├── <concept>.md
    └── ...
```

`index.md` and `log.md` are reserved names and are never concepts. Both are
optional. Files and directories whose names start with `.` are not part of
the bundle.

## Concept documents

A `.md` file is a **concept** only when it has YAML frontmatter with a
non-empty `type`. A `.md` file without frontmatter or without `type` is not
a concept (README.md, AGENTS.md, CONTRIBUTING.md and SKILL.md are allowed
inside a bundle and do not affect conformance). Non-`.md` files are assets.

### 1. YAML frontmatter

The file must start with a line exactly `---` and the frontmatter ends at
the next line exactly `---`. The block must parse as a YAML 1.2 core-schema
mapping. Do not duplicate keys. Quote values that could be read as numbers
or booleans (for example `okf_version: "0.3"`). Do not use custom YAML tags.

```yaml
---
type: <Type name> # REQUIRED for a concept
title: <Optional display name>
description: <Optional one-line summary>
resource: <Optional canonical URI or path>
tags: [<tag>, <tag>] # scalar value = one tag
generated: { by: human:<id>, at: 2026-06-30T14:00:00Z }
verified:
  - by: human:<id>
    at: 2026-07-01T09:00:00Z
status: stable # draft | stable | deprecated
stale_after: 2027-12-31
sources:
  - id: source-id
    resource: https://example.com
    title: Source title
    author: team:<id>
    last_modified: 2026-06-15
    usage_count: 12
usage_window: { from: 2026-06-01, to: 2026-06-30 }
---
```

**Required:** `type` (concept documents only). **Recommended:** `title`,
`description`, `resource`, `tags`. All other fields are optional.

#### Actors

`by` values and `sources[].author` use the actor convention: `human:<id>`,
`team:<id>`, `process:<id>`, or `<producer>/<version>` (for example
`reference_agent/gemini-2.5-pro`). Producers may use other schemes;
consumers must accept other schemes as non-human. Only `human:` counts as
human verification.

#### Timestamps

All timestamps (`generated.at`, `verified[].at`, `stale_after`,
`sources[].last_modified`, `usage_window.from/to`) use RFC 3339: either a
date-time with an offset (`2026-06-30T14:00:00Z`) or a date-only value
(`2026-06-30`, meaning 00:00 UTC). A date-time without an offset is invalid.
Consumers must accept quoted strings and YAML-native timestamps. Producers
should use date-time for `generated.at` and `verified[].at`.

#### Trust, lifecycle and provenance

- `generated`: `by` is required; `at` is the last meaningful change. Trivial
  edits do not change it. A missing `generated` is allowed.
- `verified`: a list of events, each requiring both `by` and `at`. A bare
  mapping `verified: {by, at}` must be treated as a one-element list.
  Malformed entries missing `by` or `at` are ignored. Only **current**
  events count: an event is current when `event.at >= generated.at`, or
  when `generated` is absent. Older events are history only. Trust tiers are
  derived from current events: no current event → `unverified`; only
  non-human actors → `machine-confirmed`; any current event with
  `human:<id>` → `human-reviewed`.
- `status`: `draft`, `stable`, or `deprecated`. Absent means `stable`.
  Unknown status values are not stable; consumers should keep and show the
  raw value.
- `stale_after`: an absolute instant. Stale when `now >= stale_after`;
  stale means re-check, not false. Omit it when unknown; null/empty means
  absent. An unparseable value must not be treated as fresh; consumers
  should show it as malformed. Staleness must be decided from `stale_after`
  only, not from `generated.at`.
- `sources`: each entry requires `resource` (URL, path, or scope
  descriptor). Optional: `id` (stable key; should be present when the body
  cites the source), `title`, `author`, `usage_count` (coarse liveness and
  adoption signal — not a score or ranking), `last_modified` (recency).
  `usage_window: {from, to}` may be a sibling of `sources` or carried by an
  entry; a per-entry window applies only to that entry. There is no
  credibility score or lineage field; consumers may propagate provenance
  recursively.
- Per-claim attribution uses Markdown footnotes: a footnote label must
  equal a `sources[].id`. Labels are keys, not positional indexes.
- `superseded_by`: path to a replacement concept; meaningful only with
  `status: deprecated`. Consumers filtering for current knowledge should
  follow it and show the replacement.

#### Extension keys

Producers may add keys at any level, including inside `sources` entries,
`generated`, `verified` entries, `executor`, and `attester`. Consumers must
not reject unknown keys and editors must preserve them. Future OKF versions
never define keys starting with `x-`; producers should namespace their own
keys as `x-<producer>-<name>`.

### 2. Body (Markdown)

Body text is CommonMark with GFM tables and `[^label]` footnotes; do not
depend on other extensions. Structured Markdown (headings, lists, tables,
code blocks) is recommended for humans and agent extraction.

Conventional headings are only:

| Heading         | Purpose                                         |
| --------------- | ----------------------------------------------- |
| `# Schema`      | Structured description of fields/columns        |
| `# Examples`    | Usage examples                                  |
| `# Computation` | Sanctioned computation for Attested Computation |

There is no body `# Citations` section; use `sources:` in frontmatter and
footnotes for per-claim attribution.

## Path resolution and links

Links use standard Markdown `[text](target)` or reference-style links;
`[[wikilinks]]` are not OKF links. A link asserts an untyped relationship;
surrounding text conveys its type. Only the directory tree defines hierarchy.

A path value (in `resource`, `sources[].resource`, `computation`,
`executor.resource`, `attester.resource`, `superseded_by`, or a link) is
resolved as follows:

- a bare path without a leading `/` resolves **from the directory of the
  containing file**;
- a path with a leading `/` resolves **from the bundle root**;
- a value with a scheme (`https:`) is an absolute URL.

Both in-bundle forms are valid. Values resolving outside the bundle root
are external; consumers must not read them from the local filesystem. Link
targets are URI references (RFC 3986); percent-encode reserved characters;
paths are case-sensitive.

**Backward-compatibility fallback:** consumers reading a bundle that
declares `okf_version` 0.2 or earlier, or declares no version, may retry
bare path resolution from the bundle root.

Consumers must accept broken links; a link may point to knowledge not yet
written. `references/` is a conventional location for copied external
material, run instructions, and code; it is not required.

## Index and log files

### `index.md` (§8)

`index.md` may exist at any directory level. A **subdirectory** `index.md`
must not have frontmatter. A **bundle-root** `index.md` may have optional
frontmatter metadata: `okf_version` (quoted string, e.g. `"0.3"`), `title`,
`description`, `license` (SPDX identifier or path to a license file). A
producer that regenerates the bundle-root `index.md` **must keep** its
existing frontmatter (including extension keys).

The body has one or more sections; each heading groups entries as bullet
items such as `* [Title](relative-url) - short description`. Entries should
include the concept description. Producers may auto-generate `index.md`;
consumers may synthesize one when it is missing.

### `log.md` (§9)

`log.md` may exist at any level and must not have frontmatter. It is a flat
list of entries grouped by date, newest date first. Date headings must use
ISO 8601 `## YYYY-MM-DD`. Entries are prose; a leading bold word such as
`**Update**`, `**Creation**`, or `**Deprecation**` is a convention, not a
requirement.

## Attested Computation

`type: Attested Computation` is a concept describing a sanctioned
computation that an agent may execute with supplied parameter values.

- `runtime` — **required** execution environment.
- `parameters` — optional list of `{name, type, required}` entries; `name`
  and `type` are required, `required` defaults to false.
- `computation` — optional path to the computation file. When absent, the
  inline computation is the first fenced code block inside a section headed
  `# Computation` (any ATX heading level; the section ends at the next
  heading of the same or higher level). If neither exists, the concept is
  not attestable. Producers should include exactly one fenced block.
- `executor` — optional `{resource: <path>, receipt: [<field>, ...]}`.
- `attester` — optional `{resource: <path>}` pointing to deterministic
  attestation code (not an LLM).

Consumers must not show a value as attested unless both `runtime` and
`attester` are present. The agent may choose permitted parameter values but
must not write or edit the computation. The attester returns a mapping with
at least `ok: true|false` and an optional `reason` string. Failed
attestation should be shown, not silently dropped; gating on it is consumer
policy. Verification checks the definition; attestation checks a single
run. A deprecated or stale definition may still attest successfully, and a
freshly verified definition still needs each run attested.

## Conformance

A bundle is conformant with OKF v0.3 when:

1. every frontmatter block in a `.md` file under the bundle root parses as
   a YAML mapping (§4); and
2. each reserved file (`index.md`, `log.md`) agrees with §8/§9 when present.

Non-concept `.md` files without frontmatter or `type` do not break
conformance.

Consumers must not reject a bundle because of missing optional frontmatter
fields, unknown `type` values, unknown extension keys, broken cross-links,
or missing `index.md`. They must resolve both in-bundle path forms, must
not read external targets from the local filesystem, must not treat
`index.md`/`log.md` as concepts, must not reject unknown keys at any level,
must not treat unparseable `stale_after` as fresh, must not show values as
attested without `runtime` and `attester`, and must derive trust tiers only
from current verification events. Consumers should decide staleness only
from `stale_after`, show failed attestation, and accept absent/empty/null
values. A scalar `tags` value is one tag (do not split on commas).

## Versioning

Versions use `<major>.<minor>`. Before 1.0, minor releases may contain
breaking changes; each breaking change is listed with any available
fallback. From 1.0 onward, minor releases are additive only. A bundle
declares its version with `okf_version` in the bundle-root `index.md`.
Consumers that see an unknown version should make a best effort and should
not refuse the bundle. Bundles declaring 0.2 or earlier, or no version, may
use the fallbacks defined in the specification, including retrying bare
path resolution from the bundle root.

## OKF goals

1. Define a universal format that enrichment agents can write to
2. Tell consumption agents how to read and traverse the knowledge
3. Make knowledge exchangeable across systems and organizations
4. Standardize a minimal set of required fields

## Non-goals

- Defining a fixed taxonomy of concept types
- Prescribing storage or query infrastructure
- Replacing domain-specific schemas (Avro, Protobuf, OpenAPI) — OKF
  references them, does not replace them
````

#### Ключевые решения

**Blockquote в начале** — сразу говорит: «это выдержка, не оригинал», и даёт
ссылку на полный текст.

**Пометки «In this bundle»** — места, где наш bundle следует OKF v0.3:

- root `index.md` несёт `okf_version: "0.3"`; subdirectory `index.md` и
  `log.md` — без frontmatter;
- `x-okf-bundle-*` — namespace кастомных ключей;
- `sources` + footnotes вместо body `# Citations`;
- path resolution: bare — от директории файла, `/` — от корня bundle;
- trust tiers — только по current-событиям `verified`.

**`type: spec-reference`** — собственный тип концепта для этой выдержки.

**`resource`** — ссылка на каноническую спецификацию.

#### Частые ошибки

**Ошибка 1: полная копия спеки без пометок** — нужна именно выдержка.
**Ошибка 2: нет ссылки на оригинал** — читатель не сможет проверить детали.
**Ошибка 3: устаревшая версия OKF** — при выходе новой версии обновите
`SPEC_REFERENCE.md`, `_meta.md` и эту главу.
**Ошибка 4: `sources` без `resource`** — обязательное поле записи.
**Ошибка 5: body `# Citations`** — в v0.3 используйте `sources:` и footnotes.

### 10.5 `.gitignore` — commit protection

#### Зачем

Защита от случайного коммита. `.opencode/` — локальный, никогда не должен попасть в репозиторий.

Основная защита — `.git/info/exclude` на уровне репозитория. Но есть **два уровня защиты**:

1. **Внешний**: `.git/info/exclude` в репозитории проекта
2. **Внутренний**: `.gitignore` внутри `.opencode/`

Первый защищает директорию целиком. Второй — на случай, если директория всё-таки попала в git.

#### Анатомия

```gitignore

# Local-only data — never commit

# Work log is personal memory
WORK_LOG.md

# Template version marker
.template-version

# Active issue artifacts
issue/
playbook/
pr/

# Archive
archive/

# Temporary files
tmp/

# Analysis is usually local
analysis/*.md
!analysis/index.md
!analysis/_finding.md
```

#### Ключевые решения

**Комментарий в начале** — объясняет, зачем файл

**`WORK_LOG.md`** — самый важный игнор. Это личная память, не часть bundle.
**`.template-version`** — машинный маркер, не нужен в git

**Директории `issue/`, `playbook/`, `pr/`, `archive/`** — динамические, локальные
**`tmp/`** — временные файлы

**`analysis/*.md` с исключениями.** Конкретные findings — локальные
Но `index.md` и `_finding.md` (шаблон) — часть bundle, не игнорируются

**Pattern `!`** — восстановление файла из игнора

#### Что НЕ игнорировать

- `AGENTS.md`, `_*.md`, `index.md`, `log.md` — часть bundle
- `SPEC_REFERENCE.md` — часть bundle
- `analysis/index.md`, `analysis/_finding.md` — часть bundle
- `runbooks/index.md`, `runbooks/_runbook.md` — часть bundle

Только **пользовательские данные** игнорируются

#### Частые ошибки

**Ошибка 1: игнорировать всё в `.opencode/`** `*` — слишком грубо. Bundle — часть проекта, его шаблонные файлы полезны. Но иногда лучше содержимое хранить локально.
**Ошибка 2: не игнорировать `WORK_LOG.md`** Личная память, не для git
**Ошибка 3: не игнорировать `.template-version`**
**Ошибка 4: игнорировать `analysis/index.md`** Это часть bundle
**Ошибка 5: нет комментария в начале** Читатель не понимает, зачем файл

### 10.6 `.template-version` — machine-readable version

#### Зачем

Машинный файл для `init-okf --update`. Без него скрипт не знает, от какой версии отталкиваться.

#### Отличие от `_meta.md`

| `.template-version`    | `_meta.md`             |
| ---------------------- | ---------------------- |
| Machine-readable       | Human-readable         |
| Простой текст          | Markdown с frontmatter |
| Читают скрипты         | Читают люди            |
| Без frontmatter        | С frontmatter          |
| Скрытый (`.` в начале) | Видимый                |

Оба содержат одну и ту же информацию — версию шаблона. Но в разных форматах.

#### Анатомия

```text
version: 0.3.0
installed: 2026-12-20
source: /home/user/Projects/opencode-templates
```

**Три строки.** Простой `key: value` формат. Парсится любым скриптом.

#### Ключевые решения

**Не markdown** Файл без расширения — просто `.template-version`. Потому что это не концепт OKF, а служебный маркер.

**Не содержит frontmatter** Frontmatter — для OKF-концептов. Это не концепт.

**Скрытый файл** `.` в начале — не отображается в обычном `ls`. Не отвлекает.

**Обновляется автоматически** `init-okf` перезаписывает при `--update`.

#### Создание

При `init-okf` (install):

```bash
{
  echo "version: $(read_template_version)"
  echo "installed: $(date +%Y-%m-%d)"
  echo "source: $TEMPLATE_REPO"
} > "$oc/.template-version"
```

При `--update`:

```bash
write_version_file "$oc"
```

#### Частые ошибки

**Ошибка 1: `.template-version` в git** Не должен — это локальный маркер
**Ошибка 2: `.template-version` с frontmatter** Это не концепт OKF
**Ошибка 3: версия не совпадает с `_meta.md`** Проверяйте
**Ошибка 4: нет поля `source`** Непонятно, откуда установлен
**Ошибка 5: формат не парсится** Используйте `key: value`, не свободный текст

### 10.7 Как они связаны

```text

                    index.md
                        │
                        │  ссылается на
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
    AGENTS.md       _meta.md        SPEC_REFERENCE.md
        │               │
        │               │  ссылается на
        │               ▼
        │           log.md
        │               │
        │               │  ссылается на
        │               ▼
        │       WORK_LOG.md / _decisions.md
        │
        │  защищён
        ▼
    .gitignore
        │
        │  игнорирует
        ▼
    .template-version
```

**Связи:**

- `index.md` → `AGENTS.md`, `_meta.md`, `SPEC_REFERENCE.md`
- `index.md` → `log.md`
- `log.md` может ссылаться на `WORK_LOG.md`/`_decisions.md` в записях, но остаётся самостоятельным OKF-логом
- `_meta.md` → `SPEC_REFERENCE.md`
- `_meta.md` → `.template-version` (совпадение версий)
- `.gitignore` → `.template-version` (игнорирует)

### 10.8 Общие принципы

**Принцип 1: utility-файлы не читаются при обычной работе.** Но они делают bundle целостным и проверяемым.
**Принцип 2: OKF-резервированные имена.** `index.md` и `log.md` — по спеке.
**Принцип 3: не дублировать.** `log.md` — самостоятельный OKF-лог (не указатель), `index.md` не дублирует `AGENTS.md`, а ссылается на него.
**Принцип 4: два уровня защиты.** `.gitignore` + `.git/info/exclude`.
**Принцип 5: два представления версии.** `.template-version` для скриптов, `_meta.md` для людей.

### 10.9 Частые ошибки (все пять)

**Ошибка 1: utility-файлы содержат лишний контент.** `index.md` — оглавление; `log.md` — хронологический лог, не энциклопедия.
**Ошибка 2: файлы устаревают.** `index.md` не обновляется при добавлении новых директорий. `_meta.md` версия не совпадает.
**Ошибка 3: `.gitignore` не покрывает всё.** `WORK_LOG.md` попадает в git.
**Ошибка 4: `.template-version` не парсится скриптом.** Формат сломан.
**Ошибка 5: `SPEC_REFERENCE.md` устарел.** OKF выпустил новую версию — выдержка старая.
**Ошибка 6: `index.md` не упоминает новые директории.** Добавили `runbooks/` — `index.md` не знает.

### 10.10 Упражнение

Возьмите свой проект. Пройдитесь по пяти файлам:

1. **`index.md`** — содержит ли ссылку на `_meta.md`? Не дублирует ли `AGENTS.md`? Есть ли `okf_version: "0.3"`?
2. **`log.md`** — без frontmatter? Записи `## YYYY-MM-DD` новыми сверху? Это полноценный OKF-лог, а не указатель?
3. **`SPEC_REFERENCE.md`** — есть ли blockquote «This is an extract»? Пометки «In this bundle»? Ссылка на оригинал v0.3?
4. **`.gitignore`** — игнорирует `WORK_LOG.md`? `.template-version`? Директории `issue/`, `playbook/`, `pr/`? Не игнорирует ли слишком много?
5. **`.template-version`** — версия совпадает с `_meta.md`? Формат `key: value`?

**Тест:** удалите `.template-version` и попробуйте `init-okf --update`. Если падает — вы поняли, зачем файл.

### 10.11 Что дальше

Part II закончен. Мы разобрали все файлы bundle:

- `AGENTS.md` — точка входа.
- `_setup`, `_concepts`, `_glossary` — onboarding.
- `_templates`, `_worklog`, `_backlog`, `_decisions`, `_codestyle`, `_commands` — daily work.
- `_ci`, `_troubleshooting`, `runbooks/` — diagnostics.
- `_files`, `_env`, `_security`, `analysis/`, `_meta` — navigation & safety.
- `index.md`, `log.md`, `SPEC_REFERENCE.md`, `.gitignore`, `.template-version` — utility.

В **[Part III](../textbook_ru/guide_ru_part_III.md)** — workflows. Сценарии: issue lifecycle, session lifecycle, CI failure, prod incident, deep analysis, planning. Не файлы, а **процессы**.
