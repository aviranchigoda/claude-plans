# Codex Command Center: Custom Desktop UI for Codex Cloud + Claude

## Context

The Codex Cloud TUI is severely limited - it shows a basic prompt/response/diff view with no way to visually test attempts, compare them side-by-side, or control model parameters. You're generating 4 attempts per task but can only view them one at a time in a text-based interface.

**Goal**: Build a proprietary Electron desktop app that gives you full control over Codex Cloud and Claude, replacing the Codex Cloud TUI entirely.

## Strategic Recommendation: Electron (not Terminal)

**Electron wins** for maximum control. Here's why:

| Capability | Electron | Terminal |
|---|---|---|
| Show 4 attempt diffs simultaneously | 2x2 grid with colored diffs | Impossible without tmux hacks |
| Stream 4 parallel build outputs | Split panes with live logs | One at a time |
| Rich diff visualization | Colored line-by-line, file tree | Basic `+`/`-` text |
| State persistence across sessions | Zustand + electron-store | Lost between runs |
| Model parameter control | Sliders, dropdowns, presets | CLI flags you have to remember |
| Future Claude integration | Direct API via `@anthropic-ai/sdk` | Another CLI to wrap |
| Prompt library | Searchable UI with tags | Text files |
| One-click apply + merge | Button click | Copy-paste commands |

**Critical technical finding**: Codex Cloud has NO public REST API (Cloudflare blocks direct calls with HTTP 403). The only way to interact programmatically is by spawning the `codex` CLI as a subprocess. Claude/Anthropic API, in contrast, is directly callable. The app will wrap `codex` CLI for Codex Cloud and call Anthropic API directly for Claude.

---

## Architecture

New project at `/Users/aviranchigoda/codex-command-center/`. Same stack as your existing tmux-desktop app (Electron 28 + React 18 + TypeScript + Vite + Tailwind + Zustand) so all your knowledge transfers.

```
Renderer (React UI)          Preload (contextBridge)       Main Process (Node.js)
─────────────────           ─────────────────────         ─────────────────────
window.api.codex.exec() --> ipcRenderer.invoke() ------> ipcMain.handle() -->
                            'codex:exec'                  codexService.exec()
                                                            spawn('codex', ['cloud', 'exec', ...])

window.api.claude.chat() -> ipcRenderer.invoke() ------> claudeService.chat()
                            'claude:chat'                   anthropic.messages.create()
```

### File Structure

```
codex-command-center/
├── package.json
├── electron.vite.config.ts          # Same as tmux-desktop
├── electron-builder.yml             # Same pattern, new app ID
├── tailwind.config.js               # Same dark theme
├── tsconfig.json + tsconfig.node.json + tsconfig.web.json
├── postcss.config.js
├── src/
│   ├── main/
│   │   ├── index.ts                 # Window creation, handler registration
│   │   ├── services/
│   │   │   ├── codex.service.ts     # spawn('codex', ...) wrapper
│   │   │   ├── claude.service.ts    # @anthropic-ai/sdk direct calls
│   │   │   ├── git.service.ts       # spawn('git', ...) wrapper
│   │   │   └── prompts.service.ts   # electron-store CRUD
│   │   └── ipc/
│   │       ├── codex.ipc.ts         # codex:exec, codex:list, codex:diff, codex:apply
│   │       ├── claude.ipc.ts        # claude:chat, claude:review
│   │       ├── git.ipc.ts           # git:branches, git:worktrees, git:checkout
│   │       ├── settings.ipc.ts      # settings:get, settings:set, settings:testCodex
│   │       └── prompts.ipc.ts       # prompts:list, prompts:save, prompts:delete
│   ├── preload/
│   │   ├── index.ts                 # contextBridge with typed API namespaces
│   │   └── index.d.ts              # Window.api type declaration
│   └── renderer/
│       ├── index.html
│       └── src/
│           ├── App.tsx              # HashRouter with routes
│           ├── main.tsx             # ReactDOM entry
│           ├── styles/globals.css   # Dark theme (reuse from tmux-desktop)
│           ├── store/appStore.ts    # Zustand store
│           ├── types/index.ts       # CodexTask, Attempt, Settings, etc.
│           ├── components/
│           │   ├── layout/          # MainLayout, Sidebar, Header
│           │   └── common/          # Button, Card, Badge, Modal, Input, Table,
│           │                        # StatusIndicator, DiffViewer (new)
│           └── pages/
│               ├── DashboardPage.tsx     # Overview: active tasks, auth, branch
│               ├── TaskSubmitPage.tsx     # Prompt editor + model config + submit
│               ├── TaskListPage.tsx       # All tasks table with status
│               ├── TaskDetailPage.tsx     # THE KEY PAGE: 2x2 attempt grid
│               ├── GitPage.tsx            # Branch/worktree management
│               └── SettingsPage.tsx       # Env ID, codex auth, Claude API key
```

