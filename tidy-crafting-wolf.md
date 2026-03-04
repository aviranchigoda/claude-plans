# Claude Code Permission Audit — Comprehensive Reference

---

## STEP 1: Current Permissions Config

### File: `~/.claude/settings.json`

```json
{
  "permissions": {
    "defaultMode": "default"
  },
  "enabledPlugins": {
    "ralph-loop@claude-plugins-official": true,
    "pinecone@claude-plugins-official": true,
    "context7@claude-plugins-official": true,
    "github@claude-plugins-official": true,
    "claude-md-management@claude-plugins-official": true,
    "serena@claude-plugins-official": true,
    "sentry@claude-plugins-official": true,
    "greptile@claude-plugins-official": true
  },
  "model": "opus"
}
```

**Analysis:** Your `settings.json` has `defaultMode: "default"` but contains NO `allow` or `deny` arrays. All 115 permission rules live in `settings.local.json` instead. This means your allow rules are machine-local and won't transfer if you copy `settings.json` to other machines.

### File: `~/.claude/settings.local.json`

Contains **115 allow rules** accumulated over time (one-by-one approvals). Notable patterns:
- **Already allowed:** Write, Edit, most read-only bash, git (including push), npm, python3, cargo, make, node, WebSearch
- **Only 1 WebFetch domain:** `www.apple.com`
- **Only 3 MCP tools:** `mcp__github__get_file_contents`, `mcp__github__get_me`, `mcp__github__create_repository`
- **Includes some one-off junk rules** from interactive approvals (e.g., `Bash(while read gitdir)`, `Bash(do if git -C ...)`)
- **No deny array** — nothing is explicitly blocked

### File: `~/.claude.json`

All project `allowedTools` arrays are **empty** `[]`. No project-level permission overrides exist.

### File: `.claude/settings.json` / `.claude/settings.local.json` (current project)

**Do not exist** in the current working directory.

### Summary of Gaps

| Gap | Impact |
|-----|--------|
| No `deny` rules anywhere | Nothing is explicitly blocked — relies entirely on Claude's judgment |
| Allow rules in `settings.local.json` only | Won't transfer across machines |
| Only 3 MCP tools allowed | You have 8 MCP servers configured but only 3 GitHub tools pre-approved |
| Junk one-off rules | Clutters the config with non-reusable entries |
| No WebFetch beyond apple.com | Every other web fetch triggers a prompt |
| Missing common tools | No `rm`, `curl`, `wget`, `docker`, `ssh`, `npx`, `tsx`, `yarn`, `pnpm` |

---

## STEP 2: Full Permission Table

Sorted from **LOWEST risk (1)** to **HIGHEST risk (5)**.

### Risk 1 — Read-Only / Pure Information (No Side Effects)

| # | Tool / Permission Rule Syntax | Risk | Category | What It Does | Multi-Instance? | Your Status |
|---|-------------------------------|------|----------|-------------|-----------------|-------------|
| 1 | `Read` | 1 | File Read | Read any file contents | YES | Auto-allowed |
| 2 | `Glob` | 1 | File Search | Find files by glob pattern | YES | Auto-allowed |
| 3 | `Grep` | 1 | Content Search | Search file contents via regex | YES | Auto-allowed |
| 4 | `Bash(cat:*)` | 1 | Shell Read | Print file contents | YES | Allowed |
| 5 | `Bash(ls:*)` | 1 | Shell Read | List directory contents | YES | Allowed |
| 6 | `Bash(head:*)` | 1 | Shell Read | Print first N lines | YES | Allowed |
| 7 | `Bash(tail:*)` | 1 | Shell Read | Print last N lines | YES | Allowed |
| 8 | `Bash(wc:*)` | 1 | Shell Read | Count lines/words/bytes | YES | Allowed |
| 9 | `Bash(find:*)` | 1 | Shell Read | Find files recursively | YES | Allowed |
| 10 | `Bash(tree:*)` | 1 | Shell Read | Display directory tree | YES | Allowed |
| 11 | `Bash(file:*)` | 1 | Shell Read | Identify file type | YES | Allowed |
| 12 | `Bash(stat:*)` | 1 | Shell Read | File metadata/timestamps | YES | Allowed |
| 13 | `Bash(which:*)` | 1 | Shell Info | Locate command binary | YES | Allowed |
| 14 | `Bash(type:*)` | 1 | Shell Info | Describe command type | YES | Allowed |
| 15 | `Bash(pwd)` | 1 | Shell Info | Print working directory | YES | Allowed |
| 16 | `Bash(whoami)` | 1 | Shell Info | Print current user | YES | Allowed |
| 17 | `Bash(env)` | 1 | Shell Info | Print environment variables | YES | Allowed |
| 18 | `Bash(date:*)` | 1 | Shell Info | Print date/time | YES | Allowed |
| 19 | `Bash(df:*)` | 1 | Shell Info | Disk space info | YES | Allowed |
| 20 | `Bash(du:*)` | 1 | Shell Info | Directory size info | YES | Allowed |
| 21 | `Bash(diff:*)` | 1 | Shell Read | Compare files | YES | Allowed |
| 22 | `Bash(md5sum:*)` | 1 | Shell Read | Compute MD5 hash | YES | Allowed |
| 23 | `Bash(sha256sum:*)` | 1 | Shell Read | Compute SHA256 hash | YES | Allowed |
| 24 | `Bash(realpath:*)` | 1 | Shell Info | Resolve absolute path | YES | Allowed |
| 25 | `Bash(dirname:*)` | 1 | Shell Info | Extract directory from path | YES | Allowed |
| 26 | `Bash(basename:*)` | 1 | Shell Info | Extract filename from path | YES | Allowed |
| 27 | `Bash(echo:*)` | 1 | Shell Output | Print text to stdout | YES | Allowed |
| 28 | `Bash(printf:*)` | 1 | Shell Output | Formatted output | YES | NOT allowed |
| 29 | `Bash(uname:*)` | 1 | Shell Info | System info | YES | NOT allowed |
| 30 | `Bash(uptime:*)` | 1 | Shell Info | System uptime | YES | NOT allowed |
| 31 | `Bash(free:*)` | 1 | Shell Info | Memory usage (Linux) | YES | NOT allowed |
| 32 | `Bash(hostname:*)` | 1 | Shell Info | Machine hostname | YES | NOT allowed |
| 33 | `Bash(id:*)` | 1 | Shell Info | User/group IDs | YES | NOT allowed |
| 34 | `Bash(locate:*)` | 1 | Shell Read | Locate files by name | YES | Allowed |
| 35 | `Bash(cd:*)` | 1 | Shell Nav | Change directory | YES | Allowed |
| 36 | `Bash(pushd:*)` | 1 | Shell Nav | Push directory stack | YES | Allowed |
| 37 | `Bash(popd:*)` | 1 | Shell Nav | Pop directory stack | YES | Allowed |
| 38 | `Bash(history:*)` | 1 | Shell Info | Shell history | YES | Allowed |
| 39 | `Bash(alias:*)` | 1 | Shell Info | List/set aliases | YES | Allowed |
| 40 | `Bash(clear)` | 1 | Shell Misc | Clear terminal | YES | Allowed |
| 41 | `Bash(test:*)` | 1 | Shell Logic | Test file/string conditions | YES | Allowed |
| 42 | `Bash(git status)` | 1 | VCS Read | Show working tree status | YES | Allowed |
| 43 | `Bash(git log:*)` | 1 | VCS Read | Show commit history | YES | Allowed |
| 44 | `Bash(git diff:*)` | 1 | VCS Read | Show changes | YES | Allowed |
| 45 | `Bash(git show:*)` | 1 | VCS Read | Show commit/object | YES | Allowed |
| 46 | `Bash(git branch:*)` | 1 | VCS Read | List/manage branches | YES | Allowed |
| 47 | `Bash(git remote:*)` | 1 | VCS Read | Show remotes | YES | Allowed |
| 48 | `Bash(git --version)` | 1 | Version | Git version | YES | Allowed |
| 49 | `Bash(git tag:*)` | 1 | VCS Read | List tags | YES | NOT allowed |
| 50 | `Bash(git blame:*)` | 1 | VCS Read | Line-by-line attribution | YES | NOT allowed |
| 51 | `Bash(git rev-parse:*)` | 1 | VCS Read | Parse git references | YES | NOT allowed |
| 52 | `Bash(git ls-files:*)` | 1 | VCS Read | List tracked files | YES | NOT allowed |
| 53 | `Bash(npm list:*)` | 1 | Pkg Read | List installed packages | YES | Allowed |
| 54 | `Bash(npm show:*)` | 1 | Pkg Read | Show package info | YES | Allowed |
| 55 | `Bash(npm info:*)` | 1 | Pkg Read | Package metadata | YES | Allowed |
| 56 | `Bash(npm search:*)` | 1 | Pkg Read | Search npm registry | YES | Allowed |
| 57 | `Bash(npm --version:*)` | 1 | Version | npm version | YES | Allowed |
| 58 | `Bash(pip list:*)` | 1 | Pkg Read | List Python packages | YES | Allowed |
| 59 | `Bash(pip show:*)` | 1 | Pkg Read | Show Python package info | YES | Allowed |
| 60 | `Bash(apt list:*)` | 1 | Pkg Read | List apt packages | YES | Allowed |
| 61 | `Bash(jq:*)` | 1 | Data Transform | JSON processor | YES | Allowed |
| 62 | `WebSearch` | 1 | Web | Search the web | YES | Allowed |

