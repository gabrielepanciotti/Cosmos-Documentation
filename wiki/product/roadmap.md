---
tags: [product, roadmap, milestones, changelog]
created: 2026-04-25
sources: ""
---

# 09 — Roadmap & Changelog

## Milestones

| Milestone | Status | Key Deliverables |
|-----------|--------|-----------------|
| MVP0 | Done (2026-03-01) | Greedy solver, 10 constraints, Builder wizard, Results page, JWT auth, 78 tests |
| MVP1 | In progress | Activity-based architecture, availability patterns, results persistence, preset system |
| MVP2 | Planned | RBAC enforcement, email notifications (MS Graph), frontend refactoring |
| v1.0 | Future | CSV export, audit log, refresh token rotation, worker self-service |

---

## Backlog by Domain

### Solver Engine
| Task | Priority |
|------|----------|
| Explainability — top-3 candidates per assignment with score breakdown | P2 |
| Performance — pre-compute static features, cache temporal structures | P3 |
| Profiling with large datasets (50+ workers, 200+ requirements) | P3 |
| OR-Tools CP-SAT as alternative solver | P4 |

### Backend API
| Task | Priority |
|------|----------|
| Schedule editing post-generation (PUT assignments) | P2 |
| Export CSV server-side | P2 |
| Rate limiting on critical endpoints | P3 |
| CSRF protection | P3 |
| Email notifications via Microsoft Graph | P3 |

### Database
| Task | Priority |
|------|----------|
| `rules` table for constraint/weight persistence | P2 |
| `audit_log` table for change tracking | P3 |
| `email_log` table for email logging | P3 |
| Soft delete (deleted_at) on main entities | P3 |
| Cleanup duplicate migrations (#9, #11) | P4 |

### Frontend
| Task | Priority |
|------|----------|
| Template generator for requirements | P2 |
| Refactor Builder.jsx into section components | P2 |
| Refactor Results.jsx into components | P2 |
| Conflict resolution UI for infeasible schedules | P2 |
| Schedule editing UI post-generation | P3 |
| Multi-tenant UI (tenant switcher) | P3 |
| User management UI | P3 |
| Worker preferences UI | P3 |

### Auth & Security
| Task | Priority |
|------|----------|
| RBAC enforcement (manager, viewer, worker) | P2 |
| Refresh token rotation | P2 |
| Migrate to httpOnly cookies + CSRF | P3 |
| Audit logging for sensitive actions | P3 |

### DevOps
| Task | Priority |
|------|----------|
| docker-compose.prod.yml (separate) | P2 |
| CI/CD pipeline (GitHub Actions) | P3 |
| Frontend health checks | P3 |
| Monitoring and centralized logging | P3 |

### Tests
| Task | Priority |
|------|----------|
| Fix test auth/API (DB connection errors) | P2 |
| Frontend tests (Vitest/React Testing Library) | P3 |
| E2E tests (Playwright) | P4 |

---

## Active Implementation Plans

Plans for upcoming features are in `docs/plans/`:

| Plan | Status | Summary |
|------|--------|---------|
| [Builder Redesign](plans/2026-03-15-builder-redesign.md) | Planned | Unified preset selectors, timeline navigation, KPI badges, default drafts |
| [Shift Model Redesign](plans/2026-03-15-shift-model-redesign.md) | Planned | Decouple shifts from requirements, maxShiftDuration/minBreakHours, role rotation |
| [Published Schedules](plans/2026-03-16-published-schedules.md) | Planned | Publish combinations, calendar views, worker availabilities, unified TopBar |

---

## Changelog

### [2.0] — 2026-03-15 (Shift Model Redesign)

**Added**:
- Shift model redesign: worker shifts decoupled from role requirements
- New worker params: `maxShiftDuration`, `minBreakHours` (global + per-worker override)
- Solver affinity: consecutive requirement-slots prefer same worker
- Solver rotation scoring: specialist/generalist with configurable frequency
- Role requirements UI: card-per-role with colored badges + timeline view
- Requirement presets saved per activity
- Soft weights redesign: scale 0-10, interactive sliders
- Penalties section always visible
- Capacity warning: pre-generation (blocking) + post-generation (3 options)

**Changed**:
- Requirements section moved after Roles in Builder
- Worker card redesigned with avatar, stat pills, skill badges
- Draft stores references instead of full data copies
- Removed "Generate Availabilities/Shifts" buttons (auto-expand at generation)

**Fixed**:
- Critical: requirements not saved to draft (React state timing bug)
- Hard constraints and soft weights translated in CombinationDetail
- `config_snapshot` added to Result.to_dict()

### [1.4] — 2026-03-14 (Project Audit & Fix)

**Fixed**:
- ROOT CAUSE results=0: server-side expansion of patterns in `build_payload_from_draft()`
- Universal worker: workers without `roleSkills` now eligible for any role
- `save_result_to_db` crash: handle `activity=None`
- Gunicorn OOM: capped workers at max 4
- All 78/78 tests passing (was 75/78)

**Added**: `weekends_only` pattern, server-side pattern expansion safety net

### [1.3] — 2026-03-09 (Builder + Global Config)

**Added**: Availability UI section (D) with recurring patterns, global configuration fields, worker override modals

### [1.2] — 2026-03-06 (Global Constraints)

**Added**: `minWeeklyHours`, `globalMinRestHours`, `globalMinShiftDuration`

### [1.1] — 2026-03-05 (Scheduler Improvements)

**Added**: Multi-generation exploration (300 seeds, top 100), signature deduplication, strict mode with fallback, 63+ tests

### [1.0] — 2026-03-01 (MVP0)

**Added**: Flask app factory with 6 blueprints, 22 SQLAlchemy models, 15 Alembic migrations, Builder wizard (7 sections), Results visualization, JWT auth, draft CRUD, soft weight presets, i18n EN/IT, Docker Compose, seed data
