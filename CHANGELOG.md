# Changelog

## 0.4.0 — 2026-12-14

- 支持 DSH 0.3.x：`engines.dsh` 从 `>=0.2.1-rc.2 <0.3.0-0` 放宽到 `>=0.2.1-rc.2 <0.4.0-0`。
  DSH 0.3.0 起会直接跳过版本不匹配的 bundle，表现为插件整块不加载（胶囊、面板都不出现）。
  已装 0.3.1 的用户升级 DSH 后就是这个现象。
- 修复 0.3 的工具列表读取：`tools.view(scope)` 与 `restrictableNames` 已移除，改为按
  `tools.names(scope).restrictable` / `tools.visible(scope)` 读取；0.2.x 宿主仍回退到 `view()`。
  这一条不改的话，即使放开了 `engines`，关闭联网时 `web_search` / `web_fetch` 也不会被移除。
- `restrict({ deny })` 不再依赖「可限制名单」预过滤：0.3 起 `deny` 可以点名尚未注册的工具。
- 修复联网开启时仍注册一次空 `deny` 限制的问题。
- 自检（`$DSH_HOME/dsh-go/web-toggle.selftest`）同步改用新 API。

## 0.3.1 — 2026-11-19

- 面板版本号改为读取 `package.json`，不再写死。
- 去掉“写代码不受影响”的绝对说法：本地编辑照常，编译/装包等联网步骤可能失败。

## 0.3.0 — 2026-11-18

- 状态条点按改为打开控制面板（底部弹出），新对话、未发消息时也能开关联网与严格模式。

## 0.2.0 — 2026-11-17

- 严格模式改为**关闭联网后才出现的按钮**；开启后连 bash 与手机 shell 一并停用。
- 面板版本号更新为 0.2.0。

## 0.1.0 — 2026-11-17

首个公开发布（基础版）。

- 输入框上方状态条 + 「网闸 · 基础版」面板，一键开关联网。
- 关闭时：`web_search` / `web_fetch` 移出工具列表。
- 关闭时：执行前守卫拒绝明显的联网命令与模型发起的网页打开。
- 关闭时：`/usr/local/bin/bash` 注入 `netguard.so`，bash 及其子进程的非回环
  `connect()` / `sendto()` 返回 `ECONNREFUSED`（写进脚本同样生效）。
- 严格模式：关闭联网时连 bash 与手机 shell 一并停用。
- 断网锁文件：`$DSH_HOME/dsh-go/netguard.lock`；可用 `DSH_NETGUARD_LOCK` 覆盖。
- `netguard.so` 预编译 arm64；提供 `netguard/build.sh` 供其它架构重编。
