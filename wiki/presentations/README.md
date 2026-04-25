---
tags: [meta]
created: 2026-04-25
---

# /wiki/presentations

Slide in formato **MARP** generate su richiesta a partire da pagine wiki o sintesi.

Ogni file inizia con il frontmatter MARP standard:

```yaml
---
marp: true
theme: default
paginate: true
---
```

Le slide devono linkare in `sources:` (frontmatter custom dopo il blocco MARP) le pagine wiki di origine.
