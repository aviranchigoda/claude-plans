# UI SPECIFICATION: Agentic Processes — Claude-Code-Tools Integration

## Context

**Problem:** The Claude-Code-Tools suite (`aichat` CLI, v1.10.7) provides critical session search, management, and optimization capabilities for Claude Code and OpenAI Codex conversations. This tooling is used extremely frequently across all enterprise workflows but currently lives as a standalone CLI — disconnected from the mission-control dashboard where all operational tooling is centralized.

**Objective:** Merge the full Claude-Code-Tools feature set into the ssh-session-control Electron dashboard via a renamed and expanded **Panel 3: AGENTIC PROCESSES**. The integration must surface every `aichat` command as a high-quality, interactive data display — prioritizing (1) most useful information representation, (2) aesthetic alignment with the industrial mission-control design language, and (3) maximum specification detail for implementation fidelity. Coordinated animations matching connect-all/disconnect-all patterns are required for batch operations.

**Scope:** Panel 3 rename from "CLAUDE PROCESSES" → "AGENTIC PROCESSES", internal tab system with 5 sub-views, new Zustand store slice, Electron IPC bridge to `aichat` CLI, 12+ new CSS keyframes, 15+ command palette entries, and full keyboard navigation.

---

## 1. ARCHITECTURE OVERVIEW

### 1.1 Panel Strategy: Expand Panel 3 With Internal Tabs

The 3×3 grid (`PanelId = 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9`) remains unchanged. Panel 3 transforms from a single-purpose process monitor into a multi-tab container — following the exact precedent of Panel 2 (`AgentSessionPanel`) which houses SESSIONS | AGENTS | SETTINGS | HOOKS.

```
PANEL 3: AGENTIC PROCESSES
├── Tab: PROCESSES   — Existing ClaudeProcessPanel (preserved verbatim)
├── Tab: SESSIONS    — Session search, browse, and filter (aichat search)
├── Tab: DETAIL      — Session metadata, lineage, message preview (contextual)
├── Tab: TOOLS       — Session actions: trim, smart-trim, rollover, export, query
└── Tab: INDEX       — Index management: build, clear, stats, reconciliation
```

### 1.2 Rename Touchpoints

| File | Change |
|------|--------|
| `src/renderer/src/components/navigation/HomeScreen.tsx` line 45 | `name: 'CLAUDE PROCESSES'` → `name: 'AGENTIC PROCESSES'` |
| `src/renderer/src/components/navigation/NavigationBar.tsx` line 19 | `{ id: 3, shortName: 'PROC' }` → `{ id: 3, shortName: 'AGENT' }` |
| `src/renderer/src/components/navigation/PanelWorkspace.tsx` line 106 | `3: ClaudeProcessPanel` → `3: AgenticProcessesPanel` |

### 1.3 Component Hierarchy

```
AgenticProcessesPanel (new, replaces ClaudeProcessPanel at Panel 3 slot)
│
├── Internal Tab Bar (24px, bg-surface, matching AgentSessionPanel pattern)
│   ├── PROCESSES   (Ctrl+1)
│   ├── SESSIONS    (Ctrl+2)
│   ├── DETAIL      (Ctrl+3)  — ghost text when no session selected
│   ├── TOOLS       (Ctrl+4)  — ghost text when no session selected
│   └── INDEX       (Ctrl+5)
│
├── [PROCESSES tab] ─── ClaudeProcessPanel (existing, unmodified)
│
├── [SESSIONS tab] ─── SessionSearchView
│   ├── SessionSearchBar (24px)
│   ├── SessionFilterBar (24px, collapsible)
│   ├── SessionResultsTable (flex-1, scrollable)
│   └── SessionStatusFooter (20px)
│
├── [DETAIL tab] ─── SessionDetailView (requires selectedSessionId)
│   ├── SessionBreadcrumb (20px)
│   ├── SessionInfoCard (key-value metadata, left 60%)
│   ├── SessionMessagePreview (collapsible)
│   ├── SessionLineageChain (right 40%, embedded)
│   └── QuickActionsRow (inline buttons)
│
├── [TOOLS tab] ─── SessionActionsView (requires selectedSessionId)
│   ├── SessionActionGrid (2×3 action tiles)
│   ├── SessionQueryPanel (full-width input + result)
│   └── ActionProgressStrip (2px animated bar)
│
└── [INDEX tab] ─── IndexManagementView
    ├── IndexStatsCard (gauges + key-value)
    ├── AgentBreakdownChart (claude vs codex)
    ├── TopProjectsTable (top 10 by session count)
    └── IndexActionButtons (BUILD, CLEAR, PRUNE)
```

### 1.4 New Files To Create

```
src/renderer/src/
  components/
    panels/
      AgenticProcessesPanel.tsx          # Tab container (follows AgentSessionPanel pattern)
    aichat/
      SessionSearchView.tsx              # SESSIONS tab root
      SessionSearchBar.tsx               # Search input + agent toggle + sort toggle
      SessionFilterBar.tsx               # Collapsible filter row
      SessionResultsTable.tsx            # Sortable table of search results
      SessionStatusFooter.tsx            # Result count + latency
      SessionDetailView.tsx              # DETAIL tab root
      SessionInfoCard.tsx                # Key-value metadata display
      SessionMessagePreview.tsx          # First/last message collapsible
      SessionLineageChain.tsx            # Vertical lineage visualization
      SessionActionsView.tsx             # TOOLS tab root
      SessionActionGrid.tsx              # 2×3 action tile grid
      SessionQueryPanel.tsx              # Query input + streaming result
      IndexManagementView.tsx            # INDEX tab root
      IndexStatsCard.tsx                 # Gauges and stats
  stores/
    aichat-store.ts                      # Zustand store for all aichat state
src/main/ipc/
  aichat.ipc.ts                          # IPC handlers bridging to aichat CLI
```

---

## 2. DATA MODELS

### 2.1 Session Search Result

Sourced from `aichat search --json`. Each line of JSONL output produces one record.

```typescript
interface AichatSession {
  session_id: string            // UUID, e.g. "abc123-def456-..."
  agent: 'claude' | 'codex'    // Agent type
  project: string               // Directory name, e.g. "ssh-session-control"
  branch: string | null         // Git branch, e.g. "main"
  cwd: string | null            // Full working directory path
  lines: number                 // Total JSONL line count
  created: string               // ISO timestamp
  modified: string              // ISO timestamp
  first_user_msg_content: string // First user message (preview)
  last_msg_content: string      // Last message (preview)
  derivation_type: string       // "" | "trimmed" | "continued"
  is_sidechain: string          // "true" | "false"
  custom_title: string          // From /rename command
  export_path: string           // Full file path
  snippet: string               // Search snippet with context
  score: number                 // Tantivy relevance score (recency-adjusted)
  claude_home: string           // Source home directory
}
```

### 2.2 Session Detail

Sourced from `aichat info SESSION_ID`.

```typescript
interface SessionDetail {
  session_id: string
  agent: string
  custom_title: string
  file_path: string
  project: string
  cwd: string
  created: string
  modified: string
  file_size_bytes: number
  line_count: number
  user_message_count: number
  export_path: string
  lineage: LineageNode[]
}
```

