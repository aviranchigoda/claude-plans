# Fix: "Screenshot: Failed to parse output" error

## Context

Pressing Cmd+Shift+P triggers `claude-paste.sh` via Hammerspoon. Hammerspoon's `hs.execute(cmd, true)` runs the script through a login shell with `2>&1`, merging stderr into stdout. The script's cleanup lines use `head -n -10` which is a GNU-only feature — macOS BSD `head` doesn't support negative line counts and writes `head: illegal line count -- -10` to stderr. These error messages get prepended to the JSON output, causing `hs.json.decode` to fail.

**Reproduced output:**
```
head: illegal line count -- -10
head: illegal line count -- -10
{"status":"ok","basename":"..."}
```

## Changes

### 1. Fix macOS-incompatible `head -n -10` in `bin/claude-paste.sh` (lines 54-55)

**Before:**
```bash
find "$CLAUDE_LOCAL_DIR" -name "*.png" -type f 2>/dev/null | sort | head -n -10 | xargs rm -f 2>/dev/null || true
find "$CODEX_LOCAL_DIR" -name "*.png" -type f 2>/dev/null | sort | head -n -10 | xargs rm -f 2>/dev/null || true
```

**After:**
```bash
ls -1t "$CLAUDE_LOCAL_DIR"/*.png 2>/dev/null | tail -n +11 | xargs rm -f 2>/dev/null || true
ls -1t "$CODEX_LOCAL_DIR"/*.png 2>/dev/null | tail -n +11 | xargs rm -f 2>/dev/null || true
```

`ls -1t` lists files sorted by modification time (newest first). `tail -n +11` skips the first 10 (the ones to keep) and outputs the rest (to delete). Both commands are macOS-compatible. This also fixes a secondary bug where the cleanup never actually worked on macOS.

### 2. Redirect `osascript` stdout in `bin/claude-paste.sh` (line 95)

Add `>/dev/null` to prevent any unexpected stdout from corrupting the JSON:
```bash
osascript -e "set the clipboard to ..." >/dev/null
```

### 3. Add defensive JSON extraction in `hammerspoon/init.lua` (line 322-334)

Strip any non-JSON content before parsing, so future stderr leaks don't break parsing:

```lua
-- Strip non-JSON content (hs.execute merges stderr into stdout)
local jsonStart = output:find("{")
if jsonStart and jsonStart > 1 then
    output = output:sub(jsonStart)
end
```

## Files to modify

1. `bin/claude-paste.sh` — fix cleanup commands (lines 54-55), redirect osascript (line 95)
2. `hammerspoon/init.lua` — add JSON extraction before parsing (after line 322)

## Verification

1. Run `~/bin/claude-paste.sh 2>&1` — confirm no `head:` errors in output
2. Run `/bin/zsh -l -c '~/bin/claude-paste.sh' 2>&1` — confirm clean JSON only
3. Press Cmd+Shift+P — confirm the preview window appears with drag cards
4. Reload Hammerspoon config and repeat Cmd+Shift+P
