# SSH Connections UI — Steps 6-9 Implementation Plan

## Context

Steps 1-5 are complete: bug fixes, Zustand stores, hooks, shared components, and all SSH view panels have been created. The new `SSHConnectionsView` component exists but is not wired into the app. Two IPC handlers (`ssh:negotiated`, `local:execute`) referenced by the stores don't exist yet. This plan covers the final integration, backend stubs, accessibility, and polish to make the SSH view fully functional.

---

## Step 6: Layout Integration

**Goal:** Replace the old `SSHConnectionPanel` with `SSHConnectionsView` in the panel navigation system.

The app uses a Home/Panel architecture (NOT the designs registry). When Panel 1 (SSH) is selected from the NavigationBar, `PanelWorkspace` renders it. We swap the component mapping.

### 6a. Update PanelWorkspace to use SSHConnectionsView

**File:** `src/renderer/src/components/navigation/PanelWorkspace.tsx`

- Replace import of `SSHConnectionPanel` with `SSHConnectionsView` from `@/components/ssh/SSHConnectionsView`
- Change `PANEL_COMPONENTS[1]` from `SSHConnectionPanel` to `SSHConnectionsView`
- Keep all other panel mappings (2-9) unchanged

### 6b. Update panels barrel export (if needed)

**File:** `src/renderer/src/components/panels/index.ts`

- Check if `SSHConnectionPanel` is still imported elsewhere. If only PanelWorkspace used it, no barrel change needed since we import directly from `@/components/ssh/SSHConnectionsView`.

### 6c. Ensure SSHConnectionsView fills available space

The `PanelWorkspace` container already has `flex: 1, minHeight: 0, overflow: 'auto'`. The `SSHConnectionsView` already uses `height: '100%'`. This should work out of the box — verify visually.

**Note on TabBar:** The existing `NavigationBar` (`components/navigation/NavigationBar.tsx`) already provides 9 tabs with SSH as tab 1. The `shared/TabBar.tsx` created in Step 4 is an alternative component — we do NOT replace NavigationBar with it, as that would break the existing navigation system. TabBar remains available for future use.

---

## Step 7: Backend Enhancements

**Goal:** Add missing IPC handlers that the new stores reference, and wire them through the preload bridge.

### 7a. Add `ssh:negotiated` IPC handler

**File:** `src/main/ipc/ssh.ipc.ts` (append inside `registerSSHHandlers`)

The ssh2 `Client` stores negotiated algorithm info internally after handshake. We access it best-effort:

```typescript
ipcMain.handle('ssh:negotiated', async (_event, serverId: string) => {
  try {
    const ssh = sshManager.getConnection(serverId);
    // ssh2 Client stores negotiated params internally after handshake
    const client = (ssh as any).client;
    const neg = client?._protocol?._negotiated;
    if (!neg) {
      return { success: true, params: null };
    }
    return {
      success: true,
      params: {
        cipher: neg.cs?.cipher || 'unknown',
        mac: neg.cs?.mac || 'unknown',
        kex: neg.kex || 'unknown',
        serverHostKey: neg.serverHostKey || 'unknown',
        compression: neg.cs?.compress || 'none',
      },
    };
  } catch (err) {
    return { success: false, error: (err as Error).message };
  }
});
```

**Also needed:** Expose the `client` property from `SSHService` so the IPC handler can access it.

**File:** `src/main/services/ssh.service.ts`

- Add a public getter: `getClient(): Client { return this.client; }`

Then the IPC handler uses `ssh.getClient()` instead of `(ssh as any).client`.

### 7b. Add `local:execute` IPC handler

**New file:** `src/main/ipc/local.ipc.ts`

Uses Node.js `child_process.exec` to run commands on the local machine (for traceroute, ssh-keygen, etc.):

```typescript
import { ipcMain } from 'electron';
import { exec } from 'child_process';
import { logAggregator } from '../services/log-aggregator.service';

export function registerLocalHandlers(): void {
  ipcMain.handle('local:execute', async (_event, command: string, timeout?: number) => {
    try {
      logAggregator.log('INFO', 'local', 'local', `Executing: ${command}`);
      const result = await new Promise<{ stdout: string; stderr: string; code: number }>((resolve, reject) => {
        exec(command, { timeout: timeout || 30000 }, (err, stdout, stderr) => {
          if (err && err.killed) {
            reject(new Error(`Command timed out: ${command}`));
            return;
          }
          resolve({ stdout, stderr, code: err ? err.code ?? 1 : 0 });
        });
      });
      return { success: true, ...result };
    } catch (err) {
      const message = (err as Error).message;
      logAggregator.log('ERROR', 'local', 'local', `Execute failed: ${message}`);
      return { success: false, error: message, stdout: '', stderr: '', code: 1 };
    }
  });
}
```

### 7c. Register local handlers in main process

**File:** `src/main/index.ts`

- Add import: `import { registerLocalHandlers } from './ipc/local.ipc';`
- Add call in `registerAllHandlers()`: `registerLocalHandlers();`

### 7d. Add preload bridge methods

**File:** `src/preload/index.ts`

Add to the `ssh` object:
```typescript
negotiated: (serverId: string) => ipcRenderer.invoke('ssh:negotiated', serverId),
```

Add new `local` namespace:
```typescript
local: {
  execute: (command: string, timeout?: number) =>
    ipcRenderer.invoke('local:execute', command, timeout),
},
```

