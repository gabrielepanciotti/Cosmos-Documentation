---
tags: [legal, ccnl, compliance, labor-law, italy]
created: 2026-04-26
sources: "[[../../raw/external/strategy-04-compliance]]"
---

# CCNL Compliance

> **Differenziatore strategico**: SheetBoss integra l'**enforcement CCNL** direttamente nel solver. Non è un layer di reportistica post-fatto, è un constraint matematico pre-generazione.

---

## Cosa significa "CCNL-aware solver"

Il solver SheetBoss accetta un **profilo CCNL** come input e mappa le regole legali in:

- **Hard constraint** (mai violati): es. riposo giornaliero 11h, riposo settimanale 35h, tetto 48h medio
- **Soft constraint con penalità** (peso economico): es. maggiorazione notturna 50-60%, straordinario 25-50%
- **Validation pre-assegnazione**: certificazioni scadute → worker scartato dal pool

Risultato: il manager non rischia di **violare la legge per errore**. Se vuole forzare manualmente una violazione → audit log + override esplicito + notifica al consulente.

---

## CCNL coperti / pianificati

### Implementati (MVP attuale)

| CCNL | Settore | Status |
|---|---|---|
| **Turismo (Federalberghi)** | Hospitality, alberghi, B&B, ristorazione | ✅ Hard constraints + maggiorazioni notturne |
| **Pubblici Esercizi (FIPE)** | Bar, ristoranti, locali | ✅ Implementato |
| **Commercio (Confcommercio)** | Retail, esercizi commerciali | ✅ Implementato |

### Prossimi (Q2-Q3 2026)

| CCNL | Settore | Priority |
|---|---|---|
| **Vigilanza Privata e Servizi Fiduciari** | Security, GpG, addetti vigilanza | P1 — segmento target |
| **Logistica, Trasporto Merci e Spedizione** | Magazzini, corrieri | P2 |

### Roadmap futura (post-launch)

- Metalmeccanico (più grande CCNL Italia per volume)
- Pulizie e Multiservizi
- Cooperative sociali (servizi alla persona)
- Scuole non statali / formazione
- Spettacolo (eventi live, festival, troupe TV) — copre il segmento "festival" già core

> **DECISIONE RICHIESTA**: priorità ordering dei CCNL post-MVP? Vigilanza Privata è strategicamente importante per security companies che sono uno dei target primari.

---

## Architettura tecnica CCNL

### Schema DB

```python
class CcnlVersion:
    id: UUID
    code: str                  # 'turismo-federalberghi'
    name: str                  # 'CCNL Turismo Federalberghi'
    valid_from: date           # data entrata in vigore
    valid_to: date | None      # data fine vigore (rinnovo)
    rules_json: dict           # regole in formato strutturato

class TenantCcnlProfile:
    tenant_id: UUID
    ccnl_code: str
    overrides_json: dict       # override aziendali (più restrittivi)
    activated_at: datetime
```

### Versionamento

Le regole CCNL **cambiano nel tempo** (rinnovi triennali, integrativi territoriali). Per evitare ricalcoli su regole obsolete:

- Ogni `CcnlVersion` ha `valid_from` / `valid_to`
- Il solver usa la versione **valida nella data dello schedule** (non la corrente)
- Audit trail include `ccnl_version_id` per traceability

### Aggiornamento regole

> **DECISIONE STRATEGICA aperta**: come gestiamo l'aggiornamento delle regole quando un CCNL viene rinnovato?
>
> Opzioni:
> 1. **Manuale interno**: team SheetBoss aggiorna ogni rinnovo (lavoroso, ritardo)
> 2. **Partner consulente del lavoro**: contratto con CdL specializzato che fornisce aggiornamenti certificati (€500-2000/anno per CCNL)
> 3. **Crowdsourced**: clienti enterprise propongono modifiche, validate da CdL partner
>
> Raccomandazione: opzione 2 per launch, evolvere a 3 con scala.

---

## Regole tipiche per CCNL (esempi)

### CCNL Turismo

- Riposo giornaliero: 11h consecutive
- Riposo settimanale: 35h (24h + 11h giornaliere) consecutive, di norma domenica
- Orario settimanale: max 40h
- Orario medio: max 48h su 4 mesi (estendibile a 6 mesi con accordo)
- Maggiorazione notturna (22:00-06:00): **+60%**
- Maggiorazione domenicale: +30%
- Maggiorazione festiva: +50%
- Straordinario: max 250h/anno, +25% (diurno) / +35% (notturno)

### CCNL Commercio

