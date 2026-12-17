# 生成式 UI 生态日报 2026-12-17

> Issues: 48 | PRs: 102 | 覆盖项目: 4 个 | 生成时间: 2026-12-17 05:06 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告

**数据日期：2026-12-17 | 覆盖项目：a2ui · OpenUI · json-render · CopilotKit**

---

## 1. 生态全景

生成式 UI 赛道在 2026 年末呈现**「路线分化、集体加固」**的格局：a2ui（协议规范）、OpenUI（领域语言）、json-render（JSON + MCP 工具）、CopilotKit（全栈应用框架）四条主流路线均已跑通基本生成能力，定位互补大于直接竞争。当日四项目合计 102 条 PR 更新、48 条 Issue 更新却**零发版**，修复与规范工作在 main 分支持续蓄水，显示生态重心正从「功能竞速」转向「生产就绪收敛」。工程注意力高度趋同地流向流式正确性、模型输出容错、安全与资源边界、状态恢复四类鲁棒性议题。同时层间交叉集成开始出现（CopilotKit 推广 A2UI Playground、OpenUI 洽谈记忆厂商集成），MCP / AG-UI / A2UI 三个互操作候选层初步成型。

---

## 2. 各项目活跃度对比

| 项目 | Issue 更新（新开/活跃 → 关闭） | PR 更新（待合并 → 已合并/关闭） | 今日 Release | 贡献者结构 |
|---|---|---|---|---|
| **a2ui** | 42 条（31 → 11，关闭率 ~26%） | 50 条（33 → 17，处理率 ~34%） | 0（catalog schema 停留 v1.0.0-alpha.12） | 核心维护者 3 人 + 外部深度贡献者 3 人以上 |
| **OpenUI** | 4 条（4 → 0，全部 enhancement，**零回应**） | 17 条（13 → 4，关闭的 4 条中 3 条当日开当日关） | 0（Changesets 发版 PR [#1992](https://redirect.github.com/thesysdev/openui/pull/1992) 筹备中） | 团队 + 机器人 + 约 8 位独立贡献者 |
| **json-render** | 0 条 | 18 条（9 → 9，合入需过 2,387 条沙箱测试） | 0（**9 条已合修复未随版本分发**） | 4 人，lahfir 独占 15/18 |
| **CopilotKit** | 2 条（0 → 2） | 17 条（16 → 1） | 0（近期亦无 Release 记录） | 单日 9 位贡献者，多条 PR 带 AI 辅助生成标注 |
| **合计** | 48 条（35 → 13） | 102 条（71 → 31） | 0 | — |

**要点：**
- **a2ui 是唯一 Issue 与 PR 双向高活跃的项目**（开/关比约 3:1，吞吐均衡）；
- OpenUI 与 json-render 呈「PR 强、Issue 静默」的单边形态——前者新 Issue 全部零评论零关闭，后者 Issue 区完全无活动，用户反馈只能从 PR 描述反推；
- CopilotKit Issue 增量为零，但社区提交 5 条修复/功能 PR，**「以 PR 代替报障」的参与形态最代码化**；
- 四项目零发版但均有发版前兆：OpenUI 发版 PR 就绪、json-render 修复池已满、a2ui 处于 v1.0 收敛、CopilotKit 文档栈蓄水中。

---

## 3. 共同关注的功能方向

**① 流式渲染正确性与首帧体验**（a2ui / json-render / OpenUI）
- a2ui：[#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627) Express 提示缺语句顺序规则，`root` 后置则流式全程空白；#4619 截断块不报 `PARSE_ERROR`，流式与 Direct JSON 行为不一致。
- json-render：[#614](https://redirect.github.com/vercel-labs/json-render/pull/614) 流中 state 数组原地变更，repeat 列表在流结束前始终为空；#611 处理模型行尾多打 `}`/`]` 整行丢弃。
- OpenUI：#1999 跟进流式协议端点迁移。
- **共同诉求**：流式不能只「能出字」——中途状态必须正确、截断必须可检测。

**② 真实模型输出 vs 严格校验的容错工程**（json-render / OpenUI / a2ui）
- json-render：#576 模型将 `spec` 序列化为字符串被拒、[#578](https://redirect.github.com/vercel-labs/json-render/pull/578) 递归 `$ref` 循环破坏 Gemini/OpenAI 工具调用、#612 prompt 引导模型编造数据。
- OpenUI：#1991 模型注释吞噬后续语句、#1998 无来源 `[n]` 引用被静默删除（内容丢失）、#1990（issue #1980）引用成环导致解析指数级膨胀。
- a2ui：对应面是 Express 提示词与校验规则演进（#4627/#4868）、跨版本校验缺口（#4346）。
- **结论**：「模型输出规范化/容错层」已是跨项目标配工程。

**③ 状态身份与会话恢复**（四项目全部涉及，方向最集中）
- a2ui：[#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620)（今日最热，10 条评论）请求 RendererState 重建消息，支持渲染器重连/晚加入。
- OpenUI：[#1989](https://redirect.github.com/thesysdev/openui/issues/1989) `@Each` 需按 item 身份而非位置匹配；[#2000](https://redirect.github.com/thesysdev/openui/issues/2000) 跨线程记忆。
- json-render：[#617](https://redirect.github.com/vercel-labs/json-render/pull/617) RSC 场景传递元素身份 `{key, type, repeatIndex}`。
- CopilotKit：#8824 HITL 调用级 `followUp` 覆盖、#8796 agentId 配置失效。
- **共同指向**：UI 状态需要「身份 + 持久化 + 恢复」语义，正在成为下一代协议议题。

**④ 安全与资源边界**（四项目同日均有动作）
- a2ui：[#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420) 无界索引序列化内存放大（P1，积压 112 天）；#4236 ReDoS 修复评审中。
- json-render：[#582–#585](https://redirect.github.com/vercel-labs/json-render/pull/585) 渲染预算四连（props 校验、预算记账、物化约束、诊断限额）；#571 终端 URL 控制字符清洗。
- CopilotKit：#8838 critical 级依赖漏洞清理、#8309 fail-closed 授权基线。
- OpenUI：解析指数膨胀的 OOM 风险（fix 待合并）。

**⑤ 上手体验与 agent 友好性**
- CopilotKit：7 层文档重构栈（[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) 搜索排序、[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) 框架级 quickstart）。
- a2ui：文档漂移三连（#4699/#4698/#4700，照做渲染空白/描述过期）是新手直接阻断点。
- OpenUI：#1986 coding agent onboarding 断裂当日修复；#1997 示例吞真实错误。
- **延伸信号**：文档与 SDK 开始被要求对 AI agent 可导航。

---

## 4. 差异化定位分析

| 项目 | 技术路线 | 功能侧重 | 目标用户 |
|---|---|---|---|
| **a2ui** | 规范/协议优先：spec + catalog + conformance，多语言实现（TS/Python/Flutter/Angular/React，免 Lit 原生 Web Component） | v1.0 规范收敛、Foundation Catalog（26 组件 + 31 客户端函数，7 PR 落地）、一致性测试、Agent SDK | 生态「协议层」：个人 AI 助手/agent UI 的标准化建设者、多框架多端实现方 |
| **OpenUI** | 领域语言（OpenUI Lang）：模型写受限语言代码而非填 JSON | 语言规模化（跨文件导入、参数化语句、Timer 时间语义）、Swift/WidgetKit 快照（[#1985](https://redirect.github.com/thesysdev/openui/pull/1985)）、cookbook 生态 | 用模型「写整屏应用」的开发者；单次请求构建、token 成本敏感；iOS 桌面/锁屏触点 |
| **json-render** | JSON spec + 多目标渲染+ MCP 工具（render-ui / render-image） | MCP schema 兼容、可预测资源预算、prompt 可组合性（#608 section 注册表）、终端/RSC/RN | 把 UI 渲染作为 agent 工具调用的 MCP 生态开发者、React/Vercel 栈深度用户 |
| **CopilotKit** | 全栈应用框架+ AG-UI 协议 | HITL 控制粒度、多渠道（Teams Adaptive Cards）、自托管安全基线、Spring/Java 官方化（[#8840](https://redirect.github.com/CopilotKit/CopilotKit/pull/8840)） | 企业级 agent 应用团队：需要生产框架、渠道集成与治理 |

**层间关系而非纯竞争**：a2ui 在协议层、json-render 在工具/渲染层、OpenUI 在语言层、CopilotKit 在应用层，且跨层集成已经发生——CopilotKit 在 A2UI Playground 推广 Canvas demo（[#8841](https://redirect.github.com/CopilotKit/CopilotKit/pull/8841)）并引入 Maven Central 的 AG-UI Java SDK；OpenUI 与 supermemory 洽谈记忆层 cookbook 集成。**根本分歧在于「模型产出什么」**：OpenUI 让模型写语言代码，json-render/a2ui 让模型填 JSON 结构，CopilotKit 主要在框架内组合既有组件与工具——这一分歧直接决定 token 成本、校验强度与可控性的权衡位置。

---

## 5. 社区热度与成熟度

| 项目 | 社区热度信号 | 成熟度定位 | 头号风险 |
|---|---|---|---|
| **a2ui** | 讨论量最大（42 条 Issue 更新、单 Issue 10 评论）；规范分歧平均 3 天闭环；外部贡献者形成议题集群（mogera551 会话恢复簇、josemontespg Angular 适配、jacobsimionato API 反哺） | 标准收敛冲刺期 | P1 积压 #2420 挂 112 天无修复排期 |
| **CopilotKit** | 贡献者广度最大（单日 9 人 8 PR），社区以 PR 代替报障 | 成熟框架整备期（repo 规模最大，企业特性与安全治理齐备） | 评审带宽：[#7209](https://redirect.github.com/CopilotKit/CopilotKit/pull/7209) 挂 92 天，7 层文档栈依赖合并顺序 |
| **OpenUI** | 约 8 位外部贡献者 + 外部厂商主动寻求集成；但 Issue 分流缺位（4 条新 Issue 零回应） | 内核攻坚快速迭代期（最年轻，语言核心仍在补正确性） | Issue 侧零关闭零回应，反馈回路单边 |
| **json-render** | 活动集中：lahfir 独占 15/18 条 PR；外部贡献小而精（安全加固/RSC）；Issue 区零活动 | 生产加固期（2,387 条沙箱测试门禁、MCP 互操作恢复） | 单点贡献风险 + 9 条已合修复未发版 |

**值得注意的错位现象**：讨论最热的 a2ui 处于规范未定型期，最成熟的 CopilotKit 讨论量反而最低（用户以代码参与），最安静的 json-render 恰在冲刺生产就绪。**对采用者的含义：声量 ≠ 稳定性**——评估时应将社区参与形态（报障型/贡献型）与治理节奏（分歧闭环天数、积压时长）分开考察。

---

## 6. 值得关注的趋势信号

1. **竞争焦点从「生成能力」转向「生产鲁棒性」**。四项目同日推进资源上限、DoS/ReDoS 加固、依赖漏洞清理、fail-closed 授权。→ 选型时把输入校验、资源限额、安全治理列为硬指标；a2ui #2420 挂 112 天与 json-render 预算系列快速合入是治理节奏的两个极端样本。

2. **「模型输出容错层」正成为标配架构组件**。json-render 三连修（#576/#611/#612）、OpenUI 解析器系列均针对「模型不按 schema 出牌」。→ 在自己的 agent UI 架构中预留输出规范化层，让 prompt 与校验器同步演进，不要假设模型输出永远合法。

3. **状态身份与会话恢复是下一个协议战场**。a2ui #4620（最热 Issue，卡在 needs-team-input）、OpenUI #1989/#2000、json-render #617 指向同一缺口；a2ui 已将 dataModel 动态表达式标注 [v1.1]（[#4836](https://redirect.github.com/a2ui-project/a2ui/issues/4836)）。→ 评估任何方案先问两个问题：列表项/元素有没有稳定身份？渲染器断线重连后状态能否重建？

4. **渲染目标正在逃离浏览器**。OpenUI 指向 iOS 桌面/锁屏 widget，json-render 覆盖终端 TUI 与 React Native，CopilotKit 打磨 Teams Adaptive Cards。生成式 UI 的定义正从「网页」扩展为「任意 agent 可触达的 surface」。→ 有非 Web 触点的团队应提前验证各方案的跨端能力。

5. **AI agent 成为开发者工具链的一等公民——既是贡献者也是用户**。CopilotKit 多条 PR 带 Claude Code 生成标注；a2ui 用 agent-detected-friction 机制系统性扫描样本发现摩擦；OpenUI 专修 coding agent 的 onboarding；json-render 社区补 MCP readOnlyHint（[#616](https://redirect.github.com/vercel-labs/json-render/pull/616)）以减少 agent 工作流的确认弹窗。→ 让文档、SDK、示例对 agent 可导航（机器可读、无环境依赖——参考 a2ui #4495 浏览器导入受阻的教训）；提供 MCP 工具时尽早声明只读性等信任语义。

6. **互操作层成型，但「已修未发」窗口普遍存在**。MCP、AG-UI（已上 Maven Central）、A2UI 出现交叉采用；同时 json-render 9 条已合修复、OpenUI 在途修复均未随版本分发，CopilotKit 近期无 Release。→ 协议归属决定锁定风险，优先考虑多协议兼容方案；采用 npm 发行版时注意「修复在 main 不在 dist」的窗口期，关键缺陷必要时锁 commit。

---

*数据说明：各源日报均未区分 PR 的 merged/closed 状态；json-render 的 PR 评论数据缺失；OpenUI 的 Issue 回应情况以源报告为准。本报告为同日单窗口快照，趋势判断建议结合多日数据交叉验证。*

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报

**日期：2026-12-17 | 数据来源：GitHub (a2ui-project/a2ui)**

---

## 1. 今日速览

今日是 a2ui 项目**高活跃度的一天**：过去 24 小时共产生 42 条 Issue 更新（31 条新开/活跃，11 条关闭）和 50 条 PR 更新（33 条待合并，17 条已合并/关闭），PR 处理率约 34%，Issue 关闭率约 26%，吞吐健康。**今日主线是 Foundation Catalog v1 的 TypeScript 实现以 7 连 PR 形式集中落地**（[#4852](https://redirect.github.com/a2ui-project/a2ui/pull/4852)–[#4858](https://redirect.github.com/a2ui-project/a2ui/pull/4858)），覆盖 26 个组件与 31 个客户端函数。同时，2026-12-14 提出的 v1.0 规范/一致性（spec/conformance）系列分歧今日集中收敛，4 个相关 Issue 关闭；样本（samples）清理专项收官。今日无新版本发布，项目仍处于 v1.0 收敛期（Foundation catalog schema 停留在 v1.0.0-alpha.12）。

---

## 2. 项目进展

### 🏗️ Foundation Catalog v1 TypeScript 实现集中落地（今日最大推进）

ditman 今日一次性提交 7 个 PR，将 `@a2ui/catalog-foundation` 从零推进到接近完整实现：

| PR | 内容 |
|---|---|
| [#4852](https://redirect.github.com/a2ui-project/a2ui/pull/4852) | 包脚手架、运行时基座、语义 token 样式、图标注册表（不依赖 Lit，直接基于原生 `HTMLElement`） |
| [#4853](https://redirect.github.com/a2ui-project/a2ui/pull/4853) | 实现 catalog.json 声明的全部 31 个客户端函数（校验、逻辑、算术、日期比较、格式化、状态动作） |
| [#4854](https://redirect.github.com/a2ui-project/a2ui/pull/4854) | 布局/内容/动作组件（`Column`、`Row`、`Divider` 等） |
| [#4855](https://redirect.github.com/a2ui-project/a2ui/pull/4855) | 选择类输入组件（`Checkbox`、`Switch`、`RadioButton`、`Chips`、`OptionSelector`） |
| [#4856](https://redirect.github.com/a2ui-project/a2ui/pull/4856) | 文本/滑块/时间类输入组件（`TextField`、`Search`、`Slider`、`Datepicker`、`Timepicker`） |
| [#4857](https://redirect.github.com/a2ui-project/a2ui/pull/4857) | Surface 与浮层组件、26 组件 schema parity 强制校验、`@a2ui/angular` 与 `@a2ui/react` 集成测试 |
| [#4858](https://redirect.github.com/a2ui-project/a2ui/pull/4858) | 交互式 Gallery 演示应用（预览全部组件、主题、明暗/高对比模式） |

配套的 [#4848](https://redirect.github.com/a2ui-project/a2ui/pull/4848)（将 Foundation catalog schema 发布至 a2ui.org 的 catalogId URI）**当日提交当日合并**，说明基础设施链路已打通。这一系列若全部合入，Foundation Catalog 将从"规范定义"进入"可用实现"阶段，是 v1.0 生态的重大里程碑。

### 📐 v1.0 规范与一致性（conformance）分歧批量收敛

gspencergoog 于 12-14 提出的规范分歧系列今日关闭 4 项，平均响应周期仅 3 天：

- [#4773](https://redirect.github.com/a2ui-project/a2ui/issues/4773)（P1，已关闭）：对齐 outbound action schema（`catalogId`、`additionalProperties`）与 `A2uiRendererAction` 接口
- [#4781](https://redirect.github.com/a2ui-project/a2ui/issues/4781)（P1，已关闭）：解决 `DynamicNumber`/`DynamicString` 类型强制转换规则矛盾
- [#4778](https://redirect.github.com/a2ui-project/a2ui/issues/4778)（P1，已关闭）：解决 `requiresUserActivation: true` 与 `allowedCallers` 组合校验矛盾
- [#4795](https://redirect.github.com/a2ui-project/a2ui/issues/4795)（已关闭）：解决 catalog 组件根节点组合器（allOf/oneOf/anyOf）规则矛盾
- 配套文档 PR [#4868](https://redirect.github.com/a2ui-project/a2ui/pull/4868)（formatString 解析与深度校验时机澄清）今日新开

### 🧹 样本仓库清理专项收官

- 父 Issue [#4183](https://redirect.github.com/a2ui-project/a2ui/issues/4183)（P1，已关闭）：A2UI 示例清单重审完成，含 genui 清理、技能（skill）建立、示例迁移至 A2UI Labs
- 合并 PR：[#4845](https://redirect.github.com/a2ui-project/a2ui/pull/4845)（新样本引导至 A2UI Labs）、[#4841](https://redirect.github.com/a2ui-project/a2ui/pull/4841)（为样本刷新发现的 Issue 统一打 P2 + agent-detected-friction 标签）、[#4177](https://redirect.github.com/a2ui-project/a2ui/pull/4177)（Flutter restaurant finder 脱离废弃的 genui 包，迁至 a2ui_core）、[#4178](https://redirect.github.com/a2ui-project/a2ui/pull/4178)（VegaChart 样本单一 v0.9 catalog 修复，同步关闭了今日报告的 [#4834](https://redirect.github.com/a2ui-project/a2ui/issues/4834)）

### ⚛️ Angular 适配器现代化启动

josemontespg 针对 P1 Issue [#4009](https://redirect.github.com/a2ui-project/a2ui/issues/4009) 提交两个实现 PR：[#4861](https://redirect.github.com/a2ui-project/a2ui/pull/4861)（`SurfaceComponent` 支持 `<a2ui-surface>` 选择器，旧选择器降级为兼容别名）与 [#4862](https://redirect.github.com/a2ui-project/a2ui/pull/4862)（`ComponentHostComponent` 同样处理），另有配套文档 PR [#4860](https://redirect.github.com/a2ui-project/a2ui/pull/4860)。

### 🔧 其他

- [#4837](https://redirect.github.com/a2ui-project/a2ui/pull/4837)：web_core `analyzeRegex` 对有界与嵌套 ReDoS 模式的加固，今日仍在评审中
- [#4866](https://redirect.github.com/a2ui-project/a2ui/pull/4866)：修复 Python CI 因标题改名导致的 conformance 锚点失效；[#4867](https://redirect.github.com/a2ui-project/a2ui/pull/4867)：适配 Flutter beta 新 lint 规则

---

## 3. 社区热点

**评论数最高的讨论（按热度排序）：**

1. **[#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620)（10 评论，P1，OPEN）** —— 请求提供重建 `RendererState` 的消息调用（支持渲染器重连或晚加入场景）。这是 canvas agent 会话持久化/恢复的核心协议能力缺口，社区讨论最热烈，当前处于 needs-team-input 状态，等待维护团队定夺。
2. **[#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420)（5 评论，P1，OPEN）** —— web_core `DataModel` 接受无界列表索引（如 `/items/999999999`），JS 稀疏数组使写入廉价，但序列化为 JSON 时造成内存放大，存在潜在 DoS 风险。**该 Issue 自 2026-08-27 挂起至今约 112 天，是当前最值得关注的高优先级积压**。
3. **[#4623](https://redirect.github.com/a2ui-project/a2ui/issues/4623)（5 评论，P2）** —— 允许渲染器函数实现自定义 `rendererFunctionResponse.error.code`（当前所有抛出错误一律为 `EXECUTION_ERROR`），诉求是错误可编程分类。
4. **[#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627)（5 评论，P2，含 inference-latency 标签）** —— Express 提示词缺少语句顺序规则，若模型最后才定义 `root`，流式输出全程空白直至结束，直接影响端到端体验。
5. **[#4009](https://redirect.github.com/a2ui-project/a2ui/issues/4009)（4 评论，P1）** —— Angular `<a2ui-surface>` 跨协议版本统一选择器，**今日已有对应实现 PR（#4861/#4862），诉求快速得到响应**。
6. **[#4836](https://redirect.github.com/a2ui-project/a2ui/issues/4836)（3 评论，新开于 12-16）** —— 明确标注 **[v1.1]** 的规范演进提案：允许 `dataModel` 条目直接持有 `@call`/`@path` 动态表达式，是下一版本路线图的直接信号。

**诉求分析**：热点 Issue 呈现清晰的三条主线——① 会话恢复与流式体验（#4620/#4627/#4619，均由 mogera551 提出，其 Issue 集群显示深度生产使用中遭遇协议边界）；② 错误可观测性（#4623/#4018/#4619）；③ 老版本兼容与规范收敛。此外，`agent-detected-friction` 标签频繁出现表明团队正系统性地用 AI agent 扫描示例来发现真实使用摩擦，这是个人 AI 助手领域项目中较为超前的工程实践。

---

## 4. Bug 与稳定性

按严重程度排列（🔴 P1 / 🟠 P2）：

| 级别 | Issue | 问题 | 修复状态 |
|---|---|---|---|
| 🔴 P1 | [#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420) | `DataModel` 无界列表索引导致序列化内存放大（潜在 DoS） | ⚠️ **无 fix PR，挂起 112 天** |
| 🔴 P1 | [#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619) | `parseResponse` 对被截断的 Express 块不报 `PARSE_ERROR`（流式与 Direct JSON 行为不一致），静默数据完整性风险 | 无 fix PR，needs-team-input |
| 🟠 P2 | [#4236](https://redirect.github.com/a2ui-project/a2ui/issues/4236) | `analyzeRegex` 接受 `(a?){1000}a{1000}`，渲染器在 256 字符输入上挂死（ReDoS） | ✅ **fix PR [#4837](https://redirect.github.com/a2ui-project/a2ui/pull/4837) 已提交，待评审** |
| 🟠 P2 | [#4832](https://redirect.github.com/a2ui-project/a2ui/issues/4832) | Python `RendererState` 回滚不恢复 `@metadata`（新报，12-16） | 无 fix PR |
| 🟠 P2 | [#4346](https://redirect.github.com/a2ui-project/a2ui/issues/4346) | web_core 在 v1.0 载荷中接受 v0.9 的 `"path"`/`"call"` 键并按字面对象渲染（校验缺口） | 无 fix PR |
| 🟠 P2 | [#4495](https://redirect.github.com/a2ui-project/a2ui/issues/4495) | `@a2ui/agent` 因引入 Node `fs`/`path` 无法在浏览器导入 | 无 fix PR |
| 🟠 P2 | [#4704](https://redirect.github.com/a2ui-project/a2ui/issues/4704) | `MessageProcessorOptions.version` 默认 v0.9，与基线不符 | 无 fix PR |
| 🟠 P2 | [#3000](https://redirect.github.com/a2ui-project/a2ui/issues/3000) | Web Slider 缺 `step` 属性，0–1 滑块只有两个端点可用 | 无 fix PR |

**今日已修复**：[#4834](https://redirect.github.com/a2ui-project/a2ui/issues/4834)（VegaChart SLO 规则渲染为 8 条竖线，当日报告当日随 [#4178](https://redirect.github.com/a2ui-project/a2ui/pull/4178) 关闭）、[#4188](https://redirect.github.com/a2ui-project/a2ui/issues/4188)（`json_schema_builder` 对 `$id` 命名属性抛 TypeError）。

**稳定性总评**：今日新增 Bug 以 SDK 边缘行为与文档漂移为主，无崩溃级回归；ReDoS 类输入校验问题（#4236/#2420）是当前最值得优先关闭的安全相关项。

---

## 5. 功能请求与路线图信号

**明确的 v1.1 信号：**
- [#4836](https://redirect.github.com/a2ui-project/a2ui/issues/4836)：`dataModel` 直接支持 `@call`/`@path` 动态表达式（component: specification，标注 [v1.1]）——渲染端可直接声明数据绑定，减少往返。

**已有实现 PR、大概率进入近期版本：**
- [#4009](https://redirect.github.com/a2ui-project/a2ui/issues/4009) → PR [#4861](https://redirect.github.com/a2ui-project/a2ui/pull/4861)/[#4862](https://redirect.github.com/a2ui-project/a2ui/pull/4862)：Angular 统一选择器（诉求提出约 6 周后落地实现）
- [#4236](https://redirect.github.com/a2ui-project/a2ui/issues/4236) → PR [#4837](https://redirect.github.com/a2ui-project/a2ui/pull/4837)：ReDoS 加固

**API 简化主线（a: api-simplicity 标签，来自 #4852 评审过程中的实战反馈）：**
- [#4864](https://redirect.github.com/a2ui-project/a2ui/issues/4864)：暴露免 Lit 的通用 Web Component API，降低 vanilla catalog 样板代码
- [#4865](https://redirect.github.com/a2ui-project/a2ui/issues/4865)：在 `ComponentNode` 上支持检查"属性是否被显式提供"而无需已废弃的 `node.context`
- 两条均为 jacobsimionato 今日新开，恰逢 catalog-foundation 落地窗口，**很可能直接塑造该包的公开 API 后再固化**。

**Agent SDK 演进方向：**
- [#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620)（渲染器重连/晚加入的状态重建）、[#4623](https://redirect.github.com/a2ui-project/a2ui/issues/4623)（错误码自定义）、[#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627)（Express 流式首帧体验）——共同指向"生产级 agent 会话鲁棒性"，建议纳入下一版本规划讨论。

---

## 6. 用户反馈摘要

**真实痛点：**
- **文档与实现漂移**是最高频抱怨：[#4699](https://redirect.github.com/a2ui-project/a2ui/issues/4699)（Angular README 照做渲染空白、API 命名错误）、[#4698](https://redirect.github.com/a2ui-project/a2ui/issues/4698)（Python 指南称 Express 不支持流式、默认格式描述错误）、[#4700](https://redirect.github.com/a2ui-project/a2ui/issues/4700)（TS/React 文档缺 import、版本列表过期）——对新手是直接的上手阻断。
- **运行环境受限**：[#4495](https://redirect.github.com/a2ui-project/a2ui/issues/4495) 反映 `@a2ui/agent` 大部分为纯 JS 却因 Node 依赖无法在浏览器/edge runtime 使用，限制了 agent SDK 的部署面。
- **版本默认值陷阱**：[#4704](https://redirect.github.com/a2ui-project/a2ui/issues/4704) 的 v0.9 默认值会造成静默行为不一致。
- **流式体验**：[#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627) 描述的"回答结束前什么都看不到"在推理延迟敏感场景是明显短板。

**满意/正面信号：**
- 新 Bug 当日响应（#4834 报告与修复同日完成）；规范分歧 3 天内批量闭环，显示维护团队响应速度快。
- 外部贡献者深度参与：josemontespg 持续推动 Angular 适配器、jacobsimionato 在非 Lit 环境实践 web_core 并反哺 API 设计——说明核心库正被第三方真实集成。
- `agent-detected-friction` 机制（通过 agent 扫描样本自动发现摩擦并批量立案）运转有效，今日合并的 [#4841](https://redirect.github.com/a2ui-project/a2ui/pull/4841) 即为其流程化成果。

---

## 7. 待处理积压（维护者关注清单）

| Issue | 优先级 | 挂起时长 | 状态与建议 |
|---|---|---|---|
| [#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420) | P1 bug | **约 112 天**（2026-08-27 起） | 内存放大/DoS 相关，无 fix PR，**头号积压**，建议尽快排期或至少给出缓解方案（索引上限校验） |
| [#3754](https://redirect.github.com/a2ui-project/a2ui/pull/3754) | CI 基建 | 约 49 天（2026-10-29 起） | 夜间 CI + 失败自动开 Issue 的 PR 长期未合并，而今日 [#4866](https://redirect.github.com/a2ui-project/a2ui/pull/4866) 恰在修 main 分支 CI 失败，凸显其价值 |
| [#4009](https://redirect.github.com/a2ui-project/a2ui/issues/4009) | P1 feature | 约 42 天 | 已有实现 PR #4861/#4862，建议加速评审闭环 |
| [#4346](https://redirect.github.com/a2ui-project/a2ui/issues/4346) | P2 bug | 约 26 天 | 跨版本校验缺口，无 fix PR |
| [#4495](https://redirect.github.com/a2ui-project/a2ui/issues/4495) | P2 bug | 约 16 天 | 浏览器导入阻断，影响 SDK 部署面 |
| [#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620) | P1 feature | 12 天，10 评论 | 讨论最热但卡在 needs-team-input，**建议团队尽快给出决策**，其关联集群（#4619/#4623/#4627）等待统一方向 |

---

**健康度小结**：今日数据显示 a2ui 处于 **v1.0 冲刺期的强势推进阶段**——单日 7 个大型功能 PR 落地、规范分歧批量闭环、样本体系完成重构，贡献节奏由核心维护者（ditman、polina-c、gspencergoog）与外部贡献者（josemontespg、jacobsimionato、mogera551）共同驱动，社区参与结构健康。主要风险点集中在：P1 积压 #2420 长期未处理、文档漂移拉高新手门槛、以及 `@a2ui/agent` 的浏览器兼容限制。若 Foundation Catalog 系列与 #4620 会话恢复能力在近期落地，项目将具备完整的"规范 + 实现 + 恢复鲁棒性"三件套。

*数据说明：PR 评论数在源数据中不可用，热度排序基于 Issue 评论数；"已合并/关闭"共 17 个 PR，其中 12 个未在本日快照中展示明细。*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目日报

**仓库：** [thesysdev/openui](https://github.com/thesysdev/openui) | **报告日期：** 2026-12-17 | **数据窗口：** 过去 24 小时（12-16 ~ 12-17）

---

## 1. 今日速览

过去 24 小时项目保持**高活跃度**：17 个 PR 更新（其中约 13 个为 12-16 单日新开，13 个在途待审，4 个关闭），另有 4 个新开 Issue（全部为 enhancement），无新版本发布。贡献方向高度聚焦于两条主线：**OpenUI Lang（lang-core）解析器**（2 个提案 Issue + 2 个修复 PR）与 **Swift 渲染器/widget 生态**（1 个架构级 PR + 1 个配套 Issue），其余分布于文档、示例、CLI 与集成层修复。贡献者结构健康，既有 thesys 团队成员与自动化机器人（[thesys-pr-creator[bot]](https://redirect.github.com/thesysdev/openui/pull/1992)），也有约 8 位独立贡献者提交内容。Changesets 版本 PR [#1992](https://redirect.github.com/thesysdev/openui/pull/1992) 处于待合并状态，预示一次 npm 发版已在筹备。需留意的健康度信号：今日 Issue 关闭数为 0，且全部新 Issue 评论数为 0，issue 侧的分流回应节奏明显落后于 PR 侧。

---

## 2. 项目进展

今日共 4 个 PR 关闭（数据未区分"合并"与"关闭未合并"，其中 3 个为当日开当日关，快速落地可能性高）：

- **[#1730](https://redirect.github.com/thesysdev/openui/pull/1730)** `feat(server): toolChoice: "none"` — 历时 3 周（11-26 开启）的功能 PR 今日关闭。该能力使 `defineDashboard` 跳过工具调用与脚本执行，仅凭 prompt + 工具定义 + 样例输出**单次请求**完成 dashboard 构建，可显著降低构建延迟与 token 成本。建议在仓库确认最终是合并还是终止。
- **[#1986](https://redirect.github.com/thesysdev/openui/pull/1986)** templates + CLI 引导 coding agent 自行执行 `generate-api-key` — 修复 agent 场景下 onboarding 断裂（此前 agent 要么静默超时跑 key 生成、要么误报"应用就绪"），当日关闭。
- **[#1994](https://redirect.github.com/thesysdev/openui/pull/1994)** Gemini 4 Neon 默认低 reasoning 的文档指引 — 为用户明确降本路径，当日关闭。
- **[#1993](https://redirect.github.com/thesysdev/openui/pull/1993)** Reliability setup prompt 补充 verify 步骤 — 小型文档补丁，当日关闭。

**整体判断：** 项目呈"文档/模板小步快跑 + 语言内核攻坚并行"的节奏。在途 13 个 PR 中包含多项阻断性修复，配合待合并的版本 PR [#1992](https://redirect.github.com/thesysdev/openui/pull/1992) 与模板同步 PR [#1988](https://redirect.github.com/thesysdev/openui/pull/1988)，**下一版本的内容池已基本就绪**。

---

## 3. 社区热点

今日无高互动讨论串（4 个新 Issue 评论与 👍 均为 0），以下按内容权重排序：

- **[#2000](https://redirect.github.com/thesysdev/openui/issues/2000)** — 来自 [supermemory](https://supermemory.ai)（agent 记忆 API 厂商）的开发者主动跟进与维护者的私信承诺，提议在 booking assistant cookbook 中加入"记住回头客"的跨线程记忆示例。这是**明确的生态合作信号**：外部基础设施厂商寻求官方 cookbook 集成，属低成本高收益提案。
- **[#2001](https://redirect.github.com/thesysdev/openui/issues/2001)** / **[#1995](https://redirect.github.com/thesysdev/openui/issues/1995)** — ameyaditya-oai 连发两个 lang-core 重量级提案，且描述显示其团队已将 OpenUI Lang 用于**整屏生产应用**（tabs + lists + 约 10 种卡片、30+ 语句），属高价值一线反馈。
- **[#1989](https://redirect.github.com/thesysdev/openui/issues/1989)** — winstondu 提出 `@Each` 稳定 item ID，同一贡献者还提交了 Swift 架构 PR [#1985](https://redirect.github.com/thesysdev/openui/pull/1985)，"Issue + 配套实现"的深度投入组合。

---

## 4. Bug 与稳定性

今日无崩溃/回归类报告，问题集中于解析器、协议与 DX 层。按严重程度排列（**所有 fix PR 均未合并，且今日无发版，相关缺陷在下一次合并+发版前仍存在于线上版本**）：

| 严重度 | 问题 | 修复状态 |
|---|---|---|
| 🔴 高 | **[#1990](https://redirect.github.com/thesysdev/openui/pull/1990)**（对应 issue [#1980](https://redirect.github.com/thesysdev/openui/issues/1980)）：引用未解析或成环时解析器在每处引用重复展开，解析时间与堆内存随源码规模**指数级增长**，存在挂起/OOM 风险 | fix PR 待合并（含 memoization） |
| 🔴 高 | **[#1974](https://redirect.github.com/thesysdev/openui/pull/1974)**：spec 的 `promptOptions` 被复制进 `chatLibrary`，OpenUI Cloud 直接返回 400，**阻断** `openui generate --spec` 主流程 | fix PR 待合并（已等 2 天） |
| 🟠 中 | **[#1991](https://redirect.github.com/thesysdev/openui/pull/1991)**（对应 issue [#1978](https://redirect.github.com/thesysdev/openui/issues/1978)）：模型注释/类赋值语句吞噬后续语句，破坏生成 UI 正确性 | fix PR 待合并 |
| 🟠 中 | **[#1998](https://redirect.github.com/thesysdev/openui/pull/1998)**：无来源支撑的 `[n]` 引用标记被静默删除，UI **内容丢失** | fix PR 待合并 |
| 🟠 中 | **[#1989](https://redirect.github.com/thesysdev/openui/issues/1989)**：`@Each` 按位置而非 item 身份匹配，列表插入/重排时行状态错乱 | **尚无专属 fix PR** |
| 🟡 低 | **[#1953](https://redirect.github.com/thesysdev/openui/pull/1953)**：Intelligent UI QA 修复（闪卡翻面时机、`$names[0]`/`$form.name` 字段绑定读写） | fix PR 待合并 |
| 🟡 低 | **[#1997](https://redirect.github.com/thesysdev/openui/pull/1997)**：示例工程将真实错误统一吞为 "An error occurred"，密钥错误与限额耗尽不可区分 | fix PR 待合并 |

---

## 5. 功能请求与路线图信号

- **OpenUI Lang 规模化**：[#2001](https://redirect.github.com/thesysdev/openui/issues/2001)（跨文件命名导入 + 参数化语句）与 [#1995](https://redirect.github.com/thesysdev/openui/issues/1995)（内置 Timer 语句，支持"30 秒无操作自动收起"类时间驱动状态）均来自整屏应用的真实诉求。叠加今日两个解析器修复（#1990、#1991），lang-core 是投入密度最高的模块，**这两项提案进入下一阶段路线图的可能性较高**。
- **Swift/widget 方向**：[#1985](https://redirect.github.com/thesysdev/openui/pull/1985) 拆分 app-only 产物、支持 WidgetKit 同步快照与跨进程点击处理，配合 [#1989](https://redirect.github.com/thesysdev/openui/issues/1989)，明确指向"OpenUI 渲染结果进入 iOS 桌面 widget/锁屏"的产品方向。
- **生态集成**：[#2000](https://redirect.github.com/thesysdev/openui/issues/2000) supermemory cookbook 合作提案，纳入官方示例的概率较大。
- **发版临近**：[#1992](https://redirect.github.com/thesysdev/openui/pull/1992)（Changesets 发版 PR）+ [#1988](https://redirect.github.com/thesysdev/openui/pull/1988)（模板/示例依赖同步）双双待合并，下一版本很可能打包在途的多项修复。
- **协议时效性**：[#1999](https://redirect.github.com/thesysdev/openui/pull/1999) 将 LangGraph 流式转发从已废弃的 v2 协议端点迁移至标准 `runs/stream`，此类上游跟进型迁移通常应优先合并，避免用户侧断裂。

---

## 6. 用户反馈摘要

（今日新 Issue 评论数均为 0，以下提炼自 issue 正文而非讨论串）

- **生产规模痛点**：有团队用 OpenUI Lang 编写整屏应用而非单条对话回复，单文件膨胀至 30+ 语句后"模型写、人改"的协作流难以为继（[#2001](https://redirect.github.com/thesysdev/openui/issues/2001)）——模块化是刚需。
- **时间维度缺失**：用户希望 UI 对时间流逝做出反应（如清单卡片 30 秒无勾选自动关闭），当前语言无法表达（[#1995](https://redirect.github.com/thesysdev/openui/issues/1995)）。
- **列表身份问题**：展开行、插入/重排时状态跟错行，用户明确期望按 item 身份而非位置匹配（[#1989](https://redirect.github.com/thesysdev/openui/issues/1989)）。
- **跨会话记忆**：booking assistant 新线程对回头客一无所知，需要接入记忆层（[#2000](https://redirect.github.com/thesysdev/openui/issues/2000)）。
- **Onboarding/DX 摩擦**：coding agent 用户在 API key 环节频繁卡壳（[#1986](https://redirect.github.com/thesysdev/openui/pull/1986)，已修复关闭）；示例掩盖真实错误加大排障成本（[#1997](https://redirect.github.com/thesysdev/openui/pull/1997)）；spec + `promptOptions` 组合被 Cloud 400 拒绝（[#1974](https://redirect.github.com/thesysdev/openui/pull/1974)）。

---

## 7. 待处理积压

- **[#1848](https://redirect.github.com/thesysdev/openui/pull/1848)**（Observability 页面重建）— 12-06 开启，**已挂起 11 天**，为今日数据中最老的待合并 PR，且叠加于 #1839 之上，审查链路较长，建议优先处理。
- **[#1912](https://redirect.github.com/thesysdev/openui/pull/1912)**（CLI 测试覆盖）— 12-10 开启，7 天未合并，但今日（12-17）仍有更新，说明作者在持续维护，需要维护者给出审查结论；关联旧 issue [#554](https://redirect.github.com/thesysdev/openui/issues/554)。
- **[#1974](https://redirect.github.com/thesysdev/openui/pull/1974)**（Cloud 400 修复）— 阻断用户主流程的修复已等待 2 天，建议提高合并优先级。
- **[#1953](https://redirect.github.com/thesysdev/openui/pull/1953)**（Intelligent UI QA 修复集）— 12-14 开启，3 天待合并。
- **Issue 侧零关闭**：今日 4 个新 Issue 均无人回应；#1991、#1990 分别引用的 [#1978](https://redirect.github.com/thesysdev/openui/issues/1978)、[#1980](https://redirect.github.com/thesysdev/openui/issues/1980) 尚未关闭——建议在对应 fix PR 合并时同步关闭源 issue，避免积压。

---

*数据来源：GitHub API（过去 24 小时）。本报告基于 issue/PR 标题与正文摘要生成，PR "关闭"状态未区分合并与否，关键结论建议以仓库实际状态为准。*

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render 项目动态日报

**项目**: [vercel-labs/json-render](https://github.com/vercel-labs/json-render) · **日期**: 2026-12-17
**数据窗口**: 过去 24 小时 | PR 更新 18 条（关闭 9 / 待合并 9）· Issue 更新 0 条 · 新版本 0 个

---

## 1. 今日速览

过去 24 小时项目呈现典型的「PR 驱动、Issue 静默」单边活跃形态：18 条 PR 更新（9 条已合并/关闭、9 条待合并），Issue 无任何活动，无新版本发布。贡献高度集中——4 位贡献者中 [lahfir](https://github.com/vercel-labs/json-render/pulls?q=is:pr+author:lahfir) 贡献 15/18 条，主导了 **MCP 工具 schema 兼容性系列（#575–#578）** 与 **资源边界加固系列（#582–#585）** 两条主线，社区成员 ctate、SomSamantray、glennreyes 各贡献 1 条。今日（12-17）具体关闭了渲染预算系列 4 条 PR（#582–#585），其中 #585 提及通过了全部 2,387 条沙箱测试，表明合入门槛保持严格。整体健康度良好：系列化修复在 3–4 天内全部落地、无 Issue 积压、变更持续积累但尚未切版，项目处于活跃维护、临近一次小版本发布的阶段。

## 2. 版本发布

本日无新版本发布。值得注意的是，窗口内关闭的 9 条修复（含 Gemini/OpenAI 工具调用兼容、资源上限、终端安全加固）均未随 Release 分发，用户暂无法通过升级获得修复（详见第 8 节建议）。

## 3. 项目进展

过去 24 小时关闭 9 条 PR，可归入三条清晰主线：

**A. MCP 工具 schema 加固系列（#575–#578，明确的 4 部分系列，已全部关闭）**
- [#575](https://redirect.github.com/vercel-labs/json-render/pull/575)：可空 catalog prop 不再被标记为必填，调用方可省略而渲染器仍收到 `null` —— 消除逐字段显式传 `null` 的摩擦。
- [#576](https://redirect.github.com/vercel-labs/json-render/pull/576)：flat-tree 工具接受模型以 JSON 字符串形式序列化的 `spec` 参数，合法调用不再被拒。
- [#577](https://redirect.github.com/vercel-labs/json-render/pull/577)：解包 Zod union 校验错误并按 catalog 名称格式化，替代 bare `Invalid input`，错误可诊断。
- [#578](https://redirect.github.com/vercel-labs/json-render/pull/578)：消除 flat-tree 工具 schema 的递归 `$ref` 循环并压缩 `$defs`，修复 **Gemini 与 OpenAI 工具调用失败/超限**，同时保留严格运行时 Zod 校验。

**B. 资源边界与预算系列（#582–#585，今日全部关闭）**
- [#582](https://redirect.github.com/vercel-labs/json-render/pull/582)：图片组件（含 repeat 实例与自定义 registry 组件）的解析后 props 先经 catalog schema 校验再调用。
- [#583](https://redirect.github.com/vercel-labs/json-render/pull/583)：repeat 场景的图片 props 一致计入共享渲染预算，堵住资源记账缺口。
- [#584](https://redirect.github.com/vercel-labs/json-render/pull/584)：chat spec 物化时缓存 source-shape 校验、优先检查已访问输出键，约束子引用物化的工作量。
- [#585](https://redirect.github.com/vercel-labs/json-render/pull/585)：MCP form-schema 校验诊断受限额、路径与值截断，到达预算即停止。

**C. 终端安全加固（社区贡献）**
- [#571](https://redirect.github.com/vercel-labs/json-render/pull/571)（ctate）：解码命名字符实体改用 `Object.hasOwn` 防止 `&constructor;` 类继承键替换；新增 `sanitizeTerminalUrl` 清除 C0/C1 控制字符，统一应用于 ink `Link` 与 tui 链接输出。

**进展评估**：本窗口关闭量约占近期 PR 总量的一半，MCP 主流供应商互操作性恢复 + 四个子系统获得可预测资源上限 + 一个安全修复，是生产就绪度上的一次实质性跃升；核心流式/类型系统质量问题已由待合并 PR 接续（见第 5 节）。

## 4. 社区热点

今日 Issue 区零活动、所有 PR 反应数为 0、评论数据缺失，**无可衡量的讨论热度**。社区参与信号完全来自 3 位外部贡献者的 PR：

- [#616](https://redirect.github.com/vercel-labs/json-render/pull/616)（glennreyes，待合并）：为 `render-ui` / `render-image` 添加 `readOnlyHint` 注解。背后诉求明确——MCP 客户端依据该提示决定是否跳过用户确认，当前缺失导致**只读渲染工具在 agent 工作流中每次调用都触发不必要的确认弹窗**，是真实的 agent UX 摩擦。
- [#617](https://redirect.github.com/vercel-labs/json-render/pull/617)（SomSamantray，待合并）：向 `@json-render/react` 的 server components 传递 `element: ServerElementInfo`（`{ key, type, repeatIndex? }`）。诉求：RSC 场景下按元素身份与 repeat 位置差异化渲染，反映深度用户正在服务器组件关键路径上使用该项目。
- [#571](https://redirect.github.com/vercel-labs/json-render/pull/571)（ctate，已关闭）：终端输出安全加固，表明存在安全敏感的 TUI 部署场景用户。

## 5. Bug 与稳定性

今日 **0 条用户通过 Issue 报告的 Bug**（Issue 区无活动）；问题面全部来自 PR 修复与在修内容，按严重程度排列：

**已修复（窗口内关闭）**

| 严重度 | 问题 | PR |
|---|---|---|
| 高 | 递归 `$ref` 循环与超大 `$defs` 导致 Gemini/OpenAI 工具调用失败或超限 | [#578](https://redirect.github.com/vercel-labs/json-render/pull/578) |
| 高 | 模型将 `spec` 序列化为 JSON 字符串时 flat-tree 工具拒绝合法调用 | [#576](https://redirect.github.com/vercel-labs/json-render/pull/576) |
| 中高 | 终端 URL 安全：命名实体解码可被子类继承键污染（`&constructor;`）；链接含 C0/C1 控制字符 | [#571](https://redirect.github.com/vercel-labs/json-render/pull/571) |
| 中 | 可空 prop 被标记必填，迫使调用方逐字段传 `null` | [#575](https://redirect.github.com/vercel-labs/json-render/pull/575) |
| 中 | 图片组件 props（含 repeat/自定义组件）未校验即调用；repeat props 未计入渲染预算 | [#582](https://redirect.github.com/vercel-labs/json-render/pull/582) / [#583](https://redirect.github.com/vercel-labs/json-render/pull/583) |
| 中 | chat 物化重复校验子数组；MCP schema 诊断无上限；union 错误无诊断信息 | [#584](https://redirect.github.com/vercel-labs/json-render/pull/584) / [#585](https://redirect.github.com/vercel-labs/json-render/pull/585) / [#577](https://redirect.github.com/vercel-labs/json-render/pull/577) |

**在修（fix PR 已提交、待合并）**

| 严重度 | 问题 | 修复 PR |
|---|---|---|
| 高 | 流式 `state` 数组原地变更 + 浅拷贝重发布，`StateProvider` 看到同一引用，**repeat 列表在流结束前始终为空** | [#614](https://redirect.github.com/vercel-labs/json-render/pull/614) ✅ 已有 fix |
| 高 | `zod` 同时声明于 dependencies 与 peerDependencies，与消费方 Zod 4.4+ 双实例安装，触发 `_zod.version.minor` 类型错误，影响下游构建 | [#607](https://redirect.github.com/vercel-labs/json-render/pull/607) ✅ 已有 fix |
| 中高 | 模型在 JSONL patch 行尾多输出 `}`/`]` 导致整行被丢弃（Ink/RN 各自维护重复恢复逻辑，核心缺失） | [#611](https://redirect.github.com/vercel-labs/json-render/pull/611) ✅ 已有 fix |
| 中 | `s.ref()` 等将路径字面量拓宽为 `string`；示例生成读 Zod 3 `def.value` 而非 Zod 4 `def.values[0]` | [#615](https://redirect.github.com/vercel-labs/json-render/pull/615) ✅ 已有 fix |
| 中 | patch `path`/`from` 非字符串抛 `TypeError`、畸形行静默丢弃、无统一诊断 | [#609](https://redirect.github.com/vercel-labs/json-render/pull/609) ✅ 已有 fix |
| 中 | prompt 硬编码未注册的 `Card`/`Select`/`loadCities` 示例并指示模型编造数据 | [#612](https://redirect.github.com/vercel-labs/json-render/pull/612) ✅ 已有 fix |

**稳定性结论**：无崩溃/回归类 Issue 上报；核心风险集中在「流式正确性（#614）」与「包安装兼容性（#607）」两点，且均已有修复方案待合入，修复响应速度健康。

## 6. 功能请求与路线图信号

待合并 PR 中有 4 条 `feat`，是下一版本最直接的路线图信号：

- [#608](https://redirect.github.com/vercel-labs/json-render/pull/608)：`generatePrompt` 重构为命名 section 注册表（format/examples/state/components/actions/rules），支持组件与 section 过滤——指向**更小、可裁剪的 prompt**，服务于 token 成本与上下文受限模型，纳入下版本概率高。
- [#609](https://redirect.github.com/vercel-labs/json-render/pull/609)：SpecStream 显式行结果 + 共享 patch 校验器 + 统一诊断——可观测性主题。
- [#611](https://redirect.github.com/vercel-labs/json-render/pull/611)：有界尾部定界符修复（至多 8 字符）移植入 core 并移除渲染器重复实现——架构收敛信号。
- [#617](https://redirect.github.com/vercel-labs/json-render/pull/617)（社区）：server components 元数据传递；[#616](https://redirect.github.com/vercel-labs/json-render/pull/616)（社区）：MCP `readOnlyHint`——均为外部真实需求，且改动面小、易合入。

**综合判断**：#575–#578 标注「Part N of 4」说明存在有规划的 MCP schema 系列工程，现已全部落地；紧随的预算/边界系列 + prompt 可组合性重构，指向下一版本的三大主题：**MCP 互操作、可预测资源上限、prompt 可组合性**。当前 9 条 open PR 已就绪待评审，具备集中合入后切一次 minor 版本的条件。

## 7. 用户反馈摘要

今日 0 条 Issue、PR 评论数据缺失，**无法直接提取用户评论**；以下痛点从 PR 描述（通常源于真实使用场景）反向推断，可信度中高：

- **真实 LLM 输出与严格校验的摩擦是最大痛点**：模型把 `spec` 参数序列化为 JSON 字符串（#576）、行尾多打 `}`/`]`（#611）、被系统提示引导编造样例数据（#612）——三个修复均针对与真实模型行为不匹配的问题。
- **供应商兼容性**：Gemini/OpenAI 工具调用被 schema 循环破坏（#578），说明用户在多供应商 agent 环境中部署。
- **依赖升级冲突**：Zod 4.4+ 消费方遭遇双安装类型错误（#607），反映项目被集成于较新的依赖树中。
- **流式体验**：流式期间 repeat 列表空白（#614）直接影响终端用户对「打字机效果」的感知。
- **Agent 信任流程**：`readOnlyHint` 缺失导致每次只读渲染调用都弹确认（#616）。
- **满意信号**：外部贡献者提交安全加固（#571）、RSC 元数据（#617）等高质量 PR，表明深度用户在关键路径上依赖并反哺项目，而非浅尝辄止。

## 8. 待处理积压

- **Issue 积压：无。** Issue 区今日零活动，不存在长期未响应 Issue。
- **PR 积压：轻度、非陈旧。** 9 条 open PR 均创建于 12-16，最久仅 1 天，无长期挂起项。但需提醒：
  1. **评审瓶颈风险**：7/9 条 open PR 由 lahfir 本人提交（#607–#615 系列），存在「自产待审」集中风险，建议团队其他维护者尽快评审，优先高影响的 [#614](https://redirect.github.com/vercel-labs/json-render/pull/614)、[#607](https://redirect.github.com/vercel-labs/json-render/pull/607)、[#611](https://redirect.github.com/vercel-labs/json-render/pull/611)。
  2. **社区 PR 待响应**：[#616](https://redirect.github.com/vercel-labs/json-render/pull/616)、[#617](https://redirect.github.com/vercel-labs/json-render/pull/617) 为外部贡献且尚无评论数据记录，及时给出反馈对维持社区参与度尤为重要。
  3. **未发布的已合入修复**：9 条已关闭修复（含供应商兼容与安全加固）未随版本分发，建议尽快切一次 patch/minor 版本，避免用户停留在已知缺陷上。
  4. **数据源缺口**：本日所有 PR 的评论数为 `undefined`，无法评估评审响应时长与讨论深度，建议修复日报数据源字段。

---

*数据说明：PR 状态 CLOSED 未区分 merged/closed，本报告以「已合并/关闭」表述；评论与 Issue 数据以源数据为准（今日均为空/缺失）。*

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目动态日报

**仓库**：[CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) | **报告日期**：2026-12-17 | **数据窗口**：过去 24 小时

---

## 一、今日速览

过去 24 小时，CopilotKit 无新版本发布（近期亦无 Release 记录），仓库共 17 条 PR 更新（16 条待合并、1 条已关闭）、2 条 Issue 关闭，新增 Issue 为 0。开发侧节奏强劲：仅 12-16 单日即新开 8 条 PR，覆盖文档重构、依赖安全、Spring 生态升级与 react-core 修复，涉及 tylerslaton、dustywusty、MuhammadZaeem500 等 9 位贡献者，且多条 PR 带 Claude Code 生成标注，AI 辅助开发已是该仓库常态。唯一状态变更的 PR [#8809](https://redirect.github.com/CopilotKit/CopilotKit/pull/8809) 连同关联 Issue [#8786](https://redirect.github.com/CopilotKit/CopilotKit/issues/8786) 一并了结 showcase 探测盲区；悬置约 9 个月的升级崩溃报告 [#3463](https://redirect.github.com/CopilotKit/CopilotKit/issues/3463) 同日关闭。整体判断：项目处于“文档与安全整备期”，维护活跃度高、社区以代码贡献替代报障，但 16 条待合并 PR（含一条 92 天的运行时重构）形成明显评审积压。

---

## 二、项目进展

**今日关闭（1 PR + 2 Issue）**

- [PR #8809](https://redirect.github.com/CopilotKit/CopilotKit/pull/8809)（fix(showcase)：通过公开主题按钮验证 frontend tools）关闭，同步关闭 [Issue #8786](https://redirect.github.com/CopilotKit/CopilotKit/issues/8786)。该 PR 历经两轮评审（12-15 第二轮），期间还需处理 `SHOWCASE_PUBLIC_URL` 未设置时 staging 复现 Cloudflare HTTP 403 挑战的干扰。落地价值：showcase 自动化探测从“向聊天框打字”升级为“像真实访客一样点击预览 iframe 中的按钮”，堵住了建议按钮失效却无法被发现的验证盲区。
- [Issue #3463](https://redirect.github.com/CopilotKit/CopilotKit/issues/3463)（runtime server 启动崩溃）在悬置 274 天后关闭，未见关联修复 PR，推断为已被后续版本消化或不再可复现。

**进行中（16 条 open PR，按主题分组）**

1. **文档大重构（7 层 PR stack，tylerslaton 主导，今日 4 条有更新）**
   - [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)：站内搜索按页面排序重做——此前搜 "mastra" 会把 Intelligence 页排在 Mastra 文档之上、搜 "human in the loop" 完全不返回 HITL 页面；
   - [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)：为 Vue / Angular / React Native / React SPA 补齐真实的框架级 quickstart，并淘汰框架 landing 页（此前选 Vue+LangGraph 时 URL 变了、页面仍是 BuiltInAgent 指南）；
   - [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456)：为 Vue 子代理页补上完整 `DelegationLog.vue` 前端示例；
   - [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)：补全 Python quickstart（azure-identity 依赖、`single_user=True` 绑定 loopback、fail-closed 的 `authorization_scope_resolver`）；
   - [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483)：仅为让 Railway 生成全栈 docs 预览的栈顶 PR，明确标注 **do not merge**。
2. **安全与依赖卫生（dustywusty）**：[#8838](https://redirect.github.com/CopilotKit/CopilotKit/pull/8838) 清除 Aikido 报告的 critical 级依赖漏洞；[#8843](https://redirect.github.com/CopilotKit/CopilotKit/pull/8843) 指引 Intelligence 自托管安装使用 Helm chart 0.18.13+（明确规避 0.18.11/0.18.12）；[#8840](https://redirect.github.com/CopilotKit/CopilotKit/pull/8840) 将 Spring AI showcase 从已 EOL 的 Spring Boot 3.5.16/6.2 升至 Spring Boot 4.2 / Spring 7.1 / Tomcat 11 / Spring AI 2.1，并改用 Maven Central 的 AG-UI Java SDK。
3. **react-core 修复与增强**：[#8844](https://redirect.github.com/CopilotKit/CopilotKit/pull/8844)（MuhammadZaeem500）保留 Automatic Learning 禁用时的赞/踩选中态与 `aria-pressed`；[#8824](https://redirect.github.com/CopilotKit/CopilotKit/pull/8824) 为 HITL `respond()` 增加 per-call `followUp` 覆盖；社区侧 [#8796](https://redirect.github.com/CopilotKit/CopilotKit/pull/8796)（MiirzaBaig）修复 `useConfigureSuggestions` 忽略 Provider `agentId` 的问题。
4. **渠道与示例**：[#8842](https://redirect.github.com/CopilotKit/CopilotKit/pull/8842) Teams Adaptive Cards 支持可选 Image 尺寸；[#8841](https://redirect.github.com/CopilotKit/CopilotKit/pull/8841) A2UI Playground 头部增加 Canvas demo 入口；[#8839](https://redirect.github.com/CopilotKit/CopilotKit/pull/8839) 修复 reskinnable-demo 工具活动窗口顺序错乱；[#8845](https://redirect.github.com/CopilotKit/CopilotKit/pull/8845) 社区修正文档中弃用 skill 的替换说明。

**推进幅度**：本日窗口内无确证合并（数据未区分 #8809 为 merged 或 closed），净变化为“+8 条新 PR、消化 1 PR + 2 Issue”。16 条待合并 PR 构成下一波变更蓄水池；文档栈一旦按序合入，将显著改善新用户的上手体验，是当前最大的可预期增量。

---

## 三、社区热点

本日评论量整体偏低（Issue 端合计仅 3 条评论，PR 评论数未披露），讨论最集中的两条：

1. **[Issue #3463](https://redirect.github.com/CopilotKit/CopilotKit/issues/3463)（2 条评论，跨度 9 个月）**：用户从 1.51.2 升级 1.54.0 后 `tsx server/server.ts` 直接崩溃（`Cannot find module './src/core'）。诉求是版本升级的向后兼容与发布质量——自托管用户对这类打包/模块解析问题最敏感。
2. **[PR #8809](https://redirect.github.com/CopilotKit/CopilotKit/pull/8809) / [Issue #8786](https://redirect.github.com/CopilotKit/CopilotKit/issues/8786)（至少两轮评审，12-12 提出、12-16 收尾）**：诉求是 showcase 演示站的端到端验证真实性。原探测只向聊天输入打字，按钮坏了测不出；目标是让探测像访客一样经公开预览 iframe 点击按钮，过程中还需绕开 Cloudflare 403 挑战。背后逻辑清晰：showcase 是 CopilotKit 的获客门面，按钮级失效直接损伤产品可信度。

隐性热点：tylerslaton 的文档栈系列自 11-10 起已迭代 5 周，PR 描述中列举了大量真实搜索/导航失败案例，说明“文档可用性”是当前反馈密度最高的主题。

---

## 四、Bug 与稳定性（按严重程度降序）

| 级别 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| 高（安全） | Aikido 报告的多项 critical 依赖漏洞（Spring 侧需框架迁移） | 处置中 | [#8838](https://redirect.github.com/CopilotKit/CopilotKit/pull/8838)，Spring 项由 [#8840](https://redirect.github.com/CopilotKit/CopilotKit/pull/8840) 承接 |
| 高（稳定性，已了结） | [#3463](https://redirect.github.com/CopilotKit/CopilotKit/issues/3463) 升级后 runtime 启动崩溃 | Issue 已关闭，无关联 fix PR | — |
| 中高（核心功能） | `useConfigureSuggestions` 忽略 Provider 的 `agentId`，chat 外回退 `"default"`，动态配置下等待永不注册的 agent，建议功能整体失效 | 修复中 | [#8796](https://redirect.github.com/CopilotKit/CopilotKit/pull/8796)（12-13 开出） |
| 中（UI/无障碍） | [#8820](https://redirect.github.com/CopilotKit/CopilotKit/issues/8820) Automatic Learning 禁用时赞/踩选中态与 `aria-pressed` 丢失 | 修复中 | [#8844](https://redirect.github.com/CopilotKit/CopilotKit/pull/8844) |
| 中（自托管运维） | Intelligence chart 0.18.11/0.18.12 存在缺陷，文档明确“勿用” | 文档规避 | [#8843](https://redirect.github.com/CopilotKit/CopilotKit/pull/8843) |
| 中低（示例） | [#7404](https://redirect.github.com/CopilotKit/CopilotKit/issues/7404) 虚拟化列表下 mount 顺序 ≠ 消息顺序，工具活动窗口内容错乱 | 修复中 | [#8839](https://redirect.github.com/CopilotKit/CopilotKit/pull/8839) |
| 低（文档） | 弃用 skill 的替换说明过期 | 修复中 | [#8845](https://redirect.github.com/CopilotKit/CopilotKit/pull/8845) |

**结论**：所有已知缺陷均有对应 open PR 处置，无“裸奔”问题；安全项已进入流程。今日零新增 Bug 报告。

---

## 五、功能请求与路线图信号

本日无纯功能请求型 Issue，信号主要来自 feat 类 PR 与维护动作：

1. **HITL 控制粒度**：[#8824](https://redirect.github.com/CopilotKit/CopilotKit/pull/8824) 让 `respond()` 支持 per-call `followUp` 覆盖——HITL API 正从“工具级静态配置”走向“调用级动态控制”，大概率随下个 minor 版本落地。
2. **多渠道输出适配**：[#8842](https://redirect.github.com/CopilotKit/CopilotKit/pull/8842) 打磨 Teams Adaptive Cards 的图像尺寸映射，`channels-*` 系列是持续投入方向。
3. **多框架一等公民**：[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) + [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) 显示 Vue（API 已迭代至 v2）、Angular、React Native 的内容在系统性补齐——多框架支持从宣传页转向实质交付。
4. **A2UI 生态**：[#8841](https://redirect.github.com/CopilotKit/CopilotKit/pull/8841) 打通 Playground → Canvas demo 动线，A2UI 仍是重点推广资产。
5. **Java 生态官方化**：[#8840](https://redirect.github.com/CopilotKit/CopilotKit/pull/8840) 引入 Maven Central 的 AG-UI Java SDK + Spring AI 2.1。
6. **自托管安全基线抬升**：[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)（fail-closed authorization、loopback 绑定）、[#8843](https://redirect.github.com/CopilotKit/CopilotKit/pull/8843)、[#8838](https://redirect.github.com/CopilotKit/CopilotKit/pull/8838)。

**下版本优先级推测**：小而关键的 react-core 修复（#8796、#8844）与安全清理（#8838）最可能先行合入；文档栈体量大、依赖合并顺序，预计成批落位；#7209 若无评审推进将继续排队。

---

## 六、用户反馈摘要

- **升级路径痛点**（[#3463](https://redirect.github.com/CopilotKit/CopilotKit/issues/3463)，itzhoujun）：跨版本升级即崩溃、且以 `tsx` 自跑 server 的用法暴露了打包兼容性问题——自托管用户对升级成本最敏感。
- **演示质量诉求**（[#8786](https://redirect.github.com/CopilotKit/CopilotKit/issues/8786)，contextablemark）：自动化探测覆盖不了访客实际点击路径，质量工程要求“演示路径”端到端真实。
- **文档摩擦**（由 #8432/#8486 维护者自述反推）：搜索驴唇不对马嘴、框架组合路由名不副实、示例代码缺失——是新人上手的真实断点，也是本轮重构的靶心。
- **细节体验**（[#8820](https://redirect.github.com/CopilotKit/CopilotKit/issues/8820)，经 #8844 转述）：用户对 UI 状态保持与无障碍属性有明确期望。
- **满意度侧写**：零新增抱怨型 Issue，社区贡献者提交了 5 条修复/功能 PR（#8796、#8842、#8839、#8845、#8841），核心用户群“以 PR 代替 bug 报告”，参与健康度良好。

---

## 七、待处理积压

提醒维护者关注：

1. **[PR #7209](https://redirect.github.com/CopilotKit/CopilotKit/pull/7209)**（refactor(runtime)：`policyFor` 统一 header 转发策略）——2026-09-16 开出，**92 天未合并**，12-16 仍有更新但无结论。该重构横跨 `/run`、`/suggest`、`/connect` 三个处理器且涉及安全语义，悬置越久冲突面越大，建议优先排期评审。
2. **[PR #8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)**（Python quickstart 安全补全）——已 37 天，12-17 刚有更新，或接近完成，建议收口。
3. **文档栈** [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) / [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) / [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) / [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483)——28~30 天，7 层 stack 依赖严格合并顺序；特别注意 #8483 标注 "do not merge"，误合将污染 main。
4. **新近社区 PR** [#8796](https://redirect.github.com/CopilotKit/CopilotKit/pull/8796)（4 天）、[#8824](https://redirect.github.com/CopilotKit/CopilotKit/pull/8824)（2 天）建议尽快评审，保持贡献者热度。
5. Open Issue 端无长期未响应项（本日窗口内 Issue 全部为关闭状态）。

---

**健康度小结**：开发吞吐强（单日 8 条新 PR、9 位贡献者）、缺陷响应闭环完整、无版本发布风险；主要风险点是评审带宽——16 条 open PR 中 3 条已超一个月，长栈文档重构与 92 天的运行时重构是当前最需要维护者注意力的两处。

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*