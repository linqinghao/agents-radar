# 生成式 UI 生态日报 2026-12-23

> Issues: 29 | PRs: 111 | 覆盖项目: 4 个 | 生成时间: 2026-12-23 05:18 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告

**数据基准日**：2026-12-23（各项目过去 24 小时动态）｜**覆盖项目**：a2ui、OpenUI、json-render、CopilotKit

---

## 1. 生态全景

生成式 UI 生态在 2026 年末整体进入“生产化深水区”：四个头部项目同日合计 **111 条 PR 更新**（38 合并/关闭、73 待合并），全部维持高活跃，但节奏明显分化——OpenUI 以单日 **10 个包版本**领跑发布，a2ui 与 CopilotKit 处于大功能蓄力期（MCP 嵌入基建、运行时修复），json-render 在版本发布前做 8-PR 级的流式性能攻坚。社区诉求焦点已从“能否生成 UI”整体迁移到**流式正确性、生产合规、可量化的性能与成本**三个维度。MCP 正在成为生成式 UI 的统一交付通道，且跨层组合已经出现（CopilotKit 主动集成 A2UI）。与此同时，Zod 4 迁移在两个项目同周引爆，标志生态级依赖债务进入集中偿还期。

---

## 2. 各项目活跃度对比

| 项目 | Issue（新开/活跃 → 关闭） | PR（待合并 → 合并/关闭） | Release | 合并率* |
|---|---|---|---|---|
| **a2ui** | 16 → 6（22 条更新，bug 流入偏多） | 28 → 13（41 条更新） | 0（angular 0.20.0 发布 PR #4956 进行中） | ~32% |
| **OpenUI** | 3 → 0 | 9 → 16（25 条） | **10**（全为 patch/minor，无破坏性变更） | 64% |
| **json-render** | 0 → 0 | 12 → 0 | 0 | 0% |
| **CopilotKit** | 4 → 0（全部保持 OPEN） | 24 → 9（33 条） | 0 | ~27% |

*\*合并率 = 本期更新中已合并/关闭占比，各项目统计口径沿用其日报，横向以量级参考。*

**三个关键读数**：
- **Issue 侧分化显著**：a2ui 承担最多的社区摩擦（16 条新开/活跃，P0 均当日闭环但中高危 bug 积压上行）；OpenUI 与 json-render 几乎零故障输入，QA 管道健康。
- **发布侧仅 OpenUI 有产出**：Changesets 自动化驱动单日 10 版本；其余三家均为“高产出、暂缓合入”，与各自的大型挂起项互相印证（a2ui #3874 挂 7 周、CopilotKit 24 条审查积压、json-render 12 条依赖链 PR）。
- **社区贡献质量分化**：a2ui 出现“报告者本人直接提交修复”（#4950→#4951），CopilotKit 出现“单日 5 连修复 PR”（sinaAvZ），均为参与深度升级的信号。

---

## 3. 共同关注的功能方向

**① 流式渲染的正确性与性能（4/4 项目，唯一全生态共有主题）**
- json-render：#655–#663 八连 PR 全链路重构（按值 diff、开放元素局部解析、store 按路径订阅、增量续写），自带基准：1,967 个 shadcn 元素 × 1,000 次状态更新、20 条真实 AI SDK 回复；
- OpenUI：#2042 解析器容错（模型漏写右括号不再吞掉后续语句）、#2059 流式切换（`isStreaming` true→false）时引用渲染重复 key；
- a2ui：#4950（web_core 绑定 `/items` 后 props 不更新）与 #4944（Python `formatString` 不刷新）——同类响应性缺陷**跨 SDK 出现**，用户视数据绑定为 A2UI 核心契约；
- CopilotKit：#8906 事件批超 WebSocket 10MB 上限致静默断连+重发死循环、#8905 已停止 run 的事件被强制丢弃。

**② MCP / Agent 工具链集成（3/4）**
a2ui 的 `@a2ui/embed` MCP Apps 基建闭环（#4299 iframe 沙箱 → #4300 构建 API → #4334 → #4504 无服务端 LLM 的 Express 工具）；json-render #637 对齐 MCP `structuredContent` 规范；CopilotKit #8899（A2UI interrupt 的 HITL 恢复）与 #8354（Python `inject_a2ui_tool`）。**CopilotKit 主动消费 A2UI，说明“框架层组装协议层”的跨层组合已经发生。**

**③ Zod 3→4 迁移与依赖安全（2/4，严重度最高）**
a2ui #4941：web_core 声明 `zod ^4.6.6` 却读取 zod 3 内部结构 `_def`，fresh install 下数据绑定渲染 `[object Object]`，波及 `@a2ui/lit`——**影响所有新装用户**；CopilotKit #7967：多包仍锁 Zod 3 且关联安全通告，悬置约 2 个月（6 评论，本期最热 Issue）。同一依赖升级在两个项目同时成为最高优先级风险，属生态级债务。

**④ 生产级安全与信任边界（3/4）**
a2ui #4714（绑定的用户数据被解释为 Markdown 渲染）与 #4938（严格 CSP 下内联 style 失效）；OpenUI #2060（外部 favicon 请求向第三方泄露私有源主机名）；CopilotKit litellm GHSA 修复 #8909。

**⑤ 多框架 / 多渲染器一致性（3/4）**
OpenUI #2056/#2057 将 refresh 能力当日铺向 Vue/Svelte/Angular/Swift/Kotlin；json-render #659 修 React Native/Solid 的流式行丢失；a2ui #4917 web 与 Flutter 同值不同显。**“一次定义、多端一致”是共有交付承诺，也是共有质量成本。**

---

## 4. 差异化定位分析

| 维度 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| **生态层次** | 协议规范层 | 端到端产品层（含云端商业线） | 渲染内核层 | 应用框架层 |
| **技术路线** | 声明式 A2UI spec（v1→v1.1 规划中）；Dart/Python/npm/Swift 多 SDK、web/Flutter/Angular/Lit 多渲染器 | lang-core 系统提示词驱动的 LLM DSL + 六框架运行时；Changesets 高频发布 | JSON/YAML spec 流式渲染；React/RN/Solid；按路径订阅 store | React 框架 + v2 runtime（threads/agents/HITL）；集成 LangGraph/Mastra/AG-UI |
| **目标用户** | 需要跨端、跨协议版本一致性的平台团队 | 全栈 AI 应用开发者、仪表盘/数据场景（含 SaaS 用户） | 对首帧与流式性能敏感的库级集成者（AI SDK/chat） | 生产级 Copilot 应用团队（含合规需求） |
| **当期重心** | MCP Apps 嵌入基建、规范治理（#4892 需先于 v1.1 裁定）、Storybook 工具链 | 仪表盘 refresh 全框架铺开、QA 修缮、自托管体验 | 8-PR 性能重构链 + MCP 结构化输出 | 运行时稳定性、安全清偿、文档重构、服务裁剪（#8894） |

**差异本质是“层次”而非“赛道”**：a2ui 卖规范一致性（issue 面宽说明其 SDK 面已宽）、json-render 卖渲染性能（唯一带真实基准的优化链）、OpenUI 卖开发效率与交付速度（64% 关闭率、单日 10 版本）、CopilotKit 卖生产运行时能力（threads/HITL/agent 集成）。CopilotKit × A2UI 的集成动向表明框架层正向协议层“采购组件”——**选型者可按“协议—内核—产品—框架”四层组合方案，无需绑定单一全栈。**

---

## 5. 社区热度与成熟度

