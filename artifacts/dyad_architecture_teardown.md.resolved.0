# Dyad Architecture Teardown — Full Reverse Engineering

> **Goal**: Understand Dyad deeply enough to rebuild a customized version.

## Overview

**Dyad v0.43.0** is a local AI app builder (Electron desktop app) that lets you prompt an LLM to generate full React/Next.js web apps. Think Lovable/v0/Bolt but running locally with your own API keys.

| Attribute | Value |
|-----------|-------|
| Language | TypeScript (95.2%) |
| Runtime | Electron 40 + Node.js 24+ |
| Frontend | React 19 + TanStack Router + Jotai + TailwindCSS 4 |
| Backend | Electron Main Process (Node) |
| Database | SQLite via better-sqlite3 + Drizzle ORM |
| AI SDK | Vercel AI SDK v6 (`ai` package) |
| Build | Vite + Electron Forge |
| License | Apache 2.0 (core) / FSL 1.1 (`src/pro/`) |

---

## Architecture Diagram

```mermaid
graph TB
    subgraph Electron["Electron App"]
        subgraph Main["Main Process (Node.js)"]
            M[src/main.ts] --> IPC[IPC Host]
            IPC --> Handlers[45+ IPC Handlers]
            Handlers --> DB[(SQLite DB)]
            Handlers --> AI[AI SDK Providers]
            Handlers --> Git[dugite / isomorphic-git]
            Handlers --> PTY[node-pty Terminal]
        end
        
        subgraph Preload["Preload Bridge"]
            P[src/preload.ts] --> CB[contextBridge]
        end
        
        subgraph Renderer["Renderer Process (Browser)"]
            R[src/renderer.tsx] --> Router[TanStack Router]
            Router --> Pages[9 Pages]
            Pages --> Components[100+ Components]
            Components --> Hooks[71 Custom Hooks]
            Hooks --> IPCClient[IPC Client]
        end
    end
    
    IPCClient -.->|invoke/on| CB
    CB -.->|ipcRenderer| IPC
```

---

## 1. Entry Points — The Three Pillars

### Main Process — [src/main.ts](file:///home/zimmy/.gemini/antigravity/scratch/dyad/src/main.ts)
The Electron main process. Responsibilities:
- Creates the `BrowserWindow`
- Registers ALL IPC handlers (before `app.ready`)
- Handles deep links (`dyad://` protocol) for OAuth returns, MCP server additions, prompt imports
- Manages app lifecycle (singleton lock, auto-update, performance monitoring)
- Custom `dyad-media://` protocol for serving persistent media files
- Database initialization (SQLite)
- Backup management
- Git safe directory configuration

### Preload — [src/preload.ts](file:///home/zimmy/.gemini/antigravity/scratch/dyad/src/preload.ts)
Security bridge between main and renderer:
- Exposes `window.electron.ipcRenderer` with **whitelisted channels only**
- Channel validation against typed contracts (`VALID_INVOKE_CHANNELS`, `VALID_RECEIVE_CHANNELS`)
- Also exposes `webFrame` for zoom control

### Renderer — [src/renderer.tsx](file:///home/zimmy/.gemini/antigravity/scratch/dyad/src/renderer.tsx)
React app entry:
- React 19 + StrictMode
- PostHog analytics (telemetry with opt-in/sampling)
- TanStack Query client with global error handling
- MCP tool consent system
- Agent consent queue (Jotai atoms)
- IPC event listeners for real-time updates

---

## 2. IPC Architecture — The Nervous System

> [!IMPORTANT]
> The IPC layer is the **most critical system** to understand. Every feature flows through it.

### Registration — [src/ipc/ipc_host.ts](file:///home/zimmy/.gemini/antigravity/scratch/dyad/src/ipc/ipc_host.ts)

45 handler modules registered at startup:

| Category | Handlers |
|----------|----------|
| **Core App** | app, chat, chat_stream, settings, shell, dependency |
| **Git/GitHub** | github, git_branch, version |
| **Cloud Deploy** | vercel, supabase, neon, capacitor |
| **AI** | chat_stream, local_model, token_count, language_model, plan, help_bot |
| **Files** | context_paths, import, media, upload, image_generation |
| **Pro Features** | pro, themes, visual_editing, agent_tools, free_agent_quota |
| **Security** | security, mcp, problems |
| **System** | window, node, debug, session, release_note, migration, portal |

### Contract System

IPC channels are typed via contracts in `src/ipc/contracts/` — this gives you full type safety between main↔renderer:

```
src/ipc/
├── contracts/       # TypeScript channel definitions
├── handlers/        # Main process implementations
├── preload/         # Channel whitelist generation
├── processors/      # Stream processing
├── shared/          # Shared types
├── types/           # Client-side typed IPC wrapper
└── utils/           # Helpers (git, process manager, etc.)
```

