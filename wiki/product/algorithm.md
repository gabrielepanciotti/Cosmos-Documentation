---
tags: [product, algorithm, solver, divulgazione, pitch]
created: 2026-04-26
sources: "[[../engineering/scheduler-engine]]"
---

# Algoritmo SheetBoss — Descrizione Divulgativa

> **Versione divulgativa** dell'algoritmo, pensata per: pitch a investitori, presentazioni clienti, marketing, brevetti software, materiale legale (registrazione SIAE, claim differenziatore).
>
> **Per i dettagli tecnici implementativi**, vedi [[../engineering/scheduler-engine]] — quello è documento interno tecnico, **non condivisibile** con esterni.

> **Riservatezza**: questo documento può essere condiviso pubblicamente in versione marketing (cfr. [[../legal/ip-protection]]). Versioni con dettagli implementativi sono coperte da NDA.

---

## Il problema in una frase

> Dato un insieme di lavoratori con disponibilità, un insieme di turni da coprire, e regole legali + aziendali — **trova l'assegnazione che rispetta tutte le regole e ottimizza le preferenze**.

Suona semplice. Non lo è.

---

## Perché è difficile

Per uno schedule "tipico" (50 lavoratori, 200 turni, 10 ruoli, 7 giorni):

- **Combinazioni possibili**: ~10^60 (più degli atomi della Galassia)
- **Vincoli da rispettare**: 10+ hard constraint (riposo 11h, no overlap, max 48h, certificazioni, ecc.)
- **Preferenze da bilanciare**: 11+ soft constraint (fairness, skill match, weekend balance, costi, ecc.)
- **Regole legali**: variano per CCNL (Turismo, Commercio, Vigilanza, ...) e per accordi territoriali
- **Realtà che cambia**: lavoratore si ammala 2 giorni prima, evento si sposta, manager modifica i pesi

Generare uno schedule manualmente per questi numeri richiede **ore o giorni**. Generare uno schedule **ottimo** è impossibile a mano.

---

## L'approccio SheetBoss

### 1. Constraint Programming

L'algoritmo è un **solver constraint-based**: rappresenta il problema come un sistema di vincoli matematici e cerca soluzioni che li soddisfano.

A differenza di un **algoritmo greedy stupido** (che assegna turno per turno senza guardare avanti) o un **AI black-box generativa** (che prova ma non garantisce nulla), il nostro solver:

1. **Categorizza** ogni regola come **hard** (mai violabile) o **soft** (preferenza con peso)
2. **Filtra** i candidati prima di assegnare (eligibilità per ruolo, certificazioni, disponibilità)
3. **Rank-a** dinamicamente i candidati con uno **scoring multi-dimensionale**
4. **Valida** ogni assegnazione contro tutti gli hard constraint prima di accettarla
5. **Ripara** in un secondo passaggio i requisiti non coperti, se la capacità residua lo consente
6. **Ripete** con seed diversi per esplorare lo spazio delle soluzioni

### 2. Hard constraint enforcement (sacralità)

Gli hard constraint **non possono essere violati silenziosamente**.