### Risk 2 — Local File Mutations (Reversible, Project-Scoped)

| # | Tool / Permission Rule Syntax | Risk | Category | What It Does | Multi-Instance? | Your Status |
|---|-------------------------------|------|----------|-------------|-----------------|-------------|
| 63 | `Edit` | 2 | File Edit | Targeted string replacement in files | YES | Allowed |
| 64 | `Write` | 2 | File Write | Create or overwrite files | YES | Allowed |
| 65 | `MultiEdit` | 2 | File Edit | Multiple edits in one operation | YES | NOT allowed |
| 66 | `NotebookEdit` | 2 | Notebook | Edit Jupyter notebook cells | YES | NOT allowed |
| 67 | `Bash(mkdir:*)` | 2 | File Mgmt | Create directories | YES | Allowed |
| 68 | `Bash(touch:*)` | 2 | File Mgmt | Create empty files / update timestamps | YES | Allowed |
| 69 | `Bash(cp:*)` | 2 | File Mgmt | Copy files/directories | YES | Allowed |
| 70 | `Bash(mv:*)` | 2 | File Mgmt | Move/rename files | YES | Allowed |
| 71 | `Bash(ln:*)` | 2 | File Mgmt | Create symlinks | YES | Allowed |
| 72 | `Bash(chmod:*)` | 2 | Permissions | Change file permissions | YES | Allowed |
| 73 | `Bash(sort:*)` | 2 | Text Process | Sort lines | YES | Allowed |
| 74 | `Bash(uniq:*)` | 2 | Text Process | Deduplicate lines | YES | Allowed |
| 75 | `Bash(cut:*)` | 2 | Text Process | Cut columns from text | YES | Allowed |
| 76 | `Bash(tr:*)` | 2 | Text Process | Translate/delete characters | YES | Allowed |
| 77 | `Bash(sed:*)` | 2 | Text Process | Stream editor (can modify files with -i) | YES | Allowed |
| 78 | `Bash(awk:*)` | 2 | Text Process | Pattern scanning / processing | YES | Allowed |
| 79 | `Bash(tee:*)` | 2 | Text Process | Read stdin, write stdout + file | YES | Allowed |
| 80 | `Bash(xargs:*)` | 2 | Shell Util | Build commands from stdin | YES | Allowed |
| 81 | `Bash(tar:*)` | 2 | Archive | Create/extract tar archives | YES | Allowed |
| 82 | `Bash(zip:*)` | 2 | Archive | Create zip archives | YES | Allowed |
| 83 | `Bash(gzip:*)` | 2 | Archive | Compress files | YES | Allowed |
| 84 | `Bash(gunzip:*)` | 2 | Archive | Decompress files | YES | Allowed |
| 85 | `Bash(unzip:*)` | 2 | Archive | Extract zip archives | YES | Allowed |
| 86 | `Bash(git add:*)` | 2 | VCS Local | Stage files for commit | YES | Allowed |
| 87 | `Bash(git commit:*)` | 2 | VCS Local | Create local commit | YES | Allowed |
| 88 | `Bash(git stash:*)` | 2 | VCS Local | Stash/unstash changes | YES | Allowed |
| 89 | `Bash(git checkout:*)` | 2 | VCS Local | Switch branches/restore files | YES | Allowed |
| 90 | `Bash(git switch:*)` | 2 | VCS Local | Switch branches | YES | Allowed |
| 91 | `Bash(git restore:*)` | 2 | VCS Local | Restore working tree files | YES | Allowed |
| 92 | `Bash(git fetch:*)` | 2 | VCS Network | Download remote refs (read-only network) | YES | Allowed |
| 93 | `Bash(git init:*)` | 2 | VCS Local | Initialize git repo | YES | Allowed |
| 94 | `Bash(git worktree:*)` | 2 | VCS Local | Manage worktrees | YES | Allowed |
| 95 | `Bash(git merge:*)` | 2 | VCS Local | Merge branches locally | YES | NOT allowed |
| 96 | `Bash(git rebase:*)` | 2 | VCS Local | Rebase commits locally | YES | NOT allowed |
| 97 | `Bash(git cherry-pick:*)` | 2 | VCS Local | Apply specific commits | YES | NOT allowed |
| 98 | `Bash(export:*)` | 2 | Shell Env | Set environment variables | YES | Allowed |
| 99 | `Bash(source:*)` | 2 | Shell Env | Source shell scripts | CAUTION | Allowed |
| 100 | `WebFetch` | 2 | Web | Fetch any URL content | YES | NOT allowed (only apple.com) |
| 101 | `WebFetch(domain:docs.anthropic.com)` | 2 | Web | Fetch Anthropic docs | YES | NOT allowed |
| 102 | `WebFetch(domain:github.com)` | 2 | Web | Fetch GitHub pages | YES | NOT allowed |
| 103 | `WebFetch(domain:stackoverflow.com)` | 2 | Web | Fetch StackOverflow | YES | NOT allowed |

### Risk 3 — Build/Run/Install (Execute Code, Install Packages)

| # | Tool / Permission Rule Syntax | Risk | Category | What It Does | Multi-Instance? | Your Status |
|---|-------------------------------|------|----------|-------------|-----------------|-------------|
| 104 | `Bash(node:*)` | 3 | Runtime | Execute Node.js scripts | YES | Allowed |
| 105 | `Bash(npx:*)` | 3 | Runtime | Execute npm package binaries | YES | NOT allowed |
| 106 | `Bash(tsx:*)` | 3 | Runtime | Execute TypeScript directly | YES | NOT allowed |
| 107 | `Bash(python3:*)` | 3 | Runtime | Execute Python scripts | YES | Allowed |
| 108 | `Bash(python:*)` | 3 | Runtime | Execute Python scripts | YES | NOT allowed |
| 109 | `Bash(npm run:*)` | 3 | Build/Run | Run npm scripts | YES | Allowed |
| 110 | `Bash(npm test:*)` | 3 | Testing | Run npm test scripts | YES | Allowed |
| 111 | `Bash(npm install:*)` | 3 | Pkg Install | Install npm packages | YES | Allowed |
| 112 | `Bash(npm ci:*)` | 3 | Pkg Install | Clean install from lockfile | YES | NOT allowed |
| 113 | `Bash(yarn:*)` | 3 | Pkg Mgr | Yarn package manager | YES | NOT allowed |
| 114 | `Bash(pnpm:*)` | 3 | Pkg Mgr | pnpm package manager | YES | NOT allowed |
| 115 | `Bash(pip install:*)` | 3 | Pkg Install | Install Python packages | YES | NOT allowed |
| 116 | `Bash(pip:*)` | 3 | Pkg Mgr | General pip commands | YES | NOT allowed |
| 117 | `Bash(uv:*)` | 3 | Pkg Mgr | Python uv package manager | YES | NOT allowed |
| 118 | `Bash(cargo:*)` | 3 | Build/Run | Rust build/run/test | YES | Allowed |
| 119 | `Bash(rustc:*)` | 3 | Compiler | Rust compiler | YES | NOT allowed |
| 120 | `Bash(make:*)` | 3 | Build | Run Makefiles | YES | Allowed |
| 121 | `Bash(cmake:*)` | 3 | Build | CMake build config | YES | NOT allowed |
| 122 | `Bash(gcc:*)` | 3 | Compiler | C compiler | YES | NOT allowed |
| 123 | `Bash(g++:*)` | 3 | Compiler | C++ compiler | YES | NOT allowed |
| 124 | `Bash(clang:*)` | 3 | Compiler | Clang compiler | YES | NOT allowed |
| 125 | `Bash(javac:*)` | 3 | Compiler | Java compiler | YES | NOT allowed |
| 126 | `Bash(java:*)` | 3 | Runtime | Java runtime | YES | NOT allowed |
| 127 | `Bash(go:*)` | 3 | Build/Run | Go build/run/test | YES | NOT allowed |
| 128 | `Bash(pytest:*)` | 3 | Testing | Python test runner | YES | Allowed |
| 129 | `Bash(jest:*)` | 3 | Testing | JavaScript test runner | YES | Allowed |
| 130 | `Bash(vitest:*)` | 3 | Testing | Vite test runner | YES | NOT allowed |
| 131 | `Bash(mocha:*)` | 3 | Testing | Mocha test runner | YES | NOT allowed |
| 132 | `Bash(git push:*)` | 3 | VCS Remote | Push commits to remote | CAUTION | Allowed |
| 133 | `Bash(gh:*)` | 3 | GitHub CLI | GitHub CLI operations | YES | NOT allowed |
| 134 | `Bash(curl:*)` | 3 | Network | HTTP requests from CLI | CAUTION | NOT allowed |
| 135 | `Bash(wget:*)` | 3 | Network | Download files from web | CAUTION | NOT allowed |
| 136 | `Bash(open:*)` | 3 | OS | Open files/URLs (macOS) | YES | NOT allowed |
| 137 | `Bash(xdg-open:*)` | 3 | OS | Open files/URLs (Linux) | YES | NOT allowed |
| 138 | `Bash(tmux:*)` | 3 | Terminal | Terminal multiplexer | YES | Allowed |
| 139 | `Bash(screen:*)` | 3 | Terminal | Screen multiplexer | YES | NOT allowed |
| 140 | `Bash(code:*)` | 3 | Editor | Launch VS Code | YES | NOT allowed |
| 141 | `Bash(vim:*)` | 3 | Editor | Launch vim | NO | NOT allowed |
| 142 | `Bash(nano:*)` | 3 | Editor | Launch nano | NO | NOT allowed |
| 143 | `Bash(lsof:*)` | 3 | System | List open files | YES | NOT allowed |
| 144 | `Bash(ps:*)` | 3 | System | List processes | YES | NOT allowed |
| 145 | `Bash(top:*)` | 3 | System | System monitor (non-interactive) | NO | NOT allowed |
| 146 | `Bash(htop:*)` | 3 | System | System monitor | NO | NOT allowed |
| 147 | `Task` | 3 | Agent | Spawn sub-agents | YES | Auto-allowed |
| 148 | `Skill` | 3 | Agent | Execute skills | YES | Auto-allowed |
| 149 | `Bash(claude:*)` | 3 | Meta | Run Claude Code CLI | CAUTION | Allowed |
| 150 | `Bash(codex:*)` | 3 | Meta | Run Codex CLI | CAUTION | Allowed |
| 151 | MCP Read Tools (see below) | 3 | MCP | Read-only MCP operations | YES | Mostly NOT allowed |
| 152 | MCP Write Tools (see below) | 3 | MCP | Write MCP operations | CAUTION | Mostly NOT allowed |

