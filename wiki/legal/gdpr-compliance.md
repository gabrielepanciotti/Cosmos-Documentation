---
tags: [legal, gdpr, privacy, compliance, dpia]
created: 2026-04-26
sources: "[[../../raw/external/strategy-04-compliance]]"
---

# GDPR & Privacy Compliance

SheetBoss tratta dati personali di lavoratori (nome, ruolo, disponibilità, presenze, ore lavorate, certificazioni). È quindi **soggetto al GDPR** (Reg. UE 2016/679) come **Responsabile del trattamento** (Data Processor) per conto dei clienti aziendali (Titolari).

---

## Ruoli GDPR

| Ruolo | Soggetto | Responsabilità |
|---|---|---|
| **Titolare del trattamento** (Controller) | Azienda cliente di SheetBoss | Decide finalità e mezzi del trattamento dei propri dipendenti |
| **Responsabile del trattamento** (Processor) | SheetBoss SRL | Tratta i dati per conto del Titolare, secondo istruzioni nel DPA |
| **Sub-responsabili** (Sub-processor) | Hosting provider, email provider, AI provider | Trattano dati per conto del Processor con autorizzazione del Titolare |
| **Interessati** (Data Subjects) | Lavoratori | Persone fisiche i cui dati sono trattati |

> **Implicazione operativa**: SheetBoss deve fornire al cliente un **DPA (Data Processing Agreement)** firmato come allegato al contratto SaaS.

---

## Categorie di dati trattati

| Categoria | Esempi in SheetBoss | Sensibilità |
|---|---|---|
| **Dati identificativi** | Nome, cognome, email, ruolo aziendale | Standard |
| **Dati lavorativi** | Skill, certificazioni (HACCP, antincendio), CCNL applicato | Standard |
| **Dati operativi** | Disponibilità, turni assegnati, ore lavorate, swap richiesti | Standard |
| **Dati biometrici/sanitari** | NESSUNO trattato (escluso esplicitamente) | N/A |
| **Geolocalizzazione** | Solo geofencing **locale** per timbratura (token boolean, no coordinate) | Sensibile — gestito con cautela |
| **Audit / log** | Override manuali, modifiche schedule | Standard |

> **Decisione presa**: SheetBoss **NON** tratta dati biometrici (impronta, riconoscimento facciale, eccetera) e **NON** invia coordinate GPS al server. Solo verifica boolean "è in zona". Vedi `strategy/04-compliance` — sanzione Garante 50.000€ provvedimento 135/2025 per geolocalizzazione continua: **rischio specificamente mitigato**.

---

## Adempimenti SheetBoss come Processor

### Obbligatori

- [ ] **DPA template** redatto e firmato dai clienti
- [ ] **Registro trattamenti** ex art. 30 GDPR (interno)
- [ ] **Informativa privacy** per il SaaS (visitatori sito + utenti registrati)
- [ ] **Cookie policy** + banner consenso (CMP) sul sito marketing
- [ ] **Procedure di data breach notification** (72h al Garante + clienti)
- [ ] **Designazione DPO** (Responsabile Protezione Dati) se applicabile (vedi sotto)
- [ ] **Audit sub-processor** (verifica conformità hosting, email, AI provider)
- [ ] **Misure di sicurezza tecniche e organizzative** documentate (cifratura at-rest, in-transit, access control)

### Quando serve un DPO?

Il DPO è **obbligatorio** ex art. 37 GDPR se:
- Trattamento sistematico su larga scala di dati sensibili
- Monitoraggio sistematico su larga scala di interessati
- Autorità pubblica

**Per SheetBoss**: non obbligatorio in fase startup (volume basso). Diventa **fortemente consigliato** quando:
- 1000+ tenant attivi
- Estensione a dati sensibili (sanitari, biometrici)
- Espansione settore pubblico

> **DECISIONE RICHIESTA**: nominiamo DPO esterno (€200-500/mese) o aspettiamo soglia critica?

### Misure tecniche di sicurezza (raccomandate)

