# VS Code 的 PyCharm Darcula 主题

[English](README.md) · 简体中文

两款主题的编辑区均为深色，语法高亮配色相同。**Dark GUI** 的侧边栏和面板较暗，**Light GUI** 的侧边栏和面板为较亮的灰色。

Python 高亮使用 VS Code 内置语法，无需安装额外扩展。

## 快速预览

```bash
git clone https://github.com/RRRROBOT/vscode-pycharm-theme.git
cd vscode-pycharm-theme
code .
```

按 **F5** 启动预览。在新窗口运行 **首选项：颜色主题**，选择以下任一主题。

- `Darcula Pycharm with Dark GUI (Local)`
- `Darcula Pycharm with Light GUI (Local)`

## Linux 本地安装

在仓库根目录执行以下命令，将项目软链接到 VS Code 扩展目录。

```bash
mkdir -p "$HOME/.vscode/extensions"
ln -sT "$PWD" "$HOME/.vscode/extensions/local.vscode-pycharm-theme"
```

重启 VS Code 后选择主题。请保留项目目录，以免软链接失效。

本项目基于 Gary Tyler 的 [Darcula PyCharm Theme](https://github.com/garytyler/vscode-darcula-pycharm-theme) 1.0.0，沿用 [MIT 许可](LICENSE)。
