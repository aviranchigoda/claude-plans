# TMUX Desktop Sydney Server - Extreme UI Enhancement Plan

## Executive Summary

Transform the existing TMUX Desktop application from a basic dashboard into an **Agent Command-style** professional operations center for managing tmux sessions, Claude processes, and MCP servers across multiple Linux servers.

**Key Principles:**
- Build ON TOP of existing code (no rewrites)
- Maximize UI functionality density
- Apply Agent Command dark aesthetic
- Support multi-server management (172.105.183.244, 194.195.123.136)

---

## Server Credentials (from server information.md)

| Alias | Host | User | Purpose |
|-------|------|------|---------|
| linode-sydney | 172.105.183.244 | ai_dev | Primary server |
| linode-southeast | 194.195.123.136 | root | Secondary server |

---

## Design System Changes

### Color Palette (Agent Command Inspired)

```css
/* Background hierarchy - Very dark with slight blue tint */
--bg-base: #050508;        /* Deepest background */
--bg-primary: #0a0a0f;     /* Main content area (slight blue) */
--bg-secondary: #0f0f14;   /* Cards, panels */
--bg-tertiary: #141419;    /* Hover states */
--bg-elevated: #1a1a22;    /* Modals, dropdowns */
--bg-surface: #1a1a24;     /* Card surfaces */
--bg-accent: #0a1f0a;      /* Success/active tint (green) */

/* Text hierarchy */
--text-primary: #e8e8ec;   /* Primary text */
--text-secondary: #8888a0; /* Secondary text (slight purple) */
--text-tertiary: #555566;  /* Muted text */
--text-accent: #00ff88;    /* Green for active states */

/* Accent colors - Brighter greens */
--accent-green: #00ff88;   /* Primary accent (brighter) */
--accent-green-muted: #00cc6a;
--accent-green-dim: #00994d;
--accent-cyan: #00d4ff;    /* Secondary accent */
--accent-amber: #ffaa00;   /* Warning, processing */
--accent-red: #ff4444;     /* Error, critical */
--accent-purple: #a855f7;  /* Special operations */

/* Border colors */
--border-default: #1a1a24;
--border-hover: #252530;
--border-active: #00ff88;

/* Glow effects */
--glow-green: rgba(0, 255, 136, 0.15);
--glow-cyan: rgba(0, 212, 255, 0.15);
```

**CSS Glow Effect for Active Elements:**
```css
.agent-glow {
  box-shadow:
    0 0 20px var(--glow-green),
    inset 0 0 20px var(--glow-green);
}

.agent-border-glow {
  border-color: var(--accent-green);
  box-shadow: 0 0 10px var(--glow-green);
}
```

### Typography

- Headers: `font-mono uppercase tracking-[0.2em]`
- Body: System UI with fallback to monospace
- Code/Data: `font-mono text-xs`
- Labels: `text-[10px] uppercase tracking-widest text-text-tertiary`

---

## Architecture Changes

### 1. Multi-Server Support (ConnectionManager Pattern)

**Problem:** Current SSHService is a singleton that only supports one connection.

**Solution:** Create ConnectionManager that wraps multiple SSH connections:

```typescript
// New file: src/main/services/connectionManager.service.ts
interface ServerConnection {
  id: string;                    // 'primary', 'secondary'
  name: string;                  // Display name
  host: string;
  port: number;
  username: string;
  status: 'connected' | 'disconnected' | 'connecting' | 'error';
  client: Client | null;
  stats?: ServerStats;
  lastSeen?: Date;
  lastError?: string;
}

class ConnectionManager extends EventEmitter {
  private connections: Map<string, ServerConnection> = new Map();
  private activeConnectionId: string | null = null;

  async connect(id: string, config: SSHConfig): Promise<void>;
  async disconnect(id: string): Promise<void>;
  async disconnectAll(): Promise<void>;

  getConnection(id: string): ServerConnection | undefined;
  getActiveConnection(): ServerConnection | undefined;
  setActiveConnection(id: string): void;

  async execute(id: string, command: string): Promise<ExecuteResult>;
  async executeOnActive(command: string): Promise<ExecuteResult>;

  getAllConnections(): ServerConnection[];
}

// Renderer store addition:
servers: ServerConnection[];
activeServerId: string | null;
setActiveServer: (id: string) => void;
```

