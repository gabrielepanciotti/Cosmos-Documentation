---
tags: [engineering, frontend, react, ui]
created: 2026-04-25
updated: 2026-05-03
sources: ""
---

# Frontend

**Stack**: React 18 + Vite 5 + Tailwind CSS + Lucide icons.
**i18n**: EN/IT via `translations.js`.
**State**: useState + custom hooks + localStorage auto-save (debounced).
**Porte**: 3010 (dev) / 9010 (prod).

---

## Pagine

### Pubbliche

| Pagina | File | Scopo |
|---|---|---|
| Login | `Login.jsx` | JWT login. Redirect post-login: se `onboarding_completed=false` → `/onboarding`, altrimenti `/builder`. |
| Signup | `Signup.jsx` | Form di registrazione self-service tenant. Email verification con resend. |
| Activate | `Activate.jsx` | Pagina pubblica `/activate?token=...`: verify token → form password → success + login automatico. |

### Onboarding wizard

| Pagina | File | Scopo |
|---|---|---|
| Onboarding | `Onboarding.jsx` | Stepper 4 step (Profile, Activity, Roles, Workers). A+B obbligatori, C+D skippabili. Hook `useOnboarding`. |

### Builder

| Pagina | File | Scopo |
|---|---|---|
| Builder | `Builder.jsx` (~660 righe, post-refactoring) | Wizard scheduling 7 sezioni. Logica delegata a 7 custom hook + 20 componenti `builder/`. |

**Sezioni**:
- A — Configurazione: activity selector, configuration preset, parametri globali
- B — Roles: CRUD ruoli per attività
- C — Workers: selezione da pool attività, override individuali
- D — Availability: pattern disponibilità (weekly/specific/range)
- E — Requirements: pattern fabbisogno per ruolo
- F — Hard Constraints: 10 toggle + valori numerici globali
- G — Soft Weights: slider 0-100 + penalty + preset

**Custom hooks**: `useAuth`, `useBuilderForm`, `useActivityData`, `usePresets`, `useDrafts`, `useScheduleGenerator`, `useCcnl`. Decomposizione monolite.

**Sistema bozze**: auto-save su localStorage. Save/load via API `/drafts`. Bozza salva form completo con riferimenti (`configuration_id`, `preset_id`, ID selezionati).

**Generation flow**: Builder → `checkCapacityAndGenerate()` → capacity warning (se necessario) → CCNL validator (modal con violazioni se presenti) → `POST /mvp/generate` → redirect a Results.

### Results

| Pagina | File | Scopo |
|---|---|---|
| Results | `Results.jsx` (~155 righe, post-refactoring) | Orchestratore + 2 hook + 10 componenti |
| ResultsList | `ResultsList.jsx` | Grid risultati per attività |
| ResultDetail | `ResultDetail.jsx` | Singola generazione con metriche |
| CombinationDetail | `CombinationDetail.jsx` | Dettaglio: tabelle by_worker/by_day, hard report, soft metrics, radar chart adattivo, export PDF, configuration recap |

**Configuration Recap panel** nel tab Overview di CombinationDetail: pannello accordion con 6 sezioni per rivedere tutta la configurazione del Builder senza uscire dalla pagina risultati (Evento, Workers, Turni, Disponibilità, Vincoli, Pesi).

**Export**: PDF client-side via jspdf. CSV server-side via `/results/{id}/export.csv`.

### Subscription

| Pagina | File | Scopo |
|---|---|---|
| Subscription | `Subscription.jsx` (~440 righe) | Console self-service cliente: stato (active/cancelled/expired), usage bars per attività e workers/attività, toggle billing cycle, griglia 3 piani, downgrade guard modal, cancel modal type-to-confirm |

Banner globale `ExpiredSubscriptionBanner` in `App.jsx`: appare fixed-bottom rosso quando `subscription_status==='expired'`. Hook `useSubscriptionStatus` fetch 1x dopo auth.

### Admin

| Pagina | File | Scopo |
|---|---|---|
| AdminTenants | `admin/AdminTenants.jsx` | Lista tenant con stato, attiva/disattiva |
| AdminUsers | `admin/AdminUsers.jsx` (~220 righe, post-refactoring) | Gestione utenti con stats, filtri, bulk actions, drawer dettaglio (4 tab Info/Audit/Worker/Sessioni), 4 modal. Decomposto in hook `useUsers` + 14 componenti |
| AdminPendingSignups | `admin/PendingSignups.jsx` | Lista signup self-service pending con resend manuale |

