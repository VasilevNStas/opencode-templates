# init-okf — подробное руководство

## Назначение

`init-okf` устанавливает или обновляет шаблонную коллекцию файлов `.opencode/`
в проекте. Это локальный OKF v0.3 knowledge bundle: архитектура, правила,
справочник команд, рабочие процессы и динамические артефакты.

OpenCode читает `.opencode/AGENTS.md` автоматически. Для Claude Code, Codex,
Cursor, Copilot и других AGENTS.md-совместимых инструментов можно добавить
опциональные корневые адаптеры (`--adapters`) — они не создаются по умолчанию.

`init-opencode` оставлен как legacy-алиас для `init-okf`.

---

## Установка скрипта

### Через symlink (рекомендуется)

```bash
# Клонируйте этот репозиторий куда-нибудь на диск (например):
git clone https://github.com/VasilevNStas/opencode-templates ~/ai/opencode-templates

# Создайте символическую ссылку в PATH (подставьте свой путь):
mkdir -p ~/.local/bin
ln -sf ~/ai/opencode-templates/bin/init-okf ~/.local/bin/init-okf
chmod +x ~/.local/bin/init-okf
```

Legacy-алиас (необязательно, если нужны старые команды):

```bash
ln -sf ~/ai/opencode-templates/bin/init-opencode ~/.local/bin/init-opencode
chmod +x ~/.local/bin/init-opencode
```

### Через копирование

```bash
git clone https://github.com/VasilevNStas/opencode-templates ~/ai/opencode-templates
cp ~/ai/opencode-templates/bin/init-okf ~/.local/bin/
chmod +x ~/.local/bin/init-okf
```

### Проверка

```bash
init-okf --help
```

Если виден usage — всё работает.

---

## Переменные окружения

| Переменная               | Назначение                                                  |
| ------------------------ | ----------------------------------------------------------- |
| `OKF_TEMPLATE_REPO`      | Путь к корню репозитория шаблонов (рекомендуется)           |
| `OPENCODE_TEMPLATE_REPO` | Legacy-алиас для `OKF_TEMPLATE_REPO`                        |
| `TMPDIR`                 | Каталог временных файлов для внутренних diff/merge операций |

По умолчанию `TEMPLATE_REPO` равен `~/Projects/opencode-templates`. Скрипт
**не определяет путь по своему расположению**; если клон лежит в другом месте,
задайте переменную окружения.

Добавьте в `~/.zshrc`, `~/.bash_profile` или `~/.bashrc`:

```bash
export OKF_TEMPLATE_REPO=<путь_к_клону_opencode_templates>
```

Например:

```bash
export OKF_TEMPLATE_REPO=~/ai/opencode-templates
```

Или задайте разово:

```bash
OKF_TEMPLATE_REPO=~/work/opencode-templates \
  init-okf ~/Projects/my-app
```

Если заданы обе переменные, используется `OKF_TEMPLATE_REPO`. Путь всегда
фиксируется в `.opencode/.template-version`.

---

## Режимы работы

### 1. Установка (по умолчанию)

```bash
init-okf ~/Projects/my-app
```

Что происходит:

1. Проверяет, что `template/` существует и содержит `.md`-файлы;
2. Если `.opencode/` уже есть — переносит его в
   `.opencode.bak.<YYYYMMDD-HHMMSS>/`;
3. Копирует всё содержимое `template/` в `.opencode/`;
4. Создаёт пустые динамические директории: `issue/`, `playbook/`, `pr/`,
   `archive/`;
5. Записывает `.opencode/.template-version` (версия шаблона, дата установки,
   путь-источник);
6. Выводит следующие шаги и подсказку про `--adapters`.

По умолчанию корень проекта **не изменяется**: создаётся только `.opencode/`.
Это родной режим для OpenCode. Для других агентов добавьте `--adapters`.

### 2. Установка с анализом (`--analyze`)

```bash
init-okf --analyze ~/Projects/my-app
```

То же, что обычная установка, но в подсказках агенту предлагается
проанализировать репозиторий, команды сборки, зависимости и архитектуру,
затем заполнить все файлы реальными данными вместо заглушек.

### 3. Обновление (`--update`)

```bash
init-okf --update ~/Projects/my-app
```

Обновляет только template-owned файлы, если они отличаются от текущего
шаблона. Пользовательские файлы не трогает.

Что именно происходит:

