# SSH Session Control — UI Rewrite v5 Implementation Plan

## Context

The SSH Session Control Electron app has a complete backend (48 IPC handlers all working) and 9 rendered panels, but **every button produces zero response** when clicked. The root cause is threefold:

1. **Fire-and-forget IPC calls** — All click handlers call `window.api.*` without `await`, ignore the return value, and never update the Zustand store
2. **Simulated data continuously overwrites state** — A 5-second `setInterval` in `simulatedData.ts` overwrites connection statuses, latencies, sessions, and processes with fake data
3. **Missing UI interaction patterns** — No confirmation dialogs for destructive actions, no loading states, no toast notifications, no data refresh animations

Beyond fixing buttons (P1), the brief requires expanding panel data (P2) and transforming the layout architecture (P3).

---

## Implementation Order

| Phase | Scope | Estimated Changes |
|-------|-------|-------------------|
| **0** | Toast system + tame simulated data | 3 files new/modified |
| **1** | Fix all 8 broken button handlers (P1) | 4 panel files |
| **2** | LogStreamPanel enhancements | 1 panel + store |
| **3** | PowerStatePanel expansion | 1 panel + backend service/IPC |
| **4** | SystemTelemetry expansion | 1 panel + backend service/IPC |
| **5** | StatusPanel (new dashboard) | 1 new panel file |
| **6** | Architecture: sidebar + resizable layout + presets (P3) | Layout rewrite + new sidebar |
| **7** | Terminal xterm.js integration | New PTY service + panel rewrite |
| **8** | SSHConfigEditor Monaco integration | Panel rewrite + syntax def |
| **9** | Full keyboard system + command bar modes | KeyboardManager + CommandBar |

---

## Phase 0: Foundation — Toast System + Tame Simulated Data

### New: `src/renderer/src/components/common/Toast.tsx`
- ToastContainer: renders toast items in bottom-right, stacked
- Each toast: `--bg-surface`, left 2px border in accent color (green=success, red=error, amber=warning, blue=info)
- Auto-dismiss after 4s, dismiss on click
- Text: `--text-sm` monospace, error codes UPPERCASE

### Modify: `src/renderer/src/store/appStore.ts`
- Add `ToastsSlice`: `toasts: Toast[]`, `addToast()`, `removeToast()`
- Toast type: `{ id, variant, title, message?, duration? }`

### Modify: `src/renderer/src/App.tsx`
- Render `<ToastContainer />` at root level

### Modify: `src/renderer/src/lib/simulatedData.ts`
- **Remove** from initial hydration: connection status seeding (lines 570-586), session seeding (589-591), process seeding (593-596) — let these start empty/disconnected so button actions have visible effect
- **Remove** from 5s interval: latency overwrites (`setLat`) and stats overwrites (`setStats`)
- **Keep**: telemetry point streaming, log entry streaming, power state, server stats initial seeding (for sparklines)

---

## Phase 1: Fix All 8 Broken Button Handlers (P1)

All fixes follow the same pattern: make handler `async`, `await` the IPC call, unpack the `{ success, ... }` response envelope, update the Zustand store, show toast on success/error, add confirmation dialogs for destructive actions.

### 1.1 SSHConnectionPanel.tsx — CONNECT ALL, DISCONNECT ALL
- `handleConnectAll`: async, set all statuses to `'connecting'`, await `ssh.connectAll()`, set to `'connected'` or `'error'`, toast
- `handleDisconnectAll`: show confirmation Modal ("DISCONNECT ALL SSH CONNECTIONS?"), on confirm: async, await `ssh.disconnectAll()`, set all to `'disconnected'`, toast
- Add `loading` state for button loading text

### 1.2 TmuxSessionPanel.tsx — NEW SESSION, KILL SESSION
- `handleNewSession`: show Modal with server Select dropdown + session name Input, on submit: await `sessions.create(serverId, name)`, refresh list via `sessions.list(serverId)`, update store
- `handleKillSession`: require selection (already has `disabled={!selectedSession}`), show confirmation Modal ("KILL SESSION 'main' ON SYDNEY?"), on confirm: await `sessions.kill()`, refresh list, clear selection
- Row selection already works (line 43-48)

### 1.3 ClaudeProcessPanel.tsx — REFRESH, KILL SELECTED
- `handleRefresh`: async, set loading, `Promise.allSettled` on `processes.list(serverId)` per server, unpack response, `setProcesses(serverId, response.processes)`, toast
- `handleKillSelected`: show confirmation Modal ("KILL PROCESS PID 41356 ON SYDNEY?"), on confirm: await `processes.kill(serverId, pid)`, refresh process list, clear selection
- Row selection already works (line 253-254)

