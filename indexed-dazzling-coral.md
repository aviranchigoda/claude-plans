# DMUX Integration: Complete UI Specification

## Context

**Problem**: The dmux codebase (`/Users/aviranchigoda/dmux`) is a powerful AI agent management system built as a React/Ink TUI for tmux. It manages 11 AI coding agents in isolated git worktrees with merge workflows, lifecycle hooks, and autopilot capabilities. Currently, dmux runs as a standalone terminal application — it needs to be integrated into the ssh-session-control Electron app (`/Users/aviranchigoda/ssh-session-control`) as a first-class panel within the existing mission-control UI, preserving all dmux functionality while dramatically improving data visualization and aesthetics.

**Outcome**: Panel #2 (currently `TmuxSessionPanel`) becomes `AgentSessionPanel` — a dual-mode panel with tabs for SESSIONS (existing tmux UI, preserved), AGENTS (new dmux dashboard), SETTINGS, and HOOKS. Every dmux feature gets a rich, information-dense visual representation matching the existing 0px-border-radius, monospace, dark terminal aesthetic with CSS-only animations.

---

## 1. Architecture

### 1.1 Integration Point

Panel #2 in `PANEL_COMPONENTS` at `src/renderer/src/components/navigation/PanelWorkspace.tsx:103` changes:

```
2: TmuxSessionPanel  →  2: AgentSessionPanel
```

The existing `TmuxSessionPanel` is preserved as a child tab within `AgentSessionPanel`.

### 1.2 New File Tree

```
src/renderer/src/
  stores/
    dmux-store.ts                        # Zustand store (follows ssh-store.ts pattern)
  components/
    panels/
      AgentSessionPanel.tsx              # New Panel #2 wrapper with internal tabs
    dmux/
      AgentDashboard.tsx                 # AGENTS tab — card grid + summary strip
      AgentCard.tsx                      # Per-pane card (modeled on ServerCard.tsx)
      AgentStatusIndicator.tsx           # Status dot with animation per state
      PaneCreationModal.tsx              # Multi-step: agent → type → prompt → project
      MergeWorkflowModal.tsx             # Merge visualization with phased progress
      MergeProgressStrip.tsx             # Inline 20px strip during active merge
      AgentSettingsPanel.tsx             # SETTINGS tab content
      HookManagementPanel.tsx            # HOOKS tab content
      AgentLogViewer.tsx                 # Per-agent log stream modal
      ProjectSwitcher.tsx                # Multi-project dropdown (Select component)
      WorktreeTree.tsx                   # Alternate tree view (grouped by type)
      AutopilotToggle.tsx                # Inline 22x10px toggle
      KebabMenu.tsx                      # Dropdown actions menu (⋮ trigger)
      ShortcutOverlay.tsx                # ? key overlay showing all keybindings
  utils/
    agent-colors.ts                      # AgentId → { primary, dim, label } map
    dmux-thresholds.ts                   # Agent health threshold functions
  styles/
    globals.css                          # +15 new @keyframes (agent, merge, pane)
```

### 1.3 Data Flow

```
Electron IPC (main process ↔ dmux backend)
  → dmux-store.ts (Zustand: projects, panes, settings, merge, hooks)
    → AgentSessionPanel.tsx (tab container)
      → AgentDashboard.tsx → AgentCard.tsx[]
      → PaneCreationModal.tsx
      → MergeWorkflowModal.tsx
      → AgentSettingsPanel.tsx
      → HookManagementPanel.tsx
```

### 1.4 Reusable Existing Components

| Existing Component | Path | Reuse For |
|---|---|---|
| `ServerCard.tsx` | `components/ssh/v2/ServerCard.tsx` | Template for `AgentCard` (multi-row, flash overlay, scan-bar, action row) |
| `StatusIndicator` | `components/shared/StatusIndicator.tsx` | Extended for `AgentStatusIndicator` |
| `Modal` | `components/common/Modal.tsx` | Container for PaneCreation, MergeWorkflow, LogViewer |
| `Button` | `components/common/Button.tsx` | All action buttons (primary, destructive, ghost) |
| `Badge` | `components/common/Badge.tsx` | Status badges on cards |
| `Input`, `Select` | `components/common/Input.tsx` | Form fields in Settings, Creation, Project |
| `PanelShell` | `components/layout/PanelShell.tsx` | Outer chrome for AgentSessionPanel |
| `AnimationWrapper` | `components/shared/viz/AnimationWrapper.tsx` | Staggered entrance on all sections |
| `MetricRow` | `components/shared/viz/MetricRow.tsx` | Label+value rows in Settings, Hooks |
| `StateBadge` | `components/shared/viz/StateBadge.tsx` | Health verdicts in merge results |
| `AlertBox` | `components/shared/viz/AlertBox.tsx` | Merge issue blocks, conflict alerts |
| `GaugeBar` | `components/shared/GaugeBar.tsx` | Merge progress, test progress |
| `StatusStrip` | `components/ssh/v2/StatusStrip.tsx` | Extended with agent counters |

---

## 2. Store: `dmux-store.ts`

Follows the `ssh-store.ts` pattern (Zustand `create()`, typed state + actions, IPC integration).

### 2.1 Core Types

