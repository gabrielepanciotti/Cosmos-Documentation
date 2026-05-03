---
name: adr-writer
description: Use when the user wants to register an architectural decision for SheetBoss. Triggers on "ADR per X", "decisione architetturale su Y", "registra decisione Z", "scrivi ADR", "decision record per X". Crea una nota in wiki/synthesis/ (cartella decisioni cross-dominio) con naming YYYY-MM-DD_decision-titolo-kebab.md, frontmatter ADR-style (status, deciders, supersedes opzionale), formato Michael Nygard (Context, Decision, Consequences, Alternatives Considered), wikilinks alle pagine engineering/product impattate. Mantiene un indice cronologico in wiki/synthesis/.
---

# adr-writer — Architecture Decision Record

Registra una decisione architetturale (o di prodotto/business strutturale) seguendo il formato Michael Nygard adattato al vault SheetBoss. Le decisioni vivono in `wiki/synthesis/` (la cartella già definita per "analisi cross-dominio, decisioni") con naming `YYYY-MM-DD_decision-<titolo-kebab>.md`.

## Quando partire

Trigger naturali (italiano):
- "ADR per <X>"
- "decisione architetturale su <Y>"
- "registra decisione <Z>"
- "scrivi ADR"
- "decision record per <X>"

## Cosa fare (ordine)

### 1. Capire la decisione

Chiedi all'utente in un solo turno se manca:
- **Titolo decisione** (5-8 parole, descrittivo: "Adottare PostgreSQL row-level security per tenant isolation")
- **Status iniziale**: `proposed` (in discussione) | `accepted` (decisa) | `superseded` (rimpiazzata da altra) | `rejected` (valutata e scartata)
- **Deciders** (chi prende/ha preso la decisione — di solito Gabriele, eventualmente con advisor)
- **Context**: il problema o la forza che richiede una decisione (3-5 frasi)
- **Decision**: la scelta presa (1-2 frasi nette)
- **Consequences**: cosa diventa più facile / più difficile (positive + negative)
- **Alternatives considered**: almeno 2 alternative valutate e perché scartate
- **Supersedes** (opzionale): ID di una ADR precedente rimpiazzata

### 2. Path

`wiki/synthesis/YYYY-MM-DD_decision-<titolo-kebab>.md`

- Naming: data oggi + underscore + `decision-` + titolo kebab.
- Esempio: `2026-05-03_decision-postgresql-rls-tenant-isolation.md`.
- L'underscore separa data e titolo (segue convenzione `synthesis/` definita in CLAUDE.md).

### 3. Verificare ADR esistenti

`Glob wiki/synthesis/*decision*.md`. Se esiste decisione su tema correlato:
- Se la nuova **rimpiazza** una vecchia: imposta `supersedes:` nella nuova e cambia status della vecchia a `superseded` (con link forward alla nuova).
- Se la nuova è **complementare**: linkale entrambe nel campo "Riferimenti".

### 4. Identificare wikilinks impattati

Cerca con `Grep` nelle aree pertinenti:
- `wiki/engineering/*.md` — se la decisione tocca architecture, db, api, scheduler, auth, deployment
- `wiki/product/*.md` — se tocca scope, features, roadmap
- `wiki/legal/*.md` — se tocca compliance, GDPR, IP
- `wiki/finance/*.md` — se tocca pricing, business model

Linkale nella sezione "Riferimenti".

### 5. Scrivere la nota

Frontmatter:

```yaml
---
tags: [synthesis, decision, <area: architecture|product|legal|finance|...>]
created: YYYY-MM-DD
status: proposed | accepted | superseded | rejected
deciders: [<nome1>, <nome2>]
supersedes: "[[synthesis/YYYY-MM-DD_decision-precedente]]"   # opzionale, rimuovi se non applicabile
sources: ""
---
```

Corpo (italiano per i contenuti, inglese per identificatori tecnici):

```markdown
# Decision: <Titolo>

**Status**: <proposed | accepted | superseded | rejected>
**Date**: YYYY-MM-DD
**Deciders**: <nomi>

---

## Context

<3-5 frasi: qual è il problema, le forze in gioco, i vincoli (tecnici, legali, di business). Cosa ci ha spinto a prendere una decisione adesso. Riferimenti a pagine wiki esistenti se utili.>

## Decision

<1-2 frasi nette: cosa abbiamo deciso. Verbo al presente: "Adottiamo X", "Usiamo Y", "Non implementiamo Z".>

## Consequences

### Positive

- <conseguenza 1>
- <conseguenza 2>

### Negative

- <conseguenza 1 — anche tradeoff accettati>
- <conseguenza 2>

### Neutral / Da monitorare

- <effetto da osservare nel tempo>

## Alternatives Considered

### Alternative 1: <nome>

<descrizione, perché scartata>

### Alternative 2: <nome>

<descrizione, perché scartata>

### Alternative N: ...

## Implementation Notes

<facoltativo: come la decisione viene messa in pratica, plan o ADR follow-up necessari>

## Riferimenti

- [[../engineering/<pagina-impattata>]]
- [[../product/<pagina-impattata>]]
- Plan correlato: [[../product/plans/YYYY-MM-DD-titolo]]
- Issue ClickUp: <id se tracciato>
- Discussione esterna: <link se rilevante>
```

### 6. Aggiornare index e log

**`wiki/index.md`** — sotto la sezione **Synthesis** (oggi vuota), aggiungi:

```markdown
### Synthesis
- [[synthesis/YYYY-MM-DD_decision-<titolo>]] — <status> — <riassunto in 1 riga>
```

Se la decisione **superseda** una precedente, aggiorna anche la voce della precedente con `~~strikethrough~~` e link forward.

**`wiki/log.md`**:

```
- YYYY-MM-DD — EDIT — ADR `synthesis/YYYY-MM-DD_decision-<titolo>.md` (status: <status>)
```

### 7. Aggiornare l'ADR superato (se applicabile)

Se questa nuova ADR ne supera una vecchia:
1. Apri il file vecchio.
2. Cambia `status:` in `superseded`.
3. Aggiungi nel frontmatter: `superseded_by: "[[synthesis/YYYY-MM-DD_decision-nuovo]]"`.
4. In cima al corpo aggiungi un callout:
   ```markdown
   > [!warning] Superseded
   > Questa decisione è stata sostituita da [[YYYY-MM-DD_decision-nuovo]] il YYYY-MM-DD.
   ```

### 8. Riassumere all'utente

In 2-3 righe:
- Path ADR creato
- Status
- ADR rimpiazzata (se applicabile)
- Pagine wiki impattate da aggiornare con link forward (se l'utente conferma)

## Cose da NON fare

- **Mai** mettere ADR fuori da `wiki/synthesis/`.
- **Mai** usare prefisso `ADR-NNNN` numerico — la convenzione qui è data ISO (più informativa).
- **Mai** scrivere decisioni "nascoste" senza Context e Alternatives — sono il vero valore di un ADR.
- **Mai** cambiare status di una ADR esistente senza dire perché (aggiorna il log).
- **Mai** committare automaticamente.
