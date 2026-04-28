# Agek — Agentic Kanban Platform

A modern, MCP-compatible Kanban board built with **Next.js 15**, **TypeScript**, and **Prisma** — designed to orchestrate CLI-based AI agents through a structured task pipeline.

## Overview

Agek bridges the gap between human project management and autonomous AI execution. Tasks flow through a five-stage Kanban board, and each task can be assigned to a CLI agent that is automatically dispatched when the scheduled start time arrives.

## Features

- **5-Stage Kanban Board** — Backlog → Todo → In Progress → Review → Done
- **AI Agent Assignment** — Assign any CLI agent to a task; the built-in scheduler dispatches tasks automatically
- **Rich Task Model** — Title, description, subtasks, comments, activity history, and execution logs per card
- **MCP-Friendly API** — Exposes a JSON surface consumable by Model Context Protocol clients
- **Real-Time Updates** — TanStack Query powers optimistic UI with background refetching
- **Scheduling Engine** — Cron-style dispatcher that auto-moves tasks to "In Progress" at the right time

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 15 (App Router) |
| Language | TypeScript 5 |
| Database ORM | Prisma |
| State / Data | TanStack Query v5 |
| UI | Radix UI + Tailwind CSS |
| Validation | Zod |

## Getting Started

```bash
npm install
npx prisma migrate dev
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/tasks` | List all tasks |
| POST | `/api/tasks` | Create a task |
| POST | `/api/tasks/:id/move` | Move task to a new column |
| POST | `/api/tasks/:id/comments` | Add a comment |
| POST | `/api/tasks/:id/subtasks` | Add a subtask |
| POST | `/api/tasks/:id/assign-agent` | Assign a CLI agent |
| POST | `/api/tasks/:id/dispatch` | Manually trigger agent dispatch |
| GET | `/api/mcp` | MCP context endpoint |

## Project Structure

```
app/
  api/          # Route handlers
  kanban-board.tsx
components/
  ui/           # Radix-based design system
lib/            # Utilities and Prisma client
prisma/
  schema.prisma
docs/
  ARCHITECTURE.md
```

## Architecture

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the full data model, API contracts, scheduling logic, and agent dispatch flow.

## License

MIT
