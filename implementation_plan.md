# Hybrid AI App Builder — Dyad × Antigravity

## The Vision

Build a **local AI app builder** that combines:

- **Dyad's DNA**: Live preview iframe, project scaffolding, git versioning, multi-provider AI, beautiful chat UI
- **Antigravity's DNA**: Full agentic capabilities — terminal execution, web search/crawl, browser automation, deep codebase analysis, MCP server ecosystem, multi-model orchestration

The result: a desktop app where you prompt an AI that can not only write code but also **run commands, search the web, browse pages, manage packages, debug via terminal, and use any MCP tool** — all while showing you a live preview.

---

## User Review Required

> [!IMPORTANT]
> **Naming & Branding**: What do you want to call it? Some ideas: "Forge", "Nexus", "Prism", "Zimmy" — or something else entirely? This affects package name, protocol handler, icons, etc.

> [!IMPORTANT]
> **Scope Decision**: Two paths forward:
> 
> | Approach | Effort | Risk | Payoff |
> |----------|--------|------|--------|
> **A) Fork Dyad + Layer In** | Medium (~2-3 weeks) | Low — proven foundation | Fast to working product |
> **B) Clean-room Rebuild** | High (~6-8 weeks) | Medium — ground-up | Full control, no legacy |
> 
> **I recommend Approach A** — Dyad already has 90% of the hard stuff (Electron lifecycle, IPC contracts, SQLite/Drizzle, live preview, git integration, model picker). We strip the pro layer, rebrand, then add the Antigravity-style powers.

> [!WARNING]
> **License**: Dyad's core is Apache 2.0 but `src/pro/` is FSL 1.1 (Functional Source License). We MUST remove or rewrite everything in `src/pro/` for a custom build. This includes: turbo edits v2, visual editing, agent tools (the good ones), themes handlers. We'd reimplement these ourselves.

## Open Questions

1. **Which AI providers do you actually use?** Dyad supports 8+. We can slim it down to just the ones you care about (saves complexity).

2. **Do you want cloud deploy integrations?** Dyad has Vercel, Supabase, Neon, GitHub. Want all, some, or none?

3. **MCP servers**: Do you want to be able to add custom MCP servers (like the IRS taxpayer one you have now) directly into the app builder?

4. **Target platforms**: Linux only? Or also Mac/Windows?

5. **Default tech stack**: Dyad defaults to React + TypeScript + TailwindCSS + shadcn/ui for generated apps. Want to keep that or change it?

---

## Proposed Changes

### Phase 1: Strip & Rebrand (Foundation)

#### Strip Pro/Telemetry Layer

- **Remove** entire `src/pro/` directory (FSL-licensed)
- **Remove** PostHog telemetry from `src/renderer.tsx`
- **Remove** Dyad Pro API key handling, trial dialogs, budget tracking
- **Remove** free agent quota system
- **Rewrite** features we want back:
  - Agent tool system (reimplemented from scratch)
  - Theme system (simplified, open)
  - Edit file tool (our own implementation)

#### [MODIFY] [package.json](file:///home/zimmy/.gemini/antigravity/scratch/dyad/package.json)
- Rename to custom app name
- Update author, repository, description
- Remove unnecessary cloud SDK deps (if not using Vercel/Supabase/Neon)
- Keep: Electron, Vite, React, AI SDK, Drizzle, better-sqlite3, node-pty, dugite

#### [MODIFY] [src/main.ts](file:///home/zimmy/.gemini/antigravity/scratch/dyad/src/main.ts)
- Change protocol handler from `dyad://` to custom name
- Remove Dyad Pro deep link handlers
- Remove auto-update pointing to dyad-sh/dyad
- Update window title, icon paths

#### [MODIFY] [src/renderer.tsx](file:///home/zimmy/.gemini/antigravity/scratch/dyad/src/renderer.tsx)
- Remove PostHog entirely
- Remove Dyad Pro budget prefetch
- Simplify to clean React + Router + QueryClient

#### [MODIFY] [forge.config.ts](file:///home/zimmy/.gemini/antigravity/scratch/dyad/forge.config.ts)
- Update protocol schemes, icon paths, publisher config
- Remove Apple/Azure signing (unless you want to distribute)

---

### Phase 2: Enhanced Agent System (The Antigravity Layer)

This is where the hybrid magic happens. We reimplement the agent tool system with Antigravity-style capabilities.

