# Plan: Home Screen + Nav Bar Layout Architecture

## Context

The current App.tsx renders all 9 panels simultaneously via a "design" system (5 different resizable grid layouts). This results in truncated, unusable columns. The LAYOUT-SPEC.md requires replacing this with:
1. A **Home Screen** — 3x3 card grid showing panel previews with live status
2. A **Panel View** — full-screen single panel with a tab-based navigation bar

No panel component internals will be modified.

---

## Files to Create

### 1. `src/renderer/src/store/navigationStore.ts`
Zustand store for navigation state (using existing `store/` directory convention):
```
{
  currentView: 'home' | 'panel'
  activePanel: null | 1..9
  previousPanel: null | 1..9
}
```
Actions: `navigateToPanel(id)`, `navigateHome()`, `switchPanel(id)`

### 2. `src/renderer/src/components/navigation/HomeScreen.tsx`
The 3x3 card grid. Each card contains:
- **Icon area** (70px tall, `--bg-base`, monospace ASCII glyph) — hardcoded per panel
- **Panel name** (13px, `--text-primary`, UPPERCASE)
- **Live status line** (11px, `--text-secondary`) — reads from `useAppStore` for real data
- **Panel number** (10px, `--text-ghost`)

Grid: 3 cols x 3 rows, cards 220x160px, gap 12px, centered in viewport.

Card states: default (`--bg-surface`), hover (`--bg-hover`), active/click (`--bg-active`).

**Live status data sources** (from existing appStore):
- Card 1 SSH: `connections` → count connected
- Card 2 TMUX: `sessions` → count all, attached/detached
- Card 3 PROC: `processes` → count all
- Card 4 PWR: `powerState` → networkOverSleep warning
- Card 5 TELEM: `serverStats` → CPU% per server
- Card 6 LOG: `logEntries` → total count + error count
- Card 7 CONF: static "2 hosts defined"
- Card 8 TERM: `connections` → show connected terminals
- Card 9 STATUS: derive from connections/alerts

### 3. `src/renderer/src/components/navigation/NavigationBar.tsx`
28px-tall strip with:
- **HOME button** (leftmost, "◄ HOME", `--text-secondary`, separated by `--border-strong`)
- **9 panel tabs** with short names (SSH, TMUX, PROC, PWR, TELEM, LOG, CONF, TERM, STAT)
- Active tab: `--bg-surface`, `--text-primary`, 2px top `--accent-blue`
- Inactive tab: `--bg-base`, `--text-tertiary`, hover → `--bg-hover`
- Tabs show optional badges (connection dots, counts, warning symbols) from appStore
- 1px `--border-subtle` dividers between tabs
- Tab text: 10px, UPPERCASE, letter-spacing 0.1em

### 4. `src/renderer/src/components/navigation/PanelWorkspace.tsx`
Container that maps `activePanel` (1–9) to the correct panel component and renders it at 100% width/height. Simple switch/map:
- 1 → `SSHConnectionPanel`
- 2 → `TmuxSessionPanel`
- 3 → `ClaudeProcessPanel`
- 4 → `PowerStatePanel`
- 5 → `SystemTelemetryPanel`
- 6 → `LogStreamPanel`
- 7 → `SSHConfigEditor`
- 8 → `TerminalPanel`
- 9 → `StatusDashboardPanel`

---

## Files to Modify

### 5. `src/renderer/src/components/panels/index.ts`
Add missing barrel export for `StatusDashboardPanel`.

### 6. `src/renderer/src/App.tsx`
Replace the design system with home/panel routing:
- Remove: `designs` import, `designId` store usage, `DesignComponent` rendering
- Keep: `useDataSource()`, title bar, `StatusBar`, system overlays (CommandPalette, CommandBar, KeyboardManager, ToastContainer), `LoadingScreen`, `WindowControls`
- Add: import `useNavigationStore`, `HomeScreen`, `NavigationBar`, `PanelWorkspace`
- Content area logic:
  ```
  if currentView === 'home' → <HomeScreen />
  if currentView === 'panel' → <NavigationBar /> + <PanelWorkspace />
  ```
- Update title bar to show version + latency info per spec (currently just "SSH SESSION CONTROL")

---

## Files NOT Modified
All 9 panel components remain untouched:
- `SSHConnectionPanel.tsx`, `TmuxSessionPanel.tsx`, `ClaudeProcessPanel.tsx`
- `PowerStatePanel.tsx`, `SystemTelemetryPanel.tsx`, `LogStreamPanel.tsx`
- `SSHConfigEditor.tsx`, `TerminalPanel.tsx`, `StatusDashboardPanel.tsx`

---

## Implementation Order
1. Create `navigationStore.ts` (no dependencies)
2. Create `PanelWorkspace.tsx` (depends on store + panel imports)
3. Create `NavigationBar.tsx` (depends on store + appStore for badges)
4. Create `HomeScreen.tsx` (depends on store + appStore for live status)
5. Update `panels/index.ts` (add StatusDashboardPanel export)
6. Update `App.tsx` (wire everything together)

---

## Key Design Decisions
- **Inline styles** (React.CSSProperties + CSS variables) matching the existing codebase pattern — no new CSS files
- **Reuse existing appStore** for all live data — no new data fetching
- **Keep existing StatusBar** as the bottom bar — it already matches the spec's bottom bar
- **Title bar** enhanced to show "SSH SESSION CONTROL v0.1.2" + latency indicators per spec's top bar
- **0px border-radius everywhere**, monospace only, 50ms linear transitions
- Store in existing `store/` dir (not `stores/` as spec suggests) to match project convention

---

## Verification
1. `npm run build` — zero errors
2. App launches to Home Screen with 3x3 grid
3. Each card shows correct name, glyph, and live status
4. Click card → Panel View with nav bar + full-screen panel
5. Nav bar tabs switch panels directly (no animation)
6. Active tab has 2px blue top border
7. ◄HOME returns to home screen
8. Top/bottom status bars always visible
9. No panel content modified
10. 0px border-radius audit
