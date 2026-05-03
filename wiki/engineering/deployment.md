---
tags: [engineering, deployment, docker, infrastructure]
created: 2026-04-25
updated: 2026-05-03
sources: ""
---

# Deployment

## Prerequisiti

- Docker Desktop (Windows) — host di sviluppo Gabriele.
- Git e GitHub CLI (`gh`).
- **Python 3.13** (standard VUS COM) con `.venv/` nella root del backend.
- Node.js 18+.

## Architettura ambienti

| Componente | Sviluppo | Produzione |
|---|---|---|
| Database | Docker (porta 5434) | Docker (porta 5434) |
| Backend | uvicorn locale da `.venv` (porta 8010) | gunicorn + UvicornWorker in Docker (porta 8010) |
| Frontend | Vite dev server (porta 3010) | Nginx in Docker (porta 9010) |
| Reverse proxy | — | Caddy (TLS automatico) |
| pgAdmin | Globale `C:/srv/pgadmin/` (porta 5050) | Stesso, condiviso ecosistema VUS COM |

**File env**: `.env` (dev, default) + `.env.production` (prod, letto da `docker-compose.prod.yml`). Mai copiare: Docker legge direttamente.
**Switch dev/prod**: `.\menu.ps1` opzione [20], oppure `APP_ENV` in `.env`.

## Setup dev da zero

```bash
# 1. Clone e configurazione
git clone <repo-url>
cd SheetBoss
cp .env.example .env

# 2. Backend venv
cd backend
python -m venv .venv
.venv/Scripts/activate
pip install -r requirements.txt
cd ..

# 3. Frontend
cd frontend && npm install && cd ..

# 4. DB
docker compose up -d

# 5. Schema + seed
cd backend && .venv/Scripts/activate
alembic upgrade head
python -m app.seed
python -m app.seed_demo
python -m app.seed_roles_demo

# 6. Servizi (2 terminali)
# Terminale 1 — backend FastAPI
cd backend && .venv/Scripts/activate && uvicorn asgi:app --host 0.0.0.0 --port 8010 --reload

# Terminale 2 — frontend
cd frontend && npm run dev

# Oppure menu interattivo
.\menu.ps1
```

**Accesso dev**: Frontend http://localhost:3010 — API http://localhost:8010/api/v1/health — Login `admin@local.dev` / `admin123!`.

## Variabili d'ambiente

### Obbligatorie

| Variabile | Esempio | Note |
|---|---|---|
| `APP_ENV` | development | development / production |
| `POSTGRES_USER` | sheetboss | |
| `POSTGRES_PASSWORD` | sheetboss | Cambiare in prod |
| `POSTGRES_DB` | sheetboss_dev | |
| `DATABASE_URL` | `postgresql://sheetboss:sheetboss@localhost:5434/sheetboss_dev` | localhost in dev, db:5432 in prod |
| `SECRET_KEY` | change-me | Cambiare in prod (32+ char random) |
| `JWT_SECRET_KEY` | change-me | Cambiare in prod |
| `APP_URL` | http://localhost:3010 | Base URL frontend, usato per link nelle email (activation, signup confirmation, ...) |

### Opzionali — generali

| Variabile | Default | Note |
|---|---|---|
| `JWT_ACCESS_TOKEN_EXPIRES` | 3600 | Secondi |
| `CORS_ORIGINS` | http://localhost:3010 | |
| `SOLVER_TIME_LIMIT_SECONDS` | 60 | |
| `SOLVER_RANDOM_SEED` | 42 | |
| `SIGNUP_TRIAL_DAYS` | 7 | Durata trial signup self-service. Trial admin-created sempre 30g. |

### Email provider (uno dei tre)

| Variabile | Note |
|---|---|
| `EMAIL_PROVIDER` | `msgraph` \| `gcloud` \| `none` (default `none`, mock con log) |
| `MICROSOFT_CLIENT_ID`, `MICROSOFT_CLIENT_SECRET`, `MICROSOFT_TENANT_ID`, `DEFAULT_SENDER_EMAIL` | Solo se `EMAIL_PROVIDER=msgraph` |
| `GCLOUD_SA_JSON` | Path al file JSON service account (DWD abilitato). Solo se `EMAIL_PROVIDER=gcloud` |

### AI chat

| Variabile | Note |
|---|---|
| `ANTHROPIC_API_KEY` | API key Claude per `/api/v1/ai-chat` |
| `AI_CHAT_RATE_LIMIT` | Default 10 req/min/utente |

## Build produzione

```bash
# Full stack
docker compose -f docker-compose.prod.yml --env-file .env.production up --build -d

# Frontend standalone (build statica)
cd frontend && npm run build  # output in dist/

# Backend standalone (raro, di norma in Docker)
cd backend && pip install -r requirements.txt && \
  gunicorn --worker-class uvicorn.workers.UvicornWorker --config gunicorn.conf.py asgi:app
```

## Comandi utili

```bash
# Servizi dev
docker compose up -d        # solo DB
docker compose down

# Servizi prod
docker compose -f docker-compose.prod.yml --env-file .env.production up --build -d
docker compose -f docker-compose.prod.yml --env-file .env.production logs -f
docker compose -f docker-compose.prod.yml --env-file .env.production exec backend alembic upgrade head

# Shell DB
psql -h localhost -p 5434 -U sheetboss -d sheetboss_dev

# Migrazioni
cd backend && .venv/Scripts/activate
alembic revision --autogenerate -m "descrizione"
alembic upgrade head
alembic downgrade -1

# Test
cd backend && .venv/Scripts/activate
pytest -v
pytest --cov=app
```

## Reset DB completo (in caso di corruzione)

```bash
psql -h localhost -p 5434 -U sheetboss -d sheetboss_dev \
  -c "DROP SCHEMA public CASCADE; CREATE SCHEMA public;"
cd backend && .venv/Scripts/activate
alembic upgrade head
python -m app.seed && python -m app.seed_demo && python -m app.seed_roles_demo
```

> [!warning] Eseguire SEMPRE i 3 seed nell'ordine. Senza `seed_roles_demo` mancano i ruoli demo per i tenant di prova.

## Rollback

```bash
# Dev
cd backend && .venv/Scripts/activate && alembic downgrade -1

# Prod
docker compose -f docker-compose.prod.yml --env-file .env.production exec backend alembic downgrade -1
```

## pgAdmin

Setup globale in `C:/srv/pgadmin/` — `cd C:/srv/pgadmin && docker compose up -d`.
Server pre-configurati:
- VUS COM (Hub Offerte / Cruscotto / ETL) — localhost:5432
- SheetBoss — localhost:5434

Login: `admin@vuscom.it` / `Vus7410!`.

## Hosting produzione

> [!info] Decisione hosting (Hetzner vs IT-only) ancora aperta — vedi [[legal/gdpr-compliance]] per i vincoli di sovranità dato.

## Pagine collegate

- [[engineering/architecture]]
- [[engineering/auth-and-security]]
- [[operations/operations]]
