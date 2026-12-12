# Generative UI Ecosystem Digest 2026-12-12

> Issues: 44 | PRs: 196 | Projects covered: 4 | Generated: 2026-12-12 14:05 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report — Generative UI Ecosystem
**Date: 2026-12-12 | Projects: a2ui, OpenUI, json-render, CopilotKit**

---

## 1. Ecosystem Overview

The generative UI space has clearly moved past its experimental phase into a hardening-and-consolidation stage: all four projects spent today on security, streaming reliability, migration polish, and SDK maturity rather than greenfield features. Activity is heavily uneven — CopilotKit (127 PRs updated) and a2ui (50 PRs, 3 same-day releases) operate at an order of magnitude above json-render (14 PRs) and OpenUI (8 total items), but smaller projects show proportionally strong community contribution. Three cross-cutting forces dominate: **token efficiency of generation formats** (json-render's call-tree overhaul and ~60% token cuts; a2ui's Express/decision formats), **treating model output as untrusted input** (URL sanitization waves in both a2ui and json-render), and **deep integration with agent protocols** (MCP, A2A, AG-UI, Chat SDK). Notably, the ecosystem has begun interoperating with itself — CopilotKit maintains an A2UI playground (#8780) — an early signal of standardization pressure.

---

## 2. Activity Comparison

| Project | Issues updated (24h) | Issues closed | PRs updated (24h) | PRs merged/closed | PRs open | Releases today |
|---|---|---|---|---|---|---|
| **a2ui** | 28 | 9 | 50 | 10 | 40 | **3** (agent-sdk 0.14.1, agent-experimental 0.2.0, adk 0.5.0 — all non-breaking) |
| **OpenUI** | 3 | 0 | 5 | 1 | 4 | 0 |
| **json-render** | 3 | 1 | 14 | 8 | 6 | 0 (8 merged PRs awaiting a version cut) |
| **CopilotKit** | 10 | 2 | 127 | 90 | 37 | 0 (bulk closure often precedes a release) |

**Caveats:** Counts reflect items *touched* in the 24h window. CopilotKit's 90 closures include bulk sweep of June–August stacked PRs (housekeeping, not all fresh work); merged vs. closed-unmerged is not distinguished in a2ui/CopilotKit feeds. a2ui is the only project with release velocity matching its fix velocity — same-day bug→fix→release cycles (#4757→#4758, #4675→0.14.1).

---

## 3. Shared Feature Directions

| Direction | Projects | Specific evidence |
|---|---|---|
| **Security hardening of generated content** | a2ui, json-render | a2ui: URL-policy PR stack #4113–#4120 (breaking, pending), XSS fix #2294, Markdown-injection concern #4714. json-render: `sanitizeUrl`/`isSafeUrl` on all URL props (#559), strict RFC 6902 grammar (#557), terminal URL/entity hardening (#571), numeric-prop upper limits (#574). |
| **Token-efficient generation formats** | json-render, a2ui | json-render: compact generation #438, positional props #439 (~60% token cut/element), braced call-tree default format #563–#566. a2ui: Express compact format maturation; experimental `DecisionBlock` inference (agent-experimental v0.2.0). |
| **Streaming / partial-render reliability** | a2ui, json-render (OpenUI partial) | a2ui: blank output until `root` (#4627), silent truncation on `max_tokens` (#4619). json-render: `partialSpec` streaming so iframes aren't blank (#561). OpenUI: adapter now surfaces `response.incomplete` events (#1936). |
| **Agent-protocol integration** | json-render, a2ui, CopilotKit | json-render: MCP elicitation bridge (#570), `render-image` for non-interactive MCP hosts (#568), Chat SDK 4.48 (#572). a2ui: A2A converters in adk v0.5.0. CopilotKit: AG-UI coverage (#7688), Claude Managed Agents tracking (#8635). |
| **Renderer surface expansion beyond web React** | All four | a2ui: AgnosticUI (Lit/Vue), LVGL/ESP32, Dart, Swift. json-render: 7 targets incl. ink/tui terminals. OpenUI: community Python/Textual terminal renderer (#1934). CopilotKit: Electron starter (#5540), React Native/Vue/Angular/Flutter. |
| **Memory/resource governance in long-running sessions** | CopilotKit, a2ui | CopilotKit: TTL=0 unbounded retention fixed (#8779), runaway lock-renewal fixed (#8775). a2ui: DataModel memory amplification (#2420, P1 open since August). |

---

## 4. Differentiation Analysis

- **a2ui — protocol/spec-first.** Versioned catalog schema (v1.0) with migration paths, four-language SDK matrix, renderer-state fallbacks, and a new "decision models" direction. Targets framework authors and teams wanting a standardized cross-platform UI interchange. Bet: become the *standard*, not a library.
- **OpenUI — lightweight application-layer library.** OpenUI Lang + headless React adapters tightly coupled to the OpenAI Responses API. Targets React app teams; strength is DX/testability; a Python terminal ecosystem is forming organically.
- **json-render — rendering infrastructure.** One core compiler unified across 7 framework renderers; research-grade generation-format evolution (RFC 6902 → braced call trees) with token cost as the design axis; deepest MCP/Chat SDK integration. Targets agent-tooling and chat-platform builders.
- **CopilotKit — full-stack application framework.** Runtime breadth: agent runs, threads, memory, HITL approvals, governance, Slack channels, document assembler, playgrounds, desktop starters. Targets product teams shipping copilots; notably a *consumer* of A2UI rather than a competing renderer spec.

**Core contrast:** json-render and a2ui compete on *rendering/interchange depth and format efficiency*; CopilotKit competes on *runtime breadth*; OpenUI competes on *integration simplicity*. a2ui's schema-validated protocol vs. json-render's compiler-centric approach represent the two viable architectures for multi-framework generative UI.

---

## 5. Community Momentum & Maturity

- **Throughput ranking:** CopilotKit > a2ui > json-render > OpenUI. **Release discipline ranking inverts for the top:** a2ui is the only project that shipped today, with fix-to-release latency measured in hours — the strongest operational maturity signal in the cohort.
- **Maturity stages:** CopilotKit is the most productized (docs re-architecture, showcases, governance tooling); a2ui is in classic post-1.0 hardening (migration complaints like blank quick-starts are a sign of real adoption growth); json-render is mid-stage, mid-flight on a high-risk format bet; OpenUI is earliest-stage with the healthiest contributor-to-codec ratio (3 of 5 PRs external).
- **Contributor funnel:** CopilotKit converted three first-time contributors into fix PRs within days of issue filing; OpenUI and json-render users supply root-cause analysis and working patches (#573, #1935, #1937). **Review bandwidth, not contribution, is the universal bottleneck** — a2ui's AgnosticUI PR has waited ~25 days; json-render's #563–#566 stack needs substantial review capacity.
- **Risk flags:** a2ui's second eval failure on main in four days (#4741); json-render's secret-leaking peer dependency is merged-fix-pending-release (#562); CopilotKit's only high-severity bug (send pre-emption race #6937) is 3 months old with no fix.

---

## 6. Trend Signals

1. **Model output is untrusted input.** URL scheme blocking, entity decoding, injection via Markdown, and resource-exhaustion guards are landing across projects — production-grade generative UI now requires sandboxed rendering by default.
2. **Generation format = cost lever.** ~60% output-token reductions and compact decision formats show token economics, not expressiveness, is the primary format design constraint. Cost *observability* (OpenUI #1078) completes the same requirement from the billing side.
3. **Streaming-first UX is table stakes.** Blank-screen-during-streaming complaints appear in three projects; partial rendering and truncation signals are differentiators for real-time agents.
4. **Generative UI is becoming an agent-protocol output modality** (MCP forms, A2A parts, AG-UI events) rather than a standalone library category — MCP elicitation and image-fallback rendering show non-interactive hosts are a first-class target.
5. **Surface expansion beyond the browser** — terminals (ink/tui/Textual), embedded (ESP32/LVGL), desktop (Electron), and mobile are all active fronts; cross-platform matrix breadth is now a competitive battleground.
6. **Early interop and standardization pressure:** CopilotKit hosting an A2UI playground suggests a2ui is emerging as the de facto interchange candidate.

**For developers selecting a foundation in Q4 2026:** choose a2ui for standards-based cross-platform interchange, json-render for MCP/chat infrastructure with maximal token efficiency, CopilotKit for end-to-end copilot applications, OpenUI for lightweight React + OpenAI Responses integration. Time adoption around pending breaking changes: json-render's format swap (#563–#566) and a2ui's URL security stack (#4113–#4120) both ship with migration costs, and json-render's merged-but-unreleased security fixes warrant waiting for the next version cut.

---
*Data basis: community digest summaries for 2026-12-12 covering 44 issues and 196 PR events across four repositories; closure figures do not distinguish merged vs. closed-unmerged where source feeds lacked that distinction.*

---

## Per-Project Reports

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui Project Digest — 2026-12-12

## 1. Today's Overview

a2ui shows **very high activity** for this date: 28 issues and 50 PRs updated in the last 24 hours (40 PRs still open, 10 merged/closed), plus 3 new Python SDK releases. The project is in an intense **post-v1.0 hardening phase** — much of today's work addresses v0.9→v1.0 migration rough edges (default protocol versions, Angular/React entry points, catalog schema correctness) and maturing the **Express inference format** (prompt behavior, streaming, truncation detection). Maintainer responsiveness is a standout: several bugs filed today (#4757, #4755) already have same-day fix PRs (#4758, #4756), and nearly every issue carries triage labels like `first-line-handled`. Project health appears strong, with a slight watch item in repeated eval failures on main.

## 2. Releases

Three Python releases shipped today:

- **[a2ui-agent-sdk v0.14.1](https://github.com/a2ui-project/a2ui/releases)** — Fixes the `ExpressPromptGenerator` prompt so models reply in plain text when no user interface is needed, rather than always being instructed to output A2UI Express. Resolves eval failure [#4675](https://redirect.github.com/a2ui-project/a2ui/issues/4675) via [#4692](https://redirect.github.com/a2ui-project/a2ui/pull/4692). This is a behavioral prompt fix — agents built on Express should produce cleaner conversational replies.
- **[a2ui-agent-experimental v0.2.0](https://github.com/a2ui-project/a2ui/releases)** (minor) — Adds `a2ui.experimental.decision.format`, a catalog-agnostic inference format where the model emits a compact `DecisionBlock`, and `ComposedDecisionSynthesizer` converts it into A2UI v1.0 messages (CatalogPreset templates → direct catalog binding → fallback). Signals a new "decision models" direction; matching docs landed via [#4738](https://redirect.github.com/a2ui-project/a2ui/pull/4738).
- **[a2ui-adk v0.5.0](https://github.com/a2ui-project/a2ui/releases)** (minor) — Adds `assume_unknown_surfaces` to `a2a.A2uiPartConverter`/`A2uiEventConverter`, letting converters without a `RendererState` evaluate each conversion against a fresh assumed renderer state. Non-breaking, additive.

No breaking changes in today's releases.

## 3. Project Progress

**Merged/closed today:**
- [#4743](https://redirect.github.com/a2ui-project/a2ui/pull/4743) — v1.0 basic catalog `length()` schema now accepts arrays, fixing P1 bug [#4666](https://redirect.github.com/a2ui-project/a2ui/issues/4666) (broke multi-select `ChoicePicker`).
- [#4737](https://redirect.github.com/a2ui-project/a2ui/pull/4737) — Fixed `decision_playground` sample startup crash on Starlette 1.x.
- [#4738](https://redirect.github.com/a2ui-project/a2ui/pull/4738) — Added decision-models guide and Agent SDK extensions page, aligning docs with the experimental v0.2.0 release.

**Issues closed (9):** P1s [#4666](https://redirect.github.com/a2ui-project/a2ui/issues/4666) (catalog schema), [#4628](https://redirect.github.com/a2ui-project/a2ui/issues/4628) (DataModel.set partial mutations), [#4711](https://redirect.github.com/a2ui-project/a2ui/issues/4711) (accessibility fallback scoped to pre-1.0), plus eval failure #4675, XSS in sample [#2294](https://redirect.github.com/a2ui-project/a2ui/issues/2294), Express prompt gap [#4621](https://redirect.github.com/a2ui-project/a2ui/issues/4621), triage-bot fix [#4482](https://redirect.github.com/a2ui-project/a2ui/issues/4482), Dart ValidationConfig fix [#4688](https://redirect.github.com/a2ui-project/a2ui/issues/4688), and catalog drift [#4415](https://redirect.github.com/a2ui-project/a2ui/issues/4415).

**New PRs opened today (fast follow-up cycle):** [#4758](https://redirect.github.com/a2ui-project/a2ui/pull/4758) (React `view`-only entries), [#4756](https://redirect.github.com/a2ui-project/a2ui/pull/4756) (AngularWcHost mount-after-connect), [#4759](https://redirect.github.com/a2ui-project/a2ui/pull/4759) (presubmit/generated-dir coverage), [#4753](https://redirect.github.com/a2ui-project/a2ui/pull/4753) (foundation catalog schema standardization), [#4754](https://redirect.github.com/a2ui-project/a2ui/pull/4754), [#4752](https://redirect.github.com/a2ui-project/a2ui/pull/4752).

## 4. Community Hot Topics

- [#4272](https://redirect.github.com/a2ui-project/a2ui/pull/4272) — **AgnosticUI ecosystem PR** (Lit/React/Vue renderers for A2UI v1.0), open since Nov 17 and marked *needs review*. The most significant pending community contribution.
- [#4675](https://redirect.github.com/a2ui-project/a2ui/issues/4675) (7 comments, closed) — Eval failures on main drove today's agent-sdk 0.14.1 fix; a fresh occurrence is [#4741](https://redirect.github.com/a2ui-project/a2ui/issues/4741).
- [#4415](https://redirect.github.com/a2ui-project/a2ui/issues/4415) (7 comments, closed) — v0.9.1 catalog ID drift discussion.
- [#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627) (4 comments) — Express streamed answers render nothing until `root` is defined.
- [#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420) (4 comments) — DataModel memory amplification, open since August.
- Ecosystem growth: [a2ui-lvgl](https://redirect.github.com/a2ui-project/a2ui/pull/4664) (ESP32/LVGL renderer) and [refy-design](https://redirect.github.com/a2ui-project/a2ui/pull/4745) renderer PRs both pending.

**Underlying needs:** third-party authors want a low-friction path to publish catalogs/renderers (three ecosystem PRs awaiting review), while SDK users want deterministic, streaming-friendly Express behavior and accurate v1.0 docs.

## 5. Bugs & Stability

**P1 / High:**
1. [#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619) (open) — `parseResponse` gives no signal when an Express block is cut off (e.g. `max_tokens` stop). *No fix PR visible yet.*
2. [#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420) (open since 2026-08-27) — `DataModel` accepts unbounded list indices, amplifying serialized client state (potential memory-exhaustion vector). *No fix PR in this batch; related #4628 was fixed.*
3. [#4741](https://redirect.github.com/a2ui-project/a2ui/issues/4741) — **Evals failed on main** for commit `ef4cb3f`; needs triage. Second eval failure in four days — worth monitoring as a stability trend.

**Filed today, fix PRs already open:**
- [#4757](https://redirect.github.com/a2ui-project/a2ui/issues/4757) → fix [#4758](https://redirect.github.com/a2ui-project/a2ui/pull/4758): React entries with `view` but no `render` fail to type-check and render.
- [#4755](https://redirect.github.com/a2ui-project/a2ui/issues/4755) → fix [#4756](https://redirect.github.com/a2ui-project/a2ui/pull/4756): Angular web components render nothing inside `@a2ui/react`.

**Fixed today:** P1 [#4666](https://redirect.github.com/a2ui-project/a2ui/issues/4666) (catalog schema, fix #4743); P1 [#4628](https://redirect.github.com/a2ui-project/a2ui/issues/4628); P1 [#4711](https://redirect.github.com/a2ui-project/a2ui/issues/4711); XSS in sample [#2294](https://redirect.github.com/a2ui-project/a2ui/issues/2294).

**P2 cluster (v0.9 leftovers):** [#4704](https://redirect.github.com/a2ui-project/a2ui/issues/4704) (web_core defaults to v0.9), [#4697](https://redirect.github.com/a2ui-project/a2ui/issues/4697) (Dart capabilities default v0.9), [#4706](https://redirect.github.com/a2ui-project/a2ui/issues/4706) (Angular v1.0 entry rough edges).

## 6. Feature Requests & Roadmap Signals

- **Express streaming UX:** [#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627) (statement ordering so `root`-last answers stream visibly) — likely next agent-sdk prompt refinement, following the pattern of #4621 (closed) and today's 0.14.1 prompt fix.
- **Renderer error fidelity:** [#4623](https://redirect.github.com/a2ui-project/a2ui/issues/4623) with fix PR [#4671](https://redirect.github.com/a2ui-project/a2ui/pull/4671) (*needs review*) — preserving `A2uiRpcError` codes from renderer functions. Strong candidate for the next SDK patch.
- **Plain-text option for `Text`:** [#4714](https://redirect.github.com/a2ui-project/a2ui/issues/4714) — data-bound strings shouldn't be rendered as Markdown (injection/formatting hazard).
- **Decision models:** experimental v0.2.0 + docs guide suggest this is an active roadmap pillar; expect continued iteration toward stable.
- **URL security policy wave:** the stacked PR series [#4113](https://redirect.github.com/a2ui-project/a2ui/pull/4113)/[#4114](https://redirect.github.com/a2ui-project/a2ui/pull/4114)/[#4115](https://redirect.github.com/a2ui-project/a2ui/pull/4115) (breaking)/[#4116](https://redirect.github.com/a2ui-project/a2ui/pull/4116)/[#4120](https://redirect.github.com/a2ui-project/a2ui/pull/4120) has been open since Nov 10 — a major security architecture landing soon, with migration notes expected.
- **Example regeneration:** [#4644](https://redirect.github.com/a2ui-project/a2ui/pull/4644) + [#4183](https://redirect.github.com/a2ui-project/a2ui/issues/4183) point toward an LLM-assisted example refresh workflow.

## 7. User Feedback Summary

**Pain points:**
- **v1.0 migration friction is the dominant complaint:** quick-start instructions that render nothing ([#4699](https://redirect.github.com/a2ui-project/a2ui/issues/4699), [#4700](https://redirect.github.com/a2ui-project/a2ui/issues/4700)), v0.9 defaults in v1.0 code paths (#4704, #4697), and deprecated-but-required APIs (#4757). Users following READMEs literally get blank screens.
- **Express format behavior surprises:** docs claim Express doesn't stream while it does (#4698), truncated responses fail silently (#4619), and streamed output stays blank until `root` appears (#4627).
- **Security-conscious users** flag Markdown rendering of user-supplied data (#4714) and had reported an XSS in a sample (#2294, now fixed).

**Positive signals:** exceptionally fast triage and same-day fixes; a broad multi-language matrix (Python, TypeScript, Dart, Swift) kept in sync; growing third-party renderer ecosystem (AgnosticUI, LVGL for microcontrollers, refy-design) indicates real adoption beyond core maintainers.

## 8. Backlog Watch

- [#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420) — **P1 open since 2026-08-27** (~3.5 months), `needs-team-input`; the DataModel memory amplification issue deserves maintainer attention.
- [#4272](https://redirect.github.com/a2ui-project/a2ui/pull/4272) — AgnosticUI ecosystem PR *needs review* for ~25 days; review latency may discourage ecosystem contributors (compare #4664 and #4745 also pending).
- [#4113](https://redirect.github.com/a2ui-project/a2ui/pull/4113)–[#4120](https://redirect.github.com/a2ui-project/a2ui/pull/4120) — the five-PR URL-security stack, open since Nov 10, blocks dependent security work and includes a breaking change needing clear migration guidance.
- [#4183](https://redirect.github.com/a2ui-project/a2ui/issues/4183) — P1 examples-review umbrella (open since Nov 12); checklist partially advanced (skill PR #4644 open, first generated PR merged per notes).
- [#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619) / [#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627) / [#4623](https://redirect.github.com/a2ui-project/a2ui/issues/4623) — all P1/P2 `needs-team-input`; core Express-reliability items accumulating since Dec 5.
- [#4741](https://redirect.github.com/a2ui-project/a2ui/issues/4741) — fresh eval failure on main, untriaged; recommend checking whether it's a new regression or a flake before it ages.

---
*Data basis: 28 issues and 50 PRs updated in the 24h window ending 2026-12-12, 3 releases, as provided from github.com/a2ui-project/a2ui.*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI Project Digest — 2026-12-12

## 1. Today's Overview

Activity over the past 24 hours was moderate but healthy: 3 issues and 5 PRs were updated, with **4 new PRs opened today** and 1 PR reaching a closed state. No new release shipped, meaning today's fixes and features are accumulating toward a future version. A notable signal is the contributor mix — 3 of 5 PRs (#1935, #1936, #1937) come from external community members, while maintainer-side authorship (ankit-thesys) delivered the jsdom chart fix (#1938), indicating a healthy maintainer + community balance. Today's work clusters around three themes: **observability** (token usage exposure), **testability** (jsdom compatibility for chart components), and **Lang-layer correctness** (JSON round-trip and tool result extraction). The long-open August enhancement request #1078 finally receiving an implementation PR (#1936) is a positive backlog-clearing signal.

## 2. Project Progress

- **Closed today:** [PR #1804](https://redirect.github.com/thesysdev/openui/pull/1804) — `fix(lang-core): JSONSchemaDef.type accepts a type array`. Fixed a regression introduced in 1.2.0 where named union prop types (e.g., intelligent-ui-library's `Length`, `number | string`) are emitted as `"type": ["number", "string"]` and previously broke `JSONSchemaDef.type` parsing. Open 8 days (Dec 4 → Dec 12). *Note: data marks the PR CLOSED; merge vs. close-without-merge is not distinguished in the feed.*
- **Advanced toward completion (open):**
  - [PR #1936](https://redirect.github.com/thesysdev/openui/pull/1936) — `feat(react-headless): add onUsage callback to openAIResponsesAdapter`, implementing [Issue #1078](https://redirect.github.com/thesysdev/openui/issues/1078). Exposes raw `response.usage` on `response.completed`/`response.incomplete` events.
  - [PR #1938](https://redirect.github.com/thesysdev/openui/pull/1938) — `fix(charts): render in jsdom without matchMedia, ResizeObserver or canvas`, resolving [Issue #1767](https://redirect.github.com/thesysdev/openui/issues/1767). Guards three previously unguarded browser APIs (`window.matchMedia`, `ResizeObserver`, canvas usage).
  - [PR #1937](https://redirect.github.com/thesysdev/openui/pull/1937) — fixes `jsonToOpenUI` corrupting quoted object keys when output is re-parsed; closes [Issue #1820](https://redirect.github.com/thesysdev/openui/issues/1820).
  - [PR #1935](https://redirect.github.com/thesysdev/openui/pull/1935) — fixes `extractToolResult` returning null for image/audio/resource tool results and joining text blocks without a separator; closes [Issue #1866](https://redirect.github.com/thesysdev/openui/issues/1866).

## 3. Community Hot Topics

| Item | Engagement | Topic |
|---|---|---|
| [Issue #1078](https://redirect.github.com/thesysdev/openui/issues/1078) | 3 comments, open since Aug 26 | Expose token usage from `openAIResponsesAdapter` |
| [Issue #1767](https://redirect.github.com/thesysdev/openui/issues/1767) | 1 comment, open 12 days | Chart components crash in jsdom |
| [Issue #1934](https://redirect.github.com/thesysdev/openui/issues/1934) | 0 comments, new (Dec 11) | List OpenUI Textual as community Python terminal renderer |

**Underlying needs:**
- **#1078** (most-discussed) reflects a production-cost concern: teams running OpenUI-powered agents cannot see token consumption through the standard adapter, forcing custom adapters just for billing/monitoring. The reactivation today (issue updated Dec 12 after an August creation) coincides with PR #1936, showing demand converting into code.
- **#1767** surfaces a developer-experience pain: misleading "Maximum update depth exceeded" errors in unit tests mask missing browser API stubs, wasting debugging time for anyone testing `@openuidev/react-components` charts in Vitest/Jest.
- **#1934** signals ecosystem expansion interest — a pure-Python Textual-based renderer for streamed OpenUI Lang (terminal dashboards, charts, tables, forms), targeting Python agents and Textual apps. The author is offering a docs PR, the lowest-friction form of contribution.

## 4. Bugs & Stability (ranked by severity)

1. **HIGH — jsdom chart crashes:** [Issue #1767](https://redirect.github.com/thesysdev/openui/issues/1767): `usePrintContext()` calls `window.matchMedia` unguarded on every mount, crashing all chart components (PieChart, donut, etc.) in jsdom with a misleading "Maximum update depth exceeded" error. Blocks CI/unit testing broadly. **Fix exists:** [PR #1938](https://redirect.github.com/thesysdev/openui/pull/1938) (open, opened today by maintainer).
2. **HIGH — data corruption:** [Issue #1820](https://redirect.github.com/thesysdev/openui/issues/1820): `jsonToOpenUI` corrupts quoted object keys when its output is parsed again — a silent correctness bug that can produce broken rendering downstream. **Fix exists:** [PR #1937](https://redirect.github.com/thesysdev/openui/pull/1937) (open, community).
3. **MEDIUM-HIGH — multimodal tool result loss:** [Issue #1866](https://redirect.github.com/thesysdev/openui/issues/1866): `extractToolResult` returns null for image/audio/resource tool results and concatenates text blocks without a separator, degrading agent tool output handling. **Fix exists:** [PR #1935](https://redirect.github.com/thesysdev/openui/pull/1935) (open, community).
4. **RESOLVED (pending release) — schema regression:** `JSONSchemaDef.type` rejected type arrays, a regression since 1.2.0 affecting libraries like intelligent-ui-library; [PR #1804](https://redirect.github.com/thesysdev/openui/pull/1804) closed today.

No crashes/regressions were newly *reported* today beyond the docs/integration request (#1934); today's bug activity is fix-side, which is a healthy pattern.

## 5. Feature Requests & Roadmap Signals

- **Token usage observability** ([#1078](https://redirect.github.com/thesysdev/openui/issues/1078) → [PR #1936](https://redirect.github.com/thesysdev/openui/pull/1936)): With an implementation PR already open, this is the strongest candidate for the next release. Expect more observability hooks (cost/stream metrics) as a theme.
- **Python/terminal ecosystem** ([#1934](https://redirect.github.com/thesysdev/openui/issues/1934)): A community listing for a pure-Python Textual renderer suggests OpenUI is being adopted beyond the React runtime. A docs-only merge is low-risk and likely to be accepted quickly.
- **Prediction for next version:** Given no release today and a cluster of open fix/feature PRs (#1935, #1936, #1937, #1938) plus the closed #1804, the next release is likely a patch/minor version bundling: `onUsage` callback, jsdom-safe charts, Lang-core JSON/tool-result fixes, and the schema type-array fix. Breaking-change risk appears low.

## 6. User Feedback Summary

- **Pain points:** (1) No visibility into token spend via the standard OpenAI Responses adapter, blocking cost monitoring in production agents (#1078); (2) unit-testing friction — charts require manual stubbing of browser APIs with misleading failure modes (#1767); (3) silent JSON round-trip corruption (#1820); (4) loss of image/audio tool results in multimodal agent flows (#1866).
- **Use cases observed:** production agent cost tracking; Vitest/Jest + React Testing Library unit tests for chart components; Python agents/Textual apps rendering streamed OpenUI Lang as terminal dashboards (#1934).
- **Sentiment:** Constructive and engaged. Users are filing detailed, well-reproduced reports and, notably, submitting their own fix PRs (mr-codastic authored two in one day) and offering docs contributions. This is a strong satisfaction/health signal — friction is being met with contribution rather than churn.

## 7. Backlog Watch

- [Issue #1078](https://redirect.github.com/thesysdev/openui/issues/1078): Open **~108 days** (created 2026-08-26) before receiving implementation PR #1936 today. The fix is welcome, but the long wait for a widely-useful observability feature suggests triage capacity may lag demand.
- [Issue #1820](https://redirect.github.com/thesysdev/openui/issues/1820) and [Issue #1866](https://redirect.github.com/thesysdev/openui/issues/1866): Older upstream issues whose community fix PRs ([#1937](https://redirect.github.com/thesysdev/openui/pull/1937), [#1935](https://redirect.github.com/thesysdev/openui/pull/1935)) now await maintainer review.
- **Review queue is the main maintainer workload:** 4 open PRs (#1935, #1936, #1937, #1938) — timely review will keep today's community momentum from stalling.
- [Issue #1934](https://redirect.github.com/thesysdev/openui/issues/1934): New integration request (0 comments) — a quick maintainer reply on the docs PR offer would be a low-cost goodwill win.

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render Project Digest — 2026-12-12

**Repo:** [vercel-labs/json-render](https://github.com/vercel-labs/json-render)

---

## 1. Today's Overview

json-render is having a high-throughput, code-heavy day: 14 PRs were touched in the last 24 hours with **8 closed** (versus 6 still open), while only 3 issues saw activity (2 open, 1 closed). The day's work clusters into four themes — a major **generation-format overhaul** (braced call-tree streaming to replace default RFC 6902 JSONL output, PRs #563–#566), **security hardening** (#557, #559, #571), **Chat SDK / MCP integration expansion** (#561, #568, #570, #572), and the landing of the long-running **Compact JSON generation** stack (#438, #439). Notably, no release was cut today despite the volume of merged work, meaning a substantial version bump is queued. Contributor breadth is a health positive: at least five distinct authors (lahfir, Railly, ctate, ARK3r) plus two external issue reporters engaged today.

---

## 2. Releases

No new releases were published today. All closed/merged work (security fixes, Chat SDK 4.48 integration, MCP image rendering, Compact generation) is pending a version cut — see §6 for predicted contents.

---

## 3. Project Progress

**Closed/merged PRs today (8):**

- **Security fixes:**
  - [#557](https://redirect.github.com/vercel-labs/json-render/pull/557) — Enforced strict RFC 6902 array index grammar in path helpers (`getByPath`/`setByPath`/`addByPath`/`removeByPath`), rejecting malformed tokens like `"1foo"`, `"01"`, `"1.5"`, `"-1"`. Closes [issue #326](https://redirect.github.com/vercel-labs/json-render/issues/326).
  - [#559](https://redirect.github.com/vercel-labs/json-render/pull/559) — Added `sanitizeUrl`/`isSafeUrl` to core and applied them to every URL prop in component packages, blocking `javascript:` and `data:` schemes by default (http, https, mailto, tel, relative allowed; extra schemes opt-in).
- **Chat SDK:**
  - [#572](https://redirect.github.com/vercel-labs/json-render/pull/572) — Upgraded `@json-render/chat` and `examples/chat-sdk` from Chat SDK 4.43 to **4.48**, adding data-card → Spec conversion, workflow approvals, and Slack `visibleTo` support.
  - [#570](https://redirect.github.com/vercel-labs/json-render/pull/570) — New `@json-render/chat/mcp` elicitation bridge: MCP v2 `form`/`url` elicitation requests now render as native Chat SDK modals/cards with schema-driven validation.
- **MCP:**
  - [#568](https://redirect.github.com/vercel-labs/json-render/pull/568) — New `render-image` tool (PNG/SVG output, `ui`/`image`/`ui+image` modes, dimension/node limits) for MCP hosts that can't run interactive UIs.
  - [#561](https://redirect.github.com/vercel-labs/json-render/pull/561) — `useJsonRenderApp` now streams `partialSpec`/`streaming` from `tool-input-partial` notifications, so iframes no longer sit blank during host-side tool streaming.
- **Generation stack (long-running, finally landed):**
  - [#438](https://redirect.github.com/vercel-labs/json-render/pull/438) — Compact JSON generation with incremental compilation and a playground mode (open since Oct 27).
  - [#439](https://redirect.github.com/vercel-labs/json-render/pull/439) — Positional JSON props (tuples with schema-declared order), cutting output tokens by **~60% per element** vs. #438.

**Still open but actively progressing:** the four-PR braced call-tree stack — [#563](https://redirect.github.com/vercel-labs/json-render/pull/563) (core format swap), [#564](https://redirect.github.com/vercel-labs/json-render/pull/564) (unify 7 duplicated JSONL patch loops across react/vue/solid/svelte/react-native/ink/tui on a single core compiler), [#565](https://redirect.github.com/vercel-labs/json-render/pull/565) (route catalog transforms), [#566](https://redirect.github.com/vercel-labs/json-render/pull/566) (docs).

---

## 4. Community Hot Topics

Comment/reaction volume is low across the board (max 1 comment, 0 reactions), so "hot" today is measured by significance:

- **[#562](https://redirect.github.com/vercel-labs/json-render/issues/562)** (1 comment, open since 12-10) — the most-discussed item. The `@json-render/tui` peer range `tui ^0.2.1` on `main` transitively installs a tui version that leaks `agent: "secret"` text into `snapshot.screen`; masking landed in tui 0.3.0 but the peer range blocks it. **Underlying need:** npm users can't escape a secret-leaking dependency without overrides; they want the peer range bumped and released.
- **[#573](https://redirect.github.com/vercel-labs/json-render/issues/573)** (filed today, 0 comments) — scriptc 0.5.2 compatibility. The reporter didn't just file a bug; they diagnosed three failing spots in `src/machine.ts` (e.g., `Promise.race` over mixed `IteratorResult` types) plus a zod issue and supplied working fixes. **Underlying need:** scriptc-runtime users want the advertised `scriptc` export condition to actually work on current toolchain versions.
- **[#563](https://redirect.github.com/vercel-labs/json-render/pull/563)** + sibling PRs — zero comments but the highest-impact open work: a full default generation-format change (RFC 6902 patch envelopes → braced call tree) aimed at eliminating wasted output tokens, manual element IDs, and repeated prop keys.

---

## 5. Bugs & Stability

Ranked by severity:

1. **HIGH — Secret leakage via peer dependency pin** · [#562](https://redirect.github.com/vercel-labs/json-render/issues/562) (OPEN): npm installs of `@json-render/tui` 0.24.0 resolve a tui version whose `snapshot.screen` exposes `agent: "secret"` text. **No fix PR exists yet** — the remedy appears to be a peer-range bump to `^0.3.0` plus a release.
2. **MEDIUM-HIGH — Build/runtime failure under scriptc 0.5.2** · [#573](https://redirect.github.com/vercel-labs/json-render/issues/573) (OPEN, filed today): `@json-render/tui`'s `scriptc` export condition fails to build/run with three identified code issues plus zod. **No fix PR yet**, but the issue contains two validated workarounds/fixes from the reporter.
3. **RESOLVED — Malformed RFC 6902 array indexes** · [#326](https://redirect.github.com/vercel-labs/json-render/issues/326) (CLOSED today): `"/items/01"` silently writing index 1, `"/items/-1"` addressing non-index properties, etc. Fixed by merged [PR #557](https://redirect.github.com/vercel-labs/json-render/pull/557). Note: stricter validation may **reject paths that previously "worked"** — a potential behavioral regression for sloppy callers.
4. **RESOLVED — Unsafe URL props** · [#559](https://redirect.github.com/vercel-labs/json-render/pull/559) (merged): `javascript:`/`data:` URLs in component props are now rejected. Integrators relying on custom schemes must explicitly allowlist them.

---

## 6. Feature Requests & Roadmap Signals

Signals from today's merged and open work:

- **Braced call-tree as the default generation format** ([#563](https://redirect.github.com/vercel-labs/json-render/pull/563)) — the clearest roadmap signal: the project is systematically migrating away from RFC 6902 JSONL as model output (core + routes + docs + renderer unification via #564–#566). This is a **breaking behavioral change** for anyone parsing raw streams; expect it in the next minor/major version, not a patch.
- **Token-efficiency as a persistent priority** — #439's ~60% output-token reduction and #563's elimination of patch envelopes show a sustained push toward cheaper generation.
- **Ecosystem guardrails** — [#574](https://redirect.github.com/vercel-labs/json-render/pull/574) (open, filed today by ARK3r) codifies review checks for community packages (peer dep placement, styling from declared deps, **upper limits on numeric props** so malformed specs can't request unbounded values). Expect maintainer-enforced contribution standards soon.
- **Predicted next release contents** (all merged today, unreleased): RFC 6902 path strictness (#557), URL sanitization (#559), Chat SDK 4.48 support (#572), MCP elicitation bridge (#570), `render-image` tool (#568), partial tool-input streaming (#561), and Compact/positional generation (#438/#439). The open terminal-URL hardening [#571](https://redirect.github.com/vercel-labs/json-render/pull/571) may also ride along.

---

## 7. User Feedback Summary

- **Pain points:**
  - Dependency hygiene: the tui peer-range pin (#562) forcing a secret-leaking transitive dependency is the sharpest complaint — users feel exposed by a one-line fix that hasn't shipped.
  - Toolchain compatibility: scriptc 0.5.2 users are blocked from the advertised `scriptc` export condition (#573).
  - Latency on large contributions: #438/#439 waited ~6.5 weeks from creation to close, and issue #326 waited ~3.7 months — ambitious features and edge-case issues move slowly through review.
- **Positives:** issue quality is high (reproduction snippets, root-cause analysis, self-supplied fixes in #573 and #562), and external contributors are building real integrations rather than just reporting.
- **Observed use cases:** AI-generated UIs streamed to React/Vue/Solid/Svelte/React Native/ink/tui renderers; MCP hosts rendering specs as images (#568) or interactive iframes (#561); Chat SDK bots acting as MCP hosts with native elicitation modals (#570); terminal link rendering (#571). The project is functioning as infrastructure across the AI-agent tooling stack, not just a UI library.

---

## 8. Backlog Watch

Items needing maintainer attention, in priority order:

1. **[#562](https://redirect.github.com/vercel-labs/json-render/issues/562)** — open since 12-10 with only 1 comment. Security-impacting; a peer-range bump + release would close it quickly. Aging into day 3.
2. **[#571](https://redirect.github.com/vercel-labs/json-render/pull/571)** — open since 12-11, **zero comments**. A security hardening PR (prototype-safe entity decoding via `Object.hasOwn`, `sanitizeTerminalUrl` stripping C0/C1 controls for ink/tui links) sitting unreviewed.
3. **[#573](https://redirect.github.com/vercel-labs/json-render/issues/573)** — filed today, unanswered; reporter supplied fixes, so triage should be fast.
4. **The #563–#566 four-PR stack** — a coordinated, high-risk refactor (default format change + deduplicating 7 hand-rolled streaming loops) that will need substantial review capacity; a review bottleneck here would stall the entire next-generation roadmap.
5. **[#574](https://redirect.github.com/vercel-labs/json-render/pull/574)** — documentation/governance PR from a new contributor (ARK3r), filed today; low-cost merge that signals community-inclusion priorities.
6. **Historical watch:** the ~113-day lifetime of issue #326 before today's fix suggests spec-correctness edge cases can linger; several similar grammar/validation reports may exist unfiled.

---

**Health snapshot:** 🟢 Active and healthy. Strong merge velocity (8 PRs/day), diverse contributors, clear strategic direction (token-efficient generation, security hardening, MCP/Chat-SDK ecosystem depth). Main risks: release cadence lagging merge cadence (security fixes are merged but unreleased, and #562 remains live for npm users until a version ships), and review bandwidth for the large open #563–#566 stack.

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit Project Digest — 2026-12-12

## 1. Today's Overview

CopilotKit is experiencing **very high PR throughput** today: 127 PRs were updated in the last 24 hours, of which 90 were merged/closed and 37 remain open, while issue activity stayed modest (10 issues updated: 8 open, 2 closed). No new version was published. The day's defining pattern is a **community-driven sweep of the "good first issue" backlog** — three separate contributors (usman-khan-dev, clean99, Pratyaksha37) each opened fix PRs for validation/edge-case bugs filed back in early October. In parallel, maintainer tylerslaton continues pushing a large stacked documentation overhaul, and a batch of long-open feature PRs (June–August vintage) closed in bulk. Overall health: **active, community-engaged, and correctness-focused**, with attention currently weighted toward docs and hardening rather than new features.

## 2. Releases

No new releases were published today (latest release list is empty). Given the unusually large merge/close volume (90 PRs in 24h), this batch closure pattern often precedes a release cut, but nothing is tagged yet — worth monitoring over the next few days.

## 3. Project Progress

**Closed/merged in the reporting window** (note: data does not distinguish merged vs. closed; several June–August PRs by jerelvelarde closed in a bulk sweep, which may be stacked-work landing or housekeeping):

- [#5540](https://redirect.github.com/CopilotKit/CopilotKit/pull/5540) — **Electron platform starter** (`examples/v2/electron`), a local-first desktop AI assistant foundation.
- [#5377](https://redirect.github.com/CopilotKit/CopilotKit/pull/5377) — **Open Generative UI document assembler** with design system and import maps (react-core v2).
- [#6637](https://redirect.github.com/CopilotKit/CopilotKit/pull/6637) — **Cloudplot showcase** migrated to V2 with HITL approval flow.
- [#6635](https://redirect.github.com/CopilotKit/CopilotKit/pull/6635) — Generative UI Playground made **Railway-deployable** with a runtime regression test.
- [#5721](https://redirect.github.com/CopilotKit/CopilotKit/pull/5721) — **Governance-feed / execution-tree side panel** for the OpenBox-governed showcase.
- [#6770](https://redirect.github.com/CopilotKit/CopilotKit/pull/6770) — Channels: application author on managed inbound turns (SDK half, paired with [Intelligence#1064](https://redirect.github.com/CopilotKit/Intelligence/pull/1064)).
- [#6970](https://redirect.github.com/CopilotKit/CopilotKit/pull/6970) — Slack Channel skill no longer vouches for a broken SDK version pair.
- [#8760](https://redirect.github.com/CopilotKit/CopilotKit/pull/8760) — CI cost optimization: skip Vercel builds of unaffected v1 demos via Nx.

**New PRs opened today** (community fixes): [#8779](https://redirect.github.com/CopilotKit/CopilotKit/pull/8779) (TTL=0 fix), [#8778](https://redirect.github.com/CopilotKit/CopilotKit/pull/8778) (showcase probe status preservation), [#8780](https://redirect.github.com/CopilotKit/CopilotKit/pull/8780) (A2UI playground scroll fix). Yesterday: [#8777](https://redirect.github.com/CopilotKit/CopilotKit/pull/8777), [#8776](https://redirect.github.com/CopilotKit/CopilotKit/pull/8776), [#8775](https://redirect.github.com/CopilotKit/CopilotKit/pull/8775).

**Issues closed**: [#7688](https://redirect.github.com/CopilotKit/CopilotKit/issues/7688) (send-after-replay guard coverage) and [#7823](https://redirect.github.com/CopilotKit/CopilotKit/issues/7823) (docs progress bar).

## 4. Community Hot Topics

Discussion depth is low (1–2 comments, zero 👍 across all items) but **velocity is high** — the heat is in the code, not the comments:

- [#7638](https://redirect.github.com/CopilotKit/CopilotKit/issues/7638) (2 comments) — MemoryStore TTL semantics; received a same-day fix in [#8779](https://redirect.github.com/CopilotKit/CopilotKit/pull/8779).
- [#6937](https://redirect.github.com/CopilotKit/CopilotKit/issues/6937) (2 comments) — run pre-emption race; still unresolved after 3 months.
- [#7688](https://redirect.github.com/CopilotKit/CopilotKit/issues/7688) (2 comments, closed) — AG-UI HttpAgent coverage gap in the replay guard.
- [#8635](https://redirect.github.com/CopilotKit/CopilotKit/issues/8635) (2 comments) — Claude Managed Agents starter upgrade tracking.

**Underlying pattern:** contributor aniruddhaadak80 filed 6 of the 8 open issues in a single burst (Oct 4–5), all small, reproducible validation bugs — and three have now attracted fixes from three distinct new contributors. This is an unusually effective good-first-issue funnel. Separately, tylerslaton's docs stack ([#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432), [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456), [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486), [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483), [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)) dominates the open-PR queue. Community needs: **input-validation hardening, cross-framework consistency, and docs quality**.

## 5. Bugs & Stability

| Rank | Issue | Severity | Fix Status |
|---|---|---|---|
| 1 | [#6937](https://redirect.github.com/CopilotKit/CopilotKit/issues/6937) — Second send pre-empts an in-flight run during `await onInitialize`; serialization guards fail open | **High** (race condition, message-integrity risk) | ⚠️ No fix PR visible |
| 2 | [#8034](https://redirect.github.com/CopilotKit/CopilotKit/issues/8034) — Restored threads surface "Forwarded to client" placeholder instead of the canonical tool result | Medium | Fix open since Oct 29: [#8075](https://redirect.github.com/CopilotKit/CopilotKit/pull/8075) |
| 3 | [#7638](https://redirect.github.com/CopilotKit/CopilotKit/issues/7638) — `ttlMs: 0` treated as "never expire" → unbounded memory retention | Medium | ✅ Fix today: [#8779](https://redirect.github.com/CopilotKit/CopilotKit/pull/8779) |
| 4 | [#7618](https://redirect.github.com/CopilotKit/CopilotKit/issues/7618) — Non-positive `lockHeartbeatIntervalSeconds` causes runaway lock-renewal rescheduling | Medium | ✅ Fix: [#8775](https://redirect.github.com/CopilotKit/CopilotKit/pull/8775) (picks up closed #7619) |
| 5 | [#7636](https://redirect.github.com/CopilotKit/CopilotKit/issues/7636) — `*/*` ignored mid-list in accept filter → valid files rejected in React Native | Medium | ✅ Fix: [#8777](https://redirect.github.com/CopilotKit/CopilotKit/pull/8777) |
| 6 | [#7640](https://redirect.github.com/CopilotKit/CopilotKit/issues/7640) — Doubled path separator with trailing-slash baseUrl | Low | ❌ No fix PR |
| 7 | [#7642](https://redirect.github.com/CopilotKit/CopilotKit/issues/7642) — Drawer 768px breakpoint disagrees with React/Vue 767px | Low | ❌ No fix PR |
| 8 | [#7620](https://redirect.github.com/CopilotKit/CopilotKit/issues/7620) — NaN `limit` forwarded to platform instead of HTTP 400 | Low | ❌ No fix PR |

Also: intermittent test timeout in `@copilotkit/react-textarea` deprecation tests fixed in [#8776](https://redirect.github.com/CopilotKit/CopilotKit/pull/8776) — good CI stability signal.

## 6. Feature Requests & Roadmap Signals

- **[#8635](https://redirect.github.com/CopilotKit/CopilotKit/issues/8635) — Claude Managed Agents telemetry**: Next.js and Flutter starters are pinned to `@ag-ui/claude-managed-agents@0.0.1`, blocked on the adapter declaring `identity.type = "claude-managed-agents"`. **Strongest near-term roadmap signal** — expect starter upgrades immediately after the adapter ships.
- **Docs re-architecture (shell-docs stack)**: search ranking ([#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)), per-framework quickstarts for Vue/Angular/RN/React SPA ([#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)), Python quickstart completion ([#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)), Vue delegation-log docs ([#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456)) — a major DX investment likely landing together as a stack.
- **A2UI playground** UX polish ([#8780](https://redirect.github.com/CopilotKit/CopilotKit/pull/8780)) suggests continued investment in the agent-to-UI surface.
- **#7823** (docs progress bar) closed — plausibly absorbed into the docs stack.
- **Prediction**: the next release most likely bundles the small validation-fix cluster (#8779, #8777, #8775) plus CI optimizations; larger items (Claude Managed Agents starters, docs relaunch) trail external dependencies and the stack merge.

## 7. User Feedback Summary

**Pain points (concrete, from real usage):**
- React Native attachment flow is self-contradictory: the native picker offers every file, then the app rejects non-matching types with `invalid-type` ([#7636](https://redirect.github.com/CopilotKit/CopilotKit/issues/7636)) — a trust-eroding UX.
- Restored threads display transport placeholders instead of actual tool results ([#8034](https://redirect.github.com/CopilotKit/CopilotKit/issues/8034)) — breaks thread-persistence expectations.
- Rapid double-sends can clobber in-flight runs ([#6937](https://redirect.github.com/CopilotKit/CopilotKit/issues/6937)).
- Docs pain: no navigation feedback ([#7823](https://redirect.github.com/CopilotKit/CopilotKit/issues/7823)) and poor search ranking (acknowledged in #8432 — "mastra" outranked Mastra's own docs).
- Cross-framework inconsistencies erode confidence (drawer vs. React/Vue breakpoints, [#7642](https://redirect.github.com/CopilotKit/CopilotKit/issues/7642)).

**Positives:** bug reports are unusually high-quality (full repro steps), the contributor funnel is converting first-timers into merged fixes within days, and maintainer triage response is fast.

**Use cases in evidence:** local-first Electron desktop assistants, Slack channels, Generative UI/A2UI playgrounds, governance visualization, and multi-framework frontends (Vue, Angular, React Native).

## 8. Backlog Watch

- 🔴 **[#6937](https://redirect.github.com/CopilotKit/CopilotKit/issues/6937)** — open since 2026-09-07 (~3 months), the only high-severity bug, stalled at 2 comments, no fix PR. **Top maintainer-attention item.**
- 🟠 **[#8075](https://redirect.github.com/CopilotKit/CopilotKit/pull/8075)** — fix for the tool-result placeholder bug, open ~6 weeks awaiting review/merge.
- 🟠 **[#8635](https://redirect.github.com/CopilotKit/CopilotKit/issues/8635)** — externally blocked; needs active tracking to avoid stalling past the adapter release.
- 🟡 **[#7640](https://redirect.github.com/CopilotKit/CopilotKit/issues/7640), [#7642](https://redirect.github.com/CopilotKit/CopilotKit/issues/7642), [#7620](https://redirect.github.com/CopilotKit/CopilotKit/issues/7620)** — good-first-issue labeled, 2+ months old, no fix PRs yet (the other three from the same batch now have fixes).
- 🟡 **Docs stack** ([#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432), [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456), [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486), [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)) — open 3–4 weeks; and [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) is explicitly a do-not-merge preview PR that should not linger after the stack lands.

---
*Data basis: GitHub snapshot for 2026-12-12 (10 issues, 127 PRs updated in trailing 24h). PR comment counts were unavailable in the source data; closed PRs are not distinguished from merged. Link patterns follow standard GitHub issue/PR URL conventions.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/linqinghao/agents-radar).*