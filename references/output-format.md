# output-format.md

Формат пользовательской выдачи и `index.html`. Читать на шаге **10** алгоритма из `SKILL.md`, когда формируешь главную страницу.

## Формат каждого материала в выдаче

```
### Название материала

[Открыть материал](URL)

Короткий комментарий в 1–3 предложениях:
- о чём материал;
- что именно в нём разбирают, показывают или обсуждают.
```

Не добавляй в пользовательскую выдачу:

- «зачем смотреть» / «что полезного получишь»;
- рейтинг полезности;
- шкалу A–E надёжности;
- confidence-теги (`[Подтверждено]`, `[Требует проверки]` и т.д.);
- длинный пересказ материала;
- собственную деконструкцию игры;
- маркетинговую оценку;
- повтор одной ссылки в нескольких разделах.

## Формат `index.html`

Минимальный, читаемый, без лишних блоков. Использовать встроенный CSS (без внешних загрузок). Все внешние ссылки — с `target="_blank" rel="noopener"`.

### Что в HTML

1. **Заголовок:** название игры + «Web Research».
2. **Одна строка meta:** разработчик / издатель / версия / дата ресерча.
3. **Разделы только по реально найденным типам материалов.** Используй простые понятные названия:
   - Актуальные материалы
   - Глубокие и исторические разборы
   - Видео и подкасты
   - Комьюнити, гайды и базы
   - LinkedIn и публикации специалистов
   - Интервью и официальные материалы
4. **Внутри выдачи:** сначала **актуальные** материалы (за последние ~24 месяца, ранжируй по свежести), затем **исторические** разборы и фундаментальные материалы.
5. **Каждый материал** в формате выше (заголовок + ссылка + 1–3 предложения).
6. **Блок «Что не найдено»** — короткий честный абзац о том, чего не обнаружено (свежие материалы, Reddit, Discord, wiki, деконструкции, интервью, подкасты), если соответствующих материалов нет.
7. **Footer-строка** со ссылками на внутренние файлы папки.

**Не создавай пустые разделы.** Если нашлось только 2 статьи и 1 видео — будут только эти два раздела. Если все материалы исторические — раздел «Актуальные материалы» не создавай, а в «Что не найдено» отметь отсутствие свежих публикаций.

### Количество ссылок

Не устанавливай искусственный лимит. Для малоизвестной игры результат может состоять из нескольких ссылок; для известной — собрать больше. Если ссылок много и они не помещаются в `index.html` компактно — выноси часть в `more-sources.md` (см. `references/templates.md`), но не удаляй хорошие ссылки только ради короткой страницы.

### Стиль

- Шрифт: системный (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`).
- Ширина: `max-width: 760px` с центрированием.
- Тёплый светлый фон (`#fafaf7`), тёмный текст.
- Заголовки разделов — uppercase, разделены горизонтальной линией.
- Подзаголовок материала — акцентным цветом.
- Никаких эмодзи в стилях, никаких градиентов и анимаций.

### Шаблон каркаса (CSS)

```html
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>{{game-name}} — Web Research</title>
<style>
  :root { --bg:#fafaf7; --fg:#1a1a1a; --muted:#666; --border:#e3e3dc; --accent:#4a3c8c; }
  * { box-sizing: border-box; }
  body { background:var(--bg); color:var(--fg); font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,sans-serif; line-height:1.6; margin:0; }
  .wrap { max-width:760px; margin:0 auto; padding:40px 28px 80px; }
  h1 { font-size:26px; margin:0 0 6px; }
  h2 { font-size:18px; margin:40px 0 8px; padding-top:20px; border-top:1px solid var(--border); text-transform:uppercase; letter-spacing:.04em; color:var(--muted); font-weight:600; }
  h3 { font-size:17px; margin:22px 0 4px; color:var(--accent); }
  p { margin:6px 0 14px; }
  a { color:var(--accent); text-decoration:none; }
  a:hover { text-decoration:underline; }
  .meta { color:var(--muted); font-size:14px; margin-bottom:20px; }
  .source-link { display:inline-block; margin:2px 0 6px; font-weight:500; }
  blockquote { border-left:3px solid var(--border); margin:18px 0; padding:8px 14px; color:var(--muted); background:#fff; }
  .files { margin-top:40px; padding-top:16px; border-top:1px solid var(--border); font-size:14px; color:var(--muted); }
  .files a { color:var(--accent); }
</style>
</head>
<body>
<div class="wrap">

<h1>{{game-name}} — Web Research</h1>
<p class="meta">{{developer}} / {{publisher}}{{ ", версия " + version if version}}. Дата ресерча — {{YYYY-MM-DD}}.</p>

<!-- разделы только по реально найденным типам (Актуальные материалы; Глубокие и исторические разборы; Видео и подкасты; Комьюнити, гайды и базы; LinkedIn и публикации специалистов; Интервью и официальные материалы), внутри — сначала свежие, потом исторические; каждый материал по шаблону:
<h2>Актуальные материалы</h2>
<h3>{{Название}}</h3>
<p class="source-link"><a target="_blank" rel="noopener" href="{{URL}}">Открыть материал</a></p>
<p>{{1–3 предложения}}</p>
-->

<h2>Что не найдено</h2>
<blockquote>{{честная пометка, если применимо}}</blockquote>

<div class="files">
Внутренние файлы папки:
<a href="best-sources.md">best-sources.md</a> ·
<a href="research-log.md">research-log.md</a> ·
<a href="sources.md">sources.md</a>.
</div>

</div>
</body>
</html>
```
