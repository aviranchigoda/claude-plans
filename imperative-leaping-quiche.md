# Plan: Write a detailed Claude Code prompt to fix and verify port forwarding

## Context

The user's SSH Session Control Electron app has a broken "New Forward" modal. Both the [TEST] and [CREATE] buttons throw: **"Cannot read properties of undefined (reading 'forward')"**. The user wants a comprehensive, self-contained prompt they can paste directly into the Claude Code agent that is already operating on this codebase. The key requirement is that the agent must not just write code — it must **build, test, and verify** end-to-end.

## Deliverable

A single prompt block (below) ready to paste into Claude Code.

---

## Prompt to paste into Claude Code

```
## TASK: Fix port forwarding — "Cannot read properties of undefined (reading 'forward')"

### CRITICAL INSTRUCTION
You MUST NOT consider this task complete until you have **actually tested** the fix in the running app. Writing code alone is NOT enough. You must rebuild, restart the dev server, and verify in the app's Electron DevTools console that the port forwarding operations work. If you cannot verify, you must say so explicitly.

---

### 1. BUG DESCRIPTION

When a user opens the "New Forward" modal (from the Port Forwarding section), fills in a Local forward (local port 8080, remote host localhost, remote port 80), and clicks either **[TEST]** or **[CREATE]**, the modal displays this red error:

```
CANNOT READ PROPERTIES OF UNDEFINED (READING 'FORWARD')
```

This happens for all three forward types: LOCAL (-L), REMOTE (-R), and SOCKS5 (-D).

---

### 2. ROOT CAUSE ANALYSIS

The error originates in `src/renderer/src/stores/port-forward-store.ts`. When `testPort()` (line 185) or `createForward()` (line 123) is called, they access `window.api.forward.test(port)` or `window.api.forward.create(serverId, opts)`. The runtime error means `window.api.forward` is `undefined`.

**The most likely root cause is a build/restart issue.** The port forwarding feature was recently added:
- `src/main/ipc/port-forward.ipc.ts` — NEW file (untracked in git)
- `src/preload/index.ts` — MODIFIED (unstaged) to add `forward:` namespace (lines 23-38)
- `src/main/index.ts` — MODIFIED (staged) to import and register `registerPortForwardHandlers()`
- `src/renderer/src/stores/port-forward-store.ts` — NEW file (untracked)
- `src/renderer/src/components/ssh/NewForwardModal.tsx` — NEW file (untracked)

With `electron-vite dev`, the **renderer** hot-reloads automatically, but the **main process** and **preload script** do NOT hot-reload — they require a full dev server restart. If the dev server was running when these files were added, the preload's compiled JavaScript (`out/preload/index.js`) won't include the `forward:` namespace, causing `window.api.forward` to be `undefined` at runtime.

**Fix approach (ranked by likelihood):**

1. **Restart the dev server** — Kill the existing `electron-vite dev` process and restart it. This recompiles main + preload. This alone may fix the bug entirely.

2. **If still broken after restart**, check that `src/preload/index.ts` correctly includes the `forward:` object (lines 23-38 should contain `forward: { create: ..., remove: ..., pause: ..., resume: ..., list: ..., stats: ..., test: ... }`). Verify the compiled output at `out/preload/index.js` contains the `forward` property.

3. **Secondary code bugs to also fix (even if restart resolves the primary error):**

   a. **REMOTE forward `remoteHost` formatting bug** in `src/renderer/src/components/ssh/NewForwardModal.tsx` line 108:
      ```typescript
      opts.remoteHost = `${remoteBind}:${remotePort}`
      ```
      This sets `remoteHost` to something like `"0.0.0.0:80"` instead of just `"0.0.0.0"`. The backend at `src/main/ipc/port-forward.ipc.ts` line 160 uses `entry.remoteHost` directly with `client.forwardIn(entry.remoteHost, entry.remotePort, ...)`, so passing `"0.0.0.0:80"` as a hostname will fail. Fix: change to `opts.remoteHost = remoteBind` (just the bind address, not "bind:port").

---

### 3. FILES YOU MUST READ BEFORE EDITING

Read these files to understand the full IPC chain before making any changes:

- `src/preload/index.ts` — The Electron preload bridge that exposes `window.api` to the renderer
- `src/main/ipc/port-forward.ipc.ts` — Backend IPC handlers for all forward operations (598 lines)
- `src/main/index.ts` — Where all IPC handlers are registered (line 75: `registerPortForwardHandlers()`)
- `src/renderer/src/stores/port-forward-store.ts` — Zustand store that calls `window.api.forward.*`
- `src/renderer/src/components/ssh/NewForwardModal.tsx` — The modal UI component
- `src/renderer/src/components/ssh/PortForwarding.tsx` — Parent component that opens the modal
- `src/renderer/src/types/electron.d.ts` — TypeScript type declarations for `window.api`

---

### 4. STEP-BY-STEP FIX PROCEDURE

**Step 1: Kill and restart the dev server**
```bash
# Find and kill any running electron-vite process
pkill -f "electron-vite" || true
pkill -f "electron" || true

