# Kittygram

В Kittygram можно зарегистрироваться, создать карточку кота, загрузить фотографию и указать достижения. React отображает интерфейс, Django REST Framework обслуживает API, PostgreSQL хранит записи. Nginx принимает запросы и раздаёт статику и фотографии, Gunicorn запускает Django.

## Запуск

В корне проекта скопируйте `.env.example` в `.env` (в PowerShell — `Copy-Item .env.example .env`). Замените SECRET_KEY и POSTGRES_PASSWORD случайными значениями. POSTGRES_DB и POSTGRES_USER задают имя базы и пользователя. Для локального запуска оставьте DB_HOST=db, DB_PORT=5432 и список ALLOWED_HOSTS из примера.

```sh
docker compose up -d --build
docker compose exec backend python manage.py createsuperuser
```

Откройте http://localhost:9000/, API доступен по /api/, админка по /admin/. Бэкенд применяет миграции и собирает статику при старте. Остановить проект можно командой `docker compose down`. Именованные тома сохраняют базу, фото и статику.

## GitHub Actions

При пуше в любую ветку запускаются Ruff и тесты Django и React. Для публикации из main задайте в Settings → Secrets and variables → Actions секреты DOCKER_USERNAME (логин), DOCKER_PASSWORD (токен Docker Hub с правом записи), TELEGRAM_TOKEN (токен бота) и TELEGRAM_TO (ID чата). Откройте чат с ботом и нажмите Start. После тестов workflow публикует три образа и отправляет ссылку на коммит.

Для запуска готовых образов укажите DOCKER_USERNAME в .env и выполните `docker compose -f docker-compose.production.yml up -d --pull always`. Если Taski и Kittygram работают на одном сервере, назначьте каждому свой server_name во внешнем Nginx. Для Kittygram направьте location / на http://127.0.0.1:9000 с proxy_set_header Host $http_host и задайте client_max_body_size 10M. Добавьте домен в ALLOWED_HOSTS.
