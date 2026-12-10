# 生成式 UI 生态日报 2026-12-10

> Issues: 49 | PRs: 143 | 覆盖项目: 4 个 | 生成时间: 2026-12-10 13:41 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告

**数据窗口**：2026-12-09 至 2026-12-10 ｜ **覆盖项目**：a2ui / OpenUI / json-render / CopilotKit

---

## 1. 生态全景

生成式 UI 生态正从"能力验证期"进入"工程化收口期"：四个头部项目当日主线均为稳定性修复、安全加固与版本收尾，而非新能力铺量。协议标准化成为最显性的生态轴线——A2UI 的 v0.9→v1.0 过渡在主导其自身技术债务清理的同时，已外溢至 CopilotKit（当日完成 A2UI 协议解析升级 #8756），显示该协议开始具备跨项目约束力。社区痛点高度趋同于三点：流式渲染的感知延迟、生成内容的安全边界、token 成本优化。生态角色分层清晰——a2ui（协议标准）、json-render（渲染引擎库）、OpenUI（垂直产品/API）、CopilotKit（全栈应用框架）当日各有明确进展，互补大于直接竞争。协作效率整体处于高位：从 a2ui 的"当日报告-当日 PR"到 OpenUI 的"1 天双修复闭环"，社区-维护者的响应回路均已打通。

---

## 2. 各项目活跃度对比

| 项目 | Issue 动态 | PR 动态 | Release | 当日标志性事件 |
|---|---|---|---|---|
| **a2ui** | 26 条更新（25 新开/复活） | 50 条更新：43 待合并、7 关闭 | **3 个**（含 1 breaking change、1 新包首版） | v0.9.1 catalog 一致性修复；单日 5 个生态收录 PR（Rust/Solid/LVGL/Delphi/Lynx） |
| **OpenUI** | 3 条更新（低噪音） | 17 条更新：9 待合并、8 关闭（约 11 条当日新开） | 0（2 个发版 PR 在途：changesets #1910、native 1.3.1 #1893） | NaN/Infinity 序列化 Bug 一天闭环，双份社区修复落地 |
| **json-render** | 2 条更新：0 新开、2 关闭（**闭环率 100%**） | 7 条更新：4 待审、3 关闭 | 0（发布前加固阶段） | 77 天移动端积压闭环；URL 白名单与 RFC 6902 校验在审 |
| **CopilotKit** | 18 条更新：1 新开、17 关闭（**17:1 清障日**） | 69 条更新：36 待合并、33 关闭（6 条当日新开） | 0（v2.0.0 主线 #8185 持续活跃） | 连接生命周期三连 PR 以 2.0.0 为 base 落地 |

> 口径说明：各项目统计方式略有差异（a2ui 按事件数、CopilotKit 含批量关闭），横向对比应看相对量级与闭环率，而非绝对值。

**质量与风险信号补充**：

| 项目 | 最快响应闭环 | 当前最突出风险项 |
|---|---|---|
| a2ui | 当日报告→当日 PR（#4711→#4712） | P1 #2420 悬置 3.5 个月；main 分支 evals 失败（#4675） |
| OpenUI | 序列化 Bug 1 天闭环（双修复） | 图表模块 #1767/#1687 无 fix PR，为唯一无人修复区 |
| json-render | #560 当日开当日关 | 大型功能 PR #438 open 44 天，评审积压 |
| CopilotKit | #8756 当日开当日关 | **付费权益故障 #8746 无响应**，触及商业信任 |

---

## 3. 共同关注的功能方向

**① 流式/异步过程的状态可感知性（四项目全员投入，最强公约数）**
- a2ui：#4627 `root` 顺序导致流式全程空白首屏；#4670 异步值 pending 状态已正式排期；#4620 断线后 `RendererState` 无法重建
- json-render：#561 MCP 流式 partial tool input 渐进渲染（`partialSpec`/`streaming`）；#438 compact JSON 降低生成等待
- CopilotKit：#8748 `reconnect()`、#8749 `runtimeStatus`/`isRuntimeReady`、#8561 `lastSeenEventId`——连接韧性成 2.0.0 卖点
- OpenUI：#1794 dashboard 构建过程阻塞可感知、失败不再静默；#1916 切换 `id` 的在途请求竞态

诉求本质一致：**结果完成前，用户需要看到"正在发生什么"**。

**② 生成内容的安全边界（新兴共识）**
- json-render #559：URL scheme 白名单，封堵 `javascript:`/`data:` 注入
- a2ui：#4714 用户数据经 Markdown 渲染的注入风险；experimental 包 `DefaultSecretFilter`；core 0.9.0 以 breaking change 强制严格校验
- CopilotKit #8755：HTTP-only cookie 跨域凭证支持（runtime-go）

核心命题："agent 生成内容"与"用户数据"需区别对待，生成式 UI 正成为新攻击面。

**③ 跨语言、跨端生态扩张**
- a2ui 单日收录 5 个渲染器：Rust、Solid、LVGL（ESP32 嵌入式）、Delphi VCL（Windows 桌面）、Lynx（v1.0）
- CopilotKit：React/Vue/Angular/Svelte/RN 五框架 + Go runtime 扩展线
- OpenUI：Swift/Kotlin 原生端 1.3.1 发版在途

**④ AI agent 作为工具链一等用户**
- OpenUI #1890：CLI 支持 coding agent 场景（去除 TTY 依赖）
- json-render #508：按 Anthropic Agent Skills 最佳实践审计文档并补 evals 基线
- a2ui #4713：Firebase 迁移以获取 AI 爬虫访问日志（AI 可发现性战略）
- CopilotKit #8272：`render_ui` 工具语义修复，避免误导 agent 决策

**⑤ 状态管理边界与数据正确性（债务高发区）**
- a2ui #2420（无上限列表索引→序列化放大）、#4628（索引超限后部分写入）
- json-render #557：RFC 6902 非法数组索引导致静默数据错乱
- CopilotKit #8728：Svelte 重复消息 id 白屏（React/Vue 会去重）

共性：超大索引、非法路径、重复 id 等边界输入下的静默错乱——这是生成式 UI 状态层普遍欠账的地方。

---

## 4. 差异化定位分析

| 维度 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| **生态角色** | 开放协议 + 多语言 SDK 矩阵 | 生成式 UI API 与垂直场景 | JSON 渲染引擎库 | 全栈 Copilot 应用框架（含商业层） |
| **当日主线** | v1.0 协议过渡、catalog 一致性 | dashboard QA、服务端健壮性 | 安全加固、spec 合规 | 2.0.0 收口、连接生命周期 |
| **技术路线** | 规范先行；官方 Web/Flutter/Swift/Dart SDK + 社区渲染器矩阵 | Python 服务端 + prompt 工程与运行时协同演进（`@DateRange`） | React + MCP/AI Gateway，严格 RFC 6902 语义 | 多框架组件 + 双运行时（TS/Go）+ **A2UI 协议下游消费方** |
| **目标用户** | 跨端跨语言团队、协议实现者 | Python 数据分析/仪表盘开发者 | React 开发者、MCP 宿主集成方 | 构建完整 AI 应用的全栈/企业团队 |
| **商业化** | 无 | 无 | 无 | 开源核心 + Intelligence 付费功能 |
| **适配场景** | 需多端一致协议语义、规避锁定 | 重数据仪表盘、pandas 工作流 | 嵌入现有 React 应用、渲染 MCP 工具输出 | 快速搭建含 HITL/记忆/多框架的 copilot |

值得注意的生态关系：CopilotKit 一方面自成一体的应用框架，另一方面通过 `@standard_ui/*` 包消费 A2UI 协议——**协议层与应用层的分工已在实际代码依赖中显形**，这印证了 a2ui 标准化路线的现实采纳。

---

## 5. 社区热度与成熟度

**热度排序**（按当日交互量级）：CopilotKit（87 条更新）≈ a2ui（76 条事件）> OpenUI（20 条更新，但 ≥5 位外部贡献者）>> json-render（9 条更新）。

