# Версии языков и библиотек

> Файл генерирует `~/ai-ops/scripts/repo-versions-md.py` и обновляет автоматически, руками не правится.
> Дата: 2026-12-11. Версия — установленная (venv, node_modules), иначе зафиксированная (uv.lock,
> package-lock.json, go.mod), иначе указанная в манифесте.

**Языки и фреймворки:** Python 3.15 · JavaScript · FastAPI · SQLAlchemy 2 · Docker

## Рантаймы

| Где | Что | Версия | Источник |
|---|---|---|---|
| `.` | Python (требование) | >=3.10 | pyproject.toml |
| `.` | Python | 3.15.3 | venv .venv |
| `.github/workflows/ci.yml` | python-version | ${{ matrix.python }} | CI |
| `.github/workflows/ci.yml` | python-version | 3.15 | CI |
| `Dockerfile` | образ | python:3.15-slim | FROM |

## Библиотеки верхнего уровня

### `.` (Python)

| Пакет | Версия | Источник |
|---|---|---|
| fastapi | 0.167.0 | venv |
| uvicorn | 0.56.0 | venv |
| sqlalchemy | 2.1.10 | venv |
| aiosqlite | 0.22.1 | venv |
| alembic | 1.20.1 | venv |
| httpx | 0.29.0 | venv |
| pydantic | 2.14.4 | venv |
| pydantic-settings | 2.16.4 | venv |
| asyncpg | >=0.29 | указано |
| pytest | 9.2.0 | venv |
| pytest-cov | 7.1.0 | venv |
| anyio | 4.16.0 | venv |
| ruff | 0.17.7 | venv |
| bandit | 1.9.4 | venv |
| pip-audit | 2.10.1 | venv |
