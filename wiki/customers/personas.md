---
tags: [customers, personas, users, segments, icp]
created: 2026-04-26
sources: ""
---

# Personas e Segmenti Cliente

I clienti SheetBoss sono **PMI italiane in settori ad alto turnover orario** dove la pianificazione dei turni è complessa e il costo del lavoro è una percentuale significativa del fatturato (12-35%).

---

## Segmenti di mercato

### Segmenti primari (target launch Q3 2026)

| Segmento | Aziende stimate Italia | ARPA atteso | Plan tipico |
|---|---|---|---|
| **Festival & event organizers** | 5K organizzatori/anno | €60-150 | Pro/Enterprise (pilot pagato) |
| **Hospitality / Hotel & B&B** | 30K strutture | €45-150 | Pro |
| **Ristorazione / Pubblici Esercizi** | 200K esercizi | €25-60 | Starter/Pro |
| **Security / Vigilanza Privata** | 5K aziende | €60-200 | Pro/Enterprise |

### Segmenti secondari (post-launch)

| Segmento | Quando | Note |
|---|---|---|
| **Retail con turni** (catene fashion, GDO) | 2027 | Richiede integrazioni POS |
| **Logistica e magazzini** | 2027-2028 | Richiede CCNL Logistica |
| **Cooperative socio-sanitarie** | 2028 | Settore regolamentato, alta complessità |
| **Eventi corporate / fiere ricorrenti** | 2027 | Modello pilot pagato |

### Esplicitamente NON target (per ora)

- ❌ Aziende > 500 dipendenti (incumbent legacy: Zucchetti, SAP SuccessFactors)
- ❌ Settore pubblico (procurement complesso, ciclo lungo)
- ❌ Sanità ospedaliera (regolamentazione specifica, troppo complessa per MVP)
- ❌ Manifattura pesante (CCNL Metalmeccanico = mercato grande ma SheetBoss non posizionato lì in Y1)

---

## Ideal Customer Profile (ICP)

Il cliente ideale per SheetBoss ha **tutti** questi criteri:

| Criterio | Range | Perché |
|---|---|---|
| **Dimensione** | 10-50 dipendenti | < 10: non vale lo sforzo di setup; > 50: serve high-touch sales |
| **Settore** | Ristorazione / Hospitality / Security / Eventi | CCNL coperti, problema scheduling complesso |
| **Geografia** | Italia | Lingua, CCNL, supporto, GDPR |
| **Decisore** | HR Manager / Operations Lead / Owner-operator | Decide rapidamente, paga di tasca aziendale |
| **Pain attuale** | Excel + WhatsApp + ore di lavoro manuale | Aha! moment immediato sul valore |
| **Tech-readiness** | Usa già almeno 1 SaaS (es. fatturazione, gestionale) | Non è prima esperienza con SaaS |
| **Compliance sensitivity** | Settore con CCNL stringente / sanzioni recenti | Valore percepito alto su CCNL engine |
| **Budget** | €25-150/mese accettabile (no resistenza al SaaS) | Non bottom-of-the-market only |

**Anti-ICP** (chi NON convertiamo bene):
- Microimprese < 5 dipendenti (TTV ok ma no upsell, churn alto)
- Aziende > 200 dipendenti (cicli decisionali lunghi, RFP, no MVP)
- Settori senza CCNL stringente (no leverage compliance)
- Owner che vuole tutto custom (mismatch con prodotto standardizzato)

---

## User Roles (a livello di sistema)

| Ruolo | Accesso | Status implementazione |
|---|---|---|
| **Admin** | Completo: gestione tenant, eccezioni, audit | ✅ Implementato |
| **Manager** | Events, workers, schedule (read/write) | ✅ Implementato (RBAC enforcement attivo) |
| **Viewer** | Read-only su schedule e report | ✅ Implementato |
| **Worker** | Vista propri turni, swap, bidding, timbratura | ✅ Implementato (worker portal completo) |

---

## Personas dettagliate

### 1. Marco — Operations Lead di Festival

