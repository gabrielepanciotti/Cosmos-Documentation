---
tags: [product, vision, mission, scope, principles]
created: 2026-04-26
sources: ""
---

# Vision, Mission e Scope

## Vision

> Rendere la pianificazione dei turni di lavoro in contesti complessi un processo **ripetibile, verificabile e ottimizzato** — invece di un'arte personale fatta su Excel e WhatsApp.

SheetBoss esiste perché la maggior parte dei software di scheduling si limita a essere "Excel sul web". Noi ribaltiamo il problema: non è un calendario da riempire, è un **motore di ottimizzazione** che genera lo schedule a partire da vincoli e preferenze, e lo dimostra.

## Mission

1. **Raccogliere** i dati richiesti: evento, ruoli, lavoratori, disponibilità, fabbisogni di staffing, regole.
2. **Generare** uno schedule ottimizzato che:
   - Rispetta tutti gli hard constraint (mai violati silenziosamente).
   - Ottimizza le preferenze soft (fairness, skill, riposo, costi).
   - Consegna un **report "proof-like"** che dimostra cosa è stato rispettato e cosa ottimizzato.
3. **Tracciare** ogni generazione (audit trail) con snapshot dei vincoli, autore, timestamp.
4. **Spiegare** ogni decisione (explainability): perché questo lavoratore? Perché non eligibile? Quale alternativa?

## Cosa SheetBoss È

- Un **motore di ottimizzazione constraint-based** per scheduling complesso.
- Un sistema con **report dimostrabili** (proof-like): non solo output, ma verifica e tracciabilità.
- Progettato per **contesti non-standard**: festival, eventi multi-giorno, turni notturni, alta stagione, staff temporaneo.
- Multi-tenant con **isolamento rigoroso** (tenant_id da auth, mai dal payload).
- Versioning + audit trail end-to-end.

## Cosa SheetBoss NON È

- Non è "Excel sul web".
- Non è un generatore AI random senza vincoli.
- Non è (in MVP) un sistema di **payroll** o **HR completo**.
- Non è una **calendar app**.
- Non è (in MVP) un sistema di **forecasting** della domanda.

## Differenziatori chiave

| Differenziatore | Contro chi |
|---|---|
| Solver **deterministico** riproducibile (stesso seed → stesso output) | vs Deputy / When I Work / Sling — che non espongono il motore |
| **Hard constraint enforcement** con report violazioni esplicito | vs tool generici che permettono violazioni silenziose |
| **Esplorazione multi-generazione** (300 seed, top 100 risultati) | vs single-shot scheduler |
| Architettura **activity-based multi-tenant** | vs sistemi single-org |
| **Explainability nativa** (top-3 candidati per assegnazione) | vs AI black-box |
| **Compliance CCNL** integrata nel solver (riposo 11h, tetto 48h, maggiorazioni) | vs sistemi USA-centrici |

## Principi non negoziabili

1. **Determinismo** — stesso input + seed = stesso output, sempre.
2. **Hard constraint sacri** — mai violati silenziosamente. Se infeasible → blocca + spiega + suggerisce fix.
3. **Explainability** — perché questo lavoratore, perché non un altro, perché infeasible.
4. **Audit trail** — ogni generazione ha `constraint_snapshot`, `created_by`, `created_at`.
5. **Riduzione stress** — meno caos, meno conflitti, niente "ripianificare da zero".
6. **Iterazione rapida** — preview / what-if / regeneration in secondi.

## Out of Scope (MVP)

- Integrazione payroll diretta (esportazione sì, integrazione full no).
- Forecasting domanda.
- App mobile nativa (post-v1.0).
- Real-time collaborative editing.
- Engine separato per ogni paese (Italia → poi EU → poi global, vedi [[roadmap]]).

## Pitch in 1 frase

> "SheetBoss è un sistema per pianificare turni in contesti complessi (festival, eventi, alta stagione hospitality): inserisci lavoratori, disponibilità e regole — genera uno schedule ottimizzato e consegna un report che dimostra che gli hard constraint sono rispettati e le preferenze soft ottimizzate."

---

Vedi anche: [[project-summary]] · [[features]] · [[roadmap]] · [[brand-identity]] · [[../engineering/scheduler-engine]]
