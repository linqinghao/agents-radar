# 生成式 UI 生态日报 2026-11-29

> Issues: 8 | PRs: 42 | 覆盖项目: 4 个 | 生成时间: 2026-11-29 06:21 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告 · 2026-11-29

---

## 一、生态全景

当前生成式 UI 生态整体处于**“高产出、缓收口”的开发蓄力期**：四个头部项目同日零版本发布，合计约 50 条动态、38 条 PR 待合并，合并吞吐接近零，新能力大概率在下一版本集中释放。主题高度趋同——**MCP/Agent 集成、Python 生态覆盖、安全加固**是三个反复出现的方向，说明生态正从“渲染 JSON 为 UI”向“UI 成为 Agent 可操作的工件”演进。分层格局已经成形：a2ui 定义协议、OpenUI 构建服务端栈、json-render 做轻量渲染层、CopilotKit 面向全栈应用，四者互补大于竞争。此外，真实生产采用证据开始出现（Krater 基于 react-lang 支撑 500+ 模型、CopilotKit 有 Node 22 付费客户），生态正从 demo 阶段跨入生产验证阶段。

---

## 二、各项目活跃度对比

| 指标 | CopilotKit | OpenUI | a2ui | json-render |
|---|---|---|---|---|
| Issue 更新 | 1 | 1 | **6** | 0 |
| 新开 Issue | 1（文档类） | 0 | 3（均为 Bug） | 0 |
| Issue 关闭 | 0 | 1（stale 机器人） | 0 | 0 |
| PR 更新 | **24** | 11 | 6 | 1 |
| 待合并 PR | **21** | 10 | 6 | 1 |
| 合并/关闭 PR | 3 | 1*（合并状态待确认） | 0 | 0 |
| Release | 0 | 0 | 0 | 0 |
| 新增 Bug | 0 | 0 | 3 | 0 |

**结构性观察：**
- **CopilotKit** 总量最高但严重偏科：PR 侧 24 条 vs Issue 侧 1 条，且由核心贡献者主导（tylerslaton 一人推进 9+ 个文档栈 PR）；
- **a2ui** 是唯一 Issue/PR 双侧均衡的项目，且外部贡献者活跃（baleian 当日完成 2 组“报 Bug + 修 Bug”闭环）；
- **OpenUI** 同样 PR 重、Issue 轻，AbhinRustagi 一人占 7/11 条 PR，社区输入近乎静止；
- **json-render** 单日样本仅 1 条 PR，属统计意义上的静默日，结论需结合长周期判断。
- 全生态 38 条待合并 PR、零确认合并，评审吞吐是共同短板（当日为周日，部分可解释，但堆叠式 PR 链放大了收口难度）。

---

## 三、共同关注的功能方向

**1. MCP 与多宿主 Agent 集成（3/4 项目，当日最强公约数）**
- a2ui：#4440 报告 `application/a2ui+json` 资源在 Claude for Android 中以纯文本到达、视图空白——多宿主客户端对嵌入式 MCP 资源的处理不一致已成现实痛点；
- OpenUI：#1736 将 Dashboards 封装为可经 MCP 暴露的 Agent 工具（`create/edit/get_dashboard`），并明确拒绝了 AG-UI 适配路线（#315 关闭）；
- CopilotKit：#8435 打通 MCP `get_page` 文档通道。

**2. 为 Agent 提供可寻址/可操作的 UI 结构**
- a2ui #4445：`data-a2ui-id` 属性，动机中明确写了 "tests, devtools, **and agents**"；
- OpenUI：dashboard 即 Agent 工具；
- CopilotKit：Ask AI / agent runtime 的持续加固。

**3. Python 生态覆盖**
- OpenUI #1742：Python 版 SDK 上架 PyPI（同步/异步双客户端）；
- CopilotKit #8309：Python quickstart 修复已排队 **19 天**——评审时长本身佐证需求持续存在。

**4. 安全与执行沙箱**
- OpenUI #1757：系统性文档化 QuickJS/WASM 沙箱边界（无浏览器执行、无网络/文件访问）；
- CopilotKit：#8434（Ask AI 守卫绕过 + 成本上界）与 #8601（agentId 原型链穿透）两个安全修复均在途。

**5. 文档/示例驱动的采用门槛**
- CopilotKit：1,028 页文档、2,704 个代码块、431 个指南的全站审计；
- json-render #509：shadcn catalog 示例（Issue #257 的 first slice）；
- OpenUI #1750：全套服务器文档重写。

---

## 四、差异化定位分析

| 维度 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| **抽象层级** | 协议/规范层（v1.0 收尾） | 服务端 SDK + 沙箱运行时 | React JSON 渲染库 | 全栈 AI 应用框架 |
| **核心动作** | 规范硬化（UAX 31 命名）、Agent DOM 寻址 | TS+Py 双 SDK、Dashboards 工具化、LangGraph/MCP | shadcn 生态示例、typed props/actions | 文档大清偿、runtime 生产加固 |
| **目标用户** | 协议实现者、多宿主 AI 客户端开发者 | 在自有产品中嵌入生成式 UI 的团队 | React / shadcn 开发者 | 生产级 AI 应用团队（已有付费客户） |
| **技术路线** | 多语言解析器对齐（TS/Python/Dart 以规范为单一事实源） | QuickJS/WASM 沙箱、自建 SDK + MCP | React 组件 + 类型化扩展机制 | React 优先 + 多框架 quickstart（Vue/Angular/RN）、托管服务 |
| **成熟度** | v1.0 定稿前夜（pre-1.0 关键窗口） | v0.5 后最大一次基础换代 | 示例生态建设期 | 已有生产部署与商业客户 |

**关键差异点：**
- **规范 vs 产品**：a2ui 在修“语言间行为一致性”（如 #4444 对齐 Dart 语义），这是规范项目的典型工作；其余三家修的是工程与体验问题。
- **开放 vs 收口**：OpenUI 关闭 AG-UI 适配提案、选择自建 MCP 路线；a2ui 则在推进跨宿主兼容——两种“互操作性”哲学的分野。
- **破坏性变更风险**：a2ui #1745（children 无 key，P1，积压 158 天）若在 v1.0 定稿前未决，将成为唯一可能动摇协议层的悬置决策。

