---
tags: [product, summary, overview, llm-context, pitch]
created: 2026-04-26
sources: ""
---

# SheetBoss — Riassunto Progetto

> **Documento di onboarding**: prima lettura per chiunque entri nel contesto SheetBoss (nuovo team member, advisor, investitore, agente AI esterno).

---

## Cos'è

**SaaS multi-tenant per la generazione automatica di turni di lavoro ottimizzati** in contesti complessi e irregolari: festival multi-giorno, eventi con turni notturni, alta stagione hospitality, staff temporaneo, troupe di produzione, vigilanza privata 24/7.

**Non è un calendario.** È un **sistema di scheduling constraint-based** con un solver deterministico, **explainability**, **versioning** e **audit trail**.

---

## Posizionamento

### Cosa SheetBoss È
- Motore di **ottimizzazione/decisione** basato su vincoli
- Sistema con report "**proof-like**" (dimostra cosa è stato rispettato e cosa ottimizzato)
- Compliance **CCNL nativa** integrata nel solver (non layer separato)
- Layer **AI conversazionale** ("sposta Marco a sabato sera")

### Cosa SheetBoss NON È
- Non è "Excel sul web"
- Non è un generatore AI random senza vincoli
- Non è payroll / HR system completo (in MVP)
- Non è un calendario

### Differenziatori
- Solver **deterministico** riproducibile (stesso seed → stesso output)
- Enforcement rigoroso degli **hard constraint** con report violazioni
- **Esplorazione multi-generazione** (300 seed, top 100 risultati)
- Architettura **activity-based multi-tenant**
- **Explainability nativa** (top-3 candidati per assegnazione)
- **Compliance CCNL** integrata
- **Worker portal self-service** (bidding, swap, timbratura GPS-locale)

---

## Pillars filosofici

1. **Determinismo** — stesso input + seed = stesso output
2. **Hard constraint sacri** — mai violati silenziosamente; se infeasible → blocca + spiega + suggerisci fix
3. **Explainability** — perché questo lavoratore? perché non eligibile? top-3 alternative
4. **Audit trail** — ogni generazione ha snapshot dei vincoli, autore, timestamp, override tracciati

---

## Funzionalità core

(Vista breve. Catalogo completo: [[features]].)

1. **Eventi multi-giorno** timezone-aware
2. **Gestione lavoratori** (ruoli, skill, vincoli individuali, certificazioni con scadenze)
3. **Disponibilità** (hard "non disponibile" / soft "preferito") + pattern ricorrenti
4. **Requisiti staffing** (blocchi turno, lavoratori richiesti, priorità)
5. **Regole e pesi** configurabili (10 hard + 11 soft + 2 penalty)
6. **Generazione** con workflow preview → approve, multi-generation
7. **Versioning** con deduplicazione per signature
8. **Compliance CCNL** nel solver (Turismo, Pubblici Esercizi, Commercio; Vigilanza Privata pianificato)
9. **Layer AI conversazionale** (chat per modifiche/query/conflict resolution)
10. **Worker portal** (turni propri, swap, bidding, timbratura GPS-locale)
11. **Dashboard labor cost** real-time
12. **Reportistica conflitti** (violazioni hard/soft dettagliate)
13. **Export** PDF (jspdf), CSV, base verso Zucchetti/TeamSystem (in sviluppo)
14. **Audit log** immutabile per override

---

## Target Users

(Personas complete: [[../customers/personas]].)

- **Marco** — Operations Lead di festival/eventi multi-giorno (50+ lavoratori, turni notturni)
- **Laura** — HR Manager hospitality stagionale (compliance + fairness)
- **Giuseppe** — Role Supervisor Security (coverage 24/7 + skill match)
- **Anna** — Owner multi-venue (oversight strategica + audit)
- **Davide** — Consulente del Lavoro (canale partner via [[../sales/partner-program]])

---

## Tech Stack

(Architettura completa: [[../engineering/architecture]].)

- **Backend**: **FastAPI** (async) — migrazione completata da Flask, 25/25 blueprint, 134/134 test passanti
- **Frontend**: React 18 + Vite 5 + Tailwind CSS
- **Database**: PostgreSQL 16, UUID PK, JSONB per dati semi-strutturati
- **Auth**: JWT Bearer + httpOnly cookies + CSRF + RBAC
- **Solver**: Greedy deterministico Python con feature CCNL-aware (eventuale evoluzione futura su OR-Tools CP-SAT)
- **AI**: Claude API (Anthropic) — layer conversazionale, action dispatcher, conflict resolution
- **Container**: Docker Compose (db + backend + frontend + pgadmin)
- **Hosting**: Hetzner VPS + Coolify (cost-optimized, ~€70/mese)
- **CI/CD**: GitHub Actions

