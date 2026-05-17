---
title: f_continuity
tags: [engineering, glossary, soft-feature]
assistant_visibility: public
---

## Definizione

Giornata non frammentata: minimizza gap tra turni intra-day.

## Peso default

`10` (scala 0-100)

## Configurazione

Modificabile nel Builder § H (Pesi Soft) o via preset di sistema/utente.

## Semantica del punteggio

Valore normalizzato 0-1 contribuisce allo `objective_score`. `None` quando la feature non si applica (es. `f_weekend_balance` per turno feriale).
