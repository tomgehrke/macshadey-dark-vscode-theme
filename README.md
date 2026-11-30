# Macshadey

VS Code themes with a flat slate UI, a single orange accent, and impact-based
syntax coloring. Ships in two variants:

- **Macshadey Dark**
- **Macshadey Light**

Both share their palette with the [Macshadey Thunderbird theme](https://github.com/tomgehrke/macshadey-thunderbird), so the two compliment each other.

![Macshadey Logo](assets/macshadey-logo.png)

![Macshadey Dark](assets/preview-dark.png)

![Macshadey Light](assets/preview-light.png)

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