- **CopilotKit — 成熟期、强维护**：17:1 单日清障比、学生任务计划、为社区贡献者保留署名（#8752 重开 #8412）等治理细节成熟；风险集中在付费支持响应速度（#8746）与 2.0.0 发布节奏透明度。
- **a2ui — 快速扩张期**：事件量最高、生态收录密度罕见（单日 5 个渲染器）、Issue 首日分诊机制运转良好；但协议过渡期债务可见——P1 悬置 3.5 个月、10 项文档审计问题、main 分支 evals 失败。
- **OpenUI — 高质量成长期**：量级不大但贡献者密度最高，同一 Bug 双份独立修复 + changelog 正式署名 + good-first-issue 转化机制，社区运营是四项目中最佳实践；短板是图表模块成为无人认领的修复洼地。
- **json-render — 小而精、加固期**：Issue 闭环率 100%、新 Bug 零增量、零追问即闭环；但贡献者基数小（PR 侧 3 人）、大 PR 评审积压 44 天，**维护者带宽是唯一瓶颈**。

共性亮点：四项目的问题报告普遍附带复现路径、实测数据与版本号，"高质量报告 → 快速修复"的协作文化贯穿整个生态，这是行业整体走向成熟的标志。

---

## 6. 值得关注的趋势信号

**① 竞争焦点从"能否渲染"迁移到"多快、多省、多安全"**
json-render 社区原话已直白点出这一转折。参考价值：选型时优先考察流式渲染、partial state 支持与成本控制能力，组件数量已不是主要差异化维度。

**② 生成式 UI 安全面正在成形，"默认收紧"将是常态**
a2ui-core 0.9.0 以 breaking change 强制严格校验、json-render URL scheme 默认白名单，预示"默认拒绝、显式放行"将成为行业标准姿势。参考价值：**将模型输出视为不可信输入**；依赖升级时为 strictness 类 breaking change 预留迁移预算。

**③ 协议标准化与互操作性进入实质阶段**
A2UI 协议版本迁移的适配成本（v0.9→v1.0）同时在标准方与消费方仓库显现。参考价值：关注遵循开放协议的方案以降低锁定风险；已接入方应紧盯协议版本路线图，提前规划迁移窗口。

**④ AI agent 正在成为开发工具链的一等用户**
CLI 去 TTY 依赖、Agent Skills 合规审计、evals 基线、AI 爬虫可发现性——工具链正在为"机器消费者"优化。参考价值：文档与 API 设计需机器可读；为自己的项目建立 evals 基线将成为质量标配。

**⑤ Prompt 工程与运行时协同设计 = 成本优化主战场**
OpenUI 将日期逻辑从 SQL 移至浏览器端 `@DateRange`、a2ui 收敛 prompt 冗余属性、json-render 探索 compact JSON——三者殊途同归。参考价值：**token 成本是生成式 UI 的一等设计约束**，生成格式与 prompt 应协同设计而非各自优化。

**⑥ 债务规律：边界用例 + 文档滞后**
四项目未闭环 Bug 高度集中在状态层边界输入（超大索引、非法路径、重复 id），且文档追赶代码是普遍现象（a2ui 10 项审计、CopilotKit quickstart 失效）。参考价值：自研生成式 UI 时优先为数据写入路径编写对抗性测试，并将文档同步纳入 PR 的完成定义。

---

**总体判断**：生态处于"标准化 + 工程化"并行推进的健康阶段，四个项目均在为下一轮增长收口（a2ui v1.0、CopilotKit 2.0.0、OpenUI 双发版、json-render 安全部署）。未来 1–2 个迭代周期是观察两个关键变量的窗口：**A2UI 协议的跨项目互操作实效**，以及 **CopilotKit 商业化功能的支撑可靠性**（#8746 的响应质量将是一块试金石）。

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目日报 — 2026-12-10

**仓库**: [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui)

---

## 1. 今日速览

- 项目保持**高度活跃**：过去 24 小时内共有 76 条更新事件（Issues 26 条、PRs 50 条），其中 25 条 Issue 为新开或重新活跃、43 个 PR 处于待合并状态，另有 **3 个 Python 包发布新版本**（含 1 项破坏性变更）。
- 主线工作呈现三条清晰脉络：**v0.9.1 catalog 一致性修复**（#4415/#4691 + PR #4715）、**v1.0 协议过渡期的技术债务清理**（默认版本值、文档漂移、renderer 粗糙边缘）、以及**生态系统的快速扩张**（Rust/Solid/LVGL/Delphi/Lynx 五个社区项目同日推进收录）。
- Issue 分诊流程运转良好：绝大多数新开 Issue 在首日即被标注 `first-line-handled` / `assigned-for-triage`，响应机制健康。
- 风险点：两个 **P1 级 DataModel 问题**（#2420、#4628）尚无对应修复 PR，且 main 分支 evals 出现失败（#4675），需关注 CI 稳定性。

---

## 2. 版本发布

### [a2ui-core 0.9.0](https://github.com/a2ui-project/a2ui/releases)（Python）

- ⚠️ **BREAKING CHANGE**：当 check rule 的 condition 解析为一个含非布尔 `valid` 成员的 dict（如 `{"valid": "yes"}` 或 `{"valid": 1}`）时，`GenericBinder` 现在**直接判定失败**，而不再通过 Pydantic 将真值强制转换为布尔。
- **迁移指引**：check condition 必须返回布尔类型的 `valid` 值。所有以字符串或整数表示校验结果的旧代码在升级后将会表现为校验不通过。

### [a2ui-agent-sdk 0.14.0](https://github.com/a2ui-project/a2ui/releases)（Python）

