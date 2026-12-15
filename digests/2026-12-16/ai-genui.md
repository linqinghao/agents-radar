# 生成式 UI 生态日报 2026-12-16

> Issues: 62 | PRs: 98 | 覆盖项目: 4 个 | 生成时间: 2026-12-15 18:55 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告

**数据日期：** 2026-12-16 ｜ **覆盖项目：** a2ui · OpenUI · json-render · CopilotKit ｜ **数据窗口：** 各项目过去 24 小时

---

## 1. 生态全景

生成式 UI 生态已整体从概念验证期进入**“规范化 + 生产化”双轨阶段**：背靠 Google 的 a2ui 正集中收敛 v1.0 规范一致性，商业化最成熟的 CopilotKit 在 2.0.0 发布前重构文档栈并深化企业能力，OpenUI 以 patch 级快节奏打磨智能体前端 DX，json-render 则以“一份 JSON、八端渲染”的引擎形态卡位 MCP 工具链。四个项目单日合计 160 条 Issue/PR 动态、无崩溃/回归级事故，问题全部集中在正确性、一致性与可观测性——这是生态从“能跑通”迈向“可托付生产”的典型信号。同时项目间竞合关系开始显性化：CopilotKit 主动部署 A2UI Playground 承接 a2ui 发布带来的外部流量，**协议层与应用层的分工结构正在成形**。

---

## 2. 各项目活跃度对比

| 项目 | Issue 新开/活跃 | Issue 关闭 | PR 待合并 | PR 合并/关闭 | 版本发布 | 单日动态总量 |
|---|---|---|---|---|---|---|
| **a2ui** | 39 | 3 | 46 | 4 | 0 | **92** |
| **CopilotKit** | 3 | 0 | 16 | **5** | 0（2.0.0 WIP） | 24 |
| **OpenUI** | 12 | 0 | 7 | 3 | **3**（全 patch） | 22 |
| **json-render** | 5 | 0 | 17 | **0** | 0 | 22 |
| **合计** | 59 | 3 | 86 | 12 | 3 | 160 |

**关键解读：**

- **a2ui 动态量约为其余三者总和的 1.35 倍**，但峰值源于 gspencergoog 规范审计批次的集中释放（约 16 条 spec Issue + 总修复 PR #4798），属“攻坚型峰值”而非常态基线。
- **OpenUI 是唯一有发布行为的项目**（3 个 patch、0 破坏性变更）；CopilotKit 合并数最高（5 条），但 2.0.0 发布 PR 已 WIP 约 6 周，被文档栈重构阻塞。
- **json-render 呈“高输入、零输出”**：17 条 PR 全部待合并，含 CVE 修复在内的成果全部滞留在评审队列。
- 全生态合计 **86 条 PR 待审 vs 12 条合并**，评审吞吐偏紧是四项目共性约束。

---

## 3. 共同关注的功能方向

**① AI 智能体工具调用与 MCP 兼容性**（四项目全部涉及）
- OpenUI #1866：MCP image/audio/resource 类工具结果被静默提取为 null，8 天无修复；
- json-render #576–#578：JSON 字符串化 spec 被拒、union 校验错误坍缩为 "Invalid input"、递归 `$ref` 环致 Gemini/OpenAI 工具调用超限；
- CopilotKit #8794/#8811：AG-UI/LangGraph 链路的并发竞态与流提前关闭；
- a2ui #4772/#4774/#4782：wire 协议中 FunctionCall schema 与错误契约的统一。

**② 流式渲染与状态一致性**（a2ui、CopilotKit）
- a2ui：流式愈合组件与 `RendererState` 脱节（#4812，当日修复）、拒绝回退（#4813）、重连/迟到加入的状态重建 API（#4620，7 评论 P1）；
- CopilotKit：LangGraph 流在服务端仍运行时提前关闭，`RUN_FINISHED` 早于最终状态（#8811）。

**③ AI 编码智能体成为第一类用户**（OpenUI、CopilotKit、a2ui）
- OpenUI cli@0.6.5 检测 Claude Code/Codex/Cursor 自动放行 API Key（此前智能体侧失败尝试达三位数）；“智能体审阅页”项目 austere-axi 申请收录 ADOPTERS；
- CopilotKit 维护 chatgpt-app-builder skill 文档与 `.claude` 架构文档；
- a2ui 推进宏系统 DX 与示例体系（#4823/#4824）。

**④ 错误可观测性与反静默失败**（OpenUI、json-render、a2ui）
- OpenUI 单日三例静默丢数据（#1978 撇号吞掉整条回复、#1962 引用标记连带删字、#1866），并发版以错误透传替代裸 500；
- json-render #577 将校验错误展开为可操作信息、#605 建立错位属性警告机制；
- a2ui #4772 统一 wire error 契约（错误码、surfaceId 互斥、空哨兵）。

**⑤ 安全与供应链加固**（CopilotKit、json-render、a2ui）
- CopilotKit 主动合规：RFC 9116 security.txt、eval-webhook Cloudflare 来源锁定与请求体上限；
- json-render：satori CVE-2026-94545 升级、tui peer 范围钉死密钥泄露版本（#562）；
- a2ui：ReDoS 正则守卫 PR #4360 滞留 24 天。

**⑥ 文档与版本迁移债务**（四项目全部出现）
- a2ui v0.8→v1.0 后 README 失效、旧 MIME 残留，诉求 CI 防回归（#4805–#4811）；
- CopilotKit 2.0 前堆叠式文档重构，v1→v2 出现能力视觉回归（#8820）；
- json-render 构建断层 Issue #258 悬置 8.5 个月。

---

## 4. 差异化定位分析

| 维度 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| **生态定位** | 开放 UI 协议/规范 + 多语言参考实现 | 开箱即用的智能体前端产品栈 | JSON→UI 多端渲染引擎 | 商业化全栈 AI 副驾框架 |
| **技术路线** | wire JSON Schema + catalog 治理 + conformance 测试；TS/Python/Dart/Swift 四端 SDK | react-ui / react-headless / cli / lang-core / channels 包体系，DX 优先 | 单 schema → 8 渲染器（React/Ink/Solid/Vue/Svelte/RN/PDF/Email）+ MCP 工具链 | React/Vue/Python SDK + Intelligence 运行时+ 多租户 Channels |
| **目标用户** | 渲染器实现者、多语言生态团队 | 应用开发者、聊天产品团队 | 需一份 JSON 多端输出的 AI 应用团队 | 企业级产品团队（生产部署） |
| **今日主线** | v1.0 一致性总修复（#4798/#4801） | 发布 3 patch + 当日 bug→fix 闭环 | 13 个修复 PR 堆积待审 | 2.0 前文档重构 + 安全合规合入 |
| **扩张信号** | Delphi VCL 桌面渲染器、Foundation catalog v1 化 | Feishu channel 请求、ADOPTERS 收录 | Gemini/OpenAI 工具调用兼容 | A2UI Playground 生态卡位、Intelligence 集成 |

**核心判断：** 四者生态位**互补大于竞争**——a2ui 提供协议互操作标准，OpenUI 与 CopilotKit 是应用层框架，json-render 是渲染基础设施。CopilotKit 部署 A2UI Playground、a2ui 生态支持 A2A 传输，显示协议层与应用层已开始互相借力，未来跨层组合（如 CopilotKit + a2ui 协议）值得持续观察。

---

## 5. 社区热度与成熟度

**热度排序（动态量 × 讨论深度）：** a2ui（92 条 + 7 评论级设计拉锯 #4620）> CopilotKit ≈ OpenUI > json-render。但 json-render 的 94% 动态来自单一贡献者，**热度不等于健康度**。

**成熟度梯队：**

| 梯队 | 项目 | 依据 |
|---|---|---|
| 商业成熟期 | CopilotKit | RFC 9116/security.txt、来源锁定等主动合规；发布列车治理；但外部贡献闭环周期约 53 天，流程偏重 |
| 规范收敛期 | a2ui | 标签体系规范（P1/P2/组件/语言）、多例 24h bug→fix；但评审带宽集中于规范主线，正确性/安全类 PR 积压 3 周+ |
| 快速迭代期 | OpenUI | 3 版本/日、当日 bug→fix 回路；但 issue 净流入 +12/0 关闭，lang-core 3 个高危解析器 bug（含静默丢数据与内存指数膨胀）无认领 |
| 实验高风险期 | json-render | 0 合并吞吐、CVE 与密钥泄露修复滞留、8.5 个月构建 Issue、bus factor ≈ 1 |