```typescript
type AgentId = 'claude' | 'opencode' | 'codex' | 'cline' | 'gemini'
  | 'qwen' | 'amp' | 'pi' | 'cursor' | 'copilot' | 'crush'

type AgentStatus = 'idle' | 'analyzing' | 'waiting' | 'working'
type PaneType = 'worktree' | 'shell'
type TestStatus = 'none' | 'running' | 'pass' | 'fail'
type DevStatus = 'none' | 'starting' | 'running' | 'error'
type MergePhase = 'idle' | 'validating' | 'checking' | 'merging' | 'cleaning' | 'done' | 'error'
type MergeIssue = 'nothing-to-merge' | 'main-dirty' | 'worktree-uncommitted' | 'merge-conflict'
type HookName = 'before_pane_create' | 'pane_created' | 'worktree_created'
  | 'pre_merge' | 'post_merge' | 'before_pane_close' | 'pane_closed'
  | 'agent_started' | 'agent_stopped' | 'autopilot_toggled' | 'settings_changed'

interface DmuxPane {
  id: string; slug: string; branchName: string; prompt: string
  paneId: string; projectRoot: string; projectName: string
  type: PaneType; worktreePath: string | null
  agent: AgentId | null; agentStatus: AgentStatus
  optionsQuestion: string | null; options: string[]
  potentialHarm: string | null; agentSummary: string | null
  autopilot: boolean; testStatus: TestStatus; devStatus: DevStatus
  devUrl: string | null; createdAt: number
}

interface DmuxSettings {
  permissionMode: 'ask' | 'auto-accept' | 'auto-reject'
  enableAutopilotByDefault: boolean; defaultAgent: AgentId | ''
  enabledAgents: AgentId[]; useTmuxHooks: boolean
  baseBranch: string; branchPrefix: string
  minPaneWidth: number; maxPaneWidth: number
}

interface DmuxProject {
  name: string; root: string; panes: DmuxPane[]
  settings: DmuxSettings; lastUpdated: number
}

interface MergeState {
  paneId: string | null; phase: MergePhase; issues: MergeIssue[]
  progress: number; detail: string; error: string | null
}

interface HookExecution {
  hook: HookName; timestamp: number; exitCode: number
  stdout: string; stderr: string; durationMs: number
}
```

### 2.2 Store Interface

```typescript
interface DmuxStore {
  projects: DmuxProject[]; activeProjectName: string | null
  selectedPaneId: string | null; mergeState: MergeState
  hookHistory: HookExecution[]; pollInterval: number

  // Computed
  activeProject: () => DmuxProject | null
  activePanes: () => DmuxPane[]

  // Lifecycle
  initialize: () => Promise<void>
  selectProject: (name: string) => void
  selectPane: (id: string | null) => void

  // Pane CRUD
  createPane: (opts: { agent: AgentId; prompt: string; type: PaneType }) => Promise<void>
  closePane: (id: string) => Promise<void>
  duplicatePane: (id: string) => Promise<void>
  renamePane: (id: string, newSlug: string) => Promise<void>

  // Agent ops
  attachAgent: (paneId: string, agent: AgentId) => Promise<void>
  toggleAutopilot: (paneId: string) => void
  resumeAgent: (paneId: string, option?: string) => Promise<void>

  // Merge
  startMerge: (paneId: string) => Promise<void>
  cancelMerge: () => void

  // Settings + polling
  updateSettings: (partial: Partial<DmuxSettings>) => void
  refreshPaneStatuses: () => Promise<void>
  setPollInterval: (ms: number) => void
}
```

---

## 3. Component Specifications

### 3.1 AgentSessionPanel (replaces Panel #2)

**File**: `components/panels/AgentSessionPanel.tsx`

Uses `PanelShell` as outer chrome. Contains an internal 24px tab bar switching between four views.

```
+------------------------------------------------------------------+
| [PanelShell title="AGENT CONTROL"]                    [NEW PANE] |
+------------------------------------------------------------------+
| [SESSIONS] [AGENTS] [SETTINGS] [HOOKS]        [project: ____v]  |
+------------------------------------------------------------------+
|                                                                  |
|  (Active tab content fills remaining space)                      |
|                                                                  |
+------------------------------------------------------------------+
```

- **SESSIONS tab**: Renders the existing `TmuxSessionPanel` unchanged
- **AGENTS tab**: Renders `AgentDashboard`
- **SETTINGS tab**: Renders `AgentSettingsPanel`
- **HOOKS tab**: Renders `HookManagementPanel`
- **Project dropdown**: Right-aligned `Select` (160px, 20px height, 9px font), only shown when `projects.length > 1`
- **NEW PANE button**: `Button variant="primary"`, opens `PaneCreationModal`
- Tab hotkeys: `Ctrl+1` through `Ctrl+4` (panel-scoped)

### 3.2 AgentDashboard (AGENTS tab)

**File**: `components/dmux/AgentDashboard.tsx`

```
+------------------------------------------------------------------+
| HERO: Summary Strip (24px)                                       |
| [11 PANES] [4 WORKING ●] [2 WAITING ◆] [5 IDLE ○] [AP:3]  [↻] |
+------------------------------------------------------------------+
| VIEW: [LIST] [TREE]              FILTER: [ALL▾] SORT: [STATUS▾] |
+------------------------------------------------------------------+
| PANE LIST (flex, scrollable, AnimationWrapper stagger=80ms)      |
|  +------------------------------------------------------------+  |
|  | AgentCard: claude/feature-auth                    WORKING   |  |
|  | AgentCard: codex/test-suite                         IDLE    |  |
|  | AgentCard: gemini/docs-update                    WAITING    |  |
|  +------------------------------------------------------------+  |
+------------------------------------------------------------------+
| MERGE STRIP (20px, only during active merge)                     |
+------------------------------------------------------------------+
```

