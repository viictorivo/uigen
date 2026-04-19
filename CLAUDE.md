# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Development
npm run dev          # Start dev server with Turbopack on port 3000
npm run dev:daemon   # Start dev server in background, logs to logs.txt
npm run build        # Production build
npm run start        # Run production server

# Setup (first time or after schema changes)
npm run setup        # install + prisma generate + db migrations
npm run db:reset     # Reset SQLite database

# Quality
npm run lint         # ESLint
npm run test         # Vitest (unit tests in src/lib/__tests__/)
```

## Architecture

UIGen is an AI-powered React component generator. Users describe components in natural language; Claude generates code that renders live in an iframe.

### Request Flow

```
User message → /api/chat/route.ts → Claude (or MockLanguageModel)
  → tool calls (str_replace_editor, file_manager)
  → VirtualFileSystem (in-memory, no disk writes)
  → FileSystemProvider context
  → PreviewFrame (Babel compiles JSX in-browser → iframe)
```

### Key Modules

- **`src/lib/file-system.ts`** — In-memory virtual file system. All generated code lives here. Serializable to JSON for database persistence.
- **`src/lib/provider.ts`** — Selects AI provider. Uses Claude Haiku 4.5 when `ANTHROPIC_API_KEY` is set; falls back to `MockLanguageModel` (generates static demo components).
- **`src/lib/transform/jsx-transformer.ts`** — Converts virtual FS to an HTML document with Babel-compiled JSX and import maps, injected into the preview iframe.
- **`src/lib/contexts/`** — `ChatProvider` wraps `useAIChat`, handles tool execution, tracks anonymous sessions. `FileSystemProvider` shares virtual FS state across the app.
- **`src/lib/tools/`** — Tool definitions for Claude: `str_replace_editor` (create/view/replace files) and `file_manager` (directory ops).
- **`src/lib/prompts/generation.tsx`** — System prompt sent to Claude on every chat request. Uses Anthropic `ephemeral` cache control.
- **`src/lib/auth.ts`** — JWT sessions via `jose`, cookie-based (7-day), bcrypt password hashing.
- **`src/actions/`** — Next.js server actions: auth (signUp, signIn, signOut, getUser) and project CRUD.

### Routing

- `src/app/page.tsx` — Home: redirects authenticated users to their latest project; shows anonymous UI otherwise.
- `src/app/[projectId]/page.tsx` — Loads saved project (messages + file data) from SQLite.
- `src/app/api/chat/route.ts` — Streaming chat endpoint. Persists project to DB for authenticated users.
- `src/middleware.ts` — Auth middleware protecting routes.

### Data Model (Prisma/SQLite)

- **User**: email, hashedPassword
- **Project**: name, userId, messages (JSON), fileData (JSON)

### Environment

- `ANTHROPIC_API_KEY` — Optional. Without it, the mock provider runs automatically.
- TypeScript path alias: `@/*` → `src/*`
