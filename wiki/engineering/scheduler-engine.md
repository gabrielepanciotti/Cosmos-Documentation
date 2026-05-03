---
tags: [engineering, solver, scheduling, cp-sat, constraints]
created: 2026-04-25
updated: 2026-05-03
sources: ""
---

# Scheduler Engine

> [!warning] **Pagina NDA-protected**. Solo descrizione di alto livello del comportamento osservabile. La formula esatta, le costanti, la logica di tie-break dettagliata e l'algoritmo proprietario vivono **solo nel codice** (`backend/app/solver/engine.py` + `backend/app/services/scheduler_service.py`). Mai esporre dettagli algoritmici qui.

## Modello

Solver **greedy deterministico puro Python**, no OR-Tools, no CP-SAT. Esplorazione multi-seed (fino a 300) con deduplicazione per signature, ritorno top 100 candidati.

Versione modello corrente: `v0.phase3.penalties-tunable`.

## Cosa fa

1. Riceve un payload completo dal Builder (evento, workers, roles, availability, requirements, hard constraint, soft weights, penalty).
2. Per ogni seed: esegue una pipeline di assegnazione che ordina i fabbisogni, filtra candidati eleggibili, li ranka con un vector di feature soft + penalty, valida hard constraint, assegna best worker. Re-rank dinamico per requirement multi-slot.
3. Repair pass best-effort: prova a coprire fabbisogni residui con capacità rimanente.
4. Multi-generation con varietà controllata: deduplicazione per signature (worker IDs ordinati + ore con tolleranza ±0.01).
5. Restituisce metriche di scoring, hard report (validazione post-generazione), soft report (qualità delle scelte).

## Hard constraint (10)

Validati prima di ogni assegnazione. Una violazione blocca l'assegnazione. I check:

1. **No overlap** — turni dello stesso worker non si sovrappongono.
2. **Respect availability** — overlap con finestre `unavailable` blocca.
3. **Min rest hours** — riposo minimo bidirezionale tra turni.
4. **Max daily hours** — ore massime giornaliere per worker.
5. **Max weekly hours** — ore massime settimanali (con check su rolling window per eventi multi-settimana).
6. **Max consecutive days** — giorni consecutivi massimi.
7. **Max consecutive nights** — notti consecutive massime.
8. **Max shifts per day** — turni massimi al giorno.
9. **Night shift restriction** — flag `can_work_nights`.
10. **Weekend restriction** — flag `can_work_weekends`.

Risoluzione limiti: per ogni constraint, la priorità è worker-specific → globale (`hardConstraintValues`) → default. Un worker può essere più restrittivo del default; il default può essere più permissivo del CCNL profile applicato — quale prevale dipende dal layer (CCNL applica override **prima** della generazione).

## Soft features

Vector di feature normalizzate in [0,1] che concorrono allo scoring. Ognuna ha un peso configurabile dall'utente (slider 0-100, normalizzato). Lista delle feature attive:

| Feature | Cosa misura |
|---|---|
| Fairness | Distribuzione equa delle ore (rapporto a max settimanale) |
| Skill match | Compatibilità competenza-ruolo (livello 1-5, normalizzato) |
| Preference | Ratio continuo di overlap con finestre preferred del worker |
| Pairing | Affiancamento preferito / evitato fra coworker |
| Continuity | Frammentazione della giornata del worker (penalità per gap fuori pausa pranzo) |
| Weekend balance | Distribuzione equa dei turni weekend |
| Night distribution | Distribuzione equa dei turni notturni |
| Min weekly hours gap | Priorità a worker sotto le ore minime garantite |
| Role rotation | Specialist (penalizza varietà) vs generalist (premia varietà) |
| Cost optimization | Ottimizzazione costo orario (con maggiorazioni night/weekend/overtime) |

### Semantica `None` (cambio importante 2026-04-17)

Le feature ritornano `None` quando **non applicabili** al contesto, invece di forzare un valore neutro 0.5 falso. Esempi:

- Preference: worker senza availability windows definite.
- Pairing: nessun pairing/preferred coworker definito.
- Weekend balance: turno feriale.
- Night distribution: turno diurno.
- Min weekly hours gap: worker on-call (no minimo) o già sopra il minimo.
- Role rotation: nessuna storia recente.
- Cost optimization: nessun costo orario definito.

`None` → 0 contribuzione nello scoring (non influenza ranking). Le metriche finali e il radar chart escludono `None` dalla media — il radar mostra solo gli assi con dati reali.

### Continuity riscritta

`f_continuity` ora misura la frammentazione della giornata del worker, non più il gap tra turni qualsiasi:
- Primo turno del giorno o turno back-to-back → 1.0
- Gap che cade in pausa pranzo → penalità leggera
- Gap fuori pausa pranzo → penalità forte

Prima del refactoring, un worker con un solo turno al giorno otteneva sempre 0.0 (bug — interpretato come "continuità non garantita" invece di "non frammentato").

### Preference migliorata

`f_preference` usa ora un ratio continuo (% overlap con finestre preferred/unavailable) invece del vecchio sistema binario 1.0/0.5/0.0. Granularità maggiore nello scoring quando il worker ha più finestre parzialmente sovrapposte.

### Availability Quality rimossa

`f_availability_quality` (vecchio peso `availabilityQualityWeight`) era duplicato concettuale di `f_preference`. Eliminata: feature, peso, chiave i18n e UI correlate.

## Penalty terms

| Penalty | Cosa misura |
|---|---|
| Overtime risk | Curva di rischio straordinario (basata su ore prossime al limite) |
| Rest risk | Curva di rischio riposo insufficiente (gap basso) |

Pesi configurabili separatamente dai pesi feature. Default 0.

## CCNL compliance integration

Quando l'attività ha un `contract_profile` selezionato, lo scheduler service applica **override CCNL** ai limiti hard prima della generazione (max daily/weekly, min rest, max consecutive). Il validatore CCNL (`ccnl_validator.py`) verifica anche conformità del payload pre-generazione e mostra avvisi UI inline.

## Multi-generation strategy

- **Strict mode**: fino a 300 seed esplorati, deduplicazione per signature, fallback a best-effort se la strict yield è insufficiente (< 10 candidati).
- **Post-generation filter**: penalizza candidati con violazioni `min_weekly_hours`.
- **Top N**: ritorna i migliori 100 per `objective_score` (configurabile via `MAX_GENERATION_RETURN`).
- **Determinismo**: stesso input + stesso seed → output identico. Tie-break stabile.

## Hard report (post-generazione)

Validatore indipendente dal solver che ricontrolla 13 check:
NO_OVERLAP, MAX_DAILY_HOURS, MAX_WEEKLY_HOURS, MIN_WEEKLY_HOURS, MAX_SHIFTS_PER_DAY, NIGHT_RESTRICTION, WEEKEND_RESTRICTION, GLOBAL_MIN_REST, MIN_SHIFT_DURATION, RESPECT_AVAILABILITY, MAX_CONSECUTIVE_DAYS, MIN_REST_DAYS, GLOBAL_MAX_SHIFTS_PER_DAY.

Ogni check ritorna `{ code, label, pass, details }`. `hardReport.allPassed=true` solo se tutti passano. La presenza di violazioni hard nel report è un **bug del solver**, non un comportamento atteso — se accade, vedi [[operations/operations]] per il workflow di triage.

## Test

Suite in `backend/tests/`: 134/134 passed.

- `test_solver_determinism.py` — stesso seed → stesso output.
- `test_hard_constraints.py` — tutti i check.
- `test_soft_*.py` — preference, continuity, pairing, distribution, penalties.
- `test_asgi_mount.py` — guardiano architettura FastAPI/Flask mount.
- Molti `test_zz_*.py` per scenari E2E che bypassano savepoint del fixture `db_session`.

## Pagine collegate

- [[engineering/architecture]]
- [[engineering/api-reference]]
- [[product/algorithm]] — descrizione divulgativa per pitch/marketing
- [[legal/ccnl-compliance]]
- [[legal/ip-protection]]
