# SSH Session Control — UI Rewrite Implementation Plan

## Context

The SSH Session Control Electron app has a mature backend (43 IPC channels, 9 services, full Zustand store) but all UI button interactions produce "zero response." The root cause is that `useSimulatedData()` in `App.tsx:184` overwrites the entire store every 5 seconds with fake data, masking any real IPC results. Additionally, button handlers fire-and-forget IPC calls without awaiting results, updating state, or showing feedback. There is no toast notification system and no confirmation dialogs for destructive actions.

The task has three priorities: P1 (fix broken IPC), P2 (expand panel features), P3 (architectural transformation with sidebar + resizable panels). This plan covers all three.

---

## Execution Order

**P1 first → P3 layout skeleton → P2 panel features → P3 completion**

P1 fixes the fundamental broken feedback loop. P3's layout provides the container architecture P2's expanded panels need. P2 fills the panels with features. P3 completion adds keyboard shortcuts, command palette wiring, and layout presets.

---

## Phase 1: Fix All Broken IPC Handlers (Priority 1)

### 1.1 Remove Simulated Data, Wire Real IPC Bootstrap

**Root cause file:** `src/renderer/src/lib/simulatedData.ts` — `useSimulatedData()` hook (line 548-704) fills store with fake data on mount, then overwrites connections/sessions/processes/telemetry every 5 seconds.

**Fix in `src/renderer/src/App.tsx`:**
- Remove `import { useSimulatedData }` (line 3)
- Remove `const { initialized } = useSimulatedData()` (line 184)
- Replace with new `useDataBootstrap()` hook

**New file: `src/renderer/src/hooks/useDataBootstrap.ts`**
- On mount: call real IPC endpoints to populate store:
  - `window.api.ssh.allStatuses()` → `setConnectionStatus()` for each server
  - `window.api.power.state()` → `setPowerState()`
  - `window.api.logs.getEntries(100)` → `addLogEntries()`
  - For each connected server: `window.api.sessions.list()`, `window.api.processes.list()`, `window.api.server.stats()`
- Start 5-second polling interval calling real IPC (same endpoints)
- Return `{ initialized: boolean }`
- Gate simulated data behind `import.meta.env.VITE_SIMULATE === 'true'` for dev fallback

### 1.2 Add Toast Notification System

**New file: `src/renderer/src/components/system/ToastContainer.tsx`**
- Bottom-right stacked notifications per spec §5.16
- `--bg-surface`, left 2px accent border by severity, `--text-sm`, auto-dismiss 5s
- No rounded corners, no icons

**Modify `src/renderer/src/store/appStore.ts`:**
- Add `ToastSlice`: `{ toasts: Toast[], addToast(message, level), removeToast(id) }`
- Add `OperationSlice`: `{ operations: Record<string, 'idle'|'loading'|'success'|'error'>, setOperation(key, status) }`

**Modify `src/renderer/src/App.tsx`:**
- Render `<ToastContainer />` as overlay

### 1.3 Fix Shared API Types

**Modify `src/renderer/src/types/index.ts`:**
- Add `IpcResult<T>` type: `{ success: boolean, error?: string, [key: string]: unknown }`
- Add full `ElectronAPI` interface matching the preload bridge's actual return types

**Remove local `declare global { interface Window { api } }` from:**
- `src/renderer/src/components/panels/SSHConnectionPanel.tsx` (lines 15-35)
- `src/renderer/src/components/panels/SSHConfigEditor.tsx` (its local type declaration)
- Replace with shared import from `types/index.ts`

### 1.4 Fix Each Button Handler (8 buttons)

Pattern for each: await IPC result → parse `{ success, error }` → update store → show toast → handle loading state.

**`src/renderer/src/components/panels/SSHConnectionPanel.tsx`:**

1. **CONNECT ALL** (line 167-169): Add loading state. `handleConnectAll`: set button to "CONNECTING...", await `window.api.ssh.connectAll()`, parse response `{ success, results }`, call `setConnectionStatus(serverId, status)` for each server, measure latency with `window.api.ssh.latency()`, show success/error toast.

2. **DISCONNECT ALL** (line 171-173): Show confirmation dialog (use existing `Modal` component): "DISCONNECT ALL SSH CONNECTIONS? Active tmux sessions will persist." On confirm: await `window.api.ssh.disconnectAll()`, update store to disconnected, show toast.

**`src/renderer/src/components/panels/TmuxSessionPanel.tsx`:**

