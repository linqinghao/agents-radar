# 生成式 UI 生态日报 2026-12-24

> Issues: 17 | PRs: 74 | 覆盖项目: 4 个 | 生成时间: 2026-12-24 05:24 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告
**数据窗口：2026-12-24（过去 24 小时）｜ 覆盖：a2ui、OpenUI、json-render、CopilotKit**

---

## 1. 生态全景

生成式 UI 正从“能渲染”的演示阶段进入生产落地阶段：本日三个活跃项目的社区反馈几乎全部来自真实产品场景（a2ui 的 Swift 发布构建崩溃、CopilotKit 的自托管 v2 runtime、OpenUI 的企业仪表盘性能诉求），核心议题已切换为响应式正确性、错误路径、线程生命周期与性能。生态呈**分层组合而非零和竞争**——用户实际技术栈为“CopilotKit（编排层）+ Mastra/AG-UI（agent 协议）+ A2UI（UI 格式层）”（CopilotKit #8899），A2UI 正在成为跨栈互操作的 UI 描述格式。MCP 是三个活跃项目的共同集成基座（a2ui @​a2ui/embed alpha、CopilotKit MCP Apps host 重构、OpenUI MCP+3D cookbook），且"MCP Apps"术语在三方同步出现。格式层竞争已启动：OpenUI 用户点名要求公开基准横向对比 OpenUI Lang、A2UI 与 json-render（#2066）。成熟度明显分化：OpenUI 发版工程最成熟，a2ui 社区热度与增长最快，CopilotKit 处于 v2 稳定性打磨期，json-render 本窗口完全静默。

---

## 2. 各项目活跃度对比

| 项目 | Issues（新开/活跃 → 关闭） | PRs（待合并 → 合并/关闭） | Release | PR 关闭率 |
|---|---|---|---|---|
| **a2ui** | 8 → 1 | 34 → 9 | 无 GitHub Release；npm 侧 @​a2ui/angular 0.20.0 + Zod 3 修复补丁落地，@​a2ui/embed 0.0.1-alpha.1 在途 | 21% |
| **OpenUI** | 4 → 0 | 6 → 4 | **5 个 npm patch**（lang-core/react 1.4.2 + vue/svelte/angular 1.3.2），合并当日自动发版 | 40% |
| **CopilotKit** | 4 → 0 | 19 → 2 | **0 个**（多个修复已就绪待发） | 10% |
| **json-render** | 0 → 0 | 0 → 0 | 0 | — |

**要点**：a2ui 以 52 项活动（9+43）居首，约为 CopilotKit 的 2 倍、OpenUI 的 3.7 倍，但其 34 个待合并 PR 积压也是全场最高；OpenUI 以最小活动量实现最高流转效率（40% 关闭率 + 当日 5 包发版）；CopilotKit 流转率最低（10%）且零发版，修复成果滞留在管道中。

---

## 3. 共同关注的功能方向

**① 多框架/多语言端口一致性**（a2ui、OpenUI、CopilotKit）
- OpenUI：`refresh()` 下沉 lang-core 并当日同步四大框架端口发版（#2056）；Vue 用户要求组件库与 React 版“同名、同 props、同默认值、同 prompt”（#2064 → #2065 已提交 52 组件实现）
- a2ui：TS/Python/Swift/Dart 多实现并行；同型响应性 bug 在 TS/Python 双实现出现（#4950/#4944），一致性 harness（#4570）优先级上调
- CopilotKit：#8821 将 MCP Apps host 收敛为 React/Vue/Angular 共享集成

**② MCP 生态集成**（三方同步布局）
- a2ui：@​a2ui/embed 首个 alpha（#4965）+ MCP Apps 集成指南（#4403）；CopilotKit：MCP Apps host 移入 core（#8821，破坏性）；OpenUI：MCP 驱动 3D 资产生成 cookbook（#2072）

**③ 运行时正确性与错误路径**（当日常见 bug 类别）
- a2ui：深路径写入不触发 props 更新（#4950）、formatString 静态化（#4944）、wire verifier 错误上报对齐（#4909）
- CopilotKit：工具空返回致 run 以 ZodError 终止（#8918）、报错后行为与文档相反（#8921）、线程永久损坏（#8896）——当日约 1/3 的 PR 活动投入此类修复
- OpenUI：`@Each` 循环内 derived statements 重复求值（#2074，性能，波及当日发布的全端口 1.4.2）

**④ 文档可信度与上手体验**
- a2ui：README 示例不可编译由新贡献者修复（#4976）、Storybook 三部曲建统一调试工作台（#4952–#4954）；CopilotKit：实现与官方文档/示例注释相反（#8921）；OpenUI：用户以官方可运行示例为范式请求 cookbook（#2071）

**⑤ 安全与供应链加固**（a2ui、OpenUI）
- a2ui 当日锁定 es-toolkit ^1.53.1 修复 CVE-2026-144776（#4969）并落地防复发机制（#4966）；OpenUI OAuth 回环回调加固（#2073：绑定 127.0.0.1、state 校验、HTML 转义）

**⑥ HITL 中断/恢复闭环**（CopilotKit、a2ui）
- CopilotKit #8899 要求在工具中断处渲染 A2UI 界面、收集输入后恢复同一工具；a2ui #4512 的“语义承载组件”提案指向降级安全场景下的输入表达与组合能力

---

## 4. 差异化定位分析

| 维度 | a2ui | OpenUI | CopilotKit |
|---|---|---|---|
| **生态层级** | 格式规范层 | 框架运行时层 | 应用编排层 |
| **核心资产** | 跨语言规范 + TS/Python/Dart/Swift 官方实现 + 社区渲染器 | lang-core 共享 runtime + 四框架端口 + intelligent-ui 组件库 | v2 runtime（runner/Platform/Intelligence）+ AG-UI/LangGraph/Mastra 集成面 |
| **技术路线** | 规范演进驱动：wire verifier、envelope 语义、多实现一致性 | 框架对等驱动：API 收敛 + Changesets 发版自动化 | 集成驱动：跨协议编排、云网关/自托管双路径 |
| **目标用户** | 渲染器实现者、需格式中立与降级安全的嵌入式产品团队 | 各框架前端开发者与组件库消费者 | 构建 AI 应用的全栈团队（含稳定的自托管群体） |
| **当前阶段** | 规范收敛期（v1.0.x/v1.1 迭代信号明确） | API 收敛 + 工程成熟期 | v2 稳定性打磨 + 文档重构期 |

