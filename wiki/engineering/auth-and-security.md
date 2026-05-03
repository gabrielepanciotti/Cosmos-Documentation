---
tags: [engineering, auth, security, jwt, rbac]
created: 2026-04-25
updated: 2026-05-03
sources: ""
---

# Auth & Security

## Implementazione corrente

| Aspetto | Stato |
|---|---|
| Trasporto token | **JWT Bearer in header `Authorization`** (canonico) + cookie httpOnly come fallback transitorio. Frontend invia entrambi. |
| Libreria | Flask-JWT-Extended (legacy, in piedi finché Flask resta montato) + integrazione FastAPI in `app_api/core/jwt.py` |
| Hashing password | bcrypt via werkzeug |
| Token lifetime | Access 1h (configurabile), refresh con rotation |
| **Refresh token rotation** | Attiva — ogni `POST /auth/refresh` genera coppia nuova |
| **Token revocation** | Tramite `User.password_changed_at` — token emessi prima del cambio password vengono rifiutati |
| **Rate limiting** | Attivo su login, signup, password reset, ai-chat |
| **CSRF protection** | Double-submit cookie pattern (header `X-CSRF-Token`) per i path che usano cookie |
| **Audit logging** | Tabella `audit_log` per azioni sensibili (login, change password, generazione, publish, impersonation, cancel subscription) |
| **Tenant disabled middleware** | Blocco 403 per tenant inattivi su tutte le request (eccezioni: auth, health) |
| **Subscription expired middleware** | Blocco soft (banner + redirect a `/subscription`), eccezioni come sopra |
| **Onboarding required guard** | 403 `ONBOARDING_REQUIRED` su tenant-scoped endpoint finché admin non completa il wizard |

## Auth flow

1. `POST /auth/login` con email + password.
2. Server valida credenziali, ritorna `access_token`, `refresh_token`, oggetto user (incluso `tenant_id`, `worker_id`, `role`, `onboarding_completed`, `is_superadmin`).
3. Frontend memorizza access token (in localStorage per il path Bearer; il backend replica in cookie httpOnly per il path transitorio).
4. Tutte le request includono `Authorization: Bearer <token>`. Le request POST/PUT/DELETE che usano il path cookie includono anche `X-CSRF-Token`.
5. `POST /auth/refresh` ruota i token in scadenza.
6. `POST /auth/logout` invalida lato server (blacklist + `password_changed_at` bump).

## Account activation flow (worker invitati)

Quando un manager invita un worker (`POST /profile/activities/{aid}/workers/{wid}/invite-user`):

1. Backend crea uno User inattivo (`is_active=false`) linkato al Worker via FK `worker_id`.
2. Genera `AccountActivationToken`: random 256-bit, hash sha256, TTL 72h, single-use.
3. Invia email `worker_invitation` con link `${APP_URL}/activate?token=<raw>`.
4. Worker apre link → frontend chiama `POST /auth/activate/verify?token=...` per pre-validare (no consumo).
5. Worker imposta password (validazione: ≥8 char, ≥1 cifra) → frontend chiama `POST /auth/activate`.
6. Backend consuma token (mark as used), set password, set `is_active=true`. Ritorna JWT per login automatico.

Token expired / already used / not found ritornano errori semanticamente distinti (`410 TOKEN_EXPIRED`, `410 TOKEN_ALREADY_USED`, `404 TOKEN_NOT_FOUND`).

## RBAC — modello ibrido

Sistema a due strati ortogonali:

| Strato | Dove | Scope | Esempio |
|---|---|---|---|
| **Ruolo globale** | `User.role` | Tenant-wide | `admin` può gestire tutto il tenant; `viewer` può vedere tutto |
| **Ruolo per attività** | `user_activities.role` | Singola attività | Un user `viewer` globale può essere `manager` su una specifica attività; oppure un `admin` globale può essere ridotto a `viewer` su un'attività che non gestisce direttamente |

**Regola**: assenza di righe in `user_activities` per un user → si applica lo scope tenant-wide del ruolo globale. Presenza di righe → ruolo elevato/ridotto **solo per quelle attività**.

