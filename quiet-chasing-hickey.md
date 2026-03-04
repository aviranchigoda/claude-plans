# Live Diagnostics Visualization System — 10 Concepts

## Context

The SSH Session Control app has a working command tile grid (Quick Execute) and a Live Diagnostics panel showing latency/packet loss/throughput. Currently, clicking a command tile runs it and shows raw text output. The goal is to transform this into a rich diagnostic visualization system where clicking a command tile triggers a structured, animated visualization in the Live Diagnostics panel — memory pressure heatmaps, flame graphs, socket state machines, liquid entropy tanks, etc.

Three reference specs define the system:
- `unified-architecture.md` — 3-layer architecture (primitives → parsers → concepts)
- `diagnostics-ascii-sketches.md` — Pixel-level ASCII layouts for all 10 concepts
- `ELECTRON-UI-SPEC.md` — Design tokens, colors, animation rules, anti-patterns

---

## Architecture Overview

```
LAYER 3: CONCEPTS (10 layout components, ~80-150 lines each)
    MemoryPressure, DiskWaterfall, ProcessFlame, SocketStateMachine,
    LoadTrajectory, KernelBuffers, SessionTimeline, InodeDensity,
    CpuCoreMatrix, EntropyPool
        ↑ receives parsed data via props
LAYER 2: PARSERS (10 pure .ts files, ~40-80 lines each, zero React)
    parse-free, parse-df, parse-top, parse-netstat, parse-uptime,
    parse-meminfo, parse-who, parse-df-inode, parse-proc-stat, parse-entropy
        ↑ called by diagnostics-viz-store
LAYER 1: PRIMITIVES (shared viz components, ~60-120 lines each)
    GaugeBar*, Sparkline*, RingGauge, Treemap, FlameGraph, GanttChart,
    StateDiagram, LiquidTank, AreaChart, HeatGrid
    + MetricRow, StateBadge, AlertBox, AnimationWrapper
    (* = enhance existing component, not create new)
```

Data flow: Tile click → SSH execute → command-store updates → diagnostics-viz-store parses stdout → LiveDiagnostics renders DiagnosticsRouter → concept component composes primitives.

---

## Existing Components to Reuse

| Component | Path | Reuse Strategy |
|-----------|------|----------------|
| GaugeBar | `shared/GaugeBar.tsx` | Enhance: add `label`, `valueLabel`, `thresholds`, `pulse` props |
| Sparkline | `shared/Sparkline.tsx` | Reuse as-is for SVG sparklines. Create separate `UnicodeSparkline` for text-mode (▁▂▃) |
| DataTable | `shared/DataTable.tsx` | Reuse as-is for process/socket tables |
| KeyValue | `shared/KeyValue.tsx` | Reuse as-is (maps to MetricRow concept) |
| PanelHeader | `shared/PanelHeader.tsx` | Reuse for DiagnosticsShell header |
| output-parsers/ | `ssh/output-parsers/*` | Keep for QuickExecute smart output. New `parsers/` dir for pure-function diagnostics parsers |

---

## Phase A: Foundations

### A1. Create `src/renderer/src/utils/thresholds.ts`
Shared threshold color logic used by all primitives:
```typescript
export function getThresholdColor(value: number, warn?: number, critical?: number): string
export function getLoadColor(load: number, cores: number): string
export function getHealthStatus(value: number, warn: number, critical: number): 'healthy' | 'warning' | 'critical'
```

### A2. Create `src/renderer/src/utils/animation.ts`
Shared animation timing constants:
```typescript
export const ANIM = {
  ENTRANCE: 200, STAGGER: 60, DATA_TRANSITION: 150,
  PULSE_CYCLE: 2000, WAVE_CYCLE: 4000
}
```

### A3. Create `src/renderer/src/styles/viz.css`
All visualization-specific CSS: shell styles, primitive classes, entrance animations, keyframes (diag-fade-in, diag-slide-up, gauge-pulse, state-pulse, liquid-wave, particle-travel, metric-update). Import from globals.css.

---

## Phase B: Core Primitives — `src/renderer/src/components/shared/viz/`

### B1. Enhance existing GaugeBar
Add props to existing `shared/GaugeBar.tsx`: `label`, `valueLabel`, `thresholds` (boolean for auto-coloring), `pulse` (animation when >90%).

### B2. Create `MetricRow.tsx`
Label + value + optional inline gauge. Wraps `KeyValue` pattern but with viz-specific defaults (no edit mode, tighter layout).

### B3. Create `StateBadge.tsx`
Colored dot + verdict text. Status: healthy/warning/critical/info.

### B4. Create `AlertBox.tsx`
Warning/error container with severity border color.

