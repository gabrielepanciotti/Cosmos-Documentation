---
tags: [meta, flussi, playbook]
created: 2026-05-03
sources: ""
---

# Flussi SaaS — Playbook delle situazioni ricorrenti

Procedure passo-passo per le situazioni più frequenti gestite da questa wiki. Ogni flusso indica: trigger umano, skill/comandi Claude da usare, output atteso, follow-up.

---

## 1. Decidere un'architettura nuova → ADR

**Quando**: stai per scegliere fra opzioni tecniche con conseguenze a lungo termine (DB engine, multi-tenancy strategy, hosting region, framework migration).

**Procedura**:
1. Discuti l'opzione con Claude in chat aperta (non skill). Esplora alternative.
2. Quando hai una direzione, dì: **"registra ADR per <decisione>"** → attiva `adr-writer`.
3. Claude crea `wiki/synthesis/YYYY-MM-DD_decision-<titolo>.md` con context, decision, consequences, alternatives.
4. Status iniziale: `proposed` se non sei sicuro, `accepted` se è già decisa.
5. Linka l'ADR dalle pagine engineering impattate.
6. Se l'ADR ne supera una precedente, Claude aggiorna lo status della vecchia.

**Output**: 1 file ADR + voce in `index.md` (sezione Synthesis) + log.

---

## 2. Pianificare una feature → plan in product/plans/

**Quando**: hai un'idea di feature concreta da implementare nelle prossime settimane.

**Procedura**:
1. Dì: **"scrivi una spec per <feature>, area <builder/scheduler/auth/...>"** → attiva `feature-spec-capture`.
2. Claude chiede info mancanti (titolo, owner, target release, status).
3. Crea `wiki/product/plans/YYYY-MM-DD-<titolo>.md` con sezioni Goal/Architecture/Tasks/Open Questions/Out of Scope/Risks.
4. Se la feature ha dipendenze tecniche strutturali, valuta se serve anche un ADR (vedi flusso 1).
5. Linka il plan da `wiki/product/features.md` (catalogo) e `wiki/product/roadmap.md`.

**Output**: 1 file plan + voce in `index.md` → Product → plans/ + log.

**Follow-up**: quando la feature inizia, cambia `status:` da `draft` → `in-progress`. Quando completata, `shipped`. Se cancellata, `abandoned`.

---

## 3. Gestire incidente → runbook (futuro) → postmortem → action items

**Quando**: c'è stato un incidente in produzione (downtime, data corruption, security event).

**Procedura immediate (sul momento)**:
1. Risolvi l'incidente (questa wiki non aiuta nella mitigazione live — il codice vive in `C:/srv/SheetBoss`).
2. Annota timeline grezza: ora inizio, ora fine, cosa hai fatto. Anche su un foglio.

**Procedura post-mortem (entro 48h)**:
1. Dì: **"postmortem dell'incidente <X> di <data>, severity <SEV1/2/3>, durata <N> minuti"** → attiva `postmortem-writer`.
2. Claude chiede info mancanti (servizi impattati, root cause anche provvisoria).
3. Crea `wiki/engineering/incidents/YYYY-MM-DD-<titolo>.md` (la prima volta crea anche cartella + README).
4. Riempi insieme a Claude: timeline dettagliata, contributing factors, action items con owner+due+priority.

**Follow-up**:
- Le **action items** dovrebbero diventare task ClickUp. Dì: **"crea le action items come task ClickUp"** → usa MCP ClickUp.
- Mensilmente, audit dei postmortem aperti: dì **"audit postmortem"** o usa il check 9 di `wiki-audit`.

---

## 4. Onboarding new hire (dev / sales)

**Quando**: nuova persona entra nel team.

**Procedura**:
1. Dì: **"brief per nuovo dev"** o **"onboarding pack per nuova hire sales"** → attiva `brief-stakeholder`.
2. Claude legge le pagine pertinenti (engineering tutto + agent-guide per dev; sales/customers/marketing per sales).
3. Genera brief con TL;DR, link alle pagine da leggere in ordine, cosa fare nei primi 7 giorni.
4. Salva in `wiki/synthesis/YYYY-MM-DD_brief-<dev|sales>-onboarding.md` (chiedi a Claude di salvarlo, non solo chat).
5. Manda il file alla persona (export markdown o link al vault se ha accesso).

**Follow-up**: dopo 1 settimana, chiedi feedback alla persona su cosa mancava o era poco chiaro → aggiorna le pagine sorgente nel vault.

---

## 5. Preparare exec review / pitch investor

**Quando**: hai una call con investor, advisor, partner o board (futuro).

**Procedura**:
1. Dì: **"brief per investor, occasione <prima call seed | DD update | follow-up>"** → attiva `brief-stakeholder` con ruolo investor.
2. Claude attinge a vision, business model, unit economics, roadmap, team, funding plan, trademark/innovative startup status.
3. Riceve TL;DR + sezioni focus + decisioni/input richiesti + rischi + next steps.
4. Se serve formato slide: **"converti in MARP, salva in wiki/presentations/"** — Claude crea file MARP.
5. Itera su sezioni specifiche se vuoi enfatizzare X o tagliare Y.

**Follow-up**: dopo la call, registra in `wiki/synthesis/YYYY-MM-DD_call-<chi>.md` cosa hanno chiesto, cosa hai promesso, e nuovi input/feedback.

