# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]

**Input**: Feature specification from `/specs/[###-feature-name]/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command. See `.specify/templates/plan-template.md` for the execution workflow.

## Summary

[Extract from feature spec: primary requirement + technical approach from research]

## Technical Context

<!--
  ACTION REQUIRED: Replace the content in this section with the technical details
  for the project. The structure here is presented in advisory capacity to guide
  the iteration process.
-->

**Language/Version**: Backend .NET 8/9 (Minimal APIs); Frontend React + TypeScript (Vite)

**Primary Dependencies**: EF Core, FluentValidation, JWT (backend); Zustand, React Hook Form, Zod, Tailwind, shadcn/ui, Recharts (frontend)

**Storage**: PostgreSQL 16 via Docker Compose (EF Core)

**Testing**: [e.g., xUnit, Vitest, Playwright or NEEDS CLARIFICATION]

**Target Platform**: Web (desktop + mobile responsive)

**Project Type**: Monorepo web application (`backend/` + `frontend/`)

**Performance Goals**: [domain-specific, e.g., 1000 req/s, 10k lines/sec, 60 fps or NEEDS CLARIFICATION]

**Constraints**: [domain-specific, e.g., <200ms p95, <100MB memory, offline-capable or NEEDS CLARIFICATION]

**Scale/Scope**: [domain-specific, e.g., 10k users, 1M LOC, 50 screens or NEEDS CLARIFICATION]

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

Reference: `.specify/memory/constitution.md` (Finance Tracker v2)

| Principle | Gate | Status |
|-----------|------|--------|
| I. Monorepo Stack | Feature code in `backend/` or `frontend/` only; correct stack per layer | ⬜ |
| II. Security | JWT claims (id, email, currency); FluentValidation + Zod; DTOs only in API responses | ⬜ |
| III. Business Rules | Currency from user profile; parcelas físicas; recorrência; bulk POST for batch add | ⬜ |
| IV. UI/UX | Tailwind + shadcn/ui; Recharts with period filter; collapsible sidebar/drawer; Skeleton loading | ⬜ |
| V. Backend .NET | `.AsNoTracking()` on read queries; async + `CancellationToken` on all I/O | ⬜ |

Document any ⬜ that cannot pass in **Complexity Tracking** below with justification.

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
├── contracts/           # Phase 1 output (/speckit-plan command)
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)
<!--
  ACTION REQUIRED: Replace the placeholder tree below with the concrete layout
  for this feature. Delete unused options and expand the chosen structure with
  real paths (e.g., apps/admin, packages/something). The delivered plan must
  not include Option labels.
-->

```text
backend/
├── src/
│   ├── Api/              # Minimal API endpoints
│   ├── Application/      # Services, DTOs, FluentValidation validators
│   ├── Domain/           # Entities, enums
│   └── Infrastructure/   # EF Core DbContext, migrations, auth
└── tests/

frontend/
├── src/
│   ├── components/       # shadcn/ui + feature components
│   ├── pages/
│   ├── stores/           # Zustand
│   ├── schemas/          # Zod
│   └── services/         # API clients
└── tests/

docker-compose.yml        # PostgreSQL
```

**Structure Decision**: Monorepo web app per Constitution Principle I (`backend/` +
`frontend/`). Expand paths above with feature-specific folders as needed.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |
