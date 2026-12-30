# Claude Code 面板与 Mod 修改方法

> 2026-12-30 会话记录:Claude Code 聊天侧栏是什么、如何通过 mod 修改它的界面。

## Claude Code 聊天侧栏是什么

VS Code 侧栏里的 Claude Code 面板本质是**把一个完整的编程 agent 嵌进了 VS Code**,不只是聊天窗口:

1. **带编辑器上下文**:能看到工作区、选中的代码、打开的文件、git 状态——可以直接说"帮我改这个函数"而不用复制粘贴。
2. **真正动手干活**:读写文件(以 diff 形式呈现,可审查)、跑终端命令、搜索代码库、派子代理并行工作。
3. **操作经同意**:写文件、跑命令默认弹权限确认,可选允许一次/一直允许。

## 修改面板的方法

面板本身不能直接改,但可以通过一个 **mod**(hooks 模块)往界面各位置添加自己的内容。不是 VS Code 扩展那种改 UI 的方式,而是 Claude Code 自己的插件引擎:写一个 hooks 模块,声明"在哪个界面位置画什么"。

### 能改哪些位置

| 你想要的 | 机制 |
|---|---|
| 聊天旁边加一个常驻面板(侧栏、实时视图) | `$.ui.open({ id, title })` 打开 Pane,由 `ui.render` hook 画内容 |
| 提示符上方加一行信息(band 就是这么做的) | `ui.render` hook 挂在 `AbovePrompt` 组件上 |
| 工具调用行下面加卡片 | `ui.render` hook 挂在 `ToolUse` 上 |
| 桌面版右键菜单项 | `ui.render` hook 挂在 `ContextMenu` 上 |
| 改主题颜色/外观 | `$.theme.set()` |
| 状态栏文字、toast | `$.ui.status()` / `$.ui.toast()` |
| 拦截/修改工具调用、改系统提示词、加斜杠命令 | `tool.call` / `prompt.compose` hook、`$.command.register()` |

### 写一个 mod 的最小结构

三个文件,放在 `~/.claude/dev-mods/<名字>/`:

```
my-panel/
├── .claude-plugin/plugin.json   # { "name": "...", "version": "0.1.0", "description": "..." }
├── hooks/hooks.json             # { "modules": ["./register.tsx"] }
└── hooks/register.tsx           # 模块本体:注册事件 + JSX 画界面
```

`register.tsx` 骨架(一个 Pane 面板):

```tsx
import type { Register } from 'claude-code'

export const register: Register = (on, options) => {
  const $ = options

  // 引擎每次要画这个面板时,问你画什么
  on('ui.render', { component: 'Pane', requestId: 'my-panel' }, ($, e) => {
    const { Box, Text } = $.ui.resolve(e)   // 按当前表面(vscode/terminal/desktop)返回组件表
    return (
      <Box gap={1} flexDirection="column">
        <Text>面板内容,JSX 写法,和 React 类似</Text>
      </Box>
    )
  })
}
```

三个关键概念:

- `on(事件, 匹配器, 钩子)` —— 订阅引擎事件;不调 `next(e)` 就是你接管,调了就把控制权传下去
- `$` —— 引擎接口:`$.ui`(面板/状态栏/toast)、`$.state`(会话状态)、`$.fs`、`$.process` 等,名词+方法
- `$.ui.resolve(e)` —— 按当前界面表面(vscode/terminal/desktop)返回那套组件(`Box`、`Text`、`Button`、`Progress`…),同一份代码跨端可用

### 保存后自动启用

文件一写入 `dev-mods` 目录,引擎监视到它,弹出询问:"是否启用本会话写入的 mods?" 同后面板立即加载;**之后每次改动保存即热重载**。拒绝过的话,用 `claude --plugin-dir <mod目录>` 启动也能加载。

### 校验和类型检查

```bash
claude plugin validate ~/.claude/dev-mods/my-panel   # 引擎会拒绝什么,提前告诉你
claude plugin test ~/.claude/dev-mods/my-panel       # 跑 *.test.ts 测试
```

模块加载过一次后,`<mod>/.claude-plugin/types/` 下生成完整类型文件(`claude-code/index.d.ts`,约 1.4 万行:所有事件、`$` 的每个方法、每个组件的 props),配好 tsconfig 可 `tsc` 检查、IDE 补全。

### 有状态的面板

变化的值(计数、列表)用 `atom(initial)` 创建、`update($, atom, fn)` 修改,写入自动触发重绘;这时加第四个文件 `types/index.d.ts` 声明状态形状,plugin.json 里指 `"types": "./types/index.d.ts"`。

### 参考材料

- plugin-authoring 技能的 examples/ 目录:面板、band、右键菜单、主题、工具拦截,每个都是能直接加载的完整模块
- 本仓库 hooks/band/register.tsx:真实的大型范例,详见 [band-panel.md](band-panel.md)
- API 细节 grep 类型文件,如找面板搜 `Pane: {`

## 安全提示

mod 运行在你的会话进程里,能拦截工具调用——只装自己看得懂代码的 mod,装别人的先读 hooks 源码。
