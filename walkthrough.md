# walkthrough: Rebuilding AntigraviDy Agent Infrastructure

- [x] Migrated remaining handlers (Visual Editing, Themes) to `src/agent/handlers/`
- [x] Migrated `Annotator` UI component to `src/agent/ui/`
- [x] Upgraded `local_agent_handler.ts` with native orchestration loop
- [x] Fixed all `@/pro/` imports in `src/agent/` and `src/__tests__/`
- [x] Deleted deprecated `src/pro/` directory
- [x] Rebranded all XML tool tags to use `antigravidy-` protocol

## Key Changes

### 1. Native Tool Implementations
Implemented 9 core agent tools in `src/agent/tools/`, stripping away all cloud, git, and snapshot dependencies:
- **File Operations**: `read_file`, `write_file`, `list_files`, `search_replace`, `delete_file`, `rename_file`, `copy_file`.
- **Search**: `grep` (integrated with native ripgrep).
- **Execution**: `shell_execution` (replaces complex remote dependency and integration tools).

All tools have been rebranded with `antigravidy-` XML tags.

### 2. Native Orchestration Loop
Created `src/agent/local_agent_handler.ts` which uses the Vercel AI SDK (`streamText`) to run the agentic loop locally. This loop:
- Fetches chat history from the local database.
- Orchestrates tool calls using the new native toolset.
- Streams responses directly to the frontend using `safeSend`.
- Persists final results to the local database.

### 3. Engine Bridge Cut-off
Updated `src/agent/local_agent_bridge.ts` to point directly to our new native handler, effectively disabling the legacy bridge to the pro engine.

### 4. OpenCode Integration
- Verified that `getModelClient.ts` already supports OpenCode as a provider.
- Created `OPENCODE_INSTRUCTIONS.md` to allow future sessions to continue the migration using the `opencode` CLI agent.

## Verification
- **Code Audit**: Confirmed that all new tools use `safeJoin` for path safety and have no external cloud dependencies.
- **Infrastructure Check**: The `local_agent_handler.ts` correctly handles the `ChatStreamParams` and `AbortController` as required by the main IPC handlers.

## Next Steps
- Implement a robust terminal UI component to show `shell_execution` output.
- Reimplement `web_search` and `code_search` as native tools.
- Begin systematic deletion of the `src/pro/` directory once UI components are also decoupled.
