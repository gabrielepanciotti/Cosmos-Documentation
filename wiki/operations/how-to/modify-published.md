---
title: Come modificare uno schedule pubblicato
tags: [operations, how-to]
assistant_visibility: public
---

## Via Wizard (raccomandato)

Apri `/wizard?mode=modify&result_id=<id-del-risultato>`. Spiega cosa vuoi cambiare ("sposta il turno di Marco a domani", "Maria malata venerdì"). Il Wizard rigenera lo schedule mantenendo coerenti i turni fuori range.

## Via UI Result

Su `/results/<id>` puoi rigenerare l'intero schedule cambiando i parametri.

## Cosa NON puoi fare con l'Assistant

L'AI Assistant è solo lettura: spiega, mostra link, ma non modifica nulla. Tutte le modifiche passano dal Wizard o dal Builder.
