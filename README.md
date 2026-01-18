# Mini Dashboard

A personal metrics tracking dashboard for monitoring daily habits and wellness.

## Overview

Track personal metrics like steps, weight, mood, sleep, water intake and more. View trends over time with charts and set goals to stay motivated.

## Tech Stack

- **Backend**: Node.js + Fastify + TypeScript + Prisma (SQLite)
- **Frontend**: Next.js 14 + Tailwind CSS + Recharts
- **Monorepo**: pnpm workspaces

## Project Structure

```
mini-dashboard/
├── apps/
│   ├── api/           # Fastify backend
│   └── web/           # Next.js frontend
├── packages/
│   └── shared/        # Shared types
└── package.json       # Workspace root
```

## Getting Started

```bash
pnpm install
pnpm dev
```

## Features (Planned)

- [ ] Track custom metrics with different types (number, scale, boolean)
- [ ] Record daily entries with optional notes
- [ ] View trend charts over customizable date ranges
- [ ] Set and monitor goals
- [ ] Daily/weekly summary dashboard