### 7e. Update electron.d.ts types (if needed)

**File:** `src/renderer/src/types/electron.d.ts`

- Verify `ssh.negotiated` type already exists (it does from Step 1)
- Verify `local.execute` type already exists (it does from Step 1)
- No changes needed here

---

## Step 8: Keyboard Shortcuts & Accessibility

**Goal:** Verify shortcuts work and add ARIA attributes to key interactive elements.

### 8a. Verify useSSHShortcuts is active

`SSHConnectionsView.tsx:91-95` already calls `useSSHShortcuts` with `onFocusExecute`. Verify it works after integration (Step 6).

### 8b. Add ARIA attributes to SSH panels

Targeted additions (not exhaustive — focus on the most impactful):

**ServerSelector.tsx:**
- Add `role="listbox"` to server list container
- Add `role="option"` and `aria-selected` to each ServerRow
- Add `aria-label` to action buttons (CONNECT ALL, etc.)

**ConnectionParams.tsx:**
- Add `role="region"` and `aria-label="Connection Parameters"` to container
- Add `aria-label` to editable KeyValue inputs
- Add `aria-invalid` when validation fails

**QuickExecute.tsx:**
- Add `aria-label="Command input"` to the input field (already has `id="quick-execute-input"`)
- Add `role="log"` to output area
- Add `aria-label` to target selector buttons

**LiveDiagnostics.tsx:**
- Add `role="region"` and `aria-label="Live Diagnostics"` to container
- Add `aria-live="polite"` to latency current value for screen reader updates

**PortForwarding.tsx / SSHKeyManagement.tsx:**
- Add `role="region"` and `aria-label` to containers
- Add `aria-expanded` reflecting collapsed state on headers

### 8c. Add focus ring styles

**File:** `src/renderer/src/styles/globals.css`

Add a focus-visible rule for all interactive elements within the SSH view:

```css
/* Focus ring for keyboard navigation */
.ssh-view *:focus-visible {
  outline: 1px solid var(--accent-blue);
  outline-offset: -1px;
}
```

Also add `className="ssh-view"` to the SSHConnectionsView container div.

---

## Step 9: Polish & Verification

### 9a. CSS variable audit

All CSS variables referenced in components have been verified to exist in `globals.css`:
- `--bg-void/base/surface/raised/hover/active/input`
- `--text-primary/secondary/tertiary/ghost`
- `--accent-green/red/amber/blue/cyan` + dim variants
- `--border-subtle/default/strong/bright`
- `--font-mono`, `--text-xs/sm/base`

No missing variables. No action needed.

### 9b. TypeScript verification

Run after each step:
```bash
npx tsc -p tsconfig.web.json --noEmit
```

### 9c. Build verification

After all steps:
```bash
npm run build
```

### 9d. Runtime verification checklist

1. App starts without console errors
2. Navigate to SSH panel (Panel 1) from HomeScreen — SSHConnectionsView renders
3. All sub-panels visible: ServerSelector, ConnectionParams, LiveDiagnostics, QuickExecute, PortForwarding, SSHKeyManagement
4. Resize handles between panels work (drag to resize)
5. PortForwarding and SSHKeyManagement collapse/expand via header toggle
6. Connect All / Disconnect All trigger IPC calls (check main process logs)
7. Quick Execute input accepts commands, arrow keys navigate history
8. Keyboard shortcut Ctrl+Shift+C triggers connect action
9. Focus rings appear on Tab navigation

---

## Files Summary

### Files to modify:
| File | Change |
|------|--------|
| `src/renderer/src/components/navigation/PanelWorkspace.tsx` | Swap SSHConnectionPanel → SSHConnectionsView |
| `src/main/ipc/ssh.ipc.ts` | Add `ssh:negotiated` handler |
| `src/main/services/ssh.service.ts` | Add `getClient()` public getter |
| `src/main/index.ts` | Import + register `registerLocalHandlers` |
| `src/preload/index.ts` | Add `ssh.negotiated` + `local` namespace |
| `src/renderer/src/components/ssh/ServerSelector.tsx` | ARIA attributes |
| `src/renderer/src/components/ssh/ConnectionParams.tsx` | ARIA attributes |
| `src/renderer/src/components/ssh/QuickExecute.tsx` | ARIA attributes |
| `src/renderer/src/components/ssh/LiveDiagnostics.tsx` | ARIA attributes |
| `src/renderer/src/components/ssh/PortForwarding.tsx` | ARIA attributes |
| `src/renderer/src/components/ssh/SSHKeyManagement.tsx` | ARIA attributes |
| `src/renderer/src/components/ssh/SSHConnectionsView.tsx` | Add `className="ssh-view"` |
| `src/renderer/src/styles/globals.css` | Add focus-visible rule |

### New files to create:
| File | Purpose |
|------|---------|
| `src/main/ipc/local.ipc.ts` | `local:execute` IPC handler for local command execution |

### Execution order:
1. Step 6 (layout integration) — modify PanelWorkspace, verify tsc
2. Step 7 (backend) — create local.ipc.ts, modify ssh.ipc.ts, ssh.service.ts, main/index.ts, preload/index.ts, verify tsc
3. Step 8 (accessibility) — modify SSH panel components + globals.css, verify tsc
4. Step 9 (polish) — run tsc + npm run build, runtime checklist
