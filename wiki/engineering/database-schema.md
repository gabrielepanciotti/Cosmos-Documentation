---
tags: [engineering, database, schema, postgres, alembic]
created: 2026-04-25
updated: 2026-05-03
sources: ""
---

# Database Schema

**Engine**: PostgreSQL 16
**ORM**: SQLAlchemy 2.0 sync
**Migrazioni**: Alembic, 46 versioni (head `z1a2b3c4d5e6`)
**Modelli totali**: 40 (post DB audit cleanup)

Tutte le tabelle: UUID PK, `created_at`/`updated_at`, multi-tenancy via `tenant_id`. Tutte le colonne `DateTime` usano `DateTime(timezone=True)` (TIMESTAMPTZ).

> [!info] Source of truth tecnico: `backend/app/models.py`. Questa pagina è la vista editoriale del modello dati — nomi colonne, tipi e dettagli di runtime vivono nel codice e in `.claude/docs/database.md` del repo.

---

## Aree del modello

### Multi-tenancy core
- **tenants** — entità radice. Subscription stato/scadenza/billing cycle/auto-renew/cancellazione, payment status e metodo, plan attivo, hosting region.
- **users** — utenti autenticati. `tenant_id` opzionale solo per superadmin. Ruolo globale (`admin`/`manager`/`viewer`/`worker`), `worker_id` FK opzionale per linkare account a un Worker, `onboarding_completed`, `password_changed_at` (token-revocation), `last_login_at`.
- **user_activities** — scope per attività singola. Permette di restringere o ridefinire il ruolo per un'attività specifica (manager/viewer). Assenza di righe = scope tenant-wide del ruolo globale.

### Anagrafiche operative
- **roles** — ruoli lavorativi per tenant.
- **workers** — unità schedulabili con tutti i constraint (max daily/weekly hours, min rest, max consecutive, max shifts/day, can_work_nights, can_work_weekends, priority weight).
- **worker_role_skills** — competenza worker per ruolo (livello 1-5).
- **availabilities** — finestre disponibilità lavoratori (preferred / unavailable).

### Activity architecture
- **activities** — entità business (negozio, reparto). Container per workers, ruoli, configurazioni e generazioni.
- **activity_configurations** — configurazioni di scheduling per attività (orari, giorni chiusura, vincoli globali, regole turno).
- **activity_workers**, **activity_roles** — link many-to-many con constraint di unicità.

### Profili contrattuali e compliance
- **contract_profiles** — profili CCNL con limiti normativi (max daily/weekly, min rest, max consecutive). Engine CCNL applica override prima della generazione.
- **worker_certifications** — certificazioni lavoratori con scadenze (HACCP, BLS, antincendio, ecc.).

### Draft e Result
- **draft_schedules** — bozze del Builder. Form data come JSONB (form completo serializzato), `availability_preset_id` FK al preset usato, `is_temporary` + `expires_at` per draft volatili.
- **draft_availabilities**, **draft_requirement_patterns** — disponibilità e fabbisogni specifici della bozza.
- **availability_presets**, **soft_weight_presets**, **constraint_presets** — preset riutilizzabili (sistema + utente).
- **results** — risultato generazione. `config_snapshot` JSONB della configurazione usata, runtime, seed.
- **combinations** — singola variante di soluzione (rank, objective score, coverage, fairness, total hours, total violations).
- **combination_assignments** — assegnazioni puntuali (worker, role, start, end).

### Self-service signup, onboarding e attivazione
- **pending_signups** — richieste di registrazione self-service in attesa di conferma email. Status: pending / confirmed / expired.
- **account_activation_tokens** — token sha256-hashed per attivazione account worker invitato (TTL 72h, single-use).
- **email_log** — audit di ogni email inviata (provider, destinatario, oggetto, status, timestamp). Mai contenuto del body per privacy.

### Schedule pubblicati e workflow turni
- **published_schedules** — turni pubblicati ai lavoratori (snapshot da una combination).
- **recurring_schedules**, **recurring_periods**, **recurring_overrides** — schedule ricorrenti weekly/biweekly/monthly/annual con override per singolo periodo.
- **shift_swap_requests**, **shift_bidding_offers**, **shift_bidding_applications** — peer-to-peer swap e shift bidding.
- **attendance_entries** — timbrature GPS lavoratori vs turni pianificati.
- **availability_requests** — richieste cambio disponibilità da viewer/worker.

