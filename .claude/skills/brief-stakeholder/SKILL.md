---
name: brief-stakeholder
description: Use when the user wants an executive brief or summary tailored to a specific stakeholder role (CEO/founder, CTO, sales, investor, advisor, new hire, partner). Triggers on "brief per <ruolo>", "preparami summary per <X>", "exec brief CEO", "onboarding pack per nuovo dev", "prepara pitch per investor", "brief tecnico per CTO advisor". Legge le pagine wiki rilevanti per quel ruolo, sintetizza in formato exec brief (TL;DR, key decisions needed, risks, next steps), salva in wiki/synthesis/YYYY-MM-DD_brief-<ruolo>.md se richiesto persistere.
---

# brief-stakeholder — Exec brief tailored

Genera un brief sintetico per uno stakeholder specifico, attingendo dalla wiki SheetBoss. Output adatto a essere letto in 5 minuti dal destinatario.

## Quando partire

Trigger naturali (italiano):
- "brief per <ruolo>"
- "preparami un summary per <X>"
- "exec brief per il CEO"
- "onboarding pack per il nuovo dev"
- "prepara un pitch per un investitore"
- "brief tecnico per un CTO advisor"

## Stakeholder supportati

Adatta tono, livello di dettaglio e selezione contenuti al destinatario:

| Ruolo | Tono | Sezioni focus | Lunghezza |
|---|---|---|---|
| **Founder / CEO** (Gabriele stesso) | Diretto, decisioni aperte in primo piano | Decisioni pendenti, risks, next 30 gg | Medio (300-500 parole) |
| **CTO advisor** | Tecnico, denso | Architecture, scaling concerns, tech debt, ADR aperti | Medio-lungo |
| **Investor / VC** | Business-first, traction, mercato, team | Vision, business model, unit economics, roadmap, funding ask | Lungo (500-800 parole) |
| **Bando / grant reviewer** | Formale, innovation-first | Innovazione tech, IP, team, mercato, sostenibilità | Lungo + dati strutturati |
| **Sales partner / Consulente del Lavoro** | Pragmatico, valore per il loro cliente | Personas, value proposition, pricing, partner program, case study | Medio |
| **New hire (dev)** | Onboarding, link-heavy | Stack, architecture, code map, processi dev, dove sta cosa | Lungo + lista link |
| **New hire (sales/CSM)** | Onboarding, customer-focused | Personas, ICP, pricing, engagement model, obiezioni tipiche | Medio + script |
| **Cliente in fase pilot** | User-value, no fluff tecnico | Cosa risolve, come funziona (UX), ROI atteso, supporto | Breve (200-300 parole) |

Se il ruolo richiesto non è in questa lista, **chiedi all'utente** quale dei supportati è più simile, oppure descrivi un nuovo profilo (tono, focus, lunghezza).

## Cosa fare (ordine)

### 1. Capire scope e formato

Chiedi in un solo turno se manca:
- **Ruolo destinatario** (vedi tabella sopra)
- **Occasione** (call settimanale, prima call, due diligence, onboarding day 1, ecc.)
- **Output**: solo in chat? oppure salvare come file in `wiki/synthesis/YYYY-MM-DD_brief-<ruolo>.md`?
- **Vincoli**: lunghezza max, deve includere/escludere temi specifici (es. "no riferimenti al naming aperto, è una info riservata")

### 2. Selezionare le pagine wiki rilevanti

Per ogni ruolo, parti dalla mappa qui sotto. Apri solo le pagine necessarie (non tutto il vault).

**Founder / CEO** (Gabriele):
- `wiki/index.md` (decisioni aperte)
- `wiki/product/roadmap.md`
- `wiki/finance/business-model.md`, `unit-economics.md`
- `wiki/operations/clickup-todolist.md`
- `wiki/synthesis/` (decisioni recenti)

**CTO advisor**:
- `wiki/engineering/architecture.md`, `database-schema.md`, `scheduler-engine.md`
- `wiki/engineering/auth-and-security.md`, `deployment.md`
- `wiki/synthesis/` (ADR)
- `wiki/engineering/incidents/` (se esiste)

