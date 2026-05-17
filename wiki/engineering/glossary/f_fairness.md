---
title: f_fairness
tags: [engineering, glossary, soft-feature]
assistant_visibility: public
---

## Definizione

Distribuzione equa delle ore tra i worker (basato su indice di Gini).

## Peso default

`30` (scala 0-100)

## Configurazione

Modificabile nel Builder § H (Pesi Soft) o via preset di sistema/utente.

## Semantica del punteggio

Valore normalizzato 0-1 contribuisce allo `objective_score`. `None` quando la feature non si applica (es. `f_weekend_balance` per turno feriale).