| Файл / директория                                                                                                                                                                                                                             | Поведение                             | Почему                                                                                              |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `AGENTS.md`                                                                                                                                                                                                                                   | обновляется                           | Точка входа и структура workflow                                                                    |
| `index.md`                                                                                                                                                                                                                                    | обновляется с сохранением frontmatter | OKF v0.3 требует сохранять существующий frontmatter bundle-root `index.md`; тело берётся из шаблона |
| `SPEC_REFERENCE.md`                                                                                                                                                                                                                           | обновляется                           | Выдержка из OKF v0.3                                                                                |
| `_api.md`, `_ci.md`, `_codestyle.md`, `_commands.md`, `_env.md`, `_files.md`, `_glossary.md`, `_meta.md`, `_performance.md`, `_release.md`, `_security.md`, `_setup.md`, `_templates.md`, `_testing.md`, `_troubleshooting.md`, `_worklog.md` | обновляются                           | Template-owned справочники и правила                                                                |
| `analysis/index.md`, `analysis/_finding.md`, `runbooks/index.md`, `runbooks/_runbook.md`                                                                                                                                                      | обновляются                           | Template-owned индексы и шаблоны                                                                    |
| `WORK_LOG.md`                                                                                                                                                                                                                                 | не обновляется                        | История рабочих сессий                                                                              |
| `_backlog.md`                                                                                                                                                                                                                                 | не обновляется                        | Пользовательский бэклог                                                                             |
| `_concepts.md`                                                                                                                                                                                                                                | не обновляется                        | Заполняется под конкретный проект                                                                   |
| `_decisions.md`                                                                                                                                                                                                                               | не обновляется                        | ADR-журнал решений                                                                                  |
| `log.md`                                                                                                                                                                                                                                      | не обновляется                        | User-owned OKF-лог, `## YYYY-MM-DD`                                                                 |

Динамические артефакты, которые вы создаёте сами (`issue/*`, `playbook/*`,
`pr/*`, `archive/*`, а также дополнительные файлы в `analysis/` и `runbooks/`),
`--update` не трогает — их нет в `ALWAYS_OVERWRITE`.

Адаптеры:

- без `--adapters` обновляются только уже существующие managed-блоки;
- с `--adapters` создаются недостающие и обновляются существующие;
- без `--adapters` новые корневые `AGENTS.md`/`CLAUDE.md` не создаются.

### 4. Предпросмотр (`--diff`)

```bash
init-okf --diff ~/Projects/my-app
```

Показывает unified diff для каждого файла, который изменился бы при
обновлении, включая root `index.md` с учётом сохранения frontmatter и
существующие adapter-блоки. Ничего не записывает.

### 5. Корневые адаптеры (`--adapters`)

```bash
init-okf --adapters ~/Projects/my-app
init-okf --update --adapters ~/Projects/my-app
```

Добавляет managed-блок в корневые `AGENTS.md` и `CLAUDE.md`:

- если файла нет — создаёт его;
- если файл уже есть — **не перезаписывает** пользовательский текст, а
  дописывает managed-блок;
- если managed-блок уже есть — заменяет только его содержимое;
- маркеры блока: `<!-- okf-bundle:start -->` и `<!-- okf-bundle:end -->`.

Содержимое `AGENTS.md` (для Codex, Copilot, Cursor/Grok, OpenCode и других):

```markdown
<!-- okf-bundle:start -->

## OKF project bundle

The canonical knowledge bundle for this project lives in `.opencode/`.
Read `.opencode/AGENTS.md` before starting work, then load the files it
references lazily.
<!-- okf-bundle:end -->
```

Содержимое `CLAUDE.md` (для Claude Code):

```markdown
<!-- okf-bundle:start -->

@AGENTS.md
@.opencode/AGENTS.md
<!-- okf-bundle:end -->
```

### 6. Удаление адаптеров (`--remove-adapters`)

```bash
init-okf --remove-adapters ~/Projects/my-app
```

Удаляет только содержимое между маркерами `okf-bundle:start/end` из
`AGENTS.md` и `CLAUDE.md`. Если после удаления в файле не осталось
непустого содержимого — файл удаляется. Пользовательский текст сохраняется.

---

## Совместимость с агентскими харнесами

