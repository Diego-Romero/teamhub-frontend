# TeamHub Frontend

A synthetic Next.js project management application built for evaluating AI code review tools.

## Purpose

This repo is part of a test harness for benchmarking AI-powered code review tools. It contains a clean, working baseline on `main` and 5 feature branches that simulate realistic pull requests — some with intentionally planted issues of varying subtlety, and one clean control branch.

## Tech Stack

- **Framework**: Next.js 14 (Pages Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **State/Data**: TanStack Query (React Query)
- **Forms**: React Hook Form + Zod
- **Charts**: Recharts
- **i18n**: next-i18next
- **Testing**: Jest + React Testing Library

## Project Structure

```
src/
  components/
    layout/          # Sidebar, AppLayout
    pages/           # Feature pages (dashboard, projects, tasks, members)
    ui/              # Reusable UI primitives (button, input, table, dialog, etc.)
  hooks/             # useAuth, useCurrentOrg
  lib/               # Utils, constants, auth mock, API request helpers
  pages/             # Next.js pages + BFF API routes
  types/             # Shared TypeScript type definitions
  i18n/              # Translation files
tests/               # Jest test suites
```

## Getting Started

```bash
npm install
npm run dev     # Start dev server on http://localhost:3000
npm run build   # Production build
npm test        # Run test suite (23 tests)
```

## PR Branches

| Branch | Category | Description |
|--------|----------|-------------|
| `feat/webhook-config-and-api-keys` | Security | Webhook config UI, API key management, auth client |
| `feat/task-board-drag-drop` | Logic | Kanban drag-and-drop board, task reordering |
| `feat/analytics-dashboard-charts` | Performance | Enhanced dashboard charts, member grid |
| `feat/member-invitation-refactor` | Code Quality | Member invitation flow, role management |
| `feat/project-archival-bulk` | Clean Control | Project archive/bulk-archive dialogs |

## Notes

- Auth is mocked with hardcoded dev tokens (no real credentials)
- BFF API routes proxy to a backend service (see [teamhub-api](../teamhub-api))
- All branches build and pass tests against the baseline
