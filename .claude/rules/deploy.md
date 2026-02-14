# Deploy

## Среда

- Сервер: {хостинг}, Ubuntu 22.04
- Docker + Docker Compose
- Nginx reverse proxy + Let's Encrypt SSL

## Docker Compose структура

- nginx (port 80/443)
- frontend (build → static files → nginx)
- backend (FastAPI, uvicorn)
- {дополнительные сервисы}

## CI/CD (GitHub Actions)

- Push в main → build → deploy
- SSH deploy через rsync + docker compose up -d
- Не деплоить если pytest или lint падают

## Секреты (НИКОГДА не коммитить)

- .env файл (не в git)
- JWT_SECRET, TELEGRAM_BOT_TOKEN, DB_PASSWORD
- SSH ключи