---

## 五、社区热度与成熟度

- **社区互动最健康：a2ui**。唯一 Issue/PR 双侧活跃的项目；3 条新 Bug 中 2 条在 24 小时内获得根因清晰的修复 PR；规范议题能引发 16 轮深度讨论（#2160）。短板是 P1 议题积压 5 个月、triage 响应滞后。
- **开发热度最高：CopilotKit**。PR 体量全场第一、周日仍有 runtime 安全修复提交，生产客户证据最硬；但社区输入几乎为零，且文档债规模（千页级审计）暴露长期欠账。
- **迭代最快、社区最薄：OpenUI**。单人 7 个 PR、五层堆叠链推进基础设施换代，节奏激进；但新 Issue 为零、社区提案靠 stale 机器人关闭（#315 八个半月无实质响应后关闭且无官方说明），存在贡献者流失风险。
- **观察期：json-render**。单日 1 条社区 PR，处于示例生态早期，无法判断健康度。

**成熟度光谱**：CopilotKit（生产部署 + 付费客户）＞ OpenUI（v0.5+ 换代中，有 Krater 级生产案例）＞ a2ui（规范定稿前夜，合规收尾）＞ json-render（示例建设期）。

---

## 六、值得关注的趋势信号

1. **MCP 正在成为生成式 UI 与 Agent 生态的通用连接层**。三个项目同日在 MCP 方向有实质动作；但 a2ui #4440 表明下一阶段的痛点已经转移——不是“能否接入”，而是**跨宿主客户端资源处理的一致性**。选型多宿主场景前，应实测目标宿主的行为。

2. **文档正被重新定义为 AI 可消费的一等资产**。`llms-full.txt`、MCP `get_page`、Cursor 规则文件维护（#8594）——项目竞逐的对象从“人类开发者读得懂”扩展到“Agent 用得了”。这对文档投入的 ROI 评估是实质性变化。

3. **“静默失败”成为新的高优 Bug 形态**。a2ui #4443（赋值被静默截断）、OpenUI #1719（报错但 UI 实际渲染成功）、CopilotKit #8599（失败被遥测记为成功）——三例同构。当输入由 LLM 生成时，**错误信号与真实状态的一致性**比传统 UI 更关键，直接影响上层 Agent 的决策质量。

4. **生成代码的安全边界成为标配议题**。沙箱文档化（QuickJS/WASM）、原型链防护、公共端点成本上界——生产采用者现在可以把这些当作选型 checklist。

5. **评审吞吐是全生态瓶颈**。38 条待合并 PR、堆叠链（OpenUI 五层链全部阻塞于 #1720、CopilotKit 文档栈有顺序依赖）放大返工风险。对贡献者而言，**评审积压处恰是高价值切入口**；对采用者而言，需预期“下一版本集中释放 + 回归验证”的节奏。

6. **规范决策窗口正在关闭**。a2ui 的 children key 问题（P1、158 天）这类协议级悬置议题，提示**协议类项目的选型时机敏感**：定稿前的破坏性变更成本远低于定稿后。计划深度绑定 a2ui 的团队应关注 v1.0 定稿节奏。

---

*数据来源：四个仓库 2026-11-28 ~ 2026-11-29 窗口的 GitHub Issue/PR/Release 数据。局限：单日快照、部分项目评论数缺失、OpenUI #1719 合并状态待确认；涉及长期趋势的判断建议结合多日数据交叉验证。*

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目日报 — 2026-11-29

---

## 1. 今日速览

过去 24 小时 a2ui 仓库共产生 **12 条动态**：6 条 Issue 更新（全部为新增/活跃，0 条关闭）、6 条 PR 更新（全部待合并，**0 条合并/关闭**），无新版本发布。活跃度集中在三个方向：**v1.0 规范合规收尾**（UAX 31 标识符规则）、**Express 表达式语言修复**、**web_core 可测试性增强**。社区参与健康：baleian 在 11-28 报告的 2 个 Bug 均在同日附带修复 PR，"报告即修复"的响应速度是本窗口最亮眼的信号。今日为周日，核心维护者 gspencergoog 仍贡献了 3 个 PR，但评审/合并吞吐为零，6 个 PR 形成待评审队列。

---

## 2. 项目进展（合并/关闭情况）

> 本窗口内 **无 PR 被合并、无 Issue 被关闭**。进展处于"提交与排队阶段"，实际落地需等待下一个评审周期。6 个待合并 PR 的内容价值如下：

