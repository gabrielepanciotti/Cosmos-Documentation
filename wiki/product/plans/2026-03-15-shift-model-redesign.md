---
tags: [product, plans, shift-model, redesign]
created: 2026-03-15
sources: ""
---

# Shift Model Redesign — Implementation Plan

**Goal**: Decouple worker shifts from role requirements, add maxShiftDuration/minBreakHours params, role-based requirement UI, and specialization/generalist scoring.

**Architecture**: Evolutionary change to existing greedy solver. New params added to DB models + frontend. Solver gets affinity-based consecutive slot grouping and rotation scoring. Frontend gets card-per-role UI with timeline toggle.

---

## Chunks

### Chunk 1: Database Schema
- Add to ActivityConfiguration: `global_max_shift_duration` (default 6), `global_min_break_hours` (default 1)
- Add to Worker: `max_shift_duration`, `min_break_hours` (nullable overrides)
- Add to SoftWeightPreset: `role_rotation_weight` (default 50), `rotation_frequency` (default 'medium')
- Generate + apply Alembic migration
- Update seed script

### Chunk 2: Solver Changes
- **Payload**: Pass `globalMaxShiftDuration`, `globalMinBreakHours`, rotation params
- **Sort**: Requirements sorted by day+time (not by eligible count)
- **Affinity**: Track `last_assignment_by_day`. Consecutive slots prefer same worker (f_affinity = 0.3 fixed)
- **New hard constraints**: `maxShiftDuration` (chain duration check), `minBreakHours` (gap check for non-consecutive same-day shifts)
- **Rotation scoring**: f_role_rotation with configurable lookback (high=1d, medium=7d, low=30d). Specialist (<50) rewards same role, generalist (≥50) rewards variety

### Chunk 3: Frontend — Global Config + Worker Fields
- Add `globalMaxShiftDuration` + `globalMinBreakHours` inputs to ActivitySection
- Add `maxShiftDuration` + `minBreakHours` to EditWorkerModal + WorkerCard

### Chunk 4: Rotation Controls in Soft Weights
- Add roleRotationWeight slider (0-100) to SoftWeights
- Add 3-button frequency selector (High/Medium/Low)

### Chunk 5: Requirements UI Redesign
- Group patterns by role (card-per-role layout with colored badges)
- Timeline view toggle (cards vs horizontal bars)

### Chunk 6: Capacity Warning Update
- Include maxShiftDuration + minBreakHours in effective capacity calculation

## Dependencies
```
Chunk 1 (DB) → Chunk 2 (Solver) → Chunk 6 (Capacity)
Chunk 1 (DB) → Chunk 3 (Frontend) → Chunk 4 (Rotation)
                                   → Chunk 5 (Requirements UI)
```
