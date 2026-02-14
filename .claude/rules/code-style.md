# Code Style

## TypeScript (Frontend)

- Строгий TypeScript: no-any, все пропсы типизированы
- Интерфейсы для API-ответов в src/types/api.ts
- React Query для серверного стейта (useQuery/useMutation)
- Единый источник данных: если список сервисов — один файл
- shadcn/ui компоненты, не кастомные
- Tailwind классы, не inline styles, не CSS modules

## Python (Backend)

- Type hints везде (параметры + возвраты)
- Pydantic models для request/response
- SQLAlchemy 2.0 style (select(), не query())
- Async endpoints где возможно
- Логирование через structlog

## Общее

- Английский в коде (переменные, комментарии, коммиты)
- Русский в UI (интерфейс, пользовательские сообщения)
- Нет magic numbers — константы в config
- DRY: если копируешь код — вынеси в общий модуль
