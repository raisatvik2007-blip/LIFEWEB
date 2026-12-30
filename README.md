# LIFEWEB

LIFEWEB is an educational platform for exploring biodiversity, evolutionary history, phylogenetic relationships, and the history of life with evidence-backed research tools.

## Stack

- Python 3.13 and Django
- PostgreSQL 18 for local development, run through Docker Compose
- `psycopg` as Django's PostgreSQL driver
- pytest and pytest-django for tests; Ruff for linting and formatting

## Prerequisites

- Windows 11 and PowerShell
- Python 3.13
- Docker Desktop with Docker Compose v2, running and accessible to your user
- Git

## Setup (PowerShell)

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Create `.env` locally with the variables shown in your local `.env.example`, using unique values for `DJANGO_SECRET_KEY` and `POSTGRES_PASSWORD`. `.env` and `.env.example` are intentionally ignored by Git and are not included in pushes; do not force-add them.

## Start PostgreSQL

```powershell
docker compose up -d postgres
docker compose ps
```

Wait for the service health status to report `healthy`. The service listens only on `127.0.0.1:5432`. PostgreSQL data persists in the named `lifeweb_postgres_data` volume.

Stop the container while keeping data:

```powershell
docker compose down
```

Do not use `docker compose down -v` unless you intend to delete the local database volume.

## Django

Run commands from the repository root:

```powershell
python backend\manage.py check
python backend\manage.py migrate
python backend\manage.py runserver
```

The browser talks to Django; Django uses its ORM and the `psycopg` driver to connect to PostgreSQL. Docker Compose runs PostgreSQL as a local container; it does not run Django.

## Tests and tooling

```powershell
python -m pytest
python -m ruff check .
python -m ruff format --check .
```

The database connectivity test needs PostgreSQL running. `.vscode/settings.json` selects `.venv` and configures pytest and Ruff. Recommended extensions are Python and Ruff.

## Troubleshooting

- `permission denied` for Docker's named pipe: start Docker Desktop and verify your Windows user can access the engine; then retry `docker info`.
- PostgreSQL not healthy: inspect `docker compose logs postgres` and confirm `.env` has all `POSTGRES_*` values.
- Django connection refused: verify Compose reports healthy and `POSTGRES_HOST=127.0.0.1`, `POSTGRES_PORT=5432`.
- Django reports a missing PostgreSQL driver: activate `.venv` and reinstall `requirements.txt`.
- PowerShell blocks activation: run commands using `.\.venv\Scripts\python.exe` directly, or follow your organization's execution policy; do not weaken system security policy.

See [docs/DEVELOPMENT_SETUP.md](docs/DEVELOPMENT_SETUP.md) for expanded Windows setup notes.