**Summary Strip**: 24px, `bg-surface`, badge counts colored:
- Total: `--text-primary`
- Working: `--accent-green` with `●`
- Waiting: `--accent-amber` with `◆`
- Idle: `--text-tertiary` with `○`
- Autopilot: `--accent-cyan` label "AP:N"
- Refresh button: `↻` icon, 20px ghost button

**View toggle**: LIST (flat cards) vs TREE (`WorktreeTree` grouped by pane type)
**Filter**: ALL / WORKING / WAITING / IDLE / SHELL
**Sort**: STATUS / AGENT / CREATED / NAME

**Responsive grid**:
- `< 400px`: Single-line summary rows (slug + status, 24px)
- `400-600px`: Single column cards
- `600-900px`: 2-column grid (`grid-template-columns: repeat(2, 1fr)`)
- `> 900px`: 3-column grid
- Grid gap: `1px` with `bg: var(--border-subtle)` (same as MissionControlGrid)

### 3.3 AgentCard (per-pane visualization)

**File**: `components/dmux/AgentCard.tsx`

Modeled directly on `ServerCard.tsx` — same multi-row conditional layout pattern.

```
+------------------------------------------------------------------+
| R1: Identity (24px)                                              |
| [status●] FEATURE-AUTH  [CLD]  WORKING  [AP]  [⋮]              |
+------------------------------------------------------------------+
| R2: Branch & Prompt (20px)                                       |
| branch/feature-auth  "implement JWT auth for login..."           |
+------------------------------------------------------------------+
| R3: Agent Activity (20px) — shown when working/analyzing         |
| [▓▓▓▓▓░░░░░░░░░░░] ANALYZING: Reviewing file structure...       |
+------------------------------------------------------------------+
| R4: Options/Waiting (var) — shown when status=waiting            |
| [!] "Should I modify the database schema?"                       |
|   [1: YES, MODIFY] [2: NO, KEEP] [3: ASK ME]                   |
+------------------------------------------------------------------+
| R5: Test/Dev Status (20px) — shown when test or dev active       |
| TEST:[PASS]  DEV:[http://localhost:3000]  T:00:12:34             |
+------------------------------------------------------------------+
| R6: Actions (24px) — shown on hover                              |
| [VIEW] [MERGE] [RENAME] [DUPLICATE] [CLOSE]                     |
+------------------------------------------------------------------+
```

**Row 1 — Identity** (always shown):
- Left border: `3px solid` colored by status (green=working, amber=waiting, cyan=analyzing, transparent=idle)
- `AgentStatusIndicator` (animated dot)
- Slug in `--text-primary`, 10px, UPPERCASE, 0.1em spacing
- Agent badge: 3-letter code from `agent-colors.ts` in `Badge` with agent's primary color
- Status label in status color, auto margin-left
- Autopilot toggle (`AutopilotToggle`)
- Kebab menu trigger (`⋮`)

**Row 2 — Branch & Prompt** (always shown):
- Branch in `--text-secondary`, 10px
- Prompt truncated with ellipsis in `--text-tertiary`, 10px

**Row 3 — Agent Activity** (shown when `working` or `analyzing`):
- Scan-bar animation element reusing `.scan-bar` from `globals.css:311`
- Text in `--accent-amber` during analyzing, `--accent-green` during working

**Row 4 — Options** (shown when `waiting`):
- `AlertBox` with `border-left: 2px solid var(--accent-amber)`
- Question text in `--text-primary`
- Option buttons: `Button variant="ghost"` horizontal row
- Potential harm warning: red `AlertBox severity="critical"` if `potentialHarm` is set

**Row 5 — Test/Dev** (shown when either is active):
- Test: `Badge` (PASS=green, FAIL=red, RUNNING=amber with `preset-running`)
- Dev URL: clickable cyan link
- Uptime counter: `--text-ghost`, tabular-nums, same ticking pattern as `ServerCard:43-55`

**Row 6 — Actions** (shown on hover):
- `badge-fadein 80ms linear` entrance (same as `ServerCard:239`)
- Buttons: `actionBtn` pattern from `ServerCard:242-249`
- Actions: VIEW, MERGE, RENAME, DUPLICATE, CLOSE (red)

**Selection**: `2px solid var(--accent-blue)` left border + `bg-active`
**Flash on status change**: `row-state-flash 300ms linear forwards` overlay (same as `ServerCard:102-107`)

### 3.4 AgentStatusIndicator

**File**: `components/dmux/AgentStatusIndicator.tsx`

Extends `StatusIndicator` with agent-specific states.

| Status | Symbol | Color | Animation |
|---|---|---|---|
| `idle` | `○` | `--text-tertiary` | `breathing 3s` |
| `analyzing` | `◐` | `--accent-cyan` | `cursor-blink 530ms step-end infinite` |
| `working` | `●` | `--accent-green` | `heartbeat 2s steps(1, start) infinite` |
| `waiting` | `◆` | `--accent-amber` | `critical-flash 800ms step-end infinite` |

All keyframes already exist in `globals.css`.

### 3.5 PaneCreationModal

**File**: `components/dmux/PaneCreationModal.tsx`

Uses existing `Modal` (max-width 500px). Single-page form with sequential sections.

```
+--------------------------------------------------+
| NEW AGENT PANE                              [×]  |
+--------------------------------------------------+
| AGENT SELECTION                                  |
| [claude] [codex] [gemini] [cline] [qwen]        |
| [amp] [pi] [cursor] [copilot] [crush]           |
| [opencode]                                       |
+--------------------------------------------------+
| PANE TYPE                                        |
| ( ) WORKTREE — isolated git branch               |
| (*) SHELL — plain tmux pane                      |
+--------------------------------------------------+
| TASK PROMPT                                      |
| [____________________________________]           |
| Describe the task for this agent                 |
+--------------------------------------------------+
| PROJECT (if multiple)                            |
| [Select: project dropdown ▾]                     |
+--------------------------------------------------+
|                              [CANCEL]  [CREATE]  |
+--------------------------------------------------+
```

