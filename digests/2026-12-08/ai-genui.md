# 生成式 UI 生态日报 2026-12-08

> Issues: 55 | PRs: 140 | 覆盖项目: 4 个 | 生成时间: 2026-12-08 10:18 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析 · 2026-12-08

---

## 1. 生态全景

生成式 UI 赛道已从"概念验证"整体迈入"工程化深耕"阶段，且生态分层开始成型：**协议层**（a2ui，v1.0 后严格化加固）、**运行时层**（OpenUI，四框架统一收敛至 lang-core）、**渲染库层**（json-render，能力扩展至全框架 SSR 与终端 TUI）、**应用框架层**（CopilotKit，用户已进入生产落地期）。四项目当日合计约 54 条 Issue 更新、**140 条 PR 更新、7 个包版本发布**（含 OpenUI 六包协同的 1.3.0），整体动能强劲。值得注意的结构性信号是：CopilotKit 的 Angular 生成式 UI 直接构建在 a2ui 的 `@a2ui/web_core` 之上（#8139、#8659），"协议被框架消费"的分层依赖已经实际发生。下一阶段的共同议题高度趋同：跨平台渲染、状态重建、LLM 输出符合率、安全加固与评估工业化。

---

## 2. 各项目活跃度对比

| 指标 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| Issue 更新 | 23 | ≈7–8* | 1 | 23 |
| — 新开/活跃 | 19 | ≈6–7* | 0 | 6 |
| — 关闭 | 4 | 1（#395） | 1（#369） | **17** |
| Issue 关闭 : 新开 | 0.21 | ≈0.15 | —（无新开） | **2.8** |
| PR 更新 | 50 | 29 | 13 | 48 |
| — 待合并 | 46 | 15 | 2 | 37 |
| — 合并/关闭 | 4 | 14 | 11 | 11 |
| **PR 合并率** | 8% | 48% | **85%** | 23% |
| 版本发布 | 0 | **6**（1.3.0×5 + server 0.7.0） | 0（临近） | 1（angular/v0.7.0） |

*注：OpenUI 源报告未给出 Issue 总数，按文中提及条目估算。

**解读**：
- **总量**：a2ui 与 CopilotKit 为双头部（各 23 Issue / 48–50 PR）；OpenUI 中等量级但发布最密集；json-render 量小而快。
- **吞吐质量分化明显**：json-render 合并率 85%（单人直通式交付）；OpenUI 48%；CopilotKit 23% 但 Issue 净清理 17:6，处于主动清积压状态；a2ui 仅 8%，**92% PR 待合并为四项目之最，review 带宽是首要瓶颈**。
- **发布窗口**：OpenUI 六包协同 1.3.0 是当日最大交付事件；a2ui 零发布但有 4 个 breaking PR 在途（#4347/#4349/#4452/#3930）；json-render 的 SSR+TUI 已全部入主线，重要版本临近。

---

## 3. 共同关注的功能方向

**① 跨框架 / 跨平台渲染扩张（4/4 项目）**
- OpenUI：1.3.0 将 React/Vue/Svelte/Angular 收敛至统一运行时，SwiftUI/Compose 原生落地（9 个月诉求 #395 闭环）
- CopilotKit：angular v0.7.0 原生 GenUI，补齐与 React 端差距
- json-render：react/vue/svelte/solid + next/tanstack-start 全覆盖
- a2ui：社区自发提交 .NET SDK（#4510）、ESP32/LVGL 渲染器（#4664）、Cloudflare 边缘渲染器（#4243）
- → 共同诉求：渲染目标从浏览器扩展到原生、服务端、边缘、终端、微控制器

**② SSR / 服务端化（3 项目）**
- json-render：#369 七条 PR 全链路落地（RSC 兼容、避免客户端运行时进浏览器包）
- OpenUI：server 0.7.0 导出 `generateSystemPrompt`、Python server（#1742）在途
- a2ui：Cloudflare 渲染器（#4243）
- → 首屏性能、包体积、SEO 是共同驱动

**③ 会话状态重建 / 恢复（3 项目）**
- a2ui：#2932（post-action 短暂状态重连后丢失）、#4620（RendererState 重建所需消息）——已被识别为应提升至规范层的议题
- CopilotKit：#8075 线程恢复优先采用规范工具结果，替代 "Forwarded to client" 占位符
- OpenUI：#1821 去重查询随发起语句消失被整体丢弃
- → 多渲染器重连、晚加入、历史回放是共同未解场景

**④ LLM 输出符合率 / prompt 工程（4/4 项目）**
- a2ui：#4609 实测**约 19% 模型输出**因 kebab-case id 被拒，UAX #31 规则未写入 prompt
- OpenUI：#1867 动态 prompt 路由（KV-cache 保留 + $defs 闭包）
- json-render：TUI 包内置 `skills/tui/SKILL.md` 供 agent 学习
- CopilotKit：Ask AI 护栏加固（#8434）、simple-english skill 收窄（#8707）
- → "规范对 LLM 的可遵循性"成为各项目采用率的核心变量

**⑤ 安全加固：资源型攻击面（3–4 项目）**
- a2ui：ReDoS（#4236，256 字符输入即可挂起渲染器）、无界列表索引内存放大（#2420，挂置 3 个月）
- json-render：TUI action 模板可致进程内存耗尽（#545，DoS 级）
- OpenUI：解析器 action slot 绕过（#1862）
- → 执行不可信 LLM 输出的固有风险，在 v1.0 / 大版本后集中显性化；外部安全研究者（Tessl）已开始主动扫描 a2ui（#4476）

**⑥ 评估 / 质量保障工业化（4/4 项目）**
- a2ui：eval 四部曲（三阶段 scorer、judge 校准、CUJ 数据集、分层 CI 门禁）
- CopilotKit：1,028 页文档自动审计、2,704 个代码块可运行校验、431 页 aimock+Playwright E2E
- OpenUI：三框架示例矩阵标准化，降低跨框架评估成本
- json-render：`createTestTui` 测试运行时

---

## 4. 差异化定位分析

| 维度 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| **生态位** | 协议 / 规范中立层 | 产品化 GenUI 平台 | 轻量渲染库 | 应用内 AI 副驾驶框架 |
| **技术路线** | v1.0 规范 + 多语言 SDK（Dart/Swift/Python/.NET）+ 渲染器中立 | lang-core 统一运行时 + 薄框架适配层 + 原生双端 | JSON spec + 全框架 SSR + TUI + MCP | React/Vue/Angular 组件体系 + HITL/interrupt 深化 |
| **目标用户** | 宿主应用、渲染器实现者、agent SDK 作者 | TS 全栈与多框架团队 | React/Next.js 全栈开发者、CLI/agent 工具作者 | 在产品中嵌入 AI 协作界面的团队 |
| **当前重心** | 严格校验、安全修复、eval 基建 | 统一运行时落地、DevTools 均等化 | SSR + 终端新形态扩张 | 文档大规模重构、性能/包体优化 |
| **商业形态** | 开源社区（Cloudflare 等厂商参与迹象） | 开源 + OpenUI Cloud/Gateway/Templates | Vercel Labs 实验项目 | 开源 + 商业生态 |

**两点关键洞察**：
- **"规范 vs 实现"的分野最为清晰**：a2ui 在做"HTTP 级"的标准化工作（catalogId、消息版本校验、跨渲染器一致性 #4638），其余三者都在做框架/平台级的实现收敛。四项目恰好各占一个生态位，正面冲突有限。
- **依赖传导已经发生**：CopilotKit Angular catalog 直接依赖 `@a2ui/web_core`，a2ui 的 breaking changes 将沿层级向下游传导——下游项目用户需建立上游版本监控意识。

---

## 5. 社区热度与成熟度