3. **NEW SESSION**: Show input dialog with server selector dropdown + session name input. On submit: await `window.api.sessions.create(serverId, name)`, refresh sessions list, show toast. On error (e.g., duplicate name): show error in dialog.

4. **KILL SESSION**: Require session selection first (already has `selectedSession` in store). No selection → warning toast "No session selected". With selection → confirmation dialog: "Kill session '{name}' on {server}?" On confirm: await `window.api.sessions.kill()`, refresh list, clear selection, show toast.

**`src/renderer/src/components/panels/ClaudeProcessPanel.tsx`:**

5. **REFRESH**: Button text → "REFRESHING...", await `window.api.processes.list(serverId)` for each server, parse `{ success, processes }`, call `setProcesses()`, revert button. Flash updated cells with `data-pulse` class.

6. **KILL SELECTED**: Require row selection. No selection → warning toast. With selection → confirmation dialog: "Kill process PID {pid} on {server}? Signal: SIGTERM." On confirm: await `window.api.processes.kill(serverId, pid)`, refresh list, show toast.

**`src/renderer/src/components/panels/SSHConfigEditor.tsx`:**

7. **SAVE**: Fix API response parsing — `window.api.config.write(content)` returns `{ success, error }`, not void. Before save: show diff preview. On confirm: await write, update baseline content on success, show toast.

8. **DIFF**: Fix API response parsing — `window.api.config.diff()` returns `{ success, diff: DiffLine[] }`. Render diff lines with `--accent-dim-green` for additions, `--accent-dim-red` for deletions. Toggle view on button click.

### 1.5 Add Push-Based Event Channels

**Modify `src/main/index.ts`:**
- After window creation: `logAggregator.on('entry', (entry) => mainWindow.webContents.send('log:new', entry))`
- Wire SSH manager status events: `sshManager.on('statusChange', (data) => mainWindow.webContents.send('ssh:statusChange', data))`

**Modify `src/preload/index.ts`:**
- Add event listeners: `onLogEntry(callback)`, `onConnectionChange(callback)`
- Use `ipcRenderer.on()` for push events (complement to existing `ipcRenderer.invoke()` for request-response)

---

## Phase 2: Layout Architecture (Priority 3 — Skeleton)

### 2.1 Replace Design System with Single Workspace Layout

**New file: `src/renderer/src/layouts/WorkspaceLayout.tsx`**
- Uses existing `react-resizable-panels` components from `src/renderer/src/components/layout/ResizableLayout.tsx` (already wraps `Panel`, `PanelGroup`, `PanelResizeHandle`)
- Structure per spec §4.1:

```
<PanelGroup direction="horizontal">
  <Panel defaultSize={15} minSize={0} collapsible>  <!-- Sidebar 200px -->
    <NavigationSidebar />
  </Panel>
  <PanelResizeHandle />
  <Panel defaultSize={65} minSize={30}>  <!-- Primary workspace -->
    <PanelGroup direction="vertical">
      <Panel defaultSize={60}>  <!-- Main panels area -->
        <WorkspaceContent />  <!-- Renders active panels in sub-grid -->
      </Panel>
      <PanelResizeHandle />
      <Panel defaultSize={40} minSize={0} collapsible>  <!-- Bottom: terminal + logs -->
        <BottomPanel />
      </Panel>
    </PanelGroup>
  </Panel>
  <PanelResizeHandle />
  <Panel defaultSize={20} minSize={0} collapsible>  <!-- Inspector: power + status -->
    <InspectorPanel />
  </Panel>
</PanelGroup>
```

### 2.2 Navigation Sidebar

