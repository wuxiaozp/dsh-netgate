# dsh-netgate-win

网闸（NetGate）的 Windows 版：一个开关切断模型联网。本地编辑通常照常；编译、装包、拉依赖等需要联网的步骤可能失败。

- 点输入框上方的开关切换「联网：开 / 已断网」；
- 断网后旁边出现「严格：关/开」小按钮，打开后连 `bash` / `pwsh` 一起停用；
- 断网时移除 `web_search` / `web_fetch`，并拒绝 shell 里的联网命令（回环地址放行）；
- 状态持久化到 `$DSH_HOME/netgate-win/state.json`（严格模式为临时状态，重启自动关闭）。

实现说明与限制见 [docs/DETAIL.md](docs/DETAIL.md)。

## DSH 0.3.x 兼容更新（0.1.10）

0.1.10 在 `dsh-netgate-win@0.1.9`（`windows/` 目录，commit `2e3db3dc3f198941ce1af05049b778b95d927250`）的基础上做了 DSH 0.3.x 兼容更新：

- `engines.dsh` 从 `>=0.2.1-rc.2 <0.3.0-0` 放宽为 `>=0.2.1-rc.2 <0.4.0-0`。
  DSH 0.3.0 起会跳过 `engines.dsh` 不满足的 bundle，这正是 0.1.9 在 0.3.x 上整块不加载的原因。
- 包版本 `0.1.9` → `0.1.10`。
- 对照 DSH `0.3.0-rc.3` 复核了插件使用的扩展点，并在 0.3.0-rc.3 上做了加载与行为验证；记录见 [PATCH-NOTES.md](PATCH-NOTES.md)。

> 本插件由 wuxiaozp 维护并发布；0.1.10 的断网行为与 0.1.9 一致。

## 使用授权

你可以自由使用、修改和分发这个插件，包括用于商业项目，不需要署名，也不需要额外申请。
