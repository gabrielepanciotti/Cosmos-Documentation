---
tags: [legal, ip, intellectual-property, trade-secret, algorithm]
created: 2026-04-26
sources: ""
---

# Protezione Proprietà Intellettuale

> **Decisione strategica presa**: il **codice del solver** è asset strategico. **Non è open source**. Protezione = **segreto industriale + NDA + ToS restrittivi**.

> **Brevetto**: ipotesi accantonata. In EU il **software-as-such** non è brevettabile (Convenzione Europea sui Brevetti, art. 52). Tentativo di brevetto su "metodo CP-SAT applicato a scheduling con vincoli CCNL" sarebbe lungo, costoso (€5-15K), e con probabilità basse di concessione.

---

## Asset IP da proteggere

| Asset | Tipo | Strumento di protezione | Status |
|---|---|---|---|
| **Solver engine** (codice + algoritmo) | Software + know-how | **Segreto industriale** + accesso ristretto al codice + registrazione SIAE | 📋 Da formalizzare |
| **Codice frontend, API, infra** | Software | **Copyright** (automatico) + registrazione SIAE | 📋 |
| **Modelli dati / schema DB** | Database | **Diritto sui generis sulle banche dati** (Direttiva UE 96/9) | ✅ Automatico |
| **Marchio nome** | Distintivo | **Marchio registrato** (UIBM/EUIPO) | 📋 Vedi [[trademark]] |
| **Logo** | Distintivo | **Marchio figurativo** + copyright | 📋 |
| **Configurazioni CCNL** (mappatura regole legali → constraint) | Know-how + dataset | **Segreto industriale** + ToS restrittivi sul reverse engineering | 📋 |
| **Documentazione interna** (questa wiki) | Riservata | **NDA dipendenti/partner** + classificazione | 📋 |

---

## Strategia segreto industriale

### Cosa è il segreto industriale

Il **segreto industriale** (codice civile art. 98-99, Direttiva UE 2016/943) protegge informazioni che:
1. Sono **segrete** (non note al pubblico)
2. Hanno **valore economico** in quanto segrete
3. Sono soggette a **misure ragionevoli per mantenerle segrete**

A differenza del brevetto, **non scade** finché rimane segreto. Ma se viene "scoperto" indipendentemente da terzi (reverse engineering legittimo, sviluppo parallelo), non c'è protezione.

### Misure obbligatorie per qualificare come segreto industriale

Per poter difendere giudiziariamente il segreto, deve essere documentato che si sono prese **misure ragionevoli**. Queste misure sono:

#### A. Misure tecniche
- ✅ **Repository codice privato** (GitHub private, non pubblico)
- ✅ **Accesso limitato** al codice solver per ruolo (solo dev autorizzati)
- ✅ **Backup criptati**
- 📋 **Logging accessi al codice** (audit trail su chi accede a `solver/engine.py`)
- 📋 **Build pipeline** che oscura/minimizza il codice deployato in prod
- 📋 **Sandbox** per dev esterni (no accesso al solver completo)

#### B. Misure organizzative
- 📋 **NDA standard** per ogni dipendente, collaboratore, fornitore esterno con accesso al codice
- 📋 **Politica IP** scritta che identifica `backend/app/solver/` come "asset segreto"
- 📋 **Onboarding security training** per nuovi dipendenti
- 📋 **Off-boarding** con conferma restituzione/cancellazione materiali

#### C. Misure contrattuali
- 📋 **NDA pre-contrattuale** per investitori, partner, advisor
- 📋 **ToS restrittivi** sul reverse engineering del prodotto
- 📋 **Clausole IP** in ogni contratto di lavoro/collaborazione (work-for-hire chiaro)

### Template NDA — minimo

