---
tags: [meta, raw]
created: 2026-04-25
---

# /raw — Documenti originali

Cartella di **ingest grezzo**. Qui finiscono i documenti originali così come arrivano:
PDF, ritagli web, screenshot, CSV, dump di chat, email esportate, trascrizioni.

## Regole
- **NON modificare mai** i file in questa cartella. Sono la *single source of truth*.
- I file qui dentro sono fonti per le pagine in `/wiki`. Le pagine wiki devono linkarli con `sources:` nel frontmatter.
- Se un documento contiene errori, **non correggerli qui** — annota la correzione nella pagina wiki che ne deriva.

## Convenzione di naming
`YYYY-MM-DD_descrizione-breve.ext` — la data è quella di **ingest**, non quella del documento.
Esempi:
- `2026-04-25_pitch-investitori-v3.pdf`
- `2026-04-25_intervista-cliente-acme.txt`
- `2026-04-25_screenshot-dashboard-grafana.png`