- 新增统一的 **`a2ui.agent` 公共 facade 包**（[#4549](https://redirect.github.com/a2ui-project/a2ui/pull/4549)），简化 SDK 的公共 API 面。
- `ExpressPromptGenerator` 优化：当 catalog 中**严格多数组件**共享的属性描述，现在统一收敛到 `Common Component Properties` 一节一次性说明，减少 prompt 冗余、降低 token 消耗。

### [a2ui-agent-experimental 0.1.0](https://github.com/a2ui-project/a2ui/releases)（Python，新包首版）

- 全新实验性包，提供 **5 条 decision-model 合成轨道**：`a2ui.experimental.decision` 下的 `cascade`、`binder`、`rpc`、`gated`、`prose`。
- 根级导出 `ActionSpec`、`ExpressSurfaceSpec`、`coerce_decision_payload`；`payload` facade 提供 `DefaultSecretFilter` 等密钥过滤工具。
- **信号意义**：决策模型合成 + 密钥过滤的组合，显示团队正在探索 agent 决策负载的安全构造与多形态表达，值得持续跟踪。

---

## 3. 项目进展

过去 24 小时共 **7 个 PR 合并/关闭**，其中可确认的关键落地项：

- **[PR #4264](https://redirect.github.com/a2ui-project/a2ui/pull/4264)（已关闭）** — Dart `Catalog.fromJson` 的 allOf 展平不再丢弃嵌套的 `oneOf`/`anyOf` 分支，修复了 `PayloadValidator` 误拒分支属性的问题。对应 [Issue #4263](https://redirect.github.com/a2ui-project/a2ui/issues/4263) 同日关闭，Dart SDK 校验正确性得到补强。

当日新提交、正快速推进的修复 PR（问题当日报告、当日修复的响应速度值得肯定）：

| PR | 内容 | 对应 Issue |
|---|---|---|
| [#4715](https://redirect.github.com/a2ui-project/a2ui/pull/4715) | `validate.py` 增加 v0.9.1 catalog CI 校验并强制 v0.9 对等检查 | [#4691](https://redirect.github.com/a2ui-project/a2ui/issues/4691)、[#4415](https://redirect.github.com/a2ui-project/a2ui/issues/4415) |
| [#4712](https://redirect.github.com/a2ui-project/a2ui/pull/4712) | Web/Flutter/Swift 三端 bare `accessibility` fallback 收敛至 pre-1.0 surface | [#4711](https://redirect.github.com/a2ui-project/a2ui/issues/4711) |
| [#4689](https://redirect.github.com/a2ui-project/a2ui/pull/4689) | Dart `MessageProcessor` 全面遵循 per-call `ValidationConfig` | [#4688](https://redirect.github.com/a2ui-project/a2ui/issues/4688) |
| [#4710](https://redirect.github.com/a2ui-project/a2ui/pull/4710) | web_core 错误上报统一为已注册 catalog 的版本号 | [#4704](https://redirect.github.com/a2ui-project/a2ui/issues/4704) 相关 |
| [#4717](https://redirect.github.com/a2ui-project/a2ui/pull/4717) | TypeScript agent / React 文档五处不一致修复 | [#4700](https://redirect.github.com/a2ui-project/a2ui/issues/4700) |
| [#4713](https://redirect.github.com/a2ui-project/a2ui/pull/4713) | a2ui.org 迁移 Firebase Hosting + Cloud Build 部署准备 | 基础设施演进 |

**整体评估**：v1.0 协议的稳定化工作（校验、版本一致性、渲染器行为收敛）在本日明显加速，问题从报告到 PR 的转化周期已缩短至同日，项目处于健康的快速迭代节奏。

---

## 4. 社区热点

**讨论最活跃的 Issue（按评论数）：**

1. **[Issue #4415](https://redirect.github.com/a2ui-project/a2ui/issues/4415)**（7 评论）— v0.9.1 basic catalog 复用 v0.9 的 `catalogId` 但内容已漂移。诉求核心：**版本标识与内容一致性**。当前 PR [#4715](https://redirect.github.com/a2ui-project/a2ui/pull/4715) 先从 CI 验证侧堵住缺口，但漂移本身的修复方向仍在讨论中。
2. **[Issue #4675](https://redirect.github.com/a2ui-project/a2ui/issues/4675)**（6 评论）— main 分支 commit `baf1801` 触发 evals 失败。由 `github-actions[bot]` 自动报告，社区在关注 main 分支的回归性质与根因定位。
3. **[Issue #2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420)**（5 评论，P1）— web_core `DataModel` 接受任意大列表索引（如 `/items/999999999`）并在 JSON 序列化时放大输出。作者附带实测数据，讨论聚焦于防御上限与内存安全。
4. **[Issue #4628](https://redirect.github.com/a2ui-project/a2ui/issues/4628)**（3 评论，P1）— Python `a2ui_core` 的 `DataModel.set` 在索引超 10000 时留下**部分变更**，事务性问题。
5. **[Issue #4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627)**（3 评论）— Express 流式输出中，`root` 最后定义则用户全程看到空白。直击流式 UI 的首屏体验。

**生态收录类 PR 成为当日亮点**（社区贡献者集体活跃）：

- [PR #4672](https://redirect.github.com/a2ui-project/a2ui/pull/4672)：收录 **a2ui-rs**（Rust agent 工具链，支持 v0.9/v0.9.1/v1.0）
- [PR #4716](https://redirect.github.com/a2ui-project/a2ui/pull/4716)：Lynx 渲染器升级至 **A2UI v1.0**（`@lynx-js/genui@0.8.0`）
- [PR #4664](https://redirect.github.com/a2ui-project/a2ui/pull/4664)：收录 **a2ui-lvgl**——ESP32 微控制器上的原生渲染
- [PR #4624](https://redirect.github.com/a2ui-project/a2ui/pull/4624)：收录 **Delphi/C++Builder Windows VCL** 渲染器（v1.0 + 双 A2A 传输）
- [PR #4669](https://redirect.github.com/a2ui-project/a2ui/pull/4669)：收录 **a2ui-solid**（Solid 渲染器）

**背后诉求**：A2UI 的跨语言、跨端生态正在成型，社区对"agent 驱动 UI"在嵌入式、桌面原生、新兴前端框架上的落地需求真实且多元。

---

## 5. Bug 与稳定性（按严重程度）

### P1 — 高优先级，尚无修复 PR ⚠️

| Issue | 问题 | 状态 |
|---|---|---|
| [#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420) | web_core `DataModel` 无限制列表索引 → 序列化输出放大（潜在内存/DoS 向量） | 8 月至今未修，**建议优先安排** |
| [#4628](https://redirect.github.com/a2ui-project/a2ui/issues/4628) | Python `DataModel.set` 索引 >10000 时留下部分变更（数据一致性） | 无 fix PR |

### P2 — 中优先级

| Issue | 问题 | Fix PR |
|---|---|---|
| [#4415](https://redirect.github.com/a2ui-project/a2ui/issues/4415) | v0.9.1 catalog 与 v0.9 漂移但共享 catalogId | [#4715](https://redirect.github.com/a2ui-project/a2ui/pull/4715)（验证侧，内容漂移待解） |
| [#4691](https://redirect.github.com/a2ui-project/a2ui/issues/4691) | `validate.py` 从未校验 v0.9.1 catalog | ✅ [#4715](https://redirect.github.com/a2ui-project/a2ui/pull/4715) |
| [#3998](https://redirect.github.com/a2ui-project/a2ui/issues/3998) | JSON Schema→Zod 转换丢关键字，TS 校验行为偏离 Python/Dart | 无 |
| [#4704](https://redirect.github.com/a2ui-project/a2ui/issues/4704) | web_core `MessageProcessorOptions.version` 默认 v0.9，与 v1.0 catalog 冲突 | [#4710](https://redirect.github.com/a2ui-project/a2ui/pull/4710)（部分覆盖） |
| [#4697](https://redirect.github.com/a2ui-project/a2ui/issues/4697) | Dart `forCatalogIds` 默认协议版本 v0.9 | 无 |
| [#4706](https://redirect.github.com/a2ui-project/a2ui/issues/4706) | Angular v1.0 entry：selector 仍为 `a2ui-v09-surface`、缺 package exports | 无 |

### 当日报告、当日修复 ✅

- [#4711](https://redirect.github.com/a2ui-project/a2ui/issues/4711)（accessibility fallback 误伤 v1.0 自定义属性）→ [PR #4712](https://redirect.github.com/a2ui-project/a2ui/pull/4712)
- [#4688](https://redirect.github.com/a2ui-project/a2ui/issues/4688)（Dart per-call ValidationConfig 未生效）→ [PR #4689](https://redirect.github.com/a2ui-project/a2ui/pull/4689)

### CI / 稳定性

- **[Issue #4675](https://redirect.github.com/a2ui-project/a2ui/issues/4675)**：main 分支 evals 失败（commit `baf1801`），建议维护者确认是否与当日合并的变更相关，避免回归进入发布分支。

---

## 6. 功能请求与路线图信号

**有明确实现迹象、可能进入下一版本的：**

- **Express 流式体验改进**：[#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627)（`root` 顺序导致空白首屏）、[#4621](https://redirect.github.com/a2ui-project/a2ui/issues/4621)（已显示 surface 的更新规则）与 0.14.0 中 `ExpressPromptGenerator` 的 prompt 结构化优化方向一致，**纳入概率高**。
- **异步值 pending 状态**：[#4670](https://redirect.github.com/a2ui-project/a2ui/issues/4670)（从 #4500 拆分，web_core + Lit 容器 fallback）——拆分意味着已被正式排期。
- **Basic Catalog 输入渲染 warning/info 级 check hints**：[PR #3917](https://redirect.github.com/a2ui-project/a2ui/pull/3917) 待评审中，落地后 v1.0 分级校验反馈闭环。
- **TS agent 组件树构建器**：[PR #4540](https://redirect.github.com/a2ui-project/a2ui/pull/4540)（`ComponentBuilderNode` + `flattenComponentTree`，对齐 Python 能力），宏系统（#3455）的前置依赖。

**观察期信号：**

- [#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620)：渲染器重连/晚加入时的 `RendererState` 消息重建——指向**多端同步与会话恢复**这一更长期的方向。
- [#4714](https://redirect.github.com/a2ui-project/a2ui/issues/4714)：Text 组件按纯文本渲染数据绑定字符串（非 Markdown）——反映 agent 输出与用户数据需区别对待的真实需求，实现成本低、价值明确。
- experimental 包的 5 条 decision 轨道 + [PR #4713](https://redirect.github.com/a2ui-project/a2ui/pull/4713) 的 Firebase 迁移（获取 AI 爬虫访问日志），共同勾勒出"**决策模型合成 + AI 可发现性**"的战略投入。

---

## 7. 用户反馈摘要

**痛点一：文档与代码脱节（当日最密集反馈）**
[polina-c](https://redirect.github.com/a2ui-project/a2ui/issues/4700) 在 12-09 提交了约 10 项系统性文档审计结果（#4700/#4696/#4697/#4698/#4699/#4701/#4702/#4704/#4705/#4706）：React README 快速开始示例因默认版本不匹配实际报错、示例 snippet 缺 import 无法编译、三处版本列表互相矛盾、Python 文档声称"Express 不支持流式"与实际行为不符。**对新用户的上手摩擦真实存在**，文档追赶 v1.0 代码是当前最集中的债务。

**痛点二：流式输出体验**
[mogera551](https://redirect.github.com/a2ui-project/a2ui/issues/4627) 的系列反馈（#4620–#4627）来自实际构建 canvas agent 的场景：流式过程中用户长时间看到空白、`RendererState` 断线后无法恢复、错误提示指向错误位置（"报 `weight` 或参数数量，实际缺的是 `?`"）。这是**深度使用者的可用性反馈**，质量很高。

**痛点三：信任级别区分**
[#4714](https://redirect.github.com/a2ui-project/a2ui/issues/4714) 提出用户输入的字符串经 Markdown 渲染存在注入风险——用户在思考"agent 生成内容"与"用户数据"的安全边界。

**正面信号：**
- 生态贡献者踊跃且提交规范（a2ui-rs、a2ui-lvgl、Delphi VCL 均附完整示例与版本支持矩阵）；
- 问题报告普遍附带复现路径、实测数据和代码行号，社区技术素养高，与维护者（gspencergoog、dante01yoon 等）形成"当日报告-当日 PR"的高效协作循环。

---

## 8. 待处理积压

| 项目 | 年龄 | 状态 | 提醒 |
|---|---|---|---|
| [Issue #2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420)（P1） | **3.5 个月**（08-27） | Open，5 评论 | DataModel 索引无限制问题长期未修，且有序列化放大实测证据，**建议列入近期修复计划** |
| [Issue #3998](https://redirect.github.com/a2ui-project/a2ui/issues/3998)（P2） | 1 个月+ | assigned-for-triage | TS/Python/Dart 校验行为不一致，影响跨语言一致性承诺 |
| [Issue #4415](https://redirect.github.com/a2ui-project/a2ui/issues/4415)（P2） | 15 天 | 讨论活跃 | PR #4715 只解决验证侧，**catalog 内容漂移的修复决策仍待定** |
| [PR #4228](https://redirect.github.com/a2ui-project/a2ui/pull/4228) | ~1 个月 | waiting-for-author-response | Angular Architects 目录收录，需作者响应维护者意见 |
| [PR #4643](https://redirect.github.com/a2ui-project/a2ui/pull/4643) | 3 天 | waiting-for-author-response | 社区 orchestrator 样例修复（ADK 兼容），等待更新 |
| [Issue #4670](https://redirect.github.com/a2ui-project/a2ui/issues/4670) / [#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620) | — | assigned-for-triage | 拆分后的异步值/重连需求，建议明确排期版本 |

**给维护者的优先建议**：① 跟进 main 分支 evals 失败（#4675）的根因；② 为 #2420/#4628 两个 P1 DataModel 问题分配修复资源；③ 推动 v0.9.1 catalog 漂移（#4415）的最终决议；④ 优先合并 #4717 等文档修复 PR，缓解新用户上手摩擦。

---

*数据来源：GitHub Issues / PRs / Releases 公开数据，统计窗口为 2026-12-09 至 2026-12-10。链接均指向 github.com/a2ui-project/a2ui。*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目日报

**项目**: [thesysdev/openui](https://github.com/thesysdev/openui) | **日期**: 2026-12-10

---

## 1. 今日速览

今日 OpenUI 活跃度处于高位：过去 24 小时 17 条 PR 更新（9 条待合并、8 条已合并/关闭）、3 条 Issue 更新，其中约 11 条 PR 为今日新开。全天主线是 Python 服务端 `NaN/Infinity` 序列化 Bug 的完整闭环——从社区报告到双份修复落地、Issue 关闭再到贡献者致谢，全程仅约 1 天，展示了极快的问题响应速度。社区参与度显著：单日至少 5 位外部贡献者（anascherif、mr-codastic、rev2ret、haveqqq、nanjingya）活跃提交，贡献来源多元化。功能层面，Dashboard 库进入 QA 修复密集期，Swift/Kotlin 原生端修复与 1.3.1 版本准备并行推进。Changesets 版本 PR [#1910](https://redirect.github.com/thesysdev/openui/pull/1910) 已开启，下一次 npm 发版已在队列中。

---

## 2. 版本发布

今日无新版本发布。但需注意两个临近的发版信号：

- [#1910](https://redirect.github.com/thesysdev/openui/pull/1910) `chore: version packages`（Changesets 自动开启，OPEN）：合并后各 npm 包将自动发布，预计包含 py-server 序列化修复等近期变更。
- [#1893](https://redirect.github.com/thesysdev/openui/pull/1893)（OPEN）：携带 native **1.3.1**（Swift / Kotlin / Intelligent UI）版本发布。

---

## 3. 项目进展

**① 服务端序列化修复完整闭环（今日最重要进展）**
- [#1911](https://redirect.github.com/thesysdev/openui/pull/1911)（anascherif，已关闭）：`json_text` 将 `NaN/Infinity/-Infinity` 序列化为 `null`，对齐 `JSON.stringify` 及 TypeScript server 行为，修复 Python 数据工具返回缺失值时的调用失败。
- [#1905](https://redirect.github.com/thesysdev/openui/pull/1905)（mr-codastic，已关闭）：同一问题的另一社区修复路径，两位贡献者同日提交。
- [#1914](https://redirect.github.com/thesysdev/openui/pull/1914)（已关闭）：在 changeset 中为两位社区贡献者署名，保障 changelog 正确归属。

**② CI 与发布基础设施**
- [#1913](https://redirect.github.com/thesysdev/openui/pull/1913)（已关闭）：Python 包改为随 changesets release 工作流自动发布到 PyPI，结束手工上传——npm/PyPI 统一发版管线。

**③ Dashboard 生态持续打磨（4 条相关 PR）**
- [#1794](https://redirect.github.com/thesysdev/openui/pull/1794)（feat，已关闭，12-03 提出今日关闭）：`dashboards.create()/edit()` 非 stream 模式阻塞至构建完成，构建失败不再静默——API 语义显著更可靠。
- [#1915](https://redirect.github.com/thesysdev/openui/pull/1915)（已关闭）：dashboard 调用坏参数统一抛 `OpenUIApiError`，并拒绝空标题/空 prompt。
- [#1917](https://redirect.github.com/thesysdev/openui/pull/1917)（OPEN，今日新开）：QA 修复批次，根因是 prompt 示例教模型在 SQL 中计算日期范围；新增浏览器端 `@DateRange` 函数并调整 prompt 规则。
- [#1916](https://redirect.github.com/thesysdev/openui/pull/1916)（OPEN，今日新开）：`LiveArtifactRenderer` 切换 `id` 时清除旧 dashboard 的数据错误与竞态。

**④ CLI / 文档 / 测试基建**
- [#1890](https://redirect.github.com/thesysdev/openui/pull/1890)（已关闭）：coding agent 检测场景下可直接运行 `generate-api-key`，不再强制要求 TTY。
- [#1906](https://redirect.github.com/thesysdev/openuu/pull/1906)（已关闭）：docs 升级 Next.js 至 16.4.6。（更正链接：[#1906](https://redirect.github.com/thesysdev/openui/pull/1906)）
- [#1918](https://redirect.github.com/thesysdev/openui/pull/1918)（OPEN，今日新开）：React OpenUI Lang renderer 测试套件，补齐与 Vue/Svelte 对齐的覆盖。
- [#1912](https://redirect.github.com/thesysdev/openui/pull/1912)（OPEN，今日新开）：CLI 包管理器检测与参数解析单测，沿用现有 `node --test` 而非引入 Vitest。

**⑤ 原生端（Swift/Kotlin）**
- [#1909](https://redirect.github.com/thesysdev/openui/pull/1909)（OPEN）：含 `steps` 数组的 data object 不再被误转为 action plan。
- [#1907](https://redirect.github.com/thesysdev/openui/pull/1907)（OPEN）：list item `any` 字段中的组件不再被静默丢弃。

**整体评估**：单日 8 条 PR 关闭/合并，覆盖服务端健壮性、CI 自动化、API 语义、CLI 可用性与文档，推进幅度明显；另有 9 条待合并 PR 构成下一波改进队列。

---

## 4. 社区热点

| 条目 | 热度 | 链接 |
|---|---|---|
| Issue #1903：NaN/Infinity 序列化 | 2 条评论，1 天闭环 | [#1903](https://redirect.github.com/thesysdev/openui/issues/1903) |
| Issue #1687：图表小数刻度重复 | 2 条评论，持续讨论 | [#1687](https://redirect.github.com/thesysdev/openui/issues/1687) |
| PR #1917：Dashboard QA 修复批次 | 根因分析含方案讨论 | [#1917](https://redirect.github.com/thesysdev/openui/pull/1917) |

**分析**：
- **#1903** 是今日最热条目：用户在数据工具返回 pandas 缺失值（`NaN` 高频出现）时遭遇调用彻底失败。**背后的诉求**是 Python 数据分析场景是该项目的核心使用路径之一，非有限浮点数是真实数据中的常态而非边缘情况。1 天内两位社区成员各自提交修复，说明该痛点影响面广。
- **#1687**（y 轴 0.01–0.03 区间刻度重复显示 `0.01`）反映**比率/金融类仪表盘用户**对显示正确性的诉求，开放 19 天后今日仍有讨论，但尚无修复 PR。
- **#1917** 的根因分析值得关注：维护者将"模型按 prompt 示例在 SQL 中计算日期范围"识别为过滤 Bug 的共同根因，选择以"浏览器端 `@DateRange` + prompt 规则"组合解决——体现了 **prompt 工程与运行时能力协同演进**的迭代方法论。

---

## 5. Bug 与稳定性

按严重程度排列（含修复状态）：

| 严重度 | 问题 | 状态 | 修复 PR |
|---|---|---|---|
| 🔴 高 | [#1903](https://redirect.github.com/thesysdev/openui/issues/1903) Python 数据工具返回 `NaN/Infinity` 时整个调用抛 `ValueError` 失败 | ✅ 已关闭 | [#1911](https://redirect.github.com/thesysdev/openui/pull/1911) / [#1905](https://redirect.github.com/thesysdev/openui/pull/1905) 已落地 |
| 🟠 中 | [#1767](https://redirect.github.com/thesysdev/openui/issues/1767) 图表组件在 jsdom 中崩溃：`usePrintContext` 每次挂载调用 `window.matchMedia`，错误伪装为 "Maximum update depth exceeded" | ❌ OPEN，无 fix PR | 无 |
| 🟠 中 | [#1687](https://redirect.github.com/thesysdev/openui/issues/1687) 图表 y 轴小数刻度标签重复（0.005 显示为 0.01） | ❌ OPEN，无 fix PR | 无 |
| 🟠 中 | [#1881](https://redirect.github.com/thesysdev/openui/issues/1881)（经 PR 报告）swift-lang/kotlin-lang：含 `steps` 数组的 data object 被误转为 action plan | 🔧 fix PR OPEN | [#1909](https://redirect.github.com/thesysdev/openui/pull/1909) |
| 🟡 中低 | [#1883](https://redirect.github.com/thesysdev/openui/issues/1883) swift-lang：list item `any` 字段中的组件无节点、被静默丢弃 | 🔧 fix PR OPEN | [#1907](https://redirect.github.com/thesysdev/openui/pull/1907) |
| 🟡 中低 | PR [#1916](https://redirect.github.com/thesysdev/openui/pull/1916)：renderer 切换 `id` 后保留旧 dashboard 的数据错误 + 在途请求竞态 | 🔧 fix PR OPEN | #1916 本身 |

**稳定性观察**：唯一的崩溃级 Bug（#1903）当日闭环；剩余未修复问题集中在 **react-components 图表模块**（#1767、#1687），且 #1767 的报错信息具有误导性（伪装成 React 无限渲染错误），会显著拖慢用户排查速度，是当前测试体验的隐患点。Swift 端两个渲染正确性问题均有修复 PR 在途。

---

## 6. 功能请求与路线图信号

结合今日 PR 判断的下一版本可能纳入内容：

- **npm 发版在即**：[#1910](https://redirect.github.com/thesysdev/openui/pull/1910) 表明发版待触发，预计包含 py-server 序列化修复、dashboard API 语义改进（#1794、#1915）、CLI agent 支持（#1890）等。
- **原生端 1.3.1**：[#1893](https://redirect.github.com/thesysdev/openui/pull/1893)（spec 导出携带 prompt options）+ #1909/#1907 修复，Swift/Kotlin 与 web 端能力对齐是明确的持续投入方向。
- **Dashboard 深化方向**：[#1917](https://redirect.github.com/thesysdev/openui/pull/1917) 的 `@DateRange` 指向"日期过滤在浏览器端执行、模型少写 SQL"的产品决策，后续 dashboard 交互改进可能延续此模式。
- **Agentic 开发者体验**：[#1890](https://redirect.github.com/thesysdev/openui/pull/1890)（CLI 支持 coding agent）+ [#1912](https://redirect.github.com/thesysdev/openui/pull/1912)（CLI 测试）显示"AI 编码智能体作为一等 CLI 用户"是被正式支持的方向。
- **质量基建**：[#1918](https://redirect.github.com/thesysdev/openui/pull/1918) / [#1912](https://redirect.github.com/thesysdev/openui/pull/1912) 分别响应老 issue [#549](https://redirect.github.com/thesysdev/openui/issues/549) / [#554](https://redirect.github.com/thesysdev/openui/issues/554)，good-first-issue 转化机制运转良好，测试覆盖率扩张可能持续。

---

## 7. 用户反馈摘要

**痛点（来自真实使用场景）**：
- Python 数据工具 + pandas 工作流中缺失值（`NaN`）频发，此前直接导致整次工具调用失败（[#1903](https://redirect.github.com/thesysdev/openui/issues/1903)）——数据分析师用户的高频踩坑点。
- 前端团队在 jsdom 中对图表做单元测试时崩溃，且报错指向错误的排查方向（[#1767](https://redirect.github.com/thesysdev/openui/issues/1767)）——影响 CI 与测试体验。
- 比率/小数区间可视化中坐标轴刻度显示错误（[#1687](https://redirect.github.com/thesysdev/openui/issues/1687)）——影响仪表盘可信度。

**满意点**：
- Issue 一天内从报告到修复关闭的速度，以及**双份社区修复同日落地**（#1905 / #1911），并通过 [#1914](https://redirect.github.com/thesysdev/openui/pull/1914) 在 changelog 中正式署名——贡献者体验闭环良好，是社区健康的强信号。
- CLI 对 coding agent 场景的正式支持（#1890）契合用户以 AI 智能体搭建应用的日益增长的工作流。

---

## 8. 待处理积压

| 条目 | 积压时长 | 状态 | 建议 |
|---|---|---|---|
| [#1767](https://redirect.github.com/thesysdev/openui/issues/1767) 图表 jsdom 崩溃 | 10 天，**0 评论**，无 fix PR | OPEN | 急需 triage；修复方向较明确（惰性调用或文档化 stub `matchMedia`） |
| [#1687](https://redirect.github.com/thesysdev/openui/issues/1687) 小数刻度重复 | 19 天，2 评论，无 fix PR | OPEN | 建议指派维护者跟进 `numberTickFormatter` 精度逻辑 |
| [#1893](https://redirect.github.com/thesysdev/openui/pull/1893) native 1.3.1 发版 | OPEN 2 天 | 待合并 | **阻塞原生端发版**，建议优先评审 |
| [#1910](https://redirect.github.com/thesysdev/openui/pull/1910) changesets 版本 PR | 今日开启 | 待合并 | 触发下一次 npm 发版的开关，建议尽快评审 |
| 9 条待合并 PR 总体 | — | #1908（共享查询 fetch 生命周期，核心 lang-core 逻辑）、#1916、#1917 等均待评审 | 关注评审吞吐，避免积压 |

**关注提醒**：react-components 图表模块是当前唯一存在未修复 Bug 且无在途 fix PR 的区域（#1767、#1687），与今日密集的 dashboard/server 修复形成反差，建议维护者分配专项关注；同时 #1918 / #1912 两位新贡献者的首个 PR 建议尽快评审，以维持社区贡献转化势头。

---

*数据来源：GitHub Issues / PR / Releases API（截至 2026-12-10）。本报告基于公开仓库动态生成，"已合并/关闭"以仓库当前状态为准。*

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render 项目动态日报

**仓库**：[vercel-labs/json-render](https://github.com/vercel-labs/json-render) ｜ **日期**：2026-12-10 ｜ **数据窗口**：过去 24 小时

| 指标 | 数值 |
|---|---|
| Issue 更新 | 2（新增 0 / 关闭 2） |
| PR 更新 | 7（待合并 4 / 已合并·关闭 3） |
| 新版本发布 | 0 |
| 新增 Bug 报告 | 0 |
| 活跃贡献者 | PR 侧 3 人，Issue 报告侧 2 人 |

---

## 1. 今日速览

今日项目整体处于**发布前加固阶段**，活跃度中等偏高但以质量向工作为主。过去 24 小时无新增 Issue，2 条存量 Issue（[#355](https://redirect.github.com/vercel-labs/json-render/issues/355)、[#508](https://redirect.github.com/vercel-labs/json-render/issues/508)）全部闭环；PR 侧 7 条动态中 3 条关闭、4 条待审。Railly、ctate、lahfir 三人贡献了今日全部 PR 动作，工作重心集中在安全加固（URL scheme 白名单、CI Actions SHA 固定）、规范符合性（RFC 6902）与移动端响应式修复。**今日无新版本发布，"版本发布"一节省略**——已关闭的修复类 PR 预计将构成下一个版本的主体内容。需要留意的是：大型功能 PR [#438](https://redirect.github.com/vercel-labs/json-render/pull/438) 在 open 44 天后于昨日重新活跃，是当前最显著的评审积压。

**健康度小结**：Issue 闭环率 100%（2/2），新 Bug 增量为 0，PR 吞吐 3 关 / 4 开；短板在于单条 bug 的修复周期（#355 历时约 77 天）与长尾功能 PR 的评审响应。

---

## 2. 项目进展

### 今日关闭的 PR（3 条）

1. **[PR #558 fix(shadcn): make Grid and Stack responsive with min-w-0](https://redirect.github.com/vercel-labs/json-render/pull/558)** — Railly
   - 解决 `@json-render/shadcn` 的 `Grid` 在所有视口宽度渲染固定 `grid-cols-N`、且 `Grid`/`Stack` 均未设置 `min-w-0` 的问题（窄屏卡片被挤压、含表格等宽子元素时横向溢出）。
   - 关联 Issue [#355](https://redirect.github.com/vercel-labs/json-render/issues/355) 同步关闭，移动端布局问题正式闭环。

2. **[PR #556 docs(skills): address skill authoring audit fixes for core and react](https://redirect.github.com/vercel-labs/json-render/pull/556)** — Railly
   - 按 Anthropic Agent Skills 最佳实践修补 core/react 两个 skills：补齐 `npm install` 步骤、`AI_GATEWAY_API_KEY` 文档、统一 experimental 小节位置、补充基线 `evals/evals.json` 评测套件。
   - 关联 Issue [#508](https://redirect.github.com/vercel-labs/json-render/issues/508) 关闭。

3. **[PR #560 Harden CI workflows](https://redirect.github.com/vercel-labs/json-render/pull/560)** — ctate
   - 当日开、当日关：publish job 不再恢复 package-manager 缓存；所有 GitHub Actions 固定至 commit SHA，属典型供应链安全加固。

### 推进评估

三条关闭 PR 分别覆盖 **UI 修复 → 文档合规 → CI 安全**，均为零破坏性、可安全进入下个 patch/minor 版本的工作。配合在审的 [#557](https://redirect.github.com/vercel-labs/json-render/pull/557)（核心路径校验）与 [#559](https://redirect.github.com/vercel-labs/json-render/pull/559)（URL 安全校验），项目本周期完成"外围清障"；下一步发布节奏大概率取决于这两条核心加固 PR 的过审速度。Issue 侧清掉了 77 天与 14 天两条积压，积压面收窄明显。

---

## 3. 社区热点

今日社区讨论热度整体偏低——两条被关闭 Issue 均 0 评论 0 👍，走的是"高质量报告 → 直接修复"的低噪音路径。活跃条目集中在 PR 侧：

- **[PR #438 feat: add compact JSON generation and playground mode](https://redirect.github.com/vercel-labs/json-render/pull/438)** — lahfir，10-27 提出、12-09 更新
  今日唯一"复活"的长线功能讨论。核心诉求：让模型按 catalog 约束生成嵌套紧凑 JSON（免去手写 element ID 与引用），配合增量编译与带响应式预览的 Playground，直指 json-render 使用中的两大真实成本：**token 开销与生成等待**。
- **[PR #561 feat(mcp): stream partial tool input in useJsonRenderApp](https://redirect.github.com/vercel-labs/json-render/pull/561)** — lahfir，今日新开
  解决 MCP 宿主流式传输 tool input 期间 iframe 空白的问题，让 hook 暴露 `partialSpec` / `streaming` 状态。诉求同样是**感知延迟**——用户希望在结果完成前看到渐进渲染。

**信号解读**：两条热点均指向"流式/渐进渲染 + 更紧凑的生成格式"，说明用户核心痛点已从"能不能渲染"转移到"生成过程快不快、贵不贵"。

---

## 4. Bug 与稳定性

今日**无新增 Bug / 崩溃 / 回归报告**。存量问题按严重程度排列：

| 严重度 | 问题 | 状态 | 关联 Fix |
|---|---|---|---|
| 高（安全，主动识别） | 组件包所有 URL prop 缺 scheme 白名单，`javascript:`、`data:` 等危险 scheme 可被注入渲染（[PR #559](https://redirect.github.com/vercel-labs/json-render/pull/559) 主动发现） | 修复 PR 在审 | #559：新增 `sanitizeUrl` / `isSafeUrl`，默认放行 http/https/mailto/tel/相对路径，集成方可扩展白名单 |
| 中（数据正确性） | `getByPath` / `setByPath` / `addByPath` / `removeByPath` 及 state-store setter 接受非法 RFC 6902 数组索引（`"1foo"`、`"01"`、`"1.5"`、`"-1"`、不安全整数），可能造成静默数据错乱 | 修复 PR 在审 | [PR #557](https://redirect.github.com/vercel-labs/json-render/pull/557)：规范化索引校验（`"0"` 或 `/^[1-9]\d*$/` 且在安全整数范围内） |
| 中（移动端 UI） | [Issue #355](https://redirect.github.com/vercel-labs/json-render/issues/355)：Grid/Stack 固定列宽、无 `min-w-0`，~390px 视口下卡片挤压/横向溢出 | **已修复闭环** | [PR #558](https://redirect.github.com/vercel-labs/json-render/pull/558) 已关闭 |
| 低（工程） | CI 供应链加固 | **已完成** | [PR #560](https://redirect.github.com/vercel-labs/json-render/pull/560) |

**稳定性观察**：无崩溃类报告。最值得强调的风险项是 URL 注入面——在 #559 合入前，建议集成方避免将不可信输入直接送入 URL 类 prop。

---

## 5. 功能请求与路线图信号

- **[PR #561](https://redirect.github.com/vercel-labs/json-render/pull/561) MCP 流式部分输入渲染**：直接改善 `useJsonRenderApp` 首屏体验，作者为高频贡献者且与 #438 同属渐进渲染主题，**纳入下一版本概率较高**。
- **[PR #438](https://redirect.github.com/vercel-labs/json-render/pull/438) Compact JSON 生成 + Playground**：挂起 6 周后重新活跃。若合入将影响默认生成格式与编译管线，属**行为级变更**，预计进入 minor 而非 patch 版本。
- **[PR #559](https://redirect.github.com/vercel-labs/json-render/pull/559) URL scheme 默认白名单**：对已依赖非默认 scheme 的集成方是行为变更（需显式扩展白名单），合入时应在 changelog 标注。
- **下一版本画像**：已关闭的 3 条 PR（响应式 + skills 文档 + CI 加固）构成 patch 级内容主体；若 #557、#559 快速过审，下个版本的叙事将是"**安全与稳定性**"。

---

## 6. 用户反馈摘要

> 本期 Issue 评论数均为 0，以下反馈提炼自 Issue 正文。

- **hamzaPixl**（[#355](https://redirect.github.com/vercel-labs/json-render/issues/355)）：真实移动端痛点——~390px 视口下 Grid 布局被挤压、宽子元素（表格）导致横向溢出。反馈质量高：附版本号（`@json-render/shadcn` 0.21.0）并直接定位到 `grid-cols-N` 映射代码。隐含不满：**shadcn 包移动端适配长期缺位**（报告到修复约 77 天）。
- **peterostrander2**（[#508](https://redirect.github.com/vercel-labs/json-render/issues/508)）：以 Anthropic Agent Skills 官方最佳实践为基准审计已安装 skills，指出缺安装命令、缺 `AI_GATEWAY_API_KEY` 文档、experimental 小节位置不一致、缺 evals 基线。诉求：让 skills **更好地被 AI agent 自动消费**——侧面印证 json-render 已进入 agent/AI 助手工作流的实际生产使用。
- **正面信号**：两条外部反馈均在零追问情况下闭环，问题响应机制顺畅；但社区深度讨论氛围仍偏弱，交互主要发生在"报告者 ↔ 修复者"之间。

---

## 7. 待处理积压

- **[PR #438](https://redirect.github.com/vercel-labs/json-render/pull/438)（open 44 天）**：大型功能 PR，无关联 Issue，评论数据缺失。建议维护者给出明确评审计划，或拆分为"catalog 约束生成 / 增量编译 / Playground"可分批合入的子 PR，并注意与 [PR #561](https://redirect.github.com/vercel-labs/json-render/pull/561) 在渲染管线上的耦合。
- **[PR #557](https://redirect.github.com/vercel-labs/json-render/pull/557) / [PR #559](https://redirect.github.com/vercel-labs/json-render/pull/559) / [PR #561](https://redirect.github.com/vercel-labs/json-render/pull/561)**（open 1–2 天）：尚不构成积压，但 3 条在审 PR 并行，**维护者评审带宽**是近期交付速度的关键变量。
- **响应周期预警**：#355 从报告（09-23）到修复（12-09）历时约 77 天，建议对 UI/移动端类问题在 triage 阶段提级，避免同类问题再次形成长尾。
- 本周期数据中未见 30 天以上无响应的其他 open Issue/PR（以仓库实际状态为准）。

---

## 数据与口径说明

- "已合并/关闭"统计未区分 merge 与 close：[#556](https://redirect.github.com/vercel-labs/json-render/pull/556)、[#558](https://redirect.github.com/vercel-labs/json-render/pull/558) 的关闭伴随关联 Issue（#508、#355）同步闭环，推断为合并落地；[#560](https://redirect.github.com/vercel-labs/json-render/pull/560) 当日开当日关，推测为快速合并。
- PR 评论数在数据源中缺失，本报告未据此做热度排序；部分 PR 描述存在截断，细节以原文为准。

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目动态日报

**日期：2026-12-10 | 数据源：github.com/CopilotKit/CopilotKit**

| 核心指标 | 数值 | 环比信号 |
|---|---|---|
| Issue 更新 | 18 条（新开/活跃 1，关闭 17） | 关闭/新增比 17:1，清障日 |
| PR 更新 | 69 条（待合并 36，合并/关闭 33） | 当日新开 6 个（#8751–#8756） |
| 新版本发布 | 0 | v2.0.0 主线（#8185）持续活跃 |

---

## 1. 今日速览

CopilotKit 今日呈现典型的**高强度清障日**特征：17 条 Issue 被集中关闭、仅 1 条新开，积压问题被批量清理；PR 侧 33 条合并/关闭、6 条新开，吞吐量处于高位。无新版本发布，但 [PR #8185 "2.0.0"](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185) 今日持续更新，且连接生命周期三连 PR 栈（#8747/#8748/#8749）明确以 2.0.0 为 base 落地，**预示 2.0.0 正在收口**。唯一的负面信号是付费功能 CopilotKit Intelligence 出现新的权益解析故障（[#8746](https://redirect.github.com/CopilotKit/CopilotKit/issues/8746)），尚无关联修复 PR，需团队尽快响应。整体判断：维护活跃度高、社区贡献者多元、版本工程推进有序。

## 2. 版本发布

今日**无新版本发布**。重点关注：[#8185 "2.0.0"](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185)（2026-11-03 开出，标注 WIP）今日仍有更新；当日关闭的 suggestions 修复 PR（#8747）明确写着 "Base: `2.0.0`"，说明 reconnect / runtimeStatus 等新 API 将随 2.0.0 一并放出，用户可提前关注迁移影响。

## 3. 项目进展

**当日落地（关闭/合并）：**

- **v2 连接生命周期三连 PR 栈**：[#8747](https://redirect.github.com/CopilotKit/CopilotKit/pull/8747)（移除 suggestions 配置后残留 chips 的修复）、[#8748](https://redirect.github.com/CopilotKit/CopilotKit/pull/8748)（新增 `CopilotKitCore.reconnect()` 重连 API）、[#8749](https://redirect.github.com/CopilotKit/CopilotKit/pull/8749)（`useCopilotKit()` 返回 `runtimeStatus` / `isRuntimeReady`）。三者共同补齐了 v2 运行时的连接状态管理，是 2.0.0 的核心增量。
- **A2UI v0.9 解析修复**：[#8756](https://redirect.github.com/CopilotKit/CopilotKit/pull/8756) 将 `@standard_ui/*` 全系从 0.5.1 升至 0.6.0，修复 v0.9 消息被静默当作 1.0 解析（`path` 绑定、`variant` 等错乱）的问题。当日开出当日关闭，节奏很快。
- **Angular 可视化回归测试落地**：[#8752](https://redirect.github.com/CopilotKit/CopilotKit/pull/8752) / [#8412](https://redirect.github.com/CopilotKit/CopilotKit/pull/8412) 关闭，完成 [#6641](https://redirect.github.com/CopilotKit/CopilotKit/issues/6641) 的诉求。值得称赞的细节：因 Git LFS 限制，维护者以 #8752 重开社区贡献者 @​chang-amy 的 #8412 并**保留其原始作者署名**——这是社区协作的正面示范。
- **Inspector 健壮性**：[#8271](https://redirect.github.com/CopilotKit/CopilotKit/pull/8271) 将 header 解析失败显式暴露到 Inspector UI。

**在途推进（仍 Open）：**

- **文档大改造 7-PR 栈**持续推进：[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)（站内搜索按页面分级排序）、[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)（Vue/Angular/RN/React SPA 各框架独立 quickstart）、[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)（Python quickstart 补全含安全细节）、[#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456)（Vue 子代理委托日志示例）、[#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483)（整栈预览聚合）。
- 新开的示例打磨 PR [#8753](https://redirect.github.com/CopilotKit/CopilotKit/pull/8753)（六个示例 demo 端到端跑通、统一视觉规范）。
- 基建修复：[#8754](https://redirect.github.com/CopilotKit/CopilotKit/pull/8754)（修复 renovate 无效 matchManagers 配置，恢复依赖自动更新流水线）、[#8755](https://redirect.github.com/CopilotKit/CopilotKit/pull/8755)（Go 版 runtime 补 `Access-Control-Allow-Credentials`，支持 HTTP-only cookie 跨域鉴权）。

**进展评估**：今日关闭的 PR 覆盖核心 API、生成式 UI、测试基建、文档四大线，17:1 的 Issue 关闭比意味着 Bug 积压净减少，项目整体向前推进幅度显著。

## 4. 社区热点

- **[#8746 Intelligence memory 权益故障](https://redirect.github.com/CopilotKit/CopilotKit/issues/8746)（今日唯一新开 Issue，OPEN）**：付费 Developer 计划组织的记忆功能解析为 "not entitled"，用户在**两个组织上复现**，并附上了 org/project ID，明确表示"我这边已无可排查项"。这直接打击付费用户信任，是当前最需要官方回应的议题。
- **[#8728 Svelte 聊天重复消息 id 白屏](https://redirect.github.com/CopilotKit/CopilotKit/issues/8728)**：报告者同时表达了对 Svelte 移植落地（`@copilotkit/svelte` 0.1.x）的真诚好评——"really nice to see it land"，说明多框架扩展战略正在收获社区好感，但 React/Vue/Svelte 间行为不一致是新的痛点来源。
- **[#8263 确认卡挂起时消息"消失"](https://redirect.github.com/CopilotKit/CopilotKit/issues/8263)**：HITL（human-in-the-loop）场景下，确认卡未回答时发送的后续消息不再显示，用户感知近似数据丢失。HITL 是 CopilotKit 的招牌能力，此类边缘用例值得重点回归。
- **Mastra 集成长尾议题集中关闭**：[#2247](https://redirect.github.com/CopilotKit/CopilotKit/issues/2247)（2025-07-29 提出，悬置约 16 个月后关闭，5 条评论）与 [#3065](https://redirect.github.com/CopilotKit/CopilotKit/issues/3065) 均指向"API 以 Agent 为中心、缺乏 workflow 级对接"的诉求。Mastra 用户群体的集成需求是持续存在的路线图信号。

## 5. Bug 与稳定性

按严重程度排列：

| 严重度 | Issue | 状态 | 摘要 | 修复情况 |
|---|---|---|---|---|
| 🔴 高 | [#8746](https://redirect.github.com/CopilotKit/CopilotKit/issues/8746) | **OPEN** | 付费 Intelligence memory 权益解析失败，跨两个组织复现 | ⚠️ **暂无关联修复 PR**，需团队响应 |
| 🟠 中高 | [#8728](https://redirect.github.com/CopilotKit/CopilotKit/issues/8728) | CLOSED | Svelte 聊天遇重复消息 id 抛 `each_key_duplicate`，整页白屏（React/Vue 会去重） | 已关闭 |
| 🟠 中高 | [#8263](https://redirect.github.com/CopilotKit/CopilotKit/issues/8263) | CLOSED | HITL 确认卡挂起期间，用户新消息不可见 | 已关闭 |
| 🟡 中 | [#8261](https://redirect.github.com/CopilotKit/CopilotKit/issues/8261) | CLOSED | A2UI 未注册组件在生产环境向终端用户暴露 "Unknown component" 调试文本 | 已关闭 |
| 🟡 中 | [#8272](https://redirect.github.com/CopilotKit/CopilotKit/issues/8272) | CLOSED | `render_ui` 全部操作被拒时仍返回 "rendered"，误导 agent 决策 | 已关闭 |
| 🟡 中 | [#8693](https://redirect.github.com/CopilotKit/CopilotKit/issues/8693) | CLOSED | sdk-python 中间件把块列表 system message 发成 `repr` 字符串 | 已关闭 |
| 🟡 中 | [#8643](https://redirect.github.com/CopilotKit/CopilotKit/issues/8643) | CLOSED | Quickstart 锁定 `@ag-ui/client@1.0.2`，示例 route 无法通过 tsc（上手阻断） | 已关闭 |
| 🟢 低 | [#8681](https://redirect.github.com/CopilotKit/CopilotKit/issues/8681) | CLOSED | Angular/Svelte 拖拽选中文本误触发文件拖放遮罩（#8473 的后续） | 已关闭 |
| 🟢 低 | [#8218](https://redirect.github.com/CopilotKit/CopilotKit/issues/8218) | CLOSED | channels-core 每轮输出 `clone() dropped resolvingPeerCeiling` 警告噪音 | 已关闭 |
| 🟢 低 | [#8251](https://redirect.github.com/CopilotKit/CopilotKit/issues/8251)、[#8239](https://redirect.github.com/CopilotKit/CopilotKit/issues/8239) | CLOSED | Intelligence 重复遥测警告；Inspector 对比度/可访问名称不达标 | 已关闭 |

**说明**：今日展示的 20 个 PR 仅覆盖 69 个更新中的部分，多数 Issue 关闭所对应的修复 PR 未在展示范围内显式出现；唯一确定性映射是 #6641 → [#8752](https://redirect.github.com/CopilotKit/CopilotKit/pull/8752)。**唯一待响应的高危项是 #8746**。

## 6. 功能请求与路线图信号

- **请求即落地**：[#6641](https://redirect.github.com/CopilotKit/CopilotKit/issues/6641)（Angular 可视化回归测试）于当日由 #8752 实现，且该 Issue 标记 "reserved for students"——项目存在**学生贡献者计划**并将社区请求定向转化为任务，是健康的路线图运转机制。
- **连接韧性将成为 2.0.0 卖点**：[#8561](https://redirect.github.com/CopilotKit/CopilotKit/issues/8561)（`lastSeenEventId` 透传给 `AgentRunner.connect`）今日关闭，与 #8748 `reconnect()`、#8749 `runtimeStatus`/`isRuntimeReady` 相互呼应——自托管 runtime 的断线重连与状态感知明显是下一个版本的投入方向。
- **A2UI 格式快速演进**：#8756 显示生成式 UI 协议从 v0.9 → 1.0 的适配已跟上，`render_ui` 相关误报问题（#8272）同步关闭，generative UI 线保持活跃迭代。
- **模型与语言广度**：[#7885](https://redirect.github.com/CopilotKit/CopilotKit/pull/7885)（MiniMax Flash + reasoning 保持）在途；#8755 证实 **runtime-go** 是一条真实的扩展线（Go 版运行时的 CORS 凭证支持）。
- **Mastra workflow 集成**（#2247/#3065）：诉求明确且持续，两个长尾 Issue 今日关闭但去向（解决/搁置）不明，建议在路线图中给出明确表态。

## 7. 用户反馈摘要

- **正面**：Svelte 移植获得社区真诚认可（#8728）；Angular 升级与 Lucide 迁移的人工检查痛点被测试基建回应（#6641）；维护者保留社区贡献者署名的做法（#8752）提升贡献意愿。
- **痛点**：① 付费权益故障无自助排查路径，用户挫败感强烈（#8746："cannot find anything on my side left to fix"）；② Quickstart 与文档准确性反复被点名——依赖版本过期导致类型检查失败（#8643）、RN 侧栏链接到仅浏览器可用的页面（#8684）；③ 多框架（React/Vue/Angular/Svelte）行为不一致正在成为新的 bug 来源（#8681、#8728）；④ HITL 确认卡与消息流的交互边缘用例（#8263）影响真实生产体验。
- **典型使用场景**：Mastra workflow 编排用户、自托管 runtime 用户、以 HTTP-only cookie 做鉴权的 Angular 用户、deepagents 类多块 system message 的 sdk-python 用户——用户群已显著超出 React 生态核心圈。

## 8. 待处理积压

| 项目 | 悬置时长 | 提醒 |
|---|---|---|
| [#8746](https://redirect.github.com/CopilotKit/CopilotKit/issues/8746)（OPEN） | 0 天 | 付费功能阻断，**建议今日内官方跟进**，避免付费用户流失 |
| [#7885](https://redirect.github.com/CopilotKit/CopilotKit/pull/7885) MiniMax Flash | ~51 天（10-20 开出） | 完整方案+测试已就绪，长期未合并，贡献者动力易流失 |
| [#8256](https://redirect.github.com/CopilotKit/CopilotKit/pull/8256) 虚拟化聊天位置保持 | ~33 天（11-07 开出） | 影响 v2 虚拟化聊天的核心阅读体验 |
| [#8185](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185) "2.0.0" | ~37 天 | WIP 主线，建议给出发布时间窗预期 |
| 文档 7-PR 栈（[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) / [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) / [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) / [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) / [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483)） | ~3 周 | 审查负担大，建议分批收编，避免栈底 PR 长期漂移 |
| [#8599](https://redirect.github.com/CopilotKit/CopilotKit/pull/8599) 流中 RUN_ERROR 遥测 | 11 天 | 遥测准确性问题，影响线上故障归因 |
| 今日新开 PR（[#8751](https://redirect.github.com/CopilotKit/CopilotKit/pull/8751) / [#8753](https://redirect.github.com/CopilotKit/CopilotKit/pull/8753) / [#8754](https://redirect.github.com/CopilotKit/CopilotKit/pull/8754) / [#8755](https://redirect.github.com/CopilotKit/CopilotKit/pull/8755)） | 0 天 | 等待首轮 review |

**健康度总结**：Issue 净关闭 16 条、PR 双向高吞吐、社区贡献者持续涌入、学生任务计划运转正常——项目处于**强维护、高活跃**状态；短期风险集中在付费权益故障（#8746）的响应速度与 2.0.0 的发布节奏透明度。

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*