# Solari-Zed

A Zed editor theme based on the [VSCode Solarized Dark](https://github.com/microsoft/vscode/tree/main/extensions/theme-solarized-dark) theme.

![Solari-Zed Dark](screenshot.png)

## Installation

1. Open Zed
2. Open the Extensions panel (`Cmd+Shift+X`)
3. Search for "Solari-Zed"
4. Click Install
5. Select "Solari-Zed Dark" from the theme selector (`Cmd+K Cmd+T`)

## Note

For best results, set `"semantic_tokens": "off"` in your Zed settings. There is currently a regression in Zed where semantic tokens override tree-sitter highlighting, resulting in flat/muted syntax colors.

## License

MIT
