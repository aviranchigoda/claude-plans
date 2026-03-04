# Claude Code Upgrade Plan: 2.1.3 → 2.1.37 + Opus 4.5 → 4.6

## PROBLEM IDENTIFIED

**Two claude binaries exist - wrong one is active:**

| Path | Version | Status |
|------|---------|--------|
| `/usr/local/bin/claude` | 2.1.3 | **ACTIVE (wrong)** |
| `~/.nvm/versions/node/v24.13.0/bin/claude` | 2.1.37 | Installed but not used |

The native installation at `/usr/local/bin/claude` takes precedence in PATH.

---

## FIX REQUIRED

### Option A: Update the Native Installation (Recommended)
```bash
# Update the native installation directly
sudo npm install -g @anthropic-ai/claude-code@2.1.37 --prefix /usr/local
```

### Option B: Remove Native, Use NPM Version
```bash
# Remove native installation
sudo rm /usr/local/bin/claude
sudo rm -rf /usr/local/lib/node_modules/@anthropic-ai/claude-code

# Ensure NVM bin is in PATH (add to ~/.zshrc if needed)
export PATH="$HOME/.nvm/versions/node/v24.13.0/bin:$PATH"
```

### Option C: Symlink Override
```bash
# Point native location to NPM version
sudo rm /usr/local/bin/claude
sudo ln -s ~/.nvm/versions/node/v24.13.0/bin/claude /usr/local/bin/claude
```

---

## Current State
| Component | Current | Target |
|-----------|---------|--------|
| Claude Code CLI | 2.1.3 | 2.1.37 |
| AI Model | Opus 4.5 (claude-opus-4-5-20251101) | Opus 4.6 |

---

## Your Configuration (Will Be Preserved)
- **8 Plugins**: ralph-loop, pinecone, context7, github, claude-md-management, serena, sentry, greptile
- **7 MCP Servers**: context7, pinecone, github, serena, greptile, firebase, supabase
- **12 Project Directories**: With usage metrics and settings
- **34 Permission Rules**: Custom bash command allowances
- **OAuth Account**: avi@anteirus.com (admin)

### Files Preserved
```
~/.claude.json              # Main config, MCP servers, projects
~/.claude/settings.json     # Plugin preferences
~/.claude/settings.local.json  # Permission overrides
~/.claude/plugins/          # Installed plugins
~/.claude/projects/         # Project-specific settings
```

---

## Execution Plan

### Step 1: Backup Already Done
Backups already created:
- `~/.claude.json.backup.20260209`
- `~/.claude.backup.20260209/`

### Step 2: Fix the Native Installation (THE ACTUAL FIX)
The previous npm install went to NVM path but native `/usr/local/bin/claude` still runs.

**Run this command:**
```bash
sudo npm install -g @anthropic-ai/claude-code@2.1.37 --prefix /usr/local
```

This updates the native installation that's actually being used.

### Step 3: Verify CLI Upgrade
```bash
claude --version
# Expected: 2.1.37 (Claude Code)
```

### Step 4: Enable Opus 4.6

After CLI upgrade to 2.1.37, enable Opus 4.6 using one of these methods:

**Option A: At startup**
```bash
claude --model claude-opus-4-6
```

**Option B: Mid-session command**
```
/model opus
```
or
```
/model claude-opus-4-6
```

**Option C: Use effort slider**
Run `/model` and use left/right arrow keys to adjust effort level (low/medium/high)

### Step 5: Verify Configuration Preserved
- [ ] Run `claude` and confirm plugins load
- [ ] Check MCP servers are connecting
- [ ] Verify permissions still work

---

## Rollback Plan (If Needed)
```bash
# Restore configuration
cp ~/.claude.json.backup.$(date +%Y%m%d) ~/.claude.json
cp -r ~/.claude.backup.$(date +%Y%m%d)/* ~/.claude/

# Reinstall old CLI version
npm install -g @anthropic-ai/claude-code@2.1.3
```

---

## Claude Opus 4.6 Features (Released Feb 5, 2026)
- **Agent Teams**: Multiple agents coordinating on tasks
- **1M Token Context**: Beta feature for Opus-class models
- **Improved Coding**: Better planning, longer agentic tasks, self-debugging
- **PowerPoint Integration**: Direct Claude panel in PowerPoint

---

## Sources
- [Anthropic Introduces Claude Opus 4.6](https://www.anthropic.com/news/claude-opus-4-6)
- [TechCrunch: Opus 4.6 with Agent Teams](https://techcrunch.com/2026/02/05/anthropic-releases-opus-4-6-with-new-agent-teams/)
- [GitHub: Claude Opus 4.6 in Copilot](https://github.blog/changelog/2026-02-05-claude-opus-4-6-is-now-generally-available-for-github-copilot/)