---

## Core Service: `codex.service.ts`

This is the most critical file. It wraps every `codex cloud` CLI command:

```typescript
// All methods spawn the codex binary as a subprocess
// Key: use explicit binary path since Electron from Finder doesn't inherit shell PATH

async exec(options)   → spawn('codex', ['cloud', 'exec', '--env', envId, '--attempts', '4', prompt])
async list()          → spawn('codex', ['cloud', 'list', '--json', '--limit', '20'])
async status(taskId)  → spawn('codex', ['cloud', 'status', taskId])
async diff(taskId, n) → spawn('codex', ['cloud', 'diff', taskId, '--attempt', n])
async apply(taskId, n)→ spawn('codex', ['cloud', 'apply', taskId, '--attempt', n])
async verifyAuth()    → spawn('codex', ['cloud', 'list', '--json', '--limit', '1'])
```

**Binary path**: Stored in settings, auto-detected from `/Users/aviranchigoda/.nvm/versions/node/v24.13.0/bin/codex` on first run.

---

## Key UI: TaskDetailPage (Attempt Grid)

The primary value of this app - see all 4 attempts at once:

```
┌─────────────────────────┬─────────────────────────┐
│  Attempt 1              │  Attempt 2              │
│  ● READY                │  ● READY                │
│  +487/-19 (5 files)     │  +209/-6 (3 files)      │
│                         │                         │
│  DashboardPage.tsx      │  sessions.ipc.ts        │
│  ProcessesPage.tsx      │  preload/index.ts       │
│  ServerPage.tsx         │  SessionsPage.tsx       │
│  SessionsPage.tsx       │                         │
│  SettingsPage.tsx       │                         │
│                         │                         │
│  [View Diff] [Apply]   │  [View Diff] [Apply]    │
├─────────────────────────┼─────────────────────────┤
│  Attempt 3              │  Attempt 4              │
│  ● READY                │  ● READY                │
│  +289/-12 (2 files)     │  +996/-869 (15 files)   │
│                         │                         │
│  DashboardPage.tsx      │  (15 files listed)      │
│  SessionsPage.tsx       │                         │
│                         │                         │
│  [View Diff] [Apply]   │  [View Diff] [Apply]    │
└─────────────────────────┴─────────────────────────┘
```

Each card fetches its diff via `codex cloud diff TASK_ID --attempt N`, parses the unified diff, and shows a colored summary. Clicking "View Diff" expands to full colored diff view. Clicking "Apply" runs `codex cloud apply`.

---

## Key UI: TaskSubmitPage

Full control over task submission:

- **Prompt** - Large textarea with syntax highlighting hints
- **Saved Prompts** - Dropdown to load from prompt library
- **Branch** - Auto-populated from `git branch`, editable
- **Attempts** - Slider: 1-4 (default 4)
- **Model** - Dropdown: gpt-5.3-codex (default), or custom
- **Reasoning Effort** - Dropdown: low / medium / high / xhigh (default)
- **Environment** - Pre-filled from settings, editable
- **[Submit Task]** button → calls `codex cloud exec`
- **[Save Prompt]** button → stores in prompt library

---

## Implementation Phases

### Phase 1: Scaffold + Codex Service (build this now)
1. Create project directory and all config files
2. `package.json` with deps (copy from tmux-desktop, add `@anthropic-ai/sdk`, remove `ssh2`/`recharts`)
3. `npm install`
4. `codex.service.ts` - the subprocess wrapper
5. `git.service.ts` - git CLI wrapper
6. All IPC handlers + preload bridge
7. `src/main/index.ts` - Electron entry
8. Verify: `npm run dev` opens empty window

