# 生成式 UI 生态日报 2026-12-19

> Issues: 23 | PRs: 105 | 覆盖项目: 4 个 | 生成时间: 2026-12-19 04:27 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告

**数据窗口**：2026-12-19（过去 24 小时）｜ **覆盖项目**：a2ui · OpenUI · json-render · CopilotKit

---

## 一、生态全景

生成式 UI 赛道整体处于**「协议定型后向纵深演进」**阶段：四项目 24 小时合计 128 条动态、22 个 PR 收敛，但**全部零发布**——变更在评审管道中积累而非停滞。三条主线贯穿全生态：**不可信 AI 生成 spec 的安全工程**（URL 策略、ReDoS 防护、SSR 资源预算）、**跨语言/跨框架行为对齐**（四家无一例外在途）、**面向 AI Agent 的双向适配**（既优化 Agent 生成 UI 的质量，也开始让 Agent 参与编码与治理）。层级间出现明确的交叉消费信号：CopilotKit 正集成 a2ui 作为 Python 后端注入格式（#8354），MCP 成为分发渠道共识（a2ui @​a2ui/embed、json-render MCP 错误处理统一）。**评审带宽是全生态最大共性约束**——83 个待合并 PR 分布在四家仓库中。

---

## 二、各项目活跃度对比

| 指标 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| 24h 总动态 | **65** | 16 | 32 | 15 |
| Issue 更新（活跃 / 关闭） | 12 / 3 | 2 / 0 | 2 / 2 | 2 / 0 |
| PR 更新（待合并 / 关闭） | 41 / 9 | 11 / 3 | 20 / 8 | 11 / 2 |
| PR 收敛率 | 18% | 21% | **29%** | 15% |
| Release | 0 | 0（1.3.1 倒计时） | 0（8 PR 已合未发版） | 0 |
| 今日 Bug 闭环 | 3 项（ReDoS/解析/CI） | 1 项（Cloud 400 合并） | 2 项（用户报告类） | 0（修复 PR <24h 进管道） |

**读数要点**：
- **量级与效率倒挂**：a2ui 动态量最高（65）但收敛率偏低（18%），41 个待合并 PR 含两组大型堆叠链；json-render 动态量居中但单日吞吐最高（8 合并）。
- **响应速度**：CopilotKit #8862 → 修复 PR #8863 间隔 <24h；json-render 两条用户 Bug 均在 7–11 周内闭环；OpenUI 今日零新报 Bug。
- **发布状态**：OpenUI 是唯一有明确发布倒计时的项目（版本 PR #2011 合并即触发发布）；json-render 存在「已修复未发版」的用户侧缺口。

---

## 三、共同关注的功能方向

### 1. AI 生成 spec 的安全与校验
- **json-render**：#222 `validate()` 静默剥离 `on`/`repeat`/`watch`/`state`（开启 278 天，修复 PR #654 今日开出）；SSR 安全三部曲 #641/#643/#625 为不可信 spec 建立 prop 守卫与深度/环/节点/字符预算。
- **a2ui**：URL 安全策略栈 #4104–#4117（5 个堆叠 PR，含 MCP CSP 与 Vega 图表约束）；ReDoS 防护跨四语言对齐（#4842，TS 已硬化、Python 起步、Dart/Swift 待补）。
- **CopilotKit**：依赖安全修复 #7871（GHSA 漏洞，历时约 2 个月）；Python 侧 fail-closed 授权示例（#8309）。

### 2. 跨实现/跨框架行为一致性
- **a2ui** #4892：同一 catalog 在文本/Schema/各 SDK 下合法性判断不同——协议项目的互操作根基问题。
- **CopilotKit** #8862：Angular 重复渲染，核心诉求即「对齐 React/Svelte 已有去重逻辑」。
- **json-render**：四端 materializer 统一（#624）、react-pdf/react-native 能力对齐（#622/#620）。
- **OpenUI**：Kotlin/Swift 原生 prompt options 导出（#1893）+ 系统提示词类型精确化（#2002）。

### 3. Agent 友好性：文档与 prompt 即 Agent API
- **a2ui**：`agent-detected-friction` 三连（#4701/#4702/#4696）——文档缺一个默认 surface 声明就会导致 Agent 生成错误；#4813 带 `coding-agent-working` 标签，Agent 已直接参与编码。
- **CopilotKit**：#8864 AGENTS.md 作用域越界，暴露 AI 编码代理的规则治理需求。
- **json-render**：#634 为 24 个 catalog 组件补齐 example，直接提升喂给 LLM 的生成质量。
- **OpenUI**：系统提示词架构统一三连链 #2002 → #2005 → #2007。

### 4. MCP 作为分发与集成渠道
- **a2ui** @​a2ui/embed 七 PR 体系（契约、iframe 运行时、CSP、文档）；**json-render** #636 统一 MCP 传输错误处理；**CopilotKit** #8354 `inject_a2ui_tool`——框架层消费协议层的直接例证。

### 5. 流式渲染健壮性与文档重构
- 流式：a2ui #4813（healed text 残留）、CopilotKit #8687（断线重连）、OpenUI 社区 Gradio 流式 parser 移植。
- 文档：四家均设专项投入（a2ui #4717、OpenUI Cloud 文档重组、json-render #618/#619、CopilotKit 7-PR 文档堆栈）。

---

## 四、差异化定位分析

| 维度 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| 项目性质 | 开放协议 + 多语言参考实现 | UI 语言 + Cloud 商业产品 | 多框架渲染库 | 全栈 Agent 应用框架 |
| 技术路线 | 规范驱动，TS/Python/Dart/Swift 四语言同步 | OpenUI Lang 单一权威 parser + 生态渲染器 | React/Solid/Svelte/Vue + pdf/RN 渲染矩阵 | React/Svelte/Angular/Vue 前端 + Python 后端集成 |
| 战略重心 | 安全策略栈、MCP Apps 内嵌、v1.1 API 简化 | 1.3.1 发布、提示词统一、Dashboards | SSR/RSC 契约、多端对齐、AI 生成质量 | 多框架一等公民化、文档大重构、运行时稳定性 |
| 目标用户 | 协议实现者 + 用 Agent 生成 A2UI 的开发者 | 智能产品团队（含 Cloud 付费用户） | 「AI 生成 spec → 校验 → 渲染」管线的前端开发者 | 企业级 Agent 应用开发者 |
| 商业化 | 无明显信号 | Cloud 定价口径收敛（Review 免费 + ingestion 计费） | 无 | Gateway / Cloud 体系 |
| 生态动作 | embed 向 MCP 内分发 | 收录社区渲染器（Gradio/JavaFX 申请中） | npm 多端包 + MCP | 集成广度（LangGraph/Cloudflare/Python） |

**定位光谱与交叉信号**：a2ui 位于最底层（协议/规范），json-render 与 OpenUI 居中（渲染/语言层），CopilotKit 在最上层（应用框架）。值得注意的分层协作正在形成：CopilotKit 集成 a2ui 后端格式、OpenUI 的社区渲染器坚持使用官方 parser「与参考实现保持同步」——**协议权威性与渲染实现自由度开始互补而非竞争**。

---

## 五、社区热度与成熟度

- **热度排名（按今日动态量）**：a2ui（65）＞ json-render（32）＞ OpenUI（16）≈ CopilotKit（15）。需区分「热度」与「吞吐」：json-render 单日 8 合并为最高，a2ui 的高量中 41 个待合并意味着大量动能尚未释放。
- **讨论深度**：a2ui #2160（Zod 解耦）以 21 条评论、4.5 个月持续讨论成为全生态最深议题——协议项目的架构决策周期天然更长。
- **成熟度分层**：
  - **OpenUI 最接近「发布成熟」**：版本 PR 就绪、零新报 Bug、商业化口径收敛；
  - **a2ui 处于「规范成熟后的收敛期」**：v1.0 已定，进入 errata、跨语言对齐与 v1.1 提案阶段；
  - **json-render 处于「快速迭代期」**：小步快跑（#630→#632→#633 builds-on 链），但 28 个 PR 中 ≥19 个来自单一作者 lahfir（约 68%），**bus factor 为全生态最低**；
  - **CopilotKit 处于「攻坚深水区」**：文档堆栈 30+ 天评审积压、安全 PR 约 2 个月周期，评审带宽最紧张。
