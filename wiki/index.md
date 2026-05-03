---
tags: [meta, index]
created: 2026-04-25
updated: 2026-05-03
sources: ""
---

# Index — Mappa della Knowledge Base SheetBoss

Mappa navigabile per dominio. Aggiornata a ogni EDIT/INGEST.

> **Onboarding rapido**: nuovo arrivato? Inizia da [[product/project-summary]].

---

## Product
*Vision, scope, roadmap, feature spec.*

- [[product/project-summary]] — riassunto progetto (onboarding LLM/team/investor)
- [[product/vision-and-scope]] — vision, mission, scope, principi non negoziabili
- [[product/features]] — **catalogo completo** funzionalità presenti + future
- [[product/algorithm]] — descrizione divulgativa del solver (per pitch, marketing, IP)
- [[product/roadmap]] — milestone tecniche + backlog (vista tecnica, da rivedere)
- **plans/**
  - [[product/plans/2026-03-15-builder-redesign]]
  - [[product/plans/2026-03-15-shift-model-redesign]]
  - [[product/plans/2026-03-16-published-schedules]]

## Engineering
*Architettura tecnica.*

- [[engineering/architecture]] — system architecture, tech stack, data flow
- [[engineering/database-schema]] — tabelle, colonne, relazioni, migrazioni
- [[engineering/api-reference]] — endpoint con contratti
- [[engineering/scheduler-engine]] — solver tecnico (interno, NDA-protected)
- [[engineering/frontend]] — React, Builder wizard, Results
- [[engineering/auth-and-security]] — JWT, RBAC, tenant isolation
- [[engineering/deployment]] — dev setup, Docker, prod, env vars

## Sales
*Pipeline, pricing, ingaggio cliente, partnership.*

- [[sales/pricing-tiers]] — **CANONICA**: 3 piani (starter/pro/enterprise), trial 30g, billing
- [[sales/engagement-models]] — 8 tipi di ingaggio cliente (self-service, demo, pilot, implementation, consulenza, white-label, API-only, partner)
- [[sales/partner-program]] — programma partner Consulenti del Lavoro (15-20% rev share)

## Marketing
*Brand, GTM, contenuti, canali, funnel.*

- [[marketing/brand-identity]] — vision, mission, positioning, naming (rebrand previsto)
- [[marketing/go-to-market]] — fasi GTM, canali, asset, partnership
- [[marketing/messaging]] — value proposition, taglines, copy framework
- [[marketing/visual-identity]] — brief design (post-naming)

## Operations
*Processi interni, runbook, supporto, todolist.*

- [[operations/operations]] — processi, quality standards, environment, gap operativi
- [[operations/agent-guide]] — domini agenti AI, responsabilità, file ownership
- [[operations/clickup-todolist]] — todolist macro su ClickUp

## Finance
*Business model, unit economics, runway, P&L, funding.*

- [[finance/business-model]] — revenue stream, costi, target metriche, comparable
- [[finance/business-plan]] — bozza business plan 3 anni con proiezioni
- [[finance/unit-economics]] — KPI canonici (CAC, LTV, churn, ARPA, NRR, etc.)
- [[finance/funding-roadmap]] — bandi (Resto al Sud, Smart&Start, voucher 3I) + investitori

## Legal
*Contratti, ToS, privacy, GDPR, IP, marchio, società.*

- [[legal/company-setup]] — apertura società (forma giuridica, sede, ATECO, costi)
- [[legal/innovative-startup]] — registro startup innovative + benefici
- [[legal/trademark]] — marchio (status, classi Nice 9+42, costi, paesi)
- [[legal/ip-protection]] — segreto industriale solver, NDA, ToS clauses
- [[legal/gdpr-compliance]] — privacy, DPIA, sub-processor, data breach
- [[legal/ccnl-compliance]] — engine CCNL, certificazioni, export payroll, manleva
- [[legal/tos-template]] — scheletro Terms of Service
- [[legal/privacy-policy-template]] — scheletro Privacy Policy

## People
*Team, ruoli, hiring, onboarding, cultura.*

- [[people/team]] — ruoli attuali, ruoli futuri, strumenti dev

## Customers
*Personas, account, casi d'uso, feedback.*

- [[customers/personas]] — segmenti, ICP, 5 personas dettagliate (Marco, Laura, Giuseppe, Anna, Davide), use case

---

## Trasversali

### Concepts
*Framework e idee trasversali.*

> Vuoto. Candidati: `[[constraint-programming]]`, `[[product-led-growth]]`, `[[customer-success]]`, `[[ccnl-italiano]]`.

### Entities
*Persone, aziende, tool esterni citati nelle pagine wiki.*

> Vuoto. Candidati: `[[gabriele-panciotti]]`, `[[claude-code]]`, `[[hetzner]]`, `[[anthropic]]`, `[[invitalia]]`, `[[zucchetti]]`, `[[teamsystem]]`.

### Synthesis
*Analisi cross-dominio, decisioni, query complesse.*

> Vuoto.

### Presentations
*Slide MARP.*

> Vuoto.

---

## File di sistema

- [[log]] — registro cronologico operazioni
- [[schema]] — istruzioni operative

## Stato

- **Pagine totali**: 32 file di contenuto + 13 README struttura
- **Domini popolati**: product (5), engineering (7), sales (3), marketing (4), operations (3), finance (4), legal (8), people (1), customers (1)
- **Domini vuoti**: concepts, entities, synthesis, presentations
- **Ultima ristrutturazione completa**: 2026-04-26 (Fase 1 — generazione documentazione completa)
- **Decisioni richieste tracciate**: ~25 punti aperti marcati `> **DECISIONE RICHIESTA**`

## Decisioni aperte (sintesi)

Tracciate nei singoli documenti. Riepilogo aree:

| Area | Numero decisioni aperte | Documenti chiave |
|---|---|---|
| Naming finale | 1 critica | [[legal/trademark]], [[marketing/brand-identity]] |
| Forma giuridica + sede società | 4 critiche | [[legal/company-setup]] |
| Pricing definitivo (€) per tier | 1 critica | [[sales/pricing-tiers]] |
| Bandi: Resto al Sud vs Autoimpiego | 1 (dipende da sede) | [[finance/funding-roadmap]] |
| Strategia marchio (IT/EU/Madrid) | 3 | [[legal/trademark]] |
| Hosting (Hetzner vs IT-only) | 1 | [[legal/gdpr-compliance]] |
| Tagline + headline finali | 2 | [[marketing/messaging]] |
| Visual identity budget | 1 | [[marketing/visual-identity]] |
| Beta program pre-launch | 1 | [[customers/personas]] |
| DPO esterno | 1 | [[legal/gdpr-compliance]] |
| Pitch deck investitori — produrlo? | 1 | [[finance/funding-roadmap]] |
