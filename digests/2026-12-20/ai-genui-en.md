# Generative UI Ecosystem Digest 2026-12-20

> Issues: 6 | PRs: 47 | Projects covered: 4 | Generated: 2026-12-20 04:10 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report — Generative UI Ecosystem
**Data window: 24h ending 2026-12-20 · Projects: a2ui, OpenUI, json-render, CopilotKit**

---

## 1. Ecosystem Overview

The generative UI space currently shows three actively shipping projects and one dormant repo (json-render). All three active projects are in **consolidation and hardening phases rather than feature-expansion phases**: a2ui is mid-transition to v1.0, CopilotKit is stabilizing ahead of 2.0.0, and OpenUI is running a pre-release hardening sweep of its streaming parser alongside its "dashboards" flagship push. Today's engineering output is dominated by correctness and robustness work — locale/timezone bugs, parser crash-proofing, realtime reconnection, security hardening — not new surface area. Notably, comment/reaction metrics are flat across all three repos, meaning momentum is currently maintainer/PR-driven rather than discussion-driven, with a2ui the sole project receiving external user bug reports today.

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Release Status |
|---|---|---|---|
| **a2ui** | 5 active (all open, 0 closed) | 8 active (7 open, 1 merged) | 0 releases |
| **OpenUI** | 1 updated (0 comments/reactions) | 20 active (14 open, 6 merged) | 3 patch releases: server 0.9.4, react-ui/headless 0.20.7 |
| **json-render** | 0 | 0 | 0 releases — no activity |
| **CopilotKit** | 0 (tracker fully quiet) | 19 active (10 open, 9 merged) | 2 patch releases: v1.93.1 (realtime fix), channels v0.13.1 (security GHSA) |

**Takeaway:** OpenUI leads raw throughput; CopilotKit leads merged output and release cadence; a2ui has zero releases but the only meaningful inbound user signal.

---

## 3. Shared Feature Directions

| Direction | Projects | Specific Needs |
|---|---|---|
| **Streaming failure-mode resilience** | a2ui, OpenUI, CopilotKit | Malformed/interrupted LLM streams must not corrupt state, crash programs, or silently drop channels: a2ui #4914 (revert speculative healing on rejected blocks), OpenUI #2020–#2025 (drop over-deep statements instead of throwing, fix string corruption and late render errors), CopilotKit #8869 (fresh join tokens per reconnect). |
| **Cross-platform rendering parity** | a2ui, OpenUI, CopilotKit | One component definition, identical rendering across targets: a2ui #4917 (web_core vs Flutter consistency), OpenUI native 1.3.1 (Swift/Kotlin prompt options) + pending SwiftUI/Compose examples, CopilotKit #8821 (shared MCP Apps host for React/Vue/Angular). |
| **Host-side security formalization** | a2ui, CopilotKit | Explicit trust boundaries: a2ui #4104 (breaking URL security policy on `MessageProcessor`, slated as the next release's headline), CopilotKit GHSA-8gg9-h59h-rjrr (bounding the unauthenticated WhatsApp webhook) + Aikido dependency sweep. |
| **Major-version docs/onboarding overhaul** | a2ui, OpenUI, CopilotKit | a2ui #4807/#4860/#4760 (v0.8/v1.0 docs drift), OpenUI #2012 (dashboards docs rewrite), CopilotKit 7-PR docs stack (search ranking, per-framework quickstarts) — onboarding friction is the recognized tax of version transitions. |
| **Error vs. refusal attribution** | OpenUI (primary), a2ui (adjacent) | Users must distinguish "model declined" from "system failed": OpenUI #2009 (`refused: true`) and #1286 (surface errors/truncation/refusals); a2ui #4813 (clean rollback on statement rejection). |

---

## 4. Differentiation Analysis