### B5. Create `AnimationWrapper.tsx`
Entrance animation HOC: fade, slide-up, slide-right, scale. Accepts delay for staggering.

### B6. Create `UnicodeSparkline.tsx`
Unicode block sparkline (▁▂▃▄▅▆▇█) with label prefix, current value, trend arrow. Different from existing SVG Sparkline.

### B7. Create `index.ts` barrel export

---

## Phase C: Advanced Primitives — `src/renderer/src/components/shared/viz/`

### C1. `AreaChart.tsx` — SVG line/area chart with fill, threshold lines (SATURATED, OVERLOADED dashed markers), multiple series
### C2. `HeatGrid.tsx` — NxM colored cell grid with configurable colorScale, cellSize, gap
### C3. `RingGauge.tsx` — SVG concentric arc gauge (300° sweep), center label, per-ring color thresholds
### C4. `Treemap.tsx` — Squarified treemap layout with labeled cells, hover tooltips
### C5. `FlameGraph.tsx` — Nested horizontal rectangles, width proportional to value, depth = tree depth, hover expansion
### C6. `GanttChart.tsx` — Horizontal timeline bars with active/ended/crashed status, NOW line
### C7. `StateDiagram.tsx` — SVG node graph with positioned nodes, edges, animated particle dots traveling along edges
### C8. `LiquidTank.tsx` — SVG tank with animated sine wave surface, gradient fill, threshold color changes
### C9. Update `index.ts` barrel with all new exports

---

## Phase D: Pure-Function Parsers — `src/renderer/src/components/ssh/parsers/`

### D1. `types.ts` — All 10 parsed data interfaces: FreeData, DfData, TopData, NetstatData, UptimeData, MeminfoData, WhoData, DfInodeData, ProcStatData, EntropyData + `ParsedDiagnostics` discriminated union

### D2-D11. Parser files (pure .ts, zero React, always return null on failure):
- `parse-free.ts` — `free -h` → FreeData (mem/swap totals, used, free, available, buffers, cached)
- `parse-df.ts` — `df -h` → DfData (mounts with filesystem, size, used, avail, usePercent)
- `parse-top.ts` — `top -bn1` → TopData (load, tasks, cpuPercent, processes)
- `parse-netstat.ts` — `netstat/ss` → NetstatData (sockets, stateCounts)
- `parse-uptime.ts` — `uptime` → UptimeData (uptime string, seconds, users, load)
- `parse-meminfo.ts` — `/proc/meminfo` → MeminfoData (fields, categories, active/inactive, slab, hugepages)
- `parse-who.ts` — `who`/`last` → WhoData (sessions, lastEntries with login/logout times)
- `parse-df-inode.ts` — `df -i` → DfInodeData (mounts with bytes + inode dual usage, divergence, health)
- `parse-proc-stat.ts` — `/proc/stat` → ProcStatData (per-core user/system/iowait/irq/idle, aggregate)
- `parse-entropy.ts` — `entropy_avail` → EntropyData (available, poolSize, fillPercent, sources)

### D12. `registry.ts` — Command regex → parser mapping + `parseCommandOutput()` function
### D13. `index.ts` — Barrel export

---

## Phase E: Diagnostics Visualization Store

### E1. Create `src/renderer/src/stores/diagnostics-viz-store.ts`
```typescript
interface DiagnosticsVizState {
  activeDiagnostic: ParsedDiagnostics | null
  rawStdout: string
  serverId: string
  history: Partial<Record<string, any[]>>  // max 60 entries per type for sparklines
  setDiagnostic: (parsed, raw, server) => void
  clearDiagnostic: () => void
}
```
Separate from existing `diagnostics-store.ts` (which handles latency/polling/alerts). This store manages which concept visualization is active and accumulates history for sparklines/trajectories.

### E2. Add 4 new preset commands to `command-store.ts`
```typescript
{ command: 'cat /proc/meminfo', category: 'SYS' },      // → KernelBuffers
{ command: 'df -i', category: 'SYS' },                   // → InodeDensity
{ command: 'cat /proc/stat', category: 'SYS' },          // → CpuCoreMatrix
{ command: 'cat /proc/sys/kernel/random/entropy_avail', category: 'SYS' }, // → EntropyPool
```
Also add `extractOutputSummary` cases for the 4 new commands.

---

## Phase F: Router & Shell — `src/renderer/src/components/ssh/diagnostics/`

### F1. `DiagnosticsShell.tsx`
Shared chrome: title bar (concept name + server badge + UTC timestamp), dashed separator, scrollable content area. All concepts render inside this.

### F2. `RawOutput.tsx`
Fallback for unrecognized commands — monospace scrollable pre-formatted text.

