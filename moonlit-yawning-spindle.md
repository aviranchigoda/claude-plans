# Implementation Plan: SSH Session Control — Phases 1-8

## Context

The SSH Session Control Electron application has 5 of 8 planned improvements already implemented (Port Forwarding, SSH Key Management, Connection Health Alerts, SSH Config Editor, Trust Manager). This plan covers the remaining 3 features (SFTP File Transfer, Command Orchestrator, Session Recording) plus a hardening pass — organized as Phases 1-8 per the master execution prompt.

**Current state:** Branch `ui-rewrite-v1`, clean working tree. 18 IPC handler modules, 13+ Zustand stores, 9 panel views. Vitest framework with 71 parser tests passing.

### CRITICAL: Active UI is v2 Mission Control Layout

The **active** SSHConnectionsView is at `src/renderer/src/components/ssh/v2/SSHConnectionsView.tsx` (imported by `PanelWorkspace.tsx`). It uses a 3-zone grid layout, NOT the v1 vertical panel stack:

```
Zone A: CommandBar (44px) — server target, command input, category tabs, HUB button
Zone B: MissionControlGrid (flex: 1) — 3-column layout:
  Col 1 (240px): ServerCards, ConnectionParams, PortForwardSummary, SSHKeySummary, RunbookLauncher
  Col 2 (flex):  CommandTileGrid, ExecutionOutput, HistoryTimeline
  Col 3 (280px): HealthGaugeStrip, LatencyPanel, AlertBanner, KeepaliveStatus, ServiceWatchlist, LogTailMini
Zone C: StatusStrip (20px) — connection status
Overlays: CommandHub (Ctrl+K), TrustPromptModal
```

**Integration strategy for new features:**
- **Full-screen overlays** (like CommandHub): `{ isOpen, onClose }` props, fixed backdrop with blur, Escape to close
- **Summary widgets** (like PortForwardSummary): No props, read from store, 20px header, 1px border-top separator, monospace uppercase
- **Buttons in CommandBar**: 18px height, monospace, `var(--border-subtle)` border, next to existing HUB button

---

## Phase 1: Baseline Verification — COMPLETED

Build passes (zero errors), 71/71 tests pass, `PanelErrorBoundary` wraps all panels, `docs/STATUS.md` created and committed.

---

## Phase 2: SFTP Backend (IPC + Service)

**Goal:** Main process SFTP service with streaming transfers + progress events.

### 2.1 Create `src/main/services/sftp.service.ts`

- Factory pattern: `export function createSFTPSession(ssh: SSHService)` — because SFTP sessions are per-connection
- Obtain `SFTPWrapper` via `ssh.getClient().sftp()` (promisified)
- Methods: `readdir`, `stat`, `mkdir`, `rmdir`, `unlink`, `rename` — manual Promise wrappers (ssh2 callbacks are non-standard)
- Streaming `upload`: `fs.createReadStream()` → `sftp.createWriteStream()` with `data` event byte counting
- Streaming `download`: `sftp.createReadStream()` → `fs.createWriteStream()`
- Cancellation: `stream.destroy()` + remove from active transfers Map
- Throttle progress callbacks to max 10/sec

### 2.2 Create `src/main/ipc/sftp.ipc.ts`

Export `registerSFTPHandlers()` + `cleanupAllSFTPSessions()`. Module-level Maps for active sessions and transfers.

| Channel | Signature | Returns |
|---------|-----------|---------|
| `ssh:sftp:ls` | `(serverId, remotePath)` | `{ success, entries }` |
| `ssh:sftp:stat` | `(serverId, remotePath)` | `{ success, entry }` |
| `ssh:sftp:mkdir` | `(serverId, remotePath)` | `{ success }` |
| `ssh:sftp:rm` | `(serverId, remotePath)` | `{ success }` |
| `ssh:sftp:rename` | `(serverId, oldPath, newPath)` | `{ success }` |
| `ssh:sftp:upload` | `(serverId, localPath, remotePath)` | `{ success, transferId }` |
| `ssh:sftp:download` | `(serverId, remotePath, localPath)` | `{ success, transferId }` |
| `ssh:sftp:cancel` | `(transferId)` | `{ success }` |
| `ssh:sftp:ls-local` | `(localPath)` | `{ success, entries }` |