---

## 6. Refactoring grosso → ADR + plan + migration plan

**Quando**: stai per fare un cambio strutturale (es. Flask → FastAPI, monolite → microservizi, JWT localStorage → httpOnly cookies).

**Procedura**:
1. **ADR** prima di tutto (flusso 1): perché, alternatives, consequences. Status: `proposed`.
2. Discuti con un advisor / dormi sopra alla decisione. Se confermi, ADR → `accepted`.
3. **Plan** (flusso 2) per l'implementazione concreta: tasks, owner, target release.
4. Se è una migrazione che tocca dati: aggiungi sezione "Migration plan" nel plan con: backup strategy, rollback plan, downtime atteso, comunicazione utenti.
5. Aggiorna `wiki/engineering/<area>.md` quando il refactoring è shipped (status del plan → `shipped`).

**Cosa NON fare**: iniziare a scrivere codice prima di ADR + plan. Per refactor grossi, decisione e plan vengono prima.

---

## 7. Customer escalation / feedback strutturato

**Quando**: un cliente (o lead in pilot) segnala un problema serio o dà feedback significativo.

**Procedura**:
1. Apri `wiki/customers/<azienda>.md` (se esiste). Se non esiste, crealo manualmente con frontmatter customer profile (vedi schema in `CLAUDE.md`).
2. Aggiungi sezione "Feedback / escalation log" con data, descrizione, impact, azione presa.
3. Se il problema è strutturale (multipli clienti potenzialmente impattati): crea un **plan** (flusso 2) per il fix.
4. Se richiede una decisione architetturale: crea un **ADR** (flusso 1).
5. Se è un incidente: crea un **postmortem** (flusso 3) anche se l'impatto è solo su un cliente.

**Cross-link obbligatorio**: il customer profile deve linkare il plan/ADR/postmortem creati. E viceversa.

---

## 8. Release nuova versione → changelog + comm

**Quando**: stai per pubblicare una nuova versione del prodotto (anche pre-launch, internal release).

**Procedura**:
1. Apri (o crea) `wiki/product/changelog.md` (oggi non esiste — il primo crea il file).
2. Aggiungi sezione `## vX.Y — YYYY-MM-DD` con: features added, bug fixes, breaking changes, migration notes.
3. Per ogni feature: linka il plan (flusso 2) corrispondente.
4. **Comunicazione interna**: aggiorna `wiki/operations/clickup-todolist.md` chiudendo i task relativi.
5. **Comunicazione esterna** (quando avrai utenti reali): crea email/in-app notification draft in `wiki/marketing/`.

**Skill futura**: se diventa frequente, valuta una skill `release-changelog`.

---

## 9. Audit qualità wiki — mensile

**Quando**: mensilmente, oppure prima di un'iniziativa che richiede wiki pulita (es. onboarding nuovo dev, due diligence).

**Procedura**:
1. Dì: **"health check del vault"** → attiva `wiki-audit`.
2. Ricevi report Critical/Warning/Info.
3. Decidi cosa fixare (Claude **non fixa automaticamente**).
4. Fix critical (link rotti, frontmatter mancante, incongruenze cross-dominio): puoi chiedere a Claude di applicarli interattivamente uno alla volta.
5. Warning (orfane, plans abbandonati): valuta caso per caso.
6. Info (concetti candidati, README mancanti): backlog di miglioramenti, non urgente.

**Cadence consigliata**: prima domenica del mese. Setup automatico (futuro): potresti usare la skill `loop` per ricordartelo.

---

## 10. Sync con tool esterni

### ClickUp (PM tool)

- **Trigger**: "sincronizza con ClickUp" → attiva `sync-from-pm`.
- **Frequenza**: settimanale (ogni lunedì mattina, prima della pianificazione).
- **Risultato**: `wiki/operations/clickup-todolist.md` aggiornata.

### Obsidian (via MCP, dopo setup)

- **Trigger**: "apri in Obsidian la nota X", "esegui command palette: rebuild backlinks".
- **Quando**: per azioni rapide nell'app, non per scrittura (per quella usa Read/Write/Edit).

### Tool futuri da considerare

- **Linear/Jira**: solo se migri da ClickUp.
- **Notion**: NO, sostituirebbe Obsidian.
- **GitHub Issues** (per il codice in `C:/srv/SheetBoss`): tracciato lì, non qui. La wiki è doc, non issue tracker.
- **Stripe/Recurly** (quando avrai billing): sync customer profile + MRR via MCP custom (skill futura).
- **Sentry/observability** (quando avrai prod): incident creation automatica → kick-off skill `postmortem-writer`.

---

## Convenzioni trasversali

- **Frequenza commit**: dopo ogni sessione significativa (non auto). Messaggio commit denso: `wiki: <area> — <cambiamento>`.
- **Pull prima di lavorare**: se Obsidian Sync è attivo + git è attivo, attento a conflitti. Convenzione: prima git pull, poi modifica.
- **Linguaggio in chat**: italiano per parlare con Claude, inglese per identificatori e codice.
- **Quando in dubbio sul dominio**: chiedi a Claude **"in quale dominio va X?"** invece di indovinare.
- **Quando in dubbio sulla canonicità**: chiedi **"qual è la pagina canonica per X?"** — Claude consulta `index.md`.