Helper `services/access.py::can_user_access_activity(user, activity_id, required_role)` è il punto unico di check. Usato da tutte le dependencies FastAPI.

### Ruoli disponibili

| Ruolo | Capacità |
|---|---|
| `superadmin` | Cross-tenant: gestione tenant, impersonation, pending signup. `tenant_id=NULL` |
| `admin` | Tenant-wide: gestione utenti, attività, configurazioni, generazione |
| `manager` | Attività-scoped: gestione lavoratori, generazione, pubblicazione |
| `viewer` | Read-only: lettura turni pubblicati, statistiche |
| `worker` | Self-service: vista turni propri, swap/bidding/attendance, richieste availability |

## Tenant isolation

- Ogni record DB ha `tenant_id`.
- `tenant_id` viene **sempre estratto dal JWT**, mai accettato da payload o query string.
- Tutte le query filtrano per `tenant_id` via dependency `get_current_tenant`.
- Cross-tenant access è impossibile a livello query.

## Self-service signup

Il flusso di registrazione tenant nuovi è completamente self-service:

1. Visitatore compila form → `POST /signup` crea `PendingSignup` con email + dati (`status='pending'`, token sha256, TTL 24h).
2. Email di conferma con link `/signup/confirm?token=...`.
3. Click link → `POST /signup/confirm` valida token, crea `Tenant + admin User` via helper condiviso (`create_tenant_with_admin`), invia welcome email, ritorna JWT.
4. Trial 7 giorni (env-tunable `SIGNUP_TRIAL_DAYS`).
5. Superadmin vede signup pending in `/superadmin/pending-signups` con possibilità di resend manuale.

Helper `create_tenant_with_admin` è l'unica fonte di verità per la creazione tenant — usato sia da `admin.create_tenant` (path superadmin, trial 30g) sia da `signup_service.confirm_signup` (path self-service, trial 7g). Discriminazione via parametro esplicito `trial_days`. Invarianti enforced una volta sola: `billing_cycle=='trial' → auto_renew=False`; `payment_method=None → payment_status='not_required'`.

## Audit logging

Tabella `audit_log` traccia (con tenant_id, user_id, target_id, action, payload JSON, timestamp):

- `auth.login` / `auth.login_failed` / `auth.logout` / `auth.password_changed`
- `auth.user_created` / `auth.user_deleted` / `auth.password_reset`
- `admin.tenant_created` / `admin.tenant_disabled` / `admin.impersonation_started`
- `subscription.plan_changed` / `subscription.cancelled` / `subscription.reactivated`
- `schedule.generated` / `schedule.published`
- `onboarding.completed`

Endpoint `GET /auth/users/{id}/audit` ritorna timeline ultimi 50 eventi per utente.

## Email provider abstraction

Switch via env `EMAIL_PROVIDER`:

| Provider | Implementazione | Uso |
|---|---|---|
| `msgraph` | Microsoft Graph API + OAuth2 client credentials | Produzione (account VUS COM) |
| `gcloud` | Gmail API + Service Account + Domain-Wide Delegation | Alternativa Google Workspace |
| `none` | Mock con log su `email_log` | Dev locale, CI |

Mock fallback automatico se le credenziali del provider attivo mancano. Tutte le email passano per `EmailService.send()` che logga su `email_log` (status, errore, retry count) prima del dispatch reale.

Template HTML responsive in `services/email/templates/jinja/` (signup_confirmation, tenant_welcome, worker_invitation, trial_expiry_reminder, trial_expired_lockout, ecc.) — HTML-escaped, EN+IT.

## Note di sicurezza

- **Credenziali dev**: `admin@local.dev` / `admin123!` (seed script). Cambiare in prod.
- **`SECRET_KEY` e `JWT_SECRET_KEY`** devono essere ruotati in prod (32+ char random).
- **Password policy**: ≥8 char + ≥1 cifra (validazione su signup, change password, activation).
- **Rate limiting** su endpoint critici previene brute force.
- **Tenant disabled middleware** previene accesso post-suspension immediato.

## Pagine collegate

- [[engineering/architecture]]
- [[engineering/api-reference]]
- [[engineering/database-schema]]
- [[legal/gdpr-compliance]]