| 项目 | 讨论热度 | 贡献结构 | 成熟度判断 |
|---|---|---|---|
| **CopilotKit** | 高（热点帖 8/7/5/5 评论，聚焦生产性能与静默失败） | 梯队成型：核心维护者 + 社区成员承担 core 修复+ 新人当日三连发 | **生产落地期**——用户精确到行号级审计包体、关注构建警告与部署形态 |
| **a2ui** | 深度最高（#2932 达 9 评论的规范讨论；mogera551 七连发 Express 流式语义 FR） | 生态自生长（.NET/ESP32/Cloudflare 社区 PR）+ 内部 agent dogfooding；review 积压 92% | **标准化中期**（v1.0 后加固） |
| **OpenUI** | 中（#1866 三评论；toJSX 提案来自知名生态贡献者） | 维护者主导，外部贡献者热情但协调不足（Flashcard 3 个并行 PR 待裁决） | **产品化快速迭代期** |
| **json-render** | 低（0 新 Issue、外部输入弱） | 极度集中：当日 11 条合并 PR 全部出自单一核心贡献者 lahfir | **早期高速建设期**（bus factor 风险显著） |

**观察**：
- 四项目恰好构成一条生命周期采样：json-render（建设）→ OpenUI（产品化）→ a2ui（标准化）→ CopilotKit（生产），讨论议题也随之递进——新形态扩张 → 生态收录 → 规范语义 → 生产性能。
- **AI 参与维护已在两个项目实际运转**：CopilotKit 出现由自动化 agent 提交的 Issue（#8704）且当日获修复；a2ui 内部 agent 在真实场景中发现自己产品的 bug（#4613）。
- 健康风险排序：json-render 单人依赖 > a2ui review 积压 > CopilotKit 文档栈式 PR（37 待合并、栈深 rebase 成本上升）> OpenUI 贡献者协调。

---

## 6. 值得关注的趋势信号

**① 渲染目标"全环境化"**：Web → 原生双端 → SSR/边缘 → 终端 TUI（json-render 的 TUI+MCP+SKILL.md 组合）→ 微控制器（a2ui ESP32/LVGL）。渲染器中立设计正在兑现价值，选型时应优先考察目标平台覆盖。

**② "AI 维护 AI 项目"的闭环成型**：agent 提 Issue、agent dogfooding 找 bug、judge 校准 eval、反记忆变异生成器——AI 协作开发不再停留在口号，项目自身的维护流程就是最好的参考实现。

**③ 安全战场转向资源耗尽型攻击**：ReDoS、内存放大、模板倍增、action 绕过在三个项目同日出现，且外部安全研究者已入场。生成式 UI 执行不可信输出，**输入校验与资源配额将成为部署标配**，自建渲染器的团队应提前设计防线。

**④ LLM 输出符合率首次被量化**：a2ui 的 19% 失败率是本次数据中唯一的硬指标——对以"agent 生成 UI"为核心价值的项目，这是比功能更优先的采用率变量。规范设计正把"LLM 可遵循性"纳入硬约束（UAX #31、prompt 教学、SKILL.md）。

**⑤ 质量保障进入工业化**：eval 分层 CI、judge 校准、1,028 页文档自动化审计、431 页 E2E 走查——发布标准从"能跑"走向"可度量"，评估基建将成为头部项目的常规门禁。

**⑥ 生态分层与长周期信任积累**：CopilotKit 消费 a2ui 协议，层级间 breaking change 会传导；同时 #395（9 个月）与 #369（10 周）的先后闭环表明，长尾诉求的兑现是社区信任的主要积累方式。

**对开发者的近期行动参考**：
- **选型**：多平台/协议中立 → a2ui；TS 全栈产品 → OpenUI；React/Next 轻量场景 + SSR/终端 → json-render；应用内副驾驶 → CopilotKit
- **升级窗口**：a2ui 下版本含 v1.0 严格化 breaking changes，宿主方应预留迁移评估；OpenUI 1.3.0 建议全包同步升级、避免新旧运行时混用；CopilotKit Angular 用户升级 0.7.0 后可移除 `@a2ui/web_core` overrides
- **高价值贡献缺口**：a2ui ReDoS 的 TypeScript 侧修复（#4236 目前仅有 Dart 侧 PR）、CopilotKit 的 CJS 依赖 ESM 化（#7654）——两处均为明确、无竞争者的问题

---

*本报告基于四项目 2026-12-08 前后 24 小时 GitHub 公开数据的日报汇总；单日快照存在采样噪声，趋势结论建议结合多日数据验证。*

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报 · 2026-12-08

---

## 1. 今日速览

过去 24 小时内，a2ui 项目共有 **23 条 Issue 更新**（19 条新开/活跃，4 条关闭）、**50 条 PR 更新**（46 条待合并，4 条合并/关闭），**无新版本发布**。整体活跃度处于高位，三条主线并行推进：v1.0 校验器严格化（retz8 的 web_core breaking-change 系列 PR 今日全部有更新）、评估体系重构（gspencergoog 的 4 个 eval 基建 PR 持续活跃）、社区生态跨平台扩展（.NET、ESP32/LVGL、Cloudflare 渲染器相继提交）。项目正处于 v1.0 发布后的"加固期"：无版本输出、大量规范一致性与安全修复在途。值得关注的隐忧是 **92% 的 PR 处于待合并状态**，review 带宽可能是当前瓶颈。

---

## 2. 版本发布

