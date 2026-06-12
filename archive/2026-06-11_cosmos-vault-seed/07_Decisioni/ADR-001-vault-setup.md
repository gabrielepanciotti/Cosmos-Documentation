---
id: ADR-001
date: 2026-04-17
status: accepted
type: adr
tags: [adr, meta, vault]
---

# ADR-001: Setup Cosmos Vault

## Contesto
Cosmos genera knowledge work continuo (decisioni di prodotto, tech, feedback, learning) che oggi resta in chat e messaggi volatili. Senza un posto permanente:
- le decisioni si ripetono,
- il razionale si perde,
- i nuovi collaboratori (o AI agent) non hanno contesto storico.

IT-Vault (`C:/srv/it-vault`) risolve questo problema per l'IT interno VUS COM. Cosmos, essendo un prodotto SaaS con vita propria, merita il suo vault dedicato.

## Decisione
Creare `C:/srv/cosmos-vault/`, repo Git privato su GitHub, con struttura MECE a 5 pilastri SaaS (Prodotto / Tech / Brand / Legal-Ops / Clienti) + aree trasversali (Giornaliero, Decisioni, Research, MOC, Inbox).

I comandi `/buongiorno` e `/chiudi` vivono **locali** in `C:/srv/Cosmos/.claude/commands/`, scopati al progetto.

## Conseguenze
### Positive
- Knowledge permanente, versionata, cercabile in Obsidian.
- Separazione netta: `.claude/docs/` = codice, vault = decisioni/feedback/research.
- Pattern replicabile a ComUnity con solo cambio path.
- Comandi locali → zero collisione con IT-Vault.

### Negative / trade-off
- Un vault in più da aprire in Obsidian.
- Disciplina richiesta per popolarlo (mitigato da `/chiudi` che forza 5 domande).
- Bootstrap iniziale (~1h) per i file seed.

## Alternative considerate
1. **Sottocartella di IT-Vault** (`it-vault/02_Progetti/Cosmos/`) — scartata: Cosmos è SaaS commerciale, non IT interno.
2. **Cartella dentro il repo progetto** (`Cosmos/vault/`) — scartata: inquina il repo, mischia knowledge e codice.
3. **Solo `.claude/docs/` del progetto** — insufficiente: non adatto a feedback cliente, decisioni di prodotto, research.

## Link
- Spec: `C:/srv/Cosmos/docs/superpowers/specs/2026-04-17-cosmos-vault-design.md`
- Piano: `C:/srv/Cosmos/docs/superpowers/plans/2026-04-17-cosmos-vault-implementation.md`
- [[09_MOCs/Home]]
- IT-Vault reference: `C:/srv/it-vault/README.md`