### Risk 4 — Destructive / Remote / External-Facing

| # | Tool / Permission Rule Syntax | Risk | Category | What It Does | Multi-Instance? | Your Status |
|---|-------------------------------|------|----------|-------------|-----------------|-------------|
| 153 | `Bash(rm:*)` | 4 | Destructive | Delete files | NO | NOT allowed |
| 154 | `Bash(git push --force:*)` | 4 | VCS Destructive | Force push (rewrites remote history) | NO | NOT allowed |
| 155 | `Bash(git reset:*)` | 4 | VCS Destructive | Reset commits (can lose work) | NO | NOT allowed |
| 156 | `Bash(git clean:*)` | 4 | VCS Destructive | Remove untracked files | NO | NOT allowed |
| 157 | `Bash(chown:*)` | 4 | Permissions | Change file ownership | NO | NOT allowed |
| 158 | `Bash(ssh:*)` | 4 | Remote | SSH into remote machines | NO | NOT allowed |
| 159 | `Bash(scp:*)` | 4 | Remote | Copy files over SSH | NO | NOT allowed |
| 160 | `Bash(rsync:*)` | 4 | Remote | Sync files remotely | NO | NOT allowed |
| 161 | `Bash(docker:*)` | 4 | Container | Docker operations | CAUTION | NOT allowed |
| 162 | `Bash(docker-compose:*)` | 4 | Container | Docker Compose operations | CAUTION | NOT allowed |
| 163 | `Bash(docker compose:*)` | 4 | Container | Docker Compose v2 | CAUTION | NOT allowed |
| 164 | `Bash(kubectl:*)` | 4 | Container | Kubernetes operations | NO | NOT allowed |
| 165 | `Bash(kill:*)` | 4 | Process | Kill processes by PID | CAUTION | NOT allowed |
| 166 | `Bash(pkill:*)` | 4 | Process | Kill processes by name | CAUTION | NOT allowed |
| 167 | `Bash(killall:*)` | 4 | Process | Kill all by name | NO | NOT allowed |
| 168 | `Bash(systemctl:*)` | 4 | System | Manage systemd services | NO | NOT allowed |
| 169 | `Bash(service:*)` | 4 | System | Manage system services | NO | NOT allowed |
| 170 | `Bash(launchctl:*)` | 4 | System | macOS service management | NO | NOT allowed |
| 171 | `Bash(sudo apt-get install:*)` | 4 | Pkg Install | Install system packages as root | CAUTION | Allowed |
| 172 | `Bash(brew:*)` | 4 | Pkg Install | Homebrew (macOS) | CAUTION | NOT allowed |
| 173 | `Bash(crontab:*)` | 4 | Scheduled | Edit cron jobs | NO | NOT allowed |
| 174 | `Bash(at:*)` | 4 | Scheduled | Schedule one-time task | NO | NOT allowed |

### Risk 5 — Maximum Danger (Data Loss / Privilege Escalation / System Damage)

| # | Tool / Permission Rule Syntax | Risk | Category | What It Does | Multi-Instance? | Your Status |
|---|-------------------------------|------|----------|-------------|-----------------|-------------|
| 175 | `Bash(rm -rf:*)` | 5 | Destructive | Recursive force delete | NEVER | NOT allowed |
| 176 | `Bash(sudo:*)` | 5 | Privilege | Run ANY command as root | NEVER | NOT allowed |
| 177 | `Bash(su:*)` | 5 | Privilege | Switch to another user | NEVER | NOT allowed |
| 178 | `Bash(dd:*)` | 5 | Destructive | Low-level disk write | NEVER | NOT allowed |
| 179 | `Bash(mkfs:*)` | 5 | Destructive | Format filesystem | NEVER | NOT allowed |
| 180 | `Bash(fdisk:*)` | 5 | Destructive | Partition disk | NEVER | NOT allowed |
| 181 | `Bash(shutdown:*)` | 5 | System | Shut down machine | NEVER | NOT allowed |
| 182 | `Bash(reboot:*)` | 5 | System | Reboot machine | NEVER | NOT allowed |
| 183 | `Bash(init:*)` | 5 | System | Change runlevel | NEVER | NOT allowed |
| 184 | `Bash(iptables:*)` | 5 | Network | Modify firewall rules | NEVER | NOT allowed |
| 185 | `Bash(ufw:*)` | 5 | Network | Modify firewall (UFW) | NEVER | NOT allowed |
| 186 | `Bash(nft:*)` | 5 | Network | Modify nftables rules | NEVER | NOT allowed |
| 187 | `Bash(passwd:*)` | 5 | Security | Change passwords | NEVER | NOT allowed |
| 188 | `Bash(useradd:*)` | 5 | Security | Create users | NEVER | NOT allowed |
| 189 | `Bash(userdel:*)` | 5 | Security | Delete users | NEVER | NOT allowed |
| 190 | `Bash(visudo:*)` | 5 | Security | Edit sudoers file | NEVER | NOT allowed |

### MCP Tool Permissions (Your 8 Configured Servers)

#### GitHub MCP (`mcp__github__*`)

| # | Permission Rule | Risk | What It Does | Your Status |
|---|----------------|------|-------------|-------------|
| M1 | `mcp__github__get_file_contents` | 1 | Read file from GitHub repo | Allowed |
| M2 | `mcp__github__get_me` | 1 | Get authenticated user info | Allowed |
| M3 | `mcp__github__get_commit` | 1 | Read a commit | NOT allowed |
| M4 | `mcp__github__list_commits` | 1 | List commits | NOT allowed |
| M5 | `mcp__github__list_branches` | 1 | List branches | NOT allowed |
| M6 | `mcp__github__list_issues` | 1 | List issues | NOT allowed |
| M7 | `mcp__github__list_pull_requests` | 1 | List PRs | NOT allowed |
| M8 | `mcp__github__search_code` | 1 | Search code on GitHub | NOT allowed |
| M9 | `mcp__github__search_issues` | 1 | Search issues | NOT allowed |
| M10 | `mcp__github__search_repositories` | 1 | Search repos | NOT allowed |
| M11 | `mcp__github__search_users` | 1 | Search users | NOT allowed |
| M12 | `mcp__github__get_label` | 1 | Get label info | NOT allowed |
| M13 | `mcp__github__get_latest_release` | 1 | Get latest release | NOT allowed |
| M14 | `mcp__github__list_releases` | 1 | List releases | NOT allowed |
| M15 | `mcp__github__list_tags` | 1 | List tags | NOT allowed |
| M16 | `mcp__github__get_tag` | 1 | Get tag info | NOT allowed |
| M17 | `mcp__github__get_teams` | 1 | Get teams | NOT allowed |
| M18 | `mcp__github__get_team_members` | 1 | Get team members | NOT allowed |
| M19 | `mcp__github__issue_read` | 1 | Read issue details | NOT allowed |
| M20 | `mcp__github__pull_request_read` | 1 | Read PR details | NOT allowed |
| M21 | `mcp__github__list_issue_types` | 1 | List issue types | NOT allowed |
| M22 | `mcp__github__get_release_by_tag` | 1 | Get release by tag | NOT allowed |
| M23 | `mcp__github__create_repository` | 3 | Create new repo | Allowed |
| M24 | `mcp__github__create_branch` | 2 | Create branch | NOT allowed |
| M25 | `mcp__github__create_or_update_file` | 3 | Create/update file on GitHub | NOT allowed |
| M26 | `mcp__github__create_pull_request` | 3 | Create PR | NOT allowed |
| M27 | `mcp__github__update_pull_request` | 3 | Update PR | NOT allowed |
| M28 | `mcp__github__merge_pull_request` | 3 | Merge PR | NOT allowed |
| M29 | `mcp__github__add_issue_comment` | 3 | Comment on issue | NOT allowed |
| M30 | `mcp__github__issue_write` | 3 | Create/update issues | NOT allowed |
| M31 | `mcp__github__push_files` | 3 | Push files to GitHub | NOT allowed |
| M32 | `mcp__github__fork_repository` | 3 | Fork a repo | NOT allowed |
| M33 | `mcp__github__delete_file` | 4 | Delete file on GitHub | NOT allowed |
| M34 | `mcp__github__pull_request_review_write` | 3 | Write PR review | NOT allowed |
| M35 | `mcp__github__add_comment_to_pending_review` | 3 | Add PR review comment | NOT allowed |

