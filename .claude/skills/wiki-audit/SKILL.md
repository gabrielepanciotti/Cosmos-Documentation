---
name: wiki-audit
description: Use when the user wants to audit the SheetBoss vault for orphan notes, broken wikilinks, missing frontmatter, abandoned plans, duplicate concepts, or inconsistencies between domains. Triggers on "audit wiki", "manutenzione vault", "trova problemi", "health check", "lint vault", "controlla coerenza wiki". Esegue solo lettura, mai fix automatici. Genera report strutturato per categoria. Corrisponde alla modalità LINT del SYSTEM_PROMPT.
---

# wiki-audit — Health check del vault (read-only)

Esegue audit di qualità sulla wiki SheetBoss. **Mai applicare fix automatici**: produci solo report. L'utente decide cosa correggere e quando. Corrisponde alla modalità **LINT** del `SYSTEM_PROMPT.md`.

## Quando partire

Trigger naturali (italiano):
- "audit wiki"
- "manutenzione vault"
- "trova problemi nella wiki"
- "health check"
- "lint vault"
- "controlla coerenza wiki"

## Modalità

Default: **full audit** su tutta `wiki/`.

Se l'utente specifica un dominio ("audit solo product", "controlla legal"), limita lo scope a quella cartella.

Se l'utente dice "audit veloce" o "audit superficiale", esegui solo le checks 1, 2, 3 (skip le pesanti).

## Cosa controllare

Esegui in parallelo le seguenti scansioni read-only. Per ognuna, raccogli evidence (path file, riga se utile) prima di sintetizzare il report.

### 1. Frontmatter — completezza e validità

Per ogni `.md` in `wiki/` (escludi `index.md`, `log.md`, `schema.md`, `README.md` di sottocartelle se sono solo intro):

- Manca il blocco frontmatter `---\n...\n---`?
- Manca `tags:` (o è vuoto)?
- Manca `created:` (o non è ISO YYYY-MM-DD)?
- Manca `sources:` (può essere stringa vuota `""`, ma il campo deve esserci)?
- `tags` contiene prefissi numerici o emoji?

Tool: `Grep -L "^---$"` per trovare file senza frontmatter; poi `Grep -c "tags:"` etc.

### 2. Wikilinks — link rotti

Estrai tutti i `[[wikilink]]` e verifica che il target esista:

```
Grep -rPno "\[\[([^\]]+)\]\]" wiki/ --include="*.md"
```

Per ogni link `[[X]]`:
- Risolvi a path: cerca `X.md`, `X/index.md`, o path relativo se contiene `/`.
- Se non esiste: link rotto.

Output: lista (file di origine, link rotto, riga).

### 3. Note orfane

Note che non sono linkate da nessun'altra (zero link in entrata da `wiki/` o `index.md`):

- Per ogni `.md` in `wiki/`, conta backlink: `Grep -rl "\[\[<basename-no-ext>\]\]" wiki/`.
- Se 0 backlink **e** non è in `wiki/index.md` → orfana.
- Escludi: `index.md`, `log.md`, `schema.md`, README di cartelle.

### 4. Plans abbandonati

In `wiki/product/plans/`:
- Apri ogni plan.
- Estrai `created:` dal frontmatter.
- Se `status:` è `draft` o `in-progress` **e** `created` è > 90 giorni fa: candidato abbandono.
- Se non ha campo `status:`: segnala (frontmatter incompleto, già coperto da check 1, ma evidenzia per i plans).

### 5. Concetti candidati

Parole/concetti ricorrenti in più domini che non hanno ancora una pagina dedicata in `wiki/concepts/`:

- Lista predefinita da SYSTEM_PROMPT/index: `constraint-programming`, `product-led-growth`, `customer-success`, `ccnl-italiano`.
- Cerca `Grep -rcl <termine> wiki/` per ogni candidato.
- Se appare in ≥3 domini diversi e non esiste `wiki/concepts/<termine>.md` → candidato.
- Aggiungi anche termini emergenti che noti ricorrere (max 5).

### 6. Entities candidate

Persone/aziende/tool citati ricorrentemente senza pagina in `wiki/entities/`:

- Lista predefinita: `gabriele-panciotti`, `claude-code`, `hetzner`, `anthropic`, `invitalia`, `zucchetti`, `teamsystem`.
- Stesso criterio del check 5.

