# 生成式 UI 生态日报 2026-12-18

> Issues: 38 | PRs: 158 | 覆盖项目: 4 个 | 生成时间: 2026-12-18 04:33 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 横向生态对比

# 生成式 UI 生态横向对比分析报告

**数据基线**：a2ui / OpenUI / json-render / CopilotKit 四项目过去 24 小时合计 **196 条 Issue/PR 动态**（38 条 Issue + 158 条 PR）与 5 个版本发布，全部处于高活跃状态。

---

## 一、生态全景

生成式 UI 已整体越过"概念验证"阶段，进入工程化深水区：当日四个项目的主线工作集中在**安全加固、错误语义、跨框架平权与供应链治理**，而非新能力堆叠。A2UI 规格正在成为生态聚合点——a2ui 持续交付规格实现与 Foundation Catalog，CopilotKit 则将 A2UI Express 设为 2.0 默认输出格式，"agent 产出标准化 UI 文档"的链路初步成形。与此同时，**"模型输出 = 不可信输入"正在成为新的工程共识**，DAG 拓扑炸弹、遍历资源限额、URL 消毒等防御性设计同日在多个项目并行出现。供给端爆发与评审带宽不足并存，发布纪律与社区响应速度开始成为项目间真正的分化变量。

---

## 二、各项目活跃度对比

| 项目 | Issue 动态 | PR 动态 | Release | 一句话判读 |
|---|---|---|---|---|
| **a2ui** | 20（12 新增/活跃、8 关闭，**关闭率 40%**） | 50（29 待合并、21 合并/关闭，关闭率 42%） | 0 | 规格与实现并行推进，P1 安全漏洞 24h 闭环；main 分支三处 CI 红灯待归因 |
| **OpenUI** | 1（存量活跃、0 关闭） | 50（12 待合并、38 合并/关闭，**关闭率 76%**） | **5**（全为 patch） | 发布机器最成熟；核心团队内部驱动，外部输入清淡 |
| **json-render** | 9（全为存量重活跃，0 新建 0 关闭） | 39（27 待合并、12 合并/关闭，关闭率 31%） | 0 | 单人单日 20 PR 命中 8/9 开放 Issue；评审积压与交付滞后是瓶颈 |
| **CopilotKit** | 8（新增/活跃、0 关闭） | 19（15 待合并、4 合并/关闭，关闭率 21%） | 0（starters 已升至 2.0.0-rc.80） | 2.0 冲刺期，A2UI Express 默认化落地；Bug 当日响应快但 Issue 零关闭 |

**关键观察**：OpenUI 合并率 76% 为最高但活跃度主要来自内部团队（PR 数据需打折扣看）；a2ui 是唯一实现 Issue 正向流转（关闭率 40%）的项目；json-render 与 CopilotKit 呈"供给 > 消化"形态，PR 待合并数分别是已合并的 2.25 倍与 3.75 倍。

---

## 三、共同关注的功能方向