### 1.4 SSHConfigEditor.tsx — SAVE, DIFF
- Fix `config.read()` response unpacking: currently treats response as string, but IPC returns `{ success, content, exists }` — unpack `response.content`
- `handleSave`: show Modal with DiffViewer preview (reuse existing `DiffViewer.tsx` component, `oldText=savedContent`, `newText=content`), on confirm: await `config.write(content)`, update savedContent baseline, toast
- `handleDiff`: await `config.diff()`, unpack `response.diff` (DiffLine[] array), render via DiffViewer or structured view, toggle diff display on/off

### Files modified in Phase 1:
- `src/renderer/src/components/panels/SSHConnectionPanel.tsx`
- `src/renderer/src/components/panels/TmuxSessionPanel.tsx`
- `src/renderer/src/components/panels/ClaudeProcessPanel.tsx`
- `src/renderer/src/components/panels/SSHConfigEditor.tsx`
- `src/renderer/src/components/common/Modal.tsx` (ensure it matches spec: `rgba(0,0,0,0.8)` overlay, `--bg-surface`, max 500px, no rounded corners)

---

## Phase 2: LogStreamPanel Enhancements (P2-A)

### Modify: `src/renderer/src/components/panels/LogStreamPanel.tsx`
- **Server filter**: toggle buttons for SYDNEY | SOUTHEAST | ALL
- **Source filter**: toggle buttons for SSH | TMUX | CLAUDE | AUTH | ALL
- **Time range filter**: quick-select buttons (5m, 15m, 1h, All)
- **Regex search**: toggle button to compile search string as RegExp
- **Click-to-expand**: expanded log entries show full message + metadata below the row
- **TAIL/PAUSED indicator**: badge showing auto-scroll state (green TAIL / amber PAUSED)
- **Line numbers**: left gutter column in `--text-ghost`
- **Export**: serialize filtered entries to `.log` file via Blob + download
- **Level counts in filter bar**: `DEBUG [42]` | `INFO [98]` | `WARN [12]` etc.

### Modify: `src/renderer/src/store/appStore.ts`
- Extend `logFilter` with `servers: ServerId[]`, `sources: string[]`, `timeRange`, `regexEnabled`

---

## Phase 3: PowerStatePanel Expansion (P2-B)

### Modify: `src/renderer/src/components/panels/PowerStatePanel.tsx`
- Add collapsible "SLEEP ASSERTIONS" section (process name, PID, type, age)
- Add collapsible "RECENT POWER EVENTS" section (from `pmset -g log | tail -30`)
- Add collapsible "NIC DETAILS" section (ifconfig + networksetup output)
- Add action buttons: SET NETWORKOVERSLEEP=1, TOGGLE DISPLAYSLEEP, CAFFEINATE, REFRESH

### Modify: `src/main/services/power.service.ts`
- Add: `getRecentPowerEvents()`, `getNicDetails()`, `setNetworkOverSleep()`, `toggleDisplaySleep()`, `caffeinate()`

### Modify: `src/main/ipc/power.ipc.ts`
- Add handlers: `power:events`, `power:nicDetails`, `power:setNetworkOverSleep`, `power:toggleDisplaySleep`, `power:caffeinate`

### Modify: `src/preload/index.ts`
- Extend `power` section with new methods

### Modify: `src/renderer/src/store/appStore.ts`
- Extend `PowerSlice` with `powerAssertions`, `powerEvents`, `nicDetails`

---

## Phase 4: SystemTelemetry Expansion (P2-C)

### Modify: `src/renderer/src/components/panels/SystemTelemetryPanel.tsx`
- Add system info header per server: hostname, kernel, uptime
- Expand CPU section: steal%, iowait%, context switches/s, interrupts/s
- Expand memory section: total/used/free/available breakdown + swap
- Add disk section: usage per mount from `df -h`, I/O sparklines
- Add network section: active connections, listening ports
- Add process summary: top 5 by CPU/memory, total count, zombie count
- Use vertically stacked collapsible sections to avoid overcrowding

### Modify: `src/main/services/server.service.ts`
- Add: `getKernelVersion()`, `getSwapInfo()`, `getDiskMounts()`, `getNetworkSummary()`, `getProcessSummary()`, `getCpuExtended()`
- Extend `getAllStats()` to include new data

### Modify: `src/renderer/src/types/index.ts`
- Add interfaces: `DiskMount`, `NetworkSummary`, `ProcessSummary`
- Extend `ServerStats` with new fields

### Modify: `src/renderer/src/lib/simulatedData.ts`
- Extend `generateServerStats()` with new fields

