# 生成式 UI 生态日报 2026-12-25

> Issues: 15 | PRs: 84 | 覆盖项目: 4 个 | 生成时间: 2026-12-25 05:07 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告

**报告日期：2026-12-25 ｜ 覆盖项目：a2ui、OpenUI、json-render、CopilotKit**

---

## 1. 生态全景

生成式 UI 生态整体处于**从 Demo 可用向生产级可靠性的集体收敛期**：四个项目当日合计 84 条 PR 更新、15 条 Issue 更新，圣诞假期未中断开发节奏，但全生态仅 9 条 PR 完成合并/关闭，**评审带宽而非贡献供给成为普遍瓶颈**。当日问题高度同构——Unicode 代理对截断、空值校验崩溃、校验器静默丢数据、鉴权头透传失败——全部属于“生产最后一公里”的边界正确性问题，而非能力缺失。同时，**校验器正被普遍升级为 AI 生成 UI 的安全闸门**（json-render 修复 validate 静默剥离字段、a2ui 收紧 v1.0 校验、社区主动监督 sanitizeUrl 规范执行），流式渲染性能与多渠道（IM）分发成为两条清晰的能力竞赛主线。

---

## 2. 各项目活跃度对比

| 指标 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| Issue 更新 | 9 | 3 | 1 | 2 |
| 新增 Issue | 1（CI 失败 #4983） | 1（组件调研 #2082） | 0 | 1（Slack bug #8930） |
| 关闭 Issue | 0 | 0 | 1（#222，9 个月老 bug） | 0 |
| PR 更新总数 | **41** | 12 | 11 | 20 |
| 待合并 PR | 40 | 5 | 10 | 20 |
| 合并/关闭 PR | 1（≈2.4%） | **7（≈58%）** | 1（≈9%） | **0** |
| Release | 无 | 无（版本 PR #2078 待合并） | 无 | 无 |
| 核心事件 | 单人 19 PR 加固冲刺；主分支 CI 🔴 | 社区表单修复批量落地 | 9 个月悬置 bug 当日闭环 | 新 bug 24h 内获修复 PR |
| 健康度要点 | 活跃 ★★★★★ / 吞吐 ★★☆☆☆ | 活跃 ★★★★☆ / 吞吐 ★★★★★ | 活跃 ★★★★☆ / 吞吐 ★★☆☆☆ | 活跃 ★★★★☆ / 吞吐 ★☆☆☆☆ |

**一句话判读**：a2ui 是“量最大、消化最慢”，OpenUI 是“量适中、效率最高”，json-render 是“纵深推进、贡献集中”，CopilotKit 是“堆量等待、假期冻结”。

---

## 3. 共同关注的功能方向

**① 校验器作为 AI 生成内容的安全闸门**（4/4 项目）
- json-render：#222/#654 修复 `catalog.validate()` 静默剥离 `on/repeat/watch/state` 字段——用户预期“校验即无损守门”，9 个月悬置后当日闭环；社区还主动监督文档示例未执行 `sanitizeUrl`（#666）
- a2ui：#4961 指出 v1.0 校验器放行 v0.9 旧格式字面量，可能造成迁移期静默兼容债务
- CopilotKit：#8919 修复 server tool 空值触发 Zod 校验失败导致整个 run 崩溃

**② 流式渲染的正确性与性能**（3/4 项目）
- json-render：9 个 PR 组成“路径级订阅 + 按需重渲染 + chunk 级发布”的性能系列，以 1,967 个真实 shadcn 元素 + 1,000 次 state 更新为基准
- CopilotKit：#8811 修复 LangGraph 流提前关闭导致 `RUN_FINISHED` 早于最终状态
- a2ui：#4989 修复排队的渲染器回复错误 settle 后续调用

**③ 表单与数据绑定链路的端到端正确性**（3/4 项目）
- OpenUI：#2038–2041 覆盖“输入→校验→绑定→提交→计算”全链路（含跨表单数据泄漏——空反馈表单携带支付卡号）
- a2ui：RPC 生命周期竞态与数字↔布尔绑定通知（#4985/#4988/#4989 等）
- json-render：$variable 绑定与 DynamicValueSchema 表达式对齐（#593）

**④ 多渠道（IM）消息可靠性**（2/4 项目，诉求最具体）
- CopilotKit：Slack 长 reply 因 UTF-16 代理对被劈开而丢字（#8930，24h 内获修复 PR）
- OpenUI：飞书用户要求原生 Card JSON 2.0 渠道，避免“降级 markdown 或自维护 adapter”（#1951，已挂 11 天）

**⑤ 跨端/跨 SDK 行为一致性**（3/4 项目）
- a2ui：`formatDate`/`formatString` 显式对齐 Web 端实现（#5003/#5000）
- OpenUI：#2041 要求 TS/Swift/Kotlin 三端校验行为一致，#2075 完成 Python/JS 服务端对齐
- json-render：core/react/shadcn 三包同步演进

---

## 4. 差异化定位分析

四者恰好覆盖生成式 UI 技术栈的不同层次，竞争重叠度低于表面观察：

| 维度 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| **栈层定位** | 协议/规范层 | 全栈产品层 | 渲染引擎层 | 应用框架层 |
| **核心形态** | spec + 多语言 SDK 适配器（Swift/Flutter/Python/Web） | OpenUI Lang + server + gateway + channels + 组件 | JSON spec → React 渲染器（shadcn catalog） | React/Vue/Angular 组件库 + runtime + 协议聚合 |
| **技术路线** | 规范驱动，v1.0 收敛，跨 SDK 一致性优先 | 语言 DSL 驱动，IM 渠道分发优先 | 性能工程驱动，细粒度响应式 + 流式 | 生态集成驱动（MCP/AG-UI/A2A），MCP Apps 正迁入 core（#8821，breaking） |
| **目标用户** | Agent 构建者，需要 UI 作为协议输出物 | 需将 AI UI 直接部署进 Slack/飞书等办公 IM 的团队 | 在 React 应用中嵌入 AI 生成 UI 的前端团队 | 企业应用开发者，为现有应用加装 AI Copilot |
| **当前阶段** | v1.0 发布前正确性收敛（CI 仍红） | 功能扩张 + 发版窗口（版本 PR 就位） | 下一版本性能主题成型（堆叠 PR 链） | 大版本前密集重构（文档栈 + 架构迁移） |
| **背书/生态** | 社区项目，AI 辅助管线成型（Claude Code 提单） | 商业公司，42% 社区贡献占比 | Vercel Labs | 协议生态位最深（MCP/AG-UI/A2A 多线布局） |

**关键差异点**：a2ui 赌“UI 即协议”的标准化未来；json-render 赌“渲染引擎性能天花板”；OpenUI 赌“聊天渠道是 AI UI 的主分发场景”；CopilotKit 赌“协议聚合 + 框架广度”，是四者中唯一同时押注 MCP、AG-UI、A2A 的项目。

---

## 5. 社区热度与成熟度

**热度排序**（按当日交互与社区参与度）：

1. **CopilotKit**——社区反馈质量最高：用户已在 Vercel 自托管、Slack 渠道等真实生产环境深入使用，issue 聚焦鉴权、计费、重试策略等生产细节；外部贡献者 6+ 人，issue→fix PR 响应 <24h。但**成熟度的代价是积压**：#3170（A2A 鉴权，安全相关）挂起 10.5 个月无修复路径，#7607 待审近 3 个月，20 个待合并 PR 中 11 个来自 11 月。
2. **OpenUI**——维护健康度最佳：合并吞吐 58%、社区 PR 处理周期约 3 天、最老活跃 Issue 仅 11 天、无超 30 天挂起项。外部团队主动寻求生态合作（supermemory 记忆 cookbook），社区要求路线图决策证据化（126 仓库组件评分调研）。
3. **json-render**——闭环能力最强但结构性风险最大：用户报告 → 社区修复（Railly）→ 5 天合入的完整闭环；但 **lahfir 一人持有 9/10 开放 PR**，跨 core/react/shadcn 三包，bus factor 与评审负荷双重隐患。
4. **a2ui**——原始活跃度最高但消化能力最弱：单日 41 条 PR 更新仅 1 条合并；单人 19 PR 冲刺（OmShiv）叠加主分支 CI 红灯，呈典型的**1.0 发布前“提交洪水 + 评审堰塞湖”**形态。社区响应亮点是当日 Issue→PR 闭环（Gravirei）与 AI 自动提单。