#### Greptile MCP (`mcp__greptile__*`)

| # | Permission Rule | Risk | What It Does | Your Status |
|---|----------------|------|-------------|-------------|
| M36 | `mcp__greptile__search_custom_context` | 1 | Search custom context | NOT allowed |
| M37 | `mcp__greptile__list_custom_context` | 1 | List custom context | NOT allowed |
| M38 | `mcp__greptile__get_custom_context` | 1 | Get custom context | NOT allowed |
| M39 | `mcp__greptile__list_pull_requests` | 1 | List PRs | NOT allowed |
| M40 | `mcp__greptile__list_merge_requests` | 1 | List MRs | NOT allowed |
| M41 | `mcp__greptile__get_merge_request` | 1 | Get MR details | NOT allowed |
| M42 | `mcp__greptile__list_merge_request_comments` | 1 | List MR comments | NOT allowed |
| M43 | `mcp__greptile__list_code_reviews` | 1 | List code reviews | NOT allowed |
| M44 | `mcp__greptile__get_code_review` | 1 | Get code review | NOT allowed |
| M45 | `mcp__greptile__search_greptile_comments` | 1 | Search comments | NOT allowed |
| M46 | `mcp__greptile__trigger_code_review` | 3 | Trigger new review | NOT allowed |
| M47 | `mcp__greptile__create_custom_context` | 2 | Create custom context | NOT allowed |

#### Pinecone MCP (`mcp__pinecone__*`)

| # | Permission Rule | Risk | What It Does | Your Status |
|---|----------------|------|-------------|-------------|
| M48 | `mcp__pinecone__search-docs` | 1 | Search Pinecone docs | NOT allowed |
| M49 | `mcp__pinecone__list-indexes` | 1 | List indexes | NOT allowed |
| M50 | `mcp__pinecone__describe-index` | 1 | Describe index | NOT allowed |
| M51 | `mcp__pinecone__describe-index-stats` | 1 | Index statistics | NOT allowed |
| M52 | `mcp__pinecone__search-records` | 1 | Search records | NOT allowed |
| M53 | `mcp__pinecone__rerank-documents` | 2 | Rerank results | NOT allowed |
| M54 | `mcp__pinecone__cascading-search` | 2 | Cascading search | NOT allowed |
| M55 | `mcp__pinecone__upsert-records` | 3 | Insert/update records | NOT allowed |
| M56 | `mcp__pinecone__create-index-for-model` | 3 | Create new index | NOT allowed |

#### Context7 MCP (`mcp__context7__*`)

| # | Permission Rule | Risk | What It Does | Your Status |
|---|----------------|------|-------------|-------------|
| M57 | `mcp__context7__resolve-library-id` | 1 | Resolve library ID | NOT allowed |
| M58 | `mcp__context7__query-docs` | 1 | Query library docs | NOT allowed |

#### Serena MCP (`mcp__serena__*`)

| # | Permission Rule | Risk | What It Does | Your Status |
|---|----------------|------|-------------|-------------|
| M59 | `mcp__serena__read_file` | 1 | Read file via Serena | NOT allowed |
| M60 | `mcp__serena__list_dir` | 1 | List directory | NOT allowed |
| M61 | `mcp__serena__find_file` | 1 | Find file | NOT allowed |
| M62 | `mcp__serena__search_for_pattern` | 1 | Search patterns | NOT allowed |
| M63 | `mcp__serena__get_symbols_overview` | 1 | Get code symbols | NOT allowed |
| M64 | `mcp__serena__find_symbol` | 1 | Find symbol | NOT allowed |
| M65 | `mcp__serena__find_referencing_symbols` | 1 | Find references | NOT allowed |
| M66 | `mcp__serena__read_memory` | 1 | Read Serena memory | NOT allowed |
| M67 | `mcp__serena__list_memories` | 1 | List memories | NOT allowed |
| M68 | `mcp__serena__get_current_config` | 1 | Get config | NOT allowed |
| M69 | `mcp__serena__check_onboarding_performed` | 1 | Check onboarding | NOT allowed |
| M70 | `mcp__serena__think_about_collected_information` | 1 | Think/analyze | NOT allowed |
| M71 | `mcp__serena__think_about_task_adherence` | 1 | Think/analyze | NOT allowed |
| M72 | `mcp__serena__think_about_whether_you_are_done` | 1 | Think/analyze | NOT allowed |
| M73 | `mcp__serena__create_text_file` | 2 | Create file | NOT allowed |
| M74 | `mcp__serena__replace_content` | 2 | Replace content | NOT allowed |
| M75 | `mcp__serena__replace_symbol_body` | 2 | Replace symbol | NOT allowed |
| M76 | `mcp__serena__insert_after_symbol` | 2 | Insert code | NOT allowed |
| M77 | `mcp__serena__insert_before_symbol` | 2 | Insert code | NOT allowed |
| M78 | `mcp__serena__rename_symbol` | 2 | Rename symbol | NOT allowed |
| M79 | `mcp__serena__write_memory` | 2 | Write memory | NOT allowed |
| M80 | `mcp__serena__delete_memory` | 3 | Delete memory | NOT allowed |
| M81 | `mcp__serena__edit_memory` | 2 | Edit memory | NOT allowed |
| M82 | `mcp__serena__execute_shell_command` | 4 | Execute shell cmd | NOT allowed |
| M83 | `mcp__serena__activate_project` | 2 | Activate project | NOT allowed |
| M84 | `mcp__serena__switch_modes` | 2 | Switch modes | NOT allowed |
| M85 | `mcp__serena__onboarding` | 2 | Run onboarding | NOT allowed |
| M86 | `mcp__serena__prepare_for_new_conversation` | 1 | Prep new convo | NOT allowed |
| M87 | `mcp__serena__initial_instructions` | 1 | Get instructions | NOT allowed |
| M88 | `mcp__serena__open_dashboard` | 2 | Open dashboard | NOT allowed |

#### Supabase MCP (`mcp__supabase__*`)

| # | Permission Rule | Risk | What It Does | Your Status |
|---|----------------|------|-------------|-------------|
| M89 | `mcp__supabase__search_docs` | 1 | Search docs | NOT allowed |
| M90 | `mcp__supabase__list_organizations` | 1 | List orgs | NOT allowed |
| M91 | `mcp__supabase__get_organization` | 1 | Get org info | NOT allowed |
| M92 | `mcp__supabase__list_projects` | 1 | List projects | NOT allowed |
| M93 | `mcp__supabase__get_project` | 1 | Get project info | NOT allowed |
| M94 | `mcp__supabase__list_tables` | 1 | List tables | NOT allowed |
| M95 | `mcp__supabase__list_extensions` | 1 | List extensions | NOT allowed |
| M96 | `mcp__supabase__list_migrations` | 1 | List migrations | NOT allowed |
| M97 | `mcp__supabase__get_logs` | 1 | Get logs | NOT allowed |
| M98 | `mcp__supabase__get_advisors` | 1 | Get advisors | NOT allowed |
| M99 | `mcp__supabase__get_project_url` | 1 | Get project URL | NOT allowed |
| M100 | `mcp__supabase__get_publishable_keys` | 1 | Get pub keys | NOT allowed |
| M101 | `mcp__supabase__generate_typescript_types` | 1 | Generate types | NOT allowed |
| M102 | `mcp__supabase__list_edge_functions` | 1 | List edge funcs | NOT allowed |
| M103 | `mcp__supabase__get_edge_function` | 1 | Get edge func | NOT allowed |
| M104 | `mcp__supabase__list_branches` | 1 | List branches | NOT allowed |
| M105 | `mcp__supabase__get_cost` | 1 | Get cost info | NOT allowed |
| M106 | `mcp__supabase__execute_sql` | 3 | Execute SQL | NOT allowed |
| M107 | `mcp__supabase__apply_migration` | 3 | Apply migration | NOT allowed |
| M108 | `mcp__supabase__deploy_edge_function` | 3 | Deploy edge func | NOT allowed |
| M109 | `mcp__supabase__create_project` | 3 | Create project | NOT allowed |
| M110 | `mcp__supabase__create_branch` | 2 | Create branch | NOT allowed |
| M111 | `mcp__supabase__confirm_cost` | 3 | Confirm cost | NOT allowed |
| M112 | `mcp__supabase__pause_project` | 4 | Pause project | NOT allowed |
| M113 | `mcp__supabase__restore_project` | 3 | Restore project | NOT allowed |
| M114 | `mcp__supabase__delete_branch` | 4 | Delete branch | NOT allowed |
| M115 | `mcp__supabase__merge_branch` | 3 | Merge branch | NOT allowed |
| M116 | `mcp__supabase__reset_branch` | 4 | Reset branch | NOT allowed |
| M117 | `mcp__supabase__rebase_branch` | 3 | Rebase branch | NOT allowed |

---

## STEP 3: Three-Tier Settings Configs

---

### TIER 1 — "Productive Developer" (Risk 1-2 Only)

Safe for any machine. Eliminates prompts for read-only operations, file edits, and local git work.

**File: `~/.claude/settings.json`**

