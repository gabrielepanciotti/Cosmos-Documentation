---
tags: [product, vision, scope, principles]
created: 2026-04-25
sources: ""
---

# 01 — Vision & Scope

## What SheetBoss Does

SaaS multi-tenant that generates optimized work schedules for complex, irregular environments: multi-day festivals, venues with night operations, high-season hospitality, temporary staffing, production crews.

**It is not a calendar.** It is a constraint-based scheduling and optimization system with explainability, versioning, and auditability.

## Target Users

| Role | Access | Description |
|------|--------|-------------|
| admin | Full | Tenant management, exceptions, audit |
| manager | Events/workers/schedules | Operational planning |
| viewer | Read-only | Schedule visibility |
| worker | Own shifts (future) | Worker self-service portal |

## Core Functionality (MVP)

1. **Event creation** — multi-day, timezone-aware
2. **Worker management** — roles/skills, individual constraints
3. **Availability windows** — unavailable (hard) / preferred (soft)
4. **Staffing requirements** — shift blocks, required workers, priority
5. **Rules & weights** — configurable hard constraints + soft weights
6. **Schedule generation** — preview → approve workflow
7. **Versioning** — multiple schedule versions per event with deduplication
8. **Conflict reporting** — hard/soft violations with detail
9. **Export** — PDF client-side (jspdf), CSV server-side (backlog)
10. **Multi-tenant isolation** — tenant_id from auth, never from payload

## Non-Negotiable Principles

- **Determinism**: same seed → same schedule
- **Hard constraints never silently violated**: if infeasible → block + explain + suggest fix
- **Explainability**: why this worker? why not eligible?
- **Audit trail**: every generation has constraint_snapshot, created_by, created_at

## Out of Scope (MVP)

- Payroll integration
- Demand forecasting
- Mobile app
- Real-time collaboration
- Per-country labor law engine

## Business Model

SaaS with subscription tiers. Seat-based licensing planned. Enterprise tier will include SSO/OAuth.