### Worker portal e self-service

| Pagina | File | Scopo |
|---|---|---|
| WorkerPortal | `WorkerPortal.jsx` | Vista turni personali, swap, bidding |
| AvailabilityRequests | `AvailabilityRequests.jsx` | Form richiesta cambio disponibilità (worker → manager) |
| RecurringSchedule | `RecurringSchedule.jsx` | Gestione schedule ricorrenti (week/month view) |
| LaborCostDashboard | `LaborCostDashboard.jsx` | Dashboard labor cost real-time, breakdown regular/night/weekend/overtime |
| CertificationManager | `CertificationManager.jsx` | Tracciamento certificazioni worker con scadenze |

### Profilo e attività

| Pagina | File | Scopo |
|---|---|---|
| Profile | `Profile.jsx` | Profilo utente, cambio password |
| ActivityDetail | `ActivityDetail.jsx` | Dettaglio attività + workers + roles + configurations |

---

## Componenti riutilizzabili

| Componente | Posizione | Scopo |
|---|---|---|
| ChatWidget | `components/ChatWidget.jsx` | Widget floating AI chat in tutte le pagine autenticate |
| InviteWorkerUserModal | `components/InviteWorkerUserModal.jsx` | Riusabile per invito worker post-onboarding |
| Checkbox, Toggle | `components/ui/` | Custom (no native) per design system |
| RequirementPatternForm | `components/RequirementPatternForm.jsx` | Pattern form (daily, specific_days, weekends_only, custom) |
| WeightPresetSelector | `components/WeightPresetSelector.jsx` | Dropdown preset pesi soft |
| Builder sections | `components/builder/` | 20 componenti: ActivitySection, WorkersSection, AvailabilitySection, RequirementsSection, SoftWeights, EditWorkerModal, DraftModal, ecc. |
| Admin Users | `components/admin-users/` | 14 componenti: table, filtri, stats, modal, drawer, bulk actions bar |

---

## Routing

```
/login                       → Login.jsx
/signup                      → Signup.jsx
/activate                    → Activate.jsx (pubblica)
/onboarding                  → Onboarding.jsx (admin con onboarding_completed=false)
/builder                     → Builder.jsx
/results                     → Results.jsx (legacy redirect)
/results/list                → ResultsList.jsx
/results/:id                 → ResultDetail.jsx
/combinations/:id            → CombinationDetail.jsx
/profile                     → Profile.jsx
/activities/:id              → ActivityDetail.jsx
/subscription                → Subscription.jsx
/recurring                   → RecurringSchedule.jsx
/finance/labor-cost          → LaborCostDashboard.jsx
/worker                      → WorkerPortal.jsx
/admin/tenants               → admin/AdminTenants.jsx
/admin/users                 → admin/AdminUsers.jsx
/superadmin/pending-signups  → admin/PendingSignups.jsx
```

Route guards in `App.jsx`:
- `OnboardingRoute` — redirect `/onboarding` se admin non onboarded
- `AdminRoute` — restringe a `role='admin'`
- `SuperadminRoute` — restringe a `is_superadmin=true`

---

## Design system

- Multi-tema (chalk default, dark mode in roadmap).
- **MAI elementi nativi del browser**: checkbox, radio, select, toggle sono SEMPRE custom Tailwind con transizioni fluide e stati hover/focus/active curati.
- Tooltip on hover per ogni controllo configurazione.
- Mobile-first responsive.

---

## Refactoring completati (2026-04)

| Area | Prima | Dopo |
|---|---|---|
| Builder.jsx | ~1700 righe monolitiche | ~660 righe + 7 hook + 20 componenti |
| Results.jsx | ~1300 righe | ~155 righe + 2 hook + 10 componenti |
| AdminUsers.jsx | ~373 righe monolitiche | ~220 righe + hook `useUsers` + 14 componenti |

## Debiti tecnici residui

- **TopBar** ancora inline in ogni pagina — componente unificato `TopBar.jsx` in roadmap.
- **Test frontend** non ancora introdotti (Vitest/React Testing Library pianificati).
- **Multi-tenant UI** (tenant switcher per superadmin) — issue aperto.

## Pagine collegate

- [[engineering/architecture]]
- [[engineering/api-reference]]
- [[product/features]]
