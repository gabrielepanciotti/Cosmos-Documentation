---
tags: [legal, company, setup, srl, startup-innovativa]
created: 2026-04-26
sources: ""
---

# Apertura Società

> **Vincolo strategico**: SheetBoss è **società indipendente** da VUS COM SRL. Nessun riferimento incrociato, branding o ownership condiviso documentato.

## Status attuale

| Aspetto | Stato | Note |
|---|---|---|
| Forma giuridica | **DA DECIDERE** | SRLs / SRL / SPA |
| Ragione sociale | **DA DECIDERE** | Dipende dal naming finale (vedi [[trademark]]) |
| Sede legale | **DA DECIDERE** | Decisione cruciale per bandi territoriali |
| Iscrizione registro startup innovative | **PIANIFICATA** | Vedi [[innovative-startup]] |
| Capitale sociale | **DA DECIDERE** | Min €1 per SRLs, min €10.000 per SRL ordinaria |
| Compagine soci | **DA DECIDERE** | Solo Gabriele? Soci? Investitori entry? |
| Codice ATECO | **DA DECIDERE** | Probabili: 62.01 (sviluppo software), 62.02 (consulenza informatica), 63.11 (elaborazione dati) |
| Partita IVA | Non aperta | |
| Registro Imprese | Non iscritto | |

---

## Decisioni da prendere

### 1. Forma giuridica

| Forma | Pro | Contro | Quando sceglierla |
|---|---|---|---|
| **SRLs** (Società a Responsabilità Limitata semplificata) | Capitale min €1, costi notarili ridotti, ammessa al registro startup innovative | Solo persone fisiche socie, capitale max €10.000 | Bootstrap puro, founder unico |
| **SRL ordinaria** | Flessibilità statuto, ammette persone giuridiche socie, no tetto capitale | Capitale min €10.000 (€2.500 versati al momento), costi notarili maggiori | Multi-founder, ingresso investitori previsto entro 12 mesi |
| **SRL innovativa** | Stesso di SRL ordinaria + tutti i benefici startup innovativa | Devo soddisfare requisiti (vedi [[innovative-startup]]) | **Raccomandato per SheetBoss** — appena soddisfa i criteri |
| **SpA** | Ideale per round VC > €1M, possibilità quote pubbliche | Capitale min €50.000, oneri amministrativi pesanti | Solo se Series A imminente |

> **DECISIONE RICHIESTA**:
> - Forma giuridica? Suggerimento: **SRL innovativa** se hai capitale per €10K subito o **SRLs → conversione a SRL innovativa** dopo primo bando/round.
> - Founder unico (Gabriele) o team (specifica composizione + quote)?

### 2. Sede legale

La sede legale impatta:
- **Bandi accessibili**: alcuni bandi sono territoriali (es. **Resto al Sud** richiede sede in regioni del Sud + sicilia/sardegna; **Autoimpiego Centro Nord** richiede sede nelle restanti regioni)
- **Costi**: differenze su tassazione locale (IRAP), oneri camerali
- **Reputazione**: hub tech (Milano, Roma, Bologna, Pisa) vs altre città
- **Spazi**: virtual office vs incubatore vs spazio fisico

> **DECISIONE RICHIESTA**: dove apri la sede? Influenza direttamente quale bando richiedere (vedi [[../finance/funding-roadmap]]).
>
> **Domanda chiave**: hai intenzione di richiedere **Resto al Sud** o **Autoimpiego Centro Nord**? Hai entrambi indicati come prioritari ma sono mutuamente esclusivi geograficamente.

### 3. Compagine soci e governance

> **DECISIONE RICHIESTA**:
> - Soci attuali e quote
> - Vesting schedule (raccomandato 4 anni con cliff 1 anno per evitare problemi futuri)
> - Patti parasociali (drag/tag along, prelazione, lock-up)
> - Quote per advisor / dipendenti chiave (max 25% in startup innovativa con regime fiscale agevolato sulle work-for-equity)

### 4. Codice ATECO

ATECO impatta:
- Bandi accessibili
- Cassa previdenziale (artigiani vs gestione separata)
- Aliquote IRAP regionali

