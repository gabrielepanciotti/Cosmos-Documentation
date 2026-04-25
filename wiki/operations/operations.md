---
tags: [operations, process, infrastructure]
created: 2026-04-25
sources: ""
---

# Operations

## Development Process

### Workflow
1. Specifiche scritte come documentazione Markdown
2. Agente AI implementa seguendo documentazione + `CLAUDE.md` rules
3. Conventional commits con auto-push dopo ogni task
4. GitHub Issues come dev task TODO list
5. [[clickup]] per macro business roadmap

### Quality Standards
- **Backend**: type hints, Pydantic, black+ruff formatting, async/sync per framework
- **Frontend**: functional components + hooks, Tailwind only, mobile-first
- **Database**: Alembic migrations only, mai ALTER manuale in prod
- **Testing**: pytest (78+ test), coverage tracking
- **Security**: JWT + RBAC + tenant isolation, query parametrizzate

### Environment
- **Dev**: backend + frontend in locale, DB su Docker
- **Prod**: tutto containerizzato (`docker-compose.prod.yml`)
- **Porte**: Backend 8010, Frontend 3010 (dev) / 9010 (prod), DB 5434

## Operational Needs (non ancora coperti)

| Area | Stato | Priorità |
|------|--------|----------|
| Production hosting (cloud provider) | Non deciso | P1 per launch |
| Domain + DNS + SSL | Non configurato | P1 per launch |
| Monitoring + alerting | Non implementato | P2 |
| Backup strategy | Non definito | P2 |
| Support workflow (ticketing) | Non definito | P2 |
| CI/CD pipeline | Pianificato (GitHub Actions) | P2 |
| Incident response process | Non definito | P3 |
| Documentazione end-user | Non iniziata | P2 |

---

Vedi anche: [[team]] · [[deployment]] · [[agent-guide]] · [[clickup-todolist]]
