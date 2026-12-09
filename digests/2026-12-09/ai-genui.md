# 生成式 UI 生态日报 2026-12-09

> Issues: 37 | PRs: 126 | 覆盖项目: 4 个 | 生成时间: 2026-12-09 10:22 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告

**数据窗口：2026-12-09（各项目过去 24 小时 GitHub 活动）**

---

## 一、生态全景

生成式 UI 赛道整体处于**高活跃度的多线扩张期**：四个头部项目单日合计 126 条 PR 更新、37 条 Issue 更新、6 个版本发布，无一进入静默期。三条主线贯穿全生态——**渲染目标多元化**（Web → 终端 TUI → Swift/Kotlin 原生 → Svelte/Solid 框架）、**Agent 原生化**（MCP SDK v2、A2A、面向 agent 的文档与 CLI），以及**生产化收敛**（安全收紧、跨实现一致性修复、破坏性变更集中落地）。值得注意的是，社区贡献模式明显成熟：规范锚定的 bug 报告、用户向贡献者转化、"同日报告同日修复"已在多个项目成为常态，标志生态正从 demo 驱动转向生产驱动。

---

## 二、各项目活跃度对比

| 项目 | Issue 更新（活跃→关闭） | PR 更新（待合并→已合并/关闭） | 当日 Release | PR 合并率 | 报告→修复 PR 周期 |
|---|---|---|---|---|---|
| **a2ui** | 16→2 | 34→7 | 0 | 17% | 当周；部分同日（#4688→#4689）；存量 P2 积压 1 个月+ |
| **OpenUI** | 10→2 | 8→18 | **4**（server 0.8.0 等） | 69% | **0 天**（两组零日闭环） |
| **json-render** | 3（均为存量） | 5→7 | 1（v0.24.0） | 58% | 同日出修复 PR；历史首响约 67 天 |
| **CopilotKit** | 2→2 | 30→17 | 1（v1.92.0） | 36% | 0–1 天（#8711、#8728） |

**结构性观察**：
- **吞吐与积压倒挂**：a2ui（34 个待合并）与 CopilotKit（30 个待合并）产出量大但审查带宽承压，合并率仅 17%/36%；OpenUI（69%）与 json-render（58%）呈现"小批量、快合并"的健康节奏。
- **发布节奏分化**：OpenUI 单日 4 版（Changesets 流水线支撑），是唯一将功能、SDK、计费文档一天走完全链路的项目；a2ui 本期无发版，处于大特性栈合并前的静默积累期。
- **版本成熟度**：CopilotKit（v1.92）最接近生产稳定；OpenUI server 0.8.0 / json-render 0.24.0 / a2ui v0.9.x 均在 1.0 前的规范深化与能力扩张阶段。

---

## 三、共同关注的功能方向

**1. 跨实现一致性（四项目全部命中，本日最强共振信号）**
- a2ui：#4395 落地统一四大 SDK（Dart/Swift/Python/TS）的 ValidationResult 语义（破坏性），但 #3998 Zod 转换分叉仍未修；
- OpenUI：andreiverdes 锚定 spec 1.0 章节的 swift/kotlin 一致性五连报（#1880–#1884），含静默数据丢失（#1883）；
- CopilotKit：#8728 同一缺陷在 React/Vue 表现为静默去重、在 Svelte 直接崩溃；
- json-render：RFC 6902/6901 路径合规修复（#326、#546、#557）。
- 共性诉求：从"行为分叉的抱怨"升级为"一致性测试库 / conformance 套件"的工程行动。

**2. 渲染目标与框架矩阵扩张**
- json-render v0.24.0 推出终端渲染器 `@json-render/tui`（16 组件 + JSONL patch 流式）；
- OpenUI 推进 Swift/Kotlin 一等公民化（Compose/SwiftUI 官方示例、原生 spec 导出）；
- CopilotKit 打磨 Svelte 0.1.x，支持矩阵明确为 React/Vue/Angular/RN × 多 agent 框架；
- a2ui 社区请求 Solid 渲染器（#4500），维护者将前置能力（web_core async pending state 下放，#4670）独立评估——渲染器可插拔的前提是 core 能力开放。

**3. Agent/MCP 原生化**
- json-render 单日 5 个 PR 完成 MCP SDK v2 全面迁移（SEP-2663 tasks、原生 `inputRequired`）；
- CopilotKit 为 AI agent 专门优化文档交付（`llms-full.txt`、MCP `get_page`）并正式发布 Cloudflare Agents 集成；
- OpenUI CLI 适配 coding agent（`generate-api-key`）；a2ui 推进 Agent SDK 扩展性三件套与 A2A 服务器样本。

**4. 流式渐进渲染（产品层核心痛点）**
- a2ui mogera551 七连报（#4619–#4627）集中暴露：`max_tokens` 截断无信号、`root` 后置导致整段白屏、prompt 引导模型产出无法流式渲染的 JSON 形状；
- json-render 将 JSONL patch 流式传输作为 TUI 核心卖点（正面对冲同一痛点）。

**5. 安全收紧与输入严格化**
- CopilotKit v1.92.0 credentialed CORS 强制显式 origin（安全收紧型破坏性变更）+ Ask AI 守卫加固；
- json-render 修复 Satori SVG 转义漏洞（#547）与 `$template` 无上限展开（#548）；
- a2ui URL 安全策略 stacked PR（MCP CSP 与 Vega URL 管控）；OpenUI 将 17 个示例迁离含未修复安全公告的 Next.js 版本线。

**6. 表单与校验的生产边界（a2ui / OpenUI 重灾区）**
- a2ui #4606/#4607：非 ASCII 场景系统性误判（撇号邮箱被拒、UTF-16 计数偏离 JSON Schema 语义）；
- OpenUI 表单三件套：空表单发送全 store、Slider 数组校验错误、默认值不提交——三个 issue 均来自真实表单构建场景。

---

## 四、差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术路线 |
|---|---|---|---|
| **a2ui** | 规范一致性、Agent SDK 扩展性（`RendererState.commit` 等）、实验性 decision kernel | 需要跨平台行为一致的多语言 Agent 应用团队 | "规范先行"纪律化流程：conformance 规范 → TS/Dart 双实现 → 样本 → 文档；四 SDK 并行维护 |
| **OpenUI** | Gateway 搜索/计费闭环、智能 UI 组件库、新手门槛降低（免费默认模型） | 从 hackathon 参与者到生产用户的全谱系、原生移动开发者 | 商业平台 + 开放 lang 生态（react-lang 与 swift/kotlin-lang 双线）；Changesets 支撑单日多版本 |
| **json-render** | 渲染目标多元（Web/shadcn/终端 TUI）、MCP 协议前沿对齐、路径健壮性 | Agent/终端场景开发者、偏好轻量集成的团队 | 轻量库矩阵 `@json-render/*`；核心团队高密度推进 + 外部安全补丁贡献 |
| **CopilotKit** | 全栈 agent UI 框架、多前端框架 × agent 框架支持矩阵、规模化文档工程 | 企业集成（Cloudflare、.NET 10）、多框架技术栈团队 | React/Vue/Angular/RN/Svelte 横向覆盖；大规模堆叠式重构（单栈 9+ PR、1,028 页全站审计） |

**一句话画像**：a2ui 用规范换一致性、OpenUI 用平台换速度、json-render 用轻量换前沿、CopilotKit 用矩阵换覆盖面。

---

## 五、社区热度与成熟度

**互动热度排序：OpenUI > CopilotKit ≈ a2ui > json-render**
- **OpenUI** 最热：Buildathon 当日开幕即产生两项集成申请（#1878/#1879）、规范锚定的五连报、社区成员 azelcs 单日报 2 bug 并各附修复 PR；
- **CopilotKit** 呈现"用户→贡献者"转化飞轮（#8728 报告者本身是 Svelte 修复 PR 作者），PR 作者普遍致谢 bug 报告者，反馈闭环文化成熟；
- **a2ui** 协作质量高（报告→修复当周闭环、bug 报告附源码行号），但 needs-triage 数量偏多，分诊带宽不足；
- **json-render** 社区最冷：本期所有 Issue/PR 评论数为 0，贡献高度集中于两位核心维护者，外部参与仅限安全/正确性补丁。

