# 生成式 UI 生态日报 2027-01-02

> Issues: 5 | PRs: 31 | 覆盖项目: 4 个 | 生成时间: 2027-01-02 05:22 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告

**数据窗口：2027-01-01（元旦假期） | 报告日期：2027-01-02 | 覆盖项目：a2ui / OpenUI / json-render / CopilotKit**

---

## 1. 生态全景

生成式 UI 生态已初步形成分层格局：**规范层（a2ui）— 语言/组件库层（OpenUI）— 应用框架层（CopilotKit）— 轻量渲染层（json-render）**，且层间互操作行为开始显性化——CopilotKit 正在文档化 A2UI 后端集成（#8354），OpenUI 与 CopilotKit 同时消费 AG-UI 消息协议。功能竞争焦点已从基础 JSON→UI 渲染转向语音/多模态交互、协议保真与跨运行时扩展。本期数据显示，三个活跃项目合计产生 33 条动态、15+ 位贡献者，贡献供给充足，但**合并吞吐全部为零**，评审带宽是当前全生态的系统性约束（假期因素可部分解释，但 25–53 天的待审 PR 年龄表明问题是结构性的）。整体判断：生态处于“规范定版、框架生产化、跨层互认加速”阶段。

---

## 2. 各项目活跃度对比

| 项目 | 定位 | Issue（新开/活跃/关闭） | PR（新增/更新/关闭） | PR 合并 | Release | 活跃贡献者 | 最老待审 PR | 当日互动 |
|---|---|---|---|---|---|---|---|---|
| **CopilotKit** | 应用框架 | 3 活跃（新开+更新）/ 0 关闭 | 22 更新（含 2 新增、2 关闭未合并） | **0** | 0 | **≥10** | 53 天（文档栈底 #8432） | 最高（#9021/#9028 各 2 评论） |
| **a2ui** | 规范/标准 | 1 新开 / 0 关闭 | 5（3 新增 + 2 存量复活） | **0** | 0 | 4 | 48 天（#4239） | 0 评论（低谷日） |
| **OpenUI** | 语言/库 | 0 新开 / 1 活跃 / 0 关闭 | 4（全为存量更新） | **0** | 0 | **1** | 33 天（#1765） | #1954 有 2 评论 |
| **json-render** | 轻量渲染库 | 0 | 0 | 0 | 0 | 0 | — | 无活动 |

**关键观察：**
- **无项目发布新版本**，三活跃项目合并数均为 0；已写好的修复无法到达最终用户。
- 唯一当天闭环案例：CopilotKit #9030（UTF-8 乱码）→ 报告人同日提交修复 PR #9031，响应速度最优。
- 从 issue/PR 编号量级看历史体量：CopilotKit（~9,000+）> a2ui（~5,000+）> OpenUI（~2,000+），与当日活跃度排序一致。

---

## 3. 共同关注的功能方向

**① 语音/媒体状态的可编程性（涉及 3 个项目，本期最密集的共性主题）**
- CopilotKit：#9021 转写端点无载荷上限 + provider 4xx 被包装为 500；#9026 麦克风流泄漏；#9028 印度多语言语音输入；#9030 附件预览非 ASCII 乱码——音频链路一日 4 条动态；
- a2ui：#5057 要求 AudioPlayer/Video 将**播放位置暴露给数据模型**（断点续播、Agent 驱动控制）；
- OpenUI：#1765 图像部件经 AG-UI 回传降级为空文本，多模态循环断链。
- **共性诉求**：媒体内容与状态需要“双向保真 + 可观测 + 可回写”，单向渲染已无法满足。

**② 协议互操作：AG-UI / A2UI / MCP 三层协议同时活跃**
- AG-UI：OpenUI 显式对齐 `@ag-ui/core` 0.0.53 schema（#1765）；CopilotKit 修复 `@ag-ui/langgraph` 流恢复（#8811）；
- A2UI：CopilotKit 文档化 A2UI 后端自动注入（#8354）；a2ui 收到第三方渲染器 Ouro UI 收录申请（#5054）、conformance harness 出现真实外部使用反馈（#5056）；
- MCP：OpenUI MCP+3D 工具 cookbook（#2072）、CopilotKit 多条 MCP 相关投入。

**③ 跨运行时/多框架扩展（去浏览器化）**
- a2ui：#4239 修复 React Native/Metro 下 Lit DOM 依赖硬阻断；Ouro UI 声称四平台渲染；
- CopilotKit：文档重构覆盖 Vue/RN/Mastra/Angular，推进“多框架一等公民”；
- OpenUI：react-headless 无头架构即框架解耦路线。

**④ 工具链与官方输出的可信度**
- a2ui：eval 归档产物“丢失”至仓库外（#5055）、conformance 指南与代码事实不符（#5056）；
- OpenUI：语言核心向 spec §1.4 对齐（#1780）；CopilotKit：7-PR 文档堆栈重构。

---

## 4. 差异化定位分析

