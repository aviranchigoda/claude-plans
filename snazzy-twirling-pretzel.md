# Commit Phase 2 SFTP Frontend

## Context

The SFTP backend (service + IPC channels) was committed in `fbe1d75`. The entire frontend — 5 new components and 2 integration edits — is complete but uncommitted. This plan stages, type-checks, commits, and pushes the SFTP frontend to preserve the work and bring it in line with the committed backend.

## Files to Stage

### New files (5):
- `src/renderer/src/stores/sftp-store.ts` — Zustand store (333 lines): remote/local directory state, navigation, file ops, upload/download with transfer tracking, event subscriptions, lifecycle management
- `src/renderer/src/components/ssh/FileTransferOverlay.tsx` — Full-screen SFTP modal with backdrop blur, escape-to-close, initialize-on-open/cleanup-on-close
- `src/renderer/src/components/ssh/FileBrowserPane.tsx` — Reusable dual-pane file browser: breadcrumbs, file list, double-click navigation, selection
- `src/renderer/src/components/ssh/TransferQueue.tsx` — Active + completed transfer list with progress bars, speed display, cancel/clear
- `src/renderer/src/components/ssh/v2/TransferSummary.tsx` — Column 1 sidebar widget (102 lines): top 3 active transfers, mini progress bars, click to open overlay

### Modified files (2):
- `src/renderer/src/components/ssh/v2/CommandBar.tsx` — Added `onSftpOpen` prop and SFTP button in Row 1
- `src/renderer/src/components/ssh/v2/SSHConnectionsView.tsx` — Imported FileTransferOverlay + TransferSummary, added `sftpOpen` state, wired overlay + summary into layout

## Steps

1. Run `npx tsc --noEmit` to verify TypeScript is clean with all new files
2. Stage the 7 files listed above
3. Commit with descriptive message
4. Push to remote
5. Verify with `git status` that working tree is clean (for SFTP-related files)

## Verification

1. `npx tsc --noEmit` — zero non-TS6305 errors
2. `git log --oneline -1` — shows the new commit
3. `git status` — SFTP files no longer appear as untracked/modified
