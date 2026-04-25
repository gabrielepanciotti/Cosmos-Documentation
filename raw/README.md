---
tags: [meta, raw]
created: 2026-04-25
---

# /raw — Allegati esterni ricevuti

Cartella per **materiali esterni** ricevuti: PDF, screenshot, interviste, dump di chat, slide di competitor, email esportate, CSV.

> **Nota di design**: questa NON è la cartella centrale del vault (come sarebbe in un vault Karpathy classico). La KB SheetBoss è **editoriale di prima parte**: la conoscenza viene scritta direttamente in `/wiki`. `/raw` ospita solo allegati che servono come fonte per pagine wiki specifiche.

## Regole
- **NON modificare mai** i file qui dentro. Sono single source of truth per le citazioni.
- Le pagine `/wiki` che derivano da un raw lo citano nel `sources:` del frontmatter: `sources: "[[../raw/2026-04-25_intervista-acme]]"`.

## Convenzione di naming
`YYYY-MM-DD_descrizione-breve.ext` — la data è quella di **ingest**, non quella del documento.
Esempi:
- `2026-04-25_pitch-investitori-v3.pdf`
- `2026-04-25_intervista-cliente-acme.txt`
- `2026-04-25_screenshot-dashboard-grafana.png`
