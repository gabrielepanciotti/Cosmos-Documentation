---
tags: [engineering, solver, scheduling, cp-sat, constraints]
created: 2026-04-25
sources: ""
---

# 05 — Scheduler Engine

Reference code: `backend/app/solver/engine.py` + `backend/app/services/scheduler_service.py`

Current model version: `v0.phase3.penalties-tunable`

---

## 1. Pipeline (solve flow)

1. Read payload (event, workers, availabilities, requirements, hardConstraints, hardConstraintValues, softWeights)
2. Normalize soft weights from [0..100] to [0..1]
3. Fix random seed (determinism)
4. Generate IDs for worker/requirement if missing
5. Index availability by worker
6. Sort requirements by day + start time + priority
7. For each requirement (with `assignment_progress` tracking 0.0→1.0):
   - Filter candidates by role (`_get_eligible_workers`)
   - Rank candidates (`_rank_workers_for_requirement`) with `assignment_progress`
   - For `requiredWorkers > 1`: re-rank slot-by-slot dynamically (considers assigned peers)
   - Validate hard constraints (`_can_assign`)
   - Create assignment if valid
   - Partial-fill for requirements longer than worker capacity
8. Repair pass (best-effort): try to cover remaining requirements with residual capacity
9. Build final output (`_build_result`): score/coverage, hard report, soft report

### 1.1 Multi-generation (scheduler_service.py)

The `SchedulerService` orchestrates multiple solver executions:
1. Strict mode: up to 300 seeds, deduplication by signature
2. Best-effort fallback if strict yields insufficient results
3. Post-generation filter: penalize candidates with `min_weekly_hours` violations
4. Rank by score, return top 100 (configurable via `MAX_GENERATION_RETURN`)

---

## 2. Scoring Formula

```
score = base + Σ(weight_i × feature_i) + affinity_bonus + min_hours_boost - Σ(penalty_j × risk_j)
```

Where:
- `base = 1.0`
- `weight_i` = normalized weights from `softWeights`
- `feature_i` = feature values in [0..1]
- `affinity_bonus = 0.3 × f_affinity` (fixed, not user-configurable)
- `min_hours_boost` = progressive boost for `min_weekly_hours` (see section 2.1)
- `penalty_j` = normalized penalty weights
- `risk_j` = risk terms in [0..1]

### 2.1 Progressive min_weekly_hours boost

```
assignment_progress = processed_idx / total_requirements  (0.0 → 1.0)
min_hours_floor = 0.15 + 0.45 × assignment_progress       (0.15 → 0.60)
effective_weight = max(user_weight, min_hours_floor)
```

Effect: at schedule start, other factors dominate. At schedule end, min_hours becomes the dominant factor. Repair pass uses progress=1.0 (maximum priority).

---

## 3. Hard Constraints (10 checks in `_can_assign`)

### 3.1 NO_OVERLAP
Blocks overlapping shifts on the same worker. Overlap: `req_start < shift_end AND shift_start < req_end`

### 3.2 RESPECT_AVAILABILITY
If enabled: overlap with `unavailable` window → block.

### 3.3 MIN_REST_HOURS
Bidirectional gap check: both before and after existing shifts. Worker override → global `hardConstraintValues.minRestHours` → default 11h.

### 3.4 MAX_DAILY_HOURS
Sum of daily hours + requirement duration. Worker override → global value → default 8h.

### 3.5 MAX_WEEKLY_HOURS
**Implementation: total event hours + rolling 7-day window.**
1. Calculate event duration: `event_days = (endDate - startDate).days + 1`
2. Calculate weeks: `num_weeks = max(1, round(event_days / 7))`
3. Total limit: `max_total = max_weekly × num_weeks`
4. Check 1 — Total: if `total > max_total` → block
5. Check 2 — Rolling window (multi-week events only): any 7-day window exceeds `max_weekly` → block

Does NOT use ISO weeks — rolling window prevents hour-spreading across ISO week boundaries.

### 3.6 MAX_SHIFTS_PER_DAY
Count shifts on same day. `count + 1 > limit` → block. Limit = min(worker_specific, global).

### 3.7 NIGHT_SHIFT_RESTRICTION
Night shift = start ≥ 22:00 OR end ≤ 06:00 OR overnight. `canWorkNights=false` → block. `maxConsecutiveNights` exceeded → block.

