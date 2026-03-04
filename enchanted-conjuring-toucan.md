# Forensic Debug Plan: CodexBridge `error` Status Handling

## Context

Cloud tasks submitted via the New Task interface succeed at the CLI level (exit_code=0, task URL returned) but fail on OpenAI's backend, resulting in `status: 'error'` with "no diff". 23 tasks over 7 days are affected. The Codex Cloud backend failure is **external** (environment/quota issue on OpenAI's side), but the app has **10 confirmed bugs** that cause `error`-status tasks to be invisible, miscounted, crash views, or be excluded from actions across the entire UI. The `CodexTask.status` type at `src/renderer/src/types/index.ts:5` correctly includes `'error'`, but most views were written only handling `'failed'`.

---

## Bug Inventory (10 bugs, 7 files)

| # | File | Severity | Summary |
|---|------|----------|---------|
| 1 | `PipelineView.tsx:51-56` | **CRITICAL** | `groups` missing `error: []` — causes TypeError on keyboard nav, tasks vanish |
| 2 | `DenseTableView.tsx:56,146-153,303-306` | HIGH | `error` missing from statusCounts, filter dropdown, and footer |
| 3 | `IntelligenceView.tsx:13,76,120` | HIGH | `statusVariant` + metrics + failure analysis all ignore `error` |
| 4 | `OperationsView.tsx:17-27,29-39,141-144` | HIGH | `statusIcon`/`statusColor`/pipeline filter all missing `error` |
| 5 | `TelemetryView.tsx:30,119,169-174` | HIGH | `statusVariant` + failedCount + pipeline panel missing `error` |
| 6 | `MasterDetailView.tsx:88,250` | MEDIUM | Ctrl+R and REVIEW button exclude `error` tasks |
| 7 | `DenseTableView.tsx:101,265,370` | MEDIUM | Same REVIEW exclusion in keyboard, row button, expanded row |
| 8 | `PipelineView.tsx:129,184` | MEDIUM | Same REVIEW exclusion in keyboard + inspector button |
| 9 | `codex.service.ts:196,215` | LOW | Console logs lack correlation IDs and duration |
| 10 | `codex.service.ts:77-79` | LOW | `list()` has no structured logging for parse debugging |

---

## Ordered Implementation Steps

### Step 1: Fix PipelineView.tsx (Bugs 1, 8)

**File:** `src/renderer/src/pages/tasks/PipelineView.tsx`

1a. **Line 51-56** — Add `error: []` to `groups` initialization:
```typescript
// BEFORE
const groups: Record<PipelineStage, CodexTask[]> = {
  queued: [], running: [], ready: [], failed: []
}
// AFTER
const groups: Record<PipelineStage, CodexTask[]> = {
  queued: [], running: [], ready: [], failed: [], error: []
}
```
This fixes the TypeError at line 71 where `columns['error'].findIndex()` is called on `undefined`, and makes error tasks visible in their own pipeline column.

1b. **Line 129** — Extend Ctrl+R condition to include `error`:
```
(selectedTask.status === 'ready' || selectedTask.status === 'failed')
→ add: || selectedTask.status === 'error'
```

1c. **Line 184** — Extend REVIEW button render condition:
```
(selectedTask.status === 'ready' || selectedTask.status === 'failed')
→ add: || selectedTask.status === 'error'
```

### Step 2: Fix DenseTableView.tsx (Bugs 2, 7)

**File:** `src/renderer/src/pages/tasks/DenseTableView.tsx`

Note: `statusVariant()` at line 9-16 already handles `'error'` correctly — no change needed.

2a. **Line 56** — Add `error: 0` to statusCounts:
```typescript
{ ready: 0, running: 0, queued: 0, failed: 0, cancelled: 0, error: 0 }
```

2b. **After line 152** — Add ERROR option to status filter dropdown:
```html
<option value="error">ERROR</option>
```

2c. **After line 306** — Add error count to footer:
```tsx
<span className="text-accent-red text-xs font-mono tabular-nums">{statusCounts.error} ERROR</span>
```

2d. **Line 101** — Extend Ctrl+R keyboard condition:
```
(task.status === 'ready' || task.status === 'failed')
→ add: || task.status === 'error'
```

2e. **Line 265** — Extend inline REVIEW [R] button condition:
```
(task.status === 'ready' || task.status === 'failed')
→ add: || task.status === 'error'
```

2f. **Line 370** — Extend ExpandedRow REVIEW button condition:
```
(task.status === 'ready' || task.status === 'failed')
→ add: || task.status === 'error'
```

### Step 3: Fix MasterDetailView.tsx (Bug 6)

**File:** `src/renderer/src/pages/tasks/MasterDetailView.tsx`

Note: `statusVariant()` at line 18 already handles `error`. Error MetaRow at line 218 already handles `error`. Only REVIEW conditions are missing.

3a. **Line 88** — Extend Ctrl+R keyboard condition:
```
(task.status === 'ready' || task.status === 'failed')
→ add: || task.status === 'error'
```

3b. **Line 250** — Extend REVIEW button render condition:
```
(selectedTask.status === 'ready' || selectedTask.status === 'failed')
→ add: || selectedTask.status === 'error'
```

### Step 4: Fix IntelligenceView.tsx (Bug 3)

**File:** `src/renderer/src/pages/dashboard/IntelligenceView.tsx`

4a. **Line 13** — Add `case 'error':` to statusVariant:
```typescript
case 'failed': case 'cancelled': case 'error': return 'error'
```

4b. **Line 76** — Include `error` in failed metric count:
```typescript
const failed = tasks.filter((t) => t.status === 'failed' || t.status === 'error').length
```

4c. **Line 120** — Include `error` in failure analysis:
```typescript
const failedTasks = tasks.filter((t) => t.status === 'failed' || t.status === 'error')
```

