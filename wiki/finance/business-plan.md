---
tags: [finance, business-plan, projections, draft]
created: 2026-04-26
sources: ""
---

# Business Plan — Bozza

> **Status**: BOZZA. Numeri proiettati con assunzioni conservative. Da rivedere e approfondire prima di sottomissione bandi (Resto al Sud richiede business plan formale) o pitch investitori.

---

## Executive summary

**SheetBoss** è una piattaforma SaaS B2B che genera schedule di lavoro ottimizzati per contesti complessi (festival, eventi multi-giorno, hospitality stagionale, security 24/7). Il differenziatore è un **solver constraint-based deterministico** con compliance CCNL nativa e layer conversazionale AI.

- **Mercato**: PMI italiane in ristorazione, hospitality, retail, security, eventi (TAM stimato Italia: ~€80M/anno; SAM iniziale: ~€8M).
- **Modello**: SaaS subscription per tenant (3 tier: €25/€45/€150 mese DRAFT) + add-on enterprise + partner program CdL.
- **Stage**: prodotto in beta avanzata, launch commerciale Q3 2026.
- **Team**: founder tecnico full-stack ([[team#gabriele-panciotti]]); roadmap di hire team commerciale + customer success entro Q2 2027.
- **Funding richiesta**: €40-60K (bando Resto al Sud / Autoimpiego) per Q4 2026; €200-500K Smart&Start nel 2027; round Seed €500K-1.5M nel 2028.

---

## Mercato

### Problema

Le PMI italiane in settori ad alto turnover orario soffrono di:
- **Caos comunicazione turni** (WhatsApp, Excel, fogli stampati)
- **Violazioni CCNL involontarie** (riposo 11h, tetto 48h, maggiorazioni notturne)
- **Costi del lavoro non controllati** (straordinari non pianificati, maggiorazioni non considerate)
- **Stress manageriale** (ore di lavoro per generare uno schedule manualmente)
- **Conflitti dipendenti** (assegnazioni non eque, no trasparenza)

> **Costo del lavoro come % del fatturato** (`strategy/02-gtm`):
> - Ristorazione: 30-35%
> - Hospitality: 28-35%
> - Retail: 12-18%

Anche un'ottimizzazione del 2-5% sul costo del lavoro = ROI immediato per il cliente.

### Soluzione

Schedule generation automatica con:
- **Hard constraint enforcement** (CCNL by default, mai violati silenziosamente)
- **Soft constraint optimization** (fairness, skill match, cost optimization)
- **Multi-generation exploration** (300 seed, top 100 risultati ranked)
- **Explainability nativa** (perché questo lavoratore? top-3 alternative)
- **AI conversazionale** ("sposta Marco da venerdì a sabato")
- **Audit trail immutabile** (override tracciabili)
- **Export payroll** verso software paghe più diffusi

### Mercato addressable

#### TAM (Total Addressable Market) — Italia

PMI in settori target con bisogno di scheduling:

| Settore | Aziende stimate | Spesa media SW HR/anno | Mercato annuo |
|---|---|---|---|
| Ristorazione | 200K esercizi | €200-500 | €40-100M |
| Hospitality (alberghi+B&B) | 30K strutture | €500-2K | €15-60M |
| Retail con turni | 100K esercizi | €100-300 | €10-30M |
| Security/vigilanza | 5K aziende | €1K-5K | €5-25M |
| Festival/eventi | 5K organizzatori (anno) | €500-2K | €2.5-10M |
| **TAM Italia** | | | **~€72-225M/anno** |

#### SAM (Serviceable Available Market) — early reachable

Restringendo a:
- PMI 5-50 dipendenti
- Geo Italia (centro-nord prima, sud poi)
- Settori con CCNL coperti (turismo, commercio, pubblici esercizi)

Stimato: **~10-15% del TAM = €7-25M/anno**

#### SOM (Serviceable Obtainable Market) — 3 anni

Realistic target:
- Y1 (2026 launch + 4 mesi): 30-50 clienti, MRR ~€2K → €25K ARR
- Y2 (2027): 300-500 clienti, MRR ~€20K → €240K ARR
- Y3 (2028): 1500-2500 clienti, MRR ~€100K → €1.2M ARR

---

## Concorrenza

### Competitor diretti

| Player | Forza | Debolezza | Differenziale SheetBoss |
|---|---|---|---|
| **Deputy** | Brand globale, UX | Generic US-centric, no CCNL | Compliance CCNL nativa |
| **When I Work** | Mass market, free tier | Basic, no optimization | Solver constraint-based |
| **Sling/Toast** | Restaurant focus US | No EU, no italiano | Italiano nativo + integrazioni payroll IT |
| **Combo (FR)** | Eu, growing in IT | Generico, no AI | AI conversazionale + explainability |
| **Shyfter (BE)** | Belga, presente EU | UI dated | Modern stack, AI-driven |
| **Planday (UK)** | Xero ecosystem, mature | High-touch sales | Self-service + CdL partner program |

### Competitor indiretti

- **Excel / Google Sheets** (~70% delle PMI italiane usa ancora questi)
- **WhatsApp** + agenda cartacea (microimprese)
- **TeamSystem / Zucchetti scheduling modules** (legacy, costosi, lenti)

### Differenziatori chiave SheetBoss

1. **CCNL-aware solver** (nessuno dei competitor lo fa nativamente in Italia)
2. **Explainability AI** (nessuno lo fa)
3. **Multi-generation exploration** (nessuno lo fa)
4. **Stack moderno + UX 2026-grade** (vs incumbent legacy)
5. **Partner program CdL** (canale unico in Italia)

Vedi [[../marketing/go-to-market]] per posizionamento dettagliato.

---

## Team

> Vedi [[../people/team]] per dettagli aggiornati.

**Oggi**:
- Gabriele Panciotti — Founder & CTO, full-stack development, architettura, AI

**Pianificato (post-funding Smart&Start, 2027)**:
- Co-founder commerciale / CEO se entra equity partner
- Hire #1: Customer Success Manager (Q1 2027)
- Hire #2: Frontend developer (Q2 2027)
- Hire #3: Sales/Growth (Q3 2027)
- Advisor (3-5 figure): CdL senior, ex-CEO scheduling SaaS, GTM expert

---

## Operations & infrastructure

- **Hosting**: Hetzner VPS + Coolify (bare-metal cost-optimized) — vedi `strategy/06-finance`
- **Stack**: FastAPI (async) + React 18 + PostgreSQL 16 — vedi [[../engineering/architecture]]
- **AI**: Anthropic Claude API (con semantic caching post-Q2 2026)
- **CI/CD**: GitHub Actions
- **Monitoring**: pianificato (Prometheus + Grafana, Q3 2026)
- **Compliance**: GDPR by design, audit log immutabile, no biometric data, geofencing locale

---

## Proiezioni finanziarie 3 anni (DRAFT conservative)

> **Assunzioni**:
> - ARPA crescente da €60 (Y1) a €100 (Y3)
> - Churn mensile decrescente: 5% Y1, 3% Y2, 2% Y3
> - CAC decrescente: €200 Y1, €150 Y2, €100 Y3 (effetto referral, brand, partner)
> - Trial → paid conversion: 12% Y1, 15% Y2, 20% Y3
> - Costi: bootstrap → +€10K/mese hire da Y2

### Conto economico (k€)

| Voce | Y1 (2026) | Y2 (2027) | Y3 (2028) |
|---|---|---|---|
| **Ricavi subscription** | 12 | 145 | 720 |
| **Ricavi una tantum** (impl. fee, pilot) | 5 | 40 | 150 |
| **Ricavi totali** | **17** | **185** | **870** |
| Costo infrastruttura | -3 | -10 | -30 |
| Costo AI API | -2 | -25 | -90 |
| Costo strumenti SaaS | -3 | -8 | -20 |
| Costo personale (escluso founder) | 0 | -120 | -350 |
| Costo founder (valorizzato) | -36 (opportunità) | -50 (stipendio) | -60 |
| Marketing | -5 | -40 | -120 |
| Servizi (legali, contabili, consulenza) | -8 | -15 | -30 |
| Eventi & partner | -2 | -10 | -30 |
| **Costi totali** | **-59** | **-278** | **-730** |
| **Risultato operativo** | **-42** | **-93** | **+140** |
| Bandi/grants (Resto al Sud, Smart&Start) | +25 | +200 | 0 |
| Round seed | 0 | 0 | +1.000 (a fine anno) |
| **Risultato netto** | **-17** | **+107** | **+1.140** |
| **Cash position end of year** | **+8** (Y0 + bootstrap + bando - perdita) | **+115** | **+1.255** |

> **Disclaimer pesante**: queste sono proiezioni di scuola, non un modello finanziario rigoroso. Per pitch a VC serve un **modello a 5 anni con sensitivity analysis** (3 scenari: pessimistic / base / optimistic) — da costruire con commercialista o consulente specializzato.

### Use of funds (per round)

**Bando Resto al Sud (€60K Q4 2026)**:
- 40% (€24K) marketing & customer acquisition
- 25% (€15K) freelance support (designer, content, growth)
- 20% (€12K) infra + AI API + tooling
- 15% (€9K) legali + IP + bandi consulenza

**Smart&Start (€300K Q2 2027)**:
- 50% (€150K) hire team (3 persone × 6 mesi)
- 25% (€75K) marketing scaling
- 15% (€45K) infra scaling + tooling enterprise
- 10% (€30K) legali, certificazioni, espansione EU

**Seed round (€1M Q1 2028)**:
- 60% (€600K) hire (5+ persone) e team consolidation
- 25% (€250K) marketing + sales motion EU
- 10% (€100K) infra & R&D
- 5% (€50K) operations, legal, banking

---

## Roadmap milestones

| Milestone | Quando | KPI primario |
|---|---|---|
| **MVP feature-complete + pricing setup** | Q3 2026 | All P1 backlog complete |
| **Launch commerciale + primi 10 clienti** | Q3-Q4 2026 | 10 clienti paganti |
| **50 clienti + €3K MRR** | Q1 2027 | Operating breakeven |
| **First hire (CSM)** | Q1 2027 | Tempo founder liberato |
| **150 clienti + €12K MRR** | Q2 2027 | Smart&Start submitted |
| **Smart&Start funded** | Q3 2027 | €300-500K cassa |
| **500 clienti + €40K MRR** | Q4 2027 | Seed round prep |
| **Seed round closed** | Q1 2028 | €500K-1.5M raccolti |
| **Espansione EU (Spagna o Francia)** | Q3 2028 | Primi 50 clienti EU |
| **2.000 clienti + €150K MRR** | Y3 end (2028) | Profitability + scale |

---

## Rischi principali

| Rischio | Probabilità | Impatto | Mitigazione |
|---|---|---|---|
| **PMF non raggiunto** | Media | Critico | Beta con 10 clienti pre-launch; iterazione rapida; pivot se segnale debole |
| **Lead generation fallisce** | Media | Alto | Multi-canale (PLG + demo + partner CdL); test budget marketing minimo €1K/mese pre-launch |
| **Concorrenza aggressiva** | Bassa | Alto | IP protection (segreto industriale solver); first-mover su CCNL Italia |
| **Burn out founder** (single) | Alta | Critico | Hire CSM entro Q1 2027 per scaricare ops; mentorship/advisor |
| **Compliance CCNL bug** | Bassa | Critico | Audit periodico CdL partner; manleva nel ToS; assicurazione D&O futura |
| **Funding non arriva** | Media | Alto | Bootstrap viabile fino a €5K MRR; bandi multipli in parallelo |
| **AI API costs explode** | Media | Medio | Semantic caching obbligatorio entro 50 tenant; routing modelli; soglia inclusa nel piano |

---

## Pitch sintetico (1 paragrafo)

> SheetBoss è una piattaforma SaaS che genera automaticamente schedule di lavoro ottimizzati per le PMI italiane in settori ad alto turnover (ristorazione, hospitality, security, eventi). A differenza dei competitor generici (Deputy, When I Work) o legacy (Zucchetti), abbiamo un solver constraint-based con compliance CCNL nativa e un layer AI conversazionale che rende lo scheduling immediato. Modello SaaS per tenant (€25-150/mese), launch Q3 2026, con un mercato italiano di ~€80M/anno e un partner program esclusivo con i Consulenti del Lavoro che azzera il CAC.

---

Vedi anche: [[business-model]] · [[unit-economics]] · [[funding-roadmap]] · [[../product/roadmap]] · [[../sales/pricing-tiers]]
