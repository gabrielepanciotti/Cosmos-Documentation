---
tags: [finance, business-model, revenue, kpi, monetization]
created: 2026-04-26
sources: "[[../../raw/external/strategy-03-sales]] [[../../raw/external/strategy-06-finance]]"
owner: gabriele
---

# Business Model

Modello di business di SheetBoss. Per pricing concreto vedi [[../sales/pricing-tiers]] (canonica). Per metriche operative vedi [[unit-economics]].

---

## Revenue model

### Stream principale: SaaS Subscription per tenant

| Stream | Tipo | % attesa revenue Y1 | % attesa Y3 |
|---|---|---|---|
| **Subscription monthly/yearly** | Ricorrente, primary | 75% | 65% |
| **Implementation fee enterprise** | Una tantum | 15% | 10% |
| **Pilot pagati per evento** | Una tantum | 5% | 5% |
| **Add-on enterprise** (extra activity, SLA premium) | Ricorrente | 3% | 10% |
| **Consulenza scheduling** | Ricorrente custom | 2% | 5% |
| **Partner program (revenue share inverso)** | — | 0% | -3% (costo, non revenue) |
| **API-only metered** (futuro) | Ricorrente volume | 0% | 5% |

**Pricing canonico**: 3 tier (starter/pro/enterprise) per tenant. Vedi [[../sales/pricing-tiers]].

### Cosa NON è revenue model

- ❌ Pubblicità (no ad-supported tier)
- ❌ Vendita dati anonimizzati (rischio reputazionale + GDPR)
- ❌ Marketplace transaction fee (no marketplace nel core)
- ❌ Hardware (puro software)

---

## Unit economics target

| Metrica | Target Y1 | Target Y3 | Fonte |
|---|---|---|---|
| **ARPA** (Average Revenue Per Account) | €60/mese | €100/mese | strategy/06-finance |
| **CAC** (Customer Acquisition Cost) | < €200 | < €300 | strategy/06-finance |
| **CAC Payback** | < 12 mesi | < 6 mesi | strategy/03-sales + 06-finance |
| **LTV** (Lifetime Value) | €1.500 | €3.000 | calcolato: ARPA × (1/churn) |
| **LTV:CAC** | > 3:1 | > 5:1 | strategy/03-sales |
| **Gross margin** | 70% | 80% | tipico SaaS |
| **Monthly churn** | < 5% | < 2% | strategy/06-finance |
| **NRR** (Net Revenue Retention) | > 100% | > 110% | strategy/03-sales |
| **TTV** (Time-to-Value) | < 7 minuti | < 5 minuti | strategy/02-gtm |
| **Trial → paid conversion** | 12% | 18% | strategy/03-sales |
| **Activation rate** (% completa primo schedule) | > 50% | > 70% | da definire |

Vedi [[unit-economics]] per dettagli su ogni metrica.

---

## Cost structure (stimata)

### Fase pre-launch (oggi)

| Voce | Costo mensile |
|---|---|
| Infrastruttura (Hetzner VPS + Cloudflare) | €40-70 |
| Domini + SaaS tools (vari) | €30-50 |
| Software dev (IDE, GitHub, etc.) | €20-50 |
| AI API (Anthropic, OpenAI) — pre-launch | €50-150 |
| **TOTALE pre-launch** | **€140-320 mensili** |

### Fase post-launch (2026 Q4 — primi 50 clienti)

| Voce | Costo mensile |
|---|---|
| Infrastruttura scalata | €100-250 |
| AI API (con caching attivo, semantic routing) | €200-800 |
| Email provider (MS Graph) | €30-100 |
| Stripe fee (2.5% MRR) | variabile |
| Tooling commerciale (CRM, marketing) | €100-300 |
| Servizi legali / contabili | €300-500 |
| Marketing (paid ads, content) | €500-2000 |
| Eventi (fiere, partner) | €500/evento |
| **TOTALE early stage** | **€2.000-5.000 mensili** |

### Fase scale (2027+ con team)

Aggiunte:
- Stipendi team (1-3 hire iniziali): €5-12K/mese
- Account manager / customer success: €3-5K/mese
- Crescita marketing: €2-5K/mese

> **Decisione strategica chiave**: il modello rimane **gestibile sotto i €500/mese di costi infrastruttura** fino a ~€10K MRR (vedi `strategy/06-finance` — soglia per migrare ad architetture cloud-managed). Bare-metal Hetzner + Coolify = saving €1K/anno su AWS.

---

## Path to profitability

