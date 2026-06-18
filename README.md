# game-web-research

Claude Code Skill, который собирает проверенные полезные материалы и рабочие ссылки по указанной игре — статьи, видео, подкасты, разборы, Reddit/Discord/wiki, LinkedIn-публикации команды, материалы разработчиков. Результат — локальная HTML-страница плюс рабочие файлы аудита.

Skill самостоятельный: его результат не передаётся автоматически ни в какой другой процесс. Это инструмент для чтения пользователем.

## Установка

Клонировать прямо в папку Claude Code-скиллов:

```bash
git clone https://github.com/<owner>/game-web-research.git ~/.claude/skills/game-web-research
```

После этого скилл доступен в Claude Code как `/game-web-research`.

### Обновление

```bash
cd ~/.claude/skills/game-web-research && git pull
```

## Использование

В Claude Code:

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

## Что нужно

- [Claude Code](https://claude.com/claude-code) с поддержкой Skills.
- `python3` — для локального сервера в launcher `open-report.command`.
- macOS — launcher написан под `open` и Safari (на Linux/Windows работает всё, кроме `open-report.command`; сам `index.html` открывается любым браузером напрямую).

## Принципы

- **Широкий поиск → проверка каждого материала → удаление только явного мусора → подборка рабочих полезных ссылок.**
- Лучше дать несколько дополнительных потенциально полезных ссылок, чем пропустить хороший материал из-за слишком строгого отбора.
- В выдаче сначала актуальные материалы, затем исторические.
- Не профессиональные deep dive, фанатские гайды, активные комьюнити, подкасты и LinkedIn-публикации тоже считаются.
- Если материалов мало — результат короткий. Если ничего содержательного нет — Skill прямо об этом пишет.

## Структура репозитория

```
game-web-research/
├── README.md             — этот файл
├── LICENSE               — MIT
├── .gitignore
├── SKILL.md              — frontmatter + алгоритм работы
└── references/
    ├── research-rules.md — где искать, что считать полезным, что не добавлять, проверка материала, антипаттерны
    ├── output-format.md  — формат материала, структура index.html, CSS-каркас
    └── templates.md      — шаблоны research-log.md, sources.md, open-report.command, опциональные файлы
```

## Лицензия

MIT — см. `LICENSE`. Используй, форкай, меняй под свои нужды.
