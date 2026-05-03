---
tags: [meta, claude, workflow]
created: 2026-05-03
sources: ""
---

# Claude Workflow — Come usare Claude su questo vault

Questo file mappa **trigger naturali** in italiano alle skill custom installate in `.claude/skills/`. Se dici una di queste frasi (o equivalenti), Claude attiva la skill corrispondente.

## Come funzionano le skill in Claude Code

- Le skill sono cartelle in `.claude/skills/<nome>/SKILL.md` con un campo `description` che ne dichiara i trigger.
- Quando scrivi un prompt, Claude valuta se una skill matcha. Se sì, la invoca prima di rispondere.
- Le skill di questo vault NON modificano file senza dirtelo. Tutte producono diff visibili e aggiornano `index.md` e `log.md` come da `SYSTEM_PROMPT.md`.

## Skill installate — pattern di invocazione

### feature-spec-capture

**Trigger naturali:**
- "scrivi una spec per <feature>"
- "scrivi un plan per <feature>"
- "RFC su <argomento>"
- "piano implementativo per <X>"
- "nuova feature: <nome>"

**Cosa fa:** crea `wiki/product/plans/YYYY-MM-DD-<titolo-kebab>.md` con frontmatter completo (status, owner, target_release), sezioni Goal/Architecture/Tasks/Open Questions/Out of Scope/Risks. Aggiorna `index.md` e `log.md`.

**Esempio reale:**
> "Scrivi una spec per il nuovo modulo di gestione assenze in Builder, owner Gabriele, target v0.8"

→ Crea `wiki/product/plans/2026-05-03-absence-management-builder.md` in `status: draft`, linka `[[../features]]` e `[[../../engineering/frontend]]`, aggiunge voce in `index.md → Product → plans/`.

---

### postmortem-writer

**Trigger naturali:**
- "postmortem incidente <X>"
- "scrivi un blameless postmortem"
- "post-mortem dell'incidente di <data>"
- "RCA per <problema>"

**Cosa fa:** crea `wiki/engineering/incidents/YYYY-MM-DD-<titolo>.md` (la prima volta crea la cartella + README). Schema blameless: timeline, root cause, contributing factors, action items con owner+due+priority. Aggiorna `index.md` aggiungendo sezione "Incidents" sotto Engineering.

**Esempio reale:**
> "Postmortem dell'incidente di ieri sul scheduler — payload da 500+ worker andava in timeout. Severity SEV2, durata 47 minuti, root cause: query N+1 in _get_eligible_workers."

→ Crea `wiki/engineering/incidents/2026-05-02-scheduler-timeout-large-payload.md` con frontmatter SEV2, services [scheduler, api], action items per fix N+1 e per aggiungere alert su latency p99.

---

### adr-writer

**Trigger naturali:**
- "ADR per <X>"
- "decisione architetturale su <Y>"
- "registra decisione <Z>"
- "scrivi ADR"
- "decision record per <X>"

**Cosa fa:** crea `wiki/synthesis/YYYY-MM-DD_decision-<titolo-kebab>.md` formato Michael Nygard (Context, Decision, Consequences, Alternatives Considered). Se la nuova ADR ne supera una vecchia, aggiorna lo status della vecchia a `superseded`.

**Esempio reale:**
> "Registra la decisione di adottare row-level security PostgreSQL per il tenant isolation invece dei WHERE filter applicativi. Status accepted, deciso oggi."

→ Crea `wiki/synthesis/2026-05-03_decision-postgresql-rls-tenant-isolation.md` con context (rischio bypass tenant via bug applicativo), decision, alternatives considered (filter applicativo, schema-per-tenant), consequences. Aggiorna `index.md` sezione Synthesis.

---

### wiki-audit

**Trigger naturali:**
- "audit wiki"
- "manutenzione vault"
- "trova problemi nella wiki"
- "health check"
- "lint vault"

**Cosa fa:** scansione **read-only** del vault. Riporta: frontmatter mancante, link rotti, note orfane, plans abbandonati, concetti candidati per `concepts/`, entities candidate, tag duplicati, incongruenze cross-dominio (pricing, KPI). **Mai applica fix automatici** — solo report.

**Esempio reale:**
> "Health check completo del vault"

→ Genera report in chat con sezioni Critical/Warning/Info. Esempio output: "3 file senza frontmatter, 7 link rotti (lista), 2 plans `draft` da > 90 giorni (lista), `constraint-programming` candidato per concepts (citato in 4 domini)".

---

### sync-from-pm

**Trigger naturali:**
- "sincronizza con ClickUp"
- "porta su le issue di ClickUp"
- "aggiorna la todolist da ClickUp"
- "sync PM tool"

**Cosa fa:** usa l'MCP ClickUp globale per leggere task del workspace SheetBoss e aggiornare `wiki/operations/clickup-todolist.md` (canonica). Mantiene formato esistente del file. Solo `pull` di default — push solo su richiesta esplicita.

**Esempio reale:**
> "Sincronizza la todolist da ClickUp"

→ Legge struttura workspace via MCP, calcola diff con stato wiki, aggiorna `clickup-todolist.md` mantenendo le sezioni In progress / To do / Backlog / Done. Aggiunge una riga di sync in `log.md`.

---

### brief-stakeholder

**Trigger naturali:**
- "brief per <ruolo>"
- "preparami un summary per <X>"
- "exec brief CEO"
- "onboarding pack per nuovo dev"
- "prepara pitch per investor"

**Cosa fa:** legge le pagine wiki rilevanti per quel ruolo e produce un brief sintetico (TL;DR, key sections, decisions needed, risks, next steps). Default: solo in chat. Su richiesta salva in `wiki/synthesis/YYYY-MM-DD_brief-<ruolo>.md`.

**Esempio reale:**
> "Brief per un CTO advisor che incontro venerdì, focus tecnico, vuole capire l'architettura e i rischi di scaling"

→ Legge `engineering/architecture.md`, `scheduler-engine.md`, `database-schema.md`, `auth-and-security.md`, `synthesis/` (ADR), produce brief 500 parole con sezioni focus su scaling concerns e tech debt.

---

## Flussi che NON sono skill (chiamate dirette)

Alcune cose le fai semplicemente parlando, senza skill:

| Vuoi fare | Come |
|---|---|
| Aggiornare una pagina esistente | "aggiorna `wiki/<dominio>/<pagina>.md` con <info>" — Claude apre, modifica, aggiorna `log.md`. |
| Cercare nel vault | "dove parliamo di <termine>?" — Claude usa Grep e cita le pagine. |
| Risposta a una domanda sulla SaaS | "cosa abbiamo deciso sul pricing?" — modalità QUERY del SYSTEM_PROMPT, cita pagine. |
| Aprire una nota in Obsidian (con MCP attivo) | "apri in Obsidian la nota X" — Claude usa `mcp__obsidian__*`. |
| Generare slide MARP | "fai una presentazione MARP su <argomento>" — Claude crea file in `wiki/presentations/`. |

## Cose da ricordare

- **Lingua dei contenuti**: italiano. Inglese solo per termini tecnici e codice.
- **Mai emoji** nei contenuti wiki (regola SYSTEM_PROMPT).
- **Naming file**: `kebab-case.md`, no prefissi numerici. Plans e brief con prefisso data ISO.
- **Frontmatter sempre obbligatorio**.
- **Una pagina = un argomento** (split sopra ~250 righe con sotto-temi distinti).
- **Niente duplicazione cross-dominio**: una sola pagina canonica per fatto, le altre la linkano.
- **Hooks globali disabilitati** in questo vault: niente auto-commit. Decidi tu quando committare.
