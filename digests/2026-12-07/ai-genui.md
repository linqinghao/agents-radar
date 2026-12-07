# 生成式 UI 生态日报 2026-12-07

> Issues: 29 | PRs: 72 | 覆盖项目: 4 个 | 生成时间: 2026-12-07 07:00 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告

**数据窗口**：2026-12-06 ~ 2026-12-07 | **覆盖项目**：a2ui、OpenUI、json-render、CopilotKit

---

## 一、生态全景

当前生成式 UI 生态整体处于**工程密集推进期而非发布期**——四个项目当日均无 Release，但 OpenUI 发版 PR 待合并（临近）、json-render 单日落地 6 个 PR、CopilotKit 15 个 PR 全部在途，生态处于“能力积累 → 集中释放”的临界点。**MCP 协议正在成为生成式 UI 的收敛层**：a2ui 起草扩展规范、json-render 一日补齐 Tasks/Elicitation/Events/WebMCP 四大能力、CopilotKit 已内置 MCP Apps 渲染器。与此同时，**多端扩张（Kotlin/Compose、Flutter、RN、终端 TUI）与运行时统一是两条并行主线**。值得注意的是，四个项目中有三个将“评审/分诊带宽不足”列为首要健康度瓶颈，标志着生态已从“功能稀缺”进入“贡献过剩、消化不足”的阶段。

---

## 二、各项目活跃度对比

| 项目 | Issue 动态（24h） | PR 动态（24h） | Release | 主导力量 | 贡献者特征 |
|---|---|---|---|---|---|
| **OpenUI** | 6 条（活跃 2 / 关闭 4，净 **-2**） | **32 条**（待合并 22 / 落地 10） | 0（发版 PR #1818 待合并） | 核心团队（Aditya/ankit-thesys） | 团队驱动 + 社区补位，出现垃圾流量 |
| **a2ui** | 16 条（活跃 15 / 关闭 1，净 **+14**） | 15 条（待合并 12 / 落地 3） | 0 | 社区自驱 | 外部贡献者跨语言协作，质量高 |
| **CopilotKit** | 6 条（活跃 6 / 关闭 **0**，周日效应） | 15 条（待合并 15 / 落地 **0**） | 0 | 核心 + 社区混合 | **约 14 位贡献者**（当日最多） |
| **json-render** | 1 条（新开 **0** / 关闭 1） | 10 条（待合并 4 / 落地 6） | 0 | **单维护者**（lahfir，10/10 条 PR） | bus factor = 1，社区参与趋近零 |

**关键读数**：
- **工程吞吐**：OpenUI（32 PR）> a2ui ≈ CopilotKit（15）> json-render（10，但落地率 60% 最高）
- **Issue 消化健康度**：OpenUI 是唯一净关闭项目；a2ui 流入（15/日）远超关闭（1/日），积压最重
- **合并效率**：json-render（当天开当天关）> OpenUI > a2ui > CopilotKit（待合并 PR 中位等待 **约 18 天**，4 个超 5 周）

---

## 三、共同关注的功能方向

### 1. MCP 协议深度集成（最强公约数，3/4 项目直接投入）
- **json-render**：单日落地 `mcp/tasks`（长任务状态机+协作取消）、`mcp/elicitation`（SEP-2322 MRTR 签名）、`mcp/events`（SEP-3415 游标轮询）、`mcp/webmcp` 四个子路径，属架构级跃迁
- **a2ui**：MCP 扩展规范 v1.0 草案（PR #4574）+ 社区请求 Kling AI MCP 异步媒体任务样例（#4632），规范层与应用层互为印证
- **CopilotKit**：`mcp-apps-renderer` 已成默认依赖——但其被强制安装引发瘦身诉求（#8115），说明 MCP 集成已从“要不要”进入“怎么装”的深度阶段

### 2. 多端/多语言扩张（4/4 项目）
- **OpenUI**：Kotlin/Compose 组件库（#1825）+ Vue/Angular/Svelte 迁移 lang-core 1.3，形成"5 框架”矩阵
- **CopilotKit**：Flutter 官方包已上 pub.dev（#8636）、RN Android 修复（#8110）、Angular/Svelte 行为对齐（#8685）
- **a2ui**：Kotlin Express 模块收束落地（#4268）+ Swift 性能优化（#4569）
- **json-render**：终端 TUI 包四件套进入评审——**生成式 UI 正在走出浏览器**

### 3. 流式渲染与数据正确性（生产化的技术底线）
- **a2ui**：mogera551 七篇评审系统性质疑流式渲染、截断恢复、surface 更新语义；`DataModel.set` 原子性缺陷获 Python/TS 双语言同日修复
- **OpenUI**：序列化器键损坏致数据往返损坏（#1850）、query 共享响应丢失（#1821）、混合状态快照（#1846）
- **CopilotKit**：RN Android 流式失败（#8110，修复滞留 38 天）、线程恢复正确性（#8075/#8076）

### 4. HITL 人机协同审批
- **CopilotKit**：per-call `followUp`（#8683，提案→确认→自动续跑）；**json-render**：Elicitation 表单/URL 模式 + tui-agent 审批流；**a2ui**：生成式 storyboard 审批工作流诉求（#4632）

---

## 四、差异化定位分析

| 维度 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| **功能侧重** | 跨语言 agent SDK、宏系统、协议规范严谨性 | 「语言即协议」定位、框架矩阵、OpenUI Cloud 后端 | MCP 生态工具层、终端渲染、Agent-native | 全栈应用框架、v2 聊天体验、多端生态 |
| **目标用户** | 多语言 agent 开发者、企业合规用户（如 Coolblue） | 前端框架用户、生态采用方（Nuxt UI GenUI 已以其语言为渲染契约） | CLI agent 开发者、MCP Apps host 集成方 | 生产级应用团队（React/RN/Flutter/Go runtime） |
| **技术路线** | Python/TS/Kotlin/Swift 多 SDK 并行，spec 驱动（UAX #31） | lang-core 统一运行时 + 各框架薄视图层，stacked-PR 工程范式 | 子路径模块化 + 紧跟 SEP 规范演进 | AG-UI 协议 + native runtimes（Go）+ 文档体系重构 |
| **成熟度短板** | 分诊积压（11 个 needs-triage）、安全依赖悬置 25 天 | Issue 噪声治理、长期悬置项（#1465 45 天零评论） | bus factor = 1、修复未发版（#393 用户仍受影响） | 评审积压、Go runtime CORS 无人在修 |

**一句话画像**：a2ui 做**协议与 SDK 的广度**，OpenUI 做**语言与框架的统一**，json-render 做**MCP 与终端的纵深**，CopilotKit 做**应用框架的成品度**。四者实际互补性大于竞争性。

---

## 五、社区热度与成熟度

- **社区互动最热**：CopilotKit（约 14 位贡献者、6 条 issue 全获评论回应、当日 issue→PR 闭环）——社区协作文化成熟，但**评审吞吐是明显短板**
- **工程强度最高**：OpenUI（32 PR/日、stacked-PR 纪律、净关闭 issue）——典型成长期画像，且出现垃圾流量与生态采用两个“知名度信号”
- **贡献质量最突出**：a2ui（外部贡献者跨语言协同修复、企业用户深度参与安全议题）——社区成熟但**分诊带宽跟不上流入速度**（净增 +14/日）
- **快速迭代但生态最薄**：json-render（单维护者、落地率最高、零外部参与）——工程速度与社区参与度严重失衡，长期可持续性存疑
- **共同短板**：三个项目明确报告评审/分诊瓶颈，**“贡献过剩、消化不足”是当前生态的结构性特征**，而非个别项目问题

