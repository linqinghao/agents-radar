# 生成式 UI 生态日报 2026-12-04

> Issues: 43 | PRs: 101 | 覆盖项目: 4 个 | 生成时间: 2026-12-04 00:20 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告

**数据窗口**：2026-12-03 ~ 12-04（各项目过去 24 小时快照）｜**覆盖项目**：a2ui / OpenUI / json-render / CopilotKit

---

## 1. 生态全景

生成式 UI 赛道当前处于**规模化扩张与工程化沉淀并行**的阶段：四个头部项目同日合计 **144 条 Issue/PR 活动、7 个版本发布**，无一停滞。技术主线方面，“React 单一前端”格局已被实质性打破——Svelte 5、Rust、Python、Dart、Swift 均在本期出现实际交付或在途工程，多框架/多语言正从差异化卖点变为行业基线。应用边界同步外扩：生成式 UI 不再只嵌入自家 Web 应用，而是进入 MCP host 客户端（Claude for Android 实测）、agent 协作工作区以及 Slack/邮件等渠道。共性隐忧同样清晰——**维护者 review 吞吐普遍落后于贡献者产出**，四个项目中三个存在显著合并积压（a2ui 待合并 41 个、CopilotKit 24 个、json-render 修复全部就绪但当日合并数为 0）。

## 2. 各项目活跃度对比

| 项目 | Issue 更新 | 新开 / 关闭 | PR 更新 | 待合并 / 已处理 | Release | 一句话判读 |
|---|---|---|---|---|---|---|
| **a2ui** | 32 | 20（新开/活跃）/ 12 | 50 | 41 / 9 | 0 | 总量最大，深度重构期，review 积压比 4.5:1 |
| **CopilotKit** | 2 | 1 / 1 | 34 | 24 / 10 | 2 | PR 动能最强，完成 Svelte 里程碑交付 |
| **OpenUI** | 2 | 0 / 2 | 12 | 7 / 5 | 5（均为 patch） | 量最小但转化率最高，发版机器高速运转 |
| **json-render** | 7 | 0 / 0* | 5 | 4 / 1 | 0 | 修复 100% 就绪但零合并，卡在审查关口 |

\* json-render 的 7 条 Issue 更新全部为存量 issue（10-03 ~ 11-14 创建）被修复 PR 交叉引用激活，非新问题涌入。

**解读**：① a2ui 是唯一 Issue 侧高活跃项目（问题输入与修复输出双高），呈“质量基建期”特征；② OpenUI 活动量最小，却是唯一实现“活动完全转化为发版”的项目（Issue 当日清零 + 5 版本落地）；③ 从 Issue/PR 编号量级看历史体量：CopilotKit（#86xx）> a2ui（#45xx）> OpenUI（#17xx）> json-render（#5xx），CopilotKit 与 a2ui 属存量规模最大的两个生态。

## 3. 共同关注的功能方向

**① 多框架 / 多语言运行时**（参与度最广，4 个项目中 3 个重度投入）
- **a2ui**：Zod 解耦成文规划（#2160，17 评论的架构级头部 issue，摆脱 `zod ^3.25` 绑定）；Dart/Swift/Python SDK 与蓝图对齐；Solid 渲染器请求（#4500，已关闭未实现）
- **OpenUI**：Rust 运行时官方收录（59/59 一致性测试）；Python server（#1742）前置依赖已解锁
- **CopilotKit**：Svelte 5 集成首发（2 年 8 个月诉求兑现）；Flutter / React Native quickstart 在途
- json-render 保持 React + email/Slack 渠道聚焦，未参与框架扩张

**② Agent 工具链与 MCP / host 客户端集成**（最强烈的行业共振）
- **a2ui**：`@a2ui/embed` MCP Apps 七连 PR（server 入口 → iframe 运行时 → host-authored 模式）；#4440 用户在 **Claude for Android** 实测，生产客户端已验证
- **OpenUI**：`dashboards.tools()` 官方接管 agent 工具的命名/schema/规则；采用方 Commonly 将 agent 卡片用于团队协作工作区
- **CopilotKit**：AG-UI 协议深度绑定 + Claude Managed Agents 遥测升级链路（#8635/#8633）
- **json-render**：docs chat 经 AI Gateway 路由，属基建侧弱信号

**③ Fail-loud：静默失败的零容忍**（用户措辞高度一致）
- **json-render** 最典型：三个 issue 出现 "silently / no error or warning" 措辞（#459/#460/#467）
- **OpenUI**：#1795 所有 worker 失败被统一包装为 `CreateError`，排障困难
- **a2ui**：#4401 要求 Dart 错误信息携带字段路径；conformance 错误统一化（#4587/#4588）
- **CopilotKit**：Worker 构建不做 typecheck 导致 CI 误报绿色

**④ 文档质量与 LLM 可读性**
- **CopilotKit**：7+ 堆叠 PR 核验 1,028 页文档、2,704 个代码块、431 页 Playwright 逐页端到端验证
- **OpenUI**：文档从 Context7 切换至官方 agent skill + LLM 友好格式（#1792）
- **a2ui**：embed 系列文档（#4403）随功能 PR 在途

## 4. 差异化定位分析

| 项目 | 定位层级 | 功能侧重 | 目标用户 | 技术路线 |
|---|---|---|---|---|
| **a2ui** | **协议 / 规范层** | 蓝图（blueprint）、conformance 测试、跨语言 SDK 一致性 | 渲染器实现者、SDK/框架适配方、需要协议级互操作的团队 | 规范先行（v0.9/v1.0）+ 测试驱动多语言对齐，栈式 PR、工程纪律最强 |
| **OpenUI** | **Agent 工具平台层** | server 端工具标准化（`dashboards.tools()`）、多语言 runtime、一致性测试收录 | 用 TS/Python/Rust 构建 agent 后端与 dashboard 的开发者 | TS 核心 + 官方工具链 + 社区语言移植官方收录，changesets 自动发版 |
| **json-render** | **渲染库层** | JSON → React/邮件/Slack 多渠道渲染、directives/i18n | 将 LLM 结构化输出渲染到多渠道的集成方 | 单渲染引擎 + 渠道适配器，轻量库形态 |
| **CopilotKit** | **应用框架层** | Chat/agent 前端组件、Copilot Runtime、AG-UI 协议、多前端矩阵 | 在产品中内嵌 AI 副驾驶/agent 的应用团队 | React 起家 → AG-UI 协议化 → 多前端扩张（Svelte/Flutter/RN） |

**生态位判断**：四者并非直接竞品，而是构成栈的分层——CopilotKit 做应用框架、OpenUI 做工具平台、json-render 做渲染库、a2ui 做底层协议。值得关注的潜在交点是**组件 catalog 抽象**：a2ui v1.0 的 custom catalog（#4512 实现者反馈）与 json-render 的 `catalog.validate()` 属同一问题的不同层级解法，未来存在规范互吃的可能。

## 5. 社区热度与成熟度

| 维度 | a2ui | CopilotKit | OpenUI | json-render |
|---|---|---|---|---|
| 活跃总量 | ★★★★★（82） | ★★★★（36） | ★★★（14） | ★★（12） |
| 发布节奏 | 0 | 2 | **5** | 0 |
| 响应速度 | 当日报告当日修复（#4559） | 当日发现→弃用→修复→再发版 | Issue 当日清零 | ⚠️ 6/7 issue 零官方评论 |
| 积压风险 | 41 个待合并 PR（两大主线占 1/3） | docs 栈 7 个堆叠 PR + #7887 挂起 6 周 | 数据丢失级修复 #1759 等待 5 天 | #378 挂起 2 个月 |
| 阶段判断 | **规范沉淀期**（质量基建） | **规模化扩张期** | **高效快速迭代期** | **修复停滞期**（缺消化而非缺产出） |

**三个结构性观察**：

1. **CopilotKit 出现成熟生态的典型标志**——社区维护包（`@copilotkit/svelte` 由社区交付而非官方排期）、自动化发布机器人、2 年 8 个月的诉求被社区力量兑现。首发质量短板（0.1.0 当天不可用）在 24 小时内完成“发现→弃用→修复→再发布”闭环，响应力优秀。
2. **a2ui 呈“贡献产出 > 消化能力”的剪刀差**：Issue 关闭/新开 0.6:1、PR 待合并 4.5:1。单日 10 个栈式 PR 的工程纪律罕见，但 4,102 行单文件重构 + 跨语言同步改动的 review 负担极重，两三条主线的合并进度将直接决定未来两周节奏。
3. **json-render 是“单点维护者风险”的样本**：社区质量极高（锁版本 repro 脚本、行号级定位、双用户跨月独立复现同一缺陷），贡献者单日交付 100% 修复覆盖率，但 6/7 issue 零官方互动、0 合并。社区在等待一个 review 窗口。另需注意 OpenUI 的 #1793 广告质疑事件——开源渲染层出现商业内容的容忍度极低，虽当日分诊关闭，仍建议公开澄清以避免信任损耗二次发酵。

