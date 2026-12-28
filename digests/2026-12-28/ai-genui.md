# 生成式 UI 生态日报 2026-12-28

> Issues: 12 | PRs: 66 | 覆盖项目: 4 个 | 生成时间: 2026-12-28 05:21 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告

**数据基准日：2026-12-28 ｜ 覆盖项目：a2ui、OpenUI、CopilotKit、json-render**
**数据口径说明**：以下数据均为过去 24 小时增量（非存量）；热度分析受原始数据评论字段缺失影响，以更新活跃度与交叉引用为代理指标。

---

## 一、生态全景

生成式 UI 生态整体进入**“稳定化与互操作收敛”阶段**：三个活跃项目的社区诉求高度一致地聚焦于规格一致性、渲染器/框架对齐与异步竞态修复，而非新功能扩张，这是典型的成熟期信号。同时，所有活跃项目呈现同构瓶颈——**合计 59 条待合并 PR、零版本发布**，维护者评审带宽已成为生态级约束，社区甚至开始自发补位（OpenUI #2119 的发布就绪快照）。协议层面出现明确渗透信号：CopilotKit 正将 A2UI 注入与 MCP Apps host 收编进核心，a2ui 则强制推进 v0.9→v1.0 迁移，agent↔UI 之间的协议层正从“各自定义”走向“互通互认”。

---

## 二、各项目活跃度对比

| 项目 | Issues 更新 | PR 更新 | 待合并 PR | 今日 Release | 关键事件 |
|---|---|---|---|---|---|
| **a2ui** | 2（新增 Bug） | 33（30 待合并 / 3 关闭） | 30 | 无 | 唯一实质修复 #4397 落地（34 天长跑）；高危数据缺陷 #5022 无 fix PR |
| **OpenUI** | 9（7 活跃 / 2 关闭） | 9（7 待合并 / 2 关闭） | 7 | 无 | sailorworks 单日 4 个 bug→fix 闭环；#2119 披露 30 个可干净合入的 PR |
| **CopilotKit** | 1（新增 Bug） | 24（22 待合并 / 2 关闭） | 22 | 无 | 9 个 bug 全部当日附带修复 PR；文档 stack 最早已挂 7 周 |
| **json-render** | 0 | 0 | 0 | 无 | 过去 24h 无活动（单日数据不足以判断维护状态） |

**要点**：所有项目当日均无发布；三家活跃项目的共同形态是“社区高产出、合并低吞吐”。

---

## 三、共同关注的功能方向

1. **跨渲染器 / 跨框架一致性**——三个项目最集中的共性诉求。a2ui 修复 Flutter/SwiftUI/web_core 三端行为偏差（#5025/#5026、#4984）；CopilotKit 推进 Vue/Angular/RN 与 React 对齐（#8947、#8924 的“调用路径无关 generative UI”）；OpenUI 对 react-headless 做生产化打磨。
2. **异步竞态与状态管理加固**——头号稳定性缺陷来源。a2ui 的 Python RPC 生命周期竞态（#4988/#4989）、OpenUI react-headless 单日暴露 3 个竞态/消息串线 bug（#2111/#2112/#2114）、CopilotKit 的工具结果跨轮配对错误（#8952）与重复调用丢失（#8949）。
3. **流式 Markdown 解析的边界正确性**——a2ui（Text caption 原样显示 Markdown，#5025）、OpenUI（Telegram 词内下划线误判斜体，#2113）、CopilotKit（混合围栏误闭合，#8954）。三家用户均在真实输出场景踩中边缘 case。
4. **输入校验与 DSL 严格性**——OpenUI 的 `parseFloat` 校验绕过（#2106）、CopilotKit 的正则 `$` 锚点绕过（#8957）、a2ui 的 Express PATH token ASCII-only 导致非 ASCII 键静默丢弃（#5022，数据完整性级缺陷）。
5. **“文档/规格—实现”漂移治理**——a2ui 的版本字符串漂移（#5027）与不可编译的 README 示例（#4976）、CopilotKit 挂起 7 周的文档重构 stack、OpenUI 的 CLI onboarding 摩擦（GitHub/git/TTY 硬依赖）。

---

## 四、差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术路线 |
|---|---|---|---|
| **a2ui** | Agent-UI 协议本身：Express 表达语言、v1.0 基础目录、conformance 测试 | 协议实现方、多端团队（Flutter/SwiftUI/Web） | 规格驱动开发，重一致性验证；v0.9 退役进入 CI 强制阶段 |
| **OpenUI** | 端到端生成式 UI 工作流：CLI + lang-core DSL + intelligent-ui + channels | 个人开发者、coding agent | 本地优先、DSL 驱动；CLI 正为无人值守 agent 环境降门槛 |
| **CopilotKit** | 全栈 agent 前端框架：多框架 SDK + TS/Python runtime + 自托管网关 | 生产团队、企业自托管部署 | React/Vue/Angular/RN 全覆盖 + MCP/A2A 生态集成，工程纵深最大 |
| **json-render** | JSON 驱动 UI 渲染（Vercel Labs） | —（数据不足） | 待观察 |

