---
tags: [meta, log]
created: 2026-04-25
sources: ""
---

# Log — Registro operazioni

Formato: `YYYY-MM-DD HH:MM | MODALITÀ | descrizione | file toccati (N)`

---

## 2026-04-25

- `2026-04-25 18:30 | INIT | Creata struttura vault Karpathy (/raw, /wiki, /wiki/{concepts,entities,synthesis,presentations}) | 8 file`
- `2026-04-25 19:00 | REDESIGN | Ristrutturato vault da Karpathy-style (raw-driven) a KB SaaS editoriale per dominio. Aggiunti 9 domini (product, engineering, sales, marketing, operations, finance, legal, people, customers). Riscritti SYSTEM_PROMPT, README, wiki/index, wiki/schema. | 4 file`
- `2026-04-25 19:15 | MIGRATE | Migrati 19 file da business/ + docs/ a wiki/<dominio>/. Aggiunto frontmatter YAML a tutti. Spezzato 05-team-and-operations.md in wiki/people/team.md + wiki/operations/operations.md. | 19 file`
- `2026-04-25 19:30 | ARCHIVE | Snapshot read-only dei file pre-ristrutturazione in archive/2026-04-25_pre-restructure/ (estratto da commit de6b3a6) | 21 file`

## 2026-04-26

- `2026-04-26 14:00 | EDIT | Riscritta vision-and-scope.md in italiano completo (vision, mission, scope, principi non negoziabili) | 1 file`
- `2026-04-26 14:30 | EDIT | Aggiornato project-summary.md (rimosso riferimento VUS COM, FastAPI invece di Flask, naming come open question, link a tutti i nuovi docs) | 1 file`
- `2026-04-26 14:45 | EDIT | Creato features.md catalogo completo funzionalità (presenti, in sviluppo, pianificate, future) basato su backlog.md C:/srv/Cosmos | 1 file`
- `2026-04-26 15:00 | EDIT | Creato algorithm.md descrizione divulgativa del solver (per pitch, marketing, IP) | 1 file`
- `2026-04-26 15:15 | EDIT | Creato sales/pricing-tiers.md CANONICA (3 piani: starter/pro/enterprise, trial 30g, billing) basato su subscription-plans.md (def 2026-04-18) | 1 file`
- `2026-04-26 15:30 | EDIT | Creato sales/engagement-models.md (8 tipi di ingaggio cliente) | 1 file`
- `2026-04-26 15:45 | EDIT | Creato sales/partner-program.md (Consulenti del Lavoro, rev share 15-20%, tier Bronze/Silver/Gold) | 1 file`
- `2026-04-26 16:00 | EDIT | Creato legal/company-setup.md (apertura società, forma giuridica, sede, ATECO, roadmap) — Cosmos INDIPENDENTE da VUS COM | 1 file`
- `2026-04-26 16:15 | EDIT | Creato legal/innovative-startup.md (iscrizione registro, benefici fiscali, voucher 3I) | 1 file`
- `2026-04-26 16:30 | EDIT | Creato legal/trademark.md (status candidati Cosmos/SolveShift, classi Nice 9+42, strategia geografica IT→EU→Madrid, costi) | 1 file`
- `2026-04-26 16:45 | EDIT | Creato legal/ip-protection.md (segreto industriale solver, NO open source, NDA, ToS, registrazione SIAE) | 1 file`
- `2026-04-26 17:00 | EDIT | Creato legal/gdpr-compliance.md (DPA, sub-processor, data breach, DPIA, retention) | 1 file`
- `2026-04-26 17:15 | EDIT | Creato legal/ccnl-compliance.md (engine CCNL, certificazioni, export payroll, manleva) | 1 file`
- `2026-04-26 17:30 | EDIT | Creato finance/funding-roadmap.md (Resto al Sud, Autoimpiego, Smart&Start, voucher 3I, investitori, roadmap 4 fasi) | 1 file`
- `2026-04-26 17:45 | EDIT | Riscritto finance/business-model.md in italiano (revenue stream, costi, KPI target, comparable) | 1 file`
- `2026-04-26 18:00 | EDIT | Creato finance/business-plan.md (bozza 3 anni con proiezioni, TAM/SAM/SOM, use of funds) | 1 file`
- `2026-04-26 18:15 | EDIT | Creato finance/unit-economics.md CANONICA (CAC, LTV, churn, ARPA, NRR, cohort, north star MRR Net New) | 1 file`
- `2026-04-26 18:30 | EDIT | Riscritto customers/personas.md in italiano (segmenti, ICP, 5 personas inclusa Davide CdL, 6 use case) | 1 file`
- `2026-04-26 18:45 | EDIT | Riscritto marketing/brand-identity.md in italiano (rebrand previsto, naming candidati, positioning) | 1 file`
- `2026-04-26 19:00 | EDIT | Creato legal/tos-template.md, legal/privacy-policy-template.md (scheletri da rifinire con avvocato) | 2 file`
- `2026-04-26 19:15 | EDIT | Creato marketing/messaging.md (value prop canonica, taglines, headline, obiezioni, narrative) | 1 file`
- `2026-04-26 19:30 | EDIT | Creato marketing/visual-identity.md (brief design post-naming) | 1 file`
- `2026-04-26 19:45 | EDIT | Aggiornato wiki/index.md con tutti i nuovi documenti + sezione "Decisioni aperte" | 1 file`

## 2026-05-03

- `2026-05-03 17:59 | SYNC-FROM-CODE | engineering: riscritte 7 pagine in italiano allineate a stato attuale (FastAPI root ASGI 25/25 blueprint, JWT Bearer+cookie, RBAC ibrido, onboarding wizard, self-service signup, subscription console, AdminUsers redesign, DB audit cleanup 40 modelli/46 migrazioni, soft metrics redesign continuity/preference/None semantics, email provider switch msgraph/gcloud/none, AI chat, recurring schedules, finance, employee portal, CCNL compliance) | 7 file`

## 2026-06-11

- `2026-06-11 09:10 | INGEST | Archiviato seed vault storico C:/srv/cosmos-vault (22 md: Vision, Tech Overview, ADR-001, daily aprile, templates) in archive/2026-06-11_cosmos-vault-seed/ — questa KB diventa il vault ufficiale Cosmos (PATH_VAULT_COSMOS) | 25 file`