- **协作质量**：CopilotKit 展现最快 Issue→Fix 响应（<24h）与高认可度的排查文化；OpenUI 单日收到两例高质量生态贡献（完整移植 + 文档 PR + demo 打包提交）；a2ui 用户群画像独特——Agent 开发者占比显著，反馈集中于精确性与一致性而非架构不满。

---

## 六、值得关注的趋势信号

**1. 「文档即 Agent API」正在成为一等工程要求。** a2ui 的 agent-detected-friction 系列证明：当 AI Agent 是文档的主要读者，任何隐含约定（默认 surface、Markdown 环绕规则）或缺漏 schema 都直接转化为生成错误；CopilotKit 的 AGENTS.md 作用域争议暴露了 Agent 规则文件的治理需求。*参考价值：为 Agent 消费而写的文档需要与代码 API 同级的精确性、显式默认值声明与作用域边界。*

**2. 安全重心从客户端渲染 Bug 转向服务端不可信输入。** json-render 为 SSR 不可信 spec 建立深度/环/节点/字符预算，a2ui 将 ReDoS 防护与 URL 策略跨四语言对齐——LLM 输出直接进入渲染管线的场景正在催生「生成式输入安全工程」这一新子学科。*参考价值：接受 LLM 输出渲染的项目应立即审计校验/解析层的资源消耗行为与字段静默丢弃路径。*

**3. 校验器公信力是 AI 管线的信任锚点。** json-render #222（`validate()` 返回成功却剥离事件/循环/状态字段，开启 278 天）今日终于迎来修复 PR，用户原话「直接渲染正常的 spec，过一遍校验就完全坏掉」。*参考价值：静默数据丢失比报错更危险——校验工具应显式报告被丢弃的内容。*

**4. 跨实现一致性是协议型项目的真实护城河。** a2ui #4892（同一文档在不同 SDK 合法性不同）与 CopilotKit Angular/React 行为漂移投诉指向同一点：功能清单不再是竞争力，「同一 spec 处处行为一致」才是。*参考价值：多语言/多框架项目应将一致性测试套件当作核心资产维护。*

**5. 生态自增长先撞上「公共 API」与「曝光位」两道墙。** OpenUI 单日收到 Gradio（含 lang-core 纯 Python 移植）与 JavaFX 两例高质量渲染器贡献，但分别卡在收录流程（#2016）与内部 API 封闭（#2018，流式渲染需读取 27 个内部成员）上。*参考价值：生态早期，开放稳定公共访问器的收益大于封装收紧；同时需建设低摩擦的收录/曝光机制承接自增长。*

**6. 评审带宽与贡献集中度是全生态的隐性风险。** 四家合计 83 个待合并 PR；CopilotKit 半数积压 30+ 天；json-render 单作者占比约 68%；a2ui 两组大型堆叠 PR 任何一处延迟都会级联传导整条链路。*参考价值：堆叠 PR 与文档大重构显著拉长交付周期——分批合入节奏、明确的 review 里程碑与多贡献者培育应优先于新功能扩张。*

---

**一句话总结**：生成式 UI 的「能不能渲染」问题已基本解决，2026 年末的竞争焦点已转移至「**能不能安全、一致、可被 Agent 可靠地生成与维护**」——选型时应据此评估各项目在安全门禁、跨实现一致性测试与 Agent 文档质量上的投入深度，而非仅看组件丰富度。

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报

