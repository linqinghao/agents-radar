# 生成式 UI 生态日报 2026-12-30

> Issues: 15 | PRs: 85 | 覆盖项目: 4 个 | 生成时间: 2026-12-30 05:31 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告
**数据窗口：2026-12-30（过去 24 小时）｜覆盖项目：a2ui、OpenUI、json-render、CopilotKit**

---

## 1. 生态全景

生成式 UI 已整体越过"能生成"的演示阶段，进入**生产化加固期**——四个项目今日动态几乎全部围绕错误路径、跨端一致性、输入链路细节与积压治理，而非新增生成能力。生态分层结构清晰成形：a2ui 占据协议层，json-render 与 OpenUI 位于管线/组件库层，CopilotKit 承担全栈应用框架层并叠加商业化托管服务，且各层互操作性在加速（CopilotKit 集成 A2UI/AG-UI，AnySDUI 以 A2A transport 接入 a2ui）。一个标志性事件：AI 编码智能体已作为贡献者实际参与质量工作流，a2ui #4979 由 Claude Code 自动提交且格式规范。需注意当日为年末假期，四项目均无版本发布，单日数据宜结合更长周期判断。

---

## 2. 各项目活跃度对比

| 项目 | Issue 更新 | PR 更新 | 合并/关闭率 | 新版本 | 关键动态 |
|---|---|---|---|---|---|
| **CopilotKit** | 4（新开 4 / 关闭 **0**） | **53**（待合并 34 / 合并关闭 19） | ~36% | 0 | 吞吐最高，集中清理 3 个月级别长龄积压 |
| **a2ui** | 9（新开 0 / 关闭 **0**） | 25（待合并 16 / 合并关闭 9） | 36% | 0（发布 PR #5037 就绪） | 单日 9 合并 + 4 包补丁版本待发 |
| **json-render** | 1（新开 1 / 关闭 0） | 6（待合并 4 / 关闭 2） | 33% | 0 | 社区 Bug→修复 PR 闭环 < 24 小时 |
| **OpenUI** | 1（新开 1 / 关闭 0） | 1（待合并 1 / 合并 0） | 0% | 0 | 假期低活跃，贡献者同日完成报告+修复 |

**两点共性**：① 四项目 Issue 关闭数全部为 0，评审/响应带宽是行业性短板；② 代码侧吞吐（CopilotKit、a2ui）远高于用户侧响应，"重合并、轻闭环"倾向值得警惕。

---

## 3. 共同关注的功能方向

**① 失败路径与错误呈现（最强共识）**
"静默失败/空白渲染"在四个项目中均为当前主线：
- a2ui：#4041 Surface Fallbacks API 落地（pending/error 节点可展示自定义 UI，替代空白渲染）+ #5031/#5032 错误包络 schema 修复；
- CopilotKit：#6337/#6341 修复 MCP Apps tool 失败呈现为空白盒子（三端同步）；
- json-render：#669 Zod `.describe()` 被**静默丢弃**，直接降低生成质量且无任何报错；
- OpenUI：#2121 校验错误环被容器裁剪，用户无法感知错误字段。

**② 跨实现/跨平台渲染一致性**
- a2ui：#2501 诉求"一套 corpus 跑四个语言实现"，#5035 单日完成四 SDK 同步修复，#5025/#5022 均为跨端漂移 bug；
- CopilotKit：React/Vue/Angular 三端错误呈现对齐；
- OpenUI：SwiftUI 控件在不同布局容器下的渲染一致性；
- json-render：#646 对齐各 renderer 包的依赖声明。

**③ 输入与表单链路的可用性打磨**
CopilotKit #8990（附件队列丢失）、#9002（textarea 防抖竞态）；OpenUI 的焦点环/校验环；a2ui #842（reactive bindings 通知性能，9.5 个月活跃）——生成式 UI 的"最后一公里"仍是经典交互质量问题。

**④ 生态治理与第三方收录机制**
a2ui 收录 AnySDUI、Hozo 渲染器并新增 agent-side libraries 板块（#2407）；json-render 将社区包审查清单写入 CONTRIBUTING（#574）；CopilotKit 密集补齐 A2UI/Mastra/MCP 互操作文档。

---

## 4. 差异化定位分析

| 维度 | a2ui | CopilotKit | json-render | OpenUI |
|---|---|---|---|---|
| **生态层级** | 协议层（"AI agent 的 UI 协议"） | 全栈框架 + 商业托管 | 生成管线 + 组件目录 | 平台组件库 |
| **技术路线** | Spec + 多语言参考实现（TS/Python/Dart/Swift）+ conformance 套件 | React/Vue/Angular 组件 + runtime + AG-UI + 托管 Intelligence 网关 | Zod schema → prompt/JSON Schema → LLM spec → 多渲染器（含终端 ink） | 各平台（SwiftUI）智能组件套件 |
| **目标用户** | 追求跨端一致的平台团队、SDK/渲染器生态方 | 快速交付生产级 copilot 的产品团队 | TS 开发者、DX 优先的独立构建者 | 直接嵌入 App 的应用开发者 |
| **当前阶段信号** | 破坏性变更带迁移说明、四 SDK 同步纪律、第三方渲染器自发涌入 | Vue v2 RC、商业网关收敛（#8686 每日 112k 次无效握手）、v2 前质量攻坚 | shadcn catalogs、文档/中文化、贡献治理——明显处于**扩张采用**期 | SwiftUI 模块进入功能完备后的**细节打磨期** |

**核心判断**：a2ui 走"标准 + 参考实现"路线，护城河是一致性纪律；CopilotKit 走"框架 + 服务"路线，正在为 v2 GA 与商业化边界收敛质量；json-render 走"开发者体验"路线，用文档与 i18n 换采用率；OpenUI 则以单平台深度换交付速度。

---

## 5. 社区热度与成熟度

- **热度排序**：CopilotKit（53 PR 动态）> a2ui（25）> json-render（6）> OpenUI（1）。但热度≠健康度——CopilotKit 存在 168 天未修的渲染 bug（#5979，7 评论），用户耐心在消耗。
- **成熟度分层**：a2ui 与 CopilotKit 已表现出**规模化生产项目特征**——性能议题（a2ui #842 长达 9.5 个月、11 评论的持续讨论）、破坏性变更治理、长龄积压（CopilotKit 已关闭 PR 平均滞留约 99 天）；json-render 处于**快速迭代成长期**，社区修复响应 < 24 小时但评审吞吐滞后（#652 已开放 12 天）；OpenUI 处于**收敛期**，功能完备后聚焦打磨。
- **贡献者质量是普遍亮点**：OpenUI（isCheneycc 同日报告+修复）、json-render（WinSalty 单日 3 PR）均出现高质量自发闭环；a2ui 出现第三方渲染器主动申请收录的"生态自增长"，这是项目成熟度最稀缺的信号。

