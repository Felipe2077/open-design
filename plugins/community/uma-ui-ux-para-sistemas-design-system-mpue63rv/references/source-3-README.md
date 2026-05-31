# ui_kits/app — Uma UI/UX para sistemas

> Interactive interface kit for the terminal-first design system.
> Source basis: Omarchy / F-Reader visual language (assets_DESIGN.md, assets_themes.js).

## Structure

```
ui_kits/app/
├── index.html            ← runnable browser entry (React + Babel + tokens)
├── styles.css            ← layout shell, pane chrome, waybar, hint bar, toast
├── README.md             ← this file
└── components/
    ├── App.jsx           ← root: waybar + 3-pane workspace + hint bar + state
    ├── Sidebar.jsx       ← tree of feeds/tools with indented hierarchy
    ├── AssistantsList.jsx← list of items with unread dots, meta, action glyphs
    ├── ChatArea.jsx      ← main chat: message list + InputBar
    ├── MessageBubble.jsx ← single message: role, content, timestamp
    └── InputBar.jsx      ← composer: cmd-strip, text input, key hints
```

## Usage

Open `ui_kits/app/index.html` in a browser. The page loads React 18, ReactDOM 18, and Babel Standalone 7.29 from unpkg CDN, then `../../colors_and_type.css` for all theme tokens, then each component script from `components/`. The composed `App` renders as a full tiling-WM-style workspace with:

- **Waybar** — workspace switcher, app title, clock
- **Sidebar** — hierarchical tree of feeds/tools (24px rows, 14px indent, dot leaders)
- **Content list** — items with unread dots, meta, action glyphs (star, read-later)
- **Chat area** — message list (serif body, mono metadata, accent role highlights) + input bar with cmd-strip
- **Hint bar** — keyboard shortcut display at bottom
- **Toast** — bottom-center status messages

## Design notes

- All UI text is lowercase (component labels, buttons, badges, headers)
- Mono (JetBrains Mono) for UI; serif (IBM Plex Serif) for message body
- Panel borders are 1.5px; focused pane border uses `--accent`
- Border radius max 4px; no gradients, no drop shadows except on toast
- Unicode glyphs only (no SVG, no emoji)
- Keyboard hints everywhere (enter, star, later, help)
- All numbers use `font-variant-numeric: tabular-nums`

## Source basis

- `assets_DESIGN.md` — original F-Reader design system document
- `assets_themes.js` — 8 terminal color scheme palettes in JS
- `DESIGN.md` — canonical design system rules adapted from the above

## Modifying

1. Change theme by setting `data-theme="..."` on `<html>` (see colors_and_type.css for valid values)
2. Edit mock data in `App.jsx` to test different content shapes
3. Add new components under `components/`, expose via `window.ComponentName = ComponentName`, and load in `index.html`
