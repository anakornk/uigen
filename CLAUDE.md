# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe components they want to create, and the AI generates React code that renders in real-time. The application uses a virtual file system (no files written to disk) and supports both authenticated and anonymous users.

## Development Commands

### Initial Setup
```bash
npm run setup  # Installs dependencies, generates Prisma client, runs migrations
```

### Development
```bash
npm run dev         # Start development server with Turbopack
npm run dev:daemon  # Start dev server in background, logs to logs.txt
```

### Building and Running
```bash
npm run build  # Build for production
npm run start  # Start production server
```

### Testing and Linting
```bash
npm test  # Run tests with Vitest
npm run lint  # Run ESLint
```

### Database
```bash
npx prisma generate           # Regenerate Prisma client after schema changes
npx prisma migrate dev        # Create and apply new migration
npm run db:reset             # Reset database (WARNING: deletes all data)
npx prisma studio            # Open Prisma Studio GUI
```

Note: All npm scripts use `NODE_OPTIONS='--require ./node-compat.cjs'` for Node.js compatibility.

## Architecture

### Core Concepts

**Virtual File System (VFS)**
- The entire project uses an in-memory file system (`src/lib/file-system.ts`)
- No actual files are written to disk during component generation
- The VFS is serialized to the database for persistence
- Root path is `/`, all project files exist relative to this root
- Every project must have a `/App.jsx` file as the entrypoint

**AI Component Generation Flow**
1. User sends a message via `ChatInterface` component
2. Request goes to `/api/chat/route.ts` which uses Vercel AI SDK's `streamText`
3. AI gets two tools: `str_replace_editor` (file editing) and `file_manager` (file operations)
4. AI manipulates the VFS by calling these tools
5. Tool calls are intercepted by `FileSystemContext` which updates the VFS
6. React state triggers re-render of the preview iframe with updated code
7. On completion, messages and VFS state are saved to database (for authenticated users)

**Mock Provider**
- If `ANTHROPIC_API_KEY` is not set, a `MockLanguageModel` is used (`src/lib/provider.ts`)
- Returns static/mock components instead of calling Claude API
- Useful for development without API costs

### Key Files and Their Roles

**Virtual File System**
- `src/lib/file-system.ts` - Core VFS implementation with Map-based tree structure
- `src/lib/contexts/file-system-context.tsx` - React context wrapping VFS, handles tool calls from AI
- Supports: create, read, update, delete, rename, view with line ranges, str_replace operations

**AI Integration**
- `src/app/api/chat/route.ts` - Main chat endpoint, sets up streaming with tools
- `src/lib/provider.ts` - Model provider abstraction, includes mock implementation
- `src/lib/prompts/generation.tsx` - System prompt for AI (instructs it to use VFS, create App.jsx, etc.)
- `src/lib/tools/str-replace.ts` - Tool definition for file editing operations
- `src/lib/tools/file-manager.ts` - Tool definition for file operations (rename, delete)

**Preview System**
- `src/components/preview/PreviewFrame.tsx` - Iframe that runs user's generated code
- Uses `@babel/standalone` to transpile JSX on the client
- Injects all VFS files as modules into the iframe's runtime
- Import alias `@/` resolves to VFS files

**Authentication & Projects**
- `src/lib/auth.ts` - JWT-based session management with cookies
- `src/middleware.ts` - Protects certain API routes requiring authentication
- `src/actions/` - Server actions for auth (signup/signin/signout) and project CRUD
- Anonymous users: Work stored in sessionStorage (`src/lib/anon-work-tracker.ts`)
- Authenticated users: Projects persisted to SQLite via Prisma

**Database Schema** (`prisma/schema.prisma`)
- `User`: id, email, password (bcrypt hashed)
- `Project`: id, name, userId, messages (JSON string), data (JSON string of VFS), timestamps
- Prisma client generated to `src/generated/prisma/` (custom output location)

**UI Components**
- `src/components/chat/` - Chat interface, message list, markdown rendering
- `src/components/editor/` - Code editor (Monaco), file tree for VFS navigation
- `src/components/preview/` - Preview frame for running generated code
- `src/components/ui/` - shadcn/ui components (button, dialog, tabs, etc.)

### Routing Structure

- `/` - Home page. Anonymous users see main interface. Authenticated users redirect to latest project.
- `/[projectId]` - Project-specific page for authenticated users
- `/api/chat` - POST endpoint for AI chat (accepts messages, files, projectId)

### Important Patterns

**Path Resolution**
- All file paths in VFS start with `/`
- Import alias `@/` maps to VFS root for React components
- Example: File at `/components/Button.jsx` imports as `@/components/Button`

**State Management**
- `FileSystemContext` provides VFS access to all components
- `ChatContext` manages chat state (messages, streaming status)
- Both contexts initialized in `src/app/main-content.tsx`

**Testing**
- Vitest with React Testing Library
- Tests use jsdom environment
- Component tests in `__tests__` folders next to components

**Styling**
- Tailwind CSS v4 with `@tailwindcss/postcss`
- shadcn/ui components configured with "new-york" style
- Custom CSS in `src/app/globals.css`

## Development Notes

- The generated Prisma client lives in `src/generated/prisma/` instead of the default location
- Monaco Editor and Babel Standalone are large dependencies loaded client-side for code editing/preview
- The preview iframe uses a sandboxed environment with no access to parent window
- When working on the AI prompt, edit `src/lib/prompts/generation.tsx`
- Message history includes tool calls and results, enabling the AI to see file state
