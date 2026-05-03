# CLAUDE.md — SheetBoss Knowledge Base

Vault Obsidian che ospita la **Knowledge Base aziendale di SheetBoss** (SaaS "AI Shift Manager", scheduler turni multi-tenant Flask + React + PostgreSQL). Questa NON è la repo del codice: il prodotto vive in `C:/srv/SheetBoss`. Qui dentro c'è solo conoscenza editoriale di prima parte, per uso interno (founder, futuro team, advisor, investor, agenti AI).

L'autorità operativa per la manutenzione della KB è `SYSTEM_PROMPT.md` in root. Questo file è la lente Claude Code: dice **come** lavorare quando l'utente apre una sessione qui.

## Lingua

- Contenuti wiki → **italiano**
- Termini tecnici, nomi prodotto, codice, identificatori → **inglese**
- Skill description (per matching trigger del runtime) → italiano (segue convenzione vault)

## Struttura del vault

```
README.md                 Entry point per umani
SYSTEM_PROMPT.md          Istruzioni operative agente (autorità)
CLAUDE.md                 Questo file — lente Claude Code
.claude/                  Config Claude (settings, skill custom)
.mcp.json                 MCP servers (gitignored — contiene API key)
.obsidian/                Config vault Obsidian
raw/                      Allegati esterni ricevuti (immutabili)
archive/                  Snapshot read-only di vecchie versioni
wiki/
  index.md                Mappa logica (aggiorna a ogni EDIT/INGEST)
  log.md                  Registro cronologico operazioni
  schema.md               Copia operativa SYSTEM_PROMPT
  product/                Vision, scope, roadmap, feature spec, plans/
  engineering/            Architecture, DB, API, scheduler, frontend, auth, deployment
  sales/                  Pipeline, pricing, engagement, partner program
  marketing/              Brand, GTM, messaging, visual identity
  operations/             Processi interni, runbook, supporto, todolist
  finance/                Business model, unit economics, business plan, funding
  legal/                  Contratti, ToS, privacy, GDPR, IP, trademark, società
  people/                 Team, ruoli, hiring, cultura
  customers/              Personas, account, casi d'uso, feedback
  concepts/               Framework trasversali (PLG, CSM, CP-SAT, CCNL...)
  entities/               Persone/aziende/tool esterni citati
  synthesis/              Analisi cross-dominio, decisioni (ADR-like), query complesse
  presentations/          Slide MARP
00_meta/                  Documentazione interna del setup Claude (creata da setup)
```

I 9 domini operativi (`product/` → `customers/`) sono il cuore. `concepts/`, `entities/`, `synthesis/`, `presentations/` sono trasversali.

## Convenzioni di naming

- File: `kebab-case.md`. **Niente prefissi numerici** (`01-`, `02-`).
- Plans datati in `product/plans/`: `YYYY-MM-DD-titolo.md`.
- Synthesis: `YYYY-MM-DD_descrizione-breve.md` (sottolineato come separatore data/titolo).
- Cartelle dominio: una parola al singolare (`product`, non `products`).
- Date sempre ISO `YYYY-MM-DD`, mai relative.

## Frontmatter standard per tipo di nota

Tutti i `.md` in `wiki/` hanno frontmatter YAML obbligatorio. Schema base:

```yaml
---
tags: [dominio, sotto-tema]
created: YYYY-MM-DD
sources: ""           # "" oppure "[[../raw/file]]" oppure "[[wiki/altra-pagina]]"
---
```

Estensioni per tipo (campi aggiuntivi quando rilevanti):

**Pagine dominio standard** — base + `updated` se modificata, `status` se è work-in-progress.

**Plans** (`product/plans/YYYY-MM-DD-titolo.md`) — equivalenti a feature spec/RFC:
```yaml
tags: [product, plans, <area>]
created: YYYY-MM-DD
status: draft | approved | in-progress | shipped | abandoned
owner: <nome>           # opzionale
target_release: vX.Y    # opzionale
sources: ""
```

