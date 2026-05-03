---
tags: [engineering, architecture, stack, patterns]
created: 2026-04-25
updated: 2026-05-03
sources: ""
---

# Architecture

## Overview

SaaS multi-tenant per scheduling turni. L'utente configura attività, lavoratori, ruoli, vincoli e fabbisogni tramite un wizard (Builder); un solver greedy deterministico genera soluzioni ottimizzate; i risultati vengono visualizzati e esportati.

## Stack

| Strato | Tecnologia | Note |
|---|---|---|
| Backend | **FastAPI (async-capable)** root + Flask montato come WSGI stub transitorio | Migrazione strangler fig completata: 25/25 blueprint migrati. Test 134/134 passed. |
| ORM e DB | SQLAlchemy 2.0 sync, PostgreSQL 16 | Handler FastAPI sync girano in threadpool — zero rewrite delle query. Async/asyncpg rimandato (workload CPU-bound). |
| Auth | JWT Bearer in header `Authorization`, cookie httpOnly come fallback transitorio | Frontend invia entrambi; cookie path verrà rimosso post-validazione produzione. |
| Solver | Greedy deterministico puro Python | Niente OR-Tools — esplorazione multi-seed (fino a 300), top 100. |
| Frontend | React 18 + Vite + Tailwind | Multi-tema, i18n EN/IT. |
| Email | Provider switchable via env `EMAIL_PROVIDER` | `msgraph` (Microsoft Graph) \| `gcloud` (Gmail API + Service Account) \| `none` (mock). |
| Container | Docker Compose | Dev: solo DB su Docker; backend e frontend locali. Prod: tutto su Docker. |

## Migrazione Flask → FastAPI

Approccio strangler fig completato. Decisioni chiave:

- **Root ASGI**: `backend/app_api/__init__.py::create_app()` costruisce una `FastAPI`, registra i router migrati, poi monta l'intera Flask app via `a2wsgi.WSGIMiddleware` su `/`. Starlette matcha in ordine di registrazione: i router FastAPI vanno inclusi **prima** del mount Flask (catch-all).
- **DB sync mantenuto**: SQLAlchemy `Session` + `sessionmaker` sullo stesso engine Flask-SQLAlchemy. Decisione presa per evitare riscrittura di ~10k LOC di query con guadagno marginale su workload CPU-bound (il collo di bottiglia è il solver, non il DB).
- **Auth in transizione**: `auth.py` è stato uno degli ultimi moduli migrati per via dei tre middleware `before_request` legacy (token-revocation tramite `password_changed_at`, tenant-disabled + subscription-expired, CSRF double-submit). Configurazione `JWT_TOKEN_LOCATION=['headers','cookies']` permette al frontend di passare al Bearer senza rompere blueprint non ancora migrati.
- **Entrypoint**:
  - Dev: `uvicorn asgi:app --host 0.0.0.0 --port 8010 --reload`
  - Prod: `gunicorn --worker-class uvicorn.workers.UvicornWorker --config gunicorn.conf.py asgi:app`
  - `wsgi.py` ancora presente per rollback rapido (non più raggiungibile via dev/prod).

> [!note] Stato finale: 25/25 blueprint migrati. Il test `tests/test_asgi_mount.py` è il guardiano dell'architettura — verifica che FastAPI vinca sul mount Flask, che le rotte non migrate restino raggiungibili, che `openapi.json` non riveli rotte Flask. La rimozione completa di Flask e `wsgi.py` è in fase di cleanup (issue dedicato in backlog).

## Domini API esposti

Lista non esaustiva dei router FastAPI in `backend/app_api/routers/`:
- **auth, signup, onboarding** — autenticazione, registrazione self-service, onboarding wizard
- **admin** — gestione tenant e impersonation per superadmin
- **subscription** — gestione self-service abbonamento corrente
- **profile** — gestione attività, lavoratori, ruoli, configurazioni
- **mvp, drafts, results** — generazione, bozze e risultati schedule
- **availabilities, availability_requests** — disponibilità lavoratori
- **constraint_presets, weight_presets, contract_profiles, ccnl** — preset di configurazione e compliance contrattuale
- **published_schedules, recurring** — turni pubblicati e schedule ricorrenti
- **bidding, swap_requests, attendance, worker_portal** — self-service lato lavoratore
- **finance** — labor cost, revenue, logbook
- **notifications, in_app_notifications** — notifiche email e in-app
- **ai_chat** — assistente conversazionale Claude API
- **schema_introspection, health** — utility e health check

Vista editoriale: vedi [[engineering/api-reference]].

## Flusso dati principale