**快速迭代 vs 成熟**：a2ui 和 json-render处于快速迭代期（规范硬化/性能重构），OpenUI 处于稳定扩张期，CopilotKit 已进入成熟期但面临架构换轨（MCP Apps core 化的 breaking 变更）。

---

## 6. 值得关注的趋势信号

**① “生产最后一公里”成为全生态主战场。** 当日所有高严重度问题无一例外是边界条件：emoji 代理对、空值、浮点精度（Flutter 滑块显示 `4827.0000000001`）、校验往返无损、鉴权透传。对开发者的启示：**选型时应重点考察各项目对边界正确性的历史处理速度，而非功能清单长度**。

**② 校验层正在成为 AI 生成 UI 的标配安全基础设施。** 三个项目同期在校验器上投入（修复静默数据丢失、收紧旧格式放行、修复校验崩溃），社区开始主动监督安全规范的执行（sanitizeUrl）。若你在构建“LLM 生成 spec → 渲染”管线，**校验器的往返无损性应作为硬性验收标准**。

**③ 聊天渠道是 AI UI 分发的下一战场，中文企业市场已被点名。** CopilotKit 打磨 Slack/WhatsApp 可靠性，OpenUI 已覆盖 5 个 IM 且飞书诉求明确。IM 渠道支持深度（原生卡片 vs 降级 markdown）将直接影响面向企业内部场景的选型。

**④ 协议层整合加速，breaking 变更密集期将至。** CopilotKit 将 MCP Apps 迁入 core（带 breaking 标记）、a2ui 冲刺 v1.0 规范、AG-UI 版本锁定——未来 1–2 个版本窗口内，**依赖这些项目的应用应预留迁移预算**。

**⑤ AI 参与自身生态开发已出现可验证闭环。** a2ui 出现 Claude Code 自动提单 → 人工当日修复的流水线，对以 Agent UI 为定位的项目而言是最直接的 dogfooding 信号。

**⑥ 评审带宽是全生态的稀缺资源。** 84 条 PR 更新仅 9 条合并（≈11%），四项目全部存在评审积压或贡献集中度问题。对贡献者而言，**当前是低成本进入各项目的高价值窗口**（修复类 PR 普遍 3–5 天内被处理）；对维护者而言，这预示假期后 2–4 周内将出现集中合并潮与发版潮。

**选型速查**：需要即刻上生产且渠道分发为主 → OpenUI（注意其无崩溃级 bug 当日记录）或 CopilotKit（规避 #3170 涉及的 A2A 自托管鉴权场景）；React 内嵌高性能流式渲染 → json-render（关注其性能版本发布）；做多端 Agent UI 协议布局 → a2ui（等待 v1.0 落地与 CI 恢复绿灯后再投入生产）。

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报

**报告日期：** 2026-12-25 | **数据来源：** [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui)

---

## 1. 今日速览

