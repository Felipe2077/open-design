---
name: uma-ui-ux-para-sistemas
description: Terminal-first design system for web tools and system UIs. 8 terminal color scheme palettes (gruvbox, tokyo night, catppuccin, nord, kanagawa, rose pine), two-font typography (JetBrains Mono + IBM Plex Serif), tiling window manager metaphor, Unicode glyph iconography, keyboard-first interactions. No gradients, no SVG, no emoji, no rounded corners >4px.
user-invocable: true
---

# Uma UI/UX para sistemas

> A design system for building terminal-first, keyboard-driven web interfaces.
> Category: Custom · Surface: web · Source: Omarchy / F-Reader

## Contents

- **8 terminal color schemes** ported as CSS custom properties (`--bg0`..`--bg4`, `--fg0`..`--fg4`, signal colors, `--accent` + alpha variants)
- **Two-font typography scale**: JetBrains Mono for UI, IBM Plex Serif for reading body
- **Tiling window manager metaphor**: 3-pane workspace grid, floating dialog chrome, waybar, hint bar
- **Component primitives**: tree rows, list items, 3 button flavors, kbd hints, toasts, action menus, form inputs, section headers, command strips
- **Unicode glyph iconography**: 15+ glyphs (`● ★ ⧗ ◆ ∑ ▸ ▾ ↵ ↗ ↻ $ ? : ⌘C ⋯`)
- **Motion table**: exact durations and easings for hover, press, pane pulse, modal enter, drawer, sheet, toast
- **Voice rules**: lowercase UI, present-tense toasts, Unix verbs, no emoji, no exclamation marks

## Source context

This design system was extracted from two source artifacts:
- `assets_DESIGN.md` — original F-Reader design system document (terminal-first RSS reader built on Omarchy/Hyprland patterns)
- `assets_themes.js` — 8 terminal color scheme palettes in JavaScript with `applyTheme()` function

The system adapts the Omarchy ecosystem's visual language (Hyprland compositor, Waybar, terminal workflows) into a reusable web design system package.

## When to use

Use this design system when building:
- System dashboards, admin panels, developer tools
- Terminal-emulating web UIs (readers, log viewers, file browsers)
- Keyboard-first productivity tools
- Any web interface that should feel like "serious software" rather than a themed web app

Do NOT use for:
- Consumer marketing pages, e-commerce, social apps
- Interfaces that need warm/approachable/illustrated designs
- Anything requiring SVG icon libraries or emoji-rich copy

## How to use

### Before generating any artifact

1. **Read `README.md`** for product overview, package contents, preview manifest, and reuse workflow.
2. **Read `DESIGN.md`** for the complete rulebook: color, typography, spacing, layout, components, motion, voice, and anti-patterns.
3. **Open `preview/` cards** to inspect real rendered tokens, type specimens, and component examples before coding.
4. **Load `colors_and_type.css`** in your project's stylesheet pipeline — it provides all tokens for 8 themes.

### Token binding

```html
<link rel="stylesheet" href="colors_and_type.css">
```

This loads:
- `:root` defaults: spacing scale, type scale, border vars, transition vars, tap target
- Default theme (gruvbox dark): all 18 palette tokens
- 7 alternate themes via `[data-theme="..."]` or `.theme-*` class selectors
- `@font-face` fallbacks for JetBrains Mono and IBM Plex Serif
- `.tabular-nums`, `.font-ui`, `.font-body` utility classes
- `@media (prefers-reduced-motion)` global override

### Switching themes

```html
<html data-theme="tokyo-night">
<!-- or -->
<html data-theme="catppuccin-latte">
```

Valid values: `gruvbox-dark` (default), `gruvbox-light`, `tokyo-night`, `catppuccin-mocha`, `catppuccin-latte`, `nord`, `kanagawa`, `rose-pine`.

### Component patterns

