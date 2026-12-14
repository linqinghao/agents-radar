# 生成式 UI 生态日报 2026-12-14

> Issues: 22 | PRs: 59 | 覆盖项目: 4 个 | 生成时间: 2026-12-14 13:06 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告

**日期：** 2026-12-14 ｜ **覆盖项目：** a2ui、OpenUI、json-render、CopilotKit ｜ **数据窗口：** 过去 24 小时

---

## 1. 生态全景

四个项目当日合计产生 **81 条社区动态，但零 Release**，动态结构以修复驱动为主，生态整体处于**稳定性收敛期**而非功能扩张期。社区贡献质量普遍较高（多数 Bug 报告附复现步骤、根因分析与同日 fix PR），但除 OpenUI 外，其余三家合并吞吐均接近零，**"入口宽、出口窄"、维护者评审带宽不足**成为跨项目的共性瓶颈。值得注意的信号是：LLM 输出的防御性处理（畸形 spec 容错、流式语义一致性、prompt 幻觉）在同日出现在三个项目的动态中，标志着生态关注点正从“能渲染”转向“**可控渲染**"。版本节奏上，a2ui 的 v1.0 冲刺与 OpenUI 的 Changesets 发版酝酿，预示近期将有一波含破坏性变更的集中落地。

---

## 2. 各项目活跃度对比

| 项目 | 24h 总动态 | Issue 新增/活跃 | Issue 关闭 | PR 新增/更新 | PR 合并/关闭 | 待合并 PR | Release | 合并吞吐 |
|---|---|---|---|---|---|---|---|---|
| **a2ui** | 36 | 2 新增 / 6 活跃 | 0 | 2 新增 / 30 更新 | 2 | 28 | 0 | 2/30（7%） |
| **OpenUI** | 24 | 3 新增 / 7 活跃 | 3 | 5 新增 / 14 更新 | 4 | 10 | 0（版本 PR #1949 酝酿中） | 4/14（29%） |
| **CopilotKit** | 17 | 5 活跃（4 为近 48h 新报） | 0 | 12 活跃（近 48h +7 新增） | 0 | 12 | 0 | 0/12（0%） |
| **json-render** | 4 | 1 新增 | 0 | 2 新增 / 1 更新 | 0 | 3 | 0 | 0/3（0%） |

**补充指标 — Bug→Fix 响应能力**：CopilotKit 最快（5 个近期 Bug 中 4 个当日获得 fix PR，覆盖率 80%）；a2ui 次之（67%，Bug→fix 间隔 0-1 天）；OpenUI 在图表模块已压缩至数天，但错误处理类新 Bug 均无修复在途；json-render 为 2/3（#588 prompt 幻觉问题暂无动线）。

---

## 3. 共同关注的功能方向

**① 流式渲染与 LLM 输出容错（json-render / OpenUI / a2ui，3/4 项目）**
- json-render：#586 拦截非字符串 `path`/`from` 的 spec 流式 patch、#587 将畸形 `repeat` 从 TypeError 崩溃降级为受控校验报错、#588 指出默认 prompt 反而引导模型编造数据、引用 catalog 外组件；
- OpenUI：#1944 流式解析器在截断处与批处理解析器语义不一致、#1955 流式期间被抑制的渲染错误在“响应未变化”结束时永久丢失；
- a2ui：#4533 TransformerPipeline + 宏安全流式。
- **共性诉求**：把 LLM 流式输出当作不可信输入，从“崩溃”降级为“可报告的校验错误”。

**② 多框架 / 多 SDK 行为对齐（a2ui / CopilotKit）**
- a2ui：#4668 四核心 SDK 的 email 校验对齐 RFC 5321、retz8 报告的 Angular 组件在 @​a2ui/react 中渲染为空（生命周期时序断裂）、SwiftUI Row 权重布局；
- CopilotKit：#8803 Vue `useRenderTool` props 隐式 `any` 与类型未导出，配套 Vue 文档补齐。两家都在补“主框架之外第二框架是二等公民”的坑。

**③ 生产可用性硬指标（a2ui / OpenUI / CopilotKit）**
- a2ui：#4768 HostRegistry 内存泄漏（长时运行、高频挂载/卸载场景）；
- OpenUI：jsdom 零 stub 单测（#1767，企业选型硬指标）、主题色板定制（#1602）、CLI 误删 `.git` 的数据安全风险（#1759）；
- CopilotKit：#8797 多 agent 切换后 HITL 审批工具残留旧 agent（生产误操作风险）。

**④ 渠道与载体扩张（次要信号）**：OpenUI 新增飞书卡片渠道请求（#1951，亚太企业场景）、CopilotKit channels-core 持续迭代、json-render 维护 shadcn/shadcn-svelte 双包。

---

## 4. 差异化定位分析

| 维度 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| **定位** | 跨平台生成式 UI 规范 + SDK 矩阵 | 组件库 + 智能体 UI 套件 | 轻量 JSON spec 渲染库 | AI 副驾驶应用框架 |
| **功能侧重** | Python 宏体系、schema catalog、TransformerPipeline、多 SDK（React/SwiftUI/Angular） | 图表、dashboard、chat kits、lang-core、多渠道适配 | core 校验/流式 patch、shadcn 组件适配 | 多 agent runtime、HITL 审批、LangGraph、channels |
| **目标用户** | 构建跨端 AI 应用的平台团队 | 企业前端 / Agent 产品团队 | 需轻量集成 LLM 渲染的开发者 | 构建带 agent 应用的全栈开发者 |
| **技术路线** | 中心化 schema + 宏展开 + pipeline | React 组件原语 + 渠道适配层 | catalog + validateSpec 渲染契约 | Provider + agent runtime + Generative UI root |
| **当前阶段** | v1.0 冲刺（10+ 堆叠 PR、4 个 breaking） | 健康上升期，发版前夜 | 0.24.0 早期，静默稳固 | 成熟迭代期，文档大规模重构 |

**抽象层级自上而下递减**：a2ui 做规范、CopilotKit 做框架、OpenUI 做套件、json-render 做库。**治理模式**亦有差异：OpenUI 与 CopilotKit 为公司主导 + 外部贡献（thesysdev 维护者当日响应社区需求；CopilotKit 社区 80% 当日修复覆盖）；a2ui 高度依赖核心贡献者（jacobsimionato 宏栈）+ 高质量外部报告者；json-render 呈外部单人驱动、维护者响应缺位状态。

---

## 5. 社区热度与成熟度

- **热度排序**：a2ui（36 动态）> OpenUI（24）> CopilotKit（17）> json-render（4）。
- **闭环能力（成熟度代理指标）**：**OpenUI 是当日唯一正循环项目**——4 PR 合并、3 Issue 关闭、37 天前的社区需求（#1591 堆叠分组）当日转化为官方实现、两类图表顽疾（悬置 14/23 天）闭环、Changesets 发版流程自动化成熟。
- **a2ui：高投入、低落地**。28 条 PR 积压，宏栈系列 12 天未动，main 分支 CI 红灯 3 天未闭环，外部低风险文档 PR 挂起 31 天——瓶颈明确在维护者评审带宽而非社区贡献量。
- **CopilotKit：贡献强、消化弱**。响应速度生态最快（80% Bug 当日获修），但零合并导致修复无法上线；核心消息管道缺陷 #7891 已积压 55 天无修复。
- **json-render：静默期**。34 天的功能 PR（#469）无 review 痕迹，依赖单一外部贡献者输入。
- **快速迭代阶段判定**：OpenUI（图表模块密集投入 + 发版酝酿）与 a2ui（v1.0 破坏性变更集中落地前夜）处于最快迭代期；CopilotKit 处于“贡献流入速度 > 消化速度”的扩张期。

