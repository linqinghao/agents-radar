# 生成式 UI 生态日报 2026-12-12

> Issues: 44 | PRs: 196 | 覆盖项目: 4 个 | 生成时间: 2026-12-12 14:05 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告（2026-12-12）

**覆盖项目**：a2ui · OpenUI · json-render · CopilotKit

---

## 1. 生态全景

生成式 UI 赛道已完成从“概念验证”到“分层工程化”的跃迁：四个头部项目分别占据**协议规范层**、**生成语言/中间格式**（a2ui 之外的 OpenUI Lang 与其适配器体系）、**渲染运行时**（json-render）、**端到端应用框架**（CopilotKit）四个生态位，角色分化清晰且已出现实质互操作——CopilotKit 内嵌 A2UI Playground、a2ui 打通 A2A 协议、json-render 深度桥接 MCP。全生态呈现三大共同主题：**流式渲染体验、不可信内容安全、token 成本**，表明行业关注点正从“能否生成”转向“生成得安全、便宜、实时”。唯一的全生态共性瓶颈是 **review 带宽**——四个项目无一例外报告评审积压，而社区修复质量普遍达到可合并水平。总体判断：赛道进入**生产就绪竞赛期**。

---

## 2. 各项目活跃度对比

| 项目 | Issue 新开/活跃 | Issue 关闭 | PR 待合并 | PR 合并/关闭 | 当日 Release | 活跃度定性 |
|---|---|---|---|---|---|---|
| **CopilotKit** | 8 | 2 | 37 | 90 | 0 | 极高：收敛期，90 PR 集中关闭，疑似酝酿发版 |
| **a2ui** | 19 | 9（含 3 P1） | 40 | 10 | **3**（Python 三包连发） | 高：快闭环 + 多语言发版，Issue 净减 7 |
| **json-render** | 3（2 新开） | 1 | 6 | 8 | 0 | 中高：安全/MCP/架构三线并进，清理 6 周技术债 |
| **OpenUI** | 3 | 0 | 4 | 1 | 0 | 中：开发活跃、发布静默，4 修复 PR 全部待审 |

**体量参照**：以 Issue 编号规模粗估历史体量——CopilotKit（~8.8k）＞ a2ui（~4.8k）＞ OpenUI（~1.9k）＞ json-render（~0.6k）。json-render 是最年轻但单日产出密度最高的项目；CopilotKit 绝对量最大但相对其体量处于正常收敛节奏。

---

## 3. 共同关注的功能方向

| 方向 | 涉及项目与具体诉求 |
|---|---|
| **流式实时渲染** | a2ui #4627（Express 流式首屏长时间空白）、#4619（截断静默失败）；json-render #561（`partialSpec` 消除流式输入期间 iframe 空白）。两项目描述的本质是同一问题：**“边生成边渲染”是 LLM 交互的默认预期**，生成结束才出界面已被视为缺陷。 |
| **不可信内容安全** | a2ui：URL 安全 Wave 系列（#4114–4116）、数据绑定 Markdown 注入面（#4714）、CWE-79 修复关闭（#2294）；json-render：`sanitizeUrl`/`isSafeUrl`（#559）、终端 URL 控制字符加固（#571）、原型链保护；CopilotKit：Python quickstart 鉴权与 scope 配置补齐（#8309）。**“LLM 输出 = 不可信输入”正在成为行业共识**。 |
| **Token 成本与可观测** | json-render：braced call-tree 替换 RFC 6902 patch 信封（叠加 #439 位置化 JSON 约 60% token 节省路线）；a2ui：Express 紧凑格式 + `DecisionBlock` 紧凑推理格式；OpenUI：`onUsage` 回调透出 token 用量（#1078，3.5 个月诉求终获社区实现）。**输出格式即成本**已成设计约束。 |
| **Agent 协议互操作** | json-render：MCP elicitation 桥（#570）、`render-image`（#568）；a2ui：A2A 协议转换（adk 0.5.0 `assume_unknown_surfaces`）；CopilotKit：AG-UI + Claude Managed Agents + A2UI Playground（#8780）；OpenUI：OpenAI Responses API 适配器。生成式 UI 正式嵌入 **MCP / AG-UI / A2A / A2UI 协议栈**。 |
| **生产就绪工程化** | OpenUI 全线诉求（可观测、可测试、数据保真）；CopilotKit 输入校验系列（TTL 0、心跳 NaN、limit NaN）；a2ui 的 evals 质量门禁；json-render 将社区包 review 规则写入 CONTRIBUTING（#574）。 |
| **Review 带宽瓶颈** | 四项目全部报告：a2ui 40 PR 待合并、CopilotKit 37 PR、json-render 大 PR 评审周期可达 6 周（#438/#439 先例）、OpenUI “从无人修转为审得慢”。 |

---

## 4. 差异化定位分析

| 维度 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| **生态位** | 协议/规范层 | 生成语言 + 适配器 | React 渲染运行时 | 端到端应用框架 |
| **技术路线** | 多语言实现（Python/Dart/TS）、目录版本化与 schema 契约（UAX #31、catalogId 兼容承诺） | OpenUI Lang 中间格式 + 官方 adapter 体系 | JSON Spec 流 + React 组件渲染，正押注 braced call-tree 统一 7 包生成流 | 前端组件 + Runtime + Channels + 云服务，AG-UI 协议驱动 |
| **目标用户** | 协议实现方、跨平台渲染需求方（嵌入式、A2A 场景） | 在自有应用中集成 LLM UI 生成的开发者 | React/Next.js 技术栈、MCP 宿主与 Chat bot 开发者 | 构建生产级 copilot/agent 应用的产品团队 |
| **生态延伸** | LVGL（ESP32 嵌入式）、AgnosticUI、refy-design 三线接入 | Textual（Python 终端仪表盘） | Chat SDK 4.48 深度集成、MCP 原生模态 | Electron 桌面 starter、Vue/Angular/RN 一等公民化 |
| **当前阶段** | v1.0 稳定收尾（迁移长尾清理） | 生产就绪加固 | 架构演进期（默认输出格式切换） | 版本收敛 + 文档体系重塑 |

**关键差异**：a2ui 在为整个生态定义“契约的可预期性”（版本演进、ID 规则、schema 闭包）；OpenUI 把 OpenUI Lang 当作被程序化二次消费的结构化中间格式打磨；json-render 是 MCP/Chat 用例最活跃的渲染出口；CopilotKit 则在做框架级的市场覆盖（多框架平等化 + showcase 部署化）。

---

## 5. 社区热度与成熟度

- **CopilotKit**：最成熟、企业化运作。单日 90 PR 关闭、good first issue 管道高效（今日 6 个修复 PR 中 4 个来自外部贡献者）。**隐忧**：核心修复 #8075 挂起 6 周未合并、高危并发竞态 #6937 达 3 个月无在途方案——大体量项目的深层正确性问题修复节奏偏慢。
- **a2ui**：热度与治理质量俱佳。P1 四天闭环（#4666）、今日新开 bug 100% 配对 fix PR、外部贡献者持续涌入（hualu00、retz8 等"issue + fix 同日提交”）。**隐忧**：evals 门禁红灯（#4741 未 triage）、40 PR 评审积压抑制生态接入（AgnosticUI 挂近一个月）。
- **json-render**：Vercel Labs 式创新驱动，社区输入健康（lahfir 单日 8 PR），外部报告者可定位到具体行号并附可用修复。**隐忧**：tui 子包 48 小时内连爆 peer 依赖与运行时两类兼容问题，CI 矩阵存在盲区。
- **OpenUI**：体量最小、单日仅 8 项动态、0 Issue 关闭，但**社区贡献密度/质量比异常突出**（mr-codastic 一日两修、3.5 个月前的提案被社区直接实现）。当前矛盾是社区热情与官方审查吞吐的落差。