```json
{
  "permissions": {
    "defaultMode": "default",
    "allow": [
      "Read",
      "Edit",
      "Write",
      "MultiEdit",
      "NotebookEdit",
      "Glob",
      "Grep",
      "WebSearch",
      "WebFetch",
      "Task",
      "Skill",

      "Bash(cat:*)",
      "Bash(ls:*)",
      "Bash(head:*)",
      "Bash(tail:*)",
      "Bash(wc:*)",
      "Bash(find:*)",
      "Bash(tree:*)",
      "Bash(file:*)",
      "Bash(stat:*)",
      "Bash(which:*)",
      "Bash(type:*)",
      "Bash(pwd)",
      "Bash(whoami)",
      "Bash(env)",
      "Bash(date:*)",
      "Bash(df:*)",
      "Bash(du:*)",
      "Bash(diff:*)",
      "Bash(md5sum:*)",
      "Bash(sha256sum:*)",
      "Bash(realpath:*)",
      "Bash(dirname:*)",
      "Bash(basename:*)",
      "Bash(echo:*)",
      "Bash(printf:*)",
      "Bash(uname:*)",
      "Bash(uptime:*)",
      "Bash(free:*)",
      "Bash(hostname:*)",
      "Bash(id:*)",
      "Bash(locate:*)",
      "Bash(cd:*)",
      "Bash(pushd:*)",
      "Bash(popd:*)",
      "Bash(history:*)",
      "Bash(alias:*)",
      "Bash(clear)",
      "Bash(test:*)",
      "Bash(true)",
      "Bash(false)",
      "Bash(jq:*)",
      "Bash(yq:*)",
      "Bash(grep:*)",
      "Bash(rg:*)",
      "Bash(ag:*)",

      "Bash(mkdir:*)",
      "Bash(touch:*)",
      "Bash(cp:*)",
      "Bash(mv:*)",
      "Bash(ln:*)",
      "Bash(chmod:*)",
      "Bash(sort:*)",
      "Bash(uniq:*)",
      "Bash(cut:*)",
      "Bash(tr:*)",
      "Bash(sed:*)",
      "Bash(awk:*)",
      "Bash(tee:*)",
      "Bash(xargs:*)",
      "Bash(tar:*)",
      "Bash(zip:*)",
      "Bash(gzip:*)",
      "Bash(gunzip:*)",
      "Bash(unzip:*)",
      "Bash(export:*)",
      "Bash(source:*)",

      "Bash(git status)",
      "Bash(git status:*)",
      "Bash(git log:*)",
      "Bash(git diff:*)",
      "Bash(git show:*)",
      "Bash(git branch:*)",
      "Bash(git remote:*)",
      "Bash(git tag:*)",
      "Bash(git blame:*)",
      "Bash(git rev-parse:*)",
      "Bash(git ls-files:*)",
      "Bash(git --version)",
      "Bash(git add:*)",
      "Bash(git commit:*)",
      "Bash(git stash:*)",
      "Bash(git checkout:*)",
      "Bash(git switch:*)",
      "Bash(git restore:*)",
      "Bash(git fetch:*)",
      "Bash(git init:*)",
      "Bash(git worktree:*)",
      "Bash(git merge:*)",
      "Bash(git rebase:*)",
      "Bash(git cherry-pick:*)",

      "Bash(npm list:*)",
      "Bash(npm show:*)",
      "Bash(npm info:*)",
      "Bash(npm search:*)",
      "Bash(npm --version:*)",
      "Bash(pip list:*)",
      "Bash(pip show:*)",
      "Bash(apt list:*)",

      "mcp__github__get_file_contents",
      "mcp__github__get_me",
      "mcp__github__get_commit",
      "mcp__github__list_commits",
      "mcp__github__list_branches",
      "mcp__github__list_issues",
      "mcp__github__list_pull_requests",
      "mcp__github__search_code",
      "mcp__github__search_issues",
      "mcp__github__search_repositories",
      "mcp__github__search_users",
      "mcp__github__search_pull_requests",
      "mcp__github__get_label",
      "mcp__github__get_latest_release",
      "mcp__github__list_releases",
      "mcp__github__list_tags",
      "mcp__github__get_tag",
      "mcp__github__get_teams",
      "mcp__github__get_team_members",
      "mcp__github__issue_read",
      "mcp__github__pull_request_read",
      "mcp__github__list_issue_types",
      "mcp__github__get_release_by_tag",
      "mcp__github__create_branch",

      "mcp__greptile__search_custom_context",
      "mcp__greptile__list_custom_context",
      "mcp__greptile__get_custom_context",
      "mcp__greptile__list_pull_requests",
      "mcp__greptile__list_merge_requests",
      "mcp__greptile__get_merge_request",
      "mcp__greptile__list_merge_request_comments",
      "mcp__greptile__list_code_reviews",
      "mcp__greptile__get_code_review",
      "mcp__greptile__search_greptile_comments",
      "mcp__greptile__create_custom_context",

      "mcp__pinecone__search-docs",
      "mcp__pinecone__list-indexes",
      "mcp__pinecone__describe-index",
      "mcp__pinecone__describe-index-stats",
      "mcp__pinecone__search-records",
      "mcp__pinecone__rerank-documents",
      "mcp__pinecone__cascading-search",

      "mcp__context7__resolve-library-id",
      "mcp__context7__query-docs",

      "mcp__serena__read_file",
      "mcp__serena__list_dir",
      "mcp__serena__find_file",
      "mcp__serena__search_for_pattern",
      "mcp__serena__get_symbols_overview",
      "mcp__serena__find_symbol",
      "mcp__serena__find_referencing_symbols",
      "mcp__serena__read_memory",
      "mcp__serena__list_memories",
      "mcp__serena__get_current_config",
      "mcp__serena__check_onboarding_performed",
      "mcp__serena__think_about_collected_information",
      "mcp__serena__think_about_task_adherence",
      "mcp__serena__think_about_whether_you_are_done",
      "mcp__serena__prepare_for_new_conversation",
      "mcp__serena__initial_instructions",
      "mcp__serena__create_text_file",
      "mcp__serena__replace_content",
      "mcp__serena__replace_symbol_body",
      "mcp__serena__insert_after_symbol",
      "mcp__serena__insert_before_symbol",
      "mcp__serena__rename_symbol",
      "mcp__serena__write_memory",
      "mcp__serena__edit_memory",
      "mcp__serena__activate_project",
      "mcp__serena__switch_modes",
      "mcp__serena__onboarding",
      "mcp__serena__open_dashboard",

      "mcp__supabase__search_docs",
      "mcp__supabase__list_organizations",
      "mcp__supabase__get_organization",
      "mcp__supabase__list_projects",
      "mcp__supabase__get_project",
      "mcp__supabase__list_tables",
      "mcp__supabase__list_extensions",
      "mcp__supabase__list_migrations",
      "mcp__supabase__get_logs",
      "mcp__supabase__get_advisors",
      "mcp__supabase__get_project_url",
      "mcp__supabase__get_publishable_keys",
      "mcp__supabase__generate_typescript_types",
      "mcp__supabase__list_edge_functions",
      "mcp__supabase__get_edge_function",
      "mcp__supabase__list_branches",
      "mcp__supabase__get_cost",
      "mcp__supabase__create_branch"
    ],
    "deny": [
      "Bash(rm -rf:*)",
      "Bash(sudo:*)",
      "Bash(su:*)",
      "Bash(dd:*)",
      "Bash(mkfs:*)",
      "Bash(fdisk:*)",
      "Bash(shutdown:*)",
      "Bash(reboot:*)",
      "Bash(init:*)",
      "Bash(iptables:*)",
      "Bash(ufw:*)",
      "Bash(passwd:*)",
      "Bash(useradd:*)",
      "Bash(userdel:*)",
      "Bash(visudo:*)",
      "Bash(git push --force:*)",
      "Bash(git push --force-with-lease:*)",
      "mcp__serena__execute_shell_command"
    ]
  },
  "model": "opus"
}
```

---

### TIER 2 — "Autonomous Agent" (Risk 1-3) — RECOMMENDED FOR YOUR MULTI-INSTANCE SETUP

Allows builds, test runs, package installs, code execution, git push, and MCP write operations. Blocks destructive, remote, and privilege-escalation commands.

**File: `~/.claude/settings.json`**

