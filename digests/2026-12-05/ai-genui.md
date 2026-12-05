# 生成式 UI 生态日报 2026-12-05

> Issues: 19 | PRs: 130 | 覆盖项目: 4 个 | 生成时间: 2026-12-05 06:44 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告

**数据窗口**：2026-12-05 过去 24 小时 | **覆盖项目**：a2ui、OpenUI、json-render、CopilotKit
**口径说明**：四个项目当日 PR 评论数据均缺失，热度与参与度判断基于 Issue 数据与工程规模推断。

---

## 1. 生态全景

生成式 UI 生态整体已从"功能演示"进入**生产化收敛**阶段：四项目当日合计 130 条 PR 更新（59 条完成合并/关闭）、19 条 Issue 更新，工程重心集中在流式保真度、校验正确性、React 生态兼容、安全与文档债。生态分层清晰成型——a2ui（规范层）、OpenUI（引擎层）、json-render（库层）、CopilotKit（应用框架层）各自占据一档，竞争更多发生在"档位内部"而非跨层。MCP 作为集成通道、agent 作为文档与反馈的一等消费者，正在成为全生态的默认假设而非单点创新。当前最明显的共性短板在交付链路末端：两个项目存在"修复已合入但未随版本发布"的断点，一个项目 Issue triage 速度明显落后于新增速度。

---

## 2. 各项目活跃度对比

| 项目 | Issue 更新 | 新开 | 关闭 | PR 更新 | 待合并 | 已合并/关闭 | 今日发版 | PR 闭环率 | Issue 净变化 |
|---|---|---|---|---|---|---|---|---|---|
| **a2ui** | 7 | 7 | 0 | 50 | 30 | 20 | 无 | 40% | **+7（积压上升）** |
| **OpenUI** | 5 | 1（#1817） | 1（#1797） | 22 | 13 | 9 | **3 个 patch** | 41% | ≈0 |
| **json-render** | 7 | 0 | 6 | 18 | 3 | 15 | 无（已具发版体量） | **83%** | **-6（队列近清零）** |
| **CopilotKit** | 0 | 0 | 0 | 40 | 25 | 15 | 无 | 38% | 0（通道静默） |

**形态解读**：
- PR 通道全员高活跃但形态迥异：a2ui / CopilotKit 是**大体量堆叠推进**（各 30/25 条待合并），json-render 是**单日批量清版**，OpenUI 是**发布列车冲刺**（四项目中唯一当日发版者）。
- Issue 通道两极分化：json-render 单日净清 6 个、开放 Issue 仅剩 1 个；a2ui 当日关闭 0、净增 7，triage 队列是其最明确的健康度风险。
- CopilotKit 呈"维护者驱动"形态（Issue 零更新 vs PR 40 条），恰逢周六，是否为趋势需次日复核。

---

## 3. 共同关注的功能方向

**① JSON Schema 校验的兼容性与语义正确性**（a2ui / OpenUI / json-render，当日最密集共性主题）
- a2ui：长度校验按 UTF-16 code unit 而非 code point 计数（#4606）、合法邮箱被正则拒绝（#4607）、约 30 种货币在 en-US 下误显为 `$`（#4538）、Express schema 遍历边界 case 三语言行为不一致（#3724，38 天未修）。
- OpenUI：`JSONSchemaDef.type` 不接受类型数组（已随 1.2.1 修复）、`$defs` 拒绝任意关键字致 zod `discriminatedUnion`/`oneOf` 生成的 spec 被判非法（#1806）、跨字段/异步自定义校验（#391，挂起 255 天、`help wanted`）。
- json-render：`catalog.jsonSchema()` 缺 `on` 字段、`validate()` 剥离 `on` 绑定造成第三方工具静默数据丢失（#356，已修）。
- 共同诉求：**校验行为必须与 JSON Schema 标准语义对齐，且能容纳工具链与 LLM 生成的"非常规但合法" schema**。

**② MCP 作为标准集成通道**（a2ui / json-render / CopilotKit）
- a2ui：6-PR 组成的 @​a2ui/embed "MCP Apps 全栈"（server 入口→iframe runtime→markdown→文档），叠加将 A2UI over MCP 指南升格为 **normative v1.0 规范**（#4574）——是四项目中唯一将 MCP 写进正式规范者。
- json-render：MCP 模块组合修复（`structuredContent` 读取、NodeNext ESM 类型，#517）。
- CopilotKit：文档侧 MCP `get_page` 改进（#8435）。

**③ Agent 成为文档与反馈的一等消费者**（a2ui / CopilotKit / OpenUI）
- a2ui：agent 在 dogfooding 中自主提交 UI bug（#4613）且当日获得修复 PR；Context7 为外部 agent 提供版本引导元数据（#4614）。
- CopilotKit：`llms-full.txt`、`.md` URL、MCP `get_page` 与 agent 部署指南（#8435），正式将 agent 纳入文档分发策略。
- OpenUI：模型页改服务端渲染的显式理由包含"对编码 agent 友好"（#1807）。

**④ 多框架/多端渲染平权**（OpenUI / CopilotKit / a2ui；json-render 例外）
- OpenUI：Svelte/Vue/Angular 重建于统一 runtime（#1801–#1803）+ SwiftUI / Jetpack Compose 原生渲染器（#1798/#1799），纲领 Issue #1797 关闭标志架构落地。
- CopilotKit：为每个前端框架建立独立 quickstart（#8486）。
- a2ui：TS/Dart/Python/Swift 四语言 conformance 测试持续补齐（#4589 等）。
- json-render 反向选择：坚守 React 单栈，但将兼容面扩至 React 18/19 双版本（#520）。

**⑤ 流式渲染性能与保真度**（json-render / OpenUI）
- json-render：逐字符 delta（2000 字 ≈ 2000 次网络分片 + UI 更新）、缩进泄漏、换行/空行丢失致重建文本与流不一致（#421–#423）；流式 repeat 流结束前空白（#447，34 天未合并）。
- OpenUI：Swift 渲染器大表格流式卡顿（#1810，已修）。

---

## 4. 差异化定位分析

| 维度 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| **生态定位** | 协议/规范层 | 渲染引擎 + 语言 runtime | React 渲染库 | AI 副驾驶应用框架 |
| **技术路线** | 声明式 spec + catalog，conformance 测试驱动跨语言一致性 | 统一渲染内核 + 框架/原生薄层 | 单栈深度打磨（流式、校验、MCP 模块） | chat/HITL/agent 全家桶 + 多框架前端 |
| **目标用户** | agent/工具作者、跨语言团队 | 全栈与多端开发者 | 生产环境 React + LLM 流水线团队 | 快速构建 AI copilot 的产品团队 |
| **商业化信号** | 无 | **明确**（devtools 额度→Console 计费闭环） | 无（Vercel Labs 实验室项目） | 有（云服务配套） |
| **当前阶段** | v1.0 后生态扩展 + 质量收敛 | 1.3.0 发布冲刺 | 0.22 前快速成熟期 | 成熟期还债（文档 + 安全合规） |

**三个路线分歧值得关注**：
- **规范先行 vs 实现先行**：a2ui 以 normative spec + 四语言 conformance 锁行为，代价是 #3724 这类跨语言一致性问题修复周期长（38 天无 fix）；OpenUI/json-render 以实现演进，无此负担但一致性仅由单一实现保证。
- **广度 vs 深度**：OpenUI 单日推进 web 三框架重建 + 两个原生端；json-render 坚守 React 但将流式保真做到"逐字一致"级要求。对应选型时的核心权衡：覆盖多少端 vs 核心场景打磨深度。
- **声明式表达力扩展**：a2ui 的 DecisionFormat（已可基准对比）、json-render 的 `$value` 条件与多步骤 handler、OpenUI 的 schema 泛化——方向趋同但层次不同（协议级 vs 库级）。

---

## 5. 社区热度与成熟度

| 项目 | 外部社区参与 | 响应速度 | 成熟度判断 |
|---|---|---|---|
| **json-render** | **最高**：多贡献者高质量报障（逐 hook 审计 dist 产物、完整复现、生产级保真度需求），社区在为维护者做前置验证 | 需求当日出 PR（#367→#523）；当日 8 类 bug 全部 24h 闭环。注意：历史首次响应偏慢（问题创建到关闭中位约 43 天、极端 102 天） | 快速成熟期，进入"被认真使用"阶段 |
| **a2ui** | 中：外部用户逐项审计校验原语，agent 自主报 bug | **报告→修复 <24h**（#4613、#4609），但当日 Issue 关闭 0、3 个 needs-triage 无维护者响应 | v1.0 后收敛期：交付吞吐强、积压上升 |
| **OpenUI** | 偏低：核心团队驱动为主，今日仅 1 条社区 FR（#1817，质量高） | bug 约 1 天闭环；3 月社区原生诉求 9 个月进入落地（#393/#395）——响应确定但周期长 | 平台扩张期，工程流程最成熟（堆叠 PR + Changesets + 明确合并顺序） |
| **CopilotKit** | 中低：2 个社区 PR 在审（含 showcase 修复主动认领） | 安全响应快（当日 5 个依赖 CVE 修复落地），但安全 fix 被文档堆栈阻塞 | **最成熟**：1,028 页文档审计 + 53 示例项目安全扫描，进入还债阶段 |

