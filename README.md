# dsh-computer-use-win-custom

上游 [dsh-computer-use-win](https://github.com/Yu-tao-Li/dsh-computer-use-win) `0.6.3` 的定制版：只改了两处行为，其余与上游一致（MIT 许可，见上游 LICENSE / THIRD_PARTY.md）。

1. **停止键二选一**：设置 → 电脑操作 → 停止操作，选 Esc（默认）或自定义快捷键，只有选中的那个能停。
2. **允许操作 DSH 自己的窗口**（默认关闭）：设置 → 电脑操作 → 输入权限。

详细说明与维护方式见 [CUSTOM.md](CUSTOM.md)，发布说明见 [Releases](https://github.com/MagicDuck55/dsh-computer-use-win-custom/releases)。

## 安装 / Install

```bash
dsh plugin add https://github.com/MagicDuck55/dsh-computer-use-win-custom/releases/download/v0.6.3-custom.1/dsh-computer-use-win-0.6.3.tgz
```

也可以在 DSH 的插件管理器里选“从 URL 安装”，粘贴上面的链接；或从 Releases 页下载 `dsh-computer-use-win-0.6.3.tgz` 手动安装。装好后重启 DSH。

> Custom build of dsh-computer-use-win 0.6.3 with one stop-key choice (Esc or a recorded shortcut) and an optional switch that allows input to DSH's own windows. See CUSTOM.md; install with the `dsh plugin add` line above, then restart DSH.
