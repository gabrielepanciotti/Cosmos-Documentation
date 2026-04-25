---
tags: [engineering, api, endpoints, contracts]
created: 2026-04-25
sources: ""
---

# 04 — API Reference

**Base URL**: `http://localhost:8010/api/v1`
**Auth**: JWT Bearer token (header `Authorization: Bearer <token>`)

---

## Auth

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | /auth/login | Public | Login, returns JWT token + user object |
| POST | /auth/logout | JWT | Logout |
| GET | /auth/me | JWT | Current user info |
| POST | /auth/change-password | JWT | Change password |
| PUT | /auth/profile | JWT | Update first_name/last_name |
| POST | /auth/users | JWT (admin) | Create new user |

### POST /auth/login
**Input**: `{ email, password }`
**Output 200**: `{ token, user: { id, email, first_name, last_name, role } }`

### POST /auth/users
**Input**: `{ email, password, first_name, last_name, role? }`
**Output 201**: `{ user }` | **403** if not admin

---

## Health

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | /health | Public | Returns `{ status: "ok" }` |

---

## Scheduler

### POST /mvp/generate
**Auth**: JWT required

**Input payload**:
```json
{
  "event": { "name", "startDate", "endDate", "timezone" },
  "workers": [{
    "id", "name", "maxDailyHours", "maxWeeklyHours", "minRestHours",
    "maxConsecutiveDays", "maxConsecutiveNights", "maxShiftsPerDay",
    "canWorkNights", "canWorkWeekends", "priorityWeight",
    "skills": [{ "roleId", "level" }]
  }],
  "roles": [{ "id", "name" }],
  "availability": [{ "workerId", "start", "end", "type" }],
  "requirements": [{
    "roleId", "roleName", "start", "end", "requiredWorkers", "priorityLevel"
  }],
  "hard_constraints": {
    "noOverlap", "respectAvailability", "minRestHours", "maxDailyHours",
    "maxWeeklyHours", "maxConsecutiveDays", "maxConsecutiveNights",
    "maxShiftsPerDay", "nightShiftRestriction", "weekendRestriction"
  },
  "hard_constraint_values": {
    "globalMinRestHours", "globalMaxDailyHours", "globalMaxWeeklyHours",
    "globalMaxConsecutiveDays", "globalMaxConsecutiveNights", "globalMaxShiftsPerDay"
  },
  "soft_weights": {
    "fairnessWeight", "skillMatchWeight", "preferenceWeight", "pairingWeight",
    "continuityWeight", "consecutiveNightsWeight", "weekendBalanceWeight",
    "availabilityQualityWeight", "overtimeRiskWeight", "restRiskWeight"
  },
  "strict": true,
  "seed": 42,
  "num_generations": 10
}
```

**Output 200**:
```json
{
  "assignments": [...],
  "generations": [{ "seed", "assignments", "stats", "features", "penalties" }],
  "schedule": { "id", "event_name", "status" },
  "report": { "hardReport": { "checks": [...], "allPassed": true } },
  "tables": { "byWorker": [...], "byDay": [...] },
  "searchStats": { "totalAttempted", "uniqueFound", "strictFailed" }
}
```

**Errors**: 400 invalid payload, 422 infeasible (strict mode)

---

## Drafts

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | /drafts | JWT | List drafts. Optional `?activity_id=<uuid>` |
| POST | /drafts | JWT | Create draft `{ name, form_data, activity_id? }` |
| GET | /drafts/:id | JWT | Get single draft with form_data |
| PUT | /drafts/:id | JWT | Update draft |
| DELETE | /drafts/:id | JWT | Delete draft |

---

## Results

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | /results | JWT | List results. Optional `?activity_id=<uuid>` |
| GET | /results/:id | JWT | Get result with combinations |
| GET | /results/:id/combinations | JWT | List combinations for result |
| GET | /results/:id/export.csv | JWT | Export CSV. Optional `?combination_id=<uuid>` |
| GET | /combinations/:id | JWT | Get combination with assignments |

---

## Activities & Profile

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | /profile/activities | JWT | List activities |
| POST | /profile/activities | JWT | Create activity |
| GET | /profile/activities/:id | JWT | Get activity (with workers, roles, configs) |
| PUT | /profile/activities/:id | JWT | Update activity |
| DELETE | /profile/activities/:id | JWT | Delete activity |
| GET | /profile/activities/:id/workers | JWT | List activity workers |
| POST | /profile/activities/:id/workers | JWT | Create worker + link |
| PUT | /profile/activities/:id/workers/:wid | JWT | Update worker |
| GET | /profile/activities/:id/roles | JWT | List activity roles |
| POST | /profile/activities/:id/roles | JWT | Create role + link |
| GET | /profile/activities/:id/configurations | JWT | List configurations |
| POST | /profile/activities/:id/configurations | JWT | Create configuration |
| PUT | /profile/activities/:id/configurations/:cid | JWT | Update configuration |
| DELETE | /profile/activities/:id/configurations/:cid | JWT | Delete configuration |
| GET | /profile/activities/:id/drafts | JWT | List activity drafts |

---

## Weight Presets

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | /weight-presets | JWT | List system + user presets |
| POST | /weight-presets | JWT | Create preset |
| GET | /weight-presets/:id | JWT | Get preset |
| PUT | /weight-presets/:id | JWT | Update (403 for system presets) |
| DELETE | /weight-presets/:id | JWT | Delete (403 for system presets) |
