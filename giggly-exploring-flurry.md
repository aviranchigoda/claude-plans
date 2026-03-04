# SSH Session Control — UI Rewrite Implementation Plan

## Context

The SSH Session Control Electron app is a mission-control dashboard for managing SSH connections, tmux sessions, and Claude Code processes on two remote Linode servers. The app has a solid foundation (9 IPC handler modules, 8 backend services, 9 panel components, Zustand store, Tailwind CSS) but currently runs entirely on **simulated data**. All buttons call IPC fire-and-forget without awaiting results or updating the store. The `useSimulatedData()` hook overwrites the store every 5 seconds, masking any real operation results.

The goal is to: (1) make all IPC operations functional with proper feedback, (2) expand every panel's capabilities, and (3) transform the fixed grid layout into a resizable, keyboard-first panel system — all conforming to `ELECTRON-UI-SPEC.md`.

---

## Phase 1 — Foundation Components

These must be built first as all subsequent phases depend on them.

### 1.1 Toast Notification System
**Create** `src/renderer/src/components/system/ToastContainer.tsx` + `src/renderer/src/store/toastStore.ts`

- Separate Zustand store: `{ toasts: Toast[], addToast, removeToast }`
- Position: bottom-right, stacked, max 3 visible
- Style: 24px height, monospace, 0px border-radius, left 2px border in accent color
- Auto-dismiss: 3s success/info, 5s error/warning
- Animation: opacity 100ms linear only

**Modify** `src/renderer/src/App.tsx` — add `<ToastContainer />` to system overlays

### 1.2 Confirmation Dialog
**Create** `src/renderer/src/components/common/ConfirmDialog.tsx`

- Wraps existing `Modal` component with standardized confirm/cancel footer
- Props: `isOpen, onConfirm, onCancel, title, message, confirmLabel, confirmVariant ('primary'|'destructive'), loading`
- Spec: dark overlay `rgba(0,0,0,0.8)`, `--bg-surface` dialog, max 500px, 0px radius

**Modify** `src/renderer/src/components/common/index.ts` — export ConfirmDialog

### 1.3 Data Source Toggle
**Create** `src/renderer/src/hooks/useDataSource.ts`

- New hook replacing `useSimulatedData()` in App.tsx
- Reads `dataMode: 'simulated' | 'live'` from UISlice in store
- In `simulated` mode: delegates to existing `useSimulatedData()` logic unchanged
- In `live` mode: polls real IPC endpoints on interval, updates store with real data
- Default: `simulated` (safe for dev/testing without live servers)

**Modify** `src/renderer/src/store/appStore.ts` — add `dataMode` to UISlice
**Modify** `src/renderer/src/App.tsx` — replace `useSimulatedData()` with `useDataSource()`

### 1.4 Shared Action Functions
**Create** `src/renderer/src/actions/` directory with:
- `sshActions.ts` — `connectAll()`, `disconnectAll()`, `connectServer(id)`, `disconnectServer(id)`
- `sessionActions.ts` — `createSession()`, `killSession()`, `refreshSessions()`
- `processActions.ts` — `refreshProcesses()`, `killProcess()`

Each function: awaits IPC, updates store, shows toast, returns success/error. This avoids duplicating async IPC logic across panel components and the command palette.

---

## Phase 2 — Fix All 8 Broken Buttons (P1)

Every button fix follows the same pattern: add loading state, await IPC, update store, show toast. Destructive actions get confirmation dialogs.

### 2.1 SSH CONNECTIONS — CONNECT ALL
**Modify** `src/renderer/src/components/panels/SSHConnectionPanel.tsx`
- `handleConnectAll`: async, set loading, call `sshActions.connectAll()`, update per-server connection status in store
- Pass `loading={connecting}` to Button (existing `loading` prop works)

### 2.2 SSH CONNECTIONS — DISCONNECT ALL
**Modify** `src/renderer/src/components/panels/SSHConnectionPanel.tsx`
- Add `ConfirmDialog`: "DISCONNECT ALL SSH CONNECTIONS? Active tmux sessions will persist."
- On confirm: call `sshActions.disconnectAll()`, set all statuses to 'disconnected'