**Decisioni / ADR-like** in `synthesis/`:
```yaml
tags: [synthesis, decision]
created: YYYY-MM-DD
status: proposed | accepted | superseded | rejected
deciders: [nome1, nome2]
supersedes: "[[synthesis/YYYY-MM-DD_decisione-precedente]]"   # opzionale
sources: ""
```

**Postmortem** in `engineering/incidents/` (cartella creata on-demand alla prima nota):
```yaml
tags: [engineering, incident, postmortem]
created: YYYY-MM-DD
incident_date: YYYY-MM-DD
severity: SEV1 | SEV2 | SEV3
services_impacted: [api, frontend, scheduler, ...]
duration_minutes: <int>
root_cause_category: bug | infra | external | process | unknown
sources: ""
```

**Customer profile** in `customers/<azienda>.md` (quando arriveranno account reali):
```yaml
tags: [customers, account]
created: YYYY-MM-DD
plan: starter | pro | enterprise
csm_owner: <nome>
mrr_band: "<100" | "100-500" | "500-2k" | ">2k"
sources: ""
```

## Sintassi attesa (compatibile con i plugin presenti)

Solo core plugins di Obsidian sono attivi: file-explorer, search, graph, backlink, properties, templates, daily-notes, command-palette, outline, sync, bases. **Niente Dataview, niente Tasks, niente Templater installati** ad oggi.

- **Wikilinks** `[[nome-pagina]]` — base navigazione
- **Tabelle markdown** standard (no HTML inline)
- **Callout Obsidian** `> [!note]` `> [!warning]` `> [!info]` ammessi (renderizzati nativamente)
- **Frontmatter YAML** sempre, leggibile dal core plugin "properties"
- **Mermaid** ammesso (renderizzato nativamente da Obsidian)
- **Niente emoji** nei contenuti wiki (regola SYSTEM_PROMPT)
- **Tag** in frontmatter, non inline `#tag` nel corpo

Se in futuro installiamo Dataview/Tasks, aggiorniamo questo file.

## Modalità operative (riferimento rapido)

Le 4 modalità complete sono in `SYSTEM_PROMPT.md`. Sintesi:

| Modalità | Trigger | Output |
|---|---|---|
| **EDIT** (prevalente) | "scrivi/aggiorna pagina X" | Pagina nuova o aggiornata + voce in `index.md` + riga in `log.md` |
| **INGEST** | File arrivato in `raw/` | Pagina/e wiki che citano il raw nel `sources:` del frontmatter |
| **QUERY** | Domanda sulla SaaS | Risposta citando pagine + eventuale `synthesis/YYYY-MM-DD_*.md` |
| **LINT** | "health check", "audit" | Report orfane / link rotti / frontmatter incompleti / incongruenze |

## Comportamenti automatici per i flussi tipici SaaS

Le skill custom in `.claude/skills/` coprono i flussi ricorrenti. Trigger naturali:

- "**spec / feature plan / piano per X**" → `feature-spec-capture` → crea `product/plans/YYYY-MM-DD-titolo.md`
- "**postmortem incidente X**" → `postmortem-writer` → crea `engineering/incidents/YYYY-MM-DD-titolo.md` (crea cartella la prima volta)
- "**ADR / decisione architetturale / registra decisione**" → `adr-writer` → crea `synthesis/YYYY-MM-DD_decision-titolo.md` con schema decisione
- "**audit / health check / manutenzione vault**" → `wiki-audit` → solo lettura, mai fix automatici
- "**sincronizza con ClickUp / porta su le issue di X**" → `sync-from-pm` → usa MCP ClickUp
- "**brief per <ruolo>**" → `brief-stakeholder` → exec summary cross-dominio

Tutte le skill seguono il SYSTEM_PROMPT: lingua italiana, frontmatter, wikilinks, aggiornamento `index.md` e `log.md`.

## Cose da NON fare