---

## 6. 值得关注的趋势信号

**① "LLM 输出 = 不可信输入”的防御性工程正成为标配。** json-render 三连发（幻觉 / 畸形结构 / 非法 patch）与 OpenUI 错误处理成为新 Bug 集中区，指向同一结论：**在自己的管线中前置校验层，不要将模型输出直接 apply**。

**② 流式语义一致性是下一个竞争点。** 三个项目均有流式相关动态——流式渲染必须与终态渲染语义等价、流式期间的错误不能静默丢失，这是真实生产工况（token 截断、重定义）倒逼出的硬需求。

**③ 多 agent 作用域正确性浮出水面。** CopilotKit 单日 4 个 PR 收敛 agentId 语义（工具注册、renderer 选择、suggestions、REST 路由），表明多 agent 从 demo 走向生产时，“作用域随 agent 正确流转”是系统性必修课。

**④ 维护者评审带宽是全生态稀缺资源。** 四项目合计 53 条待合并 PR，三家零合并。**给贡献者的启示**：小颗粒 PR 落地概率远高于堆叠大栈（a2ui 10+ PR 宏栈 12 天未动 vs CopilotKit 单日小修复即获响应）。**给选型者的启示**：评估项目应看闭环率与 CI 状态（OpenUI ✅、a2ui 🔴 CI 红 3 天），而非单纯活跃度。

**⑤ 变更潮临近，需预留迁移窗口。** a2ui v1.0 含多个 breaking-change、OpenUI 下版本在途、json-render 可能调整默认 prompt 模板（依赖方有隐性迁移成本）。

**选型参考**：求稳定落地选 **OpenUI**（唯一高闭环）；求跨端规范选 **a2ui**（接受 v1.0 过渡期风险，暂避跨框架互操作边界）；求轻量渲染契约选 **json-render**（注意 #588 prompt 缺口未修，建议自定义 prompt）；求 agent runtime / HITL 选 **CopilotKit**（注意修复上线受 review 积压延迟，#8797 类审批路由问题在多 agent 生产场景需自评估风险）。

---

*数据来源：各项目 2026-12-14 GitHub 动态日报；统计窗口为过去 24 小时，部分指标（如 CopilotKit PR 新增数）以近 48 小时口径补充。*

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报

**日期：** 2026-12-14 ｜ **数据来源：** GitHub（a2ui-project/a2ui）｜ **生成：** 开源项目分析师 AI

---

## 1. 今日速览

