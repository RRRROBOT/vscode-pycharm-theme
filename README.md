# VS Code 的 PyCharm Darcula 主题

把 PyCharm 经典的 Darcula 配色带到 VS Code。这个个人维护版基于 Gary Tyler 的 [Darcula PyCharm Theme 1.0.0](https://github.com/garytyler/vscode-darcula-pycharm-theme)，保留了原版的两套配色，使用独立的扩展 ID `local.vscode-pycharm-theme`，可以与原版同时安装。

## 选择主题

**两款主题的代码编辑区都是深色，语法高亮规则完全相同。** 喜欢侧边栏比编辑区更暗，选 Dark GUI。喜欢侧边栏和底部面板稍亮，选 Light GUI。

| 界面区域 | [Dark GUI（深灰界面）](themes/darcula-pycharm-dark-gui-color-theme.json) | [Light GUI（较亮的灰色界面）](themes/darcula-pycharm-light-gui-color-theme.json) |
| --- | --- | --- |
| 编辑区背景 | `#2B2B2B` | `#2B2B2B` |
| 侧边栏背景 | `#27292A` | `#3C3F41` |
| 底部面板背景 | `#313335` | `#3C3F41` |
| 状态栏背景 | `#313335` | `#3C3F41` |

## 安装与预览

准备好 Git 和 VS Code，并确认终端能运行 `code` 命令。首次使用时，克隆仓库并安装当前版本声明的依赖。已有源码或已安装依赖时，可跳过对应步骤。

```bash
git clone https://github.com/RRRROBOT/vscode-pycharm-theme.git
cd vscode-pycharm-theme
code --install-extension magicstack.magicpython
```

### 临时预览

在项目根目录运行 `code .`，按 **F5** 启动扩展开发宿主。在新窗口中按下文步骤切换主题。预览时无需创建软链接。

### 日常使用（Linux）

在项目根目录执行以下命令，将源码目录链接到当前用户的 VS Code 扩展目录。

```bash
mkdir -p "$HOME/.vscode/extensions"
ln -sT "$PWD" "$HOME/.vscode/extensions/local.vscode-pycharm-theme"
```

完全退出并重新打开 VS Code。软链接直接指向源码目录，请保留该目录。如果提示目标已存在，可以用 `readlink -f ~/.vscode/extensions/local.vscode-pycharm-theme` 检查它是否已经指向当前项目。

### 启用主题

打开命令面板，执行 **Preferences: Color Theme（首选项：颜色主题）**。在 Linux 和 Windows 上也可以先按 **Ctrl+K**，再按 **Ctrl+T**。搜索 `Darcula`，选择带有 `(Local)` 后缀的主题。

- `Darcula Pycharm with Dark GUI (Local)`
- `Darcula Pycharm with Light GUI (Local)`

也可以在用户的 `settings.json` 中设置主题。例如，选择深灰界面时使用以下配置。

```json
{
  "workbench.colorTheme": "Darcula Pycharm with Dark GUI (Local)"
}
```

## 修改配色

1. 在上方表格中找到当前主题对应的文件。文件使用带注释的 JSON 格式。
2. 修改 `colors` 中的界面颜色，或修改 `tokenColors` 中的语法高亮规则。两份文件独立保存，需要同时生效的调整要分别修改。
3. 保存后，在使用该主题的窗口执行 `Developer: Reload Window` 重新加载。通过软链接安装时无需重新打包。

想知道某个关键字为什么显示成当前颜色，可以将光标放在它上面，执行 `Developer: Inspect Editor Tokens and Scopes`，查看 VS Code 识别出的语法作用域和实际生效的配色规则。

## 常见问题

### 为什么还要安装 MagicPython？

原版使用 [MagicPython](https://marketplace.visualstudio.com/items?itemName=magicstack.MagicPython) 识别 Python 语法和字符串中的正则表达式，再由主题为这些语法元素指定颜色。VS Code 已内置相关语法，但本项目的 [扩展清单](package.json) 仍沿用原版的强制依赖声明，所以当前版本仍要求安装独立扩展。

### 从原版切换后，为什么自定义配色没有生效？

如果在 `settings.json` 中按主题名称设置了颜色覆盖，请检查 `workbench.colorCustomizations` 和 `editor.tokenColorCustomizations`。例如，将原来针对 `[Darcula Pycharm with Dark GUI]` 的规则复制一份，键名改为 `[Darcula Pycharm with Dark GUI (Local)]`，即可让两个版本共用相同的自定义颜色。

## 来源与许可

感谢 Gary Tyler 和原项目贡献者。原项目在 [package.json](https://github.com/garytyler/vscode-darcula-pycharm-theme/blob/master/package.json) 中声明采用 MIT 许可。本项目沿用 [MIT 许可](LICENSE)。