> **DA REDIGERE**: NDA template italiano + inglese, con copertura:
> - Definizione informazioni riservate (esplicita inclusione: solver, configurazioni CCNL, dati clienti)
> - Obblighi di riservatezza (durata: indefinita per asset core, 5 anni per info commerciali)
> - Obbligo restituzione/cancellazione a fine rapporto
> - Manleva e penali contrattuali in caso di violazione (es. clausola penale €50K-100K)
> - Foro competente Italia + arbitrato opzionale

---

## Registrazione software SIAE

> **Strategia raccomandata**: registrare il software al **Registro Pubblico Speciale per il Software** della SIAE.

### Cosa è
Il registro SIAE (Sezione OLAF) raccoglie copie del codice sorgente con data certa. Non protegge dal reverse engineering (per quello serve segreto industriale) ma:

1. **Data certa** della creazione → utile per dispute "chi ha fatto prima"
2. **Soddisfa requisito titolarità** per registro **startup innovative** (vedi [[innovative-startup]])
3. **Costo basso**: ~€100 per registrazione singola

### Cosa registrare
- Codice sorgente snapshot (commit specifico) di tutto `backend/app/solver/`
- Codice sorgente snapshot di tutto `backend/app/` complessivo
- Documentazione tecnica del solver (descrizione algoritmica)

### Frequenza
- Prima registrazione **subito dopo costituzione società** (entro mese 1-2)
- Registrazioni successive a ogni release maggiore (es. v2.0)

---

## ToS — Clausole IP critiche

I **Termini di Servizio** del SaaS devono includere clausole esplicite per proteggere l'IP. Vedi anche [[tos-template]].

### Clausole minime

```
1. PROPRIETÀ INTELLETTUALE
   1.1 Tutto il software, codice, design, marchi, documentazione e know-how
       relativi al servizio sono di proprietà esclusiva di {COMPANY_NAME} SRL
       o dei suoi licenzianti.
   1.2 L'utente riceve una licenza d'uso non esclusiva, limitata al periodo
       di abbonamento attivo, non trasferibile, non sublicenziabile.
   1.3 È espressamente vietato:
       (a) decompilare, disassemblare, fare reverse engineering del software
           o dei sui componenti, salvo nei limiti consentiti dalla legge
           inderogabile (es. art. 6 Direttiva 2009/24/CE);
       (b) tentare di estrarre l'algoritmo del solver o delle regole
           constraint;
       (c) usare il servizio per addestrare modelli AI o creare prodotti
           concorrenti;
       (d) condividere credenziali di accesso con terze parti.

2. DATI DEL CLIENTE
   2.1 I dati immessi dall'utente (lavoratori, schedule, ecc.) restano
       di proprietà del cliente.
   2.2 {COMPANY_NAME} ha licenza d'uso limitata per fornire il servizio,
       supporto, miglioramenti aggregati e anonimizzati.
   2.3 Backup e portability garantiti come da [Privacy Policy].

3. FEEDBACK E SUGGERIMENTI
   3.1 Qualsiasi feedback fornito dall'utente diventa proprietà di
       {COMPANY_NAME} senza obblighi di compensazione.
```

> **DECISIONE RICHIESTA**: affidare a un avvocato la redazione completa di ToS + Privacy Policy o partire da template legaltech (es. Iubenda, Termly) e ratificare con avvocato? Il secondo approccio costa €0-300 vs €1500-3000.

---

## Clausole IP nei contratti di lavoro/collaborazione

Ogni contratto deve avere:

```
- WORK FOR HIRE: tutto il codice, design, contenuto, idee prodotti durante
  il rapporto sono proprietà esclusiva del datore di lavoro.
- ASSIGNMENT: il lavoratore cede ogni diritto economico (mantenendo il diritto
  morale ex L. 633/1941).
- INVENZIONI DI SERVIZIO: invenzioni durante il rapporto = proprietà azienda
  (art. 64 Codice Proprietà Industriale).
- NDA: obbligo di riservatezza durante e dopo il rapporto (5 anni minimo).
- NON CONCORRENZA: clausola opzionale per ruoli chiave, max 5 anni post,
  con corrispettivo minimo (15-35% retribuzione).
- NON SOLLECITAZIONE: clienti e dipendenti, tipicamente 12-24 mesi.
```

