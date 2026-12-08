# Generative UI Ecosystem Digest 2026-12-08

> Issues: 55 | PRs: 140 | Projects covered: 4 | Generated: 2026-12-08 10:18 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## Cross-Ecosystem Comparison

# Generative UI Ecosystem — Cross-Project Comparison Report (2026-12-08)

## 1. Ecosystem Overview

The generative UI space is stratifying into complementary layers rather than head-to-head competitors: **a2ui** operates at the protocol/specification layer, **json-render** supplies rendering primitives, and **OpenUI** and **CopilotKit** ship end-to-end product frameworks. All four are converging on the same architectural commitments — MCP-based agent tool integration, rendering surfaces beyond the browser, and hardening against untrusted, LLM-authored payloads. Raw activity is uniformly high (13–73 artifacts touched per project in 24h), but the shared constraint across the ecosystem is now **maintainer review capacity, not contribution volume**. Notably, layering is already observable in production: CopilotKit's Angular generative UI path builds on `@a2ui/web_core`, making a2ui's protocol health a direct upstream dependency for a major framework.

## 2. Activity Comparison (last 24h)

| Metric | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| Issues touched | 23 | 8 | 1 | 23 |
| Issues closed | 4 | 1 | 1 | 17 |
| Issue close rate | ~17% | ~13% | n/a (n=1) | **~74%** |
| PRs touched | 50 | 29 | 13 | 48 |
| PRs merged/closed | 4 | 14 | 11 | 11 |
| PR merge rate | ~8% | ~48% | **~85%** | ~23% |
| Open PR backlog | **46** | 15 | 2 | 37 |
| Releases | 0 | **6** (lang-core 1.3.0 wave, server 0.7.0) | 0 (tag imminent) | 1 (angular v0.7.0) |

