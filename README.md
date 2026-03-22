# SheetBoss — AI Shift Manager SaaS

> Multi-tenant SaaS for constraint-based shift scheduling and optimization.
> Not a calendar — a solver with explainability, versioning, and auditability.

## Quick Navigation

| Document | Content |
|----------|---------|
| [01 — Vision & Scope](docs/01-vision-and-scope.md) | Product definition, users, principles, out of scope |
| [02 — Architecture](docs/02-architecture.md) | System architecture, tech stack, data flow, patterns |
| [03 — Database Schema](docs/03-database-schema.md) | All tables, columns, relationships, migrations |
| [04 — API Reference](docs/04-api-reference.md) | Every endpoint with input/output contracts |
| [05 — Scheduler Engine](docs/05-scheduler-engine.md) | Solver algorithm, hard constraints, soft scoring |
| [06 — Frontend](docs/06-frontend.md) | React architecture, Builder wizard, Results pages |
| [07 — Auth & Security](docs/07-auth-and-security.md) | JWT, RBAC, tenant isolation |
| [08 — Deployment](docs/08-deployment.md) | Dev setup, Docker, production, env vars |
| [09 — Roadmap & Changelog](docs/09-roadmap.md) | Milestones, current status, backlog, version history |
| [10 — Agent Guide](docs/10-agent-guide.md) | Agent domains, responsibilities, file ownership |
| [Plans](docs/plans/) | Implementation plans for upcoming features |

## Current Status

| Milestone | Status | Description |
|-----------|--------|-------------|
| MVP0 | Done | Greedy solver, 10 hard+soft constraints, 78 tests |
| MVP1 | In progress | Activity-based architecture, availability, results persistence |
| MVP2 | Planned | RBAC enforcement, email notifications, frontend refactoring |
| v1.0 | Future | CSV export, audit log, refresh token rotation |

## Tech Stack

- **Backend**: Flask 3.0, SQLAlchemy 2.0, Alembic, PostgreSQL 16
- **Frontend**: React 18, Vite 5, Tailwind CSS
- **Auth**: JWT Bearer (Flask-JWT-Extended)
- **Solver**: Greedy deterministic (OR-Tools CP-SAT as future evolution)
- **Container**: Docker Compose (db + backend + frontend + pgAdmin)

## Source Code

Repository: `C:/srv/SheetBoss` — Flask backend + React frontend monorepo.

## Credentials (Dev)

- **Login**: `admin@local.dev` / `admin123!`
- **Ports**: Backend 8010, DB 5434, Frontend 3010 (dev) / 9010 (prod), pgAdmin 5050
