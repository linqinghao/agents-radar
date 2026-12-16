# Generative UI Ecosystem Digest 2026-12-16

> Issues: 47 | PRs: 138 | Projects covered: 4 | Generated: 2026-12-16 11:22 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## Cross-Ecosystem Comparison

# Generative UI Ecosystem Cross-Project Report — 2026-12-16

**Projects compared:** a2ui · OpenUI (thesysdev) · json-render (Vercel Labs) · CopilotKit

---

## 1. Ecosystem Overview

The generative UI space is splitting into complementary layers that are all simultaneously converging on production readiness: **a2ui** is stabilizing a vendor-neutral wire protocol, **CopilotKit** is shipping a mature full-stack framework (v1.93 → 2.0 RC), **OpenUI** is hardening an LLM-targeted UI DSL and runtime, and **json-render** is maturing a streaming JSON-render library. All four show unusually high 24-hour throughput (27–72 items touched per project), with activity concentrated in three shared workstreams: robustness against imperfect LLM output, security hardening of untrusted agent-generated content, and cross-platform renderer expansion. A notable cross-pollination signal: CopilotKit is actively aligning with the a2ui 1.0 catalog (#8828, #8841), suggesting A2UI is emerging as the de facto interop layer. Across all projects, AI coding agents have become an explicit first-class consumer — not just a build tool.

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Release Status | Fix Velocity Signal |
|---|---|---|---|---|
| **a2ui** | 22 updated · **16 closed** (~73%) | 50 updated · 10 closed · ~40 in flight | 0 repo releases (catalog-level `v1.0.0-alpha.12`) | Spec-sweep cluster filed & closed in 1–2 days |
| **CopilotKit** | 6 open (all filed 12-15) | 32 updated · 10 merged · 22 open | ✅ **v1.93.0 shipped today** (security/CSP); 2.0.0 in flight | Bug → fix PR in ~1 day; fix #8818 already merged |
| **json-render** | 9 updated (incl. #562, #258 closed) | 39 updated · **24 closed** · 15 open | 0 releases (last: 0.24.0; ~0.25.0 accumulating) | Fresh reports fixed in ~2 days; ⚠️ **fixes unpublished on npm** |
| **OpenUI** | 10 updated · 0 closed | 17 updated · 5 closed · 12 open | 0 releases (Changesets #1992 queued — imminent) | 4 of 6 bugs have fix PRs within ~24h, **all unmerged** |

**Takeaway:** a2ui and json-render lead raw closure volume; CopilotKit leads release discipline (only project to ship today, on both 1.x and 2.0 tracks); OpenUI leads report-to-fix-PR speed but has a landed-output deficit (0 issues closed, 0 runtime fixes merged today).

---

## 3. Shared Feature Directions

| Direction | Projects & Evidence | Underlying Need |
|---|---|---|
| **Robustness against messy model output** | OpenUI #1978 (one apostrophe destroys full output), #1980 (exponential parse/DoS); json-render #609/#611/#614 (malformed JSONL, stream state corruption); a2ui wire error contract #4772 | LLM output is untrusted, malformed, and adversarial in practice — runtime survival is the #1 engineering concern |
| **Security hardening of generated UI** | a2ui URL policy #4102 + DataModel hardening #4763; CopilotKit v1.93.0 CSP sandbox + Aikido findings; json-render Satori SVG injection #547 + secret masking #581 | Generated UIs embed frames, load remote assets, and render untrusted text — sandboxing is becoming baseline |
| **AI coding agents as first-class users** | a2ui drop-in skills #4829/#4830 + assistant guide #3261; OpenUI CLI agent self-service #1986/#1987; CopilotKit skill hygiene #8815 + Claude Code attribution on PRs | Frameworks now optimize docs/CLIs/skills so coding agents can use *them* correctly — a new distribution channel |
| **Cross-platform renderer expansion** | a2ui: Angular, Lynx/ByteDance, Dart/Swift/TS; CopilotKit: React/Vue/Angular/Svelte/Flutter/Spring; OpenUI: Swift/WidgetKit #1984; json-render: TUI + SVG | One protocol, many surfaces — native/mobile/widget targets are table stakes |
| **Prompt fidelity & schema-constrained generation** | json-render #588 (default prompts hallucinate) + #608/#612; a2ui catalog negotiation #4697/#4831; CopilotKit #8816 (integer→string type coercion) | Preventing models from inventing components/data via catalog- and schema-driven validation |
| **State identity & resilience** | a2ui #4620 (renderer reconnect/late-join, 10 comments); OpenUI #1989 (stable `@Each` IDs); json-render #614 (immutable stream snapshots) | Production multi-device/streaming sessions need reconstructable, identity-stable state |
| **Standards interop (MCP / A2UI)** | CopilotKit: MCP Apps host + `ext-apps` consolidation #8821, A2UI catalog compat #8828; OpenUI: MCP tool-result handling #1866 | Ecosystem converging on MCP for tools and A2UI for UI interchange |

---

## 4. Differentiation Analysis

| Dimension | a2ui | CopilotKit | OpenUI | json-render |
|---|---|---|---|---|
| **Layer** | Protocol + multi-SDK + catalogs | End-to-end framework/product | UI DSL + runtime + renderers | Render library (React-centric) |
| **Target user** | Agent platform vendors, enterprises (Bloomberg, ByteDance) | App developers shipping copilots (React-first, broadening) | Developers embedding agent chat, iOS/Swift teams | Next.js/Vercel-stack developers |
| **Technical approach** | Spec conformance suites, versioned catalogs, cross-SDK negotiation | Batteries-included: HITL, feedback, channels (Teams), Cloud/self-hosted Intelligence | Constrained DSL generated by LLMs, lang-core parser | JSON spec + streaming patch pipeline, `catalog.prompt()` |
| **Stage** | Pre-1.0 hardening (alpha.12) | Most mature: v1.93 + 2.0 RC | 1.x with robustness debt | 0.x (0.24.0), dev-infra debt just cleared |

**Key contrasts:** a2ui competes on *interoperability guarantees* (conformance, security contracts); CopilotKit on *breadth and product surface* (6+ frameworks, channels, commercial backing); OpenUI on *language-level expressiveness with safe LLM authoring*; json-render on *streaming fidelity and lightweight integration*. Notably, they are becoming complementary rather than purely rivalrous — CopilotKit consuming the A2UI catalog is the clearest evidence.

---

## 5. Community Momentum & Maturity

- **Momentum leader (volume):** json-render — 48 items, 24 PR closures, 10+ external authors — but heavily driven by one contributor's 8-PR series (#593–#615); sustainability depends on maintainer review capacity.
- **Momentum leader (quality of signal):** a2ui — 72 items, 73% issue closure, and enterprise-grade contributors (Bloomberg, ByteDance/Lynx, Angular ecosystem). Risk: 4-PR Angular series and PRs aged 22–61 days (#4399, #3261) awaiting review.
- **Most responsive to users:** CopilotKit — 1-day median bug→fix turnaround, upstream security releases on two tracks, and a prominent external educator (manfredsteyer) actively stress-testing Angular 2.0 RC — early-adopter feedback loop at production relevance.
- **Fastest triage, slowest landing:** OpenUI — external contributors dominate both reports and fixes (4/6 bugs with PRs in ~24h), plus direct LangChain vendor engagement (#1981); but zero closures today and unmerged fixes mean community energy isn't yet converting to shipped value.
- **Maturity ordering:** CopilotKit (shipped product, dual-track releases) > a2ui (protocol stabilizing, enterprise adoption) > OpenUI (mid-stage, robustness debt) > json-render (earliest versioning; also the weakest on release discipline — security fixes #547/#581 remain **unpublished on npm**).

---

## 6. Trend Signals

1. **Untrusted-output hardening is the new baseline.** Every project touched it today: CSP sandboxing (CopilotKit v1.93.0), URL policies (a2ui #4102), parser DoS fixes (OpenUI #1980), dependency CVEs (json-render Satori). *For developers: assume generated UI content is hostile input; budget for CSP/migration work when upgrading.*
2. **A2UI is emerging as the interop standard.** CopilotKit's catalog-compatibility work (#8828: 36/43 catalog examples losing Text elements) plus Bloomberg/ByteDance adoption signals protocol-level consolidation. *Watch A2UI 1.0 finalization; alignment now reduces future rework.*
3. **MCP is the assumed tool backbone.** MCP Apps consolidation (CopilotKit #8821) and spec-complete tool-result handling (OpenUI #1866) show MCP support shifting from differentiator to requirement.
4. **AI coding agents are a distribution channel.** All four projects now ship agent-readable skills, self-service CLIs, or verification guides. *Projects ignoring agent ergonomics will lose adoption to those that don't.*
5. **Silent failures are no longer tolerated.** The top complaint mode across OpenUI (#1978, #1866), json-render (#196/#420), and a2ui (#4528) is *silent data loss*. Diagnostics and observable failure semantics are a competitive requirement.
6. **Upstream dependency churn is a recurring operational risk.** Zod 4 (json-render #297), LangChain stream retirement (OpenUI #1981, time-bound), Spring EOL (CopilotKit #8840), tui/scriptc ranges (json-render #581/#573). *Pin versions; audit peer ranges before adopting.*

**Portfolio guidance:** choose **CopilotKit** for product-grade multi-framework copilots (verify Angular RC #8825 and Helm chart ≥0.18.13 first); **a2ui** for protocol-level interop and multi-vendor agent UIs (track #4620/#4766 before v1.0); **OpenUI** for lightweight DSL-driven agent UI with strong Swift support (parser robustness fixes imminent via #1992); **json-render** for React/Next streaming UIs — but hold until 0.25.0 ships so today's security fixes reach npm.

---

## Per-Project Reports

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui Project Digest — 2026-12-16

**Repo:** [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui) | **Category:** AI Agent UI Protocol (multi-language SDKs, renderers, catalogs)

---

## 1. Today's Overview

a2ui is in an intense **v1.0 hardening phase**, with 22 issues and 50 PRs updated in the last 24 hours (72 items total) and zero releases published. Issue throughput is exceptional: 16 of 22 updated issues (~73%) were closed, driven almost entirely by a systematic spec-conformance sweep from core maintainer `gspencergoog`, who filed ~13 spec/blueprint discrepancy issues on Dec 13–14 and closed nearly all of them by Dec 15 — a 1–2 day turnaround that signals strong maintainer capacity. With 40 PRs still in flight, the dominant workstreams are Python SDK breaking changes (macros, builders), Angular renderer legacy removal, and cross-SDK catalog negotiation fixes. Community contribution flow is healthy (Lynx/ByteDance, Bloomberg, Angular, and web_core contributors all active). **Overall health: very active, high-velocity, converging toward a stable v1.0 release line.**

## 2. Releases

No new releases in this window. Note that a2ui currently versions at the **catalog level** rather than via repo-level GitHub releases (e.g., Foundation Catalog tracking `v1.0.0-alpha.12` in [#4830](https://redirect.github.com/a2ui-project/a2ui/pull/4830)), so "release" signals manifest as merged spec/SDK PRs.

## 3. Project Progress

**10 PRs reached merged/closed state today** (3 visible in the activity window):

- [#4829](https://redirect.github.com/a2ui-project/a2ui/pull/4829) — catalog skill generator + standalone Foundation Catalog skill (closed; follow-on [#4830](https://redirect.github.com/a2ui-project/a2ui/pull/4830) syncs catalog/skill to `v1.0.0-alpha.12`)
- [#4736](https://redirect.github.com/a2ui-project/a2ui/pull/4736) — Bloomberg adoption quote added to the "Built with A2UI" site page
- [#4567](https://redirect.github.com/a2ui-project/a2ui/pull/4567) — **breaking:** generated Python builders now self-stamp v1.0 `@catalogId`

**16 issues closed**, including the full v1.0 spec-discrepancy cluster (wire error contract [#4772](https://redirect.github.com/a2ui-project/a2ui/issues/4772), FunctionCall schema decoupling [#4774](https://redirect.github.com/a2ui-project/a2ui/issues/4774), surface lifecycle [#4776](https://redirect.github.com/a2ui-project/a2ui/issues/4776), ARIA mapping [#4784](https://redirect.github.com/a2ui-project/a2ui/issues/4784), plus P2s #4785/#4787/#4789/#4791/#4793/#4794/#4777), the Python `DataModel` untrusted-path hardening fix [#4763](https://redirect.github.com/a2ui-project/a2ui/issues/4763), builder `returnType` enforcement [#3607](https://redirect.github.com/a2ui-project/a2ui/issues/3607), and the long-standing Composer traceability request [#2434](https://redirect.github.com/a2ui-project/a2ui/issues/2434) (open since Aug 28 — finally resolved).

**Advancing in-flight:** Typesafe Builder Phase 2 deserialization ([#4819](https://redirect.github.com/a2ui-project/a2ui/pull/4819), blueprint [#4660](https://redirect.github.com/a2ui-project/a2ui/pull/4660)), stateless v1.0 MacroExpander ([#4824](https://redirect.github.com/a2ui-project/a2ui/pull/4824)), cross-SDK `catalogId` emission on renderer actions ([#4802](https://redirect.github.com/a2ui-project/a2ui/pull/4802) — Dart/Swift/TS/Python), and a 4-PR Angular modernization series by `josemontespg` ([#4814](https://redirect.github.com/a2ui-project/a2ui/pull/4814), [#4734](https://redirect.github.com/a2ui-project/a2ui/pull/4734), [#4724](https://redirect.github.com/a2ui-project/a2ui/pull/4724), [#4721](https://redirect.github.com/a2ui-project/a2ui/pull/4721)).

## 4. Community Hot Topics

- **[#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620) — API to rebuild `RendererState` for reconnecting/late-joining renderers (P1, 10 comments — by far the most-discussed item).** The underlying need: canvas agents hold one `RendererState` per conversation, but renderers that reconnect, crash-recover, or join late have no way to reconstruct their surface state. This reflects maturing production usage — multi-device sessions and resilience requirements, and possibly multi-renderer fan-out. Still open after 11 days of design debate; no implementation PR yet.
- **[Angular renderer series (#4716–#4814 cluster)](https://redirect.github.com/a2ui-project/a2ui/pull/4814)** — a community contributor systematically removing dual-mode legacy (native vs. universal components), which reveals a maintainer-bottleneck risk: four structural PRs awaiting review.
- **[#4716](https://redirect.github.com/a2ui-project/a2ui/pull/4716) — Lynx renderer v1.0 support docs** (`@lynx-js/genui@0.8.0`, ByteDance): community renderers are racing to track v1.0 and need the support matrix to reflect it.
- **[#4102](https://redirect.github.com/a2ui-project/a2ui/pull/4102) — URL security policy contract + conformance suite**: the largest open feature PR (36 days old), defining `x-a2ui-url-context` annotations across catalogs — a security-posture milestone for untrusted agent output.

## 5. Bugs & Stability

Ranked by severity (open items first):

| Rank | Issue | Severity | Status | Fix in flight? |
|---|---|---|---|---|
| 1 | [#4766](https://redirect.github.com/a2ui-project/a2ui/issues/4766) — Python macros: auto-ID collisions across messages on same surface | **P1** | Open | No dedicated PR; the stateless MacroExpander rework [#4824](https://redirect.github.com/a2ui-project/a2ui/pull/4824) touches the same subsystem |
| 2 | [#4697](https://redirect.github.com/a2ui-project/a2ui/issues/4697) — Dart `forCatalogIds` defaults to protocol v0.9, breaking v1.0 catalog negotiation | P2 | Open | ✅ [#4831](https://redirect.github.com/a2ui-project/a2ui/pull/4831) (breaking fix, opened today) |
| 3 | [#4788](https://redirect.github.com/a2ui-project/a2ui/issues/4788) — `formatString` null-argument parsing + validation-time vs. evaluation-time error semantics | P2 | Open | No |
| 4 | [#4399](https://redirect.github.com/a2ui-project/a2ui/pull/4399) — web_core keeps parsing all array items after `maxItems` failure (Zod 3 perf/DoS vector) | P2 | Open PR | Self |
| 5 | [#4763](https://redirect.github.com/a2ui-project/a2ui/issues/4763) — Python `DataModel` `ValueError` on >4300-digit array indices from untrusted JSON Pointers | P1 | **Closed today** | Resolved |

Also resolved today: the six **P1 spec-correctness bugs** [#4772](https://redirect.github.com/a2ui-project/a2ui/issues/4772), [#4774](https://redirect.github.com/a2ui-project/a2ui/issues/4774), [#4776](https://redirect.github.com/a2ui-project/a2ui/issues/4776), [#4779](https://redirect.github.com/a2ui-project/a2ui/issues/4779), [#4782](https://redirect.github.com/a2ui-project/a2ui/issues/4782), [#4784](https://redirect.github.com/a2ui-project/a2ui/issues/4784) (error contracts, schema lock-in, message precedence, ARIA mapping). No crash or regression reports; stability risk is concentrated in spec/conformance ambiguity, which is being aggressively retired.

## 6. Feature Requests & Roadmap Signals

- **Renderer state reconnection API ([#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620))** — P1 + 10 comments + "first-line-handled" status = strongest candidate for the next version; enables late-join and reconnect UX.
- **URL security policy ([#4102](https://redirect.github.com/a2ui-project/a2ui/pull/4102))** — comprehensive contract + conformance suite; likely a headline security feature of the next spec point release.
- **Typesafe Builder API Phase 2 ([#4819](https://redirect.github.com/a2ui-project/a2ui/pull/4819))** — bidirectional AST deserialization targets agent-to-agent payload negotiation and incremental mutation workflows.
- **AI-assistant skills infrastructure ([#4829](https://redirect.github.com/a2ui-project/a2ui/pull/4829)/[#4830](https://redirect.github.com/a2ui-project/a2ui/pull/4830), [#3261](https://redirect.github.com/a2ui-project/a2ui/pull/3261))** — the project is deliberately investing in drop-in coding-agent skills so AI assistants author conforming A2UI JSON.
- **Prediction:** the next versioned release will likely bundle the Python breaking-change set (#4528 macro error raising, #4567 catalog ID stamping, #4824 stateless macros), cross-SDK `catalogId` emission (#4802), and the Dart v1.0 default fix (#4831) — i.e., a v1.0.x consistency release — with #4620 reconnection and #4102 security policy as marquee v1.1 candidates.

## 7. User Feedback Summary

- **Tooling builders need component traceability** — the A2UI Composer author ([#2434](https://redirect.github.com/a2ui-project/a2ui/issues/2434)) couldn't map rendered components back to A2UI components for selection actions; now resolved after 3.5 months.
- **Production resilience gap** — a user with a live canvas-agent deployment needs renderer reconnection/late-join ([#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620)), the clearest signal that a2ui is being used in real multi-session, multi-device settings.
- **External partners want standalone authoring skills** — #4829's problem statement explicitly cites developers "authoring A2UI JSON against the Foundation Catalog" needing a drop-in skill for any repository.
- **Ergonomics pain points:** silent macro failures hurt debuggability ([#4528](https://redirect.github.com/a2ui-project/a2ui/pull/4528) — previously errors were swallowed); default-version confusion (Dart defaulting to v0.9, [#4697](https://redirect.github.com/a2ui-project/a2ui/issues/4697)) broke catalog negotiation for upgraders.
- **Positive adoption signals:** Bloomberg (engineering manager quote published), ByteDance/Lynx moving to v1.0, and sustained Angular community engagement. Sentiment overall: **satisfied but pushing for v1.0 stability and better defaults.**

## 8. Backlog Watch

Items aging without maintainer resolution, needing attention:

- **[#4102](https://redirect.github.com/a2ui-project/a2ui/pull/4102)** (open **36 days**) — URL security policy PR; large review surface, security-relevant, should be prioritized.
- **[#3754](https://redirect.github.com/a2ui-project/a2ui/pull/3754)** (open **48 days**) — nightly CI + auto-issue on failure; directly addresses repo health monitoring.
- **[#3261](https://redirect.github.com/a2ui-project/a2ui/pull/3261)** (open **61 days**) — Dart language version verification guide for assistants; oldest visible PR.
- **[#4183](https://redirect.github.com/a2ui-project/a2ui/issues/4183)** (P1, open **34 days**) — example refresh checklist partially complete (2 of ~4 steps done).
- **[#4399](https://redirect.github.com/a2ui-project/a2ui/pull/4399)** (open **22 days**) — community-submitted web_core fix awaiting review.
- **[#4716](https://redirect.github.com/a2ui-project/a2ui/pull/4716)** (open 6 days) + the four-PR Angular series — community momentum that risks stalling without review bandwidth.
- **[#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620)** (11 days, 10 comments) — high-visibility design discussion that needs a decision and implementation path before it becomes a churn point.

**Bottom line:** a2ui shows the profile of a well-resourced project entering release stabilization — exceptional issue-closure velocity, converging multi-SDK v1.0 semantics, and growing enterprise/community adoption. The main risks are review bandwidth for community PRs and closing the two open P1 correctness gaps (#4766, #4620) before the next versioned release.

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI Project Digest — 2026-12-16

**Repo:** [thesysdev/openui](https://github.com/thesysdev/openui) · **Activity last 24h:** 10 issues updated (10 open, 0 closed) · 17 PRs updated (12 open, 5 closed) · 0 new releases

---

## 1. Today's Overview

OpenUI shows high, healthy activity: 27 items touched in 24 hours across the full stack — lang-core parser, react-ui rendering, the Swift renderer, MCP tool handling, the LangChain adapter, Cloud, CLI, and docs. The standout signal is triage-to-fix velocity: **4 of the 6 bugs updated today already have community-authored fix PRs** ([#1979](https://redirect.github.com/thesysdev/openui/pull/1979), [#1983](https://redirect.github.com/thesysdev/openui/pull/1983), [#1990](https://redirect.github.com/thesysdev/openui/pull/1990), [#1991](https://redirect.github.com/thesysdev/openui/pull/1991)), some filed within ~24h of the original report. External contributors dominate new issue *and* fix authorship, and an upstream vendor (LangChain) engaged directly. Caveats: zero issues were closed today, none of the fix PRs have merged yet, and today's closed PRs were docs/DX/maintenance rather than runtime fixes — so the fix pipeline is fast but unlanded. A Changesets version PR ([#1992](https://redirect.github.com/thesysdev/openui/pull/1992)) is queued, signaling a release is imminent.

## 2. Project Progress

**Closed today (5 PRs)** — mostly docs, CLI/DX, and dependency maintenance; no core runtime fixes landed:

- [#1994](https://redirect.github.com/thesysdev/openui/pull/1994) — Docs: default `reasoningEffort: "low"` for Gemini 4 Neon dashboard examples across docs/Python snippets.
- [#1993](https://redirect.github.com/thesysdev/openui/pull/1993) — Docs: added a verify step to the Cloud Reliability setup prompt.
- [#1986](https://redirect.github.com/thesysdev/openui/pull/1986) / [#1987](https://redirect.github.com/thesysdev/openui/pull/1987) — CLI/templates: teach coding agents to run `generate-api-key` themselves; the pair overlaps heavily and at least one appears superseded by the other.
- [#1932](https://redirect.github.com/thesysdev/openui/pull/1932) — Bot-driven template/example dependency refresh, closed and immediately replaced by the equivalent open [#1988](https://redirect.github.com/thesysdev/openui/pull/1988).

**Open but advancing (selected):** fix PRs for [#1978](https://redirect.github.com/thesysdev/openui/issues/1978), [#1980](https://redirect.github.com/thesysdev/openui/issues/1980), [#1967](https://redirect.github.com/thesysdev/openui/issues/1967), [#1968](https://redirect.github.com/thesysdev/openui/issues/1968) (see §4); the Swift package split [#1985](https://redirect.github.com/thesysdev/openui/pull/1985); Intelligent-UI QA fixes [#1953](https://redirect.github.com/thesysdev/openui/pull/1953) (item read/write on `$variable` bindings, flashcard state); single-request dashboards via `toolChoice: "none"` [#1730](https://redirect.github.com/thesysdev/openui/pull/1730) (open since 11-26, still active); Cloud 400 fix for spec `promptOptions` [#1974](https://redirect.github.com/thesysdev/openui/pull/1974); `artifactAutoOpen` opening at tool-call start [#1982](https://redirect.github.com/thesysdev/openui/pull/1982); Observability docs rebuild [#1848](https://redirect.github.com/thesysdev/openui/pull/1848).

## 3. Community Hot Topics

- [#1968](https://redirect.github.com/thesysdev/openui/issues/1968) (4 comments, most-discussed) — `MarkDownRenderer` renders GFM tables/strikethrough/bare links as raw text while `TextContent` handles them. **Underlying need:** renderer parity — models emit GFM constantly, and inconsistency *within the same library* is worse than a uniform gap. Community fix already proposed in [#1979](https://redirect.github.com/thesysdev/openui/pull/1979) (add `remarkPlugins`).
- [#1866](https://redirect.github.com/thesysdev/openui/issues/1866) (4 comments, open since 12-08) — `extractToolResult` returns null for MCP `image`/`audio`/`resource` results and joins text blocks without separators. **Underlying need:** spec-complete MCP tool-result handling — users run real MCP servers whose results are not text-only.
- [#1981](https://redirect.github.com/thesysdev/openui/issues/1981) — filed by a LangChain/LangGraph team member: the event-streaming API `@openuidev/langchain` is built on is being retired; migration to `runs/stream` endpoints recommended. Direct vendor engagement is a strong ecosystem-health signal, but this is a time-bound compatibility task.
- [#390](https://redirect.github.com/thesysdev/openui/issues/390) — the long-idled "registered formatting functions" request (~9 months old) saw activity on 12-15, suggesting renewed interest in host-exposed safe functions for generated UI.

## 4. Bugs & Stability

All 6 bugs below are open; fixes are authored but **unmerged**, so every issue is live in current published packages.

| Rank | Issue | Impact | Fix status |
|---|---|---|---|
| 1 — Critical | [#1978](https://redirect.github.com/thesysdev/openui/issues/1978) | One apostrophe or open bracket in a model's prose note silently consumes the entire reply — total output loss, no error. Trivially common trigger (`"I'll"`). | [#1991](https://redirect.github.com/thesysdev/openui/pull/1991) (open) |
| 2 — High | [#1980](https://redirect.github.com/thesysdev/openui/issues/1980) | Unresolved/cyclic references cause exponential parse time and heap growth — an OOM/DoS vector when parsing untrusted model output server-side. | [#1990](https://redirect.github.com/thesysdev/openui/pull/1990) (open) |
| 3 — High (ecosystem) | [#1981](https://redirect.github.com/thesysdev/openui/issues/1981) | Upstream LangGraph event-streaming retirement will break `@openuidev/langchain`. | **No fix PR yet** |
| 4 — Medium | [#1866](https://redirect.github.com/thesysdev/openui/issues/1866) | MCP non-text tool results silently dropped; text blocks concatenated without separator. 8 days old, 4 comments. | **No fix PR yet** |
| 5 — Medium | [#1968](https://redirect.github.com/thesysdev/openui/issues/1968) | GFM rendered as raw text in `MarkDownRenderer`. | [#1979](https://redirect.github.com/thesysdev/openui/pull/1979) (open) |
| 6 — Medium | [#1967](https://redirect.github.com/thesysdev/openui/issues/1967) | lang-core 1.x regression: union-typed array items (e.g. `(number \| null)[]`) skip item type-checking. | [#1983](https://redirect.github.com/thesysdev/openui/pull/1983) (open) |

Notable pattern: the two critical parser bugs (#1978, #1980) are both about **robustness against real, messy model output** — the highest-stakes class for a generative-UI runtime.

## 5. Feature Requests & Roadmap Signals

- [#1995](https://redirect.github.com/thesysdev/openui/issues/1995) — built-in `Timer` statement for time-based UI state (self-closing checklist cards); filed today.
- [#1989](https://redirect.github.com/thesysdev/openui/issues/1989) — stable item IDs for `@Each` in the Swift renderer (row identity vs. position); filed today.
- [#1984](https://redirect.github.com/thesysdev/openui/issues/1984) — Swift: split app-only products, synchronous snapshots, host-provided button actions for WidgetKit — **already implemented** in open PR [#1985](https://redirect.github.com/thesysdev/openui/pull/1985).
- [#390](https://redirect.github.com/thesysdev/openui/issues/390) — registered formatting functions (long-standing).

**Roadmap read:** open Changesets PR [#1992](https://redirect.github.com/thesysdev/openui/pull/1992) makes a release imminent; the likely payload is the four parser/renderer fixes plus [#1974](https://redirect.github.com/thesysdev/openui/pull/1974) (Cloud 400), [#1982](https://redirect.github.com/thesysdev/openui/pull/1982), and [#1953](https://redirect.github.com/thesysdev/openui/pull/1953). Active themes: (a) lang-core robustness hardening, (b) Swift/WidgetKit as a first-class platform, (c) single-request dashboard generation (#1730) for latency/cost, (d) Cloud observability docs push. Prediction: next version ships the bug-fix cluster; the Swift split follows as its own release; `Timer` and `@Each` stable IDs are plausible next language features; a LangGraph migration PR is likely prioritized given the upstream clock.

## 6. User Feedback Summary

**Pain points (from issue/PR text):**
- Real model output breaks the parser: prose notes with contractions destroy programs (#1978) — users paste genuine LLM replies, not sanitized code.
- Silent failures are the top complaint mode: no errors on total output loss (#1978), null tool results (#1866), and even coding agents misreading CLI next-steps ([#1987](https://redirect.github.com/thesysdev/openui/pull/1987)).
- MCP fidelity in production: non-text tool results dropped (#1866).
- Renderer inconsistency across components (#1968) and Cloud integration friction (400 on `promptOptions`, per [#1974](https://redirect.github.com/thesysdev/openui/pull/1974)).
- Platform constraints: WidgetKit's synchronous first frame and cross-process taps constrain Swift users (#1984, #1989).

**Observed use cases:** flashcards/intelligent UI, self-closing timed cards, Gemini-powered dashboards, iOS widget extensions, and agent-driven scaffolding via `openui create` — notably, AI coding agents are now an explicit end-user persona the project optimizes for.

**Positives:** reporters file repro-quality issues; fixes arrive within a day; upstream vendors engage directly. Satisfaction with responsiveness appears high; dissatisfaction concentrates on parser robustness and silent failure modes.

## 7. Backlog Watch

- [#390](https://redirect.github.com/thesysdev/openui/issues/390) — **~9 months old** (2026-03-25), 1 comment, no PR. Needs a maintainer position on host-exposed formatting functions — a recurring extensibility ask.
- [#1866](https://redirect.github.com/thesysdev/openui/issues/1866) — 8 days, 4 comments, highest-engagement unresolved bug, no fix PR. MCP result handling deserves assignment.
- [#1981](https://redirect.github.com/thesysdev/openui/issues/1981) — time-bound upstream deprecation; needs a migration plan (event streaming → `runs/stream`) before LangChain removes it.
- [#1730](https://redirect.github.com/thesysdev/openui/pull/1730) — 20 days open; substantial server feature (`toolChoice: "none"`), still awaiting merge decision.
- [#1848](https://redirect.github.com/thesysdev/openui/pull/1848) — 10 days open, stacked on #1839; Observability docs rebuild pending review.

---

**Health verdict:** Strong. High throughput, diverse external contribution, fast bug-to-fix turnaround, and mature release automation — offset by a parser-robustness debt cluster, two unresolved high-severity bugs without fixes, and one externally-imposed compatibility deadline.

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render Project Digest — 2026-12-16

## 1. Today's Overview

json-render is experiencing a burst of high-intensity maintenance: 48 items (39 PRs + 9 issues) were updated in the last 24 hours, with 24 PRs leaving the open state against 15 still open — an unusually high throughput day. The activity is driven by two forces: a coordinated series of 8 core-package PRs from contributor `lahfir` ([#593](https://redirect.github.com/vercel-labs/json-render/pull/593)–[#615](https://redirect.github.com/vercel-labs/json-render/pull/615)) targeting streaming correctness, prompt generation, and Zod 4 compatibility, and a mass closure of community-contributed fixes dating back to January. Notably, **zero releases were cut despite the merge volume**, so a substantial changelog is accumulating toward what appears to be an imminent minor release. Overall health is mixed-positive: resolution throughput and contributor diversity are strong, but triage latency on older feature requests (several open 7–9 months with no maintainer comment) remains a visible weakness.

## 2. Releases

No new releases today; the latest referenced version remains `@json-render/core` 0.24.0. With 24 PR closures and no publish, today's fixes (including a security dependency bump) are unreleased on npm — a release should be prioritized to surface them to consumers.

## 3. Project Progress

**Closed today (12 of 24 visible):**

- **Security & packaging:** [#581](https://redirect.github.com/vercel-labs/json-render/pull/581) raised the `tui` peer range to `>=0.3.0 <0.6.0` to mask secrets in snapshots (closes [#562](https://redirect.github.com/vercel-labs/json-render/issues/562)), also adapting to tui 0.5.0's `frame.traps`→`frame.trapIds` rename; [#547](https://redirect.github.com/vercel-labs/json-render/pull/547) bumped Satori past 0.33.5 to patch an SVG-injection flaw; [#491](https://redirect.github.com/vercel-labs/json-render/pull/491) raised the dev-task concurrency cap 50→64 to unblock local development (refs [#258](https://redirect.github.com/vercel-labs/json-render/issues/258)).
- **Validation subsystem (large cluster):** [#587](https://redirect.github.com/vercel-labs/json-render/pull/587) (report malformed `repeat` instead of throwing), [#306](https://redirect.github.com/vercel-labs/json-render/pull/306) (reject `"123abc"` as numeric; clamp `truncate`), [#214](https://redirect.github.com/vercel-labs/json-render/pull/214) (`between`/`lengthBetween` validators), [#215](https://redirect.github.com/vercel-labs/json-render/pull/215) (LLM-error spec validators), plus long-queued [#50](https://redirect.github.com/vercel-labs/json-render/pull/50) and [#52](https://redirect.github.com/vercel-labs/json-render/pull/52) from January.
- **Correctness:** [#546](https://redirect.github.com/vercel-labs/json-render/pull/546) (RFC 6901 JSON Pointer escaping), [#348](https://redirect.github.com/vercel-labs/json-render/pull/348) (date-only ISO day-shifting), [#349](https://redirect.github.com/vercel-labs/json-render/pull/349) (numeric-string coercion in visibility comparisons).

**In-flight (open, same-day authoring by `lahfir`):** immutable streaming state snapshots ([#614](https://redirect.github.com/vercel-labs/json-render/pull/614)), unified stream diagnostics + patch guards ([#609](https://redirect.github.com/vercel-labs/json-render/pull/609)), trailing-brace patch repair ([#611](https://redirect.github.com/vercel-labs/json-render/pull/611)), prompt-generation refactor with section/component filters ([#608](https://redirect.github.com/vercel-labs/json-render/pull/608)), catalog-derived prompt examples ([#612](https://redirect.github.com/vercel-labs/json-render/pull/612)), Zod literal fixes ([#615](https://redirect.github.com/vercel-labs/json-render/pull/615)), zod-as-peer-only ([#607](https://redirect.github.com/vercel-labs/json-render/pull/607)), and `DynamicValueSchema` alignment ([#593](https://redirect.github.com/vercel-labs/json-render/pull/593)).

## 4. Community Hot Topics

- **[#258](https://redirect.github.com/vercel-labs/json-render/issues/258) "How is anyone able to run this project?" (closed, 4 comments)** — the most-discussed item today. The blunt title reflects genuine onboarding pain; the root cause (Turbo rejecting a 55-task graph under a 50 cap) was fixed via #491. Underlying need: reliable local dev/DX. Resolution took ~8.5 months.
- **[#588](https://redirect.github.com/vercel-labs/json-render/issues/588) (open, 2 comments)** — the default `catalog.prompt()` tells models to invent data and name off-catalog components. Underlying need: production-grade prompt fidelity for real apps, not demos. Fix PR #612 is already open within 48 hours.
- **[#562](https://redirect.github.com/vercel-labs/json-render/issues/562) (closed, 2 comments)** — npm users on `tui ^0.2.1` got `agent: "secret"` leaked into `snapshot.screen`. Underlying need: trustworthy peer-range hygiene.
- **[#297](https://redirect.github.com/vercel-labs/json-render/issues/297) (open, 2 👍)** — Zod 4.4+ blocked by `_zod.version.minor` type checks; the most-reacted open issue, now addressed by #607/#615.

## 5. Bugs & Stability

| Rank | Bug | Status |
|---|---|---|
| 1 | **Secret exposure** — tui ≤0.2.x prints `agent: "secret"` in snapshots ([#562](https://redirect.github.com/vercel-labs/json-render/issues/562)) | ✅ Fixed via [#581](https://redirect.github.com/vercel-labs/json-render/pull/581) (closed today) |
| 2 | **Dependency security** — Satori SVG injection pre-0.33.5 ([#547](https://redirect.github.com/vercel-labs/json-render/pull/547)) | ✅ Bumped, closed today; **unreleased** |
| 3 | **Streaming state corruption** — in-place array mutation leaves `repeat` lists empty until stream end ([#614](https://redirect.github.com/vercel-labs/json-render/pull/614)) | 🔧 Fix PR open |
| 4 | **Silent data loss** — `parseSpecStreamLine` drops malformed JSONL with no recovery/diagnostics ([#196](https://redirect.github.com/vercel-labs/json-render/issues/196), [#420](https://redirect.github.com/vercel-labs/json-render/issues/420)) | 🔧 Fix PRs #609/#611 open |
| 5 | **Prompt correctness** — hallucination-inducing defaults ([#588](https://redirect.github.com/vercel-labs/json-render/issues/588)) | 🔧 Fix PR #612 open |
| 6 | **Type-level breakage** — Zod 4.4+ dual-install conflicts ([#297](https://redirect.github.com/vercel-labs/json-render/issues/297)) | 🔧 Fix PRs #607/#615 open |
| 7 | **TUI build failure under scriptc 0.5.2** ([#573](https://redirect.github.com/vercel-labs/json-render/issues/573)) | Closed; contributor-supplied fixes included |
| 8 | **Local dev unusable** ([#258](https://redirect.github.com/vercel-labs/json-render/issues/258)) | ✅ Fixed via #491 |

Also fixed today: `validateSpec` crash on `"repeat": null` ([#587](https://redirect.github.com/vercel-labs/json-render/pull/587)).

## 6. Feature Requests & Roadmap Signals

- **[#271](https://redirect.github.com/vercel-labs/json-render/issues/271)** — filter `catalog.prompt()` components via `PromptOptions`: directly implemented by open [#608](https://redirect.github.com/vercel-labs/json-render/pull/608).
- **[#420](https://redirect.github.com/vercel-labs/json-render/issues/420)** / **[#196](https://redirect.github.com/vercel-labs/json-render/issues/196)** — diagnostics and recovery for unparseable patch lines: covered by #609/#611.
- **[#297](https://redirect.github.com/vercel-labs/json-render/issues/297)** — Zod 4.4+ support: covered by #607/#615.
- **[#275](https://redirect.github.com/vercel-labs/json-render/issues/275)** — generic `Spec` type export: no PR, no maintainer response; unlikely near-term.

**Prediction:** the next minor (likely 0.25.0) bundles the `lahfir` release train — prompt overhaul (#608, #612), stream resilience (#609, #611, #614), Zod 4 compat (#607, #615). **Migration notes to expect:** `tui` peer range `>=0.3.0 <0.6.0` and `zod` becoming peer-only are install-graph breaking changes for consumers pinning older versions.

## 7. User Feedback Summary

**Pain points:**
- Onboarding friction was severe enough to prompt the bluntly-titled #258 (4 comments) — now resolved.
- A recurring **peer-dependency hygiene** theme: consumers hit by leaking tui (#562), Zod conflicts (#297), and scriptc breakage (#573).
- **Production prompt quality**: both #588 and #271 flag that demo-oriented defaults (invented data, full-catalog injection) degrade real agent-chat UIs via token waste and hallucination.
- **Silent failure modes** in streaming (#196, #420) complicate debugging of LLM output.

**Positive signals:** strong contributor diversity (10+ external authors in today's set: haranishi, RealAdhi, nabo-prog, mstruebing, nil957, fix2015, kevin9327, CJstate, markedwards, tzarebczan); fast turnaround on fresh reports (#581 and #587 resolved within ~2 days of filing; #588 has a fix PR in 48 hours).

## 8. Backlog Watch

- **[#275](https://redirect.github.com/vercel-labs/json-render/issues/275)** (generic `Spec` type): open since 2026-04-18, **0 comments**, 1 👍 — needs triage.
- **[#196](https://redirect.github.com/vercel-labs/json-render/issues/196)**: open since 2026-03-10, 0 comments — PRs #609/#611 now target it; ensure closure on merge.
- **[#271](https://redirect.github.com/vercel-labs/json-render/issues/271)**: open since 2026-04-15, 0 comments — should close when #608 merges.
- **[#297](https://redirect.github.com/vercel-labs/json-render/issues/297)**: open since 2026-05-25, 2 👍, 0 comments — PRs #607/#615 address it.
- **PR review latency**: #50 and #52 (filed January 2026) closed only today (~11 months in queue); improving this cadence would aid contributor retention.
- **Release backlog**: 24 closures with zero publishes — cutting a release promptly would deliver the Satori security fix (#547) and secret-masking fix (#581) to npm users.

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit Project Digest — 2026-12-16

## 1. Today's Overview

CopilotKit is in a **high-activity phase**, with 32 PRs updated in the last 24 hours (22 open, 10 merged/closed) against 6 open issues — a strong PR-to-issue ratio indicating heavy active development rather than bug-triage mode. The project is clearly running **dual-track development**: maintenance of the 1.x line (today's v1.93.0 security release) alongside the in-progress 2.0.0 ([#8185](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185)). Work streams today spanned security hardening (CSP sandboxing, dependency vulnerabilities), multi-framework expansion (Angular, Svelte, Flutter, Spring), the A2UI ecosystem, and a large docs restructuring. Notably, community bug reports from yesterday already have fix PRs filed or merged, signaling healthy maintainer responsiveness. Several PRs carry Claude Code / AI-assisted attribution, showing the project is itself a heavy consumer of AI coding agents.

## 2. Releases

**[v1.93.0](https://github.com/CopilotKit/CopilotKit/releases)** — Released today.

- **What changed:** Updates the MCP Apps widget sandbox in `@copilotkit/mcp-apps-renderer` ([PR #8830](https://redirect.github.com/CopilotKit/CopilotKit/pull/8830)).
- **Breaking change / Migration note:** If your widget **makes requests, embeds frames, or loads remote assets**, you must update `_meta.ui.csp` on the UI resource after upgrading. This is a security-driven tightening of the sandbox default (content security policy).
- **Recommendation:** Maintain-ers explicitly recommend upgrading.
- **2.0 track:** The same sandbox fix was backported to the 2.0.0 branch via [#8832](https://redirect.github.com/CopilotKit/CopilotKit/pull/8832) (closed today), including regression tests, example-server declarations, and a migration guide — evidence the 2.0 release is being kept current with 1.x security fixes.

Related signal: [#8843](https://redirect.github.com/CopilotKit/CopilotKit/pull/8843) (open) steers new self-hosted Intelligence installs to Helm chart **0.18.13+**, explicitly warning against 0.18.11/0.18.12 and `-rc` versions — self-hosters should verify their chart version.

## 3. Project Progress

**Closed/merged today (10 PRs closed total; key items):**

- [PR #8818](https://redirect.github.com/CopilotKit/CopilotKit/pull/8818) — `fix(shared): map integer JSON schema properties to number parameters`. Fixes the type-conversion bug from [Issue #8816](https://redirect.github.com/CopilotKit/CopilotKit/issues/8816); also corrects integer arrays producing the invalid `integer[]` parameter type.
- [PR #8832](https://redirect.github.com/CopilotKit/CopilotKit/pull/8832) — Backports the widget sandbox security fix (v1.93.0) to 2.0.0.
- [PR #8836](https://redirect.github.com/CopilotKit/CopilotKit/pull/8836) — Fixes a `main`-branch typecheck break in showcase scripts caused by a collision between #8730 (search-nav surface table) and #8636 (new Flutter frontend). A good example of CI integrity being maintained proactively.
- [PR #8835](https://redirect.github.com/CopilotKit/CopilotKit/pull/8835) — The `claude-managed-agents-flutter` starter template now pulls the published `copilotkit_flutter` 0.1.0 from pub.dev instead of downloading a beta SDK via workspace paths.

**Advanced today (open PRs):**

- **2.0 preparation:** [#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821) (breaking refactor) moves the MCP Apps host into core so React/Vue/Angular share one `@modelcontextprotocol/ext-apps` integration without a separate renderer package.
- **Svelte:** [#8837](https://redirect.github.com/CopilotKit/CopilotKit/pull/8837) — major React V2 compatibility expansion (suggestions, threads, memories, renderers).
- **Java/Spring:** [#8840](https://redirect.github.com/CopilotKit/CopilotKit/pull/8840) — jumps the Spring AI showcase from EOL Spring Boot 3.5/FW 6.2 to Boot 4.2 / Framework 7.1 / Spring AI 2.1 with the current AG-UI Java SDK.
- **Security:** [#8838](https://redirect.github.com/CopilotKit/CopilotKit/pull/8838) clears open Aikido critical dependency findings (Spring findings deferred to the framework migration).
- **UX/HITL:** [#8824](https://redirect.github.com/CopilotKit/CopilotKit/pull/8824) adds per-call `followUp` override in human-in-the-loop `respond()`; [#8844](https://redirect.github.com/CopilotKit/CopilotKit/pull/8844) fixes thumbs-up/down state persistence.
- **A2UI ecosystem:** [#8841](https://redirect.github.com/CopilotKit/CopilotKit/pull/8841) links the A2UI Canvas demo from the playground; [#8839](https://redirect.github.com/CopilotKit/CopilotKit/pull/8839) fixes a virtualization-related tool-activity rendering bug (fixes #7404).
- **Docs overhaul:** the long-running shell-docs stack ([#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483), [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486), [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456), [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)) remains active, building per-framework quickstarts (Vue/Angular/RN/React SPA).

## 4. Community Hot Topics

All 6 active issues were created 2026-12-15 and remain open; the most-discussed:

1. **[Issue #8816](https://redirect.github.com/CopilotKit/CopilotKit/issues/8816)** (3 comments) — `jsonSchemaToActionParameters` converting `integer` → `string`. **Most active issue of the day.** Underlying need: developers using JSON-Schema-driven tool/action definitions (a core CopilotKit workflow) need correct type fidelity for LLM tool calling. Rapidly addressed — fix already merged in [#8818](https://redirect.github.com/CopilotKit/CopilotKit/pull/8818).
2. **[Issue #8828](https://redirect.github.com/CopilotKit/CopilotKit/issues/8828)** (1 comment, by manfredsteyer) — Angular 2.0 RC `standardUI` Text incompatibility with the A2UI 1.0 basic catalog; 36 of 43 official catalog examples lose at least one Text element. Underlying need: **A2UI protocol compatibility is a major adoption path**, and component-catalog alignment is critical. Fix in flight: [#8829](https://redirect.github.com/CopilotKit/CopilotKit/pull/8829).
3. **[Issue #8820](https://redirect.github.com/CopilotKit/CopilotKit/issues/8820)** (1 comment) — React v2 thumbs-up/down visual state decoupled from Automatic Learning. Underlying need: teams want **explicit feedback controls without being forced into the learning pipeline**. Fix PR filed same day: [#8844](https://redirect.github.com/CopilotKit/CopilotKit/pull/8844).
4. **[Issue #8825](https://redirect.github.com/CopilotKit/CopilotKit/issues/8825)** — Angular 2.0 RC production crash (see Bugs section).
5. **[Issue #8815](https://redirect.github.com/CopilotKit/CopilotKit/issues/8815)** — docs/skill hygiene: pin replacement skill install commands, trim deprecated workflow guidance. Indicates an active open-source skill ecosystem around the project's examples.

## 5. Bugs & Stability

Ranked by severity:

| Severity | Issue | Description | Fix Status |
|---|---|---|---|
| **High** | [#8825](https://redirect.github.com/CopilotKit/CopilotKit/issues/8825) | **Angular 2.0 RC throws in production** when self-managed agents are registered after startup (lazy routes, config-file URLs, empty `provideCopilotKit({ agents: {} })`) | ⚠️ **No fix PR visible yet** — needs maintainer attention |
| **Medium** | [#8816](https://redirect.github.com/CopilotKit/CopilotKit/issues/8816) | `integer` JSON Schema properties → `string` action parameters; integer arrays produce invalid `integer[]` type | ✅ Fixed — [#8818](https://redirect.github.com/CopilotKit/CopilotKit/pull/8818) merged/closed |
| **Medium** | [#8828](https://redirect.github.com/CopilotKit/CopilotKit/issues/8828) | A2UI 1.0 basic-catalog Text `variant` prop rejected by `standardUI`, dropping components silently | 🔧 Fix open — [#8829](https://redirect.github.com/CopilotKit/CopilotKit/pull/8829) |
| **Low** | [#8822](https://redirect.github.com/CopilotKit/CopilotKit/issues/8822) | Showcase visual mismatch: LangGraph TS Sunset gradient differs from D6 fixture | Cosmetic; tracked against fixture |
| **Low** | (fixed pre-emptively) | `main` typecheck break from Flutter/search-nav PR collision | ✅ Fixed — [#8836](https://redirect.github.com/CopilotKit/CopilotKit/pull/8836) |

**Stability notes:** v1.93.0's sandbox change is itself a stability/security-relevant tightening — widgets doing network requests or embedding frames will **break unless CSP is updated** (see Releases). The Intelligence Helm chart guidance in [#8843](https://redirect.github.com/CopilotKit/CopilotKit/pull/8843) implicitly confirms known problems in chart 0.18.11/0.18.12 for self-hosters.

## 6. Feature Requests & Roadmap Signals

- **Thumbs-up/down independent selection state** ([#8820](https://redirect.github.com/CopilotKit/CopilotKit/issues/8820) → PR [#8844](https://redirect.github.com/CopilotKit/CopilotKit/pull/8844), includes `aria-pressed` accessibility) — fix PR filed within a day; **very likely in the next React v2 patch release**.
- **Per-call `followUp` override in human-in-the-loop `respond()`** ([#8824](https://redirect.github.com/CopilotKit/CopilotKit/pull/8824)) — finer-grained HITL control; plausibly next minor.
- **Adaptive Card `Image.size` mapping for Teams channel** ([#8842](https://redirect.github.com/CopilotKit/CopilotKit/pull/8842)) — channels product line continues to mature.
- **Svelte React-V2 parity** ([#8837](https://redirect.github.com/CopilotKit/CopilotKit/pull/8837)) — Svelte looks set to become a first-class v2 framework.
- **2.0.0 signals** ([#8185](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185), open since 11-03): MCP Apps host consolidated into core ([#8821](https://redirect.github.com/CopilotKit/CopilotKit/pull/8821)), sandbox security defaults already backported ([#8832](https://redirect.github.com/CopilotKit/CopilotKit/pull/8832)) — the 2.0 release appears to be stabilizing around security + core consolidation, with Angular in RC.
- **Ecosystem modernization:** Spring Boot 4.2/Spring AI 2.1 showcase ([#8840](https://redirect.github.com/CopilotKit/CopilotKit/pull/8840)) signals continued Java-ecosystem investment.

## 7. User Feedback Summary

**Pain points (real usage):**
- **Type fidelity in schema-driven tool definitions** (#8816) — users rely on JSON Schema conversion for LLM-facing action parameters; silent `integer→string` coercion degrades tool-calling quality.
- **Angular 2.0 RC production readiness gap** (#8825, #8828) — both filed by manfredsteyer (a prominent Angular educator), representing the Angular early-adopter cohort: lazy agent registration with runtime-discovered URLs crashes in prod; A2UI basic-catalog components get dropped.
- **Feedback UI coupled to Automatic Learning** (#8820) — users want rating buttons without the learning feature.
- **Self-hoster friction:** version-pinning guidance needed for Intelligence charts (#8843) and deprecated skill workflow confusion in the open-mcp-client skill files (#8815).

**Positive signals:**
- Median time from bug report → fix PR is roughly **one day** (3 of 6 issues already have fixes filed or merged) — excellent responsiveness.
- **Use cases visible in the wild:** self-managed agents on lazy routes, A2UI agent-driven generative UI, Teams-channel deployment, HITL approval flows with dynamic follow-up, self-hosted Intelligence, Flutter/React Native/Svelte/Vue frontends — a notably broad framework footprint.
- Notable tension: **breaking changes are arriving via security hardening** (v1.93.0 CSP) — users embedding remote assets should budget migration effort, though migration guides are being shipped alongside.

## 8. Backlog Watch

Items needing maintainer attention:

- **[Issue #8825](https://redirect.github.com/CopilotKit/CopilotKit/issues/8825)** — Angular production crash with **no linked fix PR**; highest-priority open bug given it blocks production deployment of a 2.0 RC pattern (dynamic/lazy agent registration).
- **[PR #8185](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185)** — the 2.0.0 umbrella PR, open since **2026-11-03** (~6 weeks). Progress is visible (sandbox backport merged today), but it remains the critical-path item; expect increasing merge pressure on the stacked PRs below it.
- **Docs stack (open ~4 weeks, stacked on each other):** [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) (explicit "do not merge" preview of full stack), [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) (per-framework quickstarts), [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) (Vue sub-agent delegation example), [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) (Python quickstart incl. security-hardening `authorization_scope_resolver` guidance, open since 11-10). These are self-coordinated but long-lived; risk of stack drift/merge conflicts grows with age (today's #8836 collision is a warning sign).
- **Spring Aikido findings** ([#8838](https://redirect.github.com/CopilotKit/CopilotKit/pull/8838)) — dependency-based criticals cleared, but Spring findings remain open pending the framework migration in [#8840](https://redirect.github.com/CopilotKit/CopilotKit/pull/8840); that PR's merge is the unblocker.

---

**Health assessment:** 🟢 **Strong.** High merge throughput (10 PRs closed in 24h), security releases shipping on both 1.x and 2.0 tracks, and near-immediate fix responses to community bugs. Watch items: the unaddressed Angular production crash (#8825) and the aging 2.0/docs PR stacks.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/linqinghao/agents-radar).*