# 生成式 UI 生态日报 2026-12-11

> Issues: 26 | PRs: 103 | 覆盖项目: 4 个 | 生成时间: 2026-12-11 14:11 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告

**报告日期：** 2026-12-11 | **数据基础：** a2ui / OpenUI / json-render / CopilotKit 四项目过去 24 小时 GitHub 活动快照

---

## 1. 生态全景

生成式 UI 赛道当前呈现**高活跃、强分化**格局：四个头部项目 24 小时内合计 129 条 Issue/PR 更新、73 条待合并 PR，但节奏截然不同——OpenUI 单日交付 2 个版本（合并吞吐 63%），a2ui 与 CopilotKit 处于大变更积累期（合计 58 条待合并 PR、零发布），json-render 则是"9 条 PR 高产出、零合并"的冲刺形态。三个全生态共性主题清晰浮现：**安全加固**（四项目同期处理原型污染、URL/Markdown 注入、secret 泄露、依赖漏洞）、**生成流协议的 token 效率与模型行为可靠性**（braced call-tree 重写、@​DateRange 机制化、协议一致性系列反馈）、**多语言渲染生态自发扩张**（Rust/Ember/Lynx/Textual 实现集中寻求官方收录）。生态整体已从"能生成 UI"进入"可控、可信、可多端分发"的工程化深水区，而 **review 带宽成为全生态共同的隐形天花板**。

---

## 2. 各项目活跃度对比

| 指标 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| Issue 更新 | 15（11 活跃/新开、4 关闭） | 4（2 新开） | 1（新开） | 6（4 关闭） |
| PR 更新 | 37（10 新开） | 19 | 9 | 38 |
| 合并/关闭 PR | ~6 | **12（吞吐 63%）** | 1（疑似被取代） | 少量（#8048、#8763） |
| 待合并 PR | 31 | 7 | 8 | 27 |
| 版本发布 | 0 | **2**（dashboard-library@1.2.0 / server@0.9.0） | 0 | 0 |
| 主要驱动者 | josemontespg（6 PR）、jacobsimionato | AbhinRustagi 等维护团队 | lahfir / Railly / ctate | tylerslaton（12+ 文档 PR） |
| 当日标签 | 高活跃·架构收尾 | **高吞吐·发布日** | 冲刺·零合并 | 积累·质量收敛 |

---

## 3. 共同关注的功能方向

**① 模型生成内容的安全边界（4/4 项目，本期最强共识）**
- CopilotKit：`__proto__` 原型污染（#8071）、非 Zod schema 跳过校验（#8070）已修复；Zod 4 升级受安全公告驱动（#7967）
- json-render：URL scheme 注入防护（#559 白名单校验）；tui 依赖泄露 secret（#562，**无响应**）
- a2ui：用户输入被按 Markdown 渲染的注入面，诉求区分"模型输出"与"用户数据"（#4714）
- OpenUI：Storybook critical 代码注入当日闭环（#1919）

**② 生成流协议的 token 效率与可靠性（3/4 项目）**
- json-render #563–#566：braced call-tree 替代 RFC 6902 JSONL patch，削减 envelope/重复 prop key 的 token 开销
- OpenUI 1.2.0：`@DateRange` 函数将日期计算从模型/SQL 侧收回浏览器端，用**运行时机制修正模型行为**而非头痛医头
- a2ui（mogera551 五连 Issue）：prompt 与协议语义一致性、流式截断可检测性、渲染器重连（#4619–#4623）；OpenUI #1925 亦为流式解析在混合内容下停滞

**③ 多语言/多渲染器生态扩张与官方收录（3/4 项目）**
- a2ui：a2ui-rs、ember-a2ui、Lynx v1.0、orchestrator 样例四条收录请求；已有 Dart/Swift/web 三 client core
- OpenUI：Rust/ratatui 示例合入、Python/Textual 渲染器请求收录、swift/kotlin 语言绑定合规修复
- 诉求高度一致：**官方文档及时收录 + 版本支持信息同步**（a2ui #4252 已等待近 1 个月）

**④ 文档与上手体验（4/4 项目）**
- CopilotKit：12+ PR 文档栈重构（1028 页示例逐一验证、431 页指南走查）
- a2ui：文档滞后（Lynx 信息停留 v0.9.x）与样例因外部依赖漂移不可运行（#4643）
- OpenUI：Nebius cookbook、starters 流程修复；json-render：文档随四件套同步更新

---

## 4. 差异化定位分析

| 维度 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| **功能侧重** | 规范驱动的跨端 UI 协议 + 设计系统映射（Foundation Catalog） | 端到端工具链：server + dashboard 库 + CLI + starters | Headless 多框架渲染器库 + Chat SDK/MCP 集成 | React/RN 运行时框架：HITL、状态管理、消息流定制 |
| **目标用户** | 需 Web/iOS/Android 一致渲染的平台团队、多语言生态作者 | 全栈/数据应用开发者（Dashboard 重投入） | Vercel 系前端开发者、MCP host 构建者 | 在既有 React 应用中集成 AI 副驾驶的产品团队 |
| **技术路线** | Schema/规范先行，Node Layer 统一三大 client core | 产品化 + changesets 发布自动化 + QA 驱动收敛 | 流式编译器 + token 成本优先，MCP 作为一级分发渠道 | 组件框架 + Showcase 生态商业化 |
| **本期动作** | 7 个月架构 Issue 关闭、breaking 清理、新 Catalog 路线图 | 双版本发布、critical 安全当日闭环、4 个月级积压清理 | 版本级重构四件套、MCP elicitation/render-image | 安全清零、文档栈重构、Omnara 合作伙伴接入 |

**定位重叠与互补：** a2ui 与 OpenUI 都在打"规范一致性"（Foundation Catalog vs spec 1.0 conformance），差异在前者跨端、后者服务端；json-render 与 CopilotKit 都面向 chat 嵌入，差异在 headless 库 vs 全栈框架。选型可按 **"目标 surface（Web/跨端/终端）× 集成方式（库/框架/服务端）"** 二维定位。

---

## 5. 社区热度与成熟度

| 项目 | 热度（更新量） | 阶段判断 | 关键证据 |
|---|---|---|---|
| a2ui | 高（52 条） | 架构演进收尾期 | 7 个月架构 Issue 关闭；bug 当日报告当日出 fix PR（#4638/#4711/#4107）；生态自发涌入；但 31 PR 积压 + 贡献集中（单人 6 PR） |
| CopilotKit | 高（44 条） | **成熟收敛期** | Issue 编号至 8000+；本期零新 bug、安全 Issue 清零；但存在 52 天无 fix 的 #7891、27 PR 积压（近半为文档栈） |
| OpenUI | 中（23 条） | **稳定交付期** | 唯一保持日常发版节奏；主动清理 4 个月级老 PR；短板是 3 条新 Issue 均无维护者评论 |
| json-render | 低（10 条） | 快速迭代冲刺期 | 版本级变更酝酿中、零合并；新 Issue 0 评论 0 👍，开发集中于 3 位贡献者，**响应文化四项目中最弱**（安全 Issue #562 一天无回应） |

**核心观察：** 更新量 ≠ 社区健康。a2ui 的"issue→fix 当日转化"与 OpenUI 的"发布吞吐"是本期健康度亮点；json-render 产出高但社区声音进入仓库的渠道极窄，是典型的冲刺期失衡。

---

## 6. 值得关注的趋势信号

**① "模型输出 = 不可信输入"成为默认工程假设。** 四项目同期处理原型污染、scheme 注入、Markdown 注入与依赖漏洞并非巧合——模型生成内容进入运行时的边界防御已与 XSS 防御同级。*参考价值：* 自建方案应在渲染边界建立校验层，并区分"模型输出"与"用户数据"；选型时考察安全响应速度（OpenUI critical 当日闭环 vs json-render 无响应，差距即风险）。