Push events via `BrowserWindow.getAllWindows()[0].webContents.send()`:
- `ssh:sftp:progress` → `{ transferId, bytesTransferred, totalBytes, speed, percent }`
- `ssh:sftp:done` → `{ transferId }`
- `ssh:sftp:error` → `{ transferId, error }`

**Pattern reference:** `src/main/ipc/port-forward.ipc.ts` (module-level Maps, try/catch, logAggregator)

### 2.3 Update `src/preload/index.ts`

Add `sftp` namespace with all 9 invoke methods + 3 event listeners (onProgress, onDone, onError) returning unsubscribe functions.

### 2.4 Update `src/renderer/src/types/electron.d.ts`

Add full `sftp` namespace type declarations.

### 2.5 Update `src/main/index.ts`

Import + call `registerSFTPHandlers()` in `registerAllHandlers()`. Add `cleanupAllSFTPSessions()` to `before-quit`.

### 2.6 Verify

`npm run build` → zero errors. Commit: `"Phase 2: SFTP backend — IPC + streaming service"`

**New files:** `sftp.service.ts`, `sftp.ipc.ts`
**Modified files:** `index.ts`, `preload/index.ts`, `electron.d.ts`

---

## Phase 3: SFTP Frontend (UI + Store + Queue)

**Goal:** Dual-pane file browser as full-screen overlay + transfer summary widget in Column 1.

### 3.1 Create `src/renderer/src/stores/sftp-store.ts`

**Pattern reference:** `port-forward-store.ts` (polling, initialize/cleanup)

State: `remoteCwd`, `remoteEntries`, `localCwd`, `localEntries`, `transfers[]`, loading/error flags.

Methods: `navigateRemote(path)`, `navigateLocal(path)`, `refreshRemote()`, `refreshLocal()`, `mkdirRemote(name)`, `deleteRemote(path)`, `renameRemote(old, new)`, `uploadFile(local, remote)`, `downloadFile(remote, local)`, `cancelTransfer(id)`, `clearCompleted()`, `subscribeToEvents()`, `initialize(serverId)`, `cleanup()`.

### 3.2 Create `src/renderer/src/components/ssh/FileBrowserPane.tsx`

Reusable for both local and remote. Props: `isLocal`, `cwd`, `entries`, `loading`, `error`, `onNavigate`, `onUpload?`, `onDownload?`, `onDelete?`, `onMkdir?`.

UI: Breadcrumb path bar (20px) → column headers (NAME, SIZE, MODIFIED, PERM) → file rows with dir/file icons → ".." parent entry. Follows monospace uppercase grid styling from v2 components.

### 3.3 Create `src/renderer/src/components/ssh/TransferQueue.tsx`

Shows active + completed transfers. Per-item: direction arrow, filename, progress bar, speed, percentage, cancel/retry. Progress bar follows CommandBar `progressContainerStyle` pattern.

### 3.4 Create `src/renderer/src/components/ssh/FileTransferOverlay.tsx`

**Full-screen overlay** following `CommandHub.tsx` pattern exactly:
- Props: `{ isOpen: boolean, onClose: () => void }`
- Fixed backdrop with blur (`rgba(0,0,0,0.85)`, `backdropFilter: blur(2px)`, `zIndex: 1000`)
- Centered container: `90vw × 80vh`, `maxWidth: 1000px`, `border: 1px solid var(--border-strong)`
- Escape key + backdrop click to close
- Exit animation via `closing` state (150ms)

Layout inside overlay:
```
Header (28px): "FILE TRANSFER" + server selector dropdown + [CLOSE]
Body (flex: 1): two-column split
  Left (50%): FileBrowserPane (local)
  Divider (1px)
  Right (50%): FileBrowserPane (remote)
  Action buttons between: [UPLOAD →] [← DOWNLOAD]
Footer: TransferQueue (collapsible, max 200px)
```

Graceful degradation: check `window.api?.sftp` before calling.

### 3.5 Create `src/renderer/src/components/ssh/v2/TransferSummary.tsx`

**Column 1 summary widget** following `PortForwardSummary.tsx` pattern:
- No props, reads from sftp-store
- 20px header: "TRANSFERS" + active count badge
- Shows top 3 active transfers with mini progress bars
- 1px border-top separator
- Click anywhere opens FileTransferOverlay

### 3.6 Update `src/renderer/src/components/ssh/v2/SSHConnectionsView.tsx`

