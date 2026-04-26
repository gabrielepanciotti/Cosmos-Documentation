---
tags: [product, features, catalog, mvp, roadmap]
created: 2026-04-26
sources: "[[../../raw/2026-04-25_pre-restructure/docs/09-roadmap.md]]"
---

# Catalogo Funzionalità

Catalogo completo di **tutte** le funzionalità: presenti, in sviluppo, pianificate, future. Aggiornato al 2026-04-26.

> **Nota**: la lista canonica delle priorità di sviluppo è in `C:/srv/SheetBoss/.claude/docs/backlog.md`. Questo documento è la **vista business** del catalogo (non lista task tecnici).

---

## Funzionalità implementate (presenti in produzione)

### Core scheduling
- ✅ Creazione eventi multi-giorno timezone-aware
- ✅ Gestione lavoratori (ruoli, skill, vincoli individuali, certificazioni con scadenze)
- ✅ Finestre di disponibilità (hard "non disponibile" / soft "preferito")
- ✅ Pattern di disponibilità ricorrenti (weekly, weekends-only, custom)
- ✅ Requisiti di staffing (blocchi turno, lavoratori richiesti, priorità per ruolo)
- ✅ Regole e pesi configurabili (10 hard + 11 soft + 2 penalty)
- ✅ Generazione schedule con workflow preview → approve
- ✅ Versioning con deduplicazione per signature
- ✅ Esplorazione multi-generazione (300 seed, top 100 ritornati)

### Solver engine (CCNL-aware)
- ✅ Hard constraint: NO_OVERLAP, RESPECT_AVAILABILITY, MIN_REST_HOURS (11h riposo giornaliero CCNL)
- ✅ Tetto orario settimanale + medio (48h CCNL su quadrimestre/semestre)
- ✅ Soft constraint: fairness, skill match, riposo preferito, weekend balance
- ✅ Penalty: maggiorazione notturna, straordinario
- ✅ Explainability — top-3 candidati per assegnazione con breakdown punteggio
- ✅ Cost-optimization (maggiorazioni notturne/straordinarie come soft cost)
- ✅ Auto-scheduling settimanale one-click
- ✅ Recurring weekly solver con orizzonte multi-mese
- ✅ Enforcement skill level minimo su requirement pattern
- ✅ Profiling validato su dataset grandi (50+ worker, 200+ requirement)

### Compliance & legal
- ✅ Engine CCNL nel solver (hard constraint dinamici per contratto)
- ✅ Schema DB profili contrattuali (`ccnl_versions` con `valid_from` / `valid_to`)
- ✅ API gestione profili CCNL
- ✅ UI selezione CCNL nel Builder
- ✅ Sistema alert violazioni normative real-time
- ✅ Modello certificazioni worker con scadenze (HACCP, antincendio, etc.) — auto-blocco se scadute
- ✅ Audit log immutabile per override manuali (hash + timestamp + IP + user_id)

### Layer conversazionale AI (v1.0)
- ✅ Architettura NLP engine
- ✅ Integrazione Claude API backend
- ✅ Action dispatcher NLP-to-API
- ✅ Comandi modifica turni via chat ("sposta Marco da venerdì a sabato")
- ✅ Interrogazioni dati via chat ("chi lavora venerdì sera?")
- ✅ Conflict resolution conversazionale
- ✅ Chat UI floating component

### Employee experience (self-service)
- ✅ Ruolo worker con permessi limitati
- ✅ Portale worker — vista turni personali
- ✅ Shift bidding — pubblicazione turni aperti + candidatura + approvazione
- ✅ Peer-to-peer swap — richiesta + workflow approvazione
- ✅ Time & attendance — timbratura GPS con geofencing locale (no GPS continuo per GDPR)
- ✅ Report presenze e scostamenti

### Intelligence finanziaria & operativa
- ✅ Schema DB costi, budget, revenue
- ✅ Dashboard labor cost tracking real-time
- ✅ API integrazione POS (stub)
- ✅ Sales forecasting engine
- ✅ Manager logbook digitale

### Multi-tenancy & subscription
- ✅ Isolamento tenant rigoroso (`tenant_id` da auth, mai dal payload)
- ✅ 3 piani subscription (starter / pro / enterprise) — vedi [[../sales/pricing-tiers]]
- ✅ Trial 30 giorni one-shot
- ✅ Billing cycle: monthly / yearly con auto-renew
- ✅ Estensione enterprise: extra_activities come add-on
- ✅ Console admin piattaforma (`/admin/tenants`)
- ✅ RBAC enforcement (admin / manager / viewer / worker)

