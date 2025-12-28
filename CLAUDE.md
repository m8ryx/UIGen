# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. It uses Claude AI (via Anthropic API) to generate React components through a chat interface, with real-time preview and code editing capabilities.

**Key Features:**
- Chat-driven component generation using Claude AI
- Virtual file system (no files written to disk during development)
- Live preview with hot reload using in-browser JSX transformation
- Monaco-based code editor
- User authentication with project persistence
- Works without API key (uses mock static responses)

## Tech Stack

- **Next.js 15** with App Router and Turbopack
- **React 19**
- **TypeScript** with strict mode
- **Prisma** with SQLite (custom output to `src/generated/prisma/`)
- **Tailwind CSS v4**
- **Vercel AI SDK** with streaming responses
- **Vitest** for testing
- **Babel Standalone** for in-browser JSX transformation

## Development Commands

```bash
# Initial setup - Install deps, generate Prisma client, run migrations
npm run setup

# Development server with Turbopack
npm run dev

# Development server as daemon (logs to logs.txt)
npm run dev:daemon

# Build for production
npm run build

# Run production server
npm start

# Lint
npm run lint

# Run all tests
npm test

# Reset database (WARNING: destructive)
npm run db:reset
```

## Database & Prisma

**CRITICAL:** Prisma client is generated to a custom location: `src/generated/prisma/`

- **Schema location:** `prisma/schema.prisma`
- **Database:** SQLite at `prisma/dev.db`
- **After schema changes:** Run `npx prisma generate && npx prisma migrate dev`
- **Import Prisma client:** `import { prisma } from '@/lib/prisma'`

## Architecture Overview

### Core Concepts

**1. Virtual File System (`src/lib/file-system.ts`)**
- In-memory file system using Map-based tree structure
- No files written to disk during component generation
- Serializable for database persistence
- Main class: `VirtualFileSystem` with methods like `createFile()`, `readFile()`, `rename()`, `delete()`

**2. AI Provider System (`src/lib/provider.ts`)**
- Dual-mode operation: Real Claude API or Mock provider
- Mock provider returns static code when `ANTHROPIC_API_KEY` is not set
- Uses `claude-haiku-4-5` model for generation
- Implements `LanguageModelV1` interface from AI SDK

**3. AI Tools for File Operations**
- `str_replace_editor` (`src/lib/tools/str-replace.ts`) - Edit file contents via search/replace
- `file_manager` (`src/lib/tools/file-manager.ts`) - Rename/delete/move files
- Both tools operate on the VirtualFileSystem instance

**4. Preview System (`src/components/preview/PreviewFrame.tsx`)**
- Uses Babel Standalone to transform JSX/TSX in the browser
- Creates an in-browser import map for module resolution
- Injects transformed code into iframe with React 18
- Auto-detects entry point (looks for App.jsx, App.tsx, index.jsx, etc.)

**5. Chat Integration (`src/app/api/chat/route.ts`)**
- Streaming responses using Vercel AI SDK's `streamText()`
- System prompt from `src/lib/prompts/generation.tsx`
- Uses prompt caching (Anthropic ephemeral cache control)
- Saves messages + file system state to database on completion
- Max 40 steps for real API, 4 steps for mock provider

### State Management

**Two React Contexts:**

1. **FileSystemContext** (`src/lib/contexts/file-system-context.tsx`)
   - Manages VirtualFileSystem instance
   - Provides file CRUD operations to components
   - Persists to database for authenticated users
   - Initial data loaded from project

2. **ChatContext** (`src/lib/contexts/chat-context.tsx`)
   - Manages chat messages and streaming state
   - Handles AI SDK's `useChat()` hook
   - Syncs with file system updates
   - Persists messages to database

### Routing Structure

- `/` - Landing page (redirects authenticated users to their latest project)
- `/[projectId]` - Project workspace (same `MainContent` component as landing)
- `/api/chat` - Streaming AI endpoint with tool calling

**Auth Flow:**
- Authenticated users: Auto-create/redirect to project
- Anonymous users: Can use app, but data not persisted
- Anonymous work tracked via `src/lib/anon-work-tracker.ts`

### Data Models

```prisma
User {
  id, email, password (bcrypt)
  projects -> Project[]
}

Project {
  id, name, userId (nullable for anonymous)
  messages (JSON string)
  data (JSON string - serialized VirtualFileSystem)
}
```

### JSX Transformation Flow

1. User edits code or AI generates files
2. FileSystem context updates
3. PreviewFrame detects change via `refreshTrigger`
4. `jsx-transformer.ts` transforms all files with Babel
5. `createImportMap()` builds module resolution map
6. `createPreviewHTML()` generates iframe content
7. Iframe loads and executes transformed code

## Key Architectural Decisions

**Virtual File System Over Real Files:**
- Allows instant file operations without disk I/O
- Easier to serialize and persist to database
- Supports anonymous users without filesystem access
- Trade-off: Can't use standard Node.js tooling directly

**In-Browser JSX Transformation:**
- Avoids need for backend build step
- Enables instant preview updates
- Uses Babel Standalone (~2MB bundle, but cached)
- Trade-off: Limited to browser-compatible transforms

**Streaming AI Responses:**
- Better UX with progressive updates
- Uses Vercel AI SDK's tool calling with streaming
- Messages and file state saved only on completion
- Trade-off: More complex state management

**Dual Provider System:**
- Allows development/demo without API key
- Mock provider returns plausible static code
- Production uses real Claude API
- Trade-off: Mock responses aren't actually contextual

## Testing

- **Framework:** Vitest with jsdom environment
- **Testing Library:** React Testing Library
- **Config:** `vitest.config.mts` with tsconfigPaths plugin
- **Test location:** `__tests__/` directories alongside source files

**Run a single test file:**
```bash
npx vitest run src/components/chat/__tests__/MessageInput.test.tsx
```

**Watch mode for specific file:**
```bash
npx vitest watch src/lib/__tests__/file-system.test.ts
```

## Path Aliases

- `@/*` maps to `./src/*` (configured in `tsconfig.json`)

## Important Files & Directories

- `src/lib/file-system.ts` - Virtual file system implementation
- `src/lib/provider.ts` - AI model provider (real/mock)
- `src/lib/transform/jsx-transformer.ts` - In-browser Babel transformation
- `src/app/api/chat/route.ts` - AI streaming endpoint
- `src/lib/contexts/` - React contexts for file system and chat
- `src/generated/prisma/` - Generated Prisma client (DO NOT EDIT)
- `prisma/schema.prisma` - Database schema

## Environment Variables

```env
ANTHROPIC_API_KEY=sk-ant-... # Optional - uses mock provider if not set
```

## Common Gotchas

1. **Prisma client location:** Always import from `@/lib/prisma`, not `@prisma/client`
2. **File paths in VirtualFileSystem:** Must start with `/` (e.g., `/App.jsx` not `App.jsx`)
3. **Preview not updating:** Check browser console for Babel transformation errors
4. **Mock provider loops:** Limited to 4 steps to prevent repetitive responses
5. **Authentication:** `getSession()` from `@/lib/auth` returns session or null (JWT-based)
