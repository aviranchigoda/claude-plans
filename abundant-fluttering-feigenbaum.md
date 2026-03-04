# Plan: Commit Phase 5 Changes

User requested committing the completed Phase 5 work. No planning needed — just stage and commit.

## Context

Phases 1-4 are complete (types, store, CSS, constants, 9 components, page assembly, SSH execution, health monitoring). Build passes. Two integration audit agents found 9 issues. After manual verification, **7 are real and need fixing**. One was a false positive (accent-dim Tailwind classes DO exist in tailwind.config.js). This plan fixes all real issues to produce a fully integrated, spec-compliant task submit system.

## Issues to Fix (7 items, ordered by file)

### Fix 1: PromptEditor — expose focus/library/save controls to parent
**File:** `src/renderer/src/components/submit/PromptEditor.tsx`
**Problem:** TaskSubmitPage has `promptRef` to focus the textarea after submit, but PromptEditor manages its own internal `textareaRef` and doesn't accept any external control. Result: rapid-fire mode can't refocus the prompt (`promptRef.current?.focus()` is always null). Also, Ctrl+P and Ctrl+S shortcuts from the parent can't toggle library/save panels.
**Fix:** Add new callback props: `onFocusRequest`, `onToggleLibrary`, `onToggleSave` — or better, use `useImperativeHandle` with `React.forwardRef` to expose `{ focus(), toggleLibrary(), toggleSave() }`. The `forwardRef` approach is cleaner.

Changes to PromptEditor:
- Wrap component with `React.forwardRef`
- Add `useImperativeHandle` exposing `focus()`, `toggleLibrary()`, `toggleSave()`
- Export a `PromptEditorHandle` type for the ref

### Fix 2: breathing animation timing violation
**File:** `src/renderer/src/styles/globals.css` (line 270)
**Problem:** `.breathing` uses `ease-in-out` timing. ELECTRON-UI-SPEC mandates `linear` or `step-end` only.
**Fix:** Change `ease-in-out` to `linear` on line 270.

### Fix 3: SSH status message
**File:** `src/renderer/src/pages/TaskSubmitPage.tsx` (line 399)
**Problem:** After successful SSH submission, status shows "LOCAL SESSION STARTED" because the condition only checks `effectiveMode === 'cloud'`.
**Fix:** Add SSH case:
```
taskId ? `SUBMITTED: ${taskId.substring(0, 24)}`
  : effectiveMode === 'cloud' ? 'SUBMITTED'
  : effectiveMode === 'ssh' ? 'SSH SESSION STARTED'
  : 'LOCAL SESSION STARTED'
```

### Fix 4: SSH command preview missing port
**File:** `src/renderer/src/pages/TaskSubmitPage.tsx` (lines 114-122)
**Problem:** `buildCommandPreview` for SSH targets shows `ssh user@host` but omits `-p PORT` when port !== 22.
**Fix:** After building `const parts = ['ssh', ...]`, add port: `if (target.port && target.port !== 22) parts.splice(1, 0, '-p', String(target.port))`

### Fix 5: Per-target parameter memory
**File:** `src/renderer/src/pages/TaskSubmitPage.tsx` (handleTargetChange, ~line 279)
**Problem:** When switching targets, only the model is changed. The spec requires saving current params to `targetDefaults[currentTarget]` and restoring the new target's saved params.
**Fix:** In `handleTargetChange`:
1. Before switching: `setTargetDefaults(selectedTarget, params)` — save current
2. After switching: if `targetDefaults[id]` exists, merge into params; else use default model
3. Pull `targetDefaults` and `setTargetDefaults` from store

### Fix 6: Keyboard shortcuts (Ctrl+P, Ctrl+S, Ctrl+↑/↓)
**File:** `src/renderer/src/pages/TaskSubmitPage.tsx` (keyboard handler, ~line 494)
**Problem:** Missing Ctrl+P (open library), Ctrl+S (save prompt), Ctrl+↑/Ctrl+↓ (prompt history navigation).
**Fix:**
- Add `promptEditorRef` (from Fix 1's forwardRef) and call `.toggleLibrary()` / `.toggleSave()`
- Add Ctrl+P handler: `promptEditorRef.current?.toggleLibrary()`
- Add Ctrl+S handler: `promptEditorRef.current?.toggleSave()`
- Add Ctrl+↑/↓ handlers: navigate `submitHistory` filtered by `targetId`, track `historyIndex` state, replace prompt text

### Fix 7: Disable submit when target offline
**File:** `src/renderer/src/pages/TaskSubmitPage.tsx` (submitDisabled, ~line 267)
**Problem:** Users can submit to offline/error targets.
**Fix:** Add to `submitDisabled` condition:
```
|| targetHealth[selectedTarget]?.status === 'offline'
|| targetHealth[selectedTarget]?.status === 'error'
```

## Implementation Order

```
Step 1: globals.css           — breathing timing fix (1 line)
Step 2: PromptEditor.tsx      — forwardRef + useImperativeHandle
Step 3: TaskSubmitPage.tsx     — all remaining fixes (SSH message, preview,
                                 target memory, keyboard shortcuts, submit guard)
Step 4: npm run build          — verify zero errors
```

Steps 1-2 are independent. Step 3 depends on Step 2 (needs PromptEditorHandle type).

## Files Modified

| File | Changes |
|---|---|
| `src/renderer/src/styles/globals.css` | Line 270: `ease-in-out` → `linear` |
| `src/renderer/src/components/submit/PromptEditor.tsx` | Add `forwardRef`, `useImperativeHandle`, export `PromptEditorHandle` |
| `src/renderer/src/pages/TaskSubmitPage.tsx` | 7 changes: ref wiring, SSH message, SSH preview port, target memory, 3 keyboard shortcuts, submit guard |

## Verification

1. `npm run build` — zero errors
2. Health polling: targets transition from CHECKING → ONLINE/OFFLINE on page load
3. Rapid-fire: submit with "stay" mode → prompt clears and textarea regains focus
4. SSH preview: shows `ssh -p 22 user@host 'codex exec ...'`
5. Target switch: params save and restore per target
6. Ctrl+P opens library, Ctrl+S opens save, Ctrl+↑/↓ navigates history
7. SUBMIT button disabled when selected target is offline/error
8. Breathing animation uses linear timing (no ease-in-out)