---

## Stato attuale

| Milestone | Stato | Note |
|---|---|---|
| MVP0 | ✅ Done (2026-03-01) | Greedy solver, 10 hard + 11 soft constraint, 78 test |
| MVP1 | ✅ Done | Architettura activity-based, availability, persistenza, preset |
| MVP2 | ✅ Done | RBAC enforcement, email MS Graph + Gmail, refactor frontend |
| **v1.0 — AI Shift Master** | ✅ Done | CCNL engine, AI chat, worker portal, bidding, swap, finance |
| **Migrazione Flask → FastAPI** | ✅ Done | 25/25 blueprint, async-capable |
| **Launch commerciale** | 📋 Q3 2026 | Pre-launch testing in corso |

---

## Numeri chiave (tecnici)

- 22+ modelli SQLAlchemy
- 15+ migrazioni Alembic
- 10 hard constraint + 11 soft + 2 penalty
- 300 seed multi-generation (top 100 ritornati)
- 134/134 test passanti
- 25/25 blueprint migrati a FastAPI
- 9 domini agent AI (vedi [[../operations/agent-guide]])

---

## Business Model

(Dettaglio completo: [[../finance/business-model]] e [[../sales/pricing-tiers]].)

- **SaaS subscription** per tenant — 3 piani: starter / pro / enterprise
- Pricing draft (DRAFT, da confermare): **€25 / €45 / €150 mese**
- Trial **30 giorni** one-shot
- Add-on enterprise (extra activities, SLA premium, implementation fee)
- **Partner program** con Consulenti del Lavoro (revenue share 15-20%)
- Target ARPA: **€60/mese** Y1 → **€100/mese** Y3

---

## Funding & roadmap

(Dettaglio: [[../finance/funding-roadmap]] e [[../finance/business-plan]].)

- **Bootstrap** (Q2-Q3 2026): capitale soci ~€10K
- **Resto al Sud / Autoimpiego Centro Nord** (Q4 2026): €40-60K
- **Smart&Start Italia** (2027): €200-500K
- **Round Seed** (2028): €500K-1.5M target

---

## Stato società

(Dettaglio: [[../legal/company-setup]].)

- **SheetBoss** è progetto **indipendente**. Nessun riferimento o ownership con altre società del founder.
- Forma giuridica: **DA DECIDERE** (probabile SRL innovativa)
- Sede: **DA DECIDERE** (impatta accesso a bandi territoriali)
- Marchio: **DA REGISTRARE** (probabile rebrand: candidati `Cosmos`, `SolveShift`)
- Iscrizione **registro startup innovative**: pianificata

---

## Naming — open question

> **Status**: il nome **"SheetBoss"** è un'evoluzione di "Workshift Manager / Worksheet Manager / Shift Manager". Probabile **rebrand** prima del launch.

**Candidati attuali**: `Cosmos`, `SolveShift`.

**Criteri decisione naming finale** (da risolvere prima di costituzione società + deposito marchio):
1. Disponibilità marchio (UIBM + EUIPO classi 9 + 42)
2. Disponibilità domini (.com, .io, .app, .it)
3. Brandability (memorabile, pronunciabile in italiano + inglese)
4. Differenziabilità da competitor (no overlap con Deputy, When I Work, Sling)
5. Appeal mercato italiano + EU
6. Chiarezza dominio (scheduling/turni)

Vedi [[../legal/trademark]] per dettaglio.

---

## Pitch (1 frase)

> "SheetBoss è un sistema per pianificare turni in contesti complessi (festival, eventi, alta stagione hospitality, security): inserisci lavoratori, disponibilità e regole — genera uno schedule ottimizzato e consegna un report che dimostra che gli hard constraint (compresi quelli CCNL) sono rispettati e le preferenze soft ottimizzate."

---

## Da dove iniziare a navigare

| Sei... | Inizia da |
|---|---|
| Nuovo team member | Questo file → [[features]] → [[../engineering/architecture]] |
| Investitore / advisor | Questo file → [[../finance/business-plan]] → [[../finance/business-model]] |
| Customer / prospect | [[features]] → [[../sales/pricing-tiers]] |
| Partner CdL | [[../sales/partner-program]] → [[../legal/ccnl-compliance]] |
| Sviluppatore esterno | [[../engineering/architecture]] → [[../engineering/api-reference]] |

---

Vedi anche: [[vision-and-scope]] · [[features]] · [[roadmap]] · [[algorithm]] · [[../engineering/scheduler-engine]]