- Add `TransferSummary` to col1 (after PortForwardSummary, before SSHKeySummary)
- Add "SFTP" button to CommandBar row 1 (next to HUB button) — `hubBtnStyle` pattern
- Add `sftpOpen` state + `FileTransferOverlay` render in overlays section
- Add sftp store init/cleanup in useEffect

### 3.7 Update `src/renderer/src/components/ssh/v2/CommandBar.tsx`

Add SFTP button next to HUB button in row 1. Props: add `onSftpOpen: () => void`.

### 3.8 Verify

`npm run build` → zero errors. Commit: `"Phase 3: SFTP frontend — overlay browser + transfer summary"`

**New files:** `sftp-store.ts`, `FileBrowserPane.tsx`, `TransferQueue.tsx`, `FileTransferOverlay.tsx`, `v2/TransferSummary.tsx`
**Modified files:** `v2/SSHConnectionsView.tsx`, `v2/CommandBar.tsx`

---

## Phase 4: Orchestrator Backend (Types + Persistence + Engine)

**Goal:** Workflow types, JSON persistence, renderer-side execution engine.

### 4.1 Create `src/renderer/src/types/orchestrator.ts`

Types: `Workflow`, `WorkflowStep` (id, command, label, serverId|'both', timeoutMs, continueOnError, retryCount, retryDelayMs, condition, dependsOn[]), `StepResult`, `WorkflowExecution`, `StepStatus`.

### 4.2 Create `src/main/ipc/orchestrator.ipc.ts`

Persistence to `app.getPath('userData')/workflows/{id}.json`. Atomic writes (write to .tmp, fsync, rename).

| Channel | Returns |
|---------|---------|
| `orchestrator:save(workflow)` | `{ success }` |
| `orchestrator:load(id)` | `{ success, workflow }` |
| `orchestrator:list()` | `{ success, workflows: [{id, name, updatedAt}] }` |
| `orchestrator:delete(id)` | `{ success }` |

Export `registerOrchestratorHandlers()`.

### 4.3 Create `src/renderer/src/stores/orchestrator-store.ts`

CRUD methods + **execution engine** that:
- Iterates steps sequentially
- For 'both' target: executes in parallel on both servers via `window.api.ssh.execute()`
- Evaluates step conditions against previous results
- Supports retry with configurable delay
- Supports cancellation (checks `isExecuting` between steps)
- Captures stdout, stderr, exitCode, elapsed per step per server

### 4.4 Create `src/renderer/src/utils/diff.ts`

Line-based diff utility for comparing outputs from two servers when target is 'both'. Simple LCS-based diff producing `{ type: 'same'|'added'|'removed', line }[]`.

### 4.5 Update preload + types + index.ts

Add `orchestrator` namespace. Wire `registerOrchestratorHandlers()`.

### 4.6 Verify

`npm run build` → zero errors. Commit: `"Phase 4: orchestrator backend — types, persistence, execution engine"`

**New files:** `orchestrator.ts`, `orchestrator.ipc.ts`, `orchestrator-store.ts`, `diff.ts`
**Modified files:** `index.ts`, `preload/index.ts`, `electron.d.ts`

---

## Phase 5: Orchestrator Frontend (Modal UI)

**Goal:** CommandOrchestratorModal as full-screen overlay, accessible from CommandBar.

### 5.1 Create `src/renderer/src/components/ssh/CommandOrchestratorOverlay.tsx`

**Full-screen overlay** following `CommandHub.tsx` pattern:
- Props: `{ isOpen: boolean, onClose: () => void }`
- Same backdrop/container pattern as FileTransferOverlay
- Container: `90vw × 85vh`, `maxWidth: 1000px`

Three internal views (tab-switched):

1. **Workflow List** — grid of saved workflows, [NEW], [IMPORT], [RUN], [EDIT], [DELETE]
2. **Workflow Editor** — step list (add/remove/reorder), per-step: command input (monospace), server selector (SYD/SE/BOTH), timeout, continueOnError, retry config
3. **Execution Monitor** — vertical step timeline with status dot indicators (green/red/amber/ghost), running progress bar, stdout/stderr per step per server, diff view for 'both' results

Keyboard shortcuts: Escape=close, Ctrl+Enter=run, Ctrl+S=save.

### 5.2 Update `src/renderer/src/components/ssh/v2/CommandBar.tsx`

Add "ORCH" button next to SFTP and HUB buttons in row 1 (same `hubBtnStyle`). Add `onOrchOpen: () => void` prop.

### 5.3 Update `src/renderer/src/components/ssh/v2/SSHConnectionsView.tsx`