**协作模式差异：** OpenUI 呈最健康的双向回路（用户 shtefcs 单日 7 份高质量报告 → 社区成员当日提交 fix PR）；CopilotKit 出现“当天双修竞争”（#8817/#8818，待裁定）；a2ui 是规范作者主导攻坚 + 长尾贡献；json-render 是单人修复波 + 维护者评审缺位。

---

## 6. 值得关注的趋势信号

1. **互操作性正在成为资产。** a2ui 用 conformance/catalog 把“多实现可移植性”变成可验证承诺，CopilotKit 顺势卡位承接其流量。**参考价值：** 选型时优先评估 schema/协议稳定性与迁移成本，警惕深度绑定某一框架的私有 UI DSL。
2. **编码智能体已是第一类 API 消费者。** OpenUI 专门为无 TTY 环境放行、智能体失败尝试曾达三位数，“审阅页式输出”成为典型落地场景。**参考价值：** CLI、鉴权与错误信息需为智能体优化（可解析、无交互依赖）；文档即智能体的接口。
3. **流式 + 状态重建是生产化的分水岭。** 重连、迟到加入、愈合、拒绝回退、并发序列化问题只在真实部署中暴露（a2ui #4620/#4812、CopilotKit #8794/#8811）。**参考价值：** 将“弱网/多端下渲染器状态能否重建”列为任何方案的硬性验收项。
4. **静默失败是 AI UI 可信度的头号敌人。** 四项目不约而同补建错误透传与可操作校验信息。**参考价值：** 把“模型输出非法时的行为”当一等公民设计——失败必须可见、可诊断。
5. **部署面从 Web 聊天向企业 IM 与原生桌面扩张。** OpenUI 五大 IM 渠道 + Feishu 请求、CopilotKit 多租户 Channels、a2ui 的 Delphi/C++Builder VCL 渲染器。**参考价值：** 企业 IM 与桌面场景是下一波落地主战场，渠道适配能力应纳入选型。
6. **健康度要看合并吞吐、贡献分布与安全响应时效，而非动态量。** json-render 修复了 CVE 但未合并即未发布；四项目合计 86 待审 vs 12 合并；安全执行从主动合规（CopilotKit）到滞留 3 周（a2ui）分层明显。**参考价值：** 引入依赖前检查其合并率、贡献者集中度与 CVE 响应时效——这比 star 数更能预测项目可持续性。

---

*方法说明：本报告基于四项目 2026-12-16 单日 GitHub 动态快照，横向结论受单日窗口局限；a2ui 的动态峰值含规范审计批次集中释放因素，跨项目对比时应予折算考虑。*

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报 · 2026-12-16