**1. LLM 输出的防御性工程（四项目全命中）**
模型生成的"合法但非典型"输入是当日跨项目头号故障来源：
- a2ui [#4609](https://redirect.github.com/a2ui-project/a2ui/issues/4609)：约 19% eval 输出因 kebab-case id 被 UAX #31 校验拒绝；
- CopilotKit [#8854](https://redirect.github.com/CopilotKit/CopilotKit/issues/8854)（无 `items` 数组 schema 崩溃）、[#8847](https://redirect.github.com/CopilotKit/CopilotKit/issues/8847)（tool-call id 复用致静默数据损坏）；
- OpenUI [#2010](https://redirect.github.com/thesysdev/openui/pull/2010)（required prop 传 `null` 时组件被直接丢弃）。

共识方向：**降级处理而非崩溃/丢弃**，且规范严格性与模型天然习惯之间需要显式调和（a2ui 已将规则回写系统提示词与 common_types）。

**2. 错误语义与静默失败治理**
"构建成功但运行时空白 / 裸 JSON / 误报成功"是共性体验杀手：OpenUI [#2009](https://redirect.github.com/thesysdev/openui/pull/2009) 引入 refusal 与 error 的语义区分、[#514](https://redirect.github.com/thesysdev/openui/issues/514) credits 耗尽返回空响应挂 7 个月；json-render 的 #376/#444/#195/#443 均为静默失败；CopilotKit [#8850](https://redirect.github.com/CopilotKit/CopilotKit/issues/8850) 出现"失败误报成功"。"更早、更响地失败"正在收敛为行业最佳实践。

**3. 多框架 / 多 SDK 平权**
- a2ui：TS/Python/Dart/Swift 四 SDK 平价是硬性要求（DAG 修复平价 #4885、regex_subset 对齐 #4842），甚至出现"去 Lit 化"诉求（#4864/#4874）；
- CopilotKit：Angular/Svelte/Vue 与 React 对齐是 2.0 前置目标（#8862、#8793）；
- json-render：Solid SSR 完全不可用（#375）、react-native 能力缺口，非 React 路径仍为"次公民"。

**4. 系统提示词的显式化与体积控制（存在方向冲突）**
OpenUI [#2002](https://redirect.github.com/thesysdev/openui/pull/2002) 让提示词完整描述组件签名（做加法，换生成质量）；json-render [#324](https://redirect.github.com/vercel-labs/json-render/issues/324) 用户指出 catalog prompt 已达约 4,300 tokens、超出端侧/小模型预算（要求做减法）；a2ui 同步向提示词补齐 UAX #31 规则。**提示词已成为产品的 API 表面，"完整性 vs 上下文预算"是下一个待解矛盾。**

**5. 安全边界与资源限额**
a2ui 的 P1 DAG 拓扑炸弹 24h 闭环（引入 10,000 节点上限）+ URL 安全策略栈（#4104–#4117）；json-render 同日提交服务端遍历资源限额（深度/环/节点/字符数，#643）并在新包评审清单中加入 URL 消毒。LLM 生成内容正被系统性按不可信输入对待。

**6. MCP 集成规范化**（次要但一致）：json-render 为 `render-ui` 补 structuredContent 返回（#636/#637），a2ui 在 MCP CSP 层管控 URL（#4117）——生成式 UI 与 MCP 工具链的对接正从"能通"走向"规范"。

---

## 四、差异化定位分析

| 维度 | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| **核心定位** | 规格标准 + 多 SDK 参考实现 | 云端生成式 UI 平台 | spec-first 多框架渲染层 | 全栈 agent 应用框架 |
| **技术路线** | spec-first，UAX #31 严格校验，四 SDK 平价 | Gateway 统一校验系统提示词，changesets 日更 | 渲染层专精：React/Solid/Svelte/Vue + pdf/RN + Satori | runtime 编译 A2UI Express → 1.0，多框架组件层 |
| **目标用户** | SDK/渲染器实现者、企业合规集成方、agent 作者 | 云服务与自托管集成开发者 | 需深度定制渲染的生产前端/全栈用户 | 直接面向终端应用（含 Angular 企业）的开发者 |
| **当前阶段** | v1.1 规格演进 + Foundation Catalog 冲刺 | patch 高频迭代，minor 字段切换酝酿中 | 0.24.x 服务端主线，供给爆发待交付 | 2.0 正式版冲刺（rc.80） |

**补充判读**：
- **a2ui 是唯一把"规范严谨性"本身当产品的项目**，其规格决策（UAX #31、surfaceId 唯一性）会外溢影响下游（如 CopilotKit 的 Express 编译）。
- **OpenUI 与 json-render 代表两条集成路线**：平台托管（用 Gateway 校验换省心）vs 自持渲染（换可控），前者对供应链可控性诉求不敏感，后者用户明确表达"不想被传递依赖绑架"的镜像诉求（a2ui #2160）。
- **CopilotKit 站位最接近终端应用开发者**，A2UI Express 默认化实质是替用户做了规格选型，风险与收益都在于此。

---

## 五、社区热度与成熟度

- **外部社区输入**：a2ui 最强（20 条 Issue 动态，#2160 以 18 评论居全站之首，Coolblue 等企业用户现身）；CopilotKit 次之（报告质量高，有 manfredsteyer 级意见领袖，用户自发提交 fix PR #8853）；json-render 反馈精准（生产用户带完整复现与版本矩阵，迁移意愿明确）；**OpenUI 外部输入最清淡**——唯一活跃 Issue 挂 7 个月无人认领，项目完全由核心团队驱动。
- **工程成熟度（发布侧）**：OpenUI 的 changesets 自动化最成熟（5 版本/日、版本 PR 当日闭环）；CopilotKit 走 rc 通道；a2ui 与 json-render 均 0 发版——前者已有大量合入待随版本交付，后者 27 个 PR 尚在评审、修复未到 npm。
- **响应健康度**：a2ui 是当日标杆（Issue 关闭率 40%、P1 安全漏洞 24h 报告→修复→四 SDK 跟踪闭环）；CopilotKit 4/6 当日 Bug 有 fix PR 但 Issue 零关闭；OpenUI/json-render Issue 关闭率均为 0。
- **结构性风险**：json-render 单人单日 20 PR（评审积压 + bus factor）；CopilotKit 关键长龄 PR（#8185/#8432 等 30–44 天）集中于单一维护者；a2ui 的风险是 main 三处 CI 红灯（Flutter 与 Skill 校验尚无修复 PR）。

---

## 六、值得关注的趋势信号

**1. 生产化拐点已现。** 企业合规压力（a2ui #4192 zod 供应链锁定）、企业部署模式（CopilotKit #8825 Angular 懒加载注册、#8682 Go runtime 跨域 credentials）、RSC 生产迁移（json-render #580 用户弃用自研 walker）——真实生产摩擦密集浮出。**选型时应优先审查项目的"生产缺口清单"，而非 demo 效果。**

**2. "模型输出 = 不可信输入"正在成为独立工程学科。** 四项目同日的 null 丢弃、DAG 炸弹、无 items schema、id 复用问题指向同一结论：对 LLM 生成内容需按不可信用户输入处理（资源上限、降级路径、显式校验报错）。自建生成式 UI 管线的团队应直接采纳这一假设，可参考 a2ui 的 10,000 节点上限与 json-render 的遍历预算设计。

**3. 提示词体积成为新的 API 表面与选型约束。** 组件签名显式化（OpenUI #2002）与端侧上下文预算（json-render #324，约 4,300 tokens）正面相撞。若目标场景含小模型/移动端/边缘，**"prompt 是否可裁剪/可子集导出"应进入选型 checklist**；catalog 子集导出与 prompt 压缩预计是下一轮竞争点。

**4. 标准聚合加速。** CopilotKit 默认化 A2UI Express、a2ui 落地 Foundation Catalog、MCP structuredContent 规范化——"生成→校验→渲染"链路正在闭环，早绑定规格的项目间迁移成本将持续下降。

**5. 框架平权是护城河也是成本中心。** 当日多项目 Bug 源头高度集中在非 React 路径（Angular 渲染去重、Solid SSR、Go runtime CORS）。**混合技术栈团队在采用前应实测对应框架路径的 parity 案例**，勿以 React 体验外推。

**6. 给开发者的操作性建议**：评估项目看 Issue 关闭率与发版节奏而非原始活跃度（对照：a2ui 40% vs 其余三家 0%）；json-render 用户注意 0 发版意味着修复未到 npm，需锁版本并跟踪评审队列；使用 rc 通道或日更 patch 的项目应建立对应的升级窗口与回归测试策略。

---

*本报告基于四项目 2026-12-18 社区动态日报聚合生成；各源报告均注明合并/关闭区分存在推断偏差，横向数值比较仅供方向性参考。*

---

## 各项目详细报告

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui 项目动态日报

**日期：** 2026-12-18 ｜ **仓库：** [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui) ｜ **统计窗口：** 过去 24 小时

---

## 1. 今日速览

今日项目活跃度处于高位：过去 24 小时录得 20 条 Issue 动态（12 新开/活跃、8 关闭）与 50 条 PR 动态（29 待合并、21 已合并/关闭），合计 70 条，**无新版本发布**。三条主线主导今日动向：其一，P1 级安全漏洞"高扇出 DAG 拓扑炸弹"（展开节点数无上限导致 DoS）从报告（[#4872](https://redirect.github.com/a2ui-project/a2ui/issues/4872)）、TypeScript 修复（[#4873](https://redirect.github.com/a2ui-project/a2ui/pull/4873)）到四 SDK 平价跟进，在约 24 小时内完成闭环，安全响应速度是项目健康度的强信号；其二，贡献者 ditman 以 7 个堆叠 PR（[#4852](https://redirect.github.com/a2ui-project/a2ui/pull/4852)–[#4858](https://redirect.github.com/a2ui-project/a2ui/pull/4858)）一次性交付 Foundation Catalog v1 的完整 TypeScript 实现；其三，main 分支 commit `1dec625` 触发 Python / Flutter / Skill 三个 CI 工作流失败，是当前最需关注的稳定性风险。Issue 关闭率 40%、PR 关闭率 42%，维护者响应迅速，整体处于"高强度开发 + 快速安全闭环"的健康状态。

---

## 2. 项目进展

### 已合并 / 关闭的关键 PR（当日关闭 21 个，以下为可见关键项）

- [#4873](https://redirect.github.com/a2ui-project/a2ui/pull/4873) **fix(web_core): 为 validateTopology 与 NodeResolver 设置展开节点数上限** —— 修复 P1 漏洞 [#4872](https://redirect.github.com/a2ui-project/a2ui/issues/4872)：此前仅约束 `maxDepth` 而无总节点数上限，深度 12、扇出 4 的无环 DAG 可通过校验并造成资源耗尽；现引入默认 10,000 节点上限。
- [#4847](https://redirect.github.com/a2ui-project/a2ui/pull/4847) **chore(deps): npm_and_yarn 组合升级（15 项）** —— 因 Astro 5→7、Starlight 0.32→0.43 的破坏性变更导致文档站点构建失败而被关闭，后续需拆分升级策略。

### 关联关闭的 8 个 Issue

| 类别 | Issue | 说明 |
|---|---|---|
| 安全(P1) | [#4872](https://redirect.github.com/a2ui-project/a2ui/issues/4872) / [#4876](https://redirect.github.com/a2ui-project/a2ui/issues/4876) / [#4877](https://redirect.github.com/a2ui-project/a2ui/issues/4877) / [#4878](https://redirect.github.com/a2ui-project/a2ui/issues/4878) | DAG DoS 家族：TS 主修复已合入，Python/Dart/Swift 平价由 [#4885](https://redirect.github.com/a2ui-project/a2ui/pull/4885) 承接 |
| 正确性 | [#4193](https://redirect.github.com/a2ui-project/a2ui/issues/4193) | `formatString` 将 ≥2^63 的整数打印为 int64 上限值 |
| 规范/eval | [#4609](https://redirect.github.com/a2ui-project/a2ui/issues/4609) | common_types.json 与 eval 系统提示词补齐 UAX #31 component-id 规则（由 [#4840](https://redirect.github.com/a2ui-project/a2ui/pull/4840) 落地，但引入 17 个 python-ci 失败，正由 [#4886](https://redirect.github.com/a2ui-project/a2ui/pull/4886) 修复） |
| 示例修正 | [#3601](https://redirect.github.com/a2ui-project/a2ui/issues/3601) | Lit/React 示例客户端将 A2UI MIME type 放在 part 而非其 metadata |
| 基建 | [#3753](https://redirect.github.com/a2ui-project/a2ui/issues/3753) | main 分支夜跑全部 CI 工作流落地——今日三处 main CI 失败被发现，很可能正是其成效 |

### 在途大型工作（今日均有更新）

- **Foundation Catalog v1 TS 实现栈**（ditman，7 个堆叠 PR）：[#4852](https://redirect.github.com/a2ui-project/a2ui/pull/4852) 脚手架/运行时基座/design tokens/图标 → [#4853](https://redirect.github.com/a2ui-project/a2ui/pull/4853) 31 个客户端函数 → [#4854](https://redirect.github.com/a2ui-project/a2ui/pull/4854) 布局/内容/动作组件 → [#4855](https://redirect.github.com/a2ui-project/a2ui/pull/4855) 选择类输入 → [#4856](https://redirect.github.com/a2ui-project/a2ui/pull/4856) 文本/范围/时间输入 → [#4857](https://redirect.github.com/a2ui-project/a2ui/pull/4857) Surface/覆盖层组件 + 26 组件平价校验 → [#4858](https://redirect.github.com/a2ui-project/a2ui/pull/4858) 交互式 Gallery 演示应用；配套 web_core 导出增强 [#4874](https://redirect.github.com/a2ui-project/a2ui/pull/4874)（支撑无 Lit 的外部 catalog 包）。
- **URL 安全策略栈**（nan-yu，[#4045](https://redirect.github.com/a2ui-project/a2ui/issues/4045) 计划）：[#4104](https://redirect.github.com/a2ui-project/a2ui/pull/4104)（web_core 核心，breaking）→ [#4115](https://redirect.github.com/a2ui-project/a2ui/pull/4115)（renderers 接入，breaking）→ [#4117](https://redirect.github.com/a2ui-project/a2ui/pull/4117)（MCP CSP 与 Vega 图表 URL 管控）→ [#4116](https://redirect.github.com/a2ui-project/a2ui/pull/4116)（工具链告警 + agent 预发送检查）→ [#4113](https://redirect.github.com/a2ui-project/a2ui/pull/4113)（用户指南）。
- **跨 SDK 一致性**：[#4882](https://redirect.github.com/a2ui-project/a2ui/pull/4882)（四 SDK 一致的 DAG 炸弹回归测试）、[#4885](https://redirect.github.com/a2ui-project/a2ui/pull/4885)（Dart/Python/Swift 展开节点上限平价）、[#4886](https://redirect.github.com/a2ui-project/a2ui/pull/4886)（修复 #4840 引入的 python-ci 回归）。
- **文档收尾**：[#4890](https://redirect.github.com/a2ui-project/a2ui/pull/4890)（补齐 [#4696](https://redirect.github.com/a2ui-project/a2ui/issues/4696) 的 README 周边散文说明，完成 Express prompt 文档闭环）。

**推进评估：** 单日合入关键安全修复、关闭 8 个 Issue、三大 PR 栈齐头并进，属高强度迭代日；Foundation Catalog 与 URL 安全策略两大特性距落地明显更近一步。

---

## 3. 社区热点

1. [#2160](https://redirect.github.com/a2ui-project/a2ui/issues/2160) **抽象 web_core 对 Zod 的依赖**（18 评论、6 👍，8 月 3 日创建）—— 全站讨论量最高的 Issue。诉求：`@a2ui/web_core` 硬依赖 `zod ^3.25.x`，使用方被迫继承该传递依赖与版本锁定；已有完整的"Schema 抽象与 Zod 解耦计划"，悬置 4 个多月后今日再度活跃。
2. [#4192](https://redirect.github.com/a2ui-project/a2ui/issues/4192) **GHSA-mrhx-c7xc-m3w5 临时方案：依赖 zod ^4.6.6 并从 `zod/v3` 导入**（8 评论）—— 企业用户（Coolblue）在共享聊天包中同时使用 `@a2ui/react` 与 `@a2ui/web_core`，受 zod 安全公告波及无法自行升级，请求 stopgap。今日 Dependabot [#4887](https://redirect.github.com/a2ui-project/a2ui/pull/4887) 恰好将 zod 从 3.25.76 升至 4.6.6，与该诉求形成汇合点。
3. [#4836](https://redirect.github.com/a2ui-project/a2ui/issues/4836) **[v1.1] dataModel 直接支持 `@call`/`@path` 表达式**（3 评论）—— 渲染器作者希望 `createSurface.dataModel` 条目可持有标准 DynamicValue 表达式而非仅静态 JSON，减少变通代码。
4. [#4864](https://redirect.github.com/a2ui-project/a2ui/issues/4864) / [#4865](https://redirect.github.com/a2ui-project/a2ui/issues/4865)（各 2 评论）—— 由 catalog-foundation 评审（#4852）衍生的一线诉求：暴露无 Lit 的通用 Web Component 高层 API 以减少样板；以及区分"属性被省略"与"属性经绑定显式提供但当前为 `undefined`"。

**共性诉求：** 依赖供应链可控性（zod 双线议题）与组件/catalog 作者侧的 API 人体工学。

---

## 4. Bug 与稳定性

按严重程度排列：

| 严重度 | 问题 | 状态 | 修复进展 |
|---|---|---|---|
| P1 | [#4872](https://redirect.github.com/a2ui-project/a2ui/issues/4872) web_core 展开节点数无上限（高扇出 DAG DoS） | 已关闭 | [#4873](https://redirect.github.com/a2ui-project/a2ui/pull/4873) 已合入；回归测试 [#4882](https://redirect.github.com/a2ui-project/a2ui/pull/4882) 待合并 |
| P1 | [#4876](https://redirect.github.com/a2ui-project/a2ui/issues/4876) / [#4877](https://redirect.github.com/a2ui-project/a2ui/issues/4877) / [#4878](https://redirect.github.com/a2ui-project/a2ui/issues/4878) Python/Dart/Swift 同源漏洞 | 已关闭（跟踪） | 平价修复 [#4885](https://redirect.github.com/a2ui-project/a2ui/pull/4885) 今日开立，待合并 |
| 高 | [#4889](https://redirect.github.com/a2ui-project/a2ui/issues/4889) Python CI 在 main（commit `1dec625`）失败 | 开放 | [#4886](https://redirect.github.com/a2ui-project/a2ui/pull/4886) 修复 #4840 引入的 17 个失败 |
| 高 | [#4888](https://redirect.github.com/a2ui-project/a2ui/issues/4888) Flutter CI 在 main 失败 | 开放 | **暂无对应修复 PR** |
| 高 | [#4891](https://redirect.github.com/a2ui-project/a2ui/issues/4891) Skill 校验工作流在 main 失败 | 开放 | **暂无对应修复 PR** |
| P2 | [#4193](https://redirect.github.com/a2ui-project/a2ui/issues/4193) `formatString` 大整数格式化错误 | 已关闭 | 已修复 |
| — | [#4609](https://redirect.github.com/a2ui-project/a2ui/issues/4609) eval 中 ~19% LLM 输出因 kebab-case id 失败 | 已关闭 | [#4840](https://redirect.github.com/a2ui-project/a2ui/pull/4840) 落地（引发 CI 回归，见 #4886） |

**要点：** DAG DoS 漏洞家族（12-17 报告）24 小时内完成"报告→TS 修复→四 SDK 跟踪闭环"，是今日最亮眼的安全工程实践；反观 main 分支三处 CI 红灯均指向 commit `1dec625` 且尚无统一归因——仅 Python 有明确修复路径，Flutter 与 Skill 校验需要维护者优先排查。

---

## 5. 功能请求与路线图信号

- **Foundation Catalog v1（TS）**：[#4852](https://redirect.github.com/a2ui-project/a2ui/pull/4852)–[#4858](https://redirect.github.com/a2ui-project/a2ui/pull/4858) 覆盖全部 26 组件 + 31 函数 + 交互演示，形态完整，**最可能进入下一次发布的成体系特性**。
- **URL 安全策略**：[#4104](https://redirect.github.com/a2ui-project/a2ui/pull/4104)/[#4115](https://redirect.github.com/a2ui-project/a2ui/pull/4115) 均带 breaking-change 标签，配合 [#4113](https://redirect.github.com/a2ui-project/a2ui/pull/4113) 用户指南，**预示将绑定一个显式的版本发布窗口**。
- **v1.1 规格演进信号**：[#4836](https://redirect.github.com/a2ui-project/a2ui/issues/4836)（dataModel 动态表达式）、[#4870](https://redirect.github.com/a2ui-project/a2ui/issues/4870)（A2A 扩展规格中明确 surfaceId 唯一性与会话作用域）、[#4842](https://redirect.github.com/a2ui-project/a2ui/issues/4842)（三 SDK regex_subset 与加固后 v1.0 规格对齐）——共同指向"规范严谨化 + 表达能力扩展"双轨。
- **Agent SDK 人体工学**：[#4823](https://redirect.github.com/a2ui-project/a2ui/issues/4823)（基于宏的提示词示例编写/打包/校验）、[#4696](https://redirect.github.com/a2ui-project/a2ui/issues/4696)→[#4890](https://redirect.github.com/a2ui-project/a2ui/pull/4890)（文档闭环）。
- **web_core API 简化（a: api-simplicity）**：[#4864](https://redirect.github.com/a2ui-project/a2ui/issues/4864)、[#4865](https://redirect.github.com/a2ui-project/a2ui/issues/4865) 由 Foundation Catalog 实践反推，属"实现倒逼 API 演进"，或与 [#4874](https://redirect.github.com/a2ui-project/a2ui/pull/4874) 一并纳入近期迭代。

---

## 6. 用户反馈摘要

- **企业集成与供应链安全**（[#4192](https://redirect.github.com/a2ui-project/a2ui/issues/4192)）：真实场景为公司共享聊天包同时消费 `@a2ui/react` 与 `@a2ui/web_core`；痛点是 zod 版本被锁死且受安全公告波及、无法自行升级——"哪怕先给 stopgap"。反映 A2UI 已进入有合规压力的生产环境。
- **依赖解耦诉求广泛**（[#2160](https://redirect.github.com/a2ui-project/a2ui/issues/2160)）：18 评论、6 👍 为全站之最，8 月持续至今——"不想被传递依赖绑架"是使用方最大的一致性意见，与 #4192 构成同一问题的长期/短期两面。
- **LLM 生成内容的质量摩擦**（[#4609](https://redirect.github.com/a2ui-project/a2ui/issues/4609)）：约 19% 的模型输出天然生成 kebab-case id 而被 UAX #31 校验拒绝，eval 用户被迫承担高失败率——规范严格性与 LLM 生态习惯之间存在真实张力。
- **组件作者侧体验**（[#4864](https://redirect.github.com/a2ui-project/a2ui/issues/4864)/[#4865](https://redirect.github.com/a2ui-project/a2ui/issues/4865)）：无法区分"省略"与"显式绑定但当前为 undefined"、无 Lit 路径样板过多——来自实际编写 catalog 的开发者一线反馈。
- **正面信号**：P1 安全问题当日闭环、夜跑 CI（#3753）落地后对 main 健康的自动监控，均在建立工程信任。

---

## 7. 待处理积压

- **[#2160](https://redirect.github.com/a2ui-project/a2ui/issues/2160)**（P2，2026-08-03 创建，约 4.5 个月）：讨论最热却无落地 PR。建议结合 [#4887](https://redirect.github.com/a2ui-project/a2ui/pull/4887)（zod→4.6.6 升级已就绪）与 [#4192](https://redirect.github.com/a2ui-project/a2ui/issues/4192)（stopgap 提案）给出明确决策路径，避免"长期议题悬置 + 安全公告倒逼"叠加发酵。
- **[#4104](https://redirect.github.com/a2ui-project/a2ui/pull/4104) PR 栈**（2026-11-10 创建，约 5.5 周）：1 个 breaking 基座 PR 阻塞 4 个堆叠 PR（[#4113](https://redirect.github.com/a2ui-project/a2ui/pull/4113)/[#4115](https://redirect.github.com/a2ui-project/a2ui/pull/4115)/[#4116](https://redirect.github.com/a2ui-project/a2ui/pull/4116)/[#4117](https://redirect.github.com/a2ui-project/a2ui/pull/4117)），是当前最大的评审带宽风险点。
- **main 分支 CI 三连红**（[#4888](https://redirect.github.com/a2ui-project/a2ui/issues/4888)/[#4889](https://redirect.github.com/a2ui-project/a2ui/issues/4889)/[#4891](https://redirect.github.com/a2ui-project/a2ui/issues/4891)，均 needs-triage）：红灯超过一个工作日将持续放大合并风险；#4889 已有 [#4886](https://redirect.github.com/a2ui-project/a2ui/pull/4886) 待评审，另两处需尽快 triage。
- **[#4842](https://redirect.github.com/a2ui-project/a2ui/issues/4842)**（12-16）：Python/Dart/Swift 的 regex_subset 对齐尚无对应 SDK 修复 PR（TS 已由 [#4837](https://redirect.github.com/a2ui-project/a2ui/pull/4837) 完成），存在跨 SDK 行为分叉窗口。
- **[#4823](https://redirect.github.com/a2ui-project/a2ui/issues/4823)**（12-15）：宏化提示词示例的成体系提案，尚无维护者回复，建议尽快给出方向性意见。
- **[#4887](https://redirect.github.com/a2ui-project/a2ui/pull/4887)**（Dependabot，12-18）：含 zod 4.6.6 等 14 项升级，与 #2160/#4192 直接相关，宜尽快评审合并或说明分批策略。

---

*本日报基于 GitHub 公开数据自动聚合生成；评论数为统计窗口内累计值，PR 详情仅覆盖评论数 Top 20。*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI 项目动态日报

**日期**：2026-12-18 | **数据周期**：过去 24 小时
**仓库**：[thesysdev/openui](https://github.com/thesysdev/openui)

---

## 1. 今日速览

OpenUI 今日处于**高度活跃**状态：过去 24 小时 PR 更新达 50 条（待合并 12 条、合并/关闭 38 条），并一次性发布 5 个新版本，接近 daily release 节奏。开发主线清晰聚焦三件事：**系统提示词架构统一**（[#2002](https://redirect.github.com/thesysdev/openui/pull/2002)/[#2005](https://redirect.github.com/thesysdev/openui/pull/2005)/[#2007](https://redirect.github.com/thesysdev/openui/pull/2007) 三连 PR）、**Dashboards 文档与 API 字段标准化**（[#2013](https://redirect.github.com/thesysdev/openui/pull/2013)），以及**错误反馈语义改进**（[#2009](https://redirect.github.com/thesysdev/openui/pull/2009)/[#1997](https://redirect.github.com/thesysdev/openui/pull/1997)）。值得注意的是，一批创建于 2026 年 3 月的陈旧 PR（[#285](https://redirect.github.com/thesysdev/openui/pull/285)、[#409](https://redirect.github.com/thesysdev/openui/pull/409)、[#273](https://redirect.github.com/thesysdev/openui/pull/273) 等）于昨日集中关闭，显示团队在主动清理积压。Issue 侧仅 1 条活跃（[#514](https://redirect.github.com/thesysdev/openui/issues/514)），外部社区输入清淡，项目当前以核心团队内部驱动为主。

---

## 2. 版本发布

今日发布 **5 个版本，全部为 Patch 变更，无破坏性变更（Breaking Changes），无需强制迁移**。

| 包名 | 版本 | 关联 PR | 更新要点 |
|---|---|---|---|
| [@​openuidev/lang-core](https://github.com/thesysdev/openui/releases) | 1.3.1 | [#1974](https://redirect.github.com/thesysdev/openui/pull/1974) | `generateSystemPrompt({ cloud: true })` 及 Python 端 `generate_system_prompt` 对应增强（来自 @​AbhinRustagi） |
| [@​openuidev/server](https://github.com/thesysdev/openui/releases) | 0.9.3 | — | 依赖升级至 lang-core@1.3.1 |
| [@​openuidev/server](https://github.com/thesysdev/openui/releases) | 0.9.2 | [#1730](https://redirect.github.com/thesysdev/openui/pull/1730) | `defineDashboard` 新增 `toolChoice: "none"` 选项（来自 @​Aditya-thesys） |
| [@​openuidev/react-lang](https://github.com/thesysdev/openui/releases) | 1.3.1 | — | 依赖升级至 lang-core@1.3.1 |
| [@​openuidev/cli](https://github.com/thesysdev/openui/releases) | 0.6.6 | [#1986](https://redirect.github.com/thesysdev/openui/pull/1986) | `openui create` 在 coding agent 环境下且未提供 API key 时的行为改进（来自 @​Aditya-thesys） |

**前瞻性迁移信号**：[#2013](https://redirect.github.com/thesysdev/openui/pull/2013) 正在将 cloud hooks 的字段名标准化为 `name`、`kind`、`conversationId`（旧字段 `type`、`search`、`title`、`threadId` 暂时兼容但已标记 deprecated）。建议使用旧字段名集成方开始规划迁移，未来 minor 版本可能出现弃用窗口。

---

## 3. 项目进展

**已合并/关闭的关键 PR**（据 [changesets 版本 PR #2006](https://redirect.github.com/thesysdev/openui/pull/2006) 昨日完成合并，对应今日 5 个版本的发布）：

- **[#1982](https://redirect.github.com/thesysdev/openui/pull/1982)**（已关闭）：`artifactAutoOpen` 体验改进——面板从"等工具结果返回才打开"改为"工具调用一开始即打开并显示 pending 状态"，慢速工具（如 dashboard 构建）期间不再黑屏等待。
- **[#1950](https://redirect.github.com/thesysdev/openui/pull/1950)**（已关闭）：为 react-ui 中剩余 4 处直接调用 `matchMedia` 的代码加上防护，修复 jsdom 等无 `matchMedia` 环境下的崩溃，是 [#1938](https://redirect.github.com/thesysdev/openui/pull/1938) 的后续。
- **[#1996](https://redirect.github.com/thesysdev/openui/pull/1996)**（已关闭）：修复 Gateway models 文档页——此前该页直接过滤 OpenRouter 目录，列出了 15 个 Gateway 实际返回 400 的模型（如 `openai/gpt-4o-mini`），现改为与 `GET /v1/models` 实际返回一致。
- **[#1848](https://redirect.github.com/thesysdev/openui/pull/1848)**（已关闭）：Observability 文档页按 Reliability 页结构重建，Cloud 菜单预览简化为 3:2 SVG。

**清理性关闭**（推断未合并）：[#285](https://redirect.github.com/thesysdev/openui/pull/285)、[#409](https://redirect.github.com/thesysdev/openui/pull/409)、[#273](https://redirect.github.com/thesysdev/openui/pull/273) 均为 2026 年 3 月创建的老 PR，时隔约 9 个月于昨日集中关闭，属仓库积压清理。

**进行中的核心主线**：[#2002](https://redirect.github.com/thesysdev/openui/pull/2002) → [#2005](https://redirect.github.com/thesysdev/openui/pull/2005) → [#2007](https://redirect.github.com/thesysdev/openui/pull/2007) 构成一条 stacked PR 链，正在系统性重构系统提示词架构（详见第 6 节）。

**推进评估**：38/50 的合并关闭比、版本 PR 当日开出当日合并、changesets 自动化流转顺畅，工程效率与仓库卫生状况均为优秀水平。

---

## 4. 社区热点

本期数据中各 PR 评论数未采集到具体数值，以下基于活动时间线与内容权重分析：

- **[Issue #514](https://redirect.github.com/thesysdev/openui/issues/514)**（bug / good first issue / help wanted）：本期唯一活跃 Issue，累计 5 条评论，昨日（12-17）仍有更新。诉求非常具体：**账户 credits 耗尽时，openui-chat 示例返回空响应而非友好错误提示**。该问题自 2026-05-13 提出至今未解决，维护者已打上 `good first issue` + `help wanted` 标签招募社区贡献者。
- **[PR #2013](https://redirect.github.com/thesysdev/openui/pull/2013)**：dashboards 的 cloud hooks 字段名迁移，涉及 `name`/`kind`/`conversationId` 新旧字段并存策略，是当前对外 API 兼容性讨论的核心。
- **[PR #2002](https://redirect.github.com/thesysdev/openui/pull/2002)**：系统提示词中对组件库签名的完整描述（如 `Stat(value: number | null, ...)`），直接改变模型读取到的组件契约，属于对生成质量有潜在显著影响的基础改动。

**背后诉求分析**：#514 反映的"错误信息不可见"痛点，与今日团队密集提交的 [#1997](https://redirect.github.com/thesysdev/openui/pull/1997)（assistant-ui 示例显示真实聊天错误）、[#2009](https://redirect.github.com/thesysdev/openui/pull/2009)（dashboard 拒绝生成时按 refusal 而非 error 展示）主题高度呼应——**错误反馈体验正在被系统性修复**，#514 落入同一改进方向，被解决的概率在上升。

---

## 5. Bug 与稳定性

按严重程度排列：

| 严重度 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| **中高** | [PR #2010](https://redirect.github.com/thesysdev/openui/pull/2010)：lang-core 中 schema 允许 `null` 的 required prop 传 `null` 时组件被直接丢弃（`null-required, component dropped`），渲染正确性问题，行为与 zod 不一致 | 修复 PR 待合并 | ✅ 即 #2010 本身 |
| **中** | [PR #1953](https://redirect.github.com/thesysdev/openui/pull/1953)：Intelligent UI 多项 QA 问题——Flashcard 切换时错误显示背面；`$variable` 绑定项（`$names[0]`、`$form.name`）无法读写，影响多个库的表单绑定 | 修复 PR 待合并（12-14 起） | ✅ 即 #1953 本身 |
| **中** | [PR #2010 相关上游 #2002](https://redirect.github.com/thesysdev/openui/pull/2002)：系统提示词中的组件签名与实际 schema 存在偏差（如 `Stat(value?: number)` vs `value: number \| null`） | 修复 PR 待合并 | ✅ 即 #2002 |
| **低-中** | [Issue #514](https://redirect.github.com/thesysdev/openui/issues/514)：openui-chat 示例 credits 耗尽返回空响应，无用户可读提示 | **无直接 fix PR**；[#1997](https://redirect.github.com/thesysdev/openui/pull/1997) 修复的是 assistant-ui 示例的同类问题，未覆盖此示例 | ⚠️ 待认领（good first issue） |
| **已修复** | [#1950](https://redirect.github.com/thesysdev/openui/pull/1950)：jsdom 等环境 `matchMedia` 缺失导致 react-ui 崩溃 | 已关闭 | ✅ |
| **已修复** | [#1996](https://redirect.github.com/thesysdev/openui/pull/1996)：文档列出 Gateway 实际不支持的模型导致用户遭遇 400 | 已关闭 | ✅ |

**整体判断**：无崩溃级或数据损坏级问题报告，今日修复集中在渲染正确性与环境兼容性，稳定性趋势向好。

---

## 6. 功能请求与路线图信号

本期无新增 feature request Issue，但从 PR 动向可清晰读出**下一版本的路线图信号**：

1. **系统提示词架构统一（强信号）**：[#2005](https://redirect.github.com/thesysdev/openui/pull/2005) 让模板、示例、文档统一使用与自托管应用相同的 `generateSystemPrompt({ library, promptOptions })` 调用；[#2002](https://redirect.github.com/thesysdev/openui/pull/2002) 让提示词完整描述组件库签名；[#2007](https://redirect.github.com/thesysdev/openui/pull/2007) 文档化新的 `openui: { library }` 请求字段。三者构成完整链路，**"任何系统提示词都能通过 Gateway 验证"** 是明确的产品方向，极可能进入下一批 release。
2. **API 字段标准化（中期信号）**：[#2013](https://redirect.github.com/thesysdev/openui/pull/2013) 的 deprecated 旧字段 + 新字段并存策略，预示下个 minor 版本的正式切换。
3. **Refusal 语义（新能力信号）**：[#2009](https://redirect.github.com/thesysdev/openui/pull/2009) 引入 `NO_PROGRAM` 错误码对应的 refusal 渲染状态，将"模型明确拒绝生成 dashboard"与"生成失败"区分开，是流式协议语义层的扩展。
4. **Agent 场景优化**：cli@0.6.6（[#1986](https://redirect.github.com/thesysdev/openui/pull/1986)）针对 coding agent 环境的 `openui create` 行为调整，显示**AI agent 作为 CLI 使用者**是被认真对待的场景。

---

## 7. 用户反馈摘要

> ⚠️ 数据限制：本期仅 1 条活跃 Issue，且未包含评论正文，样本量不足以全面评估用户满意度，以下为有限推断。

- **痛点**：从 [#514](https://redirect.github.com/thesysdev/openui/issues/514) 可见，真实用户在**示例上手阶段**（openui-chat）即遭遇"credits 耗尽 → 空响应"的体验断崖，错误提示缺位直接阻碍新用户完成首次成功路径。该 Issue 挂起 7 个月且被标记 `good first issue`，说明核心团队优先级未覆盖到示例层体验。
- **正面信号**：团队本轮密集投入错误反馈（[#1997](https://redirect.github.com/thesysdev/openui/pull/1997)、[#2009](https://redirect.github.com/thesysdev/openui/pull/2009)）、文档准确性（[#1996](https://redirect.github.com/thesysdev/openui/pull/1996)、[#2014](https://redirect.github.com/thesysdev/openui/pull/2014)）与示例质量（[#1988](https://redirect.github.com/thesysdev/openui/pull/1988) 自动更新模板依赖），指向"降低开发者集成摩擦"的取向。
- **无法判断**：大规模生产环境使用反馈、性能与成本满意度等维度本期数据缺失。

---

## 8. 待处理积压

**需要维护者重点关注：**

- 🔴 **[Issue #514](https://redirect.github.com/thesysdev/openui/issues/514)** — 创建于 2026-05-13，**已挂起超过 7 个月**，昨日仍有活动（5 条评论）。这是本期数据中唯一的外部活跃 Issue，且已标记 `good first issue` / `help wanted` 却无人认领。建议：鉴于 [#1997](https://redirect.github.com/thesysdev/openui/pull/1997) 已在 assistant-ui 示例解决同类问题，可低成本复制方案到 openui-chat 示例，或在 Issue 中给出指引引导贡献者。
- 🟡 **[PR #1953](https://redirect.github.com/thesysdev/openui/pull/1953)**（Intelligent UI QA 修复，12-14 起，挂起 4 天）与 **[PR #1997](https://redirect.github.com/thesysdev/openui/pull/1997)**（12-16 起）— 两个纯修复类 PR 待审，阻塞对应稳定性改进进入 release。
- 🟡 **[PR #1988](https://redirect.github.com/thesysdev/openui/pull/1988)**（bot 发起的模板/示例依赖更新）与 **[PR #2011](https://redirect.github.com/thesysdev/openui/pull/2011)**（下一轮 changesets 版本 PR）— 自动化 PR 需人工确认合并节奏。
- ⚪ 其余 12 条待合并 PR（#2002/#2005/#2007/#2009/#2010/#2012/#2013/#2014 等）多为 12-16 至 12-18 新开，属正常评审周期，非积压。

---

## 项目健康度小结

| 维度 | 评估 |
|---|---|
| 开发活跃度 | ★★★★★（50 PR/24h，多贡献者并行推进） |
| 发布节奏 | ★★★★★（5 版本/日，changesets 自动化成熟） |
| Bug 响应 | ★★★★☆（内部 QA 发现的问题快速建 PR；外部 Issue 响应偏慢） |
| 社区互动 | ★★★☆☆（外部 Issue 输入少，唯一活跃 Issue 挂起 7 个月） |
| 仓库卫生 | ★★★★★（陈旧 PR 主动清理，stacked PR 工作流规范） |

**总体**：OpenUI 处于高速、有序的工程化推进期，核心风险不在代码质量，而在**外部贡献者生态的培养**——唯一的 help wanted Issue 长期无人认领，值得投入引导。

---

*数据说明：本日报基于 50 条 PR 更新中评论数最多的 20 条、1 条 Issue 更新及 5 个 Release 记录生成；其余 30 条已合并/关闭的 PR（多为评论较少项）未纳入明细分析，合并与关闭的区分基于 PR 状态与上下文推断，个别陈旧 PR 的关闭方式（merge vs close）可能有偏差。*

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render（vercel-labs）项目动态日报

**日期**：2026-12-18 ｜ **数据窗口**：过去 24 小时 ｜ **仓库**：[vercel-labs/json-render](https://github.com/vercel-labs/json-render)

---

## 1. 今日速览

今日 json-render 呈现 **"供给爆发、待评审消化"** 的典型状态：过去 24 小时共 39 条 PR 更新（27 条待合并、12 条已合并/关闭）+ 9 条 Issue 更新（均为存量 Issue 重新活跃，无新建），但 **0 个 Issue 关闭、0 个新版本发布**。核心事件是贡献者 [lahfir](https://github.com/vercel-labs/json-render/pulls?q=is:pr+author:lahfir) 单日开出 20 个 PR（多数带 Co-authored-by 署名，如 @​SomSamantray、@​ayoubbu…、@​monste…），系统性命中 9 个开放 Issue 中的 8 个，横跨 shadcn 组件、Solid SSR、服务端渲染契约、MCP、react-pdf/react-native、image、文档治理等 7 大主题。**活跃度评级：高；健康度评级：中性偏正面**——修复广度罕见，但 27 个 PR 的评审积压与单日贡献高度集中是短期风险点。

---

## 2. 项目进展

**数据说明**：过去 24 小时 12 个 PR 完成合并/关闭，但数据源未提供其编号明细（展示的热门 PR 列表全部为 OPEN 状态）；从多条 PR 标注的 "Builds on #630/#632/#641" 链式依赖推断，已合并的多为同系列的前序提交，具体情况需以仓库主干为准。

今日 20 个新开 PR 按主题聚类如下：

| 主题域 | PRs | 推进内容 | 关联 Issue |
|---|---|---|---|
| **shadcn 组件能力补齐** | [#633](https://redirect.github.com/vercel-labs/json-render/pull/633)、[#632](https://redirect.github.com/vercel-labs/json-render/pull/632)、[#631](https://redirect.github.com/vercel-labs/json-render/pull/631)、[#630](https://redirect.github.com/vercel-labs/json-render/pull/630)、[#634](https://redirect.github.com/vercel-labs/json-render/pull/634) | Card 增加类型化 `gap` prop、Radio 增加 `direction`、Link 增加 `target`（自动附加 `rel="noopener noreferrer"`）、Grid 响应式列 + shadcn-svelte className 对齐、24 个组件补齐 catalog example | #145 |
| **Solid SSR 修复与加固** | [#625](https://redirect.github.com/vercel-labs/json-render/pull/625)、[#641](https://redirect.github.com/vercel-labs/json-render/pull/641)、[#643](https://redirect.github.com/vercel-labs/json-render/pull/643)、[#626](https://redirect.github.com/vercel-labs/json-render/pull/626) | SSR root 导出条件、服务端 unsafe-prop 校验、遍历资源限额（深度/环/节点/字符数）、devtools 懒求值修复 | #375、#376 |
| **服务端渲染契约** | [#623](https://redirect.github.com/vercel-labs/json-render/pull/623)、[#624](https://redirect.github.com/vercel-labs/json-render/pull/624) | core 新增 `ServerElementInfo` / `ServerComponentProps` 契约，并在 React/Solid/Svelte/Vue 四个 server materializer 中转发元素身份 | #580 |
| **MCP 改进** | [#637](https://redirect.github.com/vercel-labs/json-render/pull/637)、[#636](https://redirect.github.com/vercel-labs/json-render/pull/636) | `render-ui` 返回 `structuredContent` + 摘要文本、`useJsonRenderApp` 处理传输错误 | #195 |
| **跨运行时一致性** | [#622](https://redirect.github.com/vercel-labs/json-render/pull/622)、[#621](https://redirect.github.com/vercel-labs/json-render/pull/621)、[#620](https://redirect.github.com/vercel-labs/json-render/pull/620) | react-pdf 支持 functions/directives、repeat 可见性过滤修复；react-native 同步补齐 | — |
| **image / Satori** | [#639](https://redirect.github.com/vercel-labs/json-render/pull/639) | Satori 选项透传（`embedFont`、`loadAdditionalAsset` 等）+ 导出 `buildTree` | #391 |
| **文档与治理** | [#618](https://redirect.github.com/vercel-labs/json-render/pull/618)、[#619](https://redirect.github.com/vercel-labs/json-render/pull/619) | README 示例补 `JSONUIProvider` 包装；CONTRIBUTING 增加新包评审清单 | #443 |

**推进评估**：按 Issue 覆盖口径，今日 PR 波及 8/9 开放 Issue（89%），其中 4 个带明确 "Fixes" 标签（#145、#375、#376、#443），另有 4 个部分响应（#195、#444、#580、#391）；按落地口径，0/9 Issue 关闭——**今日属于"提交侧"的大步前进，"合并侧"证据有限，最终成效取决于评审节奏**。[#619](https://redirect.github.com/vercel-labs/json-render/pull/619) 引入的包评审清单（依赖、样式、数值上限、URL 消毒）也表明维护者正在为承接这类大批量贡献建立准入规范，是积极的治理信号。

---

## 3. 社区热点

> PR 评论数据今日缺失（字段为 undefined），热点判断以 Issue 评论数与 PR 关联密度为准。

- **[#145](https://redirect.github.com/vercel-labs/json-render/issues/145) — shadcn 组件需支持 className**（2 条评论，创建于 2026-02-24，悬置约 10 个月后今日重新活跃）。诉求本质是 **spec-first 渲染下的样式可控性**：用户希望在 JSON spec 中像写 JSX 一样覆盖/扩展组件样式，而硬编码的 `gap-3` 直接破坏统计卡片等紧凑布局。今日 [#633](https://redirect.github.com/vercel-labs/json-render/pull/633)（类型化 `gap` prop）与 [#630](https://redirect.github.com/vercel-labs/json-render/pull/630)（className 对齐）形成组合响应。
- **[#580](https://redirect.github.com/vercel-labs/json-render/issues/580) — 服务端组件需感知所渲染的 spec 元素**（1 条评论，2026-12-13 提出，是当前最"新鲜"的 Issue）。诉求是 **生产级 RSC 集成**：用户明确表示 0.24.0 的 `@json-render/react/server` 已好到可以让他们弃用自研 spec walker，唯独缺少元素身份（key/type/repeat index）。今日 [#623](https://redirect.github.com/vercel-labs/json-render/pull/623)/[#624](https://redirect.github.com/vercel-labs/json-render/pull/624) 在四个框架同步落地该契约，显示 `/server` 入口正被真实生产用户检验并快速收敛。
- 今日 9 条 Issue 的"活跃"大多由关联 PR 引用触发（8 条命中 PR），**真实评论互动仍集中于 #145 与 #580**——一端代表组件样式灵活性的长期诉求，另一端代表服务端渲染的近期生产需求，恰好对应今日两大 PR 集群。

---

## 4. Bug 与稳定性

按严重程度排列（"fix PR" 均为今日提交、待合并状态）：

| 严重度 | 问题 | 症状 | Fix PR |
|---|---|---|---|
| 🔴 高 | [#375](https://redirect.github.com/vercel-labs/json-render/issues/375) Solid 包在 Node server 条件下 import 即崩溃 | 发布包默认加载 DOM 构建，Solid SSR 完全不可用 | [#625](https://redirect.github.com/vercel-labs/json-render/pull/625)（Fixes #375），辅以 [#641](https://redirect.github.com/vercel-labs/json-render/pull/641)、[#643](https://redirect.github.com/vercel-labs/json-render/pull/643) |
| 🔴 高 | [#376](https://redirect.github.com/vercel-labs/json-render/issues/376) devtools-solid 挂载后清空渲染内容 | 无异常抛出的静默失败，渲染器变空 span | [#626](https://redirect.github.com/vercel-labs/json-render/pull/626)（Fixes #376，含集成测试） |
| 🟠 中 | [#443](https://redirect.github.com/vercel-labs/json-render/issues/443) README 快速上手示例照抄即崩溃 | 缺 `JSONUIProvider`，报 `useVisibility must be used within a VisibilityProvider` | [#618](https://redirect.github.com/vercel-labs/json-render/pull/618)（Fixes #443） |
| 🟠 中 | [#444](https://redirect.github.com/vercel-labs/json-render/issues/444) shadcn 安静失败 | 未记录的 radix-ui 聚合包/Tailwind `@source`/CSS vars 配置步骤；未知 prop 被静默丢弃，页面空白或无样式 | [#627](https://redirect.github.com/vercel-labs/json-render/pull/627)（dev 期未知 prop 警告，部分缓解；配置文档化尚无 PR） |
| 🟠 中 | [#195](https://redirect.github.com/vercel-labs/json-render/issues/195) MCP App 只显示原始 JSON | MCP 集成链路返回裸 JSON 而非 UI | [#637](https://redirect.github.com/vercel-labs/json-render/pull/637)、[#636](https://redirect.github.com/vercel-labs/json-render/pull/636)（Part of #195） |
| 🟠 中 | react-pdf repeat 可见性求值时序错误（由 PR 描述披露） | 容器 `visible` 在 `$item`/`$index` 作用域建立前求值，过滤时整列表被隐藏 | [#621](https://redirect.github.com/vercel-labs/json-render/pull/621) |
| 🟡 低 | react-native 无法解析 `$computed` functions 与自定义 directives（PR 描述披露） | 能力缺口，非崩溃 | [#620](https://redirect.github.com/vercel-labs/json-render/pull/620) |
| 🟡 低 | [#580](https://redirect.github.com/vercel-labs/json-render/issues/580) 服务端组件缺少元素身份 | 能力限制，阻塞用户从自研 walker 迁移 | [#623](https://redirect.github.com/vercel-labs/json-render/pull/623)/[#624](https://redirect.github.com/vercel-labs/json-render/pull/624) |

**共性观察**："静默失败"贯穿 #376、#444、#195、#443——构建成功但运行时空白、裸 JSON 或崩溃。今日修复方向高度一致地转向 **"更早、更响地失败"**（开发期警告、错误契约、资源预算），这是稳定性策略层面的正确信号。

---

## 5. 功能请求与路线图信号

| 需求 | 对应 PR | 纳入下一版本可能性 |
|---|---|---|
| #145 样式可控（gap/className/direction/target） | #630–#633 | **高**——链式 "Builds on" 标注表明正按序合并，属小步快跑系列 |
| #580 ServerElementInfo 服务端契约 | #623/#624 | **高**——core + 四框架同步推进，明显服务于 0.24.x 服务端主线 |
| #375/#376 Solid SSR 可用性 | #625/#641/#626/#643 | **高**——含 Node ESM/CJS SSR 执行与资源预算测试，工程完成度高 |
| #391 Satori 选项透传 | #639 | 中——单点功能，风险低 |
| #195 MCP structuredContent | #636/#637 | 中——符合 MCP 规范最佳实践 |
| 跨运行时 functions/directives 一致性 | #620–#622 | 中——一致性工程，无明确 Issue 拉动 |
| #324 小上下文 prompt 支持 | **无 PR** | **低**——见下方冲突提示 |

**两个值得维护者注意的路线图信号**：

1. **#324 与 #634 存在方向冲突**：[#324](https://redirect.github.com/vercel-labs/json-render/issues/324) 指出 18 个组件的 `catalog.prompt()` 已生成约 4,300 tokens，超出小模型/端侧（浏览器、移动设备、边缘）的上下文预算；而今日 [#634](https://redirect.github.com/vercel-labs/json-render/pull/634) 为 24 个组件补齐 example 将进一步推高 prompt 体积。两条诉求相悖，建议在合并 #634 前权衡是否同步提供 prompt 压缩或 catalog 子集导出选项。
2. **无发版但已积累可观变更**：包括 12 个已合并 PR 在内的修复尚未通过 Release 交付，Solid/MCP 用户仍在等待补丁到达 npm。

---

## 6. 用户反馈摘要

从 Issue 作者与评论提炼的真实画像：

- **生产级依赖已成事实**：[tsquare](https://github.com/tsquare-js/tsquare)（文本→线框图→SVG 文档工具）依赖 image 包，需要 SVG 可选中文本（[#391](https://redirect.github.com/vercel-labs/json-render/issues/391)）；[#580](https://redirect.github.com/vercel-labs/json-render/issues/580) 作者维护着自研 spec walker 并明确表态"准备切换到 0.24.0 服务端渲染"——迁移意愿强烈，是被锁定的准流失/准深度用户。
- **样式不可控是最高频痛点**：`CardContent` 硬编码 `gap-3` 破坏统计卡片等紧凑布局，spec 无法覆盖（[#145](https://redirect.github.com/vercel-labs/json-render/issues/145)）。
- **新手上手摩擦大且失败静默**：Vite 8 + Tailwind 干净项目需手工完成 radix-ui 聚合包、`@source`、CSS vars 等未记录步骤，任何一步缺失都只得到空白/无样式页面；README 示例照抄即崩（[#444](https://redirect.github.com/vercel-labs/json-render/issues/444)、[#443](https://redirect.github.com/vercel-labs/json-render/issues/443)）。
- **非 React 框架是"次公民"**：Solid 用户遇到发布包 SSR 不可用、devtools 摧毁渲染内容（[#375](https://redirect.github.com/vercel-labs/json-render/issues/375)、[#376](https://redirect.github.com/vercel-labs/json-render/issues/376)），与 React 侧体验差距明显。
- **端侧/小模型场景被边缘化**：4,300 tokens 的系统 prompt 让本地浏览器/移动端模型难以承载（[#324](https://redirect.github.com/vercel-labs/json-render/issues/324)）。
- **正面信号**：用户反馈质量普遍很高（完整复现步骤、版本矩阵、失败截图），且多为"想深度使用而被某个具体缺口挡住"的诉求——粘性强，修复即转化。

---

## 7. 待处理积压

| 项目 | 提出时间 | 积压时长 | 状态 | 建议 |
|---|---|---|---|---|
| [#324](https://redirect.github.com/vercel-labs/json-render/issues/324) prompt 体积 | 2026-08-19 | 约 4 个月，0 评论回应 | 今日唯一无 PR 对应的活跃 Issue | 优先纳入路线图，并与 #634 的合并决策联动 |
| [#145](https://redirect.github.com/vercel-labs/json-render/issues/145) | 2026-02-24 | 约 10 个月 | fix PR #633 今日提交 | 合并后立即关闭并纳入版本说明 |
| [#195](https://redirect.github.com/vercel-labs/json-render/issues/195) | 2026-03-10 | 约 9 个月 | fix PRs #636/#637 提交中 | 同上，且属 MCP 生态门面问题 |
| [#443](https://redirect.github.com/vercel-labs/json-render/issues/443) / [#444](https://redirect.github.com/vercel-labs/json-render/issues/444) | 2026-10-29 | 约 7 周 | #443 有 fix；#444 的文档化部分仍缺 PR | 补充 shadcn 安装文档 |
| 评审队列 | — | 27 个 PR 待合并，其中 20 个为单日单人提交 | OPEN | 按 "Builds on" 依赖链分层合并，避免堆积；注意贡献集中度带来的评审负载与 bus factor |
| Issue triage | — | 9/9 Issue 保持 OPEN | PR 已关联但未联动关闭 | 维护者在合并 PR 时同步关闭对应 Issue |

---

## 健康度速记

**供给端（强）**：单日 20 个主题覆盖完整的 PR + 12 个合并，修复广度在同类开源项目中罕见；**需求端（健康）**：Issue 反馈质量高、生产用户迁移意愿明确；**瓶颈（评审与交付）**：27 个 PR 待评审、9 个 Issue 待关闭、0 发版。若这批 PR 能在短期内按依赖链落地并 cut 一个版本，项目将迎来一次覆盖 shadcn/Solid SSR/服务端契约/MCP/多运行时的质量与能力跃升——反之则形成新的积压。

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit 项目动态日报

**日期：2026-12-18 | 数据窗口：过去 24 小时**

---

## 一、今日速览

过去 24 小时 CopilotKit 呈现**高活跃度、强社区共创**的状态：8 条 Issue 更新（新增/活跃，0 关闭）、19 条 PR 更新（15 待合并、4 完成关闭），无新版本发布。最显著的进展是 **A2UI Express 全链路落地**——破坏性变更 [#8856](https://redirect.github.com/CopilotKit/CopilotKit/pull/8856) 已完成关闭，配套文档重写与 starters 升级同步推进。社区响应速度极快：12-17 报告的 5 个 Bug 中已有 4 个在当天收到对应 fix PR。需关注的隐忧是 **Issue 关闭率为 0**、积压 Bug #8682 悬置 11 天无修复方案，且多个长期 PR（30-45 天）集中在单一维护者手中。

---

## 二、版本发布

今日 GitHub Releases **无新版本发布**。但需注意：PR [#8858](https://redirect.github.com/CopilotKit/CopilotKit/pull/8858) 显示 2.0 starters 已升级至 `2.0.0-rc.80`，这是首个 agent 默认输出 A2UI Express 的 rc 版本（对应 [#8856](https://redirect.github.com/CopilotKit/CopilotKit/pull/8856) 的破坏性变更）。正在使用 rc 线的用户请留意迁移事项（见下节）。

---

## 三、项目进展

今日完成关闭的 4 个 PR 构成一条清晰的 **A2UI Express 纵深推进线**：

1. **[#8856](https://redirect.github.com/CopilotKit/CopilotKit/pull/8856) — feat(runtime)!: A2UI Express 成为 `a2uiFromCatalog` 默认格式**（⚠️ 破坏性变更）
   不指定 `format` 时，agent 现默认输出 A2UI Express 而非 A2UI JSON；`render_ui` 接收 Express 程序，由 runtime 编译为 A2UI 1.0，客户端仍收到相同的 Standard UI 文档。**迁移注意**：需保留 A2UI 1.0 JSON 消息的用户应显式设置 `a2uiFromCatalog({ inferenceFormat: "json" })`。

2. **[#8857](https://redirect.github.com/CopilotKit/CopilotKit/pull/8857) — Generative UI Markdown 模式文档围绕 Express 重写**，新增"保留 A2UI JSON blocks"章节说明回退选项，与 #8856 的行为切换保持文档同步。

3. **[#8858](https://redirect.github.com/CopilotKit/CopilotKit/pull/8858) — 8 个 2.0 starters 升级至 rc.80**，parity check 跟踪的 cloudflare-agents starter 的 `render_ui` 录制结果更新为 Express 程序。

4. **[#8841](https://redirect.github.com/CopilotKit/CopilotKit/pull/8841) — A2UI Playground 头部新增 Canvas demo 入口**，与进行中的 [#8388](https://redirect.github.com/CopilotKit/CopilotKit/pull/8388)（playground 部署至 open.bot/a2ui）形成配套引流策略。

同时，今日新开 6 个待合并 PR 中有 4 个直接对应昨日 Bug（详见第五节），显示项目处于"**当日反馈、当日修复**"的节奏。整体上，2.0.0 主线（WIP PR [#8185](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185)）的收尾与 A2UI 生态整合正同步推进。

---

## 四、社区热点

| 热度 | 条目 | 讨论情况 | 核心诉求 |
|---|---|---|---|
| 🔥🔥🔥 | [#8682](https://redirect.github.com/CopilotKit/CopilotKit/issues/8682) Go runtime 缺失 `Access-Control-Allow-Credentials` | 3 条评论，12-17 仍有更新，悬置 11 天 | 用户感谢 #6967 引入的原生 Go runtime，但跨域 `credentials="include"` 场景被完全阻断，希望 CORS 响应头补全 |
| 🔥🔥 | [#8825](https://redirect.github.com/CopilotKit/CopilotKit/issues/8825) Angular 2.0 RC 生产环境启动后注册 agent 抛错 | 2 条评论，12-17 更新 | 企业级懒加载场景（agent URL 来自启动时加载的配置文件）受阻；且 dev 仅警告、prod 直接抛错的行为不一致加剧排查难度 |
| 🔥 | [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) / [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) 7-PR 文档重构栈 | 12-17 持续活跃 | 搜索质量、框架专属 quickstart 等大规模文档治理 |

值得注意：#8825 由 **manfredsteyer**（Angular 社区知名作者/讲师）提交，属于意见领袖级反馈，其"延迟注册 agent"诉求代表 Angular 企业用户的真实部署模式，大概率会被优先处理（fix PR 已出现，见下节）。

---

## 五、Bug 与稳定性

今日 8 条 Issue 中 6 条为 Bug，按严重程度排列：

| 严重度 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| **P1** | [#8825](https://redirect.github.com/CopilotKit/CopilotKit/issues/8825) Angular 2.0 RC 生产环境注册 agent 时抛 `Missing required prop` | OPEN | ✅ [#8855](https://redirect.github.com/CopilotKit/CopilotKit/pull/8855)（空 agents record 不抛错）已提交 |
| **P1** | [#8682](https://redirect.github.com/CopilotKit/CopilotKit/issues/8682) Go runtime 跨域 credentials 头缺失 | OPEN（11 天） | ❌ **无修复 PR，需维护者关注** |
| **P2** | [#8847](https://redirect.github.com/CopilotKit/CopilotKit/issues/8847) Provider 复用 tool-call id 时 toolName 被错误覆盖（静默数据损坏） | OPEN | ✅ [#8848](https://redirect.github.com/CopilotKit/CopilotKit/pull/8848)（从最近前置 call 解析）已提交 |
| **P2** | [#8862](https://redirect.github.com/CopilotKit/CopilotKit/issues/8862) Angular chat 重复渲染消息与工具卡片（React/Svelte 已处理同 id 去重，Angular 未跟进） | OPEN（今日新报） | ❌ 暂无 |
| **P3** | [#8854](https://redirect.github.com/CopilotKit/CopilotKit/issues/8854) `jsonSchemaToActionParameters` 遇到无 `items` 的数组 schema 崩溃（MCP 外部 schema 常见合法写法） | OPEN | ✅ [#8859](https://redirect.github.com/CopilotKit/CopilotKit/pull/8859)（降级处理而非崩溃）已提交 |
| **P3** | [#8850](https://redirect.github.com/CopilotKit/CopilotKit/issues/8850) langgraph-js starter 动态 A2UI 在 Gemini 下失败且**误报成功** | OPEN | ✅ [#8853](https://redirect.github.com/CopilotKit/CopilotKit/pull/8853)（报告者为 issue 作者本人）已提交 |

**模式判断**：4/6 的 Bug 当天即有修复 PR，闭环速度快；但 #8682 与 #8862 暂无响应路径，且两者共同指向 **Angular / Go runtime 相对 React / Node 的一线差距**——多框架多运行时的一致性是当前稳定性主战场。

---

## 六、功能请求与路线图信号

本期数据中无显式 feature request Issue，但 PR 与 Issue 走向透露出明确的路线图信号：

1. **A2UI 生态战略加码**（高确定性，已落地）：#8856 默认化 + #8857 文档 + #8858 starters 表明 A2UI Express 是 2.0 的核心卖点方向。
2. **流量承接基础设施**（可能纳入下一版本）：[#8388](https://redirect.github.com/CopilotKit/CopilotKit/pull/8388) 将 A2UI playground 部署至 open.bot/a2ui，承接 Google A2UI 发布带来的 `go.copilotkit.ai/a2ui-playground` 跳转流量。
3. **框架平权**（信号明确）：#8862（Angular 渲染去重）、[#8793](https://redirect.github.com/CopilotKit/CopilotKit/pull/8793)（Svelte 样式隔离）与 #8486 的 per-framework quickstarts 共同表明 Vue/Angular/Svelte/RN 与 React 的体验对齐是 2.0 发布前的硬性目标。
4. **文档大重构**（发布前置条件）：以 [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) 为底的 7-PR 栈（搜索→SEO→Ask AI 加固→agent markdown→内容×3）+ 今日的 [#8860](https://redirect.github.com/CopilotKit/CopilotKit/pull/8860)、[#8861](https://redirect.github.com/CopilotKit/CopilotKit/pull/8861) 两个文档修正 PR，显示 2.0 正式版前的文档整备在密集进行。
5. **原生 runtime 硬化**（待排期）：#8682 暴露的 Go runtime CORS/credentials 配置缺口，随原生 runtime 采纳量上升可能成为下一迭代议题。

---

## 七、用户反馈摘要

- **Angular 企业用户**（[manfredsteyer](https://redirect.github.com/CopilotKit/CopilotKit/issues/8825)）：真实痛点是**启动后才能确定 agent URL 的懒加载部署模式**；prod 抛错 / dev 仅警告的不一致被单独点名，说明用户在生产验证阶段踩坑。
- **多运行时重度用户**（abhiramshaji-cyber，同时提交 [#8682](https://redirect.github.com/CopilotKit/CopilotKit/issues/8682) 与 [#8862](https://redirect.github.com/CopilotKit/CopilotKit/issues/8862)）：跨 Go runtime + Angular 前端组合使用，明确对比"React 和 Svelte 处理得很好"，期待**框架间行为一致性**而非单点修复。
- **MCP / 非 OpenAI 提供商用户**（amazon-yu，提交 [#8854](https://redirect.github.com/CopilotKit/CopilotKit/issues/8854)、[#8847](https://redirect.github.com/CopilotKit/CopilotKit/issues/8847)）：暴露了 schema/消息转换层对**合法但非典型的外部输入**（省略 items、复用 call id）的健壮性缺口——这类问题在其他 provider 生态中会静默出错，值得系统性审视。
- **文档治理关注者**（MicroMilo，提交 #8851/#8852）：两份设计契约（PRODUCT.md 与 DESIGN.md）对同一规则给出相反指令，反映贡献者需要**单一事实来源**。
- **正面信号**：本期 Issue 报告质量普遍很高（均附复现步骤与版本定位），且 kokoro-ele 在报 [#8850](https://redirect.github.com/CopilotKit/CopilotKit/issues/8850) 的同时自行提交 [#8853](https://redirect.github.com/CopilotKit/CopilotKit/pull/8853) 修复，社区共创氛围浓厚。

---

## 八、待处理积压

**Issue 侧（最高优先）：**
- [#8682](https://redirect.github.com/CopilotKit/CopilotKit/issues/8682)（12-07 报告，**11 天**，3 评论，昨日仍活跃）：唯一无修复路径的活跃 Bug，且是今日讨论最多条目，建议维护者尽快认领或说明排期。

**PR 侧（30 天以上待审查）：**
- [#8195](https://redirect.github.com/CopilotKit/CopilotKit/pull/8195)（44 天，fix(core): StateManager per-run 状态滞后与幽灵 key）——核心状态管理修复，影响面大。
- [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)（38 天，Python quickstart 补全 + fail-closed 安全示例）——涉及安全最佳实践展示。
- [#8388](https://redirect.github.com/CopilotKit/CopilotKit/pull/8388)（35 天，A2UI playground 上线 open.bot/a2ui）——有流量承接时效性。
- [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)（31 天）**为 7-PR 文档栈的底部，其合并将解锁整栈后续 PR 的预览与审查**，是当前文档线的关键阻塞点。
- [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456)（31 天，Vue subagent 示例）。

**结构性风险提示**：[#8185](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185)（2.0.0）与 [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483)（docs stack 预览）为有意保持 open 的策略性 PR，不算积压；但 #8185/#8309/#8432/#8486/#8456 均由同一维护者提交，**单点带宽风险**与 2.0.0 收尾进度直接相关，建议社区协助分担文档栈审查。

---

*数据来源：GitHub（Issues/PR/Releases），统计窗口为 2026-12-17 至 2026-12-18。链接均指向 github.com/CopilotKit/CopilotKit。*

</details>

---
*本日报由 [agents-radar](https://github.com/linqinghao/agents-radar) 自动生成。*