- **a2ui：社区摩擦最多，治理最成熟**。16 条新开/活跃 Issue 居四项目之首，单用户一日连报三条格式化缺陷（#4915/#4916/#4917）说明生产渗透面广；夜间 CI 主动捕获回归（#4891/#4889 四天闭环）、当日打标分流、单包按需发布，流程成熟度高。风险：bug 积压上行（#4941/#4933 均无直接 fix PR）。
- **OpenUI：迭代最快，输入/输出比最健康**。3 条新 Issue vs 16 条合并，QA 自测粒度细（#1953/#2037/#2046）。显性风险仅 #1779 破坏性变更 PR 挂 22 天无版本决策。
- **CopilotKit：体量最大、社区参与最深，但响应瓶颈显现**。33 条 PR 居首；社区从“报障”升级为“修障”（sinaAvZ 单日 5 PR、abhiramshaji #8896）；但 24 条待合并审查积压、最热 Issue #7967 悬置 2 个月，官方排期透明度是当前短板。
- **json-render：社区最静默，风险最集中**。0 Issue、0 合并；12 条 PR 中 11 条来自单一作者（lahfir），#655→#663 依赖链使任一评审延迟都阻塞版本主线；外部贡献者 Railly 的 #654 仍待响应，存在贡献流失风险。

**排序结论**：社区活跃度 a2ui（广度）≈ CopilotKit（深度）> OpenUI > json-render；交付/迭代速度 OpenUI > a2ui > CopilotKit > json-render（0 合并）。

---

## 6. 值得关注的趋势信号

**① 生态进入“正确性还债期”**。a2ui 单日暴露时区、货币精度（JPY 显示 `.50` 属事实性错误）、epoch 格式化回归（0.12.0 起）、复数形式四簇基础函数缺陷；OpenUI 用户踩流式切换边界。→ **参考**：选型时验证格式化/i18n/时区的测试覆盖与回归历史，而非只看 demo——这类缺陷在企业落地中是事实错误而非体验问题。

**② MCP 成为生成式 UI 的统一交付通道，且生态已分层**。三家同时投入（沙箱 iframe 运行时、structuredContent、工具注入），UI 正从“应用内 SDK”变为“agent 工具的输出物”。→ **参考**：把 MCP 兼容性、沙箱模型、结构化输出列为一等选型指标。

**③ Zod 4 迁移破坏方式隐蔽：声明兼容 ≠ 运行时兼容**。a2ui #4941 声明 v4 却读 v3 内部 API，fresh install 即坏；CopilotKit 用户被锁含漏洞依赖树 2 个月。→ **参考**：升级 schema 依赖时用干净环境 CI 验证 fresh install，并审计对依赖内部 API（如 `_def`）的隐式契约。

**④ 性能与成本进入可量化竞争，提示词工程成为性能表面**。json-render 以真实基准建立话语权；a2ui #3402 量化提示词矛盾指令的代价（2,471–3,933 思考 token、+7–12 秒/轮）。→ **参考**：做延迟/成本预算时，把系统提示词长度与指令一致性纳入性能审计。

**⑤ 安全与信任边界密集进入需求清单，企业信号明确**。注入（#4714）、CSP 合规（#4938）、隐私泄露（#2060）、依赖通告——同期四个独立事件。→ **参考**：企业落地前审查数据/模板信任边界、严格 CSP 兼容性、对外请求清单。

**⑥ 协议版本与破坏性变更窗口临近**。a2ui v1.1 信号明确（#4895 紧凑调用、#4892 需先裁定）、angular 0.20.0 强制选择器迁移（`a2ui-v09-surface` → `a2ui-surface`）；OpenUI #1779 破坏性 PR 挂 22 天。→ **参考**：锁定 minor 版本、订阅 release note，对选择器改名/必填参数前置类变更提前准备 codemod。

---

*方法说明：各项目数据口径沿用其日报原文（a2ui 计 Issue/PR 更新、OpenUI 计新增、json-render 本期 Issue 与评论数据缺失）；合并/关闭状态以仓库实际为准。*

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报