> 仓库：[a2ui-project/a2ui](https://github.com/a2ui-project/a2ui) ｜ 数据窗口：过去 24 小时
> 核心数据：Issues 更新 42 条（新开/活跃 39、关闭 3）｜ PR 更新 50 条（待合并 46、合并/关闭 4）｜ 新版本发布：0

---

## 一、今日速览

过去 24 小时共记录 92 条动态（Issues 42 + PR 50），无新版本发布，属高强度迭代日。今日主线异常清晰——**v1.0 规范一致性攻坚**：gspencergoog 于 12-14 批量提交约 16 条 spec/blueprint/conformance 差异 Issue（#4772–#4795 区间），并同步开出对齐总修复 PR [#4798](https://redirect.github.com/a2ui-project/a2ui/pull/4798)，今日持续消化中，其中 [#4775](https://redirect.github.com/a2ui-project/a2ui/issues/4775)、[#4783](https://redirect.github.com/a2ui-project/a2ui/issues/4783) 已关闭。两条支线并进：**Express 流式渲染状态一致性实现当日闭环**（Issue #4812 → 修复 PR #4825）；**Python 宏系统推进破坏性无状态重构**（PR #4824）。社区侧还出现一轮集中的文档清欠批次（#4805–#4811）与生态扩展信号（Delphi/C++Builder VCL 渲染器）。整体健康度良好：标签体系规范（P1/P2、组件、语言齐备）、Bug→修复 PR 响应链路快（多例 24 小时内出修复），无崩溃/回归类报告，项目正处于 v1.0 落地后的收敛期。

## 二、版本发布

今日无新版本发布。

## 三、项目进展

### 今日合并/关闭的 PR（共 4 条，数据中可见 2 条）

| PR | 内容 | 意义 |
|---|---|---|
| [#4797](https://redirect.github.com/a2ui-project/a2ui/pull/4797) | Foundation catalog 从 v0.1 基线升级为 v1 schema（1.0.0-alpha.8），catalog ID 迁移至 `https://a2ui.org/specification/v1_0/catalogs/foundation/v1/catalog.json` | 消除 Google 内部副本与开源版本的目录偏差，基础目录正式进入 v1 治理轨道 |
| [#3283](https://redirect.github.com/a2ui-project/a2ui/pull/3283) | docs(blueprints)：为 agent 模块蓝图补充 `RendererState`、`validate_payload` 与"响应成本（Cost of a response）"规则 | 悬置约 2 个月的文档 PR 完成闭环，恰与近期 RendererState 相关工作（#4620、#4812）形成概念呼应 |

另有 2 条合并/关闭 PR 未进入展示列表。Issue 侧关闭 3 条（可见 #4775、#4783），关闭时点与 #4798 提交同步，大概率属其修复清单。

### 在途主线 PR（推进中的关键工作）

- **[#4798](https://redirect.github.com/a2ui-project/a2ui/pull/4798)**（gspencergoog）：对齐 v1.0 wire JSON Schema、协议文档、basic catalog 元数据、模块蓝图与生成 SDK 工件，明确 Resolves #4772 等一批差异 Issue——本轮规范攻坚的**总修复 PR**，今日仍在更新。
- **[#4801](https://redirect.github.com/a2ui-project/a2ui/pull/4801)**（gspencergoog，⚠️ breaking-change）：将 `addCatalog` 注册传播至既有兼容 surface（覆盖 TS/Python/Dart/Swift 四端），并在 `ExpressionParser` 中解析 `null` 字面量——直接回应 #4785、#4788。
- **[#4825](https://redirect.github.com/a2ui-project/a2ui/pull/4825)**（Varun-S10）：修复 Express 流中被 `id="..."` 覆写的愈合组件导致 `RendererState` 与实际消息不同步的问题——当日开出的 #4812 修复。
- **[#4824](https://redirect.github.com/a2ui-project/a2ui/pull/4824)**（jacobsimionato，⚠️ breaking-change）：`MacroExpander` 无状态化，移除跨调用的 per-surface 可变状态——Python 宏系统架构升级。
- **[#4693](https://redirect.github.com/a2ui-project/a2ui/pull/4693)**（polina-c）：simple_chat 示例刷新，属 [#4183](https://redirect.github.com/a2ui-project/a2ui/issues/4183)（1.0 示例重做）计划。

### 进展小结

今日实质推进集中在**v1.0 跨端一致性**：若 #4798 合并，将一次性收口约十条级规范差异 Issue；配合 #4801 的四端行为统一与 Foundation catalog v1 化落地，v1.0 生态的"多实现可移植性"短板正在快速补齐。单日关闭 4 PR + 3 Issue，在无发版的情况下属于扎实的收敛节奏。

## 四、社区热点

1. **[#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620)（7 条评论，全站最热）**：提议新增"返回重建 `RendererState` 所需消息"的调用，服务渲染器**断线重连或迟到加入**场景（P1 feature，12-05 起，今日仍活跃）。诉求本质：弱网/多端真实部署下，agent 侧需具备状态重建能力，这是协议健壮性的硬缺口，7 条评论显示 API 形态尚在拉锯。
2. **gspencergoog 规范审计批次**（[#4773](https://redirect.github.com/a2ui-project/a2ui/issues/4773)、[#4781](https://redirect.github.com/a2ui-project/a2ui/issues/4781)、[#4788](https://redirect.github.com/a2ui-project/a2ui/issues/4788) 等，各 2 条评论）：源于"将渲染器移植到 1.0"过程中系统性发现的三方（Schema/文档/一致性测试）矛盾。诉求：单一事实来源、可预期的 conformance 行为——直接关系第三方实现者的采纳意愿。
3. **[#4812](https://redirect.github.com/a2ui-project/a2ui/issues/4812)（2 条评论）**：Express 流式愈合组件在 `RendererState` 恢复但渲染器画面未恢复。反映流式用户已进入边界条件深水区，当日即获修复 PR #4825。
4. **[#4009](https://redirect.github.com/a2ui-project/a2ui/issues/4009)（今日复活更新）**：Angular 适配器 `<a2ui-surface>` selector 跨协议版本统一的长期请求（11-05 提交，needs-triage）。

## 五、Bug 与稳定性

今日无崩溃、回归或可用性事故报告；Bug 全部为**正确性与规范一致性**问题，且修复链路响应快。按严重程度排列：

**A. v1.0 规范一致性批次（gspencergoog，12-14 提交，今日处理中）**

| Issue | 级别 | 问题 | 修复进展 |
|---|---|---|---|
| [#4772](https://redirect.github.com/a2ui-project/a2ui/issues/4772) | P1 | wire error 契约不统一（错误码、surfaceId/functionCallId 互斥、空 surfaceId 哨兵） | ✅ #4798 明确 Resolves |
| [#4773](https://redirect.github.com/a2ui-project/a2ui/issues/4773) | P1 | 出站 action schema 与 `A2uiRendererAction` 接口三处分歧 | 疑由 #4798 覆盖 |
| [#4774](https://redirect.github.com/a2ui-project/a2ui/issues/4774) | P1 | FunctionCall/Component schema 未解耦（多 catalog、深度限制未文档化） | 待确认 |
| [#4776](https://redirect.github.com/a2ui-project/a2ui/issues/4776) | P1 | surface 生命周期语义（deleteSurface 未知 surface、surfaceId 复用） | 疑由 #4798 覆盖 |
| [#4778](https://redirect.github.com/a2ui-project/a2ui/issues/4778) | P1 | `requiresUserActivation: true` × `allowedCallers` 组合校验矛盾 | 相关 PR [#4770](https://redirect.github.com/a2ui-project/a2ui/pull/4770)（Python 侧拦截） |
| [#4779](https://redirect.github.com/a2ui-project/a2ui/issues/4779) | P1 | CheckRule.message 与 ValidationResult.message 优先级矛盾 | 待确认 |
| [#4780](https://redirect.github.com/a2ui-project/a2ui/issues/4780) | P1 | 越界 `@index` 的错误类别与 throw/dispatch 语义三处不一致 | 待确认 |
| [#4781](https://redirect.github.com/a2ui-project/a2ui/issues/4781) | P1 | DynamicNumber/DynamicString 强制转换规则（null→0）矛盾 | 待确认 |
| [#4782](https://redirect.github.com/a2ui-project/a2ui/issues/4782) | P1 | agentOnly 函数校验期 vs 求值期拒绝时机 | 待确认 |
| [#4775](https://redirect.github.com/a2ui-project/a2ui/issues/4775) | P1 | catalog 定义 schema 与编写规则对齐 | ✅ 已关闭 |
| [#4785](https://redirect.github.com/a2ui-project/a2ui/issues/4785) | P2 | addCatalog 是否作用于既有 surface | ✅ #4801 传播至活跃 surface |
| [#4788](https://redirect.github.com/a2ui-project/a2ui/issues/4788) | P2 | formatString null 参数解析与错误时机 | 🟡 #4801 部分覆盖（null 字面量解析） |
| [#4791](https://redirect.github.com/a2ui-project/a2ui/issues/4791) / [#4795](https://redirect.github.com/a2ui-project/a2ui/issues/4795) / [#4789](https://redirect.github.com/a2ui-project/a2ui/issues/4789) | P2 | capabilities 严格性 / 根级组合器 / DataModel 与 RFC 6901 偏差 | 待确认 |
| [#4783](https://redirect.github.com/a2ui-project/a2ui/issues/4783) | P2 | UAX 31 错误类别与 @​-mixin 豁免 | ✅ 已关闭 |

**B. SDK / 运行时 Bug**

| Issue | 级别 | 问题 | 修复进展 |
|---|---|---|---|
| [#4766](https://redirect.github.com/a2ui-project/a2ui/issues/4766) | P1 | Python 宏：同一 surface 跨消息 auto-ID 冲突（#4564 后续） | 疑由 #4824 无状态化重构根治 |
| [#4812](https://redirect.github.com/a2ui-project/a2ui/issues/4812) | P2 | Express 流：被 `id` 覆写的愈合组件状态与画面脱节 | ✅ 当日修复 PR [#4825](https://redirect.github.com/a2ui-project/a2ui/pull/4825) |

## 六、功能请求与路线图信号

**大概率进入下一版本（已有在途 PR 或同作者既定路线）：**
- [#4813](https://redirect.github.com/a2ui-project/a2ui/issues/4813)（P2）：Express 语句被拒绝时回退已发送的愈合 `text`——与 #4825 同属 Express 愈合语义收尾，修复管线已建立。
- [#4823](https://redirect.github.com/a2ui-project/a2ui/issues/4823)：宏化 prompt 示例的编写/打包/校验——需求方 jacobsimionato 正是 #4824/#4533/#4534/#4528 系列 PR 作者，属其既定 roadmap。
- [#4811](https://redirect.github.com/a2ui-project/a2ui/issues/4811)（P2）：CI 检查文档/README 中已移除 API 与废弃 MIME 类型——文档清欠批次组成部分，scope 小、易落地。

**观察名单（有热度但需设计决策）：**
- [#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620)（P1，7 评论）：RendererState 重建 API——需求刚性，但涉及协议面新增调用，需先定 API 形态。
- [#4806](https://redirect.github.com/a2ui-project/a2ui/issues/4806)（P2）：a2ui.org 文档页输出 JSON-LD `datePublished/dateModified`——承接 #4796 的站点 SEO 工作链。
- [#4817](https://redirect.github.com/a2ui-project/a2ui/issues/4817)（P2）：移除 Angular 遗留导出——依赖 #4148/#4814 先行。
- [#4009](https://redirect.github.com/a2ui-project/a2ui/issues/4009)（P1，滞留 41 天）：Angular selector 统一——长期未分诊。

**路线图信号总结**：① v1.0 三层一致性收敛（Schema/蓝图/conformance）；② Express 流式协议稳健化（愈合、拒绝回退、重连重建）；③ Python 宏生态工程化（无状态化 + TransformerPipeline + 示例体系）；④ 渲染器生态扩张（Foundation catalog v1 已落地、Delphi VCL [#4624](https://redirect.github.com/a2ui-project/a2ui/pull/4624) 待评审）；⑤ 文档与站点质量清欠。

## 七、用户反馈摘要

- **实现方移植成本高**（gspencergoog，#4798 背景）：移植渲染器到 1.0 时发现 Schema、协议文档、蓝图、conformance 四处互相矛盾，第三方实现者被迫自行裁决——这是阻碍生态采纳的头号痛点。
- **流式功能已被严肃使用**（mogera551，#4812/#4813）：渐进渲染 + 愈合机制在生产边界条件（`id` 覆写、语句被拒）下暴露状态脱节，用户要求愈合语义有完备的回退与恢复保证。
- **重连/迟到加入是真实硬需求**（#4620，7 评论）：弱网与多端场景要求 agent 能重建渲染器状态，社区讨论热度说明这是普遍部署形态。
- **版本演进过快导致文档腐化**（yjbanov，#4805–#4811）：v0.8→v1.0 快速迭代后，README 链接失效、spec 日期/消息数过期、旧 MIME 残留，新人上手成本上升，用户希望引入 CI 防回归。
- **宏系统 DX 待改善**（jacobsimionato，#4823/#4766）：宏能力可用但示例定义繁琐，且有状态实现在多消息场景不可靠——Python agent 开发者要求更直觉的编写体验。
- **生态多样性诉求**（dion-yvr，#4624）：Delphi 13 / C++Builder 原生 Windows VCL 渲染器 + 双 A2A 传输，指向企业桌面场景。
- **Angular 适配器 API 一致性**（josemontespg，#4009/#4817）：selector 命名统一、清理死代码，跨版本迁移体验是长期诉求。

## 八、待处理积压

**滞留待评审 PR（按滞留时长，截至 2026-12-16）：**

| PR | 提交日 | 滞留 | 主题 | 风险提示 |
|---|---|---|---|---|
| [#4360](https://redirect.github.com/a2ui-project/a2ui/pull/4360) | 11-22 | 24 天 | Dart 正则守卫拒绝歧义可空组重复 | ⚠️ 涉及 ReDoS（#4236），安全相关 |
| [#4397](https://redirect.github.com/a2ui-project/a2ui/pull/4397) | 11-24 | 22 天 | web_core number/currency 格式化缓存无淘汰 | ⚠️ 内存泄漏隐患 |
| [#4410](https://redirect.github.com/a2ui-project/a2ui/pull/4410) | 11-25 | 21 天 | v1.0 函数返回值按 catalog returnType 校验 | 正确性缺口 |
| [#4449](https://redirect.github.com/a2ui-project/a2ui/pull/4449) | 11-29 | 17 天 | Angular 渲染元素输出 `data-a2ui-id` | 依赖 #4445 已就绪 |
| [#4667](https://redirect.github.com/a2ui-project/a2ui/pull/4667) / [#4668](https://redirect.github.com/a2ui-project/a2ui/pull/4668) | 12-08 | 8 天 | basic catalog Unicode 码点计数 / email RFC 5321 对齐 | 四端一致性 |

**滞留 Issue：** [#4009](https://redirect.github.com/a2ui-project/a2ui/issues/4009)（11-05，41 天，needs-triage，今日有活跃但未分诊）；[#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620)（12-05，7 评论，等待 API 设计定案）；[#4624](https://redirect.github.com/a2ui-project/a2ui/pull/4624)（12-05，生态目录收录类，低风险）。

**维护者提醒**：当前评审带宽明显集中于 #4798/#4801 规范攻坚主线，而正确性/资源安全类 PR（#4360、#4397、#4410）已积压 3 周以上。建议在规范对齐批次合入后，安排一轮针对 core/web_core/dart 正确性 PR 的集中评审，避免安全类修复持续滞后于主线。

---
*数据来源：GitHub 过去 24 小时 Issue/PR 更新流水；PR 评论数字段缺失，热度排序以 Issue 评论数与动态时间为准。*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目动态日报

**项目**: [thesysdev/openui](https://github.com/thesysdev/openui) | **报告日期**: 2026-12-16 | **数据窗口**: 过去 24 小时（2026-12-15）

---

## 1. 今日速览

- 过去 24 小时项目保持**高活跃度**：12 条 Issue 更新（全部为新增/活跃，0 关闭）、10 条 PR 更新（7 条待合并、3 条完成合入/关闭），并发布 **3 个 patch 版本**。
- 发布节奏集中在**开发者体验（DX）与错误信息透明化**：CLI 支持编码智能体直接生成 API Key，前端 token 铸造失败与 Gateway 拒绝不再返回裸 500。
- 社区贡献回路健康：当日新报的 3 个 bug（GFM 渲染、DatePicker 无障碍、ScatterChart 边界）**当天即有社区成员提交对应 fix PR**，issue→PR 响应速度是本项目的显著优势。
- 需要关注的风险信号：**Issue 净流入为 +12**（今日 0 关闭），lang-core 连续出现两个高严重度解析器 bug（#1978、#1980），暂无 fix PR。

---

## 2. 版本发布

今日发布 3 个版本，**全部为 patch 级，无破坏性变更，可安全升级**。

| 版本 | 关联 PR | 核心变更 |
|---|---|---|
| [@​openuidev/cli@0.6.5](https://github.com/thesysdev/openui/releases) | [#1966](https://redirect.github.com/thesysdev/openui/pull/1966) | `generate-api-key` 支持在无 TTY 环境运行，检测到编码智能体（Claude Code、Codex、Cursor）时自动放行；API Key 名称可作参数或 `--name` 传入 |
| [@​openuidev/react-headless@0.20.6](https://github.com/thesysdev/openui/releases) | [#1965](https://redirect.github.com/thesysdev/openui/pull/1965) | 前端 token 铸造失败时透传 mint 路由自身的错误信息；模板（openui-cloud、LangGraph、Vercel AI SDK）聊天路由返回 Gateway 的具体错误说明，替代裸 500 |
| [@​openuidev/react-ui@0.20.6](https://github.com/thesysdev/openui/releases) | — | 依赖升级至 react-headless@0.20.6 |

**迁移提示**：无需操作。若此前在无 credits 的组织中选择付费模型遇到 500 错误，升级后可看到具体原因；编码智能体用户升级 CLI 后可首次完成 `create` 流程（PR #1966 记录了此前三位数的智能体侧失败尝试）。

---

## 3. 项目进展

**已合入/关闭（3 条）**：
- [#1966](https://redirect.github.com/thesysdev/openui/pull/1966)（Aditya-thesys）：打通编码智能体的 API Key 铸造链路，移除 `INTERACTIVE_REQUIRED` 限制。直接解决智能体用户首次 `create` 即失败的漏斗问题，已随 cli@0.6.5 发布。
- [#1965](https://redirect.github.com/thesysdev/openui/pull/1965)（Aditya-thesys）：三大官方模板错误透传，新用户首次运行体验显著改善，已随 react-headless@0.20.6 发布。
- [#1969](https://redirect.github.com/thesysdev/openui/pull/1969)（changesets bot）：版本发布 PR，完成上述 3 个版本的自动发布。

**待合并、正在推进（7 条）**，覆盖面较广：
- [#1979](https://redirect.github.com/thesysdev/openui/pull/1979)：MarkDownRenderer 默认启用 GFM 插件（对应 bug #1968）；
- [#1973](https://redirect.github.com/thesysdev/openui/pull/1973)：FloatingDatePicker 触发器改为可访问 `<button>`（对应 #1972）；
- [#1971](https://redirect.github.com/thesysdev/openui/pull/1971)：ScatterChart 增加 domain padding（对应 #1970）；
- [#1953](https://redirect.github.com/thesysdev/openui/pull/1953)：Intelligent UI QA 批量修复（Flashcard 翻转、`$variable` 字段绑定读写等，逐 commit 对应单 issue）；
- [#1974](https://redirect.github.com/thesysdev/openui/pull/1974)：spec 的 `promptOptions` 改以 `systemPromptOptions` 发送，修复 OpenUI Cloud 400 拒绝；
- [#1961](https://redirect.github.com/thesysdev/openui/pull/1961)、[#1932](https://redirect.github.com/thesysdev/openui/pull/1932)：集成文档与模板依赖更新。

**整体评估**：今日合入量不大（2 个功能性 fix + 1 个发布 PR），但待合并管线充实，且 3 个当日 bug 已有对应 PR。若 #1979/#1973/#1971 合入，预计形成 react-ui 的下一个 patch（0.20.7）。项目处于**稳定修整期**，前进节奏为增量式。

---

## 4. 社区热点

**讨论最活跃（按评论数）**：

1. **[#1968](https://redirect.github.com/thesysdev/openui/issues/1968)**（4 评论）— MarkDownRenderer 不渲染 GFM 表格/删除线/裸链接。用户 shtefcs 给出与 `TextContent` 行为不一致的对照复现，诉求是**渲染一致性与 Markdown 保真度**。当日即由 Soumo444 提交 fix PR [#1979](https://redirect.github.com/thesysdev/openui/pull/1979)，是"报告→修复"协作的典型样本。
2. **[#1866](https://redirect.github.com/thesysdev/openui/issues/1866)**（4 评论，已持续 8 天）— `extractToolResult` 对 image/audio/resource 类 MCP 工具结果返回 null，文本块拼接无分隔符。诉求来自**重度 MCP 集成用户**：非文本工具产物被静默丢弃。讨论充分但**至今无 fix PR**，是当前最值得维护者介入的讨论串。
3. **[#1924](https://redirect.github.com/thesysdev/openui/issues/1924)**（1 评论）— 申请将 austere-axi 收录至 ADOPTERS.md 与集成页。该项目为编码智能体提供"审阅页面"式输出，反映**智能体输出 UI** 正成为 OpenUI 的典型落地场景，且 PR [#1961](https://redirect.github.com/thesysdev/openui/pull/1961) 已覆盖此请求（连同 PaperButterfly，关闭 #1879）。

**观察**：用户 shtefcs 单日提交 7 份高质量 bug 报告（#1962–#1968、#1970、#1972），集中在渲染保真、无障碍与细节打磨，社区 QA 贡献集中度较高，属于健康但需及时消化的信号。

---

## 5. Bug 与稳定性

今日新增/活跃 bug 共 11 条（含 2 条跨日活跃）。按严重程度排列：

| 严重度 | Issue | 问题概述 | Fix PR |
|---|---|---|---|
| 🔴 高 | [#1978](https://redirect.github.com/thesysdev/openui/issues/1978) | lang-core：模型输出备注中单个撇号/开括号导致**整条回复被吞**，无任何报错（静默数据丢失） | ❌ 无 |
| 🔴 高 | [#1980](https://redirect.github.com/thesysdev/openui/issues/1980) | lang-core 1.3.0：未解析/循环引用导致共享语句每次引用重复展开，**解析时间与堆内存指数级膨胀** | ❌ 无 |
| 🔴 高 | [#1962](https://redirect.github.com/thesysdev/openui/issues/1962) | 行内引用：无来源对应的 `[n]` 标记连同文字被**静默删除** | ❌ 无 |
| 🟠 中 | [#1866](https://redirect.github.com/thesysdev/openui/issues/1866) | MCP 非文本工具结果（image/audio/resource）被提取为 null | ❌ 无（8 天） |
| 🟠 中 | [#1967](https://redirect.github.com/thesysdev/openui/issues/1967) | lang-core 1.x：union 类型数组（如 `(number\|null)[]`）**不再检查元素类型**，属 1.x 回归 | ❌ 无 |
| 🟠 中 | [#1968](https://redirect.github.com/thesysdev/openui/issues/1968) | MarkDownRenderer 不渲染 GFM（表格/删除线/裸链接） | ✅ [#1979](https://redirect.github.com/thesysdev/openui/pull/1979) |
| 🟠 中 | [#1972](https://redirect.github.com/thesysdev/openui/issues/1972) | 表单内 DatePicker 键盘不可达、不可开（触发器为仅有 onClick 的 div） | ✅ [#1973](https://redirect.github.com/thesysdev/openui/pull/1973) |
| 🟡 中低 | [#1970](https://redirect.github.com/thesysdev/openui/issues/1970) | ScatterChart 极值点贴边绘制，无 domain padding | ✅ [#1971](https://redirect.github.com/thesysdev/openui/pull/1971) |
| 🟢 低 | [#1964](https://redirect.github.com/thesysdev/openui/issues/1964) | MarkDownRenderer 将 hast `node` 泄漏为 DOM 属性 `node="[object Object]"` | ❌ 无 |
| 🟢 低 | [#1963](https://redirect.github.com/thesysdev/openui/issues/1963) | 行内引用无编号、Sources 条未编号、`[n]` 在表格单元格中不解析 | ❌ 无 |

**稳定性判断**：lang-core 今日集中暴露 **3 个解析器问题**（#1967、#1978、#1980），其中两个涉及静默失败或资源失控，均无 fix PR，是当前稳定性最薄弱的模块；UI 层 bug 质量高、修复响应快，风险可控。

---

## 6. 功能请求与路线图信号

| 请求 | 内容 | 纳入判断 |
|---|---|---|
| [#1951](https://redirect.github.com/thesysdev/openui/issues/1951) | 新增 **Feishu/Lark 卡片 channel**，基于 Card JSON 2.0 原生渲染 | `@openuidev/channels` 已覆盖 Slack/Teams/Discord/Telegram/WhatsApp，channel 扩展是明确的产品线；但**尚无 PR、无维护者回应**，短期纳入概率中低 |
| [#1924](https://redirect.github.com/thesysdev/openui/issues/1924) | austere-axi 收录 ADOPTERS/集成页 | **已有 PR [#1961](https://redirect.github.com/thesysdev/openui/pull/1961)**（同时收录 PaperButterfly，关闭 #1879），大概率随下个 docs 变更合入 |

**从已合入工作推断的方向**：
- **智能体优先 DX**：cli@0.6.5 专门为 Claude Code/Codex/Cursor 打通 onboarding，叠加 #1924 的智能体审阅页场景，"AI 智能体输出前端" 是清晰的战略主线；
- **错误透明化**：#1965/#1974 均为"让失败原因可见"，可预期延续；
- **稳定化冲刺**：#1953 的 QA 批量修复 + 当日三个 UI fix PR，指向 react-ui 下一个 patch 将以**渲染保真 + 无障碍**为主题（#1979、#1973、#1971 合入后即为 0.20.7 候选内容）。

---

## 7. 用户反馈摘要

**核心痛点**（源自 Issue 描述与评论）：
- **静默失败是最大不满**：#1978（撇号吞掉整条回复）、#1962（引用标记连带删字）、#1866（非文本工具结果无声丢弃）——用户反复强调"没有任何报错"，排障成本高；
- **渲染保真度差距**：GFM 表格/删除线不渲染（#1968）、`[object Object]` 属性泄漏（#1964），说明在"聊天产品内嵌 OpenUI"场景（openuiChatLibrary）下，Markdown 一致性直接影响可用性；
- **企业渠道缺口**：#1951 反映 Feishu 用户被迫降级为纯 markdown 或自建适配层；
- **键盘/读屏用户被排除**：#1972 显示表单类组件的无Keyboard 访问尚未系统覆盖。

**正面信号**：
- 发布节奏快、patch 粒度小，升级无负担；
- 社区 fix 响应极快（#1968 当天出 PR）；
- 生态在生长：austere-axi、PaperButterfly 等第三方项目主动申请收录，表明 OpenUI 作为智能体 UI 底座的采用在扩大。

---

## 8. 待处理积压

**Issue 侧（需维护者关注）**：

| Issue | 状态 | 提醒 |
|---|---|---|
| [#1866](https://redirect.github.com/thesysdev/openui/issues/1866) | 开放 8 天、4 评论、无 fix PR | MCP 集成用户的头号诉求，**积压优先级第一** |
| [#1951](https://redirect.github.com/thesysdev/openui/issues/1951) | 开放 2 天、无维护者回应 | 需要明确"是否接受 Feishu channel"的路线图答复 |
| [#1967](https://redirect.github.com/thesysdev/openui/issues/1967) | 1.x 类型检查回归、无 PR | 类型安全承诺受损，建议纳入 lang-core 修复批次 |

**PR 侧（排队等待 review）**：
- [#1932](https://redirect.github.com/thesysdev/openui/pull/1932)：模板/示例依赖批量更新，已排队 **5 天**（bot 创建，合入风险低，建议尽快处理以免与其他 PR 冲突）；
- [#1953](https://redirect.github.com/thesysdev/openui/pull/1953)：Intelligent UI 多项 QA 修复，排队 2 天，体量大、涉及 lang-core 字段绑定语义，值得优先评审；
- [#1961](https://redirect.github.com/thesysdev/openui/pull/1961)：集成文档增补，内容简单，可快速合入闭环 #1879/#1924。

**总结**：今日 OpenUI 呈现"社区供给旺盛、核心维护吞吐偏紧"的形态——12 条新 issue 对 0 条关闭，7 个 PR 待审，而 lang-core 的三个高危解析器 bug（#1967/#1978/#1980）尚无人认领。建议维护者优先评审已就绪的 fix PR 集群（#1979/#1973/#1971/#1961），并为 lang-core 安排一轮专项修复。

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render 项目动态日报

**报告日期：** 2026-12-16（数据窗口：过去 24 小时，主要覆盖 2026-12-15 活动）
**项目地址：** [vercel-labs/json-render](https://github.com/vercel-labs/json-render)

---

## 1. 今日速览

过去 24 小时 json-render 呈现**"高产出、零吞吐"**的鲜明特征：5 条 Issue 全部保持 Open（无关闭），17 条 PR 更新全部处于待合并状态（无合并），且无新版本发布。贡献者 [lahfir](https://redirect.github.com/vercel-labs/json-render/pull/594) 单日在 12-15 提交了 **13 个新 PR**（占本轮 17 个 PR 中的 16 个），形成一波覆盖安全漏洞、构建阻断、核心校验、MCP 兼容性的系统性修复浪潮。值得注意的是，当前活跃的 5 个 Issue 中有 **4 个已经出现对应的修复 PR**，问题闭环率在数据层面表现良好，但全部堆积在评审队列中——**评审/合并吞吐量为零**是当前最突出的健康度风险，叠加单一贡献者主导（94%）的提交结构，项目存在明显的评审瓶颈与协作集中度隐患。

---

## 2. 版本发布

本报告周期内无新版本发布（当前最新版仍为 0.24.0 系）。当前 17 个待合并修复若集中合入，具备形成一次较大版本（如 0.25.0）的体量，其中包含安全升级与 peer 依赖范围变更，建议关注潜在破坏性变更（详见第 5、6 节）。

---

## 3. 项目进展

今日**无任何 PR 被合并**，因此代码主干未实际前移；但待评审修复的规模与系统性值得重点记录：

- **安全修复**：[#598](https://redirect.github.com/vercel-labs/json-render/pull/598) 将 `satori` 从受 CVE-2026-94545（GHSA-wx4j-mvgx-mqwp）影响的 0.19.3/0.25.0 升级至 0.65.0，同时修复 border-box 布局。
- **MCP 工具链系列（PR 栈 #575–#578 中的 3 个）**：[#576](https://redirect.github.com/vercel-labs/json-render/pull/576)（接受 JSON 字符串化的 spec 参数）、[#577](https://redirect.github.com/vercel-labs/json-render/pull/577)（展开 union 校验错误为可操作信息）、[#578](https://redirect.github.com/vercel-labs/json-render/pull/578)（消除 flat-tree 工具 schema 的递归 `$ref` 环，修复 Gemini/OpenAI 工具调用超限问题）。
- **核心校验系列**：[#592](https://redirect.github.com/vercel-labs/json-render/pull/592)（repeat 结构前置校验）、[#593](https://redirect.github.com/vercel-labs/json-render/pull/593)（对齐 DynamicValueSchema 与 resolveActionParam）、[#594](https://redirect.github.com/vercel-labs/json-render/pull/594)（可见性排序支持数字字符串）、[#603](https://redirect.github.com/vercel-labs/json-render/pull/603)（新增 between/lengthBetween 校验器）、[#605](https://redirect.github.com/vercel-labs/json-render/pull/605)（错位属性校验/修复统一查表）。
- **JSON Pointer 规范化**：[#589](https://redirect.github.com/vercel-labs/json-render/pull/589)（RFC 6901/6902 编解码抽取与转义）+ [#590](https://redirect.github.com/vercel-labs/json-render/pull/590)（8 个渲染器的校验上下文统一改用 `getByPath`，横跨 React/Ink/Solid/Vue/Svelte/RN/PDF/Email）。
- **指令修复**：[#595](https://redirect.github.com/vercel-labs/json-render/pull/595)（date-only ISO 日期偏移与非法日期崩溃）、[#596](https://redirect.github.com/vercel-labs/json-render/pull/596)（`$truncate` 后缀计入长度预算）。
- **构建与生态兼容**：[#600](https://redirect.github.com/vercel-labs/json-render/pull/600)（动态计算 workspace dev 并发，修复 #258）、[#601](https://redirect.github.com/vercel-labs/json-render/pull/601)（scriptc 0.5.2 降级阻断）、[#599](https://redirect.github.com/vercel-labs/json-render/pull/599)（tui peer 范围收紧至 >=0.5.0 <0.6.0）。

**进展评估**：若这批 PR 全部合入，预计可关闭至少 5 个追踪中的 Issue 并消解一个 CVE。但目前推进度为 0，实际前移幅度取决于维护者的评审节奏。

---

## 4. 社区热点

1. **[#258 "How is anyone able to run this project?"](https://redirect.github.com/vercel-labs/json-render/issues/258)**（4 条评论，今日最热）
   自 2026-04-02 开放至今的构建问题，标题措辞（"这不是一个刁钻的问题"）直接表达了用户的挫败感。诉求非常明确：**基础构建体验存在断层**，clone 后无法顺利 build/run。今日因 PR #600 声明 "Fixes #258" 而再度活跃——但注意 #600 仅解决 Turborepo 并发上限问题（硬编码 `--concurrency 50`），是否覆盖该 Issue 中全部报错场景仍有待验证。

2. **[#588 catalog.prompt() 默认提示词诱导模型编造数据](https://redirect.github.com/vercel-labs/json-render/issues/588)**（2 条评论，昨日新开、今日持续讨论）
   用户 markedwards 指出默认 prompt 会让模型**虚构数据、使用 catalog 之外的组件名**。这触及本项目的核心价值主张——JSON→UI 的 AI 渲染可靠性，对生产环境 AI 应用影响直接。该 Issue 是当前唯一**尚无对应修复 PR** 的活跃 Issue。

3. **[#562 tui peer 依赖将用户锁定在泄露密钥的版本](https://redirect.github.com/vercel-labs/json-render/issues/562)**（2 条评论）
   用户指出 `@json-render/tui` 声明的 `tui ^0.2.1` 会将 npm 用户钉死在一个会在 `snapshot.screen` 中泄露 `agent: "secret"` 文本的版本（tui 0.3.0 起已脱敏）。诉求本质是**依赖治理滞后于上游安全修复**。

---

## 5. Bug 与稳定性

按严重程度排列（标注修复 PR 状态）：

| 严重度 | 问题 | 详情 | 修复 PR |
|---|---|---|---|
| 🔴 高 | satori CVE-2026-94545 | 依赖受 GHSA-wx4j-mvgx-mqwp 影响的 satori 0.19.3/0.25.0，波及 root、`@json-render/image`、examples | [#598](https://redirect.github.com/vercel-labs/json-render/pull/598)（待合并） |
| 🔴 高 | tui 密钥泄露风险 | peer 范围 `^0.2.1` 允许在 `snapshot.screen` 中暴露 secret 文本的版本（Issue [#562](https://redirect.github.com/vercel-labs/json-render/issues/562)） | [#599](https://redirect.github.com/vercel-labs/json-render/pull/599)（待合并） |
| 🟠 中 | 项目无法构建运行 | Turborepo 持续 dev 任务数超过硬编码并发 50（Issue [#258](https://redirect.github.com/vercel-labs/json-render/issues/258)，悬置 8 个多月） | [#600](https://redirect.github.com/vercel-labs/json-render/pull/600)（待合并） |
| 🟠 中 | scriptc 0.5.2 不兼容 | `Promise.race` 迭代器类型、动态索引、`Object.defineProperty` 三处阻断降级（Issue [#573](https://redirect.github.com/vercel-labs/json-render/issues/573)） | [#601](https://redirect.github.com/vercel-labs/json-render/pull/601)（待合并） |
| 🟠 中 | MCP 工具调用断裂 | 递归 `$ref` 环导致 Gemini/OpenAI 工具 schema 超限/报错；union 校验错误坍缩为 "Invalid input"；JSON 字符串化 spec 被拒 | [#578](https://redirect.github.com/vercel-labs/json-render/pull/578) / [#577](https://redirect.github.com/vercel-labs/json-render/pull/577) / [#576](https://redirect.github.com/vercel-labs/json-render/pull/576)（均待合并） |
| 🟡 低 | Schema 假阳性 | DynamicValueSchema 拒绝运行时可正常解析的形状（Issue [#296](https://redirect.github.com/vercel-labs/json-render/issues/296)） | [#593](https://redirect.github.com/vercel-labs/json-render/pull/593)（待合并） |
| 🟡 低 | 校验/指令正确性 | repeat 畸形值抛异常而非报校验问题（#592）；数字字符串排序失效（#594）；`$truncate` 超长（#596）；date-only 日期偏移一天及 RangeError（#595） | 均待合并 |
| 🟡 低 | 默认提示词诱导幻觉 | 模型编造数据与 catalog 外组件名（Issue [#588](https://redirect.github.com/vercel-labs/json-render/issues/588)） | ⚠️ **暂无修复 PR** |

---

## 6. 功能请求与路线图信号

- **提示词工程（#588）**：用户隐含需求是"可约束的渲染"——让模型只使用 catalog 内组件、只渲染真实数据。这是最可能进入下一版本的高价值改进，目前是修复空白点。
- **校验能力扩展（PR [#603](https://redirect.github.com/vercel-labs/json-render/pull/603)）**：新增 `between`/`lengthBetween` 校验器和缺参警告，属于净新增功能，合并后应出现在下个 minor 版本。
- **校验可观测性（PR [#605](https://redirect.github.com/vercel-labs/json-render/pull/605)）**：错位属性（含 `children`/`action`/`state`）的警告机制，强化 DX（开发者体验）方向的路线图信号。
- **AI Agent 集成纵深（PR 栈 #575–#578）**：对 Gemini、OpenAI 工具调用的兼容性投入表明项目正积极卡位 **MCP 生态与多模型 agent 工具调用**场景，这是最明确的战略方向信号。
- **版本节奏预判**：0 个 release + 17 个待合并修复（含安全升级与 peer 范围变更 `tui >=0.5.0 <0.6.0`），若合入，下个版本（推测 0.25.0）将包含**破坏性依赖要求变更**，tui 老版本用户需注意迁移。

---

## 7. 用户反馈摘要

**痛点（负面信号）：**
- **上手成本过高**：#258 的标题本身即是用户心声——连 clone 后 build 都频繁失败，说明文档与实际构建链路脱节，对新人极不友好。
- **依赖版本脆弱**：tui peer 范围钉死旧版（#562）、scriptc 最新版不兼容（#573），用户被夹在本库与上游依赖的版本矩阵之间。
- **工具链假阳性**：#296 中外部 schema 校验因 DynamicValueSchema 过窄而误报，影响依赖该校验的下游工具可靠性。
- **AI 输出不可控**：#588 反映默认提示词鼓励模型"自由发挥"，对生产级 AI 应用是可信度硬伤。

**正面信号：**
- 用户反馈质量高：多个 Issue 附带完整版本号、复现代码与 commit 定位（如 #562 精确到 `package.json#L95`），社区工程素养好。
- 用户愿意深度参与：#573 作者不仅报告了三处阻断点，还**自带两个可用的小修复**；#327 等外部 PR 也提供了回归测试覆盖。
- Issue→PR 响应闭环快：12-10 提出的 #562、12-12 提出的 #573，均在数日内出现对应修复 PR。

---

## 8. 待处理积压

需维护者重点关注的事项（按紧迫度）：

1. **[Issue #258](https://redirect.github.com/vercel-labs/json-render/issues/258)**：开放 **8.5 个月**（2026-04-02 起）、4 条评论，是项目最负面的公开信号。PR #600 已声明修复，建议优先评审并回帖确认是否覆盖全部场景。
2. **[Issue #296](https://redirect.github.com/vercel-labs/json-render/issues/296)**：开放约 **7 个月**、长期零评论。PR #593 已提交修复，应尽快评审关闭，避免继续侵蚀外部工具开发者信任。
3. **[PR #327](https://redirect.github.com/vercel-labs/json-render/pull/327)**（simonyang08）：开放约 **4 个月**（2026-08-21 起），内容为畸形数组路径索引拒绝。与今日的 #589/#590（JSON Pointer 语义统一）**高度重叠**，存在合并冲突与重复劳动风险，需要维护者明确表态采纳哪条线。
4. **[Issue #573](https://redirect.github.com/vercel-labs/json-render/issues/573)**：0 条评论、维护者未回应，尽管 PR #601 已给出修复，Issue 本身仍需官方确认。
5. **系统性风险——评审积压**：17 个待合并 PR、0 合并吞吐，且 94% 来自单一贡献者。建议维护团队尽快批量评审，否则将同时面临贡献者倦怠与修复（含 CVE 修复）滞留发布的双重风险。

---

**健康度小结**：活跃度 ★★★★☆ ｜ 问题闭环响应 ★★★★☆ ｜ 合并吞吐 ★☆☆☆☆ ｜ 依赖安全 ★★☆☆☆（待 #598/#599 落地）｜ 社区质量 ★★★★☆

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目动态日报

**日期：** 2026-12-16 ｜ **数据周期：** 过去 24 小时 ｜ **仓库：** [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 1. 今日速览

过去 24 小时 CopilotKit 呈现 **"PR 重、Issue 轻"** 的高活跃构建期特征：PR 侧共 21 条更新（16 条待合并、5 条完成合并/关闭），Issue 侧仅 3 条新增且全部处于开放状态，无新版本发布。最亮眼的信号是 Bug [#8816](https://redirect.github.com/CopilotKit/CopilotKit/issues/8816) 当天报告、当天即收获两个独立社区修复 PR（[#8817](https://redirect.github.com/CopilotKit/CopilotKit/pull/8817)、[#8818](https://redirect.github.com/CopilotKit/CopilotKit/pull/8818)），问题响应链路健康。核心团队（tylerslaton、AlemTuzlak）持续推进大规模文档栈重构与 Intelligence 运行时 Compose 集成。发布侧，WIP 状态的 [2.0.0 发布 PR #8185](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185) 持续更新，重大版本临近但尚未落地。

---

## 2. 版本发布

今日无新版本发布。2.0.0 版本仍在 [#8185](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185)（明确标注 "Work in progress, do not merge"）中准备，详见下方路线图分析。

---

## 3. 项目进展

今日 5 条 PR 完成合并/关闭，集中于 **安全加固、SEO 与社区贡献收尾**：

- **[#7971](https://redirect.github.com/CopilotKit/CopilotKit/pull/7971)**（feat(examples): langgraph-fastapi-auth starter）— 社区贡献者 devbymak 的集成示例，提供 Next.js + CopilotKit v2 + FastAPI/AG-UI 架构下的用户鉴权方案。该 PR 自 10-24 开启，历经约 53 天后今日关闭，展示了外部贡献从提交到终态的完整周期。
- **[#8813](https://redirect.github.com/CopilotKit/CopilotKit/pull/8813)**（feat(docs): security.txt）— 按 RFC 9116 在 docs.copilotkit.ai 提供 `/.well-known/security.txt`，联系方式为 security@copilotkit.ai。补齐了安全漏洞披露的标准化入口。
- **[#8814](https://redirect.github.com/CopilotKit/CopilotKit/pull/8814)**（feat(showcase): eval-webhook Cloudflare origin lock）— 为 eval-webhook 增加 Cloudflare 来源锁定（含 log/403 两级模式）与请求体大小上限，对齐 highwater#31 的做法，属防御性安全加固。
- **[#8808](https://redirect.github.com/CopilotKit/CopilotKit/pull/8808)**（a2ui-playground: Bing 站点验证）— 为 A2UI Playground 添加 Bing 站点验证 meta 标签，属 SEO 基础设施。

**进展评估：** 今日合入的多为安全/运维/文档类改进，项目主干功能推进主要仍发生在开放 PR 中（Compose 集成、Channels SDK、文档栈重构，见第 6 节）。整体节奏稳中有进，但大型功能 PR 的评审吞吐略显不足。

---

## 4. 社区热点

**今日讨论热度最高：[#8816](https://redirect.github.com/CopilotKit/CopilotKit/issues/8816) — `jsonSchemaToActionParameters` 将 integer 属性转为 string 参数**（3 条评论，0 👍）

- **问题核心：** `@copilotkit/shared` 中的 JSON Schema → Action 参数转换未处理 `type: "integer"`：单值 integer 落入 default 分支变成 `string`，integer 数组则生成非法的 `integer[]` 参数类型，直接破坏类型化工具调用的正确性。
- **社区响应：** 当天出现两个平行修复 PR — [#8817](https://redirect.github.com/CopilotKit/CopilotKit/pull/8817)（gentil93）与 [#8818](https://redirect.github.com/CopilotKit/CopilotKit/pull/8818)（egg119）。后者特别指出同文件中的 `convertJsonSchemaToZodSchema` 已正确映射 integer，本修复实质是补齐行为一致性。
- **诉求分析：** 这类"当天双修"说明该 Bug 定位清晰、修复面小（单文件单分支），是典型的 good-first-issue 形态；同时提示维护者需尽快裁定取舍其一，避免重复劳动。

**次热点：**

- **[#8820](https://redirect.github.com/CopilotKit/CopilotKit/issues/8820)**（1 条评论）— Meekohi 请求 React v2 的 👍/👎 选中态与 Automatic Learning 解耦。作者做了完整的 pre-flight 检索并引用了 v1 时代的 #2544/#2545，是一位从 v1 迁移到 v2 的老用户，其诉求本质是 **v2 迁移中丢失了 v1 已有的可视化反馈能力**。
- **[#8815](https://redirect.github.com/CopilotKit/CopilotKit/issues/8815)**（1 条评论）— 请求在 `chatgpt-app-builder` skill 文档中固定替代方案的安装命令、裁剪已弃用的工作流指引，属文档卫生诉求。

---

## 5. Bug 与稳定性

按严重程度排列（标注修复状态）：

| 严重度 | 问题 | 状态 |
|---|---|---|
| 🔴 高 | **Agent 运行序列化竞态**：`@copilotkit/core` 在 `@ag-ui/client` 的 `await onInitialize(...)` 窗口内未序列化运行，可能触发同一 agent 并发运行 → [#8794](https://redirect.github.com/CopilotKit/CopilotKit/pull/8794)（修复 PR，12-13 起，仍开放） | 修复中 |
| 🟠 中高 | **JSON Schema integer 类型映射错误**：工具参数类型静默退化为 string → [#8816](https://redirect.github.com/CopilotKit/CopilotKit/issues/8816) | ✅ 已有 2 个 fix PR（[#8817](https://redirect.github.com/CopilotKit/CopilotKit/pull/8817)、[#8818](https://redirect.github.com/CopilotKit/CopilotKit/pull/8818)） |
| 🟠 中高 | **LangGraph 流提前关闭**：服务端仍在运行时流断开，`RUN_FINISHED` 早于最终状态上报，用户拿到不完整的 agent 状态 → [#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811)（升级 `@ag-ui/langgraph` 至 0.0.49） | 修复中 |
| 🟡 中 | **Python SDK 载体解析过宽**：`_properties_from_carrier` 将任何含顶层 `actions`/`context` 键的非命名空间 dict 误判为 CopilotKit 载荷，与 ag-ui-langgraph ≥ 0.0.42 转发的 `configurable` 冲突 → [#8607](https://redirect.github.com/CopilotKit/CopilotKit/pull/8607)（11-30 起，仍开放） | 修复中 |
| 🟢 低 | **架构文档过期**：`.claude/docs/architecture.md` 中 4 处陈述与 v1/v2 实际代码结构不符 → [#8812](https://redirect.github.com/CopilotKit/CopilotKit/pull/8812)（修复 PR） | 修复中 |

**稳定性判断：** 今日暴露的均为正确性/竞态类问题而非崩溃回归，且全部已有对应修复在途（其中 #8816 实现当日响应），整体修复管线通畅；但 #8794、#8607 两个修复 PR 已滞留数日，建议加快评审。

---

## 6. 功能请求与路线图信号

**新功能请求（尚无 PR）：**

- [#8820](https://redirect.github.com/CopilotKit/CopilotKit/issues/8820)：React v2 聊天工具的 👍/👎 视觉选中态与 Automatic Learning 独立。诉求明确、范围收敛，是较可能进入下一批 UI 迭代的候选。

**路线图信号（按重要性）：**

1. **[2.0.0 发布 PR #8185](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185)**（11-03 起，WIP）— 最强版本信号。结合 [#8812](https://redirect.github.com/CopilotKit/CopilotKit/pull/8812) 揭示的 `src/v1-deprecated/` 目录结构，2.0.0 很可能正式确立 v2 为默认 API 并归档 v1。
2. **[#8819](https://redirect.github.com/CopilotKit/CopilotKit/pull/8819)**（feat(runtime): compose 选项）— 由核心成员 AlemTuzlak 提交：Intelligence 运行时新增 `compose: { url }` 配置，agent 获得 `compose_ui` 工具，生成结果作为常规 generative UI 呈现，并与 Intelligence 的 Learning 机制联动。**指向 Intelligence 平台的战略级集成。**
3. **[#8810](https://redirect.github.com/CopilotKit/CopilotKit/pull/8810)**（feat(channels)）— Slack/Teams 适配器可自托管、支持多 workspace/租户与 turn 外主动发帖。Channels SDK 正从单会话工具向企业级多租户消息基础设施演进。
4. **文档栈大型重构**（[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) 按框架×前端组合补全 quickstart、[#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) Vue subagent 示例、[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) Python quickstart 完整化、[#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) 全栈预览）— tylerslaton 领衔的多 PR 堆栈式重构，瞄准 2.0 前的文档全面换代。
5. **[#8683](https://redirect.github.com/CopilotKit/CopilotKit/pull/8683)** — `respond()` 支持按次调用的 `followUp` 覆盖（源自 #3206），补齐 human-in-the-loop 场景下"人决定 agent 是否重跑"的关键灵活性。
6. **[#8388](https://redirect.github.com/CopilotKit/CopilotKit/pull/8388)** — 将 A2UI Playground 部署至 open.bot/a2ui，承接 Google A2UI 发布带来的外部流量，属生态卡位动作。

---

## 7. 用户反馈摘要

- **类型化工具调用是刚需**（[#8816](https://redirect.github.com/CopilotKit/CopilotKit/issues/8816)）：用户在实际业务中依赖 JSON Schema 定义带 integer 参数的 agent 工具，类型静默退化为 string 会直接破坏调用契约——3 条评论也印证了该问题的受关注度。
- **v1→v2 迁移体验存在断点**（[#8820](https://redirect.github.com/CopilotKit/CopilotKit/issues/8820)）：用户自建了 `onThumbsUp`/`onThumbsDown` 反馈记录，但官方 React v2 聊天 UI 不再展示选中态。痛点不是"功能缺失"而是"已有能力的视觉回归"，且被 Automatic Learning 强耦合。
- **生产级工作负载正在压测核心链路**（[#8794](https://redirect.github.com/CopilotKit/CopilotKit/pull/8794)、[#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811)）：并发竞态与 LangGraph 流截断这类问题，通常只在真实生产部署（多用户并发、长时流式会话）中暴露，侧面说明 CopilotKit + LangGraph + AG-UI 组合已进入严肃使用阶段。
- **文档中的弃用指引造成实操困惑**（[#8815](https://redirect.github.com/CopilotKit/CopilotKit/issues/8815)）：skill 文档一面标注 DEPRECATED 一面让用户自行拼装替代安装命令，用户体验断崖。
- **HITL 场景灵活性诉求**（[#8683](https://redirect.github.com/CopilotKit/CopilotKit/pull/8683)）：agent 提案 → 人类批准/否决后是否重新运行 agent，需要逐次决策而非注册期静态配置。

---

## 8. 待处理积压

**建议维护者优先关注：**

| 项目 | 开启至今 | 事项 | 提醒 |
|---|---|---|---|
| [#8185](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185) | ~6 周 | 2.0.0 发布 PR | 2.0 相关文档栈（#8483/#8486/#8456）尚未合入，发布列车被文档重构阻塞，需明确合入顺序 |
| [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) | ~5 周 | Python quickstart 修复 | 文档栈最底部 PR，是其他堆栈 PR 的前置 |
| [#8388](https://redirect.github.com/CopilotKit/CopilotKit/pull/8388) | ~4.5 周 | A2UI Playground 上线 open.bot | 外部流量承接存在时间窗口，拖延即流失 |
| [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) / [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) | ~4 周 | 文档栈堆叠 PR | 堆叠式 PR 链上任何一环卡住都会级联延迟 |
| [#8607](https://redirect.github.com/CopilotKit/CopilotKit/pull/8607) | ~2.5 周 | Python SDK 载体解析修复 | 影响 ag-ui-langgraph ≥ 0.0.42 用户的兼容性 |
| [#8683](https://redirect.github.com/CopilotKit/CopilotKit/pull/8683) | ~1.5 周 | followUp 按次覆盖 | 已有清晰动机 issue（#3206），评审价值高 |

**流程观察：** #7971 从提交到关闭历时约 53 天，反映外部社区贡献的评审周期偏长；今日 #8817/#8818 两个平行修复 PR 待裁定，建议尽快择一合入并关闭另一个，避免社区重复投入。

---

*数据来源：GitHub 公开仓库动态（过去 24 小时）。本报告基于提交/Issue/PR 元数据生成，评论内容以摘要为准。*

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*