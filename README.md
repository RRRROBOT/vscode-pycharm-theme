# PyCharm Darcula for VS Code

这个个人维护版基于 Gary Tyler 的 [Darcula PyCharm Theme](https://github.com/garytyler/vscode-darcula-pycharm-theme) 1.0.0，保留原有的深色和浅色界面配色。扩展 ID 为 `local.vscode-pycharm-theme`，可与原版并存。

## 快速预览

```bash
git clone https://github.com/RRRROBOT/vscode-pycharm-theme.git
cd vscode-pycharm-theme
code .
```

当前版本沿用上游对 [MagicPython](https://marketplace.visualstudio.com/items?itemName=magicstack.MagicPython) 的依赖。若尚未安装，可运行 `code --install-extension magicstack.magicpython`。VS Code 已内置 MagicPython 语法，但当前扩展清单仍将独立扩展列为必需项。

用 VS Code 打开此目录，按 F5。在新窗口按 Ctrl+K、Ctrl+T，搜索并选择以下主题之一。

- Darcula Pycharm with Dark GUI (Local)
- Darcula Pycharm with Light GUI (Local)

按原主题名称设置的个人配色覆盖需要另加对应的本地名称。

## Linux 本地安装

在项目根目录运行以下命令，将项目链接到 Linux 上的标准 VS Code 扩展目录。重启 VS Code 后选择本地主题。保留项目目录以便链接持续生效。

```bash
mkdir -p "$HOME/.vscode/extensions"
ln -sT "$PWD" "$HOME/.vscode/extensions/local.vscode-pycharm-theme"
```

## 维护

修改 `themes/` 下对应的主题文件。这些文件使用带注释的 JSON，Light GUI 也沿用原版的 `vs-dark` 基底。用命令面板中的 `Developer: Inspect Editor Tokens and Scopes` 查看光标位置的配色规则。保存后可运行 `Developer: Reload Window` 重新加载。

## 许可

原版在 [扩展清单](https://github.com/garytyler/vscode-darcula-pycharm-theme/blob/master/package.json) 中声明 MIT 许可。本项目沿用 [MIT 许可](LICENSE)。
