# Generative UI Ecosystem Digest 2026-12-31

> Issues: 13 | PRs: 43 | Projects covered: 4 | Generated: 2026-12-31 05:33 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## Cross-Ecosystem Comparison

# Generative UI Ecosystem Cross-Project Report — 2026-12-31

## 1. Ecosystem Overview

The generative UI ecosystem closed 2026 in a **production-hardening phase**: all three active projects (a2ui, OpenUI, CopilotKit) logged healthy inbound bug reports and fix authoring but shipped **zero releases**, with review/merge latency — not contribution volume — as the shared constraint. The dominant engineering themes are correctness under streaming LLM output, behavioral parity across polyglot runtimes, and rendering fidelity across delivery channels (Slack, Telegram). Notably, the projects are beginning to interoperate rather than merely coexist: CopilotKit is documenting A2UI protocol integration (#8354) while external agents programmatically consume the a2ui spec at ~700 requests/day. This window falls in the year-end holiday period, so low delivery throughput may be partly seasonal — early-January merge activity will be the discriminating signal.

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Merged/Closed | Releases | Net Delivery Signal |
|---|---|---|---|---|---|
| **a2ui** | 7 open, 0 closed | 11 updated (8 open, 3 closed) | **0 merges**; 3 PRs closed *unmerged* (a2a-sdk compat series) | None | Healthy inflow; net-negative outbound |
| **OpenUI** | 4 open, 0 closed | 3 open, 0 merged | 0 | None (ships via npm) | Inbound QA, zero throughput |
| **json-render** | 0 | 0 | 0 | — | Dormant |
| **CopilotKit** | 2 open | 29 updated (25 open, 4 closed) | 3–4 merged fixes (#9008, #9009, #9011) | None | Highest volume; **only project to merge** |

Volume ranking: CopilotKit (31 items) ≫ a2ui (18) > OpenUI (7) > json-render (0).

## 3. Shared Feature Directions

| Direction | Projects | Evidence |
|---|---|---|
| **Streaming-first correctness** | All three | a2ui pending states for async values (#4670); OpenUI parser corruption on partial frames (#2126) and React 19 streaming key duplication (#2059); CopilotKit premature `RUN_FINISHED` (#8811) and dropped run events (#9011) |
| **Cross-language/runtime parity** | a2ui, CopilotKit | a2ui TS(Zod)/Python/Dart validation divergence (#3998, fix #4731); CopilotKit exactly-once MCP tool-call semantics across Python/Ruby/.NET/Go (#9008/#9009/#9010) |
| **Channel rendering fidelity** | OpenUI, CopilotKit | Telegram intraword-underscore italics (OpenUI #2117); Slack UTF-16 surrogate-pair truncation, fixed by three independent contributors (CopilotKit #9013/#8960/#9014) |
| **Agent-consumable documentation** | a2ui, CopilotKit | a2ui `llms-full.txt`/`.md` mirrors/catalog URI fixes driven by real agent traffic (#5046); CopilotKit 7-PR docs rework with search ranking and per-framework quickstarts (#8432/#8486) |
| **Auth-surface security hardening** | OpenUI, CopilotKit | OpenUI OAuth loopback: CSRF `state`, 127.0.0.1 bind, XSS escaping (#2073); CopilotKit fail-closed `authorization_scope_resolver` guidance (#8309) |

## 4. Differentiation Analysis

| Dimension | a2ui | OpenUI | CopilotKit |
|---|---|---|---|
| **Architecture** | Spec/protocol-first; typed component catalogs; multi-platform renderers (SwiftUI, Dart, web/Lit) | DSL parser-first (`lang-core` + `spec/language.md`); React bindings + channels + CLI | Full-stack framework; polyglot runtimes; managed Intelligence gateway |
| **Correctness frontier** | JSON Schema→Zod conversion parity; native layout/control fidelity (#5042/#5043) | Error-tolerant parsing of incomplete streamed programs (#2124–#2126) | Tool-call lifecycle semantics; event retention across gateway |
| **Target users** | Agent SDK authors; multi-platform/multi-language teams | React 19 embedders; channel deployments (Telegram); CLI auth flows | Production app teams; HITL workflows; Vue/Angular/RN frontends |
| **Integration posture** | **Consumed as a protocol** (CopilotKit builds on A2UI; ~700 agent req/day) | Spec-conformance community as quality bar | **Consumes protocols** (AG-UI, A2UI, MCP, LangGraph, Mastra) |
| **Roadmap markers** | Breaking catalog-mark change (#5011); P1 SDK macros (#4595); typed charts (#5010) | Spec amendments for partial-frame recovery; security/channel hardening | Multi-framework quickstart release; model-string refresh (#9004) |

json-render shows no observable activity or direction in this window.

## 5. Community Momentum & Maturity

- **CopilotKit — most momentum, growing debt.** Highest volume (29 PRs), an influx of polished first-time-contribution fixes, and the only merges today. But the backlog is aging badly: #8309 (~51 days), the 5–7-week docs stack, and #8686 (a 112k-connections/day fix waiting ~24 days).
- **a2ui — fastest community response, slowest maintainer throughput.** Same-day community fix PRs for both new SwiftUI bugs and explicit user enthusiasm, plus strong external adoption signals — yet 0 issues closed, 12 of 18 items still `needs-triage`, and the a2a-sdk 1.x series closed *unmerged*, leaving a real user need unresolved.
- **OpenUI — small, high-signal, zero throughput.** One power user's systematic, repro-grade parser QA pass defines the day. Stabilization phase; the open question is review capacity vs. holiday lull.
- **json-render — no measurable community.** Dormant in this window.

Cross-cutting maturity marker: no project released, and fix PRs age 4–51 days everywhere. a2ui is uniquely in **net-negative delivery** (PRs closed without merging).

## 6. Trend Signals

1. **Streaming is the correctness battleground.** Bugs cluster around token-by-token LLM output — partial-frame parsing (OpenUI), pending states (a2ui), run-event ordering (CopilotKit). Deterministic, error-tolerant handling of incomplete input is the price of admission for production generative UI.
2. **Documentation is becoming an API.** `llms-full.txt`, `.md` mirrors, and machine-readable catalog URIs are consumed by agents at production volume — doc infrastructure is now a runtime surface, not marketing collateral.
3. **Polyglot support multiplies correctness cost.** Both a2ui (3 languages) and CopilotKit (5 runtimes) are paying a parity tax; expect investment in cross-language conformance suites or consolidation.
4. **Protocol layering is converging.** CopilotKit integrating A2UI while consuming AG-UI/MCP suggests protocols are becoming the substrate beneath frameworks — framework choice and protocol choice are decoupling.
5. **Model lifecycle is an operational risk.** Retired model strings silently broke 16 starter examples (#9004) — version-drift management is now a developer-experience responsibility.
6. **Typed structured binding is displacing free-form authoring.** a2ui's typed charts catalog (agents bind data instead of hand-writing Vega-Lite) points toward constrained, validated generation over open-ended output.

**For technical decision-makers:** choose by posture — a2ui for protocol-level, multi-platform rendering; OpenUI for React-embedded DSL with channel reach; CopilotKit for polyglot production frameworks with gateway integration. For contributors, all three are contribution-friendly but merge-slow; well-scoped single-fix PRs (CopilotKit's external wave) land most reliably. **Watch early January:** whether the accumulated fix queues merge and releases ship will separate holiday lull from genuine capacity limits.

---

## Per-Project Reports

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui Project Digest — 2026-12-31

## 1. Today's Overview

a2ui sustained steady, community-driven activity over the last 24 hours: 7 issues (all open, 0 closed) and 11 PRs (8 open, 3 closed) were updated, with **no new release published**. The day's standout pattern was responsiveness — two SwiftUI bugs filed on 2026-12-30 ([#5042](https://redirect.github.com/a2ui-project/a2ui/issues/5042), [#5043](https://redirect.github.com/a2ui-project/a2ui/issues/5043)) received same-day fix PRs ([#5044](https://redirect.github.com/a2ui-project/a2ui/pull/5044), [#5045](https://redirect.github.com/a2ui-project/a2ui/pull/5045)) from a different contributor, and two docs-infra PRs addressed agent-facing 404s and broken PR previews. The 3 closed PRs were all from a single stalled Python a2a-sdk 1.x compatibility series, closed without merging — a net loss for that effort. Overall health is moderate-to-good: inflow is healthy and community fixes are fast, but maintainer throughput lags (12 of 18 updated items still carry `needs-triage`, several PRs aging in `needs review`), and no release shipped in this window.

## 2. Releases

No new releases today. Note: the open PR [#5011](https://redirect.github.com/a2ui-project/a2ui/pull/5011) carries a breaking-change marker (`feat(agent)!`), suggesting a planned API change in an upcoming version.

## 3. Project Progress

**Closed today (not merged):**
- [#2337](https://redirect.github.com/a2ui-project/a2ui/pull/2337), [#2363](https://redirect.github.com/a2ui-project/a2ui/pull/2363), [#2364](https://redirect.github.com/a2ui-project/a2ui/pull/2364) — WillBeebe's stacked series bringing Python agent SDK compatibility with a2a-sdk 0.3/1.x (dual-compat `Part` helpers, 1.x CI, ADK sample cleanup). All sat in `waiting-for-author-response` since August and were closed 2026-12-30, apparently unmerged; the published `a2ui-agent-sdk` remains pinned to `a2a-sdk<0.4.0`.

**Features advancing (open, updated today):**
- [#5011](https://redirect.github.com/a2ui-project/a2ui/pull/5011) — implements the "catalog mark" approach from [#4046](https://redirect.github.com/a2ui-project/a2ui/issues/4046) to check catalog-marked template arguments in `RendererState` (breaking change).
- [#4731](https://redirect.github.com/a2ui-project/a2ui/pull/4731) — `web_core` Zod conversion now handles arguments-level `oneOf`/`anyOf`/`not` (rows 3–5 of #3998; `needs review` since 2026-12-11).
- [#4946](https://redirect.github.com/a2ui-project/a2ui/pull/4946) — exports `coerceToString` through the public Dart facade, closing #4230.
- [#5010](https://redirect.github.com/a2ui-project/a2ui/pull/5010) — new typed Charts catalog (`LineChart`/`PieChart`, v1.0 + v0.9) so agents bind structured data instead of authoring Vega-Lite.
- [#5046](https://redirect.github.com/a2ui-project/a2ui/pull/5046) / [#5047](https://redirect.github.com/a2ui-project/a2ui/pull/5047) — docs-site fixes driven by real request logs (catalog URI 404s, `llms-full.txt` links, `.md` mirrors for agents) and restoring PR previews from GitHub Pages after the Firebase Hosting move.

## 4. Community Hot Topics

| Item | Comments | Topic |
|---|---|---|
| [#4046](https://redirect.github.com/a2ui-project/a2ui/issues/4046) | 6 | De-specialize `formatString`; custom catalog functions |
| [#3998](https://redirect.github.com/a2ui-project/a2ui/issues/3998) | 4 | TS/Python/Dart validation divergence |
| [#4626](https://redirect.github.com/a2ui-project/a2ui/issues/4626) | 3 | Express check-shape error diagnostics |
| [#4670](https://redirect.github.com/a2ui-project/a2ui/issues/4670), [#4595](https://redirect.github.com/a2ui-project/a2ui/issues/4595) | 2 each | Async pending states; SDK macros |

- **#4046** is the day's most active thread: a design discussion on moving `formatString` from privileged protocol handling to a plain catalog function, enabling third parties to define equally powerful custom catalog functions. Consensus favored the "catalog mark," now implemented in [#5011](https://redirect.github.com/a2ui-project/a2ui/pull/5011). Underlying need: **catalog extensibility**.
- **#3998** reflects demand for **cross-language behavioral parity** — TS (Zod) validates differently than Python/Dart, which matters to multi-language agent teams.
- **#4626** and **#4595** both point to **authoring ergonomics**: clearer compiler errors and a typesafe macro/builder API.
- Strong adoption signal: [#5046](https://redirect.github.com/a2ui-project/a2ui/pull/5046) was motivated by ~700 requests/day of agents and HTTP clients 404ing on `specification/v0_9/catalog.json` — tools are programmatically consuming the a2ui spec at meaningful volume.

## 5. Bugs & Stability

Ranked by severity:

1. **[#3998](https://redirect.github.com/a2ui-project/a2ui/issues/3998)** (P2, bug, open since 2026-11-05) — `web_core`'s JSON Schema→Zod conversion drops/mishandles keywords, so TypeScript validates function arguments differently from Python and Dart. Broadest correctness impact of the day. Fix in progress: [#4731](https://redirect.github.com/a2ui-project/a2ui/pull/4731) (open, needs review) plus referenced #4057; no single PR closes it yet.
2. **[#5042](https://redirect.github.com/a2ui-project/a2ui/issues/5042)** (new today) — SwiftUI Slider widens ranges narrower than 0.001 (e.g., `0...0.0005` → `0...0.001`), allowing selections outside the declared range — a **data-correctness** bug in the control. Fix PR exists same day: [#5044](https://redirect.github.com/a2ui-project/a2ui/pull/5044).
3. **[#5043](https://redirect.github.com/a2ui-project/a2ui/issues/5043)** (new today) — `spaceAround` behaves identically to `spaceEvenly` in unweighted Row/Column — a **visual fidelity** bug. Fix PR exists same day: [#5045](https://redirect.github.com/a2ui-project/a2ui/pull/5045).

Infrastructure: docs-site 404s on spec/catalog URIs and `llms-full.txt` links affect agent/validator consumers; fixed by open PR [#5046](https://redirect.github.com/a2ui-project/a2ui/pull/5046). Note: 0 of 7 issues were closed today — all fixes remain unmerged.

## 6. Feature Requests & Roadmap Signals

- **[#4595](https://redirect.github.com/a2ui-project/a2ui/issues/4595)** (P1 — the only P1 in today's set): macros in TS/Python agent SDKs, already backed by a blueprint (`typesafe_builder_api.blueprint.md`) and published docs. **Strongest next-version candidate.**
- **[#4046](https://redirect.github.com/a2ui-project/a2ui/issues/4046) + [#5011](https://redirect.github.com/a2ui-project/a2ui/pull/5011)** (breaking): catalog-marked template argument checking — deliberate API evolution likely gated to a future minor/major release.
- **[#5010](https://redirect.github.com/a2ui-project/a2ui/pull/5010)**: typed charts catalog, targeting both v1.0 and v0.9 protocol users.
- **[#4670](https://redirect.github.com/a2ui-project/a2ui/issues/4670)**: pending states for async values + Lit fallbacks — renderer maturity for streaming agents.
- **[#4626](https://redirect.github.com/a2ui-project/a2ui/issues/4626)**: named-cause diagnostics for malformed checks.

**Prediction:** macros support (P1) and the #5011 breaking change appear closest to landing; the charts catalog and #4731 (parity fix) are plausible riders in the next release.

## 7. User Feedback Summary

- **Positive sentiment:** WillBeebe on [#2337](https://redirect.github.com/a2ui-project/a2ui/pull/2337): *"I've been using A2UI a lot, it's lovely"*, contributing specifically to "bring A2UI to a wider audience" — though that compatibility need is now unmet after closure.
- **Pain points:** cross-language validation inconsistency (#3998); renderers unable to show pending/fallback states for async values (#4670); cryptic Express compiler errors (#4626); hard-coded `formatString` limiting custom catalogs (#4046); Dart facade hiding useful helpers (#4230→#4946); SwiftUI layout/control fidelity (#5042, #5043); agent-facing docs 404s (#5046).
- **Use cases observed:** first-party ADK samples (restaurant finder), agents hand-authoring Vega-Lite (motivating typed charts), Lit-based renderers, spec validation by coding agents against a2ui.org.
- **Net read:** an engaged, constructive community with fast bug response; dissatisfaction concentrates on review latency and the abandoned Python a2a-sdk 1.x compatibility path.

## 8. Backlog Watch

- **a2a-sdk 1.x compat (Python):** with [#2337](https://redirect.github.com/a2ui-project/a2ui/pull/2337)/[#2363](https://redirect.github.com/a2ui-project/a2ui/pull/2363)/[#2364](https://redirect.github.com/a2ui-project/a2ui/pull/2364) closed unmerged, the `a2a-sdk<0.4.0` pin stands. Maintainers should decide: revive this work or land an in-house solution — the user need outlives the closed PRs.
- **[#4731](https://redirect.github.com/a2ui-project/a2ui/pull/4731):** ~3 weeks in `needs review`, blocking progress on P2 bug #3998.
- **[#4046](https://redirect.github.com/a2ui-project/a2ui/issues/4046):** open since 2026-11-07 with design consensus reached and [#5011](https://redirect.github.com/a2ui-project/a2ui/pull/5011) waiting — needs triage/review to unblock the breaking change.
- **[#3998](https://redirect.github.com/a2ui-project/a2ui/issues/3998):** open since 2026-11-05, P2, still `needs-triage` despite partial fixes in flight.
- **[#4946](https://redirect.github.com/a2ui-project/a2ui/pull/4946):** `needs review` since 2026-12-22; small, low-risk, quick win.
- **Triage queue:** 12 of 18 items updated today (6 issues, 6 PRs) still carry `needs-triage` — the automated first-line handling pipeline is absorbing traffic, but human triage is the bottleneck.

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI Project Digest — 2026-12-31

**Repository:** [thesysdev/openui](https://github.com/thesysdev/openui) | Generative UI toolkit for AI agents (language core, React bindings, channels, CLI)

---

## 1. Today's Overview

OpenUI shows steady **inbound** activity with zero **outbound** delivery: 4 open issues and 3 open PRs were updated in the last 24 hours, but nothing was merged, closed, or released. The day's signal is heavily concentrated in the `lang-core` parser — three detailed bug reports (all filed 2026-12-30 by [harelsaragoptibus](https://github.com/harelsaragoptibus)) read like a systematic QA/fuzzing pass covering streaming partial frames, variable scoping, and reactive query invalidation. Two fix PRs ([#2102](https://redirect.github.com/thesysdev/openui/pull/2102), [#2117](https://redirect.github.com/thesysdev/openui/pull/2117)) were touched today, suggesting active review, though neither has landed. **Activity assessment: moderate triage load, low delivery throughput — the project is in a stabilization/bug-fixing phase.**

## 2. Releases

No new releases in this period, and no releases appear in the project's release feed. Note that issues reference published npm versions (`@openuidev/react-ui@0.20.7`, `@openuidev/react-lang@1.4.0`), so versioning likely flows through npm rather than GitHub Releases — GitHub release tracking may understate actual shipping cadence.

## 3. Project Progress

**No PRs were merged or closed today.** Three open fixes advanced (received updates), covering three different subsystems:

- **[PR #2102](https://redirect.github.com/thesysdev/openui/pull/2102)** — `fix(lang-core): quote member fields in jsonToOpenUI` (updated 2026-12-31). Fixes JSON→OpenUI interop where `$user."first-name"` degraded to subtraction (`$user.first - name`); aligns member-field quoting with object-key rules per `spec/language.md` §1.5. Advances **language/JSON interop correctness and spec conformance**.
- **[PR #2117](https://redirect.github.com/thesysdev/openui/pull/2117)** — `fix(channels): keep intraword underscores as text in Telegram richText` (updated 2026-12-31). Adopts CommonMark-style rules so `MAX_RETRIES`/`API_KEY` no longer render as broken italics; closes [#2113](https://redirect.github.com/thesysdev/openui/issues/2113). Advances **channel rendering fidelity**.
- **[PR #2073](https://redirect.github.com/thesysdev/openui/pull/2073)** — `fix(cli): harden OAuth loopback callback` (updated 2026-12-30). Binds the callback server to `127.0.0.1`, adds/verifies an OAuth `state` parameter (CSRF), and HTML-escapes `errorHtml()` (XSS). Advances **CLI auth security**.

**Net:** fixes are authored and alive but aging open (4–7 days each) — merge latency is the current bottleneck.

## 4. Community Hot Topics

Ranked by engagement:

- **[Issue #2059](https://redirect.github.com/thesysdev/openui/issues/2059)** (2 comments, open 9 days) — duplicate React keys in `ListedSources` with React 19 + streaming toggling. Updated 2026-12-30, indicating ongoing back-and-forth.
- **[Issue #2126](https://redirect.github.com/thesysdev/openui/issues/2126)** (1 comment, filed 2026-12-30) — parser bracket consumption; discussion started within a day.
- **[PR #2102](https://redirect.github.com/thesysdev/openui/pull/2102) / [PR #2117](https://redirect.github.com/thesysdev/openui/pull/2117)** — both updated today, likely review cycles (comment counts unavailable in this snapshot).

**Underlying needs:** 3 of 4 issues target `lang-core` from a single author in one day, all touching how the parser handles **incomplete/streamed programs**. The community's core requirement is deterministic, error-tolerant parsing of token-by-token LLM output — the first-class scenario for generative UI. The recurring citation of `spec/language.md` shows the community is converging on **spec conformance as the quality bar**.

## 5. Bugs & Stability

All four open issues are bugs; **no fix PRs are linked to any of them yet**. Ranked by severity:

1. **HIGH — [Issue #2126](https://redirect.github.com/thesysdev/openui/issues/2126)** (lang-core): a missing operand before `)`/`]`/`}` causes the parser to swallow the closing bracket, leaving containers to absorb subsequent tokens — including during **valid streaming** when a frame ends mid-key. Structural corruption of mid-stream renders. *No fix PR.*
2. **HIGH (data correctness) — [Issue #2125](https://redirect.github.com/thesysdev/openui/issues/2125)** (lang-core): when a query and a dependent query both get new arguments, the dependent query's tool is called once with the **new state value + stale first-query result** before being called correctly — risking transient wrong data and wasted tool calls. *No fix PR.*
3. **MEDIUM — [Issue #2124](https://redirect.github.com/thesysdev/openui/issues/2124)** (lang-core): `@Each` silently returns an empty list when the loop variable shadows the statement holding the list — no error, `meta.unresolved` empty. **Silent wrong output** is a trust risk, though the trigger is narrow with a trivial rename workaround. *No fix PR.*
4. **MEDIUM-LOW — [Issue #2059](https://redirect.github.com/thesysdev/openui/issues/2059)** (react-ui): duplicate React keys for repeated/empty URLs in `ListedSources` on `@openuidev/react-ui@0.20.7` + React 19. Dev-mode warnings with potential production reconciliation glitches. *Open 9 days; no fix PR.*

## 6. Feature Requests & Roadmap Signals

No explicit feature requests in this window — **100% of new issues are correctness bugs**, itself a signal of a maturing core being pushed to its edges. Predictions:

- **Parser robustness is the dominant theme** (#2124/#2125/#2126): expect `spec/language.md` amendments and error-tolerant handling of partial/streamed frames (e.g., missing-operand recovery) in the next language iteration.
- **Likely next release contents** (once PRs merge): a `lang-core` patch bundling [#2102](https://redirect.github.com/thesysdev/openui/pull/2102) (member-field quoting) and probable fixes for #2126/#2124; a `react-ui` patch for #2059; a channels patch for Telegram underscores. #2102 and #2117 are closest to shipping given today's review activity.
- **Security hardening** ([#2073](https://redirect.github.com/thesysdev/openui/pull/2073)) and **channel parity** ([#2117](https://redirect.github.com/thesysdev/openui/pull/2117)) hint at a broader hardening milestone.

## 7. User Feedback Summary

- **Pain points:** streaming correctness under partial input (#2059, #2126); *silent* failures with no diagnostics (#2124); interop edge cases — special-character JSON fields (#2102) and intraword underscores in Telegram (#2113/#2117); OAuth callback weaknesses in the CLI (#2073).
- **Use cases observed:** embedding generative UI in React 19 apps via `@openuidev/react-ui`; multi-query reactive data binding; Telegram as a delivery channel; CLI-based auth flows.
- **Tone:** highly technical, repro-driven reports with exact program listings and pinned package versions — an engaged power-user/tester base. Dissatisfaction targets **correctness edges, not missing capability**; no complaints about docs, API design, or direction in this window.

## 8. Backlog Watch

- **[Issue #2059](https://redirect.github.com/thesysdev/openui/issues/2059)** — open 9 days (since 2026-12-22), 2 comments, no linked fix. The longest-lived item in this snapshot; needs triage or a fix branch in `react-ui`.
- **[PR #2073](https://redirect.github.com/thesysdev/openui/pull/2073)** — open 7 days; **security-relevant** (CSRF via missing `state`, all-interface bind, XSS in error pages). Security PRs warrant expedited maintainer review.
- **[PR #2102](https://redirect.github.com/thesysdev/openui/pull/2102)** (5 days) and **[PR #2117](https://redirect.github.com/thesysdev/openui/pull/2117)** (4 days) — both updated today, awaiting merge decisions; they block the corresponding issue closures.
- **Fresh queue:** #2124/#2125/#2126 (filed 2026-12-30) need initial triage; given the reporter's systematic style, more parser findings may follow — a **batched response (spec clarification + parser hardening PR)** would be the efficient play.

---

**Health verdict:** Engaged contributors, high-quality bug reports, and healthy subsystem coverage (lang-core, react-ui, channels, CLI) — but merge/release throughput is at zero for the window. Watch whether the three open fixes land in early January; that will determine whether this is a normal holiday-week lull or a review-capacity bottleneck.

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit Project Digest — 2026-12-31

## 1. Today's Overview

CopilotKit closed out 2026 with a **PR-heavy, issue-light day**: 29 pull requests saw activity (25 open, 4 merged/closed) versus only 2 open issues, and **no releases were published**. The day's work is dominated by two clusters: a wave of external contributors submitting well-scoped bug fixes (notably around UTF-16 surrogate-pair truncation and tool-call lifecycle correctness), and prolific maintainer `jpr5` landing fixes across the polyglot runtimes (Python, Ruby, .NET, Go) and the Intelligence gateway integration. A large 7-PR documentation rework by `tylerslaton` (open since mid-November) continues to see activity without merging, making it the project's most visible backlog item. Overall project health looks solid — contribution volume is strong and fix quality is high — but the absence of a release amid this many accumulated fixes, plus ~25 open PRs awaiting review, suggests release and review throughput are the current bottlenecks.

## 2. Releases

No new releases in this reporting window. With ~10+ merged/closed fix PRs accumulated (runtime, MCP middleware, multi-runtime tool-call scoping), a patch release appears due.

## 3. Project Progress

**Closed/merged today (of 4 total; 3 visible in sample):**

- [#9011 — fix(runtime): keep run events until Intelligence accepts them](https://redirect.github.com/CopilotKit/CopilotKit/pull/9011) (closed 12-31). The Intelligence runner now retains and re-sends refused event batches instead of dropping them — a data-loss fix for run telemetry.
- [#9008 — fix(runtime): run only MCP tool calls issued in the current run (Python, Ruby, .NET, Go)](https://redirect.github.com/CopilotKit/CopilotKit/pull/9008) (closed 12-30). Corrects the MCP Apps middleware replaying every historical open UI tool call regardless of run outcome.
- [#9009 — fix(runtime-ruby): track MCP tool calls per run](https://redirect.github.com/CopilotKit/CopilotKit/pull/9009) (closed 12-30). `RUN_ERROR` no longer blocks MCP tool calls of later successful runs in the same stream.

**In-flight progress:**

- **Docs overhaul stack** ([#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432), [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483), [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486), [#8543](https://redirect.github.com/CopilotKit/CopilotKit/pull/8543)): per-framework quickstarts (Vue, Angular, React Native, React SPA), search result ranking, and a Railway preview base PR — all updated today, still unmerged.
- **New fix PRs from first-time contributors**: [#9014](https://redirect.github.com/CopilotKit/CopilotKit/pull/9014) (Unicode-safe 4xx log truncation), [#9013](https://redirect.github.com/CopilotKit/CopilotKit/pull/9013) (surrogate-safe Slack truncation), [#9010](https://redirect.github.com/CopilotKit/CopilotKit/pull/9010) (Go runtime skips already-answered MCP calls).

## 4. Community Hot Topics

Comment counts are unavailable in this dataset (`undefined` for all PRs; both issues have 1 comment each), so activity is assessed by update recency and author breadth:

- **Surrogate-pair truncation cluster (3 PRs)**: [#9013](https://redirect.github.com/CopilotKit/CopilotKit/pull/9013), [#8960](https://redirect.github.com/CopilotKit/CopilotKit/pull/8960) (fixes #8930), [#9014](https://redirect.github.com/CopilotKit/CopilotKit/pull/9014). Three distinct contributors independently fixed the same class of bug — UTF-16 code-unit slicing splitting emoji into lone surrogates in Slack output and structured logs. *Underlying need:* reliable multi-byte text handling as CopilotKit's Slack channel integration matures. Maintainers will likely need to dedupe #9013 vs #8960.
- **MCP tool-call lifecycle cluster**: [#9008](https://redirect.github.com/CopilotKit/CopilotKit/pull/9008), [#9009](https://redirect.github.com/CopilotKit/CopilotKit/pull/9009), [#9010](https://redirect.github.com/CopilotKit/CopilotKit/pull/9010), [#8949](https://redirect.github.com/CopilotKit/CopilotKit/pull/8949), [#8896](https://redirect.github.com/CopilotKit/CopilotKit/pull/8896). *Underlying need:* correct exactly-once tool-call semantics across all five runtimes — the single most active engineering theme this week.
- The volume of polished one-fix PRs from external newcomers (with courteous write-ups, e.g., #8949) is consistent with bounty-driven or community-sprint participation — a healthy engagement signal.

## 5. Bugs & Stability (ranked by severity)

| Rank | Issue/PR | Problem | Fix status |
|---|---|---|---|
| 1 | [#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686) (open since 12-07) | Self-hosted runtime retried a 403-refused handshake to the managed Intelligence gateway **~112k times/day for 2 months** (placeholder `ck_dummy_` key) | Fix PR exists, **open ~24 days** — needs priority |
| 2 | [#9004](https://redirect.github.com/CopilotKit/CopilotKit/issues/9004) (issue, open) | **16 starter examples** under `examples/integrations` default to `anthropic:claude-sonnet-4-5`, retired Nov 30 → new-user onboarding breaks at first message | **No fix PR visible yet** |
| 3 | [#8949](https://redirect.github.com/CopilotKit/CopilotKit/pull/8949), [#8896](https://redirect.github.com/CopilotKit/CopilotKit/pull/8896), [#9010](https://redirect.github.com/CopilotKit/CopilotKit/pull/9010) (open) | Frontend tool calls silently dropped on repeat turns; threads become permanently unusable after an unanswered tool call; duplicate side-effect re-execution in Go runtime | Fix PRs open, awaiting merge |
| 4 | [#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811) (open since 12-15) | `RUN_FINISHED` emitted before final state when a LangGraph stream closes early (`@ag-ui/langgraph` 0.0.46) | Fix = dependency bump to 0.0.49; open 16 days |
| 5 | [#9013](https://redirect.github.com/CopilotKit/CopilotKit/pull/9013), [#8960](https://redirect.github.com/CopilotKit/CopilotKit/pull/8960), [#9014](https://redirect.github.com/CopilotKit/CopilotKit/pull/9014) (open) | Emoji/astral characters mangled into replacement glyphs by naive `.slice()` truncation in Slack paths and harness logs | Fix PRs open |
| 6 | [#9007](https://redirect.github.com/CopilotKit/CopilotKit/pull/9007) (open) | `formatDate` shifts ISO date-only strings back one day for timezones west of UTC | Fix PR open |
| — | [#9011](https://redirect.github.com/CopilotKit/CopilotKit/pull/9011) (closed) | Run events dropped when Intelligence refused batches | **Fixed/closed today** |

## 6. Feature Requests & Roadmap Signals

- **[#9012 — CopilotPopup draggable support](https://redirect.github.com/CopilotKit/CopilotKit/issues/9012)**: the only new feature request today. Small, well-scoped UI enhancement — a realistic candidate for a near-term minor release.
- **Docs signals**: the 7-PR stack ([#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432), [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)) betrays a roadmap investment in **first-class Vue / Angular / React Native support** — every frontend × framework combination getting a real quickstart.
- **Integration signals**: [#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354) (A2UI backend auto-injection docs) and [#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811) (AG-UI LangGraph bump) indicate deepening AG-UI/A2UI protocol work; the Slack channel fixes show channel integrations being hardened for production.
- **Prediction for next release**: a patch bundling the MCP tool-call scoping fixes (#9008/#9009), the Intelligence event-retention fix (#9011), and the date-format fix (#9007); the model-string refresh for #9004 is a low-effort, high-visibility fix likely to land quickly. A larger minor release carrying the docs rework and multi-framework quickstarts follows once the stack merges.

## 7. User Feedback Summary

- **Pain points (real, reported by users/contributors):** broken first-run experience from retired model strings in starters (#9004); Slack replies with mangled emoji near truncation boundaries (#8960/#9013); duplicated tool work re-executing user actions (#9010, #9008); conversations bricking after one unanswered tool call (#8896); poor site search and framework-specific docs gaps (#8432, #8486).
- **Use cases in evidence:** self-hosted runtime deployments (#8686), Slack-channel agents (three separate PRs), HITL workflows with MCP Apps, LangGraph and Mastra integrations, and Vue/React Native frontends.
- **Sentiment:** notably positive and constructive — contributors explicitly praise code traceability ("Thank you for the careful handling already in this middleware, it made the problem easy to trace" in #8949), and both new issues follow the issue templates diligently. Dissatisfaction is mild and operational (docs discoverability, example freshness) rather than architectural.

## 8. Backlog Watch

- **[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) — Python quickstart setup + security docs fix** (open since 11-10, **~51 days**). Includes substantive security guidance (fail-closed `authorization_scope_resolver`, loopback binding) that shouldn't stall this long.
- **The docs stack**: [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) (11-17), [#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354) (11-11), [#8382](https://redirect.github.com/CopilotKit/CopilotKit/pull/8382) (11-12), [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) (11-17), [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) (11-19), [#8543](https://redirect.github.com/CopilotKit/CopilotKit/pull/8543) (11-23) — a 7-PR stacked series open 5–7 weeks. [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) is explicitly a "do not merge" Railway preview base and will need eventual cleanup.
- **[#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686)** — the highest-severity operational fix (112k failed connections/day) has waited ~24 days; deserves expedited review.
- **[#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811)** — a trivial dependency bump open 16 days despite fixing premature `RUN_FINISHED` for LangGraph users.
- **Issue hygiene is good** — both open issues received a same-day/next-day reply (1 comment each); no stale-issue problem is visible in this window.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/linqinghao/agents-radar).*