### F3. `DiagnosticsRouter.tsx`
Switch on `activeDiagnostic.type` → render the matching concept component. Falls back to RawOutput. ~40 lines.

### F4. `index.ts` barrel

---

## Phase G: 10 Concept Layout Components — `src/renderer/src/components/ssh/diagnostics/`

Each concept is ~80-150 lines. Zero CSS, zero parsing. Receives typed data via props, composes primitives from `shared/viz/`.

### G1. `MemoryPressure.tsx` (Concept 1)
Trigger: `free -h`. Layout: Physical memory MetricRows → main GaugeBar → kernel accounting bar chart (buffers/cached/slab/anon) → pressure HeatGrid (16x3) → swap section → memory trend Sparkline → StateBadge verdict.

### G2. `DiskWaterfall.tsx` (Concept 2)
Trigger: `df -h`. Layout: Per-mount sections (mount header → GaugeBar with % → R/W UnicodeSparklines) → aggregate totals → aggregate I/O AreaChart.

### G3. `ProcessFlame.tsx` (Concept 3)
Trigger: `top -bn1`. Layout: System load gauges (1m/5m/15m) → task/CPU/MEM summary bars → FlameGraph (process tree) → top 5 consumers DataTable → process state badges.

### G4. `SocketStateMachine.tsx` (Concept 4)
Trigger: `netstat/ss`. Layout: TCP StateDiagram with particle flow edges → active sockets DataTable → summary MetricRows with state counts.

### G5. `LoadTrajectory.tsx` (Concept 5)
Trigger: `uptime`. Layout: Uptime duration display → RingGauge (3 concentric rings for 1m/5m/15m load) → trajectory AreaChart with SATURATED/OVERLOADED threshold lines → direction indicators → StateBadge verdict.

### G6. `KernelBuffers.tsx` (Concept 6)
Trigger: `cat /proc/meminfo`. Layout: Total physical → Treemap (cached/anon/slab/buffers/pagetables/free proportional cells) → active/inactive GaugeBars → slab detail → hugepages.

### G7. `SessionTimeline.tsx` (Concept 7)
Trigger: `who`/`last`. Layout: Active sessions count → GanttChart (per-user timeline bars, active/ended/crashed) → session detail DataTable → concurrent sessions AreaChart.

### G8. `InodeDensity.tsx` (Concept 8)
Trigger: `df -i`. Layout: Per-mount dual GaugeBars (bytes vs inodes side-by-side) → health StateBadge per mount → divergence AlertBox when inode% diverges from byte% by >20pts.

### G9. `CpuCoreMatrix.tsx` (Concept 9)
Trigger: `cat /proc/stat`. Layout: CPU model/cores/governor header → core matrix (per-core filled squares with stacked user/sys/iowait/irq layers) → aggregate CPU GaugeBars → core history AreaChart → imbalance detector.

### G10. `EntropyPool.tsx` (Concept 10)
Trigger: `entropy_avail`. Layout: LiquidTank (animated sine wave surface, fill% = entropy/pool) → entropy drain/fill AreaChart → drain events DataTable → entropy sources DataTable → StateBadge health verdict.

### G11. `index.ts` barrel

---

## Phase H: Integration

### H1. Modify `LiveDiagnostics.tsx`
Import DiagnosticsRouter and diagnostics-viz-store. When `activeDiagnostic` is set, render `<DiagnosticsRouter />` with a `[← DEFAULT]` button to clear and return to existing latency/throughput view. Existing metrics remain the default view — concept viz is an overlay.

### H2. Modify `QuickExecute.tsx`
After command execution completes, call:
```typescript
const parsed = parseCommandOutput(command, stdout)
useDiagnosticsVizStore.getState().setDiagnostic(parsed, stdout, selectedServerId)
```
~3 lines added.

### H3. Modify `globals.css`
Add `@import './viz.css';`

### H4. Fix red border bug
Scope running-state styles to individual tile only (not category container). Add `outline: none` to grid container focus state if needed.

---

## File Tree (New & Modified)

