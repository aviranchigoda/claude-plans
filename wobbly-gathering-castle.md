# Fix Nested tmux-desktop Directory Structure

## Analysis Summary

### Parent Directory (`~/tmux-desktop/`)
Contains only **3 orphaned files** that are duplicates:
- `package-lock.json` - Empty stub (91 bytes, no actual packages)
- `postcss.config.js` - Identical copy of nested version
- `tsconfig.web.json` - Identical copy of nested version

**Verdict: NOT a real project** - just leftover files from an incomplete rsync.

### Nested Directory (`~/tmux-desktop/tmux-desktop/`)
Contains the **COMPLETE working project**:
- `package.json` - Full project manifest with dependencies
- `package-lock.json` - Complete (265KB with all packages)
- `node_modules/` - Installed dependencies (393 items)
- `src/` - Electron app source code (main/, preload/, renderer/)
- `out/` - Build output
- All configuration files (electron-builder.yml, electron.vite.config.ts, tailwind.config.js, etc.)
- `resources/` - App resources

**Verdict: This is the REAL project - KEEP everything**

## Root Cause
This happened because rsync was run without trailing slashes:
```bash
rsync source:/path/tmux-desktop ~/tmux-desktop  # Creates ~/tmux-desktop/tmux-desktop
```
Instead of:
```bash
rsync source:/path/tmux-desktop/ ~/tmux-desktop/  # Copies contents to ~/tmux-desktop
```

## Solution

### Step 1: Move nested directory contents up one level
```bash
# Move all files/folders from nested dir to parent
mv ~/tmux-desktop/tmux-desktop/* ~/tmux-desktop/
mv ~/tmux-desktop/tmux-desktop/.* ~/tmux-desktop/ 2>/dev/null  # Hidden files if any
```

### Step 2: Remove the now-empty nested directory
```bash
rmdir ~/tmux-desktop/tmux-desktop
```

### Step 3: Remove orphaned duplicate files (already overwritten by move)
The `mv` command will overwrite the duplicate files (postcss.config.js, tsconfig.web.json).
The empty package-lock.json will be replaced by the complete one.

## Verification
After the fix, run:
```bash
cd ~/tmux-desktop
npm run dev
```

The app should start successfully from the unnested location.

## Final Structure
```
~/tmux-desktop/
├── electron-builder.yml
├── electron.vite.config.ts
├── node_modules/
├── out/
├── package-lock.json (complete)
├── package.json
├── postcss.config.js
├── resources/
├── src/
│   ├── main/
│   ├── preload/
│   └── renderer/
├── tailwind.config.js
├── tsconfig.json
├── tsconfig.node.json
└── tsconfig.web.json
```
