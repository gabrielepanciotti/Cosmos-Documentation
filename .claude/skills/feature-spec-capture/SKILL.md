---
name: feature-spec-capture
description: Use when the user wants to write a feature spec, plan, or RFC for SheetBoss. Triggers on "scrivi spec per X", "feature spec X", "piano per Y", "nuova feature Z", "RFC su X", "plan per Y". Crea una nota in wiki/product/plans/ con naming YYYY-MM-DD-titolo.md, frontmatter completo (status, owner opzionale, target_release opzionale), sezioni standard editoriali (Goal, Architecture, Tasks, Open Questions, Out of Scope, Risks), wikilinks verso pagine product/engineering rilevanti. Aggiorna index.md e log.md.
---

# feature-spec-capture — Plan/spec di feature

Crea un nuovo plan/feature spec per SheetBoss seguendo la convenzione esistente in `wiki/product/plans/`.

## Quando partire

Trigger naturali (italiano):
- "scrivi una spec per <feature>"
- "scrivi un plan per <feature>"
- "feature spec <nome>"
- "RFC su <argomento>"
- "piano implementativo per <X>"
- "nuova feature: <nome>"

## Cosa fare (ordine)

### 1. Capire cosa scriviamo

Se mancano informazioni chiave, **chiedi all'utente** in un solo turno:
- **Titolo breve** (4-6 parole, in inglese se segue convenzione plans esistenti)
- **Goal** (1 frase: cosa cambia per l'utente o per il sistema)
- **Area tecnica** (builder, scheduler, auth, frontend, deployment, ecc.)
- **Stato iniziale** (draft / approved)
- **Owner** (di solito Gabriele, ma chiedi se diverso)
- **Target release** (opzionale, vX.Y se noto)

Se l'utente dice "improvvisa, sai abbastanza", procedi con quello che hai.

### 2. Costruire il path

`wiki/product/plans/YYYY-MM-DD-<titolo-kebab>.md`

- Data = oggi (ISO).
- Titolo in kebab-case, in inglese (segue convenzione esistente: `2026-03-15-builder-redesign.md`, `2026-03-16-published-schedules.md`).

### 3. Verificare che non esista già

Cerca con `Glob wiki/product/plans/*<keyword>*.md`. Se esiste pagina simile, **chiedi se aggiornare quella esistente** invece di crearne una nuova.

### 4. Verificare wikilinks utili

Cerca pagine pertinenti da linkare:
- `wiki/product/features.md` (catalogo funzionalità)
- `wiki/product/roadmap.md`
- `wiki/engineering/<area>.md` (architecture, scheduler-engine, frontend, ecc.)
- Altri plan correlati in `wiki/product/plans/`

### 5. Scrivere la nota

Frontmatter:

```yaml
---
tags: [product, plans, <area-tecnica>]
created: YYYY-MM-DD
status: draft
owner: <nome se fornito>
target_release: <vX.Y se fornito>
sources: ""
---
```

Corpo (italiano per i contenuti narrativi, inglese per identificatori e codice):

```markdown
# <Titolo Plan>

**Goal**: <1 frase chiara su cosa cambia e perché conta>

**Architecture**: <2-4 frasi sull'approccio tecnico, componenti coinvolti, file principali>

**Wikilinks**: [[../features]] · [[../../engineering/<area>]] · [[YYYY-MM-DD-altro-plan-correlato]]

---

## Tasks

### Chunk 1: <gruppo logico>

**Task 1.1: <descrizione>** (frontend|backend|full-stack, [in]dipendente)
- File: `<path>`
- Azione: <cosa fa>
- Dipendenze: <task X.Y oppure "nessuna">

**Task 1.2: ...**

### Chunk 2: ...

---

## Open Questions

- [ ] <decisione da prendere prima di partire>
- [ ] <input richiesto da utente/cliente>

## Out of Scope

- <cosa NON facciamo in questo plan, esplicito>

## Risks

- **<categoria>**: <rischio specifico> — mitigazione: <come>
```

### 6. Aggiornare index e log

**`wiki/index.md`**: aggiungi sotto la sezione **plans/** del dominio Product:

```
  - [[product/plans/YYYY-MM-DD-<titolo-kebab>]]
```

**`wiki/log.md`**: aggiungi una riga in cima alla tabella o lista (formato esistente del file):

```
- YYYY-MM-DD — EDIT — Creato plan `product/plans/YYYY-MM-DD-<titolo>.md` (status: draft)
```

### 7. Riassumere all'utente

In 2-3 righe:
- Path del file creato
- Status iniziale
- Open questions ancora da risolvere (se l'utente non le ha già coperte)
- Suggerisci prossimo step (es. "vuoi che apra la nota in Obsidian via MCP?")

## Cose da NON fare

- **Mai** creare il plan in una cartella diversa da `wiki/product/plans/`.
- **Mai** usare prefissi numerici tipo `01-`, `Plan-001-`. Solo data ISO.
- **Mai** scrivere in inglese il corpo se l'utente non lo richiede esplicitamente — la convenzione è italiano per contenuti narrativi.
- **Mai** dimenticare l'aggiornamento di `index.md` e `log.md`.
- **Mai** scrivere emoji nei contenuti (regola SYSTEM_PROMPT).
- **Mai** committare automaticamente: l'utente decide quando.
