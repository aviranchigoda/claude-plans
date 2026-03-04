# Expand Screenshot System for Codex + Fix Close Button

## Context

The user has a custom Cmd+Shift+P screenshot system (Hammerspoon + shell script) that captures screenshots and makes them available to Claude Code both locally and on remote servers. Two changes are needed:

1. **Bug fix**: The close (X) button in the popup doesn't work — users must wait 12s for timeout
2. **Feature**: Expand the system to support OpenAI Codex in 3 environments: local MacBook, Linode servers via SSH, and Codex Cloud (OpenAI — via `--image` attachment, not file copy)

**Core constraint:** Codex Cloud image upload must be implemented as task-time image attachment with `--image`, because `codex cloud` does not implement a file copy command, and global flags propagate to `codex cloud exec`.

## Files to Modify

| File | Change |
|---|---|
| `~/bin/claude-paste.sh` | Add Codex local save, remote SCP, Codex Cloud attach snippet, switch to JSON output |
| `~/.hammerspoon/init.lua` | Fix close button + expand UI to 5 draggable options + parse JSON |

---

## Change 1: Shell Script (`~/bin/claude-paste.sh`)

### Configuration additions

```bash
CODEX_LOCAL_DIR="$HOME/.codex/paste-cache/images"
CODEX_REMOTE_PATH=".codex/paste-cache/images"
CODEX_CLOUD_ENV="${CODEX_CLOUD_ENV:-698528a0d15881918d7dd00e234351eb}"
```

### Directory setup

```bash
mkdir -p "$LOCAL_PREVIEW_DIR" "$CODEX_LOCAL_DIR"
```

### Capture flow

1. `screencapture -ic` (interactive clipboard capture — keep existing behavior)
2. `pngpaste` to save to a temp file
3. Atomic rename into Claude local dir (`~/.claude/paste-preview/`)
4. Copy to Codex local dir (`~/.codex/paste-cache/images/`)
5. Put image back on clipboard via `osascript` (existing)

### Remote uploads (background, non-blocking)

```bash
# Claude remote (existing)
(scp -q "$LOCAL_FILE" "${SSH_ALIAS}:${REMOTE_PATH}/${FILENAME}" 2>/dev/null &)

# Codex remote (new)
(scp -q "$CODEX_LOCAL_FILE" "${SSH_ALIAS}:${CODEX_REMOTE_PATH}/${FILENAME}" 2>/dev/null &)
```

### Codex Cloud handle (no upload — attachment snippet)

Instead of copying to `/workspace/...`, generate an `--image` flag fragment:
```bash
CODEX_CLOUD_FRAGMENT="--image \"${CODEX_LOCAL_FILE}\""
CODEX_CLOUD_TEMPLATE="codex cloud exec --env \"${CODEX_CLOUD_ENV}\" --image \"${CODEX_LOCAL_FILE}\" \"<PROMPT>\""
```

### Output: JSON (replaces colon-separated format)

Switch from `SUCCESS:field1:field2:...` to a single-line JSON object for extensibility:

```json
{
  "status": "ok",
  "basename": "2026-03-02_141530_ab12cd.png",
  "bytes": 143812,
  "claude_local": "/Users/aviranchigoda/.claude/paste-preview/2026-03-02_141530_ab12cd.png",
  "claude_remote": "/home/ai_dev/.claude/paste-cache/images/2026-03-02_141530_ab12cd.png",
  "codex_local": "/Users/aviranchigoda/.codex/paste-cache/images/2026-03-02_141530_ab12cd.png",
  "codex_remote": "/home/ai_dev/.codex/paste-cache/images/2026-03-02_141530_ab12cd.png",
  "codex_cloud_fragment": "--image \"/Users/aviranchigoda/.codex/paste-cache/images/2026-03-02_141530_ab12cd.png\"",
  "codex_cloud_template": "codex cloud exec --env \"698528a0d15881918d7dd00e234351eb\" --image \"/Users/aviranchigoda/.codex/paste-cache/images/2026-03-02_141530_ab12cd.png\" \"<PROMPT>\""
}
```

### Cleanup

Keep existing cleanup logic (delete old files, keep last 10) but apply to both directories.

---

## Change 2: Fix Close Button (`~/.hammerspoon/init.lua`)

**Root cause:** `navigationCallback` with `didStartProvisionalNavigation` never fires for `hammerspoon://` because the webview can't navigate to an unregistered scheme.

**Fix:** Replace `navigationCallback` (lines 237-245) with `policyCallback`, which intercepts navigation **before** it happens:

