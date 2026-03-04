# SSH Session Control — Home Screen + Navigation Bar Layout Restructure

## Context

The SSH Session Control V3 app is fully functional: 9 panel components with working IPC handlers, Zustand store with 12 slices, toast notifications, loading states, and confirmation modals. The current layout (Design 6) uses a NavigationSidebar + react-resizable-panels approach that shows all panels simultaneously in nested splits.

**The user wants to replace this with a Home Screen + Navigation Bar architecture**: launch to a 3x3 card grid showing live status, click a card to enter panel view with a tab strip for switching, click HOME to return. This is a full navigation paradigm shift — one panel visible at a time instead of all panels tiled.

---

## Step 1: Add Navigation State to Store

**File:** `src/renderer/src/store/appStore.ts`

Add a `NavigationSlice` to the existing store:

```ts
interface NavigationSlice {
  currentView: 'home' | 'panel'
  activePanel: number | null  // 1-9
  navigateToPanel: (panelId: number) => void
  navigateHome: () => void
}
```

- `currentView: 'home'` — initial state, shows home screen
- `activePanel: null` — no panel selected initially
- `navigateToPanel(id)` — sets `currentView: 'panel'`, `activePanel: id`
- `navigateHome()` — sets `currentView: 'home'`, `activePanel: null`

Add to `AppStore` type union and store creation. Wire `setFocusedPanel` to also call `navigateToPanel` for backward compatibility.

---

## Step 2: Create Panel Registry

**File:** `src/renderer/src/components/navigation/panels.ts`

Define a `PANELS` constant mapping panel IDs 1-9 to metadata + components:

| ID | Key | Label | Short | Component | Glyph |
|----|-----|-------|-------|-----------|-------|
| 1 | ssh | SSH CONNECTIONS | SSH | SSHConnectionPanel | `[~~>]` |
| 2 | tmux | TMUX SESSIONS | TMUX | TmuxSessionPanel | `[|||]` |
| 3 | proc | CLAUDE PROCESSES | PROC | ClaudeProcessPanel | `[</>]` |
| 4 | power | POWER STATE | PWR | PowerStatePanel | `[PWR]` |
| 5 | telem | SYSTEM TELEMETRY | TELEM | SystemTelemetryPanel | `[:::.]` |
| 6 | log | LOG STREAM | LOG | LogStreamPanel | `[>>>]` |
| 7 | config | SSH CONFIG | CFG | SSHConfigEditor | `[{:}]` |
| 8 | term | TERMINAL | TERM | TerminalPanel | `[>_]` |
| 9 | status | STATUS | STS | StatusPanel | `[@]` |

Each entry: `{ id, key, label, shortLabel, glyph, component: React.FC }`.

---

## Step 3: Create HomeScreen Component

**File:** `src/renderer/src/components/navigation/HomeScreen.tsx`

A 3x3 grid of 9 cards, centered in the viewport.

**Card specs:**
- Size: 220x160px, `background: var(--bg-surface)`, `border: 1px solid var(--border-default)`, 0px border-radius
- Hover: `border-color: var(--accent-cyan)`, `background: var(--bg-raised)`
- Content (top to bottom): ASCII glyph (16px, `--text-ghost`), panel name (11px, `--text-secondary`, UPPERCASE), live status line (10px, `--text-tertiary`)
- Click → `navigateToPanel(id)`
- Keyboard: Ctrl+1-9 navigates directly

**Live status lines** (read from `useAppStore`):
1. SSH: `"2/2 CONNECTED  12ms"` — connected count / total + avg latency
2. TMUX: `"4 SESSIONS  2 ATTACHED"` — total sessions + attached count
3. PROC: `"3 RUNNING  CPU 12%"` — process count + total CPU
4. POWER: `"SLEEP DISABLED  NIC ACTIVE"` — sleep state + NIC
5. TELEM: `"CPU 34%  MEM 67%  DISK 45%"` — averages across servers
6. LOG: `"142 ENTRIES  3 ERRORS"` — total + error count
7. CONFIG: `"LOADED  2 HOSTS"` — config state + server count
8. TERM: `"2 ACTIVE TERMINALS"` — tab count
9. STATUS: `"ALL SYSTEMS NOMINAL"` or `"2 WARNINGS"` — alert summary

**Grid layout:** CSS Grid `grid-template-columns: repeat(3, 220px)`, `gap: 12px`, centered with flexbox.

---

## Step 4: Create NavigationBar Component

**File:** `src/renderer/src/components/navigation/NavigationBar.tsx`

A 28px horizontal tab strip shown only when `currentView === 'panel'`.

**Structure:** `[HOME] [SSH ~~] [TMUX ||] [PROC <>] [PWR] [TELEM] [LOG 142] [CFG] [TERM] [STS]`

- Height: 28px, `background: var(--bg-surface)`, `border-bottom: 1px solid var(--border-default)`
- HOME button: `"HOME"` text, always first, click → `navigateHome()`
- 9 panel tabs: short label + optional live badge
- Active tab: `border-bottom: 2px solid var(--accent-cyan)`, `color: var(--text-primary)`
- Inactive tab: `color: var(--text-tertiary)`, hover → `var(--text-secondary)`
- Click → `navigateToPanel(id)`
- All text: monospace, 11px, UPPERCASE