| 维度 | a2ui | OpenUI | CopilotKit | json-render |
|---|---|---|---|---|
| **生态层级** | 规范/标准层 | DSL + 组件库层 | 应用框架层 | 轻量渲染层 |
| **技术路线** | JSON 卡片规范（A2UI v1.0）+ Dart/web 双实现 + conformance 工具链 | 自有 openui-lang + intelligent-ui CSS 生成库 + AG-UI 对接 | v2 runtime + 多 provider + 语音链路 + 多框架 | JSON→UI 直渲染（Vercel Labs） |
| **目标用户** | 渲染器实现者、规范采纳方 | 重度全栈集成开发者 | 构建生产级 copilot 的工程团队 | 轻量嵌入需求 |
| **本期焦点** | 生态目录扩张、跨实现一致性、破坏性变更治理 | 协议保真、语言核心正确性、示例生态 | 语音链路打磨、安全加固、文档体系刷新 | 静默 |
| **成熟度特征** | 规范定版 v1.0，第三方渲染器出现 | 单贡献者深度迭代，社区基础薄弱 | 生产级问题报告 + 规模化文档投入 | 数据不足 |

**分析要点：**
- **a2ui 与 CopilotKit 呈互补而非竞争关系**：前者定义卡片规范与跨实现一致性，后者提供运行时、语音链路与多框架落地；CopilotKit 将 A2UI 写入路线图，印证分层协作正在发生。
- **OpenUI 的差异化在“自有语言 + prompt 生成”路线**，修复 PR 质量高（完整复现/根因/方案），但本期 100% 活动来自单一贡献者，是显著的差异化优势与 bus factor 风险的并存。
- json-render 单日静默无法区分“稳定成熟”与“边缘化”，需 1–2 周持续观察。

---

## 5. 社区热度与成熟度

**热度排序（当日数据）：**
1. **CopilotKit** — 最活跃且最多元（25 条动态、≥10 外部贡献者），问题域横跨安全/并发/i18n/文档；问题响应快（当天 issue→fix）；
2. **a2ui** — 中等热度（6 条动态、4 贡献者），假期仍持续流入，但全部条目零评论，分类吞吐为 0；
3. **OpenUI** — 低热度（5 条动态、单一贡献者），bus factor 高危；
4. **json-render** — 无活动。

**成熟度画像：**
- **CopilotKit：最成熟，处于“生产化打磨期”**。证据：生产环境运营问题（自托管每日 11.2 万次无效握手持续 2 个月、转写端点 DoS 攻击面）、供应链安全响应意识（GHSA 公告）、文档体系级重构。
- **a2ui：规范成熟 + 生态早期**。v1.0 定版、第三方渲染器与 conformance 工具的外部使用是生态健康信号；但 48 天关键 PR 积压拖慢规范落地。
- **OpenUI：技术深度高、社区最弱**。重度用户贡献全部修复，但平均 25 天零合并的等待正在累积贡献者流失风险。
- **共同警示**：当日三个活跃项目零合并，若假期后 1–2 周吞吐未恢复，各项目将面临修复延迟兑现与重度贡献者流失的双重损耗。

---

## 6. 值得关注的趋势信号

**① 评审带宽是全生态的稀缺资源**
数据：3/3 活跃项目当日 0 合并，待审 PR 平均年龄 25–53 天，a2ui 携带 `fix!` 的破坏性变更 PR（#4241）已积压 47 天。
参考价值：选型时不应只看 star 数，应将 **“issue→fix→release 的实际落地周期”** 纳入评估；贡献者提交前应检查目标项目的评审节奏。假期后的合并吞吐是判断各项目健康度的第一观察窗口。

**② 语音/媒体交互成为下一代竞争焦点**
数据：CopilotKit 一日 4 条音频链路动态；a2ui 出现播放状态暴露诉求；OpenUI 修复多模态图像回传。
参考价值：媒体组件正从“静态展示”转向“状态可读、可写、可持久化”（进度持久化、Agent 驱动控制）。构建媒体类 copilot 应用的团队应重点评估各框架**媒体事件→数据模型的回写通道**设计。

**③ 协议分层互认加速，互操作性成为选型核心标准**
数据：AG-UI 被两个框架层项目同时消费；A2UI 规范被 CopilotKit 纳入路线图并催生第三方渲染器（Ouro UI）；MCP 在两个框架同步活跃。
参考价值：技术栈正解耦为“agent 框架→ 消息协议（AG-UI）→ UI 规范（A2UI）→ 渲染器（web/RN/Ouro UI）”。**优先验证协议兼容性、避免框架锁定**，是当下最稳妥的架构策略。

**④ 去浏览器化：跨运行时扩张**
数据：React Native 硬阻断修复积压 48 天、Vue/RN/Angular 一等公民化、四平台渲染器出现。
参考价值：生成式 UI 不再默认浏览器环境；移动端/嵌入式场景应前置评估库的 DOM 依赖（Lit vs 无头实现）。

**⑤ 生产化验收门槛显现：安全、可观测、i18n**
数据：转写端点 DoS 面 + 错误码被 500 掩盖、UTF-8 乱码、印度多语言语音诉求（CopilotKit）；嵌套 `:has()` 冲击 jsdom CI（OpenUI）。
参考价值：生态正从 demo 阶段进入生产验收阶段——**载荷限制、错误码透传、fail-fast 反馈、非 ASCII 正确性、CI 环境兼容**正在成为基准要求，提前内置可显著降低生产排障成本。

---

> **数据说明**：本报告基于单日（且为元旦假期）数据，活跃度结论受假期影响存在低估可能；json-render 无活动导致其定位判断需后续数据验证。建议以“假期后 1–2 周”作为各项目真实吞吐与社区粘性的复核窗口。

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报

