# BLUEPRINT — {PROJECT_NAME}

> Version: 0.1 | Author: {NAME} | Date: {YYYY-MM-DD}

## 1. Цель проекта

{Одно предложение: что делает продукт и для кого}

## 2. Пользователи и роли

| Роль | Описание | Доступ |
|------|----------|--------|
| admin | {описание} | Полный |
| user | {описание} | {ограничения} |

## 3. Стек технологий

| Компонент | Технология | Почему |
|-----------|------------|--------|
| Frontend | | |
| Backend | | |
| Database | | |
| Deploy | | |

## 4. Архитектура

```
{Диаграмма компонентов}
```

## 5. Модель данных

### Таблицы

```sql
-- {table_name}
CREATE TABLE {table_name} (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now()
);
```

## 6. API Endpoints

| Method | Path | Описание | Auth |
|--------|------|----------|------|
| POST | /auth/login | Логин | No |
| GET | /api/v1/{resource} | Список | Yes |

## 7. Страницы (Frontend)

| Route | Компонент | Описание |
|-------|-----------|----------|
| / | HomePage | {описание} |
| /login | LoginPage | {описание} |

## 8. Спринты (высокоуровневые)

### Sprint 0: Skeleton
- [ ] Инициализация проекта (frontend + backend)
- [ ] Docker Compose для dev
- [ ] CI/CD pipeline
- [ ] Deploy на сервер

### Sprint 1: Core
- [ ] Auth (JWT + 2FA)
- [ ] CRUD для основной сущности
- [ ] Базовый UI

### Sprint 2: Features
- [ ] {feature 1}
- [ ] {feature 2}

### Sprint 3: Polish
- [ ] Тесты (>80% coverage)
- [ ] UX improvements
- [ ] Monitoring / logging

## 9. Метрики успеха

- [ ] {метрика 1: e.g. "Время ответа API < 200ms"}
- [ ] {метрика 2: e.g. "Без падений 24 часа"}
- [ ] {метрика 3: e.g. "3 реальных юзера протестировали"}

## 10. Риски и ограничения

| Риск | Митигация |
|------|-----------|
| {риск} | {решение} |
