---
tags: [meta, schema]
created: 2026-04-25
sources: "[[../SYSTEM_PROMPT]]"
---

# Schema — Istruzioni operative dell'agente

Copia operativa del system prompt. Riferimento per la manutenzione della wiki.

---

## 1. Struttura delle directory

- `/raw` — Documenti originali (PDF, ritagli web, immagini, CSV). **Mai modificare.**
- `/wiki` — Directory principale della conoscenza compilata.
- `/wiki/concepts` — Note atomiche su concetti chiave estratti dai testi.
- `/wiki/entities` — Profili di persone, organizzazioni o strumenti specifici.
- `/wiki/synthesis` — Risposte a query complesse e analisi cross-documentali.
- `/wiki/presentations` — Output formattati come slide per il plugin MARP.

## 2. File di sistema core

Sempre aggiornati nella root di `/wiki`:
- `index.md` — Mappa logica. Link a tutte le pagine, organizzate per dominio.
- `log.md` — Registro cronologico delle operazioni.
- `schema.md` — Questo file.

## 3. Modalità operative

### A. INGEST
Quando arrivano nuovi file in `/raw`:
1. Leggi i file grezzi e crea un riassunto strutturato.
2. Estrai entità e concetti.
3. Crea/aggiorna file `.md` in `/wiki/concepts` o `/wiki/entities`.
4. Inserisci backlink verso i file originali e tra le pagine wiki con `[[Nome Pagina]]`.
5. Aggiorna `index.md` e `log.md`.

### B. QUERY
Quando arriva una domanda:
1. **Non** usare conoscenza generale se non per contesto. Consulta prima `index.md`.
2. Leggi i file `.md` pertinenti in `/wiki`.
3. Naviga i link interni per trovare informazioni correlate.
4. Produci risposta citando le fonti locali. Se richiesto, output in formato MARP.
5. Salva l'analisi in `/wiki/synthesis` per accumulare conoscenza.

### C. LINT (Health Check)
1. Identifica **pagine orfane** (senza link in entrata).
2. Trova **concetti candidati** (parole citate spesso senza pagina dedicata).
3. Correggi link interrotti o incongruenze.
4. Suggerisci nuove connessioni logiche.

## 4. Formattazione (stile Obsidian)

Frontmatter YAML obbligatorio in ogni file:

```yaml
---
tags: [tag1, tag2]
created: YYYY-MM-DD
sources: "[[Nome_File_In_Raw]]"
---
```

- Wikilinks `[[Nome Pagina]]` per tutti i collegamenti interni.
- Stile asciutto, tecnico, denso.

---

## Note operative

- **Datazione**: usare sempre date assolute (ISO `YYYY-MM-DD`), mai relative.
- **Naming pagine**: `kebab-case-breve.md` per file, `Nome Leggibile` nel titolo H1 e nei wikilink.
- **Atomicità**: una pagina = un concetto. Se una pagina cresce oltre ~200 righe e copre più temi, spezzala.
