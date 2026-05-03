---
tags: [meta, obsidian, plugins]
created: 2026-05-03
sources: ""
---

# Plugin Guida — Obsidian community plugins consigliati per la wiki SaaS

Stato attuale: **solo core plugins attivi**. Niente community plugin installati. Questo file lista i plugin che hanno senso per il flusso editoriale di una KB SaaS — installa quello che ti serve davvero, niente cargo cult.

## Già attivi (core, nessuna azione)

- **File explorer**, **Search**, **Quick switcher**, **Graph view**, **Backlinks**, **Outgoing links**, **Tag pane**, **Properties** (frontmatter editor), **Page preview**, **Templates**, **Daily notes**, **Note composer**, **Command palette**, **Outline**, **Word count**, **Bookmarks**, **File recovery**, **Sync** (ufficiale Obsidian), **Bases** (database view su properties).

Questi coprono già il 70% del workflow.

## Da installare (in ordine di valore per questo vault)

### 1. Local REST API (autore: Adam Coddington) — CRITICO per MCP

**Perché**: è il gancio per integrare Claude Code via MCP server (`mcp-obsidian`). Senza questo plugin, Claude può solo leggere/scrivere file via filesystem; con questo, può aprire note in Obsidian, eseguire command palette, leggere via API.

**Setup**: vedi `../CLAUDE.md` sezione "MCP Obsidian" e le istruzioni di setup nel chat di setup iniziale.

**Quando installare**: subito.

---

### 2. Templater (autore: SilentVoid)

**Perché**: i tipi di nota di questo vault hanno frontmatter strutturati (plans, ADR, postmortem, brief). Templater consente template parametrizzati (data corrente, prompt per titolo, tag predefiniti).

**Quando installare**: appena inizi a creare manualmente più di 5 file dello stesso tipo. Le skill Claude generano già i frontmatter giusti, quindi Templater è utile per creazioni manuali rapide.

**Template suggeriti** (in `_templates/` se decidi di usarlo):
- `plan-template.md`
- `adr-template.md`
- `postmortem-template.md`
- `brief-template.md`

---

### 3. Dataview (autore: blacksmithgu)

**Perché**: trasforma il vault in un database queryable. Casi d'uso reali per SheetBoss:
- Dashboard di tutti i plan per status/owner/target_release.
- Lista ADR con status `proposed` (decisioni dimenticate).
- Tutti i postmortem ordinati per severity.
- Tag-based reports (es. "tutti i file con tag `decision-pending`").

**Quando installare**: quando hai > 30 file con frontmatter strutturati e vuoi viste di insieme. Oggi sei a 32 file di contenuto: è il momento giusto.

**Esempio query** (in una nota di dashboard):
```dataview
TABLE status, owner, created
FROM "wiki/product/plans"
WHERE status != "shipped" AND status != "abandoned"
SORT created DESC
```

---

### 4. Mermaid Tools (autore: aidurber) o nativo

**Perché**: Obsidian ha già rendering Mermaid nativo. Il plugin Mermaid Tools aggiunge editor visuale + export PNG. Utile per:
- Sequence diagrams in `engineering/api-reference.md`.
- Architecture diagrams in `engineering/architecture.md`.
- State machines per il scheduler engine.

**Quando installare**: quando inizi a inserire diagrammi più complessi di 10 nodi.

---

### 5. PlantUML (autore: Anwar Nasaruddin) — opzionale

**Perché**: per UML formali (class diagram, deployment, use case) che Mermaid non copre bene. Richiede server PlantUML locale o online.

**Quando installare**: solo se servono UML formali per investor pack o per technical due diligence. Mermaid è più che sufficiente per uso interno.

---

### 6. Excalidraw (autore: Zsolt Viczián)

**Perché**: whiteboard infinito integrato per sketching architetture, flussi UX, mappe mentali. Ottimo per:
- Bozze di feature spec prima del plan formale.
- Customer journey mapping in `customers/`.
- Brainstorming pre-investor pitch.

**Quando installare**: appena ti capita la prima volta di voler "disegnare un'idea" invece che descriverla a parole.

---

### 7. Obsidian Git (autore: Vinzent03)

**Perché**: backup automatico via git senza uscire da Obsidian. Auto-pull all'apertura, auto-push periodico, conflict resolution UI.

**ATTENZIONE**: gli **hooks Claude Code** sono disabilitati in questo vault (`.claude/settings.json`), quindi Claude NON committa automaticamente. Obsidian Git è il sostituto, **se** lo vuoi. Alternativa: commit manuale (più sicuro per un vault doc, dove vuoi messaggi di commit significativi).

**Quando installare**: se preferisci backup automatico in background. Skip se preferisci commit manuali con messaggi curati.

---

### 8. Folder Notes (autore: LostPaul)

**Perché**: trasforma `<cartella>/README.md` in "nota della cartella" (clic sulla cartella apre la README). Migliora navigabilità per i 9 domini operativi.

**Quando installare**: subito se ti dà fastidio aprire i README a mano.

---

### 9. Breadcrumbs (autore: SkepticMystic)

**Perché**: aggiunge navigazione gerarchica esplicita (parent/sibling/child). Utile per la struttura per dominio.

**Quando installare**: solo se trovi che la navigazione attuale (file explorer + backlinks) non basta. Per ora è probabilmente overkill.

---

### 10. Find Unlinked Files (autore: Vinzent03)

**Perché**: trova file mai linkati da nessun altro. Sovrapposto al check 3 di `wiki-audit`, ma utile come scansione veloce in UI.

**Quando installare**: se preferisci vedere il dato in UI invece che in chat Claude. La skill `wiki-audit` copre già il caso.

---

### 11. Linter (autore: Victor Tao)

**Perché**: enforcement automatico di convenzioni markdown (spaziatura, header levels, frontmatter ordering). Riduce rumore nei diff git.

**Quando installare**: se l'inconsistenza ortografica/strutturale ti distrae. Per ora abbiamo poche pagine, gestibile a mano.

---

### 12. Tasks (autore: Schemar) — OPZIONALE

**Perché**: query strutturate sui checkbox `- [ ]` con due date, tag, priority. Utile per estrarre tutti gli action items da postmortem.

**Quando installare**: quando ci saranno postmortem multipli e vuoi vedere tutti gli action items aperti in un'unica vista.

---

## Plugin che NON ti servono per questo vault

- **Spaced Repetition** (studio universitario, niente a che vedere)
- **Pandoc Plugin** (export accademico)
- **Citations** (gestione bibliografia accademica)
- **Better PDF Plugin** (lettura PDF, già in raw/)
- **Kanban** (overlap con ClickUp, evita di duplicare il PM tool)
- **Calendar** (overlap con daily notes core)
- **Periodic Notes** (overlap con daily notes core)

Per task management usa **ClickUp**, non plugin Obsidian — tienilo come single source of truth per i todo.

## Ordine di installazione consigliato

Se devi installare un set minimo subito:

1. **Local REST API** (per MCP — critico)
2. **Folder Notes** (UX)
3. **Templater** (creazioni manuali)
4. **Dataview** (dashboard)

Quando ti servono diagrammi:

5. **Excalidraw** (sketching)

Per il resto, on-demand quando incontri il bisogno reale.
