# 🤖 n8n Auto QA Bot — автогенерация тест-кейсов и чек-листов

> **Статья на Хабре:** [Отдали рутину боту: работа с тест-кейсами теперь на n8n](https://habr.com/ru/companies/banki/articles/1045336/)

Воркфлоу для n8n, который автоматически генерирует тест-кейсы и QA-чеклисты из задач Jira — на основе документации Confluence и Claude AI.

---

## Что делает бот

1. **Смотрит в Jira** — находит подзадачи с метками `need-tc` или `need-checklist` в статусе «В работе»
2. **Читает контекст** — берёт описание задачи и подтягивает документацию из всех ссылок Confluence
3. **Генерирует через Claude** (через LiteLLM) — 8-12 тест-кейсов по стандарту команды или QA-чеклист
4. **Импортирует в Allure TestOps** — через CSV, линкует к родительской задаче, ставит статус и папку
5. **Обновляет Jira** — добавляет комментарий со ссылками на TC и меняет метки

**Результат:**
- `need-tc` → 8-12 тест-кейсов в Allure + комментарий со ссылками → метка `tc-generated`
- `need-checklist` → чеклист в комментарии Jira → метка `checklist-generated`

---

## Архитектура (68 нод)

```
Schedule Trigger (каждые 8 мин)
   ↓
Search Jira → Split Issues → Loop (по одной подзадаче)
   ↓
Get Parent Issue → Extract Confluence Links
   ↓
Has Confluence?
   ├─ YES → Get Confluence Content → Summarize (если > 12k символов)
   └─ NO  → контекст только из описания задачи
   ↓
Check What To Generate
   ├─ need-tc:
   │   Build Prompt V2 → Call Claude (LiteLLM)
   │   → Parse JSON → Transform to CSV → Upload to Allure
   │   → Poll (ждём появления TC) → Collect TC IDs
   │   → Add Tag 'generated'
   │   → Move to AI-Generated folder (CFV bulk add)
   │   → Set Status 'Сгенерирован' (bulk status set)
   │   → Bulk Link TCs to Jira Parent
   │   → Comment in Jira → Update Labels (need-tc → tc-generated)
   │
   └─ need-checklist:
       Build Checklist Prompt → Call Claude (LiteLLM)
       → Comment in Jira → Update Labels (need-checklist → checklist-generated)
```

---

## Технологии

| Сервис | Назначение |
|--------|-----------|
| **n8n** | Оркестрация воркфлоу (self-hosted) |
| **Jira Server/DC** | Источник задач + комментарии + метки |
| **Confluence** | Документация для контекста Claude |
| **LiteLLM** | OpenAI-compatible прокси для Claude |
| **Claude Sonnet** | Генерация тест-кейсов и чеклистов |
| **Allure TestOps** | Хранилище тест-кейсов |

---

## Промпт: few-shot подход

Самое важное — не воркфлоу, а промпт. Подход **few-shot prompting**: вместо абстрактных правил даём Claude 3 примера реальных ТК из прода. Модель копирует стиль команды.

**Системный промпт содержит 7 блоков:**
1. Стандарт названия → `/endpoint - [сценарий]`
2. Стандарт описания → «Тест-кейс позволяет проверить...» + ссылка на Confluence
3. Стандарт предусловий → нумерованный список (БД, статусы, тоглы)
4. Стандарт шагов → `"действие → ожидаемый результат"`
5. Правила → 8-12 TC, пропорции (happy path / negative / validation / edge)
6. Три production-примера целиком (JSON)
7. Строгий выходной формат — JSON без markdown-обёрток

---

## Требования

- n8n >= 1.x (self-hosted)
- Jira Server или Data Center (с Personal Access Tokens)
- Confluence с PAT
- LiteLLM (или любой OpenAI-compatible endpoint с Claude)
- Allure TestOps (self-hosted)

---

## Быстрый старт

### 1. Импорт воркфлоу

```
n8n → Workflows → Import from file → workflow/jira-allure-auto-qa.json
```

### 2. Заменить плейсхолдеры

В воркфлоу все реальные значения заменены на `YOUR_*`. Перед использованием замените:

| Плейсхолдер | Где искать |
|-------------|-----------|
| `YOUR_LITELLM_API_KEY` | Ключ LiteLLM / OpenAI-compatible API |
| `YOUR_ALLURE_API_TOKEN` | Allure TestOps → Settings → Access Tokens |
| `YOUR_JIRA_PAT_TOKEN` | Jira → Profile → Personal Access Tokens |
| `YOUR_CONFLUENCE_PAT_TOKEN` | Confluence → Settings → Personal Access Tokens |
| `your-jira.example.com` | URL вашего Jira |
| `your-allure.example.com` | URL вашего Allure TestOps |
| `your-confluence.example.com` | URL вашего Confluence |
| `your-litellm.example.com` | URL вашего LiteLLM endpoint |

### 3. Настроить Credentials в n8n

Создать два credential типа **Jira Software Server (PAT)**:

- **Domain**: `https://your-jira.example.com`
- **Personal Access Token**: ваш Jira PAT

Создать credential типа **HTTP Header Auth** для Confluence:

- **Name**: `Authorization`
- **Value**: `Bearer YOUR_CONFLUENCE_PAT_TOKEN`

### 4. Обновить параметры

Открыть воркфлоу и заменить в JS-коде нод:

- **Allure Project ID**: `61` → ваш ID проекта
- **Jira Integration ID в Allure**: `5` → проверить через `GET /api/integration/project/{id}`
- **JQL проекты**: `project in (MARKET, MINT)` → ваши проекты
- **Allure treeId**: `120` → ID дерева вашего проекта

### 5. Активировать

```
Workflow → Toggle Active → ✅
```

---

## Как пользоваться

1. Создайте **подзадачу** в родительской задаче Jira
2. Добавьте метку в подзадачу:
   - `need-tc` — нужны тест-кейсы в Allure
   - `need-checklist` — нужен чеклист в комментарии
   - Обе метки — сработают оба сценария
3. Переведите подзадачу в статус **«В работе»**
4. Подождите до 8 минут

### Условия качественного результата

- ✅ Описание родительской задачи содержит **API endpoints, параметры, коды ошибок**
- ✅ В описании есть ссылки на Confluence (`pageId=XXXXX`)
- ✅ Документация в Confluence содержит бизнес-правила, таблицы БД, валидации
- ❌ «Реализовать функционал» — результат будет плохой

---

## Результаты в продакшене

> Бот работает с апреля 2026 года в команде QA Банки.ру

- ⏱️ **1,5 часа → 10 минут** на один тест-кейс
- ✅ **40% ТК** идут в работу после минимального ревью
- 📦 Создаёт **8-12 TC** за один запуск

### Что не работает хорошо

- Сложная бизнес-логика с контекстом > 5 страниц Confluence (~40K символов)
- Тест-кейсы на UI со скриншотами
- Performance и нагрузочные сценарии

---

## n8n Skills (использовались при разработке)

Воркфлоу написан с помощью Claude + [n8n skills](https://github.com/czlonkowski/n8n-skills):

- `n8n-skills` — базовый гайд по нодам
- `n8n-workflow-patterns` — архитектурные паттерны
- `n8n-node-configuration` — точная настройка параметров
- `n8n-code-javascript` — JS внутри Code-нод
- `n8n-expression-syntax` — выражения `{{ }}`
- `n8n-validation-expert` — разбор ошибок валидации

---

## Структура репозитория

```
workflow/
  jira-allure-auto-qa.json   # n8n workflow (sanitized, все токены заменены)
README.md
```

---

## Лицензия

MIT — используй, меняй, делись.

---

**Автор:** [Konstantin Chaplygin](https://habr.com/ru/users/morcos/) | QA Engineer @ Банки.ру  
**Статья:** [habr.com/ru/companies/banki/articles/1045336/](https://habr.com/ru/companies/banki/articles/1045336/)