**Read:** CopilotKit leads issue throughput; OpenUI leads release velocity; json-render leads merge efficiency at small scale; a2ui has the largest inflow and the largest unreviewed backlog — including a security-relevant ReDoS fix (#4360, open since Nov 22).

## 3. Shared Feature Directions

| Direction | Projects | Evidence |
|---|---|---|
| **MCP as agent-tool integration surface** | OpenUI, json-render, CopilotKit | OpenUI #1866 (multi-modal MCP tool results rendering as null); json-render #527 (TUI cross-process MCP control); CopilotKit v0.7.0 (MCP Apps display) |
| **Rendering beyond the browser** | All (web); native: OpenUI, a2ui; terminal: json-render; embedded: a2ui | a2ui #4664 (LVGL/ESP32 renderer); `@json-render/tui` (16-widget terminal package); OpenUI SwiftUI/Jetpack Compose 1.3.0 on Maven Central/SPM |
| **SSR / server-side evaluation** | json-render (delivered), OpenUI (in flight) | json-render #537–#544 (`evaluateStaticSpec` + `/server` entries across 7 packages, closing #369); OpenUI `server@0.7.0` (`generateSystemPrompt`) + Python server PR #1742 |
| **Hardening untrusted model-generated payloads** | a2ui, json-render, CopilotKit | a2ui #4236 (ReDoS), #2420 (memory amplification, open since Aug); json-render #545 (TUI template memory exhaustion); CopilotKit #8434 (Ask AI security guard), #8309 (fail-closed authorization) |
| **Model-facing output conformance & evals** | All four | a2ui #4609 (~19% of LLM outputs fail on id format) + eval overhaul #4645–#4648; OpenUI #1532 (grammar fixtures), #1867 (prompt routing); CopilotKit prompt infrastructure; json-render `SKILL.md` agent skills |
| **Angular generative-UI parity wave** | CopilotKit, OpenUI, a2ui | CopilotKit angular v0.7.0; OpenUI `angular-lang` 1.3.0; a2ui #4009 (P1 unified `<a2ui-surface>` selector, under-attended) |

## 4. Differentiation Analysis

| Project | Layer / Positioning | Technical Approach | Target Users | Key Constraint |
|---|---|---|---|---|
| **a2ui** | Protocol layer, post-v1.0 hardening | Spec-first: strict catalog validation, cross-implementation parity (TS/Dart/Swift/Python + community renderers down to MCUs) | Renderer implementers, hosts doing history replay, downstream frameworks (incl. CopilotKit) | Review bottleneck (46:4 PR ratio); spec-level gaps (#2932 ephemeral surfaces) |
| **OpenUI** | Product framework on release-train cadence | Unified `lang-core` renderer runtime across 4 web frameworks + native; OpenUI Lang as IR | App developers on TanStack AI / OpenAI SDK stacks | Correctness of freshly shipped paths (#1866, #1821); external-PR triage friction |
| **json-render** | Rendering primitives (Vercel Labs) | `evaluateStaticSpec` as a pure, framework-agnostic core; JSONL protocol for terminal agents | TypeScript power users, Next/TanStack Start devs, agent CLI builders | Bus factor (~85% of window PRs from one maintainer); 11 merged PRs unreleased |
| **CopilotKit** | Full-stack copilot framework, commercial maturity | React-first + new Angular parity; HITL interrupts, voice, streaming, migration tooling, bundle discipline | Product teams embedding production copilots (voice, enterprise, Shadow DOM) | Review latency on 10-PR docs stack and 40-day-old external core PRs (#8075/#8076) |

A notable emerging split: **OpenUI is exploring "graduation"** of generated UI into owned code (#1817, `toJSX` export), while **a2ui** addresses the same lifecycle concern from the spec side (#2932, stateful vs. one-shot surfaces across history replay).

## 5. Community Momentum & Maturity

- **CopilotKit — most mature community.** 74% same-window issue closure, high-quality reproducible reports (virtualization, streaming, bundle size), active moderation, and proactive deprecation management (whisper-1 retirement #8704 → same-day fix #8705). Burn-down of July–September bugs today signals retention-positive maintenance.
- **OpenUI — fastest healthy iteration.** Six coordinated releases, a regression in yesterday's merges fixed within a day (#1852–#1854 → #1871), and a self-sufficient plugin ecosystem (#1872→#1873). Duplicate Flashcard PRs (#1781/#1860/#1861) reveal triage friction, not disengagement.
- **a2ui — strongest inflow, weakest resolution.** Ecosystem renderers arriving from .NET to ESP32, and sophisticated contributors (retz8's five breaking-change PRs, mogera551's coherent 7-request batch), but 2–5-week review delays on security-relevant and breaking work risk contributor attrition.
- **json-render — quiet but productive.** Code-first community (issue tracker nearly silent; engagement expressed via PRs). Community fix #490 sits 20 days unreviewed; single-contributor concentration is the dominant structural risk.

## 6. Trend Signals

1. **MCP is the default integration surface for tool-calling UIs** (3 of 4 projects). *Implication:* treat MCP multi-modal result handling and MCP-controlled rendering as baseline requirements, not differentiators.
2. **AI-native maintenance is real.** Agent-filed issues/PRs (a2ui #4613/#4665, CopilotKit #8704 + AGENTS.md skills conventions, vercel[bot] fix #545) show agents participating in the dev loop. *Implication:* invest in machine-readable contribution norms and agent skills documentation.
3. **Model output is untrusted input.** ReDoS (#4236), memory amplification (#2420), and template exhaustion (#545) all exploit LLM-authored payloads. *Implication:* budget and validate execution of model-generated logic (regex, indices, templates) as you would user input.
4. **Static evaluation is becoming a reusable primitive.** json-render's `evaluateStaticSpec` powering both SSR and TUI suggests headless/PDF/test targets next; a2ui's host-side replay problems (#2932) push the same direction. *Implication:* architect renderers around a pure evaluation core decoupled from any single surface.
5. **Reliability of LLM-authored UI is now measured, not assumed.** a2ui's eval overhaul and the 19% id-format failure rate (#4609) mark the shift from prompt folklore to evals. *Implication:* build format-conformance evals into CI for any model-facing schema.
6. **Production-adoption signals dominate feedback.** KV-cache-aware prompt routing (OpenUI #1867), 214 kB bundle fixes (CopilotKit #7423), long-thread virtualization, and migration tooling indicate cost-, perf-, and maintenance-sensitive deployments. *Implication:* optimize for inference cost and upgrade paths, not just demo fidelity.
7. **A protocol/product stack is forming.** CopilotKit's dependence on `@a2ui/web_core` (with version skew: a2ui at 0.17.0 vs. previously pinned 0.10.4) makes upstream protocol health a supply-chain concern. *Implication:* framework adopters should track protocol-layer release cadence and review capacity as dependency risk.

**Bottom line:** contribution supply now exceeds review demand across the entire ecosystem — the projects that convert review capacity into release cadence (OpenUI, CopilotKit) are compounding community trust, while a2ui and json-render hold strategically important positions whose velocity is gated on a small number of maintainers.

---

## Per-Project Reports

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui Project Digest — 2026-12-08

---

## 1. Today's Overview

a2ui shows sustained, high-volume activity with **73 items touched in the last 24 hours** (23 issues, 50 PRs), though the resolution rate remains the project's main pressure point: 19 open issues and 46 open PRs versus only 4 closed issues and 4 resolved PRs. No new releases shipped today; the project remains in a post-v1.0 hardening phase (current ecosystem versions referenced: `web_core` 0.17.0, `a2ui_core` 0.10.0, `a2ui_flutter` 0.6.0, Python `a2ui-agent-sdk` 0.5.0). Two workstreams dominate: maintainer **gspencergoog's** four-PR evaluation-infrastructure overhaul (filed Dec 7) and contributor **retz8's** breaking-change validation-hardening series for `web_core`, much of which has sat in "needs review" for 2–4 weeks. Community inflow is healthy — new ecosystem renderers for microcontrollers and a CLI improvement PR arrived today — but the 46:4 open-to-resolved PR ratio signals a growing review bottleneck.

---

## 2. Releases

No new releases today. No release data available for recent history. Current package versions above reflect what users report in issues.

---

## 3. Project Progress

**Issues closed today (4)** — bug fixes landed across multiple renderers:
- [#4465](https://redirect.github.com/a2ui-project/a2ui/issues/4465) — Flutter `DateTimeInput` misreading bound numbers as epoch-adjacent dates (closed after 8 days).
- [#4476](https://redirect.github.com/a2ui-project/a2ui/issues/4476) — Swift `PayloadValidator` skipping inherited accessibility constraints (externally reported via Tessl Code Review).
- [#4613](https://redirect.github.com/a2ui-project/a2ui/issues/4613) — `web_core` ChoicePicker layout bug, notably filed *by an agent* during internal dogfooding.
- [#4634](https://redirect.github.com/a2ui-project/a2ui/issues/4634) — Agent SDK blueprint compliance pins, same-day close by maintainer.

**PRs closed/merged (4, of which [#4071](https://redirect.github.com/a2ui-project/a2ui/pull/4071) — docs asset caching — is visible in the data).**

**Major active workstreams:**
- **Eval infrastructure overhaul** (gspencergoog, Dec 7–8): [#4645](https://redirect.github.com/a2ui-project/a2ui/pull/4645) (3-stage scorers, failure taxonomy, CI diagnostics), [#4646](https://redirect.github.com/a2ui-project/a2ui/pull/4646) (`expect_no_ui` solvers, dev-split lock, trace import with PII redaction), [#4647](https://redirect.github.com/a2ui-project/a2ui/pull/4647) (v1.0 protocol/CUJ datasets, anti-memorization mutations), [#4648](https://redirect.github.com/a2ui-project/a2ui/pull/4648) (tiered CI, judge calibration CLI, legacy v1 retirement).
- **web_core validation hardening** (retz8): five breaking-fix PRs covering strict v1.0 catalog validation ([#4349](https://redirect.github.com/a2ui-project/a2ui/pull/4349)), v1.0-only binding syntax ([#4347](https://redirect.github.com/a2ui-project/a2ui/pull/4347)), message/surface version matching ([#4452](https://redirect.github.com/a2ui-project/a2ui/pull/4452)), streamed `updateDataModel` ordering ([#3930](https://redirect.github.com/a2ui-project/a2ui/pull/3930)), and unresolved-argument semantics ([#4241](https://redirect.github.com/a2ui-project/a2ui/pull/4241)).
- **New today:** [#4665](https://redirect.github.com/a2ui-project/a2ui/pull/4665) — CLI update/PATH-shadowing reporting (agent-generated PR); [#4664](https://redirect.github.com/a2ui-project/a2ui/pull/4664) — a2ui-lvgl renderer for ESP32-class microcontrollers.

---

## 4. Community Hot Topics

| Item | Comments | Topic |
|---|---|---|
| [#2932](https://redirect.github.com/a2ui-project/a2ui/issues/2932) | 9 | Post-action surface state surviving history replay (ephemeral surfaces) |
| [#4415](https://redirect.github.com/a2ui-project/a2ui/issues/4415) | 5 | v0.9.1 catalog sharing v0.9's `catalogId` despite drift |
| [#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420) | 4 | Unbounded list indices amplifying serialized data model |
| [#4236](https://redirect.github.com/a2ui-project/a2ui/issues/4236) | 4 | Catastrophic regex backtracking hanging the renderer |
| [#3104](https://redirect.github.com/a2ui-project/a2ui/pull/4349) → [#3104](https://redirect.github.com/a2ui-project/a2ui/issues/3104) | 3 | `ProtocolCapabilities` refactor of raw semver checks |

**Analysis:**
- **#2932 (open since Oct 1, 9 comments)** is the longest-running discussion: hosts that rebuild UI from stored messages lose ephemeral post-action state. This is a *specification-level* question — users need an official pattern for stateful vs. one-shot surfaces, and it's now stuck in `waiting-for-author-response`. The sustained comment count shows real architectural need.
- **#4415** touches versioning integrity: a drifted catalog masquerading under an old ID is a compatibility hazard for every renderer.
- **#4236 / #2420** together reveal a security-adjacent theme: untrusted model-generated payloads (regex patterns, sparse array indices) causing hangs or memory amplification.
- **retz8's PR series** (all `needs review`, 2–5 weeks old) shows a sophisticated external contributor doing deep cross-implementation consistency analysis (web_core vs. Dart `a2ui_core` semantics).

---

## 5. Bugs & Stability

Ranked by severity (all reported/active within the last 24h):

| Rank | Issue | Severity | Impact | Fix Status |
|---|---|---|---|---|
| 1 | [#4236](https://redirect.github.com/a2ui-project/a2ui/issues/4236) — `analyzeRegex` accepts `(a?){1000}a{1000}`, renderer hangs on 256-char input | **P2 (DoS-adjacent)** | Renderer freeze from untrusted regex | Fix PR [#4360](https://redirect.github.com/a2ui-project/a2ui/pull/4360) (Dart) open since Nov 22, needs review; TS-side fix unclear |
| 2 | [#4666](https://redirect.github.com/a2ui-project/a2ui/issues/4666) — v1.0 Basic Catalog schema rejects `List` in `length()` / `String` in `numeric()`, breaking multi-select ChoicePicker & numeric `@checks` | **High (new today)** | Documented v1.0 functionality broken across core/Flutter/Python | Needs triage, no fix PR yet |
| 3 | [#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420) — `DataModel` accepts `/items/999999999`, JSON serialization amplifies memory | **P2 (amplification)** | Potential OOM via sparse arrays | Open since **Aug 27**, still `needs-triage`, no fix PR |
| 4 | [#4415](https://redirect.github.com/a2ui-project/a2ui/issues/4415) — v0.9.1 catalog declares v0.9 `catalogId` but has drifted | **P2** | Version-integrity/compat hazard | Assigned for triage |
| 5 | [#4628](https://redirect.github.com/a2ui-project/a2ui/issues/4628) — Python `DataModel.set` leaves partial mutations on invalid paths | Medium | Data-model corruption on error paths | Needs triage |
| 6 | [#4606](https://redirect.github.com/a2ui-project/a2ui/issues/4606) — `length` counts UTF-16 code units, not code points (emoji, CJK extensions count double) | Medium | i18n correctness; diverges from JSON Schema semantics | Needs triage |
| 7 | [#4607](https://redirect.github.com/a2ui-project/a2ui/issues/4607) — email check rejects valid addresses (`o'brien@example.com`) | Medium | False-negative validation | Needs triage |
| 8 | [#4638](https://redirect.github.com/a2ui-project/a2ui/issues/4638) — SwiftUI Row ignores numeric child weights (web_core parity gap) | Medium | Cross-renderer layout inconsistency | Needs triage |

**Resolved today:** [#4465](https://redirect.github.com/a2ui-project/a2ui/issues/4465) (Flutter DateTimeInput), [#4476](https://redirect.github.com/a2ui-project/a2ui/issues/4476) (Swift accessibility constraints), [#4613](https://redirect.github.com/a2ui-project/a2ui/issues/4613) (ChoicePicker layout).

**Pattern:** the bug inflow clusters around (a) untrusted-input robustness and (b) cross-implementation parity (web_core vs. Dart vs. Swift/Flutter), which is expected strain for a multi-language protocol implementation.

---

## 6. Feature Requests & Roadmap Signals

**Notable clusters:**

1. **Express compiler & agent-prompt ergonomics** (mogera551, 7 requests filed Dec 5 — a remarkably detailed, coherent batch):
   - [#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619) — `parseResponse` should detect truncated Express blocks
   - [#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620) — API to rebuild `RendererState` for late/reconnecting renderers
   - [#4621](https://redirect.github.com/a2ui-project/a2ui/issues/4621) — prompt guidance for updating an existing surface
   - [#4622](https://redirect.github.com/a2ui-project/a2ui/issues/4622) — prompt should steer toward the streamed Direct JSON shape
   - [#4623](https://redirect.github.com/a2ui-project/a2ui/issues/4623) — let renderer functions choose their error `code`
   - [#4626](https://redirect.github.com/a2ui-project/a2ui/issues/4626) / [#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627) — better Express error messages; statement-order guidance for streaming

2. **API ergonomics:** [#3104](https://redirect.github.com/a2ui-project/a2ui/issues/3104) — replace scattered `>= 1.0` semver checks with a `ProtocolCapabilities` interface (3 comments, maintainer-adjacent interest).

3. **Adapter modernization:** [#4009](https://redirect.github.com/a2ui-project/a2ui/issues/4009) — **P1**: unified `<a2ui-surface>` selector for the Angular adapter across protocol versions (open since Nov 5, only 1 comment — under-attended given its priority).

4. **Eval gap:** [#4609](https://redirect.github.com/a2ui-project/a2ui/issues/4609) — UAX #31 component-id rule missing from `common_types.json` and eval prompts; **~19% of LLM outputs fail on kebab-case ids**.

**Predictions for the next version:** Given the eval-infrastructure investment (#4645–#4648) explicitly built to measure model-facing failures, expect a release focused on: (a) prompt/spec fixes for the UAX #31 id gap (#4609) and Direct JSON shape guidance (#4622/#4621), (b) merged validation hardening from retz8's series, (c) i18n check corrections (#4606/#4607) and the #4666 schema fix, which break documented v1.0 behavior. The ephemeral-surfaces spec decision (#2932) likely needs a spec RFC before shipping.

---

## 7. User Feedback Summary

**Pain points:**
- **Cross-renderer inconsistency is the #1 frustration theme** — users hit different behavior between web_core, Flutter, SwiftUI, and Python for the same protocol (weights [#4638], date parsing [#4465], validation semantics [#4476], length checks [#4606]).
- **Model-facing reliability gaps**: users building agent integrations report that prompts don't steer models to streamable output shapes (#4622), truncation goes undetected (#4619), and ~19% of outputs fail on id format alone (#4609). This is existential for a protocol whose payloads are LLM-authored.
- **i18n edge cases** (emoji in length checks, apostrophes in emails) suggest a user base with international deployments.
- **Streaming robustness**: partial `updateDataModel` messages applied as deletions (PR [#3930](https://redirect.github.com/a2ui-project/a2ui/pull/3930)) is a subtle correctness trap for production agent chat.

**Positive signals:**
- Genuine **dogfooding**: #4613 was "filed by Jessica's agent" from an internal agent-chat UI; external AI tooling (Tessl) proactively audits the repo (#4476).
- **Ecosystem momentum**: community submissions today for .NET ([#4510](https://redirect.github.com/a2ui-project/a2ui/pull/4510)), LVGL/ESP32 ([#4664](https://redirect.github.com/a2ui-project/a2ui/pull/4664)), Cloudflare Vinext ([#4243](https://redirect.github.com/a2ui-project/a2ui/pull/4243)), and Quincena/genui_gen ([#3126](https://redirect.github.com/a2ui-project/a2ui/pull/3126)) — the protocol is attracting renderers from web down to microcontrollers.
- **High-quality contributor reports** (mogera551, retz8, jwcarman) show deep engagement rather than drive-by issues.

---

## 8. Backlog Watch

**PR review queue (the project's biggest risk) — all `needs review`, oldest first:**

| PR | Age | Breaking? | Subject |
|---|---|---|---|
| [#3930](https://redirect.github.com/a2ui-project/a2ui/pull/3930) | ~5 weeks | ⚠️ Yes | Streamed `updateDataModel` applied as deletion |
| [#4019](https://redirect.github.com/a2ui-project/a2ui/pull/4019) | ~4.5 weeks | No | Structured component ids in resolver errors |
| [#4241](https://redirect.github.com/a2ui-project/a2ui/pull/4241) | ~3.5 weeks | ⚠️ Yes | Unresolved function argument semantics |
| [#4347](https://redirect.github.com/a2ui-project/a2ui/pull/4347) / [#4349](https://redirect.github.com/a2ui-project/a2ui/pull/4349) | ~2.5 weeks | ⚠️ Yes | v1.0 strict binding syntax / catalog validation |
| [#4360](https://redirect.github.com/a2ui-project/a2ui/pull/4360) | ~2.5 weeks | No | **ReDoS fix for #4236** — security-relevant, should be prioritized |
| [#4452](https://redirect.github.com/a2ui-project/a2ui/pull/4452) | ~1.5 weeks | ⚠️ Yes | Message/surface version mismatch rejection |

**Long-unanswered issues:**
- [#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420) — open **since Aug 27**, still `needs-triage`; a P2 memory-amplification vector with 4 comments.
- [#2932](https://redirect.github.com/a2ui-project/a2ui/issues/2932) — open since Oct 1, `waiting-for-author-response`, 9 comments; the ephemeral-surfaces spec question blocks hosts doing history replay.
- [#4009](https://redirect.github.com/a2ui-project/a2ui/issues/4009) — the only **P1** in today's set, open since Nov 5 with just 1 comment.
- [#4236](https://redirect.github.com/a2ui-project/a2ui/issues/4236) — has an open fix (#4360) but the TS side and merge remain pending; the bug is meanwhile exploitable via any model-authored regex.

**Recommendation:** With 46 open PRs including multiple breaking fixes and a security-relevant ReDoS patch, maintainer review capacity — not contribution volume — is now the constraint on a2ui's release cadence.

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI Project Digest — 2026-12-08

**Repo:** [thesysdev/openui](https://github.com/thesysdev/openui) · **Digest window:** last 24h

---

## 1. Today's Overview

OpenUI is in a **high-velocity, release-heavy phase**: 29 PRs saw activity in the last 24 hours (15 open, 14 merged/closed) alongside **6 new npm releases** shipping a coordinated **lang-core 1.3.0 wave** across all four web framework packages plus `server@0.7.0`. Issue flow is moderate (8 updated: 7 open, 1 closed), and notably skews toward bugs in *freshly shipped* code — the new renderer runtime and MCP tool integration — which is expected churn from this release cadence. Contributor mix is healthy: the core team (AbhinRustagi, Aditya-thesys, ankit-thesys) drives releases, examples, and docs, while external contributors (devnazarchuk, rohan-kakde, jay23606, mschoi0411, MuhammadAhsan-Careem) supply fixes, plugins, and docs. A milestone: the 8.5-month-old native Kotlin request ([#395](https://redirect.github.com/thesysdev/openui/issues/395)) finally closed, confirming the native (SwiftUI/Jetpack Compose) roadmap has landed.

---

## 2. Releases

All six releases are **minor/patch — no breaking changes flagged, no migration required**. The theme is unifying all framework packages on a shared renderer runtime.

| Package | Version | Key change |
|---|---|---|
| [@​openuidev/lang-core](https://redirect.github.com/thesysdev/openui/pull/1800) | 1.3.0 | **New entry `@openuidev/lang-core/runtime`** — the renderer runtime extracted as a dedicated surface (PR #1800) |
| [@​openuidev/react-lang](https://github.com/thesysdev/openui/releases) | 1.3.0 | Patch-level: dependency alignment; react-lang already reuses the shared runtime |
| [@​openuidev/svelte-lang](https://redirect.github.com/thesysdev/openui/pull/1801) | 1.3.0 | Now runs on lang-core's renderer runtime; version aligned with lang-core 1.3 (PR #1801) |
| [@​openuidev/vue-lang](https://redirect.github.com/thesysdev/openui/pull/1802) | 1.3.0 | Now runs on lang-core's renderer runtime (PR #1802) |
| [@​openuidev/angular-lang](https://redirect.github.com/thesysdev/openui/pull/1803) | 1.3.0 | Now runs on lang-core's renderer runtime (PR #1803) |
| [@​openuidev/server](https://redirect.github.com/thesysdev/openui/pull/1858) | 0.7.0 | Re-exports `generateSystemPrompt` and its `SystemPromptSpec` types for server-side use (PR #1858) |

**Context:** Per [PR #1859](https://redirect.github.com/thesysdev/openui/pull/1859), Swift 1.3.0 is tagged and Kotlin artifacts (`com.openui:openui-intelligent-ui:1.3.0`) are on Maven Central — 1.3 is effectively a **cross-platform release**, not just a web one.

---

## 3. Project Progress

**14 PRs merged/closed in the window** (6 visible in the top-20 cut):

- **Framework examples upgraded to 1.3** — [#1852 (Svelte)](https://redirect.github.com/thesysdev/openui/pull/1852), [#1853 (Vue)](https://redirect.github.com/thesysdev/openui/pull/1853), [#1854 (Angular)](https://redirect.github.com/thesysdev/openui/pull/1854): TanStack AI chat frontends, OpenAI SDK backend against OpenUI Cloud, server-side app tools in the tool loop. *Note: a first-chunk streaming bug in these was caught immediately and fix [#1871](https://redirect.github.com/thesysdev/openui/pull/1871) is already open.*
- **Docs: Platforms section** — [#1814](https://redirect.github.com/thesysdev/openui/pull/1814): new IA covering Web (React/Svelte/Vue/Angular), Native (SwiftUI, Jetpack Compose), and Channels; documented the 1.3.0 packages.
- **Changelog hygiene** — [#1859](https://redirect.github.com/thesysdev/openui/pull/1859): dated the Swift/Kotlin 1.3.0 changelogs.
- **Marketing/community** — [#1833](https://redirect.github.com/thesysdev/openui/pull/1833): "Burn the Chat" buildathon banner on the homepage.

**In-flight open work advancing the roadmap:** [#1742](https://redirect.github.com/thesysdev/openui/pull/1742) (Python `openui-server` for PyPI — sync + async clients), [#1870](https://redirect.github.com/thesysdev/openui/pull/1870) (DevTools auto-mount in Vue/Svelte/Angular), [#1863](https://redirect.github.com/thesysdev/openui/pull/1863) / [#1864](https://redirect.github.com/thesysdev/openui/pull/1864) (Jetpack Compose & SwiftUI example apps), [#1874](https://redirect.github.com/thesysdev/openui/pull/1874) (dynamic model menu from the Gateway catalog).

---

## 4. Community Hot Topics

*(PR comment counts unavailable in this snapshot; issue ranking by comments)*

1. **[#1866](https://redirect.github.com/thesysdev/openui/issues/1866) — 3 comments, opened today (hottest).** `extractToolResult` returns null for MCP image/audio/resource tool results and joins text blocks without a separator. **Underlying need:** users pass MCP clients as `toolProvider` and expect spec-valid multi-modal results to render. This is the correctness hot spot of the just-shipped 1.3 runtime.
2. **[#1821](https://redirect.github.com/thesysdev/openui/issues/1821) — 2 comments.** Query-manager drops a shared tool response when its initiating statement disappears (reproduced on lang-core 1.2.1). Signals users running latest main in production and hitting dedup edge cases.
3. **[#1817](https://redirect.github.com/thesysdev/openui/issues/1817) — 1 comment, updated today.** `toJSX` export request. **Underlying need:** users want to "graduate" a model-generated screen into hand-editable React code rather than re-typing it — a workflow ownership gap.
4. **[#1872](https://redirect.github.com/thesysdev/openui/issues/1872) / [PR #1873](https://redirect.github.com/thesysdev/openui/pull/1873)** — third-party plugin author (OpenUI Live Replies for the bb agentic IDE) filed issue + matching docs PR the same day. Ecosystem is extending beyond first-party integrations.
5. **Flashcard pile-up** — [#1781](https://redirect.github.com/thesysdev/openui/pull/1781), [#1860](https://redirect.github.com/thesysdev/openui/pull/1860) (labeled duplicate), [#1861](https://redirect.github.com/thesysdev/openui/pull/1861): three external PRs targeting the same mirrored-text bug — real engagement, but triage friction.

---

## 5. Bugs & Stability

Ranked by severity; fix status noted.

| Rank | Bug | Severity | Fix status |
|---|---|---|---|
| 1 | [#1866](https://redirect.github.com/thesysdev/openui/issues/1866) — renderer returns **null** for MCP image/audio/resource tool results; multi-block text concatenated with no separator (data loss on a core path) | **High** | No fix PR yet; active triage (3 comments) |
| 2 | [#1821](https://redirect.github.com/thesysdev/openui/issues/1821) — shared query response dropped when initiating statement disappears (tool-call dedup correctness) | Med-High | No fix PR yet |
| 3 | [#1862](https://redirect.github.com/thesysdev/openui/pull/1862) — parser fails to enforce restricted action slots for steps reached via expressions (ternary bypass) | Medium | **Fix PR open** (the PR itself) |
| 4 | [#1869](https://redirect.github.com/thesysdev/openui/issues/1869) — required `RadioGroup`/`Slider` validation rejects their displayed `defaultValue`; first submit swallowed | Medium | No linked fix PR yet |
| 5 | [#1871](https://redirect.github.com/thesysdev/openui/pull/1871) — Angular/Svelte/Vue example chat routes drop the first streamed chunk (regression in #1852–#1854 merged yesterday) | Medium | **Fix PR open** |
| 6 | [#1868](https://redirect.github.com/thesysdev/openui/pull/1868) — `openui create` exits code 0 with no project during retry backoff (silent CLI failure) | Medium | **Fix PR open** |
| 7 | [#1865](https://redirect.github.com/thesysdev/openui/pull/1865) — thread-load anchor drifts as content above finishes layout | Low | **Fix PR open**, closes old [#412](https://redirect.github.com/thesysdev/openui/issues/412) |
| 8 | Flashcard mirrored front-face text — [#1781](https://redirect.github.com/thesysdev/openui/pull/1781) + duplicates [#1860](https://redirect.github.com/thesysdev/openui/pull/1860)/[#1861](https://redirect.github.com/thesysdev/openui/pull/1861) | Low (visual) | Three competing fixes, no merge decision |

**Takeaway:** 6 of 8 bug clusters already have fix PRs in flight; the two unpatched ones (#1866, #1821) are runtime correctness issues that deserve maintainer assignment.

---

## 6. Feature Requests & Roadmap Signals

- **[#1817 — `toJSX` export](https://redirect.github.com/thesysdev/openui/issues/1817):** clearest near-term candidate. Strong user pull ("people end up retyping"), well-scoped to lang-core, and complements the code-ownership story. Plausible for a lang-core 1.x minor.
- **[#1867 — session-monotonic dynamic prompt routing with KV-cache preservation and `$defs` closure](https://redirect.github.com/thesysdev/openui/issues/1867):** a sophisticated, well-researched proposal building on #633/#658. Likely a design discussion first; signals token-cost sensitivity among production users.
- **[#1532 — grammar conformance fixture](https://redirect.github.com/thesysdev/openui/issues/1532) for multiline double-quoted strings with JSON escapes** (tied to #1445): a cheap test-coverage win, easy to slot into any release.
- **In-flight PRs signaling the next release:** [#1742](https://redirect.github.com/thesysdev/openui/pull/1742) Python `openui-server` (the biggest pending merge, sequenced after #1736), [#1870](https://redirect.github.com/thesysdev/openui/pull/1870) devtools parity, [#1874](https://redirect.github.com/thesysdev/openui/pull/1874) Gateway catalog-driven model menu, plus the fix wave (#1862/#1865/#1868/#1871).
- **Native momentum:** with #395 closed, #1863/#1864 example apps, and 1.3.0 artifacts on Maven Central/SPM, expect the next minors to continue native (SwiftUI/Kotlin) polish and example coverage.

---

## 7. User Feedback Summary

- **Pain: MCP + multi-modal tool results.** Real users wire MCP clients into the renderer and lose image/audio/resource payloads (#1866). This is the most urgent dissatisfaction signal — it undermines a flagship integration path.
- **Pain: generated UI "lock-in."** Users like model output but can't own it as code; the only persistence is OpenUI Lang text re-rendered at runtime (#1817). Retyping by hand is a real reported workaround.
- **Pain: silent CLI failure.** `openui create` returning exit 0 with no project (#1868) is a bad first-touch experience for newcomers; fix already proposed.
- **Performance-conscious adoption.** #1867's KV-cache and prompt-routing depth indicates users are optimizing inference cost at scale — a sign of production usage, not just experimentation.
- **Positive signals:** same-day issue→docs-PR from a plugin author (#1872→#1873) shows an engaged, self-sufficient ecosystem; duplicate Flashcard PRs show willing contributors who need better bug-claiming/triage to avoid duplicated effort; quick turnaround on yesterday's merged examples (#1852–#1854 → fix #1871 within a day) demonstrates responsive maintenance.

---

## 8. Backlog Watch

Items needing maintainer attention:

- **[#1532](https://redirect.github.com/thesysdev/openui/issues/1532)** — open since 2026-11-03 (>1 month), 1 comment. Grammar test fixture for JSON escapes; low effort, zero assignment.
- **[#1781](https://redirect.github.com/thesysdev/openui/pull/1781)** — open since 2026-12-01 with two duplicate PRs stacked on top (#1860, #1861). A merge/close decision would unblock all three contributors.
- **[#1821](https://redirect.github.com/thesysdev/openui/issues/1821)** — open since 2026-12-05, 2 comments, no fix PR; a correctness bug in the query-manager that deserves an owner.
- **[#1742](https://redirect.github.com/thesysdev/openui/pull/1742)** — large Python server PR open since 2026-11-27, explicitly sequenced behind #1736; needs that dependency landed to progress.
- **[#1819](https://redirect.github.com/thesysdev/openui/pull/1819)** — bot-driven template/example dependency refresh, updated 2026-12-07; awaiting merge to keep starters on current `@openuidev/*` versions.

**Backlog bright spots:** [#395](https://redirect.github.com/thesysdev/openui/issues/395) (Kotlin, 8.5 months) closed as delivered, and long-lived [#412](https://redirect.github.com/thesysdev/openui/issues/412) finally has a fix in [#1865](https://redirect.github.com/thesysdev/openui/pull/1865) — evidence the team does burn down old items despite the fast cadence.

---

**Health verdict:** Strong. Sustained release velocity, cross-platform 1.3.0 landing cleanly, rapid self-correction on freshly merged code, and a growing external contributor base. The watch items are the two unpatched runtime correctness bugs (#1866, #1821) — both touch the newest, most-trafficked code paths.

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render Project Digest — 2026-12-08

**Repository:** [vercel-labs/json-render](https://github.com/vercel-labs/json-render)

---

## 1. Today's Overview

json-render had an exceptionally high-velocity day: 13 PRs were updated in the last 24 hours, 11 of which were closed/merged, alongside 1 issue closed — with zero new releases tagged. The activity is dominated by two major arcs: the completion of the full server-side rendering (SSR) epic that closed long-standing request [#369](https://redirect.github.com/vercel-labs/json-render/issues/369) via seven merged PRs (#537–#544), and the finalization of the brand-new `@json-render/tui` terminal rendering package (4 PRs, #526–#533). Contributor concentration is a health caveat: maintainer **lahfir** authored 11 of the 13 PRs, indicating high throughput but significant bus-factor risk. The issue tracker itself is quiet (1 issue touched in 24h), consistent with a code-first, PR-driven workflow. With ~11 merged PRs and no release cut, a version tag appears imminent.

## 2. Releases

None — no new releases were published today. (See Backlog Watch regarding the growing unreleased surface.)

## 3. Project Progress

**A. Cross-framework SSR / Static Evaluation (closed [#369](https://redirect.github.com/vercel-labs/json-render/issues/369), request open since 2026-09-30):**
- [#537](https://redirect.github.com/vercel-labs/json-render/pull/537) `feat(core)`: adds framework-agnostic `evaluateStaticSpec` and `StaticEvalError` — resolves visibility, dynamic props, repeats, slots, and catalog checks in a single pure pass.
- [#538](https://redirect.github.com/vercel-labs/json-render/pull/538) `feat(react)`: adds `@json-render/react/server` with `renderSpec`, `ServerRenderer`, and `materializeSpec`; enables React Server Components without shipping the client runtime/full registry to the browser.
- [#539](https://redirect.github.com/vercel-labs/json-render/pull/539) `feat(vue)`: `@json-render/vue/server` with `renderSpec` and `ServerRenderer` (no providers/reactivity overhead).
- [#540](https://redirect.github.com/vercel-labs/json-render/pull/540) `feat(svelte)`: `@json-render/svelte/server` with `ServerRenderer` and `resolveServerTree`.
- [#541](https://redirect.github.com/vercel-labs/json-render/pull/541) `feat(solid)`: `@json-render/solid/server` with `renderSpec`/`ServerRenderer` (refs #369, #375).
- [#542](https://redirect.github.com/vercel-labs/json-render/pull/542) `feat(next,tanstack-start)`: adds `renderPage` server helpers so pages/layouts render fully on the server.
- [#544](https://redirect.github.com/vercel-labs/json-render/pull/544) `docs(web)`: documents `evaluateStaticSpec`, all `/server` entry points, and `renderPage` across the 7 web packages.

**B. New package `@json-render/tui` (terminal UI, closed 2026-12-07):**
- [#533](https://redirect.github.com/vercel-labs/json-render/pull/533): spec schema (`state`, `on`, `visible`, `repeat`, `watch`), 16-component catalog, `./server` subpath, and an explicit session finite state machine for JSONL protocol.
- [#526](https://redirect.github.com/vercel-labs/json-render/pull/526): immediate-mode layout engine, focusable `Button` primitive, all 16 widget renderers, modal isolation/focus restoration, and `runTui`/`createTestTui` runtime.
- [#527](https://redirect.github.com/vercel-labs/json-render/pull/527): `examples/tui-agent` CLI with live patch streaming, approval modals, diff picker, service inspector, `--stream`/`--inline` flags, and cross-process **MCP control**.
- [#528](https://redirect.github.com/vercel-labs/json-render/pull/528): TUI README, `skills/tui/SKILL.md` (agent skill), and `/docs/api/tui` web docs.

## 4. Community Hot Topics

- **[Issue #369 — FR: Allow SSR for @​json-render/react](https://redirect.github.com/vercel-labs/json-render/issues/369)** (ItalyPaleAle, closed today after ~69 days). Despite only 1 comment and 0 👍, this is the highest-impact topic of the period — it directly spawned 8 PRs. Underlying need: users building React/Next.js apps cannot accept a client-only rendering path; SSR is table stakes for the framework packages.
- **[PR #545 — fix(tui): bound template expansion](https://redirect.github.com/vercel-labs/json-render/pull/545)** (open, authored by vercel[bot]): a resource-exhaustion fix in the freshly merged TUI package — active maintenance attention on the new surface.
- **[PR #490 — fix(core): preserve catalog keys in inferred specs](https://redirect.github.com/vercel-labs/json-render/pull/490)** (haranishi, open since 2026-11-18): the only community-authored PR in the window.
- *Data caveat:* comment counts are undefined for PRs and reactions are ~0 across the board — community engagement here is expressed through code, not discussion volume.

## 5. Bugs & Stability

1. **HIGH — Memory exhaustion via TUI template expansion** ([PR #545](https://redirect.github.com/vercel-labs/json-render/pull/545), fix OPEN): TUI action templates could repeatedly double state strings before existing node-count/action-step guards rejected them, so a small spec could exhaust process memory (DoS-class). The fix checks template output pre-concatenation (incl. array coercion) and resolves parameters before `structuredClone`. **Fix exists but is not yet merged** — it should land before any release containing `@json-render/tui`.
2. **MEDIUM — TypeScript inference regression** ([PR #490](https://redirect.github.com/vercel-labs/json-render/pull/490), fix OPEN, refs [#275](https://redirect.github.com/vercel-labs/json-render/issues/275)): `SchemaBuilder.ref()` widens literal paths like `"catalog.components"` to `string`, and `ReactSpec`'s generic catalog factory loses the specific catalog type — degrading type safety for power users. Community fix submitted; awaiting review.

No user-reported crashes or regressions in today's data.

## 6. Feature Requests & Roadmap Signals

- **SSR everywhere (delivered):** #369 (and referenced #375 for Solid) is now resolved across core + react/vue/svelte/solid/next/tanstack-start — server rendering is now a first-class architectural pillar, not a per-package hack.
- **Agent/terminal surfaces:** the TUI package (MCP control, streaming patches, approval modals, diff pickers, an agent `SKILL.md`) signals clear positioning of json-render as a rendering layer for **AI agents across web and terminal**, with JSONL as a cross-process protocol.
- **Static evaluation as a primitive:** `evaluateStaticSpec` in core suggests future non-DOM render targets (headless, PDF, testing) could reuse the same pipeline.
- **Next-version prediction:** the imminent release very likely bundles `evaluateStaticSpec` + all `/server` entry points + `renderPage` + the full `@json-render/tui` package + docs; the #545 security fix is a probable inclusion if merged in time; #490's inference fix is a possible candidate.

## 7. User Feedback Summary

- **ItalyPaleAle** (issue #369): pain point was `@json-render/react` being client-optimized, blocking full SSR in React/Next.js apps. Resolved in ~10 weeks with a far more comprehensive cross-framework solution than requested — a strong responsiveness signal.
- **haranishi** (PR #490): pain point is DX — loss of literal catalog-key types weakens TypeScript ergonomics for typed catalogs; this user invested a fix themselves, indicating a committed, type-safety-focused power-user base.
- **Implied use cases** from shipped examples: MCP-driven agent CLIs with human-in-the-loop approval and streaming updates; server-rendered Next.js/TanStack Start pages.
- **Sentiment read:** explicit feedback volume is too low for statistical confidence, but the fast FR→implementation cycle and community members submitting fixes suggest a healthy, if quiet, early-adopter core.

## 8. Backlog Watch

- **[PR #490](https://redirect.github.com/vercel-labs/json-render/pull/490)** — open **20 days** (since 2026-11-18) with no recorded maintainer comments; the only community contribution in the window. Needs review to avoid discouraging external contributors; tied to unresolved [#275](https://redirect.github.com/vercel-labs/json-render/issues/275).
- **[PR #545](https://redirect.github.com/vercel-labs/json-render/pull/545)** — open memory-exhaustion fix; should be prioritized ahead of any release that ships `@json-render/tui`.
- **[Issue #275](https://redirect.github.com/vercel-labs/json-render/issues/275) / [Issue #375](https://redirect.github.com/vercel-labs/json-render/issues/375)** — referenced by #490 and #541 respectively but not updated in this window; worth a status check.
- **Release debt:** 11 closed PRs (SSR epic + entire TUI package) with 0 releases — a version tag is the single most impactful pending maintainer action.

---

**Health snapshot:** 🟢 Strong momentum (11 PRs closed/24h, major feature arcs completed) with two watch items — unreleased work pile-up and a single-contributor concentration (lahfir authored ~85% of the window's PRs).

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit Project Digest — 2026-12-08

## 1. Today's Overview

CopilotKit is running at a high activity level, with **71 artifacts touched in the last 24 hours** (23 issues, 48 PRs). Maintainer responsiveness is strong: **17 of 23 updated issues were closed (~74%)**, 11 PRs were merged/closed, and the project shipped a feature release — [`@copilotkit/angular v0.7.0`](https://github.com/CopilotKit/CopilotKit/releases/tag/angular/v0.7.0) — bringing native generative UI to Angular. The open PR queue (37) is dominated by a massive multi-part documentation overhaul, indicating a deliberate quality-of-docs investment cycle. Notably, the project demonstrates AI-native development practices: issues are being filed by automated agents (e.g., [#8704](https://redirect.github.com/CopilotKit/CopilotKit/issues/8704)) and maintained via Claude Code skills/`AGENTS.md` conventions ([#8701](https://redirect.github.com/CopilotKit/CopilotKit/issues/8701), [#8702](https://redirect.github.com/CopilotKit/CopilotKit/issues/8702)), with same-day issue-to-fix-PR turnaround on all three of today's newest issues.

## 2. Releases

**[`angular/v0.7.0`](https://github.com/CopilotKit/CopilotKit/releases/tag/angular/v0.7.0)** (link: [release notes](https://github.com/CopilotKit/CopilotKit/releases))

- **Native generative UI for Angular** (#8105) — Angular apps can now let the agent render its own UI components, closing the parity gap with React.
- **MCP Apps display and model-context capabilities** — new MCP surface support.
- **Accessibility and interrupt-handling fixes** — aligns with the closure of [#8659](https://redirect.github.com/CopilotKit/CopilotKit/issues/8659) (A2UI loader flash on remount) and [#8139](https://redirect.github.com/CopilotKit/CopilotKit/issues/8139) (`createAngularCatalog` incompatibility with `@a2ui/web_core >= 0.12.0`).
- **Migration notes:** no breaking changes are announced in the visible release notes. Angular users on 0.6.0 — who were pinned to `@a2ui/web_core` 0.10.4 and blocked on upgrades — should benefit immediately from the catalog fix in this version.

## 3. Project Progress

While the exact merge list isn't itemized in today's snapshot, the 11 merged/closed PRs and 17 closed issues point to clear advancement on several fronts:

- **Angular framework parity** — shipped generative UI + MCP Apps display (v0.7.0).
- **Chat virtualization stabilization** — closed both long-running rendering bugs: [#6089](https://redirect.github.com/CopilotKit/CopilotKit/issues/6089) (jitter with varying message heights) and [#7494](https://redirect.github.com/CopilotKit/CopilotKit/issues/7494) (view jump on send in virtualized threads >50 messages).
- **Runtime/streaming hardening** — closed [#6928](https://redirect.github.com/CopilotKit/CopilotKit/issues/6928) (multipart rejection made `/transcribe` unreachable on single-route), [#7622](https://redirect.github.com/CopilotKit/CopilotKit/issues/7622) (`asStream` never terminates on structured GraphQL errors), [#7980](https://redirect.github.com/CopilotKit/CopilotKit/issues/7980) (`afterRequestMiddleware` dropping id-less chunks).
- **Model currency** — closed [#8356](https://redirect.github.com/CopilotKit/CopilotKit/issues/8356) (`reasoningEffort` silently ignored for `gpt-6-*`) and [#7354](https://redirect.github.com/CopilotKit/CopilotKit/issues/7354) (Responses API model docs/types).
- **Bundle size** — closed [#7423](https://redirect.github.com/CopilotKit/CopilotKit/issues/7423) (full Prism import, ~214 kB gzip, in first-load JS).
- **HITL/interrupts** — closed [#7539](https://redirect.github.com/CopilotKit/CopilotKit/issues/7539) (run frontend tools carried by AG-UI interrupts and resume with results); new feature PR [#8683](https://redirect.github.com/CopilotKit/CopilotKit/pull/8683) adds per-call `followUp` override in `respond()`.
- **New PRs opened today** by contributor `lhy-dcf`: [#8705](https://redirect.github.com/CopilotKit/CopilotKit/pull/8705) (voice default migration), [#8706](https://redirect.github.com/CopilotKit/CopilotKit/pull/8706) and [#8707](https://redirect.github.com/CopilotKit/CopilotKit/pull/8707) (repo hygiene/docs skills). [#8703](https://redirect.github.com/CopilotKit/CopilotKit/pull/8703) addresses Omnara showcase staging gates.

## 4. Community Hot Topics

*(PR comment counts unavailable in today's dataset; rankings based on issue engagement.)*

| Item | Engagement | Status | Link |
|---|---|---|---|
| Virtual scrolling jitter with varying message heights | 8 comments, 👍 1 | Closed | [#6089](https://redirect.github.com/CopilotKit/CopilotKit/issues/6089) |
| View jumps up on send in virtualized v2 threads | 7 comments | Closed | [#7494](https://redirect.github.com/CopilotKit/CopilotKit/issues/7494) |
| `partial-json`/`semver` ship as CJS → Angular bailouts | 5 comments | **Open (aging)** | [#7654](https://redirect.github.com/CopilotKit/CopilotKit/issues/7654) |
| `/transcribe` unreachable via single-route endpoint | 5 comments | Closed | [#6928](https://redirect.github.com/CopilotKit/CopilotKit/issues/6928) |

**Underlying needs:** The top threads cluster around **long-session chat UX** (virtualization smoothness for threads with code/SQL blocks), **Angular DX parity** (build optimization, generative UI), and **production embedding constraints** (Shadow DOM compatibility in [#8523](https://redirect.github.com/CopilotKit/CopilotKit/issues/8523), single-route deployments in [#6928](https://redirect.github.com/CopilotKit/CopilotKit/issues/6928)). Reporters like `BenTaylorDev`, `gourangasatapathyvit`, and `mxmzb` file high-quality, reproducible reports — a sign of a mature, invested user base. Moderation is also active: off-topic spam ([#8675](https://redirect.github.com/CopilotKit/CopilotKit/issues/8675), [#8676](https://redirect.github.com/CopilotKit/CopilotKit/issues/8676)) and self-promotional issues ([#5758](https://redirect.github.com/CopilotKit/CopilotKit/issues/5758), [#5760](https://redirect.github.com/CopilotKit/CopilotKit/issues/5760)) were closed promptly.

## 5. Bugs & Stability

Ranked by severity (open bugs first, then notable fixes landed today):

1. **[#8697](https://redirect.github.com/CopilotKit/CopilotKit/issues/8697)** (OPEN, filed 12-07) — `migrate` fails when launched via `npm exec --package`, blocking the v1→v2 upgrade path with pinned 1.91.0 packages. **No fix PR visible yet.** Severity: **High** (directly blocks migrations).
2. **[#8704](https://redirect.github.com/CopilotKit/CopilotKit/issues/8704)** (OPEN, filed today by an automated agent) — `TranscriptionServiceOpenAI` hardcodes `whisper-1`, which OpenAI retires **2027-02-26**; voice features will break on that date. **Fix PR [#8705](https://redirect.github.com/CopilotKit/CopilotKit/pull/8705) opened same day** (defaults to `gpt-transcribe`). Severity: High (time-bomb), but proactively handled.
3. **[#8693](https://redirect.github.com/CopilotKit/CopilotKit/issues/8693)** (OPEN, filed 12-07) — Python SDK's `CopilotKitMiddleware` sends the *repr* of block-list system messages, breaking agents that use content blocks with `cache_control` (e.g., deepagents). Severity: **Medium-High** for Python SDK users. **No fix PR visible.**
4. **[#7654](https://redirect.github.com/CopilotKit/CopilotKit/issues/7654)** (OPEN since 10-05) — CommonJS transitive deps trigger Angular build optimization bailout warnings. Severity: Low-Medium (warnings/bundle size). **No fix PR; oldest open item in today's set.**
5. **Fixed/closed today:** [#8659](https://redirect.github.com/CopilotKit/CopilotKit/issues/8659) (A2UI loader flash on remount), [#8356](https://redirect.github.com/CopilotKit/CopilotKit/issues/8356) (gpt-6 reasoning effort ignored), [#7622](https://redirect.github.com/CopilotKit/CopilotKit/issues/7622) (stream non-termination), [#7980](https://redirect.github.com/CopilotKit/CopilotKit/issues/7980) (dropped SSE chunks), [#6089](https://redirect.github.com/CopilotKit/CopilotKit/issues/6089)/[#7494](https://redirect.github.com/CopilotKit/CopilotKit/issues/7494) (virtualization regressions), [#7423](https://redirect.github.com/CopilotKit/CopilotKit/issues/7423) (214 kB Prism payload).

## 6. Feature Requests & Roadmap Signals

- **Landed:** frontend-tool interrupt execution + resume ([#7539](https://redirect.github.com/CopilotKit/CopilotKit/issues/7539), closed); Streamdown 2.x / Shadow DOM support ([#8523](https://redirect.github.com/CopilotKit/CopilotKit/issues/8523), closed).
- **In flight:** per-call `followUp` override for human-in-the-loop ([PR #8683](https://redirect.github.com/CopilotKit/CopilotKit/pull/8683)); ADK JS as a docs-only framework ([PR #8647](https://redirect.github.com/CopilotKit/CopilotKit/pull/8647)) — signals continued agent-framework ecosystem expansion (alongside A2A, Agent Spec, Deep Agents).
- **Predictions for upcoming versions:** (a) the `gpt-transcribe` default ([#8705](https://redirect.github.com/CopilotKit/CopilotKit/pull/8705)) ships in a near-term voice/runtime patch — it's small, scoped, and deadline-driven; (b) an ESM conversion for `partial-json`/`semver` lands in an Angular 0.7.x patch to fully close [#7654](https://redirect.github.com/CopilotKit/CopilotKit/issues/7654); (c) the 7-PR docs stack (search ranking, Ask AI security, per-framework quickstarts) merges as a unit once review completes, followed by ADK JS docs.

## 7. User Feedback Summary

**Pain points:** long-thread chat rendering (jitter, blank-screen jumps — reported with "happened every time in 10 runs" frustration), first-load bundle weight, Angular build warnings, keeping pace with OpenAI model changes (gpt-6 reasoning params, whisper-1 retirement), and embedding CopilotKit in web components/Shadow DOM. **Use cases observed:** production copilots with long SQL/code-heavy conversations, voice-enabled apps, Angular SPAs, Python-based agent backends. **Satisfaction signals:** overall constructive — reporters invest in detailed reproductions, and the rapid close-out of aging bugs (some open since July/September) plus three same-day fixes suggests users are seeing their reports acted upon, which supports retention and goodwill.

## 8. Backlog Watch

Items needing maintainer attention:

- **[#7654](https://redirect.github.com/CopilotKit/CopilotKit/issues/7654)** — open **~2 months** (since 2026-10-05) with 5 comments; the only aging open bug. A dependency-ESM fix would close the loop on Angular build health started by v0.7.0.
- **[PR #8075](https://redirect.github.com/CopilotKit/CopilotKit/pull/8075) / [PR #8076](https://redirect.github.com/CopilotKit/CopilotKit/pull/8076)** — core tool-call repair fixes (transport placeholders vs. canonical results; object-identity dedupe) from external contributor `gdut4140`, open **~40 days** without visible review activity. These touch message-history correctness and deserve triage.
- **[PR #8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)** — Python quickstart completeness + security hardening (`single_user`, fail-closed `authorization_scope_resolver`), open ~4 weeks; valuable onboarding/security content.
- **The docs stack ([#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)–[#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486), ~10 PRs, 3+ weeks old)** — a very large review burden including a security-relevant Ask AI guard fix ([#8434](https://redirect.github.com/CopilotKit/CopilotKit/pull/8434)); note [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) is explicitly marked "do not merge" (preview-only for Railway builds).
- **Open bugs without fix PRs:** [#8697](https://redirect.github.com/CopilotKit/CopilotKit/issues/8697) (migration failure) and [#8693](https://redirect.github.com/CopilotKit/CopilotKit/issues/8693) (Python middleware repr bug) — both filed within 48h and worth assignment.

---

**Health assessment:** Strong. High throughput, aggressive issue closure, a feature release on schedule, proactive deprecation management, and fast community/maintainer fix cycles. Watch items: review latency on the large docs stack and on long-lived external core PRs (#8075/#8076), and the two unaddressed open bugs.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/linqinghao/agents-radar).*