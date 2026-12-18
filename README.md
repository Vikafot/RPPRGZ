# RPPRGZ — Приёмная комиссия вуза

[![CI/CD](https://github.com/Vikafot/RPPRGZ/actions/workflows/pipeline.yml/badge.svg)](https://github.com/Vikafot/RPPRGZ/actions/workflows/pipeline.yml)

Учебное расчётно-графическое задание по дисциплине «Разработка программных приложений» (вариант 15).
Приложение — учебная модель процесса подачи и обработки **заявления абитуриента** приёмной комиссией вуза.

Стек: Python 3.12, FastAPI, SQLAlchemy 2.x, PostgreSQL 16, Docker, Docker Compose, GitHub Actions.

## Структура репозитория

| Путь | Содержимое |
| --- | --- |
| `docs/` | BPMN-диаграмма процесса (`process.bpmn`, `process.png`), диаграмма состояний (`state_diagram.dot`, `state_diagram.png`), таблица переходов (`states.md`) |
| `app/` | Код приложения FastAPI (модели, схемы, паттерн «Состояние», эндпоинты) |
| `scripts/` | Скрипт создания схемы БД `create_schema.py`, smoke-тест `smoke.py` |
| `tests/` | Тесты pytest |
| `Dockerfile` | Двухэтапная сборка образа приложения (builder + runtime) |
| `compose.yaml` | Окружение из трёх сервисов: `db`, `migrate`, `app` |
| `.github/workflows/pipeline.yml` | Конвейер CI/CD: `lint`, `test`, `build`, `deploy` |

## Запуск

Требуется Docker с Docker Compose. Пароль БД задаётся переменной окружения `POSTGRES_PASSWORD`
(в CI берётся из секретов репозитория).

```bash
export POSTGRES_PASSWORD='ваш_пароль'
docker compose up -d --build
```

После запуска:

- приложение: <http://localhost:8000> (OpenAPI: <http://localhost:8000/docs>)
- проверка работоспособности: `curl http://localhost:8000/health`
- smoke-тест: `python3 scripts/smoke.py`

Остановка и удаление окружения:

```bash
docker compose down -v
```

## Основные эндпоинты

| Метод и путь | Назначение |
| --- | --- |
| `POST /api/v1/applications` | Создать заявление в начальном состоянии `draft` |
| `GET /api/v1/applications` | Список с фильтрами (`status`, `created_from`, `created_to`, `program`, `limit`, `offset`) |
| `GET /api/v1/applications/{id}` | Получить заявление |
| `GET /api/v1/applications/{id}/actions` | Действия, доступные роли из заголовка `X-Role` |
| `POST /api/v1/applications/{id}/actions/{action}` | Выполнить действие |
| `GET /api/v1/applications/{id}/history` | История действий |
| `GET /health` | Проверка работоспособности (SELECT 1 в БД) |

Роль передаётся заголовком `X-Role` (`applicant`, `secretary`, `commission`, `system`),
имя исполнителя — заголовком `X-Actor`. Аутентификация не реализована (учебная модель).

## Тесты и проверка кода

```bash
pip install -r requirements.txt
ruff check .
pytest -q
```
