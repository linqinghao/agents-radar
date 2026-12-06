# 生成式 UI 生态日报 2026-12-06

> Issues: 28 | PRs: 45 | 覆盖项目: 4 个 | 生成时间: 2026-12-06 06:31 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告

**数据窗口**：2026-12-06（过去 24 小时）｜ **覆盖项目**：a2ui、OpenUI、json-render、CopilotKit

---

## 一、生态全景

生成式 UI 赛道当日整体处于「高投入、零发版」的能力积累期：四个头部项目合计产生 **73 条 Issue/PR 更新（28 条 Issue + 45 条 PR）、34 个待合并 PR**，但无一发布新版本，main 分支能力普遍领先已发布版本。技术主线正从 Web/React 单端渲染转向「**统一运行时 + 多平台渲染矩阵**」——Swift、Kotlin/Compose、Delphi VCL、.NET 乃至终端 TUI 均在本窗口出现实质动作，其中 OpenUI 的 SwiftUI 渲染器合入 main 是当日唯一里程碑级落地。与此同时，Agent 协议层（MCP / A2A / AG-UI）成为各项目 UI 集成的主战场，json-render 单日押注三个 MCP 标准子路径尤为激进。社区协作模式明显升级——「Issue + 完整修复 PR」成对提交在四个项目中同时出现，外部贡献达到生产级质量，项目瓶颈已从需求获取整体转向 **review 与 triage 带宽**。安全、数据安全、长会话性能、错误语义等「从 demo 到生产」的工程化补课，是跨项目的共同主题。

---

## 二、各项目活跃度对比

| 项目 | Issue 更新 | 新开 Issue | Issue 关闭 | PR 更新 | 待合并 | 合并/关闭 | Release | 事件总量 | 当日形态 |
|---|---|---|---|---|---|---|---|---|---|
| **OpenUI** | 8 | 6 | 2 | 17 | 11 | 6 | 0（1.3.0 在途） | **25** | ✅ 唯一健康闭环 |
| **CopilotKit** | 10 | 10 | 0 | 14 | 12 | 2 | 0 | 24 | ⚠️ 输入强、输出弱 |
| **json-render** | 2 | 1（活跃） | 1 | 11 | 8 | 3 | 0 | 13 | ⚠️ 单人批量垂直推进 |
| **a2ui** | 8 | 7 | 0 | 3 | 3 | 0 | 0 | 11 | ⚠️ 高输入、零落地 |

**结构性观察**：

- **闭环能力严重分化**：全生态当日关闭 14 条（3 Issue + 11 PR），其中 OpenUI 独占 8 条（含悬置 8 个月的 #393 原生 Swift 需求兑现）；Issue 层面新增/活跃 24 条 vs 关闭 3 条，**输入输出比约 8:1**。
- **贡献集中度差异**：json-render 的 7/11 条 PR、CopilotKit 当日核心攻坚（7 Bug + 7 Fix）均来自单一贡献者；OpenUI 与 a2ui 贡献来源分散（各 5 人以上），生态抗风险结构更均衡。
- **两个隐含发版窗口**：OpenUI 的 Changesets 版本 PR #1818 就绪（合并即自动发布 1.3.0）；json-render main 已积压约 11 个 PR 体量的未发版变更。

---

## 三、共同关注的功能方向

**① 多平台 / 原生渲染器矩阵（四个项目全部涉及）**
- OpenUI：SwiftUI 渲染器 #1798 合入（首个 JS/TS 之外原生渲染器）；Kotlin/Compose #1799 + 组件库 #1825 在途。
- a2ui：Delphi & C++Builder VCL 渲染器（#4624）、.NET 8–11 SDK（#4510）处于审阅队列；Swift 修复 #4618 待合并。
- json-render：0→1 构建终端渲染包 `@json-render/tui`（#526–#528、#533 四件套），直指 agent CLI 场景。
- CopilotKit：A2UI surface 重挂载修复 #8666，体现对多端渲染产物在聊天容器内的消费打磨。

**② 流式体验（streaming-first）**
- a2ui 三条 FR 互为印证：#4627（`root` 后置 → 流式首屏空白直到流结束）、#4622（官方示例引导模型写出**不可流式**的 inline components）、#4621（提示词未教 surface 增量更新）。
- CopilotKit #8662：流式回复期间钉底跳动/闪烁，直接破坏「边流边读」核心场景（高优先级，已有修复 PR #8669）。
- json-render TUI 示例内置流式 patch；OpenUI swift-lang 能力面对齐包含流式渲染。

**③ Agent 协议集成（MCP / A2A / AG-UI）**
- json-render 押注最深：单日提交 MCP tasks / elicitation / events 三个子路径（#530–#532），跟进 SEP-2322/SEP-3415，明确卡位「MCP 原生 UI 层」；#393 同时暴露 MCP 工具 schema 集成的「最后一公里」问题。
- OpenUI：转向自有 agent skill + LLM 友好文档（#1792）；Cloud reliability 页面（Monitor/Autofix/Debug）显露平台化野心。
- a2ui：VCL 渲染器支持 A2A 1.0/0.3 双传输，保持协议中立。
- CopilotKit：AG-UI + FastAPI + LangGraph 认证 starter（#7971，已等 43 天）反映协议侧文档空白。

**④ 错误语义与可调试性**
- a2ui 构成最完整画像：#4619（截断静默通过）、#4623（一切错误归 `EXECUTION_ERROR`）、#4626（报错指向无关位置）。
- json-render #393：MCP 路径校验失败被吞、无 `isError` 信号；CopilotKit #8674：v2 turn 折叠语义在自定义渲染器场景下歧义。

**⑤ 长会话 / 大数据量下的性能与健壮性**
- CopilotKit 7 条 Bug 中 6 条集中于虚拟化路径（>50 条消息触发，单步滚动 200ms 量级开销）。
- a2ui #2420：无界索引导致序列化数据放大（P2，已积压 **101 天**）；OpenUI #1820/#1821：JSON 往返保真与查询去重语义。

---

## 四、差异化定位分析

| 维度 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| **核心定位** | 语言无关的 UI 消息协议 + 社区渲染器生态 | 全栈平台：统一运行时 + 多框架 + 原生 SDK + Cloud | 声明式 JSON schema 渲染，卡位 MCP 原生 UI 层 | React 可嵌入 Copilot 组件库 + agent 运行时 |
| **技术路线** | 规范先行，渲染器由各语言社区实现 | lang-core 框架中立运行时 + 薄视图层 + 原生 SDK | schema/条件/指令表达力 + 多渲染目标 | React 组件树 + 虚拟化 + HITL 交互 |
| **目标用户** | 跨语言/平台集成 agent UI 的团队 | 多框架前端团队、原生 App 团队、企业生产部署 | MCP 工具链集成方、终端/CLI agent 开发者 | 在现有 React 应用中嵌入 AI 的产品团队 |
| **当日重心** | 需求定义（7 FR）+ 生态目录扩充 | 架构里程碑（Swift 合入 + 1.3.0 列车） | 新能力垂直切片（TUI + MCP 标准能力） | 组件级 UX 硬化（长会话滚动/布局/键盘） |
| **成熟度阶段** | 规范扩散期 | 架构跨越期（1.3.0 在即） | 能力扩张期 | 生产打磨期（v2） |
| **主要风险** | triage 带宽、101 天 P2 bug 无 fix | 11 个堆叠 PR 的 review 瓶颈 | 单人主导 + 发版节奏滞后 | Issue 零关闭 + 垃圾信息混入 |

**本质差异是对「控制点」的不同押注**：a2ui 押注协议层（定义消息契约即定义生态）、OpenUI 押注平台层（运行时 + 云）、json-render 押注协议兼容位（MCP）、CopilotKit 押注应用层（最终用户交互组件）。值得注意的是层间已出现交叉消费——CopilotKit 在聊天容器内打磨 A2UI surface、Nuxt UI GenUI 主动申请以 OpenUI Lang 为渲染契约（#1824）——**「协议规范」与「框架实现」正在明确分层**。

