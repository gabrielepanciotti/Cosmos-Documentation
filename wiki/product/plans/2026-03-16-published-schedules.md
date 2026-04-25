---
tags: [product, plans, published-schedules]
created: 2026-03-16
sources: ""
---

# Published Schedules + Unified TopBar — Implementation Plan

**Goal**: Enable users to select a generated combination as the definitive schedule, view it in a calendar page with multiple views, manage worker availabilities, and regenerate schedules. Also unify the TopBar across all pages.

**Architecture**: Two new DB tables (`published_schedules`, `worker_availabilities`) with new Flask blueprints. Frontend gets shared TopBar component, PublishedSchedules page with 4 view modes × 2 perspectives, and publish flow from ResultDetail. Solver is untouched — regeneration reuses `POST /mvp/generate`.

---

## New Backend Files
| File | Purpose |
|------|---------|
| `api/v1/published_schedules.py` | CRUD + calendar + regenerate endpoints |
| `api/v1/availabilities.py` | Worker availability CRUD for activities |
| `tests/test_published_schedules.py` | Tests |
| `tests/test_availabilities.py` | Tests |

## New Frontend Files
| File | Purpose |
|------|---------|
| `components/TopBar.jsx` | Unified two-level TopBar |
| `components/NavBar.jsx` | Level 2 navigation tabs |
| `pages/PublishedSchedules.jsx` | Main orchestrator page |
| `components/published/WeeklyView.jsx` | Weekly calendar grid |
| `components/published/DailyView.jsx` | Daily card view |
| `components/published/MonthlyView.jsx` | Month grid |
| `components/published/TimelineView.jsx` | Gantt timeline |
| `components/published/PublishModal.jsx` | Publish combination modal |
| `components/published/AvailabilityModal.jsx` | Add availability modal |
| `hooks/usePublishedSchedules.js` | Fetch/publish/calendar hook |
| `hooks/useWorkerAvailabilities.js` | Availability CRUD hook |

## Chunks

### Chunk 1: Database Models + Migration
- `PublishedSchedule`: tenant_id, activity_id, combination_id, start_date, end_date, published_by, status (active/replaced/archived)
- `WorkerAvailability`: tenant_id, activity_id, worker_id, availability_type (unavailable:vacation/sick/etc, preferred), pattern_type (one_time/recurring_weekly/date_range), datetimes + weekly fields, group_id, is_active, notes

### Chunk 2: Backend API — Published Schedules
- POST /published-schedules (publish combination, auto-replace overlapping)
- GET /published-schedules (list by activity, filter active)
- GET /published-schedules/:id/calendar (calendar data with assignments)
- POST /published-schedules/:id/regenerate (merge availabilities, call generate)

### Chunk 3: Backend API — Worker Availabilities
- CRUD endpoints under `/profile/activities/:id/availabilities`
- Bulk operations for weekly schedules
- Absence type filtering

### Chunk 4: Frontend — Unified TopBar
- Extract shared TopBar from all pages
- Level 1: Activity selector + profile menu
- Level 2: NavBar with Builder / Risultati / Turni Definitivi tabs
- Replace inline headers in all pages

### Chunk 5: Frontend — PublishedSchedules Page
- 4 view modes: weekly (default), daily, monthly, timeline (Gantt)
- 2 perspectives: by worker, by role
- Availability overlay (colored bands)
- Regenerate button

### Chunk 6: Frontend — Publish Flow
- "Usa come Turno Definitivo" button in ResultDetail
- PublishModal: confirm dates, name, note
- Post-publish redirect to PublishedSchedules

## Dependencies
```
Chunk 1 (DB) → Chunk 2, 3 (Backend) → Chunk 5, 6 (Frontend)
Chunk 4 (TopBar) — independent, can run in parallel
```
