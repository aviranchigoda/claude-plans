# Plan: SSH Session Control — Electron Desktop Application

## Context

Build a production-grade Electron mission-control dashboard for managing persistent SSH/tmux sessions and Claude Code processes on two remote Linode servers. The existing `tmux-desktop-rewrite` and `codex-command-center` projects provide a reusable service layer and component library. The new application requires multi-server support (both servers simultaneously), new features (xterm.js terminals, Monaco editor, macOS power monitoring, sparkline telemetry), and 5 fundamentally different UI layout architectures on separate git branches.

**Project location:** `~/ssh-session-control/` (new directory, new git repo)
**Design spec:** `ELECTRON-UI-SPEC.md` (698 lines, read in full — 0px border-radius, monospace-only, #000/#0a0a0a/#111/#1a1a1a backgrounds, 24px max element height, keyboard-first)

## Source Projects for Reuse

| Source | What to reuse |
|---|---|
| `~/Desktop/tmux-desktop-rewrite/` | SSH service (ssh2), tmux service, process service, server service, MCP service, terminal service, IPC handlers, zustand store, types, electron-vite config, tailwind config, tsconfig files |
| `~/codex-command-center/` | CommandPalette (cmdk), CommandBar, StatusBar, KeyboardManager, TreeNav, Panel, LogStream, Table, Button, Modal, Input, Badge, DiffViewer, TextProgress, StatusIndicator, CSS variables |

## Phase 1: Shared Core on `main` Branch

### Step 1.1 — Project Scaffold

Create `~/ssh-session-control/` with electron-vite project structure. Copy and adapt from tmux-desktop-rewrite:

```
ssh-session-control/
├── package.json              # Adapted — add xterm.js, @xterm/addon-fit, @xterm/addon-web-links,
│                             #   monaco-editor, d3.js/recharts, cmdk
├── electron.vite.config.ts   # Copy from tmux-desktop-rewrite
├── tailwind.config.js        # Copy from codex-command-center (more complete)
├── tsconfig.json             # Copy
├── tsconfig.node.json        # Copy
├── tsconfig.web.json         # Copy
├── postcss.config.js         # Copy
├── ELECTRON-UI-SPEC.md       # Copy from ~/codex-command-center/
├── src/
│   ├── main/
│   │   ├── index.ts          # Adapted main process — frameless window (frame:false)
│   │   ├── services/
│   │   │   ├── ssh-manager.service.ts    # NEW — multi-server SSH manager
│   │   │   ├── ssh.service.ts            # Adapted from tmux-desktop-rewrite
│   │   │   ├── tmux.service.ts           # Adapted — takes serverId parameter
│   │   │   ├── process.service.ts        # Adapted — takes serverId parameter
│   │   │   ├── server.service.ts         # Adapted — takes serverId parameter
│   │   │   ├── power.service.ts          # NEW — macOS pmset monitoring
│   │   │   ├── log-aggregator.service.ts # NEW — aggregated log stream
│   │   │   └── terminal.service.ts       # Copy from tmux-desktop-rewrite
│   │   └── ipc/
│   │       ├── ssh.ipc.ts               # Adapted for multi-server
│   │       ├── sessions.ipc.ts          # Adapted
│   │       ├── processes.ipc.ts         # Adapted
│   │       ├── server.ipc.ts            # Adapted
│   │       ├── power.ipc.ts             # NEW
│   │       ├── logs.ipc.ts              # NEW
│   │       ├── config-editor.ipc.ts     # NEW — read/write/diff SSH config
│   │       ├── settings.ipc.ts          # Adapted
│   │       └── window.ipc.ts            # Adapted
│   ├── preload/
│   │   └── index.ts                     # Extended with all new APIs
│   └── renderer/
│       ├── index.html
│       └── src/
│           ├── main.tsx
│           ├── App.tsx                   # Design router — loads design by config/env
│           ├── styles/
│           │   └── globals.css           # Copy from codex-command-center + extensions
│           ├── types/
│           │   └── index.ts             # Extended types
│           ├── store/
│           │   └── appStore.ts          # Extended zustand store for multi-server
│           ├── hooks/
│           │   ├── useSimulatedData.ts  # NEW — realistic fake data generator
│           │   ├── useKeyboard.ts       # Keyboard shortcut management
│           │   └── useInterval.ts       # Polling hook
│           ├── lib/
│           │   └── simulatedData.ts     # NEW — data generators (SSH events, tmux sessions,
│           │                            #   process stats, log entries, telemetry time-series)
│           ├── components/
│           │   ├── common/              # Reused from codex-command-center
│           │   │   ├── Button.tsx
│           │   │   ├── Table.tsx
│           │   │   ├── Modal.tsx
│           │   │   ├── Input.tsx
│           │   │   ├── Badge.tsx
│           │   │   ├── StatusIndicator.tsx
│           │   │   ├── TextProgress.tsx
│           │   │   └── DiffViewer.tsx
│           │   ├── system/
│           │   │   ├── CommandPalette.tsx  # Extended — 20+ commands
│           │   │   ├── CommandBar.tsx      # Extended — vim modes (:, /, >, @)
│           │   │   ├── StatusBar.tsx       # Extended — per-server indicators
│           │   │   └── KeyboardManager.tsx # Extended
│           │   ├── panels/
│           │   │   ├── SSHConnectionPanel.tsx     # Feature 1
│           │   │   ├── TmuxSessionPanel.tsx       # Feature 2
│           │   │   ├── ClaudeProcessPanel.tsx     # Feature 3
│           │   │   ├── SystemTelemetryPanel.tsx   # Feature 4
│           │   │   ├── LogStreamPanel.tsx         # Feature 5
│           │   │   ├── SSHConfigEditor.tsx        # Feature 6
│           │   │   ├── PowerStatePanel.tsx        # Feature 7
│           │   │   ├── TerminalPanel.tsx          # Feature 8
│           │   │   └── Sparkline.tsx              # Inline chart component
│           │   └── layout/
│           │       ├── PanelShell.tsx     # Generic panel wrapper (title bar, collapse, actions)
│           │       └── ResizableLayout.tsx # react-resizable-panels wrapper
│           └── designs/
│               ├── index.ts               # Design registry & loader
│               ├── design1/               # Telemetry Grid
│               │   └── TelemetryGrid.tsx
│               ├── design2/               # Task Pipeline
│               │   └── TaskPipeline.tsx
│               ├── design3/               # Multiplexer
│               │   └── Multiplexer.tsx
│               ├── design4/               # Hierarchical Tree
│               │   └── HierarchicalTree.tsx
│               └── design5/               # Operator Console
│                   └── OperatorConsole.tsx
```

### Step 1.2 — Multi-Server SSH Manager (Critical New Service)

The existing `ssh.service.ts` manages ONE connection. The new `ssh-manager.service.ts` manages multiple:

```typescript
// Key interface:
interface ServerConnection {
  id: string              // 'linode-sydney' | 'linode-southeast'
  config: SSHConfig
  ssh: SSHService         // Dedicated SSH instance per server
  status: 'connected' | 'connecting' | 'disconnected' | 'error'
  latency: number         // ping-like measurement via SSH exec
  uptime: number          // connection uptime in ms
  bytesTransferred: number
  multiplexing: { masters: number; slaves: number }
}
```

Pre-configured with both servers from `~/.ssh/config` values:
- `linode-sydney`: 172.105.183.244, user ai_dev, key ~/.ssh/id_ed25519
- `linode-southeast`: 194.195.123.136, user root, key ~/.ssh/id_ed25519

All existing services (tmux, process, server) are refactored to accept a `serverId` parameter and dispatch through the appropriate SSH connection.

### Step 1.3 — New Services

**power.service.ts** — macOS power state (runs locally, not over SSH):
```typescript
// Reads: pmset -g (displaysleep, networkoversleep, SleepDisabled, tcpkeepalive, ttyskeepawake)
// Reads: ifconfig en0 | grep status (NIC state)
// Reads: pmset -g assertions (Amphetamine/caffeinate state)
```

**log-aggregator.service.ts** — Unified log stream:
```typescript
// Sources: SSH connection events (from EventEmitter), tmux lifecycle,
//   Claude Code stdout capture, server auth.log (tail -f over SSH)
// Each entry: { timestamp, level, source, server, message }
```

**config-editor IPC** — Read/write `~/.ssh/config`:
```typescript
// read: fs.readFileSync(~/.ssh/config)
// write: fs.writeFileSync with backup
// diff: compare against config.backup.* files
// validate: basic ssh_config syntax check
```

### Step 1.4 — Simulated Data Generator

`src/renderer/src/lib/simulatedData.ts` — Produces realistic fake data for all features when not connected:

- **SSH connection events**: connect/disconnect/reconnect with realistic timestamps and latency values (180-250ms to Sydney)
- **tmux sessions**: `main` (3 windows: claude, build, logs), `debug` (1 window), with realistic creation times and activity timestamps
- **Claude processes**: PIDs in 40000-50000 range, CPU 2-15%, memory 150-400MB, realistic command strings
- **Server telemetry**: 8-core CPU with per-core utilization varying 5-95%, memory 4GB/8GB used, disk 45GB/80GB, network 0.5-5 Mbps, load averages
- **Log entries**: Mix of INFO/WARN/ERROR from ssh/tmux/claude/auth sources with realistic messages
- **Power state**: Real pmset values from the documented system inventory

Time-series data uses sine-wave-based variation with noise for realistic sparklines.

### Step 1.5 — Feature Panels (All 10)

Each panel is a self-contained React component in `src/renderer/src/components/panels/`. All panels:
- Accept data via props or zustand store
- Implement keyboard shortcuts for panel-specific actions
- Follow ELECTRON-UI-SPEC.md exactly (0px border-radius, monospace, dark backgrounds, 24px rows)
- Work with both real and simulated data

**Panel implementation order:**
1. SSHConnectionPanel — tanstack/react-table for server list, status indicators, latency display
2. TmuxSessionPanel — expandable tree of sessions→windows→panes, action buttons
3. ClaudeProcessPanel — process table with CPU/MEM columns, kill actions
4. SystemTelemetryPanel — Sparkline components (SVG), per-core CPU, memory bar, recharts for history
5. LogStreamPanel — Virtual scrolling log viewer (adapted from codex LogStream), severity filtering
6. SSHConfigEditor — Monaco Editor instance with ssh_config tokenizer, diff view
7. PowerStatePanel — Key-value display of pmset values, NIC state, alert for networkoversleep=0
8. TerminalPanel — xterm.js with custom theme, tab support, auto-attach tmux command

### Step 1.6 — Command Palette (20+ Commands)

Extend codex CommandPalette with commands:
```
SSH: Connect to linode-sydney       | Ctrl+Shift+1
SSH: Connect to linode-southeast    | Ctrl+Shift+2
SSH: Disconnect All                 | Ctrl+Shift+D
SSH: Reconnect All                  | Ctrl+Shift+R
Tmux: List Sessions                 | Ctrl+T
Tmux: Create New Session            | Ctrl+Shift+N
Tmux: Kill Session...               | (prompts)
Tmux: Attach Session...             | (prompts)
Process: List Claude Processes      | Ctrl+P
Process: Kill Process...            | (prompts)
Terminal: Open to linode-sydney     | Ctrl+`
Terminal: Open to linode-southeast  | Ctrl+Shift+`
Config: Edit SSH Config             | Ctrl+,
Config: Show Diff                   | Ctrl+Shift+,
View: Toggle Log Panel              | Ctrl+J
View: Toggle Sidebar                | Ctrl+\
View: Focus Panel 1-9               | Ctrl+1-9
System: Show Power State            | Ctrl+Shift+P
System: Refresh All Data            | Ctrl+Shift+R
System: Show Keyboard Shortcuts     | ?
```

### Step 1.7 — Design Switcher on `main`

`App.tsx` reads `DESIGN_ID` from environment or electron-store:
```typescript
const designs = {
  1: () => import('./designs/design1/TelemetryGrid'),
  2: () => import('./designs/design2/TaskPipeline'),
  3: () => import('./designs/design3/Multiplexer'),
  4: () => import('./designs/design4/HierarchicalTree'),
  5: () => import('./designs/design5/OperatorConsole'),
}
```
Switchable via command palette: `Design: Switch to Telemetry Grid`, etc.

## Phase 2: Design Branches

After Phase 1 is complete and working on `main`, create each branch:

### Branch `ui/design-1` — Telemetry Grid
- Configurable grid of equal-sized cells (default 4x3)
- Each cell: self-contained data module with tiny title bar
- Cells: SSH Status, tmux Sessions, CPU Core 1-8, Memory, Disk, Network In, Network Out, Log Stream, Claude Processes, Power State, Terminal, Config Editor
- Drag to rearrange via grid coordinates
- Cell focus: `Ctrl+1-9` jumps to cell by index
- No sidebar/nav — command palette only

### Branch `ui/design-2` — Task Pipeline
- Horizontal 4-stage pipeline: Connect → Session → Monitor → Maintain
- Each stage is a vertical panel group
- Connect: server list, SSH handshake status, auth info
- Session: tmux sessions, Claude instances, window/pane tree
- Monitor: telemetry sparklines, log stream
- Maintain: config editor, power state, settings
- Bottom strip: persistent terminal
- Stage focus expands that panel group

### Branch `ui/design-3` — Multiplexer
- Recursive split-pane system (tmux-like)
- Any pane can split-h (`Ctrl+a |`) or split-v (`Ctrl+a -`)
- Each pane assigned a content type via command: `:set-content ssh-status`
- Preset layouts saveable: `:layout save ops-view`, `:layout load debug-view`
- Default layout: 3 panes (sessions left, terminal center, logs bottom)
- Pane status line shows content type + server context

### Branch `ui/design-4` — Hierarchical Tree
- Left 25%: deep tree: Infrastructure → Servers → linode-sydney → Sessions → main → Windows → 1:claude → Panes → 1
- Center 50%: detail view for selected tree node
- Right 25%: contextual inspector (metadata, actions, related info)
- Breadcrumb bar at top
- Tree keyboard nav: arrows, Enter, Backspace
- Tree scales to N servers

### Branch `ui/design-5` — Operator Console
- 3 horizontal rows:
  - Top 30%: real-time telemetry wall (sparklines, gauges, status indicators for both servers side-by-side)
  - Middle 50%: workspace split (tmux manager left, terminal right)
  - Bottom 20%: persistent log stream with inline filters
- `Ctrl+1/2/3` jumps between rows
- Optimized for monitoring-first, interact-when-needed

## Phase 3: Git & GitHub

1. Initialize git in `~/ssh-session-control/`
2. Build Phase 1 on `main`, commit incrementally
3. Create GitHub repo `ssh-session-control` (private)
4. Push `main`
5. Branch `ui/design-1` from `main`, build Design 1, push
6. Branch `ui/design-2` from `main`, build Design 2, push
7. Repeat for designs 3-5

## Verification

For each design branch:
1. `npm install` completes without errors
2. `npm run dev` launches the Electron app
3. App renders within 200ms with simulated data
4. All 10 feature panels visible and populated
5. Command palette (`Ctrl+K`) opens with 20+ commands
6. Command bar accepts `:`, `/`, `>`, `@` prefixes
7. All keyboard shortcuts functional
8. 0px border-radius everywhere (visual inspection)
9. All text is monospace (visual inspection)
10. No font size exceeds 16px
11. Panel resize at 60fps (smooth drag)
12. Log stream handles rapid appends without jank

## Estimated File Counts

| Layer | Files | Approx Lines |
|---|---|---|
| Shared services + IPC | ~18 files | ~2,500 |
| Shared components | ~22 files | ~3,500 |
| Simulated data | ~2 files | ~800 |
| Store + types + hooks | ~5 files | ~600 |
| Config (tailwind, vite, ts) | ~6 files | ~300 |
| Design 1 layout | ~2-3 files | ~800 |
| Design 2 layout | ~2-3 files | ~800 |
| Design 3 layout | ~2-3 files | ~1,000 |
| Design 4 layout | ~2-3 files | ~900 |
| Design 5 layout | ~2-3 files | ~700 |
| **Total** | **~70 files** | **~12,000** |
