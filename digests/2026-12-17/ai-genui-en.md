# Generative UI Ecosystem Digest 2026-12-17

> Issues: 48 | PRs: 102 | Projects covered: 4 | Generated: 2026-12-17 05:06 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report — Generative UI Ecosystem
**Snapshot date: 2026-12-17 | Projects: a2ui, OpenUI, json-render, CopilotKit**

---

## 1. Ecosystem Overview

The generative UI ecosystem is converging on a shared architectural thesis — *models emit structured UI specifications that renderers execute safely* — while diverging sharply on where each project sits in the stack. All four projects show active engineering today with zero releases cut, indicating a coordinated pre-release hardening phase across the ecosystem rather than feature-launch mode. The dominant engineering theme is **defensive robustness against model-generated output**: parser tolerance, resource budgets, and streaming correctness appear in every project's work queue. Community signals show a maturing market — enterprise concerns (security audits, self-hosting, framework migrations) coexist with foundational language-design asks (modularity, time-based state, session resumption).

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Merged/Closed PRs | Release Status |
|---|---|---|---|---|
| **a2ui** | 42 active; 11 closed; new items incl. first `[v1.1]` proposal (#4836) | 50 active; 33 open | 17 | None — Foundation Catalog v1 (7 PRs) and Angular selectors unreleased; Python CI on `main` is red |
| **OpenUI** | 4 new (100% enhancements, zero bugs); 0 comments | 17 active; 13 open | 4 | None — Changesets release PR [#1992](https://redirect.github.com/thesysdev/openui/pull/1992) queued, npm release imminent |
| **json-render** | 0 active; 0 new | 18 active; 9 open | 9 | None — 9 merged PRs unreleased (accumulating release debt, incl. full MCP stack) |
| **CopilotKit** | 0 new; 2 closed (incl. 9-month-old #3463) | 17 active; 16 open | 1 | None — patch/minor bundling predicted (react-core fixes, HITL `followUp`, security bumps) |

**Volume leader:** a2ui (92 active items). **Merge velocity leader:** json-render (9 of 18 PRs closed, all from one author). **Issue-flow outlier:** OpenUI — all enhancement requests, no defects filed.

---

## 3. Shared Feature Directions

| Direction | Projects & Evidence |
|---|---|
| **Robustness against model-generated output** | a2ui: #4609 (~19% of LLM outputs fail on kebab-case ids), #4619 (silent Express truncation), #4236 (ReDoS). OpenUI: #1990 (exponential parse on cyclic refs), #1991 (prose "notes" swallow statements). json-render: #611 (trailing `}`/`]` dropped), #576 (JSON-stringified `spec` args). The ecosystem-wide assumption: **LLM output is adversarial input.** |
| **Streaming correctness / progressive rendering** | a2ui: #4627 (statement-order rule so streamed UIs render before stream end), #4619. json-render: #614 (repeat lists render empty until stream completes), #611. Both treat partial-input rendering as a first-class correctness requirement, not an optimization. |
| **Resource bounds & security for untrusted UI** | a2ui: #2420 (unbounded DataModel indices → payload amplification, 112 days open), #4837 (ReDoS). json-render: render/diagnostic budgets (#583–#585), prototype-pollution hardening (#571). CopilotKit: Aikido findings cleared (#8838), fail-closed auth (#8309). |
| **MCP / agentic tool integration** | json-render: 5-PR MCP schema stack (#575–#585) fixing Gemini/OpenAI tool-calling, plus `readOnlyHint` (#616). OpenUI: agent onboarding via `openui create` (#1986). a2ui: `@a2ui/agent` packages, A2A. CopilotKit: AG-UI protocol, Teams channel. |
| **Component catalogs as the model↔renderer contract** | a2ui: Foundation Catalog v1 (26 components, 31 functions, strict schema). json-render: catalog-derived prompt examples (#612) and section-registry prompts (#608). OpenUI: component statements in OpenUI Lang. |
| **State persistence across sessions/threads** | a2ui: #4620 (P1, most-commented — RendererState rebuild for reconnecting clients). OpenUI: #2000 (supermemory.ai cookbook — returning-guest memory). |

---

## 4. Differentiation Analysis

**a2ui — the protocol layer.** Spec-first, conformance-audited, versioned (v0.8→v1.0→v1.1 planning), with multi-language implementations (TypeScript, Python, Dart/Flutter) and cross-framework renderers (Angular, React). Its differentiator is *interchange standardization* — including a deprecation path across protocol versions — targeting ecosystem interop rather than a single product. Weakness: v0.9/v1.0 fragmentation (#4346, #4704, #4009) is its self-inflicted complexity.

**OpenUI — the language + platform.** A DSL (OpenUI Lang) plus hosted Cloud (THESYS API) with server-side generation (#1730 one-request dashboards). Uniquely pushing **device reach** via the Swift renderer and WidgetKit split (#1985). Its frontier problems are language-design-level: modularity (#2001, >30 statements breaks down) and time-based state (#1995). Commercial platform with partner ecosystem signals.

**json-render — the embeddable library.** JSON-spec + streaming patches for React/RSC/Svelte/Ink/terminal, consumed via MCP tools in agent pipelines. Deepest investment in *bounded validation* (budgets on every surface) and multi-provider tool-calling compatibility. Narrowest community, deepest per-PR engineering density.

**CopilotKit — the application framework.** Full-stack copilot construction: HITL workflows (#8824 `followUp` override), channels (Teams Adaptive Cards #8842), and enterprise ops (Spring Boot 4.2 migration #8840, Helm guidance #8843). The only project in maintenance-and-hardening phase rather than spec-formation phase. Notable: it links the A2UI Canvas demo (#8841) — early cross-project interop.

**Target users:** a2ui → framework/agent builders needing a neutral protocol; OpenUI → app developers on a managed platform; json-render → React-centric teams embedding generative UI in existing products; CopilotKit → product teams shipping production copilots.

---

## 5. Community Momentum & Maturity

- **Highest raw momentum: a2ui.** 92 active items, an externally-contributed 7-PR feature series (ditman's Foundation Catalog), same-day first-response triage, and same-week closure of a spec audit (filed Dec 14, closed Dec 16). Its agent-driven feedback loop (`agent-detected-friction` labels — running its own samples through agents) is the ecosystem's most innovative QA mechanism. Caveats: P1 #2420 aging 112 days in triage, red Python CI.
- **Broadest contributor base: CopilotKit.** ~10 distinct authors today including external and first-time contributors plus AI-assisted PRs; zero new issues signals stability, but the 9-month lifetime of upgrade-crash #3463 and a 3-month-old unreviewed PR (#7209) flag triage-latency risk at scale.
- **Most constructive issue flow: OpenUI.** Zero bug reports, four well-scoped design proposals, and vendor-initiated partnership (supermemory.ai) — adoption depth with maturity gaps. Feature-PR review latency (~20 days, per #1730) is the constraint.
- **Fastest merge velocity, weakest community: json-render.** 9 merges in 24h, but 89% of activity from one author (`lahfir`) and a completely silent issue channel — a bus-factor outlier that bears monitoring.

**Maturity spectrum:** CopilotKit (production maintenance) → OpenUI (commercial iteration) → a2ui (rapid spec-driven growth) → json-render (early, production-serious).

---

## 6. Trend Signals

1. **"LLM output is untrusted input" is now doctrine.** Every project is hardening ingestion: trailing-delimiter stripping (json-render #611), prose-note tolerance (OpenUI #1991), id-rule codification into schemas (a2ui #4609), ReDoS guards (a2ui #4837). Developers building generative UI should budget for tolerant parsing, bounded resources, and explicit diagnostics from day one.
2. **Component catalogs + JSON specs + streaming patches are the emerging canonical architecture** — visible independently in a2ui (Foundation Catalog), json-render (catalog schemas), and OpenUI (Lang components). This is convergent validation of the pattern.
3. **MCP is the distribution surface.** json-render's multi-provider schema compatibility work (#578 fixed Gemini *and* OpenAI tool-calling) is a preview of integration cost every project will pay.
4. **Progressive rendering correctness is a competitive differentiator.** Empty-until-finished lists (json-render #614) and render-nothing-until-stream-ends (a2ui #4627) directly undermine perceived quality of agentic UIs.
5. **Session resumability and cross-thread memory are the next frontier** (a2ui #4620, OpenUI #2000) — the gap between demo chat UIs and production apps.
6. **Renderers are escaping the browser:** WidgetKit (OpenUI), Flutter (a2ui), terminal/Ink and RSC (json-render), Teams Adaptive Cards (CopilotKit). Plan for multi-target rendering contracts.
7. **Dogfooding agents for QA:** both a2ui (`agent-detected-friction`) and OpenUI (#1986, agents instructed to self-serve API keys) are optimizing onboarding *for coding agents* — a leading indicator of how the next generation of users (agents) will evaluate these tools.
8. **Release discipline warning:** 3 of 4 projects hold meaningful unreleased fix sets (json-render: 9 merged PRs banked; OpenUI: release PR waiting; a2ui: unreleased catalog). If you're consuming these libraries today, known-correctness fixes may not be on npm yet — pin and track merge queues.

---

## Per-Project Reports

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui Project Digest — 2026-12-17

## 1. Today's Overview

a2ui is in a high-velocity phase: 92 items were active in the last 24 hours (42 issues, 50 PRs), with 33 PRs open, 17 merged/closed, and 11 issues closed — clearly elevated activity for this repository. The day's dominant event is the launch of the TypeScript implementation of the **Foundation Catalog v1** (schema `v1.0.0-alpha.12`): contributor **ditman** opened seven interlocking PRs covering the package scaffold, 31 client-side functions, all 26 components, and an interactive demo gallery. In parallel, the spec/conformance audit filed by gspencergoog on Dec 14 has been largely resolved (P1 issues #4773, #4781, #4778 closed within ~48 hours), and the samples-refresh program landed its tooling follow-ups. No release was cut despite the heavy merge traffic, so the Foundation Catalog and Angular selector work remain unreleased. Overall health is **strong** — responsive maintainers, broad external contribution, and automated triage — offset by aging P1 bugs, documentation drift, and a currently-red Python CI on `main`.

## 2. Project Progress

**Merged/closed PRs (last 24h):**
- [#4848](https://redirect.github.com/a2ui-project/a2ui/pull/4848) — feat(site): publish the Foundation catalog schema at its catalogId URI (opened and closed same-day), making the canonical catalog JSON resolvable on a2ui.org.
- [#4177](https://redirect.github.com/a2ui-project/a2ui/pull/4177) — refactor(samples): Flutter restaurant finder moved off the deprecated `genui`/`genui_a2a` packages onto the A2UI Dart packages (closed after ~5 weeks; completes the repo migration).
- [#4178](https://redirect.github.com/a2ui-project/a2ui/pull/4178) — fix(samples): VegaChart sample given a single v0.9 catalog, unblocking its failing tests (related issue [#4834](https://redirect.github.com/a2ui-project/a2ui/issues/4834) also closed).
- [#4845](https://redirect.github.com/a2ui-project/a2ui/pull/4845) — docs(skills): samples refresh now routes new samples to A2UI Labs; closes [#4183](https://redirect.github.com/a2ui-project/a2ui/issues/4183).
- [#4841](https://redirect.github.com/a2ui-project/a2ui/pull/4841) — docs(samples): samples-refresh findings are now auto-labeled `P2` + `agent-detected-friction` (11 issues on Dec 16).

**Features advanced (open PRs):**
- **Foundation Catalog v1 series (ditman):** [#4852](https://redirect.github.com/a2ui-project/a2ui/pull/4852) scaffold/runtime base/semantic tokens/icons → [#4853](https://redirect.github.com/a2ui-project/a2ui/pull/4853) 31 catalog functions → [#4854](https://redirect.github.com/a2ui-project/a2ui/pull/4854) layout/content/action components → [#4855](https://redirect.github.com/a2ui-project/a2ui/pull/4855) selection/choice inputs → [#4856](https://redirect.github.com/a2ui-project/a2ui/pull/4856) text/range/temporal inputs → [#4857](https://redirect.github.com/a2ui-project/a2ui/pull/4857) surfaces, 26-component parity, Angular/React integration tests → [#4858](https://redirect.github.com/a2ui-project/a2ui/pull/4858) interactive demo gallery.
- **Angular modernization (josemontespg):** [#4861](https://redirect.github.com/a2ui-project/a2ui/pull/4861) `<a2ui-surface>` selector and [#4862](https://redirect.github.com/a2ui-project/a2ui/pull/4862) `<a2ui-component-host>` selector (implementing [#4009](https://redirect.github.com/a2ui-project/a2ui/issues/4009), keeping v0.9 names as deprecated aliases); [#4860](https://redirect.github.com/a2ui-project/a2ui/pull/4860) documents v0.8 adapter scope in the PyPI README.
- **Stability:** [#4837](https://redirect.github.com/a2ui-project/a2ui/pull/4837) hardens `analyzeRegex` against ReDoS (fixes [#4236](https://redirect.github.com/a2ui-project/a2ui/issues/4236)).
- **CI/docs:** [#4866](https://redirect.github.com/a2ui-project/a2ui/pull/4866) repairs the broken F-AGT-54 blueprint anchor failing Python CI on `main` since #4819; [#4867](https://redirect.github.com/a2ui-project/a2ui/pull/4867) fixes Flutter beta 3.52.0-0.1.pre lints; [#4868](https://redirect.github.com/a2ui-project/a2ui/pull/4868) clarifies `formatString` validation timing (follows [#4788](https://redirect.github.com/a2ui-project/a2ui/issues/4788)).

## 3. Community Hot Topics

1. [#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620) (10 comments, P1) — **RendererState rebuild for reconnecting/late-joining renderers.** The most-discussed open issue. Underlying need: session resumability — a page reload or late-joining client must be able to reconstruct the agent-held surface state; essential for production chat/canvas apps.
2. [#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420) (5 comments, P1, open since Aug) — **DataModel accepts unbounded list indices** (`/items/999999999`); sparse writes are cheap but JSON serialization amplifies the payload. Underlying need: input bounds/quotas to make untrusted agent output safe.
3. [#4623](https://redirect.github.com/a2ui-project/a2ui/issues/4623) (5 comments, P2) — all renderer-function failures collapse into `EXECUTION_ERROR`; authors want to choose error codes. Need: an error taxonomy for programmatic handling.
4. [#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627) (5 comments, P2) — the Express prompt has no statement-order rule, so streamed answers that define `root` last show nothing until the stream ends. Need: streaming-first progressive rendering.
5. [#4009](https://redirect.github.com/a2ui-project/a2ui/issues/4009) (4 comments, P1) — Angular `<a2ui-surface>` selector across protocol versions; now matched by PRs #4861/#4862. Need: version-neutral framework ergonomics.
6. [#4836](https://redirect.github.com/a2ui-project/a2ui/issues/4836) (3 comments, new) — first explicitly `[v1.1]` proposal: allow `@call`/`@path` expressions directly in `dataModel`, evaluated renderer-side. Signals early v1.1 planning toward reactive data models with less agent-side plumbing.

## 4. Bugs & Stability

| Rank | Issue | Severity | Status | Fix |
|---|---|---|---|---|
| 1 | [#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420) DataModel unbounded indices → payload amplification | P1 | Open ~112 days, needs-triage | None |
| 2 | [#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619) `parseResponse` silent on truncated Express blocks (e.g., `max_tokens` cutoff) | P1 | Open, needs-team-input | None |
| 3 | [#4236](https://redirect.github.com/a2ui-project/a2ui/issues/4236) ReDoS: `(a?){1000}a{1000}` hangs the renderer | P2 | Open since Nov 14 | [PR #4837](https://redirect.github.com/a2ui-project/a2ui/pull/4837) open |
| 4 | [#4832](https://redirect.github.com/a2ui-project/a2ui/issues/4832) Python `RendererState` rollback doesn't restore `@metadata` (new) | P2 | Open | None |
| 5 | [#4346](https://redirect.github.com/a2ui-project/a2ui/issues/4346) v0.9 `"path"`/`"call"` keys accepted in v1.0 strict mode, rendered as literal objects | P2 | Open since Nov 21, needs review | None |
| 6 | [#4704](https://redirect.github.com/a2ui-project/a2ui/issues/4704) `MessageProcessorOptions.version` defaults to v0.9 in the v1.0 era | P2 | Open | None |
| 7 | [#4495](https://redirect.github.com/a2ui-project/a2ui/issues/4495) `@a2ui/agent` pulls Node `fs`/`path`, breaking browser/edge imports | P2 | Open since Dec 1 | None |
| 8 | [#3000](https://redirect.github.com/a2ui-project/a2ui/issues/3000) Slider lacks `step`; a 0–1 slider has only its endpoints | P2 | Open ~75 days | None |
| 9 | [#4609](https://redirect.github.com/a2ui-project/a2ui/issues/4609) UAX #31 id rule missing from JSON schema/eval prompt — ~19% of LLM outputs fail on kebab-case ids | Spec/eval gap | Open | None |

**Infra note:** Python CI on `main` is red (broken blueprint anchor since #4819); fix PR [#4866](https://redirect.github.com/a2ui-project/a2ui/pull/4866) filed today.

**Resolved within the last day:** [#4773](https://redirect.github.com/a2ui-project/a2ui/issues/4773) (P1, action schema alignment), [#4781](https://redirect.github.com/a2ui-project/a2ui/issues/4781) (P1, coercion contradictions), [#4778](https://redirect.github.com/a2ui-project/a2ui/issues/4778) (P1, `requiresUserActivation` rule), [#4795](https://redirect.github.com/a2ui-project/a2ui/issues/4795) (root combinators), [#4834](https://redirect.github.com/a2ui-project/a2ui/issues/4834) (VegaChart SLO line), [#4188](https://redirect.github.com/a2ui-project/a2ui/issues/4188) (`json_schema_builder` `$id` crash), [#4805](https://redirect.github.com/a2ui-project/a2ui/issues/4805) (spec docs), [#4183](https://redirect.github.com/a2ui-project/a2ui/issues/4183). The rapid closure of the Dec-14 spec audit demonstrates same-week spec stewardship.

## 5. Feature Requests & Roadmap Signals

- **Foundation Catalog v1** (7 PRs in flight) is clearly the next release's centerpiece: a Lit-free, 26-component, 31-function baseline catalog with Angular/React integration and a live demo.
- **v1.1 signals:** [#4836](https://redirect.github.com/a2ui-project/a2ui/issues/4836) is the first `[v1.1]`-tagged item; expect dataModel reactivity to anchor the v1.1 discussion.
- **Session recovery:** [#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620) (P1, most-commented) — a state-rebuild API for reconnecting renderers.
- **Express streaming robustness cluster** (mogera551): [#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619), [#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627), [#4623](https://redirect.github.com/a2ui-project/a2ui/issues/4623) — truncation detection, statement ordering, error codes.
- **API simplification track** (new today, `a: api-simplicity`): [#4864](https://redirect.github.com/a2ui-project/a2ui/issues/4864) Lit-free universal Web Component APIs, [#4865](https://redirect.github.com/a2ui-project/a2ui/issues/4865) prop-presence checks on `ComponentNode`.
- **Prediction:** the next release bundles `@a2ui/catalog-foundation`, the Angular selector rename (#4861/#4862), and ReDoS hardening (#4837); v1.1 planning starts around dataModel expressions.

## 6. User Feedback Summary

**Pain points (recurring):**
- **Documentation drift** is the top friction source: [#4699](https://redirect.github.com/a2ui-project/a2ui/issues/4699) (Angular README renders nothing for v1.0), [#4698](https://redirect.github.com/a2ui-project/a2ui/issues/4698) (docs wrongly claim Express doesn't stream), [#4700](https://redirect.github.com/a2ui-project/a2ui/issues/4700) (TS/React README errors). Notably labeled `agent-detected-friction` — the project runs its own samples through agents and files what breaks, a strong feedback loop, but the backlog shows docs lagging code.
- **v0.9/v1.0 fragmentation** confuses users: [#4704](https://redirect.github.com/a2ui-project/a2ui/issues/4704), [#4346](https://redirect.github.com/a2ui-project/a2ui/issues/4346), [#4009](https://redirect.github.com/a2ui-project/a2ui/issues/4009).
- **Runtime portability:** [#4495](https://redirect.github.com/a2ui-project/a2ui/issues/4495) blocks browser/edge use of `@a2ui/agent`.
- **LLM authoring friction:** [#4609](https://redirect.github.com/a2ui-project/a2ui/issues/4609) — ~19% of model-generated outputs fail on kebab-case ids because the rule exists only in prose, which directly undermines the project's core premise (agents authoring UIs).

**Positive signals:** high-quality external bug reports (mogera551, wrenj, jacobsimionato, retz8, AndreAlmeidaDC); spec discrepancies filed Dec 14 closed by Dec 16; same-day first-line triage on nearly all new issues.

## 7. Backlog Watch

- [#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420) — **P1, open ~112 days, no fix PR, still in triage.** The oldest and most serious open bug (payload amplification). Highest priority for maintainer attention.
- [#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620) — P1, 10 comments, `needs-team-input` since Dec 5; the most-discussed open issue awaits a design decision.
- [#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619) — P1, `needs-team-input`; silent Express truncation.
- [#3000](https://redirect.github.com/a2ui-project/a2ui/issues/3000) — P2, ~75 days in triage; a small, user-visible slider fix.
- [#4346](https://redirect.github.com/a2ui-project/a2ui/issues/4346) (since Nov 21) and [#4495](https://redirect.github.com/a2ui-project/a2ui/issues/4495) (since Dec 1) — validation and browser-compatibility gaps with no PRs.
- [#4699](https://redirect.github.com/a2ui-project/a2ui/issues/4699) / [#4698](https://redirect.github.com/a2ui-project/a2ui/issues/4698) / [#4700](https://redirect.github.com/a2ui-project/a2ui/issues/4700) / [#4705](https://redirect.github.com/a2ui-project/a2ui/issues/4705) — P2 docs/tooling-coverage items queued since Dec 9, unfixed.
- [PR #3754](https://redirect.github.com/a2ui-project/a2ui/pull/3754) — nightly CI with auto-filed failures, open ~49 days; worth accelerating given `main`'s Python CI is currently red.

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI Project Digest — 2026-12-17

**Repository:** [thesysdev/openui](https://github.com/thesysdev/openui)

---

## 1. Today's Overview

OpenUI shows sustained, fix-heavy momentum: 17 PRs saw activity in the last 24h (13 open, 4 closed) versus 4 new open issues, and no new releases. Engineering effort clusters around three themes: hardening the OpenUI Lang parser (three separate `lang-core` fix PRs), extending the Swift renderer toward WidgetKit support, and docs/Cloud polish. Notably, 100% of the new issue intake is enhancement requests — zero new defect reports — while all bugs surfaced through fix PRs from contributors. An open Changesets version PR ([#1992](https://redirect.github.com/thesysdev/openui/pull/1992)) signals a npm release is queued but not yet cut. Overall health: active and stable, with parser robustness against model-generated programs as the most visible risk area.

*(Releases: none in the reporting window; npm publishing is handled via Changesets — see Backlog Watch.)*

## 2. Project Progress

**Closed in the last 24h (4 PRs):**

- [#1730](https://redirect.github.com/thesysdev/openui/pull/1730) — `feat(server)`: `toolChoice: "none"` for `defineDashboard`, enabling full dashboard construction in a single request without executing tools first. Open since 2026-11-26 (~3 weeks); this closure unblocks a meaningful server-side capability.
- [#1986](https://redirect.github.com/thesysdev/openui/pull/1986) — `templates + cli`: coding agents (via `openui create`) now get explicit instructions to run `generate-api-key` themselves, closing an onboarding gap where agents reported apps "ready" without a valid `THESYS_API_KEY`.
- [#1994](https://redirect.github.com/thesysdev/openui/pull/1994) — `docs`: all `defineDashboard` snippets using `google/gemini-4-neon-free` now recommend `reasoningEffort: "low"`.
- [#1993](https://redirect.github.com/thesysdev/openui/pull/1993) — `docs(cloud)`: verify step added to the Reliability setup prompt.

**Open and advancing:**

- [#1985](https://redirect.github.com/thesysdev/openui/pull/1985) — Swift: splits app-only products (live chat view + controls) from the renderer, adds synchronous snapshots and host press handling. This is the architectural enabler for WidgetKit widget extensions. Updated today.
- [#1990](https://redirect.github.com/thesysdev/openui/pull/1990) — `fix(lang-core)`: eliminates exponential parse time/heap growth on unresolved or cyclic references (memoized statement sharing). Fixes [#1980](https://redirect.github.com/thesysdev/openui/issues/1980).
- [#1991](https://redirect.github.com/thesysdev/openui/pull/1991) — `fix(lang-core)`: model prose "notes" no longer swallow subsequent statements during tokenization. Related to [#1978](https://redirect.github.com/thesysdev/openui/issues/1978).
- [#1999](https://redirect.github.com/thesysdev/openui/pull/1999) — `fix(langchain)`: migrates `@openuidev/langchain` off deprecated LangGraph v2 event endpoints onto `runs/stream`, removing a future breakage risk.
- [#1974](https://redirect.github.com/thesysdev/openui/pull/1974) — `fix(lang-core, py-server)`: spec `promptOptions` now sent as `systemPromptOptions`, fixing Cloud 400 rejections.

## 3. Community Hot Topics

All four issues were created 2026-12-16 with **0 comments and 0 reactions** — too fresh to have discussion threads. Activity ranking is therefore based on recency and strategic weight; underlying needs analysis:

- [#2001](https://redirect.github.com/thesysdev/openui/issues/2001) — Multi-file OpenUI Lang programs. A user building a full app shell (tabs, lists, ~10 card types) reports single-file programs exceeding 30 statements, with `@Each` as a breaking point. **Underlying need:** OpenUI is being pushed from "one chat reply" toward real application authoring; the language needs modularity.
- [#2000](https://redirect.github.com/thesysdev/openui/issues/2000) — Cookbook proposal from **supermemory.ai** (vendor-initiated, following DMs with a maintainer): a booking assistant that remembers returning guests via their memory API. **Underlying need:** cross-thread agent memory is a felt gap; partner interest signals ecosystem traction.
- [#1995](https://redirect.github.com/thesysdev/openui/issues/1995) — Built-in `Timer` statement for time-based UI state (e.g., a checklist card that auto-closes after 30s). **Underlying need:** generated UIs currently cannot express time as a state source.
- [#1989](https://redirect.github.com/thesysdev/openui/issues/1989) — Stable item IDs in `@Each`. The Swift renderer keys rows by position, not identity, so expanding/reordering misplaces state. **Underlying need:** rendering correctness for dynamic lists, tightly coupled to the Swift work in PR #1985.

PRs with the freshest activity (updated 2026-12-17): [#1912](https://redirect.github.com/thesysdev/openui/pull/1912) and [#1985](https://redirect.github.com/thesysdev/openui/pull/1985).

## 4. Bugs & Stability

No new bug *issues* were filed today; all defects arrived via fix PRs. Ranked by severity:

| Rank | Bug | Severity | Fix status |
|---|---|---|---|
| 1 | [#1990](https://redirect.github.com/thesysdev/openui/pull/1990) — unresolved/cyclic refs cause exponential parse time and heap growth (fixes #1980) | **High** (pathological performance, effectively a parser DoS on adversarial/malformed source) | Fix PR open |
| 2 | [#1991](https://redirect.github.com/thesysdev/openui/pull/1991) — model-written notes swallow subsequent statements → silently truncated programs (rel. #1978) | **High** (correctness of model-generated output, the core use case) | Fix PR open |
| 3 | [#1974](https://redirect.github.com/thesysdev/openui/pull/1974) — spec `promptOptions` triggers Cloud 400 rejections | **Medium** (blocks `openui generate --spec` → Cloud flow) | Fix PR open |
| 4 | [#1998](https://redirect.github.com/thesysdev/openui/pull/1998) — unresolved `[n]` citation markers silently deleted from rendered text (data loss) | **Medium** | Fix PR open |
| 5 | [#1999](https://redirect.github.com/thesysdev/openui/pull/1999) — deprecated LangGraph streaming endpoints | **Medium** (time-bomb breakage) | Migration PR open |
| 6 | [#1997](https://redirect.github.com/thesysdev/openui/pull/1997) — examples show generic "An error occurred" instead of real chat errors | **Low** (DX/diagnostics) | Fix PR open |
| 7 | [#1953](https://redirect.github.com/thesysdev/openui/pull/1953) — Intelligent UI QA fixes: flashcard front on card change; bound fields (`$names[0]`, `$form.name`) now read/write correctly | **Low** | Fix PR open |

**Pattern worth flagging:** the top two bugs are both `lang-core` parser robustness failures triggered by *model-generated* source — the exact input OpenUI is built to consume. Every bug listed has an open fix PR, which is a strong responsiveness signal.

## 5. Feature Requests & Roadmap Signals

**Requested today:**
- Multi-file programs with named imports and parameterized statements ([#2001](https://redirect.github.com/thesysdev/openui/issues/2001)) — largest ask, a language-design-level change.
- Built-in `Timer` statement ([#1995](https://redirect.github.com/thesysdev/openui/issues/1995)).
- Stable item IDs in `@Each` ([#1989](https://redirect.github.com/thesysdev/openui/issues/1989)).
- supermemory-backed memory cookbook ([#2000](https://redirect.github.com/thesysdev/openui/issues/2000)).

**Roadmap signals from PR activity:** WidgetKit support via the Swift package split ([#1985](https://redirect.github.com/thesysdev/openui/pull/1985)); single-request dashboard builds now closed ([#1730](https://redirect.github.com/thesysdev/openui/pull/1730)); an imminent release indicated by the open Changesets PR ([#1992](https://redirect.github.com/thesysdev/openui/pull/1992)).

**Prediction for the next release:** merging #1992 would ship #1730 (one-request dashboards), #1986 (agent onboarding), and today's docs changes to npm. The parser fixes #1990/#1991 are strong candidates to land before the cut, given they gate release quality. #1989's fix likely rides along with the ongoing Swift work in #1985. #2001 and #1995 require language design decisions and are longer-horizon; #2000 is a low-cost, high-visibility cookbook that could land quickly if maintainers take up the vendor's offer.

## 6. User Feedback Summary

**Pain points (all actionable, all constructive in tone):**
- **Scale ceiling:** OpenUI Lang programs get unwieldy past ~30 statements for full-screen apps; users edit model output by hand and want modularity ([#2001](https://redirect.github.com/thesysdev/openui/issues/2001)).
- **Fragility of model output:** prose notes break the parser ([#1991](https://redirect.github.com/thesysdev/openui/pull/1991)); citation markers vanish from output ([#1998](https://redirect.github.com/thesysdev/openui/pull/1998)).
- **No time-based state:** generated UIs can't react to elapsed time ([#1995](https://redirect.github.com/thesysdev/openui/issues/1995)).
- **List identity bugs in Swift:** state misplacement on reorder/expand ([#1989](https://redirect.github.com/thesysdev/openui/issues/1989)).
- **No cross-thread memory:** booking assistants start blank for returning guests ([#2000](https://redirect.github.com/thesysdev/openui/issues/2000)).

**Use cases observed:** full application shells (tabs, lists, ~10 card types), booking assistants, self-closing checklists, analytics dashboards, coding-agent scaffolding via `openui create`.

**Sentiment:** no complaints or negativity in the window — every item is a feature request or a volunteered fix. Users are treating OpenUI as an application-authoring platform rather than a chat-UI toy, which indicates adoption depth but also exposes maturity gaps (modularity, time, memory, rendering identity).

## 7. Backlog Watch

- [#1912](https://redirect.github.com/thesysdev/openui/pull/1912) — community-contributed CLI tests, open **7 days** (since 2026-12-10) with no comments. Needs maintainer review, including a decision on its test-runner approach (it deliberately follows `node --test` over the Vitest suggested in #554).
- [#1848](https://redirect.github.com/thesysdev/openui/pull/1848) — Observability docs rebuild, open **11 days**, stacked on #1839. Aging docs PR.
- [#1953](https://redirect.github.com/thesysdev/openui/pull/1953) (open 3 days) and [#1974](https://redirect.github.com/thesysdev/openui/pull/1974) (open 2 days) — fix PRs awaiting review; #1974 unblocks a Cloud-blocking bug.
- [#1992](https://redirect.github.com/thesysdev/openui/pull/1992) — **Changesets release PR, created 2026-12-16 and waiting to merge.** This is the single highest-leverage maintainer action today: merging publishes packages to npm and would deliver the week's accumulated fixes.
- **Issue triage:** all four new issues (#1989, #1995, #2000, #2001) await first maintainer response — young (1 day), but #2000 involves an external partner awaiting follow-through on a DM commitment.
- **Review latency pattern:** #1730 took ~20 days from creation to closure, suggesting larger feature PRs queue for weeks — worth monitoring as contribution volume grows.

---

*Data basis: 4 issues and 17 PRs with activity in the 24h window ending 2026-12-17; 0 releases. Comment counts unavailable for PRs; reaction counts zero across all listed items.*

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render Project Digest — 2026-12-17

**Repo:** [vercel-labs/json-render](https://github.com/vercel-labs/json-render)

---

## 1. Today's Overview

json-render is in a state of high engineering velocity with minimal community-issue load: **18 PRs were updated in the last 24h (9 open, 9 merged/closed) against 0 issue updates and 0 new releases**. Activity is heavily concentrated in a single core contributor (`lahfir`, 16 of 18 PRs), complemented by two new community PRs (`SomSamantray`, `glennreyes`) and one merged community hardening PR (`ctate`). The work themes are consistent and mature: MCP tool-schema interoperability, resource-bounded validation, SpecStream parsing resilience, and Zod 4 compatibility. A notable health signal is the accumulating release debt — nine closed PRs with no version cut — suggesting fixes are banking up toward a meaningful release. Overall assessment: **active and healthy on the development axis, quiet on the community axis**.

---

## 2. Releases

No new releases today. None of the 9 merged/closed PRs in this window have shipped in a tagged version yet.

---

## 3. Project Progress

**Closed today (updated 2026-12-17):**

| PR | Change |
|---|---|
| [#582](https://redirect.github.com/vercel-labs/json-render/pull/582) | `fix(mcp)`: validate resolved image component props against catalog schemas, including repeat instances and custom registry components; adds SVG/PNG coverage |
| [#583](https://redirect.github.com/vercel-labs/json-render/pull/583) | `fix(image)`: charge repeated image props against shared render budgets, consistent with other elements |
| [#584](https://redirect.github.com/vercel-labs/json-render/pull/584) | `fix(chat)`: bound child-reference materialization work; cache source-shape validation across repeat scopes |
| [#585](https://redirect.github.com/vercel-labs/json-render/pull/585) | `fix(chat)`: bound MCP schema-validation diagnostics (limits schema dimensions, diagnostic budget); validated against 2,387 sandbox tests |

**Closed within the 24h window (2026-12-16):**

- **MCP flat-tree tool schema stack (#575–#578, a 4-part series, now fully landed):**
  - [#575](https://redirect.github.com/vercel-labs/json-render/pull/575): nullable catalog props made optional via `.prefault(null)`
  - [#576](https://redirect.github.com/vercel-labs/json-render/pull/576): accept JSON-stringified `spec` arguments from models
  - [#577](https://redirect.github.com/vercel-labs/json-render/pull/577): unwrap Zod union errors into actionable messages (working around `@modelcontextprotocol/server` dropping nested errors)
  - [#578](https://redirect.github.com/vercel-labs/json-render/pull/578): make flat-tree schemas acyclic and compact — fixed breakage in **Gemini and OpenAI tool calling**
- [#571](https://redirect.github.com/vercel-labs/json-render/pull/571) (by `ctate`): security hardening — `Object.hasOwn` for named character references (blocks `&constructor;`-style prototype pollution) and new `sanitizeTerminalUrl` used across ink/Link and tui/Text

**What advanced:** MCP interoperability with major providers is materially stronger; validation now has predictable resource bounds; terminal rendering got a security pass. The chat and image validation surfaces are now budget-guarded end-to-end.

---

## 4. Community Hot Topics

There is **no issue activity and no recorded comments/reactions on any PR** in this window, so traditional "hot topics" are absent. The community signal comes from two open external PRs:

- [#617](https://redirect.github.com/vercel-labs/json-render/pull/617) (SomSamantray) — `feat(react)`: pass element metadata (`{ key, type, repeatIndex? }`) to server components. **Underlying need:** server-component authors want element identity and repeat position to make rendering decisions — indicates adoption of json-render in RSC-based architectures.
- [#616](https://redirect.github.com/vercel-labs/json-render/pull/616) (glennreyes) — `fix(mcp)`: mark `render-ui`/`render-image` as read-only via `annotations.readOnlyHint`. **Underlying need:** MCP clients currently prompt for user confirmation on these tools because they look mutating; the fix removes friction for agentic UX. Small, well-scoped, high-leverage for MCP adoption.

---

## 5. Bugs & Stability

No bugs were *reported* today (0 issues), but several substantive bugs are documented in open fix PRs. Ranked by severity:

1. **[#614](https://redirect.github.com/vercel-labs/json-render/pull/614)** — *Streaming state corruption (high, user-facing):* streaming `state` array appends mutated arrays in place and republished shallow copies, so `StateProvider` saw stale references and **repeat lists rendered empty until the stream finished**. Fix exists (path-scoped structural cloning, `applySpecPatchImmutable`) — open.
2. **[#607](https://redirect.github.com/vercel-labs/json-render/pull/607)** — *Dual Zod install (high, breaks consumer builds):* `@json-render/core` and `@json-render/shadcn-svelte` declared `zod` in both `dependencies` and `peerDependencies`, producing `_zod.version.minor` type errors for consumers on Zod 4.4+. Fix exists (move to peer/dev deps) — open.
3. **[#611](https://redirect.github.com/vercel-labs/json-render/pull/611)** — *Dropped streaming lines (high frequency):* models frequently emit trailing `}`/`]` on JSONL patch lines; core parsers dropped them while Ink and React Native each carried duplicate recovery loops. Fix ports bounded trailing-delimiter stripping — open.
4. **[#609](https://redirect.github.com/vercel-labs/json-render/pull/609)** — *Silent failures and `TypeError` on malformed patches:* non-string `path`/`from` values crashed patch application; failed `test` patches were dropped without diagnostics. Fix adds a shared validator and unified diagnostics — open.
5. **[#615](https://redirect.github.com/vercel-labs/json-render/pull/615)** — *Type-inference regression (moderate, DX):* `s.ref()`/`s.propsOf()`/`s.eventsOf()` widened path literals to `string`; Zod 4 literal examples weren't read correctly. Fix exists — open.
6. **[#612](https://redirect.github.com/vercel-labs/json-render/pull/612)** — *Hallucinated data in prompts (moderate, behavioral):* hardcoded prompt rules instructed models to invent realistic sample data even for tool-backed apps. Fix derives examples from the declared catalog — open.

**All identified bugs have fix PRs in flight; none merged yet.** This is a strong defensive posture, but also means known correctness issues remain live until merge/release.

---

## 6. Feature Requests & Roadmap Signals

- **[#608](https://redirect.github.com/vercel-labs/json-render/pull/608)** — Refactor `generatePrompt` into a **named section registry** (`format`, `examples`, `state`, `components`, `actions`, `rules`) with component/section filters. Signals a roadmap toward smaller, targeted system prompts — significant for token-cost-sensitive agent deployments.
- **[#612](https://redirect.github.com/vercel-labs/json-render/pull/612)** — Catalog-derived prompt examples, eliminating invented data. Aligns with #608; likely to land together.
- **[#617](https://redirect.github.com/vercel-labs/json-render/pull/617)** — Server-component element metadata; signals investment in RSC ergonomics.
- **[#616](https://redirect.github.com/vercel-labs/json-render/pull/616)** — MCP `readOnlyHint` annotations; part of the broader MCP-maturity arc (#575–#585, all merged).

**Prediction for next release:** the correctness-critical cluster — **#614 (streaming immutability), #607 (Zod peer deps), #611 (patch repair), #609 (patch validation)** — is the most probable merge set, potentially with #616 (trivial, community-requested) riding along. #608/#612 likely land after, as prompt-generation changes warrant broader testing.

---

## 7. User Feedback Summary

With zero issues filed, direct user feedback this window is absent; pain points must be inferred from the fix PRs themselves, which read as battle reports from real agent integrations:

- **Model-behavior friction:** models serialize `spec` as a JSON string (#576) and emit trailing braces (#611) — the library is being hardened against real LLM output quirks, a strong signal of production usage in agent pipelines.
- **Provider friction:** Gemini/OpenAI tool-calling failures from oversized/cyclic schemas (#578) and unhelpful `Invalid input` errors (#577) — indicates users deploying json-render tools across multiple frontier providers.
- **Integration friction:** Zod version conflicts (#607) breaking builds; empty repeat lists during streaming (#614) hurting perceived responsiveness.
- **Sentiment indicators:** the MCP stack references 2,387 sandbox tests, and external contributors are investing in quality PRs (#571's security depth, #616's spec compliance). Overall picture: a small but production-serious user base; dissatisfaction is being expressed as PRs rather than issues.

---

## 8. Backlog Watch

Items needing maintainer attention:

- **The entire open PR queue (9 PRs) is unreviewed** as of this digest, all created 2026-12-16 — most critically [#614](https://redirect.github.com/vercel-labs/json-render/pull/614), [#607](https://redirect.github.com/vercel-labs/json-render/pull/607), [#611](https://redirect.github.com/vercel-labs/json-render/pull/611), and [#609](https://redirect.github.com/vercel-labs/json-render/pull/609), which address consumer-facing correctness bugs.
- **Community PRs risk stalling:** [#617](https://redirect.github.com/vercel-labs/json-render/pull/617) (SomSamantray) and [#616](https://redirect.github.com/vercel-labs/json-render/pull/616) (glennreyes) have no comments recorded; timely review would sustain the project's rare external-contribution momentum.
- **Release debt:** 9 merged PRs (including the full MCP schema stack) are unreleased. If #607/#614/#611 merge soon, cutting a version promptly should be prioritized so consumers get the Zod fix without waiting.
- **Single-contributor risk:** 89% of PR activity in this window comes from one author (`lahfir`). Combined with zero issue activity, bus-factor and community-growth concerns are worth monitoring over a longer horizon.

---

*Data basis: 0 issues, 18 PRs (9 open / 9 closed), 0 releases as of 2026-12-17. Comment and reaction fields were unavailable (undefined) for all PRs, limiting engagement analysis.*

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit Project Digest — 2026-12-17

## 1. Today's Overview

CopilotKit shows moderate, health-positive engineering activity over the last 24 hours: 17 PRs were updated (16 still open, 1 closed) and both issues touched were closed, with zero new issues opened. Work clusters around four fronts: a large stacked documentation overhaul, security/dependency hygiene, `react-core` bug fixes, and incremental feature work in human-in-the-loop (HITL) and the Microsoft Teams channel. No release shipped today, so the changes remain unshipped pipeline work. Notably, the contribution mix includes several external and first-time contributors plus AI-assisted PRs (Claude Code attributions), indicating a healthy community inflow. Overall, the project appears in a stable maintenance-and-hardening phase rather than a feature-launch phase.

## 2. Releases

No new releases were published in the reporting period.

## 3. Project Progress

**Closed today:**
- [PR #8809 — fix(showcase): verify frontend tools through public theme buttons](https://redirect.github.com/CopilotKit/CopilotKit/pull/8809) — closed after a second review cycle; the final changes concerned Railway configuration and reproduced/resolved a Cloudflare HTTP 403 challenge in the staging worker when `SHOWCASE_PUBLIC_URL` was unset. Its companion issue [#8786](https://redirect.github.com/CopilotKit/CopilotKit/issues/8786) was closed the same day, closing the loop on improving automated showcase verification.
- [Issue #3463 — start runtime server crash](https://redirect.github.com/CopilotKit/CopilotKit/issues/3463) — closed after ~9 months (upgrade-path crash from 1.51.2 → 1.54.0).

**Open work advancing today (by theme):**
- **Docs overhaul (largest effort):** [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) (search ranking by page), [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) (per-framework Vue/Angular/React Native/SPA quickstarts), [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) (preview-only stack tip), [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) (Python quickstart setup + auth hardening), [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) (Vue subagent delegation log example).
- **Security/deps:** [#8838](https://redirect.github.com/CopilotKit/CopilotKit/pull/8838) (clears most Aikido critical findings), [#8843](https://redirect.github.com/CopilotKit/CopilotKit/pull/8843) (self-hosted Intelligence chart guidance ≥ 0.18.13), [#8840](https://redirect.github.com/CopilotKit/CopilotKit/pull/8840) (Spring Boot 4.2 / Spring 7.1 / Spring AI 2.1 migration).
- **Core fixes/features:** [#8796](https://redirect.github.com/CopilotKit/CopilotKit/pull/8796) (provider agent ID for suggestions), [#8844](https://redirect.github.com/CopilotKit/CopilotKit/pull/8844) (toolbar thumbs state, fixes #8820), [#8824](https://redirect.github.com/CopilotKit/CopilotKit/pull/8824) (per-call HITL `followUp` override), [#8842](https://redirect.github.com/CopilotKit/CopilotKit/pull/8842) (Teams Adaptive Card image size), [#8839](https://redirect.github.com/CopilotKit/CopilotKit/pull/8839) (fixes #7404), [#8841](https://redirect.github.com/CopilotKit/CopilotKit/pull/8841) (A2UI Canvas demo link), [#8845](https://redirect.github.com/CopilotKit/CopilotKit/pull/8845), [#7209](https://redirect.github.com/CopilotKit/CopilotKit/pull/7209).

## 4. Community Hot Topics

Engagement volume is low today (issues carry 2 and 1 comments respectively; no 👍 reactions on any item; PR comment counts unavailable in the data). The more meaningful signal is **contributor breadth**: ~10 distinct authors pushed updates today, including external contributors `521Peter`, `daierenao`, `Aryaa1704`, `MiirzaBaig`, `Tyagiquamar`, `MuhammadZaeem500`, `jerelvelarde`, and `contextablemark` alongside core maintainers `tylerslaton` and `dustywusty`.

- [Issue #3463](https://redirect.github.com/CopilotKit/CopilotKit/issues/3463) (2 comments) — the day's most-discussed issue; underlying need: reliable, non-breaking upgrade paths between minor versions.
- [Issue #8786](https://redirect.github.com/CopilotKit/CopilotKit/issues/8786) (1 comment) — showcase QA probe design; underlying need: automated end-to-end verification that demos visitors actually see work correctly (probes that type into chat input can miss broken UI buttons).
- The [7-PR docs stack](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) is the dominant multi-PR conversation thread; underlying need: framework-correct onboarding (Vue, Angular, React Native) and findable docs — search for "mastra", "human in the loop", and "angular" was previously broken.

## 5. Bugs & Stability

Ranked by severity:

1. **HIGH (resolved today):** [Issue #3463](https://redirect.github.com/CopilotKit/CopilotKit/issues/3463) — runtime server crash on upgrade (1.51.2 → 1.54.0), `Cannot find module './src/core'`, blocking runtime startup. Closed 2026-12-16 after 9 months.
2. **MEDIUM — fix PR open:** [#8820 (via PR #8844)](https://redirect.github.com/CopilotKit/CopilotKit/pull/8844) — thumbs-up/down selection state and `aria-pressed` lost when Automatic Learning is disabled.
3. **MEDIUM — fix PR open:** [#7404 (via PR #8839)](https://redirect.github.com/CopilotKit/CopilotKit/pull/8839) — reskinnable-demo tool-activity window tracked mount order instead of message order, breaking under chat virtualization.
4. **MEDIUM — fix PR open:** [PR #8796](https://redirect.github.com/CopilotKit/CopilotKit/pull/8796) — `useConfigureSuggestions` ignored `agentId` on `CopilotKitProvider` and silently waited on a `"default"` agent that never registers; suggestions never load.
5. **MEDIUM — security:** [PR #8838](https://redirect.github.com/CopilotKit/CopilotKit/pull/8838) — clears most Aikido critical dependency findings; Spring-related findings intentionally deferred pending the [#8840](https://redirect.github.com/CopilotKit/CopilotKit/pull/8840) framework migration.
6. **MEDIUM — infrastructure (addressed):** Cloudflare HTTP 403 challenge blocked showcase staging verification, handled in the now-closed [PR #8809](https://redirect.github.com/CopilotKit/CopilotKit/pull/8809).
7. **LOW — advisory:** [PR #8843](https://redirect.github.com/CopilotKit/CopilotKit/pull/8843) — Intelligence self-hosted Helm chart versions 0.18.11/0.18.12 flagged as unusable for new installs; guidance points to 0.18.13+.

## 6. Feature Requests & Roadmap Signals

- **HITL API extension:** [PR #8824](https://redirect.github.com/CopilotKit/CopilotKit/pull/8824) — per-call `followUp` override (`{ followUp?: boolean | string }`) in `useHumanInTheLoop` `respond()`. Runtime + react-core spanning change; a strong candidate for the next minor release.
- **Channels polish:** [PR #8842](https://redirect.github.com/CopilotKit/CopilotKit/pull/8842) — optional `size` prop on the portable `Image` component mapped to Adaptive Card `Image.size` in Teams.
- **A2UI momentum:** [PR #8841](https://redirect.github.com/CopilotKit/CopilotKit/pull/8841) — linking the A2UI Canvas demo from the playground signals continued investment in the agentic-UI showcase surface.
- **Multi-framework SDK push:** [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) + [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) — first-class Vue (v2 API), Angular, React Native quickstarts and the retirement of generic framework landing pages.
- **Java ecosystem:** [PR #8840](https://redirect.github.com/CopilotKit/CopilotKit/pull/8840) — Spring Boot 4.2 / Spring AI 2.1 / current AG-UI Java SDK, keeping the Java integration off EOL frameworks.
- **Prediction for next release:** a patch/minor bundling the react-core fixes (#8796, #8844), HITL `followUp` override (#8824), Teams image sizing (#8842), and dependency security bumps (#8838). The docs stack likely lands separately. Watch for an Intelligence chart ≥ 0.18.13, already treated as the required baseline for new installs.

## 7. User Feedback Summary

- **Upgrade reliability is a real pain point:** [#3463](https://redirect.github.com/CopilotKit/CopilotKit/issues/3463) shows a module-resolution crash on a minor upgrade that took 9 months to close — a frustration signal for users pinning older versions.
- **Onboarding friction:** complaints embedded in [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) and [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) — docs search failing to surface HITL pages and framework-specific URLs serving the wrong content; users selecting Vue + LangGraph got the wrong guide.
- **Silent failure modes:** the `useConfigureSuggestions` bug ([#8796](https://redirect.github.com/CopilotKit/CopilotKit/pull/8796)) produced no error — suggestions simply never appeared — a confusing experience outside chat contexts.
- **Self-hosting/ops-conscious segment:** [#8843](https://redirect.github.com/CopilotKit/CopilotKit/pull/8843) reflects demand for explicit, safe Helm chart version guidance.
- **Overall tone:** calm maintenance-and-polish feedback, zero new issues opened today, and no negative spikes. Satisfaction signals are indirect (active external contributions, QA rigor investment) rather than explicit.

## 8. Backlog Watch

- [PR #7209 — refactor(runtime): consolidate forward headers policy](https://redirect.github.com/CopilotKit/CopilotKit/pull/7209) — open since **2026-09-16 (~3 months)** by an external contributor, updated today. Architecturally sensible consolidation; needs maintainer review/decision.
- [PR #8309 — fix(docs): Python agent quickstart](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) — open since **2026-11-10 (~5 weeks)**; includes security-relevant changes (fail-closed `authorization_scope_resolver`, loopback binding) that shouldn't linger unreviewed.
- **Docs mega-stack** ([#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) → [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) → [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483), 7 stacked PRs, open since **mid-November**) — substantial unmerged work; [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) is explicitly preview-only ("do not merge"), and long-lived stacks risk rot and rebase burden. [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) appears queued behind it.
- **Triage-latency caution:** [#3463](https://redirect.github.com/CopilotKit/CopilotKit/issues/3463)'s 9-month lifetime for an upgrade-blocking crash is a signal worth watching for issue-triage health on future stability reports.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/linqinghao/agents-radar).*