```
src/renderer/src/
├── utils/
│   ├── thresholds.ts                     ← NEW (Phase A)
│   └── animation.ts                      ← NEW (Phase A)
├── styles/
│   ├── globals.css                       ← MODIFY (import viz.css)
│   └── viz.css                           ← NEW (Phase A)
├── components/
│   ├── shared/
│   │   ├── GaugeBar.tsx                  ← MODIFY (add props)
│   │   └── viz/                          ← NEW DIRECTORY
│   │       ├── index.ts
│   │       ├── MetricRow.tsx
│   │       ├── StateBadge.tsx
│   │       ├── AlertBox.tsx
│   │       ├── AnimationWrapper.tsx
│   │       ├── UnicodeSparkline.tsx
│   │       ├── AreaChart.tsx
│   │       ├── HeatGrid.tsx
│   │       ├── RingGauge.tsx
│   │       ├── Treemap.tsx
│   │       ├── FlameGraph.tsx
│   │       ├── GanttChart.tsx
│   │       ├── StateDiagram.tsx
│   │       └── LiquidTank.tsx
│   └── ssh/
│       ├── parsers/                      ← NEW DIRECTORY
│       │   ├── index.ts
│       │   ├── types.ts
│       │   ├── registry.ts
│       │   ├── parse-free.ts
│       │   ├── parse-df.ts
│       │   ├── parse-top.ts
│       │   ├── parse-netstat.ts
│       │   ├── parse-uptime.ts
│       │   ├── parse-meminfo.ts
│       │   ├── parse-who.ts
│       │   ├── parse-df-inode.ts
│       │   ├── parse-proc-stat.ts
│       │   └── parse-entropy.ts
│       ├── diagnostics/                  ← NEW DIRECTORY
│       │   ├── index.ts
│       │   ├── DiagnosticsRouter.tsx
│       │   ├── DiagnosticsShell.tsx
│       │   ├── RawOutput.tsx
│       │   ├── MemoryPressure.tsx
│       │   ├── DiskWaterfall.tsx
│       │   ├── ProcessFlame.tsx
│       │   ├── SocketStateMachine.tsx
│       │   ├── LoadTrajectory.tsx
│       │   ├── KernelBuffers.tsx
│       │   ├── SessionTimeline.tsx
│       │   ├── InodeDensity.tsx
│       │   ├── CpuCoreMatrix.tsx
│       │   └── EntropyPool.tsx
│       ├── LiveDiagnostics.tsx           ← MODIFY (Phase H)
│       └── QuickExecute.tsx              ← MODIFY (Phase H)
├── stores/
│   ├── diagnostics-viz-store.ts          ← NEW (Phase E)
│   └── command-store.ts                  ← MODIFY (4 new presets)
```

**New files: ~40 | Modified files: ~5 | Avg ~80-120 lines per file**

---

## Implementation Order

| Step | Phase | Files | Depends On |
|------|-------|-------|------------|
| 1 | A | thresholds.ts, animation.ts, viz.css | Nothing |
| 2 | B | MetricRow, StateBadge, AlertBox, AnimationWrapper, UnicodeSparkline, GaugeBar enhancement, viz/index.ts | Step 1 |
| 3 | C | AreaChart, HeatGrid, RingGauge, Treemap, FlameGraph, GanttChart, StateDiagram, LiquidTank | Step 1 |
| 4 | D | types.ts, 10 parsers, registry.ts, parsers/index.ts | Nothing (parallel with 1-3) |
| 5 | E | diagnostics-viz-store.ts, command-store.ts mods | Step 4 |
| 6 | F | DiagnosticsShell, RawOutput, DiagnosticsRouter | Steps 2, 5 |
| 7 | G | 10 concept components | Steps 2, 3, 4, 6 |
| 8 | H | LiveDiagnostics mod, QuickExecute mod, globals.css mod, red border fix | Steps 5, 6, 7 |

Steps 1-4 can run in parallel. Step 5 needs 4. Step 6 needs 2+5. Step 7 needs everything before it. Step 8 is final wiring.

---

## Verification

1. **TypeScript**: `npx tsc --noEmit -p tsconfig.web.json` — zero errors
2. **Build**: `npx electron-vite build` — successful build
3. **Visual check**: Launch app, navigate to SSH panel:
   - Grid view shows all presets including 4 new SYS commands
   - Click `free -h` → Live Diagnostics shows Memory Pressure concept with gauge bars, heatmap, sparkline
   - Click `df -h` → Disk Waterfall with per-mount gauges and sparklines
   - Click `uptime` → Load Trajectory with ring gauges and area chart
   - Click `netstat -tlnp` → Socket State Machine with animated particle diagram
   - Click `top -bn1 | head -20` → Process Flame with flame graph
   - Click `cat /proc/meminfo` → Kernel Buffers treemap
   - Click `who` → Session Timeline gantt chart
   - Click `df -i` → Inode Density dual gauges
   - Click `cat /proc/stat` → CPU Core Matrix
   - Click `cat /proc/sys/kernel/random/entropy_avail` → Entropy Pool liquid tank
   - `[← DEFAULT]` button returns to latency/packet loss view
   - Unrecognized commands fall back to raw text output
   - No red border bug on tile click
4. **Edge cases**: Disconnected server shows error, empty output falls back to raw, piped commands match parsers correctly
