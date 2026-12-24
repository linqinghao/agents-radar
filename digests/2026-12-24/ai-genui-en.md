# Generative UI Ecosystem Digest 2026-12-24

> Issues: 17 | PRs: 74 | Projects covered: 4 | Generated: 2026-12-24 05:24 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## Cross-Ecosystem Comparison

# Generative UI Ecosystem Cross-Project Report — 2026-12-24

## 1. Ecosystem Overview

The generative UI space shows a maturing, three-tier landscape: **a2ui** (spec/protocol layer), **OpenUI** (framework + component library layer), and **CopilotKit** (full-stack agent orchestration layer), with **json-render** (vercel-labs) dormant today. The day's activity is dominated not by new features but by **hardening** — dependency regressions, tool-result error paths, OAuth flows, and release tooling — a hallmark of projects entering production use. Notably, the layers are starting to interoperate: CopilotKit users are asking to render a2ui surfaces, and OpenUI's community is requesting cross-format benchmarks against a2ui and json-render. Multi-framework parity (Vue/Angular/Svelte beyond React) and MCP-native delivery are converging as ecosystem-wide expectations.

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Release Status |
|---|---|---|---|
| **a2ui** | 9 active (1 closed) | 43 updated, 9 merged/closed | **5 package versions shipped** via 2 release PRs: Zod 3 patch across `web_core`/`lit`/`react`/`catalog-mcp` + `@a2ui/angular` 0.20.0; `@a2ui/embed` alpha in prep |
| **OpenUI** | 4 active (0 closed) | 10 updated, 4 merged/closed | **5 patch releases** (Changesets automation): `lang-core` 1.4.2, `react-lang` 1.4.2, Vue/Svelte/Angular-lang 1.3.2 — `refresh()` API parity |
| **json-render** | 0 | 0 | No activity |
| **CopilotKit** | 4 active (0 closed) | 21 updated, 2 closed | **No release**; a patch release consolidating runtime error fixes appears to be accumulating |

a2ui had the highest raw volume (52 items), OpenUI the highest release throughput, and CopilotKit the most open PR surface (19) — largely a documentation overhaul stack.

## 3. Shared Feature Directions