### AI chat e notifiche
- **ai_chat_conversations**, **ai_chat_messages** — storico conversazioni con assistente Claude API, scoped per tenant + utente.
- **notifications** — notifiche in-app polling.
- **rate_limit_buckets** — token bucket per rate limiting endpoint critici.

### Finance e operations
- **finance_categories**, **labor_cost_entries** — categorie finanziarie e voci di costo del lavoro per periodo.
- **revenue_entries** — dati revenue (importazione manuale o POS webhook).
- **logbook_entries** — logbook digitale manager con campi qualitativi.
- **pos_integrations** — configurazioni integrazione POS (stub, webhook ricezione).

### Audit e governance
- **audit_log** — tracking azioni sensibili (login, change password, generazione schedule, publish, impersonation, cambio piano, ecc.). Una sola fonte di verità per audit cross-dominio.

---

## Decisioni di schema rilevanti

| Decisione | Motivazione |
|---|---|
| **TIMESTAMPTZ ovunque** | Allineamento timezone: il client manda timezone-aware, il server salva timezone-aware. Helper `utcnow()` rimpiazza `datetime.utcnow` deprecato. |
| **UUID PK su tutte le tabelle** | Nessuna collisione cross-tenant, sicurezza by default, integrazione con sistemi esterni. |
| **JSONB per dati semi-strutturati** | `draft_schedules.form_data`, `results.config_snapshot`, `activity_configurations.closed_days` — flessibilità senza migrazioni continue. |
| **`tenant_id` denormalizzato sulle tabelle pivot** (es. user_activities) | Permette filtri cross-tenant veloci con un solo indice. |
| **Soft delete (`deleted_at`)** sulle entità principali | Evita perdita storica accidentale, supporta undo. |
| **CASCADE su FK figlio** (DraftAvailability → Draft, CombinationAssignment → Combination) | Deletion atomica delle gerarchie temporanee. |
| **CheckConstraint su ruoli e periodi** | Vincoli enforced lato DB (es. `user_activities.role IN ('manager','viewer')`). |
| **Helper `create_tenant_with_admin` condiviso** | Invarianti `billing_cycle/auto_renew/payment_status` enforced una volta — vedi [[engineering/architecture]]. |

---

## DB audit cleanup (2026-04, baseline corrente)

Pulizia significativa eseguita prima di chiudere MVP1:

- **6 modelli legacy rimossi**: `Schedule`, `ScheduleVersion`, `ShiftRequirement`, `ShiftAssignment`, `ConstraintSnapshot`, `Availability` (vecchia versione, non quella per worker). Tutti inutilizzati dopo l'introduzione dell'activity-based architecture.
- **Standardizzazione TIMESTAMPTZ** su tutte le colonne `DateTime`.
- **Worker hour columns** convertite da `Integer` a `Float` per supportare valori frazionari (es. 7.5h).
- **Aggiunto `updated_at`** a 6 tabelle che ne erano sprovviste (DraftAvailability, DraftRequirementPattern, Combination, CombinationAssignment, Notification, EmailLog).
- **Aggiunto `ondelete=CASCADE`** sulle FK delle gerarchie temporanee.
- **Rinominati CheckConstraint** con prefisso coerente (`ck_<table>_<purpose>`).
- **Stato finale**: 40 modelli (era ~46 prima), tutti i test passano.

---

## Migrazioni Alembic

46 versioni totali. Coppie di migrazioni storiche duplicate (#9 e #11) sono note bug legacy — **non toccare** per non rompere lo storico applicato sui DB di produzione.

Le ultime migrazioni significative coprono:

| Tema | Versioni recenti |
|---|---|
| User onboarding (`onboarding_completed`) | `bb1c2d3e4f5g_add_onboarding_completed_to_users` |
| Account activation token | `<sha>_add_account_activation_token` |
| Email log | `<sha>_add_email_log` |
| Subscription billing cycle + cancelled_at | `<sha>_add_subscription_billing_fields` |
| Last login tracking | `w1a2b3c4d5e6_add_last_login_at_to_users` |
| DB audit cleanup | `b4c5d6e7f8a9_db_audit_cleanup` (drop legacy + TIMESTAMPTZ + CASCADE) |
| Pending signup self-service | `<sha>_add_pending_signups` |

> [!note] Source of truth dei file migrazione: `backend/migrations/versions/` nel repo. Quando si crea una migrazione nuova, generare con `alembic revision --autogenerate -m "..."` e validare lo SQL prima di committare.

---

## Pagine collegate

- [[engineering/architecture]]
- [[engineering/api-reference]]
- [[engineering/auth-and-security]]
- [[engineering/scheduler-engine]]