**两点提醒**：json-render 的"整合替代"协作模式（9 个社区 PR 被吸收进维护者组合 PR）闭环效率极高，但对原始贡献者可见度补偿不足，长期可能抑制外部参与；CopilotKit Issue 静默叠加 PR 评论数据全缺失，本期社区热度判断置信度有限。

---

## 6. 值得关注的趋势信号

**① "修复已就绪、交付未完成"——release lag 成为交付链路主要断点。**
json-render 的崩溃级修复（#433）与 React 18 安装解除（#329）已合入但 latest 0.21.3 用户仍会踩坑；CopilotKit 的 dompurify CVE 等安全修复已合入 main 但未发版，且 Ask AI 守卫绕过的安全 fix（#8434）被排在 14+ 层文档堆栈第 3 层，落地时间受文档评审节奏绑架。
→ **参考价值**：选型时评估"发版节奏 vs 修复速度"而非仅看闭环率；安全敏感场景应跟踪 main 分支或自行 patch；"安全修复捆绑在大 PR 堆栈"是可向项目方明确提出拆分要求的合理诉求。

**② Agent 成为新的分发渠道与协作对象。**
agent 报 bug 并当日被修复（a2ui #4613）、Context7/llms-full.txt/MCP get_page 成为标配（a2ui #4614、CopilotKit #8435）、SSR 显式为编码 agent 优化（OpenUI #1807）。
→ **参考价值**：项目方应将文档机器可读性（`.md` 端点、llms.txt、MCP 工具面）当作正式分发渠道建设；"agent 能读、能报、能修"正在成为项目质量的可观测信号。

**③ LLM 可自解释性成为可量化的质量指标。**
a2ui #4609 首次给出硬数据：仅因 id 命名规则未写入 schema 与 prompt，**约 19% 的 LLM 输出在 eval 中失败**。
→ **参考价值**：为 LLM 设计的 DSL/schema 必须把隐式约定显式化到 prompt 与 schema 双侧，并用 eval 度量——"模型能否猜对"本身是可测试的 API 设计属性。

**④ 流式保真度是生成式 UI 生产化的分水岭。**
json-render 用户要求"重建文本与流式输出逐字一致"（服务端持久化原始回复），暴露逐字符 delta 性能问题与空白/换行语义陷阱；OpenUI 同步在修流式大表格卡顿。
→ **参考价值**：进入生产的聊天式 UI 管线，delta 批量化、文本逐字保真、流结束前列表渲染（#447 类问题）是上线前必查项。

**⑤ 生态分层成型，选型图谱与出口缺口同时显现。**
协议层（a2ui）→ 引擎层（OpenUI）→ 库层（json-render）→ 框架层（CopilotKit）的分层意味着可按四个问题收敛选型：是否需要跨语言 SDK 一致性、覆盖多少端、是否只做 React、是否要完整 copilot 能力。同时 OpenUI #1817（toJSX）点出全生态共同的出口缺口——**"AI 生成 → 人类接管"的代码所有权**：满意的生成结果无法沉淀为可维护代码。谁先补上这一环，谁就获得生产化溢价。

---

*数据来源：各项目 2026-12-05 GitHub Issues/PRs/Releases 更新流水（详见各项目日报）。本期四个项目 PR 评论数据均缺失，涉及热度排序的结论请结合后续数据复核。*

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报

**项目**: [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui) | **日期**: 2026-12-05

---

## 1. 今日速览