**New IPC Methods:**
- `servers:list` - List configured servers
- `servers:connect(serverId)` - Connect to specific server
- `servers:switch(serverId)` - Switch active server
- `servers:stats(serverId)` - Get stats for specific server
- `servers:executeOn(serverId, command)` - Execute on specific server

### 2. Activity/Event System

**New Store State (Separate activityStore.ts):**
```typescript
interface ActivityEntry {
  id: string;                      // UUID
  timestamp: Date;
  type: 'SSH' | 'TMUX' | 'PROCESS' | 'MCP' | 'SYSTEM' | 'ERROR';
  serverId: string;
  action: string;                  // e.g., 'connect', 'execute', 'kill'
  message: string;
  details?: string;
  severity: 'info' | 'warning' | 'error' | 'success';
  duration?: number;               // For timed operations
}

interface ActivityState {
  entries: ActivityEntry[];
  maxEntries: number;              // Default: 500

  // Actions
  addEntry: (entry: Omit<ActivityEntry, 'id' | 'timestamp'>) => void;
  clearEntries: () => void;
  clearByServer: (serverId: string) => void;

  // Selectors
  getEntriesByServer: (serverId: string) => ActivityEntry[];
  getEntriesByType: (type: ActivityEntry['type']) => ActivityEntry[];
  getRecentEntries: (count: number) => ActivityEntry[];
}
```

**Persistence Strategy:**
- In-memory: 500 entries max (ring buffer)
- Persisted: Command history (100 items) + Errors (50 items or 24h)
- Uses Zustand `persist` middleware with `partialize`

### 3. Command Queue System

**New Store State:**
```typescript
interface QueuedTask {
  id: string;
  name: string;
  status: 'queued' | 'running' | 'completed' | 'failed';
  progress: number;    // 0-100
  server: string;
  startedAt?: Date;
  completedAt?: Date;
  error?: string;
}

// Add to appStore:
taskQueue: QueuedTask[];
```

### 4. Real-Time Updates Strategy

**Hybrid Approach: Event-Driven + Smart Polling**

**A. IPC Event Bridge (Main → Renderer):**
```typescript
// Main process pushes events
BrowserWindow.getAllWindows().forEach(win => {
  win.webContents.send('ssh:status-changed', { serverId, status })
  win.webContents.send('activity:new', activityEvent)
  win.webContents.send('metrics:update', serverStats)
})

// Preload exposes event listeners
const eventsAPI = {
  onStatusChange: (callback) => {
    ipcRenderer.on('ssh:status-changed', (_, data) => callback(data))
    return () => ipcRenderer.removeListener('ssh:status-changed', callback)
  },
  onActivityEvent: (callback) => { ... },
  onMetricsUpdate: (callback) => { ... }
}
```

**B. Smart Polling with Backoff:**
- Base interval: 5 seconds when active
- Backoff to 60 seconds when idle (no user activity for 1 minute)
- Reset to base on user action

**C. Optimistic Updates:**
- Update UI immediately on user action
- Rollback on failure with error notification

### 5. Additional High-Value Features

**A. Command History with Autocomplete**
- Store last 100 commands per server
- Fuzzy search matching
- Template commands

**B. Session Templates**
- Pre-defined session configurations
- Auto-create windows/panes with commands

**C. Batch Operations**
- Kill all sessions matching pattern
- Restart all Claude processes
- Sync MCP config across servers

**D. Visual Session Layout**
- Graphical representation of tmux window/pane layout

**E. Keyboard Shortcuts**
- `Cmd/Ctrl + 1-9` - Switch between servers
- `Cmd/Ctrl + K` - Command palette
- `Cmd/Ctrl + Shift + N` - New session