**项目**：[a2ui-project/a2ui](https://github.com/a2ui-project/a2ui) | **日期**：2026-12-19 | **数据窗口**：过去 24 小时

---

## 1. 今日速览

a2ui 今日保持中高活跃度：50 条 PR 更新（41 待合并 / 9 关闭）、15 条 Issue 更新（12 新开或活跃 / 3 关闭），无新版本发布。社区活动集中在三条主线上：**URL 安全策略栈**（[nan-yu](https://redirect.github.com/a2ui-project/a2ui/pull/4104) 的 5 个堆叠 PR 今日集体活跃）、**@​a2ui/embed MCP Apps 集成体系**（josemontespg 的 7 个 PR 持续推进）、以及 **Express 格式与跨语言一致性打磨**（gspencergoog 昨今新开 2 个 PR）。安全侧取得实质进展：ReDoS 修复进入跨语言对齐阶段，Express 解析边界 Bug 随 PR 落地关闭。同时出现明确的 **v1.1 路线图信号**（[#4895](https://redirect.github.com/a2ui-project/a2ui/issues/4895)）。健康度总体良好，但 41 个待合并 PR（含两组大型堆叠 PR）的 review 积压是当前主要瓶颈。

---

## 2. 版本发布

过去 24 小时无新 Release，本节省略。（注：v1.0 后项目仍在积累变更，未见稳定版本节奏，可关注 [#4895](https://redirect.github.com/a2ui-project/a2ui/issues/4895) 的 v1.1 议程。）

---

## 3. 项目进展

过去 24 小时关闭 9 个 PR（数据中可见 2 个，其余 7 个不在展示范围内）、3 个 Issue：

| 变更 | 说明 | 影响 |
|---|---|---|
| [#4600](https://redirect.github.com/a2ui-project/a2ui/pull/4600)（CLOSED） | 修复 Express 格式 action-slot 解析：`$ref`/`allOf`/`oneOf`/`anyOf` 应优先于 `additionalProperties` 查找 | 其修复的 [#3724](https://redirect.github.com/a2ui-project/a2ui/issues/3724) 同日关闭，Express 嵌套结构正确性提升 |
| [#4673](https://redirect.github.com/a2ui-project/a2ui/pull/4673)（CLOSED） | web_core 修复顶层组件 `id` 泄漏进 child reference maps | 消除组件 schema 的引用误判 |
| [#4236](https://redirect.github.com/a2ui-project/a2ui/issues/4236)（Issue CLOSED） | ReDoS 模式 `(a?){1000}a{1000}` 导致渲染挂起 | TypeScript 侧已由 [#4837](https://redirect.github.com/a2ui-project/a2ui/pull/4837) 修复并加严 v1.0 规范 |
| [#4888](https://redirect.github.com/a2ui-project/a2ui/issues/4888)（Issue CLOSED） | commit `1dec625` 的 Flutter CI 失败已恢复 | 主干 CI 部分恢复 |

**仍在推进的两大特性流**（均今日活跃更新但未合并）：
- **URL 安全策略**：[#4104](https://redirect.github.com/a2ui-project/a2ui/pull/4104)（web_core 核心策略）→ [#4115](https://redirect.github.com/a2ui-project/a2ui/pull/4115)（渲染器路由，含 breaking change）→ [#4116](https://redirect.github.com/a2ui-project/a2ui/pull/4116)（工具链警告）→ [#4117](https://redirect.github.com/a2ui-project/a2ui/pull/4117)（MCP CSP 与 Vega 图表约束）→ [#4113](https://redirect.github.com/a2ui-project/a2ui/pull/4113)（用户指南），5 个堆叠 PR 构成完整安全体系。
- **@​a2ui/embed（A2UI in MCP Apps）**：[#4297](https://redirect.github.com/a2ui-project/a2ui/pull/4297)（契约）→ [#4298](https://redirect.github.com/a2ui-project/a2ui/pull/4298)（server 入口）→ [#4299](https://redirect.github.com/a2ui-project/a2ui/pull/4299)（iframe 运行时）→ [#4300](https://redirect.github.com/a2ui-project/a2ui/pull/4300)（构建命令）→ [#4334](https://redirect.github.com/a2ui-project/a2ui/pull/4334)（Markdown 渲染）→ [#4403](https://redirect.github.com/a2ui-project/a2ui/pull/4403)（文档）→ [#4504](https://redirect.github.com/a2ui-project/a2ui/pull/4504)（Express 工具）。

**整体评估**：今日落地以正确性与安全修复为主（Express 解析、ReDoS、CI），净关闭率约 18%（9/50）；大型特性仍在管道中，项目处于 v1.0 后的高强度迭代期而非发布期。

---

## 4. 社区热点

> 说明：本期 PR 数据的评论数字段缺失，热度排序主要依据 Issue 评论数、👍 数与活跃时间。

1. **[#2160](https://github.com/a2ui-project/a2ui-project/a2ui/issues/2160) — Zod 依赖抽象（21 评论 / 6 👍，8 月至今仍活跃）**
   本期数据中讨论量最高的 Issue。核心诉求：`@a2ui/web_core` 锁定 `zod ^3.25`，社区希望引入 Schema 抽象层以解除对单一校验库的硬依赖。该讨论已持续 4 个多月并附有完整解耦方案（"A2UI Schema Abstraction & Zod Decoupling Plan"），是项目架构演进的关键议题。

2. **[#4895](https://redirect.github.com/a2ui-project/a2ui/issues/4895) — [v1.1] 紧凑函数调用（昨日新开）**
   用户 wrenj 指出 v1.0 JSON 中组合函数调用嵌套过深："一行条件语句需要 18 行 pretty-print"。提案包含扁平化参数与裸调用动作，带 `a: api-simplicity` 标签，是明确的下一版本 API 简化信号。

3. **[#4813](https://redirect.github.com/a2ui-project/a2ui/issues/4813) — Express 流式 "healed text"（今日更新）**
   流式渲染中语句被拒绝时截断文本残留在状态与渲染器上。值得注意其带有 `coding-agent-working` 标签——**已有编码 Agent 正在处理此 Issue**，显示项目积极采用 AI 编码工作流。

4. **agent-detected-friction 系列（polina-c）**：[#4701](https://redirect.github.com/a2ui-project/a2ui/issues/4701)（文档未说明 Express 应答默认指向 `main` surface）、[#4702](https://redirect.github.com/a2ui-project/a2ui/issues/4702)（`CommonSchemasV1` 缺 `action`/`childList`）、[#4696](https://redirect.github.com/a2ui-project/a2ui/issues/4696)（prompt 未说明 Markdown 可环绕 `<a2ui>` 块）。三连反馈代表一类独特用户：**用 AI Agent 生成 A2UI 的开发者**，他们对文档与 prompt 的精确性要求极高。

---

## 5. Bug 与稳定性

按严重程度排列：

| 级别 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| 高（安全） | [#4842](https://redirect.github.com/a2ui-project/a2ui/issues/4842)：ReDoS 防护跨语言对齐——TS 已硬化（[#4837](https://redirect.github.com/a2ui-project/a2ui/pull/4837)），Python/Dart/Swift 的 `regex_subset` 未跟上 | OPEN | Python 侧 [#4898](https://redirect.github.com/a2ui-project/a2ui/pull/4898) 昨日新开；Dart/Swift 暂无 |
| 中（规范） | [#4892](https://redirect.github.com/a2ui-project/a2ui/issues/4892)：catalog 缺 `protocolVersion` 时，v1.0 文本/Schema/各 SDK 判断不一致，同一文档在不同实现下合法性不同 | OPEN（needs-triage） | 无 |
| 中（CI） | [#4891](https://redirect.github.com/a2ui-project/a2ui/issues/4891)：Skill validation 工作流在 commit `1dec625` 上失败 | OPEN | 无（同 commit 的 Flutter CI 失败 [#4888](https://redirect.github.com/a2ui-project/a2ui/issues/4888) 已恢复，主干 CI 为部分恢复状态） |
| 低（P2） | [#3000](https://redirect.github.com/a2ui-project/a2ui/issues/3000)：Web Slider 未设 `step`，`max: 1` 时只能取 0 或 1 两端 | OPEN（10 月初报告） | 无 |

今日已修复：[#4236](https://redirect.github.com/a2ui-project/a2ui/issues/4236)（TS 侧 ReDoS，已关闭）、[#3724](https://redirect.github.com/a2ui-project/a2ui/issues/3724)（Express 解析，由 [#4600](https://redirect.github.com/a2ui-project/a2ui/pull/4600) 关闭）、[#4888](https://redirect.github.com/a2ui-project/a2ui/issues/4888)（Flutter CI）。

---

## 6. 功能请求与路线图信号

**明确的版本信号**：[#4895](https://redirect.github.com/a2ui-project/a2ui/issues/4895) 带 `[v1.1]` 标签——紧凑函数调用（扁平化参数 + 裸调用动作），是数据中唯一直接指向下一大版本的功能提案。

**结合在途 PR 判断可能纳入近期版本的功能**：

- **Express 流式健壮性**：[#4813](https://redirect.github.com/a2ui-project/a2ui/issues/4813) 带 `coding-agent-working`，正在实现中。
- **Express 提示质量**：[#4904](https://redirect.github.com/a2ui-project/a2ui/pull/4904)（昨日新开）已在 TS/Python/Dart 三语言同步实现嵌套结构化属性键的 prompt 渲染，落地概率高；配套还有 [#4744](https://redirect.github.com/a2ui-project/a2ui/pull/4744)（拒绝未闭合 A2UI 块）与 [#4799](https://redirect.github.com/a2ui-project/a2ui/pull/4799)（隐式 `main` surfaceId 文档化）。
- **regex 安全硬化跨语言落地**：[#4842](https://redirect.github.com/a2ui-project/a2ui/issues/4842) 跟进 + [#4898](https://redirect.github.com/a2ui-project/a2ui/pull/4898)（Python 起步），Dart/Swift 待补齐，属于 v1.0 规范加严后的必要收敛。
- **小型易落地项**：[#4702](https://redirect.github.com/a2ui-project/a2ui/issues/4702)（`CommonSchemasV1` 补 `action`/`childList`，`size: small`）、[#4807](https://redirect.github.com/a2ui-project/a2ui/issues/4807) / [#4808](https://redirect.github.com/a2ui-project/a2ui/issues/4808)（README 版本号更新至 v1.0）等文档债务大概率一揽子处理（相关文档 PR [#4717](https://redirect.github.com/a2ui-project/a2ui/pull/4717) 已在途）。
- **尚需设计收敛**：[#2160](https://redirect.github.com/a2ui-project/a2ui/issues/2160) Zod 解耦仍在讨论阶段，纳入版本前需要架构方案定稿。

**潜在规范补丁信号**：[#4892](https://redirect.github.com/a2ui-project/a2ui/issues/4892) 的 `protocolVersion` 一致性问题可能催生 v1.0 errata 或澄清文档。

---

## 7. 用户反馈摘要

从 Issue 正文与评论中提炼的真实痛点：

- **API 表达力 / 简洁性**：wrenj（[#4895](https://redirect.github.com/a2ui-project/a2ui/issues/4895)）抱怨 v1.0 函数调用 JSON 嵌套过深、可读性差，一行逻辑要 18 行 pretty-print——代表编写/调试 A2UI payload 的开发者诉求。
- **流式渲染体验**：mogera551（[#4813](https://redirect.github.com/a2ui-project/a2ui/issues/4813)）：Express 流式输出时语句被拒绝后，已推送的截断文本残留在状态与界面上，用户会看到不完整内容——影响生产环境的流式 UX。
- **基础组件可用性**：jayhemnani9910（[#3000](https://redirect.github.com/a2ui-project/a2ui/issues/3000)）：Slider 无法表达小数区间（0–1 只有两端可取），是基础目录组件的实际功能缺陷。
- **Agent 集成摩擦**（本项目特色反馈）：polina-c 的三个 issue（[#4701](https://redirect.github.com/a2ui-project/a2ui/issues/4701) / [#4702](https://redirect.github.com/a2ui-project/a2ui/issues/4702) / [#4696](https://redirect.github.com/a2ui-project/a2ui/issues/4696)）均带 `agent-detected-friction` 标签：**当 AI Agent 是主要"读者"时，文档与 prompt 中任何隐含约定（默认 surface、Markdown 环绕规则）或缺漏 schema 都会直接导致生成错误**。这反映 a2ui 用户群的核心特征：文档即 Agent API。
- **跨实现一致性**：retz8（[#4892](https://redirect.github.com/a2ui-project/a2ui/issues/4892)）：同一份 catalog 在不同 SDK/Schema/文档下合法性判断不同——多语言实现漂移正在伤害互操作性这一协议型项目的根基。
- **文档时效性**：yjbanov（[#4807](https://redirect.github.com/a2ui-project/a2ui/issues/4807) / [#4808](https://redirect.github.com/a2ui-project/a2ui/issues/4808)）：Python/Lit/SwiftUI README 仍指向 v0.9。

**整体情绪画像**：反馈集中于精确性、一致性与文档同步，而非架构层面的不满；用户处于深度使用阶段，项目进入"打磨期"，且用户群体中 Agent 开发者占比显著。

---

## 8. 待处理积压

建议维护者优先关注以下长期未决事项：

| 事项 | 年龄 | 状态 | 提醒 |
|---|---|---|---|
| [#2160](https://redirect.github.com/a2ui-project/a2ui/issues/2160) Zod 解耦 | 4.5 个月（2026-08-03） | 21 评论未收敛 | 社区最热架构议题，建议给出决策时间表 |
| [#3000](https://redirect.github.com/a2ui-project/a2ui/issues/3000) Slider 步进 Bug | 2.5 个月（2026-10-03） | P2，无 fix PR | 修复成本低（补 `step` 属性），用户可感知收益高 |
| [#3787](https://redirect.github.com/a2ui-project/a2ui/pull/3787) TR35 日期格式修复 | ~7 周（2026-10-30） | needs-triage | 跨三语言的一致性修复，建议尽快 review |
| URL 安全栈 [#4104](https://redirect.github.com/a2ui-project/a2ui/pull/4104)–[#4117](https://redirect.github.com/a2ui-project/a2ui/pull/4117) | 5–6 周（2026-11-10 起） | 5 个堆叠 PR 待合并 | 含 breaking change（[#4115](https://redirect.github.com/a2ui-project/a2ui/pull/4115)），需按序合并，建议明确合并窗口 |
| embed 栈 [#4297](https://redirect.github.com/a2ui-project/a2ui/pull/4297)–[#4504](https://redirect.github.com/a2ui-project/a2ui/pull/4504) | ~4.5 周（2026-11-18 起） | 7 个 PR 待合并 | MCP Apps 战略方向，长期悬置会阻塞外部集成方 |
| [#4891](https://redirect.github.com/a2ui-project/a2ui/issues/4891) Skill validation CI 失败 | 1 天 | OPEN | 与已关闭的 #4888 同 commit，建议当日修复，保持主干绿灯 |
| agent-detected-friction 系列 [#4701](https://redirect.github.com/a2ui-project/a2ui/issues/4701) / [#4696](https://redirect.github.com/a2ui-project/a2ui/issues/4696) / [#4702](https://redirect.github.com/a2ui-project/a2ui/issues/4702) | ~10 天 | 无响应 | 均为 `size: small` 文档/Schema 修补，适合批量处理 |

**风险提示**：待合并 PR 达 41 个，其中两组大型堆叠 PR（URL 安全、embed）互为依赖链，任何一处 review 延迟都会传导至整条链路；建议维护团队为两大特性流设定明确的 review 里程碑，并优先 triage 新报的规范一致性 Bug [#4892](https://redirect.github.com/a2ui-project/a2ui/issues/4892)。

---

*数据说明：本期仅展示评论数最多的 20 条 PR，9 个已关闭 PR 中 7 个不在展示范围；PR 评论数字段缺失，PR 热度判断基于状态、时间与标签。所有链接指向 github.com/a2ui-project/a2ui 对应 Issue/PR。*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目动态日报 · 2026-12-19

> 仓库：[thesysdev/openui](https://github.com/thesysdev/openui) ｜ 数据窗口：过去 24 小时

---

## 一、今日速览

- 过去 24 小时共 16 项动态：**2 条新开 Issue**（均为社区贡献型请求）、**14 条 PR 更新**（11 条待合并、3 条已合并/关闭）、**0 个新版本发布**。
- 活跃度评级：**中高**。维护者侧由 Aditya-thesys、AbhinRustagi、ankit-thesys、rabisg 分头推进三条主线——1.3.1 发布准备、系统提示词架构统一、Dashboards 文档与 SDK 对齐；社区侧一天内出现两个高质量生态信号（Gradio 渲染器申请官方收录、JavaFX 渲染器作者请求 Kotlin 公共 API）。
- 关键信号：1.3.1 核心 PR 链 [#1893](https://redirect.github.com/thesysdev/openui/pull/1893)、[#1927](https://redirect.github.com/thesysdev/openui/pull/1927) 今日仍有更新，Changesets 版本 PR [#2011](https://redirect.github.com/thesysdev/openui/pull/2011) 待合并——**发布已进入倒计时**。
- 健康度判断：**良好**。PR 流转正常、发布管道就绪、生态贡献者在 hackathon 与真实项目中使用 OpenUI Lang；需留意的是两条新 Issue 尚无维护者首答。

*（今日无新版本发布，“版本发布”一节省略。）*

---

## 二、项目进展

窗口内共收敛 3 条 PR（数据源未细分“合并”与“仅关闭”，建议以仓库最终状态为准）：

| PR | 主题 | 状态 |
|---|---|---|
| [#1974](https://redirect.github.com/thesysdev/openui/pull/1974) | fix(lang-core, py-server)：spec 的 promptOptions 改以 systemPromptOptions 发送 | 已合并/关闭（12-19） |
| [#2015](https://redirect.github.com/thesysdev/openui/pull/2015) | docs：Cloud 文档围绕 Reliability 与 Review 重组 | 已合并/关闭（12-18） |
| [#2014](https://redirect.github.com/thesysdev/openui/pull/2014) | docs：Cloud FAQ 按特性页面与 ingestion 定价更新 | 已合并/关闭（12-18） |

**要点解读：**

1. **[#1974](https://redirect.github.com/thesysdev/openui/pull/1974)（唯一收敛的代码修复）**：修复 Cloud 400 回归——library 导出 `promptOptions` 时，`openui generate --spec` 会将其写入 spec，`generateSystemPrompt({ cloud: true })` 又误将其复制进 `chatLibrary`，导致 OpenUI Cloud 拒绝请求。修复后 promptOptions 走 `systemPromptOptions` 通道。⚠️ 该路径正被 [#2005](https://redirect.github.com/thesysdev/openui/pull/2005)/[#2007](https://redirect.github.com/thesysdev/openui/pull/2007) 重构，需确认最终行为一致。
2. **[#2015](https://redirect.github.com/thesysdev/openui/pull/2015) + [#2014](https://redirect.github.com/thesysdev/openui/pull/2014)（Cloud 文档信息架构收敛）**："Observability" 更名为 **"Review"**，侧边栏重组为 Overview / Gateway / Observability SDK / Reliability / Review；Reliability 分册（Setup / Monitor / Autofix / Debug）按实战流程重写；FAQ 明确 **Review 免费、ingestion 按事件计费**。

**净进展评估**：今日收敛项以文档与单项修复为主；三大功能主线均未合并但持续迭代，项目整体处于**发布前打磨与文档收敛阶段**。距 1.3.1 落地大致还需打通：#1893 → #1927 → 模板更新 [#1988](https://redirect.github.com/thesysdev/openui/pull/1988) → 版本 PR #2011。

---

## 三、社区热点

*（本期两条 Issue 评论数均为 0，PR 评论数据缺失，以下按内容权重排序。）*

### 1. openui-gradio 申请收录 Integrations（Issue + PR 同日打包提交）
- Issue：[#2016](https://redirect.github.com/thesysdev/openui/issues/2016) ｜ 配套文档 PR：[#2017](https://redirect.github.com/thesysdev/openui/pull/2017)（Closes #2016）
- 内容：zkasuran 发布 **openui-gradio**——将 OpenUI Lang 渲染为原生 Gradio 组件的流式渲染器，含 `@openuidev/lang-core` 1.3.1 的**纯 Python 移植**（流式 parser + evaluator，MIT、已署名）。PR 已附 Community 卡片（Renderers 分类，置于 Inglorious Web 之后），并给出源码（[zkasuran/openui-gradio](https://github.com/zkasuran/openui-gradio)）、[PyPI](https://pypi.org/project/openui-gradio/) 与 HF Spaces 在线演示。
- **诉求分析**：社区渲染器缺少官方曝光入口；贡献者以“完整移植 + 文档 PR + 可运行 demo”的组合将采纳成本降到极低——生态自增长的典型信号。

### 2. Kotlin openui-lang 公共访问器请求（来自 JavaFX 渲染器作者）
- Issue：[#2018](https://redirect.github.com/thesysdev/openui/issues/2018)
- 内容：icantcodefyi 在 Burn The Chat buildathon 中构建了 **OpenUI/FX**（[openui-javafx](https://github.com/icantcodefyi/openui-javafx)），基于 `com.openui:openui-lang` 1.3.0 的 JavaFX 渲染器，刻意使用官方 parser 以与参考实现保持同步；为支持流式渲染需读取 27 个内部成员（原文摘要截断），故请求开放公共访问器。
- **诉求分析**：Kotlin 组件 API 封装过严，第三方流式渲染器被迫依赖内部状态。与维护者在途的 Kotlin 工作（#1927、#1893）方向一致。

**共同信号**：OpenUI Lang 的多语言/多渲染器生态正在成形（Python/Gradio、Kotlin/JavaFX），社区对 **官方 parser 权威性 + 稳定公共 API + 集成曝光位** 提出了成体系需求。

---

## 四、Bug 与稳定性

- **今日新报 Bug：0**。两条新 Issue 均为 enhancement / integrations 类别；无崩溃、无回归报告。

| 严重度 | 问题 | 修复状态 |
|---|---|---|
| 中 | **OpenUI Cloud 400**：spec 中的 promptOptions 被复制进 `chatLibrary` 导致云端拒绝 | 修复 PR [#1974](https://redirect.github.com/thesysdev/openui/pull/1974) 今日已合并/关闭；⚠️ 相关路径正被 [#2005](https://redirect.github.com/thesysdev/openui/pull/2005)/[#2007](https://redirect.github.com/thesysdev/openui/pull/2007) 重构，需回归验证 |
| 低 | **assistant-ui Dashboards 示例错误遮蔽**：所有聊天失败统一显示 "An error occurred" | 修复 PR [#1997](https://redirect.github.com/thesysdev/openui/pull/1997) 待合并（同时迁移示例数据至 country/market 并对齐新 dashboards 指南） |

- **结论**：无新增稳定性风险面；1 个待验证项（#1974 修复是否随新提示词架构完整落地）。

---

## 五、功能请求与路线图信号

**今日功能请求（2 条）及纳入评估：**

1. **[#2018](https://redirect.github.com/thesysdev/openui/issues/2018) Kotlin 公共访问器**——与在途 Kotlin 工作（[#1927](https://redirect.github.com/thesysdev/openui/pull/1927)、[#1893](https://redirect.github.com/thesysdev/openui/pull/1893)，目标 1.3.1）同域，请求者已基于 1.3.0 构建真实渲染器，需求经实战验证。**纳入 1.3.x 后续小版本可能性：高。**
2. **[#2016](https://redirect.github.com/thesysdev/openui/issues/2016) / [#2017](https://redirect.github.com/thesysdev/openui/pull/2017) Gradio 集成收录**——文档 PR 已就绪且 Closes #2016。**纳入可能性：极高**，仅待评审。

**路线图信号（来自在途 PR 链）：**

- **1.3.1 发布临近**：[#1893](https://redirect.github.com/thesysdev/openui/pull/1893)（native spec 导出携带 prompt options；release 1.3.1——Swift / Kotlin / Intelligent UI）为基座 → [#1927](https://redirect.github.com/thesysdev/openui/pull/1927)（`OpenUIPromptOptions` 改普通类，避免后续加字段破坏 `copy()`/componentN 二进制兼容；openui-ksp 识别 options）→ 版本 PR [#2011](https://redirect.github.com/thesysdev/openui/pull/2011) 与模板更新 [#1988](https://redirect.github.com/thesysdev/openui/pull/1988) 待合并。
- **系统提示词架构统一（三连链）**：[#2002](https://redirect.github.com/thesysdev/openui/pull/2002)（系统提示词完整描述库签名，类型精确化如 `Stat(value: number | null, …)`、`Chips(…, type?: "single" | "multiple")`）→ [#2005](https://redirect.github.com/thesysdev/openui/pull/2005)（模板/示例/文档统一调用 `generateSystemPrompt({ library, promptOptions })`）→ [#2007](https://redirect.github.com/thesysdev/openui/pull/2007)（`openui: { library }` 请求字段：Gateway 按请求内 spec 校验而非从提示词解析）。合并存在顺序依赖。
- **Dashboards 体系化**：[#2012](https://redirect.github.com/thesysdev/openui/pull/2012)（文档重写：精简 Overview/Quick Start、best practices、tools()-first agent 设置）+ [#2013](https://redirect.github.com/thesysdev/openui/pull/2013)（cloud hooks 字段名对齐 server SDK：`name`/`kind`/`conversationId`，旧名标记 deprecated）——代码与文档成对推进，Dashboards 是当前产品投入重点。
- **Cloud 商业化细节浮出**：Review 免费 + ingestion 按事件计价的定价口径已在文档收敛（#2014/#2015）。

**下一版本预测**：1.3.1 大概率包含 native prompt options 全链路与更完整的系统提示词库描述；Gradio 集成卡片将随下个文档合并窗口上线。

---

## 六、用户反馈摘要

*（本期两条 Issue 均无评论互动，反馈提炼自 Issue 正文。）*

**满意点：**
- **官方 parser 的权威性获生态认可**——JavaFX 渲染器作者明确表示使用官方 parser 而非自研，“以与参考实现保持同步”（[#2018](https://redirect.github.com/thesysdev/openui/issues/2018)）。
- **lang-core 可移植性良好**：openui-gradio 完成 1.3.1 的纯 Python 移植（流式 parser + evaluator，MIT），核心逻辑边界清晰、许可友好（[#2016](https://redirect.github.com/thesysdev/openui/issues/2016)）。
- **社区传播力**：hackathon 产出可用衍生渲染器，项目在开发者活动中产生真实作品。

**痛点：**
- **Kotlin API 封闭性**：流式渲染器需读取内部状态（27 个字段级访问需求），公共访问器缺失迫使第三方依赖脆弱路径（[#2018](https://redirect.github.com/thesysdev/openui/issues/2018)）。
- **生态发现性不足**：社区渲染器缺官方曝光入口，需主动申请收录（[#2016](https://redirect.github.com/thesysdev/openui/issues/2016)）。
- （历史反馈，已进入流程）Cloud spec 流程 promptOptions 引发 400（#1974）；示例工程错误信息不可诊断（#1997）。

---

## 七、待处理积压

*（数据未提供各条目最后回应时间，按“创建时长 × 阻塞关系 × 等待评审”梳理；建议优先处理前三项。）*

1. **[#1893](https://redirect.github.com/thesysdev/openui/pull/1893)**（12-08 开，**11 天**）— 1.3.1 主阻塞项与多 PR 叠加链基座；今日仍有更新（活跃非停滞），但宜尽快定稿以解锁下游。
2. **[#1927](https://redirect.github.com/thesysdev/openui/pull/1927)**（12-11 开，8 天）— 叠加于 #1893，且需待其合并后 retarget 到 `main`；链式依赖正在拉长整体周期。
3. **[#2011](https://redirect.github.com/thesysdev/openui/pull/2011)**（bot，12-17）— Changesets 版本 PR，**合并即触发 npm 自动发布**，是发布节奏的直接阀门；前置 [#1988](https://redirect.github.com/thesysdev/openui/pull/1988)（bot，12-16，模板/示例依赖更新，验证合约已通过）同待合并。
4. **[#2018](https://redirect.github.com/thesysdev/openui/issues/2018) / [#2016](https://redirect.github.com/thesysdev/openui/issues/2016)**（12-18 创建，**0 回复 / 0 👍**）— 两条社区请求尚无维护者首答；#2016 已有配套 PR [#2017](https://redirect.github.com/thesysdev/openui/pull/2017)，处理成本低，建议优先 triage。
5. **[#2005](https://redirect.github.com/thesysdev/openui/pull/2005) → [#2007](https://redirect.github.com/thesysdev/openui/pull/2007) 叠加链**（12-17）— #2007 明确 stacked on #2005，而 #2005 需等 **OpenUI Gateway 支持从 prompt 读取 library 并接受 `openui` 字段**后方可合并；存在跨组件依赖，建议在路线图上显式跟踪。
6. **[#2002](https://redirect.github.com/thesysdev/openui/pull/2002) / [#2012](https://redirect.github.com/thesysdev/openui/pull/2012) / [#2013](https://redirect.github.com/thesysdev/openui/pull/2013) / [#1997](https://redirect.github.com/thesysdev/openui/pull/1997)**（12-16~17 开）— 成组推进、等待评审；其中 #2012/#2013 为代码-文档对，建议同批合并以免漂移。

---

*数据来源：GitHub（thesysdev/openui）· 统计窗口截至 2026-12-19。PR “已合并/关闭”状态未细分，请以仓库页面为准。*

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render 项目动态日报

**仓库**：[vercel-labs/json-render](https://github.com/vercel-labs/json-render) | **日期**：2026-12-19

| 指标 | 数值 |
|---|---|
| 过去 24h Issue 更新 | 4 条（新开/活跃 2，关闭 2） |
| 过去 24h PR 更新 | 28 条（待合并 20，合并/关闭 8） |
| 新版本发布 | 0 |
| 24h 总动态 | 32 条 |

---

## 1. 今日速览

过去 24 小时是 json-render 的**高活跃冲刺日**：32 条动态中有 8 个 PR 合并/关闭、2 个 Issue 关闭、1 个针对核心缺陷的修复 PR 新开。活跃度呈现明显的集中特征——28 个 PR 中至少 19 个由贡献者 [lahfir](https://github.com/vercel-labs/json-render/pulls?q=is:pr+author:lahfir) 提交（多数带 co-author），围绕 **Solid SSR 加固、shadcn 组件能力补齐、Server Components 契约、chat/react-pdf/react-native 多端对齐** 四条主线快速推进。两个用户长期反馈的痛点（[#376](https://redirect.github.com/vercel-labs/json-render/issues/376)、[#443](https://redirect.github.com/vercel-labs/json-render/issues/443)）今日随修复 PR 落地关闭。需关注的健康度信号：**今日无版本发布**，已合并的修复尚未触达 npm 用户，且 20 个待评审 PR 形成评审积压。

---

## 3. 项目进展

今日合并/关闭 8 个 PR，按主题归类：

**文档与上手体验**
- [#618](https://redirect.github.com/vercel-labs/json-render/pull/618) — README 两处示例补上 `<JSONUIProvider>` 包裹与 `spec.state`，修复照抄即崩溃的问题（随 Issue [#443](https://redirect.github.com/vercel-labs/json-render/issues/443) 关闭生效）
- [#619](https://redirect.github.com/vercel-labs/json-render/pull/619) — CONTRIBUTING.md 新增新公共包评审清单（依赖、样式、数值边界、URL 清洗等）并要求先开 Discussions 提案

**Solid 生态修复**
- [#626](https://redirect.github.com/vercel-labs/json-render/pull/626) — devtools-solid 修复：`<Show>` 两分支共享同一 eager JSX 节点导致挂载即清空渲染内容（修复 [#376](https://redirect.github.com/vercel-labs/json-render/issues/376)）

**shadcn 组件专项（#630 → #631 → #632 递进合并链）**
- [#630](https://redirect.github.com/vercel-labs/json-render/pull/630) — shadcn-svelte Grid 响应式列 + Grid/Stack/Card 补齐 `className`（部分回应 [#145](https://redirect.github.com/vercel-labs/json-render/issues/145)）
- [#631](https://redirect.github.com/vercel-labs/json-render/pull/631) — Link 新增 `target`，`_blank` 自动附加 `rel="noopener noreferrer"`
- [#632](https://redirect.github.com/vercel-labs/json-render/pull/632) — Radio 新增 `direction`（vertical/horizontal）

**React / react-pdf**
- [#627](https://redirect.github.com/vercel-labs/json-render/pull/627) — React 开发态对未知组件 prop 发出去重、限量的 `console.warn`（相关 [#444](https://redirect.github.com/vercel-labs/json-render/issues/444)）
- [#621](https://redirect.github.com/vercel-labs/json-render/pull/621) — react-pdf 修复 repeat 容器 `visible` 在进入 `$item`/`$index` 作用域前求值导致整列表被隐藏

**进展评估**：单日 8 合并 + 20 在途，节奏很快。#632→#633 的 "builds on" 链条表明 shadcn props 专项正以小步快跑方式系统性推进；同时 #623/#624/#641/#625 等在途 PR 显示 Server Components 与 SSR 安全两条架构主线已铺开，项目正从"渲染库"向"多端 + 服务端 + 不可信 spec 安全"纵深演进。

---

## 4. 社区热点

**🔥 [#222](https://redirect.github.com/vercel-labs/json-render/issues/222) — `catalog.validate()` 静默剥离 `on`/`repeat`/`watch`/`state`（2 评论 / 1 👍，今日更新）**

今日最热讨论。该 Issue 开启于 2026-03-16，沉寂数月后因新 PR [#654](https://redirect.github.com/vercel-labs/json-render/pull/654)（作者 Railly）今日开启而重新活跃。背后的诉求非常清晰：**用户把 `validate()` 当作 AI 生成 spec 进入渲染前的安全门**，但校验返回 `success: true` 的同时静默丢弃未在 schema 中声明的字段，导致事件处理器、循环、状态全部失效——"校验通过"反而成为破坏点。这种静默数据丢失直接打击对库的信任，属于高优先级痛点。

**[#145](https://redirect.github.com/vercel-labs/json-render/issues/145) — shadcn 组件缺 `className`（2 评论）**

用户反映 `Card` 强制 `gap-3` 使统计卡片类紧凑布局无法实现，且无任何样式覆盖入口。今日 [#630](https://redirect.github.com/vercel-labs/json-render/pull/630)（已关闭，补齐 shadcn-svelte `className`）与 [#633](https://redirect.github.com/vercel-labs/json-render/pull/633)（待合并，Card 类型化 `gap` prop）双双指向该需求，是"用户提出 → 社区接力 → 逐步落地"的典型案例。

---

## 5. Bug 与稳定性

| 严重度 | 问题 | 状态 |
|---|---|---|
| 🔴 高 | [#222](https://redirect.github.com/vercel-labs/json-render/issues/222) `validate()` 静默剥离 spec 关键字段，校验通过的 spec 直接丧失事件/循环/状态能力，属数据丢失级缺陷 | ✅ 修复 PR [#654](https://redirect.github.com/vercel-labs/json-render/pull/654) 今日开启，**待评审** |
| 🟠 中 | [#376](https://redirect.github.com/vercel-labs/json-render/issues/376) 挂载 devtools-solid 清空渲染内容，渲染器退化为空 keyed span 且无报错 | ✅ 已修复（[#626](https://redirect.github.com/vercel-labs/json-render/pull/626)），Issue 已关闭 |
| 🟠 中 | [#443](https://redirect.github.com/vercel-labs/json-render/issues/443) README 快速开始示例缺 Provider 导致运行时崩溃（`useVisibility must be used within a VisibilityProvider`） | ✅ 已修复（[#618](https://redirect.github.com/vercel-labs/json-render/pull/618)），Issue 已关闭 |
| 🟡 中 | react-pdf repeat 容器可见性早于 item 作用域求值，按 `$item`/`$index` 过滤时整列表消失 | ✅ 已由 [#621](https://redirect.github.com/vercel-labs/json-render/pull/621) 修复 |
| 🟡 潜在/安全 | Solid SSR：Node 默认条件加载 DOM 构建即崩溃（引用 [#375](https://redirect.github.com/vercel-labs/json-render/issues/375)）；服务端渲染不可信 spec 无资源上限 | ⏳ 修复 PR [#625](https://redirect.github.com/vercel-labs/json-render/pull/625)、[#641](https://redirect.github.com/vercel-labs/json-render/pull/641) 均为 OPEN |

**稳定性总评**：今日两条用户报告的 Bug 全部闭环，且均在创建后 2.5 个月内解决（#376 历时约 11 周，#443 约 7 周）。遗留的最高风险项是 #222 的修复尚未合并。

---

## 6. 功能请求与路线图信号

结合用户需求与在途 PR，可识别出清晰的下一阶段路线图：

- **样式可控性**（需求 [#145](https://redirect.github.com/vercel-labs/json-render/issues/145)）→ [#630](https://redirect.github.com/vercel-labs/json-render/pull/630) 已落地，[#633](https://redirect.github.com/vercel-labs/json-render/pull/633)（Card 类型化 gap）待合并——**大概率进入下一版本**
- **Server Components 契约**：[#623](https://redirect.github.com/vercel-labs/json-render/pull/623)（core 导出 `ServerElementInfo`/`ServerComponentProps`，关联 [#580](https://redirect.github.com/vercel-labs/json-render/issues/580)）+ [#624](https://redirect.github.com/vercel-labs/json-render/pull/624)（React/Solid/Svelte/Vue 四端 materializer 统一转发）——明确的架构主线
- **Solid SSR 安全三部曲**：[#641](https://redirect.github.com/vercel-labs/json-render/pull/641)（prop 守卫 + 深度/环/节点/字符预算）→ [#643](https://redirect.github.com/vercel-labs/json-render/pull/643)（共享 helper）→ [#625](https://redirect.github.com/vercel-labs/json-render/pull/625)（SSR 导出条件，修复 #375）——指向"服务端渲染不可信 spec"这一 AI Agent 场景的刚需
- **chat 包增强**：[#654](https://redirect.github.com/vercel-labs/json-render/pull/654)（保留 spec state）+ [#640](https://redirect.github.com/vercel-labs/json-render/pull/640)（Link 组件、嵌套 Card imageUrl）
- **多端能力对齐**：[#622](https://redirect.github.com/vercel-labs/json-render/pull/622)（react-pdf 支持 functions/directives）、[#620](https://redirect.github.com/vercel-labs/json-render/pull/620)（react-native 同类对齐）
- **AI 生成质量**：[#634](https://redirect.github.com/vercel-labs/json-render/pull/634) 为 24 个缺失 example 的 catalog 组件补齐示例——直接影响喂给 LLM 的提示质量
- **MCP 体系化**：[#636](https://redirect.github.com/vercel-labs/json-render/pull/636) 统一传输错误处理（#195 一部分）

---

## 7. 用户反馈摘要

从今日 Issue 中可提炼出四类真实用户痛点：

1. **AI 工作流中的信任断裂**（[#222](https://redirect.github.com/vercel-labs/json-render/issues/222)）：核心用户画像是在"AI 生成 spec → 校验 → 渲染"管线中使用本库的开发者。`validate()` 返回成功却丢字段，使校验环节从安全网变成故障源——"直接使用渲染正常的 spec，过一遍校验就完全坏掉"。
2. **样式控制受限**（[#145](https://redirect.github.com/vercel-labs/json-render/issues/145)）：固定 `gap-3` 无法覆盖，紧凑型 UI（如统计卡片）做不了，用户希望从 spec 侧声明样式，而非改组件源码。
3. **上手摩擦**（[#443](https://redirect.github.com/vercel-labs/json-render/issues/443)）：照抄 README 即崩溃，且报错指向 `VisibilityProvider` 而文档只字未提——对新人极不友好。
4. **调试工具反噬**（[#376](https://redirect.github.com/vercel-labs/json-render/issues/376)）：挂 devtools 反而清空内容且无任何异常，排障成本高。

**积极信号**：用户使用面极广——Vite + Solid、React、Svelte、Vue、Next、TanStack Start、react-pdf、react-native、MCP 场景均有实践反馈，说明多框架策略已获得真实采用；两个今日闭环的 Bug 也在评论中体现了维护响应效率。

---

## 8. 待处理积压

| 事项 | 年龄/规模 | 建议 |
|---|---|---|
| [#222](https://redirect.github.com/vercel-labs/json-render/issues/222) `validate()` 剥离字段 | **开启 278 天**（2026-03-16），1 👍 | 已有 PR [#654](https://redirect.github.com/vercel-labs/json-render/pull/654)，**建议优先评审合并**，这是当前最影响 AI 工作流信任的缺陷 |
| [#145](https://redirect.github.com/vercel-labs/json-render/issues/145) shadcn className | **开启约 295 天**（2026-02-24） | #630 已部分落地；#633 合并后可评估是否完全满足并关闭 |
| 关联 Issue 状态核对 | #375 / #580 / #195 / #444 | 今日多个 PR 引用这些 Issue，建议维护者核对状态并同步进展，避免社区反复询问 |
| 评审积压 | **20 个 OPEN PR** | 其中 #623/#624/#641/#625/#622/#620 为功能主线，且存在依赖链（#625 builds on #641，#633 builds on #632），评审延迟会级联阻塞 |
| 版本发布 | 今日合并 8 个 PR，含 2 个用户可直接感知的修复（#618、#626） | **0 个 release**——npm 用户仍在承受已修复的 Bug，建议尽快发布补丁版本 |
| 贡献集中度 | 28 个 PR 中 ≥19 个来自单一作者 lahfir（含 co-author） | bus factor 偏低，建议通过 #619 新增的评审流程培育更多独立贡献者 |

**健康度结论**：活跃度高、问题闭环速度快、路线图清晰，短期风险集中在「修复未发版」与「评审带宽」两点，长期风险为贡献者集中。

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# 📊 CopilotKit 项目动态日报

**📅 日期：2026-12-19** ｜ **仓库：[CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit)** ｜ **数据周期：过去 24 小时**

---

## 一、今日速览

过去 24 小时项目共产生 **15 条动态**（Issues 2 条 + PRs 13 条），其中 11 条 PR 待合并、2 条 PR 已关闭，**无新版本发布**。今日活动呈「**缺陷修复 + 文档体系重构持续推进**」双主线格局：昨日新报的 Angular 重复渲染 Bug（[#8862](https://redirect.github.com/CopilotKit/CopilotKit/issues/8862)）在约 24 小时内即获得社区提交的修复 PR（[#8863](https://redirect.github.com/CopilotKit/CopilotKit/pull/8863)），Issue→Fix 的闭环速度是本项目当前最突出的健康度亮点。文档主力贡献者 tylerslaton 的 7-PR 文档堆栈今日有 4 条更新，shell-docs 大重构持续投入中。需留意的风险信号：**待评审 PR 中约半数已积压 30 天以上**，安全依赖类 PR [#7871](https://redirect.github.com/CopilotKit/CopilotKit/pull/7871) 历时约 2 个月方才关闭。综合评估：**社区贡献活跃、响应迅速，但评审吞吐量存在瓶颈**。

---

## 二、版本发布

今日无新版本发布，变更仍处于 PR 评审管道中积累。本节省略。

---

## 三、项目进展

### 今日关闭的 PR（2 条）

| PR | 内容 | 意义 |
|---|---|---|
| [#8764](https://redirect.github.com/CopilotKit/CopilotKit/pull/8764) | `test(examples)`：为 cloudflare-agents 冒烟测试提供 rc.41 所需格式的 render_ui fixtures | 源自 issue [#8735](https://redirect.github.com/CopilotKit/CopilotKit/issues/8735) 的深度排查，其关闭标志着 Cloudflare Agents 集成中 sales dashboard 无法渲染的测试链路问题处理告一段落 |
| [#7871](https://redirect.github.com/CopilotKit/CopilotKit/pull/7871) | `chore(showcase)`：claude-agent-sdk 0.2.104 → 0.2.121 | 修复安全漏洞 **GHSA-h4mw-j7qp-8mwm**（resume 选项参数注入），osv-scanner 已验证修复生效 |

### 管道中新增/推进的修复（待合并 11 条中的新增部分）

- [#8863](https://redirect.github.com/CopilotKit/CopilotKit/pull/8863) `fix(angular)`：对齐 React/Svelte 的消息与 tool call 去重行为，直接解决 [#8862](https://redirect.github.com/CopilotKit/CopilotKit/issues/8862)。
- [#8865](https://redirect.github.com/CopilotKit/CopilotKit/pull/8865) `fix(shared)`：修复 `readFileAsBase64` 对 0 字节空文件的误判拒绝。
- [#8860](https://redirect.github.com/CopilotKit/CopilotKit/pull/8860) `docs`：修正文档指南中 3 处与实际行为不符的描述，关闭 [#8851](https://redirect.github.com/CopilotKit/CopilotKit/issues/8851)。
- [#8687](https://redirect.github.com/CopilotKit/CopilotKit/pull/8687) `fix(core)`：修复实时 socket 使用一次性 join token 导致断线无法重连的问题，今日有更新。

### 整体推进评估

今日属于**稳定化日**而非功能日：2 条 PR 关闭（1 条测试链路收尾 + 1 条安全更新），3 条新修复进入管道，7-PR 文档堆栈（搜索→SEO→Ask AI 加固→agent markdown→内容×3）持续滚动更新。项目在多框架行为一致性、运行时连接稳定性、Python/A2UI 文档完整度三条线上均有净进展，但因核心堆栈尚未合入，**未产生可发布的增量**。

---

## 四、社区热点

今日评论数最多的两条动态均为新开 Issue（各 2 条评论）：

**1. [#8862](https://redirect.github.com/CopilotKit/CopilotKit/issues/8862) Angular 聊天重复渲染 Bug**（abhiramshaji-cyber，12-18 创建）
作者详细描述了两种重复渲染场景：`agent.messages` 中同 id 消息渲染两次、单条 assistant 消息携带重复 tool call id 时工具卡片渲染两次，并明确肯定「React 和 Svelte 的消息视图已经处理得很好」。**核心诉求是框架间行为一致性**——Angular 应对齐 React/Svelte 已有的去重逻辑。该 Issue 触发了高效的社区协作：tomwangcn 当日即提交修复 PR [#8863](https://redirect.github.com/CopilotKit/CopilotKit/pull/8863)。

**2. [#8864](https://redirect.github.com/CopilotKit/CopilotKit/issues/8864) AGENTS.md 作用域越界问题**（MicroMilo，12-18 创建）
指出 `tools/genui-eval/AGENTS.md`（main @ `5ea7f88319ec`）对目录加载范围之外的 `packages/shared/src/generative-ui/prompt-spec.ts` 施加了绑定性工作流、验收与禁止规则（第 9 行及 13-34 行，涉及 held-out 评估等约束）。这反映了 **AI 编码代理场景下 AGENTS.md 治理规范的实际工程需求**——规则文件的作用域边界需要明确定义，否则会误导依赖其行事的 AI 贡献者。

**3. 附加观察**：[#8764](https://redirect.github.com/CopilotKit/CopilotKit/pull/8764) 的关闭讨论展现了项目良性的协作文化——作者在 PR 中明确感谢 [#8735](https://redirect.github.com/CopilotKit/CopilotKit/issues/8735) 的排查 write-up「节省了大量时间」，并称赞 [#8689](https://redirect.github.com/CopilotKit/CopilotKit/pull/8689) 的 Standard UI 移植工作。

---

## 五、Bug 与稳定性

按严重程度排列（标注是否已有 fix PR）：

| 严重度 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| 🟠 中高 | **实时 socket 断线后无法重连**：`@copilotkit/core` 的 thread-list 与 memory stores 将 30 秒生命周期的一次性 `join_token` 作为静态 Phoenix params 传入，网关首次使用后即删除该 token，断线重连失败，影响 Intelligence gateway 的线程列表与记忆同步 | [PR #8687](https://redirect.github.com/CopilotKit/CopilotKit/pull/8687)（OPEN，待审） | ✅ 即该 PR 本身 |
| 🟡 中 | **Angular 聊天重复渲染**：同 id 消息与 tool call 重复渲染，与 React/Svelte 行为不一致 | [Issue #8862](https://redirect.github.com/CopilotKit/CopilotKit/issues/8862)（OPEN） | ✅ [PR #8863](https://redirect.github.com/CopilotKit/CopilotKit/pull/8863)（OPEN，待合并） |
| 🟡 中低 | **空文件（0 字节）附件失败**：`readFileAsBase64` 将 data URL 逗号后的空字符串误判为读取失败 | [PR #8865](https://redirect.github.com/CopilotKit/CopilotKit/pull/8865)（OPEN） | ✅ 即该 PR 本身 |
| 🟢 低 | **文档描述漂移**：`.claude/docs/documentation.md` 中解析优先级、引用树等 3 处描述与 `showcase/shell-docs` 实际行为不符 | [PR #8860](https://redirect.github.com/CopilotKit/CopilotKit/pull/8860)（OPEN，关闭 #8851） | ✅ 即该 PR 本身 |
| ⚪ 已处理 | **安全漏洞**：claude-agent-sdk 0.2.104 参数注入（GHSA-h4mw-j7qp-8mwm） | [PR #7871](https://redirect.github.com/CopilotKit/CopilotKit/pull/7871)（已关闭） | ✅ 已处理，但响应耗时约 2 个月 |

**稳定性小结**：今日无崩溃/回归类报告；主要风险集中在实时连接可靠性（#8687）与框架渲染一致性（#8862），且两者均已有修复方案在管道中，等待评审合入。

---

## 六、功能请求与路线图信号

今日无显式功能请求 Issue，但从活跃 PR 可读出清晰的路线图方向：

1. **多框架一等公民化（信号最强）**：[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) 为每个「框架×前端」组合提供完整 quickstart（Vue/LangGraph、Angular、React Native、React SPA 等）并退役框架落地页；[#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) 补齐 Vue v2 API 的 `DelegationLog.vue` 委托日志示例；[#8382](https://redirect.github.com/CopilotKit/CopilotKit/pull/8382) 修正 Vue 工具渲染指南。结合 #8862→#8863 的 Angular 对齐修复，**Vue 与 Angular 的支持深度是明确的下一阶段重点**。
2. **文档体系与 DX 大重构**：7-PR 堆栈（[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) 搜索排序 → SEO → Ask AI 加固 → agent markdown → 内容×3）显示团队正系统性重建 shell-docs，重点解决站点搜索质量问题（此前 "mastra"、"human in the loop"、"angular" 等查询无法正确命中）。[#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) 作为堆栈预览顶层的 Railway 变通机制，亦反映其工程化推进深度。
3. **Python / A2UI 生态深化**：[#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354) 配置 Python A2UI 后端自动注入（`inject_a2ui_tool` 独立 opt-in）；[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) 补全 Python quickstart，含 fail-closed `authorization_scope_resolver` 安全示例。
4. **运行时安全与连接加固**：#7871（依赖安全）+ #8687（一次性 token 重连）表明该方向为持续投入项。

---

## 七、用户反馈摘要

从今日 Issue/PR 讨论中提炼的真实用户声音：

**痛点**
- **非 React 框架的「二等公民」体验**（#8862）：Angular 用户遇到 React/Svelte 不存在的重复渲染问题，需自行绕过，跨框架行为差异是实际采用障碍。
- **文档与代码行为漂移**（#8864、#8860）：AGENTS.md 作用域越界、解析优先级描述过时——既影响依赖文档上手的用户，也会误导依赖 AGENTS.md 工作的 AI 编码代理，属于新型工程实践风险。
- **实时连接可靠性**（#8687）：30 秒一次性 token 被静态传入导致断线重连失败，影响 thread 列表与记忆同步的持续可用性。

**满意点**
- 「React 和 Svelte 的消息视图处理得**非常出色**」（really nicely）——核心框架的消息去重逻辑获用户认可（#8862）。
- 社区排查文化获好评：#8764 作者感谢 #8735 的排查记录「节省大量时间」，称赞 #8689 Standard UI 移植「非常出色的工作」。

**协作氛围**：Bug 报告质量高（含复现细节、跨框架对比）；issue 提出 24 小时内即出现社区修复 PR，贡献响应意愿强。

---

## 八、待处理积压

以下 PR 开放时间较长，建议维护者优先评审：

| PR | 开放时长 | 内容 | 关注理由 |
|---|---|---|---|
| [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) | **~39 天**（11-10 起） | Python quickstart 补全 | 含 fail-closed 授权最佳实践示例，涉及安全指引 |
| [#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354) | ~38 天 | Python A2UI 后端自动注入 | 生态扩展，含共享部署鉴权说明 |
| [#8382](https://redirect.github.com/CopilotKit/CopilotKit/pull/8382) | ~37 天 | Vue 工具渲染指南修正 | 多框架战略相关 |
| [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) / [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) | ~32 天 | 搜索排序 / Vue 委托日志示例 | 7-PR 文档堆栈底层，阻塞整栈合入 |
| [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) / [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) | ~30 天 | 文档堆栈预览 / 框架 quickstart | 堆栈顶层，依赖底层先合入 |
| [#8687](https://redirect.github.com/CopilotKit/CopilotKit/pull/8687) | ~12 天 | 实时 socket 重连修复 | **核心连接稳定性，建议提升评审优先级** |

**Issues 跟进提醒**：[#8862](https://redirect.github.com/CopilotKit/CopilotKit/issues/8862)（Angular 重复渲染）需跟进 [#8863](https://redirect.github.com/CopilotKit/CopilotKit/pull/8863) 的评审合并以完成闭环；[#8864](https://redirect.github.com/CopilotKit/CopilotKit/issues/8864) 需 docs 维护者就 AGENTS.md 作用域治理给出明确决策。

---

## 🏥 综合健康度评估

**指标速览**：24h 动态 15 条 ｜ Issue 闭环率 0/2（均为昨日新开，属正常）｜ PR 关闭 2/13 ｜ 活跃贡献者 8+ 名（含 6 名 PR 侧社区/外部贡献者）｜ 修复响应延迟 <24h（#8862→#8863）

**结论**：CopilotKit 当前处于**「高活跃、快响应、文档重构攻坚期」**。社区贡献多元化、Bug 报告与修复闭环速度快是核心优势；主要风险在于**文档堆栈类 PR 评审周期偏长（30+ 天）**与**安全类 PR 处理耗时（~60 天）**，提示维护者评审带宽可能已趋饱和。建议：优先处理 #8687（连接稳定性）与 #8863（有明确 Issue 对应），并考虑为文档堆栈建立分批合入节奏以降低整栈阻塞风险。

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*