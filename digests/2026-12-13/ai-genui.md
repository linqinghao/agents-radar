# 生成式 UI 生态日报 2026-12-13

> Issues: 19 | PRs: 43 | 覆盖项目: 4 个 | 生成时间: 2026-12-13 12:21 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告

**数据窗口**：2026-12-13（过去 24 小时）｜**覆盖项目**：a2ui · OpenUI · json-render · CopilotKit

---

## 一、生态全景

生成式 UI 赛道整体已越过“能跑通”阶段，进入**协议深化与生产加固期**。四项目今日动态共同指向三个关键词：工具协议集成（json-render 的 MCP 四部曲、a2ui 解锁 Google ADK、CopilotKit 的 AG-UI usage 计量）、安全与资源边界（四项目中三个有安全/防护类动态，含一个未修复高危项）、流式正确性（OpenUI 解析器一致性、json-render 流协议重构、CopilotKit run 事件可靠性）。社区供给端显著强于消化端——Bug 当日配套修复 PR 已成常态（各项目 Bug 修复 PR 覆盖率 50%–100%），但 4 个项目中 3 个今日零合并，**评审带宽是全生态的共性瓶颈**。版本成熟度呈梯度分布：CopilotKit（v1.92.1，发布管线自动化）> a2ui（v1.0 后修补期）> json-render（0.24.0，为含破坏性变更的 0.25.x 蓄力）。值得关注的是层间整合已现端倪——CopilotKit v1.92.1 发布说明包含 "A2UI / Inspector" 打磨项，协议层项目正开始向应用框架层输送能力。

---

## 二、各项目活跃度对比

| 指标 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| Issue 活跃 / 关闭 | 6 / 0 | 6 / 0 | 2 / 0 | 5 / 0 |
| PR 活跃 / 合并 | 5 / 0 | 6 / 0（清理 1 条 7 个月积压玩笑 PR） | 13（9 条当日新开）/ 0 | 19 / 6（完成率 ≈32%） |
| Release | 0 | 0 | 0 | **1（v1.92.1 patch，含安全修复）** |
| Bug→修复 PR 闭环率 | 50%（今日 2 新 Bug，1 项有修复；**高危安全项 #4762 无修复**） | 80%（4/5） | 100%（在途 8 项 Bug 均有修复 PR） | ~100%（5/5，其中 2 项当日闭环） |
| 最长积压 | PR #4272 约 **26 天** | Issue #1326 约 2 个月 | 协议重构系列 PR 3 天 | PR #7672 约 **10 周** |
| 版本阶段 | v1.0 后修补期 | 解析器深化期 | 0.24.0（0.25.x 蓄力） | 1.92.x 成熟维护期 |

**要点**：CopilotKit 是唯一实现“当日合并 + 当日发版”的项目；json-render 开发强度全场最高（单日 9 PR）但为单人驱动；a2ui 与 OpenUI 呈“管道充实、账面零进展”状态——问题均在评审侧而非贡献侧。

---

## 三、共同关注的功能方向

| 共同方向 | 涉及项目 | 具体诉求与信号 |
|---|---|---|
| **错误可诊断性** | a2ui、json-render | a2ui #4623：渲染函数异常全部坍缩为 `EXECUTION_ERROR`，要求可定制 error code（4 条评论，最热功能请求）；a2ui #4626：Express 校验报错指向错误根因；json-render #577：MCP 校验失败仅报裸 `Invalid input`。共同诉求：**可分类、可定位的错误信号**以驱动 agent 的重试/降级决策 |
| **MCP / 工具调用协议兼容** | json-render、a2ui、CopilotKit | json-render #575–#578 四部曲修复 Gemini/OpenAI 工具调用失败（递归 `$ref`、参数序列化被拒、错误不可读）；a2ui #4761 移除 Zod 3 pin 以解锁 `@google/adk`；CopilotKit #8792 将 prompt-cache 写入纳入 AG-UI usage 计量 |
| **流式一致性与可靠性** | 全部四项目 | OpenUI 三个高严重度 Bug 全部源于流式/批处理解析分歧（含 token 截断时旧定义残留）；json-render 以 braced call-tree 重构默认流并统一 6 个渲染器；CopilotKit #8789 修复网关故障时 RUN 终结事件被丢弃；a2ui #4698 修正 “Express 不支持流式” 的文档错误 |
| **多框架渲染覆盖** | 全部四项目 | a2ui 接入 AgnosticUI（Lit/React/Vue 渲染器目录，PR #4272）；OpenUI #1326 请求 Solid 2.0 运行时（沉寂两月后复活，3 条评论）；json-render 统一 react/vue/solid/svelte/react-native/ink 六包；CopilotKit 修复 Svelte 与 React 侧修复不同步问题（#8791，同类问题已两次出现） |
| **安全与资源防护** | a2ui、json-render、CopilotKit | a2ui #4762 `requiresUserActivation` 被动执行（高危未修复）+ #4763 不可信 JSON Pointer DoS 向量；json-render #562 密钥明文泄露 + #582–#585 校验/渲染/诊断预算上限（2,387 个沙箱测试通过）；CopilotKit v1.92.1 安全修复 + Python fail-closed 授权默认值 |

此外，**文档追赶**是四项目共同的隐性主线（a2ui v1.0 文档纠错、CopilotKit 7-PR 文档栈、OpenUI 文档数值修正、json-render 新协议全量文档），表明各项目均处于“能力先行、文档还债”阶段。

---

## 四、差异化定位分析

| 维度 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| **核心定位** | Agent 驱动 UI 协议（含用户激活安全语义），Python 核心 + 多语言客户端 | 框架无关 UI 语言内核，强调解析确定性 | Spec 目录渲染引擎，MCP 工具调用优先 | 全栈 Copilot 应用框架（组件 + runtime + 协议） |
| **功能侧重** | 执行边界安全、被动绑定语义、v1.0 文档一致性 | 流式/批处理解析一致性、元数据可信度、conformance 测试 | token 成本优化、多厂商模型兼容、资源预算、RSC 集成 | runtime 稳定性、usage 计量、审计/abort 语义、跨框架组件、质量基建 |
| **目标用户** | 面向**外部终端用户**部署 agent 的开发者 | 渲染器与下游工具作者（生态工具链） | 生产环境渲染**用户自建 spec** 的团队、MCP 多厂商用户 | 企业级、合规敏感的全应用 Copilot 集成方 |
| **技术路线** | Python `a2ui_core` + Angular 等客户端适配 | 单一 `lang-core` 内核 + 各框架一等运行时 | SpecStream 流编译器 + catalog 组件 + 6 渲染器包 | AG-UI 协议 + runtime 服务 + React/Svelte/Vue 组件族 |
| **生态动作** | Google ADK 兼容、AgnosticUI 接入；**被 CopilotKit 上层采用** | 第三方渲染器以官方 conformance fixtures 反向验证 | Gemini/OpenAI 兼容修复、tui peer 范围解锁 | OpenDots/TanStack 前置集成、Showcase 证据链体系 |

