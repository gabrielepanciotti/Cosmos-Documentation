---
tags: [meta, log]
created: 2026-04-25
sources: ""
---

# Log — Registro operazioni

Formato: `YYYY-MM-DD HH:MM | MODALITÀ | descrizione | file toccati (N)`

---

## 2026-04-25

- `2026-04-25 18:30 | INIT | Creata struttura vault Karpathy (/raw, /wiki, /wiki/{concepts,entities,synthesis,presentations}) | 8 file`
- `2026-04-25 19:00 | REDESIGN | Ristrutturato vault da Karpathy-style (raw-driven) a KB SaaS editoriale per dominio. Aggiunti 9 domini (product, engineering, sales, marketing, operations, finance, legal, people, customers). Riscritti SYSTEM_PROMPT, README, wiki/index, wiki/schema. | 4 file`
- `2026-04-25 19:15 | MIGRATE | Migrati 19 file da business/ + docs/ a wiki/<dominio>/. Aggiunto frontmatter YAML a tutti. Spezzato 05-team-and-operations.md in wiki/people/team.md + wiki/operations/operations.md. | 19 file`
- `2026-04-25 19:30 | ARCHIVE | Snapshot read-only dei file pre-ristrutturazione in archive/2026-04-25_pre-restructure/ (estratto da commit de6b3a6) | 21 file`
