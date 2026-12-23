# ECLIPSE: лендинг шоу-бара

## Структура
    index.html      страница
    privacy.html    шаблон политики данных
    css/style.css   стили
    js/main.js      18+, меню, анимации, форма
    api/book.js     отправка заявок в Telegram (Vercel)
    .gitignore

## Telegram-бот
1. Откройте @BotFather, отправьте /newbot, задайте имя и username. Скопируйте токен.
2. Напишите своему боту /start (или добавьте его в группу администраторов и отправьте там /start@имя_бота).
3. Откройте https://api.telegram.org/bot<ТОКЕН>/getUpdates и найдите "chat":{"id":...}. У группы ID отрицательный.

## Деплой на Vercel (рекомендуется)
1. Создайте репозиторий на GitHub и загрузите СОДЕРЖИМОЕ папки (Add file → Upload files).
2. vercel.com → Add New → Project → выберите репозиторий. Framework Preset: Other.
3. Добавьте переменные BOT_TOKEN и CHAT_ID, нажмите Deploy.
4. Отправьте тестовую заявку. После изменения переменных сделайте Redeploy.

Бесплатный тариф Vercel Hobby предназначен для некоммерческих проектов. Для действующего клуба нужен платный тариф или другой хостинг.

## GitHub Pages
Settings → Pages → Deploy from a branch → main / root.
Pages не выполняет api/book.js. Разверните функцию на Vercel, укажите её полный URL в js/main.js
и задайте ALLOWED_ORIGIN (только домен, без пути).

## Локальный просмотр
Откройте index.html. Форма работает только после деплоя (или через `vercel dev`).

## Перед запуском
Замените название (проверьте, свободно ли), адрес, телефон, ссылки, даты афиши, цены и правила.
