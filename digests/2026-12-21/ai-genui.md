# 生成式 UI 生态日报 2026-12-21

> Issues: 11 | PRs: 49 | 覆盖项目: 4 个 | 生成时间: 2026-12-21 04:41 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析 · 2026-12-21

**覆盖项目**：a2ui / OpenUI (thesysdev) / json-render (vercel-labs) / CopilotKit
**数据窗口**：过去 24 小时（GitHub Issues / PRs / Releases）

---

## 1. 生态全景

生成式 UI 生态在 2026 年末呈现**“成熟化整备期”**的典型特征：四个头部项目同日合计 49 条 PR 动态、11 条 Issue 动态，底层投入依然旺盛，但**全部零发版、PR 落地率仅约 20%**——大量工作在途而非交付。工作重心正从功能堆叠转向**契约硬化**：流式一致性、规范可验证性、模型输出安全成为跨项目共同议题。路线出现明显分化：OpenUI / json-render / CopilotKit 三家向多端与多框架扩张，而 a2ui 选择收缩生态、聚焦核心协议并冲刺 v1.0。**审查吞吐与发版节奏是当前全生态的共性瓶颈。**

---

## 2. 各项目活跃度对比

| 项目 | Issue 更新/新增/关闭 | PR 更新 | PR 合并/关闭 | PR 待合并 | Release | PR 落地率 |
|---|---|---|---|---|---|---|
| [a2ui](https://github.com/a2ui-project/a2ui) | 2 / 0 / 0 | 7 | 0 | 7（5 个 needs-triage） | 0 | 0% |
| [OpenUI](https://github.com/thesysdev/openui) | 3 / 1 / 0 | 10 | 4 | 6 | 0 | 40% |
| [json-render](https://github.com/vercel-labs/json-render) | 3 / 0 / 3 | 12 | 6 | 6 | 0 | 50% |
| [CopilotKit](https://github.com/CopilotKit/CopilotKit) | 3 / 0 / 1 | 20 | 0 | 20 | 0 | 0% |
| **合计** | **11 / 1 / 4** | **49** | **10** | **39** | **0** | **~20%** |

*注：① a2ui 两条 Issue 为既有条目活跃更新（#4627、#4915）；② OpenUI PR 数据口径未区分 merged 与 closed-without-merge。*

**关键读数**：
- 呈现两种截然不同的形态：**“高交付”**（json-render 单日 6 PR 落地 + 3 个长期 Issue 关闭，且零新 Bug）与**“高提交零吞吐”**（CopilotKit 20 个 PR 活跃更新、0 合并；a2ui 7 个 PR 待审、0 合并）。
- 唯一新增 Issue 是 OpenUI 的 DatePicker 必填校验阻断 Bug（#2033）；唯一正向 Issue 净变化来自 json-render（含悬置近 7 个月的 #297 关闭）。
- 合并延迟已在量化层面积累：CopilotKit 文档栈 PR 滞留最长达 41 天，OpenUI 大型 PR 待审 14 天（#1864）。

---

## 3. 共同关注的功能方向

**① 流式渲染：体验与正确性的双线战场（a2ui、OpenUI）**
- a2ui [#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627)（P2，5 评论）：模型将 `root` 置于流末尾导致用户全程面对空白界面，被社区标记为 `inference-latency` 感知延迟问题；修复思路是让 prompt 契约**主动约束模型输出顺序**（PR #4927 同日提交）。
- OpenUI [#2029](https://redirect.github.com/thesysdev/openui/issues/2029)：lang-core 1.3.1 流式解析与全文批量解析存在 40/1.6M（约 0.0025%）偏差，直接违反 spec §4 "streaming equals parsing"，波及正在做原生移植的重度用户，暂无 fix PR。
- **诉求本质**：流式是生成式 UI 的核心卖点，社区正同时检验其两面——首屏可见性（感知延迟）与语义一致性（流式 = 批量）。

**② 跨渲染器 / 跨端一致性（json-render、CopilotKit、OpenUI）**
- json-render：四大框架 server materializer 统一转发元素信息（#624），react-native / react-pdf 补齐 functions/directives 与 repeat 过滤（#620/#622）。
- CopilotKit [#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821)：破坏性重构，将 MCP Apps host 下沉至 core，React / Vue / Angular 三框架共用一套集成。
- OpenUI [#1864](https://redirect.github.com/thesysdev/openui/pull/1864)：SwiftUI 示例与 Jetpack Compose 形成对偶，Apple 生态升为一等公民。
- **诉求本质**：spec 的价值主张是“一次生成、多端消费”，任何渲染端行为不一致都在破坏这一契约。

**③ 表单与日期类数据正确性（a2ui、OpenUI）**
- a2ui [#4915](https://redirect.github.com/a2ui-project/a2ui/issues/4915)：DateTimeInput 修改时间后 UTC 偏移**静默丢失**（已有修复 PR #4920）。
- OpenUI [#2033](https://redirect.github.com/thesysdev/openui/issues/2033)（今日新增）：DatePicker 必填校验完全失效，根因是 `isEmpty()` 将 Date 实例误判为空（暂无修复）；另 [#1939](https://redirect.github.com/thesysdev/openui/issues/1939) FormatDate 对 date-only 值静默补零点（PR #2027 待合并）。
- **诉求本质**：“所见即所验”——界面正常但底层数据已错的静默损坏，是表单密集型企业应用采用生成式 UI 的最大心理障碍。

**④ 安全加固与模型输出防护（CopilotKit、OpenUI、json-render）**
- CopilotKit：6 个 PR 集中清偿 Aikido critical CVE（undici / grpcio / litellm）+ showcase 全面 fail-closed 鉴权。
- OpenUI [#2028](https://redirect.github.com/thesysdev/openui/issues/2028)：CLI OAuth 回环回调三处加固缺口（监听绑定 / state 校验 / HTML 转义），已标 `needs-triage`。
- json-render [#648](https://redirect.github.com/vercel-labs/json-render/pull/648)：spec 常来自模型输出，width / height / count 等数值属性**缺少上限校验属安全风险**，强制上限检查 PR 评审中。
- **诉求本质**：LLM 输出正被当作不可信输入对待——防护边界从“信任模型”转向“验证模型产物”。

**⑤ 文档与规范的工程化治理（全部四家）**
- a2ui：陈旧标识符 lint denylist（#4924）+ v1.0 蓝图对齐（#4926）；CopilotKit：7 层文档栈 8 个 PR 系统性重建，#8807 指出架构文档与代码偏差会 "silently mislead"；OpenUI：Dashboards 文档重写（#2012）+ 示例可信度提升（#1997）；json-render：公共包依赖与文档交付自动化检查（#645）。
- **诉求本质**：文档不再只是给人读的——它同时是 agent 的上下文，准确性被升维为机器可消费的契约质量。

---

## 4. 差异化定位分析

| 维度 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| **生态层次** | 协议 / 规范层 | 产品 / 平台层 | 渲染基础设施层 | 应用框架层 |
| **技术路线** | spec-first；用 prompt 契约约束模型输出顺序 | intelligent-ui + lang-core 解析器 + Cloud 网关 | 单一 JSON spec 驱动多目标渲染（4 框架 + RN / PDF / Satori） | React / Vue / Angular 集成 + 对齐 MCP 标准协议 |
| **目标用户** | 依赖协议契约构建 Agent 前端的开发者 | 企业应用开发者 + 跨语言移植者 | 生产级 server 渲染用户（已有弃自研 walker 的迁移案例） | 已有技术栈接入 AI 的企业团队 |
| **当前战略动作** | v1.0 收敛；砍 Flutter / Python SDK / 废弃 MIME，**收缩聚焦** | **扩张**：Dashboards 新范式 + Swift / Compose 多端 + 商业化（Gateway） | **扩张**：spatial / visualization / presentation 三个新包 | 破坏性重构统一三框架 + 安全合规清偿 |

**核心观察——扩张与收缩的路线分化**：a2ui 是四家中唯一在“做减法”的项目（denylist 移除 Python agent SDK API、停用 Flutter 包），其余三家均在扩大端与框架覆盖。这反映生态层次差异：**协议层的价值在窄而稳**（规范收敛、API 表面收紧、防回归），**框架 / 产品层的价值在宽而全**（多端覆盖、多集成、多场景）。

**生态互操作萌芽**：CopilotKit 文档栈中出现 a2ui 后端注入指南（PR #8354），协议层与框架层开始相互集成，“协议—框架”分层结构正在成形。

---

## 5. 社区热度与成熟度

| 项目 | 社区参与结构 | 维护响应 | 交付吞吐 | 阶段判断 |
|---|---|---|---|---|
| **json-render** | 双外部主力（lahfir 交付 + ARK3r 一次性提交 6 PR 含 4 个新包）+ 生产用户现身背书 | 快：当日合并、当 Issue 闭环 | 🟢 最高（50% 落地率，0 新 Bug） | 能力扩张加速期，唯一健康度 🟢 |
| **a2ui** | 核心维护者 + 社区修复者混合（约 6 人） | 快：Issue 当日 / 次日获得修复 PR | 低（0 合并），但管道含金量高 | **v1.0 规范收敛期** |
| **OpenUI** | **外部贡献者占绝大多数**，报告质量极高（1.6M 状态差分测试、逐行 OAuth 审计） | 慢：3 条 Issue 0 回应 0 关闭，review 延迟 11–14 天 | 中（40% 落地率，偏文档与质量侧） | 产品化快速迭代期，“社区热 vs 维护冷”失衡 |
| **CopilotKit** | 活跃度几乎全由内部团队支撑，外部互动寡淡（👍 全为 0） | 慢：PR 最长滞留 41 天 | 低（0 合并，20 PR 在途） | 企业化整备期，在途工作量持续堆积 |

**成熟度梯度**：CopilotKit 版本历史最深（react-core 1.93.1 / Python 0.1.97），已过大规模采用阶段，正经历破坏性重构与安全清偿；json-render（0.24.0）已获生产采用证据；a2ui 处于 v1.0 前夜；OpenUI lang-core（1.3.1）的 spec 承诺正经受重度用户压力测试。

**一句话画像**：社区动能最强是 OpenUI，交付最健康是 json-render，响应最快是 a2ui，体量与工程化程度最高但当前最拥堵的是 CopilotKit。

---

## 6. 值得关注的趋势信号

1. **流式一致性正从卖点变为验收标准。** a2ui 在 prompt 契约层强制语句顺序，OpenUI 的 spec §4 被用户以百万级差分测试检验。→ 选型时将“流式 = 批量解析”与首屏渲染策略写入 POC 验收用例。
2. **规范治理全面机械化。** lint denylist、自动化包规范检查、一致性套件正在取代“spec 文档存在”的口头承诺。→ 评估项目时看它有无机械化合规工具链，而非仅看文档完备度。
3. **“提交—审查”剪刀差是全生态瓶颈。** 49 条 PR 动态仅 10 条落地；AI 辅助编码放大了提交侧产能，审查成为新约束。→ 贡献小颗粒 PR；跟踪依赖修复时区分“已合并”与“已发版”。
4. **合并 ≠ 交付。** 四项目全部零 Release，json-render 三个用户明确等待的修复（含悬置 7 个月的 zod 锁死）已合入但用户仍无法升级。→ 生产依赖锁定前考察项目的发版节奏。
5. **模型输出按不可信输入处理。** 数值上限校验、fail-closed 鉴权、OAuth 加固同时出现。→ 自建生成式 UI 管道时，在渲染边界前加独立校验层。
6. **多端路线分化。** 扩张派（OpenUI / json-render / CopilotKit）vs 收缩派（a2ui），协议求窄稳、框架求宽全。→ 按自身多端需求匹配项目当前路线，避免押注与路线相悖的能力。
7. **MCP 成为集成公约数。** CopilotKit 深度绑定 `@modelcontextprotocol/ext-apps` 并统一三框架 host；生成式 UI 与 MCP 工具生态的融合是下阶段的确定性方向。→ 关注 MCP 兼容性而非单一框架绑定。
8. **文档升维为 agent 上下文。** “文档错误会 silently mislead”（CopilotKit #8807）、AI 参与贡献的透明化披露（OpenUI #2025）表明：文档准确性直接影响 AI 辅助开发质量，正在成为新的社区规范。→ 内部文档同步纳入质量门禁。

---

**选型速查**：追求交付确定性与渲染一致性 → json-render；需要多端原生覆盖并容忍响应延迟 → OpenUI；押注协议稳定性、可等 v1.0 → a2ui；已确定 React / Vue / Angular 技术栈的企业 → CopilotKit（建议等 #8821 重构与安全清偿落地后再做版本升级决策）。

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报 · 2026-12-21

> 仓库：[a2ui-project/a2ui](https://github.com/a2ui-project/a2ui) | 数据窗口：过去 24 小时 | 数据源：GitHub Issues / PRs / Releases

---

## 1. 今日速览

- 过去 24 小时项目保持稳定活跃：Issue 更新 2 条（均为新开/活跃，关闭 0），PR 更新 7 条（全部待合并，合并/关闭 0），无新版本发布，共有约 6 位不同贡献者/报告者参与。
- 今日最大亮点：核心议题 [#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627)（Express 流式渲染顺序问题）在同日获得针对性实现 PR [#4927](https://redirect.github.com/a2ui-project/a2ui/pull/4927)，“Issue → 契约设计 → 修复落地”闭环响应速度体现了健康的维护节奏。
- 核心贡献者 Gravirei 延续治理节奏，近两日集中提交 5 个 PR，覆盖 v1.0 规范对齐、破坏性 API 清理、CI 防回归与文档标准化，显示项目正进入 **v1.0 规范收敛期**。
- 需要关注的隐忧：合并吞吐量今日为零，7 个待审 PR（其中 5 个标记 `needs-triage`）对审查容量形成一定压力。

---

## 2. 版本发布

过去 24 小时无新版本发布，仓库无活跃 Release 记录。注意 PR [#4925](https://redirect.github.com/a2ui-project/a2ui/pull/4925) 含破坏性变更（详见第 3 节），可能预示下一个小版本。

---

## 3. 项目进展

今日无 PR 合并或关闭，但待合并管道内容扎实。**若 7 个 PR 全部落地，将直接解决 5 个 Issue（#4627、#4915、#4811、#4809、#4806）**：

| PR | 主题 | 关联 Issue | 状态 |
|---|---|---|---|
| [#4927](https://redirect.github.com/a2ui-project/a2ui/pull/4927) | Express prompt 新增自顶向下语句顺序规则 | [#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627) | 待审（今日提交） |
| [#4920](https://redirect.github.com/a2ui-project/a2ui/pull/4920) | 修复 DateTimeInput 修改时间后丢失 UTC 偏移 | [#4915](https://redirect.github.com/a2ui-project/a2ui/issues/4915) | 待审（12-19 提交） |
| [#4926](https://redirect.github.com/a2ui-project/a2ui/pull/4926) | 蓝图对齐 v1.0 规范越界 `@index` 错误语义 | — | needs-triage |
| [#4925](https://redirect.github.com/a2ui-project/a2ui/pull/4925) | **[破坏性]** 移除 `@a2ui/angular` 未使用导出 | — | needs-triage |
| [#4924](https://redirect.github.com/a2ui-project/a2ui/pull/4924) | 新增陈旧文档引用 lint 检查 | [#4811](https://redirect.github.com/a2ui-project/a2ui/issues/4811) | needs-triage |
| [#4923](https://redirect.github.com/a2ui-project/a2ui/pull/4923) | 统一 A2UI Composer URL | [#4809](https://redirect.github.com/a2ui-project/a2ui/issues/4809) | needs-triage |
| [#4922](https://redirect.github.com/a2ui-project/a2ui/pull/4922) | 文档页输出 TechArticle JSON-LD | [#4806](https://redirect.github.com/a2ui-project/a2ui/issues/4806) | needs-triage |

**关键进展解读：**

- **流式渲染契约强化（[#4927](https://redirect.github.com/a2ui-project/a2ui/pull/4927)）**：为 Express prompt 契约添加 catalog 无关的 Rule 1 语句顺序规则，并修正原 Rule 1 中 `header` 先于 `root` 展示的示例，从源头约束模型必须先输出 `root`，解锁增量流式渲染。PR 附带完整的架构与契约简报（Architecture & Contract Brief），是今日含金量最高的进展。
- **数据正确性修复（[#4920](https://redirect.github.com/a2ui-project/a2ui/pull/4920)）**：修复 `DateTimeInput` 在日期时间组合模式与纯时间模式下修改时间后绑定值丢失 UTC 偏移的问题，来自社区贡献者 dante01yoon。
- **v1.0 规范治理（Gravirei 系列，5 个 PR）**：规范一致性（#4926）、API 表面清理（#4925）、CI 防回归（#4924）、文档与站点标准化（#4923、#4922）。其中 #4924 引入零依赖的陈旧标识符 lint，将已移除的 Python agent SDK API、废弃 MIME 类型 `application/json+a2ui`、停用 Flutter 包纳入 denylist——传递出**收紧 SDK 表面积、聚焦核心协议**的明确信号。

整体评估：虽然今日无合并动作，但管道一旦消化完毕，项目将在“核心流式体验 + 1 个用户可见 Bug + 一批文档/工程治理项”三条线同时向前推进，实际进展幅度可观。

---

## 4. 社区热点

1. **[#4627] [FEATURE] Express prompt 无语句顺序规则导致流末尾才渲染（5 条评论，今日更新）**
   链接：[a2ui-project/a2ui Issue #4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627)
   本期讨论热度最高的 Issue（P2，component: agent sdk）。用户 mogera551 于 12-05 提出：Express 流读取器在读到 `root` 之前不渲染任何内容（`compiler.ts` L952-L956），若模型将 `root` 定义置于流末尾，用户将长时间面对空白界面直至响应结束。该 Issue 同时带有 `inference-latency`、`coding-agent-working` 标签，说明社区将其视为**“感知延迟”问题**——对面向 AI Agent 的 UI 协议而言，这直接影响产品第一印象。5 条评论的讨论已转化为今日落地的 PR #4927。

2. **[#4915] [web_core] DateTimeInput 修改时间丢失 UTC 偏移（2 条评论，12-20 更新）**
   链接：[a2ui-project/a2ui Issue #4915](https://redirect.github.com/a2ui-project/a2ui/issues/4915)
   用户 VadimBig 报告 `handleTimeChange` 以 `${date}T${time}:00` 重建值导致偏移静默丢失，涉及时区敏感场景的数据完整性。社区成员 dante01yoon 已提交修复 PR #4920，属“用户报障 → 社区修复”的良性互动样本。

---

## 5. Bug 与稳定性

本期无崩溃、回归类报告。按严重程度排列：

| 级别 | 问题 | 影响 | 修复状态 |
|---|---|---|---|
| 中 | [#4915](https://redirect.github.com/a2ui-project/a2ui/issues/4915) DateTimeInput 修改时间丢失 UTC 偏移 | 时区敏感应用中**数据静默损坏**，界面表现正常但底层值已错 | ✅ 已有修复 PR [#4920](https://redirect.github.com/a2ui-project/a2ui/pull/4920)，待审查 |
| 中（体验类） | [#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627) 流式响应 `root` 后置导致全程空白渲染 | 端侧无增量渲染，被终端用户感知为“卡死/高延迟” | ✅ 已有实现 PR [#4927](https://redirect.github.com/a2ui-project/a2ui/pull/4927)，待审查 |

两个问题均已挂起修复 PR，稳定性风险可控。鉴于 #4915 涉及数据正确性，建议维护者优先排期 #4920 的审查。

---

## 6. 功能请求与路线图信号

- **流式增量渲染契约强化（#4627 → [#4927](https://redirect.github.com/a2ui-project/a2ui/pull/4927)）**：已进入实现阶段，落地概率高，预计纳入下一版本。这属于 Express 格式规范的实质演进，后续需关注 prompt 生成器与一致性测试套件的同步更新。
- **v1.0 规范收敛冲刺**：[#4926](https://redirect.github.com/a2ui-project/a2ui/pull/4926) 将 `a2ui_core` 蓝图与 v1.0 协议/一致性套件对齐（修正越界 `@index` 的 per-phase 错误语义描述），配合 #4924 的陈旧引用 lint，显示“文档-实现-测试”三位一体的对齐工作正在进行。
- **破坏性变更信号（[#4925](https://redirect.github.com/a2ui-project/a2ui/pull/4925)）**：`refactor(angular)!` 移除 `@a2ui/angular` 中的临时类型别名 `AnyDuringSchemaAlignment` 与无调用方工具函数 `getNormalizedPath`，属 semver 破坏性变更，通常预示一个 major/minor 版本临近，下游使用者需预留迁移窗口。
- **生态收缩信号**：#4924 denylist 覆盖已移除的 Python agent SDK API、废弃 `application/json+a2ui` MIME 类型与停用 Flutter 包，表明路线图倾向于聚焦核心协议与 Web 端，减少多端维护负担。
- **官方站点成熟化**：[#4922](https://redirect.github.com/a2ui-project/a2ui/pull/4922)（TechArticle JSON-LD，改进搜索收录与日期识别）与 [#4923](https://redirect.github.com/a2ui-project/a2ui/pull/4923)（Composer URL 三处不一致 → 统一）反映 a2ui.org 进入 SEO 与品牌一致性打磨期。

---

## 7. 用户反馈摘要

- **流式“空白期”是真实痛点（#4627）**：用户在真实 Agent 场景中遇到“模型把 `root` 放在回答末尾则全程无渲染”，5 条评论的讨论热度表明增量渲染的可见性直接关系到社区对 a2ui 流式能力的信任。诉求本质是：**协议契约应主动约束模型输出顺序，而非让渲染器被动等待**。
- **时区数据静默丢失引发隐忧（#4915）**：用户明确指出值从 `2026-10-03T03:30:00Z` 变为无偏移形式——这类“界面看着正常、底层数据已错”的隐性 Bug 对表单类基础组件的采用决策影响较大。
- **正面信号**：两个 Issue 均在 0-2 天内获得修复 PR（#4915 报障后 1 天内由社区成员提交修复，#4627 获维护者同日响应并附架构简报），响应速度与讨论质量构成用户正向感知。
- *注：本期数据未包含评论原文，以上提炼自 Issue 描述、标签与关联 PR 摘要。*

---

## 8. 待处理积压

- **审查积压（优先级最高）**：7 个 PR 全部待合并，其中 5 个标记 `needs-triage`（#4922-#4926），最早的 #4920 已等待约 2 天。审查吞吐量是当前最需关注的瓶颈，建议优先处理含破坏性变更的 [#4925](https://redirect.github.com/a2ui-project/a2ui/pull/4925) 与数据正确性修复 [#4920](https://redirect.github.com/a2ui-project/a2ui/pull/4920)。
- **[#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627)（P2，已挂起 16 天）**：虽有 PR #4927 响应，但 Issue 仍为 OPEN 且带 `status: first-line-handled` 标签，建议在 PR 合并后及时关闭并同步状态，避免状态残留。
- **[#4915](https://redirect.github.com/a2ui-project/a2ui/issues/4915)（12-19 创建，标记 `needs-triage`）**：修复已就绪，建议尽快 triage 并推进合并验证。
- **间接挂起 Issue**：[#4806](https://redirect.github.com/a2ui-project/a2ui/issues/4806)、[#4809](https://redirect.github.com/a2ui-project/a2ui/issues/4809)、[#4811](https://redirect.github.com/a2ui-project/a2ui/issues/4811) 的关闭依赖对应 PR（#4922/#4923/#4924）的落地节奏，建议合并时使用 Fixes 关键字自动关联关闭。

---

**健康度小结**：Issue 响应闭环速度快（同日/次日出修复）、贡献者结构多元（核心维护者 + 社区修复者）、路线图信号清晰（v1.0 收敛 + 生态聚焦）；当前唯一短板是**合并吞吐与 triage 速度**，7 个待审 PR 中 5 个尚未分诊，建议维护者在节前集中处理一轮审查。

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目日报

**仓库：** [thesysdev/openui](https://github.com/thesysdev/openui) | **报告日期：** 2026-12-21

---

## 一、今日速览

过去 24 小时项目整体活跃度**中等偏活跃**：共 13 项动态（3 条 Issue 更新 + 10 条 PR 更新），无新版本发布。Issue 侧全部为新增/活跃（3 开 0 关），其中今日新增 1 条核心组件 Bug（DatePicker 必填校验失效）；PR 侧 6 条待合并、4 条已合并/关闭。工作重心集中在三条线：**intelligent-ui 质量修复**（#1953、#2027）、**lang-core 正确性与健壮性**（#2025、#2029）、**文档与示例体系重建**（#2031、#2012、#1997）。社区外部贡献者占绝大多数，且 Bug 报告质量很高（附复现步骤、spec 引用、差分测试数据），是项目健康的积极信号；但 3 条 Issue 均无维护者回应、0 条关闭，响应侧略显滞后。

---

## 二、版本发布

本日无新版本发布。最近的 lang-core 1.3.1 相关问题（[#2029](https://redirect.github.com/thesysdev/openui/issues/2029)）仍在 open 状态，暂无修复版信号。

---

## 三、项目进展

过去 24 小时共处理（合并/关闭）4 条 PR，以文档、示例、测试和运营页面为主：

| PR | 内容 | 意义 |
|---|---|---|
| [#1912](https://redirect.github.com/thesysdev/openui/pull/1912)（今日关闭） | CLI 包管理器检测与参数解析的单元测试，Refs [#554](https://redirect.github.com/thesysdev/openui/issues/554) | 沿用现有 `node --test` 而非引入 Vitest，CLI 测试覆盖补齐；从 12-10 等待 11 天后落地，review 延迟偏长 |
| [#2012](https://redirect.github.com/thesysdev/openui/pull/2012) | Dashboards 文档大改：更短的 Overview/Quick Start、最佳实践、数据工具、tools()-first agent 配置 | 文档叙事对齐"agent 提需求 → 仪表盘模型自动生成查询/布局/过滤"的新范式 |
| [#1997](https://redirect.github.com/thesysdev/openui/pull/1997) | assistant-ui 示例展示真实聊天错误信息、接入 dashboards 最佳实践、切换实时行情数据 | 示例质量与可信度提升 |
| [#2030](https://redirect.github.com/thesysdev/openui/pull/2030) | "Burn the Chat" banner 倒计时（两个 Pacific 截止时间切换 Vote/See builds） | 社区活动/运营支持 |

**进展评估：** 本轮关闭的 PR 属于质量与生态建设，核心功能演进更多体现在仍在开放的 6 条 PR 中（intelligent-ui QA 修复、lang-core 容错、FormatDate 修复、SwiftUI 示例、Cloud 文档重建、模板依赖自动更新）。整体推进幅度**中等，偏质量与文档侧**。

---

## 四、社区热点

过去 24 小时 Issue/PR 评论数均为 0 或缺失，**无评论驱动的讨论热度**，以下热点基于新增性与内容重要性排序：

- **[Issue #2033](https://redirect.github.com/thesysdev/openui/issues/2033)（今日新增）** — DatePicker 必填校验完全失效，用户可见的阻断性 Bug，预计将持续吸引关注。诉求：表单校验逻辑与渲染状态严重脱节。
- **[PR #2025](https://redirect.github.com/thesysdev/openui/pull/2025)** — 贡献者明确披露 AI 参与流程（自建工具链 + Claude Code 写代码 + 人工逐项审查），社区对 AI 辅助贡献的**透明化实践**值得关注。
- **[PR #1864](https://redirect.github.com/thesysdev/openui/pull/1864)** — SwiftUI + Next.js 全平台示例（iPhone / 原生 Mac），是 Jetpack Compose 示例的孪生项目，多平台扩张信号。
- **[PR #1953](https://redirect.github.com/thesysdev/openui/pull/1953)** — QA 修复集横跨 5 个包（intelligent-ui、lang-core、react-lang、react-components、channels），体量大、待审时间长。

**背后诉求分析：** #2029 的报告者为做原生移植构建了 1.6M 状态的差分测试框架——存在依赖 spec 硬承诺的重度生态用户；#2028 的报告者逐行审计 CLI OAuth 代码——存在安全敏感型用户群体。

---

## 五、Bug 与稳定性

今日报告/活跃的 Bug 共 3 条，**均无对应 fix PR**：

| 严重度 | Issue | 问题 | Fix PR |
|---|---|---|---|
| 🔴 高 | [#2033](https://redirect.github.com/thesysdev/openui/issues/2033) | DatePicker（single 模式 + `required: true`）选完日期后表单仍报 "This field is required"，提交动作不触发。根因指向 `isEmpty()` 将 Date 实例误判为空对象 | ❌ 暂无 |
| 🔴 高 | [#2029](https://redirect.github.com/thesysdev/openui/issues/2029) | lang-core 1.3.1 流式解析在 `end()` 后的结果与全文批量解析不一致（1.6M 回放状态中出现 40 个程序，约 0.0025%），直接违反 spec §4 "streaming equals parsing" | ❌ 暂无（[#2025](https://redirect.github.com/thesysdev/openui/pull/2025) 修复的是嵌套语句 RangeError，属另一问题） |
| 🟡 中 | [#2028](https://redirect.github.com/thesysdev/openui/issues/2028) | CLI OAuth 回环回调三处加固缺口：`server.listen` 未绑定 127.0.0.1（绑到 `::`）、state 校验缺失、HTML 未转义。实际可利用性有限，但属安全合规缺口，已打 `needs-triage` 标签 | ❌ 暂无 |

**补充：** 既有 Bug [#1939](https://redirect.github.com/thesysdev/openui/issues/1939)（FormatDate 对 date-only 值静默补零点）已有修复 PR [#2027](https://redirect.github.com/thesysdev/openui/pull/2027) 待合并。

排序依据：#2033 是核心组件的**完全功能性阻断**且用户可见；#2029 属低频边缘案例但动摇核心解析器的 spec 合规与生态信任；#2028 为安全加固类。

---

## 六、功能请求与路线图信号

结合 Issue 与 PR 走向，可识别以下路线图信号：

1. **多平台扩张（强信号）** — [PR #1864](https://redirect.github.com/thesysdev/openui/pull/1864) 引入 Swift Intelligent UI 库示例，与 Jetpack Compose 示例形成对偶，Apple 生态（iOS 17 / macOS 14）正成为一等公民目标。
2. **Cloud / 产品化（强信号）** — [PR #2031](https://redirect.github.com/thesysdev/openui/pull/2031) 重建 Gateway 页面（base URL 切换、模型卡片、Cloud 可靠性与审查、Activity 用量卡片），商业化叙事持续加码。
3. **Dashboards 新范式（中信号）** — [PR #2012](https://redirect.github.com/thesysdev/openui/pull/2012)（已关闭）确立"agent 提需求、模型出查询/布局/过滤"的产品理念，docs 与示例（#1997）已同步跟进。
4. **维护自动化（中信号）** — [PR #1988](https://redirect.github.com/thesysdev/openui/pull/1988) 由 `thesys-pr-creator[bot]` 自动刷新模板/示例依赖并通过免凭证验证契约，依赖更新流程成熟。
5. **CLI 安全加固（需求信号）** — [Issue #2028](https://redirect.github.com/thesysdev/openui/issues/2028) 提出的三处 OAuth 加固，工作量小、边界清晰，适合快速纳入。

**下一版本预测：** 若近期发版，[#1953](https://redirect.github.com/thesysdev/openui/pull/1953)（QA 修复集）、[#2025](https://redirect.github.com/thesysdev/openui/pull/2025)（嵌套语句容错）、[#2027](https://redirect.github.com/thesysdev/openui/pull/2027)（FormatDate 修复）等已就绪修复进入 release 的概率较高。

---

## 七、用户反馈摘要

过去 24 小时 Issue 评论数为 0，反馈主要来自 Issue 报告本身：

**用户痛点：**
- **"所见非所验"的表单失效**（[#2033](https://redirect.github.com/thesysdev/openui/issues/2033)）：控件上明明显示了所选日期，提交时却报必填错误——UI 状态与校验状态脱节，此类 Bug 对表单密集型企业应用伤害极大。
- **流式一致性承诺被打破**（[#2029](https://redirect.github.com/thesysdev/openui/issues/2029)）：报告者正在做 lang-core 的原生移植，依赖 spec §4 作为硬契约；40/1.6M 的偏差虽小，但直接动摇移植者的正确性验证基线。
- **安全审视需求**（[#2028](https://redirect.github.com/thesysdev/openui/issues/2028)）：用户对 CLI 本地 OAuth 回调服务器的绑定接口、state 校验、输出转义有明确的安全期望。

**典型使用场景：** 必填日期表单的企业应用、跨语言移植 lang-core、桌面环境下的 CLI OAuth 登录流、SwiftUI/Compose 原生客户端 + Next.js 后端的混合架构。

**满意度信号：** 无正面/负面评论数据；从报告质量（复现步骤、spec 引用、百万级差分测试）看，社区专业度与参与深度高，AI 辅助贡献的透明披露（#2025）亦显示贡献流程现代化。

---

## 八、待处理积压

以下条目建议维护者优先关注：

| 条目 | 状态 | 积压时长 | 关注理由 |
|---|---|---|---|
| [Issue #2028](https://redirect.github.com/thesysdev/openui/issues/2028) | 0 回应，`needs-triage` | 1 天 | 安全相关 + 已请求分诊，应最先处理 |
| [Issue #2029](https://redirect.github.com/thesysdev/openui/issues/2029) | 0 回应 | 1 天 | spec 合规问题，外部移植者受影响 |
| [Issue #2033](https://redirect.github.com/thesysdev/openui/issues/2033) | 0 回应 | 今日新增 | 用户可见的表单阻断，易积累负面反馈 |
| [PR #1864](https://redirect.github.com/thesysdev/openui/pull/1864) | 开放 | **14 天**（12-07 起） | 大型示例 PR，review 延迟最长 |
| [PR #1953](https://redirect.github.com/thesysdev/openui/pull/1953) | 开放 | 7 天（12-14 起） | 横跨 5 个包的 QA 修复集，阻塞面广 |
| [PR #1988](https://redirect.github.com/thesysdev/openuu/pull/1988) | 开放 | 5 天（bot 依赖更新） | 例行更新，可快速批量处理 |

**健康度提示：** 本窗口内 Issue 关闭数为 0、维护者评论为 0，而新增 Bug 报告持续流入；结合 #1912 的 11 天 review 周期与 #1864 的 14 天待审，**分流/triage 与 review 吞吐是当前最需补强的环节**。

---

> **数据说明：** ① PR 状态数据未区分"merged"与"closed without merge"，第三节按"已处理"口径统计；② 过去 24 小时窗口横跨 12-20 至 12-21，12-21 当天实际发生的更新为 Issue #2033 新增与 PR #1912 关闭；③ 评论数据缺失或为 0 的条目未纳入热度计算。

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render 项目动态日报
**日期：2026-12-21** | 数据来源：[vercel-labs/json-render](https://github.com/vercel-labs/json-render)

---

## 1. 今日速览

过去 24 小时项目共产生 **15 条动态**（3 条 Issue + 12 条 PR），呈现"高交付、零新噪"的健康态势。一方面，lahfir 的 6 个 PR（服务端元素信息契约、zod 依赖修复、Satori 选项透传、react-native/react-pdf 能力补齐）全部合并/关闭，并同步关闭了 3 个长期 Issue（含悬置近 7 个月的 [#297](https://redirect.github.com/vercel-labs/json-render/issues/297)）；另一方面，贡献者 ARK3r 的 6 个 PR（空间视图、可视化、演示三大新包 + 规范测试）今日仍在活跃更新，形成下一阶段的功能集群。**今日无新开 Issue、无新 Bug 报告**，但同样无新版本发布——已落地的修复尚待打包交付。

---

## 2. 版本发布

今日无新版本发布。

> ⚠️ 值得注意：[zod 4.4 兼容修复](https://redirect.github.com/vercel-labs/json-render/pull/607)、[ServerElementInfo 契约](https://redirect.github.com/vercel-labs/json-render/pull/623)等用户明确等待的改动已合入主干但未随版本发布，发版是当前最高优先的交付动作。

---

## 3. 项目进展

今日 6 个 PR 合并/关闭，3 个 Issue 同步关闭且与 PR 一一对应，可推断已完成交付。整体向前推进明显，属于**跨渲染器一致性与服务端能力补强**的一轮集中落地：

| PR | 内容 | 对应关闭 Issue |
|---|---|---|
| [#623](https://redirect.github.com/vercel-labs/json-render/pull/623) | core 新增 `ServerElementInfo` / `ServerComponentProps` 契约 | 关联 [#580](https://redirect.github.com/vercel-labs/json-render/issues/580) |
| [#624](https://redirect.github.com/vercel-labs/json-render/pull/624) | 四大框架（React/Solid/Svelte/Vue）server materializer 统一转发元素信息 | 关闭 [#580](https://redirect.github.com/vercel-labs/json-render/issues/580) |
| [#607](https://redirect.github.com/vercel-labs/json-render/pull/607) | zod 改为纯 peerDependency，消除双实例类型冲突 | 关闭 [#297](https://redirect.github.com/vercel-labs/json-render/issues/297) |
| [#639](https://redirect.github.com/vercel-labs/json-render/pull/639) | Satori 选项透传 + 导出 `buildTree` | 关闭 [#391](https://redirect.github.com/vercel-labs/json-render/issues/391) |
| [#620](https://redirect.github.com/vercel-labs/json-render/pull/620) | react-native 支持 functions/directives 及 repeat 可见性过滤 | — |
| [#622](https://redirect.github.com/vercel-labs/json-render/pull/622) | react-pdf 支持 computed functions 与自定义指令 | — |

**进展评估：**
- **服务端故事成型**：[#623](https://redirect.github.com/vercel-labs/json-render/pull/623) + [#624](https://redirect.github.com/vercel-labs/json-render/pull/624)（与 @​SomSamantray 合作）建立了核心契约，Server Components 现在能感知 spec 元素 key、类型与 repeat 索引，扫清了 [#580](https://redirect.github.com/vercel-labs/json-render/issues/580) 用户从自研 walker 迁移的最后一道障碍。
- **渲染器能力对齐**：functions/directives 支持补齐至 react-native 与 react-pdf，多目标渲染行为一致性显著提升。
- **依赖卫生修复**：[#607](https://redirect.github.com/vercel-labs/json-render/pull/607) 解决了 zod 双安装导致的 `_zod.version.minor` 类型错误，解锁 zod 4.4+ 升级路径。

---

## 4. 社区热点

今日无新增评论与新 Issue，热点集中在已完成闭环的诉求与进行中的大 PR：

- **[#580](https://redirect.github.com/vercel-labs/json-render/issues/580)（1 评论，今日关闭）**：ItalyPaleAle 表示 0.24.0 的 `@json-render/react/server` 已足够让他**丢弃自研 spec walker**，仅因 server component 无法识别渲染的元素而受阻——这是 #369 讨论的后续，反映了 server 渲染能力正被真实生产采用。
- **[#297](https://redirect.github.com/vercel-labs/json-render/issues/297)（2 👍，今日关闭）**：近期反应数最高的 Issue，solid 用户被 zod 版本锁死的痛点获多人认同。
- **ARK3r PR 系列（[#649](https://redirect.github.com/vercel-labs/json-render/pull/649)–[#652](https://redirect.github.com/vercel-labs/json-render/pull/652)）**：源自社区 Discussion "Spatial views, visualizations and presentations" 的提案落地，是社区讨论转化为代码的最大动作，今日仍在更新。
- **规范机械化**：[#645](https://redirect.github.com/vercel-labs/json-render/pull/645)、[#648](https://redirect.github.com/vercel-labs/json-render/pull/648) 将社区包 review 诉求（[#619](https://redirect.github.com/vercel-labs/json-render/issues/619) 清单，涉及 [#240](https://redirect.github.com/vercel-labs/json-render/issues/240)、[#181](https://redirect.github.com/vercel-labs/json-render/issues/181)）转为自动检查。

---

## 5. Bug 与稳定性

**今日新报告 Bug：0。** 已关闭的缺陷按严重程度排列（均有对应 fix PR 且已落地）：

1. **【高】zod 双实例类型冲突**（[Issue #297](https://redirect.github.com/vercel-labs/json-render/issues/297)）：`@json-render/core` 与 shadcn-svelte 同时声明 dependencies + peerDependencies，导致 zod 4.3.x 与用户侧 4.4+ 并存、触发 `_zod.version.minor` 类型错误；叠加 zod 4.3.x 自身 `z.record()` 崩溃 bug，用户被完全锁死。→ **已有 fix：[PR #607](https://redirect.github.com/vercel-labs/json-render/pull/607)（已关闭），待发版生效。**
2. **【中】react-native repeat 可见性求值顺序错误**：容器可见性在 repeat item 作用域建立前求值。→ **已修复：[PR #620](https://redirect.github.com/vercel-labs/json-render/pull/620)。**
3. **【中】react-native / react-pdf 缺失 `$computed` 与指令支持**：导致跨渲染器行为不一致。→ **已修复：[#620](https://redirect.github.com/vercel-labs/json-render/pull/620) / [#622](https://redirect.github.com/vercel-labs/json-render/pull/622)。**
4. **【低】Satori 选项不可透传**（[Issue #391](https://redirect.github.com/vercel-labs/json-render/issues/391)）。→ **已修复：[PR #639](https://redirect.github.com/vercel-labs/json-render/pull/639)。**

**安全相关待办**：[PR #648](https://redirect.github.com/vercel-labs/json-render/pull/648) 指出 catalog 中控制尺寸/重复次数的数值属性（width/height/count/rows 等）缺少上限校验，由于 spec 常来自模型输出，属**安全风险**，强制上限检查的 PR 目前开放中，建议优先评审。

---

## 6. 功能请求与路线图信号

当前 6 个开放 PR（均为 ARK3r 于 12-18 提出，今日仍活跃更新），指向清晰的下阶段路线图：

**核心功能集群——"空间 · 可视化 · 演示"**（源自同一 Discussion 提案，极可能构成下一个版本主题）：
- **[#649](https://redirect.github.com/vercel-labs/json-render/pull/649) `@json-render/spatial`**：可平移、可缩放的 `SpatialView` 视口（提案地图、大型图表场景）。
- **[#650](https://redirect.github.com/vercel-labs/json-render/pull/650) `SpatialRegion`**：grid/row/column/radial 自动布局 + 语义缩放 + 按 key 钉扎，解决逐坐标摆放不可扩展的问题。
- **[#651](https://redirect.github.com/vercel-labs/json-render/pull/651) `@json-render/visualization`**：`Graph`/`GraphNode`/`Timeline`，节点可承载 catalog 组件（组织架构图、路线图）。
- **[#652](https://redirect.github.com/vercel-labs/json-render/pull/652) `@json-render/presentation`**：`Scene` 顺序展示 + 持久舞台（演讲、引导式浏览）。

**工程规范集群**（对应 [#619](https://redirect.github.com/vercel-labs/json-render/issues/619) 清单）：
- **[#645](https://redirect.github.com/vercel-labs/json-render/pull/645)**：公共包依赖声明、文档交付、Tailwind 依赖检查自动化。
- **[#648](https://redirect.github.com/vercel-labs/json-render/pull/648)**：数值属性上限强制检查（安全加固）。

**纳入下一版本判断**：规范类 PR（#645/#648）为机械检查，落地阻力小、可能先合入；四个新功能包体量大，需分批评审。对 AI 智能体场景而言，#648 的模型输出防护与 #649–#652 的空间化渲染均是与"LLM 生成 spec 直接驱动 UI"高度相关的能力方向。

---

## 7. 用户反馈摘要

从 Issue 描述与评论中提炼的真实用户声音：

- **强烈迁移意愿（满意）**：[ItalyPaleAle（#580）](https://redirect.github.com/vercel-labs/json-render/issues/580) 愿意**放弃自研 spec walker** 全面转向 `@json-render/react/server`——说明 JSON spec 架构对生产用户有实质吸引力，但要求服务端信息完整性。
- **依赖锁死痛点（不满）**：[wulart（#297）](https://redirect.github.com/vercel-labs/json-render/issues/297) 被 zod 4.3.x 崩溃 bug 与类型版本检查双重锁死，2 👍 表明影响面不止一人；**注意：修复已合入但未发版，用户仍无法实际升级**。
- **真实使用场景涌现**：[individual11（#391）](https://redirect.github.com/vercel-labs/json-render/issues/391) 在 [tsquare](https://github.com/tsquare-js/tsquare) 中用 image 包把文本渲染为 SVG 线框图用于文档，需要 SVG 可选中文字等 Satori 高级选项——展示出"文本→文档图表"这一 AI 友好场景。
- **共性痛点**：① 依赖版本耦合（zod）；② 渲染选项不可透传（Satori）；③ 服务端上下文缺失。三者今日均已通过 PR 解决，**痛点清除效率是本期最大亮点**。

---

## 8. 待处理积压

- **发版积压（最高优先）**：[#297](https://redirect.github.com/vercel-labs/json-render/issues/297) 用户在等 release 才能真正升级 zod 4.4+，[Code #580](https://redirect.github.com/vercel-labs/json-render/pull/624) 的服务端能力也需版本载体触达用户。已合并改动无版本出口，是当前唯一的交付瓶颈。
- **评审压力集中**：6 个开放 PR 均集中在 ARK3r 一人且包含 **4 个全新包**（spatial/visualization/presentation + 规范测试），全部于 12-18 提交、今日仍更新，无 stale 风险，但建议拆分评审：先合机械性检查（[#645](https://redirect.github.com/vercel-labs/json-render/pull/645)、[#648](https://redirect.github.com/vercel-labs/json-render/pull/648)），再审功能包（[#649](https://redirect.github.com/vercel-labs/json-render/pull/649)–[#652](https://redirect.github.com/vercel-labs/json-render/pull/652)）。
- **关联项需确认状态**：[#619](https://redirect.github.com/vercel-labs/json-render/issues/619)（规范清单）、[#240](https://redirect.github.com/vercel-labs/json-render/issues/240)、[#181](https://redirect.github.com/vercel-labs/json-render/issues/181)（未声明依赖/Tailwind 问题）在今日数据中未见更新，维护者应确认其是否随规范测试 PR 推进或闭环。

---

**健康度总评**：🟢 良好——交付速率高（单日 6 PR 落地 + 3 长期 Issue 关闭）、零新 Bug、路线图信号清晰；唯一扣分项为**发布节奏滞后于合并节奏**，建议尽快打 tag 兑现 zod 兼容与服务端能力修复。

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目动态日报

**项目**: [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | **日期**: 2026-12-21
**数据窗口**: 过去 24 小时 | Issues: 3 条更新（2 活跃 / 1 关闭）| PRs: 20 条更新（20 开放 / 0 合并）| Releases: 0

---

## 1. 今日速览

项目处于**高提交、低吞吐**状态：过去 24 小时内 20 个 PR 活跃更新（含今日新增 2 个），但合并数为 0，大量工作处于待审查状态。工作重心呈三条主线：**安全加固**（6 个 PR 集中清偿 Aikido critical 依赖告警与 showcase 鉴权硬化）、**MCP Apps 架构整合**（破坏性重构 #8821 推进中 + 新能力 #8884）、**文档体系大规模重建**（tylerslaton 的多 PR 文档栈持续更新）。Issues 侧相对平静，长期悬置的 Node 20 ESM 构建问题 #6817 终于关闭，是一个积极信号。整体活跃度评估：**提交侧旺盛，审查侧存在明显瓶颈**。

---

## 2. 版本发布

本报告期内无新版本发布。

---

## 3. 项目进展

今日无 PR 合入，进展主要体现在开放 PR 的推进与一条长期 Issue 的关闭：

- **[Issue #6817 关闭](https://redirect.github.com/CopilotKit/CopilotKit/issues/6817)** — 历时约 111 天（2026-09-01 开至 2026-12-20）的 Node 20 `ERR_REQUIRE_ESM` 构建失败问题终于关闭，为升级 Node 20 的用户扫清障碍。
- **[#8821（今日更新）](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821)** — `refactor(core)!` 破坏性重构：将共享 MCP Apps host 移入 core，使 React / Vue / Angular 共用一套与 `@modelcontextprotocol/ext-apps` 的集成，并移除独立渲染包。这是本周期最重要的架构级变更，尚未落地。
- **[#8884（今日新增）](https://redirect.github.com/CopilotKit/CopilotKit/pull/8884)** — 为 MCP Apps 新增 host 确认式文件下载能力（`ui/download-file`），在共享渲染器中实现并启用 Angular 独立默认值，三大框架统一走同一 handler。
- **[#8883（今日新增）](https://redirect.github.com/CopilotKit/CopilotKit/pull/8883)** — 修复 `@copilotkit/shared` 与 `react-core`（1.93.1）声明文件非确定性输出导致的 declaration chunk hash 漂移，启用 `dts.build` 确定性发射，改善构建可复现性。
- **[#8840](https://redirect.github.com/CopilotKit/CopilotKit/pull/8840)** — showcase 的 Spring AI 集成从 EOL 的 Spring Boot 3.5.16 / Spring 6.2 升级至 Spring Boot 4.2 / Spring Framework 7.1 / Spring AI 2.1，并接入 Maven Central 上的现行 AG-UI Java SDK。

**整体评估**：主干功能（MCP Apps 统一化）向前推进但未落地；安全与文档类工作量大、合入率为零，项目"在途工作量"持续累积。

---

## 4. 社区热点

| 条目 | 互动 | 说明 |
|---|---|---|
| [Issue #6817](https://redirect.github.com/CopilotKit/CopilotKit/issues/6817)（已关闭） | 5 评论 | 今日讨论最多的条目。Node 20 构建失败，用户反复追问 workaround 与官方修复计划，诉求集中于**环境升级路径的兼容性**。 |
| [Issue #8697](https://redirect.github.com/CopilotKit/CopilotKit/issues/8697) | 2 评论 | `npm exec --package` 方式启动 migrate 失败，用户环境锁定在 1.91.0（react-core / react-ui / runtime），反映**锁定旧版本的集成用户**对 CLI 可靠性的诉求。 |
| [Issue #8807](https://redirect.github.com/CopilotKit/CopilotKit/issues/8807) | 1 评论 | 指出 `.claude/docs/architecture.md` 与当前 v1/v2 代码布局存在 4 处事实性偏差，会"静默误导"读者，诉求是**架构文档与代码演进同步**。 |

PR 侧的热点并非外部讨论（20 个 PR 的 👍 均为 0，外部互动寡淡），而是**内部团队驱动的两个工作集群**：tylerslaton 的 8 个文档栈 PR（#8309 / #8354 / #8382 / #8432 / #8456 / #8483 / #8486）与 dustywusty + jpr5 的 7 个安全/CI PR（#8875–#8882）。社区参与度偏低，项目活跃度主要靠核心团队支撑，值得长期关注。

---

## 5. Bug 与稳定性

按严重程度排列：

**🔴 高 — 安全类（均已有 fix PR，待合并）**
- 依赖 CVE 集中清偿（Aikido critical）：
  - undici CVE-2026-1525 / CVE-2026-109383（5.29.0 → 6.29.2）：[PR #8877](https://redirect.github.com/CopilotKit/CopilotKit/pull/8877)
  - grpcio CVE-2026-149818（1.86.0 → 1.86.1，经 `crewai` extra 引入）：[PR #8878](https://redirect.github.com/CopilotKit/CopilotKit/pull/8878)
  - litellm 多个 GHSA critical（1.109.1 → 1.112.9，波及 showcase 多个集成）：[PR #8876](https://redirect.github.com/CopilotKit/CopilotKit/pull/8876)
- showcase 未授权访问：读路由强制 Bearer 鉴权且 fail-closed（[#8882](https://redirect.github.com/CopilotKit/CopilotKit/pull/8882)）、`diag_events`/`baseline` 写入限权（[#8881](https://redirect.github.com/CopilotKit/CopilotKit/pull/8881)）、12 个 starter 强制 `threads: { access: "owner" }`（[#8880](https://redirect.github.com/CopilotKit/CopilotKit/pull/8880)）

**🟠 中高 — 影响上手/集成**
- [Issue #8697](https://redirect.github.com/CopilotKit/CopilotKit/issues/8697)：migrate 经 `npm exec --package` 启动即失败（1.91.0 锁定环境）— **暂无关联 fix PR**
- [PR #8879](https://redirect.github.com/CopilotKit/CopilotKit/pull/8879)：Python Quick Start 在 main 与 PyPI 0.1.97 上第一行即 `ImportError`，示例引用未定义的 `my_custom_tool` — 对新用户是硬阻断，修复 PR 即其本身
- [PR #8883](https://redirect.github.com/CopilotKit/CopilotKit/pull/8883)：declaration 输出非确定性导致 chunk hash 漂移，影响构建可复现性 — 修复 PR 即其本身

**🟡 低 — UI 细节**
- [PR #8793](https://redirect.github.com/CopilotKit/CopilotKit/pull/8793)：Svelte 聊天组件继承宿主页 `text-align: center` 导致文本居中错位（React 侧已有 #8444 隔离，Svelte 未覆盖）— 修复 PR 即其本身

**✅ 已解决**：[Issue #6817](https://redirect.github.com/CopilotKit/CopilotKit/issues/6817) Node 20 ESM 构建失败，已关闭。

---

## 6. 功能请求与路线图信号

本期无显式新功能请求 Issue，路线图信号主要来自 PR 方向：

- **MCP Apps 统一化是明确的下一步主线**：[#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821)（共享 host 入 core）+ [#8884](https://redirect.github.com/CopilotKit/CopilotKit/pull/8884)（文件下载能力）组合表明，下一版本大概率呈现**三大框架统一的 MCP Apps 体验**，且伴随破坏性变更——独立渲染包将从 workspace 与 release 配置中移除，用户需关注迁移说明。
- **文档质量被置于路线图高位**：7 层文档栈（搜索排序 #8432 → SEO → Ask AI 加固 → agent markdown → 内容×3 → per-framework quickstarts #8486）显示团队在对文档做系统性重建而非零星修补；#8807 的架构文档纠偏诉求很可能被纳入该栈。
- **安全与企业化信号**：Aikido 扫描常态化清偿 + showcase 全面 fail-closed 鉴权 + Python quickstart 补 `single_user=True`/授权 scope（#8309），指向**面向企业部署的合规准备**。
- **CI 基础设施调整**：[#8875](https://redirect.github.com/CopilotKit/CopilotKit/pull/8875) 将三类测试从 Depot runner 迁回 GitHub-hosted runner 并裁剪 OIDC 权限，暗示成本/权限优化。

---

## 7. 用户反馈摘要

从 Issues 与 PR 描述中提炼的真实痛点：

- **上手即受阻**：Python SDK 新用户在最简单的 Quick Start 上就遇到 `ImportError`，且该问题同时存在于 main 与已发布的 PyPI 0.1.97（[#8879](https://redirect.github.com/CopilotKit/CopilotKit/pull/8879)），说明发布前的最小可用性验证存在缺口。
- **旧版本锁定用户的工具链断裂**：amit-timalsina 在干净 checkout、版本精确锁定 1.91.0 的规范流程下仍触发 migrate 失败（[#8697](https://redirect.github.com/CopilotKit/CopilotKit/issues/8697)），反映 CLI 工具对版本固定场景的兼容性不足。
- **环境升级焦虑**：#6817 中用户升级 Node 20 后构建崩溃，反复寻求 workaround，暴露对**运行环境依赖声明不清晰**的不满（该问题现已关闭）。
- **AI 辅助开发场景的文档精度诉求**：MicroMilo 指出架构文档偏差会"silently mislead"（[#8807](https://redirect.github.com/CopilotKit/CopilotKit/issues/8807)）——文档不仅给人读，也是 agent 上下文，准确性要求被抬高。
- **正面反馈**：本期 👍 计数全为 0，无可提取的显式满意信号；结合 ghost 用户问题得到关闭处理，社区满意度中性偏正面但数据稀薄。

---

## 8. 待处理积压

**⚠️ 需维护者优先关注：**

| 条目 | 滞留时长 | 风险提示 |
|---|---|---|
| [PR #8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) | 41 天（11-10 起） | Python quickstart 安全修复，含 fail-closed 授权示例，滞留最久 |
| [PR #8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354) | 40 天 | MAF A2UI 后端注入文档 |
| [PR #8382](https://redirect.github.com/CopilotKit/CopilotKit/pull/8382) | 39 天 | Vue 工具渲染指南修正 |
| [PR #8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) / [PR #8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) | 34 天 | 文档栈底层，被上层 PR 依赖 |
| [PR #8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) / [PR #8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) | 32 天 | 文档栈顶层；#8483 自标 "do not merge"，受 Railway preview 机制机械阻塞 |
| [PR #8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821) | 6 天 | 破坏性重构，直接决定下个版本的发布节奏与迁移成本 |
| [Issue #8697](https://redirect.github.com/CopilotKit/CopilotKit/issues/8697) | 14 天（12-07 起） | 无关联 fix PR，建议确认复现并指派 |
| [Issue #8807](https://redirect.github.com/CopilotKit/CopilotKit/issues/8807) | 7 天 | 文档纠偏请求，可与文档栈一并处理 |
| [PR #8793](https://redirect.github.com/CopilotKit/CopilotKit/pull/8793) | 8 天 | 小型 UI 修复，适合快速合入 |

**建议**：① 安全类 PR（#8876 / #8877 / #8878 / #8880 / #8881 / #8882）应最优先审查合入，避免已确认的 CVE 长期暴露；② 文档栈建议分批合入以降低 20 个开放 PR 的审查压力；③ #8821 合入前需配套迁移指南，因涉及独立包移除的破坏性变更。

---
*数据来源：GitHub API 快照（2026-12-21）。本报告由自动化流水线生成，仅供项目健康度跟踪参考。*

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*