### 7. Tag duplicati / incoerenti

Estrai tutti i `tags:` da tutti i frontmatter. Cerca:
- Plurali vs singolari (`customer` vs `customers`).
- Maiuscole vs minuscole (`GDPR` vs `gdpr`).
- Sinonimi non normalizzati (`ai` vs `artificial-intelligence`).

Tool: una passata `Grep -rh "^tags:" wiki/` + parsing.

### 8. Incongruenze cross-dominio

Le più probabili nel vault SheetBoss:
- **Pricing**: confronta `wiki/sales/pricing-tiers.md` (canonica) con menzioni di pricing in `wiki/finance/`, `wiki/marketing/`. Differenze numeriche?
- **KPI**: confronta `wiki/finance/unit-economics.md` (canonica) con KPI menzionati in `wiki/sales/`, `wiki/marketing/`.
- **Naming prodotto**: il rebrand è ancora aperto. Verifica menzioni del nome attuale vs eventuale nome nuovo.
- **Stack tech**: `wiki/engineering/architecture.md` deve essere allineato con `wiki/engineering/deployment.md` (Flask version, DB version, ecc.).

Tool: cerca pattern numerici (`€\d+`, `\d+%`) e nomi tecnici, confronta.

### 9. ADR pendenti / superseded mal collegate

In `wiki/synthesis/` (se non vuota):
- ADR con `status: proposed` create > 30 giorni fa: candidate "decisioni dimenticate".
- ADR con `supersedes:` ma la vecchia non ha `superseded_by:` corrispondente: link broken.

### 10. README di cartella mancanti o vuoti

Ogni cartella dominio dovrebbe avere `README.md` (intro). Verifica esistenza per ogni sottocartella di `wiki/`.

## Output — formato del report

Strutturalo così, in italiano, in chat (non scrivere file):

```markdown
# Wiki Audit — YYYY-MM-DD

**Scope**: full | <dominio>
**File scansionati**: N
**Issue trovati**: N totali (Critical: X, Warning: Y, Info: Z)

---

## Critical

### Frontmatter mancante (N file)
- `wiki/<path>` — manca blocco YAML
- ...

### Link rotti (N occorrenze)
- `wiki/<file>:<riga>` — `[[X]]` non esiste

### Incongruenze cross-dominio (N)
- Pricing: `sales/pricing-tiers.md` dice €X, `finance/business-model.md` dice €Y
- ...

## Warning

### Note orfane (N)
- `wiki/<path>` — 0 backlink, non in index

### Plans abbandonati (N)
- `wiki/product/plans/<file>` — status: draft, created: YYYY-MM-DD (M giorni fa)

### Tag duplicati/incoerenti (N)
- `customer` vs `customers` (X vs Y occorrenze)

### ADR pendenti (N)
- `wiki/synthesis/<file>` — status: proposed da > 30 giorni

## Info

### Concetti candidati (N)
- `constraint-programming` — citato in product, engineering, marketing → candidato per `concepts/`

### Entities candidate (N)
- `anthropic` — citato in engineering, operations → candidato per `entities/`

### README cartella mancanti (N)
- `wiki/<cartella>/` — manca README.md

---

## Suggerimenti prioritari

1. <azione 1>: stima impatto (es. "fix link rotti — 10 minuti")
2. <azione 2>: ...
3. <azione 3>: ...

> Vuoi che apra un piano per i fix critical? Ti propongo lo schema, decidi tu cosa applicare.
```

## Cose da NON fare

- **Mai** modificare file durante un audit. Solo lettura.
- **Mai** "auto-fix" link rotti rinominando — l'utente potrebbe avere ragioni.
- **Mai** cancellare note orfane — possono essere bozze in attesa di link.
- **Mai** creare automaticamente le pagine `concepts/` o `entities/` candidate — proponi e basta.
- **Mai** chiudere automaticamente plans "abbandonati" — chiedi all'utente.

## Modalità interattiva (solo se richiesta esplicita)

Se l'utente dice "applica i fix critical interattivamente" **dopo** aver visto il report:
1. Per ogni fix critical, mostra il diff proposto.
2. Aspetta y/n esplicito per ognuno.
3. Mai batch-apply. Mai fix dei warning/info senza ulteriore richiesta.