---

## Phase 5: StatusPanel Dashboard (P2-D)

### New: `src/renderer/src/components/panels/StatusPanel.tsx`
- **Connection health**: per-server status dot, hostname, latency, uptime (from `connections` store)
- **Recent alerts**: last 5 WARN/ERROR/FATAL log entries (filter from `logEntries` store)
- **Tmux summary**: per-server session count, window count, attached indicator
- **Resource thresholds**: amber/red indicators for CPU > 80%, Memory > 85%, Disk > 90%
- **App state**: version, active design, telemetry interval, refresh timestamps

### Modify: `src/renderer/src/designs/design1/TelemetryGrid.tsx`
- Replace inline Status placeholder with `<StatusPanel />`

---

## Phase 6: Architecture — Sidebar + Resizable Layout + Presets (P3)

### New: `src/renderer/src/components/layout/NavigationSidebar.tsx`
- 200px width, collapsible to 0px via `Ctrl+\`
- Tree structure with Unicode box-drawing characters (`├─`, `└─`, `▼`, `▶`)
- 4 sections: CONNECTIONS (servers + status), MONITORING (telemetry, power, logs), CONFIGURATION (SSH config), TERMINALS (tabs)
- 20px row height, `--text-sm` monospace, status dots (`●` `○`), right-aligned metadata in `--text-tertiary`
- Click item to focus corresponding panel

### Major rewrite: `src/renderer/src/designs/design1/TelemetryGrid.tsx`
- Replace CSS Grid with nested `react-resizable-panels` (already installed, `ResizableLayout`/`LayoutPanel`/`LayoutHandle` components already built but unused)
- Structure: Sidebar | Primary workspace (resizable sub-panels) | Inspector (right, collapsible)
- Bottom: Terminal panel (collapsible via `Ctrl+J`)
- All panels wrapped in `PanelShell` with mode buttons

### Modify: `src/renderer/src/components/layout/PanelShell.tsx`
- Add panel mode buttons: `[_]` maximize, `[^]` detach, `[-]` collapse
- Maximized mode: portal content to fill workspace via full-viewport overlay
- Detached mode: IPC to create new `BrowserWindow` (via `window:createPanelWindow`)

### New: `src/renderer/src/lib/layoutPresets.ts`
- Define 4 presets: MONITORING, DEBUGGING, CONFIG, OVERVIEW
- Each preset: `Record<panelId, { size, collapsed }>` serializable config
- Save/load via `electron-store` through existing settings IPC

### Modify: `src/renderer/src/store/appStore.ts`
- Add: `panelModes: Record<string, PanelMode>`, `maximizedPanelId`, `activePreset`, `layoutSizes`

### Modify: `src/main/ipc/window.ipc.ts`
- Add `window:createPanelWindow` and `window:closePanelWindow` handlers

---

## Phase 7: Terminal xterm.js Integration (P2-E)

### New: `src/main/services/pty-proxy.service.ts`
- `PtyProxy` class managing terminal sessions via ssh2 `client.shell()`
- `createSession(sessionId, serverId)`: opens shell channel, returns sessionId
- `writeToSession(sessionId, data)`: writes to shell
- `resizeSession(sessionId, cols, rows)`: `channel.setWindow()`
- `destroySession(sessionId)`: closes channel
- Emits data events forwarded to renderer

### New: `src/main/ipc/terminal.ipc.ts`
- `terminal:create` (invoke): create PTY session
- `terminal:write` (send): keystrokes to shell (unidirectional, no response)
- `terminal:resize` (invoke): resize PTY
- `terminal:destroy` (invoke): close session
- `terminal:data` (main->renderer send): shell output forwarded to xterm

### Major rewrite: `src/renderer/src/components/panels/TerminalPanel.tsx`
- Replace placeholder with full xterm.js:
  - Import `Terminal` from `@xterm/xterm`, `FitAddon`, `WebLinksAddon`
  - Theme: `#000000` bg, `#e0e0e0` fg, `#00ff41` cursor (block, blinking), JetBrains Mono 12px
  - 10,000 line scrollback
- Multi-tab: array of `{ sessionId, serverId, label }`, `+` button for new tabs
- Wire: `terminal.onData` -> `window.api.terminal.write(sessionId, data)`
- Wire: `window.api.terminal.onData` -> `terminal.write(data)` for matching sessionId
- FitAddon + ResizeObserver for container resize
- Quick-command palette dropdown with predefined commands (htop, ps, tmux ls, etc.)
- Connection lost state: "CONNECTION LOST — Press Enter to reconnect" in `--accent-red`

