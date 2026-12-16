# 生成式 UI 生态日报 2026-12-16

> Issues: 47 | PRs: 138 | 覆盖项目: 4 个 | 生成时间: 2026-12-16 11:22 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告

**数据窗口**：2026-12-16 过去 24 小时 ｜ **覆盖项目**：a2ui、OpenUI、json-render、CopilotKit

---

## 一、生态全景

生成式 UI 赛道整体处于**从演示走向生产的关键转折期**。四项目同日合计 185 条动态更新（47 条 Issue + 138 条 PR），其中三个项目处于发布前夜——a2ui v1.0 规范收官、json-render 0.25.x 酝酿、OpenUI 版本打包 PR 已开启——CopilotKit 则当日完成安全发版并推进 2.0 整合。三条主线贯穿全生态：**对 LLM 不完美输出的容错与诊断、对生成内容的安全沙箱化、对开放互操作协议（A2UI）的靠拢**。外部信号（Bloomberg 生产背书、LangChain 官方迁移通报、Lynx 渲染器跟进 v1.0）表明该领域已进入真实生产负载验证阶段，头部项目的外部贡献量普遍超过维护者评审吞吐。

---

## 二、各项目活跃度对比

| 项目 | Issue 更新 | 关闭 / 新开 | Issue 净变化 | PR 更新 | 待合并 PR | Release |
|---|---|---|---|---|---|---|
| **a2ui** | 22 条 | 16 / 6 | **净 -10** | 50 条（合并/关闭 10） | 40 | 0 |
| **json-render** | 9 条 | 3 / 0 | **净 -3** | 39 条（合并/关闭 24） | 15 | 0（0.25.x 酝酿中） |
| **CopilotKit** | 6 条 | 0 / 6 | 净 +6 | 32 条（合并/关闭 10） | 22 | **1（v1.93.0）** |
| **OpenUI** | 10 条 | 0 / 10 | 净 +10 | 17 条（合并/关闭 5） | 12 | 0（#1992 打包 PR 在途） |

**关键观察**：
- **活跃度分化为两种模式**：a2ui（关闭/新开 2.7:1）与 json-render 呈“净去积压”的收敛型活跃；OpenUI 与 CopilotKit 呈“净增债”的扩张型活跃（当日 Issue 关闭数均为 0）。
- **89 个待合并 PR** 分布在四个项目（40/22/15/12），评审吞吐是全生态共性瓶颈。
- 三个项目逼近发布节点，CopilotKit 已当日发版——未来 1–2 周是集中观察窗口。

---

## 三、共同关注的功能方向

**1. A2UI 协议互操作**（跨项目信号最强）
- a2ui：v1.0 规范偏差批量收官（13 条 spec Issue 以 1–2 天周期闭环）
- CopilotKit：#8828 standardUI 与 A2UI 1.0 basic catalog 兼容缺口，官方 43 个示例中 36 个受影响——上层框架已在消费该协议
- 诉求本质：渲染层可替换、组件目录遵循开放协议

**2. LLM 输出容错与可诊断性**
- OpenUI：#1978（注释中一个撇号吞掉整个回复且无报错）、#1980（解析耗时指数增长）、#1967（类型校验回归）
- json-render：#196（畸形行静默丢弃，积压 9 个月）、#420（onInvalid 钩子）、#611（有界修复器）
- 诉求本质：**静默失败不可接受**，解析器必须容忍真实模型输出

**3. Prompt 与组件 Catalog 严格对齐**
- json-render：#588（默认 prompt 诱导编造数据）、#271（全量 catalog 注入的 token 浪费）、#608/#612（catalog 派生 + 分区过滤）
- a2ui：catalog skill 生态（#4830、#3261），面向 AI 编码代理
- 诉求本质：反幻觉 + token 成本双驱动

**4. 会话状态连续性**
- a2ui：#4620 重连/迟到加入状态重建（全库最热，10 条评论、11 天无结论）
- OpenUI：#1989 `@Each` 稳定 item ID（按位置匹配导致状态错位）
- CopilotKit：#8837 chat/threads/memories 跨框架对齐

**5. 生成内容安全与沙箱**
- CopilotKit：v1.93.0 widget sandbox CSP 收紧（**破坏性变更**）、Aikido critical 处置
- json-render：Satori SVG 注入（#547）、tui secret 泄露（#562，3–6 天响应）
- a2ui：URL 安全策略契约（#4102，待审 36 天）

**6. MCP 生态对接**
- CopilotKit：MCP Apps host 迁入 core（#8821，2.0 关键重构）
- OpenUI：#1866 MCP 工具结果 image/audio/resource 返回 null（阻塞 8 天无修复）

---

## 四、差异化定位分析

| 维度 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| **核心定位** | Agent↔UI 协议规范 | 嵌入式对话 UI + 自有 DSL | 轻量 JSON 渲染库 + prompt 生成 | 全栈 Copilot 应用框架 |
| **技术路线** | Spec-first：规范 + 四语言 SDK（Dart/Swift/TS/Python）+ conformance 套件 | OpenUI Lang 解析器 + React/Swift 渲染 + Cloud 服务 | Zod 类型系统 + React 渲染 + 流式解析修复 | 多框架运行时 + MCP Apps + HITL + channels |
| **目标用户** | 需要跨端互操作的平台/企业团队（Bloomberg 已生产采用） | 将生成式 chat 嵌入宿主系统的开发团队 | 重视类型安全与 token 成本的 TypeScript 开发者 | 构建生产级 AI 助手的产品团队 |
| **当前阶段** | v1.0 前收敛期 | 1.x 回归修复期 | 0.x → 生产级跃迁 | v1.93 稳定维护 + 2.0 架构整合 |

四项目实际构成**协议层（a2ui）→ 库层→ 嵌入式框架层→ 产品框架层**的光谱，互补性大于竞争性：CopilotKit 对齐 A2UI 1.0 catalog、Lynx 独立实现 A2UI 渲染器，说明协议层价值正在被上层验证。风险侧差异明显：a2ui 的风险在内部评审吞吐，OpenUI 的风险在上游依赖断裂（LangGraph 事件流退役），json-render 在 peer 依赖锁死，CopilotKit 在 2.0 大重构的稳定性窗口。

---

## 五、社区热度与成熟度

**热度排名（按当日更新量）**：a2ui（72 条）> json-render（48 条）> CopilotKit（38 条）> OpenUI（27 条），四者均处高位。

- **参与广度**：四项目活跃贡献者均达 10 人量级，外部贡献均过半——OpenUI 6 个 Bug 中 4 个当日收到社区修复 PR；json-render 当日关闭 PR 来自 ≥10 位贡献者；CopilotKit 有 Angular 专家 manfredsteyer 深度测试。
- **响应速度**：CopilotKit 最快（#8816 报告→修复关闭 <24h）；json-render 次之（幻觉报告→PR 2 天、安全响应 3–6 天）；a2ui 规范类 1–2 天闭环但 P1 特性讨论 11 天未收敛；OpenUI 社区响应快、维护者合并滞后。
- **成熟度分层**：CopilotKit 产品成熟度最高（稳定发版 + v1/v2 双线同步）；a2ui 规范成熟度最高（spec 债清零 + conformance 对齐）；json-render 处于质量跃迁期（月级积压批量终结）；OpenUI 处于最快迭代期但背负 1.x 回归债。
- **共性瓶颈**：评审带宽。外部贡献增速普遍超过维护吞吐——OpenUI 四个当日修复 PR 零合并、json-render 需人工指定 8 个耦合 PR 的合并顺序，是社区繁荣的“成长烦恼”型风险。

---

## 六、值得关注的趋势信号

1. **协议互操作正在成型（“A2UI 效应”）**：协议定义方收官 v1.0、产品框架对齐其 catalog、独立渲染器跟进——生态分层初步确立。*参考：选型时评估渲染层可替换性与协议开放性；跨项目集成注意协议版本协商陷阱（如 a2ui #4697 v0.9/v1.0 协商失败）。*

2. **静默失败成为第一痛点**：OpenUI 与 json-render 的用户均以“无错误信号”为最尖锐反馈，容错流水线 + 显式诊断正从加分项变为基线能力。*参考：为生成管道引入可观测性与有界修复，勿假设模型输出“纯程序”。*

3. **Prompt 生成生产化**：catalog 派生、移除“发明数据”指令、按需过滤组件，同时开发链路本身 AI 化（a2ui skill 文档、CopilotKit 多 PR 由 Claude Code 辅助生成）。*参考：运行时控幻觉与 token 成本，开发时投资 AI 可读文档。*