**结构性判断**：三个活跃项目呈“格式—框架—编排”三层互补结构。a2ui 处于格式层（被 CopilotKit 文档化集成 #8354、被 OpenUI 基准列为对比对象），CopilotKit 用户的实际组合（#8899）证明分层正在真实发生——互操作性而非功能重叠是当前的主线。json-render 本窗口零活动，但仍作为格式层竞品被公开基准点名，其静默与 a2ui 的多语言扩张形成对照，格式层竞争可能走向收敛。

---

## 5. 社区热度与成熟度

**热度排序（24h 活动量）**：a2ui 52 项 > CopilotKit 25 项 > OpenUI 14 项 >> json-render 0。

三个活跃项目呈现三种不同的**瓶颈签名**：

- **a2ui：热度最高、扩张最快，瓶颈在 review 吞吐**。4 位新贡献者提交带复现代码的 bug，深度用户反哺规范（#4512 来自两个真实产品落地的团队），关键 bug 48 小时关闭并同步防复发。但 34 个待合并 PR、社区渲染器 PR 66 天未审（#3313）。
- **CopilotKit：贡献响应链最健康，瓶颈在合入与发版**。两条高优 bug 当天即获外部修复 PR（#8922/#8919），单日 6 位外部贡献者；但 19 个开放 PR、文档栈底层 44 天未合、连续零发版——“社区快、发版慢”。
- **OpenUI：工程效率最高，瓶颈在 Issue triage**。合并当日自动发 5 包、PR 关闭率 40%；但 4 条新 Issue 全部 0 评论 0 关闭，核心性能 bug（#2074）尚无维护者响应——“代码快、响应慢”。

**成熟度综合判断**：发版工程 OpenUI > a2ui（事故恢复中）> CopilotKit（积压待释放）；生产采用信号在 a2ui（Swift 生产构建、双产品落地）与 CopilotKit（自托管 v2 用户群）更明确，OpenUI 以生态贡献体量见长（52 组件 Vue 库）。

---

## 6. 值得关注的趋势信号

1. **生产级正确性取代渲染能力成为主战场**：三方关键 bug 集中于“数据变了 UI 不更新”（a2ui #4950/#4944、OpenUI #2074）与“错误/空值导致会话损坏”（CopilotKit #8918/#8921/#8896）——框架可靠性评价标准已切换。
2. **互操作格式层浮现**：A2UI 被 CopilotKit 集成文档化、被 OpenUI 基准列为直接对比对象、被用户跨栈组合使用，格式中立性正在成为选型维度。
3. **MCP 成为集成基座**：三方在“MCP Apps”方向同步布局且术语趋同，2027 年 MCP 集成能力可能成为生成式 UI 项目的准入门槛。
4. **多框架一致性从加分项变为基线**：Vue 用户明确拒绝“二等公民”地位（OpenUI #2064），OpenUI 与 CopilotKit 均在推进跨框架共享层。
5. **自托管/企业路径需求积累**：CopilotKit 自托管用户要求线程管理 API（#8898）、受无效重连困扰两月（#8686）；a2ui 深度用户提出降级安全场景诉求（#4512）。
6. **破坏性变更窗口密集**：a2ui Zod 4 迁移已排期（#4967）、vega 6 major 升级待审（#4974）、v0.9/v1.0 绑定语义隐患（#4961）；CopilotKit #8821 为带 `!` 重构。

**对开发者的参考价值**：
- **选型**：格式中立/跨语言场景关注 a2ui（留意 #4961 兼容性隐患与响应性 bug 群）；重框架生态与组件库选 OpenUI；重 HITL/多 agent 编排选 CopilotKit（中断/恢复语义 #8899 尚未落地，可提前跟进）。
- **迁移预算**：依赖上述任一项目均需为未来 1-2 个版本周期的破坏性变更预留适配成本。
- **贡献窗口**：三方对社区修复 PR 响应均快（CopilotKit 当天、a2ui 48 小时）；a2ui 的无修复 bug 群（#4958/#4950/#4944/#4961/#4959）与 CopilotKit 自托管管理 API 缺口是明确的低竞争机会。
- **自建验证**：公开基准正成为选型入口（OpenUI #2066）；自建评估用例建议覆盖“深路径数据变更、工具空返回、错误恢复”三类场景——它们恰是当前整个生态的共同薄弱点。

---

*注：各项目数据均来自其 24 小时活动快照；a2ui/CopilotKit 的 PR 评论数据缺失，个别“已关闭”状态未区分合并/拒绝，本报告的横向对比以可观测活动量与发布记录为准。*

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报（2026-12-24）

---

## 一、今日速览

