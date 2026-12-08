# GitHub Default for Obsidian

An Obsidian **Dark & Light** theme built from scratch to match **GitHub Dark Default** and **GitHub Light Default** from VS Code and Antigravity IDE.

![GitHub Default for Obsidian banner (Light & Dark)](./images/banner.jpg)

## Supports Both Dark & Light Modes

One theme supports both color schemes out of the box—switch anytime under **Settings → Appearance → Base color scheme** (**Dark**, **Light**, or **Adapt to system**).

## Highlights

- **Exact GitHub Default surfaces**:
  - **Dark (`GitHub Dark Default`)**: `#0d1117` editor/ribbon/status bar canvas, `#010409` sidebars and tab strip, `#161b22` popovers/code blocks, `#30363d` borders, `#f78166` coral active tab top border, `#2f81f7` links, and `#238636` primary buttons.
  - **Light (`GitHub Light Default`)**: `#ffffff` editor/ribbon/status bar canvas, `#f6f8fa` sidebars/tab strip/code blocks, `#d0d7de` borders, `#fd8c73` coral active tab top border, `#0969da` links, and `#1f883d` primary buttons.
- **Readable Markdown & CodeMirror syntax**: Matches `dark-default.json` and `light-default.json` token colors across headings, lists, blockquotes, tables, callouts, and code blocks.
- **Clean CSS architecture**: Uses Obsidian's `.theme-dark` and `.theme-light` CSS variables with low-specificity selectors and zero remote network calls.

## Screenshots

### Dark Mode (GitHub Dark Default)

![GitHub Default Dark Mode](./images/dark-mode-preview.jpg)

### Light Mode (GitHub Light Default)

![GitHub Default Light Mode](./images/light-mode-preview.jpg)

## Installation

### Manual Installation

1. Download `manifest.json` and `theme.css` from the [latest release](https://github.com/GaleasAndres/obsidian-github-default/releases) (or clone this repository).
2. Place them inside your vault at:
   ```text
   <your-vault>/.obsidian/themes/GitHub Default/
   ```
3. In Obsidian, go to **Settings → Appearance → Themes** and select **GitHub Default**.

### Using Git (for quick updates)

```bash
cd "<your-vault>/.obsidian/themes"
git clone https://github.com/GaleasAndres/obsidian-github-default.git "GitHub Default"
```

## Credits

Color palettes inspired by GitHub's Primer / [github-vscode-theme](https://github.com/primer/github-vscode-theme) (MIT License).

## License

[MIT](LICENSE)
