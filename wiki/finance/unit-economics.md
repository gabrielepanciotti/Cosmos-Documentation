---
tags: [finance, unit-economics, kpi, metrics, saas]
created: 2026-04-26
sources: "[[../../raw/external/strategy-03-sales]] [[../../raw/external/strategy-06-finance]]"
---

# Unit Economics & KPI

KPI operativi e finanziari di SheetBoss. **Pagina canonica** per ogni metrica citata altrove (linka qui invece di duplicare).

---

## Metriche prodotto (già tracciate)

| KPI | Definizione | Target | Tracking |
|---|---|---|---|
| **Time to First Schedule** (TTFS) | Tempo dal login al primo schedule generato | < 15 min | App analytics |
| **Time to Value** (TTV) | Tempo dal sign-up all'Aha! moment | < 7 min | App analytics |
| **Generation Time** | Esecuzione del solver (300 seed) | < 30s | Server logs |
| **Coverage Rate** | % requirement coperti dallo schedule | > 95% | In-result metric |
| **Hard Violations** | Violazioni hard constraint nello schedule | = 0 | In-result metric |
| **Fairness Index** | Equità distribuzione ore | > 0.8 | In-result metric |
| **Manual Edit Rate** | Modifiche manuali post-generazione | < 10% | App analytics |
| **Regeneration Rate** | Frequenza re-run del solver | Trending down | App analytics |

---

## Metriche acquisition

### CAC (Customer Acquisition Cost)

```
CAC = (spesa marketing + spesa sales) / numero nuovi clienti acquisiti
```

| Periodo | Target | Note |
|---|---|---|
| Y1 (2026) | < €200 | Calcolo include solo costi diretti, non founder time |
| Y2 (2027) | < €150 | Effetto referral + partner CdL |
| Y3 (2028) | < €100 | Brand recognition + organic traffic |

**Calcolo per canale**:
- Self-service organic: CAC ~€20-50 (solo content + SEO)
- Self-service paid: CAC ~€100-300 (Google Ads, LinkedIn Ads)
- Demo guidata: CAC ~€300-600 (sales time + nurturing)
- Partner CdL: CAC ~€30-80 (commissione ricorrente, no costo upfront)

### CAC Payback Period

```
CAC Payback = CAC / (ARPA × Gross margin)
```

Esempio: CAC €200, ARPA €60, GM 70% → 200 / (60 × 0.70) = **4.8 mesi** ✅

| Target | Soglia |
|---|---|
| Y1 | < 12 mesi |
| Y2 | < 8 mesi |
| Y3 | < 6 mesi |

> Sub-12 mesi = sostenibilità senza grandi round; sub-6 mesi = high-quality SaaS, candidato a Seed VC.

### Activation Rate

```
Activation = % utenti che completano azione critica (primo schedule generato) entro 24h dal sign-up
```

Target: **> 50%** (Y1), **> 70%** (Y3).

Sotto il 30% → rivedere onboarding wizard. Sotto il 50% → Aha! moment non chiaro.

### Trial → Paid Conversion

```
Conversion = clienti paganti / trial avviati
```

| Target | Note |
|---|---|
| Y1: 12% | strategy/03-sales |
| Y2: 15% | post-iterazione onboarding |
| Y3: 20% | mature funnel + brand |

---

## Metriche revenue

### ARPA (Average Revenue Per Account)

```
ARPA = MRR / numero clienti paganti
```

| Periodo | Target |
|---|---|
| Y1 | €60/mese |
| Y2 | €80/mese |
| Y3 | €100/mese |

**Crescita ARPA driver**:
- Mix shift da Starter a Pro/Enterprise
- Add-on enterprise (extra activity, SLA premium)
- Implementation fee enterprise (una tantum, alza ARPA medio del trimestre)
- Annual prepay vs monthly (impatto cash flow, non ARPA puro)

### MRR / ARR

```
MRR = somma subscription mensili attive
ARR = MRR × 12
```

Target growth (vedi [[business-plan]] per proiezioni).

### MRR Net New

```
MRR Net New = New MRR + Expansion MRR - Contraction MRR - Churned MRR
```

| Componente | Description |
|---|---|
| **New MRR** | Nuovi clienti |
| **Expansion MRR** | Upgrade tier, add-on |
| **Contraction MRR** | Downgrade tier, riduzione add-on |
| **Churned MRR** | Cancellazioni |

Tracking pre-requirsto per calcolare NRR.

### NRR (Net Revenue Retention)

```
NRR = MRR cliente coorte / MRR iniziale × 100
```

Misura la capacità di mantenere e crescere i clienti esistenti.

| Target | Soglia |
|---|---|
| > 100% | Healthy SaaS |
| > 110% | Best in class |
| > 130% | Spectacular (Snowflake, Datadog) |

| Periodo | Target SheetBoss |
|---|---|
| Y1 | > 100% |
| Y3 | > 110% |

