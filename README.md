# game-web-research

AI-agent skill, который собирает проверенные полезные материалы и рабочие ссылки по указанной игре — статьи, видео, подкасты, разборы, Reddit/Discord/wiki, LinkedIn-публикации команды, материалы разработчиков. Результат — локальная HTML-страница плюс рабочие файлы аудита.

Работает в **Claude Code** и **Codex** — обе среды читают один и тот же `SKILL.md`, отличается только каталог установки.

Skill самостоятельный: его результат не передаётся автоматически ни в какой другой процесс. Это инструмент для чтения пользователем.

---

## Установка — Claude Code

Клонировать прямо в папку Claude Code-скиллов:

```bash
git clone https://github.com/YaroslavKhomenko/game-web-research.git ~/.claude/skills/game-web-research
```

Skill сразу становится доступен в Claude Code как `/game-web-research`.

### Обновление

```bash
cd ~/.claude/skills/game-web-research && git pull
```

---

## Установка — Codex

Codex использует тот же формат `SKILL.md`, что и Claude Code, но свой каталог — `~/.codex/skills/`:

```bash
git clone https://github.com/YaroslavKhomenko/game-web-research.git ~/.codex/skills/game-web-research
```

Перезапусти Codex — скилл появится как `/game-web-research`.

### Обновление

```bash
cd ~/.codex/skills/game-web-research && git pull
```

### Одна копия на обе среды

Чтобы не держать два клона, положи репо в нейтральное место и симлинкни:

```bash
git clone https://github.com/YaroslavKhomenko/game-web-research.git ~/dev/game-web-research
ln -s ~/dev/game-web-research ~/.claude/skills/game-web-research
ln -s ~/dev/game-web-research ~/.codex/skills/game-web-research
```

Теперь `git pull` в `~/dev/game-web-research` обновляет обе среды сразу.

> Frontmatter содержит поля Claude Code (`argument-hint`, `disable-model-invocation`, `context`, `agent`). Codex читает только `name` и `description`, остальное игнорирует. `$ARGUMENTS` в Codex не подставляется — `SKILL.md` явно говорит агенту взять название игры из сообщения пользователя.

---

## Использование

В обеих средах команда одинаковая:

```
/game-web-research <название игры>
```

Примеры:

```
/game-web-research Brawl Stars
/game-web-research BagMaster: Isekai Bag Battle
/game-web-research Hades II
```

Если название неоднозначное — Skill задаст один уточняющий вопрос (издатель / платформа / год).

---

## Что получишь на выходе

В текущей рабочей директории создаётся `<game-slug>/web-research/`:

| Файл | Что внутри |
| --- | --- |
| `index.html` | Главная пользовательская страница со всеми отобранными ссылками. |
| `best-sources.md` | Markdown-зеркало главной страницы. |
| `research-log.md` | Внутренний журнал проверки (что искалось, что вошло, что исключено и почему). |
| `sources.md` | Полный реестр всех проверенных URL с шкалой A–E. |
| `open-report.command` | macOS launcher: двойной клик поднимает локальный сервер и открывает `index.html` в Safari. |
| `README.md` | Короткое описание папки. |

Опционально (только если есть содержание): `more-sources.md`, `systems-findings.md`, `monetization-iap.md`, `liveops-version-history.md`, `publisher-and-developer.md`, `genre-context.md`, `community-discussions.md`, `market-metadata.md`, `open-questions.md`.

---

## Что нужно

- **AI-агент:** [Claude Code](https://claude.com/claude-code) или Codex — обе среды читают один и тот же `SKILL.md`.
- **`python3`** — для локального сервера в launcher `open-report.command`.
- **macOS** — launcher написан под `open` и Safari. На Linux/Windows работает всё, кроме `open-report.command`; сам `index.html` открывается любым браузером напрямую.
- **Web search & fetch** — у Claude Code инструменты встроены; в Codex убедись, что доступен web-search (встроенный или через MCP), иначе Skill сообщит об ограничении.

---

## Принципы

- **Широкий поиск → проверка каждого материала → удаление только явного мусора → подборка рабочих полезных ссылок.**
- Лучше дать несколько дополнительных потенциально полезных ссылок, чем пропустить хороший материал из-за слишком строгого отбора.
- В выдаче сначала актуальные материалы, затем исторические.
- Не профессиональные deep dive, фанатские гайды, активные комьюнити, подкасты и LinkedIn-публикации тоже считаются.
- Если материалов мало — результат короткий. Если ничего содержательного нет — Skill прямо об этом пишет.

---

## Структура репозитория

```
game-web-research/
├── README.md             — этот файл
├── LICENSE               — MIT
├── .gitignore
├── SKILL.md              — единый вход (Claude Code и Codex): frontmatter + алгоритм
└── references/           — методология, читается по шагам алгоритма
    ├── research-rules.md — где искать, что считать полезным, антипаттерны
    ├── output-format.md  — формат материала, структура index.html, CSS-каркас
    └── templates.md      — шаблоны research-log.md, sources.md, open-report.command
```

---

## Лицензия

MIT — см. `LICENSE`. Используй, форкай, меняй под свои нужды.