- **a2ui — protocol-first universal catalog.** Versioned RPC spec (v0.8 → v1.0) implemented across web_core, Flutter, Swift, Angular, and a Python host library. Focus is catalog correctness and the "write once, render anywhere" contract; target users are cross-platform, i18n-sensitive data-entry app builders (today's JPY/timezone bugs are exactly this positioning's growing pains).
- **OpenUI — TS library stack with a dashboards bet.** Package family (lang-core parser, react-ui/headless, server SDK) plus native Swift/Kotlin expansion. Focus is crash-proof parsing of raw model output and agent-authored data surfaces; targets chat-embedded and mobile developers. Set a precedent by merging AI-assisted contributions with explicit disclosure (#2025).
- **CopilotKit — full production platform.** Realtime gateway, channels (WhatsApp), self-hosting via Helm, MCP ext-apps. Focus is operational hardening pre-2.0.0: same-day security response, RC-line backport discipline, naming consolidation (Intelligence → Platform API). Targets self-hosting production teams.
- **json-render** — no activity; direction not assessable from today's data.

---

## 5. Community Momentum & Maturity

- **Fastest iteration:** OpenUI (20 PRs, 6 merges, 3 releases; same-day #2024→#2025 crash fix) and CopilotKit (9 merges, 2 releases, same-day GHSA fix with release automation).
- **Only organic external adoption signal:** a2ui — three same-reporter locale bugs (#4915–#4917) from a user exercising web and Flutter side-by-side, plus a third-party developer tool (Spectra) entering the ecosystem catalog. But throughput lags inflow: 5 items in `needs-triage`, 1 of 8 PRs closed, breaking #4104 open ~40 days.
- **Maturity markers:** CopilotKit shows the most mature operations (security advisories, Helm guidance, deliberate RC backports) though its 2.0.0 PR is 47 days old and a 7-deep docs stack is aging (31–40 days). OpenUI's small-bug turnaround is excellent, but large PRs linger (#1286, ~2.5 months) and issue intake is thin. a2ui has real users but strained triage capacity.

---

## 6. Trend Signals

1. **Streaming correctness is the competitive battleground.** Drop-not-throw parsing, speculative-render rollback, and reconnect-safe tokens are converging patterns — budget test cycles for malformed, deeply nested, and partial token streams.
2. **Cross-renderer consistency is now a selection criterion**, not a nicety — users are actively testing web vs. native parity (a2ui #4917).
3. **Security boundaries are being formalized** around model-emitted content (URL policies) and unauthenticated edge endpoints — threat models now include the model itself.
4. **Two majors in flight** (a2ui v1.0, CopilotKit 2.0): expect breaking changes with migration notes; docs debt is the visible cost of both transitions.
5. **i18n correctness gates real adoption** — JPY decimals and UTC-offset failures show universal catalogs get stress-tested by international data-entry apps first.
6. **Dashboards are emerging as a first-class generative-UI artifact** beyond conversational components (OpenUI's flagship investment).
7. **AI-assisted, human-reviewed, disclosed contributions** are entering mainstream contribution norms (OpenUI #2025).

**Reference value for developers:** CopilotKit for production self-hosted channels/realtime today; OpenUI for chat-embedded TS and native work with the fastest patch cadence; a2ui if protocol-driven cross-platform components are the requirement — but validate locale handling for your target locales before adopting during the v1.0 transition. json-render warrants a watch-and-wait posture given no observable activity.

---

## Per-Project Reports

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui Project Digest — 2026-12-20

## 1. Today's Overview

a2ui sustained steady, healthy activity over the last 24 hours: 5 issues were active (all still open, 0 closed) and 8 PRs saw updates (7 open, 1 merged/closed), with no new release published. The day's dominant theme was **correctness of the universal component catalog in web_core** — reporter VadimBig filed three locale/timezone bugs in a single day ([#4915](https://redirect.github.com/a2ui-project/a2ui/issues/4915), [#4916](https://redirect.github.com/a2ui-project/a2ui/issues/4916), [#4917](https://redirect.github.com/a2ui-project/a2ui/issues/4917)), one of which already received a same-day fix PR ([#4920](https://redirect.github.com/a2ui-project/a2ui/pull/4920)). Substantive engineering also advanced on Express stream healing semantics ([#4914](https://redirect.github.com/a2ui-project/a2ui/pull/4914)) and the breaking-change URL security policy ([#4104](https://redirect.github.com/a2ui-project/a2ui/pull/4104)). Overall health is good on responsiveness, but throughput lags inflow: 5 items sit in `needs-triage` and only 1 of 8 PRs left the open state.

## 2. Releases

No new releases were published in this reporting period.

## 3. Project Progress

**Left the open state today:**
- [PR #4860 — docs(a2ui_core): document v0.8 adapter scope and v1.0 RPC messages](https://redirect.github.com/a2ui-project/a2ui/pull/4860) — the only PR merged/closed today. It corrects the `a2ui-core` PyPI README, which claimed the library "strictly targets v0.9 and onwards," omitting v0.8 adapter support and v1.0 RPC message documentation. Note: the corresponding issue [#4807](https://redirect.github.com/a2ui-project/a2ui/issues/4807) is still open and was updated today, so either the fix is partial or the issue awaits verification/close-out.

**New work opened within the window (2026-12-19):**
- [PR #4914 — feat(express): revert speculatively healed components on rejected blocks](https://redirect.github.com/a2ui-project/a2ui/pull/4914) (gspencergoog) — root-cause fix for [#4813](https://redirect.github.com/a2ui-project/a2ui/issues/4813): speculative `progressiveKeys` healing was applied directly to `RendererState` and emitted, then baselines were dropped via `markChecked` on block rejection without reverting healed-only state. This is the most architecturally significant change of the day.
- [PR #4920 — fix(web_core): keep the UTC offset when DateTimeInput's time changes](https://redirect.github.com/a2ui-project/a2ui/pull/4920) — same-day fix for [#4915](https://redirect.github.com/a2ui-project/a2ui/issues/4915); prevents a time edit from silently changing the stored instant (e.g., `2026-10-03T03:30:00Z` → `2026-10-03T04:00:00` read as local time).
- [PR #4918 — docs(ecosystem): add a Developer tools section with Spectra](https://redirect.github.com/a2ui-project/a2ui/pull/4918) — adds third-party tool [Spectra](https://github.com/retz8/a2ui-spectra) to the Community Projects page.

**Long-running PRs that stayed active:**
- [PR #4569 — perf(swift): speed up static list validation](https://redirect.github.com/a2ui-project/a2ui/pull/4569) (updated today, still `waiting-for-author-response`)
- [PR #4399 — fix(web_core): stop parsing array items once maxItems fails](https://redirect.github.com/a2ui-project/a2ui/pull/4399)
- [PR #4760 — docs(angular): v1.0 setup with provideA2UI + custom component example](https://redirect.github.com/a2ui-project/a2ui/pull/4760)
- [PR #4104 — feat(web_core)!: add URL security policy](https://redirect.github.com/a2ui-project/a2ui/pull/4104)

**Areas advancing:** Express progressive-rendering correctness, DateTimeInput timezone correctness, v1.0 documentation alignment, and host-side security policy.

## 4. Community Hot Topics

- **Universal catalog correctness burst (VadimBig, 3 issues in one day)** — [#4915](https://redirect.github.com/a2ui-project/a2ui/issues/4915) (UTC offset dropped, 1 comment), [#4917](https://redirect.github.com/a2ui-project/a2ui/issues/4917) (web_core vs a2ui_flutter render the same value differently), [#4916](https://redirect.github.com/a2ui-project/a2ui/issues/4916) (currency/number formatting defaults). *Underlying need:* a user is clearly exercising web and Flutter renderers side-by-side on a real data-entry application — they need locale-correct, cross-platform-consistent date and money handling from the basic catalog.
- **Express stream healing semantics** — [#4813](https://redirect.github.com/a2ui-project/a2ui/issues/4813) (P2, 1 comment) describes cut-off/healed `text` persisting in state and the renderer after a statement is rejected; it has now attracted a maintainer-grade implementation in [PR #4914](https://redirect.github.com/a2ui-project/a2ui/pull/4914). *Underlying need:* predictable rollback for progressive rendering of LLM token streams — text streamed before a statement is rejected must disappear cleanly.
- **Docs lag at the v0.8/v1.0 boundary** — [#4807](https://redirect.github.com/a2ui-project/a2ui/issues/4807) (1 comment) and [PR #4760](https://redirect.github.com/a2ui-project/a2ui/pull/4760) both target setup documentation that no longer matches the current version matrix. *Underlying need:* lower onboarding friction for adopters arriving during the v1.0 transition.
- **Ecosystem growth signal** — [PR #4918](https://redirect.github.com/a2ui-project/a2ui/pull/4918) cataloging a community developer tool, evidence of third-party investment in a2ui.

## 5. Bugs & Stability

All three new bug reports arrived 2026-12-19 from web_core's universal catalog:

| Rank | Issue | Severity | Fix PR? |
|---|---|---|---|
| 1 | [#4915 — DateTimeInput drops UTC offset on time change](https://redirect.github.com/a2ui-project/a2ui/issues/4915) | **High** — silently mutates the bound data model to a different instant (data corruption in a form input) | ✅ [PR #4920](https://redirect.github.com/a2ui-project/a2ui/pull/4920) (open, needs triage) |
| 2 | [#4916 — formatCurrency/formatNumber misstate amounts](https://redirect.github.com/a2ui-project/a2ui/issues/4916) | **High** — hardcoded 2-decimal default shows JPY with `.50` and rounds small values to `0`; silent misrepresentation of user-facing monetary data | ❌ None yet |
| 3 | [#4917 — DateTimeInput renders offset timestamps differently in web_core vs a2ui_flutter](https://redirect.github.com/a2ui-project/a2ui/issues/4917) | **Medium** — cross-renderer inconsistency in `normalizeDateTimeValue` undermines the "write once, render anywhere" contract | ❌ None yet |
| 4 | [#4813 — cut-off healed text stays in state/renderer after statement rejection](https://redirect.github.com/a2ui-project/a2ui/issues/4813) | **Medium** — labeled feature request, but functionally a state-correctness defect in Express streams | ✅ [PR #4914](https://redirect.github.com/a2ui-project/a2ui/pull/4914) (open) |

Also in flight: [PR #4399](https://redirect.github.com/a2ui-project/a2ui/pull/4399) fixes an existing schema-parsing defect (Zod 3 `.max()` records failure but keeps parsing every item and runs `uniqueItems` over the full array). No crashes or regressions reported; today's issues are correctness/i18n defects rather than stability failures.

## 6. Feature Requests & Roadmap Signals

- **URL security policy ([PR #4104](https://redirect.github.com/a2ui-project/a2ui/pull/4104), breaking `!`)** — the strongest roadmap signal: implements the [#4102](https://redirect.github.com/a2ui-project/a2ui/issues/4102) proposal so hosts set a single policy on `MessageProcessor`, reached by components and functions through existing context objects. The breaking-change marker indicates it is destined for the next versioned release with migration notes. **Prediction: headline feature of the next release.**
- **Express healing revert ([PR #4914](https://redirect.github.com/a2ui-project/a2ui/pull/4914) for [#4813](https://redirect.github.com/a2ui-project/a2ui/issues/4813))** — a full root-cause implementation already exists for a P2 issue; likely to land in the next minor version once reviewed.
- **DateTimeInput UTC fix ([PR #4920](https://redirect.github.com/a2ui-project/a2ui/pull/4920))** and **maxItems parsing fix ([PR #4399](https://redirect.github.com/a2ui-project/a2ui/pull/4399))** — small, well-scoped fixes likely to be batched into the next release.
- **Ecosystem Developer tools section ([PR #4918](https://redirect.github.com/a2ui-project/a2ui/pull/4918))** — trivial docs change, should merge quickly.
- **Swift static list validation perf ([PR #4569](https://redirect.github.com/a2ui-project/a2ui/pull/4569))** — stalled on author response; unlikely to make the near-term cut.
- Not yet on the roadmap: a fix for [#4916](https://redirect.github.com/a2ui-project/a2ui/issues/4916)'s currency-decimal defaults — expect a follow-up PR once triaged, likely adopting per-currency decimal rules (JPY = 0) plus sensible small-value formatting.

## 7. User Feedback Summary

**Pain points (concrete, from today's reporters):**
- **Locale/i18n correctness:** JPY amounts shown with `.50`, small values collapsing to `0` ([#4916](https://redirect.github.com/a2ui-project/a2ui/issues/4916)) — friction for international or financial use cases.
- **Timezone handling:** UTC offsets dropped on edit ([#4915](https://redirect.github.com/a2ui-project/a2ui/issues/4915)) and inconsistent display between web and Flutter renderers ([#4917](https://redirect.github.com/a2ui-project/a2ui/issues/4917)) — friction for cross-platform data-entry apps.
- **Streaming UX:** lingering cut-off text after statement rejection ([#4813](https://redirect.github.com/a2ui-project/a2ui/issues/4813)) — friction for token-streamed agent responses via Express format.
- **Docs drift:** version-scope claims in the Python README ([#4807](https://redirect.github.com/a2ui-project/a2ui/issues/4807)) and outdated Angular v1.0 setup ([PR #4760](https://redirect.github.com/a2ui-project/a2ui/pull/4760)) — friction at onboarding.

**Positive signals:** same-day issue→fix turnaround on #4915→#4920; an experienced contributor (gspencergoog) delivering a root-cause PR for the streaming issue; and ecosystem traction (Spectra) indicating third-party tooling is forming around the project.

**Neutral/concerning:** three basic-catalog bugs in one day suggests the formatting components need a systematic i18n/correctness test pass; five items remain `needs-triage`.

## 8. Backlog Watch

- **[PR #4104 — URL security policy](https://redirect.github.com/a2ui-project/a2ui/pull/4104)** — open since 2026-11-10 (~40 days), a large breaking-change PR gating a core roadmap item. Highest-value review target for maintainers.
- **[PR #4399 — maxItems parsing fix](https://redirect.github.com/a2ui-project/a2ui/pull/4399)** — open since 2026-11-24 (~26 days), bug-labeled, awaiting review.
- **[PR #4569 — Swift list validation perf](https://redirect.github.com/a2ui-project/a2ui/pull/4569)** — open since 2026-12-03, `waiting-for-author-response` (though touched today); at risk of going stale if the author doesn't respond.
- **[Issue #4807 — P2 Python docs](https://redirect.github.com/a2ui-project/a2ui/issues/4807)** — open since 2026-12-14 despite [PR #4860](https://redirect.github.com/a2ui-project/a2ui/pull/4860) closing; needs verification or an explanation of remaining scope.
- **[Issue #4813 — P2 Express healed text](https://redirect.github.com/a2ui-project/a2ui/issues/4813)** — open since 2026-12-14; should be closed by [PR #4914](https://redirect.github.com/a2ui-project/a2ui/pull/4914) once reviewed — watch for triage movement.

---
*Data basis: 5 issues and 8 PRs updated in the 24h window ending 2026-12-20; 0 releases. Links point to github.com/a2ui-project/a2ui.*

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI Project Digest — 2026-12-20

**Repository:** [thesysdev/openui](https://github.com/thesysdev/openui)

---

## 1. Today's Overview

OpenUI showed strong engineering throughput over the last 24 hours: 20 PRs were active (14 open, 6 closed/merged), and **three patch releases** shipped across the server and React packages, versus only 1 issue updated. The day's defining event is a textbook fast-response cycle: a community-reported parser crash ([#2024](https://redirect.github.com/thesysdev/openui/issues/2024), filed 2026-12-19) already has a fix PR with regression tests ([#2025](https://redirect.github.com/thesysdev/openui/pull/2025)) opened today. Two clear themes dominate the queue: **the "dashboards" feature push** (docs, tooling copy, CLI exposure, examples) and **a hardening sweep of the lang-core parser and streaming error paths**. Overall project health: active release train, fast bug triage, but very thin inbound user issue/comment volume — the project is currently maintainer/PR-driven rather than discussion-driven.

---

## 2. Releases

Three patch releases (all non-breaking, no migration required):

| Package | Version | Change |
|---|---|---|
| `@openuidev/server` | 0.9.4 | `dashboards.tools()` gives the agent new guidance modeled on production usage ([#2013](https://redirect.github.com/thesysdev/openui/pull/2013)) |
| `@openuidev/react-ui` | 0.20.7 | `artifactAutoOpen` now opens an artifact's panel as soon as its tool runs ([#1982](https://redirect.github.com/thesysdev/openui/pull/1982)) |
| `@openuidev/react-headless` | 0.20.7 | Same `artifactAutoOpen` behavior ([#1982](https://redirect.github.com/thesysdev/openui/pull/1982)) |

No breaking changes; all are additive UX/guidance improvements. The release train itself ran via the Changesets bot PR [#2011](https://redirect.github.com/thesysdev/openui/pull/2011).

---

## 3. Project Progress

**Closed/merged today (6 PRs):**

- **[#2013](https://redirect.github.com/thesysdev/openui/pull/2013)** – Dashboards package work: cloud hooks now use server SDK field names (`name`, `kind`, `conversationId`; old names deprecated) + rewritten `dashboards.tools()` copy → shipped in server 0.9.4. Docs half remains open in [#2012](https://redirect.github.com/thesysdev/openui/pull/2012).
- **[#2011](https://redirect.github.com/thesysdev/openui/pull/2011)** – Version packages (Changesets release) → produced the 3 releases above.
- **[#2019](https://redirect.github.com/thesysdev/openui/pull/2019)** – CLI example picker now features the assistant-ui Dashboards example; removed Pi Harness and Material UI from the default picker.
- **[#1893](https://redirect.github.com/thesysdev/openui/pull/1893)** – Native spec export now carries **prompt options** for Swift/Kotlin apps; tagged as the 1.3.1 native release.
- **[#1927](https://redirect.github.com/thesysdev/openui/pull/1927)** – Follow-up Kotlin fixes: `OpenUIPromptOptions` converted from `data class` to plain class to avoid future binary-compat breaks, plus KSP detection.
- **[#1286](https://redirect.github.com/thesysdev/openui/pull/1286)** – Long-lived (since 2026-10-01) PR making stream adapters **surface errors, truncation, and refusals instead of silently ending the turn** (closes #1312, replaces accidentally-closed #1276). ~2.5 months from open to close — a significant robustness win finally landing.

**Still advancing:** the Intelligent UI QA-fix batch ([#1953](https://redirect.github.com/thesysdev/openui/pull/1953), updated today), dashboards docs rewrite ([#2012](https://redirect.github.com/thesysdev/openui/pull/2012), updated today), and a burst of five parser/render fix PRs opened 2026-12-19 ([#2020](https://redirect.github.com/thesysdev/openui/pull/2020)–[#2023](https://redirect.github.com/thesysdev/openui/pull/2023), [#2025](https://redirect.github.com/thesysdev/openui/pull/2025)).

---

## 4. Community Hot Topics

Comment/reaction counts are **zero across all items** — engagement metrics are flat today, so "hot" is measured by update activity and impact:

- **[#2024](https://redirect.github.com/thesysdev/openui/issues/2024) → [#2025](https://redirect.github.com/thesysdev/openui/pull/2025)** is the day's hottest thread despite 0 comments. The underlying need: users feeding real LLM output into `lang-core` need the parser to be crash-proof, because a single throw drops the whole program.
- **[#1953](https://redirect.github.com/thesysdev/openui/pull/1953)** (open since 12-14, updated today) — cross-package QA fixes touching `intelligent-ui-library`, `lang-core`, `react-lang`, `react-components`, `channels`. Signals a pre-release stabilization phase for Intelligent UI.
- **[#2025](https://redirect.github.com/thesysdev/openui/pull/2025)** carries an explicit **AI disclosure** (tooling by the contributor, code by Claude Code, every change human-reviewed). This is a notable precedent for how AI-assisted contributions are accepted into this repo.

---

## 5. Bugs & Stability

Ranked by severity:

1. **HIGH — Parser crash / full data loss:** [#2024](https://redirect.github.com/thesysdev/openui/issues/2024) — in `@openuidev/lang-core` 1.3.1, a single deeply nested statement (~4 KB) makes `parse()` and `push()` throw `RangeError: Maximum call stack size exceeded`, dropping the entire program with no report. **Fix PR exists:** [#2025](https://redirect.github.com/thesysdev/openui/pull/2025) drops over-deep statements instead of throwing, with regression tests. Open as of today.
2. **MEDIUM — Late/missed render errors:** [#2021](https://redirect.github.com/thesysdev/openui/pull/2021) — components that throw during streaming get retried after `isStreaming` flips false, pushing `render-error` into a settled response. Fix PR open.
3. **MEDIUM — Streaming string corruption:** [#2020](https://redirect.github.com/thesysdev/openui/pull/2020) — incomplete `\u` escapes leak into pending strings during `autoClose` (closes older #1531). Fix PR open.
4. **MEDIUM — Misclassified refusals:** [#2009](https://redirect.github.com/thesysdev/openui/pull/2009) — a model deliberately declining to build a dashboard renders as a red "generation failed" error. Fix PR open (introduces `refused: true` handling).
5. **LOW/MEDIUM — Missing diagnostics:** [#2022](https://redirect.github.com/thesysdev/openui/pull/2022) — no `unterminated-string` error on swapped closing quotes. Fix PR open.
6. **LOW — Citation rendering:** [#2023](https://redirect.github.com/thesysdev/openui/pull/2023) — `[n]` citations unresolved in `MarkDownRenderer`/`Table`/`ListBlock`; markers leak inside links/code. Fix PR open.

Pattern: a concentrated, well-tested hardening pass on the streaming parse/render pipeline — every fix PR ships with a fail-before/pass-after regression test.

---

## 6. Feature Requests & Roadmap Signals

No explicit feature-request issues today; roadmap signals come from open PRs:

- **Dashboards is the flagship bet** — docs rewrite ([#2012](https://redirect.github.com/thesysdev/openui/pull/2012)), example polish ([#1997](https://redirect.github.com/thesysdev/openui/pull/1997)), CLI featuring ([#2019](https://redirect.github.com/thesysdev/openui/pull/2019), merged), and `dashboards.tools()` copy already released. Expect the docs PR to merge next and a follow-up patch release.
- **Native (Swift/Kotlin) expansion** — 1.3.1 with prompt options landed; SwiftUI ([#1864](https://redirect.github.com/thesysdev/openui/pull/1864)) and Jetpack Compose ([#1863](https://redirect.github.com/thesysdev/openui/pull/1863)) example apps are pending merge.
- **System-prompt unification** — full library description in prompts ([#2002](https://redirect.github.com/thesysdev/openui/pull/2002)) and one `generateSystemPrompt()` call everywhere ([#2005](https://redirect.github.com/thesysdev/openui/pull/2005), blocked on OpenUI Gateway accepting the `openui` field).

**Prediction for next release:** a `lang-core` patch bundling #2020 + #2022 + #2025 (parser hardening set), likely alongside #2021 (react-lang) and #2023/#2009 (react-ui) if review is quick — the uniform test-first structure of these PRs suggests they were prepared as a batch.

---

## 7. User Feedback Summary

Direct user feedback is scarce (1 issue, 0 comments, 0 reactions in 24h), but pain points are inferable from the fix queue:

- **Parser fragility under real model output** is the top user pain — deep nesting, quote mismatches, and partial unicode escapes all break streaming UIs (#2024, #2022, #2020).
- **Silent or wrong failure attribution** — users cannot tell model refusals from system errors (#1286, #2009, #1997's "An error occurred" placeholder for every failed chat).
- **Citation/grounding support in generated UIs** is wanted and actively being built (#2023).
- **Native iOS/Android adoption** is real enough to warrant twin example apps (#1863/#1864).

Satisfaction signals are indirectly positive: same-day fix response to #2024, disciplined regression testing, and a steady patch cadence suggest a team responding to quality issues faster than they accumulate.

---

## 8. Backlog Watch

- **[#1953](https://redirect.github.com/thesysdev/openui/pull/1953)** (open since 12-14, updated today): spans 5 packages — largest review surface in the queue; needs maintainer attention before Intelligent UI's next version.
- **[#1863](https://redirect.github.com/thesysdev/openui/pull/1863) / [#1864](https://redirect.github.com/thesysdev/openui/pull/1864)** (open since 12-07, ~13 days): polished native examples, updated 12-19, awaiting merge.
- **[#2005](https://redirect.github.com/thesysdev/openui/pull/2005)**: externally blocked on OpenUI Gateway accepting the `openui` prompt field — cross-repo coordination risk.
- **[#2020](https://redirect.github.com/thesysdev/openui/pull/2020)** closes older issue #1531 — worth confirming how long #1531 sat unanswered.
- **Issue intake hygiene:** only 1 issue touched in 24h with 0 comments; combined with the ~2.5-month lifetime of #1286 (and its accidentally-closed predecessor #1276), large PRs and community reports can linger — the fast #2024→#2025 turnaround is encouraging but not yet the norm.

---

*Data basis: 24h GitHub activity window ending 2026-12-20 (1 issue, 20 PRs, 3 releases).*

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit Project Digest — 2026-12-20

---

## 1. Today's Overview

CopilotKit had an **active, release-driven day**: 19 PRs saw updates (10 open, 9 closed/merged) and **2 patch releases shipped** within 24 hours, addressing a significant realtime connectivity bug and a security advisory on the WhatsApp channel. Issue-tracker activity was completely quiet (0 issues opened, updated, or closed), meaning today's momentum came almost entirely from the core team (tylerslaton, jpr5, dustywusty, mcjabbor) plus automated release tooling, with one external contributor (Pratyaksha37) and one likely external contributor (daierenao). The dominant themes today were **stability hardening ahead of the 2.0.0 release** (the WIP [#8185](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185) was touched today) and a **large docs reorganization effort**. Overall project health appears strong: continuous shipping, fast security response, and disciplined release automation — though the docs stack PRs are aging (open 30+ days).

---

## 2. Releases

### v1.93.1 ([release PR #8872](https://redirect.github.com/CopilotKit/CopilotKit/pull/8872))
- **Fix:** Realtime reconnection bug. The realtime gateway consumes a one-time `join_token` on first handshake; `@copilotkit/core` passed it as static Phoenix socket params, so every reconnect attempt reused an already-consumed token — causing clients to **repeatedly fail reconnecting** to the realtime gateway during gateway/runtime deploys, killing memory, thread, and agent realtime channels.
- **Fix implementation:** Mint a fresh join token before every realtime reconnect. Landed via [#8869](https://redirect.github.com/CopilotKit/CopilotKit/pull/8869) (main) and backported to the 2.0.0 release line in [#8873](https://redirect.github.com/CopilotKit/CopilotKit/pull/8873); supersedes the earlier approach in [#8687](https://redirect.github.com/CopilotKit/CopilotKit/pull/8687).
- **Breaking changes:** None (patch bump). No migration action required beyond upgrading.

### channels/v0.13.1 ([release PR #8871](https://redirect.github.com/CopilotKit/CopilotKit/pull/8871))
- **Security fix (GHSA-8gg9-h59h-rjrr):** The WhatsApp webhook server — reachable **without credentials** — previously buffered request bodies with no size limit. [#8870](https://redirect.github.com/CopilotKit/CopilotKit/pull/8870) bounds request bodies and buffered memory against oversized/slow requests.
- **Fix:** Channel startup in Worker runtimes such as Cloudflare Workers.
- **Migration note:** **Upgrading is strongly recommended** for anyone running `@copilotkit/channels-whatsapp`. Related guidance: new self-hosted Intelligence installs should use Helm chart **0.18.13 or later** and avoid 0.18.11/0.18.12 ([#8843](https://redirect.github.com/CopilotKit/CopilotKit/pull/8843)).

---

## 3. Project Progress

**Shipped today (closed/merged):**
- **Realtime join-token fix** — [#8869](https://redirect.github.com/CopilotKit/CopilotKit/pull/8869) (main), [#8873](https://redirect.github.com/CopilotKit/CopilotKit/pull/8873) (2.0.0 line), resolving the reconnect-failure loop → **v1.93.1 released**.
- **WhatsApp webhook security hardening** — [#8870](https://redirect.github.com/CopilotKit/CopilotKit/pull/8870) → **channels v0.13.1 released**.
- **Dependency vulnerability sweep** — [#8838](https://redirect.github.com/CopilotKit/CopilotKit/pull/8838) cleared open Aikido critical findings via safe dependency bumps (Spring findings remain open pending a framework migration).
- **Generative UI agent lifecycle fix** — [#8805](https://redirect.github.com/CopilotKit/CopilotKit/pull/8805): `useGenerativeUIRoot` now watches registered agents on mount/`onAgentsChanged` instead of waiting for `onAgentRunStarted`, fixing late-attaching agent subscriptions.
- **Release automation** — [#8872](https://redirect.github.com/CopilotKit/CopilotKit/pull/8872), [#8871](https://redirect.github.com/CopilotKit/CopilotKit/pull/8871) (bot-generated release PRs).
- **Self-hosting docs correction** — [#8843](https://redirect.github.com/CopilotKit/CopilotKit/pull/8843).

**Advancing (open, updated today):**
- **2.0.0 release line** — [#8185](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185) (open since 11-03) updated today; the join-token fix was explicitly backported so "the next RC has the fix."
- **Platform API naming** — [#8874](https://redirect.github.com/CopilotKit/CopilotKit/pull/8874) (created today): renames "Intelligence API" → "Platform API" across display text (37 replacements in 22 files) — clear pre-2.0 naming cleanup.
- **MCP Apps host consolidation** — [#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821) (`refactor(core)!`): moves the shared MCP Apps host into core so React, Vue, and Angular share one `@modelcontextprotocol/ext-apps` integration — a **breaking architectural refactor** unifying multi-framework MCP app support.
- **Docs mega-stack** — [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) (search ranking), [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) (per-framework quickstarts), [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) (Vue delegation log example), [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) (Python quickstart), [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) (stack preview).

---

## 4. Community Hot Topics

No new issues and **zero comments/reactions recorded on any PR** in this window — engagement metrics are flat, and today's activity is maintainer-driven rather than discussion-driven. The most structurally significant items:

| Item | Signal | Underlying need |
|---|---|---|
| [#8874](https://redirect.github.com/CopilotKit/CopilotKit/pull/8874) (created today) | "Intelligence API" → "Platform API" rename, 37 replacements | Pre-2.0 naming clarity; users/Docs were evidently confused by the shifting API branding |
| [#8185](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185) (WIP 2.0.0, 47 days open) | Updated today; fixes being backported into it | The community's most awaited milestone |
| [#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821) (breaking refactor) | MCP Apps host unification | Cross-framework (Vue/Angular) users wanting first-class MCP ext-apps parity with React |
| [#8876/#8776](https://redirect.github.com/CopilotKit/CopilotKit/pull/8776) (external contributor) | Flaky CI test fix | CI reliability affecting all contributors |

**Analysis:** The absence of issue activity combined with heavy docs investment suggests the team is in a "consolidate and polish" phase before 2.0 — fixing discoverability, naming, and onboarding rather than fielding new feature requests.

---

## 5. Bugs & Stability

Ranked by severity (all with fix status):

1. **🔴 HIGH — SECURITY: Unauthenticated WhatsApp webhook with unbounded body buffering** (GHSA-8gg9-h59h-rjrr). DoS/vector exposure in `@copilotkit/channels-whatsapp`. **Fixed:** [#8870](https://redirect.github.com/CopilotKit/CopilotKit/pull/8870) → channels **v0.13.1**. Upgrade recommended immediately.
2. **🔴 HIGH — Realtime reconnection failure loop.** Clients repeatedly failed reconnecting to the realtime gateway after deploys (consumed one-time `join_token` reused as static socket params), dropping memory/thread/agent channels. **Fixed:** [#8869](https://redirect.github.com/CopilotKit/CopilotKit/pull/8869) → **v1.93.1**; backported to 2.0.0 via [#8873](https://redirect.github.com/CopilotKit/CopilotKit/pull/8873). Earlier fix attempt [#8687](https://redirect.github.com/CopilotKit/CopilotKit/pull/8687) closed.
3. **🟠 MEDIUM — Dependency vulnerabilities (Aikido critical findings).** Partially fixed in [#8838](https://redirect.github.com/CopilotKit/CopilotKit/pull/8838); **Spring findings remain open** pending a framework migration — a residual risk to track.
4. **🟠 MEDIUM — Generative UI agents not tracked until run start.** `useGenerativeUIRoot` missed agent subscriptions registered before `onAgentRunStarted`. **Fixed:** [#8805](https://redirect.github.com/CopilotKit/CopilotKit/pull/8805).
5. **🟡 LOW — Channel startup failure in Worker runtimes (Cloudflare Workers).** **Fixed** in channels v0.13.1.
6. **🟡 LOW — Flaky `react-textarea` deprecation test** (per-PR timeout; TS language service rebuilt per entrypoint). **Fix PR open, unmerged:** [#8776](https://redirect.github.com/CopilotKit/CopilotKit/pull/8776).

**No new regressions or crashes were reported today** (zero issue activity).

---

## 6. Feature Requests & Roadmap Signals

- **2.0.0 / Platform API** — [#8185](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185) + [#8874](https://redirect.github.com/CopilotKit/CopilotKit/pull/8874) confirm the next major is close: the realtime fix was deliberately landed on the RC line "so the next RC has the fix," and naming is being finalized. **Likely in next version: 2.0.0 RC** including the join-token fix and Platform API terminology.
- **Unified MCP Apps host in core** — [#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821) signals one shared React/Vue/Angular MCP ext-apps integration. Could land post-2.0 given its breaking nature.
- **Edge/Worker runtime support for channels** — Cloudflare Workers startup fix shipped; expect continued edge-runtime investment.
- **Framework-specific quickstarts** — [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) (Vue/Angular/React Native/React SPA × LangGraph etc.) will define the 2.0 onboarding path.
- **Self-hosting hardening trajectory** — chart guidance (#8843), webhook hardening (#8870), dependency sweeps (#8838) point to a security-focused self-hosting roadmap.

---

## 7. User Feedback Summary

No direct user feedback arrived today via issues; indirect signals from the PRs:

- **Pain point: docs discoverability.** [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) documents real search failures — searching "mastra" ranked the wrong page first, "human in the loop" returned nothing, "angular" never surfaced. Users were demonstrably failing to find relevant docs.
- **Pain point: onboarding friction.** [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) shows the Python quickstart was incomplete (`azure-identity` missing even with OpenAI selected, no loopback binding, no auth scope example) — new users hit broken installs.
- **Pain point: naming confusion.** The wholesale "Intelligence API" → "Platform API" rename (37 replacements, [#8874](https://redirect.github.com/CopilotKit/CopilotKit/pull/8874)) implies users struggled with evolving product vocabulary.
- **Pain point: operational stability for self-hosters.** Realtime channels dying on every deploy (#8869), bad Helm chart versions 0.18.11/0.18.12 (#8843), and unauthenticated webhook exposure (#8870) all affected production self-hosted users — today's releases directly address their experience.
- **Satisfaction signal:** edge-runtime users (Cloudflare Workers) get a working WhatsApp channel; CI contributors get a flakiness fix in flight (#8776).

---

## 8. Backlog Watch

Items aging without resolution that merit maintainer attention:

| Item | Age | Concern |
|---|---|---|
| [#8185](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185) — 2.0.0 WIP | **47 days** (since 11-03) | Actively updated, but the release PR has been open a long time; community is waiting on this milestone |
| [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) — Python quickstart fix | **40 days** | Blocks corrected onboarding docs; base of the docs stack |
| [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432), [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) — docs stack | **33 days** | Bottom of a 7-PR stack; merging order matters, and the whole stack is at risk of staleness |
| [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483), [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) — docs preview & quickstarts | **31 days** | "Do not merge" preview PR needs eventual cleanup; quickstart rework is high-value |
| [#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821) — breaking MCP refactor | 5 days | Fresh but `!`-flagged; needs a migration plan communicated to React/Vue/Angular users before merge |
| [#8776](https://redirect.github.com/CopilotKit/CopilotKit/pull/8776) — flaky test fix (external) | 9 days | Community PR improving CI reliability; awaiting review/merge |

**Bottom line:** CopilotKit is in a healthy pre-2.0 hardening phase — shipping security and stability fixes at a strong cadence (2 releases, 9 closed PRs in 24h) — with its main risks being the long-open 2.0.0 PR, an aging 7-deep docs stack, and residual Spring dependency findings from the Aikido audit.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/linqinghao/agents-radar).*