# SheetBoss — Knowledge Base

Base di conoscenza operativa di tutta l'azienda **SheetBoss** (AI Shift Manager SaaS) — copre Product, Engineering, Sales, Marketing, Operations, Finance, Legal, People, Customers.

Gestita da un agente AI seguendo le regole in [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md).

---

## Struttura

```
.
├── README.md                  Questo file
├── SYSTEM_PROMPT.md           Istruzioni per l'agente AI
├── raw/                       Allegati esterni ricevuti (PDF, interviste, dump)
├── archive/                   Snapshot read-only di vecchie versioni della doc
└── wiki/
    ├── index.md               Mappa navigabile per dominio
    ├── log.md                 Registro operazioni
    ├── schema.md              Istruzioni operative (copia rapida del SYSTEM_PROMPT)
    │
    ├── product/               Vision, scope, roadmap, feature spec
    ├── engineering/           Architecture, DB, API, frontend, auth, deployment
    ├── sales/                 Pipeline, pricing operativo, script
    ├── marketing/             Brand, GTM, contenuti, canali
    ├── operations/            Processi, runbook, supporto, todolist
    ├── finance/               Business model, unit economics, P&L
    ├── legal/                 Contratti, ToS, privacy, GDPR
    ├── people/                Team, ruoli, hiring, cultura
    ├── customers/             Personas, account, feedback
    │
    ├── concepts/              Framework trasversali
    ├── entities/              Persone/aziende/tool citati
    ├── synthesis/             Analisi cross-dominio
    └── presentations/         Slide MARP
```

## Da dove iniziare

- **Nuovo arrivato sul progetto** → [wiki/product/project-summary.md](wiki/product/project-summary.md)
- **Mappa completa** → [wiki/index.md](wiki/index.md)
- **Stato roadmap** → [wiki/product/roadmap.md](wiki/product/roadmap.md)
- **Architettura tecnica** → [wiki/engineering/architecture.md](wiki/engineering/architecture.md)
- **Personas e clienti** → [wiki/customers/personas.md](wiki/customers/personas.md)
- **Modello di business** → [wiki/finance/business-model.md](wiki/finance/business-model.md)

## Source code

Repository codice prodotto: `C:/srv/SheetBoss` — Flask backend + React frontend.
Questa repo contiene **solo documentazione**.

## Convenzioni

- Lingua contenuti: **italiano**. Termini tecnici, nomi prodotto, codice: inglese.
- Frontmatter YAML obbligatorio in ogni `.md` di `wiki/`.
- Wikilinks `[[nome-pagina]]` per i collegamenti interni.
- Naming file `kebab-case.md`, date ISO `YYYY-MM-DD`.