| Campo | Dettaglio |
|---|---|
| **Età** | 35-45 anni |
| **Ruolo** | Direttore operazioni di un festival musicale di 3 giorni (50-100 lavoratori) |
| **Settore** | Eventi |
| **Obiettivo** | Generare schedule rapidamente, gestire cambi all'ultimo minuto, dimostrare conformità |
| **Pain points** | Coordinamento WhatsApp caotico, no-show frequenti, fogli Excel fragili, turni notturni che attraversano le mezzanotte, gestione lavoratori temporanei con disponibilità limitata |
| **Scenario** | Festival con 60 lavoratori, 8 ruoli, 3 giorni con turni notturni. Genera lo schedule in pochi minuti con what-if comparison fra diverse configurazioni di pesi. |
| **Success metric** | Schedule generato in < 5 min, zero violazioni hard, lavoratori notificati automaticamente |
| **Plan probabile** | **Pilot pagato** primo anno (€500-1500 per evento), poi **Pro annuale** se ricorrenza |
| **Decisore** | Sì (autorizza spesa direttamente) |
| **Frequenza uso** | Intensivo nei 30 giorni pre-evento, basso fra eventi |

### 2. Laura — HR Manager Hospitality

| Campo | Dettaglio |
|---|---|
| **Età** | 35-50 anni |
| **Ruolo** | HR manager di catena alberghiera stagionale (3-5 strutture, 30-100 dipendenti) |
| **Settore** | Hospitality / Turismo |
| **Obiettivo** | Garantire conformità CCNL, distribuire turni equamente, gestire alta stagione |
| **Pain points** | Violazioni involontarie del CCNL Turismo (riposo 11h, max 48h), reclami lavoratori per disparità, tracciamento manuale ore e riposi, integrazione con paghe (Zucchetti/TeamSystem) |
| **Scenario** | Alta stagione (giugno-settembre), schedule settimanale per 30+ dipendenti. Bilanciamento weekend/notte, riposo minimo enforcement, tracking giorni consecutivi. |
| **Success metric** | Zero violazioni compliance, fairness index > 0.85, < 5 min per schedule settimanale, export paghe pulito |
| **Plan probabile** | **Pro o Enterprise** annuale, modello demo guidata + trial |
| **Decisore** | Influencer (decide il direttore generale o il proprietario, ma Laura raccomanda) |
| **Frequenza uso** | Settimanale tutto l'anno, intensiva maggio-ottobre |

### 3. Giuseppe — Role Supervisor Security