### 2.3 TMUX SESSIONS — NEW SESSION
**Modify** `src/renderer/src/components/panels/TmuxSessionPanel.tsx`
- Replace auto-generated name with a form dialog (Modal + Input + Select)
- Server selector: dropdown of connected servers
- Session name: text input with validation (non-empty, no duplicates)
- On submit: `sessionActions.createSession(serverId, name)`, refresh session list

### 2.4 TMUX SESSIONS — KILL SESSION
**Modify** `src/renderer/src/components/panels/TmuxSessionPanel.tsx`
- Require selection (`selectedSession` already in store)
- No selection → toast "NO SESSION SELECTED"
- With selection → ConfirmDialog: "KILL SESSION '{name}' ON {server}?"
- On confirm: `sessionActions.killSession()`, refresh list, clear selection

### 2.5 CLAUDE PROCESSES — REFRESH
**Modify** `src/renderer/src/components/panels/ClaudeProcessPanel.tsx`
- Make async, set `processesLoading` per server, await `processActions.refreshProcesses()`
- Button text becomes "REFRESHING..." via existing loading prop
- Flash updated cells with `--accent-dim-blue` for 200ms on data change

### 2.6 CLAUDE PROCESSES — KILL SELECTED
**Modify** `src/renderer/src/components/panels/ClaudeProcessPanel.tsx`
- Require row selection (local `selectedKey` state already exists)
- No selection → toast "NO PROCESS SELECTED"
- With selection → ConfirmDialog: "KILL PID {pid} ON {server}? Signal: SIGTERM"
- On confirm: `processActions.killProcess()`, refresh list, clear selection

### 2.7 SSH CONFIG — SAVE
**Modify** `src/renderer/src/components/panels/SSHConfigEditor.tsx`
- Before saving: show Modal with DiffViewer comparing editor content vs saved content
- "A backup will be created at config.backup.{timestamp}"
- On confirm: await `config:write`, toast success, update saved baseline

### 2.8 SSH CONFIG — DIFF
**Modify** `src/renderer/src/components/panels/SSHConfigEditor.tsx`
- Fix structured diff handling: `config:diff` returns `{ diff: DiffLine[], backupFile }`, not a string
- Render using existing `DiffViewer` component with proper green/red line coloring
- Toggle view on button click

---

## Phase 3 — Layout Transformation (P3)

### 3.1 Resizable Panel Layout
**Rewrite** `src/renderer/src/designs/design1/TelemetryGrid.tsx`

Replace fixed CSS Grid with nested `react-resizable-panels` using existing `ResizableLayout`, `LayoutPanel`, `LayoutHandle` wrapper components.

Structure:
```
Horizontal: [Sidebar 200px | Main Area flex]
  Main Area Vertical: [Top | Middle | Bottom]
    Top Horizontal: [SSH | Tmux | Claude | Power]
    Middle Horizontal: [Telemetry span2 | Logs span2]
    Bottom Horizontal: [Config | Terminal span2 | Status]
```

All panels get 1px drag handles per spec: subtle default, bright on hover, blue on drag.

### 3.2 Navigation Sidebar
**Create** `src/renderer/src/components/system/Sidebar.tsx`

- 200px width, collapsible to 0px via Ctrl+\
- Tree structure with box-drawing characters (├─ └─ ▼ ▶)
- Groups: CONNECTIONS, MONITORING, CONFIGURATION, TERMINALS
- Per-item: 20px height, status dots (● green, ◐ amber, ○ gray), right-aligned metadata
- Click item → focus corresponding panel
- Store already has `sidebarVisible` / `toggleSidebar`

### 3.3 Enhanced Command Palette
**Modify** `src/renderer/src/components/system/CommandPalette.tsx`

- Wire all commands to real actions via shared action functions from Phase 1.4
- Add all panel focus commands, layout commands, data mode toggle
- Group: SSH, TMUX, PROCESSES, TERMINAL, CONFIG, LAYOUT, SYSTEM

### 3.4 Keyboard Shortcuts
**Modify** `src/renderer/src/components/system/KeyboardManager.tsx`