**② 生成流协议进入 token 经济学驱动的重写周期。** json-render 重写默认生成流、OpenUI 用运行时函数 + prompt 规则双管修正模型行为、a2ui 社区要求 prompt 与协议语义一致——三个项目独立收敛到同一结论：**prompt 工程需要运行时机制兜底**。*参考价值：* 把"每 UI 单位 token 成本"和"prompt-协议一致性"纳入选型硬指标。

**③ 规范与跨实现一致性开始成为选型维度。** OpenUI spec 1.0 合规冲刺（外部贡献者深度参与）、a2ui Foundation Catalog v0.1 与 conformance 测试基线、社区以 Web Core 为参考实现逐点验收 SwiftUI 行为。*参考价值：* 多实现生态正在形成，"规范符合度 + 第三方实现版本同步"将像浏览器兼容性一样影响决策，breaking change 的版本治理能力是考察点（a2ui 积压 2 条 breaking PR 未发版即是反例）。

**④ MCP 与 agent 工具链成为新分发入口。** json-render 的 elicitation 桥/render-image/partial tool input，OpenUI 生态中 austere-axi 为编码代理提供评审页 UI，终端渲染同步扩张。*参考价值：* 面向 agent 的 UI（工具调用结果→交互界面）是新场景红利，终端是被低估的 surface。

**⑤ 维护者带宽是生态级瓶颈。** 73 条待合并 PR、多处 3 周+ 积压、生态收录请求等待 1 个月、good first issue 6.5 个月闭环。*参考价值：* 贡献者应优先小而独立的 patch（如 json-render #562 的一行 peer range 修复），采用者应把 review 健康（积压量、老化 PR、新 Issue 首响时间）纳入可持续性尽调。

**⑥ 文档成为头部项目的战略投入。** CopilotKit 以单日最大工作量重构文档栈并配套 SEO 基建，其余项目均有文档/样例可运行性投诉。*参考价值：* 生成式 UI 上手涉及协议、渲染、prompt 三层概念，文档质量直接决定采用曲线——选型时请实测 quickstart 的端到端可运行性。

---

*本报告基于各项目 2026-12-11 前 24 小时数据快照生成；PR 合并明细与评论数据存在抓取缺失，跨项目对比以各日报标注的数据口径为准。*

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报

**报告日期：** 2026-12-11 | **数据窗口：** 过去 24 小时（GitHub 数据快照）

---

## 1. 今日速览

过去 24 小时项目处于**高活跃状态**：共 37 条 PR 更新（31 条待合并）、15 条 Issue 更新（11 条活跃/新开、4 条关闭），今日单日新开 PR 达 10 条，贡献者 josemontespg 一人提交 6 条 Angular/web_core 相关 PR。本报告期**无新版本发布**。4 个长期架构与质量议题（含 4 月提出的 Node Layer Architecture）完成关闭，多项架构演进落地收尾，同时核心维护者提出 Foundation Catalog 新路线图。Bug 响应速度突出：#4638、#4711、#4107 三项问题在报告期内均已出现对应修复 PR（#4730、#4712、#4729），当天报告当天响应。健康度总体评估：**贡献活跃度高、issue→fix 转化快、生态自发扩张**；风险点在于 31 条待合并 PR 的 review 积压，以及 main 分支 evals 失败（[#4675](https://redirect.github.com/a2ui-project/a2ui/issues/4675)）尚未闭环。

---

## 2. 项目进展

> 数据说明：过去 24 小时有 6 条 PR 合并/关闭，但本快照展示的 20 条高活跃 PR 均为开放状态，合并明细未包含在数据中；以下进展依据 Issue 关闭与 PR 推进情况评估。

