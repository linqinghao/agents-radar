# Generative UI Ecosystem Digest 2026-12-14

> Issues: 22 | PRs: 59 | Projects covered: 4 | Generated: 2026-12-14 13:06 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## Cross-Ecosystem Comparison

# Generative UI Ecosystem — Cross-Project Comparison Report
**Date:** 2026-12-14 · **Projects:** a2ui, OpenUI, json-render, CopilotKit · **Window:** last 24h per project digest

---

## 1. Ecosystem Overview

The generative UI ecosystem is currently in a **hardening phase rather than feature-expansion mode**: all four major projects shipped zero releases in the window, and the day's work is dominated by correctness fixes — agent-scoping bugs (CopilotKit), v1.0 pre-release stabilization (a2ui), spec-validation hardening (json-render), and testability/error-handling (OpenUI). A clear convergence is visible: every project is deepening integration with agent runtimes (A2A, ADK, LangGraph, multi-agent frontends) and hardening against imperfect model output — malformed specs, truncated streams, hallucinated components. Roughly 80 items were touched across the ecosystem, yet only 6 PRs closed (~10% of the ~59 PRs touched), all split between OpenUI (4) and a2ui (2) — **review throughput, not contribution inflow, is the ecosystem's binding constraint**. Community engagement is notably PR-driven rather than discussion-driven, with near-zero reaction counts and comment threads maxing out at 4.

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Merged/Closed | New items (24h) | Release status |
|---|---|---|---|---|---|
| **a2ui** | 6 updated (6 open / 0 closed) | 30 updated (28 open / 2 closed) | 2 PRs | ≈9 (5 issues + 4 same-day fix PRs) | None; **Python v1.0** stack in pre-release stabilization |
| **OpenUI** | 10 (7 open / 3 closed) | 14 (10 open / 4 closed) | 4 PRs + 3 issues | 8 (5 PRs, 3 issues) | None today; **npm release staged** via Changesets PR #1949 |
| **json-render** | 1 (new) | 3 open (2 new) | 0 | 3 | None; v0.24.0 current; 0.24.1 patch anticipated |
| **CopilotKit** | 5 (open) | 12 (open / 0 merged) | 0 | ≈11 (4 issues + 7 PRs, mostly agentId fixes) | None; v1.91.x era; patch bundle pending review |

**Key metric:** OpenUI was the only project converting inflow into merges at pace (4 same-day closures); a2ui's 28:2 open-to-closed PR ratio and CopilotKit's 12 PRs with 0 merges both signal review-capacity debt. json-render saw zero maintainer engagement in the window.

## 3. Shared Feature Directions

1. **Agent-runtime integration (all four).** CopilotKit: agent-scoping is 6 of 12 PRs — tools, renderers, and suggestions must follow agent switches (#8796, #8798, #8801, #8805). a2ui: async macros wired into ADK toolsets and A2A part helpers (#4533, #4535), with server-side composition for agent runtimes. json-render: catalog-constrained LLM output as the core contract (#588). OpenUI: `intelligent-ui` plus streaming-vs-batch parser semantics for token-limited models (#1944).
2. **Robustness against imperfect model output (all four).** Malformed specs crash json-render (#586, #587); OpenUI silently drops persistent render errors at stream end (#1955); CopilotKit's repair pass corrupts user-filtered history (#7891); a2ui is tightening macro error semantics (#4528) and fixing ID collisions (#4766). **Streaming correctness is the common battleground.**
3. **Multi-framework / multi-channel surface area.** a2ui: 4 language SDKs with React↔Angular interop bugs being fixed (#4755, #4756, #4769, #4770). CopilotKit: Vue type parity (#8804) + per-framework quickstarts (#8486). json-render: React + Svelte renderer parity (#469). OpenUI: Slack/Teams/Discord/Telegram/WhatsApp channels, Feishu proposed (#1951).
4. **Node/jsdom testability as an adoption gate.** OpenUI made charts render in plain jsdom (#1938, #1950), unlocking Vitest/Jest CI — directly demanded by enterprise users running component test suites. a2ui's red evals on `main` (#4741) show the same CI-discipline pressure.
5. **Security & safety hardening.** a2ui: `requiresUserActivation` bypass — side effects firing without user gesture (#4762, pre-release blocker). CopilotKit: fail-closed auth resolver in the Python quickstart (#8309). json-render: safe `rel` handling for `_blank` (#469).

## 4. Differentiation Analysis

| Project | Feature focus | Target users | Technical approach | Maturity |
|---|---|---|---|---|
| **a2ui** | Spec-driven UI protocol; server-side composition (async macros for live pricing/inventory/DB) | Cross-platform teams embedding UI in agent runtimes (A2A/ADK) | 4 SDKs (TS/Python/Dart/SwiftUI); transformer pipeline, macro expansion, catalog simplification | Pre-1.0; multiple breaking changes staged |
| **OpenUI** | Chart/data-viz robustness; chat-channel delivery; intelligent-ui | Teams shipping generative UI into messaging platforms and analytics dashboards | Component library + `@openuidev/channels`; jsdom-safe rendering | Rapid iteration; release imminent |
| **json-render** | Minimal constrained-rendering core; spec streaming/patching | Library builders wanting LLM output locked to a known component catalog | Lean `@json-render/core` + shadcn/shadcn-svelte renderers; validation-first | v0.24.0, pre-1.0 maintenance |
| **CopilotKit** | Full-stack agent app framework: HITL, multi-agent chat, runtime protocol | Production apps with React/Vue frontends + Python/LangGraph backends | Hooks-based runtime, REST agent connect, generative-UI roots | v1.91.x, most mature surface; carrying scale debt |

The architectural bets diverge sharply: **a2ui** is a *protocol* (cross-SDK spec with server-side composition), **OpenUI** is a *delivery layer* (breadth of channels + visualization quality), **json-render** is a *minimal constrained core*, and **CopilotKit** is a *batteries-included application framework*. Error philosophy also differs — json-render validates before render, while OpenUI is still eliminating silent-failure modes (#1955), a distinction that matters when model output is untrusted.

## 5. Community Momentum & Maturity

**Momentum ranking (24h):**
1. **OpenUI** — strongest: same-day merges, 8 new items, staged release, repeat contributors (synergiator, AbhinRustagi, i-subham23, haveqqq, wahajahmed010), meticulous QA-grade external bug reports, and a demonstrated ~2-week fix loop.
2. **a2ui** — highest raw inflow (36 items touched) and healthy onboarding (5 external contributors filing bug+fix pairs same-day; commercial signal via Angular Architects' reference app), but bottlenecked by review throughput and a red `main` branch (#4741).
3. **CopilotKit** — steady, productive inflow (MiirzaBaig's five same-day fix PRs with tests) and the ecosystem's deepest discussion thread (#7891, 4 comments), but 0 merges and an 8-week-old high-severity bug with no fix PR.
4. **json-render** — thinnest: single contributor driving all fresh work, zero maintainer response in the window; quality is high, but bus-factor and responsiveness are risks.

**Maturity spectrum:** CopilotKit (v1.91.x, production scale) → OpenUI (fast cadence with Changesets release discipline) → a2ui (approaching v1.0, in stabilization) → json-render (0.24.x, earliest stage). The same-day bug-report-plus-fix-PR pattern now appearing in three of four projects indicates a maturing contributor base across the ecosystem.

## 6. Trend Signals

1. **Multi-agent, single-frontend is the default production topology.** CopilotKit's entire agentId cluster and a2ui's A2A/ADK work confirm it. *Reference value:* when evaluating a framework, audit how agent-scoping propagates across every hook, tool registration, and renderer — not just the chat surface.
2. **Treat model output as untrusted input.** Malformed specs, truncated streams, and silent error swallowing are today's dominant bug class across all four projects. *Reference value:* prioritize validation-first libraries (json-render's direction) and explicitly test fail-loud behavior on bad streams (see OpenUI #1955).
3. **Prompt templates are API surface.** json-render #588 — a default prompt that induces hallucinated components breaks the entire constrained-generation value proposition. *Reference value:* evaluate frameworks on their prompt contract, not just runtime rendering.
4. **Model deprecation velocity is an operational dependency.** OpenAI's 2026-12-11 gpt-5 deprecation broke OpenUI's Getting Started docs; the fix landed in 3 days (#1957). *Reference value:* favor projects with fast docs response or model-agnostic examples; pin model versions.
5. **Node/jsdom testability gates enterprise adoption.** OpenUI's chart fix (#1938) was driven by users running component test suites in CI. *Reference value:* check jsdom compatibility before committing — browser-API stubbing is no longer acceptable.
6. **Merge throughput predicts your upgrade cadence.** 6 closures out of ~59 PRs touched; oldest open items now run 12 days (a2ui macro stack), 4–5 weeks (CopilotKit docs stack), 15 days (OpenUI #1759), and 34 days (json-render #469, OpenUI #1602). *Reference value:* factor maintainer review latency into adoption decisions — contributor inflow is healthy everywhere; review capacity is not.

---
*Bottom line for decision-makers:* OpenUI is iterating fastest with release discipline; CopilotKit offers the most mature surface but shows review debt; a2ui is the one to watch for agent-protocol bets if its v1.0 lands cleanly; json-render is a lean core worth monitoring, contingent on renewed maintainer engagement.

---

## Per-Project Reports

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui Project Digest — 2026-12-14

*Repo: [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui) — multi-SDK agent-to-UI framework (TypeScript `@a2ui/web_core`, Python `a2ui_core`, Dart `a2ui_cli`, SwiftUI adapter; React/Angular renderers)*

---

## 1. Today's Overview

Activity over the last 24 hours was **moderate-to-high and fix-dominated**: 6 issues updated (all open, 0 closed) and 30 PRs updated (28 open, 2 merged/closed), with **no new releases**. The bulk of PR churn comes from the in-flight **Python v1.0 macros/builders stack** (10+ PRs by `jacobsimionato` touched today), rather than new feature proposals. Community bug reporting is healthy — four P2 bugs from five different external contributors, each with a fix PR opened same-day or within 48 hours. The main health concern is **review throughput**: 28 open PRs against only 2 closures in 24h, plus an unresolved eval failure on `main` ([#4741](https://redirect.github.com/a2ui-project/a2ui/issues/4741)) that has sat in `needs-triage` for 3 days. Triage hygiene is otherwise good (consistent P2/status/`first-line-handled` labels).

## 2. Project Progress

**Merged/closed today (2 PRs, per data; 1 identifiable in the activity set):**
- [PR #4564](https://redirect.github.com/a2ui-project/a2ui/pull/4564) *(closed)* — `fix(python/builder,cli)!: fix builder ID collisions and CLI schema parity` (breaking-change). The second closure falls outside the top-20-by-activity window shown in the data.

**What advanced (open PRs actively updated today):**
- **v1.0 Python macro/builder stack** (referenced as stack [#4636](https://github.com/a2ui-project/a2ui/stack/4636)): async/parallel MacroExpander ([#4562](https://redirect.github.com/a2ui-project/a2ui/pull/4562)), TransformerPipeline + macro-safe streaming ([#4533](https://redirect.github.com/a2ui-project/a2ui/pull/4533)), pipeline pruning/compaction ([#4534](https://redirect.github.com/a2ui-project/a2ui/pull/4534)), catalog-ID emission ([#4567](https://redirect.github.com/a2ui-project/a2ui/pull/4567)), FunctionCall return types ([#4565](https://redirect.github.com/a2ui-project/a2ui/pull/4565)), schema-default omission ([#4566](https://redirect.github.com/a2ui-project/a2ui/pull/4566)), DefaultCatalogSimplifier ([#4551](https://redirect.github.com/a2ui-project/a2ui/pull/4551)), macro error semantics ([#4528](https://redirect.github.com/a2ui-project/a2ui/pull/4528)). A same-day follow-up issue, [#4766](https://redirect.github.com/a2ui-project/a2ui/issues/4766), was filed to fix residual auto-ID collisions from #4564 — evidence the stack is in active stabilization toward merge.
- **Cross-SDK correctness fixes awaiting review:** RFC 5321 email validation alignment across all four cores ([#4668](https://redirect.github.com/a2ui-project/a2ui/pull/4668)), `web_core` arguments-level `oneOf`/`anyOf`/`not` ([#4731](https://redirect.github.com/a2ui-project/a2ui/pull/4731)), SwiftUI Row numeric weights ([#4730](https://redirect.github.com/a2ui-project/a2ui/pull/4730)).
- **React/Angular interop fixes:** [#4756](https://redirect.github.com/a2ui-project/a2ui/pull/4756), [#4758](https://redirect.github.com/a2ui-project/a2ui/pull/4758), [#4769](https://redirect.github.com/a2ui-project/a2ui/pull/4769), [#4770](https://redirect.github.com/a2ui-project/a2ui/pull/4770).

## 3. Community Hot Topics

Note: raw comment/reaction counts are low (issues ≤1 comment; 👍 = 0 across the board; PR comment counts unavailable in the data), so "heat" here reflects **breadth of participation and review churn**:

- **Python v1.0 macro overhaul (dominant cluster):** ~11 PRs/issues from `jacobsimionato` updated today (see §2). Underlying need: server-side composition with async I/O (live pricing, inventory, media URLs, DB) and smaller model-facing payloads — a direct "agent runtime" use case.
- **React host correctness:** [#4768](https://redirect.github.com/a2ui-project/a2ui/issues/4768) / [PR #4769](https://redirect.github.com/a2ui-project/a2ui/pull/4769) (HostRegistry leak) and [#4757](https://redirect.github.com/a2ui-project/a2ui/issues/4757) / [PR #4758](https://redirect.github.com/a2ui-project/a2ui/pull/4758) (incomplete `render`→`view` migration).
- **Angular↔React interop:** [#4755](https://redirect.github.com/a2ui-project/a2ui/issues/4755) / [PR #4756](https://redirect.github.com/a2ui-project/a2ui/pull/4756).
- **New/recent contributors driving fixes:** `retz8`, `JungHoe`, `Varun-S10`, `Pravee08`, `douglasmoura-dev` — a positive signal of an onboarding-friendly contribution path (bug report + fix PR pattern).

## 4. Bugs & Stability (ranked by severity)

| Rank | Issue | Severity | Summary | Fix status |
|---|---|---|---|---|
| 1 | [#4762](https://redirect.github.com/a2ui-project/a2ui/issues/4762) | P2 (safety) | `requiresUserActivation` functions (e.g. `openUrl`) **execute** in passive bindings and `CheckRule.condition` in Python `a2ui_core` — side effects fire without a user gesture. Tagged `[v1.0]`, pre-release blocker candidate. | Fix open: [PR #4770](https://redirect.github.com/a2ui-project/a2ui/pull/4770) (needs review) |
| 2 | [#4768](https://redirect.github.com/a2ui-project/a2ui/issues/4768) | P2 (resource) | `@a2ui/react` `HostRegistry` never deletes `listeners`/`snapshots` keys per `HostOwner` → unbounded memory growth in long-lived surfaces. | Fix open: [PR #4769](https://redirect.github.com/a2ui-project/a2ui/pull/4769) — **stalled in `waiting-for-author-response`** |
| 3 | [#4741](https://redirect.github.com/a2ui-project/a2ui/issues/4741) | CI/stability | Evals workflow failed on `main` for commit `ef4cb3f` (filed 12-11, still `needs-triage`). Red main branch. | No fix linked |
| 4 | [#4755](https://redirect.github.com/a2ui-project/a2ui/issues/4755) | P2 (functional) | Angular component wrapped via `toWebComponent` renders nothing inside `@a2ui/react`; `connectedCallback` throws when `node` is assigned after connect. | Fix open: [PR #4756](https://redirect.github.com/a2ui-project/a2ui/pull/4756) |
| 5 | [#4757](https://redirect.github.com/a2ui-project/a2ui/issues/4757) | P2 (DX) | `view`-only React catalog entries (per #3841's deprecation of `render`) fail to type-check and render an empty host. | Fix open: [PR #4758](https://redirect.github.com/a2ui-project/a2ui/pull/4758) |
| 6 | [#4766](https://redirect.github.com/a2ui-project/a2ui/issues/4766) | Correctness | Auto-ID collisions across messages on the same surface in Python `MacroExpander` (follow-up to merged #4564). | No fix PR linked yet |

No P0/P1 bugs today; overall severity profile is moderate but clustered around **v1.0 pre-release correctness**.

## 5. Feature Requests & Roadmap Signals

No explicit feature *requests* today; the roadmap signal comes from the PR pipeline:

- **Next release is almost certainly a Python v1.0 (macros + builders)**, carrying multiple breaking changes: [#4528](https://redirect.github.com/a2ui-project/a2ui/pull/4528) (raise on macro errors), [#4534](https://redirect.github.com/a2ui-project/a2ui/pull/4534) (pipeline pruning), [#4562](https://redirect.github.com/a2ui-project/a2ui/pull/4562) (async MacroExpander), [#4566](https://redirect.github.com/a2ui-project/a2ui/pull/4566) (omit unset defaults), [#4567](https://redirect.github.com/a2ui-project/a2ui/pull/4567) (catalog IDs). Migration will affect macro authors and builder consumers; expect the #4766 ID-collision fix to land before stack merge.
- **Agent-ecosystem positioning:** async macros in the **ADK toolset and A2A part helpers** ([#4535](https://redirect.github.com/a2ui-project/a2ui/pull/4535)) signals deliberate integration with agent protocols — relevant for AI-assistant builders.
- **Likely near-term landings:** cross-SDK email validation ([#4668](https://redirect.github.com/a2ui-project/a2ui/pull/4668)), SwiftUI weight layout ([#4730](https://redirect.github.com/a2ui-project/a2ui/pull/4730)), `web_core` schema handling ([#4731](https://redirect.github.com/a2ui-project/a2ui/pull/4731)), React/Angular fixes ([#4756](https://redirect.github.com/a2ui-project/a2ui/pull/4756), [#4758](https://redirect.github.com/a2ui-project/a2ui/pull/4758), [#4769](https://redirect.github.com/a2ui-project/a2ui/pull/4769), [#4770](https://redirect.github.com/a2ui-project/a2ui/pull/4770)).
- Spec documentation keeping pace: blueprint update for v1.0 parity ([#4660](https://redirect.github.com/a2ui-project/a2ui/pull/4660)).

## 6. User Feedback Summary

**Pain points (from actual bug reports):**
- **Cross-framework composition fails** — Angular universal elements inside a React host render nothing ([#4755](https://redirect.github.com/a2ui-project/a2ui/issues/4755)); users building mixed-framework surfaces are blocked.
- **Migration friction** — the `render`→`view` deprecation shipped without a working `view`-only path ([#4757](https://redirect.github.com/a2ui-project/a2ui/issues/4757)); early v1.0 adopters can't follow the documented API.
- **Trust in action gating** — `openUrl` executing during passive evaluation ([#4762](https://redirect.github.com/a2ui-project/a2ui/issues/4762)) undermines the `requiresUserActivation` contract.
- **Long-running hosts leak memory** per mount ([#4768](https://redirect.github.com/a2ui-project/a2ui/issues/4768)) — relevant to dashboard-style persistent surfaces.
- **Server-side macro authors need async I/O** (pricing, inventory, media, DB) — being addressed by [#4562](https://redirect.github.com/a2ui-project/a2ui/pull/4562)/[#4533](https://redirect.github.com/a2ui-project/a2ui/pull/4533).

**Positive signals:** fast contributor fix turnaround (same-day PRs for #4768 and #4762); commercial ecosystem interest (Angular Architects reference app, [PR #4228](https://redirect.github.com/a2ui-project/a2ui/pull/4228)). **Dissatisfaction signals:** review latency on external PRs and CI red on `main` (see §7).

## 7. Backlog Watch

- [PR #4228](https://redirect.github.com/a2ui-project/a2ui/pull/4228) — docs PR from an external contributor (`manfredsteyer`, Angular Architects), open since **2026-11-13 (~1 month)**, still `needs review`. Low-risk, but long waits on outside PRs hurt contributor retention.
- [Issue #4741](https://redirect.github.com/a2ui-project/a2ui/issues/4741) — eval failure on `main`, `needs-triage` since **2026-12-11**; main-branch CI health should not wait.
- Macro-stack PRs open since **2026-12-02 (~12 days)**: [#4528](https://redirect.github.com/a2ui-project/a2ui/pull/4528), [#4533](https://redirect.github.com/a2ui-project/a2ui/pull/4533), [#4534](https://redirect.github.com/a2ui-project/a2ui/pull/4534), [#4535](https://redirect.github.com/a2ui-project/a2ui/pull/4535), [#4551](https://redirect.github.com/a2ui-project/a2ui/pull/4551), [#4562](https://redirect.github.com/a2ui-project/a2ui/pull/4562) — a large review burden that gates the v1.0 release.
- [PR #4668](https://redirect.github.com/a2ui-project/a2ui/pull/4668) and [#4660](https://redirect.github.com/a2ui-project/a2ui/pull/4660) — open ~6 days in `needs review`.
- [PR #4769](https://redirect.github.com/a2ui-project/a2ui/pull/4769) — the fix for the HostRegistry leak is **stalled in `waiting-for-author-response`**; nudging the author would unblock a P2 memory-leak fix.

---

*Data caveats: PR comment counts were unavailable ("undefined") in the source data, so PR activity ranking reflects update recency rather than discussion volume; reaction counts (👍) were 0 for all items. One of the two closed PRs in the last 24h could not be identified from the top-20 PR sample.*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI Project Digest — 2026-12-14

**Repo:** [thesysdev/openui](https://github.com/thesysdev/openui) · **Window:** last 24h · 10 issues (7 open / 3 closed) · 14 PRs (10 open / 4 closed) · 0 releases

---

## 1. Today's Overview

OpenUI had a high-activity day: 24 items were touched in the last 24 hours, including **8 newly created items** (5 PRs and 3 issues filed today), which is a strong signal of both maintainer throughput and community inflow. Core maintainer **ankit-thesys** drove most of the landed work (4 fix PRs closed plus a feature PR opened), supported by outside contributors AbhinRustagi, i-subham23, haveqqq, and wahajahmed010. No releases shipped today, but the open Changesets version PR ([#1949](https://redirect.github.com/thesysdev/openui/pull/1949)) indicates an npm release is actively being staged. The dominant engineering themes were **chart robustness** (jsdom test compatibility, decimal axis precision, stack groups) and **error-handling correctness** across `lang-core`, `react-lang`, and `intelligent-ui`. Issue quality is notably high — reports include file paths, line references, and reproduction snippets — a healthy sign of an invested, sophisticated user base.

## 2. Project Progress

**Closed/merged PRs today (4):**
- [#1938](https://redirect.github.com/thesysdev/openui/pull/1938) — Charts now render in plain jsdom without `matchMedia`, `ResizeObserver`, or canvas. Fixes [#1767](https://redirect.github.com/thesysdev/openui/issues/1767); a major testability/DX win enabling Vitest/Jest + React Testing Library chart testing.
- [#1950](https://redirect.github.com/thesysdev/openui/pull/1950) — Follow-up guarding the 4 remaining direct `matchMedia` calls in `react-ui`; completes the jsdom hardening.
- [#1948](https://redirect.github.com/thesysdev/openui/pull/1948) — Fixes repeated axis labels for small decimal values (closes [#1687](https://redirect.github.com/thesysdev/openui/issues/1687)); tick sequences now print distinct values like `0, 0.005, 0.010…`.
- [#1957](https://redirect.github.com/thesysdev/openui/pull/1957) — Docs: replaced retired `gpt-5` with `gpt-6.2-sol` across 20 examples, a fast response to OpenAI's 2026-12-11 deprecation that had broken copy-paste examples (incl. Getting Started).

**Issues closed:** [#1767](https://redirect.github.com/thesysdev/openui/issues/1767) and [#1687](https://redirect.github.com/thesysdev/openui/issues/1687) (fixed via above PRs); [#1490](https://redirect.github.com/thesysdev/openui/issues/1490) — the reusable React components package is now established as a surface separate from chat kits.

**In flight:** [#1949](https://redirect.github.com/thesysdev/openui/pull/1949) (Changesets version PR) is accumulating changesets — a release is imminent and will likely bundle the chart fixes above.

## 3. Community Hot Topics

- [#1767](https://redirect.github.com/thesysdev/openui/issues/1767) (3 comments, closed) — the jsdom/`matchMedia` crash spawned **two fix PRs within ~24h**. Underlying need: first-class testability in Node test environments without stubbing browser APIs.
- [#1944](https://redirect.github.com/thesysdev/openui/issues/1944) (2 comments, active) — divergence between streaming and batch parsers on truncated redefinitions; needs a semantic decision from maintainers.
- [#1602](https://redirect.github.com/thesysdev/openui/issues/1602) (2 comments) — dashboard charts ignore theme palettes; recurring theming demand.
- Reporter **synergiator** filed 3 QA-grade bugs ([#1767](https://redirect.github.com/thesysdev/openui/issues/1767), [#1954](https://redirect.github.com/thesysdev/openui/issues/1954), [#1955](https://redirect.github.com/thesysdev/openui/issues/1955)) — evidence of enterprise users running component test suites against the library.
- Watched open PRs: [#1956](https://redirect.github.com/thesysdev/openui/pull/1956) (stack groups feature) and [#1953](https://redirect.github.com/thesysdev/openui/pull/1953) (intelligent-ui QA fixes).

## 4. Bugs & Stability (ranked by severity)

1. **High — [#1955](https://redirect.github.com/thesysdev/openui/issues/1955)** (new today): `react-lang` permanently drops persistent component render errors when a stream ends with an unchanged response — a silent-failure mode that can mask real production bugs. **No fix PR yet.**
2. **Medium — [#1954](https://redirect.github.com/thesysdev/openui/issues/1954)** (new today): `intelligent-ui` Card emits invalid nested `:has()` selectors, breaking closing-action spacing and jsdom style evaluation. Possibly in scope of QA PR [#1953](https://redirect.github.com/thesysdev/openui/pull/1953), but not explicitly listed. **No confirmed fix PR.**
3. **Medium — [#1939](https://redirect.github.com/thesysdev/openui/issues/1939)**: `FormatDate` invents midnight for date-only values in time/datetime styles — incorrect output for a core utility. **No fix PR yet.**
4. **Medium/edge — [#1944](https://redirect.github.com/thesysdev/openui/issues/1944)**: after a token-limit-truncated reply, the streaming parser keeps a stale definition where the batch parser replaces it. **No fix PR yet.**
5. **Resolved today:** [#1767](https://redirect.github.com/thesysdev/openui/issues/1767) (via [#1938](https://redirect.github.com/thesysdev/openui/pull/1938)/[#1950](https://redirect.github.com/thesysdev/openui/pull/1950)) and [#1687](https://redirect.github.com/thesysdev/openui/issues/1687) (via [#1948](https://redirect.github.com/thesysdev/openui/pull/1948)).

## 5. Feature Requests & Roadmap Signals

- **Stack groups for BarChart** ([#1591](https://redirect.github.com/thesysdev/openui/issues/1591)) — maintainer-authored PR [#1956](https://redirect.github.com/thesysdev/openui/pull/1956) is open with an implementation; **highest-confidence candidate for the next release**.
- **Feishu/Lark card channel** ([#1951](https://redirect.github.com/thesysdev/openui/issues/1951), new today) — extends `@openuidev/channels` (Slack, Teams, Discord, Telegram, WhatsApp). Fits the clear channel-expansion pattern; plausible medium-term roadmap item.
- **Theming for dashboard-library charts** ([#1602](https://redirect.github.com/thesysdev/openui/issues/1602)) — 34 days old, no PR; needs a design decision.
- **Likely next-version contents** (via [#1949](https://redirect.github.com/thesysdev/openui/pull/1949)): chart jsdom guards + axis fix (already merged), possibly stack groups, intelligent-ui QA fixes ([#1953](https://redirect.github.com/thesysdev/openui/pull/1953)), server error-code fallback ([#1958](https://redirect.github.com/thesysdev/openui/pull/1958)), and lang-core error severity ([#1778](https://redirect.github.com/thesysdev/openui/pull/1778)).

## 6. User Feedback Summary

**Pain points:** (a) test friction — charts previously crashed in jsdom unless browser APIs were stubbed *(resolved today)*; (b) chart precision at small decimal scales *(resolved)*; (c) silent error swallowing during streaming ([#1955](https://redirect.github.com/thesysdev/openui/issues/1955)); (d) theming rigidity in dashboard-library ([#1602](https://redirect.github.com/thesysdev/openui/issues/1602)); (e) CLI `create . --example` deleting `.git`, `.vscode`, `.claude` ([#1759](https://redirect.github.com/thesysdev/openui/pull/1759), fix unmerged); (f) docs examples breaking on model deprecations ([#1957](https://redirect.github.com/thesysdev/openui/pull/1957)).

**Use cases observed:** CI unit testing with Vitest/Jest; analytics dashboards with rate metrics (0.01–0.03 ranges); token-limited streaming applications; Feishu-based enterprise messaging; long-ID dashboard sharing (96-char limits, [#1942](https://redirect.github.com/thesysdev/openui/pull/1942)).

**Sentiment:** constructively critical. Users file meticulous reports and maintainers respond fast (late-Nov bugs fixed within ~2 weeks) — a trust-building loop. Multiple repeat contributors indicate a healthy core community.

## 7. Backlog Watch

- **[#1602](https://redirect.github.com/thesysdev/openui/issues/1602)** (34 days open) — dashboard chart theming; needs maintainer triage or an assigned PR.
- **PR [#1759](https://redirect.github.com/thesysdev/openui/pull/1759)** (15 days open) — fixes the CLI deleting `.git` on `create . --example`; a destructive-behavior fix that arguably deserves priority review.
- **PR [#1778](https://redirect.github.com/thesysdev/openui/pull/1778)** (13 days open) — lang-core excess-args error classification; awaiting review.
- **[#1944](https://redirect.github.com/thesysdev/openui/issues/1944)** — parser consistency decision needed between streaming and batch modes.
- **PRs [#1912](https://redirect.github.com/thesysdev/openui/pull/1912)** (CLI tests, 4 days) and bot-driven [#1932](https://redirect.github.com/thesysdev/openui/pull/1932) (templates refresh, 3 days) — unreviewed queue items.

---

**Health verdict:** Active and responsive. High inflow with same-day fixes, an imminent release, and detailed community QA — the open risks are the small unmerged-fix backlog (notably #1759) and four fresh correctness bugs without fix PRs yet.

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render Project Digest — 2026-12-14

**Repo:** [vercel-labs/json-render](https://github.com/vercel-labs/json-render)

---

## 1. Today's Overview

json-render saw light but sharply focused activity today: 1 new issue opened, 3 open PRs touched, 0 merges, and 0 releases. Nearly all fresh activity traces to a single contributor (**markedwards**), who filed a prompt-correctness bug ([#588](https://redirect.github.com/vercel-labs/json-render/issues/588)) and simultaneously opened two defensive fix PRs ([#586](https://redirect.github.com/vercel-labs/json-render/pull/586), [#587](https://redirect.github.com/vercel-labs/json-render/pull/587)) targeting crashes on malformed specs — a pattern consistent with systematic QA/hardening work. Meanwhile, the month-old feature PR [#469](https://redirect.github.com/vercel-labs/json-render/pull/469) resurfaced in today's activity after sitting since 2026-11-10. With no maintainer merges, comments, or releases, the project remains in a steady maintenance phase around **v0.24.0**; throughput is modest, but contribution quality (minimal repros + accompanying fixes) is high.

## 2. Releases

No releases today. The latest known line remains `@json-render/core` 0.24.0 / `@json-render/react` 0.24.0 (as referenced in [#588](https://redirect.github.com/vercel-labs/json-render/issues/588)).

## 3. Project Progress

No PRs were merged or closed today. Progress is via newly opened fix PRs:

- **[#587](https://redirect.github.com/vercel-labs/json-render/pull/587) (fix/core):** `validateSpec` now reports a malformed `repeat` (e.g., `"repeat": null`) as a validation error instead of throwing `TypeError: Cannot read properties of null (reading 'statePath')`. Also flags a schema gap — `repeat` is declared as `any`, so `catalog.validate()` currently lets invalid specs through.
- **[#586](https://redirect.github.com/vercel-labs/json-render/pull/586) (fix/core):** `parseSpecStreamLine` now rejects spec stream patches with a non-string `path` or `from` (e.g., `{"op":"add","path":7}`), preventing a `TypeError: path.startsWith is not a function` crash downstream in `applySpecPatch`.
- **[#469](https://redirect.github.com/vercel-labs/json-render/pull/469) (feat/shadcn):** Adds `target: "_self" | "_blank"` to `Link` in `@json-render/shadcn` and `@json-render/shadcn-svelte`, with `rel` handling for `_blank`; activity today (likely rebase/CI refresh) after ~5 weeks idle.

**Theme:** spec-validation hardening. Both core fixes guard against malformed specs — precisely the failure mode when JSON is machine-generated, underscoring the project's LLM-oriented design.

## 4. Community Hot Topics

Engagement is thin today: none of the active items have recorded comments or reactions yet, so "hot" is measured by topical weight rather than volume.

- **[#588 — catalog.prompt() default prompt induces hallucination](https://redirect.github.com/vercel-labs/json-render/issues/588)** (0 👍, 0 comments, filed today): The default prompt tells the model to invent data and to name components outside the user's catalog (e.g., `Card`/`Select` even when the catalog contains neither). **Underlying need:** json-render's core value proposition is LLM output *constrained to a catalog*. A permissive default prompt breaks that contract, so users effectively want deterministic component enumeration and explicit no-invention instructions baked into the default template — this is foundational for anyone building AI assistants on top of the library.
- **[#469 — external navigation](https://redirect.github.com/vercel-labs/json-render/pull/469):** Real-world need to route users to external pages in a new tab without leaving the app — a basic ergonomics gap in the shadcn renderers.

## 5. Bugs & Stability

Ranked by severity (all reported today):

| Rank | Issue | Severity | Nature | Fix status |
|---|---|---|---|---|
| 1 | [#588](https://redirect.github.com/vercel-labs/json-render/issues/588) | **High** (correctness of the core LLM workflow) | Default prompt causes the model to invent data and reference non-catalog components → invalid/unrenderable specs by default | **No fix PR yet** |
| 2 | [#586](https://redirect.github.com/vercel-labs/json-render/pull/586) | Medium (runtime crash) | `TypeError: path.startsWith is not a function` when a streamed patch has a non-string `path` (e.g., `7`, `null`) | Fix PR open (#586 itself) |
| 3 | [#587](https://redirect.github.com/vercel-labs/json-render/pull/587) | Medium (crash + schema gap) | `TypeError` reading `statePath` of null when `element.repeat` is `null`; schemas type `repeat` as `any` | Fix PR open (#587 itself) |

**Pattern worth noting:** both crashes only materialize on *malformed* specs — a realistic scenario when specs come from model output. That two independent hardening PRs and the prompt bug landed the same day suggests an active robustness audit against imperfect LLM-generated input.

## 6. Feature Requests & Roadmap Signals

- **Stricter default prompting** (from [#588](https://redirect.github.com/vercel-labs/json-render/issues/588)): expect a prompt-template revision that enumerates catalog components and forbids invented names/data.
- **External navigation control** ([#469](https://redirect.github.com/vercel-labs/json-render/pull/469)): `target`/`rel` on `Link` — small, complete, and freshly refreshed, suggesting it may finally be approaching review.
- **Schema tightening** (from [#587](https://redirect.github.com/vercel-labs/json-render/pull/587)): moving `repeat` off `any` toward a proper schema is a plausible follow-up.

**Prediction:** the two core validation fixes are prime candidates for a **0.24.1 patch release**; a #588 prompt fix and #469 could land in a **0.25.x** minor.

## 7. User Feedback Summary

**Pain points:**
- *Output trustworthiness:* the default prompt undermines catalog constraints ([#588](https://redirect.github.com/vercel-labs/json-render/issues/588)) — users building AI-assistant flows can't trust generated specs out of the box.
- *Resilience:* null `repeat` and malformed patch paths crash the renderer ([#587](https://redirect.github.com/vercel-labs/json-render/pull/587), [#586](https://redirect.github.com/vercel-labs/json-render/pull/586)) — weak tolerance for imperfect model output.
- *Ergonomics:* no way to open external links in a new tab ([#469](https://redirect.github.com/vercel-labs/json-render/pull/469)).

**Use cases observed:** LLM-driven UI generation constrained to a component catalog; streamed, patch-based spec updates; hybrid in-app/external navigation.

**Sentiment:** critical but constructive — contributors arrive with minimal repros and fixes in hand, indicating genuine investment in the project rather than frustration-driven churn.

## 8. Backlog Watch

- **PR [#469](https://redirect.github.com/vercel-labs/json-render/pull/469)** — open **34 days** with no recorded comments. A small, self-contained feature (Link `target`/`rel`) that was refreshed today; it needs maintainer review and is the clearest quick-win in the backlog.
- **Issue [#588](https://redirect.github.com/vercel-labs/json-render/issues/588)** — filed today, 0 comments, awaiting triage. Because it affects the *default* prompt for every user, a prompt maintainer response would prevent workaround proliferation.
- No other long-stale items surfaced within today's data window.

---

**Health check:** 🟢 *Stable / pre-1.0 maintenance.* Activity is contributor-driven rather than maintainer-driven today (no merges, comments, or releases), but the incoming work is high-quality and squarely targeted at the project's AI-agent use case — robustness against malformed LLM output and prompt-contract correctness. Watch for maintainer engagement on #469 and #588 as the leading indicators of momentum.

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit Project Digest — 2026-12-14

## 1. Today's Overview

CopilotKit (v1.91.x era) showed solid but merge-blocked activity: 17 items were updated in the last 24 hours (5 issues, 12 PRs), yet **zero PRs were merged and zero issues were closed**, and no new releases shipped. The dominant theme is a cluster of **agent-scoping (`agentId`) bugs in `@copilotkit/react-core`** — tools, renderers, and suggestions failing to follow agent switches — each with a same-day fix PR, largely driven by contributor MiirzaBaig. A secondary thread is **Vue framework maturation** (typed `useRenderTool` API, sub-agent docs examples) and a long-running **docs-restructuring stack** by tylerslator that is still awaiting merge. Overall project health is good on contribution inflow, but review/merge throughput is the visible bottleneck.

## 2. Project Progress

No PRs were merged and no issues closed today; all 12 open PRs remain in flight:

- **Agent-scoping fix suite** (candidate for the next patch release):
  - [#8796](https://redirect.github.com/CopilotKit/CopilotKit/pull/8796) — `useConfigureSuggestions` now respects the provider-level `agentId` (fixes [#8795](https://redirect.github.com/CopilotKit/CopilotKit/issues/8795)).
  - [#8798](https://redirect.github.com/CopilotKit/CopilotKit/pull/8798) — frontend tools re-register when `agentId` changes (fixes [#8797](https://redirect.github.com/CopilotKit/CopilotKit/issues/8797)).
  - [#8801](https://redirect.github.com/CopilotKit/CopilotKit/pull/8801) — wildcard tool renderers now prefer the active agent (fixes [#8800](https://redirect.github.com/CopilotKit/CopilotKit/issues/8800)).
  - [#8799](https://redirect.github.com/CopilotKit/CopilotKit/pull/8799) — URL-encodes `agentId` in the REST connect path in `packages/core/src/agent.ts`, aligning it with `/run` and `/stop` (fixes #8231).
  - [#8805](https://redirect.github.com/CopilotKit/CopilotKit/pull/8805) — `useGenerativeUIRoot` now watches agent registration on mount/`onAgentsChanged`.
- **Type safety**: [#8804](https://redirect.github.com/CopilotKit/CopilotKit/pull/8804) types the Vue `useRenderTool` render-function props and exports the props types (fixes [#8803](https://redirect.github.com/CopilotKit/CopilotKit/issues/8803)).
- **Edge case**: [#8802](https://redirect.github.com/CopilotKit/CopilotKit/pull/8802) — channels-core returns no transcript entries when limit is 0.
- **Docs stack** (open since mid-November, updated today): [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) per-framework quickstarts, [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) Vue sub-agent delegation example, [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) search-result ranking, [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) Python quickstart hardening, and preview-only [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483).

## 3. Community Hot Topics

- **Most-commented item: [Issue #7891](https://redirect.github.com/CopilotKit/CopilotKit/issues/7891)** (4 comments) — long-running discussion of `ɵrepairToolCallPairs` mis-pairing reused call IDs, de-duplicating by ID, and overriding user `messageFilter` edits. Underlying need: developers building **custom context-editing / message-filtering pipelines** need deterministic, non-destructive repair semantics; today the repair pass silently corrupts their filtered history.
- **Agent-scoping cluster** ([#8800](https://redirect.github.com/CopilotKit/CopilotKit/issues/8800), [#8797](https://redirect.github.com/CopilotKit/CopilotKit/issues/8797), [#8795](https://redirect.github.com/CopilotKit/CopilotKit/issues/8795), each 1 comment) — the reproduction patterns (sales/billing agents, HITL approval tools, provider-level `agentId`) show a user base actively running **multi-agent apps in a single frontend** and expecting consistent per-agent semantics across every hook.
- **Docs mega-stack** ([#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) and 5 sibling PRs, all updated today) — reflects sustained maintainer investment in onboarding quality: search relevance, framework-specific quickstarts, and secure Python setup examples.

## 4. Bugs & Stability

Ranked by severity (fix-PR status noted):

1. **High — [Issue #7891](https://redirect.github.com/CopilotKit/CopilotKit/issues/7891)**: message-filter repair mis-pairs reused tool-call IDs, dedups by ID, and **undoes the user's own `messageFilter` edits** — silent message-history corruption for any app using filtering. Open since 2026-10-20; **no fix PR exists**.
2. **Medium-High — [PR #8799](https://redirect.github.com/CopilotKit/CopilotKit/pull/8799) (fixes #8231)**: unencoded `agentId` interpolated into the REST `/agent/{id}/connect` URL — breaks (and potentially mis-routes) connections for agent IDs with reserved characters. **Fix PR open.**
3. **Medium — [Issue #8797](https://redirect.github.com/CopilotKit/CopilotKit/issues/8797)**: frontend tool (e.g., HITL approval) remains registered on the previous agent after an agent switch — stale state in multi-agent apps. **Fix PR [#8798](https://redirect.github.com/CopilotKit/CopilotKit/pull/8798) open.**
4. **Medium — [Issue #8795](https://redirect.github.com/CopilotKit/CopilotKit/issues/8795)**: dynamic suggestions never load when the agent is named on the provider — feature silently broken outside `<CopilotChat />`. **Fix PR [#8796](https://redirect.github.com/CopilotKit/CopilotKit/pull/8796) open.**
5. **Medium-Low — [Issue #8800](https://redirect.github.com/CopilotKit/CopilotKit/issues/8800)**: first-registered `"*"` wildcard renderer wins over the active agent's renderer — UI mis-rendering. **Fix PR [#8801](https://redirect.github.com/CopilotKit/CopilotKit/pull/8801) open.**
6. **Low (DX) — [Issue #8803](https://redirect.github.com/CopilotKit/CopilotKit/issues/8803)**: Vue `useRenderTool` render props typed `any` under `strict`; `RenderToolProps` not exported. **Fix PR [#8804](https://redirect.github.com/CopilotKit/CopilotKit/pull/8804) open.**
7. **Edge case — [PR #8802](https://redirect.github.com/CopilotKit/CopilotKit/pull/8802)**: transcript query with `limit: 0` incorrectly returns entries.

## 5. Feature Requests & Roadmap Signals

No classic feature requests today, but strong roadmap signals:

- **Multi-agent correctness as the near-term focus**: 6 of today's 12 PRs touch `agentId` handling. Expect the next patch release (1.91.x / 1.92) to bundle #8796, #8798, #8801, #8799, and likely #8805.
- **Vue v2 API parity**: typed render-tool props (#8804), delegation-log examples (#8456), and Vue quickstarts (#8486) indicate Vue is being promoted to a first-class citizen alongside React.
- **Multi-framework strategy**: per-framework quickstarts for Vue, Angular, React Native, and React SPA (#8486) signal expansion beyond React.
- **Secure-by-default onboarding**: #8309 adds a fail-closed `authorization_scope_resolver`, loopback binding, and `single_user=True` for local examples — a meaningful hardening of the Python quickstart.
- **Docs infrastructure investment**: search ranking fixes (#8432) and a dedicated preview PR (#8483) show docs UX is a maintained priority, not an afterthought.

## 6. User Feedback Summary

- **Pain points**: (1) multi-agent configurations are brittle — tools, renderers, and suggestions don't follow agent changes or provider-level `agentId`; (2) Vue lacks TypeScript DX parity with React (#8803); (3) docs search previously failed to surface relevant pages (e.g., "human in the loop" returning no HITL pages), and quickstarts were incomplete or used loose security defaults.
- **Use cases observed**: multi-agent sales/billing chat apps, human-in-the-loop approval workflows, LangGraph Python backends, Vue SPAs with sub-agent delegation logs.
- **Sentiment**: constructive and engaged — issues come with minimal reproductions, exact package versions, and expected-behavior descriptions, and several bugs were filed *with* same-day fix PRs by the same reporters. Satisfaction with the API surface is high; frustration concentrates on multi-agent edge cases and the pace of merges.

## 7. Backlog Watch

- **[Issue #7891](https://redirect.github.com/CopilotKit/CopilotKit/issues/7891)** — ~8 weeks open, 4 comments, confirmed pre-existing on `main`, **no fix PR**. Highest-priority maintainer attention item; it silently affects core message-filtering correctness.
- **Docs mega-stack** ([#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309), [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432), [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456), [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486), [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483)) — open ~4–5 weeks with today's activity but no merges; #8483 is explicitly "do not merge" pending the Railway preview constraint, which the author notes blocks previews for stacked PRs — worth resolving the tooling gap.
- **Review throughput**: 12 open PRs updated in 24h with 0 merges — including five same-day bug-fix PRs with tests — suggests maintainers should prioritize review capacity to convert this healthy inflow into a release.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/linqinghao/agents-radar).*