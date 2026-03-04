# Fix: Remaining Hook Errors (Voice Plugin + Read Hook Format)

## Context

After fixing the safety-hooks Python 3.10+ compatibility (already done), two more hook issues remain:

1. **Voice plugin `stop_hook.py`** crashes on every session Stop event with the same Python 3.10+ `| None` syntax error
2. **`read_env_protection_hook.py`** returns a non-standard response format that Claude Code logs as an error on every Read operation

## Issue 1: Voice Stop Hook — Python 3.10+ Syntax

**File:** `~/.claude/plugins/cache/cctools-plugins/voice/1.10.4/hooks/stop_hook.py`

6 occurrences of `| None` syntax on lines 87, 123, 151, 168, 213, 297. Crashes at line 87 (first function definition reached) with:
```
TypeError: unsupported operand type(s) for |: 'type' and 'NoneType'
```

### Fix

Add `from __future__ import annotations` after the module docstring in `stop_hook.py` — both the cache and marketplace copies:
- `~/.claude/plugins/cache/cctools-plugins/voice/1.10.4/hooks/stop_hook.py`
- `~/.claude/plugins/marketplaces/cctools-plugins/plugins/voice/hooks/stop_hook.py`

## Issue 2: Read Hook Response Format

**File:** `~/.claude/plugins/cache/cctools-plugins/safety-hooks/1.10.4/hooks/read_env_protection_hook.py`

When allowing a Read (non-.env file), the hook returns:
```json
{"hookSpecificOutput": {"permissionDecision": "allow"}}
```

Claude Code logs this as `Hook PreToolUse:Read (PreToolUse) error:` because it expects the standard format:
```json
{"decision": "approve"}
```

The `hookSpecificOutput` wrapper is only needed for deny/ask decisions. For allow, all other hooks use `{"decision": "approve"}`.

### Fix

Change the allow response in `read_env_protection_hook.py` from:
```python
print(json.dumps({
    "hookSpecificOutput": {
        "permissionDecision": "allow"
    }
}))
```
to:
```python
print(json.dumps({"decision": "approve"}))
```

This change in both locations (the non-Read tool early return at line 44, and the allow path at line 65) — in both cache and marketplace copies:
- `~/.claude/plugins/cache/cctools-plugins/safety-hooks/1.10.4/hooks/read_env_protection_hook.py`
- `~/.claude/plugins/marketplaces/cctools-plugins/plugins/safety-hooks/hooks/read_env_protection_hook.py`

## Verification

```bash
# Test voice stop_hook.py loads without TypeError
python3 -c "import importlib.util; spec = importlib.util.spec_from_file_location('stop', '$HOME/.claude/plugins/cache/cctools-plugins/voice/1.10.4/hooks/stop_hook.py'); mod = importlib.util.module_from_spec(spec)" 2>&1 && echo "OK"

# Test read hook returns correct format
echo '{"tool_name":"Read","tool_input":{"file_path":"test.txt"}}' | python3 ~/.claude/plugins/cache/cctools-plugins/safety-hooks/1.10.4/hooks/read_env_protection_hook.py
# Should output: {"decision": "approve"}
```

Then start a new Claude Code session and confirm no more hook error entries in the debug logs.