| Агент               | Файл входа                       | Примечание                                                                                                                                                                                           |
| ------------------- | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| OpenCode            | `.opencode/AGENTS.md`            | Читается автоматически при старте; адаптеры не нужны                                                                                                                                                 |
| Codex               | root `AGENTS.md`                 | Читает `AGENTS.md` в корне и вложенных директориях; глобальный `~/.codex/AGENTS.md`                                                                                                                  |
| Claude Code         | `CLAUDE.md` или root `AGENTS.md` | Читает `CLAUDE.md`; root `AGENTS.md` читает сам с v2.1.277, если нет `CLAUDE.md`/`.claude/CLAUDE.md`/`CLAUDE.local.md` выше. Адаптер в `CLAUDE.md` импортирует `@AGENTS.md` и `@.opencode/AGENTS.md` |
| Cursor / Grok Build | root `AGENTS.md`                 | Поддерживает root и вложенные `AGENTS.md`                                                                                                                                                            |
| GitHub Copilot      | root `AGENTS.md`                 | Читает `AGENTS.md` в репозитории                                                                                                                                                                     |
| Gemini CLI          | `GEMINI.md` по умолчанию         | Чтобы читать `AGENTS.md`, добавьте `AGENTS.md` в `context.fileName` в настройках                                                                                                                     |

Важные ограничения:

- Адаптеры создаются **только по явному запросу** (`--adapters`), поэтому
  пользователю, которому нужен только OpenCode, ничего лишнего в корень
  проекта не попадает.
- Если вы не хотите автоматически менять корневые файлы, можно добавить
  сниппеты вручную — они приведены выше.
- Адаптеры ссылаются на локальный `.opencode/` bundle. Если bundle не
  коммитится, адаптеры тоже стоит держать локальными (не коммитить).
- `--remove-adapters` безопасен для ваших существующих `AGENTS.md`/`CLAUDE.md`:
  удаляется только наш managed-блок.
- При миграции со старой версии bundle автоматическая миграция не выполняется. Старые проекты можно оставить как есть, а новые начинать с v0.3.

---

## Структура установленных файлов

После `init-okf ~/Projects/my-app`:

```text
my-app/.opencode/
├── AGENTS.md                 ← Главная точка входа (concept)
├── WORK_LOG.md               ← История рабочих сессий (user-owned)
├── index.md                  ← OKF-метаданные bundle + оглавление (root frontmatter `okf_version: "0.3"`)
├── log.md                    ← OKF-лог (без frontmatter, `## YYYY-MM-DD`, user-owned)
├── SPEC_REFERENCE.md         ← Выдержка из OKF v0.3
├── _setup.md                 ← Как поднять проект локально
├── _concepts.md              ← Архитектура системы (user-owned)
├── _env.md                   ← Карта окружений (dev/staging/prod)
├── _codestyle.md             ← Правила код-стайла
├── _commands.md              ← Справочник команд
├── _files.md                 ← Где что в кодовой базе
├── _glossary.md              ← Глоссарий доменных терминов
├── _security.md              ← Политика безопасности
├── _troubleshooting.md       ← Частые проблемы и решения
├── _decisions.md             ← ADR (user-owned)
├── _backlog.md               ← Планируемые задачи (user-owned)
├── _worklog.md               ← Шаблон записи в лог сессий
├── _templates.md             ← Шаблоны для PR/issue/playbook
├── _ci.md                    ← CI воркфлоу и диагностика сбоев
├── _meta.md                  ← Организация самого bundle
├── _testing.md               ← Стратегия тестирования
├── _api.md                   ← API справочник (если есть публичный API)
├── _release.md               ← Процесс релизов
├── _performance.md           ← Мониторинг производительности
├── analysis/
│   ├── index.md              ← Индекс findings (без frontmatter)
│   └── _finding.md           ← Шаблон finding
├── runbooks/
│   ├── index.md              ← Индекс runbooks (без frontmatter)
│   └── _runbook.md           ← Шаблон runbook
├── issue/                    ← Пусто (заполняется при работе над issue)
├── playbook/                 ← Пусто (стратегии решения сложных задач)
├── pr/                       ← Пусто (описания pull requests)
└── archive/                  ← Пусто (архив завершённых issue)
```

---

## OKF v0.3: что важно знать о файлах

- **Concept document** — это `.md` с frontmatter и непустым `type`.
  `.md` без frontmatter/`type` — не concept (например, subdirectory
  `index.md`, `log.md` или README). Не-`.md` файлы — assets.
- **Frontmatter** — YAML 1.2 core schema между двумя `---`; не дублируйте
  ключи; цитируйте значения, похожие на числа/булевы.
- **`type` обязателен** только для concept documents. Типы не
  регистрируются централизованно; потребители обязаны принимать неизвестные
  `type`.
- **Timestamps — RFC 3339**: date-time с offset (`2026-09-22T00:00:00Z`) или
  date-only (`2026-09-22`). Date-time без offset невалиден.
- **Trust signals:** `generated: {by, at}`, `verified: [{by, at}]` (только
  current-события с `at >= generated.at`, либо все при отсутствии
  `generated`), `status: draft | stable | deprecated` (отсутствует = stable;
  неизвестный статус не stable), `stale_after`, `sources:`.
- **`sources`:** обязательный `resource`; опциональные `id`, `title`,
  `author`, `usage_count`, `last_modified`; `usage_window` бывает sibling
  `sources` или внутри entry. `sources[].id` используется как label для
  Markdown-footnotes (`[^label]`) для per-claim атрибуции.
- **Extension keys:** свои ключи называйте `x-<producer>-<name>` на любом
  уровне. Мы используем `x-okf-bundle-*` (`x-okf-bundle-state`,
  `x-okf-bundle-severity`, `x-okf-bundle-issue`, `x-okf-bundle-last-tested`,
  `x-okf-bundle-incident-date`). Будущие версии OKF никогда не занимают
  префикс `x-`.
- **Пути:** bare-path (`_setup.md`, `./sub/file.md`) резолвится от директории
  содержащего файла; leading `/` — от bundle root; `https:` — абсолютный URL.
- **`status`:** только `draft | stable | deprecated`; workflow-состояния
  (`in-progress`, `in-review`, `merged` и т.п.) храните в
  `x-okf-bundle-state`, а не в `status`.
- **Reserved-файлы:** root `index.md` может иметь frontmatter с
  `okf_version: "0.3"`; subdirectory `index.md` и `log.md` — **без**
  frontmatter. `log.md` содержит `## YYYY-MM-DD` (новые сверху).