**F. Health Monitoring**
- SSH latency tracking
- Memory pressure alerts
- Auto-generated health alerts

---

## Component Enhancements

### New Components to Create

1. **ServerSelector** - Dropdown to switch between servers
2. **ActivityFeed** - Real-time scrolling log panel
3. **CommandTerminal** - Input field with command history
4. **TaskQueue** - List of running/queued operations
5. **QuickActions** - Grid of action buttons
6. **StatusFooter** - System info bar at bottom
7. **MetricCard** - Compact metric display with icon
8. **ProgressBar** - Animated progress indicator
9. **ServerCard** - Server in sidebar with metrics

### Enhanced Components

1. **Sidebar** - Add server list, connection status per server
2. **Header** - Add tabs navigation, server selector, clock
3. **Dashboard** - Complete redesign with Agent Command layout
4. **Sessions** - Enhanced with better data density
5. **Processes** - Add sparklines, better table
6. **MCP** - Add log streaming, better status display

---

## Page Redesigns

### Dashboard (Complete Overhaul)

**Layout:** 3-panel layout
```
[Left Sidebar 280px] [Center Panel flex] [Right Panel 360px]
```

**Left Panel:**
- Server List (clickable cards with status, CPU, MEM)
- Quick Stats (sessions, processes, MCP count)

**Center Panel:**
- Top navigation tabs: OVERVIEW | SESSIONS | PROCESSES | SERVERS | MCP | LOGS
- Active server details (uptime, CPU load, memory, disk)
- Session grid/list with status badges
- System health indicators

**Right Panel:**
- Activity Feed (real-time log)
- Command Input terminal
- Quick Action buttons

**Bottom Footer:**
- Server: hostname | Latency: XXms | Throughput: XXX ops/s | Session: XX:XX:XX

### Sessions Page (Enhanced)

**Layout:** 3-column with improved density

**Left Column:**
- Search with filters
- Session cards showing:
  - Name + status badge (ACTIVE/IDLE/ALERT)
  - Window count, pane count
  - CPU usage indicator
  - Last activity time
  - Quick action icons

**Center Column (Selected Session):**
- Large session header with status
- Metric grid: Uptime, Windows, Panes, Clients
- Window list with expand/collapse
- Pane visualization (grid layout)
- Running commands display

**Right Column:**
- Activity log for this session
- Recent commands history
- Quick actions panel
- Session diagnostics

### Processes Page (Enhanced)

**Features to Add:**
- Process tree visualization
- Memory usage sparklines
- CPU usage mini-graphs
- Bulk actions toolbar
- Filter presets (high CPU, high memory, zombies)
- Process grouping by command

### Server Page (Enhanced)

**Features to Add:**
- Multi-server comparison view
- Historical charts (last hour)
- Network I/O stats
- Process count over time
- Load average graphs
- Disk I/O stats

### MCP Page (Enhanced)

**Features to Add:**
- Live log streaming panel
- Configuration editor with syntax highlighting
- Environment variable manager
- Health check indicators
- Dependency visualization
- Restart all button

### Settings Page (Enhanced)

**Features to Add:**
- Multi-server configuration
- Import/Export settings
- SSH key management
- Theme customization (limited)
- Notification preferences
- Keyboard shortcuts display

---

## Critical Files to Modify

### Styling
1. `src/renderer/src/styles/globals.css` - New color scheme
2. `tailwind.config.js` - Extended color palette

### Store
3. `src/renderer/src/store/appStore.ts` - Multi-server, activity feed, task queue

### Types
4. `src/renderer/src/types/index.ts` - New interfaces

### Layout Components
5. `src/renderer/src/components/layout/Sidebar.tsx` - Server list
6. `src/renderer/src/components/layout/Header.tsx` - Tabs, server selector
7. `src/renderer/src/components/layout/MainLayout.tsx` - Footer

