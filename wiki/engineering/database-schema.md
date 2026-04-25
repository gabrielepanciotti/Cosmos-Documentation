---
tags: [engineering, database, schema, postgres, alembic]
created: 2026-04-25
sources: ""
---

# 03 — Database Schema

**Engine**: PostgreSQL 16 | **DB**: sheetboss_dev | **User**: sheetboss | **Port**: 5434
**ORM**: SQLAlchemy 2.0 | **Migrations**: Alembic (15 versions, 2 duplicate legacy)

All tables: UUID PK, `created_at`/`updated_at`, multi-tenant via `tenant_id`.

---

## Core Tables

### tenants
Root multi-tenancy entity.

| Column | Type | Note |
|--------|------|------|
| id | UUID | PK |
| name | String | Tenant name |

**Relations**: 1:N → users, roles, workers, schedules, activities

### users
Authenticated users.

| Column | Type | Note |
|--------|------|------|
| id | UUID | PK |
| tenant_id | UUID | FK → tenants.id |
| email | String | Unique per tenant |
| password_hash | String | bcrypt |
| first_name, last_name | String | |
| role | String | 'admin' \| 'user' |

**Constraint**: `uq_tenant_email` (tenant_id, email)

### roles
Job roles (e.g., Nurse, Cashier).

| Column | Type | Note |
|--------|------|------|
| id | UUID | PK |
| tenant_id | UUID | FK → tenants.id |
| name | String | Role name |

**Constraint**: `uq_tenant_role_name` (tenant_id, name)

### workers
Schedulable units.

| Column | Type | Note |
|--------|------|------|
| id | UUID | PK |
| tenant_id | UUID | FK → tenants.id |
| first_name, last_name | String | |
| max_daily_hours | Float | Default 8 |
| max_weekly_hours | Float | Default 40 |
| min_weekly_hours | Float | Minimum weekly hours |
| min_rest_hours | Float | Default 11 |
| min_rest_days | Integer | Minimum rest days |
| min_shift_duration | Float | Minimum shift duration |
| max_consecutive_days | Integer | Default 6 |
| max_consecutive_nights | Integer | Default 3 |
| max_shifts_per_day | Integer | Default 1 |
| can_work_nights | Boolean | Default true |
| can_work_weekends | Boolean | Default true |
| priority_weight | Float | Priority weight |

**Relations**: 1:N → availabilities, assignments, role_skills

---

## Activity Architecture (post-MVP0)

### activities
Business entity (e.g., store, department).

| Column | Type | Note |
|--------|------|------|
| id | UUID | PK |
| tenant_id | UUID | FK |
| user_id | UUID | FK → users.id |
| name | String | |
| description | String | |
| timezone | String | |
| opening_time, closing_time | Time | Operating hours |

**Relations**: 1:N → configurations, activity_workers, activity_roles, drafts, results

### activity_configurations
Scheduling configuration per activity.

| Column | Type | Note |
|--------|------|------|
| id | UUID | PK |
| activity_id | UUID | FK → activities.id |
| name | String | Configuration name |
| is_default | Boolean | |
| schedule_type | String | |
| opening_time, closing_time | Time | |
| closed_days | JSON | Closed days |
| global_min_rest_hours | Float | |
| global_min_rest_days | Integer | |
| global_min_shift_duration | Float | |
| global_max_shifts_per_day | Integer | |

### activity_workers / activity_roles
Link tables: worker ↔ activity and role ↔ activity.

| Table | Columns | Constraint |
|-------|---------|-----------|
| activity_workers | activity_id (FK), worker_id (FK) | `uq_activity_worker` |
| activity_roles | activity_id (FK), role_id (FK) | `uq_activity_role` |

---

## Scheduling Tables (legacy MVP0 path)

### schedules
Schedule event container.

| Column | Type | Note |
|--------|------|------|
| id | UUID | PK |
| tenant_id | UUID | FK |
| event_name | String | |
| status | String | 'draft' \| 'published' |
| created_by | UUID | FK → users.id |

### schedule_versions
Single generated solution.

| Column | Type | Note |
|--------|------|------|
| id | UUID | PK |
| schedule_id | UUID | FK → schedules.id |
| version_number | Integer | |
| objective_score | Float | |
| coverage_rate | Float | |
| fairness_index | Float | |
| runtime_ms | Integer | |
| seed | Integer | RNG seed |

### shift_requirements / shift_assignments / constraint_snapshots
Demand slots, worker-to-shift assignments, and audit payload snapshots.

---

## Draft & Result Tables (activity-based path)

### draft_schedules
User-saved schedule drafts.

| Column | Type | Note |
|--------|------|------|
| id | UUID | PK |
| tenant_id | UUID | FK |
| user_id | UUID | FK → users.id |
| activity_id | UUID | FK (nullable) |
| name | String | |
| form_data | JSON | Complete Builder form state |
| is_temporary | Boolean | |
| expires_at | DateTime | |

### draft_availabilities
Draft-specific availability entries (worker_id, start/end, type).

### draft_requirement_patterns
Recurring requirement patterns (role_id, pattern_type, start/end time, required_workers, priority, specific_days, custom_dates).

### results
Schedule generation result.

| Column | Type | Note |
|--------|------|------|
| id | UUID | PK |
| activity_id | UUID | FK |
| draft_id | UUID | FK |
| event_name | String | |
| start_date, end_date | Date | Nullable |
| config_snapshot | JSON | Configuration used |
| total_combinations | Integer | |
| generation_time_ms | Integer | |
| solver_seed | Integer | |

### combinations
Single solution variant within a result.

| Column | Type | Note |
|--------|------|------|
| id | UUID | PK |
| result_id | UUID | FK → results.id |
| rank | Integer | Position by score |
| objective_score | Float | |
| coverage_rate | Float | |
| fairness_index | Float | |
| total_hours | Float | |
| total_violations | Integer | |

### combination_assignments
Individual assignments: combination_id, worker_id, role_id, start_datetime, end_datetime.

---

## Supporting Tables

### worker_role_skills
Worker competency per role (skill_level 1-5). Constraint: `uq_worker_role`.

### soft_weight_presets
Preset configurations for soft weights (system + user-defined). Contains all weight columns (fairness, preference, skill_match, pairing, continuity, etc.) with defaults.

### availabilities
Worker availability windows: worker_id, start/end datetime, type ('unavailable' | 'preferred').

---

## Alembic Migrations (15 versions)

| # | Description |
|---|-------------|
| 1 | Initial schema (core tables) |
| 2 | DraftSchedule table |
| 3 | User profile fields |
| 4 | Global rest days, max shifts |
| 5 | Draft is_temporary + expires_at |
| 6 | ActivityConfiguration table |
| 7 | WorkerRoleSkill table |
| 8 | User.role field |
| 9 | ActivityConfiguration (duplicate legacy — do not touch) |
| 10 | Activity + Result + Combination tables |
| 11 | WorkerRoleSkill (duplicate legacy — do not touch) |
| 12 | Worker.min_weekly_hours |
| 13 | ActivityWorker min_weekly_hours extension |
| 14 | Result dates nullable |
| 15 | SoftWeightPreset table |

**Warning**: Migrations #9 and #11 are duplicates — legacy, do not modify.