```json
{
  "permissions": {
    "defaultMode": "acceptEdits",
    "allow": [
      "Read",
      "Edit",
      "Write",
      "MultiEdit",
      "NotebookEdit",
      "Glob",
      "Grep",
      "WebSearch",
      "WebFetch",
      "Task",
      "Skill",

      "Bash(cat:*)",
      "Bash(ls:*)",
      "Bash(head:*)",
      "Bash(tail:*)",
      "Bash(wc:*)",
      "Bash(find:*)",
      "Bash(tree:*)",
      "Bash(file:*)",
      "Bash(stat:*)",
      "Bash(which:*)",
      "Bash(type:*)",
      "Bash(pwd)",
      "Bash(whoami)",
      "Bash(env)",
      "Bash(date:*)",
      "Bash(df:*)",
      "Bash(du:*)",
      "Bash(diff:*)",
      "Bash(md5sum:*)",
      "Bash(sha256sum:*)",
      "Bash(realpath:*)",
      "Bash(dirname:*)",
      "Bash(basename:*)",
      "Bash(echo:*)",
      "Bash(printf:*)",
      "Bash(uname:*)",
      "Bash(uptime:*)",
      "Bash(free:*)",
      "Bash(hostname:*)",
      "Bash(id:*)",
      "Bash(locate:*)",
      "Bash(cd:*)",
      "Bash(pushd:*)",
      "Bash(popd:*)",
      "Bash(history:*)",
      "Bash(alias:*)",
      "Bash(clear)",
      "Bash(test:*)",
      "Bash(true)",
      "Bash(false)",
      "Bash(jq:*)",
      "Bash(yq:*)",
      "Bash(grep:*)",
      "Bash(rg:*)",
      "Bash(ag:*)",

      "Bash(mkdir:*)",
      "Bash(touch:*)",
      "Bash(cp:*)",
      "Bash(mv:*)",
      "Bash(ln:*)",
      "Bash(chmod:*)",
      "Bash(sort:*)",
      "Bash(uniq:*)",
      "Bash(cut:*)",
      "Bash(tr:*)",
      "Bash(sed:*)",
      "Bash(awk:*)",
      "Bash(tee:*)",
      "Bash(xargs:*)",
      "Bash(tar:*)",
      "Bash(zip:*)",
      "Bash(gzip:*)",
      "Bash(gunzip:*)",
      "Bash(unzip:*)",
      "Bash(export:*)",
      "Bash(source:*)",

      "Bash(git status)",
      "Bash(git status:*)",
      "Bash(git log:*)",
      "Bash(git diff:*)",
      "Bash(git show:*)",
      "Bash(git branch:*)",
      "Bash(git remote:*)",
      "Bash(git tag:*)",
      "Bash(git blame:*)",
      "Bash(git rev-parse:*)",
      "Bash(git ls-files:*)",
      "Bash(git --version)",
      "Bash(git add:*)",
      "Bash(git commit:*)",
      "Bash(git stash:*)",
      "Bash(git checkout:*)",
      "Bash(git switch:*)",
      "Bash(git restore:*)",
      "Bash(git fetch:*)",
      "Bash(git pull:*)",
      "Bash(git push:*)",
      "Bash(git init:*)",
      "Bash(git worktree:*)",
      "Bash(git merge:*)",
      "Bash(git rebase:*)",
      "Bash(git cherry-pick:*)",
      "Bash(git clone:*)",
      "Bash(git submodule:*)",
      "Bash(git config:*)",

      "Bash(node:*)",
      "Bash(npx:*)",
      "Bash(tsx:*)",
      "Bash(python3:*)",
      "Bash(python:*)",
      "Bash(npm run:*)",
      "Bash(npm test:*)",
      "Bash(npm install:*)",
      "Bash(npm ci:*)",
      "Bash(npm list:*)",
      "Bash(npm show:*)",
      "Bash(npm info:*)",
      "Bash(npm search:*)",
      "Bash(npm --version:*)",
      "Bash(npm init:*)",
      "Bash(npm exec:*)",
      "Bash(npm pack:*)",
      "Bash(npm outdated:*)",
      "Bash(npm audit:*)",
      "Bash(npm update:*)",
      "Bash(npm uninstall:*)",
      "Bash(npm link:*)",
      "Bash(yarn:*)",
      "Bash(pnpm:*)",
      "Bash(pip install:*)",
      "Bash(pip:*)",
      "Bash(pip3:*)",
      "Bash(uv:*)",
      "Bash(pipx:*)",
      "Bash(cargo:*)",
      "Bash(rustc:*)",
      "Bash(rustup:*)",
      "Bash(make:*)",
      "Bash(cmake:*)",
      "Bash(gcc:*)",
      "Bash(g++:*)",
      "Bash(clang:*)",
      "Bash(clang++:*)",
      "Bash(javac:*)",
      "Bash(java:*)",
      "Bash(go:*)",
      "Bash(dotnet:*)",
      "Bash(swift:*)",
      "Bash(swiftc:*)",
      "Bash(pytest:*)",
      "Bash(jest:*)",
      "Bash(vitest:*)",
      "Bash(mocha:*)",
      "Bash(playwright:*)",
      "Bash(cypress:*)",

      "Bash(gh:*)",
      "Bash(curl:*)",
      "Bash(wget:*)",
      "Bash(open:*)",
      "Bash(xdg-open:*)",
      "Bash(tmux:*)",
      "Bash(screen:*)",
      "Bash(code:*)",
      "Bash(lsof:*)",
      "Bash(ps:*)",
      "Bash(netstat:*)",
      "Bash(ss:*)",
      "Bash(nslookup:*)",
      "Bash(dig:*)",
      "Bash(ping:*)",
      "Bash(traceroute:*)",
      "Bash(claude:*)",
      "Bash(codex:*)",
      "Bash(apt list:*)",
      "Bash(dpkg:*)",
      "Bash(brew list:*)",
      "Bash(brew info:*)",
      "Bash(brew search:*)",

      "mcp__github__get_file_contents",
      "mcp__github__get_me",
      "mcp__github__get_commit",
      "mcp__github__list_commits",
      "mcp__github__list_branches",
      "mcp__github__list_issues",
      "mcp__github__list_pull_requests",
      "mcp__github__search_code",
      "mcp__github__search_issues",
      "mcp__github__search_repositories",
      "mcp__github__search_users",
      "mcp__github__search_pull_requests",
      "mcp__github__get_label",
      "mcp__github__get_latest_release",
      "mcp__github__list_releases",
      "mcp__github__list_tags",
      "mcp__github__get_tag",
      "mcp__github__get_teams",
      "mcp__github__get_team_members",
      "mcp__github__issue_read",
      "mcp__github__pull_request_read",
      "mcp__github__list_issue_types",
      "mcp__github__get_release_by_tag",
      "mcp__github__create_branch",
      "mcp__github__create_repository",
      "mcp__github__create_or_update_file",
      "mcp__github__create_pull_request",
      "mcp__github__update_pull_request",
      "mcp__github__update_pull_request_branch",
      "mcp__github__merge_pull_request",
      "mcp__github__add_issue_comment",
      "mcp__github__issue_write",
      "mcp__github__sub_issue_write",
      "mcp__github__push_files",
      "mcp__github__fork_repository",
      "mcp__github__pull_request_review_write",
      "mcp__github__add_comment_to_pending_review",
      "mcp__github__assign_copilot_to_issue",
      "mcp__github__request_copilot_review",

      "mcp__greptile__search_custom_context",
      "mcp__greptile__list_custom_context",
      "mcp__greptile__get_custom_context",
      "mcp__greptile__list_pull_requests",
      "mcp__greptile__list_merge_requests",
      "mcp__greptile__get_merge_request",
      "mcp__greptile__list_merge_request_comments",
      "mcp__greptile__list_code_reviews",
      "mcp__greptile__get_code_review",
      "mcp__greptile__search_greptile_comments",
      "mcp__greptile__create_custom_context",
      "mcp__greptile__trigger_code_review",

      "mcp__pinecone__search-docs",
      "mcp__pinecone__list-indexes",
      "mcp__pinecone__describe-index",
      "mcp__pinecone__describe-index-stats",
      "mcp__pinecone__search-records",
      "mcp__pinecone__rerank-documents",
      "mcp__pinecone__cascading-search",
      "mcp__pinecone__upsert-records",
      "mcp__pinecone__create-index-for-model",

      "mcp__context7__resolve-library-id",
      "mcp__context7__query-docs",

      "mcp__serena__read_file",
      "mcp__serena__list_dir",
      "mcp__serena__find_file",
      "mcp__serena__search_for_pattern",
      "mcp__serena__get_symbols_overview",
      "mcp__serena__find_symbol",
      "mcp__serena__find_referencing_symbols",
      "mcp__serena__read_memory",
      "mcp__serena__list_memories",
      "mcp__serena__get_current_config",
      "mcp__serena__check_onboarding_performed",
      "mcp__serena__think_about_collected_information",
      "mcp__serena__think_about_task_adherence",
      "mcp__serena__think_about_whether_you_are_done",
      "mcp__serena__prepare_for_new_conversation",
      "mcp__serena__initial_instructions",
      "mcp__serena__create_text_file",
      "mcp__serena__replace_content",
      "mcp__serena__replace_symbol_body",
      "mcp__serena__insert_after_symbol",
      "mcp__serena__insert_before_symbol",
      "mcp__serena__rename_symbol",
      "mcp__serena__write_memory",
      "mcp__serena__edit_memory",
      "mcp__serena__delete_memory",
      "mcp__serena__activate_project",
      "mcp__serena__switch_modes",
      "mcp__serena__onboarding",
      "mcp__serena__open_dashboard",

      "mcp__supabase__search_docs",
      "mcp__supabase__list_organizations",
      "mcp__supabase__get_organization",
      "mcp__supabase__list_projects",
      "mcp__supabase__get_project",
      "mcp__supabase__list_tables",
      "mcp__supabase__list_extensions",
      "mcp__supabase__list_migrations",
      "mcp__supabase__get_logs",
      "mcp__supabase__get_advisors",
      "mcp__supabase__get_project_url",
      "mcp__supabase__get_publishable_keys",
      "mcp__supabase__generate_typescript_types",
      "mcp__supabase__list_edge_functions",
      "mcp__supabase__get_edge_function",
      "mcp__supabase__list_branches",
      "mcp__supabase__get_cost",
      "mcp__supabase__create_branch",
      "mcp__supabase__execute_sql",
      "mcp__supabase__apply_migration",
      "mcp__supabase__deploy_edge_function",
      "mcp__supabase__create_project",
      "mcp__supabase__confirm_cost",
      "mcp__supabase__restore_project",
      "mcp__supabase__merge_branch",
      "mcp__supabase__rebase_branch"
    ],
    "deny": [
      "Bash(rm -rf:*)",
      "Bash(rm -r:*)",
      "Bash(sudo:*)",
      "Bash(su:*)",
      "Bash(dd:*)",
      "Bash(mkfs:*)",
      "Bash(fdisk:*)",
      "Bash(shutdown:*)",
      "Bash(reboot:*)",
      "Bash(init:*)",
      "Bash(iptables:*)",
      "Bash(ufw:*)",
      "Bash(nft:*)",
      "Bash(passwd:*)",
      "Bash(useradd:*)",
      "Bash(userdel:*)",
      "Bash(visudo:*)",
      "Bash(crontab:*)",
      "Bash(at:*)",
      "Bash(git push --force:*)",
      "Bash(git push --force-with-lease:*)",
      "Bash(git reset --hard:*)",
      "Bash(git clean -f:*)",
      "Bash(systemctl:*)",
      "Bash(service:*)",
      "Bash(launchctl:*)",
      "mcp__serena__execute_shell_command",
      "mcp__supabase__pause_project",
      "mcp__supabase__delete_branch",
      "mcp__supabase__reset_branch",
      "mcp__github__delete_file"
    ]
  },
  "model": "opus"
}
```

