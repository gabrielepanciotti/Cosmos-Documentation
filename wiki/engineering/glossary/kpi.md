---
title: KPI di output (Combination)
tags: [kpi, metric, glossary]
assistant_visibility: public
---

# KPI di una combination

Ogni schedule generato (Result) contiene N combinazioni (Combination, varianti
ottimizzate sulla stessa configurazione). Ogni combinazione espone 5 KPI di
sintesi più 2 metadati tempo.

| KPI | Range | Significato |
|---|---|---|
| `objective_score` | numerico (più alto = meglio) | Punteggio finale del solver: somma pesata delle soft features meno le penalty. Usato per il ranking (rank 1 = miglior score). Non è una percentuale: confronta solo combinazioni della stessa generazione, non result diversi (la scala dipende da pesi e dimensioni del problema). |
| `coverage_rate` | 0..1 (mostrato come %) | Frazione di requirement coperti rispetto al totale richiesto. 1.0 = copertura piena. Valori < 1 indicano turni rimasti scoperti — di solito perché i worker disponibili non bastavano o i constraint hanno bloccato l'assegnazione. |
| `fairness_index` | 0..1 (1 = perfettamente equo) | 1 − coefficiente di Gini sulla distribuzione ore tra worker. 1.0 = tutti hanno le stesse ore, 0.0 = un solo worker ha tutte le ore. Si misura solo sui worker eleggibili effettivamente caricati. |
| `total_hours` | ore (float) | Somma delle ore di tutti gli assignment della combination. Include eventuali frozen (reschedule) ma esclude le partite scoperte. |
| `total_violations` | intero ≥ 0 | Numero di hard constraint violati. **Deve essere 0** in modalità strict; valori > 0 compaiono solo in fallback best-effort quando il solver non trova soluzione strict. |
| `generation_time_ms` | int (ms) | Tempo totale di generazione del Result (tutte le combinazioni). Sta su Result, non sulla singola Combination. |
| `runtime_ms` | int (ms) | Tempo di costruzione della singola combinazione (subset di generation_time_ms). |

## Come si leggono insieme

- **Rank 1** è la combinazione con `objective_score` più alto, dedotti i tie-break.
- `coverage_rate = 1.0` + `total_violations = 0` ⇒ schedule pienamente feasible.
- `coverage_rate < 1.0` ⇒ il solver ha lasciato turni scoperti (vincoli o capacità). Vedi la tabella `by_day` del Result per individuare i giorni/ruoli mancanti.
- `fairness_index` basso + `total_hours` alto su pochi worker ⇒ distribuzione sbilanciata: alzare il peso `fairnessWeight` (Sez. H Pesi) o rivedere `min_weekly_hours`/`max_weekly_hours` dei worker.
- `total_violations > 0` ⇒ siamo in best-effort: ispezionare l'`hardReport` (tab "Violations" del CombinationDetail) per capire quali check sono falliti.

## Dove si vedono nell'app

- **Lista risultati** (`/results/:id`) — `objective_score`, `coverage_rate`, `fairness_index`, `total_hours` per ogni combination.
- **Dettaglio combinazione** (`/results/:id/combination/:cid`) — KPI in alto + radar chart (rendering visuale di tutte le soft features) + tabelle `by_worker` / `by_day` + hard constraint report.

## KPI vs soft features

I KPI sono **metriche aggregate dell'output**. Le soft features (es. `f_fairness`, `f_skill_match`) sono **componenti dello scoring**: l'`objective_score` è la combinazione pesata dei loro valori medi.

→ Per spiegare una singola soft feature usa `explain_feature`.
→ Per spiegare un KPI aggregato usa `explain_kpi`.

## Fonti

- Modelli: `backend/app/models.py` — classe `Combination`.
- Engine: `backend/app/solver/engine.py` — funzione `_build_result`.
- Tabella schema: vedi `_autogen/db-schema-public.md` (sezione `combinations`).
