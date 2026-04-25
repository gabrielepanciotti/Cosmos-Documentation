---
tags: [engineering, architecture, stack, patterns]
created: 2026-04-25
sources: ""
---

# 02 — Architecture

## Overview

SaaS multi-tenant for shift scheduling. The user configures workers, roles, constraints, and requirements via a wizard (Builder), the greedy solver generates optimized solutions, results are visualized and exported.

## Main Data Flow

```
Login → JWT token in localStorage
    ↓
Builder (7 sections) → Configure event, workers, roles, availability, requirements, constraints, weights
    ↓
POST /api/v1/mvp/generate → Full payload
    ↓
SchedulerService → Validate payload, multi-seed exploration (up to 300 seeds)
    ↓
SchedulerEngine.solve() per seed:
  1. _sort_requirements (day+time based)
  2. _get_eligible_workers (role + availability + night/weekend filter)
  3. _rank_workers_for_requirement (feature vector + penalty → score)
  4. _can_assign (hard constraint check)
  5. _diversify_ranked_workers (shuffle band ±0.15 for variety)
  6. Assign best worker → repeat
    ↓
Deduplication by signature (worker IDs + hours ±0.01)
    ↓
DB persistence (Result + Combination + CombinationAssignment)
    ↓
Response → Top N generations, by_worker/by_day tables, hard report, soft metrics
    ↓
Results page → Visualization, PDF export
```

## Architectural Patterns

| Pattern | Implementation |
|---------|---------------|
| App Factory | `create_app()` in `backend/app/__init__.py` |
| Blueprint per domain | auth, mvp, drafts, results, profile, weight_presets |
| Service layer | `SchedulerService` orchestrates solver + DB |
| Multi-tenancy | Every record has `tenant_id`, query-level isolation |
| UUID PK | All tables use UUID as primary key |
| Activity-based | Groups workers/roles/configurations per business activity |

## Architectural Decisions

| Decision | Motivation |
|----------|-----------|
| Flask (not FastAPI) | Simplicity, sync is sufficient for batch scheduling |
| Greedy (not OR-Tools CP-SAT) | Fast MVP, OR-Tools planned as future evolution |
| JWT in localStorage | Simplicity for SPA, migration to httpOnly cookies planned |
| Multi-generation exploration | Explore solution space with different seeds for variety |
| Signature deduplication | Avoid identical solutions from different seeds |

## Project Structure

```
SheetBoss/
├── backend/
│   ├── app/
│   │   ├── __init__.py              # Application factory
│   │   ├── extensions.py            # SQLAlchemy, JWT, Migrate
│   │   ├── models.py                # 22 database models
│   │   ├── seed.py                  # Dev seed script
│   │   ├── api/v1/
│   │   │   ├── auth.py              # Login/logout/me/users
│   │   │   ├── mvp.py               # Generate schedule
│   │   │   ├── drafts.py            # Draft CRUD
│   │   │   ├── results.py           # Results + combinations + export
│   │   │   ├── profile.py           # Activities, workers, roles, configs, presets
│   │   │   └── weight_presets.py    # Soft weight presets
│   │   ├── services/
│   │   │   └── scheduler_service.py # Business logic orchestration
│   │   └── solver/
│   │       └── engine.py            # Greedy solver engine
│   ├── migrations/versions/         # 15 Alembic migrations
│   ├── tests/                       # Pytest test suite (78 tests)
│   ├── requirements.txt
│   └── wsgi.py
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Login.jsx
│   │   │   ├── Builder.jsx          # 7-section wizard (~1700 lines)
│   │   │   ├── Results.jsx          # Results overview
│   │   │   ├── ResultsList.jsx      # List of generations
│   │   │   ├── ResultDetail.jsx     # Single generation detail
│   │   │   └── CombinationDetail.jsx
│   │   ├── components/
│   │   │   ├── builder/             # Builder section components
│   │   │   ├── RequirementPatternForm.jsx
│   │   │   └── WeightPresetSelector.jsx
│   │   ├── i18n/translations.js     # EN/IT
│   │   ├── App.jsx                  # Router
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
├── docker-compose.yml
├── docker-compose.prod.yml
├── menu.ps1                         # Interactive dev/prod menu
└── .env / .env.production
```

## Dependencies

### Backend
| Package | Version | Purpose |
|---------|---------|---------|
| Flask | 3.0.0 | Web framework |
| SQLAlchemy | 2.0.23 | ORM |
| Flask-Migrate | 4.0.5 | Alembic integration |
| Flask-JWT-Extended | 4.6.0 | JWT authentication |
| Flask-CORS | 4.0.0 | Cross-origin support |
| psycopg2-binary | 2.9.9 | PostgreSQL driver |
| gunicorn | 21.2.0 | WSGI server (prod) |
| pytest | 7.4.3 | Testing |

### Frontend
| Package | Version | Purpose |
|---------|---------|---------|
| React | 18.2.0 | UI framework |
| react-router-dom | 6.20.0 | Client routing |
| lucide-react | 0.294.0 | Icons |
| jspdf | 4.2.0 | PDF export |
| Vite | 5.0.8 | Build tool |
| Tailwind CSS | 3.3.6 | Styling |
