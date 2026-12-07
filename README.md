# Dead Signal

*A quiet terminal in a noisy world.*

Dead Signal is a near-black, retro terminal-inspired color theme for Visual Studio Code.

Designed for developers who appreciate the aesthetics of vintage computer terminals without sacrificing readability during long coding sessions.

## Features

- **Near-black interface** — a consistent, distraction-free workspace.
- **Muted mint accents** — distinctive syntax highlighting without excessive brightness.
- **Soft blue highlights** — improved distinction between variables, functions, and keywords.
- **Low-contrast surfaces** — subtle panel boundaries and comfortable typography.
- **Custom terminal palette** — 16 ANSI colors inspired by classic UNIX terminals.
- **Syntax highlighting** — TextMate and semantic token rules, including JavaScript, TypeScript, and HTML.
- **Integrated UI styling** — Explorer, IntelliSense, Command Palette, Git decorations, diagnostics, and search results.

## Color Palette

| Element | Color |
|---|---|
| Background | `#08090A` |
| Primary text | `#C4CBC5` |
| Mint accent | `#70DEB1` |
| Blue accent | `#8DBDD9` |
| Functions | `#91C8D0` |
| Comments | `#64796D` |
| Errors | `#C78686` |
| Warnings | `#C9AE83` |

## Installation

### Development

1. Clone or download this repository.
2. Open the project folder in Visual Studio Code.
3. Press `F5` to launch the Extension Development Host.
4. Open the theme picker using `Ctrl + K`, followed by `Ctrl + T`.
5. Select **Dead Signal**.

### VSIX

Installation from a packaged `.vsix` file will be supported in a future release.


## Recommended Font

Dead Signal is designed to pair with **Iosevka Term**, a free and open-source monospace font with full Polish character support.

### Installation

1. Download Iosevka Term from the [official GitHub releases](https://github.com/be5invis/Iosevka/releases/latest).
2. Download the `PkgTTF-IosevkaTerm-*.zip` package.
3. Extract the archive and install the Regular, Bold, Italic, and Bold Italic font variants.
4. Restart Visual Studio Code.
5. Open **Preferences: Open User Settings (JSON)**.
6. Add the following configuration:

```json
{
  "editor.fontFamily": "'Iosevka Term', Consolas, monospace",
  "editor.fontSize": 15,
  "editor.fontWeight": "400",
  "editor.fontLigatures": false,
  "editor.lineHeight": 23,

  "terminal.integrated.fontFamily": "'Iosevka Term', Consolas, monospace",
  "terminal.integrated.fontSize": 15,
  "terminal.integrated.fontWeight": "normal",
  "terminal.integrated.lineHeight": 1.15
}
```

### Notes

- Iosevka Term is optional. Dead Signal works with any monospace font.
- The same font is recommended for both the editor and integrated terminal.
- VS Code color themes cannot automatically change font settings.
- Font files are not bundled with this extension.
- Iosevka is distributed under the SIL Open Font License 1.1.

## Project Structure

```text
dead-signal-theme/
├── .vscode/
│   └── launch.json
├── examples/
│   └── settings.json
├── themes/
│   └── dead-signal-color-theme.json
├── .gitignore
├── LICENSE
├── package.json
└── README.md
```

### Directory Overview

- **`.vscode/`** — Development and debugging configuration.
- **`examples/`** — Recommended VS Code settings, including Iosevka Term font configuration.
- **`themes/`** — Color definitions, TextMate syntax highlighting, and semantic token rules.
- **`package.json`** — Extension manifest and VS Code theme registration.
- **`README.md`** — Project documentation and installation instructions.
- **`LICENSE`** — MIT License.
- **`.gitignore`** — Files excluded from version control.

## Development Status

**Version:** 0.1.0 — Development

The theme is currently under active development. Colors, syntax rules, and interface details may change.

## License

This project is licensed under the MIT License.
See [LICENSE](LICENSE) for details.

## Releases

### v0.1.0 — Initial Release

The first installable version of Dead Signal.

- Near-black, minimalist VS Code interface.
- Mint and blue syntax highlighting.
- Custom 16-color ANSI terminal palette.
- JavaScript, TypeScript, and HTML highlighting.
- Iosevka Term font recommendation.
- Standalone VSIX installation support.