# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe components in a chat interface, Claude generates the code, and a live preview renders the result in-browser. The virtual file system keeps everything in memory (no files written to disk).

## Commands

- **Setup:** `npm run setup` (installs deps, generates Prisma client, runs migrations)
- **Dev server:** `npm run dev` (Next.js + Turbopack on localhost:3000)
- **Build:** `npm run build`
- **Lint:** `npm run lint`
- **Run all tests:** `npm test`
- **Run single test:** `npm test -- src/lib/__tests__/file-system.test.ts`
- **DB reset:** `npm run db:reset`
- **Prisma generate:** `npx prisma generate` (after schema changes)
- **Prisma migrate:** `npx prisma migrate dev` (after schema changes)

## Architecture

### Three-Panel UI

The app uses a resizable panel layout (`src/app/main-content.tsx`):
- **Left panel:** Chat interface for AI interaction
- **Right panel:** Tabbed view with Preview (live iframe render) and Code (Monaco editor + file tree)

### AI Code Generation Pipeline

1. User sends a message via `ChatInterface` → `ChatContext` manages state using Vercel AI SDK's `useChat`
2. Request hits `POST /api/chat` (`src/app/api/chat/route.ts`)
3. The API reconstructs a `VirtualFileSystem` from the client's serialized file state, attaches AI tools, and streams a response from Claude (claude-haiku-4-5)
4. Claude uses two tools to modify files:
   - `str_replace_editor` (`src/lib/tools/str-replace.ts`) — view/create/replace content in files
   - `file_manager` (`src/lib/tools/file-manager.ts`) — rename, move, delete files/directories
5. Tool results update the `VirtualFileSystem`, which syncs back to the client via `FileSystemContext`
6. `PreviewFrame` transforms JSX with Babel Standalone and renders in an iframe using esm.sh CDN imports

### Virtual File System

`VirtualFileSystem` (`src/lib/file-system.ts`) is the central data structure — an in-memory tree of `FileNode` objects. It serializes/deserializes to JSON for database persistence and client-server transport. Both the API route and client contexts operate on this same class.

### Authentication & Persistence

- JWT auth via `jose` with httpOnly cookies (`src/lib/auth.ts`)
- Server actions in `src/actions/` handle sign-up, sign-in, project CRUD
- Prisma + SQLite stores users and projects; project `messages` and `data` (file system) are JSON columns
- Anonymous users get session-scoped storage via `anon-work-tracker.ts`
- `src/middleware.ts` protects project API routes

### Mock Provider

When `ANTHROPIC_API_KEY` is not set, `src/lib/provider.ts` returns a mock language model that produces static code, allowing development without API access.

## Key Conventions

- **Path alias:** `@/*` maps to `./src/*`
- **UI components:** shadcn/ui style in `src/components/ui/` (Radix UI + Tailwind CSS v4)
- **Tests:** Co-located in `__tests__/` directories next to source, using Vitest + React Testing Library + jsdom
- **Prisma client output:** Generated to `src/generated/prisma/` (not default location)
- **Node compat:** `node-compat.cjs` is required via NODE_OPTIONS to fix Node 25+ Web Storage globals on the server
