---
tags: [meta, index]
created: 2026-04-25
sources: ""
---

# Index — Mappa della Knowledge Base SheetBoss

Mappa navigabile per dominio. Aggiornata a ogni EDIT/INGEST.

---

## Product
*Vision, scope, roadmap, feature spec.*

- [[project-summary]] — riassunto del progetto per onboarding LLM
- [[vision-and-scope]] — definizione prodotto, principi, out-of-scope
- [[roadmap]] — milestone, backlog, changelog
- **plans/**
  - [[2026-03-15-builder-redesign]]
  - [[2026-03-15-shift-model-redesign]]
  - [[2026-03-16-published-schedules]]

## Engineering
*Architettura tecnica.*

- [[architecture]] — system architecture, tech stack, data flow
- [[database-schema]] — tabelle, colonne, relazioni, migrazioni
- [[api-reference]] — endpoint con contratti input/output
- [[scheduler-engine]] — solver, hard/soft constraints, scoring
- [[frontend]] — React, Builder wizard, Results
- [[auth-and-security]] — JWT, RBAC, tenant isolation
- [[deployment]] — dev setup, Docker, prod, env vars

## Sales
*Pipeline, pricing operativo, script, obiezioni, CRM.*

> Vuoto. Da popolare.

## Marketing
*Brand, GTM, contenuti, canali, funnel.*

- [[brand-identity]] — nome, vision, mission, positioning, pitch
- [[go-to-market]] — fasi GTM, canali, partnership

## Operations
*Processi interni, runbook, supporto, todolist.*

- [[operations]] — processi, quality standards, environment, gap operativi
- [[agent-guide]] — domini agenti AI, responsabilità, file ownership
- [[clickup-todolist]] — todolist macro su [[clickup]]

## Finance
*Business model, unit economics, runway, P&L.*

- [[business-model]] — revenue model, pricing tier, KPI, market analysis

## Legal
*Contratti, ToS, privacy, GDPR, IP.*

> Vuoto. Da popolare.

## People
*Team, ruoli, hiring, onboarding, cultura.*

- [[team]] — ruoli attuali, ruoli futuri, strumenti dev

## Customers
*Personas, account, casi d'uso, feedback.*

- [[personas]] — target user, 4 personas, casi d'uso, gap di ricerca

---

## Trasversali

### Concepts
*Framework e idee trasversali.*

> Vuoto. Candidati: `[[constraint-programming]]`, `[[product-led-growth]]`, `[[customer-success]]`.

### Entities
*Persone, aziende, tool esterni citati nelle pagine wiki.*

> Vuoto. Candidati: `[[gabriele-panciotti]]`, `[[vus-com]]`, `[[claude-code]]`, `[[windsurf]]`, `[[clickup]]`.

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

- **Pagine totali**: 19 (escluso questo index, README di dominio, log/schema)
- **Domini popolati**: product, engineering, marketing, operations, finance, people, customers
- **Domini vuoti**: sales, legal, concepts, entities, synthesis, presentations
- **Ultima ristrutturazione**: 2026-04-25 (migrazione da `business/` + `docs/` a `wiki/<dominio>/`)
