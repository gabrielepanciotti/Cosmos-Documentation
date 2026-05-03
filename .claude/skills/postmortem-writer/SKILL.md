---
name: postmortem-writer
description: Use when the user wants to write a blameless postmortem of an incident on SheetBoss. Triggers on "postmortem incidente X", "scrivi blameless postmortem", "post-mortem dell'incidente X", "writeup incidente Y", "RCA per X". Crea una nota in wiki/engineering/incidents/ (crea la cartella la prima volta) con frontmatter completo (severity, services_impacted, duration_minutes, root_cause_category), schema blameless (timeline, contributing factors, action items con owner+due_date, lezioni apprese), link a runbook coinvolti se esistono. Aggiorna index.md e log.md. Focus su sistemi, mai sulle persone.
---

# postmortem-writer — Blameless postmortem

Crea un postmortem di incidente seguendo schema blameless. La cartella `wiki/engineering/incidents/` non esiste nel vault al momento — la creiamo la prima volta che si scrive un postmortem (con un README breve).

## Quando partire

Trigger naturali (italiano):
- "postmortem incidente <X>"
- "scrivi un blameless postmortem"
- "post-mortem dell'incidente di <data>"
- "RCA per <problema>"
- "writeup dell'incidente <Y>"

## Filosofia blameless (non negoziabile)

Mai nominare persone come responsabili di errori. **Si parla di sistemi, processi, gap di automazione, gap di documentazione**. Le persone si nominano solo come owner di action items futuri o come autori dei contributi positivi (es. chi ha mitigato).

Esempio:
- ❌ "Marco ha pushato in prod senza test"
- ✅ "Il deploy in produzione non aveva un gate automatico per i test → action item: aggiungere CI check obbligatorio"

## Cosa fare (ordine)

### 1. Raccogliere informazioni minime

Se l'utente non le ha già fornite, **chiedi in un solo turno**:
- **Titolo breve** dell'incidente (es. "scheduler timeout su payload large", "auth bypass via JWT scaduto")
- **Data e ora dell'incidente** (inizio + fine)
- **Severity** (SEV1 = down totale; SEV2 = degradato critico; SEV3 = degradato non bloccante)
- **Servizi impattati** (api, frontend, scheduler, db, ecc.)
- **Root cause** in 1-2 frasi (anche provvisoria — può essere "unknown" se ancora in indagine)
- **Categoria root cause**: bug | infra | external (3rd party) | process | unknown

Se l'utente dice "scrivi quello che sai", procedi con uno schema da completare con TODO espliciti.

### 2. Verificare/creare la cartella

```
wiki/engineering/incidents/
```

Se non esiste:
1. Crea la cartella implicitamente scrivendo il primo file dentro.
2. Crea anche `wiki/engineering/incidents/README.md`:

```markdown
---
tags: [engineering, incidents, meta]
created: YYYY-MM-DD
sources: ""
---

# Incidents — Postmortem registry

Registro dei postmortem di incidenti su SheetBoss. Tutti blameless (focus su sistemi, non persone).

Naming: `YYYY-MM-DD-titolo-breve.md`. Severity: SEV1/SEV2/SEV3.

> Vuoto al momento. I postmortem nascono via skill `postmortem-writer`.
```

3. Aggiorna `wiki/index.md` aggiungendo una sezione **Incidents** sotto Engineering (vedi step 6).

### 3. Path della nota

