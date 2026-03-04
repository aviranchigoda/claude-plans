# Plan: Explicitly Allow Implicit Git Commands

## Context
Several git commands (`git push`, `git clean`, `git reset`, `git init`, `git clone`, `git bisect`) are currently only allowed via the `Bash(*)` catch-all in `~/.claude/settings.json`. The user wants them explicitly listed in the allow list for clarity and resilience (in case the catch-all is ever removed).

## Changes

**File:** `~/.claude/settings.json`

Add these 6 rules to the `permissions.allow` array, after the existing git rules (after `Bash(git pull *)` on line 96):

```json
"Bash(git push *)",
"Bash(git clean *)",
"Bash(git reset *)",
"Bash(git init *)",
"Bash(git clone *)",
"Bash(git bisect *)"
```

**Note:** The deny rules for `git push --force *`, `git clean -f *`, `git clean -fd *`, and `git reset --hard *` still take absolute precedence — deny always wins regardless of allow rules.

## Verification
- Confirm the file is valid JSON after editing
- Confirm rule counts updated (allow list grows from 237 to 243)
- Confirm deny rules are unchanged