### 3.8 WEEKEND_RESTRICTION
Weekend = `weekday ≥ 5`. `canWorkWeekends=false` → block.

### 3.9 MAX_CONSECUTIVE_DAYS
Default 6. Blocks if adding assignment would exceed limit.

### 3.10 MAX_CONSECUTIVE_NIGHTS
Default 3. Same logic as consecutive days but for night shifts.

### Constraint limit resolution
Priority: worker field (camelCase) → worker field (snake_case) → `hardConstraintValues[key]` → default.

---

## 4. Soft Features (11 features)

| Feature | Weight Key | Default | Description |
|---------|-----------|---------|-------------|
| f_fairness | fairnessWeight | 30 | Hours distribution equity (ratio to maxWeeklyHours) |
| f_skill_match | skillMatchWeight | 25 | Role competency (1-5 scale, normalized /5) |
| f_preference | preferenceWeight | 20 | Overlap with preferred availability windows |
| f_pairing | pairingWeight | 15 | Preferred/avoided coworker matching |
| f_continuity | continuityWeight | 10 | Adjacent shift bonus (gap 0-4h) |
| f_availability_quality | availabilityQualityWeight | 10 | Continuous preferred/unavailable ratio |
| f_weekend_balance | weekendBalanceWeight | 5 | Weekend shift distribution equity |
| f_night_distribution | consecutiveNightsWeight | 5 | Night shift distribution equity |
| f_min_weekly_hours_gap | minWeeklyHoursWeight | 0 | Priority for workers below minimum hours |
| f_role_rotation | roleRotationWeight | 50 | Specialist (<50) vs generalist (≥50) rotation |
| f_affinity | (fixed 0.3) | — | Same worker for consecutive same-day slots |

### Key feature details

**f_fairness**: `1 - (assigned_hours / maxWeeklyHours)`. Workers near their limit score low.

**f_skill_match**: roleSkills match → `skillLevel/5`. Role-only match → 0.6. No match → 0.0. No roleSkills → eligible for any role (universal worker).

**f_preference**: No windows → 0.5. Unavailable overlap → 0.0. Preferred overlap → 1.0.

**f_min_weekly_hours_gap**: On-call workers (no minWeeklyHours) → 0.0 (backup only). Above minimum → 0.5. Below minimum → 0.5 + 0.5 × (gap/minWeeklyHours).

**f_role_rotation**: Configurable via `rotationFrequency` (high/medium/low → lookback 1/7/30 days). Specialist mode rewards same-role repetition, generalist mode rewards variety.

---

## 5. Penalty Terms

| Penalty | Weight Key | Default | Description |
|---------|-----------|---------|-------------|
| p_overtime_risk | overtimeRiskWeight | 0 | Penalizes workers approaching hour limits |
| p_rest_risk | restRiskWeight | 0 | Penalizes insufficient rest gaps |

**p_overtime_risk**: Rolling 7-day window. Risk curve between `overtimeRiskStartRatio` (0.8) and `overtimeRiskFullRatio` (1.0). Returns max of daily and weekly risk.

**p_rest_risk**: Linear risk when gap < minRestHours, shaped by `restRiskCurvePower`.

---

## 6. Hard Report (post-generation validation)

Checks: NO_OVERLAP, MAX_DAILY_HOURS, MAX_WEEKLY_HOURS, MIN_WEEKLY_HOURS, MAX_SHIFTS_PER_DAY, NIGHT_RESTRICTION, WEEKEND_RESTRICTION, GLOBAL_MIN_REST, MIN_SHIFT_DURATION, RESPECT_AVAILABILITY, MAX_CONSECUTIVE_DAYS, MIN_REST_DAYS, GLOBAL_MAX_SHIFTS_PER_DAY.

Each check returns: `{ code, label, pass, details }`. `hardReport.allPassed = true` only if all pass.

---

## 7. Determinism

Guaranteed by: `random.seed(seed)`, deterministic requirement sorting, stable tie-break `(-score, str(worker_id))`. Same input + seed → identical output.

---

## 8. Testing

Test files in `backend/tests/`:
- `test_solver_determinism.py` — same seed → same output
- `test_hard_constraints.py` — all constraint checks
- `test_soft_preference.py`, `test_soft_continuity.py`, `test_soft_pairing.py`
- `test_soft_distribution_quality.py`, `test_soft_penalties.py`

Run: `cd backend && .venv/Scripts/activate && pytest tests/ -v`