Add all missing shortcuts from ELECTRON-UI-SPEC.md §7.1:
- `Ctrl+K` command palette (already works)
- `Ctrl+\` sidebar toggle (already works)
- `Ctrl+J` bottom panel toggle (already works)
- `Ctrl+1-9` focus panel (already works)
- `Ctrl+Shift+P` focus processes, `Ctrl+Shift+L` toggle logs
- `Ctrl+W` close/collapse panel, `Ctrl+Shift+E` focus nav tree
- `/` focus search, `?` show shortcut overlay, `Esc` close overlay
- `Tab`/`Shift+Tab` panel cycling, arrows within panel

### 3.5 CommandBar Enhancement
**Modify** `src/renderer/src/components/system/CommandBar.tsx`

Wire the 4 prefix modes to real operations:
- `:` — system commands (`:connect-all`, `:disconnect-all`, `:quit`, `:reload`, `:layout save/load`)
- `/` — search within focused panel (already partially works)
- `>` — execute shell command on selected server via `ssh:execute`
- `@` — target panel (`@log /error`, `@terminal`)

---

## Phase 4 — Terminal Integration (P2 Critical)

### 4.1 Terminal PTY IPC Layer
**Create** `src/main/ipc/terminal.ipc.ts`

New IPC channels for interactive shell management:
- `terminal:create(serverId)` → opens `ssh2.client.shell()`, returns `terminalId`
- `terminal:write(terminalId, data)` → pipes data to shell stdin
- `terminal:resize(terminalId, cols, rows)` → `channel.setWindow()`
- `terminal:destroy(terminalId)` → closes channel

Main→Renderer push events via `webContents.send`:
- `terminal:data(terminalId, data)` — stdout from PTY
- `terminal:exit(terminalId, code)` — shell closed

**Modify** `src/main/index.ts` — register terminal handlers
**Modify** `src/preload/index.ts` — add `terminal` namespace with `onData`/`onExit` listeners

### 4.2 xterm.js Terminal Panel
**Rewrite** `src/renderer/src/components/panels/TerminalPanel.tsx`

- Mount `Terminal` from `@xterm/xterm` with `FitAddon` and `WebLinksAddon`
- Theme: `--bg-void` bg, `--font-mono` at 12px, green block cursor 530ms blink, 10k scrollback
- Per-tab: independent SSH shell session, auto-create on tab activation
- Tab bar: SYDNEY / SOUTHEAST tabs + "+" button for additional tabs
- On disconnect: show "CONNECTION LOST — Press Enter to reconnect" in red
- Wire: `terminal.onData → terminal:write`, `terminal:data → terminal.write`
- Resize: `fitAddon.fit()` on mount + ResizeObserver, send `terminal:resize`

**Modify** `src/renderer/src/store/appStore.ts` — add TerminalSlice for tab management

### 4.3 Quick Command Buttons
**Modify** `src/renderer/src/components/panels/TerminalPanel.tsx`

Row of quick-command buttons above terminal:
- System: `htop`, `free -m`, `df -h`, `uptime`
- tmux: `tmux ls`, `tmux list-windows -t main`
- Claude: `ps aux | grep claude`
- Click → inserts command text + newline into active terminal

---

## Phase 5 — Panel Feature Expansion (P2 Remainder)

### 5.1 System Telemetry Expansion
**Modify** `src/renderer/src/components/panels/SystemTelemetryPanel.tsx`

Add per-server sections for:
- CPU: steal%, iowait%, context switches (extend `ServerTelemetry` type)
- Memory: total/used/free/available/swap breakdown
- Disk: usage bar per mount, I/O read/write rates
- Network: connections count, packet stats, listening ports count
- Process summary: total, zombie count (red if >0)
- System header: hostname, kernel, uptime

**Modify** types, store, simulatedData, server.ipc, server.service for new fields

### 5.2 Log Stream Enhancement
**Modify** `src/renderer/src/components/panels/LogStreamPanel.tsx`

- Server filter dropdown (SYDNEY / SOUTHEAST / ALL)
- Source filter toggles (SSH / TMUX / CLAUDE / AUTH / ALL)
- Level badge counts: `DEBUG [42]` | `INFO [98]` etc.
- Click row to expand: full message, timestamp with ms, copy button
- Tail mode indicator: green "TAIL ●" or amber "PAUSED ○"
- Line numbers in gutter
- Export button: save filtered logs to file

### 5.3 Monaco Editor for SSH Config
**Modify** `src/renderer/src/components/panels/SSHConfigEditor.tsx`

- Replace textarea with Monaco Editor instance
- Custom language: highlight Host/HostName/User/Port/IdentityFile etc.
- Dark theme matching app CSS variables
- Config history: dropdown of backup files from `config:listBackups`
- Inline validation for unknown directives

**Create** `src/renderer/src/lib/sshConfigLanguage.ts` — Monaco language definition

### 5.4 Power State Expansion
**Modify** `src/renderer/src/components/panels/PowerStatePanel.tsx`

- Sleep assertions detail from `power:assertions` (already in IPC)
- NIC detail: interface name, SSID, signal strength
- Action buttons: CAFFEINATE toggle, REFRESH
- Power events log (recent sleep/wake events)

**Modify** `src/main/ipc/power.ipc.ts` + `src/main/services/power.service.ts` — add caffeinate/events

### 5.5 Status Dashboard
**Create** `src/renderer/src/components/panels/StatusDashboardPanel.tsx`

Replace "TELEMETRY GRID ACTIVE" placeholder with:
- Connection health: per-server last keepalive, avg RTT, uptime
- Recent alerts: last 5 WARN/ERROR/FATAL from log stream
- tmux summary: total sessions/windows/panes, attached vs detached
- Resource alerts: any metric exceeding threshold
- App state: polling status, last refresh timestamps

---

## Dependency Graph

```
Phase 1.1 (Toast) ──┐
Phase 1.2 (Confirm) ┤
Phase 1.3 (DataSrc) ┼── Phase 2.* (all 8 buttons) ── Phase 3.3 (Palette actions)
Phase 1.4 (Actions) ┘

