# Ponytail 使用方法

> 2026-12-30 会话记录:面向使用者的操作指南。

## 一、安装(按工具选)

**Claude Code(最常用):**
```
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```
装完重开会话,自动生效,不用配置。

**Codex:**
```bash
codex plugin marketplace add DietrichGebert/ponytail
codex plugin add ponytail@ponytail
```
然后在 `/hooks` 里信任它的两个生命周期 hook。

**其他工具(Cursor、Copilot、OpenCode、Gemini CLI、Windsurf 等):**
不用装插件,把仓库里的 `AGENTS.md` 复制到项目根目录即可(会被当作规则文件自动加载)。各工具具体步骤见 [INSTALL.md](../INSTALL.md)。

## 二、日常使用(基本不用管)

装完后**每个会话自动开启**,默认 full 级别。正常提需求即可,AI 会自己变"懒":少写代码、先复用现有的、不乱加依赖。

| 你输入 | 效果 |
|---|---|
| `/ponytail lite` | 变轻:只做你要求的,更小的方案口头提一句让你选 |
| `/ponytail ultra` | 变狠:连需求本身都质疑,先反驳不该做的部分 |
| `/ponytail off` 或说 "stop ponytail" | 关掉 |
| `/ponytail` | 重新打开,或报告当前级别 |
| `/ponytail default lite` | 把 lite 设为以后新会话的默认级别 |

每个回复末尾它都会带一两行"我跳过了什么、有什么风险"——固定风格。

## 三、实用命令(按需手动调)

| 命令 | 干什么 | 什么时候用 |
|---|---|---|
| `/ponytail-review` | 审查当前改动:bug、安全、漏测试、该删的代码 | 提交前 |
| `/ponytail-audit` | 整个仓库体检,按严重度排序 | 接手老项目时 |
| `/ponytail-debt` | 列出所有 `shortcut:` 注释,生成技术债清单 | 定期还债 |
| `/ponytail-task-to-pr` | 给一个任务/issue,自动开分支、写代码写测试、开 PR,再让"新评审员"审查修复循环到没有问题 | 完整交付一个功能 |
| `/ponytail-help` | 命令速查 | 忘了的时候 |

## 四、可选项

- **状态带**:Claude Code 里提示符上方显示成本/token/复用率,`/ponytail band off` 隐藏(详见 [band-panel.md](band-panel.md))。
- **历史导入**:`/ponytail band import` 把过去的历史会话统计进本地看板。
- 不需要配置文件;可选 `~/.config/ponytail/config.json` 设默认级别,或环境变量 `PONYTAIL_DEFAULT_MODE`。

## 最小上手路径

装插件 → 正常干活 → 觉得 AI 又写多了就说 `/ponytail ultra` → 提交前跑一次 `/ponytail-review`。

## 注意

review / task-to-pr 这类命令会真实跑测试、推分支、在 GitHub 上发评论,别在不想公开的仓库里乱调。