```
Login (JWT Bearer + cookie httpOnly transitorio)
    |
    v
Builder (wizard 7 sezioni) → configurazione evento, attività, lavoratori, ruoli, disponibilità, fabbisogni, vincoli, pesi
    |
    v
POST /api/v1/mvp/generate → payload completo
    |
    v
SchedulerService → valida payload, esplorazione multi-seed (fino a 300)
    |
    v
SchedulerEngine (per ogni seed):
  1. ordina i fabbisogni per giorno + ora + priorità
  2. filtra candidati per ruolo + disponibilità + flag notte/weekend
  3. ranking candidati (feature vector + penalty → score, dinamico per multi-slot)
  4. valida hard constraint
  5. assegna best worker; partial-fill se necessario
  6. repair pass best-effort
    |
    v
Deduplicazione per signature (worker IDs + ore ±0.01) → top N per objective_score
    |
    v
Persistenza DB (Result + Combination + CombinationAssignment)
    |
    v
Risposta → top N generazioni, tabelle by_worker/by_day, hard report, soft metrics
    |
    v
Pagine Results → visualizzazione, export PDF (client) o CSV (server)
```

## Onboarding tenant + worker activation

Quando un superadmin crea un nuovo tenant o un signup self-service viene confermato:

```
admin/superadmin POST /admin/tenants  (oppure POST /signup/confirm)
    |
    +--> create_tenant_with_admin (helper condiviso in services/signup_service.py)
    |    crea Tenant + admin User (User.onboarding_completed=False)
    |
    +--> EmailService.send_tenant_welcome (best-effort, non blocca)
                |
                v
admin login → JWT include onboarding_completed=False
                |
                v
Frontend route guard → redirect /onboarding
                |
                v
Stepper 4 step (A+B obbligatori, C+D skippabili)
   +-----------+-----------+-----------+-----------+
   |  Profile  |  Activity |   Roles   |  Workers  |
   |   (req)   |    (req)  |   (skip)  |   (skip)  |
   +-----------+-----------+-----------+-----------+
        |          |           |           |
        v          v           v           v
   POST /onboarding/profile (Step A)
   POST /onboarding/activity (Step B)
   /profile/activities/:id/roles  (Step C, riusa endpoint esistente)
   /profile/activities/:id/workers (Step D, riusa endpoint esistente)
   + opzionale invite-user per ogni worker (crea User inattivo + token attivazione)
        |
        v
   POST /onboarding/complete → User.onboarding_completed=True
        |
        v
   Auth dependency rimuove guard 403 ONBOARDING_REQUIRED
```

**Worker invitation**: il flusso `invite-user` crea uno User inattivo linkato al worker (FK `worker_id`), genera un `AccountActivationToken` sha256-hashed (TTL 72h, single-use), e invia email con link `/activate?token=...`. Il worker clicca, imposta la password, l'account passa a `is_active=true`.

**Helper condiviso** `create_tenant_with_admin` in `services/signup_service.py` è l'unica fonte di verità per la creazione `Tenant + admin User`. Usato sia dal path superadmin sia dal path self-service. Discrimina trial 30 giorni (admin-created) vs trial 7 giorni (signup) tramite parametro esplicito `trial_days`.

## Pattern architetturali

| Pattern | Implementazione |
|---|---|
| App factory | `create_app()` in `backend/app_api/__init__.py` (FastAPI) e `backend/app/__init__.py` (Flask stub) |
| Router per dominio | 25+ router FastAPI in `app_api/routers/` |
| Service layer | `SchedulerService`, `SignupService`, `EmailService`, `AccessService` |
| Multi-tenancy | `tenant_id` su ogni record, isolamento a livello query, mai dal payload client |
| UUID PK | Tutte le tabelle |
| Activity-based | Lavoratori, ruoli e configurazioni raggruppati per attività di business |
| Helper condivisi cross-path | `create_tenant_with_admin` (signup + admin), invarianti enforced una volta sola |
| Email provider abstraction | Switch via env, mock fallback automatico |

## Decisioni architetturali

| Decisione | Motivazione |
|---|---|
| FastAPI come root ASGI (Flask come mount transitorio) | Migrazione strangler fig: rotte critiche già async-capable senza big-bang. |
| DB SQLAlchemy sync (no AsyncSession) | Workload CPU-bound (solver) — zero rewrite, FastAPI esegue handler sync in threadpool. |
| JWT Bearer canonico + cookie httpOnly transitorio | Path di migrazione sicuro: frontend supporta entrambi, cookie verrà rimosso dopo validazione prod. |
| Greedy deterministico (no OR-Tools) | MVP veloce, latency prevedibile. OR-Tools CP-SAT come opzione futura per casi grandi (issue dedicato). |
| Helper `create_tenant_with_admin` condiviso | Invarianti su `billing_cycle`, `auto_renew`, `payment_status` mantenute in un solo posto — evita drift fra signup e admin path. |
| Email provider switchable | Indipendenza da vendor lock-in (Microsoft vs Google). Mock provider per dev locale e CI. |
| Multi-generation con seed deterministici | Esplora lo spazio delle soluzioni con varietà; deduplicazione per signature evita duplicati. |

## Pagine collegate

- [[engineering/database-schema]]
- [[engineering/api-reference]]
- [[engineering/scheduler-engine]]
- [[engineering/auth-and-security]]
- [[engineering/frontend]]
- [[engineering/deployment]]
