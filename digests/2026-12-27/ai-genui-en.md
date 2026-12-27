# Generative UI Ecosystem Digest 2026-12-27

> Issues: 24 | PRs: 52 | Projects covered: 4 | Generated: 2026-12-27 04:53 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## Cross-Ecosystem Comparison

# Generative UI Ecosystem — Cross-Project Comparison Report
**Data window: 2026-12-26 → 2026-12-27 · Projects: a2ui, OpenUI, json-render, CopilotKit**

---

## 1. Ecosystem Overview

The generative UI landscape has entered a **production-hardening phase**: all four projects shipped zero releases in the window (likely holiday timing), yet every one maintained an active fix pipeline, signaling convergence on trust and reliability over new surface area. The dominant engineering theme is **eliminating silent failure** — a2ui, OpenUI, and CopilotKit all report bugs where systems fail quietly in ways that corrupt data, render blank UIs, or terminate agent runs. Architecturally, the space is splitting into **spec-first projects** (a2ui, json-render — portable UI specifications with conformance discipline) and **runtime-first projects** (CopilotKit, OpenUI — services and language runtimes wrapping the generation loop), while all four push toward native multi-platform reach. The universal bottleneck is **maintainer review/merge capacity, not contributor engagement**: every project holds ready-to-land work stalled in review, and json-render's single-contributor profile stands in sharp contrast to the healthy multi-contributor engines elsewhere.

---

## 2. Activity Comparison

| Project | Issues Touched (Closed) | PRs Touched (Merged/Closed) | Releases | Headline Signal |
|---|---|---|---|---|
| **a2ui** | 6 (0) | 15 (1) | None | Conformance-driven v1.0 hardening; 9 items pending triage |
| **OpenUI** | 14 (3) | 10 (0) | None | 8 of 11 open bugs already have same/next-day fix PRs |
| **json-render** | 0 (0) | 4 (0) | None | All 4 PRs from one contributor; zero merges ~7 weeks |
| **CopilotKit** | 4 (0) | 23 (2) | None | **Only project merging PRs today**; 6+ same-day community fixes |

**Key read:** No releases across the ecosystem, but merge queues are full everywhere — a release wave is highly probable in early January. Raw volume favors CopilotKit (23 PRs); issue throughput favors OpenUI (14 issues with 3 same-day triage closures); json-render's zero-issue surface reflects low external traffic, not stability.

---

## 3. Shared Feature Directions

