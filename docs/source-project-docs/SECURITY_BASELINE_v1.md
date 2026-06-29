# Security Baseline v1

Статус: базовый инженерный слой безопасности для локального демо и подготовки к закрытым тестерам.

## Что уже заложено

- Секреты не хранятся в коде: `.env`, `.env.example`, `.gitignore`.
- Админский URL вынесен в `DJANGO_ADMIN_URL_PATH`.
- В production-режиме включаются secure cookies, HSTS и HTTPS redirect.
- Включены стандартные Django-защиты: CSRF, clickjacking protection, security middleware, password validators.
- Ограничен размер входящих данных и файлов через env-переменные.
- DOCX скачивается только из `MEDIA_ROOT`; произвольные пути не отдаются.
- Все черновики ТЗ маркируются как требующие экспертной проверки.
- Загруженные/внешние тексты должны считаться недоверенными данными, а не инструкциями для агента или системы.

- Для Vercel demo используется временная SQLite-БД в `/tmp`; это подходит для первичного просмотра, но не для хранения клиентских данных.
- При отсутствии `DJANGO_SECRET_KEY` на Vercel ключ генерируется на cold start; для production нужен стабильный секрет через env.

- Vercel/web demo является внутренним стендом; пользовательский интерфейс продукта остаётся только в Telegram.

## Что нельзя считать закрытым

- Это ещё не pentest.
- Нет полноценной модели ролей для операторов/экспертов в интерфейсе.
- Нет production deployment hardening.
- Нет отдельного сканирования загружаемых файлов и антивирусной проверки.
- Нет rate limiting и аудита подозрительных действий.

## Перед закрытыми тестерами

- Настроить уникальный `DJANGO_SECRET_KEY`.
- Поменять `DJANGO_ADMIN_URL_PATH`.
- Выключить `DJANGO_DEBUG`.
- Указать production `DJANGO_ALLOWED_HOSTS` и `DJANGO_CSRF_TRUSTED_ORIGINS`.
- Закрыть админку VPN/IP allowlist или reverse-proxy auth.
- Добавить обработку файлов с allowlist MIME/расширений и лимитами.
- Добавить rate limiting на публичные endpoints и Telegram webhook.
- Провести отдельный security review.