**Investor / VC**:
- `wiki/product/vision-and-scope.md`, `project-summary.md`
- `wiki/finance/business-model.md`, `business-plan.md`, `unit-economics.md`, `funding-roadmap.md`
- `wiki/customers/personas.md`
- `wiki/marketing/go-to-market.md`, `messaging.md`
- `wiki/people/team.md`
- `wiki/legal/innovative-startup.md`, `trademark.md`

**Bando / grant**:
- Stesso set investor + `wiki/legal/innovative-startup.md`, `wiki/finance/funding-roadmap.md`
- `wiki/product/algorithm.md` (descrizione divulgativa per innovation claim)

**Sales partner**:
- `wiki/sales/pricing-tiers.md`, `partner-program.md`, `engagement-models.md`
- `wiki/customers/personas.md`
- `wiki/marketing/messaging.md`
- `wiki/legal/ccnl-compliance.md` (vendibile ai Consulenti)

**New hire dev**:
- `wiki/product/project-summary.md`, `vision-and-scope.md`
- `wiki/engineering/*` (tutti)
- `wiki/operations/agent-guide.md`

**New hire sales/CSM**:
- `wiki/product/project-summary.md`, `features.md`
- `wiki/customers/personas.md`
- `wiki/sales/*` (tutti)
- `wiki/marketing/messaging.md`

**Cliente in pilot**:
- `wiki/product/features.md`, `algorithm.md` (versione divulgativa)
- `wiki/sales/pricing-tiers.md` (solo se rilevante per la conversazione)

### 3. Sintetizzare

Schema generale (adatta sezioni al ruolo):

```markdown
# Brief — <Ruolo> — YYYY-MM-DD

> Per: <nome destinatario o ruolo>
> Da: <chi prepara>
> Occasione: <es. "prima call con potenziale advisor CTO">

## TL;DR (3 righe)

<frase 1: cosa è SheetBoss in 1 riga>
<frase 2: dove siamo oggi (stato dev / commerciale / funding)>
<frase 3: cosa chiediamo a questo stakeholder>

## <Sezione focus 1>

<contenuto denso>

## <Sezione focus 2>

<...>

## Decisioni / input richiesti

- <decisione 1 dove serve l'opinione del destinatario>
- <input 2>

## Rischi noti

- <rischio 1>: mitigazione attuale: <X>
- <rischio 2>: mitigazione attuale: <X>

## Next steps (30 giorni)

- <azione 1>
- <azione 2>

## Riferimenti (se vuole approfondire)

- [[wiki/<pagina-1>]]
- [[wiki/<pagina-2>]]
```

### 4. Output

**Caso A — solo chat**: stampa il brief renderizzato. Niente file.

**Caso B — salvare nel vault**:
- Path: `wiki/synthesis/YYYY-MM-DD_brief-<ruolo-kebab>.md`
- Frontmatter:
  ```yaml
  ---
  tags: [synthesis, brief, <ruolo>]
  created: YYYY-MM-DD
  status: draft
  audience: <ruolo>
  occasion: <es. "first-call-cto-advisor">
  sources: ""
  ---
  ```
- Aggiorna `wiki/index.md` (sezione Synthesis) e `wiki/log.md`.

### 5. Riassumere all'utente

In 2-3 righe:
- Pagine wiki consultate (lista breve)
- Eventuali gap: dati che mancavano e che hai inferito o lasciato come TODO
- Suggerimento: vuoi una versione più corta/lunga? vuoi che generi anche una versione MARP per slide?

## Cose da NON fare

- **Mai** inventare numeri (KPI, pricing, traction) non presenti in wiki — segna come TODO se mancano.
- **Mai** mescolare info riservate (decisioni interne aperte, NDA solver tecnico, finanziarie sensibili) in brief per stakeholder esterni se non esplicitamente OK.
- **Mai** copiare interi paragrafi dalla wiki — il brief sintetizza, non fa copy-paste.
- **Mai** committare automaticamente.