**架构演进收尾（4 个长期 Issue 关闭）**
- [#1282](https://redirect.github.com/a2ui-project/a2ui/issues/1282) **Node Layer Architecture across Core and Renderers 关闭**：4-27 提出、12 条评论、历时 7 个多月。结合 PR #4712 描述中 web_core / Dart / Swift 三大 client core 已具备统一 Node 层实现的信息，推断该架构提案已落地，这是本期最重要的架构里程碑。
- [#1528](https://redirect.github.com/a2ui-project/a2ui/issues/1528) 关闭：组件绑定器由硬编码 `child`/`children` 关键字改为 **schema 驱动的子组件解析**，并改进 `REF:` 处理。
- [#3945](https://redirect.github.com/a2ui-project/a2ui/issues/3945) 关闭：补齐"CI 校验 pub.dev 已发布 Dart 包互兼容"的盲区（此前 CI 从源码 workspace 解析，掩盖了已发布版本不可同用的发布质量问题）。
- [#2062](https://redirect.github.com/a2ui-project/a2ui/issues/2062) 关闭：Dart `a2ui_core` 依赖 `genai_primitives`，改善生态兼容。

**Angular 渲染器现代化清理（josemontespg 系列，多数为今日新开）**
- [#4719](https://redirect.github.com/a2ui-project/a2ui/pull/4719)：移除 `useUniversalComponents` 开关与 18 个遗留原生 Basic Catalog 组件（对应 [#4148](https://redirect.github.com/a2ui-project/a2ui/issues/4148)，**breaking change**）
- [#4721](https://redirect.github.com/a2ui-project/a2ui/pull/4721) / [#4722](https://redirect.github.com/a2ui-project/a2ui/pull/4722) / [#4723](https://redirect.github.com/a2ui-project/a2ui/pull/4723) / [#4724](https://redirect.github.com/a2ui-project/a2ui/pull/4724)：去重 BasicCatalogBase、清理无调用导出、跨 host 共享 prop 绑定同步、MarkdownRenderer 改为 per-surface 注入

**新路线图与质量基建**
- [#4728](https://redirect.github.com/a2ui-project/a2ui/pull/4728)：核心维护者 jacobsimionato 提出 **Foundation Catalog v0.1 schema**（26 组件、31 函数、语义化 color/typography/shape/spacing token），是明确的新方向
- [#4727](https://redirect.github.com/a2ui-project/a2ui/pull/4727)：`@a2ui/web_core` 达成 Closure Compiler ADVANCED 安全并加 CI 检查

**整体评估：** 单日推进量显著——架构收尾、Angular 清理、新 Catalog 起点、发布质量基建四线并行，呈现出为下一阶段发版做准备的节奏。

---

## 3. 社区热点

- **[#4675](https://redirect.github.com/a2ui-project/a2ui/issues/4675) Evals failed on main（7 条评论，本期最热开放 Issue）**：自动化 eval 在 main 分支 commit baf1801 上失败，涉及 CI 质量门禁信号，社区持续跟进排查中。
- **[#1282](https://redirect.github.com/a2ui-project/a2ui/issues/1282)（12 条评论）与 [#1528](https://redirect.github.com/a2ui-project/a2ui/issues/1528)（9 条评论）先后关闭**：两大长期架构讨论收官，是本期讨论量最高的两条。
- **mogera551 五连 Issue（[#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619) / [#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620) / [#4621](https://redirect.github.com/a2ui-project/a2ui/issues/4621) / [#4622](https://redirect.github.com/a2ui-project/a2ui/issues/4622) / [#4623](https://redirect.github.com/a2ui-project/a2ui/issues/4623)）**：围绕 Express / Direct JSON 协议体验的系统性反馈，诉求集中在模型提示词与协议语义一致性、流式截断可检测性、渲染器重连支持、错误码可定制。
- **生态收录请求持续涌入**：[#4672](https://redirect.github.com/a2ui-project/a2ui/pull/4672)（a2ui-rs，Rust 工具库，支持 v0.9/v0.9.1/v1.0）、[#4252](https://redirect.github.com/a2ui-project/a2ui/pull/4252)（ember-a2ui）、[#4716](https://redirect.github.com/a2ui-project/a2ui/pull/4716)（Lynx 渲染器升级 v1.0 的文档更新）、[#4643](https://redirect.github.com/a2ui-project/a2ui/pull/4643)（社区 orchestrator 样例修复）。

**背后诉求：** A2UI 的跨语言/跨框架生态正在自发形成，社区核心诉求是官方文档及时收录生态项目、并保持版本支持信息与实际状态同步。

---

## 4. Bug 与稳定性

| 优先级 | 问题 | 状态与修复进展 |
|---|---|---|
| **高** | main 分支 evals 失败（commit baf1801），影响主分支质量门禁 | [#4675](https://redirect.github.com/a2ui-project/a2ui/issues/4675) 开放，7 条评论，**暂无明确 fix PR** |
| P2 | v1.0 组件自定义裸 `accessibility` 属性被 `@accessibility` 回退逻辑覆盖，波及 web_core / Dart / Swift 三个 client core | [#4711](https://redirect.github.com/a2ui-project/a2ui/issues/4711)，**fix PR [#4712](https://redirect.github.com/a2ui-project/a2ui/pull/4712) 待合并** |
| P2 | SwiftUI Row 忽略子组件数值权重，与 Web Core flex 行为不一致 | [#4638](https://redirect.github.com/a2ui-project/a2ui/issues/4638)，**fix PR [#4730](https://redirect.github.com/a2ui-project/a2ui/pull/4730) 待合并** |
| P2 | gh-pages PR 预览与主站部署竞态，导致构建取消与超时 | [#4107](https://redirect.github.com/a2ui-project/a2ui/issues/4107)，**fix PR [#4729](https://redirect.github.com/a2ui-project/a2ui/pull/4729) 待合并** |
| P2 | `convertFunctionArgsJsonSchemaToZod` 忽略 arguments 级 `oneOf`/`anyOf`/`not` | 修复 PR [#4731](https://redirect.github.com/a2ui-project/a2ui/pull/4731) 待 review（关联 [#3998](https://redirect.github.com/a2ui-project/a2ui/issues/3998)） |
| P3 | Angular MarkdownRenderer 全局单例在多 surface 并发下互相覆盖 | 修复 PR [#4724](https://redirect.github.com/a2ui-project/a2ui/pull/4724) 待 review |
| P3 | license 脚本拒绝 2024 之后的 Google 版权年份 | 修复 PR [#4720](https://redirect.github.com/a2ui-project/a2ui/pull/4720) 待 triage |

**补充：** [#4714](https://redirect.github.com/a2ui-project/a2ui/issues/4714) 指出用户输入字符串被按 Markdown 渲染，存在意外格式化与潜在注入面，属安全相关的行为问题（见下节）。整体看，本期新增 bug 多数已进入修复管线，唯 #4675 的 evals 失败尚无明确归因。

---

## 5. 功能请求与路线图信号

**最明确的路线图信号：**
- [#4728](https://redirect.github.com/a2ui-project/a2ui/pull/4728) **Foundation Catalog**（核心维护者提出）：token 化、26 组件规模、可映射外部设计系统——预计为下一阶段的大方向。

**协议健壮性系列（mogera551，均待 triage）：**
- [#4622](https://redirect.github.com/a2ui-project/a2ui/issues/4622)：Direct JSON 提示词与 Basic Catalog 示例引导模型生成非流式的 inline `createSurface.components` 形态
- [#4621](https://redirect.github.com/a2ui-project/a2ui/issues/4621)：Express 提示词未说明如何更新已显示的 surface（`update=true` 或无 `root` 的 scope）
- [#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619)：`parseResponse` 对被截断的 Express 块无提示，而流式/Direct JSON 同场景抛 `PARSE_ERROR`，行为不一致
- [#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620)：提供返回重建 `RendererState` 所需消息的 API（支持渲染器重连/晚加入）
- [#4623](https://redirect.github.com/a2ui-project/a2ui/issues/4623)：允许渲染器函数实现自定义 `rendererFunctionResponse.error` 的 code

**其他需求：**
- [#4714](https://redirect.github.com/a2ui-project/a2ui/issues/4714)：Text 组件以纯文本显示数据绑定字符串（不按 Markdown 解释）
- [#4261](https://redirect.github.com/a2ui-project/a2ui/pull/4261)：Dart relaxed mode 下按 v1.0 规范丢弃 `createSurface` 携带的 `theme`

**纳入下版本的判断：** #4719、#4712、#4730、#4729 等 fix/refactor PR 已就绪待合并，具备进入下一个 patch/minor 的条件（其中 #4719/#4722 为 breaking，大概率绑定 minor 以上版本）；Foundation Catalog 与 Express 协议改进系列属中长期演进。

---

## 6. 用户反馈摘要

- **深度用户的协议体验痛点（mogera551）：** 长期使用 agent SDK 与 Express 格式的用户反馈集中在提示词与协议不一致、流式边界不可检测、错误码语义固定——反映"模型友好性"是 A2UI 落地使用中的核心课题。
- **跨端一致性验收（BBC6BAE9，#4638）：** 用户以 Web Core 数值行为（328pt Row、3/7 权重、8pt gap → 96/224pt）为基准逐点核对 SwiftUI，说明社区将 Web Core 视为参考实现，跨渲染器一致性是硬需求。
- **安全与健壮性（laiduyha，#4714）：** Markdown 语义适合 agent 生成文本，但用户输入应按纯文本渲染——区分"模型输出"与"用户数据"两类字符串的诉求清晰。
- **文档滞后（dante01yoon #4717 / gaoachao #4716）：** agent/React 文档存在示例 key 错误、不可编译代码、三处版本列表不一致；Lynx 支持信息仍停留在 v0.9.x——文档与代码脱节影响上手。
- **样例可运行性（garrygu #4643）：** 社区 orchestrator 样例因 `google-adk` API 变更无法端到端运行，外部依赖漂移直接伤害新用户体验。
- **正面信号：** Issue 报告普遍细节完备、复现精确；多起 bug 当天提交当天出 fix PR；Rust/Ember/Lynx 生态作者主动寻求官方收录，项目吸引力在上升。

---

## 7. 待处理积压

| 条目 | 等待时长 | 建议 |
|---|---|---|
| [#4252](https://redirect.github.com/a2ui-project/a2ui/pull/4252) ember-a2ui 生态收录 PR | 11-16 提交，**近 1 个月未 review** | 生态贡献者等待成本过高，建议优先处理 |
| [#4242](https://redirect.github.com/a2ui-project/a2ui/pull/4242) conformance 用例版本标记 | 11-15 提交 | 影响 v1.0 一致性测试基线，建议尽快 review |
| [#4261](https://redirect.github.com/a2ui-project/a2ui/pull/4261) Dart relaxed mode theme 处理 | 11-17 提交 | 规范一致性问题 |
| [#4313](https://redirect.github.com/a2ui-project/a2ui/pull/4313) data binding 文档补充 | 11-19 提交 | 文档债务 |
| [#4675](https://redirect.github.com/a2ui-project/a2ui/issues/4675) main evals 失败 | 12-08 报告，仍开放 | 影响主分支质量信号，**建议维护者优先归因** |
| [#4643](https://redirect.github.com/a2ui-project/a2ui/pull/4643) orchestrator 样例修复 | 12-07 提交 | 影响 GitHub 上手路径 |
| [#4107](https://redirect.github.com/a2ui-project/a2ui/issues/4107) / [#4148](https://redirect.github.com/a2ui-project/a2ui/issues/4148) | 已有 fix PR（#4729 / #4719） | 合并即闭环 |

**整体：** 31 条待合并 PR 中约 4 条已等待超过 3 周，review 带宽是当前最明显的瓶颈；无新版本发布的节奏与大量 breaking change PR（#4719、#4722）积压并存，建议维护者规划一次发版以收敛变更。

---

*数据来源：a2ui GitHub 仓库过去 24 小时数据快照（Issues 15 条、PR 37 条）；合并 PR 明细与评论数据存在抓取缺失，以仓库实际状态为准。*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目日报

**项目**: [thesysdev/openui](https://github.com/thesysdev/openui) | **日期**: 2026-12-11
**数据窗口**: 过去 24 小时

---

## 1. 今日速览

OpenUI 今日处于**高活跃、高吞吐**状态：24 小时内 19 条 PR 更新（12 条已合并/关闭、7 条待合并），4 条 Issue 更新（含 2 条今日新开），并发布 2 个新版本（`dashboard-library@1.2.0`、`server@0.9.0`）。合并吞吐量达 63%（12/19），维护团队（AbhinRustagi、ankit-thesys、anascherif 等）在 **Dashboard 质量收尾、安全响应、长期积压清理** 三条线上并进，其中搁置近 4 个月的 Rust TUI 示例 PR（#994）今日落地。社区侧出现 2 条新的集成/采用登记请求，生态扩张信号明确，但今日新开 Issue 均无维护者评论，响应速度是当前短板。

---

## 2. 版本发布

### @​openuidev/dashboard-library@1.2.0（Minor）
来源: [PR #1917](https://redirect.github.com/thesysdev/openui/pull/1917)（commit `1281fcd`，@​AbhinRustagi）
- **核心变化**：新增 `@DateRange($range)` 函数，将日期筛选计算从 SQL 侧移至浏览器端执行。根因是 prompt 中的 live example 此前引导模型在 SQL 里推算日期范围、并将筛选值以纯文本传递，`@DateRange` 配合新的 prompt 规则从机制上修正了这一模型行为偏差。
- **配套修复**（[PR #1920](https://redirect.github.com/thesysdev/openui/pull/1920)）：月末日期预设不再丢天数（如 `Mar 31 - 1m` 误算为 `Mar 3`）、Compare 切换控件正确绑定、修复不可读的时间范围显示。
- **迁移注意**：Minor 版本，无破坏性变更，建议直接升级以获得 QA 修复。Dashboard 相关业务建议回归验证日期筛选与预设行为。

### @​openuidev/server@0.9.0（Minor）
来源: [PR #1794](https://redirect.github.com/thesysdev/openui/pull/1794)（commit `d89a765`，@​AbhinRustagi）
- **核心变化**：Dashboards 场景下，普通 `create` 或 `edit` 指令（及相关 dashboard 工具）的行为调整。
- **迁移注意**：Minor 版本，无破坏性变更；使用 dashboard 生成工作流的用户建议关注工具调用行为的细微变化。

两个版本均通过 Changesets 自动化流程发布（版本 PR：[#1910](https://redirect.github.com/thesysdev/openui/pull/1910)、[#1930](https://redirect.github.com/thesysdev/openui/pull/1930)），发布节奏健康。

---

## 3. 项目进展

今日 12 条 PR 合并/关闭，按主题归类：

**Dashboard 库质量攻坚（对应 1.2.0 发布）**
- [PR #1917](https://redirect.github.com/thesysdev/openui/pull/1917)：QA 修复合集，引入 `@DateRange` 函数，重构日期筛选机制。
- [PR #1920](https://redirect.github.com/thesysdev/openui/pull/1920)：#1917 的 QA 后续，修复月末预设、Compare 绑定、范围可读性。

**安全响应**
- [PR #1919](https://redirect.github.com/thesysdev/openui/pull/1919)：Storybook 升级至 8.6.19，清除根 `pnpm-lock.yaml` 上全部 6 个 Dependabot 告警（含 **1 个 critical、1 个 high** —— dev server/preview 代码注入）。

**CLI 稳健性**
- [PR #1795](https://redirect.github.com/thesysdev/openui/pull/1795)：`openui generate` worker 弃用 `execFileSync`（默认 1 MiB 输出缓冲导致大 spec 报 `ENOBUFS`），并对 worker 失败原因分类，不再统一包装为 `CreateError`。

**积压清理（标志性进展）**
- [PR #994](https://redirect.github.com/thesysdev/openui/pull/994)：Rust/ratatui TUI 渲染示例（含 Node 桥接层），**开启于 8 月 17 日、历时近 4 个月**，今日关闭。
- [PR #1396](https://redirect.github.com/thesysdev/openui/pull/1396)：react-lang 初始渲染重复 Query 请求修复（10 月 13 日开，约 2 个月）。
- [PR #1557](https://redirect.github.com/thesysdev/openui/pull/1557)：Discord 邀请链接更新（11 月 4 日开）。

**CI / 发布基建**
- [PR #1923](https://redirect.github.com/thesysdev/openui/pull/1923)：修复 changesets/action v2 输出字段名（`has-changesets` 而非 `hasChangesets`）导致 PyPI 发布 job 被跳过的问题。
- [PR #1929](https://redirect.github.com/thesysdev/openui/pull/1929)：`manage-starters` 工作流只刷新已存在的 npm lockfile，修复 starters 更新流程失败。

**文档**
- [PR #1922](https://redirect.github.com/thesysdev/openui/pull/1922)：新增 Nebius Token Factory cookbook（基于 OpenAI 兼容接口部署自托管 starter，仅需 3 个环境变量）。

**整体评估**：单日 12 合并 + 2 发布 + 1 个 critical 安全修复 + 清理 4 条长期积压，项目推进速度显著，且维护者明显在为下一个阶段的规范合规与多语言生态做铺垫（见第 6 节）。

---

## 4. 社区热点

- **[Issue #554](https://redirect.github.com/thesysdev/openui/issues/554)**（CLI 辅助函数单元测试，`good first issue` + `help wanted`）：今日最热的讨论条目（2 条评论），开启于 5 月 24 日、沉寂半年后因社区贡献者 haveqqq 提交 [PR #1912](https://redirect.github.com/thesysdev/openui/pull/1912) 而复活。值得肯定的是，贡献者遵循仓库既有的 `node --test` 测试体系而非按 Issue 建议引入 Vitest，说明仓库的贡献规范起到了引导作用。**诉求**：CLI 核心逻辑（包管理器检测、参数解析）缺乏测试保护。
- **[Issue #1925](https://redirect.github.com/thesysdev/openui/issues/1925) + [PR #1926](https://redirect.github.com/thesysdev/openui/pull/1926)**：anascherif 同日提交 bug 报告与修复 PR，"报告即修复"的高效闭环，但尚未获维护者评论。
- **[PR #1933](https://redirect.github.com/thesysdev/openui/pull/1933) / [PR #1928](https://redirect.github.com/thesysdev/openui/pull/1928)**（mr-codastic）：spec 1.0 合规修复系列，分别关闭 #1880（swift/kotlin 语言绑定）与 #1882（lang-core），显示外部贡献者深度参与规范一致性工作。
- **生态采用请求**：[Issue #1934](https://redirect.github.com/thesysdev/openui/issues/1934)（OpenUI Textual —— Python 终端渲染器收录）与 [Issue #1924](https://redirect.github.com/thesysdev/openui/issues/1924)（austere-axi 采用登记）。两天内两条主动登记，是项目健康度的外部佐证。

今日 Issue 讨论总量偏低（4 条中 3 条零评论），热点主要围绕贡献行为而非使用咨询。

---

## 5. Bug 与稳定性

按严重程度排列：

| # | 问题 | 严重度 | 状态 |
|---|------|--------|------|
| 1 | Storybook dev server/preview **代码注入**（critical advisory，根 lockfile 6 个告警） | Critical | ✅ 已修复（[PR #1919](https://redirect.github.com/thesysdev/openui/pull/1919) 已合并） |
| 2 | [Issue #1925](https://redirect.github.com/thesysdev/openui/issues/1925)：Autofix 流适配器在字符串内的 ` ``` ` 处提前判定 OpenUI 块结束 → 流**停滞** + 修复内容**错位** | High | 🔧 修复 PR [1926](https://redirect.github.com/thesysdev/openui/pull/1926) 已提交待合并（server + server-py 双端） |
| 3 | [PR #1759](https://redirect.github.com/thesysdev/openui/pull/1759)：`openui create . --example` 误删 `.git`、`.vscode`、`.claude` 等文件夹 —— **用户数据丢失**类缺陷 | Medium-High | ⏳ 修复 PR 开放 12 天未合并 |
| 4 | [Issue #1880](https://redirect.github.com/thesysdev/openui/issues/1880)：swift-lang/kotlin-lang 中 action prop 的纯列表被误判 `type-mismatch`（违反 spec 1.0） | Medium | 🔧 [PR #1933](https://redirect.github.com/thesysdev/openui/pull/1933) 待合并 |
| 5 | [Issue #1882](https://redirect.github.com/thesysdev/openui/issues/1882)：`action().describe(...)` 的 prompt 签名展开 action union，与 JSON Schema 的 `$ref` 不一致 | Medium | 🔧 [PR #1928](https://redirect.github.com/thesysdev/openui/pull/1928) 待合并 |
| 6 | Dashboard 月末预设丢天数、Compare 未绑定、范围不可读 | Medium | ✅ 已随 1.2.0 发布修复（[PR #1920](https://redirect.github.com/thesysdev/openui/pull/1920)） |

**稳定性结论**：无崩溃/回归类严重问题；critical 级安全问题当日闭环；主要风险集中在 2 个待合并的流式解析与数据丢失修复。

---

## 6. 功能请求与路线图信号

- **1.3.1 已在路上**：[PR #1927](https://redirect.github.com/thesysdev/openui/pull/1927) 明确提及 "before 1.3.1 ships"，其母分支 #1893（native prompt options）是即将落地的核心特性 —— Kotlin 侧已开始修补（如 `OpenUIPromptOptions` 改为普通 class 以保证未来加字段不破坏 `copy()` 签名）。**预计下个 minor 版本包含原生 prompt options**。
- **Spec 1.0 合规冲刺**：#1933（`actions/011-action-list-is-data`）、#1928 表明规范一致性是当前修复主线，大概率随近期版本发布。
- **终端渲染生态扩张**：Rust/ratatui 示例已合并（#994）；[Issue #1934](https://redirect.github.com/thesysdev/openui/issues/1934) 请求收录 Python/Textual 终端渲染器，若接受其 docs PR，"多语言终端渲染"将成为官方社区方向。
- **Dashboard 库持续成熟**：1.2.0 的 QA 修复节奏（连续两轮 QA 跟进）表明 dashboard 是当前投入重点。
- **多云部署文档化**：Nebius cookbook（#1922）合并，自托管 starter 的云平台覆盖面持续扩大。

---

## 7. 用户反馈摘要

- **"模型被 prompt 教坏"是深层痛点**（源自 #1917 QA 背景）：Dashboard 筛选 bug 的根因不是代码缺陷，而是 prompt 示例引导模型用 SQL 算日期、把筛选值当文本传。团队选择新增浏览器端 `@DateRange` 函数 + prompt 规则双管齐下 —— 体现对**生成式 UI 行为可靠性**的工程化思考，而非头痛医头。
- **真实项目规模下的 CLI 瓶颈**（源自 #1795）：超过 1 MiB 的合法 spec 直接 `ENOBUFS` 失败，且 worker 各种失败（打包错误、导入未解析、崩溃）被包装成同一个 `CreateError`，排障困难 —— 反映重度用户在大 spec 场景的开发体验问题。
- **网络效率敏感**（源自 #1396）：初始挂载时依赖状态的 Query 被重复调用两次（如 `$qty = 2` + `Query("lookup", {amount: $qty})`）—— 用户在意不必要的重复请求成本。
- **工作区数据安全**（源自 #1759）：在已有仓库内执行 `create . --example` 导致 `.git` 被删 —— 对在现有项目中试用的开发者是实际损失。
- **混合内容场景暴露解析边界**（源自 #1925）：`MarkDownRenderer` 文本中嵌套 markdown 代码块导致流卡住 —— 真实使用中"文本 + 代码"混排并不罕见。
- **正面信号**：外部项目主动要求登记采用（austere-axi 为编码代理提供评审页 UI；OpenUI Textual 补齐 Python 终端渲染），说明生成式 UI 在 coding agent 工具链中的采用正在扩大。

---

## 8. 待处理积压

| 条目 | 开启时间 | 等待时长 | 建议 |
|---|---|---|---|
| [Issue #554](https://redirect.github.com/thesysdev/openui/issues/554) + [PR #1912](https://redirect.github.com/thesysdev/openui/pull/1912) | 2026-05-24 | **~6.5 个月** | 社区已完成实现且遵循现有测试框架，尽快 review 合并 —— `good first issue` 闭环直接影响贡献者留存 |
| [PR #1759](https://redirect.github.com/thesysdev/openui/pull/1759) | 2026-11-29 | 12 天 | 数据丢失级修复，建议优先 review（外部贡献者 Shinyaigeek） |
| [PR #1926](https://redirect.github.com/thesysdev/openui/pull/1926) | 2026-12-11 | 0 天 | Bug #1925 的当日修复，尽快合并可避免影响 0.9.0 用户的流式体验 |
| [PR #1927](https://redirect.github.com/thesysdev/openui/pull/1927) | 2026-12-11 | 0 天 | 依赖 #1893 合并后需 rebase 至 `main`，注意分支管理 |
| [PR #1933](https://redirect.github.com/thesysdev/openui/pull/1933) / [PR #1928](https://redirect.github.com/thesysdev/openui/pull/1928) | 2026-12-11 | 0 天 | spec 合规修复，建议纳入 1.3.1 前的 review 批次 |
| [Issue #1924](https://redirect.github.com/thesysdev/openui/issues/1924) | 2026-12-10 | 1 天 | 纯 docs 变更（ADOPTERS.md 登记），快速响应可示好生态伙伴 |
| [Issue #1934](https://redirect.github.com/thesysdev/openui/issues/1934) | 2026-12-11 | 0 天 | 待维护者表态是否接受 docs PR |

---

## 健康度小结

| 维度 | 评估 |
|---|---|
| 交付速度 | ★★★★★ 单日 12 PR 合并 + 2 版本发布，changesets 自动化成熟 |
| 安全响应 | ★★★★★ Critical 漏洞当日闭环 |
| 积压治理 | ★★★★☆ 主动清理 4 个月级老 PR；仍有 7 个 open PR 待消化 |
| 社区响应 | ★★★☆☆ 外部贡献活跃，但今日新开 Issue（#1925/#1934/#1924）均无维护者评论，建议建立新 Issue 24 小时首响机制 |
| 生态势能 | ★★★★☆ 两天内 2 条主动采用登记 + Rust/Python 终端渲染布局 |

**关注点**：1.3.1 发布窗口临近（prompt options + spec 合规），建议优先收敛 #1926、#1759 两个影响用户数据与流式体验的修复。

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render 项目动态日报 · 2026-12-11

> 数据来源：github.com/vercel-labs/json-render 过去 24 小时活动快照

---

## 一、今日速览

项目处于高强度开发冲刺状态：过去 24 小时 PR 更新 9 条（8 条待合并、1 条关闭）、新开 Issue 1 条，但**零版本发布**，大量变更积压在 review 队列中。今日工作呈三条主线：一是贡献者 lahfir 推动的 **braced call-tree 生成流架构重构四件套**（#563–#566），旨在以更省 token 的格式替代 RFC 6902 JSONL patch 流；二是 **MCP 与 Chat SDK 集成能力持续扩展**（#568 / #570 / #561）；三是**安全加固**（PR #559 URL 校验）。同时新增一条安全敏感 Issue（#562：tui peer 依赖范围锁定导致 secret 文本泄露），且尚无维护者回应。整体活跃度：**产出高、合并吞吐低、社区互动偏弱**（新 Issue 0 评论 0 👍），开发高度集中于少数贡献者，review 已成为当前瓶颈。

## 二、项目进展

**今日无 PR 合入主干**，唯一状态变更为 [#569](https://redirect.github.com/vercel-labs/json-render/pull/569) 被关闭。进展主要体现在待合并队列的大幅充实：

**主线 1：braced call-tree 生成流重构（lahfir，4 个 PR 构成完整链路，疑似为相互依赖的 stack）**

- [#563 feat(core)](https://redirect.github.com/vercel-labs/json-render/pull/563)：用 braced call tree 替换默认生成流。原方案大量输出 token 消耗在 RFC 6902 patch envelope、手动元素 ID 与重复 prop key 上；本 PR 替换默认 prompt 与 `SpecStream` compiler，并按 catalog 实际能力精简 prompt 规则。**系列核心，属破坏性变更信号。**
- [#564 refactor(renderers)](https://redirect.github.com/vercel-labs/json-render/pull/564)：将 6 个渲染器包（react / vue / solid / svelte / react-native / ink）与 tui 各自手写的 JSONL patch 循环统一到 core SpecStream compiler，顺带修复 `@json-render/chat` schema 验证丢弃 `state` 字段的 bug。
- [#565 feat(web,examples)](https://redirect.github.com/vercel-labs/json-render/pull/565)：standalone 生成路由接入 `catalog.createStreamTransform()`，聊天路由传入解码 positional component calls 所需的 catalog。
- [#566 docs](https://redirect.github.com/vercel-labs/json-render/pull/566)：同步更新文档、README、skills 与 route parity fixtures，补齐 `createStreamCompiler()` / `createStreamTransform()` 说明。

**主线 2：MCP / Chat SDK 能力扩展**

- [#570 feat(chat)](https://redirect.github.com/vercel-labs/json-render/pull/570)（Railly，今日新开）：新增 `@json-render/chat/mcp` elicitation 桥，将 MCP v2 elicitation 请求（`form` / `url` 模式）映射为 Chat SDK 原生 modal 与卡片，免去 bot 手工转换 JSON Schema 与回验。
- [#568 feat(mcp)](https://redirect.github.com/vercel-labs/json-render/pull/568)：新增 `render-image` 工具（PNG / SVG 输出、`ui` / `image` / `ui+image` 模式、输入校验、尺寸与节点上限、文档与示例齐备）。
- [#561 feat(mcp)](https://redirect.github.com/vercel-labs/json-render/pull/561)：`useJsonRenderApp` 暴露 `partialSpec` / `streaming`，消费 `tool-input` / `tool-input-partial` 通知，修复 MCP host 流式传输期间 iframe 空白的问题。

**主线 3：安全加固**

- [#559 Validate URL props](https://redirect.github.com/vercel-labs/json-render/pull/559)（ctate）：在 `@json-render/core` 引入 `sanitizeUrl` / `isSafeUrl`，默认白名单 http / https / mailto / tel 及相对 URL，拒绝 `javascript:`、`data:` 等 scheme，并应用到全部组件包的 URL prop。

**唯一关闭项**：[#569 feat(chat): toModal and Chat SDK control parity](https://redirect.github.com/vercel-labs/json-render/pull/569)（Railly）于今日关闭（数据无法区分 merged / closed-unmerged）。从主题与时间线推断，**疑似被同日提交、覆盖面更广的 [#570](https://redirect.github.com/vercel-labs/json-render/pull/570)（elicitation 桥 + modal 能力）取代**，建议维护者在 PR 中留言说明关闭原因，方便社区理解。

**量化评估**：24h 内新增/更新 PR 9 条覆盖 core、6 个渲染器、chat、mcp、web、examples、docs 几乎全部子域，属于一次版本级变更的集中酝酿；但零合并、零发布意味着"向前迈进"目前停在 review 门槛前，实际落地进度取决于合并节奏。

## 三、社区热点

本期评论与反应数据整体偏低（新 Issue 0 评论 0 👍，PR 评论数据缺失），以下按主题影响度排序：

| 条目 | 热度驱动因素 |
|---|---|
| [Issue #562](https://redirect.github.com/vercel-labs/json-render/issues/562) | 24h 内唯一新 Issue，且属**安全敏感**主题：tui peer range `^0.2.1` 将 npm 用户钉在会向 `snapshot.screen` 泄露 `agent: "secret"` 明文的 tui 版本上（tui 0.3.0 起已 mask）。作者核心诉求：**安全修复因 peer range 过窄而无法送达终端用户**，期望提升至 `^0.3.0` |
| [PR #563](https://redirect.github.com/vercel-labs/json-render/pull/563) | 默认生成流格式变更，波及所有渲染器与下游集成方，是本期最可能引发讨论的变更 |
| [PR #570 / #569](https://redirect.github.com/vercel-labs/json-render/pull/570)（Railly） | 连续两个 PR 聚焦 chat 交互控件缺口（modal 表单、`Select` / `RadioSelect`、`Actions` 内控件），反映 MCP host + Chat SDK 场景的集成诉求强烈 |
| [PR #559](https://redirect.github.com/vercel-labs/json-render/pull/559)（ctate） | URL 注入防护，安全类变更天然吸引关注 |

## 四、Bug 与稳定性

按严重程度排列（今日无崩溃 / 回归类报告）：

1. **【高】secret 文本泄露 — [Issue #562](https://redirect.github.com/vercel-labs/json-render/issues/562)**
   `@json-render/tui` 0.24.0 的 peer range `tui ^0.2.1` 强制 npm 用户使用 tui < 0.3.0，该版本会在 `snapshot.screen` 中泄露 `agent: "secret"` 明文（属凭据 / 隐私泄露类）。影响面：所有 `@json-render/tui` 0.24.0 + tui 0.2.x 用户。**fix 状态：无关联 PR。** 修复路径明确（package.json 中 peer range 提至 `^0.3.0`），改动极小，适合独立 patch release 快速送达。

2. **【中高·预防性】URL scheme 注入风险 — [PR #559](https://redirect.github.com/vercel-labs/json-render/pull/559)**
   URL prop 此前未做校验，存在 `javascript:` / `data:` 等危险 scheme 注入的潜在 XSS 向量。**fix 状态：本 PR 即修复**（`sanitizeUrl` / `isSafeUrl` + 全组件包应用 + 测试），待合并。

3. **【中】chat schema 丢字段**：`@json-render/chat` 的 schema 在验证时丢弃 `state`，而 renderer 实际读取 `spec.state`，造成状态数据丢失。**fix 状态：已在 [#564](https://redirect.github.com/vercel-labs/json-render/pull/564) 中一并修复。**

4. **【中低】MCP 流式期间 iframe 空白**：体验类缺陷（非崩溃）。**fix 状态：[#561](https://redirect.github.com/vercel-labs/json-render/pull/561) 本身即修复。**

## 五、功能请求与路线图信号

结合 PR 完成度，下一版本候选特性按纳入可能性排序：

1. **braced call-tree 默认生成流**（[#563](https://redirect.github.com/vercel-labs/json-render/pull/563) → [#564](https://redirect.github.com/vercel-labs/json-render/pull/564) → [#565](https://redirect.github.com/vercel-labs/json-render/pull/565) → [#566](https://redirect.github.com/vercel-labs/json-render/pull/566)）：链路完整、覆盖 core → renderers → apps → docs，几乎确定为下一个大版本主打。⚠️ 破坏性变更：默认 prompt 与 SpecStream compiler 被替换，依赖 RFC 6902 JSONL 的集成方需迁移；收益是输出 token 成本大幅下降。
2. **MCP elicitation 桥 + chat 交互控件**（[#570](https://redirect.github.com/vercel-labs/json-render/pull/570)，承接 [#569](https://redirect.github.com/vercel-labs/json-render/pull/569) 诉求）：MCP 生态集成方向明确（与近期 #568、#561 叠加成势），纳入概率高。
3. **MCP 图像渲染工具 `render-image`**（[#568](https://redirect.github.com/vercel-labs/json-render/pull/568)）：校验、限制、文档、示例齐备，成熟度高。
4. **MCP partial tool input 流式**（[#561](https://redirect.github.com/vercel-labs/json-render/pull/561)）：体量小、体验补齐型，纳入概率高。
5. **URL 安全校验**（[#559](https://redirect.github.com/vercel-labs/json-render/pull/559)）：安全类变更通常优先合入，且提供默认白名单 + 集成方自定义 scheme 的兼容设计。
6. **tui peer range 升级**（Issue #562 诉求）：尚无 PR，但改动一行 package.json，大概率以 patch release 形式尽快落地。

## 六、用户反馈摘要

*（本期 Issue/PR 评论数为 0 或缺失，以下反馈提炼自 Issue 报告与 PR 的 Problem 描述，非评论区讨论）*

- **依赖管理痛点**（#562）：npm 用户受 peer range 过窄约束，无法获得上游安全修复——"被钉在有泄露 bug 的依赖版本上"。
- **集成摩擦**（#570 / #569）：Chat SDK bot 作为 MCP host 需手工把 JSON Schema 映射为 modal 输入并回验提交值，样板代码沉重；chat 包仅支持静态卡片，缺 `ModalElement`（text / date / number / choice）与 `Actions` 内 `Select` / `RadioSelect` 控件。
- **流式体验空白**（#561）：MCP host 流式传输工具输入期间 iframe 全程空白，用户感知为"卡死"。
- **输出形态受限**（#568）：MCP host 无法把 spec 渲染为图像（仅有交互式 `render-ui`），限制了非交互分发场景（如存档、导出、静态预览）。
- **总体情绪**：反馈以功能缺口与集成摩擦为主，未见负面情绪或流失信号；但评论/👍 接近零，用户声音进入仓库的渠道偏窄，社区参与度是短板。

## 七、待处理积压

| 条目 | 状态 | 提醒事项 |
|---|---|---|
| [Issue #562](https://redirect.github.com/vercel-labs/json-render/issues/562) | 0 评论 / 0 👍 / 创建 1 天 | **优先级建议最高**：安全敏感（secret 泄露）且无维护者回应、无关联 PR。若随 #563 系列走大版本，patch 修复可能被拖延，建议独立 hotfix（peer range → `^0.3.0`） |
| [PR #559](https://redirect.github.com/vercel-labs/json-render/pull/559) | 创建于 12-09，≥2 天未合并 | 安全加固类变更，建议优先 review 合入 |
| [#563](https://redirect.github.com/vercel-labs/json-render/pull/563) / [#564](https://redirect.github.com/vercel-labs/json-render/pull/564) / [#565](https://redirect.github.com/vercel-labs/json-render/pull/565) / [#566](https://redirect.github.com/vercel-labs/json-render/pull/566) | 8 条 open PR 中的四件套 | 疑似相互依赖的 stack，建议按 #563 → #564 → #565 → #566 顺序评审，避免长期挂起放大 rebase 成本 |
| [#569](https://redirect.github.com/vercel-labs/json-render/pull/569) | 今日关闭 | 关闭原因（疑似被 #570 取代）建议在 PR 内留言说明 |

**结构性观察**：连续多日高产出 + 零发布，8 条 open PR 横跨全部子域，review / merge 吞吐是当前最大瓶颈。若无明确的分批合并策略，积压将持续放大冲突风险并推迟安全修复送达用户的时间。

---

*本日报基于 2026-12-11 前后 24 小时的 GitHub 活动快照生成；评论数缺失的 PR 以主题影响度替代活跃度排序。涉及"#569 被 #570 取代"、"四件套为 stack"等表述为基于内容与时间线的合理推断，请以仓库实际状态为准。*

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目动态日报
**日期：2026-12-11** | 数据来源：github.com/CopilotKit/CopilotKit

---

## 1. 今日速览

CopilotKit 今日整体活跃度**中高**：过去 24 小时共产生 44 条 Issue/PR 更新（PR 38 条、Issue 6 条），但**无新版本发布**，当前处于变更积累期。Bug 清理成效显著——4 个挂起多日的 Bug Issue 同日关闭（含两例安全相关缺陷），而**今日零新增 Bug 报告**，是近期少见的干净窗口。工程重心明显向两条线倾斜：一是 tylerslaton 主导的**大规模文档栈重构**（10+ 个堆叠 PR 今日全部活跃），二是 **Showcase 生态与 CI 基础设施扩展**（Omnara 合作伙伴接入、Depot runner 试点）。需要关注的是待合并 PR 达 27 个，评审积压在持续增长。

---

## 2. 版本发布

今日无新版本发布。近期修复（CopilotChatInput 更新深度、STATE_DELTA 原型污染、Standard Schema 校验等）均已落在 main 分支，预计将在下个版本集中释放。

---

## 3. 项目进展

**Bug 修复落地（管线清空中）**
- [PR #8048](https://redirect.github.com/CopilotKit/CopilotKit/pull/8048)（已关闭）：修复 `CopilotChatInput` 在 50+ 次连续输入事件下的 "Maximum update depth exceeded" 崩溃与丢字问题（跳过无变化的 commandQuery 更新）。对应 [Issue #8045](https://redirect.github.com/CopilotKit/CopilotKit/issues/8045) 同日关闭，从报告到关闭历时 44 天。
- 同日关闭的 [Issue #8071](https://redirect.github.com/CopilotKit/CopilotKit/issues/8071)（STATE_DELTA `__proto__` 原型污染）、[Issue #8070](https://redirect.github.com/CopilotKit/CopilotKit/issues/8070)（Valibot/ArkType 跳过参数校验）、[Issue #8099](https://redirect.github.com/CopilotKit/CopilotKit/issues/8099)（Android RN 流式请求误拒 200 响应）表明 11 月批次的安全/稳定性修复已基本收敛。

**基础设施与生态**
- [PR #8763](https://redirect.github.com/CopilotKit/CopilotKit/pull/8763)：当日创建当日关闭，为 docs.copilotkit.ai 添加 Yandex/Seznam 搜索引擎所有权验证与 IndexNow key，属快速合入的 SEO 基建项。
- [PR #8766](https://redirect.github.com/CopilotKit/CopilotKit/pull/8766)：将合作伙伴 **Omnara** 接入 Showcase 目录与 Dojo 选择器，含生产环境 Railway 部署验证——生态集成持续推进。
- [PR #8765](https://redirect.github.com/CopilotKit/CopilotKit/pull/8765)：试点用 Depot Ubuntu runner 承载 staging 重部署任务，优化 CI 资源调度。

**文档栈重构（今日最大工作量）**
 tylerslaton 的 12+ 个堆叠 PR（[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)–[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)）今日全部更新，覆盖：全站搜索重排、SEO 标题去重、Ask AI 守卫加固、1028 页代码示例逐一验证、431 页指南端到端走查、分框架 Quickstart 重建等。这是一次罕见规模的文档系统性重建，已挂起约 3 周等待评审合并。

**整体判断**：项目向前推进的幅度为**中等偏文档侧重**——核心运行时修复进入收尾，但本月增量主要投在文档与生态侧，而非新功能。

---

## 4. 社区热点

| 条目 | 热度信号 | 状态 |
|---|---|---|
| [Issue #7891](https://redirect.github.com/CopilotKit/CopilotKit/issues/7891) messageFilter repair 缺陷 | 4 条评论，今日更新 | OPEN |
| [Issue #7967](https://redirect.github.com/CopilotKit/CopilotKit/issues/7967) Zod 4 支持诉求 | 4 条评论、2 👍 | OPEN |
| 文档栈 PR 群（#8432–#8486） | 12+ PR 同日活跃 | OPEN |

**诉求分析**：
- **#7891** 指出 `ɵrepairToolCallPairs` 在 call id 复用场景下错配消息对、按 id 去重，并会**覆盖用户在 messageFilter 中已做的编辑**——这直接打击依赖 messageFilter 定制消息流的高级用户，评论区持续有技术深挖，是当前最尖锐的质量议题。
- **#7967** 源于 Zod 安全公告 GHSA-mrhx-c7xc 迫使用户升级 Zod 4，但部分包仍硬依赖 Zod 3，用户被"安全要求"与"依赖锁死"双向夹击，诉求是官方给出受支持的迁移路径。

---

## 5. Bug 与稳定性

今日**无新报 Bug**。既有 Bug 处理情况（按严重程度）：

| 严重度 | Issue | 问题 | 状态 / Fix |
|---|---|---|---|
| 高（安全） | [#8071](https://redirect.github.com/CopilotKit/CopilotKit/issues/8071) | `__proto__` 路径段可静默替换跟踪状态原型（原型污染向） | ✅ 已关闭 |
| 高（安全） | [#8070](https://redirect.github.com/CopilotKit/CopilotKit/issues/8070) | 非 Zod Standard Schema（Valibot/ArkType）工具跳过参数校验 | ✅ 已关闭 |
| 高（可用性） | [#8045](https://redirect.github.com/CopilotKit/CopilotKit/issues/8045) | 快速输入触发 React 更新深度爆炸 + 丢字符 | ✅ 已关闭（[PR #8048](https://redirect.github.com/CopilotKit/CopilotKit/pull/8048)） |
| 中 | [#8099](https://redirect.github.com/CopilotKit/CopilotKit/issues/8099) | Android XHR readyState 跳变导致合法 200 响应被拒 | ✅ 已关闭 |
| 中 | [#7891](https://redirect.github.com/CopilotKit/CopilotKit/issues/7891) | messageFilter repair 错配/去重/回退用户编辑 | ⚠️ 仍开放，**暂无对应 fix PR** |
| 中 | [#8034](https://redirect.github.com/CopilotKit/CopilotKit/issues/8034) | 恢复线程时选中传输占位符而非真实工具结果 | 🔧 修复中（[PR #8075](https://redirect.github.com/CopilotKit/CopilotKit/pull/8075)，已挂起 43 天） |

**稳定性结论**：安全类缺陷清零、崩溃类输入缺陷已修，剩余风险集中在 messageFilter 修复逻辑（#7891）这一深度内部行为上，无 fix PR 是当前最大缺口。

---

## 6. 功能请求与路线图信号

1. **Zod 4 / Standard Schema 统一支持**（[#7967](https://redirect.github.com/CopilotKit/CopilotKit/issues/7967)）：2 👍 + 安全公告驱动 + 相关校验不对称缺陷 #8070 已修复，多个信号叠加，**大概率进入下一版本**。
2. **文档大改版 + SEO 基建**：12+ PR 的文档栈 + 今日快速合入的搜索引擎验证（#8763）+ 站点搜索/Ask AI 加固（[#8434](https://redirect.github.com/CopilotKit/CopilotKit/pull/8434) 顺带修复单路由模式下 JSON 字符串 body 绕过守卫的漏洞），指向一次**面向开发者获客的文档重发布**。
3. **Showcase 合作伙伴扩张**：Omnara 接入（#8766）+ Depot CI 试点（#8765），表明"集成目录 + 一键部署验证"是持续投入的产品方向。
4. **StateManager 正确性**：[PR #8195](https://redirect.github.com/CopilotKit/CopilotKit/pull/8195)（保存 apply 后真实 agent state）若合入，将修掉 STATE_DELTA 滞后一帧与快照收缩后幽灵键问题，属于 runtime 核心改进信号。

---

## 7. 用户反馈摘要

- **E2E/自动化测试用户**（#8045）：v2 `CopilotChat` 自定义 input slot 在工具逐字符插入或自动化打字时丢字符、直接崩溃——影响测试可靠性的高频痛点，现已修复。
- **安全敏感型企业用户**（#7967、#8071、#8070）：三类反馈共同指向"**模型生成内容进入运行时边界缺乏防御**"（`__proto__` 路径、未校验的工具参数）和"依赖安全公告无法落地升级"。这类用户满意度高度依赖版本跟进速度。
- **React Native Android 用户**（#8099）：流式响应在特定 XHR 时序下被误判为网络错误，报错信息还误导性地指向 CORS/DNS——用户被错误日志带偏排查方向。
- **高级定制用户**（#7891）：messageFilter 的输出会被内部 repair 逻辑"撤销"，用户精心构造的过滤规则不生效——信任成本高，尚无解法。
- **正面信号**：文档栈 PR 描述中大量"我们像真实读者一样逐页走查、修复每一步会失败的地方"的投入，侧面反映团队对新手上手体验的重视，这通常转化为期后口碑提升。

---

## 8. 待处理积压（提醒维护者关注）

| 条目 | 挂起时长 | 风险提示 |
|---|---|---|
| [Issue #7891](https://redirect.github.com/CopilotKit/CopilotKit/issues/7891) | **52 天**（10-20 起，4 评论） | 高级用户核心痛点，无 fix PR，且有 #7877 审查结论背书 |
| [Issue #7967](https://redirect.github.com/CopilotKit/CopilotKit/issues/7967) | **48 天**（10-24 起，2 👍） | 绑定 Zod 安全公告，拖越久合规压力越大 |
| [PR #8043](https://redirect.github.com/CopilotKit/CopilotKit/pull/8043) | 44 天 | interrupt 状态被旧 resume 拒绝清空，HITL 场景修复悬置 |
| [PR #8075](https://redirect.github.com/CopilotKit/CopilotKit/pull/8075) | 43 天 | 对应 Issue #8034，评审长期未推进 |
| [PR #8195](https://redirect.github.com/CopilotKit/CopilotKit/pull/8195) | 37 天 | StateManager 核心正确性修复 |
| 文档栈 PR 群 #8432–#8486 | 22–24 天 | 12+ 堆叠 PR 占据评审带宽，是 27 个待合并 PR 积压的主因 |

**积压结构分析**：当前 27 个待合并 PR 中，文档栈占近半且彼此堆叠依赖，建议维护者优先裁决该栈的合并顺序（顶部预览 PR [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) 明确标注"勿直接合并"，仅用于 Railway 预览），避免持续挤压 #8043、#8075、#8195 等运行时修复的评审资源；同时 #7891（52 天）已到需要给出明确处置方案的节点。

---

*本报告基于 2026-12-11 GitHub 快照数据自动生成，PR 评论数因数据源缺失未纳入热度排序。*

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*