- ✅ **TLS 1.3** per dati in transito (Caddy/Let's Encrypt)
- ✅ **Cifratura at-rest** del database (Postgres encryption + cloud encryption)
- ✅ **Backup automatici** con cifratura
- ✅ **Hashing password** (bcrypt)
- ✅ **JWT + httpOnly cookies + CSRF** per session
- ✅ **Audit log** immutabile
- ✅ **Rate limiting** + WAF
- 📋 **Penetration test** annuale (post-launch)
- 📋 **SOC 2 Type II** (post-200 clienti)
- 📋 **ISO 27001** (post-1000 clienti, opzionale)

---

## Sub-processor da dichiarare nel DPA

| Provider | Servizio | Localizzazione dati | Documento di conformità |
|---|---|---|---|
| **Hetzner** (proposto) | Hosting infra (server) | Germania (Falkenstein/Helsinki) | DPA Hetzner standard |
| **Anthropic** | Claude API per AI chat | USA | DPA Anthropic + clausole SCC |
| **Microsoft Graph** | Email transazionali | EU | DPA Microsoft + clausole SCC |
| **Google Gmail API** | Email transazionali (alternativa) | EU/USA | DPA Google + SCC |
| **Stripe** (futuro) | Pagamenti | USA + Irlanda | DPA Stripe + SCC |
| **Sentry** (eventuale) | Error monitoring | USA o EU | DPA Sentry |

> **Nota**: ogni sub-processor extra-EU richiede **clausole contrattuali standard** (SCC) o adeguate garanzie. Privacy Shield non più valido (Schrems II).

> **DECISIONE RICHIESTA**: hosting confermato Hetzner (DE/FI) o si valuta provider 100% Italia (es. Aruba, IRideos)? Hetzner è raccomandato per costo (cfr. `strategy/06-finance`) ma alcuni clienti enterprise potrebbero preferire data residency Italia.

---

## DPIA (Data Protection Impact Assessment)

DPIA obbligatoria per trattamenti **ad alto rischio** (art. 35 GDPR). Per SheetBoss:

- ❌ **Non obbligatoria di default** — trattiamo dati standard di lavoratori, no profilazione automatica decisionale
- ⚠️ **Diventa raccomandata** se:
  - Sistema AI di chat generativo
  - Decisioni automatizzate con effetti significativi (es. assegnazione turni che pregiudica reddito)
  - Time & attendance con geofencing

> **Strategia**: redigere DPIA template fornibile ai clienti (Titolari) per il loro uso, non come obbligo nostro.

---

## Diritti degli interessati

I lavoratori (interessati) hanno diritto a:

| Diritto | Implementazione SheetBoss |
|---|---|
| **Accesso** | Worker portal espone dati personali del lavoratore |
| **Rettifica** | Worker può modificare email, preferenze; Manager modifica dati |
| **Cancellazione** ("oblio") | Funzione admin: anonymize worker (soft delete + scrub PII) |
| **Limitazione** | Funzione admin: disable worker (read-only) |
| **Portabilità** | Export JSON/CSV dei dati del worker su richiesta |
| **Opposizione** | Procedura interna |
| **Revoca consenso** | Email opt-out + cancellazione account |

> **Implementazione**: il worker fa richiesta al **Titolare** (azienda datrice di lavoro), non a noi. Il Titolare usa funzioni admin di SheetBoss per applicare la richiesta. Vedi DPA.

---

## Data retention

| Dato | Periodo retention | Base giuridica |
|---|---|---|
| Dati account utente attivo | Tutta la durata abbonamento | Contratto |
| Schedule storici | 5 anni post-cessazione (norma fiscale/lavoro) | Obbligo di legge |
| Audit log | 5 anni post-azione | Obbligo di legge |
| Dati di fatturazione | 10 anni (Codice Civile) | Obbligo di legge |
| Backup tecnici | 90 giorni rolling | Misura tecnica |
| Trial scaduti | 6 mesi → cancellazione automatica | Necessità contrattuale |

---

## Data breach — procedura

In caso di violazione di dati personali:

1. **Rilevamento** → trigger automatico monitoring + log analysis
2. **Contenimento** → isolamento sistemi compromessi (max 1h)
3. **Valutazione** → severity assessment (impatto su interessati)
4. **Notifica** → entro **72h** al Garante Privacy + ai clienti Titolari (che notificheranno gli interessati se necessario)
5. **Documentazione** → registro data breach interno (obbligatorio)
6. **Post-mortem** → analisi causa, aggiornamento misure

> **DA REDIGERE**: playbook data breach con runbook step-by-step.

---

## Sanzioni GDPR

Sanzioni massime:
- Violazioni minori: fino a **€10M o 2% fatturato annuo** (il maggiore)
- Violazioni gravi (es. violazione dei principi): fino a **€20M o 4% fatturato**

Per startup: il rischio reputazionale è spesso superiore al rischio economico.

---

## Roadmap GDPR compliance

| Step | Quando | Owner | Status |
|---|---|---|---|
| Privacy Policy + Cookie Policy site | T+0 | Avvocato/Iubenda | 📋 |
| DPA template per clienti | T+1 mese | Avvocato | 📋 |
| Registro trattamenti interno | T+1 mese | Gabriele | 📋 |
| DPIA template per clienti (sup. opzionale) | T+2 mesi | Avvocato | 📋 |
| Audit sub-processor + SCC | T+1 mese | Gabriele | 📋 |
| Procedura data breach | T+2 mesi | Gabriele | 📋 |
| Onboarding security training (se hire) | Pre-hire | Gabriele | 📋 |
| Pen-test annuale | Post-launch | Esterno | 📋 |
| Considerazione DPO | Post-1000 tenant | Gabriele | 📋 |
| SOC 2 Type II | Post-200 tenant | Esterno | 📋 |

---

Vedi anche: [[company-setup]] · [[ip-protection]] · [[ccnl-compliance]] · [[tos-template]] · [[privacy-policy-template]]