**New file: `src/renderer/src/components/navigation/NavigationSidebar.tsx`**
- Per spec §5.4: 200px, tree structure with Unicode box-drawing characters
- Sections: CONNECTIONS, MONITORING, CONFIGURATION, TERMINALS
- 20px row height, `--text-sm`, status dots, right-aligned counts
- Clicking item focuses corresponding panel in workspace
- `Ctrl+\` toggles sidebar

### 2.3 Replace Design Registry

**Modify `src/renderer/src/designs/index.ts`:**
- Export single `WorkspaceLayout` instead of 5 lazy designs
- Remove `DesignId` type (1-5), replace with `LayoutPresetId` string

**Delete:** `src/renderer/src/designs/design1/` through `design5/` directories

**Modify `src/renderer/src/store/appStore.ts` UISlice:**
- Replace `designId` with `activePresetId`
- Add `panelVisibility: Record<string, boolean>`
- Add `focusedPanelId: string | null`

---

## Phase 3: Panel Feature Expansion (Priority 2)

### 3.1 Terminal Panel — xterm.js Integration

**New file: `src/main/services/terminal-manager.service.ts`**
- Manages multiple terminal sessions via `ssh2` shell channels
- `createTerminal(serverId)` → `ssh.client.shell()` returns PTY stream
- Forwards stream data to renderer via `webContents.send('terminal:output', id, data)`
- `writeTerminal(id, data)` → `stream.write(data)`
- `resizeTerminal(id, cols, rows)` → `stream.setWindow(rows, cols)`

**New file: `src/main/ipc/terminal.ipc.ts`**
- Handlers: `terminal:create`, `terminal:write`, `terminal:resize`, `terminal:close`

**Modify `src/preload/index.ts`:**
- Add `terminal` namespace with `create`, `write`, `resize`, `close`
- Add `onTerminalOutput(callback)`, `onTerminalClosed(callback)` listeners

**Rewrite `src/renderer/src/components/panels/TerminalPanel.tsx`:**
- Initialize `@xterm/xterm` with spec theme (`--bg-void`, `--font-mono` 12px, green block cursor)
- `@xterm/addon-fit` for auto-resize, `@xterm/addon-web-links` for clickable URLs
- Multi-tab: SYDNEY and SOUTHEAST tabs, `+` button for new tabs
- Each tab → `window.api.terminal.create(serverId)` → xterm instance
- User input → `window.api.terminal.write(id, data)`
- Output events → `xterm.write(data)`
- Quick-command palette with pre-configured commands (htop, free -m, df -h, etc.)
- Connection lost state: "CONNECTION LOST — Press Enter to reconnect" in `--accent-red`

**Add `TerminalSlice` to `src/renderer/src/store/appStore.ts`:**
- `terminalTabs: { id, serverId, title }[]`, `activeTerminalId`, `addTab`, `removeTab`, `setActive`

### 3.2 SSH Config Editor — Monaco Integration

**New file: `src/renderer/src/components/editors/MonacoWrapper.tsx`**
- Monaco editor with custom dark theme matching spec colors
- SSH config language registration: highlight `Host`, `HostName`, `User`, `ServerAliveInterval`, etc.
- Theme: bg `#0a0a0a`, text `#e0e0e0`, keywords `--accent-cyan`, values `--text-primary`, comments `--text-tertiary`

**Modify `src/renderer/src/components/panels/SSHConfigEditor.tsx`:**
- Replace `<textarea>` with `<MonacoWrapper>`
- Implement diff view using Monaco's built-in diff editor (toggle on DIFF button)
- Add config history: call `window.api.config.listBackups()`, show dropdown of backups
- Click backup → load into diff view vs current

**Modify `electron.vite.config.ts`:**
- Add Monaco worker configuration for correct bundling

### 3.3 Power State Panel Expansion

**Modify `src/renderer/src/components/panels/PowerStatePanel.tsx`:**
- Add ASSERTIONS section: call `window.api.power.assertions()`, display as table
- Add RECENT EVENTS section (new IPC)
- Add NIC DETAIL section
- Add action buttons: "SET NETWORKOVERSLEEP=1", "CAFFEINATE" toggle

**Modify `src/main/ipc/power.ipc.ts`:**
- Add `power:setNetworkOverSleep` handler — runs `sudo pmset -a networkoversleep 1`
- Add `power:caffeinate` handler — spawns `caffeinate -dims` process
- Add `power:recentEvents` handler — parses `pmset -g log | tail -20`

**Modify `src/main/services/power.service.ts`:**
- Add `setNetworkOverSleep()`, `caffeinate()`, `getRecentEvents()` methods

### 3.4 System Telemetry Panel Expansion

**Modify `src/renderer/src/components/panels/SystemTelemetryPanel.tsx`:**
- Add CPU steal/iowait metrics
- Add memory breakdown: used/cached/buffers/available/swap
- Add disk I/O sparklines (data already in telemetry store: `diskRead`/`diskWrite`)
- Add process summary: top 5 by CPU, total count

**Modify `src/main/services/server.service.ts`:**
- Expand `getCpuInfo()` to parse steal% and iowait% from `/proc/stat`
- Expand `getMemoryInfo()` to include buffers/cached/swap from `free -b`
- Add `getProcessSummary()` — top processes by CPU/MEM