4. **安全默认值进入收紧周期**：CopilotKit sandbox CSP 收紧已构成破坏性变更，三项目同期处理安全 Issue。*参考：升级前必查 sandbox/CSP 变更与迁移指引。*

5. **状态连续性需求浮出水面**：断线重连、迟到加入、稳定 item ID，实时多端场景推动“回放式”架构设计。*参考：多端应用提前规划消息回放与状态重建机制。*

6. **MCP 成为集成底座、上游依赖生命周期风险并存**：MCP 兼容质量直接影响体验；同时 LangGraph 事件流退役、zod/tui peer 锁死、Spring EOL 提示——适配层的上游断裂是共同隐患。*参考：评估依赖链的 API 退役时间表，避免被动断裂。*

---

**后续观察重点**：a2ui 下一次发版（Python SDK major + v1.0 文档）、json-render 0.25 的 lahfir 系列合并顺序、OpenUI #1992 是否纳入四个 lang-core 修复、CopilotKit #8825 Angular 生产崩溃的修复与 2.0.0 主 PR（43 天）的收敛节奏。

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报 · 2026-12-16

> 数据窗口：过去 24 小时 | Issues 更新 22 条（新开/活跃 6，关闭 16）| PR 更新 50 条（在途 40，合并/关闭 10）| 新版本发布：0

---

## 1. 今日速览

今日 a2ui 呈现高强度"收尾型"活跃：Issue 关闭与新开比约 **2.7 : 1**（16 关闭 / 6 新增），处于净去积压状态。主导事件是 **v1.0 规范一致性批量收官**——@​gspencergoog 于 12-13/14 集中提交的十余条 spec/blueprint/conformance 偏差 Issue 今日集中关闭，v1.0 的"规范债"基本清零。同时 Python SDK 进入破坏性变更集中期（宏系统无状态化、AST 反序列化 Phase 2），Angular 渲染器持续清理旧代码路径；生态侧收获 Bloomberg 生产背书与 Lynx 渲染器升级 v1.0 两个正面信号。今日无新版本发布，但多枚破坏性变更已合入/在途，下一次发版窗口值得关注。整体判断：**项目健康度高，活跃贡献者约 10 人（含 5+ 外部贡献者），处于版本发布前的收敛阶段**。

---

## 2. 项目进展

### 2.1 v1.0 规范一致性批量收官（今日最大进展）
今日关闭的 16 个 Issue 中，**13 个属于 [v1.0][spec] 偏差系列**，从提交到关闭平均仅 1–2 天，体现维护者对规范质量的强掌控：