| Direction | Projects | Specific Evidence |
|---|---|---|
| **Fail-loud semantics / silent-failure elimination** | a2ui, OpenUI, CopilotKit | a2ui #4528 ("raise on macro errors"), #5012 (batch emits errors from components it replaces), #5021 (misattributed errors steer models wrong); OpenUI #2105 (parse silently drops root), #2087 (aggregations return null), #2106 (validators pass `"12abc"`); CopilotKit #8921 (tool exceptions silently end runs, contradicting docs) |
| **Validation hardening at LLM boundaries** | OpenUI, a2ui, CopilotKit | OpenUI lang-core cluster (prose preambles, apostrophes, trailing junk breaking parse); a2ui v1.0 strictness (#4962 rejecting legacy bindings, #4963 rejecting malformed calls); CopilotKit Dec 26 validation wave (#8944–8946, fail-closed key validation in #8686) |
| **Richer component catalogs beyond basics** | a2ui, json-render, OpenUI | a2ui typed Charts catalog (#5010) + custom catalog support (#4046); json-render chat controls — Select/RadioSelect, task snapshots, feedback (#457) + 43-name Material 3 Expressive catalog (#482); OpenUI cookbook/channel expansion (#2000, #2091) |
| **Native multi-platform reach** | json-render, CopilotKit, a2ui, OpenUI | json-render Compose renderer + SwiftUI Liquid Glass (#481, #482, #480); CopilotKit Vue/Angular/React Native docs parity (#8486, #8543); a2ui five-core conformance (Python/TS/Dart/Swift/web_core); OpenUI WhatsApp channels (#2091) |
| **Stateful, MCP-integrated agent UX** | CopilotKit, OpenUI, json-render | CopilotKit MCP Apps moved into core unifying React/Vue/Angular (#8821); OpenUI supermemory stateful-assistant cookbook (#2000); json-render task snapshots/feedback in chat catalog (#457) |

---

## 4. Differentiation Analysis

| Dimension | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| **Core focus** | Agent-UI specification + multi-language SDK cores | Own DSL (OpenUI Lang) with parse→edit→serialize loop | Portable JSON spec → native UIs with JSONL patch streaming | In-app copilot runtime + framework SDKs + MCP hosting |
| **Target users** | Agent SDK builders, renderer implementers | Developers building LLM-generated, editable app UIs | Agent/chat product teams needing native mobile | App developers embedding copilots; self-hosters; enterprise |
| **Technical approach** | Strict v1.0 spec, conformance suite, fail-fast | Forgiving parsing + strict validation; round-trip integrity | Per-platform native catalogs (React/SwiftUI/Compose) | Managed runtime services: streaming, handshakes, locks, gateway |
| **Maturity stage** | Pre-1.0, spec-driven, deliberate breaking changes | Active patch-hardening of DSL runtime | Feature pipeline built, community unproven | v2.0 in production with regression tail |

**Notable convergence:** CopilotKit's docs PR #8354 (A2UI integration for Microsoft Agent Framework) shows the runtime-first and spec-first camps are beginning to interlock rather than compete — CopilotKit is positioning as a transport/host layer that can render multiple UI specs.

---

## 5. Community Momentum & Maturity

**Tier 1 — CopilotKit & OpenUI (strongest, complementary strengths).** CopilotKit is the only project shipping merges today (2) with 23 PRs touched and a demonstrated same-day issue→fix culture (#8930 reported Dec 24, fix PR Dec 25). OpenUI leads on issue pipeline quality: spec-cited, reproducible bug reports and **8/11 open bugs with fix PRs within ~24h**, including one PR with explicit AI-assistance disclosure — though 0 of 10 PRs merged.

**Tier 2 — a2ui (disciplined but concentrated).** Strong repro→fix workflow, but contributor jukebox authored/updated **~9 of 21 (~43%)** touched items — a real concentration risk. The most process-mature project (conformance suite, managed breaking changes), yet 9 items sit in `needs-triage` and two breaking-change PRs are 12–25 days unreviewed.

**Tier 3 — json-render (builder investment, no collaborative health).** Four substantial PRs (Android, iOS, chat catalog) but 100% from one contributor, ages 41–50 days, zero merges, zero issue traffic. Sustained single-author, zero-merge operation over ~7 weeks is the leading continuity risk in this cohort.

---

## 6. Trend Signals

1. **Error text is now API surface.** Because consumers are agents, vague or misattributed errors actively steer models wrong (a2ui #5021). Expect error-message design to become a first-class engineering discipline across the ecosystem.
2. **Resilience to real LLM output is table stakes.** OpenUI's dominant bug cluster (prose, apostrophes, junk passing validators) defines a new baseline: forgiving at ingest, strict at boundaries, round-trip safe. Projects that assume clean model output will leak silent corruption.
3. **Native mobile is the next battleground.** Compose renderers, Material 3 Expressive, iOS 26 Liquid Glass, and React Native parity work (json-render #480–482, CopilotKit #8543, a2ui Swift/Dart cores) show web-only generative UI is no longer sufficient.
4. **MCP is consolidating as the integration fabric.** CopilotKit moving MCP Apps into core (#8821) — plus A2UI appearing inside CopilotKit's own docs (#8354) — signals protocol-level convergence across formerly separate stacks.
5. **Stateful agent UX is rising.** Memory-integrated assistants (OpenUI #2000), task snapshots and feedback loops (json-render #457) mark the shift from one-shot UI generation toward persistent, conversational product surfaces.
6. **Production-ops concerns have arrived.** 112k failed handshakes/day against a gateway (CopilotKit #8686), thread-lock leaks, and Unicode stream-cut bugs confirm generative UI is being deployed at scale — and being judged by ops standards.

**Developer takeaways:** (a) Select by role — spec/SDK builders → a2ui; DSL-driven codegen with editing → OpenUI; native cross-platform chat UIs → json-render; full in-app copilot runtime → CopilotKit. (b) Check merge-queue latency and contributor concentration before adopting — both are better health predictors than star counts or PR volume. (c) When building in this space, design fail-loud: silent wrongness is the most-reported failure class across every active project.

---

## Per-Project Reports

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui Project Digest — 2026-12-27

**Repository:** [github.com/a2ui-project/a2ui](https://github.com/a2ui-project/a2ui) · **Data window:** last 24 hours (2026-12-26 → 2026-12-27)

---

## 1. Today's Overview

a2ui showed robust pre-release development momentum, with **6 issues and 15 PRs** touched in the last 24 hours, though **zero releases** were cut. Activity is heavily concentrated on **cross-implementation conformance** — aligning the Python, TypeScript, Dart, Swift, and web_core behaviors — plus **hardening the Python macro system** ahead of v1.0 maturity. Only **1 PR was closed** ([#4639](https://redirect.github.com/a2ui-project/a2ui/pull/4639)) and **no issues were closed**, indicating that triage and merge throughput — not contributor engagement — is the current bottleneck (a large share of items carry `needs-triage`). A notable positive signal: contributor **jukebox** filed 3 precise bug reports and opened 6 same-day fix PRs, reflecting a disciplined "repro → fix" workflow. Ecosystem health is improving, with new community renderer listings (PHP/Symfony, Glossa) and a proposed typed charts catalog expanding the project's reach beyond its core SDKs.

## 2. Releases

No new releases in the last 24 hours. No migration notes apply.

## 3. Project Progress

**Closed today (1):**
- **[#4639](https://redirect.github.com/a2ui-project/a2ui/pull/4639)** `fix(swiftui)`: Honor numeric child weights in `Row` — open since Dec 7, closed Dec 26. Aligns SwiftUI with web_core's CSS-flex behavior: allocates space after gaps, respects minimum widths, and handles grow-factor sums < 1.

**Active advancement (14 open PRs updated):**
- **SwiftUI weight work continues:** same author immediately opened [#5009](https://redirect.github.com/a2ui-project/a2ui/pull/5009) to extend weight-based allocation to `Column` — a clean follow-on to the closed fix.
- **Bug-fix wave by jukebox (5 PRs in one day):** [#5020](https://redirect.github.com/a2ui-project/a2ui/pull/5020) (Express error reporting), [#5019](https://redirect.github.com/a2ui-project/a2ui/pull/5019) (macro type safety), [#5017](https://redirect.github.com/a2ui-project/a2ui/pull/5017) (null vs. undefined action context), [#5016](https://redirect.github.com/a2ui-project/a2ui/pull/5016) (DateTimeInput malformed values), and draft [#5013](https://redirect.github.com/a2ui-project/a2ui/pull/5013) (atomic message batches).
- **v1.0 spec strictness:** [#4962](https://redirect.github.com/a2ui-project/a2ui/pull/4962) rejects legacy bare `path`/`call` bindings; [#4963](https://redirect.github.com/a2ui-project/a2ui/pull/4963) rejects surplus/repeated call arguments as Dart already does.
- **Macro system overhaul (both breaking-change):** [#4824](https://redirect.github.com/a2ui-project/a2ui/pull/4824) makes v1.0 `MacroExpander` stateless; [#4528](https://redirect.github.com/a2ui-project/a2ui/pull/4528) raises on macro errors and corrects v1.0 schemas.
- **New capability:** [#5010](https://redirect.github.com/a2ui-project/a2ui/pull/5010) adds an optional typed **Charts catalog** (`LineChart`, `PieChart` for v1.0 + v0.9).
- **Ecosystem docs:** [#5014](https://redirect.github.com/a2ui-project/a2ui/pull/5014) lists a PHP/Symfony Twig renderer; [#4978](https://redirect.github.com/a2ui-project/a2ui/pull/4978) lists Glossa, a UX linting layer.

## 4. Community Hot Topics

| Item | Activity | Signal |
|---|---|---|
| [#4046](https://redirect.github.com/a2ui-project/a2ui/issues/4046) — De-specialize `formatString` catalog scoping & v1.0 AST parsing | 3 comments, open since **Nov 7**, updated Dec 26 | The deepest design discussion in the window. Contributor engagement has already produced draft PR [#5011](https://redirect.github.com/a2ui-project/a2ui/pull/5011) implementing the "catalog-mark" option proposed in-thread. **Underlying need:** first-class custom catalog support so agent SDKs stop hardcoding basic-catalog functions — critical for anyone building vertical/domain catalogs. |
| [#4961](https://redirect.github.com/a2ui-project/a2ui/issues/4961) — v1.0 validation accepts v0.9 `{"path"}`/`{"call"}` bindings | 3 comments, created Dec 23 | **Underlying need:** trustworthy v0.9→v1.0 migration. Objects the spec defines as *literal data* are silently reinterpreted as bindings, a correctness hazard for producers and a validation gap for consumers. Fix in flight via [#4962](https://redirect.github.com/a2ui-project/a2ui/pull/4962). |
| [#4075](https://redirect.github.com/a2ui-project/a2ui/issues/4075) — Declarative `visible` property on `ComponentCommon` | 2 comments, 👍 1, open since **Nov 9** | **Underlying need:** agents currently cannot express conditional UI (role-based sections, progressive disclosure) declaratively, forcing workaround logic. A catalog-level gap, not an SDK gap. |
| [PR #5010](https://redirect.github.com/a2ui-project/a2ui/pull/5010) — Typed Charts catalog | New contributor (alfirus), opened Dec 26 | **Underlying need:** agents binding structured series/slice data directly instead of hand-authoring Vega-Lite for common chart types. |

## 5. Bugs & Stability

Ranked by severity (all reported/updated within the window; no crashes of core runtimes, but several silent-corruption and user-visible-error bugs):

1. **HIGH — [#5012](https://redirect.github.com/a2ui-project/a2ui/issues/5012)** `[web_core]`: A batch that redraws a surface emits `EXPRESSION_ERROR` from the very components it replaces, because subscribers react *between* messages of one batch. Directly visible to end users as error spew. ⚠️ Draft fix [#5013](https://redirect.github.com/a2ui-project/a2ui/pull/5013) exists but changes a contract the conformance suite pins for every core — needs a maintainer decision, not just a code review.
2. **HIGH — [#4961](https://redirect.github.com/a2ui-project/a2ui/issues/4961)**: v1.0 validators accept legacy v0.9 `{"path"}`/`{"call"}` objects that the spec defines as literals — silent semantic reinterpretation. Fix PR [#4962](https://redirect.github.com/a2ui-project/a2ui/pull/4962) open (Python validator + web_core types; catalog-loaded JSON deferred).
3. **MEDIUM — [#5018](https://redirect.github.com/a2ui-project/a2ui/issues/5018)**: Python `MacroExpander` lets a raw string/number/boolean through a `DataBinding`-typed macro parameter into the macro body (dicts are rejected; scalars are not), producing unrelated downstream failures. ✅ Fix [#5019](https://redirect.github.com/a2ui-project/a2ui/pull/5019) opened **same day**.
4. **MEDIUM — [#5021](https://redirect.github.com/a2ui-project/a2ui/issues/5021)**: Express compilers report an unknown *component* named in a value as an unknown *function* and list no valid names — misdirects both models and developers. ✅ Fix [#5020](https://redirect.github.com/a2ui-project/a2ui/pull/5020) opened same day, aligning Python/TS with Dart.
5. **MEDIUM (bugs surfaced via fix PRs, no standalone issue):** silently dropped call arguments in Express ([#4963](https://redirect.github.com/a2ui-project/a2ui/pull/4963)); malformed data-model values when clearing DateTimeInput date/time ([#5016](https://redirect.github.com/a2ui-project/a2ui/pull/5016)); action-context keys serialized as `undefined` vs. `null` across cores ([#5017](https://redirect.github.com/a2ui-project/a2ui/pull/5017)); SwiftUI `Column` ignoring child weights ([#5009](https://redirect.github.com/a2ui-project/a2ui/pull/5009)).

**Stability read:** no regressions from a recent release (none shipped), and the repro→PR turnaround is excellent — but four of five top bugs cluster around *silent divergence between language cores*, which is exactly what the conformance suite exists to prevent.

## 6. Feature Requests & Roadmap Signals

- **[#4046](https://redirect.github.com/a2ui-project/a2ui/issues/4046) (P2, core sdk)** — De-specialize `formatString` and custom catalog function parsing. Active design thread + draft implementation ([#5011](https://redirect.github.com/a2ui-project/a2ui/pull/5011)). **Prediction: strong candidate for the next v1.0 iteration** once the catalog-mark vs. SDK-naming approach is settled.
- **[#4075](https://redirect.github.com/a2ui-project/a2ui/issues/4075) (P2)** — Declarative `visible` on `ComponentCommon`. Community-endorsed (👍 1), touches the basic catalog schema. **Prediction: plausible for the next catalog revision**; low implementation risk, high agent-authoring value.
- **[PR #5010](https://redirect.github.com/a2ui-project/a2ui/pull/5010)** — Optional Charts catalog, non-breaking (basic catalog untouched), ships both v1.0 and v0.9 forms. **Prediction: likely merges early** as it's additive and review-ready.
- **Breaking-change cluster:** [#4824](https://redirect.github.com/a2ui-project/a2ui/pull/4824) (stateless `MacroExpander`) and [#4528](https://redirect.github.com/a2ui-project/a2ui/pull/4528) (fail-loud macros + schema corrections, referencing #2748). **Prediction: these two define the next minor/RC** — expect migration notes (removal of per-surface state, `_stamp_lowered_primitives`, and silent macro-error swallowing) to accompany them.
- **Conformance tightening set** (#4962, #4963, #5020): strict v1.0 rejection of legacy bindings and malformed calls — likely bundled into the same release train.

## 7. User Feedback Summary

**Recurring pain points (from issue/PR narratives):**
- **Cross-core inconsistency is the #1 frustration.** Dart is repeatedly cited as the reference behavior ("as Dart does") that Python/TS/web_core/SwiftUI lag behind on — errors ([#5021](https://redirect.github.com/a2ui-project/a2ui/issues/5021)), argument validation ([#4963](https://redirect.github.com/a2ui-project/a2ui/pull/4963)), context serialization ([#5017](https://redirect.github.com/a2ui-project/a2ui/pull/5017)), layout weights ([#5009](https://redirect.github.com/a2ui-project/a2ui/pull/5009)).
- **Silent failures over loud ones.** Dropped call arguments, scalars leaking into `DataBinding` parameters, malformed DateTimeInput values, and macros that "by default" hide failure from the model/client — users clearly want fail-fast semantics (note #4528's very title: *raise on macro errors*).
- **Error-message quality matters for agentic use.** Vague/misattributed errors ("unknown function" for an unknown component, no valid-name list) actively steer the *model* wrong — a2ui's consumers are agents, so error text is API surface.
- **Use cases observed:** agent-generated conditional UI and role-based sections (#4075), chart-heavy data apps (#5010), PHP/Symfony Twig server rendering ([#5014](https://redirect.github.com/a2ui-project/a2ui/pull/5014)), UX-rule linting over official catalogs ([#4978](https://redirect.github.com/a2ui-project/a2ui/pull/4978)).

**Sentiment:** Constructive and high-effort — contributors file minimal repros with exact expected/actual behavior and frequently attach same-day fixes. Dissatisfaction targets *process* (triage latency, long-pending breaking-change reviews), not the project's direction. Ecosystem parties (PHP, lint-tool authors) are voluntarily contributing docs PRs — a healthy adoption signal.

## 8. Backlog Watch

Items needing maintainer attention, by staleness:

- **[#4046](https://redirect.github.com/a2ui-project/a2ui/issues/4046)** — open **~50 days** (since Nov 7), P2, still `needs-triage` despite an active design discussion and a draft PR ([#5011](https://redirect.github.com/a2ui-project/a2ui/pull/5011)) awaiting a go/no-go against the alternative `fix/agent-format-string-texts` branch. Needs a maintainer design decision.
- **[#4075](https://redirect.github.com/a2ui-project/a2ui/issues/4075)** — open **~48 days** (since Nov 9), P2, community-endorsed, untriaged. Cheap to schedule, high authoring value.
- **[PR #4528](https://redirect.github.com/a2ui-project/a2ui/pull/4528)** — breaking-change macro PR open **~25 days** (since Dec 2); corrects v1.0 schemas tied to #2748. Long-lived breaking changes accrue merge-conflict and migration-drift risk.
- **[PR #4824](https://redirect.github.com/a2ui-project/a2ui/pull/4824)** — companion breaking-change PR (stateless `MacroExpander`) open **~12 days**; should be reviewed *together* with #4528.
- **Triage queue backlog:** 9 items touched today carry `needs-triage` (#5021, #5018, #5012, #5014, #4978, #5010, #5009, #4963, #4962). Most have ready fixes — triage is the cheapest throughput lever available.

**Health flags:** contributor concentration risk is real — jukebox authored or updated **~9 of 21** touched items; maintainer review capacity is the single point of failure. Overall assessment: **active and healthy**, with execution velocity limited by review/triage rather than community interest.

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI Project Digest — 2026-12-27

**Repository:** [thesysdev/openui](https://github.com/thesysdev/openui)

---

## 1. Today's Overview

OpenUI saw a high-activity day with 14 issues touched (11 open/active, 3 closed) and 10 PRs updated, but **zero PRs merged and no releases** — the review/merge pipeline is the current bottleneck. The most striking pattern is the exceptional issue→fix turnaround: of the 11 open bugs, 8 already have same-day or next-day fix PRs from external contributors, suggesting a well-mobilized contributor community (possibly program/bounty-driven). Activity clusters into four themes: **lang-core parser/serializer robustness against real LLM output** (the dominant cluster, 6+ items), **accessibility fixes**, **chart data edge cases**, and **cookbook/ecosystem expansion**. Maintainer triage was responsive — two invalid/spam issues (#2094, #2088) were closed the same day they were filed. Overall project health is good on community engagement, but a growing queue of high-quality, ready-to-merge fixes awaits maintainer review.

---

## 2. Releases

No new releases in the last 24 hours. No version changes to report; migration notes not applicable.

---

## 3. Project Progress

**Merged/closed PRs today: 0.** All 10 active PRs are open and awaiting review:

| PR | Area | Status |
|---|---|---|
| [#2102](https://redirect.github.com/thesysdev/openui/pull/2102) | lang-core: quote member fields in `jsonToOpenUI` | Open, closes #2101/#2100 |
| [#2099](https://redirect.github.com/thesysdev/openui/pull/2099) | lang-core: keep fenced program in `mergeStatements` | Open, addresses #2098 |
| [#2096](https://redirect.github.com/thesysdev/openui/pull/2096) | lang-core: nested `@Each` variable shadowing | Open, addresses #2095 |
| [#2107](https://redirect.github.com/thesysdev/openui/pull/2107) | lang-core: document `@Filter` numeric comparison | Open, closes #2104 |
| [#2092](https://redirect.github.com/thesysdev/openui/pull/2092) | react-ui: ignore non-finite values in `computeYDomain` | Open, addresses #2085 |
| [#2093](https://redirect.github.com/thesysdev/openui/pull/2093) | react-ui/react-components: carousel `aria-label` defaults | Open, closes #2090 |
| [#2097](https://redirect.github.com/thesysdev/openui/pull/2097) | react-ui: remove nested labels (CheckBox/Radio) | Open, addresses #2089 |
| [#2087](https://redirect.github.com/thesysdev/openui/pull/2087) | intelligent-ui: large min/max aggregations (V8 spread limit) | Open, closes #2086 |
| [#2103](https://redirect.github.com/thesysdev/openui/pull/2103) | **feat(cli): create projects without GitHub/git**; sign-in & Ctrl+C fixes | Open |
| [#1973](https://redirect.github.com/thesysdev/openui/pull/1973) | datepicker: accessible button trigger | Open since 12-15 (see Backlog) |

**Issue triage:** #2100 closed (duplicate consolidation of #2101); #2094 and #2088 closed as `invalid` (empty/spam reports) — same-day triage kept the tracker clean.

---

## 4. Community Hot Topics

- **[#2085 — computeYDomain leaks Infinity into y-axis domain](https://redirect.github.com/thesysdev/openui/issues/2085)** (2 comments, Hanshuk). Highest-engagement bug. Underlying need: charts must gracefully handle dirty/non-finite data produced by LLM-generated or computed values. Fix already staged in [#2092](https://redirect.github.com/thesysdev/openui/pull/2092).
- **[#2000 — Booking assistant cookbook with supermemory](https://redirect.github.com/thesysdev/openui/issues/2000)** (2 comments, heymuskann / supermemory.ai). A vendor partnership pitch: thread memory so returning guests aren't treated as strangers. Signals strong ecosystem demand for **stateful, persistent assistant UX** — a roadmap theme beyond one-shot UI generation.
- **[#2106 — lang-core numeric validators accept trailing junk](https://redirect.github.com/thesysdev/openui/issues/2106)** (1 comment, xyvara; the only item updated today, 12-27). `parseFloat` prefix-matching lets `"12abc"`, `"Infinity"`, `"0x10"` pass validation. Underlying need: strict input validation for agent-defined schemas. **No fix PR yet.**
- **The lang-core bug cluster** (saromanov, xyvara, jaibhasin) is notable for spec-referenced, reproducible reports citing `spec/language.md` §1.5 and §3.5. The common thread: **the language runtime must be forgiving of real-world LLM output** (prose preambles, apostrophes) while remaining round-trip-safe (parse → serialize → parse).

---

## 5. Bugs & Stability

Ranked by severity (fix PR status noted):

| Sev. | Issue | Impact | Fix PR |
|---|---|---|---|
| 🔴 High | [#2105](https://redirect.github.com/thesysdev/openui/issues/2105) — apostrophe in unfenced prose makes `parse()` drop the root | Typical LLM replies ("Here's the code:") render a **blank UI**; silent failure, no errors reported | ⚠️ None dedicated — [#2099](https://redirect.github.com/thesysdev/openui/pull/2099) fixes only the `mergeStatements` variant |
| 🔴 High | [#2098](https://redirect.github.com/thesysdev/openui/issues/2098) — `mergeStatements` loses existing program | **UI disappears on first edit** — severe regression in the editing loop | ✅ [#2099](https://redirect.github.com/thesysdev/openui/pull/2099) |
| 🔴 High | [#2101](https://redirect.github.com/thesysdev/openui/issues/2101) / #2100 (closed) — `jsonToOpenUI` unquoted member fields | Round-trip corruption: `$user."first-name"` becomes subtraction; silent semantic change | ✅ [#2102](https://redirect.github.com/thesysdev/openui/pull/2102) |
| 🟠 Med-High | [#2095](https://redirect.github.com/thesysdev/openui/issues/2095) — nested `@Each` same varName gives inner loop outer values | Silent wrong output; explicit spec violation (§3.5) | ✅ [#2096](https://redirect.github.com/thesysdev/openui/pull/2096) |
| 🟠 Medium | [#2106](https://redirect.github.com/thesysdev/openui/issues/2106) — numeric/min/max validators accept `"12abc"`, `"Infinity"`, `"0x10"` | Validation guarantees broken for agent schemas | ❌ None yet |
| 🟠 Medium | [#2085](https://redirect.github.com/thesysdev/openui/issues/2085) — `Infinity` leaks into chart y-domain | Distorted axes from a single bad data point | ✅ [#2092](https://redirect.github.com/thesysdev/openui/pull/2092) |
| 🟠 Medium | [#2087](https://redirect.github.com/thesysdev/openui/pull/2087) → closes #2086 — `@Histogram`/`@GroupBy` return `null` for large inputs | V8 argument limit in `Math.min(...values)` silently nulls aggregations | ✅ [#2087](https://redirect.github.com/thesysdev/openui/pull/2087) |
| 🟡 Low | [#2090](https://redirect.github.com/thesysdev/openui/issues/2090) — carousel buttons unnamed for screen readers | A11y (WCAG) gap | ✅ [#2093](https://redirect.github.com/thesysdev/openui/pull/2093) |
| 🟡 Low | [#2089](https://redirect.github.com/thesysdev/openui/issues/2089) — nested `<label>` in CheckBoxItem/RadioItem | Invalid HTML in both UI packages | ✅ [#2097](https://redirect.github.com/thesysdev/openui/pull/2097) |
| 🟡 Low | [#2104](https://redirect.github.com/thesysdev/openui/issues/2104) — `@Filter` numeric comparison undocumented | ISO dates coerce to 0; `>=` silently keeps all rows | ✅ [#2107](https://redirect.github.com/thesysdev/openui/pull/2107) |

**Stability verdict:** no crashes in the core runtime reported, but the lang-core cluster represents **silent data-loss/corruption class bugs** in the LLM→UI pipeline — the highest priority for the next patch release once reviewed.

---

## 6. Feature Requests & Roadmap Signals

- **Memory-integrated assistants** — [#2000](https://redirect.github.com/thesysdev/openui/issues/2000): a complete supermemory cookbook contribution, ready for integration. *Prediction: high likelihood of landing in the next docs/cookbooks release; signals "agent memory" as a first-class theme.*
- **Multi-channel expansion** — [#2091](https://redirect.github.com/thesysdev/openui/issues/2091): French WhatsApp commerce cookbook via `@openuidev/channels`, noting all three current cookbooks are English Next.js web apps. *Signals the roadmap is moving beyond web-only OpenUI Lang rendering; strong candidate for a "channels" milestone.*
- **Frictionless onboarding** — PR [#2103](https://redirect.github.com/thesysdev/openui/pull/2103): `openui create` works without GitHub/git, plus sign-in fixes. *Likely in the next CLI release; removes the hardest first-run dependency.*

**Next-version prediction:** given 8 ready fix PRs, the next release most plausibly bundles a **lang-core robustness patch** (#2102, #2099, #2096, #2107), **chart edge-case fixes** (#2092, #2087), **accessibility defaults** (#2093, #2097), and **CLI onboarding improvements** (#2103) — all low-risk, high-value fixes already written and tested.

---

## 7. User Feedback Summary

**Pain points:**
1. **LLM-output fragility is the #1 complaint.** Multiple independent reporters hit the same failure class: models emit prose before code ("Here's the UI:"), and apostrophes silently break parsing or wipe the program on edit. Users expect the runtime to be resilient to realistic model behavior, not just clean fenced output.
2. **Silent failure modes erode trust** — parse returns `root: null` with no errors, aggregations return `null`, validators pass junk. Users want loud errors, not quiet wrongness.
3. **Round-trip integrity matters for real editing workflows** — the "UI disappears on first edit" bug (#2098) hits users at the most critical moment of the product loop.
4. **Accessibility expectations are rising** — screen-reader users and a11y-conscious contributors flag unnamed buttons and invalid HTML nesting; the project's own examples propagate the gaps.
5. **Onboarding friction** — CLI hard-depends on GitHub connectivity; users on restricted networks stall at `create`.

**Positive signals:** contributors are unusually high-quality (spec citations, regression tests; PR [#2097](https://redirect.github.com/thesysdev/openui/pull/2097) even includes an explicit AI-assistance disclosure noting Claude Code wrote the code with human-owned tooling). Triage is fast, and ecosystem partners (supermemory) are proactively proposing integrations. Dissatisfaction centers not on features but on **review/merge latency**.

---

## 8. Backlog Watch

Items needing maintainer attention, by staleness:

1. **[PR #1973 — datepicker accessible trigger](https://redirect.github.com/thesysdev/openui/pull/1973)** — open **12 days** (created 12-15), the oldest active PR; keyboard/screen-reader unblocking fix. Needs review or a status update.
2. **[Issue #2000 — supermemory cookbook](https://redirect.github.com/thesysdev/openui/issues/2000)** — open **11 days**; an external partner contribution with promised deliverables already posted. Needs a maintainer accept/reject decision; leaving a partner waiting risks losing the integration.
3. **[Issue #2106 — numeric validator strictness](https://redirect.github.com/thesysdev/openui/issues/2106)** — no fix PR exists; the only lang-core bug from the current cluster without a candidate patch.
4. **[Issue #2105 — parse() drops root on apostrophe prose](https://redirect.github.com/thesysdev/openui/issues/2105)** — only partially mitigated by PR #2099 (which fixes `mergeStatements`, not `parse()` itself). A dedicated parse-level fix is still needed.
5. **[Issue #2091 — WhatsApp commerce cookbook proposal](https://redirect.github.com/thesysdev/openui/issues/2091)** — 0 comments, no maintainer response; a concrete roadmap-worthy proposal at risk of contributor attrition.
6. **Merge queue overall** — 10 open PRs, 0 merged in 24h, including 7 small, well-scoped fixes with linked issues. Maintainer review capacity is the single biggest risk to converting strong community momentum into shipped releases.

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render Project Digest — 2026-12-27
**Repo:** [vercel-labs/json-render](https://github.com/vercel-labs/json-render)

---

## 1. Today's Overview
The project shows a "quiet but active" profile: **0 issue activity, 0 releases, and 0 merged PRs** in the last 24 hours, while all **4 open PRs were updated (2026-12-26)**. Notably, every active PR comes from a single contributor (`maxffarrell`), meaning development momentum is concentrated in one person while maintainer review/merge throughput is currently zero. The PR set reveals a clear strategic direction: **multi-platform generative UI** — a native Android (Jetpack Compose) renderer, a Material 3 Expressive catalog, a Liquid Glass appearance for SwiftUI, and a richer portable chat component catalog. Project health is moderate: strong feature pipeline, but no release cadence and a single-contributor risk that requires maintainer attention to convert into shipped versions.

*(Releases section omitted — no new releases in the reporting window.)*

## 2. Project Progress
No PRs were merged or closed today (0 of 4). All movement was on open feature PRs, all refreshed within the last day:

- **[PR #457](https://redirect.github.com/vercel-labs/json-render/pull/457)** — `feat(chat)`: extends the shared chat catalog and `toCard`/`streamCard` APIs with portable Chat SDK controls (`Select`, `RadioSelect`, `Link`), grouped layouts (`Columns`, `Carousel`), task snapshots, and response feedback. Addresses a functional gap where chat cards cannot express choices or task state.
- **[PR #481](https://redirect.github.com/vercel-labs/json-render/pull/481)** — Native Kotlin/Jetpack Compose renderer: Foundation catalog with 26 registered names (layouts, content, charts, inputs, controls), support for complete specs **and JSONL patch streams**, plus custom catalog registration.
- **[PR #482](https://redirect.github.com/vercel-labs/json-render/pull/482)** — Material 3 Expressive catalog for the Compose renderer: 43 component names using native AndroidX Expressive components (shape-changing elements, cards, lists, charts, form controls, navigation, dialogs, progress).
- **[PR #480](https://redirect.github.com/vercel-labs/json-render/pull/480)** — Liquid Glass appearance for the SwiftUI native catalog via `.jsonRenderCatalogAppearance(.liquidGlass)`, targeting iOS 26 / macOS 26+ with native switches, segmented pickers, sliders, menus, and sheets.

**Net assessment:** feature development advanced on paper, but nothing landed — the pipeline is stalled at the review stage.

## 3. Community Hot Topics
- **Zero issues** were opened or updated in the last 24h; the PR queue is the entire activity surface.
- The most substantive items by scope are **[PR #457](https://redirect.github.com/vercel-labs/json-render/pull/457)** (broadest surface: chat UX vocabulary + streaming APIs) and **[PR #481](https://redirect.github.com/vercel-labs/json-render/pull/481)** (foundation for the entire Android effort).
- Engagement metrics are effectively empty: 👍 counts are 0 on all PRs and comment counts are unrecorded (`undefined`), so community-demand signals cannot be read from reactions. The underlying need must be inferred from PR content itself: **AI agent/chat frontends need a richer, portable component vocabulary and native mobile rendering** — i.e., json-render is positioning as the cross-platform generative-UI layer for agent products.

## 4. Bugs & Stability
- **No bugs, crashes, or regressions were reported today** (0 issues opened or updated).
- No bug-fix PRs are in flight; all 4 open PRs are features.
- Caveat: with near-zero external traffic, absence of reports ≠ stability. The Compose runtime's JSONL patch-stream handling ([PR #481](https://redirect.github.com/vercel-labs/json-render/pull/481)) is new-surface risk that will only be validated after merge and real-world use — it should carry explicit test coverage before release.

## 5. Feature Requests & Roadmap Signals
No explicit user feature requests (issue flow = 0), but the PR contents are strong roadmap signals:

1. **Chat/agent UX expansion** ([PR #457](https://redirect.github.com/vercel-labs/json-render/pull/457)) — selectable inputs, task snapshots, and response feedback align the catalog with conversational agent needs (forms-in-chat, progress reporting, feedback loops). **Prediction:** highest priority for the next minor release once spec review completes; it's the oldest PR and likely the spec-level gate for other work.
2. **Android first-class support** ([PR #481](https://redirect.github.com/vercel-labs/json-render/pull/481) + [PR #482](https://redirect.github.com/vercel-labs/json-render/pull/482)) — a renderer + catalog pairing strongly suggests a near-term "Compose renderer with Material 3 Expressive" release.
3. **Apple platform polish** ([PR #480](https://redirect.github.com/vercel-labs/json-render/pull/480)) — Liquid Glass ties the SwiftUI catalog to the OS 26 design language; likely ships after Android lands.

**Next-release forecast:** Compose renderer (Foundation catalog) is the most probable headline item, with the chat catalog extension close behind.

## 6. User Feedback Summary
- No direct user feedback is available today (no issues, no recorded comments/reactions), so satisfaction cannot be quantified.
- Inferred use case from PR authorship: teams building **AI agent/chat frontends that render structured JSON specs into native UIs across React, iOS (SwiftUI), and Android (Compose)**, with streaming patch updates rather than full re-renders.
- The clearest implied pain point is documented in [PR #457](https://redirect.github.com/vercel-labs/json-render/pull/457): the current chat catalog is **too limited for real agent UIs** — it cannot express selects/radio groups, grouped layouts, task progress, or user feedback. This is a builder-identified gap, not a bug report.
- Overall sentiment: strong builder investment (4 substantial PRs in ~6 weeks) but no visible community review participation — enthusiasm is present; collaborative health is not yet demonstrated.

## 7. Backlog Watch
All four open PRs are aging and need maintainer review — this is the project's most pressing health issue:

| PR | Age (as of 2026-12-27) | Status | Note |
|---|---|---|---|
| [#457](https://redirect.github.com/vercel-labs/json-render/pull/457) | **~50 days** (oldest) | OPEN, updated 12-26 | Broadest scope; likely spec-level blocker for chat UX work |
| [#481](https://redirect.github.com/vercel-labs/json-render/pull/481) | ~41 days | OPEN, updated 12-26 | Android foundation; conceptually gates #482 |
| [#482](https://redirect.github.com/vercel-labs/json-render/pull/482) | ~41 days | OPEN, updated 12-26 | Depends on #481's renderer |
| [#480](https://redirect.github.com/vercel-labs/json-render/pull/480) | ~41 days | OPEN, updated 12-26 | Independent SwiftUI appearance work |

**Recommended maintainer actions:**
1. Review and merge **#481 → #482** in dependency order to unlock the Android release path.
2. Provide a substantive review on **#457** — at 50 days with no visible feedback, the project risks losing its most active contributor.
3. Verify **#480** against current iOS 26/macOS 26 SDKs and set a review turnaround expectation, given 100% of active development currently rests on one contributor.

**Health flag:** sustained single-author, zero-merge operation over ~7 weeks is the single biggest risk to project continuity.

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit Project Digest — 2026-12-27

## 1. Today's Overview

CopilotKit shows **high and healthy activity** in the last 24 hours: 4 issues active (all open, none closed), 23 PRs touched (21 open, 2 closed/merged), and no new releases. The day was defined by two parallel workstreams: a **runtime reliability hardening sweep** (stream termination, thread locks, handshake retries, input validation) and a **large multi-framework documentation overhaul** driven by a 7-PR stacked series. Notably, a burst of 6+ fix PRs landed on Dec 26 from community contributors (#8931, #8942–#8946), indicating strong external engagement and responsive triage — the Slack emoji bug reported Dec 24 already has a fix PR. The main health concern is a tail of unresolved 2.0.0-era regressions and one long-stalled feature request.

## 2. Releases

No new releases in the last 24 hours. With 21 open PRs pending (including a breaking refactor, [#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821)), a release is likely being staged.

## 3. Project Progress

**Closed/merged today (2):**
- [#8935](https://redirect.github.com/CopilotKit/CopilotKit/pull/8935) — fix(runtime): bounds the work of schema-validating client tool arguments (previously rebuilt a full validator per tool per run) — a meaningful performance fix.
- [#8827](https://redirect.github.com/CopilotKit/CopilotKit/pull/8827) — fix(examples): AgentCore runtime Lambda moved to Node 24, with conditional CDK bundling.

**Advanced (open, updated today):**
- [#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821) — refactor(core)!: MCP Apps host moved into core, unifying React/Vue/Angular via `@modelcontextprotocol/ext-apps` — the most architecturally significant open change.
- [#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686) — runtime fails safe on malformed Intelligence keys and stops retrying refused handshakes.
- [#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811) — pins `@ag-ui/langgraph` 0.0.49 to fix `RUN_FINISHED` firing before final state on closed streams.
- Dec 26 fix wave: [#8931](https://redirect.github.com/CopilotKit/CopilotKit/pull/8931), [#8942](https://redirect.github.com/CopilotKit/CopilotKit/pull/8942), [#8943](https://redirect.github.com/CopilotKit/CopilotKit/pull/8943), [#8944](https://redirect.github.com/CopilotKit/CopilotKit/pull/8944), [#8945](https://redirect.github.com/CopilotKit/CopilotKit/pull/8945), [#8946](https://redirect.github.com/CopilotKit/CopilotKit/pull/8946).
- Docs stack advancing: [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) (per-framework quickstarts), [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) (search ranking), [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456), [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309), [#8382](https://redirect.github.com/CopilotKit/CopilotKit/pull/8382), [#8543](https://redirect.github.com/CopilotKit/CopilotKit/pull/8543), [#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354).

## 4. Community Hot Topics

- [#7660 — inspectorDefaultAnchor for the Inspector launcher](https://redirect.github.com/CopilotKit/CopilotKit/issues/7660) (5 comments, open since Oct 5): the most-discussed thread. Users need the Inspector launcher to not overlap their app's top navigation. Signals demand for **layout/UX configurability** of dev tooling, not just the chat surface.
- [#8930 — Slack replies fail/lose text on emoji boundary cuts](https://redirect.github.com/CopilotKit/CopilotKit/issues/8930) (3 comments): filed Dec 24, fix PR [#8931](https://redirect.github.com/CopilotKit/CopilotKit/pull/8931) opened Dec 25 — **exemplary issue-to-fix turnaround**. Underlying need: robust Unicode handling in the channels/streaming packages.
- [#8921 — frontend tool exceptions end the run silently](https://redirect.github.com/CopilotKit/CopilotKit/issues/8921) (2 comments): docs promise the run continues after a tool error; runtime does not. Reflects a need for **consistent, documented error contracts**.
- [#8686 (PR) — 112k failed handshakes/day for two months](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686): a self-hosted runtime with a placeholder-format key hammered the managed gateway with 403s. This is the most operationally striking item — it exposes missing **fail-closed key validation** and retry backoff for self-hosters.

## 5. Bugs & Stability

| Severity | Issue | Status |
|---|---|---|
| **High** | [#8735](https://redirect.github.com/CopilotKit/CopilotKit/issues/8735) — `render_ui` generative UI (sales dashboard, flight cards) fails to render in cloudflare-agents starter smoke on 2.0.0; CI is red | No fix PR yet |
| **High** | [#8921](https://redirect.github.com/CopilotKit/CopilotKit/issues/8921) — frontend tool throw silently ends run with no reply, contradicting docs (silent-failure class) | No fix PR yet |
| **High (ops)** | Handshake retry storm against Intelligence gateway on malformed keys ([PR #8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686)) | Fix PR open |
| **Medium** | [#8930](https://redirect.github.com/CopilotKit/CopilotKit/issues/8930) — Slack message loss on surrogate-pair chunk cuts | Fix PR [#8931](https://redirect.github.com/CopilotKit/CopilotKit/pull/8931) open |
| **Medium** | [#8942 (PR)](https://redirect.github.com/CopilotKit/CopilotKit/pull/8942) — runtime-go hangs at `[DONE]`, leaking thread locks | Fix PR open |
| **Medium** | [#8775 (PR)](https://redirect.github.com/CopilotKit/CopilotKit/pull/8775) — `lockHeartbeatIntervalSeconds` ≤ 0/NaN causes busy-loop lock renewal (fixes [#7618](https://redirect.github.com/CopilotKit/CopilotKit/issues/7618)) | Fix PR open |
| **Medium** | [#8811 (PR)](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811) — LangGraph `RUN_FINISHED` before final state | Fix via dep bump, open |
| **Low** | [#8945](https://redirect.github.com/CopilotKit/CopilotKit/pull/8945) NaN `limit` → null upstream; [#8946](https://redirect.github.com/CopilotKit/CopilotKit/pull/8946) raw RangeError on bad `decimals`; [#8944](https://redirect.github.com/CopilotKit/CopilotKit/pull/8944) `*/*` ignored in accept lists; [#8943](https://redirect.github.com/CopilotKit/CopilotKit/pull/8943) 767/768px breakpoint drift | All have open fix PRs |

**Assessment:** Most reported bugs already have fix PRs — good. The two unowned high-severity items (#8735, #8921) warrant prioritization.

## 6. Feature Requests & Roadmap Signals

- **[#7660 — configurable Inspector anchor](https://redirect.github.com/CopilotKit/CopilotKit/issues/7660):** small surface, clear demand; a strong candidate for the next minor release.
- **MCP Apps in core ([#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821)):** consolidating MCP Apps hosting across React/Vue/Angular signals MCP integration is becoming a first-class, GA-track capability — likely a headline item of the next release.
- **Framework expansion:** the docs stack ([#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) per-framework quickstarts, [#8543](https://redirect.github.com/CopilotKit/CopilotKit/pull/8543) React Native + Mastra, [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) Vue sub-agents, [#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354) A2UI for Microsoft Agent Framework) points to an imminent docs restructure release and a roadmap centered on **Vue/Angular/React Native parity and multi-agent delegation**.

## 7. User Feedback Summary

- **Self-hosters** are hitting opaque failure modes: placeholder-format keys trigger endless gateway retries with no local fallback ([#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686)). Request: validate keys early, fail safe locally.
- **Channels/Slack builders** need bulletproof long-message streaming ([#8930](https://redirect.github.com/CopilotKit/CopilotKit/issues/8930)) — emoji/Unicode edge cases break production replies.
- **Frontend developers** expect the documented error-recovery behavior ([#8921](https://redirect.github.com/CopilotKit/CopilotKit/issues/8921)); silent run termination erodes trust in agentic flows.
- **Multi-framework users** report onboarding friction: missing Python deps (`azure-identity`, [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)), stale Vue snippets ([#8382](https://redirect.github.com/CopilotKit/CopilotKit/pull/8382)), poor docs search ([#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)).
- **Sentiment:** constructive and highly participatory — multiple contributors (akachi11 ×3, jimmyallinai, sameerkali, po-et, Pratyaksha37) filed focused fixes the same day they were identified.

## 8. Backlog Watch

- **[#7660](https://redirect.github.com/CopilotKit/CopilotKit/issues/7660)** — ~83 days open, 5 comments, no maintainer decision. Needs a roadmap accept/reject call.
- **[#8735](https://redirect.github.com/CopilotKit/CopilotKit/issues/8735)** — 18 days, red smoke test on the 2.0.0 line; a persistent CI signal with no fix PR.
- **[#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686)** — 20 days open despite fixing a 112k-request/day operational incident; deserves expedited review.
- **Docs stack ([#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) → [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432), 7 stacked PRs open since Nov 17–19)** — ~40 days without merge; growing rebase/conflict risk. Needs a review-and-land cadence.
- **[#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821)** — breaking core refactor open 12 days; the longer it sits, the more drift against parallel fixes.
- **[#8775](https://redirect.github.com/CopilotKit/CopilotKit/pull/8775)** — second attempt at [#7618](https://redirect.github.com/CopilotKit/CopilotKit/issues/7618) (prior PR #7619 closed); don't lose this contributor's momentum.

**Bottom line:** Strong velocity, excellent community responsiveness on fixes, and a clear MCP/multi-framework direction — but the 2.0.0 regression tail (#8735, #8921) and the aging docs stack are the items most in need of maintainer attention before the next release.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/linqinghao/agents-radar).*