**仓库**：[a2ui-project/a2ui](https://github.com/a2ui-project/a2ui) | **日期**：2026-12-23 | **数据窗口**：过去 24 小时

---

## 1. 今日速览

项目处于**高度活跃期**：过去 24 小时共 22 条 Issue 更新（16 新开/活跃，6 关闭）与 41 条 PR 更新（28 待合并，13 合并/关闭），新增 PR 密集（#4951、#4949、#4948、#4952–#4954 于昨日提交，#4956、#4957 今日提交），核心维护者 polina-c、josemontespg、ditman 均持续产出。今日无版本发布，但 **[@​a2ui/angular 0.20.0 发布 PR（#4956）已提交](https://redirect.github.com/a2ui-project/a2ui/pull/4956)**，发布流程正在进行。Bug 流入明显偏多，集中在**数据绑定响应性、Zod 3→4 兼容性、日期/数字/货币格式化**三条主线；两条 P0 级 CI 失败（#4891、#4889）已确认关闭，夜间 CI 机制运转正常。整体健康度：**活跃度高、分流响应快（多数新 Issue 当日打上 first-line-handled 标签），但 bug 积压上行需要关注**。

---

## 2. 版本发布

今日无新版本发布（Release 数：0）。

值得注意：发布准备 PR [**#4956 release(angular): @​a2ui/angular 0.20.0**](https://redirect.github.com/a2ui-project/a2ui/pull/4956) 今日开立，是自上次合并发布（#4897）以来唯一含消费端变更的包，其余 Python/Dart/npm/Swift 包均无新提交、自动标记为 `NoRelease`。这表明项目采用**精细粒度的按需发布策略**，Angular 端 `a2ui-surface` 选择器统一相关变更即将落地（见第 3 节）。

---

## 3. 项目进展

### 已合并/关闭的 PR（今日展示 8 条，共关闭 13 条）

| PR | 内容 | 意义 |
|---|---|---|
| [#4299](https://redirect.github.com/a2ui-project/a2ui/pull/4299) | `@a2ui/embed` 内部 MCP App iframe 运行时 | MCP App 宿主沙箱渲染链路闭环 |
| [#4300](https://redirect.github.com/a2ui-project/a2ui/pull/4300) | `@a2ui/embed/build` 编程式 API（`defineConfig`/`build`） | 构建工具链程序化入口 |
| [#4334](https://redirect.github.com/a2ui-project/a2ui/pull/4334) | embed 应用内 Markdown 渲染 | 修复 `[MarkdownDirective]` 警告与裸字符显示 |
| [#4504](https://redirect.github.com/a2ui-project/a2ui/pull/4504) | `@a2ui/embed/mcp/server` 集成 Express 工具 | MCP 服务器无需服务端 LLM 即可产出 Express UI |
| [#3754](https://redirect.github.com/a2ui-project/a2ui/pull/3754) | CI 夜间全量运行 + 失败自动开 Issue | 已被验证：#4891/#4889 即为夜间运行捕获 |
| [#3527](https://redirect.github.com/a2ui-project/a2ui/pull/3527) | 分流文档拆分（操作手册 vs 背景说明） | 维护流程标准化 |
| [#3321](https://redirect.github.com/a2ui-project/a2ui/pull/3321) | Dart agent 对齐 blueprints 更新 | 跨 SDK 一致性 |
| [#4887](https://redirect.github.com/a2ui-project/a2ui/pull/4887) | dependabot 依赖组升级（含 zod 3.25.76→4.6.6） | 由新 PR [#4948](https://redirect.github.com/a2ui-project/a2ui/pull/4948) 接续 |

**最显著进展**：`@a2ui/embed` 系列（#4299→#4300→#4334→#4504）形成完整闭环——构建 API、iframe 运行时、Markdown 渲染、Express 工具注册，**MCP Apps 场景的基础设施基本成型**。

### 关闭的重要 Issue
- [#4009](https://redirect.github.com/a2ui-project/a2ui/issues/4009)（P1）：Angular `<a2ui-surface>` 选择器跨协议版本统一——配套护栏 PR [#4949](https://redirect.github.com/a2ui-project/a2ui/pull/4949)（CI 禁止新增 `a2ui-v09-surface` 引用）昨日提交，改名工作进入防回归阶段
- [#2653](https://redirect.github.com/a2ui-project/a2ui/issues/2653)：跨渲染器标签命名规范最终定论
- [#1421](https://redirect.github.com/a2ui-project/a2ui/issues/1421)：JSON Schema 目录 → Zod 转换工具诉求关闭（与 Zod 迁移主线相关）
- [#4699](https://redirect.github.com/a2ui-project/a2ui/issues/4699)：Angular README 文档修复

### 进行中的大型工作
- **Storybook 工具链三部曲**（ditman，12-22 提交）：[#4952](https://redirect.github.com/a2ui-project/a2ui/pull/4952) addon 核心 + web-components 适配器、[#4953](https://redirect.github.com/a2ui-project/a2ui/pull/4953) Foundation 画廊迁移（替换 5,069 行自研 workbench）、[#4954](https://redirect.github.com/a2ui-project/a2ui/pull/4954) vegachart 画廊——为所有目录提供统一交互式调试工作台
- [#4951](https://redirect.github.com/a2ui-project/a2ui/pull/4951)：数据绑定失效修复（详见第 5 节）
- [#4957](https://redirect.github.com/a2ui-project/a2ui/pull/4957)：Docs 工作流拆分为只读检查 + 部署两 job，收敛 `contents: write` 权限

**整体评估：项目在 MCP 嵌入生态、开发者工具、CI 可观测性三个方向同步推进，单日净关闭 13 条 PR，节奏健康。**

---

## 4. 社区热点

按评论数排序的活跃讨论：

1. **[#1421（4 评论，已关闭）](https://redirect.github.com/a2ui-project/a2ui/issues/1421)** — JSON Schema 目录与 Zod 组件 schema 双份手工维护导致漂移（关联 #1384）。诉求本质：**单一事实来源**。其关闭与正在进行的 Zod 4 迁移（#4948/#4941）同频，是社区对 schema 治理的持续推动。
2. **[#4401（4 评论）](https://redirect.github.com/a2ui-project/a2ui/issues/4401)** — Dart 端 `fromJson` 校验失败时 `path == null`，嵌套错误无法定位字段。诉求：**可诊断的错误信息**，对调试代理生成 UI 至关重要。
3. **[#4009（4 评论，已关闭）](https://redirect.github.com/a2ui-project/a2ui/issues/4009)** — Angular 选择器硬编码 `a2ui-v09-surface` 带来的版本锁定问题，与 #2653 命名规范讨论联动，反映**多协议版本共存的 API 简洁性诉求**（标签 `a: api-simplicity`）。
4. **[#4915（3 评论）](https://redirect.github.com/a2ui-project/a2ui/issues/4915) / [#4917](https://redirect.github.com/a2ui-project/a2ui/issues/4917)** — DateTimeInput 修改时间丢失 UTC 偏移、web 与 Flutter 显示不一致。用户 VadimBig 一日内连续报告三条格式化类问题（#4915/#4916/#4917），**时区与本地化正确性是真实生产环境的痛点**。
5. **[#4714（3 评论）](https://redirect.github.com/a2ui-project/a2ui/issues/4714)** — 数据绑定的字符串被当作 Markdown 渲染的注入风险问题：用户输入内容不应被解释为 agent 生成的 Markdown。诉求：**数据与模板的信任边界**。
6. **[#3402（2 评论）](https://redirect.github.com/a2ui-project/a2ui/issues/3402)** — Express 提示词中矛盾指令导致 Gemini 每轮消耗 **2,471–3,933 个思考 token（增加 7–12 秒延迟）**。诉求：**提示词工程直接影响端到端延迟与成本**。

---

## 5. Bug 与稳定性

按严重程度排列（今日 P0 均已闭环）：

| 级别 | Issue | 问题 | 修复状态 |
|---|---|---|---|
| P0 | [#4891](https://redirect.github.com/a2ui-project/a2ui/issues/4891)、[#4889](https://redirect.github.com/a2ui-project/a2ui/issues/4891) | main 分支 Skill 验证 / Python CI 失败 | ✅ 已关闭（夜间 CI 捕获并修复） |
| 高 | [#4941](https://redirect.github.com/a2ui-project/a2ui/issues/4941) | **web_core 0.19.0 声明 `zod ^4.6.6` 但代码读取 zod 3 内部结构**（`_def`），fresh install 下数据绑定渲染为 `[object Object]`，波及 `@a2ui/lit` 0.17.2 | ⚠️ 无直接 fix PR；依赖迁移 PR [#4948](https://redirect.github.com/a2ui-project/a2ui/pull/4948) 进行中 |
| 高 | [#4950](https://redirect.github.com/a2ui-project/a2ui/issues/4950) | 绑定 `/items` 后 `updateDataModel` 写入子路径，props 不更新（容器共享导致 stabilize 比较相等） | ✅ 修复 PR [#4951](https://redirect.github.com/a2ui-project/a2ui/pull/4951) 当日提交（报告者本人） |
| 中 | [#4944](https://redirect.github.com/a2ui-project/a2ui/issues/4944) | Python `a2ui_core` 中 `formatString` `${/name}` 只渲染一次，数据变化不刷新——与 #4950 同类，**疑似跨 SDK 的响应性缺陷模式** | ❌ 待修复 |
| 中 | [#4933](https://redirect.github.com/a2ui-project/a2ui/issues/4933) | `formatDate` 对 epoch 毫秒数返回空字符串，**0.12.0 起的回归**（0.11.0 正常） | ❌ 待修复 |
| 中 | [#4938](https://redirect.github.com/a2ui-project/a2ui/issues/4938) | basic 目录组件写内联 `style` 属性，严格 CSP（无 `unsafe-inline`）下布局丢失 | ❌ 待修复 |
| 中 | [#4916](https://redirect.github.com/a2ui-project/a2ui/issues/4916) | `formatCurrency` 所有币种默认 2 位小数：JPY 显示 `.50`，小数值四舍五入为 `0`——**金额误报** | ❌ 待修复 |
| 中 | [#4915](https://redirect.github.com/a2ui-project/a2ui/issues/4915) / [#4917](https://redirect.github.com/a2ui-project/a2ui/issues/4917) | DateTimeInput 丢 UTC 偏移；web/Flutter 同值不同显 | ❌ 待修复 |
| 低 | [#4931](https://redirect.github.com/a2ui-project/a2ui/issues/4931) | Dart `pluralize` 负数选错复数形式（英语 -1 → "degrees"，波兰语 -3 误选） | ❌ 待修复 |
| 低 | [#4930](https://redirect.github.com/a2ui-project/a2ui/issues/4930) | Express 提示生成器仅嵌套 1 层属性，深层属性被丢弃导致 LLM 无法生成合法 UI | ❌ 待修复 |
| 规范 | [#4892](https://redirect.github.com/a2ui-project/a2ui/issues/4892) | 目录缺省 `protocolVersion` 时文本/schema/各 SDK 解读不一致 | ❌ 待修复 |

**稳定性结论**：P0 响应闭环良好（4 天内解决），但**格式化/响应性/依赖兼容三簇 bug 同时进入，建议优先处理 #4941（影响面：所有新装用户）与 #4933（已发布回归）**。

---

## 6. 功能请求与路线图信号

- **[#4895 [v1.1] 紧凑函数调用](https://redirect.github.com/a2ui-project/a2ui/issues/4895)**（wrenj）：v1.0 中一行条件表达式需 18 行 JSON，提案扁平化参数 + 裸调用动作。**明确标注 v1.1，是下一协议版本的最直接信号**。
- **[#4401](https://redirect.github.com/a2ui-project/a2ui/issues/4401)**：Dart 解析器/图错误返回字段路径——错误可诊断性方向，已有讨论热度（4 评论），大概率纳入后续版本。
- **[#4714](https://redirect.github.com/a2ui-project/a2ui/issues/4714)**：Text 组件数据绑定字符串的纯文本模式（防 Markdown 注入/误渲染），与安全诉求结合，纳入可能性高。
- **[#4928](https://redirect.github.com/a2ui-project/a2ui/issues/4928)**（gspencergoog）：Foundation v1 目录补 `instructions` 块 + 精选 skill 示例——源自 PR #4829 评审意见，属于 Foundation 目录完善路线。
- **[#3874 remove_a2ui_thinking](https://redirect.github.com/a2ui-project/a2ui/pull/3874)**（polina-c）：过滤模型思考流中的 A2UI 内部独白（关联 #3576），提升等待期 UX，正在推进中。
- **Storybook 工具链（#4952–#4954）**：目录画廊/调试工作台成为基础设施投资方向，间接降低外部伙伴目录接入成本。
- **#4956 发布节奏**：单包按需发布（其余 NoRelease）说明版本策略成熟，**下一版本（angular 0.20.0）将携带选择器统一变更，升级者需从 `a2ui-v09-surface` 迁移至 `a2ui-surface`**。

---

## 7. 用户反馈摘要

- **真实痛点集中于“正确性”而非“能力”**：时区（#4915/#4917）、货币精度（#4916：JPY 带 `.50` 属于事实性错误）、复数（#4931）、epoch 格式化回归（#4933）——用户已在生产环境中依赖这些基础函数。
- **响应性是跨 SDK 的共性预期**：#4950（web_core）与 #4944（Python）在同两天内先后报告，说明用户将数据绑定视为 A2UI 核心契约；其中 #4950 的报告者 bali48 直接提交了修复 PR，**社区贡献质量高**。
- **企业环境约束开始出现**：#4938 的严格 CSP 问题表明有用户在安全合规场景部署 A2UI。
- **延迟与成本敏感**：#3402 用 token 级 profiling 量化了 Express 提示缺陷的代价（+7~12 秒/轮），这类数据驱动的反馈对 LLM 侧组件（agent SDK）质量要求会越来越高。
- **文档即门面**：#4699（Angular README 照做后页面空白）已修复——新用户首次集成失败极易流失，此类摩擦的快速关闭值得肯定。
- 满意面：Issue 分流自动化（`first-line-handled`/`needs-triage` 标签当日打上）、夜间 CI 主动捕获回归，用户对维护响应的感知应是正面的。

---

## 8. 待处理积压

**维护者建议优先关注：**

| 项 | 开立日期 | 闲置时长 | 说明 |
|---|---|---|---|
| [PR #3874](https://redirect.github.com/a2ui-project/a2ui/pull/3874) `remove_a2ui_thinking` | 2026-11-03 | **~7 周** | 大型功能 PR，含 core/adk/eval 三模块，涉及 #3576 用户可感知的 UX 问题 |
| [Issue #3402](https://redirect.github.com/a2ui-project/a2ui/issues/3402) Express 提示矛盾指令 | 2026-10-22 | **~2 个月** | 有量化延迟数据支撑（7–12 秒/轮），与 #4930 同属 Express 质量簇 |
| [PR #4570](https://redirect.github.com/a2ui-project/a2ui/pull/4570) conformance allowed-skips | 2026-12-03 | ~3 周 | 关闭 web_core 一致性缺口，涉及 #4545/#4576 |
| [PR #4403](https://redirect.github.com/a2ui-project/a2ui/pull/4403) embed MCP Apps 文档 | 2026-11-24 | ~4 周 | embed 基建 PR 已落地，配套文档宜同步发布 |
| [Issue #4401](https://redirect.github.com/a2ui-project/a2ui/issues/4401) Dart 错误字段路径 | 2026-11-24 | ~4 周 | 讨论热度高（4 评论），P2 |
| [Issue #4714](https://redirect.github.com/a2ui-project/a2ui/issues/4714) 纯文本渲染模式 | 2026-12-10 | ~2 周 | 涉及数据信任边界，3 评论 |
| [Issue #4892](https://redirect.github.com/a2ui-project/a2ui/issues/4892) protocolVersion 缺省规则 | 2026-12-18 | 5 天 | **规范级歧义**，v1.1 规划前应先定论 |

**积压风险提示**：28 条待合并 PR 中含多个大型功能（#3874、#4570、Storybook 系列），合并窗口若拉长会加剧 rebase 成本；#4892 的规范歧义建议在 v1.1 提案（#4895）讨论前先行裁定，避免新版本继承不一致行为。

---

*数据来源：GitHub a2ui-project/a2ui 仓库过去 24 小时 Issue/PR/Release 流水。本报告基于快照数据，合并/关闭状态以仓库实际为准。*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目日报 — 2026-12-23

> 数据来源：github.com/thesysdev/openui 过去 24 小时（2026-12-22 ~ 2026-12-23）活动统计

---

## 1. 今日速览

OpenUI 今日呈现**高吞吐、低故障输入**的健康状态：24 小时内 PR 活动达 25 条，其中 16 条已合并/关闭（关闭率 64%），由 Changesets 自动化驱动一次性发布 **10 个包版本**，发布节奏极为紧凑。社区侧仅流入 3 条新 Issue（0 条关闭），且均为功能性/文档类诉求，无崩溃或严重回归报告。工程重心集中在三条主线：**仪表盘刷新能力（#2047 已落地并向全框架扩展）、Intelligent UI 库 QA 修缮（#1953/#2037/#2046）、核心运行时健壮性修复（#2042）**。整体判断：项目处于快速迭代上升期，维护者响应速度快，但一个标记破坏性变更的 PR（#1779）已挂起 22 天，值得关注。

---

## 2. 版本发布（10 个）

今日发布均为 patch/minor 级别，**无破坏性变更**，无需强制迁移。

| 包名 | 版本 | 类型 | 关联变更 |
|---|---|---|---|
| `@openuidev/lang-core` | 1.4.0 | **Minor** | [#2002](https://redirect.github.com/thesysdev/openui/pull/2002) 系统提示词现在完整描述整个库，提升服务端生成质量 |
| `@openuidev/lang-core` | 1.4.1 | Patch | [#2047](https://redirect.github.com/thesysdev/openui/pull/2047) 仪表盘刷新能力入核 |
| `@openuidev/react-lang` | 1.4.0 / 1.4.1 | Patch | 依赖对齐 + #2047 |
| `@openuidev/react-ui` | 0.20.8 | Patch | [#2047](https://redirect.github.com/thesysdev/openui/pull/2047) 打开的仪表盘栏内新增 Refresh 按钮，支持按查询刷新间隔（30/60 秒自动刷新） |
| `@openuidev/react-headless` | 0.20.8 | — | 无变更（随 batch 发布） |
| `@openuidev/react-components` | 0.0.9 | Patch | [#2046](https://redirect.github.com/thesysdev/openui/pull/2046) Intelligent UI 库 Carousel 与 CodeBlock 修复 |
| `@openuidev/intelligent-ui-library` | 0.0.7 | Patch | [#2037](https://redirect.github.com/thesysdev/openui/pull/2037) QA 修缮：`Form("contact", [fields])` 命名等表单行为修正 |
| `@openuidev/vue-lang` | 1.3.1 | Patch | 依赖对齐（跟随 lang-core 变更） |
| `@openuidev/svelte-lang` | 1.3.1 | Patch | 依赖对齐（跟随 lang-core 变更） |

**迁移注意事项：**
- **`cloud: true` 弃用路径已明确**：[#2053](https://redirect.github.com/thesysdev/openui/pull/2053) 合并后，`generateSystemPrompt({ library, instructions })` 不再需要 `cloud: true` 即可附加 `instructions`。建议用户直接移除该参数，行为不变。
- 官网定价页从 `/pricing` 迁移至 `/cloud/pricing`（永久重定向），外部文档/书签引用需留意（[#2049](https://redirect.github.com/thesysdev/openui/pull/2049)）。

---

## 3. 项目进展

今日合并/关闭 16 个 PR，按主题归类：

**① 仪表盘刷新体系（今日最大功能推进）**
- [#2047](https://redirect.github.com/thesysdev/openui/pull/2047)（已合并）：仪表盘新增 RefreshButton 插槽（live 仪表盘默认开启），dashboard-library 对每个 query 请求刷新间隔——**打开的仪表盘无需重开即可获取新数据**。
- [#2051](https://redirect.github.com/thesysdev/openui/pull/2051)（已合并）：修复生成仪表盘的两大顽疾——禁止示例中的 "Trends"/"Detail" 泛化标题被模型模仿；金额格式强制携带货币代码（此前 `"currency"` 恒输出美元）。
- [#2058](https://redirect.github.com/thesysdev/openui/pull/2058)（已合并）：assistant-ui 仪表盘示例同步迁移至刷新版本，并修复样式表加载不全导致按钮无样式的问题。

**② Intelligent UI 库成熟化**
- [#1953](https://redirect.github.com/thesysdev/openui/pull/1953)（已合并）：QA 修缮批次，横跨 `lang-core`、`react-lang`、`react-components`、`channels`。
- [#2046](https://redirect.github.com/thesysdev/openui/pull/2046)（随 react-components@0.0.9 发布）：Carousel 与 CodeBlock 修复。

**③ 核心运行时健壮性**
- [#2042](https://redirect.github.com/thesysdev/openui/pull/2042)（已合并）：**解析器容错**——模型输出漏写右括号时（如 `Card(` 缺 `)`），后续语句不再被吞掉，剩余回答可正常渲染。这是对 LLM 输出不完美场景的实用性防御。

**④ 生态与工程化**
- [#2053](https://redirect.github.com/thesysdev/openui/pull/2053)：`instructions` 脱离 `cloud: true` 生效（弃用清理）。
- [#2052](https://redirect.github.com/thesysdev/openui/pull/2052)：修复 LangGraph starter 在 pnpm 下 `ws` 缺失导致 `next build` 失败（langsmith 将其声明为 optional peer dependency）。
- 自动化流水线：[#2054](https://redirect.github.com/thesysdev/openui/pull/2054)、[#2050](https://redirect.github.com/thesysdev/openui/pull/2050)（Changesets 版本发布）、[#2055](https://redirect.github.com/thesysdev/openui/pull/2055)、[#1988](https://redirect.github.com/thesysdev/openui/pull/1988)（模板/示例依赖同步）、[#2063](https://redirect.github.com/thesysdev/openui/pull/2063)（进行中）。

**整体推进评估**：刷新能力已从 React 单端落地为 lang-core 核心能力，且 #2056/#2057 正在向 Vue/Svelte/Angular/Swift/Kotlin 全框架铺开——**一日之内完成"功能落地 → 多端对齐启动"的完整闭环**，迭代速度显著高于同类项目。

---

## 4. 社区热点

今日 3 条新 Issue 均创建于 12-22，PR 评论数据不可用，热点以 Issue 维度呈现：

| 条目 | 类型 | 评论 | 热度信号 |
|---|---|---|---|
| [#2059](https://redirect.github.com/thesysdev/openui/issues/2059) | bug | 1 | 今日唯一有互动的 Issue |
| [#2060](https://redirect.github.com/thesysdev/openui/issues/2060) | enhancement | 0 | 隐私诉求，潜在企业级关注点 |
| [#2061](https://redirect.github.com/thesysdev/openui/issues/2061) | documentation | 0 | 自托管用户增长信号 |

**诉求分析：**
- **#2059 与 #2060 均出自用户 djanito，聚焦 `ListedSources`/引用渲染链路**——前者是流式切换（`isStreaming` true→false）时重复/空 URL 产生重复 React key；后者是 favicon 请求将源主机名泄露给第三方。两条 Issue 组合指向一个清晰场景：**在生产级、隐私敏感应用中展示私有来源引用**，是 react-ui 引用体系需要系统性加固的信号。
- **#2061** 反映自托管用户希望官方提供**跨多家模型实验室（非单一 OpenAI 兼容宿主）的 cookbook 文档**，说明 self-hosted starter（关联 [#1922](https://redirect.github.com/thesysdev/openui/issues/1922) Nebius Token Factory 教程）已吸引到多模型评测人群。

---

## 5. Bug 与稳定性

按严重程度排列：

| 严重度 | 问题 | 状态 | 修复 PR |
|---|---|---|---|
| 🟡 中 | [#2059](https://redirect.github.com/thesysdev/openui/issues/2059) `ListedSources` 对重复/空 URL 渲染重复 React key（React 19 dev 模式，`react-ui@0.20.7` + `react-lang@1.4.0`） | OPEN，已有 1 条评论 | **暂无** |
| 🟡 中 | [#2060](https://redirect.github.com/thesysdev/openui/issues/2060) 外部 favicon 请求将私有源主机名发送至第三方（隐私风险） | OPEN | **暂无** |
| 🟢 低 | 已修复：[#2042](https://redirect.github.com/thesysdev/openui/pull/2042) 未闭合括号吞掉后续语句 | ✅ 已合并 | 本身即修复 |
| 🟢 低 | 已修复：[#2046](https://redirect.github.com/thesysdev/openui/pull/2046) Carousel/CodeBlock；[#2037](https://redirect.github.com/thesysdev/openui/pull/2037) QA 批次 | ✅ 已发布 | 已随版本发布 |

**积压中的修复 PR（已提交待合并，覆盖多项已知缺陷）：**
- [#2038](https://redirect.github.com/thesysdev/openui/pull/2038)：表单串数据（发送 A 表单携带 B 表单卡号）+ 未触碰字段不发送
- [#2039](https://redirect.github.com/thesysdev/openui/pull/2039)：Select/RadioGroup 返回文本数字（如 "360"）无法参与计算
- [#2040](https://redirect.github.com/thesysdev/openui/pull/2040)：字段无法绑定 `$variable` 单项（待办勾选不生效）
- [#2041](https://redirect.github.com/thesysdev/openui/pull/2041)：必填字段接受纯空格（跨 TS/Swift/Kotlin）

**结论：无崩溃、无回归报告；今日两个新 bug 均集中在 react-ui 引用渲染，尚无对应 fix PR，为当前唯一稳定性敞口。**

---

## 6. 功能请求与路线图信号

| 请求 | 纳入可能性 | 依据 |
|---|---|---|
| [#2060](https://redirect.github.com/thesysdev/openui/issues/2060) 禁用外部 favicon / 自定义 resolver | **较高** | 与 #2059 同属 sources 链路，react-ui 处于活跃修复期（0.20.8 刚发布）；方案已在 Issue 中有初步设计（resolver 注入） |
| [#2061](https://redirect.github.com/thesysdev/openui/issues/2061) 自托管多模型 cookbook | 中 | 文档类成本低；模板自动化（#2063）与 starter 修复（#2052）均指向自托管体验是当前投入方向 |
| 全框架 `refresh()` 对齐 | **确定** | [#2056](https://redirect.github.com/thesysdev/openui/pull/2056)（vue/svelte/angular + lang-core）与 [#2057](https://redirect.github.com/thesysdev/openui/pull/2057)（swift/kotlin）均已开 PR，预计随下一批 changesets 发布 |
| Intelligent UI 表单/绑定修缮 | **确定** | #2038–#2041 四连 PR 待合并，`intelligent-ui-library@0.0.x` 高频小版本节奏可见 |
| **潜在的破坏性变更窗口** | 观察项 | [#1779](https://redirect.github.com/thesysdev/openui/pull/1779)（`fix(react-ui)!`）标记 `!`，若合入 `OverviewCardItem`/`ImageText` 必填参数前置将成为下一个 minor/major 的破坏性变更点 |

---

## 7. 用户反馈摘要

- **痛点：隐私与生产就绪性**（djanito，#2059/#2060）：使用 `openuiChatLibrary` 构建带引用来源的对话应用时，开发模式遭遇 React key 警告，且引用渲染隐式向第三方请求 favicon——对"展示私有来源"的企业场景构成合规障碍。这是今日最真实的用户负反馈。
- **痛点：多模型自托管复杂度**（robpalumbowow，#2061）：现有 cookbook 仅覆盖单一 OpenAI 兼容宿主，跨厂商评测用户缺乏上手路径——侧面印证自托管用户群在扩张。
- **正面信号（间接）**：从 QA 修复的粒度（#1953、#2037 的表单命名、货币代码、标题规范）可见团队在**高频自测并快速修复生成 UI 的实际瑕疵**，社区 Issue 流入量低（3 条/日）与 fix PR 高产出形成正向健康循环。
- **使用场景画像**：今日反馈集中于"LLM 生成 UI 的生产化边界"——流式渲染、隐私、表单数据正确性，说明用户已从尝鲜进入落地阶段。

---

## 8. 待处理积压

- **⚠️ [#1779](https://redirect.github.com/thesysdev/openui/pull/1779)**（创建于 12-01，已挂起 **22 天**，今日有更新）：`fix(react-ui)!` 必填参数前置——涉及 API 破坏性变更，需维护者明确合入时机与版本策略，是当前最显眼的积压项。
- [#2040](https://redirect.github.com/thesysdev/openui/pull/2040)、[#2039](https://redirect.github.com/thesysdev/openui/pull/2039)、[#2041](https://redirect.github.com/thesysdev/openui/pull/2041)、[#2038](https://redirect.github.com/thesysdev/openui/pull/2038)：四个修复 PR 已等待 2 天，建议尽快评审合入，与下批 changesets 同发。
- [#2056](https://redirect.github.com/thesysdev/openui/pull/2056)、[#2057](https://redirect.github.com/thesysdev/openui/pull/2057)：全框架 refresh 对齐 PR，阻塞多端用户获得与 React 端一致的能力。
- 新 Issue [#2059](https://redirect.github.com/thesysdev/openui/issues/2059)、[#2060](https://redirect.github.com/thesysdev/openui/issues/2060)、[#2061](https://redirect.github.com/thesysdev/openui/issues/2061) 均于昨日创建，**尚无维护者回应**（#2059 已有 1 条社区评论），建议 48 小时内 triage。
- 注：今日另有 1 条待合并 PR 及 5 条 PR 详情未在本期数据中展示，完整列表见 [PR 列表](https://github.com/thesysdev/openui/pulls)。

---

**健康度总评**：✅ 活跃度高（25 PR/日、10 版本/日）｜✅ Bug 输入低且修复管道充裕｜✅ 多框架同步推进｜⚠️ 关注 #1779 破坏性变更决策与 sources 链路两个新 bug 的响应时效。

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render 项目动态日报

**仓库**: [vercel-labs/json-render](https://github.com/vercel-labs/json-render)
**报告日期**: 2026-12-23 | **统计窗口**: 过去 24 小时

---

## 1. 今日速览

今日项目 **Issue 侧零活动**（新开 0、活跃 0、关闭 0），**无新版本发布**；但 **PR 侧活跃度较高**：过去 24 小时有 12 条 PR 更新，全部处于待合并状态（合并/关闭 0），呈现典型的"高产出、暂缓合入"批量化开发特征。更新主体为贡献者 lahfir（11 条），其提交的 8 条互相依赖的 PR（#655→#663）构成一条覆盖 core → YAML 编译 → React 渲染 → chat 流式场景的完整性能优化主线；另有外部贡献者 Railly 提交 1 条 chat 状态修复（[#654](https://redirect.github.com/vercel-labs/json-render/pull/654)）。综合评估：项目处于**版本发布前的集中攻坚阶段**，健康度良好，但需关注 PR 积压消化速度与贡献集中度风险。

---

## 2. 版本发布

本报告期内无新版本发布。

> 备注：从 PR 链的主题分布看，下一版本大概率以"流式渲染性能 + MCP/Agent 集成"为主线，详见第 6 节。

---

## 3. 项目进展

今日**无 PR 合并或关闭**，但待合并管道中的 12 条 PR 展示了明确的推进方向：

**核心进展：流式渲染性能全链路重构（8 条 PR，按依赖顺序）**

| 顺序 | PR | 内容 |
|---|---|---|
| 1 | [#655](https://redirect.github.com/vercel-labs/json-render/pull/655) | `diffToPatches` 改为按值比较数组，流式 YAML 对象列表不再每行重复发送 |
| 2 | [#656](https://redirect.github.com/vercel-labs/json-render/pull/656) | YAML 编译器只解析当前开放的元素，长 spec 不再随元素数线性变慢 |
| 3 | [#658](https://redirect.github.com/vercel-labs/json-render/pull/658) | `store-utils` 支持按状态路径订阅，只通知读取了变更路径的元素 |
| 4 | [#659](https://redirect.github.com/vercel-labs/json-render/pull/659) | 状态 patch 为受影响容器生成新引用，修复流式追加行不显示 |
| 5 | [#660](https://redirect.github.com/vercel-labs/json-render/pull/660) | React 渲染器只重渲染读取变更状态的元素（基准：1,967 个 shadcn 元素 × 1,000 次状态更新） |
| 6 | [#661](https://redirect.github.com/vercel-labs/json-render/pull/661) | 每个网络 chunk 只发布一次 spec，而非每行更新一次 React |
| 7 | [#662](https://redirect.github.com/vercel-labs/json-render/pull/662) | 流式更新只比较被替换的元素，而非全量 spec |
| 8 | [#663](https://redirect.github.com/vercel-labs/json-render/pull/663) | 聊天消息 spec 增量续写，不再从首个 patch 重建（基准：AI SDK 20 条真实回复） |

**其他功能/修复**：[#637](https://redirect.github.com/vercel-labs/json-render/pull/637)（MCP `structuredContent` 结构化输出）、[#640](https://redirect.github.com/vercel-labs/json-render/pull/640)（chat `Link` 组件 + 嵌套 Card 图片渲染）、[#654](https://redirect.github.com/vercel-labs/json-render/pull/654)（chat 状态保留）、[#665](https://redirect.github.com/vercel-labs/json-render/pull/665)（垂直 Stack 默认拉伸）。

**量化判断**：这是一次架构级性能重构，一旦整链合入，流式聊天、AI SDK、MCP 场景的渲染开销有望显著下降——但截至今日**全部尚未落地**，实际进展取决于后续合并节奏。

---

## 4. 社区热点

> 数据限制：本期所有 PR 评论数缺失、👍 均为 0，Issue 为 0 条，无法按评论/反应热度排序，以下按更新时间与内容重要性呈现。

- **今日唯一更新于 12-23 的 PR**：[#654](https://redirect.github.com/vercel-labs/json-render/pull/654) `fix(chat): preserve spec state through catalog.validate`（作者 Railly，12-19 创建，今日仍在迭代）。核心矛盾：`catalog.validate()` 返回 `success: true` 的同时剥离 schema 未声明的字段（如 `state`），导致 `@json-render/chat` 中 `$state`/`$item`/`$index`/`$template` 无法解析，校验后的 spec 丢失交互状态。**背后诉求**：校验环节不应破坏运行时状态语义——反映社区对"校验安全性"与"spec 保真"并存的期待。
- **次热点**：[#637](https://redirect.github.com/vercel-labs/json-render/pull/637) `render-ui` 工具返回 `structuredContent` + 简洁文本摘要，并修复 `useJsonRenderApp` 在检查 `isError` 前就解析文本 spec 的问题——面向 AI Agent 直接消费渲染结果的场景。

---

## 5. Bug 与稳定性

本期 Bug 均以 fix PR 形式提出（即自带修复方案），按严重程度排列：

| 严重度 | 问题 | 现象 | Fix PR |
|---|---|---|---|
| **高**（渲染正确性） | 流式状态行丢失 | 列表渲染后追加到状态数组的行不显示；React Native / Solid 上有时流结束后仍缺失 | [#659](https://redirect.github.com/vercel-labs/json-render/pull/659)（依赖 #658） |
| **高**（功能失效） | 校验剥离 state 字段 | 经 `catalog.validate` 的 chat spec 丢失 `state`，卡片/弹窗交互失效 | [#654](https://redirect.github.com/vercel-labs/json-render/pull/654) |
| **中**（布局回归） | 垂直 Stack 收缩子元素 | 短卡片 Grid 塌成细列；inputs、tables、tabs 不满页 | [#665](https://redirect.github.com/vercel-labs/json-render/pull/665) |
| **中低**（冗余传输） | 未变更数组反复发送 | 流式 YAML 对象列表每行触发全量重发，浪费带宽与 CPU | [#655](https://redirect.github.com/vercel-labs/json-render/pull/655) |
| **低**（性能） | 每行一次 React 更新 | 一个网络 chunk 含多行时更新次数过多 | [#661](https://redirect.github.com/vercel-labs/json-render/pull/661) |

稳定性提示：#659 涉及 React Native 与 Solid 渲染器，合并后建议跨渲染器回归验证。

---

## 6. 功能请求与路线图信号

本期无 Issue 形式的功能请求，路线图信号来自 PR 侧：

- **MCP / Agent 生态深化**：[#637](https://redirect.github.com/vercel-labs/json-render/pull/637) 输出 `structuredContent`，对齐 MCP 规范的结构化返回——Agent 工具链是明确的持续投资方向。
- **Chat 渲染保真度**：[#640](https://redirect.github.com/vercel-labs/json-render/pull/640) 补齐 Chat SDK `Link` 元素与嵌套 `Card` 的 `imageUrl`——向 Chat SDK 元素全覆盖靠拢。
- **渲染器架构演进**：[#658](https://redirect.github.com/vercel-labs/json-render/pull/658) 的按路径订阅是 store 层架构能力，为多渲染器（React / React Native / Solid）复用铺路，#660/#662/#663 均建立其上。
- **下版本判断**：8 连性能 PR + MCP 结构化输出 + chat 能力补齐，强烈暗示下一个版本主题为**"流式性能 + Agent 集成"**；该链由同一作者按依赖递进提交且自带基准数据，全部具备纳入下一版本的条件，合并顺序即依赖顺序。

---

## 7. 用户反馈摘要

> 数据限制：本期 0 条 Issue、PR 评论数据缺失，无法直接提炼用户评论；以下为间接信号。

- **真实使用路径佐证**：外部贡献者 Railly 在"chat + catalog.validate"组合上踩坑，说明该组合是被实际生产使用的路径（[#654](https://redirect.github.com/vercel-labs/json-render/pull/654)）。
- **使用场景画像**（来自 PR 基准数据）：流式 YAML spec、AI SDK 聊天回复流（20 条真实捕获回复）、1,967 个 shadcn 元素的大页面、1,000 次连续状态更新、React Native 与 Solid 渲染器——表明用户在**重流式、重交互的生产级场景**中依赖该库，且对首帧与流式性能高度敏感。
- 满意度信号缺失（无评论/👍 数据），建议后续补充 Issue 评论抓取以评估社区口碑。

---

## 8. 待处理积压

- **全部 12 条 PR 均未合并**，最早的 [#637](https://redirect.github.com/vercel-labs/json-render/pull/637) 与 [#640](https://redirect.github.com/vercel-labs/json-render/pull/640) 已开放 **5 天**（2026-12-18 创建），建议优先评审。
- **合并顺序建议**（存在显式依赖链）：
  - `#655 → #656`（diff / 解析层）
  - `#658 → #659 → #660 → #661 → #662 → #663`（订阅 / 渲染层，6 连依赖）
  - ⚠️ [#661](https://redirect.github.com/vercel-labs/json-render/pull/661) 与既有 PR #564 触及相同 hooks，合并前需确认冲突。
- **外部贡献需及时响应**：[#654](https://redirect.github.com/vercel-labs/json-render/pull/654) 由社区贡献者提交且今日仍在更新，建议尽快给出评审反馈，避免贡献流失。
- **集中度风险**：12 条 PR 中 11 条来自单一作者（lahfir），长依赖链若评审延迟将整体阻塞版本发布——维护者当前最大的行动项是**按依赖顺序批量评审这批性能 PR**。

---

*数据来源：GitHub API（Issues / PRs / Releases），统计窗口为 2026-12-22 至 2026-12-23。本期无 Issue 与 Release 数据，社区互动类指标（评论、点赞）缺失，相关结论以间接信号标注。*

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目动态日报

**日期：** 2026-12-23 ｜ **仓库：** [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) ｜ **统计窗口：** 过去 24 小时

---

## 1. 今日速览

过去 24 小时项目维持高活跃度：PR 更新 33 条（待合并 24、已合并/关闭 9），Issue 更新 4 条（全部保持 OPEN，0 关闭），**无新版本发布**。工作集中在三条主线：运行时稳定性修复（Intelligence runner 消息体积、线程可用性、事件丢弃）、依赖安全升级（litellm 安全通告修复已落地 [#8909](https://redirect.github.com/CopilotKit/CopilotKit/pull/8909)），以及一个横跨 7 个 PR 的文档重构栈。社区侧亮点显著：贡献者 sinaAvZ 单日连发 5 个修复 PR，集中清理 [#7642](https://redirect.github.com/CopilotKit/CopilotKit/issues/7642)、[#7618](https://redirect.github.com/CopilotKit/CopilotKit/issues/7618)、[#7638](https://redirect.github.com/CopilotKit/CopilotKit/issues/7638) 等历史遗留 Issue；两条 12-22 新开的 Issue 均在当日获得首条回应，分诊速度良好。整体判断：**修复产出密集但尚未转化为版本发布，24 个待合并 PR 构成明显审查积压，疑似在为下一次补丁版本蓄力。**

> 本期无新版本发布，故"版本发布"部分省略。

---

## 2. 项目进展（已合并/关闭 PR）

本期 9 条已合并/关闭 PR 中，展示数据可见 5 条：

| PR | 内容 | 影响 |
|---|---|---|
| [#8909](https://redirect.github.com/CopilotKit/CopilotKit/pull/8909) | litellm 依赖固定到含 [GHSA-6g5v-v6mm-qqfv](https://github.com/BerriAI/litellm/security/advisories/GHSA-6g5v-v6mm-qqfv) 修复的版本（1.108.33 / 1.112.9 / 1.113.7 / 1.114.1） | starters/examples 安全债清偿，接续 #8876 的收尾工作 |
| [#8895](https://redirect.github.com/CopilotKit/CopilotKit/pull/8895) | Railway 实例查询突破 50 条分页上限 | **解除 main 分支 staging 部署阻塞**（项目环境数已达 58 个） |
| [#8907](https://redirect.github.com/CopilotKit/CopilotKit/pull/8907) | 恢复 fork PR 定时安全通知 | 适配 GitHub 自 2026-12-02 起[默认禁用 `pull_request_target`](https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/) 的平台策略变化 |
| [#8893](https://redirect.github.com/CopilotKit/CopilotKit/pull/8893) | Showcase 帮助聊天接入 aimock key | 跟随已合并的 #8891，统一 per-caller 限流与访问日志，替代直连 OpenAI |
| [#8908](https://redirect.github.com/CopilotKit/CopilotKit/pull/8908) | aimock 信任代理跳数 1→2 | 修正 Railway 场景下访问日志无法识别真实调用方的问题 |

其余 4 条已合并/关闭 PR 未包含在本次展示数据中。

**进展评价：** 今日合并属于"清障式"推进——CI、Showcase 运维与 staging 部署链路均被打通，但核心运行时修复（[#8896](https://redirect.github.com/CopilotKit/CopilotKit/pull/8896)、[#8905](https://redirect.github.com/CopilotKit/CopilotKit/pull/8905)、[#8906](https://redirect.github.com/CopilotKit/CopilotKit/pull/8906)）仍停留在待合并队列，用户可见的版本产出为零。

---

## 3. 社区热点

1. **[#7967] Support Zod 4 in packages that still require Zod 3**（6 评论 / 2 👍，**本期最热**）
   - 开启于 2026-10-24，持续活跃近两个月。诉求核心：Zod 安全通告（GHSA-mrhx-c7xc-…）背景下，多个包仍依赖 Zod 3，用户被锁死在含漏洞的依赖树上；#7816 仅解决声明兼容，未提供依赖锁定层面的升级路径。
   - 信号：**依赖现代化 + 安全合规是社区当前最强诉求**，且已悬置两个月，最需要官方表态。
2. **[#8697] Bug: migrate fails when launched through npm exec --package**（3 评论）
   - 12-07 开启、持续有讨论。用户在干净检出 + 1.91.0 固定版本环境下通过 `npm exec --package` 启动 migrate 失败，属 CLI 工具链兼容性问题，**暂无可见修复 PR**。
3. 两条 12-22 新开请求（各 1 评论，当日即有回应）：
   - [#8899](https://redirect.github.com/CopilotKit/CopilotKit/issues/8899)：A2UI interrupt 暂停工具并恢复执行；
   - [#8898](https://redirect.github.com/CopilotKit/CopilotKit/issues/8898)：InMemoryAgentRunner 支持删除单个 thread。

---

## 4. Bug 与稳定性（按严重程度排列）

| 严重度 | 问题 | 修复状态 |
|---|---|---|
| 🔴 高 | [#8906](https://redirect.github.com/CopilotKit/CopilotKit/pull/8906) Intelligence runner 单批事件（最多 32 条）无体积限制，超 WebSocket 10MB 上限时服务器静默断连，runner 重连后**重发同一批次形成死循环** | 有 fix PR（限制批次大小），待合并 |
| 🔴 高 | [#8896](https://redirect.github.com/CopilotKit/CopilotKit/pull/8896) 一次工具调用无结果后，**该线程所有后续消息全部失败**（`BuiltInAgent.run` → `convertMessagesToVercelAISDKMessage` 转换中断），线程不可用 | 社区 fix PR 待合并 |
| 🟠 中 | [#8697](https://redirect.github.com/CopilotKit/CopilotKit/issues/8697) migrate 在 `npm exec --package` 场景失败 | **无可见 fix PR** |
| 🟠 中 | [#8905](https://redirect.github.com/CopilotKit/CopilotKit/pull/8905) 已停止的 run 事件在固定 60 秒后被强制丢弃，即使服务器仍在缓慢接收 | fix PR 待合并 |
| 🟠 中 | [#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811) LangGraph 流提前关闭导致 `RUN_FINISHED` 早于最终状态（`@ag-ui/langgraph` 0.0.46 → 0.0.49） | fix PR 待合并，已悬置 8 天 |
| 🟡 低 | sinaAvZ 批量小修复（5 连发，多为边界条件问题） | 均有 fix PR |
| 🟡 低 | [#8911](https://redirect.github.com/CopilotKit/CopilotKit/pull/8911) `MemoryStore` 用 truthiness 判断 TTL，`ttlMs: 0` 被静默当作"永不过期" | 修 [#7638](https://redirect.github.com/CopilotKit/CopilotKit/issues/7638) |
| 🟡 低 | [#8912](https://redirect.github.com/CopilotKit/CopilotKit/pull/8912) 非正数/非有限的 lock 时长仅受上界约束即被放行 | 修 [#7618](https://redirect.github.com/CopilotKit/CopilotKit/issues/7618) |
| 🟡 低 | [#8913](https://redirect.github.com/CopilotKit/CopilotKit/pull/8913) list-threads 的 `limit` 参数零校验，`abc`/`-1`/`1.5` 直接透传为 NaN | fix PR |
| 🟡 低 | [#8910](https://redirect.github.com/CopilotKit/CopilotKit/pull/8910) `*/*` 通配仅在 accept 为纯字符串时生效，逗号分隔列表内失效 | fix PR |
| 🟡 低 | [#8914](https://redirect.github.com/CopilotKit/CopilotKit/pull/8914) 抽屉移动断点 768px 与全局 767px 差 1px，768px 视口触发错误的模态行为 | 修 [#7642](https://redirect.github.com/CopilotKit/CopilotKit/issues/7642) |

---

## 5. 功能请求与路线图信号

1. **A2UI × HITL 闭环**（[#8899](https://redirect.github.com/CopilotKit/CopilotKit/issues/8899)）：请求让工具中断时渲染 A2UI 卡片、等待用户输入后恢复同一工具。与进行中的 [#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354)（Python A2UI 后端 `inject_a2ui_tool` 注入文档）同属 A2UI 生态建设，官方已有投入迹象，**被纳入近期议程的概率较高**，且这是 human-in-the-loop 场景的关键缺口。
2. **v2 Runtime 线程管理**（[#8898](https://redirect.github.com/CopilotKit/CopilotKit/issues/8898)）：自管 thread 数据库、不启用 Intelligence 的用户请求按 thread 粒度清理（当前只能整体清空）。属 API 完善型需求，**暂无对应 PR**，等待官方排期信号。
3. **Zod 4 迁移路径**（[#7967](https://redirect.github.com/CopilotKit/CopilotKit/issues/7967)）：litellm 通告一日内落地修复（#8909）展示了团队对依赖安全的响应速度；Zod 4 涉及多包联动，复杂度更高，但社区压力持续累积，宜尽快给出时间表或过渡方案。
4. **路线图收缩信号**：[#8894](https://redirect.github.com/CopilotKit/CopilotKit/pull/8894) 移除 Intelligence test runner（对应已降优先级的 [#7709](https://redirect.github.com/CopilotKit/CopilotKit/issues/7709)），显示团队在主动裁剪低价值 staging 服务，聚焦核心产品线。

---

## 6. 用户反馈摘要

- **升级被锁死（核心痛点）**：Zod 3 依赖与安全通告叠加，用户无法完成合规升级（#7967），两个月未获官方路径，情绪偏焦虑。
- **CLI 兼容性**：`npm exec --package` 这类非典型启动方式失败（#8697），反映真实部署环境的多样性超出默认测试路径。
- **非默认技术栈组合**：Mastra + AG-UI + A2UI 组合用户（#8899）、v2 runtime + 自建线程存储用户（#8898）均提出具体场景缺口——用户已深入**生产级、定制化使用**，而非停留在 demo 层面。
- **文档可用性**：Python quickstart 缺 `azure-identity` 依赖声明、鉴权示例不完整（[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)、#8354）；站内搜索排序严重失准（搜 "mastra" 时 Intelligence 页面排在 Mastra 文档之上，[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)），均影响新用户上手体验。
- **正面信号**：多位用户直接提交修复 PR（abhiramshaji-cyber 的 #8896、sinaAvZ 的 5 连发），社区参与从"报障"升级为"修障"，是项目健康度的积极指标。

---

## 7. 待处理积压

| 项目 | 开启时间 | 积压时长 | 关注点 |
|---|---|---|---|
| [#7967](https://redirect.github.com/CopilotKit/CopilotKit/issues/7967) Zod 4 支持 | 2026-10-24 | **约 2 个月** | 6 评论 / 2 👍，关联安全通告，最需官方回应 |
| [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) Python quickstart 补全 | 2026-11-10 | 约 6 周 | 含安全相关的授权配置修正，不宜久拖 |
| [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) / [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) / [#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354) 文档栈 | 2026-11 中旬 | 超一个月 | 7-PR 文档栈审查周期过长；[#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) 仅为预览用途（do-not-merge） |
| [#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811) @​ag-ui/langgraph 升级 | 2026-12-15 | 8 天 | 影响 LangGraph 流恢复正确性，建议优先 |
| #7618 / #7638 / #7642 等历史 Issue | 更早 | 长期 | 已有 sinaAvZ 的修复 PR（#8911–#8914），待合并确认闭环 |

**维护者提示：** 当前 24 个待合并 PR 中包含多个安全与稳定性修复（#8896、#8905、#8906、#8811），建议分批消化并考虑排期一次补丁版本发布，避免修复长期停留在 main 之前的队列中；#7967 已悬置两个月且关联安全通告，应优先给出官方路线图表态。

---

*数据说明：本报告基于过去 24 小时 GitHub 更新数据生成；PR 评论数字段缺失，活跃度排序以 Issue 评论数及更新时间为准；"已合并/关闭"含合并与非合并关闭两种情况，具体性质以仓库页面为准。*

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*