Phase 3.1 (Resize) ─── Phase 3.2 (Sidebar)
Phase 3.4 (Keys) ───── independent
Phase 3.5 (CmdBar) ─── independent

Phase 4.1 (PTY IPC) ── Phase 4.2 (Terminal) ── Phase 4.3 (Quick cmds)

Phase 5.* ───────────── all independent, all depend on Phase 1+2 patterns
```

## Verification Plan

After each phase:
1. `npm run build` — verify TypeScript compilation
2. `npm run dev` — launch app, verify no runtime errors
3. Manual testing per phase:
   - **Phase 1**: Toggle to live mode, verify toast appears, verify confirm dialog renders
   - **Phase 2**: Click each button, verify loading state → result → toast feedback
   - **Phase 3**: Drag panel handles to resize, toggle sidebar, test Ctrl+K palette, test all keyboard shortcuts
   - **Phase 4**: Open terminal tab, type commands, verify output renders, test tab switching
   - **Phase 5**: Verify expanded metrics display, test log filtering, test Monaco editor
4. Design compliance audit: search all CSS for `border-radius` (must be 0), verify no font >16px, no shadows/gradients

## Key Files Reference

| File | Role |
|------|------|
| `src/renderer/src/App.tsx` | Root component, data source init, system overlays |
| `src/renderer/src/store/appStore.ts` | Central Zustand store (8 slices) |
| `src/renderer/src/designs/design1/TelemetryGrid.tsx` | Primary layout (fixed grid → resizable) |
| `src/renderer/src/components/panels/*.tsx` | All 9 panel components |
| `src/renderer/src/components/common/*.tsx` | Shared UI components (Button, Table, Modal, etc.) |
| `src/renderer/src/components/system/*.tsx` | System overlays (Palette, Bar, Status, Keyboard) |
| `src/preload/index.ts` | IPC bridge (needs terminal namespace addition) |
| `src/main/ipc/*.ts` | 9 IPC handler modules (all implemented) |
| `src/main/services/*.ts` | 8 backend services (SSH, tmux, etc.) |
| `src/renderer/src/lib/simulatedData.ts` | Mock data generators |
| `ELECTRON-UI-SPEC.md` | Binding design specification |
