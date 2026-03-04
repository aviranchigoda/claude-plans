# Simple Plan: Run Codex UI on Your Mac

## What You Have

You have **two separate things** going on (this might be causing confusion):

| Thing | Location | What It Is |
|-------|----------|------------|
| **tmux docs** | `~/Desktop/tmux/` → GitHub `tmux-update1` | Documentation files (not an app) |
| **tmux-desktop app** | `~/codex-projects/tmux-desktop-sydney-server/` | The actual Electron app with UI |

## What You Want

See the UI changes that Codex makes to the **tmux-desktop app**.

## Simple Steps

### Step 1: Make Sure You Have the Latest Code

```bash
cd ~/codex-projects/tmux-desktop-sydney-server
git pull
```

If that fails (Codex code not on GitHub yet), we'll need to sync it first.

### Step 2: Install Dependencies (One Time)

```bash
npm ci
```

### Step 3: Run the App

```bash
npm run dev
```

An Electron window will open showing the UI.

### Step 4: After Making Changes in Codex

Every time Codex makes changes:
1. Export ZIP from Codex
2. Download to Mac
3. I'll sync it for you
4. Run `npm run dev` again

## That's It

The app is lightweight. Your Mac can handle it. You'll see the actual UI with all the changes.

## Current Blocker

Codex's latest code (commit `ae0a06a`) is NOT on GitHub yet. We need to sync it first.

**Next action:** Download the ZIP from Codex, then tell me.
