# Implement Missing Features in plan_picker.py

## Context

The detailed Session ID Integration plan specifies ~15 features. The current implementation at `~/terminus/src/plan_picker.py` (706 lines) covers ~55-60% of them. This plan covers implementing the remaining features to bring it to full compliance. The deployed copy at `~/Library/Application Support/iTerm2/Scripts/AutoLaunch/plan_picker.py` must be updated after.

**API constraints discovered:**
- No global keyboard shortcuts via iTerm2 Python API (can only *monitor* keystrokes, not register shortcuts)
- No runtime tooltips on StatusBarComponent (only static `detailed_description` for picker UI)
- `iterm2.Alert` has no hard button limit but is unwieldy past 5 buttons
- `window.async_create_tab()` is fully available for collector mode

**Single file to modify:** `~/terminus/src/plan_picker.py` (target ~950 lines)
**Deploy after:** copy to `~/Library/Application Support/iTerm2/Scripts/AutoLaunch/plan_picker.py`

---

## Implementation Steps (in dependency order)

### Step 1: Add imports + `invalidate_all()` on SessionIDCache

**File:** `plan_picker.py`

Add `import datetime` and `import base64` to the imports block (after line 17).

Add to `SessionIDCache` class, after `invalidate()` (after line 66):
```python
def invalidate_all(self) -> None:
    self._store.clear()
```

---

### Step 2: Add `read_plan_content` / `write_plan_content` to backends

These are needed by Inject Plan, Mark Task Complete, and + New Plan.

**PlanBackend ABC** (after line 169):
```python
@abstractmethod
def read_plan_content(self, path: str) -> Optional[str]:
    ...

@abstractmethod
def write_plan_content(self, path: str, content: str) -> bool:
    ...
```

**LocalBackend** (after `set_active_plan`, line 232):
```python
def read_plan_content(self, path: str) -> Optional[str]:
    try:
        return Path(path).read_text(encoding="utf-8")
    except OSError:
        return None

def write_plan_content(self, path: str, content: str) -> bool:
    try:
        Path(path).write_text(content, encoding="utf-8")
        return True
    except OSError:
        return False
```

**SSHBackend** (after `set_active_plan`, line 317):
```python
def read_plan_content(self, path: str) -> Optional[str]:
    return self._ssh_exec(f"cat '{path}'", timeout=10.0)

def write_plan_content(self, path: str, content: str) -> bool:
    encoded = base64.b64encode(content.encode("utf-8")).decode("ascii")
    result = self._ssh_exec(f"echo '{encoded}' | base64 -d > '{path}'", timeout=10.0)
    return result is not None
```

---

### Step 3: Extract `enumerate_claude_panes()` as reusable function

**Location:** New section after `_view_all_transcripts` (after line 576), before "Main":

```python
async def enumerate_claude_panes(
    app: iterm2.App, connection: iterm2.Connection, scope: str = "tab",
) -> List[Tuple[iterm2.Session, str, str]]:
    """Return (session, host_label, uuid) for all Claude Code panes."""
```

- `scope="tab"`: scan `win.current_tab.sessions`
- `scope="window"`: iterate `win.tabs`, flatten all `tab.sessions`
- Uses same concurrent resolution pattern currently inlined in `_view_all_transcripts` (lines 536-553): `asyncio.gather(*[_resolve(s) for s in all_sessions])`
- Filters out exceptions and None UUIDs

Then **refactor `_view_all_transcripts`** to call `enumerate_claude_panes()` instead of inlining the resolution logic (removes ~18 lines, replaced by function call).

---

### Step 4: Add confirmation dialog helper

**Location:** After `enumerate_claude_panes`:

```python
async def _confirm_bulk_operation(
    connection: iterm2.Connection, operation: str,
    resolved: List[Tuple[iterm2.Session, str, str]],
) -> bool:
    """Show confirmation listing sessions/hosts. Returns True if confirmed."""
```

- Groups by host, shows count per host in subtitle
- Two buttons: "Proceed" (returns 1000 → True) and "Cancel" (returns 1001 → False)

**Integrate** into `_view_all_transcripts` after the "no sessions" check.

---

### Step 5: Add new action functions

All in the "Transcript action helpers" section, after `_view_transcript` (after line 521):

#### `_inject_plan(session, backend, host_label)`
1. Get active plan via `backend.get_active_plan()` (in executor)
2. Read content via `backend.read_plan_content(plan.path)` (in executor)
3. If no plan, show error alert and return
4. Format: `"Here is the current plan:\n\n{content}"`
5. Send via `session.async_send_text(injection)` — no trailing newline so user reviews before submitting

#### `_mark_task_complete(connection, session, backend, host_label)`
1. Get active plan + read content (in executor)
2. Parse for `- [ ]` lines, collect `(line_index, task_text)` tuples
3. If none uncompleted, show "All tasks complete!" alert
4. Show alert with up to 4 task buttons (truncated to 40 chars) + subtitle showing count if more exist
5. On selection: toggle `- [ ]` → `- [x]` on the matched line
6. Write back via `backend.write_plan_content()` (in executor)

#### `_new_plan(connection, session, backend, host_label)`
1. Generate filename: `new-plan-{YYYYMMDD-HHMMSS}.md`
2. Create template: `# New Plan\n\nPriority: medium\n\n## Tasks\n\n- [ ] Task 1\n`
3. Write via `backend.write_plan_content()`
4. Set as active via `backend.set_active_plan()`
5. Open in editor in split pane: `vim '{path}'` (local) or `ssh {host} 'vim {path}'` (remote)