**共性正面信号**：四个项目的 bug 报告普遍来自深度集成的一线开发者（a2ui #4519 直接给出根因、OpenUI Rust 移植全量过测后求收录），社区由专业集成者而非围观用户构成。

## 6. 值得关注的趋势信号

**信号一：多语言/多框架从卖点变为基线**
证据：Svelte 首发、Rust 官方收录（24 小时内落地）、Dart/Swift/Python SDK 对齐、Zod 解耦立项。
→ **参考**：选型时“框架锁定风险”权重可以下调；做语言移植的团队仍有官方收录窗口期，完成一致性测试是敲门砖。

**信号二：生成式 UI 的分发渠道正迁移到“agent 所在之处”**
证据：Claude for Android 实测 MCP Apps、Commonly 的 agent 工作区、iframe 沙箱/CSP 适配 PR。
→ **参考**：宿主兼容性（MCP host、聊天客户端嵌入）应进入 CI 测试矩阵；“降级安全”（degradation safe）是嵌入场景的真实刚需。

**信号三：Agent 工具 schema 的所有权从应用层上移到平台层**
证据：OpenUI `dashboards.tools()` 官方接管命名/描述/规则，应用从手写三件套迁移。
→ **参考**：手写 agent 工具的应用应预留官方工具化后的迁移路径；跟随平台升级可降低 prompt 漂移成本。

**信号四：静默失败是当前第一体验痛点**
证据：跨项目一致的 "silently" 措辞、统一错误包装致排障困难、错误缺字段路径。
→ **参考**：渲染/校验层需显式 warning + 具体错误路径（json-render #515 的未知组件警告机制可作模式参考）；集成时切勿假设“没报错就是渲染对了”。

**信号五：文档正在为 LLM 而写**
证据：LLM 友好文档切换、1,028 页人工核验、docs chat 默认模型按成本/延迟取舍。
→ **参考**：文档结构直接影响 agent 生成 UI 的正确率，应将“LLM 能否从文档正确推断 schema”纳入 API 质量标准。

**信号六：维护者带宽是全生态最稀缺资源**
证据：a2ui 41 个待合并、json-render 100% 修复就绪零合并、OpenUI 数据丢失级修复等 5 天、CopilotKit 功能 PR 挂 6 周。
→ **参考**：依赖未合并修复时需评估 fork/自 patch 成本；向项目贡献时，小颗粒、自包含的 PR（本期 OpenUI 外部贡献者的处理方式）被消化概率显著更高。

---

*数据附注：本报告基于四个项目 2026-12-03~04 的 GitHub 快照，单日数据存在噪声（如贡献者集中提交、bot 活动）；合并/关闭状态反映快照时点，各项目数据口径详见各源日报。*

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报

