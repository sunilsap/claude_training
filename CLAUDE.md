# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup          # First-time setup: install deps, generate Prisma client, run migrations
npm run dev            # Start dev server with Turbopack
npm run build          # Production build
npm run lint           # ESLint
npm run test           # Run Vitest test suite
npm run test -- --watch  # Watch mode
npm run db:reset       # Force reset SQLite database
```

## Environment Variables

- `ANTHROPIC_API_KEY` — Optional. If missing or placeholder, the app falls back to a mock provider (useful for local dev without an API key).
- `JWT_SECRET` — Defaults to `"development-secret-key"` if unset.
- `DATABASE_URL` — Auto-configured by Prisma to use `prisma/dev.db` (SQLite).

## Architecture Overview

UIGen is a Next.js 15 (App Router) application where users describe React components in natural language and Claude generates them with a live preview. The core architecture revolves around a **virtual in-memory file system** that Claude modifies via tool calls.

### Core Data Flow

1. User submits a prompt in `ChatInterface`
2. `POST /api/chat` streams a response from Claude Haiku 4.5 (via Vercel AI SDK)
3. Claude calls `str_replace_editor` / `file_manager` tools to create/modify virtual files
4. `FileSystemContext` processes tool calls in real-time, updating the virtual FS
5. `PreviewFrame` recompiles and re-renders the updated code using Babel JSX in the browser
6. If authenticated, the project (messages + FS state) is auto-saved to SQLite via Prisma

### Key Abstractions

**Virtual File System** (`src/lib/file-system.ts`)  
`VirtualFileSystem` class manages an in-memory tree of files. All AI-generated code lives here — nothing writes to disk. Serializes to JSON for DB persistence.

**AI Tool Calling** (`src/lib/tools/`)  
Two tools are defined for Claude to call:
- `str_replace_editor` — creates/overwrites or patches files via string replacement
- `file_manager` — renames or deletes files

**State Management** (`src/lib/contexts/`)  
Two React contexts carry the app state:
- `ChatContext` — conversation messages, AI streaming, anonymous work tracking
- `FileSystemContext` — virtual FS state, selected file, tool-call execution

**AI Provider** (`src/lib/provider.ts`)  
Switches between real Anthropic Claude (Haiku 4.5 with prompt caching) and a `MockLanguageModelV1` when the API key is absent.

**Auth** (`src/lib/auth.ts`, `src/actions/index.ts`)  
JWT sessions stored in HTTP-only cookies. Passwords hashed with bcrypt. Users and Projects stored in SQLite via Prisma (`src/generated/prisma`).

### Route Structure

- `src/app/page.tsx` — Home: redirects authenticated users to their last project
- `src/app/main-content.tsx` — Main 3-panel layout (chat | preview | code editor)
- `src/app/[projectId]/page.tsx` — Loads a saved project
- `src/app/api/chat/route.ts` — Streaming chat endpoint (SSE), max 40 AI steps

### Testing

Tests live alongside source in `__tests__/` subdirectories. Coverage includes `VirtualFileSystem` unit tests and React component tests with `@testing-library/react`. Run a single test file:

```bash
npm run test -- src/lib/__tests__/file-system.test.ts
```

### Prisma

**Always read `prisma/schema.prisma` to understand the database structure** — it is the canonical source of truth for all models and relations.

Client is generated to `src/generated/prisma` (not the default location). Run `npx prisma generate` after schema changes; `npx prisma migrate dev` to apply migrations.