- **P1 级（6 条，全部关闭）**：[#4772](https://redirect.github.com/a2ui-project/a2ui/issues/4772) wire 错误契约统一、[#4774](https://redirect.github.com/a2ui-project/a2ui/issues/4774) FunctionCall/Component schema 解耦与深度限制、[#4776](https://redirect.github.com/a2ui-project/a2ui/issues/4776) surface 生命周期语义、[#4779](https://redirect.github.com/a2ui-project/a2ui/issues/4779) CheckRule.message 优先级、[#4782](https://redirect.github.com/a2ui-project/a2ui/issues/4782) agentOnly 函数校验时机、[#4784](https://redirect.github.com/a2ui-project/a2ui/issues/4784) ARIA 映射
- **P2/P3 级（7 条，全部关闭）**：[#4785](https://redirect.github.com/a2ui-project/a2ui/issues/4785)、[#4787](https://redirect.github.com/a2ui-project/a2ui/issues/4787)、[#4789](https://redirect.github.com/a2ui-project/a2ui/issues/4789)、[#4791](https://redirect.github.com/a2ui-project/a2ui/issues/4791)、[#4793](https://redirect.github.com/a2ui-project/a2ui/issues/4793)、[#4794](https://redirect.github.com/a2ui-project/a2ui/issues/4794)、[#4777](https://redirect.github.com/a2ui-project/a2ui/issues/4777)
- 另有历史功能 Issue 关闭：[#3607](https://redirect.github.com/a2ui-project/a2ui/issues/3607)（Python builder returnType 兼容性校验，10 月提出）、[#2434](https://redirect.github.com/a2ui-project/a2ui/issues/2434)（渲染组件回溯 A2UI Component，8 月提出）

**意义**：协议文档、JSON Schema、模块 blueprint 与 conformance 套件四方对齐基本完成，为 v1.0 稳定发布扫清了规范层面的障碍。

### 2.2 今日合并/关闭的 PR（共 10 个，数据可见 3 个）
- [#4567](https://redirect.github.com/a2ui-project/a2ui/pull/4567) **[breaking-change]** Python builder 自动 stamped v1.0 catalog ID——经 13 天审查后关闭，多 catalog 混排场景的 builder 生成语义落地
- [#4829](https://redirect.github.com/a2ui-project/a2ui/pull/4829) catalog skill 生成器——当日开合，由升级版 [#4830](https://redirect.github.com/a2ui-project/a2ui/pull/4830) 接替
- [#4736](https://redirect.github.com/a2ui-project/a2ui/pull/4736) Bloomberg 引言上线 "Built with A2UI" 页面（外部贡献）

### 2.3 今日新开的关键 PR
- [#4831](https://redirect.github.com/a2ui-project/a2ui/pull/4831) **[breaking-change]** `fix(dart/a2ui_core)!`：`forCatalogIds` 默认协议版本从 v0.9 改为 v1.0（对应 Issue [#4697](https://redirect.github.com/a2ui-project/a2ui/issues/4697)）
- [#4830](https://redirect.github.com/a2ui-project/a2ui/pull/4830) Foundation catalog 与 skill 同步至 `v1.0.0-alpha.12`
- [#4819](https://redirect.github.com/a2ui-project/a2ui/pull/4819) Typesafe Builder API Phase 2：双向 AST 反序列化（属于 #2524 系列）

### 2.4 在途大型 PR（今日仍有更新）
- [#4102](https://redirect.github.com/a2ui-project/a2ui/pull/4102) URL 安全策略契约 + 基础 catalog 标注 + conformance 套件（已 36 天）
- [#4824](https://redirect.github.com/a2ui-project/a2ui/pull/4824) **[breaking-change]** Python MacroExpander 无状态化
- [#4802](https://redirect.github.com/a2ui-project/a2ui/pull/4802) 四语言 SDK（Dart/Swift/TS/Python）出站 RendererAction 发射可选 `catalogId`
- Angular 现代化系列：[#4814](https://redirect.github.com/a2ui-project/a2ui/pull/4814)、[#4734](https://redirect.github.com/a2ui-project/a2ui/pull/4734)、[#4721](https://redirect.github.com/a2ui-project/a2ui/pull/4721)、[#4724](https://redirect.github.com/a2ui-project/a2ui/pull/4724)

**整体推进评估**：规范层基本收官；SDK 层（Python/Dart/Angular）处于破坏性变更集中期，功能集趋于完整；工具链与社区文档（skills、triage、nightly CI）同步演进。项目正逼近下一个发布节点，但 40 个待合并 PR 的审查吞吐是当前主要瓶颈。

---

## 3. 社区热点

| 热点 | 热度 | 分析 |
|---|---|---|
| [#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620) 渲染器重连/迟到加入时重建 `RendererState` 的 API 请求 | **10 条评论，全库最活跃** | P1 特性请求，由 @​mogera551 提出。直指生产核心场景：断线重连、迟到加入的渲染端需要 agent 回放消息以重建 surface 状态。11 天 10 条评论说明核心团队与社区正在深入设计讨论，是当前最有可能塑造下一版本架构的需求。 |
| [#4716](https://redirect.github.com/a2ui-project/a2ui/pull/4716) Lynx 渲染器升级 A2UI v1.0 文档 | 外部生态贡献 | @​gaoachao（Lynx/字节生态）更新：Lynx 渲染器已在 `@lynx-js/genui@0.8.0` 切换 v1.0，GenUI Playground 支持源码与消息对比。反映社区渲染器对 v1.0 的跟进速度。 |
| [#4736](https://redirect.github.com/a2ui-project/a2ui/pull/4736) Bloomberg 生产背书 | 今日落地 | Bloomberg（Market Applications 工程经理 Yan Meng）批准的引言上线官网，是重量级生产采用信号。 |
| [#2434](https://redirect.github.com/a2ui-project/a2ui/issues/2434) 渲染组件可回溯 A2UI Component | 开放近 4 个月后关闭 | 来自 A2UI Composer（可视化编辑器）作者 @​jgindin，反映工具链生态对"渲染层 ↔ 数据层"可追溯性的刚需，关闭意味着已有结论或落地。 |
| [#4567](https://redirect.github.com/a2ui-project/a2ui/pull/4567)（PR） | 13 天审查周期 | 破坏性变更的长周期评审本身即是社区关注点的体现。 |

---

## 4. Bug 与稳定性

### 仍开放（按严重程度）

| 级别 | 问题 | 状态 |
|---|---|---|
| P1 | [#4766](https://redirect.github.com/a2ui-project/a2ui/issues/4766) Python macros 跨消息 auto-ID 冲突（同 surface 上两条消息的组件可能 ID 撞车） | 无直接修复 PR；相关重构 [#4824](https://redirect.github.com/a2ui-project/a2ui/pull/4824)/[#4528](https://redirect.github.com/a2ui-project/a2ui/pull/4528) 在途，建议确认是否覆盖 |
| P2 | [#4697](https://redirect.github.com/a2ui-project/a2ui/issues/4697) Dart `forCatalogIds` 默认 v0.9 导致 v1.0 catalog 协商失败 | ✅ **修复 PR [#4831](https://redirect.github.com/a2ui-project/a2ui/pull/4831) 今日提交** |
| P2 | [#4788](https://redirect.github.com/a2ui-project/a2ui/issues/4788) `formatString` null 参数解析及校验期/求值期错误混淆 | 尚无修复 PR |
| P2 | [#4399](https://redirect.github.com/a2ui-project/a2ui/pull/4399)（PR）web_core Zod `maxItems` 失败后仍全量解析数组，超长数组引发性能问题 | 修复 PR 待合并（22 天） |
| P2 | [#4724](https://redirect.github.com/a2ui-project/a2ui/pull/4724)（PR）Angular `MarkdownRenderer` 全局单例导致并发 surface 互相覆盖 | 修复 PR 待合并 |

### 今日关闭（已修复/对齐）
- **P1**：[#4763](https://redirect.github.com/a2ui-project/a2ui/issues/4763) DataModel 对 >4300 位数字数组索引抛 `ValueError`（非受控 JSON Pointer 路径的健壮性）
- **P1 规范类 ×6**：#4772 / #4774 / #4776 / #4779 / #4782 / #4784（见第 2.1 节）
- **P2/P3 规范类 ×7**：#4785 / #4787 / #4789 / #4791 / #4793 / #4794 / #4777

**稳定性小结**：今日无崩溃/回归类新报告；关闭的 16 个 Issue 中 15 个带 `type: bug` 标签，缺陷清偿速率显著。剩余开放 Bug 中，#4766（P1）是唯一无明确修复路径的高优先级项，建议维护者优先排期。

---

## 5. 功能请求与路线图信号

| 信号 | 相关 Issue/PR | 路线图判断 |
|---|---|---|
| 渲染器重连/迟到加入的状态重建 API | [#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620)（P1，10 评论） | 生产刚需 + 活跃讨论，**最有可能进入下一版本的核心特性** |
| Typesafe Builder API Phase 2（双向反序列化） | [#4819](https://redirect.github.com/a2ui-project/a2ui/pull/4819)、[#4660](https://redirect.github.com/a2ui-project/a2ui/pull/4660)、#2524/#2571 | PR 与 blueprint 文档同步推进，落地概率高 |
| URL 安全策略契约 + conformance | [#4102](https://redirect.github.com/a2ui-project/a2ui/pull/4102)（#4045） | 大型跨 SDK 契约，等待审查 36 天，需维护者优先排期 |
| 多 catalog ID 语义补全 | [#4802](https://redirect.github.com/a2ui-project/a2ui/pull/4802)、[#4567](https://redirect.github.com/a2ui-project/a2ui/pull/4567) | v1.0 多 catalog 能力的收尾工作，接近完成 |
| 面向 AI 编码代理的 catalog skill 生态 | [#4830](https://redirect.github.com/a2ui-project/a2ui/pull/4830)、[#3261](https://redirect.github.com/a2ui-project/a2ui/pull/3261) | "skill 化"策略（Foundation Catalog skill、Dart 语言版本指南）显示项目在积极经营 AI 辅助开发体验 |
| Angular 全面转向 Universal Web Components | [#4814](https://redirect.github.com/a2ui-project/a2ui/pull/4814)、[#4734](https://redirect.github.com/a2ui-project/a2ui/pull/4734) | 移除 legacy 双模式，预示 `@a2ui/angular` 下一个 major |
| 工程基建 | [#3754](https://redirect.github.com/a2ui-project/a2ui/pull/3754)（夜间 CI + 失败自动开 Issue）、[#4739](https://redirect.github.com/a2ui-project/a2ui/pull/4739)（triage UI） | 维护流程自动化投入持续 |

**版本信号汇总**：Python SDK（#4528 + #4824 + #4567 + #4819 四连破坏性变更）与 Dart core（#4831）均在堆积 major 级变更，规范层已就绪——**下一个发版大概率是 Python SDK 的 major + 规范 v1.0.x 文档修订**。

---

## 6. 用户反馈摘要

**核心痛点**
- **会话恢复与多端同步**：[#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620) 反映真实生产场景——渲染端断线重连或迟到加入时无从重建 surface 状态，用户需要"回放式"消息重建 API。
- **生产并发正确性**：[#4724](https://redirect.github.com/a2ui-project/a2ui/pull/4724) 报告并发 surface 的 `MarkdownRenderer` 单例互相覆盖，说明已有多 surface 并行使用的真实负载。
- **工具链可追溯性**：[#2434](https://redirect.github.com/a2ui-project/a2ui/issues/2434) 中 Composer 作者无法从渲染组件反向定位 A2UI 组件，制约可视化编辑能力。
- **AI 辅助开发的版本陷阱**：[#3261](https://redirect.github.com/a2ui-project/a2ui/pull/3261) 指出 AI 助手对 Dart 新语法（3.8/3.10/3.13 特性）频繁误判，项目以 skill 文档形式主动解决。
- **解析性能**：[#4399](https://redirect.github.com/a2ui-project/a2ui/pull/4399) 的 Zod `maxItems` 全量解析问题在超长数组场景造成性能退化。

**正面信号**
- Bloomberg 生产环境背书（[#4736](https://redirect.github.com/a2ui-project/a2ui/pull/4736)）与 Lynx 社区渲染器跟进 v1.0（[#4716](https://redirect.github.com/a2ui-project/a2ui/pull/4716)），生态成熟度双确认。
- 外部贡献者（@​gaoachao、@​josemontespg、@​pierreespitia、@​mogera551、@​abdallahshaban557）持续输出高质量 PR/Issue，社区参与结构健康。
- Issue 模板执行规范（搜索确认、复现信息完整），报告质量普遍较高，降低维护成本。

---

## 7. 待处理积压

> 提醒维护者关注以下在途时间较长的项目（按等待时长排序，均至今日仍有活动，非失联状态）：

| 编号 | 类型 | 已等待 | 说明 | 建议 |
|---|---|---|---|---|
| [#3261](https://redirect.github.com/a2ui-project/a2ui/pull/3261) | PR | **61 天** | Dart 语言版本与验证指南 skill | 长期未合，建议明确评审结论 |
| [#3754](https://redirect.github.com/a2ui-project/a2ui/pull/3754) | PR | **48 天** | 夜间 CI + 失败自动开 Issue | 基建收益高，宜尽快落地 |
| [#4102](https://redirect.github.com/a2ui-project/a2ui/pull/4102) | PR | **36 天** | URL 安全策略契约（含 conformance） | 大型契约变更，需专项评审排期 |
| [#4183](https://redirect.github.com/a2ui-project/a2ui/issues/4183) | Issue | **34 天** | P1 示例集审查，checklist 未完成项（genui 等清理） | v1.0 后示例质量直接影响开发者上手 |
| [#4399](https://redirect.github.com/a2ui-project/a2ui/pull/4399) | PR | 22 天 | web_core maxItems 性能修复 | 外部贡献者修复，避免流失 |
| [#4528](https://redirect.github.com/a2ui-project/a2ui/pull/4528) | PR | 14 天 | **[breaking-change]** Python macros 错误抛出策略 | 与 #4824 存在耦合，建议统一评审 |
| [#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620) | Issue | 11 天 | P1 重连状态重建，10 条评论仍在讨论 | 讨论活跃但 11 天无结论落地，建议尽快收敛设计决策 |
| [#4660](https://redirect.github.com/a2ui-project/a2ui/pull/4660) | PR | 8 天 | Typesafe Builder blueprint 文档 | 与 #4819 配套，宜同步推进 |

---

**结语**：今日数据描绘出一个处于"发布前收敛期"的健康项目——规范债快速清偿、破坏性变更有序堆积、外部生态（Bloomberg/Lynx）持续输血。**两项风险值得跟踪**：① 40 个待合并 PR 的审查吞吐能力；② #4620（P1）这一生产核心诉求尚未形成落地结论。建议下期日报重点关注下一次 release 的内容构成。

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目日报 · 2026-12-16

> 数据窗口：过去 24 小时 | 仓库：[thesysdev/openui](https://github.com/thesysdev/openui)
> 统计：Issue 更新 10 条（新增/活跃 10，关闭 0）· PR 更新 17 条（待合并 12，已合并/关闭 5）· 新版本发布 0

---

## 一、今日速览

过去 24 小时项目活跃度处于高位：10 条 Issue 活跃、17 条 PR 更新、5 条 PR 收尾，且**外部社区贡献者贡献了至少 6 个功能/修复 PR**，参与广度是今日最大亮点。焦点集中在 **lang-core 解析器**——24 小时内 4 个回归类 Bug（[#1978](https://redirect.github.com/thesysdev/openui/issues/1978)、[#1980](https://redirect.github.com/thesysdev/openui/issues/1980)、[#1967](https://redirect.github.com/thesysdev/openui/issues/1967)、[#1968](https://redirect.github.com/thesysdev/openui/issues/1968)）集中曝光，每个均在当天收到社区提交的修复 PR，但**尚无一例完成合并**。与此同时，changesets 机器人开启了版本打包 PR [#1992](https://redirect.github.com/thesysdev/openui/pull/1992)，下一个小版本已在准备中，需关注上述修复能否赶上发版窗口。另一条高权重信号：LangChain 官方成员就 LangGraph 事件流退役发出迁移提醒（[#1981](https://redirect.github.com/thesysdev/openui/issues/1981)），属于时间敏感的生态兼容事项。**Issue 关闭数为 0，修复产出速度暂时落后于新增速度。**

---

## 二、项目进展

*（今日无新版本发布，本节省略；发版信号见下方 [#1992](https://redirect.github.com/thesysdev/openui/pull/1992)）*

### 已合并/关闭的 PR（5 条）

| PR | 内容 | 影响 |
|---|---|---|
| [#1994](https://redirect.github.com/thesysdev/openui/pull/1994) | docs: Gemini 4 Neon 仪表盘默认 `reasoningEffort: "low"` | 示例/文档优化，当日提交当日关闭 |
| [#1993](https://redirect.github.com/thesysdev/openui/pull/1993) | docs(cloud): Reliability 配置提示新增 verify 步骤 | 文档完善，当日提交当日关闭 |
| [#1986](https://redirect.github.com/thesysdev/openui/pull/1986) | templates+cli: 引导编码代理自行运行 `generate-api-key` | 改善 AI 编码代理脚手架体验 |
| [#1987](https://redirect.github.com/thesysdev/openui/pull/1987) | cli: 同主题补充修复（代理确认 key 为空仍交付用户的问题） | 与 #1986 同主题、同日关闭 |
| [#1932](https://github.com/thesysdev/openui/issues) — [PR #1932](https://redirect.github.com/thesysdev/openui/pull/1932) | chore: 模板/示例依赖刷新 | 被同日新开的 [#1988](https://redirect.github.com/thesysdev/openui/pull/1988) 取代后关闭 |

> 注：当前数据无法严格区分"合并"与"关闭"，其中 #1932 可确认是被新 PR 替代；#1986/#1987 主题高度重叠，疑似迭代或互补关系。整体看，今日收尾集中在**文档与 CLI 体验**，周转速度很快（两条 docs PR 当日闭环）。

### 推进中的关键 PR（12 条待合并，择要）

- **Swift 架构大重构**：[#1985](https://redirect.github.com/thesysdev/openui/pull/1985)（对应 Issue [#1984](https://redirect.github.com/thesysdev/openui/issues/1984)）将 app-only 产品（实时聊天视图与交互控件）从渲染器中拆出，新增同步快照与宿主端按钮处理，使 WidgetKit 扩展进程可用——Swift 生态的关键一步。
- **四个 lang-core/react-ui 回归修复待评审**：[#1990](https://redirect.github.com/thesysdev/openui/pull/1990)、[#1991](https://redirect.github.com/thesysdev/openui/pull/1991)、[#1983](https://redirect.github.com/thesysdev/openui/pull/1983)、[#1979](https://redirect.github.com/thesysdev/openui/pull/1979)。
- **UX 改进**：[#1982](https://redirect.github.com/thesysdev/openui/pull/1982) `artifactAutoOpen` 改为工具调用一开始即打开面板并展示 pending 状态，慢工具（如仪表盘构建）期间不再长时间无反馈。
- **兼容性修复**：[#1974](https://redirect.github.com/thesysdev/openui/pull/1974) 修复 spec 的 `promptOptions` 被错误写入 `chatLibrary` 导致 Cloud 返回 400 的问题。
- **长线功能持续活跃**：[#1730](https://redirect.github.com/thesysdev/openui/pull/1730)（`toolChoice: "none"` 单请求构建仪表盘，第 20 天）、[#1953](https://redirect.github.com/thesysdev/openui/pull/1953)（Intelligent UI QA 修复）、[#1848](https://redirect.github.com/thesysdev/openui/pull/1848)（Observability 文档重建，第 10 天）。
- **发版信号**：[#1992](https://redirect.github.com/thesysdev/openui/pull/1992) 版本打包 PR 今日由 changesets 机器人开启，合并后自动发布到 npm。

### 进展评估

今日净推进：5 条 PR 闭环 + 4 个 Bug 已有对应修复方案 + Swift 大重构成形 + 发版流程启动，**前进速度可观**。当前瓶颈在**评审带宽**：12 条待合并 PR 中多数来自外部贡献者，若 4 个 lang-core 修复赶不上 #1992 的发版窗口，相关回归将延续到下个版本。

---

## 三、社区热点

**1. [#1968](https://redirect.github.com/thesysdev/openui/issues/1968) — MarkDownRenderer 不渲染 GFM（4 评论，今日最热 Issue）**
`MarkDownRenderer` 只按 CommonMark 解析，GFM 表格、`~~删除线~~`、裸链接均显示为纯文本，而 `TextContent` 却能正确渲染——同一份内容两个组件行为不一致，是用户讨论的核心矛盾。社区成员 Soumo444 当天提交修复 [#1979](https://redirect.github.com/thesysdev/openui/pull/1979)（补充 `remark-gfm` 插件即可，组件本身已具备 table 映射）。**诉求本质：组件间渲染行为一致性。**

**2. [#1866](https://redirect.github.com/thesysdev/openui/issues/1866) — extractToolResult 处理错误（4 评论，持续 8 天）**
MCP 工具返回 `image`/`audio`/`resource` 块时结果为 `null`，多个 text 块被无分隔符拼接。该 Issue 自 12-08 讨论至今仍无修复 PR，是 MCP 集成用户的实际阻塞点。**诉求本质：对 MCP 规范的完整遵循。**

**3. [#1981](https://redirect.github.com/thesysdev/openui/issues/1981) — LangGraph 事件流退役（0 评论，权重最高）**
来自 LangChain 官方的主动通报：`@openuidev/langchain` 建立在即将移除的 "protocol v2" 事件流之上，建议迁移至 `runs/stream` 端点 + stream modes。评论数为 0 但战略权重最高——上游一旦移除，该适配层将整体失效。**诉求本质：生态依赖的主动维护与升级。**

**4. [#390](https://redirect.github.com/thesysdev/openui/issues/390) — 宿主注册格式化函数（约 9 个月前的需求，昨日再度活跃）**
2026-03 提出的 enhancement 昨日出现更新，说明"生成式 UI 可安全调用宿主提供的格式化函数"仍是持续的长尾需求。

---

## 四、Bug 与稳定性

今日报告的 Bug 按严重程度排列（数据：10 条 Issue 中 6 条为 bug）：

| 级别 | Issue | 问题 | 修复 PR |
|---|---|---|---|
| 🔴 高 | [#1980](https://redirect.github.com/thesysdev/openui/issues/1980) | lang-core 1.3.0 解析器在存在未解析/循环引用时对共享语句反复展开，**解析时间与堆内存随源码规模指数增长**（挂起/OOM 风险） | [#1990](https://redirect.github.com/thesysdev/openui/pull/1990) ✅ 待评审 |
| 🔴 高 | [#1978](https://redirect.github.com/thesysdev/openui/issues/1978) | 模型注释中的**一个撇号或开放括号即吞掉整个后续回复，且无任何报错**；模型输出普遍含此类自然语言注释，触发概率极高 | [#1991](https://redirect.github.com/thesysdev/openui/pull/1991) ⚠️ 仅覆盖已报告模式，非通用容错 |
| 🟠 中 | [#1967](https://redirect.github.com/thesysdev/openui/issues/1967) | 1.x 回归：`(number \| null)[]` 等联合类型数组不再校验元素，字符串/组件混入不再报 `type-mismatch` | [#1983](https://redirect.github.com/thesysdev/openui/pull/1983) ✅ 待评审 |
| 🟠 中 | [#1866](https://redirect.github.com/thesysdev/openui/issues/1866) | MCP 工具结果中 image/audio/resource 返回 `null`，text 块无分隔符拼接 | 暂无 ⚠️ 已 8 天 |
| 🟠 中 | [#1981](https://redirect.github.com/thesysdev/openui/issues/1981) | `@openuidev/langchain` 依赖即将被上游移除的事件流 API（未来整体失效） | 暂无 ⚠️ 时间敏感 |
| 🟡 低 | [#1968](https://redirect.github.com/thesysdev/openui/issues/1968) | GFM 表格/删除线/裸链接渲染为纯文本（影响面广但属展示层） | [#1979](https://redirect.github.com/thesysdev/openui/pull/1979) ✅ 待评审 |

**趋势判断**：lang-core 1.x 系列连续暴露解析器回归（类型校验、注释容错、循环引用性能），提示 1.x 大版本改造后需要一轮集中的回归测试。积极面：6 个 Bug 中 4 个当天即有社区修复 PR，响应链条健康，**卡点仅在合并评审**。

---

## 五、功能请求与路线图信号

结合今日 Issue 与在途 PR，可识别以下路线图信号：

- **Swift/WidgetKit 方向（最接近落地）**：[#1984](https://redirect.github.com/thesysdev/openui/issues/1984) 与实现 PR [#1985](https://redirect.github.com/thesysdev/openui/pull/1985) 同日出现——app-only 产品拆分、同步快照、宿主端按钮处理，直击 WidgetKit 跨进程场景刚需，**大概率随下个版本发布**。
- **单请求仪表盘构建**：[#1730](https://redirect.github.com/thesysdev/openui/pull/1730)（`toolChoice: "none"`）已进入第 20 天评审期，纳入下版本概率高。
- **新语言能力需求**：[#1995](https://redirect.github.com/thesysdev/openui/issues/1995) 内置 Timer 语句（如"30 秒无操作自动关闭的清单卡片"）——OpenUI Lang 从静态布局走向时间驱动/有状态 UI 的信号，尚无实现；[#1989](https://redirect.github.com/thesysdev/openui/issues/1989) `@Each` 稳定 item ID（Swift 渲染器按位置匹配导致状态错位），与 Swift 系列工作主题一致，有望跟进。
- **长尾需求**：[#390](https://redirect.github.com/thesysdev/openui/issues/390) 宿主注册格式化函数，约 9 个月持续有回声，建议纳入 roadmap 明确表态。
- **版本窗口提醒**：[#1992](https://redirect.github.com/thesysdev/openui/pull/1992) 发版 PR 已开启，**4 个 lang-core 修复是否被包含将直接决定下个版本的稳定性口碑**。

---

## 六、用户反馈摘要

从 Issue 描述与讨论中提炼的真实用户痛点：

- **静默失败是最大痛点**：[#1978](https://redirect.github.com/thesysdev/openui/issues/1978) 的表述极具代表性——"整个回复消失且没有任何错误提示"。用户不苛求完美，但要求失败可诊断。
- **解析器必须容忍真实模型输出**：多个 Issue 印证模型常在程序行间插入自然语言注释（"I'll check the records first."），语言规范假设"纯程序输出"在真实场景不成立。
- **升级遭遇回归**：用户 shtefcs 连续对比 1.x 前后的行为差异（[#1967](https://redirect.github.com/thesysdev/openui/issues/1967)、[#1968](https://redirect.github.com/thesysdev/openui/issues/1968)），表明存在**生产环境升级用户**，依赖既有的类型校验与渲染行为。
- **嵌入式场景的边界需求上升**：MCP 工具集成（[#1866](https://redirect.github.com/thesysdev/openui/issues/1866)）、LangGraph 流式（[#1981](https://redirect.github.com/thesysdev/openui/issues/1981)）、WidgetKit 跨进程按钮（[#1984](https://redirect.github.com/thesysdev/openui/issues/1984)）——用户正把 OpenUI 嵌入更大的系统，对规范遵循与进程边界的要求在提高。
- **规模化性能**：[#1980](https://redirect.github.com/thesysdev/openui/issues/1980) 显示大源码场景下的性能塌陷，且由普通用户而非内部基准测试发现。

---

## 七、待处理积压

以下事项建议维护者优先关注：

| 事项 | 状态 | 建议 |
|---|---|---|
| [#1866](https://redirect.github.com/thesysdev/openui/issues/1866) MCP 工具结果处理 | 开放 8 天、4 评论、无修复 PR | MCP 用户实际受阻，建议排期修复或回应 |
| [#1981](https://redirect.github.com/thesysdev/openui/issues/1981) LangGraph 事件流退役 | 上游移除倒计时 | 建议尽快立项迁移至 `runs/stream`，避免被动断裂 |
| [#390](https://redirect.github.com/thesysdev/openui/issues/390) 格式化函数注册 | 2026-03-25 提出至今约 **9 个月** | 长尾需求持续活跃，建议纳入 roadmap 讨论 |
| [PR #1730](https://redirect.github.com/thesysdev/openui/pull/1730) toolChoice none | 开放 **20 天** | 大型功能评审周期偏长，注意与 #1992 发版的取舍 |
| [PR #1848](https://redirect.github.com/thesysdev/openui/pull/1848) Observability 文档 | 开放 10 天，栈式依赖 #1839 | 注意栈式 PR 链路阻塞 |
| [#1991](https://redirect.github.com/thesysdev/openui/pull/1991) 注释容错修复 | 仅覆盖已报告模式 | 合并后建议扩展为通用容错方案 |

**健康度速记**：活跃度 **高**（24h 27 条更新）；外部贡献 **强**（Bug 报告→社区修复 PR 当天响应率 4/10）；评审吞吐 **偏紧**（12 条待合并、0 条 Issue 关闭）；风险点集中在 **lang-core 回归集中、上游 API 退役、发版窗口与修复节奏的错配**。

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render 项目动态日报

**仓库**：[vercel-labs/json-render](https://github.com/vercel-labs/json-render) ｜ **日期**：2026-12-16

---

## 一、今日速览

- 过去 24 小时项目呈**高度活跃**状态：PR 更新 39 条（待合并 15、已合并/关闭 24），Issue 更新 9 条（活跃 6、关闭 3），无新版本发布，且**今日无全新创建的 Issue**（9 条均为历史 Issue 的更新）。
- 贡献者 lahfir 单日密集提交 **7 个系统性 PR（#607–#615）**，集中攻克 zod 4 适配、prompt 幻觉、流式诊断、类型推断等多个积压数月的问题，是今日最大事件。
- 24 个 PR 被批量合并/关闭，其中包含多个可追溯至 2026 年 1 月的社区 PR，呈现明显的**积压清理**特征，疑似为下一版本发布做准备。
- **活跃度评级：非常高**（PR 活动量显著高于常态）；**健康度：良好**，但 15 个待合并 PR 已形成审查压力，需关注 review 吞吐能力。

## 二、版本发布

本日无新版本发布（最新版本仍为 0.24.0 系列）。鉴于今日已合入大量修复且待审系列 PR 含依赖结构调整（zod peerDependency 化），预计 [0.25.x](https://github.com/vercel-labs/json-render/releases) 版本正在酝酿，建议持续关注。

## 三、项目进展

> 注：GitHub 的 closed 状态不区分"合并"与"关闭退回"。其中 [#491](https://redirect.github.com/vercel-labs/json-render/pull/491)、[#581](https://redirect.github.com/vercel-labs/json-render/pull/581) 等关联 Issue 同日关闭，可高度确信为实际合并；1 月份的陈旧 PR 合并与否建议人工核实。

**已合并/关闭的 PR（24 个，以下为有详情的 12 个）**

| 主线 | PR | 内容 |
|---|---|---|
| 开发体验 | [#491](https://redirect.github.com/vercel-labs/json-render/pull/491) | dev 任务并发上限 50→64（Turbo 2.9.7 要求 ≥56），解决"项目跑不起来"问题，8.5 个月老 Issue [#258](https://redirect.github.com/vercel-labs/json-render/issues/258) 同日关闭 |
| 安全 | [#547](https://redirect.github.com/vercel-labs/json-render/pull/547) | 升级 Satori ≥0.33.5，修复 SVG 输出未转义注入漏洞 |
| 安全 | [#581](https://redirect.github.com/vercel-labs/json-render/pull/581) | tui peer range 升至 `>=0.3.0 <0.6.0`，修复 [#562](https://redirect.github.com/vercel-labs/json-render/issues/562) 的快照 secret 泄露 |
| 校验正确性 | [#587](https://redirect.github.com/vercel-labs/json-render/pull/587) | `repeat: null` 不再抛 TypeError 崩溃，改为 validateSpec 报告 |
| 校验正确性 | [#546](https://redirect.github.com/vercel-labs/json-render/pull/546) | JSON Pointer 按 RFC 6901 转义 `~0`/`~1` |
| 长期积压清理 | [#50](https://redirect.github.com/vercel-labs/json-render/pull/50)、[#52](https://redirect.github.com/vercel-labs/json-render/pull/52)、[#214](https://redirect.github.com/vercel-labs/json-render/pull/214)、[#215](https://redirect.github.com/vercel-labs/json-render/pull/215)、[#306](https://redirect.github.com/vercel-labs/json-render/pull/306)、[#348](https://redirect.github.com/vercel-labs/json-render/pull/348)、[#349](https://redirect.github.com/vercel-labs/json-render/pull/349) | 1–9 月积压的社区 PR：validation 触发修复与文档、between/lengthBetween 校验、numeric 拒绝 `"123abc"`、date-only 时区偏移、visibility 数字字符串比较等 |

**新增待合并 PR（8 个，lahfir 系列）**

- [#607](https://redirect.github.com/vercel-labs/json-render/pull/607) — zod 改为纯 peerDependency，解决双安装类型冲突（对应 [#297](https://redirect.github.com/vercel-labs/json-render/issues/297)）
- [#612](https://redirect.github.com/vercel-labs/json-render/pull/612) — 移除 invented-data 规则，prompt 示例从 catalog 派生（对应 [#588](https://redirect.github.com/vercel-labs/json-render/issues/588)）
- [#608](https://redirect.github.com/vercel-labs/json-render/pull/608) — generatePrompt 重构为命名分区 + 组件/分区过滤（对应 [#271](https://redirect.github.com/vercel-labs/json-render/issues/271)）
- [#609](https://redirect.github.com/vercel-labs/json-render/pull/609) — SpecStream 显式行结果、patch 校验、统一诊断（对应 [#196](https://redirect.github.com/vercel-labs/json-render/issues/196)、[#420](https://redirect.github.com/vercel-labs/json-render/issues/420)）
- [#611](https://redirect.github.com/vercel-labs/json-render/pull/611) — 尾部多余 `}`/`]` 的有界修复（≤8 字符）
- [#614](https://redirect.github.com/vercel-labs/json-render/pull/614) — 流式 state 路径级不可变快照（修复 repeat 列表在流结束前为空）
- [#615](https://redirect.github.com/vercel-labs/json-render/pull/615) — 保留 catalog 键字面量类型 + Zod 4 `def.values` 适配
- [#593](https://redirect.github.com/vercel-labs/json-render/pull/593) — DynamicValueSchema 与 resolveActionParam 表达式对齐

**进展评估**：今日在「LLM 输出健壮性」「prompt 质量与成本」「依赖现代化」三条主线均有实质推进；Issue 库净减少 3 个（关闭 3、新增 0）。若 lahfir 系列通过审查，将一次性终结 5 个存在 1–9 个月的 Issue，项目成熟度预计上一个台阶。

## 四、社区热点

1. **[#588](https://redirect.github.com/vercel-labs/json-render/issues/588)（评论 2，今日持续活跃）** — catalog.prompt() 默认规则硬编码 Card/Select/loadCities 等未注册示例，并指示模型"发明真实感数据"。用户核心诉求：**prompt 生成必须与实际 catalog 严格对齐，杜绝幻觉**。48 小时内即出现 [#612](https://redirect.github.com/vercel-labs/json-render/pull/612)/[#608](https://redirect.github.com/vercel-labs/json-render/pull/608) 两个响应 PR，反馈→修复闭环形成迅速。
2. **[#258](https://redirect.github.com/vercel-labs/json-render/issues/258)（评论 4，Issue 中讨论最多，今日关闭）** — 标题"How is anyone able to run this project?"是社区对 onboarding 的最尖锐反馈，历经 8.5 个月随 [#491](https://redirect.github.com/vercel-labs/json-render/pull/491) 关闭，暴露 monorepo 构建文档长期缺口。
3. **lahfir PR 系列（#607–#615）** — 今日更新最密集的一组变更，横跨依赖、类型、流解析、prompt 四大领域。
4. **[#562](https://redirect.github.com/vercel-labs/json-render/issues/562)** — tui secret 泄露：12-10 报告 → 12-13 修复 PR → 今日关闭，**3–6 天完成安全响应**，为正面样本。

## 五、Bug 与稳定性

| 严重度 | 状态 | 问题 | 关联修复 |
|---|---|---|---|
| 高（安全） | **已修复**（PR 已关闭） | [#562](https://redirect.github.com/vercel-labs/json-render/issues/562)：tui ^0.2.1 在 `snapshot.screen` 明文输出 `agent: "secret"`，peer range 锁死泄露版本 | [#581](https://redirect.github.com/vercel-labs/json-render/pull/581) |
| 高（幻觉/正确性） | **修复待审** | [#588](https://redirect.github.com/vercel-labs/json-render/issues/588)：默认 prompt 诱导编造数据、引用 catalog 外组件 | [#612](https://redirect.github.com/vercel-labs/json-render/pull/612)、[#608](https://redirect.github.com/vercel-labs/json-render/pull/608) |
| 中（兼容性） | **修复待审** | [#297](https://redirect.github.com/vercel-labs/json-render/issues/297)：zod 4.4+ 被 `_zod.version.minor` 类型检查阻断（双安装冲突） | [#607](https://redirect.github.com/vercel-labs/json-render/pull/607)、[#615](https://redirect.github.com/vercel-labs/json-render/pull/615) |
| 中（数据静默丢失） | **修复待审** | [#196](https://redirect.github.com/vercel-labs/json-render/issues/196)：parseSpecStreamLine 静默丢弃畸形 JSON 行（3 月起） | [#609](https://redirect.github.com/vercel-labs/json-render/pull/609)、[#611](https://redirect.github.com/vercel-labs/json-render/pull/611) |
| 中（崩溃） | **已修复** | `repeat: null` 使 validateSpec 抛 TypeError | [#587](https://redirect.github.com/vercel-labs/json-render/pull/587) |
| 中（构建） | **今日关闭** | [#573](https://redirect.github.com/vercel-labs/json-render/issues/573)：tui 在 scriptc 0.5.2 下无法构建（关联修复未在数据中体现，建议核实是否随 #581 的 tui 0.5.0 适配解决） | 待确认 |
| 中（构建） | **已修复** | [#258](https://redirect.github.com/vercel-labs/json-render/issues/258)：dev 任务超 Turbo 并发上限致无法启动 | [#491](https://redirect.github.com/vercel-labs/json-render/pull/491) |
| 低（边界） | **已修复** | numeric 接受 `"123abc"`、date-only 时区偏移、visibility 数字字符串比较、JSON Pointer 未转义 | [#306](https://redirect.github.com/vercel-labs/json-render/pull/306)、[#348](https://redirect.github.com/vercel-labs/json-render/pull/348)、[#349](https://redirect.github.com/vercel-labs/json-render/pull/349)、[#546](https://redirect.github.com/vercel-labs/json-render/pull/546) |

**新增回归：无。** 今日 0 个新开 Bug，稳定性风险主要集中待审 PR 落地速度。

## 六、功能请求与路线图信号

| 需求 | 提出时间 | 对应 PR | 进入下一版本概率 |
|---|---|---|---|
| [#271](https://redirect.github.com/vercel-labs/json-render/issues/271) PromptOptions 组件过滤（省 token） | 4 月 | [#608](https://redirect.github.com/vercel-labs/json-render/pull/608) 直接实现 | 高 |
| [#420](https://redirect.github.com/vercel-labs/json-render/issues/420) onInvalid 钩子 | 10 月 | [#609](https://redirect.github.com/vercel-labs/json-render/pull/609)（以显式行结果 + 统一诊断的超集形式实现） | 高 |
| [#196](https://redirect.github.com/vercel-labs/json-render/issues/196) 畸形行恢复机制 | 3 月 | [#611](https://redirect.github.com/vercel-labs/json-render/pull/611) | 高 |
| [#297](https://redirect.github.com/vercel-labs/json-render/issues/297) zod 4.4+ 支持 | 5 月 | [#607](https://redirect.github.com/vercel-labs/json-render/pull/607) | 高，**注意可能为破坏性变更**：消费者需自行安装 zod |
| [#275](https://redirect.github.com/vercel-labs/json-render/issues/275) 泛型 Spec 类型导出 | 4 月 | 无直接 PR（[#615](https://redirect.github.com/vercel-labs/json-render/pull/615) 仅部分改善类型推断） | 低，待维护者表态 |

**路线图信号**：prompt 分区化/可过滤 + 移除 invented-data 规则，表明 catalog.prompt() 正从"演示级"打磨为"生产级、成本可控"的系统提示生成器；SpecStream 诊断体系 + 有界修复器指向"对 LLM 不完美输出的容错流水线"。下一版本主题大概率是**可靠性 + token 成本**。

## 七、用户反馈摘要

**痛点**
- **上手门槛高**：[#258](https://redirect.github.com/vercel-labs/json-render/issues/258) 的标题即最尖锐表达，外部用户长期无法本地构建运行。
- **幻觉不可接受**：[#588](https://redirect.github.com/vercel-labs/json-render/issues/588) 用户在 tool-backed/实时数据应用中发现默认 prompt 主动教模型编数据。
- **token 成本**：[#271](https://redirect.github.com/vercel-labs/json-render/issues/271) 用户构建通用 Agent Chat UI 时指出全量 catalog 注入造成浪费与输出质量下降——说明已有生产规模使用。
- **静默失败难调试**：[#196](https://redirect.github.com/vercel-labs/json-render/issues/196)/[#420](https://redirect.github.com/vercel-labs/json-render/issues/420) 用户对流式 patch 丢行得不到任何错误信号，只能翻源码排查。
- **依赖锁死**：[#297](https://redirect.github.com/vercel-labs/json-render/issues/297)（zod）、[#562](https://redirect.github.com/vercel-labs/json-render/issues/562)（tui）用户被 peer range 卡住升级，甚至被迫停留在泄露版本。

**正面信号**
- 社区贡献意愿强：今日关闭的 PR 来自 ≥10 位不同贡献者。
- 响应速度：安全类问题 #562 报告→修复 3 天；#588 报告→PR 2 天。
- 使用深度：功能请求具体到 API 签名与内部函数名，存在深度集成用户。

## 八、待处理积压

**长期无维护者回应的 Issue（今日更新仅来自 PR 关联引用）**
- [#275](https://redirect.github.com/vercel-labs/json-render/issues/275)：泛型 Spec 类型，**8 个月 0 评论**，无 PR，最需维护者定夺方向。
- [#196](https://redirect.github.com/vercel-labs/json-render/issues/196)：畸形行静默丢弃，**9 个月 0 评论**（最长积压），已有修复 PR 挂出，请尽快 review。
- [#297](https://redirect.github.com/vercel-labs/json-render/issues/297)：zod 4.4，**7 个月 0 评论**（👍2），[#607](https://redirect.github.com/vercel-labs/json-render/pull/607) 待审。
- [#420](https://redirect.github.com/vercel-labs/json-render/issues/420)：onInvalid 钩子，约 2 个月 0 评论，可随 #609 合并后关闭。

**Review 瓶颈预警**：15 个待合并 PR 中 8 个来自 lahfir 同日系列，且存在耦合（#608 与 #612 均改 generatePrompt；#609 与 #611 均改流解析）。建议明确合并顺序（如 #607 → #609 → #611 → #608 → #612 → #615 → #614 → #593），避免冲突返工。

**数据盲区**：本日 39 条 PR 更新中有 19 条未展示详情（含 12 个已关闭 PR），建议核实该批关闭是真实合并还是批量 stale 清理，以准确评估当日实际代码增量。

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目动态日报

**日期**： 2026-12-16 ｜ **仓库**： [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 1. 今日速览

今日 CopilotKit 整体活跃度处于高位：过去 24 小时 PR 更新 32 条（待合并 22 条，合并/关闭 10 条），新开 Issue 6 条（全部仍为 OPEN，关闭 0 条），并发布新版本 v1.93.0。社区响应速度表现突出——昨日报告的两个核心 Bug（[#8816](https://redirect.github.com/CopilotKit/CopilotKit/issues/8816)、[#8828](https://redirect.github.com/CopilotKit/CopilotKit/issues/8828)）均已出现对应修复 PR，其中 #8816 的修复 [#8818](https://redirect.github.com/CopilotKit/CopilotKit/pull/8818) 已于今日关闭，issue-to-fix 周期不足 24 小时。同时项目正加速向 2.0 推进：[#8832](https://redirect.github.com/CopilotKit/CopilotKit/pull/8832) 已将 widget sandbox 安全修复同步至 2.0 分支，[#8185](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185)（2.0.0 主 PR）与 [#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821)（MCP Apps host 架构整合）持续活跃。今日活跃贡献者超过 10 位，多个 PR 由 Claude Code 辅助生成，工程自动化程度较高。

---

## 2. 版本发布

### [v1.93.0](https://github.com/CopilotKit/CopilotKit/releases)

- **更新内容**： 更新 `@copilotkit/mcp-apps-renderer` 中 MCP Apps widget sandbox（源自 [#8830](https://redirect.github.com/CopilotKit/CopilotKit/pull/8830)）。
- **⚠️ 破坏性变更**： 若你的 widget 发起网络请求、嵌入 iframe 或加载远程资源，需更新 UI resource 上的 `_meta.ui.csp` 配置，否则这些行为可能被收紧后的 sandbox 默认值阻断。
- **官方建议**： 建议所有 MCP Apps 用户升级。
- **配套动作**： [#8832](https://redirect.github.com/CopilotKit/CopilotKit/pull/8832) 已将该修复（含回归测试与迁移指南）同步至 2.0.0 分支，表明这是安全加固性质的全线收紧，v1 与 v2 两条线保持一致。

---

## 3. 项目进展

今日可确认的合并/关闭 PR（可见 4 条，统计数据共 10 条合并/关闭）：

| PR | 内容 | 意义 |
|---|---|---|
| [#8818](https://redirect.github.com/CopilotKit/CopilotKit/pull/8818) ✅ | integer JSON Schema → number 参数映射修复 | 修复 #8816，响应周期 < 24h |
| [#8832](https://redirect.github.com/CopilotKit/CopilotKit/pull/8832) ✅ | widget sandbox 默认值同步至 2.0 分支 | 与 v1.93.0 配套，含回归测试与迁移指南 |
| [#8836](https://redirect.github.com/CopilotKit/CopilotKit/pull/8836) ✅ | 修复 main 分支 typecheck 失败 | 解决 #8730 与 #8636 两个 PR 碰撞导致的 CI 红灯，恢复主干健康 |
| [#8835](https://redirect.github.com/CopilotKit/CopilotKit/pull/8835) ✅ | Flutter starter 改用 pub.dev 发布版 SDK | `copilotkit init --template claude-managed-agents-flutter` 不再下载 beta SDK，降低上手门槛 |

**重要进行中 PR（推进 2.0 主线）**：

- [#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821) — 将共享 MCP Apps host 迁入 core，使 React/Vue/Angular 共用单一 `@modelcontextprotocol/ext-apps` 集成，移除独立 renderer 包。这是 2.0 架构整合的关键一步（标记为 breaking refactor）。
- [#8185](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185) — 2.0.0 主 PR，持续 WIP 状态。
- [#8838](https://redirect.github.com/CopilotKit/CopilotKit/pull/8838) — 通过依赖升级清理 Aikido 安全扫描的 critical 发现（Spring 相关发现需框架迁移，保持 open）。
- [#8840](https://redirect.github.com/CopilotKit/CopilotKit/pull/8840) — Spring AI showcase 从 EOL 的 Spring Boot 3.5/ Framework 6.2 升级至 Spring Boot 4.2 / Spring 7.1 / Spring AI 2.1，Java 生态保持跟进。
- [#8837](https://redirect.github.com/CopilotKit/CopilotKit/pull/8837) — Svelte 与 React V2 在 chat/threads/memories 上的兼容性扩展。

**小结**： 今日进展集中在「安全加固 + 2.0 架构收敛 + CI 稳定性恢复」三条线，主干恢复可合入状态，v1/v2 双线同步良好。

---

## 4. 社区热点

- **[#8816](https://redirect.github.com/CopilotKit/CopilotKit/issues/8816)（3 条评论，今日讨论最多的 Issue）**： `jsonSchemaToActionParameters` 将 integer 属性转为 string 参数、integer 数组转为非法的 `integer[]` 类型。直接影响 schema-first 的 tool 参数定义工作流，已由 [#8818](https://redirect.github.com/CopilotKit/CopilotKit/pull/8818) 快速修复。
- **[#8820](https://redirect.github.com/CopilotKit/CopilotKit/issues/8820) → [#8844](https://redirect.github.com/CopilotKit/CopilotKit/pull/8844)**： 用户 Meekohi 指出 React v2 工具栏 thumbs-up/down 缺少独立于 Automatic Learning 的视觉选中状态——该需求在 v1 时代已由 #2545 解决，v2 出现回归。**当天即有社区 PR #8844 响应**（保留选中状态与 `aria-pressed`），诉求是评分 UI 的反馈闭环。
- **Angular 2.0 RC 双 Issue（[manfredsteyer](https://github.com/manfredsteyer)，知名 Angular 专家）**： [#8825](https://redirect.github.com/CopilotKit/CopilotKit/issues/8825)（生产环境启动后注册 agent 崩溃）与 [#8828](https://redirect.github.com/CopilotKit/CopilotKit/issues/8828)（standardUI Text 与 A2UI 1.0 basic catalog 不兼容，官方 43 个 basic catalog 示例中 36 个受影响）。高影响力用户在 RC 阶段的深度测试，反映 Angular 支持的真实生产诉求。
- **[#8822](https://redirect.github.com/CopilotKit/CopilotKit/issues/8822)**： Showcase 视觉回归（Sunset 渐变与 D6 fixture 不一致），由社区成员主动比对 fixture 提出，显示项目 fixture 质量文化深入人心。

---

## 5. Bug 与稳定性

按严重程度排列：

| 严重度 | Issue/问题 | 描述 | 修复状态 |
|---|---|---|---|
| 🔴 高 | [#8825](https://redirect.github.com/CopilotKit/CopilotKit/issues/8825) | Angular 2.0 RC **生产环境崩溃**：启动后注册 self-managed agent（如 lazy route 中从配置文件加载 URL）时抛错 | ❗ 暂无 fix PR，需优先跟进 |
| 🔴 高 | [#8828](https://redirect.github.com/CopilotKit/CopilotKit/issues/8828) | standardUI Text 拒绝 A2UI 1.0 的 `variant` 属性，36/43 官方示例丢失 Text 渲染 | 🟡 fix PR [#8829](https://redirect.github.com/CopilotKit/CopilotKit/pull/8829) 已提交（含 block markdown 渲染增强） |
| 🟠 中 | [#8816](https://redirect.github.com/CopilotKit/CopilotKit/issues/8816) | integer 类型映射错误导致 tool 参数类型不符 | ✅ [#8818](https://redirect.github.com/CopilotKit/CopilotKit/pull/8818) 已关闭 |
| 🟠 中 | 依赖安全 | Aikido 扫描多项 critical 发现 | 🟡 [#8838](https://redirect.github.com/CopilotKit/CopilotKit/pull/8838) 处理中（Spring 项待框架迁移） |
| 🟡 低 | [#8822](https://redirect.github.com/CopilotKit/CopilotKit/issues/8822) | Showcase 渐变渲染不一致（仅视觉，影响面小） | 暂无 |
| 🟡 低 | [#8815](https://redirect.github.com/CopilotKit/CopilotKit/issues/8815) | 已废弃 skill 的替代安装命令失效、指引过时 | 暂无 |

另注意：今日 main 分支曾因 PR 碰撞出现 typecheck 失败（#8730 + #8636），已由 [#8836](https://redirect.github.com/CopilotKit/CopilotKit/pull/8836) 当日修复——CI 稳定性风险敞口时间短，处置迅速。

---

## 6. 功能请求与路线图信号

| 需求 | 来源 | 对应 PR | 纳入下一版本可能性 |
|---|---|---|---|
| React v2 thumbs 选中状态 | [#8820](https://redirect.github.com/CopilotKit/CopilotKit/issues/8820) | [#8844](https://redirect.github.com/CopilotKit/CopilotKit/pull/8844) 已提交 | 高——同日响应，直指 v2 UI 回归 |
| HITL `respond()` 支持 per-call `followUp` 覆盖 | [#8824](https://redirect.github.com/CopilotKit/CopilotKit/pull/8824) | 本身即 PR | 中高——API 精细化方向明确 |
| Teams Adaptive Cards 支持 Image size | [#8842](https://redirect.github.com/CopilotKit/CopilotKit/pull/8842) | 本身即 PR | 中——channels 能力持续扩展 |
| Svelte 与 React V2 全面对齐 | [#8837](https://redirect.github.com/CopilotKit/CopilotKit/pull/8837) | 本身即 PR | 中——延续 #5905 长线工作 |

**路线图信号判断**：① **2.0.0 临近**——sandbox 安全修复已主动回移 2.0 分支（#8832）、MCP Apps host 架构整合（#8821）落地中；② **多框架平权**是明确主线（Vue 文档栈 #8486、Svelte 兼容 #8837、Flutter 模板 #8835、Spring 升级 #8840 齐头并进）；③ **A2UI 1.0 catalog 对齐**成为当前兼容性工作的焦点（#8828/#8829）。

---

## 7. 用户反馈摘要

- **Angular 生产用户的痛点**：从配置文件延迟加载 agent URL、在 lazy route 中注册 agent 是真实部署模式，RC 在此场景直接崩溃（#8825）；A2UI 兼容性缺口会让大量标准 UI 组件“无法显示”（#8828）——这两点直接影响 Angular 用户对 2.0 的升级信心。
- **React v2 用户的体验缺口**：`onThumbsUp`/`onThumbsDown` 能记录评分“但界面上看不见”，评分反馈闭环缺一环（#8820）。
- **工具开发者的准确性诉求**：JSON Schema integer 被静默转为 string（#8816），暴露 schema 转换层的类型忠实度问题——所幸 `convertJsonSchemaToZodSchema` 已有正确映射，修复路径清晰。
- **文档/上手摩擦**：DEPRECATED skill 指向已更名的替代品且安装命令失效（#8815），模板中 beta SDK 依赖已通过 #8835 消除。
- **正面信号**：Issue 报告普遍附带完整复现步骤与 fixture 链接（如 #8822 直接比对 D6 fixture 行号），社区质量参与度高；多个修复 PR 在 24 小时内出现，用户反馈被快速消化。

---

## 8. 待处理积压

| 项 | 开启时间 | 积压时长 | 提醒 |
|---|---|---|---|
| [#8185](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185)（2.0.0 主 PR） | 2026-11-03 | **43 天** | 主动 WIP，但体量大，建议给出阶段性拆分或里程碑说明 |
| [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)（Python quickstart 完整化） | 2026-11-10 | 36 天 | 文档修复长期挂起，影响 Python 新用户上手 |
| [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456)（Vue subagent delegation 文档示例） | 2026-11-17 | 29 天 | 文档页已上线但缺前端示例，内容完整性缺口 |
| [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) / [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)（shell-docs 栈） | 2026-11-19 | 27 天 | 标注 "do not merge" 的预览 PR，受 stack 结构约束，建议给出合入计划 |
| [#8825](https://redirect.github.com/CopilotKit/CopilotKit/issues/8825)（Angular 生产崩溃） | 2026-12-15 | 1 天（新） | 虽是新 Issue，但为**生产级崩溃且暂无 fix PR**，来自高影响力贡献者，建议优先排期 |

**积压健康度提示**： 今日 6 个新 Issue 全部 OPEN、关闭 0 条，短期 issue 关闭率承压；但其中 3 个已有在途 fix PR（#8818/#8829/#8844），实际消化能力良好。PR 侧积压以文档栈与 2.0 主线为主，属可控的结构性积压。

---

**健康度总评**： 🟢 良好。发布节奏稳定（v1.93.0 安全加固到位且同步 2.0 分支）、issue 响应速度处于同类项目前列（< 24h）、贡献者基础广泛、CI 问题当日修复。需重点关注：Angular 2.0 RC 生产崩溃（#8825）的修复排期，以及 2.0.0 与文档栈长尾 PR 的合入节奏。

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*