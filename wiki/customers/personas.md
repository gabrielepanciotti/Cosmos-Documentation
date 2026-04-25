---
tags: [customers, personas, users, segments]
created: 2026-04-25
sources: ""
---

# Users & Personas

## User Roles (System)

| Role | Access Level | Status |
|------|-------------|--------|
| **Admin** | Full access — user management, all features | Implemented |
| **Manager** | Events, workers, schedules (read/write) | Model exists, enforcement planned (MVP2) |
| **Viewer** | Read-only access to schedules and reports | Planned |
| **Worker** | View own shifts, update own availability | Planned (v1.0+) |

## Target Users

### Primary
1. **Event Operations Lead** — Festival/event organizers managing complex multi-day schedules
2. **HR / Staffing Manager** — Seasonal businesses with compliance and fairness requirements
3. **Team Lead / Role Supervisor** — Domain-specific leads (security, bar, kitchen) responsible for coverage

### Secondary
- Teams currently managing shifts with spreadsheets and wanting automation
- Agencies managing staff across multiple venues/clients

## Personas

### 1. Marco — Event Operations Lead

| Field | Detail |
|-------|--------|
| **Role** | Operations director for a 3-day music festival |
| **Goal** | Create shift schedules quickly, handle last-minute changes |
| **Pain Points** | Chaotic WhatsApp coordination, no-shows, fragile Excel sheets, overnight shifts across day boundaries |
| **Scenario** | Festival with 50+ workers, 8 roles, 3 days with night shifts. Needs to generate schedule in minutes, not hours. Wants what-if comparison between different weight configurations. |
| **Success Metric** | Schedule generated in < 5 min, zero hard constraint violations, workers notified automatically |

### 2. Laura — HR / Staffing Manager

| Field | Detail |
|-------|--------|
| **Role** | HR manager for a seasonal hospitality chain |
| **Goal** | Ensure labor compliance and fair shift distribution |
| **Pain Points** | Unintentional labor law violations, worker complaints about unfair scheduling, manual tracking of hours and rest periods |
| **Scenario** | Peak season (June-September), weekly scheduling for 30 workers. Needs weekend/night balance, minimum rest enforcement, max consecutive days tracking. |
| **Success Metric** | Zero compliance violations, fairness index > 0.85, < 5 min per weekly schedule |

### 3. Giuseppe — Role Supervisor

| Field | Detail |
|-------|--------|
| **Role** | Security team lead at a venue |
| **Goal** | Ensure coverage and correct skill/role matching |
| **Pain Points** | Uncovered shifts, workers assigned to roles they're not qualified for, inconsistent skill utilization |
| **Scenario** | 24/7 venue security with 15 guards, 3 skill levels. Needs guaranteed coverage per time window with appropriate skill mix. |
| **Success Metric** | 100% coverage rate, skill match score > 0.8, no unqualified assignments |

### 4. Anna — Viewer / Business Owner

| Field | Detail |
|-------|--------|
| **Role** | Business owner / executive with oversight role |
| **Goal** | Visibility into schedules and proof of compliance |
| **Pain Points** | Lack of auditability, no historical record, unable to verify decisions |
| **Scenario** | Reviews published schedules monthly, needs exportable reports for compliance audits. |
| **Success Metric** | Full audit trail, exportable reports, read-only access without risk of accidental changes |

## Use Cases

### UC1 — Multi-Day Festival with Overnight Shifts
- **Context**: 3-day outdoor music festival, 60 workers, 10 roles
- **Complexity**: Overnight shifts crossing day boundaries, variable staffing by day/time, temporary workers with limited availability
- **SheetBoss Value**: Automatic overnight handling, constraint enforcement, multi-generation exploration for best solution

### UC2 — Weekly Peak Season Scheduling
- **Context**: Hotel chain during summer, 40 staff, weekly schedule rotation
- **Complexity**: Weekend balance, night shift limits, minimum rest between shifts, part-time workers with hour minimums
- **SheetBoss Value**: Recurring pattern support, fairness optimization, labor law constraint automation

### UC3 — What-If Weight Comparison
- **Context**: Manager wants to compare "maximize fairness" vs "maximize skill match"
- **Complexity**: Same input data, different soft weight configurations
- **SheetBoss Value**: Preset system, multi-generation comparison, side-by-side metrics

### UC4 — Conflict Resolution After Availability Changes
- **Context**: Worker calls in sick 2 days before event, schedule already published
- **Complexity**: Need to regenerate with updated availability without starting from scratch
- **SheetBoss Value**: Draft system preserves configuration, regeneration with single change, published schedule replacement

## User Research Status

> **Not yet conducted.** Needed:
> - [ ] User interviews (5-10 target users)
> - [ ] Usability testing on Builder wizard
> - [ ] Feedback collection mechanism in-app
> - [ ] Beta program structure
> - [ ] NPS survey setup