### Modify: `src/preload/index.ts`
- Add `terminal` section: `create`, `write`, `resize`, `destroy`, `onData`, `removeOnData`

### Modify: `src/renderer/src/styles/globals.css`
- Import `@xterm/xterm/css/xterm.css`

### Modify: `src/main/index.ts`
- Register terminal IPC handlers

---

## Phase 8: SSHConfigEditor Monaco Integration (P2-F)

### New: `src/renderer/src/lib/sshConfigLanguage.ts`
- Monaco Monarch language definition for SSH config
- Tokenize: directives (`Host`, `HostName`, `User`, etc.) in `--accent-cyan`, values in `--text-primary`, comments (#) in `--text-tertiary`

### Major rewrite: `src/renderer/src/components/panels/SSHConfigEditor.tsx`
- Replace `<textarea>` with Monaco Editor instance
- Dark theme matching spec colors
- Diff toggle: switch to `monaco.editor.createDiffEditor` (side-by-side)
- Config backup history: fetch via `config.listBackups()`, render as selectable list, click to load into diff
- Validation button: call `config:validate` IPC before save

### Modify: `src/main/ipc/config-editor.ipc.ts`
- Add `config:validate`: write to temp file, run `ssh -G -F <tempfile> localhost`, return success/error
- Add `config:readBackup`: read specific backup file content

### Modify: `src/preload/index.ts`
- Add `config.validate()` and `config.readBackup()`

### Modify: `electron.vite.config.ts`
- Configure Monaco worker bundling (may need `vite-plugin-monaco-editor`)

---

## Phase 9: Full Keyboard System (P3 continued)

### Modify: `src/renderer/src/components/system/KeyboardManager.tsx`
Add all spec §7.1 shortcuts:
- `Ctrl+K`: command palette (exists)
- `Ctrl+\`: toggle sidebar (exists)
- `Ctrl+J`: toggle bottom panel (exists)
- `Ctrl+Shift+P`: focus process manager
- `Ctrl+1-9`: focus panel by number (exists)
- `Ctrl+W`: close/collapse current panel
- `Ctrl+Shift+E`: focus navigation tree
- `/`: focus search/filter in active panel
- `Esc`: close overlay / exit mode / restore maximized
- `Ctrl+Shift+L`: toggle log panel
- `?`: show keyboard shortcut overlay
- `Tab`/`Shift+Tab`: move focus between panels
- Arrow keys: navigate within panel
- `Ctrl+Shift+Arrow`: resize focused panel

### Modify: `src/renderer/src/components/system/CommandBar.tsx`
- Implement mode prefixes: `:` (system commands), `/` (search), `>` (shell command), `@` (target panel)
- System commands: `:quit`, `:reload`, `:config`, `:layout save <name>`, `:layout load <name>`

### New: `src/renderer/src/components/system/KeyboardOverlay.tsx`
- Full-screen overlay listing all hotkeys, triggered by `?`, dismiss with `Esc`

---

## Design Compliance Notes

All implementations must adhere to `ELECTRON-UI-SPEC.md`:
- **Zero border-radius everywhere** — audit all new components
- **All text monospace** — JetBrains Mono / Fira Code / SF Mono
- **No font size > 16px** — labels at 10-11px UPPERCASE, data at 12px
- **No animations > 100ms** — use `linear` or `step-end`
- **No spinners/skeletons** — text-based loading (`CONNECTING...`, `[PROCESSING...]`)
- **No gradients, no shadows, no glow** — depth via border brightness only
- **Panel internal padding: 8px** — no gaps > 12px
- **24px max row height** in tables
- **`tabular-nums`** on all numerical data
- **Data refresh pulse**: flash `--accent-dim-blue` 200ms on update

---

## Verification Plan

1. **Build**: `npm run build` — must compile without errors
2. **Launch**: `npm run dev` — app starts, all panels render
3. **P1 buttons**: Click each button, verify IPC call executes, store updates, UI reflects change, toast appears
4. **Confirmation dialogs**: Verify DISCONNECT ALL, KILL SESSION, KILL SELECTED, SAVE all show confirmation before executing
5. **Error handling**: Disconnect SSH, click buttons, verify error toasts appear
6. **Log stream**: Verify filters work (level, server, source, time range), expand entries, export works
7. **Terminal**: Verify xterm.js renders, SSH connection establishes, can type commands, output appears
8. **Layout**: Resize panels via drag handles, collapse/maximize panels, toggle sidebar, switch presets
9. **Keyboard**: Test all hotkeys from spec §7.1
10. **Visual audit**: Zero rounded corners, all monospace, no font > 16px, correct accent color usage