#### `_resume_session(session, cached_uuid, connection)`
1. Resolve UUID if not cached
2. If no UUID, show error alert
3. Open split pane, send `claude --resume session_id:{uuid}\n`
4. Fallback: send to same pane if split fails

#### `_export_all_transcripts(app, connection)`
1. Call `enumerate_claude_panes(app, connection, scope="tab")`
2. If none, show alert and return
3. Call `_confirm_bulk_operation()` — return if cancelled
4. Create `~/transcripts/{YYYY-MM-DD-HHMMSS}/` directory
5. Group by host, build export commands:
   - Local: `uvx claude-code-transcripts --session {uuid} > {dir}/{uuid[:8]}.md`
   - Remote: `ssh {host} 'uvx ...' > {dir}/{uuid[:8]}.md`
6. Execute via `run_in_executor` with `subprocess.run`
7. Show completion alert with directory path

---

### Step 6: Restructure `on_click` to two-level menu

**Replace** the body of `on_click` (lines 613-677) with a two-level alert system:

**Primary alert** — 3 buttons:
- "Plans..." (1000)
- "Session..." (1001)
- "Bulk..." (1002)

**Plans submenu** (on primary result == 1000):
- "Switch Plan" (1000) → `launch_plan_picker()`
- "Inject Plan" (1001) → `_inject_plan()`
- "Mark Task Done" (1002) → `_mark_task_complete()`
- "+ New Plan" (1003) → `_new_plan()`

**Session submenu** (on primary result == 1001):
- "Copy Session ID" (1000) → existing clipboard logic
- "View Transcript" (1001) → existing `_view_transcript()`
- "Resume Session" (1002) → `_resume_session()`

**Bulk submenu** (on primary result == 1002):
- "View ALL Transcripts" (1000) → `_view_all_transcripts()`
- "Export ALL to Files" (1001) → `_export_all_transcripts()`

Submenu helpers are inline lambdas or short local functions within `on_click` to keep them close to their dispatch logic.

---

### Step 7: Host-grouped batching in `_view_all_transcripts`

**Refactor** `_view_all_transcripts` to use a collector tab instead of N split panes:

1. Call `enumerate_claude_panes()` + `_confirm_bulk_operation()`
2. Group resolved panes by host
3. Create collector tab via `win.async_create_tab()` (handle None fallback)
4. One horizontal split per host in the collector tab
5. Each split gets a compound command: all transcripts for that host concatenated with `&&`
6. Remote hosts: single `ssh {host} '{cmd1} && {cmd2}'` instead of N separate SSH calls

---

### Step 8: KeystrokeMonitor (optional, opt-in)

**Location:** New `keystroke_loop()` function inside `main()`, added to `asyncio.gather()` on line 703.

- Only activates if `~/.claude/plan-picker-hotkeys` file exists
- Monitors for Ctrl+Shift+P (plan picker) and Ctrl+Shift+R (resume session)
- Uses `iterm2.KeystrokeMonitor` context manager
- Keystrokes still pass through to the terminal (monitoring only)
- **Implementation note**: Implement as a stub/comment initially. Can be fully built later since it's opt-in and doesn't affect core UX.

---

### Step 9: Deploy + Update docs

1. Copy updated file to `~/Library/Application Support/iTerm2/Scripts/AutoLaunch/plan_picker.py`
2. Update `~/terminus/README.md` with new menu structure documentation
3. Commit to terminus repo

---

## Files to Modify

| File | Action |
|---|---|
| `~/terminus/src/plan_picker.py` | MODIFY — all features (706 → ~950 lines) |
| `~/Library/Application Support/iTerm2/Scripts/AutoLaunch/plan_picker.py` | COPY — deploy |
| `~/terminus/README.md` | UPDATE — document new menu actions |

## Existing Code to Reuse

| Function/Class | Location | Reused By |
|---|---|---|
| `resolve_backend(session)` | line 335 | All new actions (host routing) |
| `SSHBackend._ssh_exec(cmd)` | line 240 | read/write_plan_content |
| `LocalBackend._parse_plan(filepath)` | line 177 | Mark Task Complete (task parsing) |
| `launch_plan_picker()` | line 447 | Switch Plan action (unchanged) |
| `_copy_to_clipboard(text)` | line 499 | Copy Session ID action (unchanged) |
| `_view_transcript(session, uuid, host_label)` | line 508 | View Transcript action (unchanged) |
| `resolve_session_id(connection, session)` | line 127 | Resume Session, Export ALL |

## Verification

1. **Syntax check**: `python3 -c "import ast; ast.parse(open('plan_picker.py').read())"`
2. **iTerm2 reload**: Restart iTerm2 → verify status bar component loads without error
3. **Primary menu**: Click knob → verify 3 category buttons appear (Plans, Session, Bulk)
4. **Plans submenu**: Click "Plans..." → verify 4 buttons → test Switch Plan, Inject Plan, Mark Task Complete, + New Plan
5. **Session submenu**: Click "Session..." → verify 3 buttons → test Copy ID, View Transcript, Resume
6. **Bulk submenu**: Click "Bulk..." → verify 2 buttons → test View ALL (with confirmation), Export ALL
7. **Host-grouped batching**: With 2+ hosts, verify collector tab opens with per-host splits
8. **Confirmation dialog**: Verify bulk operations show session list before executing
9. **Deploy sync**: `diff` source and deployed copy → should be identical