`wiki/engineering/incidents/YYYY-MM-DD-<titolo-kebab>.md` (data = giorno dell'incidente, non oggi).

### 4. Verificare runbook esistenti

Cerca con `Glob wiki/engineering/**/runbook*.md` o `Grep -r "runbook"` in `wiki/engineering/`. Al momento non esistono runbook; se ne troverai in futuro, linkali nel postmortem.

### 5. Scrivere la nota

Frontmatter:

```yaml
---
tags: [engineering, incident, postmortem, <servizio-principale>]
created: YYYY-MM-DD       # data scrittura postmortem
incident_date: YYYY-MM-DD
severity: SEV1 | SEV2 | SEV3
services_impacted: [api, frontend, scheduler, ...]
duration_minutes: <int>
root_cause_category: bug | infra | external | process | unknown
sources: ""
---
```

Corpo (italiano):

```markdown
# Postmortem — <Titolo incidente>

**Data**: YYYY-MM-DD HH:MM → HH:MM (Europe/Rome)
**Severity**: SEV<N>
**Servizi impattati**: <lista>
**Durata**: <N> minuti

> [!info] Blameless
> Questo postmortem si concentra su sistemi, processi e gap di automazione. Le persone sono nominate solo come owner di action items o come autori di contributi positivi.

---

## TL;DR

<2-3 righe: cosa è successo, impatto utente, root cause, fix attuale>

## Impatto

- **Utenti impattati**: <stima — tutti / X% / N tenant>
- **Operazioni fallite**: <es. 124 generazioni schedule, login bloccati, ecc.>
- **Dati persi/corrotti**: <sì/no — dettagli>
- **Revenue impact**: <se rilevante>

## Timeline

| Ora (Europe/Rome) | Evento |
|---|---|
| HH:MM | Deploy versione X.Y in prod |
| HH:MM | Prima segnalazione utente / alert triggered |
| HH:MM | Inizio investigazione |
| HH:MM | Identificata root cause |
| HH:MM | Mitigazione applicata |
| HH:MM | Servizio ripristinato |
| HH:MM | Verifica end-to-end OK |

## Root cause

<descrizione tecnica precisa: cosa è andato storto a livello di sistema, perché>

**Categoria**: <bug | infra | external | process | unknown>

## Contributing factors

Fattori che hanno reso possibile o peggiorato l'incidente (non "colpe"):

- **<categoria>**: <fattore — es. "mancava un timeout sulla query X">
- **<categoria>**: <fattore — es. "l'alert su latenza p99 era disabilitato">
- **<categoria>**: <fattore — es. "il runbook X era obsoleto">

## Cosa è andato bene

- <es. "il rollback automatico ha funzionato in 2 minuti">
- <es. "la mitigazione manuale era documentata">

## Cosa è andato male

- <es. "abbiamo scoperto l'incidente da un utente, non dal monitoring">
- <es. "il fix ha richiesto N minuti perché il deploy in prod è manuale">

## Action items

| ID | Azione | Owner | Due | Priority |
|---|---|---|---|---|
| AI-1 | <azione concreta e verificabile> | <nome> | YYYY-MM-DD | P0/P1/P2 |
| AI-2 | ... | ... | ... | ... |

> Le action items devono essere **specifiche, owner-assigned, con scadenza**. Niente "migliorare il monitoring" senza dettaglio.

## Lezioni apprese

<2-4 punti generali su cosa abbiamo capito che vale per il futuro, oltre i singoli action items>

## Riferimenti

- Codice: `<commit hash o PR>` se applicabile
- Runbook coinvolto: [[../runbook-X]] (se esiste)
- Decisione architetturale correlata: [[../../synthesis/YYYY-MM-DD_decision-X]] (se nasce)
- Issue ClickUp: <id se tracciato>
```

### 6. Aggiornare index e log

**`wiki/index.md`** — la prima volta crea la sezione Incidents sotto Engineering:

```markdown
### Incidents
- [[engineering/incidents/YYYY-MM-DD-<titolo>]] — SEV<N>, <durata> min
```

Le volte successive aggiungi solo la voce.

**`wiki/log.md`**:

```
- YYYY-MM-DD — EDIT — Postmortem `engineering/incidents/YYYY-MM-DD-<titolo>.md` (SEV<N>)
```

### 7. Riassumere all'utente

In 2-3 righe:
- Path file creato
- Severity e durata
- Numero action items aperti + chi è owner
- Suggerisci: "vuoi che crei le action items come task ClickUp via MCP?"

## Cose da NON fare

- **Mai** nominare persone come "responsabili dell'errore" — solo come owner di action items futuri.
- **Mai** scrivere postmortem speculativi senza data ed eventi reali — se l'utente non ha dati, chiedi.
- **Mai** chiudere un postmortem senza almeno un'action item.
- **Mai** mettere il postmortem fuori da `wiki/engineering/incidents/`.
- **Mai** committare automaticamente.