### 2.3 Lineage Node

```typescript
interface LineageNode {
  session_file: string                                      // Filename only
  derivation_type: 'original' | 'trimmed' | 'continued' | 'unknown'
  exported_file: string | null
}
```

### 2.4 Index Statistics

Sourced from `aichat index-stats`.

```typescript
interface IndexStats {
  total_sessions: number
  total_exports: number
  index_size_bytes: number
  last_built: string            // ISO timestamp
  claude_count: number
  codex_count: number
  top_projects: Array<{ path: string; count: number }>
}
```

### 2.5 Search Filters

```typescript
interface SearchFilters {
  query: string
  agent: 'claude' | 'codex' | 'all'
  after: string | null          // Date string (YYYYMMDD, MM/DD/YY, etc.)
  before: string | null
  min_lines: number | null
  live_only: boolean
  no_trimmed: boolean
  no_rollover: boolean
  sub_agent: boolean
  global_search: boolean
  sort_by: 'relevance' | 'time'
}
```

### 2.6 Action Progress

```typescript
interface ActionProgress {
  action: string                // 'trim' | 'smart-trim' | 'rollover' | 'export' | 'query' | 'build-index'
  phase: 'idle' | 'running' | 'complete' | 'error'
  progress: number              // 0-100
  detail: string                // Status text, e.g. "TRIMMING 234/350 MESSAGES"
  result: string | null         // Completion message or error
}
```

---

## 3. HOME SCREEN CARD (Panel 3)

### 3.1 Updated Glyph

```typescript
{
  id: 3,
  name: 'AGENTIC PROCESSES',
  glyph: [
    '>_ search...     ',
    'CLD  proj-a   3d ',
    'CDX  proj-b   1h ',
    'CLD  proj-c   5m ',
    '  ▁▂▃▄▅▆▇█▆▅▃ 7d',
  ],
}
```

- Line 1: Search motif in `--text-tertiary`
- Lines 2-4: Three most recent sessions showing agent badge, project, relative time
- Line 5: 7-day activity sparkline using Unicode blocks (reuse `UnicodeSparkline` pattern)

### 3.2 Updated Live Status

```typescript
// Card 3 — AGENTIC PROCESSES (was "CLAUDE PROCESSES")
const allProcs = Object.values(processes).flat()
const sessionCount = aichatStore.sessions.length  // from aichat-store
const procStatus = `${allProcs.length} proc  ${sessionCount} sess`
```

### 3.3 Updated Badge (NavigationBar)

```typescript
// Panel 3 badge: process count + session indicator
const agentBadge = (
  <span style={{ marginLeft: '4px' }}>
    {allProcs.length > 0 && <span>{allProcs.length}</span>}
    <span style={{ color: 'var(--accent-cyan)', marginLeft: '2px' }}>S</span>
  </span>
)
```

---

## 4. TAB CONTAINER: AgenticProcessesPanel

### 4.1 Structure

Follows `AgentSessionPanel.tsx` exactly. File: `src/renderer/src/components/panels/AgenticProcessesPanel.tsx`

```typescript
type TabId = 'processes' | 'sessions' | 'detail' | 'tools' | 'index'

const TABS: TabDef[] = [
  { id: 'processes', label: 'PROCESSES', hotkey: 'Ctrl+1' },
  { id: 'sessions',  label: 'SESSIONS',  hotkey: 'Ctrl+2' },
  { id: 'detail',    label: 'DETAIL',    hotkey: 'Ctrl+3' },
  { id: 'tools',     label: 'TOOLS',     hotkey: 'Ctrl+4' },
  { id: 'index',     label: 'INDEX',     hotkey: 'Ctrl+5' },
]

const TAB_CONTENT: Record<TabId, React.FC> = {
  processes: ClaudeProcessPanel,    // Existing, preserved verbatim
  sessions:  SessionSearchView,
  detail:    SessionDetailView,
  tools:     SessionActionsView,
  index:     IndexManagementView,
}
```

### 4.2 Tab Bar Styling

Exact reuse of `AgentSessionPanel` styles:

- **Height:** 24px, `minHeight: 24px`, `flexShrink: 0`
- **Background:** `var(--bg-surface)` (#111111)
- **Border-bottom:** `1px solid var(--border-subtle)` (#1a1a1a)
- **Tab button base:** 24px height, padding `0 8px`, `var(--text-xs)` (10px), UPPERCASE, `letter-spacing: 0.1em`, `transition: all 50ms linear`
- **Inactive tab:** `backgroundColor: transparent`, `color: var(--text-tertiary)`, `borderTop: 2px solid transparent`
- **Active tab:** `backgroundColor: var(--bg-active)`, `color: var(--text-primary)`, `borderTop: 2px solid var(--accent-blue)`
- **Contextual tabs (DETAIL, TOOLS):** When `selectedSessionId === null`, label renders in `var(--text-ghost)` (#333333) and click is a no-op

### 4.3 Tab Keyboard Shortcuts

`Ctrl+1` through `Ctrl+5` switch tabs when Panel 3 is focused. Reuses the exact `keydown` handler pattern from `AgentSessionPanel.tsx` lines 72-84.

---

## 5. SESSIONS TAB — Session Search View

### 5.1 Layout

```
+---------------------------------------------------------------------+
| SEARCH BAR (24px)                                                    |
+---------------------------------------------------------------------+
| FILTER BAR (24px, collapsible via ▼/▶ toggle)                       |
+---------------------------------------------------------------------+
|                                                                      |
| RESULTS TABLE (flex-1, scrollable)                                   |
|                                                                      |
|                                                                      |
+---------------------------------------------------------------------+
| STATUS FOOTER (20px)                                                 |
+---------------------------------------------------------------------+
```

### 5.2 Search Bar — `SessionSearchBar`

**Dimensions:** Full width, 24px height
**Background:** `var(--bg-void)` (#000000)
**Border-bottom:** `1px solid var(--border-subtle)`

```
┌────────────────────────────────────────────────────────────────────┐
│ >_ [SEARCH SESSIONS...                    ] ALL CLD CDX │ REL TIME│
└────────────────────────────────────────────────────────────────────┘
```

| Element | Spec |
|---------|------|
| **Prompt prefix** | `>_` in `var(--accent-green)` (#00ff41), 10px font, 10px from left edge |
| **Input field** | `var(--bg-input)` (#0d0d0d), `1px solid var(--border-default)`, `var(--text-primary)` text, placeholder `SEARCH SESSIONS...` in `var(--text-tertiary)` |
| **Focus state** | Border transitions to `var(--accent-cyan)` via `transition: border-color 100ms linear`. Trailing cursor blinks using `cursor-blink` animation (530ms step-end infinite) |
| **Agent toggles** | Three buttons: `ALL` / `CLD` / `CDX`. 22px height, `var(--text-xs)`, UPPERCASE. Active button: `var(--bg-active)` + `var(--text-primary)`. `CLD` active text in `var(--accent-cyan)`. `CDX` active text in `var(--accent-amber)`. Inactive: `var(--text-tertiary)`, transparent bg |
| **Sort toggles** | Two buttons: `REL` / `TIME`. Same styling as agent toggles. Active has `borderTop: 1px solid var(--accent-blue)` |
| **Keyboard** | `/` focuses input. `Enter` executes search. `Escape` clears query |

### 5.3 Filter Bar — `SessionFilterBar`

**Dimensions:** Full width, 24px height (when expanded)
**Background:** `var(--bg-surface)` (#111111)
**Border:** `1px solid var(--border-subtle)` top and bottom
**Toggle:** `▼`/`▶` character at left edge toggles visibility. Default: collapsed.

```
┌────────────────────────────────────────────────────────────────────┐
│ ▼ AFTER:[________] BEFORE:[________] MIN:[___] │LIVE│NO-TRIM│SUB │
└────────────────────────────────────────────────────────────────────┘
```

| Element | Spec |
|---------|------|
| **Date inputs** | `Input` component, 90px width, placeholder format `MM/DD/YY`. Label above in `var(--text-secondary)`, `var(--text-xs)`, UPPERCASE |
| **Min lines input** | `Input` component, 60px width, numeric. Suffix `MSGS` in `var(--text-tertiary)` |
| **Toggle flags** | Ghost buttons, 24px height. Each toggles independently: `LIVE` (active: `var(--accent-green)` text + `var(--accent-dim-green)` bg), `NO-TRIM` (active: `var(--accent-red)` text), `NO-ROLL` (active: `var(--accent-red)` text), `SUB` (active: `var(--accent-amber)` text), `GLOBAL` (active: `var(--accent-blue)` text) |
| **All labels** | `var(--text-xs)` (10px), UPPERCASE, `letter-spacing: 0.1em` |
| **Toggle animation** | `transition: background-color 80ms linear, border-color 80ms linear, color 80ms linear` |

### 5.4 Results Table — `SessionResultsTable`

Reuses the existing `Table` component from `src/renderer/src/components/common/Table.tsx`.

**Columns:**

| Column | Header | Width | Sortable | Rendering |
|--------|--------|-------|----------|-----------|
| agent | `AGT` | 36px | Yes | Agent badge: `CLD` in `var(--accent-cyan)` or `CDX` in `var(--accent-amber)`. `var(--text-xs)` |
| derivation | `TYP` | 40px | Yes | Annotation: empty = hidden, `(t)` for trimmed in `var(--text-tertiary)`, `(r)` for rolled-over in `var(--text-tertiary)`, `(sub)` for sidechain in `var(--accent-amber)` |
| project | `PROJECT` | 140px | Yes | `custom_title` if present (in `var(--accent-cyan)`), else `project` in `var(--text-primary)`. Truncated with ellipsis |
| branch | `BRANCH` | 100px | Yes | Branch name in `var(--accent-cyan)`, truncated. Null: `--` in `var(--text-ghost)` |
| lines | `MSGS` | 50px | Yes | Right-aligned, `tabular-nums`. Color: ≥50 → `var(--text-primary)`, <10 → `var(--text-tertiary)`, else `var(--text-secondary)` |
| modified | `MODIFIED` | 110px | Yes (default ↓) | Format: `MM/DD HH:MM`. Color: `var(--text-secondary)` |
| first_msg | `FIRST USER MSG` | flex-1 | No | Truncated first user message in `var(--text-tertiary)`, `var(--text-xs)`. Max 1 line. Search terms highlighted with `var(--accent-amber)` background |
| score | `SCR` | 40px | Yes | Only visible when query is active. Right-aligned, `tabular-nums`, format `0.00`. Color: >5.0 → `var(--accent-green)`, >2.0 → `var(--text-primary)`, else `var(--text-tertiary)` |

**Row behavior:**
- **Height:** 24px (fixed, per ELECTRON-UI-SPEC)
- **Hover:** `var(--bg-hover)` (#222222)
- **Selected row:** `var(--bg-active)` (#2a2a2a) + `border-left: 2px solid var(--accent-cyan)`
- **Click:** Sets `selectedSessionId` in store → auto-switches to DETAIL tab
- **Row borders:** `1px solid var(--border-subtle)` (#1a1a1a) between rows
- **Sort indicators:** `↑` (asc) / `↓` (desc) / `↕` (unsorted) — in header text

**Empty state:**
```
                    0 RESULTS
         ADJUST FILTERS OR CLEAR SEARCH
```
Centered. `0 RESULTS` in `var(--text-tertiary)`, `var(--text-sm)`. Second line in `var(--text-ghost)`, `var(--text-xs)`. UPPERCASE.

**Loading state:** `scan-bar` animation (see Section 9.1) on the search bar. Table shows `SEARCHING...` centered in `var(--text-tertiary)`.

### 5.5 Status Footer — `SessionStatusFooter`

**Dimensions:** Full width, 20px height
**Background:** `var(--bg-surface)` (#111111)
**Border-top:** `1px solid var(--border-subtle)`

```
342 SESSIONS  │  CLD: 218  CDX: 124  │  INDEX: 1.2M DOCS  │  0.034s
```

- All text: `var(--text-tertiary)`, `var(--text-xs)`, UPPERCASE
- Pipe separators: `│` in `var(--text-ghost)`
- Agent counts: `CLD` in `var(--accent-cyan)`, `CDX` in `var(--accent-amber)`, numbers in `var(--text-tertiary)`
- Latency: `tabular-nums`

---

## 6. DETAIL TAB — Session Detail View

### 6.1 Layout

```
+---------------------------------------------------------------------+
| BREADCRUMB (20px)                                                    |
+-----------------------------------------+---------------------------+
|                                         |                           |
| SESSION METADATA (60%)                  | QUICK ACTIONS (40%)       |
| Key-value pairs                         | Action buttons            |
|                                         |                           |
+-----------------------------------------+---------------------------+
|                                         |                           |
| MESSAGE PREVIEW (collapsible)           | SESSION LINEAGE           |
|                                         | (embedded chain)          |
|                                         |                           |
+-----------------------------------------+---------------------------+
```

### 6.2 Breadcrumb — `SessionBreadcrumb`

**Height:** 20px
**Background:** `var(--bg-surface)` (#111111)

```
SESSIONS > ssh-session-control > abc123-def456
```

- Segments in `var(--text-secondary)`, `>` in `var(--text-tertiary)`
- Last segment (session ID, first 12 chars) in `var(--text-primary)`
- If `custom_title` exists: shown after ID in `var(--accent-cyan)`: `abc123 "my-title"`
- Click `SESSIONS` → back to SESSIONS tab (preserving search state)
- `var(--text-xs)`, UPPERCASE

### 6.3 Metadata Panel — `SessionInfoCard`

Key-value pairs. Each row 20px height. Label column 120px, right-aligned.

| Field | Label | Value Rendering |
|-------|-------|-----------------|
| session_id | `SESSION ID` | Full UUID in `var(--text-primary)`, `tabular-nums` |
| custom_title | `TITLE` | In `var(--accent-cyan)` if present, row hidden if empty |
| agent | `AGENT` | `CLD` in `var(--accent-cyan)` + ` (Claude)` in `var(--text-secondary)`, OR `CDX` in `var(--accent-amber)` + ` (Codex)` |
| project | `PROJECT` | `var(--text-primary)` |
| cwd | `CWD` | `var(--text-primary)`, full path, truncated with ellipsis |
| branch | `BRANCH` | `var(--accent-cyan)` |
| file_path | `FILE PATH` | `var(--text-tertiary)`, click copies to clipboard (flash `var(--accent-dim-blue)` bg 200ms) |
| created | `CREATED` | `YYYY-MM-DD HH:MM:SS` in `var(--text-primary)` |
| modified | `MODIFIED` | Same format |
| file_size_bytes | `FILE SIZE` | Formatted with commas, suffix `bytes` in `var(--text-tertiary)` |
| line_count | `LINES` | `var(--text-primary)`, formatted with commas |
| user_message_count | `USER MSGS` | `var(--text-primary)`. If ≥50, include mini `GaugeBar` (60px wide, reuse from `shared/GaugeBar.tsx`) |
| derivation_type | `DERIVATION` | `original` → `var(--text-primary)`, `trimmed` → `var(--accent-amber)`, `continued` → `var(--accent-blue)` |
| is_sidechain | `SIDECHAIN` | `true` → `var(--accent-amber)`, `false` → `var(--text-tertiary)` |

**Labels:** `var(--text-secondary)`, `var(--text-xs)`, UPPERCASE, right-aligned
**Values:** `var(--text-primary)`, `var(--text-base)` (12px), left-aligned

### 6.4 Message Preview — `SessionMessagePreview`

Wrapped in `PanelShell` with `title="MESSAGE PREVIEW"`, `collapsible={true}`.

Two sub-sections, each max 3 lines:

```
FIRST USER MESSAGE
[user] Can you help me set up the authentication system for...

LAST MESSAGE
[assistant] I've completed the authentication setup. Here's a...
```

- **Section labels:** `var(--text-secondary)`, `var(--text-xs)`, UPPERCASE, `letter-spacing: 0.1em`
- **Role prefix:** `[user]` in `var(--accent-cyan)`, `[assistant]` in `var(--accent-green)`
- **Content:** `var(--text-primary)`, `var(--text-base)`, max 3 lines, overflow hidden with `text-overflow: ellipsis`
- **Divider:** `1px solid var(--border-subtle)` between sections

### 6.5 Session Lineage — `SessionLineageChain`

Vertical chain using box-drawing characters.

```
  ├─ [ORIGINAL ] abc123-def456.jsonl
  ├─ [TRIMMED  ] ghi789-jkl012.jsonl
  └─ [CONTINUED] mno345-pqr678.jsonl  ← CURRENT
```

**Node rendering:**
- **Height:** 24px per node
- **Left column:** Unicode `├─` / `└─` connectors in `var(--text-ghost)`
- **Derivation badge:** `ORIGINAL` in `var(--text-secondary)`, `TRIMMED` in `var(--accent-amber)`, `CONTINUED` in `var(--accent-blue)`
- **Filename:** `var(--text-primary)`, `var(--text-xs)`, truncated
- **Current indicator:** `← CURRENT` in `var(--accent-green)` appended to matching row
- **Current node border:** `border-left: 2px solid var(--accent-cyan)`
- **Connecting line:** `1px dashed var(--border-default)` between nodes
- **Click behavior:** Clicking a node sets that session as selected, reloads DETAIL tab
- **Entrance animation:** Each node uses `lineage-node-enter` (200ms linear, staggered 80ms per depth level)

**Empty state (original session, no chain):**
```
NO LINEAGE (ORIGINAL SESSION)
```
`var(--text-tertiary)`, `var(--text-xs)`, UPPERCASE, centered.

### 6.6 Quick Actions Row

Horizontal row of inline buttons at bottom of left column:

```
[RESUME] [EXPORT] [COPY PATH] [QUERY]
```

- Reuse `Button` component
- `RESUME`: `variant="primary"`, left 2px accent in `var(--accent-green)`
- `EXPORT`: `variant="primary"`
- `COPY PATH`: `variant="ghost"` — copies `file_path` to clipboard
- `QUERY`: `variant="ghost"` — switches to TOOLS tab with query input focused
- All buttons: 24px height, full monospace styling

---

## 7. TOOLS TAB — Session Actions View

### 7.1 Layout

```
+---------------------------------------------------------------------+
| BACK TO RESULTS (link)                           SESSION: abc123... |
+---------------------------------------------------------------------+
|                                                                      |
| ACTION GRID (2×3)                                                    |
| ┌──────────┐ ┌──────────┐ ┌──────────┐                             |
| │  TRIM    │ │ SMART    │ │ ROLLOVER │                             |
| │  ✂       │ │ TRIM ✧   │ │  ↻       │                             |
| └──────────┘ └──────────┘ └──────────┘                             |
| ┌──────────┐ ┌──────────┐ ┌──────────┐                             |
| │  EXPORT  │ │  COPY    │ │  DELETE  │                             |
| │  ⬇       │ │  ⎘       │ │  ✕       │                             |
| └──────────┘ └──────────┘ └──────────┘                             |
|                                                                      |
+---------------------------------------------------------------------+
| QUERY PANEL                                                          |
| >_ [ASK A QUESTION ABOUT THIS SESSION...              ] [QUERY]    |
| ┌──────────────────────────────────────────────────────────────┐    |
| │ Query result area (scrollable)                                │    |
| └──────────────────────────────────────────────────────────────┘    |
+---------------------------------------------------------------------+
| [ACTION PROGRESS STRIP — 2px animated bar]                          |
+---------------------------------------------------------------------+
```

### 7.2 Action Grid — `SessionActionGrid`

**Grid:** 3 columns, 2 rows, `gap: 8px`
**Tile dimensions:** Fill column, 80px height

| Tile | Icon (Unicode) | Label | Accent Color | Description |
|------|----------------|-------|--------------|-------------|
| TRIM | `✂` (U+2702) | `TRIM` | `var(--accent-cyan)` | Basic content trimming — removes long tool results |
| SMART TRIM | `✧` (U+2727) | `SMART TRIM` | `var(--accent-amber)` | AI-guided trimming with context preservation |
| ROLLOVER | `↻` (U+21BB) | `ROLLOVER` | `var(--accent-blue)` | Continue session with context rollover to new session |
| EXPORT | `⬇` (U+2B07) | `EXPORT` | `var(--accent-green)` | Export as YAML front matter markdown |
| COPY | `⎘` (U+2398) | `COPY` | `var(--text-secondary)` | Copy session file to destination |
| DELETE | `✕` (U+2715) | `DELETE` | `var(--accent-red)` | Destructive delete with confirmation modal |

**Tile styling:**

| State | Background | Border | Icon Color | Label Color |
|-------|-----------|--------|------------|-------------|
| Default | `var(--bg-surface)` | `1px solid var(--border-default)` | `var(--text-tertiary)` | `var(--text-secondary)` |
| Hover | `var(--bg-hover)` | `1px solid var(--border-strong)` | accent color | `var(--text-primary)` |
| Active/running | `var(--bg-active)` | `1px solid` accent color (pulsing) | accent color | `var(--text-primary)` |
| Complete | brief `var(--accent-dim-green)` flash | `1px solid var(--accent-green)` | `var(--accent-green)` | `var(--accent-green)` |
| Error | `error-shake` animation | `1px solid var(--accent-red)` | `var(--accent-red)` | `var(--accent-red)` |

**Tile content layout:**
- Icon: 16px, centered horizontally, 16px from top
- Label: `var(--text-xs)`, UPPERCASE, `letter-spacing: 0.1em`, centered horizontally, 8px below icon
- Hover transition: `transition: background-color 50ms linear, border-color 50ms linear`
- `border-radius: 0px` (enforced)

### 7.3 Query Panel — `SessionQueryPanel`

**Input row:** 28px height
- Prompt: `>_` in `var(--accent-green)`, followed by input
- Input: `var(--bg-input)`, placeholder `ASK A QUESTION ABOUT THIS SESSION...`
- `QUERY` button: `Button variant="primary"`, right side

**Result area:** Below input, scrollable, `min-height: 100px`
- Background: `var(--bg-base)` (#0a0a0a)
- Border: `1px solid var(--border-subtle)`
- Text: `var(--text-primary)`, `var(--text-sm)` (11px), monospace, `line-height: 1.4`
- While querying: `exec-progress` sweep (1.2s linear infinite) on 2px strip above result area
- Error state: `var(--accent-dim-red)` background, `var(--accent-red)` text

**Default suggestion:** Ghost text below input: `DEFAULT: SUMMARIZE WHAT WAS ACCOMPLISHED` in `var(--text-ghost)`, clickable to pre-fill.

### 7.4 Action Progress Strip

**Height:** 2px, full width, positioned at bottom of TOOLS tab
**Idle:** Hidden (height 0)
**Running:** Visible, animated with `exec-progress` (1.2s linear infinite) in the action's accent color
**Complete:** `scan-bar-success` sweep (400ms, green), then hide

---

## 8. INDEX TAB — Index Management View

### 8.1 Layout

```
+-----------------------------------+-----------------------------------+
| INDEX OVERVIEW                    | AGENT BREAKDOWN                   |
|                                   |                                   |
| TOTAL SESSIONS      1,247         | CLAUDE (CLD)                      |
| TOTAL EXPORTS       1,189         |   ████████████████████░░  68%     |
| INDEX SIZE          24.5 MB       |   265 sessions                    |
| LAST BUILD          19:30:42      |                                   |
| PACKAGE VERSION     1.10.7        | CODEX (CDX)                       |
|                                   |   ████████░░░░░░░░░░░░░  32%     |
|                                   |   136 sessions                    |
+-----------------------------------+-----------------------------------+
| TOP PROJECTS (table)              | INDEX ACTIONS                     |
| # PROJECT          SESSIONS       | [BUILD INDEX]                     |
| 1 ssh-session-ctrl  87            | [CLEAR INDEX]                     |
| 2 claude-code-tools 64            | [PRUNE ORPHANS]                   |
| 3 codex-cmd-center  51            |                                   |
| ...                               | STATUS: ● INDEX UP TO DATE        |
+-----------------------------------+-----------------------------------+
```

### 8.2 Index Overview

Key-value display using same pattern as `SessionInfoCard`:

| Field | Rendering |
|-------|-----------|
| TOTAL SESSIONS | `var(--text-primary)`, formatted with commas |
| TOTAL EXPORTS | Same |
| INDEX SIZE | Formatted as `XX.X MB` |
| LAST BUILD | Timestamp. Color: <1h → `var(--text-primary)`, >1h → `var(--accent-amber)`, >24h → `var(--accent-red)` |
| PACKAGE VERSION | `var(--text-tertiary)` |

### 8.3 Agent Breakdown

Two horizontal `GaugeBar` components (reuse from `src/renderer/src/components/shared/GaugeBar.tsx`):

- **Claude bar:** Fill color `var(--accent-cyan)`, label `CLD`, value label `68%`
- **Codex bar:** Fill color `var(--accent-amber)`, label `CDX`, value label `32%`
- Below each bar: `265 sessions` in `var(--text-secondary)`, `var(--text-xs)`

### 8.4 Top Projects Table

Reuse `Table` component. Columns:

| Column | Header | Width | Render |
|--------|--------|-------|--------|
| rank | `#` | 24px | Row number in `var(--text-ghost)` |
| project | `PROJECT` | flex-1 | Last path component in `var(--text-primary)` |
| count | `SESSIONS` | 70px | Right-aligned, `tabular-nums` |

Top 10 rows. Same 24px row height, sort by count descending.

### 8.5 Index Action Buttons

Three buttons, vertical stack:

| Button | Variant | Behavior |
|--------|---------|----------|
| `BUILD INDEX` | `primary` | Triggers `aichat build-index`. Shows `scan-bar-fast` (0.6s) while running. Toast on complete |
| `CLEAR INDEX` | `ghost` | Confirmation modal first. Triggers `aichat clear-index` |
| `PRUNE ORPHANS` | `ghost` | Removes orphaned index entries |

**Status line:** Below buttons
- `● INDEX UP TO DATE` — `●` in `var(--accent-green)`, text in `var(--text-secondary)`
- `● INDEXING... N/M` — `●` blinking with `cursor-blink`, progress counter in `tabular-nums`
- `⚠ INDEX STALE` — `⚠` in `var(--accent-amber)`, text in `var(--accent-amber)`

---

## 9. ANIMATION SYSTEM

### 9.1 New CSS Keyframes

All animations follow ELECTRON-UI-SPEC: **linear timing only** (no ease-in-out except breathing loops). Add to `globals.css`.

```css
/* ─── SESSION SEARCH ─── */

@keyframes search-scan {
  0%   { transform: translateX(-100%); }
  100% { transform: translateX(100%); }
}
/* Duration: 800ms. Applied to 2px cyan bar at bottom of search input while searching. */

@keyframes search-scan-done {
  0%   { transform: translateX(0); opacity: 1; background: var(--accent-cyan); }
  50%  { background: var(--accent-green); }
  100% { transform: translateX(100%); opacity: 0; background: var(--accent-green); }
}
/* Duration: 300ms, forwards. Cyan→green sweep on search complete. */

@keyframes result-row-enter {
  0%   { opacity: 0; transform: translateY(4px); }
  100% { opacity: 1; transform: translateY(0); }
}
/* Duration: 150ms per row. Stagger: 40ms between rows. Cap: 15 rows (beyond appear instantly). */

@keyframes result-count-stamp {
  0%   { transform: scale(1.3); opacity: 0.7; }
  100% { transform: scale(1); opacity: 1; }
}
/* Duration: 100ms. Applied to result count badge when count changes. Mirrors existing `stamp`. */

/* ─── SESSION ACTIONS ─── */

@keyframes action-complete-sweep {
  0%   { background-position: -100% 0; }
  100% { background-position: 200% 0; }
}
/* Duration: 400ms, forwards. Green gradient sweep on action tile completion.
   Background: linear-gradient(90deg, transparent, var(--accent-dim-green), transparent); background-size: 50% 100% */

@keyframes action-error-shake {
  0%, 100% { transform: translateX(0); }
  20%      { transform: translateX(-2px); }
  40%      { transform: translateX(2px); }
  60%      { transform: translateX(-2px); }
  80%      { transform: translateX(1px); }
}
/* Duration: 200ms. Mirrors existing error-shake. Applied to action tile on failure. */

@keyframes context-extract-pulse {
  0%   { background-color: transparent; }
  50%  { background-color: var(--accent-dim-blue); }
  100% { background-color: transparent; }
}
/* Duration: 600ms. 2-3 repeats. Applied to source session row during rollover context extraction. */

@keyframes session-spawn {
  0%   { opacity: 0; transform: translateX(-8px); border-left-color: transparent; }
  100% { opacity: 1; transform: translateX(0); border-left-color: var(--accent-green); }
}
/* Duration: 200ms. Applied to newly created session row (from rollover/clone). */

@keyframes row-remove {
  0%   { opacity: 1; transform: translateX(0); }
  60%  { opacity: 0.3; transform: translateX(4px); }
  100% { opacity: 0; max-height: 0; transform: translateX(8px); padding: 0; margin: 0; }
}
/* Duration: 200ms. Applied to deleted session row. Slides right, fades, collapses. */

@keyframes launch-indicator {
  0%   { border-left-color: var(--accent-green); opacity: 1; }
  50%  { border-left-color: var(--accent-green); opacity: 0.5; }
  100% { border-left-color: var(--accent-green); opacity: 1; }
}
/* Duration: 800ms, infinite. Applied to session row during resume launch. */

/* ─── LINEAGE ─── */

@keyframes lineage-node-enter {
  0%   { opacity: 0; transform: scale(0.9); }
  100% { opacity: 1; transform: scale(1); }
}
/* Duration: 150ms, stagger 80ms per depth level. Applied to lineage chain nodes. */

@keyframes lineage-edge-draw {
  0%   { stroke-dashoffset: 100%; }
  100% { stroke-dashoffset: 0%; }
}
/* Duration: 200ms. SVG connecting line between lineage nodes. Starts after parent node animates. */

/* ─── QUERY ─── */

@keyframes query-text-reveal {
  from { opacity: 0; }
  to   { opacity: 1; }
}
/* Duration: 60ms per line. Streaming text reveal in query result area. */
```

### 9.2 New CSS Variable

```css
:root {
  --accent-dim-cyan: #00d4ff20;   /* Dimmed cyan for session search operations */
}
```

### 9.3 Animation Timing Constants

Add to `src/renderer/src/utils/animation.ts`:

```typescript
export const AICHAT_ANIM = {
  // Search
  SEARCH_SCAN: 800,
  SEARCH_SCAN_DONE: 300,
  RESULT_ROW_ENTER: 150,
  RESULT_ROW_STAGGER: 40,
  RESULT_STAGGER_CAP: 15,
  FILTER_TOGGLE: 80,

  // Actions
  ACTION_COMPLETE_SWEEP: 400,
  ACTION_ERROR_SHAKE: 200,
  CONTEXT_EXTRACT_PULSE: 600,
  SESSION_SPAWN: 200,
  ROW_REMOVE: 200,
  LAUNCH_PULSE: 800,

  // Batch
  BATCH_BADGE_ENTER: 80,
  BATCH_STAMP: 100,

  // Lineage
  LINEAGE_NODE_ENTER: 150,
  LINEAGE_NODE_STAGGER: 80,
  LINEAGE_EDGE_DRAW: 200,
} as const
```

### 9.4 Reused Existing Animations

| Animation | From | Used For |
|-----------|------|----------|
| `scan-bar-fast` | globals.css | Index building indicator, bulk operation scanning |
| `scan-bar-success` | globals.css | Action completion sweep (green) |
| `exec-progress` | globals.css | Query/trim/export progress bar |
| `data-pulse` | globals.css | Updated stat values flash |
| `row-state-flash` | globals.css | New search result highlighting |
| `cursor-blink` | globals.css | Trailing cursor on status text during operations |
| `error-shake` | globals.css | Action failure shake |
| `badge-fadein` | globals.css | Filter badge / status badge entrance |
| `stamp` | globals.css | Completion confirmation stamp |
| `heartbeat` | globals.css | Active/live session indicator |
| `pane-card-enter` | globals.css | Tab content entrance |

---

## 10. COORDINATED BATCH ANIMATIONS

### 10.1 Export All Sessions

**Trigger:** Command palette → `EXPORT ALL SESSIONS`

**Sequence** (mirrors connect-all pattern):

1. **Set all to pending:** All visible session rows get `var(--accent-dim-blue)` tint + `PENDING` badge (entrance: `badge-fadein` 80ms)
2. **Cascading export (4 concurrent):** Active rows get `scan-bar-fast` (0.6s, `var(--accent-blue)`) sweep. Badge: `EXPORTING...` with `cursor-blink` on ellipsis
3. **Per-item completion:** Sweep changes to `scan-bar-success` (400ms, green). Badge: `EXPORTED` with `stamp` (100ms). Row flash: `data-pulse` (200ms, `var(--accent-dim-green)`)
4. **Summary:** Running counter in panel header: `EXPORTED 23/47 SESSIONS`. Final toast: `"EXPORT ALL COMPLETE — 47 SESSIONS"`. Counter stamp on final number

### 10.2 Build Index

**Trigger:** Command palette → `BUILD SEARCH INDEX` or `Ctrl+Shift+I`

**Sequence:**

1. **Source enumeration:** `SCANNING SOURCES...` with `cursor-blink` trail. Sources appear with `result-row-enter` stagger
2. **Per-source scanning:** Each source gets `exec-progress` sweep (1.2s, `var(--accent-cyan)`). Sub-counter: `CLAUDE: 234/890 FILES...`
3. **Indexing phase:** Progress bar: `BUILDING INDEX [████████░░░░░░] 45%` with `var(--accent-cyan)` fill
4. **Completion:** `stamp` on count badge. Toast: `"INDEX BUILT — 1,847 SESSIONS, 12.4MB"`

### 10.3 Batch Trim

**Trigger:** Multi-select sessions → `TRIM SELECTED`

**Sequence:**

1. **Confirmation:** Modal: `TRIM 12 SELECTED SESSIONS?` with estimated savings. Destructive confirm button
2. **Sequential trim:** Header counter: `TRIMMING 3/12 — SESSION abc12345`. Active row: `exec-progress` in `var(--accent-amber)`. Pending rows: dim `PENDING` badge. Completed rows: green `TRIMMED` badge with `stamp` + `data-pulse`
3. **Summary:** Toast: `"BATCH TRIM COMPLETE — 12 SESSIONS, 456KB SAVED"`

---

## 11. KEYBOARD SHORTCUTS

### 11.1 New Global Shortcuts

Register in `KeyboardManager.tsx`:

| Shortcut | Action | Context |
|----------|--------|---------|
| `Ctrl+Shift+F` | Open SESSIONS tab + focus search input | Global |
| `Ctrl+Shift+I` | Build/rebuild search index | Global |
| `Ctrl+Shift+X` | Export selected session | When session selected |
| `Ctrl+L` | Show lineage for selected session | When session selected |
| `Ctrl+Shift+T` | Trim selected session | When session selected |

### 11.2 Panel-Scoped Shortcuts (when Panel 3 focused)

| Shortcut | Action |
|----------|--------|
| `Ctrl+1` through `Ctrl+5` | Switch internal tabs |
| `/` | Focus search input (SESSIONS tab) |
| `Escape` | Clear search / close filter bar / back to results |
| `Enter` | Execute search / open selected session detail |
| `j` / `k` | Navigate session results down/up (vim-style) |
| `Space` | Toggle session selection (multi-select mode) |
| `Ctrl+A` | Select all sessions (for batch operations) |

### 11.3 Filter Shortcuts (when search input focused)

| Shortcut | Action |
|----------|--------|
| `Alt+C` | Toggle Claude agent filter |
| `Alt+X` | Toggle Codex agent filter |
| `Alt+S` | Toggle sub-agent inclusion |

---

## 12. COMMAND PALETTE EXTENSIONS

Add to `CommandPalette.tsx` under new group `SESSIONS`:

| Command | Shortcut | Action |
|---------|----------|--------|
| `Search Sessions` | `Ctrl+Shift+F` | Open SESSIONS tab, focus search |
| `Build Search Index` | `Ctrl+Shift+I` | Trigger index build |
| `Rebuild Index (Force)` | — | Force full rebuild |
| `Export All Sessions` | — | Batch export all |
| `Filter: Claude Only` | — | Set agent filter to Claude |
| `Filter: Codex Only` | — | Set agent filter to Codex |
| `Filter: All Agents` | — | Clear agent filter |
| `Show Session Lineage` | `Ctrl+L` | Open lineage view |
| `Show Recent Sessions` | — | SESSIONS tab sorted by time |
| `Trim Selected Session` | `Ctrl+Shift+T` | Open trim dialog |
| `Smart Trim Session` | — | Open smart trim dialog |
| `Resume Selected Session` | — | Resume in tmux |
| `Index Statistics` | — | Switch to INDEX tab |

Group heading: `SESSIONS` — renders with `var(--text-xs)`, `var(--text-tertiary)`, UPPERCASE, `letter-spacing: 0.1em`.

---

## 13. IPC BRIDGE

### 13.1 New File: `src/main/ipc/aichat.ipc.ts`

Follows the pattern from `local.ipc.ts` — each handler spawns `aichat` CLI as child process, parses JSON output.

| IPC Channel | CLI Command | Returns |
|-------------|-------------|---------|
| `aichat:search` | `aichat search --json [filters]` | `{ success, sessions: AichatSession[] }` |
| `aichat:info` | `aichat info --json SESSION_ID` | `{ success, detail: SessionDetail }` |
| `aichat:lineage` | `aichat lineage SESSION_ID` | `{ success, nodes: LineageNode[] }` |
| `aichat:trim` | `aichat trim SESSION_ID` | `{ success, message }` |
| `aichat:smart-trim` | `aichat smart-trim SESSION_ID` | `{ success, message }` |
| `aichat:rollover` | `aichat rollover SESSION_ID` | `{ success, new_session_id }` |
| `aichat:export` | `aichat export SESSION_ID` | `{ success, export_path }` |
| `aichat:copy` | `aichat copy SESSION_ID --dest PATH` | `{ success, dest_path }` |
| `aichat:delete` | `aichat delete SESSION_ID --yes` | `{ success }` |
| `aichat:query` | Python `action_rpc.py` via stdin JSON | `{ success, answer }` |
| `aichat:build-index` | `aichat build-index` | `{ success, stats }` |
| `aichat:clear-index` | `aichat clear-index` | `{ success }` |
| `aichat:index-stats` | `aichat index-stats --json` | `{ success, stats: IndexStats }` |
| `aichat:resume` | `aichat resume SESSION_ID` | `{ success }` (launches in tmux) |

### 13.2 Preload Bridge Addition

Add to `src/preload/index.ts`:

```typescript
aichat: {
  search:     (filters) => ipcRenderer.invoke('aichat:search', filters),
  info:       (sid) => ipcRenderer.invoke('aichat:info', sid),
  lineage:    (sid) => ipcRenderer.invoke('aichat:lineage', sid),
  trim:       (sid) => ipcRenderer.invoke('aichat:trim', sid),
  smartTrim:  (sid) => ipcRenderer.invoke('aichat:smart-trim', sid),
  rollover:   (sid) => ipcRenderer.invoke('aichat:rollover', sid),
  export:     (sid) => ipcRenderer.invoke('aichat:export', sid),
  copy:       (sid, dest) => ipcRenderer.invoke('aichat:copy', sid, dest),
  delete:     (sid) => ipcRenderer.invoke('aichat:delete', sid),
  query:      (sid, fp, agent, cwd, q) => ipcRenderer.invoke('aichat:query', sid, fp, agent, cwd, q),
  buildIndex: () => ipcRenderer.invoke('aichat:build-index'),
  clearIndex: () => ipcRenderer.invoke('aichat:clear-index'),
  indexStats: () => ipcRenderer.invoke('aichat:index-stats'),
  resume:     (sid) => ipcRenderer.invoke('aichat:resume', sid),
}
```

---

## 14. ZUSTAND STORE

### 14.1 New File: `src/renderer/src/stores/aichat-store.ts`

Follows `dmux-store.ts` pattern.

```typescript
interface AichatStore {
  // Search state
  sessions: AichatSession[]
  searchQuery: string
  searchFilters: SearchFilters
  searching: boolean
  searchError: string | null

  // Selection state
  selectedSessionId: string | null
  multiSelectedIds: Set<string>

  // Detail state
  sessionDetail: SessionDetail | null
  detailLoading: boolean

  // Index state
  indexStats: IndexStats | null
  indexBuilding: boolean
  indexProgress: { current: number; total: number }

  // Action state
  actionProgress: ActionProgress

  // Lifecycle
  initialized: boolean

  // Actions
  search: (query?: string) => Promise<void>
  setSearchFilters: (filters: Partial<SearchFilters>) => void
  clearSearch: () => void
  selectSession: (id: string | null) => void
  toggleMultiSelect: (id: string) => void
  selectAll: () => void
  fetchDetail: (sessionId: string) => Promise<void>
  trimSession: (sessionId: string) => Promise<void>
  smartTrimSession: (sessionId: string) => Promise<void>
  rolloverSession: (sessionId: string) => Promise<void>
  exportSession: (sessionId: string) => Promise<void>
  deleteSession: (sessionId: string) => Promise<void>
  querySession: (sessionId: string, question: string) => Promise<string>
  buildIndex: () => Promise<void>
  clearIndex: () => Promise<void>
  fetchIndexStats: () => Promise<void>
  initialize: () => Promise<void>
}
```

---

## 15. COLOR REFERENCE TABLE

| Element | Color Variable | Hex |
|---------|---------------|-----|
| Claude agent badge (CLD) | `--accent-cyan` | #00d4ff |
| Codex agent badge (CDX) | `--accent-amber` | #ffaa00 |
| Original derivation | `--text-secondary` | #888888 |
| Trimmed derivation | `--accent-amber` | #ffaa00 |
| Continued derivation | `--accent-blue` | #0088ff |
| Sidechain indicator | `--accent-amber` | #ffaa00 |
| Active/live session | `--accent-green` | #00ff41 |
| Session idle | `--text-tertiary` | #555555 |
| Branch name | `--accent-cyan` | #00d4ff |
| File paths (clickable) | `--text-tertiary` | #555555 |
| Search score high (>5.0) | `--accent-green` | #00ff41 |
| Search score medium (>2.0) | `--text-primary` | #e0e0e0 |
| Search score low | `--text-tertiary` | #555555 |
| Index fresh (<1h) | `--text-primary` | #e0e0e0 |
| Index aging (>1h) | `--accent-amber` | #ffaa00 |
| Index stale (>24h) | `--accent-red` | #ff0040 |
| Destructive actions | `--accent-red` | #ff0040 |
| New dim cyan (search ops) | `--accent-dim-cyan` | #00d4ff20 |

---

## 16. STATUS SYMBOLS REFERENCE

| Symbol | Unicode | Usage |
|--------|---------|-------|
| `○` | U+25CB | Idle session / disconnected |
| `◐` | U+25D0 | Analyzing / processing (with `cursor-blink`) |
| `●` | U+25CF | Active / working (with `heartbeat`) |
| `◆` | U+25C6 | Waiting (with `critical-flash`) |
| `├─` | U+251C U+2500 | Lineage tree connector |
| `└─` | U+2514 U+2500 | Lineage tree terminal |
| `▼` / `▶` | U+25BC / U+25B6 | Collapse / expand toggle |
| `↑` / `↓` / `↕` | U+2191 / U+2193 / U+2195 | Sort asc / desc / unsorted |
| `▁▂▃▄▅▆▇█` | U+2581-2588 | Sparkline blocks |
| `✂` | U+2702 | Trim action |
| `✧` | U+2727 | Smart trim action |
| `↻` | U+21BB | Rollover action |
| `⬇` | U+2B07 | Export action |
| `⎘` | U+2398 | Copy action |
| `✕` | U+2715 | Delete action |
| `>_` | Literal | Search / command prompt |

---

## 17. IMPLEMENTATION PHASES

### Phase 1: Foundation (IPC + Store + Container)
1. Create `aichat.ipc.ts` with `aichat:search` and `aichat:info` handlers
2. Add `aichat` namespace to preload bridge (`src/preload/index.ts`)
3. Register handlers in `src/main/index.ts`
4. Create `aichat-store.ts` with search state
5. Create `AgenticProcessesPanel.tsx` container with 5-tab bar
6. Rename Panel 3 in HomeScreen, NavigationBar, PanelWorkspace
7. Verify existing PROCESSES tab renders ClaudeProcessPanel unmodified

### Phase 2: Session Search
1. Build `SessionSearchBar` component
2. Build `SessionFilterBar` component
3. Build `SessionResultsTable` with existing `Table` component
4. Build `SessionStatusFooter`
5. Wire search → store → IPC → `aichat search --json`
6. Add search animations (`search-scan`, `result-row-enter`)

### Phase 3: Session Detail
1. Build `SessionInfoCard` with key-value display
2. Build `SessionMessagePreview` (collapsible)
3. Build `SessionLineageChain` with box-drawing characters
4. Build `SessionBreadcrumb`
5. Add IPC handlers for `aichat:info` and `aichat:lineage`
6. Wire row click → select session → auto-switch to DETAIL tab

### Phase 4: Session Actions
1. Build `SessionActionGrid` (2×3 tiles)
2. Build `SessionQueryPanel` (input + result)
3. Add IPC handlers for trim, smart-trim, rollover, export, copy, delete, query, resume
4. Add action progress tracking in store
5. Add confirmation modal for DELETE
6. Add action animations (complete sweep, error shake, launch pulse)

### Phase 5: Index Management
1. Build `IndexStatsCard` with `GaugeBar` components
2. Build `TopProjectsTable`
3. Add IPC handlers for build-index, clear-index, index-stats
4. Add build progress indicator
5. Wire status line and freshness coloring

### Phase 6: Polish & Integration
1. Add all new CSS keyframes to `globals.css`
2. Add `--accent-dim-cyan` variable
3. Register keyboard shortcuts in `KeyboardManager.tsx`
4. Add 13 command palette entries
5. Implement batch operations (export-all, batch-trim) with coordinated animations
6. Error handling and toast notifications for all actions
7. Empty states, loading states, edge cases

---

## 18. VERIFICATION

### Build & Launch
```bash
cd /Users/aviranchigoda/ssh-session-control
npm run dev
```

### Functional Checks
1. Panel 3 shows "AGENTIC PROCESSES" on HomeScreen with updated glyph
2. NavigationBar tab shows "AGENT" instead of "PROC"
3. Clicking Panel 3 → PROCESSES tab renders existing ClaudeProcessPanel unchanged
4. Switching to SESSIONS tab → search bar renders, enter query → results populate
5. Clicking result row → DETAIL tab shows metadata, lineage, message preview
6. TOOLS tab → action tiles render, clicking EXPORT triggers IPC → toast on success
7. INDEX tab → stats display, BUILD INDEX button triggers build with progress
8. All keyboard shortcuts functional (Ctrl+Shift+F, Ctrl+1-5, /, j/k, etc.)
9. Command palette SESSIONS group appears with all 13 commands
10. Batch export-all animates per Section 10.1 sequence
11. All animations render at specified durations with linear timing
12. `border-radius: 0px` enforced on every new element

### Critical Files Modified
- `src/renderer/src/components/navigation/HomeScreen.tsx`
- `src/renderer/src/components/navigation/NavigationBar.tsx`
- `src/renderer/src/components/navigation/PanelWorkspace.tsx`
- `src/renderer/src/components/system/CommandPalette.tsx`
- `src/renderer/src/components/system/KeyboardManager.tsx`
- `src/renderer/src/styles/globals.css`
- `src/renderer/src/utils/animation.ts`
- `src/preload/index.ts`
- `src/main/index.ts`

### Critical Files Created
- `src/renderer/src/components/panels/AgenticProcessesPanel.tsx`
- `src/renderer/src/components/aichat/*.tsx` (12 components)
- `src/renderer/src/stores/aichat-store.ts`
- `src/main/ipc/aichat.ipc.ts`

### Existing Components Reused
- `Table.tsx` — session results, top projects
- `GaugeBar.tsx` — agent breakdown, user message count
- `UnicodeSparkline.tsx` — home card activity sparkline
- `PanelShell.tsx` — sub-panel wrappers
- `Button.tsx` — all action buttons
- `AnimationWrapper.tsx` — entrance animation coordination
- `AgentSessionPanel.tsx` — tab container pattern (template)
