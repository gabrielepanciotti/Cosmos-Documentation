---
name: sync-from-pm
description: Use when the user wants to sync ClickUp tasks into the SheetBoss vault as wiki notes, or update the wiki todolist from ClickUp. Triggers on "sincronizza con ClickUp", "porta su le issue di ClickUp", "aggiorna todolist da ClickUp", "sync PM tool", "importa task da ClickUp". Usa l'MCP ClickUp già configurato globalmente (mcp__claude_ai_ClickUp__*). Aggiorna wiki/operations/clickup-todolist.md (canonica per todolist) e crea pagine collegate in wiki/product/plans/ se task ClickUp ha scope di feature spec.
---

# sync-from-pm — Sincronizza con ClickUp

Porta nel vault le informazioni dal PM tool ufficiale (**ClickUp**). L'MCP è già attivo globalmente: tool disponibili `mcp__claude_ai_ClickUp__*`. La pagina canonica per la todolist macro è `wiki/operations/clickup-todolist.md`.

## Quando partire

Trigger naturali (italiano):
- "sincronizza con ClickUp"
- "porta su le issue di ClickUp"
- "aggiorna la todolist da ClickUp"
- "importa task da ClickUp"
- "sync PM tool"

## Verifica preliminare

Prima di tutto, verifica che l'MCP ClickUp risponda:

1. Chiama `mcp__claude_ai_ClickUp__clickup_get_workspace_hierarchy` (lettura sicura).
2. Se errore di auth: comunica all'utente che l'MCP ClickUp non è autenticato — non procedere.
3. Se OK: hai la struttura workspace/space/folder/list disponibile.

## Cosa fare (ordine)

### 1. Capire lo scope della sync

Chiedi all'utente in un solo turno se non specificato:
- **Direzione**: `pull` (ClickUp → wiki) | `push` (wiki → ClickUp, raro) | `bidirectional`
- **Scope**: tutta la lista? una sola list? un singolo task?
- **Cosa creare nel vault**: solo aggiornare `clickup-todolist.md`? Oppure anche creare plans in `product/plans/` per task con scope feature?

Default safe se utente dice "fai tu":
- Direzione: `pull`
- Scope: lista principale del workspace SheetBoss
- Crea solo aggiornamento di `clickup-todolist.md`. Non creare plans senza conferma.

### 2. Leggere lo stato attuale del vault

Apri `wiki/operations/clickup-todolist.md`. Estrai i task già listati (probabile formato: tabella o checklist). Conserva ID task ClickUp se presenti.

### 3. Leggere lo stato attuale di ClickUp

Tool da usare:
- `mcp__claude_ai_ClickUp__clickup_get_workspace_hierarchy` — struttura
- `mcp__claude_ai_ClickUp__clickup_filter_tasks` — recupera task con filtri (status, assignee, list)
- `mcp__claude_ai_ClickUp__clickup_get_task` — dettaglio singolo task
- `mcp__claude_ai_ClickUp__clickup_get_task_comments` — se servono note dei commenti

Ottieni: id, name, status, priority, assignees, due_date, description (sintetizzata), list, tags.

### 4. Calcolare il diff

Per ogni task ClickUp:
- **Già presente nella todolist wiki, status invariato** → skip
- **Già presente, status cambiato** → marca come "da aggiornare"
- **Nuovo** → marca come "da aggiungere"

Per ogni task wiki:
- **Non esiste più su ClickUp** (cancellato/archiviato) → marca come "da rimuovere o archiviare con nota"

### 5. Aggiornare `clickup-todolist.md`

Mantieni il formato esistente del file (apri prima per non rompere convenzioni locali). Schema target:

```markdown
---
tags: [operations, todolist, clickup]
created: <preserva il created originale>
updated: YYYY-MM-DD
sources: ""
---

# ClickUp Todolist — Sync YYYY-MM-DD

> Snapshot della todolist macro su ClickUp. Per modifiche live, lavora su ClickUp; questa pagina è sync periodico.

## In progress

- [ ] **<task name>** (CU-<id>) — owner: <assignee>, due: YYYY-MM-DD, priority: <P>
- ...

## To do (next)

- [ ] **<task name>** (CU-<id>) — owner: <assignee>, due: YYYY-MM-DD
- ...

## Backlog

- [ ] **<task name>** (CU-<id>)
- ...

## Done (ultimi 30 giorni)

- [x] **<task name>** (CU-<id>) — completato YYYY-MM-DD

---

**Ultima sync**: YYYY-MM-DD HH:MM
**Task totali**: N (in progress: X, to-do: Y, backlog: Z, done recenti: W)
```

### 6. Proporre creazione plans (se richiesto)

Se l'utente ha chiesto di creare plans, identifica i task ClickUp che hanno scope di **feature spec**:
- description > 200 char
- tag `feature` / `epic` / `spec`
- assigned a Gabriele

Per ognuno, **chiedi conferma esplicita** prima di creare. Se confermato, delega a skill `feature-spec-capture` con i dati del task (titolo, descrizione, owner, target).

### 7. Aggiornare log

`wiki/log.md`:

```
- YYYY-MM-DD — SYNC — Aggiornata `operations/clickup-todolist.md` da ClickUp (N task: +X / ~Y / -Z)
```

### 8. Riassumere all'utente

In 3-4 righe:
- Numero task aggiunti/aggiornati/rimossi
- Eventuali task ambigui (es. status "review" non mappato)
- Plans candidati (se non confermati: lista per decisione)
- Suggerisci prossima sync (es. "settimanale, vuoi schedulare con `loop`?")

## Cose da NON fare

- **Mai** modificare task su ClickUp senza richiesta esplicita push.
- **Mai** creare plans automaticamente senza conferma utente.
- **Mai** cancellare task dalla wiki senza segnalare cosa scompare e perché.
- **Mai** sovrascrivere `clickup-todolist.md` ignorando il formato/contenuto esistente — apri sempre prima e adatta.
- **Mai** committare automaticamente.

## Push (raro, solo su richiesta esplicita)

Se l'utente chiede push (wiki → ClickUp):
- Tool: `mcp__claude_ai_ClickUp__clickup_create_task`, `clickup_update_task`.
- Per ogni modifica wiki che genererebbe push: **chiedi conferma esplicita**.
- Mai bulk push.