Reuse patterns from `ui_kits/app/components/`:
- `Sidebar.jsx` — hierarchical tree with indentation, dot leaders, accent selection
- `AssistantsList.jsx` — list items with unread dots, meta, star/later actions
- `ChatArea.jsx` — message container with auto-scroll
- `MessageBubble.jsx` — role-styled message (system/user/assistant) with serif body
- `InputBar.jsx` — composer with cmd-strip, text input, send button with key glyph

### Checking your work

After generating an artifact:
1. Verify all 14 color token names match (no invented names)
2. Check no border-radius exceeds 4px
3. Confirm no SVG icons or emoji appear in UI text
4. Verify UI labels are lowercase
5. Check that keyboard hints exist on all actionable buttons
6. Run `preview/` cards to compare generated output against reference components

## Design system highlights

These highlights are grounded in source evidence from `assets/DESIGN.md` and `assets/themes.js`, verified against `context/source-context.md`. Every token, rule, and component spec here has a direct source lineage — nothing was invented.

### The 14-token invariant
Every theme ships exactly the same tokens. Components reference `--accent`, not `--orange`. Switching `data-theme` changes all 18 values atomically. Never invent a new color token name.

### Terminal-first, web-second
Monospace by default. Status lines, command prompts (`$`), ASCII separators (`─`), kbd hints. The UI talks like a shell: terse, present-tense, lowercase.

### The two-font rule
`JetBrains Mono` for everything UI (labels, buttons, badges, headers, hint bar, waybar). `IBM Plex Serif` only for reading body text. The contrast between the two is load-bearing.

### Unicode glyphs, never SVG
All iconography uses single Unicode characters. The glyph vocabulary is fixed — don't add new ones without updating `DESIGN.md` § 8.3.

### Keyboard is primary input
Every common action has a single-key shortcut. The hint bar at the bottom shows them always. Click targets exist as a courtesy.

### No gradients, ever
Color = state, not decoration. Depth comes from border weight + background contrast, not drop shadows (except floating windows and toasts).

### Anti-patterns (14 never-do items)
See `DESIGN.md` § 9 for the complete list. The most important: no SVG, no emoji, no rounded corners >4px, no gradients, no colored fills on buttons except commit actions, no modal dialogs without floating-window chrome, no capitalizing UI labels.

---

## Files reference

| File | Purpose |
|---|---|
| `DESIGN.md` | Canonical design rulebook (source of truth) |
| `README.md` | Package guide, product context, preview manifest, reuse workflow |
| `colors_and_type.css` | All CSS tokens, 8 theme palettes, font-face, utility classes |
| `assets/DESIGN.md` | Original F-Reader design system source |
| `assets/themes.js` | JS theme palettes with `applyTheme()` |
| `preview/colors-primary.html` | Accent colors across all themes |
| `preview/colors-theme-dark.html` | Dark themes — full token breakdown |
| `preview/colors-theme-light.html` | Light themes — full token breakdown |
| `preview/typography-specimens.html` | UI + body type scale with live tokens |
| `preview/spacing-tokens.html` | Spacing scale visual bars |
| `preview/spacing-radius.html` | Border radius values |
| `preview/spacing-shadows.html` | Shadow usage: flat, floating, toast |
| `preview/components-buttons.html` | 3 button flavors + kbd hints |
| `preview/components-inputs.html` | Form inputs, selects, checkboxes, cmd strip |
| `preview/brand-assets.html` | Glyph vocabulary, theme bars, palette arrays |
| `ui_kits/app/index.html` | Runnable React UI kit entry |
| `ui_kits/app/styles.css` | Layout shell, pane chrome, waybar, hint bar |
| `ui_kits/app/README.md` | UI kit structure, usage, design notes |
| `ui_kits/app/components/` | 6 React components (App, Sidebar, AssistantsList, ChatArea, MessageBubble, InputBar) |
| `build/` | Reserved for runtime build assets |
| `fonts/` | Reserved for self-hosted font files |
| `context/source-context.md` | Setup-time evidence record |
