---
tags: [meta]
type: nota
---

# Convenzioni del Vault Cosmos

## Naming
- **Cartelle**: numero prefisso + PascalCase (`02_Tech`, `07_Decisioni`)
- **File note**: `kebab-case.md` (es. `solver-greedy-scelta.md`)
- **ADR**: `ADR-NNN-titolo-breve.md` (numero progressivo, 3 cifre)
- **PDR**: `PDR-NNN-titolo-breve.md` (numero progressivo, 3 cifre)
- **Daily**: `YYYY-MM-DD.md` (es. `2026-04-17.md`)
- **Feedback cliente**: `YYYY-MM-DD-<slug>.md` in `05_Clienti/feedback/`
- **MOC**: `Home.md` dentro ogni cartella principale

## Frontmatter obbligatorio
Ogni nota ha un frontmatter YAML con almeno:
- `tags: [categoria1, categoria2]`
- `type: moc | daily | adr | pdr | feature | feedback | incident | processo | progetto | nota`

## Tag standard
- `#moc` — Maps of Content
- `#daily` — session log
- `#adr` — architectural decision record (tech)
- `#pdr` — product decision record
- `#feature` — feature work stream
- `#feedback` — segnale da utente/stakeholder
- `#incident` — incident / postmortem
- `#processo` — SOP
- `#inbox` — da smistare
- `#tech` `#prodotto` `#brand` `#legal-ops` `#clienti` — pilastro di appartenenza

## Link style
- **Wiki-link interni**: `[[09_MOCs/Home]]` (preferito in Obsidian)
- **Link esterni**: `[nome](https://...)` (solo per URL esterni)
- **Riferimenti a codice**: `file_path:line_number` (es. `backend/app/solver/engine.py:42`)
- **Link a `.claude/docs/` del progetto**: path assoluto `C:/srv/Cosmos/.claude/docs/<file>.md` (NON copiare il contenuto)

## Regola aurea: vault vs `.claude/docs/`
- **Info volatile / knowledge work** → vault (decisioni, feedback, learning, research)
- **Documentazione autoritativa sul codice** → `C:/srv/Cosmos/.claude/docs/` (architecture, database, api, deployment)
- Il vault linka i docs del progetto, non li duplica.

## MECE
Prima di creare una cartella/nota, chiediti:
- **Mutually Exclusive**: si sovrappone a qualcos'altro? → rifai la tassonomia
- **Collectively Exhaustive**: insieme alle sorelle copre tutto il dominio?

## Pilastri (mapping con ClickUp)
| Cartella | ClickUp list | Scope |
|----------|--------------|-------|
| `02_Tech/` | `1. Tech` | Codice, solver, infra |
| `04_Legal-Ops/` | `2. Legal` + `4. Ops` | Compliance + operations |
| `03_Brand/` | `3. Brand` | Identità, marketing |
| `01_Prodotto/` | — | Vision/roadmap (solo vault) |
| `05_Clienti/` | — | Feedback, supporto |

## Orfani
File non linkati da nessuno = da riparare o archiviare.
Controllo periodico con grafo Obsidian (sidebar → Graph view).
