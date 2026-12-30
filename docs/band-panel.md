# Band 面板:功能说明与代码位置

> 2026-12-30 会话记录:band 面板按钮功能 + 源码位置。

## 面板按钮(四个)

| 按钮 | 干什么 | 点了会发生什么 |
|---|---|---|
| **Review** | 审查当前的代码改动 | 等于输入 `/ponytail-review`:AI 读取未提交改动,找 bug、安全问题、漏测试,给一份按严重度排序的报告 |
| **Audit** | 给整个仓库做体检 | 等于输入 `/ponytail-audit`:AI 通读项目,列出所有问题(bug、安全洞、性能、该删的代码),从最要命的排起 |
| **Board** | 打开本地看板 | 浏览器打开一个本地网页,显示所有会话统计:总花费、token、每个项目的 agent 工作时长、最近的会话记录 |
| **Details** | 展开/收起面板详情 | 切换显示模式:展开后显示成本、上一轮花费、平均花费、token 数、复用率、测试状态;再点缩回一行 |

最常用的是 **Review**(提交前点一下);**Board** 适合看"这个月 AI 帮我干了多少活、花了多少钱"。

## 显示位置

- **终端 / Claude Code 桌面 App**:提示符上方。
- **VS Code 聊天侧栏**:不显示(README 明确的限制);规则注入和 `/ponytail` 命令不受影响。

## 代码位置

```
hooks/
├── claude-band.json          ← 入口声明:modules 指向 ./band/register.tsx
└── band/
    ├── register.tsx          ← 面板本体(630 行)★ 一个标准的 mod
    ├── metrics.ts            ← 统计计算(成本、token、复用率)
    ├── rows.mjs / navigation.mjs / definition-search.mjs
    ├── types.d.ts            ← 状态契约($.state 的类型声明)
    ├── board.ts              ← 看板页(board)的生成
    ├── threads.js / ledger.js ← 会话数据解析 + 跨进程账本
    └── logo.ts               ← logo 矢量图
```

它是一个标准的 Claude Code mod:

| mod 概念 | ponytail 的实现 |
|---|---|
| `hooks.json` 声明模块 | hooks/claude-band.json:`"modules": ["./band/register.tsx"]` |
| `export const register` | hooks/band/register.tsx:313 |
| 挂在输入框上方 | hooks/band/register.tsx:489:`on('ui.render', { component: 'AbovePrompt' }, ...)` |
| `$.ui.resolve(e)` 拿组件 | 同行:`const { Box, Text, Button } = $.ui.resolve(e)` |
| `atom` 状态 + 类型契约 | band 状态 + hooks/band/types.d.ts |
| 按钮交互 | `setLevel`(切级别)、`review`/`audit`(跑审查)、`board`(开看板)、`copy`(复制为 Markdown) |

两个值得借鉴的细节:

1. **多插件共存**(register.tsx:491-494):先 `await next(e)` 看别的 mod 是否也画 AbovePrompt,有就把对方的画在自己下面,而不是替换。
2. **隐藏开关**:`/ponytail band off` 写一个 flag 文件,渲染钩子开头查 `bandHidden($)`,隐藏时 `return next(e)` 把位置还给别人。

看板(board)数据来自 `~/.config/ponytail/band/` 的 CSV。
