# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**UIGen** is an AI-powered React component generator with live preview. Users describe components in a chat interface; Claude generates the code and renders it in a live preview pane. Supports both authenticated users (persistent projects) and anonymous sessions (ephemeral).

## Commands

```bash
npm run setup        # First-time setup: install deps, generate Prisma client, run migrations
npm run dev          # Start dev server (Next.js turbopack) at http://localhost:3000
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Vitest (unit tests)
npm run db:reset     # Reset database (destructive)
```

To run a single test file:
```bash
npx vitest run src/lib/__tests__/your-test.ts
```

## Environment

- Copy `.env` and add `ANTHROPIC_API_KEY` to use real Claude API. Without it, the app uses a `MockLanguageModel` that returns a static component.
- SQLite database is managed by Prisma; schema is at [prisma/schema.prisma](prisma/schema.prisma).

## Architecture

### Three-Panel UI

[src/app/main-content.tsx](src/app/main-content.tsx) renders a resizable split layout: **Chat** (left) | **Preview + Code Editor** (right, tabbed). The preview renders generated components live in an iframe via [src/components/preview/PreviewFrame.tsx](src/components/preview/PreviewFrame.tsx).

### AI Generation Pipeline

1. User sends a message in the chat UI
2. [src/lib/contexts/chat-context.tsx](src/lib/contexts/chat-context.tsx) calls the `/api/chat` route
3. [src/app/api/chat/route.ts](src/app/api/chat/route.ts) streams responses via Vercel AI SDK (`streamText`)
4. Claude calls two tools during generation:
   - `str_replace_editor` ([src/lib/tools/str-replace.ts](src/lib/tools/str-replace.ts)) — targeted file edits
   - `file_manager` ([src/lib/tools/file-manager.ts](src/lib/tools/file-manager.ts)) — create/delete/move files
5. File mutations update the **VirtualFileSystem** — an in-memory tree ([src/lib/file-system.ts](src/lib/file-system.ts)) managed via [src/lib/contexts/file-system-context.tsx](src/lib/contexts/file-system-context.tsx)
6. The system prompt instructing Claude is in [src/lib/prompts/generation.tsx](src/lib/prompts/generation.tsx)

### LLM Provider

[src/lib/provider.ts](src/lib/provider.ts) — if `ANTHROPIC_API_KEY` is set, uses `claude-haiku-4-5`; otherwise falls back to `MockLanguageModel` that returns a hardcoded Button component.

### Virtual File System

No files are written to disk. `VirtualFileSystem` in [src/lib/file-system.ts](src/lib/file-system.ts) manages an in-memory file tree. For authenticated users, file system state and chat messages are serialized as JSON and persisted to the `Project.data` and `Project.messages` fields in SQLite.

### Auth

JWT-based auth via `jose` ([src/lib/auth.ts](src/lib/auth.ts)), stored in `httpOnly` cookies (7-day expiry). Passwords hashed with bcrypt. Server actions in [src/actions/index.ts](src/actions/index.ts): `signUp`, `signIn`, `signOut`, `getUser`. Middleware at [src/middleware.ts](src/middleware.ts) protects `/api/projects` and `/api/filesystem` routes.

### Database Schema

Two models in [prisma/schema.prisma](prisma/schema.prisma):
- **User**: `id`, `email` (unique), `password`, timestamps
- **Project**: `id`, `name`, `userId` (nullable — anonymous projects), `messages` (JSON), `data` (JSON), timestamps

### Path Aliases

TypeScript `@/*` maps to `src/*` — use `@/components/...`, `@/lib/...`, etc.

### JSX Transform

[src/lib/transform/](src/lib/transform/) contains a Babel-based JSX transformer used by the preview iframe to compile generated TSX/JSX on the fly in the browser.
