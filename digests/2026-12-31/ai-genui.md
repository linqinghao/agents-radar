# 生成式 UI 生态日报 2026-12-31

> Issues: 13 | PRs: 43 | 覆盖项目: 4 个 | 生成时间: 2026-12-31 05:33 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告

**数据窗口**：2026-12-31（各项目过去 24 小时动态）｜正值跨年假期，对产出类指标需计入假日效应

---

## 一、生态全景

生成式 UI 生态在 2026 年末已形成清晰的分层格局：**a2ui** 主攻协议规范（v1.0 收敛期）、**OpenUI** 深耕语言核心层、**CopilotKit** 走全栈应用框架路线、**json-render** 处于静默期。各项目社区关注点已集体从“能否渲染”转向“**边界条件下是否正确**”——流式截断、码点切分、跨语言行为漂移、静默失败成为 Bug 报告的主流，这是技术走向生产化的典型标志。AI agent 已成为文档与 Schema 的一等消费者（a2ui.org 日均约 700 次机器请求因 404 受阻），文档机器可读性开始具备生产依赖属性。协议互联信号初现：CopilotKit 文档栈收录 A2UI 后端注入内容、a2ui 社区持续诉求 a2a-sdk 1.x 兼容——生成式 UI 正被嵌入 MCP/A2A/A2UI 构成的更大 agent 协议栈。整体判断：**贡献流入充足，瓶颈开始从“功能开发”转向“review 与治理带宽”**。

---

## 二、各项目活跃度对比

| 项目 | Issue 动态（24h） | PR 动态（24h） | Release | 当日产出 | 活跃贡献者 | 活跃度 |
|---|---|---|---|---|---|---|
| **CopilotKit** | 2 条（新开/活跃 2，关闭 0） | 29 条（新开 4，待合并 25，关闭 4） | 0 | 3–4 项运行时修复合并落地 | ~10 位 | 中高 |
| **a2ui** | 7 条（新开 2，关闭 0） | 11 条（新开 4，待合并 8，关闭 3*） | 0 | 0 合并（8 个 PR 全部在途） | 12+ 位 | 中高 |
| **OpenUI** | 4 条（新开 3，活跃 1） | 3 条（待合并 3，新开 0） | 0 | 0 合并、0 关闭 | 2 位报告者 + 维护侧 | 中低 |
| **json-render** | 0 | 0 | 0 | 0 | — | 静默 |

> \* a2ui 关闭的 3 条 PR 为清理搁置 4 个月的 a2a-sdk 兼容系列，**非合并落地**，其诉求（依赖放宽至 a2a-sdk 1.x）关闭后悬空。
>
> 备注：四项目当日均无发版，符合跨年假期节奏；但 OpenUI 单日流入 3 条结构化 Bug、CopilotKit 在“最后一个工作日”仍完成 3+ 项合并，说明各项目均有真实生产依赖支撑。以 issue 累计编号为规模代理：CopilotKit（#9000+）> a2ui（#5000+）> OpenUI（#2100+）。

---

## 三、共同关注的功能方向

| 方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **① 流式渲染正确性** | OpenUI、CopilotKit、（a2ui 部分相关） | OpenUI：#2126 流式帧在对象 key 内截断导致解析污染、#2059 React 19 流式→定稿切换触发重复 key；CopilotKit：#8960/#9013/#9014 集中修复 Slack 流式路径 UTF-16 代理对截断（emoji 乱码、长回复硬切）；a2ui：#4670 要求将异步 pending 态/fallback 能力暴露给上层渲染器 |
| **② 跨语言/跨运行时行为一致性** | a2ui、CopilotKit | a2ui：#3998 指出 TS 的 Schema→Zod 转换与 Python/Dart 行为漂移（#4731 修复已待 review 19 天）；CopilotKit：jpr5 系列（#9008–#9011）统一 Python/Ruby/.NET/Go 四运行时的 MCP 工具调用语义，3 条当日闭环 |
| **③ 文档与 Schema 的机器可读性** | a2ui、CopilotKit | a2ui：#5046/#5047 修复 catalog.json 404（日均约 700 次 agent/校验器请求）、llms-full.txt 失效链接；CopilotKit：8-PR 文档栈重构（搜索排名、SEO、Ask AI、全框架 quickstart） |
| **④ 静默失败治理与诊断质量** | OpenUI、a2ui、CopilotKit | OpenUI：#2124 @​Each 变量遮蔽静默输出空列表（无报错且 unresolved 为空）；a2ui：#4626 编译器报错指向无关位置；CopilotKit：#8896 工具调用无结果→线程报废、#8686 占位密钥致两个月日均 11 万次无效重连 |
| **⑤ 渠道分发保真与安全加固** | OpenUI、CopilotKit | OpenUI：#2117 Telegram 下划线误判（对齐 CommonMark）、#2073 OAuth 回调三重加固；CopilotKit：Slack 渠道消息完整性（中文、长 URL 场景） |

---

## 四、差异化定位分析

| 维度 | a2ui | OpenUI | CopilotKit | json-render |
|---|---|---|---|---|
| **项目定位** | Agent UI 协议/规范 | 生成式 UI 语言层 | 全栈 Agent 应用框架 | JSON→UI 渲染原语（Vercel Labs） |
| **功能侧重** | v1.0 规范纯净性、catalog 生态去特权化、多渲染器（web/SwiftUI/Dart） | lang-core 解析器语义、`spec/language.md` 契约、多渠道分发 | 多运行时矩阵、MCP 集成、托管 Intelligence 网关、starters/集成生态 | —（数据不足） |
| **技术路线** | Schema 驱动 + catalog 扩展 + 三语言 SDK（TS/Python/Dart） | DSL + 编译器 + react-ui + Telegram/CLI | 运行时框架（Python/Ruby/.NET/Go/JS）+ Slack 渠道 + 托管服务 | — |
| **目标用户** | SDK/渲染器开发者、agent 框架集成方 | 将生成式 UI 作为语言嵌入的前端开发者 | 构建生产级 copilot 的应用开发者 | 轻量场景开发者 |
| **当前阶段** | v1.0 规范收敛（含破坏性变更 #5011） | 语言语义规范化 + 稳定性打磨 | 规模化 + 文档/生态建设期 | 静默（稳定或停滞待判） |