---

## 五、社区热度与成熟度

**热度排序（按事件量）**：OpenUI（25）> CopilotKit（24）> json-render（13）> a2ui（11），但热度结构差异大于数量差异：

- **OpenUI —— 当日唯一「健康闭环」社区**：无效报告当日关闭、玩笑 PR 主动清理、8 个月悬置需求正式兑现、Changesets 驱动的清晰发版节奏；外部贡献横跨安全、CLI、文档、生态收录。处于**高强度、高质量的快速迭代期**。
- **CopilotKit —— 规模大但吞吐失衡**：10 条新 Issue 零关闭、12 条 PR 待审；但反馈质量极高（带性能 profile、对标 Slack/Teams 的复现步骤），说明 v2 已进入严肃生产场景；同时出现规模化社区特有的噪音（2 条误投的 Shizuku 垃圾 Issue）。
- **json-render —— 单点强驱动**：7/11 条 PR 来自同一贡献者；外部社区（harold18m ×2、Railly ×1）曾交付实现 PR 但被统一实现折叠，存在协作损耗；阻断级 bug #393 悬置约 2 个月零回复。
- **a2ui —— 多元输入、零吞吐**：贡献者横跨 Delphi/.NET/Swift/深度用户，反馈质量极高（精确行号引用、量化测量），但 0 关闭、0 合并、8/8 Issue 待 triage，**维护带宽是最突出短板**。

**成熟度光谱**（工程打磨深度）：CopilotKit（组件精细化、HITL、企业场景）> OpenUI（发版纪律、安全治理）> json-render（表达力成熟但发版滞后）> a2ui（规范完整但落地滞后）。

---

## 六、值得关注的趋势信号

**① 渲染目标从浏览器扩散至全端，「JSON/协议作为 UI 契约」成为共识架构。**
单日证据链覆盖 Swift、Kotlin/Compose、Delphi VCL、.NET、终端 TUI 五个方向。*参考价值：选型时「目标平台渲染器覆盖度」的权重应高于「Web 组件丰富度」，缺失平台意味着自建渲染器的工程投入。*

**② Agent 协议是 UI 层下一个主战场，且尚未收敛。**
json-render 押注 MCP 标准能力、a2ui 坚持 A2A 多传输、CopilotKit 走 AG-UI。*参考价值：UI 层选型需评估协议锁定风险——协议中立（a2ui）与生态位卡位（json-render）是两种对冲策略。*

**③ 「可流式」正成为输出契约的一部分，文档工程 = 提示词工程。**
a2ui #4627/#4622 证明：官方示例若不约束输出形状，模型会写出流式渲染形同虚设的结构；OpenUI 同日把文档重心转向 agent skill 与 LLM 友好文档。*参考价值：生成式 UI 的文档读者已从人类扩展为模型，这将成为各项目质量的分水岭。*

**④ 全行业进入「demo → production」补课期。**
共性缺口高度一致：鉴权（OpenUI #1827 演示级鉴权带入生产）、破坏性操作（#1758 CLI 误删 `.git`）、长列表性能（CopilotKit 虚拟化）、错误可观测性（a2ui 三连报）。*参考价值：生产落地前应针对性审计这四个维度。*

**⑤ 协作范式转向「Issue + Fix 成对贡献」，瓶颈位移至 review 带宽。**
四个项目同日均有自带完整修复的外部贡献者，但合计 34 个待合并 PR、零发版；反面信号同样清晰——社区实现被折叠、生态 PR 等待 4–43 天不等。*参考价值：对贡献者，带复现 + 修复是最短采纳路径；对使用者，应把 review 响应时效与发版节奏纳入项目健康度评估，而非仅看 star 数。*

**⑥ main 与 npm 的能力剪刀差在扩大。**
json-render core 现行 0.20 落后 main 约 11 个 PR 体量；OpenUI 1.3.0 全部能力在未合并 PR 中。*参考价值：评估时须区分「已发布能力」与「在途能力」——多个正确性 bug（#1820、#4619）正是在 main 上被重度用户报告的。*

**选型速查（基于当日快照）**：React 内嵌聊天/HITL → CopilotKit（建议等 7-PR 修复栈合入后再上长会话生产）；多框架/原生多平台 → OpenUI（等 1.3.0 发版窗口）；MCP 工具链与终端 agent → json-render（注意发版滞后）；跨语言渲染生态/协议中立 → a2ui（需较强自助排障能力）。

**整体判断**：生成式 UI 已过「能不能渲染」的验证期，进入「渲染到哪、如何流式、如何生产化」的深水区。当日数据表明各项目**能力供给充足，真正的竞争变量是工程吞吐（review/发版）与生态响应速度**。

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报

**日期：2026-12-06 ｜ 数据窗口：过去 24 小时 ｜ 数据来源：GitHub（a2ui-project/a2ui）**

| 指标 | 数值 | 备注 |
|---|---|---|
| Issue 更新 | 8 条 | 新开 7 / 旧 Issue 复活 1（#2420）/ 关闭 0 |
| PR 更新 | 3 条 | 待合并 3 / 合并·关闭 0 |
| 版本发布 | 0 个 | 近期亦无 Release 记录 |
| 活跃贡献者 | 5 人 | polina-c、mogera551、dion-yvr、bolorundurowb、barrettj |
| Triage 状态 | 8/8 Issue、2/3 PR 处于 needs-triage | 待分类积压明显 |

---

## 1. 今日速览

