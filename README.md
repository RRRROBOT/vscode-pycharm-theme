# PyCharm Darcula for VS Code

English · [简体中文](README.zh-CN.md)

Both variants share the same dark editor and syntax colors. Choose **Dark GUI** for a darker sidebar and panels or **Light GUI** for a lighter gray interface.

Python highlighting uses VS Code’s built-in grammar. No extra extensions are required.

## Quick start

```bash
git clone https://github.com/RRRROBOT/vscode-pycharm-theme.git
cd vscode-pycharm-theme
code .
```

Press **F5** to preview the theme. In the new window, run **Preferences: Color Theme** and choose either variant.

- `Darcula Pycharm with Dark GUI (Local)`
- `Darcula Pycharm with Light GUI (Local)`

## Install on Linux

From the repository root, link the project to your VS Code extensions directory.

```bash
mkdir -p "$HOME/.vscode/extensions"
ln -sT "$PWD" "$HOME/.vscode/extensions/local.vscode-pycharm-theme"
```

Restart VS Code and select a theme. Keep the project folder in place so the link stays valid.

Based on Gary Tyler’s [Darcula PyCharm Theme](https://github.com/garytyler/vscode-darcula-pycharm-theme) 1.0.0. Licensed under [MIT](LICENSE).