**Live badges** (compact, right of label):
- SSH: colored dots per server (green=connected, red=error, gray=disconnected)
- LOG: entry count number
- PROC: process count
- PWR: `"!"` if warnings
- Others: no badge or simple count

---

## Step 5: Create PanelWorkspace Component

**File:** `src/renderer/src/components/navigation/PanelWorkspace.tsx`

Renders the active panel at 100% width and height.

```tsx
const PanelWorkspace: React.FC = () => {
  const activePanel = useAppStore((s) => s.activePanel)
  const panel = PANELS.find(p => p.id === activePanel)
  if (!panel) return null
  const Component = panel.component
  return (
    <div style={{ width: '100%', height: '100%', overflow: 'hidden' }}>
      <Component />
    </div>
  )
}
```

Simple wrapper — the panel component handles its own internal layout.

---

## Step 6: Modify App.tsx

**File:** `src/renderer/src/App.tsx`

Replace the design system rendering with navigation-based rendering:

```tsx
// Remove: designs import, DesignComponent logic
// Add: HomeScreen, NavigationBar, PanelWorkspace imports

const currentView = useAppStore((s) => s.currentView)

// In render, replace the content area:
<div style={contentAreaStyle}>
  {currentView === 'home' ? (
    <HomeScreen />
  ) : (
    <div style={{ display: 'flex', flexDirection: 'column', height: '100%' }}>
      <NavigationBar />
      <div style={{ flex: 1, overflow: 'hidden', minHeight: 0 }}>
        <PanelWorkspace />
      </div>
    </div>
  )}
</div>
```

Keep: title bar, StatusBar, CommandPalette, CommandBar, KeyboardManager, ToastContainer. Remove: `Suspense`/`SuspenseFallback` wrapping (panels are direct imports now, not lazy). Remove: `designId` usage.

---

## Step 7: Update KeyboardManager

**File:** `src/renderer/src/components/system/KeyboardManager.tsx`

Update keyboard shortcuts:
- `Ctrl+1` through `Ctrl+9` → `navigateToPanel(N)` (navigate to panel AND switch to panel view)
- `Ctrl+H` or `Ctrl+0` → `navigateHome()`
- `Escape` → if in panel view, `navigateHome()`; if modal open, close modal first
- Keep existing: `Ctrl+K` (palette), `Ctrl+\` (sidebar — remove or repurpose)

---

## Step 8: Create Barrel Export

**File:** `src/renderer/src/components/navigation/index.ts`

```ts
export { HomeScreen } from './HomeScreen'
export { NavigationBar } from './NavigationBar'
export { PanelWorkspace } from './PanelWorkspace'
export { PANELS } from './panels'
```

---

## Files to Create (4)

| File | Purpose |
|------|---------|
| `src/renderer/src/components/navigation/panels.ts` | Panel registry (IDs, labels, glyphs, components) |
| `src/renderer/src/components/navigation/HomeScreen.tsx` | 3x3 card grid with live status |
| `src/renderer/src/components/navigation/NavigationBar.tsx` | 28px tab strip with badges |
| `src/renderer/src/components/navigation/PanelWorkspace.tsx` | Active panel container |
| `src/renderer/src/components/navigation/index.ts` | Barrel export |

## Files to Modify (3)

| File | Changes |
|------|---------|
| `src/renderer/src/store/appStore.ts` | Add NavigationSlice (currentView, activePanel, navigateToPanel, navigateHome) |
| `src/renderer/src/App.tsx` | Replace design system with HomeScreen/NavigationBar/PanelWorkspace conditional rendering |
| `src/renderer/src/components/system/KeyboardManager.tsx` | Update Ctrl+1-9 to navigateToPanel, add Ctrl+H/0 for home, Esc for home |

## Files Preserved (no changes needed)

All 9 panel components, all common components, all backend services/IPC/preload, the store's existing 12 slices, Toast system, StatusBar, CommandPalette/CommandBar — all survive intact.

## What Gets Retired

- `src/renderer/src/components/layout/NavigationSidebar.tsx` — replaced by NavigationBar
- `src/renderer/src/designs/design6/DefaultLayout.tsx` — replaced by HomeScreen+PanelWorkspace
- `src/renderer/src/designs/index.ts` — no longer used by App.tsx (kept in repo but unused)
- `src/renderer/src/components/layout/ResizableLayout.tsx` — no longer needed (panels render full-size)

---

## Verification

1. **Build**: `npm run build` — no TypeScript errors
2. **Launch**: `npm run dev` — app opens to Home Screen with 3x3 card grid
3. **Cards**: All 9 cards show live status lines updating from store
4. **Navigation**: Click card → panel view with nav bar. Click tabs → panel switches. Click HOME → return to grid
5. **Keyboard**: Ctrl+1 through Ctrl+9 navigate to panels. Ctrl+H/Ctrl+0 → home. Esc → home
6. **Panels**: All 9 panels render correctly at full size. All buttons (CONNECT ALL, NEW SESSION, KILL, REFRESH, SAVE, etc.) still work
7. **Styling**: 0px border-radius everywhere, monospace only, dark theme, 50ms transitions, UPPERCASE labels