---

## 3. Database Schema — [src/db/schema.ts](file:///home/zimmy/.gemini/antigravity/scratch/dyad/src/db/schema.ts)

SQLite + Drizzle ORM. Key tables:

```mermaid
erDiagram
    apps ||--o{ chats : has
    apps ||--o{ versions : has
    chats ||--o{ messages : contains
    language_model_providers ||--o{ language_models : provides
    mcp_servers ||--o{ mcp_tool_consents : has
    
    apps {
        int id PK
        text name
        text path
        text githubOrg
        text githubRepo
        text supabaseProjectId
        text neonProjectId
        text vercelProjectId
        text installCommand
        text startCommand
        text chatContext
        bool isFavorite
        text themeId
    }
    
    chats {
        int id PK
        int appId FK
        text title
        text initialCommitHash
        bool pendingCompaction
    }
    
    messages {
        int id PK
        int chatId FK
        text role
        text content
        text commitHash
        text model
        json aiMessagesJson
        bool isCompactionSummary
    }
    
    prompts {
        int id PK
        text title
        text content
        text slug
    }
    
    custom_themes {
        int id PK
        text name
        text prompt
    }
```

**Key insight**: Each `app` is a generated web project tracked with git commits. Each `chat` is a conversation about an app, and `messages` link to commit hashes so you can revert to any point in the conversation.

---

## 4. AI Integration — The Brain

### Multi-Provider Support

Supported providers via Vercel AI SDK:

| Provider | Package |
|----------|---------|
| OpenAI | `@ai-sdk/openai` |
| Anthropic | `@ai-sdk/anthropic` |
| Google Gemini | `@ai-sdk/google` |
| Google Vertex AI | `@ai-sdk/google-vertex` |
| Amazon Bedrock | `@ai-sdk/amazon-bedrock` |
| Azure OpenAI | `@ai-sdk/azure` |
| xAI (Grok) | `@ai-sdk/xai` |
| OpenAI-compatible | `@ai-sdk/openai-compatible` (Ollama, LM Studio, etc.) |

### Chat Modes

4 distinct modes with different system prompts:

| Mode | Purpose | File |
|------|---------|------|
| **Build** | Generate/edit code with `<dyad-write>` tags | `system_prompt.ts` |
| **Ask** | Answer questions, NO code output | `system_prompt.ts` |
| **Local Agent** | Agentic mode with tool use | `local_agent_prompt.ts` |
| **Plan** | Planning mode before coding | `plan_mode_prompt.ts` |

### Custom XML Tags (Code Protocol)

Dyad uses custom XML tags for structured LLM output:
- `<dyad-write path="..." description="...">` — Create/update files
- `<dyad-delete path="...">` — Delete files
- `<dyad-rename from="..." to="...">` — Rename files
- `<dyad-add-dependency packages="...">` — Install npm packages
- `<dyad-command type="rebuild|restart|refresh">` — App control
- `<dyad-chat-summary>` — Chat title generation

### AI Rules System

Each generated app can have an `AI_RULES.md` file that overrides the default tech stack prompt. The default dictates:
- React + TypeScript + React Router
- TailwindCSS + shadcn/ui
- Specific directory structure (`src/pages/`, `src/components/`)

---

## 5. Component Architecture

### Pages (Routes)

| Route | Page | Description |
|-------|------|-------------|
| `/` | home.tsx | App list + creation |
| `/chat/$chatId` | chat.tsx | Main AI chat interface |
| `/app/$appId` | app-details.tsx | App management (32KB!) |
| `/settings` | settings.tsx | Provider keys, preferences |
| `/hub` | hub.tsx | Template hub |
| `/library` | library.tsx | Component library |
| `/themes` | themes.tsx | Design themes |
| `/prompts` | prompts.tsx | Saved prompts |
| `/media` | media.tsx | Media management |

### Key UI Components (100+)

Organized into feature groups:
- **Chat**: ChatPanel, ChatList, ChatModeSelector, ChatInputControls
- **AI**: ModelPicker, AIGeneratorTab, ThinkingBudgetSelector
- **App Management**: AppList, CreateAppDialog, ImportAppDialog, AppUpgrades
- **Code Preview**: preview_panel/ (iframe-based live preview)
- **Git**: GithubBranchManager, GitHubConnector
- **Cloud**: VercelConnector, SupabaseConnector, NeonConnector
- **Settings**: ProviderSettings, SettingsList
- **Pro**: ProBanner, ProModeSelector, DyadProTrialDialog
- **Base UI**: ui/ (shadcn/ui components)

### State Management

| Tool | Purpose |
|------|---------|
| **Jotai** | Client-side atoms (pending consents, agent todos, questionnaires) |
| **TanStack Query** | Server state / IPC data (settings, apps, chats, models) |
| **React Context** | Minimal usage via `src/contexts/` |

