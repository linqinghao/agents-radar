# 生成式 UI 生态日报 2026-11-30

> Issues: 11 | PRs: 53 | 覆盖项目: 4 个 | 生成时间: 2026-11-30 07:01 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告

**数据窗口**：2026-11-30（单日快照）｜**覆盖项目**：a2ui、OpenUI、json-render、CopilotKit

---

## 1. 生态全景

生成式 UI 正从「能力演示期」进入「生产就绪攻坚期」：今日三个活跃项目的工程焦点全部落在互操作性、协议版本迁移、可测试性与文档可用性等生产化议题上，而非新能力堆叠。社区贡献质量普遍高于开源平均水平——「报告 bug 即提交修复 PR」的闭环在三日内均有出现（a2ui 的 retz8/ikymory、OpenUI 的 joseimsss/Shinyaigeek），核心用户群已完成从尝鲜者到共建者的转变。生态的共同短板高度一致：**评审带宽**——三项目合计 36 条 PR 待评审、仅 17 条合并/关闭，输入吞吐全面领先消化吞吐，瓶颈在维护者侧而非贡献者侧。分层格局也日趋清晰：a2ui 做协议层、OpenUI 做 SDK/组件层、CopilotKit 做应用框架层、json-render 保持渲染原语层静默。

---

## 2. 各项目活跃度对比

| 项目 | 单日动态 | 新增 Issue | 关闭 Issue | 当日新开 PR | 合并/关闭 PR | 待评审 PR | 发版 |
|---|---|---|---|---|---|---|---|
| **a2ui** | 14 | 1 | 0 | 4 | 1（仅文档） | 10 | 0 |
| **OpenUI** | 32 | 7 | 0 | ≥5 | **15** | 10 | **3**（server 0.6.0 / react-ui 0.20.2 / react-headless 0.20.2） |
| **json-render** | 0 | 0 | 0 | 0 | 0 | — | 0 |
| **CopilotKit** | 18 | 0（1 条活跃） | 0 | 未单列（#8598 为 1 日内提交） | 1 | 16 | 0 |

**派生指标**（更能反映健康度）：

- **Issue→Fix 响应周期**：OpenUI 同日闭环（#1767→#1771）≈ a2ui <2 天（三组样本）≫ CopilotKit #3206 悬置 **291 天**
- **合并:输入比**：OpenUI 15:10（正向消化）｜a2ui 1:11（严重积压）｜CopilotKit 1:17（堆栈待放行）
- **活跃画像**：OpenUI 为「产出型高活跃」（发版+重构落地）；a2ui 为「输入型高活跃」（贡献涌入但评审滞后）；CopilotKit 为「单点工程型」（76% 活动来自 tylerslaton 一人的文档堆栈）；json-render 单日静默，需更长窗口判断。

---

## 3. 共同关注的功能方向