- Agent buttons: 72×28px, `Button variant="ghost"`, colored dot per agent identity
- Selected agent: `border: 1px solid var(--accent-cyan)`, `bg: var(--accent-dim-blue)`
- Radio buttons: Custom 24px rows, selected = `2px solid var(--accent-blue)` left border
- Prompt: `Input` component with `label="PROMPT"`, autoFocus
- CREATE button: disabled until agent + prompt filled
- On submit: `pane-card-enter 250ms linear` on the new card in dashboard

### 3.6 MergeWorkflowModal

**File**: `components/dmux/MergeWorkflowModal.tsx`

Uses `Modal` (max-width 600px). Phased progress visualization.

```
+----------------------------------------------------------+
| MERGE: feature-auth → main                          [×]  |
+----------------------------------------------------------+
| PHASE PROGRESS                                           |
| [========>-----------] VALIDATING...               34%   |
+----------------------------------------------------------+
| VALIDATION STEPS                                         |
| ✓  Branch has commits to merge                           |
| ✓  Main branch is clean                                  |
| ◐  Checking worktree status...                           |
| —  Merge execution                                       |
| —  Cleanup                                               |
+----------------------------------------------------------+
| ISSUES (if any)                                          |
| [!] WORKTREE UNCOMMITTED — 3 files changed               |
|     src/auth.ts, src/db.ts, tests/auth.test.ts           |
|     [STASH & CONTINUE]  [ABORT]                          |
+----------------------------------------------------------+
|                                         [CANCEL MERGE]   |
+----------------------------------------------------------+
```

**Progress bar**: 100% width, 8px tall, `--bg-void` bg, `1px solid var(--border-subtle)` border
- Fill colors by phase: validating=cyan, checking=amber, merging=green, cleaning=blue, done=green (static), error=red (static)
- Uses `exec-progress 1.2s linear infinite` during active phases

**Validation steps**: 24px per row
- Complete: `✓` in `--accent-green`
- In-progress: `◐` in `--accent-amber` + `cursor-blink` animation
- Pending: `—` in `--text-ghost`
- Failed: `✕` in `--accent-red` + `error-shake 200ms`

**Issue blocks**: `AlertBox` with severity mapping:
- `nothing-to-merge` → `severity="info"`
- `main-dirty` → `severity="warning"`
- `worktree-uncommitted` → `severity="warning"`
- `merge-conflict` → `severity="critical"`
- Staggered entrance: `AnimationWrapper delay={60 * index} type="slide-up"`

**Success result** (shown in-card after modal closes, 3 seconds):
```
+------------------------------------------------------------------+
| [stamp] ✓ MERGE COMPLETE                                        |
| feature-auth → main  [3 commits, 7 files]  0.8s                 |
+------------------------------------------------------------------+
```
- Green left border + `scan-bar-success` sweep
- Text: `stamp 100ms linear`
- Card: `data-pulse 200ms`

**Failure result**:
- Red left border
- `merge-conflict-shake 300ms`
- `AlertBox severity="critical"`

### 3.7 MergeProgressStrip (inline, bottom of dashboard)

**File**: `components/dmux/MergeProgressStrip.tsx`

20px, `--bg-surface`, `1px solid var(--border-subtle)` top border. Follows `StatusStrip.tsx` pattern.

```
| MERGE: feature-auth → main  [=======>----]  MERGING  67%   [×] |
```

- 9px font, UPPERCASE, tabular-nums
- Inline progress: 80px wide, 4px tall, linear fill

### 3.8 AgentSettingsPanel (SETTINGS tab)

**File**: `components/dmux/AgentSettingsPanel.tsx`

Sectioned form using `MetricRow`-style layout. Each section header uses `.diag-section-header` class from `viz.css`.

```
+------------------------------------------------------------------+
| AGENT DEFAULTS                                                   |
|  DEFAULT AGENT    [Select: claude  ▾]                            |
|  PERMISSION MODE  [Select: ask     ▾]                            |
|  AUTOPILOT        [Toggle: OFF]                                  |
+------------------------------------------------------------------+
| GIT CONFIGURATION                                                |
|  BASE BRANCH      [Input: main          ]                        |
|  BRANCH PREFIX    [Select: feat/ ▾]                              |
+------------------------------------------------------------------+
| PANE DIMENSIONS                                                  |
|  MIN WIDTH        [Input: 80 ]  cols                             |
|  MAX WIDTH        [Input: 200]  cols                             |
+------------------------------------------------------------------+
| ENABLED AGENTS (11)                                              |
|  [×] claude  [×] codex  [×] gemini  [ ] cline  [×] qwen        |
|  [ ] amp     [ ] pi     [×] cursor  [×] copilot [ ] crush       |
|  [×] opencode                                                    |
+------------------------------------------------------------------+
| TMUX HOOKS                                                       |
|  USE HOOKS        [Toggle: ON]                                   |
+------------------------------------------------------------------+
```

- Each row: 24px, label (100px) + input right-aligned
- Toggles: 28×14px, no rounded corners; ON = `--accent-green` track, OFF = `--bg-hover`
- Agent checkboxes: 14×14px; checked = `--accent-cyan` fill
- Section entrance: `AnimationWrapper delay={sectionIndex * 60} type="fade"`

