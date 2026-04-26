---
tags: [sales, engagement, customer-journey, funnel]
created: 2026-04-26
sources: ""
---

# Modelli di Ingaggio Cliente

I diversi percorsi attraverso cui un cliente entra in relazione commerciale con SheetBoss. Ogni modello ha sales motion, costi, ARPA e tempo di chiusura diversi.

---

## Matrice modelli

| Modello | Target | Sales motion | Touch level | Time to close | ARPA mensile |
|---|---|---|---|---|---|
| **Self-service trial** | Starter, microimprese (<15 dipendenti) | PLG (Product-Led Growth) | Zero-touch | < 1h (immediato) | €25-45 |
| **Demo guidata + trial** | Pro, PMI (15-50 dip.) | Low-touch | 1 chiamata + nurture email | 1-2 settimane | €45-90 |
| **Pilot pagato** | Pro/Enterprise, eventi single-shot | Mid-touch | Pre-call + setup + retro | 1 mese | €500 una tantum + upsell |
| **Implementation paid** | Enterprise, agenzie, gruppi multi-venue | High-touch | Discovery + setup + training | 1-3 mesi | €150+ + €500-2000 setup |
| **Consulenza scheduling** | Enterprise complessi | Consultative selling | Multi-meeting + custom config | 2-6 mesi | €500-2000/mese (custom) |
| **White-label / OEM** | Agenzie HR, ISV | Strategic partnership | Negoziazione contrattuale | 3-12 mesi | Revenue share o lump sum |
| **API-only** | Integratori, piattaforme verticali | Developer-led | Self-service + tech docs | < 1 mese | Pricing volume-based |
| **Partner-driven (CdL)** | Tutti, via Consulenti del Lavoro | Channel sales | Indiretto via CdL | Variabile | ARPA + 15-20% revenue share al CdL |

---

## 1. Self-service trial (PLG puro)

**Target**: microimprese, decisori autonomi, acquisti d'impulso.

**Funnel**:
1. Atterra su landing page (organic SEO, ads, social, founder content)
2. Sign-up senza carta di credito
3. Onboarding wizard 3 step (3 dipendenti + primo schedule generato)
4. Trial 30 giorni
5. Email nurturing automatica (Aha! moment, feature unlock, social proof)
6. Day 25 → reminder + CTA upgrade
7. Day 30 → blocco soft, prompt pagamento

**Aha! moment target**: primo schedule generato entro 7 minuti dalla registrazione.

**KPI**:
- Activation rate (% che completa onboarding): target > 60%
- Trial → Paid conversion: target 12%
- TTV: < 7 min

**Quando non funziona**: cliente con > 30 dipendenti — la complessità di setup richiede high-touch.

## 2. Demo guidata + trial

**Target**: PMI con HR/ops manager dedicato, 15-50 dipendenti.

**Funnel**:
1. Lead form qualificato (es. "richiedi demo")
2. Pre-call discovery (15 min) per qualificare ICP
3. Demo personalizzata con dati cliente sample (45 min)
4. Trial 30 giorni con account pre-configurato
5. Check-in week 1 + week 3
6. Closing call con proposta tier + commitment annuale

**KPI**:
- Demo → trial: target 70%
- Trial → paid: target 25-30% (più alto del self-service per pre-qualificazione)

## 3. Pilot pagato

**Target**: organizzatori eventi single-shot (festival, fiere, gala), che non vogliono commitment annuale.

**Modello**: prezzo flat per evento (es. €500 per evento <50 dipendenti), trial-as-pilot.

**Funnel**:
1. Discovery call con event organizer
2. Quote pilot con scope definito (1 evento, X giorni, Y lavoratori)
3. Setup + training pre-evento (1 settimana)
4. Esecuzione evento + supporto on-call
5. Retrospettiva + offerta annuale (se ricorrenza)

**Conversione attesa**: 40-60% pilot → contratto annuale (per festival/eventi ricorrenti).

