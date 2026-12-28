# Generative UI Ecosystem Digest 2026-12-28

> Issues: 12 | PRs: 66 | Projects covered: 4 | Generated: 2026-12-28 05:21 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## Cross-Ecosystem Comparison

# Generative UI Ecosystem — Cross-Project Comparison Report

**Date:** 2026-12-28 · **Scope:** a2ui, OpenUI, CopilotKit, json-render · **Window:** last 24h

---

## 1. Ecosystem Overview

The generative UI ecosystem is in a synchronized **pre-release hardening phase**: all three active projects shipped zero releases in the last 24 hours, and their activity is overwhelmingly fix-focused (async race conditions, silent-failure bugs, validation strictness) rather than feature-driven. Communities are unusually spec-literate and self-sufficient — contributors are filing bugs with same-day fix PRs (a2ui, CopilotKit), running independent release-readiness audits (OpenUI), and patching protocol edge cases against specific commits on `main`. The most significant structural signal is **ecosystem convergence**: CopilotKit is building direct A2UI injection support and consolidating on the MCP Apps standard, suggesting the space is moving from proprietary pipelines toward interoperable protocols. The universal constraint is no longer contribution volume but **maintainer review/merge throughput**, which every active project independently identified as its bottleneck.

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Releases (24h) | Phase |
|---|---|---|---|---|
| **a2ui** | 2 new (both `needs-triage`, 0 comments) | 33 (30 open / 3 closed) | 0 | Post-v1.0 hardening |
| **CopilotKit** | 1 updated | 24 (22 open / 2 merged-closed) | 0 | Hardening + multi-framework docs expansion |
| **OpenUI** | 9 (7 open / 2 closed) | 9 (7 open / 2 closed) | 0 | Pre-release stabilization (Changesets PR #2078 = release gate) |
| **json-render** | 0 | 0 | 0 | Dormant in this window |

*Notes: a2ui's "2" counts new issues filed; CopilotKit's "1" counts issues touched. Engagement metrics (comments/reactions) were ~0 across all source data, so "activity" reflects PR/issue movement, not discussion volume.*

**Key ratios:** a2ui has the highest inflow (33 PRs/24h) but lowest closure rate (9%). OpenUI has the healthiest fix coverage — **6 of 7 open bugs already have fix PRs**. CopilotKit's merge backlog (22 open, including an 8-PR docs stack open ~6 weeks) is its dominant risk signal.

---

## 3. Shared Feature Directions

| Requirement | Projects | Specific Evidence |
|---|---|---|
| **Async lifecycle / staleness guards in long-lived agent↔client sessions** | All 3 | a2ui: Python RPC races — stale replies settling newer calls (#4988/#4989/#4994); OpenUI: `react-headless` cancel-during-create leaves runs unstoppable, slow loads cross threads (#2114/#2112); CopilotKit: tool-call ID reuse across turns corrupts results (#8952) |
| **Strict, silent-failure-resistant validation** | All 3 | a2ui: Express silently drops non-ASCII data paths (#5022); OpenUI: `parseFloat` accepts `"12abc"`, `"Infinity"` (#2106); CopilotKit: unanchored regex shadows state routes (#8956), name validation accepts trailing newlines (#8957) |
| **Streaming/rich markdown rendering fidelity** | All 3 | a2ui: raw Markdown visible in `Text` captions vs. Flutter/SwiftUI (#5025); OpenUI: Telegram intraword underscores misrendered as italics (#2113); CopilotKit: `completePartialMarkdown()` closes wrong code fence (#8954) |
| **Multi-renderer / multi-framework parity** | a2ui, CopilotKit | a2ui: users file spec-cited web_core vs. Flutter/SwiftUI divergences; CopilotKit: 8-PR docs stack for Vue/Angular/React Native quickstarts |
| **Agent-pipeline-native tooling** | OpenUI, CopilotKit | OpenUI: non-TTY sign-in for *local coding agents* (#2108); CopilotKit: A2UI tool injection for Python agent frameworks (`inject_a2ui_tool`, #8354), MCP Apps host consolidation (#8821) |
| **Release-process transparency** | OpenUI, a2ui | OpenUI: community audit flags no milestone mechanism (#2119); a2ui: 8-PR batch sitting `needs-triage` for 3 days |

---

## 4. Differentiation Analysis

| Dimension | a2ui | OpenUI | CopilotKit |
|---|---|---|---|
| **Core focus** | Protocol/spec-first declarative UI (Express DSL, v1.0 catalog) with formal conformance | Prompt-to-app scaffolding + headless chat primitives + channel integrations | Framework-embedded copilots with managed runtime + Python agent SDK |
| **Target users** | Teams building agent-driven UIs across heterogeneous clients (web/Flutter/SwiftUI) | App developers scaffolding AI-generated projects; Telegram bot builders; coding-agent pipelines | App developers embedding copilots into React/Vue/Angular/RN apps; LangChain/CrewAI backend teams; self-hosters |
| **Technical approach** | Multi-renderer spec compliance, UAX 31 lexer work, eval/conformance harness as quality gate | Full-stack CLI + templates, `react-headless` store, CommonMark-compliant channels | MCP Apps standardization, AG-UI protocol, managed gateway + self-hosted runtime |
| **Quality philosophy** | Spec citations in bug reports; CI guards against deprecated selectors (v0.9 EOL) | Community-driven QA sweep before release (30-PR merge audit) | Operational safety focus (fail-closed auth, loopback binding) — though the #8686 retry-loop incident shows gaps |
| **Maturity markers** | v1.0 shipped; formal deprecation cadence for v0.9 | Pending release gate; growing but unorganized queue | Most mature infrastructure (managed gateway), but heaviest backlog debt |

**json-render** cannot be assessed from this window; 24h of silence is insufficient to declare decline but warrants verification before committing to it as a dependency.

---

## 5. Community Momentum & Maturity

**Ranked by momentum:**

1. **CopilotKit** — highest absolute activity (24 PRs) and broadest contributor base (6+ new contributors shipping scoped fixes), with the most sophisticated ecosystem (managed gateway, MCP, Python SDK). However, it has the **worst throughput ratio**: 22 open PRs, an 8-PR docs stack serialized for ~6 weeks, and a quantified-impact fix (#8686, 112k refused handshakes/day) unmerged for ~3 weeks.
2. **a2ui** — strongest *protocol literacy*: issues quote the v1.0 catalog verbatim, contributors self-serve fixes same-day (#5025→#5026). High inflow (33 PRs) with emerging contributor-fatigue risk (OmShiv's coherent 8-PR batch untriaged for 3 days).
3. **OpenUI** — highest *efficiency per unit of activity*: the sailorworks wave (4 bugs + 4 matching PRs in one day) and synergiator's independent release audit show a community self-organizing QA. Best triage responsiveness (spam closed within ~1 day). Smallest but most release-ready.
4. **json-render** — no observable community activity in this window.

**Maturity pattern:** a2ui is furthest along the formalization curve (v1.0 spec, conformance harness, deprecation guards); CopilotKit has the deepest infrastructure but the most process debt; OpenUI is earlier-stage with the healthiest contributor-to-maintainer trust loop.

---

## 6. Trend Signals

1. **Protocol interop over proprietary pipelines.** CopilotKit's MCP Apps consolidation (#8821) and A2UI injection support (#8354) — combined with a2ui's conformance-harness investment — indicate the ecosystem is converging on standard protocols (MCP, A2UI, AG-UI). Developers should prefer projects that implement these over those with closed chat→UI formats.
2. **Silent failures are the dominant bug class.** a2ui's silently dropped assignments, OpenUI's silently bypassed validation, and CopilotKit's silently looping runtime (112k handshakes/day × 2 months) share a signature: the system "works" while corrupting state. Evaluation criteria for any generative UI stack should weight explicit failure modes and observability.
3. **Agents are becoming first-class users, not just use cases.** OpenUI ships non-TTY sign-in for local coding agents; a2ui builds agent-trace evaluation infrastructure; CopilotKit injects UI tools into Python agent frameworks. Tooling that assumes a human at the keyboard is being actively replaced.
4. **Communities are substituting for maintainer capacity — unsustainably.** OpenUI's 30-PR audit and the report-and-fix waves (sailorworks, tony-aikit, jukebox) are high-value but fragile; all three projects flag review latency as their constraint. Expect process tooling (milestones, release dashboards, batch-review practices) to become a competitive differentiator.
5. **Hardening precedes the next wave of releases.** Zero releases across the ecosystem, with pending release gates (OpenUI's #2078, CopilotKit's #8821) and fix backlogs. Likely near-term outcomes: OpenUI ships a patch-hardening release first; CopilotKit's next release is shaped by the breaking MCP refactor; a2ui ships Express i18n + markdown parity fixes.

**Developer takeaways:**
- **Adopters:** factor merge-latency risk into dependency decisions — a fix existing as a PR ≠ a fix you can deploy (e.g., CopilotKit #8686's 3-week residence has ongoing real-world cost).
- **Contributors:** the highest-reward pattern right now is issue + fix PR + spec citation; all three projects retain these contributors well.
- **Architects:** watch MCP Apps and A2UI as the emerging interop layer; CopilotKit's adoption of A2UI is the strongest cross-project validation signal in this dataset.
- **Risk check:** verify json-render's status independently before relying on it — one dormant day is a flag, not a verdict.

---

*Data caveats: comment/reaction metrics were largely zero or unavailable in source digests; assessments rely on PR/issue movement, labels, timestamps, and thematic clustering. json-render findings are limited to a 24h window.*

---

## Per-Project Reports

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui Project Digest — 2026-12-28

**Repo:** [github.com/a2ui-project/a2ui](https://github.com/a2ui-project/a2ui)

---

## 1. Today's Overview

a2ui shows **healthy, sustained development activity** heading into year-end: 33 PRs touched in the last 24 hours (30 open, 3 closed) against just 2 new issues, indicating a fix-heavy, stabilization-focused phase consistent with post-v1.0 hardening. No release was cut today. The work clusters around three themes: **cross-renderer parity** (web_core vs. Flutter vs. SwiftUI), **Express DSL correctness**, and **Python SDK/eval-harness robustness**. One caution flag: with 30 PRs open and both of yesterday's issues still sitting in `needs-triage` with zero comments, **review and triage throughput — not contribution volume — is the current bottleneck**.

---

## 2. Releases

No new releases in the last 24 hours. Nothing to report.

---

## 3. Project Progress

**3 PRs closed today** ([PR #4971](https://redirect.github.com/a2ui-project/a2ui/pull/4971), [PR #4974](https://redirect.github.com/a2ui-project/a2ui/pull/4974), [PR #4397](https://redirect.github.com/a2ui-project/a2ui/pull/4397)):

- **[PR #4397](https://redirect.github.com/a2ui-project/a2ui/pull/4397) — fix(web_core): bound number/currency formatter caches** — The standout closure. This memory-leak fix (unbounded `numberFormatCache`/`currencyFormatCache` in `basic_functions.ts`, tracking issue #2298) had been open since **Nov 24 (~34 days)** before landing today. A meaningful stability win for long-running web sessions.
- **[PR #4974](https://redirect.github.com/a2ui-project/a2ui/pull/4974) & [PR #4971](https://redirect.github.com/a2ui-project/a2ui/pull/4971)** — Dependabot bumps closed, evidently superseded by fresher stacked bumps: [#5029](https://redirect.github.com/a2ui-project/a2ui/pull/5029) (npm-security group: `hono` 4.12.25→4.13.26, `@opennextjs/cloudflare`, etc.) and [#5028](https://redirect.github.com/a2ui-project/a2ui/pull/5028) (zod across 10 directories).

**Notable in-flight progress:**
- [#5026](https://redirect.github.com/a2ui-project/a2ui/pull/5026) fixes [#5025](https://redirect.github.com/a2ui-project/a2ui/issues/5025) — inline Markdown in web_core `Text` captions.
- [#5027](https://redirect.github.com/a2ui-project/a2ui/pull/5027) — accept the documented `version="v1.0"` in A2UI Express.
- A coordinated **8-PR fix series from contributor OmShiv** ([#4984](https://redirect.github.com/a2ui-project/a2ui/pull/4984)–[#4995](https://redirect.github.com/a2ui-project/a2ui/pull/4995)) spanning python/core, python/agent, eval, conformance, and SwiftUI.

---

## 4. Community Hot Topics

*Note: comment/reaction counts are 0 or undefined across all items today, so "hot" is assessed by update recency and thematic clustering rather than engagement metrics.*

| Item | Why it's hot |
|---|---|
| [PR #4976 — docs(react): fix the v1.0 custom component example](https://redirect.github.com/a2ui-project/a2ui/pull/4976) | Created 12-24, **updated today**, marked `needs review`. The README's custom-component example doesn't compile when copied — a direct onboarding blocker for the React renderer, the likely highest-traffic entry point. |
| [PR #4397 — web_core formatter cache bounds](https://redirect.github.com/a2ui-project/a2ui/pull/4397) | The longest-lived item closed today (~34 days); signals community appetite for core-SDK memory fixes. |
| [PR #5029 — npm-security group bump](https://redirect.github.com/a2ui-project/a2ui/pull/5029) | Automated, but touches security-sensitive deps (`hono`, OpenNext/Cloudflare runtime) — worth prioritized review. |
| OmShiv's fix series ([#4988](https://redirect.github.com/a2ui-project/a2ui/pull/4988), [#4989](https://redirect.github.com/a2ui-project/a2ui/pull/4989), [#4994](https://redirect.github.com/a2ui-project/a2ui/pull/4994)) | A cluster of Python RPC **async-lifecycle race fixes** (stale replies settling newer calls, late callbacks removing live calls, swallowed renderer errors) — reveals real-world usage of long-lived agent↔renderer sessions. |

**Underlying needs analysis:** The community is exercising a2ui in *production-shaped* ways — persistent sessions, async RPC, i18n data keys, and multi-renderer deployments. Demand centers on **spec fidelity across renderers** and **protocol-level reliability**, not new UI features.

---

## 5. Bugs & Stability

Ranked by severity:

| # | Severity | Bug | Fix PR? |
|---|---|---|---|
| 1 | **High** | [#5022](https://redirect.github.com/a2ui-project/a2ui/issues/5022) — Express **silently drops data-path assignments** whose keys contain non-ASCII (UAX 31) letters. The `PATH` token in `Express.g4` remained ASCII-only after #3394 widened variable names. This is a **silent data-loss class bug** affecting internationalized identifiers. | ❌ None yet |
| 2 | **Medium** | [#5025](https://redirect.github.com/a2ui-project/a2ui/issues/5025) — web_core renders `caption` Text with raw Markdown syntax visible, violating the v1.0 basic catalog spec and diverging from Flutter/SwiftUI behavior. | ✅ [#5026](https://redirect.github.com/a2ui-project/a2ui/pull/5026) (same-day, by the reporter) |
| 3 | **Medium** | [#5027](https://redirect.github.com/a2ui-project/a2ui/pull/5027) (filed as PR) — `ExpressFormat(version="v1.0")` per docstrings fails with an opaque "39 validation errors"; wire value is `1.0`. API-contract inconsistency. | ✅ [#5027](https://redirect.github.com/a2ui-project/a2ui/pull/5027) |
| 4 | **Medium-Low** | [#4985](https://redirect.github.com/a2ui-project/a2ui/pull/4985) — Python `1 == True` equality causes stale data bindings when a number changes to a boolean (bound text keeps showing `1`). | ✅ [#4985](https://redirect.github.com/a2ui-project/a2ui/pull/4985) |
| 5 | **Low** | [#4984](https://redirect.github.com/a2ui-project/a2ui/pull/4984) — SwiftUI named icons starting with "m" (`mail`, `menu`, …) parsed as SVG move commands → blank icons (fixes [#4979](https://redirect.github.com/a2ui-project/a2ui/issues/4979)). | ✅ [#4984](https://redirect.github.com/a2ui-project/a2ui/pull/4984) |
| 6 | **Low (DX)** | [#4976](https://redirect.github.com/a2ui-project/a2ui/pull/4976) — v1.0 React custom-component docs example does not compile. | ✅ [#4976](https://redirect.github.com/a2ui-project/a2ui/pull/4976) itself |

**Stability read:** No crashes/regressions from today's own changes were reported. Issue #5022 is the only bug currently **without** a proposed fix and deserves priority triage given its silent-failure nature.

---

## 6. Feature Requests & Roadmap Signals

No explicit feature requests were filed today, but the engineering activity reveals a clear roadmap shape:

- **Macros as a first-class feature** — [PR #4981](https://redirect.github.com/a2ui-project/a2ui/pull/4981) adds a glossary term and rewrites the [Using Macros guide](https://a2ui.org/guides/macros/) (advancing [#4595](https://redirect.github.com/a2ui-project/a2ui/issues/4595)). Documentation investment of this depth typically precedes a headline feature push.
- **Internationalized Express identifiers** — the #3394 → [#5022](https://redirect.github.com/a2ui-project/a2ui/issues/5022) lineage points to a near-term lexer fix; predict full UAX 31 support in the `PATH` token in the next patch.
- **v0.9 end-of-life hardening** — [PR #4949](https://redirect.github.com/a2ui-project/a2ui/pull/4949) adds a CI guard against new `<a2ui-v09-surface>` references, signaling a formal deprecation/removal milestone for the v0.9 surface format.
- **Agent-evaluation infrastructure** — four eval-related fixes ([#4992](https://redirect.github.com/a2ui-project/a2ui/pull/4992) judge-verdict validation, [#4993](https://redirect.github.com/a2ui-project/a2ui/pull/4993) ADK trace import, [#4995](https://redirect.github.com/a2ui-project/a2ui/pull/4995) binding-check correctness, [#4991](https://redirect.github.com/a2ui-project/a2ui/pull/4991) conformance nesting detection) indicate the team is maturing the eval/conformance harness — likely groundwork for a quality-benchmarked v1.x release.

**Prediction for next version:** Express lexer i18n fix, Markdown parity in web_core, macro documentation finalized, and continued v0.9 deprecation groundwork.

---

## 7. User Feedback Summary

**Pain points (from issues/PRs today):**
1. **Renderer inconsistency is the top frustration** — users explicitly compare web_core behavior against Flutter and SwiftUI and file spec-cited violations (#5025). Multi-renderer parity is the core promise being tested.
2. **Silent DSL failures** — Express dropping assignments (#5022) and misleading validation output ("39 validation errors" for a version-string mismatch, #5027) erode trust in the authoring layer.
3. **Onboarding friction** — a non-compiling README example (#4976) directly blocks new React integrators.

**Use cases observed:** agent-driven UIs with dynamic captions/data bindings, heterogeneous data keys (including i18n), long-lived async agent↔renderer sessions in Python, custom React components, and CI-based evaluation of agent traces.

**Sentiment:** Strongly positive on engagement quality. The community is spec-literate — issues quote the v1.0 catalog verbatim — and **self-serves fixes**: jukebox filed [#5025](https://redirect.github.com/a2ui-project/a2ui/issues/5025) and opened its fix ([#5026](https://redirect.github.com/a2ui-project/a2ui/pull/5026)) the same day. Dissatisfaction is concentrated not in the technology but in **review latency**: contributors' work sits in `needs-triage`/`needs review` for days.

---

## 8. Backlog Watch

Items needing maintainer attention, ordered by urgency:

1. **[#5022](https://redirect.github.com/a2ui-project/a2ui/issues/5022)** — silent data-loss bug in Express, open 1 day, `needs-triage`, 0 comments, **no fix PR**. Highest priority triage target.
2. **OmShiv's 8-PR batch** ([#4984](https://redirect.github.com/a2ui-project/a2ui/pull/4984), [#4985](https://redirect.github.com/a2ui-project/a2ui/pull/4985), [#4988](https://redirect.github.com/a2ui-project/a2ui/pull/4988), [#4989](https://redirect.github.com/a2ui-project/a2ui/pull/4989), [#4990](https://redirect.github.com/a2ui-project/a2ui/pull/4990), [#4991](https://redirect.github.com/a2ui-project/a2ui/pull/4991), [#4992](https://redirect.github.com/a2ui-project/a2ui/pull/4992), [#4993](https://redirect.github.com/a2ui-project/a2ui/pull/4993), [#4994](https://redirect.github.com/a2ui-project/a2ui/pull/4994), [#4995](https://redirect.github.com/a2ui-project/a2ui/pull/4995)) — opened 12-25, all still `needs-triage` after 3 days. A high-quality, coherent contribution at risk of contributor fatigue; recommend a batched review.
3. **[#4949](https://redirect.github.com/a2ui-project/a2ui/pull/4949)** — CI guard against v0.9 selector regressions, open since 12-22 (6 days), unmerged. Cheap to review, prevents future re-introduction of deprecated selectors.
4. **[#4981](https://redirect.github.com/a2ui-project/a2ui/pull/4981)** — macros documentation overhaul, open since 12-24, contributes to long-standing issue [#4595](https://redirect.github.com/a2ui-project/a2ui/issues/4595).
5. **[#4976](https://redirect.github.com/a2ui-project/a2ui/pull/4976)** — explicitly marked `needs review` and updated today; a user-visible docs fix awaiting action.

**Positive note:** [#4397](https://redirect.github.com/a2ui-project/a2ui/pull/4397) demonstrates the long-tail does land — but its ~34-day residence also confirms that maintainer review capacity, not contribution flow, is the constraint to address in the new year.

---

*Digest generated from 24-hour GitHub activity data (2026-12-27 → 2026-12-28). Engagement metrics (comments/reactions) were largely zero/undefined in the source data; activity assessment relies on update timestamps, labels, and thematic clustering.*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI Project Digest — 2026-12-28

**Repo:** [thesysdev/openui](https://github.com/thesysdev/openui) · **Window:** last 24h · Issues: 9 (7 open / 2 closed) · PRs: 9 (7 open / 2 closed) · Releases: 0

---

## 1. Today's Overview

OpenUI saw moderate but highly focused activity: 9 issues and 9 PRs moved in the last 24 hours, with zero new releases. The dominant signal is a coordinated "report-and-fix" wave from contributor **sailorworks**, who filed 4 bugs and opened 4 matching fix PRs on 2026-12-27 targeting race conditions in `react-headless` and formatting in the Telegram channels package. Separately, community member synergiator published a release-readiness audit ([#2119](https://redirect.github.com/thesysdev/openui/issues/2119)) showing **30 open PRs merge cleanly on main**, while the Changesets release PR ([#2078](https://redirect.github.com/thesysdev/openui/pull/2078)) sits unmerged. Maintainer triage is functioning well (2 spam/invalid issues closed within ~1 day), but **review throughput — not contribution volume — is now the project's bottleneck**.

## 2. Releases

No new releases in the last 24 hours. Note: the pending Changesets version-packages PR ([#2078](https://redirect.github.com/thesysdev/openui/pull/2078), open since 12-24) will auto-publish accumulated `@openuidev/*` changes to npm once merged — it is the de facto release gate.

## 3. Project Progress

**Closed PRs (2):**
- [#2103](https://redirect.github.com/thesysdev/openui/pull/2103) — `feat(cli)`: create projects without GitHub/git installed, plus sign-in and Ctrl+C reporting fixes (AbhinRustagi; closed 12-28; merge disposition not distinguishable in available data).
- [#2108](https://redirect.github.com/thesysdev/openui/pull/2108) — `fix(cli)`: allow local sign-in without a TTY and offer a fresh link on timeout, aimed at local coding agents (zahlekhan; closed 12-27).

**Open fix PRs awaiting review (5):** #2115–#2118 (sailorworks) and #2110 (qq2514568380) — together they close 5 of the 7 currently open bugs (see §5).

**Automation/maintenance updated today:** [#2063](https://redirect.github.com/thesysdev/openui/pull/2063) (bot: refresh CLI templates, overlays, examples + lockfiles) and [#2078](https://redirect.github.com/thesysdev/openui/pull/2078) (bot: version packages).

## 4. Community Hot Topics

Reaction counts are 0 across all items; engagement is comment-driven:

- [#2119 — Release-readiness snapshot: 30 open PRs merge cleanly on main](https://redirect.github.com/thesysdev/openui/issues/2119) (2 comments) — A community member independently verified that 30 non-draft, mergeable PRs pass the `build` check, explicitly noting **no milestone mechanism exists**. Underlying need: transparency and process around release cadence; an implicit ask for maintainer triage of a growing queue.
- [#2084 — [intelligent-ui] `@Each` inside `Svg` renders shapes in separate 160px drawings](https://redirect.github.com/thesysdev/openui/issues/2084) (2 comments, open since 12-25) — Active back-and-forth debugging a rendering-coordinate bug; no fix PR yet.
- [#2106 — lang-core validators accept trailing junk via `parseFloat`](https://redirect.github.com/thesysdev/openui/issues/2106) (2 comments) — Rapid community response: fix PR [#2110](https://redirect.github.com/thesysdev/openui/pull/2110) opened within a day.

**Analysis:** The hottest threads converge on one theme — *correctness hardening before the next release*. The community is effectively self-organizing QA ahead of the pending version bump.

## 5. Bugs & Stability

Ranked by severity; **6 of 7 open issues already have fix PRs**, none merged yet:

| # | Issue | Severity | Fix PR | Status |
|---|---|---|---|---|
| 1 | [#2114](https://redirect.github.com/thesysdev/openui/issues/2114) react-headless: cancelling the first message during thread creation hijacks selection and leaves the next run **unstoppable** | **High** — core Stop/cancel flow breaks; store state corruption | [#2118](https://redirect.github.com/thesysdev/openui/pull/2118) | Open, unreviewed |
| 2 | [#2112](https://redirect.github.com/thesysdev/openui/issues/2112) react-headless: slow `getMessages` overwrites a different selected thread | **High** — cross-thread data bleed (wrong conversation shown) | [#2116](https://redirect.github.com/thesysdev/openui/pull/2116) | Open, unreviewed |
| 3 | [#2106](https://redirect.github.com/thesysdev/openui/issues/2106) lang-core: numeric/min/max accept `"12abc"`, `"1e"`, `"Infinity"` via `parseFloat` | **Medium** — silent validation bypass, data-integrity risk | [#2110](https://redirect.github.com/thesysdev/openui/pull/2110) | Open, unreviewed |
| 4 | [#2111](https://redirect.github.com/thesysdev/openui/issues/2111) react-headless: `restStorage` doesn't URL-encode cursor/thread ids | **Medium** — requests with `+`, `&`, `/` in ids reach the server altered | [#2115](https://redirect.github.com/thesysdev/openui/pull/2115) | Open, unreviewed |
| 5 | [#2084](https://redirect.github.com/thesysdev/openui/issues/2084) intelligent-ui: `@Each` inside `Svg` breaks shared coordinate system, pushes layout down | **Medium** — visual/layout correctness | — | **No fix PR yet** |
| 6 | [#2113](https://redirect.github.com/thesysdev/openui/issues/2113) channels/Telegram: intraword underscores (`MAX_RETRIES`, `first_name`) rendered as italics | **Low** — formatting correctness vs. CommonMark | [#2117](https://redirect.github.com/thesysdev/openui/pull/2117) | Open, unreviewed |

The #2114/#2112 pair suggests a systemic gap: `createChatStore` lacks cancellation/staleness guards around async operations — worth a maintainer-level design review rather than piecemeal patches.

## 6. Feature Requests & Roadmap Signals

No formal feature-request issues today, but clear signals:

- **Release-process tooling:** [#2119](https://redirect.github.com/thesysdev/openui/issues/2119) highlights the absence of milestones/release tracking — a lightweight roadmap board or release checklist is a plausible next step.
- **Offline/resilient onboarding:** closed PR [#2103](https://redirect.github.com/thesysdev/openui/pull/2103) (`openui create` without GitHub/git) addresses a real friction point; watch whether it re-lands after review.
- **Agentic workflows:** [#2108](https://redirect.github.com/thesysdev/openui/pull/2108) targets non-TTY sign-in for *local coding agents* — evidence OpenUI is being embedded into agent pipelines.

**Prediction for next release:** the Changesets batch in [#2078](https://redirect.github.com/thesysdev/openui/pull/2078) most likely ships the react-headless race-condition fixes (#2115–#2118), strict numeric validation (#2110), the Telegram richText fix (#2117), and the template/dependency refresh (#2063) — i.e., a patch/minor hardening release rather than new features.

## 7. User Feedback Summary

- **Headless chat integrators (sailorworks):** hitting async lifecycle bugs (cancel-during-create, slow loads, unencoded params) strongly suggests production-grade use of `react-headless`. Dissatisfaction with store robustness, but expressed constructively — same-day bug reports *with* patches.
- **Telegram bot builders:** the channels package is in active use; expectations now include CommonMark-compliant text rendering (#2113).
- **Validation consumers:** strict parsing demanded in `lang-core` (#2106) — users treat it as trust-boundary code, not lenient convenience.
- **CLI users / coding agents:** GitHub connectivity and TTY-bound sign-in block onboarding (#2103, #2108) — the first-run experience is the pain point, not core generation.
- **Noise level:** two template-spam issues ([#2094](https://redirect.github.com/thesysdev/openui/issues/2094), [#2109](https://redirect.github.com/thesysdev/openui/issues/2109)) were closed as invalid within a day — triage responsiveness is a satisfaction positive.

## 8. Backlog Watch

Items needing maintainer attention, oldest first:

1. [#2063](https://redirect.github.com/thesysdev/openui/pull/2063) — templates/examples refresh, open **6 days** (bot PR, verified credential-free). Safe merge candidate.
2. [#2078](https://redirect.github.com/thesysdev/openui/pull/2078) — Changesets version-packages PR, open **4 days**. Every day unmerged delays the release users are clearly waiting for.
3. [#2084](https://redirect.github.com/thesysdev/openui/issues/2084) — intelligent-ui Svg bug, open **3 days** with discussion but **no fix PR** — the only open bug without a patch; needs an owner.
4. [#2119](https://redirect.github.com/thesysdev/openui/issues/2119) — release-readiness snapshot awaiting maintainer response; ignoring a free 30-PR audit wastes community effort.
5. [#2115](https://redirect.github.com/thesysdev/openui/pull/2115)–[#2118](https://redirect.github.com/thesysdev/openui/pull/2118) — fresh (<24h) but unreviewed; sailorworks's high-quality report+fix pattern is exactly the contributor behavior worth retaining with fast review.

**Health verdict:** A well-triaged, community-energized project in a pre-release stabilization phase. The single risk to watch is review latency: fixes and audits are arriving faster than they are being merged, and the pending release PR is the pressure valve.

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit Project Digest — 2026-12-28

**Data window:** last 24 hours · Issues updated: 1 · PRs updated: 24 (22 open, 2 merged/closed) · New releases: 0

---

## 1. Today's Overview

CopilotKit shows a **high-inflow, low-throughput day**: 24 PRs were updated in the last 24 hours, but only 2 were merged/closed and no release was cut. Activity is concentrated on the code-fix side, with **7 new bug-fix PRs arriving from community contributors on Dec 27–28 alone** (#8947, #8949, #8952, #8953, #8955, #8956, #8957), targeting streaming markdown, Python SDK protocol edge cases, and frontend tool handling. Only 1 issue was touched (#8954), which already has a fix PR from the reporter. The project is clearly in a **hardening + multi-framework docs expansion phase**, while a pending breaking refactor (#8821) awaits merge ahead of any next release. Overall health signal: **strong community engagement and fast issue→fix turnaround, but merge backlog is growing** (22 open PRs).

---

## 2. Releases

**No new releases in the last 24 hours.** However, [#8821 — refactor(core)!: move the shared MCP Apps host into core](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821) (updated today) is a **breaking-change PR** that will shape the next release:

- Removes the standalone MCP Apps renderer package from the workspace and release config; React, Vue, and Angular will share one host integration built on `@modelcontextprotocol/ext-apps`.
- **Anticipated migration note:** consumers of the standalone renderer package will need to switch to the core-provided MCP Apps host once it lands.

---

## 3. Project Progress

**Merged/closed in last 24h: 2 PRs** (per overview data). Only one is visible in the ranked list:

- ✅ [#8777 — fix(shared, react-native): honour a `*/*` entry inside a comma-separated accept list](https://redirect.github.com/CopilotKit/CopilotKit/pull/8777) (CLOSED, Dec 27) — attachments pickers like `"image/*,*/*"` now accept any file instead of rejecting non-images with `invalid-type`. (The second closed/merged PR does not appear in the top-20 list, likely with zero comments.)

**Work advancing today (still open):**

- **Core streaming correctness:** [#8955](https://redirect.github.com/CopilotKit/CopilotKit/pull/8955) proposes closing the correct open code fence in `completePartialMarkdown()`.
- **MCP architecture:** [#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821) — framework-agnostic MCP Apps host consolidation, updated today.
- **Generative UI:** [#8924](https://redirect.github.com/CopilotKit/CopilotKit/pull/8924) fixes rendering for direct `agent.runAgent()` runs (addresses #8129's root cause on `main`).
- **Docs stack (8 PRs, all touched today):** [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486), [#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354), [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309), [#8382](https://redirect.github.com/CopilotKit/CopilotKit/pull/8382), [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432), [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456), [#8543](https://redirect.github.com/CopilotKit/CopilotKit/pull/8543), [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) — per-framework quickstarts, search ranking, A2UI injection, Python quickstart security.

---

## 4. Community Hot Topics

*Note: PR comment counts were unavailable (`undefined`) in this dataset, so prominence is inferred from recency, linkage, and issue engagement.*

- **[#8954 — 🐛 completePartialMarkdown closes an open code fence with the first fence marker](https://redirect.github.com/CopilotKit/CopilotKit/issues/8954)** — the only issue updated today, with 1 comment. Notably, the reporter (tony-aikit) filed the issue on Dec 27 **and submitted the fix PR (#8955) within a day**, testing against a specific commit on `main` — a sophisticated user turning a rendering edge case into an immediate contribution.
- **[#8686 — fix(runtime): run without Intelligence on a malformed key and stop retrying refused handshakes](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686)** — the most striking operational report: a self-hosted runtime hammered the managed gateway `wss://realtime.intelligence.copilotkit.ai` **~112,000 times/day for two months**, every handshake refused with 403, because a placeholder key `ck_dummy_*` wasn't recognized. **Underlying need:** self-hosters need fail-safe local behavior, clearer key validation, and no silent retry loops against managed infrastructure.
- **[#8483 — docs preview of the full docs stack (do not merge)](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483)** — an explicit infrastructure workaround ("Railway only spins up previews for PRs based on `main`") reveals a real workflow pain: CI/preview tooling doesn't support stacked PRs, slowing down an 8-PR docs series.
- **[#8952 — fix(sdk-python): pair tool results across turns that reuse IDs](https://redirect.github.com/CopilotKit/CopilotKit/pull/8952)** — reflects real provider behavior (reusing `call_0` IDs across weather/traffic calls) that SDK history-indexing assumed away.

**Underlying themes:** streaming fidelity, protocol edge-case robustness in Python SDKs, operational safety for self-hosting, and multi-framework docs parity.

---

## 5. Bugs & Stability

Ranked by severity (all fix PRs currently open unless noted):

| Severity | Bug | Status |
|---|---|---|
| 🔴 **High** | Self-hosted runtime retries refused gateway handshakes ~112k/day for 2 months on a malformed key ([#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686)) | Fix PR open (Dec 7), **unmerged** — ongoing infra cost + rate-limit risk |
| 🟠 **Medium** | `completePartialMarkdown()` closes the wrong code fence when a message mixes closed ``` and open `~~~` blocks — corrupts streamed chat rendering ([Issue #8954](https://redirect.github.com/CopilotKit/CopilotKit/issues/8954)) | Fix PR [#8955](https://redirect.github.com/CopilotKit/CopilotKit/pull/8955) open, by reporter |
| 🟠 **Medium** | Frontend tool calls silently dropped when an agent requests the same browser action twice in one reply (sdk-js + sdk-python) ([#8949](https://redirect.github.com/CopilotKit/CopilotKit/pull/8949)) | Fix PR open |
| 🟠 **Medium** | Python SDK (LangChain/CrewAI) shows duplicate tool results and loses others when providers reuse tool-call IDs across turns ([#8952](https://redirect.github.com/CopilotKit/CopilotKit/pull/8952)) | Fix PR open |
| 🟠 **Medium** | v2 Python SDK execute route **shadows** `agent/<name>/state` due to an unanchored regex ([#8956](https://redirect.github.com/CopilotKit/CopilotKit/pull/8956)) | Fix PR open |
| 🟠 **Medium** | Generative UI doesn't render for direct `agent.runAgent()` runs (works via `CopilotChat`) ([#8924](https://redirect.github.com/CopilotKit/CopilotKit/pull/8924)) | Fix PR open |
| 🟠 **Medium** | Channels/Intelligence: managed-asset refs misaligned with hydrated media when mixed with non-media or failed attachments ([#8953](https://redirect.github.com/CopilotKit/CopilotKit/pull/8953)) | Fix PR open |
| 🟡 **Low** | Python `Action`/`Agent` name validation accepts trailing newlines (`re.match` `$` anchor quirk) ([#8957](https://redirect.github.com/CopilotKit/CopilotKit/pull/8957)) | Fix PR open |
| 🟡 **Low** | Vue: frontend tool duplicated or leaked when its agent changes ([#8947](https://redirect.github.com/CopilotKit/CopilotKit/pull/8947)) | Fix PR open |
| ✅ **Resolved** | React Native `*/*` inside comma-separated accept list rejected valid files ([#8777](https://redirect.github.com/CopilotKit/CopilotKit/pull/8777)) | **CLOSED Dec 27** |

**Stability read:** no crashes/regressions in core runtime reported today; the bug cluster is protocol-edge-case and rendering quality, and — encouragingly — **every open bug has an associated fix PR**.

---

## 6. Feature Requests & Roadmap Signals

No standalone feature-request issues today; signals come from PR direction:

1. **MCP Apps as a first-class, framework-agnostic core capability** ([#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821), breaking) — the strongest release signal. Predict: lands in the next minor/major as the headline change, with a package-removal migration path.
2. **A2UI server-side tool injection for Python agent frameworks** ([#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354)) — `agent-framework-ag-ui[a2ui]` install, `inject_a2ui_tool` opt-in, documented auth boundaries for shared deployments.
3. **Multi-framework parity** ([#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) — Vue, Angular, React Native, SPA quickstarts; [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) — Vue subagent delegation log; [#8543](https://redirect.github.com/CopilotKit/CopilotKit/pull/8543) — RN + Mastra state rendering) — signals Vue/Angular/RN are moving toward first-class documented status.
4. **Inbound channels maturing** ([#8953](https://redirect.github.com/CopilotKit/CopilotKit/pull/8953)) — mixed media/non-media attachment handling suggests channel integrations are approaching production-grade.

**Prediction for next version:** core code-fence fix (#8955), the Python SDK trio (#8952/#8956/#8957), frontend tool-call fixes (#8947/#8949), generative UI fix (#8924), runtime fail-safe (#8686), plus the MCP Apps core refactor — most are small, mergeable fixes that would bundle naturally.

---

## 7. User Feedback Summary

**Pain points (from real reports):**
- **Self-hosting friction:** the #8686 reporter spent two months with a broken-key runtime silently retrying 112k handshakes/day — users need explicit malformed-key detection, local-only modes, and quieter failure behavior.
- **Python SDK protocol assumptions:** providers reusing tool-call IDs ([#8952](https://redirect.github.com/CopilotKit/CopilotKit/pull/8952)), route shadowing ([#8956](https://redirect.github.com/CopilotKit/CopilotKit/pull/8956)), and name-validation quirks ([#8957](https://redirect.github.com/CopilotKit/CopilotKit/pull/8957)) show LangChain/CrewAI/FastAPI users hitting real-world edge cases the SDK hadn't covered.
- **Streaming rendering quality:** #8954 shows even minor markdown glitches in streamed output get noticed and fixed by engaged users.
- **Non-React docs gaps:** an 8-PR maintainer-led docs stack implies Vue/Angular/RN users have been underserved relative to React.

**Positive signals:**
- **Fast turnaround:** issue #8954 → fix PR #8955 in under 24h, by the reporter.
- **Healthy contributor culture:** fresh contributors (bdprk, Zlongyang, abhiramshaji-cyber, passionworkeer, clean99, tony-aikit) shipping well-scoped fixes with courteous descriptions ("Thank you for the careful handling… it made the problem easy to trace").
- Maintainer investment in deployment correctness (fail-closed authorization resolvers, loopback binding, `single_user=True` in [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)) addresses security-sensitive local-vs-shared use cases proactively.

---

## 8. Backlog Watch

Items needing maintainer attention, ordered by staleness × importance:

1. **The 8-PR docs stack, open since mid-November (~6 weeks):** [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) (Nov 10), [#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354) (Nov 11), [#8382](https://redirect.github.com/CopilotKit/CopilotKit/pull/8382) (Nov 12), [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) (Nov 17), [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) (Nov 17), [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) (Nov 19, preview-only), [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) (Nov 19), [#8543](https://redirect.github.com/CopilotKit/CopilotKit/pull/8543) (Nov 23). All were updated today but remain unmerged; the stack is serialized (bottom = [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)), so one review unblocks the entire chain. All currently lack preview builds due to the Railway limitation.
2. **[#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686)** (Dec 7, ~3 weeks) — quantified production impact (112k refused handshakes/day) makes this the highest-value unmerged fix; every day unmerged is real wasted traffic for self-hosters.
3. **[#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821)** (Dec 15) — breaking core refactor needs deliberate review before the next release cycle starts; long delays risk conflicts as other core PRs (#8955, #8924) land.
4. **Issue [#8954](https://redirect.github.com/CopilotKit/CopilotKit/issues/8954)** — minor, but its fix PR ([#8955](https://redirect.github.com/CopilotKit/CopilotKit/pull/8955)) is ready; merging both promptly rewards the issue→PR contribution pattern.

**Bottom line:** the community is doing its part — the bottleneck is review/merge throughput on maintainer-side stacks and the high-impact runtime fix.

---

*Data caveats: PR comment counts were not available in this dataset; "hot topic" ranking relies on linkage, recency, and issue engagement. One of the two merged/closed PRs is not visible in the top-20 list provided.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/linqinghao/agents-radar).*