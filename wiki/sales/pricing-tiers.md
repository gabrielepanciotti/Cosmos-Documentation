---
tags: [sales, pricing, tiers, subscription, canonical]
created: 2026-04-26
sources: "[[../../raw/external/subscription-plans-2026-04-18]]"
owner: gabriele
---

# Pricing Tiers — DOCUMENTO CANONICO

> **Source of truth** per pricing e billing. Qualsiasi altra pagina che cita pricing **deve linkare a questa** e non duplicare numeri.

Definitivo al **2026-04-18** (sostituisce qualsiasi documento precedente).

---

## Modello di pricing

**Per tenant**, 3 piani fissi + estensioni enterprise.

> **Decisione storica**: la `strategy/03-sales` proponeva un modello ibrido **per-user con minimo per-tenant** (€3/€5.50/€9 per user, min €25/€45/€150 per tenant). Questa è stata **scartata** in favore del modello per tenant puro definito in `subscription-plans.md` (2026-04-18) per semplificare billing e onboarding self-service.

## I 3 piani

| Piano | Activities | Max workers per activity | AI assistant | Prezzo (DRAFT) | Target |
|---|---|---|---|---|---|
| **Starter** | 1 | 6 | ❌ | €25 / mese (DRAFT) | Microimprese, valutazione, single venue |
| **Pro** | 1 | 20 | ✅ | €45 / mese (DRAFT) | PMI single-venue con AI completa |
| **Enterprise** | 5 base, **estendibile** | 50 per activity | ✅ | €150 / mese (DRAFT) | Multi-venue, agenzie, gruppi alberghieri |

> **DECISIONE RICHIESTA #6**: i prezzi sopra sono draft proposti dalla `strategy/03-sales`. Devi confermarli o modificarli prima del launch Q3 2026.

### Limiti hard-enforced (lato backend)

- Creazione `Worker` blocca con `LIMIT_EXCEEDED` se il count supera `plan.max_workers_per_activity`
- Creazione `Activity` blocca se il count supera `plan.max_activities` (per enterprise: limite dinamico = 5 + n add-on acquistati)
- Endpoint `/ai-chat`, `/ccnl/*` ritornano `403 PLAN_FEATURE_REQUIRED` se `plan.has_ai = false`

### Add-on enterprise

- **Extra activity** — slot activity aggiuntiva oltre le 5 base. Prezzo TBD.
- **Implementation fee** — onboarding assistito, training, migrazione dati. Prezzo TBD (proposta: €500-2000 una tantum).
- **SLA premium** — supporto prioritario H24, tempo risposta <4h. Prezzo TBD.

> **DECISIONE RICHIESTA #6.1**: prezzi degli add-on enterprise.

---

## Billing cycles

| Cycle | Durata | Comportamento scadenza |
|---|---|---|
| `trial` | **30 giorni** | Una sola volta, non rinnovabile. Alla fine → blocco totale (`expired`) |
| `monthly` | +1 mese (stesso giorno del mese successivo) | Auto-renew di default |
| `yearly` | +1 anno (stessa data anno successivo) | Auto-renew di default. **Sconto 15-20%** rispetto a 12× monthly (DRAFT) |

> **Discrepanza storica**: la `strategy/03-sales` e la `strategy/02-gtm` proponevano **trial 14 giorni**. La doc canonica `subscription-plans.md` (2026-04-18) ha definito **30 giorni**. Trial più lungo = più tempo per "Aha! moment", più rischio di mancata conversione. Da rivalutare con dati post-launch.

### Stati subscription

- `active` — pagante, accesso completo
- `cancelled` — l'utente ha cancellato; resta `active` fino a `subscription_expires_at`
- `expired` — scaduto, accesso bloccato

### Comportamento accesso

| Stato | App | Pagina /subscription |
|---|---|---|
| `active` (anche cancelled-non-scaduto) | ✅ | ✅ |
| `expired` | ❌ 403 `SUBSCRIPTION_EXPIRED` | ✅ Solo per rinnovare |
| `tenant disabled` (admin force) | ❌ 403 `TENANT_DISABLED` | ❌ |

---

## Funnel & conversione

| KPI | Target |
|---|---|
| Trial → Paid conversion | 12% (target da `strategy/03-sales`) |
| Time-to-Value (TTV) | < 7 minuti (primo schedule generato) |
| Activation rate | % che completa primo schedule entro 24h dal signup |

---

## Schema DB (riferimento sintetico)

```python
class Tenant:
    subscription_plan: str         # 'starter' | 'pro' | 'enterprise'
    billing_cycle: str             # 'trial' | 'monthly' | 'yearly'
    subscription_started_at: datetime
    subscription_expires_at: datetime
    auto_renew: bool               # default true (false su trial)
    cancelled_at: datetime | None
    extra_activities: int          # default 0, solo enterprise

class PlanLimits:  # constant in code, non DB
    starter   = (max_activities=1, max_workers=6,  has_ai=False)
    pro       = (max_activities=1, max_workers=20, has_ai=True)
    enterprise= (max_activities=5, max_workers=50, has_ai=True)  # +extra_activities
```

---

## Open questions (da decidere prima di implementare Stripe)

1. **Pagamenti**: Stripe vs Manual invoicing per primi clienti enterprise? *Raccomandazione: Stripe per starter/pro, manual invoicing per enterprise i primi 6 mesi.*
2. **Add-on activities enterprise**: bottone "+1 activity" auto-bill via Stripe, o quote manuale?
3. **Downgrade**: cosa succede se passo da pro a starter ma ho 15 worker? Block? Force-archive dei worker eccedenti?
4. **Trial-to-paid conversion**: form pagamento in-app o redirect a sales call per primi mesi? Per ora trial→expired→admin promuove via console.

---

Vedi anche: [[engagement-models]] · [[sales-playbook]] · [[partner-program]] · [[../finance/business-model]] · [[../finance/unit-economics]]