今日 a2ui 呈现**高提交活跃度但合并吞吐偏低**的状态：过去 24 小时内 PR 更新达 41 条（其中 40 条待合并、仅 1 条合并/关闭），Issues 活跃 9 条且无一关闭，无新版本发布。最显著的事件是贡献者 OmShiv 单日集中提交了 19 个修复 PR，系统性覆盖 Python SDK 核心（RPC 正确性、数据绑定）、评测框架与一致性工具链，呈现明显的"质量加固冲刺"特征。同时，主分支评测流水线今日失败（[#4983](https://redirect.github.com/a2ui-project/a2ui/issues/4983)），是当前最紧急的稳定性信号。社区侧出现一个教科书式的当日闭环：Issue [#4979](https://redirect.github.com/a2ui-project/a2ui/issues/4979)（Swift 图标渲染缺陷）当天即由社区贡献者 Gravirei 提交修复 PR [#5004](https://redirect.github.com/a2ui-project/a2ui/pull/5004)。

**健康度快照：** 提交活跃 ★★★★★ | 合并吞吐 ★★☆☆☆ | CI 状态 🔴 | 社区响应 ★★★★☆

---

## 2. 项目进展

> 注：今日 1 条合并/关闭的 PR 未包含在数据快照详情中，以下基于 40 条待合并 PR 分析整体推进方向。

### 核心进展：Python SDK 与基础设施大规模加固（19 个 PR，作者 OmShiv）

| 领域 | PR | 内容 |
|---|---|---|
| RPC 正确性 | [#4988](https://redirect.github.com/a2ui-project/a2ui/pull/4988) | 防止迟到的 RPC 回调清除新调用 |
| | [#4989](https://redirect.github.com/a2ui-project/a2ui/pull/4989) | 防止排队的渲染器回复错误 settle 后续调用 |
| | [#4994](https://redirect.github.com/a2ui-project/a2ui/pull/4994) | 同步 RPC 中保留异步渲染器错误 |
| | [#5002](https://redirect.github.com/a2ui-project/a2ui/pull/5002) | 双向 void RPC 显式返回 null |
| 数据绑定/渲染 | [#4985](https://redirect.github.com/a2ui-project/a2ui/pull/4985) | 数字↔布尔变更时正确通知绑定 |
| | [#5003](https://redirect.github.com/a2ui-project/a2ui/pull/5003) | formatDate 数值按 Unix 毫秒解析（对齐 Web 端 #4934） |
| | [#5000](https://redirect.github.com/a2ui-project/a2ui/pull/5000) | formatString 保留 Unicode（修复「東京」「Zürich」显示为转义序列） |
| Agent 生成器 | [#4996](https://redirect.github.com/a2ui-project/a2ui/pull/4996) | 保留同名 catalog skills 避免覆盖 |
| | [#4990](https://redirect.github.com/a2ui-project/a2ui/pull/4990) | 每个 Direct JSON 数组独立包裹 |
| Express 反编译 | [#4986](https://redirect.github.com/a2ui-project/a2ui/pull/4986) | 保留字面量数据模型键（`user/name` 不再被拆分） |
| 评测框架 | [#4995](https://redirect.github.com/a2ui-project/a2ui/pull/4995) / [#4997](https://redirect.github.com/a2ui-project/a2ui/pull/4997) / [#4992](https://redirect.github.com/a2ui-project/a2ui/pull/4992) / [#4993](https://redirect.github.com/a2ui-project/a2ui/pull/4993) | 评测绑定检查、run 分组、判分严格性、ADK 并行导入修复 |
| 一致性测试 | [#5001](https://redirect.github.com/a2ui-project/a2ui/pull/5001) / [#4999](https://redirect.github.com/a2ui-project/a2ui/pull/4999) / [#4991](https://redirect.github.com/a2ui-project/a2ui/pull/4991) | 录制导入、RPC 信封区分、组件嵌套检测 |
| 构建 | [#4998](https://redirect.github.com/a2ui-project/a2ui/pull/4998) | 本地 catalog 的 HTTP schema 引用解析 |
| CI | [#4987](https://redirect.github.com/a2ui-project/a2ui/pull/4987) | 评测 runner 出错时 CI 正确失败 |

**解读：** 这批 PR 的主题高度一致——消除 RPC 生命周期竞态、修复跨 SDK 行为不一致、收紧评测/一致性工具的判分漏洞。结合近期 Issues 集中在 v1.0 规范与 Express 的兼容性缺陷，项目明显处于 **v1.0 发布前的正确性收敛阶段**。若全部合入，Python SDK 的 RPC 层与评测基础设施的可靠性将显著提升。

### 社区贡献

- [#5004](https://redirect.github.com/a2ui-project/a2ui/pull/5004)（Gravirei）：修复 SwiftUI 渲染器将 `m` 前缀图标名误判为 SVG 路径数据的问题，关联 [#4979](https://redirect.github.com/a2ui-project/a2ui/issues/4979)，实现当日 Issue→PR 闭环。

---

## 3. 社区热点

### 🔥 讨论最多的 Issue

1. **[#1745](https://redirect.github.com/a2ui-project/a2ui/issues/1745) — [P1, spec] children 无键值标识导致无法正确移动子元素**（9 条评论）
   开放于 2026-06-24，昨日仍有更新，是当前**讨论量最大、存续时间最长**的 Issue。核心诉求：collection 作用域下，子元素缺乏稳定 key，导致数据重排时渲染器无法正确执行移动操作。这是规范层面的结构性缺陷，一旦修订将波及所有适配器（Flutter/Swift/Python/Web），属于典型的"高影响、高成本"决策，也是其长期悬而未决的原因。

2. **[#4458](https://redirect.github.com/a2ui-project/a2ui/issues/4458) — [P2] Flutter Slider 范围 >1000 时显示未取整浮点数**（4 条评论）
   真实用户场景（预算滑块 0–5000）驱动的 bug 报告，开于 11-30，讨论持续近一个月，尚无修复 PR 进入今日列表。

3. **[#4595](https://redirect.github.com/a2ui-project/a2ui/issues/4595) — [P1] TS 与 Python Agent SDK 支持 macros**（今日更新）
   Issue 内直接引用了仓库中已有的 blueprint 与 macros 指南文档，属于**路线图已铺垫**的功能请求。

### 值得关注的新信号

- **[#4983](https://redirect.github.com/a2ui-project/a2ui/issues/4983)（今日）— 主分支评测失败**：github-actions bot 报告 commit `dcc9f18` 上 evals 工作流出错。虽 0 评论，但这是仓库健康度的直接红灯，且今日多个 eval 修复 PR（如 [#4992](https://redirect.github.com/a2ui-project/a2ui/pull/4992)、[#4987](https://redirect.github.com/a2ui-project/a2ui/pull/4987)）可能与之相关。
- **AI 辅助贡献管线成型**：[#4979](https://redirect.github.com/a2ui-project/a2ui/issues/4979) 由 Claude Code（T3 Code 流程）自动提交，当天获人工修复 PR——对以 Agent UI 协议为定位的 a2ui 而言，这是"吃自己的狗粮"的正面信号。

---

## 4. Bug 与稳定性（按严重程度排序）

| 严重度 | Issue | 描述 | Fix PR |
|---|---|---|---|
| 🔴 高 | [#4983](https://redirect.github.com/a2ui-project/a2ui/issues/4983) | 主分支 evals 失败（commit dcc9f18），CI 红灯 | 疑与 #4987/#4995/#4992 等相关，待确认 |
| 🔴 高 | [#4958](https://redirect.github.com/a2ui-project/a2ui/issues/4958) | Swift SDK 0.14.0 在 release 构建（-O, Swift 6.2.1）中 `NodeResolver.resolveNode` 崩溃（EXC_BAD_ACCESS） | ❌ 暂无 |
| 🟠 中 | [#4979](https://redirect.github.com/a2ui-project/a2ui/issues/4979) | SwiftUI 渲染器中 `mail`/`menu`/`moreVert`/`moreHoriz` 图标不渲染 | ✅ [#5004](https://redirect.github.com/a2ui-project/a2ui/pull/5004) |
| 🟠 中 | [#4458](https://redirect.github.com/a2ui-project/a2ui/issues/4458) | Flutter Slider 大范围显示原始浮点数 | ❌ 暂无 |
| 🟠 中 | [#4961](https://redirect.github.com/a2ui-project/a2ui/issues/4961) | v1.0 校验错误接受 v0.9 的 `{"path"}`/`{"call"}` 字面量 | ❌ 暂无（等待作者回复） |
| 🟡 低 | [#4959](https://redirect.github.com/a2ui-project/a2ui/issues/4959) | Express 无法写入 `@accessibility`，反编译器丢弃该键 | ❌ 暂无（等待作者回复） |
| 🟡 低 | [#4982](https://redirect.github.com/a2ui-project/a2ui/issues/4982) | `@a2ui/markdown-it` 渲染了 Basic Catalog Text 明确排除的链接与图片 | ❌ 暂无 |

**风险提示：** [#4958](https://redirect.github.com/a2ui-project/a2ui/issues/4958) 是唯一崩溃级用户报告，且发生在默认 release 配置下，对 Swift 侧生产用户为阻断性问题；[#4961](https://redirect.github.com/a2ui-project/a2ui/issues/4961) 属于校验器放行旧格式，可能在 v1.0 迁移期造成静默兼容性债务，建议优先排期。

---

## 5. 功能请求与路线图信号

1. **[#4595](https://redirect.github.com/a2ui-project/a2ui/issues/4595) — Macros 支持（P1）**：Issue 直接链接到仓库内 [typesafe_builder_api blueprint](https://github.com/a2ui-project/a2ui/blob/main/blueprints/features/typesafe_builder_api.blueprint.md) 与已发布的 macros 指南文档，设计材料齐备、今日有更新，**最有可能进入下一版本**的 P1 功能。
2. **[#1745](https://redirect.github.com/a2ui-project/a2ui/issues/1745) — 子元素 key 化（P1，spec 层）**：若采纳将是破坏性规范变更，需各渲染器同步实现；持续半年的讨论表明社区有强烈诉求，但落地窗口不确定。
3. **[#5003](https://redirect.github.com/a2ui-project/a2ui/pull/5003) 的跨平台对齐信号**：PR 明确引用 #4933（Python 是否接受 epoch 毫秒）与 Web 端 #4934，显示"跨 SDK 行为一致性"正成为隐含的近期目标。
4. **v1.0 收敛信号**：[#4961](https://redirect.github.com/a2ui-project/a2ui/issues/4961)、[#4959](https://redirect.github.com/a2ui-project/a2ui/issues/4959)、[#4982](https://redirect.github.com/a2ui-project/a2ui/issues/4982) 均指向 v1.0 规范与工具实现的偏差，结合今日的修复 PR 潮，v1.0 硬化是当前主线。

---

## 6. 用户反馈摘要

- **Swift 生产用户受阻**（[#4958](https://redirect.github.com/a2ui-project/a2ui/issues/4958)，henrygoodwin-dev）：默认 release 构建即崩溃，意味着无法发布上线的 Swift 应用——对 SDK 采纳率是直接打击。
- **真实场景中的 UX 粗糙感**（[#4458](https://redirect.github.com/a2ui-project/a2ui/issues/4458)，Jungliana）：预算滑块拖动时显示 `4827.0000000001` 之类的原始浮点值，用户以 Basic Catalog 标准组件为预期，暴露了开箱即用体验的打磨缺口。
- **v1.0 迁移期的 Agent 作者痛点**（[#4961](https://redirect.github.com/a2ui-project/a2ui/issues/4961)、[#4959](https://redirect.github.com/a2ui-project/a2ui/issues/4959)，jukebox）：Express 无法为纯图标按钮写入无障碍名称（`@accessibility`），是无障碍合规的实际阻塞点；校验器放行旧格式则可能让迁移用户"看似成功实则埋雷"。
- **协议健壮性的深层关切**（[#1745](https://redirect.github.com/a2ui-project/a2ui/issues/1745)，yjbanov）：数据驱动的列表重排场景下 UI 无法正确跟踪元素移动，直指 a2ui 作为动态 UI 协议的核心能力边界。
- **正面信号**：Issue 报告质量普遍较高（均勾选了重复检索），且出现 AI 自动化提单 + 人工当日修复的高效协作模式。

---

## 7. 待处理积压

| 项目 | 存续时长 | 状态 | 建议 |
|---|---|---|---|
| [#1745](https://redirect.github.com/a2ui-project/a2ui/issues/1745)（P1, spec） | **约 6 个月**（2026-06-24 起） | 9 评论，仍 OPEN | 最重要积压项，建议维护者给出明确的 spec 决策时间表或 RFC 结论 |
| [#4458](https://redirect.github.com/a2ui-project/a2ui/issues/4458)（P2, Flutter） | 约 25 天 | 4 评论，无修复 PR | 已过 triage，建议排入修复迭代 |
| [#4595](https://redirect.github.com/a2ui-project/a2ui/issues/4595)（P1, 功能） | 约 22 天 | 今日有更新 | 路线图信号强烈，等待实现排期 |
| [#4961](https://redirect.github.com/a2ui-project/a2ui/issues/4961) / [#4959](https://redirect.github.com/a2ui-project/a2ui/issues/4959)（P2） | 2 天 | waiting-for-author-response | 等待报告者补充信息，注意 7 天无响应自动关闭的风险 |
| **40 个待合并 PR** | — | 含今日新增 ~20 个 | ⚠️ **审阅带宽是当前最大瓶颈**：24 小时内 41 条 PR 更新仅 1 条合并，积压若持续将拖慢 v1.0 收敛节奏，建议增派 reviewer 或分批批量评审 |

---

**明日关注点：** ① [#4983](https://redirect.github.com/a2ui-project/a2ui/issues/4983) 评测失败是否被今日 eval 修复 PR 解决；② [#5004](https://redirect.github.com/a2ui-project/a2ui/pull/5004) 能否快速合并以闭环 #4979；③ OmShiv 的 19 个 PR 的评审进度；④ 主分支是否恢复绿灯。

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目动态日报 · 2026-12-25

> 数据来源：[thesysdev/openui](https://github.com/thesysdev/openui)（过去 24 小时 GitHub 活动）
> 说明：数据中 PR 的 CLOSED 状态未区分"已合并"与"关闭未合并"，以下按内容与上下文推断表述；PR 评论数在原始数据中缺失。

---

## 1. 今日速览

- 值圣诞假期，OpenUI 仍保持高活跃度：过去 24 小时 **12 条 PR 更新**（5 待合并 / 7 已合并关闭）、**3 条 Issue 更新**，无新版本发布。
- 最大亮点是社区贡献者 **i-subham23 的 4 个表单/数据链路修复**（[#2038](https://redirect.github.com/thesysdev/openui/pull/2038)、[#2039](https://redirect.github.com/thesysdev/openui/pull/2039)、[#2040](https://redirect.github.com/thesysdev/openui/pull/2040)、[#2041](https://redirect.github.com/thesysdev/openui/pull/2041)）在提交 3 天内全部处理完毕，叠加 py-server API 对齐（[#2075](https://redirect.github.com/thesysdev/openui/pull/2075)）与 2 条 Gateway 文档更新，构成一次典型的"修 bug + 补文档"维护日。
- Changesets 自动开启的版本 PR [#2078](https://redirect.github.com/thesysdev/openui/pull/2078) 处于待合并状态，**一次集中修复的 npm 发版即将落地**。
- Issue 侧 3 条均为 enhancement（飞书渠道、记忆 cookbook、组件调研），**今日无新增 bug/崩溃报告**，稳定性信号正面。

*（本期无新版本发布，"版本发布"章节省略，发布信号见第 5 节。）*

---

## 2. 项目进展（已合并/关闭 PR：7 条）

| PR | 主题 | 作者 | 周期 | 关键内容 |
|---|---|---|---|---|
| [#2038](https://redirect.github.com/thesysdev/openui/pull/2038) | fix(intelligent-ui): 表单只发送自身字段 | i-subham23 | 12-21 → 12-24 | 修复跨表单数据泄漏（"Send feedback" 空表单会携带另一支付表单的卡号）及未触碰字段不提交的问题 |
| [#2040](https://redirect.github.com/thesysdev/openui/pull/2040) | fix(lang-core): 绑定 $variable 的单个元素 | i-subham23 | 12-21 → 12-24 | 修复 `Checkbox($items[i].done)`、`Input($form.name)` 等绑定只读不回写、待办勾选不生效的问题 |
| [#2041](https://redirect.github.com/thesysdev/openui/pull/2041) | fix(validation): 拒绝纯空白的必填字符串 | i-subham23 | 12-21 → 12-24 | `required` 规则拒绝 trim 后为空的字符串，TypeScript / Swift / Kotlin 三端行为一致 |
| [#2039](https://redirect.github.com/thesysdev/openui/pull/2039) | fix(intelligent-ui): 读取选择控件的数字字符串 | i-subham23 | 12-21 → 12-24 | Select/RadioGroup/SegmentedControl 返回的 "360"、"6.5" 可在 `@Payment` 等计算中按数值读取（`acceptNumericStrings`） |
| [#2075](https://redirect.github.com/thesysdev/openui/pull/2075) | feat(py-server): 对齐 generate_system_prompt | AbhinRustagi | 12-24 当日 | `cloud=True` 弃用（[#2005](https://redirect.github.com/thesysdev/openui/issues/2005)、[#2053](https://redirect.github.com/thesysdev/openui/issues/2053)）收尾：Python 端 `generate_system_prompt(library=spec)` 直接渲染完整 system prompt，与 `@openuidev/server` 对等 |
| [#2080](https://redirect.github.com/thesysdev/openui/pull/2080) | docs(gateway): 免费模型使用指南 | ritvik-thesys | 12-24 | Models 页新增 "Free model usage guidelines"，明确用途与封禁边界 |
| [#2081](https://redirect.github.com/thesysdev/openui/pull/2081) | docs(gateway): 停止请求可能全额计费 | AbhinRustagi | 12-24 | Pricing 页补充：部分 provider 在取消后仍继续生成，费用可能全额收取 |

**进展评估**：
- **表单链路批量加固**：四个修复覆盖"输入 → 校验 → 绑定 → 提交 → 计算"完整链路——这是 AI 生成 UI 与真实业务数据交互的核心路径，本批合入后表单场景可靠性显著提升。
- **双语言服务端对齐闭环**：#2075 完成弃用清理，Python/JS 行为一致。
- **在途 5 条待合并**：[#2076](https://redirect.github.com/thesysdev/openui/pull/2076)（Stop 取消 dashboard 构建）、[#2077](https://redirect.github.com/thesysdev/openui/pull/2077)（favicon resolver）、[#2079](https://redirect.github.com/thesysdev/openui/pull/2079)（静态查询不设刷新间隔）、[#2078](https://redirect.github.com/thesysdev/openui/pull/2078)（版本 PR）、[#2063](https://redirect.github.com/thesysdev/openui/pull/2063)（模板依赖刷新）。
- **量化**：单日关闭 7 条 PR，其中 5/12 的更新来自社区贡献者（i-subham23 ×4、akshaytheflash ×1）；社区 PR 处理周期约 3 天，响应效率高。

---

## 3. 社区热点

1. **[#1951](https://redirect.github.com/thesysdev/openui/issues/1951) 飞书 (Feishu/Lark) 卡片渠道** — 2 条评论，12-24 仍有更新，是当前讨论最多的 Issue。诉求：`@openuidev/channels` 已原生支持 Slack/Teams/Discord/Telegram/WhatsApp 五个 IM，唯独飞书团队只能降级 markdown 或自维护 card adapter，而飞书有原生 Card JSON 2.0 格式。背后是**中文企业市场覆盖**的明确呼声。
2. **[#2000](https://redirect.github.com/thesysdev/openui/issues/2000) supermemory 记忆 Cookbook** — 1 条评论，来自 supermemory 团队（开 Issue 前已与维护者 DM 沟通）。诉求：booking assistant 新线程"完全不记得老客人"，希望用其记忆 API 构建跨线程记忆示例，带明显生态合作属性。
3. **[#2082](https://redirect.github.com/thesysdev/openui/issues/2082) 126 仓库组件候选调研**（今日新增）— 对"哪些可视化库值得做成 `@openuidev` 组件"做证据化摸底，直接为组件路线图提供输入；暂无评论，等待维护者接洽。

整体看，Issue 评论量不大（3 条合计 3 评论），讨论焦点集中在**渠道扩张、记忆能力、组件生态**三个方向，与当前开发重心（表单可靠性、发版节奏）互补。

---

## 4. Bug 与稳定性（按严重程度排序）

| 级别 | 问题 | 现象 | 修复状态 |
|---|---|---|---|
| 高 | [#2038](https://redirect.github.com/thesysdev/openui/pull/2038) 跨表单数据泄漏 | 发送一个表单会带上另一个的值（空反馈表单携带支付表单卡号），存在敏感数据误传风险 | ✅ PR 已关闭 |
| 高 | [#2040](https://redirect.github.com/thesysdev/openui/pull/2040) $variable 单项绑定失效 | `Input($form.name)` 等显示正常但改动不回写，待办勾选不生效，核心语言能力受损 | ✅ PR 已关闭 |
| 中 | [#2039](https://redirect.github.com/thesysdev/openui/pull/2039) 数值字符串计算失败 | 选 "360" 传给 `@Payment` 得到 0 或空结果 | ✅ PR 已关闭 |
| 中 | [#2041](https://redirect.github.com/thesysdev/openui/pull/2041) 空白字符串绕过必填校验 | 必填字段提交 `"   "`（纯空格）可通过 | ✅ PR 已关闭 |
| 中 | [#2076](https://redirect.github.com/thesysdev/openui/pull/2076) dashboard 停止语义 | Stop 不取消构建中的 dashboard；关闭标签页/断线却可能中断 | ⏳ PR 待合并 |

**补充说明**：
- 今日 3 条 Issue 均为 enhancement，**无新增 bug / 崩溃 / 回归报告**；本轮修复密集指向"正确性"而非"崩溃"，整体稳定性趋势向好。
- 兼容性提醒：#2075 落地后 py-server 的 `generate_system_prompt` 不再需要 `cloud=True`，下个版本发布后建议检查相关调用方。

---

## 5. 功能请求与路线图信号

| 需求 | 信号强度 | 判断 |
|---|---|---|
| [#1951](https://redirect.github.com/thesysdev/openui/issues/1951) 飞书 Card JSON 2.0 渠道 | 中 | 与 channels 包现有 5-IM 布局高度契合，属自然扩张；讨论持续但无 PR，需维护者明确排期 |
| [#2082](https://redirect.github.com/thesysdev/openui/issues/2082) 126 仓库组件评分 | 中 | 为组件路线图提供证据输入，预计进入下一轮组件优先级讨论 |
| [#2000](https://redirect.github.com/thesysdev/openui/issues/2000) supermemory 记忆 cookbook | 低-中 | 以 docs/cookbook 形式落地成本低、兼有生态合作价值，与"记忆能力"呼声方向一致 |

**近期发版信号**：[#2078](https://redirect.github.com/thesysdev/openui/pull/2078)（Changesets version PR）已就位，合并即自动发布 npm，**预计包含**上节四个表单/绑定修复 + py-server prompt 对齐 + Gateway 文档更新。[#2079](https://redirect.github.com/thesysdev/openui/pull/2079) 与 [#2076](https://redirect.github.com/thesysdev/openui/pull/2076) 能否赶上本次发版取决于 review 进度。[#2063](https://redirect.github.com/thesysdev/openui/pull/2063) 合并后可确保新脚手架直接使用最新依赖。

---

## 6. 用户反馈摘要

**来自 Issue 讨论**：
- **飞书用户（[#1951](https://redirect.github.com/thesysdev/openui/issues/1951)）**：痛点是飞书内无法原生渲染 OpenUI Lang，"要么降级 markdown、要么自己维护一套 card adapter"，维护成本集中在适配层；典型场景是以飞书为办公主 IM 的团队。
- **supermemory（[#2000](https://redirect.github.com/thesysdev/openui/issues/2000)）**：痛点是 booking assistant "新线程对客人此前的一切一无所知"，跨线程记忆缺失；场景为酒店/预约类助手识别回头客。对 cookbook 机制本身态度正面（愿意基于其构建示例）。
- **社区贡献者 synergiator（[#2082](https://redirect.github.com/thesysdev/openui/issues/2082)）**：对组件扩张方式的态度是"要证据、不要拍脑袋"——先给 126 个候选库打分再决定做哪些组件，反映社区希望路线图决策透明化。

**从 PR 描述反推的用户痛点（补充参考）**：
- [#2079](https://redirect.github.com/thesysdev/openui/pull/2079)：数据不变的查询也每 60 秒强制刷新 → 资源浪费与无谓刷新。
- [#2077](https://redirect.github.com/thesysdev/openui/pull/2077)：内联引用强制请求 Google favicon 服务 → 隐私/离线/合规顾虑（自托管场景敏感）。
- [#2081](https://redirect.github.com/thesysdev/openui/pull/2081)：停止请求仍被全额计费 → 计费透明度困惑。
- [#2080](https://redirect.github.com/thesysdev/openui/pull/2080)：免费模型用途边界不清 → 担心误用导致权限被回收。

---

## 7. 待处理积压

| 项 | 状态 | 时长 | 建议 |
|---|---|---|---|
| [#1951](https://redirect.github.com/thesysdev/openui/issues/1951) 飞书渠道 | OPEN，2 评论，无 PR | 创建 11 天 | 讨论在推进但无决策输出，建议维护者给出 accept/排期，或转化为 good first issue |
| [#2000](https://redirect.github.com/thesysdev/openui/issues/2000) supermemory cookbook | OPEN，1 评论 | 创建 9 天 | 外部团队在等回应，建议明确合作形式，避免冷处理 |
| [#2063](https://redirect.github.com/thesysdev/openui/pull/2063) 模板/示例依赖刷新 | OPEN（bot PR） | 打开 3 天 | 凭证无关验证已通过，低风险，建议尽快合并以配合 #2078 发版 |
| [#2078](https://redirect.github.com/thesysdev/openui/pull/2078) 版本 PR | OPEN | 1 天 | 发布节奏决策点：合并即自动发 npm |

#2076 / #2077 / #2079 均为 12-24 新开，属正常 review 周期，不计入积压。

**健康度小结**：当前快照内最老活跃 Issue 仅 11 天，无超 30 天挂起项，积压极浅；配合单日 7 条 PR 关闭、约 3 天的社区 PR 处理周期、约 42% 的社区贡献占比，项目维护响应与社区参与均处于健康水平。下一个观察点：#2078 合并后的发版内容与 #1951 的取舍。

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render 项目动态日报 · 2026-12-25

**数据窗口**：过去 24 小时（2026-12-24 更新）｜**仓库**：[vercel-labs/json-render](https://github.com/vercel-labs/json-render)

---

## 1. 今日速览

过去 24 小时项目共产生 12 条动态：Issue 更新 1 条（新增 0、关闭 1），PR 更新 11 条（开放 10、合并/关闭 1），无新版本发布。核心事件是悬置约 9 个月的验证数据丢失 Bug [#222](https://redirect.github.com/vercel-labs/json-render/issues/222) 随修复 PR [#654](https://redirect.github.com/vercel-labs/json-render/pull/654) 关闭而正式闭环。整体呈「重研发推进、轻新增反馈」形态：10 个开放 PR 同日集中更新，其中 9 个来自贡献者 lahfir 的成体系性能优化系列；同时有两位社区贡献者活跃——Railly 的修复已落地，新面孔 zbalda 昨日提交首个安全文档 PR。圣诞假期未影响开发节奏，项目健康度良好，但贡献集中度（lahfir 占开放 PR 的 90%）构成评审吞吐与 bus factor 双重风险。

## 2. 版本发布

本期无新版本发布。

## 3. 项目进展

### ✅ 今日落地：`catalog.validate()` 数据完整性修复

- PR [#654](https://redirect.github.com/vercel-labs/json-render/pull/654)（fix(chat): preserve spec state through catalog.validate，作者 Railly）已关闭；鉴于其对应的 Issue [#222](https://redirect.github.com/vercel-labs/json-render/issues/222) 同日关闭，判定为修复已合入的可能性高。
- **修复内容**：`catalog.validate()` 此前在返回 `success: true` 的同时静默剥离 schema 未声明的字段（`on`、`repeat`、`watch`、`state`）；而 `@json-render/chat` 依赖 `spec.state` 解析 `$state`/`$item`/`$index`/`$template`，card/modal schema 均未声明 `state`，导致经校验的 spec 丢失状态、渲染完全失效。
- **意义**：这是「AI 生成 spec → 先校验再渲染」主流工作流中的核心断点；该 Issue 自 2026-03-16 悬置 9 个月后由社区修复，PR 从提交（12-19）到关闭仅 5 天，外部贡献闭环效率值得肯定。

### 🔄 在途：10 个开放 PR（均于昨日有更新）

| PR | 主题 | 提交日 | 一句话说明 |
|---|---|---|---|
| [#658](https://redirect.github.com/vercel-labs/json-render/pull/658) | feat(core) | 12-21 | 渲染器按 state 路径订阅，只通知变更路径的读取者 |
| [#660](https://redirect.github.com/vercel-labs/json-render/pull/660) | perf(react) | 12-21 | 仅重渲染读取了变更路径的元素（另依赖窗口外 #659） |
| [#661](https://redirect.github.com/vercel-labs/json-render/pull/661) | perf(react) | 12-21 | 每个 network chunk 只向 React 发布一次 spec |
| [#662](https://redirect.github.com/vercel-labs/json-render/pull/662) | perf(react) | 12-21 | 流式更新只 diff 被流替换的元素 |
| [#614](https://redirect.github.com/vercel-labs/json-render/pull/614) | fix(core) | 12-16 | 流式 state 更新发布路径级不可变快照 |
| [#609](https://redirect.github.com/vercel-labs/json-render/pull/609) | feat(core) | 12-16 | SpecStream 行级结果、patch 校验与统一诊断 |
| [#593](https://redirect.github.com/vercel-labs/json-render/pull/593) | fix(core) | 12-15 | DynamicValueSchema 与 resolveActionParam 表达式对齐 |
| [#634](https://redirect.github.com/vercel-labs/json-render/pull/634) | feat(shadcn) | 12-18 | 补齐 24 个组件的 catalog `example` |
| [#633](https://redirect.github.com/vercel-labs/json-render/pull/633) | feat(shadcn) | 12-18 | Card 增加 typed `gap` 属性（refs [#145](https://redirect.github.com/vercel-labs/json-render/issues/145)） |
| [#666](https://redirect.github.com/vercel-labs/json-render/pull/666) | docs | 12-24 | 文档示例统一走 `sanitizeUrl` |

**整体进度评估**：今日实际落地 1/11（约 9%），单日合入幅度有限；但在途队列构成一个连贯的「流式性能 + 细粒度响应式 + schema 对齐 + catalog 完备性」版本级波次。注意 #658→#660→#661→#662 为堆叠依赖链（#633 另依赖窗口外的 #632），一旦评审启动可整体落地，边际收益大。

## 4. 社区热点

本期互动数据最集中的条目是 Issue [#222](https://redirect.github.com/vercel-labs/json-render/issues/222)（评论 2、👍 1，今日关闭）：

- **诉求本质**：用户将 AI 生成的 spec 经 `catalog.validate()` 作为安全闸门，却得到「原始使用渲染正常、校验后完全崩坏」的结果——事件处理器与 repeat 列表失效，且 `success: true` 毫无告警。背后是用户对**校验往返无损（round-trip safe）**的强预期：validate 应是守门人，而非静默的数据过滤器。
- 该问题由社区成员 Railly 以 PR [#654](https://redirect.github.com/vercel-labs/json-render/pull/654) 修复，展示了「用户报告 → 社区修复 → 官方采纳」的完整闭环。
- 昨日新增的 PR [#666](https://redirect.github.com/vercel-labs/json-render/pull/666)（zbalda）同样值得关注：作者依据官方 renderers 指南的强制安全要求，指出 Link 与 navigate 文档示例未对 spec URL 调用 `sanitizeUrl`，理由是「spec 常由 AI 生成或被分享」——社区已将 **AI 生成内容的安全默认值**视为项目承诺，并主动监督文档与规范的一致性。
- ⚠️ 数据说明：本期 PR 评论数缺失，热度判断基于 Issue 互动数据与更新时间线推断。

## 5. Bug 与稳定性

今日无新增 Bug 报告（新增 Issue 为 0），无崩溃/回归类反馈。存量问题按严重度排列：

| 严重度 | 问题 | 修复状态 |
|---|---|---|
| 🔴 高（已修复） | [#222](https://redirect.github.com/vercel-labs/json-render/issues/222)：`validate()` 静默剥离 `on`/`repeat`/`watch`/`state`，校验后渲染崩溃 | ✅ 今日随 [#654](https://redirect.github.com/vercel-labs/json-render/pull/654) 关闭 |
| 🔴 高 | [#614](https://redirect.github.com/vercel-labs/json-render/pull/614)：流式 state 数组原地变异 + 浅拷贝发布，`StateProvider` 看到同一引用，**repeat 列表在流结束前保持空白** | 🟡 修复 PR 开放待评审 |
| 🟠 中高 | [#593](https://redirect.github.com/vercel-labs/json-render/pull/593)：`DynamicValueSchema` 只接受标量与 `$state`，拒斥 `resolveActionParam` 实际支持的 `$item`/`$index`/`$bindState`/`$bindItem`/`$template`/`$computed`/`$cond`、数组及嵌套对象，造成**误报性校验失败** | 🟡 修复 PR 开放待评审 |
| 🟡 中 | [#609](https://redirect.github.com/vercel-labs/json-render/pull/609)：非法 patch（非字符串 `path`/`from`）应用中途抛 `TypeError`，畸形行与失败 `test` patch 被静默丢弃、无统一诊断 | 🟡 修复 PR 开放待评审 |
| 🔵 低（防御性） | [#666](https://redirect.github.com/vercel-labs/json-render/pull/666)：文档示例绕过 `sanitizeUrl`，与自身安全规范不一致 | 🟡 修复 PR 开放待评审 |

**结论**：风险集中在流式渲染（#614）与校验器（#593）两处已知缺陷，均已有对应 fix PR 在途，合并即可消除；今日落地的 #654 已移除校验链路中最危险的一环。

## 6. 功能请求与路线图信号

今日无用户新提功能请求，路线图信号全部来自在途 PR 方向：

- **细粒度响应式架构**（[#658](https://redirect.github.com/vercel-labs/json-render/pull/658)）：core 层 `store-utils` 可列出元素读取的 state 路径、只通知变更路径的读取者——从「全量订阅」向「路径订阅」的地基型迁移，直接被 #660 消费。
- **React 流式性能三连**（[#660](https://redirect.github.com/vercel-labs/json-render/pull/660) / [#661](https://redirect.github.com/vercel-labs/json-render/pull/661) / [#662](https://redirect.github.com/vercel-labs/json-render/pull/662)）：以 1,967 个真实 shadcn 元素 + 1,000 次连续 state 更新为基准，目标是「每次写入只渲染相关元素、每个网络分块只触发一次 React 更新、只 diff 被替换的元素」。**这是下一版本最可能的头条主题。**
- **AI 友好的 catalog 完备性**（[#634](https://redirect.github.com/vercel-labs/json-render/pull/634)）：为 24 个缺失 `example` 的 shadcn 组件补齐示例，并测试校验全部 36 个组件示例与 prop schema 的一致性——直接提升 prompt 生成质量。
- **组件 API 灵活性**（[#633](https://redirect.github.com/vercel-labs/json-render/pull/633)）：Card 硬编码 `gap-3` 改为 typed `gap`（`none|sm|md|lg`），refs [#145](https://redirect.github.com/vercel-labs/json-render/issues/145)，老需求终于进入实现。
- **纳入下版本判断**：#658/#660/#661/#662 为堆叠依赖链，必然整体合入，构成性能主题版本主体；#614/#609/#593 修复型 PR 大概率随版本发布；#633/#634/#666 低风险增量，可能先行合入。

## 7. 用户反馈摘要

- **校验即断点**（[#222](https://redirect.github.com/vercel-labs/json-render/issues/222)，rohanajayjain）：「spec 直接渲染正常，过一遍 `catalog.validate()` 后完全崩坏」——痛点是**静默数据丢失叠加误导性的 `success: true`**；用户预期校验是无损安全闸门。该反馈获社区共鸣（2 评论、1 👍）并直接催生修复。
- **chat 包的真实生产路径**（[#654](https://redirect.github.com/vercel-labs/json-render/pull/654)，Railly）：`@json-render/chat` 的 card/modal schema 未声明 `state`，校验后 `$state`/`$item`/`$index`/`$template` 全部解析失败——印证「chat + 校验管线」组合是实际使用场景。
- **对安全承诺的监督**（[#666](https://redirect.github.com/vercel-labs/json-render/pull/666)，zbalda）：满意点是项目有明确的安全规范（所有 spec URL 必须过 `sanitizeUrl`）；不满意点是**文档自身未以身作则**。
- **总体画像**：用户群以「LLM 生成 spec → 校验 → 流式渲染」为核心工作流，对校验无损性、流式平滑度、AI 内容安全默认值有强预期。

## 8. 待处理积压

- **评审积压是当前最大瓶颈**：10 个开放 PR 全部待评审，最久的 [#593](https://redirect.github.com/vercel-labs/json-render/pull/593) 已等待 10 天，[#609](https://redirect.github.com/vercel-labs/json-render/pull/609) / [#614](https://redirect.github.com/vercel-labs/json-render/pull/614) 9 天；堆叠链（#660→#661→#662）中前置 PR 不合入将阻塞整条链路。建议优先评审 #658/#660 以解锁后续三个。
- **贡献集中度风险**：lahfir 一人持有 9/10 开放 PR，覆盖 core/react/shadcn 三个包，bus factor 与评审负荷双重隐患。
- **老 Issue 兑现提醒**：[#145](https://redirect.github.com/vercel-labs/json-render/issues/145)（Card 间距）长期挂起后经 #633 进入实现通道，建议维护者确认状态并同步关联；#222 长达 9 个月的悬置表明「validate 类」缺陷报告易被埋没，建议对校验器相关 Issue 设立专项 triage。
- **新增反馈为零**：过去 24 小时无新开 Issue，用户侧响应欠账为 0（假期因素可能放大了低 inbound 状态）。

---

**健康度小结**：研发活跃、社区闭环能力强（用户报告 → 社区修复 → 快速合入）；短板在评审吞吐与贡献者集中度，若性能系列 PR 能在近期批量落地，下一版本值得期待。

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目日报

**日期：2026-12-25** | 数据来源：github.com/CopilotKit/CopilotKit

---

## 一、今日速览

今日恰逢圣诞节，CopilotKit 呈现「开发不歇、落地暂停」的典型假日形态：过去 24 小时 **20 个 PR 活跃更新（全部待合并，0 合并/关闭）、2 条 Issue 更新（均未关闭）、无新版本发布**。其中 12 个 PR 在今日（12-25）有实质推进，含 1 个今日新建的修复 PR。亮点是新 Bug [#8930](https://redirect.github.com/CopilotKit/CopilotKit/issues/8930)（Slack 消息因 emoji 截断而丢失）在报告后约 24 小时内即获得对应修复 PR [#8931](https://redirect.github.com/CopilotKit/CopilotKit/pull/8931)，社区响应链条运转良好。最热的讨论点是沉寂近一年、今日重新活跃的 A2A 鉴权问题 [#3170](https://redirect.github.com/CopilotKit/CopilotKit/issues/3170)（5 条评论）。从 PR 脉络看，项目正处于**文档体系大重构 + MCP Apps 核心化**的密集开发期，合并与发布节奏受假日影响明显放缓。

---

## 二、版本发布

今日无新版本发布（最近无 Release 记录）。大量在途 PR（含带 breaking 标记的 [#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821)）预示假期结束后可能迎来一次集中合并与发版窗口。

---

## 三、项目进展

今日 **0 个 PR 合并**，但 20 个在途 PR 持续推进，按主题梳理如下：

**🔧 核心架构与运行时（价值最高）**
- [#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821) `refactor(core)!`：将 MCP Apps host 从独立包迁入 core，使 React / Vue / Angular 共享一份 `@modelcontextprotocol/ext-apps` 集成。**带 breaking 标记**，合并后将改变 workspace 包结构，是下阶段架构主线。
- [#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811)：`@ag-ui/langgraph` 0.0.46 → 0.0.49，修复 LangGraph 流提前关闭导致 `RUN_FINISHED` 早于最终状态到达的问题，并在 `@copilotkit/runtime` 与 `@copilotkit/sdk-js` 中同步锁版本。
- [#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686)：自托管 runtime 在 key 为占位符格式（`ck_dummy_*`）时不再无限重连托管 Intelligence 网关——此前某实例**每天 11.2 万次无效 403 握手，持续两个月**。
- [#8919](https://redirect.github.com/CopilotKit/CopilotKit/pull/8919)：server tool 返回空值时发送 `null` 而非 `undefined`，避免 `TOOL_CALL_RESULT` 事件 Zod 校验失败导致整个 run 崩溃。

**🐛 Bug 修复（外部贡献）**
- [#8931](https://redirect.github.com/CopilotKit/CopilotKit/pull/8931)（今日新建）：Slack `ChunkedMessageStream` 不再在 UTF-16 代理对中间切分 chunk，修复长回复发送失败/丢字。
- [#8910](https://redirect.github.com/CopilotKit/CopilotKit/pull/8910)：`matchesAcceptFilter` 正确处理逗号列表中的 `*/*` 通配项。
- [#8401](https://redirect.github.com/CopilotKit/CopilotKit/pull/8401)：json-schema → Zod 转换器对无类型数组/缺失 `items` 增加防护，消除 `TypeError`。

**📚 文档栈大重构（tylerslaton 主导，7-PR 栈式推进）**
- 栈底 [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)（站内搜索按页面排名）、栈顶预览 [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483)（明示 do-not-merge）、[#8486](https://github.com/CopilotKit/CopilotKit/CopilotKit/pull/8486)（为每个前端×框架组合提供真实 quickstart，废弃框架落地页）。
- 周边补充：[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)（Python quickstart 补齐 `azure-identity` 与 fail-closed 授权示例）、[#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354)（Python A2UI 后端注入）、[#8382](https://redirect.github.com/CopilotKit/CopilotKit/pull/8382) / [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) / [#8543](https://redirect.github.com/CopilotKit/CopilotKit/pull/8543)（Vue 工具渲染、子代理委托日志、Mastra 状态渲染对齐）。

**🧪 质量基础设施（showcase）**
- [#8925](https://redirect.github.com/CopilotKit/CopilotKit/pull/8925)：dashboard 将集成宕机（D1/D2 失败）与功能失败分开显示，避免一个后端故障被渲染成满屏红。
- [#8927](https://redirect.github.com/CopilotKit/CopilotKit/pull/8927)：D5/D6 通过需完整公共动作记录作为证据，缺失则标记 `unverified`（opt-in）。

**整体评估**：今日进展体现在在途工作量的持续累积而非代码落地。文档相关 PR 占 20 个中的 11 个，是当前最大工作流；核心代码类 PR（#8821、#8811、#8686、#8919）合计 4 个，均指向运行时稳定性与架构整合。假期结束后需集中消化合并积压。

---

## 四、社区热点

**1. [Issue #3170](https://redirect.github.com/CopilotKit/CopilotKit/issues/3170) — A2A 鉴权头透传失败（最热，5 条评论）**
2026-02-09 创建、沉寂多时后于今日重新更新。用户在 Vercel + hono 自托管 `CopilotRuntime` + `A2AAgent` 的场景中发现 **Authorization header 不会传递给 A2A agent**。背后诉求：A2A 多 agent 架构在生产落地时，鉴权边界是硬性前提，该问题直接阻断企业自托管场景。10.5 个月未关闭 + 今日仍有动静，说明持续有新用户踩坑。

**2. [Issue #8930](https://redirect.github.com/CopilotKit/CopilotKit/issues/8930) — Slack emoji 截断导致消息丢失（新增）**
`ChunkedMessageStream` 按字节窗硬切长回复，切点落在 emoji（代理对）中间时，Slack 旧流式路径会**发送失败或丢失文本**。诉求：channels 多渠道产品线的消息可靠性，尤其非 ASCII 内容。1 条评论 + 当日出现修复 PR，响应链健康。

**3. [PR #8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686) 的运维故事（隐性热点）**
描述中披露的真实生产数据极具信号价值：一个自托管 runtime 因无法识别占位符 key，**两个月内向托管网关发起每日 11.2 万次被 403 拒绝的握手**。反映自托管部署与托管 Intelligence 网关之间的隐式耦合是真实且长期的用户痛点。

**贡献者构成**：tylerslaton 主导文档栈（8+ PR），ykakade 负责 showcase 质量体系，sinaAvZ、jimmyallinai、chiliec、ajsai47、lhy-dcf 等外部贡献者提交了针对性修复——外部贡献 pipeline 活跃，项目健康度良好。

---

## 五、Bug 与稳定性（按严重程度排列）

| 严重度 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| 🔴 高 | [#3170](https://redirect.github.com/CopilotKit/CopilotKit/issues/3170) A2A 场景 Authorization header 未透传（安全相关，10.5 个月未决） | Issue OPEN | **无关联 fix PR** ⚠️ |
| 🔴 高 | [#8930](https://redirect.github.com/CopilotKit/CopilotKit/issues/8930) Slack 长回复 emoji 被劈开 → 发送失败/丢文本 | Issue OPEN | ✅ [#8931](https://redirect.github.com/CopilotKit/CopilotKit/pull/8931)（今日提交） |
| 🟠 中高 | server tool 返回空值 → ZodError 终止整个 run | Fix PR 在途 | [#8919](https://redirect.github.com/CopilotKit/CopilotKit/pull/8919) |
| 🟠 中高 | LangGraph 流提前关闭，`RUN_FINISHED` 早于最终状态（状态丢失） | Fix PR 在途 | [#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811) |
| 🟠 中高 | 非法 key 下无限重试托管网关（112k 次/天 × 2 月） | Fix PR 在途 | [#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686) |
| 🟡 中 | json-schema 转换器遇 untyped array / 缺失 `items` 抛 `TypeError` | Fix PR 在途（积压 6 周） | [#8401](https://redirect.github.com/CopilotKit/CopilotKit/pull/8401) |
| 🟡 低中 | `matchesAcceptFilter` 不识别逗号列表内的 `*/*` | Fix PR 在途 | [#8910](https://redirect.github.com/CopilotKit/CopilotKit/pull/8910) |

**稳定性结论**：除 #3170 外，今日所有已知 bug 均有在途修复；但因合并数为 0，**没有任何修复真正抵达用户**。#3170 是唯一无修复路径的长期安全相关问题，需优先补位。

---

## 六、功能请求与路线图信号

今日无显式 feature request Issue，但从 PR 脉络可清晰读出下阶段方向：

- **MCP 生态深化（最强信号）**：[#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821) 将 MCP Apps host 统一进 core 且带 breaking 标记，叠加 [#8929](https://redirect.github.com/CopilotKit/CopilotKit/pull/8929)（Claude-Mem stdio/OAuth MCP 接入示例）——MCP 外部应用跨框架集成大概率是下个大版本主线，且**将伴随包结构破坏性变更**，用户需留意迁移。
- **AG-UI / A2A 协作**：[#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811) 锁定 `@ag-ui/langgraph` 0.0.49 与 #3170 的持续讨论表明 A2A 是持续投入方向，鉴权透传或是待补短板。
- **Channels 多渠道**：Slack 流式修复（#8930/#8931）与 WhatsApp 文档修缮（[#7607](https://redirect.github.com/CopilotKit/CopilotKit/pull/7607)）显示 channels 产品线进入打磨期。
- **文档站全面翻新**：7-PR 文档栈 + per-framework quickstarts（[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)）预示大版本将同步发布全新文档体系。
- **质量门禁证据化**：[#8925](https://redirect.github.com/CopilotKit/CopilotKit/pull/8925) / [#8927](https://redirect.github.com/CopilotKit/CopilotKit/pull/8927) 表明团队在为大规模集成构建可信回归防线，为后续快速迭代铺路。
- **Provider 生态扩张**：[#8926](https://redirect.github.com/CopilotKit/CopilotKit/pull/8926)（Hopscotch 加入 OpenAI 兼容列表，关闭 #8892）延续低门槛接入第三方推理商的策略。

---

## 七、用户反馈摘要

- **自托管鉴权是硬伤**（[#3170](https://redirect.github.com/CopilotKit/CopilotKit/issues/3170)）：用户在 Vercel/hono 上自建 runtime 并通过 `A2AClient` 连接自研 agent，鉴权头无法透传。5 条评论表明多位用户在同类生产场景受阻。**不满意点：安全集成的文档与实现缺口。**
- **多渠道消息可靠性**（[#8930](https://redirect.github.com/CopilotKit/CopilotKit/issues/8930)）：用户在 Slack 渠道发送长回复时遭遇随机失败/丢字，根因是多字节字符边界处理。**不满意点：channels 对非 ASCII 内容的边界健壮性。**
- **自托管与托管网关的隐性耦合**（[#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686) 描述）：自托管用户两个月承受每日 11.2 万次无效握手，且占位符 key 未被识别为「应跳过 Intelligence」。**痛点：失败重试无上限、自托管/托管边界不清晰。**
- **接入便利性诉求**：用户主动请求将 Hopscotch 等 OpenAI 兼容提供商纳入文档（#8892 → PR #8926），并贡献 Claude-Mem MCP 接入示例（#8929），显示用户在积极扩展集成面。**满意点：社区愿意深度参与共建。**
- **整体画像**：用户群已在真实生产（Vercel、Slack 渠道、自托管网关）中使用较深，反馈集中于「生产化最后一公里」——鉴权、重试策略、多字节字符、空值边界等工程细节。

---

## 八、待处理积压

**⚠️ 建议维护者优先关注：**

1. **[Issue #3170](https://redirect.github.com/CopilotKit/CopilotKit/issues/3170)**：2026-02-09 创建，**已 10.5 个月未关闭**，今日仍有更新，且为安全相关问题、无任何关联 fix PR——积压清单首位。
2. **[PR #7607](https://redirect.github.com/CopilotKit/CopilotKit/pull/7607)**：2026-10-03 提交的社区文档修复（WhatsApp 死链），**近 3 个月待 review**，存在社区贡献者流失风险。
3. **文档栈 PR 群（9 个，多为 11 月提交，等待 1 个月以上）**：[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)(11-10)、[#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354)(11-11)、[#8382](https://redirect.github.com/CopilotKit/CopilotKit/pull/8382)(11-12)、[#8401](https://redirect.github.com/CopilotKit/CopilotKit/pull/8401)(11-14)、[#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456)/[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)(11-17)、[#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483)/[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)(11-19)、[#8543](https://redirect.github.com/CopilotKit/CopilotKit/pull/8543)(11-23)。栈式结构下审查延迟会传导放大，其中 #8401 是修复运行时 `TypeError` 的代码 PR，积压近 6 周应尽快合并。
4. **12 月高价值 PR（10-18 天待合并）**：[#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686)(12-07)、[#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811)/[#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821)(12-15)，均涉及运行时稳定性或核心架构。

---

## 健康度小结

| 维度 | 评估 |
|---|---|
| 开发活跃度 | 🟢 良好 — 20 PR/24h 持续更新，12 个今日有推进 |
| 社区贡献 | 🟢 良好 — 外部贡献者提交 6+ 个针对性修复，issue→fix PR 响应 < 24h |
| 合并吞吐 | 🟡 偏低 — 假日 0 合并，20 个待合并 PR 中 11 个来自 11 月，积压偏高 |
| Bug 修复覆盖 | 🟡 中等 — 7 个已知 bug 中 6 个有在途修复，唯 #3170 无修复路径 |
| 发布节奏 | ⚪ 静默 — 无新版本，预计假期后集中释放 |

**核心提醒**：假期后首周应优先处理 #3170（安全 + 长期未决）与文档栈分批合并，避免 breaking 重构 #8821 与 9 个文档 PR 同时落地造成发布风险叠加。

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*