- **Body:** CommonMark + GFM tables + `[^label]` footnotes. Conventional
  headings: `# Schema`, `# Examples`, `# Computation`; body-секции
  `# Citations` нет — используйте `sources:`.
- **Conformance:** все frontmatter-блоки парсятся как YAML mapping, каждый
  присутствующий reserved-файл соответствует структуре. Потребители не должны
  отвергать bundle из-за отсутствующих optional-полей, неизвестных `type`,
  неизвестных ключей, битых ссылок или отсутствующего `index.md`.

Подробнее — в [`template/SPEC_REFERENCE.md`](../template/SPEC_REFERENCE.md) и
канонической спецификации:
<https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md>

---

## Типичные сценарии использования

### Новый проект

```bash
cd ~/Projects/my-app
init-okf .
# Для OpenCode: откройте OpenCode и скажите:
# "Analyze the repository and fill in the template."

# Если работаете ещё и в Claude Code/Codex/Cursor/Copilot:
init-okf --adapters .
```

### Проект с уже установленным bundle

```bash
init-okf --analyze .
```

Установит свежие шаблоны (с бэкапом старого `.opencode/`) и даст агенту
подсказку проанализировать проект.

### Шаблон обновили

```bash
# Сначала посмотрите, что изменится
init-okf --diff .

# Потом обновите
init-okf --update .
```

### Нужно подключить Claude Code, Codex, Cursor, Copilot

```bash
init-okf --adapters .
```

Позже, если адаптеры больше не нужны:

```bash
init-okf --remove-adapters .
```

### Обновился OS, потерялся PATH

```bash
# Пересоздайте symlink (подставьте свой путь к клону):
rm -f ~/.local/bin/init-okf
ln -sf ~/ai/opencode-templates/bin/init-okf ~/.local/bin/init-okf
chmod +x ~/.local/bin/init-okf
```

---

## Часто задаваемые вопросы

### Q: Могу ли я редактировать файлы после установки?

Да. `--update` перезаписывает только template-owned файлы. User-owned файлы
(`WORK_LOG.md`, `_backlog.md`, `_concepts.md`, `_decisions.md`, `log.md`)
не перезаписываются. При изменении template-owned файла учитывайте, что его
локальные правки будут потеряны при `--update`; если нужно сохранить
кастомизацию — скопируйте файл под другим именем (например,
`_codestyle.local.md`) или добавьте его в список NEVER в скрипте.

