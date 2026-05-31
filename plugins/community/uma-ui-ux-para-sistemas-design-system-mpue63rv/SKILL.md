# Uma UI/UX para sistemas Design System

> Category: Custom · Surface: web
> Source basis: Omarchy / F-Reader design system (retro-futurist minimalism, terminal-first workflows)
> Version: 1.0.0

## Product Overview

**Uma UI/UX para sistemas** is a design system for building terminal-first, keyboard-driven web interfaces. It adapts the visual language of the Omarchy ecosystem — Hyprland tiling window manager, Waybar status bar, terminal color schemes, and command-line workflows — into a complete, production-grade design token and component system.

### What the product is

A reusable design system package for web-based tools, dashboards, readers, and system UIs that want to feel like serious software written by someone who lives in a tiling WM rather than a themed web app. The system provides:

- **12 terminal-color-scheme palettes** (gruvbox dark/light, tokyo night, catppuccin mocha/latte, nord, kanagawa, rose pine, everforest dark/light, forest green, anthropic) with 14 identical tokens each
- **Two-font typography system**: JetBrains Mono (UI) + IBM Plex Serif (body) with full type scale
- **Tiling window manager metaphor**: 3-pane workspace grid, floating dialog chrome, keyboard hint bar
- **Unicode glyph iconography**: zero SVG, zero emoji — ASCII/Unicode glyphs only
- **Component primitives**: tree rows, list items, buttons (3 flavors), kbd hints, toasts, action menus, inputs, section headers

### Core capabilities (from source evidence)

| Capability | Source |
|---|---|
| 12 terminal color themes with 14 tokens each | `assets_DESIGN.md` § 2, `assets_themes.js` |
| Two-font typography scale (mono UI + serif body) | `assets_DESIGN.md` § 3 |
| 3-pane tiling WM layout with responsive fallbacks | `assets_DESIGN.md` § 4 |
| Floating dialog chrome (traffic-light dots, command strip) | `assets_DESIGN.md` § 4.3 |
| Full component catalog (tree, list, buttons, kbd, toast, menus) | `assets_DESIGN.md` § 5-7 |
| Workspace metaphor (saved states, switching, overlay) | `assets_DESIGN.md` § 2b |
| Keyboard shortcut taxonomy (30+ bindings) | `assets_DESIGN.md` § 10 |
| Motion/interaction table with exact durations | `assets_DESIGN.md` § 9 |

---

## Package Contents

```
.
├── DESIGN.md                         canonical design-system rules
├── README.md                         this file
├── SKILL.md                          agent-usable skill entry (YAML frontmatter)
├── colors_and_type.css               all tokens, 12 theme palettes, font-face, utility classes
├── assets/
│   ├── DESIGN.md                     original F-Reader design system source
│ └── themes.js                     12 theme palettes in JS (window.THEMES + applyTheme)
├── build/                            reserved for runtime build assets
├── fonts/                            reserved for self-hosted font files
├── preview/
│   ├── colors-primary.html           accent colors across all 8 themes
│ ├── colors-theme-dark.html        8 dark theme palettes with full token breakdown
│ ├── colors-theme-light.html       4 light theme palettes with full token breakdown
│   ├── typography-specimens.html     UI type scale + body type scale specimens
│   ├── spacing-tokens.html           spacing scale (gap, pane-gap, r-tight, r, r-lg)
│   ├── spacing-radius.html           border radius values (0px, 2px, 3px, 4px)
│   ├── spacing-shadows.html          shadow usage: flat panels, floating windows, toasts
│   ├── components-buttons.html       btn-primary, btn-ghost, btn-toolbar, kbd hints
│   ├── components-inputs.html        text inputs, textareas, selects, checkboxes, cmd strip
│   └── brand-assets.html             glyph vocabulary, theme bars, palette arrays, font stacks
├── ui_kits/app/
│   ├── index.html                    runnable React entry (loads tokens + all components)
│   ├── styles.css                    layout shell, pane chrome, waybar, hint bar
│   ├── README.md                     kit structure, usage, design notes, source basis
│   └── components/
│       ├── App.jsx                   root: waybar + 3-pane workspace + state orchestration
│       ├── Sidebar.jsx               tree of feeds/tools with indented hierarchy
│       ├── AssistantsList.jsx        list items with unread dots, meta, action glyphs
│       ├── ChatArea.jsx              chat message list + InputBar
│       ├── MessageBubble.jsx         single message: role, content, timestamp
│       └── InputBar.jsx              composer with cmd-strip, text input, key hints
└── context/
    └── source-context.md             setup-time evidence record
```

---

## Preserved Assets

### Source assets (`assets/`)

Byte-for-byte copies of the original source files provided during project setup:

| File | Source | Content |
|---|---|---|
| `assets/DESIGN.md` | Original intake `assets_DESIGN.md` | Complete F-Reader design system rulebook |
| `assets/themes.js` | Original intake `assets_themes.js` | 8 terminal color scheme palettes in JS |

These files are the evidence basis for all tokens, rules, and component specs in this package. They are preserved for provenance and for future agents that need to inspect the original source.

### Build assets (`build/`)

Reserved for runtime build assets (installer icons, tray icons, app icons, wordmarks). When source evidence includes `build/resources/` paths, representative files are preserved here with original filenames. Currently empty — no build-time icon assets were provided in the source.

### Font files (`fonts/`)