**定位光谱**：从“协议规范”到“应用框架”——OpenUI、a2ui 偏内核与协议层（输出被上层消费），json-render 居中（渲染引擎 + 工具协议），CopilotKit 偏应用层。关键分化在于协议押注：json-render 全面拥抱 MCP 多厂商，a2ui 向 Google ADK 靠拢，CopilotKit 深耕自有 AG-UI 协议。

---

## 五、社区热度与成熟度

**成熟度分层**（由高到低）：

1. **CopilotKit · 成熟维护期**——唯一有合并与发版（自动化管线 + AI 增强发布说明），内部质量基建（Showcase 证据链验证）投入稳定，但存在 10 周级长尾积压。
2. **a2ui · v1.0 后稳定期**——5 位具名贡献者活跃、当日自修复能力强，但维护者零合并，26 天 PR 积压已产生贡献者流失风险（roblevintennis）。
3. **OpenUI · 协议深化期**——社区参与质量全场最高（三位贡献者均为“Issue + 复现 + 修复 PR”三件套），且生态工具链开始反向贡献质量信号。
4. **json-render · 快速迭代期**——开发强度最高，但 lahfir 一人占 12/13 PR，**单人集中度是显著的项目风险**；外部参与少而精（#580 为典型“差一步即采用”信号）。

**热度分维度看**：开发强度 json-render > CopilotKit > a2ui ≈ OpenUI；交付吞吐 CopilotKit 一家独有；参与质量 OpenUI 与 a2ui 领先；外部采用信号 json-render（生产评估用户）与 OpenUI（黑客松生态产出）最明确。

---

## 六、值得关注的趋势信号

1. **安全边界从加分项变为准入门槛**。三个项目同日出现安全动态（a2ui 用户激活语义绕过、json-render 密钥泄露与校验预算、CopilotKit 安全 patch），表明生成式 UI 正从“渲染可信 agent 输出”走向“渲染不可信模型输出”的生产场景。**参考价值**：选型时应将“不可信输入处理、资源上限、密钥脱敏、fail-closed 默认值”列为一票否决项，而非锦上添花项。

2. **token 成本优化下沉到协议层**。json-render 用 braced call-tree 替换 RFC 6902 patch 流、消除元素 ID 与重复 key 的 token 开销；CopilotKit 补齐 cache 写入计量。协议本身的模型输出成本开始被显式设计。**参考价值**：评估生成协议时把 token 效率纳入核心指标。

3. **“流式 = 批处理”正成为生态一致性契约**。OpenUI 三个 Bug 全部源于两条解析路径分歧，且下游已用官方 fixtures 反向验证实现。**参考价值**：自研或选用渲染器时，应将“流式渲染结果与最终重解析一致”写入验收标准；token 截断是高频场景而非边缘 case。

4. **错误可诊断性是 agent 工程化的下一站**。a2ui 与 json-render 的社区热点均指向“可分类错误码 + 根因定位”，这是 agent 做重试/降级决策的前提。对构建 agent 的团队，值得在自身错误协议设计中对齐这一诉求。

5. **评审带宽是全生态最稀缺资源**。3/4 项目零合并、各项目均有 3 天至 10 周不等的积压，而贡献供给普遍跑在消化能力前面。**参考价值**：技术选型时关注项目的 review 积压与响应 SLA（如 a2ui 26 天、CopilotKit 10 周），比 star 数更能预示你提交 PR 后的体验。

6. **生态分层与互操作开始显形**。CopilotKit 发布说明含 A2UI 组件、OpenUI conformance fixtures 被第三方消费、协议选型分化（MCP / AG-UI / ADK）——赛道正沿“协议层—渲染层—应用层”形成协作结构。**参考价值**：短期内跨项目锁定风险仍低，但 json-render 0.25.x（默认流格式破坏性变更）与 tui peer 范围变更提示：**接入生成协议的团队应为协议迁移预留适配成本，并优先选择带迁移文档的项目**。

---

**结语**：四项目同日呈现“贡献端繁荣、消化端饱和”的一致形态，行业整体处于从协议竞赛转向生产可靠性的拐点。对开发者的务实建议：企业级全应用集成优先考察 CopilotKit；MCP 优先、spec 渲染场景关注 json-render（留意 0.25.x 迁移）；框架无关运行时选 OpenUI；强安全边界的 agent UI 场景评估 a2ui（但需跟踪 #4762 的修复进度）。

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报 · 2026-12-13

> 数据来源：GitHub（a2ui-project/a2ui），统计窗口为过去 24 小时。

---

## 一、今日速览

过去 24 小时仓库共 6 条 Issue 活跃（新增/活跃 6，关闭 0）、5 条 PR 活跃（待合并 5，合并/关闭 0），无新版本发布。今日动态呈双主线：**Python 核心（a2ui_core）稳定性**新增两个安全/健壮性相关 Bug（#4762、#4763），其中 #4763 当日即出现配套修复 PR；**v1.0 文档纠错**持续推进，#4698/#4699 两个 P2 文档 Issue 分别被 PR #4765/#4760 跟进。社区供给端表现活跃（gspencergoog、douglasmoura-dev、dante01yoon、polina-c、roblevintennis 均有动作，含 Issue 当日出修复 PR 的快速响应），但维护者侧 24 小时零合并、零关闭，评审带宽是最明显的瓶颈。综合判断：项目输入端健康、社区自修复能力强，但消化节奏偏慢。

