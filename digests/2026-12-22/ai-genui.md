# 生成式 UI 生态日报 2026-12-22

> Issues: 55 | PRs: 106 | 覆盖项目: 4 个 | 生成时间: 2026-12-22 05:57 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析
**数据窗口：2026-12-22 过去 24 小时 ｜ 覆盖项目：a2ui / OpenUI / json-render / CopilotKit**

---

## 1. 生态全景

生成式 UI 赛道正从“各自为战”转入“协议竞合”阶段：a2ui 的多语言协议实现开始产生生态引力——OpenUI 主动寻求语法互操作（[#3214](https://redirect.github.com/a2ui-project/a2ui/issues/3214)），CopilotKit 构建零依赖 A2UI 渲染器（[#8887](https://redirect.github.com/CopilotKit/CopilotKit/pull/8887)），标准卡位迹象明确。同日数据呈现“产能充沛、交付带宽不足”的鲜明矛盾：a2ui 单日发布 5 版（4 个 BREAKING）并完成 Python/Swift 同构语义对齐，OpenUI 以约 54% 的 PR 关闭率高速闭环，json-render 单日提交 9 个附基准测试的性能 PR；但 Zod CVE 同时在两个项目阻塞企业合规，PR 审查积压是四个项目中三个的结构性瓶颈。技术纵深上，流式渲染性能与 LLM 输出容错正在成为生产落地的分水岭。

---

## 2. 各项目活跃度对比

| 指标 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| Issue 更新（关闭） | 50（0） | 0（0） | 0（0） | 5（0） |
| PR 更新 | 50 | 28 | 9（全部新开） | 19 |
| 待合并 PR | 46 | 13 | 9 | 17 |
| 合并/关闭 PR | 4（约 1:11） | 15（约 54% 关闭率） | 0 | 2 |
| Release | **5 个**（Python×3 + Swift + CLI，4 个 BREAKING） | 0（发布 PR #2050 待合并） | 0 | 0 |
| 活跃主体 | 社区 + 生态方贡献者 | 3 位核心维护者 + 机器人 + 1 外部贡献者 | 单一作者 | **13 位贡献者** |

**关键读数**：a2ui 是今日唯一有版本产出的项目，且跨语言同构发布展现罕见工程纪律，但合并吞吐严重滞后；OpenUI 是唯一审查吞吐健康的项目（多条当日开当日关，外部 15 天 PR 落定）；OpenUI 与 json-render 的 Issue 流量为零，外部用户信号缺失（可能为数据口径问题，需连续观察验证）。

---

## 3. 共同关注的功能方向

**（1）Zod 3→4 迁移与安全合规 —— a2ui、CopilotKit**
- a2ui：解耦总计划 [#2160](https://redirect.github.com/a2ui-project/a2ui/issues/2160)（23 评论，热门榜首）+ 双栈兼容收敛 PR [#4884](https://redirect.github.com/a2ui-project/a2ui/pull/4884)（supersede 3 个碎片方案）+ CVE-2023-54404（#4147）
- CopilotKit：[#7967](https://redirect.github.com/CopilotKit/CopilotKit/issues/7967) 开放 59 天（6 评论/2 👍），用户被 Zod 3 传递依赖锁死、无法响应 GHSA 安全公告
- 共性：同一 CVE 驱动，双方收敛答案趋同——内部运行 v4、外部接受 v3/v4 双栈（`zod/v3` 子路径导入）

**（2）基础表单组件正确性（日期/货币/校验）—— a2ui、OpenUI**
- a2ui：formatCurrency 162 币种中 39 个小数位错误（#4936）、TR35 日期格式（#2937）、DateTimeInput 缺陷（#3040）
- OpenUI：必填 DatePicker 无法提交（#2034）、Popover 内日期选择失效（#2044）、货币默认 USD 无币种码（#2051）
- 共性：真实生产场景暴露的 i18n 细节缺陷，且重灾区高度重合——货币格式问题两项目同日修复

**（3）流式渲染性能与 LLM 输出容错 —— json-render、OpenUI**
- json-render：9-PR 栈覆盖增量解析（消除 O(n²) 退化）、按状态路径订阅、chunk 批量提交、聊天续渲染
- OpenUI：未闭合括号容错（#2042），LLM 输出不渲染问题
- 共性：LLM 流式输出→UI 被双方认定为第一核心场景

**（4）跨端/跨语言行为一致性 —— 全部四项目**
- a2ui（Python/Swift/Dart/TS 四语言对齐）、OpenUI（TS/Swift/Kotlin，#2041）、json-render（React/RN/Solid 三渲染器，#659）、CopilotKit（React/Vue/Angular/RN 四端）
- 共性：“一次定义、多端一致”既是共同卖点，也是共同痛点（a2ui #3998 校验漂移正在侵蚀该卖点）

**（5）协议互操作 —— a2ui ↔ OpenUI、CopilotKit**
- OpenUI 寻求 Express/OpenUI Lang 与 a2ui 语法统一（#3214，战略级）；CopilotKit 提交零依赖 A2UI 渲染器（#8887）与 Python A2UI 后端文档（#8354）
- a2ui 处于被集成的协议枢纽位置，生态位正在形成

---

## 4. 差异化定位分析

| 维度 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| 生态层级 | UI 描述协议 + 多语言 SDK | 端到端栈（DSL + Gateway + 组件 + 模板） | 渲染引擎（spec → shadcn UI） | Agent 应用框架 |
| 技术路线 | catalog 模型、跨语言语义对齐、高频 BREAKING | 自有 lang-core DSL、Changesets 发布自动化 | 细粒度响应式 + diff 引擎 + YAML 增量编译 | 多前端集成、LangChain/LangGraph、MCP Apps |
| 目标用户 | 需要跨端一致性的企业与 agent SDK 团队 | 快速构建 AI 界面/仪表盘的自托管与云用户 | 在 AI 应用中内嵌生成式 UI 的前端开发者 | 构建生产级 copilot 的全栈团队 |
| 生态策略 | 做标准（被集成） | 主动对接 a2ui 换取互操作 | 深耕 AI SDK 流式场景 | 向上整合协议（A2UI）与传输层（MCP） |
| 所处阶段 | 协议成形期（pre-1.0，core 0.10 / agent 0.15） | 发布冲刺期（公测约 9 个月） | 工程攻坚期（单点依赖） | 成熟扩展期（1.91.x） |

**一句话画像**：a2ui 卖“协议与跨端一致性”，OpenUI 卖“端到端交付速度”，json-render 卖“渲染性能纵深”，CopilotKit 卖“框架整合与生产就绪度”。四者已形成协议层—全栈层—引擎层的栈式分工而非零和竞争。

---

## 5. 社区热度与成熟度

- **讨论热度**：a2ui 一枝独秀——50 条 Issue 活跃、#2160 单帖 23 评论、Zod 议题占热门前 30 约三分之一，且 `first-line-handled` 标签显示一线响应快（但闭环慢）；生态方主动上门是独特信号。
- **工程速度**：OpenUI 最快——单日 15 条 PR 关闭、多条当日开当日关；代价是外部用户信号为零，需警惕社区入口缺失。
- **贡献结构**：CopilotKit 最均衡——13 位贡献者，且出现“报 issue 当天自带修复 PR”的自闭环协作（#8888→#8889）；json-render 最脆弱——9 个 PR 100% 来自单一作者，bus factor 风险显著。
- **成熟度梯度**：CopilotKit（1.91.x，投入文档重构与安全基建）> a2ui（pre-1.0 但具多语言发布纪律）> OpenUI（高强度快速迭代）> json-render（垂直攻坚，成熟度本窗口无法判断）。
- **共同短板**：四项目 Issue 关闭数均为零；PR 审查积压是普遍瓶颈（a2ui 1:11、CopilotKit 文档栈滞留 30-42 天、json-render 9 条全部待审），仅 OpenUI 例外。

---

## 6. 值得关注的趋势信号

1. **Zod 迁移成为合规闸门**：同一 CVE 同时阻塞两大框架的企业用户，“安全公告→审计→升级”链条直接传导至 Issue 区（a2ui #4147 明言“任何组织采用的前置条件”）。**参考**：引入生成式 UI 库前先审计传递依赖树，fix 版本已明确（zod 4.6.6+ 或双栈子路径导入）。
2. **协议标准卡位战开启**：a2ui 同日被 OpenUI 与 CopilotKit 对接，类似 OpenAPI 之于 REST 的时刻。**参考**：选型优先考察协议的生态对接面与跨实现一致性测试（a2ui #2501/#2028），而非单语言功能丰富度。
3. **流式性能是分水岭，signals 架构下沉**：json-render 以 1,967 个真实元素 + 1,000 次状态更新的基准展示“增量解析→按路径订阅→批量提交→续渲染”端到端方案，细粒度响应式正从框架层下沉为渲染引擎公共基建。**参考**：评估库时看流式基准数据，静态 demo 无参考意义。
4. **基础组件 i18n 正确性决定生产可用性**：货币小数位（39/162 币种）、TR35 日期格式在两项目同日暴雷。**参考**：上生产前对日期/货币/校验组件做专项验证。
5. **安全重心移向供应链与数据边界**：lockfile 绕过（a2ui #2581）、未净化 JSON Pointer 的原型污染（#2576/#2577，**104 天无 fix PR**）、agent payload 直通数据模型——agent 生态特有的攻击面正在显形；CopilotKit 的命名密钥与 fail-closed 凭据校验是同方向的防御动作。
6. **“fix PR 存在” ≠ “已修复”**：json-render 全部 9 项修复滞留在待合并状态、线上带病运行；a2ui 安全三事项长期未闭环。**参考**：企业用户跟踪问题时须同时跟踪 fix PR 合并状态与发版节奏，而非 issue 是否被回应。
7. **MCP 向 UI 承载层延伸**：CopilotKit 将 MCP Apps host 收进 core（#8821，breaking）并补齐文件下载（#8884），MCP 正从工具调用协议扩展为应用交互层——其与 A2UI 协议层的叠加关系值得持续观察，可能定义下一轮集成模式。

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报
**日期：2026-12-22 | 数据来源：github.com/a2ui-project/a2ui**

---

## 1. 今日速览

a2ui 今日维持高活跃度：过去 24 小时 **50 条 Issue 更新**（全部为活跃讨论，0 关闭）、**50 条 PR 更新**（46 条待合并，4 条已合并/关闭），并一次性发布 **5 个新版本**，覆盖 Python、Swift、Dart/CLI 三条技术栈。社区讨论焦点高度集中：Zod 依赖解耦与 Zod 4 迁移相关议题占据热门 Issue 前十中的多数席位（[#2160](https://redirect.github.com/a2ui-project/a2ui/issues/2160) 单帖 23 条评论）。整体判断：发布节奏强劲、多语言同步推进是健康信号，但 Issue 关闭为零、PR 审查吞吐偏低（46:4），积压呈上行趋势，尤其安全类 Issue 长期未闭环需警惕。

---

## 2. 版本发布（5 个）

| 版本 | 类型 | 关键内容 |
|---|---|---|
| [python/a2ui-core v0.10.0](https://github.com/a2ui-project/a2ui/releases) | ⚠️ BREAKING | `MessageProcessor.add_catalog` 向已存在的协议兼容 surface 传播新 catalog（新增 `SurfaceModel.add_catalog`） |
| [python/a2ui-agent-sdk v0.15.0](https://github.com/a2ui-project/a2ui/releases) | ⚠️ BREAKING | 依赖锁定 `a2ui-core>=0.10.0,<0.11.0`；引入 `FunctionCall` 返回类型强校验 |
| [python/a2ui-agent-experimental v0.2.1](https://github.com/a2ui-project/a2ui/releases) | 修复 | `form` 将非 `DataBinding` 数值包装为 `FormatNumber(value=...)`，兼容 agent-sdk 0.15.0（[#4565](https://redirect.github.com/a2ui-project/a2ui/pull/4565)） |
| [Swift v0.14.0](https://github.com/a2ui-project/a2ui/releases) | ⚠️ BREAKING | `addCatalog(_:)` 传播语义对齐 Python；`ExpressionParser` 支持 `null` 字面量 |
| [A2UI CLI v0.8.0](https://github.com/a2ui-project/a2ui/releases) | ⚠️ BREAKING | 要求 Dart `a2ui_core ^0.12.0` |

**迁移注意事项：**
- **Python 用户**：core 与 agent-sdk 必须同步升级（0.10.x + 0.15.x），且不要依赖“已激活 surface 与后续 `add_catalog` 注册的兼容 catalog 相互隔离”这一旧假设。
- **Swift 用户**：`SurfaceViewModel.catalogs` 与 `NodeResolver.catalogs` 改为 `public private(set) var`，依赖旧可见性行为的代码需调整。
- **Dart/CLI 用户**：需将 `a2ui_core` 约束提升至 `^0.12.0` 并适配 core 侧破坏性变更。

**亮点观察**：Python 0.10.0 与 Swift 0.14.0 在同一窗口发布**同构的 catalog 传播语义**，是跨语言行为对齐的明确信号（直接呼应社区在 [#2501](https://redirect.github.com/a2ui-project/a2ui/issues/2501) 提出的差异一致性诉求）。

---

## 3. 项目进展

今日 4 条 PR 合并/关闭。从 release notes 可确认 **[#4565](https://redirect.github.com/a2ui-project/a2ui/pull/4565) 已合并**——修复 experimental 包与 agent-sdk 0.15.0 严格返回类型校验的兼容性，直接支撑 v0.2.1 发布（其余 3 条未进入热门列表）。

待合并管道中的实质性推进（按战略权重排序）：

- **[#4884](https://redirect.github.com/a2ui-project/a2ui/pull/4884)** `feat(web_core)!: run internals on zod/v4, accept zod 3 and zod 4 catalogs` — 明确 supersede #2753、#3825、#4399 三个 PR，是 Zod 迁移碎片化方案的收敛点，设计锚定在 #2160 的评论区共识。
- **[#4431](https://redirect.github.com/a2ui-project/a2ui/pull/4431)** 零依赖 catalog 模型，将 Zod 从 web_core 核心解耦 — [#2160](https://redirect.github.com/a2ui-project/a2ui/issues/2160) 完整抽象方向的落地实现。
- **[#4761](https://redirect.github.com/a2ui-project/a2ui/pull/4761)** 解除全局 Zod 3 pin，解锁 `@google/adk` 共存使用。
- **[#4887](https://redirect.github.com/a2ui-project/a2ui/pull/4887)**（dependabot）14 项依赖更新，含 zod 3.25.76 → 4.6.6（即 CVE 修复版本）。
- **[#4936](https://redirect.github.com/a2ui-project/a2ui/pull/4936)**（今日新开）`formatCurrency` 按币种自身小数位处理，修复 #4916 第一点——162 种货币中 39 种受影响（如日元错误显示两位小数）。

**整体评估**：单日合并量（4）与待审查量（46）比例约为 1:11，审查吞吐是当前最明显的瓶颈；但 release 侧一日 5 版的表现说明 CI/CD 与发布流程运转良好。Zod 迁移主线已从“多个平行方案”进入“收敛归一”阶段，是本周期最大的结构性进展。

---

## 4. 社区热点

| Issue | 热度 | 核心诉求 |
|---|---|---|
| [#2160](https://redirect.github.com/a2ui-project/a2ui/issues/2160) Zod 解耦总计划 | 23 评论 / 6 👍 | web_core 依赖 zod ^3.25.x 造成版本锁定，社区给出完整 Schema 抽象路线图 |
| [#4192](https://redirect.github.com/a2ui-project/a2ui/issues/4192) GHSA-mrhx-c7xc-m3w5 临时方案 | 9 评论 | 企业用户请求临时依赖 zod ^4.6.6 + `"zod/v3"` 导入以过安全审计 |
| [#1248](https://redirect.github.com/a2ui-project/a2ui/issues/1248) 用原生 JSON Schema 定义 ComponentApi | 8 评论 | 已维护 JSON Schema/TS interface 的团队不想被迫转写 Zod |
| [#2002](https://redirect.github.com/a2ui-project/a2ui/issues/2002) zod 改为 peer dependency | 6 评论 | 应用侧使用 zod 3 新版本或 zod 4 时产生类型冲突 |
| [#3214](https://redirect.github.com/a2ui-project/a2ui/issues/3214) Express 与 OpenUI Lang 语法统一 | 5 评论 / 6 👍 | OpenUI 团队（2026 年 3 月起公测的生成式 UI 栈）主动寻求互操作 |
| [#4059](https://redirect.github.com/a2ui-project/a2ui/issues/4059) markdown-it 与 web_core 0.15.0 peer 冲突 | 4 评论 | 版本冲突问题第三次复发（#1766、#1930 同类） |

**背后主线**：Zod 相关议题在前 30 条热门 Issue 中约占三分之一，且横跨“抽象解耦（#2160/#4431）— 双栈兼容（#4884）— 安全合规（#4192/#4147）— peer 依赖（#2002）”四个层次，是当前社区最大公约数。生态侧（OpenUI、CopilotKit 集成者 [#4204](https://redirect.github.com/a2ui-project/a2ui/pull/4204)）主动对接，显示 a2ui 作为生成式 UI 协议的生态位正在形成。

---

## 5. Bug 与稳定性

**🔴 安全类（最需关注，均无 fix PR）**

- [#2576](https://redirect.github.com/a2ui-project/a2ui/issues/2576) `DataModel.set()` JSON Pointer 未净化 → 原型污染（Python core）
- [#2577](https://redirect.github.com/a2ui-project/a2ui/issues/2577) 未受信 agent payload 的 path 直通 `surface.data_model.set()` → 原型污染传播链
- [#2581](https://redirect.github.com/a2ui-project/a2ui/issues/2581) 发布脚本 `touch yarn.lock && yarn install` 绕过 lockfile → 供应链风险
- [#4147](https://redirect.github.com/a2ui-project/a2ui/issues/4147) Zod CVE-2023-54404（zod 3.25.76 受影响，4 👍）→ 修复路径已明确指向 [#4884](https://redirect.github.com/a2ui-project/a2ui/pull/4884) / [#4887](https://redirect.github.com/a2ui-project/a2ui/pull/4887) / [#4761](https://redirect.github.com/a2ui-project/a2ui/pull/4761)

**🟠 P2 功能性 Bug（标注 fix 状态）**

- [#3812](https://redirect.github.com/a2ui-project/a2ui/issues/3812) zod 4 下 `result.error.errors` 为 undefined → 校验错误抛 TypeError｜fix: [#3825](https://redirect.github.com/a2ui-project/a2ui/pull/3825)（已被 #4884 supersede）
- [#3998](https://redirect.github.com/a2ui-project/a2ui/issues/3998) JSON Schema→Zod 转换丢失关键字，TS/Python/Dart 校验行为不一致｜fix: [#4057](https://redirect.github.com/a2ui-project/a2ui/pull/4057)（覆盖表格行 1/2/6）
- [#4346](https://redirect.github.com/a2ui-project/a2ui/issues/4346) v1.0 payload 接受 v0.9 的 `path`/`call` 键并渲染为字面量对象（版本混用校验缺口）
- [#2937](https://redirect.github.com/a2ui-project/a2ui/issues/2937) `formatDate` 破坏 TR35 引号字面量与 `EEE`｜fix: [#3787](https://redirect.github.com/a2ui-project/a2ui/pull/3787)
- [#3138](https://redirect.github.com/a2ui-project/a2ui/issues/3138) basic catalog `numeric` 校验拒绝 number 型 TextField 写入的字符串值
- [#3040](https://redirect.github.com/a2ui-project/a2ui/issues/3040) DateTimeInput time-only 模式仍显示日期选择器、min/max 被忽略
- [#4059](https://redirect.github.com/a2ui-project/a2ui/issues/4059) `@a2ui/markdown-it@0.2.2` peer 依赖与 web_core 0.15.0 冲突
- [#2080](https://redirect.github.com/a2ui-project/a2ui/issues/2080) SSR 下 `A2uiSurface` 崩溃（`useSyncExternalStore` 缺 `getServerSnapshot`）— 7 月至今
- [#4279](https://redirect.github.com/a2ui-project/a2ui/issues/4279) basic catalog 无条件向 document 注入样式表

---

## 6. 功能请求与路线图信号

**下一版本高概率纳入（已有活跃 PR 支撑）**

- Zod 4 双栈兼容：[#4884](https://redirect.github.com/a2ui-project/a2ui/pull/4884)（状态已进入 waiting-for-author-response，收尾阶段）
- Zod 核心解耦模型：[#4431](https://redirect.github.com/a2ui-project/a2ui/pull/4431)
- JSON Schema 关键字补齐：[#4057](https://redirect.github.com/a2ui-project/a2ui/pull/4057)
- TR35 日期格式修复：[#3787](https://redirect.github.com/a2ui-project/a2ui/pull/3787)
- 货币小数位修复：[#4936](https://redirect.github.com/a2ui-project/a2ui/pull/4936)（今日新开）
- Dart `CommonSchemasV1` 补齐 Action/ChildList/ComponentId：[#4913](https://redirect.github.com/a2ui-project/a2ui/pull/4913)

**路线图信号（讨论充分，尚无实现 PR）**

- **生态互操作**：[#3214](https://redirect.github.com/a2ui-project/a2ui/issues/3214) 与 OpenUI 统一 Express/OpenUI Lang 语法 — 战略级信号，涉及 prompt generator 与多框架 adapter
- **跨语言质量基建**：[#2501](https://redirect.github.com/a2ui-project/a2ui/issues/2501) 四实现差异一致性测试、[#2028](https://redirect.github.com/a2ui-project/a2ui/issues/2028) 平台无关一致性测试 — 与本次 Python/Swift 同构 release 方向一致
- **平台扩展**：[#3252](https://redirect.github.com/a2ui-project/a2ui/issues/3252) Swift 渲染器支持 visionOS/tvOS/watchOS
- **包体与主题解耦**：[#3622](https://redirect.github.com/a2ui-project/a2ui/issues/3622) 可插拔图标集（脱离 Material Icons 强绑定）
- 评估工具链：[#2200](https://redirect.github.com/a2ui-project/a2ui/issues/2200) `a2ui_scorer` 失败分类而非统一归零

---

## 7. 用户反馈摘要

**真实痛点（按出现频次与强度）**

1. **企业安全合规被阻塞**：[#4147](https://redirect.github.com/a2ui-project/a2ui/issues/4147) 直言 CVE 修复是 "任何组织采用的前置条件"；[#4192](https://redirect.github.com/a2ui-project/a2ui/issues/4192) 的企业共享 chat 包场景同样卡在 GHSA 通报上。
2. **依赖地狱反复发作**：[#4059](https://redirect.github.com/a2ui-project/a2ui/issues/4059) 是 markdown-it peer 冲突的**第三次**复发（#1766、#1930），monorepo 用户升级 0.15.0 即撞墙；[#2522](https://redirect.github.com/a2ui-project/a2ui/issues/2522) 反映 React peer 范围收窄也造成升级摩擦。
3. **跨语言行为漂移**：[#3998](https://redirect.github.com/a2ui-project/a2ui/issues/3998)（校验结果不一致）、[#4401](https://redirect.github.com/a2ui-project/a2ui/issues/4401)（Dart 错误缺字段路径）— 侵蚀“一次定义、多端一致”的核心卖点。
4. **基础组件实际体验粗糙**：日期/数值输入是重灾区（[#1673](https://redirect.github.com/a2ui-project/a2ui/issues/1673)、[#3040](https://redirect.github.com/a2ui-project/a2ui/issues/3040)、[#3138](https://redirect.github.com/a2ui-project/a2ui/issues/3138)、[#2937](https://redirect.github.com/a2ui-project/a2ui/issues/2937)），多为真实应用中暴露的细节缺陷。

**满意点**

- 四语言 SDK 同步演进、今日同构 release 展现了罕见的工程纪律；
- `first-line-handled` 标签在热门 Issue 中广泛出现，一线响应速度快；
- 生态方（OpenUI、CopilotKit 集成者）与社区贡献者持续提交文档与修复类 PR（今日活跃 PR 中文档类占 7 条，如 [#4760](https://redirect.github.com/a2ui-project/a2ui/pull/4760)、[#4313](https://redirect.github.com/a2ui-project/a2ui/pull/4313)）。

---

## 8. 待处理积压

**⚠️ 安全三项 — 开启 104 天（2026-09-09 起），状态仍为 needs review，无 fix PR：**
- [#2576](https://redirect.github.com/a2ui-project/a2ui/issues/2576) 原型污染（DataModel）
- [#2577](https://redirect.github.com/a2ui-project/a2ui/issues/2577) 原型污染（MessageProcessor 路径传播）
- [#2581](https://redirect.github.com/a2ui-project/a2ui/issues/2581) 发布脚本供应链风险

> 提示：三项均为安全敏感问题，且与 #4147 反映的“企业采用门槛”诉求形成叠加效应，建议优先排期或至少给出处置时间表。

**长期未闭环（按开启时长）**
- [#1171](https://redirect.github.com/a2ui-project/a2ui/issues/1171) MarkdownRenderer v0.9 抽象 — 约 8 个月（2026-04-14）
- [#1248](https://redirect.github.com/a2ui-project/a2ui/issues/1248) JSON Schema 定义组件 — 约 8 个月（2026-04-21，8 条评论仍活跃）
- [#1673](https://redirect.github.com/a2ui-project/a2ui/issues/1673) DateTimeInput 解析 — 约 6 个月
- [#2080](https://redirect.github.com/a2ui-project/a2ui/issues/2080) SSR 崩溃 — 约 5 个月
- [#2028](https://redirect.github.com/a2ui-project/a2ui/issues/2028) 平台无关一致性测试 — 约 5 个月

**结构性提醒**：今日 50 条 Issue 活跃而 0 关闭、46 条 PR 待合并，若维持当前吞吐，热门讨论（尤其 Zod 主线三个 PR：#4884/#4431/#4761 的合并顺序与互相影响）可能形成二次积压。建议在 Zod 迁移收敛窗口明确 PR 合并次序，避免 #2753/#3825/#4399 被 supersede 的教训重演。

---
*本报告基于 2026-12-22 过去 24 小时 GitHub 数据自动聚合生成。*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目动态日报 · 2026-12-22

**仓库**：[thesysdev/openui](https://github.com/thesysdev/openui) | **数据窗口**：过去 24 小时

---

## 1. 今日速览

今日项目呈现**"社区静默、工程高强度"**的典型形态：24 小时内 **0 条 Issue 动**、**0 个新版本发布**，但 PR 端出现 **28 条更新**（13 条待合并、15 条已关闭/合并），触达 PR 的关闭率约 **54%**。修复节奏极快——[#2043](https://redirect.github.com/thesysdev/openui/pull/2043)–[#2046](https://redirect.github.com/thesysdev/openui/pull/2046)、[#2048](https://redirect.github.com/thesysdev/openui/pull/2048) 等多条修复从创建到关闭在同一天内完成，[#2052](https://redirect.github.com/thesysdev/openui/pull/2052) 甚至今日开、今日关。活动主体为核心维护者（Aditya-thesys、AbhinRustagi、i-subham23）加自动化机器人，外部贡献者 CJstate 悬置 15 天的 [#1850](https://redirect.github.com/thesysdev/openui/pull/1850) 今日落定。Changesets 发布 PR [#2050](https://redirect.github.com/thesysdev/openui/pull/2050) 持续累积变更，项目正处于**发布前冲刺**状态。

---

## 2. 版本发布

今日无新版本发布，但存在明确发布信号：

- **[#2050 chore: version packages](https://redirect.github.com/thesysdev/openui/pull/2050)**（OPEN，今日更新）：由 Changesets 机器人自动生成，合并后各包将自动发布至 npm。今日该 PR 持续更新，说明新变更仍在并入——今日关闭的系统提示词重构（[#2002](https://redirect.github.com/thesysdev/openui/pull/2002)、[#2005](https://redirect.github.com/thesysdev/openui/pull/2005)）、lang-core 修复批次与 react-components UI 修复批次大概率随此版本落地。

---

## 3. 项目进展

今日 15 条 PR 关闭（注：数据未区分"合并"与"关闭未合并"，结合发布 PR 累积行为判断，预计绝大部分为合并），按主题分为四条线：

**A. 系统提示词架构统一（架构级进展）**
- **[#2002](https://redirect.github.com/thesysdev/openui/pull/2002)** 系统提示词完整描述库：修正 `Stat(value: number | null, …)`、`Chips(type: "single" | "multiple")` 等签名，模型读到的 API 规格从此准确。
- **[#2005](https://redirect.github.com/thesysdev/openui/pull/2005)** 模板/示例/文档统一调用 `generateSystemPrompt({ library, promptOptions })`，与自托管应用完全一致，所有提示词选项全端生效。
- **[#2009](https://redirect.github.com/thesysdev/openui/pull/2009)** server SDK（TS + Python）测试夹具改用当前错误码 `DASHBOARD_NOT_GENERATED`。
- 意义：为 Gateway 从 prompt 读取库、进而支持 [#2007](https://redirect.github.com/thesysdev/openui/pull/2007) 的 `openui: { library }` 请求字段铺平了道路。

**B. lang-core 正确性修复**
- **[#2034](https://redirect.github.com/thesysdev/openui/pull/2034)** Date 值判定为非空，修复单选 DatePicker 必填永远无法提交。
- **[#2048](https://redirect.github.com/thesysdev/openui/pull/2048)** `mergeStatements` 保留被 `$state` 默认值引用的语句，修复补丁合并破坏程序的问题。
- **[#1850](https://redirect.github.com/thesysdev/openui/pull/1850)**（12-07 开、今日关）序列化器为不安全对象键加引号，修复 `{"first-name": "Ada"}` 解析→序列化→解析的键损坏。

**C. react-components UI 修复批次（全部当日闭环）**
- **[#2044](https://redirect.github.com/thesysdev/openui/pull/2044)** DatePicker 可在 Popover 内使用并支持完整键盘操作。
- **[#2045](https://redirect.github.com/thesysdev/openui/pull/2045)** Safari 图表轴标签归位 + 图例均匀间距。
- **[#2046](https://redirect.github.com/thesysdev/openui/pull/2046)** RTL 轮播分页修复 + Prism 高亮懒加载（减小包体积）。
- **[#2043](https://redirect.github.com/thesysdev/openui/pull/2043)** List 标记按 Lucide 图标渲染而非纯文字。

**D. 模板生态**
- **[#2052](https://redirect.github.com/thesysdev/openui/pull/2052)** LangGraph starter 显式安装 `ws`，修复 pnpm 下 `next build` 失败（当日开、当日关）。

**整体评估**：单日关闭 15 条 PR、覆盖 4 个方向，其中提示词统一属架构级推进；叠加待合并的发布 PR，**单日推进幅度显著**。

---

## 4. 社区热点

今日 **0 新 Issue、PR 评论数均为 0、👍 均为 0**，无讨论热度可排名。实际活跃项与值得关注的诉求如下：

- **[#2050](https://redirect.github.com/thesysdev/openui/pull/2050)** / **[#1988](https://redirect.github.com/thesysdev/openui/pull/1988)**：两条机器人 PR 是今日唯二持续更新项（版本累积与模板依赖刷新），反映发布自动化运转正常。
- **[#2007 docs: send the library in the openui request field](https://redirect.github.com/thesysdev/openui/pull/2007)**（OPEN，12-17 起）：今日最有信息量的待办项。其诉求是 Gateway 按请求中发送的库规范校验、而非从 prompt 提取，**使任意自定义 system prompt 都能工作**——这是降低对官方提示词绑定的关键解耦。其前置依赖 [#2005](https://redirect.github.com/thesysdev/openui/pull/2005) 今日已关闭，该 PR 已解除阻塞。
- 社区信号：外部贡献者 **CJstate** 的 15 天长跑 PR [#1850](https://redirect.github.com/thesysdev/openui/pull/1850) 今日关闭，社区贡献被整合的正面信号。

---

## 5. Bug 与稳定性

今日无 Issue 端新 Bug/崩溃/回归报告，问题均经由修复 PR 呈现。按严重程度排列：

**已修复（PR 已关闭）：**

| 严重度 | 问题 | PR | 状态 |
|---|---|---|---|
| 🔴 高 | 对象键序列化损坏（如 `"first-name"` 被解析为减法表达式） | [#1850](https://redirect.github.com/thesysdev/openui/pull/1850) | ✅ 已关闭 |
| 🔴 高 | 必填单选 DatePicker 永远无法通过校验提交 | [#2034](https://redirect.github.com/thesysdev/openui/pull/2034) | ✅ 已关闭 |
| 🔴 高 | `mergeStatements` 删除 `$state` 默认值引用的语句，程序悬空 | [#2048](https://redirect.github.com/thesysdev/openui/pull/2048) | ✅ 已关闭 |
| 🔴 高 | LangGraph starter 在 pnpm 下 `next build` 失败 | [#2052](https://redirect.github.com/thesysdev/openui/pull/2052) | ✅ 已关闭 |
| 🟠 中高 | RTL 页面轮播无前进箭头、窄屏跳页；全量打包 Prism | [#2046](https://redirect.github.com/thesysdev/openui/pull/2046) | ✅ 已关闭 |
| 🟠 中高 | Popover 内选日期即关闭且值不更新、无键盘支持 | [#2044](https://redirect.github.com/thesysdev/openui/pull/2044) | ✅ 已关闭 |
| 🟡 中 | Safari 轴标签压在柱上、图例值贴边 | [#2045](https://redirect.github.com/thesysdev/openui/pull/2045) | ✅ 已关闭 |
| 🟡 中 | 图标名（"check"/"globe"）被渲染为文字 | [#2043](https://redirect.github.com/thesysdev/openui/pull/2043) | ✅ 已关闭 |

**Bug 已有 fix PR、待合并（OPEN）：**

| 严重度 | 问题 | fix PR | 状态 |
|---|---|---|---|
| 🔴 高 | 未闭合括号吞噬后续语句，整段输出不渲染（LLM 输出容错） | [#2042](https://redirect.github.com/thesysdev/openui/pull/2042) | ⏳ 待合并 |
| 🔴 高 | 字段无法绑定 `$variable` 单项（`Checkbox($items[i].done)` 勾选丢失/覆盖整变量） | [#2040](https://redirect.github.com/thesysdev/openui/pull/2040) | ⏳ 待合并 |
| 🟡 中 | 纯空格字符串通过必填校验（TS/Swift/Kotlin 三端） | [#2041](https://redirect.github.com/thesysdev/openui/pull/2041) | ⏳ 待合并 |
| 🟡 中 | 生成仪表盘标题违规 + 货币格式默认 USD 无币种码 | [#2051](https://redirect.github.com/thesysdev/openui/pull/2051) | ⏳ 待合并 |

---

## 6. 功能请求与路线图信号

今日无 Issue 端新功能请求，但从开放 PR 可清晰读出方向：

- **实时数据能力**：[#2047](https://redirect.github.com/thesysdev/openui/pull/2047) 为仪表盘增加 Refresh 按钮并要求每个查询带刷新间隔——功能 PR 已就绪，**很可能进入下一版本**。
- **API 面简化**：[#2053](https://redirect.github.com/thesysdev/openui/pull/2053) 使 `instructions` 无需 `cloud: true` 即生效，明确弃用路径——自托管与云能力的提示词行为进一步统一。
- **Gateway 解耦**：[#2007](https://redirect.github.com/thesysdev/openui/pull/2007) 记录 `openui: { library }` 请求字段，支持自定义库规范校验，配合今日合并的 #2002/#2005 构成完整演进链。
- **多端 SDK 布局**：[#2041](https://redirect.github.com/thesysdev/openui/pull/2041) 的校验修复横跨 TypeScript、**Swift、Kotlin**，暗示移动端 SDK 已存在或在规划中。
- **发布工程成熟度**：Changesets（[#2050](https://redirect.github.com/thesysdev/openui/pull/2050)）+ 模板自动刷新（[#1988](https://redirect.github.com/thesysdev/openui/pull/1988)）双机器人协同，发布流程自动化程度高。

---

## 7. 用户反馈摘要

今日 **0 条 Issue、0 条评论**，无直接用户反馈可提炼——以下为修复 PR 问题陈述中折射的**间接真实使用场景**（诚实标注：非今日用户原文）：

- **构建工具链**：pnpm 用户使用 LangGraph starter 无法完成 `next build`（#2052）。
- **多语言/多浏览器**：RTL 语言用户轮播不可用、Safari 用户图表标签错位、窄屏手机用户跳页与贴边（#2045/#2046）。
- **表单场景**：过滤面板中 Popover + DatePicker 组合失效、必填日期无法提交（#2044/#2034）。
- **双向绑定列表编辑**：典型待办清单 `Checkbox($items[i].done)` 勾选不生效，说明用户已在生产中使用变量单项绑定（#2040）。
- **LLM 容错需求**：模型输出未闭合括号导致整段不渲染，反映真实生成场景对解析器鲁棒性的硬需求（#2042）。

---

## 8. 待处理积压

- **[#1988](https://redirect.github.com/thesysdev/openui/pull/1988)**（OPEN，自 12-16，已 6 天）：模板/示例/示例锁文件刷新 PR 持续待合并。建议在合并 [#2050](https://redirect.github.com/thesysdev/openui/pull/2050) 发布前处理，否则新版本发布后模板将滞后。
- **[#2050](https://redirect.github.com/thesysdev/openui/pull/2050)**（OPEN）：发布决策悬置中，维护者需确定发版窗口；每多一天合并，累积的 15+ 修复交付即延迟一天。
- **[#2007](https://redirect.github.com/thesysdev/openui/pull/2007)**（OPEN，自 12-17，5 天）：前置 #2005 今日已关闭，**已解除阻塞**，建议优先安排评审，完成提示词解耦叙事的收尾。
- **[#2040](https://redirect.github.com/thesysdev/openui/pull/2040) / [#2041](https://redirect.github.com/thesysdev/openui/pull/2041) / [#2042](https://redirect.github.com/thesysdev/openui/pull/2042)**：三条昨起开出的高价值修复，尚不算积压，但建议纳入本轮发布一并收编。
- Issue 端今日无数据，无法评估 Issue 层面积压——**建议关注 Issue 流量为零是否为异常**（如标签/入口问题），否则将持续缺失外部用户信号。

---

*数据说明：PR 状态数据未区分"合并"与"关闭未合并"，本报告以"关闭"表述并依据发布 PR 累积行为推断合并比例；评论数字段缺失（undefined），社区热度排名不可用。*

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render 项目动态日报

**仓库**：[vercel-labs/json-render](https://github.com/vercel-labs/json-render)
**报告日期**：2026-12-22 ｜ **数据窗口**：过去 24 小时

---

## 1. 今日速览

过去 24 小时项目呈现「**内部高强度开发、外部社区静默**」的鲜明特征：Issue 端零动静（新开 0 / 活跃 0 / 关闭 0），无新版本发布，无 PR 合并，但单日涌入 **9 个待评审 PR**（[#655](https://redirect.github.com/vercel-labs/json-render/pull/655)–[#665](https://redirect.github.com/vercel-labs/json-render/pull/665)），全部出自同一作者 lahfir，且串成一条以「**流式渲染性能**」为主题的依赖链。这更像一次集中式的性能攻坚冲刺：从 YAML 增量解析、diff 引擎修正、细粒度状态订阅，到 React 按需重渲染与聊天消息续渲染，覆盖了流式 AI 输出渲染的完整链路。当前项目的瓶颈不在代码产出，而在**评审带宽**——9 个 PR（含一个 6 层依赖栈）全部待合并，社区互动（评论/👍）为零，需关注贡献者集中度风险。

---

## 2. 版本发布

今日无新版本发布，最新 Release 无更新。距离上一个发布版本的信息本窗口未提供，发布节奏待观察。

---

## 3. 项目进展

**合并进展：0 个 PR 合并、0 个关闭。** 今日的「进展」体现为提案层面：9 个新 PR 构成一套完整的流式渲染性能改造方案，按包分层如下：

| 层级 | PR | 类型 | 核心内容 |
|---|---|---|---|
| core | [#655](https://redirect.github.com/vercel-labs/json-render/pull/655) | fix | `diffToPatches` 数组由按引用比较改为按值比较，未变化的对象数组不再重复发送 |
| yaml | [#656](https://redirect.github.com/vercel-labs/json-render/pull/656) | perf | 流式解析只从最后一个未闭合元素开始增量解析，替代每行全量重解析 |
| core | [#658](https://redirect.github.com/vercel-labs/json-render/pull/658) | **feat** | `@json-render/core/store-utils` 新增按状态路径订阅能力，只通知读取了变更路径的元素 |
| core | [#659](https://redirect.github.com/vercel-labs/json-render/pull/659) | fix | 状态补丁为变更容器赋予新引用，修复流式追加行不渲染的问题 |
| react | [#660](https://redirect.github.com/vercel-labs/json-render/pull/660) | perf | 元素仅在其读取的状态路径变化时才重渲染 |
| react | [#661](https://redirect.github.com/vercel-labs/json-render/pull/661) | perf | 一个网络 chunk 携带多行时，批量应用并只触发一次 React 更新 |
| react | [#662](https://redirect.github.com/vercel-labs/json-render/pull/662) | perf | 流式 spec 只对比被流替换的元素，应用侧 spec 仍走全量对比 |
| react | [#663](https://redirect.github.com/vercel-labs/json-render/pull/663) | perf | 聊天消息增长时续写 spec 而非从首个 patch 重建，早段变化时才回退重建 |
| shadcn | [#665](https://redirect.github.com/vercel-labs/json-render/pull/665) | fix | 垂直 `Stack` 默认拉伸子元素，修复卡片 Grid 塌缩、输入框/表格/tabs 不撑满页面 |

**依赖栈结构**（评审/合并顺序关键）：
- `#655 → #656`（2 层）
- `#658 → #659 → #660 → #661 → #662 → #663`（**6 层深栈**）
- `#665` 独立

**量化信号**：[#660](https://redirect.github.com/vercel-labs/json-render/pull/660) 的基准测试使用 **1,967 个真实 shadcn 元素 + 1,000 次连续状态更新**；[#663](https://redirect.github.com/vercel-labs/json-render/pull/663) 以 **AI SDK 抓取的 20 条真实聊天回复**为测试样本。每个 PR 均附 Before/After 对照，工程严谨度高。

**结论**：这是一组方案设计完整、互相咬合的性能改造，但**尚未有一行代码合入主线**。项目「向前迈进」的幅度取决于评审落地速度——若整栈合并，流式渲染链路（解析 → diff → 订阅 → 重渲染 → 提交）将获得端到端优化。

---

## 4. 社区热点

**今日社区互动数据为零**：9 个 PR 均无评论（comments: undefined / 0）、无 👍，Issue 区无任何讨论。无热点可循。

值得注意的信号解读：
- 今日唯一的「热点」就是 PR 栈本身，但热度来自单一作者（lahfir）的集中产出，而非社区响应。
- 9 个精心编写、附基准测试的 PR 在提交后约一天内零互动，提示**评审响应可能存在延迟**，或该贡献者处于独立攻坚模式（不依赖讨论推进）。
- 社区侧无法从本窗口数据判断用户诉求，建议维护者主动为新 PR 补充 context 说明以吸引社区评审。

---

## 5. Bug 与稳定性

今日无用户报告的新 Bug（Issue 为 0），但 PR 描述中披露了 **4 个存量问题**，均已有对应 fix PR（即上述 PR 本身，**均未合并，线上代码仍带病运行**）。按严重程度排列：

| 严重度 | 问题 | 影响 | Fix PR | 状态 |
|---|---|---|---|---|
| 🔴 高 | **流式追加的状态数组行不渲染**：行数据流入已渲染的列表后，页面流式期间始终缺失；React Native 和 Solid 上有时在流结束后仍不显示 | 数据正确性/可见性问题，跨 React/RN/Solid 三个渲染器 | [#659](https://redirect.github.com/vercel-labs/json-render/pull/659)（依赖 [#658](https://redirect.github.com/vercel-labs/json-render/pull/658)） | 待合并 |
| 🟠 中 | **diff 引擎按引用比较数组**：流式 YAML 对象列表在后续每行都被整体重发 | 传输/计算冗余，流式场景下开销随内容增长放大 | [#655](https://redirect.github.com/vercel-labs/json-render/pull/655) | 待合并 |
| 🟠 中 | **YAML 编译器每行全量重解析**：长 spec 越流越慢（近似 O(n²)） | 流式渲染性能随文档长度退化 | [#656](https://redirect.github.com/vercel-labs/json-render/pull/656)（依赖 #655） | 待合并 |
| 🟡 中低 | **垂直 Stack 子元素收缩为内容尺寸**：短卡片 Grid 塌缩成细列，输入框/表格/tabs 不撑满页面 | shadcn 组件布局缺陷，视觉层面 | [#665](https://redirect.github.com/vercel-labs/json-render/pull/665) | 待合并 |

**稳定性提示**：#659 涉及 React Native / Solid 的持久性不渲染，属于用户可直接感知的正确性缺陷，建议优先评审其所在栈（#658 起步）。

---

## 6. 功能请求与路线图信号

今日无用户功能请求（Issue 为 0），但 PR 流向本身就是最强的路线图信号：

1. **细粒度响应式架构（明确信号）**：[#658](https://redirect.github.com/vercel-labs/json-render/pull/658) 是唯一的 `feat` 类型，将「元素按状态路径订阅」能力下沉到 `@json-render/core/store-utils`，为各渲染器提供 signals 式细粒度更新的公共基础设施。这是架构级方向，而非临时优化。
2. **AI SDK 聊天流式一等公民支持**：[#663](https://redirect.github.com/vercel-labs/json-render/pull/663) 直接以 AI SDK 聊天回复为优化对象（消息续渲染），配合 [#661](https://redirect.github.com/vercel-labs/json-render/pull/661) 的按网络 chunk 提交，表明 **「LLM 流式输出 → 界面」是项目认定的核心场景**。
3. **YAML spec 增量编译**：[#656](https://redirect.github.com/vercel-labs/json-render/pull/656) 表明 YAML 作为 spec 传输格式正在被认真投入。
4. **shadcn 组件打磨**：[#665](https://redirect.github.com/vercel-labs/json-render/pull/665) 延续对 shadcn 集成质量的投入。

**下一版本预判**：若整栈合入，下次发布极可能是一次以「流式渲染性能」为主题的更新。**迁移注意**：#665 改变了垂直 `Stack` 的默认布局语义（子元素默认拉伸，仅链接/按钮/badge/图片保持自身尺寸），依赖旧「收缩至内容」行为的用户需关注 release notes 中的行为变更说明。

---

## 7. 用户反馈摘要

**本窗口无 Issue 评论数据，无法提炼真实用户反馈。** 为避免数据编造，本节仅标注 PR 描述中由维护者（非用户）识别的痛点，供参考：

- 流式渲染一整页速度慢（#656、#661、#662 的动因）；
- 每次状态写入触发全页重渲染（#660 的动因，测试规模暗示真实页面可达约 2,000 个 shadcn 元素）；
- 聊天场景下消息增长导致 spec 全量重建的开销（#663 的动因）。

以上均为**维护者视角的工程痛点**，与用户侧实际反馈的重合度需待 Issue 活动恢复后验证。

---

## 8. 待处理积压

| 事项 | 说明 | 建议 |
|---|---|---|
| **9 个 PR 评审积压** | 全部 OPEN，含 6 层依赖栈（#658→#663）与 2 层栈（#655→#656） | 按栈底顺序评审（先 #655、#658、#665），栈顶 PR 的评审价值依赖底座合入 |
| **贡献者集中度风险** | 今日 100% PR 来自单一作者 lahfir | 关注 bus factor；鼓励其拆分或补充设计说明以降低评审门槛 |
| **发布节奏不明** | 本窗口无 Release 数据，9 个未合 PR 的成果尚未触达用户 | 建议在栈合并后尽快发版，兑现性能收益 |

**Issue 积压**：本窗口数据为空，无法评估长期未响应 Issue；建议下期报告补充 Issue 平均响应时长指标。

---

### 健康度小结

- **开发活跃度：★★★★☆** — 单日 9 个高质量 PR（附基准、分层清晰）
- **社区活跃度：★☆☆☆☆** — 零 Issue、零评论、零互动
- **交付效率：★★☆☆☆** — 0 合并、0 发布，成果全部滞留在待评审状态
- **整体判断**：项目处于健康的工程攻坚期，短期风险集中在**评审瓶颈与单点贡献依赖**，中期看点是流式性能栈能否完整落地并随版本发布兑现。

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目日报 | 2026-12-22

## 1. 今日速览

过去 24 小时项目共产生 **24 条动态**：Issue 更新 5 条（全部为活跃/跟进，关闭 0 条），PR 更新 19 条（待合并 17，合并/关闭 2），**无新版本发布**。整体活跃度**中等偏上**——表面落地量不大，但在途工作非常密集：文档重构栈持续推进，社区侧新增多个高质量修复与新功能 PR（零依赖 A2UI 渲染器、MCP Apps 文件下载、LangChain 并行工具调用修复）。24 小时内共有 **13 位不同贡献者**产生动态，来源多样性良好；主要瓶颈集中在 **PR 审查吞吐**（17 个开放 PR，其中多个已积压 30 天以上）。

---

## 2. 项目进展

### 今日合并/关闭（2 个 PR）

- **[#8891](https://redirect.github.com/CopilotKit/CopilotKit/pull/8891) · chore(showcase): 固定 AIMock 1.61.0 并为每个调用方分配命名密钥 — 已合并**（由后续 PR #8893 的描述确认为 merged）。将 Showcase 的 aimock wrapper 从 1.57.4 升级至 [AIMock 1.61.0](https://github.com/CopilotKit/aimock/releases/tag/v1.61.0)、锁定镜像 digest，并建立"每调用方一把命名 key + 已审核策略"机制，为 per-caller 限流与访问审计打下基础——属于安全基础设施类进展。
- **[#8890](https://redirect.github.com/CopilotKit/CopilotKit/pull/8890) · fix(channels-whatsapp): 空凭据拒绝启动 — 已关闭**。`WebhookServer` / `WhatsAppAdapter` 在 `appSecret` 或 `verifyToken` 为空或空白时抛出指名缺失凭据的明确错误，堵住"空字符串绕过 TypeScript 非空校验、服务静默带病运行"的隐患。

### 在途推进（今日有更新的开放 PR，按主题）

- **文档大重构（tylerslaton 的 7-PR 栈）**：[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)（搜索结果按页面排序，修复 "human in the loop" 搜不出 HITL 页、搜 "mastra" 排序错乱等）→ [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456)（Vue sub-agent delegation log 完整示例）→ [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)（Vue/Angular/RN/React SPA 每个前端×框架组合的真实 Quickstart，退役旧框架落地页）→ [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483)（全栈预览，标注 do-not-merge）。另有独立修复 [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)（Python quickstart 补齐 `azure-identity`、fail-closed 鉴权示例）、[#8382](https://redirect.github.com/CopilotKit/CopilotKit/pull/8382)（Vue 指南默认展示 Built-in Agent 工具）、[#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354)（Python A2UI 后端自动注入文档）。
- **架构收敛**：[#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821)（**breaking**）把共享 MCP Apps host 移入 core，让 React/Vue/Angular 复用 `@modelcontextprotocol/ext-apps` 单一集成并删除独立渲染包。
- **社区功能贡献**：[#8887](https://redirect.github.com/CopilotKit/CopilotKit/pull/8887)（`@copilotkit/a2ui` 零依赖渲染器）、[#8884](https://redirect.github.com/CopilotKit/CopilotKit/pull/8884)（MCP Apps 主机确认文件下载）、[#8893](https://redirect.github.com/CopilotKit/CopilotKit/pull/8893)（help chat 接入 aimock 密钥体系）。
- **社区修复贡献**：[#8889](https://redirect.github.com/CopilotKit/CopilotKit/pull/8889)、[#8896](https://redirect.github.com/CopilotKit/CopilotKit/pull/8896)、[#8895](https://redirect.github.com/CopilotKit/CopilotKit/pull/8895)、[#8853](https://redirect.github.com/CopilotKit/CopilotKit/pull/8853)。

**进展评估**：今日实际落地 2 个防御性加固，步伐平稳；但管道内 17 个开放 PR 覆盖一次文档重构 + 一次架构级整合 + 3 项新能力，若审查提速，项目将在文档质量与跨框架一致性上跨出一大步。当前前进速度主要受审查吞吐制约。

---

## 3. 社区热点

1. **[#7967 · Support Zod 4 in packages that still require Zod 3](https://redirect.github.com/CopilotKit/CopilotKit/issues/7967)**（6 评论 / 2 👍，今日仍有活动）—— 今日最热话题。起因是 Zod 安全公告 GHSA-mrhx-c7xc-…，用户升级被仍依赖 Zod 3 的包卡住，且与 #7816（Zod 4 声明兼容）问题相互交织。开放近 2 个月、讨论持续但尚无官方路线，是安全合规诉求最集中的 issue。
2. **[#8697 · migrate fails when launched through npm exec --package](https://redirect.github.com/CopilotKit/CopilotKit/issues/8697)**（3 评论，今日有活动）—— 用户在 1.91.0 固定版本 + 干净 checkout 场景下复现迁移失败，附完整组件代码。反映 CLI/升级路径的稳定性诉求。
3. **[#8888](https://redirect.github.com/CopilotKit/CopilotKit/issues/8888) → [#8889](https://redirect.github.com/CopilotKit/CopilotKit/pull/8889)** —— 报告者 anganger 当天自带修复 PR，属于"issue + 最小复现 + fix"的高质量闭环贡献，也是 Gemini 兼容话题的代表案例。
4. **文档栈 PR 群（#8432 / #8456 / #8486 / #8483 今日均有更新）** —— 当前社区可见度最高的工程线，从搜索排序到每框架×每前端组合的真实 Quickstart。

**诉求共性**：依赖安全合规（Zod）、非 OpenAI 模型（Gemini）的一等公民支持、文档与实际环境的一致性。

---

## 4. Bug 与稳定性（按严重程度排列）

| 问题 | 严重度 | 说明 | 修复状态 |
|---|---|---|---|
| [#8888](https://redirect.github.com/CopilotKit/CopilotKit/issues/8888) | **高** | `LangChainAdapter` 在同一 stream chunk 中只保留第一个并行 tool call，其余调用不到达客户端、不执行、不入历史（Gemini 典型行为）——功能性数据丢失 | 修复 PR [#8889](https://redirect.github.com/CopilotKit/CopilotKit/pull/8889) 已提交，待审查 |
| [#8697](https://redirect.github.com/CopilotKit/CopilotKit/issues/8697) | **中高** | `npm exec --package` 启动时 migrate 失败，CLI 迁移路径损坏 | ⚠️ 无修复 PR |
| [#7967](https://redirect.github.com/CopilotKit/CopilotKit/issues/7967) | **中（安全关联）** | 部分包依赖锁死 Zod 3，用户无法响应 Zod 安全公告 | ⚠️ 无修复 PR，讨论持续 |
| —（见 [#8896](https://redirect.github.com/CopilotKit/CopilotKit/pull/8896)） | **中** | runtime：tool call 无结果后，该线程后续所有消息全部失败 | 修复 PR #8896 今日提交 |
| —（见 [#8895](https://redirect.github.com/CopilotKit/CopilotKit/pull/8895)） | **低-中（基础设施）** | Railway 每服务只返回 50 实例，Showcase staging 部署被误判服务下线（项目已有 58 个环境） | 修复 PR #8895 今日提交 |
| —（见 [#8853](https://redirect.github.com/CopilotKit/CopilotKit/pull/8853)） | **低（示例）** | langgraph-js 动态 A2UI demo 在 Gemini 下生成无效 surface 仍报成功 | 修复 PR #8853 在途 |

今日无崩溃/回归类报告；问题集中在**适配层正确性**（LangChain/Gemini、CLI）与**依赖健康度**（Zod）两条线上。

---

## 5. 功能请求与路线图信号

- **[#8887 · @​copilotkit/a2ui 零依赖 A2UI 客户端渲染器](https://redirect.github.com/CopilotKit/CopilotKit/pull/8887)**：脱离 `@a2ui/web_core`、零运行时依赖，React 端一个组件 `<A2uiClient messages={messages} onAction={send} />`，兼容 A2UI v0.9/v1.0 并沿用 web_core API 命名。一旦合并即意味着**新增发布包**，很可能进入下一个功能版本。
- **[#8884 · MCP Apps 主机确认文件下载](https://redirect.github.com/CopilotKit/CopilotKit/pull/8884)**：补齐 `ui/download-file` 能力的声明与处理，三框架共用 handler——与 #8821 的 "MCP Apps host 进 core" 方向一致，共同暗示 **MCP Apps 是下阶段重点**。
- **[#8821 ·（breaking）MCP Apps host 移入 core](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821)**：框架集成从"各自实现"走向"core 统一供给"。若进入版本，需在迁移指南中重点标注被删除的独立包。
- **[#8893 · help chat 迁移到 aimock](https://redirect.github.com/CopilotKit/CopilotKit/pull/8893)**：直接承接已合并的 #8891 密钥体系，路线明确、采纳概率高。
- **[#8892 · 文档：把 Hopscotch 列入 OpenAI 兼容提供商](https://redirect.github.com/CopilotKit/CopilotKit/issues/8892)**：小改动高性价比，大概率快速采纳。
- **[#7967 · Zod 4 支持路径](https://redirect.github.com/CopilotKit/CopilotKit/issues/7967)**：安全驱动 + 用户呼声（6 评论/2 👍），建议纳入近期版本规划。
- **文档栈（#8432 → #8486）**：搜索、SEO、Ask AI 加固、每框架 Quickstart——落地后将显著改善新用户上手漏斗。

**综合判断**：下一版本最可能的组成是 **a2ui 新包 + MCP Apps 能力增强 + runtime 修复（#8889 / #8896）**，并视 #8821 审查进度决定是否作为 breaking 版本发布。

---

## 6. 用户反馈摘要

- **安全与合规痛点（最强烈）**：[#7967](https://redirect.github.com/CopilotKit/CopilotKit/issues/7967) 用户因安全公告尝试升级 Zod 4，被仍要求 Zod 3 的传递依赖卡死，"找不到受支持的升级路径"——企业合规压力直接传导到了 issue 区。
- **多模型隐性数据丢失**：[#8888](https://redirect.github.com/CopilotKit/CopilotKit/issues/8888) 用户在 Gemini + LangChain 下并行工具调用"从未到达客户端"且历史缺失——这类静默失败对生产环境信任伤害最大。
- **文档准确性摩擦**：[#8892](https://redirect.github.com/CopilotKit/CopilotKit/issues/8892) 用户在 BYO-LLM 场景下希望 Hopscotch 被列入 OpenAI 兼容清单；[#8885](https://redirect.github.com/CopilotKit/CopilotKit/issues/8885) 贡献者逐行核对 `showcase/AGENTS.md` 发现两处与真实 CI/Dockerfile 不符——说明贡献者深度依赖文档搭建环境，错误直接转化为上手成本。
- **版本迁移脆弱感**：[#8697](https://redirect.github.com/CopilotKit/CopilotKit/issues/8697) 用户在 1.91.0 精确复现 migrate 失败，反映旧版本升级路径缺乏测试覆盖。
- **正面信号**：报告者普遍附带完整复现与 pre-flight 清单；anganger 报 bug 当天提交修复；MicroMilo 提 issue、lx3133584 随即提交 [#8886](https://redirect.github.com/CopilotKit/CopilotKit/pull/8886) 修复——社区协作闭环自发形成，健康度良好。

---

## 7. 待处理积压（提醒维护者关注）

**Issues：**
- [#7967](https://redirect.github.com/CopilotKit/CopilotKit/issues/7967)：开放 **59 天**（2026-10-24 起），6 评论 / 2 👍，涉及安全公告，无官方时间表——建议提升优先级并先给出临时缓解指引。
- [#8697](https://redirect.github.com/CopilotKit/CopilotKit/issues/8697)：开放 **15 天**，附完整复现步骤，尚无修复 PR 或明确认领迹象。

**PRs（多数属于有意堆叠的文档栈，但审查负担在累积）：**
- [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)：2026-11-10 提交，**42 天**未合并（含安全示例修复）。
- [#8382](https://redirect.github.com/CopilotKit/CopilotKit/pull/8382)：2026-11-12 提交，**40 天**。
- [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) / [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456)：2026-11-17 提交，**35 天**（栈底，被上层 PR 依赖）。
- [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) / [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)：2026-11-19 提交，**33 天**（#8483 属预览性质，长期挂起为设计使然）。
- [#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821)：breaking 架构重构，影响 React/Vue/Angular 三端与发布配置，建议尽早锁定审查窗口。

**结构性观察**：今日 Issue 关闭 0、PR 净关闭仅 2，积压重心在 **PR 审查侧**而非 issue triage 侧；文档栈 30-40 天的周期若持续，将拖慢其后约 7 个 PR 的整体交付节奏。

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*