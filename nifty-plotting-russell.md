# Plan: Fix PROC Tab to Discover All Processes Across 3 Machines

## Context

The PROC tab (`ClaudeProcessPanel`) only discovers Claude processes on 2 remote SSH servers (Sydney, Southeast). The local MacBook — where the Electron app runs — is completely excluded because it's not an SSH target. Additionally, SSH failures are silently swallowed (returning empty arrays), and the grep pattern `[c]laude` misses some Claude Code child processes (e.g., `node /usr/local/lib/node_modules/@anthropic-ai/claude-code/...`).

**Goal:** Discover all Claude Code processes across all 3 machines (local + 2 SSH servers), surface per-server errors in the UI, and broaden the grep pattern.

---

## Key Design Decision: `ProcessServerId` Type

Adding `'local'` to the existing `ServerId` type would break SSH/tmux/terminal code that assumes all server IDs are SSH targets. Instead, we introduce a `ProcessServerId = ServerId | 'local'` type used **only** in process-related code. This keeps blast radius minimal.

---

## Implementation Steps

### Step 1: Add types — `src/renderer/src/types/index.ts`

After existing `ServerId` (line 5) and constants (line 164), add:

```typescript
export type ProcessServerId = ServerId | 'local'

export const PROCESS_SERVER_IDS: ProcessServerId[] = ['local', 'linode-sydney', 'linode-southeast']

export const PROCESS_SERVERS: Record<ProcessServerId, { id: ProcessServerId; name: string }> = {
  'local': { id: 'local', name: 'MacBook' },
  'linode-sydney': { id: 'linode-sydney', name: 'Sydney' },
  'linode-southeast': { id: 'linode-southeast', name: 'Southeast' },
}
```

### Step 2: Export `parsePsLine` + broaden grep — `src/main/services/process.service.ts`

- **Extract** `parsePsLine` from private method to **exported standalone function** so the local IPC handler can reuse it
- **Broaden** the grep pattern from `"[c]laude"` to `"[c]laude|@anthropic-ai|claude-code"` (line 31)
- Keep `ProcessService` class using the standalone function internally

### Step 3: Add local IPC handlers — `src/main/ipc/processes.ipc.ts`

Add two new handlers inside `registerProcessesHandlers()`:

**`processes:list-local`** — Uses `child_process.exec` (same pattern as existing `local.ipc.ts`) to run the broadened grep command locally. Reuses exported `parsePsLine`. Filters out the Electron app itself (`process.pid` and `ssh-session-control` in command string). Returns `{ success, processes }` matching the SSH handler shape.

**`processes:kill-local`** — Uses `child_process.exec('kill ${pid}')` for local process kill. Returns `{ success, killed }`.

Import `exec` from `child_process` and `parsePsLine` from `process.service.ts`.

### Step 4: Expose in preload — `src/preload/index.ts`

Add to the `processes` object (around line 118):
- `listLocal: () => ipcRenderer.invoke('processes:list-local')`
- `killLocal: (pid: number) => ipcRenderer.invoke('processes:kill-local', pid)`

### Step 5: Update type declarations — `src/renderer/src/types/electron.d.ts`

Add to the `processes` block (line 121-126):
- `listLocal: () => Promise<{ success: boolean; processes?: ClaudeProcess[]; error?: string }>`
- `killLocal: (pid: number) => Promise<{ success: boolean; killed?: boolean; error?: string }>`

### Step 6: Widen store — `src/renderer/src/store/appStore.ts`

Modify `ProcessesSlice` (lines 45-50):
- Change `Record<ServerId, ...>` to `Record<ProcessServerId, ...>` for `processes` and `processesLoading`
- Add `processErrors: Record<ProcessServerId, string | null>` field
- Add `setProcessError(serverId: ProcessServerId, error: string | null)` action
- Add `'local'` key to initial state for all three records (processes, processesLoading, processErrors)

### Step 7: Update actions — `src/renderer/src/actions/processActions.ts`

**`refreshProcesses`:**
- Change type from `ServerId` to `ProcessServerId`
- Iterate `PROCESS_SERVER_IDS` instead of `SERVER_IDS`
- Route `sid === 'local'` to `api().processes.listLocal()`, others to `api().processes.list(sid)`
- On failure: call `store.setProcessError(sid, errorMessage)` with the specific error
- On success: call `store.setProcessError(sid, null)` to clear
- Toast now shows failed count: `"2/3 MACHINES FAILED"` instead of generic message