**成熟度梯度**：CopilotKit（成熟框架）＞ a2ui（规模化协议，向稳定过渡）＞ json-render（成长期 + 架构押注）＞ OpenUI（早期工程化加固）。

---

## 6. 值得关注的趋势信号

1. **协议分层正在成型，选型应看“层”而非“库”**。框架层消费协议层的实例已经出现（CopilotKit 的 A2UI Playground、a2ui 的 A2A、json-render 的 MCP 桥）。开发者选型时应优先评估协议兼容性（MCP/AG-UI/A2A），而非仅看组件丰富度——协议层项目正在赢得跨框架、跨设备的复用红利。

2. **流式首屏将从卖点变为门槛**。json-render `partialSpec` 与 a2ui #4627 描述的是同一用户预期：生成过程中界面必须渐进可见。自研方案若仍采用“生成完毕后一次性渲染”，将在体验对比中直接出局。

3. **安全模型收敛：LLM 输出按不可信输入处理**。URL 协议白名单、注入面收敛、原型链保护、终端凭据泄露（json-render #562 的 `snapshot.screen` 场景）在四项目同步推进。建议将 CWE-79、URL sanitize、无界资源防护纳入生成式 UI 方案的选型审计清单。

4. **Token 经济学驱动格式演进**。约 60% 节省的位置化 JSON、紧凑 DecisionBlock 等表明输出格式设计直接决定推理成本；配合 onUsage 类遥测，生产团队已进入精细化成本核算阶段。格式效率应作为长线持有项目的核心评估维度。

5. **Review 带宽是全生态天花板，贡献者机会窗口明确**。四项目评审积压一致，而带测试、带上下文的完整修复 PR 在所有项目中被快速吸收（a2ui 同日配对、OpenUI 社区一日两修）。json-render 将 review 规则写入 CONTRIBUTING 的治理做法值得各项目借鉴；对个人开发者，这是以最低沟通成本建立影响力的高性价比路径。

6. **渲染表面正在脱离 Web/React 假设**。ESP32（LVGL）、终端（tui、Textual）、桌面、Vue/Angular/RN 同时出现在今日动态中。格式/协议中立的项目在该趋势中卡位更优——组件目录化+ 规范确定性，将成为多表面时代的胜负手。

---

*数据口径说明：各项目 PR“已合并/关闭”状态部分未在数据源中区分（OpenUI #1804、CopilotKit 长周期 PR 存在推断成分），横向对比以趋势判断为主；活跃度数字均为 24 小时窗口内快照。*

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报 — 2026-12-12

---

## 1. 今日速览