**所处阶段**：
- OpenUI — **快速扩张期**（商业化功能区块 + 质量收敛并行，无超 7 天积压）；
- CopilotKit — **生产收敛期**（安全发版 + 全站文档偿债 + CI 当日闭环，但文档栈 review 负担重）；
- a2ui — **规范深化期**（conformance 体系与破坏性统一落地，审查带宽是当前瓶颈）；
- json-render — **前沿探索期**（TUI + MCP 前沿双线推进，短板是 Issue 首响周期约 67 天）。

---

## 六、值得关注的趋势信号

1. **一致性正在成为竞争壁垒**。一致性测试库（OpenUI 社区）与 conformance 套件（a2ui）的出现，说明"同规范跨实现"已从口号进入工程资产竞争。**参考价值**：跨端选型优先考察规范锚定程度与 conformance 测试存量；自研项目应尽早建立跨端一致性基线。

2. **Agent 成为文档与 CLI 的一等消费者**。`llms-full.txt`/MCP `get_page`（CopilotKit）、coding-agent 适配 CLI（OpenUI）、Agent Skills 规范化（json-render）在同期出现。**参考价值**："agent-ready"（机器可读文档、agent 友好入口、skill 化指引）正成为基础设施标配，工具链设计应纳入。

3. **"宽容输入"进入集中收紧周期，且多为破坏性变更**。a2ui #4395、json-render 路径严格化（#557/#546 预示系统性收紧）、CopilotKit CORS fail-closed、OpenUI 下划线渲染修正同日出现。**参考价值**：依赖"碰巧能跑"的宽松行为的下游代码应在下个版本前自查；升级前必读 changelog 的破坏性标注。

4. **流式链路是生成式 UI 的产品决胜点**。a2ui 七连报揭示的截断无信号/白屏/prompt 引导非流式形状，与 json-render 以 JSONL patch 流式为卖点形成正反对照。**参考价值**：选型评估应实测流式渐进渲染（首屏、截断、乱序场景），这比静态渲染能力更接近真实生产体验。

5. **表单与 i18n 是生产重灾区，也是社区高投入区**。非 ASCII 校验误判（a2ui）与表单边界行为（OpenUI）均来自真实使用场景，且修复 PR 多由社区自带。**参考价值**：上线前用真实国际化数据（撇号邮箱、emoji/CJK 扩展字符）做校验回归；表单能力是评估库成熟度的高信噪比切面。

6. **商业化闭环与社区飞轮均已跑通**。OpenUI"能力→SDK→计费→文档"单日闭环（免费配额 + 计量计费）验证了平台型货币化路径；多项目"用户→贡献者"转化案例表明，报告→修复周期是最可观测的社区健康度指标。**参考价值**：评估项目时看两个数——Issue 首次响应时长与外部修复 PR 占比，比 star 数更能预测长期维护质量。

**选型速查**：跨语言一致性/规范驱动选 a2ui（注意 #4395 类破坏性迁移）；商业化平台/原生移动/快速上手选 OpenUI；终端渲染/MCP 前沿/轻量集成选 json-render（接受较长响应周期）；多前端框架 × 企业 agent 集成选 CopilotKit（注意文档重构期的版本对齐）。

> **数据局限**：本报告基于单日窗口的公开活动快照，活跃度与积压指标反映瞬时状态；个别关闭原因为推断，趋势判断建议结合多日连续数据交叉验证。

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报 — 2026-12-09

## 1. 今日速览