> **DECISIONE RICHIESTA #7.1**: prezzo flat pilot. Proposta: €500 base + €5/lavoratore eccedente i 50.

## 4. Implementation paid

**Target**: enterprise, multi-venue, gruppi alberghieri, agenzie multi-cliente.

**Modello**: subscription enterprise + **implementation fee una tantum** (€500-2000) per:
- Migrazione dati da sistema esistente
- Configurazione CCNL custom
- Training admin + manager (2-4 sessioni)
- Setup integrazioni payroll specifiche
- Account manager dedicato per primi 90 giorni

**Funnel**:
1. RFP / outbound / referral
2. Discovery deep (process mapping, integration audit)
3. Proposal con TCO 12-mesi
4. Implementation kick-off
5. Go-live progressivo (1 venue → roll-out)
6. QBR (quarterly business review)

## 5. Consulenza scheduling come servizio

**Target**: enterprise con bisogni custom non coperti da self-service.

**Esempi**:
- Festival annuale che vuole solver tuning custom (custom soft weight, business rules proprietarie)
- Agenzia security che vuole engine CCNL Vigilanza Privata mappato custom
- Hospitality multi-paese che vuole engine multi-CCNL

**Modello**: subscription enterprise + **canone consulenza ricorrente** (€500-2000/mese) per:
- Solver tuning periodico
- Configurazione regole custom
- Reportistica ad-hoc
- Account manager senior

> **DECISIONE RICHIESTA #7.2**: questo modello è opt-in o disponibile a tutti gli enterprise?

## 6. White-label / OEM

**Target**: agenzie HR, ISV verticali (es. piattaforma gestione festival che vuole modulo scheduling).

**Modello**:
- Brand del partner sopra al prodotto
- Pricing custom (revenue share o lump sum annuale)
- API + UI rebrandable
- Multi-tenancy con isolamento partner-clienti

**Status**: post-launch (fine 2026 / inizio 2027). Non MVP.

## 7. API-only

**Target**: integratori che vogliono usare solo il motore di ottimizzazione (no UI).

**Modello**:
- API key con rate limit tier-based
- Pricing volume-based (€ per 1000 API call o per schedule generato)
- Documentazione developer-grade

**Status**: post-launch. Richiede API pubblica documentata.

## 8. Partner-driven (Consulenti del Lavoro)

**Target**: PMI che usano già un Consulente del Lavoro per payroll e compliance.

**Modello**:
- CdL ha **console multi-tenant gratuita** per gestire i suoi clienti
- CdL referenzia SheetBoss → revenue share **15-20%** ricorrente sulla subscription
- CdL può fare implementation per conto del cliente (ARPA aggiuntivo)

**Vantaggio strategico**: CAC ≈ 0 (acquisizione delegata), il CdL riduce switching cost (paga lui per usarlo, il cliente non sente attrito).

**Vedi** [[partner-program]] per dettagli.

---

## Combinazioni & evoluzione

Un cliente può evolvere fra modelli nel tempo:

```
Self-service trial → Pro paid (12% conversion)
                 → ↗ upgrade Enterprise (10% del Pro entro 12 mesi)
Demo guidata → Pro paid → Implementation paid (cliente cresce)
Pilot pagato → Enterprise annuale (60% per ricorrenze)
```

---

## Sales motion per fase aziendale

| Fase | Modelli prioritari | Modelli rinviati |
|---|---|---|
| **Phase 1 (Validation, primi 10 clienti)** | Demo guidata + Pilot pagato + Self-service | White-label, API-only, Partner program |
| **Phase 2 (Early adopters, 10-50 clienti)** | + Self-service maturo + primi Partner CdL | API-only |
| **Phase 3 (Growth, 50-200 clienti)** | + Implementation paid + Partner CdL maturo | — |
| **Phase 4 (Scale, 200+)** | Tutti, inclusi White-label e API-only | — |

---

Vedi anche: [[pricing-tiers]] · [[sales-playbook]] · [[partner-program]] · [[objections]] · [[../marketing/go-to-market]]