过去 24 小时项目处于**高度活跃**状态：28 条 Issue 更新（19 新开/活跃、9 关闭）、50 条 PR 更新（40 待合并、10 已合并/关闭）、3 个新版本发布，且 9 个关闭 Issue 中含 3 个 P1 级，闭环速度可观。Python 侧单日连发三版（agent-sdk 0.14.1、agent-experimental 0.2.0、adk 0.5.0），发版节奏快于 Dart/TypeScript 侧（后者仍处于 PR 积压阶段）。今日两条主线清晰：**v0.9 → v1.0 迁移长尾清理**（默认版本残留、适配器粗糙边缘）与 **React/Angular 适配器 v1.0 兼容性问题集中暴露**（[#4755](https://redirect.github.com/a2ui-project/a2ui/issues/4755)、[#4757](https://redirect.github.com/a2ui-project/a2ui/issues/4757)，均同日出现配对 fix PR）。生态扩展热度持续，LVGL、refy-design、AgnosticUI 三条社区渲染器接入线并行推进。

---

## 2. 版本发布

今日发布 3 个版本，均为 Python 端，**均为向后兼容的功能新增/缺陷修复，无破坏性变更**。

### python/a2ui-agent-sdk v0.14.1（补丁版）
- 修复 `ExpressPromptGenerator` 提示词：模型在无需用户界面时将以**纯文本**回复，而非始终被指令要求输出 A2UI Express（关联 [#4675](https://redirect.github.com/a2ui-project/a2ui/issues/4675)、[#4692](https://redirect.github.com/a2ui-project/a2ui/pull/4692)）。
- **迁移提示**：使用 Express 格式的纯问答型 agent 升级后行为更自然，无需代码改动；该修复同时平息了 main 分支一次 evals 失败。

### python/a2ui-agent-experimental v0.2.0（次版本）
- 新增 `a2ui.experimental.decision.format` 子包：一种**目录无关（catalog-agnostic）的推理格式**，模型输出紧凑的 `DecisionBlock`，由 `ComposedDecisionSynthesizer` 合成 A2UI v1.0 消息。
- 合成策略分三级回退：`CatalogPreset` 模板优先 → 直接绑定目录组件 → 兜底方案（详见发布说明）。
- **注意事项**：experimental 包，API 尚未承诺稳定；配套文档已由 [#4738](https://redirect.github.com/a2ui-project/a2ui/pull/4738) 补充（决策模型指南 + Agent SDK 扩展页）。

### python/a2ui-adk v0.5.0（次版本）
- 为 `a2a.A2uiPartConverter.__init__` 与 `a2a.A2uiEventConverter.__init__` 新增 `assume_unknown_surfaces` 关键字参数。设为 `True` 时，无 `RendererState` 的转换器会对每次转换调用或流式响应使用全新 `RendererState` 进行表面推断。
- 面向 **A2A（agent-to-agent）协议转换**场景，默认行为不变。

---

## 3. 项目进展

**已合并/关闭的关键 PR**（数据窗口内 10 个，展示数据可见 3 个）：

| PR | 内容 | 意义 |
|---|---|---|
| [#4743](https://redirect.github.com/a2ui-project/a2ui/pull/4743) | fix(catalog): v1.0 基本目录 `length()` schema 接受数组 | **今日最重要修复**，关闭 P1 [#4666](https://redirect.github.com/a2ui-project/a2ui/issues/4666)（多选 ChoicePicker 与数字 TextField 校验被破坏） |
| [#4737](https://redirect.github.com/a2ui-project/a2ui/pull/4737) | fix(samples): Starlette 1.x 下 decision_playground 启动崩溃 | 社区贡献者 hualu00 修复，保障 ADK 样本可用 |
| [#4738](https://redirect.github.com/a2ui-project/a2ui/pull/4738) | docs: 决策模型指南 + Agent SDK 扩展页 | 配合 experimental 0.2.0 落地，消除"PyPI 已发布但文档缺位" |

**同日关闭的 9 个 Issue** 亮点（其余见第 5 节）：P1 schema 缺陷 #4666、P1 `DataModel.set` 部分突变 [#4628](https://redirect.github.com/a2ui-project/a2ui/issues/4628)、CWE-79 安全问题 [#2294](https://redirect.github.com/a2ui-project/a2ui/issues/2294)、evals 失败 #4675、Express prompt 更新表面规则 [#4621](https://redirect.github.com/a2ui-project/a2ui/issues/4621)、Dart per-call ValidationConfig [#4688](https://redirect.github.com/a2ui-project/a2ui/issues/4688)、跨核渲染器可访问性回退 [#4711](https://redirect.github.com/a2ui-project/a2ui/issues/4711)。

**今日新开 PR** 均为修复/治理向：[#4758](https://redirect.github.com/a2ui-project/a2ui/pull/4758)（React view 渲染）、[#4756](https://redirect.github.com/a2ui-project/a2ui/pull/4756)（AngularWcHost 挂载）、[#4759](https://redirect.github.com/a2ui-project/a2ui/pull/4759)（presubmit 跳过 generated 目录问题，对应 [#4705](https://redirect.github.com/a2ui-project/a2ui/issues/4705)）、[#4753](https://redirect.github.com/a2ui-project/a2ui/pull/4753)（foundation catalog schema 闭包标准化，涉及 #4728 引入的 `catalogs/foundation/v0_1`）、[#4754](https://redirect.github.com/a2ui-project/a2ui/pull/4754)（演化指南补 UAX #31 组件 ID 规则）、[#4752](https://redirect.github.com/a2ui-project/a2ui/pull/4752)（blueprint pin 同步）。

**净进展评估**：Issue 净减少 7 条（P1 净减少 2 条），项目整体处于 **v1.0 稳定化/收尾阶段**——从"功能铺开"转向"默认值清理 + 规范文档化 + 生态接入"，但 40 个待合并 PR 表明 **review 带宽已成为当前最大瓶颈**。

---

## 4. 社区热点

**评论最密集的 Issue：**

| Issue | 评论数 | 状态 | 背后诉求 |
|---|---|---|---|
| [#4415](https://redirect.github.com/a2ui-project/a2ui/issues/4415) | 7 | 已关闭 | v0.9.1 基本目录沿用 v0.9 的 `catalogId` 但内容已漂移——社区关注**版本演进时的兼容性契约**：共享 ID 意味着"同版本承诺"，漂移即违约 |
| [#4675](https://redirect.github.com/a2ui-project/a2ui/issues/4675) | 7 | 已关闭 | main 分支 evals 失败的处置过程——**evals 作为质量门禁的有效性**受关注，最终以 SDK prompt 修复收尾 |
| [#4666](https://redirect.github.com/a2ui-project/a2ui/issues/4666) | 4 | 已关闭 | P1 schema 缺陷的修复讨论，4 天闭环，社区对响应速度评价积极 |
| [#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420) | 4 | 开放 | web_core `DataModel` 接受无界列表索引导致序列化数据放大——**防御性输入校验**缺失，8 月至今未决，今日再度活跃 |
| [#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627) | 4 | 开放 | Express 流式输出中 `root` 定义在后导致首屏长时间空白——**流式实时渲染体验** |

**生态侧热点 PR**：[#4272](https://redirect.github.com/a2ui-project/a2ui/pull/4272)（AgnosticUI 多框架目录 + Lit/React/Vue 渲染器，开放近一个月仍 needs review）今日仍有活动；[#4644](https://redirect.github.com/a2ui-project/a2ui/pull/4644)（simple_chat 文本样本 + 自动刷新示例的 skill，P1 [#4183](https://redirect.github.com/a2ui-project/a2ui/issues/4183) 的载体）持续推进。

**模式观察**：热点议题集中在三类——规范确定性（catalogId、UAX #31）、质量门禁（evals）、流式体验（Express）。用户在意的不只是单点 bug，而是**协议契约的可预期性**。

---

## 5. Bug 与稳定性

按严重程度排列（标注 fix PR 状态）：

| Issue | 级别 | 问题 | 状态 | Fix |
|---|---|---|---|---|
| [#4741](https://redirect.github.com/a2ui-project/a2ui/issues/4741) | P1（待 triage） | main 分支 commit ef4cb3f evals 失败，CI 红灯 | 开放 | ⚠️ 暂无，需即时关注 |
| [#4666](https://redirect.github.com/a2ui-project/a2ui/issues/4666) | P1 | v1.0 schema 拒绝 `length()` 中的 List / `numeric()` 中的 String，破坏多选与数字校验 | 已关闭 | ✅ [#4743](https://redirect.github.com/a2ui-project/a2ui/pull/4743) |
| [#4628](https://redirect.github.com/a2ui-project/a2ui/issues/4628) | P1 | Python `DataModel.set` 数组索引超 10000 时残留部分突变 | 已关闭 | ✅ 随核心修复关闭 |
| [#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619) | P1 | `parseResponse` 对被截断的 Express 块无任何提示（流式与 Direct JSON 均报 `PARSE_ERROR`），`max_tokens` 截断场景静默失败 | 开放 | ❌ 暂无 |
| [#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420) | P1 | web_core `DataModel` 接受无界索引，序列化客户端数据模型被放大 | 开放（8 月起） | ❌ 暂无；注意 Python 侧同类 #4628 已修，web_core 建议同步跟进 |
| [#4757](https://redirect.github.com/a2ui-project/a2ui/issues/4757) | P2（待分级） | `@a2ui/react` 弃用 `render` 改用 `view`，但仅有 `view` 的条目**无法通过类型检查也无法渲染**——v1.0 自定义组件路径实际不可用 | 开放（今日） | ✅ [#4758](https://redirect.github.com/a2ui-project/a2ui/pull/4758) 已提交 |
| [#4755](https://redirect.github.com/a2ui-project/a2ui/issues/4755) | P2（待分级） | 经 `toWebComponent` 包装的 Angular 组件在 `@a2ui/react` 中渲染空白（`connectedCallback` 抛错） | 开放（今日） | ✅ [#4756](https://redirect.github.com/a2ui-project/a2ui/pull/4756) 已提交 |
| [#4704](https://redirect.github.com/a2ui-project/a2ui/issues/4704) | P2 | web_core `MessageProcessorOptions.version` 默认 v0.9，与 v1.0 目录/Angular 根入口不一致，按 README quick start 直接踩坑 | 开放 | ❌ 暂无 |
| [#4697](https://redirect.github.com/a2ui-project/a2ui/issues/4697) | P2 | Dart `A2uiRendererCapabilities.forCatalogIds` 默认协议 v0.9 | 开放 | ❌ 暂无 |
| [#4706](https://redirect.github.com/a2ui-project/a2ui/issues/4706) | P2 | Angular v1.0 入口三连问题：v09 选择器残留、无 package exports、action props 类型错误 | 开放 | ❌ 暂无 |
| [#4714](https://redirect.github.com/a2ui-project/a2ui/issues/4714) | P2 | 数据绑定字符串被按 Markdown 渲染，用户输入内容显示错乱且有注入面 | 开放 | ❌ 暂无 |
| [#2294](https://redirect.github.com/a2ui-project/a2ui/issues/2294) | P2 / 安全 | a2a-chat-canvas 样本默认文本渲染器绕过 Angular HTML sanitization（CWE-79） | 已关闭 | ✅ |

**稳定性信号**：今日无崩溃类回归报告；主要风险为 **evals 连续性**（#4741 未 triage）与 **跨框架适配器互操作断裂**（#4755/#4757）。积极信号是"issue → fix PR"配对率极高（今日新开 bug 100% 有配对 PR 或已修复）。

---

## 6. 功能请求与路线图信号

结合发版动态与在途 PR，可识别五条清晰路线：

1. **Express 格式健壮化**（采纳概率：高，正在发版节奏中）。0.14.1 已修"无 UI 时纯文本回复"，#4621 已关闭；剩余诉求构成下一补丁版候选：流式语句顺序规则（[#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627)，P2）、截断信号（[#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619)，P1）、Markdown 可包围 `<a2ui>` 块的提示说明（[#4696](https://redirect.github.com/a2ui-project/a2ui/issues/4696)）、流式能力文档纠偏（[#4698](https://redirect.github.com/a2ui-project/a2ui/issues/4698)）。
2. **决策内核（Decision Kernel）**：experimental 0.2.0 发布 + [#4738](https://redirect.github.com/a2ui-project/a2ui/pull/4738) 文档落地，路线图执行确定性最强，正沿 experimental → stable 演进。
3. **渲染器函数错误码语义**：[#4623](https://redirect.github.com/a2ui-project/a2ui/issues/4623)（允许实现方自定义 `rendererFunctionResponse.error.code`）已有在途实现 [#4671](https://redirect.github.com/a2ui-project/a2ui/pull/4671)（保留 `A2uiRpcError` 的 code），处于 needs review，**大概率纳入下个 minor 版本**。
4. **v1.0 默认值/入口清理**：polina-c 系列报告（#4704、#4697、#4706、#4702、#4699、#4700）构成完整"迁移长尾清单"，属系统性修复，预计批量进入后续版本。
5. **不可信内容安全**：URL 安全策略 Wave 系列（[#4114](https://redirect.github.com/a2ui-project/a2ui/pull/4114)、[#4115](https://redirect.github.com/a2ui-project/a2ui/pull/4115)、[#4116](https://redirect.github.com/a2ui-project/a2ui/pull/4116)）+ 纯文本渲染需求（[#4714](https://redirect.github.com/a2ui-project/a2ui/issues/4714)）同属"数据绑定内容的安全渲染"主题，与 #2294 的关闭形成呼应，方向明确。

另注意到 **foundation catalog（v0_1）** 已落地并开始 schema 闭包标准化（[#4753](https://redirect.github.com/a2ui-project/a2ui/pull/4753)），提示目录体系正在分层化，属下一阶段架构信号。

---

## 7. 用户反馈摘要

**痛点（按提及密度）：**
- **"按官方文档走不通"**：多位用户按 README quick start 接入 v1.0 后渲染空白（[#4699](https://redirect.github.com/a2ui-project/a2ui/issues/4699)、[#4700](https://redirect.github.com/a2ui-project/a2ui/issues/4700)），根因是 v0.9 默认值残留（#4704、#4697）。典型场景：新接入 React/Angular 的开发者第一小时即受阻——**对开发者增长的隐性摩擦最大**。
- **跨框架互操作断裂**：将 Angular 组件封装为 Web Component 后在 React 中无法渲染（[#4755](https://redirect.github.com/a2ui-project/a2ui/issues/4755)），`view`-only 组件不可用（[#4757](https://redirect.github.com/a2ui-project/a2ui/issues/4757)）——反映真实用户在混合技术栈中使用 A2UI 的需求。
- **流式体验落差**：聊天场景下 Express 回答"直到结束才显示界面"（[#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627)），与用户对 LLM 流式交互的预期不符。
- **用户输入内容的渲染安全**：数据绑定字符串被按 Markdown 渲染，既显示错乱也扩大注入面（[#4714](https://redirect.github.com/a2ui-project/a2ui/issues/4714)）。
- **依赖环境兼容**：Starlette 1.x 升级破坏样本启动（[#4737](https://redirect.github.com/a2ui-project/a2ui/pull/4737)，社区自发修复）。

**满意点：**
- 响应闭环速度：P1 #4666 从报告到修复 4 天；今日 #4755/#4757 由 retz8 以"issue + fix PR 同日提交"方式贡献，说明社区信任度高、贡献路径顺畅。
- 外部贡献者持续涌入（hualu00、JetProc、dante01yoon、vpm238、faluciano、viniciuscoimbra 等）。
- 生态覆盖广度：LVGL 渲染器让 ESP32 可显示 agent 界面（[#4664](https://redirect.github.com/a2ui-project/a2ui/pull/4664)），协议向嵌入式延伸超出预期。
- triage 体系（first-line-handled 标签几乎全覆盖）运转有效，issue 不沉底。

---

## 8. 待处理积压

**长期未决 Issue（提醒维护者优先关注）：**
- [#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420)（P1，**2026-08-27 起，约 3.5 个月**）：web_core 无界索引问题。Python 侧同类 #4628 已修，建议同步移植修复，避免三端行为分叉。
- [#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619)（P1，needs-team-input）：Express 截断静默失败，无在途修复。
- [#4183](https://redirect.github.com/a2ui-project/a2ui/issues/4183)（P1，11-12 起）：示例体系重构总纲，载体 PR [#4644](https://redirect.github.com/a2ui-project/a2ui/pull/4644) 待 review。

**长期挂起的 PR（review 带宽瓶颈的直接证据）：**
- [#4272](https://redirect.github.com/a2ui-project/a2ui/pull/4272)（AgnosticUI，**11-17 起，近 1 个月 needs review**）：社区生态 PR 搁置过久将抑制外部贡献意愿。
- [#4664](https://redirect.github.com/a2ui-project/a2ui/pull/4664)（a2ui-lvgl，needs review）、[#4745](https://redirect.github.com/a2ui-project/a2ui/pull/4745)（refy-design，待 triage）：同类生态接入堆积。
- URL 安全堆叠链 [#4113](https://redirect.github.com/a2ui-project/a2ui/pull/4113) / #4114 / #4115 / #4116 / [#4120](https://redirect.github.com/a2ui-project/a2ui/pull/4120)（11-10 起，5 个相互依赖的 PR）：作为安全主题主线，建议优先推进。
- [#4671](https://redirect.github.com/a2ui-project/a2ui/pull/4671)（RPC 错误码保留，needs review）。

**即时行动项**：[#4741](https://redirect.github.com/a2ui-project/a2ui/issues/4741) evals 失败未 triage，main 分支质量门禁处于红灯状态。

---

**健康度小结**：项目呈"高吞吐、快闭环、生态上行"格局——issue/PR 配对修复率、P1 四天闭环速度和多语言并行发版均为强健康信号；主要风险集中在 **review 带宽（40 PR 待合并）**、**v1.0 迁移长尾对新用户上手体验的侵蚀**，以及 **evals 门禁当前失效**，三者均可在短期内通过维护者资源倾斜缓解。

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目动态日报

**仓库**：[thesysdev/openui](https://github.com/thesysdev/openui) · **日期**：2026-12-12 · **类型**：AI 生成式 UI / 智能体前端工具链

---

## 1. 今日速览

过去 24 小时 OpenUI 呈现 **"开发活跃、发布静默"** 的状态：共 8 项动态（3 条 Issue 活跃、5 条 PR 动态），其中 **4 个 PR 于今日集中新开**（2 位核心成员 + 2 位社区贡献者），1 个 PR（#1804）今日关闭，无新版本发布。最积极的信号是：今日所有在途 Bug（jsdom 崩溃、JSON 键损坏、多模态工具结果丢失、schema 类型数组）**均已存在对应修复 PR**，"Issue → Fix" 链路转化效率高；社区贡献者 mr-codastic 单日提交 2 个完整修复，工程化成熟度可观。短板在于 Issue 关闭数为 0、4 个修复全部处于待审状态——**当前瓶颈已从"无人修"转为"审得慢"**。整体活跃度评估：**中等偏高**。

---

## 2. 项目进展

**今日唯一落地变更（已关闭）：**

- [PR #1804](https://redirect.github.com/thesysdev/openui/pull/1804) `fix(lang-core): JSONSchemaDef.type accepts a type array` — 核心成员 Aditya-thesys 于 12-04 提交、今日关闭。修复自 1.2.0 起的 schema 兼容回归：库 schema 中以 `tagSchemaId` 命名的基本类型联合（如 intelligent-ui-library 的 `Length`，输出为 `"type": ["number", "string"]`）此前无法被 `JSONSchemaDef.type` 接受。该修复打通了含联合类型 props 的组件库定义解析。
  *注：数据状态为 CLOSED（未区分 merged/rejected）；鉴于作者为核心成员且为实质性修复，判断大概率已合入主线。*

**待合并 PR（4 个，全部为今日新开）：**

| PR | 作者 | 内容 | 关联 Issue |
|---|---|---|---|
| [#1938](https://redirect.github.com/thesysdev/openui/pull/1938) | ankit-thesys（核心） | 图表在 jsdom 可挂载：守卫 `matchMedia`、`ResizeObserver`、canvas | [#1767](https://redirect.github.com/thesysdev/openui/issues/1767) |
| [#1936](https://redirect.github.com/thesysdev/openui/pull/1936) | SajjadPSavoji（社区） | `openAIResponsesAdapter` 新增可选 `onUsage` 回调，透出 `response.usage` | [#1078](https://redirect.github.com/thesysdev/openui/issues/1078) |
| [#1937](https://redirect.github.com/thesysdev/openui/pull/1937) | mr-codastic（社区） | 修复 `jsonToOpenUI` 输出被再次解析时破坏带引号对象键 | [#1820](https://redirect.github.com/thesysdev/openui/issues/1820) |
| [#1935](https://redirect.github.com/thesysdev/openui/pull/1935) | mr-codastic（社区） | 修复 `extractToolResult` 对 image/audio/resource 返回 null、文本块无分隔符拼接 | [#1866](https://redirect.github.com/thesysdev/openui/issues/1866) |

**进展评估**：今日 1 项落地 + 4 项高质量待审，方向集中在**运行时兼容性、adapter 可观测性、数据保真**三个维度。若 4 项全部合入，项目将完成一次明显的稳定性跃迁，并为下一版本蓄积了完整的变更集。

---

## 3. 社区热点

- **[Issue #1078](https://redirect.github.com/thesysdev/openui/issues/1078)**（评论 3，今日活跃）— 今日热度最高的讨论。该 Issue 自 2026-08-26 沉寂约 3.5 个月后，因社区 PR [#1936](https://redirect.github.com/thesysdev/openui/pull/1936) 的提交而重新激活。诉求本质：使用官方 `openAIResponsesAdapter` 接入 OpenAI Responses API 的用户**拿不到 token 用量数据**，被迫重写自定义 adapter 才能做成本核算——这是生产部署的硬需求，也解释了为何提案能吸引到完整的社区实现。
- **[Issue #1767](https://redirect.github.com/thesysdev/openui/issues/1767)**（评论 1，12-11 更新）— jsdom 单测中图表崩溃且报错伪装成 "Maximum update depth exceeded"，把开发者引向错误排障方向。核心团队已用 [PR #1938](https://redirect.github.com/thesysdev/openui/pull/1938) 对症承接，响应速度（Issue 11-30 提出 → 12-12 出修复）值得肯定。
- **[Issue #1934](https://redirect.github.com/thesysdev/openui/issues/1934)**（评论 0，12-11 提出）— OpenUI Textual 作者申请将该项目收录进官方文档社区生态列表，尚无维护者回应。

**热点归纳**：今日两大社区主题是**可观测性**（token 用量）与**可测试性**（jsdom），均指向用户从 demo 迈向生产环境的工程化诉求。

---

## 4. Bug 与稳定性

按严重程度排序（均标注修复 PR 状态）：

1. **🔴 高 — JSON 往返数据损坏**：[Issue #1820](https://redirect.github.com/thesysdev/openui/issues/1820)，修复 PR [#1937](https://redirect.github.com/thesysdev/openui/pull/1937)（待审）。`jsonToOpenUI` 输出被再次解析时破坏带引号的对象键，命中 OpenUI Lang ↔ JSON 转换核心链路的数据保真，影响所有对输出做程序化解析的用户。
2. **🟠 中高 — 多模态工具结果静默丢失**：[Issue #1866](https://redirect.github.com/thesysdev/openui/issues/1866)，修复 PR [#1935](https://redirect.github.com/thesysdev/openui/pull/1935)（待审）。`extractToolResult` 对 image/audio/resource 工具结果返回 null（静默失败比报错更难排查），且多文本块拼接缺少分隔符，影响多模态 Agent 管线。
3. **🟡 中 — jsdom 测试环境崩溃**：[Issue #1767](https://redirect.github.com/thesysdev/openui/issues/1767)，修复 PR [#1938](https://redirect.github.com/thesysdev/openui/pull/1938)（待审，核心团队）。仅影响开发/测试体验、不影响生产运行，但误导性报错显著拖累 DX。
4. **✅ 已修复 — Schema 类型数组回归**：[PR #1804](https://redirect.github.com/thesysdev/openui/pull/1804) 今日关闭，1.2.0 引入的 `JSONSchemaDef.type` 不接受类型数组问题解决。

**结论**：今日无新增生产环境崩溃或回归报告；4 项已知缺陷全部有修复在途，稳定性趋势向好。

---

## 5. 功能请求与路线图信号

- **onUsage 回调**（[#1078](https://redirect.github.com/thesysdev/openui/issues/1078) → [PR #1936](https://redirect.github.com/thesysdev/openui/pull/1936)）：实现 PR 已就位且直击生产痛点，**纳入下一版本概率最高**。同时暗示 adapter 层可能持续增强遥测能力（用量、流结束事件），方向与"生产就绪"一致。
- **OpenUI Textual 生态收录**（[#1934](https://redirect.github.com/thesysdev/openui/issues/1934)）：零代码成本的文档 PR，维护者确认即可落地。信号意义大于功能本身——OpenUI Lang 的消费端正从 React/Web 向 Python 终端生态外溢。
- **下一版本轮廓（基于在途 PR 推测）**：jsdom 可测性、adapter 用量遥测、JSON 转换保真、多模态工具结果、schema 联合类型兼容——全部为**兼容性与工程质量**导向，预示下次发版（patch 或 minor）主题将是"生产就绪"而非新大特性。

---

## 6. 用户反馈摘要

从今日 Issues/PRs 提炼的真实用户痛点与场景：

- **成本可见性缺失**（[#1078](https://redirect.github.com/thesysdev/openui/issues/1078)）："为了读一个 token 数要重写整个 adapter"——用户已在生产中做成本核算，标准 adapter 的盲区直接推高接入成本。
- **测试摩擦与误导性报错**（[#1767](https://redirect.github.com/thesysdev/openui/issues/1767)）：jsdom 跑图表单测必须先 stub 浏览器 API，否则得到指向错误方向的 "Maximum update depth exceeded"——排障浪费的时间比崩溃本身伤害更大。
- **Python 终端场景浮现**（[#1934](https://redirect.github.com/thesysdev/openui/issues/1934)）：Python Agent 与 Textual 应用希望将流式 OpenUI Lang 渲染为终端仪表盘/图表/表单，且要求纯 Python 实现、可嵌入既有应用——渲染生态不限于 Web。
- **输出被程序化二次处理**（[#1820](https://redirect.github.com/thesysdev/openui/issues/1820)）：用户会对 `jsonToOpenUI` 输出再解析，带引号键损坏即产生脏数据，说明 OpenUI Lang 被当作结构化中间格式使用。
- **静默失败难排查**（[#1866](https://redirect.github.com/thesysdev/openui/issues/1866)）：image/audio 工具结果返回 null 而非报错，多模态管线问题被掩盖。

**正面信号**：社区贡献均为带上下文的完整修复（mr-codastic 一日两修、SajjadPSavoji 将 3.5 个月前的提案直接实现），社区质量高于一般开源项目平均水平。

---

## 7. 待处理积压

提醒维护者关注：

- **[Issue #1078](https://redirect.github.com/thesysdev/openui/issues/1078)**：开放 **约 108 天**（2026-08-26 至今）无官方动作，是当前唯一真正的长期积压项。PR [#1936](https://redirect.github.com/thesysdev/openui/pull/1936) 已就位，建议优先排期审查，避免社区热情冷却。
- **审查积压（核心瓶颈）**：今日 4 个待审 PR（[#1936](https://redirect.github.com/thesysdev/openui/pull/1936)、[#1937](https://redirect.github.com/thesysdev/openui/pull/1937)、[#1935](https://redirect.github.com/thesysdev/openui/pull/1935)、[#1938](https://redirect.github.com/thesysdev/openui/pull/1938)）中，两个可联动关闭上游 Issue、一个来自核心团队——审查吞吐量是今日唯一健康度短板。
- **[Issue #1934](https://redirect.github.com/thesysdev/openui/issues/1934)**：提出约 1 天暂无回应；只需维护者一句确认即可推进一份免费扩展生态的文档 PR，响应成本极低。
- **联动闭环**：合并 [#1938](https://redirect.github.com/thesysdev/openui/pull/1938)、[#1937](https://redirect.github.com/thesysdev/openui/pull/1937)、[#1935](https://redirect.github.com/thesysdev/openui/pull/1935) 时，建议用 `Closes #1767 / #1820 / #1866` 关键字同步关闭对应 Issue，保持 issue 指标准确。

---

*数据说明：本报告基于 2026-12-12 抓取的 GitHub 快照；PR #1804 状态为 CLOSED，数据源未区分 merged/closed，落地判断含推断成分。*

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render 项目日报

**项目：** [vercel-labs/json-render](https://github.com/vercel-labs/json-render) | **日期：** 2026-12-12 | **数据窗口：** 过去 24 小时

---

## 1. 今日速览

- 过去 24 小时共 **17 项动态**：3 条 Issue（2 新开、1 关闭）+ 14 条 PR（6 待合并、8 已合并/关闭），无新版本发布。
- 今日三条主线并行推进：**① 生成流架构升级** —— braced call-tree 四连 PR（[#563](https://redirect.github.com/vercel-labs/json-render/pull/563)–[#566](https://redirect.github.com/vercel-labs/json-render/pull/566)）持续待审；**② 安全加固** —— URL prop 校验（[#559](https://redirect.github.com/vercel-labs/json-render/pull/559)）已落地，终端 URL 加固（[#571](https://redirect.github.com/vercel-labs/json-render/pull/571)）在途；**③ MCP / Chat 生态扩展** —— 图像渲染、部分流式输入、elicitation 桥接、Chat SDK 4.48 集成共 4 个 PR 关闭。
- 单日关闭 8 个 PR，其中包括两个挂起近 **6 周**的大型特性 PR（[#438](https://redirect.github.com/vercel-labs/json-render/pull/438)/[#439](https://redirect.github.com/vercel-labs/json-render/pull/439)），清理与推进并举，吞吐量处于高位。
- 贡献者多元：lahfir（8 个 PR）、Railly（3）、ctate（2）、ARK3r（1）+ 两位外部问题报告者，社区输入健康。
- 风险信号：tui 子包连续暴露两个兼容性问题（peer 依赖泄露 [#562](https://redirect.github.com/vercel-labs/json-render/issues/562)、scriptc 构建失败 [#573](https://redirect.github.com/vercel-labs/json-render/issues/573)），提示测试矩阵存在盲区。

---

## 2. 版本发布

今日无新 Release。当前包版本为 0.24.0（`@json-render/tui` / `@json-render/core`，见 #562 上下文）。鉴于今日已关闭安全修复（#557、#559）与多个特性 PR，且变更尚未发版，建议关注近期潜在的版本发布窗口。

---

## 3. 项目进展

今日合并/关闭 8 个 PR，覆盖四个方向：

**安全与正确性**
- [#557](https://redirect.github.com/vercel-labs/json-render/pull/557)（fix/core）：`getByPath`、`setByPath`、`addByPath`、`removeByPath` 及 state-store setter 现严格执行 RFC 6902 数组索引语法，拒绝 `"1foo"`、`"01"`、`"1.5"`、`"-1"` 及不安全整数。**直接关闭 Issue #326**。
- [#559](https://redirect.github.com/vercel-labs/json-render/pull/559)：core 新增 `sanitizeUrl` / `isSafeUrl`，默认仅放行 http/https/mailto/tel 及相对 URL，拒绝 `javascript:`、`data:` 等协议，并应用到全部组件包的 URL prop。

**MCP 生态**
- [#568](https://redirect.github.com/vercel-labs/json-render/pull/568)：新增 `render-image` 工具，支持 PNG/SVG 输出、`ui` / `image` / `ui+image` 三种模式，含输入校验与尺寸/节点上限。
- [#561](https://redirect.github.com/vercel-labs/json-render/pull/561)：`useJsonRenderApp` 暴露 `partialSpec` 与 `streaming`，宿主流式传输工具输入期间 iframe 不再空白。
- [#570](https://redirect.github.com/vercel-labs/json-render/pull/570)：新增 `@json-render/chat/mcp` elicitation 桥，将 MCP v2 elicitation 请求（form/url 模式）转换为原生 Chat SDK 模态与卡片，免去各 bot 手写 JSON Schema → 输入控件的翻译层。

**Chat SDK 集成**
- [#572](https://redirect.github.com/vercel-labs/json-render/pull/572)：Chat SDK 4.43 → 4.48，集成 data-card、workflow approvals、Slack visibleTo，并新增 `CardElement` → json-render `Spec` 的转换助手。

**架构清理**
- [#438](https://redirect.github.com/vercel-labs/json-render/pull/438)（compact JSON 生成 + playground）与 [#439](https://redirect.github.com/vercel-labs/json-render/pull/439)（位置化 JSON 省 ~60% token）——两个 10-27 提交、挂起约 46 天的大 PR 今日关闭。二者的目标（压缩输出 token）与在途的 braced call-tree 系列（#563）高度重叠，且 #563 明确指出当前默认流仍是 RFC 6902 patch 信封，**推断其被新方案取代/吸收而非合并**。

**净评估：** 一日内完成了路径语法严格化 + URL 安全两大类修复的落地，MCP/Chat 集成面显著拓宽（3 个新集成能力），并清理了技术债。项目在安全、生态、架构三条曲线上同步向前，属于高产出日。

---

## 4. 社区热点

- **[Issue #562](https://redirect.github.com/vercel-labs/json-render/issues/562)**（1 条评论，今日互动最多）：`@json-render/tui` 的 peer range `tui ^0.2.1` 将 npm 用户钉在会向 `snapshot.screen` 泄露 `agent: "secret"` 文本的旧版 tui 上（0.3.0 起已遮蔽）。诉求本质是**供应链与 peer 依赖卫生问题**，修复成本低但安全影响直接。
- **[Issue #573](https://redirect.github.com/vercel-labs/json-render/issues/573)**（今日新开）：scriptc 0.5.2 + tui 0.4.1 下 `@json-render/tui` 无法构建/运行，报告者定位到 `machine.ts` ~1043 行 `Promise.race` 混合 `IteratorResult` 类型等三处问题并**附带了两个可用修复**，是高价值的外部贡献信号。
- **PR 系列 [#563](https://redirect.github.com/vercel-labs/json-render/pull/563)–[#566](https://redirect.github.com/vercel-labs/json-render/pull/566)**：braced call-tree 替换默认生成流——7 个包的手写 JSONL patch 循环统一到 core SpecStream 编译器，web/examples 改走 catalog 流转换，文档全量更新。这是当前项目最大的架构演进焦点，评论数虽少（数据未显示评论），但改动面最广、review 压力最大。

---

## 5. Bug 与稳定性

| 严重度 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| **高（敏感信息泄露）** | [#562](https://redirect.github.com/vercel-labs/json-render/issues/562)：peer range 锁定会泄露 `agent: "secret"` 至 `snapshot.screen` 的 tui 0.2.x | OPEN，已 2 天 | **暂无** |
| **中（构建/运行失败）** | [#573](https://redirect.github.com/vercel-labs/json-render/issues/573)：scriptc 0.5.2 下 tui 包构建失败（src 三处 + zod），报告者已给出修复 | OPEN，今日新报 | **暂无**（可吸收报告者修复） |
| **中（安全，在途）** | [#571](https://redirect.github.com/vercel-labs/json-render/pull/571)：`Object.hasOwn` 防止 `&constructor;` 等继承键替换；`sanitizeTerminalUrl` 剔除 C0/C1 控制字符 | PR 待合并 | 即本 PR |
| **已修复** | [#326](https://redirect.github.com/vercel-labs/json-render/issues/326)：路径助手接受畸形 RFC 6902 索引 | **已关闭** | [#557](https://redirect.github.com/vercel-labs/json-render/pull/557) |

**要点：** 两个 OPEN 问题均无对应 fix PR，其中 #562 属安全敏感项（secret 泄露），建议维护者优先响应——典型修法是将 peer range 放宽至 `^0.3.0` 并出补丁版本。

---

## 6. 功能请求与路线图信号

- **生成流默认格式切换（最强信号）**：[#563](https://redirect.github.com/vercel-labs/json-render/pull/563)（核心格式）+ [#564](https://redirect.github.com/vercel-labs/json-render/pull/564)（7 包统一）+ [#565](https://redirect.github.com/vercel-labs/json-render/pull/565)（web/examples）+ [#566](https://redirect.github.com/vercel-labs/json-render/pull/566)（文档先行）成套推进，动机明确：RFC 6902 patch 信封、手工元素 ID、重复 prop key 消耗大量输出 token。若合并，将**改变默认模型输出格式**，是下一版本最大变更；#438/#439 的关闭进一步印证 token 效率路线已收敛于此。
- **治理规范化**：[#574](https://redirect.github.com/vercel-labs/json-render/pull/574) 将社区包 review 的重复要求（依赖声明、peer 摆放、样式约束、数值 prop 上限防无界资源请求）写入 CONTRIBUTING.md，预示贡献准入与 spec 安全的正式化。
- **兼容性扩展需求**：#573 表明用户在 scriptc 运行时上实际使用 tui 包；采纳修复意味着需纳入 CI 矩阵。
- **依赖卫生**：#562 的 peer range 修正属低成本高收益，大概率随下个补丁落地。
- **可能进入下一版本**（基于今日已关闭 PR）：MCP render-image、MCP 部分流式输入、chat elicitation 桥、Chat SDK 4.48 集成、URL prop 校验、RFC 6902 索引严格化；braced call-tree 系列能否同版本发布取决于 review 进度。

---

## 7. 用户反馈摘要

- **痛点（供应链/凭据安全）**（#562）：npm 安装 `@json-render/tui` 的用户被动接受带泄露缺陷的 tui 0.2.x。从 `snapshot.screen` 泄露 `agent: "secret"` 的表述可推断真实场景为**agent 驱动的终端 UI + 快照导出/记录**，用户对终端快照中的凭据可见性高度敏感。
- **痛点（运行时兼容）**（#573）：scriptc 用户遭遇构建失败，但主动定位到具体行号（`machine.ts` ~1043 的 `Promise.race` 混合 `IteratorResult` 类型）并附修复——反映社区期望包在非 Node 主流运行时下可用，且贡献意愿强。
- **痛点（API 宽容度）**（#326，已解决）：用户以宽松输入调用 path helper（如 `"/items/01"`），诉求是"严格报错或行为一致"，已由 #557 的严格语法满足。
- **满意面**：MCP（#561、#568）与 Chat SDK（#570、#572）的密集迭代表明 **MCP 宿主集成与 Chat bot 场景是最活跃的真实用例**；`partialSpec` 的加入直接消解了"流式期间 iframe 空白"的体验槽点，属对用户反馈的快速响应。

---

## 8. 待处理积压

按优先级提醒维护者关注：

1. **[Issue #562](https://redirect.github.com/vercel-labs/json-render/issues/562)** —— 安全相关 peer range 问题，已 2 天无结论（仅 1 条评论），建议尽快回应并出补丁。
2. **[Issue #573](https://redirect.github.com/vercel-labs/json-render/issues/573)** —— 今日新报、0 评论，需 triage；报告者已附可用修复，可直接转化为 PR。
3. **PR 系列 [#563](https://redirect.github.com/vercel-labs/json-render/pull/563) / [#564](https://redirect.github.com/vercel-labs/json-render/pull/564) / [#565](https://redirect.github.com/vercel-labs/json-render/pull/565) / [#566](https://redirect.github.com/vercel-labs/json-render/pull/566)** —— 涉及 7 个包的大型架构重构，已开放 2 天。参照 #438/#439 曾因体量挂起 46 天的先例，建议尽早排期集中评审，避免重演积压。
4. **[PR #571](https://redirect.github.com/vercel-labs/json-render/pull/571)** —— #559 的安全后续，12-11 后无新动态，宜尽快合并收尾。
5. **[PR #574](https://redirect.github.com/vercel-labs/json-render/pull/574)** —— 治理文档，成本低，可先行合入以规范后续社区包 review。

**结构性观察：** 今日数据显示大特性 PR 的评审周期可达 6 周（#438/#439 案例），当前 #563–#566 系列体量相当，是下一个潜在积压点；tui 子包 48 小时内连续出现 peer 版本与运行时两类兼容问题，建议补齐 peer 版本组合与多运行时的 CI 矩阵。

---

*数据来源：GitHub Issues / PR / Releases 接口快照（24h 窗口）。PR"已合并/关闭"状态来自数据源合并统计，其中 #438/#439 为推断性关闭（被 #563 系列取代），其余多为合并落地。*

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目动态日报

**日期：2026-12-12 ｜ 仓库：[CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit)**

> 数据说明：PR 统计中「已合并/关闭」未区分两种最终状态；PR 评论数据缺失，社区热点排序以 Issue 评论数及关联活动为依据。

---

## 1. 今日速览

CopilotKit 今日呈现**高强度收敛期**特征：24 小时内 PR 更新达 127 条（90 条合并/关闭、37 条待合并），Issues 更新 10 条（8 活跃 / 2 关闭）。今日无新版本发布，但在单日 90 条 PR 关闭的背景下，**一次集中发版可能已在酝酿中**。社区贡献管道健康：今日/昨日新增的 6 个修复类 PR 中至少 4 个来自外部贡献者（usman-khan-dev、clean99、Pratyaksha37、isagi-y0ichi），且均精准对应官方标记的 good first issue，新贡献者引入机制运转良好。同时，由 tylerslaton 主导的 7-PR 文档重构栈持续推进，是目前最庞大的在途工作。

---

## 2. 版本发布

今日无新版本发布。（鉴于 90 条 PR 落地且核心修复集中，建议关注后续 tag 动向。）

---

## 3. 项目进展

### 长周期 Feature PR 集中关闭
贡献者 jerelvelarde 名下多个 6-8 月创建的大型 PR 今日集中进入终态，涉及多个产品线：

- [#5540](https://redirect.github.com/CopilotKit/CopilotKit/pull/5540) Electron 平台 starter（examples/v2/electron，本地优先桌面助手）
- [#5377](https://redirect.github.com/CopilotKit/CopilotKit/pull/5377) Open Generative UI 文档组装器 + 设计系统 + import maps（Phase 1）
- [#6637](https://redirect.github.com/CopilotKit/CopilotKit/pull/6637) / [#6635](https://redirect.github.com/CopilotKit/CopilotKit/pull/6635) Cloudplot 与 Generative UI 两个 showcase 迁移/部署化
- [#6770](https://redirect.github.com/CopilotKit/CopilotKit/pull/6770) Channels 应用作者身份传递（与 Intelligence Gateway 联动的 SDK 半侧）
- [#5721](https://redirect.github.com/CopilotKit/CopilotKit/pull/5721) openbox 治理面板（Run→Action→Step 执行树）

⚠️ 上述 PR 部分可能为关闭而非合并（如 #6770 明确声明需与 Gateway 半侧配对），建议维护者发布前核实实际落地状态。

### 在途主线：文档体系重构
- [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) 按框架拆分 Vue/Angular/RN/React SPA quickstart，废弃框架落地页
- [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) 站内搜索按页面等级重排
- [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) Vue 子代理委托日志完整示例
- [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) Python quickstart 依赖与安全配置修复
- [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) 文档栈预览 PR（**明确标注请勿 review/merge**，仅为 Railway 预览服务）

### 基础设施与修复
- [#8760](https://redirect.github.com/CopilotKit/CopilotKit/pull/8760)（已关闭）Vercel 按 Nx affected 跳过 v1 demo 无关构建，降低 CI 资源消耗
- 今日新提交：[#8779](https://redirect.github.com/CopilotKit/CopilotKit/pull/8779)（MemoryStore TTL）、[#8778](https://redirect.github.com/CopilotKit/CopilotKit/pull/8778)（showcase 探针跳过状态保留）、[#8780](https://redirect.github.com/CopilotKit/CopilotKit/pull/8780)（A2UI 面板滚动）

**整体判断：单日推进量显著，横跨运行时、Channels、Generative UI、文档与 CI 五条线，项目处于版本收敛而非探索期。**

---

## 4. 社区热点

| 条目 | 热度信号 | 焦点 |
|---|---|---|
| [#7638](https://redirect.github.com/CopilotKit/CopilotKit/issues/7638) | 2 评论，当日即获得修复 PR [#8779](https://redirect.github.com/CopilotKit/CopilotKit/pull/8779) | good first issue 响应闭环最快的一条 |
| [#6937](https://redirect.github.com/CopilotKit/CopilotKit/issues/6937) | 2 评论，持续活跃 | 运行时并发竞态，用户追踪数月 |
| [#7688](https://redirect.github.com/CopilotKit/CopilotKit/issues/7688)（已关闭） | 2 评论 | #7657 官方修复未覆盖通用 AG-UI agent |
| [#8635](https://redirect.github.com/CopilotKit/CopilotKit/issues/8635) | 2 评论 | Claude Managed Agents starter 升级依赖追踪 |

**诉求分析：** 贡献者 aniruddhaadak80 一个人在本期列表中贡献了 6 个高质量 bug 报告（均为可复现的边界条件问题），显示深度用户正系统性审查 Runtime/Channels API 的输入校验行为，并以 good first issue 形式回馈社区——这是健康的中级贡献者培养信号。rgoldberg-personal 反映的 #7688 则揭示一类结构性问题：**官方修复倾向于 CopilotChat 内置路径，通用 AG-UI 集成用户的回归场景易被遗漏**。

---

## 5. Bug 与稳定性

按严重程度排列：

| 等级 | 问题 | 状态 |
|---|---|---|
| 🔴 高 | [#6937](https://redirect.github.com/CopilotKit/CopilotKit/issues/6937) `await onInitialize` 窗口内序列化守卫失效，第二次 send 可抢占 in-flight run（并发正确性） | ⏳ 无修复 PR，9 月至今 |
| 🟡 中 | [#7638](https://redirect.github.com/CopilotKit/CopilotKit/issues/7638) MemoryStore 将 `ttlMs: 0` 视为永不过期（影响默认 `store.adapter`） | ✅ 修复 PR [#8779](https://redirect.github.com/CopilotKit/CopilotKit/pull/8779) 今日提交，含测试 |
| 🟡 中 | [#7618](https://redirect.github.com/CopilotKit/CopilotKit/issues/7618) `lockHeartbeatIntervalSeconds` 接受 0/负数/NaN，导致锁续期忙循环 | ✅ 修复 PR [#8775](https://redirect.github.com/CopilotKit/CopilotKit/pull/8775) 已提交 |
| 🟡 中 | [#7636](https://redirect.github.com/CopilotKit/CopilotKit/issues/7636) `matchesAcceptFilter` 忽略逗号列表中的 `*/*` 条目，RN 端误拒合法文件 | ✅ 修复 PR [#8777](https://redirect.github.com/CopilotKit/CopilotKit/pull/8777) 已提交 |
| 🟡 中 | [#8075](https://redirect.github.com/CopilotKit/CopilotKit/pull/8075)（PR）RunHandler 选中传输占位符而非保存的工具结果（修复 #8034） | ⏳ 核心修复，10/29 至今未合并 |
| 🟢 低 | [#7640](https://redirect.github.com/CopilotKit/CopilotKit/issues/7640) baseUrl 尾斜杠导致路径双分隔符 | ⏳ 无修复 PR |
| 🟢 低 | [#7620](https://redirect.github.com/CopilotKit/CopilotKit/issues/7620) `listThreads` 将 NaN limit 透传而非返回 400 | ⏳ 无修复 PR |
| 🟢 低 | [#7642](https://redirect.github.com/CopilotKit/CopilotKit/issues/7642) web-components 抽屉 768px 断点与 react-core/vue 的 767px 不一致 | ⏳ 无修复 PR |
| 🟢 低 | [#8780](https://redirect.github.com/CopilotKit/CopilotKit/pull/8780)（PR）A2UI Playground Run 面板列表无法滚动 | ✅ 今日提交 |

**稳定性结论：今日报告的 bug 以边界条件与校验缺失为主，无崩溃/回归级事故；good first issue 清单中 3/6 已当天进入修复流程，闭环效率高。**

---

## 6. 功能请求与路线图信号

- **文档体验**：[#7823](https://redirect.github.com/CopilotKit/CopilotKit/issues/7823)（docs 站点导航进度条）今日关闭，与 #8483/#8486 大规模文档栈改造相互印证——**文档重构是明确的下一阶段投入方向**。
- **多框架平等化**：#8486 将 Vue/Angular/RN 提升为一等公民 quickstart，叠加 #8456 的 Vue 示例补全，路线图信号明确。
- **Claude Managed Agents 生态**：[#8635](https://redirect.github.com/CopilotKit/CopilotKit/issues/8635) 追踪 Next.js/Flutter starter 从 `@ag-ui/claude-managed-agents@0.0.1` 升级，受制于上游 adapter 声明 `identity.type` 与 runtime 识别逻辑，属**外部依赖驱动的待办**，纳入版本节奏取决于 AG-UI 侧进度。
- **Generative UI**：#5377 关闭暗示 Open Generative UI 改进计划 Phase 1（文档组装器/设计系统/import map）已到位，Phase 2（本地工具/MCP/浏览器桥接）为可预期的后续方向。

---

## 7. 用户反馈摘要

- **输入校验是最大摩擦点**：aniruddhaadak80 系列报告（TTL 0、非正数心跳、NaN limit、双斜杠）全部指向 Runtime 公共 API 缺乏防御性校验。深层诉求是**生产环境可靠性**——这些值往往来自配置文件或用户输入，静默接受错误值比报错更危险。
- **AG-UI 集成用户的边缘化感**（#7688）：官方修复优先覆盖 CopilotChat 原生链路，通用 `HttpAgent` 用户需要自行排查回归，建议修复时扩大回归测试矩阵。
- **文档可用性**：Laptopmini 指出 docs 站 `force-dynamic` 路由下点击链接无任何加载反馈；#8309 暴露 Python quickstart 缺 `azure-identity` 依赖、示例未演示鉴权 scope 解析——**上手体验的完整性仍有缺口**，团队正在通过文档栈系统性补齐。
- **正面信号**：多个 good first issue 被外部贡献者快速认领并产出带测试的 PR，说明 issue 模板（复现步骤+验收标准）质量高，社区参与意愿强。

---

## 8. 待处理积压

| 条目 | 积压时长 | 提醒 |
|---|---|---|
| [#6937](https://redirect.github.com/CopilotKit/CopilotKit/issues/6937) 并发竞态 | ~3 个月（9/07） | 🔴 唯一高危项，涉及数据竞争语义，无修复方案在途，建议维护者排期或指定负责人 |
| [#8075](https://redirect.github.com/CopilotKit/CopilotKit/pull/8075) core 修复 PR | ~6 周（10/29） | 影响 `react-core` 运行时消息恢复正确性，待 review |
| [#7640](https://redirect.github.com/CopilotKit/CopilotKit/issues/7640) / [#7642](https://redirect.github.com/CopilotKit/CopilotKit/issues/7642) / [#7620](https://redirect.github.com/CopilotKit/CopilotKit/issues/7620) | ~10 周（10 月初） | good first issue 无人认领，可考虑在社区渠道再推广 |
| [#8635](https://redirect.github.com/CopilotKit/CopilotKit/issues/8635) | 9 天 | 阻塞于上游 adapter 版本，建议在 issue 中明确外部时间线 |
| 文档栈 7-PR（#8432 → … → #8486） | 底层 PR 已 3 周+ | 栈式合并顺序敏感，长期 open 有 rebase 成本累积风险 |

**当前共 37 个 PR 待合并**，加上上述 issue 积压，建议下一次发版前优先消化 core 修复（#8075）与高危竞态（#6937）。

---

*本报告基于 2026-12-12 抓取的 GitHub 公开数据生成，仅供参考。*

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*