Add `orchOpen` state + `CommandOrchestratorOverlay` render in overlays section.

### 5.4 Verify

`npm run build` → zero errors. Commit: `"Phase 5: orchestrator frontend — overlay UI with step editor + execution monitor"`

**New files:** `CommandOrchestratorOverlay.tsx`
**Modified files:** `v2/CommandBar.tsx`, `v2/SSHConnectionsView.tsx`

---

## Phase 6: Recording Backend (Service + Capture)

**Goal:** NDJSON recording service with capture points in existing IPC modules.

### 6.1 Create `src/main/services/event-bus.ts`

Lightweight typed EventEmitter singleton: `eventBus.emitRecordingEvent(event)`, `eventBus.onRecordingEvent(handler)`.

### 6.2 Create `src/main/services/recording.service.ts`

Singleton `recordingService`. NDJSON append-only writes to `userData/recordings/{sessionId}.ndjson`.

Methods: `startRecording(serverId)`, `stopRecording(serverId)`, `isRecording(serverId)`, `listRecordings()`, `readRecording(id)`, `deleteRecording(id)`, `initialize()`, `cleanup()`.

Subscribes to `eventBus` on initialize — appends events for servers that have active recordings.

### 6.3 Create `src/main/ipc/recording.ipc.ts`

| Channel | Returns |
|---------|---------|
| `recording:start(serverId)` | `{ success, sessionId }` |
| `recording:stop(serverId)` | `{ success, session }` |
| `recording:status(serverId)` | `{ success, isRecording, session? }` |
| `recording:list()` | `{ success, recordings }` |
| `recording:read(id)` | `{ success, events }` |
| `recording:delete(id)` | `{ success }` |

### 6.4 Create `src/main/ipc/dialog.ipc.ts`

`dialog:save` and `dialog:open` channels for file save/open dialogs.

### 6.5 Add capture points

Add `eventBus.emitRecordingEvent()` calls after existing `logAggregator.log()` calls in:
- `ssh.ipc.ts` — connect, disconnect, execute events
- `sftp.ipc.ts` — upload/download start, complete, error events
- `port-forward.ipc.ts` — create, remove, pause, resume events
- `trust.ipc.ts` — trust prompt, respond events

Each capture point is a single-line addition.

### 6.6 Update preload + types + index.ts

Add `recording` and `dialog` namespaces. Wire handlers. Add `recordingService.cleanup()` to `before-quit`.

### 6.7 Verify

`npm run build` → zero errors. Commit: `"Phase 6: recording backend — NDJSON service + capture points"`

**New files:** `event-bus.ts`, `recording.service.ts`, `recording.ipc.ts`, `dialog.ipc.ts`
**Modified files:** `index.ts`, `preload/index.ts`, `electron.d.ts`, `ssh.ipc.ts`, `sftp.ipc.ts`, `port-forward.ipc.ts`, `trust.ipc.ts`

---

## Phase 7: Recording Frontend (Playback + Export)

**Goal:** Recording indicator in CommandBar + full-screen playback overlay.

### 7.1 Create `src/renderer/src/stores/recording-store.ts`

State: `isRecording` (per-server), `activeSession`, `recordings[]`, `playbackEvents[]`, `playbackIndex`, `isPlaying`.

Methods: `startRecording(serverId)`, `stopRecording(serverId)`, `loadRecordings()`, `loadPlayback(id)`, `playForward()`, `playBackward()`, `seekTo(index)`, `startAutoPlay(speed)`, `stopAutoPlay()`, `exportMarkdown(id)`, `exportNDJSON(id)`, `deleteRecording(id)`.

### 7.2 Create `src/renderer/src/components/ssh/SessionRecorderOverlay.tsx`

**Full-screen overlay** following `CommandHub.tsx` pattern:
- Props: `{ isOpen: boolean, onClose: () => void }`
- Container: `90vw × 80vh`, `maxWidth: 900px`

Three internal states:

1. **Recording controls** — START/STOP buttons, active recording indicator (pulsing red dot), event counter, duration timer
2. **Recording list** — table of past recordings with date, duration, event count, [PLAY], [EXPORT], [DELETE] per row
3. **Playback mode** — controls ([<<] [<] [PLAY/PAUSE] [>] [>>] [SPEED: 1x/2x/4x]), timeline seek bar, chronological event viewer with type badges (command/connection/sftp/forward/trust), event detail panel

