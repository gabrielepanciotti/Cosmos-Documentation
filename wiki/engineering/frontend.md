---
tags: [engineering, frontend, react, ui]
created: 2026-04-25
sources: ""
---

# 06 — Frontend

**Stack**: React 18 + Vite 5 + Tailwind CSS + Lucide icons
**i18n**: EN/IT via `translations.js`
**State**: useState + localStorage auto-save (debounced)
**Port**: 3010 (dev) / 9010 (prod)

---

## Pages

### Login (`Login.jsx`)
Standard JWT login form. Stores token in localStorage. Redirects to /builder.

### Builder (`Builder.jsx` ~1700 lines)
7-section wizard for scheduling configuration:

| Section | Content | Key State |
|---------|---------|-----------|
| A — Configuration | Activity selector, configuration preset, global params | selectedActivity, selectedConfiguration |
| B — Roles | Role CRUD for the activity | activityRoles, selectedRoleIds |
| C — Workers | Worker selection from activity pool, per-worker overrides | activityWorkers, selectedWorkerIds |
| D — Availability | Worker availability patterns (weekly/specific/range) | availabilityPatterns |
| E — Requirements | Shift requirement patterns grouped by role | requirementPatterns |
| F — Hard Constraints | 10 toggles + global numeric values | hardConstraints, hardConstraintValues |
| G — Soft Weights | Sliders 0-100 + penalty terms + weight presets | softWeights |

**Draft system**: Auto-save to localStorage. Manual save/load via API (`/drafts`). Draft stores form_data as JSON including references (configuration_id, preset_id, selected IDs).

**Generation flow**: Builder → `checkCapacityAndGenerate()` → capacity warning (if needed) → `POST /mvp/generate` → redirect to Results.

### Results (`Results.jsx`, `ResultsList.jsx`, `ResultDetail.jsx`, `CombinationDetail.jsx`)
- **ResultsList**: Grid of generation results with stats
- **ResultDetail**: Single generation with combination list, metrics
- **CombinationDetail**: Detailed view with by_worker/by_day tables, hard report checklist, soft metrics, PDF export

**Export**: Client-side PDF via jspdf. Server-side CSV via `/results/:id/export.csv`.

---

## Key Components

| Component | Location | Purpose |
|-----------|----------|---------|
| RequirementPatternForm | `components/RequirementPatternForm.jsx` | Pattern form (daily, specific_days, weekends_only, custom) |
| WeightPresetSelector | `components/WeightPresetSelector.jsx` | Soft weight preset dropdown |
| Builder sections | `components/builder/` | ActivitySection, WorkersSection, AvailabilitySection, RequirementsSection, SoftWeights, EditWorkerModal, DraftModal |

---

## Routing

```
/login          → Login.jsx
/builder        → Builder.jsx
/results        → Results.jsx (legacy redirect)
/results/list   → ResultsList.jsx
/results/:id    → ResultDetail.jsx
/combinations/:id → CombinationDetail.jsx
/profile        → Profile.jsx
/activities/:id → ActivityDetail.jsx
/subscription   → Subscription.jsx
```

---

## Known Technical Debt

- **Builder.jsx** is monolithic (~1700 lines) — refactoring to smaller components is planned
- **Results.jsx** similarly large (~1300 lines) — refactoring planned
- **TopBar** is currently inline in each page — unified `TopBar.jsx` component planned
- No frontend tests yet (Vitest/React Testing Library planned)
