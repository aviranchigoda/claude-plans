# Plan: Append Sections 21, 22 and Version History Row to PERMISSIONS-INFRASTRUCTURE.md

## Context

On 2026-02-12, 15 package manager allow rules were added to the permissions config after Claude Code prompted for `uv tool install` and it wasn't in the allow list. This revealed that all install-capable package managers (uv, uvx, pipx, full apt, full brew) were missing. The total allow count increased from 211 to 226, making the total rule count 280. This change needs to be documented, along with a comprehensive maintenance runbook for future rule changes.

## File to Modify

- `/Users/aviranchigoda/.claude/PERMISSIONS-INFRASTRUCTURE.md`

## Changes

### 1. Update Table of Contents (lines 35-36)
Add entries for Section 21 and Section 22 before the closing `---`.

### 2. Update Header Metadata (line 10)
Update total rule count from `265 (211 allow + 31 deny + 23 ask)` to `280 (226 allow + 31 deny + 23 ask)`.

### 3. Insert Section 21 after Section 20's closing `---` (after line 835) and before the Version History heading

**"Section 21: Package Manager Rules Added Post-Deployment"**

Content will cover:
- The 15 new rules: `Bash(uv *)`, `Bash(uvx *)`, `Bash(pipx *)`, `Bash(apt install *)`, `Bash(apt update *)`, `Bash(apt upgrade *)`, `Bash(apt remove *)`, `Bash(apt purge *)`, `Bash(apt autoremove *)`, `Bash(apt-get *)`, `Bash(brew install *)`, `Bash(brew update *)`, `Bash(brew upgrade *)`, `Bash(brew uninstall *)`, `Bash(brew tap *)`
- Each rule's purpose and rationale
- Note that original config had read-only apt rules (apt list, apt-cache) and read-only brew rules (brew list, brew info) — new rules expand to full package management
- Note that total allow count went 211 → 226, total rules 265 → 280
- Explain the trigger: `uv tool install` prompt revealed all install-capable package managers were missing

### 4. Insert Section 22 after Section 21

**"Section 22: Maintenance Runbook — Adding, Removing, or Modifying Permission Rules"**

Extremely detailed step-by-step runbook covering all 9 subsections specified by the user:
1. Adding a new allow/deny/ask rule (exact jq commands for each list)
2. Moving a rule between lists (ask → allow, allow → deny, etc.)
3. Removing a rule from any list
4. Exact deployment sequence (MacBook → linode-sydney → linode-southeast)
5. Running validation suite on all 3 machines
6. Running deep audit for project-level override conflicts
7. Updating PERMISSIONS-INFRASTRUCTURE.md after any change
8. Rollback procedure
9. Common mistakes to avoid

Will include exact SSH aliases, exact file paths per machine, and copy-pasteable commands.

### 5. Add Version History Row

New row: `| 2026-02-12 | Added 15 package manager allow rules (uv, uvx, pipx, full apt, full brew). Total rules: 280. | All |`

## Verification

- Read the modified file to confirm sections are properly placed between Section 20 and Version History
- Confirm TOC entries link correctly
- Confirm header metadata reflects new counts
- Confirm Version History table has the new row
- Confirm tone matches existing document (technical, no conversational language)
