# Project Template

Шаблон для быстрого старта нового проекта с Claude Code.

## Как использовать этот шаблон

### 1. Создай новый репозиторий

```bash
# Клонируй шаблон
git clone https://github.com/ChannovDenis/project-template my-new-project
cd my-new-project

# Удали историю и начни заново
rm -rf .git
git init
git remote add origin https://github.com/ChannovDenis/my-new-project.git
```

### 2. Настрой CLAUDE.md

Открой `.claude/CLAUDE.md` и замени плейсхолдеры:
- `{PROJECT_NAME}` — название проекта
- `{описание}` — что делает проект
- Стек — выбери свои технологии
- Команды — укажи свои порты и скрипты

### 3. Создай BLUEPRINT

Скопируй `BLUEPRINT-TEMPLATE.md` → `BLUEPRINT.md` и заполни:
- Цель проекта
- Модель данных
- API endpoints
- Спринты

### 4. Запусти пайплайн

```
PRODUCT_SCOPE.md → BLUEPRINT.md → TASKS.md → код
```

Claude Code автоматически подхватит правила из `.claude/rules/`.

## Что включено

```
.claude/
├── CLAUDE.md              # Контекст проекта для Claude
└── rules/
    ├── pipeline.md        # Пайплайн: коммиты, спринты, автономность
    ├── code-style.md      # Стиль кода: TypeScript + Python
    ├── testing.md         # Тестирование: pytest + vitest
    ├── deploy.md          # Деплой: Docker + CI/CD
    └── security.md        # Безопасность: JWT, 2FA, secrets

BLUEPRINT-TEMPLATE.md      # Шаблон блюпринта
.gitignore                 # Стандартные исключения
```

## Правила (кратко)

- **1 задача = 1 коммит + пуш** (формат: `S0-3: Add feature`)
- **BLUEPRINT.md** — источник истины для архитектуры
- **TASKS.md** — обновляется в каждом коммите
- **Деплой сразу** после Sprint 0 (не сидеть на localhost)
- **Тесты** — >80% покрытие для нового кода
