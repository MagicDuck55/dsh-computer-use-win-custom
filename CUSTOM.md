# dsh-computer-use-win · 本地定制版 / Custom build

这是 [Yu-tao-Li/dsh-computer-use-win](https://github.com/Yu-tao-Li/dsh-computer-use-win) **0.6.3** 的定制版：只改了两处行为，其余与上游一致。上游的 MIT 许可与第三方声明见 `LICENSE`、`THIRD_PARTY.md`；README 里的截图链接指向上游仓库。

## 与上游 0.6.3 的差别

1. **停止键二选一**（设置 → 电脑操作 → 停止操作）
   选 `Esc`（默认）或 `自定义快捷键`，只有选中的那个能停下当前这一轮。上游是“Esc 始终有效 + 额外自定义键”。
   - 旧配置里存过自定义快捷键的，会把它当作选中的停止键（此时 Esc 不再停止）；想改回只按 Esc，选中 Esc 再保存。
   - 浮窗提示条上的键帽只显示当前选中的那一个键。
   - 选自定义时必须有快捷键才能保存；同一轮的浮窗锁定键不能与停止键相同。

2. **允许操作 DSH 自己的窗口**（设置 → 电脑操作 → 输入权限，默认关闭）
   打开后 agent 可以点击和输入 DSH 自己的窗口，包括审批弹窗——也就是把“不能替你点同意”这道防线交给模型，只在需要 agent 驱动 DSH 界面时才打开。后端自身、接管助手，以及 Windows 完整性级别更高的目标始终拒绝。

## 安装到另一台设备

先装好 DSH（Desktop 或 dsh web），然后在 DSH 里安装本插件：

**方式 A：发布包的 tgz（推荐）**

在 GitHub 本仓库的 **Releases** 页下载 `dsh-computer-use-win-0.6.3.tgz`，或直接用它的链接安装：

```
dsh plugin add <本仓库 Releases 里的 tgz 链接>
```

在 DSH Desktop 里也可以用插件管理器的“从 URL 安装”，填同一个链接。

**方式 B：直接安装本仓库的 GitHub 地址**

```
dsh plugin add https://github.com/<owner>/<repo>
```

安装后重启 DSH（Desktop：托盘图标 → 退出 → 重新打开），设置 → 电脑操作 里就能看到上面两个设置。

## 维护与重新编译

- 本次改动涉及：`mcp/settings-schema.mjs`、`mcp/settings.mjs`、`mcp/dsh-plugin.mjs`、`mcp/takeover.mjs`、`mcp/client.js`、`scripts/windows-takeover.cs`、`scripts/windows-uia.ps1`、`scripts/native/manifest.json`，以及 README/CHANGELOG。
- `scripts/native/wcu-takeover-netfx.dll` 是按 `scripts/windows-takeover.cs` 重新编译的，`manifest.json` 里的 `sourceHash`/`sha256` 必须与源码和 DLL 一致。不一致时插件会自动回退到“用源码现场编译”（功能一样，首次启动慢一点），不会装坏。
- 上游发布新版本后，把上游改动合并回来，再按上面的文件重做这两处即可；也可以对照本仓库与上游同版本 tag 的 diff。

## 英文摘要 / English summary

A custom build of dsh-computer-use-win 0.6.3 with two changes: (1) the stop key is a single choice — Esc (default) or a recorded shortcut, not Esc plus an extra key; (2) an **Input access → Allow input to DSH's own windows** switch (off by default) that lets the agent drive DSH's own UI, approval dialogs included, with the backend, the takeover helper and elevated targets still refused. Everything else is upstream 0.6.3, MIT-licensed.
