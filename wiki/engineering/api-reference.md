---
tags: [engineering, api, endpoints, contracts]
created: 2026-04-25
updated: 2026-05-03
sources: ""
---

# API Reference

**Base URL**: `http://localhost:8010/api/v1` (dev) — produzione dietro Caddy.
**Auth**: JWT Bearer in header `Authorization: Bearer <token>` (canonico). Cookie httpOnly come fallback transitorio.

> [!info] Source of truth dei contratti: codice (router FastAPI + schemi Pydantic in `backend/app_api/`) e `.claude/docs/api.md` del repo. Questa pagina è la **vista editoriale per dominio** — descrive cosa fa ogni area API, non i contratti riga per riga.

---

## Auth e identità

Login, logout, gestione sessione, reset password, profilo utente.

- `POST /auth/login` — autenticazione, ritorna access + refresh token.
- `POST /auth/refresh` — rotation del refresh token.
- `POST /auth/logout` — invalidazione lato server.
- `GET /auth/me` — dati utente corrente.
- `POST /auth/change-password` — cambio password con validazione robustezza.
- `PUT /auth/profile` — aggiornamento `first_name`, `last_name`.

**Account activation flow** (worker invitati):
- `POST /auth/activate/verify?token=...` — pre-validazione token (no consumo).
- `POST /auth/activate` — consume token + set password + attiva account.

**User management** (admin only):
- `POST /auth/users` — crea utente nel tenant.
- `POST /auth/users/{id}/reset-password` — genera password temporanea 12 char (mostrata una sola volta).
- `DELETE /auth/users/{id}` — hard delete (con guard self e ultimo admin).
- `GET /auth/users/{id}/audit` — timeline azioni utente da `audit_log`.
- `GET /auth/workers/unlinked` — worker senza account User collegato.

## Self-service signup

Registrazione tenant nuovi senza intervento manuale.

- `POST /signup` — crea PendingSignup, invia email di conferma.
- `POST /signup/confirm?token=...` — conferma email, crea Tenant + admin User via helper condiviso, invia welcome email, restituisce JWT.
- `POST /signup/resend` — re-invia email di conferma (rate-limited).

Trial signup: 7 giorni (env-tunable `SIGNUP_TRIAL_DAYS`). Trial admin-created: 30 giorni.

## Onboarding wizard (tenant admin)

Reachable solo da `role='admin'` con `tenant_id != NULL`. Finché `POST /onboarding/complete` non è invocato, ogni endpoint tenant-scoped ritorna `403 ONBOARDING_REQUIRED` (eccezioni: auth, admin, onboarding, subscription, health).

- `GET /onboarding/state` — stato wizard (current_step, has_profile, activity_id).
- `POST /onboarding/profile` — Step A (first_name, last_name).
- `POST /onboarding/activity` — Step B (nome, descrizione, timezone).
- `POST /onboarding/complete` — finalizzazione (idempotente).

Step C (ruoli) e D (lavoratori) riusano gli endpoint di `/profile/activities/{id}/...` esistenti. Skippabili.

## Subscription self-service (cliente)

Gestione abbonamento dal punto di vista del tenant corrente. `tenant_id` derivato dal JWT, mai dal client. Accessibile anche con `subscription_status='expired'`.

- `GET /subscription` — stato + limiti + usage + catalogo piani.
- `PUT /subscription` — cambia plan o billing cycle (admin/manager). Downgrade guard ritorna `409 DOWNGRADE_BLOCKED` con dettaglio violazioni.
- `POST /subscription/cancel` — disattiva auto-renew, accesso fino a expiry.
- `POST /subscription/reactivate` — riattiva auto-renew.

## Admin (superadmin)

- `POST /admin/tenants` — crea nuovo tenant + admin user (passa per helper condiviso). Welcome email best-effort.
- `GET /admin/tenants` — lista tenant con stato.
- `PUT /admin/tenants/{id}` — attiva/disattiva tenant.
- `POST /admin/tenants/{id}/impersonate` — impersonation con cookie set inline (audit log).
- `GET /admin/pending-signups` — lista signup self-service in attesa.
- `POST /admin/pending-signups/{id}/resend` — re-invio manuale email.

## Profile, attività, lavoratori

Endpoint per gestione anagrafica:

- `GET/POST/PUT/DELETE /profile/activities/...` — CRUD attività + sotto-risorse (workers, roles, configurations, drafts).
- `POST /profile/activities/{aid}/workers/{wid}/invite-user` — crea User inattivo linkato al worker, genera token attivazione, invia email.

## Scheduling

Cuore del prodotto.

- `POST /mvp/generate` — generazione schedule. Payload completo (workers, roles, requirements, availability, constraints, weights, preset references). Risposta: top N generazioni con metriche, hard report, soft report, tabelle by_worker/by_day. Vedi [[engineering/scheduler-engine]].
- `GET/POST/PUT/DELETE /drafts` — CRUD bozze. Payload include `form_data` JSON completo del Builder.
- `GET /results` — lista risultati per attività.
- `GET /results/{id}` — dettaglio con combinazioni.
- `GET /results/{id}/combinations` — lista combinazioni con metriche.
- `GET /results/{id}/export.csv` — export CSV server-side.
- `GET /combinations/{id}` — dettaglio assegnazioni.

## Schedule pubblicati e workflow turni

- `POST /published-schedules` — pubblica una combination ai lavoratori (snapshot).
- `GET /published-schedules` — lista turni pubblicati.
- `GET/POST /worker-portal/...` — portale lavoratore (vista turni propri).
- `GET/POST /availability-requests/...` — richieste disponibilità da viewer/worker, approvazione manager.
- `GET/POST /swap-requests/...` — peer-to-peer swap con workflow approvazione.
- `GET/POST /bidding/...` — shift bidding (turni aperti + candidatura + approvazione).
- `GET/POST /attendance/...` — timbratura GPS, report presenze vs pianificato.

## Schedule ricorrenti

- `GET/POST/PUT/DELETE /recurring/...` — CRUD ricorrenze (weekly/biweekly/monthly/annual), gestione periodi e override per singolo periodo. Estensione automatica `extendNextYear()` per scadenze.

## Compliance contrattuale (CCNL)

- `GET/POST/PUT /contract-profiles/...` — CRUD profili CCNL con limiti normativi + seed profili standard (CCNL Commercio, Ristorazione, ecc.).
- `GET/POST /ccnl/...` — lookup CCNL ufficiali, validatore conformità payload.

## Preset di configurazione

- `GET/POST/PUT/DELETE /weight-presets` — preset pesi soft (sistema + utente). 403 su modifica/delete preset di sistema.
- `GET/POST/PUT/DELETE /constraint-presets` — preset hard constraint.

## Finance e operations

- `GET/POST /finance/...` — labor cost dashboard, voci di costo, revenue, logbook.
- `POST /pos/webhook` — ricezione dati POS via webhook (autenticazione API key, non JWT).

## AI chat

- `POST /ai-chat/messages` — invio messaggio all'assistente Claude API. Tenant isolation, rate-limited (10 req/min/utente), error masking. Context-aware su schedule aperti.
- `GET /ai-chat/conversations` — lista conversazioni utente.

## Notifiche

- `GET/POST /notifications/...` — gestione notifiche email outbound (tracking, retry).
- `GET/POST /in-app-notifications/...` — notifiche in-app polling.

## Utility e introspezione

- `GET /health` — health check pubblico.
- `GET /schema-introspection/...` — introspezione schema DB (admin/dev only).

---

## Convenzioni trasversali

- **Errori standard**: codici HTTP semantici, body `{"error": "<CODE>", "detail": "<msg>", "context": {...}}`. Codici tipici: `ONBOARDING_REQUIRED` (403), `DOWNGRADE_BLOCKED` (409), `WEAK_PASSWORD` (400), `TOKEN_EXPIRED` / `TOKEN_ALREADY_USED` (410), `EMAIL_ALREADY_EXISTS` (409).
- **Paginazione**: query params `limit` (default 50) + `offset` o `cursor`.
- **Tenant isolation**: nessun endpoint accetta `tenant_id` dal client — sempre derivato dal JWT.
- **Rate limiting**: applicato agli endpoint critici (signup, login, ai-chat, password reset).
- **Audit log**: ogni azione sensibile (login, password change, generazione, publish, cancel subscription, impersonation) viene loggata in `audit_log`.

## Pagine collegate

- [[engineering/architecture]]
- [[engineering/auth-and-security]]
- [[engineering/scheduler-engine]]
- [[engineering/database-schema]]
