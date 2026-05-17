---
title: f_min_weekly_hours_gap
tags: [engineering, glossary, soft-feature]
assistant_visibility: public
---

## Definizione

Penalita' se worker resta sotto le ore settimanali minime.

## Peso default

`0` (scala 0-100)

## Configurazione

Modificabile nel Builder § H (Pesi Soft) o via preset di sistema/utente.

## Semantica del punteggio

Valore normalizzato 0-1 contribuisce allo `objective_score`. `None` quando la feature non si applica (es. `f_weekend_balance` per turno feriale).