a2ui 今日保持高活跃度：过去 24 小时共 **50 条 PR 更新**（30 条待合并、20 条已合并/关闭），**7 条 Issue 更新**（全部为新开/活跃，0 条关闭），无新版本发布。工程主线集中在三个方向：@​a2ui/embed 的 MCP Apps 全栈生态（6 个关联 PR 同日推进）、实验性 DecisionFormat 及其评估体系、以及 v1.0 规范与文档收敛。社区侧出现两个值得注意的信号：一是 dogfooding 中由 agent 自主提交的 UI Bug（[#4613](https://redirect.github.com/a2ui-project/a2ui/issues/4613)）当日即获得修复 PR（[#4617](https://redirect.github.com/a2ui-project/a2ui/pull/4617)），响应速度优秀；二是 web_core 校验原语连续暴露三处与规范/常识不符的缺陷（货币符号、邮箱正则、Unicode 长度），提示基础校验层需要一轮系统性对齐审查。整体健康度：**交付吞吐强（20 PR 完成），但 Issue 清零速度落后（当日净增 7 个未关闭 Issue），triage 队列需关注**。

---

## 2. 版本发布

今日无新版本发布。

相关信号：[#4616](https://redirect.github.com/a2ui-project/a2ui/pull/4616) 正在将发布流程切换为"发布时自动生成 changelog + 最小化 pr_lint"，贡献者 PR 将不再需要手工编辑 `CHANGELOG.md`，后续版本发布将更依赖 CI 自动化。

---

## 3. 项目进展

24 小时内 20 个 PR 完成合并/关闭（当前数据集中可见其中 5 个）：

- [#4614](https://redirect.github.com/a2ui-project/a2ui/pull/4614) **chore(context7,skills)**：Context7 向所有查询 A2UI 的 agent 提供的 rules 从"v0.9.1 为当前版本"更新为"v1.0 为当前版本"，并推荐根导入与 v1 basic catalog——直接影响外部 agent 的引导质量，是 v1.0 落地后的重要收尾。
- [#4601](https://redirect.github.com/a2ui-project/a2ui/pull/4601) **docs(web)**：universal Web Components 指南与 React host 文档收尾（v1.0/v0.9.1 多版本 tab、`@a2ui/react` wrapper 说明、`A2uiLitElement` api-omission 文档等）。
- [#4589](https://redirect.github.com/a2ui-project/a2ui/pull/4589) **test(swift)**：Swift 一致性测试校验 `expectError.code`，补充 v0.9 topology cases。
- [#4586](https://redirect.github.com/a2ui-project/a2ui/pull/4586) **test(python)**：conformance manifests 兼容 pytest-xdist 并行执行。
- [#4583](https://redirect.github.com/a2ui-project/a2ui/pull/4583) **test(python/agent)**：跳过已针对 v0.9 的 case 的 lowered variant。

**进行中的主线（open PR 今日均有更新）**：

| 主线 | PRs | 进展说明 |
|---|---|---|
| @​a2ui/embed MCP Apps 全栈 | [#4298](https://redirect.github.com/a2ui-project/a2ui/pull/4298) / [#4299](https://redirect.github.com/a2ui-project/a2ui/pull/4299) / [#4300](https://redirect.github.com/a2ui-project/a2ui/pull/4300) / [#4334](https://redirect.github.com/a2ui-project/a2ui/pull/4334) / [#4504](https://redirect.github.com/a2ui-project/a2ui/pull/4504) / [#4403](https://redirect.github.com/a2ui-project/a2ui/pull/4403) | josemontespg 的 6-PR 系列（server 入口 → iframe runtime → build 命令 → markdown 渲染 → Express tools → 文档），构成完整的"MCP Apps 一站式交付"能力，全部同日活跃 |
| 实验性 DecisionFormat | [#4603](https://redirect.github.com/a2ui-project/a2ui/pull/4603) / [#4604](https://redirect.github.com/a2ui-project/a2ui/pull/4604) | 3-PR stack 最后一环：decision 评估策略 + `compare_strategies.py` 基准 CLI，可将 Decision 与 express/direct 格式对比 |
| 规范正式化 | [#4574](https://redirect.github.com/a2ui-project/a2ui/pull/4574) | 将 A2UI over MCP 指南升格为 normative 单文件 v1.0 传输扩展规范，与 A2A 扩展布局对齐 |
| 布局修复 | [#4617](https://redirect.github.com/a2ui-project/a2ui/pull/4617) | `fix(web_core)!`（含破坏性变更标记）：ChoicePicker 在 Row 中按内容自适应宽度 |
| Agent SDK 蓝图 | [#3283](https://redirect.github.com/a2ui-project/a2ui/pull/3283) | 10-16 起的长线 PR，持续更新中 |

**整体判断**：项目处于 v1.0 发布后的"生态扩展 + 质量收敛"阶段，PR 吞吐高且方向高度集中，前进节奏健康。

---

## 4. 社区热点

*（PR 评论数今日数据缺失，以下按 Issue 评论数排序）*

1. **[#3724](https://redirect.github.com/a2ui-project/a2ui/issues/3724)**（4 条评论，热度第一，P2）：Express action-slot 解析中两个 schema 遍历边界 case——combinator properties 应先于 `additionalProperties` 处理、以及 local `$ref` 别名解析。源于 [#3635](https://redirect.github.com/a2ui-project/a2ui/pull/3635) review 中发现并被明确"推迟到跨语言后续处理"，涉及 TS/Dart/Python 三语言。**诉求**：贡献者深度 review 暴露的规范遍历顺序问题，跨语言行为一致性是核心关切；已开 38 天尚无 fix PR。
2. **[#4484](https://redirect.github.com/a2ui-project/a2ui/issues/4484)**（3 条评论）：Craft（labs 实验性客户端模板系统）应否/如何在现有 Catalog API 之上构建的设计决策讨论，多位核心维护者被 cc。**诉求**：模板系统与 catalog 的架构边界划分，属路线图级议题。
3. **[#4538](https://redirect.github.com/a2ui-project/a2ui/issues/4538)**（3 条评论，P2）：Dart `a2ui_core` 的 `formatCurrency` 在 en-US 下将约 30 种货币显示为 `$`。**诉求**：真实金融/多币种场景下的正确性。
4. **[#4613](https://redirect.github.com/a2ui-project/a2ui/issues/4613)**（0 评论但高关注）：由 *"Jessica's agent"* 在 dogfooding 中自主提交——内部 agent chat UI 用 `@a2ui/lit` 0.17.0 + web_core v1.0 渲染 agent 生成的表单时发现 ChoicePicker 布局问题。**元信号**：A2UI 的用户（agent）正在用 A2UI 的方式给 A2UI 报 bug，且当日即出现修复 PR。
5. 用户 **jwcarman** 一日内连报两个 needs-triage bug（[#4606](https://redirect.github.com/a2ui-project/a2ui/issues/4606) / [#4607](https://redirect.github.com/a2ui-project/a2ui/issues/4607)），显示有用户在对 web_core 基础校验做逐项审计。

---

## 5. Bug 与稳定性

按影响面与严重程度排序：

| # | 问题 | 严重度 | Fix PR |
|---|---|---|---|
| 1 | [#4609](https://redirect.github.com/a2ui-project/a2ui/issues/4609) ComponentId 的 UAX #31 规则未写入 `common_types.json` 与 eval system prompt，**~19% 的 LLM 输出因 kebab-case id 在 eval 中失败** | 高（影响量化、阻碍 agent 正确产出） | ⚠️ 部分修复中：[#4615](https://redirect.github.com/a2ui-project/a2ui/pull/4615) 已在 Python/TS/Dart 的 Direct JSON prompt 中明示规则；schema 侧待确认 |
| 2 | [#4538](https://redirect.github.com/a2ui-project/a2ui/issues/4538) `formatCurrency` 将 MXN/COP/CAD/AUD 等 30 种货币在 en-US 下显示为 `$` | P2 / needs review | ❌ 暂无 |
| 3 | [#3724](https://redirect.github.com/a2ui-project/a2ui/issues/3724) Express action-slot 两个 schema 遍历边界 case（combinator 顺序、local `$ref` 别名） | P2 / 跨语言 | ❌ 暂无（开于 10-28） |
| 4 | [#4613](https://redirect.github.com/a2ui-project/a2ui/issues/4613) ChoicePicker(chips) 在 Row 中 `width:100%` 挤压兄弟元素 | 中（dogfooding 实测发现） | ✅ [#4617](https://redirect.github.com/a2ui-project/a2ui/pull/4617) 已开（报告→修复 <24h，注意含破坏性变更标记 `!`） |
| 5 | [#4607](https://redirect.github.com/a2ui-project/a2ui/issues/4607) email 校验正则拒绝合法地址（如 `o'brien@example.com`） | 中 / needs-triage | ❌ 暂无 |
| 6 | [#4606](https://redirect.github.com/a2ui-project/a2ui/issues/4606) length 校验按 UTF-16 code unit 而非 code point 计数（与 JSON Schema `minLength`/`maxLength` 语义不一致），BMP 外字符被计为 2 | 中 / needs-triage | ❌ 暂无 |

**稳定性观察**：无崩溃或回归类报告；问题集中于校验原语的规范一致性（#4606/#4607/#4538 成簇出现，建议一并系统性审查）与布局正确性。当日 Issue 关闭数为 **0**、新增 7，净积压上升。

---

## 6. 功能请求与路线图信号

- **Craft 模板系统 × Catalog API**（[#4484](https://redirect.github.com/a2ui-project/a2ui/issues/4484)）：核心维护者参与的设计决策讨论，若定案可能是下一个大特性方向。
- **DecisionFormat 实验线**（[#4603](https://redirect.github.com/a2ui-project/a2ui/pull/4603) / [#4604](https://redirect.github.com/a2ui-project/a2ui/pull/4604)）：已进入可基准评测阶段（与 express/direct 头对头对比），若结果积极可能成为 v1.x 的新 authoring 格式选项。
- **MCP 传输路线正式化**（[#4574](https://redirect.github.com/a2ui-project/a2ui/pull/4574)）：guide → normative 扩展规范，加上 embed 全栈系列，显示 A2UI-over-MCP 是明确的战略重心。
- **Express 深度集成**（[#4504](https://redirect.github.com/a2ui-project/a2ui/pull/4504)）：宿主模型无需 server-side LLM 即可产出 A2UI Express。
- **发布前工程准备信号**：[#4616](https://redirect.github.com/a2ui-project/a2ui/pull/4616)（发布自动化）+ [#4614](https://redirect.github.com/a2ui-project/a2ui/pull/4614)（Context7 v1.0 元数据收尾）组合，指向下一个版本发布前的工程铺垫。

**纳入下一版本可能性**：[#4615](https://redirect.github.com/a2ui-project/a2ui/pull/4615) 与 [#4617](https://redirect.github.com/a2ui-project/a2ui/pull/4617) 均由维护者当日响应，最可能随下个 patch 版本落地；[#4538](https://redirect.github.com/a2ui-project/a2ui/issues/4538)（P2）待 review 后跟进。

---

## 7. 用户反馈摘要

- **真实使用场景浮现**：内部 agent chat UI 中用 `@a2ui/lit` 0.17.0 渲染 agent 生成的表单（[#4613](https://redirect.github.com/a2ui-project/a2ui/issues/4613)），"chips + 文本标签混合 Row"是高频形态，布局正确性直接决定可用性。
- **国际化/正确性痛点成簇**：多币种显示错误（[#4538](https://redirect.github.com/a2ui-project/a2ui/issues/4538)）、含撇号邮箱被拒（[#4607](https://redirect.github.com/a2ui-project/a2ui/issues/4607)）、emoji/CJK 扩展字符长度翻倍（[#4606](https://redirect.github.com/a2ui-project/a2ui/issues/4606)）——指向使用真实多语言数据做表单验证的用户群，其期望是"校验行为与 JSON Schema 语义一致"。
- **LLM 可用性痛点（量化）**：无显式规则时约 1/5 的 LLM 输出使用 kebab-case id（[#4609](https://redirect.github.com/a2ui-project/a2ui/issues/4609)）——协议对 LLM 作者的"自解释性"不足，需在 prompt 与 schema 双侧强化。
- **内容展示需求**：embed 应用需渲染 GitHub issue body 类 markdown 内容，否则工具型 UI 体验受损（[#4334](https://redirect.github.com/a2ui-project/a2ui/pull/4334)）。
- **跨语言一致性期待**：TS/Dart/Python 用户期望三个 SDK 的 schema 解析行为完全一致（[#3724](https://redirect.github.com/a2ui-project/a2ui/issues/3724)）。
- **正面信号**：#4613、#4609 两个 bug 从报告到修复 PR 均不足 24 小时，维护者响应速度是当前的显著加分项。

---

## 8. 待处理积压

- **[#3724](https://redirect.github.com/a2ui-project/a2ui/issues/3724)**（Issue, P2, 开于 2026-10-28，**38 天**，4 评论）：跨语言 Express action-slot schema 修复，无 fix PR——建议排期或拆分为三语言子任务。
- **[#3283](https://redirect.github.com/a2ui-project/a2ui/pull/3283)**（PR, 开于 2026-10-16，**约 50 天**）：agent SDK 重构蓝图文档，持续活跃但长期未合并——是多个实现 PR 的 stack 底座，建议明确合并窗口。
- **[#4298](https://redirect.github.com/a2ui-project/a2ui/pull/4298) / [#4299](https://redirect.github.com/a2ui-project/a2ui/pull/4299) / [#4300](https://redirect.github.com/a2ui-project/a2ui/pull/4300) / [#4334](https://redirect.github.com/a2ui-project/a2ui/pull/4334)**（PR, 开于 2026-11-18，约 17 天）：@​a2ui/embed 四件套今日均有更新，但 review 面大——[#4504](https://redirect.github.com/a2ui-project/a2ui/pull/4504) / [#4403](https://redirect.github.com/a2ui-project/a2ui/pull/4403) 依赖其上，建议分批合并或明确优先级。
- **Triage 队列**：[#4606](https://redirect.github.com/a2ui-project/a2ui/issues/4606)、[#4607](https://redirect.github.com/a2ui-project/a2ui/issues/4607)（needs-triage, 0 评论, 12-04 提出）尚未获维护者响应；[#4538](https://redirect.github.com/a2ui-project/a2ui/issues/4538) 处于 needs review。
- **趋势提醒**：当日 Issue 关闭 0 / 新开 7，若该速率持续，建议加强 issue triage 轮值，避免校验类小 bug（多数 size: small）沉淀为口碑问题。

---

*数据来源：GitHub 过去 24 小时 Issues/PRs 更新流水；PR 评论数据今日缺失，热度排序仅基于 Issue 评论数。*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目动态日报 · 2026-12-05

**仓库**：[thesysdev/openui](https://github.com/thesysdev/openui)

---

## 1. 今日速览

过去 24 小时项目处于高强度迭代状态：Issues 更新 5 条（4 开放/活跃、1 关闭），PR 更新 22 条（13 待合并、9 已合并/关闭），并发布 3 个 patch 版本。今日主线高度集中——以 [#1800](https://redirect.github.com/thesysdev/openui/pull/1800)（lang-core 渲染器运行时）为核心，Svelte/Vue/Angular 重建（#1801–#1803）、SwiftUI / Jetpack Compose 原生渲染器（#1798/#1799）及配套平台文档（#1814）组成的 **"1.3.0 发布列车"** 正在推进；纲领性 Issue [#1797](https://redirect.github.com/thesysdev/openui/issues/1797) 已关闭，标志多框架统一渲染架构从规划进入落地阶段。活跃度评估：13 个开放 PR 中约 11 个同属一条发布链，核心团队（Aditya-thesys、ankit-thesys、ritvik-thesys、AbhinRustagi、pd-builds）高频驱动，交付节奏快、工程流程成熟（堆叠 PR + Changesets 自动化）；社区侧今日新增 1 条高质量功能请求（#1817），整体健康度良好，但外部贡献者参与度仍偏低。

---

## 2. 版本发布

今日发布 3 个 patch 版本（[Releases](https://github.com/thesysdev/openui/releases)）：

| 版本 | 类型 | 核心变更 | 关联 PR |
|---|---|---|---|
| [@​openuidev/lang-core@1.2.1](https://github.com/thesysdev/openui/releases) | patch | `JSONSchemaDef.type` 接受类型数组 | [#1804](https://redirect.github.com/thesysdev/openui/pull/1804) |
| [@​openuidev/react-lang@1.2.1](https://github.com/thesysdev/openui/releases) | patch | 跟随 lang-core 1.2.1 依赖升级 | — |
| [@​openuidev/devtools@0.3.2](https://github.com/thesysdev/openui/releases) | patch | 额度耗尽后 "Purchase Credits" 按钮跳转 Console 正确页面 | [#1796](https://redirect.github.com/thesysdev/openui/pull/1796) |

- **lang-core 1.2.1**：`JSONSchemaDef.type` 现接受类型数组（如 `["string", "null"]`），此前工具链生成的联合类型 spec 会被判为非法。与仍开放的 [#1806](https://redirect.github.com/thesysdev/openui/pull/1806)（`$defs` 条目接受任意 JSON Schema 关键字）同属 schema 兼容性增强线。
- **迁移注意**：三个版本均为 patch，无破坏性变更、无 API 变动，直接升级即可。
- **后续信号**：新的 Changesets 版本 PR [#1818](https://redirect.github.com/thesysdev/openui/pull/1818) 已于今日开启，意味着 #1808（server 错误码修复）等已合入变更将随下个版本发布。

---

## 3. 项目进展

今日合并/关闭 9 个 PR（含 2 条未进入榜单），关键项：

**已确认随版本落地：**
- [#1796](https://redirect.github.com/thesysdev/openui/pull/1796) → devtools 0.3.2：定价卡片、429 报错及额度按钮链接指向 Console 更名后的计费页，打通商业化闭环。
- [#1804](https://redirect.github.com/thesysdev/openui/pull/1804) → lang-core 1.2.1：schema 类型数组支持。
- [#1809](https://redirect.github.com/thesysdev/openui/pull/1809)：本次发布的 Changesets 版本 PR（bot）。

**修复与优化（今日关闭，待随 #1818 发布确认）：**
- [#1808](https://redirect.github.com/thesysdev/openui/pull/1808)：SDK 自抛的 `invalid_input` 错误此前不带 status，导致文档承诺的 `error.status ?? 500` 对调用方自身错误也返回 500；现统一为 400。
- [#1812](https://redirect.github.com/thesysdev/openui/pull/1812)：Devtools 降噪——Inspect 不再随错误自动弹出（`autoOpenOnError` 默认 false），移除部署弹窗与 Autofix 横幅。
- [#1810](https://redirect.github.com/thesysdev/openui/pull/1810)：Swift 渲染器性能——不再对每个组件都对父节点全部子节点排序，修复大表格流式渲染卡顿。
- [#1807](https://redirect.github.com/thesysdev/openui/pull/1807)：`/cloud/gateway/models` 改为服务端渲染，修复页面 HTML 无模型 ID（对编码 agent 与 SEO 均不友好）。
- [#1815](https://redirect.github.com/thesysdev/openui/pull/1815)：SwiftUI 聊天示例（堆叠于 #1811，已关闭，或并入堆叠链/待重挂）。

**宏观评估**：项目正一次性推进"全框架渲染平权（web 端统一 runtime）+ 原生端覆盖（Swift/Kotlin）"两大战略目标。以 PR 数量计，今日处理吞吐（22 条）约为日常 Issue 吞吐（5 条）的 4 倍以上，属发布冲刺期形态。

---

## 4. 社区热点

*（注：本批次 PR 评论数据缺失，热度排序基于 Issue 评论数与更新时间。）*

- **[#391 允许自定义表单校验](https://redirect.github.com/thesysdev/openui/issues/391)**（6 条评论，今日更新）：当前讨论热度最高的 Issue。诉求：内置校验规则（required/min-max/email）无法表达跨字段、异步、业务逻辑校验。长期挂 `help wanted` + `package: lang-core` 标签；今日 #1804/#1806 的 schema 泛化工作与其技术基础直接相关，值得关联推进。
- **[#1817 将 OpenUI Lang 程序导出为 React JSX（toJSX）](https://redirect.github.com/thesysdev/openui/issues/1817)**（今日新开，社区用户 mvanhorn）：今日唯一社区发起条目。诉求：模型生成满意的界面后只能以 OpenUI Lang 文本保存并在运行时重渲染，无法转为可手工维护的组件代码，用户被迫"手动重打"。该请求触及 **"AI 生成 → 人类接管" 的生产化路径**，具有战略讨论价值。
- **[#393 Swift 原生集成](https://redirect.github.com/thesysdev/openui/issues/393) / [#395 Kotlin 原生集成](https://redirect.github.com/thesysdev/openui/issues/395)**（各 2 条评论，昨日更新）：3 月提出的原生端诉求，现已由 [#1798](https://redirect.github.com/thesysdev/openui/pull/1798) / [#1799](https://redirect.github.com/thesysdev/openui/pull/1799) 直接回应，是"社区需求 → 官方落地"响应速度的正面样本。

---

## 5. Bug 与稳定性

今日**无新增崩溃/回归类 Issue**，稳定性整体平稳。修复按严重程度排列：

| 严重度 | 问题 | 修复状态 |
|---|---|---|
| 高（正确性） | [#1806](https://redirect.github.com/thesysdev/openui/pull/1806)：`$defs` 条目不接受任意 JSON Schema 关键字，zod `discriminatedUnion`/`xor`（oneOf）、混合 `literal`（enum）、交集生成的 spec 被判非法 | fix PR 开放中，待合并 |
| 中（API 语义） | [#1808](https://redirect.github.com/thesysdev/openui/pull/1808)：SDK 输入错误返回 500 而非 400，与文档行为不符 | 已关闭（今日） |
| 中（性能） | [#1810](https://redirect.github.com/thesysdev/openui/pull/1810)：Swift 渲染器逐组件全量排序子节点，大表格流式渲染卡顿 | 已关闭 |
| 低（UX） | [#1812](https://redirect.github.com/thesysdev/openui/pull/1812)：Devtools Inspect 自动弹出、弹窗与横幅干扰 | 已关闭 |
| 低（可抓取性） | [#1807](https://redirect.github.com/thesysdev/openui/pull/1807)：Gateway 模型页纯客户端渲染，HTML 无内容 | 已关闭 |
| 低（商业闭环） | devtools 额度耗尽按钮跳转路径错误（[#1796](https://redirect.github.com/thesysdev/openui/pull/1796)） | 已随 0.3.2 发布 |

值得肯定：所有 bug 均在 1 天左右完成闭环（#1808 于 12-04 提出 → 12-05 关闭），无 bug 积压。

---

## 6. 功能请求与路线图信号

**纳入下一版本（1.3.0）可能性极高（已有 PR）：**
- Swift 原生渲染器 + SwiftPM 仓库直装（#393 → [#1798](https://redirect.github.com/thesysdev/openui/pull/1798)）
- Kotlin / Jetpack Compose 渲染器（#395 → [#1799](https://redirect.github.com/thesysdev/openui/pull/1799)）
- Swift 版 Intelligent UI 组件库与 SwiftUI 示例 App（[#1811](https://redirect.github.com/thesysdev/openui/pull/1811) / [#1815](https://redirect.github.com/thesysdev/openui/pull/1815)）
- Svelte/Vue/Angular 重建于统一 runtime（[#1801](https://redirect.github.com/thesysdev/openui/pull/1801)–[#1803](https://redirect.github.com/thesysdev/openui/pull/1803)，Closes #1465）
- `$defs` schema 泛化（[#1806](https://redirect.github.com/thesysdev/openui/pull/1806)）及平台文档（[#1814](https://redirect.github.com/thesysdev/openui/pull/1814)）

**观察名单（无 PR，但信号积极）：**
- [#391](https://redirect.github.com/thesysdev/openui/issues/391) 自定义表单校验：`help wanted` + lang-core 标签 + 今日活跃 + schema 层持续加固（#1804/#1806），基础设施正逐渐就绪，有望纳入后续 minor 版本。
- [#1817](https://redirect.github.com/thesysdev/openui/issues/1817) toJSX：与"统一 runtime、沉淀可拥有代码"方向契合，但今日刚提出、尚无维护者回应，建议持续观察。

**路线图判断**：项目当前重心 = 框架无关渲染内核 + 多端薄层扩张 + 商业化配套，呈现清晰的平台化战略。

---

## 7. 用户反馈摘要

**真实痛点：**
- **代码所有权缺失**（[#1817](https://redirect.github.com/thesysdev/openui/issues/1817)）：满意的生成结果无法沉淀为可维护代码，用户被迫手动重打，反映生成式 UI 的生产化断点。
- **校验表达力不足**（[#391](https://redirect.github.com/thesysdev/openui/issues/391)）：真实表单需要跨字段/异步/业务规则校验，内置规则覆盖不了。
- **平台锁定**（[#393](https://redirect.github.com/thesysdev/openui/issues/393) / [#395](https://redirect.github.com/thesysdev/openui/issues/395)）：Swift/Kotlin 团队此前无法定义组件库、生成 prompt、解析流式输出，被排除在生态之外。
- **框架能力不齐**（#1797 背景诉求）：React 之外框架的用户体验不对等。

**满意点：**
- react-lang 1.3 的接入模式（注册自有组件 → 流式渲染模型回复 → 回传 actions/state/forms/tool 查询）被多个新 PR 显式引用为对齐标杆，API 设计获得认可。
- 交付速度：3 月的原生集成诉求在约 9 个月内进入落地阶段，社区请求响应率高。
- 典型使用场景：AI 生成仪表盘/表单/onboarding 卡片、原生 App 内嵌智能 UI、大表格流式渲染。

---

## 8. 待处理积压

| 条目 | 年龄 | 状态 | 建议 |
|---|---|---|---|
| [Issue #391](https://redirect.github.com/thesysdev/openui/issues/391) 自定义表单校验 | ~255 天（2026-03-25 起） | `help wanted`，无实现 PR | 今日有活跃但无落地路径，建议维护者拆分子任务或给出 API 草案 |
| [Issue #393](https://redirect.github.com/thesysdev/openui/issues/393) / [#395](https://redirect.github.com/thesysdev/openui/issues/395) 原生集成 | ~255 天 | 已有对应 PR #1798/#1799 | 建议在 PR 中显式关联，随 1.3.0 发布正式关闭 |
| [PR #1629](https://redirect.github.com/thesysdev/openui/pull/1629) 模板与示例依赖更新 | 23 天（2026-11-12 起） | bot 常规变更，今日有活动 | 低风险维护性变更，建议尽快 review 合并，避免阻塞后续依赖刷新 |
| [PR #1794](https://redirect.github.com/thesysdev/openui/pull/1794) dashboard create/edit 等待构建完成 | 2 天 | 开放，待 review | 语义改进（返回时机从"开始生成"改为"保存/失败"），建议优先处理 |

**合并顺序提醒**：1.3.0 堆叠链（#1800 → #1801/#1802/#1803；#1798 → #1810/#1811）需严格按序合并，[#1814](https://redirect.github.com/thesysdev/openui/pull/1814) 标注 merge-last，顺序出错易引发冲突与重复 retarget。

---

*数据口径：过去 24 小时 GitHub Issues/PR/Release 更新；PR 评论数字段本批次缺失，相关热度分析基于 Issue 数据。*

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render 项目动态日报

**日期**： 2026-12-05 ｜ **仓库**： [vercel-labs/json-render](https://github.com/vercel-labs/json-render) ｜ **统计窗口**： 过去 24 小时

---

## 1. 今日速览

json-render 今日迎来一次高强度的集中收敛：24 小时内共 25 条动态（7 Issue + 18 PR），其中 **15 个 PR 合并/关闭、6 个 Issue 关闭、新开 Issue 为 0**，issue 队列近乎清零（仅剩 1 个 feature request）。维护者 [Railly](https://github.com/vercel-labs/json-render/pulls?q=is:pr+author:Railly) 采取"批量整合"策略，将 haranishi、pensoffsky、mvanhorn 等贡献者的多个独立 PR 合并为覆盖面更广的组合 PR（[#516](https://redirect.github.com/vercel-labs/json-render/pull/516)/[#517](https://redirect.github.com/vercel-labs/json-render/pull/517)/[#519](https://redirect.github.com/vercel-labs/json-render/pull/519)/[#520](https://redirect.github.com/vercel-labs/json-render/pull/520)/[#521](https://redirect.github.com/vercel-labs/json-render/pull/521)/[#522](https://redirect.github.com/vercel-labs/json-render/pull/522)）集中落地。今日无新版本发布，但已合并修复横跨 core / react / mcp 三个模块，主题聚焦**流式渲染保真度与性能、React 18 兼容、MCP 健壮性**，已具备一次发版的体量。**活跃度评级：高；健康度：向好。**

---

## 2. 项目进展

### 已合并/关闭的核心 PR（15 个，其中 6 个为整合型落地 PR）

| PR | 模块 | 核心内容 | 关联 Issue |
|---|---|---|---|
| [#521](https://redirect.github.com/vercel-labs/json-render/pull/521) | core / fix | 修复 patch 路径穿过 `null` 父节点时的 TypeError；prose delta 批量化（不再逐字符发送）；修复 patch 行缩进泄漏；保留换行/空行并导出与流匹配的整文本分割 | 关闭 [#433](https://redirect.github.com/vercel-labs/json-render/issues/433)、[#422](https://redirect.github.com/vercel-labs/json-render/issues/422)、[#423](https://redirect.github.com/vercel-labs/json-render/issues/423)、[#421](https://redirect.github.com/vercel-labs/json-render/issues/421) |
| [#520](https://redirect.github.com/vercel-labs/json-render/pull/520) | 兼容性 / fix | `peerDependencies` 放宽至 `^18.0.0 \|\| ^19.0.0`（react、devtools 等包）；修复 `.d.ts` 中 `react_jsx_runtime` 引用导致的 `@types/react` 18.0–18.2 不兼容 | 关闭 [#329](https://redirect.github.com/vercel-labs/json-render/issues/329)，取代 [#373](https://redirect.github.com/vercel-labs/json-render/pull/373) |
| [#522](https://redirect.github.com/vercel-labs/json-render/pull/522) | core / fix | `catalog.jsonSchema()` 补充元素级 `on` 字段描述；`validate()` 不再剥离 `on` 绑定 | 关闭 [#356](https://redirect.github.com/vercel-labs/json-render/issues/356) |
| [#519](https://redirect.github.com/vercel-labs/json-render/pull/519) | react / fix | 组合修复：流替换期间 `isStreaming` 状态保护、无关受控输入重渲染隔离、校验时保留顶层 `state` | 整合 [#501](https://redirect.github.com/vercel-labs/json-render/pull/501)、[#494](https://redirect.github.com/vercel-labs/json-render/pull/494)、[#493](https://redirect.github.com/vercel-labs/json-render/pull/493) |
| [#517](https://redirect.github.com/vercel-labs/json-render/pull/517) | mcp / fix | 组合修复：读取 `structuredContent` 中的 spec、忽略已关闭 effect 的回调、修复 NodeNext ESM 类型解析、文档补 `await` | 整合 [#500](https://redirect.github.com/vercel-labs/json-render/pull/500)、[#497](https://redirect.github.com/vercel-labs/json-render/pull/497)、[#496](https://redirect.github.com/vercel-labs/json-render/pull/496)、[#495](https://redirect.github.com/vercel-labs/json-render/pull/495) |
| [#516](https://redirect.github.com/vercel-labs/json-render/pull/516) | core / feat | `onSuccess` / `onError` 支持单步或有序步骤数组 | 整合 [#510](https://redirect.github.com/vercel-labs/json-render/pull/510) |

> ⚠️ 协作模式观察：数据未区分 merged 与 closed-unmerged，但 9 个社区 PR（#373/#493/#494/#495/#496/#497/#500/#501/#510）与 6 个同题整合 PR 一一同日关闭，可推断为"整合替代"式落地——贡献者的原始 PR 被吸收进维护者的批量 PR。这对贡献者激励有一定影响，建议在关闭时显式标注 superseded 关系。

### 待合并（3 个）

- [#523](https://redirect.github.com/vercel-labs/json-render/pull/523) `feat(core)`: 新增 `$value` 条件与指令比较操作数（对应 [#367](https://redirect.github.com/vercel-labs/json-render/issues/367)）
- [#524](https://redirect.github.com/vercel-labs/json-render/pull/524) `fix`: 修复 StateStore 测试顺序依赖与 docs 路由端口丢失（测试稳定性，随 #139/#363 之后）
- [#447](https://redirect.github.com/vercel-labs/json-render/pull/447) `fix(react)`: 流式 repeat 项在流结束前渲染（社区贡献，已挂起 34 天）

**进展评估**：单日关闭 6 个 issue（含 1 个崩溃级 + 1 个安装阻断级 + 4 个流式正确性/性能问题），且声明式表达力获得增强（多步骤 handler）。本次"清版"行动使可见 issue 积压归零，项目明显向前推进。

---

## 3. 社区热点

**🔥 热点 1：[Issue #367](https://redirect.github.com/vercel-labs/json-render/issues/367) — 条件中解析 directives（visible / $cond）**（5 条评论，今日活跃，唯一存活的开放 issue）

用户 eserdeiro 反馈：`defineDirective` 已可在 props 与 action 参数中通过 `resolvePropValue` 解析，但 `visible` / `$cond` 条件表达式不支持，被迫退化为手写 `$state` 比较。**当日即催生维护者实现** [#523](https://redirect.github.com/vercel-labs/json-render/pull/523)：引入 `$value` 条件、支持比较操作数中的自定义 directive，并顺带修复 repeat 作用域检测与 React repeat 过滤器遗漏 `functions` 上下文的问题。这是"用户提需求 → 维护者当日响应"的典型正循环。

**热点 2：peter-cynomi 的流式保真度三连**（[#421](https://redirect.github.com/vercel-labs/json-render/issues/421) / [#422](https://redirect.github.com/vercel-labs/json-render/issues/422) / [#423](https://redirect.github.com/vercel-labs/json-render/issues/423)，今日全部关闭）

三个 issue 精准覆盖性能（逐字符 delta 导致 2000 字 ≈ 2000 次网络分片与 UI 更新）、正确性（patch 行缩进泄漏为 prose）、语义（换行/空行被丢弃，重建文本与流不一致）。背后诉求清晰：**服务端需要持久化模型原始回复，流式内容与重建文本必须逐字一致**——说明 json-render 已进入生产级 chat 流水线。

**热点 3：[Issue #329](https://redirect.github.com/vercel-labs/json-render/issues/329) — React 18 peer 范围**（悬置 102 天后今日落地）

React 18 用户长期被 `react: ^19.2.3` 的 peer 校验挡在门外，需 `--force`/overrides 才能安装。社区侧早有验证工作（taysoh 审计 0.20.0 dist 产物确认仅使用 React 18 稳定 hooks；[#373](https://redirect.github.com/vercel-labs/json-render/pull/373) 提交修复），今日随 [#520](https://redirect.github.com/vercel-labs/json-render/pull/520) 正式解决。

---

## 4. Bug 与稳定性（按严重程度排列）

| 级别 | 问题 | 状态 |
|---|---|---|
| 🔴 崩溃 | [#433](https://redirect.github.com/vercel-labs/json-render/issues/433) `compileSpecStream` 在 patch 路径经过 `null` 时抛 TypeError（最新版 0.21.3 与 main 均可复现） | ✅ 已修复：[#521](https://redirect.github.com/vercel-labs/json-render/pull/521) |
| 🟠 性能 | [#421](https://redirect.github.com/vercel-labs/json-render/issues/421) 逐字符 `text-delta`，2000 字回复 ≈ 2000 个网络分片 + 2000 次客户端 UI 更新 | ✅ 已修复：[#521](https://redirect.github.com/vercel-labs/json-render/pull/521)（批量合并 prose delta） |
| 🟠 正确性 | [#422](https://redirect.github.com/vercel-labs/json-render/issues/422) 缩进的 patch 行将前导空白泄漏为 prose | ✅ 已修复：[#521](https://redirect.github.com/vercel-labs/json-render/pull/521) |
| 🟠 数据保真 | [#423](https://redirect.github.com/vercel-labs/json-render/issues/423) `createMixedStreamParser` 丢弃换行与空行，重建 prose 与流式输出不一致 | ✅ 已修复：[#521](https://redirect.github.com/vercel-labs/json-render/pull/521) |
| 🟠 安装阻断 | [#329](https://redirect.github.com/vercel-labs/json-render/issues/329) React 18 应用无法通过 npm peer 校验 | ✅ 已修复：[#520](https://redirect.github.com/vercel-labs/json-render/pull/520) |
| 🟡 Schema 完整性 | [#356](https://redirect.github.com/vercel-labs/json-render/issues/356) `catalog.jsonSchema()` 缺 `on` 字段；`validate()` 会剥离 `on` 绑定（对第三方工具造成静默数据丢失） | ✅ 已修复：[#522](https://redirect.github.com/vercel-labs/json-render/pull/522) |
| 🟡 React 运行时 | 流替换时 `isStreaming` 被旧请求清理误清、编辑一个受控输入重渲染无关输入、校验剥离顶层 `state`（含 MCP 场景） | ✅ 已修复：[#519](https://redirect.github.com/vercel-labs/json-render/pull/519) |
| 🟡 MCP 集成 | `structuredContent` spec 被忽略导致永久 loading、StrictMode 陈旧回调覆盖新连接、NodeNext ESM 解析到 CJS 类型、文档缺 `await` | ✅ 已修复：[#517](https://redirect.github.com/vercel-labs/json-render/pull/517) |
| 🟡 遗留 | [#447](https://redirect.github.com/vercel-labs/json-render/pull/447) 流式 `repeat` 列表在流结束前保持空白（浅拷贝共享可变数组导致） | ⏳ PR 开放中，待 review |

**结论**：当前无已知未修复的崩溃级问题；本日报告的 8 类 bug 全部在 24 小时内闭环，仅剩 #447 一项流式渲染体验问题待处理。

---

## 5. 功能请求与路线图信号

| 需求 | 来源 | 当前状态 | 进入下一版本概率 |
|---|---|---|---|
| 条件中解析 directives（`$value` 条件 + 比较操作数支持指令） | [Issue #367](https://redirect.github.com/vercel-labs/json-render/issues/367) | 维护者今日开出 [PR #523](https://redirect.github.com/vercel-labs/json-render/pull/523)，待合并 | **高**——维护者亲自实现通常是发布前信号 |
| `onSuccess`/`onError` 多步骤数组 | [PR #510](https://redirect.github.com/vercel-labs/json-render/pull/510) → 整合为 [#516](https://redirect.github.com/vercel-labs/json-render/pull/516) | 已合并 | **确定** |
| 与流匹配的整文本分割导出 | [Issue #423](https://redirect.github.com/vercel-labs/json-render/issues/423) | 随 [#521](https://redirect.github.com/vercel-labs/json-render/pull/521) 落地 | **确定** |
| 流式 repeat 增量渲染 | [PR #447](https://redirect.github.com/vercel-labs/json-render/pull/447) | 开放 34 天，待 review | **中**——解决 chat 场景"列表必须等流结束才出现"的强需求 |

**下一版本预测**：今日无发版，但合并内容已明显超出 patch 范畴（`$value` 属新语法、`onSuccess`/`onError` 数组属能力扩展），预计下一个版本为 **0.22（minor）**，主题将是：流式保真度 + 性能、React 18/19 双兼容、MCP 稳定性、声明式多步骤 handler。⚠️ 由于 `$value` 条件是新增语法，发版时需附迁移/新特性说明。

---

## 6. 用户反馈摘要

- **满意度信号**：eserdeiro（[#367](https://redirect.github.com/vercel-labs/json-render/issues/367)）："directives have been really useful for us"——自定义指令是核心吸引力，用户主动要求其覆盖更多位置。
- **生产级使用场景**：peter-cynomi（[#421](https://redirect.github.com/vercel-labs/json-render/issues/421)/[#422](https://redirect.github.com/vercel-labs/json-render/issues/422)/[#423](https://redirect.github.com/vercel-labs/json-render/issues/423)）在服务端保存模型原始回复，对流式保真度提出"逐字一致"的硬要求。
- **采用门槛痛点**：React 18 用户（[#329](https://redirect.github.com/vercel-labs/json-render/issues/329)/[#373](https://redirect.github.com/vercel-labs/json-render/pull/373)）因 peer 范围被 npm 安装阻断，需 override 才能使用——兼容性直接决定用户增长。
- **工具链生态依赖**：hamzaPixl（[#356](https://redirect.github.com/vercel-labs/json-render/issues/356)）代表 schema 消费方，`catalog.jsonSchema()` 的完整性影响第三方校验/生成工具的正确性。
- **报告质量高**：grayashh（[#433](https://redirect.github.com/vercel-labs/json-render/issues/433)）提供完整复现并验证 latest + main；taysoh 逐 hook 审计 dist 产物——社区在为维护者做前置验证，侧面反映项目处于"被认真使用"的阶段。
- **痛点归纳**：① 流式性能与保真度；② React 18 生态兼容；③ 声明式表达力边界（单步 handler、条件语法受限）。

---

## 7. 待处理积压

- **[PR #447](https://redirect.github.com/vercel-labs/json-render/pull/447)**（11-01 开启，34 天未合并）：流式 repeat 增量渲染——唯一的超龄 PR，建议维护者优先 review 或纳入整合计划。
- **[PR #523](https://redirect.github.com/vercel-labs/json-render/pull/523) / [PR #524](https://redirect.github.com/vercel-labs/json-render/pull/524)**（今日新开）：分别对应 #367 功能实现与测试稳定性，等待 review。
- **Issue 侧**：开放 issue 仅剩 [#367](https://redirect.github.com/vercel-labs/json-render/issues/367)（66 天，但今日已有 PR 响应，非失联状态）——可见积压基本清零。
- **响应速度观察**：本批关闭 issue 从创建到关闭耗时 39–102 天（中位约 43 天），[#329](https://redirect.github.com/vercel-labs/json-render/issues/329) 悬置 102 天为极端值。问题最终闭环率极高，但初始 triage 节奏偏慢，建议缩短首次响应时间。
- **🔴 最重要行动项：尽快发版**。[#433](https://redirect.github.com/vercel-labs/json-render/issues/433) 崩溃修复与 [#329](https://redirect.github.com/vercel-labs/json-render/issues/329) 安装阻断修复虽已合并，但 latest（0.21.3）用户仍会踩坑——**修复已就绪、交付未完成**，这是当前交付链路中唯一的明显断点。

---

**健康度小结**：今日 json-render 展现出强维护投入与高闭环效率（bug 全清、issue 归零、需求当日响应），社区贡献活跃且报告质量高；短板在于发布节奏滞后于修复节奏，以及整合式协作对原始贡献者的可见度补偿不足。整体判断：**项目处于快速成熟期，下一次发版是当前最关键节点。**

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目动态日报

**日期：2026-12-05** ｜ **数据窗口：过去 24 小时**

---

## 1. 今日速览

CopilotKit 今日呈现典型的"维护者驱动"活跃形态：**Issue 通道零更新**（无新增、无活跃、无关闭），但 **PR 通道高度活跃——40 条更新（25 条待合并、15 条已合并/关闭）**，无新版本发布。今日两条主线清晰：一是 [tylerslaton](https://github.com/tylerslaton) 的超大规模文档重构堆栈（"docs stack"，覆盖全站 1,028 页审计）持续推进，多个堆叠 PR 今日仍有更新；二是 [dustywusty](https://github.com/dustywusty) 集中清偿 Aikido 安全扫描发现的依赖漏洞，至少 5 个安全/依赖修复 PR 今日关闭。整体健康度评估：**工程活跃度高、安全响应迅速**，但 25 条待合并 PR 中含多个已积压 2-3 周的超大体量文档 PR，构成明显评审压力；Issue 通道静默（恰逢周六）需持续观察是否为趋势。

---

## 2. 版本发布

今日无新版本发布（按要求省略详细内容）。

⚠️ 附注：多项安全修复（dompurify CVE-2026-144292、starlette、Next.js 等）今日已合入 main 分支，**但尚未随任何版本发布**，下游用户在下一次 release 前无法获得修复，详见第 5 节。

---

## 3. 项目进展

今日已合并/关闭 15 条 PR，其中可确认的 5 条均为安全/依赖修复（其余 10 条未进入本次展示列表）：

| PR | 内容 | 影响 |
|---|---|---|
| [#8657](https://redirect.github.com/CopilotKit/CopilotKit/pull/8657) ✅ | starlette 0.52.1 → 1.10.0（约束从 `>=0.41,<1` 放宽至 `<2`），httpx2/httpcore2 → 2.14 | 清除 Aikido 报告的 17 项发现（starlette 13 + httpx 系 4），影响 Python runtime |
| [#8651](https://redirect.github.com/CopilotKit/CopilotKit/pull/8651) ✅ | 修复 Aikido 标记的 Python 依赖 | `sdk-python/poetry.lock` 118 项标记中修复 87 项 |
| [#8652](https://redirect.github.com/CopilotKit/CopilotKit/pull/8652) ✅ | 对全部 **53 个示例项目 Python lockfile** 运行 pip-audit（OSV 通报）并修复 | 补齐 Aikido 不扫描 `examples/` 的盲区 |
| [#8641](https://redirect.github.com/CopilotKit/CopilotKit/pull/8641) ✅ | Next.js 锁定 15.5.29 / 16.4.6，showcase lockfile 同步更新 | 清除 Next.js 相关 Aikido 发现 |
| [#8656](https://redirect.github.com/CopilotKit/CopilotKit/pull/8656) ✅ | dompurify → 3.5.1、tinyexec → 1.4 | 修复 12-04 重扫出的 2 个新高危项（各 28 个 issue） |

**进行中的主线工作：**
- **文档重构堆栈**：14+ 个堆叠 PR 今日集中更新（详见第 4 节），已完成 431 页端到端实测、2,704 个代码块可用性校验、1,029 个 sitemap URL 爬取审计。
- **社区贡献**：[#8658](https://redirect.github.com/CopilotKit/CopilotKit/pull/8658)（contextablemark）修复 Agno showcase 升级 3.3.0 后的启动故障并补 CI 覆盖；[#8619](https://redirect.github.com/CopilotKit/CopilotKit/pull/8619)（yhdhaidong）修正 agent/contributor 指南引用。

**整体判断**：今日项目在"安全债清偿 + 文档质量还债"两个维度取得实质推进，但均未转化为对外可见的版本交付。

---

## 4. 社区热点

> ⚠️ 数据限制：本期抓取的 PR 评论数均为 `undefined`，且 Issue 通道零更新，无法按评论/反应热度排序。以下基于 PR 活跃度与工程规模推断今日热点。

### 🔥 热点一：文档重构堆栈（今日事实上的讨论中心）

[tylerslaton](https://github.com/tylerslaton) 自 11-17 起构建的堆叠式文档重构今日大量更新，规模远超原始的 7-PR 计划：

- **搜索与 SEO**：[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)（搜索结果按页面排序）、[#8433](https://redirect.github.com/CopilotKit/CopilotKit/pull/8433)（修复 24 个同名"Quickstart"页等 SEO 信号问题）
- **安全与成本**：[#8434](https://redirect.github.com/CopilotKit/CopilotKit/pull/8434)（Ask AI 守卫绕过修复，见第 5 节）
- **Agent 可读性**：[#8435](https://redirect.github.com/CopilotKit/CopilotKit/pull/8435)（`.md` URL / `llms-full.txt` / MCP `get_page` 改进 + agent 部署指南）
- **内容审计**：[#8436](https://redirect.github.com/CopilotKit/CopilotKit/pull/8436)（quickstart 修复）、[#8437](https://redirect.github.com/CopilotKit/CopilotKit/pull/8437)（feature guides）、[#8438](https://redirect.github.com/CopilotKit/CopilotKit/pull/8438)（API 参考同步，194+35 页）、[#8440](https://redirect.github.com/CopilotKit/CopilotKit/pull/8440)（代码样例校验）、[#8468](https://redirect.github.com/CopilotKit/CopilotKit/pull/8468)（431 页端到端实测）
- **结构重组**：[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)（每框架独立 quickstart）、[#8451](https://redirect.github.com/CopilotKit/CopilotKit/pull/8451)（全站文风统一）
- **预览入口**：[#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483)（标注 do-not-merge 的堆栈整体预览）

**背后诉求分析**：文档长期是 CopilotKit 用户上手的核心摩擦点（搜索失效、quickstart 第一步即失败、样例与实际安装包脱节）。此轮采用工程化手段（Playwright + mock LLM 实测、逐块代码校验、全站爬取）系统性还债，通常出现在**用户增长被文档质量拖累、且管理层已将其列为战略优先级**的阶段。

### 🔥 热点二：安全响应节奏

一日内关闭 5 个依赖修复 PR，且 [#8658](https://redirect.github.com/CopilotKit/CopilotKit/pull/8658) 显示 showcase 破损问题由社区贡献者主动认领修复——外部贡献者参与度是项目社区健康度的积极信号。

---

## 5. Bug 与稳定性

今日无用户报障（0 条 Issue），以下均为维护者主动审计发现，按严重程度排列：

1. **🔴 高 · 安全｜Ask AI 守卫绕过** — [#8434](https://redirect.github.com/CopilotKit/CopilotKit/pull/8434)：单路由模式下 runtime 额外接受 JSON *字符串*形式的 body 并二次解析，绕过了对 `messages`/`context`/`tools` 的守卫检查，同时存在成本失控风险。**fix PR 已存在但为 OPEN**，且位于堆叠栈第 3 层，需等底部 PR 合并后才能落地。
2. **🔴 高 · 安全｜依赖漏洞（已修未发布）** — dompurify CVE-2026-144292（[#8656](https://redirect.github.com/CopilotKit/CopilotKit/pull/8656)）、starlette/httpx 系 17 项发现（[#8657](https://redirect.github.com/CopilotKit/CopilotKit/pull/8657)）、Next.js（[#8641](https://redirect.github.com/CopilotKit/CopilotKit/pull/8641)）。修复已合入 main，**等待发版**。
3. **🟡 中｜Agno showcase 启动失败** — [#8658](https://redirect.github.com/CopilotKit/CopilotKit/pull/8658)：Agno 3.x 下 AG-UI helper 导入变更、缺少 multipart 运行时依赖、retired reasoning 构造参数导致无法启动。fix PR OPEN（1 天），含 CI 防回归。
4. **🟡 中｜文档可用性缺陷** — Python quickstart 缺 `azure-identity` 声明（[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)）；多个 quickstart "第一步即失败"（[#8436](https://redirect.github.com/CopilotKit/CopilotKit/pull/8436)）；Vue/Angular 侧边栏切换 URL 变化但页面不变（[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)）。
5. **🟢 低｜站内搜索质量** — 搜索 "mastra" 返回无关页面、"human in the loop" 完全搜不出 HITL 文档（[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)）。

---

## 6. 功能请求与路线图信号

今日无新 Issue，无直接功能请求。从 PR 内容可提取三条路线图信号：

- **非 React 框架升格为一等公民**：[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) 为每个前端 × 框架组合（Vue/Angular/React Native/React SPA）建立独立 quickstart 并废弃 framework landing 页，延续多框架投入方向。
- **Agent 优先的文档分发**：[#8435](https://redirect.github.com/CopilotKit/CopilotKit/pull/8435) 专门优化 `.md` URL、`llms-full.txt` 与 MCP `get_page`，表明 CopilotKit 正式将"AI agent 作为文档读者"纳入分发策略，与其核心定位高度一致。
- **安全合规常态化**：Aikido 扫描驱动的依赖修复已形成日常响应节奏（今日 5 PR），并主动扩展至扫描工具不覆盖的 `examples/` 目录（[#8652](https://redirect.github.com/CopilotKit/CopilotKit/pull/8652)）。

---

## 7. 用户反馈摘要

> ⚠️ 今日 Issue 通道零更新、PR 评论数未抓取到，**无直接用户评论样本**。以下痛点提炼自 PR 描述中记录的系统性实测结果，可视为对既有用户反馈的工程化验证，非今日新增：

- **上手路径断裂**：新用户按 quickstart 操作"第一步即失败"（[#8436](https://redirect.github.com/CopilotKit/CopilotKit/pull/8436)），Python 用户遇到未声明的 `azure-identity` 导入错误（[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)）。
- **文档与实际脱节**：全站 2,704 个代码块与读者实际安装的包版本存在不匹配（[#8440](https://redirect.github.com/CopilotKit/CopilotKit/pull/8440)）。
- **信息检索失败**：站内搜索无法命中核心概念页（[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)）。
- **框架选择体验差**：选 Vue + LangGraph 后页面内容不切换（[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)）。

**结论**：痛点集中且同源（文档质量），且全部已有修复在途——问题不在"是否有方案"，而在"方案落地速度"（见下节）。

---

## 8. 待处理积压

以下 OPEN PR 按积压时长排列，建议维护者优先处理：

| PR | 积压时长 | 提醒事项 |
|---|---|---|
| [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) | **25 天**（11-10 创建） | Python quickstart 修复，堆栈最底层，阻塞整条链路 |
| [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) / [#8433](https://redirect.github.com/CopilotKit/CopilotKit/pull/8433) / [#8434](https://redirect.github.com/CopilotKit/CopilotKit/pull/8434) | **18 天**（11-17 创建） | ⚠️ **#8434 含安全修复却排在堆栈第 3 层**，安全内容与文档改动捆绑，评审节奏可能拖慢安全修复落地，建议考虑将其拆出独立合并 |
| [#8435](https://redirect.github.com/CopilotKit/CopilotKit/pull/8435) ~ [#8440](https://redirect.github.com/CopilotKit/CopilotKit/pull/8440) / [#8451](https://redirect.github.com/CopilotKit/CopilotKit/pull/8451) | 18 天 | 文档堆栈主体，体量大（单 PR 覆盖数百页），评审成本高 |
| [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) / [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) | 16 天 | 堆栈顶部（含预览 PR），受底部阻塞属预期，暂非风险 |
| [#8619](https://redirect.github.com/CopilotKit/CopilotKit/pull/8619) | 3 天 | 社区贡献，正常评审周期内 |
| [#8658](https://redirect.github.com/CopilotKit/CopilotKit/pull/8658) | 1 天 | 社区贡献，正常评审周期内 |

**Issue 积压**：今日零更新，无法刷新存量 Issue 状态。建议次日关注 Issue 通道是否恢复活动，以判断今日静默是周末效应还是社区参与度变化。

---

*数据来源：GitHub API（2026-12-05 抓取）。注：本期 40 条 PR 更新中仅展示 20 条；PR 评论数据缺失，热度分析基于更新时间与工程规模推断。*

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*