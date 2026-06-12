---
type: moc
tags: [moc, tech]
---

# Tech — Overview

Questo file è un **indice dei documenti autoritativi sul codice**, che vivono nel repo progetto (`.claude/docs/`) e NON vanno copiati qui.

Il vault contiene solo: decisioni (ADR), learning, research e annotazioni personali.

## Docs autoritativi (nel progetto)

- **Architettura**: `C:/srv/Cosmos/.claude/docs/architecture.md`
- **Database**: `C:/srv/Cosmos/.claude/docs/database.md`
- **API**: `C:/srv/Cosmos/.claude/docs/api.md`
- **Deployment**: `C:/srv/Cosmos/.claude/docs/deployment.md`
- **Integrazioni**: `C:/srv/Cosmos/.claude/docs/integrations.md`
- **Backlog tech**: `C:/srv/Cosmos/.claude/docs/backlog.md`
- **Changelog**: `C:/srv/Cosmos/.claude/docs/changelog.md`
- **Test checklist**: `C:/srv/Cosmos/.claude/docs/test-checklist.md`

## Decisioni tecniche (nel vault)

Tutti gli ADR in [[07_Decisioni/]].

## Agenti di progetto

Vedi `C:/srv/Cosmos/.claude/agents/`:
- `builder.md`, `solver.md`, `database.md`, `auth.md`, `results.md`, `topbar.md`, `ui-components.md`, `checker.md`, `notifications.md`

## Stack sintetico
- **Backend**: Flask 3.0 (sync) + SQLAlchemy 2.0 + Alembic, porte **8010** (dev) / **9010** (prod)
- **Frontend**: React 18 + Vite + Tailwind, porte **3010** (dev) / **9010** (prod)
- **Database**: PostgreSQL 16, porta **5434**, UUID PK, TIMESTAMPTZ
- **Solver**: greedy deterministico puro Python (NO OR-Tools) — 10 hard + 10 soft constraints

## Link
- [[01_Prodotto/Vision]]
- [[09_MOCs/Home]]
