---
title: DB Schema (tabelle tenant-facing)
tags: [engineering, autogen, database]
assistant_visibility: public
---

## Schema pubblico Cosmos

### `workers`

| Colonna | Tipo | Nullable |
|---|---|---|
| `id` | `UUID` | no |
| `tenant_id` | `UUID` | no |
| `first_name` | `VARCHAR(100)` | no |
| `last_name` | `VARCHAR(100)` | no |
| `max_daily_hours` | `FLOAT` | si |
| `max_weekly_hours` | `FLOAT` | si |
| `min_weekly_hours` | `FLOAT` | si |
| `min_rest_hours` | `FLOAT` | si |
| `min_rest_days` | `INTEGER` | si |
| `min_shift_duration` | `FLOAT` | si |
| `max_shift_duration` | `FLOAT` | si |
| `min_break_hours` | `FLOAT` | si |
| `max_consecutive_days` | `INTEGER` | si |
| `max_consecutive_nights` | `INTEGER` | si |
| `max_shifts_per_day` | `INTEGER` | si |
| `can_work_nights` | `BOOLEAN` | si |
| `can_work_weekends` | `BOOLEAN` | si |
| `priority_weight` | `INTEGER` | si |
| `hourly_cost` | `FLOAT` | si |
| `created_at` | `DATETIME` | no |
| `updated_at` | `DATETIME` | no |
| `deleted_at` | `DATETIME` | si |

### `roles`

| Colonna | Tipo | Nullable |
|---|---|---|
| `id` | `UUID` | no |
| `tenant_id` | `UUID` | no |
| `name` | `VARCHAR(100)` | no |
| `created_at` | `DATETIME` | no |
| `deleted_at` | `DATETIME` | si |

### `activities`

| Colonna | Tipo | Nullable |
|---|---|---|
| `id` | `UUID` | no |
| `tenant_id` | `UUID` | no |
| `user_id` | `UUID` | no |
| `name` | `VARCHAR(255)` | no |
| `description` | `TEXT` | si |
| `timezone` | `VARCHAR(50)` | no |
| `geofence_lat` | `FLOAT` | si |
| `geofence_lng` | `FLOAT` | si |
| `geofence_radius_meters` | `INTEGER` | si |
| `manager_approval_required` | `BOOLEAN` | no |
| `show_all_workers` | `BOOLEAN` | no |
| `created_at` | `DATETIME` | no |
| `updated_at` | `DATETIME` | no |
| `deleted_at` | `DATETIME` | si |

### `activity_configurations`

| Colonna | Tipo | Nullable |
|---|---|---|
| `id` | `UUID` | no |
| `tenant_id` | `UUID` | no |
| `activity_id` | `UUID` | no |
| `name` | `VARCHAR(255)` | no |
| `is_default` | `BOOLEAN` | no |
| `start_date` | `DATE` | si |
| `end_date` | `DATE` | si |
| `timezone` | `VARCHAR(50)` | no |
| `schedule_type` | `VARCHAR(20)` | si |
| `opening_time` | `TIME` | si |
| `closing_time` | `TIME` | si |
| `closed_days` | `JSON` | si |
| `global_min_rest_hours` | `INTEGER` | si |
| `global_min_rest_days` | `INTEGER` | si |
| `global_min_shift_duration` | `INTEGER` | si |
| `global_max_shifts_per_day` | `INTEGER` | si |
| `global_standard_shift_duration` | `FLOAT` | si |
| `global_max_shift_duration` | `FLOAT` | si |
| `global_min_break_hours` | `FLOAT` | si |
| `global_max_daily_hours` | `FLOAT` | si |
| `global_max_weekly_hours` | `FLOAT` | si |
| `global_max_consecutive_days` | `INTEGER` | si |
| `global_max_consecutive_nights` | `INTEGER` | si |
| `night_shift_restriction` | `BOOLEAN` | si |
| `weekend_restriction` | `BOOLEAN` | si |
| `respect_availability` | `BOOLEAN` | si |
| `constraint_toggles` | `JSON` | si |
| `created_at` | `DATETIME` | no |
| `updated_at` | `DATETIME` | no |

### `results`

| Colonna | Tipo | Nullable |
|---|---|---|
| `id` | `UUID` | no |
| `tenant_id` | `UUID` | no |
| `activity_id` | `UUID` | no |
| `draft_id` | `UUID` | si |
| `event_name` | `VARCHAR(255)` | no |
| `start_date` | `DATE` | si |
| `end_date` | `DATE` | si |
| `config_snapshot` | `JSON` | no |
| `total_combinations` | `INTEGER` | no |
| `generation_time_ms` | `INTEGER` | si |
| `solver_seed` | `INTEGER` | si |
| `created_at` | `DATETIME` | no |
| `deleted_at` | `DATETIME` | si |

### `combinations`

| Colonna | Tipo | Nullable |
|---|---|---|
| `id` | `UUID` | no |
| `tenant_id` | `UUID` | no |
| `result_id` | `UUID` | no |
| `rank` | `INTEGER` | no |
| `objective_score` | `FLOAT` | no |
| `coverage_rate` | `FLOAT` | no |
| `fairness_index` | `FLOAT` | si |
| `total_hours` | `FLOAT` | si |
| `total_violations` | `INTEGER` | si |
| `feature_scores` | `JSON` | si |
| `is_manually_edited` | `BOOLEAN` | no |
| `created_at` | `DATETIME` | no |
| `updated_at` | `DATETIME` | no |

### `combination_assignments`

| Colonna | Tipo | Nullable |
|---|---|---|
| `id` | `UUID` | no |
| `tenant_id` | `UUID` | no |
| `combination_id` | `UUID` | no |
| `worker_id` | `UUID` | no |
| `role_id` | `UUID` | no |
| `start_datetime` | `DATETIME` | no |
| `end_datetime` | `DATETIME` | no |
| `created_at` | `DATETIME` | no |
| `updated_at` | `DATETIME` | no |

### `draft_schedules`

| Colonna | Tipo | Nullable |
|---|---|---|
| `id` | `UUID` | no |
| `tenant_id` | `UUID` | no |
| `user_id` | `UUID` | no |
| `activity_id` | `UUID` | si |
| `name` | `VARCHAR(255)` | no |
| `form_data` | `JSON` | si |
| `is_temporary` | `BOOLEAN` | no |
| `is_default` | `BOOLEAN` | no |
| `expires_at` | `DATETIME` | si |
| `availability_preset_id` | `UUID` | si |
| `is_named` | `BOOLEAN` | no |
| `created_at` | `DATETIME` | no |
| `updated_at` | `DATETIME` | no |
| `deleted_at` | `DATETIME` | si |

### `published_schedules`

| Colonna | Tipo | Nullable |
|---|---|---|
| `id` | `UUID` | no |
| `tenant_id` | `UUID` | no |
| `activity_id` | `UUID` | no |
| `combination_id` | `UUID` | no |
| `start_date` | `DATE` | no |
| `end_date` | `DATE` | no |
| `published_by` | `UUID` | no |
| `published_at` | `DATETIME` | no |
| `replaced_at` | `DATETIME` | si |
| `status` | `VARCHAR(20)` | no |
| `created_at` | `DATETIME` | no |
| `updated_at` | `DATETIME` | no |

