# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Application: AI-Based Smart Expense Manager for Students

A full-stack web app for college students to track expenses, manage budgets, and receive AI-based saving suggestions.

### Features
- Add & categorize expenses (Food, Travel, Shopping, Entertainment, Education, Health, Other)
- Dashboard with monthly summary, category breakdown chart, health score
- AI suggestions engine based on spending patterns
- Budget management with progress tracking and alerts
- Monthly summaries and insights

### Artifacts
- `artifacts/expense-manager/` — React + Vite frontend (served at `/`)
- `artifacts/api-server/` — Express 5 backend API (served at `/api`)

### DB Tables
- `expenses` — individual expense records
- `budgets` — per-category monthly budget limits

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
