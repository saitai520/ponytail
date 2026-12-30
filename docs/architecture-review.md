# Ponytail 架构评审

> 2026-12-30 会话记录:基于对核心代码(SKILL.md、全部 hook、OpenCode/pi 插件、band 四模块、benchmark 框架)的实际阅读。

## 1. 系统判定

这不是一个应用,是**一个内容资产(52 行 prompt)+ 一个集成框架**。核心逻辑(SKILL.md)与执行者(agent)完全解耦,仓库内全部代码都不含业务规则,只承担三类职责:**注入(injection)、状态(state)、度量(measurement)**。评审重点:内容与宿主的耦合点在哪里、状态一致性如何保证、演化成本压在哪个模块上。

## 2. 组件分解与依赖方向

```
                ┌─────────────────────────────┐
                │  内容层(无代码)              │
                │  skills/*/SKILL.md ← 唯一事实源 │
                └──────────┬──────────────────┘
                           │ 只读(ponytail-instructions.js 读取并按模式过滤)
                ┌──────────▼──────────────────┐
                │  共享内核                    │
                │  ponytail-instructions.js   │ ← prompt 构建(纯函数)
                │  ponytail-config.js         │ ← 配置解析 + 原子状态读写
                │  ponytail-runtime.js        │ ← 宿主识别 + 输出方言
                └──────┬───────────┬──────────┘
                       │           │
          ┌────────────▼──┐   ┌────▼──────────────┐
          │ 控制流:hooks/ │   │ 观测流:hooks/band/ │
          │ activate      │   │ metrics/ledger/    │
          │ mode-tracker  │   │ threads/register   │
          │ subagent      │   │ band-import        │
          │ map           │   └────┬──────────────┘
          └────┬──────────┘        │
               │                   │ 写
        ┌──────▼───────────────────▼──────┐
        │ 状态层:纯文件系统                  │
        │ flag 文件 / CSV ledger / config.json │
        └─────────────────────────────────┘
```

依赖方向**单向向心**:hooks → 共享内核 → SKILL.md(数据),hooks → 文件系统(状态)。共享内核不反向依赖任何 hook,band 只写文件不读 hook 状态。这条性质保证:**任何宿主适配层可以单独死掉,不影响其他宿主**。

唯一违反单向性的点:`ponytail-mode-tracker.js` 直接 `spawn` band-import(detached)——控制流对观测流有一个调用边,是两堆代码间唯一的横向耦合。

## 3. 关键控制流(一次会话的生命周期)

```
SessionStart ──► activate
                  ├─ 读默认模式(env > config.json > 'full')
                  ├─ compact 触发时:读 flag 保留现场,否则重置   ← 上下文压缩不丢模式
                  ├─ 注入 prompt(按模式过滤 SKILL.md)
                  ├─ 子进程跑 map(3s 超时,失败即丢)            ← fail-open
                  └─ statusline 自检/自修复(复制脚本到配置目录,避开版本化缓存目录被删 #1032)

UserPromptSubmit ──► mode-tracker
                  ├─ 解析 /ponytail [level|default|band]
                  ├─ 写 flag:按项目 SHA-256 哈希隔离(#662/#809)
                  └─ 切级时对无 SessionStart 能力的宿主补发全量规则集(Codex/Cursor/Qoder)

Task spawn ──► subagent:每次子代理单独注入(SessionStart 不传导 #252)
```

两个设计点:

1. **compact 处理**(ponytail-activate.js:180-194):压缩重放 SessionStart,按默认模式激活会覆盖用户已切换的模式。读 stdin 的 `source` 区分"新会话"与"压缩重放"。
2. **模式一致性模型是弱一致**:同 repo 多会话共享一个 flag,last write wins(代码注释自己承认,#662)。架构上这是正确的取舍——模式是会话级偏好,不需要更强的一致性,代价被明示。

## 4. 核心架构决策与代价(ADR 式)

**ADR-1:prompt 单源,代码零业务规则。**
收益:改行为 = 改 Markdown,不发版。代价:`filterSkillBodyForMode` 用正则约定(表格行/引号示例行标记模式)做内容裁剪——SKILL.md 的写作格式变成了契约,格式漂移会静默改变注入内容。缓解:tests/ 有覆盖,但契约没有 schema。**判定:正确,需在 SKILL.md 顶部注明格式约束。**

**ADR-2:宿主识别靠环境变量嗅探,输出走方言表。**
全仓库复杂度最高的模块(ponytail-runtime.js)。判定链排除式(Copilot→Codex→Qoder→CodeBuddy→Cursor→默认 Claude),新宿主 = 插一个新 if——**O(n) 分支演化,不是 O(1) 插件注册**。且嗅探信号是宿主私有行为(Cursor 只在一处设 `CURSOR_VERSION`),故障模式是**静默错方言**。**判定:当下正确,是第一演化风险点;升级路径是声明式能力协商,但生态不提供,只能等。**

**ADR-3:hook 契约 = fail-open + 永不阻塞。**
所有 hook:stdin 错误→降级、1s 兜底定时器(必须 ref'd,否则 Windows 上永不触发 #790)、正则 ReDoS 用 vm 超时隔离(#658)。从真实事故(#443/#790)提炼的横切契约。代价:每个 hook 背着同一套 stdin/timeout 样板(三处近似复制),没有抽公共启动器。

**ADR-4:状态 = flag 文件 + CSV,无进程、无数据库。**
收益:零运维、安装即用。代价转嫁到并发控制,而他们真的做了:ponytail-config.js 读 flag 用 `O_NOFOLLOW`+fstat 双校验(防 TOCTOU 符号链接攻击)、写配置 temp+rename 原子发布、硬链接检测拒绝替换、Windows ACL 保留;ledger.js 有跨进程写锁(含 PID 复用防护——比对进程启动时间而非仅 kill(pid,0))。**防御密度对"一个模式开关"超配,但对"运行在用户机器、多进程并发、可能被恶意路径影响"的场景必要。判定:正确,防御集中在真正的信任边界。**

**ADR-5:度量用 regex 提取符号定义**(map 和 metrics 共享同一套 `definitionRules`)。
收益:零依赖、20 种语言一个数组。代价:精度与语言演化绑定。关键在于**每处都留了 `shortcut:` 注释给出升级触发条件**(tree-sitter),且有 `/ponytail-debt` 收账机制——债务被登记,不是被遗忘。**判定:教科书级的自觉债务。**

**ADR-6:证明体系(benchmarks)与产品同库。**
arms 对照(baseline/caveman/yagni/"Be brief"/Concise)、确定性评分器 + 自校验的 LLM judge(judge 先用参考对验证,校不过则弃权)、`--rescore` 免二次 API 开销。解决纯 prompt 产品最大的架构难题:**没有类型系统、没有编译器,如何回归?答案是把对照实验做成 CI。判定:仓库真正的护城河。**

## 5. 风险清单(按架构影响排序)

| # | 风险 | 位置 | 影响模式 |
|---|---|---|---|
| R1 | 宿主私有行为做识别信号(Cursor/Copilot 环境变量),宿主升级→静默错方言 | ponytail-runtime.js | 全部非原生宿主,故障不可见 |
| R2 | band-import 解析 Claude Desktop/CLI 私有 transcript 格式(~1900 行),无版本协商 | ponytail-band-import.js | board 数据断裂,最脆的单点 |
| R3 | SKILL.md 的 Markdown 格式是 filter 的隐式契约 | ponytail-instructions.js:11-41 | 改文档 = 改行为,无 schema 防护 |
| R4 | map 用正则解析 8 种语言家族,无解析器 | ponytail-map.js | 已登记债务,影响提示质量非正确性 |
| R5 | 模式 flag 同 repo 多会话 last-write-wins | ponytail-activate.js:49-57 | 已登记债务;两个终端模式互踩 |
| R6 | 三个 hook 复制同一套 stdin/timeout/fail-open 样板 | activate/mode-tracker/subagent | 修一个 bug 要修三处(#790 实际发生过) |

R1/R2 同一根因:**产品深度依赖宿主未承诺的行为**。这是寄生式集成架构无法根治的固有风险,只能靠缩短"宿主发版→插件适配"的响应时间管理。

## 6. 结论

边界清晰、债务自觉、防御到位的小型架构,质量远超代码量给人的预期:

- 分解正确:内容/内核/控制流/观测流/状态五层,依赖单向向心;
- 最难的三个问题(宿主方言、文件系统并发、hook 永不阻塞)都有事故背书的工程答案;
- 所有已知取舍以 `shortcut:` + issue 编号登记,有收账机制——**没有无主之债**;
- 弱点集中:对宿主私有行为的依赖(R1/R2),宿主发版节奏 = 本项目的事故节奏。

唯一改进建议:**为 hook 公共生命周期(stdin→parse→timeout→exit)抽一个 30 行启动器**,消掉 R6——#790 那类 bug 已在三个文件里各修一遍,第四次大概率还会发生。
