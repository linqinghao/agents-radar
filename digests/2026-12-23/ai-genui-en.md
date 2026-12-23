# Generative UI Ecosystem Digest 2026-12-23

> Issues: 29 | PRs: 111 | Projects covered: 4 | Generated: 2026-12-23 05:18 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## Cross-Ecosystem Comparison

# Generative UI Ecosystem Cross-Project Report — 2026-12-23

*Sources: daily community digests for a2ui, OpenUI (thesysdev), json-render (vercel-labs), CopilotKit*

---

## 1. Ecosystem Overview

The generative UI space is showing distinct stratification into four layers: **specification/protocol** (a2ui), **rendering-engine research** (json-render), **application frameworks** (CopilotKit), and **productized component suites** (OpenUI) — and notably, these layers are already interconnecting (CopilotKit users are explicitly requesting A2UI surface rendering). All four projects are converging on streaming-first correctness, MCP/agent-protocol integration, and cross-framework SDK parity, while Zod 4 migration friction is an ecosystem-wide dependency risk appearing in two of the four projects today. Velocity is high across the board (63–0 items touched per project), but maturity varies widely: from CopilotKit's 1.9x enterprise-hardened runtime to json-render's pre-stable, single-contributor performance overhaul.

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Merged/Closed | Releases Today | Cadence Signal |
|---|---|---|---|---|---|
| **a2ui** | 22 updated, 6 resolved | 41 updated, 13 merged | 19 items | 0 (angular 0.20.0 pending via #4956) | Pre-release; nightly CI auto-files P0s |
| **OpenUI** | 3 new, 0 closed | 25 active, 16 merged | 16 PRs | **10 published** | ~1-day feature→release, changesets automation |
| **json-render** | 0 | 12 updated, 0 merged | 0 | 0 | Zero merges in window; stacked PR chain awaiting review |
| **CopilotKit** | 4 active, 0 closed | 33 active, 9 merged | 9 PRs | 0 (accumulating toward post-1.91.0) | Maintenance/hardening phase, no release cut |

**Key contrast:** OpenUI converts work to shipped releases at unmatched speed; a2ui and CopilotKit accumulate merged work toward pending releases; json-render has velocity but zero landing throughput — a pure review bottleneck.

---

## 3. Shared Feature Directions

| Direction | Projects | Evidence |
|---|---|---|
| **Zod 3→4 migration** | a2ui, CopilotKit | a2ui #4941 (zod 4 declared, zod 3 internals read — fresh installs render `[object Object]`); CopilotKit #7967 (60-day open, 6 comments, users blocked on security advisory GHSA-mrhx-c7xc) |
| **MCP / agent-protocol native integration** | a2ui, json-render, CopilotKit | a2ui's `@a2ui/embed` MCP Apps line landed (#4299–#4504); json-render #637 returns `structuredContent` from `render-ui` tool; CopilotKit's AG-UI ecosystem + A2UI interop request (#8899) |
| **Reactivity / data freshness** | a2ui, OpenUI, json-render | a2ui #4950/#4944 (bindings render once, never update — two SDKs); OpenUI #2047 (Refresh button, same-day shipped) + #2040 (two-way binding); json-render #658–#663 (path-level subscriptions, incremental updates) |
| **Cross-framework SDK parity** | a2ui, OpenUI | a2ui maintains TS/Dart/Python/Swift with cross-SDK divergence bugs (#4917 web vs Flutter); OpenUI shipping refresh parity to Vue/Svelte/Angular/Swift/Kotlin (#2056/#2057) |
| **Enterprise security hardening** | a2ui, OpenUI, CopilotKit | a2ui #4938 (strict CSP) + #4714 (safe plain-text rendering of user data); OpenUI #2060 (favicon hostname egress leak) + Enterprise tier; CopilotKit litellm advisory pins (#8909) + fail-closed auth docs |
| **Streaming performance** | all four | json-render's full perf chain; OpenUI #2042 (parser resilience to malformed model output); a2ui #3402 (prompt contradictions cost 7–12s/turn) |

---

## 4. Differentiation Analysis

- **a2ui — protocol-first, broadest surface.** A specification effort (v1.1 compact function calls already scoped in #4895) with four-language SDKs and unusual attention to *agent-side* UX: thinking-trace stripping (#3874) and prompt token efficiency (#3402) are metrics no other project tracks. Weakness: 0.x packaging fragility and a formatting/i18n bug cluster from real adopters.
- **OpenUI — productized and commercial.** Focuses on end-consumer surfaces (generated dashboards, chat UIs, intelligent-ui component library) with pricing tiers and cloud migration. Strongest operational maturity for shipping speed; bugs cluster in form/validation edge cases rather than architecture.
- **json-render — rendering-engine R&D.** The deepest technical investment in *how* UIs update: incremental YAML parsing, selective re-rendering (benchmarked at 1,967 elements × 1,000 updates), bounded diffs. Pre-stable, no releases, effectively no external users yet.
- **CopilotKit — application runtime layer.** The only project solving *runtime infrastructure* (thread lifecycle, HITL interrupts, runner↔Intelligence transport limits, 10MB WebSocket batching). Most mature (1.91.0, 58 staging environments) with the most enterprise-grade security posture.

**Positioning takeaway:** the four are complementary stack layers, not competitors — a CopilotKit user composing Mastra + AG-UI + A2UI (#8899) is the ecosystem's direction of travel.

---

## 5. Community Momentum & Maturity

- **Momentum leader (inbound): a2ui** — 22 issues/24h with detailed, reproducible, cross-ecosystem reports (Angular, Lit, Flutter, Python, MCP hosts); one user filed three i18n bugs in a day. Caveat: ~12 new bugs in 4 days outpace visible fixes.
- **Momentum leader (responsiveness): OpenUI** — 16:3 merged-PR-to-issue ratio, same-day feature-to-release, review comments directly spawning roadmap PRs (#2047 → #2056).
- **CopilotKit** — steady, professional engagement; the persistent 60-day Zod 4 thread (#7967) is the ecosystem's clearest unaddressed community friction today. Same-day maintainer responses on new issues.
- **json-render** — zero external community signal (0 issues, 0 reactions); 11 of 12 PRs from one contributor (lahfir). Contributor concentration + review backlog is a moderate sustainability risk.
- **Maturity ranking:** CopilotKit (1.9x, security-response track record) > OpenUI (commercial, release automation) > a2ui (0.x, but process-mature: automated triage, nightly CI that caught two P0s) > json-render (pre-stable).

---

## 6. Trend Signals

1. **Zod 4 is the ecosystem's shared debt.** Two projects, two failure modes (silent install breakage vs. blocked security upgrade). Before adopting any generative UI dependency, verify its schema-library migration state.
2. **MCP compatibility is becoming table stakes** — three of four projects are building MCP-native surfaces; hosts, not browsers, are the delivery target.
3. **Reactivity correctness is the #1 UX battleground.** "Renders once, never updates" bugs (a2ui) vs. path-level subscription architecture (json-render) vs. shipped refresh controls (OpenUI) — stale generated UIs destroy trust faster than ugly ones.
4. **Performance is now measured, not claimed.** PRs cite concrete benchmarks (1,967-element re-render suites, 20 captured AI SDK replies, token-cost deltas of 7–12s/turn). Prompt-generation efficiency has become a first-class engineering metric.
5. **Enterprise gates are the current blockers:** strict CSP (a2ui #4938), privacy egress (OpenUI #2060), dependency advisories (CopilotKit), safe rendering of user-typed data (a2ui #4714). The ecosystem is entering regulated deployments faster than it is hardening.
6. **Adoption guidance:** choose CopilotKit for production copilot runtimes today; OpenUI for fast-iterating product surfaces; a2ui if you need a cross-stack UI protocol (watch #4941 before fresh installs); track json-render as the performance architecture to learn from, not yet depend on.

---

*Data basis: 2026-12-23 GitHub activity snapshots as reported in each project digest. PR comment counts unavailable for all projects; issue-based engagement used as the community signal.*

---

## Per-Project Reports

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui Project Digest — 2026-12-23

**Repo:** [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui) | **Snapshot window:** last 24h (22 issues, 41 PRs = 63 items touched)

---

## 1. Today's Overview

a2ui is in a **high-activity, pre-release state**: 63 items were updated in the last 24 hours (22 issues, 41 PRs), with 13 PRs closed/merged and 6 issues resolved, indicating strong maintainer throughput across a multi-language SDK surface (TypeScript, Dart, Python, Swift). No new release was published today, but a release PR for `@a2ui/angular 0.20.0` ([#4956](https://redirect.github.com/a2ui-project/a2ui/pull/4956)) is open and appears imminent, capping off the multi-month selector/naming unification effort. Activity splits along three lines: (1) the Angular renderer cleanup and release, (2) a wave of community-reported formatting/reactivity bugs in `web_core`, Dart, and Python cores, and (3) new developer-tooling infrastructure (Storybook addon) plus the `@a2ui/embed` MCP line landing. Health signals are good — automated first-line triage labels (`status: first-line-handled`), nightly CI that auto-files P0 issues ([#3754](https://redirect.github.com/a2ui-project/a2ui/pull/3754)), and same-day closure of the two P0 CI failures it caught — though the bug inflow (≈12 new bug reports in 4 days) is outpacing visible fixes, and a packaging-level breakage ([#4941](https://redirect.github.com/a2ui-project/a2ui/issues/4941)) affects fresh installs.

---

## 2. Releases

No new versions were published in this window (the release-automation flow reports all packages except `@a2ui/angular` as `NoRelease` since the combined release in [#4897](https://redirect.github.com/a2ui-project/a2ui/pull/4897)). A release is in preparation:

- **Pending:** [@​a2ui/angular 0.20.0](https://redirect.github.com/a2ui-project/a2ui/pull/4956) — the only package with consumer-facing changes; expected to ship the unified `<a2ui-surface>` selector ([#4009](https://redirect.github.com/a2ui-project/a2ui/issues/4009)) and the corrected Angular setup docs ([#4699](https://redirect.github.com/a2ui-project/a2ui/issues/4699)).

---

## 3. Project Progress

**Closed/merged in the window (13 PRs total; 8 visible in top-20):**

- **`@a2ui/embed` / MCP Apps feature line landed** (all by josemontespg):
  - [#4299](https://redirect.github.com/a2ui-project/a2ui/pull/4299) — internal MCP App iframe runtime (`startEmbedApp`) with sandboxed-iframe MCP connection via `@modelcontextprotocol/ext-apps`.
  - [#4300](https://redirect.github.com/a2ui-project/a2ui/pull/4300) — programmatic `@a2ui/embed/build` API (`defineConfig`, `build`, `basicCatalog`).
  - [#4334](https://redirect.github.com/a2ui-project/a2ui/pull/4334) — markdown rendering inside embed apps (previously raw text + `[MarkdownDirective]` warnings).
  - [#4504](https://redirect.github.com/a2ui-project/a2ui/pull/4504) — Express tools in `@a2ui/embed/mcp/server`, letting the *host* model author A2UI Express without a server-side LLM.
- **CI hardening:** [#3754](https://redirect.github.com/a2ui-project/a2ui/pull/3754) — 11 workflows now run nightly on `main` with automatic issue-filing on failure (this immediately caught and drove closure of P0s [#4889](https://redirect.github.com/a2ui-project/a2ui/issues/4889) / [#4891](https://redirect.github.com/a2ui-project/a2ui/issues/4891)).
- **Docs/process:** [#3527](https://redirect.github.com/a2ui-project/a2ui/pull/3527) — triage docs split into operational checklists vs. background explainer; [#3321](https://redirect.github.com/a2ui-project/a2ui/pull/3321) — Dart agent aligned to blueprint updates.
- [#4887](https://redirect.github.com/a2ui-project/a2ui/pull/4887) — dependabot zod 3.25.76 → 4.6.6 bump closed (superseded by re-opened [#4948](https://redirect.github.com/a2ui-project/a2ui/pull/4948)).

**Issue resolutions worth noting:** 7-month-old [#1421](https://redirect.github.com/a2ui-project/a2ui/issues/1421) (JSON Schema→Zod catalog utility, tied to schema drift #1384) finally closed; the selector-namespacing epic completed across [#2653](https://redirect.github.com/a2ui-project/a2ui/issues/2653), [#4009](https://redirect.github.com/a2ui-project/a2ui/issues/4009) (P1), [#4699](https://redirect.github.com/a2ui-project/a2ui/issues/4699).

**Open work advancing today:** release prep [#4956](https://redirect.github.com/a2ui-project/a2ui/pull/4956); docs-CI least-privilege split [#4957](https://redirect.github.com/a2ui-project/a2ui/pull/4957); CI guard banning `a2ui-v09-surface` references [#4949](https://redirect.github.com/a2ui-project/a2ui/pull/4949); the Storybook addon suite [#4952](https://redirect.github.com/a2ui-project/a2ui/pull/4952)/[#4953](https://redirect.github.com/a2ui-project/a2ui/pull/4953)/[#4954](https://redirect.github.com/a2ui-project/a2ui/pull/4954) (catalog-agnostic workbench, replacing a 5,069-line bespoke Foundation gallery); long-running `remove_a2ui_thinking` [#3874](https://redirect.github.com/a2ui-project/a2ui/pull/3874) and conformance-skips [#4570](https://redirect.github.com/a2ui-project/a2ui/pull/4570) still active.

---

## 4. Community Hot Topics

(PR comment counts unavailable in this snapshot; ranked by issue discussion volume.)

| Item | 💬 | Status | Theme |
|---|---|---|---|
| [#1421](https://redirect.github.com/a2ui-project/a2ui/issues/1421) — `catalogFromJsonSchema()` utility | 4 | Closed | Schema drift between JSON and Zod catalogs |
| [#4401](https://redirect.github.com/a2ui-project/a2ui/issues/4401) — field paths on nested Dart parse errors | 4 | Open | SDK debuggability |
| [#4009](https://redirect.github.com/a2ui-project/a2ui/issues/4009) — `<a2ui-surface>` selector for all versions | 4 | Closed | Angular ergonomics |
| [#4699](https://redirect.github.com/a2ui-project/a2ui/issues/4699) — Angular README renders nothing on v1.0 | 3 | Closed | Onboarding docs |
| [#4915](https://redirect.github.com/a2ui-project/a2ui/issues/4915) — DateTimeInput drops UTC offset | 3 | Open | i18n/timezone correctness |
| [#4714](https://redirect.github.com/a2ui-project/a2ui/issues/4714) — render data-bound Text as plain, not Markdown | 3 | Open | Safe display of user data |

**Underlying needs:** the discussion clusters reveal what adopters actually care about — (1) **framework ergonomics**: Angular users want version-agnostic selectors and docs that work copy-paste (the whole #2653/#4009/#4699/#4949 thread); (2) **actionable errors**: Dart builders hitting `fromJson` rejections get `path == null` and want field-level diagnostics (#4401); (3) **trust in rendered data**: when an agent echoes strings a *user* typed, Markdown interpretation is wrong and potentially unsafe (#4714) — a genuinely agent-specific requirement; (4) **single source of truth** for catalog schemas (#1421) to stop hand-maintained drift.

---

## 5. Bugs & Stability

Ranked by severity/impact (note: the only P0s, CI failures [#4889](https://redirect.github.com/a2ui-project/a2ui/issues/4891)/[#4891](https://redirect.github.com/a2ui-project/a2ui/issues/4891), were auto-filed by the new nightly CI and **closed within days** — a positive stability signal):

1. **[#4941](https://redirect.github.com/a2ui-project/a2ui/issues/4941) — zod 4 declared, zod 3 internals read (packaging breakage).** `web_core` 0.19.0 / `@a2ui/lit` 0.17.2 accept zod `^4.6.6`, but `generic-binder.js` still reads `schema._def`, so fresh installs render bindings as `[object Object]`. **No fix PR yet**; [#4948](https://redirect.github.com/a2ui-project/a2ui/pull/4948) (zod 4 bump) is related but doesn't port the internals. Highest real-world blast radius: every new install.
2. **Data-binding reactivity failures (core correctness):** [#4950](https://redirect.github.com/a2ui-project/a2ui/issues/4950) — web_core props don't update when data *below* a bound path changes (**fix PR exists: [#4951](https://redirect.github.com/a2ui-project/a2ui/pull/4951)**); [#4944](https://redirect.github.com/a2ui-project/a2ui/issues/4944) — Python `formatString` renders once and never updates (**no fix PR visible**). Same symptom class across two SDKs suggests a shared design gap in change propagation.
3. **[#4916](https://redirect.github.com/a2ui-project/a2ui/issues/4916) — currency/number formatting misstates amounts** (JPY shown with `.50`; values < 0.005 shown as `0`). Financial-display correctness; no fix PR.
4. **[#4933](https://redirect.github.com/a2ui-project/a2ui/issues/4933) — regression: `formatDate` returns `""` for epoch-ms numerals since 0.12.0.** A clear versioned regression; no fix PR.
5. **[#4938](https://redirect.github.com/a2ui-project/a2ui/issues/4938) — basic-catalog inline `style` attributes blocked by strict CSP** (`style-src-attr` refusal). Deployment blocker for security-conscious hosts; no fix PR.
6. **Timezone cluster:** [#4915](https://redirect.github.com/a2ui-project/a2ui/issues/4915) (time edit drops UTC offset) and [#4917](https://redirect.github.com/a2ui-project/a2ui/issues/4917) (web vs Flutter show different times for the same value) — cross-SDK normalization divergence; no fix PRs.
7. **[#4931](https://redirect.github.com/a2ui-project/a2ui/issues/4931) — Dart `pluralize` wrong for negative numbers** (and wrong form in Polish).
8. **Express prompt-generation quality:** [#4930](https://redirect.github.com/a2ui-project/a2ui/issues/4930) — properties nested >1 level dropped from generated prompts (LLM then can't produce valid output); [#3402](https://redirect.github.com/a2ui-project/a2ui/issues/3402) — contradictory "Do not output property keys" instruction measurably wasting **2,471–3,933 thinking tokens/turn (7–12 s added latency)** on Gemini 3.6 Flash. These degrade the agent-side experience directly.
9. **[#4892](https://redirect.github.com/a2ui-project/a2ui/issues/4892) — no single rule for catalogs without `protocolVersion`**: texts, schemas, core SDKs, and agent SDKs disagree — a spec-level consistency risk.

---

## 6. Feature Requests & Roadmap Signals

- **v1.1 spec work has started:** [#4895](https://redirect.github.com/a2ui-project/a2ui/issues/4895) "[v1.1] Compact function calls: flattened args and bare call actions" — a direct JSON-verbosity reduction (an 18-line conditional → 1 line). Strongest explicit roadmap signal in the data.
- **Likely in the imminent Angular 0.20.0:** unified `<a2ui-surface>` selector (#4009), fixed README (#4699), possibly the anti-regression CI guard ([#4949](https://redirect.github.com/a2ui-project/a2ui/pull/4949)).
- **Likely in the next web_core patch:** reactivity fix [#4951](https://redirect.github.com/a2ui-project/a2ui/pull/4951) (already open against #4950); the zod-4 port forced by [#4941](https://redirect.github.com/a2ui-project/a2ui/issues/4941) is a strong candidate for fast-tracking given install breakage.
- **Agent-UX polish:** [#3874](https://redirect.github.com/a2ui-project/a2ui/pull/3874) `remove_a2ui_thinking` — strips A2UI-internal planning from user-visible thinking traces (follows #3576); in review for ~7 weeks and active today, spanning core/adk/eval — suggests a cross-cutting release when it lands.
- **Ecosystem/tooling expansion:** the Storybook addon trio ([#4952](https://redirect.github.com/a2ui-project/a2ui/pull/4952)–[#4954](https://redirect.github.com/a2ui-project/a2ui/pull/4954)) and Foundation catalog instructions + curated skills ([#4928](https://redirect.github.com/a2ui-project/a2ui/issues/4928)) show investment in catalog onboarding for both humans and agent consumers.
- **Dart SDK ergonomics:** [#4401](https://redirect.github.com/a2ui-project/a2ui/issues/4941) (nested error paths) and [#4913](https://redirect.github.com/a2ui-project/a2ui/pull/4913) (CommonSchemasV1 helpers) indicate active Dart surface maturation.

---

## 7. User Feedback Summary

**Pain points (concrete, from real adopters):**
- *Formatting/i18n correctness is the loudest theme*: one user (VadimBig) filed three bugs in one day — UTC-offset loss ([#4915](https://redirect.github.com/a2ui-project/a2ui/issues/4915)), web/Flutter timezone divergence ([#4917](https://redirect.github.com/a2ui-project/a2ui/issues/4917)), and currency decimals ([#4916](https://redirect.github.com/a2ui-project/a2ui/issues/4916)). Combined with [#4933](https://redirect.github.com/a2ui-project/a2ui/issues/4933) and [#4931](https://redirect.github.com/a2ui-project/a2ui/issues/4931), the shared formatting utilities feel under-tested.
- *Stale UIs*: "renders once, then never updates" ([#4944](https://redirect.github.com/a2ui-project/a2ui/issues/4944), Python) and silent prop freezes on nested writes ([#4950](https://redirect.github.com/a2ui-project/a2ui/issues/4950), web) — reactivity is the second major dissatisfaction.
- *Enterprise constraints*: strict-CSP deployments lose layout ([#4938](https://redirect.github.com/a2ui-project/a2ui/issues/4938)); fresh installs silently break on zod 4 ([#4941](https://redirect.github.com/a2ui-project/a2ui/issues/4941)).
- *Agent-side cost*: prompt-generator flaws add measurable latency (#3402: 7–12 s/turn) and produce invalid UI output when nested props are dropped (#4930).
- *Onboarding friction*: an Angular README that "renders nothing" for the current version ([#4699](https://redirect.github.com/a2ui-project/a2ui/issues/4699)) — now fixed.

**Satisfaction signals:** reports are detailed, reproducible, and cross-ecosystem (Angular, Lit, Flutter/Dart, Python, MCP hosts, Vega charts), indicating a diversifying, invested user base rather than casual traffic. The rapid closure of docs/P1/P0 items and the maintainer-written fix PR filed within a day of #4950 suggest responsiveness that users are visibly benefiting from.

---

## 8. Backlog Watch

Items aging without resolution that merit maintainer attention:

- **[#3402](https://redirect.github.com/a2ui-project/a2ui/issues/3402)** (opened 2026-10-22, ~2 months, `needs-triage`) — Express prompt contradiction with quantified latency cost; high user impact, zero visible movement.
- **[#3874](https://redirect.github.com/a2ui-project/a2ui/pull/3874)** (opened 2026-11-03, ~7 weeks) — `remove_a2ui_thinking` PR still unmerged though updated daily; risks bit-rot across core/adk/eval.
- **[#4570](https://redirect.github.com/a2ui-project/a2ui/pull/4570)** (opened 2026-12-03) — conformance `--allowed-skips` rollout for all harnesses; blocks closing web_core conformance gaps (#4545/#4576).
- **[#4401](https://redirect.github.com/a2ui-project/a2ui/issues/4401)** (opened 2026-11-24, 4 comments, still `needs-triage`) — most-discussed open issue.
- **[#4403](https://redirect.github.com/a2ui-project/a2ui/pull/4403)** (opened 2026-11-24) — `@a2ui/embed` MCP Apps guide docs PR awaiting merge.
- **[#4714](https://redirect.github.com/a2ui-project/a2ui/issues/4714)** (opened 2026-12-10, 3 comments) — plain-text rendering of user data; security-adjacent, no fix path yet.
- **Zero-comment, same-day items to watch before they rot:** [#4941](https://redirect.github.com/a2ui-project/a2ui/issues/4941) (install breakage), [#4944](https://redirect.github.com/a2ui-project/a2ui/issues/4944), [#4950](https://redirect.github.com/a2ui-project/a2ui/issues/4950), [#4892](https://redirect.github.com/a2ui-project/a2ui/issues/4892), [#4928](https://redirect.github.com/a2ui-project/a2ui/issues/4928), [#4895](https://redirect.github.com/a2ui-project/a2ui/issues/4895).
- **Positive note:** the oldest backlog item in view, [#1421](https://redirect.github.com/a2ui-project/a2ui/issues/1421) (opened 2026-05-13), was closed this week after ~7 months — the queue does drain.

---

*Health verdict: productive and well-instrumented (automated triage, nightly CI, release automation), with the main risks being the formatting/reactivity bug cluster and the in-flight zod 4 migration — both fixable, both currently user-visible.*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI Project Digest — 2026-12-23

**Repo:** [thesysdev/openui](https://github.com/thesysdev/openui) · **Digest window:** last 24h

---

## 1. Today's Overview

OpenUI is in a high-velocity phase: 25 PRs saw activity in the last 24 hours (9 open, 16 merged/closed), 10 package versions were published, and only 3 new issues were filed (all still open). The day's dominant theme is **data freshness for generative dashboards** — the Refresh button feature ([#2047](https://redirect.github.com/thesysdev/openui/pull/2047)) was merged, released to npm across `react-ui`/`react-lang`/`lang-core`, and immediately followed by cross-framework parity PRs ([#2056](https://redirect.github.com/thesysdev/openui/pull/2056), [#2057](https://redirect.github.com/thesysdev/openui/pull/2057)). A second thread is the **Intelligent UI quality push**: QA fixes shipped in `intelligent-ui-library@0.0.7` and `react-components@0.0.9`, with four more fix PRs in review. With a 16:3 closed-PR-to-new-issue ratio, bot-driven release automation ([#2050](https://redirect.github.com/thesysdev/openui/pull/2050), [#2054](https://redirect.github.com/thesysdev/openui/pull/2054)), and roughly one-day feature-to-release turnaround, project health is strong and maintainer responsiveness is high.

---

## 2. Releases

10 releases published (changesets-driven):

| Package | Version | Type | Key change |
|---|---|---|---|
| [`@openuidev/lang-core`](https://github.com/thesysdev/openui/releases) | 1.4.0 | **minor** | [#2002](https://redirect.github.com/thesysdev/openui/pull/2002): system prompt now describes the library completely — alters generated prompt content; check custom prompt pipelines after upgrading |
| `@openuidev/lang-core` | 1.4.1 | patch | [#2047](https://redirect.github.com/thesysdev/openui/pull/2047): dashboard refresh support |
| `@openuidev/react-ui` | 0.20.8 | patch | [#2047](https://redirect.github.com/thesysdev/openui/pull/2047): Refresh button in the open-dashboard bar |
| `@openuidev/react-lang` | 1.4.0 | patch | Dependency refresh pulling in lang-core changes |
| `@openuidev/react-lang` | 1.4.1 | patch | [#2047](https://redirect.github.com/thesysdev/openui/pull/2047) |
| `@openuidev/react-headless` | 0.20.8 | patch | No changes (version sync) |
| `@openuidev/react-components` | 0.0.9 | patch | [#2046](https://redirect.github.com/thesysdev/openui/pull/2046): Carousel and CodeBlock fixes |
| `@openuidev/intelligent-ui-library` | 0.0.7 | patch | [#2037](https://redirect.github.com/thesysdev/openui/pull/2037): QA fixes (Form naming, etc.) |
| `@openuidev/vue-lang` | 1.3.1 | patch | Dependency refresh |
| `@openuidev/svelte-lang` | 1.3.1 | patch | Dependency refresh |

**No breaking changes flagged in release notes.** Migration-relevant notes:
- **lang-core 1.4.0** changes `generateSystemPrompt` output — teams with prompt-diff tests or token budgets should re-verify.
- [#2049](https://redirect.github.com/thesysdev/openui/pull/2049) moved pricing to `/cloud/pricing`; `/pricing` now permanently redirects.
- Merged but pending release propagation: [#2053](https://redirect.github.com/thesysdev/openui/pull/2053) lets `instructions` work without the deprecated `cloud: true` — migration becomes "just delete the flag."

---

## 3. Project Progress

**Merged/closed today (16 total; highlights):**

*Features*
- [#2047](https://redirect.github.com/thesysdev/openui/pull/2047) — Refresh button for open dashboards + per-query refresh interval; shipped same day in react-ui 0.20.8 / react-lang 1.4.1 / lang-core 1.4.1. Example follow-up: [#2058](https://redirect.github.com/thesysdev/openui/pull/2058).
- [#2049](https://redirect.github.com/thesysdev/openui/pull/2049) — Pricing revamp: Starter/Pro/Enterprise tiers, comparison table, `/cloud/pricing` URL.

*Fixes*
- [#2042](https://redirect.github.com/thesysdev/openui/pull/2042) — Parser no longer swallows all content after an unclosed bracket (major robustness win for model-generated programs).
- [#2051](https://redirect.github.com/thesysdev/openui/pull/2051) — Dashboard-library prompt fixes: descriptive section headings, currency codes on money formats.
- [#1953](https://redirect.github.com/thesysdev/openui/pull/1953) — Intelligent UI QA fixes (with runtime changes across lang-core/react-lang/react-components/channels).
- [#2052](https://redirect.github.com/thesysdev/openui/pull/2052) — LangGraph starter failed `next build` under pnpm (`ws` optional peer dep); fixed in templates.
- [#2053](https://redirect.github.com/thesysdev/openui/pull/2053) — `instructions` honored without `cloud: true`.

*Infrastructure/automation*
- [#2050](https://redirect.github.com/thesysdev/openui/pull/2050), [#2054](https://redirect.github.com/thesysdev/openui/pull/2054) — Changesets release PRs (drove today's 10 publishes); template refreshes [#1988](https://redirect.github.com/thesysdev/openui/pull/1988), [#2055](https://redirect.github.com/thesysdev/openui/pull/2055) closed, next round [#2063](https://redirect.github.com/thesysdev/openui/pull/2063) open.

**In review (9 open PRs):** cross-framework `refresh()` parity ([#2056](https://redirect.github.com/thesysdev/openui/pull/2056) for Vue/Svelte/Angular, [#2057](https://redirect.github.com/thesysdev/openui/pull/2057) for Swift/Kotlin); a cluster of form/validation fixes ([#2038](https://redirect.github.com/thesysdev/openui/pull/2038), [#2039](https://redirect.github.com/thesysdev/openui/pull/2039), [#2040](https://redirect.github.com/thesysdev/openui/pull/2040), [#2041](https://redirect.github.com/thesysdev/openui/pull/2041)); and the long-running breaking fix [#1779](https://redirect.github.com/thesysdev/openui/pull/1779).

---

## 4. Community Hot Topics

Issue volume is low (3 new, 0 👍 reactions, 1 total comment — note: PR comment counts were not reported by the data source), but the signals are coherent:

- [#2059](https://redirect.github.com/thesysdev/openui/issues/2059) (1 comment) — duplicate React keys in `ListedSources`. Underlying need: **correct citation rendering under React 19 + streaming toggles**; users are running production chat UIs, not demos.
- [#2060](https://redirect.github.com/thesysdev/openui/issues/2060) — disable external favicon requests / custom resolver. Underlying need: **privacy and compliance** — enterprises showing private sources don't want hostnames egressing to a third-party favicon service. A clear enterprise-readiness signal, consistent with the Enterprise tier work in #2049.
- [#2061](https://redirect.github.com/thesysdev/openui/issues/2061) — multi-provider self-hosted cookbook. Underlying need: **self-hosters evaluating models from several labs** want first-class docs beyond the single Nebius example.

Notable maintainer–community dynamic: a review comment on [#2047](https://redirect.github.com/thesysdev/openui/pull/2047) directly spawned follow-up [#2056](https://redirect.github.com/thesysdev/openui/pull/2056) — design review is actively shaping roadmap.

---

## 5. Bugs & Stability

Ranked by severity:

1. **High (privacy/data egress):** [#2060](https://redirect.github.com/thesysdev/openui/issues/2060) — source hostnames sent to a third-party favicon resolver when rendering sources on react-ui 0.20.7. Filed as enhancement, but functionally a leak concern for private deployments. **No fix PR yet.**
2. **Medium:** [#2059](https://redirect.github.com/thesysdev/openui/issues/2059) — duplicate React keys in `ListedSources` for repeated/empty URLs (React 19 dev warnings, potential mis-rendering during streaming transitions). Reproduced with exact versions. **No fix PR yet.**
3. **Medium — fix PRs exist, awaiting merge:**
   - [#2038](https://redirect.github.com/thesysdev/openui/pull/2038) — one form can transmit another form's values (e.g., a payment card number sent with an empty feedback form).
   - [#2040](https://redirect.github.com/thesysdev/openui/pull/2040) — two-way binding to `$variable` items broken (`$items[i].done`); to-do checkboxes don't stick.
   - [#2041](https://redirect.github.com/thesysdev/openui/pull/2041) — required fields accept whitespace-only strings.
   - [#2039](https://redirect.github.com/thesysdev/openui/pull/2039) — picked numeric strings ("360") read as 0 in calculations.
4. **Low / resolved:** [#2042](https://redirect.github.com/thesysdev/openui/pull/2042) parser bracket-swallowing bug (merged); [#2052](https://redirect.github.com/thesysdev/openui/pull/2052) pnpm/LangGraph build failure (merged); [#1779](https://redirect.github.com/thesysdev/openui/pull/1779) covers a real positional-args bug but is a breaking fix still unmerged.

Stability trend: bugs cluster around **form/validation semantics and citation rendering** — edge-case polish, not architectural failures. The parser fix (#2042) materially improves resilience to malformed model output.

---

## 6. Feature Requests & Roadmap Signals

- **Refresh parity everywhere** ([#2056](https://redirect.github.com/thesysdev/openui/pull/2056), [#2057](https://redirect.github.com/thesysdev/openui/pull/2057)) — highest-confidence next releases: minor bumps for `vue-lang`, `svelte-lang`, `angular-lang`, plus Swift/Kotlin SDKs, carrying `refresh()` next to `retry()`.
- **Favicon privacy controls** ([#2060](https://redirect.github.com/thesysdev/openui/issues/2060)) — likely a react-ui minor soon; aligns with the enterprise/cloud-pricing push (#2049).
- **Multi-provider self-hosting docs** ([#2061](https://redirect.github.com/thesysdev/openui/issues/2061)) — low-cost docs win; probable near-term pickup.
- **Intelligent UI consolidation** — the #2038–#2041 cluster points to an imminent `intelligent-ui-library@0.0.8` / lang-core patch bundle.
- **Deprecation path** — [#2053](https://redirect.github.com/thesysdev/openui/pull/2053) signals `cloud: true` removal is coming; expect migration notes.

---

## 7. User Feedback Summary

- **Pain points:** form-data correctness in generated UIs (four distinct fix PRs from QA/user findings); stale dashboards (addressed today by #2047); citation edge cases (#2059); source-metadata privacy (#2060); pnpm template friction (#2052, fixed).
- **Use cases observed:** production chat apps on React 19 with streaming; private/internal deployments citing sensitive sources; self-hosted setups spanning multiple model providers; assistant-ui dashboard integrations.
- **Sentiment:** neutral-to-positive. Reports are high quality — minimal repros, exact package versions, clear use-case framing — indicating an engaged, professional user base. No complaints about maintainer responsiveness (turnaround is same-day). Dissatisfaction is concentrated in edge-case correctness, which the team is visibly burning down.

---

## 8. Backlog Watch

- [#1779](https://redirect.github.com/thesysdev/openui/pull/1779) — open since **2026-12-01 (~3 weeks)**; a breaking fix for required/optional prop ordering in `OverviewCardItem` and `ImageText`. Touched again 12-22 but still unmerged — needs a maintainer decision on semver strategy for landing the breaking change.
- [#2038](https://redirect.github.com/thesysdev/openui/pull/2038)–[#2041](https://redirect.github.com/thesysdev/openui/pull/2041) — four substantive fixes open since 12-21; every day unmerged, users hit the form-data bugs (notably the cross-form leakage in #2038, which has data-integrity implications).
- [#2060](https://redirect.github.com/thesysdev/openui/issues/2060) and [#2059](https://redirect.github.com/thesysdev/openui/issues/2059) — fresh, unassigned, no fix PRs; the privacy issue in particular deserves triage priority given enterprise positioning.

---

**Health scorecard:** PR close rate 64% (16/25) · Issue inflow low (3) · Release cadence ~10/day via automation · Feature-to-release latency ≈ 1 day · Watch items: breaking-change policy (#1779) and form-correctness fix rollout.

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render Project Digest — 2026-12-23

**Repo:** [vercel-labs/json-render](https://github.com/vercel-labs/json-render)

---

## 1. Today's Overview

Activity over the last 24 hours was **development-heavy but merge-light**: 12 open PRs received updates, yet **zero PRs were merged or closed** and **zero issues** (new or updated) were recorded, meaning no user-reported bugs or requests entered the pipeline. The dominant signal is a large, coordinated performance overhaul of the streaming/render pipeline authored almost entirely by contributor **lahfir** (11 of 12 PRs), organized as a stacked, dependency-ordered chain. No releases were published, and no releases appear in the tracked data at all — consistent with a pre-stable project still shaping its core architecture. Overall health: **strong engineering velocity, but a growing review bottleneck** — high-quality work is accumulating faster than it is being landed, and external community engagement (issues, reactions, comments) is effectively absent in this window.

---

## 2. Releases

No new releases were published today. No migration or breaking-change notes apply.

---

## 3. Project Progress

**Merged/closed today: 0.** All progress is in-flight. The 12 open PRs cluster into three workstreams:

| Workstream | PRs | Status |
|---|---|---|
| Streaming/render performance chain (stacked) | [#655](https://redirect.github.com/vercel-labs/json-render/pull/655) → [#656](https://redirect.github.com/vercel-labs/json-render/pull/656); [#658](https://redirect.github.com/vercel-labs/json-render/pull/658) → [#659](https://redirect.github.com/vercel-labs/json-render/pull/659) → [#660](https://redirect.github.com/vercel-labs/json-render/pull/660) → [#661](https://redirect.github.com/vercel-labs/json-render/pull/661) → [#662](https://redirect.github.com/vercel-labs/json-render/pull/662) → [#663](https://redirect.github.com/vercel-labs/json-render/pull/663) | All open, 2 days old |
| Chat/MCP feature work | [#637](https://redirect.github.com/vercel-labs/json-render/pull/637), [#640](https://redirect.github.com/vercel-labs/json-render/pull/640) | Open, 5 days old |
| Correctness fixes | [#654](https://redirect.github.com/vercel-labs/json-render/pull/654), [#665](https://redirect.github.com/vercel-labs/json-render/pull/665) | Open |

What advanced conceptually (not yet landed):
- **State-path subscriptions** ([#658](https://redirect.github.com/vercel-labs/json-render/pull/658)): `@json-render/core/store-utils` can list paths an element reads and notify only readers of changed paths — an architectural shift away from whole-state subscription.
- **Selective React re-rendering** ([#660](https://redirect.github.com/vercel-labs/json-render/pull/660)): claims a benchmark of 1,967 real shadcn elements × 1,000 state updates improved substantially by rendering only elements that read the changed path.
- **Incremental YAML parsing** ([#656](https://redirect.github.com/vercel-labs/json-render/pull/656)): parse only from the last open element during streaming, instead of re-parsing the full document per line.
- **Per-network-chunk React updates** ([#661](https://redirect.github.com/vercel-labs/json-render/pull/661)) and **bounded diff comparison** ([#662](https://redirect.github.com/vercel-labs/json-render/pull/662)).
- **Incremental chat spec application** ([#663](https://redirect.github.com/vercel-labs/json-render/pull/663)): `useJsonRenderMessage` applies only new patches instead of rebuilding the whole spec; benchmarked against 20 captured AI SDK chat replies.
- **MCP ergonomics** ([#637](https://redirect.github.com/vercel-labs/json-render/pull/637)): `render-ui` tool now returns `{ spec }` in `structuredContent` plus a concise text summary.
- **Chat component parity** ([#640](https://redirect.github.com/vercel-labs/json-render/pull/640)): new `Link` component across catalog/renderer/`cardToSpec`, plus nested `Card` `imageUrl` rendering.

---

## 4. Community Hot Topics

There is **no measurable community discussion today**: 0 issues, 0 reactions (👍) across all 12 PRs, and comment counts are unavailable in the data. The de-facto "hottest" threads are the PRs themselves, ranked by recency of update:

1. [PR #654](https://redirect.github.com/vercel-labs/json-render/pull/654) — updated today (2026-12-23), the only PR by a second author (Railly).
2. The 2026-12-22 batch: the full performance chain plus [#637](https://redirect.github.com/vercel-labs/json-render/pull/637), [#640](https://redirect.github.com/vercel-labs/json-render/pull/640).

**Underlying needs inferred from the PR stream:** (a) streaming-first performance is the project's central concern — every perf PR addresses latency while specs stream over a network; (b) MCP-host compatibility (structured content, error semantics) signals the project is being consumed via MCP tool integrations; (c) Chat SDK element parity indicates direct embedding in AI chat products.

---

## 5. Bugs & Stability

No user-reported bugs today (0 issues), but four open PRs fix real defects — none merged, so **none of these fixes are live yet**. Ranked by severity:

1. **High — [PR #659](https://redirect.github.com/vercel-labs/json-render/pull/659):** Rows streamed into a state array stayed missing after the list rendered, persisting in React Native and Solid sometimes even after the stream ended. A rendering-correctness/data-visibility bug on mobile platforms. Fix PR exists (open, blocked behind #658).
2. **High — [PR #654](https://redirect.github.com/vercel-labs/json-render/pull/654):** `catalog.validate()` silently strips fields not declared in the schema, causing validated specs to lose `spec.state` and breaking `$state`/`$item`/`$index`/`$template` resolution in `@json-render/chat`. Silent data loss in a validation path. Fix PR exists (open).
3. **Medium — [PR #665](https://redirect.github.com/vercel-labs/json-render/pull/665):** Vertical `Stack` shrank children to content, collapsing `Grid` card layouts and preventing inputs/tables/tabs from filling the page. Fix PR exists (open).
4. **Medium — [PR #637](https://redirect.github.com/vercel-labs/json-render/pull/637) (partial):** `useJsonRenderApp` parsed text specs before checking `isError`, meaning error payloads could be treated as renderable specs. Fixed within the same feature PR.
5. **Low — [PR #655](https://redirect.github.com/vercel-labs/json-render/pull/655):** Unchanged arrays of objects re-sent on every streamed line — a bandwidth/CPU inefficiency, not a correctness break.

---

## 6. Feature Requests & Roadmap Signals

No issue-based feature requests today; all roadmap signal is contributor-driven:

- **MCP structured output** ([#637](https://redirect.github.com/vercel-labs/json-render/pull/637)) — strong signal the project targets MCP-native AI hosts.
- **Chat UI component parity** ([#640](https://redirect.github.com/vercel-labs/json-render/pull/640)) — `Link` component and nested-card images.
- **Renderer architecture: path-level subscriptions** ([#658](https://redirect.github.com/vercel-labs/json-render/pull/658)) — foundational for future renderer perf work across React/RN/Solid.

**Prediction for the next version:** assuming the stacked chain merges in order (#655 → #656; #658 → #659 → #660 → #661 → #662 → #663), the next release will most likely bundle the full streaming-performance suite (incremental YAML parsing, chunk-batched updates, selective re-rendering, incremental chat spec application) together with MCP `structuredContent` (#637) and the `Link` component (#640). The merge-order dependency is the key risk: **no part of the chain can land until its base merges**, so a delayed review of #655/#658 delays all downstream work.

---

## 7. User Feedback Summary

Direct user feedback is **absent** this window (0 issues, 0 reactions, comment data unavailable). Pain points can only be inferred from the problems the PR authors chose to fix:

- **Streaming latency:** long YAML specs slowed progressively with each element; every state write re-rendered every element; chat messages triggered full spec rebuilds — all suggest real usage with large, streamed AI-generated specs.
- **Integration friction:** MCP consumers were forced to parse raw stringified JSON from `content[0].text`; error results could be misparsed as specs.
- **Chat-embedding gaps:** missing native `Link` rendering and dropped nested-card images point to users rendering AI chat responses as rich UI.
- **Layout quality:** vertical Stack collapse indicates real-world page-building use (grids, tables, forms).

Satisfaction signals: none measurable. The pattern — heavy contributor investment with zero user issue flow — suggests either a young project whose consumers are the contributors themselves, or an audience that reports friction through other channels.

---

## 8. Backlog Watch

Maintainer attention is the clear bottleneck. Items needing review:

- [PR #637](https://redirect.github.com/vercel-labs/json-render/pull/637) and [PR #640](https://redirect.github.com/vercel-labs/json-render/pull/640) — oldest open PRs (opened 2026-12-18, **5 days without merge**), independent of the stack and safe to land first.
- [PR #654](https://redirect.github.com/vercel-labs/json-render/pull/654) — the only non-lahfir PR (Railly), fixed a silent data-loss bug, updated today; worth prioritizing since it's independent of the perf chain.
- **The stacked chain** ([#655](https://redirect.github.com/vercel-labs/json-render/pull/655)–[#663](https://redirect.github.com/vercel-labs/json-render/pull/663)) — 8 interdependent PRs where each blocks the next; review debt compounds with every day unmerged.
- [PR #661](https://redirect.github.com/vercel-labs/json-render/pull/661) explicitly notes it **touches the same hooks as #564** — an older PR that will need conflict resolution or coordinated merging.
- [PR #665](https://redirect.github.com/vercel-labs/json-render/pull/665) — standalone layout fix, unblocked and quick to land.

**Watch item:** with 11/12 PRs from a single contributor and zero merges in 24h, the project's near-term velocity depends entirely on maintainer review throughput; contributor concentration is a moderate sustainability risk to track over the coming weeks.

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit Project Digest — 2026-12-23

**Repository:** [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## 1. Today's Overview

CopilotKit is in a heavy maintenance-and-hardening phase: 33 PRs saw activity in the last 24 hours (24 open, 9 merged/closed) against only 4 active issues (all open, 0 closed), an unusually high PR-to-issue ratio that indicates strong maintainer-driven throughput rather than an inbound bug surge. No release shipped today, though the volume of merged fixes suggests a version is accumulating. Work clusters into four themes: **runtime reliability** (agent runner ↔ CopilotKit Intelligence integration), **security-driven dependency hygiene** (litellm advisory pins, Zod 4 migration discussion), **showcase/CI infrastructure cleanup**, and a large **stacked documentation overhaul** (Python, Vue, search, and security-hardening docs). Core contributors tylerslaton, contextablemark, jpr5, and sinaAvZ drive most activity, with community contributor abhiramshaji-cyber submitting a substantive runtime fix. Overall health signal: **active and stable**, with fast maintainer response times (same-day updates on freshly filed issues).

## 2. Releases

None published in this reporting window. The most recent version referenced by users in active issues is **1.91.0** ([#8697](https://redirect.github.com/CopilotKit/CopilotKit/issues/8697)); the ~9 PRs closed today have not yet been cut into a release.

## 3. Project Progress

**Merged/closed in the last 24h (9 total; 5 visible in top-20):**

- **Security:** [#8909](https://redirect.github.com/CopilotKit/CopilotKit/pull/8909) (jpr5) — moved remaining litellm pins in starters/examples to releases containing the fix for advisory [GHSA-6g5v-v6mm-qqfv](https://github.com/BerriAI/litellm/security/advisories/GHSA-6g5v-v6mm-qqfv) (1.108.33, 1.112.9, 1.113.7, 1.114.1), following up on #8876.
- **Showcase infra:** [#8893](https://redirect.github.com/CopilotKit/CopilotKit/pull/8893) — moved the Showcase help chat behind the aimock gateway, gaining per-caller rate limits and access logging; [#8895](https://redirect.github.com/CopilotKit/CopilotKit/pull/8895) — fixed Railway instance pagination (API returns only 50/service; the project now has **58 environments**), unblocking staging deploys from `main`; [#8908](https://redirect.github.com/CopilotKit/CopilotKit/pull/8908) — corrected `AIMOCK_TRUST_PROXY` docs for Railway's two proxy hops.
- **CI:** [#8907](https://redirect.github.com/CopilotKit/CopilotKit/pull/8907) — restored the fork-PR security alert workflow after GitHub [blocked `pull_request_target` by default](https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/) on public repos (effective Dec 2, 2026).

**Advancing in flight:** the 7-PR docs stack ([#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) search ranking, [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) full-stack preview), a runtime reliability trio ([#8896](https://redirect.github.com/CopilotKit/CopilotKit/pull/8896), [#8905](https://redirect.github.com/CopilotKit/CopilotKit/pull/8905), [#8906](https://redirect.github.com/CopilotKit/CopilotKit/pull/8906)), a batch of five edge-case hardening fixes ([#8910](https://redirect.github.com/CopilotKit/CopilotKit/pull/8910)–[#8914](https://redirect.github.com/CopilotKit/CopilotKit/pull/8914)), the `@ag-ui/langgraph` 0.0.49 bump ([#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811)), and removal of the deprioritized Intelligence test runner ([#8894](https://redirect.github.com/CopilotKit/CopilotKit/pull/8894), per #7709).

## 4. Community Hot Topics

- **[#7967 — Support Zod 4 in packages that still require Zod 3](https://redirect.github.com/CopilotKit/CopilotKit/issues/7967)** (6 comments, 👍 2, open ~60 days) — the repository's most-discussed active thread. Users are blocked from a **supported upgrade path for Zod security advisory GHSA-mrhx-c7xc-m…** because several CopilotKit packages still pin Zod 3. Underlying need: dependency modernization and a clear security-response roadmap; #7816 only addressed declaration compatibility.
- **[#8697 — migrate fails when launched through `npm exec --package`](https://redirect.github.com/CopilotKit/CopilotKit/issues/8697)** (3 comments) — CLI/DX reliability; users with clean checkouts pinned to 1.91.0 hit a migration failure in a common launch pattern.
- **[#8899 — Render A2UI surfaces from an interrupt and resume the paused tool](https://redirect.github.com/CopilotKit/CopilotKit/issues/8899)** (new, 1 comment) — reveals how users compose CopilotKit with **Mastra + AG-UI + A2UI** and want a full human-in-the-loop cycle: pause tool → render card → resume with the answer.
- **[#8898 — Clear a single thread from InMemoryAgentRunner](https://redirect.github.com/CopilotKit/CopilotKit/issues/8898)** (new, 1 comment) — v2-runtime adopters running **without Intelligence** and self-hosting thread history need per-thread lifecycle control.

PR comment counts were unavailable in this data pull; issue threads are the discussion signal, and both new issues received same-day maintainer engagement — a positive responsiveness indicator.

## 5. Bugs & Stability

Ranked by severity; note that fix PRs exist for most high-severity items but **none are merged yet**:

| # | Severity | Bug | Fix status |
|---|----------|-----|------------|
| 1 | **High** | Runner→Intelligence messages can exceed the 10 MB WebSocket limit; the server closes the connection and the runner reconnects and resends the same oversized batch in a loop ([#8906](https://redirect.github.com/CopilotKit/CopilotKit/pull/8906)) | Fix PR open |
| 2 | **High** | Thread becomes permanently unusable after a tool call returns no result — every later message in the conversation fails ([#8896](https://redirect.github.com/CopilotKit/CopilotKit/pull/8896)) | Fix PR open (community) |
| 3 | **High** | Stopped runs drop queued events after a fixed 60-second window even while the server is still accepting them ([#8905](https://redirect.github.com/CopilotKit/CopilotKit/pull/8905)) | Fix PR open |
| 4 | **Medium-High** | `@ag-ui/langgraph` 0.0.46 reports `RUN_FINISHED` before the final state arrives when the stream closes early ([#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811)) | Bump to 0.0.49, open |
| 5 | **Medium** | `migrate` fails when launched through `npm exec --package` ([#8697](https://redirect.github.com/CopilotKit/CopilotKit/issues/8697)) | **No fix PR visible** |
| 6 | **Medium (security)** | Packages still requiring Zod 3 expose users to advisory GHSA-mrhx-c7xc-m… ([#7967](https://redirect.github.com/CopilotKit/CopilotKit/issues/7967)) | **No fix PR in today's set** |
| 7 | **Low-Medium** | Edge-case batch: unvalidated `limit` param can send `NaN` to Intelligence ([#8913](https://redirect.github.com/CopilotKit/CopilotKit/pull/8913)); NaN/negative lock durations accepted ([#8912](https://redirect.github.com/CopilotKit/CopilotKit/pull/8912), fixes #7618); `ttlMs: 0` treated as "no expiry" via truthiness check ([#8911](https://redirect.github.com/CopilotKit/CopilotKit/pull/8911), fixes #7638); `*/*` catch-all ignored inside comma-separated `accept` lists ([#8910](https://redirect.github.com/CopilotKit/CopilotKit/pull/8910)); drawer mobile breakpoint off-by-one at 768px ([#8914](https://redirect.github.com/CopilotKit/CopilotKit/pull/8914), fixes #7642) | All fix PRs open |

**Takeaway:** the highest-severity defects all sit at the runner/Intelligence boundary — batch size, thread state integrity, and stop semantics — and all have pending fixes, pointing to an imminent stability-focused release.

## 6. Feature Requests & Roadmap Signals

- **Interrupt → A2UI render → tool resume** ([#8899](https://redirect.github.com/CopilotKit/CopilotKit/issues/8899)): the strongest roadmap signal; it aligns with the AG-UI/Mastra ecosystem push and the Python A2UI auto-injection docs in [#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354). Likely a near-term candidate.
- **Per-thread lifecycle APIs in the v2 runtime** ([#8898](https://redirect.github.com/CopilotKit/CopilotKit/issues/8898)): complements the thread-robustness work in #8896; a natural fit for the same release.
- **Docs-first investment as a leading indicator:** the 7-PR docs stack (Python quickstart, Vue v2 API delegation examples in [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456), search/SEO, "Ask AI" hardening) typically precedes feature pushes — watch Python agent framework and Vue v2 surface areas.
- **Prediction for next version:** the runtime reliability trio (#8896/#8905/#8906), the edge-case hardening batch (#8910–#8914), and the `@ag-ui/langgraph` 0.0.49 bump (#8811) are the most merge-ready set; Zod 4 alignment may follow given sustained security pressure from #7967.

## 7. User Feedback Summary

- **Pain points:** the Zod 4 upgrade path has been unresolved for ~2 months ([#7967](https://redirect.github.com/CopilotKit/CopilotKit/issues/7967)) — the clearest dissatisfaction signal; CLI migration edge cases ([#8697](https://redirect.github.com/CopilotKit/CopilotKit/issues/8697)); coarse thread management for self-hosted v2 runtime users ([#8898](https://redirect.github.com/CopilotKit/CopilotKit/issues/8898)); no interrupt/resume flow for A2UI tools ([#8899](https://redirect.github.com/CopilotKit/CopilotKit/issues/8899)).
- **Use cases observed:** Next.js apps pinned to 1.91.0 (`react-core`/`react-ui`/`runtime`); Mastra + AG-UI + A2UI stacks for HITL UX; deployments running `InMemoryAgentRunner` without Intelligence while storing thread history in their own database; security-conscious deployments — the docs PRs ([#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309), [#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354)) now emphasize fail-closed `authorization_scope_resolver`, loopback binding, and `single_user=True`, signaling enterprise demand.
- **Sentiment:** reports are detailed and constructive; maintainers respond within a day. Dissatisfaction is concentrated on dependency/security upgrade paths, not core functionality.

## 8. Backlog Watch

Items aging without resolution that need maintainer attention:

- **[#7967](https://redirect.github.com/CopilotKit/CopilotKit/issues/7967)** (60 days, 6 comments, security-relevant) — needs a public timeline for Zod 4 support. *Highest priority.*
- **[#8697](https://redirect.github.com/CopilotKit/CopilotKit/issues/8697)** (16 days, 3 comments, reproduction provided) — awaiting a fix PR.
- **[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)** (43 days open) — Python quickstart setup/security fix still unmerged.
- **[#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354)** (42 days open) — Python A2UI backend auto-injection docs.
- **[#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456)** (36 days open) — Vue delegation-log docs.
- **[#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) / [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483)** (36/34 days open) — the 7-PR docs stack is the review bottleneck; the preview PR exists only because Railway won't build previews for non-`main`-based stacks.
- **[#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811)** (8 days open) — low-risk dependency bump affecting `@copilotkit/runtime` and `@copilotkit/sdk-js`; quick win.
- **Referenced-but-older issues now unblocked in PR form:** #7642, #7618, #7638 (fixes pending in #8914/#8912/#8911) — worth merging promptly to close them out.

---

*Data basis: GitHub activity snapshot for 2026-12-23 (4 issues, 33 PRs updated within 24h, 0 releases). PR comment counts were unavailable; rankings rely on issue engagement and severity assessment.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/linqinghao/agents-radar).*