**报告日期：2027-01-02** | 数据周期：过去 24 小时（2027-01-01） | 仓库：[a2ui-project/a2ui](https://github.com/a2ui-project/a2ui)

---

## 1. 今日速览

过去 24 小时项目共产生 **6 条动态**：1 条新开 Issue 与 5 条 PR 活动（其中 3 条为昨日新提交，2 条为存量 PR 获得更新），涉及 **4 位不同贡献者**，全部处于待评审/待分类状态。**无 PR 合并、无 Issue 关闭、无新版本发布**。考虑到昨日为元旦假期，仍有多名贡献者持续提交，显示社区粘性良好，但当日整体讨论量偏低（所有条目评论数为 0）。值得关注的信号是：两条积压近 7 周的核心 PR（#4241、#4239）同时出现更新，且全部新条目均堆积在 triage 队列，**评审管道是当前主要瓶颈**。

**健康度快照**

| 指标 | 数值 |
|---|---|
| 新开 Issue / 关闭 | 1 / 0 |
| PR 活跃 / 合并 | 5 / 0 |
| 新版本发布 | 0 |
| 活跃贡献者 | 4 |
| 最长待评审 PR 年龄 | ~48 天 |

---

## 2. 版本发布

过去 24 小时无新版本发布。

> ⚠️ **前瞻提示**：待合并 PR [#4241](https://redirect.github.com/a2ui-project/a2ui/pull/4241) 携带破坏性变更标记（`fix!`），一旦合入下一个版本，需在 Release Notes 中明确迁移说明（详见第 5 节）。

---

## 3. 项目进展

今日**无合并、无关闭**，进展主要体现在新贡献的提交与存量 PR 的持续维护上：

- **新增 3 条 PR**：
  - [#5055](https://redirect.github.com/a2ui-project/a2ui/pull/5055) 修复 eval 优化器归档脚本将运行结果写出到仓库之外的问题（Fixes #2370），改善 eval 工作流的可追溯性；
  - [#5056](https://redirect.github.com/a2ui-project/a2ui/pull/5056) 修正 conformance harness 指南中关于 Express 不支持流式响应的错误描述；
  - [#5054](https://redirect.github.com/a2ui-project/a2ui/pull/5054) 将第三方项目 Ouro UI 收录至生态系统目录。
- **存量 PR 复活**：[#4241](https://redirect.github.com/a2ui-project/a2ui/pull/4241)（web_core 表达式求值修复，2026-11-15 创建）与 [#4239](https://redirect.github.com/a2ui-project/a2ui/pull/4239)（React Native 兼容，2026-11-14 创建）均在昨日出现更新，作者仍在持续跟进，说明这两条关键修复并未被放弃。

**整体评估**：今日为“净输入”型活动日——贡献持续流入但零落地，项目前进幅度取决于后续评审消化速度。

---

## 4. 社区热点

本日所有条目均无评论与点赞，属讨论低谷日，热点按事件价值排序：

1. **[#5054 — Ouro UI 收录申请](https://redirect.github.com/a2ui-project/a2ui/pull/5054)**（@​arimendelow）
   第三方维护者主动提交，申请将 [Ouro UI](https://github.com/ourostack/ouro-ui)（MIT 协议，可在 Web / Apple / Windows / Android 上渲染 A2UI v1.0 卡片）加入"Related generative UI projects"目录。**这是生态外溢的积极信号**：说明 A2UI v1.0 规范已催生跨平台第三方渲染器，社区诉求集中在**生态目录的可发现性**上。
2. **[#5057 — 媒体播放位置暴露请求](https://redirect.github.com/a2ui-project/a2ui/issues/5057)**（@​curtiskrygier）
   今日唯一 Issue，指向 Basic Catalog v1.0 媒体组件的交互能力缺口（详见第 6 节）。
3. **[#5056 — conformance 文档勘误](https://redirect.github.com/a2ui-project/a2ui/pull/5056)**（@​rajeevchandra）
   贡献者在实际使用 conformance harness 时发现指南与代码事实不符（Express 实际支持流式输出），反映 conformance 工具链已有真实外部使用。

---

## 5. Bug 与稳定性

今日无新增崩溃/回归报告。按严重程度排列的待修复问题如下：

| 严重度 | 问题 | 状态 |
|---|---|---|
| 🔴 高 | **React Native/Metro 环境下 basic catalog 完全无法加载**：Metro 的 `browser` 条件 + 无 DOM 环境触发 Lit 报 `ReferenceError: HTMLElement is not defined`（Issue [#4238](https://redirect.github.com/a2ui-project/a2ui/issues/4238)） | 已有 fix PR [#4239](https://redirect.github.com/a2ui-project/a2ui/pull/4239)，**未合并，积压 48 天** |
| 🟡 中 | **web_core 数据未就绪时表达式求值反复抛 `EXPRESSION_ERROR`**：如 `required` 检查先于填充该字段的 `updateDataModel` 执行时，每次求值都报错而非正常失败；与 Dart 版 `a2ui_core` 行为不一致 | 已有 fix PR [#4241](https://redirect.github.com/a2ui-project/a2ui/pull/4241)，**未合并，积压 47 天，且为破坏性变更**（未解析的函数参数将被直接传给函数） |
| 🟢 低 | **eval 归档器将优化器运行结果写到仓库根之外**：`archive_run` 定位仓库根目录的方式存在三处缺陷（Issue [#2370](https://redirect.github.com/a2ui-project/a2ui/issues/2370)） | 已有 fix PR [#5055](https://redirect.github.com/a2ui-project/a2ui/pull/5055)，**未合并，昨日新提交** |

---

## 6. 功能请求与路线图信号

- **[#5057：将 AudioPlayer / Video 的播放位置暴露给数据模型](https://redirect.github.com/a2ui-project/a2ui/issues/5057)**
  当前 Basic Catalog v1.0 的 `AudioPlayer` 与 `Video` 仅接受 `url` 与描述/海报，**播放状态完全不可见**。暴露播放位置可支持进度持久化、断点续播、Agent 驱动的播放控制等场景。暂无关联 PR，处于 needs-triage；考虑到 Basic Catalog 已定版 v1.0，该需求更可能进入下一目录版本。值得注意的是，它与 #4241 的“未解析参数传递”机制存在潜在的架构呼应（媒体事件 → 数据模型的回写通道）。
- **跨实现一致性信号**：#4241 明确目标是让 web_core 遵循 Dart `a2ui_core` 的既定规则，多语言实现对齐是隐含的路线图方向。
- **平台扩展信号**：#4239 的 Lit-free 入口为 React Native 铺路，暗示 Web 之外运行时是扩展重点。
- **生态扩张信号**：#5054 表明 v1.0 卡片规范的第三方渲染器生态正在成型。

---

## 7. 用户反馈摘要

（本日评论数据缺失/为零，以下提炼自 Issue 与 PR 正文描述的实际使用痛点）

- **交互闭环受限**（@​curtiskrygier，#5057）：用户希望构建播放感知类应用，但媒体组件播放状态对数据模型不可见，无法实现进度跟踪或状态恢复。
- **跨平台可用性阻断**（@​jpelaez-23blocks，#4239）：React Native + Metro 用户因 Lit 的 DOM 依赖被完全阻断，无法在非浏览器运行时使用 basic catalog——这是硬性阻断而非体验问题。
- **开发者体验噪音**（@​retz8，#4241）：数据晚到时 web_core 持续刷 `EXPRESSION_ERROR`，干扰调试且与 Dart 核心行为不一致，用户对双实现行为分叉敏感。
- **工具链可信度**（@​rajeevchandra，#5056 / #5055）：conformance 指南与实际代码不一致、eval 归档产物“丢失”到仓库外，影响对官方工具链输出结果的信任。

---

## 8. 待处理积压

提醒维护者关注以下积压项（按紧迫度排序）：

1. **[#4239](https://redirect.github.com/a2ui-project/a2ui/pull/4239)** — 开放 **48 天**，阻塞 Issue [#4238](https://redirect.github.com/a2ui-project/a2ui/issues/4238)（React Native 完全不可用）。属功能性阻断，建议优先评审。
2. **[#4241](https://redirect.github.com/a2ui-project/a2ui/pull/4241)** — 开放 **47 天**，含破坏性变更，合并前需要明确的迁移说明与评审决策，越晚决策对下个版本影响越大。
3. **Issue [#2370](https://redirect.github.com/a2ui-project/a2ui/issues/2370)** — 长期悬置的 eval 归档问题，终于迎来 fix PR [#5055](https://redirect.github.com/a2ui-project/a2ui/pull/5055)，建议趁热评审关单。
4. **Triage 队列整体**：今日全部 6 个条目（含 #5057、#5056、#5054）均带 `needs-triage` 标签，分类吞吐为 0。若持续，将放大新贡献者的等待成本，进而影响社区留存。

---

**结语**：a2ui 在假期仍保持贡献流入，生态与规范影响力（第三方渲染器、conformance 工具使用）持续向好；但“零合并 + 全量待 triage + 两条 7 周龄关键 PR”组合表明，当前项目健康度的主要风险不在贡献侧，而在**评审与发布侧的吞吐能力**。建议下个周期优先消化 #4239 与 #4241，并考虑安排一次包含 #4241 破坏性变更的版本发布。

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目动态日报

**仓库**：[thesysdev/openui](https://github.com/thesysdev/openui) | **报告日期**：2027-01-02 | **数据窗口**：过去 24 小时（覆盖 2027-01-01 活动）

---

## 1. 今日速览

- 过去 24 小时项目活跃度**偏低**：1 条 Issue 活跃（非新开，无关闭）、4 条 PR 更新（全部待合并，0 合并/关闭）、**0 个新版本发布**。
- 数据窗口内所有活跃条目（Issue #1954 及 PR #2072/#1765/#1780/#1838）均来自**同一贡献者 synergiator**，社区参与面窄，存在贡献者集中（bus factor）风险。
- 待合并管道中有 3 个核心修复 + 1 个示例增强，但平均已等待约 25 天仍未 review 合并，**review 带宽是当前最大瓶颈**。
- 唯一活跃 Bug（Issue #1954，intelligent-ui 嵌套 `:has()` 无效选择器）已有 2 条评论，是当前讨论焦点，但**尚无关联 fix PR**。
- 本日为元旦假期后首个工作日，活跃度或受节假日影响，但积压问题独立于假期存在，需要维护者正视。

*（本日无新版本发布，版本发布章节省略。）*

---

## 2. 项目进展

**主干净推进量：0**（数据窗口内无 PR 合并或关闭，主干代码无变化）。但 4 条待合并 PR 均于 2027-01-01 获得更新，方向如下：

| PR | 类型 | 内容 | 关联 | 待审时长 |
|---|---|---|---|---|
| [#1765](https://redirect.github.com/thesysdev/openui/pull/1765) | fix(react-headless) | AG-UI 消息中的图像部件（`source.type: data/url`，对齐 `@ag-ui/core` 0.0.53 `InputContentSchema`）回传 provider 时被降级为空文本，openai/openai-conversation outbound 完全丢失图像。改为以结构化内容携带 | Closes [#1768](https://redirect.github.com/thesysdev/openui/issues/1768) | **33 天** |
| [#1780](https://redirect.github.com/thesysdev/openui/pull/1780) | fix(lang-core) | 双引号字符串含原始换行/Tab 时，`JSON.parse` 拒绝解析导致**该字符串所有转义解码被关闭**（spec §1.4 允许原始控制字符）。改为直接解码双引号转义 | Closes [#1445](https://redirect.github.com/thesysdev/openui/issues/1445) | **32 天** |
| [#1838](https://redirect.github.com/thesysdev/openui/pull/1838) | fix(lang-core) | `generatePrompt` 无条件打印 `componentGroups.notes` 和 `additionalRules`，即使对应 feature（toolCalls/bindings/builtinFunctions）未启用。改为 prompt note 可声明其假设的 feature | — | **27 天** |
| [#2072](https://redirect.github.com/thesysdev/openui/pull/2072) | feat(examples) | Item Forge cookbook：assistant 经 MCP 调用 [Bob](https://github.com/Bndrwe/bob) 锻造 3D 游戏道具，每次尝试以 artifact card 展示（PNG 渲染 + 部件检查），three.js 面板检查 GLB | Closes [#2071](https://redirect.github.com/thesysdev/openui/issues/2071) | 10 天 |

**评估**：若上述 PR 合并，将一次性修复「AG-UI 图像回传丢失」「语言转义解码失效」「prompt 生成过包含」三类核心问题，并新增 MCP 示例生态。但全部 PR 的 👍 均为 0、评论数据缺失，无 review 迹象，实际落地节奏取决于维护者响应。

---

## 3. 社区热点

数据窗口内唯一带评论的条目：

**[#1954 [bug] Invalid nested :has() selector in intelligent-ui Card styles](https://redirect.github.com/thesysdev/openui/issues/1954)** — 2 条评论 | 👍 0 | 2026-12-14 创建，2027-01-01 更新

- **问题本质**：`@openuidev/intelligent-ui-library` 生成 Card closing-action 间距样式时，将 `CTA` 数组插值进一个 `:has()`，而其中一项本身已含 `:has()`，产生**嵌套 `:has()` 选择器**——这在 CSS Selectors Level 4 中是非法的。
- **双重影响**：① 浏览器静默丢弃该规则 → closing-action 间距视觉回归，且无报错难以定位；② **jsdom 样式求值失败** → 所有以 jsdom 为 DOM 环境的 Jest/Vitest 测试套件可能直接报错，冲击 CI。
- **诉求分析**：核心诉求是库在生成选择器时做**合法性校验/防插值冲突**，保证 emitted CSS 在浏览器与 jsdom 双环境下均可求值。2 条评论说明存在持续跟进讨论，但截至本日无 fix PR 挂钩，修复路径缺失。

> 注：4 条 PR 的评论数在数据中为 `undefined`，无法评估 PR 侧讨论热度。

---

## 4. Bug 与稳定性

按严重程度排列：

| # | 问题 | 严重程度 | fix PR 状态 |
|---|---|---|---|
| 1 | [#1954](https://redirect.github.com/thesysdev/openui/issues/1954) 嵌套 `:has()` 无效选择器：视觉回归（spacing 失效）+ **jsdom 测试环境崩坏**，已 open 19 天 | **中高**（影响用户 CI 管线） | ❌ 无 fix PR |
| 2 | [#1768](https://redirect.github.com/thesysdev/openui/issues/1768) AG-UI 图像部件回传降级为空文本：多模态对话循环在 openai outbound 断链 | 中 | ✅ PR [#1765](https://redirect.github.com/thesysdev/openui/pull/1765)（待合并，33 天） |
| 3 | [#1445](https://redirect.github.com/thesysdev/openui/issues/1445) 双引号字符串含原始控制字符时全部转义解码失效：openui-lang 解析正确性问题 | 中低 | ✅ PR [#1780](https://redirect.github.com/thesysdev/openui/pull/1780)（待合并，32 天） |
| 4 | [#1838](https://redirect.github.com/thesysdev/openui/pull/1838) prompt 无条件包含未启用 feature 的 notes/rules：非严格 bug，属生成精度问题 | 低 | ✅ PR #1838（待合并，27 天） |

本日无崩溃、数据损坏或安全类高严重问题报告。**值得警惕的是问题 1：唯一活跃 bug 没有任何修复踪迹。**

---

## 5. 功能请求与路线图信号

本日无新增 feature request Issue，但活跃 PR 提供了明确的路线图信号：

- **MCP 生态扩展**（[PR #2072](https://redirect.github.com/thesysdev/openui/pull/2072)）：issue #2071 → cookbook PR 的配套推进模式，显示项目在 agent 工具链（MCP + 外部工具 Bob）、artifact 渲染、three.js 3D 检查等**示例生态**上的持续投入。属增量改动、风险低，**合并阻力小，很可能随下个版本落地**。
- **AG-UI 协议保真度**（[PR #1765](https://redirect.github.com/thesysdev/openui/pull/1765)）：显式对齐 `@ag-ui/core` 0.0.53 schema，说明协议合规是明确方向。对应已登记 bug #1768，**合并优先级应最高**。
- **openui-lang 规范对齐**（PR #1780、[#1838](https://redirect.github.com/thesysdev/openui/pull/1838)）：lexer 与 prompt 生成持续向 spec 靠拢，语言核心稳定性优先。

**下一版本预测主题**：「AG-UI 协议保真 + 语言核心修复 + MCP 示例增强」。前提是维护者恢复 review 节奏。

---

## 6. 用户反馈摘要

> 数据限制：本窗口仅 #1954 带 2 条评论且正文未包含在数据集中，以下基于 Issue 描述与元数据提炼。

- **痛点 1 — 测试环境兼容性**：intelligent-ui 的 emitted CSS 在 jsdom 下无法求值，直接冲击以 jsdom 为默认环境的 Jest/Vitest 用户，**CI 变红是可预期的直接后果**。
- **痛点 2 — 静默样式失效**：嵌套 `:has()` 被浏览器丢弃时无任何报错，间距回归需用户自行在 devtools 排查，排障成本高。
- **使用场景信号**：报告者同时是核心修复 PR 与 cookbook PR 的作者，反映的是 **intelligent-ui + react-headless + openui-lang 深度全栈集成**场景——此类重度用户对细节正确性（CSS 合法性、协议 schema、lexer 边界）敏感度最高。
- **正/负两面**：PR 描述均含完整复现、根因与方案，说明项目代码结构可定位、**可贡献性好**；但 4 个 PR 平均等待 ~25 天、0 合并，重度贡献者对 **review 响应速度的不满正在累积**。

---

## 7. 待处理积压

提醒维护者关注（按积压时长排序）：

| 条目 | 状态 | 提出 | 已等待 | 关注理由 |
|---|---|---|---|---|
| [PR #1765](https://redirect.github.com/thesysdev/openui/pull/1765) | OPEN | 2026-11-30 | **33 天** | 修复多模态图像丢失（#1768），每拖一天最终用户持续受害 |
| [PR #1780](https://redirect.github.com/thesysdev/openui/pull/1780) | OPEN | 2026-12-01 | **32 天** | 修复语言核心转义解码（#1445），正确性类修复不应长期挂起 |
| [PR #1838](https://redirect.github.com/thesysdev/openui/pull/1838) | OPEN | 2026-12-06 | **27 天** | prompt 精度改进，随上述两 PR 一起清账成本最低 |
| [Issue #1954](https://redirect.github.com/thesysdev/openui/issues/1954) | OPEN | 2026-12-14 | **19 天** | 唯一活跃 bug，2 条评论、无 fix PR、无维护者认领迹象 |
| [PR #2072](https://redirect.github.com/thesysdev/openui/pull/2072) | OPEN | 2026-12-23 | 10 天 | 示例生态 PR，尚在合理等待期 |

**健康度综合提示**：

1. **贡献者集中度风险**：窗口内 100% 活动来自单一贡献者，bus factor 偏高。
2. **Review 瓶颈**：0 合并 + 平均待审 ~25 天，是当前项目健康度的最大威胁。
3. **无版本发布**：长期无 release 意味已写好的修复无法到达最终用户——#1765/#1780 的受益者仍在承受 bug。
4. **建议动作**：优先 review #1765/#1780（对应已确认 bug）→ 为 #1954 指派或创建 fix PR → 打包发布一次 patch 版本。

---

*数据来源：GitHub Issues/PR/Release 流水，快照时间 2027-01-02。PR 评论数缺失（undefined）处已注明，未做推测。*

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目动态日报
**日期：2027-01-02 | 数据窗口：过去 24 小时 | 仓库：[CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit)**

---

## 1. 今日速览

过去 24 小时项目呈现元旦假期典型的「高产出、低落地」形态：**22 条 PR 更新（20 条待合并、2 条关闭）、3 条 Issue 活跃（均为新开/更新，0 条关闭）、无新版本发布**。需要特别指出的是，两条被关闭的 PR（#9029、#7209）状态均为 CLOSED 而非 MERGED，本窗口内**确认合并数为 0**，维护者的审查/合并节奏在假期期间明显放缓。社区侧活跃度依然可观：#9033、#9034 两条新修复 PR 今日提交，音频/语音链路（转写端点、麦克风流、附件预览）成为最集中的问题域。整体健康度评估：**问题响应速度快**（#9030 当天即出现修复 PR #9031），但 20 条待合并积压叠加零合并吞吐，构成当前主要风险点。

---

## 2. 项目进展

**合并落地：0 条。** 两条 PR 被关闭，均值得维护者复核：

- **[PR #9029](https://redirect.github.com/CopilotKit/CopilotKit/pull/9029)**（jpr5）：nx 由 22.7.5 升级至 22.7.12，使仓库脱离 [GHSA-w2vw-w76x-qr89](https://github.com/advisories/GHSA-w2vw-w76x-qr89) 与 GHSA-w3vv-58gj-gw77 两个安全公告的受影响范围。状态为 CLOSED 而非 MERGED，**无法从数据确认是否实际合入**——若属拒绝或被替代关闭，仓库 nx 依赖仍处于两条公告的受影响区间，建议尽快确认落地路径。
- **[PR #7209](https://redirect.github.com/CopilotKit/CopilotKit/pull/7209)**（Tyagiquamar）：将 runtime 中 `/run`、`/suggest`、`/connect` 三个处理器的 header 转发策略统一收敛至 `policyFor()`。自 2026-09-16 挂起约 **108 天**后于昨日关闭。若为放弃，该去重工作目前无人认领；建议在 PR 中留痕说明关闭原因。

**今日新开 PR（净增量，均来自社区）：**
- **[PR #9033](https://redirect.github.com/CopilotKit/CopilotKit/pull/9033)**（davidmckayv）：run stream 在反复 socket 错误后重连时，从自身最后投递的事件处恢复，而非线程共享游标，避免事件重复/丢失。
- **[PR #9034](https://redirect.github.com/CopilotKit/CopilotKit/pull/9034)**（passionworkeer）：`createStore.stop()` 的 stop 生命周期 action 在 effects 拆除前送达，修复 micro-redux 关闭语义。

**持续活跃更新：** [#8949](https://redirect.github.com/CopilotKit/CopilotKit/pull/8949)（前端多轮工具调用保留）、[#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811)（@​ag-ui/langgraph 流恢复）、文档堆栈 4 条（#8483/#8456/#8354/#8543）今日有更新。

**进展评估：** 今日合并吞吐为零，「净前进」接近于零，但修复储备持续扩大（对话可靠性、流恢复、并发正确性、音频链路四个方向均有待审修复），价值将延迟兑现至审查恢复后。

---

## 3. 社区热点

本期 Issue 互动量整体偏低（最高 2 条评论，无 👍 反应），PR 评论数据缺失，热度判断结合更新时间与主题聚类：

- **[Issue #9021](https://redirect.github.com/CopilotKit/CopilotKit/issues/9021)**（2 评论，今日有新互动，当前最热）：`/transcribe` 端点无大小限制 + 错误码映射错误。诉求本质是**生产环境的稳定性与错误可观测性**——用户需要请求体上限和 provider 4xx 的透传，而非笼统的 500。
- **[Issue #9028](https://redirect.github.com/CopilotKit/CopilotKit/issues/9028)**（2 评论）：请求集成 Gnani AI 实现多语言语音输入。诉求指向**非英语市场（尤其印度）**的语音体验覆盖。
- **主题聚类信号：音频/语音链路是当前最热问题域**——转写端点缺陷（#9021）、麦克风流泄漏（[#9026](https://redirect.github.com/CopilotKit/CopilotKit/pull/9026)）、语音输入语言支持（#9028）、附件预览编码（[#9030](https://redirect.github.com/CopilotKit/CopilotKit/issues/9030)）构成一条清晰的问题线，提示 v2 runtime 的语音功能正处于高强度实际使用与打磨阶段。

---

## 4. Bug 与稳定性

按严重程度排列（⚠️ = 已有修复 PR）：

| 严重度 | 问题 | 影响 | 修复状态 |
|---|---|---|---|
| **高** | [#9021](https://redirect.github.com/CopilotKit/CopilotKit/issues/9021) `/transcribe` 接受无限制音频 | 30MB 载荷被 base64 解码驻留内存（内存耗尽/DoS 攻击面）；provider 4xx 被包装为 500，掩盖真实失败原因 | ❌ **暂无关联修复 PR，需认领** |
| **高** | [#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686) 自托管 runtime 异常握手 | 占位 key 导致每日 **~11.2 万次** 403 无效握手轰击托管 Intelligence 网关，已持续 **2 个月** | ⚠️ 修复 PR 开放中（26 天未合并） |
| 中高 | [#8950](https://redirect.github.com/CopilotKit/CopilotKit/pull/8950) SQLite runner 竞态 | 跨连接下两个 runner 均视线程为空闲，同一线程双 run 并发执行 | ⚠️ 修复 PR 开放中 |
| 中 | #9022 → [#9026](https://redirect.github.com/CopilotKit/CopilotKit/pull/9026) 录音器流泄漏 | 重叠 `start()` 调用泄漏麦克风流 | ⚠️ 修复 PR 开放中 |
| 中 | #9030 → [#9031](https://redirect.github.com/CopilotKit/CopilotKit/pull/9031) UTF-8 预览乱码 | 中文、日文、重音字符、emoji 在附件预览中损坏 | ⚠️ 报告人**当天**提交修复 PR |
| 中 | [#8896](https://redirect.github.com/CopilotKit/CopilotKit/pull/8896) 线程死锁 | 工具调用无结果后，该线程所有后续消息失败 | ⚠️ 修复 PR 开放中 |
| 中 | [#8949](https://redirect.github.com/CopilotKit/CopilotKit/pull/8949) 工具调用丢失 | 同一回复中 Agent 再次请求前端执行时，首次请求被静默丢弃 | ⚠️ 修复 PR 开放中 |
| 中 | [#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811) 流提前结束 | LangGraph 流关闭但服务仍在运行，`RUN_FINISHED` 早于最终状态到达 | ⚠️ 依赖升级 PR 开放中 |
| 中 | [#9033](https://redirect.github.com/CopilotKit/CopilotKit/pull/9033) 重连恢复错位 | socket 反复出错后从共享游标恢复，事件重复/丢失 | ⚠️ 今日新开修复 PR |
| 低 | [#9032](https://redirect.github.com/CopilotKit/CopilotKit/pull/9032) showcase 缺陷 | Angular 示例应用静态建议未显示（仅影响示例） | ⚠️ 修复 PR 已提交 |

**稳定性结论：** 无崩溃/回归类报告，问题集中在资源安全、并发正确性与错误处理语义。**最高风险是 #9021（无修复）与 #8686（修复挂起 26 天）**，两者均涉及生产环境对外行为。

---

## 5. 功能请求与路线图信号

- **多语言语音输入（[#9028](https://redirect.github.com/CopilotKit/CopilotKit/issues/9028)）**：本期唯一新功能请求。结合音频链路的修复密度（#9021/#9026/#9031），语音输入是明确的活跃投资域——**若 #9021 的端点加固先行落地，新增转写 provider 的集成窗口将随之打开**。已有 2 条评论互动但无官方回应记录，纳入下一版本概率：中等偏低，取决于维护者对多语言市场的优先级判断。
- **大规模文档重构（7-PR 堆栈 + [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) preview）**：栈底 [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) 覆盖搜索排序、SEO、Ask AI 加固；上层补齐 Vue/RN/Mastra/Angular 内容。信号：**下次发布将伴随文档体系刷新，且多框架「一等公民」战略持续推进**。
- **A2UI 方向（[#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354)）**：Python agent-framework 的 A2UI 后端自动注入文档化，A2UI 是路线图关键词。
- **工程效率（[#9015](https://redirect.github.com/CopilotKit/CopilotKit/pull/9015)）**：draft PR 延迟独立 CI 检查，降低无效算力消耗。
- **供应链安全**：#9029（即便已关闭）显示对公开安全公告的主动响应意识。

---

## 6. 用户反馈摘要

- **生产稳定性诉求**（#9021）：大音频载荷被无差别吞入内存，provider 拒绝被 500 掩盖，生产排障成本高。用户要的是**大小上限 + 错误码透传**。
- **多语言场景**（#9028）：典型画像为电商客服 copilot 用户以印地语/英语混合提问（"मेरा order कब deliver होगा?"），希望先在聊天输入框审阅转写文本再发送——反映印度市场语音体验的真实缺口。
- **i18n 正确性**（#9030）：用户通过 storybook 清晰复现非 ASCII 乱码，且**同日提交修复**——侧面证明仓库的复现路径与贡献流程对社区友好、上手门槛低。
- **自托管体验之痛**（[#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686) 作者）：占位 key 长期缺乏 fail-fast 反馈，两个月无人察觉每日 11 万次无效连接。
- **对话可靠性**（#8896/#8949）：线程死锁与工具调用静默丢失是终端用户可直接感知的失败，属于核心信任问题。
- **正面信号**：#8949 作者专门致谢 middleware 代码「careful handling…easy to trace」，代码可维护性获社区认可。

---

## 7. 待处理积压

| 事项 | 挂起时长 | 建议 |
|---|---|---|
| [#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686) | **26 天** | 高运营影响（每日 11 万次无效握手），建议优先审查 |
| [#9021](https://redirect.github.com/CopilotKit/CopilotKit/issues/9021) | 2 天 | 无关联修复 PR，建议认领或指派 |
| 文档堆栈：[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)（53 天）、[#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354)（52 天）、[#8382](https://redirect.github.com/CopilotKit/CopilotKit/pull/8382)（51 天）、[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)（46 天，**栈底**）、[#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456)（46 天）、[#8543](https://redirect.github.com/CopilotKit/CopilotKit/pull/8543)（40 天） | 40–53 天 | 堆栈式审查天然串行化，栈底不合并则上层冲突风险逐日上升，建议假期后集中清栈 |
| [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483)（44 天） | — | 明确标注「不合并」的永久 preview 分支，不计入待合并，但需与 main 保持同步 |
| 近期待审：[#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811)（18 天）、[#8896](https://redirect.github.com/CopilotKit/CopilotKit/pull/8896)（11 天）、[#8949](https://redirect.github.com/CopilotKit/CopilotKit/pull/8949) / [#8950](https://redirect.github.com/CopilotKit/CopilotKit/pull/8950)（各 6 天） | 6–18 天 | 均为高价值修复，正常节奏推进即可 |
| 关闭复盘：[#7209](https://redirect.github.com/CopilotKit/CopilotKit/pull/7209) | 108 天后关闭 | 建议留痕关闭原因，避免长期贡献者流失 |

Issue 侧无长期未响应项（3 条均为近两日新开），响应健康度良好。

---

**健康度小结：** 贡献者多样性高（本窗口 ≥10 位外部作者活跃），Issue 响应及时，但**审查吞吐是当前唯一显著瓶颈**——假期后第一周能否集中消化 20 条待合并 PR（尤其是 40 天以上的文档堆栈与 #8686），将是判断项目节奏恢复的关键指标。

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*