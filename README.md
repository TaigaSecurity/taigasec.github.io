# taigasec 🌲

Блог о кибербезопасности на [Hugo](https://gohugo.io/) с темой [PaperMod](https://github.com/adityatelange/hugo-PaperMod).

## Запуск с нуля

1. Установите Hugo **0.158 или новее** (этого требует тема):
   - Windows: `winget install Hugo.Hugo.Extended`
   - macOS: `brew install hugo`
   - Linux: скачайте `.deb` или архив со страницы [релизов Hugo](https://github.com/gohugoio/hugo/releases)

   Проверка: `hugo version`.

2. Распакуйте архив, зайдите в папку и подключите тему:

   ```bash
   cd taigasec
   git init -b main
   git submodule add --depth=1 https://github.com/adityatelange/hugo-PaperMod themes/PaperMod
   ```

3. Запустите локально:

   ```bash
   hugo server -D
   ```

   Откройте http://localhost:1313. Сайт обновляется сам при сохранении файлов.

## Публикация на GitHub Pages

1. Создайте на GitHub репозиторий `taigasec.github.io` (если ник аккаунта `taigasec`) или любой другой.
2. Залейте код:

   ```bash
   git add .
   git commit -m "Первый запуск блога"
   git remote add origin https://github.com/taigasec/taigasec.github.io.git
   git push -u origin main
   ```

3. В репозитории откройте **Settings → Pages** и в поле **Source** выберите **GitHub Actions**.
4. Через пару минут сайт будет доступен. Адрес подставляется автоматически, но `baseURL` в `hugo.toml` лучше поправить под свой.

## Новая статья

```bash
hugo new posts/nazvanie-stati.md
```

Пишете текст в Markdown, проверяете через `hugo server -D`, меняете `draft: true` на `draft: false` и делаете `git push`.

## Свой домен

Купите домен (например, taigasec.ru), создайте файл `static/CNAME` с одной строкой `taigasec.ru` и настройте DNS по [инструкции GitHub](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site). Затем поменяйте `baseURL` в `hugo.toml`.

## Где что лежит

| Путь | Что там |
| --- | --- |
| `hugo.toml` | Настройки: название, меню, соцсети, приветствие |
| `content/posts/` | Статьи |
| `content/about.md` | Страница «Обо мне» |
| `assets/css/extended/taiga.css` | Таёжный стиль поверх темы |
| `archetypes/default.md` | Шаблон новой статьи |
| `.github/workflows/hugo.yml` | Автодеплой на GitHub Pages |