### Q: Что если я случайно удалил `.opencode/`?

```bash
# Найдите последнюю резервную копию в корне проекта:
ls -la .opencode.bak.*

# Или просто переустановите:
init-okf .
```

### Q: Могу ли я добавить свои файлы?

Да. Просто положите их напрямую в `.opencode/`. `--update` трогает только
файлы из списка `ALWAYS_OVERWRITE`, ваши файлы остаются нетронутыми. Если
файл является concept document — добавьте frontmatter с `type`.

### Q: Как узнать, что мой bundle актуален?

```bash
cat .opencode/.template-version
# version: 0.3.0
# installed: <install-date>
# source: <path-to-template-repo>
```

Сравните `version` с содержимым `$OKF_TEMPLATE_REPO/VERSION` (или
унаследованного `$OPENCODE_TEMPLATE_REPO/VERSION`). Если они отличаются:

```bash
init-okf --update .
```

### Q: В чём разница между установкой, обновлением и diff?

| Команда   | Что делает                                                                                       | Что трогает                                         | Когда использовать             |
| --------- | ------------------------------------------------------------------------------------------------ | --------------------------------------------------- | ------------------------------ |
| `install` | Полная замена bundle с бэкапом старого `.opencode/`                                              | Все файлы                                           | Первый запуск / переустановка  |
| `update`  | Обновляет изменившиеся template-owned файлы; сохраняет root-index frontmatter и user-owned файлы | ALWAYS_OVERWRITE (23 файла) + существующие адаптеры | После изменений в шаблоне      |
| `diff`    | Показывает изменения без записи                                                                  | ничего                                              | Предпросмотр перед обновлением |

### Q: Почему `--update` пропускает некоторые файлы?

`WORK_LOG.md`, `_backlog.md`, `_concepts.md`, `_decisions.md`, `log.md`
накапливают пользовательские данные: историю сессий, решения, задачи и
хронологию. Их перезапись стёрла бы накопленный контекст. Template-owned
файлы (например, `AGENTS.md`, `_templates.md`, `_setup.md`) служат
структурными направляющими — их актуальность важнее локальных правок.

Отдельно: root `index.md` — template-owned, но его **frontmatter сохраняется**
при `--update` (OKF v0.3 требует сохранять существующий frontmatter при
регенерации); тело берётся из шаблона.

### Q: Как работает ленивая загрузка?

При старте сессии агент читает `AGENTS.md` (~70 строк). В нём таблица
«тема → файл». Агент загружает только нужные для текущей задачи файлы, а не
все 25+ сразу. Например:

- падающий тест → `_testing.md` + `_ci.md`;
- новая среда разработки → `_setup.md` + `_commands.md`;
- локальная проблема → `_troubleshooting.md` + `_env.md`.

### Q: Мне не нужны адаптеры для других агентов — что делать?

Ничего. По умолчанию `--adapters` не используется, корневые `AGENTS.md` и
`CLAUDE.md` не создаются. Если вы уже добавляли адаптеры и передумали:

```bash
init-okf --remove-adapters .
```

Ваш собственный текст в `AGENTS.md`/`CLAUDE.md` сохранится; удаляется только
managed-блок.

### Q: У меня уже есть `AGENTS.md` или `CLAUDE.md` — вы его не сломаете?

С `--adapters` существующий файл не перезаписывается: managed-блок
дописывается в конец, а при повторном запуске заменяется только он.
`--remove-adapters` удаляет только этот блок. Без `--adapters` скрипт вообще
не трогает корневые файлы.

### Q: Можно ли использовать шаблон без OpenCode, только с Claude Code/Codex?

Да. `init-okf --adapters .` создаст `.opencode/` и корневые адаптеры.
OpenCode при этом не нужен: bundle — обычные Markdown-файлы с OKF v0.3
frontmatter, которые читает любой агент.

### Q: Что с проектами, установленными на старой версии шаблона?

Автоматическая миграция со старой версии bundle не выполняется. Старые
проекты можно оставить как есть, а новые начинать с v0.3. Учтите, что
`--update` перезаписывает template-owned файлы, поэтому запускать его на
заполненном старом проекте для «перехода» не следует — сделайте бэкап или
оставьте проект на прежней версии.