---

## 六、值得关注的趋势信号

1. **MCP 成为生成式 UI 的事实收敛协议**。三家从规范（a2ui）、工具链、应用集成三个层面同步押注。**对开发者的参考**：构建 agent UI 时优先考虑 MCP 兼容性；关注 SEP-3415/SEP-2322 等新扩展的落地节奏。

2. **生成式 UI 出走浏览器**。终端 TUI（json-render）、Compose/Flutter/RN（OpenUI、CopilotKit）、多语言 SDK（a2ui）在同一天窗口内并行推进。**参考价值**：移动端与 CLI 是下一波 agent 交互的主战场，选型时应评估目标平台覆盖。

3. **生产化门槛从功能转向合规与一致性**。zod 安全公告阻塞企业审计（a2ui #4192）、Go runtime CORS 凭证缺失、依赖强制安装（CopilotKit #8115）、文档“承诺-兑现”漂移——用户的痛点已从“能不能跑”变为“敢不敢上生产”。**参考价值**：企业落地前需审查依赖链可审计性与跨框架行为一致性。

4. **流式渐进渲染被确认为核心价值**。a2ui 用户明确表述“流式回答全程白屏”类缺陷不可接受；三项目的本日 bug 高发区集中在流式/恢复/快照正确性。**参考价值**：流式语义正确性应作为框架选型的硬性测试项。

5. **发版窗口临近，是评估节点**。OpenUI（lang-core 1.3 + 三框架包 + 发版 PR 待合并）、json-render（TUI 包 + #393 修复需切 patch）、CopilotKit（v2 聊天主题批次）预计在近期集中发版。**参考价值**：一至两周内是四个项目的集中验证窗口，适合做选型 PoC。

6. **AI agent 开始参与开源维护本身**。a2ui 团队用 "Jessica's agent" 提交缺陷、json-render 为 agent 编写 `skills/SKILL.md` 技能文档——**生成式 UI 项目正在成为自身技术的第一批用户**，这是生态自证的最强信号。

---

*数据来源：四个项目 2026-12-06 ~ 2026-12-07 的 GitHub Issues/PR/Releases 动态摘要。各项目对“合并/关闭”的区分存在推断成分，以仓库实际状态为准。*

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报（2026-12-07）

> 数据窗口：过去 24 小时 | Issues 更新 16 条（新开/活跃 15，关闭 1）| PRs 更新 15 条（待合并 12，合并/关闭 3）| 新版本发布：0 个

---

## 一、今日速览

