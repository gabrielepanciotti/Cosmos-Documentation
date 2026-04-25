---
tags: [meta, schema]
created: 2026-04-25
sources: "[[../SYSTEM_PROMPT]]"
---

# Schema — Istruzioni operative dell'agente

Copia operativa del [[../SYSTEM_PROMPT]]. Riferimento rapido per la manutenzione della KB.

---

## Struttura

```
/raw                  Allegati esterni ricevuti (immutabili)
/wiki/<dominio>/      Conoscenza editoriale per dominio
/wiki/{concepts,entities,synthesis,presentations}  Trasversali
/wiki/{index,log,schema}.md  File di sistema
```

**9 domini operativi**: product, engineering, sales, marketing, operations, finance, legal, people, customers.

## Modalità

| Modalità | Quando | Output |
|---|---|---|
| **EDIT** | Scrivere/aggiornare conoscenza interna | Pagina wiki nuova o aggiornata + voce in `index.md` + riga in `log.md` |
| **INGEST** | Documenti esterni in `/raw` | Pagine wiki che citano il raw nel `sources:` del frontmatter |
| **QUERY** | Domanda dell'utente | Risposta citando pagine wiki + eventuale `synthesis/YYYY-MM-DD_*.md` |
| **LINT** | Su richiesta "health check" | Report orfane/concetti candidati/link rotti/incongruenze |

## Frontmatter obbligatorio

```yaml
---
tags: [dominio, sotto-tema]
created: YYYY-MM-DD
sources: ""           # o "[[../raw/file]]" o "[[../wiki/altra-pagina]]"
---
```

## Regole rapide

- Una pagina = un argomento. > 250 righe → spezza.
- Naming `kebab-case.md`. No numeri prefisso.
- Date ISO `YYYY-MM-DD`.
- Wikilinks `[[nome-pagina]]` per ogni riferimento interno.
- Italiano per i contenuti, inglese per termini tecnici.
- Una sola pagina canonica per ogni fatto. Le altre la linkano.

## Quando chiedere all'utente

- Dominio ambiguo (può andare in 2+ aree).
- Conflitto fra fonti.
- Ristrutturazione significativa (più di 5 file toccati).
- Pagina che contraddice quanto già scritto altrove.
