# Security

## Нельзя НИКОГДА

- Коммитить пароли, токены, ключи
- Хранить пароли в открытом тексте (bcrypt only)
- SQL injection (всегда SQLAlchemy ORM, не raw SQL)
- Отключать CORS в продакшене (только whitelist)

## Обязательно

- JWT с expiration (24h access, 7d refresh)
- TOTP 2FA для входа
- Rate limiting на /auth/login (5 попыток/мин)
- HTTPS only в продакшене
- HttpOnly cookies для refresh token
- Валидация всех входных данных через Pydantic