### Auth & security
- ✅ JWT Bearer + httpOnly cookies (transizione completata)
- ✅ Refresh token rotation
- ✅ CSRF protection
- ✅ Rate limiting su endpoint critici
- ✅ Account activation token + onboarding wizard
- ✅ Email provider switch (MS Graph + Gmail API)
- ✅ Audit logging azioni sensibili

### Export & integrazioni
- ✅ Export PDF client-side (jspdf)
- ✅ Export CSV server-side
- ✅ Export base CSV/JSON per payroll (formati Zucchetti / TeamSystem / PagheWeb specifici TBD)

### Stack tecnico
- ✅ Backend FastAPI async (migrazione completata da Flask, 25/25 blueprint)
- ✅ Database PostgreSQL 16 con UUID PK
- ✅ Frontend React 18 + Vite + Tailwind CSS
- ✅ Docker Compose (dev + prod)
- ✅ CI/CD GitHub Actions
- ✅ 134/134 test passanti

---

## In sviluppo (Q2 2026)

- 🔧 Interfaccia console cliente tenant (`/subscription`) per gestione piano
- 🔧 Add-on activities enterprise (acquisto incrementale)
- 🔧 Schedule editing post-generazione (PUT assignments)
- 🔧 Conflict resolution UI per schedule infeasible
- 🔧 Worker preferences UI
- 🔧 Refactoring Builder.jsx in componenti per sezione
- 🔧 Multi-tenant UI (tenant switcher)
- 🔧 Export payroll formati specifici (RILPRE per TeamSystem, XML TRRIPW per Zucchetti)
- 🔧 Rules table per persistenza constraint/weights
- 🔧 Integrazione Stripe per pagamenti

---

## Pianificate (post-launch Q3 2026)

### Marketplace template di settore
- 📋 Preset configurazione completi per: ristorazione, hospitality, security, festival, retail
- 📋 Template scaricabili e customizzabili
- 📋 Community-driven (utenti possono condividere preset)

### Integrazioni payroll certificate
- 📋 Zucchetti (XML TRRIPW)
- 📋 TeamSystem (RILPRE posizionale)
- 📋 PagheWeb
- 📋 Excel multi-formato

### Mobile companion app
- 📋 App nativa worker (vista turni, swap, bidding, timbratura)
- 📋 App manager (notifiche, override approvazioni)
- 📋 React Native o Flutter — TBD

### Marketplace integrazioni
- 📋 Slack — notifiche turni
- 📋 WhatsApp Business — notifiche worker
- 📋 Google Calendar / iCal — export ICS
- 📋 n8n — workflow automation
- 📋 Zapier — trigger generici

### Partner program (Consulenti del Lavoro)
- 📋 Console multi-tenant gratuita per CdL
- 📋 Revenue share 15-20% su clienti referenziati
- 📋 Co-branding e white-label opzionale
- 📋 Vedi [[../sales/partner-program]]

### Compliance avanzata
- 📋 SOC 2 Type II compliance
- 📋 ISO 27001
- 📋 DPA template per clienti enterprise
- 📋 Engine CCNL esteso (oltre Turismo, Commercio): Pubblici Esercizi, Vigilanza Privata, Logistica

---

## Future / esplorative (post-v2.0, 2027+)

- 🔮 Demand forecasting (volume + assegnazione automatica fabbisogni)
- 🔮 Engine multi-paese (Spagna, Francia, UK) con CCNL/labor law equivalenti
- 🔮 White-label completo per agenzie HR
- 🔮 API marketplace pubblico per integratori third-party
- 🔮 AI predictive (no-show prediction, churn prediction su workforce)
- 🔮 Advanced solver: OR-Tools CP-SAT come alternativa al greedy
- 🔮 Expansion verticale: scheduling logistica, scheduling clinico, scheduling produzione

---

## Funzionalità esplicitamente NON in scope

- ❌ Payroll completo (calcolo busta paga end-to-end)
- ❌ Gestione assenze, ferie, malattia (limitato a interfaccia con sistemi esistenti)
- ❌ Recruiting / onboarding HR completo
- ❌ Performance review
- ❌ Real-time collaborative editing dello schedule (single-editor con audit)

---

## Catalogo per area (vista funzionale)

| Area | Funzionalità chiave |
|---|---|
| **Scheduling** | Multi-day events, multi-generation, versioning, audit |
| **Compliance** | CCNL engine, certifications, audit log, alert real-time |
| **AI** | NLP chat, explainability, action dispatcher |
| **Self-service** | Worker portal, bidding, swap, timbratura |
| **Finance** | Labor cost dashboard, sales forecasting, payroll export |
| **Admin** | Multi-tenant, RBAC, subscription management |

---

Vedi anche: [[vision-and-scope]] · [[roadmap]] · [[../engineering/scheduler-engine]] · [[../sales/pricing-tiers]]