过去 24 小时共 31 条动态，其中 3 条为今日新建（Issue [#4634](https://redirect.github.com/a2ui-project/a2ui/issues/4634)、PR [#4635](https://redirect.github.com/a2ui-project/a2ui/pull/4635)、PR [#4633](https://redirect.github.com/a2ui-project/a2ui/pull/4633)），整体活跃度处于**中高水平且以社区自驱贡献为主**。本日无新版本发布（近期 Releases 为空），主线仍处于持续集成阶段。三条主线值得重点关注：① zod 3.x 安全公告 GHSA-mrhx-c7xc-m3w5 的升级讨论持续发酵（[#4192](https://redirect.github.com/a2ui-project/a2ui/issues/4192)，6 条评论，已悬置 25 天）；② `DataModel.set` 原子性缺陷在报告后约一天内获得 Python/TypeScript 双语言社区修复 PR；③ Kotlin 架构 PoC 收束，路线收敛至独立 Express 模块。需警惕的是：**12 个 PR 待评审、约 11 个 open issue 处于 needs-triage，评审与分诊带宽成为当前最明显的瓶颈**（issue 积压 24 小时净增 +14）。

---

## 二、项目进展

### 今日关闭/收束的 PR（3 个）

- **[#4266](https://redirect.github.com/a2ui-project/a2ui/pull/4266) / [#4267](https://redirect.github.com/a2ui-project/a2ui/pull/4267)（Kotlin PoC 双双关闭）**：两个作为 "Option 3 架构评估" 的 PoC（core/agent SDK API 骨架、legacy Express 升级到 v1.0）关闭，标志着 Kotlin 路线的技术评估**完成收束**，方向确定收敛到独立、轻量的 v1.0 Express 模块方案 [#4268](https://redirect.github.com/a2ui-project/a2ui/pull/4268)（该 PR 保持开放并持续活跃）。
- **[#4453](https://redirect.github.com/a2ui-project/a2ui/pull/4453)（samples 修复）**：修复三个样例 agent 在 ADK SSE 模式下重复读取响应文本的问题（partial 事件 + `partial=False` 终事件导致文本重复）。该 PR 在 "needs review" 状态停留 **7 天** 后于今日转入关闭状态（数据未区分合并/未合并关闭，建议关注最终落点）。
- Issue 侧关闭 1 条：[#4629](https://redirect.github.com/a2ui-project/a2ui/issues/4629)（要求支持 zod 4）当日关闭，与 [#4192](https://redirect.github.com/a2ui-project/a2ui/issues/4192) 的 stopgap 方案高度关联，疑似并入同一处理轨道（零评论关闭，关闭原因待确认）。

### 今日新增/活跃的关键 PR

- **[#4635](https://redirect.github.com/a2ui-project/a2ui/pull/4635)**：gspencergoog 对 Issue [#4634](https://redirect.github.com/a2ui-project/a2ui/issues/4634) 的**同日响应**，同步 agent SDK 蓝图的 `implemented_features` pin——维护者响应速度的正面信号。
- **[#4633](https://redirect.github.com/a2ui-project/a2ui/pull/4633)（Python）+ [#4631](https://redirect.github.com/a2ui-project/a2ui/pull/4631)（TS）**：分别修复 #4628 的 `DataModel.set` 原子性问题，两位贡献者在 issue 中明确分工，协同规范。
- 宏系统栈持续推进：[#4533](https://redirect.github.com/a2ui-project/a2ui/pull/4533)（TransformerPipeline + 宏安全流式）、[#4534](https://redirect.github.com/a2ui-project/a2ui/pull/4534)（隐藏基础函数/压缩提示词）、[#4535](https://redirect.github.com/a2ui-project/a2ui/pull/4535)（ADK/A2A 异步宏）、[#4551](https://redirect.github.com/a2ui-project/a2ui/pull/4551)（DefaultCatalogSimplifier）——Python agent SDK 宏体系是当前最大的功能推进线。
- 其他活跃：[#4574](https://redirect.github.com/a2ui-project/a2ui/pull/4574)（MCP 扩展规范 v1.0 草案）、[#4598](https://redirect.github.com/a2ui-project/a2ui/pull/4598)（web_core 动态绑定类型导出，closes #4571）、[#4569](https://redirect.github.com/a2ui-project/a2ui/pull/4569)（Swift 静态列表校验性能）、[#4575](https://redirect.github.com/a2ui-project/a2ui/pull/4575)（triage UI 改进）。

**进展量化**：今日落地以“收束与修复准备”为主（3 PR 关闭 + 1 issue 关闭 + 2 个修复 PR 提交），功能合并吞吐受评审带宽制约；issue 侧净增 +14，消化速度明显滞后于流入速度。

---

## 三、社区热点

1. **[#4192](https://redirect.github.com/a2ui-project/a2ui/issues/4192)（6 条评论，本窗口最多）**——zod 4 安全 stopgap。企业用户 hanatanawi-coolblue（Coolblue）在共享 chat 包中同时使用 `@a2ui/react` 与 `@a2ui/web_core`，因 zod 3.x 存在无修复路径的公告 GHSA-mrhx-c7xc-m3w5，`pnpm audit` 类安全门禁无法通过。诉求核心：**生产用户的合规可审计性**。P2 标签已打但 25 天未落地，是当前最热的悬置议题；关联 issue #4629 今日关闭进一步聚焦了讨论。
2. **mogera551 的 Express 深度评审系列（7 篇，集中两天内提交）**：[#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619)、[#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620)、[#4621](https://redirect.github.com/a2ui-project/a2ui/issues/4621)、[#4622](https://redirect.github.com/a2ui-project/a2ui/issues/4622)、[#4623](https://redirect.github.com/a2ui-project/a2ui/issues/4623)、[#4626](https://redirect.github.com/a2ui-project/a2ui/issues/4626)、[#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627)。系统性质疑 Express 提示词与协议在**流式渲染、截断恢复、surface 更新语义**上的可靠性缺口，是高质量的一线实践反馈。
3. **#4628 → 双语言修复协作**：报告者 Aniurm 自提 Python 修复 #4633，hualu00 提 TS 修复 #4631 并在 PR 中注明分工，体现社区贡献的成熟度。
4. **[#4632](https://redirect.github.com/a2ui-project/a2ui/issues/4632)**：请求增加 Kling AI (Global) MCP 的生成式 storyboard 审批 + 异步媒体任务样例，明确将 A2UI 定位为“超越纯文本聊天”的高价值交互层。

---

## 四、Bug 与稳定性（按影响面排序，均为本窗口内活跃）

| 严重度 | Issue | 问题 | 修复状态 |
|---|---|---|---|
| 高（数据完整性） | [#4628](https://redirect.github.com/a2ui-project/a2ui/issues/4628) | Python `a2ui_core` 的 `DataModel.set` 沿路径就地变更容器，索引超 10000 等后段失败时留下**部分变更残留**（已创建容器/已补齐列表不回滚） | ✅ 已有 fix PR：[#4633](https://redirect.github.com/a2ui-project/a2ui/pull/4633)（Python）、[#4631](https://redirect.github.com/a2ui-project/a2ui/pull/4631)（TS），均待评审 |
| 中（UI 布局） | [#4613](https://redirect.github.com/a2ui-project/a2ui/issues/4613) | web_core 中 `ChoicePicker`（chips 样式）在 `Row` 内占满整行、挤压兄弟组件（`@a2ui/lit` 0.17.0 + v1.0 基础目录，dogfooding 发现） | ❌ 暂无 fix PR |
| 中（校验正确性） | [#4606](https://redirect.github.com/a2ui-project/a2ui/issues/4606) | `length` 检查按 UTF-16 code unit 计数（BMP 外字符计 2），与 JSON Schema 的 code point 语义不一致，非 BMP 字符表单校验错误 | ❌ 暂无 fix PR |
| 中（校验正确性） | [#4607](https://redirect.github.com/a2ui-project/a2ui/issues/4607) | `email` 检查的正则拒绝合法地址（如 `o'brien@example.com`） | ❌ 暂无 fix PR |
| 低（流程/元数据） | [#4634](https://redirect.github.com/a2ui-project/a2ui/issues/4634) | Agent SDK 三个 codebase 蓝图的 feature pin 落后一个 commit，合规检查脚本报错 | ✅ 同日 fix PR [#4635](https://redirect.github.com/a2ui-project/a2ui/pull/4635) |
| 依赖安全 | [#4192](https://redirect.github.com/a2ui-project/a2ui/issues/4192) | zod 3.x 的 GHSA-mrhx-c7xc-m3w5（无界数组验证，zod 4.6.6 修复），下游无法通过 audit 门禁 | ⏳ 讨论中，无 fix PR |

另注：[#4609](https://redirect.github.com/a2ui-project/a2ui/issues/4609) 属规范一致性缺口而非运行时 bug——UAX #31 component-id 规则未写入 `common_types.json` 与 eval 系统提示词，导致约 **19% 的 LLM 输出因 kebab-case id 校验失败**，对 eval 基线数据可信度影响显著。

---

## 五、功能请求与路线图信号

- **Express / 提示词可靠性**（mogera551 系列 ×7）与开放中的 [#4268](https://redirect.github.com/a2ui-project/a2ui/pull/4268)（Kotlin Express 模块）、[#4534](https://redirect.github.com/a2ui-project/a2ui/pull/4534)（提示词压缩/示例过滤）主题高度重合 → **下一轮 prompt/协议修订的强信号**，其中流式语义（#4627 语句顺序、#4619 截断信号、#4620 断连重建）最可能优先纳入。
- **MCP 生态扩张**：规范层面 [#4574](https://redirect.github.com/a2ui-project/a2ui/pull/4574)（A2UI MCP 扩展规范 v1.0）+ 应用层面 #4632（Kling AI 异步媒体任务样例）相互印证，MCP 是明确的路线图方向。
- **依赖升级**：#4192 已带 P2 标签，zod ^4.6.6 + `"zod/v3"` 导入的 stopgap 方案有望随下个 patch 版本落地（影响 0.15.0–0.17.0 全线 TS 包）。
- **低成本高收益修复**：#4609（补齐 UAX #31 规则到 schema 与 eval prompt）改动小、可回收约 19% 的 eval 失败率，纳入近期版本概率高。
- **内部工程投入**：Python 宏系统栈（#4533/#4534/#4535/#4551）、Swift 性能（#4569）、分诊工具链（#4575，含 PR 体量展示与 triage bot 改进）显示项目在规模化维护工具上的持续投入。

---

## 六、用户反馈摘要

- **生产合规痛点**（#4192）：企业级用户在生产共享包中被安全门禁阻塞近一个月，对 A2UI 本身评价正面（"thanks for all the work"），但对依赖链可审计性有硬性要求。
- **内部 dogfooding**（#4613/#4609）：团队在实际 agent chat UI 中使用 `@a2ui/lit` + v1.0 基础目录，暴露真实布局与规范执行缺口；部分 issue 由 "Jessica's agent" 提交，显示团队已用 AI agent 参与缺陷上报流程。
- **国际化严谨性**（jwcarman，#4606/#4607）：对正则与 Unicode 计数语义的考究，反映全球化用户对表单校验正确性的要求在提升。
- **流式渐进渲染的高期待**（mogera551 系列）："流式回答把 root 放在最后导致全程白屏"类反馈表明，用户将**渐进式渲染视为 A2UI 相对纯文本聊天的核心价值**。
- **创作型高价值场景**（Wlain，#4632）：生成式视频/多镜头工作流被明确表述为 A2UI 的差异化用例。
- **社区贡献质量**：Aniurm、hualu00（同时是已关闭 PR #4453 的作者）等外部贡献者跨语言快速响应缺陷，贡献生态健康。

---

## 七、待处理积压

- **🔴 最优先**：[#4192](https://redirect.github.com/a2ui-project/a2ui/issues/4192)——安全相关、P2、6 条评论、开放 **25 天**，企业用户持续追问，建议尽快给出 stopgap 落地或明确版本计划。
- **🟠 高关注**：[#4268](https://redirect.github.com/a2ui-project/a2ui/pull/4268)（Kotlin v1.0 Express 模块）开放 **20 天**，是 Kotlin 路线唯一的承载 PR；#4628 的两个修复 PR（[#4633](https://redirect.github.com/a2ui-project/a2ui/pull/4633)/[#4631](https://redirect.github.com/a2ui-project/a2ui/pull/4631)）应尽快评审以防跨 SDK 行为分叉。
- **🟡 评审队列**：开放 3–4 天未合入的 [#4574](https://redirect.github.com/a2ui-project/a2ui/pull/4574)、[#4569](https://redirect.github.com/a2ui-project/a2ui/pull/4569)（已 assigned-for-triage）、[#4575](https://redirect.github.com/a2ui-project/a2ui/pull/4575)、[#4598](https://redirect.github.com/a2ui-project/a2ui/pull/4598)；宏系统栈四个 PR 相互依赖，建议成栈评审。
- **🟡 分诊积压**：约 11 个 open issue 带 `needs-triage`（#4606、#4607、#4613 及 mogera551 全系列等），建议 triage bot/维护者集中消化。
- **结构性提醒**：issue 流入（15/日）远超关闭（1/日），PR 评审延迟已有实证（#4453 在 review 队列滞留 7 天）。**当前项目健康度呈现"社区贡献活跃、修复响应快、但评审/分诊吞吐不足"的画像**——扩大评审带宽（包括利用 #4575 正在改进的 triage 工具链）是维持健康度的关键杠杆。

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目日报 · 2026-12-07

**仓库**：[thesysdev/openui](https://github.com/thesysdev/openui) | **数据窗口**：过去 24 小时

---

## 1. 今日速览

项目处于高强度工程推进期：过去 24 小时 PR 活动达 **32 条**（22 条待合并、10 条合并/关闭），Issue 6 条（2 新增/活跃、4 关闭），无新版本发布。主线十分清晰——核心团队（Aditya-thesys、ankit-thesys）正集中完成「多框架语言包迁移至 lang-core 1.3 渲染运行时」的收官工作，Vue / Angular / Svelte 三大框架的配套 examples PR（#1852-#1854）**同日新开**，通常意味着框架包迁移已进入收尾阶段。社区侧贡献活跃（2 个外部 fix/治理 PR），但同日出现集中垃圾流量（3 个 spam Issue + 1 个可疑 PR 被清理），自动化治理已在路上。**整体活跃度：高；健康度：良好，但需注意 Issue 噪声治理与 triage 响应速度。**

---

## 2. 版本发布

本日无新 Release。**发版前兆明确**：Changesets 发版 PR [#1818](https://redirect.github.com/thesysdev/openui/pull/1818)（12-05 由机器人开启）仍处待合并状态，叠加今日密集的 examples/模板更新（[#1819](https://redirect.github.com/thesysdev/openui/pull/1819)、#1852-#1854），预计下一次 npm 发版（含 lang-core 1.3 及各框架语言包）已临近。

---

## 3. 项目进展

### 主线一：多框架统一运行时迁移（当前最重工程）
- [#1802 (vue-lang)](https://redirect.github.com/thesysdev/openui/pull/1802) 与 [#1803 (angular-lang)](https://redirect.github.com/thesysdev/openui/pull/1803) 今日持续更新：将两个语言包重建为 `@openuidev/lang-core/runtime` 之上的薄视图层，功能对齐 react-lang（`$state`、query/mutation 等）。
- 配套 examples 今日集中落地：[#1852 (svelte)](https://redirect.github.com/thesysdev/openui/pull/1852)、[#1853 (vue)](https://redirect.github.com/thesysdev/openui/pull/1853)、[#1854 (angular)](https://redirect.github.com/thesysdev/openui/pull/1854)，统一采用 TanStack AI chat + OpenUI Cloud 后端（`THESYS_API_KEY`、Chat Completions SSE）。
- 整体呈典型 stacked-PR 结构：#1800（web-core 基础）→ #1801/#1802/#1803（框架包）→ 今日的 examples 层。**按「核心 → 框架包 → 示例 → 发版」的常规节奏推断，该工程已进入后半程。**

### 主线二：移动端（Kotlin / Compose）扩张
- [#1825](https://redirect.github.com/thesysdev/openui/pull/1825) 持续推进：新增 `intelligent-ui-kotlin` 库，将 Intelligent UI 组件库以 Jetpack Compose 视图形式交付（`io.github.thesysdev:openui-intelligent-ui`，minSdk 26，无 Material 依赖），stack 于 #1799（kotlin-lang）之上。

### 主线三：官网/文档收官
- [#1839](https://redirect.github.com/thesysdev/openui/pull/1839)（全站统一按钮三样式 + one-shot 页面打磨）于 12-06 合并/关闭，其下游 stack [#1848](https://redirect.github.com/thesysdev/openui/pull/1848)（重建 Observability 文档页）继续接力。
- **积压清理**：三个历史网站 PR 同日关闭——[#1694](https://redirect.github.com/thesysdev/openui/pull/1694)（11-22）、[#1696](https://redirect.github.com/thesysdev/openui/pull/1696)（11-22）、[#891](https://redirect.github.com/thesysdev/openui/pull/891)（7 月，悬置 4 个月+），推测被标准按钮/新版块工作合并或取代。

### 主线四：维护与 CI
- [#1851](https://redirect.github.com/thesysdev/openui/pull/1851)：Swift CI 工作流仅在 Swift 相关变更时触发（此前一次 lockfile 更新即触发完整 macOS 任务），并跳过一个间歇性失败测试。
- [#1819](https://redirect.github.com/thesysdev/openui/pull/1819)：CLI 模板、overlays 与 examples 全量刷新至最新 `@openuidev/*` 依赖。

---

## 4. 社区热点

1. **[#1824](https://redirect.github.com/thesysdev/openui/issues/1824) — 请求将 Nuxt UI GenUI 收录进 ADOPTERS.md**（2 条评论，本日评论最多的 Issue，已关闭）。
   诉求背后是重要的**生态信号**：Nuxt UI GenUI 是面向 Nuxt 4 / Nuxt UI 4 的开源 GenUI 框架，**采用 OpenUI Lang 作为渲染契约**，通过 `@openuidev/vue-lang` 将流式模型输出渲染到组件白名单注册表。第三方项目将 OpenUI 语言的规范作为依赖，说明其正从「库」向「协议/标准」演进。该 Issue 已于 12-06 关闭，通常意味着收录动作已完成。

2. **[#1821](https://redirect.github.com/thesysdev/openui/issues/1821) — Query 共享响应丢失 Bug**（1 条评论，OPEN）：高质量深度报告，详见第 5 节。

3. **垃圾流量与治理（本日现象级事件）**：同一账号在 12-06 集中提交 3 个无效 Issue——[#1836](https://redirect.github.com/thesysdev/openui/issues/1836)、[#1837](https://redirect.github.com/thesysdev/openui/issues/1837)、[#1834](https://redirect.github.com/thesysdev/openui/issues/1834)（内容为模拟支付/短信诈骗样本），全部被标记 invalid 并关闭；同日可疑 PR [#1855](https://redirect.github.com/thesysdev/openui/pull/1855)（「Rename SECURITY.md to Deactivate licence」，标题与内容不符）当日开当日关。社区贡献者 vishxrad 随即提交 [#1835](https://redirect.github.com/thesysdev/openui/pull/1835)：改造 `label-issues.yml`，将空 body / 未填模板的 Issue 自动标记 `invalid` 并以 `not_planned` 关闭。**项目知名度提升与维护负担上升并存，治理自动化是及时响应。**

---

## 5. Bug 与稳定性（按严重程度排列）

| 严重度 | 问题 | 状态 | 修复进展 |
|---|---|---|---|
| **高** | [#1850](https://redirect.github.com/thesysdev/openui/pull/1850) lang-core 序列化器键损坏：`{"first-name": "Ada"}` 被序列化为 `{first-name: "Ada"}`，重解析时变成减法表达式或键被静默丢弃——parse → serialize → parse 往返后**数据损坏** | Fix PR 已提交（社区 CJstate） | OPEN，待 review |
| **中高** | [#1821](https://redirect.github.com/thesysdev/openui/issues/1821) Query 去重场景：两个相同工具调用的 QueryNode 共享一个 pending promise，发起语句消失时**共享响应被丢弃**（lang-core 1.2.1，Node 24/macOS） | Issue OPEN，**尚无 fix PR** | 待 triage |
| **中高** | [#1846](https://redirect.github.com/thesysdev/openui/pull/1846) 挂载的 renderer 接收新 `initialState` 时，`onStateUpdate` 回调携带**混合快照**（新表单值 + 旧 `$` 绑定），应用若持久化该 payload 会存入从未存在的状态 | Fix PR 已提交（ankit-thesys） | OPEN，stack 待理 |
| **中** | [#1842](https://redirect.github.com/thesysdev/openui/pull/1842) svelte-lang 性能退化：每次按键在**每个元素**上触发 effect，回复越长输入越卡 | Fix PR 已提交（ankit-thesys） | OPEN，stack 于 #1801 |
| **低** | CI 间歇性失败测试（Swift 包），在 [#1851](https://redirect.github.com/thesysdev/openui/pull/1851) 中临时跳过 | PR OPEN | 临时绕过，待根治 |

**小结**：本日报告的 4 个实质 Bug 中 3 个已有修复 PR 且响应迅速（其中 1 个来自社区），仅 #1821 尚无修复动作，是当前最需要维护者关注的稳定性缺口。

---

## 6. 功能请求与路线图信号

- **svelte-lang 升级（#1465 → 已被官方路线覆盖）**：社区用户请求将 svelte-lang 迁至 lang-core 1.0 并自愿贡献 PR（详见第 7 节）；而官方 stack（#1801 + [#1852](https://redirect.github.com/thesysdev/openui/pull/1852)）已在推进 **svelte-lang 1.3**，需求将被官方实现直接满足，**基本确定进入下一版本**。
- **移动端**：[#1825](https://redirect.github.com/thesysdev/openui/pull/1825)（Compose 版 Intelligent UI 组件库）表明 Kotlin/Android 是明确的路线图方向，与 React/Vue/Angular/Svelte 四端形成「5 框架」矩阵。
- **推理内容流式渲染（#594）**：6 月的社区 PR 今日重新活跃，实现 `ReasoningMessage` 与 `REASONING_*` 事件序列（关联 [#414](https://redirect.github.com/thesysdev/openui/issues/414)），**悬置 6 个月后出现活动迹象**，值得观察是否被纳入近期发版。
- **CI 治理（#1835）**：垃圾 Issue 自动关闭工作流，直接回应本日 spam 泛滥，大概率近期合并。
- **下一版本预测**（推断）：lang-core 1.3 + vue/angular/svelte-lang 1.3 + 对应 examples + #1850/#1846/#1842 三个修复搭车，经 #1818 发版 PR 落地。

---

## 7. 用户反馈摘要

- **深度使用 query/mutation 系统的用户存在真实痛点**：#1821 的报告精确到 query-manager 边界、共享 promise 与语句生命周期，说明已有用户在生产级交互场景中使用查询去重，对**响应一致性的正确性**敏感。
- **Svelte 生产用户被旧版本运行时卡住**（#1465）：用户在 Svelte 5 应用中集成 OpenUI 视图，静态渲染可用但需要 1.0 运行时的**表单（forms）能力**，且明确表示愿意提交 PR——是高价值、高意愿的贡献者信号。
- **生态采用是本日最强正面信号**（#1824）：Nuxt 生态项目以 OpenUI Lang 为「渲染契约」，验证了语言规范作为集成接口的可移植性。
- **负面信号**：垃圾 Issue/PR 流量（同一账号 3 条诈骗样本 Issue）显示项目曝光度上升带来的维护成本；核心 Issue（#1821）评论仅 1 条，triage 深度有待加强。

---

## 8. 待处理积压

| 条目 | 悬置时长 | 风险/价值 | 建议 |
|---|---|---|---|
| [#1465](https://redirect.github.com/thesysdev/openui/issues/1824)（svelte-lang 升级，贡献者明确愿提 PR） | **45 天 0 评论**（10-23 创建，今日有活动） | 贡献者意愿可能流失，或与官方 #1801 重复劳动 | 维护者尽快回复，指引其参与 #1801/#1852 或认领子任务 |
| [#594](https://redirect.github.com/thesysdev/openui/pull/594)（reasoning 流式渲染） | **6 个月+**（6-03 创建，今日更新） | 对应 AG-UI 协议完整性（#414） | 今日复活是合并窗口，建议优先 review |
| [#1821](https://redirect.github.com/thesysdev/openui/issues/1821)（Query 共享响应丢失） | 新报，**无 fix PR、无维护者回复** | 数据正确性问题，影响 query 去重场景 | 尽快 triage 并确认是否影响 1.3 runtime |
| [#1818](https://redirect.github.com/thesysdev/openui/pull/1818)（Changesets 发版 PR） | 2 天 | 发版动作被阻塞 | 结合 #1852-#1854 examples 完成度决定合并时机 |

---

**健康度小结**：本日数据呈现「核心团队高强度推进主线 + 社区贡献补位 + 垃圾流量需治理」的典型成长期开源项目画像。多框架统一运行时迁移接近收尾、Kotlin 端扩张、发版临近是三个最强信号；建议维护者优先补上 #1821 的 triage 和 #1465 / #594 两个长期悬置条目的回应，避免高价值贡献者流失。

*数据来源：GitHub（thesysdev/openui），统计窗口 2026-12-06 ~ 2026-12-07。带「推测/推断」标注的内容为基于 PR stack 结构与常规发版节奏的分析判断。*

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render 项目动态日报
**仓库**: [vercel-labs/json-render](https://github.com/vercel-labs/json-render) | **日期**: 2026-12-07

| 指标 | 数值 |
|---|---|
| PR 更新（24h） | 10 条（待合并 4 / 已合并·关闭 6） |
| Issue 更新（24h） | 1 条（新开 0 / 关闭 1） |
| 新版本发布 | 0 |
| 活跃贡献者 | 1 人（lahfir，覆盖全部 PR 活动） |

---

## 一、今日速览

过去 24 小时项目呈现**维护者高强度驱动、外部社区低参与**的鲜明反差：单日 10 条 PR 活动中 6 条落地（其中 [#525](https://redirect.github.com/vercel-labs/json-render/pull/525) 与 Issue [#393](https://redirect.github.com/vercel-labs/json-render/issues/393) 的关闭相互印证，判断为合并），合并节奏极快（多数 PR 创建当天即关闭）。今日工作呈两条主线：一是 **`@json-render/mcp` 完成协议层模块化**——Tasks、Elicitation、Events、WebMCP 四个 agnostic 子路径集中落地；二是**全新终端渲染包 `@json-render/tui`** 以 4 个垂直堆叠的 PR 进入评审。无新版本发布，已合并的修复尚未触达用户。唯一外部用户声音是存在 57 天的高影响 bug #393 被关闭。

---

## 二、项目进展

### 1. MCP 协议层模块化（今日落地的核心变更，5 个关闭 PR）

- **[#530](https://redirect.github.com/vercel-labs/json-render/pull/530) `mcp/tasks` 子路径**：新增 `createTaskStore` / `registerTaskTool` / `registerTasksUpdateHandler`，覆盖长运行任务状态机、协作式取消、运行中 `input_required` 暂停。
- **[#531](https://redirect.github.com/vercel-labs/json-render/pull/531) `mcp/elicitation` 子路径**：表单模式与 URL 模式 Elicitation、客户端能力探测、SEP-2322 MRTR 签名 `requestState` 令牌。
- **[#532](https://redirect.github.com/vercel-labs/json-render/pull/532) `mcp/events` 子路径**：实现 SEP-3415 `events/list`、游标索引 `events/poll` 与推送流，提供可复用的事件 broker（`createEventHub`）。
- **[#536](https://redirect.github.com/vercel-labs/json-render/pull/536) `mcp/webmcp` 子路径**：浏览器侧在 `document.modelContext` 上注册客户端工具（`defineWebMcpTool` 等），含 Zod schema 转换。
- **[#525](https://redirect.github.com/vercel-labs/json-render/pull/525) `createMcpApp` 修复**：重建工具输入 schema（保留 `state`/`on`/`watch`、拒绝未知属性）、以 `isError: true` 显式返回校验错误、缩短默认工具描述。

**意义评估**：`@json-render/mcp` 从单一 `createMcpApp` 入口演进为覆盖 MCP 规范主要扩展（Tasks / Elicitation / Events）+ 浏览器 WebMCP 的可组合子路径集合。长任务、人机确认、服务端事件订阅这三个 Agentic UI 的核心能力在一日内全部补齐，属于**架构级跃迁**。

### 2. 测试稳定性

- **[#524](https://redirect.github.com/vercel-labs/json-render/pull/524)（已关闭）**：修复 StateStore 适配器测试的顺序依赖（改为 suite hook 创建 spec）与 docs route 测试的端口竞争（服务器自选端口）。是 [#139](https://redirect.github.com/vercel-labs/json-render/issues/139)、[#363](https://redirect.github.com/vercel-labs/json-render/issues/363) 的后续，纯 CI 噪声治理。

### 3. TUI 新包（评审中，4 个 OPEN PR，今日均有更新）

| PR | 层级 | 内容 |
|---|---|---|
| [#533](https://redirect.github.com/vercel-labs/json-render/pull/533) | 基础层 | spec schema（含 `state`/`on`/`visible`/`repeat`/`watch`）、16 组件 catalog、`./server` 子路径、JSONL 会话有限状态机 |
| [#526](https://redirect.github.com/vercel-labs/json-render/pull/526) | 运行时层 | immediate-mode 布局引擎、可聚焦 `Button` 原语、16 个 widget renderers、modal 隔离与焦点恢复、`runTui`/`createTestTui` |
| [#527](https://redirect.github.com/vercel-labs/json-render/pull/527) | 示例层 | `examples/tui-agent` CLI：审批流、diff picker、service inspector、`--stream`/`--inline`、结构化 JSON 退出输出 |
| [#528](https://redirect.github.com/vercel-labs/json-render/pull/528) | 文档层 | `packages/tui/README.md`、`skills/tui/SKILL.md`、`/docs/api/tui` 及导航更新 |

四个 PR 构成 schema → runtime → example → docs 的垂直切片，编号与内容依赖关系提示**评审应从 #533 开始按序进行**。

**整体推进评估**：单日关闭 6 个 PR + 解决 1 个高影响 bug，MCP 包完成重构、TUI 包进入冲刺，项目显著向前。扣分项：全部变更尚未发布。

---

## 三、社区热点

- **今日唯一 Issue 动态是 [#393](https://redirect.github.com/vercel-labs/json-render/issues/393) 的关闭**（shteynu 于 2026-10-10 提出，2026-12-06 关闭，评论 0、👍 0）。报告指出 `createMcpApp` 剥离 `state`/`on`/`watch`、超长工具描述被 host 截断导致 catalog 不可见——两者叠加使"大多数生成的 UI 在 MCP Apps host 中以空白或惰性状态到达"。
- **背后诉求**：MCP Apps host 集成方期望工具调用式 UI 生成"开箱即用"，问题被 [#525](https://redirect.github.com/vercel-labs/json-render/pull/525) 精准修复。
- 当前"最热"的进行时讨论是 4 个 TUI PR（12-07 均有更新），但 PR 评论数据缺失，无法评估评审深度。
- **客观结论**：社区互动量（新 Issue、评论、反应）趋近于零，热度完全由维护者单方面产出驱动。健康度需分两个维度看：工程速度高，社区参与度低。

---

## 四、Bug 与稳定性

今日**新报告 bug：0**。已处理问题按严重程度排列：

1. **【高，已修复】** [#393](https://redirect.github.com/vercel-labs/json-render/issues/393)：`createMcpApp` 输入 schema 剥离 `state`/`on`/`watch`、允许未知属性、静默吞掉校验失败、工具描述埋没 catalog——核心场景（MCP Apps host 生成 UI）大面积失效。**修复 PR：[#525](https://redirect.github.com/vercel-labs/json-render/pull/525)（已关闭，判断为合并）**。注意：修复未随版本发布，0.21.0 用户仍受影响。
2. **【中低，已修复】** StateStore 测试顺序依赖 + docs route 端口竞争导致的 CI flake。**修复 PR：[#524](https://redirect.github.com/vercel-labs/json-render/pull/524)（已关闭）**。仅影响 CI 稳定性，不涉及运行时行为。

无崩溃或回归类报告。

---

## 五、功能请求与路线图信号

今日无用户提出的新功能请求（0 新 Issue）。路线图信号全部来自维护者 PR：

- **TUI 是明确的下一站**：#533/#526/#527/#528 四件套已覆盖 schema、运行时、示例、文档全链路，一旦合并，`@json-render/tui` 大概率随下一个 minor 版本（0.22 量级）面世。
- **Agent-native 定位加深**：[#528](https://redirect.github.com/vercel-labs/json-render/pull/528) 引入 `skills/tui/SKILL.md`（面向 AI agent 的技能文档），结合 MCP 生态投入，项目正持续把自己塑造成"给 agent 用的 UI 层"。
- **紧跟 MCP 规范演进**：SEP-3415（Events）、SEP-2322（Elicitation MRTR）被主动实现，预计后续会继续跟进 MCP 新扩展规范。
- **目标场景清晰**：[#527](https://redirect.github.com/vercel-labs/json-render/pull/527) 的 tui-agent（流式 patch、审批流、diff picker、跨进程 MCP 控制）表明"CLI agent + json-render UI"是被瞄准的核心用例。

---

## 六、用户反馈摘要

本期可提取的用户反馈样本极少（Issue 评论数为 0，PR 评论数据缺失），仅能从 #393 正文提炼：

- **痛点**：MCP Apps host 集成方拿到的 UI 大量为空或无响应；长工具描述在 host 端被截断，catalog 不可见；校验失败被静默吞掉，排障极其困难。
- **使用场景**：flat-tree catalog、MCP Apps host 环境下的工具调用式 UI 生成。
- **修复后的预期体验**：`state`/`on`/`watch` 得以保留、未知属性被提前拒绝、`isError: true` 显式上报校验错误、短描述确保 catalog 在 host 截断限制内可见。

> 建议：当前用户声音几乎全部通过 Issue 正文而非评论区传递，维护者可在后续 Release Note 中主动征集 host 集成方对 #525 修复效果的验证反馈。

---

## 七、待处理积压

- **评审积压（即时）**：4 个 TUI PR（[#533](https://redirect.github.com/vercel-labs/json-render/pull/533)、[#526](https://redirect.github.com/vercel-labs/json-render/pull/526)、[#527](https://redirect.github.com/vercel-labs/json-render/pull/527)、[#528](https://redirect.github.com/vercel-labs/json-render/pull/528)）待合并，且相互依赖、垂直堆叠，拖延评审将推高 rebase 成本。
- **发版积压（优先级最高）**：数据窗口内无任何 Release 记录，而 #525（#393 的修复）及 4 个 MCP 新子路径均已落地。**切一个包含 #525 的 patch 版本是当前性价比最高的动作**——0.21.0 用户仍在承受"生成 UI 为空"的高影响 bug。
- **响应时效**：#393 从报告到修复耗时约 57 天（2026-10-10 → 2026-12-06）。虽已解决，但对"MCP Apps host 集成受阻"级别的问题而言周期偏长，建议对此类标签提高优先级。
- **结构性风险**：当日 10/10 条 PR 均出自 lahfir，bus factor = 1；外部评论与反应数据趋近于零。长期看建议通过 example 贡献入口、good-first-issue 等方式扩大参与面。

---

*数据来源：GitHub Issues / PR / Releases API（截至 2026-12-07）。"已合并/关闭"项中合并与否为基于上下文的推断，以仓库实际状态为准。*

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目动态日报

**日期：2026-12-07** | 数据窗口：过去 24 小时 | 仓库：[CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 1. 今日速览

今日无新版本发布，Issue 与 PR 呈"只进不出"状态：6 条 Issue 全部活跃/新开、0 关闭，15 条 PR 全部待合并、0 合并——考虑到统计窗口主要覆盖周日，这大概率是周末效应而非维护停滞（今日新开的 3 条 Issue 均已获得评论回应，分诊仍在运转）。活跃面健康：今日新增 3 条 Issue（[#8681](https://redirect.github.com/CopilotKit/CopilotKit/issues/8681)、[#8682](https://redirect.github.com/CopilotKit/CopilotKit/issues/8682)、[#8684](https://redirect.github.com/CopilotKit/CopilotKit/issues/8684)）和 2 个 PR（[#8683](https://redirect.github.com/CopilotKit/CopilotKit/pull/8683)、[#8685](https://redirect.github.com/CopilotKit/CopilotKit/pull/8685)），其中 #8681 从报告到修复 PR 提交（#8685）在**同一天内闭环**；窗口内共有约 14 位不同贡献者参与。风险面集中在评审吞吐：待合并 PR 中位等待时长约 18 天，4 个已超过 5 周，是当前最突出的健康度瓶颈。

*（本期无 Release，"版本发布"一节省略。）*

---

## 2. 项目进展

**今日 0 个 PR 合并、0 个 Issue 关闭，主分支净落地进展为零。** 实际进展全部发生在待合并管道中——15 个 open PR 在窗口内全部有更新，构成如下：

| 类别 | 数量 | 条目 |
|---|---|---|
| Bug 修复 | 7 | [#8679](https://redirect.github.com/CopilotKit/CopilotKit/pull/8679)（v2 回答文本被折叠）、[#8685](https://redirect.github.com/CopilotKit/CopilotKit/pull/8685)（Angular 拖拽误判，今日提交）、[#8678](https://redirect.github.com/CopilotKit/CopilotKit/pull/8678)（连接指示器旁 run 光标）、[#8680](https://redirect.github.com/CopilotKit/CopilotKit/pull/8680)（文档 @​ag-ui pin 漂移 + CI 防回归）、[#8075](https://redirect.github.com/CopilotKit/CopilotKit/pull/8075)、[#8076](https://redirect.github.com/CopilotKit/CopilotKit/pull/8076)（线程恢复正确性）、[#8110](https://redirect.github.com/CopilotKit/CopilotKit/pull/8110)（RN Android 流式） |
| 功能 | 2 | [#8683](https://redirect.github.com/CopilotKit/CopilotKit/pull/8683)（HITL per-call `followUp`，今日提交）、[#7887](https://redirect.github.com/CopilotKit/CopilotKit/pull/7887)（CopilotChat `@` mentions） |
| 文档 | 5 | [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)（Python quickstart 补全 + 安全默认）、[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)、[#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483)、[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)（7-PR 文档栈）、[#8636](https://redirect.github.com/CopilotKit/CopilotKit/pull/8636)（Flutter quickstart） |
| 工程化 | 1 | [#8673](https://redirect.github.com/CopilotKit/CopilotKit/pull/8673)（google-adk showcase 依赖哈希锁定） |

**整体判断**：项目三条主线并行推进——v2 聊天稳定性/交互打磨、文档体系大重构（tylerslaton 以结构化 7-PR 栈方式系统性重做搜索/SEO/quickstart）、多端生态补齐（Flutter/Angular/RN）。今日管道净增 2 个 PR，方向未变；但零合并意味着这批工作距用户落地仍隔一个评审周期。

---

## 3. 社区热点

按评论数与活跃度排序：

1. **[#8115](https://redirect.github.com/CopilotKit/CopilotKit/issues/8115)（3 评论，今日更新，已开 38 天）** — 依赖体积问题：`react-core`/`vue`/`angular` 强制安装 `mcp-apps-renderer`（连带 `@modelcontextprotocol/sdk`、`ext-apps`），即使应用从不渲染 MCP App。作者指出 runtime 侧已 lazy，打包侧却未对齐。诉求：**转为 optional peer dependency**。讨论持续 5 周仍无对应 PR，是热度与滞后并存的话题。
2. **[#7590](https://redirect.github.com/CopilotKit/CopilotKit/issues/7590)（3 评论，昨日更新，已开 66 天）** — API 契约问题：`emit_tool_calls` 类型签名宣称支持 `str | List[str]` 白名单，但 v2（AG-UI）路径仅 `False` 生效。标注 good first issue 却长期无人认领。诉求：**实现白名单或修正类型签名与文档**。
3. **[#8682](https://redirect.github.com/CopilotKit/CopilotKit/issues/8682)（2 评论，今日新开）** — Go runtime CORS：作者先明确致谢 native runtimes（[#6967](https://redirect.github.com/CopilotKit/CopilotKit/issues/6967)），再指出不回发 `Access-Control-Allow-Credentials` 导致跨域 + `credentials="include"` 被浏览器拦截。诉求：**Go runtime 达到与 Node runtime 一致的生产可用性**。
4. **[#8674](https://redirect.github.com/CopilotKit/CopilotKit/issues/8674)（2 评论）** — v2 turn 渲染语义：被自定义渲染的工具卡（HITL 问题卡、草稿）被计入"work"，导致其之前的回答文本被折叠。

**共性诉求**：依赖最小化、API"承诺-兑现"一致性、新 runtime 生产化、v2 细节 UX——均为"从 demo 走向生产"的质量门槛问题。

---

## 4. Bug 与稳定性

按严重程度排列：

| 严重度 | 问题 | 影响 | 修复状态 |
|---|---|---|---|
| 🔴 高 | [#8682](https://redirect.github.com/CopilotKit/CopilotKit/issues/8682) Go runtime 不发送 `Access-Control-Allow-Credentials` | 跨域 + 凭证场景（带鉴权的跨域部署、嵌入前端）直接不可用。注：仅影响 Go runtime 组合场景，但 Go runtime 处于早期采用期，阻断采用曲线 | ⚠️ **暂无修复 PR** |
| 🟠 中 | [#8674](https://redirect.github.com/CopilotKit/CopilotKit/issues/8674) 渲染卡片折叠前置回答文本 | v2 聊天核心展示正确性 | ✅ 修复 PR [#8679](https://redirect.github.com/CopilotKit/CopilotKit/pull/8679) 在途（今日更新） |
| 🟠 中 | [#8681](https://redirect.github.com/CopilotKit/CopilotKit/issues/8681) Angular/Svelte 拖拽选中文本误触发 drop 覆盖层 | #8473 修复只覆盖 React/Vue，跨框架行为不一致 | ✅ 修复 PR [#8685](https://redirect.github.com/CopilotKit/CopilotKit/pull/8685) 当日提交 |
| 🟠 中 | RN Android 200 响应被流式 polyfill 误拒（详见 [#8110](https://redirect.github.com/CopilotKit/CopilotKit/pull/8110)） | Android 端 OkHttp 仅回调 `readyState 4` 时报 `Network request failed`，移动端可用性受损 | 🔧 修复 PR 在途 **38 天未合并** |
| 🟠 中 | 文档 @​ag-ui pin 漂移致 TS2769 编译失败（详见 [#8680](https://redirect.github.com/CopilotKit/CopilotKit/pull/8680)） | 按文档编写 `new HttpAgent(...)` 无法通过 tsc | 🔧 修复 PR 在途，附 CI 防回归 |
| 🟡 低 | [#8684](https://redirect.github.com/CopilotKit/CopilotKit/issues/8684) RN/Flutter 文档侧栏链至 web-only 页面（WebMCP、Inspector） | 文档误导移动端开发者 | ⚠️ 暂无修复 PR |
| 🟡 低 | 线程恢复显示 "Forwarded to client" 占位符（[#8034](https://redirect.github.com/CopilotKit/CopilotKit/issues/8034)） | 恢复会话的终端展示正确性 | 🔧 修复 PR [#8075](https://redirect.github.com/CopilotKit/CopilotKit/pull/8075) 在途 39 天 |

---

## 5. 功能请求与路线图信号

- **HITL per-call `followUp`**（PR [#8683](https://redirect.github.com/CopilotKit/CopilotKit/pull/8683)，对应 issue [#3206](https://redirect.github.com/CopilotKit/CopilotKit/issues/3206)）：允许在 `respond()` 时逐次决定 agent 是否重跑（典型流：agent 提案 → 人工确认 → 自动续跑）。今日已有实现 PR，是最接近落地的路线图项。
- **`@` mentions**（PR [#7887](https://redirect.github.com/CopilotKit/CopilotKit/pull/7887)）：opt-in `mentionItems` API，复用 composer 触发菜单，mentions 以 AG-UI text parts 持久化。等待评审 48 天。
- **依赖瘦身**（Issue [#8115](https://redirect.github.com/CopilotKit/CopilotKit/issues/8115)）：`mcp-apps-renderer` 转 optional peer dep，与"runtime 已 lazy"方向一致，技术风险低、感知度高，适合随下一版本交付。
- **API 对齐**（Issue [#7590](https://redirect.github.com/CopilotKit/CopilotKit/issues/7590)）：补齐 `emit_tool_calls` 白名单语义。
- **移动生态**（PR [#8636](https://redirect.github.com/CopilotKit/CopilotKit/pull/8636) + Issue [#8684](https://redirect.github.com/CopilotKit/CopilotKit/issues/8684)）：Flutter 官方包 `copilotkit_flutter` 已上 pub.dev，文档接入进行中，但移动端导航仍指向 web-only 内容。

**下一版本信号判断**：结合 v2 相关修复/功能的高密度（#8679、#8678、#8683、#7887、#8674），"v2 聊天体验完善"几乎确定是下一版本主题；依赖瘦身与 Angular/Svelte 行为对齐属低成本项，大概率随版本一并落地。**Go runtime CORS 修复尚无 PR，是当前路线图的明确缺口。**

---

## 6. 用户反馈摘要

- **正面信号**：native runtimes（Go）获得早期采用者明确好感（#8682 中"First, thank you for the native runtimes from #6967"）；issue 当天获得修复 PR 的闭环速度，体现良性社区协作文化。
- **痛点一（生产化门槛）**：CORS 凭证缺失、线程恢复显示占位符、Android 流式失败——典型的"demo 能跑、生产卡壳"类问题。
- **痛点二（信任成本）**：类型签名宣称的能力不生效（#7590）、按文档写代码编译失败（#8680 修复的 pin 漂移）、站内搜索找不到目标页面（#8432 修复的排序问题）——**文档与 API 的"承诺-兑现"一致性**被多位贡献者反复提及。
- **痛点三（体积与跨框架一致性）**：无关依赖被强制安装（#8115）；同一修复跨框架不同步（#8681：React/Vue 已修、Angular/Svelte 漏掉）。
- **痛点四（移动端）**：RN Android 稳定性缺口、Flutter/RN 文档缺失或误导，移动生态用户处于"等待补齐"状态。
- **使用场景侧写**：跨域带凭证的鉴权部署、嵌入式 HITL 审批流（提案-确认-续跑）、多框架大型应用。

---

## 7. 待处理积压

| 条目 | 类型 | 开启日期 | 已等待 | 备注 |
|---|---|---|---|---|
| [#7590](https://redirect.github.com/CopilotKit/CopilotKit/issues/7590) | Issue (good first issue) | 10-02 | ~66 天 | 3 评论，无 PR，**最老化条目** |
| [#7887](https://redirect.github.com/CopilotKit/CopilotKit/pull/7887) | feat PR | 10-20 | ~48 天 | mentions 功能 |
| [#8075](https://redirect.github.com/CopilotKit/CopilotKit/pull/8075) / [#8076](https://redirect.github.com/CopilotKit/CopilotKit/pull/8076) | fix PR | 10-29 | ~39 天 | 核心正确性修复 |
| [#8110](https://redirect.github.com/CopilotKit/CopilotKit/pull/8110) | fix PR | 10-30 | ~38 天 | RN Android 阻断性修复 |
| [#8115](https://redirect.github.com/CopilotKit/CopilotKit/issues/8115) | Issue | 10-30 | ~38 天 | 今日仍在讨论，无 PR |
| [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) | docs PR（含安全默认） | 11-10 | ~27 天 | quickstart 安全硬化 |
| [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) / [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) / [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) | docs 栈 PR | 11-17~19 | ~18–20 天 | 7-PR 栈主体 |

**维护者提醒**：
1. **优先排期 #8309**——包含 fail-closed `authorization_scope_resolver` 示例与 loopback 绑定，属安全相关文档硬化。
2. **#8483 明确标注 "do not merge"**（仅为触发 Railway 预览），注意避免误合并。
3. #7590 挂 good-first-issue 已 66 天无人认领，建议在社区渠道重新推广或直接认领。
4. 4 个 5 周+ 的 PR（#7887、#8075、#8076、#8110）建议批量评审，其中 #8110 直接影响移动端可用性。

**结语**：社区动能充足（14 位贡献者、当天 issue→PR 闭环），短板集中在评审与合并吞吐。若下周恢复日常评审节奏，文档栈与 v2 修复批次有望快速落地；Go runtime CORS（#8682）目前无人在修，建议尽快指派。

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*