Export: Markdown summary or NDJSON via dialog:save.

### 7.3 Update `src/renderer/src/components/ssh/v2/CommandBar.tsx`

Add recording indicator to CommandBar row 2 (right side, next to last-execution info):
- When recording: `● REC 00:12:34` in red with pulse animation (click to open overlay)
- When not recording: `○ REC` button (click to open overlay)
- Add `onRecOpen: () => void` prop, `isRecording: boolean` prop

### 7.4 Update `src/renderer/src/components/ssh/v2/SSHConnectionsView.tsx`

Add `recOpen` state + `SessionRecorderOverlay` render in overlays section. Pass recording state to CommandBar.

### 7.5 Verify

`npm run build` → zero errors. Commit: `"Phase 7: recording frontend — overlay playback UI + CommandBar indicator"`

**New files:** `recording-store.ts`, `SessionRecorderOverlay.tsx`
**Modified files:** `v2/CommandBar.tsx`, `v2/SSHConnectionsView.tsx`

---

## Phase 8: Hardening (Security + Performance + Tests + Docs)

### 8.1 Security

- SFTP: validate paths with `path.posix.normalize()`, reject traversal attempts
- Recording: sanitize filenames, ensure writes stay in `userData/recordings/`
- Preload: verify only minimum required methods exposed

### 8.2 Performance

- FileBrowserPane: virtual list for 1000+ entries
- Transfer progress: already throttled in Phase 2
- Recording: file rotation at 50MB
- Zustand: granular selectors (avoid subscribing to entire store)

### 8.3 Tests

| Test File | Coverage |
|-----------|----------|
| `parsers/__tests__/sftp-paths.test.ts` | Path normalization, permission parsing |
| `stores/__tests__/orchestrator-engine.test.ts` | Step sequencing, dependencies, retry, cancel |
| `utils/__tests__/diff.test.ts` | Line-based diff correctness |

### 8.4 Documentation

- Update `docs/STATUS.md` — all improvements IMPLEMENTED
- Update `docs/SSH_IMPROVEMENTS_SPEC.md` — add IMPLEMENTED annotations to C, D, G
- Create `docs/ARCHITECTURE.md` — module overview, IPC contracts, state machines

### 8.5 Verify

`npm run build` + `npm test` → zero errors/failures. Commit: `"Phase 8: hardening — security, tests, documentation"`

---

## Verification

After all phases:
1. `npm run build` → clean
2. `npm test` → all pass
3. `npm run dev` → SSH view renders with 3-column Mission Control layout
4. CommandBar has SFTP, ORCH, and REC buttons (next to HUB)
5. SFTP button opens FileTransferOverlay with dual-pane browser
6. ORCH button opens CommandOrchestratorOverlay with workflow editor
7. REC indicator shows in CommandBar row 2, opens SessionRecorderOverlay
8. TransferSummary widget shows in Column 1 (left sidebar)
9. All overlays close on Escape key and backdrop click
10. Graceful degradation: overlays show error message if `window.api.sftp` etc. are undefined
11. No TypeScript errors in `electron.d.ts` types

## Key Reference Files

| Pattern | Reference File |
|---------|---------------|
| IPC handler | `src/main/ipc/port-forward.ipc.ts` — try/catch, `{ success, error }` returns, module-level Maps |
| Service factory | `src/main/services/ssh.service.ts` — `getClient()` returns ssh2 Client |
| SSH connection access | `src/main/services/ssh-manager.service.ts` — `sshManager.getConnection(serverId)` |
| Preload bridge | `src/preload/index.ts` — invoke pattern + event listener unsubscribe |
| Type declarations | `src/renderer/src/types/electron.d.ts` — `Window['api']` interface |
| Full-screen overlay | `src/renderer/src/components/ssh/CommandHub.tsx` — backdrop, animation, Escape |
| Column 1 summary widget | `src/renderer/src/components/ssh/v2/PortForwardSummary.tsx` — store-only, 20px header |
| CommandBar button | `src/renderer/src/components/ssh/v2/CommandBar.tsx` — `hubBtnStyle` pattern |
| Zustand store | `src/renderer/src/stores/port-forward-store.ts` — initialize/cleanup pattern |
| v2 layout composition | `src/renderer/src/components/ssh/v2/SSHConnectionsView.tsx` — col1/col2/col3 |

## Commit Strategy

One atomic commit per phase with descriptive message. No force pushes.