| PR | 内容 | 作者 | 推进意义 |
|---|---|---|---|
| [#4448](https://redirect.github.com/a2ui-project/a2ui/pull/4448) | 强制函数名与参数名遵守 UAX 31 标识符规则 | gspencergoog | 落实 v1.0 规范的 `Catalog Entity Naming Rules`，覆盖四个核心 `ExpressionParser` 实现，直接解决 [#2838](https://redirect.github.com/a2ui-project/a2ui/issues/2838) |
| [#4445](https://redirect.github.com/a2ui-project/a2ui/pull/4445) | 渲染元素上设置 `data-a2ui-id` 属性 | dante01yoon | 为测试、DevTools 与 AI Agent 提供按组件 id 定位 DOM 元素的稳定标记，消除 e2e shell 中 `markComponentIds` 的临时变通方案，是可测试性/工具链基础设施 |
| [#4444](https://redirect.github.com/a2ui-project/a2ui/pull/4444) | Express 语句必须是调用（对齐 Dart 行为） | baleian | 修复 [#4443](https://redirect.github.com/a2ui-project/a2ui/issues/4443) 的语法层面根因 |
| [#4442](https://redirect.github.com/a2ui-project/a2ui/pull/4442) | 修复 REF schema helpers 的描述插值 | baleian | 修复 [#4441](https://redirect.github.com/a2ui-project/a2ui/issues/4441)，影响 `v1_0` 与 `v0_9` 两个导出通道 |
| [#4447](https://redirect.github.com/a2ui-project/a2ui/pull/4447) | Angular 测试适配 Chrome 158 的 `flow-start` 序列化 | gspencergoog | 消除 Chrome 158 对 `justify-content: flex-start` 计算值序列化变更导致的 CI 破坏，保持测试矩阵稳定 |
| [#4446](https://redirect.github.com/a2ui-project/a2ui/pull/4446) | 修复 triage 工具中未标注类型的模式变量 | gspencergoog | 适配 Dart 3.15 beta 新 lint 规则，维护内部 triage bot 在 Flutter beta 通道上的可用性 |

**量化评估**：以"Bug→修复 PR"链条计，本窗口建立了 **3 条完整闭环**（#4443→#4444、#4441→#4442、#2838→#4448），加上 1 个 DX 特性（#4445）与 2 个 CI/工具链维护修复。若全部合并，将一次性推进 v1.0 规范合规、表达式语言正确性与 DOM 可寻址性三个方向。

---

## 3. 社区热点

**🔥 热度第一：[#2160](https://redirect.github.com/a2ui-project/a2ui/issues/2160) — [FEATURE] 将 web_core 对 Zod 的依赖抽象化**
16 条评论 / 4 👍，为当前全仓库讨论最热烈的 Issue，8 月开题至今仍持续更新（最近更新 2026-11-28）。核心诉求是解除 `@a2ui/web_core` 对 `zod ^3.25` 的硬依赖。从标题中的 "A2UI Schema Abstraction & Zod Decoupling Plan" 及长达 16 轮的讨论看，这已从功能请求演变为一场**架构层设计辩论**——社区在意的是 schema 校验层的可替换性。该 Issue 带有 P2 + needs-triage + first-line-handled 标签，方案讨论活跃但尚未收敛为决策。

**🔥 热度第二：[#1745](https://redirect.github.com/a2ui-project/a2ui/issues/1745) — [spec] children 无 key，无法正确移动子元素**
P1、7 条评论，2026-06-24 提出后持续讨论近 5 个月（最近更新 2026-11-28）。这是**规范层面的设计缺陷**：集合作用域下的子元素无键，导致重排/移动时无法正确匹配。结合官方规范文档中的 collection-scopes 示例（`employees` 数组）来看，诉求方是需要在真实数据中动态增删、重排列表的开发者。

**今日动态：[#2838](https://redirect.github.com/a2ui-project/a2ui/issues/2838) — 表达式解析器接受 UAX 31 标识符**
该 Issue 于今日（11-29）被 gspencergoog 的 PR [#4448](https://redirect.github.com/a2ui-project/a2ui/pull/4448) 正式跟进，是今日唯一有"Issue→PR"闭环推进的规范议题。

---

## 4. Bug 与稳定性

本窗口报告的新 Bug 共 3 条（均创建于 11-28，均处于 needs-triage），按影响严重程度排列：

| 严重度 | Issue | 现象 | 修复状态 |
|---|---|---|---|
| **高（静默数据错误）** | [#4443](https://redirect.github.com/a2ui-project/a2ui/issues/4443) | Express 丢弃数据赋值值之后的内容：`$/total = 42_800_000` 实际只赋值为 `42`。数值分隔符后内容被静默吞掉，无任何报错 | ✅ 已有修复 PR [#4444](https://redirect.github.com/a2ui-project/a2ui/pull/4444)（拒绝非调用语句，对齐 Dart 语义） |
| **中（集成阻断）** | [#4440](https://redirect.github.com/a2ui-project/a2ui/issues/4440) | 在 Claude for Android (1.261124.19) 中运行 `a2ui-in-mcpapps` 示例，`application/a2ui+json` 嵌入式资源以纯文本到达视图层，**视图保持空白** | ⚠️ **暂无修复 PR**，需维护者关注 |
| **中低（API 输出错误）** | [#4441](https://redirect.github.com/a2ui-project/a2ui/issues/4441) | `dynamicString`、`componentId` 等 7 个 schema helpers 把 `${description}` 字面量写入 description 字段（模板转义错误），影响 `web_core` v1_0 与 v0_9 双版本 | ✅ 已有修复 PR [#4442](https://redirect.github.com/a2ui-project/a2ui/pull/4442) |

**补充**：[#2838](https://redirect.github.com/a2ui-project/a2ui/issues/2838) 属规范合规缺口而非运行时错误（TypeScript/Python/Dart 解析器未校验 `XID_Start/XID_Continue` 命名规则），已有 [#4448](https://redirect.github.com/a2ui-project/a2ui/pull/4448) 修复。

**稳定性结论**：3 个新 Bug 中 2 个已有修复 PR，且根因分析（语法层、模板转义层）清晰；唯一无修复的 #4440 涉及外部宿主客户端（Claude for Android）对 MCP 嵌入式资源的处理方式，责任边界需先判定。

---

## 5. 功能请求与路线图信号

结合 Issue 与在途 PR，可识别出三条清晰的路线图信号：

1. **v1.0 规范硬化是当前主线**。[#2838](https://redirect.github.com/a2ui-project/a2ui/issues/2838) 明确指向 `specification/v1_0/docs/a2ui_protocol.md` 的命名规则，PR [#4448](https://redirect.github.com/a2ui-project/a2ui/pull/4448) 逐语言落实——项目正处于 v1.0 的合规收尾阶段，此类修复大概率批量进入下一版本。
2. **可测试性与 Agent 工具链投入加大**。PR [#4445](https://redirect.github.com/a2ui-project/a2ui/pull/4445) 的动机描述中明确提到 "tests, devtools, and agents"，即为 AI Agent 按组件 id 寻址 DOM 提供官方机制。在 a2ui 定位于 AI 智能体生态的背景下，这是一个方向性信号。
3. **规范级破坏性变更候选**。[#1745](https://redirect.github.com/a2ui-project/a2ui/issues/1745)（P1）若定案为 children 加 key，将是对协议本身的变更——建议在 v1.0 定稿前明确去留，否则将成为长期兼容性负担。
4. **[#2160](https://redirect.github.com/a2ui-project/a2ui/issues/2160)（Zod 解耦）**：P2 + 16 轮讨论说明社区意愿强烈，但 4 个月无 PR 落地，需要维护者将其升格为正式 RFC/Roadmap 条目以推动收敛。

---

## 6. 用户反馈摘要

- **baleian**（[#4443](https://redirect.github.com/a2ui-project/a2ui/issues/4443)、[#4441](https://redirect.github.com/a2ui-project/a2ui/issues/4441)）：典型的深度使用者画像——在实际编写 Express 表达式（数值分隔符）、用 `dynamicString` 等 helpers 构建 catalog schema 时踩到静默错误。**痛点是"错得无声"**：赋值被截断、占位符未被插值，均无报错提示。其反馈质量极高（复现、根因定位、修复 PR 一步到位）。
- **umb0o**（[#4440](https://redirect.github.com/a2ui-project/a2ui/issues/4440)）：展示了 a2ui 真实的**生态采用场景**——开发者正把 A2UI 嵌入 Angular MCP Apps 库并在 Claude for Android 等 AI 宿主中运行。痛点是**不同宿主客户端对 `application/a2ui+json` 嵌入式资源的处理不一致**，导致视图渲染失败。这是"AI 原生 UI"走向多宿主环境必须解决的兼容性问题。
- **#2160 的讨论参与者**：关注 web_core 对 Zod 的依赖锁定，反映出对依赖树敏感的 Web 开发者群体对库体积与可替换性的顾虑。
- **#1745 的诉求方**：在动态集合（如员工列表增删、重排）场景下需要框架正确追踪子元素，目前规范无法保证移动语义正确。

---

## 7. 待处理积压（提醒维护者关注）

| 项目 | 开启时间 | 积压时长 | 优先级 | 状态 |
|---|---|---|---|---|
| [#1745](https://redirect.github.com/a2ui-project/a2ui/issues/1745) children 无 key | 2026-06-24 | **约 158 天（5 个月+）** | **P1** | 7 评论仍活跃，无定案、无 PR。**全仓库最高优先级积压**，属规范层缺陷，建议尽快给出设计决策 |
| [#2160](https://redirect.github.com/a2ui-project/a2ui/issues/2160) Zod 解耦 | 2026-08-03 | **约 118 天（4 个月）** | P2 | 16 评论 / 4 👍，讨论未收敛为方案，建议升格为 RFC |
| [#2838](https://redirect.github.com/a2ui-project/a2ui/issues/2838) UAX 31 标识符 | 2026-09-28 | 约 62 天 | P2 | 已有 [#4448](https://redirect.github.com/a2ui-project/a2ui/pull/4448) 待评审，**合并即可消项** |
| [#4440](https://redirect.github.com/a2ui-project/a2ui/issues/4440) Claude for Android 集成 | 2026-11-28 | 1 天 | needs-triage | **无修复 PR，需分诊并判定责任边界** |

**评审队列积压**：当前 6 个 open PR（[#4442](https://redirect.github.com/a2ui-project/a2ui/pull/4442)、[#4444](https://redirect.github.com/a2ui-project/a2ui/pull/4444)、[#4445](https://redirect.github.com/a2ui-project/a2ui/pull/4445)、[#4446](https://redirect.github.com/a2ui-project/a2ui/pull/4446)、[#4447](https://redirect.github.com/a2ui-project/a2ui/pull/4447)、[#4448](https://redirect.github.com/a2ui-project/a2ui/pull/4448)）全部等待评审，其中 3 个还带 needs-triage 标签。**triage 响应是当前流程短板**：本窗口 6 条新动态中 6 条含 needs-triage。

---

## 健康度小结

- ✅ **提交活跃度高**：24 小时内 5 位不同贡献者（gspencergoog、baleian、dante01yoon、umb0o 及 #2160/#1745 讨论者）产生 12 条动态，周末仍有维护者投入。
- ✅ **Bug 响应速度快**：3 个新 Bug 中 2 个在 24 小时内获得根因清晰的修复 PR。
- ⚠️ **合并吞吐为零**：6 个 PR 排队、0 合并，若持续将形成评审瓶颈。
- ⚠️ **Triage 滞后**：多条新 Issue/PR 带 needs-triage 标签；P1 规范议题 #1745 积压 5 个月未决。
- 📈 **方向信号积极**：v1.0 规范硬化 + Agent 可寻址性（`data-a2ui-id`）+ 多宿主 MCP 集成反馈，均与"AI 原生 UI 协议"的定位吻合。

---

*数据来源：GitHub（a2ui-project/a2ui）过去 24 小时Issue/PR/Release 数据。链接均指向 github.com/a2ui-project/a2ui。*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目动态日报 · 2026-11-29

> 仓库：[thesysdev/openui](https://github.com/thesysdev/openui) ｜ 数据窗口：2026-11-28 ~ 2026-11-29（过去 24 小时）

---

## 一、今日速览

今日 OpenUI 呈现 **「PR 高密度推进、Issue 侧近乎静默、无版本发布」** 的典型开发期形态：24 小时内 11 条 PR 更新（10 条待合并、1 条已关闭），Issues 仅 1 条动态且为 stale 机制关闭，新开 Issue 为零、新 Bug 为零。工程投入高度集中——核心贡献者 AbhinRustagi 一人推进 7 个 PR，围绕 `@openuidev/server` 构筑"重构 → 测试 → 会话 → 文档 → Agent 工具"五层堆叠栈，并独立提交 Python 版 SDK 与 Dashboards 安全文档；社区侧有两条外部贡献（Krater 加入 adopters、lang-core 修复关闭）。**活跃度评估：核心团队开发热度高，但合并吞吐偏低（10 条 PR 积压），Issue 响应基本停滞，整体处于"开发热、收口慢"阶段**。另注：11-29 为周日，当日仅 #1743 一条更新，其余活动集中于 11-28。

---

## 二、版本发布

本周期无新版本发布。参考信号：[PR #1743](https://redirect.github.com/thesysdev/openui/pull/1743) 博客提及 "live `Query` since v0.5"，表明主线处于 v0.5 之后的持续开发期，本期服务器端能力均未随版本落地。

---

## 三、项目进展

### 今日关闭（1 条）

- **[PR #1719](https://redirect.github.com/thesysdev/openui/pull/1719) · fix(lang-core): 仅丢弃 null 参数时改为警告而非报错**（作者 AyhamJo7，11-25 创建，今日关闭）
  修复 `excess-args` 校验过严的问题：调用参数超出签名（如 `Table([...], null)`）时，多余参数被丢弃后 UI 仍完整渲染，但 lang-core 一律报硬错误，导致宿主应用显示"失败"而元素实际渲染成功。修复后降级为警告，与对应 issue 的第一种预期行为一致。（注：数据未区分"合并/驳回"，落地形态建议以仓库为准。）

### 待合并主线（10 条，工程脉络清晰）

**服务器 SDK 演进栈**（单链堆叠：#1720 ← #1745 ← #1707 ← #1750 ← #1736）：

| 层级 | PR | 内容 |
|---|---|---|
| L1 重构 | [#1720](https://redirect.github.com/thesysdev/openui/pull/1720) | feature 文件夹 + 单一构建 + 客户端 Autofix，消除各功能重复的小工具函数 |
| L2 测试 | [#1745](https://redirect.github.com/thesysdev/openui/pull/1745) | 为重构后的 `@openuidev/server` 补齐测试基座 |
| L3 功能 | [#1707](https://redirect.github.com/thesysdev/openui/pull/1707) | `openui.conversations` 会话读取与归属校验 + `openui.chat` + `openui.langgraph` |
| L4 文档 | [#1750](https://redirect.github.com/thesysdev/openui/pull/1750) | 全套服务器文档 + 重写的 server reference |
| L5 工具 | [#1736](https://redirect.github.com/thesysdev/openui/pull/1736) | Dashboards 内置 Agent 工具（`create/edit/get_dashboard`），可作框架工具或经 MCP 暴露 |

**栈外进展：**
- **[PR #1742](https://redirect.github.com/thesysdev/openui/pull/1742) · feat(server-py)**：Python 版 `openui-server` 上架 PyPI，同步/异步双客户端，覆盖 artifacts、conversations、Chat Completions 与 LangGraph —— SDK 双语言化的关键一步。
- **[PR #1757](https://redirect.github.com/thesysdev/openui/pull/1757) · docs(dashboards)**：新增安全页（无生成代码在浏览器执行、每次运行全新 QuickJS/WASM VM、无网络/文件访问、仅暴露宿主工具）及构建期工具调用、并发编辑说明。
- **[PR #1743](https://redirect.github.com/thesysdev/openui/pull/1743) · docs(blog)**：《How to build a product like OpenDashboards into your app》，讲解 Dashboards API —— **今日唯一当日活跃 PR**。
- **[PR #1738](https://redirect.github.com/thesysdev/openui/pull/1738) · docs**：Dashboard 渲染器 Sources 文档（split button、inspect mode、popover、All sources 菜单），自 #1729 拆分的纯文档分支。

**推进评估**：本周期 10 条待合并 PR 若全部合入，服务器能力将从单一 TS SDK 升级为 **TS + Python 双语言、带会话管理、内置 Agent 工具与 MCP 集成、文档完备** 的完整栈，估算为 v0.5 以来体量最大的一次基础设施换代。风险在于五层堆叠的收口完全依赖底部 #1720 的评审，链式返工成本集中。

---

## 四、社区热点

本期社区互动稀薄（新开 Issue = 0，多数 PR 评论数缺失），唯一社区事件：

- **[Issue #315](https://redirect.github.com/thesysdev/openui/issues/315) · AG-UI 适配器提案 → 以 stale 关闭**（作者 blackeagle273，2026-03-12 创建，3 条评论，本期关闭）。提案者主动请缨构建 AG-UI 兼容适配层：将 OpenUI UI schema 翻译为 AG-UI 事件消息，并提供可配合 AG-UI 客户端使用的中间件包。
  - **背后诉求**：降低 OpenUI 与 AG-UI 系 Agent 框架的集成成本，社区对"协议级互通"存在真实需求。
  - **路线对位信号**：团队同期推进 LangGraph 原生集成（#1707）与 MCP 暴露（#1736），即选择了**自建 SDK + MCP 路线**而非接入 AG-UI 协议。#315 历时约 8.5 个月无实质响应后被 stale 关闭，间接确认了这一取舍，但官方未留下替代方案说明。
- **正面案例**：[PR #1755](https://redirect.github.com/thesysdev/openui/pull/1755)（外部贡献者 maltepruser）将 [Krater](https://krater.ai) 加入 Demos 与 `ADOPTERS.md` —— 其产品基于开源 `@openuidev/react-lang` 运行时，500+ 模型的回复可含内联图表、表格、KPI 行与图片卡片，是本期最有说服力的生产采用证据。

---

## 五、Bug 与稳定性

- **新增 Bug：0**。本周期无任何新开 bug、崩溃或回归报告。
- **已关闭缺陷（严重程度：低）**：[PR #1719](https://redirect.github.com/thesysdev/openui/pull/1719) 处理的 lang-core `excess-args` 问题——参数被丢弃但渲染成功时仍报硬错误，造成"宿主显示失败、UI 实际完整"的**诊断与行为不一致**。不影响渲染结果，但会误导宿主应用的错误处理逻辑。修复 PR 已于今日关闭（合并状态待确认）。
- **稳定性正面信号**：[PR #1757](https://redirect.github.com/thesysdev/openui/pull/1757) 系统性文档化 Dashboards 安全边界（QuickJS/WASM 沙箱、无网络/文件、限额、仅宿主工具），对生产采用者是重要保障。
- **整体判断**：零新缺陷 + 安全边界公开化，运行时稳定性面良好；当前风险不在代码质量，而在合并积压与堆叠链返工成本。

---

## 六、功能请求与路线图信号

**社区提出（本期仅 1 条，已被关闭）：**
- AG-UI 适配器（[#315](https://redirect.github.com/thesysdev/openui/issues/315)）→ stale 关闭 = 短期不纳入。但其"Agent 框架互通"目标与团队主推的 MCP 方向（#1736）重叠，不排除未来以 MCP/官方集成为替代出口。

**路线图强信号（来自团队 PR，可靠度高于社区提案）：**
1. **Python SDK**（[#1742](https://redirect.github.com/thesysdev/openui/pull/1742)，PyPI `openui-server`）—— 直指 Python 主导的 Agent 后端市场；
2. **会话与多框架接入**（[#1707](https://redirect.github.com/thesysdev/openui/pull/1707)）—— 补齐对话历史读取与归属校验；
3. **Dashboards 工具化 + MCP**（[#1736](https://redirect.github.com/thesysdev/openui/pull/1736)）—— "dashboard 即 Agent 工具"是清晰的下一步；
4. **生态叙事强化**（[#1743](https://redirect.github.com/thesysdev/openui/pull/1743) 博客 + [#1755](https://redirect.github.com/thesysdev/openui/pull/1755) 案例）。

**下一版本预测**：上述 1–3 均为带依赖栈的规划性工作（非随机提案），一旦 #1720 链条合并，大概率打包进下个 minor 版本，主题为「服务器 SDK 双语言 + Agent 工具化」。

---

## 七、用户反馈摘要

本期无新开 Issue 与新评论，反馈样本全部来自 PR 上下文（注意幸存者偏差）：

- **集成成本是真实痛点**（[#315](https://redirect.github.com/thesysdev/openui/issues/315)，blackeagle273）：用户愿自建适配层打通 AG-UI 生态，说明现有官方集成路径对部分框架不够顺手——与 #1742 补 Python、#1736 走 MCP 的方向互为印证。
- **生产采用体验正面**（[#1755](https://redirect.github.com/thesysdev/openui/pull/1755)，Krater）：`@openuidev/react-lang` 支撑 500+ 模型富 UI 回复（内联图表/表格/KPI 行/图片卡片），核心价值主张在实际产品中得到验证。
- **错误诊断易误判**（[#1719](https://redirect.github.com/thesysdev/openui/pull/1719) 背后 issue，AyhamJo7）：`Table([...], null)` 场景"报错但渲染成功"，宿主开发者难以判断真实状态——反映对**校验严格度与诊断一致性**的改进诉求。

---

## 八、待处理积压

按优先度排序：

1. **五层堆叠链的评审瓶颈**（[#1720](https://redirect.github.com/thesysdev/openui/pull/1720) → [#1745](https://redirect.github.com/thesysdev/openui/pull/1745) → [#1707](https://redirect.github.com/thesysdev/openui/pull/1707) → [#1750](https://redirect.github.com/thesysdev/openui/pull/1750) → [#1736](https://redirect.github.com/thesysdev/openui/pull/1736)）：10 条开放 PR 中 6 条同链，全部阻塞于底部 #1720（已 4 天）；最"年长"的开放 PR 为 #1707（11-23 创建，6 天）。**建议优先评审 #1720/#1745，尽快分批收口**，降低链式 rebase 成本。
2. **#315 关闭善后**：8.5 个月无响应后由 stale 机器人关闭，未附官方路线说明。**建议维护者补充定位说明**（如"由 #1736 MCP 路线覆盖"），避免愿意贡献代码的社区成员流失。
3. **版本发布空窗**：全部新能力堆积在待合并分支。**建议栈合并后尽快发版**（含 changeset），缩短 Python 用户（#1742）与 Agent 工具需求方（#1736）的等待路径。
4. **长期观察项**：Issue 响应机制本期完全静止（新开 0、唯一关闭为机器人行为），若持续需关注社区提问滞留情况。

---

*数据口径备注：①「过去 24 小时」按各条目 updated 时间落于 2026-11-28 ~ 2026-11-29 统计；② 多数 PR 评论数字段缺失（undefined），评论热度分析仅基于可得数据；③ PR 标记 [CLOSED] 未区分"已合并/被驳回"，#1719 的最终落地形态请以仓库实际状态为准。*

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render 项目动态日报

**日期**：2026-11-29 ｜ **仓库**：[vercel-labs/json-render](https://github.com/vercel-labs/json-render)

| 活跃度指标 | 今日数据 |
|---|---|
| Issues 更新 | 0 条（新开 0 / 活跃 0 / 关闭 0） |
| PRs 更新 | 1 条（待合并 1 / 合并或关闭 0） |
| 版本发布 | 0 个 |
| 新增 Bug 报告 | 0 个 |

---

## 1. 今日速览

今日 json-render 整体活跃度较低：过去 24 小时无新增或关闭的 Issue、无新版本发布，唯一动态是 1 条待合并 PR。该 PR（[#509](https://redirect.github.com/vercel-labs/json-render/pull/509)）由社区贡献者 yonatangross 提交，新增 shadcn catalog 示例页面并演示自定义 Metric 组件的扩展能力，指向 Issue #257 的第一阶段实现。维护者今日未执行任何合并/关闭操作，PR 仍处于待审阅状态。无 Bug 报告与稳定性事件，项目处于平静的间歇期；单日零 Issue 流量属常见波动，健康度需结合更长周期数据判断。

## 2. 项目进展

今日无 PR 被合并或关闭（合并/关闭：0），核心代码主线无变化。唯一进行中的工作：

- **PR #509 — Example: shadcn catalog page with one custom Metric component**（[链接](https://redirect.github.com/vercel-labs/json-render/pull/509)）
  - 作者：yonatangross ｜ 状态：OPEN ｜ 创建/更新：2026-11-28 ｜ 评论：0 ｜ 👍：0
  - **内容**：新增 `examples/shadcn-catalog` 示例页面，渲染一组 shadcn 目录组件（Card、Stack、Heading、Text、Badge、Alert、Button），并实现一个带类型化 props 的自定义 `Metric` 组件，以及一个类型化 action（`trackMetric`，含类型化参数）。
  - **意义**：该 PR 属于示例生态建设而非核心库变更，主要价值在于演示 json-render 与 shadcn/ui 生态的集成路径，以及"自定义组件 + 类型化 action"的扩展机制，可降低新用户上手门槛。"Fixes #257 (first slice)" 的表述表明这是分阶段实现的第一步。
  - **推进幅度评估**：小幅——不影响核心 API 与运行时行为，属于文档/示例层面的增量贡献。

## 3. 社区热点

今日社区讨论热度极低，全仓库无新增评论与 Reactions。

- **PR #509**（[链接](https://redirect.github.com/vercel-labs/json-render/pull/509)）：今日唯一活跃条目，0 评论、0 👍，尚处审阅初期。
- **诉求分析**：该 PR 响应 [Issue #257](https://redirect.github.com/vercel-labs/json-render/issues/257)，反映社区希望获得 json-render 与主流 React 组件体系（shadcn/ui）的官方集成示例，并验证扩展机制（自定义组件、类型化 props/actions）的可行性。"first slice" 的措辞暗示该需求范围较大，后续可能还有多轮迭代。

## 4. Bug 与稳定性

- 今日新报告 Bug：**0 个**。无崩溃、回归或性能问题的反馈。
- 结论：无新增稳定性风险信号；但受限于今日零 Issue 流量，该信号的统计参考价值有限。

## 5. 功能请求与路线图信号

- 今日无新功能请求 Issue。
- 结合进行中的 PR 判断：
  - **PR #509** 若获合并，将进入官方示例集，实质性回应 [Issue #257](https://redirect.github.com/vercel-labs/json-render/issues/257) 的第一阶段诉求。鉴于其被标注为 "first slice"，后续大概率有更大范围的 shadcn 集成与示例扩展，值得纳入路线图观察项。
  - 今日无其他可映射到下一版本的功能信号。

## 6. 用户反馈摘要

- 今日无 Issue 评论，暂无可提炼的直接用户反馈。
- **间接信号**：从 PR #509 的实现内容可推断，社区（至少贡献者一侧）的关注点集中在两个方向——① json-render 与 shadcn/ui 等主流组件库的兼容与集成体验；② 扩展机制的类型安全性（typed props / typed actions）。可作为理解典型使用场景的参考。

## 7. 待处理积压

- **PR #509**（[链接](https://redirect.github.com/vercel-labs/json-render/pull/509)）：2026-11-28 提交，至今 0 评论、0 👍，尚无维护者响应迹象。建议优先安排 review，避免社区贡献者长时间等待；若方向获认可，可同步明确后续 "slices" 的拆分规划。
- **Issue #257**（[链接](https://redirect.github.com/vercel-labs/json-render/issues/257)）：已关联部分解决 PR（#509），建议在 PR 审阅结论明确后同步更新 Issue 状态，避免悬置。
- **说明**：今日数据窗口内未提供其他长期未响应的 Issue/PR 条目，无法列出完整积压清单；建议维护者结合更长周期的首响时长（time-to-first-response）指标做系统性排查。

---

*本日报基于过去 24 小时的 GitHub 数据自动汇总，数据窗口内样本量较小（1 条 PR 更新），相关结论请结合多日趋势综合判断。*

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目日报 | 2026-11-29

---

## 1. 今日速览

过去 24 小时项目共录得 **1 条 Issue 更新**（新增 1、关闭 0）与 **24 条 PR 更新**（21 条待合并、3 条到达终态），**无新版本发布**。PR 侧活跃度显著高于 Issue 侧，且高度集中：核心贡献者 tylerslaton 的 9+ 个堆叠文档重构 PR 持续推进，runtime 侧今日新增 2 个健壮性/安全修复（[#8601](https://redirect.github.com/CopilotKit/CopilotKit/pull/8601)、[#8599](https://redirect.github.com/CopilotKit/CopilotKit/pull/8599)）。新增 Issue 流入量极低且为文档类问题，说明当前用户摩擦点集中在文档而非产品功能。整体判断：**产出端活跃，评审端积压**（21 条待合并 PR），项目健康度的主要关注点在评审吞吐。

---

## 2. 版本发布

今日无新版本发布。预计文档栈与近期安全修复将在下一个版本集中落地，届时需关注合并顺序带来的回归风险。

---

## 3. 项目进展

**今日到达终态的 PR（3 条，可见 2 条）：**

- [#8574](https://redirect.github.com/CopilotKit/CopilotKit/pull/8574) `fix(runtime)` — Node 22 下 Intelligence socket 握手被拒（502/503/504/401 或服务重启）时自动重试。直接回应生产客户的可靠性问题，是今日含金量最高的终态 PR。
- [#8589](https://redirect.github.com/CopilotKit/CopilotKit/pull/8589) `feat(shell-docs)` — 文档侧栏 stack picker 提示动画改为单次淡入淡出，UI 细节打磨。
- 另有 1 条终态 PR 未进入按评论数排序的展示列表，无法确认具体内容。

**仍在推进的主线：**

- **文档大重构栈**（[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)–[#8451](https://redirect.github.com/CopilotKit/CopilotKit/pull/8451) 及配套 [#8468](https://redirect.github.com/CopilotKit/CopilotKit/pull/8468)/[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)）：今日为持续评审日，[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)（搜索排序）与 [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)（Python quickstart）均有更新。整个审计覆盖 1,028 页文档、2,704 个独立代码块、431 个指南端到端验证——是一次罕见的系统性文档质量清偿。
- **Runtime 加固**：今日新增 [#8601](https://redirect.github.com/CopilotKit/CopilotKit/pull/8601)（拒绝继承链 agent id）与 [#8599](https://redirect.github.com/CopilotKit/CopilotKit/pull/8599)（捕获 RUN_ERROR 遥测），均为渐进式修补，无架构级变更。
- **Showcase 修复**：[#8600](https://redirect.github.com/CopilotKit/CopilotKit/pull/8600) 将 #8597 的 fixture 修复延伸至 LangGraph TypeScript 演示。

---

## 4. 社区热点

> 说明：本期 PR 评论数据缺失，热度以更新时间与内容影响为代理指标。

- **[Issue #8594](https://redirect.github.com/CopilotKit/CopilotKit/issues/8594)**（今日唯一 Issue，已有 1 条评论）：`.cursor/rules/` 下全部 5 个规则文件前置元数据失效、路径与 npm 命令过时，与 `CONTRIBUTING.md` 及当前 pnpm workspace 结构矛盾。诉求本质：**AI 辅助贡献体验失真**——在 Cursor 等 AI 编码代理深度参与贡献的当下，失效的 agent 规则文件等于向贡献者（及其 AI）传递错误指令。
- **[PR #8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)**：Python Agent quickstart 完善修复，开于 11-10，今日仍有更新。19 天的评审周期反映 Python 用户路径是长期社区关注点（依赖缺失、鉴权配置示范不足）。
- **[PR #8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)**：站内搜索质量修复——"mastra" 排在 Mastra 文档之上、"human in the loop" 搜不到 HITL 页、"angular" 无结果。搜索可发现性是文档栈中用户感知最直接的痛点。

---

## 5. Bug 与稳定性

| 严重度 | 问题 | 位置 | 修复状态 |
|---|---|---|---|
| **高（安全）** | [#8601](https://redirect.github.com/CopilotKit/CopilotKit/pull/8601)：HTTP 传入 agentId 为 `toString`/`constructor`/`valueOf` 等时穿透 `Object.prototype` 继承链，`cloneAgentForRequest()` 校验被绕过，`.clone` 为 undefined | runtime | ✅ 修复 PR 今日提交，待合并 |
| **高（安全/成本）** | [#8434](https://redirect.github.com/CopilotKit/CopilotKit/pull/8434)：单路由模式下 `body` 以 JSON 字符串传入并二次解析，绕过 Ask AI 守卫的 `messages`/`context`/`tools` 检查；同时补充成本约束 | Ask AI / 公共端点 | ⚠️ 修复 PR 自 11-17 开启，**已积压 12 天未合并** |
| **中（可靠性）** | [#8574](https://redirect.github.com/CopilotKit/CopilotKit/pull/8574)：Node 22 生产环境 Intelligence socket 握手被拒后无重试 | runtime | ✅ 今日关闭（终态） |
| **中（可观测性）** | [#8599](https://redirect.github.com/CopilotKit/CopilotKit/pull/8599)：失败运行被遥测记为 `stream_ended` 而非 `agent_execution_stream_errored`，故障率统计失真 | runtime | ✅ 修复 PR 今日提交，待合并 |
| **中低（演示）** | [#8597](https://redirect.github.com/CopilotKit/CopilotKit/pull/8597) / [#8600](https://redirect.github.com/CopilotKit/CopilotKit/pull/8600)：LangGraph Python/TS interrupt 演示在恢复后 fixture 重复匹配旧工具调用，触发递归上限 | showcase | ✅ 修复 PR 已提交（11-28 / 今日） |
| **低（文档）** | [#8598](https://redirect.github.com/CopilotKit/CopilotKit/pull/8598)：React Native 页 `@gorhom/bottom-sheet` 链接 404；[#8594](https://redirect.github.com/CopilotKit/CopilotKit/issues/8594)：Cursor 规则失效 | 文档 | #8598 已有修复 PR；#8594 **暂无修复 PR** |

**核心风险提示**：#8601 与 #8434 两个安全相关修复目前均未合并，建议维护者优先处理。

---

## 6. 功能请求与路线图信号

今日**无显式功能请求**（唯一 Issue 为文档类），但从在途 PR 可读出明确的路线图信号：

- **面向 AI 代理的文档交付**（[#8435](https://redirect.github.com/CopilotKit/CopilotKit/pull/8435)）：修复 `.md` URL、`llms-full.txt`、MCP `get_page` 通道——项目正在将文档打造为 AI 代理可直接消费的一等资产，与 MCP 生态方向一致，很可能随文档栈一并落地。
- **非 React 前端一等公民化**（[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)）：为 Vue/Angular/React Native/React SPA 各自提供独立 quickstart，并退役框架落地页——多框架支持的战略投入。
- **公共端点规模化加固**（[#8434](https://redirect.github.com/CopilotKit/CopilotKit/pull/8434)）：Ask AI 守卫修补 + 成本上界，暗示该托管功能正走向生产级流量。
- **Intelligence 生产成熟度**（#8574）：为 Node 22 生产客户的 socket 重试兜底，说明 CopilotKit Intelligence 已有真实生产部署负载。
- **可观测性持续投入**（[#8599](https://redirect.github.com/CopilotKit/CopilotKit/pull/8599)）：遥测精度修复通常先于 SLA/SLO 类能力建设。

---

## 7. 用户反馈摘要

> 数据限制：今日仅 1 条 Issue 且评论内容未提供，以下痛点提炼自 PR 描述中的用户场景证据。

**痛点（按证据强度）：**
1. **生产稳定性**：有付费客户在 Node 22 上运行 runtime，Intelligence server 重启即导致请求失败（#8574）——最硬的真实用户证据。
2. **上手失败**：多个 "start from scratch" 快速开始路径在第一步即报错（[#8436](https://redirect.github.com/CopilotKit/CopilotKit/pull/8436)）；文档示例代码与读者实际安装的包版本不匹配（[#8440](https://redirect.github.com/CopilotKit/CopilotKit/pull/8440) 检查了 2,704 个代码块）——新用户流失风险点。
3. **可发现性**：站内搜索返回无关结果、关键页面（HITL）无法搜到（#8432）；React Native 用户遭遇死链（#8598）。
4. **贡献者体验**：AI 编码代理受失效 Cursor 规则误导（#8594）。

**满意信号**：项目方对问题的响应速度快——多个问题在 1-2 天内出现修复 PR（#8597→#8600、#8598）；对文档的投入规模（全站审计）在同类开源项目中少见。**不满意信号**：文档质量债存量本身即长期欠账，且修复仍在合并队列中，用户尚未真正受益。

---

## 8. 待处理积压

- **21 条待合并 PR**，构成显著评审积压。最紧迫三项：
  - [#8434](https://redirect.github.com/CopilotKit/CopilotKit/pull/8434)（**安全修复**，开启 12 天）——建议最高优先级评审合并；
  - [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)（Python quickstart 修复，开启 **19 天**，全队列最久）；
  - 文档栈 10+ 条（开启约 12 天），其中 [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) 明确标注 **"do not merge"**（仅预览），需注意 #8432 起的栈式合并顺序依赖，错序合并可能引发文档站构建问题。
- **Issue 侧无积压**：唯一 Issue #8594 为昨日新建且已有 1 条回应，响应健康。
- **综合提醒**：无近期 release + 大量待合并修复，意味着下一版本将是文档大修 + 安全修复的集中释放，建议关注合并后的回归验证与 CHANGELOG 完整性。

---

*数据来源：GitHub 公开数据（2026-11-28 至 2026-11-29 窗口）。评论数字段缺失项以 "—" 表示，热度排序采用更新时间代理。*

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*