a2ui 今日呈现「高输入、零落地」格局：过去 24 小时 8 条 Issue 活跃、3 条 PR 待合并，但无 Issue 关闭、无 PR 合并、无新版本发布。两条主线值得注意：其一，积压 101 天的 P2 Bug [#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420)（web_core DataModel 无界索引导致序列化数据放大）今日重新活跃，是本轮评论数最多的条目；其二，贡献者 mogera551 单日集中提交 7 条高质量 Feature Request，全部指向 Express / Direct JSON 的流式渲染、提示词规范与错误诊断。生态侧，Delphi & C++Builder VCL 渲染器与 .NET SDK 两个社区目录收录 PR 正在审阅队列中。整体活跃度中等偏高、贡献者来源多元（5 人），但需求流入速度显著快于处理速度，triage 与 review 带宽是当前最突出的健康度短板。

## 2. 版本发布

今日无新版本发布（数据窗口内 Release 数为 0），无迁移或破坏性变更事项。

## 3. 项目进展

今日 **0 个 PR 合并、0 个 Issue 关闭**，代码主线无落地变更；以合并量计，今日推进为 0。当前「待落地增量」由 3 个待合并 PR 构成：

- **[#4618](https://redirect.github.com/a2ui-project/a2ui/pull/4618) fix(swift): 以原子重命名方式发布生成的 schema**（12-05 提交）— 今日唯一代码级修复。问题：schema 生成器在构建工具插件沙箱内，经 Foundation 走受保护临时文件做原子写入时会挂起；直接写入则可能让读者观察到不完整文件。方案：先写 UTF-8 字节到目标目录下的唯一临时文件，再原子重命名。合并后可同时消除「构建卡死」与「读到半成品 schema」两类症状。
- **[#4624](https://redirect.github.com/a2ui-project/a2ui/pull/4624) docs(ecosystem): 收录 Delphi & C++Builder Windows VCL v1.0 渲染器**（12-05 提交，今日有更新）— 将一个原生 Windows VCL（Win64 / Win32 / Win64x）渲染器（面向 Embarcadero RAD Studio，Delphi 13 与 C++Builder Clang 20，支持 A2UI v1.0 及 A2A 1.0/0.3 双传输）加入社区渲染器目录。
- **[#4510](https://redirect.github.com/a2ui-project/a2ui/pull/4510) docs: 社区目录收录 A2UI for .NET**（12-02 提交，已等待 4 天）— MIT 协议、面向 .NET 8 的 SDK，`A2UI.Core` 读取并校验 v1.0 消息、管理 surface，包消费者在 .NET 8–11 上经过测试。

整体判断：队列中 1 个修复 + 2 个文档 PR 均为低风险变更，维护者完成审阅后可快速清空；但今日零合并意味着问题定义（7 项新议题）与生态目录扩充是本日主要「储备」，而非实际代码推进。另需留意：[#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420) 今日再次活跃，或预示社区正在推动该老 Bug 的 triage 进展。

## 4. 社区热点

**① 热度第一：[#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420)（3 条评论，今日更新）**
- P2 Bug，2026-08-27 提出，是本窗口内唯一有评论互动、且唯一在 12-06 当天仍有更新的 Issue。
- 内容：web_core 的 `DataModel` 接受任意大的列表索引（如 `/items/999999999`）。写入因 JS 稀疏数组而廉价，代价延迟到数组转 JSON 时爆发；提交者 polina-c 对构建产物给出了量化测量（`set('/items/1000000...` 之后序列化数据模型被显著放大）。
- 诉求本质：客户端序列化数据模型的体积与内存可控性，属资源放大类健壮性问题。搁置 101 天后今日重获讨论，值得维护者跟进。

**② 数量最多：mogera551 的 7 条 Feature Request（[#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619)–[#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627)）**
- 单人单日 7 条，其中 [#4626](https://redirect.github.com/a2ui-project/a2ui/issues/4626) 已有 1 条评论。诉求画像清晰：一位深度使用 agent SDK + Express 渲染的开发者，在「流式体验、提示词规范、错误可观测性」三处系统性撞墙（详见第 6 节）。

**③ 生态侧：** [#4624](https://redirect.github.com/a2ui-project/a2ui/pull/4624)（Delphi VCL 渲染器收录）今日仍有更新，处于审阅讨论中。

## 5. Bug 与稳定性

今日无崩溃、回归或安全类新报告。按严重程度排列：

| 严重度 | 问题 | 状态 | 修复 PR |
|---|---|---|---|
| **P2（Bug）** | [#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420) DataModel 接受无界列表索引，JSON 序列化时客户端数据模型被放大 | OPEN / needs-triage / 已积压 101 天 | **暂无** |
| 中（构建稳定性） | [#4618](https://redirect.github.com/a2ui-project/a2ui/pull/4618)（PR）Swift schema 生成器在插件沙箱下原子写入挂起；读者可能观察到部分文件 | 修复已提交，**待合并** | 该 PR 本身即修复 |
| 低（正确性缺口，以 FEATURE 形式提出） | [#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619) 模型输出在 `<a2ui>` 块内被截断（如 `max_tokens` 触顶）时，Express 路径的 `parseResponse` 无任何信号；同一文本在流式与 Direct JSON 路径会抛 `PARSE_ERROR` | OPEN / needs-triage | 暂无 |

分析：
- **#2420 是当前唯一带优先级标签的 Bug，且尚无修复方案**。任何能向 DataModel 写入大索引路径的调用方（包括模型生成的路径写入）都可能触发序列化放大，建议优先评估索引上限或写入校验。
- **#4618 若合并**，是近期最直接的稳定性改进（消除 Swift 集成的间歇性构建卡死）。
- **#4619** 虽挂 FEATURE 标签，但「三条解析路径行为不一致 + 静默吞掉截断」会掩盖生成不完整的问题，建议与 #4623 一并纳入错误语义统一的议题处理。

## 6. 功能请求与路线图信号

今日 7 条 Feature Request（作者均为 mogera551，全部 needs-triage）可归纳为四条主线：

**A. 流式优先的提示词规范 —— 最可能进入下一版本**
- [#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627)：Express 提示词缺少语句顺序规则——流式回答若最后才定义 `root`，渲染器直到流结束才显示任何内容（源于 compiler.ts L952–L956 的流读取逻辑）。
- [#4621](https://redirect.github.com/a2ui-project/a2ui/issues/4621)：提示词未教模型如何更新已展示的 surface（`update=true` 或无 `root` 的 scope）。
- [#4622](https://redirect.github.com/a2ui-project/a2ui/issues/4622)：Direct JSON 的 prompt 与 Basic Catalog 示例引导模型写出 inline `createSurface.components`——恰是**不可流式**的形状。
- 判断：三条互相印证，共同指向「流式体验 + prompt 工程」。其中 #4622 仅需调整 prompt 与文档示例，落地成本最低、收益直接，**短期最易被采纳**。

**B. 错误诊断与语义 —— 可观测性主题**
- [#4623](https://redirect.github.com/a2ui-project/a2ui/issues/4623)：renderer function 实现抛出的一切错误都归为 `EXECUTION_ERROR`，要求允许实现方自选 error `code`。
- [#4626](https://redirect.github.com/a2ui-project/a2ui/issues/4626)：checks 列表混入无 `?` 的项时，报错指向 `weight` / 参数数量 / `@checks.0` 而非真实病因，要求错误信息点名原因。
- 判断：与 #4619 一起构成 agent 开发者排障体验的系统性短板，预计成为路线图中「可调试性」议题。

**C. 渲染器状态重建 —— 中期，涉及协议能力新增**
- [#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620)：为重连或晚加入的 renderer 提供可重建 `RendererState` 的消息调用（当前每会话一份 RendererState，晚到者无法追平已有 surface）。属新增协议 API，工程量较大，预计进入中期规划。

**生态信号（结合待合并 PR）**：[#4624](https://redirect.github.com/a2ui-project/a2ui/pull/4624)（Delphi/C++Builder）与 [#4510](https://redirect.github.com/a2ui-project/a2ui/pull/4510)（.NET 8–11）显示 renderer/SDK 生态正从 Swift/JS 向 RAD Studio、.NET 等平台扩散；叠加 #4620 的重连需求，多端 renderer 的运维能力（状态重建、错误语义、截断检测）大概率成为 v1.x 系列的持续需求来源。

## 7. 用户反馈摘要

**痛点（源自 Issue 描述与评论的真实使用场景）**
- **数据模型放大**（[#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420)）：一次廉价的 `set('/items/1000000...')` 写入，代价在 JSON 序列化时才爆发——用户关注客户端内存/带宽与潜在资源滥用风险。
- **流式首屏空白**（[#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627)）：模型最后才定义 `root` 时，用户面对空白直到流结束——直接侵蚀「流式 UI」这一核心卖点。
- **模型被官方示例带偏**（[#4622](https://redirect.github.com/a2ui-project/a2ui/issues/4622) / [#4621](https://redirect.github.com/a2ui-project/a2ui/issues/4621)）：模型照抄 Catalog 示例写出不可流式、不会增量更新的输出——prompt 与文档质量已成为实际使用效果的瓶颈。
- **调试黑盒**（[#4623](https://redirect.github.com/a2ui-project/a2ui/issues/4623) / [#4626](https://redirect.github.com/a2ui-project/a2ui/issues/4626) / [#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619)）：错误码一律 `EXECUTION_ERROR`、报错指向无关位置、截断静默通过——agent 开发者缺少可定位的信号。
- **晚加入无状态**（[#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620)）：会话中途接入的 renderer 拿不到已有 surface 的重建消息。

**满意 / 正面信号**
- 反馈质量极高：mogera551 的每条 Issue 均附精确代码行号引用（compiler.ts L952–L956）、README 引用与规范的 problem/solution 结构；polina-c 提供量化测量数据。这类反馈通常源自真实生产集成，是项目被认真使用的强信号。
- 生态贡献意愿强：三位外部贡献者分别在 Delphi（dion-yvr）、.NET（bolorundurowb）、Swift（barrettj）方向提交 PR，跨语言社区正主动填补平台空白。
- 本窗口内全部讨论均为建设性工程语气，无情绪化抱怨。

## 8. 待处理积压

按紧迫度排列，建议维护者优先关注：

1. **[#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420)（P2 Bug，已积压 101 天）**：2026-08-27 开启至今未完成 triage、无 fix PR，且今日仍在活跃。作为当前唯一带优先级标签的 Bug，建议尽快指派负责人并评估索引上限/写入校验方案。
2. **PR [#4510](https://redirect.github.com/a2ui-project/a2ui/pull/4510)（已等待 4 天）**：纯文档变更（社区目录收录 .NET SDK）、零风险，尽快审阅合并可避免挫伤新生态贡献者积极性。
3. **PR [#4618](https://redirect.github.com/a2ui-project/a2ui/pull/4618)、[#4624](https://redirect.github.com/a2ui-project/a2ui/pull/4624)（均 needs-triage）**：#4618 直接影响 Swift 构建稳定性，建议优先排入审阅队列；#4624 今日有更新，处于讨论中。
4. **7 条 needs-triage 的 Feature Request（#4619–#4627）**：单日集中涌入且质量高，建议批量 triage；至少对低成本高收益的 #4622（示例形状）与 #4627（语句顺序规则）给出接受/拒绝信号，向社区传递路线图意图。
5. **结构性风险提示**：本窗口 Issue 流入 8 / 关闭 0，PR 流入 3 / 合并 0，全部条目处于待 triage / 待审状态。单日数据不足以定性，但若该模式延续数日，open 队列将加速累积——建议检视维护者审阅带宽与 triage 响应时效。

---

*本报告基于 GitHub 公开数据（Issues / PRs / Releases）自动汇总生成，判断性内容均已标注推断依据；数据快照时点为 2026-12-06。*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目动态日报

**仓库**：[thesysdev/openui](https://github.com/thesysdev/openui) | **日期**：2026-12-06

| 指标 | 过去 24 小时 |
|---|---|
| Issues 更新 | 8 条（新开/活跃 6，关闭 2） |
| PRs 更新 | 17 条（待合并 11，已合并/关闭 6） |
| 新版本发布 | 0 个 |

---

## 1. 今日速览

过去 24 小时项目共产生 25 条 Issue/PR 更新，无新版本发布，整体活跃度处于**中高水平**。核心主线是"多平台渲染器架构"落地：SwiftUI 渲染器 [#1798](https://redirect.github.com/thesysdev/openui/pull/1798) 已合入 main，直接兑现了悬置 8 个多月的原生 Swift 需求 [#393](https://redirect.github.com/thesysdev/openui/issues/393)。社区侧出现两组"Issue + 修复 PR"当日配对提交（安全修复 [#1826](https://redirect.github.com/thesysdev/openui/pull/1826)、CLI 数据丢失修复 [#1759](https://redirect.github.com/thesysdev/openui/pull/1759)），外部贡献质量较高。Changesets 版本 PR [#1818](https://redirect.github.com/thesysdev/openui/pull/1818) 已就绪，叠加 11 个待合并 PR 构成完整发布队列，**1.3.0 发版在即**，当前瓶颈在于 review 带宽。

## 2. 版本发布

今日无新 Release（0 个）。但需关注：Changesets 自动开启的版本 PR [#1818](https://redirect.github.com/thesysdev/openui/pull/1818) 处于待合并状态，合并后将自动发布至 npm。结合 [#1814](https://redirect.github.com/thesysdev/openui/pull/1814) 的描述，该版本预计覆盖 web 包 1.3.0（lang-core 运行时 + 四大前端框架渲染器重构）与原生 SDK。

## 3. 项目进展

过去 24 小时共 6 个 PR 被合并/关闭（数据源未区分 merged 与 closed，以下结合上下文推断）：

- **[#1798](https://redirect.github.com/thesysdev/openui/pull/1798) feat(swift-lang): OpenUI renderer for SwiftUI** — 已确认合入 main（[#1811](https://redirect.github.com/thesysdev/openui/pull/1811) 描述及 [#393](https://redirect.github.com/thesysdev/openui/issues/393) 的关闭可佐证）。新增 `packages/swift-lang` 与根 `Package.swift`，支持 SwiftPM 从仓库 URL 直接安装，能力面对齐 react-lang 1.3（组件注册、流式渲染、actions/state/forms/tool queries）。这是项目**首个 JS/TS 之外的原生渲染器**，随之关闭的 [#393](https://redirect.github.com/thesysdev/openui/issues/393)（2026-03-25 提出，help wanted）等待了 8 个多月终获兑现。
- **[#1816](https://redirect.github.com/thesysdev/openui/pull/1816) OpenUI Cloud reliability 落地页** — 新增 `/cloud/reliability` 页面（Monitor / Autofix / Debug），当日开当日关，推断已合入。
- **[#1792](https://redirect.github.com/thesysdev/openui/pull/1792) 移除 Context7 文档指引** — 改为指向 OpenUI agent skill 与 LLM 友好文档，推断已合入。
- **[#1629](https://redirect.github.com/thesysdev/openui/pull/1629) 模板更新（bot）** — 11-12 的旧 PR 关闭，由新一轮 [#1819](https://redirect.github.com/thesysdev/openui/pull/1819) 接替。
- **[#1811](https://redirect.github.com/thesysdev/openui/pull/1811) intelligent-ui-swift** — SwiftUI 版 Intelligent UI 组件库，状态为已关闭；其依赖的 #1798 已合入，推测已合入或因重构暂闭，建议关注后续动态。
- **[#517](https://redirect.github.com/thesysdev/openui/pull/517) "迁移到汇编"玩笑 PR** — 悬置近 7 个月后清理关闭，维护者完成了积压清理。

**待合并的 11 个 PR 构成清晰的"1.3.0 发布列车"（堆叠式依赖）**：

- 基座：[#1800](https://redirect.github.com/thesysdev/openui/pull/1800) 为 lang-core 新增 `@openuidev/lang-core/runtime`（框架中立运行时：解析、Cloud bundle gate、`$state`、queries/mutations、action plans、表单与错误收集）。
- 依赖其上的框架渲染器重构：[#1801](https://redirect.github.com/thesysdev/openui/pull/1801) svelte-lang（Closes #1465）、[#1802](https://redirect.github.com/thesysdev/openui/pull/1802) vue-lang、[#1803](https://redirect.github.com/thesysdev/openui/pull/1803) angular-lang。
- 原生侧：[#1799](https://redirect.github.com/thesysdev/openui/pull/1799) kotlin-lang（Jetpack Compose 渲染器）+ [#1825](https://redirect.github.com/thesysdev/openui/pull/1825) intelligent-ui-kotlin（Compose 版组件库，今日仍在更新）。
- 收尾：[#1814](https://redirect.github.com/thesysdev/openui/pull/1814) 平台文档（明确标注"最后合并"）、[#1818](https://redirect.github.com/thesysdev/openui/pull/1818) 发版、[#1819](https://redirect.github.com/thesysdev/openui/pull/1819) 模板刷新。

**整体判断**：架构正从"React 优先"转向"lang-core 统一运行时 + 薄框架视图层 + 原生 SDK"，这是里程碑级的一步，项目单日推进幅度显著。

## 4. 社区热点

今日条目评论量普遍不高（0–2 条），热度主要体现在**重要性与响应速度**而非讨论量：

- **[#393 Native Swift Integration](https://redirect.github.com/thesysdev/openui/issues/393)（2 评论）** — 今日关闭的悬置最久需求。诉求：iOS/iPadOS/macOS 团队希望用 Swift 原生定义 OpenUI 组件库、生成 OpenUI Lang 提示词并解析渲染。由 #1798 落地，是社区长期诉求被正式回应的标志性事件。
- **[#1827](https://redirect.github.com/thesysdev/openui/issues/1827) + [#1826](https://redirect.github.com/thesysdev/openui/pull/1826) 安全配对（今日新报）** — saltcoffee 一天内提交 issue 与完整修复：openui-cloud 模板共享全局 `DEMO_USER_ID`、`ownsThread` 未校验 appId、Eve overlay 使用 `auth: none()`、`@OpenUrl` 未走 `safeOpenUrl`。诉求：演示级鉴权模式不应被原样带入生产部署。
- **[#1758](https://redirect.github.com/thesysdev/openui/issues/1758) + [#1759](https://redirect.github.com/thesysdev/openui/pull/1759) CLI 数据丢失配对** — 均于今日（12-06）更新。诉求：`create .` 的 preflight 白名单与 `copyDir` 实际行为不一致，导致 `.git`/`.vscode`/`.claude` 被误删。
- **[#1820 jsonToOpenUI 键损坏](https://redirect.github.com/thesysdev/openui/issues/1820)（1 评论）** — 附精确 commit hash 与最小复现的高质量报告，指向 lang-core 1.2.1 的 JSON 往返保真问题。
- **[#1824 ADOPTERS 收录请求](https://redirect.github.com/thesysdev/openui/issues/1824)** — Nuxt UI GenUI（Nuxt 4 / Nuxt UI 4 生成式 UI 框架）以 OpenUI Lang 为渲染契约、经 `@openuidev/vue-lang` 渲染——直接印证 #1802 vue-lang 战略的生态价值。

## 5. Bug 与稳定性

按严重程度排列：

1. **高（安全）**：[#1827](https://redirect.github.com/thesysdev/openui/issues/1827) — openui-cloud 模板会话隔离缺失与 OpenUrl 未消毒。潜在影响：共享用户 ID 下的跨会话/跨应用线程访问、Eve 通道无鉴权、URL 劫持。✅ 已有修复 PR [#1826](https://redirect.github.com/thesysdev/openui/pull/1826)（开放中，当日提交）。
2. **高（数据丢失）**：[#1758](https://redirect.github.com/thesysdev/openui/issues/1758) — CLI 在 `create . --example` 时删除当前目录下白名单文件夹（含 `.git`）。✅ 已有修复 PR [#1759](https://redirect.github.com/thesysdev/openui/pull/1759)（今日有更新，疑似接近合入）。
3. **中（正确性）**：[#1820](https://redirect.github.com/thesysdev/openui/issues/1820) — `jsonToOpenUI` 输出再解析时破坏带引号的对象键（lang-core 1.2.1）。❌ 暂无修复 PR。
4. **中（正确性）**：[#1821](https://redirect.github.com/thesysdev/openui/issues/1821) — Query 管理器在发起语句消失时丢弃共享响应，影响相同 tool/参数/依赖的查询复用语义。❌ 暂无修复 PR。
5. **低（无效报告）**：[#1822](https://redirect.github.com/thesysdev/openui/issues/1822) — 未填写模板的"video"报告，当日关闭，无实际信息量，分拣效率良好。

## 6. 功能请求与路线图信号

- **已兑现**：[#393](https://redirect.github.com/thesysdev/openui/issues/393)（原生 Swift）→ #1798 已合入；[#1825](https://redirect.github.com/thesysdev/openui/pull/1825) 显示 Intelligent UI 组件库正按平台复制（Swift 已提交、Kotlin 进行中），原生多平台是明确进行中的方向。
- **下一版本信号强**：#1800–#1803 + #1798/#1799 + #1814/#1818/#1819 构成完整发布集，合并 #1818 即自动发版。1.3.0 几乎确定为"统一运行时 + 多框架 + 原生 SDK"版本。
- **[#1602](https://redirect.github.com/thesysdev/openui/issues/1602)（dashboard-library 图表主题化）** — 提出近 1 个月，12-05 有更新但无对应 PR，预计排在 1.3.0 之后；用户希望图表遵循主题调色板而非库内置的固定蓝色渐变，并改进分类调色板的 middle-out 分配策略。
- **[#1824](https://redirect.github.com/thesysdev/openui/issues/1824)（ADOPTERS 收录）** — 纯文档变更，成本低，大概率快速接受，同时是 Vue 生态采用的正向信号。
- **隐含方向**：Channels（Eve 等）文档与 #1826 安全加固显示项目正从"渲染协议"向"生产可用的智能体 UI 平台"演进。

## 7. 用户反馈摘要

- **深度集成用户的正确性痛点**：longint2 在 main 分支上给出两个带精确 commit 与最小复现的报告（[#1820](https://redirect.github.com/thesysdev/openui/issues/1820)、[#1821](https://redirect.github.com/thesysdev/openui/issues/1821)），说明存在在核心数据流（JSON 往返、查询去重）上重度使用的用户，此类反馈是 lang-core 稳定性的宝贵输入。
- **开发者安全（DevX）**：Shinyaigeek 反馈 CLI 破坏性操作（删 `.git`）打击了在现有项目中试用 CLI 的信任，其"issue + fix"成对提交是高质量贡献姿态。
- **生产就绪诉求**：saltcoffee 指出 cloud 模板的演示级鉴权（共享用户 ID、`auth: none`）若被直接部署存在跨会话风险，反映"从 demo 到生产"的用户旅程仍有缺口。
- **生态正反馈**：MuhammadKhizar7 的 Nuxt UI GenUI 主动申请收录 ADOPTERS，表明 OpenUI Lang 作为"渲染契约"的定位开始被第三方框架采纳。
- **定制化缺口**：devAyushDubey 反映 dashboard-library 图表无法主题化（[#1602](https://redirect.github.com/thesysdev/openui/issues/1602)），固定蓝色渐变不符合实际应用的品牌需求。
- **噪音面**：[#1822](https://redirect.github.com/thesysdev/openui/issues/1822) 类低质量报告增加分拣负担，但当日关闭显示分拣机制运转正常。

## 8. 待处理积压

- **[#1602](https://redirect.github.com/thesysdev/openui/issues/1602)**（2026-11-10，约 26 天）：图表主题化需求，无修复 PR，建议维护者表态是否排期。
- **[#1758](https://redirect.github.com/thesysdev/openui/issues/1758) / [#1759](https://redirect.github.com/thesysdev/openui/pull/1759)**（2026-11-29，7 天）：数据丢失 bug 的修复 PR 待 review，今日已有活动——**破坏性 bug 不宜跨版本留存，建议优先合入**。
- **[#1820](https://redirect.github.com/thesysdev/openui/issues/1820) / [#1821](https://redirect.github.com/thesysdev/openui/issues/1821)**（12-05 新报）：lang-core 两个正确性 bug，尚无实质响应，需尽快分拣定级。
- **发布阻塞链**：#1800 → #1801/#1802/#1803 与 #1799 → #1825 两组堆叠 PR 均待 review，#1814（标注"最后合并"）、#1818、#1819 排在其后。当前 11 个开放 PR 是较大的待审队列，**review 带宽是近期发版的唯一瓶颈**。
- ✅ 正面清理：[#517](https://redirect.github.com/thesysdev/openui/pull/517)（玩笑 PR）与 [#1629](https://redirect.github.com/thesysdev/openui/pull/1629)（过期模板 PR）已于今日清理。

---

**健康度结论**：项目当前处于高强度、高质量的开发周期——issue 分拣快（无效报告当日关闭）、社区贡献成对化（issue + fix）、发版节奏清晰（Changesets 驱动）。核心风险点有二：一是安全修复 #1826 与数据丢失修复 #1759 应尽快合入，避免在 1.3.0 发版窗口期遗留；二是 11 个待审 PR 的堆叠链路要求 review 资源集中投入，否则发布列车可能延期。

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render 项目动态日报

**仓库：** [vercel-labs/json-render](https://github.com/vercel-labs/json-render) ｜ **日期：** 2026-12-06 ｜ **统计窗口：** 过去 24 小时
**事件量：** Issues 更新 2 条（1 活跃 / 1 关闭）· PR 更新 11 条（8 待合并 / 3 已合并或关闭）· 新版本 0 个

---

## 1. 今日速览

- 今日为**高强度开发日**：11 条 PR 活动中 7 条为当日新开，且全部来自同一贡献者 lahfir，呈“批量垂直推进”形态。
- 开发重心呈**双主线扩张**：其一是从 0 到 1 构建终端渲染包 `@json-render/tui`（schema → 渲染器 → 示例 → 文档四件套）；其二是 MCP 协议深度对齐（Tasks / Elicitation / Events 三个标准子路径 + 1 个关键修复）。
- 悬置两个月的特性请求 [#367](https://redirect.github.com/vercel-labs/json-render/issues/367)（条件中解析自定义指令）随三条实现 PR 到达终态而正式收官。
- **无新版本发布**：全部变更仍堆积在 main 分支，npm 现行版本用户（core 0.20 / mcp 0.21.0）暂无法受益。
- 健康度快照：开发动能**强**（单日 11 条 PR 活动）；社区参与**中上**（两位外部贡献者交付实现 PR）；审查与发布节奏**偏慢**（8 条 PR 排队、阻断级 bug 修复等待约 2 个月）。

## 2. 项目进展

今日关闭 3 条 PR，全部围绕 [#367「条件中解析自定义指令」](https://redirect.github.com/vercel-labs/json-render/issues/367)，core 条件表达式体系完成闭环（注：数据源未区分“合并”与“关闭”，以下按内容关联推断终态性质）：

1. **[PR #523](https://redirect.github.com/vercel-labs/json-render/pull/523) feat(core): $value 条件 + 指令比较操作数**（Railly，12-05 提交并当日收口）
   - 条件左侧新增 `$value` 显式源（此前仅 `$state`/`$item`/`$index`），指令与 `$computed` 结果可直接参与判断；比较操作数（`eq`/`neq`/`gt`/`gte`/`lt`/`lte`）支持解析自定义指令。
   - 附带修复：repeat-item 作用域检测补齐比较操作数与 item 相对 `$template` 表达式；React repeat 过滤器补齐 `functions` 传递。
   - 从内容覆盖度判断，这是 #367 的**最终统一实现**。
2. **[PR #458](https://redirect.github.com/vercel-labs/json-render/pull/458) 条件右侧解析自定义指令**（harold18m，11-07 提交，12-05 关闭）——`resolveComparisonValue` 对齐 `resolvePropValue` 的指令注册表查询逻辑；作为先行实现，大概率被 #523 取代后关闭。
3. **[PR #471](https://redirect.github.com/vercel-labs/json-render/pull/471) $value 作为条件源**（harold18m，11-13 提交，12-05 关闭）——解决“必须先把指令结果复制进 state 才能比较”的绕行问题，同被统一实现收编。

**进展评估：** conditions 是 json-render 声明式表达力的核心轴，本次打通「自定义指令 × 条件可见性（visible/$cond）」，并顺手修复了两个隐藏较深的正确性缺陷，单日推进量为近期罕见。**注意：** 变更尚未发版；语义上，此前依赖“指令对象裸比较”的边缘写法将改为比较解析后的值，升级后建议回归 `visible`/`$cond` 相关用例。另有 8 条大型 PR 在途（详见第 5 节）。

## 3. 社区热点

- **讨论最活跃：[#367 Resolve directives in conditions](https://redirect.github.com/vercel-labs/json-render/issues/367)**（5 条评论，本期关闭，9-30 提出）
  - 诉求本质是 **API 一致性缺口**：directives 已在 props 与 action 参数中经 `resolvePropValue` 解析，却在 `visible`/`$cond` 条件中被跳过，用户被迫将指令结果搬入 state 再比较。
  - 社区响应质量高：harold18m（左右两侧各一 PR）与 Railly（统一实现）先后交付 3 个实现 PR，issue 与 PR 同日收口，闭环干净。
- **静默但高影响：[#393 createMcpApp 输入 schema 剥离 state/on/watch](https://redirect.github.com/vercel-labs/json-render/issues/393)**（0 评论，仍 OPEN，10-10 提出）
  - 近两月零讨论，但 12-05 出现时间点吻合的修复 PR #525——问题被“用代码回应”而非讨论回应。
- **今日最大现象级事件**：单贡献者单日 7 个新 PR（#526–#528、#530–#533），均无评论数据，审查讨论尚未展开。

## 4. Bug 与稳定性

| 级别 | 问题 | 状态 |
|---|---|---|
| 高 | [#393](https://redirect.github.com/vercel-labs/json-render/issues/393) MCP 工具 schema 剥离 `state`/`on`/`watch`，工具描述截断 catalog | 修复 PR [#525](https://redirect.github.com/vercel-labs/json-render/pull/525) 在审，**未合并** |
| 中 | repeat 作用域检测遗漏比较操作数与 item 相对 `$template`（条件求值可能取错作用域） | 已随 [#523](https://redirect.github.com/vercel-labs/json-render/pull/523) 关闭，待发布 |
| 中 | React repeat 过滤器遗漏 `functions` 传递 | 已随 #523 关闭，待发布 |
| 低 | 条件比较中指令被当作裸对象（能力缺口，非崩溃） | 已随 #523 关闭，待发布 |

- **#393 细节**：`createMcpApp`（@​json-render/mcp 0.21.0，main 同源）将 `catalog.zodSchema()` 作为工具输入 schema，导致 flat-tree catalog 下 `watch`/`state` 被剥离、未知 prop 放行、校验失败被吞（无 `isError: true`）；叠加默认描述将 catalog 挤出宿主截断阈值——两因叠加使 **MCP Apps 宿主中生成 UI 大概率“空白或失灵”**，属功能性阻断。#525 修复方案完整：重建 catalog spec 级输入 schema、返回校验错误、精简默认描述。
- 无崩溃/回归类新增报告；Web/React 主渲染路径稳定，风险集中于 **MCP 集成路径**。

## 5. 功能请求与路线图信号

**在途 8 条 open PR 全部由 lahfir 于 12-05/12-06 提交，路线图信号明确：**

**主线 A：`@json-render/tui` 终端渲染包（0 → 1 垂直切片）**

| PR | 内容 |
|---|---|
| [#533](https://redirect.github.com/vercel-labs/json-render/pull/533) | spec schema（含 `state`/`on`/`visible`/`repeat`/`watch`）、16 组件 catalog、`./server` 子路径、JSONL 会话有限状态机 |
| [#526](https://redirect.github.com/vercel-labs/json-render/pull/526) | immediate-mode 布局引擎、16 个 widget 渲染器、可聚焦 `Button` 原语、modal 隔离与焦点恢复、`runTui`/`createTestTui` 运行时 |
| [#527](https://redirect.github.com/vercel-labs/json-render/pull/527) | `examples/tui-agent` CLI：流式 patch、交互 modal、inline 布局、跨进程 MCP 控制（`--stream`/`--inline`） |
| [#528](https://redirect.github.com/vercel-labs/json-render/pull/528) | `packages/tui/README.md`、`skills/tui/SKILL.md`、`/docs/api/tui` 及文档导航/基线更新 |

→ 信号：从“JSON 驱动 Web UI”扩展为**多渲染目标架构**，TUI 直指 agent CLI 交互场景，与 MCP 工具链天然协同；四件套一次配齐，大概率捆绑进入下一版本。

**主线 B：MCP 协议标准能力（三个 agnostic 子路径）**

| PR | 内容 |
|---|---|
| [#530](https://redirect.github.com/vercel-labs/json-render/pull/530) | `@json-render/mcp/tasks`：长任务状态机、协作式取消、`input_required` 中途暂停 |
| [#531](https://redirect.github.com/vercel-labs/json-render/pull/531) | `@json-render/mcp/elicitation`：form/URL 双模式、客户端能力探测、SEP-2322 MRTR 签名 `requestState` 令牌 |
| [#532](https://redirect.github.com/vercel-labs/json-render/pull/532) | `@json-render/mcp/events`：SEP-3415 `events/list`、游标索引 `events/poll`、push 流事件代理 |

→ 信号：紧跟 MCP 生态新兴规范（SEP-2322/SEP-3415），将 json-render 定位为 **MCP 原生 UI 层**，抢占协议兼容位。

**纳入下一版本的判断：** [#525](https://redirect.github.com/vercel-labs/json-render/pull/525) 为修复类且对应唯一阻断级 bug，最可能率先合入；TUI 四件套为自洽功能集需整体评审；#530–#532 涉及协议实现，审查周期或更长。#367 的功能请求已兑现，#393 的修复在途。

## 6. 用户反馈摘要

- **满意点**：[#367](https://redirect.github.com/vercel-labs/json-render/issues/367) 提报者开场即言 "directives have been really useful for us"——指令机制已是真实生产用户的核心依赖；社区不仅提需求，还直接交付实现（harold18m ×2、Railly ×1），共建意愿与工程能力俱佳。
- **痛点一（表达力受限）**：条件与指令两套系统不互通，用户被迫把 `$computed`/指令结果复制进 state 再比较——冗余易错；两位贡献者在数周内各自实现，印证痛点真实且普遍。
- **痛点二（MCP 集成“最后一公里”）**：[#393](https://redirect.github.com/vercel-labs/json-render/issues/393) 反映宿主集成路径的实用性硬伤——schema 剥离 + 描述截断导致 UI 空白/失灵；报告精确到 `registerJsonRenderTool` 传参行为，是高质量生产级反馈，但近两月零回复，响应链路偏慢。
- **场景画像**：两条清晰主场景——(a) 深度使用条件渲染 + 自定义指令的 Web 声明式 UI 用户；(b) 把 json-render 当作 MCP Apps 宿主端 UI 方案的 agent 工具链集成方。今日 PR 布局（TUI + MCP）恰好同时押注这两个人群。

## 7. 待处理积压

- **[#393](https://redirect.github.com/vercel-labs/json-render/issues/393)（10-10 提出，约 2 个月，0 评论，仍 OPEN）**：修复 PR [#525](https://redirect.github.com/vercel-labs/json-render/pull/525) 已就位一日未合——当前唯一阻断级 bug 且方案完整，建议维护者优先评审合并并关闭 issue。
- **8 条 open PR 审查队列**（#525–#528、#530–#533）：若 lahfir 为维护者自提交，需要第二双眼睛把关（尤其 TUI 新包与 SEP 协议实现）；若为外部贡献者，审查带宽已是明显瓶颈。
- **重复实现信号**：#458/#471 等待 3–4 周后以“被 [#523](https://redirect.github.com/vercel-labs/json-render/pull/523) 取代”方式关闭，存在社区劳动被折叠的浪费；建议对实现类 PR 建立快速初评/认领机制。
- **发布节奏滞后**：main 已积累 conditions 增强（#523）等未发版变更，本日再增约 11 个 PR 体量的工作；建议尽快切一个 core 小版本，缩短 #367/#393 提报者的修复等待窗口。

---

*本报告基于 GitHub 公开数据自动生成，链接均指向 vercel-labs/json-render 仓库对应条目。*

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目动态日报

**日期**： 2026-12-06 ｜ **仓库**： [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit)

| 指标 | 数值 |
|---|---|
| Issue 更新（新增/活跃 / 关闭） | 10 / 0 |
| PR 更新（待合并 / 已合并·关闭） | 12 / 2 |
| 新版本发布 | 0 |

---

## 1. 今日速览

过去 24 小时项目整体呈**中高活跃度，但“输入强、输出弱”**：新增 10 条 Issue（0 关闭）、14 条 PR 更新（仅 2 条关闭），无新版本发布。本周期最大事件是贡献者 [gourangasatapathyvit](https://github.com/gourangasatapathyvit) 系统性提交 **7 份高质量 Bug 报告 + 7 个配套修复 PR**，集中攻坚 v2 `CopilotChat` 在长对话（>50 条消息触发虚拟化）下的滚动、布局与渲染体验，并形成 [#8667](https://redirect.github.com/CopilotKit/CopilotKit/pull/8667)→[#8668](https://redirect.github.com/CopilotKit/CopilotKit/pull/8668)→[#8669](https://redirect.github.com/CopilotKit/CopilotKit/pull/8669)→[#8670](https://redirect.github.com/CopilotKit/CopilotKit/pull/8670) 的四级依赖 PR 栈。同时文档改进栈与 Showcase CI 维护稳步推进。另需注意：仓库出现 2 条与项目无关的疑似垃圾 Issue（Shizuku 相关内容），且 Issue 关闭数为 0，PR 评审积压正在累积。

*（今日无新版本发布，版本发布章节省略。）*

---

## 2. 项目进展

### 今日关闭的 PR（2 条）

- **[#8558](https://redirect.github.com/CopilotKit/CopilotKit/pull/8558) fix(dojo): expose staging-only integration previews**（contextablemark，开启 11 天后关闭）
  允许 staging 环境 Dojo 通过 `SHOWCASE_DOJO_PREVIEW_INTEGRATIONS` 列出额外注册的集成预览，并在非 Railway staging 或路由回退生产域名时保持隐藏——提升了内部集成预览流程的可控性与安全性。
- **[#8646](https://redirect.github.com/CopilotKit/CopilotKit/pull/8646) fix(showcase): isolate shared D6 coverage validation**（contextablemark，1-2 天内快速关闭）
  将旧九项规格覆盖检查与 D6 harness 解耦，共享校验改为显式 opt-in 加载脚本注册表，无关脚本导入失败不再阻塞覆盖校验，降低 CI 误报与耦合。

> 注：数据源未区分“合并”与“关闭不合并”，以上按关闭计。

### 待合并的重要推进

- **聊天 UI 质量攻坚栈（7 PR，本周期核心）**：[#8666](https://redirect.github.com/CopilotKit/CopilotKit/pull/8666)（A2UI 重挂载免 loader）、[#8671](https://redirect.github.com/CopilotKit/CopilotKit/pull/8671)（inputLayout 布局）、[#8672](https://redirect.github.com/CopilotKit/CopilotKit/pull/8672)（PageUp/Down 滚动）三条独立 PR，加上同帧布局→resize 稳定→流式钉底→拖拽性能的四级依赖栈，覆盖了长对话体验的几乎全部痛点。
- **文档栈持续推进**：[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)（搜索结果按页面排名）、[#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483)（整栈预览，标注勿合并）、[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)（Python quickstart 补全，含安全模式示例）。
- **工程卫生**：[#8673](https://redirect.github.com/CopilotKit/CopilotKit/pull/8673) 为 google-adk Showcase 的 Python 依赖（google-adk 2.14.0 / google-genai 2.34.0）加 hash 锁定，保障构建可复现。

**整体评估**：今日动能以新增贡献为主，合并吞吐有限（2 PR / 0 Issue）。但若 7-PR 聊天栈顺利合入，v2 `CopilotChat` 长对话稳定性将有实质跃升，是本周期最值得跟进的进展线。

---

## 3. 社区热点

今日所有 Issue 评论数均为 1，无深度讨论型热点；热度体现在**贡献的量与系统性**上：

- **七连报 + 配套修复**（[#8659](https://redirect.github.com/CopilotKit/CopilotKit/issues/8659)–[#8665](https://redirect.github.com/CopilotKit/CopilotKit/issues/8665)，gourangasatapathyvit）：诉求非常明确——数百条消息、markdown 与工具卡片密集的长会话中，需要达到 Slack/Teams/Discord 级别的滚动与阅读体验；且贡献者自带完整修复，协作摩擦极低。
- **[#8674](https://redirect.github.com/CopilotKit/CopilotKit/issues/8674) v2 turn 展示语义**（Torr1n）：`getTurnWork` 把所有“已展示”的工具调用（含自定义渲染器绘制的 HITL 问题卡片、草稿预览）都计为 work，导致其之前写好的回答文本被折叠——反映 v2 折叠规则在自定义渲染场景下的语义歧义。
- **疑似垃圾信息**：[#8675](https://redirect.github.com/CopilotKit/CopilotKit/issues/8675)、[#8676](https://redirect.github.com/CopilotKit/CopilotKit/issues/8676) 内容为 Shizuku（Android 特权 API 库）的 adb shell 命令，明显与本项目无关，疑似从 RikkaApps/Shizuku 误投/搬运，建议维护者清理。

---

## 4. Bug 与稳定性

| 优先级 | Issue | 问题概要 | 修复状态 |
|---|---|---|---|
| 🔴 高 | [#8660](https://redirect.github.com/CopilotKit/CopilotKit/issues/8660) | 虚拟化列表布局晚一帧：行高变化跨帧分段应用，产生重叠/空隙，且列表自身滚动写入解锁 stick-to-bottom | 已有 [#8667](https://redirect.github.com/CopilotKit/CopilotKit/pull/8667) |
| 🔴 高 | [#8661](https://redirect.github.com/CopilotKit/CopilotKit/issues/8661) | 调整聊天宽度（窗口拖拽、dock、最大化）时列表跳动、行重叠 | 已有 [#8668](https://redirect.github.com/CopilotKit/CopilotKit/pull/8668) |
| 🔴 高 | [#8662](https://redirect.github.com/CopilotKit/CopilotKit/issues/8662) | 钉底模式在流式回复与会话打开时跳动、动画、闪烁 | 已有 [#8669](https://redirect.github.com/CopilotKit/CopilotKit/pull/8669) |
| 🟡 中 | [#8663](https://redirect.github.com/CopilotKit/CopilotKit/issues/8663) | 快速拖动滚动条穿越长会话卡顿、中途停住；每步挂载十余条未渲染消息，单步 200ms 量级开销 | 性能修复 [#8670](https://redirect.github.com/CopilotKit/CopilotKit/pull/8670) |
| 🟡 中 | [#8659](https://redirect.github.com/CopilotKit/CopilotKit/issues/8659) | A2UI surface 在消息重挂载（滚回视图、re-key）时每次闪 loader | 已有 [#8666](https://redirect.github.com/CopilotKit/CopilotKit/pull/8666) |
| 🟡 中 | [#8674](https://redirect.github.com/CopilotKit/CopilotKit/issues/8674) | v2 turn 展示：被渲染的工具调用计为 work，折叠其前的回答文本 | **暂无修复 PR，待 triage** |
| — | [#8675](https://redirect.github.com/CopilotKit/CopilotKit/issues/8675) / [#8676](https://redirect.github.com/CopilotKit/CopilotKit/issues/8676) | 与项目无关的 Shizuku adb 内容 | 待清理，非真实 Bug |

**共性根因**：6/7 条真实 Bug 集中在 TanStack Virtual 虚拟化路径（>50 条消息触发），虚拟滚动实现是当前 v2 聊天组件稳定性的焦点区域。

---

## 5. 功能请求与路线图信号

- **[#8664](https://redirect.github.com/CopilotKit/CopilotKit/issues/8664)（输入框置于转写区下方）→ [#8671](https://redirect.github.com/CopilotKit/CopilotKit/pull/8671)**：同日成对提交，PR 已实现 `inputLayout` 属性，支持分隔线下方、独立背景、滚动条止于输入框上方的布局。**纳入下一版本概率最高**。
- **[#8665](https://redirect.github.com/CopilotKit/CopilotKit/issues/8665)（输入框内 Page Up/Down 滚动会话）→ [#8672](https://redirect.github.com/CopilotKit/CopilotKit/pull/8672)**：直接对标 Slack/Teams/Discord 的键盘体验，同样成对提交，落地概率高。
- **路线图信号**：本周期的诉求高度一致地指向“`CopilotChat` 作为可嵌入生产组件的成熟度”——布局可配置性、键盘可达性、长列表性能。若 7-PR 栈合入，v2 聊天组件的公开 API 面将扩展（`inputLayout`），滚动行为契约显著强化。
- **[#7971](https://redirect.github.com/CopilotKit/CopilotKit/pull/7971)**（langgraph-fastapi-auth starter）反映社区对 AG-UI + FastAPI + LangGraph 认证样板的明确需求，开启 43 天未合；若纳入将补齐“带认证的 agent 集成”文档空白。

---

## 6. 用户反馈摘要

- **核心痛点**（均有详细复现步骤支撑）：
  - 长会话（>50 条触发虚拟化，数百条为重灾区）滚动/布局不稳定，是最高频痛点；
  - 流式回复期间钉底体验差（跳动、闪烁），直接破坏“边流边读”的核心使用场景；
  - 桌面多窗口工作流（拖拽、dock、最大化）暴露 resize 布局缺陷；
  - A2UI 内容二次进入视口时 loader 闪烁，破坏已渲染内容的连续感；
  - 键盘用户起草消息时无法回读历史（PageUp/Down 只作用于输入框光标）。
- **使用场景画像**：企业级长对话、带工具调用卡片的流式回复、HITL 问题卡片、A2UI 表单/卡片、markdown 密集内容。
- **正面信号**：Bug 报告质量极高（复现步骤、性能 profile、对标产品），说明 v2 聊天已被用于严肃生产场景；贡献者自带修复方案，社区协作成本低。
- **隐忧**：[#8674](https://redirect.github.com/CopilotKit/CopilotKit/issues/8674) 显示 v2 折叠/分组语义在自定义渲染器场景下仍有歧义，属于设计层面而非单纯实现问题。

---

## 7. 待处理积压

| 条目 | 开启时长 | 价值/风险 | 建议 |
|---|---|---|---|
| [#7971](https://redirect.github.com/CopilotKit/CopilotKit/pull/7971) langgraph-fastapi-auth starter | **43 天** | 高价值新集成示例，长期无动静 | 优先安排 review 或给出修改意见 |
| [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) Python quickstart 补全 | **26 天** | 含安全相关内容（fail-closed `authorization_scope_resolver`、loopback 绑定） | 文档 + 安全双重价值，建议尽快处理 |
| [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) 文档搜索排名 | **19 天** | 7-PR 文档栈底部，阻塞整栈评审节奏 | 按栈顺序启动评审 |
| [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) 文档栈预览 | 17 天 | 标注“勿合并”，需等下方栈合入 | 保持 open，防止误合 |
| [#8674](https://redirect.github.com/CopilotKit/CopilotKit/issues/8674) v2 turn 折叠语义 | 1 天 | 暂无修复 PR | 需维护者 triage 定级 |
| [#8675](https://redirect.github.com/CopilotKit/CopilotKit/issues/8675) / [#8676](https://redirect.github.com/CopilotKit/CopilotKit/issues/8676) 疑似垃圾 | 今日 | 仓库卫生 | 建议关闭并打 spam 标签 |

**吞吐预警**：过去 24 小时 Issue 关闭数为 0 而新增 10 条；四级依赖 PR 栈（#8667→#8668→#8669→#8670）必须按序评审，若评审不及时启动，本周期最有价值的聊天 UI 质量攻坚成果将滞留在队列中。

---

*数据来源：GitHub API（过去 24 小时窗口）。本报告由自动化流程生成，经人工整理分析。*

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*