今日无新版本发布。多个在途 PR 标记为破坏性变更（如 [#4347](https://redirect.github.com/a2ui-project/a2ui/pull/4347)、[#4349](https://redirect.github.com/a2ui-project/a2ui/pull/4349)、[#4452](https://redirect.github.com/a2ui-project/a2ui/pull/4452)、[#3930](https://redirect.github.com/a2ui-project/a2ui/pull/3930)），预示下一版本将包含 v1.0 严格校验相关的不兼容调整，宿主方需预留迁移评估时间。

---

## 3. 项目进展

**今日确认落地（Issue 关闭 4 条）：**

- [#4465](https://redirect.github.com/a2ui-project/a2ui/issues/4465) 关闭：a2ui_flutter 的 `DateTimeInput` 将任意数字（如 `42`）误读为 1970-01-01 的小时数，渲染为 1970 年日期
- [#4476](https://redirect.github.com/a2ui-project/a2ui/issues/4476) 关闭：Swift `PayloadValidator` 跳过外部 schema 继承的 accessibility 约束
- [#4613](https://redirect.github.com/a2ui-project/a2ui/issues/4613) 关闭：web_core 中 `ChoicePicker` 在 `Row` 内占满整行宽度、挤压兄弟组件
- [#4634](https://redirect.github.com/a2ui-project/a2ui/issues/4634) 关闭：Agent SDK 代码库 blueprint 将两个特性 blueprint 固定在落后一个提交的版本

PR 方面，[#4071](https://redirect.github.com/a2ui-project/a2ui/pull/4071)（docs 资产服务与图片缓存）今日关闭，另有 3 个已合并/关闭的 PR 未在本次数据范围内展示详情。

**在途推进（今日活跃的重点待合并 PR）：**

- **web_core v1.0 严格化系列**（作者 retz8，6 个 PR 今日均有更新）：[#4452](https://redirect.github.com/a2ui-project/a2ui/pull/4452) 拒绝版本不匹配的消息、[#4347](https://redirect.github.com/a2ui-project/a2ui/pull/4347) 仅接受 v1.0 的 `@path`/`@call` 绑定键、[#4349](https://redirect.github.com/a2ui-project/a2ui/pull/4349) 对 JSON 加载的 catalog 按 v1.0 common types 校验、[#3930](https://redirect.github.com/a2ui-project/a2ui/pull/3930) 流式 `updateDataModel` 在 value 到达前挂起、[#4241](https://redirect.github.com/a2ui-project/a2ui/pull/4241) 未解析的函数参数留给函数本身处理、[#4019](https://redirect.github.com/a2ui-project/a2ui/pull/4019) 结构化 resolver 错误报告
- **ReDoS 防护**：[#4360](https://redirect.github.com/a2ui-project/a2ui/pull/4360) 在 Dart `a2ui_core` regex guard 中拒绝歧义可空组的重复，直接对应 Issue [#4236](https://redirect.github.com/a2ui-project/a2ui/issues/4236)
- **评估基建四部曲**（gspencergoog，12-07 提交）：[#4645](https://redirect.github.com/a2ui-project/a2ui/pull/4645) 三阶段 scorer + 失败分类、[#4646](https://redirect.github.com/a2ui-project/a2ui/pull/4646) `expect_no_ui` solver 与 dev-split 锁定、[#4647](https://redirect.github.com/a2ui-project/a2ui/pull/4647) v1.0 协议与 CUJ 数据集 + 反记忆变异生成器、[#4648](https://redirect.github.com/a2ui-project/a2ui/pull/4648) 分层 CI + judge 校准 CLI
- [#4665](https://redirect.github.com/a2ui-project/a2ui/pull/4665)（今日新开）：CLI 安装脚本报告更新与 PATH 遮蔽检测，补齐更新/卸载文档

**整体判断**：今日净关闭 4 个 Issue、4 个 PR，节奏平稳；真正的动能在 46 个待合并 PR 上，覆盖校验严格化、ReDoS 防护、评估基建三大方向，一旦 review 通道疏通将形成一波集中落地。

---

## 4. 社区热点

按评论数排序的活跃讨论：

| 讨论项 | 评论数 | 核心议题 |
|---|---|---|
| [Issue #2932](https://redirect.github.com/a2ui-project/a2ui/issues/2932) | 9 | surface 的 post-action 状态（一次性/短暂状态）仅存在于渲染器本地数据模型，宿主从存储消息重建 UI 时丢失，寻求规范层推荐模式 |
| [Issue #4415](https://redirect.github.com/a2ui-project/a2ui/issues/4415) | 5 | v0.9.1 basic catalog 沿用 v0.9 的 catalogId 但自 #3956 后已实质漂移，版本标识策略存在结构性缺陷 |
| [Issue #4236](https://redirect.github.com/a2ui-project/a2ui/issues/4236) | 4 | `analyzeRegex` 接受灾难性回溯模式导致渲染器挂起，社区围绕防护规则展开讨论 |
| [Issue #2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420) | 4 | DataModel 接受无界列表索引，序列化时放大客户端数据模型（性能/内存风险） |

**另一个显著热点**：用户 mogera551 在 12-05 至 12-07 间系统性提交了 **7 个相关 feature request**（[#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619)–[#4626](https://redirect.github.com/a2ui-project/a2ui/issues/4626)、[#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620)），完整梳理了 Express 格式在流式场景下的边缘情况——截断检测、语句顺序、已显示 surface 的更新方式、RendererState 重建等。这是一位深度用户对 Express 语义的一次全景式审查。

**诉求分析**：#2932、#4620、#4627 共同指向"**宿主端状态重建/重放**"这一反复出现的主题——多渲染器重连、晚加入、历史回放场景下规范缺乏明确答案，值得提升为规范层的正式讨论项。

---

## 5. Bug 与稳定性

按严重程度排列（标注修复状态）：

1. **[#4666](https://redirect.github.com/a2ui-project/a2ui/issues/4666)**（今日新开，待 triage）：v1.0 Basic Catalog 生成的 `FunctionApi` 参数 schema 拒绝 `length()` 接受 List、`numeric()` 接受 String，直接破坏 multi-select ChoicePicker 与 numeric TextField `@checks`——功能级回归，影响 a2ui_core 0.10.0 / a2ui_flutter 0.6.0 / Python SDK 0.5.0 及 main 分支，**尚无 fix PR**
2. **[#4236](https://redirect.github.com/a2ui-project/a2ui/issues/4236)**（P2）：ReDoS——`(a?){1000}a{1000}` 使 256 字符输入即可挂起渲染器；Dart 侧已有 fix PR [#4360](https://redirect.github.com/a2ui-project/a2ui/pull/4360) 待 review，**TypeScript 侧对应修复未见**
3. **[#4415](https://redirect.github.com/a2ui-project/a2ui/issues/4415)**（P2）：catalog 版本漂移，43 个示例受影响，assigned-for-triage
4. **[#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420)**（P2）：DataModel 无界索引导致序列化数据放大（内存耗尽向量），needs-triage 挂置 3 个月
5. **[#4606](https://redirect.github.com/a2ui-project/a2ui/issues/4606)**：`length` 检查按 UTF-16 code unit 计数，emoji/CJK 扩展字符计为 2，与 JSON Schema 的 code point 语义不一致
6. **[#4638](https://redirect.github.com/a2ui-project/a2ui/issues/4638)**：SwiftUI Row 忽略子组件 weight 数值（Web Core 按 flex 正确分配 3:7），跨渲染器布局一致性问题
7. **[#4628](https://redirect.github.com/a2ui-project/a2ui/issues/4628)**：Python `DataModel.set` 失败时留下部分变异，违反原子性
8. **[#4607](https://redirect.github.com/a2ui-project/a2ui/issues/4607)**：email 检查拒绝合法地址（如 `o'brien@example.com`）
9. **[#4609](https://redirect.github.com/a2ui-project/a2ui/issues/4609)**：UAX #31 id 规则未写入 common_types.json 与 eval prompt，约 **19% 的 LLM 输出**因 kebab-case id 失败——稳定性外围但 DX 影响大

**今日已修复**：[#4465](https://redirect.github.com/a2ui-project/a2ui/issues/4465)、[#4476](https://redirect.github.com/a2ui-project/a2ui/issues/4476)、[#4613](https://redirect.github.com/a2ui-project/a2ui/issues/4613)、[#4634](https://redirect.github.com/a2ui-project/a2ui/issues/4634)。

---

## 6. 功能请求与路线图信号

结合 Issue 需求与在途 PR，可识别出以下路线图方向：

- **渲染器状态重放**：[#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620)（返回重建 RendererState 所需消息）与 [#2932](https://redirect.github.com/a2ui-project/a2ui/issues/2932)（post-action 状态存活）同向，服务重连/晚加入场景，尚无对应 PR——**规范层讨论的强信号**
- **Express/Direct JSON 语义文档化**：mogera551 系列中的 [#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619)（截断检测）、[#4621](https://redirect.github.com/a2ui-project/a2ui/issues/4621)（更新已显示 surface）、[#4622](https://redirect.github.com/a2ui-project/a2ui/issues/4622)（prompt 引导向非流式 shape）、[#4626](https://redirect.github.com/a2ui-project/a2ui/issues/4626)（错误定位）暗示 Express 规范的下一次细化方向
- **评估体系进入常规化**：gspencergoog 的 [#4645](https://redirect.github.com/a2ui-project/a2ui/pull/4645)–[#4648](https://redirect.github.com/a2ui-project/a2ui/pull/4648)（judge 校准、分层 CI、协议/CUJ 数据集）落地后，eval 将成为版本发布的常规质量门禁，[#4609](https://redirect.github.com/a2ui-project/a2ui/issues/4609) 报告的 19% LLM 输出失败率有望被系统追踪
- **API 简洁化重构**：[#3104](https://redirect.github.com/a2ui-project/a2ui/issues/3104) 提出用 `ProtocolCapabilities` 接口替换散落在 10+ 文件的裸 semver 比较，无 PR 跟进，属中期技术债
- **适配器优先级信号**：[#4009](https://redirect.github.com/a2ui-project/a2ui/issues/4009)（P1，Angular 跨版本 selector）是当前唯一 P1 feature 但响应稀少，若纳入下版本需维护者表态
- **生态扩展**：[#4510](https://redirect.github.com/a2ui-project/a2ui/pull/4510)（.NET SDK）、[#4664](https://redirect.github.com/a2ui-project/a2ui/pull/4664)（今日新开，ESP32/LVGL 渲染器）、[#4243](https://redirect.github.com/a2ui-project/a2ui/pull/4243)（Cloudflare Vinext 渲染器）、[#3126](https://redirect.github.com/a2ui-project/a2ui/pull/3126)（Quincena 与 genui_gen）——community 目录持续吸纳新平台

---

## 7. 用户反馈摘要

**用户痛点（来自 Issue 描述与讨论）：**

- **国际化正确性**：`@a2ui/web_core` 的检查函数按 ASCII 世界设计——[#4606](https://redirect.github.com/a2ui-project/a2ui/issues/4606) 中 emoji 与 CJK 扩展字符长度被计为 2，[#4607](https://redirect.github.com/a2ui-project/a2ui/issues/4607) 中含撇号的 email 被拒。表单校验在非英语场景下的可信度受损
- **LLM 输出成功率**：[#4609](https://redirect.github.com/a2ui-project/a2ui/issues/4609) 实测约 19% 的模型输出因 kebab-case id 被拒且 prompt 未教授规则——对以"agent 生成 UI"为核心价值主张的项目，这是直接影响采用率的痛点
- **版本兼容矩阵复杂**：v0.9/v0.9.1/v1.0 间的 catalogId 复用（[#4415](https://redirect.github.com/a2ui-project/a2ui/issues/4415)）、binding 键变更（[#4347](https://redirect.github.com/a2ui-project/a2ui/pull/4347)）、消息版本校验（[#4452](https://redirect.github.com/a2ui-project/a2ui/pull/4452)）叠加，宿主升级路径不清晰
- **流式边缘情况**：截断的 Express 块被静默接受、chunk 边界处 `updateDataModel` 被误当删除执行（[#3930](https://redirect.github.com/a2ui-project/a2ui/pull/3930)、[#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619)）

**正面信号：**

- **深度 dogfooding**：[#4613](https://redirect.github.com/a2ui-project/a2ui/issues/4613) 由内部 agent（"Jessica's agent"）在公司 agent 聊天 UI 中实际渲染 agent 表单时发现——项目自身团队在真实场景中吃自己的狗粮
- **外部工具链关注**：[#4476](https://redirect.github.com/a2ui-project/a2ui/issues/4476) 由 Tessl Code Review 研究者主动扫描并报告，显示项目进入安全研究视野
- **跨平台引力验证**：社区自发将 A2UI 带向 .NET（[#4510](https://redirect.github.com/a2ui-project/a2ui/pull/4510)）、微控制器/ESP32（[#4664](https://redirect.github.com/a2ui-project/a2ui/pull/4664)）、Cloudflare edge（[#4243](https://redirect.github.com/a2ui-project/a2ui/pull/4243)）——协议的渲染器中立设计正在兑现价值

---

## 8. 待处理积压

提醒维护者关注以下长期未决事项：

- **[#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420)**（P2，2026-08-27 创建，**挂置超 3 个月**，needs-triage，4 条评论）：涉及数据模型内存安全的最老高优先级 bug，且与今日新报的 [#4628](https://redirect.github.com/a2ui-project/a2ui/issues/4628)（Python DataModel 原子性）同属 DataModel 路径写入语义，建议合并排查
- **[#4009](https://redirect.github.com/a2ui-project/a2ui/issues/4009)**（P1，11-05 创建，仅 1 条评论）：唯一 P1 级 feature request，Angular 适配器跨版本 selector，与项目"api-simplicity"目标直接相关，响应明显不足
- **[#4236](https://redirect.github.com/a2ui-project/a2ui/issues/4236) + [#4360](https://redirect.github.com/a2ui-project/a2ui/pull/4360)**：ReDoS 修复 PR 自 11-22 提交至今待 review 超 2 周，且 TypeScript 侧尚无对应修复，建议优先排期
- **[#2932](https://redirect.github.com/a2ui-project/a2ui/issues/2932)**（10-01 创建，9 条评论，waiting-for-author-response）：post-action 状态存活性讨论已 2 个月，若作者不再回复，需要维护者对"一次性/短暂 surface 状态是否入规范"给出裁决，因为 [#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620) 等后续需求都在等这个答案
- **[#3104](https://redirect.github.com/a2ui-project/a2ui/issues/3104)**（10-09 创建）：ProtocolCapabilities 重构提案无 PR 跟进近 2 个月
- **Review 积压面**：50 条活跃 PR 中 46 条待合并（92%），其中 retz8 的 web_core v1.0 严格化系列自 11 月初陆续提交、contextablemark 的 docs 系列（[#4201](https://redirect.github.com/a2ui-project/a2ui/pull/4201)–[#4204](https://redirect.github.com/a2ui-project/a2ui/pull/4204)）自 11-12 起等待——review 吞吐量是当前项目健康度的首要约束

---

*数据来源：GitHub 公开数据（过去 24 小时窗口）。PR 评论数在源数据中未提供，热点排序基于 Issue 评论数。*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目动态日报 — 2026-12-08

> 数据来源：[thesysdev/openui](https://github.com/thesysdev/openui) 过去 24 小时 GitHub 活动

---

## 1. 今日速览

今日是 OpenUI 近期活跃度最高的一天之一：**6 个 npm 包协同发布 1.3.0 版本**，标志着 Web 端四框架（React/Vue/Svelte/Angular）全面迁移至 lang-core 统一渲染运行时的架构升级正式落地。PR 侧吞吐量强劲——29 条更新中 14 条已合并/关闭，包括三大框架示例的 1.3 迁移与全新 Platforms 文档板块；维护者对合并后示例中暴露的回归（首 chunk 丢失）已在次日给出修复 PR（[#1871](https://redirect.github.com/thesysdev/openui/pull/1871)），响应速度值得肯定。Issue 侧以核心运行时 Bug 报告（工具结果提取、查询去重）和高价值功能提案（toJSX 导出、动态路由）为主，其中 [#1866](https://redirect.github.com/thesysdev/openui/issues/1866) 以 3 条评论成为今日讨论焦点。长期悬置的 Kotlin 原生集成请求 [#395](https://redirect.github.com/thesysdev/openui/issues/395) 在原生 SDK 与 Compose 示例落地后正式关闭，是社区诉求闭环的典型案例。整体项目健康度：**优**。

---

## 2. 版本发布（6 个）

今日发布为 **1.3.0 跨包协同升级**，核心主题是"渲染运行时统一"：

| 包名 | 版本 | 变更类型 | 关键内容 |
|---|---|---|---|
| [@​openuidev/lang-core](https://redirect.github.com/thesysdev/openui/pull/1800) | 1.3.0 | Minor | 新增入口 `@openuidev/lang-core/runtime`（渲染器运行时） |
| [@​openuidev/react-lang](https://github.com/thesysdev/openui/releases) | 1.3.0 | Patch | 依赖对齐（跟随 lang-core 1.3） |
| [@​openuidev/vue-lang](https://redirect.github.com/thesysdev/openui/pull/1802) | 1.3.0 | Minor | 运行于 lang-core 的渲染器运行时 |
| [@​openuidev/svelte-lang](https://redirect.github.com/thesysdev/openui/pull/1801) | 1.3.0 | Minor | 与 lang-core 1.3 版本对齐，迁移至统一运行时 |
| [@​openuidev/angular-lang](https://redirect.github.com/thesysdev/openui/pull/1803) | 1.3.0 | Minor | 运行于 lang-core 的渲染器运行时 |
| [@​openuidev/server](https://redirect.github.com/thesysdev/openui/pull/1858) | 0.7.0 | Minor | 重新导出 `generateSystemPrompt` 及 `SystemPromptSpec` 相关类型 |

**架构意义**：此前各框架适配层各自实现渲染逻辑，1.3.0 后统一收敛到 `lang-core/runtime`，框架包成为薄适配层。这为后续功能（如 [#1870](https://redirect.github.com/thesysdev/openui/pull/1870) 的 DevTools 全框架自动挂载，依赖统一的 `openui:stream` 事件）打下基础。

**迁移注意事项**：
- 全部为 Minor/Patch 变更，**无破坏性变更声明**；
- 由于跨包运行时耦合加深，建议 `@openuidev/*` 相关包**整体同步升级至 1.3.0**，避免框架包与旧版 lang-core 混用；
- `@openuidev/server` 0.7.0 用户可直接从包内导入 `generateSystemPrompt`，无需再绕路内部模块。

---

## 3. 项目进展

今日合并/关闭的 14 条 PR 中，重点推进了三条主线：

**① 1.3.0 生态全面落地**
- [#1852](https://redirect.github.com/thesysdev/openui/pull/1852)、[#1853](https://redirect.github.com/thesysdev/openui/pull/1853)、[#1854](https://redirect.github.com/thesysdev/openui/pull/1854)：Svelte/Vue/Angular 三框架示例同步迁移至各自 1.3 版本，后端统一为"OpenAI SDK + OpenUI Cloud + TanStack AI chat"架构，与 React 示例对齐——示例矩阵的标准化大幅降低了跨框架评估成本；
- [#1859](https://redirect.github.com/thesysdev/openui/pull/1859)：Swift/Kotlin 1.3.0 Changelog 补充发布日期（Swift 已打 tag，Kotlin 工件已上 Maven Central）。

**② 原生平台故事闭环**
- [#1814](https://redirect.github.com/thesysdev/openui/pull/1814)：新增文档 **Platforms 板块**（Web / Native / Channels），覆盖 SwiftUI 与 Jetpack Compose 指南，为 1.3.0 Web 包（#1800–#1803）与原生 SDK（#1798、#1799）提供文档收口；
- 随之关闭的 [#395](https://redirect.github.com/thesysdev/openui/issues/395)（3 月提出的 Kotlin 原生集成）正式宣告原生支持达成。

**③ 运营与社区内容**
- [#1833](https://redirect.github.com/thesysdev/openui/pull/1833)：Burn the Chat buildathon 活动横幅（已关闭处理）。

**整体评估**：今日进度相当于把 1.3.0"统一运行时 + 原生双端 + 文档"三层故事线一次性收尾，从架构到示例到文档形成完整交付闭环，项目向前推进幅度显著。

---

## 4. 社区热点

| 话题 | 类型 | 热度 | 链接 |
|---|---|---|---|
| `extractToolResult` 对 image/audio/resource 工具结果返回 null | Issue | 3 评论（今日最多） | [#1866](https://redirect.github.com/thesysdev/openui/issues/1866) |
| Query 共享响应在发起语句消失后被丢弃 | Issue | 2 评论 | [#1821](https://redirect.github.com/thesysdev/openui/issues/1821) |
| toJSX：将 OpenUI Lang 导出为可持有的 React 代码 | Issue | 1 评论 | [#1817](https://redirect.github.com/thesysdev/openui/issues/1817) |
| 社区插件 OpenUI Live Replies 收录请求 + 配套 PR | Issue + PR | 同日联动 | [#1872](https://redirect.github.com/thesysdev/openui/issues/1872) / [#1873](https://redirect.github.com/thesysdev/openui/pull/1873) |

**诉求分析**：
- **[#1866](https://redirect.github.com/thesysdev/openui/issues/1866)** 由 Koobi33 报告：MCP 客户端作为 `toolProvider` 时，两类 spec 合法的结果形态（纯 image/audio/resource 块、多 text 块）被错误处理——前者返回 null，后者无分隔符拼接。这反映 **MCP 集成已是真实生产使用路径**，社区在用脚投票。
- **[#1817](https://redirect.github.com/thesysdev/openui/issues/1817)**（mvanhorn，OpenUI 知名生态贡献者）：用户满意模型产出的界面后，唯一留存方式是运行时重新渲染的 Lang 文本，"只能手抄重打"——**"AI 生成物代码化"是 GenUI 用户的高频痛点**。
- **[#1872](https://redirect.github.com/thesysdev/openui/issues/1872)/[#1873](https://redirect.github.com/thesysdev/openui/pull/1873)**：第三方开发者为 bb（agentic IDE）构建了 OpenUI Lang 应答插件，主动请求收录进官方 Demos——**生态自生长信号**，Issue 与 PR 同日提交，贡献者闭环意识强。

---

## 5. Bug 与稳定性

按严重程度排序：

| 级别 | 问题 | 链接 | Fix PR 状态 |
|---|---|---|---|
| 🔴 高 | **工具结果提取失败**：`extractToolResult`（`lang-core/src/runtime/renderer/tools.ts`）对无 text 块的 MCP 结果返回 null，多 text 块无分隔符拼接，导致渲染管线丢数据 | [#1866](https://redirect.github.com/thesysdev/openui/issues/1866) | ❌ 暂无 |
| 🔴 高 | **查询管理器丢共享响应**：相同工具调用的去重查询在发起语句消失后整体丢弃，Node 24/macOS 可复现，query-manager 边界问题 | [#1821](https://redirect.github.com/thesysdev/openui/issues/1821) | ❌ 暂无 |
| 🟡 中 | **必填 RadioGroup/Slider 拒绝已显示的 defaultValue**：控件可视值与校验值不一致，首次点击被校验吞掉 | [#1869](https://redirect.github.com/thesysdev/openui/issues/1869) | ❌ 暂无 |
| 🟡 中 | **三框架示例 `/api/chat` 丢弃首个流式 chunk**：无工具调用的回答渲染为空（#1852–#1854 合入后暴露的回归） | [#1871](https://redirect.github.com/thesysdev/openui/pull/1871) | ✅ 修复 PR 已提交（当日） |
| 🟡 中 | **CLI `openui create` 重试期间静默退出**：backoff 定时器被 `unref()`，进程以退出码 0 结束且无报错、无项目 | [#1868](https://redirect.github.com/thesysdev/openui/pull/1868) | ✅ 修复 PR 已提交 |
| 🟢 低 | **Flashcard 翻转后正面文字镜像**：`backface-visibility: hidden` 在 Chrome/Edge 3D 布局下不可靠 | 见下方 3 个 PR | ⚠️ 三个并行修复待裁决：[#1781](https://redirect.github.com/thesysdev/openui/pull/1781)、[#1860](https://redirect.github.com/thesysdev/openui/pull/1860)、[#1861](https://redirect.github.com/thesysdev/openui/pull/1861) |
| 🟢 低 | **解析器受限 action slot 绕过**：经三元表达式触达的 step 未受 union 限制（安全正确性问题） | [#1862](https://redirect.github.com/thesysdev/openui/pull/1862) | ✅ 修复 PR 已提交 |

**稳定性判断**：两个高优先级问题（#1866、#1821）均位于 lang-core 核心运行时且尚无修复 PR，建议维护者优先排期；回归类问题（示例首 chunk、CLI）当日即有修复响应，闭环速度快。

---

## 6. 功能请求与路线图信号

| 请求 | 链接 | 纳入下一版本可能性 | 依据 |
|---|---|---|---|
| DevTools 在 Vue/Svelte/Angular 自动挂载 | [#1870](https://redirect.github.com/thesysdev/openui/pull/1870) | **高（短期）** | 直接消费 1.3.0 刚落地的 `openui:stream` 统一事件，是运行时统一的第一个直接红利，维护者 AbhinRustagi 已提交 |
| Cloud 模板模型菜单改为动态加载 Gateway 目录 | [#1874](https://redirect.github.com/thesysdev/openui/pull/1874) | **高（短期）** | 替换 16 个硬编码模型，与 Gateway 模型页同源过滤，纯工程性改进 |
| Python 版 Server（openui-server） | [#1742](https://redirect.github.com/thesysdev/openui/pull/1742) | **中高** | 维护者主导、等待 #1736 后合入，是 Python 生态扩张的关键一跳 |
| toJSX：Lang → React JSX 导出 | [#1817](https://redirect.github.com/thesysdev/openui/issues/1817) | **中（中期）** | 痛点真实且社区呼声高，但暂无对应 PR，需等待官方认领 |
| 会话单调动态 prompt 路由（KV-cache 保留 + $defs 闭包） | [#1867](https://redirect.github.com/thesysdev/openui/issues/1867) | **低（长期探索）** | 设计深度高，是对 #633/#658 静态组件子集的进阶提案，引用了 @​Shinyaigeek 的工作，属架构级讨论 |
| 多行双引号字符串 JSON 转义测试夹具 | [#1532](https://redirect.github.com/thesysdev/openui/issues/1532) | **中** | 关联 #1445 的回归防护，实施成本低 |

**路线图解读**：项目轨迹清晰呈现"**统一运行时（已完成）→ 全框架 DevTools 均等化（进行中）→ 原生双端（已完成）→ 多语言服务端（进行中）**"四步走，1.4/2.0 的看点可能在代码导出（toJSX）与 prompt 层动态化。

---

## 7. 用户反馈摘要

- **MCP 生产化使用已成型**（[#1866](https://redirect.github.com/thesysdev/openui/issues/1866)）：用户以 MCP client 作为 `toolProvider` 搭配 Renderer 使用，并精确给出 spec 合法却出错的结果形态——反馈质量高，说明使用者具备深度调试能力，工具链已进入严肃生产场景；
- **"生成的界面无法据为己有"**（[#1817](https://redirect.github.com/thesysdev/openui/issues/1817)）：dashboard/form/onboarding 卡片等满意产出只能以 Lang 文本形态留存，"people end up retyping it"——满意度高但所有权缺失是留存痛点的真实表达；
- **跨平台团队的真实等待**（[#395](https://redirect.github.com/thesysdev/openui/issues/395)）：Android/Kotlin 团队 9 个月前即表达原生组件库与流式解析需求，今日随 Compose 示例落地关闭——长周期诉求被兑现，对社区信任度是正向积累；
- **社区自发修 Bug 意愿强但协调不足**：Flashcard 镜像文字问题吸引两位外部贡献者（devnazarchuk、rohan-kakde）在 6 天内提交三个方向相似的 PR（[#1781](https://redirect.github.com/thesysdev/openui/pull/1781)、[#1860](https://redirect.github.com/thesysdev/openui/pull/1860)、[#1861](https://redirect.github.com/thesysdev/openui/pull/1861)），其中 #1860 自标 duplicate——热情可嘉，但维护者需尽快裁决归并，避免贡献者热情空转；
- **生态插件向官方靠拢**（[#1872](https://redirect.github.com/thesysdev/openui/issues/1872)）：bb IDE 插件让任意 agent 以 OpenUI Lang 应答，并自带图表/路线图等自定义组件——证明 Lang 语法 + 组件库扩展模型对外部开发者足够友好。

---

## 8. 待处理积压

**需维护者重点关注：**

1. 🔴 **[#1866](https://redirect.github.com/thesysdev/openui/issues/1866) / [#1821](https://redirect.github.com/thesysdev/openui/issues/1821)**：两个 lang-core 核心运行时 Bug，均无修复 PR，且 #1821 可稳定复现于 1.2.1 + Node 24——1.3.0 发布后应确认是否复现并优先处理；
2. 🟠 **[#1742](https://redirect.github.com/thesysdev/openui/pull/1742)**（11-27 开启，挂起 11 天）：Python 版 server 大型 PR，依赖 #1736 合入顺序，建议明确里程碑避免社区误判停滞；
3. 🟠 **Flashcard 三重 PR 裁决**：[#1781](https://redirect.github.com/thesysdev/openui/pull/1781)（12-01，外部贡献者 devnazarchuk，等待 7 天）、[#1860](https://redirect.github.com/thesysdev/openui/pull/1860)、[#1861](https://redirect.github.com/thesysdev/openui/pull/1861)——三个 PR 解决同一问题，需尽快选型合并并关闭其余，防止社区贡献流失；
4. 🟡 **[#1532](https://redirect.github.com/thesysdev/openui/issues/1532)**（11-03 开启，35 天）：多行字符串转义测试夹具，关联 #1445 潜在回归，虽为测试类请求但成本低、防护价值高；
5. 🟡 **[#1817](https://redirect.github.com/thesysdev/openui/issues/1817)**（12-05 开启）：toJSX 需求热度上升中，建议即使短期不实现也应给出官方立场（规划/婉拒），管理社区预期。

---

*本日报基于 2026-12-08 前后 24 小时 GitHub 公开数据自动汇总生成；评论数为当日快照，活跃度结论受采样窗口影响，趋势判断请结合多日数据。*

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render 项目动态日报

**仓库**：[vercel-labs/json-render](https://github.com/vercel-labs/json-render) | **日期**：2026-12-08

---

## 1. 今日速览

- 今日项目交付动能极强：**13 条 PR 更新（11 条合并/关闭、2 条待处理），1 条 Issue 关闭**，无新开 Issue、无新版本发布。
- 两大里程碑同日落地：**SSR/服务端渲染系列 PR（#537–#544）全部关闭**，驱动核心功能请求 [#369](https://redirect.github.com/vercel-labs/json-render/issues/369) 闭环；**全新 `@json-render/tui` 终端渲染包**（#533、#526、#527、#528）完成从 schema 到文档的完整交付。
- 贡献高度集中：今日 11 条关闭 PR 均出自核心贡献者 lahfir，另有 vercel[bot] 提交的安全修复待审。
- 外部社区输入今日偏弱（0 新 Issue、0 社区新 PR）。健康度评估：**开发速度优秀、需求响应闭环快，但贡献者集中度是潜在风险点**。

---

## 2. 版本发布

今日无新版本发布。鉴于 SSR 全框架覆盖与 TUI 新包均已合入主线，**一次包含上述能力的重要版本发布预计临近**，建议关注后续 tag。

---

## 3. 项目进展

### 主线一：服务端渲染（SSR）全链路落地（7 条 PR 按依赖顺序交付）

| PR | 内容 |
|---|---|
| [#537](https://redirect.github.com/vercel-labs/json-render/pull/537) | **core 基座**：新增 `evaluateStaticSpec` 与 `StaticEvalError`，一次纯函数遍历解析 visibility、动态 props、repeat、slots 与 catalog 校验 |
| [#538](https://redirect.github.com/vercel-labs/json-render/pull/538) | **react**：新增 `@json-render/react/server`（`renderSpec`、`ServerRenderer`、`materializeSpec`），支持 RSC，避免将客户端运行时与完整组件注册表打包进浏览器 |
| [#539](https://redirect.github.com/vercel-labs/json-render/pull/539) / [#540](https://redirect.github.com/vercel-labs/json-render/pull/540) / [#541](https://redirect.github.com/vercel-labs/json-render/pull/541) | **vue / svelte / solid**：各自新增 `/server` 入口，摆脱 providers、响应式开销与 DOM-only transforms |
| [#542](https://redirect.github.com/vercel-labs/json-render/pull/542) | **next + tanstack-start**：新增 `renderPage` 服务端 helper，页面与布局 spec 可完全在服务端渲染 |
| [#544](https://redirect.github.com/vercel-labs/json-render/pull/544) | **文档收尾**：补全 `evaluateStaticSpec`、`/server` 入口、`renderPage` 的 API 文档（覆盖 7 个 web 包及 `docs-baseline.json`） |

### 主线二：`@json-render/tui` 终端渲染包完整落地

- [#533](https://redirect.github.com/vercel-labs/json-render/pull/533)：tui spec schema（`state`/`on`/`visible`/`repeat`/`watch`）、16 组件 catalog、`./server` 子路径、显式会话有限状态机（JSONL 协议）
- [#526](https://redirect.github.com/vercel-labs/json-render/pull/526)：immediate-mode 布局引擎、可聚焦 `Button` 原语、16 个 widget 渲染器、统一 modal 隔离与焦点恢复、`runTui`/`createTestTui` 运行时
- [#527](https://redirect.github.com/vercel-labs/json-render/pull/527)：`examples/tui-agent` CLI 示例，含审批、diff 选择器、服务检查器、`--stream`/`--inline`、结构化 JSON 退出输出与跨进程 MCP 控制
- [#528](https://redirect.github.com/vercel-labs/json-render/pull/528)：tui 文档三件套（包 README、`skills/tui/SKILL.md`、`/docs/api/tui`）及站点导航更新

**进展量化**：单日完成 7 条 SSR PR + 4 条 TUI PR，项目能力从"客户端渲染 + web 框架适配"扩展为"**全框架服务端渲染 + 终端渲染新形态**"，属里程碑级别的一天。

---

## 4. 社区热点

今日讨论量整体有限，焦点集中于：

- **[#369 FR: Allow SSR for @​json-render/react](https://redirect.github.com/vercel-labs/json-render/issues/369)（今日关闭，1 评论）**：由 ItalyPaleAle 于 2026-09-30 提出，诉求为 `@json-render/react` 仅优化客户端使用，希望支持 React/Next.js 完整 SSR。今日随 #537–#544 系列落地而关闭——**从提出到闭环历时约 10 周**，是"需求 → 分层 PR 实现 → 文档收尾 → 关闭 Issue"的完整闭环样本。
- **[#545 fix(tui)](https://redirect.github.com/vercel-labs/json-render/pull/545)（今日新开）**：vercel[bot] 自动提交的安全修复，为今日唯一新开 PR，建议维护者优先处理。

**诉求分析**：社区对 SSR/RSC 兼容的诉求明确且已被满足；TUI + MCP 组合则释放出面向 AI agent 终端工具链的战略方向信号。

---

## 5. Bug 与稳定性

今日无用户报告新 Bug（新开 Issue 为 0）。待处理问题按严重程度：

| 严重度 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| **高** | TUI action 模板可在既有 node-count / action-step 防线生效前反复倍增 state 字符串，**小型 spec 即可耗尽进程内存（DoS 风险）** | [#545](https://redirect.github.com/vercel-labs/json-render/pull/545) OPEN（vercel[bot]，今日提交） | 有（#545 本身，待合并）：拼接前校验模板输出（含数组强制转换）、`structuredClone` 前解析参数 |
| 中 | `SchemaBuilder.ref()` 将 `"catalog.components"` 等路径拓宽为 `string`，`ReactSpec` 泛型推断丢失具体 catalog 类型（TypeScript DX 正确性问题，refs [#275](https://redirect.github.com/vercel-labs/json-render/issues/275)） | [#490](https://redirect.github.com/vercel-labs/json-render/pull/490) OPEN（已 20 天） | 有（#490 本身，待 review） |

> 注：#545 针对的是今日刚落地的 TUI 新代码，若未随版本发布则实际暴露面可控，但**应在下一次发布前合入**。

---

## 6. 功能请求与路线图信号

- **SSR（#369）已实现并关闭**：服务端渲染成为全框架一等公民；`evaluateStaticSpec` 转为公共 API，暗示后续可能延伸至静态分析/预编译、缓存、边缘渲染等场景。
- #541 提及 "Related to #369 and **#375**"：solid server 入口的落地意味着 #375 所代表的 SSR 相关诉求已至少部分解决。
- **TUI + agent skill（`SKILL.md`）+ MCP 驱动示例**：明确指向"JSON spec 驱动 AI agent 终端 UI"方向，与 Vercel Labs 的 tui 目标对齐；后续可预期更多 agent 集成与 skill 生态投入。
- **版本信号**：新增 `/server` 子路径导出属增量变更（大概率非破坏性）+ 全新 tui 包 + 内存防护修复，共同指向一次临近的 feature/minor 版本。
- #490 refs #275：catalog 类型推断改进是仍未完结的线索，有条件随下一版本纳入。

---

## 7. 用户反馈摘要

今日评论数据极少（仅 #369 的 1 条评论），可提炼的真实痛点主要来自原始需求与 PR 问题陈述：

- **SSR/RSC 兼容与包体积**：此前在 RSC 场景下"不引入客户端运行时和完整组件注册表就无法渲染 spec"（#538 问题陈述）——这是 Next.js 全栈用户的真实痛点，**现已解决**。
- **典型使用场景**：React/Next.js 应用中服务端渲染 JSON spec 页面（#369）；终端/CLI agent 工具中的实时流式 UI、审批流、diff 浏览（#527）。
- **TypeScript DX**：catalog 字面量类型在推断中被拓宽（#490/#275），影响重度 TS 用户的类型安全体验，尚未修复。
- **满意面**：SSR 需求从提出到全框架落地仅约 10 周，需求响应能力获验证；今日无负面反馈或回归报告。

---

## 8. 待处理积压

- **[#545](https://redirect.github.com/vercel-labs/json-render/pull/545)（今日新开，OPEN）**：内存耗尽类安全修复，建议优先 review 合并，避免下一版"带病发布"。
- **[#490](https://redirect.github.com/vercel-labs/json-render/pull/490)（2026-11-18 开启，已 20 天，昨日有更新）**：外部贡献者 haranishi 的类型推断修复（refs [#275](https://redirect.github.com/vercel-labs/json-render/issues/275)）；建议尽快给出 review 结论，避免社区贡献流失。
- **[#275](https://redirect.github.com/vercel-labs/json-render/issues/275)**：今日无更新数据，建议确认其与 #490 的联动处置（随合并关闭或保持跟踪）。

---

**健康度小结**：单日 11 条 PR 关闭 + 1 条核心 FR 闭环，交付效率与路线图执行力均为优秀水平；主要风险在于贡献集中度过高（今日功能性合并全部来自单一核心贡献者）与外部社区参与度偏低，建议通过加快 #490 等外部 PR 的响应节奏改善社区贡献循环。

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目动态日报
**日期：2026-12-08** · 数据来源：[CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 1. 今日速览

CopilotKit 今日保持高活跃度：24 小时内更新 **23 条 Issue**（新开/活跃 6，关闭 17）与 **48 条 PR**（待合并 37，合并/关闭 11），并发布 1 个新版本 **angular/v0.7.0**。Issue 关闭量与新增量之比达 17:6，显示维护团队正在高效清理积压、响应速度良好。当前最大的两条主线是：**Angular 原生生成式 UI 正式落地**与**tylerslaton 发起的覆盖全部 1,028 个页面的文档质量大重构**。整体健康度评估：活跃度高、贡献者梯队成型（社区成员已承担 core 修复），但 37 条待合并 PR 构成较大审查积压，需关注栈式文档 PR 的落地节奏。

---

## 2. 版本发布

### [angular/v0.7.0](https://github.com/CopilotKit/CopilotKit/releases/tag/angular/v0.7.0)

**核心更新：**
- **Angular 原生生成式 UI**（[#8105](https://redirect.github.com/CopilotKit/CopilotKit/pull/8105)）：Angular 应用现可让 agent 直接渲染自己的 UI 组件，补齐与 React 端的能力差距
- 新增 **MCP Apps 展示**与 **model-context 能力**支持
- 多项**可访问性（a11y）与中断处理（interrupt-handling）修复**

**迁移注意事项：**
- [#8139](https://redirect.github.com/CopilotKit/CopilotKit/issues/8139)（`createAngularCatalog` 与 `@a2ui/web_core >= 0.12.0` 不兼容，catalog 构建结果为空）已于昨日关闭，很可能由本版本解决。此前通过 npm `overrides` 强制升级 `@a2ui/web_core` 的用户，建议升级 0.7.0 后移除 overrides 并验证组件目录完整性
- 本版本无明确标注的破坏性变更，属功能性 minor 升级

---

## 3. 项目进展

今日合并/关闭共 11 条 PR、17 条 Issue（合并明细虽未展示，但从集中关闭的 Issue 可推断修复已落地），主要推进方向：

**📈 文档体系大重构（占待合并 PR 最大比重）**
tylerslaton 的多层文档栈持续推进，方法论相当工程化：
- [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) 站内搜索按页面排名修复 · [#8434](https://redirect.github.com/CopilotKit/CopilotKit/pull/8434) Ask AI 安全护栏加固 · [#8435](https://redirect.github.com/CopilotKit/CopilotKit/pull/8435) 部署指南修复
- [#8436](https://redirect.github.com/CopilotKit/CopilotKit/pull/8436)/[#8437](https://redirect.github.com/CopilotKit/CopilotKit/pull/8437) 快速入门与特性指南内容审计（无捏造 API，但"从零开始"路径在第 1 步就会失败的问题被批量修复）
- [#8438](https://redirect.github.com/CopilotKit/CopilotKit/pull/8438) 194 页 API 参考与源码逐项比对 · [#8440](https://redirect.github.com/CopilotKit/CopilotKit/pull/8440) 对全部 2,704 个代码块做可运行性校验
- [#8468](https://redirect.github.com/CopilotKit/CopilotKit/pull/8468) 用 aimock + Playwright 端到端走查 431 个指南页面 · [#8451](https://redirect.github.com/CopilotKit/CopilotKit/pull/8451) 全站文风统一 · [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) 按"前端×框架"组合拆分独立快速入门

**🔧 核心链路修复（社区贡献者 gdut4140）**
- [#8075](https://redirect.github.com/CopilotKit/CopilotKit/pull/8075) 恢复线程时优先采用保存的规范工具结果，替代 `Forwarded to client` 传输占位符（Fixes [#8034](https://redirect.github.com/CopilotKit/CopilotKit/issues/8034)）
- [#8076](https://redirect.github.com/CopilotKit/CopilotKit/pull/8076) 工具调用配对去重从按 id 改为按对象身份（Refs [#7891](https://redirect.github.com/CopilotKit/CopilotKit/issues/7891)）

**🆕 响应迅速的当日修复（新贡献者 lhy-dcf 当日三连发）**
- [#8705](https://redirect.github.com/CopilotKit/CopilotKit/pull/8705) 语音转写默认模型从 `whisper-1` 迁移至 `gpt-transcribe`（Fixes [#8704](https://redirect.github.com/CopilotKit/CopilotKit/issues/8704)）
- [#8706](https://redirect.github.com/CopilotKit/CopilotKit/pull/8706) 补齐 vue/genui-eval/runtime-conformance 的 CLAUDE.md 指针 · [#8707](https://redirect.github.com/CopilotKit/CopilotKit/pull/8707) 收窄 simple-english skill 触发范围

**已落地修复（由关闭 Issue 推断）**：虚拟滚动抖动两连修（#6089、#7494）、单路由 `/transcribe` 不可达（#6928）、gpt-6 reasoningEffort 静默忽略（#8356）、CodeBlock 全量 Prism 引入（#7423，-214KB gzip）、A2UI loader 闪烁（#8659）、GraphQL 错误流不终止（#7622）等。

---

## 4. 社区热点

今日更新中评论最多的 Issue：

| Issue | 评论 | 状态 | 核心诉求 |
|---|---|---|---|
| [#6089](https://redirect.github.com/CopilotKit/CopilotKit/issues/6089) 虚拟滚动严重抖动 | 8 | 已关闭 | 含长代码块/SQL 输出的会话滚动"成块跳跃" |
| [#7494](https://redirect.github.com/CopilotKit/CopilotKit/issues/7494) v2 chat 发消息视图上跳 | 7 | 已关闭 | >50 条消息触发虚拟化后，发消息先上跳 10–20 条、屏幕大面积空白再回滑，10/10 复现 |
| [#7654](https://redirect.github.com/CopilotKit/CopilotKit/issues/7654) CJS 依赖致 Angular 构建警告 | 5 | **仍开放** | `partial-json`/`semver` 以 CommonJS 发布，触发优化 bailout 警告 |
| [#6928](https://redirect.github.com/CopilotKit/CopilotKit/issues/6928) 单路由下转写不可达 | 5 | 已关闭 | 单路由端点拒绝 multipart，`POST /transcribe` 全部不可达（v1/v2 皆然） |

**诉求分析**：评论量最高的议题全部指向**生产可用性**——滚动稳定性、构建警告、部署形态兼容性。用户群体明显已从尝鲜期进入生产落地期，对虚拟化、Shadow DOM、单路由部署等边缘场景的容忍度显著下降。值得注意 [#8704](https://redirect.github.com/CopilotKit/CopilotKit/issues/8704) 是一份**由自动化 agent 提交**的 Issue（报告底部明确标注），且当日即获修复 PR——AI 辅助维护工作流已在仓库实际运转。

---

## 5. Bug 与稳定性

**今日新报告（按严重程度）：**

| 严重度 | Issue | 状态 | Fix PR |
|---|---|---|---|
| 🔴 高 | [#8697](https://redirect.github.com/CopilotKit/CopilotKit/issues/8697) `migrate` 经 `npm exec --package` 启动即失败，阻断升级路径 | OPEN | ❌ 暂无 |
| 🟠 中高 | [#8693](https://redirect.github.com/CopilotKit/CopilotKit/issues/8693) sdk-python 中间件对 block-list 系统消息注入上下文时发送 `repr` 字符串，污染发往 LLM 的内容 | OPEN | ❌ 暂无 |
| 🟡 中 | [#8704](https://redirect.github.com/CopilotKit/CopilotKit/issues/8704) 默认转写模型 `whisper-1` 将于 2027-02-26 下线（定时炸弹型） | OPEN | ✅ [#8705](https://redirect.github.com/CopilotKit/CopilotKit/pull/8705) |
| 🟡 中 | [#7654](https://redirect.github.com/CopilotKit/CopilotKit/issues/7654) CJS 依赖致 Angular 构建优化 bailout（长期遗留） | OPEN | ❌ 暂无 |

**今日关闭修复的稳定性问题**：#7622（GraphQL 可见错误导致 `asStream` 永不终止，属资源泄漏级别，已修）、#8356（gpt-6 `reasoningEffort` 静默失效，已修）、#7980（`afterRequestMiddleware` 丢弃省略 id 的流式 chunk，已修）、#8659（A2UI surface 重挂载 loader 闪烁，已修）。另：两 Shizuku 无关灌水 Issue（#8676、#8675）与两条自我推广式功能请求（#5760、#5758）均被快速关闭，垃圾信息处置及时。

---

## 6. 功能请求与路线图信号

- **[#8683](https://redirect.github.com/CopilotKit/CopilotKit/pull/8683)（PR 进行中）**：HITL `respond()` 支持逐调用 `followUp` 覆盖，直接回应老需求 #3206——细粒度人机协作控制，预计随下个 minor 版本落地
- **[#8647](https://redirect.github.com/CopilotKit/CopilotKit/pull/8647)（PR 进行中）**：ADK JS 以 docs-only 形式纳入框架矩阵，显示官方对 AG-UI 生态 TypeScript ADK 的支持意愿
- **[#8523](https://redirect.github.com/CopilotKit/CopilotKit/issues/8523)（已关闭）**：Streamdown 2.x 支持（Shadow DOM 内表格复制/下载）——关闭状态暗示已排期或处理，建议关注后续 release notes 确认
- **[#7539](https://redirect.github.com/CopilotKit/CopilotKit/issues/7539)（已关闭）**：agent interrupt 携带的前端工具执行与恢复能力，与 angular v0.7.0 的 interrupt-handling fixes 呼应

**路线图推断**：三条主线清晰——① **非 React 前端功能对齐**（Angular 生成式 UI 刚落地，Vue/RN 快速入门拆分中）；② **interrupt/HITL 深化**（#7539、#8683 连续投入）；③ **DX/文档大规模投资**。配合 #7423（包体积）与 #7654（ESM 化）的信号，**包体优化与依赖 ESM 迁移**大概率是下一阶段工程重点。

---

## 7. 用户反馈摘要

从 Issue 正文与评论提炼的真实用户画像：

- **最大痛点：真实负载下的聊天 UI 性能**。虚拟滚动抖动/跳变（#6089、#7494）被反复、详细地报告，说明大量用户的生产会话含长代码块与长上下文
- **静默失败最伤信任**：多个 Bug 共同特征是"无警告、无报错"——gpt-6 reasoningEffort 静默忽略（#8356）、Shadow DOM 表格按钮静默失效（#8523）、构建警告（#7654）。用户对 fail-silent 行为的不满溢于言表
- **前端性能预算严格**：CodeBlock 静态引入完整 Prism（+214KB gzip 首屏）被用户精确到 `dist/index.mjs` 行号级定位（#7423），说明有专业团队在认真审计产物体积
- **Angular 用户群在扩大且质量高**：#7654、#8139 等报告均含完整预检清单与根因分析
- **正面信号**：Issue 报告质量整体极高（复现步骤、lockfile 级定位），社区贡献者（gdut4140、jimmyallinai 等）已能承担 core 级修复，项目形成了健康的贡献者梯队

---

## 8. 待处理积压

提醒维护者关注：

1. **[#7654](https://redirect.github.com/CopilotKit/CopilotKit/issues/7654)**（OPEN，自 10-05，5 评论）— 当前仍开放的最高关注度 Issue，Angular 用户持续受构建警告困扰，尚无 fix PR，建议优先处理
2. **[#8075](https://redirect.github.com/CopilotKit/CopilotKit/pull/8075) / [#8076](https://redirect.github.com/CopilotKit/CopilotKit/pull/8076)**（OPEN，自 10-29）— 社区贡献者的 core 链路修复（工具消息去重/占位符选择），属核心逻辑改动，需要维护者投入审查带宽，避免贡献者流失
3. **文档栈整体**（#8432–#8486 系列，11 月中旬起长期 OPEN）— 7+ 层堆叠 PR，[#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) 明确标注 "do not merge"（仅作 Railway 预览）。栈越深 rebase 成本越高，建议尽快分批落地
4. **[#8697](https://redirect.github.com/CopilotKit/CopilotKit/issues/8697) / [#8693](https://redirect.github.com/CopilotKit/CopilotKit/issues/8693)**（12-07 新开，各 1 评论）— 尚无维护者回复迹象，属新报告的阻断性/污染性问题，应在冷却期前响应

---

*本报告基于 GitHub 公开数据自动聚合生成，Issue/PR 状态以链接指向的实时页面为准。*

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*