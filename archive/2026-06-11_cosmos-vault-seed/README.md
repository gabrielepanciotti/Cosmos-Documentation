# Cosmos Vault — Secondo Cervello

Vault Obsidian per la conoscenza permanente del SaaS Cosmos.
Letto da Claude Code come contesto persistente di progetto.

## Struttura

- `00_Inbox/` — cattura rapida, da smistare
- `01_Prodotto/` — vision, personas, roadmap, pricing, UX
- `02_Tech/` — architettura, solver, DB, deploy (link a `Cosmos/.claude/docs/`)
- `03_Brand/` — identità, landing, marketing, content
- `04_Legal-Ops/` — GDPR, T&C, SLA, incident, compliance
- `05_Clienti/` — onboarding, feedback, supporto, case study
- `06_Giornaliero/` — session log per giorno (`YYYY-MM-DD.md`)
- `07_Decisioni/` — ADR (tech) + PDR (prodotto)
- `08_Research/` — competitor, interviste, validation
- `09_MOCs/` — Maps of Content navigabili
- `_templates/` — template per note atomiche
- `_meta/` — convenzioni, naming, tag

## Regola aurea

- **Info volatile / knowledge work** → qui (decisioni, feedback, learning)
- **Documentazione autoritativa del codice** → resta in `C:/srv/Cosmos/.claude/docs/`
- Il vault **linka**, non copia.

## Come si usa con Claude Code

Dal progetto `C:/srv/Cosmos/`:

1. `/buongiorno` — carica contesto vault + stato ClickUp + GitHub, crea daily
2. Durante la sessione: Claude legge/scrive nel vault
3. `/chiudi` — intervista 5 domande, consolida daily, commit+push

## Pattern replicabile

Stessa ricetta per altri progetti (es. ComUnity):
- vault dati in `C:/srv/<nome>-vault/`
- comandi in `<repo>/.claude/commands/buongiorno.md` + `chiudi.md`

## Sync

Git repo privato su GitHub. Commit automatico a fine `/chiudi`.
Vedi `_meta/convenzioni.md` per naming, tag, link style.