- **Mai modificare** `.obsidian/` (config Obsidian) — è gestito dall'app, e Sync ufficiale ci mette sopra le mani.
- **Mai modificare** `raw/` (allegati esterni immutabili) né `archive/` (snapshot read-only).
- **Mai eseguire codice del prodotto** da qui — questa repo è solo doc. Il codice vive in `C:/srv/SheetBoss`.
- **Mai duplicare informazioni** fra domini: una sola pagina canonica, le altre la linkano. Per pricing, KPI, milestone, naming la canonica è dichiarata in `index.md`.
- **Mai inventare cartelle nuove** se ne esiste una equivalente. Per dubbi: chiedi.
- **Mai usare conoscenza generale dell'LLM** in modalità QUERY se non per contesto secondario — la fonte è la wiki.
- **Mai modificare contenuti esistenti** in modo non banale senza proporre piano.
- **Mai aggiungere emoji** nei contenuti wiki.
- **Mai prefissare file con numeri** (`01-`, `02-`).

## Contesto SaaS

**Prodotto**: SheetBoss — scheduler turni AI per PMI italiane (es. ristoranti, retail, eventi). Solver greedy con esplorazione multi-seed (fino a 300), constraint hard/soft, export PDF.

**Stack tech** (riferimento, dettagli in `wiki/engineering/`):
- Backend: **Flask** (Python) + SQLAlchemy + PostgreSQL multi-tenant
- Frontend: **React** + Vite + Tailwind, Builder wizard a 7 sezioni
- Auth: JWT in localStorage (RBAC parziale, in roadmap)
- Deploy: Docker + Caddy, hosting da decidere (vedi decisione aperta GDPR)
- Stato migrazione: Flask legacy in attesa di valutazione FastAPI (politica generale VUS COM)

**Stakeholder principali**:
- **Founder unico**: Gabriele Panciotti (gabriele.panciotti@vuscom.it) — VUS COM SRL
- **Team futuro**: dev frontend, dev backend, sales/CSM, designer (vedi `wiki/people/team.md`)
- **Personas cliente**: Marco (ristorante), Laura (retail), Giuseppe (eventi), Anna, Davide (vedi `wiki/customers/personas.md`)
- **Partner**: Consulenti del Lavoro (rev share 15-20%, vedi `wiki/sales/partner-program.md`)

**Processi chiave** (stato attuale):
- Release cadence: ad-hoc, no sprint formali (founder solo, pre-launch)
- OKR: non ancora formalizzati
- Pricing: 3 tier (starter/pro/enterprise) — definitivo in `wiki/sales/pricing-tiers.md`, importi finali in decisione aperta
- ClickUp: PM tool ufficiale per todolist macro (`wiki/operations/clickup-todolist.md`)

**Decisioni aperte critiche** (tracciate in `wiki/index.md`): naming finale, forma giuridica/sede società, pricing definitivo €, hosting (Hetzner vs IT-only), strategia marchio.

## MCP Obsidian

Questo vault può collegarsi a Obsidian via plugin **Local REST API** + MCP server `mcp-obsidian` (configurato in `.mcp.json` — gitignored).

**Tool disponibili quando MCP è attivo**: `mcp__obsidian__*`.

**Quando usarli**:
- "**apri in Obsidian la nota X**" → comando MCP per aprire nota nell'app
- "**esegui command palette: rebuild backlinks**" → comando palette via MCP
- Lettura interattiva di note via API REST (utile per query con backlink/grafo)

**Quando NON usarli**:
- **Per scrivere/modificare file** → usa sempre `Read`/`Write`/`Edit` di Claude Code (più affidabile, audit trail nei diff git)
- **Per lookup massivi** → usa `Grep`/`Glob` (più veloci di chiamate REST)

L'MCP è un'estensione, non il canale principale. Filesystem first.

## Convenzioni Claude Code locali

- **Hooks globali disabilitati** (`.claude/settings.json`): niente auto-format, niente auto-push. Le permission deny globali (rm -rf, DROP, force push) restano attive.
- **Commit manuali**: dopo modifiche significative, l'utente fa commit. Tu non committi automaticamente.
- **Niente codice eseguibile** da generare: questa repo è solo doc.
- **Skill custom** in `.claude/skills/`: vedi sopra "Comportamenti automatici".
- **Documentazione del setup** in `00_meta/`: `Claude-Workflow.md`, `Plugin-Guida.md`, `Flussi-SaaS.md`.
