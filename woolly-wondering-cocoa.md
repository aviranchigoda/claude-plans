# Plan: Add ASCII Art Glyphs to Main Menu Cards

## Context

The main menu page (`MainMenuPage.tsx`) renders a 3×2 grid of navigation cards. Currently each card shows only `[KEY]`, panel name, and status text. The design spec calls for a **glyph area** — a 70px-tall recessed box containing 5 lines of monospace ASCII art — above the card info in each card. These glyphs act as miniature functional previews of each panel.

## File to Modify

`src/renderer/src/pages/MainMenuPage.tsx` — the only file that needs changes.

## Changes

### 1. Add `glyph` field to `MenuTile` interface and data array

Add a `glyph: string` field to the `MenuTile` interface. Each tile in `MENU_TILES` gets a multiline template literal with the exact 5-line ASCII art:

| Card | Glyph content |
|------|--------------|
| NEW TASK | Box-drawing form with TYPE/MODEL/BRANCH fields |
| ALL TASKS | Mini task table with status indicators (●/◌/○) |
| GIT BRANCH | Tree diagram with ◉ main and child branches |
| MOBILE TASKS | Cloud↔Device sync diagram with double/single borders |
| SPACE-TIME FIELD | Point cloud scatter with ◉/○/· characters |
| TMUX SESSIONS | Split pane layout with numbered panes 0-4 |

### 2. Restructure the card JSX

**Remove** `aspect-square` and `p-2` from the card button (cards should flex-size vertically, not be forced square).

**Add** the glyph area `<div>` as the first child inside the card, before the existing info section.

New card structure:
```
<button>  ← no aspect-square, no p-2
  <div glyph-area>  ← NEW: 70px tall, m-3, bg-base, border-subtle
    <div glyph-text>  ← 11px, line-height 13px, #555, whitespace-pre
      {tile.glyph}
    </div>
  </div>
  <div card-info>  ← RESTRUCTURED: px-3 pb-3, flex col, gap-0.5
    <div row> [KEY] ... [NUM] </div>
    <div> PANEL NAME </div>
    <div> status text </div>
  </div>
</button>
```

### 3. Glyph area styling (matching spec exactly)

- Container: `h-[70px] m-3 bg-bg-base border border-border-subtle flex flex-col justify-center overflow-hidden`
- Padding: `py-1 px-2` (4px 8px)
- Text: `text-sm text-text-tertiary whitespace-pre` + inline `style={{ lineHeight: '13px' }}`
  - `text-sm` = 11px (per tailwind config)
  - line-height 13px needs inline style since the configured line-height for text-sm is 1.4 (=15.4px)

### 4. Card info section adjustment

Wrap existing info in a `<div className="px-3 pb-3 flex flex-col gap-0.5">` container. Adjust the number label from `text-text-tertiary` to `text-text-ghost` to match spec (#333 ghost vs #555 tertiary).

## Exact Glyph Strings

These are the exact multiline strings (from the spec) — each exactly 5 lines:

```
NEW TASK:     ┌─────── NEW ────┐\n│ TYPE   ☁ cloud │\n│ MODEL  sonnet  │\n│ BRANCH main    │\n└──────── ▶ GO ──┘
ALL TASKS:    #  TASK       STAT\n1  auth-fix   ● RUN\n2  refactor   ● RUN\n3  db-migr    ◌ DONE\n4  api-test   ○ IDLE
GIT BRANCH:   ◉ main\n  ├── feat/auth\n  ├── fix/api-v2\n  └── dev\n      └── staging
MOBILE:       ╔══╗        ┌──┐\n║☁ ║───────▶│📱│\n║  ║◀───────│  │\n╚══╝  sync  └──┘\n  3 tasks mirrored
SPACE-TIME:       ·  ◉  ·    ·\n  ·    ·    ○  ·\n·  ○    ·    ·\n  ·  ·    ◉    ·\n    ·  ·  ·  ○
TMUX:         ┌──┬──┬──┐\n│ 0│ 1│  │\n├──┼──┤ 2│\n│ 3│ 4│  │\n└──┴──┴──┘
```

## What NOT to change

- Header bar (top 20px) — unchanged
- Footer bar (bottom 20px) — unchanged
- Grid layout (`grid grid-cols-3 gap-2`) — unchanged
- Keyboard navigation (1-6 shortcuts) — unchanged
- Data fetching logic — unchanged
- No new files, no new components, no CSS changes

## Verification

1. Run `npm run build` to verify TypeScript compilation
2. Visual check: each card should show the glyph area with dim (#555) ASCII art on a dark (#0a0a0a) recessed background, then [KEY] + [NUM], panel name, and status text below