过去 24 小时 a2ui 保持**高活跃度**：18 条 Issue 更新（新开/活跃 16，关闭 2）+ 41 条 PR 更新（待合并 34，合并/关闭 7），本期无新版本发布。核心贡献者 gspencergoog 以"规范先行"的完整链路（conformance 规范 → TS/Dart 双实现 → 样本 → 文档）单日推送约 10 个 PR，覆盖 Agent SDK 扩展性与实验性 decision kernel 两大特性域。社区侧协作健康：jwcarman 报告的两个 P2 校验 bug（[#4606](https://redirect.github.com/a2ui-project/a2ui/issues/4606)、[#4607](https://redirect.github.com/a2ui-project/a2ui/issues/4607)）已由 Varun-S10 提交修复进入 review，形成"报告→修复"闭环。需要关注的两个信号：main 分支 evals 失败（[#4675](https://redirect.github.com/a2ui-project/a2ui/issues/4675)），以及待合并 PR 积压达 34 个、多个 issue 处于 needs-triage 状态，分诊与审查压力显现。里程碑：跨平台 ValidationResult 语义不一致的历史 issue #3175 随破坏性修复 PR #4395 落地关闭。

## 2. 项目进展

本期合并/关闭 7 个 PR，数据面板中可见 3 个：

- **[#4395](https://redirect.github.com/a2ui-project/a2ui/pull/4395) `fix(core)!: fail checks whose result has a non-boolean valid`**（已关闭，关联 Issue [#3175](https://redirect.github.com/a2ui-project/a2ui/issues/3175) 同步关闭）
  解决了 10 月 13 日报告的四大 Core SDK（Dart/Swift/Python/TypeScript）对 v1.0 `ValidationResult` 真值判断与非布尔 `valid` 字段行为分叉的问题。**注意：这是破坏性变更**——此前 TypeScript/Python 中条件解析为对象且 `valid` 非布尔时 check 会"宽松通过"，现在统一按规范判定失败。依赖旧行为的下游需自查，下次发版必须重点覆盖迁移说明。
- **[#4652](https://redirect.github.com/a2ui-project/a2ui/pull/4652) `fix(ci): improve api_surface`**（已关闭）：修复 API surface 检查在 stacked PR 场景被跳过等三个工程化缺口，将提升后续 PR 审查自动化质量。
- **[#4685](https://redirect.github.com/a2ui-project/a2ui/pull/4685) cross-SDK 文档**（已关闭）：内容与仍在开放的 [#4679](https://redirect.github.com/a2ui-project/a2ui/pull/4679)（其标题同样含 cross-SDK docs）重叠，判断为文档被并入实现 PR 栈。

虽未合并但代表明确增量、正处于收尾 review 的大型 PR 栈：

| 特性域 | PR 链路 |
|---|---|
| Agent SDK 扩展性（RendererState.commit、surfaceCatalogs、CatalogSchemaInspector） | [#4677](https://redirect.github.com/a2ui-project/a2ui/pull/4677) 规范 → [#4678](https://redirect.github.com/a2ui-project/a2ui/pull/4678) TS 实现 → [#4679](https://redirect.github.com/a2ui-project/a2ui/pull/4679) Dart 平权实现 |
| 实验性 decision kernel（cascade/binder/rpc/gated/prose 五轨道） | [#4680](https://redirect.github.com/a2ui-project/a2ui/pull/4680) 语言无关 conformance 套件 → [#4681](https://redirect.github.com/a2ui-project/a2ui/pull/4681) TS → [#4682](https://redirect.github.com/a2ui-project/a2ui/pull/4682) Dart |
| Decision Playground 样本 | [#4683](https://redirect.github.com/a2ui-project/a2ui/pull/4683) Node / [#4684](https://redirect.github.com/a2ui-project/a2ui/pull/4684) Dart（可运行 A2A 服务器 + HTTP decision 适配器） |

**整体评估**：单日完成"一个完整特性域进入合并前 review + 一个跨平台历史问题落地 + 三个 P2 修复进入 review"的推进量，且 spec → conformance → 双语言实现 → 样本的工程流程高度纪律化，项目向前迈进了扎实的一步。风险在于 stacked PR 间的合并顺序需协调（规范 PR 需先行）。

## 3. 社区热点

按评论数排序的活跃讨论：

1. **[#4415](https://redirect.github.com/a2ui-project/a2ui/issues/4415)（5 评论）**：v0.9.1 basic catalog 复用 v0.9 的 catalogId 但内容已漂移（自 #3956 起）。共享 ID 却行为不一致，catalog 消费者无法区分版本差异——这是对版本管理语义的直接质疑。已有修复 PR [#4662](https://redirect.github.com/a2ui-project/a2ui/pull/4662) 恢复两目录字节级一致。
2. **[#4500](https://redirect.github.com/a2ui-project/a2ui/issues/4500)（4 评论，已关闭）**：请求新增 `@a2ui/solid`（Solid 2 渲染器），反映社区对更多框架渲染器的真实需求。关闭原因未明示，但其中的底层能力诉求（web_core 的 async pending state 与 Lit 容器内 fallback）被维护者要求拆分至 [#4670](https://redirect.github.com/a2ui-project/a2ui/issues/4670) 单独跟踪——暗示渲染器生态扩展的前置条件正在被独立评估。
3. **[#4675](https://redirect.github.com/a2ui-project/a2ui/issues/4675)（3 评论）**：github-actions 报告 main 分支 evals 在 commit baf1801 上失败，作为质量门禁信号应优先排查是环境波动还是真实回归。
4. **[#4606](https://redirect.github.com/a2ui-project/a2ui/issues/4606) / [#4607](https://redirect.github.com/a2ui-project/a2ui/issues/4607)（各 3 评论）**：国际化校验 bug 双连报，讨论热度与修复速度（当周出 fix PR）体现了社区协作效率。

## 4. Bug 与稳定性

按严重程度排列（P2 = 中高优先级）：

| 级别 | 问题 | 状态 / Fix PR |
|---|---|---|
| CI 阻断 | [#4675](https://redirect.github.com/a2ui-project/a2ui/issues/4675) main 分支 evals 失败（commit baf1801） | 待排查 |
| P2 | [#4607](https://redirect.github.com/a2ui-project/a2ui/issues/4607) email 校验拒绝合法地址（`o'brien@example.com`），四 SDK 全部受影响 | ✅ [#4668](https://redirect.github.com/a2ui-project/a2ui/pull/4668) review 中 |
| P2 | [#4606](https://redirect.github.com/a2ui-project/a2ui/issues/4606) length 按 UTF-16 code units 计数，emoji/CJK 扩展字符计 2，偏离 JSON Schema 语义 | ✅ [#4667](https://redirect.github.com/a2ui-project/a2ui/pull/4667) review 中 |
| P2 | [#4415](https://redirect.github.com/a2ui-project/a2ui/issues/4415) v0.9/v0.9.1 catalog 漂移 | ✅ [#4662](https://redirect.github.com/a2ui-project/a2ui/pull/4662) review 中 |
| P2 | [#4688](https://redirect.github.com/a2ui-project/a2ui/issues/4688)（今日新报）Dart MessageProcessor 多条路径绕过 per-call ValidationConfig | ✅ [#4689](https://redirect.github.com/a2ui-project/a2ui/pull/4689) 今日同步提交 |
| P2 | [#3998](https://redirect.github.com/a2ui-project/a2ui/issues/3998) JSON Schema→Zod 转换丢失部分 keyword，TS 与 Python/Dart 校验分叉 | ⚠️ 无 fix PR，积压 1 个月+ |
| P2 | [#4188](https://redirect.github.com/a2ui-project/a2ui/issues/4188) json_schema_builder 遇 `$id`/`$anchor` 属性名抛 TypeError | ⚠️ 无 fix PR，积压近 1 个月 |
| 性能 | [#4399](https://redirect.github.com/a2ui-project/a2ui/pull/4399)（PR）maxItems 失败后仍解析全部数组项 | 待 review |

另需注意：**#4395 的行为变更对依赖旧"宽松通过"语义的下游而言等同于回归**，发布说明中需显著标注。

## 5. 功能请求与路线图信号

**已有 PR 支撑、大概率进入下个版本**：
- Agent SDK 扩展性三件套（`RendererState.commit` 原子提交、`surfaceCatalogs`、`CatalogSchemaInspector`）——TS/Dart 向 Python 看齐（#4677/#4678/#4679）
- 实验性 decision kernel + Decision Playground 双语言样本（#4680–#4684）
- 校验修复套件（#4662/#4667/#4668/#4689）
- URL 安全策略系列：[#4113](https://redirect.github.com/a2ui-project/a2ui/pull/4113)（安全指南文档）+ [#4117](https://redirect.github.com/a2ui-project/a2ui/pull/4117)（MCP CSP 与 Vega URL 管控），stacked 在 #4104 之上持续推进
- [#4445](https://redirect.github.com/a2ui-project/a2ui/pull/4445)：渲染元素添加 `data-a2ui-id`，利于测试/devtools/agent 定位（needs review，接近落地）
- [#4610](https://redirect.github.com/a2ui-project/a2ui/pull/4610)：文档新增 "When to Use A2UI" 选型对比页

**提案/评估阶段（needs-triage，暂无 PR）**：
- mogera551 的 Express/Direct JSON 体验系列 7 连发：[#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619)（流截断无提示）、[#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620)（RendererState 重建消息 API）、[#4621](https://redirect.github.com/a2ui-project/a2ui/issues/4621)（surface 更新 prompt 规则）、[#4622](https://redirect.github.com/a2ui-project/a2ui/issues/4622)（Direct JSON 引导非流式形状）、[#4623](https://redirect.github.com/a2ui-project/a2ui/issues/4623)（renderer function 错误码自定义）、[#4626](https://redirect.github.com/a2ui-project/a2ui/issues/4626)（checks 报错定位）、[#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627)（语句顺序导致流式白屏）。这批反馈高度聚焦"模型流式输出→渐进渲染"链路，若采纳将显著改善生成式 UI 首屏体验，值得纳入路线图评估。
- [#4670](https://redirect.github.com/a2ui-project/a2ui/issues/4670)：web_core async pending state，渲染器生态（Solid 等）的前置能力。
- [#4547](https://redirect.github.com/a2ui-project/a2ui/issues/4547)：Swift Catalog/API 不可变性重构，对齐 blueprint 规范。

## 6. 用户反馈摘要

- **真实世界数据痛点**：jwcarman 的报告表明国际化场景（带撇号邮箱、emoji/CJK 扩展字符）在校验层遭遇系统性误判，说明现有测试样例对非 ASCII 场景覆盖不足（#4606/#4607）。
- **流式渲染是核心诉求**：mogera551 的系列反馈集中暴露流式链路断点——`max_tokens` 截断无信号、`root` 后置导致整段白屏、prompt 反而引导模型产出无法流式渲染的 JSON 形状。对以"生成式 UI"为核心价值的项目，这是产品层面的关键反馈。
- **渲染器开发者被"能力锁死"**：oddcelot 代表第三方渲染器作者发声：pending state 与 fallback 信息困在 web_core 内部，渲染器无法自行处理；Solid 用户被迫嵌套 Lit/React/Angular 渲染器（#4500/#4670）。
- **一致性与信任**：catalog 消费者对"同 ID 不同行为"高度敏感（#4415 五条评论）；#3175 的关闭则正面回应了跨 SDK 一致性的长期关切。
- **正面信号**：bug 报告质量普遍很高（可复现、附源码行号），社区修复响应迅速，讨论氛围建设性明显。

## 7. 待处理积压

- **[#3998](https://redirect.github.com/a2ui-project/a2ui/issues/3998)**（11-05，P2，needs-triage）：JSON Schema→Zod keyword 丢失导致跨语言校验分叉，积压超一个月，且与刚落地的 #4395 同属"跨 SDK 一致性"主题，建议优先 triage。
- **[#4188](https://redirect.github.com/a2ui-project/a2ui/issues/4188)**（11-12，P2）：json_schema_builder 对 `$id` 属性抛异常，阻碍 catalog 自校验，近一个月无进展。
- **[#4113](https://redirect.github.com/a2ui-project/a2ui/pull/4113) / [#4117](https://redirect.github.com/a2ui-project/a2ui/pull/4117)**（11-10 起）：URL 安全系列 stacked PR 链近一个月待合并，涉及安全能力，建议关注合并节奏。
- **[#4399](https://redirect.github.com/a2ui-project/a2ui/pull/4399)**（11-24）、**[#4445](https://redirect.github.com/a2ui-project/a2ui/pull/4445)**（11-28）、**[#4610](https://redirect.github.com/a2ui-project/a2ui/pull/4610)**（12-04）：均处于待 review 状态。
- **结构性提醒**：当前待合并 PR 达 34 个，其中 gspencergoog 的 stacked 栈（#4677–#4689）存在依赖关系需按序合并；needs-triage 状态的 issue 数量偏多，建议维护者安排集中分诊。

---

*数据来源：GitHub Issues/PRs 事件（过去 24 小时窗口）。本报告基于公开活动数据推断，个别关闭原因（如 #4500、#4685）为合理推断而非官方说明。*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目动态日报 · 2026-12-09

## 1. 今日速览

过去 24 小时 OpenUI 呈现**高频高质**的活跃状态：26 条 PR 更新（8 条待合并、18 条已合并/关闭）、12 条 Issue 更新（10 条新开/活跃、2 条关闭）、单日 4 个版本发布。核心进展是 **Gateway 搜索能力正式进入服务端 SDK**（server 0.8.0）与智能 UI 库连续两个补丁版本清偿渲染债务。社区侧，Burn The Chat Buildathon（12月9–20日）今日开幕，README 横幅当日提交当日合入；同时出现两份社区集成申请和一批高质量的 swift-lang/kotlin-lang 规范一致性报告。健康度指标突出：**两个 bug 从报告到修复 PR 的周期为 0 天**（#1898→#1899、#1896→#1897），无超过一周未响应的积压。

---

## 2. 版本发布

单日 4 个版本，全部为 minor/patch，**无破坏性变更**：

| 版本 | 类型 | 关联 PR | 核心内容 |
|---|---|---|---|
| [@​openuidev/server](https://github.com/thesysdev/openui/releases) **0.8.0** | Minor | [#1894](https://redirect.github.com/thesysdev/openui/pull/1894) | 新增 `openui.search`：Gateway 网页/图片搜索 |
| @​openuidev/intelligent-ui-library **0.0.6** | Patch | [#1887](https://redirect.github.com/thesysdev/openui/pull/1887) | 视觉/响应式审计高严重度渲染修复 |
| @​openuidev/intelligent-ui-library **0.0.5** | Patch | [#1875](https://redirect.github.com/thesysdev/openui/pull/1875) | Flashcard 翻转面修复 |
| @​openuidev/cli **0.6.4** | Patch | [#1868](https://redirect.github.com/thesysdev/openui/pull/1868) | `openui create` 重试期间保持运行 |

**迁移注意事项：**

- **server 0.8.0**（纯增量）：`openui.search.web()` / `openui.search.images()` / `openui.search.tools()`（返回 `web_search` 与 `image_search` 工具）现已在 `@openuidev/server` 与 `openui-server`（Python）中可用，支持同步与异步。现有代码无需改动。**计费要点**：每个组织每月（UTC）**200 次免费网页搜索 + 200 次免费图片搜索**，所有套餐均适用；超出后网页搜索按 Exa 价格（当前 $0.007/次）、图片搜索 $0.005/次计费（详见 [#1892](https://redirect.github.com/thesysdev/openui/pull/1892)）。
- **intelligent-ui-library 0.0.6**：单词内下划线（`max_tokens`、`OPENAI_API_KEY`、URL）不再误渲染为斜体，`_`/`__` 仅按 CommonMark 规则触发强调。这是行为修正，若下游依赖旧渲染结果需复查。修复覆盖 320–1440px 11 档宽度与窄列场景。
- **0.0.5**：Flashcard 翻转后仅显示朝向观众的一面，修复 [#1782](https://redirect.github.com/thesysdev/openui/issues/1782)（Chrome/Edge 下 `backface-visibility` 与 3D transform 布局不兼容导致的镜像文字）。

---

## 3. 项目进展

18 条 PR 合并/关闭，主线推进明显：

- **搜索能力商业化闭环完成**：[#1894](https://redirect.github.com/thesysdev/openui/pull/1894) 合入并随 server 0.8.0 发布，[#1892](https://redirect.github.com/thesysdev/openui/pull/1892) 同步文档化免费配额与定价——从功能、SDK 到计费文档一天内走完全程。
- **安全清偿**：[#1895](https://redirect.github.com/thesysdev/openui/pull/1895)（已关闭）将 17 个示例迁离存在未修复安全公告且不再补丁的 Next.js 16.3.8/16.2.6 版本线，统一至 16.4.6。
- **文档与生态**：[#1885](https://redirect.github.com/thesysdev/openui/pull/1885) 将官方 Python 包 `openui-server` 补入 Integrations 页；[#1891](https://redirect.github.com/thesysdev/openui/pull/1891) 让各页面 "copy prompt for agent" 结尾要求 agent 实际运行并验证；[#1874](https://redirect.github.com/thesysdev/openui/pull/1874) 更新 openui-cloud 模板模型菜单至 Gateway 最新列表。
- **发布流水线**：两次 Changesets 自动发布（[#1876](https://redirect.github.com/thesysdev/openui/pull/1876)、[#1901](https://redirect.github.com/thesysdev/openui/pull/1901)）支撑了单日 4 版的节奏；[#1819](https://redirect.github.com/thesysdev/openui/pull/1819) 模板/示例依赖同步完成。

**整体判断**：项目处于「功能扩张 + 质量收敛」并行阶段——新增搜索等商业化基建的同时，主动消化视觉审计债务与依赖安全债务，向前推进了一整个功能区块。

---

## 4. 社区热点

- **[#1817 toJSX 导出](https://redirect.github.com/thesysdev/openui/issues/1817)**（评论 2 条，本窗口讨论最多）：用户 mvanhorn 提出 `toJSX()`——将模型生成的界面导出为可手工编辑的 React 组件代码。核心诉求是解除"喜欢的界面只能以运行时 Lang 文本存在、无法变成自己拥有的代码"的锁定感。目前无对应 PR，是最值得关注的社区声音。
- **andreiverdes 规范一致性五连报**（[#1880](https://redirect.github.com/thesysdev/openui/issues/1880)、[#1881](https://redirect.github.com/thesysdev/openui/issues/1881)、[#1882](https://redirect.github.com/thesysdev/openui/issues/1882)、[#1883](https://redirect.github.com/thesysdev/openui/issues/1883)、[#1884](https://redirect.github.com/thesysdev/openui/issues/1884)）：围绕一个 **spec 1.0 一致性测试库**展开，每条均引用规范章节与具体文件（如 `runtime/evaluator.ts`）。这标志着社区开始在 Swift/Kotlin 端做生产级实现，生态进入深度依赖语言规范的阶段。
- **Buildathon 开幕日效应**：[#1878](https://redirect.github.com/thesysdev/openui/issues/1878) 申请将 hackathon 产出的 RedlineBench（合同红线工作台，基于 `@openuidev/react-lang` + Gateway）列入 Demos；[#1879](https://redirect.github.com/thesysdev/openui/issues/1879) 申请收录 PaperButterfly（开源移动聊天 app，用户自带模型 API）。配合 [#1902](https://redirect.github.com/thesysdev/openui/pull/1902) 当日合入的 README 活动横幅，活动期社区曝光诉求集中出现。
- **零日修复闭环**：[#1898](https://redirect.github.com/thesysdev/openui/issues/1898)（空表单发送全 store）报告当日即有修复 PR [#1899](https://redirect.github.com/thesysdev/openui/pull/1899)，报告人与修复人为同一社区成员 azelcs。

---

## 5. Bug 与稳定性（按严重度排序）

**高：**

1. [#1898](https://redirect.github.com/thesysdev/openui/issues/1898) 表单内按钮在表单字段尚无值时，将整个 store（页面上所有其他表单 + 页面 `$variables`）作为 `formState` 发送——数据越界、存在跨表单泄露风险。✅ 已有同日修复 PR [#1899](https://redirect.github.com/thesysdev/openui/pull/1899)（待合并）
2. [#1896](https://redirect.github.com/thesysdev/openuui/issues/1896) → [#1896](https://redirect.github.com/thesysdev/openui/issues/1896) Slider 值为数组但校验按单值执行：`numeric` 拒绝任何已有值的 slider，`max` 忽略区间上端——表单功能受阻。✅ 已有同日修复 PR [#1897](https://redirect.github.com/thesysdev/openui/pull/1897)（待合并）
3. [#1883](https://redirect.github.com/thesysdev/openui/issues/1883) swift-lang：列表项 `any` 字段中的组件（如 `tabs: [{title, child}]`）找不到节点被**静默丢弃**——静默数据丢失。❌ 暂无修复 PR
4. [#1881](https://redirect.github.com/thesysdev/openui/issues/1881) swift-lang/kotlin-lang：带 `steps` 数组的数据对象被误识别为 action plan 并丢失其余字段。❌ 暂无修复 PR

**中：**

5. [#1880](https://redirect.github.com/thesysdev/openui/issues/1880) swift-lang/kotlin-lang：action prop 中的纯 action 列表被判 `type-mismatch`，违反 spec 1.0 §6.3。❌
6. [#1882](https://redirect.github.com/thesysdev/openui/issues/1882) lang-core：`action().describe()` 后 prompt 签名打印展开的旧版 union，而 JSON Schema 仍 `$ref` `ActionExpression`，两者不一致。❌
7. [#1900](https://redirect.github.com/thesysdev/openui/pull/1900)（PR 自身即修复）：RadioGroup/Slider/CheckBoxGroup/SwitchGroup 显示默认值但未触碰时提交空值，`required` 校验首次点击即误报。✅ 待合并

**已解决：** #1782 Flashcard 镜像（0.0.5）；视觉审计渲染 bug（0.0.6）；[#1888](https://redirect.github.com/thesysdev/openui/issues/1888) 无效内容已关闭。

---

## 6. 功能请求与路线图信号

**社区请求：**
- [#1817](https://redirect.github.com/thesysdev/openui/issues/1817) `toJSX()`（lang-core）：讨论最多、尚无 PR。若落地将打通「生成 → 拥有代码」路径，具备成为 lang-core 下一个 minor 亮点的潜力。
- [#1884](https://redirect.github.com/thesysdev/openui/issues/1884) swift-lang 子槽导出为 `anyOf`：对齐 react-lang 的 `z.lazy(() => z.union(refs))`，与一致性五连报同源，预计被一并处理。

**路线图信号（来自官方 PR 轨迹）：**
- **新手激活是当前重心**：[#1889](https://redirect.github.com/thesysdev/openui/pull/1889)（新模板 starter、默认模型切换为免费的 Gemini 4 Hydrogen、三 agent 低推理模式）、[#1890](https://redirect.github.com/thesysdev/openui/pull/1890)（CLI 支持 coding agent 运行 `generate-api-key`，已吸收 #1886）——「免费默认模型 + agent 友好 CLI」组合指向降低新用户门槛。
- **原生双线扩张**：[#1893](https://redirect.github.com/thesysdev/openui/pull/1893)（原生 spec 导出携带 prompt options，Swift/Kotlin/Intelligent UI 1.3.1）、[#1863](https://redirect.github.com/thesysdev/openui/pull/1863)（Jetpack Compose 示例）与 [#1864](https://redirect.github.com/thesysdev/openui/pull/1864)（SwiftUI 示例）均在途，Swift/Kotlin 一等公民化趋势明确。
- **搜索变现基建**已就位（#1894 + #1892），Buildathon（至 12-20）预计持续拉动示例与集成产出。

---

## 7. 用户反馈摘要

- **痛点：锁定感**。"模型产出我们喜欢的界面后，唯一保留方式是运行时重新渲染的 OpenUI Lang 文本，没有办法变成你自己拥有、可手改的组件代码，最后人们只能重新打一遍"（#1817 原文转述）——生成物所有权是真实且强烈的诉求。
- **痛点：表单边界行为**。空表单发送全 store、Slider 数组校验、默认值不提交——三个 issue 均来自真实表单构建场景，说明**表单是生产使用重灾区**，同时也是社区愿意自带修复 PR 的高投入区域。
- **痛点：跨实现一致性**。swift/kotlin 与 react-lang/spec 行为不一致会让跨端用户直接踩坑（#1880–#1883），一致性测试库的出现说明该需求已从抱怨升级为工程行动。
- **满意信号**：hackathon 参与者主动申请收录作品（#1878、#1879）；CLI 对 coding agent 场景的认真适配（#1890）契合当前 agent 工作流趋势；免费配额文档化（#1892）提升了计费透明度。
- 贡献者画像：azelcs 单日报告 2 个 bug 并各附修复 PR，属于典型的深度贡献者；andreiverdes 以规范章节为锚点批量提交一致性报告，质量罕见。

---

## 8. 待处理积压

数据窗口内**无超过 7 天未响应的条目**，整体积压健康。建议维护者优先关注：

1. **[#1817](https://redirect.github.com/thesysdev/openui/issues/1817)**（12-05 提出，2 评论，无 PR）：热度最高的功能请求，建议给出排期或路线图回应，避免讨论冷却。
2. **一致性五连报**（[#1880](https://redirect.github.com/thesysdev/openui/issues/1880)–[#1884](https://redirect.github.com/thesysdev/openui/issues/1884)，均 0 评论）：报告质量高、附规范引用，涉及静默数据丢失（#1883、#1881），建议尽快 triage 分派，可与 #1893 的原生发版协同。
3. **[#1863](https://redirect.github.com/thesysdev/openui/pull/1863) / [#1864](https://redirect.github.com/thesysdev/openui/pull/1864)**（12-07 提出，0 评论）：原生官方示例，是 Swift/Kotlin 叙事的关键拼图，评审后可与 #1893 一起落地。
4. **表单修复三件套**（[#1899](https://redirect.github.com/thesysdev/openui/pull/1899)、[#1897](https://redirect.github.com/thesysdev/openui/pull/1897)、[#1900](https://redirect.github.com/thesysdev/openui/pull/1900)）：同为待合并状态，合并后可一次性堵住表单校验/状态漏洞面，建议合并并随下个补丁版本发布。
5. **集成申请两件**（[#1878](https://redirect.github.com/thesysdev/openui/issues/1878)、[#1879](https://redirect.github.com/thesysdev/openui/issues/1879)）：Buildathon 期间处理收录可形成正向激励循环。

---

*数据来源：OpenUI GitHub 仓库 2026-12-09 前 24 小时窗口。链接均指向 thesysdev/openui。*

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render 项目动态日报

**日期：** 2026-12-09 | **数据来源：** github.com/vercel-labs/json-render 过去 24 小时活动

---

## 1. 今日速览

今日是 json-render 的高强度迭代日：**v0.24.0 正式发布**，核心亮点为全新终端渲染器 `@json-render/tui`。过去 24 小时共 12 条 PR 更新（7 条已合并/关闭、5 条待合并）、3 条 Issue 活跃（均为存量问题的修复响应，非新报问题），无新增 Bug 报告。值得注意的结构性特征：三条今日活跃的 Issue（#326、#355、#508）**全部在同日获得对应修复 PR**（#557、#558、#556），显示维护者 Railly 与 lahfir 正在进行一轮集中的存量清理与发布冲刺。活跃度评估：**高**（单日 7 PR 合入 + 1 版本发布）；但所有 Issue 评论数为 0，社区互动偏冷，贡献高度集中于核心团队，另有 2 位外部贡献者提交了安全/正确性补丁。

---

## 2. 版本发布

### v0.24.0（今日发布）

- Release 链接：https://github.com/vercel-labs/json-render/releases/tag/v0.24.0
- 发布准备 PR：[#549](https://redirect.github.com/vercel-labs/json-render/pull/549)（lahfir）

**新增功能：**
- **TUI 渲染器（新包 `@json-render/tui`）**：基于 Vercel Labs `tui` 的可原生编译终端渲染器，包括 16 组件目录、immediate-mode 布局与焦点处理、`runTui` / `createTestTui` API、支持 JSONL patch 流式传输与会话状态机（发布说明在 dirty-tracking 处截断，完整内容以仓库 changelog 为准）。
- 全部 `@json-render/*` 包统一升至 0.24.0，根 changelog 与文档站 baseline 哈希同步更新。

**迁移注意事项（基于同日合入的 PR 推断）：**
- **MCP SDK v1 被彻底移除**（[#553](https://redirect.github.com/vercel-labs/json-render/pull/553)）：依赖 `@modelcontextprotocol/sdk@1.27.1` 及手工 `StdioServerTransport` 接线的代码需迁移至 SDK v2。
- **tasks 子路径重写**（[#551](https://redirect.github.com/vercel-labs/json-render/pull/551)）：基于协议修订版 `2026-07-28` SEP-2663 与 `@modelcontextprotocol/server@^2.4.0` 重写，原 `experimental/tasks` 运行时用法不再可用。
- **elicitation 迁移**（[#552](https://redirect.github.com/vercel-labs/json-render/pull/552)）：改用 SDK v2 原生 `inputRequired`，手工构建 MRTR payload 的代码可移除。
- 提示：Satori 安全升级（PR #547）**尚未合入**，若你的场景依赖 SVG 生成，请关注后续补丁版本。

---

## 3. 项目进展

今日合入/关闭 7 个 PR，围绕三条主线：

**A. MCP SDK v2 全面迁移（5 PR，lahfir）——单日完成整体切换**
| PR | 内容 |
|---|---|
| [#550](https://redirect.github.com/vercel-labs/json-render/pull/550) | MCP Apps server、hook 状态机与示例升级至 SDK v2，协议版本从 `2025-11-25` 前进 |
| [#551](https://redirect.github.com/vercel-labs/json-render/pull/551) | tasks 子路径迁移至 `2026-07-28` SEP-2663 |
| [#552](https://redirect.github.com/vercel-labs/json-render/pull/552) | elicitation 迁移至原生 `inputRequired`，按请求解析能力声明 |
| [#553](https://redirect.github.com/vercel-labs/json-render/pull/553) | events 子路径迁移，移除 v1 transport 与 connect monkeypatching |
| [#554](https://redirect.github.com/vercel-labs/json-render/pull/554) | MCP README、API 文档、baseline fixture 与 skill 文档同步更新 |

**B. 核心健壮性修复**
- [#548](https://redirect.github.com/vercel-labs/json-render/pull/548)（Railly）：`$template` 插值增加单串与累计字符预算，封堵链式 `setState` 动作（core 的 `props.ts`/`actions.ts` 与 tui 的 `machine.ts`）导致的无上限文本展开。

**C. 发布工程**
- [#549](https://redirect.github.com/vercel-labs/json-render/pull/549)（lahfir）：版本号、changelog、文档 baseline 全面就绪，支撑 v0.24.0 落地。

**进展评估：** 单日完成一个完整大版本（TUI 渲染器 + MCP v2 协议栈跟进 + 资源安全修复），并对三个存量 Issue 同步开出修复 PR。项目在"渲染目标多元化（Web→终端）"与"MCP 协议前沿对齐"两条战略线上同时推进，节奏健康、交付密度高。

---

## 4. 社区热点

> 注：本期所有 Issue/PR 评论数均为 0，热点以今日修复响应活动衡量。

1. **[Issue #326](https://redirect.github.com/vercel-labs/json-render/issues/326) — RFC 6902 畸形索引问题**（simonyang08，2026-08-21 创建）：悬置 **110 天**后今日被修复 PR [#557](https://redirect.github.com/vercel-labs/json-render/pull/557) 响应。诉求：路径 API 应严格校验，而非静默容忍错误输入。
2. **[Issue #355](https://redirect.github.com/vercel-labs/json-render/issues/355) — shadcn Grid/Stack 移动端响应式缺陷**（hamzaPixl，2026-09-23 创建）：悬置 **77 天**后今日被修复 PR [#558](https://redirect.github.com/vercel-labs/json-render/pull/558) 响应。诉求：移动端/窄容器场景的基础布局可用性。
3. **[Issue #508](https://redirect.github.com/vercel-labs/json-render/issues/508) — Skill 编写规范审计**（peterostrander2，2026-11-25 创建）：今日被 PR [#556](https://redirect.github.com/vercel-labs/json-render/pull/556) 响应。诉求：skill 指引需补齐安装步骤与鉴权配置，符合 Anthropic Agent Skills 最佳实践。
4. **[PR #547](https://redirect.github.com/vercel-labs/json-render/pull/547) — Satori 依赖安全升级**（外部贡献者 nabo-prog）：自动化的漏洞修复 PR，等待维护者审核。

**诉求分析：** 今日社区动态高度聚焦于三类问题——路径 API 正确性（RFC 6902/6901）、移动端渲染体验、面向 Agent 的 Skill 文档可用性，均与项目"为 AI 智能体提供结构化 UI 渲染"的核心定位直接相关。同时需注意：三个社区报告的问题平均等待 67 天才获修复响应，Issue 分诊存在明显滞后，虽最终闭环，但响应时效是社区体验的短板。

---

## 5. Bug 与稳定性

按严重程度排列（无崩溃/回归类报告）：

| 严重度 | 问题 | 描述 | 修复状态 |
|---|---|---|---|
| **高** | 依赖安全漏洞：Satori SVG 转义缺陷 | Satori 0.0.27–<0.33.5 未正确转义输出值，crafted 值可被解释为 SVG 标记（注入风险） | **fix PR 待审**：[#547](https://redirect.github.com/vercel-labs/json-render/pull/547) |
| **高** | RFC 6902 数组索引校验缺失 | `getByPath`/`setByPath`/`addByPath`/`removeByPath` 接受 `"1foo"`、`"01"`、`"1.5"`、`"-1"` 等畸形索引，可致静默错误写入（Issue [#326](https://redirect.github.com/vercel-labs/json-render/issues/326)） | **fix PR 待审**：[#557](https://redirect.github.com/vercel-labs/json-render/pull/557)（严格 `^[1-9]\d*$` 校验） |
| **中** | JSON Pointer 转义缺失 | `flattenToPointers` 未按 RFC 6901 将 `~`/`/` 转义为 `~0`/`~1`，特殊字符 key 可致指针冲突 | **fix PR 待审**：[#546](https://redirect.github.com/vercel-labs/json-render/pull/546)（外部贡献者 CJstate） |
| **中** | shadcn Grid/Stack 移动端布局缺陷 | 固定 `grid-cols-N` 且无 `min-w-0`，~390px 视口下卡片挤压/横向溢出（Issue [#355](https://redirect.github.com/vercel-labs/json-render/issues/355)） | **fix PR 待审**：[#558](https://redirect.github.com/vercel-labs/json-render/pull/558) |
| **中** | 模板展开无上限 | `$template` 插值无字符预算，链式 `setState` 可致资源耗尽 | **已合**：[#548](https://redirect.github.com/vercel-labs/json-render/pull/548)（含于 v0.24.0） |

**稳定性小结：** 今日无新报崩溃或回归；问题集中在"宽容输入导致的静默错误行为"与资源边界类缺陷，且 #546/#557 与 tui 状态机的 #548 共同指向同一主题——项目正在系统性地收紧路径处理与文本展开的健壮性边界。

---

## 6. 功能请求与路线图信号

- **TUI 生态扩张信号（强）**：v0.24.0 落地终端渲染器（16 组件、immediate-mode、JSONL patch 流、会话状态机），表明 JSON UI 的渲染目标正从 Web/shadcn 向终端场景延伸；`createTestTui` 的出现预示 TUI 测试工具链是下一步方向。
- **MCP 协议前沿跟进（强）**：5 个迁移 PR 使项目对齐协议修订版 `2026-07-28`（SEP-2663 tasks、原生 elicitation `inputRequired`、per-request 能力解析），明确保持 MCP 生态第一梯队的策略，且已同步更新 skill 与文档。
- **Skill 规范化（中）**：Issue [#508](https://redirect.github.com/vercel-labs/json-render/issues/508) 的审计建议（补 `npm install` 步骤、`AI_GATEWAY_API_KEY` 文档、`evals/evals.json` 基线套件）已由 PR [#556](https://redirect.github.com/vercel-labs/json-render/pull/556) 落实，大概率随下一版本发布。
- **路径 API 严格化（潜在破坏性变更信号）**：#557 与 #546 两个 RFC 合规 PR 连续出现，提示维护者可能计划对 JSON Pointer/Path 层做系统性收紧——依赖此前"碰巧能跑"的畸形路径的用户代码可能在未来版本遇到报错，建议提前自查。
- 本期数据中**无显式新功能请求 Issue**，功能演进完全由维护者 PR 驱动，社区需求信号主要通过 Bug 报告间接表达。

---

## 7. 用户反馈摘要

> 注：本期 3 条 Issue 评论数均为 0，以下提炼自 Issue 正文与 PR 描述，样本量有限。

**痛点：**
- **移动端体验受损**（#355）：`@json-render/shadcn` 0.21.0 在 ~390px 宽度下卡片被挤压、宽子元素（表格等）引发横向溢出——窄容器/嵌入式场景用户的基本可用性问题。
- **"宽容 API"的调试成本**（#326）：用户实测 `"/items/1foo"` 静默返回 `"b"`、`"/items/01"` 写入 index 1——错误输入不报错反而产生静默错位，隐蔽性高，属于最难排查的一类问题。
- **Skill 文档实操断点**（#508）：审计指出 skill 缺少包安装命令、网关鉴权环境变量说明等，说明有用户按 skill 指引实操时卡在环境搭建环节。
- **供应链安全压力**（#547）：外部贡献者主动提交 Satori 漏洞升级，反映生产环境用户对依赖安全的持续关注。

**满意点：**
- 修复 PR 质量高：#557/#558/#556 均附带清晰的问题复现、根因分析与变更清单。
- 两个外部安全/正确性补丁（#547、#546）说明项目有真实的第三方使用基础与贡献意愿。

---

## 8. 待处理积压

提醒维护者优先关注：

1. **[PR #547 — Satori 安全升级](https://redirect.github.com/vercel-labs/json-render/pull/547)**：安全类依赖更新且未包含在 v0.24.0 中，建议加急评审，必要时随 0.24.x 补丁尽快发布。
2. **[Issue #326](https://redirect.github.com/vercel-labs/json-render/issues/326)（悬置 110 天，0 评论）**：修复 PR [#557](https://redirect.github.com/vercel-labs/json-render/pull/557) 已就绪，建议优先评审合并。
3. **[Issue #355](https://redirect.github.com/vercel-labs/json-render/issues/355)（悬置 77 天，0 评论）**：修复 PR [#558](https://redirect.github.com/vercel-labs/json-render/pull/558) 已就绪，涉及移动端口碑，建议尽快合入。
4. **[PR #546 — JSON Pointer 转义](https://redirect.github.com/vercel-labs/json-render/pull/546)（外部贡献）**：与 #557 同属路径正确性主题，建议两者**一并评审**，避免出现两套不兼容的转义/校验逻辑。
5. **[Issue #508](https://redirect.github.com/vercel-labs/json-render/issues/508)（悬置 14 天）**：修复 PR [#556](https://redirect.github.com/vercel-labs/json-render/pull/556) 已就绪，涉及 Agent Skills 用户上手体验。

**积压健康度评估：** 本期无超过 4 个月且完全无响应的 Issue，且全部存量问题在今日获得响应动作，整体积压可控。当前主要风险集中在**5 个待合并 PR 的评审速度**（尤其安全类 #547）以及 Issue 首次响应周期偏长（平均约 67 天）两点上。

---

*本报告基于 2026-12-09 过去 24 小时的 GitHub 活动数据自动生成，评论数、反应数为生成时点快照。*

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目动态日报

**日期**：2026-12-09
**仓库**：[CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 一、今日速览

CopilotKit 今日保持高活跃度：过去 24 小时 PR 更新 47 条（待合并 30 条，已合并/关闭 17 条），Issue 更新 4 条（新开/活跃 2 条，关闭 2 条），并发布了包含安全修复的 **v1.92.0**。当前工作重心清晰呈三条线：一是 [@​tylerslaton](https://github.com/tylerslaton) 主导的大规模文档体系重构（9+ PR 堆叠栈，覆盖 1,028 个页面的全站审计）；二是 Svelte 移植版（`@copilotkit/svelte` 0.1.x）的稳定性收尾，今日两条社区修复 PR 均指向 Svelte；三是 CI/基础设施问题的当日闭环（.NET 兼容性从报告到修复仅 1 天）。Bug 响应速度快（同日报告、同日出修复 PR），社区贡献者活跃，项目健康度良好。

---

## 二、版本发布

### v1.92.0（[Release 链接](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.92.0)）

- **安全修复**：修复带凭证 CORS（credentialed CORS）处理的重要安全漏洞
- **可靠性修复**：runtime 与 React 包的多项可靠性与布局修复
- **官方立场**：建议所有用户升级

⚠️ **破坏性变更**：
- **带凭证的 CORS 现在要求显式指定 origin**（[#8493](https://redirect.github.com/CopilotKit/CopilotKit/issues/8493)）。此前相关配置约束更宽松（完整 changelog 在 release 页被截断，建议升级前查阅全文）。

**迁移注意事项**：使用 credentialed CORS 的自托管部署在升级后需显式声明允许的 origin，否则跨域请求可能被拒绝。属于**安全收紧型**破坏性变更，不配置即 fail，建议升级前先审查现有 CORS 配置。

---

## 三、项目进展

今日 17 条 PR 合并/关闭（明细数据中可见以下重点），整体推进：

- **.NET 兼容性闭环**：[#8712](https://redirect.github.com/CopilotKit/CopilotKit/pull/8712)（已关闭）修复 [#8711](https://redirect.github.com/CopilotKit/CopilotKit/issues/8711)——Agent Framework latest lane 现在在 .NET 10 上编译通过，native tool 测试恢复正常，main 分支 CI 转绿。
- **Cloudflare Agents 集成正式发布**：[#8587](https://redirect.github.com/CopilotKit/CopilotKit/pull/8587)（已关闭）将 `cloudflare-agents` 从 `docs_mode: hidden` 转为 `generated`，docs.copilotkit.ai 获得完整的 quickstart、landing、feature 页面与框架选择器入口。配套的 Interrupt 审批重构 [#8588](https://redirect.github.com/CopilotKit/CopilotKit/pull/8588) 已解锁，待合并。
- **v2 聊天显示问题关闭**：[#8674](https://redirect.github.com/CopilotKit/CopilotKit/issues/8674)（已关闭）——自定义渲染的 tool call 被计为 "work" 并折叠前文的问题已解决（时间线上与 v1.92.0 的 React 布局修复吻合，但未明确关联）。
- **文档大栈持续推进**：搜索排序（[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)）、SEO（[#8433](https://redirect.github.com/CopilotKit/CopilotKit/pull/8433)）、Ask AI 安全加固（[#8434](https://redirect.github.com/CopilotKit/CopilotKit/pull/8434)）、Agent Markdown（[#8435](https://redirect.github.com/CopilotKit/CopilotKit/pull/8435)）等今日均有更新，等待 review。

**整体评估**：本周期最大投入在文档工程（内容审计 + 代码示例验证 + 行文统一，覆盖全站 1,028 页），属于一次全站级重构；同时集成矩阵持续扩大（Cloudflare 正式入列）、Svelte 支持进入打磨期。

---

## 四、社区热点

> 注：PR 评论数数据缺失，以下按更新活跃度与内容权重排序。

- **[#8728](https://redirect.github.com/CopilotKit/CopilotKit/issues/8728) Svelte 消息 id 重复导致聊天空白** —— 今日新开，同日即出现修复 PR [#8731](https://redirect.github.com/CopilotKit/CopilotKit/pull/8731)（@​daierenao）。值得注意：报告者 @​abhiramshaji-cyber 本身就是多个 Svelte 修复 PR 的作者，社区成员已从用户转化为活跃贡献者。核心诉求是 Svelte 版与 React/Vue 的**行为一致性**（React/Vue 静默去重，Svelte 直接崩溃）。
- **[#8724](https://redirect.github.com/CopilotKit/CopilotKit/issues/8724) Renovate 配置错误** —— 自动化警报：`renovate.json` 中 `packageRules[0].matchManagers` 设置无效，**Renovate 已停止创建所有依赖更新 PR** 直至修复。这是需要维护者立即处理的基础设施事项。
- **文档大栈系列 PR**（[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)–[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)）—— 单人推动的堆叠式重构，今日全部有更新，是本周期最集中的工程活动。
- **[#8703](https://redirect.github.com/CopilotKit/CopilotKit/pull/8703) Omnara staging 探针门禁（PNI-771）** —— 集成边界认证与 fixture 体系建设，反映对集成测试可靠性的持续投入。

---

## 五、Bug 与稳定性

按严重程度排列：

| 严重度 | 问题 | 状态 | 修复情况 |
|---|---|---|---|
| 🔴 高 | [#8728](https://redirect.github.com/CopilotKit/CopilotKit/issues/8728)：Svelte 聊天因重复消息 id 抛出 `each_key_duplicate` 整体空白 | OPEN | ✅ 修复 PR [#8731](https://redirect.github.com/CopilotKit/CopilotKit/pull/8731) 同日提交 |
| 🔴 高（安全） | Ask AI 守卫绕过：单路由模式下 `body` 为 JSON 字符串时绕过检查（见 [#8434](https://redirect.github.com/CopilotKit/CopilotKit/pull/8434) 描述） | 修复中 | PR #8434 待合并（同时包含成本上限） |
| 🟡 中（基础设施） | [#8724](https://redirect.github.com/CopilotKit/CopilotKit/issues/8724)：Renovate 配置无效，依赖更新 PR 全部暂停 | OPEN | ⚠️ 暂无修复 PR，需维护者介入 |
| 🟡 中 | [#8711](https://redirect.github.com/CopilotKit/CopilotKit/issues/8711)：main 分支 .NET Agent Framework latest CI 失败 | ✅ 已关闭 | 修复于 [#8712](https://redirect.github.com/CopilotKit/CopilotKit/pull/8712) |
| 🟡 中 | [#8674](https://redirect.github.com/CopilotKit/CopilotKit/issues/8674)：v2 turn 显示将自定义渲染的 tool call 计为 work 并折叠答案文本 | ✅ 已关闭 | — |

**附加**：[#8729](https://redirect.github.com/CopilotKit/CopilotKit/pull/8729) 修复 Svelte 拖拽选中文本误触发文件拖放区并丢弃文本的问题（#8681 的 Svelte 半，Angular 侧在 #8685）。

**亮点**：今日两条高严重度问题的生命周期均在 24 小时内——#8711 从报告到关闭一天，#8728 从报告到修复 PR 同日完成。唯一无修复路径的是 Renovate 配置问题。

---

## 六、功能请求与路线图信号

今日数据中没有显式功能请求 Issue，但 PR 流向透露清晰信号：

- **Svelte 正式化**：[#8731](https://redirect.github.com/CopilotKit/CopilotKit/pull/8731)、[#8729](https://redirect.github.com/CopilotKit/CopilotKit/pull/8729) 密集修复 0.1.x 版本，目标是与 react-core/vue 的消息去重、拖放行为完全对齐——**下一版本大概率包含 Svelte 稳定性补丁集**。
- **Cloudflare Agents 成熟**：文档发布（[#8587](https://redirect.github.com/CopilotKit/CopilotKit/pull/8587)）+ 依赖 `@agui/cloudflare-agents` 0.2.0 的 `approvalValues` 审批模式（[#8588](https://redirect.github.com/CopilotKit/CopilotKit/pull/8588)），Interrupt 审批演化为"携带选定值审批"。
- **多框架文档矩阵**：[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) 为每个前端 × agent 框架组合提供独立 quickstart，明确支持矩阵为 React/Vue/Angular/React Native × 多 agent 框架。
- **面向 AI Agent 的文档交付**：[#8435](https://redirect.github.com/CopilotKit/CopilotKit/pull/8435) 优化 `.md` URL、`llms-full.txt`、MCP `get_page`——为 AI agent 消费文档做专门优化，与项目定位形成闭环。
- **.NET 10 持续投资**：[#8712](https://redirect.github.com/CopilotKit/CopilotKit/pull/8712) 将 latest lane 固定为持续验证最新稳定版 Agent Framework。
- **公开端点运营收紧**：[#8434](https://redirect.github.com/CopilotKit/CopilotKit/pull/8434) 关闭 Ask AI 守卫绕过并绑定成本，表明托管服务在安全与成本上同步收紧。

---

## 七、用户反馈摘要

- **正面反馈**：Svelte 移植广受期待——[#8728](https://redirect.github.com/CopilotKit/CopilotKit/issues/8728) 报告者开篇即致谢："First, thanks for the Svelte port. It's been really nice to see it land as `@copilotkit/svelte` 0.1.x"。
- **痛点——文档可用性**：文档大栈的规模侧面反映长期积累的问题：搜索 "human in the loop" 不返回 HITL 页面、24 个页面标题同为 "Quickstart"、部分 quickstart 第 1 步即失败、代码示例与用户实际安装的包版本不匹配（对 2,704 个代码块的验证发现不兼容项）。[#8468](https://redirect.github.com/CopilotKit/CopilotKit/pull/8468) 逐页跟随 431 个页面的端到端验证，说明官方已承认并系统性修复这一痛点。
- **痛点——框架行为不一致**：[#8728](https://redirect.github.com/CopilotKit/CopilotKit/issues/8728) 显示同一 Bug 在 React/Vue 表现为"静默合并"、在 Svelte 表现为"崩溃"，用户对跨框架迁移的一致性有明确预期。
- **协作文化**：PR 作者普遍点名感谢 bug 报告者（[#8730](https://redirect.github.com/CopilotKit/CopilotKit/pull/8730) 感谢 #8684 的根因分析、[#8729](https://redirect.github.com/CopilotKit/CopilotKit/pull/8729) 感谢 #8685）——高质量 issue 报告能直接转化为修复，社区反馈闭环运转良好。

---

## 八、待处理积压

- ⚠️ **[#8724](https://redirect.github.com/CopilotKit/CopilotKit/issues/8724) Renovate 配置错误**（今日新开）：所有依赖更新 PR 已暂停，影响面将随时间扩大，**建议维护者最优先处理**。
- **[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) Python quickstart 安全加固**（2026-11-10 开启，约 30 天）：包含 fail-closed 的 `authorization_scope_resolver` 示例等安全最佳实践，涉及安全内容不宜长期搁置。
- **文档大栈（9+ PRs）**：[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) 系列自 11-17 开启已约 3 周，[#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) 明确标注 "do not merge"（仅预览用）。堆叠式 review 负担重，建议分批合入避免冲突积累。
- **[#8588](https://redirect.github.com/CopilotKit/CopilotKit/pull/8588) Cloudflare interrupt 重构**：前置依赖 #8587 已关闭，现已解锁，可安排合并。

---

*数据来源：GitHub API 快照（过去 24 小时）。PR 评论数字段缺失，热点排序基于更新活跃度与内容权重。*

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*