# Themes and colors

## How the colors follow your theme

Obsidian has two base color schemes: **Light** and **Dark**. You choose in **Settings → Appearance → Base color scheme**. The third choice, **Adapt to system**, uses Light or Dark to match Ubuntu's own setting.

File Explorer Groups has a banner color for each scheme:

| Scheme | Banner | Banner on hover | Text |
|---|---|---|---|
| Dark | `#5a4c4c` | `#6c5858` | `#dadac2` |
| Light | `#e7dbd9` | `#ddcecb` | `#3b2d2d` |

When the scheme changes, the banners change with it.

## Change the colors

You can change the colors with a CSS snippet.

1. Open **Settings → Appearance**.
2. Under **CSS snippets**, select the folder icon. This opens `.obsidian/snippets/`.
3. Create a file named `file-explorer-groups-colors.css` in that folder.
4. Paste the example below, and change the values.
5. Back in Obsidian, select the reload button next to **CSS snippets**, and turn on `file-explorer-groups-colors`.

```css
body.theme-dark {
	--file-explorer-groups-banner-bg: #3d4f5c;
	--file-explorer-groups-banner-bg-hover: #4a5e6c;
	--file-explorer-groups-banner-text: #ffffff;
	--file-explorer-groups-banner-icon: rgba(255, 255, 255, 0.75);
}

body.theme-light {
	--file-explorer-groups-banner-bg: #d9e4ec;
	--file-explorer-groups-banner-bg-hover: #cbd9e3;
	--file-explorer-groups-banner-text: #22313b;
	--file-explorer-groups-banner-icon: rgba(34, 49, 59, 0.7);
}
```

To use your accent color for the banners in both schemes:

```css
body.theme-dark,
body.theme-light {
	--file-explorer-groups-banner-bg: var(--interactive-accent);
	--file-explorer-groups-banner-bg-hover: var(--interactive-accent-hover);
	--file-explorer-groups-banner-text: var(--text-on-accent);
}
```

## All variables

| Variable | What it sets | Default |
|---|---|---|
| `--file-explorer-groups-banner-bg` | Banner color | see table above |
| `--file-explorer-groups-banner-bg-hover` | Banner color on hover and when selected | see table above |
| `--file-explorer-groups-banner-text` | Group name color | see table above |
| `--file-explorer-groups-banner-icon` | Arrow color | see table above |
| `--file-explorer-groups-banner-height` | Minimum banner height | `25px` |
| `--file-explorer-groups-banner-radius` | Corner rounding | `var(--radius-s)` |
| `--file-explorer-groups-banner-gap` | Space above each banner | `14px` |
| `--file-explorer-groups-drop-indicator` | Line shown while dragging a group | `var(--interactive-accent)` |

## Community themes

File Explorer Groups is designed for Obsidian's default theme. Most community themes still set Light or Dark, so the banner colors follow them. A theme that heavily restyles the File explorer can change how the banners look.
