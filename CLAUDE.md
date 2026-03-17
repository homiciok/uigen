# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup        # Install deps, generate Prisma client, run migrations (first time)
npm run dev          # Start dev server (Next.js + Turbopack)
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Vitest test suite
npm run db:reset     # Reset SQLite database
```

Run a single test file:
```bash
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx
```

## Architecture

UIGen is a Next.js 15 App Router app that generates React components via Claude AI with live preview.

### Core Data Flow

1. User sends a prompt in the chat UI (`src/components/chat/`)
2. `chat-context.tsx` posts to `/api/chat` with the conversation history and current virtual file system state
3. The API route streams back responses using Vercel AI SDK's `streamText()` with two tools:
   - `str_replace_editor` — create/read/edit files in the virtual FS
   - `file_manager` — directory operations
4. Tool calls update the virtual file system (in-memory, no disk I/O)
5. `PreviewFrame.tsx` transpiles the generated JSX client-side via `@babel/standalone` and renders it in an iframe

### Virtual File System

`src/lib/file-system.ts` is a Map-based in-memory FS. It's the source of truth for all generated files. It serializes to JSON for database storage and is shared via `file-system-context.tsx`.

### AI Provider

`src/lib/provider.ts` returns either the real Anthropic client (Claude Haiku 4.5 by default) or a `MockProvider` when no `ANTHROPIC_API_KEY` is set. The mock returns static example components so the app is fully functional without an API key.

### Authentication & Persistence

- JWT cookies managed in `src/lib/auth.ts` via `jose`
- Anonymous users: work tracked in sessionStorage (`src/lib/anon-work-tracker.ts`)
- Authenticated users: projects (messages + file system JSON) stored in SQLite via Prisma (`prisma/schema.prisma`)
- Server actions in `src/actions/` handle DB operations

### State Management

Two React contexts wrap the app:
- `file-system-context.tsx` — virtual file system state
- `chat-context.tsx` — messages, streaming state, submit handler

### UI Layout

`src/app/main-content.tsx` renders a resizable split-pane (`react-resizable-panels`): chat on the left, tabbed preview/editor on the right. The Monaco editor (`src/components/editor/`) allows manual code editing.

### Anonymous vs. Authenticated Users

- Anonymous work is stored in **sessionStorage** (not DB) and lost on page refresh
- Authenticated users are auto-redirected to their most recent project on load; a new project is created if none exist
- `anon-work-tracker.ts` is intentionally documented as `localStorage` in comments but actually uses `sessionStorage`

### Node.js Compatibility Shim

All `npm run` scripts prepend `NODE_OPTIONS='--require ./node-compat.cjs'`. Node 25+ exposes global `localStorage`/`sessionStorage` which breaks SSR; `node-compat.cjs` removes these globals on the server.

## Environment Variables

- `ANTHROPIC_API_KEY` — optional; omit to use the `MockProvider` (static example components)
- `JWT_SECRET` — optional; defaults to `"development-secret-key"` (set in production)

## Tech Stack

- **Next.js 15** (App Router, Turbopack), **React 19**, **TypeScript**
- **Tailwind CSS v4**, **shadcn/ui** (New York style), **Radix UI**, **Lucide**
- **Vercel AI SDK v4** + `@ai-sdk/anthropic` for streaming LLM calls
- **Prisma + SQLite** for persistence
- **Vitest + @testing-library/react** for tests (jsdom environment)
