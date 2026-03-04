# Session ID Integration — Claude Code x iTerm2 Plan Picker [COMPLETED]

## Context

Extending `plan_picker.py` to surface Claude Code session IDs in the iTerm2 status bar knob and enable transcript operations across multi-pane layouts (8-12+ simultaneous Claude Code panes). The system needs to extract session UUIDs from terminal scrollback, display them in the knob, and allow single-pane and bulk transcript viewing via `uvx claude-code-transcripts`.

**Single file change:** `~/terminus/src/plan_picker.py` (currently 413 lines, target ~620 lines). The deployed copy at `~/Library/Application Support/iTerm2/Scripts/AutoLaunch/plan_picker.py` is identical and will be updated by copying after.

## What Changes

### New Capabilities
1. **Session ID extraction** — regex scan of terminal scrollback for `session_id:UUID` or `--resume UUID` patterns, with process table fallback
2. **Updated knob display** — `📋 Plan Title │ 🔑 a1b2c3d4 [host] │ n=8`
3. **Context menu on click** — Alert with buttons: Switch Plan, Copy Session ID, View Transcript, View ALL Transcripts
4. **Bulk transcript** — enumerate all Claude Code panes in current tab, resolve UUIDs, fan out `uvx claude-code-transcripts` in split panes
5. **SessionIDCache** — 5min TTL cache for pane→UUID mappings, invalidated by SessionTerminationMonitor

### API Capabilities (verified from iterm2 2.14 source)
| Feature | API | Notes |
|---|---|---|
| Scrollback read | `session.async_get_contents(first_line, n_lines)` | Requires `async_get_line_info()` first, inside `iterm2.Transaction` |
| Modal dialog | `iterm2.Alert(title, subtitle)` + `.add_button()` | `async_run()` returns button_index + 1000 |
| Session close events | `iterm2.SessionTerminationMonitor(conn)` | Context manager, `async_get()` returns session_id |
| Split pane | `session.async_split_pane(vertical=True)` | No `command` param — use `async_send_text()` after |
| All panes in tab | `tab.sessions` | Returns list of all Session objects |
| `uvx` | `/opt/homebrew/bin/uvx` | Available locally |

## Implementation Steps

### Step 1: Add imports and constants
After line 20 (`import iterm2`), add:
```python
import re
from collections import defaultdict
```

After line 30 (`ACTIVE_LINK`), add:
```python
_SESSION_UUID_RE = re.compile(
    r'(?:session_id:\s*|--resume\s+(?:session_id:)?)'
    r'([0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12})',
    re.IGNORECASE,
)
_SCROLLBACK_SCAN_LINES = 500
_SID_CACHE_TTL = 300.0
_TRANSCRIPT_CMD = "uvx claude-code-transcripts"
```

### Step 2: Add SessionIDCache class
Insert after the new constants, before `PlanInfo`:
- `get(session_id) -> Optional[str]` — returns cached UUID or None if expired
- `put(session_id, uuid)` — stores mapping with timestamp
- `invalidate(session_id)` — removes entry (called on session close)
- Module-level singleton: `_sid_cache = SessionIDCache()`

### Step 3: Add session ID extraction functions
Insert after SessionIDCache, before PlanBackend:

**`extract_session_id_from_scrollback(connection, session)`**
- Uses `iterm2.Transaction` to atomically read line_info + contents
- Scans last 500 lines of scrollback from bottom up
- Returns first UUID match or None

**`extract_session_id_from_process_table(session)`**
- Gets `jobPid` via `session.async_get_variable("jobPid")`
- Runs `ps -o args= -g <pgid>` to find Claude Code processes
- Regex-matches UUID from process arguments
- Local-only fallback (no help for SSH sessions)

**`resolve_session_id(connection, session)`**
- Checks cache first
- Tries scrollback, then process table
- Caches result on success

### Step 4: Modify `refresh_knob_text` (line 273)
Update to include session ID and pane count in the display:
- Read session ID from cache only (no scrollback scan on 2s poll)
- Count panes via `app.current_terminal_window.current_tab.sessions`
- Format: `📋 {title} │ 🔑 {sid[:8]} [{host}] │ n={count}`
- Session ID segment omitted if not cached yet
- Pane count omitted if n=1

### Step 5: Add action helper functions (before `main()`)

**`_copy_to_clipboard(text)`** — `pbcopy` via subprocess in executor

**`_view_transcript(session, uuid, host_label)`**
- Local: `uvx claude-code-transcripts --session {uuid}` in split pane
- Remote: `ssh {host_label} 'uvx claude-code-transcripts --session {uuid}'` in split pane
- Split pane command ends with `; exit` for auto-close

**`_view_all_transcripts(app, connection)`**
- Gets all sessions from `tab.sessions`
- Resolves UUIDs for all panes concurrently via `asyncio.gather()`
- Groups by host label
- For each pane with a UUID: creates a split pane with the transcript command
- SSH ControlMaster handles connection pooling (no explicit batching needed)
- Shows Alert error if no Claude Code sessions found

### Step 6: Replace `on_click` handler (inside `main()`)
New handler shows `iterm2.Alert` with buttons:
1. "Switch Plan" → existing `launch_plan_picker`
2. "Copy Session ID" → `_copy_to_clipboard(full_uuid)` or error Alert
3. "View Transcript" → `_view_transcript` for focused pane or error Alert
4. "View ALL (n)" → `_view_all_transcripts` (only shown when n > 1)
5. "Cancel"

Alert subtitle shows: `Session: {sid_short} | Host: {host} | Panes: {n}`
Button returns: button_index + 1000 (verified from iterm2 source)

### Step 7: Add SessionTerminationMonitor + modify main() loop
Replace the single FocusMonitor `while True` with two concurrent async tasks via `asyncio.gather()`:

**focus_loop():**
- Same as current FocusMonitor loop
- Added: calls `resolve_session_id(connection, session)` before `refresh_knob_text` on focus change

**termination_loop():**
- `async with iterm2.SessionTerminationMonitor(connection)`
- On termination: `_sid_cache.invalidate(session_id)` + `_backend_cache.pop(session_id, None)`

### Step 8: Update StatusBarComponent exemplar
Change exemplar to: `📋 Plan Title │ 🔑 a1b2c3d4 [host] │ n=3`

### Step 9: Deploy and commit
1. Copy updated file to `~/Library/Application Support/iTerm2/Scripts/AutoLaunch/plan_picker.py`
2. Commit to terminus repo with detailed message
3. Push to GitHub

## Files to Modify

| File | Action |
|---|---|
| `~/terminus/src/plan_picker.py` | MODIFY — add ~200 lines for session ID extraction, cache, menu, transcript ops |
| `~/Library/Application Support/iTerm2/Scripts/AutoLaunch/plan_picker.py` | COPY — deploy updated version |

## Verification

1. **Syntax check**: `python3 -c "import ast; ast.parse(open('plan_picker.py').read())"`
2. **Session ID extraction**: Start Claude Code in a pane, restart iTerm2, verify knob shows `🔑 {uuid[:8]}`
3. **Click menu**: Click knob → verify Alert shows 4-5 buttons with correct session info
4. **Copy Session ID**: Click "Copy Session ID" → `pbpaste` should output full UUID
5. **Single transcript**: Click "View Transcript" → split pane opens with transcript output
6. **Bulk transcript**: With 2+ Claude Code panes, click "View ALL" → split panes open for each
7. **Tab switch**: Switch tabs → verify session ID updates in knob
8. **Pane close**: Close a pane → verify cache invalidation (no stale IDs)