**关键洞察——分层而非同质竞争**：a2ui 的核心资产是“规范”（不惜以破坏性变更换取 v1.0 纯净性），OpenUI 的核心资产是“语言契约”，CopilotKit 的核心资产是“运行时与应用生态”。而 CopilotKit 文档栈中出现 *A2UI 后端注入文档*，说明**应用框架层与 UI 协议层已开始组合**——选型时四者更多是互补关系而非替代关系。json-render 的持续静默本身是一个信号：轻量渲染原语路线可能正让位于更完整的框架/协议方案。

---

## 五、社区热度与成熟度

**热度排序**：CopilotKit > a2ui > OpenUI >> json-render

- **CopilotKit（规模最大、节奏最快）**：24h 31 项更新、约 10 位贡献者，外部贡献者主动修复 bug 并公开称赞中间件可维护性（#8949）。快速迭代特征明显——MCP 语义类高风险 bug 数日内完成四运行时统一修复，#9011 当日闭环。**风险信号**：review 吞吐承压，文档栈 8 条 PR 积压 38–51 天、高严重度 #8686 挂起 24 天，典型的“规模先行、流程承压”。
- **a2ui（社区质量最高的快速迭代期）**：12+ 位独立贡献者、外部贡献主导，Bug 报告→修复 PR 当日闭环（#5042/#5043 → #5044/#5045），用户自述 *"I've been using A2UI a lot, it's lovely"*。**风险信号**：流程债——7/7 Issue 未 triage（最长 55 天），v1.0 破坏性变更的合并窗口管理将考验治理能力。
- **OpenUI（小而深、稳定打磨期）**：热度最低但深度突出——单日 3 条含最小复现与 spec 引用的结构化 Bug 来自同一重度用户，假期输入不辍印证真实使用。账龄仅 9 天，健康但需关注节后修复排期。
- **json-render**：连续静默，无法区分稳定与停滞，建议列入观察名单。

---

## 六、值得关注的趋势信号

1. **AI agent 已成为文档的一等消费者**——a2ui.org 日均约 700 次 catalog.json 请求来自 agent 与校验器，404 即生产故障；llms-full.txt、.md 版本、稳定 schema URI 正在基础设施化。*参考价值：项目方应把文档当版本化 API 维护；开发者选型时可将“机器可读文档质量”作为生态成熟度指标。*

2. **流式边界正确性成为核心竞争力**——三个项目同时暴露流式/截断类问题（UTF-16 代理对、帧截断在对象 key 内、流式→定稿切换重复 key），CopilotKit 一日三 PR 集中修同一问题域。*参考价值：做生成式 UI 应建立流式边界测试集：半截 JSON、跨码点切分、切换幂等。*

3. **跨语言一致性从加分项变为基线**——a2ui 用户把“三语言行为一致”当默认承诺（#3998），CopilotKit 重仓四运行时语义对齐。*参考价值：多 SDK 项目必须配备 parity 测试矩阵，否则用户信任成本极高。*

4. **协议分层与互联加速**——MCP（CopilotKit 运行时）、A2A（a2ui 的 a2a-sdk 依赖）、A2UI（CopilotKit 文档收录）三层开始咬合；a2ui 关闭 a2a-sdk 1.x 兼容 PR 后依赖仍 pin 在 0.3.x，暴露上游协议版本化风险。*参考价值：优先选择 interop 叙事清晰、依赖版本管理透明的组件。*

5. **静默失败是 agent 系统的头号运维风险**——占位密钥两个月产生日均 11 万次无效握手且无告警、渲染空列表无任何 unresolved 信号、报错指向无关位置。*参考价值：agent 链路必须内置 fail-fast 与显式降级，观测性预算不可压缩。*

6. **模型快速换代正在侵蚀示例资产**——CopilotKit 16 个 starter 引用已退役模型，新用户照抄即失败，直接消耗项目信任。这是 AI 原生项目独有的维护负担。*参考价值：starter 避免硬编码具体模型版本，建立退役巡检机制。*

---

**结语**：本期数据共同指向一个拐点——生成式 UI 的竞争已从“功能覆盖”转向“边界正确性 + 机器可读性 + 多语言一致性”三项生产化硬指标；对开发者而言，a2ui 值得关注其 v1.0 破坏性变更窗口，CopilotKit 值得关注其运行时修复系列的下一版本打包，而维护者侧的共同瓶颈（review 带宽）将是 2027 年各项目分化健康度的关键变量。

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报 · 2026-12-31

---

## 1. 今日速览

