# Generative UI Ecosystem Digest 2026-12-25

> Issues: 15 | PRs: 84 | Projects covered: 4 | Generated: 2026-12-25 05:07 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## Cross-Ecosystem Comparison

# Generative UI Ecosystem Cross-Project Report — 2026-12-25

---

## 1. Ecosystem Overview

The four tracked projects are converging on the same core problem — reliably rendering LLM-generated UIs — but occupy distinct layers of the stack: a formal spec with multi-platform renderers (a2ui), a channel-deployed product platform with a managed Gateway (OpenUI), a React/shadcn streaming render library (json-render), and a full multi-framework copilot application framework (CopilotKit). Today's Christmas Day snapshot shows uniformly strong inflow but throttled outflow: only OpenUI merged a meaningful share of its pipeline, and no project published a release. Recurring cross-project themes — validation of AI-generated output, streaming/incremental correctness, and multi-platform parity — indicate the ecosystem's center of gravity is shifting from "can we generate UI" to "can we generate UI that is *trustworthy, cheap, and deployable where users are*." Notably, the dominant bottleneck across three of four projects is no longer code generation but human review and release throughput.

---

## 2. Activity Comparison

| Project | Open Issues (active) | Issues Closed | PRs Updated | PRs Merged/Closed | PRs Still Open | Merge Ratio | Release Status |
|---|---|---|---|---|---|---|---|
| **a2ui** | 9 | 0 | 41 | 1 | 40 | 2% | ❌ None; **evals failing on main** (#4983) |
| **OpenUI** | 3 (1 new) | 0 | 12 | 7 | 5 | 58% | ⏳ Version PR #2078 queued — npm release imminent |
| **json-render** | 1 | 1 (#222, 9-month-old bug) | 11 | 1 (#654, merge unconfirmed) | 10 | 9% | ❌ None; zero tagged releases in window |
| **CopilotKit** | 2 | 0 | 20 | 0 | 20 | 0% | ❌ None; release debt accumulating (6+ fix PRs) |

**Key contrast:** OpenUI converted 58% of touched PRs into merges with only 3 open issues; CopilotKit and a2ui accumulated 60 open PRs between them with zero and one closure respectively. Backlog age diverges sharply: OpenUI's oldest open issue is ~11 days; CopilotKit's is ~10.5 months (security-relevant A2A auth, #3170); a2ui's is ~6 months (spec-level keyed children, #1745).

---

## 3. Shared Feature Directions

| Direction | Projects | Specific Needs |
|---|---|---|
| **Validation as a lossless trust gate for AI-generated specs** | json-render, a2ui, CopilotKit | json-render #222: `catalog.validate()` silently stripped `on`/`repeat`/`watch`/`state` (closed after 9 months); a2ui #4961: permissive validation accepts v0.9 objects as literals — silent interop hazard; CopilotKit #8919: Zod validation kills entire runs on empty tool results. |
| **Streaming / incremental rendering correctness** | json-render, CopilotKit, OpenUI | json-render #614 (repeat lists empty until stream completes) and #661 (one React update per network chunk); CopilotKit #8930/#8931 (surrogate-pair chunking breaks Slack replies) and #8811 (premature `RUN_FINISHED`); OpenUI #2076 (dashboard stop semantics). |
| **Multi-platform / multi-renderer parity** | a2ui, OpenUI, CopilotKit | a2ui: Swift crash (#4958), SwiftUI icon bug, Flutter formatting — native adapters hitting production blockers; OpenUI #2041: validation unified across TS/Swift/Kotlin clients; CopilotKit: React/Vue/Angular/RN quickstart stack. |
| **State & two-way data binding correctness** | a2ui, OpenUI, json-render | a2ui #4985 (type-aware change notifications); OpenUI #2040/#2038/#2039 (indexed `$variable` binding, form isolation, numeric strings); json-render perf stack (path-scoped subscriptions replacing whole-state re-renders). |
| **Messaging-channel deployment** | OpenUI, CopilotKit | OpenUI: Feishu/Lark gap (#1951) — clearest APAC expansion signal; CopilotKit: Slack hardening, WhatsApp docs. |
| **Agent interop: memory, MCP, A2A** | CopilotKit, OpenUI, (a2ui) | CopilotKit: core MCP Apps host (#8821), Claude-Mem examples, A2A auth passthrough (#3170); OpenUI: supermemory cross-thread memory cookbook (#2000); a2ui: ADK tool-call ID preservation (#4993). |

---

## 4. Differentiation Analysis

| Project | Stack Layer | Target Users | Technical Approach | Distinctive Signal |
|---|---|---|---|---|
| **a2ui** | Formal **spec + protocol** | Agent developers building platform-native, data-driven UIs from one spec | Spec governance, conformance suite, Express decompiler, SDKs across Python/TS/Swift/Flutter | AI agents as first-class *reporters* (bug filed via Claude Code, #4979) — dogfooding loop; 6-month spec debate on keyed children (#1745) shows design rigor over speed |
| **OpenUI** | **Integrated platform** + channels + Gateway | Teams deploying assistants into Slack/Teams/WhatsApp/Telegram and, demandingly, Feishu (APAC enterprise) | Own DSL (OpenUI Lang), 5 shipped channel adapters, managed Gateway with billing/free-tier policies | Commercial ecosystem signals: billing disclosure (#2081), free-model usage guidelines — operational, not just technical, maturity |
| **json-render** | **Render library** (React + shadcn) | React developers embedding streaming, AI-generated UIs | Benchmark-driven performance engineering (1,967 elements × 1,000 updates), catalog examples optimized for prompt generation | Deepest investment in render *efficiency* (path-scoped subscriptions, chunk-batched updates) — the streaming-first purist of the group |
| **CopilotKit** | **Full application framework** + runtime | Production app developers integrating copilots into existing React/Vue/Angular/RN apps with Python/LangGraph/Mastra backends | CopilotRuntime, A2A protocol, MCP host, provider breadth (OpenAI-compatible long tail) | Largest surface area and most mature docs/eval investment; architectural consolidation arriving via breaking refactor (#8821) |

---

## 5. Community Momentum & Maturity

- **Most efficient iteration: OpenUI.** 7 of 12 PRs merged, only 3 open issues (none older than ~11 days), functioning Changesets release automation, and an *external* contributor (i-subham23) landing four core-quality fixes in one day — the contribution path demonstrably works.
- **Highest raw volume, most strained: a2ui.** 41 PR updates (top of the ecosystem), but ~19 came from a single author in one day, evals are red on main, zero issue closures, and a 40-PR review backlog. High-energy, pre-release stabilization phase with review-bandwidth risk.
- **Deep but narrow: json-render.** Four contributors account for essentially all activity; zero tagged releases; a 4-PR stacked perf chain creates rework risk. Rapid technical iteration inside a small, concentrated group — bus-factor and release-cadence are the concerns.
- **Largest and most mature audience: CopilotKit.** 20-PR pipeline, highly detailed reproduction reports, same-day community fix for a fresh Slack bug (#8930 → #8931), systematic docs overhaul, and eval infrastructure. But 0 merges today and a 10.5-month-old security-relevant A2A bug (#3170) show release cadence lagging community engagement.

**Maturity ranking (production-readiness of process):** CopilotKit (breadth, docs, evals) ≈ OpenUI (release automation, low backlog) > a2ui (spec rigor, but pre-stable and strained) > json-render (technically ambitious, organizationally earliest).

---

## 6. Trend Signals

1. **Validation is the new trust boundary.** Three of four projects saw the same failure class: AI-generated specs passing validation while silently breaking (json-render #222, a2ui #4961, CopilotKit #8919). For developers building on any of these: never trust a validator you haven't fuzz-tested against round-tripping.
2. **Streaming-first UX is the core value proposition — and the core bug surface.** Chunk-boundary bugs (emoji surrogate pairs, empty lists until stream end) prove real production streaming usage, not demos.
3. **"Deploy where users are" defines the roadmap.** Messaging-channel coverage is the expansion map; the Feishu gap (OpenUI #1951) is the loudest regional demand signal in the ecosystem — APAC enterprise is unserved.
4. **Native multi-platform rendering is now table stakes.** a2ui's Swift/Flutter production blockers and OpenUI/CopilotKit's TS/Swift/Kotlin and React/Vue/Angular parity work show generated UI is expected to escape the browser.
5. **Agent interop (MCP/A2A/memory) is the next battleground — and security lags adoption.** CopilotKit's 10-month-old A2A auth passthrough bug (#3170) is the ecosystem's clearest production-readiness gap; cross-thread memory (supermemory, Claude-Mem) is emerging as a first-class user ask, not vendor marketing.
6. **Cost governance is becoming explicit.** OpenUI documenting that cancelled requests may still be billed (#2081) and CopilotKit's 112k/day retry-storm fix (#8686) signal operational cost awareness arriving in generated-UI stacks.
7. **Generation now outpaces review — the macro-signal.** 84 PRs were updated across the four projects today; 9 merged. With AI agents already filing issues (a2ui) and refreshing dependencies (OpenUI), code *production* is effectively infinite; human review and release decisions are the scarce resource. Teams choosing a dependency should weight merge throughput and release cadence as heavily as feature fit.

**Practical selection guidance:** choose **CopilotKit** for embedding copilots into existing multi-framework apps; **OpenUI** for chat-channel deployment with managed infrastructure (imminent release makes it the low-risk adoption today); **json-render** for maximum streaming render performance in React/shadcn (accept release immaturity); **a2ui** for spec-driven, cross-native-platform UI (wait for the Python patch and a green eval baseline before production commitment).

---

## Per-Project Reports

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui Project Digest — 2026-12-25

*Repository: [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui)*

---

## 1. Today's Overview

a2ui is experiencing an unusually intense burst of development activity: 41 PRs were updated in the last 24 hours (40 open, 1 merged/closed), against 9 active open issues and zero closed issues. The bulk of the PR volume came from a single contributor ([OmShiv](https://redirect.github.com/a2ui-project/a2ui/pull/4985)), who opened ~19 tightly-scoped correctness fixes across the Python core/agent SDKs, eval harness, conformance suite, and Express decompiler — a pattern consistent with a pre-release stabilization wave. However, project health signals are mixed: **evals are currently failing on main** ([#4983](https://redirect.github.com/a2ui-project/a2ui/issues/4983)), no releases were published, and the 40-PR review backlog (opened largely within a single day, on a holiday) creates a review-bandwidth risk for maintainers. Community-side, an active v1.0 adopter ([jukebox](https://redirect.github.com/a2ui-project/a2ui/issues/4961)) is filing sharp spec-conformance bugs, and a SwiftUI icon bug was even filed via Claude Code ([#4979](https://redirect.github.com/a2ui-project/a2ui/issues/4979)) — a signal of the project's own AI-agent-driven audience.

---

## 2. Releases

No new releases were published today. *(The most recent SDK version referenced in issues is Swift SDK `v0.14.0+swift` in [#4958](https://redirect.github.com/a2ui-project/a2ui/issues/4958).)*

---

## 3. Project Progress

**Merged/closed today:** 1 PR (identity not specified in the dataset; 40 remain open).

Despite no releases, today saw major quality-hardening progress:

- **SwiftUI icon rendering fixed:** [#5004](https://redirect.github.com/a2ui-project/a2ui/pull/5004) ([Gravirei](https://redirect.github.com/a2ui-project/a2ui/pull/5004)) maps `m`-prefixed icon names (`mail`, `menu`, `moreVert`, `moreHoriz`) to SF Symbols instead of misinterpreting them as SVG path data — directly resolves [#4979](https://redirect.github.com/a2ui-project/a2ui/issues/4979).
- **Python SDK correctness wave (OmShiv, 19 PRs):**
  - *Data binding & rendering:* type-aware change notifications ([#4985](https://redirect.github.com/a2ui-project/a2ui/pull/4985)), Unix-millisecond date parsing ([#5003](https://redirect.github.com/a2ui-project/a2ui/pull/5003)), Unicode preservation in `formatString` ([#5000](https://redirect.github.com/a2ui-project/a2ui/pull/5000)).
  - *RPC lifecycle robustness:* void RPC semantics ([#5002](https://redirect.github.com/a2ui-project/a2ui/pull/5002)), late-callback/queued-reply race conditions ([#4988](https://redirect.github.com/a2ui-project/a2ui/pull/4988), [#4989](https://redirect.github.com/a2ui-project/a2ui/pull/4989)), async error propagation in sync handlers ([#4994](https://redirect.github.com/a2ui-project/a2ui/pull/4994)).
  - *Tooling & eval infrastructure:* judge verdict validation ([#4992](https://redirect.github.com/a2ui-project/a2ui/pull/4992)), array/key escaping in binding checks ([#4995](https://redirect.github.com/a2ui-project/a2ui/pull/4995)), CI exit-code enforcement ([#4987](https://redirect.github.com/a2ui-project/a2ui/pull/4987)), Direct JSON vs. Express run separation ([#4997](https://redirect.github.com/a2ui-project/a2ui/pull/4997)), ADK tool-call ID preservation ([#4993](https://redirect.github.com/a2ui-project/a2ui/pull/4993)).
  - *Express/decompiler fidelity:* literal key preservation ([#4986](https://redirect.github.com/a2ui-project/a2ui/pull/4986)), per-array JSON blocks ([#4990](https://redirect.github.com/a2ui-project/a2ui/pull/4990)).
  - *Conformance strictness:* component-nesting change detection ([#4991](https://redirect.github.com/a2ui-project/a2ui/pull/4991)), RPC envelope discrimination ([#4999](https://redirect.github.com/a2ui-project/a2ui/pull/4999)), recorded-request JSON preservation ([#5001](https://redirect.github.com/a2ui-project/a2ui/pull/5001)), catalog skill name collisions ([#4996](https://redirect.github.com/a2ui-project/a2ui/pull/4996)), HTTP schema `$ref` resolution ([#4998](https://redirect.github.com/a2ui-project/a2ui/pull/4998)).

**Assessment:** This is breadth-first hardening rather than feature work — strongly suggests the team is converging on a Python SDK patch release and/or a stable eval baseline.

---

## 4. Community Hot Topics

1. **[#1745 — Spec: children are unkeyed](https://redirect.github.com/a2ui-project/a2ui/issues/1745)** (P1, 9 comments — most-discussed issue, active again as of 2026-12-24, open since June). Underlying need: without stable keys on collection children, renderers cannot correctly *move* (reorder) items — a fundamental efficiency/correctness gap for data-driven UIs. The 6-month discussion duration shows this is a genuinely contested spec-level design decision, not a quick fix.
2. **[#4458 — Flutter Slider shows unrounded floats](https://redirect.github.com/a2ui-project/a2ui/issues/4458)** (P2, 4 comments, triaged/assigned, still active 2026-12-24). Underlying need: cross-renderer display polish; users expect consistent number formatting (`0–5000` budget sliders) across the Basic catalog.
3. **[#4595 — Macros in TS and Python agent SDKs](https://redirect.github.com/a2ui-project/a2ui/issues/4595)** (P1, updated today). Underlying need: ergonomic, typesafe UI construction for agent developers; the linked [blueprint](https://github.com/a2ui-project/a2ui/blob/main/blueprints/features/typesafe_builder_api.blueprint.md) and [docs](https://github.com/a2ui-project/a2ui/blob/main/docs/site/src/content/docs/guides/macros.mdx) indicate this is already in active design.
4. **Notable signal:** [#4979](https://redirect.github.com/a2ui-project/a2ui/issues/4979) was *opened by Claude Code* (T3 Code, claude-opus) — an AI agent filing bugs against an AI-agent UI framework, and a human contributor ([Gravirei](https://redirect.github.com/a2ui-project/a2ui/pull/5004)) fixing it within a day. This tight loop is a distinctive health indicator.

---

## 5. Bugs & Stability

Ranked by severity:

| Rank | Issue | Severity | Fix Status |
|---|---|---|---|
| 1 | [#4958](https://redirect.github.com/a2ui-project/a2ui/issues/4958) — Swift SDK 0.14.0 crashes (`EXC_BAD_ACCESS` in `NodeResolver.resolveNode`) in release builds (`-O`, Swift 6.2.1) | **Crash — blocks production Swift use** | ⚠️ No fix PR visible in today's data; 0 maintainer comments |
| 2 | [#4983](https://redirect.github.com/a2ui-project/a2ui/issues/4983) — Evals failed on `main` for commit `dcc9f18` | **CI red on main** | Partially addressed by eval-infrastructure PRs ([#4987](https://redirect.github.com/a2ui-project/a2ui/pull/4987), [#4992](https://redirect.github.com/a2ui-project/a2ui/pull/4992), [#4995](https://redirect.github.com/a2ui-project/a2ui/pull/4995), [#4997](https://redirect.github.com/a2ui-project/a2ui/pull/4997)) — open, unmerged |
| 3 | [#4979](https://redirect.github.com/a2ui-project/a2ui/issues/4979) — SwiftUI `Icon` renders nothing for `m`-prefixed names | Functional, user-visible | ✅ Fix PR [#5004](https://redirect.github.com/a2ui-project/a2ui/pull/5004) open |
| 4 | [#4961](https://redirect.github.com/a2ui-project/a2ui/issues/4961) — v1.0 validation accepts v0.9 `{"path"}`/`{"call"}` as literal objects | Silent spec-conformance hazard | Waiting for author response |
| 5 | [#4959](https://redirect.github.com/a2ui-project/a2ui/issues/4959) — Express can't write `@accessibility`; decompiler drops it | **Accessibility gap** (unnamed icon-only buttons) | Waiting for author response |
| 6 | [#4982](https://redirect.github.com/a2ui-project/a2ui/issues/4982) — `@a2ui/markdown-it` renders links/images the Basic catalog `Text` spec excludes | Spec/impl divergence | No fix PR yet |
| 7 | [#4458](https://redirect.github.com/a2ui-project/a2ui/issues/4458) — Flutter Slider displays raw floats for ranges > 1000 | P2 polish | Assigned for triage; no fix PR yet |

Additionally, the OmShiv PR wave proactively fixes unreported latent bugs (RPC ID-reuse races [#4988](https://redirect.github.com/a2ui-project/a2ui/pull/4988)/[#4989](https://redirect.github.com/a2ui-project/a2ui/pull/4989), Unicode corruption [#5000](https://redirect.github.com/a2ui-project/a2ui/pull/5000), `2026`-keyed map exploding into a 2,027-element array [#4986](https://redirect.github.com/a2ui-project/a2ui/pull/4986)) — suggesting the Python stack had meaningful hidden depth-of-bug surface.

---

## 6. Feature Requests & Roadmap Signals

- **Agent SDK macros ([#4595](https://redirect.github.com/a2ui-project/a2ui/issues/4595), P1):** Strongest roadmap signal — internal design docs (`go/a2ui-macros`, improvements doc), a committed [blueprint](https://github.com/a2ui-project/a2ui/blob/main/blueprints/features/typesafe_builder_api.blueprint.md), and already-written [user docs](https://github.com/a2ui-project/a2ui/blob/main/docs/site/src/content/docs/guides/macros.mdx) exist in-repo. **Prediction: ships in the next TS/Python SDK release.**
- **Keyed children spec change ([#1745](https://redirect.github.com/a2ui-project/a2ui/issues/1745), P1):** Re-activated after 6 months with 9 comments — spec revision momentum appears to be building. Likely a v1.x spec patch rather than near-term, given breaking-change weight.
- **Epoch-millisecond dates in Python ([#5003](https://redirect.github.com/a2ui-project/a2ui/pull/5003)):** Aligns Python with the web change in #4934 — expect inclusion in the next Python patch.
- **Swift SDK icon mapping ([#5004](https://redirect.github.com/a2ui-project/a2ui/pull/5004)):** Small, self-contained, fixes an open bug — a natural near-term Swift SDK patch candidate, potentially bundled with a fix for the [#4958](https://redirect.github.com/a2ui-project/a2ui/issues/4958) release-build crash.

---

## 7. User Feedback Summary

**Pain points:**
- **Cross-renderer inconsistency** is the dominant theme: three separate renderer bugs today (Swift [#4958](https://redirect.github.com/a2ui-project/a2ui/issues/4958)/[#4979](https://redirect.github.com/a2ui-project/a2ui/issues/4979), Flutter [#4458](https://redirect.github.com/a2ui-project/a2ui/issues/4458)) — users building on Swift and Flutter adapters are hitting real production blockers, which also confirms genuine multi-platform adoption.
- **v0.9 → v1.0 migration sharp edges** ([#4961](https://redirect.github.com/a2ui-project/a2ui/issues/4961)): the validation layer being permissive where the spec is strict risks silent interop bugs for migrating users.
- **Accessibility tooling gap** ([#4959](https://redirect.github.com/a2ui-project/a2ui/issues/4959)): agents using Express literally cannot name icon-only buttons — a compliance blocker for a11y-sensitive deployments.
- **i18n correctness** ([#5000](https://redirect.github.com/a2ui-project/a2ui/pull/5000)): Unicode (東京, Zürich) corruption in `formatString` indicates non-ASCII users see escape garbage.

**Satisfaction signals:** Users are reading the spec closely enough to catch validation-vs-spec discrepancies — engaged, expert-level adoption. Issue-to-fix turnaround for [#4979](https://redirect.github.com/a2ui-project/a2ui/issues/4979) → [#5004](https://redirect.github.com/a2ui-project/a2ui/pull/5004) was under 24 hours, an excellent responsiveness indicator. AI-assisted issue filing via Claude Code suggests the developer-audience toolchain is maturing alongside the project.

---

## 8. Backlog Watch

Items needing maintainer attention:

1. **[#1745](https://redirect.github.com/a2ui-project/a2ui/issues/1745)** — P1 spec issue, **open ~6 months**, 9 comments, re-activated 2026-12-24. The oldest and most consequential open item; the spec decision on keyed children gates renderer efficiency work across all adapters.
2. **[#4958](https://redirect.github.com/a2ui-project/a2ui/issues/4958)** — Swift release-build crash, **0 comments since filing (2026-12-23)**, no triage status, no fix PR. Highest-impact unaddressed bug in the queue.
3. **[#4458](https://redirect.github.com/a2ui-project/a2ui/issues/4458)** — P2, open ~25 days, triaged and assigned but no fix PR yet.
4. **[#4595](https://redirect.github.com/a2ui-project/a2ui/issues/4595)** — P1 feature request, 1 comment in 3 weeks; docs exist but the tracking issue is quiet.
5. **Review-bandwidth risk:** 40 open PRs, of which ~19 were opened *today* by a single author. Without prompt review, this risks both contributor frustration and a growing merge-conflict surface across the overlapping Python-core fixes ([#4988](https://redirect.github.com/a2ui-project/a2ui/pull/4988)–[#5003](https://redirect.github.com/a2ui-project/a2ui/pull/5003) all touch adjacent code paths).
6. **Stale-author watch:** [#4961](https://redirect.github.com/a2ui-project/a2ui/issues/4961) and [#4959](https://redirect.github.com/a2ui-project/a2ui/issues/4959) are both `waiting-for-author-response` — if the reporter (jukebox, a high-quality v1.0 adopter) disengages, valuable conformance signals will be lost.

---

**Health verdict:** 🔶 **Active but strained.** Development throughput is exceptional (41 PR updates/day, high fix quality, sub-24h bug-to-fix loops), but with evals red on main, zero issue closures, zero releases, a 6-month-old P1 spec decision, and a sudden 40-PR review pile-up, the project's bottleneck has clearly shifted from *writing code* to *reviewing and releasing it*.

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI Project Digest — 2026-12-25

**Repo:** [thesysdev/openui](https://github.com/thesysdev/openui) | **Data window:** last 24h

---

## 1. Today's Overview

OpenUI maintained strong, healthy momentum over the past 24 hours: **12 PRs updated (5 open, 7 merged/closed)** against a notably small issue load of **3 open items (0 closed, 1 newly filed today)**. No release shipped, but an open Changesets release PR ([#2078](https://redirect.github.com/thesysdev/openui/pull/2078)) signals an npm version bump is queued and imminent. Activity was split between core maintainers (AbhinRustagi, ritvik-thesys) delivering Python-parity and Gateway docs work, and a productive external contributor (i-subham23) who landed **four cross-platform correctness fixes in a single day**. The day's theme is consolidation — form/input correctness, dashboard behavior, and billing/documentation hardening — consistent with pre-release stabilization rather than new surface area. **Health assessment: strong** — high fix velocity, low issue backlog, growing contributor base, and functioning release automation.

---

## 2. Releases

No new releases published in the last 24 hours. However, [PR #2078 "chore: version packages"](https://redirect.github.com/thesysdev/openui/pull/2078) (opened by the Changesets GitHub Action on 12-24) is open and ready to merge — merging it will auto-publish packages to npm. The queued release is expected to bundle the four form/validation fixes, the py-server prompt parity change, and the Gateway docs updates detailed below. No breaking changes are flagged beyond the ongoing `cloud: true` deprecation path (#2005, #2053).

---

## 3. Project Progress

**7 PRs merged/closed today**, dominated by correctness fixes:

**Form & data integrity (contributor: i-subham23):**
- [#2040](https://redirect.github.com/thesysdev/openui/pull/2040) `fix(lang-core)` — Two-way binding now works for indexed/nested `$variable` fields (`$items[i].done`, `$names[0]`, `$form.name`). To-do checkboxes inside `@Each` previously failed to persist changes.
- [#2038](https://redirect.github.com/thesysdev/openui/pull/2038) `fix(intelligent-ui)` — Form isolation: submitting one form no longer sends another form's field values (a payment card number was previously carried by an unrelated feedback form); untouched fields now submit correctly.
- [#2041](https://redirect.github.com/thesysdev/openui/pull/2041) `fix(validation)` — `required` now rejects whitespace-only strings, uniformly across TypeScript, Swift, and Kotlin clients.
- [#2039](https://redirect.github.com/thesysdev/openui/pull/2039) `fix(intelligent-ui)` — Select/RadioGroup/SegmentedControl numeric strings ("360", "6.5") are now readable in calculations via `acceptNumericStrings`, fixing `@Payment` flows that returned 0/empty.

**Runtime parity & docs (maintainers):**
- [#2075](https://redirect.github.com/thesysdev/openui/pull/2075) `feat(py-server)` — Python `generate_system_prompt` now matches `@openuidev/server` without requiring `cloud: true`, completing the deprecation follow-through.
- [#2080](https://redirect.github.com/thesysdev/openui/pull/2080) `docs(gateway)` — New "Free model usage guidelines" section (intended use cases; behavior that revokes access).
- [#2081](https://redirect.github.com/thesysdev/openui/pull/2081) `docs(gateway)` — Discloses that stopped requests may still be charged in full by some providers.

**Still in flight (5 open PRs):** [#2076](https://redirect.github.com/thesysdev/openui/pull/2076) (Stop button cancels dashboard build; closed tab doesn't), [#2079](https://redirect.github.com/thesysdev/openui/pull/2079) (skip refresh intervals on static queries), [#2077](https://redirect.github.com/thesysdev/openui/pull/2077) (pluggable favicon resolver), [#2063](https://redirect.github.com/thesysdev/openui/pull/2063) (bot-driven template/example dependency refresh), [#2078](https://redirect.github.com/thesysdev/openui/pull/2078) (version bump).

---

## 4. Community Hot Topics

- **[Issue #1951](https://redirect.github.com/thesysdev/openui/issues/1951) — Feishu (Lark) card channel** (2 comments, active through 12-24). The most-discussed open issue. `@openuidev/channels` already renders OpenUI Lang natively in Slack, Teams, Discord, Telegram, and WhatsApp; Feishu users are stuck with markdown fallbacks or custom adapters despite Feishu's native Card JSON 2.0 format. *Underlying need:* APAC/Chinese enterprise market coverage — the clearest geographic expansion signal in the tracker.
- **[Issue #2000](https://redirect.github.com/thesysdev/openui/issues/2000) — supermemory booking-assistant cookbook** (1 comment, updated 12-24). Filed by supermemory's team following DMs with a maintainer. *Underlying need:* cross-thread agent memory (a returning-guest booking scenario), plus evidence that memory vendors view OpenUI cookbooks as a distribution channel — a healthy ecosystem-partnership signal.
- **[Issue #2082](https://redirect.github.com/thesysdev/openui/issues/2082) — Component candidate survey (new today)**. A community member scored **126 public repositories** for fit as `@openuidev` components. *Underlying need:* roadmap intelligence from a power user; shows the component ecosystem is the community's biggest growth curiosity.
- **Contribution activity:** i-subham23's four merged fixes in one day is the standout — the contribution path for non-trivial core fixes is demonstrably working.

---

## 5. Bugs & Stability

No new crash or regression reports in issues today; all known bugs landed fixes within the window. Ranked by severity:

| Rank | Issue/PR | Severity | Description | Fix status |
|---|---|---|---|---|
| 1 | [#2038](https://redirect.github.com/thesysdev/openui/pull/2038) | **High** (data leakage) | Cross-form field leakage — payment card data was sent with an unrelated feedback form | ✅ Merged/closed 12-24 |
| 2 | [#2040](https://redirect.github.com/thesysdev/openui/pull/2040) | **High** (core reactivity) | Two-way binding silently broken for indexed `$variable` items; `@Each` checkboxes didn't persist | ✅ Merged/closed 12-24 |
| 3 | [#2039](https://redirect.github.com/thesysdev/openui/pull/2039) | Medium | Numeric-string selections produced 0/empty in calculations (`@Payment` with "360") | ✅ Merged/closed 12-24 |
| 4 | [#2041](https://redirect.github.com/thesysdev/openui/pull/2041) | Medium | Whitespace-only input bypassed `required` validation on all three client platforms | ✅ Merged/closed 12-24 |

**Cost/stability note:** [#2081](https://redirect.github.com/thesysdev/openui/pull/2081) documents a provider-side behavior — cancelled requests may still be charged in full — not a code defect, but a material surprise risk for cost-sensitive users.

---

## 6. Feature Requests & Roadmap Signals

- **Feishu/Lark channel ([#1951](https://redirect.github.com/thesysdev/openui/issues/1951))** — Highest-probability next-version feature given the channels-expansion trajectory (5 platforms already shipped) and sustained discussion.
- **Dashboard Stop semantics ([#2076](https://redirect.github.com/thesysdev/openui/pull/2076))** — Open and freshly active; likely part of the pending release. Stop cancels an in-flight dashboard build; tab close/thread switch/connection loss does not (dashboard completes and is preserved).
- **Static-query refresh optimization ([#2079](https://redirect.github.com/thesysdev/openui/pull/2079))** and **favicon resolver ([#2077](https://redirect.github.com/thesysdev/openui/pull/2077))** — polish-tier, plausible near-term merges.
- **Component roadmap ([#2082](https://redirect.github.com/thesysdev/openui/issues/2082))** — The 126-repo survey will inform which visualization libraries get official `@openuidev` components; expect decisions (not code) as the next output.
- **Memory integration ([#2000](https://redirect.github.com/thesysdev/openui/issues/2000))** — A cookbook addition is a low-cost acceptance path if maintainers green-light the supermemory collaboration.
- **`cloud: true` deprecation** — Now complete on the Python side ([#2075](https://redirect.github.com/thesysdev/openui/pull/2075)); users on the old flag should migrate when the version PR merges.

---

## 7. User Feedback Summary

**Pain points surfaced (by real usage):**
- **Enterprise messaging coverage gap:** Feishu teams report being forced into markdown fallbacks or maintaining bespoke card adapters — the loudest regional dissatisfaction signal.
- **No persistent memory across threads:** the booking-assistant scenario (a new thread knows nothing about a returning guest) frames memory as a first-class user ask, not just vendor marketing.
- **Wasteful polling:** dashboards refreshing static data every 60s was flagged as needless load; live-watch cases want 30s ([#2079](https://redirect.github.com/thesysdev/openui/pull/2079)).
- **Privacy/egress concern:** hard dependency on Google's favicon service is unacceptable for some deployments ([#2077](https://redirect.github.com/thesysdev/openui/pull/2077)).
- **Billing opacity:** users weren't told stopped requests may be charged in full — now documented ([#2081](https://redirect.github.com/thesysdev/openui/pull/2081)).

**Sentiment:** Constructive and engaged. The form-fix cluster (#2038–#2041) reveals users running genuine multi-form payment flows — production-grade usage, not demos. Ecosystem partners are proactively seeking integration, and external contributors are shipping core-quality fixes. No hostile or churn-risk threads in the window.

---

## 8. Backlog Watch

- **[Issue #1951](https://redirect.github.com/thesysdev/openui/issues/1951)** (open 11 days, since 12-14) — Feishu channel request has 2 comments but no visible maintainer assignment. Non-trivial work (new Card JSON 2.0 adapter); needs explicit triage: accept/decline/roadmap-label.
- **[Issue #2000](https://redirect.github.com/thesysdev/openui/issues/2000)** (open 9 days, since 12-16) — supermemory's vendor proposal is awaiting a maintainer response after prior DMs; a simple accept/decline would unblock their content investment.
- **[PR #2063](https://redirect.github.com/thesysdev/openui/pull/2063)** (open 3 days) — Bot-generated template/example dependency refresh with passing verification contracts; low-risk, quick-merge candidate that unblocks downstream template users.
- **[PR #2078](https://redirect.github.com/thesysdev/openui/pull/2078)** — The version PR should not linger; the four merged fixes and py-server change are accumulating in it.

**Overall backlog posture:** Clean. Only 3 open issues total and no items older than ~11 days — unusually healthy for a project at this activity level. The risk is not backlog volume but **decision latency** on the two partnership/expansion questions (#1951, #2000) that external parties are actively waiting on.

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render Project Digest — 2026-12-25

**Repository:** [vercel-labs/json-render](https://github.com/vercel-labs/json-render)

---

## 1. Today's Overview

json-render had a high-throughput day: 12 tracked items updated within the last 24 hours (1 issue, 11 PRs), with 10 PRs still open and both the long-standing validation issue [#222](https://redirect.github.com/vercel-labs/json-render/issues/222) and its companion fix [PR #654](https://redirect.github.com/vercel-labs/json-render/pull/654) reaching closed status on 2026-12-24. Activity is heavily driven by contributor **lahfir**, whose stacked PR series targets streaming correctness and React rendering performance, complemented by community fixes from **Railly** and **zbalda**. No releases were published today, so progress is concentrated in the review pipeline rather than shipped code — the project shows no tagged releases in the tracked window at all. Overall health is strong on contribution throughput, but 10 open PRs all touched in a single day points to a growing maintainer-review bottleneck.

---

## 2. Releases

No new releases in this reporting period; no releases are listed for the project in the tracked window.

---

## 3. Project Progress

**Closed today (2026-12-24):**
- [Issue #222](https://redirect.github.com/vercel-labs/json-render/issues/222) — `catalog.validate()` silently stripping `on`, `repeat`, `watch`, and `state` from specs. Open since 2026-03-16 (~9 months), now resolved.
- [PR #654](https://redirect.github.com/vercel-labs/json-render/pull/654) — `fix(chat): preserve spec state through catalog.validate`. Shown as CLOSED (merge status not confirmed by the data); it fixed `@json-render/chat` resolving `$state`/`$item`/`$index`/`$template` against schemas that never declared `state`. Worth verifying whether the fix merged or was superseded.

**Advanced in review (open, updated today):**
- **Streaming correctness:** [#614](https://redirect.github.com/vercel-labs/json-render/pull/614) (immutable path-cloned state snapshots), [#609](https://redirect.github.com/vercel-labs/json-render/pull/609) (SpecStream patch guards + unified diagnostics)
- **React performance stack:** [#658](https://redirect.github.com/vercel-labs/json-render/pull/658) → [#660](https://redirect.github.com/vercel-labs/json-render/pull/660) → [#661](https://redirect.github.com/vercel-labs/json-render/pull/661) → [#662](https://redirect.github.com/vercel-labs/json-render/pull/662) — a dependency-chained series moving from whole-state subscription to path-scoped subscriptions, selective re-rendering, chunk-batched updates, and scoped diffing
- **Schema alignment:** [#593](https://redirect.github.com/vercel-labs/json-render/pull/593) (DynamicValueSchema vs. `resolveActionParam` expression support)
- **Catalog & component quality:** [#634](https://redirect.github.com/vercel-labs/json-render/pull/634) (examples for 24 shadcn components), [#633](https://redirect.github.com/vercel-labs/json-render/pull/633) (typed Card `gap` prop)
- **Docs security hygiene:** [#666](https://redirect.github.com/vercel-labs/json-render/pull/666) (sanitizeUrl in docs examples)

---

## 4. Community Hot Topics

- **[Issue #222](https://redirect.github.com/vercel-labs/json-render/issues/222)** is the only item with measurable engagement (2 comments, 1 👍) and the day's only issue activity. The underlying need is clear: **validation must be a lossless trust gate for AI-generated specs**. Users generating specs with LLMs and round-tripping them through `catalog.validate()` got `success: true` while event handlers, repeaters, and state were silently dropped — a spec that "renders correctly when used directly breaks completely after validation." Its closure (paired with PR #654's chat-side fix) is the day's most user-visible win.
- The **performance PR series** ([#660](https://redirect.github.com/vercel-labs/json-render/pull/660) benchmarking 1,967 real shadcn elements × 1,000 state updates) reflects the community's core use case: **streaming AI-generated UIs that must render incrementally and cheaply**.
- Engagement is deep but narrow — four distinct names (lahfir, Railly, zbalda, rohanajayjain) account for all tracked activity; PRs show no recorded comments/reactions, so broad user discussion remains thin.

---

## 5. Bugs & Stability

| Rank | Issue | Severity | Status |
|---|---|---|---|
| 1 | [#222](https://redirect.github.com/vercel-labs/json-render/issues/222) — `catalog.validate()` silently strips `on`/`repeat`/`watch`/`state`; specs break after validation | **High** (silent data loss) | ✅ Closed 2026-12-24; fix in [PR #654](https://redirect.github.com/vercel-labs/json-render/pull/654) (closed, merge unconfirmed) |
| 2 | [#614](https://redirect.github.com/vercel-labs/json-render/pull/614) — streaming state appends mutate arrays in place; shallow republish means `repeat` lists stay **empty until the stream finishes** | **High** (functional correctness) | 🔧 Fix PR open since 2026-12-16 |
| 3 | [#609](https://redirect.github.com/vercel-labs/json-render/pull/609) — SpecStream throws `TypeError` on non-string `path`/`from`; malformed lines and failed `test` patches dropped **without diagnostics** | **Medium-High** | 🔧 Fix PR open since 2026-12-16 |
| 4 | [#593](https://redirect.github.com/vercel-labs/json-render/pull/593) — `DynamicValueSchema` rejects valid expressions (`$item`, `$index`, `$bindState`, `$bindItem`, `$template`, `$computed`, `$cond`), arrays, and nested objects that `resolveActionParam` accepts → false validation failures | **Medium** | 🔧 Fix PR open since 2026-12-15 |
| 5 | [#666](https://redirect.github.com/vercel-labs/json-render/pull/666) — docs examples bypass `sanitizeUrl`, contradicting the project's own security guidance for AI-generated/shared specs | **Low** (docs hygiene) | 🔧 Fix PR open since 2026-12-24 |

No crashes or production regressions beyond the above were reported today; every open bug already has an open fix PR.

---

## 6. Feature Requests & Roadmap Signals

- **Renderer performance as the strategic focus:** the stacked chain [#658](https://redirect.github.com/vercel-labs/json-render/pull/658) (path-based state subscriptions) → [#660](https://redirect.github.com/vercel-labs/json-render/pull/660) (render only state-readers) → [#661](https://redirect.github.com/vercel-labs/json-render/pull/661) (one React update per network chunk) → [#662](https://redirect.github.com/vercel-labs/json-render/pull/662) (diff only replaced elements) is a coherent roadmap toward streaming-first rendering.
- **AI-output robustness:** [#609](https://redirect.github.com/vercel-labs/json-render/pull/609)'s unified diagnostics and patch validation hardens the pipeline against malformed LLM-generated patches.
- **Catalog quality for prompt generation:** [#634](https://redirect.github.com/vercel-labs/json-render/pull/634) adds examples to all 36 catalog components — direct investment in the "AI-friendly component catalog" story.
- **API surface growth:** [#633](https://redirect.github.com/vercel-labs/json-render/pull/633) adds a typed Card `gap` prop (refs [#145](https://redirect.github.com/vercel-labs/json-render/issues/145)).

**Prediction for next version:** with zero tagged releases and this much churn, the next release likely bundles the streaming immutability fix (#614), schema alignment (#593), the React perf stack, and catalog examples. Breaking-change candidates: the explicit SpecStream line-outcome API (#609) and the `DynamicValueNode` type exports (#593).

---

## 7. User Feedback Summary

- **Pain point — validation trust:** users feeding AI-generated specs through `catalog.validate()` got silent field loss that completely broke rendering ([#222](https://redirect.github.com/vercel-labs/json-render/issues/222), 👍 1). This is the clearest documented user-facing failure mode.
- **Pain point — partial streaming:** `repeat` lists rendering empty until a stream completes ([#614](https://redirect.github.com/vercel-labs/json-render/pull/614)) undermines the streaming UX that is the project's core value proposition.
- **Pain point — scale:** every state write re-rendering every element made large AI-generated pages (1,967 elements) unusably slow ([#660](https://redirect.github.com/vercel-labs/json-render/pull/660)).
- **Pain point — docs consistency:** examples not following the project's own `sanitizeUrl` security rule ([#666](https://redirect.github.com/vercel-labs/json-render/pull/666)).
- **Use cases observed:** AI/LLM-generated specs streamed into shadcn-based UIs; chat-driven rendering via `@json-render/chat`.
- **Sentiment:** constructive and engineering-focused; closing a 9-month-old validation bug is a positive satisfaction signal, but the very low comment volume (2 total across all items) suggests limited broad-based user feedback in this window.

---

## 8. Backlog Watch

- **[#222](https://redirect.github.com/vercel-labs/json-render/issues/222) closure follow-up:** the paired fix was chat-specific (declaring `state` in card/modal schemas). Confirm the core guarantee — that `catalog.validate()` never silently drops behavior fields for *any* schema — is systemic, not patched per-schema.
- **Aging PRs awaiting review:** [#593](https://redirect.github.com/vercel-labs/json-render/pull/593) (10 days open), [#609](https://redirect.github.com/vercel-labs/json-render/pull/609) and [#614](https://redirect.github.com/vercel-labs/json-render/pull/614) (9 days open) — substantive core fixes with no recorded review discussion.
- **Merge-queue risk:** the stacked perf chain [#658](https://redirect.github.com/vercel-labs/json-render/pull/658) → [#660](https://redirect.github.com/vercel-labs/json-render/pull/660) → [#661](https://redirect.github.com/vercel-labs/json-render/pull/661) → [#662](https://redirect.github.com/vercel-labs/json-render/pull/662) (plus cross-references to #659, #564, #632) means any change to an early PR forces rework across the whole series.
- **[PR #654](https://redirect.github.com/vercel-labs/json-render/pull/654) status ambiguity:** closed without a confirmed merge — verify the intended fix path for chat spec state wasn't dropped.
- **Release cadence:** with 10 open PRs updated in one day and zero tagged releases, cutting a versioned release would help downstream consumers (especially AI-agent integrators) track this substantial churn.

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit Project Digest — 2026-12-25

## 1. Today's Overview

CopilotKit shows a holiday-throttled but healthy activity profile on Christmas Day: 20 open PRs were updated (0 merged/closed), 2 issues saw activity (0 closed), and no releases were cut. The signal is one of a large, active pipeline rather than shipping velocity — the bulk of movement is a long-running documentation modernization effort, a batch of community-submitted bug fixes, and an unusually fast turnaround on a fresh Slack streaming bug (issue filed 2026-12-24, fix PR opened today). The main health concern remains the long tail: a security-relevant A2A authorization bug (#3170) is now ~10.5 months old and still unresolved. Overall, inflow quality is strong (detailed, reproducible reports), and contributor responsiveness to new issues is excellent.

## 2. Releases

No new releases were published in this reporting period, and no recent release history was returned. The growing backlog of open fix PRs (#8919, #8910, #8931, #8401, #8811) plus a breaking-change refactor (#8821) suggests release debt is accumulating — see Backlog Watch.

## 3. Project Progress

No PRs were merged or closed today. In-flight work that advanced (received updates):

- **[#8931](https://redirect.github.com/CopilotKit/CopilotKit/pull/8931) — Slack surrogate-pair chunking fix** (opened today): directly addresses yesterday's issue #8930; a same-day community fix response.
- **[#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821) — Breaking refactor: shared MCP Apps host in core**: consolidates MCP Apps integration for React/Vue/Angular, removing a separate package. Signals architectural direction for the next major iteration.
- **[#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686) — Runtime resilience fix**: stops retry storms to the managed Intelligence gateway and lets self-hosted runtimes degrade gracefully on malformed keys.
- **[#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811) — `@ag-ui/langgraph` bump to 0.0.49**: fixes premature `RUN_FINISHED` events before final LangGraph state arrives.
- **Docs overhaul stack** (mostly by tylerslaton): per-framework quickstarts ([#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)), search ranking ([#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)), Python/A2UI docs ([#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354)), Vue sub-agent examples ([#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456)), plus the preview-only stack head [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483).
- **Showcase/eval infrastructure**: evidence-gated pass rules ([#8927](https://redirect.github.com/CopilotKit/CopilotKit/pull/8927)) and outage-vs-failure separation ([#8925](https://redirect.github.com/CopilotKit/CopilotKit/pull/8925)) — growing investment in automated integration verification.

## 4. Community Hot Topics

- **[#3170 — A2A authorization header not passed to agents](https://redirect.github.com/CopilotKit/CopilotKit/issues/3170)** (5 comments, the most-discussed item): users deploying A2A agents behind auth need credential passthrough from the CopilotRuntime to remote A2A endpoints. Underlying need: production-grade, secure agent-to-agent (A2A protocol) deployments — a signal that A2A interop is a real adoption path, not just a demo feature. Still open after 10+ months despite being bumped today.
- **[#8930 — Slack reply corruption when a chunk cut lands inside an emoji](https://redirect.github.com/CopilotKit/CopilotKit/issues/8930)** (1 comment): `ChunkedMessageStream` can split a UTF-16 surrogate pair, causing long Slack replies to fail or lose text. Underlying need: robust long-form streaming on messaging channels, where CopilotKit assistants increasingly live. A fix PR ([#8931](https://redirect.github.com/CopilotKit/CopilotKit/pull/8931)) appeared within ~1 day.
- PR threads show essentially no comment activity today — community energy is flowing into new contributions rather than review discussion, consistent with reduced maintainer bandwidth over the holidays.

## 5. Bugs & Stability

Ranked by severity:

1. **HIGH — A2A auth header not forwarded** ([#3170](https://redirect.github.com/CopilotKit/CopilotKit/issues/3170)): auth credentials dropped when routing to A2A agents. Security-adjacent and blocks production A2A usage. **No fix PR visible in today's data.** Open since 2026-02-09 — the oldest active item.
2. **HIGH — Silent retry storm / poor fail-fast behavior** ([#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686), fix PR): a self-hosted runtime with a placeholder key has been hammering `wss://realtime.intelligence.copilotkit.ai` **~112k times/day for two months** (all 403s). Fix validates key shape and stops retrying refused handshakes.
3. **MEDIUM — Slack message loss/failure on emoji boundaries** ([#8930](https://redirect.github.com/CopilotKit/CopilotKit/issues/8930) → fix in [#8931](https://redirect.github.com/CopilotKit/CopilotKit/pull/8931)): lone high surrogate at a chunk boundary breaks `@slack/web-api` sends.
4. **MEDIUM — Run-killing ZodError on empty tool results** ([#8919](https://redirect.github.com/CopilotKit/CopilotKit/pull/8919), fix PR): `JSON.stringify(undefined)` yields no `content`, so `TOOL_CALL_RESULT` fails validation and terminates the whole run.
5. **MEDIUM — LangGraph `RUN_FINISHED` before final state** ([#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811), fix PR via dependency bump to `@ag-ui/langgraph` 0.0.49): state-consistency bug on stream close.
6. **LOW-MEDIUM — `*/*` accept-filter ignored inside comma-separated lists** ([#8910](https://redirect.github.com/CopilotKit/CopilotKit/pull/8910), fix PR) and **JSON-schema converter `TypeError` on untyped/omitted array items** ([#8401](https://redirect.github.com/CopilotKit/CopilotKit/pull/8401), fix PR).

Net: 5 of 6 known bugs have fix PRs sitting open — the pipeline is healthy; merge throughput is the bottleneck.

## 6. Feature Requests & Roadmap Signals

- **Multi-framework parity is a priority**: the Vue/Angular/React Native quickstart stack ([#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486), [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456), [#8382](https://redirect.github.com/CopilotKit/CopilotKit/pull/8382)) indicates deliberate expansion beyond React.
- **MCP as strategic surface**: core-level MCP Apps host ([#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821)), Claude-Mem MCP examples ([#8929](https://redirect.github.com/CopilotKit/CopilotKit/pull/8929)), A2UI auto-injection docs ([#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354)).
- **Channels expansion**: Slack hardening ([#8931](https://redirect.github.com/CopilotKit/CopilotKit/pull/8931)) and WhatsApp docs fixes ([#7607](https://redirect.github.com/CopilotKit/CopilotKit/pull/7607)) support the "assistant deployed to messaging platforms" use case.
- **Provider breadth**: Hopscotch added to OpenAI-compatible providers ([#8926](https://redirect.github.com/CopilotKit/CopilotKit/pull/8926)), continuing the pattern of cheap provider-list additions.
- **Prediction for the next release**: expect a consolidation release bundling the runtime/channels fixes (#8919, #8910, #8401, #8931, #8811, #8686) once the holiday period ends, likely followed by a larger minor/major version gated on the breaking #8821 refactor and the docs stack. #8686 has operational urgency (external gateway load) and should be prioritized.

## 7. User Feedback Summary

- **Pain points**: (1) A2A auth passthrough failures blocking production agent deployments; (2) unreliable long-reply streaming to Slack; (3) self-hosted misconfiguration producing months-long silent retry storms — users want fail-fast diagnostics and clear key-validation errors; (4) DX friction where benign inputs (empty tool return, untyped JSON schema, `*/*` in accept lists) cause crashes or validation errors; (5) docs drift — dead WhatsApp demo links, missing framework-specific quickstarts, quickstarts importing undeclared deps.
- **Use cases visible in reports**: Vercel-hosted A2A agents with remote agent runtimes, Slack/WhatsApp channel assistants, self-hosted CopilotRuntime deployments, Python + LangGraph agent backends, Mastra state rendering, MCP integrations (Claude-Mem, Claude Desktop ecosystem).
- **Sentiment**: constructive and technically detailed — reporters provide reproduction steps, package versions, and root-cause hypotheses (e.g., #8930's analysis of `ChunkedMessageStream`), and external contributors submit same-day fixes. This is an engaged, developer-heavy userbase; the dissatisfaction signal is concentrated almost entirely on merge latency and the ancient A2A auth bug.

## 8. Backlog Watch

Items needing maintainer attention:

- **[#3170](https://redirect.github.com/CopilotKit/CopilotKit/issues/3170)** (open since 2026-02-09, ~10.5 months, 5 comments): the longest-standing and most security-relevant open bug; no linked fix PR. Highest triage priority.
- **[#7607](https://redirect.github.com/CopilotKit/CopilotKit/pull/7607)** (open since 2026-10-03, ~3 months): trivial docs fix (dead WhatsApp links) — low-risk, quick merge candidate.
- **[#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686)** (open 18 days): operational impact on both users and CopilotKit's managed infrastructure argues for expedited review.
- **[#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811)** (open 10 days): low-risk dependency bump fixing a state-correctness bug; easy win.
- **[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)** (open ~6.5 weeks): quickstart fix containing fail-closed auth examples — security-relevant content sitting unreviewed.
- **Docs stack** ([#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) → [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483), open ~5.5 weeks): a 7-PR stacked effort with an explicit "do not merge" head; long-lived stacks risk conflicts with `main` and reviewer fatigue.

**Health verdict**: Pipeline-rich, release-poor on this snapshot. Contributor responsiveness to new bugs is a standout strength (same-day fix for #8930); merge throughput and the 10-month-old A2A auth bug are the two clearest risks to monitor in the next digest.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/linqinghao/agents-radar).*