- Riposo giornaliero: 11h
- Riposo settimanale: 35h
- Orario settimanale: 40h
- Maggiorazione notturna (lavoro non a turni): **+50%**
- Maggiorazione domenicale: +30%

### CCNL Vigilanza Privata

- Riposo giornaliero: 11h (deroghe specifiche per servizio continuativo)
- Orario: 40h settimanali, 48h max con straordinari
- Indennità servizio notturno specifica
- Vincoli specifici: porto d'armi, certificazioni medico-legali

---

## Certificazioni worker

Oltre al CCNL puro, SheetBoss tracker certificazioni con scadenza che impattano l'eligibilità:

| Certificazione | Settore | Scadenza tipica |
|---|---|---|
| **HACCP** | Ristorazione, alimentare | 3-5 anni |
| **Antincendio** (rischio basso/medio/alto) | Tutti | 3 anni |
| **Primo soccorso** | Tutti | 3 anni |
| **Porto d'armi** | Vigilanza | 5 anni |
| **Carrelli elevatori** | Logistica | 5 anni |
| **Lavori in altezza** | Edilizia, allestimenti | 4 anni |
| **GPL/elettricista PES/PAV/PEI** | Manutenzione, eventi | Variabile |

**Comportamento solver**: certificazione scaduta → worker scartato dal pool dei candidati per il ruolo associato. Auto-blocco a livello pre-filtro (vedi `strategy/04-compliance` — quick win documentato).

---

## Export payroll certificato

Il solver genera schedule. Per chiudere il ciclo serve **export verso il software paghe** del cliente (o del CdL). Formati target:

| Software paghe | Formato richiesto | Status SheetBoss |
|---|---|---|
| **Zucchetti** | XML TRRIPW | 📋 Pianificato |
| **TeamSystem** | RILPRE posizionale (campi a larghezza fissa) | 📋 Pianificato |
| **PagheWeb** | CSV proprietario | 📋 |
| **Inaz** | CSV / TXT | 📋 |
| **Generico** | CSV / Excel | ✅ Disponibile |

> **Vincolo critico**: il formato RILPRE TeamSystem richiede **100% aderenza strutturale** (matricola 6 cifre, nomi max 34 caratteri, orari HHMM). Non c'è tolleranza.

---

## Manleva e responsabilità

> **Rischio chiave**: se SheetBoss genera uno schedule con errore CCNL e il cliente paga sanzioni / cause di lavoro, il cliente potrebbe rivalersi su SheetBoss.

Mitigazione contrattuale:

```
DAL ToS / EULA:
1. SheetBoss fornisce uno strumento di supporto decisionale, NON consulenza
   legale o contributiva.
2. La verifica finale dell'aderenza CCNL e delle norme applicabili è
   responsabilità del Titolare (cliente).
3. Override manuali eseguiti dal cliente sui constraint CCNL trasferiscono
   integralmente la responsabilità sul cliente, con tracciabilità immutabile.
4. SheetBoss esclude responsabilità per inesattezze nelle regole CCNL
   derivanti da rinnovi non ancora aggiornati nel sistema (con SLA di
   aggiornamento dichiarato per ogni CCNL).
5. Limite massimo responsabilità contrattuale = 12 mensilità del canone.
```

> **DECISIONE RICHIESTA**: limite responsabilità (cap) — 12x canone è standard SaaS, ma per enterprise con esposizione alta (multe €50K+) potrebbe essere insufficiente. Valutare cap differenziato per tier.

---

## Roadmap CCNL

| Step | Quando | Status |
|---|---|---|
| Engine CCNL nel solver (Turismo, Pubblici Esercizi, Commercio) | ✅ Done | |
| API gestione profili CCNL | ✅ Done | |
| UI selezione CCNL nel Builder | ✅ Done | |
| Sistema alert violazioni real-time | ✅ Done | |
| Export base CSV/JSON | ✅ Done | |
| Modello certificazioni con scadenze | ✅ Done | |
| **Vigilanza Privata** CCNL | Q2 2026 | 📋 |
| Export Zucchetti (XML TRRIPW) | Q3 2026 | 📋 |
| Export TeamSystem (RILPRE) | Q3 2026 | 📋 |
| Export PagheWeb | Q3 2026 | 📋 |
| **Metalmeccanico** CCNL | 2027 | 📋 |
| Audit annuale aggiornamenti CCNL | Ricorrente | 📋 |

---

Vedi anche: [[gdpr-compliance]] · [[ip-protection]] · [[../sales/partner-program]] · [[../engineering/scheduler-engine]]
