---
tags: [finance, business-model, pricing, revenue, kpi]
created: 2026-04-25
sources: ""
---

# Business Model

## Revenue Model

| Model | Description | Status |
|-------|-------------|--------|
| **SaaS Subscription** | Monthly/annual plans — primary revenue stream | Planned (pricing TBD) |
| **Pay-per-Event** | One-off event scheduling | Concept only |
| **Enterprise** | Dedicated support, deployment, custom integrations | Concept only |

## Pricing Tiers (Draft)

Proposed structure — **no prices defined yet**:

| Tier | Target | Includes |
|------|--------|----------|
| **Free** | Evaluation / small teams | Limited workers, single activity, basic solver |
| **Pro** | Single organizer / small business | Full solver, multiple activities, presets, export |
| **Team** | Multi-user organizations | RBAC, team management, shared presets |
| **Enterprise** | Large organizations / agencies | Custom deployment, SLA, integrations, priority support |

### Pricing Decisions Needed
- [ ] Price points per tier (monthly/annual)
- [ ] Worker/event limits per tier
- [ ] Feature gating strategy
- [ ] Free trial duration and scope
- [ ] Annual discount percentage

## Cost Structure

> **Not yet analyzed.** Requires:
> - Infrastructure costs (hosting, DB, compute for solver)
> - Development costs
> - Marketing budget
> - Support costs

## KPI Framework

### Product KPIs (Already Tracked)

| KPI | Description | Target |
|-----|-------------|--------|
| Time to First Schedule | From login to first generated schedule | < 15 min |
| Generation Time | Solver execution time | < 30s (300 seeds) |
| Coverage Rate | % of requirements filled | > 95% |
| Hard Violations | Constraint violations in output | 0 |
| Fairness Index | Hours distribution equity | > 0.8 |
| Manual Edit Rate | Post-generation manual changes | < 10% |
| Regeneration Rate | How often users re-generate | Trending down |

### Business KPIs (To Define)

| KPI | Description | Status |
|-----|-------------|--------|
| MRR / ARR | Monthly/Annual Recurring Revenue | Not tracked |
| CAC | Customer Acquisition Cost | Not tracked |
| LTV | Customer Lifetime Value | Not tracked |
| Churn Rate | Monthly/annual churn | Not tracked |
| NPS | Net Promoter Score | Not tracked |
| Activation Rate | % users who complete first schedule | Not tracked |
| Trial → Paid Conversion | Free trial to paid conversion rate | Not tracked |

## Market Analysis

> **Not yet conducted.** Requires:
> - Market size (TAM/SAM/SOM) for shift scheduling
> - Competitor analysis (Deputy, When I Work, Sling, Humanity, Planday)
> - Competitive positioning matrix
> - Pricing benchmarks from competitors
> - Target market segments validation