**`killProcess`:**
- Change type from `ServerId` to `ProcessServerId`
- Route `serverId === 'local'` to `api().processes.killLocal(pid)`, others to `api().processes.kill(serverId, pid)`

### Step 8: Add local polling — `src/renderer/src/hooks/useDataSource.ts`

Add a local process poll **outside** the `for (const sid of SERVER_IDS)` loop (which gates on SSH connection status). The local poll runs unconditionally since it doesn't require SSH:

```typescript
// Poll local processes (no SSH required)
try {
  const result = await api.processes.listLocal()
  if (result?.success && result.processes) {
    store.setProcesses('local', result.processes)
    store.setProcessError('local', null)
  }
} catch { /* skip */ }
```

### Step 9: Update PROC panel UI — `src/renderer/src/components/panels/ClaudeProcessPanel.tsx`

**a) Imports:** Use `PROCESS_SERVER_IDS`, `PROCESS_SERVERS`, `ProcessServerId` instead of SSH-only equivalents.

**b) Row building:** Iterate `PROCESS_SERVER_IDS` instead of `SERVER_IDS`. Use `PROCESS_SERVERS[serverId].name` for the server name column.

**c) Loading check:** `PROCESS_SERVER_IDS.some(id => processesLoading[id])`

**d) Machine status bar** — Add between `<PanelShell>` and `<Table>`:
- Shows `"3/3 MACHINES"` in green when all ok, or `"2/3 MACHINES"` in amber with red error text per failed server
- Compact single-line bar, monospace, matching existing terminal aesthetic
- Read `processErrors` from store

**e) No changes** to columns, sorting, kill flow, ConfirmDialog, or visual theme.

### Step 10: Verify tab badge — `src/renderer/src/components/navigation/NavigationBar.tsx`

The existing badge uses `Object.values(processes).flat().length`. Since we add a `'local'` key to the processes record, `Object.values` will automatically include local processes. **No code change needed** — just verify.

---

## Files Modified (10 files)

| File | Change |
|------|--------|
| `src/renderer/src/types/index.ts` | Add `ProcessServerId`, `PROCESS_SERVER_IDS`, `PROCESS_SERVERS` |
| `src/main/services/process.service.ts` | Export `parsePsLine`, broaden grep pattern |
| `src/main/ipc/processes.ipc.ts` | Add `processes:list-local` and `processes:kill-local` handlers |
| `src/preload/index.ts` | Expose `listLocal()` and `killLocal()` |
| `src/renderer/src/types/electron.d.ts` | Add type declarations for new methods |
| `src/renderer/src/store/appStore.ts` | Widen to `ProcessServerId`, add `processErrors` state |
| `src/renderer/src/actions/processActions.ts` | Route local vs SSH, propagate per-server errors |
| `src/renderer/src/hooks/useDataSource.ts` | Add local process polling |
| `src/renderer/src/components/panels/ClaudeProcessPanel.tsx` | Iterate all 3 machines, add status bar |
| `src/renderer/src/components/navigation/NavigationBar.tsx` | Verify only (no change expected) |

## Edge Cases Handled

- **Self-filtering:** Filter Electron app's own PID (`process.pid`) and `ssh-session-control` command strings from local results
- **macOS/Linux ps compatibility:** Same `ps aux` 11-column format on both; `parsePsLine` works unchanged
- **SSH disconnect:** Per-server error stored and displayed; local poll runs independently
- **Grep self-match:** `[c]laude` bracket trick already prevents grep matching itself
- **Type widening safety:** `ProcessServerId = ServerId | 'local'` — all existing `ServerId` call sites remain valid

## Verification

1. Open PROC tab — confirm 3 server names appear (MacBook, Sydney, Southeast)
2. Run `claude` locally — verify it appears with server = "MacBook"
3. Verify the Electron app itself does NOT appear in local results
4. Disconnect one SSH server — verify status bar shows `"2/3 MACHINES"` with red error for the failed server
5. Kill a local process — verify ConfirmDialog shows "MacBook" and kill succeeds
6. Check PROC tab badge counts processes from all 3 machines
7. Wait 5+ seconds — verify polling updates all 3 machines
8. Cross-check total count against `ps aux | grep claude` run manually on each machine