# Wait for processes to die
sleep 2

# Restart dev server (this recompiles main + preload + renderer)
cd /Users/aviranchigoda/ssh-session-control
npm run dev
```
Wait for the dev server to fully start (you'll see the Electron window open).

**Step 2: Verify the preload compiled correctly**
After the dev server starts, check the compiled preload output:
```bash
# Verify the compiled preload includes 'forward'
grep -c "forward" /Users/aviranchigoda/ssh-session-control/out/preload/index.js
```
The count should be > 0. If it's 0, the preload didn't compile correctly — investigate the build.

**Step 3: Test in Electron DevTools**
Open DevTools in the Electron app (Cmd+Option+I or the app's dev tools shortcut), go to Console, and run:
```javascript
// This should NOT be undefined
console.log('window.api.forward:', typeof window.api.forward)

// This should list the forward methods
console.log('forward methods:', Object.keys(window.api.forward))

// Test port availability (should return {available: true/false})
window.api.forward.test(8080).then(r => console.log('test result:', r))
```

If `window.api.forward` is still undefined after restart, the preload isn't loading correctly. Check:
- The preload path in `src/main/index.ts` line 34: `preload: join(__dirname, '../preload/index.js')` — verify this resolves to the correct file
- Check for compilation errors in the terminal where `npm run dev` is running

**Step 4: Fix the REMOTE forward remoteHost bug**
In `src/renderer/src/components/ssh/NewForwardModal.tsx`, change line 108 from:
```typescript
opts.remoteHost = `${remoteBind}:${remotePort}`
```
to:
```typescript
opts.remoteHost = remoteBind
```

**Step 5: End-to-end verification in the running app**

You MUST perform ALL of these verifications. For each one, describe what you observe:

a. **Port Test (LOCAL):**
   - Connect to a server (SVD or SE) in the SSH tab
   - Click "+ LOCAL" in the Port Forwarding section
   - Set local port to 8080, remote host to "localhost", remote port to 80
   - Click [TEST]
   - Expected: Green text "PORT 8080 IS AVAILABLE" (or appropriate error if port is in use)
   - Report what you actually see

b. **Create Forward (LOCAL):**
   - Same modal as above
   - Click [CREATE]
   - Expected: Green text "FORWARD CREATED", modal closes after 1.5s, forward appears in the Port Forwarding list with status "active"
   - Report what you actually see

c. **Verify via DevTools Console:**
   After creating a forward, run in Console:
   ```javascript
   // Replace 'SYD' with the actual serverId
   window.api.forward.list('SYD').then(r => console.log('forwards:', JSON.stringify(r, null, 2)))
   ```
   Expected: `{ success: true, forwards: [{ id: "fwd-1", type: "LOCAL", localPort: 8080, ... status: "active" }] }`

d. **Cleanup — Remove Forward:**
   - Click the remove/delete button on the forward you created
   - Verify it disappears from the list

If the SSH server is not connected (both servers show DISCONNECTED in the screenshots), you need to connect first. Try clicking on "SVD" or "SE" and then "CONNECT ALL". If connection fails (because these are remote servers), you can still verify that:
- The [TEST] button works (port test doesn't require SSH)
- The [CREATE] button returns a meaningful error like "Server SYD is not connected" instead of the undefined error

---

### 5. DEFINITION OF DONE

This task is complete ONLY when ALL of the following are true:
1. The dev server has been restarted and is running
2. `window.api.forward` is defined (verified in DevTools console)
3. The [TEST] button in NewForwardModal works — returns port availability status, no "undefined" errors
4. The [CREATE] button either creates a forward successfully (if SSH connected) OR returns a meaningful SSH error (not the "undefined" error)
5. The REMOTE forward `remoteHost` bug is fixed (line 108 in NewForwardModal.tsx)
6. You have reported the actual results of each verification step above

If you cannot complete any verification step, explain exactly what happened and what you observed. Do NOT assume success — report actual observations.
```

---

## Notes

- The prompt is designed to be self-contained with all necessary file paths, line numbers, and context
- It forces the agent to restart the dev server first (most likely fix)
- It provides fallback debugging steps if restart alone doesn't fix it
- It requires explicit verification at every step with reported observations
- It addresses both the primary bug (build issue) and secondary bug (REMOTE remoteHost formatting)
