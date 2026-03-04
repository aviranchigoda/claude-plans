# Plan: Fix Codex Cloud Task ERROR Status + Improve Error Visibility

## Context

All Codex Cloud tasks submitted through CodexBridge are returning ERROR status. Investigation revealed **three root causes** (one primary, two contributing) and **several CodexBridge improvements** to prevent this.

---

## Root Cause Analysis

### Data Summary (20 tasks from `codex cloud list`)

| Status | Count | Prompt Type | Files Changed |
|--------|-------|-------------|---------------|
| error  | 13    | ALL are "explain/document/inspect" prompts | 0 for every task |
| ready  | 7     | Code-modifying ("Fix...", "Analyze...") OR trivial ("Say hello") | 0-289 lines |

Key observation: **"Explain the codebase"** succeeded on Feb 9 (1 attempt) but fails on Feb 23 (4 attempts each).

### Root Cause 1: Non-Code Prompts on a Code-Generation Platform (PRIMARY)

Codex Cloud is designed as an **autonomous code agent**, not a Q&A system. Per [official docs](https://developers.openai.com/codex/cloud/environments/):

> "Agent runs terminal commands, edits code, and validates work → Results displayed with file diffs"

When prompted to "explain" or "document" code:
1. The agent enters the sandbox and reads the codebase
2. It tries to generate an explanation, but the platform expects **file modifications** (diffs)
3. If the agent produces no code changes across all attempts, the task is marked `error`
4. All 13 error tasks have 0 files changed across all 4 attempts = consistent failure

**Evidence:**
- 100% of error tasks are "explain/document/inspect" prompts
- 100% of code-modifying prompts ("Fix side panel", "Analyze and refine") succeeded
- "Say hello" succeeded (trivially satisfiable)
- The `codex cloud status` output shows `[ERROR]` with `no diff` for every failed task

### Root Cause 2: Model Override Silently Ignored

[Official docs](https://developers.openai.com/codex/models/) state:

> "Currently, you can't change the default model for Codex cloud tasks."

CodexBridge sends `-c model="gpt-5.3-codex"` via the CLI, but this is **silently ignored** for cloud tasks. The platform uses its own default model. This doesn't directly cause errors but means:
- The model selector in POWER CONSOLE has no effect on cloud tasks
- Users may think they're using a specific model when they're not
- The `-c model=` flag adds unnecessary noise to the CLI command

[Community report](https://community.openai.com/t/cannot-use-gpt-5-3-codex-on-codex-cloud/1373709): "Cannot use GPT-5.3-Codex on Codex Cloud" — confirmed as of Feb 20, 2026.

### Root Cause 3: GPT-5.3-Codex Platform Instability

[Known issues](https://www.penligent.ai/hackinglabs/gpt-5-3-codex-bug-reports-verified-why-sessions-stall-terminals-hang-and-safety-boundaries-desync/) with gpt-5.3-codex include:
- Sessions stalling and terminals hanging
- Early termination of responses
- Safety boundary desync

[OpenAI Status](https://status.openai.com/incidents/01KEDP2078ND35EQG75BVDZE5E) had an incident: "Some Codex cloud tasks are failing." Multiple [GitHub issues](https://github.com/openai/codex/issues) open in Feb 2026 related to sandbox and cloud task failures.

The Feb 9 "Explain the codebase" task that succeeded may have run during a stable period, while Feb 23 tasks hit platform instability.

### Additional Finding: Attempts Cap

The [official documentation](https://developers.openai.com/codex/cli/reference/) specifies `--attempts` accepts **1-4**. CodexBridge's POWER CONSOLE offers up to 8 (`ATTEMPT_OPTIONS = [1, 2, 3, 4, 5, 6, 7, 8]`), which would cause CLI errors for values > 4.

---

## Plan: CodexBridge Improvements

### 1. Add Prompt Type Warning System

**File:** `src/renderer/src/pages/TaskSubmitPage.tsx`

Detect when the user's prompt is unlikely to produce code changes and show a warning:

```typescript
function detectNonCodePrompt(prompt: string): string | null {
  const lower = prompt.toLowerCase().trim()
  const nonCodePatterns = [
    /^explain\b/, /^describe\b/, /^document\b/, /^summarize\b/,
    /^inspect\b/, /^analyze\b.*\bstructure\b/, /^list\b.*\bfiles\b/,
    /^what\b/, /^how\b.*\bwork/, /^tell\b.*\babout\b/
  ]
  for (const pat of nonCodePatterns) {
    if (pat.test(lower)) {
      return 'CODEX CLOUD EXPECTS CODE CHANGES. "EXPLAIN" PROMPTS MAY FAIL. REPHRASE AS A CODE TASK (E.G. "ADD DOCUMENTATION COMMENTS TO ALL EXPORTED FUNCTIONS").'
    }
  }
  return null
}
```

Display warning in `text-accent-amber` below the prompt input. Do NOT block submission — just warn.

### 2. Cap Attempts at 4

**File:** `src/renderer/src/pages/TaskSubmitPage.tsx`

Change `ATTEMPT_OPTIONS` from `[1, 2, 3, 4, 5, 6, 7, 8]` to `[1, 2, 3, 4]` per official documentation.

### 3. Remove Model Override for Cloud Exec

**File:** `src/main/services/codex.service.ts` (line 50)

Remove or comment out the model override line since cloud tasks don't support model selection:
```typescript
// Model override is not supported for cloud tasks per OpenAI docs
// if (options.model) args.push('-c', `model="${options.model}"`)
```

Add a comment explaining why. Keep the model selector in the UI but add a note "(CLOUD IGNORES)" next to it.

### 4. Show Task URL Prominently in Task Views

**Files:**
- `src/renderer/src/pages/TaskDetailPage.tsx` — Add clickable task URL at the top
- `src/renderer/src/pages/tasks/MasterDetailView.tsx` — Show URL in detail pane
- `src/renderer/src/pages/dashboard/OperationsView.tsx` — Add URL to expanded task view

The task URL (e.g., `https://chatgpt.com/codex/tasks/task_e_...`) allows users to see full error details, logs, and attempt information in the Codex web UI, which provides much more detail than the CLI.

Implementation: Use `window.open(url, '_blank')` from the renderer — this triggers `mainWindow.webContents.setWindowOpenHandler()` in `src/main/index.ts:43` which already calls `shell.openExternal()`. No new IPC handler needed.

### 5. Improve Error Status Display

**Files:**
- `src/renderer/src/pages/tasks/MasterDetailView.tsx`
- `src/renderer/src/pages/tasks/PipelineView.tsx`
- `src/renderer/src/pages/dashboard/OperationsView.tsx`

For tasks with `status === 'error'`:
- Show `ERROR: NO CODE CHANGES PRODUCED` when `summary.files_changed === 0`
- Show `ERROR: SEE CODEX WEB UI FOR DETAILS` as fallback
- Add a "VIEW IN BROWSER" button that opens the task URL

### 6. Add Model Override Warning in POWER CONSOLE

**File:** `src/renderer/src/pages/TaskSubmitPage.tsx`

Below the model selector, add: `CLOUD TASKS USE DEFAULT MODEL — SELECTION HAS NO EFFECT` in `text-text-tertiary text-xs`.

---

## Files to Modify

| File | Changes |
|------|---------|
| `src/renderer/src/pages/TaskSubmitPage.tsx` | Add `detectNonCodePrompt()`, warning display, cap attempts at 4, model override note |
| `src/main/services/codex.service.ts` | Remove `-c model=` for cloud exec, add comment |
| `src/renderer/src/pages/tasks/MasterDetailView.tsx` | Add task URL display, error detail text |
| `src/renderer/src/pages/tasks/PipelineView.tsx` | Add error detail for 0-change tasks |
| `src/renderer/src/pages/dashboard/OperationsView.tsx` | Add task URL in expanded view, error detail |
| `src/renderer/src/pages/TaskDetailPage.tsx` | Add task URL, "VIEW IN BROWSER" button |
| _(no new IPC needed)_ | `window.open(url, '_blank')` already routes through `shell.openExternal` via `setWindowOpenHandler` in `src/main/index.ts:43` |

---

## Verification

1. `npm run build` — 0 errors
2. `npm run dev` — launch app
3. **Prompt warning**: Type "Explain the codebase" in POWER CONSOLE → verify amber warning appears
4. **Attempts cap**: Verify dropdown shows max 4
5. **Model note**: Verify model selector shows "CLOUD IGNORES" note
6. **Task URL**: Navigate to ALL TASKS → click a task → verify URL is clickable/opens in browser
7. **Error detail**: Verify error tasks show "NO CODE CHANGES PRODUCED" message
8. **Submit a code-modifying task**: Try "Add a comment to the top of README.md" → verify it succeeds
