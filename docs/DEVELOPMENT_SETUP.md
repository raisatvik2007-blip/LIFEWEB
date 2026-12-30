# Windows development setup

## Request and data flow

```text
Browser → Django (backend/config) → Django ORM → psycopg → PostgreSQL
```

Django handles HTTP and application logic. The ORM translates database operations into SQL. psycopg is the Python PostgreSQL driver. Docker Compose runs PostgreSQL locally in a container; its named volume preserves database files. Compose publishes port 5432 only on 127.0.0.1. Docker does not run Django.

## Prerequisites and setup

Install Python 3.13, Git, and Docker Desktop. Start Docker Desktop and confirm `docker info` works in PowerShell. If WSL or Docker access is denied by Windows, ask your administrator rather than changing security policy.

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
# Create a root .env locally with the variables below; .env.example is ignored and is not present in a fresh clone.
```

Create a root `.env` locally with the variables shown in `.env.example`, using unique values for `DJANGO_SECRET_KEY` and `POSTGRES_PASSWORD`. Both env files are intentionally ignored by Git; do not force-add either. If PowerShell activation is blocked, use `.\.venv\Scripts\python.exe` directly without changing execution policy.

## PostgreSQL

```powershell
docker compose up -d postgres
docker compose ps
docker compose logs postgres
```

Wait for `healthy`. `docker compose down` stops the service and keeps the volume. Do not use `docker compose down -v` unless intentionally deleting local database data. Changing environment credentials does not change credentials in an already initialized volume.

## Django, tests, and lint

```powershell
python backend\manage.py check
python backend\manage.py migrate
python backend\manage.py runserver
python -m pytest
python -m ruff check .
python -m ruff format --check .
```

The connection test requires healthy PostgreSQL and a role allowed to create test databases. VS Code settings select `.venv`, pytest, and Ruff; suggested extensions are Python and Ruff.

## Troubleshooting

- Docker named-pipe permission denied: start Docker Desktop, confirm current-user engine access, reopen PowerShell, then retry `docker info`.
- PostgreSQL unhealthy: inspect Compose logs and confirm `.env` values; check whether port 5432 is occupied.
- Django connection refused: check Compose health and `POSTGRES_HOST=127.0.0.1`, `POSTGRES_PORT=5432`.
- Missing secret: set `DJANGO_SECRET_KEY` in `.env`.
- Test database creation denied: grant the local role `CREATEDB` or defer the DB test until permissions are available.