---

## Metriche retention / churn

### Logo Churn Rate (cliente cancella)

```
Logo Churn = clienti persi nel mese / clienti attivi inizio mese
```

| Periodo | Target |
|---|---|
| Y1 | < 5% mensile (60% annuo) |
| Y2 | < 3% mensile |
| Y3 | < 2% mensile |

> **Strategy/06-finance** raccomanda < 2% mensile per LTV adeguato — feasible solo con lock-in via CCNL compliance e payroll export.

### Revenue Churn Rate

```
Revenue Churn = MRR perso / MRR inizio mese
```

Tipicamente più basso del logo churn (clienti enterprise pesano di più).

### Reasons for churn (da tracciare)

- Costo (downgrade vs cancellazione)
- Mancanza feature (richieste non soddisfatte)
- Competitor (switch)
- Stagionalità (festival annuale, club che chiude estate)
- Acquisizione/cessazione attività cliente
- Bug / problemi tecnici

> **Implementare**: exit survey obbligatoria al cancel + analisi qualitativa quartlerly.

---

## Metriche LTV

### LTV (Lifetime Value)

```
LTV = ARPA × Gross margin × (1 / churn_rate)
```

Esempio: ARPA €60, GM 70%, churn 5%/mese → LTV = 60 × 0.70 × 20 = **€840** (24 mesi vita media)

Esempio Y3: ARPA €100, GM 80%, churn 2%/mese → LTV = 100 × 0.80 × 50 = **€4.000** (50 mesi vita media)

### LTV : CAC ratio

```
LTV:CAC = LTV / CAC
```

| Soglia | Significato |
|---|---|
| < 1 | Rosso: si perde su ogni cliente |
| 1-3 | Marginale, bisogna ottimizzare |
| > 3 | Healthy SaaS |
| > 5 | Best in class, scaleup mode |

| Periodo | Target |
|---|---|
| Y1 | > 3:1 |
| Y3 | > 5:1 |

---

## Metriche engagement (in-app)

| KPI | Definizione | Target |
|---|---|---|
| **DAU/MAU** | Daily Active / Monthly Active | > 30% |
| **Schedule generated/tenant/mese** | Volume scheduling per tenant | > 4 (settimanale) |
| **Worker actively scheduled** | % worker registrati attivi nel mese | > 70% |
| **AI chat usage** | % tenant Pro+ che usa AI chat almeno 1x/mese | > 40% |
| **Self-service feature adoption** (worker portal, swap, bidding) | % tenant che attiva almeno 1 self-service | > 50% |

---

## Metriche partner program

(vedi [[../sales/partner-program]])

| KPI | Y1 target | Y2 target |
|---|---|---|
| CdL attivi (≥1 cliente referenziato) | 5 | 30 |
| % new customers via CdL | 10% | 35% |
| ARPA via CdL | €50 | €80 |
| Retention CdL | > 90% | > 85% |
| Churn cliente via CdL | < 2% | < 2% |

---

## Cohort analysis

> **Pratica raccomandata**: tracciare ogni coorte mensile separatamente per vedere come evolve LTV / churn nel tempo.

Tabella tipica:

| Coorte | M0 | M1 | M3 | M6 | M12 | M24 |
|---|---|---|---|---|---|---|
| Q3 2026 | 100% | 95% | 85% | 75% | 60% | 50% |
| Q4 2026 | 100% | 96% | 88% | 80% | ? | ? |
| ... | | | | | | |

Lettura: la coorte Q3 2026 mantiene il 50% dopo 24 mesi. Permette di calcolare LTV reale (non stimato).

---

## Strumenti tracking (proposta)

| Categoria | Tool consigliato | Costo |
|---|---|---|
| Product analytics | **Posthog** (self-host) | €0 (self-host) |
| Web analytics | **Plausible** (privacy-friendly) | €9/mese |
| CRM | **HubSpot Free** o **Pipedrive** | €0-15/user |
| Subscription metrics | **ChartMogul** o **Stripe metrics native** | €100+/mese o gratis |
| Email automation | **Brevo** (Sendinblue) | €0-25/mese |
| Customer support | **Crisp** o **Intercom** (caro) | €25-100/mese |

---

## North star metric

> **Proposta**: **MRR Net New** come north star unica.

Motivazione: combina acquisition (New MRR), engagement/retention (Churn negativo), upsell (Expansion). Un singolo numero che, se cresce, indica salute del business.

Alternative considerate:
- "Schedule generated/mese" — ottimo proxy product engagement, ma non monetizza
- ARR — lagging indicator, troppo lento per decisioni settimanali
- Active users — vanity metric per SaaS (B2B paga il tenant, non l'utente)

---

Vedi anche: [[business-model]] · [[business-plan]] · [[../sales/pricing-tiers]] · [[../sales/engagement-models]]
