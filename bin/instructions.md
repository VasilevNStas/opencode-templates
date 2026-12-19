# init-opencode — подробное руководство

## Назначение

`init-opencode` устанавливает или обновляет шаблонную коллекцию файлов `.opencode/`
в проекте. Эта коллекция используется OpenCode (и другими AI-агентами) как контекст: описывает архитектуру, правила, командный справочник и рабочие процессы.

После установки в `.opencode/` агенты могут читать контекст проекта, не нуждаясь в полном доступе ко всей кодовой базе

---

## Установка скрипта

### Через symlink (рекомендуется)

```bash
# Клонируйте этот репозиторий куда-нибудь на диск (например):
git clone https://github.com/anomalyco/opencode-templates ~/ai/opencode-templates

# Создайте символическую ссылку в PATH (подставьте свой путь):
mkdir -p ~/.local/bin
ln -sf ~/ai/opencode-templates/bin/init-opencode ~/.local/bin/init-opencode
chmod +x ~/.local/bin/init-opencode
```

### Через копирование

```bash
git clone https://github.com/anomalyco/opencode-templates ~/ai/opencode-templates
cp ~/ai/opencode-templates/bin/init-opencode ~/.local/bin/
chmod +x ~/.local/bin/init-opencode
```

### Проверка

```bash
init-opencode --help
```

Если видит вывод с usage — всё работает

---

## Переменная окружения `OPENCODE_TEMPLATE_REPO` (необязательно)

Если хотите, добавьте в shell config (`~/.zshrc`, `~/.bash_profile` или `~/.bashrc`):

```bash
export OPENCODE_TEMPLATE_REPO=<путь_к_клону_opencode_templates>
```

Например, если клонировали в `~/ai/opencode-templates`:

```bash
export OPENCODE_TEMPLATE_REPO=~/ai/opencode-templates
```

Эта переменная используется для сравнения версий при `--update` и проверки актуальности bundle. Иначе скрипт автоматически определяет расположение шаблонов по пути самого себя (через `${TEMPLATE_DIR}`) и всегда указывает точное местоположение в `.template-version`.

---

## Режимы работы

### 1. Установка (по умолчанию)

Скопирует **все** файлы из `template/` в `.opencode/` целевого проекта

```bash
init-opencode ~/Projects/my-app
```

Что происходит:

1. Проверяет что `template/` существует
2. Если `.opencode/` уже есть — бэкапит его с датой: `.opencode.bak.20260923-143022/`
3. Копирует все `.md` файлы из `template/`
4. Создаёт пустые поддиректории: `issue/`, `playbook/`, `pr/`, `analysis/`, `runbooks/`, `archive/`
5. Записывает `.template-version` с информацией о версии и дате установки

### 2. Установка с анализом (--analyze)

То же самое, но подсказывает агенту автоматически запустить заполнение шаблона

```bash
init-opencode --analyze ~/Projects/my-app
```

Агент получит инструкцию проанализировать репозиторий и заполнить все шаблоны
реальными данными вместо заглушек типа `<full build command>`

### 3. Обновление (--update)

Обновит только те файлы, которые менялись в шаблоне. **Не тронет** пользовательские данные

```bash
init-opencode --update ~/Projects/my-app
```

Как работает обновление:

