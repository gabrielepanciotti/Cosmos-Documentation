# Team & Operations

## Team

| Role | Person | Focus |
|------|--------|-------|
| **Product Owner / Developer** | Gabriele Panciotti (VUS COM) | Architecture, full-stack development, AI agent coordination |
| **Development** | AI agents (Claude Code, Windsurf) | Implementation under Gabriele's direction |

> **Hiring needs not yet defined.** Potential future roles:
> - Frontend developer (React specialization)
> - DevOps engineer (CI/CD, monitoring, scaling)
> - UX designer
> - Marketing / growth
> - Customer success

## Development Tools

| Tool | Purpose |
|------|---------|
| **Claude Code** | Primary AI coding assistant (current) |
| **Windsurf** | Previous AI coding assistant (rules/workflows migrated) |
| **Docker Desktop** | Container development and deployment |
| **GitHub** | Source control, Issues (task tracking), Actions (CI/CD planned) |
| **ClickUp** | Macro roadmap and project management |
| **pgAdmin** | Database administration |
| **VS Code** | IDE |

## Development Process

### Workflow
1. Specifications written as Markdown documentation
2. AI agent implements following documentation + CLAUDE.md rules
3. Conventional commits with auto-push after each task
4. GitHub Issues as dev task TODO list
5. ClickUp for macro business roadmap

### Quality Standards
- Backend: type hints, Pydantic, black+ruff formatting, async/sync per framework
- Frontend: functional components + hooks, Tailwind only, mobile-first
- Database: Alembic migrations only, never manual ALTER in prod
- Testing: pytest (78+ tests), coverage tracking
- Security: JWT + RBAC + tenant isolation, parameterized queries

### Environment
- **Dev**: Backend + frontend run locally, DB on Docker
- **Prod**: Everything containerized (docker-compose.prod.yml)
- **Ports**: Backend 8010, Frontend 3010 (dev) / 9010 (prod), DB 5434

## Operational Needs (Not Yet Addressed)

| Area | Status | Priority |
|------|--------|----------|
| Production hosting (cloud provider) | Not decided | P1 for launch |
| Domain + DNS + SSL | Not configured | P1 for launch |
| Monitoring + alerting | Not implemented | P2 |
| Backup strategy | Not defined | P2 |
| Support workflow (ticketing) | Not defined | P2 |
| CI/CD pipeline | Planned (GitHub Actions) | P2 |
| Incident response process | Not defined | P3 |
| Documentation for end users | Not started | P2 |
