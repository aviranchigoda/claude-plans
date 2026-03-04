# Sessions Page Redesign — "Command Center" (Sketch 4)

## Context
The current Sessions page has a 3-column layout with an empty center workspace when no sessions exist, and shows basic KV pairs + a window table when a session is selected. The user wants a 2x2 quadrant center layout that maximizes information density — showing session table, window detail, pane processes, and live captured output simultaneously. This matches the Bloomberg Terminal / Palantir Foundry aesthetic of the application.

## Design: 2x2 Quadrant Center Layout

```
┌──────────────┬─────────────────┬────────────────┬──────────────────────┐
│ SESSION LIST │ SESSION TABLE   │ WINDOW DETAIL  │ QUICK ACTIONS        │
│ (left sidebar│ (top-left quad) │ (top-rt quad)  │ (right sidebar)      │
│  from app    │                 │                │                      │
│  shell)      │ All sessions    │ Selected       │ ATTACH CAPTURE       │
│              │ in dense table  │ session's      │ NEW    KILL          │
│ FLEET STATS  │ with sortable   │ windows +      │ RENAME               │
│ at bottom    │ columns         │ pane details   │                      │
│              ├─────────────────┼────────────────│ CLIENT STATUS        │
│              │ PANE PROCESSES  │ CAPTURED OUTPUT│ SSH / TMUX / REFRESH │
│              │ (bot-left quad) │ (bot-rt quad)  │                      │
│              │ Running cmds    │ Live terminal  │ BATCH OPS            │
│              │ in active panes │ capture view   │ Kill all detached    │
└──────────────┴─────────────────┴────────────────┴──────────────────────┘
```

## File to modify
- `src/renderer/src/pages/SessionsPage.tsx` — complete rewrite of the page component

## Implementation Detail

### Left sidebar (260px, part of page — NOT the app shell TreeNav)
- Session list with tree-style prefixes (├─ └─)
- Each entry: status dot (● attached / ○ detached), name, window count
- Selected state: bg-active + accent-blue left border
- **Fleet stats** at the bottom: TOTAL, ATTACHED, WINDOWS, PANES, AVG IDLE, OLDEST

### Center workspace — 2x2 CSS grid (`grid-cols-2 grid-rows-2`)

**Top-Left Quadrant: SESSION TABLE** (Panel component)
- Dense table showing ALL sessions
- Columns: NAME, WIN, PAN, STATUS, IDLE
- Row click selects session
- Selected row highlighted with bg-active + blue border
- Idle time calculated from `session.activity`

**Top-Right Quadrant: WINDOW DETAIL** (Panel component)
- Shows windows of the selected session (fetched via `window.api.sessions.windows()`)
- For each window: index, name, pane count, active status
- Below each window: list panes with dimensions (WxH), current command, current path
- Uses existing `sessionWindows` state + fetch pattern from current page

**Bottom-Left Quadrant: PANE PROCESSES** (Panel component)
- For each pane in the selected session's windows:
  - Pane index, running command, current path, dimensions
- This is extracted from `TmuxPane.command` and `TmuxPane.currentPath` fields
- Dense table format: PANE, CMD, PATH, SIZE

**Bottom-Right Quadrant: CAPTURED OUTPUT** (Panel component)
- Shows captured terminal output from the selected session
- Auto-captures on session selection (calls `window.api.sessions.capture()`)
- Monospace pre-formatted text, auto-scroll
- Shows "AUTO: 2s" or similar refresh indicator
- Falls back to "[NO CAPTURE]" when empty

### Right sidebar (280px, part of page)
- **ACTIONS**: ATTACH, CAPTURE, NEW, KILL, RENAME buttons
- **CLIENT STATUS**: SSH CHANNEL, TMUX CLIENT, AUTO REFRESH (KV pairs)
- **BATCH OPS**: "KILL ALL DETACHED" button (iterates sessions where `!attached` and kills)

### Existing code to reuse
- `formatDuration(ms)` — already defined at top of SessionsPage.tsx
- `fetchSessions()` pattern — useCallback + auto-refresh interval
- `sessionWindows` state — fetch windows on active session change
- `handleCreate()`, `handleCapture()` — existing handlers
- `KV` component — local helper for key-value display
- `Panel`, `Button`, `Badge`, `Modal`, `Input` from common components
- Zustand store: `sessions`, `selectedSession`, `sessionsLoading`, `connected`, `autoRefresh`, `refreshInterval`

### New behavior
- `captureOutput` auto-refreshes every 3 seconds for the active session (new interval in useEffect)
- Fleet stats computed with `useMemo`: total sessions, attached count, total windows, total panes (from sessionWindows), avg idle, oldest session
- "KILL ALL DETACHED" button: filters `sessions.filter(s => !s.attached)`, confirms, then kills each sequentially

## Verification
1. `npm run build` — clean compilation
2. `npm run dev` — launch and navigate to Sessions page
3. Verify 2x2 quadrant layout renders with all four panels
4. Verify session selection updates all four quadrants
5. Verify captured output auto-refreshes
6. Verify fleet stats compute correctly
7. Verify all action buttons work (ATTACH, CAPTURE, NEW, KILL, RENAME)
8. Verify create session modal still works