| Файл / директория    | Поведение       | Почему                            |
| -------------------- | --------------- | --------------------------------- |
| AGENTS.md            | ✅ Обновится    | Точка входа — структура workflow  |
| index.md             | ✅ Обновится    | Оглавление bundle                 |
| log.md               | ✅ Обновится    | Указатель на changelog            |
| SPEC_REFERENCE.md    | ✅ Обновится    | Выдержка из OKF spec              |
| _api.md              | ✅ Обновится    | API справочник                    |
| _ci.md               | ✅ Обновится    | CI воркфлоу                       |
| _codestyle.md        | ✅ Обновится    | Правила код-стайла                |
| _commands.md         | ✅ Обновится    | Справочник команд                 |
| _env.md              | ✅ Обновится    | Карта окружений                   |
| _files.md            | ✅ Обновится    | Навигация по кодовой базе         |
| _glossary.md         | ✅ Обновится    | Глоссарий доменных терминов       |
| _meta.md             | ✅ Обновится    | Организация bundle (шаблон)       |
| _performance.md      | ✅ Обновится    | Производительность и бенчмарки    |
| _release.md          | ✅ Обновится    | Процесс релизов                   |
| _security.md         | ✅ Обновится    | Политика безопасности             |
| _setup.md            | ✅ Обновится    | Инструкции по запуску проекта     |
| _templates.md        | ✅ Обновится    | Шаблоны PR/issue/playbook         |
| _testing.md          | ✅ Обновится    | Стратегия тестирования            |
| _troubleshooting.md  | ✅ Обновится    | Диагностика локальных проблем     |
| _worklog.md          | ✅ Обновится    | Шаблон записи лога                |
| analysis/index.md    | ✅ Обновится    | Индекс findings                   |
| analysis/_finding.md | ✅ Обновится    | Шаблон finding                    |
| runbooks/index.md    | ✅ Обновится    | Индекс runbooks                   |
| runbooks/_runbook.md | ✅ Обновится    | Шаблон runbook                    |
| WORK_LOG.md          | ❌ Не обновится | Содержит историю рабочих сессий   |
| _backlog.md          | ❌ Не обновится | Пользовательский бэклог           |
| _concepts.md         | ❌ Не обновится | Заполняется под конкретный проект |
| _decisions.md        | ❌ Не обновится | ADR-журнал решений команды        |

Динамические артефакты, которые вы создаёте сами (`issue/*`, `playbook/*`, `pr/*`, `archive/*`, а также прочие файлы в `analysis/` и `runbooks/`), `--update` не трогает — их нет в `ALWAYS_OVERWRITE`.

Проверка различий:

```bash
init-opencode --diff ~/Projects/my-app
```

Покажет diff для каждого файла перед тем как обновлять. Удобно проверить
что именно изменится

---

## Структура установленных файлов

После `init-opencode ~/Projects/my-app`:

```
my-app/.opencode/
├── AGENTS.md                 ← Главная точка входа
├── WORK_LOG.md               ← История рабочих сессий
├── index.md                  ← Оглавление bundle
├── log.md                    ← Указатель на changelog
├── SPEC_REFERENCE.md         ← Выдержка из OKF spec
├── _setup.md                 ← Как поднять проект локально
├── _concepts.md              ← Архитектура системы
├── _env.md                   ← Карта окружений (dev/staging/prod)
├── _codestyle.md             ← Правила код-стайла
├── _commands.md              ← Справочник команд
├── _files.md                 ← Где что в кодовой базе
├── _glossary.md              ← Глоссарий доменных терминов
├── _security.md              ← Политика безопасности
├── _troubleshooting.md       ← Частые проблемы и решения
├── _decisions.md             ← ADR (Architecture Decision Records)
├── _backlog.md               ← Планируемые задачи
├── _worklog.md               ← Шаблон записи в лог сессий
├── _templates.md             ← Шаблоны для PR/issue/playbook
├── _ci.md                    ← CI воркфлоу и диагностика сбоев
├── _meta.md                  ← Организация самого bundle
├── _testing.md               ← Стратегия тестирования
├── _api.md                   ← API справочник (если есть публичный API)
├── _release.md               ← Процесс релизов
├── _performance.md           ← Мониторинг производительности
├── issue/                    ← Пусто (заполняется при работе над issue)
├── playbook/                 ← Пусто (стратегии решения сложных задач)
├── pr/                       ← Пусто (описания pull requests)
├── analysis/                 ← Пусто (результаты глубокого анализа)
├── runbooks/                 ← Пусто (процедуры реагирования на инциденты)
└── archive/                  ← Пусто (архив завершённых issue)
```

Каждый файл начинается с YAML frontmatter:

```yaml
---
type: commands
title: "Quick Commands"
description: "Build, test, run, and utility command reference"
generated: { by: human:creator, at: 2026-09-22T00:00:00Z }
status: stable
tags: [commands, reference]
---
```

Это формат **OKF v0.2** (Open Knowledge Format). Он позволяет AI-агенту
структурировано понимать каждый документ без чтения полного текста.

---

## Типичные сценарии использования

### Новый проект

```bash
cd ~/Projects/my-app
init-opencode .
# Откройте OpenCode и скажите: "Analyze the repository and fill in the template."
```

### Проект с уже установленным bundle (например от коллеги)

```bash
init-opencode --analyze .
```

Установит свежие шаблоны и сразу запустит заполнение.

### Шаблон обновили (добавили новые файлы или изменили структуру)