Codici candidati:
- **62.01.00** Produzione di software non connesso all'edizione *(probabilmente questo)*
- **62.02.00** Consulenza nel settore delle tecnologie dell'informatica
- **63.11.30** Hosting e fornitura di servizi applicativi (ASP)

Combinabili (ATECO primario + secondario).

> **DECISIONE RICHIESTA**: ATECO primario? Raccomandazione: 62.01.00 primario, 63.11.30 secondario.

---

## Roadmap apertura

### Fase 1 — Pre-incorporazione (mese -1)

- [ ] Decisione forma giuridica
- [ ] Decisione naming finale (vedi [[trademark]])
- [ ] Verifica disponibilità ragione sociale (CCIAA + Ufficio Marchi)
- [ ] Decisione sede legale e codice ATECO
- [ ] Selezione commercialista (idealmente con esperienza startup innovative)
- [ ] Selezione notaio (atto costitutivo)

### Fase 2 — Costituzione (mese 0)

- [ ] Atto costitutivo presso notaio
- [ ] Versamento capitale sociale presso banca
- [ ] Iscrizione Registro Imprese (CCIAA)
- [ ] Apertura Partita IVA (Agenzia Entrate)
- [ ] Codice destinatario per fatturazione elettronica
- [ ] Apertura conto corrente business
- [ ] Registrazione INPS (gestione separata o ENPACL se applicabile)

### Fase 3 — Adempimenti early (mese 1-2)

- [ ] Iscrizione registro **startup innovative** (vedi [[innovative-startup]])
- [ ] Deposito **marchio** (vedi [[trademark]])
- [ ] Apertura PEC
- [ ] Definizione regime fiscale (forfettario non applicabile per SRL; ordinario)
- [ ] Setup software gestionale + commercialista
- [ ] Adempimenti privacy (registro trattamenti, DPO se necessario — vedi [[gdpr-compliance]])
- [ ] Polizza assicurativa RC professionale (raccomandata)

### Fase 4 — Operativi (mese 2+)

- [ ] Termini di Servizio + Privacy Policy pubblicate (vedi [[tos-template]] e [[privacy-policy-template]])
- [ ] DPA template per clienti enterprise
- [ ] Contratti di lavoro / collaborazione (se hire)
- [ ] NDA template per partner/fornitori (vedi [[ip-protection]])

---

## Costi stimati apertura (DRAFT)

| Voce | Costo stimato |
|---|---|
| Notaio (atto costitutivo SRL ordinaria) | €1.500 - 2.500 |
| Notaio (atto costitutivo SRLs) | €0 (gratis) - 200 |
| Capitale sociale versato min | €1 (SRLs) - €2.500 (SRL ordinaria) |
| Iscrizione CCIAA + bolli | €200 - 300 |
| Apertura PEC + firma digitale | €30/anno |
| Commercialista forfait primo anno | €1.000 - 2.500 |
| Deposito marchio italiano (1 classe) | €172 (tasse) + €500-1500 (consulente, opzionale) |
| Deposito marchio EU (3 classi) | €850 (tasse EUIPO) + €800-2000 (consulente) |
| Iscrizione startup innovative | €0 (telematica) |
| **TOTALE primi 6 mesi (range)** | **€3.000 - 8.000** |

> Lo spread dipende soprattutto da: SRLs vs SRL ordinaria, deposito marchio fai-da-te vs tramite consulente.

---

## Documenti da preparare

- [ ] Statuto sociale (template startup innovativa standard ammesso, deposito gratuito presso CCIAA)
- [ ] Atto costitutivo
- [ ] Visura camerale post-iscrizione
- [ ] Certificato attribuzione P.IVA
- [ ] Lettera di accettazione regime fiscale
- [ ] Dichiarazione rispondenza requisiti startup innovativa (autocertificazione + relazione tecnica)

---

Vedi anche: [[innovative-startup]] · [[trademark]] · [[ip-protection]] · [[gdpr-compliance]] · [[../finance/funding-roadmap]]
