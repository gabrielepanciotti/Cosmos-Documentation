---
type: nota
tags: [moc, prodotto, vision]
---

# Cosmos — Vision

> SaaS multi-tenant per lo scheduling turni con constraint solver.
> Trasforma il caos della pianificazione turni in un output deterministico che rispetta vincoli hard e ottimizza soft.

## Problema
La pianificazione dei turni in aziende con attività articolate (sanità, ristorazione, retail, servizi) è oggi fatta a mano o con Excel: lenta, soggetta a errore, difficile da ottimizzare, non verifica vincoli contrattuali (riposi, straordinari, skill).

## Personas
- **Admin / HR**: configura attività, skill, disponibilità, e deve produrre turni validi rapidamente.
- **Worker**: vede i propri turni, le disponibilità e i vincoli personali.
- *(Future)*: Manager reparto, auditor compliance.

## Differenziatori
1. **Solver deterministico** — stesso input → stesso output, zero black box.
2. **Activity-based** (non shift-based) — modella il lavoro reale, non slot fissi.
3. **Multi-tenant** — ogni azienda ha il suo ambiente isolato.
4. **Constraint-first** — 10 hard + 10 soft, configurabili via weight presets.

## Roadmap macro
- **MVP0 (done)**: Solver engine, Builder, Results, auth di base.
- **MVP1 (in progress)**: RBAC enforced, TopBar unificata, export PDF custom.
- **GA**: notifiche MS Graph, piano pricing pubblico, landing.

## Link
- [[02_Tech/Overview]]
- Spec di progetto: `C:/srv/Cosmos/.claude/docs/project_spec.md`
- Strategy: `C:/srv/Cosmos/strategy/`
- ClickUp Roadmap: [Cosmos Roadmap](https://app.clickup.com/90121568532/v/o/f/901210124311)