---

### TIER 3 — "Full Autonomy" (Risk 1-4)

Allows nearly everything including `rm`, `docker`, `ssh`, `kill`, package installs as root. Only blocks Risk 5 catastrophic operations.

**File: `~/.claude/settings.json`**

```json
{
  "permissions": {
    "defaultMode": "acceptEdits",
    "allow": [
      "Read",
      "Edit",
      "Write",
      "MultiEdit",
      "NotebookEdit",
      "Glob",
      "Grep",
      "WebSearch",
      "WebFetch",
      "Task",
      "Skill",

      "Bash(cat:*)",
      "Bash(ls:*)",
      "Bash(head:*)",
      "Bash(tail:*)",
      "Bash(wc:*)",
      "Bash(find:*)",
      "Bash(tree:*)",
      "Bash(file:*)",
      "Bash(stat:*)",
      "Bash(which:*)",
      "Bash(type:*)",
      "Bash(pwd)",
      "Bash(whoami)",
      "Bash(env)",
      "Bash(date:*)",
      "Bash(df:*)",
      "Bash(du:*)",
      "Bash(diff:*)",
      "Bash(md5sum:*)",
      "Bash(sha256sum:*)",
      "Bash(realpath:*)",
      "Bash(dirname:*)",
      "Bash(basename:*)",
      "Bash(echo:*)",
      "Bash(printf:*)",
      "Bash(uname:*)",
      "Bash(uptime:*)",
      "Bash(free:*)",
      "Bash(hostname:*)",
      "Bash(id:*)",
      "Bash(locate:*)",
      "Bash(cd:*)",
      "Bash(pushd:*)",
      "Bash(popd:*)",
      "Bash(history:*)",
      "Bash(alias:*)",
      "Bash(clear)",
      "Bash(test:*)",
      "Bash(true)",
      "Bash(false)",
      "Bash(jq:*)",
      "Bash(yq:*)",
      "Bash(grep:*)",
      "Bash(rg:*)",
      "Bash(ag:*)",

      "Bash(mkdir:*)",
      "Bash(touch:*)",
      "Bash(cp:*)",
      "Bash(mv:*)",
      "Bash(ln:*)",
      "Bash(chmod:*)",
      "Bash(chown:*)",
      "Bash(sort:*)",
      "Bash(uniq:*)",
      "Bash(cut:*)",
      "Bash(tr:*)",
      "Bash(sed:*)",
      "Bash(awk:*)",
      "Bash(tee:*)",
      "Bash(xargs:*)",
      "Bash(tar:*)",
      "Bash(zip:*)",
      "Bash(gzip:*)",
      "Bash(gunzip:*)",
      "Bash(unzip:*)",
      "Bash(export:*)",
      "Bash(source:*)",

      "Bash(rm:*)",

      "Bash(git status)",
      "Bash(git status:*)",
      "Bash(git log:*)",
      "Bash(git diff:*)",
      "Bash(git show:*)",
      "Bash(git branch:*)",
      "Bash(git remote:*)",
      "Bash(git tag:*)",
      "Bash(git blame:*)",
      "Bash(git rev-parse:*)",
      "Bash(git ls-files:*)",
      "Bash(git --version)",
      "Bash(git add:*)",
      "Bash(git commit:*)",
      "Bash(git stash:*)",
      "Bash(git checkout:*)",
      "Bash(git switch:*)",
      "Bash(git restore:*)",
      "Bash(git fetch:*)",
      "Bash(git pull:*)",
      "Bash(git push:*)",
      "Bash(git init:*)",
      "Bash(git worktree:*)",
      "Bash(git merge:*)",
      "Bash(git rebase:*)",
      "Bash(git cherry-pick:*)",
      "Bash(git clone:*)",
      "Bash(git submodule:*)",
      "Bash(git config:*)",
      "Bash(git reset:*)",
      "Bash(git clean:*)",

      "Bash(node:*)",
      "Bash(npx:*)",
      "Bash(tsx:*)",
      "Bash(python3:*)",
      "Bash(python:*)",
      "Bash(npm:*)",
      "Bash(yarn:*)",
      "Bash(pnpm:*)",
      "Bash(pip:*)",
      "Bash(pip3:*)",
      "Bash(uv:*)",
      "Bash(pipx:*)",
      "Bash(cargo:*)",
      "Bash(rustc:*)",
      "Bash(rustup:*)",
      "Bash(make:*)",
      "Bash(cmake:*)",
      "Bash(gcc:*)",
      "Bash(g++:*)",
      "Bash(clang:*)",
      "Bash(clang++:*)",
      "Bash(javac:*)",
      "Bash(java:*)",
      "Bash(go:*)",
      "Bash(dotnet:*)",
      "Bash(swift:*)",
      "Bash(swiftc:*)",
      "Bash(pytest:*)",
      "Bash(jest:*)",
      "Bash(vitest:*)",
      "Bash(mocha:*)",
      "Bash(playwright:*)",
      "Bash(cypress:*)",

      "Bash(gh:*)",
      "Bash(curl:*)",
      "Bash(wget:*)",
      "Bash(open:*)",
      "Bash(xdg-open:*)",
      "Bash(tmux:*)",
      "Bash(screen:*)",
      "Bash(code:*)",
      "Bash(lsof:*)",
      "Bash(ps:*)",
      "Bash(netstat:*)",
      "Bash(ss:*)",
      "Bash(nslookup:*)",
      "Bash(dig:*)",
      "Bash(ping:*)",
      "Bash(traceroute:*)",
      "Bash(claude:*)",
      "Bash(codex:*)",
      "Bash(apt:*)",
      "Bash(dpkg:*)",
      "Bash(brew:*)",

      "Bash(ssh:*)",
      "Bash(scp:*)",
      "Bash(rsync:*)",
      "Bash(docker:*)",
      "Bash(docker-compose:*)",
      "Bash(docker compose:*)",
      "Bash(kubectl:*)",
      "Bash(kill:*)",
      "Bash(pkill:*)",
      "Bash(sudo apt-get:*)",
      "Bash(sudo apt:*)",
      "Bash(sudo brew:*)",
      "Bash(sudo pip:*)",
      "Bash(sudo npm:*)",
      "Bash(systemctl status:*)",
      "Bash(systemctl list-units:*)",
      "Bash(service:*)",

      "mcp__github__get_file_contents",
      "mcp__github__get_me",
      "mcp__github__get_commit",
      "mcp__github__list_commits",
      "mcp__github__list_branches",
      "mcp__github__list_issues",
      "mcp__github__list_pull_requests",
      "mcp__github__search_code",
      "mcp__github__search_issues",
      "mcp__github__search_repositories",
      "mcp__github__search_users",
      "mcp__github__search_pull_requests",
      "mcp__github__get_label",
      "mcp__github__get_latest_release",
      "mcp__github__list_releases",
      "mcp__github__list_tags",
      "mcp__github__get_tag",
      "mcp__github__get_teams",
      "mcp__github__get_team_members",
      "mcp__github__issue_read",
      "mcp__github__pull_request_read",
      "mcp__github__list_issue_types",
      "mcp__github__get_release_by_tag",
      "mcp__github__create_branch",
      "mcp__github__create_repository",
      "mcp__github__create_or_update_file",
      "mcp__github__create_pull_request",
      "mcp__github__update_pull_request",
      "mcp__github__update_pull_request_branch",
      "mcp__github__merge_pull_request",
      "mcp__github__add_issue_comment",
      "mcp__github__issue_write",
      "mcp__github__sub_issue_write",
      "mcp__github__push_files",
      "mcp__github__fork_repository",
      "mcp__github__delete_file",
      "mcp__github__pull_request_review_write",
      "mcp__github__add_comment_to_pending_review",
      "mcp__github__assign_copilot_to_issue",
      "mcp__github__request_copilot_review",

      "mcp__greptile__search_custom_context",
      "mcp__greptile__list_custom_context",
      "mcp__greptile__get_custom_context",
      "mcp__greptile__list_pull_requests",
      "mcp__greptile__list_merge_requests",
      "mcp__greptile__get_merge_request",
      "mcp__greptile__list_merge_request_comments",
      "mcp__greptile__list_code_reviews",
      "mcp__greptile__get_code_review",
      "mcp__greptile__search_greptile_comments",
      "mcp__greptile__create_custom_context",
      "mcp__greptile__trigger_code_review",

      "mcp__pinecone__search-docs",
      "mcp__pinecone__list-indexes",
      "mcp__pinecone__describe-index",
      "mcp__pinecone__describe-index-stats",
      "mcp__pinecone__search-records",
      "mcp__pinecone__rerank-documents",
      "mcp__pinecone__cascading-search",
      "mcp__pinecone__upsert-records",
      "mcp__pinecone__create-index-for-model",

      "mcp__context7__resolve-library-id",
      "mcp__context7__query-docs",

      "mcp__serena__read_file",
      "mcp__serena__list_dir",
      "mcp__serena__find_file",
      "mcp__serena__search_for_pattern",
      "mcp__serena__get_symbols_overview",
      "mcp__serena__find_symbol",
      "mcp__serena__find_referencing_symbols",
      "mcp__serena__read_memory",
      "mcp__serena__list_memories",
      "mcp__serena__get_current_config",
      "mcp__serena__check_onboarding_performed",
      "mcp__serena__think_about_collected_information",
      "mcp__serena__think_about_task_adherence",
      "mcp__serena__think_about_whether_you_are_done",
      "mcp__serena__prepare_for_new_conversation",
      "mcp__serena__initial_instructions",
      "mcp__serena__create_text_file",
      "mcp__serena__replace_content",
      "mcp__serena__replace_symbol_body",
      "mcp__serena__insert_after_symbol",
      "mcp__serena__insert_before_symbol",
      "mcp__serena__rename_symbol",
      "mcp__serena__write_memory",
      "mcp__serena__edit_memory",
      "mcp__serena__delete_memory",
      "mcp__serena__execute_shell_command",
      "mcp__serena__activate_project",
      "mcp__serena__switch_modes",
      "mcp__serena__onboarding",
      "mcp__serena__open_dashboard",

      "mcp__supabase__search_docs",
      "mcp__supabase__list_organizations",
      "mcp__supabase__get_organization",
      "mcp__supabase__list_projects",
      "mcp__supabase__get_project",
      "mcp__supabase__list_tables",
      "mcp__supabase__list_extensions",
      "mcp__supabase__list_migrations",
      "mcp__supabase__get_logs",
      "mcp__supabase__get_advisors",
      "mcp__supabase__get_project_url",
      "mcp__supabase__get_publishable_keys",
      "mcp__supabase__generate_typescript_types",
      "mcp__supabase__list_edge_functions",
      "mcp__supabase__get_edge_function",
      "mcp__supabase__list_branches",
      "mcp__supabase__get_cost",
      "mcp__supabase__create_branch",
      "mcp__supabase__execute_sql",
      "mcp__supabase__apply_migration",
      "mcp__supabase__deploy_edge_function",
      "mcp__supabase__create_project",
      "mcp__supabase__confirm_cost",
      "mcp__supabase__restore_project",
      "mcp__supabase__merge_branch",
      "mcp__supabase__rebase_branch",
      "mcp__supabase__pause_project",
      "mcp__supabase__delete_branch",
      "mcp__supabase__reset_branch"
    ],
    "deny": [
      "Bash(rm -rf /:*)",
      "Bash(sudo rm -rf:*)",
      "Bash(sudo su:*)",
      "Bash(sudo -i:*)",
      "Bash(sudo bash:*)",
      "Bash(sudo sh:*)",
      "Bash(dd:*)",
      "Bash(mkfs:*)",
      "Bash(fdisk:*)",
      "Bash(shutdown:*)",
      "Bash(reboot:*)",
      "Bash(init:*)",
      "Bash(iptables:*)",
      "Bash(ufw:*)",
      "Bash(nft:*)",
      "Bash(passwd:*)",
      "Bash(useradd:*)",
      "Bash(userdel:*)",
      "Bash(visudo:*)",
      "Bash(git push --force:*)"
    ]
  },
  "model": "opus"
}
```