- **Cross-framework API parity** — all three active projects. a2ui maintains TS/Python/Swift/Dart SDKs and is hitting behavioral parity bugs (reactivity failures in both web_core [#4950] and Python [#4944]); OpenUI unified `refresh()` into shared `lang-core` for Vue/Svelte/Angular; CopilotKit is building per-framework quickstarts and a unified React/Vue/Angular MCP host [#8821].
- **MCP-native UI delivery** — a2ui ships `@a2ui/embed` single-file `ui://` HTML bundles + MCP Apps docs; OpenUI's community contributed a Bob-over-MCP 3D artifact cookbook; CopilotKit is consolidating MCP Apps hosting into core.
- **Error-path robustness** — the day's dominant engineering theme. CopilotKit has a cluster of "empty/failed tool result kills the run" bugs (#8918, #8921, #8896); a2ui is preserving error context in `onError` [#4909]; OpenUI received a CLI OAuth hardening PR [#2073].
- **Data-flow/reactivity correctness** — a2ui's bindings render once and never refresh (two SDKs); OpenUI's shared evaluator redundantly recomputes derived statements in `@Each` loops [#2074]; CopilotKit's `RUN_FINISHED` fires before final state arrives [#8811].
- **Cross-standard interop** — CopilotKit issue #8899 requests rendering A2UI surfaces inside a paused tool; OpenUI issue #2066 requests cross-format benchmarking vs. A2UI and json-render.

## 4. Differentiation Analysis

| Dimension | a2ui | OpenUI | CopilotKit | json-render |
|---|---|---|---|---|
| **Layer** | UI protocol/spec + multi-language SDKs | DSL runtime + component libraries + agent CLI | Orchestration framework + chat runtime + managed gateway | Lightweight JSON→UI rendering |
| **Target users** | Renderer implementers, spec adopters, catalog authors | Framework-specific app teams wanting prompt-ready component libraries | Teams building copilots over external agent backends (Mastra, LangGraph, AG-UI) | Minimalist embedders |
| **Key differentiator today** | v1.0 spec evolution (degradation-safe semantics, #4512); Storybook catalog workbench | Prompt-compatible component libraries (52-component Vue port); published benchmarks | HITL primitives, self-hosted vs. managed (Intelligence) deployment |
| **Risk profile** | Release hygiene, cross-SDK parity debt | Review bandwidth, evaluator performance | Docs drift vs. runtime behavior, aging PR stack |

## 5. Community Momentum & Maturity

- **a2ui — highest velocity, responsive incident handling.** Same-day patch for a critical published-package regression (#4941) plus CI guard. But triage debt: 7 of 9 recent issues untriaged, a 2-month-old community PR (#3313), and the highest-leverage external input (#4512, v1.0 proposals) still awaiting maintainer response.
- **OpenUI — best release discipline, fastest iteration loop.** Automated Changesets produced 5 releases from one merged PR; oldest closed PR turned around in ~3 days. Community ships complete solutions (full 52-component Vue port) rather than complaints. Watch: 0 comments on all 4 open issues — triage latency invisible — and the large Vue port PR risks review bottleneck.
- **CopilotKit — broadest contributor base.** 9+ distinct external authors, same-day bug-to-fix-PR turnaround. Weak spot is review throughput: the docs PR stack is 26–44 days old, including an unmerged 17-day fix for self-hosters burning 112k failed gateway handshakes/day.
- **json-render** — no signal today; either stable/quiet or deprioritized.

## 6. Trend Signals

1. **MCP is becoming the default delivery surface** for generative UI ("MCP Apps" appearing independently in a2ui and CopilotKit) — build for MCP interop now.
2. **Multi-framework parity is table stakes** — Angular/Vue/Svelte support went from differentiator to baseline across all active projects.
3. **Error-path handling is the current maturity differentiator.** The worst reported failure mode everywhere is *silent* failure (no user reply, stale bindings, lost final state). Evaluate frameworks on tool-result error semantics before adopting.
4. **The layers are composing, not just competing** — A2UI-inside-CopilotKit requests and cross-format benchmarks signal an interop-driven market; protocol-level projects (a2ui) gain leverage as lower layers standardize.
5. **Production workloads have arrived**: agentic dashboards, admin consoles, embedded conversation UIs, 3D asset authoring — feedback now reflects cost/ops concerns (evaluator perf, retry storms), not demos.
6. **Developer takeaway**: choose by layer — a2ui if you control the renderer/spec, OpenUI if you want ready component libraries on a specific framework, CopilotKit if you need orchestration + HITL. In all cases, check open issue triage latency and error-path behavior in the current release before committing.

---

**Bottom line:** a2ui leads on velocity and spec depth, OpenUI on release discipline and component-library breadth, CopilotKit on contributor breadth and orchestration scope — while all three converge on MCP, multi-framework parity, and error-resilience, the field's clearest signal of entering production maturity.

---

## Per-Project Reports

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui Project Digest — 2026-12-24

**Repository:** [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui) | **Scope:** Last 24 hours

---

## 1. Today's Overview

Activity is **high and accelerating**: 52 items updated in 24 hours (9 issues, 43 PRs), with 9 PRs merged/closed and only 1 issue closed. The day's dominant thread is **remediation of a Zod 3/4 dependency regression** that broke dynamic data binding in recently published npm packages, alongside hardening of the release tooling that let it slip through. In parallel, substantial forward motion continues on the **Storybook-based catalog workbench ecosystem** ([#4952](https://redirect.github.com/a2ui-project/a2ui/pull/4952)–[#4954](https://redirect.github.com/a2ui-project/a2ui/pull/4954)), the first **@​a2ui/embed alpha** ([#4965](https://redirect.github.com/a2ui-project/a2ui/pull/4965)), and v1.0 spec-conformance cleanup. Project health is broadly positive — multi-SDK maintenance (TypeScript, Python, Swift, Dart) is active and external contributors are filing high-quality repros — but the published-package regression, several fresh "needs-triage" bugs, and a 2-month-old ecosystem PR signal **release-hygiene and triage debt**.

---

## 2. Releases

No new GitHub tag/release today, but two **npm release PRs closed**, meaning versions went out via the release pipeline:

- **Patch release for Zod 3 dependency fix** ([PR #4975](https://redirect.github.com/a2ui-project/a2ui/pull/4975), closed) — republishes `@a2ui/web_core`, `@a2ui/lit`, `@a2ui/react`, and `@a2ui/catalog-mcp` with a correct Zod dependency range.
  - **Migration note (important):** users on `web_core@0.19.0`, `lit@0.17.2`, `react@0.17.2`, or `catalog-mcp@0.3.1` who did a fresh install got zod 4.x, causing data bindings to render as `[object Object]` ([#4941](https://redirect.github.com/a2ui-project/a2ui/issues/4941)). **Upgrade to today's patched patch versions.**
- **`@a2ui/angular` 0.20.0** ([PR #4956](https://redirect.github.com/a2ui-project/a2ui/pull/4956), closed) — the only package with consumer-facing changes since the combined release in #4897; all other Python/Dart/npm/Swift packages skipped as `NoRelease`.
- **Pending:** `@a2ui/embed` 0.0.1-alpha.1 prep ([PR #4965](https://redirect.github.com/a2ui-project/a2ui/pull/4965)) is open, not yet published.

---

## 3. Project Progress

**Closed/merged today (9 PRs; visible):**

| PR | What advanced |
|---|---|
| [#4975](https://redirect.github.com/a2ui-project/a2ui/pull/4975) | Zod 3 dependency patch release across 4 npm packages |
| [#4956](https://redirect.github.com/a2ui-project/a2ui/pull/4956) | `@a2ui/angular` 0.20.0 release |
| [#4966](https://redirect.github.com/a2ui-project/a2ui/pull/4966) | Dependabot now ignores `zod >= 4` + syncpack enforcement in CI (regression guard) |
| [#4969](https://redirect.github.com/a2ui-project/a2ui/pull/4969) | **Security:** pinned `es-toolkit` to `^1.53.1` via resolutions (CVE-2026-144776, code injection) |
| [#4948](https://redirect.github.com/a2ui-project/a2ui/pull/4948), [#4900](https://redirect.github.com/a2ui-project/a2ui/pull/4900) | Dependency group bumps (the #4948 group bump was the vector for the zod breakage) |

Issue [#4941](https://redirect.github.com/a2ui-project/a2ui/issues/4941) (the Zod bug) was closed as fixed.

**Open but advancing:**
- **Storybook workbench ecosystem** (ditman): core addon + web-components adapter ([#4952](https://redirect.github.com/a2ui-project/a2ui/pull/4952)), Foundation gallery migration off a 5,050-line custom workbench ([#4953](https://redirect.github.com/a2ui-project/a2ui/pull/4953)), and a second-catalog validation via vegachart ([#4954](https://redirect.github.com/a2ui-project/a2ui/pull/4954)) — a catalog-agnostic debugging/gallery infrastructure push.
- **Release tooling fix:** `--trust-ci` flag + skip-already-published deps in `publish_npm.mjs` ([#4972](https://redirect.github.com/a2ui-project/a2ui/pull/4972)), addressing maintainer pain in [#4970](https://redirect.github.com/a2ui-project/a2ui/issues/4970).
- **Error reporting:** preserve error path and `functionCallId` on `onError` in web_core ([#4909](https://redirect.github.com/a2ui-project/a2ui/pull/4909)).
- **CI security:** split Docs workflow into read-only check vs. deploy with `contents: write` ([#4957](https://redirect.github.com/a2ui-project/a2ui/pull/4957)).
- **Docs:** React v1.0 custom component example fix ([#4976](https://redirect.github.com/a2ui-project/a2ui/pull/4976)).

---

## 4. Community Hot Topics

- **[#4512](https://redirect.github.com/a2ui-project/a2ui/issues/4512) — "A2UI v1.0 proposals from a renderer implementer"** (3 comments, most-discussed issue). A production renderer author (embedded conversation + admin console, Basic + closed custom catalog) proposes **meaning-bearing components, component-grain capabilities, and seven smaller additions** for degradation safety. *Underlying need:* v1.0 semantics that let third-party renderers degrade safely without per-case hacks — this is the most strategically important thread of the week.
- **[#4941](https://redirect.github.com/a2ui-project/a2ui/issues/4941)** (2 comments, closed) — the Zod regression; drove an unusually fast same-day patch release, showing responsive maintainership.
- **Reactivity bugs** [#4944](https://redirect.github.com/a2ui-project/a2ui/issues/4944) (Python) and [#4950](https://redirect.github.com/a2ui-project/a2ui/issues/4950) (web_core) — both one-shot-rendering failures, suggesting a shared "bindings don't refresh on data change" pain class across SDKs.
- **PR attention:** conformance harness `--allowed-skips` closure ([#4570](https://redirect.github.com/a2ui-project/a2ui/pull/4570)), community renderer listing ([#3313](https://redirect.github.com/a2ui-project/a2ui/pull/3313)), and `@a2ui/embed` MCP Apps docs ([#4403](https://redirect.github.com/a2ui-project/a2ui/pull/4403)).

---

## 5. Bugs & Stability (ranked by severity)

1. **[CRITICAL — FIXED] Zod 4 declared vs. Zod 3 internals read** ([#4941](https://redirect.github.com/a2ui-project/a2ui/issues/4941), closed): fresh installs of web_core 0.19.0/lit 0.17.2 resolved zod 4 while code reads `schema._def` internals → data bindings render as `[object Object]`. **Fix shipped:** patch release [#4975](https://redirect.github.com/a2ui-project/a2ui/pull/4975) + Dependabot guard [#4966](https://redirect.github.com/a2ui-project/a2ui/pull/4966); permanent fix (drop Zod 3 internals) tracked in [#4967](https://redirect.github.com/a2ui-project/a2ui/issues/4967).
2. **[HIGH — UNFIXED] Swift SDK release-build crash** ([#4958](https://redirect.github.com/a2ui-project/a2ui/issues/4958)): `EXC_BAD_ACCESS` in `NodeResolver.resolveNode` with `-O` on Swift 6.2.1, SDK v0.14.0. No fix PR yet.
3. **[HIGH — UNFIXED] web_core nested-path reactivity** ([#4950](https://redirect.github.com/a2ui-project/a2ui/issues/4950)): `props` signal doesn't update when `updateDataModel` writes below a bound path (`/items/0`). No fix PR yet.
4. **[MEDIUM — UNFIXED] Python `formatString` reactivity** ([#4944](https://redirect.github.com/a2ui-project/a2ui/issues/4944)): `${/name}` renders once, never updates. No fix PR yet.
5. **[MEDIUM] v1.0 validation laxity** ([#4961](https://redirect.github.com/a2ui-project/a2ui/issues/4961)): v1.0 validator accepts v0.9-style `{"path"}`/`{"call"}` objects the spec defines as literals — a cross-version correctness hazard.
6. **[MEDIUM] Express `@accessibility` gap** ([#4959](https://redirect.github.com/a2ui-project/a2ui/issues/4959)): no way to author the v1.0 `@accessibility` envelope key, and the decompiler drops it — agents can't give icon-only buttons accessible names (a11y regression risk).
7. **[LOW — FIX IN REVIEW] Release script hangs** ([#4970](https://redirect.github.com/a2ui-project/a2ui/issues/4970)): `publish_npm.mjs` blocked on ChromeHeadless tests; fix PR [#4972](https://redirect.github.com/a2ui-project/a2ui/pull/4972) is open.

**Security:** CVE-2026-144776 (`es-toolkit` code injection) mitigated today via [#4969](https://redirect.github.com/a2ui-project/a2ui/pull/4969).

---

## 6. Feature Requests & Roadmap Signals

- **v1.0 spec evolution** ([#4512](https://redirect.github.com/a2ui-project/a2ui/issues/4512)): meaning-bearing components and component-grain capabilities from a real renderer implementer — the strongest signal for the v1.0 line; expect spec discussion/adoption next.
- **Zod 4 migration** ([#4967](https://redirect.github.com/a2ui-project/a2ui/issues/4967)): removing Zod 3 internals is now a tracked prerequisite for unblocking Dependabot security updates — a medium-term internal refactor.
- **Storybook addon ecosystem** ([#4952](https://redirect.github.com/a2ui-project/a2ui/pull/4952)–[#4954](https://redirect.github.com/a2ui-project/a2ui/pull/4954)): three coordinated PRs from one maintainer suggest near-term landing of `@a2ui/storybook-addon` as the standard catalog workbench.
- **`@a2ui/embed` + MCP Apps** ([#4965](https://redirect.github.com/a2ui-project/a2ui/pull/4965), [#4403](https://redirect.github.com/a2ui-project/a2ui/pull/4403)): single-file `ui://` HTML bundles with host-authored vs. prebuilt rendering kits.
- **Prediction for next release cycle:** `@a2ui/embed` 0.0.1-alpha.1, the Storybook addon packages, and the already-shipped Zod patch; v1.0 conformance tightening ([#4570](https://redirect.github.com/a2ui-project/a2ui/pull/4570), [#4961](https://redirect.github.com/a2ui-project/a2ui/issues/4961), [#4959](https://redirect.github.com/a2ui-project/a2ui/issues/4959)) likely follows.

---

## 7. User Feedback Summary

**Pain points (concrete, reproducible):**
- Broken fresh installs due to dependency-range/implementation mismatch (Zod) — packaging trust hit.
- **Reactivity staleness** in both TypeScript web_core and Python `a2ui_core` — bindings render once and never refresh.
- Swift release-configuration crash blocks production iOS/macOS use.
- Docs that don't survive copy-paste (React custom component example fails to compile, [#4976](https://redirect.github.com/a2ui-project/a2ui/pull/4976)).
- Authoring gaps in Express (can't write `@accessibility`).

**Use cases observed:** embedded conversation UIs, admin consoles, MCP apps, Vega chart catalogs, custom closed catalogs, and Storybook-based component workbenches — evidence of genuine production adoption beyond samples.

**Sentiment:** constructive and technical (repro snippets, minimal cases, spec citations). Reports come from distinct external implementers (matichuk, jukebox, evnchn, bali48, henrygoodwin-dev), which is a healthy ecosystem signal. Frustration is concentrated on **dependency hygiene** and **cross-SDK behavioral parity**, not on project direction.

---

## 8. Backlog Watch

| Item | Age | Concern |
|---|---|---|
| [PR #3313](https://redirect.github.com/a2ui-project/a2ui/pull/3313) — community renderer `a2ui-bindjs` docs | Open since **2026-10-19 (~2 months)** | Ecosystem contribution with zero engagement; silencing community renderers discourages future listings |
| [#4512](https://redirect.github.com/a2ui-project/a2ui/issues/4512) — v1.0 spec proposals | 3 weeks, 3 comments, still `needs-triage` | Highest-leverage external input; needs maintainer response |
| [PR #4403](https://redirect.github.com/a2ui-project/a2ui/pull/4403) — embed in MCP Apps guide | Open since **2026-11-24 (~1 month)** | Blocks the embed-alpha story's documentation |
| [PR #4570](https://redirect.github.com/a2ui-project/a2ui/pull/4570) — conformance allowed-skips closure | ~3 weeks | Gates v1.0 strictness work |
| [PR #4909](https://redirect.github.com/a2ui-project/a2ui/pull/4909) — error-path/`functionCallId` fix | ~1 week | Consumed by wire-verifier consumers; awaiting review |
| [#4944](https://redirect.github.com/a2ui-project/a2ui/issues/4944), [#4950](https://redirect.github.com/a2ui-project/a2ui/issues/4950), [#4958](https://redirect.github.com/a2ui-project/a2ui/issues/4958) | Fresh (12/22–12/23), no linked fix PRs | Reactivity/crash class — should be triaged before the next release |

**Triage debt:** 7 of 9 recent issues carry `needs-triage` or `needs review` — first-line handling works, but human triage is the bottleneck.

---

**Health verdict:** 🔋 **Strong velocity, responsive incident handling** (same-day regression patch + CI guard), with watch items on reactivity parity across SDKs, the pending Zod-3-internals refactor, and aging ecosystem PRs.

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI Project Digest — 2026-12-24

**Repository:** [thesysdev/openui](https://github.com/thesysdev/openui) · Generative UI framework for AI agents (OpenUI Lang, framework ports, Intelligent UI component libraries, agent CLI)

---

## 1. Today's Overview

OpenUI shows moderate-to-high, code-heavy activity over the last 24 hours: 10 PR updates (6 open, 4 merged/closed) against 4 active issues (all still open, none closed), plus 5 coordinated patch releases. The headline event is the publication of `refresh()` API parity across all four framework ports via the shared `lang-core` runtime ([#2056](https://redirect.github.com/thesysdev/openui/pull/2056)), shipped through an automated Changesets release flow ([#2069](https://redirect.github.com/thesysdev/openui/pull/2069)). Two items landed today merit attention: a new performance bug in the `lang-core` evaluator ([#2074](https://redirect.github.com/thesysdev/openui/issues/2074)) and a security-hardening PR for the CLI's OAuth flow ([#2073](https://redirect.github.com/thesysdev/openui/pull/2073)). Overall health looks good — diverse external contributors, disciplined versioning, and bot-maintained dependency hygiene — with one watch item: all 4 open issues currently have 0 comments, so maintainer triage latency is not yet visible.

## 2. Releases

Five patch releases published today, all originating from [PR #2056](https://redirect.github.com/thesysdev/openui/pull/2056) (commit [`d66a63f`](https://github.com/thesysdev/openui/commit/d66a63fa34554c5174103bbd13885f35dab9be65), credit [@​AbhinRustagi](https://github.com/AbhinRustagi)):

| Package | Version | Change |
|---|---|---|
| `@openuidev/lang-core` | 1.4.2 | `refresh()` moved into shared runtime, next to `retry()` |
| `@openuidev/react-lang` | 1.4.2 | Dependency bump on `lang-core@1.4.2` |
| `@openuidev/vue-lang` | 1.3.2 | `refresh()` added (parity with react-lang) |
| `@openuidev/svelte-lang` | 1.3.2 | `refresh()` added |
| `@openuidev/angular-lang` | 1.3.2 | `refresh()` added |

- **Breaking changes:** None — pure patch releases. **Migration:** none required; a routine `npm update` picks up the change.
- **Notable:** `refresh()` re-runs every query and previously existed only in `react-lang`; Vue/Svelte/Angular users had only `retry()`. The version tracks remain staggered (react/lang-core on 1.4.x, other ports on 1.3.x) even as the API surface is unified.

## 3. Project Progress

Closed/merged PRs in the window:

- **[#2056](https://redirect.github.com/thesysdev/openui/pull/2056)** (merged → released): `refresh()` unified into `lang-core` for Vue/Svelte/Angular. A follow-up to review feedback on [#2047](https://redirect.github.com/thesysdev/openui/pull/2047) — evidence of a healthy, review-driven iteration loop.
- **[#2069](https://redirect.github.com/thesysdev/openui/pull/2069)** (merged): Changesets "version packages" release PR — produced today's 5 releases automatically.
- **[#2068](https://redirect.github.com/thesysdev/openui/pull/2068)** (closed): `react-ui` fix — unique React keys for `ListedSources` entries with repeated/empty URLs, via a new `listedSourceKey(item, index)` helper (fixes [#2059](https://redirect.github.com/thesysdev/openui/issues/2059)). Not present in today's release notes; expect it in the next Changesets publish.
- **[#2026](https://redirect.github.com/thesysdev/openui/pull/2026)** (closed): `intelligent-ui` fix — removes the invalid nested `:has()` selector in Card closing-action styles (closes [#1954](https://redirect.github.com/thesysdev/openui/issues/1954)). Also pending next publish.

**Themes advanced:** cross-framework runtime unification, component-library CSS correctness, and React reconciliation hygiene. Template/example freshness is also automated ([#2063](https://redirect.github.com/thesysdev/openui/pull/2063), open).

## 4. Community Hot Topics

Engagement metrics are flat (all items show 0 comments / 0 reactions), so ranking below is by recency and substance:

- **[#2064](https://redirect.github.com/thesysdev/openui/issues/2064) / [#2065](https://redirect.github.com/thesysdev/openui/pull/2065)** — the largest community contribution in the window: a complete Vue 3 port of the Intelligent UI library (`@openuidev/intelligent-ui-vue`), all 52 components and 59 functions, prompt-compatible with the React library ("one prompt serves both"). Underlying need: Vue adopters currently have runtime support (`vue-lang`) but no ready-made component library.
- **[#2071](https://redirect.github.com/thesysdev/openui/issues/2071) / [#2072](https://redirect.github.com/thesysdev/openui/pull/2072)** — proposed and immediately implemented "Item Forge" cookbook: 3D game props authored via Bob over MCP, rendered as artifact cards, GLB inspection in a three.js panel. Signals demand for tool-driven, non-text generative-UI demos and MCP integration showcases.
- **[#2073](https://redirect.github.com/thesysdev/openui/pull/2073)** — security-conscious contribution hardening the CLI OAuth loopback flow.
- **[#2070](https://redirect.github.com/thesysdev/openui/pull/2070)** — "Burn the Chat" campaign winners announced on the homepage; indicates an active community programs/evangelism function.

## 5. Bugs & Stability

Ranked by severity:

1. **High — [#2074](https://redirect.github.com/thesysdev/openui/issues/2074)** (OPEN, filed today, 0 comments): shared derived statements are re-evaluated on every `@Each` iteration even when independent of the loop variable — redundant O(n) recomputation that is "particularly expensive in dashboards that derive multiple tables and aggregates from shared data." **No fix PR yet**; prime candidate for `lang-core@1.4.3`. Note: filed one day after `refresh()` landed in the same shared evaluator — timing may be coincidental, but the shared runtime is clearly now under heavier real-world scrutiny.
2. **Medium-High — CLI OAuth weaknesses** (fixed by open PR [#2073](https://redirect.github.com/thesysdev/openui/pull/2073)): loopback callback server bound to all interfaces (missing `127.0.0.1` host in `server.listen(0)`), no OAuth `state` parameter verification, and unescaped HTML in `errorHtml()`. Fix PR exists but is **not yet merged** — recommend prioritized review given the XSS/interception surface.
3. **Low — duplicate React keys in `ListedSources`** ([#2059](https://redirect.github.com/thesysdev/openui/issues/2059)): fixed via [#2068](https://redirect.github.com/thesysdev/openui/pull/2068), closed.
4. **Low — invalid nested `:has()` CSS in Card** ([#1954](https://redirect.github.com/thesysdev/openui/issues/1954)): fixed via [#2026](https://redirect.github.com/thesysdev/openui/pull/2026), closed.

No crashes or regressions reported in the window.

## 6. Feature Requests & Roadmap Signals

- **`@openuidev/intelligent-ui-vue`** ([#2064](https://redirect.github.com/thesysdev/openui/issues/2064) / [#2065](https://redirect.github.com/thesysdev/openui/pull/2065)): author reports all 52 components working. Strong candidate for the next **minor** release as a new package, pending review.
- **Benchmark expansion** ([#2066](https://redirect.github.com/thesysdev/openui/issues/2066)): request to extend the published generative-UI benchmark results (currently OpenUI-only for Claude Sonnet 5, Claude Opus 5, Gemini 3.7 Flash) to more models and cross-format comparisons vs A2UI and json-render. Signals an evaluation-driven adopter base and a competitive positioning opportunity.
- **MCP/tool-use examples** ([#2071](https://redirect.github.com/thesysdev/openui/issues/2071) / [#2072](https://redirect.github.com/thesysdev/openui/pull/2072)): artifact rendering (PNG/GLB) as a first-class example pattern.
- **Example defaults tuned for reliability** ([#2067](https://redirect.github.com/thesysdev/openui/pull/2067)): the Pi coding-agent example switching from the free to the paid `google/gemini-3.6-flash` default.

**Prediction for next releases:** a `lang-core`/ports patch (1.4.3 / 1.3.3) carrying the #2074 fix plus the pending #2068/#2026 changesets; a minor introducing `intelligent-ui-vue`; near-term merge of #2073 (security) and #2063 (bot dependency refresh).

## 7. User Feedback Summary

- **Pain points:** evaluator performance in derived-data dashboards ([#2074](https://redirect.github.com/thesysdev/openui/issues/2074)); long-tail component polish issues (React key collisions, invalid CSS selectors — both fixed this window); OAuth security in local CLI auth; ecosystem gaps for Vue users.
- **Use cases in the wild:** agentic dashboards with multiple derived tables; 3D asset authoring through MCP tools; local coding agents with `read`/`bash`/`edit`/`write` access (Pi example); multi-framework app teams wanting one prompt to serve React and Vue.
- **Sentiment:** constructive and neutral-to-positive. Contributors are shipping complete solutions (a full 52-component port, a runnable cookbook) rather than filing complaints. No reports of crashes, data loss, or dissatisfaction with the release process itself.

## 8. Backlog Watch

Nothing in this window is long-stale — the oldest item, [#2026](https://redirect.github.com/thesysdev/openui/pull/2026), went from open to closed in ~3 days, a healthy turnaround. Items needing maintainer attention:

- **[#2074](https://redirect.github.com/thesysdev/openui/issues/2074)** — new, unlabeled-discussion, 0 comments; needs triage as a performance bug in `lang-core`.
- **[#2065](https://redirect.github.com/thesysdev/openui/pull/2065)** — large review surface (52 components); risks becoming a review bottleneck and may warrant a component-port verification checklist or CI contract.
- **[#2073](https://redirect.github.com/thesysdev/openui/pull/2073)** — security fix; should be fast-tracked.
- **[#2072](https://redirect.github.com/thesysdev/openui/pull/2072)** — needs a maintainer scope decision on 3D dependencies (Bob, three.js) in `examples/`.
- **[#2066](https://redirect.github.com/thesysdev/openui/issues/2066)** — external benchmark ask; deserves a response even if deferred to a roadmap item.
- **[#2063](https://redirect.github.com/thesysdev/openui/pull/2063)** — bot PR keeping templates/examples on latest `@openuidev/*` versions; low-risk merge.

**Key constraint to watch:** review bandwidth — 6 open PRs, two of which are substantial feature contributions, against a stream of incoming community work.

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit Project Digest — 2026-12-24

## 1. Today's Overview

CopilotKit shows strong PR-side momentum with 21 pull requests updated in the last 24 hours (19 open, 2 closed), against 4 active open issues and no new releases. Activity splits into two clear streams: a large maintainer-led documentation overhaul (the 7-PR "shell-docs" stack plus framework quickstart work) and a burst of runtime/core robustness fixes, many from external community contributors. Notably responsive: two bugs filed on 2026-12-23 ([#8921](https://redirect.github.com/CopilotKit/CopilotKit/issues/8921), [#8918](https://redirect.github.com/CopilotKit/CopilotKit/issues/8918)) already have same-window fix PRs ([#8922](https://redirect.github.com/CopilotKit/CopilotKit/pull/8922), [#8919](https://redirect.github.com/CopilotKit/CopilotKit/pull/8919)), and one brand-new PR arrived today ([#8924](https://redirect.github.com/CopilotKit/CopilotKit/pull/8924)). Overall health is good — broad contributor diversity (9+ distinct external authors) and fast bug-to-fix turnaround — though the aging docs PR stack (some PRs 40+ days old) and absence of a release are watch items.

## 2. Releases

No new releases were recorded in this reporting window.

## 3. Project Progress

**Closed in the window (2):**
- [#8906](https://redirect.github.com/CopilotKit/CopilotKit/pull/8906) — `fix(runtime)`: keep runner messages below Intelligence's size limit. Addressed event loss when a run exceeded Platform's per-message cap (dropped messages / refused connections); the runner now chunks oversized event streams. Closed 2026-12-23 (data does not distinguish merged vs. rejected).
- [#8916](https://redirect.github.com/CopilotKit/CopilotKit/pull/8916) — `fix(channels-core)`: `ttlMs: 0` expiry fix, closed and superseded by the author's follow-up [#8917](https://redirect.github.com/CopilotKit/CopilotKit/pull/8917).

**Advancing (open, active):**
- **Generative UI correctness** — [#8924](https://redirect.github.com/CopilotKit/CopilotKit/pull/8924) (new today) makes generative UI render for direct `agent.runAgent()` runs, diagnosing two divergent code paths where chat-initiated runs fire `onAgentRunStarted` but programmatic runs don't (references [#8129](https://redirect.github.com/CopilotKit/CopilotKit/issues/8129)).
- **Error-handling hardening** — [#8922](https://redirect.github.com/CopilotKit/CopilotKit/pull/8922) (fixes #8921: re-invoke the model after frontend tool handler errors), [#8919](https://redirect.github.com/CopilotKit/CopilotKit/pull/8919) (fixes #8918: send `null` when a server tool returns nothing), [#8896](https://redirect.github.com/CopilotKit/CopilotKit/pull/8896) (keep a thread usable after a tool call with no result).
- **Runtime/infra resilience** — [#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811) (bump `@ag-ui/langgraph` to 0.0.49 to fix premature `RUN_FINISHED` on early stream close), [#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686) (self-hosted runtime should skip Intelligence on malformed keys and stop retrying refused handshakes).
- **Breaking refactor in flight** — [#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821) moves the shared MCP Apps host into core, unifying React/Vue/Angular integrations and removing a standalone package.
- **Python ecosystem** — [#8923](https://redirect.github.com/CopilotKit/CopilotKit/pull/8923) removes orjson from the adapter and raises LangChain/LangGraph/LangSmith version floors.
- **Docs modernization** — the large stack remains active: [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) (preview-only umbrella), [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) (per-framework quickstarts), [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) (search ranking), plus [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456), [#8543](https://redirect.github.com/CopilotKit/CopilotKit/pull/8543), [#8382](https://redirect.github.com/CopilotKit/CopilotKit/pull/8382), [#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354), [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309), [#8598](https://redirect.github.com/CopilotKit/CopilotKit/pull/8598).

## 4. Community Hot Topics

*(PR comment counts unavailable in this dataset; ranked by issue comments and activity.)*

- **[#8899](https://redirect.github.com/CopilotKit/CopilotKit/issues/8899)** (2 comments) — Render A2UI surfaces from an interrupt and resume the paused tool. A user running CopilotKit + Mastra + AG-UI + A2UI wants a tool to pause, render an A2UI card, wait for user input, and resume *that same tool* with the answer. **Underlying need:** a first-class tool-level interrupt/resume HITL primitive, not just message-level human-in-the-loop. Squarely aligned with CopilotKit's visible A2UI investment (see [#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354)).
- **[#8898](https://redirect.github.com/CopilotKit/CopilotKit/issues/8898)** (2 comments) — Clear a single thread from `InMemoryAgentRunner`. A v2-runtime self-hoster (no Intelligence) storing thread history in their own DB needs per-thread deletion. **Underlying need:** thread lifecycle management APIs for self-hosted runners.

**Theme:** v2-runtime adopters using CopilotKit as an orchestration layer over their own storage and external agent frameworks (Mastra, AG-UI, A2UI) are hitting lifecycle and error-resume gaps.

## 5. Bugs & Stability

Ranked by severity:

1. **High — [#8918](https://redirect.github.com/CopilotKit/CopilotKit/issues/8918):** Server tool returning nothing crashes the entire run with a `ZodError` — `JSON.stringify(undefined)` yields `undefined`, the `TOOL_CALL_RESULT` event fails validation, and the run dies with no user reply. Fire-and-forget tools are a very common pattern, so impact is broad. **Fix PR exists:** [#8919](https://redirect.github.com/CopilotKit/CopilotKit/pull/8919). Related: [#8896](https://redirect.github.com/CopilotKit/CopilotKit/pull/8896) (thread permanently poisoned after a resultless tool call; fix open).
2. **High — [#8921](https://redirect.github.com/CopilotKit/CopilotKit/issues/8921):** Frontend tool handler throws → run ends with `finishReason: "tool-calls"`, no model re-invocation, no reply. Documentation and the generative UI sample claim the opposite behavior, compounding the impact. **Fix PR exists:** [#8922](https://redirect.github.com/CopilotKit/CopilotKit/pull/8922).
3. **High (silent data loss) — [#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811):** `@ag-ui/langgraph` 0.0.46 reports `RUN_FINISHED` before the final LangGraph state arrives when the stream closes early; fix (dep bump to 0.0.49) is open.
4. **Medium (ops/cost) — [#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686):** Self-hosted runtimes with placeholder keys retry the managed Intelligence gateway ~112k times/day indefinitely (403 every handshake, observed for 2 months). Fix PR open: detect malformed keys, run without Intelligence, stop retrying refusals.
5. **Low — [#8917](https://redirect.github.com/CopilotKit/CopilotKit/pull/8917):** `MemoryStore.kv.set()` / `list.append()` treat explicit `ttlMs: 0` as "no expiry" instead of "already expired" (falsy-zero bug). Fix open; supersedes closed [#8916](https://redirect.github.com/CopilotKit/CopilotKit/pull/8916).

**Pattern:** a cluster of bugs around empty/failed tool results terminating runs and poisoning threads — the runtime's error path is the current soft spot, and community fixes are converging on it (#8896, #8919, #8922).

## 6. Feature Requests & Roadmap Signals

- **A2UI interrupt + tool resume ([#8899](https://redirect.github.com/CopilotKit/CopilotKit/issues/8899))** — Strong candidate for the next minor release given the active A2UI documentation investment ([#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354)) and CopilotKit's HITL focus; likely lands as a runtime + frontend integration.
- **Per-thread deletion on `InMemoryAgentRunner` ([#8898](https://redirect.github.com/CopilotKit/CopilotKit/issues/8898))** — Small API surface that complements the thread-usability work in [#8896](https://redirect.github.com/CopilotKit/CopilotKit/pull/8896); likely quick to land.
- **Signals from the PR flow:**
  - MCP extensibility ([#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821) consolidating MCP Apps into core) points to deeper first-class MCP app support.
  - Framework parity push ([#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486): real quickstarts for every Vue/Angular/RN/React-SPA combo) signals deliberate multi-framework expansion.
  - Programmatic-run parity ([#8924](https://redirect.github.com/CopilotKit/CopilotKit/pull/8924)) closes an API-surface gap for apps driving agents outside of `CopilotChat`.
  - Self-hosting maturity ([#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686), [#8906](https://redirect.github.com/CopilotKit/CopilotKit/pull/8906)) shows sustained attention to self-hosted/managed-gateway interop.

## 7. User Feedback Summary

**Pain points:**
- **Silent failures** — users receive no reply when tools fail or return nothing ([#8921](https://redirect.github.com/CopilotKit/CopilotKit/issues/8921), [#8918](https://redirect.github.com/CopilotKit/CopilotKit/issues/8918), [#8896](https://redirect.github.com/CopilotKit/CopilotKit/pull/8896)) — the worst failure mode for a chat UX, and one that contradicts the docs.
- **Docs drift and discoverability** — documentation describing behavior the runtime doesn't implement (#8921), poor site search ([#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)), wrong content shown for framework combos ([#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)), broken links ([#8598](https://redirect.github.com/CopilotKit/CopilotKit/pull/8598)), and quickstart setup gaps ([#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)).
- **Self-hosting friction** — runaway gateway retries with dummy keys ([#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686)); missing thread lifecycle primitives ([#8898](https://redirect.github.com/CopilotKit/CopilotKit/issues/8898)).

**Use cases observed:** CopilotKit as frontend/orchestration over Mastra, AG-UI, and LangGraph backends; A2UI generative surfaces; self-hosted v2 runtime with custom `InMemoryAgentRunner` subclasses and own database; Vue, Angular, and React Native frontends; Python LangGraph starters.

**Tone:** engaged and constructive — external contributors file well-reproduced bugs and attach same-day fix PRs (wangentong50-cmyk, chiliec). Mild frustration surfaces where docs and code disagree. Today's contributor diversity (ykakade, jpr5, dustywusty, contextablemark, abhiramshaji-cyber, akachi11, JuanFKurucz, chiliec, wangentong50-cmyk) is a strong health indicator.

## 8. Backlog Watch

**Long-open PRs needing maintainer attention (age as of 2026-12-24):**
- [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) — **44 days** (Python quickstart fixes, including security-relevant fail-closed auth guidance).
- [#8354](https://redirect.github.com/CopilotKit/CopilotKit/pull/8354) — **43 days** (Python A2UI auto-injection docs, incl. shared-deployment auth caveats).
- [#8382](https://redirect.github.com/CopilotKit/CopilotKit/pull/8382) — **42 days** (Vue built-in tool guide fix).
- [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) / [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) — **37 days** (search ranking; Vue delegation log).
- [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) / [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) — **35 days** (docs stack preview — explicitly "do not merge" — and per-framework quickstarts). The entire 7-PR stack is gated on sequential review; risk of rebase burden grows with age.
- [#8543](https://redirect.github.com/CopilotKit/CopilotKit/pull/8543) — **31 days**; [#8598](https://redirect.github.com/CopilotKit/CopilotKit/pull/8598) — **26 days** (a trivial link fix still unmerged).
- [#8686](https://redirect.github.com/CopilotKit/CopilotKit/pull/8686) — **17 days**; high operational impact for self-hosters (112k failed handshakes/day reported) — deserves prioritization.
- [#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821) — **9 days**; breaking refactor whose merge timing will affect downstream consumers.

**Issues awaiting triage:** [#8899](https://redirect.github.com/CopilotKit/CopilotKit/issues/8899) and [#8898](https://redirect.github.com/CopilotKit/CopilotKit/issues/8898) (both 2 days old, 2 comments each) — early-stage discussion with no visible resolution path yet.

**Outlook:** with #8906 closed and #8919, #8922, #8896, #8917 pending, a patch release consolidating runtime error-handling fixes appears to be accumulating — watch for a release once the tool-result error-path cluster lands.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/linqinghao/agents-radar).*