**生态分工**：三者实际覆盖三个抽象层级——a2ui 做**协议与一致性层**，CopilotKit 做**框架与集成层**，OpenUI 做**DSL 与本地工作流层**，互补大于竞争。值得注意 CopilotKit #8354（A2UI 后端注入）正在打通前两者，协议层与框架层出现融合迹象。

---

## 五、社区热度与成熟度

- **外部贡献能量最高：OpenUI**。单日出现“当日报告→当日修复”成对闭环（sailorworks 4 组），贡献者自发构建发布快照补位缺失的里程碑机制；但发版闸门 #2078 已挂 4 天。
- **贡献广度最大：CopilotKit**。20 条展示 PR 中 11 条来自 7 位外部贡献者，修复质量精确到正则锚点与索引偏移级别，Issue TTR < 24h；但 22 条待合并与 7 周 doc stack 显示维护带宽与社区产出严重不匹配。
- **用户工程化程度最深：a2ui**。用户逐字对照 v1.0 规格测试三渲染器的 Unicode/Markdown 边界并当日提交修复，反馈结构属“规格漂移而非能力缺失”的成熟期特征；但 30 条 PR 积压与 #4397 的 34 天评审长跑构成贡献者留存风险。
- **成熟度排序（基于当日信号）**：a2ui（规格冻结、旧版退役）＞ CopilotKit（规模化扩张阵痛期）＞ OpenUI（react-headless 生产化快跑）＞ json-render（未知）。
- **共同点**：全部处于“高社区产出、低合并吞吐”状态，全部零发布。

---

## 六、值得关注的趋势信号

1. **协议互操作进入实质落地期**。CopilotKit 的 A2UI 注入（#8354）与 MCP Apps 收编 core（#8821，破坏性变更），叠加 a2ui 的 v0.9→v1.0 强制迁移，表明 agent↔UI 协议层正在标准化。**对开发者的参考**：选型时优先考虑具备协议兼容能力的框架，避免锁死在私有渲染协议上。

2. **Coding agent 正成为工具链的“一等用户”**。OpenUI 被关闭的两个 CLI PR（无 git 环境、无 TTY 登录）与 CopilotKit 的路径无关性诉求（#8924）共同指向：工具链需为无人值守 agent 环境重新设计——非交互登录、可编程错误返回、行为与调用入口解耦。这是生成式 UI 独有的新设计约束。

3. **生成式 UI 进入生产化加固期**。竞态串线、重试风暴（CopilotKit #8686：无效 key 每天约 11.2 万次 403、持续两个月）、流式边缘 case 等分布式系统级缺陷已取代功能缺失成为主要痛点。fail-fast、可观测性、路径无关行为正在成为生产准入门槛；引入前应对异步取消、并发选择等边界做专项验证。

4. **规格与一致性测试成为信任锚**。a2ui 用户自发对照规格逐项验证、conformance 类 PR 批量涌入（#4991–#4995）；OpenUI 社区自行验证“30 个 PR 可干净合入”。多端生态下，conformance 套件与跨渲染器测试能力将直接决定协议型项目的采用率。

5. **维护带宽是选型的核心风险变量**。三个活跃项目合计 59 条待合并 PR、零发布、均无 milestone 机制。**对决策者**：评估生成式 UI 项目时，应将“发版节奏与评审吞吐”列为与功能同等重要的指标——积压超过一周即会出现 rebase 成本与贡献者流失（a2ui 已现 34 天前兆）；OpenUI 若一周内无合并+发版批次，30 个可合并 PR 的窗口红利将开始衰减。json-render 的静默亦提示：对小型项目需以更长的时间窗口确认维护状态，单日数据不足以下结论。

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报
**日期：2026-12-28** | 数据来源：github.com/a2ui-project/a2ui

---

## 1. 今日速览

过去 24 小时项目呈现"高流入、低落地"的状态：**33 条 PR 更新（30 条待合并、3 条关闭）、2 条新增 Bug Issue、0 个新版本发布**。今日唯一落地的实质性代码变更是 #4397（web_core 格式化缓存上限修复），其余 30 条待合并 PR 中约 10 条为高质量功能/稳定性修复，均在等待评审。社区响应方面有一个亮点：贡献者 jukebox 当日报告 #5025 并当日提交修复 PR #5026，Bug→Fix 周期不足 24 小时。整体评估：**社区活跃度高，但合并吞吐是当前瓶颈，修复持续积压且无新版本触达用户，发布节奏处于停滞状态**。

---

## 2. 项目进展

今日关闭 3 条 PR，功能性净推进有限：