过去 24 小时项目整体处于**高活跃度、防守型修复为主**的状态：Issue 更新 9 条（新开/活跃 8，关闭 1），PR 更新 43 条（待合并 34，已合并/关闭 9），无新 GitHub Release。今日主线有三：(1) **Zod 3/4 依赖事故收尾**——影响面最大的 bug [#4941](https://redirect.github.com/a2ui-project/a2ui/issues/4941) 今日关闭，防复发机制 [#4966](https://redirect.github.com/a2ui-project/a2ui/pull/4966) 同步落地；(2) **npm 发布工程修复**（[#4970](https://redirect.github.com/a2ui-project/a2ui/issues/4970) / [#4972](https://redirect.github.com/a2ui-project/a2ui/pull/4972)）；(3) **Storybook 组件工作台系列**持续推进（#4952–#4954）。社区侧多位新贡献者（greglum、henrygoodwin-dev、bali48、evnchn）提交了带复现代码的高质量 bug，采用面明显扩大。**健康度评估：良好**——关键 bug 从报告到关闭约 48 小时，响应迅速；但数据绑定响应性 bug 在 TS/Python 双实现中同型出现，且 34 个待合并 PR 的积压值得关注。

---

## 二、版本发布

**过去 24 小时无新 GitHub Release**，但 npm 侧发布活动密集：

- **@​a2ui/angular 0.20.0** 已于 12-23 经发布 PR [#4956](https://redirect.github.com/a2ui-project/a2ui/pull/4956) 落地（该 PR 已关闭）。这是自 #4897 组合发布以来唯一含消费者可见变更的包，其余 Python/Dart/npm/Swift 包均无新提交、按 NoRelease 跳过。注意：发布过程本身遭遇工具链阻塞（详见 [#4970](https://redirect.github.com/a2ui-project/a2ui/issues/4970)）。
- **@​a2ui/embed 0.0.1-alpha.1** 首个公开 alpha 的准备 PR [#4965](https://redirect.github.com/a2ui-project/a2ui/pull/4965) 仍开放中，尚未合并。
- **Zod 3 修复补丁发布** PR [#4975](https://redirect.github.com/a2ui-project/a2ui/pull/4975) 已关闭（状态标记未区分合并/拒绝，建议以仓库实际为准），配套 issue #4941 已于今日关闭。

---

## 三、项目进展

今日关闭/合并的 9 个 PR 中可见的关键项：

| PR | 内容 | 意义 |
|---|---|---|
| [#4956](https://redirect.github.com/a2ui-project/a2ui/pull/4956) | @​a2ui/angular 0.20.0 发布 | Angular 渲染器新版本落地 |
| [#4975](https://redirect.github.com/a2ui-project/a2ui/pull/4975) | Zod 3 依赖修复补丁发布 | 处理 web_core/lit/react/catalog-mcp 发布产物中 zod 声明与实际 Zod 3 内部 API 不一致的问题 |
| [#4966](https://redirect.github.com/a2ui-project/a2ui/pull/4966) | Dependabot 忽略 zod≥4 + CI 强制 syncpack | 从流程上封堵同类依赖事故的复发路径 |
| [#4969](https://redirect.github.com/a2ui-project/a2ui/pull/4969) | 锁定 es-toolkit ^1.53.1 | 修复 CVE-2026-144776（compat/string/template.ts 代码注入） |
| [#4948](https://redirect.github.com/a2ui-project/a2ui/pull/4948) / [#4900](https://redirect.github.com/a2ui-project/a2ui/pull/4900) | Dependabot 组升级 | 已关闭（推断被 #4966 策略 / #4973 替代，前者含 zod 3→4 跳升与现状冲突） |

**在途重点开放 PR：**

- **Storybook 工作台三部曲**：[#4952](https://redirect.github.com/a2ui-project/a2ui/pull/4952)（addon 核心 + web-components 适配器）、[#4953](https://redirect.github.com/a2ui-project/a2ui/pull/4953)（Foundation 画廊迁移至 Storybook 11，替换约 1,230 行自研 workbench 代码）、[#4954](https://redirect.github.com/a2ui-project/a2ui/pull/4954)（vegachart 画廊，用于验证 addon 的目录无关性）——目标是让所有官方目录获得统一的交互式画廊与调试工作台。
- [#4972](https://redirect.github.com/a2ui-project/a2ui/pull/4972)：发布脚本修复（`--trust-ci` 标志、跳过 npm 已有版本），直接解决 #4970 的维护者发版痛点。
- [#4909](https://redirect.github.com/a2ui-project/a2ui/pull/4909)：web_core 错误上报修复（保留 error path 与 functionCallId，对齐 v1.0 wire verifier）。
- [#4976](https://redirect.github.com/a2ui-project/a2ui/pull/4976)（今日新开）：React 文档自定义组件示例修复。

**进展评估**：今日合并动作以依赖安全与发布工程为主，属"防守型"进展；PR 关闭率 9/43 ≈ 21%，节奏健康，但功能增量（Storybook、embed）仍在队列中待消化。

---

## 四、社区热点

*（PR 评论数据缺失，排序基于 Issue 评论数与更新热度）*

- **[#4512](https://redirect.github.com/a2ui-project/a2ui/issues/4512)（3 条评论，12-02 创建、昨日仍有更新）** —— 本期讨论最热烈的 Issue。来自渲染器实现者 matichuk，其团队已用 A2UI 构建嵌入式会话界面与管理控制台两个真实产品，按优先级提出 v1.0 三组建议：**语义承载组件、组件粒度能力、七项较小增补**。诉求本质是降级安全场景下的表达力与可组合性，是 v1.0 后续迭代的重要输入。
- **[#4941](https://redirect.github.com/a2ui-project/a2ui/issues/4941)（2 条评论，今日关闭）** —— Zod 依赖事故，全新 npm 安装即坏，是当日用户影响面最大的问题，社区互动集中在故障确认与修复验证。
- **[#4976](https://redirect.github.com/a2ui-project/a2ui/pull/4976)（今日新开 PR）** —— 新贡献者 greglum 修复 React README 中无法编译的示例，反映文档可编译性直接决定新手能否上手成功。
- **[#3313](https://redirect.github.com/a2ui-project/a2ui/pull/3313)（今日有更新）** —— 社区渲染器 a2ui-bindjs 收录文档，开放约 2 个月仍未合入，生态在生长但合入缓慢。

---

## 五、Bug 与稳定性

| 严重度 | 问题 | 状态 | 修复进展 |
|---|---|---|---|
| 🔴 高（已解决） | [#4941](https://redirect.github.com/a2ui-project/a2ui/issues/4941)：web_core 0.19.0 声明 zod ^4.6.6 却读取 Zod 3 内部 API，数据绑定渲染为 `[object Object]`，全新安装即坏 | **今日关闭** | 补丁发布 [#4975](https://redirect.github.com/a2ui-project/a2ui/pull/4975)；防复发 [#4966](https://redirect.github.com/a2ui-project/a2ui/pull/4966)；后续任务 [#4967](https://redirect.github.com/a2ui-project/a2ui/issues/4967) |
| 🔴 高 | [#4958](https://redirect.github.com/a2ui-project/a2ui/issues/4958)：Swift SDK 0.14.0 在 `-O` 发布构建中 `NodeResolver.resolveNode` 发生 EXC_BAD_ACCESS 崩溃（Swift 6.2.1 / Xcode 26.1.1） | 开放 | ⚠️ 暂无修复 PR |
| 🟠 中高 | [#4950](https://redirect.github.com/a2ui-project/a2ui/issues/4950)：绑定 `/items` 后，对 `/items/0` 等深层的 `updateDataModel` 写入不触发 props 信号更新 | 开放 | ⚠️ 暂无修复 PR |
| 🟠 中 | [#4944](https://redirect.github.com/a2ui-project/a2ui/issues/4944)：Python a2ui_core 的 `formatString` 首次渲染后不再随 `/name` 变化更新 | 开放 | ⚠️ 暂无修复 PR |
| 🟡 中 | [#4961](https://redirect.github.com/a2ui-project/a2ui/issues/4961)：v1.0 校验器接受 v0.9 的 `{"path"}`/`{"call"}` 绑定，而规范视其为字面量对象——前向兼容隐患 | 开放（needs-triage） | ⚠️ 暂无修复 PR |
| 🟡 中 | [#4959](https://redirect.github.com/a2ui-project/a2ui/issues/4959)：Express 无法写入 `@accessibility`，反编译器还会丢弃该字段（图标按钮无法获得可访问名称） | 开放 | ⚠️ 暂无修复 PR |
| ⚪ 低（工程侧） | [#4970](https://redirect.github.com/a2ui-project/a2ui/issues/4970)：publish_npm.mjs 在无浏览器环境挂起、重复暂存已发布依赖 | 开放 | 修复 PR [#4972](https://redirect.github.com/a2ui-project/a2ui/pull/4972) 待合并 |
| 🔒 安全（已修复） | CVE-2026-144776：es-toolkit ≤1.53.0 代码注入 | 已关闭 | [#4969](https://redirect.github.com/a2ui-project/a2ui/pull/4969) 锁定 ^1.53.1 |

**系统性观察**：#4950 与 #4944 是"数据变化未触发界面更新"在 TS 与 Python 两个实现中的同型问题，提示跨实现一致性测试尚未覆盖"深路径数据变更 → props/formatString 重渲染"场景——恰是 [#4570](https://redirect.github.com/a2ui-project/a2ui/pull/4570) 一致性 harness 工作要补的洞。#4961/#4959 则暴露 v1.0 envelope 语义在校验器/Express/反编译器三处的漂移。

---

## 六、功能请求与路线图信号

- **v1.0 能力表达完备化主题浮现**：[#4512](https://redirect.github.com/a2ui-project/a2ui/issues/4512) 的两大提案（语义承载组件、组件粒度能力）与 [#4959](https://redirect.github.com/a2ui-project/a2ui/issues/4959)（@​accessibility envelope 缺口）、[#4961](https://redirect.github.com/a2ui-project/a2ui/issues/4961)（v0.9/v1.0 绑定语义不一致）同属 envelope/能力表达域，三者叠加指向 v1.0.x/v1.1 的明确迭代方向，且均有真实产品场景背书，纳入概率较高。
- **Storybook addon 三部曲**（[#4952](https://redirect.github.com/a2ui-project/a2ui/pull/4952) / [#4953](https://redirect.github.com/a2ui-project/a2ui/pull/4953) / [#4954](https://redirect.github.com/a2ui-project/a2ui/pull/4954)）：三个 PR 同批推进、互为验证（vegachart 用于检验 addon 目录无关性），大概率近期合入，将成为所有官方目录的标准调试工作台。
- **@​a2ui/embed 走向首个公开 alpha**：[#4965](https://redirect.github.com/a2ui-project/a2ui/pull/4965)（0.0.1-alpha.1 准备）+ 配套文档 [#4403](https://redirect.github.com/a2ui-project/a2ui/pull/4403)（MCP Apps 集成指南），是 MCP 集成路线的关键里程碑。
- **已排期技术债**：[#4967](https://redirect.github.com/a2ui-project/a2ui/issues/4967) 明确"待 web_core 摆脱 Zod 3 内部 API 后移除 Dependabot 忽略"，说明 Zod 4 迁移已在路线图上。
- **依赖升级队列待审**：[#4974](https://redirect.github.com/a2ui-project/a2ui/pull/4974)（含 MCP SDK 1.30.1→1.32.0、**vega 5→6 大版本跳升**）、[#4971](https://redirect.github.com/a2ui-project/a2ui/pull/4971)、[#4973](https://redirect.github.com/a2ui-project/a2ui/pull/4973)；其中 vega 6 为 major 升级，需注意兼容性验证。

---

## 七、用户反馈摘要

**用户痛点：**
- **开箱即坏最伤信任**：[#4941](https://redirect.github.com/a2ui-project/a2ui/issues/4941) 中用户报告全新 `npm install` 即遭遇 `[object Object]` 渲染——发布产物依赖元数据与实际代码不一致，直接影响新用户的第一印象。
- **动态性是 A2UI 的核心卖点，但响应性 bug 频出**：[#4944](https://redirect.github.com/a2ui-project/a2ui/issues/4944)（Python formatString 静态化）、[#4950](https://redirect.github.com/a2ui-project/a2ui/issues/4950)（深层路径写入不刷新 props）均发生在"数据变了 UI 要跟着变"的关键路径上。
- **v0.9→v1.0 迁移有毛刺**：[#4961](https://redirect.github.com/a2ui-project/a2ui/issues/4961)（校验器与规范分歧）、[#4959](https://redirect.github.com/a2ui-project/a2ui/issues/4959)（Express 写不了 @​accessibility 且反编译丢字段，直接影响无障碍落地）。
- **文档示例可编译性**：[#4976](https://redirect.github.com/a2ui-project/a2ui/pull/4976) 证明 README 示例能否直接跑通决定上手成败。
- **Swift 已进入生产使用**：[#4958](https://redirect.github.com/a2ui-project/a2ui/issues/4958) 的 release 构建崩溃来自真实生产配置。

**正面信号：**
- 反馈质量高：多数 bug 附带可复现代码片段与精确版本号（#4941、#4944、#4950、#4958）。
- 深度采用者在反哺规范：#4512 的提案来自两个真实场景落地的团队；jukebox 一天内连报三个规范级问题（#4941/#4961/#4959）——"用得深才看得见"。
- 维护响应快：#4941 从报告（12-22）到关闭（12-24）约 48 小时，且同步落地防复发机制（#4966）。

---

## 八、待处理积压

提醒维护者关注以下长期未收敛项：

- **[#3313](https://redirect.github.com/a2ui-project/a2ui/pull/3313)**（开放约 66 天，今日仍有更新）：社区渲染器 a2ui-bindjs 收录文档，前身 #2903/#2635 更早。生态贡献者体验受损，建议优先 review。
- **[#4512](https://redirect.github.com/a2ui-project/a2ui/issues/4512)**（开放 22 天，仍处 needs-triage）：v1.0 重大提案讨论未收敛，需要维护者给出方向性回应。
- **[#4403](https://redirect.github.com/a2ui-project/a2ui/pull/4403)**（开放 30 天）：@​a2ui/embed MCP Apps 文档，与 #4965 的 alpha 发布互为依赖，建议同步落地。
- **[#4570](https://redirect.github.com/a2ui-project/a2ui/pull/4570)**（开放 21 天）：一致性 harness allowed-skips 补齐——与当前多实现响应性 bug 群（#4950/#4944）直接相关，优先级建议上调。
- **[#4909](https://redirect.github.com/a2ui-project/a2ui/pull/4909)**（开放 6 天）：web_core 错误上报修复，涉及 v1.0 wire verifier 对齐。
- **[#4972](https://redirect.github.com/a2ui-project/a2ui/pull/4972)**：发布脚本修复，当前正阻塞维护者顺畅发版（#4970），建议尽快合入。
- **无修复 PR 的新 bug 群**：[#4958](https://redirect.github.com/a2ui-project/a2ui/issues/4958)、[#4950](https://redirect.github.com/a2ui-project/a2ui/issues/4950)、[#4944](https://redirect.github.com/a2ui-project/a2ui/issues/4944)、[#4961](https://redirect.github.com/a2ui-project/a2ui/issues/4961)、[#4959](https://redirect.github.com/a2ui-project/a2ui/issues/4959) 均处 needs review / needs-triage 状态。
- **整体队列**：34 个待合并 PR（含 3 个 Dependabot 组升级），需加快 review 节奏避免瓶颈。

---

*数据来源：a2ui GitHub 仓库过去 24 小时活动快照。PR 评论数缺失，社区热度排序基于 Issue 评论与更新时间。个别"已关闭" PR 的合并/拒绝状态在数据中未区分，以仓库实际为准。*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目动态日报

**仓库**：[thesysdev/openui](https://github.com/thesysdev/openui) | **日期**：2026-12-24

| 指标 | 数值 |
|---|---|
| Issues 更新 | 4 条（新开/活跃 4，关闭 0） |
| PR 更新 | 10 条（待合并 6，已合并/关闭 4） |
| 新版本发布 | 5 个（均为 Patch） |
| 外部贡献者 | 约 6 人 + 1 个自动化机器人 |

---

## 1. 今日速览

过去 24 小时项目保持**高活跃度且发布链路顺畅**：4 条 Issue 新开（全部来自外部贡献者）、10 条 PR 更新、5 个 npm 包发布。今日核心进展是 `refresh()` API 从 react-lang 下沉至共享的 lang-core runtime，并在 Vue/Svelte/Angular 三大框架端口同步落地——PR [#2056](https://redirect.github.com/thesysdev/openui/pull/2056) 合并后经 Changesets 自动流程当日发版，体现高度成熟的发版自动化。社区侧贡献踊跃：完整的 Vue 3 组件库（[#2065](https://redirect.github.com/thesysdev/openui/pull/2065)）、3D cookbook（[#2072](https://redirect.github.com/thesysdev/openui/pull/2072)）、OAuth 安全加固（[#2073](https://redirect.github.com/thesysdev/openui/pull/2073)）等均为外部驱动。需注意的短板：Issue 端 0 关闭、0 评论，与 PR 端的高吞吐形成反差，triage 节奏略有滞后。**整体健康度：良好**。

## 2. 版本发布

今日发布 5 个 Patch 版本，全部源自 PR [#2056](https://redirect.github.com/thesysdev/openui/pull/2056)（commit [`d66a63f`](https://github.com/thesysdev/openui/commit/d66a63fa34554c5174103bbd13885f35dab9be65)，作者 @​AbhinRustagi）：

| 包名 | 版本 | 变更 |
|---|---|---|
| `@openuidev/lang-core` | 1.4.2 | `refresh()` 进入共享 runtime，与 `retry()` 并列，行为对齐 react-lang（重跑全部查询） |
| `@openuidev/react-lang` | 1.4.2 | 依赖升级至 lang-core@1.4.2 |
| `@openuidev/vue-lang` | 1.3.2 | 新增 `refresh()` |
| `@openuidev/svelte-lang` | 1.3.2 | 新增 `refresh()` |
| `@openuidev/angular-lang` | 1.3.2 | 新增 `refresh()` |

- **破坏性变更**：无。全部为 Patch 级别，新增 API 不影响现有用法。
- **迁移注意**：无需迁移。Vue/Svelte/Angular 用户此前只有 `retry()`，现在可直接采用 `refresh()`。
- **观察点**：版本号线出现分叉（react 1.4.x vs 其他框架 1.3.x），属各包独立演进的自然结果，但长期需关注端口间的版本语义一致性。

## 3. 项目进展

今日合并/关闭 4 条 PR（注：数据源统一标记为 CLOSED，其中 #2056 与 #2069 经发布记录确认已合并）：

- **[#2056](https://redirect.github.com/thesysdev/openui/pull/2056)（已合并）**：`refresh()` 跨框架对齐，来自 [#2047](https://redirect.github.com/thesysdev/openui/pull/2047) 评审意见的后续。这是"lang-core 共享 runtime 收敛"战略的又一步——四大框架 API 面趋于一致，是今日最有分量的功能性进展。
- **[#2069](https://redirect.github.com/thesysdev/openui/pull/2069)（已合并，机器人发起）**：Changesets version PR，触发上述 5 个版本自动发布至 npm，发版自动化闭环验证通过。
- **[#2026](https://redirect.github.com/thesysdev/openui/pull/2026)（已关闭）**：修复 intelligent-ui Card 关闭动作样式中非法的嵌套 `:has()` 选择器，fixes [#1954](https://redirect.github.com/thesysdev/openui/issues/1954)。
- **[#2068](https://redirect.github.com/thesysdev/openui/pull/2068)（已关闭）**：修复 react-ui `ListedSources` 在重复 URL 场景下的 React key 冲突（`key={item.url ?? index}` 碰撞），fixes [#2059](https://redirect.github.com/thesysdev/openui/issues/2059)。

**量化评估**：今日落地 1 个跨框架功能、2 个组件库/UI 修复、5 个包发布，并关闭 2 个已知 Issue（#1954、#2059）。在 API 一致性与 UI 稳定性两条线上均有实质推进。

## 4. 社区热点

> 说明：今日所有 Issue/PR 暂无评论数据，以下按创建/更新活跃度与内容影响力排序。

- **[#2074](https://redirect.github.com/thesysdev/openui/issues/2074)**：今日新报的 lang-core 性能 bug，涉及核心求值器，紧迫度最高。
- **[#2065](https://redirect.github.com/thesysdev/openui/pull/2065) / [#2064](https://redirect.github.com/thesysdev/openui/issues/2064)**：社区一次性贡献完整的 Vue 3 组件库（52 组件 + 59 函数），是今日体量最大的贡献。
- **[#2072](https://redirect.github.com/thesysdev/openui/pull/2072) / [#2071](https://redirect.github.com/thesysdev/openui/issues/2071)**：Item Forge cookbook，展示 MCP + 3D 的前沿用法。
- **[#2066](https://redirect.github.com/thesysdev/openui/issues/2066)**：请求扩展[公开基准测试](https://github.com/thesysdev/generative-ui-bench/tree/main/results)，直接点名将 OpenUI Lang 与 A2UI、json-render 做跨格式对比。
- **[#2070](https://redirect.github.com/thesysdev/openui/pull/2070)**：Burn the Chat 获奖公告上线官网——社区运营活跃的信号。

**诉求分析**：
1. **生态对齐需求强烈**：Vue 用户明确表示 `vue-lang` 缺少现成组件库，并以 React 版 intelligent-ui 为标杆，要求同名、同 props、同默认值、同 prompt（[#2064](https://redirect.github.com/thesysdev/openui/issues/2064)）。
2. **竞争性评估压力**：用户以公开 benchmark 作为技术选型依据，希望覆盖 Claude Sonnet 5、Opus 5、Gemini 3.7 Flash 之外的新模型并横向对比竞品格式（[#2066](https://redirect.github.com/thesysdev/openui/issues/2066)）——OpenUI 正被放入与 A2UI/json-render 的直接比较中。
3. **场景前沿探索**：用户在尝试用 MCP 工具链驱动 3D 资产生成并以 artifact 卡片呈现（[#2071](https://redirect.github.com/thesysdev/openui/issues/2071)），需要官方可运行示例作范式。

## 5. Bug 与稳定性（按严重程度排列）

| 严重度 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| **高（性能/核心）** | [#2074](https://redirect.github.com/thesysdev/openui/issues/2074)：lang-core 中共享 derived statements 在 `@Each` 循环内被**逐次重复求值**，即使不依赖循环变量；仪表盘场景（从共享数据派生多表 + 聚合）开销被显著放大。影响所有框架端口，今日刚发布的 1.4.2 亦受影响 | OPEN，0 评论 | **暂无** |
| **中（安全加固）** | [#2073](https://redirect.github.com/thesysdev/openui/pull/2073)：CLI OAuth 回环回调服务器未绑定 `127.0.0.1`（Node 默认监听全部接口）、缺少 `state` 参数校验、错误页 HTML 未转义 | Fix PR 已提交，待评审 | 即该 PR 本身（OPEN） |
| 低（已修复） | [#2068](https://redirect.github.com/thesysdev/openui/pull/2068)：React 重复 key 警告，fixes [#2059](https://redirect.github.com/thesysdev/openui/issues/2059) | 已关闭 | ✅ |
| 低（已修复） | [#2026](https://redirect.github.com/thesysdev/openui/pull/2026)：Card 样式嵌套 `:has()` 非法选择器，fixes [#1954](https://redirect.github.com/thesysdev/openui/issues/1954) | 已关闭 | ✅ |

**建议**：#2074 属核心求值器的缓存/依赖分析缺陷，值得尽快确认复现并评估是否需要在 `@Each` 循环内对非循环依赖的 derived statement 做记忆化；#2073 涉及本地端口暴露与 CSRF 防护，虽影响面限于 CLI 本地环境，仍建议优先评审。

## 6. 功能请求与路线图信号

- **强信号（PR 已就绪，下版本大概率纳入）**：[#2064](https://redirect.github.com/thesysdev/openui/issues/2064) → [#2065](https://redirect.github.com/thesysdev/openui/pull/2065) `@openuidev/intelligent-ui-vue`。作者已完整实现并通过验证（52 组件、59 函数、与 React 库同 prompt 可复用）。这与项目既定的"框架端口 API 对齐"战略（#2047 → #2056 的演进脉络）完全一致，方向契合度高；主要风险是 52 组件的评审体量。
- **中信号（PR 已就绪）**：[#2071](https://redirect.github.com/thesysdev/openui/issues/2071) → [#2072](https://redirect.github.com/thesysdev/openui/pull/2072) Item Forge cookbook：MCP + Bob 参数化建模 + artifact 渲染 + three.js 检视，指向 examples 生态的扩展方向。
- **观察期（无 PR）**：[#2066](https://redirect.github.com/thesysdev/openui/issues/2066) benchmark 扩展——跨格式对比涉及竞品生态与持续算力投入，偏研究性质，短期可能以补充结果文档形式回应。
- **辅助趋势**：官方示例默认模型切至付费版（[#2067](https://redirect.github.com/thesysdev/openui/pull/2067)，体现示例质量导向）、模板依赖机器人自动更新（[#2063](https://redirect.github.com/thesysdev/openui/pull/2063)，维护自动化）。

## 7. 用户反馈摘要

（注：今日 Issue 均无评论，以下提炼自 Issue 描述与 PR 说明中的真实使用语境）

- **痛点：仪表盘性能**。用户在从共享数据派生多张表格与聚合结果的场景下，`@Each` 循环导致派生计算被无谓放大（[#2074](https://redirect.github.com/thesysdev/openui/issues/2074)）——这是 lang-core 求值器在企业级看板场景暴露的首个明确性能诉求。
- **缺口：Vue 生态二等公民感**。Vue 用户没有官方组件库可用，被迫自行移植，并特别强调"组件名、props、默认值、prompt 与 React 版完全一致，一份 prompt 两端可用"（[#2064](https://redirect.github.com/thesysdev/openui/issues/2064)）。
- **信任机制：公开 benchmark 是选型入口**。开发者明确依赖基准结果做模型与格式决策，重视覆盖度与可比性（[#2066](https://redirect.github.com/thesysdev/openui/issues/2066)）。
- **满意点**：框架间 API 一致性持续收敛（`refresh()` 全端口齐备当日发版）；CLI 登录体验中的安全问题被贡献者主动发现并提交修复（[#2073](https://redirect.github.com/thesysdev/openui/pull/2073)），显示社区对项目细节的深度关注。

## 8. 待处理积压

> 本数据窗口为 24 小时，以下为当前窗口内**待响应/待评审事项**（无更长期历史数据可查）：

1. **最需优先 triage**：[#2074](https://redirect.github.com/thesysdev/openui/issues/2074)——核心性能 bug，0 评论、无 fix PR、无维护者响应，且影响今日刚发布的 1.4.2 全系框架端口。
2. **最需优先评审（安全）**：[#2073](https://redirect.github.com/thesysdev/openui/pull/2073)——OAuth 加固涉及端口绑定与 state 校验，建议插队处理。
3. **大型评审负担**：[#2065](https://redirect.github.com/thesysdev/openui/pull/2065)——52 组件的完整 Vue 库，长期挂起易挫伤高质量贡献者积极性，建议拆分评审或分批合入。
4. **无响应请求**：[#2066](https://redirect.github.com/thesysdev/openui/issues/2066)——benchmark 扩展请求 0 评论，至少需要维护者表态纳入与否。
5. **排队中的 PR**：[#2072](https://redirect.github.com/thesysdev/openui/pull/2072)（cookbook）、[#2070](https://redirect.github.com/thesysdev/openui/pull/2070)（官网公告）、[#2067](https://redirect.github.com/thesysdev/openui/pull/2067)（示例模型切换）、[#2063](https://redirect.github.com/thesysdev/openui/pull/2063)（机器人依赖更新）。

**结构性提醒**：今日 PR 流转高效（4 合并 + 5 发版），但 Issue 端 4 条新开均 0 评论、0 关闭。建议关注 Issue triage 与 PR 评审之间的资源配比，避免"代码快、响应慢"影响社区感知。

---

*数据来源：GitHub API（过去 24 小时窗口）。链接均指向 thesysdev/openui 仓库。*

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目动态日报 · 2026-12-24

> 数据来源：github.com/CopilotKit/CopilotKit 过去 24 小时活动
> Issues 更新 4 条（新开/活跃 4，关闭 0）| PR 更新 21 条（待合并 19，已合并/关闭 2）| 新版本发布 0 个

---

## 1. 今日速览

今日无新版本发布，活动以 PR 推进为主。过去 24 小时内 4 条 Issue 全部为新开/活跃（0 关闭），21 条 PR 更新中 19 条待合并、2 条已关闭。活跃度处于中高水平：两条新 Bug（[#8921](https://redirect.github.com/CopilotKit/CopilotKit/issues/8921)、[#8918](https://redirect.github.com/CopilotKit/CopilotKit/issues/8918)）均在报告当天即获得外部贡献者提交的修复 PR（[#8922](https://redirect.github.com/CopilotKit/CopilotKit/pull/8922)、[#8919](https://redirect.github.com/CopilotKit/CopilotKit/pull/8919)），社区响应链路健康。当前工作重心清晰：**运行时工具调用的错误与空结果处理**（在途相关 PR 达 4 个），叠加核心成员 tylerslaton 持续推进的长线文档栈重构。整体健康度良好，主要风险在于 19 条开放 PR 的消化速度与发版节奏偏慢。

## 2. 版本发布

本日无新版本发布。

## 3. 项目进展

**今日关闭的 2 个 PR：**

- [#8906](https://redirect.github.com/CopilotKit/CopilotKit/pull/8906) `fix(runtime)`: 修复 runner 向 Platform/Intelligence 发送超过单条消息上限的数据时**事件丢失、连接被永久拒绝**的问题。修复后 runner 会将事件拆分为更小的消息分批发送，并对过大的 start 消息做处理。这是自托管运行时与云网关通信可靠性的重要补强。
- [#8916](https://redirect.github.com/CopilotKit/CopilotKit/pull/8916) `fix(channels-core)`: 修复 `MemoryStore` 将 `ttlMs: 0` 误判为"永不过期"的问题（同作者随即以 [#8917](https://redirect.github.com/CopilotKit/CopilotKit/pull/8917) 重新提交，修复仍在管道中）。

**今日活跃更新的开放 PR（更新于 12-24）：**

- [#8924](https://redirect.github.com/CopilotKit/CopilotKit/pull/8924) `fix(react-core)`: 补齐直接调用 `agent.runAgent()` 时 generative UI 的渲染能力（关联 [#8129](https://redirect.github.com/CopilotKit/CopilotKit/issues/8129)），使代码直发与 CopilotChat 发起两条路径行为一致。
- [#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811): 升级 `@ag-ui/langgraph` 至 0.0.49，修复 LangGraph 流提前关闭导致 `RUN_FINISHED` 早于最终状态到达的 stream recovery 问题。
- 文档栈 PR 群持续更新：[#8382](https://redirect.github.com/CopilotKit/CopilotKit/pull/8382)、[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)、[#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354)、[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)、[#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483)。

**整体评估：** 当日在途/落地的错误处理与边界条件修复（#8906、#8922、#8919、#8896、#8917）约占 PR 活动的三分之一，表明 v2 runtime 已进入稳定性打磨阶段；文档体系与多框架统一（[#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821)）构成长线方向。

## 4. 社区热点

今日 PR 评论数据缺失，以 Issue 评论数为依据（注：实际讨论热度可能被低估，两条 Bug 报告当天均引出修复 PR）：

- **[#8899](https://redirect.github.com/CopilotKit/CopilotKit/issues/8899)（2 评论）**：Feature Request——在工具执行中断处渲染 A2UI 界面，等待用户输入后**恢复同一个暂停的工具**。作者同时使用 CopilotKit + Mastra + AG-UI + A2UI，诉求本质是 HITL（Human-in-the-Loop）与 generative UI 的深度闭环：暂停 → 收集 → 恢复。反映用户正将 CopilotKit 用作跨协议的编排层，对中断/恢复语义的要求超出当前能力。
- **[#8898](https://redirect.github.com/CopilotKit/CopilotKit/issues/8898)（2 评论）**：Feature Request——从 `InMemoryAgentRunner` 清除单个线程。作者自托管 v2 runtime（无 Intelligence），线程历史存在自己的数据库中，用户删除线程后框架侧无法同步清除。反映**自托管用户群**对线程生命周期管理 API 的明确需求。

## 5. Bug 与稳定性

按严重程度排列：

| 严重度 | 问题 | Fix 状态 |
|---|---|---|
| **高** | [#8918](https://redirect.github.com/CopilotKit/CopilotKit/issues/8918)：server tool `execute` 返回空值时，`JSON.stringify(undefined)` 导致 `TOOL_CALL_RESULT` 事件缺 content、校验失败，**整个 run 以 ZodError 终止，用户得不到任何回复**。副作用型工具（只做事不返回值）是极常见模式，影响面广 | 已有 fix：[#8919](https://redirect.github.com/CopilotKit/CopilotKit/pull/8919)（发送 null），关联补充修复 [#8896](https://redirect.github.com/CopilotKit/CopilotKit/pull/8896) |
| **高** | [#8921](https://redirect.github.com/CopilotKit/CopilotKit/issues/8921)：frontend tool handler 抛错后，错误被写入消息且 `onError` 触发，但**模型不再被调用**，run 以 `finishReason: "tool-calls"` 结束且无回复——与官方文档及 generative UI 示例代码注释描述的行为**完全相反** | 已有 fix：[#8922](https://redirect.github.com/CopilotKit/CopilotKit/pull/8922)（错误回传后再次调用模型） |
| **高**（PR 反映） | [#8896](https://redirect.github.com/CopilotKit/CopilotKit/pull/8896)：工具调用未获得结果时，**该线程后续所有消息全部失败**，线程永久不可用 | 修复 PR 在途（12-22 提交） |
| **中** | [#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686)：自托管 runtime 携带占位 key 对 Intelligence 网关（`wss://realtime.intelligence.copilotkit.ai`）**每天约 11.2 万次无效握手，持续两个月**，全部 403，既浪费资源又无降级 | fix PR 已开放 17 天，待 review |
| **低** | MemoryStore 将 `ttlMs: 0` 解释为"无过期"而非"立即过期"（truthiness 判断的经典陷阱） | 已有 fix：[#8917](https://redirect.github.com/CopilotKit/CopilotKit/pull/8917)（原 [#8916](https://redirect.github.com/CopilotKit/CopilotKit/pull/8916) 关闭后重提） |

## 6. 功能请求与路线图信号

**用户侧需求：**

- [#8899](https://redirect.github.com/CopilotKit/CopilotKit/issues/8899)（A2UI interrupt/resume）：暂无对应 PR。但项目在 A2UI 生态的投入明显（[#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354) A2UI 后端注入文档、[#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821) MCP Apps host 集成），HITL × generative UI 的中断/恢复语义符合中期演进方向，**可能在未来版本纳入，短期无落地迹象**。
- [#8898](https://redirect.github.com/CopilotKit/CopilotKit/issues/8898)（单线程清除）：纯自托管管理需求，无对应 PR。结合 #8686 判断，自托管路径的管理 API 缺口正在积累，有望催生 `InMemoryAgentRunner` 的线程管理接口扩展。

**下一版本候选（基于 PR 成熟度推断）：**

- 高概率：[#8919](https://redirect.github.com/CopilotKit/CopilotKit/pull/8919)、[#8922](https://redirect.github.com/CopilotKit/CopilotKit/pull/8922)、[#8896](https://redirect.github.com/CopilotKit/CopilotKit/pull/8896)、[#8917](https://redirect.github.com/CopilotKit/CopilotKit/pull/8917)——小而明确的 bug fix，社区响应链完整。
- 可能：[#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811)（stream recovery 依赖升级）、[#8923](https://redirect.github.com/CopilotKit/CopilotKit/pull/8923)（Python 依赖清理）、[#8924](https://redirect.github.com/CopilotKit/CopilotKit/pull/8924)。
- **迁移预警**：[#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821) 为带 `!` 的破坏性重构，将 MCP Apps host 移入 core（React/Vue/Angular 共享单一 `@modelcontextprotocol/ext-apps` 集成）并移除 standalone 包。一旦合入，依赖原包的用户需在下一个 minor/major 版本迁移。

## 7. 用户反馈摘要

**痛点：**

- **副作用型工具成为雷区**：多个用户（[#8918](https://redirect.github.com/CopilotKit/CopilotKit/issues/8918)、[#8896](https://redirect.github.com/CopilotKit/CopilotKit/pull/8896)）在"工具只执行操作、不返回值"这一常见模式下遭遇框架级失败，甚至线程永久损坏。
- **文档与实现不一致损害信任**：[#8921](https://redirect.github.com/CopilotKit/CopilotKit/issues/8921) 的报告者直接引用 generative UI 示例代码中的注释，证明文档承诺的行为与实际相反——用户在认真依赖文档构建产品。
- **自托管路径能力缺口**：[#8898](https://redirect.github.com/CopilotKit/CopilotKit/issues/8898) 需要线程管理 API；[#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686) 揭示自托管用户被无效重连困扰长达两个月才获修复。选择"无 Intelligence"部署的用户正在形成稳定群体，但其运维体验被忽视。
- **复杂集成栈中 HITL 不闭环**：[#8899](https://redirect.github.com/CopilotKit/CopilotKit/issues/8899) 展示了 Mastra + AG-UI + A2UI 组合下中断恢复的断点。

**正面信号：**

- Issue 报告质量高：pre-flight checklist 均完整勾选、复现步骤清晰，社区使用趋于成熟。
- 外部贡献异常活跃：单日 6 位外部贡献者提交修复 PR——wangentong50-cmyk（#8922）、chiliec（#8919）、akachi11（#8917）、ykakade（#8924，对 #8129 的调研相当深入）、dustywusty（#8923）、abhiramshaji-cyber（#8896）。

## 8. 待处理积压

**长期开放的 PR（按滞留时长排序）：**

- [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)（11-10，**44 天**）、[#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354)（43 天）、[#8382](https://redirect.github.com/CopilotKit/CopilotKit/pull/8382)（42 天）、[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)、[#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456)（各 37 天）、[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)（35 天）、[#8543](https://redirect.github.com/CopilotKit/CopilotKit/pull/8543)（31 天）、[#8598](https://redirect.github.com/CopilotKit/CopilotKit/pull/8598)（26 天）——文档栈底层 PR 已 6 周未合，整栈合并策略（7-PR stack + quickstart 全覆盖）需要维护者明确推进节奏。注：[#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) 为明确标注 "do not merge" 的 Railway 预览 PR，不属积压。
- [#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686)（12-07，**17 天**）——用户侧已受影响两个月的自托管重连问题，建议优先处理。
- [#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811)、[#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821)（各 9 天）——stream recovery 与破坏性重构待 review。

**Issue 侧：** 4 条均为近 3 天新开且各有 1–2 条评论响应，暂无长期未响应 Issue。

**发版提醒：** 19 条开放 PR 中包含多个已完成社区闭环的 bug fix，且连续无版本发布，建议维护者尽快安排一次 patch 发版以释放积压修复。

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*