| Campo | Dettaglio |
|---|---|
| **Età** | 30-50 anni |
| **Ruolo** | Team lead / supervisore in azienda di vigilanza privata o evento |
| **Settore** | Security / Vigilanza Privata |
| **Obiettivo** | Garantire copertura 24/7 e match skill/ruolo corretto |
| **Pain points** | Turni non coperti, lavoratori assegnati a ruoli senza qualifica (porto d'armi, livello GpG), uso skill inconsistente, certificazioni scadute non tracciate |
| **Scenario** | Vigilanza 24/7 su venue/sito con 15 GpG, 3 livelli skill. Necessita copertura garantita per ogni finestra oraria con mix di skill appropriato. Gestione certificazioni con scadenza (porto d'armi, primo soccorso). |
| **Success metric** | Coverage 100%, skill match > 0.8, zero assegnazioni non qualificate, alert pre-scadenza certificazioni |
| **Plan probabile** | **Enterprise** annuale (multi-site = activity multiple), demo guidata |
| **Decisore** | Sì o influencer (in PMI security tipicamente decide il direttore operativo) |
| **Frequenza uso** | Continuo (turni rotanti) |

### 4. Anna — Owner Multi-Venue Hospitality

| Campo | Dettaglio |
|---|---|
| **Età** | 45-65 anni |
| **Ruolo** | Imprenditrice / proprietaria di catena ristoranti, hotel boutique o complesso turistico |
| **Settore** | Hospitality / Ristorazione |
| **Obiettivo** | Visibilità su tutte le sedi, controllo costi del lavoro, audit compliance, semplificare relazione con commercialista/CdL |
| **Pain points** | Costo del lavoro non monitorato in tempo reale, audit compliance dispendiosi, gestione paghe con dati incompleti dai responsabili di sede, scarsa accountability dei manager di sede |
| **Scenario** | 3 venue in 3 città, 80 dipendenti totali. Vuole dashboard aggregata costi del lavoro, alerting su violazioni, export per CdL. Non genera schedule personalmente — supervisione strategica. |
| **Success metric** | Audit trail completo, dashboard real-time costi, export paghe pulito, alert automatici |
| **Plan probabile** | **Enterprise** con implementation fee, account manager dedicato |
| **Decisore** | Sì (decisore finale e payer) |
| **Frequenza uso** | Settimanale review (dashboard), occasional drill-down |

### 5. Davide — Consulente del Lavoro (canale partner)

| Campo | Dettaglio |
|---|---|
| **Età** | 35-60 anni |
| **Ruolo** | Consulente del Lavoro con studio professionale (10-50 aziende clienti) |
| **Settore** | Servizi professionali |
| **Obiettivo** | Ridurre l'attrito di gestione paghe per i suoi clienti, offrire valore aggiunto, generare revenue ricorrente |
| **Pain points** | Riceve dati schedule in formati incompatibili dai clienti, deve ri-elaborare manualmente per Zucchetti/TeamSystem, non ha visibilità real-time su anomalie compliance dei clienti |
| **Scenario** | Adotta SheetBoss come **partner** ([[../sales/partner-program]]). Console multi-tenant per vedere tutti i suoi clienti. Riceve revenue share 15-20% sulle subscription. Onboarda clienti con il suo brand. |
| **Success metric** | 5-15 clienti onboarded, riduzione 50% tempo elaborazione paghe, revenue passivo €500-3000/mese |
| **Plan probabile** | **Console gratuita** + revenue share su clienti |
| **Decisore** | Decisore per sé + influencer fortissimo per i suoi clienti |
| **Frequenza uso** | Quotidiano (dashboard cross-cliente) |

---

## Use Cases prioritari

### UC1 — Festival multi-giorno con turni notturni
**Contesto**: festival musicale outdoor di 3 giorni, 60 lavoratori, 10 ruoli.
**Complessità**: turni notturni che attraversano la mezzanotte, staffing variabile per giorno/ora, lavoratori temporanei con disponibilità limitate.
**Valore SheetBoss**: gestione automatica turni notturni, enforcement constraint, esplorazione multi-generazione per soluzione migliore.

### UC2 — Schedule settimanale alta stagione hospitality
**Contesto**: catena alberghiera estiva, 40 staff, rotazione settimanale.
**Complessità**: bilanciamento weekend, limiti turni notturni, riposo minimo, part-time con minimi ore.
**Valore SheetBoss**: pattern ricorrenti, ottimizzazione fairness, automazione vincoli CCNL.

### UC3 — What-if comparison di pesi
**Contesto**: manager vuole confrontare "massimizza fairness" vs "massimizza skill match".
**Complessità**: stessi dati input, pesi diversi.
**Valore SheetBoss**: preset system, multi-generation comparison, metriche side-by-side.

### UC4 — Conflict resolution post-pubblicazione
**Contesto**: lavoratore comunica malattia 2 giorni prima dell'evento, schedule già pubblicato.
**Complessità**: rigenerazione con disponibilità aggiornata senza ripartire da zero.
**Valore SheetBoss**: draft preserva configurazione, regenerazione con singolo cambio, sostituzione schedule pubblicato.

### UC5 — Conformità CCNL su catena multi-venue
**Contesto**: gruppo alberghiero con 3 hotel, 80 dipendenti, audit annuale.
**Complessità**: tracciamento ore rolling, verifica riposo 11h cross-venue, export per audit.
**Valore SheetBoss**: audit trail immutabile, alert real-time violazioni, export verso CdL.

### UC6 — Onboarding nuovo cliente via Consulente del Lavoro
**Contesto**: ristorante 12 dipendenti, il commercialista raccomanda SheetBoss.
**Complessità**: setup veloce, integrazione paghe, training minimo.
**Valore SheetBoss**: onboarding wizard, console CdL per supporto, export Zucchetti out-of-the-box.

---

## User research status

> **Ricerca utenti**: ancora limitata. Da fare:
> - [ ] 5-10 user interview con personas target (ICP-fit)
> - [ ] Usability testing su Builder wizard
> - [ ] Feedback collection in-app (button "feedback" + Crisp/Intercom)
> - [ ] Beta program structurato (5 clienti early access pre-launch)
> - [ ] NPS survey post-launch (mensile)

> **DECISIONE RICHIESTA**: avvio reclutamento beta-tester pre-launch (Q3 2026)? Posso preparare outreach template + landing page beta + criteri selezione.

---

Vedi anche: [[../product/features]] · [[../sales/engagement-models]] · [[../sales/pricing-tiers]] · [[../marketing/go-to-market]]