- **[PR #4397](https://redirect.github.com/a2ui-project/a2ui/pull/4397) fix(web_core): bound the number and currency formatter caches** —— 今日唯一实质性代码修复落地。该 PR 自 2026-11-24 开启、历时 34 天后关闭，修复 `numberFormatCache`、`currencyFormatCache`、`currencyCodeFormatCache` 三处永不淘汰的缓存（响应 Issue #2298），消除了 web_core 长会话场景下的内存泄漏隐患。属于 `typescript / core sdk` 组件的稳定性收益。
- **[PR #4971](https://redirect.github.com/a2ui-project/a2ui/pull/4971) 与 [PR #4974](https://redirect.github.com/a2ui-project/a2ui/pull/4974)** —— 均为 dependabot 依赖 PR，今日关闭，推测被今日新建的 [PR #5028](https://redirect.github.com/a2ui-project/a2ui/pull/5028)（zod 跨 10 目录升级）与 [PR #5029](https://redirect.github.com/a2ui-project/a2ui/pull/5029)（npm-security 组 6 包升级，含 hono 4.12.25→4.13.26、@​opennextjs/cloudflare 等）取代。

**整体推进评估**：若 30 条待合并 PR 完成评审，将集中解决 Python agent RPC 生命周期竞态、eval 正确性、SwiftUI 图标渲染、跨渲染器 Markdown 一致性等一批问题——项目处于"修复蓄水期"，进展潜力大于今日实际落地量。

---

## 3. 社区热点

> ⚠️ 数据说明：本数据集未包含评论数字段（显示为 undefined），👍 反应均为 0，故以**更新活跃度与交叉引用关系**作为热度代理指标。

- **[Issue #5025](https://redirect.github.com/a2ui-project/a2ui/issues/5025) → [PR #5026](https://redirect.github.com/a2ui-project/a2ui/pull/5026)**：Bug 与修复同日成对出现，是今日最完整的社区贡献闭环。**背后诉求**：用户以 v1.0 基础目录规格为准绳检验三个渲染器（Flutter / SwiftUI / web_core）的行为一致性——规格保真是核心期待。
- **[PR #4397](https://redirect.github.com/a2ui-project/a2ui/pull/4397)**：34 天长跑后落地，反映社区对内存泄漏类稳定性问题的持续关注（源头 [Issue #2298](https://redirect.github.com/a2ui-project/a2ui/issues/2298)）。
- **[PR #4976](https://redirect.github.com/a2ui-project/a2ui/pull/4976) docs(react): fix the v1.0 custom component example**（12-24 提出、今日更新）：README 示例复制进真实项目即无法编译，指向"文档即代码"的质量诉求。
- **[PR #4981](https://redirect.github.com/a2ui-project/a2ui/pull/4981) docs(macros)**：补全 Macro 术语表并重写 Using Macros 指南（关联 [#4595](https://redirect.github.com/a2ui-project/a2ui/issues/4595)）。

**洞察**：当前社区诉求集中在**规格保真、渲染器对齐、开箱即用的 DX** 三点，而非新功能扩张——这是一个进入稳定化阶段的健康信号。

---

## 4. Bug 与稳定性

今日新增 2 条 Bug Issue（均 `needs-triage`，暂无评论），按严重程度排列：

| 严重度 | Issue | 概述 | 修复状态 |
|---|---|---|---|
| 🔴 高 | [#5022](https://redirect.github.com/a2ui-project/a2ui/issues/5022) | Express 的 `PATH` token 仍为 ASCII-only（`'$' [a-zA-Z0-9_/]*`），而 #3394 已允许映射键含任意 UAX31 字母 → **含非 ASCII 键（如中日文键）的数据路径赋值被静默丢弃**，属数据完整性缺陷 | ⚠️ 暂无 fix PR |
| 🟡 中 | [#5025](https://redirect.github.com/a2ui-project/a2ui/issues/5025) | web_core 的 `Text` caption 变体原样显示 Markdown 语法，Flutter/SwiftUI 均正常渲染，违反 v1.0 基础目录中"Text.text 支持简单 Markdown、无变体例外"的规格 | ✅ 同日修复 PR [#5026](https://redirect.github.com/a2ui-project/a2ui/pull/5026) |

**关联稳定性动态**：

- **协议/文档漂移**：[PR #5027](https://redirect.github.com/a2ui-project/a2ui/pull/5027) 修复 a2ui_agent 拒绝 `version="v1.0"` 的问题（线上协议值为 `"1.0"`，文档写 `"v1.0"`，触发 39 条误导性校验错误），修复已就绪待审。
- **今日已落地**：[#4397](https://redirect.github.com/a2ui-project/a2ui/pull/4397) 修复格式化缓存无限增长（内存泄漏）。
- **待评审修复批次**（12-25 由 OmShiv 提出，共 10 条）：[#4984](https://redirect.github.com/a2ui-project/a2ui/pull/4984) SwiftUI 以 `m` 开头的命名图标（mail/menu 等）被误解析为 SVG 路径致渲染空白（fixes [#4979](https://redirect.github.com/a2ui-project/a2ui/issues/4979)）；[#4988](https://redirect.github.com/a2ui-project/a2ui/pull/4988) / [#4989](https://redirect.github.com/a2ui-project/a2ui/pull/4989) Python RPC 调用生命周期竞态（晚到回调/排队回复污染新调用）；[#4994](https://redirect.github.com/a2ui-project/a2ui/pull/4994) 同步 RPC 中异步渲染器错误被 `asyncio.run` 错误掩盖；[#4985](https://redirect.github.com/a2ui-project/a2ui/pull/4985) Python 中 `1↔True` 变更不触发数据绑定更新；[#4990](https://redirect.github.com/a2ui-project/a2ui/pull/4990) 反编译 Direct JSON 多数组未分块致解析失败；eval 正确性三连 [#4992](https://redirect.github.com/a2ui-project/a2ui/pull/4992)（裁判重复裁决）、[#4993](https://redirect.github.com/a2ui-project/a2ui/pull/4993)（并行 ADK 响应 tool call ID 错配）、[#4995](https://redirect.github.com/a2ui-project/a2ui/pull/4995)（绑定检查数组下标与键转义）；conformance [#4991](https://redirect.github.com/a2ui-project/a2ui/pull/4991)（端到端比较无法察觉组件嵌套结构变化）。

---

## 5. 功能请求与路线图信号

今日**无新增功能请求**（2 条 Issue 均为 Bug）。路线图信号来自 PR 动向：

- **宏正式化**：[#4981](https://redirect.github.com/a2ui-project/a2ui/pull/4981) 补全术语表并重写指南（关联 #4595）→ 宏正走向一等公民文档化。
- **v0.9 退役推进**：[#4949](https://redirect.github.com/a2ui-project/a2ui/pull/4949) 拟在 CI 中禁止新增 `<a2ui-v09-surface>` 引用（承接 #4861 引入的 deprecated alias）→ v0.9→v1.0 迁移进入强制执行阶段。
- **Express 语言收敛期**：[#5022](https://redirect.github.com/a2ui-project/a2ui/issues/5022)（Unicode 键）与 [#5027](https://redirect.github.com/a2ui-project/a2ui/pull/5027)（版本字符串）表明 Express 语法与协议正在抓紧稳定。
- **跨渲染器对齐**是持续主题（#5025/#5026、#4984）。

**下一版本候选预测**：[#5026](https://redirect.github.com/a2ui-project/a2ui/pull/5026)、[#5027](https://redirect.github.com/a2ui-project/a2ui/pull/5027)、[#4984](https://redirect.github.com/a2ui-project/a2ui/pull/4984) 及 OmShiv 修复批次大概率随下次 release 释出，关键变量是评审速度。

---

## 6. 用户反馈摘要

> ⚠️ 说明：今日数据集无 Issues/PRs 评论，以下基于 Issue/PR 正文提炼。

- **jukebox**（[#5025](https://redirect.github.com/a2ui-project/a2ui/issues/5025)、[#5022](https://redirect.github.com/a2ui-project/a2ui/issues/5022)、修复 PR [#5026](https://redirect.github.com/a2ui-project/a2ui/pull/5026)）：逐字对照 v1.0 规格与三个渲染器实现，主动测试 Unicode 与 Markdown 边界——典型的"规格驱动型"重度用户。积极信号：发现缺陷后当日自行提交修复，用户满意度正在转化为代码贡献。
- **curtiskrygier**（[PR #5027](https://redirect.github.com/a2ui-project/a2ui/pull/5027)）：按文档写 `version="v1.0"` 得到 39 条不相关的校验错误，错误信息完全不指向真实原因——onboarding 阶段的诊断摩擦。
- **greglum**（[PR #4976](https://redirect.github.com/a2ui-project/a2ui/pull/4976)）：React 自定义组件 README 示例复制即编译失败——文档可用性是现实痛点。

**总体画像**：用户群体偏工程化、测试深入（Unicode、Markdown、版本字符串等边界），痛点集中在**实现-规格漂移**与**文档-代码漂移**，而非核心能力缺失。这是成熟期项目的典型反馈结构。

---

## 7. 待处理积压

- **PR 评审积压（当前主要瓶颈）**：30 条待合并，多数标注 `needs-triage`。最老的功能性开放 PR：[#4949](https://redirect.github.com/a2ui-project/a2ui/pull/4949)（12-22，CI 守卫，已等 6 天）；[#4976](https://redirect.github.com/a2ui-project/a2ui/pull/4976) 与 [#4981](https://redirect.github.com/a2ui-project/a2ui/pull/4981)（12-24，文档改进，4 天）；**OmShiv 的 10 条修复批次（12-25，3 天）尚无评审迹象**。
- **Issue 分诊**：[#5022](https://redirect.github.com/a2ui-project/a2ui/issues/5022) 属数据丢失类缺陷且无 fix PR，建议优先分诊评估影响面；[#5025](https://redirect.github.com/a2ui-project/a2ui/issues/5025) 已有修复 PR，可快速走查合并以形成闭环。
- **历史延迟样本**：[#4397](https://redirect.github.com/a2ui-project/a2ui/pull/4397) 从开启到关闭历时 34 天（11-24 → 12-28），提示外部贡献者修复的评审周期偏长，可能影响贡献者留存。
- **发布节奏**：修复持续累积但无 release，建议维护者评估 cut 版本时机，让 #4397 等已落地修复尽快触达用户。

---

**数据说明**：本日报基于过去 24 小时数据（33 条 PR 更新中展示评论数最多的 20 条，其余 13 条未在数据集中详列）；数据集未区分 PR 的 merged/closed 细分状态；评论数字段缺失，热度分析以更新时间与交叉引用为代理指标。

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目动态日报

**日期：2026-12-28 ｜ 仓库：[thesysdev/openui](https://github.com/thesysdev/openui)**

---

## 1. 今日速览

过去 24 小时项目保持高活跃度：Issues 更新 9 条（新开/活跃 7，关闭 2），PR 更新 9 条（待合并 7，关闭 2），无新版本发布。最显著的特征是社区贡献者 **sailorworks 单日提交 4 份 bug 修复 PR**（#2115–#2118），与当天报告的 4 个 bug issue 一一对应，形成罕见的“当日报告→当日修复”闭环。社区成员 synergiator 发布的[发布就绪快照 #2119](https://redirect.github.com/thesysdev/openui/issues/2119) 显示 **30 个 open PR 可干净合入 main**，合并/发版已成为当前最明确的社区诉求。整体健康度良好：无效 issue 被快速清理，真实 bug 的修复响应率 5/6；主要瓶颈在**维护者评审与合并环节**，而非社区产出。

---

## 2. 项目进展

今日 **2 个 PR 被关闭**（数据未标注是否合并，按 CLOSED 状态处理），但均为 CLI 方向：

- [#2103](https://redirect.github.com/thesysdev/openui/pull/2103) `feat(cli): create projects without GitHub or git, and fix sign-in and Ctrl+C reporting` — 已关闭。尝试解除 `openui create` 对 GitHub/git 的硬依赖，附带登录与上报修复。
- [#2108](https://redirect.github.com/thesysdev/openui/pull/2108) `fix(cli): allow local sign-in without a TTY and offer a fresh link on timeout` — 已关闭。解决本地 coding agent 无 TTY 时被 `generate-api-key` 阻塞的问题。

**净推进评估**：当日无 PR 合入，代码主线未前进；但待合并队列质量很高——7 个 open PR 中 5 个为 bug 修复，其中 4 个已明确声明 closes 对应 issue（#2110、#2115、#2116、#2117、#2118）。结合 #2119 的快照（30 个 PR 可合并），一旦维护者启动评审合并，可形成一次覆盖面很大的修复批次。另有两个自动化 chore PR 在今日有更新：[#2063](https://redirect.github.com/thesysdev/openui/pull/2063)（模板/示例依赖刷新）与 [#2078](https://redirect.github.com/thesysdev/openui/pull/2078)（Changesets 版本 PR，合并即发布 npm）。

---

## 3. 社区热点

| 条目 | 评论数 | 主题 |
|---|---|---|
| [#2119 Release-readiness snapshot: 30 open PRs merge cleanly on main](https://redirect.github.com/thesysdev/openui/issues/2119) | 2 | 发布流程 |
| [#2084 [intelligent-ui] @​Each inside Svg 渲染为独立 160px 画布](https://redirect.github.com/thesysdev/openui/issues/2084) | 2 | 渲染 bug |
| [#2106 lang-core 校验器接受尾部垃圾输入](https://redirect.github.com/thesysdev/openui/issues/2106) | 2 | 校验正确性 |

**诉求分析**：

- **#2119 是今日最重要的信号**。作者在无 milestone 机制可用的前提下，自行完成了非 draft、可合并、build 绿灯的 PR 队列快照，明确表述“这是供维护者评审的输入”。这反映出：① 社区有强烈的发版期待；② 项目缺少里程碑/发布计划机制，维护节奏不透明，社区只能自发补位。
- **#2084 与 #2106** 均有实质讨论且快速吸引了修复 PR（#2110 已关联 #2106），显示社区对核心库正确性问题响应积极。

---

## 4. Bug 与稳定性

按严重程度排列（6 个真实 bug，5 个已有配套 fix PR）：

| 严重度 | Issue | 描述 | Fix PR | 状态 |
|---|---|---|---|---|
| 🔴 高 | [#2114](https://redirect.github.com/thesysdev/openui/issues/2114) | react-headless：首条消息发送期间取消 run，仍会劫持 `selectedThreadId`，且 `finally` 清掉新 run 的 `_abortController`，导致**下一个 run 无法停止** | [#2118](https://redirect.github.com/thesysdev/openui/pull/2118) | 待合并 |
| 🔴 高 | [#2112](https://redirect.github.com/thesysdev/openui/issues/2112) | react-headless：慢线程 A 的 `getMessages` 结果覆盖后选线程 B，**消息串线显示**（竞态） | [#2116](https://redirect.github.com/thesysdev/openui/pull/2116) | 待合并 |
| 🟠 中 | [#2111](https://redirect.github.com/thesysdev/openui/issues/2111) | react-headless：`restStorage` 对 cursor/thread id 不做 URL 编码，含 `+`/`&`/`/` 的参数到达服务端时已变形 | [#2115](https://redirect.github.com/thesysdev/openui/pull/2115) | 待合并 |
| 🟠 中 | [#2106](https://redirect.github.com/thesysdev/openui/issues/2106) | lang-core：`numeric/min/max` 经 `parseFloat` 接受 `"12abc"`、`"Infinity"`、`"0x10"` 等输入，**校验可被部分绕过** | [#2110](https://redirect.github.com/thesysdev/openui/pull/2110) | 待合并（含回归测试 + changeset） |
| 🟠 中 | [#2084](https://redirect.github.com/thesysdev/openui/issues/2084) | intelligent-ui：`Svg` 中 `@Each` 生成的线条渲染到独立 160px 画布，脱离主坐标系并下推后续内容 | 无 | ❗ 仅讨论，无 fix PR |
| 🟡 低 | [#2113](https://redirect.github.com/thesysdev/openui/issues/2113) | channels/Telegram：`_(.+?)_` 正则把词内下划线（`MAX_RETRIES`、`first_name`）误判为斜体，与 CommonMark 行为不一致 | [#2117](https://redirect.github.com/thesysdev/openui/pull/2117) | 待合并 |

**稳定性评估**：react-headless 包今日集中暴露 3 个状态管理/竞态类缺陷（#2111/#2112/#2114），属于同一集群，说明该包在异步取消、并发选择等边界场景上需要一轮系统性加固——好消息是修复已全部就绪。**唯一无修复方案的是 #2084**，建议优先跟进。

---

## 5. 功能请求与路线图信号

今日无新增正式 feature request issue，功能信号主要来自 PR 与流程层面：

- **CLI 降门槛需求（来自已关闭的 #2103 / #2108）**：无 GitHub/git 环境、无 TTY 的 agent 环境、登录超时重试——均指向“让本地 coding agent 顺畅使用 OpenUI CLI”这一方向。两个 PR 被关闭但需求真实存在，若维护者给出改写意见，**大概率以新 PR 形式回归**。
- **发版信号明确**：[#2078](https://redirect.github.com/thesysdev/openui/pull/2078) Changesets 版本 PR 已挂起 4 天，合并即自动发布 npm；叠加 #2119 的 30-PR 可合并快照，**下一版本极可能是一次聚合多个 react-headless/lang-core 修复的 patch 批次发布**。
- **react-headless 生产化趋势**：单日 4 个精确到行级原因的 bug 报告+修复，表明该包正在被真实生产场景使用并快速打磨，可能成为下一阶段的核心迭代对象。

---

## 6. 用户反馈摘要

基于 issue/PR 描述可提炼的用户声音（评论正文未提供，以下为推断，置信度中等）：

- **CLI 使用摩擦是反复出现的痛点**：GitHub 不可达导致 `create` 直接失败、git 未安装即中断、无 TTY 环境登录被阻塞、超时后不知如何重启——使用者场景集中在**自动化/agent 环境**而非纯人工终端。
- **Telegram bot 开发者**（#2113）：bot 回复中天然大量出现 `MAX_RETRIES`、`first_name` 类标识符，格式化 bug 直接影响真实 bot 输出质量。
- **流程反馈**（#2119，synergiator）：项目缺少 milestone/发布计划机制，贡献者无法判断自己的 PR 何时被评审，只能手工构建快照。
- **进阶用法出现**（#2084）：用户在 intelligent-ui 中组合 `Svg` + `@Each` 做批量图形生成，说明 DSL 能力被用于实际的生成式 UI 场景。
- **社区卫生良好**：两条无效/灌水 issue（[#2094](https://redirect.github.com/thesysdev/openui/issues/2094)、[#2109](https://redirect.github.com/thesysdev/openui/issues/2109)）均在当日被关闭，triage 响应及时。

---

## 7. 待处理积压

提醒维护者关注以下积压项：

1. **发版闸门**：[#2078](https://redirect.github.com/thesysdev/openui/pull/2078)（version packages）自 12-24 挂起，是 npm 发布的唯一阻塞点；建议优先评审。
2. **评审积压**：#2119 证实 **30 个非 draft、可合并、build 绿灯的 PR** 等待处理，且项目无 milestone 机制管理优先级——建议至少建立发布批次计划或响应 #2119 中社区的流程建议。
3. **陈旧 chore PR**：[#2063](https://redirect.github.com/thesysdev/openui/pull/2063)（模板/示例依赖刷新）已开 6 天，lockfile 会随时间继续漂移，宜尽快合入或重跑。
4. **无修复方案的 bug**：[#2084](https://redirect.github.com/thesysdev/openui/issues/2084)（Svg + @​Each 渲染错位）自 12-25 开启，有讨论但无 fix PR，是今日唯一未被认领的真实缺陷。
5. **贡献者关系**：#2103、#2108 两个高质量 CLI PR 被关闭，建议公开关闭理由（拒绝/要求重构/被替代），避免挫伤活跃贡献者（尤其 #2108 作者 zahlekhan 同日提交）。
6. **今日 5 个待合并修复 PR**（#2110、#2115–#2118）全部是高针对性、声明 closes 对应 issue 的修复，评审成本低、收益明确，适合作为第一批合并对象。

---

**健康度小结**：社区侧产出旺盛且质量高（bug→修复当日闭环、自发 triage），无效内容清理及时；风险集中在维护者带宽——合并停滞 1 天影响有限，但若持续超过一周，30 个可合并 PR 的积压将开始造成 rebase 成本与贡献者流失。**建议行动：本周内完成一次合并+发版批次（#2078 + 5 个修复 PR），并回应 #2119 的流程建议。**

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目动态日报

**日期**：2026-12-28 ｜ **仓库**：[CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 一、今日速览

过去 24 小时项目 PR 侧较为活跃：共 24 条 PR 更新（22 条待合并、2 条已合并/关闭），Issue 侧平静，仅 1 条新开 Bug 报告且当日即获修复 PR，无新版本发布。今日活跃呈现明显的"贡献者驱动修复潮"特征：展示的 20 条 PR 中有 11 条来自 tylerslaton 之外的 7 位外部贡献者，且多数为带精确复现的定向修复。项目健康度评估为**中等偏活跃**——修复管线密度高、社区工程质量好，但吞吐存在瓶颈：22 条 PR 滞留待合并，其中一组文档类 PR 最早已挂约 7 周，核心改进尚未通过 Release 触达用户。无破坏性事故，回归风险集中在 Python SDK v2 与 channels 消息规范化两条链路。

---

## 二、项目进展

**今日合并/关闭：2 条 PR**（数据仅可见其中 1 条，另一条未进入展示列表）

- [#8777](https://redirect.github.com/CopilotKit/CopilotKit/pull/8777) `fix(shared, react-native)`: 修复混合 accept 列表（如 `"image/*,*/*"`）中 `*/*` 条目失效导致 React Native 附件选择器误拒文件的问题。创建于 12-11，状态为 CLOSED。

**待合并管线（22 条）的三大主线：**

1. **文档体系重构**——tylerslaton 的串联 stack（约 9 条），覆盖 Vue/Angular/React Native/React SPA 独立 quickstart（[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)）、搜索排序（[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)）、MAF/A2UI 注入（[#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354)）等；
2. **稳定性修复批量**——Python SDK、Vue、runtime、channels 的 8 条修复（详见第四节）；
3. **架构演进**——[#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821) 将 MCP Apps host 移入 core（带 `!` 破坏性标记）。

**整体判断**：今日"净推进"有限（可见关闭仅 1 条），但管线储备充足。若批量合并，下一版本将是一次**稳定性 + 文档 + MCP 架构**三合一的较大更新。

---

## 三、社区热点

> ⚠️ 数据说明：原始数据中 PR 评论数与 👍 反应数缺失（undefined/0），无法精确按评论量排序。以下按更新活跃度与话题影响面识别热点。

- **[Issue #8954](https://redirect.github.com/CopilotKit/CopilotKit/issues/8954)** —— 今日唯一正式 Issue，也是唯一有评论记录的条目（1 条）。作者 tony-aikit 在 `main` 上以精确 commit hash 复现流式 markdown 围栏误闭合问题，并当日提交修复 PR [#8955](https://redirect.github.com/CopilotKit/CopilotKit/pull/8955)，形成"报告+修复"完整闭环。
- **[PR #8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821)** —— 今日架构影响力最大的待审 PR：MCP Apps host 收编进 core，React/Vue/Angular 三端共享集成，同时移除独立包并调整 release 配置，涉及破坏性变更。
- **[PR #8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686)** —— 运维叙事最强：某自托管 runtime 以占位符 key 连接 Intelligence 网关，403 被拒后仍每天重试约 **11.2 万次、持续两个月**，直接指向生产环境的资源浪费与 fail-fast 缺失。
- **文档 stack 头部 [PR #8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)** 及其依赖系列持续更新，显示维护者在等待整批评审而非逐条合并。

**背后诉求分析**：社区对两类能力有明确期待——① 多框架（Vue/Angular/RN）与 React 的**一致性对齐**；② 自托管部署的**可运维性**（明确降级、快速失败）。

---

## 四、Bug 与稳定性

今日共识别 9 个 Bug，**全部已附带修复 PR**，按严重程度排列：

| 严重度 | 问题 | 说明 | 修复 PR |
|---|---|---|---|
| 🔴 高 | [#8956](https://redirect.github.com/CopilotKit/CopilotKit/pull/8956) Python SDK v2 路由遮蔽 | execute 路由正则未锚定，遮蔽 `agent/<name>/state` 端点 | ✅ #8956 |
| 🔴 高 | [#8952](https://redirect.github.com/CopilotKit/CopilotKit/pull/8952) 工具结果跨轮配对错误 | Provider 复用 `call_0` 类 ID 时结果丢失/重复（LangChain/CrewAI 双转换器） | ✅ #8952 |
| 🔴 高 | [#8953](https://redirect.github.com/CopilotKit/CopilotKit/pull/8953) 混合附件资产引用错位 | channels 中非媒体附件/失败拉取与已水合媒体混排时，持久化引用错位 | ✅ #8953 |
| 🔴 高 | [#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686) runtime 无效 key 重试风暴 | 每天 ~112k 次 403 握手，持续两个月，需 fail-fast + 降级运行 | ✅ #8686 |
| 🟡 中 | [#8954](https://redirect.github.com/CopilotKit/CopilotKit/issues/8954) markdown 围栏误闭合（唯一正式 Issue） | 消息中同时存在已闭合 \`\`\` 与未闭合 `~~~` 时，用首个而非实际开放的围栏标记闭合 | ✅ [#8955](https://redirect.github.com/CopilotKit/CopilotKit/pull/8955) |
| 🟡 中 | [#8949](https://redirect.github.com/CopilotKit/CopilotKit/pull/8949) 前端工具重复调用被丢弃 | 同一轮回复中第二次 tool call 静默丢失（sdk-js + sdk-python） | ✅ #8949 |
| 🟡 中 | [#8947](https://redirect.github.com/CopilotKit/CopilotKit/pull/8947) Vue 前端工具迁移残留 | agent 变更时工具被重复看到或组件卸载后残留 | ✅ #8947 |
| 🟡 中 | [#8924](https://redirect.github.com/CopilotKit/CopilotKit/pull/8924) 直接 `runAgent()` 不渲染 generative UI | `onAgentRunStarted` 仅在 CopilotChat 路径触发 | ✅ #8924 |
| 🟢 低 | [#8957](https://redirect.github.com/CopilotKit/CopilotKit/pull/8957) Action/Agent 名称校验漏洞 | Python `re.match` 的 `$` 锚点允许尾随换行绕过校验 | ✅ #8957 |

**稳定性观察**：今日 9 个 Bug 中 8 个由贡献者以"复现+修复"形式直接提交，仅 1 个走正式 Issue 流程（且当日有修复）。回归高度集中在 **Python SDK v2 的路由/ID 处理**与 **channels 的消息规范化**，建议在下次发布前对这两条链路做集中回归测试。

---

## 五、功能请求与路线图信号

今日**无正式功能请求 Issue**，路线图信号全部来自待合并 PR。下一版本大概率包含：

1. **MCP Apps 官方内建**（[#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821)，破坏性变更）：独立渲染器包移除，三框架共享 host——发布时需配套迁移说明；
2. **Python / MAF 生态深化**：A2UI 后端自动注入（[#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354)）+ FastAPI 路由、ID 配对、名称校验三连修复（[#8956](https://redirect.github.com/CopilotKit/CopilotKit/pull/8956)、[#8952](https://redirect.github.com/CopilotKit/CopilotKit/pull/8952)、[#8957](https://redirect.github.com/CopilotKit/CopilotKit/pull/8957)）；
3. **多框架文档完备化**：Vue/Angular/React Native/React SPA 每组合均有真实 quickstart（[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)）；
4. **生成式 UI 路径无关性**：直接 `agent.runAgent()` 也触发渲染（[#8924](https://redirect.github.com/CopilotKit/CopilotKit/pull/8924)）。

**纳入判断依据**：上述 PR 均在今日保持活跃更新，多项为既有用户反馈的定向修复，合并意愿明确；其中 #8821 与文档 stack 因评审滞后，实际落地时间存在不确定性。

---

## 六、用户反馈摘要

提炼自今日 Issue 正文与 PR 描述（PR 评论数据缺失）：

- **流式渲染健壮性是生产级诉求**：tony-aikit 能在 `main` 上以 commit 级精度复现 mixed-fence 渲染 Bug，说明用户将 CopilotKit 用于生产聊天流式输出，对边缘 markdown 场景的容错要求高；
- **自托管可运维性痛点明确**：jpr5 的报告揭示占位符 key（`ck_dummy_*`）与真实 key（`cpk-*`）形态差异未被识别，导致两个月的重试风暴——用户期望"无效配置快速失败 + 明确降级运行"；
- **API 一致性是隐性契约**：ykakade 指出 generative UI 在 `CopilotChat` 与直接 `runAgent()` 两条路径行为不一致，反映用户期待框架行为与调用入口无关；
- **Vue 生态短板集中暴露**：[#8382](https://redirect.github.com/CopilotKit/CopilotKit/pull/8382)、[#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456)、[#8947](https://redirect.github.com/CopilotKit/CopilotKit/pull/8947) 三条 Vue 相关修复同日活跃，显示 Vue 用户在工具注册、示例文档上遇到的对齐问题多于 React；
- **正面信号**：多位贡献者（bdprk、abhiramshaji-cyber、Zlongyang 等）的修复描述精确到正则锚点、索引偏移级别，并主动致谢维护者、表达后续协作意愿——社区工程文化与贡献体验良好。

---

## 七、待处理积压

提醒维护者关注以下滞后项：

- **📚 文档串联 stack（最早已挂 48 天，约 7 周）**：[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)（11-10）、[#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354)（11-11）、[#8382](https://redirect.github.com/CopilotKit/CopilotKit/pull/8382)（11-12）、[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)（11-17）、[#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456)（11-17）、[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)（11-19）、[#8543](https://redirect.github.com/CopilotKit/CopilotKit/pull/8543)（11-23），另含明确标注 do-not-merge 的预览 PR [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483)。堆叠依赖导致无法独立合并，评审滞后使与 `main` 的冲突与漂移风险持续放大，**建议尽快给出合并顺序或拆分方案**。
- **[#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686)**（挂起 21 天）：runtime 重试风暴修复，涉及真实生产成本（11.2 万次/天），建议优先评审；
- **[#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821)**（挂起 13 天）：破坏性架构变更，滞留越久与 main 漂移越大，且阻塞 MCP Apps 后续工作；
- **Issue 侧无积压**：今日唯一 Issue 为昨日新建且已附修复 PR，响应及时（TTR < 24h）。

---

**日报小结**：CopilotKit 今日呈现"高贡献质量 + 低合并吞吐"的形态——修复管线密度和社区参与度是明显亮点，但 22 条待合并 PR 与 7 周文档 stack 提示评审带宽已成为当前瓶颈；建议下一动作聚焦批量评审与一次稳定性向的 Release。

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*