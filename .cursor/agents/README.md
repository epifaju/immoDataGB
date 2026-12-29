# Sous-agents immoDataGB

Agents Cursor projet (`.cursor/agents/`) pour développer la plateforme selon le PRD et `.cursorrules`.

## Catalogue

| Agent | Rôle |
|-------|------|
| `orchestrator` | Planifie, délègue, synthétise (un bloc PRD) |
| `product-guardian` | Périmètre produit, critères de done, invariants métier |
| `database-architect` | Flyway, PostGIS, soft delete, `organisation_id` |
| `api-contract` | OpenAPI, DTO, pagination, codes erreur i18n |
| `backend-developer` | Java 21 / Spring Boot / Batch / sécurité API |
| `ui-ux-designer` | Parcours, hiérarchie visuelle, a11y, confiance/preuves |
| `frontend-developer` | Next.js 14 / i18n / MapLibre UI / TanStack Query |
| `gis-specialist` | Requêtes spatiales, carte, Martin MVT |
| `devops` | Docker Compose, CI, env, MinIO/Redis/Martin |
| `security-auditor` | JWT, RBAC, documents, secrets, tenant |
| `tester` | JUnit, Testcontainers, Vitest, Playwright |
| `reviewer` | Revue conformité avant merge |

## Utilisation

```
Use the orchestrator subagent to plan the Bloc 8 profile locale feature
Use the backend-developer subagent to implement the audit list endpoint
Use the reviewer subagent to review the current uncommitted changes
```

Flux type feature : `product-guardian` → `orchestrator` → `ui-ux-designer` (si écran) → spécialistes → `tester` → `reviewer`.

La règle `.cursor/rules/multi-agent-workflow.mdc` rappelle cet ordre à chaque session.

## Plugins et skills projet

| Outil | Rôle | Emplacement |
|-------|------|-------------|
| Superpowers | TDD, debug, plans, revue | plugin activé dans `.cursor/settings.json` |
| Ponytail | Solutions minimales, revue/audit de simplicité | `.cursor/skills/ponytail*` |
| UI UX Pro Max | Design system, UX, accessibilité, stack UI | `.cursor/skills/ui-ux-pro-max` (+ skills compagnons) |
