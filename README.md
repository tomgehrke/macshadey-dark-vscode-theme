# Macshadey

VS Code themes with a flat slate UI, a single orange accent, and impact-based
syntax coloring. Ships in two variants:

- **Macshadey Dark**
- **Macshadey Light**

Both share their palette with the
[Macshadey Thunderbird theme](https://github.com/tomgehrke/macshadey-thunderbird),
so the two applications look like one system side by side.

![Macshadey Logo](assets/macshadey-logo.png)

![Macshadey Dark](assets/preview-dark.png)

![Macshadey Light](assets/preview-light.png)

## Design

- **Three surfaces.** Window chrome (title bar, activity bar, tab strip,
  status bar) sits on the base colour. Sidebars, panels and the terminal are
  regions floating on it. The editor is the content card on top. Borders
  between panes are painted in the base colour so they read as gutters.
- **One accent.** Orange is the only accent in the UI: the active tab line,
  selected list rows, menu and picker highlights, focus rings, badges,
  primary buttons, the cursor, the active line number, find matches and
  links. Hover uses a neutral translucent fill, as in Thunderbird.
- **Impact-based syntax colours.** Keywords are red and bold, storage and
  operators orange, functions yellow, numbers cyan, types purple, variables
  blue, strings plain text, punctuation muted. The light theme uses the same
  hues darkened for a white editor.

## Installation

1. Open VS Code
2. Go to Extensions (`Ctrl+Shift+X` or `Cmd+Shift+X`)
3. Search for "Macshadey"
4. Click Install

## Activating a theme

1. Go to Code > Preferences > Color Theme (or `Ctrl+K Ctrl+T` / `Cmd+K Cmd+T`)
2. Select "Macshadey Dark" or "Macshadey Light"

## Customising

Both theme files are generated from `scripts/build-themes.mjs`, which holds
the dark and light palettes as the same tokens the Thunderbird theme uses
(`base`, `region`, `card`, `popup`, `hover`, `selected`, `accent`, and so on).
Edit a value there and run:

```sh
npm run build
```

Do not edit the JSON files in `themes/` directly; the build overwrites them.

## License

MIT
