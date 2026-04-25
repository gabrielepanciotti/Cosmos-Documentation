---
tags: [engineering, deployment, docker, infrastructure]
created: 2026-04-25
sources: ""
---

# 08 — Deployment

## Prerequisites
- Docker Desktop (Windows)
- Git
- Python 3.11+ with venv
- Node.js 18+

## Environment Architecture

| Component | Development | Production |
|-----------|-------------|------------|
| Database | Docker (port 5434) | Docker (port 5434) |
| Backend | Local venv (port 8010) | Docker (port 8010) |
| Frontend | Vite dev server (port 3010) | Nginx Docker (port 9010) |
| pgAdmin | Global C:/srv/pgadmin/ (port 5050) | Same |

**Env files**: `.env` (dev, default) + `.env.production` (prod, read by docker-compose.prod.yml)
**Switch**: `.\menu.ps1` option [20], or change `APP_ENV` in `.env`

---

## Dev Setup from Scratch

```bash
# 1. Clone and configure
git clone <repo-url>
cd SheetBoss
cp .env.example .env

# 2. Backend venv
cd backend
python -m venv .venv
.venv/Scripts/activate
pip install -r requirements.txt
cd ..

# 3. Frontend dependencies
cd frontend && npm install && cd ..

# 4. Start DB
docker compose up -d

# 5. Database setup
cd backend
.venv/Scripts/activate
alembic upgrade head
python -m app.seed
python -m app.seed_demo

# 6. Start services (2 terminals)
# Terminal 1: Backend
cd backend && .venv/Scripts/activate && flask run --host 0.0.0.0 --port 8010 --reload

# Terminal 2: Frontend
cd frontend && npm run dev

# Or: use interactive menu
.\menu.ps1
```

**Access**: Frontend http://localhost:3010 | API http://localhost:8010/api/v1/health | Login: `admin@local.dev` / `admin123!`

---

## Environment Variables

### Required
| Variable | Example | Note |
|----------|---------|------|
| APP_ENV | development | development / production |
| POSTGRES_USER | sheetboss | |
| POSTGRES_PASSWORD | sheetboss | Change in prod |
| POSTGRES_DB | sheetboss_dev | |
| DATABASE_URL | postgresql://sheetboss:sheetboss@localhost:5434/sheetboss_dev | localhost in dev, db:5432 in prod |
| SECRET_KEY | change-me | Change in prod |
| JWT_SECRET_KEY | change-me | Change in prod |

### Optional
| Variable | Default | Note |
|----------|---------|------|
| FLASK_ENV | development | |
| JWT_ACCESS_TOKEN_EXPIRES | 3600 | Seconds |
| CORS_ORIGINS | http://localhost:3010 | |
| SOLVER_TIME_LIMIT_SECONDS | 60 | |
| SOLVER_RANDOM_SEED | 42 | |

### Microsoft Graph (not implemented, planned MVP2)
| Variable | Note |
|----------|------|
| MICROSOFT_CLIENT_ID | Azure AD app |
| MICROSOFT_CLIENT_SECRET | |
| MICROSOFT_TENANT_ID | |
| DEFAULT_SENDER_EMAIL | |

---

## Production Build

```bash
# Full stack via Docker Compose
docker compose -f docker-compose.prod.yml --env-file .env.production up --build -d

# Frontend standalone
cd frontend && npm run build    # Output in dist/

# Backend standalone
cd backend && pip install -r requirements.txt && gunicorn -c gunicorn.conf.py wsgi:app
```

---

## Useful Commands

```bash
# Dev services
docker compose up -d                   # Start DB only
docker compose down                    # Stop DB

# Prod services
docker compose -f docker-compose.prod.yml --env-file .env.production up --build -d
docker compose -f docker-compose.prod.yml --env-file .env.production logs -f

# DB shell
psql -h localhost -p 5434 -U sheetboss -d sheetboss_dev

# Migrations
cd backend && .venv/Scripts/activate
alembic revision --autogenerate -m "description"
alembic upgrade head
alembic downgrade -1

# Tests
cd backend && .venv/Scripts/activate && pytest -v
cd backend && .venv/Scripts/activate && pytest --cov=app
```

## pgAdmin
Global setup at `C:/srv/pgadmin/` — `docker compose up -d`.
SheetBoss server: localhost:5434. Login: admin@vuscom.it / Vus7410!
