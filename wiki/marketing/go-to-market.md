---
tags: [marketing, gtm, launch, channels, partnerships]
created: 2026-04-25
sources: ""
---

# Go-to-Market Strategy

## Target Market

### Primary Segments
1. **Festival & Event Organizers** — Multi-day, overnight, complex scheduling
2. **Hospitality / Catering** — Peak season, temporary staff, multiple roles
3. **Security Companies** — 24/7 coverage, compliance requirements
4. **Seasonal Businesses** — High-volume short-period scheduling

### Secondary Segments
- Teams currently managing shifts with spreadsheets/WhatsApp
- Small businesses transitioning from manual to software-based scheduling

## GTM Phases

### Phase 1 — Validation (Current)
- Local bootstrap with `menu.ps1` for rapid demo/testing
- Target 3-5 real use cases (festival, catering, security)
- Collect feedback on solver output quality and UX
- Validate pricing willingness

### Phase 2 — Early Adopters
- [ ] Landing page with product demo/video
- [ ] Free tier or trial for initial traction
- [ ] Case studies from Phase 1 validation
- [ ] Direct outreach to event organizer communities

### Phase 3 — Growth
- [ ] SEO/content marketing (blog: "shift scheduling best practices", "festival staffing guide")
- [ ] Social media presence (LinkedIn, industry forums)
- [ ] Partnerships with event management platforms
- [ ] Integration marketplace (n8n, Zapier, Slack)

### Phase 4 — Scale
- [ ] Paid advertising (Google Ads, LinkedIn Ads targeting HR/ops)
- [ ] Enterprise sales team
- [ ] Industry conferences and events
- [ ] White-label / reseller program

## Marketing Assets Needed

| Asset | Priority | Status |
|-------|----------|--------|
| Landing page | P1 | Not started |
| Product demo video | P1 | Not started |
| Elevator pitch deck | P1 | Not started |
| Case study template | P2 | Not started |
| Blog content plan | P2 | Not started |
| Social media accounts | P2 | Not started |
| Sales one-pager | P2 | Not started |
| API documentation (public) | P3 | Internal docs exist |
| Knowledge base / Help center | P3 | Not started |

## Partnerships & Integrations

### Current Integrations
| Partner | Type | Status |
|---------|------|--------|
| **PostgreSQL** | Database | Implemented |
| **Docker** | Deployment | Implemented |
| **Caddy/Nginx** | Reverse proxy | Implemented |

### Planned Integrations
| Partner | Type | Status |
|---------|------|--------|
| **Microsoft Graph** | Email notifications | Planned (MVP2) |
| **n8n** | Workflow automation | Concept |
| **Google Sheets** | Import/export | Concept |
| **Slack** | Shift notifications | Concept |
| **WhatsApp** | Worker notifications | Concept |
| **Google Calendar / iCal** | Schedule export | Concept (ICS export planned) |

### Partnership Opportunities
- Event management platforms (Eventbrite, Bizzabo)
- HR/staffing agencies
- Catering management software
- Security company management tools

## Legal & Compliance

### Implemented
- Multi-tenant data isolation (tenant_id on every record)
- Labor constraints modeled as configurable hard constraints (max hours, rest periods, night restrictions)

### Needed
| Item | Priority | Status |
|------|----------|--------|
| Privacy Policy | P1 | Not started |
| Terms of Service | P1 | Not started |
| Cookie Policy | P1 | Not started |
| GDPR compliance documentation | P1 | Not started |
| DPA (Data Processing Agreement) | P2 | Not started |
| Country-specific labor law mapping | P3 | Not started |
| SOC 2 compliance | P4 | Not started |

## Product Roadmap (Commercial View)

| Phase | Timing | Key Deliverables |
|-------|--------|------------------|
| **MVP0** | Done (2026-03-01) | Core solver, Builder wizard, Results, JWT auth |
| **MVP1** | In progress | Activity architecture, availability patterns, results persistence |
| **MVP2** | Planned | RBAC, email notifications, frontend refactoring |
| **v1.0** | Future | CSV/ICS export, audit log, worker self-service |
| **v2.0** | Future | AI wizard (conversational setup), advanced solver (OR-Tools) |
| **v3.0** | Future | Worker portal, async generation, mobile app |
