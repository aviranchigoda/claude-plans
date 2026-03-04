# Debug: Electron App Black Screen

## Context

The Electron app opens but displays a black content area. The custom frameless title bar and window controls render correctly, meaning React mounts and App.tsx renders past the loading screen. The issue is in the content area where the lazy-loaded TelemetryGrid design component renders.

## Root Cause

**`react-resizable-panels` API mismatch in `ResizableLayout.tsx`**

The installed version of `react-resizable-panels` exports `Group`, `Panel`, `Separator` (not `PanelGroup`/`PanelResizeHandle`). The API for `Group` uses **`orientation`** prop, not `direction`. Our `ResizableLayout` wrapper passes `direction={direction}` which is an unknown prop — it gets silently ignored via `...rest` spread onto the HTML div.

As a result, ALL `PanelGroup` instances default to `orientation="horizontal"`, including the ones that should be vertical. The main content area (which should stack Top/Middle/Bottom rows vertically) renders them horizontally instead, creating a completely broken layout.

Additionally, the `Separator` component does NOT have an `onDragging` prop. Our `LayoutHandle` passes `onDragging` which gets silently spread onto the div element as an unknown HTML attribute. The drag-state visual feedback never activates.

### Evidence

From `node_modules/react-resizable-panels/dist/react-resizable-panels.d.ts`:
- **GroupProps**: `orientation?: "horizontal" | "vertical"` (line 134) — NOT `direction`
- **SeparatorProps**: `className`, `disabled`, `elementRef`, `id`, `style` (lines 349-384) — NO `onDragging`

From our code in `src/renderer/src/components/layout/ResizableLayout.tsx`:
- Line 22: `<PanelGroup direction={direction} ...>` — passes wrong prop name
- Line 119: `<PanelResizeHandle onDragging={...}>` — passes nonexistent prop

## Fix Plan

### File 1: `src/renderer/src/components/layout/ResizableLayout.tsx`

**Fix 1 — Group `direction` → `orientation`** (line 22):
```tsx
// BEFORE:
<PanelGroup direction={direction} ...>

// AFTER:
<PanelGroup orientation={direction} ...>
```

**Fix 2 — Remove `onDragging` from Separator** (lines 116-127):
Replace the `onDragging` approach with pointer event listeners on the hit-area div to track drag state, since the library doesn't expose a drag callback:
```tsx
// Use onMouseDown/onMouseUp on the hit area div to approximate drag state
<PanelResizeHandle className={className} style={handleStyle}>
  <div
    style={hitAreaStyle}
    onMouseEnter={() => setHovered(true)}
    onMouseLeave={() => { setHovered(false); setDragging(false) }}
    onMouseDown={() => setDragging(true)}
    onMouseUp={() => setDragging(false)}
  />
</PanelResizeHandle>
```

### File 2: `src/main/index.ts` (temporary debug aid)

Add `mainWindow.webContents.openDevTools()` after `mainWindow.on('ready-to-show', ...)` to verify the fix and check for any remaining console errors. Remove after confirming the fix.

## Verification

1. `npx electron-vite build` — compiles without errors
2. `npm run dev` — Electron window opens with:
   - Title bar visible (28px custom frameless bar)
   - Content area shows 9 panels in a resizable grid layout
   - Top row: SSH | Tmux | Claude | Power (stacked horizontally)
   - Middle row: Telemetry | Log Stream
   - Bottom row: SSH Config | Terminal | Status
   - Sidebar visible on left with navigation tree
   - Drag handles between panels are visible and respond to hover/drag
3. DevTools console shows no React errors or warnings about unknown props
