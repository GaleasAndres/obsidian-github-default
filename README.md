# GitHub Dark Default for Obsidian

An Obsidian dark theme built from scratch to match the **GitHub Dark Default** color palette and syntax highlighting used in VS Code and Antigravity IDE.

![GitHub Dark Default for Obsidian preview](./images/preview.jpg)

## Highlights

- **Exact GitHub Dark Default surfaces**: `#0d1117` editor/ribbon/status bar canvas, `#010409` sidebars and tab strip, `#161b22` popovers/modals/code blocks, and `#30363d` hairline borders.
- **Signature IDE accents**: `#f78166` coral active tab top border, `#2f81f7` / `#1f6feb` links and focus rings, and `#238636` primary CTA buttons.
- **Readable Markdown & CodeMirror syntax**: `#79c0ff` headings, `#ff7b72` keywords, `#d2a8ff` functions, `#a5d6ff` strings, `#ffa657` variables/types, `#7ee787` tags, and `#8b949e` comments.
- **Clean CSS architecture**: Uses Obsidian's standard `.theme-dark` CSS variables with low-specificity selectors and zero remote network calls.

## Installation

### Manual Installation

1. Download `manifest.json` and `theme.css` from the [latest release](https://github.com/GaleasAndres/obsidian-github-dark-default/releases) (or clone this repository).
2. Place them inside your vault at:
   ```text
   <your-vault>/.obsidian/themes/GitHub Dark Default/
   ```
3. In Obsidian, go to **Settings → Appearance → Themes** and select **GitHub Dark Default**.

### Using Git (for quick updates)

```bash
cd "<your-vault>/.obsidian/themes"
git clone https://github.com/GaleasAndres/obsidian-github-dark-default.git "GitHub Dark Default"
```

## Credits

Color palette inspired by GitHub's Primer / [github-vscode-theme](https://github.com/primer/github-vscode-theme) (MIT License).

## License

[MIT](LICENSE)