Reserved for self-hosted font files (JetBrains Mono `.woff2`, IBM Plex Serif `.woff2`, or similar). When font files are bundled, `colors_and_type.css` references them via `@font-face`. Currently empty — system font stacks serve as fallback via `local()` lookups in `colors_and_type.css`.

### UI kit (`ui_kits/app/`)

A runnable React 18 application demonstrating the design system in practice:

- 3-pane tiling WM layout (sidebar + list + chat)
- Full component catalog: tree rows, list items, message bubbles, input bar
- Keyboard hint bar, waybar, toasts
- Loads `../../colors_and_type.css` for live token rendering
- See `ui_kits/app/README.md` for component descriptions, usage, and design notes

---

## Preview Manifest

Each `preview/*.html` card is a self-contained reviewable HTML page. Open them in a browser to inspect tokens, type specimens, spacing, and components.

| File | What to inspect |
|---|---|
| `preview/colors-primary.html` | Accent colors for all 12 themes. Each card shows the hex value on theme-colored background. |
| `preview/colors-theme-dark.html` | Full 18-token breakdown for 8 dark themes (gruvbox, tokyo night, catppuccin mocha, nord, kanagawa, rose pine, everforest dark, forest green). Swatches + hex per token. |
| `preview/colors-theme-light.html` | Full 18-token breakdown for 4 light themes (gruvbox light, catppuccin latte, everforest light, anthropic). Swatches + hex per token. |
| `preview/typography-specimens.html` | UI type scale (pane header, tree row, item title, meta, hint bar, waybar) and body type scale (reader title, h2, h3, lead, body) rendered with live tokens from `colors_and_type.css`. |
| `preview/spacing-tokens.html` | Visual bars for `--workspace-pad` (6px), `--pane-gap` (6px), `--gap` (8px), `--r-tight` (2px), `--r` (3px), `--r-lg` (4px). |
| `preview/spacing-radius.html` | Boxes at 0px, 2px, 3px, and 4px border-radius showing the max-4px rule. |
| `preview/spacing-shadows.html` | Three boxes: flat panel (no shadow), floating window (0 8px 24px), toast (0 2px 8px). Demonstrates the "depth = border + contrast" rule. |
| `preview/components-buttons.html` | Primary (accent fill), ghost (bordered), toolbar (flat icon+label), and kbd hints. All rendered with live theme tokens. |
| `preview/components-inputs.html` | Text input, textarea, select (8 themes), checkbox group, and command strip. Shows focus accent, placeholder styling, mono fonts. |
| `preview/brand-assets.html` | Unicode glyph vocabulary (15 glyphs), theme color bars, bg/fg/signal palette arrays, font stacks, and build asset references. |

---

## Reuse Workflow

### For future Open Design projects

1. **Select this design system** when creating a new project — the system's tokens and rules will be bound as the visual direction.
2. **Read `DESIGN.md`** for the complete rulebook: color, type, spacing, layout, components, motion, voice, and anti-patterns.
3. **Load `colors_and_type.css`** in your project's `<style>` or stylesheet pipeline. It provides all `--bg0` through `--accent-medium` tokens for 12 themes.
4. **Switch themes** by setting `data-theme="gruvbox-light"` (or `tokyo-night`, `catppuccin-mocha`, etc.) on `<html>`.
5. **Use the component primitives** from `ui_kits/app/components/` as starting patterns for your own tree rows, list items, chat panes, inputs, and buttons.
6. **Follow the voice rules**: lowercase UI labels, present-tense toasts, no emoji, no exclamation marks, Unix-verb commands.

### Quick-start for agents

```
# Bind the default theme tokens
<link rel="stylesheet" href="colors_and_type.css">

# Switch to a light theme
<html data-theme="gruvbox-light">

# Use the spacing scale
.panel { padding: var(--workspace-pad); border-radius: var(--r); gap: var(--gap); }
```

---

## Design System Highlights

- **14 tokens, 8 themes**: Every theme has the exact same token names (`--bg0`..`--bg4`, `--fg0`..`--fg4`, `--red`..`--orange`, `--accent`, `--accent-soft`, `--accent-medium`). Switch themes without changing component code.
- **Terminal-first**: Monospace by default, command prompts (`$`), breadcrumb prompts (`> `), ASCII separators, kbd hints everywhere.
- **Tiling WM metaphor**: Panels behave like windows in Hyprland — 1.5px borders, accent on focus, `[N] name.ext` headers, traffic-light dots on floating dialogs.
- **No SVG, no emoji**: Unicode glyphs only. `● ★ ⧗ ◆ ∑ ▸ ▾ ↵ ↗ ↻ $ ? : ⌘C ⋯`
- **Keyboard-first**: 30+ single-key shortcuts. Hint bar always visible at bottom. Click targets are a courtesy.
- **Density modes**: compact (1 line), regular (2 lines), comfy (3 lines + tags).
- **No gradients, no rounded pills**: Max border-radius 4px. Color = state, not decoration.

---

## Source References

- **Primary source**: `assets_DESIGN.md` — original F-Reader design system document (F-Reader is a single-page RSS reader built on Omarchy patterns)
- **Theme source**: `assets_themes.js` — 8 terminal color scheme palettes in JavaScript with `applyTheme()` function
- **Inspiration**: Omarchy ecosystem (Hyprland compositor, Waybar, terminal color schemes: Gruvbox, Tokyo Night, Catppuccin, Nord, Kanagawa, Rose Pine)

## Provenance

Formalized by Open Design from candidate e00af997-0345-4599-9e6d-bd7aced4907f.