**仓库**：[a2ui-project/a2ui](https://github.com/a2ui-project/a2ui) | **日期**：2026-12-04 | **数据周期**：过去 24 小时

---

## 1. 今日速览

过去 24 小时项目共产生 **82 项 Issue/PR 活动**（Issue 更新 32 条：新开/活跃 20、关闭 12；PR 更新 50 条：待合并 41、合并/关闭 9），**无新版本发布**。项目处于高活跃度状态，呈现三条清晰主线：**conformance 测试基础设施重构**（贡献者 nan-yu 单日提交约 10 个栈式 PR）、**@​a2ui/embed MCP Apps 生态集成**（josemontespg 的 7 PR 功能系列持续在途）、以及**跨语言核心 SDK 与蓝图对齐**（gspencergoog 密集开 issue 并同步修复）。健康度方面：Issue 关闭/新开比约 0.6:1，积压小幅上升，但多个问题实现"当日报告、当日修复"（如 [#4559](https://redirect.github.com/a2ui-project/a2ui/issues/4559)），响应速度良好；需关注的是 41 个待合并 PR 对应仅 9 个合并/关闭，review 吞吐存在瓶颈。

## 2. 版本发布

本期无新版本发布。

## 3. 项目进展

### 已合并/关闭的 PR（数据周期内共 9 个，以下为展示数据中可确认的 2 个）

- **[#4560](https://redirect.github.com/a2ui-project/a2ui/pull/4560) fix(python/agent): skill frontmatter 字符串加双引号** —— 修复同日报告的 [#4559](https://redirect.github.com/a2ui-project/a2ui/issues/4559)：`Skill.to_markdown()` 用 `yaml.dump()` 写 frontmatter 时，`1e3`、`0o17` 等在 YAML 1.1 中是字符串、YAML 1.2 中是数字的值未加引号，导致解析歧义。**当日报告当日合并修复，闭环速度值得肯定**。
- **[#4557](https://redirect.github.com/a2ui-project/a2ui/pull/4557) docs(spec): 修正 v0.9 / v0.9.1 协议文档中 checks 示例** —— 示例写法与 `common_types.json` 的 `CheckRule`（要求 `condition` + `message`）不符，属于文档正确性修复。

### Issue 关闭信号（对应能力推进）

12 个关闭 Issue 中多数有明确完成痕迹：[#4376](https://redirect.github.com/a2ui-project/a2ui/issues/4376)（Dart conformance 测试全覆盖，清单内 3 个 PR 全部完成）、[#4555](https://redirect.github.com/a2ui-project/a2ui/issues/4555)（web_core 拒绝 v1.0 `@`-前缀 mixin）、[#4525](https://redirect.github.com/a2ui-project/a2ui/issues/4525)（`preserveNull` 缺失）、[#4440](https://redirect.github.com/a2ui-project/a2ui/issues/4440)（Claude for Android 嵌入资源问题）、[#3289](https://redirect.github.com/a2ui-project/a2ui/issues/3289)（Dart SDK 下限）等；另有一条推广性 spam Issue [#4518](https://redirect.github.com/a2ui-project/a2ui/issues/4518) 被及时清理。

### 在途主线（41 个待合并 PR 的构成）

1. **Conformance 基础设施重构（nan-yu，单日约 10 个栈式 PR）**：[#4578](https://redirect.github.com/a2ui-project/a2ui/pull/4578)（拆分 Python conformance runner，含 4,102 行单文件重构）为基础，栈式推进 [#4581](https://redirect.github.com/a2ui-project/a2ui/pull/4581)（v0.8 子引用误读修复）→ [#4582](https://redirect.github.com/a2ui-project/a2ui/pull/4582)（将 per-call `validationConfig` 与 `MessageProcessor.catalogs` 升级为核心蓝图要求）→ [#4584](https://redirect.github.com/a2ui-project/a2ui/pull/4584)（Python 实现）/ [#4585](https://redirect.github.com/a2ui-project/a2ui/pull/4585)（Swift 实现）；另有 [#4587](https://redirect.github.com/a2ui-project/a2ui/pull/4587)、[#4588](https://redirect.github.com/a2ui-project/a2ui/pull/4588)、[#4592](https://redirect.github.com/a2ui-project/a2ui/pull/4592) 统一 case runner 与错误匹配，[#4579](https://redirect.github.com/a2ui-project/a2ui/pull/4579)/[#4580](https://redirect.github.com/a2ui-project/a2ui/pull/4580) 清理 pre-1.0 降级变体的冗余测试。**⚠️ 风险提示**：#4585 作者注明未在 macOS 本地构建，仅以 Linux + OpenCombine 替代方案验证，合入前建议在 macOS CI 复核。
2. **@​a2ui/embed MCP Apps 系列（josemontespg，7 个 PR 在途）**：[#4297](https://redirect.github.com/a2ui-project/a2ui/pull/4297)（wire contract）→ [#4298](https://redirect.github.com/a2ui-project/a2ui/pull/4298)（`mcp/server` 入口）→ [#4300](https://redirect.github.com/a2ui-project/a2ui/pull/4300)（`a2ui-embed` 单文件 HTML 构建命令）→ [#4299](https://redirect.github.com/a2ui-project/a2ui/pull/4299)（iframe 运行时，含 CSP/沙箱适配）→ [#4334](https://redirect.github.com/a2ui-project/a2ui/pull/4334)（app 内 Markdown 渲染）→ [#4504](https://redirect.github.com/a2ui-project/a2ui/pull/4504)（`mcp/express` host-authored 模式）→ [#4403](https://redirect.github.com/a2ui-project/a2ui/pull/4403)（文档）。

**整体评估**：表面合并量不大（9 个），但 50 条 PR 活动表明项目正处于"质量基建 + 生态扩张"的双轨推进期，栈式提交与跨语言同步改动显示工程纪律较强。

## 4. 社区热点

| 排名 | 条目 | 热度 | 诉求分析 |
|---|---|---|---|
| 1 | [#2160](https://redirect.github.com/a2ui-project/a2ui/issues/2160) Zod 解耦与 Schema 抽象计划 | 17 评论 / 4 👍，8 月开至今 | 架构级讨论持续发酵：`@a2ui/web_core` 直接依赖 `zod ^3.25` 限制了框架适配自由度，方案已成文（"A2UI Schema Abstraction & Zod Decoupling Plan"），是当前最重要的技术债 |
| 2 | [#4440](https://redirect.github.com/a2ui-project/a2ui/issues/4440) Claude for Android 中嵌入资源以文本到达（已关闭） | 6 评论 | 真实移动端 MCP host 兼容性反馈，印证 MCP Apps 场景已在生产客户端被实际使用 |
| 3 | [#3289](https://redirect.github.com/a2ui-project/a2ui/issues/3289) Dart SDK 下限声明与实际解析不符（已关闭） | 5 评论 | 依赖链（`json_schema_builder`）导致向下兼容承诺失效，影响 Flutter 旧版本用户 |
| 4 | [#4458](https://redirect.github.com/a2ui-project/a2ui/issues/4458) Flutter Slider 浮点显示 | 4 评论 | 数值组件精度打磨诉求（0–5000 预算滑块的真实场景） |
| 5 | [#3809](https://redirect.github.com/a2ui-project/a2ui/issues/3809) isDynamicDef 排除 DataBinding/FunctionCall（已关闭） | 4 评论 | 类型系统正确性问题，关闭后拆分出 [#4571](https://redirect.github.com/a2ui-project/a2ui/issues/4571)（包根导出类型）继续跟进 |
| 6 | [#4512](https://redirect.github.com/a2ui-project/a2ui/issues/4512) v1.0 渲染器实现者系统性提议 | 2 评论 | 一线实现者的深度设计反馈（详见第 6 节） |
| 7 | [#4500](https://redirect.github.com/a2ui-project/a2ui/issues/4500) Solid 渲染器请求（已关闭） | 3 评论 | 框架覆盖面诉求；已关闭且未见关联实现 PR |

**诉求主线**：底层依赖解耦（Zod）、跨语言/跨框架一致性、MCP 生态真实兼容性。

## 5. Bug 与稳定性

按严重程度排列（"是否有 fix PR"基于本期可见数据判断）：

| 级别 | Issue | 问题概要 | 修复状态 |
|---|---|---|---|
| **P1** | [#4460](https://redirect.github.com/a2ui-project/a2ui/issues/4460) | Dart `a2ui_core` 的 `numeric` 等 DynamicNumber 函数拒绝 `TextField(variant: "number")` 写入的字符串；v0.9 与 v1.0 双版本受影响，关联 web_core 同源问题 #3138/#3140 | ⚠️ 未见 fix PR |
| **高** | [#4519](https://redirect.github.com/a2ui-project/a2ui/issues/4519) | `A2UISchemaGeneratorPlugin` 原子写入在插件沙箱内阻塞，Xcode 构建挂起直至 CI 超时（作者已定位根因） | 等待作者响应 |
| **高** | [#4495](https://redirect.github.com/a2ui-project/a2ui/issues/4495) | `@a2ui/agent` 拉入 Node `fs`/`path`，浏览器/边缘运行时无法导入 | ⚠️ 未见 fix PR |
| P2 | [#4458](https://redirect.github.com/a2ui-project/a2ui/issues/4458) | Flutter Slider 范围 >1000 时显示未舍入浮点原始值 | ⚠️ 未见 fix PR |
| P2 | [#4538](https://redirect.github.com/a2ui-project/a2ui/issues/4538) | `formatCurrency` 将约 30 种货币（MXN/COP/CAD/AUD 等）显示为同一符号 `$` | ⚠️ 未见 fix PR |
| P2 | [#4188](https://redirect.github.com/a2ui-project/a2ui/issues/4188) | `json_schema_builder` 遇 `$id`/`$anchor`/`$dynamicAnchor` 命名属性抛 TypeError，无法校验 catalog | 待 review，11-12 起 |
| P3 | [#4507](https://redirect.github.com/a2ui-project/a2ui/issues/4507) | Python `ValidationConfig.root_id` 默认值覆盖 `surface.root_id` | 疑似由 [#4584](https://redirect.github.com/a2ui-project/a2ui/pull/4584) 的 per-call config 一并解决 |
| P3 | [#4506](https://redirect.github.com/a2ui-project/a2ui/issues/4506) | Swift `ValidationConfig` 缺省行为与蓝图不符 | 对应 [#4585](https://redirect.github.com/a2ui-project/a2ui/pull/4585) |
| ✅ 已修复 | [#4559](https://redirect.github.com/a2ui-project/a2ui/issues/4559) | Skill frontmatter YAML 1.1/1.2 歧义 | 已由 [#4560](https://redirect.github.com/a2ui-project/a2ui/pull/4560) 修复并关闭 |
| ✅ 已关闭 | [#4525](https://redirect.github.com/a2ui-project/a2ui/issues/4525) / [#4555](https://redirect.github.com/a2ui-project/a2ui/issues/4555) | web_core `preserveNull` 缺失 / `@`-mixin 校验拒绝 | 本期关闭 |

**重点提醒**：#4460（P1）横跨 v0.9/v1.0 两个协议版本且为数据输入链路问题，目前无在途修复，建议优先排期。

## 6. 功能请求与路线图信号

- **[#4512](https://redirect.github.com/a2ui-project/a2ui/issues/4512)（信号强度最高）**：来自已落地"自定义元素渲染器 + Basic catalog + 封闭 custom catalog"（用于嵌入式对话与管理控制台）的实现者，按优先级提出 meaning-bearing 组件、组件粒度 capabilities 及 7 项小改进，动机是"降级安全（degradation safe）"。与 v1.0 规范演进直接相关，建议维护者正式回应。
- **[#2160](https://redirect.github.com/a2ui-project/a2ui/issues/2160) + [#4571](https://redirect.github.com/a2ui-project/a2ui/issues/4571)**：Zod 解耦已成文规划，衍生类型导出请求表明框架适配方已在等待——核心重构大概率进入下一阶段。
- **[#4595](https://redirect.github.com/a2ui-project/a2ui/issues/4595)（P1，内部发起）**：TS agent SDK macros 支持，标注 "Original design: go/a2ui-macros"，属于内部规划正式立项信号。
- **[#4545](https://redirect.github.com/a2ui-project/a2ui/issues/4545) / [#4576](https://redirect.github.com/a2ui-project/a2ui/issues/4576)**：conformance `--allowed-skips` 机制推广至 TS/Swift/Python harness、并关闭 web_core 的 8 个允许跳过 case——与 nan-yu 当前 PR 栈高度吻合，**近期合入概率极高**。
- **@​a2ui/embed 七连 PR（#4297–#4403）**：MCP Apps 一站式集成（server 入口、单文件构建、iframe 运行时、Markdown、host-authored Express）是 v1.0 生态最明确的扩张方向，配套 issue [#4440](https://redirect.github.com/a2ui-project/a2ui/issues/4440) 的反馈闭环也在推动其成熟。
- **[#2434](https://redirect.github.com/a2ui-project/a2ui/issues/2434)**：渲染组件可回溯至 A2UI Component——Composer 可视化编辑器的前置能力。
- **[#4401](https://redirect.github.com/a2ui-project/a2ui/issues/4401)** / **[#4547](https://redirect.github.com/a2ui-project/a2ui/issues/4547)**：Dart 错误返回字段路径、Swift 不可变 API 重构（蓝图对齐）。
- **[#4500](https://redirect.github.com/a2ui-project/a2ui/issues/4500)（Solid 渲染器）**：已关闭且无关联实现，暂无纳入迹象。

## 7. 用户反馈摘要

- **MCP Apps 是被验证的真实场景**：[#4440](https://redirect.github.com/a2ui-project/a2ui/issues/4440) 用户在 Claude for Android 实测 counter 示例；[#4512](https://redirect.github.com/a2ui-project/a2ui/issues/4512) 作者将其渲染器用于嵌入式对话与管理控制台——两个独立信源均指向"AI agent 生成 UI 在 host 客户端落地"这一核心场景。
- **Flutter 数值体验有打磨缺口**：[#4458](https://redirect.github.com/a2ui-project/a2ui/issues/4458)（显示）与 [#4460](https://redirect.github.com/a2ui-project/a2ui/issues/4460)（输入）表明数值链路两端均有精度问题，用户以"预算滑块"等真实表单场景暴露问题。
- **跨语言一致性是核心痛点**：[#4401](https://redirect.github.com/a2ui-project/a2ui/issues/4401)（Dart 错误信息缺字段路径）、[#4545](https://redirect.github.com/a2ui-project/a2ui/issues/4545)/[#4576](https://redirect.github.com/a2ui-project/a2ui/issues/4576)（conformance 允许跳过差异）反映用户期望"同一规范、同一行为"，与维护者的 conformance 重构方向一致。
- **运行时兼容性诉求**：[#4495](https://redirect.github.com/a2ui-project/a2ui/issues/4495) 来自希望在浏览器/边缘运行时复用 `@a2ui/agent` 大部分纯 JS 能力的用户。
- **工具链可用性**：[#4519](https://redirect.github.com/a2ui-project/a2ui/issues/4519) 的 Swift 构建挂起直接阻塞 iOS CI。
- **正面信号**：本期 bug 报告质量普遍很高（带完整复现、根因定位，如 #4519、#4555）；#4559 的当日闭环体现了维护者响应力；外部贡献者（umb0o、Jungliana、bbudiono、matichuk 等）持续输入真实场景问题，社区参与结构健康。

## 8. 待处理积压

| 条目 | 开放时长 | 状态 | 关注理由 |
|---|---|---|---|
| [#2160](https://redirect.github.com/a2ui-project/a2ui/issues/2160) | ~4 个月（8-03 起） | 讨论中 | 17 评论的架构级头部 issue，已有成文 plan 但未落地，需明确时间表 |
| [#2434](https://redirect.github.com/a2ui-project/a2ui/issues/2434) | ~3 个月（8-28 起） | assigned-for-triage | Composer 生态的前置能力，影响周边工具发展 |
| [#3724](https://redirect.github.com/a2ui-project/a2ui/issues/3724) | ~5 周（10-28 起） | assigned-for-triage | 跨语言（TS/Dart/Python）schema 遍历边缘 case，被明确 defer 的跟进项 |
| [#4188](https://redirect.github.com/a2ui-project/a2ui/issues/4188) | 3 周（11-12 起） | **needs review** | 阻塞 catalog 自校验的基础设施 bug |
| [#4401](https://redirect.github.com/a2ui-project/a2ui/issues/4401) | 10 天 | 待处理 | Dart 错误可诊断性 |
| PR [#4297](https://redirect.github.com/a2ui-project/a2ui/pull/4297)–[#4300](https://redirect.github.com/a2ui-project/a2ui/pull/4300) | 2 周+（11-18 起） | 待合并 | embed 系列栈深较大，长期未合入将阻塞后续文档与发布节奏 |
| PR [#4403](https://redirect.github.com/a2ui-project/a2ui/pull/4403) | 10 天（11-24 起） | 待合并 | MCP Apps 文档，依赖前置 PR |
| [#4519](https://redirect.github.com/a2ui-project/a2ui/issues/4519) | 2 天 | waiting-for-author-response | 构建挂起类问题应避免长期挂起 |

**维护者提示**：当前 PR 待合并/合并比约 **4.5:1**，且 nan-yu 的栈式 PR（8 个）与 josemontespg 的 embed 系列（7 个）合计占待合并量约 1/3，两线的 review 进度将直接决定未来两周的发布节奏；同时建议优先排期 P1 级的 [#4460](https://redirect.github.com/a2ui-project/a2ui/issues/4460)。

---

*数据来源：GitHub Issues / PRs / Releases API 快照（2026-12-04）。本报告基于展示数据生成，未展示的 Issue/PR 未见全量明细。*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目动态日报

**日期**：2026-12-04 | **数据周期**：过去 24 小时（2026-12-03 活跃数据）
**仓库**：[thesysdev/openui](https://github.com/thesysdev/openui)

| 核心指标 | 数值 | 环比信号 |
|---|---|---|
| PR 更新 | 12 条 | 待合并 7 / 已合并 5 |
| Issue 更新 | 2 条 | 新开 0 / 关闭 2 |
| 版本发布 | 5 个 | 全部为 patch |
| 活跃贡献者 | 约 9 人（含 2 个 bot） | 外部贡献者占比过半 |

---

## 1. 今日速览

OpenUI 今日保持**高开发强度**：12 条 PR 动态、5 个版本发布，核心开发者 AbhinRustagi 推动的 server 端 Agent 工具标准化（`dashboards.tools()`）正式落地并随 `@openuidev/server@0.6.1` 发布。Issue 侧完全清零——无新增、2 条当日闭环，响应速度健康。社区贡献活跃度上升：外部开发者贡献了 Rust 集成、CLI 修复、Flashcard 兼容性修复等多个 PR。整体健康度评估为**良好**：发版节奏快、主线清晰（Agent 工具链 + 多语言 runtime 生态）；需关注的是待合并队列中包含一个**数据丢失级别的 CLI 修复**（[#1759](https://redirect.github.com/thesysdev/openui/pull/1759)）已等待 5 天。

---

## 2. 版本发布（5 个，均为 patch）

| 包名 | 版本 | 核心变更 | 关联 PR |
|---|---|---|---|
| `@openuidev/server` | 0.6.1 | Dashboards 内置 agent 工具，`dashboards.tools()` 返回 `create/edit/get` 三件套 | [#1736](https://redirect.github.com/thesysdev/openui/pull/1736) |
| `@openuidev/react-ui` | 0.20.3 | Charts 不再绘制缺失值（`null`、缺失 key、`NaN`、空值） | [#1772](https://redirect.github.com/thesysdev/openui/pull/1772) |
| `@openuidev/react-components` | 0.0.6 | 同上，图表缺失值修复 | [#1772](https://redirect.github.com/thesysdev/openui/pull/1772) |
| `@openuidev/react-headless` | 0.20.3 | 无变更（版本对齐发布） | — |
| `@openuidev/intelligent-ui-library` | 0.0.4 | Photo 组件支持 `data:` URI 作为图片源 | [#1766](https://redirect.github.com/thesysdev/openui/pull/1766) |

**破坏性变更**：无。**迁移注意事项**：
- **server 0.6.1（可选重构）**：此前手写 `create_dashboard` / `edit_dashboard` / `get_dashboard` 工具的应用，可迁移至官方 `dashboards.tools()`——命名、描述、schema 及规则（prompt 不含数字、优先 edit 而非 create、一句话回复）改由官方维护，参考 [#1788](https://redirect.github.com/thesysdev/openui/pull/1788) 示例的迁移模式。
- **react-ui / react-components 0.20.3**：图表对缺失值的行为从"照常绘制"变为"跳过"，此前依赖旧行为（缺失值参与绘图）的下游需自行验证。
- 发布由 changesets 自动化触发（[#1773](https://redirect.github.com/thesysdev/openui/pull/1773)），发布流程工程化程度高。

---

## 3. 项目进展（今日合并 5 个 PR）

- **[#1736](https://redirect.github.com/thesysdev/openui/pull/1736) `feat(server): dashboard tools for agents`**（已发布）：应用不再手写 dashboard 三件套工具，官方接管命名/schema/规则描述。这是 server 端从"UI 生成库"向"Agent 工具平台"演进的关键一步。
- **[#1788](https://redirect.github.com/thesysdev/openui/pull/1788) `feat(examples)`**：assistant-ui-dashboards 示例同步迁移到 `dashboards.tools()`，支持流式输出与请求中断（`signal`），保证 chat 卡片在 dashboard 就绪时即刻打开。
- **[#1791](https://redirect.github.com/thesysdev/openui/pull/1791) `docs: add openui-lang`**：Integrations 页新增 Rust 实现的社区卡片，通过了 59/59 一致性测试。
- **[#1744](https://redirect.github.com/thesysdev/openui/pull/1744) `docs: add Commonly to ADOPTERS.md`**：新增采用方 Commonly（团队与 agent 共享 pod 的开源工作区，使用 OpenUI Lang 渲染 agent 卡片）。
- **[#1773](https://redirect.github.com/thesysdev/openui/pull/1773)**：changesets 发版 PR，触发今日 5 包发布。

**整体推进评估**：单日合并 5 PR（含 2 文档），功能主线明确——Agent 工具标准化已发布、示例同步跟进、多语言生态（Python server 在途、Rust 已收录）。项目正沿"TS 核心 + 多语言 runtime + 官方工具链"三层架构快速推进。

---

## 4. 社区热点

- **[#1793](https://redirect.github.com/thesysdev/openui/issues/1793) "[question] WTF guys - ads in the code?"**（3 条评论，当日关闭）——今日讨论度最高的条目。用户截图反馈界面中出现广告，语气强烈（"WTF"）。**背后诉求分析**：开源 UI 渲染层出现商业化内容触碰了社区的信任红线，即便可能是误会或示例中的内容。当日快速关闭显示分诊及时，但建议维护者在关闭说明中公开澄清来源与政策，避免信任损耗在社交媒体二次发酵。
- **[#1790](https://redirect.github.com/thesysdev/openui/issues/1790) → [#1791](https://redirect.github.com/thesysdev/openui/pull/1791)（1 条评论，当日闭环）**：社区开发者 wenod 完成 Rust 版 OpenUI Lang 运行时（移植 `lang-core` 1.2.0 的 parser、streaming parser、evaluator、runtime，含 state/forms/校验/queries/mutations），申请官方收录，当天以 PR 落地。**诉求**：第三方 runtime 生态希望获得官方认可位，用户对多语言后端接入有真实需求。
- **[#1795](https://redirect.github.com/thesysdev/openui/pull/1795)**（今日新开）：CLI 在生成超过 1 MiB 的 spec 时触发 `ENOBUFS`——侧面说明存在用 OpenUI CLI 生成大型复杂界面的真实生产场景。

---

## 5. Bug 与稳定性（按严重程度排列）

| 严重度 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| 🔴 高 | `openui create . --example` 误删当前目录的 `.git`、`.vscode`、`.claude` 等允许保留的文件夹（`copyDir` 先删后拷，目标即当前目录） | **数据丢失级** | [#1759](https://redirect.github.com/thesysdev/openui/pull/1759) 已提交，**open 5 天未合并** |
| 🔴 高 | `openui generate` 使用 `execFileSync`（默认 1 MiB 缓冲），大 spec 失败报 `ENOBUFS`；且所有 worker 失败（缓冲溢出/打包错误/导入未解析/崩溃）被统一包装为 `CreateError`，排障困难 | 新报告 | [#1795](https://redirect.github.com/thesysdev/openui/pull/1795) 今日新开修复 |
| 🟡 中 | Flashcard 翻转后正面文字镜像：`backface-visibility: hidden` 在 Chrome/Edge 的 grid + 3D transform 布局下不可靠 | 浏览器兼容 | [#1781](https://redirect.github.com/thesysdev/openui/pull/1781) open 3 天 |
| ✅ 已修复 | Charts 绘制缺失值（`null`/`NaN`/缺 key/空值）导致图形错误 | 已发布 | [#1772](https://redirect.github.com/thesysdev/openui/pull/1772) → react-ui@0.20.3 / react-components@0.0.6 |
| ℹ️ 已处置 | [#1793](https://redirect.github.com/thesysdev/openui/issues/1793) 界面出现广告质疑 | 当日关闭 | 非崩溃类，定性待官方说明 |

**无崩溃或回归类新报告。** 重点关注：#1759 涉及用户代码库数据丢失，建议维护者优先 review。

---

## 6. 功能请求与路线图信号

- **[#1742](https://redirect.github.com/thesysdev/openui/pull/1742) `openui-server` Python 版**（open，11-27）：PyPI 发布、`OpenUIClient`（sync）+ `AsyncOpenUIClient` 双客户端，覆盖 artifacts、conversations（Chat Completions / LangGraph）、dashboard tools。PR 自述"应在 #1736 之后合并"——**前置依赖今日已落地发布，Python server 已解锁，极可能进入下一个版本周期**。最强路线图信号。
- **[#1794](https://redirect.github.com/thesysdev/openui/pull/1794)**（今日新开，核心开发者）：非 stream 模式下 `dashboards.create()` / `edit()` 等待构建完成并返回最终结果（含引用），修复"构建失败无人察觉"的静默失败——下一个 server patch 的明确候选。
- **多语言 runtime 生态**：Rust（[#1791](https://redirect.github.com/thesysdev/openui/pull/1791) 已收录）+ Python（#1742 在途）+ TS 核心，路线图清晰指向语言中立。
- **[#1792](https://redirect.github.com/thesysdev/openui/pull/1792)**：文档从 Context7 指引切换至官方 agent skill + LLM 友好文档——表明"LLM 可读性"正成为文档一等公民。
- **[#1629](https://redirect.github.com/thesysdev/openui/pull/1629)**：模板/示例依赖例行刷新，保持新用户上手路径与最新版本对齐。

---

## 7. 用户反馈摘要

- **痛点**：① CLI 在**现有项目目录内**操作的安全性（#1759 反映用户会在含 `.git`/`.vscode` 的目录中执行 `create . --example`；#1795 反映大 spec 生成是真实场景）；② 图表对脏数据（缺失值）的鲁棒性（#1772 已修复并发布）。
- **敏感点**：[#1793](https://redirect.github.com/thesysdev/openui/issues/1793) 的广告质疑表明用户对开源渲染层出现商业内容**容忍度极低**，社区信任需要主动维护。
- **满意与认可**：① 集成方投入度高——Rust port 完成全部 59 项一致性测试后主动求官方收录，而非浅尝辄止；② Commonly 将 OpenUI Lang 卡片用于"团队 + agent 协同工作区"并进入 ADOPTERS；③ 官方示例（assistant-ui-dashboards）随新 API 同步迁移，文档与代码不同步的抱怨未见。
- **使用场景画像**：agent 驱动的 dashboard 生成/编辑（chat 内即时打开卡片）、多 agent 协作工作区、TypeScript 之外的多语言后端接入。

---

## 8. 待处理积压（提醒维护者关注）

| 优先级 | 条目 | 积压时长 | 说明 |
|---|---|---|---|
| ⚠️ 1 | [#1759](https://redirect.github.com/thesysdev/openui/pull/1759) | 5 天 | **数据丢失级修复**，每多等一天都有用户踩坑风险，建议尽快 review 合并 |
| 2 | [#1742](https://redirect.github.com/thesysdev/openui/pull/1742) | 7 天 | Python server 大特性，前置 #1736 已发布，进入合并窗口，可能需 rebase |
| 3 | [#1781](https://redirect.github.com/thesysdev/openui/pull/1781) | 3 天 | 外部贡献者的 Flashcard 修复，等待 review，及时响应有助于留住社区贡献者 |
| 4 | [#1629](https://redirect.github.com/thesysdev/openui/pull/1629) | 22 天 | bot 模板刷新 PR，拖得最久但低风险，可纳入例行批量处理 |

Issue 侧无积压——今日两条 Issue 均当日闭环，响应健康。今日新开的 [#1794](https://redirect.github.com/thesysdev/openui/pull/1794)、[#1795](https://redirect.github.com/thesysdev/openui/pull/1795)、[#1792](https://redirect.github.com/thesysdev/openui/pull/1792) 属正常流程，不计入积压。

---

**健康度小结**：发布节奏 ⭐⭐⭐⭐⭐｜社区响应 ⭐⭐⭐⭐⭐｜Bug 处置速度 ⭐⭐⭐（两个高严重度 fix 待合并）｜生态扩张 ⭐⭐⭐⭐⭐

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render 项目动态日报

**日期**： 2026-12-04 | **仓库**： [vercel-labs/json-render](https://github.com/vercel-labs/json-render) | **数据窗口**： 过去 24 小时

---

## 一、今日速览

本期无新版本发布，但开发活动显著升温：过去 24 小时 7 条 Issue 更新（全部仍为 OPEN，0 关闭）、5 条 PR 更新（4 待合并、1 已关闭）。核心事件是贡献者 **Railly 于 12-03 单日集中提交 4 个 PR（#512–#515）**，精准覆盖了社区此前报告的全部 7 条活跃 Issue，横跨 `directives`、`chat`、`core`、`react-email` 四个子包。值得注意的是，7 条 Issue 在 12-03 同日出现更新，时间点与修复 PR 的交叉引用高度吻合——本期 Issue 活跃主要由修复提交驱动，而非新问题涌入。整体呈“问题集中上报 → 修复批量就绪待审”的健康节奏，**当前瓶颈在维护者审查吞吐**：今日合并数为 0，最老 Issue [#378](https://redirect.github.com/vercel-labs/json-render/issues/378) 已挂起约 2 个月。

---

## 二、项目进展

### 已关闭 PR（1 条）

- **[PR #454](https://redirect.github.com/vercel-labs/json-render/pull/454)** — Use openai/gpt-6-luna-fast for docs chat and playground（作者： lahfir）。将文档聊天与 Playground 的默认模型从 `anthropic/claude-haiku-4.5` 切换至 `openai/gpt-6-luna-fast`（AI Gateway ID，支持工具调用），并同步更新 `apps/web/.env.example`；`AI_GATEWAY_MODEL` 环境变量仍可覆盖默认值。该 PR 于 11-06 提交、12-03 关闭，历时约 1 个月落地（数据未区分合并/拒绝，若为合并则线上基建已切换模型）。

### 在途修复进展（4 条 PR，待审查合并）

| PR | 内容 | 对应 Issue |
|---|---|---|
| [#514](https://redirect.github.com/vercel-labs/json-render/pull/514) | fix(core): 多组件 catalog 校验具体 props | [#378](https://redirect.github.com/vercel-labs/json-render/issues/378)、[#467](https://redirect.github.com/vercel-labs/json-render/issues/467) |
| [#513](https://redirect.github.com/vercel-labs/json-render/pull/513) | fix(chat): Actions 组内按钮 ID 唯一化 | [#466](https://redirect.github.com/vercel-labs/json-render/issues/466) |
| [#512](https://redirect.github.com/vercel-labs/json-render/pull/512) | fix(directives): `$t` 字面替换 + `$truncate` 按 Unicode 码点切片 | [#474](https://redirect.github.com/vercel-labs/json-render/issues/474) |
| [#515](https://redirect.github.com/vercel-labs/json-render/pull/515) | feat(react-email): 自定义指令、未知组件警告、Image className/href | [#459](https://redirect.github.com/vercel-labs/json-render/issues/459)、[#460](https://redirect.github.com/vercel-labs/json-render/issues/460)、[#461](https://redirect.github.com/vercel-labs/json-render/issues/461) |

**进展量化**：今日实际合并 0 个 PR、关闭 0 个 Issue，形式进展有限；但待审修复对活跃 Issue 的覆盖率达 **7/7 = 100%**。若 4 个 PR 全部合并，可一次性清空当前活跃 Issue 队列，项目实质向前推进一个完整修复周期，处于“代码就绪、等待审查”阶段。

---

## 三、社区热点

- **最热事件**：Railly 单日 4 PR 批量修复（[#512](https://redirect.github.com/vercel-labs/json-render/pull/512)–[#515](https://redirect.github.com/vercel-labs/json-render/pull/515)），是本期全部 Issue 活跃度的直接来源。
- **最大议题簇**：用户 harold18m 的 react-email 三连报（[#459](https://redirect.github.com/vercel-labs/json-render/issues/459)、[#460](https://redirect.github.com/vercel-labs/json-render/issues/460)、[#461](https://redirect.github.com/vercel-labs/json-render/issues/461)），均给出精确到源码行号的引用，诉求集中在“静默失败”与“组件能力逃生舱”。
- **唯一有评论的 Issue**：[#474](https://redirect.github.com/vercel-labs/json-render/issues/474)（1 条评论，trackoor 提供完整 repro 脚本）。
- **双用户独立复现**：[#378](https://redirect.github.com/vercel-labs/json-render/issues/378)（coygeek，10-03）与 [#467](https://redirect.github.com/vercel-labs/json-render/issues/467)（crispearson，11-09）指向同一核心校验缺陷，说明该问题有真实命中率且跨 0.21.0–0.21.4 版本持续存在。

**诉求画像**：邮件端用户要“可定制 + 可告警”；Slack 集成用户要“生成的卡片必须通过平台校验”；i18n 用户要“特殊字符与 emoji 下的语义正确性”。

---

## 四、Bug 与稳定性

按严重程度排列（**本期全部 Bug 均已有对应 fix PR**，修复覆盖率 100%；无崩溃/回归类报告）：

| 严重度 | Issue | 问题 | 影响面 | 修复 PR |
|---|---|---|---|---|
| 🔴 高 | [#378](https://redirect.github.com/vercel-labs/json-render/issues/378) / [#467](https://redirect.github.com/vercel-labs/json-render/issues/467) | `catalog.validate()` 仅在单组件时校验 props，注册第二个组件后任意 props 均被接受，校验静默失效 | core 数据正确性；两位用户独立复现，跨 0.21.0–0.21.4 | [#514](https://redirect.github.com/vercel-labs/json-render/pull/514) 待合并 |
| 🔴 高 | [#466](https://redirect.github.com/vercel-labs/json-render/issues/466) | `repeat` 渲染的 `Actions` 按钮共享同一字面 `id`，Slack 适配器转成 `action_id` 后整卡被 `invalid_blocks` 拒绝 | chat 生产阻断，含流式 `toPartialCard` 场景 | [#513](https://redirect.github.com/vercel-labs/json-render/pull/513) 待合并 |
| 🟡 中 | [#474](https://redirect.github.com/vercel-labs/json-render/issues/474) | `$t` 经 `String.replace` 展开替换模式（`$$`/`$&` 等）并对参数值二次替换 `{{key}}`；`truncate` 按 UTF-16 切片拆散代理对 | directives i18n/emoji 文本损坏 | [#512](https://redirect.github.com/vercel-labs/json-render/pull/512) 待合并 |
| 🟡 中 | [#459](https://redirect.github.com/vercel-labs/json-render/issues/459) | `renderToHtml`/`renderToPlainText` 构建的上下文仅含 `stateModel` 与 repeat scope，忽略 `functions` 与自定义指令，`$computed` 不解析 | react-email 输出内容不完整且无提示 | [#515](https://redirect.github.com/vercel-labs/json-render/pull/515) 待合并 |
| 🟢 较低 | [#460](https://redirect.github.com/vercel-labs/json-render/issues/460) | 未知组件类型返回 `null`、叶子组件 children 被静默丢弃 | 调试体验（fail-silent） | [#515](https://redirect.github.com/vercel-labs/json-render/pull/515) 待合并 |
| 🟢 较低 | [#461](https://redirect.github.com/vercel-labs/json-render/issues/461) | `Image` 缺 `className`（响应式邮件依赖媒体查询）与 `href` | 功能缺口，偏 feature request | [#515](https://redirect.github.com/vercel-labs/json-render/pull/515) 待合并 |

---

## 五、功能请求与路线图信号

结合已就绪 PR，判断下一版本（推测为 0.23.x）纳入概率：

- **react-email 能力补齐**（高概率，已由 [#515](https://redirect.github.com/vercel-labs/json-render/pull/515) 实现）：`RenderOptions` 支持传入 `functions`/`directives`；未知组件与叶子 children 的 warning 机制；`Image`/`Section`/`Column` 增加 `className`；`Image` 支持 `href`。直接回应 [#459](https://redirect.github.com/vercel-labs/json-render/issues/459)–[#461](https://redirect.github.com/vercel-labs/json-render/issues/461) 的全部诉求。
- **chat 唯一 ID 约定**（高概率，[#513](https://redirect.github.com/vercel-labs/json-render/pull/513)）：`Actions` 组内重复按钮 ID 自动唯一化，可能作为行为约定写入文档；注意这构成**轻微行为变更**，升级需看 changelog。
- **Unicode 正确的截断与字面替换**（高概率，[#512](https://redirect.github.com/vercel-labs/json-render/pull/512)）：`$truncate` 改按码点切片是 i18n/emoji 正确性修复，`$t` 参数字面替换则改变了既有替换语义，同样属行为变更点。
- **基建信号**（[#454](https://redirect.github.com/vercel-labs/json-render/pull/454)，已关闭）：项目自带 docs chat 与 Playground，模型经 AI Gateway 路由且支持 `AI_GATEWAY_MODEL` 覆盖；默认模型迁往 `gpt-6-luna-fast` 显示对推理成本/延迟的取舍取向，间接暗示 Playground 体验是产品投入方向。

---

## 六、用户反馈摘要

> 数据局限：本期仅 [#474](https://redirect.github.com/vercel-labs/json-render/issues/474) 有 1 条评论新增，其余互动源于 PR 交叉引用，情绪样本有限；以下提炼自 Issue 正文。

- **痛点①：静默失败是最大公约数**。[#460](https://redirect.github.com/vercel-labs/json-render/issues/460)、[#459](https://redirect.github.com/vercel-labs/json-render/issues/459)、[#467](https://redirect.github.com/vercel-labs/json-render/issues/467) 均出现"no error or warning / silently"措辞——用户强烈要求 fail loud 而非内容悄悄丢失。
- **痛点②：标准组件能力不足被迫绕过**。[#461](https://redirect.github.com/vercel-labs/json-render/issues/461) 明确指出响应式邮件依赖 `<style>` 媒体查询 + class，缺 `className`/`href` 使用户"force custom overrides"。
- **痛点③：多渠道集成的最后一公里**。[#466](https://redirect.github.com/vercel-labs/json-render/issues/466) 是典型的生产阻断：卡片本身合法，仅因 ID 重复被 Slack 整卡拒绝，且发生在流式渲染路径上。
- **痛点④：i18n 边界**。[#474](https://redirect.github.com/vercel-labs/json-render/issues/474) 涉及替换模式意外展开、参数值二次模板替换、emoji 代理对被截断，说明项目已被用于真实国际化场景。
- **报告质量高**：trackoor 提供锁版本的可复现脚本；harold18m 直给文件行号；coygeek 与 crispearson 跨一个月独立命中同一缺陷。用户群在 email、Slack、i18n 三个方向均进入深度集成阶段，是对组件抽象（catalog/directives/adapter）的实际认可。

---

## 七、待处理积压

**⚠️ 首要提醒：4 个修复 PR 全部待审**（12-03 提交，12-04 仍无合并迹象），建议维护者优先审查 [#514](https://redirect.github.com/vercel-labs/json-render/pull/514)——它对应最老积压。

| 事项 | 挂起时长 | 状态 |
|---|---|---|
| [Issue #378](https://redirect.github.com/vercel-labs/json-render/issues/378)（core 校验失效） | **约 2 个月**（2026-10-03 起），0 评论 | 修复在途 [#514](https://redirect.github.com/vercel-labs/json-render/pull/514) |
| [Issue #459](https://redirect.github.com/vercel-labs/json-render/issues/459) / [#460](https://redirect.github.com/vercel-labs/json-render/issues/460) / [#461](https://redirect.github.com/vercel-labs/json-render/issues/461) | 约 4 周（11-07 起），0 评论 | 修复在途 [#515](https://redirect.github.com/vercel-labs/json-render/pull/515) |
| [Issue #466](https://redirect.github.com/vercel-labs/json-render/issues/466)（Slack 拒卡） | 约 4 周（11-08 起），0 评论 | 修复在途 [#513](https://redirect.github.com/vercel-labs/json-render/pull/513) |
| [Issue #467](https://redirect.github.com/vercel-labs/json-render/issues/467) | 约 3.5 周（11-09 起），0 评论 | 修复在途 [#514](https://redirect.github.com/vercel-labs/json-render/pull/514) |
| [Issue #474](https://redirect.github.com/vercel-labs/json-render/issues/474)（i18n/directives） | 约 3 周（11-14 起），仅 1 评论 | 修复在途 [#512](https://redirect.github.com/vercel-labs/json-render/pull/512) |

**模式提醒**：7 条活跃 Issue 中 6 条零官方评论，维护者对 Issue 的直接互动率偏低；PR #454 从提交到关闭历时约 1 个月，审查延迟已成为可观测模式。修复代码已就绪的情况下，尽快审查合并并发布 0.23.x 是当前提升项目健康度的最高杠杆动作。

---

### 健康度小结

| 维度 | 评级 | 依据 |
|---|---|---|
| 修复响应 | ✅ 强 | 7/7 活跃 Issue 有对应 fix PR（覆盖率 100%） |
| 审查吞吐 | ⚠️ 弱 | 今日合并 0、关闭 Issue 0，4 PR 待审 |
| 社区质量 | ✅ 强 | repro 脚本、行号级定位、双用户独立复现 |
| 版本节奏 | ⚠️ 待观察 | 0.21→0.22 已迭代，但本期修复尚未发版 |

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目动态日报

**报告日期：** 2026-12-04（数据窗口：过去 24 小时）
**项目地址：** [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 1. 今日速览

今天是 CopilotKit 具有里程碑意义的一天：社区维护的 Svelte 5 集成 `@copilotkit/svelte` 发布首个版本 v0.1.0，并在**同一天内**连发补丁 v0.1.1 修复 npm 安装缺陷与 agent 共享问题，历时 2 年 8 个月的 SvelteKit 支持请求（[#310](https://redirect.github.com/CopilotKit/CopilotKit/issues/310)，17 👍）随之正式关闭。过去 24 小时共 **34 条 PR 更新**（24 条待合并、10 条已合并/关闭）、**2 条 Issue 更新**（1 新开、1 关闭）、**2 个版本发布**，活跃度处于高位。开发动能集中在三个方向：Svelte 前端生态扩展、超大规模文档质量工程（7+ 个堆叠 PR）、AG-UI 适配器与遥测对齐。整体健康度良好：问题当天发现当天修复，自动化发布流程运转顺畅。

---

## 2. 版本发布

### `@copilotkit/svelte` v0.1.0（首发）
🔗 [Release: svelte/v0.1.0](https://github.com/CopilotKit/CopilotKit/releases/tag/svelte%2Fv0.1.0)
- 社区维护的 Svelte 5 集成，将 Copilot Runtime 与 AG-UI 流式模型首次带入 Svelte 生态，API 遵循 Svelte 5 约定
- 发布流程 PR：[#8631](https://redirect.github.com/CopilotKit/CopilotKit/pull/8631)

### `@copilotkit/svelte` v0.1.1（补丁，同日跟进）
🔗 [Release: svelte/v0.1.1](https://github.com/CopilotKit/CopilotKit/releases/tag/svelte%2Fv0.1.1)
- **修复 1：** 包从 npm 安装后无法正常运行的问题（对应 [#8634](https://redirect.github.com/CopilotKit/CopilotKit/pull/8634)）
- **修复 2：** `CopilotChat` 不再运行在私有的 per-thread agent 克隆上，改为与应用其余部分共享同一 agent（对应 [#8637](https://redirect.github.com/CopilotKit/CopilotKit/pull/8637)）
- 发布流程 PR：[#8638](https://redirect.github.com/CopilotKit/CopilotKit/pull/8638)

**⚠️ 迁移注意事项：**
- v0.1.0 已在 npm 上**标记为 deprecated**（见 #8634 描述），已安装 0.1.0 的用户应**立即升级至 0.1.1**
- 行为变更：此前在 `<CopilotChat>` 旁独立创建 `createAgent({ agentId: "default" })` 看不到聊天会话；升级后共享 agent 可以看到。依赖"隔离会话"旧行为（如果有人刻意依赖）的代码需重新验证
- 无破坏性 API 变更，属平滑升级路径

---

## 3. 项目进展

今日已合并/关闭 **10 条 PR**（数据中可见 4 条，其余 6 条未进入按评论数排序的前 20 展示）。核心进展为 Svelte 集成完成"首发 → 发现缺陷 → 弃用 → 修复 → 再发布"的完整闭环：

| PR | 内容 | 影响 |
|---|---|---|
| [#8634](https://redirect.github.com/CopilotKit/CopilotKit/pull/8634)（已关闭） | `exports["."].svelte` 此前指向 `./src/index.ts`，SvelteKit 优先解析 `svelte` 条件导致 dev server 启动即崩溃；改为发布 `svelte-package` 构建产物 | 新包从"完全不可用"修复为可用，是 v0.1.1 的核心修复 |
| [#8637](https://redirect.github.com/CopilotKit/CopilotKit/pull/8637)（已关闭） | `CopilotChat` 此前通过传入随机 `threadId` 获得私有 agent 克隆；现与 React 版行为对齐，共享 agent | 修复会话数据孤岛问题，统一前后端行为语义 |
| [#8631](https://redirect.github.com/CopilotKit/CopilotKit/pull/8631) / [#8638](https://redirect.github.com/CopilotKit/CopilotKit/pull/8638)（已关闭） | copilotkit-bot 自动化发布 PR（v0.1.0 / v0.1.1） | 发布自动化流水线运转正常 |

**整体推进评估：** 前端框架矩阵完成一次实质扩张（React → +Svelte），配合进行中的 Flutter 文档（[#8636](https://redirect.github.com/CopilotKit/CopilotKit/pull/8636)）、React Native 示例（[#8632](https://redirect.github.com/CopilotKit/CopilotKit/pull/8632)）和多框架 quickstart 重构（[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)），项目正从"React 优先"向"多前端框架平台"演进，节奏清晰。

---

## 4. 社区热点

> 📝 数据说明：源数据中 PR 评论数字段缺失（undefined），以下按社区反应数（👍）、讨论量（Issue 评论数）与更新活跃度综合排序。

**① Issue #310「Support for Sveltekit」正式关闭 —— 今日最大社区事件**
🔗 [CopilotKit Issue #310](https://redirect.github.com/CopilotKit/CopilotKit/issues/310) ｜ 17 👍 ｜ 10 条评论 ｜ 2024-04-22 创建，2026-12-03 关闭
- 诉求背景：SvelteKit 用户自 2024 年 4 月起持续呼吁移植 React 库或提供 Svelte 包装，社区曾提出"暴露 vanilla JS API 实现框架无关"的替代方案
- 今日随 `@copilotkit/svelte` 发布而关闭，是社区长期需求被兑现的典型案例，17 👍 在项目 Issue 中属于高热度

**② Issue #8635「Claude Managed Agents telemetry starter 升级」新开**
🔗 [CopilotKit Issue #8635](https://redirect.github.com/CopilotKit/CopilotKit/issues/8635) ｜ 1 条评论
- 由 core 贡献者 contextablemark 开设的追踪 Issue：Next.js 与 Flutter starter 均将 `@ag-ui/claude-managed-agents` 锁定在 0.0.1，需等 adapter 声明 `identity.type = "claude-managed-agents"` 且 runtime 在 `oss.runtime.agent_identified` 中识别该值后才能升级。是明确的路线图信号，而非普通用户求助

**③ tylerslaton 的 docs stack 系列持续更新**
🔗 [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) / [#8438](https://redirect.github.com/CopilotKit/CopilotKit/pull/8438) / [#8440](https://redirect.github.com/CopilotKit/CopilotKit/pull/8440) / [#8451](https://redirect.github.com/CopilotKit/CopilotKit/pull/8451) / [#8468](https://redirect.github.com/CopilotKit/CopilotKit/pull/8468) / [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) / [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483)
- 罕见规模的文档工程：核验 1,028 个页面、2,704 个唯一代码块、431 页逐页端到端跟做（Playwright + mock LLM 验证指南宣称的结果真实出现）。反映项目对"上手体验"的战略级投入

---

## 5. Bug 与稳定性

按严重程度排列：

| 严重度 | 问题 | 状态 |
|---|---|---|
| 🔴 严重 | `@copilotkit/svelte@0.1.0` 从 npm 安装后在 SvelteKit 中 **dev server 启动即崩溃**（`exports` 条件指向源码而非构建产物） | ✅ 已修复：v0.1.1（PR [#8634](https://redirect.github.com/CopilotKit/CopilotKit/pull/8634)），0.1.0 已弃用 |
| 🟠 高 | `CopilotChat` 运行在私有 per-thread agent 克隆上，独立 `createAgent` 无法看到聊天会话（Svelte 版特有） | ✅ 已修复：v0.1.1（PR [#8637](https://redirect.github.com/CopilotKit/CopilotKit/pull/8637)） |
| 🟡 中 | Runtime 遥测将 `KNOWN_FRAMEWORKS` 之外的 AG-UI `identity.type` 全部上报为 `other`，遥测数据失真 | 🔧 修复 PR 开放中：[#8633](https://redirect.github.com/CopilotKit/CopilotKit/pull/8633)，依赖上游 [ag-ui#3566](https://github.com/ag-ui-protocol/ag-ui) |
| 🟡 中 | `@ag-ui/cloudflare-agents@0.1.0` 无 `approvalValues`，Cloudflare interrupt 演示功能破坏；且 Worker 构建不做 typecheck 导致 **CI 误报绿色**（测试盲区，值得维护者关注） | ⏸️ 阻塞中：[#8588](https://redirect.github.com/CopilotKit/CopilotKit/pull/8588)（Draft，等上游 0.2.0 / ag-ui#3488） |
| 🟢 低 | Next.js / Flutter starter 锁定 `@ag-ui/claude-managed-agents@0.0.1` | 📋 追踪中：Issue [#8635](https://redirect.github.com/CopilotKit/CopilotKit/issues/8635) |

**稳定性小结：** 今日无生产环境回归报告；两个已修复问题均属新发布包的首发缺陷，影响范围限于 0.1.0 短暂存续期内的 Svelte 早期采用者。

---

## 6. 功能请求与路线图信号

| 需求/信号 | 证据 | 落地可能性判断 |
|---|---|---|
| Svelte 5 一等支持 | #310 已关闭，v0.1.0/0.1.1 已发布 | ✅ **已交付** |
| Claude Managed Agents 遥测升级 | Issue [#8635](https://redirect.github.com/CopilotKit/CopilotKit/issues/8635) 明确列出解锁条件（adapter 声明 `identity.type` + runtime 识别），且 [#8633](https://redirect.github.com/CopilotKit/CopilotKit/pull/8633) 正在打通 runtime 侧识别 | 高，链路两端已在推进，**可能进入下一版本** |
| Cloudflare Agents SDK starter | PR [#8586](https://redirect.github.com/CopilotKit/CopilotKit/pull/8586) 已实现 `copilotkit init --framework cloudflare-agents` 的示例，CLI 变更明确"将在单独的 Intelligence PR 跟进" | 高，官方已预告后续 PR |
| Flutter 快速入门 | PR [#8636](https://redirect.github.com/CopilotKit/CopilotKit/pull/8636) 对接已发布的 `copilotkit_flutter` pub.dev 包 | 高，只差文档合入 |
| `CopilotChat` mentionItems（@ 提及） | PR [#7887](https://redirect.github.com/CopilotKit/CopilotKit/pull/7887)：opt-in API，复用 slash 命令的 trigger-menu，以 AG-UI text parts 持久化 | 中，功能设计完整但开放 6 周未见合入，可能在等 review 窗口 |
| 集成孵化机制 | PR [#8558](https://redirect.github.com/CopilotKit/CopilotKit/pull/8558) 的 `SHOWCASE_DOJO_PREVIEW_INTEGRATIONS` staging 预览机制 | 中，暗示有多个未公开集成在孵化管线中 |

---

## 7. 用户反馈摘要

> 数据局限：今日仅 2 条 Issue 更新且 PR 评论数缺失，可提炼的一手用户反馈样本有限，以下基于 Issue 原文与 PR 描述推断。

- **非 React 前端用户的长期呼声得到兑现：** #310 跨 2 年 8 个月积累 17 👍、10 条评论，原诉求中"暴露 vanilla JS API 实现框架无关"的愿望，实质上被 AG-UI 协议 + 多前端集成（Svelte/Flutter/RN/Vue/Angular）的产品策略吸收——用户"框架选择自由"的痛点是真实的、持续的
- **首发质量短板被快速弥补：** 0.1.0 发布当天即被发现"从 npm 安装完全不可用"并弃用，说明发布前缺少真实 SvelteKit + npm 环境的端到端验证（新前端集成的通用风险点）；但当天内完成弃用、修复、再发布的响应速度值得肯定
- **文档与实际版本脱节是被间接证实的痛点：** docs stack 的核验方式极具针对性——#8440 将全部代码块与"读者**今天**实际安装的包版本"逐一比对，#8468 用 Playwright 逐页验证指南宣称的结果，说明社区长期存在"跟着文档做不通"的上手摩擦
- **上游依赖治理压力显现：** #8588 揭示的 `@ag-ui/*` 0.1.0/0.2.0 版本断档与 CI typecheck 盲区，提示多包依赖矩阵下的集成风险在向下游用户传导

---

## 8. 待处理积压

| 项目 | 开放时长 | 提醒事项 |
|---|---|---|
| [#7887](https://redirect.github.com/CopilotKit/CopilotKit/pull/7887) feat(react-core): mentionItems | ~6 周（2026-10-20 起） | 可见列表中开放最久的功能 PR，功能完整度高，建议优先安排 review，避免与后续 React v2 迭代冲突 |
| [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) Python quickstart 补全 | ~3.5 周（2026-11-10 起） | 涉及安全实践（fail-closed `authorization_scope_resolver`），文档侧合入价值高 |
| docs stack 7 个堆叠 PR（[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) → [#8438](https://redirect.github.com/CopilotKit/CopilotKit/pull/8438) → [#8440](https://redirect.github.com/CopilotKit/CopilotKit/pull/8440) → [#8451](https://redirect.github.com/CopilotKit/CopilotKit/pull/8451) → [#8468](https://redirect.github.com/CopilotKit/CopilotKit/pull/8468) → [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)） | 2.5–3 周（11 月中旬起） | 堆叠式 review 负担大，且 base 落后 main 会随时间增加 rebase 成本，建议尽快分批合入以防栈腐化；#8483 为仅预览用，**明确不可合并** |
| [#8558](https://redirect.github.com/CopilotKit/CopilotKit/pull/8558) / [#8586](https://redirect.github.com/CopilotKit/CopilotKit/pull/8586) / [#8588](https://redirect.github.com/CopilotKit/CopilotKit/pull/8588) | ~1 周（11 月下旬起） | #8588 为 Draft 且被上游 `@ag-ui/cloudflare-agents@0.2.0` 阻塞（ag-ui#3488），建议跟踪上游发布节奏并同步 CI typecheck 修复 |

---

**数据附注：** 本日报基于过去 24 小时的 GitHub Issues/PR/Releases 更新快照生成；PR 评论数在源数据中缺失，活跃度排序以状态变更、更新时间与社区反应数（👍/评论数）为依据；已合并/关闭的 10 条 PR 中有 6 条未出现在展示列表中，其内容未纳入本报告分析。

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*