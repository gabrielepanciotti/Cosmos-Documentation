---
tags: [engineering, auth, security, jwt, rbac]
created: 2026-04-25
sources: ""
---

# 07 — Auth & Security

## Current Implementation

- **Transport**: JWT Bearer token in localStorage
- **Library**: Flask-JWT-Extended 4.6.0
- **Password hashing**: bcrypt via werkzeug
- **Token lifetime**: 1 hour (configurable via `JWT_ACCESS_TOKEN_EXPIRES`)
- **CORS**: Configured for frontend origin

## Auth Flow

1. `POST /auth/login` with email + password
2. Server validates credentials, returns JWT token + user object
3. Frontend stores token in localStorage
4. All subsequent requests include `Authorization: Bearer <token>`
5. `POST /auth/logout` invalidates token server-side

## RBAC

| Role | Current Behavior | Planned Behavior |
|------|-----------------|------------------|
| admin | Full access | Full access + user management |
| user | Full access (same as admin) | manager: read/write schedules |
| — | — | viewer: read-only |
| — | — | worker: view own shifts |

**Current state**: RBAC exists in the model (`users.role` column) but is not enforced on endpoints. Only `POST /auth/users` checks for admin role. All other endpoints allow any authenticated user.

## Tenant Isolation

- Every DB record has `tenant_id`
- `tenant_id` is extracted from JWT, **never from request payload**
- All queries filter by `tenant_id` automatically
- Cross-tenant access is impossible at the query level

## Planned Improvements (MVP2+)

| Improvement | Priority | Status |
|-------------|----------|--------|
| RBAC enforcement on all endpoints | P2 | Planned |
| Refresh token rotation | P2 | Planned |
| Migration to httpOnly cookies + CSRF | P3 | Planned |
| Audit logging for sensitive actions | P3 | Planned |

## Security Notes

- Dev credentials: `admin@local.dev` / `admin123!` (seed script)
- SECRET_KEY and JWT_SECRET_KEY must be changed in production
- No rate limiting on endpoints (planned)
- No CSRF protection (planned with cookie migration)