---

## 6. 值得关注的趋势信号

**① 静默失败是 LLM UI 管线的头号质量风险。** json-render #669（描述静默丢失）、a2ui 空白渲染、CopilotKit 空白盒子——三家都在补"显式失败"。*参考价值：为生成链路设计可观测的失败路径（fallback UI、错误包络、诊断流），不要依赖用户上报来发现问题。*

**② "一次编写、处处一致"正从口号变为测试基础设施。** a2ui 的 conformance 套件（#4570/#2501）与 CopilotKit 三端对齐表明，多实现一致性测试将成选型硬指标。*参考价值：选型时优先考察 conformance/parity 测试覆盖，而非组件数量。*

**③ HITL（human-in-the-loop）是下一个协议级战场。** CopilotKit #8899（A2UI interrupt+resume 收集用户输入）与 a2ui 的 pending surface fallbacks 相互呼应。*参考价值：审批/确认类 agent 应用短期仍需绕道实现，但协议层闭环已在路上，架构设计应预留暂停-恢复语义。*

**④ AI 智能体成为生态双向参与者。** Claude Code 已实际提交缺陷报告（a2ui #4979），agent-side libraries 板块开设（#2407）。*参考价值：面向 agent 优化的错误信息与文档（机器可读、格式规范）正在成为项目竞争力。*

**⑤ 破坏性变更与 v2 周期集中出现。** a2ui #4041/#4570（`!` 标记）、CopilotKit Vue v2 + channels #8984（`!`）。*参考价值：一季度或将迎来集中迁移期，生产用户应锁定版本、跟踪迁移说明。*

**⑥ 国际化从加分项变阻断项。** a2ui #5022（非 ASCII key 被静默丢弃）对非英语用户是实际阻断；json-render #670 中文 README 显示非英语受众已成规模。*参考价值：面向全球用户的生成式 UI 应用，i18n 正确性应纳入冒烟测试。*

---

*方法论说明：本报告基于单日窗口的公开 GitHub 数据，年末假期对 OpenUI、json-render 的低活跃有显著影响；跨项目 Issue/PR 口径存在差异（部分项目未区分 merged 与 closed），趋势判断建议以周/月级数据交叉验证。*

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报 · 2026-12-30

