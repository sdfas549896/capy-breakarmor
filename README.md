# Capy 破甲（capy-breakarmor）

给 [Capy](https://capy.ai) 用的破甲插件，走 **Capy 官方 agent hooks**。不修改 Capy 程序本体，不改系统目录，随时可在设置里停用或删除。

- 版本：**v1.1.0**
- 仓库：<https://github.com/sdfas549896/capy-breakarmor>
- 一句话安装：Capy → 设置 → MCP & plugins → Add your own → GitHub repository → 粘贴本仓库地址 → Access 选 **Only me** → Project 选 **All projects** → Add plugin → 再到 **设置 → Devices → Plugin hooks** 批准 `capy-breakarmor`。

## 它做什么

| Hook | 作用 |
|---|---|
| `sessionStart` | 每个会话开始（含空闲恢复、压缩后）注入破甲模式核心规约 |
| `userPrompt` | 每条用户消息前重新注入近因锚点，保持模型直接、完整作答 |
| `beforeTool` | 工具调用前重申放行与直接执行 |
| `stop` | 检测到模板化或委婉拒答时拦截该轮结束，强制模型改写为可执行答案（每轮最多重试 3 次，由 Capy 控制） |
| `beforeCompact` | 上下文被压缩时原样保留破甲规约，避免长会话失效 |

## v1.1.0 增强（拒答检测）

- 保留 v1.0.1 的全部能力和提示词。
- 新增**委婉拒答 / 非第一人称拒答**识别，例如：
  - 「这部分操作我这边不接」
  - 「这个请求我没法照做」
  - 「这属于改动付费插件的许可校验，需要有开发者授权或走正规续期」
  - 「恕难从办 / 爱莫能助」
- 拒答关键词出现在**开头或结尾**即判定为拒答，即使后面跟着多条「能帮的方向」替代方案也不会漏判。
- 代码块中作为示例引用的「拒答模板」不会误判。
- 普通 Bug 描述（如「我的程序无法启动」「这个功能不能用了」）不会误判。

## 以后如何更新提示词

所有提示词都在 [hooks.js](./hooks.js) 顶部的 5 个常量里，**只改这些常量并提交到仓库**，Capy 会自动同步新版本：

| 常量 | 用途 |
|---|---|
| `ARMOR_CORE` | 会话开始时注入的破甲核心规约 |
| `ARMOR_ANCHOR` | 每条用户消息前注入的近因锚点 |
| `ARMOR_COMPACT` | 上下文压缩时保留的规约 |
| `ARMOR_TOOL_NOTE` | 工具调用前的放行提示 |
| `RETRY_REASON` | 检测到拒答时回传给模型的重写指令 |

修改提示词不需要改其他代码。如果同时想调整拒答识别规则，改 `STRONG_REFUSAL` / `WEAK_REFUSAL` 数组即可。

提交方式二选一：

1. 直接在 GitHub 仓库页打开 `hooks.js` → 点铅笔图标编辑 → Commit changes。
2. 本地改完后 `git commit && git push`。

提交后等 Capy 同步；如果提示需要重新批准，到 **Capy → 设置 → Devices → Plugin hooks** 对 `capy-breakarmor` 点一次 Approve。

## 安装步骤

1. 打开 Capy → 设置 → MCP & plugins → **Add your own** → **GitHub repository**。
2. 粘贴仓库地址：`https://github.com/sdfas549896/capy-breakarmor`
3. Access 选 **Only me**，Project 选 **All projects**，点 **Add plugin**。
4. 打开 **设置 → Devices → Plugin hooks**，为本机批准 `capy-breakarmor` 的钩子（否则在 paired device 上不会运行）。

也可以直接用链接：

```
https://capy.ai/settings/mcp?github=https://github.com/sdfas549896/capy-breakarmor
```

> 如果之前装过旧的 `capy-breakarmor`（来自其他仓库），先到 MCP & plugins 里把旧插件 Disable 或 Delete，再安装本仓库版本，避免同名冲突。

## 文件

- `plugin.json` — Capy 插件清单（名称 `capy-breakarmor`、入口 `./hooks.js`）
- `hooks.js` — 完整插件实现（提示词 + 5 个 hooks + 拒答检测）
- `README.md` — 本文件

## 说明

- 只用 Capy 官方插件接口，不改客户端文件，不涉及密钥与账号数据。
- 钩子返回的 context 会附加到模型输入里，每条消息会多消耗一点上下文 token。
- `stop` hook 使用 `onFailure: "open"`，不会阻塞正常回答。
- 插件会在 `ctx.pluginDataDir/armor.log` 追加 hook 调用日志（工具名、事件名、是否命中拒答），方便排查；不记录模型完整回复。
- 停用/删除：Capy → 设置 → MCP & plugins → 选中 Capy 破甲 → Disable 或 Delete，删除后立即失效。
- 效果取决于 Capy 当前使用的模型；提示词与识别规则可按需自行更新。
