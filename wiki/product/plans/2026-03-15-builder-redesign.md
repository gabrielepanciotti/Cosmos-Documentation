---
tags: [product, plans, builder, redesign]
created: 2026-03-15
sources: ""
---

# Builder Redesign Implementation Plan

**Goal**: Unify Builder sections with [dropdown][+][pencil] preset selectors, improve timeline navigation, add KPI badges, and implement default drafts per activity.

**Architecture**: Shared `PresetSelectorRow` component used by 4 sections (Config, Requirements, Weights, Availability). Backend: new AvailabilityPreset model + CRUD. Draft model gets `is_default` column. Timeline gets date-aware navigation.

---

## Tasks

### Chunk 1: Shared Component + Backend (parallel)

**Task 1: PresetSelectorRow shared component** (frontend, independent)
- Create `frontend/src/components/builder/PresetSelectorRow.jsx`
- Reusable `[dropdown presets] [+ new] [pencil edit] [save/cancel toolbar]`
- Props: presets, selectedId, loading, editMode, onSelect, onStartCreate, onStartEdit, onSave, onSaveAsNew, onCancel, onUseForSession, onDelete, t

**Task 2: AvailabilityPreset backend** (backend, independent)
- Add AvailabilityPreset model to models.py (mirror RequirementPreset)
- Generate Alembic migration
- Add 4 CRUD endpoints to profile.py (`/availability-presets`)

**Task 3: Default draft backend** (backend, independent)
- Add `is_default` column to DraftSchedule
- Add `PUT /drafts/<id>/set-default` endpoint
- Support `?default=true&activity_id=<id>` query on GET /drafts

### Chunk 2: Frontend Section Redesigns (parallel after Task 1)

**Task 4**: Requirements section — PresetSelectorRow header + KPI hours badge
**Task 5**: Weights section — PresetSelectorRow header (replaces WeightPresetSelector)
**Task 6**: Availability section — PresetSelectorRow integration (depends on Task 2)
**Task 7**: Configuration section — PresetSelectorRow header
**Task 8**: Workers section — KPI hours badge (independent)

### Chunk 3: Timeline + Default Draft

**Task 9**: Timeline — click day → daily view, day navigation arrows, multi-week scroll (independent)
**Task 10**: Default draft — auto-load on activity change, star icon in DraftModal (depends on Task 3)

## Dependencies
```
Task 1 ←── Tasks 4, 5, 6, 7
Task 2 ←── Task 6
Task 3 ←── Task 10
Tasks 8, 9 — independent
```