**① 跨客户端 / 跨 Provider 互操作性 —— 最强共识**
- **a2ui** [#4440]：A2UI JSON 以 embedded resource 传输被 Claude for Android 拍平为纯文本，社区共识收敛于「选用兼容面最大的 `structuredContent`」
- **OpenUI** [#1768/#1769]：AG-UI image parts 在 openai/langgraph 出站路径静默丢弃；同一 `src` 在 react-ui 可渲染、intelligent-ui 拒绝
- **CopilotKit** [#8486/#8602]：补齐「前端框架 × 后端」全组合 quickstart，iMessage/WhatsApp/SMS/RCS 四渠道接入

用户已在真实多端环境部署生成式 UI，互操作从加分项变为落地第一门槛。

**② 可测试性与调试基础设施**
- **a2ui** [#4445/#4449]：为渲染元素添加 `data-a2ui-id` 稳定标记，成对覆盖 React/Angular，服务测试、devtools 与 Composer
- **OpenUI** [#1767]：chart 组件在 jsdom 崩溃且报错误导；贡献者 synergiator 明确将「jsdom 可测试性」列为核心诉求
- **CopilotKit** [#8468]：431 篇指南用 Playwright + mock LLM 逐步自动验证

生成式 UI 输出的非确定性，使可定位、可复现的测试设施成为刚需。

**③ 错误信息诚实度与分级**
- **a2ui** [#4450]：`${description}` 字面量泄漏进 agent 可见组件签名
- **OpenUI** [#1711] excess-args 误报 error、[#1747] 查询失败误报 "0 rows"、[#1769] 拒绝源误报 `loaded` 状态
- **CopilotKit**：各框架 quickstart「第一步即失败」

对 agent-facing API 而言，错误语义污染会直接影响模型行为，正成为基础设施的硬指标。

**④ 文档与示例的开箱可用性**
- **a2ui** 用户不满集中于「示例在真实客户端中的开箱可用性」；**OpenUI** 推进 #1746 示例/cookbook 全量迁移；**CopilotKit** 投入千页级端到端文档审计。三项目同步在文档上重仓。

**⑤ AI 辅助工程缓解评审瓶颈**
- **a2ui** [#4454] 试点 AI PR 代码评审；**CopilotKit** 用 mock LLM 批量验证文档；**OpenUI** 的 Changesets 自动发版链路成熟。

---

## 4. 差异化定位分析

| 维度 | a2ui | OpenUI | CopilotKit | json-render |
|---|---|---|---|---|
| **生态层级** | 协议层 | SDK/组件层 | 应用框架层 | 渲染原语 |
| **技术路线** | 中立 JSON 协议 + 多渲染器生态（Material 3 Expressive 等）+ surface/消息协议版本化（v0.9→v1.0） | React monorepo（react-ui / react-headless / intelligent-ui / server）+ AG-UI 多 provider 适配 | 全栈运行时 + HITL 工作流 + 多消息渠道 |
| **目标用户** | 渲染器作者、MCP 客户端实现方、多语言 SDK 使用者 | React/全栈开发者，构建多 provider agent 应用 | 面向终端用户交付 AI 产品的工程团队（Vue/Angular/RN 为一等公民） |
| **今日焦点** | 版本迁移安全、移动端互操作、token 成本（宏机制） | server SDK 结构化重构收官、能力矩阵补齐 | 文档工程化、端点安全加固、渠道运营 |
| **成熟度信号** | v1.0 协议获第三方渲染器落地，spec-first 开发 | 一周内 0.5.3→0.6.0，测试/文档/发版随重构同步 | 千页文档可自动验证，商业化 wait-list 漏斗运转 |

**关键差异**：a2ui 的社区动态中出现 gspencergoog、Google ADK、Angular、Claude 客户端实测等信号，其定位是**跨客户端中立协议**（传输载体选择、协议版本校验均围绕此展开）；OpenUI 走**自建组件体系 + provider 适配**路线，工程化程度最高；CopilotKit 呈明显**产品化/商业化**取向（早期访问渠道、wait list、多渠道触达），当前处于质量攻坚而非功能扩张期。

---

## 5. 社区热度与成熟度

**今日热度排序**：OpenUI（32 动态）> CopilotKit（18）> a2ui（14）> json-render（0）

- **OpenUI · 快速迭代期**：单日 15 条合并 + 3 个发版，核心维护者执行力强（五层重构栈单日落地 4 层）。风险在于「双速社区」——内部高速运转的同时，外部贡献长尾失管（Agno AgentOS PR 挂起 **~3 个月** 0 回应，配对 PR 因流程规则被关闭且缺引导）。
- **a2ui · 高质量共建期**：issue 平均获修复 PR 周期不足 2 天，多位报告者自带修复与根因分析，参与深度罕见；但合并吞吐仅 1 条/日，10 条 PR 全部待评审，典型「开发产能 > 评审产能」。
- **CopilotKit · 维护者单点工程期**：社区通道畅通（2 条外部修复 PR），但 issue 消化近乎停滞（今日 0 关闭、#3206 悬置 291 天），高阶长尾诉求易被主线工程挤占。
- **json-render**：单日无活动，稳定或静默，建议拉长观察窗口再评估。

**成熟度判断**：a2ui 处于协议标准化阶段（版本共存摩擦本身是生态成熟的标志）；OpenUI 工程成熟度最高（重构、测试、文档、发版四同步）；CopilotKit 用户规模成熟但正偿还质量债。

---

## 6. 值得关注的趋势信号

1. **互操作性是当前头号战场**。embedded resource 被客户端拍平、多 provider 路径静默丢数据，都是「demo 能跑、生产翻车」的典型场景。**参考价值**：选型时优先验证目标客户端/provider 组合是否被实测支持，警惕静默降级路径。

2. **静默失败零容忍**。被拒图片报 `loaded`、失败查询报 "0 rows"、出错仍整体渲染——用户对「报错诚实」的要求正从道德期望变为验收标准。构建生成式 UI 基础设施时，错误分级与状态如实上报应进入设计阶段而非补丁阶段。

3. **Agent 可消费文档成为新基建**。CopilotKit 对 `llms-full.txt`、MCP `get_page` 的专项投入表明：文档正从「给人读」扩展为「给 agent 读」的 API。对生成式 UI 项目尤其关键——其文档本身就是 agent 的工具面。

4. **评审带宽成为行业级瓶颈，AI 辅助评审是解药也是信号**。三项目 36 条 PR 待评审、人肉吞吐全面不足；a2ui 试点 AI PR 评审、CopilotKit 用 mock LLM 批量验证 431 篇指南。预示 AI code review 工具在大型开源仓库的落地窗口已经打开。

5. **Token 成本与推理延迟进入显式工程化**。a2ui 的宏机制（让 LLM 输出单个高层组件调用而非冗长组件树）配合 `inference-latency` 标签密集出现，提示竞争维度正从「能渲染什么」转向「让模型少写多少」。

6. **CLI 数据安全警钟**。OpenUI #1758（`create . --example` 删除用户 `.git`/`.vscode`）属灾难级体验——脚手架类工具的「预检白名单与实际行为一致性」值得所有 CLI 项目自查。

**选型速查**：需要跨客户端中立协议或自建渲染器 → a2ui；React 技术栈 + 多 provider agent 应用 → OpenUI；全栈框架 + HITL + 多渠道触达终端用户 → CopilotKit；轻量 JSON→UI 渲染原语 → json-render（建议先验证活跃度）。

---

*本报告基于单日 GitHub 公开动态，跨项目口径以各仓库日报原文为准；单日数据对趋势判断的置信度有限，建议结合 7–30 天滚动窗口复核。*

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目日报 · 2026-11-30

**数据来源**：github.com/a2ui-project/a2ui 过去 24 小时 GitHub 动态

---

## 1. 今日速览

过去 24 小时仓库共产生 **14 条动态**（3 条 Issue 更新 + 11 条 PR 更新），其中今日新开 1 条 Issue（[#4455](https://redirect.github.com/a2ui-project/a2ui/issues/4455)）和 4 条 PR（[#4453](https://redirect.github.com/a2ui-project/a2ui/pull/4453)、[#4454](https://redirect.github.com/a2ui-project/a2ui/pull/4454)、[#4456](https://redirect.github.com/a2ui-project/a2ui/pull/4456)、[#4457](https://redirect.github.com/a2ui-project/a2ui/pull/4457)），输入侧活跃度处于高位。今日**无新版本发布**，唯一关闭的 PR 为文档类更新（[#4424](https://redirect.github.com/a2ui-project/a2ui/pull/4424)），另有 10 条 PR 待评审、3 条 Issue 全部保持 OPEN 且多数处于 `needs-triage` 状态——**评审/分流吞吐量明显落后于贡献输入，是当前项目健康度的首要短板**。技术焦点集中在三条线：web_core 协议版本校验（#4451 → #4452）、Claude for Android 互操作（#4440 → #4457）、Python SDK 宏异步展开与推理延迟优化（#4455 → #4456）。社区贡献质量突出，多组「报告 bug 即提交修复」的闭环（retz8、ikymory 等）表明核心用户群已进入深度共建阶段。

---

## 2. 项目进展

### 今日合并/关闭（1 条）
- **[#4424](https://redirect.github.com/a2ui-project/a2ui/pull/4424)** docs: Material 3 Expressive 渲器列表更新至 v1.0 — 今日唯一关闭的 PR，将社区渲染器表格中 `@language-lit/material3-expressive-a2ui` 的支持版本更新为 v1.0。虽是文档级改动，但确认了 **v1.0 协议在第三方生态侧的落地进展**。

### 修复链快速推进（待评审）
- **Issue → Fix PR 响应周期 < 2 天**：
  - [#4440](https://redirect.github.com/a2ui-project/a2ui/issues/4440)（11-28 报告）→ [#4457](https://redirect.github.com/a2ui-project/a2ui/pull/4457)（今日提交，gspencergoog）：根因定位为 A2UI JSON 置于 `EmbeddedResource` 中被 Claude for Android 拍平为纯文本，且两个 Angular 视图在 `ui/initialize` 误发 `clientInfo` 而非 `appInfo`；修复迁移至 `structuredContent` 并补齐 `appInfo`。
  - [#4451](https://redirect.github.com/a2ui-project/a2ui/issues/4451)（11-29 报告）→ [#4452](https://redirect.github.com/a2ui-project/a2ui/pull/4452)（报告者本人同日提交、今日活跃）：web_core 将拒绝版本与 surface 不匹配的 `updateComponents` / `updateDataModel` / `deleteSurface` 消息。
  - [#4455](https://redirect.github.com/a2ui-project/a2ui/issues/4455)（今日提出）→ [#4456](https://redirect.github.com/a2ui-project/a2ui/pull/4456)（今日提交）：spec 与实现同日完成，spec-first 开发模式显著。
- **长线 PR 回暖**：[#4052](https://redirect.github.com/a2ui-project/a2ui/pull/4052)（11-08 开启，已 22 天）今日有更新，流式部分视图能力（`get_partial_components()`）仍在推进；[#4431](https://redirect.github.com/a2ui-project/a2ui/pull/4431)（零依赖目录模型）持续活跃。

### 进度评估
今日实际合入量小（仅文档），但管道内 10 条待合并 PR 覆盖 1 个核心正确性修复、1 个互操作修复和多项功能/基础设施增强，若评审放行，短期内可集中释放一批改进。以「issue 平均获得修复 PR 的周期不足 2 天」衡量，**项目推进速度受限于评审带宽而非开发产能**。

---

## 3. 社区热点

- **今日最热：[#4440](https://redirect.github.com/a2ui-project/a2ui/issues/4440)（3 条评论，0 关闭）** — umb0o 在为个人 **Angular MCP Apps 库**构建 A2UI 示例时，发现 `a2ui-in-mcpapps` 计数器示例在 Claude for Android (1.261124.19) 中视图空白，A2UI 消息以 `application/a2ui+json` embedded resource 形式返回后被客户端拍平为纯文本。
  **诉求分析**：真实用户正把 A2UI 带入主流移动端 MCP 客户端，「跨客户端互操作」是当前最现实的落地门槛。3 条评论的讨论热度 + gspencergoog 今日直接给出根因分析与修复 PR，显示社区对此问题的高度共识：**传输载体应选择兼容面最大的 `structuredContent`，而非依赖客户端对 embedded resource 的处理方式**。
- **次热：[#4451](https://redirect.github.com/a2ui-project/a2ui/issues/4451)（1 条评论）** — 协议版本混用安全问题，报告者 retz8 同步提交修复 PR #4452，属于高质量贡献模式的典型样本。

---

## 4. Bug 与稳定性

按严重程度排列（今日无崩溃/数据丢失类报告，全部为正确性与互操作问题）：

| 严重度 | 问题 | 影响范围 | 修复状态 |
|---|---|---|---|
| **高** | [#4451](https://redirect.github.com/a2ui-project/a2ui/issues/4451) web_core 将消息应用于不同协议版本创建的 surface | 核心运行时正确性：v0.9 消息作用于 1.0 surface 时按错误规则判定与渲染 | ✅ 已有修复 PR [#4452](https://redirect.github.com/a2ui-project/a2ui/pull/4452)，待评审 |
| **中高** | [#4440](https://redirect.github.com/a2ui-project/a2ui/issues/4440) Claude for Android 中 embedded resource 以纯文本到达视图，渲染空白 | 主流客户端互操作，影响移动端所有示例用户 | ✅ 已有修复 PR [#4457](https://redirect.github.com/a2ui-project/a2ui/pull/4457)，待评审 |
| **中** | [#4450](https://redirect.github.com/a2ui-project/a2ui/pull/4450) schema helper 描述未插值，字面文本 `${description}` 泄漏进 agent 可见组件签名 | agent-facing API 质量，可能污染模型对组件的理解 | ✅ 修复即 PR 本身，待评审 |
| **低** | [#4453](https://redirect.github.com/a2ui-project/a2ui/pull/4453) 示例 agents 对 ADK SSE 响应重复读取（部分事件 + 最终完整事件双重产出） | 仅 samples | ✅ 修复即 PR 本身，待评审 |
| **低** | CI 回归：`v1beta` API 版本回归导致每周 CI 报错 | CI 稳定性 | ✅ 随 [#4454](https://redirect.github.com/a2ui-project/a2ui/pull/4454) 顺带修复 |

**稳定性结论**：今日 4 个 bug 中 4 个已有对应修复 PR，闭环率 100%，但**全部停留在待评审状态**，实际到达用户尚需评审放行。

---

## 5. 功能请求与路线图信号

- **宏展开异步化/并行化（最可能进入下一版本）**：Issue [#4455](https://redirect.github.com/a2ui-project/a2ui/issues/4455) 请求 Python SDK 支持 async `@macro` 函数与并行展开，标签含 `inference-latency`；实现 PR [#4456](https://redirect.github.com/a2ui-project/a2ui/pull/4456) 当日提交。动机明确：让 LLM 输出单个高层组件调用而非冗长原始组件树，**直指 token 成本与推理延迟优化**。
- **渲染元素可定位标记（工程基础设施方向）**：PR [#4445](https://redirect.github.com/a2ui-project/a2ui/pull/4445)（web_core/react）与 [#4449](https://redirect.github.com/a2ui-project/a2ui/pull/4449)（angular）为渲染元素添加 `data-a2ui-id`，服务测试、devtools 与 A2UI Composer。两 PR 相互配套、覆盖三大前端框架，**预示 devtools 与 agent 测试生态是下一步成体系的投入方向**。
- **TS SDK 依赖解耦（架构方向）**：PR [#4431](https://redirect.github.com/a2ui-project/a2ui/pull/4431) 引入零依赖目录模型，将 Zod 从 `@a2ui/web_core`、`@a2ui/agent`、`@a2ui/react`、`@a2ui/angular` 四个包的核心解耦。
- **流式部分视图（长线推进）**：PR [#4052](https://redirect.github.com/a2ui-project/a2ui/pull/4052) 解决流式传输中父组件引用未到达子组件导致可用内容被扣留的问题，open 22 天仍活跃。
- **AI 辅助工程效率**：PR [#4454](https://redirect.github.com/a2ui-project/a2ui/pull/4454) 引入基于 Antigravity Managed Agent API 的按需 AI PR 代码评审试点——若落地，有望直接缓解当前评审带宽不足的核心痛点。

**路线图信号汇总**：`inference-latency` 标签在 #4455/#4456 密集出现，提示推理延迟优化是当前明确的主题方向；devtools/可测试性相关 PR 成对出现，显示基础设施投入的连续性。

---

## 6. 用户反馈摘要

- **真实使用场景**：社区用户已进入生产化探索期——umb0o 维护 Angular MCP Apps 库并在 Claude for Android 上实测（[#4440](https://redirect.github.com/a2ui-project/a2ui/issues/4440)）；贡献者基于 Google ADK SSE 流式模式构建示例 agents（[#4453](https://redirect.github.com/a2ui-project/a2ui/pull/4453)）。
- **痛点 1 · 跨客户端兼容**：A2UI 消息以 embedded resource 传输时被部分客户端拍平为文本，用户期望「在任何 MCP 客户端直接跑起来」。
- **痛点 2 · 协议版本共存安全**：v0.9 与 v1.0 并存期间的消息路由正确性（[#4451](https://redirect.github.com/a2ui-project/a2ui/issues/4451)）反映存量部署迁移的现实压力。
- **痛点 3 · 延迟与 token 成本**：宏机制的动机（「让 LLM 输出单个高层组件调用而非冗长原始组件树」）是 agent 开发者对推理延迟与输出量的典型关切。
- **痛点 4 · 可测试性与调试**：渲染元素缺少稳定标记，导致测试、devtools、Composer 类工具无法定位元素（#4445/#4449）。
- **正面信号**：问题报告质量高（附精确客户端版本号 1.261124.19、完整复现步骤、根因分析），多位报告者自带修复 PR，参与深度超出一般开源项目平均水平，用户满意度与投入度俱佳；不满意点集中于**示例代码在真实客户端中的开箱可用性**。

---

## 7. 待处理积压

- **[#4052](https://redirect.github.com/a2ui-project/a2ui/pull/4052)** fix(core): 暴露已校验的部分组件视图 — 开启于 11-08，**已挂起 22 天未合并**，为仓库最年长活跃 PR，涉及核心 SDK 流式能力，**建议维护者优先评审**。
- **[#4431](https://redirect.github.com/a2ui-project/a2ui/pull/4431)** feat(typescript): 零依赖目录模型 — 开启 3 天，改动面横跨 4 个 TS 包，属大型架构变更，宜尽早介入评审以避免长期漂移后的大规模 rebase。
- **待 triage 队列偏长**：Issue #4440、#4451 处于 `needs-triage`；PR [#4450](https://redirect.github.com/a2ui-project/a2ui/pull/4450)、[#4452](https://redirect.github.com/a2ui-project/a2ui/pull/4452)、[#4453](https://redirect.github.com/a2ui-project/a2ui/pull/4453)、[#4445](https://redirect.github.com/a2ui-project/a2ui/pull/4445)、[#4449](https://redirect.github.com/a2ui-project/a2ui/pull/4449) 均待分类/待评审。
- **积压画像与健康建议**：当前 10 条 PR 全部待合并、3 条 Issue 全部未关闭、今日 0 条 Issue 关闭，合并吞吐（1 条/日）远低于输入吞吐。建议：(1) 扩容 reviewer 或明确评审 SLA；(2) 加速落地 [#4454](https://redirect.github.com/a2ui-project/a2ui/pull/4454) 的 AI 辅助评审试点以缓解瓶颈；(3) 对 #4440、#4451 等「已有修复 PR」的 issue 建立追踪闭环，避免 issue 与 PR 状态脱节。

---

*本报告基于 GitHub 公开动态自动生成，具体合并状态以仓库实际为准。*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目动态日报

**仓库**: [thesysdev/openui](https://github.com/thesysdev/openui) | **日期**: 2026-11-30

---

## 1. 今日速览

- 过去 24 小时项目处于**高度活跃状态**：25 条 PR 更新（10 条待合并、15 条合并/关闭）、7 条 Issue 更新（全部为新增/活跃，0 条关闭）、3 个新版本发布。
- 核心主线取得决定性进展：`@openuidev/server` 的五层堆叠式重构栈（重构 → 测试 → conversations → 文档）中已有 4 层合并进主干，并随 **server@0.6.0** 正式发布，仅剩 dashboard tools 层（[#1736](https://redirect.github.com/thesysdev/openui/pull/1736)）待合并。
- 社区参与质量较高：外部贡献者 **synergiator** 单日提交 4 个高质量 Issue（附 3 个配对 PR）；**joseimsss** 在 #1767 报告当天即提交修复 PR；**Shinyaigeek** 报告 CLI 数据破坏级 Bug 并自附修复。
- 风险信号：Bug 流入速度（7 新增/0 关闭）快于消化速度，图像内容处理在三个包中存在三套不一致策略，需关注收敛节奏。

**活跃度评级：高**（核心维护者主导大重构落地 + 多名外部贡献者形成 bug→fix 闭环 + 自动化发版链路运转顺畅）。

---

## 2. 版本发布

| 包名 | 版本 | 类型 | 来源 PR |
|---|---|---|---|
| [@​openuidev/server](https://redirect.github.com/thesysdev/openui/pull/1720) | 0.6.0 | **Minor** | [#1720](https://redirect.github.com/thesysdev/openui/pull/1720) |
| [@​openuidev/react-ui](https://redirect.github.com/thesysdev/openui/pull/1747) | 0.20.2 | Patch | [#1747](https://redirect.github.com/thesysdev/openui/pull/1747) |
| @​openuidev/react-headless | 0.20.2 | Patch（无变更） | — |

**@​openuidev/server@0.6.0（重点）**
- **新增**：`OpenUIClient` 上的 Autofix 客户端 API —— `openui.chat.createAutofix({ library ... })`，来自 [#1720](https://redirect.github.com/thesysdev/openui/pull/1720)。
- **底层重构**：feature folders + 单一构建，解决了 server 包"逐功能堆叠、辅助函数重复"的结构性债务。
- 同栈合并的 [#1707](https://redirect.github.com/thesysdev/openui/pull/1707)（`openui.conversations` / `openui.chat` / `openui.langgraph`）已进入主干，能力随 0.6.x 提供。
- **迁移注意**：无 semver 破坏性变更，但旧 helper 已进入弃用路径——生态迁移工作在 [#1746](https://redirect.github.com/thesysdev/openui/pull/1746) 进行中，完整的 server reference 文档已随 [#1750](https://redirect.github.com/thesysdev/openui/pull/1750) 落地，建议尽快参照迁移。

**@​openuidev/react-ui@0.20.2**：查询失败时在 Sources 详情中展示真实错误，而非误导性的 "No rows returned · 0 rows · 0 fields"（来自 [#1747](https://redirect.github.com/thesysdev/openui/pull/1747)）。

**@​openuidev/react-headless@0.20.2**：无实际变更，为与 react-ui 保持版本对齐的发版。

---

## 3. 项目进展

### Server SDK 重构栈收官（今日最大进展）

五层堆叠 PR 中四层已合并，均为 AbhinRustagi 主导：

| 层级 | PR | 状态 | 内容 |
|---|---|---|---|
| 1 | [#1720](https://redirect.github.com/thesysdev/openui/pull/1720) | ✅ 已合并（随 0.6.0 发布） | feature folders 重构 + client Autofix |
| 2 | [#1745](https://redirect.github.com/thesysdev/openui/pull/1745) | ✅ 已合并 | 重构部分测试覆盖 |
| 3 | [#1707](https://redirect.github.com/thesysdev/openui/pull/1707) | ✅ 已合并 | `openui.conversations` 等会话读取 API |
| 4 | [#1750](https://redirect.github.com/thesysdev/openui/pull/1750) | ✅ 已合并 | 完整 server reference 文档 |
| 5 | [#1736](https://redirect.github.com/thesysdev/openui/pull/1736) | ⏳ 待合并 | dashboard agent 工具（framework tools / MCP） |

**整体评估**：单日合并/关闭 15 个 PR，server SDK 从"逐功能堆叠"演进为结构化、有测试、有完整文档的 SDK，项目向前推进了一大步。下一步明确为"补齐能力矩阵 + 生态迁移"（见第 6 节）。

### 修复、文档与示例生态

- [#1747](https://redirect.github.com/thesysdev/openui/pull/1747) — react-ui Sources 错误展示修复，已发布 0.20.2。
- [#1728](https://redirect.github.com/thesysdev/openui/pull/1728) — docs 包 lint/format 修复并接入 CI（此前两项检查在 main 上失败且无 CI 兜底）。
- [#1716](https://redirect.github.com/thesysdev/openui/pull/1716) / [#1735](https://redirect.github.com/thesysdev/openui/pull/1735) — `assistant-ui-dashboards` 示例升级至 react-ui 0.20.0、支持流式 dashboard 工具，并顺带修复了 #1716 的 `build-examples` 失败。
- [#1761](https://redirect.github.com/thesysdev/openui/pull/1761) — Changesets 自动发版 PR，触发上述三个版本。

### 注意：被关闭但非合并的 PR

- [#1764](https://redirect.github.com/thesysdev/openui/pull/1764) / [#1765](https://redirect.github.com/thesysdev/openui/pull/1765) / [#1766](https://redirect.github.com/thesysdev/openui/pull/1766) — synergiator 的三个 PR 因 **`[needs-linked-issue]`** 被关闭，对应 Issue（#1767–#1770）在其后补建。这不是拒绝贡献，而是流程摩擦点：维护者宜明确引导重新提交/重启方式（详见第 5、8 节）。
- [#1738](https://redirect.github.com/thesysdev/openui/pull/1738) — Sources 文档拆分 PR 今日关闭，基 PR #1729 已合并、分支已 rebase，建议维护者确认是已吸收进文档还是需重新打开。

---

## 4. 社区热点

今日评论数最高的讨论：

1. **[#1687](https://redirect.github.com/thesysdev/openui/issues/1687)**（2 条评论）— 图表小数刻度标签重复问题。11-21 提出、11-29 仍活跃，是当前持续讨论时间最长的 Issue，反映数据可视化精度场景（0.01–0.03 速率类数据）的真实需求。
2. **[#1711](https://redirect.github.com/thesysdev/openui/issues/1711)**（1 条评论、1 👍）— `lang-core` 的 `excess-args` 错误分级问题：元素完整渲染、多余参数被丢弃，按 `ValidationError` 文档约定应为 warning 却报 error。有社区点赞，说明共鸣存在。

**今日更突出的社区动态是"行为"而非"评论数"**：

- **synergiator 单日 4 Issue + 3 配对 PR**（[#1767](https://redirect.github.com/thesysdev/openui/issues/1767)、[#1768](https://redirect.github.com/thesysdev/openui/issues/1768)、[#1769](https://redirect.github.com/thesysdev/openui/issues/1769)、[#1770](https://redirect.github.com/thesysdev/openui/issues/1770)）：诉求高度一致——**跨包一致性（AG-UI 多 provider 互操作）与可测试性（jsdom 环境）**，这是 agent 生态开发者选择基础设施时的核心考量。
- **joseimsss 当日响应**：在 #1767 报告数小时内提交修复 [#1771](https://redirect.github.com/thesysdev/openui/pull/1771)，形成"报告→陌生贡献者修复"的同日闭环，是社区健康度的强信号。
- **Shinyaigeek 报告即修复**：[#1758](https://redirect.github.com/thesysdev/openui/issues/1758) + [#1759](https://redirect.github.com/thesysdev/openui/pull/1759)。

---

## 5. Bug 与稳定性

按严重程度排列：

| # | 严重度 | 问题 | 状态 / Fix PR |
|---|---|---|---|
| 1 | **高（数据破坏）** | [#1758](https://redirect.github.com/thesysdev/openui/issues/1758)：`openui create . --example` 会删除当前目录下 `.git`、`.vscode`、`.claude` 等预检明确允许保留的文件夹 | ✅ 已有 fix PR [#1759](https://redirect.github.com/thesysdev/openui/pull/1759)（待合并） |
| 2 | **高（静默数据丢失）** | [#1768](https://redirect.github.com/thesysdev/openui/issues/1768)：`react-headless` 出站格式（openai / openai-conversation / langgraph）静默丢弃 AG-UI image parts，图片消息回传 provider 时丢失 | ⚠️ 配对 PR [#1765](https://redirect.github.com/thesysdev/openui/pull/1765) 已因流程关闭，待重启 |
| 3 | **中（行为不一致 + 状态误报）** | [#1769](https://redirect.github.com/thesysdev/openui/issues/1769)：`intelligent-ui` Photo 拒绝 data: URI（仅接受绝对 http(s)），且对被拒源报 `data-state "loaded"` | ⚠️ 配对 PR [#1766](https://redirect.github.com/thesysdev/openui/pull/1766) 已因流程关闭，待重启 |
| 4 | **中（测试环境崩溃 + 错误误导）** | [#1767](https://redirect.github.com/thesysdev/openui/issues/1767)：chart 组件在 jsdom 中因 `usePrintContext` 每次挂载调用 `window.matchMedia` 而崩溃，报错伪装成 "Maximum update depth exceeded" | ✅ 已有社区 fix PR [#1771](https://redirect.github.com/thesysdev/openui/pull/1771)（同日提交，待合并） |
| 5 | **中（图表正确性）** | [#1687](https://redirect.github.com/thesysdev/openui/issues/1687)：小数数值时刻度标签重复打印 | ❌ 报告 9 天，无 fix PR，0.20.2 未修 |
| 6 | **低（错误分级）** | [#1711](https://redirect.github.com/thesysdev/openui/issues/1711)：`excess-args` 无 severity 误报为 error | ❌ 报告 7 天，无 fix PR |

**今日新增 Bug 的结构性主题**：图像内容处理在 monorepo 中存在三条路径三套策略（`react-ui` 不校验直传 `<img>`、`intelligent-ui` 仅 http(s)、`react-headless` 出站丢弃 image parts）——建议作为专项收敛，而非逐个修补。

---

## 6. 功能请求与路线图信号

结合已合并/待合并 PR，下一版本（server 0.7.0 候选）轮廓已较清晰：

- **[#1736](https://redirect.github.com/thesysdev/openui/pull/1736)（待合并，栈顶）** — dashboard 自带 agent 工具（`create_dashboard` / `edit_dashboard` / `get_dashboard`），支持 framework tools 或 MCP，让应用不再手写工具定义。**最接近落地**。
- **[#1763](https://redirect.github.com/thesysdev/openui/pull/1763)（待合并）** — 补齐 SDK 能力矩阵：LangGraph Autofix + AI SDK conversations，并修复影响三个 SDK 的流式 Autofix bug。
- **[#1746](https://redirect.github.com/thesysdev/openui/pull/1746)（待合并）** — cookbooks、Autofix 示例、`openui create` 模板全面迁移至新 server API，清除 deprecated helpers。**0.6.0 发布后已具备合并条件**（#1716 明确依赖 npm 上版）。
- **[#1770](https://redirect.github.com/thesysdev/openui/issues/1770)** — illustration-assistant cookbook 提案：模型在回答中途自行决定插入视觉、写入 `Query()` 工具调用、图片作为类型化节点渲染。这是对 generative-UI 核心卖点的展示型提案，配对 PR [#1764](https://redirect.github.com/thesysdev/openui/pull/1764) 待重启，若被采纳将与 #1746 的 cookbook 迁移形成合力。
- **长期信号**：[#1063](https://redirect.github.com/thesysdev/openui/pull/1063) / [#1064](https://redirect.github.com/thesysdev/openui/pull/1064)（Agno AgentOS 适配）暂无维护者回应（见第 8 节）。

---

## 7. 用户反馈摘要

**真实痛点**（从 Issue 描述与评论提炼）：

- **跨 SDK/跨包一致性**是最集中的痛点：同一 `src` 在 `react-ui` 渲染、在 `intelligent-ui` 静默显示占位图（#1769）；AG-UI 图片消息在 openai/langgraph 出站路径消失（#1768）。用户在构建多 provider agent 应用，对"静默降级"零容忍。
- **测试体验**：开发者普遍在 jsdom 中单测 React 组件，chart 因缺 `matchMedia` stub 崩溃且报错误导（#1767），排查成本高。
- **CLI 数据安全**：`create . --example` 删 `.git` 对开发者是灾难级体验（#1758）。
- **错误信息诚实度**：Sources 把失败查询报成 "0 rows"（#1747，已修复）；`excess-args` 在程序实际成功时报 error（#1711）。

**使用场景画像**：AG-UI 多 provider（OpenAI / LangGraph / AI SDK）互操作、assistant-ui + 仪表盘集成、通过 `npx @​openuidev/cli create --example` 上手。

**满意信号**：示例脚手架路径被实际使用并持续获得维护（#1716/#1735）；发版节奏快（server 一周内 0.5.3 → 0.6.0，monorepo 版本同步整洁）。

**不满信号**：两个非今日新增的 bug（#1687 持续 9 天、#1711 持续 7 天）尚无修复踪迹；社区 PR 因 `needs-linked-issue` 流程被关闭且缺少清晰引导。

---

## 8. 待处理积压

| 项目 | 年龄 | 状态 | 建议 |
|---|---|---|---|
| [#1063](https://redirect.github.com/thesysdev/openui/pull/1063) + [#1064](https://redirect.github.com/thesysdev/openui/pull/1064)（Agno AgentOS 适配器 + 示例） | **~3 个月**（2026-08-24 起） | 0 评论 / 0 👍，维护者无回应 | **最需关注**：要么纳入 roadmap 给出评审计划，要么明确关闭，避免贡献者无限等待 |
| [#1687](https://redirect.github.com/thesysdev/openui/issues/1687)（图表刻度重复） | 9 天 | 2 条评论，无 fix PR | 可指定 owner 或标记 good first issue |
| [#1711](https://redirect.github.com/thesysdev/openui/issues/1711)（excess-args 分级） | 7 天 | 1 👍，无 fix PR | 修复成本低（补 severity 字段），适合快速消化 |
| [#1767](https://redirect.github.com/thesysdev/openui/issues/1767) / [#1768](https://redirect.github.com/thesysdev/openui/issues/1768) / [#1769](https://redirect.github.com/thesysdev/openui/issues/1769) / [#1770](https://redirect.github.com/thesysdev/openui/issues/1770) | 今日 | 配对 PR 被流程关闭 | 维护者宜尽快说明 PR 重启路径，挽留高质量贡献者 synergiator |
| [#1738](https://redirect.github.com/thesysdev/openui/pull/1738)（Sources 文档） | 今日关闭 | 合并状态不明 | 确认是否需要重新打开 |

---

## 健康度小结

**优势**：发版节奏快且自动化（Changesets 链路成熟）；核心维护者执行力强（单日落地 5 层重构栈中的 4 层）；社区出现"报告→修复"同日闭环。

**风险**：Issue 消化速度落后于流入（今日 7 新增 / 0 关闭）；图像处理策略分散在三个包中缺乏统一设计；PR 审查带宽可能成为瓶颈（3 个月未响应的 Agno PR 是前车之鉴）。

*数据截至 2026-11-30，来源为 OpenUI 仓库过去 24 小时 GitHub 活动。*

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目动态日报

**报告日期**： 2026-11-30 | **数据窗口**： 过去 24 小时 | **数据源**： github.com/CopilotKit/CopilotKit

---

## 一、今日速览

今日项目呈现 **“文档攻坚、代码静默”** 的鲜明格局：过去 24 小时共 17 条 PR 有活动（16 条待合并、1 条关闭），但高度集中于同一场文档体系化重构——tylerslaton 一人贡献 13 条（占 76%），覆盖全站 **1,028 页文档、2,704 个代码块、431 篇指南的端到端审计**。Issue 侧仅 1 条活跃（[#3206](https://redirect.github.com/CopilotKit/CopilotKit/issues/3206)，累计 9 条评论）、0 条关闭，且本日**无任何版本发布**。整体看，项目处于以文档质量与安全加固为主的投入期：表面活跃度数值高，但实质为维护者主导的单点工程，PR 合并队列积压 16 条，核心功能代码迭代暂缓。社区侧仍有 2 位外部贡献者提交修复，贡献渠道保持畅通。

---

## 二、版本发布

本日无新版本发布。（后续若文档堆栈与安全修复 PR 集中合入，预计下一版本将以“文档可用性 + 端点安全加固”为主题。）

---

## 三、项目进展

### 唯一关闭项

- **[#8591](https://redirect.github.com/CopilotKit/CopilotKit/pull/8591)**（11-29 关闭）：重写并精简四个早期访问渠道页面（`/imessage`、`/whatsapp`、`/sms`、`/rcs`），去除冗余叙述、压缩篇幅。其后续工作已由 [#8602](https://redirect.github.com/CopilotKit/CopilotKit/pull/8602) 接续推进。

### 主线：12+ PR 文档体系化重构（全部待评审）

| PR | 定位 | 关键内容 |
|---|---|---|
| [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) | 堆栈底层·搜索 | 站内搜索按页面权重排序，修复"搜 mastra 却返回无关页面"等问题 |
| [#8433](https://redirect.github.com/CopilotKit/CopilotKit/pull/8433) | Part 2·SEO | 修复 **24 个同名"Quickstart"页面**等重复标题问题 |
| [#8434](https://redirect.github.com/CopilotKit/CopilotKit/pull/8434) | Part 3·安全 | 修复 Ask AI 守卫绕过漏洞并限制成本（详见第五节） |
| [#8435](https://redirect.github.com/CopilotKit/CopilotKit/pull/8435) | Part 4·Agent 文档 | 改进 `.md` URL、`llms-full.txt`、MCP `get_page` 的内容质量 |
| [#8436](https://redirect.github.com/CopilotKit/CopilotKit/pull/8436) | Part 5·内容 | 修复各框架 quickstart"第一步即失败"问题 |
| [#8437](https://redirect.github.com/CopilotKit/CopilotKit/pull/8437) | Part 6·内容 | 特性指南与非 React 前端页面审计，无虚构 API |
| [#8438](https://redirect.github.com/CopilotKit/CopilotKit/pull/8438) | 堆栈顶层 | 194 页 Reference + 35 页 Intelligence 与源码逐一对齐 |
| [#8440](https://redirect.github.com/CopilotKit/CopilotKit/pull/8440) | Part 8 | 2,704 个代码块与读者实际安装包版本核验 |
| [#8451](https://redirect.github.com/CopilotKit/CopilotKit/pull/8451) | Part 9 | 8 个板块统一写作声线 |
| [#8468](https://redirect.github.com/CopilotKit/CopilotKit/pull/8468) | 端到端审计 | 431 篇指南用 Playwright + mock LLM 逐步验证 |
| [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) | 补齐 | Vue/Angular/RN/React SPA × 各后端的完整 quickstart |
| [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) | 预览聚合 | **明确标注勿合并**，仅供 Railway 预览整栈效果 |

另有：[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)（Python quickstart 安全完善）、[#8602](https://redirect.github.com/CopilotKit/CopilotKit/pull/8602)（早期访问渠道接入 wait list）、社区修复 [#8401](https://redirect.github.com/CopilotKit/CopilotKit/pull/8401) 与 [#8598](https://redirect.github.com/CopilotKit/CopilotKit/pull/8598)。

### 进展评估

本日**无产品代码合并入 main**。项目向前的实质体现为：文档质量工程已完成“审计 → 修复 → 统一声线 → 端到端验证”全流程并全部就绪，等待分批合入。这是一次罕见规模的文档基础设施投资（千页级、可验证、面向 AI Agent 消费），一旦落地将显著改善新用户上手路径——前提是评审带宽能消化这条 12+ PR 的堆栈。

---

## 四、社区热点

**1. [Issue #3206](https://redirect.github.com/CopilotKit/CopilotKit/issues/3206) —— 今日唯一活跃 Issue，也是全库评论最多的条目（9 条）**

诉求核心：用户希望在使用 `useHumanInTheLoop` 的 `respond` 函数时，能通过 `AppendMessageOptions` 或单独的 `followUp` 选项控制**是否在人类确认后自动触发 agent 回复**，从而在 agent 生成响应前精细掌控消息流。背后是 HITL（human-in-the-loop）工作流用户对“消息时序控制权”的长期诉求。值得注意的是：该 Issue 悬置 9.5 个月（2026-02-12 创建）、累计 9 条讨论、却 0 个 👍——属于**小众但持续**的高阶用例，且已打上 `help wanted` 标签，维护者在邀请社区实现。

**2. 文档堆栈 PR 群（13 条，tylerslaton）**

虽无评论数据，但 12 条 PR 今日集体更新，说明评审/修订正在密集进行，是当前仓库的绝对活动中心。

**3. 早期访问渠道叙事（ataibarkai，2 条 PR）**

[#8591](https://redirect.github.com/CopilotKit/CopilotKit/pull/8591) 关闭后 [#8602](https://redirect.github.com/CopilotKit/CopilotKit/pull/8602) 立即接续，显示 iMessage/WhatsApp/SMS/RCS 渠道是当前产品运营侧的活跃战线。

---

## 五、Bug 与稳定性

按严重程度排列（本日无崩溃/回归类运行时新报告，风险集中在安全与文档可用性）：

| 严重度 | 问题 | 位置 | Fix 状态 |
|---|---|---|---|
| 🔴 高（安全） | **Ask AI 守卫绕过**：单路由模式下 runtime 接受 JSON 字符串形式的 `body` 并在守卫**之后**解析，绕过对 `messages`/`context`/`tools` 的检查；同时端点成本无上限 | `/api/copilotkit` 等公共端点 | Fix PR [#8434](https://redirect.github.com/CopilotKit/CopilotKit/pull/8434) 已就绪待合并，**建议优先评审** |
| 🟠 中 | **json-schema 转换器崩溃**：`convertJsonSchemaToZodSchema` 遇到未类型化数组或缺失 `items` 时抛 `TypeError: Cannot read properties of undefined (reading '$ref')` | `packages/shared` | 社区 Fix PR [#8401](https://redirect.github.com/CopilotKit/CopilotKit/pull/8401) 已开 **16 天未合入** |
| 🟠 中 | 各框架“从零开始”quickstart 在第一步即失败（如 Python quickstart 缺 `azure-identity` 依赖、示例未绑定 loopback、共享场景授权配置不安全） | 文档 | [#8436](https://redirect.github.com/CopilotKit/CopilotKit/pull/8436)、[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) 待合并 |
| 🟡 低 | 2,704 个文档代码块与读者今日实际安装的包版本存在不一致 | 文档 | [#8440](https://redirect.github.com/CopilotKit/CopilotKit/pull/8440) |
| 🟡 低 | React Native 两页 `@gorhom/bottom-sheet` 死链 404（旧地址 11-27 验证已失效） | 文档 | 社区 PR [#8598](https://redirect.github.com/CopilotKit/CopilotKit/pull/8598)，1 天内提交 |
| 🟡 低 | 24 个页面重复使用"Quickstart"标题，损害搜索引擎收录 | 文档/SEO | [#8433](https://redirect.github.com/CopilotKit/CopilotKit/pull/8433) |

**稳定性判断**：代码运行时层面今日无新增严重问题；最需警惕的是 #8434 揭示的守卫绕过，属于已发现、已修复、待合并状态，合并前的窗口期风险仍在。

---

## 六、功能请求与路线图信号

1. **HITL 消息控制 API 扩展**（[#3206](https://redirect.github.com/CopilotKit/CopilotKit/issues/3206)）：无对应 PR、带 `help wanted` 标签——短期内更可能由社区实现而非官方排期；若落地，预计以 `useHumanInTheLoop`/`respond` 的新 option 形式出现在下个 minor 版本。
2. **消息渠道扩张信号**（[#8602](https://redirect.github.com/CopilotKit/CopilotKit/pull/8602) + [#8591](https://redirect.github.com/CopilotKit/CopilotKit/pull/8591)）：iMessage/WhatsApp/SMS/RCS 四渠道统一接入 Ops 应用登录后的 wait list，复用 OpenBot 的早期访问漏斗——多渠道触达正在成为明确的产品方向。
3. **多框架战略深化**（[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)）：补齐每个“前端框架 × 后端框架”组合的 quickstart，显示 Vue/Angular/RN 被视为一等公民而非附属支持。
4. **Agent 可消费文档基础设施**（[#8435](https://redirect.github.com/CopilotKit/CopilotKit/pull/8435)）：对 `llms-full.txt`、MCP `get_page` 的专项投入，暗示项目在为“AI Agent 直接消费文档”的场景铺路，与 CopilotKit 的 agent 生态定位一致。

---

## 七、用户反馈摘要

*（注：PR 评论数据缺失，Issue 评论原文未提供，以下基于 Issue 摘要与 PR 描述推断）*

- **痛点 ①——HITL 流程控制受限**：`respond()` 强制触发 agent follow-up，用户无法在人类审批后暂停/编排消息流（#3206，9 条讨论佐证多人遇到同类场景）。
- **痛点 ②——文档“照做即失败”**：431 篇指南的端到端审计（#8468）暴露缺依赖、断链、示例与实际包不符等系统性摩擦；社区用户 [JuanFKurucz](https://redirect.github.com/CopilotKit/CopilotKit/pull/8598) 真实踩到死链后主动提交修复，是文档质量问题的直接佐证。
- **积极面**：维护者以千页级、可自动验证的审计工程正面回应文档质量问题，投入力度在同类开源项目中罕见，显示出对新手上手转化率的重视。
- **隐忧**：#3206 悬置 291 天未决，说明 HITL 等高阶用例的长尾诉求容易被主线工程（当前是文档）挤占。

---

## 八、待处理积压

| 条目 | 等待时长 | 风险/建议 |
|---|---|---|
| [Issue #3206](https://redirect.github.com/CopilotKit/CopilotKit/issues/3206) | **291 天**（2026-02-12 至今），9 条评论 | 今日有活动但仍无修复迹象，建议维护者明确状态（planned / wontfix），避免社区预期悬空 |
| [PR #8401](https://redirect.github.com/CopilotKit/CopilotKit/pull/8401) | 16 天未合入 | 修复的是真实运行时 TypeError，社区贡献，**建议优先评审**以防贡献者流失 |
| [PR #8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) | 20 天未合入 | 含 Python quickstart 的 fail-closed 授权配置，兼具安全属性 |
| 文档堆栈 12 条 PR（#8432–#8486、#8309） | 11–20 天 | 分层堆栈需按序合入，**评审带宽是当前最大瓶颈**；[#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) 勿合并仅作预览 |
| Issue 流转 | 今日 0 条关闭、仅 1 条活跃 | 建议 triage，避免 issue 通道长期闲置 |

---

### 健康度小结

**投入强度：高（维护者）｜合并吞吐：低｜社区响应：中｜发布节奏：停滞（本日）**。项目当前健康度的核心矛盾是：一场质量卓越的文档/安全工程已经“弹药备齐”，但 16 条待合并 PR 的评审消化速度，将决定这波投入何时转化为用户可感知的改进。建议关注未来 1–2 周文档堆栈的合并顺序与 #8434 安全修复的落地时间。

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*