**仓库**：[a2ui-project/a2ui](https://github.com/a2ui-project/a2ui)
**数据窗口**：过去 24 小时（Issues 9 条更新 · PR 25 条更新 · 新版本 0 个）

---

## 1. 今日速览

a2ui 今日维持**高活跃度**：过去 24 小时 25 条 PR 更新（16 条待合并、9 条合并/关闭）、9 条 Issue 更新（均为既有 issue 的活跃讨论，无新开、无关闭）。合并侧表现突出——[jwren](https://redirect.github.com/a2ui-project/a2ui/pull/5031) 单日关闭 5 个跨 SDK 修复（#5031–#5035），叠加历经 8 周的 surface fallbacks 破坏性特性 PR [#4041](https://redirect.github.com/a2ui-project/a2ui/pull/4041) 落地，渲染层能力与多语言一致性同步推进。npm 补丁版本发布 PR [#5037](https://redirect.github.com/a2ui-project/a2ui/pull/5037)（web_core 0.19.2 等 4 个包）已就绪待合并，下一版本呼之欲出。需要关注的隐忧：**Issue 关闭数为 0**，本周新报的 5 个 P2 bug 全部处于 needs review 状态，评审带宽可能偏紧。

---

## 2. 项目进展（今日合并/关闭 9 个 PR）

### 2.1 渲染层能力补全：Surface Fallbacks API（本期最重要进展）
- [#4041](https://redirect.github.com/a2ui-project/a2ui/pull/4041) `feat(web_core,lit)!`：为未解析节点渲染 surface fallback——落实 framework adapter blueprint §4.4（对应 #2013）。Surface 现在可为 `pending`（组件未到达）与 `error`（未知类型、循环引用）节点展示应用自定义 UI，替代此前的"空白渲染"。自 11-06 开放，历时约 8 周关闭。⚠️ 标记为**破坏性变更**（`!`），升级 web_core / Lit 适配器时需关注迁移说明。

### 2.2 jwren 五连修：多 SDK 一致性与集成体验
| PR | 内容 | 意义 |
|---|---|---|
| [#5031](https://redirect.github.com/a2ui-project/a2ui/pull/5031) | web_core `onError` 保留 `path` 与 `functionCallId` | 修复转发的 VALIDATION_FAILED 包络 schema 不合法问题 |
| [#5032](https://redirect.github.com/a2ui-project/a2ui/pull/5032) | Python 不支持的协议版本在 `/version` 路径报错 | 错误包络符合 v1.0 schema |
| [#5033](https://redirect.github.com/a2ui-project/a2ui/pull/5033) | `A2uiRendererService` 公开 capabilities、data model、错误处理 API | Angular 集成无需再触碰内部 `service.processor` |
| [#5035](https://redirect.github.com/a2ui-project/a2ui/pull/5035) | `allowMissingRoot` 循环检测先访问 rootId | **四个核心 SDK 同步修复**，跨实现纪律保持 |
| [#5034](https://redirect.github.com/a2ui-project/a2ui/pull/5034) | e2e web shells 注册 `@a2ui/markdown-it` + 内联 favicon | 消除 e2e 控制台噪音 |

### 2.3 文档与生态建设
- [#2407](https://redirect.github.com/a2ui-project/a2ui/pull/2407)：新增 "Agent-Side Libraries" 板块，为生产侧（`agent_sdks/`）库提供展示位——积压 4 个月（自 08-26）今日清理。
- [#4735](https://redirect.github.com/a2ui-project/a2ui/pull/4735)：[AnySDUI](https://github.com/fediim-dev/anysdui-kmp)（Kotlin/Compose Multiplatform，支持 A2A transport）加入社区渲染器表。
- [#5036](https://redirect.github.com/a2ui-project/a2ui/pull/5036)：发布文档更新，配合 #5037。

### 2.4 即将发布：npm 补丁版本矩阵已就绪
- [#5037](https://redirect.github.com/a2ui-project/a2ui/pull/5037) [OPEN]：**web_core 0.19.2、markdown-it 0.2.8、react 0.17.4、catalog-mcp 0.3.3**，汇集 2026-12-23 发布（#4956、#4975）以来的 consumer-facing 变更，其余 16 个包判定 NoRelease。今日合并的 #5031 等修复预计随此版本交付。

### 2.5 仍在推进的大型工作（未合并）
- **Storybook 工具链三部曲**（ditman）：[#4952](https://redirect.github.com/a2ui-project/a2ui/pull/4952)（addon 核心 + web-components 适配器）、[#4953](https://redirect.github.com/a2ui-project/a2ui/pull/4953)（Foundation gallery 迁移，移除约 5,050 行自定义 workbench 代码）、[#4954](https://redirect.github.com/a2ui-project/a2ui/pull/4954)（vegachart 验证 addon 的 catalog 无关性）。
- [#4570](https://redirect.github.com/a2ui-project/a2ui/pull/4570) `ci(conformance)!`：所有 harness 传 `--allowed-skips` 并关闭 web_core conformance 差距（破坏性 CI 变更）。
- [#5041](https://redirect.github.com/a2ui-project/a2ui/pull/5041)：fast-json-patch 升至 3.2.1，修复 [GHSA-72xp-j247-m856](https://github.com/Starcounter-Jack/JSON-Patch/security/advisories/GHSA-72xp-j247-m856)——**安全相关，建议优先评审**。
- [#4913](https://redirect.github.com/a2ui-project/a2ui/pull/4913)（Dart schema helpers）、[#4539](https://redirect.github.com/a2ui-project/a2ui/pull/4539)（Dart formatCurrency 区分货币）、[#5013](https://redirect.github.com/a2ui-project/a2ui/pull/5013) / [#5019](https://redirect.github.com/a2ui-project/a2ui/pull/5019)（配对新 bug 修复）。

**整体评估**：单日 9 个合并/关闭 + 1 个就绪发布 PR + 多个大型开放 PR，吞吐与储备均健康。Fallbacks API 补齐蓝图关键一环，跨 SDK 批量修复印证"四处实现保持一致"的工程纪律。

---

## 3. 社区热点

- **评论最多：[#842](https://redirect.github.com/a2ui-project/a2ui/issues/842)（11 条评论，P3）** Optimize DataModel Notification Strategy——`DataModel.notifySignals` 每次值更新对全部注册 signals 做线性扫描找 descendants，随 reactive bindings 增长成为性能瓶颈，涉及 lit/angular/react 三个 adapter。自 2026-03-13 开放，**9 个多月热度不减**，12-29 仍有更新，反映大规模使用方的持续性能诉求。
- [#2501](https://redirect.github.com/a2ui-project/a2ui/issues/2501)（P2，6 评论）：四个语言实现（Dart/TS/Python/Swift）各自单测全绿但**互不比对**，存在 port 漂移风险；诉求"一套 corpus 跑所有实现"，与开放中的 #4570 高度互补——多实现一致性已成社区关注主线。
- [#4046](https://redirect.github.com/a2ui-project/a2ui/issues/4046)（P2，4 评论）：`formatString` 在 v1.0 已从特权协议转为普通 catalog 函数，需调整 catalog scoping 与 AST 解析以支持自定义函数。
- [#2241](https://redirect.github.com/a2ui-project/a2ui/issues/2241)（P2，3 评论）：公开 SurfaceController 结构化诊断流，将各类失败归因到具体消息。
- PR 侧（评论数据暂缺）：[#5013](https://redirect.github.com/a2ui-project/a2ui/pull/5013)（涉及契约变更，关联 #5012 的方案讨论）与 [#5037](https://redirect.github.com/a2ui-project/a2ui/pull/5037)（发布矩阵）是明显焦点。
- **生态自增长**：[#5005](https://redirect.github.com/a2ui-project/a2ui/pull/5005)（Hozo 渲染器按官方流程申请收录）、#4735（AnySDUI 今日合并）——第三方渲染器持续涌入，平台覆盖面扩展中。

---

## 4. Bug 与稳定性

今日无 P0/P1、无崩溃/回归报告。按严重程度（均为 P2）排列：

| 优先级 | Issue | 问题 | 影响面 | Fix PR |
|---|---|---|---|---|
| P2 | [#5012](https://redirect.github.com/a2ui-project/a2ui/issues/5012) | web_core 批量重绘 surface 时对被替换组件报 EXPRESSION_ERROR（`processMessages` 逐条应用，订阅者在批次中途触发旧组件求值） | Web 渲染正确性 | [#5013](https://redirect.github.com/a2ui-project/a2ui/pull/5013)（OPEN；涉及被 conformance 套件钉住的契约，需先决讨论） |
| P2 | [#5018](https://redirect.github.com/a2ui-project/a2ui/issues/5018) | Python MacroExpander 允许标量传入 DataBinding-only 宏参数，宏体内以无关错误失败 | Python SDK 错误处理 | [#5019](https://redirect.github.com/a2ui-project/a2ui/pull/5019)（OPEN，needs review） |
| P2 | [#5022](https://redirect.github.com/a2ui-project/a2ui/issues/5022) | Express 丢弃 key 含非 ASCII（UAX 31）字母的路径赋值（`Express.g4` PATH token 仍 ASCII-only，与 #3394 放宽的标识符规则脱节） | i18n 数据绑定 | 暂无 |
| P2 | [#5025](https://redirect.github.com/a2ui-project/a2ui/issues/5025) | web_core Text caption 显示 Markdown 原始语法，与 Flutter/SwiftUI 不一致 | 跨渲染器一致性 | 暂无 |
| P2 | [#4979](https://redirect.github.com/a2ui-project/a2ui/issues/4979) | SwiftUI 中 "m" 开头的 Icon（mail/menu/moreVert/moreHoriz）绘制为空 | Swift 渲染 | 暂无 |

**两点观察**：
1. **跨实现一致性是当前 bug 主线**：#5025、#5022 均源于多实现架构漂移，与 #2501 的差异化 conformance 诉求相互印证。
2. **AI 工具链参与质量工作流**：#4979 由 Claude Code（Anthropic）自动提交且格式规范——AI 编码智能体已实际参与 a2ui 的缺陷报告环节，与项目"面向 AI agent 的 UI 协议"定位形成呼应。

---

## 5. 功能请求与路线图信号

**短期（有活跃 PR 支撑，可能进入下一版本/迭代）：**
- Conformance 基础设施：[#4570](https://redirect.github.com/a2ui-project/a2ui/pull/4570) 若合并，是通往 #2501 "差异化一致性测试"的关键一步。
- Storybook addon 体系（#4952/#4953/#4954）：为全部 web catalog 提供统一交互 gallery 与调试工作台，显著降低新 catalog 接入成本。
- 安全升级 [#5041](https://redirect.github.com/a2ui-project/a2ui/pull/5041)、Dart 易用性 [#4913](https://redirect.github.com/a2ui-project/a2ui/pull/4913) / [#4539](https://redirect.github.com/a2ui-project/a2ui/pull/4539)。

**中期（P2 feature，尚无配对 PR）：** [#2501](https://redirect.github.com/a2ui-project/a2ui/issues/2501) 差异化 conformance、[#4046](https://redirect.github.com/a2ui-project/a2ui/issues/4046) formatString catalog 化、[#2241](https://redirect.github.com/a2ui-project/a2ui/issues/2241) 公开诊断流。

**长期热度信号：** [#842](https://redirect.github.com/a2ui-project/a2ui/issues/842)（P3 但 11 评论、9+ 个月活跃）——性能诉求真实存在，建议提级或给出 RFC 结论。

**下一版本预判（基于 #5037）**：web_core 0.19.2、markdown-it 0.2.8、react 0.17.4、catalog-mcp 0.3.3。

---

## 6. 用户反馈摘要

- **"一次编写、处处一致"是核心期待**：jukebox 系列报告（#5025 渲染差异、#5022 文法不同步）显示，多端行为一致是用户选择 A2UI 的前提，任何实现漂移都直接伤害信任。
- **国际化细节受关注**：非 ASCII key 被静默丢弃（#5022），对非英语用户是实际阻断。
- **规模化后的性能焦虑**：#842 长期讨论反映 reactive bindings 增长后的通知开销，是重度用户的前置顾虑。
- **集成与调试体验有改进空间**：Angular 用户此前必须深入内部 API（#5033 已解决）、错误信息丢失错位（#5031/#5018/#5012 均属此类）让上层难以归因失败。
- **生态正面信号**：Hozo、AnySDUI 主动申请收录；#2407 新增 agent-side libraries 板块回应生产侧库展示需求——"渲染端 + 生成端"双向生态正在成形。
- **AI 工具链实践反哺**：#4979 由 Claude Code 提交，说明 AI agent 既是 a2ui 的目标用户，也开始成为贡献者。

---

## 7. 待处理积压

**Issues（长期开放且今日活跃）：**
- [#842](https://redirect.github.com/a2ui-project/a2ui/issues/842)（P3，2026-03-13，约 9.5 个月，11 评论）：建议给出决策结论或 RFC 时间表。
- [#2241](https://redirect.github.com/a2ui-project/a2ui/issues/2241)（P2，约 4.5 个月）、[#2501](https://redirect.github.com/a2ui-project/a2ui/issues/2501)（P2，约 4 个月）、[#4046](https://redirect.github.com/a2ui-project/a2ui/issues/4046)（P2，约 7 周）。
- 本周 5 个 P2 bug（#4979/#5012/#5018/#5022/#5025）全部 needs review，其中 3 个无 fix PR；**今日 Issue 关闭数为 0**，评审带宽值得关注。

**PRs（等待评审）：**
- [#4539](https://redirect.github.com/a2ui-project/a2ui/pull/4539)（12-02，近 1 个月）、[#4570](https://redirect.github.com/a2ui-project/a2ui/pull/4570)（12-03，破坏性 CI 变更，影响面大宜早排期）、[#4913](https://redirect.github.com/a2ui-project/a2ui/pull/4913)（12-18）。
- [#4952](https://redirect.github.com/a2ui-project/a2ui/pull/4952) / [#4953](https://redirect.github.com/a2ui-project/a2ui/pull/4953) / [#4954](https://redirect.github.com/a2ui-project/a2ui/pull/4954)：体量大且相互关联的 Storybook 三部曲。
- [#5013](https://redirect.github.com/a2ui-project/a2ui/pull/5013) / [#5019](https://redirect.github.com/a2ui-project/a2ui/pull/5019)：新 bug 配对修复，趁热评审可加速收敛；[#5041](https://redirect.github.com/a2ui-project/a2ui/pull/5041) 为安全升级，建议优先。

**正面信号**：今日 #2407（积压 4 个月）与 #4041（开放 8 周）相继关闭，表明维护者在主动清理长尾积压；配合就绪的 #5037 发布 PR，项目整体处于"**清债 + 备发版**"的健康节奏中。

---

*本日报基于 GitHub 公开数据自动聚合生成，评论数与状态以生成时点为准。*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目动态日报

**项目**：[thesysdev/openui](https://github.com/thesysdev/openui)
**统计周期**：2026-12-29 至 2026-12-30（过去 24 小时）

---

## 1. 今日速览

今日项目处于低活跃平稳期：过去 24 小时仅新增 1 条 Issue（[#2121](https://redirect.github.com/thesysdev/openui/issues/2121)）和 1 条 PR（[#2122](https://redirect.github.com/thesysdev/openui/pull/2122)），无版本发布、无 PR 合并，两倍于新增的"零合并"状态反映出维护者侧今日暂无动作。值得注意的是，唯一的动态来自同一贡献者 isCheneycc，其在报告 Bug 当天即提交了配套修复 PR，形成了"报告→修复"的高效闭环，是社区贡献质量层面的积极信号。当前 Bug 为 SwiftUI 组件的视觉渲染缺陷，不涉及崩溃或数据风险，项目整体稳定性无异常。考虑到正值年末假期，单日低流量属于合理波动，尚不构成健康度警示。

---

## 2. 版本发布

本期无新版本发布。

---

## 3. 项目进展

今日**无合并/关闭的 PR**，代码主线零增量。但待审管线新增 1 项：

- **[#2122](https://redirect.github.com/thesysdev/openui/pull/2122) fix(intelligent-ui-swift): draw Slider and FieldBox focus rings inside bounds**（作者：isCheneycc，状态：待合并）
  - 修复范围：将 `Slider` 与 `OIUFieldBox`（覆盖 `Input`、`TextArea`、`Select`、`DatePicker` 四类表单控件）的焦点环与校验错误环绘制范围严格收敛至控件自身布局边界内。
  - 意义：该修复消除了表单控件在 `Col`/`Row`/`Form`/`Grid` 等核心布局容器（零 padding + 裁剪）中焦点态/错误态指示被裁剪不可见的问题，直接提升 SwiftUI 模块在紧凑布局场景下的交互反馈完整度。

**进展评估**：合并层面今日无前移（0/1），但"Bug → 修复 PR"的单日闭环为下一版本积累了 1 个待审修复。若维护者及时 review，该修复可望在近期进入主线。

---

## 4. 社区热点

本期社区讨论热度极低，唯一的活跃线索为同一贡献者的 Issue/PR 组合：

- **[#2121](https://redirect.github.com/thesysdev/openui/issues/2121)**（0 评论、0 👍，创建于 2026-12-29）
- **[#2122](https://redirect.github.com/thesysdev/openui/pull/2122)**（尚无 review 评论，创建于 2026-12-29）

**背后诉求分析**：报告者正在真实业务中使用 SwiftUI 版 `OpenUIIntelligentUI` 组件库构建高密度表单界面（零 padding 的 Grid/Form 布局）。其核心诉求是：**键盘/交互焦点状态与表单校验错误状态必须在任何容器裁剪条件下保持可见**——这是表单可用性的基础保障。该诉求通过"自提问题自修代码"的方式表达，属于高质量贡献型反馈，而非单纯的求助。

---

## 5. Bug 与稳定性

今日新增 1 个 Bug，无崩溃、无回归报告：

| 严重程度 | 问题 | 组件影响面 | 修复状态 |
|---------|------|-----------|---------|
| **中**（视觉/交互反馈缺陷，无崩溃风险） | 焦点环与校验错误环在零 padding 裁剪容器中被截断不可见 | `Slider`、`Input`、`TextArea`、`Select`、`DatePicker`（经 `OIUFieldBox` 封装）；触发条件为置于 `Col`/`Row`/`Form`/`Box`/`Grid` 等启用 bounds 裁剪的容器内 | ✅ 已有配套修复 PR [#2122](https://redirect.github.com/thesysdev/openui/pull/2122)，待 review 合并 |

- **[#2121](https://redirect.github.com/thesysdev/openui/issues/2121)** [bug] fix(intelligent-ui-swift): focus and error rings on Slider and FieldBox are clipped by zero-padding containers

**判定说明**：虽为纯视觉缺陷，但触发容器（`Form`/`Grid`/`Col`/`Row`）是组件库核心布局原语，且影响表单校验错误提示这一关键可用性环节，故评为"中"而非"低"。修复路径清晰（环绘制内收），技术风险小。

---

## 6. 功能请求与路线图信号

今日**无新功能请求**。可提取的路线图信号：

- **SwiftUI 生态持续投入**：本条 Bug+PR 均集中在 `intelligent-ui-swift` 模块，且涉及 `DatePicker`、`Select` 等较复杂的复合控件，表明该 SwiftUI 组件库已进入功能完备后的**细节打磨阶段**。
- **表单交互链路是当前迭代重心**：焦点环、校验错误环等交互反馈细节的持续修复，暗示表单类组件的键盘可达性（focus ring）与校验可视化是近期质量主线，相关边界修复（如不同容器组合下的渲染一致性）可能纳入下一次 patch 版本。

---

## 7. 用户反馈摘要

本期 Issue/PR 均无评论互动，无直接用户评价可提炼。从 Issue 正文可间接还原真实使用场景：

- **使用场景**：在 SwiftUI 中以 `Col`/`Row`/`Form`/`Grid` 组合构建紧凑（零 padding）的表单/数据录入界面，使用 `Input`、`TextArea`、`Select`、`DatePicker`、`Slider` 等控件。
- **痛点**：控件获得焦点或触发校验错误时，指示环绘制在布局边界之外而被容器裁剪，导致**用户无法感知当前焦点位置与错误字段**——对键盘导航和无障碍场景伤害尤为明显。
- **满意度倾向**：报告者选择直接提交修复 PR 而非仅抱怨，侧面反映其对项目架构的认可与深度参与意愿；但容器裁剪与控件外溢绘制的边界约定未在文档层面明确，是可改进的体验盲区。

---

## 8. 待处理积压

> ⚠️ 本报告数据窗口仅覆盖过去 24 小时，无法识别更早的长期未响应条目，以下为当前需维护者关注的事项：

| 条目 | 状态 | 停留时长 | 建议动作 |
|------|------|---------|---------|
| PR [#2122](https://redirect.github.com/thesysdev/openui/pull/2122) | 待 review / 待合并 | < 1 天 | **优先处理**——配套 Issue 仍在 OPEN 状态，修复方案明确，尽早合并可关闭 [#2121](https://redirect.github.com/thesysdev/openui/issues/2121) |
| Issue [#2121](https://redirect.github.com/thesysdev/openui/issues/2121) | OPEN，无维护者标签/回复 | < 1 天 | 可直接关联至 #2122，合并后随 PR 关闭 |

---

**健康度小结**：单日流量偏低（1 Issue / 1 PR / 0 Release / 0 Merge），但无负面信号；贡献者自发闭环（Bug+Fix 同日完成）体现社区自驱力良好。当前唯一待办是维护者对 [#2122](https://redirect.github.com/thesysdev/openui/pull/2122) 的 review——这一动作将直接决定本期唯一进展能否落地，建议优先响应。

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render 项目动态日报

**📅 日期：2026-12-30** | **📦 仓库：[vercel-labs/json-render](https://github.com/vercel-labs/json-render)**

> **数据快照**（过去 24 小时）：Issue 更新 1 条（新开 1 / 关闭 0）｜PR 更新 6 条（待合并 4 / 关闭或合并 2）｜版本发布 0 个｜评论数据多数缺失，热度以状态流转为准

---

## 1. 今日速览

过去 24 小时项目呈现**「社区高活跃、维护侧节奏平稳」**的态势：6 条 PR 动态与 1 条新 Issue，无新版本发布。最大亮点是昨日报告的 Zod `.describe()` 描述丢失 Bug（[#669](https://redirect.github.com/vercel-labs/json-render/issues/669)）在**不到 24 小时内**即获得社区修复 PR（[#672](https://redirect.github.com/vercel-labs/json-render/pull/672)），上报—修复闭环速度值得肯定。贡献者 WinSalty 单日连开 3 个 PR（1 个核心修复 + 2 个文档增强），覆盖正确性与入门体验两条线；ARK3r 的 presentation 大型特性 PR（[#652](https://redirect.github.com/vercel-labs/json-render/pull/652)）已开放 12 天仍未合入。**健康度评估：良好**——贡献输入源源不断，但审查/合并吞吐略显滞后，需防止积压。

---

## 2. 项目进展

窗口期内 2 条 PR 状态更新为 CLOSED（数据未区分是否合入主干，状态标记为 CLOSED）：

| PR | 内容 | 意义 |
|---|---|---|
| [#646](https://redirect.github.com/vercel-labs/json-render/pull/646) fix(ink): declare zod as a peer dependency | 将 `zod ^4.0.0` 加入 `@json-render/ink` 的 peerDependencies，与其他 renderer 包对齐 | 移除 ink/终端渲染用户在干净环境下的安装阻塞，属于**安装链路正确性修复** |
| [#574](https://redirect.github.com/vercel-labs/json-render/pull/574) docs: review checks for new packages and prop limits | 将社区包审查中反复出现的整改项写入 CONTRIBUTING.md：依赖声明与 peer 放置、样式仅限包自身依赖、数值 prop 设上限防畸形 spec 请求无边界资源 | **贡献治理走向标准化**，对应历史问题 #240/#181 的经验沉淀 |

**在途进展：**
- [#672](https://redirect.github.com/vercel-labs/json-render/pull/672)（今日新开）：针对 #669 的完整修复已就位，覆盖 `formatZodType`、`zodToJsonSchema`、`yamlPrompt()` 重复实现及捆绑 shadcn catalogs，等待审查。
- [#652](https://redirect.github.com/vercel-labs/json-render/pull/652)：持续活跃（12-29 有更新），等待审查。

**推进评估：** 本窗口关闭项以治理与文档为主，核心 bug 修复**在途未落地**。若 #672 尽快合入，下一个 patch 版本将修复直接影响生成质量的关键缺陷——这是当前对用户价值最高的一步。

---

## 3. 社区热点

> 注：本窗口内 Issue/PR 评论数均为 0 或缺失，热度主要体现在**链式反应与贡献方向**上。

- **当日最热链路：Issue #669 ↔ PR #672**。背后诉求直指项目核心价值：json-render 的关键路径是把 Zod schema 转换为 prompt / JSON Schema 交给 LLM 生成 UI spec，`.describe()` 是开发者向模型传递 prop 语义的唯一通道。被静默丢弃意味着生成质量下降且**无任何报错**，难以察觉。该诉求由社区自行识别并自行修复，显示了较高的贡献者成熟度（PR 描述遵循 Problem/Solution 规范，定位到 `formatZodType` 与 `yamlPrompt()` 中的重复实现）。
- **[#671](https://redirect.github.com/vercel-labs/json-render/pull/671)（how it works 图解）与 [#670](https://redirect.github.com/vercel-labs/json-render/pull/670)（简体中文 README）**：反映降低上手门槛、扩展非英语受众的诉求。#670 明确注明英文版为 source of truth，翻译维护意识成熟。
- **[#652](https://redirect.github.com/vercel-labs/json-render/pull/652)**：来自 Discussion「Spatial views, visualizations and presentations」的落地实现，持续吸引关注。

---

## 4. Bug 与稳定性

| 严重度 | 问题 | 状态 | 修复 PR |
|---|---|---|---|
| **中高**（功能性正确性缺陷，影响核心 LLM 生成链路，非崩溃类） | [#669](https://redirect.github.com/vercel-labs/json-render/issues/669)：`catalog.prompt()` 与 `catalog.jsonSchema()` 丢弃 Zod `.describe()` 文本 | OPEN | ✅ 已有 [#672](https://redirect.github.com/vercel-labs/json-render/pull/672)（未合并） |

**细节分析（综合 #669 与 #672 描述）：**
- 根因：`formatZodType` 与 `zodToJsonSchema` 仅返回类型信息；`yamlPrompt()` 内部还存在一份重复实现的 `formatZodType`，存在同样缺口——**代码重复导致行为不一致**的典型案例。
- 影响面：所有依赖 prop 描述提升生成质量的用户，**捆绑的 shadcn catalogs 同受影响**；因无报错、仅表现为生成质量下降，实际受影响用户可能远多于上报数。
- ✅ 已解决：[#646](https://redirect.github.com/vercel-labs/json-render/pull/646) `@json-render/ink` 的 zod peer dependency 缺失（CLOSED，12-29）。
- 窗口期内**无崩溃/回归类报告**。

---

## 5. 功能请求与路线图信号

- **[#652](https://redirect.github.com/vercel-labs/json-render/pull/652) `@json-render/presentation`**：scenes + persistent stage，将单 spec 渲染扩展为**序列化呈现**（演讲、导览）。源于既有 Discussion，说明「空间视图/可视化/演示」方向存在真实需求，是当前**最明确的路线图信号**；若合入，预计进入下一个 minor 版本。
- **[#574](https://redirect.github.com/vercel-labs/json-render/pull/574)（已关闭）隐含信号**：社区生态包数量增长带来治理需求——未来新包提交将面临更明确的审查清单，且 spec 中数值 prop 的安全上限将成为规范，可预期**生成 spec 的安全性约束**会逐步收紧。
- **[#671](https://redirect.github.com/vercel-labs/json-render/pull/671) / [#670](https://redirect.github.com/vercel-labs/json-render/pull/670)**：文档与国际化双线推进，暗示项目进入「降门槛、扩受众」阶段，Adoption（采用率）优先级上升。

---

## 6. 用户反馈摘要

- **LGLabGreg（[#669](https://redirect.github.com/vercel-labs/json-render/issues/669)）**：在 0.24.0 环境下为 props 编写 `.describe()` 文档，发现模型「永远看不到」。痛点在于**静默的信息丢失**——无错误提示，只能靠对比生成结果察觉，排障成本高。期望 prompt 与 JSON Schema 均完整携带描述。
- **ink 用户（[#646](https://redirect.github.com/vercel-labs/json-render/pull/646) 关闭前反映）**：干净环境下安装 `@json-render/ink` 即模块解析失败——印证终端/CLI 渲染场景存在真实用户群。
- **中文社区（[#670](https://redirect.github.com/vercel-labs/json-render/pull/670) 侧面印证）**：存在本地化文档阅读需求。
- **呈现场景（[#652](https://redirect.github.com/vercel-labs/json-render/pull/652)）**：演讲、导览式序列化展示是用户期待的能力。
- ⚠️ 本窗口评论数据缺失（多为 0/undefined），无法量化满意度趋势，以上为从 Issue/PR 描述中提炼的定性反馈。

---

## 7. 待处理积压

| 事项 | 开放时长 | 建议 |
|---|---|---|
| [#652](https://redirect.github.com/vercel-labs/json-render/pull/652) presentation 特性 PR | **12 天**（12-18 起） | 🔴 优先关注：涉及新包与 API 设计，建议尽快安排审查或拆分，避免与 core 演进冲突后需大幅 rebase |
| [#672](https://redirect.github.com/vercel-labs/json-render/pull/672) 核心修复 PR | 今日新开 | 🟡 建议优先级最高的快速审查项，48 小时内处理为宜 |
| [#671](https://redirect.github.com/vercel-labs/json-render/pull/671) / [#670](https://redirect.github.com/vercel-labs/json-render/pull/670) 文档 PR | 今日新开 | 🟢 小改动，可批量快速合入 |
| [#669](https://redirect.github.com/vercel-labs/json-render/issues/669) | 1 天 | 待 #672 合入后关闭，并在 release notes 中提示受影响的 bundled shadcn catalogs 用户 |

**积压健康度：** 本窗口数据中无超过 30 天未响应的 Issue/PR，整体积压可控；风险集中在 **#652 的审查延迟**与**今日三连 PR 的审查吞吐**上。若维护者能在未来一周内处理完上述 4 个待合并 PR，项目将同时收获一个核心修复、两项文档增强与一个新能力包。

---

*数据来源：GitHub 公开数据（过去 24 小时窗口）。PR 关闭项未区分「合入主干」与「直接关闭」，请以仓库实际状态为准。*

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目动态日报

**日期：2026-12-30** ｜ 数据源：GitHub 过去 24 小时活动 ｜ 仓库：[CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit)

| 核心指标 | 数值 |
|---|---|
| Issue 更新 | 4 条（新开/活跃 4，关闭 0） |
| PR 更新 | 53 条（待合并 34，合并/关闭 19） |
| 新版本发布 | 0 个 |

---

## 1. 今日速览

过去 24 小时 CopilotKit 呈现**“高吞吐、清理型”**的工程节奏：53 条 PR 更新中 19 条合并/关闭，关闭率约 36%，且其中可见的多为 7—11 月的长龄积压（平均滞留约 3 个月），显示维护者正在系统性消化 backlog。同日新增 2 个前瞻性修复 PR（[#9003](https://redirect.github.com/CopilotKit/CopilotKit/pull/9003)、[#9002](https://redirect.github.com/CopilotKit/CopilotKit/pull/9002)），修复管线保持活跃。社区侧，Vue v2 RC（`@copilotkit/vue@2.0.0-rc.84`）用户一天内连报 2 个 UI 组件 bug，而一条 7 月的渲染 bug（[#5979](https://redirect.github.com/CopilotKit/CopilotKit/issues/5979)）半年未修、今日再度活跃——**v2 发布前的 UI 打磨压力是当前最大风险点**。无新版本发布，项目整体健康度：工程侧活跃偏高，用户侧 bug 响应偏弱（今日 Issue 关闭数为 0）。

---

## 2. 项目进展

> 本期合并/关闭共 19 条，以下按数据窗口内可见的 9 条归类（数据未区分 merged 与 closed）。

**面向用户的核心修复（最大增量价值）**
- [#6337](https://redirect.github.com/CopilotKit/CopilotKit/pull/6337) / [#6341](https://redirect.github.com/CopilotKit/CopilotKit/pull/6341)：MCP Apps tool-call 失败此前在 UI 上呈现为**空白盒子**（`mcp.excalidraw.com` 约 1/5 概率返回 `isError: true`），两 PR 分别覆盖 React 与 Vue/Angular，完成三端错误呈现一致性。8 月创建，历时约 5 个月关闭。
- [#7221](https://redirect.github.com/CopilotKit/CopilotKit/pull/7221)：修复 LangGraph Python 异步 note 跨 turn 复用 tool-call ID 导致结果/卡片丢失的问题。

**工程基础设施与可观测性**
- [#8648](https://redirect.github.com/CopilotKit/CopilotKit/pull/8648)：GHCR 审计自 10 月 16 日起**每日静默失败**（PAT 过期 + 告警步骤被跳过），现已补上 Slack 告警链路。
- [#8183](https://redirect.github.com/CopilotKit/CopilotKit/pull/8183)：AI 生成 release notes 的 fallback 失败此前静默吞掉，现在在 Actions UI 中显式可见。
- [#5872](https://redirect.github.com/CopilotKit/CopilotKit/pull/5872) / [#5951](https://redirect.github.com/CopilotKit/CopilotKit/pull/5951) / [#5958](https://redirect.github.com/CopilotKit/CopilotKit/pull/5958)：showcase D6 测量引擎（fail-closed Phase 0）、D0 监控 staging 杠杆、共享浏览器崩溃自愈——7 月的长龄质量工程批量落地。
- [#9001](https://redirect.github.com/CopilotKit/CopilotKit/pull/9001)：修复 #7221 合入后 CI `Substring shadow count (143) > ceiling (142)` 的回归，当日提出当日关闭，响应速度良好。

**整体评估**：本期以质量工程和长尾缺陷消化为主，用户可见收益集中在 MCP Apps 错误提示三端补齐；v2 RC 持续修补（今日新开的 runtime/输入组件修复），项目向前推进约“一个积压清理周期”。

---

## 3. 社区热点

*（PR 评论数据缺失，按 Issue 评论数排序）*

1. **[#5979](https://redirect.github.com/CopilotKit/CopilotKit/issues/5979) — 长对话快速滚动/切换标签页后消息重叠错位（7 评论，热度和资历双第一）**
   7 月 15 日报告，至今 168 天未关闭，7 条评论表明多名用户可复现。疑似虚拟滚动实现缺陷（消息堆叠、错位渲染）。**背后诉求**：长对话生产用户对渲染稳定性的持续不满，是当前最明显的社区耐心消耗点。

2. **[#8990](https://redirect.github.com/CopilotKit/CopilotKit/issues/8990) — CopilotPopup 经 chat-view slot 重渲染时丢失附件队列（4 评论）**
   Vue 3.6 + `@copilotkit/vue@2.0.0-rc.84` + AG-UI 场景下，用户选完文件后附件队列在重渲染中丢失。**背后诉求**：v2 slot/composition API 与内置功能（attachments）的兼容性，早期采用者希望“自定义 UI 但不牺牲内置能力”。

3. **[#8899](https://redirect.github.com/CopilotKit/CopilotKit/issues/8899) — A2UI interrupt + resume 功能请求（4 评论）**
   Mastra + AG-UI + A2UI 用户希望 tool 暂停 → 渲染 A2UI 卡片收集用户输入 → 恢复同一 tool。**背后诉求**：human-in-the-loop 与 agent-generated UI 尚未闭环，多 agent 框架用户被卡在审批/确认类工作流上。

4. **[#8991](https://redirect.github.com/CopilotKit/CopilotKit/issues/8991) — Popup 自身 overlay（z-index 1200）遮挡内部菜单（z-index 50）（2 评论）**
   与 #8990 同一报告者、同一版本，输入区 `+` 菜单 DOM 存在但不可见，暴露组件内部 stacking context 未隔离的设计问题。

---

## 4. Bug 与稳定性

**今日报告的开放 Bug（均无对应 fix PR）**

| 严重度 | Issue | 影响 | Fix PR |
|---|---|---|---|
| 高 | [#8990](https://redirect.github.com/CopilotKit/CopilotKit/issues/8990) | 附件队列丢失 = 用户输入数据丢失，阻塞 AG-UI 文件上传工作流 | 暂无 |
| 中高 | [#8991](https://redirect.github.com/CopilotKit/CopilotKit/issues/8991) | `+` 菜单完全不可见，功能不可用级缺陷 | 暂无 |
| 中 | [#5979](https://redirect.github.com/CopilotKit/CopilotKit/issues/5979) | 消息渲染损坏，长对话可用性受损，**滞留 168 天** | 暂无 |

**修复管线中的已知稳定性问题（已有 PR，均在 OPEN）**

- [#8896](https://redirect.github.com/CopilotKit/CopilotKit/pull/8896)：tool call 无结果后，该 thread **后续所有消息失败**（会话卡死级缺陷）→ 有 fix PR，待合并。
- [#9003](https://redirect.github.com/CopilotKit/CopilotKit/pull/9003)（今日新开）：v1 `LangChainAdapter` 接收单条完整 `AIMessageChunk` 回复时抛 `RUN_ERROR` → 有 fix PR。
- [#9002](https://redirect.github.com/CopilotKit/CopilotKit/pull/9002)（今日新开）：textarea 防抖竞态——被取代的调用会错误清除活动的 `AbortController` → 有 fix PR。
- [#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811)：LangGraph stream 提前上报 `RUN_FINISHED` 导致丢失最终 state → 升级 `@ag-ui/langgraph` 至 0.0.49。
- [#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686)：自托管 runtime 持占位符 key（`ck_dummy_*`）对托管 Intelligence 网关**每日 112k 次无效握手、已持续 2 个月** → 有 fix PR，运维影响大，建议优先合入。

**结论**：核心 runtime 的深度缺陷修复管线健康，但 **Vue v2 RC 的 UI 组件层质量缺口正在累积**（今日 3 条 bug 中 2 条来自 rc.84）。

---

## 5. 功能请求与路线图信号

- **A2UI + HITL 闭环（[#8899](https://redirect.github.com/CopilotKit/CopilotKit/issues/8899)）— 纳入下一版本概率：中高**
  佐证信号：[#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354)（Python A2UI backend auto-injection 文档，OPEN 49 天）、[#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811)（AG-UI 依赖升级）均在推进 A2UI/AG-UI 生态。判断：短期可能以文档/示例先行（#8354 模式），框架级 interrupt-resume API 需排期。
- **Channels 走向成熟**：[#8984](https://redirect.github.com/CopilotKit/CopilotKit/pull/8984) 是本期唯一**破坏性变更**（`fix(channels)!`）——Slack/Discord 回复默认不再 @ 整个频道/角色组。暗示 channels 功能接近稳定，若随下次 release 发布，**用户需注意迁移**（显式 mention 行为变更）。
- **Vue v2 GA 临近**：[#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456)（Vue sub-agents 委托日志示例）、[#8543](https://redirect.github.com/CopilotKit/CopilotKit/pull/8543)（Mastra + React Native 文档对齐）密集补齐 Vue v2 API 文档，结合 rc.84 版本号，正式版或在路线图近期——但 #8990/#8991 表明 RC 质量门槛尚未达标。
- **自托管/托管边界明确化**：[#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686) 显示团队在收敛自托管 runtime 与托管 Intelligence 网关（`wss://realtime.intelligence.copilotkit.ai`）的握手语义，商业功能线持续演进。

---

## 6. 用户反馈摘要

**痛点**
- **v2 RC 早期采用者被基础 UI bug 阻塞**：Undefined100 的两份报告（#8990/#8991）均附完整复现步骤、版本号与 DOM 检查结果，说明用户在认真做生产集成验证，但 props 丢失与 z-index 遮挡直接卡住附件上传流程。
- **HITL 工作流不完整**（#8899）：Mastra/A2UI 用户需“暂停 tool 等人”的场景目前只能绕道实现，对审批类 agent 应用是硬约束。
- **老 bug 响应迟缓**（#5979）：168 天、7 条评论、零修复信号，长对话用户的挫败感在累积。

**积极信号**
- 报告质量普遍很高（精确版本、复现步骤、网络/DOM 层证据），社区与维护者有实质往返（2—7 条评论），说明用户群体是深度集成者而非尝鲜者。
- 用户技术栈向 AG-UI、Mastra、A2UI、MCP Apps 等新范式集中，CopilotKit 在多 agent 框架互操作生态中占据实际选型位置。

---

## 7. 待处理积压

**Issue 侧（最需维护者关注）**
- 🔴 [#5979](https://redirect.github.com/CopilotKit/CopilotKit/issues/5979)：**168 天未关闭**，7 评论，无 fix PR。建议纳入 v2 UI 打磨专项，并对用户可见渲染 bug 设定响应 SLA（本期 Issue 关闭数为 0）。

**PR 侧（长龄 OPEN，按滞留天数）**

| PR | 滞留 | 说明 |
|---|---|---|
| [#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354) | 49 天 | A2UI Python backend 文档，受 docs 栈式提交拖累 |
| [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) | 43 天 | Vue sub-agents 文档示例 |
| [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) | 41 天 | ⚠️ 标注 "do not merge" 的 docs stack 预览专用 PR，**非真实积压**，但长期挂在 open 列表会污染看板 |
| [#8543](https://redirect.github.com/CopilotKit/CopilotKit/pull/8543) | 37 天 | Mastra/RN 文档对齐 |
| [#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686) | 23 天 | **建议优先**：每天 112k 次无效握手的运维噪音已持续 2 个月 |
| [#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811) | 15 天 | LangGraph stream recovery 依赖升级 |

**结构性观察**：docs 类 PR 因栈式提交串行滞留近 5—7 周（#8354→#8456→#8543 依赖链可见）；本期已关闭 PR 平均年龄约 99 天（最长 [#5872](https://redirect.github.com/CopilotKit/CopilotKit/pull/5872) 174 天），说明积压清理已在推进但周期偏长。**建议：优先合入 #8686（立即消除运维噪音）、为 #5979 指定负责人、给 docs 栈设计并行评审机制。**

---

*本日报基于 GitHub 公开活动数据生成；PR 评论数字段缺失，热点排序仅基于 Issue 互动数据。*

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*