**Modify `src/renderer/src/types/index.ts`:**
- Expand `ServerStats` type with new fields (steal, iowait, swap, buffers, cached)

### 3.5 Log Stream Panel Expansion

**Modify `src/renderer/src/components/panels/LogStreamPanel.tsx`:**
- Add server filter: toggle buttons for SYDNEY | SOUTHEAST | ALL
- Add source filter: toggle buttons for SSH | TMUX | CLAUDE | AUTH | SYSTEM | ALL
- Add time range selector: "5m", "15m", "1h", "All" quick-select buttons
- Add log entry expansion: click row → expand inline to show full message + metadata
- Add auto-scroll toggle: "TAIL" button, green when active, amber when paused
- Add line numbers in gutter per spec §5.6 (`--text-ghost`)
- Add export button: save filtered logs to file
- Add entry count per level in filter bar: `DEBUG [42]` | `INFO [98]` etc.

### 3.6 Status Panel Expansion

**New file: `src/renderer/src/components/panels/StatusOverviewPanel.tsx`**
(Replace the "TELEMETRY GRID ACTIVE" placeholder)
- Connection health: per-server last keepalive, avg RTT sparkline, connection age
- Recent alerts: last 5 WARN/ERROR/FATAL from log store
- Tmux summary: total sessions, windows, attached vs detached
- Resource thresholds: CPU>80% amber, MEM>85% amber, Disk>90% red, Swap>0 amber
- App state: polling interval, last refresh timestamps

---

## Phase 4: Complete Architecture (Priority 3 — Remaining)

### 4.1 Command Palette — Wire All Actions

**Modify `src/renderer/src/components/system/CommandPalette.tsx`:**
- Currently has 30+ commands that `console.log` and close
- Wire each to actual IPC calls and store actions
- Add contextual commands based on focused panel
- Add recent commands section

### 4.2 Keyboard Shortcuts — Full Spec Coverage

**Modify `src/renderer/src/components/system/KeyboardManager.tsx`:**
- Currently handles: Ctrl+K, Ctrl+\, Ctrl+J, Escape, Ctrl+1-9
- Add all remaining from spec §7.1: Ctrl+Shift+P, Ctrl+W, Ctrl+Shift+E, /, Ctrl+Shift+L, ?
- Add Tab/Shift+Tab panel navigation (§7.2)
- Add arrow key navigation within panels

**New file: `src/renderer/src/components/system/ShortcutOverlay.tsx`**
- Full-screen overlay showing all keyboard shortcuts, triggered by `?`

### 4.3 Command Bar — Wire All Modes

**Modify `src/renderer/src/components/system/CommandBar.tsx`:**
- Currently `executeCommand()` only logs to console
- Wire `:` mode: `:quit`, `:reload`, `:config`, `:layout save <name>`, `:layout load <name>`
- Wire `/` mode: search within focused panel
- Wire `>` mode: execute shell command via `window.api.ssh.execute(activeServer, command)`
- Wire `@` mode: target panel e.g. `@log /error`
- Add command history (up/down arrows)

### 4.4 Layout Presets

**Modify `src/renderer/src/store/appStore.ts`:**
- Add `LayoutPreset` type: `{ id, name, panelSizes[], visiblePanels[], sidebarVisible }`
- Default presets: "Operations", "Monitoring", "Development", "Overview"
- Save/load via `window.api.settings.set('layouts', presets)`

---

## New Files Summary

| File | Purpose |
|------|---------|
| `src/renderer/src/hooks/useDataBootstrap.ts` | Real IPC data loading, replaces simulated data |
| `src/renderer/src/components/system/ToastContainer.tsx` | Toast notification display |
| `src/renderer/src/layouts/WorkspaceLayout.tsx` | Main resizable panel layout with sidebar |
| `src/renderer/src/components/navigation/NavigationSidebar.tsx` | Tree-based sidebar navigation |
| `src/renderer/src/components/panels/StatusOverviewPanel.tsx` | Connection health + alerts overview |
| `src/renderer/src/components/editors/MonacoWrapper.tsx` | Monaco editor wrapper for SSH config |
| `src/renderer/src/components/system/ShortcutOverlay.tsx` | Keyboard shortcut reference overlay |
| `src/main/services/terminal-manager.service.ts` | In-app terminal session manager |
| `src/main/ipc/terminal.ipc.ts` | Terminal IPC handlers |