Esempi di hard constraint nel solver:
- **Riposo giornaliero 11h** (CCNL — non negoziabile per legge)
- **Massimo 48h settimanali** (CCNL — soglia legale)
- **No overlap** (un lavoratore non può essere in due posti)
- **Disponibilità "non disponibile"** (lavoratore ha esplicitato impossibilità)
- **Certificazione richiesta non scaduta** (HACCP, antincendio, porto d'armi)
- **Skill minimo per ruolo** (un junior non può fare un ruolo che richiede senior)

Se uno schedule è **infeasible** (impossibile da generare rispettando tutti gli hard):

✅ Il solver **blocca** la generazione
✅ **Spiega** quale vincolo è violato (es. "5 turni notturni richiedono 6 lavoratori abilitati, disponibili solo 4")
✅ **Suggerisce fix** (rilassa il vincolo X / aggiungi un lavoratore con skill Y)

❌ **Mai** consegna uno schedule con violazioni nascoste.

### 3. Soft constraint optimization (preferenze pesate)

I soft constraint sono **preferenze** che il solver cerca di massimizzare, ma possono essere parzialmente sacrificate.

Esempi:
- **Fairness**: distribuzione equa delle ore (peso configurabile 0-100)
- **Skill match**: assegnare il candidato più qualificato (peso configurabile)
- **Weekend balance**: non gravare sempre sugli stessi nei weekend
- **Riposo preferito**: rispettare le preferenze "vorrei il sabato libero" (soft)
- **Cost minimization**: ridurre maggiorazioni notturne, straordinari (peso configurabile = "quanto risparmiare costa rispetto al benessere")

Il manager configura i pesi → il solver bilancia.

### 4. Esplorazione multi-generazione

Una sola esecuzione potrebbe trovare un **ottimo locale**, non globale. Il solver esegue **300 generazioni con seed diversi**, deduplica i risultati per signature, e restituisce i **top 100** ranked per score complessivo.

Vantaggi:
- **What-if exploration**: confronta soluzioni con stessi input ma seed diversi
- **Robustezza**: mai dipendenti da un singolo punto di vista
- **Trasparenza**: il manager sceglie fra alternative classificate, non subisce un'unica risposta

### 5. Determinismo

> Stesso input + stesso seed = **identico** output. Sempre.

Questa è una garanzia tecnica fondamentale per:
- **Debugging**: riprodurre bug in modo deterministico
- **Auditing**: dimostrare a un revisore "questo schedule è generato da quegli input con quei pesi"
- **Compliance**: il regulator può chiedere riproducibilità (alcuni paesi/contratti lo richiedono)
- **Trust**: il cliente può verificare il sistema

L'AI generativa pura **non garantisce questo**. Noi sì.

### 6. Explainability nativa

Per ogni assegnazione, il solver espone:
- **Top-3 candidati** considerati (non solo quello scelto)
- **Score breakdown** per ognuno (perché Mario ha vinto su Luigi)
- **Constraint check trace** (quali vincoli filter applicato, quali soft considerati)

Risultato: il manager non riceve un "trust me" ma un **trace dimostrabile**.

> **Nota di posizionamento**: questo neutralizza l'obiezione "AI black box" che è il principale freno all'adozione di soluzioni AI in HR (cfr. `strategy/02-gtm`).

### 7. Compliance CCNL nativa

Il solver ha un **engine CCNL** che mappa le regole legali (riposo, tetti, maggiorazioni) in constraint matematici, parametrizzati per contratto applicato.

Quando arriva un rinnovo CCNL → si aggiornano le regole → il solver riflette automaticamente.

> Questo è un differenziatore unico in Italia. Nessun competitor globale (Deputy, When I Work) lo fa nativamente. Vedi [[../legal/ccnl-compliance]].

### 8. Layer conversazionale AI

Sopra il solver c'è un layer NLP (Claude API) che:
- Riceve comandi in linguaggio naturale ("sposta Marco da venerdì a sabato")
- Li traduce in chiamate API strutturate (action dispatcher)
- Le esegue passando attraverso il solver (che valida tutti i constraint)
- Risponde con conferma o spiegazione di impossibilità

> **Vincolo importante**: l'AI **non bypassa il solver**. Se chiedi una mossa che viola un hard constraint, il solver blocca → l'AI ti spiega perché. L'AI è un **interfaccia naturale al solver**, non un sostituto.

---

## Cosa succede sotto al cofano (alta-livello)

```
[Manager imposta evento, lavoratori, regole, pesi]
        ↓
[Builder wizard] → [Payload normalizzato]
        ↓
[Solver service] → loop su 300 seed:
        ↓
   ┌─────────────────────────────────────┐
   │  Per ogni requirement (turno):      │
   │  1. Filtra candidati eligibili      │
   │  2. Rank-a con scoring              │
   │  3. Valida hard constraint          │
   │  4. Assegna se valido               │
   │  5. Aggiorna stato (ore lavorate, ecc.) │
   │  6. Repair pass per gap             │
   └─────────────────────────────────────┘
        ↓
[Deduplicate per signature]
        ↓
[Top 100 risultati ranked per score]
        ↓
[Manager sceglie risultato preferito] → [Schedule pubblicato]
        ↓
[Audit trail snapshot] → [Storico immutabile]
```

---

## Vantaggi misurabili

| Metrica | Stato attuale (manuale) | Con SheetBoss | Improvement |
|---|---|---|---|
| Tempo generazione schedule (50 worker, 7 giorni) | 2-4 ore manuali | < 30 secondi (300 seed) | **240x-480x** |
| Coverage rate | 85-95% (dipende da abilità manager) | > 95% garantito | +5-10pp |
| Hard constraint violations | Non monitorate | 0 garantite | ∞ |
| Tempo conflict resolution post-cambio | Ricomincia da zero | Rigeneration < 30s | **decine di volte** |
| Costo lavoro % fatturato (con cost optimization) | Baseline | -2-5% | ROI immediato |
| Compliance audit time | Ore di Excel | Click → export | -90% |

---

## Cosa NON facciamo (e perché)

| Cosa non facciamo | Motivazione |
|---|---|
| **Forecast della domanda** | È un problema diverso (predittivo vs ottimizzativo). Possibile aggiunta v3.0. |
| **Previsione no-show** | Richiede dati storici che il cliente non ha al day 1. Possibile aggiunta post-traction. |
| **Ottimizzazione real-time** durante l'evento | Lo schedule è generato pre-evento; cambi runtime sono manuali assistiti dall'AI chat. |
| **Sostituzione del CdL** | Noi facciamo lo schedule, il CdL fa le paghe. Partnership, non competizione. |
| **Mobile app nativa** in MVP | Web responsive copre il 90% dei casi. App nativa è post-v1.0. |
| **Generative AI per creare turni dal nulla** (no constraint) | Pericolosissimo. AI può generare schedule plausibili-ma-illegali. Noi blocchiamo a monte. |

---

## Perché non è copiabile facilmente (moat tecnico)

Il moat di SheetBoss non è **una formula segreta**. La constraint programming è disciplina pubblica e accademica.

Il moat è:

1. **Mappatura CCNL completa** — accumulata negli anni, mai perfettamente in pubblico
2. **Calibrazione pesi** — frutto di iterazione con clienti reali (non si fa a tavolino)
3. **Edge case management** — turni notturni cross-day, certificazioni multi-livello, integrazioni payroll-specifiche
4. **Layer AI conversazionale legato al solver** — non è "chat-GPT generico", è un dispatcher specifico
5. **Codice del solver coperto da segreto industriale** — vedi [[../legal/ip-protection]]
6. **Esperienza UX** — il manager percepisce la qualità dopo 5 minuti
7. **Network effect via partner CdL** — più CdL onboardati = più clienti, e il CdL incumbent non passa al concorrente

Un competitor può copiare l'idea generale. Replicarla con la stessa qualità richiede 1-2 anni di lavoro su dati reali.

---

## Termini tecnici (glossario per non-tech)

| Termine | Significato semplice |
|---|---|
| **Constraint** | Vincolo / regola |
| **Hard** | Non negoziabile (es. legge) |
| **Soft** | Preferenza pesata (es. fairness) |
| **Solver** | Motore che cerca la soluzione |
| **Greedy** | Algoritmo che decide pezzo-per-pezzo, basato sull'opzione migliore al momento |
| **Seed** | Numero che determina le scelte casuali, garantendo riproducibilità |
| **Coverage** | % di turni coperti |
| **Fairness** | Equità di distribuzione |
| **Explainability** | Capacità di spiegare le decisioni dell'AI |
| **Audit trail** | Tracciabilità storica delle decisioni |

---

Vedi anche: [[features]] · [[vision-and-scope]] · [[../engineering/scheduler-engine]] (interno tecnico) · [[../legal/ip-protection]]
