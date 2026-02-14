# Testing

## Backend (pytest)

- Каждый новый эндпоинт = тест
- Fixtures для test user, test slot, test session
- TestClient из FastAPI
- Покрытие: >80% для нового кода

## Frontend (vitest)

- Тесты для утилит и хуков
- Компонентные тесты для критических flow (login, occupy, release)
- Mock API через MSW (Mock Service Worker)

## Перед коммитом

- pytest должен проходить
- npm run lint должен проходить
- TypeScript: 0 ошибок