过去 24 小时 a2ui 仓库共产生 **18 条动态**（7 条 Issue 活跃、11 条 PR 更新），其中新开 2 个 Issue、新开 4 个 PR，**无新版本发布、无 Issue 关闭**。活跃度处于中高水平，且贡献者来源多元（本期涉及 12 位以上独立作者），外部社区贡献占主导。最大亮点是响应速度：两个新报告的 SwiftUI Bug（[#5042](https://redirect.github.com/a2ui-project/a2ui/issues/5042)、[#5043](https://redirect.github.com/a2ui-project/a2ui/issues/5043)）**当日即获得对应修复 PR**。隐忧在于流程性债务——本期全部 7 个 Issue 仍带 `needs-triage` 标签，且三个搁置 4 个多月的 Python a2a-sdk 兼容 PR（[#2337](https://redirect.github.com/a2ui-project/a2ui/pull/2337) 系列）今日被统一关闭。主题上，**formatString / v1.0 catalog 去特权化**（[#4046](https://redirect.github.com/a2ui-project/a2ui/issues/4046) + [#5011](https://redirect.github.com/a2ui-project/a2ui/pull/5011) + [#4946](https://redirect.github.com/a2ui-project/a2ui/pull/4946)）是当前最强主线。

---

## 2. 项目进展

**今日无 PR 合并落地。** 3 条关闭项均为 WillBeebe 的 Python a2a-sdk 0.3/1.x 双兼容堆叠系列（[#2337](https://redirect.github.com/a2ui-project/a2ui/pull/2337) → [#2363](https://redirect.github.com/a2ui-project/a2ui/pull/2363) → [#2364](https://redirect.github.com/a2ui-project/a2ui/pull/2364)），创建于 2026 年 8 月，关闭前状态为 `waiting-for-author-response`，数据中未见合并记录。该系列曾提议将 `a2ui-agent-sdk` 依赖从 `a2a-sdk>=0.3.0,<0.4.0` 放宽至 `<2` 并在 CI 中跑 1.x 测试——**关闭后此诉求尚无替代方案落地，Python SDK 用户仍被锁定在 a2a-sdk 0.3.x**。

其余 8 个待合并 PR 全部处于活跃推进状态，覆盖五条主线：

| 主线 | PR | 进展 |
|---|---|---|
| v1.0 catalog 去特权化 | [#5011](https://redirect.github.com/a2ui-project/a2ui/pull/5011) | 实现 #4046 讨论中被偏好的 catalog-mark 方案，在 RendererState 校验模板参数；**标题含 `!`（破坏性变更）** |
| 同上（Dart 侧） | [#4946](https://redirect.github.com/a2ui-project/a2ui/pull/4946) | 将 `coerceToString` 通过公共 facade 导出，Closes #4230，已标记 needs review |
| Schema 一致性 | [#4731](https://redirect.github.com/a2ui-project/a2ui/pull/4731) | 补齐 web_core 对 arguments 级 `oneOf/anyOf/not` 的校验（#3998 第 3–5 行场景），提交 19 天待 review |
| SwiftUI 渲染质量 | [#5044](https://redirect.github.com/a2ui-project/a2ui/pull/5044) / [#5045](https://redirect.github.com/a2ui-project/a2ui/pull/5045) | 分别修复今日新报的两个 Bug |
| Catalog 生态 | [#5010](https://redirect.github.com/a2ui-project/a2ui/pull/5010) | 新增可选 Charts catalog（v1.0 + v0.9，typed LineChart/PieChart），不改动 basic catalog |
| 文档基础设施 | [#5046](https://redirect.github.com/a2ui-project/a2ui/pull/5046) / [#5047](https://redirect.github.com/a2ui-project/a2ui/pull/5047) | 修复 schema URI 404、llms-full.txt 链接；PR 预览改由 GitHub Pages 项目站承接（a2ui.org 迁移 Firebase 后预览全 404） |

**净评估**：主线方向清晰、修复响应迅速，但今日工作全部停留在“在途”状态——设计收敛与修复到位，等待 review 与合并，项目实际前进了“半步”。

---

## 3. 社区热点

1. **[#4046](https://redirect.github.com/a2ui-project/a2ui/issues/4046)（6 评论，本期最热）**：v1.0 中 `formatString` 已从特权协议降级为 catalog function，请求泛化 catalog 作用域与 AST 解析以支持自定义 catalog 函数。讨论已收敛出 catalog-mark 方案，并由 [#5011](https://redirect.github.com/a2ui-project/a2ui/pull/5011) 实现落地。核心诉求：**v1.0 规范的纯净性与可扩展的 catalog 生态**。
2. **[#3998](https://redirect.github.com/a2ui-project/a2ui/issues/3998)（4 评论）**：web_core 的 JSON Schema→Zod 转换丢弃/误处理部分关键字，导致 TypeScript 校验行为与 Python、Dart 不一致。诉求：**多语言 SDK 行为一致性**——这是 A2UI 跨语言定位的根基性承诺。
3. **[#4626](https://redirect.github.com/a2ui-project/a2ui/issues/4626)（3 评论）**：Express 编译器在 checks 列表缺少 `?` 时，报错指向 `weight`、参数数量或 `@checks.0` 而非真正原因。诉求：**编译器诊断质量与开发者体验**。
4. **[#5046](https://redirect.github.com/a2ui-project/a2ui/pull/5046)（PR，数据支撑的热点）**：基于 a2ui.org 真实请求日志修复 AI agents 的 top 404——v0.9 `catalog.json` 日均约 700 次请求返回 404。反映 **AI agent 已成为 a2ui.org 文档的一等消费者**。

---

## 4. Bug 与稳定性（按严重程度排列）

| 严重度 | Issue | 问题 | Fix 状态 |
|---|---|---|---|
| ① | [#3998](https://redirect.github.com/a2ui-project/a2ui/issues/3998)（P2, bug, TS） | JSON Schema→Zod 转换丢关键字，TS 与 Python/Dart 校验行为不一致，正确性问题 | **部分在途**：[#4731](https://redirect.github.com/a2ui-project/a2ui/pull/4731) 待 review；issue 摘要提及 #4057 覆盖其余场景，本期无动态 |
| ② | [#5043](https://redirect.github.com/a2ui-project/a2ui/issues/5043)（bug, SwiftUI） | 无 weight 的 Row/Column 中 `spaceAround` 与 `spaceEvenly` 布局完全相同 | **当日已有 fix PR** [#5045](https://redirect.github.com/a2ui-project/a2ui/pull/5045) |
| ③ | [#5042](https://redirect.github.com/a2ui-project/a2ui/issues/5042)（bug, SwiftUI） | Slider 对宽度 <0.001 的范围抬高上界（0.0005→0.001），实际 10 档而非声明的 5 档 | **当日已有 fix PR** [#5044](https://redirect.github.com/a2ui-project/a2ui/pull/5044) |

**稳定性总评**：今日无崩溃、回归或安全类报告；两个新 Bug 均为 SwiftUI 渲染器细节问题，且报告→修复闭环小于 1 天，稳定性信号良好。

---

## 5. 功能请求与路线图信号

**最强信号：[#4595](https://redirect.github.com/a2ui-project/a2ui/issues/4595)（P1，本期唯一 P1）**——TS 与 Python agent SDK 的宏支持。该 Issue 直接引用设计文档、[typesafe_builder_api blueprint](https://github.com/a2ui-project/a2ui/blob/main/blueprints/features/typesafe_builder_api.blueprint.md) 与已发布的 macros 指南，官方规划痕迹明显，但本期未见实现 PR，属中期路线。

**高概率进入下一版本：**
- **#4046 落地组**：[#5011](https://redirect.github.com/a2ui-project/a2ui/pull/5011)（catalog mark 方案已收敛）+ [#4946](https://redirect.github.com/a2ui-project/a2ui/pull/4946)（Dart 导出），实现就绪、等待 review；注意 **#5011 为破坏性变更**，发布时需附迁移说明。
- [#4731](https://redirect.github.com/a2ui-project/a2ui/pull/4731)、[#5044](https://redirect.github.com/a2ui-project/a2ui/pull/5044)、[#5045](https://redirect.github.com/a2ui-project/a2ui/pull/5045)：小步修复，评审通过即可进。

**观察项：**
- [#5010](https://redirect.github.com/a2ui-project/a2ui/pull/5010) Charts catalog：让 agent 绑定结构化数据直接产出图表、免手写 Vega-Lite，涉及新 catalog 设计评审（v1.0 + v0.9 双版本）。
- [#4670](https://redirect.github.com/a2ui-project/a2ui/issues/4670)（自 #4500 拆分）：web_core 异步 pending 态与 Lit 容器内 fallback——renderer 生态的关键能力缺口，仍处 needs-triage。
- [#4626](https://redirect.github.com/a2ui-project/a2ui/issues/4626)：Express 诊断改进，DX 方向的持续信号。

---

## 6. 用户反馈摘要

- **正面 / 高粘性**：WillBeebe 在 [#2337](https://redirect.github.com/a2ui-project/a2ui/pull/2337) 自述 *"I've been using A2UI a lot, it's lovely"*，并主动贡献了完整的 a2a-sdk 1.x 兼容 PR 链——尽管今日被关闭，用户投入度本身是健康度的正面信号。
- **机器消费者痛点**：[#5046](https://redirect.github.com/a2ui-project/a2ui/pull/5046) 的站点日志显示，AI coding agents 与 schema 校验器**每日约 700 次**请求 v0.9 catalog.json 均得 404，llms-full.txt 内链失效、页面缺 .md 版本——对一个面向 agent UI 的项目而言，**文档的机器可读性已是真实生产依赖**。
- **跨语言一致性预期**：[#3998](https://redirect.github.com/a2ui-project/a2ui/issues/3998) 用户发现 TS 与 Python/Dart 行为漂移，“三语言行为一致”是用户的基础信任点。
- **Renderer 开发者能力受限**：[#4670](https://redirect.github.com/a2ui-project/a2ui/issues/4670) 指出 async 值的 pending 态与 fallback 信息“留在 web_core 内部”，上层渲染器无法自行实现——API 封装层次与可组合性之间存在张力。
- **调试体验**：[#4626](https://redirect.github.com/a2ui-project/a2ui/issues/4626) 用户遇到报错指向无关位置，需要自行反推缺少 `?` 的真正原因。
- **边界场景质量**：[#5042](https://redirect.github.com/a2ui-project/a2ui/issues/5042)（<0.001 的 Slider 范围）与 [#5043](https://redirect.github.com/a2ui-project/a2ui/issues/5043)（spaceAround 无效）说明 SwiftUI 渲染器的细节打磨仍有空间。

---

## 7. 待处理积压

- **Triage 债务（最优先）**：本期 7/7 Issue 均带 `needs-triage`。最久的 [#3998](https://redirect.github.com/a2ui-project/a2ui/issues/3998)（P2）已 **55 天**、[#4046](https://redirect.github.com/a2ui-project/a2ui/issues/4046)（P2）已 **53 天**未完成正式分级；[#4626](https://redirect.github.com/a2ui-project/a2ui/issues/4626)（25 天）、[#4670](https://redirect.github.com/a2ui-project/a2ui/issues/4670)（22 天）停留在 assigned-for-triage。
- **Review 积压**：[#4731](https://redirect.github.com/a2ui-project/a2ui/pull/4731) 提交 19 天仍 needs review（阻塞 #3998 修复）；[#4946](https://redirect.github.com/a2ui-project/a2ui/pull/4946)（阻塞 #4230 关闭）；[#5011](https://redirect.github.com/a2ui-project/a2ui/pull/5011)、[#5010](https://redirect.github.com/a2ui-project/a2ui/pull/5010) 尚在 needs-triage。
- **悬空诉求**：a2a-sdk 1.x 兼容三连 PR（[#2337](https://redirect.github.com/a2ui-project/a2ui/pull/2337) / [#2363](https://redirect.github.com/a2ui-project/a2ui/pull/2363) / [#2364](https://redirect.github.com/a2ui-project/a2ui/pull/2364)）今日关闭后，`a2ui-agent-sdk` 依赖仍 pin 在 0.3.x，**建议维护者明确后续路径**（重新立项或官方接手）。
- **P1 无排期信号**：[#4595](https://redirect.github.com/a2ui-project/a2ui/issues/4595)（macros）优先级最高，本期未见实现 PR 或里程碑信息，建议公开排期。

---

*数据来源：a2ui GitHub 仓库（github.com/a2ui-project/a2ui）过去 24 小时（截至 2026-12-30）的 Issues / PRs / Releases 动态。链接以 issue/PR 编号直连 GitHub。*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目动态日报

**仓库：** [thesysdev/openui](https://github.com/thesysdev/openui) | **日期：** 2026-12-31

---

## 1. 今日速览

过去 24 小时 OpenUI 呈现“输入活跃、输出暂停”的假日形态：新增/活跃 Issue 4 条、待合并 PR 更新 3 条，但合并与关闭均为 0，且本日无新版本发布。三条新报 Bug 全部集中在 lang-core 包（解析器边界容错、@​Each 变量遮蔽、查询链竞态），且来自同一报告者，显示语言核心层正被深度压测。待合并队列中的 [#2102](https://redirect.github.com/thesysdev/openui/pull/2102) 与 [#2117](https://redirect.github.com/thesysdev/openui/pull/2117) 今日仍有更新，修复工作在假期中并未停滞。整体活跃度评级：**中低**——跨年假期维护侧合并/发布暂停属正常波动，社区 Bug 报告流入稳定，短期风险点集中在 lang-core 缺陷批次尚未排期、无对应 fix PR。

---

## 2. 项目进展

本日 **0 个 PR 合并、0 个 Issue 关闭、0 个版本发布**，输出侧前进量计为 0。但 3 个待合并修复 PR 均处于活跃状态，构成节后合并窗口的主要候选：

| PR | 组件 | 内容 | 创建 | 最后更新 |
|---|---|---|---|---|
| [#2102](https://redirect.github.com/thesysdev/openui/pull/2102) | lang-core | jsonToOpenUI 成员字段加引号 | 12-26 | **12-31（今日）** |
| [#2117](https://redirect.github.com/thesysdev/openui/pull/2117) | channels | Telegram richText 词内下划线处理 | 12-27 | **12-31（今日）** |
| [#2073](https://redirect.github.com/thesysdev/openui/pull/2073) | cli | OAuth loopback 回调安全加固 | 12-24 | 12-30 |

- **#2102**：修复 `jsonToOpenUI` 未给成员字段加引号的问题——`$user."first-name"` 此前被错误解析为减法表达式 `$user.first - name`，`$user."$name"` 被读取为字段 `name`。修复统一了对象 key 与字段引用的引号规则，并以 `spec/language.md` §1.5 为行为基准，属于语言语义规范化推进。
- **#2117**：修复 Telegram `richText` 转换器将词内成对下划线误判为斜体的问题（`MAX_RETRIES and API_KEY` 被渲染为 `MAX` + 斜体 `RETRIES and API` + `KEY`），修复后对齐 CommonMark 行为。声明 Closes #2113。
- **#2073**：CLI OAuth 回调服务的三重安全加固——回调服务器绑定 `127.0.0.1`（原 `server.listen(0)` 遗漏 host 参数）、增加并校验随机 `state` 防 CSRF、对 `errorHtml()` 输出做 HTML 转义。

**小结：** 三条 PR 均为修复/加固类，无功能型变更。项目当前处于稳定性打磨阶段，前进主要体现在修复队列的成熟度上（3 条中 2 条今日仍有推进），而非功能扩张。

---

## 3. 社区热点

- **讨论最多的 Issue：** [#2059](https://redirect.github.com/thesysdev/openui/issues/2059)（评论 2 条）——`[react-ui] ListedSources renders duplicate React keys`。创建于 12-22，12-30 仍有更新，跨度 8 天仍是持续讨论焦点。诉求背景清晰：用户在 **React 19 开发模式 + 流式渲染切换**（`isStreaming={true}` → `false`）的核心场景下遇到重复 key，使用版本组合为 `@openuidev/react-ui@0.20.7` + `@openuidev/react-lang@1.4.0`，反映真实用户对“流式生成 → 定稿渲染”路径的正确性与 React 19 兼容性高度敏感。
- **次热点：** [#2126](https://redirect.github.com/thesysdev/openui/issues/2126)（评论 1 条）——lang-core 解析器吞括号问题，新报即有人跟进，解析器正确性受关注度高。
- **观察：** 假期窗口整体评论量偏低（最高 2 条），讨论集中于 Bug 确认与复现，无功能方向性辩论；PR 侧 #2102 / #2117 今日有更新，但数据未包含评论文本，无法确认是代码迭代还是 review 回复。

---

## 4. Bug 与稳定性

本日报告的 4 个 Bug 按严重程度排列如下（**均无对应 fix PR**）：

| 严重度 | Issue | 组件/类型 | 概要 | fix PR |
|---|---|---|---|---|
| 🔴 高 | [#2126](https://redirect.github.com/thesysdev/openui/issues/2126) | lang-core / 解析器正确性 | `)`、`]`、`}` 前缺操作数时，闭括号被当作未知 token 吞掉，list/object 保持打开状态并吞并后续内容；**流式渲染中帧截断在对象 key 内时同样出现**，直接影响流式体验 | 暂无 |
| 🔴 高 | [#2125](https://redirect.github.com/thesysdev/openui/issues/2125) | lang-core / 查询竞态 | 依赖另一个 query 的 query 在两者同时获得新参数时，会先用“新 state + 旧结果”的错误参数组合调用一次工具，再以正确参数调用第二次，首次调用的结果被错误使用（摘要截断） | 暂无 |
| 🟡 中 | [#2124](https://redirect.github.com/thesysdev/openui/issues/2124) | lang-core / 静默失败 | `@Each` 循环变量与持有列表的 statement 同名时，循环输出空列表——**无任何报错且 `meta.unresolved` 为空**，属最难排查的静默失败类 | 暂无 |
| 🟡 中 | [#2059](https://redirect.github.com/thesysdev/openui/issues/2059) | react-ui / React 兼容 | 重复或空 URL 导致 `ListedSources` 生成重复 React key，React 19 dev 模式下流式→非流式切换触发 | 暂无（已有 2 条评论，无关联 PR） |

**补充：** 数据窗口内无崩溃或回归类报告。窗口外的 #2113（Telegram 下划线渲染）已有对应修复 PR #2117 待合并，是本期唯一“有解”的已知 Bug。

---

## 5. 功能请求与路线图信号

- **显式功能请求：0 条。** 本期 4 个 Issue 全部为 Bug 报告，无新需求提案。
- **可推断的路线图信号：**
  1. **lang-core 成为修复焦点**：1 个待合并 PR + 3 个新报 Bug 均指向语言层（解析器容错、字段引用、@​Each 语义、查询依赖），下一版本大概率以 **lang-core 修复批次**为主体。
  2. **语言规范化持续推进**：#2102 明确以 `spec/language.md` §1.5 为基准统一字段与对象 key 的 token 规则，“文档即契约”的方向信号明确。
  3. **生态扩展面**：#2117（Telegram 渠道）与 #2073（CLI OAuth 安全）显示多渠道分发与 CLI 认证安全仍在持续投入。
  4. **下一版本候选内容**：若节后 review 通过，#2102、#2117、#2073 三条 PR 将构成下一个 patch 版本的主体。

---

## 6. 用户反馈摘要

> 注：本期数据未包含具体评论文本，以下基于 Issue 正文与复现信息提炼。

**真实用户痛点：**
- **流式渲染正确性**（#2059）：核心使用路径“流式生成 → 定稿渲染”的切换点出现重复 key，说明用户已将 react-ui 投入 React 19 生产级开发环境。
- **静默失败难排查**（#2124）：输出空列表、无报错、`unresolved` 为空——深度用户在复杂程序（嵌套循环）中遇到“渲染为空却无从下手”的调试困境。
- **流式中间帧容错不足**（#2126）：帧在对象 key 内截断即触发解析污染，直接损害流式演示体验。
- **数据正确性与性能双重受损**（#2125）：query 链 + 状态更新组合下，工具被以混合参数冗余调用，既可能返回错误数据又浪费调用。

**积极信号：** 两位报告者（djanito、harelsaragoptibus）均提交了含最小复现、精确版本环境甚至 spec 引用的高质量报告，后者一日内连续提交 3 条结构化 Bug，表明存在深度使用的重度社区成员，对项目长期投入意愿强。

**风险信号：** #2059 账龄已达 9 天仍未关闭、无关联 fix PR。

---

## 7. 待处理积压

数据窗口有限（最长账龄 9 天），按当前数据排序的响应优先级：

| 项目 | 类型 | 账龄 | 状态 | 建议 |
|---|---|---|---|---|
| [#2059](https://redirect.github.com/thesysdev/openui/issues/2059) | Issue | 9 天 | 2 条评论后无结论、无 fix PR | **最需维护者状态更新**，明确是否排期 |
| [#2073](https://redirect.github.com/thesysdev/openui/pull/2073) | PR | 7 天 | 待审 | **安全类修复（OAuth 绑定/state 校验/XSS 转义），建议节后优先 review** |
| [#2102](https://redirect.github.com/thesysdev/openui/pull/2102) | PR | 5 天 | 待审，今日活跃 | 常规排期 |
| [#2117](https://redirect.github.com/thesysdev/openui/pull/2117) | PR | 4 天 | 待审，今日活跃 | 常规排期，有明确 closes #2113 |
| [#2124](https://redirect.github.com/thesysdev/openui/issues/2124) / [#2125](https://redirect.github.com/thesysdev/openui/issues/2125) / [#2126](https://redirect.github.com/thesysdev/openui/issues/2126) | Issues | 1 天 | 0 回应 | 尚不构成积压，但建议与 lang-core 修复批次统一立项 |

**健康度小结：** 本期输入/输出比为 7 条活动 vs 0 关闭/合并，最长未决账龄 9 天，尚在可控范围内。关键观察点是假期结束后 1–2 周内：三条待合并 PR 能否消化、lang-core 三个高/中严重度 Bug 是否获得排期，以及 #2059 是否得到官方回应——这将直接决定项目下一阶段的健康度走向。

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目动态日报

**📅 日期：2026-12-31** ｜ **数据窗口：过去 24 小时**
Issues 更新 2 条（新开/活跃 2，关闭 0）· PR 更新 29 条（待合并 25，合并/关闭 4）· 新版本发布 0 个

---

## 一、今日速览

2026 年最后一个工作日，CopilotKit 保持中高活跃度：过去 24 小时共 31 项更新，涉及约 10 位活跃贡献者，无新版本发布。今日新增 4 条 PR（[#9010](https://redirect.github.com/CopilotKit/CopilotKit/pull/9010)–[#9014](https://redirect.github.com/CopilotKit/CopilotKit/pull/9014)），呈现两条清晰主线：**外部贡献者集中修复 UTF-16 代理对截断类乱码问题**（3 条 PR 覆盖 Slack 渲染、Slack 流式与 harness 日志三条代码路径），以及**贡献者 jpr5 的跨运行时（Python/Ruby/.NET/Go）MCP 工具调用作用域修复系列完成阶段性闭环**（3 条当日窗口内关闭）。风险信号集中在 review 吞吐：文档大栈 8 条 PR 最长已积压 51 天，高严重度的 [#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686)（重连风暴）已 OPEN 24 天。整体健康度良好——贡献来源多元、bug 响应及时，瓶颈在 review 带宽。

## 二、版本发布

今日无新版本发布。

## 三、项目进展

当日 4 条 PR 合并/关闭，可见 3 条（第 4 条未包含在本次展示列表中），全部来自 jpr5 的运行时可靠性系列：

**① [#9011](https://redirect.github.com/CopilotKit/CopilotKit/pull/9011) fix(runtime): keep run events until Intelligence accepts them**（当日创建、当日关闭）
- 修复 Intelligence runner 事件丢失：此前等待中的 run 会被停止且其事件被丢弃；现在被拒批次会被保留并重发，直至 Intelligence 确认接受。托管 Intelligence 网关链路的端到端事件可靠性补齐，当日闭环，节奏高效。

**② [#9009](https://redirect.github.com/CopilotKit/CopilotKit/pull/9009) fix(runtime-ruby): track MCP tool calls per run**
- 一个 agent stream 可携带多个 run；此前 `RUN_ERROR` 会阻塞整个 stream 的 MCP Apps 工具调用（包括后续成功 run 的调用），现改为按 run 隔离计数。

**③ [#9008](https://redirect.github.com/CopilotKit/CopilotKit/pull/9008) fix(runtime): run only MCP tool calls issued in the current run（Python / Ruby / .NET / Go）**
- 系统性修复：MCP Apps 中间件此前会执行消息历史中所有打开的 UI 工具调用、且不检查 run 结束状态。本次将四个运行时统一为"仅执行当前 run 发起的调用"，消除工具调用重复执行的副作用风险（重复发消息、重复执行用户已完成的操作）。

**待合并的关联修复**：[#9010](https://redirect.github.com/CopilotKit/CopilotKit/pull/9010)（Go 运行时跳过输入中已回答的 MCP 调用）补齐系列最后一环。

**推进评估**：本系列标志多语言运行时矩阵在 MCP 工具调用语义上完成对齐，是 runtime 层一致性的实质进展。加上 #9011 的事件可靠性修复，一日内落地 3 项运行时改进；但整体 25 条待合并 PR、当日关闭 4 条（约 14%），review 吞吐仍是明显约束。

## 四、社区热点

今日评论数据稀疏（两条 Issue 各 1 条评论，PR 评论字段未返回），按内容热度与影响面排序：

**① Issue [#9004](https://redirect.github.com/CopilotKit/CopilotKit/issues/9004)：starters 推荐 retired 模型**（评论 1）
- 用户 chainwright 精确指出 `examples/integrations` 下 16 个 starter（如 Mastra）将 `anthropic:claude-sonnet-4-5` 作为 `COPILOTKIT_AGENT_MODEL` 示例值，而该模型已于 11 月 30 日停用，照抄进 `.env` 后发消息即失败。
- **背后诉求**：starter 是新用户与集成评估者的第一触点，示例默认值过期直接转化为 onboarding 流失。目前尚无关联 fix PR。

**② Issue [#9012](https://redirect.github.com/CopilotKit/CopilotKit/issues/9012)：CopilotPopup 拖拽支持**（今日新开，评论 1）
- 提交规范（已检索重复 issue），请求 Popup 组件支持拖拽移动；作者未认领实现，期待官方排期。

**③ PR [#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686)：自托管运行时的 403 重连风暴**（12-07 创建，今日仍在更新）
- 内容最重的社区反馈：某自托管运行时两个月来每天向 managed Intelligence 网关发起约 **112,000 次** WebSocket 握手，全部被 403 拒绝。根因是形状为 `ck_dummy_<8>_<6>` 的占位密钥未被识别为无效、被拒握手仍持续重试。既是用户侧资源浪费，也是托管网关的无效负载。

**④ PR [#8949](https://redirect.github.com/CopilotKit/CopilotKit/pull/8949)：恢复每一轮的前端工具调用**
- 贡献者 abhiramshaji-cyber 在描述中致谢："感谢这个 middleware 的细致处理，让问题很容易追踪"——外部贡献者对 runtime 中间件可维护性的正面信号。

## 五、Bug 与稳定性

按严重程度排列：

| 严重度 | 问题 | 状态 | Fix |
|---|---|---|---|
| 🔴 高 | 自托管运行时占位密钥触发 ~112k 次/天 403 重连，持续 2 个月 | [#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686) OPEN 24 天 | ⏳ 待 review |
| 🔴 高 | MCP 工具调用跨 run 重复执行（重复副作用风险） | 已修复 | ✅ [#9008](https://redirect.github.com/CopilotKit/CopilotKit/pull/9008) / [#9009](https://redirect.github.com/CopilotKit/CopilotKit/pull/9009) 已关闭 |
| 🟠 中高 | 16 个 starter 推荐 retired 模型，新手照抄即失败 | [Issue #9004](https://redirect.github.com/CopilotKit/CopilotKit/issues/9004) OPEN | ❌ 暂无 fix PR |
| 🟠 中高 | 同一回复中首轮前端工具调用被静默丢弃（sdk-js / sdk-python） | [#8949](https://redirect.github.com/CopilotKit/CopilotKit/pull/8949) OPEN 4 天 | ⏳ 待 review |
| 🟠 中高 | 工具调用无结果后，线程内后续所有消息失败 | [#8896](https://redirect.github.com/CopilotKit/CopilotKit/pull/8896) OPEN 9 天 | ⏳ 待 review |
| 🟡 中 | LangGraph 流提前关闭，`RUN_FINISHED` 早于最终状态（@​ag-ui/langgraph 0.0.46） | [#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811) OPEN 16 天 | 升级至 0.0.49 |
| 🟢 低 | react-ui `formatDate` 对 ISO 日期串在 UTC 以西时区回退一天 | [#9007](https://redirect.github.com/CopilotKit/CopilotKit/pull/9007) OPEN | ⏳ 待 review |
| 🟢 低 | UTF-16 代理对截断致 emoji 变替换符（Slack 渲染 / Slack 流式 / harness 4xx 日志） | [#8960](https://redirect.github.com/CopilotKit/CopilotKit/pull/8960)（修 #8930）、[#9013](https://redirect.github.com/CopilotKit/CopilotKit/pull/9013)、[#9014](https://redirect.github.com/CopilotKit/CopilotKit/pull/9014) 均 OPEN | ⏳ 待 review |

**亮点**：MCP 重复执行这类高风险 bug 从发现到四运行时统一修复关闭仅数日；今日 4 条新 PR 中有 3 条是对已知 bug 的修复（#9010/#9013/#9014），响应链条顺畅。
**短板**：两条高影响问题（#8686、#9004）仍无落地修复。

## 六、功能请求与路线图信号

**本期唯一新功能请求**
- **Popup 可拖拽**（[#9012](https://redirect.github.com/CopilotKit/CopilotKit/issues/9012)）：纯 UI 增强，无关联 PR、作者未认领。判断：进入下一版本概率低，更可能进入 backlog；社区或可循 #8930 → #8960 的路径由 issue 驱动外部 PR。

**路线图信号（基于 PR 活动）**
1. **多运行时一致性工程**：jpr5 系列（#9008–#9011，含待合并 #9010/#8686）表明 Python/Ruby/.NET/Go/JS 运行时行为对齐是当前主线，这批修复**高概率进入下一版本**。
2. **文档站大重构在途**：tylerslaton 的 8-PR 栈（[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)/[#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354)/[#8382](https://redirect.github.com/CopilotKit/CopilotKit/pull/8382)/[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)/[#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456)/[#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483)/[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)/[#8543](https://redirect.github.com/CopilotKit/CopilotKit/pull/8543)）覆盖搜索排名修复（此前搜 "mastra" 会把 Intelligence 页排在 Mastra 文档之上）、SEO、Ask AI 加固、全框架 quickstart（Vue/Angular/RN/React SPA）、A2UI 后端注入文档与 Vue subagent 示例。#8483 明确标注 "do not merge"，采用栈式整体推进 + Railway 预览策略，预示下一次文档站集中改版。
3. **依赖升级应尽快落地**：[#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811) 将 @​ag-ui/langgraph 0.0.46 升至 0.0.49（修复流恢复），合并成本低、收益明确。
4. **示例维护欠账**：#9004 表明 examples 目录需要一轮模型引用清理，建议与文档栈同批处理。

## 七、用户反馈摘要

- **新手 onboarding**：#9004 作者逐个验证 16 个 starter 并给出精确复现步骤（复制 `.env` → 发消息 → 失败），反映集成评估者对"开箱即用"的强预期；示例默认值过期直接消耗项目信任。
- **自托管运维**：#8686 揭示典型场景——从模板复制后未替换占位密钥，系统缺乏 fail-fast 机制，两个月无人察觉日均 11 万次无效握手。诉求：错误配置应显式降级或明确告警，而非静默重试。
- **多步前端交互**：#8949 的场景是 agent 在同一回复中先后两次请求浏览器执行操作，第一次被静默丢弃；用户依赖前端工具调用的完整送达率。
- **会话连续性**：#8896 反映"一个工具调用无结果 → 整个线程报废"的挫败感，会话级容错是真实使用中的高频痛点。
- **Slack 渠道可用性**：#8960 描述 legacy 流式路径上无空格长回复被硬切、emoji 在切点变成替换符；Slack 用户对消息完整性（尤其中文、长 URL 场景）敏感。
- **国际化细节**：#9007 反映美洲时区用户对日期显示偏差一天的不满，显示层时区正确性是基础信任项。
- **正面信号**：#8949 作者公开称赞中间件"细致的处理让问题容易追踪"，runtime 代码可维护性获外部贡献者认可。

## 八、待处理积压

按优先级提醒维护者：

1. **[#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686)（OPEN 24 天）**——高严重度稳定性修复，兼具用户侧与托管网关侧成本，建议立即排期 review。
2. **[Issue #9004](https://redirect.github.com/CopilotKit/CopilotKit/issues/9004)（OPEN，无 fix PR）**——16 个 starter 的 retired 模型引用，修复成本极低、影响面广，适合快速批量清理。
3. **[#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811)（OPEN 16 天）**——依赖补丁升级，低风险高收益。
4. **[#8896](https://redirect.github.com/CopilotKit/CopilotKit/pull/8896)（9 天）/ [#8949](https://redirect.github.com/CopilotKit/CopilotKit/pull/8949)（4 天）**——影响会话连续性的修复，尚在合理窗口内，建议避免滑入长尾。
5. **文档栈 8 条（OPEN 38–51 天）**：#8309（51 天）、#8354（50 天）、#8382（49 天）、#8432/#8456（44 天）、#8483/#8486（42 天）、#8543（38 天）。栈式策略本身合理（需按依赖顺序合入），但近 7 周的 review 周期提示 review 带宽被长期占用，建议公布时间表或分批合入。
6. **UTF-16 三连修（#8960/#9013/#9014）**：同类修复分散在三条路径，建议集中 review，统一码点边界判断的实现语义，避免三个 PR 各自为政。

---

**健康度小结**：活跃度 ✅（24h 31 项更新、约 10 位活跃贡献者、来源多元）｜ Bug 响应 ✅（多数新报 bug 数日内出现 fix PR，#9011 当日闭环）｜ Review 吞吐 ⚠️（当日关闭 4/29，最长 PR 积压 51 天）｜ 版本节奏 ➖（窗口内无 Release，建议下次发版集中打包运行时修复系列与 #8811 依赖升级）

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*