```lua
previewWebview:policyCallback(function(action, webview, details)
    if action == "navigationAction" then
        local url = details and details.request and details.request.URL
        if url and string.match(url, "^hammerspoon://close") then
            hs.timer.doAfter(0, function() closePreview() end)
            return false
        end
    end
    return true
end)
```

---

## Change 3: Expand Popup UI (`~/.hammerspoon/init.lua`)

### Parse JSON output

Replace the colon-separated `output:match()` pattern with:

```lua
local ok, data = pcall(hs.json.decode, output)
if ok and data.status == "ok" then
    showPreview(data)
else
    showError("Failed to parse output")
end
```

### Updated `showPreview` function

Signature changes from `showPreview(localPath, remotePath, fileSize)` to `showPreview(data)` where `data` is the decoded JSON object.

### Window dimensions

- Width: 480px (was 420)
- Height: 580px (was 400)

### Layout: 2-column grid with 5 cards

```
+------------------------------------------+
| Screenshot Ready                    [X]  |
+------------------------------------------+
|           [Image Preview]                |
+------------------------------------------+
| CLAUDE CODE            | CODEX           |
|                        |                 |
| [Local] green          | [Local] green   |
| [Remote SSH] green     | [Remote] green  |
|                        | [Cloud] green   |
+------------------------------------------+
| filesize • Esc to close                  |
+------------------------------------------+
```

### Color scheme — unified black & green

All cards use the same green `#32d74b` border and label color, matching the original LOCAL Claude Code style.

| Option | Border Color | Hover Border | Hover Glow |
|---|---|---|---|
| All cards | `#32d74b` | `#4ade80` | `rgba(50, 215, 75, 0.3)` |

**In `~/.hammerspoon/init.lua`**, replace all per-card color CSS rules (lines 158-205) with a single unified rule:

```css
.option {
    border-color: #32d74b;
}
.option:hover {
    border-color: #4ade80;
    box-shadow: 0 0 15px rgba(50, 215, 75, 0.3);
    background: #0a1a0d;  /* dark green tint instead of blue */
}
.option-label {
    color: #32d74b;
}
```

Remove all individual `.option-claude-local`, `.option-claude-remote`, `.option-codex-local`, `.option-codex-remote`, `.option-codex-cloud` border/hover/label rules — they're replaced by the unified styles above.

### Drag behavior

- Cards 1-4: `dragstart` sets `text/plain` to the file path (existing behavior)
- Card 5 (Codex Cloud): `dragstart` sets `text/plain` to `codex_cloud_fragment` (e.g., `--image "/path/to/file.png"`)
- The Codex Cloud card description shows the full template command for reference

### CSS grid

```css
.options {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
}
.option-codex-cloud {
    grid-column: 2;  /* stays in right column */
}
```

Each card is smaller (padding: 10px, font-size: 13px for label, 9px for path) to fit 5 cards.

---

## Change 4: Commit and Push to GitHub

**Repo:** `aviranchigoda/agentic-vision` (exists on GitHub, not cloned locally)

### Steps

1. Clone `aviranchigoda/agentic-vision` to `~/Desktop/agentic-vision/`
2. Copy the two modified files into the repo (preserving directory structure):
   - `~/bin/claude-paste.sh` → `agentic-vision/bin/claude-paste.sh`
   - `~/.hammerspoon/init.lua` → `agentic-vision/hammerspoon/init.lua`
3. Stage both files
4. Commit with a detailed message covering:
   - Codex support (local, remote SSH, Cloud via `--image` attachment)
   - Close button bug fix (policyCallback replacing navigationCallback)
   - JSON output format (replacing colon-separated)
   - Unified green/black color scheme
5. Push to origin

---

## Verification

1. **Close button**: Cmd+Shift+P → take screenshot → click X → popup dismisses immediately
2. **Esc key**: Still works to close popup
3. **Claude Local (green)**: Drag yields `~/.claude/paste-preview/FILENAME.png`; file exists
4. **Claude Remote (blue)**: Drag yields `/home/ai_dev/.claude/paste-cache/images/FILENAME.png`; SCP uploaded
5. **Codex Local (orange)**: Drag yields `~/.codex/paste-cache/images/FILENAME.png`; file exists
6. **Codex Remote (purple)**: Drag yields `/home/ai_dev/.codex/paste-cache/images/FILENAME.png`; SCP uploaded
7. **Codex Cloud (cyan)**: Drag yields `--image "/path/to/file.png"`; can paste into `codex cloud exec` command
8. **Reload Hammerspoon**: Cmd+Shift+R or menu → verify all functionality works