### New Common Components
8. `src/renderer/src/components/common/ActivityFeed.tsx`
9. `src/renderer/src/components/common/CommandTerminal.tsx`
10. `src/renderer/src/components/common/TaskQueue.tsx`
11. `src/renderer/src/components/common/ServerCard.tsx`
12. `src/renderer/src/components/common/MetricCard.tsx`
13. `src/renderer/src/components/common/ProgressBar.tsx`
14. `src/renderer/src/components/common/QuickActions.tsx`
15. `src/renderer/src/components/common/StatusFooter.tsx`

### Pages
16. `src/renderer/src/pages/DashboardPage.tsx` - Complete redesign
17. `src/renderer/src/pages/SessionsPage.tsx` - Enhanced
18. `src/renderer/src/pages/ProcessesPage.tsx` - Enhanced
19. `src/renderer/src/pages/ServerPage.tsx` - Enhanced
20. `src/renderer/src/pages/MCPPage.tsx` - Enhanced
21. `src/renderer/src/pages/SettingsPage.tsx` - Multi-server config

### Backend (Main Process)
22. `src/main/services/ssh.service.ts` - Multi-connection support
23. `src/main/ipc/settings.ipc.ts` - Multi-server settings

---

## Implementation Order

### Phase 1: Foundation
1. Update color scheme in globals.css and tailwind.config.js
2. Update types with new interfaces
3. Update appStore with multi-server and activity feed state

### Phase 2: Core Components
4. Create StatusFooter component
5. Create MetricCard component
6. Create ProgressBar component
7. Create ActivityFeed component
8. Create CommandTerminal component
9. Create QuickActions component
10. Create ServerCard component
11. Create TaskQueue component

### Phase 3: Layout Updates
12. Update Sidebar with server list
13. Update Header with tabs navigation
14. Update MainLayout with footer

### Phase 4: Page Redesigns
15. Redesign DashboardPage
16. Enhance SessionsPage
17. Enhance ProcessesPage
18. Enhance ServerPage
19. Enhance MCPPage
20. Enhance SettingsPage

### Phase 5: Backend Updates
21. Add multi-server SSH support
22. Add server management IPC handlers
23. Update settings to store multiple servers

### Phase 6: Testing & Polish
24. Test all functionality
25. Create new branch and push to GitHub

---

## Verification Steps

1. **Build Check:** `npm run build` should complete without errors
2. **Dev Run:** `npm run dev` should launch the application
3. **Connection Test:** Should connect to 172.105.183.244 successfully
4. **Session Operations:** Create, list, kill sessions should work
5. **Process Operations:** List and kill Claude processes should work
6. **MCP Operations:** List, start, stop MCP servers should work
7. **Multi-Server:** Switch between servers should work
8. **Activity Feed:** Events should appear in real-time
9. **Visual Check:** UI should match Agent Command aesthetic

---

## Git Workflow

```bash
# Create new branch
git checkout -b claude-dashboard-1

# After all changes
git add .
git commit -m "feat: Complete UI overhaul with Agent Command aesthetic

- New dark color scheme matching enterprise design
- Multi-server support for linode-sydney and linode-southeast
- Activity feed with real-time event logging
- Command terminal input
- Task queue visualization
- Enhanced all pages with increased functionality
- StatusFooter with system info
- QuickActions panel for common operations

Co-Authored-By: Claude Opus 4.5 <noreply@anthropic.com>"

git push -u origin claude-dashboard-1
```

---

## Summary

This plan transforms the TMUX Desktop application into a professional-grade operations center by:

1. **Visual Overhaul:** Agent Command-inspired dark theme with green accents
2. **Multi-Server:** Support for both configured servers
3. **Activity Feed:** Real-time event logging
4. **Command Terminal:** Quick command input
5. **Task Queue:** Visual operation tracking
6. **Enhanced Pages:** Maximum functionality density
7. **Better UX:** Quick actions, keyboard shortcuts, status indicators

All changes build on the existing codebase without full rewrites.