### 3.9 HookManagementPanel (HOOKS tab)

**File**: `components/dmux/HookManagementPanel.tsx`

Two sections: definitions + execution history.

```
+------------------------------------------------------------------+
| HOOK DEFINITIONS (11)                                            |
+------------------------------------------------------------------+
|  before_pane_create    ~/hooks/before_pane.sh     [EDIT] [TEST]  |
|  pane_created          ~/hooks/pane_created.sh    [EDIT] [TEST]  |
|  worktree_created      (not configured)           [ADD]          |
|  pre_merge             ~/hooks/pre_merge.sh       [EDIT] [TEST]  |
|  ...                                                             |
+------------------------------------------------------------------+
| RECENT EXECUTIONS (last 20)                                      |
+------------------------------------------------------------------+
|  ✓ post_merge      0.3s  exit:0   2m ago                        |
|  ✕ pre_merge       1.2s  exit:1   5m ago                        |
|  ✓ pane_created    0.1s  exit:0   8m ago                        |
+------------------------------------------------------------------+
```

- Hook name: `--text-primary`, path: `--text-tertiary`, "(not configured)": `--text-ghost` italic
- Execution rows: ✓ = green, ✕ = red, duration in tabular-nums, relative timestamp right-aligned
- Row entrance: `AnimationWrapper delay={index * 80} type="slide-right"`
- Live execution: `hook-exec-pulse 400ms` on the active hook row
- Click to expand: shows stdout/stderr in `.raw-output` formatted block

### 3.10 AgentLogViewer (modal)

**File**: `components/dmux/AgentLogViewer.tsx`

Modal (500px max-width). Follows `LogStreamPanel` patterns.

```
+------------------------------------------------------------------+
| AGENT LOG: claude/feature-auth                              [×]  |
+------------------------------------------------------------------+
| [FILTER: ________] [LEVEL: ALL ▾] [AUTO-SCROLL: ON]             |
+------------------------------------------------------------------+
| 14:23:01 INFO  Agent started on branch feature-auth              |
| 14:23:05 INFO  Analyzing codebase structure...                   |
| 14:23:12 WARN  Large file detected: bundle.js (2.3MB)           |
| 14:24:01 INFO  [STATUS: WORKING] Implementing JWT auth           |
| 14:25:01 WARN  [OPTIONS] Should I modify the schema?             |
+------------------------------------------------------------------+
```

- Each line: `line-reveal 60ms linear` entrance (from `globals.css:389`)
- Level colors: INFO=`--accent-green`, WARN=`--accent-amber`, ERROR=`--accent-red`, DEBUG=`--text-ghost`
- Status change lines: `--accent-cyan`
- Auto-scroll toggle: keeps viewport pinned to bottom

### 3.11 WorktreeTree (alternate view)

**File**: `components/dmux/WorktreeTree.tsx`

Collapsible tree following `TmuxSessionPanel`'s server/session tree pattern exactly:

```
▼ WORKTREE PANES [7]
   feature-auth       claude    [WORKING ●]    00:12:34
   test-suite         codex     [IDLE ○]       00:45:12
   docs-update        gemini    [WAITING ◆]    00:03:21
   ...

▼ SHELL PANES [4]
   debug-shell        (none)    ATTACHED       00:01:45
   build-monitor      (none)    ATTACHED       02:13:00
```

- Group header: 24px, toggle arrow `▶`/`▼`, count badge
- Child rows: 24px, indented 24px, `section-row-fadein 80ms linear` on expand

### 3.12 KebabMenu (⋮ dropdown)

**File**: `components/dmux/KebabMenu.tsx`

```
+----------------------------+
| VIEW                 Alt+V |
| MERGE                Alt+M |
| RENAME               Alt+R |
| DUPLICATE            Alt+D |
| COPY PATH            Alt+C |
| OPEN IN EDITOR       Alt+E |
| TOGGLE AUTOPILOT     Alt+A |
| ATTACH AGENT         Alt+G |
| ─────────────────────────  |
| CLOSE           Ctrl+Alt+W |
+----------------------------+
```

- Container: `--bg-raised`, `1px solid var(--border-strong)`, absolute positioned below trigger
- Items: 24px rows, hover `--bg-hover`, CLOSE item in `--accent-red`
- Entrance: `hub-entrance 200ms linear`
- Exit: `hub-exit 150ms linear`

---

## 4. Color System

### 4.1 Agent Identity Colors (`agent-colors.ts`)

```typescript
export const AGENT_COLORS: Record<AgentId, { primary: string; dim: string; label: string }> = {
  claude:   { primary: 'var(--accent-cyan)',   dim: 'var(--accent-dim-blue)',  label: 'CLD' },
  opencode: { primary: 'var(--accent-green)',  dim: 'var(--accent-dim-green)', label: 'OPC' },
  codex:    { primary: 'var(--accent-amber)',  dim: 'var(--accent-dim-amber)', label: 'CDX' },
  cline:    { primary: 'var(--accent-blue)',   dim: 'var(--accent-dim-blue)',  label: 'CLN' },
  gemini:   { primary: 'var(--accent-purple)', dim: 'rgba(188,140,255,0.12)', label: 'GEM' },
  qwen:     { primary: 'var(--accent-green)',  dim: 'var(--accent-dim-green)', label: 'QWN' },
  amp:      { primary: 'var(--accent-red)',    dim: 'var(--accent-dim-red)',   label: 'AMP' },
  pi:       { primary: 'var(--accent-amber)',  dim: 'var(--accent-dim-amber)', label: 'PI'  },
  cursor:   { primary: 'var(--accent-cyan)',   dim: 'var(--accent-dim-blue)',  label: 'CUR' },
  copilot:  { primary: 'var(--accent-blue)',   dim: 'var(--accent-dim-blue)',  label: 'COP' },
  crush:    { primary: 'var(--accent-red)',    dim: 'var(--accent-dim-red)',   label: 'CRU' },
}
```