#### [NEW] `src/ipc/handlers/agent/terminal_tool.ts`
Full terminal access via `node-pty` (already a dependency):
- Execute shell commands with streaming output
- Persistent terminal sessions (like Antigravity's `run_command`)
- Command history and output capture
- Safety: configurable allow/deny lists for commands

#### [NEW] `src/ipc/handlers/agent/web_search_tool.ts`
Web search capability:
- Integration with search APIs (SearXNG self-hosted, or Brave/Google)
- Returns summarized results with citations
- Context injection into chat

#### [NEW] `src/ipc/handlers/agent/web_crawl_tool.ts`
Page content extraction:
- Fetch URL → HTML → Markdown conversion
- Useful for reading documentation during code generation
- Same pattern as Antigravity's `read_url_content`

#### [NEW] `src/ipc/handlers/agent/file_tools.ts`
Enhanced file operations (replacing `src/pro/` agent tools):
- `read_file` — with line range support
- `write_file` — full file creation
- `edit_file` — surgical edits with search/replace
- `list_files` — directory listing with glob
- `grep` — ripgrep integration (already bundled via `@vscode/ripgrep`)
- `code_search` — semantic code search

#### [NEW] `src/ipc/handlers/agent/mcp_bridge_tool.ts`
Bridge to MCP servers:
- Expose all connected MCP server tools to the AI agent
- Dynamic tool discovery from running MCP servers
- Consent system (already partially exists in Dyad)

#### [MODIFY] `src/prompts/system_prompt.ts`
Rewrite the system prompt to combine Dyad's code generation protocol with Antigravity's agentic workflow:
- Keep `<dyad-write>`, `<dyad-delete>`, `<dyad-rename>` tags
- Add terminal tool usage guidelines
- Add web search/crawl guidelines
- Add "think before you act" reasoning prompts
- Multi-step planning with verification

#### [MODIFY] `src/prompts/local_agent_prompt.ts`
Enhanced agent prompt with:
- Terminal execution awareness
- Web research capability
- Multi-file editing patterns
- Self-verification workflow (edit → read → verify)

---

### Phase 3: UI Enhancements

#### [NEW] `src/components/TerminalPanel.tsx`
Integrated terminal panel (split view):
- Shows agent's terminal activity in real-time
- User can also type commands directly
- Built on `node-pty` + xterm.js

#### [MODIFY] `src/components/ChatPanel.tsx`
Enhanced chat with:
- Tool use visualization (show what the agent is doing)
- Terminal output inline in chat
- Web search results displayed nicely
- File diff previews

#### [NEW] `src/components/AgentActivityPanel.tsx`
Real-time view of what the agent is doing:
- File reads/writes
- Terminal commands
- Web searches
- MCP tool calls
- Think/plan display

#### [MODIFY] `src/pages/settings.tsx`
New settings sections:
- Terminal configuration (shell, safety rules)
- Web search provider selection
- MCP server management (enhanced)
- Agent behavior tuning

---

### Phase 4: Polish & Ship

#### Custom branding
- New app icon
- Custom color palette
- Updated splash/onboarding flow

#### Enhanced defaults
- Better default `AI_RULES.md` template
- More scaffold templates
- Smarter context management

---

## Architecture After Hybrid

```mermaid
graph TB
    subgraph App["Custom App Builder"]
        subgraph Main["Main Process"]
            IPC[IPC Host] --> CodeTools[File Tools]
            IPC --> Terminal[Terminal Tool<br/>node-pty]
            IPC --> WebSearch[Web Search Tool]
            IPC --> WebCrawl[Web Crawl Tool]
            IPC --> MCPBridge[MCP Bridge]
            IPC --> AI[AI SDK<br/>Multi-Provider]
            IPC --> Git[Git Integration]
            IPC --> DB[(SQLite)]
        end
        
        subgraph Renderer["Renderer"]
            Chat[Chat Panel] --> Preview[Live Preview]
            Chat --> TermUI[Terminal Panel]
            Chat --> Activity[Agent Activity]
            Chat --> FileTree[File Explorer]
        end
    end
    
    MCPBridge --> MCP1[IRS Taxpayer]
    MCPBridge --> MCP2[Custom MCP]
    MCPBridge --> MCPN[Any MCP Server]
    
    AI --> OpenAI[OpenAI]
    AI --> Claude[Anthropic]
    AI --> Gemini[Google]
    AI --> Ollama[Local Models]
```

---

## Verification Plan

### Automated Tests
- `npm run dev` — verify app launches
- `npm run test` — existing Vitest suite
- Test terminal tool execution
- Test web search integration
- Test file edit → preview update pipeline

### Manual Verification
- Create a new app via prompt
- Verify live preview works
- Test terminal tool (agent runs `npm install`)
- Test web search (agent researches a library)
- Test MCP tool integration
- Test multi-model switching (OpenAI ↔ Anthropic ↔ Ollama)