| Trimestre | MRR target | Clienti attivi | Status |
|---|---|---|---|
| 2026 Q3 (Launch) | €0 | 0-5 (pilot) | Pre-revenue |
| 2026 Q4 | €1K | 15-25 | Validation |
| 2027 Q1 | €3K | 50 | Early adopters |
| 2027 Q2 | €7K | 100 | **Operating breakeven** stimato |
| 2027 Q3 | €15K | 200 | Profitability su costi operativi |
| 2027 Q4 | €30K | 400 | Profitable + reinvest in growth |
| 2028 | €100K+ | 1500+ | Scale-up |

> **Stima conservativa**. Soglia di breakeven operativo a **3-10 clienti paganti** (€147-490 MRR) menzionata in `strategy/06-finance` si riferisce ai costi vivi infra; il breakeven completo (incluso tempo founder valorizzato a costo opportunità) richiede 50+ clienti paganti.

---

## Funding needs (riferimento [[funding-roadmap]])

| Fase | Cifra cumulata | Use of funds principale |
|---|---|---|
| Bootstrap | €15K | Costituzione, infra primo anno, marchio, sviluppo MVP rifinitura |
| Bando + voucher | + €50K | Marketing, primi hire freelance, mostra/eventi |
| Smart&Start | + €200-500K | Hire team (2-3 persone), scaling marketing |
| Seed round | + €500K-1.5M | Expansion EU, hire growth, account manager |

---

## Strategie di monetizzazione avanzate (post-launch)

### A. Annual prepay con sconto 15-20%
Cash flow boost critico per i primi 18 mesi. Sconto pari a "2 mesi gratis" rispetto al mensile.

### B. Freeze pricing per clienti early
"Lifetime locked-in price" per i primi 100 clienti — barriera al churn + valore percepito.

### C. Feature gating progressivo
- Compliance CCNL completa = solo Pro+
- AI chat = solo Pro+
- Multi-activity = solo Enterprise
- Vedi `strategy/03-sales` — strategia "Upsell tramite Feature Gating"

### D. Add-on a consumo
- AI message pack (n messaggi/mese inclusi, eccedenza a consumo)
- Generation pack (n schedule/mese, surge pricing per evento)
- Storage extra (per archiviazione storico anni)

### E. Partner revenue share inverso
Ogni cliente onboarded via CdL → costo = 15-20% della subscription (verso CdL). Compensato da CAC ≈ 0.

---

## Rischi business model e mitigazione

| Rischio | Probabilità | Impatto | Mitigazione |
|---|---|---|---|
| **Churn elevato** per stagionalità (festival una volta l'anno) | Alta | Alto | Pricing pay-per-event + feature anti-churn (CCNL compliance, payroll export = stickiness) |
| **CAC esplode** se PLG self-service non converte | Media | Alto | Demo guidata + partner CdL come fallback canale a basso CAC |
| **Bill shock AI API** (cliente con uso intensivo chat) | Media | Medio | Rate limiting + franchigie mensili + paywall on overage |
| **Pricing non sostiene mercato Italia** (PMI tirano sul prezzo) | Media | Medio | Tier starter aggressivo + pilot pagato per testare prezzi |
| **Competitor con prezzo inferiore** (es. integratore italiano fa fork) | Bassa | Critico | IP protection + lock-in via integrazioni payroll + partner program |
| **Scarsa adozione self-service** | Media | Alto | TTV < 7 min + onboarding wizard + Aha! moment via primo schedule |

---

## Comparable benchmarks (B2B SaaS Europa, scheduling/HR)

| Player | Pricing tipico | Stage | Note |
|---|---|---|---|
| **Deputy** | $4.5/user/mese | Public, US | Globale, no Italia-specific |
| **When I Work** | $1.5-3/user/mese | Public, US | Mass market, basico |
| **Sling** | $1.7/user/mese | Acquired by Toast | Restaurant focus |
| **Humanity** | $3-5/user/mese | TCP Software | Mid-market |
| **Planday** | €3-6/user/mese | Xero acquired | EU presence |
| **Shyfter** | €4/user/mese | Belga, EU growing | Concorrente diretto EU |
| **Combo** | €2-5/user/mese | Francese | Concorrente diretto FR/IT |

> **Posizionamento SheetBoss**: prezzi premium su feature compliance CCNL + explainability AI. Non competiamo sul prezzo basso (mass market), ma sul valore (CCNL compliance + AI nativa). Vedi [[../marketing/go-to-market]].

---

Vedi anche: [[../sales/pricing-tiers]] (canonica) · [[unit-economics]] · [[business-plan]] · [[funding-roadmap]] · [[../sales/engagement-models]]