### 4.2 Status Colors

| Status | Color | Use |
|---|---|---|
| idle | `--text-tertiary` (#555) | Card border, dot, label |
| analyzing | `--accent-cyan` (#00d4ff) | Card border, dot, scan element |
| working | `--accent-green` (#00ff41) | Card border, dot, label |
| waiting | `--accent-amber` (#ffaa00) | Card border, dot, options highlight |

### 4.3 Merge Phase Colors

| Phase | Color |
|---|---|
| validating | `--accent-cyan` |
| checking | `--accent-amber` |
| merging | `--accent-green` |
| cleaning | `--accent-blue` |
| done | `--accent-green` (static) |
| error | `--accent-red` (static) |

### 4.4 Test/Dev Colors

| Status | Color | Animation |
|---|---|---|
| test:running | `--accent-amber` | `preset-running 800ms` |
| test:pass | `--accent-green` | `stamp 100ms` |
| test:fail | `--accent-red` | `error-shake 200ms` |
| dev:starting | `--accent-amber` | `cursor-blink 530ms` |
| dev:running | `--accent-cyan` | `heartbeat 2s` |
| dev:error | `--accent-red` | `critical-flash 800ms` |

---

## 5. Animation Specifications

### 5.1 New Keyframes (add to `globals.css`)

```css
/* ── AGENT STATUS ──────────────────────────────────── */

@keyframes agent-analyzing-sweep {
  0%   { left: 0; opacity: 0.3; }
  100% { left: 100%; opacity: 0; }
}

@keyframes agent-working-border {
  0%, 100% { border-left-color: var(--accent-green); }
  50%      { border-left-color: var(--accent-dim-green); }
}

@keyframes agent-waiting-pulse {
  0%, 100% { background-color: transparent; }
  50%      { background-color: var(--accent-dim-amber); }
}

/* ── MERGE WORKFLOW ────────────────────────────────── */

@keyframes merge-phase-sweep {
  0%   { left: 0; opacity: 0.4; background: var(--phase-color); }
  100% { left: 100%; opacity: 0; background: var(--phase-color); }
}

@keyframes merge-success-stamp {
  from { transform: scale(1.5); opacity: 0; }
  to   { transform: scale(1); opacity: 1; }
}

@keyframes merge-conflict-shake {
  0%, 100% { transform: translateX(0); }
  20%      { transform: translateX(-3px); }
  40%      { transform: translateX(3px); }
  60%      { transform: translateX(-2px); }
  80%      { transform: translateX(2px); }
}

/* ── PANE LIFECYCLE ────────────────────────────────── */

@keyframes pane-card-enter {
  from { opacity: 0; transform: translateY(8px); }
  to   { opacity: 1; transform: translateY(0); }
}

@keyframes pane-card-exit {
  from { opacity: 1; max-height: 120px; }
  to   { opacity: 0; max-height: 0; }
}

/* ── AUTOPILOT ─────────────────────────────────────── */

@keyframes autopilot-glow {
  0%, 100% { box-shadow: 0 0 0 0 var(--accent-cyan); }
  50%      { box-shadow: 0 0 4px 1px var(--accent-cyan); }
}

/* ── HOOKS ─────────────────────────────────────────── */

@keyframes hook-exec-pulse {
  0%   { border-left-color: var(--accent-amber); }
  100% { border-left-color: transparent; }
}
```

### 5.2 CSS Classes

```css
.agent-analyzing-sweep  { animation: agent-analyzing-sweep 1.5s linear infinite; }
.agent-working-border   { animation: agent-working-border 2s linear infinite; }
.agent-waiting-pulse    { animation: agent-waiting-pulse 1.5s step-end infinite; }
.merge-phase-sweep      { animation: merge-phase-sweep 400ms linear forwards; }
.merge-success-stamp    { animation: merge-success-stamp 200ms linear forwards; }
.merge-conflict-shake   { animation: merge-conflict-shake 300ms linear; }
.pane-card-enter        { animation: pane-card-enter 250ms linear forwards; }
.pane-card-exit         { animation: pane-card-exit 200ms linear forwards; }
.autopilot-glow         { animation: autopilot-glow 2s linear infinite; }
.hook-exec-pulse        { animation: hook-exec-pulse 400ms linear forwards; }
```

### 5.3 Animation Timing Rules (per existing spec)

- **Timing function**: `linear` or `step-end` only (NEVER ease-in-out)
- **Interactions**: 50-300ms
- **Loops**: 800ms-3s
- **Section stagger**: 60ms increments
- **Row stagger**: 80ms increments
- **All cards**: Use `AnimationWrapper` with progressive delays

### 5.4 Status Transition Animation Matrix

| From → To | Visual Effect |
|---|---|
| idle → analyzing | Cyan sweep starts (1.5s loop), left border fades to cyan |
| idle → working | Green border-heartbeat starts, `row-state-flash` green |
| analyzing → working | Sweep stops, green pulse starts, `scan-bar-success` sweep |
| working → waiting | Amber attention pulse starts, options row slides in (`diag-slide-up`) |
| waiting → working | Options row fades, green border resumes |
| working → idle | Border fades to transparent, dim green `row-state-flash` |
| * → error | `error-shake 200ms`, red flash overlay |

### 5.5 Connect-All / Disconnect-All Style Animations

The existing connection animations are reused and extended for dmux bulk operations:

**"Launch All Agents"** (bulk pane creation):
1. Each card enters with `pane-card-enter 250ms` staggered by 80ms
2. After all created, a `scan-bar-success` sweep runs across the entire dashboard container
3. Summary strip counters animate with `metric-update` (cyan flash → primary)

**"Merge All Ready"** (bulk merge):
1. `MergeProgressStrip` appears with `alert-banner-slide 150ms`
2. Each pane being merged gets `agent-analyzing-sweep` during its turn
3. Completed merges flash `merge-success-stamp` + card gets `scan-bar-success`
4. Failed merges trigger `merge-conflict-shake` + `error-shake`
5. Strip progress bar uses `exec-progress` during active merging

**"Kill All Idle"** (bulk close):
1. All targeted cards flash `row-state-flash` with `--flash-color: var(--accent-dim-red)`
2. Cards exit with `pane-card-exit 200ms` staggered by 60ms
3. Summary strip counters update with `metric-update`

---

## 6. Keyboard Shortcuts

### 6.1 Global (add to KeyboardManager)

| Key | Action |
|---|---|
| `Ctrl+Shift+A` | Switch to AGENTS tab in Panel #2 |
| `Ctrl+Shift+N` | Open PaneCreationModal |

### 6.2 Panel-Scoped (AGENTS tab active)

| Key | Action |
|---|---|
| `j` / `↓` | Select next pane |
| `k` / `↑` | Select previous pane |
| `Enter` | View selected pane (jump to tmux pane) |
| `m` | Merge selected pane |
| `r` | Rename selected pane |
| `d` | Duplicate selected pane |
| `c` | Copy worktree path |
| `a` | Toggle autopilot |
| `x` | Close pane (with confirmation) |
| `n` | New agent pane |
| `t` | New terminal pane |
| `s` | Switch to SETTINGS tab |
| `h` | Switch to HOOKS tab |
| `l` | Open log viewer for selected pane |
| `1`-`9` | Quick-select pane by index |
| `?` | Show ShortcutOverlay |
| `Escape` | Deselect / close modal |

### 6.3 ShortcutOverlay

Full-screen overlay (`max-width: 400px`), same backdrop as CommandHub, triggered by `?`.

---

## 7. Integration Touchpoints

### 7.1 PanelWorkspace.tsx

```diff
- import { TmuxSessionPanel } from '@/components/panels'
+ import { AgentSessionPanel } from '@/components/panels/AgentSessionPanel'

  const PANEL_COMPONENTS: Record<PanelId, React.FC> = {
    1: SSHConnectionsView,
-   2: TmuxSessionPanel,
+   2: AgentSessionPanel,
```

### 7.2 StatusStrip.tsx Extension

Add agent summary counters after existing server health blocks:

```
| AGT:11  WRK:4  WAIT:2  AP:3 |
```

Same 9px, monospace, UPPERCASE, tabular-nums styling.

### 7.3 CommandHub Extension

Add `AGT` category to `HubSidebar.tsx`:
```typescript
{ key: 'AGT', icon: '⚙', label: 'AGT' }
```

Commands in AGT category:
- New Pane (Worktree)
- New Pane (Shell)
- Merge Selected
- Toggle Autopilot All
- Refresh Agent Status
- Kill All Idle Panes

### 7.4 Navigation TabBar

Tab 2 label update: `TMUX` → `AGENTS`

---

## 8. Implementation Sequence

### Phase 1: Foundation [COMPLETE]
1. ~~Create `dmux-store.ts` with all types and Zustand store~~
2. ~~Create `AgentSessionPanel.tsx` with internal tab bar~~
3. ~~Create `AgentStatusIndicator.tsx`~~
4. ~~Create `agent-colors.ts` and `dmux-thresholds.ts`~~
5. ~~Update `PanelWorkspace.tsx` to register AgentSessionPanel~~

### Phase 2: Core Views [COMPLETE]
6. ~~Create `AgentCard.tsx` — multi-row card modeled on ServerCard.tsx~~
7. ~~Create `AgentDashboard.tsx` — summary strip + responsive card grid + view toggle + filter/sort~~
8. ~~Create `WorktreeTree.tsx` — collapsible tree grouped by pane type~~
9. ~~ProjectSwitcher deferred (project select already in AgentSessionPanel tab bar)~~
10. ~~Update `AgentSessionPanel.tsx` — replaced placeholder with real `AgentDashboard`~~
11. ~~Add Phase 2 CSS keyframes to `globals.css`~~

### Phase 3: Actions & Modals [COMPLETE]
12. ~~Create `PaneCreationModal.tsx`~~
13. ~~Create `KebabMenu.tsx`~~
14. ~~Create `AutopilotToggle.tsx`~~
15. ~~Create `AgentLogViewer.tsx`~~
16. ~~Wire Phase 3 into AgentCard + AgentSessionPanel~~
17. ~~TypeScript verification — 0 errors~~

### Phase 4: Merge Workflow [COMPLETE]
18. ~~Create `MergeWorkflowModal.tsx`~~
19. ~~Create `MergeProgressStrip.tsx`~~
20. ~~Add merge keyframes to `globals.css`~~
21. ~~Wire into AgentDashboard~~
22. ~~TypeScript verification — 0 errors~~

### Phase 5: Settings & Hooks [COMPLETE]
23. ~~Create `AgentSettingsPanel.tsx`~~
24. ~~Create `HookManagementPanel.tsx`~~
25. ~~Wire into `AgentSessionPanel.tsx` — replaced placeholders~~
26. ~~TypeScript verification — 0 errors~~

### Phase 6: Integration & Polish [COMPLETE]

**Step 27**: Extend `StatusStrip.tsx` with agent counters
- File: `src/renderer/src/components/ssh/v2/StatusStrip.tsx`
- Import `useDmuxStore` from `@/stores/dmux-store`
- Add agent counts after the existing ALERTS span, before the closing `</span>`
- Add a separator `<span style={separatorStyle} />` then agent counters:
  `AGT:{total}  WRK:{working}  WAIT:{waiting}  AP:{autopilot}`
- Colors: WRK in `--accent-green`, WAIT in `--accent-amber`, AP in `--accent-cyan`, AGT in `--text-ghost`
- Same 9px monospace UPPERCASE tabular-nums styling as existing content

**Step 28**: Update NavigationBar tab label
- File: `src/renderer/src/components/navigation/NavigationBar.tsx`
- Change TABS entry for id 2: `shortName: 'TMUX'` → `shortName: 'AGENTS'`
- Add agent count badge (like existing PROC/LOG badges):
  - In `useTabBadges()`, add `useDmuxStore` import
  - Read `agentCounts()` from dmux store
  - Badge for panel 2: show working count with green dot when > 0, waiting count with amber dot

**Step 29**: Extend CommandHub with AGT category
- File: `src/renderer/src/components/ssh/hub/HubSidebar.tsx`
  - Add to `HUB_CATEGORIES` array: `{ key: 'AGT', icon: '\u2699', label: 'AGT' }`
- File: `src/renderer/src/components/ssh/CommandHub.tsx`
  - Import `useDmuxStore` from `@/stores/dmux-store`
  - In the `counts` memo, add AGT count (6 agent commands)
  - In the filtered items logic, handle `activeCategory === 'AGT'` — render agent action buttons
  - Create `HubAgentActions` inline component with 6 action cards:
    1. New Pane (Worktree)
    2. New Pane (Shell)
    3. Merge Selected
    4. Toggle Autopilot All
    5. Refresh Agent Status
    6. Kill All Idle Panes
  - Each action card follows HubCommandCard styling: 24px height, hover bg, action label, shortcut hint

**Step 30**: Create `ShortcutOverlay.tsx`
- File: `src/renderer/src/components/dmux/ShortcutOverlay.tsx`
- Full-screen overlay (same backdrop as CommandHub: rgba(0,0,0,0.85) + blur)
- Max-width 400px centered panel
- Title: "KEYBOARD SHORTCUTS"
- Sections: GLOBAL, AGENTS TAB, MERGE
- Each row: 24px, action label left + key combo right in `--text-ghost`
- `hub-entrance`/`hub-exit` animations
- Escape to close
- Triggered by `?` key when AGENTS tab is focused

**Step 31**: Register keyboard shortcuts in `KeyboardManager.tsx`
- File: `src/renderer/src/components/system/KeyboardManager.tsx`
- Import `useDmuxStore` and `useNavigationStore`
- Add 2 new global shortcuts to the `shortcuts` useMemo array:
  - `Ctrl+Shift+A`: Switch to AGENTS tab (panel 2) via `setFocusedPanel(2)`
  - `Ctrl+Shift+N`: Open PaneCreationModal (need a flag in dmux store or app store)

**Step 32**: TypeScript verification — `npx tsc --noEmit --project tsconfig.web.json`

---

## 9. Verification

### Manual Testing
1. Navigate to Panel #2 — verify 4 tabs (SESSIONS, AGENTS, SETTINGS, HOOKS)
2. SESSIONS tab — verify existing tmux functionality is preserved
3. AGENTS tab — verify card grid renders with correct responsive breakpoints
4. Create a new pane — verify modal flow and card entrance animation
5. Trigger merge — verify phased progress visualization and success/failure animations
6. Toggle autopilot — verify glow animation and state change
7. Switch projects — verify crossfade animation and card re-entrance
8. Press `?` — verify shortcuts overlay appears
9. Check StatusStrip — verify agent counters appear
10. Open CommandHub `Ctrl+K` — verify AGT category with agent commands
11. Resize panel — verify responsive grid (1/2/3 column breakpoints)
12. Test all keyboard shortcuts from section 6

### Animation Verification
- Idle pane: breathing dot, transparent border
- Working pane: green heartbeat dot, green border-heartbeat
- Analyzing pane: cyan blinking dot, scan-bar sweep
- Waiting pane: amber flashing dot, amber attention pulse, options row visible
- Merge success: scan-bar-success sweep, stamp animation, green flash
- Merge failure: shake animation, red alert box
- Pane creation: slide-up entrance with stagger
- Pane deletion: slide-out exit with stagger
- Bulk operations: connect-all style staggered effects

### Critical File Paths
- `src/renderer/src/components/navigation/PanelWorkspace.tsx` — Panel registry swap
- `src/renderer/src/styles/globals.css` — All new keyframes
- `src/renderer/src/components/ssh/v2/ServerCard.tsx` — Template for AgentCard
- `src/renderer/src/stores/ssh-store.ts` — Pattern for dmux-store
- `src/renderer/src/components/shared/viz/AnimationWrapper.tsx` — Staggered entrance HOC
- `src/renderer/src/utils/thresholds.ts` — Pattern for dmux-thresholds
