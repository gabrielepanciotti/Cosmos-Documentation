---
tags: [product, summary, overview, llm-context]
created: 2026-04-25
sources: ""
---

# SheetBoss — Riassunto Progetto (per consultazione LLM esterni)

## Cos'è
**SaaS multi-tenant per la generazione automatica di turni di lavoro ottimizzati** in contesti complessi e irregolari: festival multi-giorno, eventi con turni notturni, alta stagione hospitality, staff temporaneo, troupe di produzione.

**Non è un calendario.** È un **sistema di scheduling constraint-based** con un solver deterministico, explainability, versioning e audit trail.

## Posizionamento
- **Ciò che è**: motore di ottimizzazione/decisione basato su vincoli, con report "proof-like" (dimostra cosa è stato rispettato e cosa ottimizzato)
- **Ciò che non è**: non è "Excel sul web", non è un generatore AI random, non è payroll/HR, non è un calendario
- **Differenziatori**: solver deterministico riproducibile (stesso seed → stesso output), enforcement rigoroso degli hard constraint, esplorazione multi-generazione (300 seed, top 100 risultati), architettura activity-based multi-tenant

## Pillars filosofici
1. **Determinismo** — stesso input = stesso output
2. **Hard constraint sacri** — mai violati silenziosamente; se infeasible → blocca + spiega + suggerisci fix
3. **Explainability** — perché questo lavoratore? perché non eligibile?
4. **Audit trail** — ogni generazione ha snapshot dei vincoli, autore, timestamp

## Funzionalità core
1. Creazione eventi multi-giorno timezone-aware
2. Gestione lavoratori (ruoli, skill, vincoli individuali)
3. Finestre di disponibilità (hard "non disponibile" / soft "preferito")
4. Requisiti di staffing (blocchi turno, lavoratori richiesti, priorità)
5. Regole e pesi configurabili (hard + soft)
6. Generazione con workflow preview → approve
7. Versioning con deduplicazione
8. Reportistica conflitti (violazioni hard/soft dettagliate)
9. Export PDF (jspdf client-side), CSV (backlog)

## Target Users
- **Marco** — Operations Lead di festival/eventi multi-giorno (50+ lavoratori, turni notturni)
- **Laura** — HR Manager hospitality stagionale (compliance + fairness)
- **Giuseppe** — Role Supervisor (security/bar/cucina) per coverage e skill match
- **Anna** — Business Owner / Viewer per oversight e audit

## Tech Stack
- **Backend**: Flask 3.0 + SQLAlchemy 2.0 + Alembic + PostgreSQL 16
- **Frontend**: React 18 + Vite 5 + Tailwind CSS
- **Auth**: JWT Bearer (Flask-JWT-Extended), RBAC, isolation tenant da auth (mai da payload)
- **Solver**: Greedy deterministico attuale, evoluzione futura su OR-Tools CP-SAT
- **Container**: Docker Compose (db + backend + frontend + pgAdmin)

## Stato attuale
| Milestone | Stato | Note |
|---|---|---|
| MVP0 | Done (mar 2026) | Greedy solver, 10 hard + 11 soft constraint, 78 test |
| MVP1 | In corso | Architettura activity-based, availability, persistenza risultati |
| MVP2 | Planned | Enforcement RBAC, notifiche email, refactor frontend |
| v1.0 | Future | Export CSV/ICS, audit log, portale self-service worker |

## Numeri chiave
- 22 modelli SQLAlchemy, 15 migrazioni Alembic
- 10 hard constraint + 11 soft + 2 penalty
- 300 seed multi-generazione (top 100 ritornati)
- 78 test passanti
- Builder wizard a 7 sezioni, 9 domini agent

## Business Model
- **SaaS subscription** (primary, prezzi TBD)
- Tier proposti: Free / Pro / Team / Enterprise
- KPI prodotto già tracciati: Time to First Schedule (<15min), Generation Time (<30s), Coverage Rate (>95%), Hard Violations (=0), Fairness Index (>0.8)
- KPI business (MRR, CAC, LTV, churn, NPS) ancora da definire
- **Competitors di riferimento**: Deputy, When I Work, Sling, Humanity, Planday — nessuna analisi di mercato formale ancora condotta

## Pitch (1 frase)
> "SheetBoss è un sistema per pianificare turni in contesti complessi (festival, eventi, alta stagione): inserisci lavoratori, disponibilità e regole — genera uno schedule ottimizzato e consegna un report che dimostra che gli hard constraint sono rispettati e le preferenze soft ottimizzate."

## Domanda specifica per il naming
Il nome attuale **SheetBoss** è un'evoluzione di "Workshift Manager / Worksheet Manager / Shift Manager". Nessuna alternativa è stata finalizzata. Il prodotto è ancora pre-launch (no clienti paganti, no brand awareness consolidata). Il rebrand è ancora a basso costo.

**Domanda da porre all'LLM**: il nome "SheetBoss" è adeguato per un SaaS B2B di scheduling AI-driven rivolto a event ops, HR hospitality e role supervisor? Quali alternative migliori suggerisci considerando: (a) chiarezza del dominio scheduling/turni, (b) percezione enterprise vs casual, (c) confusione potenziale con tool spreadsheet, (d) appeal mercato italiano + EU, (e) brandability e disponibilità domini?
