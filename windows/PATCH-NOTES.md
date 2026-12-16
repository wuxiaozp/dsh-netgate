# dsh-netgate-win 0.1.10 — DSH 0.3.x 兼容改写记录

## 上游基准

- 仓库：<https://github.com/wuxiaozp/dsh-netgate>
- 子目录：`windows/`
- 提交：`2e3db3dc3f198941ce1af05049b778b95d927250`（插件市场索引里为 `dsh-netgate-win@0.1.9` 钉住的提交）
- 下载的源码快照：`dsh-netgate-2e3db3dc.zip`（41,962 字节，SHA-256
  `af024b7012443c04231c90fe8bdcf349bb273a7f27dc6ca9ac86786beba1f419`）
- 下载后与当时本机的 `Documents\dsh-plugins\dsh-netgate-win`（0.1.9）做了逐文件
  SHA-256 比较，11 个文件完全一致。

## 为什么 0.1.9 在 DSH 0.3.x 上不加载

`package.json` 原声明：`engines.dsh: ">=0.2.1-rc.2 <0.3.0-0"`。DSH 0.3.0 起会跳过
`engines.dsh` 不满足的 bundle。用本机安装的 `@deepseek-ai/dsh-app-boot` 中
DSH 自己使用的 `evaluatePluginCompatibility()` 对 0.1.9 的清单求值，运行时
`0.3.0-rc.3` 下得到：

```js
{
  name: 'dsh-netgate-win',
  version: '0.1.9',
  runtimeVersion: '0.3.0-rc.3',
  requirements: { 'engines.dsh': '>=0.2.1-rc.2 <0.3.0-0' },
  exempted: false
}
```

DSH 的检查调用的是 `semver.satisfies(runtime, range, { includePrerelease: true })`，
所以新范围可以按预发布版本正常匹配。

## 改了什么

| 文件 | 改动 |
|---|---|
| `package.json` | `version` `0.1.9` → `0.1.10`；`engines.dsh` → `>=0.2.1-rc.2 <0.4.0-0`；描述补充“DSH 0.3.x 兼容改写版”和更准确的本地/联网步骤说明 |
| `README.md` | 补上 DSH 0.3.x 兼容说明与来源声明 |
| `examples/market-index.example.json` | 示例中的版本、`engines.dsh` 与包保持一致 |
| `PATCH-NOTES.md` | 本文件（新增） |
| `index.js`、`client.js` | **未改动**：复核 0.3.0-rc.3 的 API 后确认原实现仍可用（见下），实测通过 |

**没有**使用版本豁免（version exemption）：是把包自己声明的范围改对，不是让 DSH 冒险加载。

### 为什么运行代码不用改

0.1.9 没有调用 DSH 0.3 删掉的 `tools.view(scope)` / `restrictableNames`（那是作者手机端
0.3.1 插件遇到的问题）。Windows 版用的是：

- `ctx.tools.guard(guard)`，`guard(exec)` 里的 `exec.name` / `exec.arguments`；0.3.0-rc.3 的
  `ToolExecution` / `ToolGuard` 仍是这个形状。
- `agent.ctx.tools.restrict({ deny: [...] })`；0.3.0-rc.3 的 `restrict` 仍接受，并且
  文档明确 `deny` 可以命名“当前尚未提供的工具”，限制会在 agent 继承的工具上生效。
- `agent/created` / `agent/disposed`（载荷仍是 `{ agent }`）与 `ctx.agents.list()`。
- `ctx.systemPrompt.section({ name, order, text })`。
- `ctx.webServer.register({ kind: 'exact', path, handler })`，默认仍要求已认证；浏览器同源
  `fetch` 走现有的登录 Cookie。
- 客户端 `window.__ModuleLoader__.load({ id, factory })`、`ctx.slots.inject(...)` /
  `ctx.slots.register(...)`；`conversation.input.dock` 在 0.3.0-rc.3 里仍是
  `kind: 'list'` 的会话槽位。

代码依据来自安装目录里 0.3.0-rc.3 的 `dsh-tools`、`dsh-agent`、`dsh-system-prompt`、
`dsh-host-webserver`、`dsh-client-ui-conversation` 与 `dsh-client-ui-slots` 的 README / 源码，
以及 `docs/upgrade-guide` 的各版本迁移说明。

## 0.3.0-rc.3 实测记录

环境：Windows，运行中的 DSH 为 `0.3.0-rc.3`（`cordis_inspect` 的 Runtime.getVersion 返回值）。
通过 `plugin_manager install_bundle` 从本地目录安装，结果 `application: "applied"`，
`warnings: []`，安装版本 `0.1.10`。

1. **清单兼容检查**：改写后的清单交给 DSH 的 `evaluatePluginCompatibility()` 返回
   `undefined`（无不满足要求）。
2. **Host 与客户端都加载**：profile 的 `dsh.profile.bundles` 出现 `dsh-netgate-win`；
   `cordis_inspect` 的 Client `Slots.listSubTree` 显示 `conversation.input.dock` 的
   occupants 里有 `id: "netgate-win-status"`、`order: 5`、`active: true`。
3. **界面出现开关**：输入框上方显示「联网：开 · 点关」。
4. **切换断网**（点界面开关）：状态条变成「联网：已断网 · 点开」并出现「严格：关」；
   `cordis_inspect` 的 Host `Tool.listTools` 结果里不再有 `web_search` / `web_fetch`，
   其它工具仍在。
5. **命令守卫**：断网时调用 pwsh 执行
   `curl.exe --max-time 2 http://192.0.2.1/`，在执行前被拒绝，返回
   `Error: 联网已关闭（网闸 · Windows 版）：该命令看起来会访问网络，已被拒绝。（命中：非回环地址）`。
   同一状态下 `Write-Output "netgate-offline-local-command-allowed"` 正常输出。
6. **严格模式**（点「严格：关」变成「严格：开」后）：连 `Write-Output "strict-mode-should-block-this"`
   也被拒绝：`Error: 联网已关闭且已开启严格模式（网闸 · Windows 版）：本会话不允许执行 shell 命令。`
7. **恢复**：关掉严格、再点主开关恢复「联网：开 · 点关」；`web_search` / `web_fetch`
   工具声明自动回来，`curl.exe --version` 不再被守卫拦截；`$DSH_HOME/netgate-win/state.json`
   为 `{"offline": false}`（测试前的状态也是 `false`，已复原）。

## 没有单独验证的部分

- 没有在 DSH 0.2.x 上重跑本次改写版；范围保留了原下限是基于上述 API 复核与手机端 0.4.0
  同时声明 0.2.x/0.3.x 的先例。本次实际运行验证的是 0.3.0-rc.3。
- 没有重启应用做冷启动测试；“断网后新建的子代理”没有单独创建验证，走的是本次已验证的
  同一个 `restrictAgent()`。持久化文件位置与写入行为保持上游设计。
- 以上是本地兼容改写与验证，不涉及把改写版发布到任何公共索引或注册表。
