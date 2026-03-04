# Fix: Make `pingNow` defensively unwrap IPC latency result

## Context
The `window.api.ssh.latency(serverId)` IPC call may return either a raw number or an object `{success, latency, error}`. The current code only handles the object case. If the return type changes or is inconsistent, the Sparkline component will crash trying to render a non-number value.

## File to modify
- `src/renderer/src/stores/diagnostics-store.ts` — `pingNow` method (lines 263–303)

## Change
Replace the current result-checking logic (lines 265–269):
```typescript
const result = await window.api.ssh.latency(serverId)
if (!result || !result.success || typeof result.latency !== 'number') {
  throw new Error(result?.error || 'Latency measurement failed')
}
const latency = result.latency
```

With the defensive unwrap:
```typescript
const result = await window.api.ssh.latency(serverId)
const latency = typeof result === 'number' ? result : result?.latency ?? -1
if (latency < 0) return
```

This handles both raw number and object return types, and silently skips updates when no valid latency is available (instead of throwing and recording a missed keepalive).

## Verification
- Build the renderer: `npm run build` or check for TypeScript errors
- Run the app and confirm the Sparkline renders latency values without crashing