```bash
# Сначала посмотрите что изменится
init-opencode --diff .

# Потом обновите
init-opencode --update .
```

### Обновился OS, потерялся PATH

```bash
# Пересоздайте symlink (подставьте свой путь к клону):
rm -f ~/.local/bin/init-opencode
ln -sf ~/ai/opencode-templates/bin/init-opencode ~/.local/bin/init-opencode
chmod +x ~/.local/bin/init-opencode
```

---

## Часто задаваемые вопросы

### Q: Могу ли я редактировать файлы после установки?

Да. Все редактирования безопасны. Единственное предупреждение: `--update`
НЕ перезапишет файлы из списка NEVER_OVERWRITE (`WORK_LOG.md`, `_backlog.md`,
`_concepts.md`, `_decisions.md`). Это сделано намеренно — эти файлы содержат
пользовательские данные.

### Q: Что если я случайно удалил .opencode/?

Не страшно:

```bash
# Найдите последнюю резервную копию
ls -la ~/.opencode.bak.*  # нет, это в корне проекта:
ls -la .opencode.bak.*

# Или просто переустановите
init-opencode .
```

Бэкапы сохраняются с timestamp. Старые можно удалить вручную через пару недель.

### Q: Могу ли я добавить свои файлы?

Да. Просто положите их напрямую в `.opencode/`. Механизм обновления трогает
только файлы из списка ALWAYS_OVERWRITE. Ваши пользовательские файлы остаются нетронутыми.

### Q: Как узнать, что мой bundle актуален?

Проверьте `.opencode/.template-version`:

```bash
cat .opencode/.template-version
# version: <current-template-version>
# installed: <install-date>
# source: <path-to-opencode-templates-repo>
```

Сравните поле `version` с содержимым `$OPENCODE_TEMPLATE_REPO/VERSION`.
Если они отличаются, запустите `init-opencode --update .`.

### Q: В чём разница между установкой и обновлением?

| Команда   | Делает                                     | Кого трогаем          | Когда использовать             |
| --------- | ------------------------------------------ | --------------------- | ------------------------------ |
| `install` | Полная замена, с бэкапом старого bundle    | Все файлы             | При первом запуске             |
| `update`  | Только изменение, старые данные не трогаем | ONLY_ALWAYS_OVERWRITE | После изменений в шаблоне      |
| `diff`    | Покажет что поменяется без записи          | N/A                   | Предпросмотр перед обновлением |

### Q: Почему --update пропускает некоторые файлы?

Файлы вроде `WORK_LOG.md` накапливают историю проекта. Их перезапись стерла бы записи о сессиях, решения, принятые за месяцы, и пункты бэклога.

Они намеренно разделены на «пользовательские» и «шаблонные».
Шаблонные файлы (типа `_templates.md` или `AGENTS.md`) служат структурным целям — их задача правильно направлять AI-агентов, поэтому актуальность важнее сохранения локальных изменений.

### Q: Как работает ленивая загрузка файлов агентом?

Когда AI-агент начинает сессию, он сначала читает `AGENTS.md` (~70 строк).
В этом файле есть таблица соответствия тема → имя файла. Агент загружает только те файлы, которые нужны для текущей задачи, а не все 25+ файлов сразу.

Это экономит токены и держит контекст управляемым. Например:

- Работаете над падающим тестом? Прочитайте `_testing.md` + `_ci.md`
- Настраиваете новую среду разработки? Прочитайте `_setup.md` + `_commands.md`
- Диагностика локальных проблем? Прочитайте `_troubleshooting.md` + `_env.md`

---

## Совместимость

Пакеты OKF v0.2 полностью описывают формат. Пакеты v0.1 (с legacy `timestamp` и body `# Citations`) потребляются корректно: потребители v0.2 считывают `generated` вместо `timestamp`, а также `sources` вместо `# Citations`. Отсутствие новых полей не ломает потребление.

Потребители OKF v0.2 получают дополнительные сигналы доверия:

- `generated: {by, at}` — производитель документа (human, agent, process) и время создания/последнего изменения
- `status: draft | stable | deprecated` — жизненный цикл концепта
- `sources:` — provenance внешних источников с credibility сигналами (author, last_modified, usage_count)
- `verified: [{by, at}]` — ручная или машинная верификация утверждений внутри документа
- `stale_after` — дата, после которой документ считается устаревшим
- `attestation` — санкционированные вычисления для Attested Computation