---

## STEP 4: Additional Information

### 4.1 — `--dangerously-skip-permissions`

```bash
claude -p "your prompt" --dangerously-skip-permissions
```

**What it does:** Completely bypasses ALL permission checks. Claude Code can execute any tool, any bash command, access any file, without ANY prompts.

**When appropriate:**
- Docker containers used for CI/CD (no sensitive data)
- Ephemeral cloud VMs spun up for one-shot tasks
- Sandboxed environments with no access to production credentials
- Automated testing pipelines

**When NOT appropriate:**
- Your local macOS machine (has SSH keys, credentials, personal files)
- Any machine with access to production databases
- Any shared system

**For your 20+ instance setup:** Do NOT use this flag unless instances are running in disposable Docker containers. Use Tier 2 config instead.

### 4.2 — The Sandbox Feature

Claude Code does not have a built-in VM/container sandbox. The "sandboxing" is entirely implemented through the permission system (allow/deny rules). There is no `/sandbox` command.

For true sandboxing, the recommended approaches are:
1. **Docker containers** — Run Claude Code inside `docker run` with `--dangerously-skip-permissions` since the container is isolated
2. **Ephemeral VMs** — Spin up cloud instances per task
3. **Permission rules** — Use `deny` arrays as your safety net (Tier 2)

### 4.3 — How `defaultMode` Interacts with Allow/Deny Rules

| Mode | Behavior |
|------|----------|
| `"default"` | Claude prompts for any tool NOT in the `allow` list. Deny rules always block. |
| `"plan"` | Claude enters plan mode first. Still obeys allow/deny rules when executing. |
| `"acceptEdits"` | Claude auto-accepts file edits (Edit, Write, MultiEdit) without prompting. Other tools still follow allow/deny/ask rules. This is the best mode for multi-instance autonomous work. |
| `"bypassPermissions"` | ALL permissions bypassed. Equivalent to `--dangerously-skip-permissions`. Deny rules are STILL respected. |

**Evaluation order remains:** `deny` -> `allow` -> mode-specific behavior

**Recommendation for multi-instance:** Use `"acceptEdits"` + comprehensive `allow` list (Tier 2). This auto-accepts file edits and lets the allow list handle everything else.

### 4.4 — Piped Commands and Permission Matching

**How matching works:**
- Claude Code matches the **first token** of the command against Bash permission rules
- `git log --oneline | head -5` matches against `Bash(git log:*)`
- `cat file.txt | grep pattern | wc -l` matches against `Bash(cat:*)`
- `echo "test" > file.txt` matches against `Bash(echo:*)`

**Known limitations:**
- Commands chained with `&&` are evaluated as a complete string — the first command's prefix is matched
- Subshells `$(...)` embedded in commands are not independently evaluated
- Complex one-liners (while/for loops) match against the first token (`while`, `for`, `if`)
- This means `Bash(while:*)` or `Bash(for:*)` would be needed to allow loop constructs

**Workaround for complex commands:** If you frequently use multi-line scripts, consider adding `Bash(bash:*)` or `Bash(sh:*)` to your allow list (Risk 3), which allows `bash -c "complex command"`. This is included in Tier 2.

### 4.5 — Rule Evaluation Order (deny -> allow -> default)

```
1. DENY rules checked first (highest priority)
   └── Match found? → BLOCKED immediately, no prompt
   └── No match? → Continue to step 2

2. ALLOW rules checked second
   └── Match found? → ALLOWED immediately, no prompt
   └── No match? → Continue to step 3

3. Default behavior based on defaultMode
   └── "default" → Prompt user for confirmation
   └── "acceptEdits" → Auto-accept edits, prompt for other tools
   └── "plan" → Require plan approval first
   └── "bypassPermissions" → Allow everything
```

**Key insight:** A tool in BOTH deny and allow lists will be DENIED (deny wins).

### 4.6 — Differences Between Config File Locations

| File | Scope | Checked Into Git? | Purpose |
|------|-------|-------------------|---------|
| `~/.claude/settings.json` | All projects on this machine | No (user home) | Machine-wide defaults. **PUT YOUR TIER CONFIG HERE.** |
| `~/.claude/settings.local.json` | All projects on this machine | No | Machine-local overrides. Clear this file after applying Tier 2 to settings.json. |
| `<project>/.claude/settings.json` | This project only | Yes (commit it) | Team-shared project settings |
| `<project>/.claude/settings.local.json` | This project only | No (gitignored) | Personal project overrides |
| `~/.claude.json` | Per-project configs + MCP servers | No | Project metadata, MCP server definitions, per-project `allowedTools` |

**For your multi-instance setup:**
1. Copy Tier 2 JSON into `~/.claude/settings.json` on each machine
2. Clear `~/.claude/settings.local.json` (or delete it) — its one-off approvals are now superseded
3. Keep `~/.claude.json` as-is (it has your MCP server configs)

### 4.7 — Deployment Checklist for 20+ Instances

1. Choose your tier (Tier 2 recommended)
2. Copy the JSON to `~/.claude/settings.json` on every machine
3. On each machine, clear `settings.local.json`: `echo '{}' > ~/.claude/settings.local.json`
4. Verify: `cat ~/.claude/settings.json | jq '.permissions.allow | length'` should show the rule count
5. Ensure MCP server configs in `~/.claude.json` match across machines (or use per-machine `.claude.json`)
6. Move API keys from `~/.claude.json` to environment variables for security