> **DA REDIGERE**: contratto-tipo collaborazione + dipendente con clausole IP + NDA integrate.

---

## Copyright vs Marchio vs Brevetto vs Segreto

| Strumento | Cosa protegge | Durata | Costo | Quando usarlo |
|---|---|---|---|---|
| **Copyright** | Espressione del codice (forma) | Vita autore + 70 anni | €0 (automatico) + €100 SIAE | Sempre, automatico |
| **Marchio** | Nome, logo distintivi | 10 anni rinnovabili | €200-2000 | Per ogni asset distintivo |
| **Brevetto** | Invenzione tecnica nuova | 20 anni | €5-15K + mantenimento | Hardware, processi industriali (NO software-as-such in EU) |
| **Segreto industriale** | Know-how, algoritmi, dati | Indefinita finché segreto | Costo misure protezione | **Solver engine** (scelta strategica nostra) |
| **Database sui generis** | Banche dati strutturate | 15 anni | €0 (automatico se UE) | Schema CCNL, dataset |

---

## Rischi specifici e mitigazione

| Rischio | Probabilità | Impatto | Mitigazione |
|---|---|---|---|
| **Dipendente lascia e replica il solver** | Media | Alto | NDA + non concorrenza + non sollecitazione |
| **Concorrente fa reverse engineering tramite uso intensivo** | Bassa | Medio | ToS restrittivi + rate limiting + monitoring uso anomalo |
| **Open source di un componente da parte di un dev** | Bassa | Critico | Politica IP scritta + code review obbligatoria + repo privato |
| **Investitore in due diligence vede il codice e fa pivot** | Bassa | Alto | NDA pre-DD + accesso limitato (solo doc tecnica, non codice) |
| **Cliente enterprise chiede on-premise e accede al codice** | Media | Critico | **NO on-premise**, solo SaaS hosted. Eventualmente Air-Gapped enterprise con codice obfuscato |

---

## Open source — perché NO

> **Decisione**: nessuna parte del codice è open source.

Motivazioni:
1. Il solver è il **core asset**. Open sourcing → competitor possono fare fork e offrire prezzo più basso.
2. La complessità di mappatura CCNL nel solver è asset accumulato che non vogliamo regalare.
3. PLG funziona senza open source (cfr. Notion, Linear, Figma).
4. **Dual licensing** (es. AGPL + commerciale) potrebbe essere alternativa futura ma aggiunge complessità.

**Eccezione possibile**: librerie utility/adapter (es. parser CCNL standalone), se servono come hook di integrazione e non rivelano il core. Da valutare caso per caso.

---

## Roadmap protezione IP

| Step | Quando | Responsabile | Status |
|---|---|---|---|
| Costituzione società | T+0 | Notaio | 📋 |
| Registrazione software SIAE (snapshot iniziale) | T+1 mese | Gabriele | 📋 |
| NDA template redatto + firmato dal team attuale | T+1 mese | Avvocato | 📋 |
| Politica IP scritta (documento interno) | T+1 mese | Gabriele | 📋 |
| Deposito marchio Italia (vedi [[trademark]]) | T+1-2 mesi | Consulente | 📋 |
| ToS + Privacy Policy redatti e pubblicati | T+2 mesi | Avvocato | 📋 |
| Iscrizione startup innovativa (vedi [[innovative-startup]]) | T+2 mesi | Commercialista | 📋 |
| Audit IP (chi ha accesso a cosa) | T+3 mesi | Gabriele | 📋 |
| Re-registrazione SIAE per release maggiore | Ogni release maggiore | Gabriele | 📋 |

---

Vedi anche: [[company-setup]] · [[trademark]] · [[innovative-startup]] · [[gdpr-compliance]] · [[tos-template]]
