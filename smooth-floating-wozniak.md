# V4 Layout Restructure: Home Screen + Navigation Bar Architecture

## Context

The V4 branch renders all 9 panels simultaneously in cramped grid layouts (6 design variants). Panels fight for space: the Claude Processes COMMAND column is invisible, System Telemetry TOP PROCESSES is cut off, and Terminal has no room for xterm.js sessions. The fix: replace the all-panels-visible grid with a **Home Screen** (3x3 card grid) + **Navigation Bar** + **Panel Workspace** architecture where one panel gets 100% of the viewport at a time.

V4 has unique engineering assets (command palette, component library, 6 design layouts, simulated data, complete IPC layer) that must be preserved and extended, not replaced.

**Prior work (already complete):** All button IPC handlers were wired in a prior session (Tasks #1-8). SSH CONNECT ALL/DISCONNECT ALL, TMUX NEW/KILL SESSION, CLAUDE REFRESH/KILL, CONFIG SAVE/DIFF, and TERMINAL all call their IPC handlers correctly. No backend work needed.

---

## Phase 1: Panel Registry + Navigation State

### Task 1.1: Create panel registry

**New file:** `src/renderer/src/lib/panelRegistry.ts`

Canonical mapping of panel IDs to components, names, and short labels. Single source of truth used by HomeScreen, NavigationBar, PanelWorkspace, CommandPalette, and StatusBar.

```typescript
export interface PanelDefinition {
  id: number                // 1-9
  label: string             // 'SSH CONNECTIONS'
  shortLabel: string        // 'SSH'
  component: React.FC
}

export const PANEL_REGISTRY: PanelDefinition[] = [
  { id: 1, label: 'SSH CONNECTIONS',  shortLabel: 'SSH',   component: SSHConnectionPanel },
  { id: 2, label: 'TMUX SESSIONS',   shortLabel: 'TMUX',  component: TmuxSessionPanel },
  { id: 3, label: 'CLAUDE PROCESSES', shortLabel: 'PROC',  component: ClaudeProcessPanel },
  { id: 4, label: 'POWER STATE',     shortLabel: 'PWR',   component: PowerStatePanel },
  { id: 5, label: 'SYSTEM TELEMETRY',shortLabel: 'TELEM', component: SystemTelemetryPanel },
  { id: 6, label: 'LOG STREAM',      shortLabel: 'LOG',   component: LogStreamPanel },
  { id: 7, label: 'SSH CONFIG',      shortLabel: 'CONF',  component: SSHConfigEditor },
  { id: 8, label: 'TERMINAL',        shortLabel: 'TERM',  component: TerminalPanel },
  { id: 9, label: 'STATUS DASHBOARD',shortLabel: 'STAT',  component: StatusPanel },
]
```

Imports from `@/components/panels/*` (all 9 already barrel-exported from `panels/index.ts`).

### Task 1.2: Add NavigationSlice to appStore

**Modify:** `src/renderer/src/store/appStore.ts`

Add new slice to the existing store (not a separate store — avoids synchronization issues with UISlice):

```typescript
interface NavigationSlice {
  currentView: 'home' | 'panel'
  activePanel: number | null    // 1-9
  navigateToPanel: (id: number) => void
  navigateHome: () => void
}
```

- `navigateToPanel(id)`: sets `currentView: 'panel'`, `activePanel: id`, syncs `focusedPanel: id`
- `navigateHome()`: sets `currentView: 'home'`, `activePanel: null`, `focusedPanel: null`
- Default: `currentView: 'home'`, `activePanel: null`
- Add `NavigationSlice` to `AppStore` type union

The existing `designId`, `setDesignId`, and legacy design layouts remain untouched — they're accessible via command palette `:layout` commands as a fallback "design view" mode.

---

## Phase 2: Navigation Components (3 new files)

### Task 2.1: HomeScreen component

**New file:** `src/renderer/src/components/navigation/HomeScreen.tsx`

3x3 grid of 220x160px cards, centered vertically and horizontally in the viewport (between title bar and status bar).

**Card anatomy:**
1. Icon area (80x60px): `--bg-base`, `1px solid --border-subtle`, contains ASCII/Unicode glyph (monospace chars, no images)
2. Panel name (13px): `--text-primary`, UPPERCASE, `letter-spacing: 0.05em`
3. Status line (11px): `--text-secondary`, LIVE DATA from zustand stores, updates every 5s
4. Panel number (10px): `--text-ghost`, bottom-right, `[1]` through `[9]`

**Card styling:** `--bg-surface`, `1px solid --border-default`, `0px border-radius`. Hover: `--bg-hover`, `--border-strong`. Click: `navigateToPanel(id)`.

**Status lines (derived from store selectors):**

| # | Status | Store selectors |
|---|--------|-----------------|
| 1 | `2/2 CONNECTED  142ms avg` | `connections` → count connected, avg latency |
| 2 | `3 sessions (2A/1D)` | `sessions` → total, attached/detached counts |
| 3 | `5 running  24.4% CPU` | `processes` → count, sum CPU |
| 4 | `SLEEP: DISABLED  NIC: ACTIVE` or `WARNING: networkoversleep=0` | `powerState` |
| 5 | `CPU 55%  MEM 55%  LOAD 1.2` | `serverStats` → averaged |
| 6 | `131 entries  7 errors` | `logEntries` → length, filter for ERROR/FATAL |
| 7 | `2 hosts configured` | Static (hardcoded 2) |
| 8 | `0 active sessions` | TerminalPanel internal state (or static placeholder) |
| 9 | `ALL SYSTEMS NOMINAL` | Aggregate health from connections + powerState |

**Command palette hint:** Below grid, centered: `CMD+K  COMMAND PALETTE` in `--text-ghost` 10px. Use `navigator.platform` to detect macOS for `CMD` vs `CTRL`.

### Task 2.2: NavigationBar component

**New file:** `src/renderer/src/components/navigation/NavigationBar.tsx`

28px fixed-height horizontal bar between title bar and panel workspace.

**Layout:** `[HOME] [SSH] [TMUX] [PROC] [PWR] [TELEM] [LOG] [CONF] [TERM] [STAT] [flex spacer] [CMD+K]`

**HOME button:** `◄HOME` in `--text-secondary` (10px), hover: `--text-primary`. Click: `navigateHome()`.

**Panel tabs (from PANEL_REGISTRY):**
- Active: `--bg-surface`, `--text-primary`, `border-top: 2px solid --accent-blue`
- Inactive: `--bg-base`, `--text-tertiary`
- Inactive hover: `--bg-hover`, `--text-secondary`
- Text: `shortLabel`, 10px, UPPERCASE, `letter-spacing: 0.1em`
- Tab padding: `0 12px`
- Dividers: `1px solid --border-subtle`
- Click: `navigateToPanel(panel.id)` — switches without going home

**Micro-status badges (inactive tabs only):**
- SSH tab: green/amber/red dot based on connection state (all connected / partial / none)
- LOG tab: error count in `--accent-red` if `> 0`
- PWR tab: `⚠` in `--accent-amber` if `powerState?.networkOverSleep === 0`

**CMD+K hint (rightmost):** `--text-ghost`, click: `toggleCommandPalette()`.

### Task 2.3: PanelWorkspace component

**New file:** `src/renderer/src/components/navigation/PanelWorkspace.tsx`

Container rendering the active panel at `width: 100%, height: 100%` (`flex: 1`).

**Keep-alive pattern:** Use `display: none` / `display: block` instead of conditional rendering to preserve stateful panels (TerminalPanel xterm.js, SSHConfigEditor Monaco). Track visited panels in a `Set<number>`. Only mount panels when first visited; hide with display when switching away.

```
<div style={{ flex: 1, position: 'relative', overflow: 'hidden' }}>
  {PANEL_REGISTRY.filter(p => visitedPanels.has(p.id)).map(panel => (
    <div key={panel.id} style={{
      width: '100%', height: '100%',
      display: panel.id === activePanel ? 'block' : 'none',
      position: panel.id === activePanel ? 'relative' : 'absolute',
    }}>
      <panel.component />
    </div>
  ))}
</div>
```

### Task 2.4: Barrel export

**New file:** `src/renderer/src/components/navigation/index.ts`

Export HomeScreen, NavigationBar, PanelWorkspace.

---

## Phase 3: App.tsx View Router

**Modify:** `src/renderer/src/App.tsx`

Replace the `<Suspense><DesignComponent /></Suspense>` block (lines 261-265) with a view router:

```tsx
import { HomeScreen, NavigationBar, PanelWorkspace } from '@/components/navigation'

// In App component:
const currentView = useAppStore((s) => s.currentView)

// Replace content area:
<div style={contentAreaStyle}>
  {currentView === 'home' && <HomeScreen />}
  {currentView === 'panel' && (
    <div style={{ display: 'flex', flexDirection: 'column', height: '100%' }}>
      <NavigationBar />
      <PanelWorkspace />
    </div>
  )}
</div>
```

**Preserve:** Title bar (lines 254-258), StatusBar (lines 268-270), all system overlays (CommandPalette, CommandBar, KeyboardManager, ConfirmDialog, ToastContainer). Keep `Suspense`, `designs` import, and `SuspenseFallback` in file — they remain available if user switches to design mode via command palette.

**Remove:** The `DesignComponent` variable and its usage from the main render path.

---

## Phase 4: Keyboard + Command Palette Updates

### Task 4.1: KeyboardManager.tsx

**Modify:** `src/renderer/src/components/system/KeyboardManager.tsx`

Changes:
1. Add store selectors: `navigateToPanel`, `navigateHome`, `currentView`
2. **Ctrl+1-9:** Change `setFocusedPanel(i)` → `navigateToPanel(i)` (line 81)
3. **Ctrl+H:** New shortcut → `navigateHome()`
4. **Ctrl+0:** New shortcut → `navigateHome()`
5. **Ctrl+W:** Change `setFocusedPanel(null)` → `navigateHome()` (line 57)
6. **Escape chain:** Add `else if (currentView === 'panel') { navigateHome() }` after the maximizedPanel check (after line 69)
7. Update dependency array

### Task 4.2: CommandPalette.tsx

**Modify:** `src/renderer/src/components/system/CommandPalette.tsx`

Changes:
1. Import `PANEL_REGISTRY` from `@/lib/panelRegistry`
2. Add store selectors: `navigateToPanel`, `navigateHome`
3. **Replace VIEW group panel commands** (lines 214-223): Replace `Array.from({ length: 9 })` with `PANEL_REGISTRY.map()`, change labels from `Focus Panel N` to panel labels (e.g., `SSH CONNECTIONS`), change group from `'VIEW'` to `'NAVIGATE'`, change action from `setFocusedPanel` to `navigateToPanel`
4. **Add Home Screen command:** `{ id: 'nav-home', label: 'Home Screen', shortcut: 'Ctrl+H', group: 'NAVIGATE', action: navigateHome }`
5. **Update DESIGN group** (lines 259-267): Add design 6, update labels to `Layout: Design N` or descriptive names (`Layout: Telemetry Grid`, etc.)

### Task 4.3: StatusBar.tsx

**Modify:** `src/renderer/src/components/system/StatusBar.tsx`

Changes:
1. Import `getPanelById` from `@/lib/panelRegistry`
2. Add store selectors: `currentView`, `activePanel`
3. Replace right-side display (lines 113-126):
   - `currentView === 'home'`: show `HOME`
   - `currentView === 'panel'` with `activePanel`: show `P{N} {shortLabel}` (e.g., `P1 SSH`)
   - Fallback: show `D{designId}` (preserved for compatibility)

### Task 4.4: CommandBar.tsx (optional enhancement)

**Modify:** `src/renderer/src/components/system/CommandBar.tsx`

Wire `:layout`, `:home`, and `:panel N` commands in the COMMAND mode handler:
- `:home` / `:h` → `navigateHome()`
- `:panel 3` / `:p 3` → `navigateToPanel(3)`
- `:layout grid` → `setDesignId(1)` (maps layout names to design IDs)

---

## Phase 5: Cleanup + NavigationSidebar Compatibility

### Task 5.1: NavigationSidebar.tsx compatibility

**Modify:** `src/renderer/src/components/layout/NavigationSidebar.tsx`

The sidebar is used in design 6 (OperationalLayout). Update the panel click handler from `setFocusedPanel(panel.id)` to `navigateToPanel(panel.id)` so clicking a panel in the sidebar navigates to the new panel workspace view.

### Task 5.2: Design compliance audit

Verify no anti-patterns introduced:
- `grep -r "border-radius" src/renderer/` — all must be `0px` or absent
- `grep -r "box-shadow" src/renderer/src/components/navigation/` — must return 0
- `grep -r "gradient" src/renderer/src/components/navigation/` — must return 0
- `grep -r "sans-serif" src/renderer/` — must return 0
- No font > 16px, no padding > 12px
- All animations: `linear` or `step-end`, max 50-100ms

---

## Files Summary

### New Files (5)
| File | Purpose |
|------|---------|
| `src/renderer/src/lib/panelRegistry.ts` | Panel ID → component mapping, shared by all nav components |
| `src/renderer/src/components/navigation/HomeScreen.tsx` | 3x3 card grid with live status lines |
| `src/renderer/src/components/navigation/NavigationBar.tsx` | 28px tab bar: HOME + 9 tabs + CMD+K |
| `src/renderer/src/components/navigation/PanelWorkspace.tsx` | Single-panel renderer with keep-alive |
| `src/renderer/src/components/navigation/index.ts` | Barrel export |

### Modified Files (6)
| File | Change |
|------|--------|
| `src/renderer/src/store/appStore.ts` | Add `NavigationSlice` (currentView, activePanel, navigateToPanel, navigateHome) |
| `src/renderer/src/App.tsx` | Replace `Suspense/DesignComponent` with `home/panel` view router |
| `src/renderer/src/components/system/KeyboardManager.tsx` | Ctrl+1-9 → navigateToPanel, add Ctrl+H/0, update Escape chain |
| `src/renderer/src/components/system/CommandPalette.tsx` | Replace VIEW focus commands with NAVIGATE group, add Home command |
| `src/renderer/src/components/system/StatusBar.tsx` | Show HOME/P{N} based on currentView |
| `src/renderer/src/components/system/CommandBar.tsx` | Wire `:home`, `:panel`, `:layout` commands |

### Files NOT Modified (preserved)
- All 9 panel components in `src/renderer/src/components/panels/` (internal logic untouched)
- All 6 design layouts in `src/renderer/src/designs/` (kept as `:layout` fallback)
- All UI components in `src/renderer/src/components/common/` (reused, not duplicated)
- All IPC handlers in `src/main/ipc/` (already complete)
- Preload bridge, hooks, types, simulated data, globals.css

---

## Implementation Order

```
1. panelRegistry.ts (NEW)           — no dependencies
2. appStore.ts (MODIFY)             — add NavigationSlice
3. HomeScreen.tsx (NEW)             — depends on 1, 2
4. NavigationBar.tsx (NEW)          — depends on 1, 2
5. PanelWorkspace.tsx (NEW)         — depends on 1, 2
6. navigation/index.ts (NEW)       — depends on 3, 4, 5
7. App.tsx (MODIFY)                 — depends on 6
8. KeyboardManager.tsx (MODIFY)     — depends on 2
9. CommandPalette.tsx (MODIFY)      — depends on 1, 2
10. StatusBar.tsx (MODIFY)          — depends on 1, 2
11. CommandBar.tsx (MODIFY)         — depends on 2
12. NavigationSidebar.tsx (MODIFY)  — depends on 2
13. Build + compliance audit
```

Steps 3-5 are independent of each other. Steps 8-12 are independent of each other. Maximize parallelism.

---

## Verification

1. `npm run build` — zero TypeScript errors
2. `npm run dev` — app launches to Home Screen with 3x3 card grid
3. Click any card → transitions to panel view with nav bar + full-size panel
4. Nav bar tabs switch panels without returning home
5. HOME button and Escape return to home screen
6. Ctrl+1-9 navigate to panels from anywhere
7. Ctrl+H / Ctrl+0 return home
8. Cmd+K / Ctrl+K opens command palette from both views
9. Command palette shows NAVIGATE group with panel names
10. StatusBar shows `HOME` on home screen, `P1 SSH` etc. in panel view
11. Terminal panel preserves xterm.js state when switching away and back (keep-alive)
12. All existing panel features work unchanged at full viewport size
13. Design compliance: 0px border-radius, monospace only, no gradients/shadows