| 指标 | 数值 |
|---|---|
| Issue 活跃 / 关闭 | 6 / 0 |
| PR 活跃 / 合并 | 5 / 0 |
| 今日新建 Bug | 2（[#4762](https://redirect.github.com/a2ui-project/a2ui/issues/4762)、[#4763](https://redirect.github.com/a2ui-project/a2ui/issues/4763)） |
| 今日新建 PR | 2（[#4764](https://redirect.github.com/a2ui-project/a2ui/pull/4764)、[#4765](https://redirect.github.com/a2ui-project/a2ui/pull/4765)） |
| 新版本发布 | 0 |

---

## 二、版本发布

无新版本发布，Release 频道近 24 小时无任何更新。版本详情从略。

---

## 三、项目进展

今日**无 PR 合并、无 Issue 关闭**，账面进展为零；实际进展全部沉淀在待合入管道中：

| PR | 类型 | 交付内容 | 状态 |
|---|---|---|---|
| [#4761](https://redirect.github.com/a2ui-project/a2ui/pull/4761) | build(deps) | 移除根目录 Zod 3 全局 pin，解锁 `@google/adk`（需 Zod 4）在本仓库的使用 | 待评审（12-12 提交） |
| [#4764](https://redirect.github.com/a2ui-project/a2ui/pull/4764) | fix(python) | 修复 [#4763](https://redirect.github.com/a2ui-project/a2ui/issues/4763)：DataModel 数组索引解析防越界数字段 | 待评审（当日提交） |
| [#4760](https://redirect.github.com/a2ui-project/a2ui/pull/4760) | docs(angular) | 修复 [#4699](https://redirect.github.com/a2ui-project/a2ui/issues/4699)：v1.0 正确初始化方式 + 自定义组件示例 | 待评审（12-12 提交） |
| [#4765](https://redirect.github.com/a2ui-project/a2ui/pull/4765) | docs(samples) | 修复 [#4698](https://redirect.github.com/a2ui-project/a2ui/issues/4698) Node 示例部分：更正 Express 可流式 | 待评审（当日提交） |
| [#4272](https://redirect.github.com/a2ui-project/a2ui/pull/4272) | docs(ecosystem) | 新增 AgnosticUI v1.0 组件目录及 Lit/React/Vue 渲染器生态介绍 | 待评审（11-17 起积压约 26 天） |

**推进评估**：若本批 PR 完成评审合入，项目将在一个评审周期内补齐 Python 核心健壮性、Google ADK 依赖兼容、v1.0 文档链路（Angular 安装指引、示例流式说明）以及多框架渲染生态四块拼图，是近期质量较高的一批贡献。当前瓶颈不在贡献量，而在评审吞吐。

---

## 四、社区热点

按评论数排序（所有条目 👍 均为 0，热度以讨论深度计）：

1. **[#4623](https://redirect.github.com/a2ui-project/a2ui/issues/4623)**（4 评论，12-12 更新）— 渲染函数实现方希望自选 `rendererFunctionResponse.error` 的 `code`，目前所有抛出的异常都坍缩为 `EXECUTION_ERROR`。
2. **[#4626](https://redirect.github.com/a2ui-project/a2ui/issues/4626)**（3 评论，今日更新）— Express 中 checks 列表某项缺少 `?` 时，报错指向 `weight`/参数个数/`@checks.0`，而非指出真正的根因项。
3. **[#4698](https://redirect.github.com/a2ui-project/a2ui/issues/4698)**（P2，今日更新）— Python agent 指南与 Node 示例错误声称 Express 不支持流式、Direct JSON 是默认格式，当日被 PR [#4765](https://redirect.github.com/a2ui-project/a2ui/pull/4765) 跟进。

**诉求分析**：热度最高的两条 Issue 来自同一作者，共同指向**错误诊断体验**——agent 开发者需要可分类、可定位根因的错误信号来驱动重试/降级决策，而当前 v1.0 错误信息过于笼统。文档类问题的热度则体现为"当日即被 PR 认领修复"的行动力，说明社区正在自发修补 v1.0 后的文档脱节。

---

## 五、Bug 与稳定性

按严重程度排列：

| 级别 | 问题 | 说明 | 修复状态 |
|---|---|---|---|
| 🔴 高 | [#4762](https://redirect.github.com/a2ui-project/a2ui/issues/4762) [v1.0][python] `requiresUserActivation` 函数在被动绑定与 check 条件中被执行 | 声明了 `requiresUserActivation: true` 的函数（如 `openUrl`）在被动属性绑定和 `CheckRule.condition` 中**无需用户激活即被触发**，违背用户激活安全语义，恶意/有缺陷的 agent 可能借此自动触发敏感操作 | ❌ **暂无修复 PR**，needs-triage，建议尽快定级 |
| 🟠 中 | [#4763](https://redirect.github.com/a2ui-project/a2ui/issues/4763) DataModel 对超长数字索引段抛 ValueError | 不可信 JSON Pointer 携带 >4300 位数字段时触发 Python int 位数上限，`ValueError` 绕过 `MessageProcessor` 的 `A2uiError` 捕获，形成未处理异常（潜在 DoS 向量） | ✅ 修复 PR [#4764](https://redirect.github.com/a2ui-project/a2ui/pull/4764)（当日提交） |
| 🟡 低 | [#4699](https://redirect.github.com/a2ui-project/a2ui/issues/4699) (P2) Angular README v1.0 安装后渲染空白 | 未使用 `useUniversalComponents`/`provideA2UI`，且 `surfaceGroup` 被误写为方法 | ✅ 修复 PR [#4760](https://redirect.github.com/a2ui-project/a2ui/pull/4760) |
| 🟡 低 | [#4698](https://redirect.github.com/a2ui-project/a2ui/issues/4698) (P2) 流式传输与默认格式描述错误 | Python 指南与 Node 示例的文档性缺陷 | ◐ 部分（Node 示例由 [#4765](https://redirect.github.com/a2ui-project/a2ui/pull/4765) 覆盖，Python 指南部分尚无 PR） |

**观察**：今日两个核心 Bug 均集中在 Python 实现且都与"不可信输入/执行边界"相关，建议对 `python/a2ui_core` 安排一轮安全审计。

---

## 六、功能请求与路线图信号

- **[#4623](https://redirect.github.com/a2ui-project/a2ui/issues/4623)**（P2，4 评论）：渲染函数错误码可定制。当前讨论最活跃的功能请求且已带 P2 标签，若纳入将显著增强 agent 对渲染失败的差异化处理能力。暂无关联 PR。
- **[#4626](https://redirect.github.com/a2ui-project/a2ui/issues/4626)**（assigned-for-triage）：Express 校验诊断改进。与 #4623 同属"可诊断性"主题，存在打包处理的可能。暂无关联 PR。
- **[#4761](https://redirect.github.com/a2ui-project/a2ui/pull/4761)**（PR）：解除 Zod 3 pin 以兼容 `@google/adk`——明确的 Google ADK 生态集成信号。
- **[#4272](https://redirect.github.com/a2ui-project/a2ui/pull/4272)**（PR，needs review）：AgnosticUI Lit/React/Vue 渲染器接入生态文档——合入后 v1.0 客户端覆盖面将从官方适配扩展至第三方多框架目录。
- **[#4760](https://redirect.github.com/a2ui-project/a2ui/pull/4760) / [#4765](https://redirect.github.com/a2ui-project/a2ui/pull/4765)**：v1.0 文档追赶——表明发布后的文档一致性是当前维护重点。

---

## 七、用户反馈摘要

- **痛点 1：错误不可诊断**（最具代表性）。mogera551 在两条 Issue 共 7 条评论中反馈："所有渲染函数异常都坍缩成 `EXECUTION_ERROR`"、"Express 校验报错指向 `weight`/参数个数/`@checks.0` 而非真正缺 `?` 的项"——agent 开发者调试成本高，无法基于错误类型做重试/降级决策。
- **痛点 2：文档即坑**。polina-c 实测指出按 Angular README 搭建 v1.0 会得到空白渲染；dante01yoon 在 [#4765](https://redirect.github.com/a2ui-project/a2ui/pull/4765) 中补充：示例注释会误导学习者以为必须用 Direct JSON 才能流式输出。
- **痛点 3：安全边界**。douglasmoura-dev 关注 `requiresUserActivation` 语义在 Python 端未生效（`openUrl` 被动执行）；gspencergoog 从不可信 JSON Pointer 场景暴露健壮性缺口——两者均指向"面向外部用户部署 a2ui"的真实使用场景。
- **满意点**：社区响应速度快——Bug Issue 当日即有修复 PR（#4763→#4764），文档问题当日/次日即有补丁认领。

---

## 八、待处理积压

- 🔴 **PR [#4272](https://redirect.github.com/a2ui-project/a2ui/pull/4272)**（AgnosticUI 生态文档）：2026-11-17 创建，积压约 **26 天**仍处 needs review。外部贡献者 roblevintennis 长期等待存在流失风险，建议优先排期。
- 🟠 **PR [#4761](https://redirect.github.com/a2ui-project/a2ui/pull/4761)**：阻塞 `@google/adk` 在本仓库的使用，影响依赖集成进度，建议尽快评审。
- 🟠 **Issue [#4623](https://redirect.github.com/a2ui-project/a2ui/issues/4623)**：P2 + 4 条评论的活跃功能请求，创建 **8 天**仍处 needs-triage。
- 🟡 **Issue [#4626](https://redirect.github.com/a2ui-project/a2ui/issues/4626)**：创建 8 天，assigned-for-triage 无结论。
- 🟡 **PR [#4760](https://redirect.github.com/a2ui-project/a2ui/pull/4760) / [#4764](https://redirect.github.com/a2ui-project/a2ui/pull/4764) / [#4765](https://redirect.github.com/a2ui-project/a2ui/pull/4765)**：1–2 天内提交，属正常评审窗口，但若评审带宽不足将持续顺延。

**健康度提醒**：过去 24 小时 Issue 关闭率与 PR 合并率均为 0；6 条活跃 Issue 中 4 条带 `needs-triage`、5 条活跃 PR 中 3 条带待评审类标签（needs review / needs-triage）。triage 与 review 环节是当前最需要维护者投入的方向，其中 #4762（安全问题，无修复）应置于队列首位。

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目动态日报

**项目**：[thesysdev/openui](https://github.com/thesysdev/openui) | **日期**：2026-12-13
**核心数据**：Issue 活跃 6 条（新增/活跃 6，关闭 0）｜PR 更新 6 条（待合并 5，关闭 1，合并 0）｜新版本发布 0

---

## 一、今日速览

今日无新版本发布，仓库处于纯开发与审查节奏。过去 24 小时的活动高度聚焦于一个主题：**`lang-core` 流式解析器与批处理解析器的行为不一致**——3 个相关 Bug（#1940/#1944/#1945）在同一天内全部由报告者本人提交了对应修复 PR，形成罕见的“报告即修复”闭环。维护者 ankit-thesys 针对社区反馈的 jsdom 图表崩溃问题（约 12 天前报告）提交修复 #1938，响应速度良好。整体活跃度评估：贡献管道充实、社区参与质量高，但 **Issue 关闭数与 PR 合并数双双为零**，审查吞吐是当前项目节奏的主要瓶颈。

---

## 二、项目进展

今日无 PR 被合并，进展以“进入审查队列”的形式积累，共 5 个待合并 PR：

- **[#1946](https://redirect.github.com/thesysdev/openui/pull/1946)**（0xNoramiya，今日提交）：修复流在重定义语句中截断时，流式解析器保留旧定义而 `parse()` 采用新定义的分歧，关闭 [#1944](https://redirect.github.com/thesysdev/openui/issues/1944)。
- **[#1947](https://redirect.github.com/thesysdev/openui/pull/1947)**（0xNoramiya，今日提交）：使多行三元表达式能跨过 lexer 丢弃的字符（如 U+00A0）继续解析，关闭 [#1945](https://redirect.github.com/thesysdev/openui/issues/1945)。
- **[#1941](https://redirect.github.com/thesysdev/openui/pull/1941)**（gabimoncha，Draft）：对齐流式、批处理与原生解析器三方的 `meta.statementCount`，关闭 [#1940](https://redirect.github.com/thesysdev/openui/issues/1940)，是元数据一致性工作（关联 [#1140](https://redirect.github.com/thesysdev/openui/pull/1140)）的延续。
- **[#1938](https://redirect.github.com/thesysdev/openui/pull/1938)**（ankit-thesys，疑为维护者）：图表组件在无 `matchMedia`/`ResizeObserver`/`canvas` 的 jsdom 环境下可正常挂载，回应 [#1767](https://redirect.github.com/thesysdev/openui/issues/1767)。
- **[#1942](https://redirect.github.com/thesysdev/openui/pull/1942)**（AbhinRustagi）：文档修正——用户/组 ID 长度上限从 64 更正为 96 字符。

**唯一关闭项**：[#517](https://redirect.github.com/thesysdev/openui/pull/517) —— 一个挂了 7 个月、声称“迁移至 Assembly 以提升性能”的玩笑式重写 PR 终被关闭，属于积压清理，无技术影响。

**整体评估**：若 5 个 PR 全部合并，将一次性解决 4 个已知 Bug 并消除一类测试环境阻塞，解析器正确性将明显前进一步；但在合并发生前，项目实际代码无净推进。

---

## 三、社区热点

1. **[#1326 Solid 2.0 运行时支持](https://redirect.github.com/thesysdev/openui/issues/1326)**（3 条评论，今日讨论区最活跃）——10 月 8 日开启的功能请求在沉寂近两个月后于 12-12 再度活跃。诉求明确：`@openuidev/lang-core` 已是框架无关内核，React/Vue/Svelte/Angular 均有一等运行时，唯独缺 Solid。讨论热度说明 Solid 社区用户在持续观望官方表态。
2. **[#1767 图表组件 jsdom 崩溃](https://redirect.github.com/thesysdev/openui/issues/1767)**（2 条评论，今日有更新）—— 单元测试场景的痛点：不预先 stub 两个浏览器 API 就会崩溃，且报错伪装成"Maximum update depth exceeded"，极具误导性。
3. **[#1944 流式解析器截断语义](https://redirect.github.com/thesysdev/openui/issues/1944)**（1 条评论，今日有更新）—— 热点背后的共同诉求：**解析行为的确定性是下游生态的前提**。gabimoncha 在为 Burn the Chat 黑客松构建渲染器项目 [openui-exact](https://github.com/gabimoncha/openui-exact) 时，通过官方 conformance fixtures 反向发现 #1940——生态工具链已开始为 OpenUI 反向贡献质量信号，属健康度正面指标。

---

## 四、Bug 与稳定性

按严重程度排列（今日报告的 Bug 中 4/5 已有修复 PR，闭环率 80%）：

| 严重度 | Issue | 问题概述 | 修复 PR |
|---|---|---|---|
| **高** | [#1940](https://redirect.github.com/thesysdev/openui/issues/1940) | 重定义语句 ID 被重复计数，`meta.statementCount` 流式与批处理不一致，渲染器可能收到不同元数据 | [#1941](https://redirect.github.com/thesysdev/openui/pull/1941) ✅（Draft） |
| **高** | [#1944](https://redirect.github.com/thesysdev/openui/issues/1944) | 流在重定义语句内截断（典型场景：模型 token 上限）时，旧定义残留覆盖新定义——真实高频路径上的数据正确性问题 | [#1946](https://redirect.github.com/thesysdev/openui/pull/1946) ✅ |
| **高** | [#1945](https://redirect.github.com/thesysdev/openui/issues/1945) | lexer 丢弃字符（如 U+00A0 不换行空格）后接 `?` 行，导致流式与批处理解析器对语句边界判断分歧 | [#1947](https://redirect.github.com/thesysdev/openui/pull/1947) ✅ |
| **中** | [#1767](https://redirect.github.com/thesysdev/openui/issues/1767) | `usePrintContext` 每次挂载调用 `window.matchMedia`，jsdom 单测崩溃且报错误导排障方向 | [#1938](https://redirect.github.com/thesysdev/openui/pull/1938) ✅（维护者提交） |
| **中** | [#1939](https://redirect.github.com/thesysdev/openui/issues/1939) | Intelligent UI 的 `FormatDate` 对纯日期值在 time/datetime 样式下虚构午夜时间输出 | ❌ 暂无修复 PR |

**结构性观察**：三个 lang-core 问题（#1940/#1944/#1945）同根同源——流式与批处理两条解析路径对语句边界和语义的判定分歧，均由不同社区贡献者独立发现，说明该分歧不是孤例而是系统性问题，值得在合并三个 PR 后追加一轮一致性回归测试。

---

## 五、功能请求与路线图信号

- **Solid 2.0 运行时（[#1326](https://redirect.github.com/thesysdev/openui/issues/1326)）**：架构上可行性高（框架无关内核 + 已有四个运行时先例），社区兴趣持续（3 条评论、两个月仍活跃）。但**尚无维护者承诺、无关联 PR**，判断为中期路线图候选，纳入下一版本概率低，建议关注后续官方表态。
- **隐性优先级信号**：PR #1941 明确提及 conformance fixtures 与 #1140 的元数据工作，表明**解析器一致性/正确性是项目当前的内部工程重点**——这与今日 lang-core 议题集中爆发相互印证。
- **生态信号**：Burn the Chat 黑客松 Renderer Track 产出独立项目 openui-exact，并用官方一致性测试反向检验协议实现，说明 OpenUI 作为协议规范的生态采用正在加深。

---

## 六、用户反馈摘要

从 Issue 描述与评论中提炼的真实痛点与场景：

- **测试摩擦**：使用 Vitest/Jest + RTL 单测图表组件必须手动 stub 三个浏览器 API，否则得到与根因完全无关的报错（#1767）——前端开发者的日常体验痛点。
- **解析确定性**：渲染器/下游工具作者强依赖“流式解析与保存后重解析结果一致”这一契约，`meta.statementCount` 不一致直接动摇元数据可信度（#1940）。
- **token 截断是常态而非边缘**：用户明确指出模型输出在 token 限额处截断是高频真实场景，截断处理错误会导致旧定义静默残留（#1944）。
- **日期语义困惑**：用户在 Node 24 下直接调用函数验证，发现纯日期被渲染成午夜时间，与函数文档描述不符（#1939）。
- **文档漂移**：文档声称 ID 上限 64 字符而代码实际为 96（#1942）——社区主动提交文档修正，参与意愿正面。
- **满意度面**：贡献者普遍以“issue + 复现 + 修复 PR”三件套形式参与，反馈质量高，对项目协议层面的认真程度体现出较强的社区认同。

---

## 七、待处理积压

| 项目 | 状态 | 建议 |
|---|---|---|
| [#1326 Solid 支持](https://redirect.github.com/thesysdev/openui/issues/1326) | 开启约 2 个月，3 条评论，无官方明确回应 | 维护者宜给出“纳入/暂缓/拒绝”信号，避免社区期待悬空 |
| [#1939 FormatDate 午夜问题](https://redirect.github.com/thesysdev/openui/issues/1939) | 昨日报告，暂无认领或修复 PR | 修复成本低（单函数语义），适合快速处理 |
| PR 审查队列（5 个） | #1938（维护者提交，可能最先合并）、#1946/#1947（同作者成对，建议捆绑审查）、#1941（Draft，长线工作）、#1942（低风险文档） | 优先审查三个高严重度 lang-core 修复，防止解析器分歧在外生态扩散 |
| [#517](https://redirect.github.com/thesysdev/openui/pull/517) | ✅ 已于 12-12 关闭，7 个月积压清零 | 无需行动，正面信号 |

**健康度提示**：今日 Issue 关闭率 0%、PR 合并率 0%，而新增 Bug 全部指向核心解析层。若“零合并日”连续出现，将拉长平均修复周期并挫伤高质量贡献者（本次三位均为 issue+PR 双提交的深度参与者）的积极性——**建议维护者未来 48 小时内优先处理 #1946/#1947/#1938 的审查与合并**。

---

*数据来源：GitHub Issues/PRs API 快照（过去 24 小时窗口）。链接均指向 thesysdev/openui 仓库对应条目。*

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# 📊 json-render 项目动态日报

**仓库**：[vercel-labs/json-render](https://github.com/vercel-labs/json-render)
**日期**：2026-12-13 | **数据周期**：过去 24 小时

---

## 一、今日速览

项目今日呈现"高强度提交、零合并"的蓄力状态：过去 24 小时 PR 更新 13 条（其中 9 条为今日新开），Issue 活跃 2 条，但合并/关闭数为 0，亦无新版本发布。贡献者 [lahfir](https://github.com/vercel-labs/json-render/pulls?q=is:pr+author:lahfir) 单日提交 8 个 PR，集中推进 MCP 工具 schema 兼容性四部曲与资源预算防护；社区贡献者 RealAdhi 提交了针对密钥泄露 Issue #562 的修复 PR #581。叠加 12 月 10 日开启、今日仍在更新的"braced call-tree"流式生成协议重构系列（#563-#566），项目正在为下一个版本积累一次涉及生成协议、渲染器架构与依赖范围的深度升级。**整体活跃度：高；但评审吞吐明显滞后于提交节奏，合并积压是当前最突出的健康度隐患。**

---

## 二、版本发布

今日无新版本发布。当前发布线仍停留在 0.24.0（见 [Issue #562](https://redirect.github.com/vercel-labs/json-render/issues/562) 报告的版本环境）。值得注意的是，在途的 13 个 PR 中包含多个潜在破坏性变更（详见第六节），变更集正在显著累积，预计下一个版本（0.25.x）将是一次需要迁移指南的重要升级。

---

## 三、项目进展

今日 **0 个 PR 被合并**，全部 13 条在途。但从提交脉络可清晰识别四条主线的推进：

**① MCP 工具 schema 加固四部曲（今日新增，#575-#578，作者 lahfir）**

| PR | 主题 | 解决的问题 |
|---|---|---|
| [#575](https://redirect.github.com/vercel-labs/json-render/pull/575) | Part 1 | nullable catalog props 被标记为 required，调用方被迫为每个未设置的 prop 显式传 `null`；改用 `.prefault(null)` |
| [#576](https://redirect.github.com/vercel-labs/json-render/pull/576) | Part 2 | 模型将 `spec` 参数序列化为 JSON 字符串时工具调用被直接拒绝；在 Zod 校验前先行解析 |
| [#577](https://redirect.github.com/vercel-labs/json-render/pull/577) | Part 3 | 校验失败只报裸 `Invalid input`（MCP server 丢弃嵌套 Zod union 错误）；解包并按 catalog 组件名格式化错误 |
| [#578](https://redirect.github.com/vercel-labs/json-render/pull/578) | Part 4 | flat-tree 工具 schema 存在递归 `$ref` 循环与超限 `$defs`，导致 **Gemini/OpenAI 工具调用失败或超限**；去环并紧凑化，同时保留运行时 Zod 严格校验 |

**② 流式生成协议重构系列（12-10 开启，今日有更新，作者 lahfir）**
- [#563](https://redirect.github.com/vercel-labs/json-render/pull/563)：以 braced call-tree 流替换默认的 RFC 6902 patch 信封流，消除手动元素 ID、重复 prop key 等 token 开销，重写默认 prompt 与 `SpecStream` 编译器
- [#564](https://redirect.github.com/vercel-labs/json-render/pull/564)：将 6 个渲染器包（react/vue/solid/svelte/react-native/ink）及 tui 各自手写的 JSONL patch 循环统一到核心 SpecStream 编译器；顺带修复 chat schema 校验时丢弃 `state` 字段的问题
- [#565](https://redirect.github.com/vercel-labs/json-render/pull/565)：`apps/web` 与 `examples/*` 独立生成路由接入 `catalog.createStreamTransform()`，修复原始模型文本直传客户端、位置参数组件调用无法解码的问题
- [#566](https://redirect.github.com/vercel-labs/json-render/pull/566)：全量文档更新，覆盖新流格式与 `createStreamCompiler()/createStreamTransform()` API

**③ 资源预算与防护（今日新增，#582-#585，作者 lahfir）**
- [#583](https://redirect.github.com/vercel-labs/json-render/pull/583)：重复图片 props 统一计入共享渲染预算
- [#584](https://redirect.github.com/vercel-labs/json-render/pull/584)：限制 child 引用物化的重复校验工作量，跨 repeat 作用域缓存校验结果
- [#585](https://redirect.github.com/vercel-labs/json-render/pull/585)：为 MCP form-schema 校验设置诊断预算上限（附注：全部 2,387 个沙箱测试通过）

**④ TUI 安全修复（今日新增）**
- [#581](https://redirect.github.com/vercel-labs/json-render/pull/581)（作者 RealAdhi）：修复 [Issue #562](https://redirect.github.com/vercel-labs/json-render/issues/562)

**净进展评估**：以"进入主干的变更"衡量，今日为 0；以"在途变更"衡量，单日新增 9 个 PR、覆盖 4 大主题，处于近期高峰。瓶颈在评审侧而非开发侧。

---

## 四、社区热点

**1. [Issue #562](https://redirect.github.com/vercel-labs/json-render/issues/562) —— tui peer 依赖锁定导致快照密钥泄露（2 条评论，12-12 仍有更新，为当前评论最多的条目）**
报告者 inherent-vice 指出 `@json-render/tui` 0.24.0 的 peer range `tui ^0.2.1` 将 npm 用户锁在旧版 tui 上，该版本会在 `snapshot.screen` 中明文显示 `agent: "secret"` 文本，而 tui 0.3.0 起已做脱敏。诉求非常明确：**解锁 peer 范围**。目前已有社区修复 PR [#581](https://redirect.github.com/vercel-labs/json-render/pull/581)，issue 本身尚未关闭。

**2. [Issue #580](https://redirect.github.com/vercel-labs/json-render/issues/580) —— react/server 应向 Server Components 传递渲染元素 key（今日新开，1 条评论）**
报告者 ItalyPaleAle 明确表示：0.24.0 的 `@json-render/react/server` 已接近满足其团队需求，"would let us drop our own spec walker"（可放弃自研 spec 遍历器、直接在 Server Components 中渲染 spec），**唯一阻碍是 server component 无法获知自己渲染的是哪个 spec 元素**。这是从 [#369](https://redirect.github.com/vercel-labs/json-render/issues/369) 延续的深度集成诉求，属于典型的"差一步就能采用"信号。

---

## 五、Bug 与稳定性

按严重程度排列（**今日所有上报 bug 均已有对应 fix PR，闭环率 100%，均待合并**）：

| 严重程度 | 问题 | 说明 | 修复 PR |
|---|---|---|---|
| 🔴 高（安全/隐私） | [Issue #562](https://redirect.github.com/vercel-labs/json-render/issues/562) 密钥泄露 | tui <0.3.0 在 `snapshot.screen` 显示 `agent: "secret"` 明文，peer range 锁定放大影响面 | ✅ [#581](https://redirect.github.com/vercel-labs/json-render/pull/581) |
| 🔴 高（兼容性） | flat-tree MCP schema 破坏 Gemini/OpenAI 工具调用 | 递归 `$ref` 循环 + 超限 `$defs` | ✅ [#578](https://redirect.github.com/vercel-labs/json-render/pull/578) |
| 🟠 中高（功能性） | spec 参数 JSON 字符串化被拒 | 模型常见序列化行为导致工具调用失败 | ✅ [#576](https://redirect.github.com/vercel-labs/json-render/pull/576) |
| 🟠 中（可诊断性） | 校验失败仅报裸 `Invalid input` | 无法定位具体组件/判别式不匹配 | ✅ [#577](https://redirect.github.com/vercel-labs/json-render/pull/577) |
| 🟡 中（易用性） | nullable props 强制显式传 `null` | `render-ui`/`render-image` 工具调用负担 | ✅ [#575](https://redirect.github.com/vercel-labs/json-render/pull/575) |
| 🟡 中（资源耗尽风险） | 无上限的重复校验/诊断工作 | 重复 props、child 物化、诊断输出均缺预算 | ✅ [#583](https://redirect.github.com/vercel-labs/json-render/pull/583) / [#584](https://redirect.github.com/vercel-labs/json-render/pull/584) / [#585](https://redirect.github.com/vercel-labs/json-render/pull/585) |
| 🟡 中（校验缺口） | resolved image props 未按 catalog schema 校验 | 含 repeat 实例与自定义 registry 组件 | ✅ [#582](https://redirect.github.com/vercel-labs/json-render/pull/582) |
| 🟡 低（顺带修复） | chat schema 校验时丢弃 `state` 字段 | renderer 实际读取 `spec.state` | ✅ [#564](https://redirect.github.com/vercel-labs/json-render/pull/564)（内含） |

无崩溃或回归类报告。#583-#585 的"预算防护"主题表明团队正在系统性收紧资源上限，降低恶意/超长 spec 输入的服务稳定性风险。

---

## 六、功能请求与路线图信号

**1. Server Components 元素 key 传递（[Issue #580](https://redirect.github.com/vercel-labs/json-render/issues/580)，尚无对应 PR）**
来自有明确生产场景的用户（渲染终端用户自建 spec），且是"唯一阻碍其切换"的缺口。**优先级信号强，建议纳入下一版本规划**。

**2. braced call-tree 生成协议（[#563](https://redirect.github.com/vercel-labs/json-render/pull/563)-[#566](https://redirect.github.com/vercel-labs/json-render/pull/566)，待合并）**
若合并，将是**默认生成流的破坏性变更**：模型输出格式从 RFC 6902 JSONL 迁移到 braced call-tree，所有依赖 prompt/`SpecStream` 的下游需适配；配套文档已就绪（#566）。同时引入 `catalog.createStreamCompiler()/createStreamTransform()` 两个新公共 API。这是下一版本最核心的路线图信号——**token 成本优化被置于首要位置**。

**3. 跨厂商 MCP 兼容（#575-#578）**
四部曲专门修复 Gemini/OpenAI 生态的工具调用问题，表明项目正从单一模型生态向多厂商 MCP 集成扩展，这是明确的路线方向。

**4. 依赖范围变更（[#581](https://redirect.github.com/vercel-labs/json-render/pull/581)，含迁移注意点）**
- tui peer range：`^0.2.1` → `>=0.3.0 <0.6.0`；dev 依赖与示例升至 `^0.5.0`
- tui 0.5.0 移除了 `frame.traps`，渲染器改读 `frame.trapIds` —— **锁定旧 tui 的下游需要同步升级**

---

## 七、用户反馈摘要

- **ItalyPaleAle（生产评估用户，[#580](https://redirect.github.com/vercel-labs/json-render/issues/580)）**：态度整体正面——0.24.0 的 react/server 能力已足以替换其自研 spec walker，痛点是单一 API 缺口（组件无法获知渲染元素 key）导致无法切换。**属于高质量采用信号：真实场景、明确边界、可落地诉求。**
- **inherent-vice（npm 用户，[#562](https://redirect.github.com/vercel-labs/json-render/issues/562)）**：实际遭遇敏感信息明文出现在终端快照中，且被 peer range 剥夺了升级到已修复版本（tui 0.3.0+）的自由。诉求直接：放宽 peer 范围。
- **MCP 多厂商使用者（由 lahfir 系列 PR 的修复对象反推）**：在 Gemini/OpenAI 上遭遇 schema 超限、参数序列化被拒、错误信息不可读等痛点，说明真实用户正在非默认模型上使用 MCP 工具链，此类路径此前验证不足。
- **总体情绪**：未观察到投诉式或流失风险反馈，社区反馈集中于"想用但被具体工程问题卡住"，属于健康的项目-用户关系形态。

---

## 八、待处理积压

| 事项 | 状态 | 建议关注点 |
|---|---|---|
| **13 个 open PR，今日合并 0** | 评审积压 | [#563](https://redirect.github.com/vercel-labs/json-render/pull/563)-[#566](https://redirect.github.com/vercel-labs/json-render/pull/566) 已 open 3 天，是协议重构关键路径；MCP 四部曲存在依赖链（#577 builds on #576），**需规划评审顺序** |
| **[Issue #562](https://redirect.github.com/vercel-labs/json-render/issues/562)（安全类，open 3 天）** | 修复 PR [#581](https://redirect.github.com/vercel-labs/json-render/pull/581) 已就绪 | 安全类问题建议加速评审合并，避免泄露窗口延长 |
| **[Issue #580](https://redirect.github.com/vercel-labs/json-render/issues/580)** | 今日新开，暂无维护者回应 | 真实采用阻碍，建议尽快确认实现方案 |
| **上游议题 [#369](https://redirect.github.com/vercel-labs/json-render/issues/369)** | 长期跟踪 | #580 为其 follow-up，react/server 的 Server Components 集成已延续多轮，建议整体规划而非零散响应 |

---

## 健康度小结

| 维度 | 评分 | 说明 |
|---|---|---|
| 提交活跃度 | ★★★★★ | 单日 9 个新 PR，4 大主题并行 |
| 外部参与 | ★★★☆☆ | 2 位外部 issue 报告者 + 1 位外部 PR 作者，质量高但规模有限 |
| 评审吞吐 | ★★☆☆☆ | 今日 0 合并，13 PR 在途，关键路径已等待 3 天 |
| 风险点 | — | ① 单一贡献者集中（lahfir 占 12/13 PR）；② 多个破坏性变更叠加待发布，迁移文档压力集中；③ 安全修复（#562/#581）未闭环 |

**给维护者的核心建议**：优先评审合并 #581（安全）与 #575-#578（存在依赖链、影响真实用户），随后处理协议重构系列 #563-#566 的整体落地节奏，并对 #580 给出明确路线回应。

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目动态日报
**日期：2026-12-13 · 数据来源：github.com/CopilotKit/CopilotKit**

| 指标 | 数值 |
|---|---|
| 新开/活跃 Issues | 5（全部 OPEN，0 关闭） |
| PR 更新 | 19（13 待合并，6 已合并/关闭） |
| 版本发布 | 1（v1.92.1，patch） |

---

## 1. 今日速览

CopilotKit 今日发布 **v1.92.1**（patch 版本，含安全修复，官方建议升级），整体处于"高频维护 + 社区协同"的健康状态。过去 24 小时 PR 活动达 19 条，其中 6 条完成合并/关闭，产出节奏稳定，runtime 稳定性（Intelligence 容错、AG-UI usage 计量、流式可靠性）是最集中的修复主线。社区响应速度突出：Issue #8791 当日报告、当日即获得修复 PR #8793 接续，#8782 报告者本人亦提交修复 PR #8761。文档侧 7-PR 大规模重构持续推进近一个月，Showcase 质量验证体系成为新的工程投入点。Issue 关闭数为 0 属正常现象——今日活跃 Issue 均为 12-12/12-13 新报，尚在处理周期内。

---

## 2. 版本发布

### v1.92.1（Release PR：[#8790](https://redirect.github.com/CopilotKit/CopilotKit/pull/8790)）
由 `release / create-pr` 自动化工作流生成，附带 AI 增强发布说明，发布管线成熟。

- **Runtime**：流式可靠性与 run 处理改进（与今日合并的 [#8789](https://redirect.github.com/CopilotKit/CopilotKit/pull/8789)、[#8792](https://redirect.github.com/CopilotKit/CopilotKit/pull/8792) 内容对应）
- **A2UI / Inspector**：无障碍与生产化打磨
- **React**：多处聊天输入与消息队列修复（对应 [#8768](https://redirect.github.com/CopilotKit/CopilotKit/pull/8768) 等）
- **安全修复**：官方明确建议升级

**破坏性变更**：无（Bump: patch）。迁移成本低；鉴于包含安全修复，建议 1.92.x 用户尽快跟进。

---

## 3. 项目进展

今日完成（合并/关闭）6 个 PR：

| PR | 类型 | 内容 | 意义 |
|---|---|---|---|
| [#8789](https://redirect.github.com/CopilotKit/CopilotKit/pull/8789) | fix(runtime) | Intelligence 停止确认事件 60s 后，runner 丢弃**包括 RUN_FINISHED/RUN_ERROR 在内的全部 pending 事件**并离场，网关故障时前端永远收不到 run 终结信号 → 现保留终结事件 | 流式可靠性核心修复 |
| [#8792](https://redirect.github.com/CopilotKit/CopilotKit/pull/8792) | fix(runtime) | prompt-cache **写入**计入 AG-UI run usage（原先只传 cache 读），RUN_ERROR 时也上报 usage | Token 计量完整准确 |
| [#8781](https://redirect.github.com/CopilotKit/CopilotKit/pull/8781) | feat(runtime) | 新配置 `connectReplayRunLimit`，无 cursor 连接时限制历史回放量（runtime → core 协同下发） | runtime 治理能力扩展 |
| [#8768](https://redirect.github.com/CopilotKit/CopilotKit/pull/8768) | fix(react-core) | 文件拖拽经聊天子元素时 `dragleave` 冒泡致 overlay 误隐藏 → 修复 | React 聊天输入体验修复 |
| [#8783](https://redirect.github.com/CopilotKit/CopilotKit/pull/8783) | chore(showcase) | AIMock wrapper 固定 1.57.4（replay 修复：可回放 reasoning 签名/加密内容） | Showcase 基础设施 |
| [#8790](https://redirect.github.com/CopilotKit/CopilotKit/pull/8790) | release | v1.92.1 发布 | — |

**整体评估**：单日 PR 完成率 6/19（≈32%），以 runtime 健壮性为主线的问题驱动型快速迭代；Showcase 验证基础设施同步推进，项目前进节奏良好。

---

## 4. 社区热点

- **[#8791](https://redirect.github.com/CopilotKit/CopilotKit/issues/8791)（Svelte 聊天文本居中）**——当日报告、当日接修复 PR [#8793](https://redirect.github.com/CopilotKit/CopilotKit/pull/8793)，诉求核心是**跨框架行为一致性**：React 侧 #8444 在 2.0.0 已修，Svelte 侧未同步。
- **contextablemark 的 Showcase 三连**（[#8786](https://redirect.github.com/CopilotKit/CopilotKit/issues/8786) / [#8787](https://redirect.github.com/CopilotKit/CopilotKit/issues/8787) / [#8788](https://redirect.github.com/CopilotKit/CopilotKit/issues/8788)，配套 PR [#8784](https://redirect.github.com/CopilotKit/CopilotKit/pull/8784)）——本窗口最成体系的工作流：区分"集成挂了"与"功能坏了"、防止诊断 run 未实际验证 demo 却判绿、通过访客可见的主题按钮验证 `frontend-tools`。反映项目对 demo/CI 结果可信度的工程化投入。
- **[#8782](https://redirect.github.com/CopilotKit/CopilotKit/issues/8782) + PR [#8761](https://redirect.github.com/CopilotKit/CopilotKit/pull/8761)**——LeonEvo1103 报 bug 并自提修复，涉及异步审计/遥测钩子下的 `stopAgent()` 语义。
- 注：本窗口所有 Issue 评论数均为 1，属正常单点响应节奏，无多轮高热讨论。

---

## 5. Bug 与稳定性

按严重程度排列：

| 严重度 | 问题 | 状态 |
|---|---|---|
| 中高 | [#8782](https://redirect.github.com/CopilotKit/CopilotKit/issues/8782)：`stopAgent()` 后 RunHandler 仍调用前端工具处理器（`onToolExecutionStart` 订阅者 pending 期间），abort 语义破坏，副作用型工具存在误执行风险 | ✅ 已有 fix PR [#8761](https://redirect.github.com/CopilotKit/CopilotKit/pull/8761)（OPEN） |
| 中 | core 竞态：`@ag-ui/client` 在 `await onInitialize(...)` 窗口期间 `isRunning` 状态导致 per-agent run 序列化竞争 | ✅ 当日 fix PR [#8794](https://redirect.github.com/CopilotKit/CopilotKit/pull/8794)（OPEN） |
| 中低 | [#7638](https://redirect.github.com/CopilotKit/CopilotKit/issues/7638)：MemoryStore `ttlMs: 0` 被判为永不过期，条目无限保留 | ✅ 已有 fix PR [#8779](https://redirect.github.com/CopilotKit/CopilotKit/pull/8779)（OPEN，含测试） |
| 低 | [#8791](https://redirect.github.com/CopilotKit/CopilotKit/issues/8791)：Svelte 聊天继承宿主 `text-align` 导致消息居中（纯视觉） | ✅ 当日 fix PR [#8793](https://redirect.github.com/CopilotKit/CopilotKit/pull/8793) |
| 低 | `listThreads` 非法 `limit` 参数应返回 400 | fix PR [#8785](https://redirect.github.com/CopilotKit/CopilotKit/pull/8785)（OPEN） |

**亮点**：今日全部新报 Bug 均已有对应修复 PR，其中两个为当日闭环响应。

---

## 6. 功能请求与路线图信号

- **Showcase 证据链验证体系**（#8786/#8787/#8788 + PR #8784/#8783）：内部质量基础设施，推进速度快，大概率短期内落地。
- **`connectReplayRunLimit`（#8781 已合并）**：runtime 配置面持续扩展的信号，预计更多运维型配置项将陆续出现。
- **文档大重构**（7-PR stack，底部 [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) → 顶部预览 [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483)，含 [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) 各框架 quickstart、[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) Python 安全默认值、[#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) Vue 示例）：**下一次较大可见变更的候选**，搜索排名修复已解决"搜 mastra 返回 Intelligence 页"类错位。
- **abort 语义修复（#8761）**：合并后预计纳入下个 patch 版本。
- **TanStack 加密推理保留（[#7672](https://redirect.github.com/CopilotKit/CopilotKit/pull/7672)）**：OpenDots #58 的 SDK 前置，跨仓库长线推进。

---

## 7. 用户反馈摘要

- **Svelte 用户（abhiramshaji-cyber，#8791）**：Vite starter（`#root { text-align: center }`）下消息全部居中；用户知晓并认可 React 侧 #8444 的修复——**痛点是框架间修复不同步**，期望同等处理。
- **企业/合规场景用户（LeonEvo1103，#8782）**：使用命名/通配符前端工具 + 异步审计/遥测钩子，对 **abort 后零副作用执行**有强需求，且愿意深度参与（自提 PR），属于高价值贡献型用户。
- **Python 新手用户（#8309 背景信号）**：quickstart 缺 `azure-identity` 依赖、授权配置（`single_user`、fail-closed `authorization_scope_resolver`）不完备——反映**上手环境缺口与安全默认值诉求**。
- **Showcase 维护诉求（contextablemark）**：对"假绿"（诊断通过但未实际验证公共 demo）零容忍，强调可观测性与逐功能证据。

---

## 8. 待处理积压

| 项目 | 开启时间 | 积压时长 | 说明 |
|---|---|---|---|
| [PR #7672](https://redirect.github.com/CopilotKit/CopilotKit/pull/7672) | 2026-10-06 | ~10 周 | TanStack 加密推理跨工具轮次保留（OpenDots 前置），**最需 review** |
| [PR #8075](https://redirect.github.com/CopilotKit/CopilotKit/pull/8075) | 2026-10-29 | ~6.5 周 | 优先 canonical 工具结果而非 `Forwarded to client` 占位符，修复 [#8034](https://redirect.github.com/CopilotKit/CopilotKit/issues/8034) |
| [PR #8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) | 2026-11-10 | ~4.7 周 | Python quickstart 安全配置完善 |
| [PR #8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) / [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) / [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) / [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) | 11-17 ~ 11-19 | ~4 周 | 7-PR 文档栈需按序合并，#8483 明确标注"预览、勿合并" |
| [PR #8761](https://redirect.github.com/CopilotKit/CopilotKit/pull/8761) | 2026-12-10 | 3 天 | 已有对应 Issue #8782 确认，建议优先 review |

---

**健康度小结**：v1.92.1 含安全修复的快速跟进、全部新报 Bug 均有修复 PR 接手、自动发布管线运转顺畅——CopilotKit 处于**维护质量高于平均水平**的状态。建议维护者优先处理 #8761 与 #8075 两条积压修复 PR，并保持 Svelte/Vue 等非 React 框架与核心修复的同步节奏（#8791 类问题已出现两次）。

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*