---
tags: [operations, agents, ai, guide]
created: 2026-04-25
sources: ""
---

# 10 — Agent Guide

This document defines agent domains for AI coding assistants working on SheetBoss. Each agent owns specific files and responsibilities. When modifying SheetBoss, identify which agent domain your task falls into and follow its constraints.

---

## Agent Domains

### auth
**Scope**: JWT authentication, RBAC, tenant isolation.
**Owns**: `api/v1/auth.py`, `Login.jsx`
**Responsibilities**: Login/logout, password change, JWT refresh, route protection, RBAC permissions, user CRUD (`POST /auth/users`), tenant enforcement.
**Current state**: JWT in localStorage functional. RBAC column exists but not enforced on most endpoints.
**Backlog**: Enforce real RBAC roles, refresh token rotation, httpOnly cookies migration, audit logging.

### builder
**Scope**: 7-section scheduling configuration wizard.
**Owns**: `Builder.jsx` (~1700 lines), `components/builder/*`, `RequirementPatternForm.jsx`, `api/v1/mvp.py`, `api/v1/drafts.py`
**Responsibilities**: Form state management, localStorage auto-save, draft CRUD, payload validation for `/mvp/generate`, activity/configuration/preset selection, i18n.
**Current state**: All 7 sections implemented. Monolithic Builder.jsx — refactoring planned.
**Backlog**: Component refactoring, template generator, import/export.

### scheduler (solver)
**Scope**: Core scheduling engine.
**Owns**: `solver/engine.py`, `services/scheduler_service.py`
**Responsibilities**: Hard constraint enforcement (10 checks), soft feature scoring (11 features + 2 penalties), multi-generation exploration (300 seeds, top 100), deterministic output, availability pattern handling.
**Current state**: Greedy deterministic solver, v0.phase3.penalties-tunable.
**Backlog**: Explainability, performance optimization, OR-Tools integration.

### checker
**Scope**: Schedule validation and diagnostics.
**Owns**: `backend/tests/`, debug scripts
**Responsibilities**: Hard constraint validation (11 checks), soft warnings, coverage analysis, fairness metrics, data integrity checks.
**Key constraints checked**: NO_OVERLAP, MAX_DAILY_HOURS, MAX_WEEKLY_HOURS, MIN_WEEKLY_HOURS, GLOBAL_MIN_REST, MIN_SHIFT_DURATION, MAX_SHIFTS_PER_DAY, NIGHT_RESTRICTION, WEEKEND_RESTRICTION, RESPECT_AVAILABILITY, SKILL_ROLE_ELIGIBILITY.

### results
**Scope**: Schedule visualization and export.
**Owns**: `Results.jsx` (~1300 lines), `ResultsList.jsx`, `ResultDetail.jsx`, `CombinationDetail.jsx`
**Responsibilities**: by_worker/by_day tables, metrics display, PDF export (jspdf), CSV export, multi-generation navigation, combination comparison.
**Backlog**: Conflict resolution UI, component refactoring, post-generation editing.

### database
**Scope**: PostgreSQL schema and ORM.
**Owns**: `models.py`, `migrations/versions/`, `alembic.ini`
**Responsibilities**: 22 SQLAlchemy models, 15 Alembic migrations, UUID PKs, multi-tenancy via tenant_id, relationships, indexes.
**Rules**: Always use Alembic for schema changes. Never ALTER manually in prod. 2 duplicate legacy migrations (#9, #11) — do not touch.

### notifications
**Scope**: Email and notifications via Microsoft Graph API.
**Owns**: `services/email/` (planned), `api/v1/notifications.py` (planned)
**Status**: NOT implemented — planned for MVP2.
**Planned**: Schedule publication emails, PDF attachments, modification notifications.
**Requires**: MICROSOFT_CLIENT_ID, MICROSOFT_CLIENT_SECRET, MICROSOFT_TENANT_ID, DEFAULT_SENDER_EMAIL.

### topbar
**Scope**: Header navigation across all pages.
**Owns**: Future `TopBar.jsx` component
**Current state**: Navigation is inline in each page (Builder, Results, etc.) — no unified component.
**Backlog**: Create unified TopBar.jsx, activity selector dropdown, responsive mobile menu.

### ui-components
**Scope**: Reusable React components.
**Owns**: `components/RequirementPatternForm.jsx`, future shared components
**Responsibilities**: Style standards, accessibility, i18n support.
**Backlog**: Extract Builder/Results into reusable components, unified TopBar, worker preferences UI.

---

## Cross-Cutting Rules

1. **Multi-tenancy**: Every DB query MUST filter by `tenant_id`. Never accept tenant_id from client payload.
2. **Migrations**: All schema changes through Alembic. Never manual ALTER in production.
3. **i18n**: All user-facing strings in `translations.js` (EN + IT).
4. **Error handling**: Consistent JSON format `{ error_code, message, details }`.
5. **Testing**: Run `pytest tests/ -v` after any backend change. Maintain 78+ passing tests.
6. **Determinism**: Solver must produce identical output for same input + seed.