### Step 5: Fix OperationsView.tsx (Bug 4)

**File:** `src/renderer/src/pages/dashboard/OperationsView.tsx`

5a. **Line 17-27** — Add `error` case to `statusIcon()`:
```typescript
case 'error': return '✕'    // before the default case
```

5b. **Line 29-39** — Add `error` case to `statusColor()`:
```typescript
case 'error': return 'text-accent-red'    // before the default case
```

5c. **Line 144** — Include `error` in failed pipeline column filter:
```typescript
const failed = tasks.filter((t) => t.status === 'failed' || t.status === 'cancelled' || t.status === 'error')
```

### Step 6: Fix TelemetryView.tsx (Bug 5)

**File:** `src/renderer/src/pages/dashboard/TelemetryView.tsx`

6a. **Line 30** — Add `case 'error':` to statusVariant:
```typescript
case 'failed': case 'cancelled': case 'error': return 'error'
```

6b. **Line 119** — Split error count from failed count for distinct display:
```typescript
const failedCount = tasks.filter((t) => t.status === 'failed').length
const errorCount = tasks.filter((t) => t.status === 'error').length
```

6c. **After line 173** — Add ERROR row to Task Pipeline panel:
```tsx
<div className="flex"><span className="text-text-secondary w-20">ERROR</span><span className="text-accent-red tabular-nums">{errorCount}</span></div>
```

### Step 7: Improve CodexService Logging (Bugs 9, 10)

**File:** `src/main/services/codex.service.ts`

7a. **Line 184-196** — Add correlation ID and duration to `runCommand`:
```typescript
const cid = Date.now().toString(16).slice(-4)
// Replace line 196:
console.log(`[CODEX:${cid}] spawn args[0..3]:`, args.slice(0, 4).join(' '), '...')
// Replace line 215:
const duration = endedAt.getTime() - startedAt.getTime()
console.log(`[CODEX:${cid}] exit=${code} duration=${duration}ms stdout=${stdout.length}B stderr=${stderr.length}B`)
// Replace line 217:
console.error(`[CODEX:${cid}] stderr:`, stderr.substring(0, 500))
```

7b. **Line 261** — Add `duration_ms` to transcript:
```typescript
`duration_ms=${endedAt.getTime() - startedAt.getTime()}`,
```
(Insert after the `ended_at=` line)

7c. **Line 77-79** — Add structured logging to `list()`:
```typescript
async list(limit = 20): Promise<{ success: boolean; output: string; error?: string }> {
  const result = await this.runCommand(['cloud', 'list', '--json', '--limit', String(limit)])
  if (result.success) {
    console.log(`[CODEX] list: ok, ${result.output.length}B`)
  } else {
    console.error(`[CODEX] list: fail, error="${result.error?.substring(0, 200)}"`)
  }
  return result
}
```

### Step 8: Create Documentation Deliverables

Create `docs/debug/` directory and these 5 files:

- **`forensic-report.md`** — Executive summary, incident narrative with timestamps, root causes with evidence, what was fixed, residual risks
- **`error-catalog.csv`** — Columns: `bug_id,file,line,severity,symptom,mechanism,fix_applied,status`; one row per bug
- **`event-timeline.md`** — Chronological reconstruction: first failure (2026-02-23) through diagnostic (2026-03-02), submission flow trace for a failing task, exact point where success diverges from failure
- **`root-cause-matrix.md`** — Maps: symptom → mechanism → code location → fix → verification evidence per bug
- **`fix-verification.md`** — Build output, manual test matrix, verification commands

### Step 9: Build Verification

Run `npm run build` after each file change to confirm TypeScript compilation succeeds. Final verification: full clean build with all changes applied.

---

## Files Modified (Summary)

| File | Changes |
|------|---------|
| `src/renderer/src/pages/tasks/PipelineView.tsx` | Add `error:[]` to groups; extend 2 REVIEW conditions |
| `src/renderer/src/pages/tasks/DenseTableView.tsx` | Add to statusCounts, dropdown, footer; extend 3 REVIEW conditions |
| `src/renderer/src/pages/tasks/MasterDetailView.tsx` | Extend 2 REVIEW conditions |
| `src/renderer/src/pages/dashboard/IntelligenceView.tsx` | Fix statusVariant; include error in 2 failure counts |
| `src/renderer/src/pages/dashboard/OperationsView.tsx` | Add error to statusIcon, statusColor, pipeline filter |
| `src/renderer/src/pages/dashboard/TelemetryView.tsx` | Fix statusVariant; add errorCount; add ERROR pipeline row |
| `src/main/services/codex.service.ts` | Correlation IDs, duration tracking, structured list logging |

## Files Created

| File | Purpose |
|------|---------|
| `docs/debug/forensic-report.md` | Executive report |
| `docs/debug/error-catalog.csv` | Structured error inventory |
| `docs/debug/event-timeline.md` | Chronological incident timeline |
| `docs/debug/root-cause-matrix.md` | Symptom→fix mapping |
| `docs/debug/fix-verification.md` | Test results and verification |

## Verification Plan

1. `npm run build` — must compile cleanly after all changes
2. Manual: Open PipelineView with error tasks in store → verify ERROR column shows tasks, keyboard nav works
3. Manual: Open DenseTableView → verify ERROR in filter dropdown, footer shows count
4. Manual: Open IntelligenceView → verify FAILED metric includes error tasks
5. Manual: Open OperationsView → verify error tasks in FAILED column with red `✕`
6. Manual: Open TelemetryView → verify ERROR row in pipeline panel
7. Manual: Select error task in any view → verify REVIEW button appears, Ctrl+R works
8. Check main process logs for `[CODEX:xxxx]` correlation format