---

## 6. App Execution Pipeline

When a user prompts the AI to build an app:

```mermaid
sequenceDiagram
    participant U as User
    participant R as Renderer
    participant M as Main Process
    participant AI as AI Provider
    participant FS as File System
    participant Git as Git
    
    U->>R: Type prompt in chat
    R->>M: IPC: stream-chat
    M->>AI: Send system prompt + user message
    AI-->>M: Stream response with <dyad-write> tags
    M->>M: Parse XML tags from stream
    M->>FS: Write files to app directory
    M->>Git: git add + commit
    M-->>R: Stream chunks to UI
    R->>R: Update chat messages
    R->>R: Refresh preview iframe
```

---

## 7. Pro vs Free Tier

The `src/pro/` directory is **FSL-licensed** (not Apache 2.0). It contains:

| Feature | Location |
|---------|----------|
| Turbo Edits v2 | `pro/main/prompts/turbo_edits_v2_prompt.ts` |
| Visual Editing | `pro/main/ipc/handlers/visual_editing_handlers.ts` |
| Agent Tools | `pro/main/ipc/handlers/local_agent/` |
| Themes | `pro/main/ipc/handlers/themes_handlers.ts` |
| Pro API key | `src/main/pro.ts` |
| Free agent quota | `ipc/handlers/free_agent_quota_handlers.ts` |

> [!WARNING]
> The `src/pro/` code is **not** Apache 2.0. If you rebuild, you'd need to reimplement these features yourself or remove them.

---

## 8. Build & Package System

| Tool | Config | Purpose |
|------|--------|---------|
| Vite | `vite.main.config.mts` | Main process bundling |
| Vite | `vite.preload.config.mts` | Preload script bundling |
| Vite | `vite.renderer.config.mts` | React app bundling |
| Vite | `vite.worker.config.mts` | TypeScript checker worker |
| Electron Forge | `forge.config.ts` | Package + distribute |
| Drizzle Kit | `drizzle.config.ts` | DB migration generation |

Platform targets:
- **macOS**: .zip (signed + notarized)
- **Windows**: Squirrel installer (Azure code signing)
- **Linux**: .deb, .rpm, .AppImage

---

## 9. Key Customization Points for Your Rebuild

> [!TIP]
> These are the files/systems you'd want to modify for a custom version:

### 🎯 Branding
- `assets/icon/` — App icon
- `package.json` — Name, description, author
- `forge.config.ts` — Protocol name (`dyad://`), signing
- PostHog key in `renderer.tsx` — Replace or remove telemetry

### 🧠 AI Behavior
- `src/prompts/system_prompt.ts` — The master system prompt (24KB)
- `src/prompts/local_agent_prompt.ts` — Agent behavior (21KB)
- Default `AI_RULES` in system_prompt.ts — Default tech stack

### 🔌 Provider Support
- `package.json` dependencies — Add/remove AI SDK providers
- `src/ipc/handlers/chat_stream_handlers.ts` — Provider routing
- `src/ipc/handlers/language_model_handlers.ts` — Model management

### 💾 Data Model
- `src/db/schema.ts` — Add custom fields/tables
- `drizzle/` — Migration files

### 🎨 UI/UX
- `src/components/` — All 100+ components
- `src/styles/` — Global styles
- `src/pages/` — Page layouts
- `src/components/ui/` — Base component library

### 🔧 Features to Remove (Simplify)
- Supabase/Neon/Vercel integrations (if not needed)
- GitHub integration (if not needed)
- Capacitor mobile export
- PostHog telemetry
- Pro tier gating

---

## 10. File Count Summary

```
src/
├── components/     96 files + 6 subdirs  (UI)
├── hooks/          71 files              (React hooks)
├── ipc/            ~50 files             (IPC system)
├── prompts/        10 files              (AI prompts)
├── pages/          9 files               (Routes)
├── db/             2 files               (Database)
├── pro/            ~20 files             (Pro features)
├── main/           2 files               (Settings, pro)
├── atoms/          ~5 files              (Jotai state)
├── contexts/       ~3 files              (React context)
├── lib/            ~10 files             (Utilities)
├── utils/          ~8 files              (Helpers)
└── 6 entry files   (main.ts, renderer.tsx, preload.ts, router.ts, etc.)
```

**Total: ~300+ TypeScript files, ~3.8MB of source code.**

---

## Next Steps

When you're ready to rebuild, the approach would be:

1. **Fork & strip** — Remove `src/pro/`, telemetry, and integrations you don't need
2. **Rebrand** — Update names, icons, protocol handlers
3. **Customize prompts** — Rewrite `system_prompt.ts` with your preferred behavior
4. **Modify UI** — Restyle components, change layout, add your features
5. **Test** — `npm run dev` to run locally

Let me know what direction you want to take with the custom build.