### Phase 2: Renderer Foundation
1. Copy common components from tmux-desktop (Button, Card, Badge, Modal, Input, Table, StatusIndicator)
2. Create `DiffViewer.tsx` - colored unified diff renderer (no Monaco yet)
3. `globals.css` - identical dark theme
4. Types, Zustand store, App.tsx routing
5. Layout components (MainLayout, Sidebar, Header)
6. Verify: `npm run dev` shows sidebar navigation

### Phase 3: Core Pages
1. **SettingsPage** - Configure env ID, test Codex auth, set Claude API key, set project path
2. **DashboardPage** - Show auth status, current branch, recent tasks from `codex cloud list --json`
3. **TaskSubmitPage** - Prompt form + config controls + submit
4. **TaskListPage** - Table of all tasks with status badges, auto-refresh
5. **TaskDetailPage** - The 2x2 attempt grid with diffs
6. **GitPage** - Branch list, current branch, basic worktree management
7. Verify: Full flow from submit → list → view attempts → apply

### Phase 4: Polish + Claude (future)
- Claude integration via `@anthropic-ai/sdk` for code review of diffs
- Prompt library with tags and search
- Monaco editor for rich diff viewing
- xterm.js embedded terminal
- Build monitor (stream `npm run build` output per attempt)

---

## Dependencies

```json
{
  "dependencies": {
    "@anthropic-ai/sdk": "^0.30.0",
    "@electron-toolkit/preload": "^3.0.0",
    "@electron-toolkit/utils": "^3.0.0",
    "electron-store": "^8.1.0",
    "lucide-react": "^0.312.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.21.3",
    "zustand": "^4.5.0"
  },
  "devDependencies": {
    "@types/node": "^20.11.5",
    "@types/react": "^18.2.48",
    "@types/react-dom": "^18.2.18",
    "@vitejs/plugin-react": "^4.2.1",
    "autoprefixer": "^10.4.17",
    "electron": "^28.2.0",
    "electron-builder": "^24.9.1",
    "electron-vite": "^2.0.0",
    "postcss": "^8.4.33",
    "tailwindcss": "^3.4.1",
    "typescript": "^5.3.3",
    "vite": "^5.0.12"
  }
}
```

## Files to Reuse from tmux-desktop

These files at `/Users/aviranchigoda/Desktop/tmux-desktop-main/` are copied and adapted:

| Source File | Target | Changes |
|---|---|---|
| `electron.vite.config.ts` | Same | Remove ssh2 external |
| `tailwind.config.js` | Same | Identical |
| `postcss.config.js` | Same | Identical |
| `src/renderer/src/styles/globals.css` | Same | Identical dark theme |
| `src/renderer/src/components/common/Button.tsx` | Same | Identical |
| `src/renderer/src/components/common/Card.tsx` | Same | Identical |
| `src/renderer/src/components/common/Badge.tsx` | Same | Identical |
| `src/renderer/src/components/common/Modal.tsx` | Same | Identical |
| `src/renderer/src/components/common/Input.tsx` | Same | Identical |
| `src/renderer/src/components/common/Table.tsx` | Same | Identical |
| `src/renderer/src/components/common/StatusIndicator.tsx` | Adapted | Codex auth instead of SSH |
| `src/renderer/src/components/layout/MainLayout.tsx` | Adapted | Codex auth check on mount |
| `src/renderer/src/components/layout/Sidebar.tsx` | Adapted | New nav items |
| `src/main/services/ssh.service.ts` | Template for codex.service.ts | Same spawn+EventEmitter pattern |
| `src/main/ipc/settings.ipc.ts` | Adapted | Codex/Claude settings instead of SSH |
| `src/preload/index.ts` | Adapted | New API namespaces |

## Verification

1. `npm run dev` - App launches with dark theme and sidebar
2. Settings page - Enter env ID, click "Test Codex Auth" → shows authenticated
3. Task Submit - Enter prompt, click Submit → task created in Codex Cloud
4. Task List - Shows tasks from `codex cloud list --json` with auto-refresh
5. Task Detail - Click a task → 2x2 grid shows all attempt diffs with colored output
6. Apply - Click "Apply" on an attempt → changes applied locally
7. `npm run build` - Builds successfully