过去 24 小时 a2ui 共产生 **36 条动态**（6 条 Issue 活跃 + 30 条 PR 更新），社区活跃度处于高位，但呈现明显的"入口宽、出口窄"特征：**0 个 Issue 被关闭，30 条 PR 更新中仅 2 条完成合并/关闭，28 条待合并**，评审吞吐成为当前瓶颈。今日新增 2 个 Issue（[#4768](https://redirect.github.com/a2ui-project/a2ui/issues/4768)、[#4766](https://redirect.github.com/a2ui-project/a2ui/issues/4766)）和 2 个修复 PR（[#4769](https://redirect.github.com/a2ui-project/a2ui/pull/4769)、[#4770](https://redirect.github.com/a2ui-project/a2ui/pull/4770)），且多位 Bug 报告者同步提交了修复 PR（JungHoe、retz8），社区贡献质量较高。今日无新版本发布；main 分支 Evals CI 失败（[#4741](https://redirect.github.com/a2ui-project/a2ui/issues/4741)）已持续 3 天未闭环，是当前最需要维护者介入的稳定性信号。核心贡献者 jacobsimionato 的 v1.0 Python 宏体系大型 PR 栈仍在评审推进中。

---

## 2. 版本发布

今日无新版本发布，Latest Release 为空。近期待合并 PR 中含多个 `[breaking-change]`（详见第 6 节），预计下一个版本将包含较大破坏性变更，建议使用者提前关注迁移说明。

---

## 3. 项目进展

今日 30 条 PR 更新中仅 **2 条合并/关闭**，整体进展以"评审推进 + 新修复提交"为主，落地量有限：

- **[#4564](https://redirect.github.com/a2ui-project/a2ui/pull/4564)** `fix(python/builder,cli)!: fix builder ID collisions and CLI schema parity` — 今日关闭（本日 2 条合并/关闭之一，另一条未进入按评论数排序的展示列表）。该 PR 修复了 Python builder 的 ID 碰撞与 CLI schema 一致性问题。值得注意的是，今日新开 Issue [#4766](https://redirect.github.com/a2ui-project/a2ui/issues/4766) 作为其 Follow-up，指出残留边界情况：同一 surface 上跨消息的 auto-ID 碰撞仍可能发生（`MacroExpander._expand_component_list()` 的 `known_ids` 仅覆盖当前消息的组件列表）。
- **v1.0 Python 宏栈（10+ 堆叠 PR）全部处于 review 状态**：[#4567](https://redirect.github.com/a2ui-project/a2ui/pull/4567)（catalog IDs + 无状态 MacroExpander，breaking）、[#4562](https://redirect.github.com/a2ui-project/a2ui/pull/4562)（异步宏并行展开，breaking）、[#4566](https://redirect.github.com/a2ui-project/a2ui/pull/4566)（省略未设置的 schema 默认值，breaking）、[#4565](https://redirect.github.com/a2ui-project/a2ui/pull/4565)（FunctionCall 返回类型强制）、[#4533](https://redirect.github.com/a2ui-project/a2ui/pull/4533)（TransformerPipeline + 宏安全流式）、[#4534](https://redirect.github.com/a2ui-project/a2ui/pull/4534)（pipeline 剪枝，breaking）、[#4535](https://redirect.github.com/a2ui-project/a2ui/pull/4535)（ADK/A2A 异步宏）、[#4551](https://redirect.github.com/a2ui-project/a2ui/pull/4551)（DefaultCatalogSimplifier）、[#4528](https://redirect.github.com/a2ui-project/a2ui/pull/4528)、[#4529](https://redirect.github.com/a2ui-project/a2ui/pull/4529)。#4564 的关闭意味着栈底开始落地，但整体工程仍距全部合入有明显距离。
- **今日新提交修复 PR（2 个）**：[#4769](https://redirect.github.com/a2ui-project/a2ui/pull/4769)（HostRegistry 内存泄漏修复，已进入 `waiting-for-author-response` 状态，维护者已介入并要求作者修改）、[#4770](https://redirect.github.com/a2ui-project/a2ui/pull/4770)（拦截 requiresUserActivation 函数在被动绑定中执行）。
- **评审中的跨平台/一致性修复**：[#4730](https://redirect.github.com/a2ui-project/a2ui/pull/4730)（SwiftUI Row 按数值权重分配子项宽度）、[#4668](https://redirect.github.com/a2ui-project/a2ui/pull/4668)（四个核心 SDK 的 email 校验对齐 RFC 5321/JSON Schema）、[#4731](https://redirect.github.com/a2ui-project/a2ui/pull/4731)（web_core 函数 schema 支持参数级 oneOf/anyOf/not）、[#4660](https://redirect.github.com/a2ui-project/a2ui/pull/4660)（typesafe builder API 蓝图文档更新至 v1.0 对齐）。

**推进度评估：** 功能落地接近停滞（2/30），但缺陷修复管线（Issue→PR→review）运转健康，问题从报告到提交修复的平均间隔缩短至 0-1 天。

---

## 4. 社区热点

今日 Issue 评论数均为 1、PR 评论数数据缺失，以下结合关联修复 PR 与状态流转判断热度：

- **[Issue #4768](https://redirect.github.com/a2ui-project/a2ui/issues/4768) — @​a2ui/react HostRegistry 内存泄漏**（今日新建，1 评论）。报告者 JungHoe 同日提交修复 PR [#4769](https://redirect.github.com/a2ui-project/a2ui/pull/4769)，且该 PR 已被维护者标记 `waiting-for-author-response`，存在实际评审往返。**诉求**：长时运行、频繁挂载/卸载的宿主应用中，`listeners` 与 `snapshots` 两个按 `HostOwner` 键的 map 永不清理，内存持续累积——直指生产环境可用性。
- **[Issue #4741](https://redirect.github.com/a2ui-project/a2ui/issues/4741) — main 分支 Evals 失败**（12-11 创建，今日仍活跃）。CI 红灯持续 3 天，影响合并节奏与贡献者信心。
- **[Issue #4762](https://redirect.github.com/a2ui-project/a2ui/issues/4762) — requiresUserActivation 函数在被动绑定中执行**（1 评论，今日由 Varun-S10 提交修复 PR [#4770](https://redirect.github.com/a2ui-project/a2ui/pull/4770)）。涉及 `openUrl` 等副作用函数在无用户激活时被执行，属于安全/行为正确性议题。
- **retz8 的互操作系列**：[Issue #4755](https://redirect.github.com/a2ui-project/a2ui/issues/4755)（Angular 组件经 `toWebComponent` 包装后在 @​a2ui/react 中渲染为空）、[Issue #4757](https://redirect.github.com/a2ui-project/a2ui/issues/4757)（`render`→`view` 迁移断裂），均有评论并持续更新，作者本人提交对应修复 PR [#4756](https://redirect.github.com/a2ui-project/a2ui/pull/4756)、[#4758](https://redirect.github.com/a2ui-project/a2ui/pull/4758)——反映跨框架迁移路径的真实痛点。

---

## 5. Bug 与稳定性

今日 6 个活跃 Issue 全部为 Bug/CI 类，无 P0/P1，按影响程度排列：

| 严重度 | 问题 | 概要 | 修复状态 |
|---|---|---|---|
| 高（安全/行为正确性） | [#4762](https://redirect.github.com/a2ui-project/a2ui/issues/4762) P2 | Python `a2ui_core` 中 `requiresUserActivation: true` 的函数（如 `openUrl`）在被动属性绑定与 `CheckRule.condition` 中被执行，绕过用户激活约束 | ✅ [#4770](https://redirect.github.com/a2ui-project/a2ui/pull/4770) 今日提交，待评审 |
| 高（CI 稳定性） | [#4741](https://redirect.github.com/a2ui-project/a2ui/issues/4741) | main 分支 commit `ef4cb3f` 的 Evals 工作流失败，已持续 3 天 | ❌ 暂无可见修复 PR |
| 中（内存泄漏） | [#4768](https://redirect.github.com/a2ui-project/a2ui/issues/4768) P2 | `HostRegistry` 按 `HostOwner` 键持有 listeners/snapshots 且从不删除，每次挂载永久累积 | ✅ [#4769](https://redirect.github.com/a2ui-project/a2ui/pull/4769) 已提交，`waiting-for-author-response` |
| 中（功能性） | [#4755](https://redirect.github.com/a2ui-project/a2ui/issues/4755) P2 | Angular Web Component 在 @​a2ui/react 中渲染为空（`connectedCallback` 抛错后 `node` 迟到赋值不再挂载） | ✅ [#4756](https://redirect.github.com/a2ui-project/a2ui/pull/4756) 待评审 |
| 中（API 一致性） | [#4757](https://redirect.github.com/a2ui-project/a2ui/issues/4757) P2 | `render` 已弃用改用 `view`（#3841），但仅含 `view` 的条目无法通过类型检查且渲染空宿主 | ✅ [#4758](https://redirect.github.com/a2ui-project/a2ui/pull/4758) 待评审 |
| 中（数据正确性） | [#4766](https://redirect.github.com/a2ui-project/a2ui/issues/4766) | #4564 遗留：同一 surface 跨消息的 auto-ID 碰撞 | ❌ **尚无修复 PR，需认领** |

**稳定性结论：** 6 个 Bug 中 4 个已有修复 PR（占 67%），响应速度良好；但 #4741（main CI 失败 3 天）与 #4766（今日新开、无修复）是当前两处裸露风险点。

---

## 6. 功能请求与路线图信号

今日 Issue 均为 Bug 报告，无显式新功能请求，但从 PR 流向可提取清晰的路线图信号：

- **v1.0 Python 宏体系是绝对主线**：jacobsimionato 的宏栈（异步并行宏、TransformerPipeline、pipeline 剪枝、builder 类型语义、catalog ID 体系等，含 4 个 breaking-change）定义了 v1.0 的 Python SDK 形态。栈底 #4564 今日关闭，后续堆叠 PR 有望逐步进入下一版本。
- **React 渲染器 API 演进方向确定**：#4757/#4758 表明 `render`→`view` 的弃用是既定迁移路径，修复"仅 view 可用"是该迁移完成的前置条件，[#4758](https://redirect.github.com/a2ui-project/a2ui/pull/4758) 大概率进入下一版本。
- **多 SDK 行为对齐属于 v1.0 收尾工作**：[#4668](https://redirect.github.com/a2ui-project/a2ui/pull/4668)（email 校验四 SDK 对齐）、[#4731](https://redirect.github.com/a2ui-project/a2ui/pull/4731)（JSON Schema 组合关键字）是持续性对齐工程。
- **SwiftUI 适配器成熟化**：[#4730](https://redirect.github.com/a2ui-project/a2ui/pull/4730) 修复 Row 权重宽度计算，补齐移动端布局细节。
- **生态扩展**：[#4228](https://redirect.github.com/a2ui-project/a2ui/pull/4228) 在 Get Help 目录新增 Angular Architects，显示商业咨询/服务生态在成长。

**下一版本候选判断：** 宏栈系列（视评审进度分批）、#4758/#4769/#4770（修复开放 Bug，优先级高）；#4766 需先产生修复 PR。

---

## 7. 用户反馈摘要

- **性能与长时运行**：JungHoe（#4768）关注宿主应用反复挂载导致的内存持续增长，典型场景为高频 UI 更新/重建的生产应用。报告附带根因分析（两个永不清理的 map）与修复方案，属高质量贡献。
- **副作用执行边界**：douglasmoura-dev（#4762）的痛点是带副作用函数（`openUrl`）在数据绑定求值中"悄悄执行"——既是意外行为，也意味着用户激活语义被绕过。
- **框架互操作**：retz8（#4755）在将既有 Angular 组件以通用 Web Component 接入 @​a2ui/react 时渲染为空，核心矛盾是生命周期时序（React ref 赋值晚于 `connectedCallback`）。
- **迁移期断裂**：retz8（#4757）指出官方已弃用 `render` 并推荐 `view`，但仅用 `view` 的写法"既不通过类型检查，也渲染不出内容"——旧 API 弃用而新 API 未打通，是典型的过渡期摩擦。
- **总体印象**：今日反馈高度集中于 **v1.0 过渡期的一致性问题**（Python v1.0 语义、React API 更替、跨框架互操作）。报告质量普遍较高（多附最小复现与根因假设），社区技术能力强，但也说明 v1.0 迁移路径尚未充分打磨。

---

## 8. 待处理积压

- **评审积压是最大瓶颈（28 条 PR 待合并）**：其中宏栈系列自 12-02/12-03 提交至今约 12 天仍在评审，建议维护者优先处理栈底 PR 以解锁后续堆叠依赖。
- **[#4741](https://redirect.github.com/a2ui-project/a2ui/issues/4741)** — main 分支 Evals 失败，12-11 至今 3 天未闭环，持续红灯影响合并信心，**建议最优先排查**。
- **[#4228](https://redirect.github.com/a2ui-project/a2ui/pull/4228)** — 外部贡献者 manfredsteyer 的文档 PR（Get Help 目录），11-13 提交至今约 **31 天**未合并；内容简单、风险低，建议尽快处理，避免挫伤外部贡献者积极性。
- **[#4668](https://redirect.github.com/a2ui-project/a2ui/pull/4668)** — email 校验对齐 PR，12-08 提交已 6 天，`status: needs review`。
- **Issue 侧零关闭**：今日 6 条活跃 Issue 全部处于 `needs review` / `needs-triage`，无一闭环；[#4766](https://redirect.github.com/a2ui-project/a2ui/issues/4766)（今日新建）尚无认领修复，[#4741](https://redirect.github.com/a2ui-project/a2ui/issues/4741) 无对应修复 PR。
- **[#4769](https://redirect.github.com/a2ui-project/a2ui/pull/4769)** 已被标记 `waiting-for-author-response`，若作者未及时响应将陷入停滞，建议维护者设置跟进节点。

---

**健康度小结：** 活跃度 ✅ 高 ｜ 问题响应速度 ✅ 快（Bug→fix PR 间隔 0-1 天）｜ 合并吞吐 ⚠️ 低（2/30）｜ CI 状态 🔴 main 红灯 3 天 ｜ 评审积压 ⚠️ 28 条待合并。项目整体处于 v1.0 冲刺期的"高投入、低落地"阶段，瓶颈在维护者评审带宽而非社区贡献量。

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目日报 | 2026-12-14

> 仓库：[thesysdev/openui](https://github.com/thesysdev/openui) · 统计窗口：过去 24 小时
> 数据概览：Issue 更新 10 条（新开/活跃 7 / 关闭 3）· PR 更新 14 条（待合并 10 / 合并关闭 4）· 新版本 0

---

## 1. 今日速览

OpenUI 今日活跃度**偏高**：24 小时内共 24 条动态，其中今日新开 3 个 Issue、5 个 PR，合并/关闭 4 个 PR、关闭 3 个 Issue，流量结构以"修复落地 + 新特性启动"为主。主线有两条：**图表组件质量闭环**——jsdom 可测试性（[#1938](https://redirect.github.com/thesysdev/openui/pull/1938)、[#1950](https://redirect.github.com/thesysdev/openui/pull/1950)）与小数轴标签精度（[#1948](https://redirect.github.com/thesysdev/openui/pull/1948)）三项修复本窗口内全部落地，连续关闭两个挂起数周的图表 bug；**新能力推进**——维护者 ankit-thesys 当天为 37 天前的社区需求提交了 BarChart 堆叠分组实现（[#1956](https://redirect.github.com/thesysdev/openui/pull/1956)）。发版信号明确：Changesets 版本 PR [#1949](https://redirect.github.com/thesysdev/openui/pull/1949) 今日持续更新，一次 npm 自动发版正在酝酿。社区侧健康度良好：贡献者 synergiator 单日连报两个高质量 bug，AbhinRustagi 贡献 3 个 PR，外部参与度高且报告质量普遍带源码级定位。

## 2. 版本发布

今日无新版本发布（Releases: 0）。

**发版信号**：[#1949 chore: version packages](https://redirect.github.com/thesysdev/openui/pull/1949)（Changesets action 自动维护）今日仍有更新，合并后各包将自动发布至 npm。结合本窗口合并的图表修复与文档更新，预计下一版本将包含 jsdom 兼容、轴标签精度修复、错误码回退逻辑等内容，建议关注其合并时间以判断发版节奏。

## 3. 项目进展

### 已合并/关闭（4 个 PR）

| PR | 内容 | 影响 |
|---|---|---|
| [#1938](https://redirect.github.com/thesysdev/openui/pull/1938) fix(charts) | 图表在 jsdom 中无需 matchMedia / ResizeObserver / canvas 即可挂载 | **关闭 Issue [#1767](https://redirect.github.com/thesysdev/openui/issues/1767)**（悬置 14 天）。Vitest / Jest + RTL 用户可零 stub 单测图表，测试 DX 显著改善 |
| [#1950](https://redirect.github.com/thesysdev/openui/pull/1950) fix(react-ui) | 对 react-ui 剩余 4 处直接调用 matchMedia 的位置补齐守卫 | #1938 的后续加固，jsdom 兼容覆盖面从图表扩展至 react-ui 全域 |
| [#1948](https://redirect.github.com/thesysdev/openui/pull/1948) fix(charts) | 修复小数刻度标签重复：`0, 0.01, 0.01, 0.01…` → `0, 0.005, 0.010…` | **关闭 Issue [#1687](https://redirect.github.com/thesysdev/openui/issues/1687)**（悬置 23 天），比率类图表数据正确性恢复 |
| [#1957](https://redirect.github.com/thesysdev/openui/pull/1957) docs | 将 20 个文档示例中已下线的 gpt-5 替换为 gpt-6.2-sol | 当日提交当日关闭。OpenAI 12-11 下线 gpt-5 后文档示例复制即 404，3 天内完成修复，文档响应及时 |

### 今日新开、推进中的 PR

- [#1956](https://redirect.github.com/thesysdev/openui/pull/1956) feat(charts)：为纵向 BarChart 新增 `stackGroups`，实现"部分系列堆叠 + 部分独立"混合柱状图（如 Desktop 独立柱 + Android/iOS 堆叠柱并排）。
- [#1953](https://redirect.github.com/thesysdev/openui/pull/1953) fix(intelligent-ui)：QA 修复批次，含 Flashcard 翻面逻辑、lang-core 对 `$names[0]` / `$form.name` 类型变量项的读写修复。
- [#1958](https://redirect.github.com/thesysdev/openui/pull/1958) fix(server)：`OpenUIApiError.code` 缺失时回退读取 `error.type`，TS/Python 双端 SDK 同步修复。
- [#1952](https://redirect.github.com/thesysdev/openui/pull/1952) docs：Dashboard 管理与 Conversations API 文档重组为"总览 + 操作页"结构。

此外，架构级 Issue [#1490](https://redirect.github.com/thesysdev/openui/issues/1490)（可复用 React 组件包与 chat kits 解耦）今日关闭——结合代码库中 `@openuidev/react-components` 包已被广泛引用，判断该路线图节点已落地。

**整体评估**：本窗口是实质性质量推进——消除了两类图表顽疾（测试环境崩溃 + 小数渲染错误），一条 37 天的社区特性需求进入实现阶段，外加一个架构里程碑收口，项目前进节奏健康。

## 4. 社区热点

1. **[#1767](https://redirect.github.com/thesysdev/openui/issues/1767)**（3 条评论，今日关闭）——jsdom 单测图表崩溃并报出误导性的 "Maximum update depth exceeded"。报告者 synergiator 精确定位到 `usePrintContext` 每次挂载调用 `window.matchMedia`。**背后诉求**：组件库需支持无浏览器环境单测，这是企业前端团队选型的硬指标。已修复，社区测试类痛点获得正面回应。
2. **[#1944](https://redirect.github.com/thesysdev/openui/issues/1944)**（2 条评论，持续活跃）——lang-core 流式解析器在截断处不采用重定义，与批处理解析器语义不一致（模型 token 上限截断场景）。**背后诉求**：流式与批处理必须语义等价，否则同一响应在不同消费路径下结果不同。
3. **[#1602](https://redirect.github.com/thesysdev/openui/issues/1602)**（2 条评论）——dashboard-library 图表无法套用主题色板、分类色板中置分配。**背后诉求**：企业级主题定制能力（品牌色接入）。
4. **[#1956](https://redirect.github.com/thesysdev/openui/pull/1956) ↔ [#1591](https://redirect.github.com/thesysdev/openui/issues/1591)**——用户 rmonsurate 提的堆叠分组需求当天获得维护者官方实现，是"社区需求 → 官方 PR"转化链路的典型正例。

活跃贡献者：ankit-thesys（维护者，3 PR）、AbhinRustagi（3 PR：[#1942](https://redirect.github.com/thesysdev/openui/pull/1942)、[#1952](https://redirect.github.com/thesysdev/openui/pull/1952)、[#1958](https://redirect.github.com/thesysdev/openui/pull/1958)）、synergiator（2 个新 bug）、i-subham23、haveqqq、Shinyaigeek、SXongin、mingtiao30 等，外部贡献占比高。

## 5. Bug 与稳定性

### 今日新增 Bug（按严重程度排序）

| 严重度 | Issue | 问题 | 修复状态 |
|---|---|---|---|
| 🔴 高 | [#1955](https://redirect.github.com/thesysdev/openui/issues/1955) | react-lang 在流式期间抑制组件渲染错误；当流以"未变化的响应"结束时，**持续性错误被永久丢失** | ❌ 无 fix PR |
| 🟠 中 | [#1954](https://redirect.github.com/thesysdev/openui/issues/1954) | Intelligent UI Card 将 CTA 数组插值进 `:has()`，产生嵌套 `:has()` 非法选择器，closing-action 间距失效 + jsdom 样式评估失败 | ❌ 无专属 PR（[#1953](https://redirect.github.com/thesysdev/openui/pull/1953) 为 QA 批次，未明确覆盖此项） |
| 🟠 中 | [#1939](https://redirect.github.com/thesysdev/openui/issues/1939) | FormatDate 对无时间的纯日期值在 time/datetime 样式下虚构本地午夜，语义正确性问题 | ❌ 无 fix PR |
| 🟡 中低 | [#1944](https://redirect.github.com/thesysdev/openui/issues/1944) | lang-core 流末截断的重定义不替换已完成定义，与批处理解析器不一致 | ❌ 无 fix PR |

### 今日已修复

- ✅ [#1767](https://redirect.github.com/thesysdev/openui/issues/1767) jsdom 图表崩溃 → [#1938](https://redirect.github.com/thesysdev/openui/pull/1938) + [#1950](https://redirect.github.com/thesysdev/openui/pull/1950)
- ✅ [#1687](https://redirect.github.com/thesysdev/openui/issues/1687) 小数轴标签重复 → [#1948](https://redirect.github.com/thesysdev/openuu/pull/1948)（注：正确链接为 [#1948](https://redirect.github.com/thesysdev/openui/pull/1948)）

**趋势判断**：图表渲染层本窗口显著改善；但错误处理语义（#1944、#1955）正在成为新的 bug 集中区，且两者均无修复 PR 在途，值得维护者优先排期。

## 6. 功能请求与路线图信号

- **[#1591](https://redirect.github.com/thesysdev/openui/issues/1591) BarChart 堆叠分组** → 官方实现 [#1956](https://redirect.github.com/thesysdev/openui/pull/1956) 已提交，**纳入下一版本概率很高**（ChatKit 模板已有同类用法佐证需求普遍性）。
- **[#1951](https://redirect.github.com/thesysdev/openui/issues/1951) 飞书（Lark）卡片渠道** —— 今日全新请求。channels 包已覆盖 Slack / Teams / Discord / Telegram / WhatsApp，飞书 Card JSON 2.0 是自然延伸，契合渠道扩张路线。尚无 PR，建议列入观察名单。
- **[#1602](https://redirect.github.com/thesysdev/openui/issues/1602) 图表主题色板** —— 提出至今 34 天无对应 PR；但图表模块当前投入密集（#1948/#1956 连续动作），主题化需求存在随后跟进的可能。
- **[#1490](https://redirect.github.com/thesysdev/openui/issues/1490) 独立 React 组件包** —— 今日关闭，标志"可复用视觉原语与 chat kits 解耦"的架构路线图节点完成，后续 `react-components` 可独立演进。

## 7. 用户反馈摘要

- **单测环境是高频痛点**：[#1767](https://redirect.github.com/thesysdev/openui/issues/1767) 与 [#1954](https://redirect.github.com/thesysdev/openui/issues/1954) 均以 jsdom 为场景——用户在 Node 环境用 RTL/Vitest 测试组件，期望零 stub 开箱即测。#1938/#1950 的合并是对该诉求的直接回应，预期口碑转好。
- **数据展示精度敏感**：[#1687](https://redirect.github.com/thesysdev/openui/issues/1687)（0.01–0.03 比率刻度）、[#1939](https://redirect.github.com/thesysdev/openui/issues/1939)（日期虚构午夜）表明用户在金融/比率类小数与严格日期语义场景下使用图表，渲染结果必须精确。
- **流式健壮性诉求集中**：[#1944](https://redirect.github.com/thesysdev/openui/issues/1944)、[#1955](https://redirect.github.com/thesysdev/openui/issues/1955) 指向同一深层问题——流式渲染下的错误上报与解析状态一致性；模型 token 截断（#1944 场景）是真实生产工况。
- **企业集成需求真实存在**：[#1951](https://redirect.github.com/thesysdev/openui/issues/1951) 代表亚太企业用户（飞书 + Teams 并存环境）的落地需求，目前被迫降级用 markdown 或自维护卡片适配器。
- **文档即产品**：[#1957](https://redirect.github.com/thesysdev/openui/pull/1957) 显示用户直接复制官方示例运行，示例失效属于"信任损耗"型问题，本次 3 天内快速修复是加分项。
- **CLI 数据安全隐忧**：PR [#1759](https://redirect.github.com/thesysdev/openui/pull/1759) 反映用户会在现有项目内执行 `create . --example`，误删 `.git`/`.vscode` 是潜在数据损失场景，该修复 PR 本身仍挂起 15 天。

## 8. 待处理积压

**Issues（无修复在途）**
- [#1602](https://redirect.github.com/thesysdev/openui/issues/1602)（34 天，2 评论，12-13 仍活跃）：主题色板需求无对应 PR——需要维护者给出明确排期信号。
- [#1944](https://redirect.github.com/thesysdev/openui/issues/1944)（涉及解析器语义一致性）：无 PR 关联；[#1953](https://redirect.github.com/thesysdev/openui/pull/1953) 含 lang-core 修复但未涉及解析器行为。
- [#1939](https://redirect.github.com/thesysdev/openui/issues/1939)（FormatDate 语义）：无 PR。

**PRs（长期待合并）**
- [#1759](https://redirect.github.com/thesysdev/openui/pull/1759)（**15 天**，CLI 数据丢失修复）：修复"误删用户 .git 目录"的 PR 本身长期挂起，鉴于数据损失风险，建议提升 review 优先级。
- [#1778](https://redirect.github.com/thesysdev/openui/pull/1778)（13 天，lang-core 报错分级）：将 `excess-args` 从 error 降级为 warning，属报错策略语义变更，需维护者表态。
- [#1912](https://redirect.github.com/thesysdev/openui/pull/1912)（4 天，CLI 测试覆盖）：遵循现有 `node --test` 而非引入 Vitest，决策合理，等待 review。
- [#1932](https://redirect.github.com/thesysdev/openui/pull/1932)（3 天，模板/示例依赖刷新）、[#1942](https://redirect.github.com/thesysdev/openui/pull/1942)（2 天，文档 ID 长度 64→96）：低风险，可考虑批量处理。

---

**健康度小结**：本窗口内 OpenUI 呈"高活性、快闭环"特征——bug 从报告到修复的平均周期在图表模块已压缩至数天，需求到官方实现的转化链路（#1591→#1956）畅通，发版流程（Changesets）自动化成熟。隐忧集中在两点：错误处理/流式解析类 bug 无一有修复在途，以及两条挂超两周的 PR 中包含一个数据丢失级修复（#1759）。整体判断：项目处于健康上升期。

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render 项目动态日报

**日期：** 2026-12-14 ｜ **仓库：** [vercel-labs/json-render](https://github.com/vercel-labs/json-render) ｜ **数据窗口：** 过去 24 小时

---

## 1. 今日速览

今日项目呈「修复驱动」的低至中等活跃状态：过去 24 小时共 4 条动态（1 条 Issue + 3 条 PR），**全部处于 OPEN 状态，无 Issue 关闭、无 PR 合并、无新版本发布**。贡献者 markedwards 一人贡献了今日全部 3 条新增动态（1 个 bug 报告 + 2 个防御性修复 PR），聚焦于 LLM 生成的畸形 spec 输入的容错处理——这正是该项目作为「AI 驱动 JSON 渲染」库的核心健壮性问题。沉寂 34 天的社区功能 PR #469 今日出现更新，显示外部贡献者仍在跟进。整体判断：修复管线有输入，但合入节奏与维护者响应速度值得关注。

## 2. 版本发布

今日无新版本发布。前瞻提示：#586 / #587 两个 core 稳定性修复若合入，是下一个 patch 版本的天然候选（当前版本为 @​json-render/core / @​json-render/react 0.24.0，main 分支 bcf640a7，见 [#588](https://redirect.github.com/vercel-labs/json-render/issues/588) 报告环境）。

## 3. 项目进展

今日 **0 个 PR 合并、0 个 Issue 关闭**，无代码实际落地。待合入管线中有 3 个 PR：

| PR | 内容 | 推进意义 |
|---|---|---|
| [#587](https://redirect.github.com/vercel-labs/json-render/pull/587) | fix(core): 在 validateSpec 中报告畸形 `repeat` 而非抛异常 | 将 `"repeat": null` 等畸形结构从运行时 TypeError 崩溃转为受控校验报错，同时堵住 schema 将 `repeat` 声明为 `any` 导致 `catalog.validate()` 放行的盲区 |
| [#586](https://redirect.github.com/vercel-labs/json-render/pull/586) | fix(core): 拒绝 path/from 非字符串的 spec 流式 patch | 在 `parseSpecStreamLine` 层拦截 `path: 7` / `path: null` 等非法输入，避免 `applySpecPatch` 内 `path.startsWith` 崩溃，为流式渲染管线加上第一道防线 |
| [#469](https://redirect.github.com/vercel-labs/json-render/pull/469) | feat(shadcn): Link 增加 `target` prop | 社区功能贡献，覆盖 shadcn 与 shadcn-svelte 双包，今日更新显示仍在推进 |

**量化评估：** 若这 3 个 PR 全部合入，core 将消除 2 条崩溃路径、shadcn 组件集获得外链新标签页能力；但以今日实际进度（0/3 合入）计，仓库处于「输入大于输出」状态。

## 4. 社区热点

今日互动量整体偏低（所有条目评论数为 0 或无数据、👍 均为 0），暂无高热度讨论，但信号质量较高：

- **[#588](https://redirect.github.com/vercel-labs/json-render/issues/588)**（今日新建）：**catalog.prompt() 的默认提示词指示模型编造数据、引用 catalog 之外的组件**。这是今日最值得关注的信号——它直指该库核心卖点（用 prompt 约束 LLM 只产出 catalog 内合法 spec）的可靠性。作者 markedwards 同时是两个修复 PR 的提交者，其反馈附带完整复现（版本 + 步骤 + 代码），质量较高。目前 0 评论，尚无维护者响应，建议优先分诊。
- **[#469](https://redirect.github.com/vercel-labs/json-render/pull/469)**：挂起 34 天后今日更新（可能为 rebase 或作者跟进），无评论数据，但时间线活动本身表明贡献者未放弃该功能。

**诉求分析：** 今日两位贡献者的关注点高度一致——让 json-render 在真实 LLM 生产环境中更「可控」：模型会幻觉（#588）、会输出畸形结构（#586/#587）、spec 驱动的应用需要完整导航语义（#469）。

## 5. Bug 与稳定性

今日新增 1 个 bug 报告，另有 2 个已确认的崩溃路径提交了修复。按严重程度排列：

| # | 严重程度 | 问题 | 修复状态 |
|---|---|---|---|
| [#588](https://redirect.github.com/vercel-labs/json-render/issues/588) | **高** | 默认 prompt 引导模型编造数据、引用 catalog 外组件——静默产出错误结果而非崩溃，直接侵蚀库的核心价值（渲染契约的确定性） | ⚠️ **暂无 fix PR** |
| [#587](https://redirect.github.com/vercel-labs/json-render/pull/587) | 中高 | `repeat: null` 等畸形结构触发 `TypeError: Cannot read properties of null (reading 'statePath')`；且 schema 声明 `repeat: any`，`catalog.validate()` 无法拦截 | ✅ 已有修复 PR #587 |
| [#586](https://redirect.github.com/vercel-labs/json-render/pull/586) | 中 | spec stream patch 的 `path`/`from` 为非字符串时，`applySpecPatch` 抛 `TypeError: path.startsWith is not a function` | ✅ 已有修复 PR #586 |

**共性问题：** 三者根因一致——LLM 输出不可信，库需要将更多畸形输入从「崩溃」降级为「可报告的校验错误」。#588 尚无修复动线，是当前稳定性上的最大缺口。

## 6. 功能请求与路线图信号

- **[#469](https://redirect.github.com/vercel-labs/json-render/pull/469) — Link `target` prop**：范围小、边界清晰（`"_self" | "_blank"`，可空、与其他可选 prop 一致），`_blank` 时自动设置 `rel`（安全意识到位），且今日有活动迹象。**这是最可能进入下一个小版本的外部功能贡献。**
- **隐性信号：** markedwards 的 issue + PR 组合显示社区正推动「prompt 正确性 + 输入校验」两条主线。若 #586/#587 合入，可预期后续出现针对 `parseSpecStreamLine` / `validateSpec` 的系统性加固；#588 的修正可能触发 `catalog.prompt()` 默认模板的调整——**依赖默认 prompt 输出格式的用户需关注潜在迁移成本**。
- 今日无其他新功能请求，路线图整体信号偏「稳固」而非「扩张」。

## 7. 用户反馈摘要

> 本窗口内无 Issue 评论数据，以下从条目正文提炼。

- **痛点 1：模型幻觉破坏渲染契约**（[#588](https://redirect.github.com/vercel-labs/json-render/issues/588)）：用户在 0.24.0（core + react）及 main（bcf640a7）上使用 `catalog.prompt()` 集成 LLM，发现默认提示词反而鼓励模型编造数据、使用 catalog 外组件。对一个以「结构化、可校验」为卖点的库，这是信任层面的核心痛点。
- **痛点 2：流式管线的生产级崩溃**（[#586](https://redirect.github.com/vercel-labs/json-render/pull/586) / [#587](https://redirect.github.com/vercel-labs/json-render/pull/587)）：用户的真实场景包含将 LLM 流式输出直接作为 spec patch 应用；模型输出 `path: 7` 或 `repeat: null` 时直接抛 TypeError——说明已有生产级流式用法，容错需求真实存在。
- **痛点 3：组件语义不完备**（[#469](https://redirect.github.com/vercel-labs/json-render/pull/469)）：Link 此前无法在新标签页打开外链，用户会「离开应用」——反证 spec 驱动渲染已被用于构建完整应用，而非纯演示。
- **情绪基调：** 反馈均为建设性定位（附复现与修复方案），负面情绪低、参与质量高；但维护者响应在本窗口内尚未体现。

## 8. 待处理积压

- **[#469](https://redirect.github.com/vercel-labs/json-render/pull/469)**：2026-11-10 提交，**已挂起 34 天**未合入，今日有更新但无维护者 review 痕迹。建议优先分诊：改动小、风险低，尽快 review 合入或给出修改意见，避免挫伤外部贡献者。
- **[#588](https://redirect.github.com/vercel-labs/json-render/issues/588)**：今日新建、0 评论，暂不属「积压」，但作为高优先级 prompt 正确性问题，建议纳入当日分诊而非流入积压队列。
- **数据局限说明：** 本日报数据窗口仅覆盖 24 小时，无法呈现全量长期未响应 Issue 的积压全貌，建议维护者结合完整 issue 列表另行做一次 backlog 清理。

---

**健康度小结：** 今日活跃度偏低但反馈质量高（1 issue + 3 PR，其中 2 个为可直接 review 的修复）；0 合入 / 0 发布意味着仓库短期处于「只进不出」状态。维护者最需要的三步动作：**review #586/#587 → 分诊 #588 → 给 #469 一个明确答复**。

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目日报 — 2026-12-14

**仓库：** [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | **数据窗口：** 过去 24 小时

---

## 1. 今日速览

过去 24 小时项目**无新版本发布、无 PR 合并、无 Issue 关闭**，但社区贡献势能强劲：新增/活跃 Issue 5 条（全部为 OPEN），活跃 PR 12 条（全部待合并）。最突出的信号是**"当日报修"闭环**——5 个近期 Bug 中有 4 个已在同日获得对应修复 PR（#8803→#8804、#8800→#8801、#8797→#8798、#8795→#8796），Bug→Fix 覆盖率达 80%。主题高度集中：**多智能体（agentId）作用域路由**问题占据今日 Issue 与 PR 的主战场。当前主要健康度风险是 review 吞吐为零，12 个 PR 全部积压待审。

---

## 2. 版本发布

本日无新版本发布（Release 计数：0）。

---

## 3. 项目进展

过去 24 小时**无代码进入 main**（0 合并/0 关闭），但待合并管道内容充实，近 48 小时新增 7 个修复类 PR：

**Agent 作用域修复系列（react-core / core）：**
- [#8796](https://redirect.github.com/CopilotKit/CopilotKit/pull/8796) — `useConfigureSuggestions` 读取 `CopilotKitProvider` 上的 `agentId`，修复动态建议永不加载的问题（修复 [#8795](https://redirect.github.com/CopilotKit/CopilotKit/issues/8795)）
- [#8798](https://redirect.github.com/CopilotKit/CopilotKit/pull/8798) — agent 切换时重新注册前端工具，修复 HITL 审批工具残留旧 agent（修复 [#8797](https://redirect.github.com/CopilotKit/CopilotKit/issues/8797)）
- [#8801](https://redirect.github.com/CopilotKit/CopilotKit/pull/8801) — 通配符 tool renderer 按当前 agent 优先排序（修复 [#8800](https://redirect.github.com/CopilotKit/CopilotKit/issues/8800)）
- [#8805](https://redirect.github.com/CopilotKit/CopilotKit/pull/8805) — `useGenerativeUIRoot` 在挂载及 `onAgentsChanged` 时即订阅 agent，不再等待 `onAgentRunStarted`
- [#8799](https://redirect.github.com/CopilotKit/CopilotKit/pull/8799) — REST connect URL 正确编码 agentId，修复 core 层 agent 路由失败（修复 [#8231](https://redirect.github.com/CopilotKit/CopilotKit/issues/8231)）

**Vue 与其他修复：**
- [#8804](https://redirect.github.com/CopilotKit/CopilotKit/pull/8804) — 修复 Vue `useRenderTool` render 函数 props 隐式 `any` 并导出类型（修复 [#8803](https://redirect.github.com/CopilotKit/CopilotKit/issues/8803)）
- [#8802](https://redirect.github.com/CopilotKit/CopilotKit/pull/8802) — channels-core：`limit=0` 时返回空 transcript

**文档重构栈（tylerslaton，7-PR 级联堆栈，今日均有更新）：**
[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)（Python quickstart 修正）、[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)（搜索排序）、[#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456)（Vue 委托日志示例）、[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)（框架化 quickstart）、[#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483)（整栈预览，标注勿合并）

**整体评估：** 修复动能充足（7 个新 PR 覆盖 5 个近期 Bug 中的 4 个），但合并吞吐为零，今日实际进入主干的前进量为 0，进展主要体现在"排队待审"状态。

---

## 4. 社区热点

- **[#7891](https://redirect.github.com/CopilotKit/CopilotKit/issues/7891)（4 条评论，今日讨论最多）** — `ɵrepairToolCallPairs` 在 `messageFilter` 输出上执行修复时，错误配对复用的 call id、按 id 去重、并撤销用户的手动过滤编辑。该问题源自 [#7877](https://redirect.github.com/CopilotKit/CopilotKit/issues/7877) 的 code review，属 main 分支上的既有缺陷。背后诉求：**深度定制 message pipeline 的高级用户遭遇数据完整性破坏**。
- **MiirzaBaig 三连报 + 三连修**（[#8795](https://redirect.github.com/CopilotKit/CopilotKit/issues/8795)/[#8797](https://redirect.github.com/CopilotKit/CopilotKit/issues/8797)/[#8800](https://redirect.github.com/CopilotKit/CopilotKit/issues/8800) → [#8796](https://redirect.github.com/CopilotKit/CopilotKit/pull/8796)/[#8798](https://redirect.github.com/CopilotKit/CopilotKit/pull/8798)/[#8801](https://redirect.github.com/CopilotKit/CopilotKit/pull/8801)）— 同日"报 bug + 提带测试的修复"的高质量贡献模式，反映社区对**多 agent 切换场景作用域正确性**的强烈关注。
- **[#8803](https://redirect.github.com/CopilotKit/CopilotKit/issues/8803) 当日闭环** — segevfiner 报告 Vue 类型缺陷，0xArx 同日提交修复 [#8804](https://redirect.github.com/CopilotKit/CopilotKit/pull/8804)，社区响应速度是今日最亮眼的信号。
- **[#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483)（文档整栈预览）** — 为绕过 Railway 仅对基于 main 的 PR 生成预览的限制而设的集成验证点，是文档重构栈的合并前哨。

---

## 5. Bug 与稳定性

按严重程度排列：

| 严重度 | Issue | 问题 | Fix PR | 状态 |
|---|---|---|---|---|
| 🔴 高 | [#7891](https://redirect.github.com/CopilotKit/CopilotKit/issues/7891) | messageFilter 修复逻辑错误配对复用 call id、按 id 去重、撤销用户过滤编辑（核心消息管道数据完整性） | **无** | 55 天未修复，pre-existing on main |
| 🔴 高 | [#8797](https://redirect.github.com/CopilotKit/CopilotKit/issues/8797) | agent 切换后 HITL 审批工具及 renderer 残留旧 agent，新 agent 无 renderer（影响审批流正确性） | [#8798](https://github.com/CopilotKit/CopilotKit/CopilotKit/pull/8798) | 待合并 |
| 🟠 中 | [#8800](https://redirect.github.com/CopilotKit/CopilotKit/issues/8800) | 首个通配符 renderer 抢占匹配当前 agent 的 renderer | [#8801](https://redirect.github.com/CopilotKit/CopilotKit/pull/8801) | 待合并 |
| 🟠 中 | [#8795](https://redirect.github.com/CopilotKit/CopilotKit/issues/8795) | provider 指定 agentId 时动态 suggestions 永不加载 | [#8796](https://redirect.github.com/CopilotKit/CopilotKit/pull/8796) | 待合并 |
| 🟠 中 | [#8231](https://redirect.github.com/CopilotKit/CopilotKit/issues/8231) | REST connect URL 未编码 agentId 导致 agent 路由失败 | [#8799](https://redirect.github.com/CopilotKit/CopilotKit/pull/8799) | 待合并 |
| 🟡 低 | [#8803](https://redirect.github.com/CopilotKit/CopilotKit/issues/8803) | Vue `useRenderTool` props 隐式 `any`、`RenderToolProps` 未导出（DX/类型安全） | [#8804](https://redirect.github.com/CopilotKit/CopilotKit/pull/8804) | 待合并 |

**注意：** #8797 虽归类为功能 Bug，但涉及 human-in-the-loop 审批工具的错误路由，在多 agent 生产场景下存在误操作风险，建议按高优先级合并修复。今日无崩溃/回归类报告。

---

## 6. 功能请求与路线图信号

今日 Issue 全部为 Bug 报告，**无显式功能请求**。但从 PR 方向可推断近期路线图信号：

- **多 agent 作用域一致性打磨**：4 个 PR（#8796/#8798/#8801/#8799）统一收敛 agentId 语义（工具注册、renderer 选择、suggestions、REST 路由），预示多 agent 是下一版本的重点收敛方向，大概率捆绑进下个 release。
- **Vue 一等公民化**：类型修复 #8804 + Vue 文档补齐 #8456/#8486，Vue 支持正从"能用"向"类型安全 + 文档完善"演进。
- **文档体系大规模重构**：7-PR 栈覆盖搜索排序、SEO、Ask AI 加固、agent markdown、框架化 quickstart——合并后将是文档层面的重大升级，值得期待但需维护者明确合并顺序。
- **channels 模块持续演进**：#8802 修正 transcript limit=0 语义，表明 channels 仍在活跃迭代。

---

## 7. 用户反馈摘要

- **多 agent 用户的系统性痛点**（MiirzaBaig）：在 provider 指定 `agentId`、组件重渲染切换 agent、注册多个通配符 renderer 等场景下，工具/渲染器/建议的归属均不随 agent 正确流转——这不是孤立 Bug，而是作用域模型的系统性缺口。
- **Vue + TS strict 用户**（segevfiner）：`useRenderTool` 的 render 函数 props 类型为 `any`，严格模式下类型检查形同虚设；`RenderToolProps` 未导出导致无法自行标注，反映出 Vue API 类型完备度落后于 React。
- **高级 pipeline 用户**（#7891）：深度定制 `messageFilter` 的用户遭遇 call id 复用时的错误配对与去重，官方修复逻辑反而撤销了用户的手动编辑——这是对框架"过度自动修复"的不满。
- **文档/上手用户**：选择 Vue + LangGraph 等框架组合时 URL 变了但页面内容没变（#8486 描述）；Python quickstart 缺 `azure-identity` 依赖导致照做即失败（#8309 描述）。
- **正面信号**：社区 PR 普遍附复现步骤、根因分析与测试；Issue 报告规范度高；同日修复响应速度优秀。

---

## 8. 待处理积压

- **[#7891](https://redirect.github.com/CopilotKit/CopilotKit/issues/7891)**（🔴 最紧急）：2026-10-20 报告，**已积压 55 天**，4 条评论，是今日 5 个 Issue 中唯一没有修复 PR 的高优先级核心缺陷。建议维护者排期或招募贡献者认领。
- **文档栈 5 个 PR 积压 25–34 天**：[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)（34 天）、[#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) / [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)（27 天）、[#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) / [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)（25 天）。#8483 是依赖 main 的整栈预览 PR，7-PR 级联栈的合并顺序需维护者尽快决策，否则栈底 PR 将持续老化、合并冲突风险累积。
- **[#8231](https://redirect.github.com/CopilotKit/CopilotKit/issues/8231)**：修复 PR #8799 已就绪，但原 Issue 存续期间多 agent REST 连接功能不可用，建议加速 review。
- **整体 review 吞吐预警**：24 小时内 12 个 PR 全部待合并、5 个 Issue 全部未关闭、合并/关闭数均为 0。贡献流入速度（近 48h +7 PR）远高于消化速度，若无 review 加速，积压将持续扩大——这是当前项目健康度的首要关注点。

---

*数据来源：GitHub API（Issues / PRs / Releases），统计窗口为 2026-12-13 至 2026-12-14。PR 评论数据本日不可用，社区热度分析以 Issue 评论数与 Issue-PR 关联为准。*

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*