## Key Files to Modify

| File | Changes |
|------|---------|
| `src/renderer/src/App.tsx` | Remove simulated data, add ToastContainer, use WorkspaceLayout |
| `src/renderer/src/store/appStore.ts` | Add Toast, Operation, Terminal slices; update UISlice for presets |
| `src/renderer/src/types/index.ts` | Add IpcResult, ElectronAPI, LayoutPreset types; expand ServerStats |
| `src/preload/index.ts` | Add terminal namespace, push event listeners |
| `src/main/index.ts` | Register terminal handlers, wire push events |
| `src/renderer/src/components/panels/SSHConnectionPanel.tsx` | Wire buttons with await + store update + toasts + confirmation |
| `src/renderer/src/components/panels/TmuxSessionPanel.tsx` | Wire buttons, add input/confirmation dialogs |
| `src/renderer/src/components/panels/ClaudeProcessPanel.tsx` | Wire buttons, add confirmation dialogs |
| `src/renderer/src/components/panels/SSHConfigEditor.tsx` | Fix API types, swap textarea for Monaco |
| `src/renderer/src/components/panels/TerminalPanel.tsx` | Complete rewrite with xterm.js |
| `src/renderer/src/components/panels/PowerStatePanel.tsx` | Add assertions, events, action buttons |
| `src/renderer/src/components/panels/SystemTelemetryPanel.tsx` | Add extended metrics sections |
| `src/renderer/src/components/panels/LogStreamPanel.tsx` | Add filters, line numbers, export, expansion |
| `src/renderer/src/components/system/CommandPalette.tsx` | Wire all commands to real IPC |
| `src/renderer/src/components/system/KeyboardManager.tsx` | Add all spec shortcuts |
| `src/renderer/src/components/system/CommandBar.tsx` | Wire all mode prefixes to real actions |
| `src/renderer/src/designs/index.ts` | Replace 5-design registry with single WorkspaceLayout |
| `src/main/ipc/power.ipc.ts` | Add setNetworkOverSleep, caffeinate, recentEvents handlers |
| `src/main/services/power.service.ts` | Add new power management methods |
| `src/main/services/server.service.ts` | Expand CPU/memory/network stat collection |
| `electron.vite.config.ts` | Add Monaco worker configuration |

## Files to Delete

- `src/renderer/src/designs/design1/TelemetryGrid.tsx`
- `src/renderer/src/designs/design2/TaskPipeline.tsx`
- `src/renderer/src/designs/design3/Multiplexer.tsx`
- `src/renderer/src/designs/design4/HierarchicalTree.tsx`
- `src/renderer/src/designs/design5/OperatorConsole.tsx`

## Libraries Already Installed (No New Dependencies Needed)

- `react-resizable-panels` — resizable layout (used by existing ResizableLayout.tsx)
- `@xterm/xterm` — terminal emulation
- `monaco-editor` — code editing
- `cmdk` — command palette
- `@tanstack/react-table` — data tables
- `recharts` — charts
- `ssh2` — SSH connections
- `electron-store` — persistence
- `zustand` — state management

Potential new addon dependencies to install:
- `@xterm/addon-fit` — terminal auto-resize
- `@xterm/addon-web-links` — clickable URLs in terminal

## Verification Plan

1. **P1 verification**: Click each of the 8 buttons and verify:
   - Button shows loading state text (not spinner)
   - IPC call executes (check main process logs)
   - Store updates reflect in UI
   - Toast notification appears on success/error
   - Destructive actions show confirmation dialog first

2. **P3 layout verification**:
   - Sidebar shows and hides with Ctrl+\
   - Panels resize via drag handles
   - All panels render correctly in the new layout
   - Keyboard shortcuts work (Ctrl+K, Ctrl+1-9, ?, etc.)

3. **P2 feature verification**:
   - Terminal: type commands, see output, multi-tab works
   - SSH Config: Monaco editor loads, diff view works, save creates backup
   - Power State: assertions display, action buttons execute
   - Telemetry: expanded metrics render, sparklines update
   - Log Stream: filters work, line numbers show, export saves file
   - Status: connection health and alerts display

4. **Design compliance**: Run through the full checklist in spec §11 — 0px border-radius, monospace only, no font >16px, no shadows, no gradients, no spinners, 50ms linear transitions.

5. **Build**: `npm run build` succeeds. `npm run dev` starts cleanly.
