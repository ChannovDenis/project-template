# {PROJECT_NAME} — Project Context

## Проект

{Краткое описание проекта: что делает, для кого, ключевая метрика}

## Стек

- Frontend: {React/Vue/etc} + {build tool} + TypeScript + Tailwind + shadcn/ui
- Backend: {FastAPI/Django/etc} + {ORM} + {DB}
- Bot: {если есть}
- Deploy: Docker Compose на {хостинг}
- CI/CD: GitHub Actions

## Ключевые файлы

- BLUEPRINT.md — целевая архитектура, модель данных, API
- TASKS.md — спринты и задачи (обновляй статусы)
- PRODUCT_SCOPE.md — аудит текущего кода

## Команды

- Frontend: cd frontend && npm run dev (port {PORT})
- Backend: cd backend && uvicorn main:app --reload (port {PORT})
- Tests: cd backend && pytest
- Lint: cd frontend && npm run lint

## Что Claude часто делает неправильно в этом проекте

- {Заполняй по мере обнаружения проблем}
- Забывает обновлять TASKS.md после завершения задачи
- Не добавляет типы TypeScript для новых API-ответов
- Забывает CORS-заголовки при добавлении новых эндпоинтов
