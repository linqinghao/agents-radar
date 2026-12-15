# Generative UI Ecosystem Digest 2026-12-16

> Issues: 62 | PRs: 98 | Projects covered: 4 | Generated: 2026-12-15 18:55 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## Cross-Ecosystem Comparison

# Generative UI Ecosystem Cross-Project Report — 2026-12-16

---

## 1. Ecosystem Overview

The generative UI space has clearly transitioned from experimentation to **production hardening**: all four projects are spending their energy on correctness (spec conformance, parser robustness, streaming reconciliation) rather than net-new surface area. The dominant convergence point is **agentic integration** — MCP tool-calling, coding-agent onboarding, and LLM-emitted-spec validation now appear as first-class workstreams in every repo. Release postures split sharply: OpenUI is shipping patch releases daily, while a2ui (v1.0) and CopilotKit (2.0.0) are accumulating breaking changes for major cuts, and json-render has stalled at zero merges despite heavy inbound work. Notably, A2UI is emerging as a shared protocol layer — CopilotKit hosts an A2UI playground (#8388) while the a2ui project syncs Google's internal catalog to its public repo (#4797), signaling early cross-project standardization.

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Release Status | Throughput Signal |
|---|---|---|---|---|
| **a2ui** | 42 touched (39 open / 3 closed) | 50 touched (46 open / 4 completed) | None — 5 breaking-change PRs queued for v1.0 | Highest volume; completion ratio ~9%, review backlog 2–3+ weeks |
| **OpenUI** | 12 new open / 0 closed | 10 active (7 open / 3 merged) | **3 patch releases shipped** (react-headless 0.20.6, react-ui 0.20.6, cli 0.6.5) | Fastest cycle: same-day issue→fix→release; issues not yet closed |
| **json-render** | 5 updated | 17 open (16 from a single contributor) | None; npm stuck at 0.24.0, no GitHub Releases ever | **0 merges, 0 closures** — inbound value with zero outbound throughput |
| **CopilotKit** | 3 new open | 21 touched (16 open / 5 merged/closed) | None — "2.0.0" WIP PR (#8185) open ~6 weeks | Healthiest balance: ~24% merge rate, same-day closures on small PRs |

---

## 3. Shared Feature Directions

| Direction | Projects | Specific Evidence |
|---|---|---|
| **MCP / tool-calling robustness** | OpenUI, json-render, CopilotKit | OpenUI #1866 (tool results return `null`, text joined without separators); json-render #575–#578 (acyclic flat schemas for Gemini/OpenAI, JSON-stringified args, union error unwrapping); CopilotKit @​ag-ui/langgraph bumps and action-parameter typing |
| **LLM output validity / anti-hallucination** | All four | json-render #588 (default prompt *induces* hallucinated components); a2ui's 16-issue conformance wave #4772–#4795; OpenUI lang-core #1978/#1980 (parser fragility); CopilotKit #8816 (integer→string schema coercion) |
| **Streaming correctness & state recovery** | a2ui, CopilotKit | a2ui Express stream desync #4812/#4825 and the 7-comment reconnect API request #4620; CopilotKit run-serialization race #8794 and stream recovery #8811 |
| **Multi-channel chat delivery** | OpenUI, CopilotKit | OpenUI's 5-channel suite + Feishu/Lark request #1951; CopilotKit hostable multi-tenant Slack/Teams adapters #8810 |
| **Coding-agent-first DX** | OpenUI, CopilotKit, a2ui | OpenUI non-TTY key minting #1966 (167 failed agent runs cited); CopilotKit app-builder skills #8815; a2ui `simple_chat` samples refresh #4693 |
| **Docs & onboarding debt** | All four | a2ui's 7-issue docs purge (#4805–#4811); json-render #258 (8.5-month-old "can't build the project" thread); CopilotKit's stacked docs re-architecture; OpenUI template refresh #1932 |

---

## 4. Differentiation Analysis

| Dimension | a2ui | OpenUI | json-render | CopilotKit |
|---|---|---|---|---|
| **Core focus** | Protocol & wire-format specification (pre-1.0) | Component library + channel adapters + Cloud gateway | Multi-target JSON-spec renderer (8 renderers incl. Ink, PDF, Email) | Full-stack agent framework (runtime, chat UI, Learning, integrations) |
| **Target users** | SDK/renderer implementers; enterprise (Delphi VCL #4624); multi-catalog apps | Developers shipping agent chat frontends; Chinese enterprise (Feishu) | Library adopters embedding LLM→UI; TUI/agent-terminal use cases | Production app builders; LangGraph/FastAPI/AG-UI backends |
| **Technical approach** | Multi-SDK parity (TypeScript, Python, Dart, Swift), conformance YAML, server-side macros | React headless+UI split, lang-core DSL, channels SDK, hosted Cloud | Schema validation with self-repair (#605), satori image rendering, RFC 6901/6902 pointers | Runtime intelligence, Compose-based generative UI (#8819), open.bot playground |
| **Governance posture** | Google-influenced, institutional spec rigor | Small core team + Changesets automation | Maintainer-silent; one external contributor carrying the fix queue | Commercial-backed, deliberate v1→v2 migration path |

The clearest split: **a2ui is building the protocol** others may target; **CopilotKit is building the product framework** on top of agent infra; **OpenUI is building the frontend toolkit + delivery channels**; **json-render is building the rendering substrate** that everything else could sit on.

---

## 5. Community Momentum & Maturity

- **a2ui — highest volume, implementer-grade maturity.** ~30 issues in 2 days, 15+ contributors, near-instant triage (`first-line-handled` labels), and a third-party ecosystem forming (new renderer submissions, Google internal→public catalog sync). Weakness: 46 open PRs vs 4 completions — **review bandwidth, not engineering capacity, is the ceiling**; a P1 (#4009) sits untriaged for 6 weeks.
- **CopilotKit — healthiest throughput balance.** 5 merges in 24h, two *independent* same-day fix PRs for the same bug (#8817/#8818) — a strong signal of an engaged contributor pool. Risks: 0 👍 reactions across items, an opaque 6-week "2.0.0" mega-PR, and interdependent docs stacks prone to rot.
- **OpenUI — fastest iteration, narrowest base.** 3 releases in one day and a tight issue→fix loop, but heavily concentrated: one contributor filed 7 of 12 issues, and two critical parser bugs (#1980 exponential blowup — a DoS vector on untrusted input; #1978 apostrophe destroying full replies) sit untriaged with 0 comments.
- **json-render — paradoxical and at-risk.** Deep external investment (16 researched fix PRs from one contributor in a day, covering a live CVE) but **zero maintainer response, zero merges, zero releases**. Users on 0.24.0 remain exposed to CVE-2026-94545 and a secret-leaking tui peer pin (#562). If throughput doesn't recover, this fix corpus will fork or rot.

---

## 6. Trend Signals

1. **Coding agents are now a primary user class.** OpenUI fixed non-TTY key minting specifically because agents failed 167 times; CopilotKit maintains agent skills as docs. Design for headless, non-interactive, machine-driven workflows is no longer optional.
2. **MCP is the interop layer of record.** Three of four projects spent today's effort on MCP/tool-schema correctness — compatibility failures with Gemini/OpenAI tool calling are the new "browser compatibility" problem.
3. **The quality frontier is LLM-output validity.** Every project's top bugs trace to models emitting malformed or hallucinated specs (json-render #588 being the starkest: the library's own default prompt encourages hallucination). Expect validation-plus-auto-repair patterns (json-render #605) and conformance suites (a2ui) to become standard.
4. **Protocol standardization is beginning.** A2UI's Google-backed 1.0 push, CopilotKit's A2UI playground, and multi-SDK renderer ports (including Delphi) suggest the space is consolidating around a wire format — early-mover bets matter now.
5. **Streaming state reconciliation is the production blocker.** Reconnect/late-join recovery (a2ui #4620, 7 comments), race conditions (CopilotKit #8794), and progressive-rendering desync (a2ui #4812) all show users deploying these stacks for real-time, resilient sessions — not demos.
6. **Review bandwidth is the ecosystem-wide constraint.** Every digest names maintainer throughput as the bottleneck (a2ui's 2–3-week PR queue, CopilotKit's 7.5-week #7971, json-render's total stall). For adopters: **contributor responsiveness, not star count, is the maturity metric to evaluate** — OpenUI and CopilotKit currently clear that bar, a2ui clears it for issues but not PRs, and json-render does not.

---

## Per-Project Reports

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui Project Digest — 2026-12-16

---

## 1. Today's Overview

a2ui shows **very high activity** for the reporting window: 42 issues (39 open, 3 closed) and 50 PRs (46 open, 4 completed) touched in the last 24 hours, with no new release published. The project is clearly in an intense **v1.0 hardening phase**: a systematic spec-conformance audit by [gspencergoog](https://github.com/gspencergoog) produced ~16 discrepancy issues on 2026-12-14 (#4772–#4795), all traced to "porting a renderer to use 1.0," and a large alignment PR ([#4798](https://redirect.github.com/a2ui-project/a2ui/pull/4798)) landed in response. Parallel workstreams include a Python macro-system overhaul (three breaking-change PRs in flight), Express stream correctness fixes, and a coordinated documentation modernization sprint to purge v0.8/v0.9 references. Project health is strong — 15+ distinct contributors, near-immediate triage (most new issues carry `first-line-handled`), and same-day fix PRs — but **review bandwidth is the emerging bottleneck**, with several community PRs sitting in `needs review` for 2–3+ weeks.

---

## 2. Releases

No new releases in this period. Notably, **five breaking-change PRs are queued without a version cut** ([#4801](https://redirect.github.com/a2ui-project/a2ui/pull/4801), [#4824](https://redirect.github.com/a2ui-project/a2ui/pull/4824), [#4534](https://redirect.github.com/a2ui-project/a2ui/pull/4534), [#4528](https://redirect.github.com/a2ui-project/a2ui/pull/4528), [#4817](https://redirect.github.com/a2ui-project/a2ui/issues/4817)), signaling a significant version bump is being accumulated for the v1.0 stabilization release.

---

## 3. Project Progress

**Completed/closed in last 24h:**
- [Issue #4775](https://redirect.github.com/a2ui-project/a2ui/issues/4775) (P1) — v1.0 catalog definition schema/authoring rules alignment; closed same day the alignment PR opened.
- [Issue #4783](https://redirect.github.com/a2ui-project/a2ui/issues/4783) (P2) — UAX 31 catalog-load error category alignment; closed.
- [PR #4797](https://redirect.github.com/a2ui-project/a2ui/pull/4797) — Foundation catalog v0.1 → v1 schema (`1.0.0-alpha.8`), syncing Google's internal catalog into the public repo; closed.
- [PR #3283](https://redirect.github.com/a2ui-project/a2ui/pull/3283) — docs: `RendererState`, `validate_payload`, and "cost of a response" rules for the agent module blueprint; closed after ~2 months open.
- (1 additional closed issue and 2 completed PRs fall outside the top-ranked excerpt.)

**Advancing in flight:**
- **v1.0 spec alignment:** [#4798](https://redirect.github.com/a2ui-project/a2ui/pull/4798) unifies wire JSON schemas, protocol docs, blueprints, and generated SDK artifacts across the settled v1.0 decisions (resolves #4772 et al.).
- **Cross-SDK behavioral fix:** [#4801](https://redirect.github.com/a2ui-project/a2ui/pull/4801) (breaking) propagates `addCatalog` to active surfaces across TypeScript, Python, Dart, and Swift, and adds `null` literal parsing to `ExpressionParser`.
- **Python macro pipeline:** [#4533](https://redirect.github.com/a2ui-project/a2ui/pull/4533) (TransformerPipeline + macro-safe streaming), [#4534](https://redirect.github.com/a2ui-project/a2ui/pull/4534) (pipeline pruning for hiding/compaction), [#4824](https://redirect.github.com/a2ui-project/a2ui/pull/4824) (stateless `MacroExpander`).
- **Express stream:** [#4825](https://redirect.github.com/a2ui-project/a2ui/pull/4825) fixes the RendererState/renderer desync from [#4812](https://redirect.github.com/a2ui-project/a2ui/issues/4812) — filed the day after the bug report.
- **Samples:** [#4693](https://redirect.github.com/a2ui-project/a2ui/pull/4693) refreshes the `simple_chat` examples for the 1.0 text-only protocol revisit.

---

## 4. Community Hot Topics

**Most active issue (7 comments, highest by far):**
- [#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620) (P1, mogera551, since 2026-12-05) — a call returning the messages needed to rebuild `RendererState` for a renderer that **reconnects or joins late**. This is a durable, real-world robustness gap (page refresh, multi-device, transient disconnects) and the clearest community priority in the data.

**Second tier (2 comments each):**
- [#4788](https://redirect.github.com/a2ui-project/a2ui/issues/4788) — `formatString` null-argument parsing and validation-time vs. evaluation-time error semantics; precision demanded by implementers.
- [#4812](https://redirect.github.com/a2ui-project/a2ui/issues/4812) — Express stream: healed component superseded by a trailing `id="..."` is restored in state but not on the renderer (fix already posted: [#4825](https://redirect.github.com/a2ui-project/a2ui/pull/4825)).
- [#4775](https://redirect.github.com/a2ui-project/a2ui/issues/4775) (closed), [#4781](https://redirect.github.com/a2ui-project/a2ui/issues/4781), [#4773](https://redirect.github.com/a2ui-project/a2ui/issues/4773), [#4785](https://redirect.github.com/a2ui-project/a2ui/issues/4785), [#4795](https://redirect.github.com/a2ui-project/a2ui/issues/4795) — the v1.0 spec-conformance discrepancy wave.

**Underlying needs analysis:** Comment concentration reveals two distinct constituencies: (a) **SDK/renderer implementers porting to v1.0**, who need exact schema/conformance consistency and are blocked by any divergence between wire schemas, prose, blueprints, and conformance YAML; and (b) **streaming-first users**, for whom Express progressive rendering and state reconciliation on reconnect determine production viability. Both groups are sophisticated external integrators — a strong signal of an maturing ecosystem.

---

## 5. Bugs & Stability

Ranked by severity (13 of the 30 shown issues are P1). No crashes or regressions reported; today's bugs are **correctness and conformance defects**, not outages.

| Rank | Issue | Severity | Description | Fix status |
|---|---|---|---|---|
| 1 | [#4772](https://redirect.github.com/a2ui-project/a2ui/issues/4772) | P1 | Wire `error` contract: error codes, `surfaceId`/`functionCallId`, empty-surfaceId sentinel | Fix in [#4798](https://redirect.github.com/a2ui-project/a2ui/pull/4798) |
| 2 | [#4773](https://redirect.github.com/a2ui-project/a2ui/issues/4773), [#4774](https://redirect.github.com/a2ui-project/a2ui/issues/4774), [#4776](https://redirect.github.com/a2ui-project/a2ui/issues/4776), [#4779](https://redirect.github.com/a2ui-project/a2ui/issues/4779), [#4780](https://redirect.github.com/a2ui-project/a2ui/issues/4780), [#4781](https://redirect.github.com/a2ui-project/a2ui/issues/4781), [#4782](https://redirect.github.com/a2ui-project/a2ui/issues/4782), [#4778](https://redirect.github.com/a2ui-project/a2ui/issues/4778) | P1 | Spec/blueprint/conformance contradictions: action schema, FunctionCall multi-catalog lock-in, surface lifecycle, CheckRule message precedence, `@index` error semantics, DynamicNumber/String coercion, agentOnly validation timing, `requiresUserActivation` pairing | Bulk fix in [#4798](https://redirect.github.com/a2ui-project/a2ui/pull/4798) |
| 3 | [#4766](https://redirect.github.com/a2ui-project/a2ui/issues/4766) | P1 | Python macros: auto-ID collisions across messages on the same surface | Redesigned via stateless [#4824](https://redirect.github.com/a2ui-project/a2ui/pull/4824) |
| 4 | [#4009](https://redirect.github.com/a2ui-project/a2ui/issues/4009) | P1 | Angular `SurfaceComponent` hardcodes v0.9 selector — **no fix PR** | Unaddressed since 11-05 |
| 5 | [#4812](https://redirect.github.com/a2ui-project/a2ui/issues/4812) | P2 | Express stream: superseded healed component desync between RendererState and renderer | Fix PR [#4825](https://redirect.github.com/a2ui-project/a2ui/pull/4825) (open, filed next day) |
| 6 | [#4785](https://redirect.github.com/a2ui-project/a2ui/issues/4785) | P2 | `addCatalog` not applied to pre-existing surfaces | Fix PR [#4801](https://redirect.github.com/a2ui-project/a2ui/pull/4801) (breaking) |
| 7 | [#4788](https://redirect.github.com/a2ui-project/a2ui/issues/4788) | P2 | `${f(x: null)}` parses to `""` instead of `null`; validation- vs. evaluation-time error confusion | Partially addressed by `null` parsing in [#4801](https://redirect.github.com/a2ui-project/a2ui/pull/4801) |
| 8 | [#4789](https://redirect.github.com/a2ui-project/a2ui/issues/4789), [#4791](https://redirect.github.com/a2ui-project/a2ui/issues/4791), [#4795](https://redirect.github.com/a2ui-project/a2ui/issues/4795) | P2 | DataModel primitive root/RFC 6901 paths, renderer_capabilities strictness, root combinators on catalog components | Covered by [#4798](https://redirect.github.com/a2ui-project/a2ui/pull/4798) scope |

**Stability-adjacent (pre-existing, still unreviewed):** [#4360](https://redirect.github.com/a2ui-project/a2ui/pull/4360) (Dart `RegExp` exponential backtracking on ambiguous nullable groups — ReDoS-class, open since 11-22) and [#4397](https://redirect.github.com/a2ui-project/a2ui/pull/4397) (unbounded number/currency formatter caches — memory leak, since 11-24).

---

## 6. Feature Requests & Roadmap Signals

- **[#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620)** (P1, 7 comments) — RendererState rebuild API for reconnecting/late-joining renderers. The strongest roadmap signal in the dataset; near-essential for production streaming agents.
- **[#4813](https://redirect.github.com/a2ui-project/a2ui/issues/4813)** (P2) — Express stream: restore healed `text` when its statement is rejected; completes the Express correctness triad with #4812/#4825.
- **[#4823](https://redirect.github.com/a2ui-project/a2ui/issues/4823)** — ergonomic authoring/bundling/validation of prompt examples using macros (follows the #4564 macro thread).
- **[#4811](https://redirect.github.com/a2ui-project/a2ui/issues/4811)** — CI check flagging removed A2UI APIs and deprecated MIME types in docs/READMEs.
- **[#4806](https://redirect.github.com/a2ui-project/a2ui/issues/4806)** — `TechArticle` JSON-LD (`datePublished`/`dateModified`) on a2ui.org doc pages.
- **[#4009](https://redirect.github.com/a2ui-project/a2ui/issues/4009)** — unified `<a2ui-surface>` Angular selector across protocol versions.

**Next-version prediction:** The queued work strongly suggests the next release is a **v1.0 stabilization cut** bundling: (1) the full spec/schema alignment from [#4798](https://redirect.github.com/a2ui-project/a2ui/pull/4798); (2) breaking behavioral changes — `addCatalog` propagation ([#4801](https://redirect.github.com/a2ui-project/a2ui/pull/4801)) and the stateless MacroExpander + pipeline pruning trio ([#4824](https://redirect.github.com/a2ui-project/a2ui/pull/4824), [#4534](https://redirect.github.com/a2ui-project/a2ui/pull/4534), [#4528](https://redirect.github.com/a2ui-project/a2ui/pull/4528)); (3) Express stream fixes ([#4825](https://redirect.github.com/a2ui-project/a2ui/pull/4825)); and (4) the Foundation catalog v1. The [#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620) reconnect API is the most likely *new* feature candidate given its comment velocity and P1 status, while the docs wave (#4805–#4811) reads as pre-release cleanup.

---

## 7. User Feedback Summary

**Pain points:**
- **Spec inconsistency is the #1 implementer friction.** The entire #4772–#4795 wave was generated by porting a renderer to v1.0 — third-party implementers cannot ship when wire schemas, prose, blueprints, and conformance suites disagree on details like null parsing, error codes, and coercion rules.
- **Stale documentation after rapid evolution** (v0.8 → v0.9 → v0.9.1 → v1.0): yjbanov's seven-issue docs sweep (#4805–#4811) documents legacy links, wrong version pointers in Lit/SwiftUI/Python READMEs, and no automated guard against removed-API references — a newcomer onboarding tax.
- **Streaming UX edge cases:** Express progressive healing leaves orphaned components/text on the renderer ([#4812](https://redirect.github.com/a2ui-project/a2ui/issues/4812), [#4813](https://redirect.github.com/a2ui-project/a2ui/issues/4813)).
- **No state recovery on reconnect** ([#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620)) — refresh/disconnect scenarios lose surfaces.
- **Python macro ergonomics:** statefulness, error swallowing, and ID collisions ([#4766](https://redirect.github.com/a2ui-project/a2ui/issues/4766), [#4528](https://redirect.github.com/a2ui-project/a2ui/pull/4528), [#4823](https://redirect.github.com/a2ui-project/a2ui/issues/4823)).

**Use cases observed:** streaming AI-agent frontends with progressive rendering, multi-catalog UIs, server-side macro expansion for model-facing components, and enterprise desktop targets (Delphi/C++Builder VCL renderer, [#4624](https://redirect.github.com/a2ui-project/a2ui/pull/4624)).

**Sentiment:** Net positive — near-instant triage on new issues, same-day fix PRs (#4825 responding to #4812), and ecosystem growth (new renderer submissions; Google internal→public catalog sync in #4797) indicate a healthy, maturing project. The main dissatisfaction vector is **review latency** for external contributions.

---

## 8. Backlog Watch

Items needing maintainer attention, ordered by age × severity:

| Item | Age | Status | Concern |
|---|---|---|---|
| [Issue #4009](https://redirect.github.com/a2ui-project/a2ui/issues/4009) (P1, Angular selector) | ~6 weeks (since 11-05) | `needs-triage`, 1 comment | P1 still untriaged; blocks unified Angular integration |
| [PR #4360](https://redirect.github.com/a2ui-project/a2ui/pull/4360) (Dart regex backtracking) | ~3.5 weeks | open | ReDoS-class stability risk unmerged |
| [PR #4397](https://redirect.github.com/a2ui-project/a2ui/pull/4397) (formatter cache bounds) | ~3 weeks | `needs review`, `needs-triage` | Memory-leak fix stalled |
| [PR #4410](https://redirect.github.com/a2ui-project/a2ui/pull/4410) (function-result validation) | ~3 weeks | `needs review` | Validation gap in `web_core` |
| [PR #4449](https://redirect.github.com/a2ui-project/a2ui/pull/4449) (Angular `data-a2ui-id`) | ~2.5 weeks | `needs review` | Blocks Composer/devtools/test integration |
| [Issue #4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620) (P1, reconnect API) | 11 days | 7 comments, open | Most-discussed item awaiting a design decision |
| [PR #4624](https://redirect.github.com/a2ui-project/a2ui/pull/4624) (Delphi VCL renderer) | 11 days | `needs review` | Ecosystem contribution awaiting merge |
| [PR #4667](https://redirect.github.com/a2ui-project/a2ui/pull/4667) / [#4668](https://redirect.github.com/a2ui-project/a2ui/pull/4668) (Unicode length, email validation) | ~1 week | `needs review` | Cross-SDK parity fixes |

**Advisory:** Review throughput is the project's current constraint — new issue creation (≈30 in two days) far outpaces PR completion (4 in 24h). Additionally, merging the spec realignment in [#4798](https://redirect.github.com/a2ui-project/a2ui/pull/4798) will likely force rebases of in-flight conformance PRs ([#4715](https://redirect.github.com/a2ui-project/a2ui/pull/4715), [#4667](https://redirect.github.com/a2ui-project/a2ui/pull/4667), [#4668](https://redirect.github.com/a2ui-project/a2ui/pull/4668)); landing it early would reduce total churn.

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI Project Digest — 2026-12-16

**Repo:** [thesysdev/openui](https://github.com/thesysdev/openui) | **Reporting window:** activity through 2026-12-15

---

## 1. Today's Overview

OpenUI shows a healthy, fast-cycle maintenance posture: **12 open issues** (0 closed), **10 PRs active** (7 open / 3 merged-closed), and **3 patch releases shipped in a single day**. The project exhibits an unusually tight issue→fix loop — several bugs filed on 12-15 (GFM rendering, DatePicker a11y, ScatterChart domain padding) already have same-day fix PRs from the community. Core maintainer activity (Aditya-thesys, AbhinRustagi) is visible in both releases and open fixes, while a single QA-heavy contributor (shtefcs) filed 7 of the 12 issues, all detailed and reproducible. The one caution flag: **no issues were closed today**, so the fix pipeline is accumulating in open PRs rather than resolving issues; and a cluster of fresh `lang-core` parser bugs (exponential expansion, apostrophe fragility) remains untriaged with 0 comments.

---

## 2. Releases

Three patch releases, cut via the Changesets bot ([PR #1969](https://redirect.github.com/thesysdev/openui/pull/1969)). **No breaking changes; migration is a routine patch bump.**

| Package | Version | Change |
|---|---|---|
| `@openuidev/react-headless` | 0.20.6 | [#1965](https://redirect.github.com/thesysdev/openui/pull/1965) — a failed frontend-token mint now surfaces the mint route's own error message instead of a generic failure |
| `@openuidev/react-ui` | 0.20.6 | Dependency bump to `react-headless@0.20.6` |
| `@openuidev/cli` | 0.6.5 | [#1966](https://redirect.github.com/thesysdev/openui/pull/1966) — `generate-api-key` now works without a TTY, so coding agents (Claude Code, Codex, Cursor) can mint keys non-interactively |

The CLI change is the most operationally significant: previously every non-TTY run failed with `INTERACTIVE_REQUIRED` (the PR cites 167 failed agent-initiated runs), blocking agentic onboarding.

---

## 3. Project Progress

**Merged/closed today:**
- [#1965](https://redirect.github.com/thesysdev/openui/pull/1965) — templates (`openui-cloud`, LangGraph, Vercel AI SDK) now show the Gateway's explanatory refusal message in chat instead of a bare `500 Internal Server Error` (e.g., paid model selected on an org with no credits).
- [#1966](https://redirect.github.com/thesysdev/openui/pull/1966) — non-interactive `generate-api-key` for coding agents; released as `cli@0.6.5`.
- [#1969](https://redirect.github.com/thesysdev/openui/pull/1969) — release/versioning PR; produced the three releases above.

**In-flight fixes (open PRs) advancing the codebase:**
- [#1979](https://redirect.github.com/thesysdev/openui/pull/1979) — GFM (tables, strikethrough, bare URLs) enabled by default in `MarkDownRenderer` (fixes #1968).
- [#1973](https://redirect.github.com/thesysdev/openui/pull/1973) — accessible `<button>` trigger replacing the click-only `<div>` in `FloatingDatePickerRenderer` (fixes #1972).
- [#1971](https://redirect.github.com/thesysdev/openui/pull/1971) — domain padding for `ScatterChart` scales (fixes #1970).
- [#1974](https://redirect.github.com/thesysdev/openui/pull/1974) — spec `promptOptions` sent as `systemPromptOptions`, fixing a 400 rejection from OpenUI Cloud in `generateSystemPrompt({ cloud: true })`.
- [#1953](https://redirect.github.com/thesysdev/openui/pull/1953) — batch of Intelligent UI QA fixes (flashcard state, `$variable` item binding read/write in lang-core).
- [#1932](https://redirect.github.com/thesysdev/openui/pull/1932) / [#1961](https://redirect.github.com/thesysdev/openui/pull/1961) — template/dependency refresh and integrations docs additions.

---

## 4. Community Hot Topics

- **[#1968 — GFM rendering in MarkDownRenderer](https://redirect.github.com/thesysdev/openui/issues/1968)** (4 comments): the day's most-discussed issue. `TextContent` renders GFM tables but `MarkDownRenderer` outputs raw pipes — a parity gap that directly degrades chat UI quality. Community response was immediate: fix PR [#1979](https://redirect.github.com/thesysdev/openui/pull/1979) landed within hours. Underlying need: **rendering consistency across all markdown surfaces**, since the component already ships table components that were simply never fed GFM-parsed ASTs.
- **[#1866 — `extractToolResult` mishandles MCP results](https://redirect.github.com/thesysdev/openui/issues/1866)** (4 comments, open since 12-08): image/audio/resource tool results come back `null`; multi-block text results are joined without separators. This is the oldest active issue and reflects a **correctness requirement for MCP-based agent integrations** — users passing MCP clients as `toolProvider` are losing tool output.
- **[#1951 — Feishu/Lark channel request](https://redirect.github.com/thesysdev/openui/issues/1951)** (1 comment): `@openuidev/channels` covers Slack, Teams, Discord, Telegram, WhatsApp — Feishu users want native Card JSON 2.0 support. Signals demand from the **Chinese enterprise ecosystem**.
- **[#1924 — austere-axi adoption listing](https://redirect.github.com/thesysdev/openui/issues/1924)** (1 comment): a third-party tool giving coding agents a review-page workflow wants to be listed in `ADOPTERS.md`/integrations; PR [#1961](https://redirect.github.com/thesysdev/openui/pull/1961) already closes it. Healthy signal of real downstream adoption.

---

## 5. Bugs & Stability

Ranked by severity (🔴 high → 🟢 low):

1. 🔴 **[#1980](https://redirect.github.com/thesysdev/openui/issues/1980) — Exponential parse-time/heap blowup in lang-core 1.3.0.** Unresolved or cyclic references cause shared statements to be re-expanded at every use — unbounded CPU/memory growth, effectively a denial-of-service vector on untrusted program input. **No fix PR; 0 comments; needs immediate triage.**
2. 🔴 **[#1978](https://redirect.github.com/thesysdev/openui/issues/1978) — One apostrophe or open bracket silently destroys the entire model reply.** Models routinely prefix programs with prose like "I'll check the records first"; the parser swallows everything after the apostrophe as a string. High-frequency, silent data loss. **No fix PR; 0 comments.**
3. 🟠 **[#1866](https://redirect.github.com/thesysdev/openui/issues/1866) — MCP tool results (image/audio/resource) returned as null; text blocks joined without separator.** Functional data loss in agent integrations; 8 days old with active discussion but no fix PR.
4. 🟠 **[#1967](https://redirect.github.com/thesysdev/openui/issues/1967) — lang-core 1.x regression: union-typed array items (e.g., `Series.values: (number|null)[]`) no longer type-checked.** Programs that previously failed as `type-mismatch` now pass — a type-safety regression versus pre-1.x.
5. 🟡 **[#1972](https://redirect.github.com/thesysdev/openui/issues/1972) — DatePicker unreachable by keyboard** (a11y/WCAG). **Fix PR [#1973](https://redirect.github.com/thesysdev/openui/pull/1973) open.**
6. 🟡 **[#1968](https://redirect.github.com/thesysdev/openui/issues/1968) — GFM tables/strikethrough/links as raw text.** **Fix PR [#1979](https://redirect.github.com/thesysdev/openui/pull/1979) open.**
7. 🟡 **[#1970](https://redirect.github.com/thesysdev/openui/issues/1970) — ScatterChart points clipped at plot edges.** **Fix PR [#1971](https://redirect.github.com/thesysdev/openui/pull/1971) open.**
8. 🟢 **[#1964](https://redirect.github.com/thesysdev/openui/issues/1964)** (`node="[object Object]"` attribute leaking to DOM), **[#1962](https://redirect.github.com/thesysdev/openui/issues/1962)** (citation markers with no backing source delete surrounding text), **[#1963](https://redirect.github.com/thesysdev/openui/issues/1963)** (citations lack visible numbering) — rendering polish items. No fix PRs yet.

**Stability note:** the two 🔴 items both sit in lang-core's parser robustness — a pattern worth a maintainer-level review.

---

## 6. Feature Requests & Roadmap Signals

- **Feishu/Lark channel** ([#1951](https://redirect.github.com/thesysdev/openui/issues/1951)) — the strongest forward-looking signal. The channels architecture already supports five platforms; Feishu is the natural next target. **Prediction: likely a near-term minor version feature** given the request's specificity (Card JSON 2.0) and existing precedent.
- **Integrations catalog growth** ([#1961](https://redirect.github.com/thesysdev/openui/pull/1961)) — PaperButterfly + austere-axi listings, merges imminently.
- **Coding-agent-first DX** — today's merged CLI work (#1966) plus austere-axi adoption shows deliberate investment in agentic workflows; expect further agent onboarding polish.
- **Prediction for next patch cycle:** given the same-day issue→PR pattern, `react-ui@0.20.7` will likely bundle #1979 (GFM), #1973 (datepicker a11y), and #1971 (scatter padding); `#1974`'s `systemPromptOptions` fix is a candidate for a lang-core/py-server patch.

---

## 7. User Feedback Summary

- **Pain points cluster around rendering parity and parser robustness:** `MarkDownRenderer` vs `TextContent` behavioral divergence (#1968, #1963, #1964) is the single most recurring theme; silent parse failures on model prose (#1978) undermine trust in streaming output.
- **Integration friction is real but being addressed fast:** onboarding errors (bare 500s, #1965) and agent key minting (#1966) were both fixed and released same-day — strong satisfaction signal for responsiveness.
- **Use cases emerging:** chat frontends for coding agents (Claude Code/Codex/Cursor), MCP-based tool provider setups, enterprise messaging channels (Slack/Teams…, requesting Feishu), and review-page UX for agent outputs.
- **Tone:** issue reports are unusually high-quality (repro snippets, package versions, root-cause hypotheses), indicating an engineering-savvy user base. Dissatisfaction is mild and specific; nothing suggests systemic abandonment.

---

## 8. Backlog Watch

| Item | Age | Status | Concern |
|---|---|---|---|
| [#1866](https://redirect.github.com/thesysdev/openui/issues/1866) (MCP `extractToolResult`) | 8 days, 4 comments | No fix PR | Oldest active issue; MCP data loss — top triage priority |
| [#1980](https://redirect.github.com/thesysdev/openui/issues/1980) (exponential parse) | 1 day, 0 comments | Untriaged | Severe resource-consumption bug; risk of stalling |
| [#1978](https://redirect.github.com/thesysdev/openui/issues/1978) (apostrophe kills reply) | 1 day, 0 comments | Untriaged | Silent total-output loss; high user impact |
| [#1967](https://redirect.github.com/thesysdev/openui/issues/1967) (union-array type-check regression) | 1 day, 1 comment | No fix PR | lang-core correctness regression |
| [#1951](https://redirect.github.com/thesysdev/openui/issues/1951) (Feishu channel) | 2 days, 1 comment | Awaiting maintainer response | Feature request needing a yes/no roadmap signal |
| [PR #1932](https://redirect.github.com/thesysdev/openui/pull/1932) (templates refresh) | 5 days open | Bot-maintained | Stale-ish; needs review/merge |
| [PR #1953](https://redirect.github.com/thesysdev/openui/pull/1953) (Intelligent UI QA batch) | 2 days open | Under review | Multi-fix commit series; merge would unblock several QA issues |

**Maintainer attention recommended:** triage the two 🔴 lang-core parser bugs (#1980, #1978) and respond to #1866 and #1951 — the rest of the pipeline is moving well on its own.

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render Project Digest — 2026-12-16

**Repo:** [vercel-labs/json-render](https://github.com/vercel-labs/json-render) · **Current published version:** 0.24.0 (npm; no GitHub Releases used)

---

## 1. Today's Overview

json-render shows high inbound volume but zero throughput: 22 items were updated in the last 24h (5 issues, 17 PRs), yet **nothing was merged, closed, or released**. Activity is heavily concentrated in a single contributor ([lahfir](https://github.com/vercel-labs/json-render/pulls?q=is:pr+author:lahfir)), who authored 16 of the 17 PRs — 13 of them opened on 2026-12-15 alone, largely as a stacked/dependent chain. Four of the five open issues now have matching open fix PRs; only the newest hallucination bug ([#588](https://redirect.github.com/vercel-labs/json-render/issues/588)) lacks one. Health signal: strong external investment in the codebase, but a growing review backlog — 17 PRs awaiting first merge and no release cadence visible on GitHub.

## 2. Releases

No new releases in the last 24h. The repository has no GitHub Releases at all; issue reports indicate the current npm version is 0.24.0 (`@json-render/core`, `@json-render/react`, `@json-render/tui`).

## 3. Project Progress

**Merged/closed today: 0.** All progress is in-flight, unmerged work:

- **MCP tool-calling robustness** (visible parts of a 4-part stack, [#575–#578](https://redirect.github.com/vercel-labs/json-render/pull/578)): [#576](https://redirect.github.com/vercel-labs/json-render/pull/576) accepts JSON-stringified `spec` args; [#577](https://redirect.github.com/vercel-labs/json-render/pull/577) unwraps Zod union errors into actionable messages; [#578](https://redirect.github.com/vercel-labs/json-render/pull/578) makes flat-tree tool schemas acyclic/compact so Gemini and OpenAI tool calling stop breaking on `$ref` cycles and oversized `$defs`.
- **Security:** [#598](https://redirect.github.com/vercel-labs/json-render/pull/598) upgrades satori 0.19.3/0.25.0 → 0.65.0 (CVE-2026-94545) and fixes border-box layout in `@json-render/image`.
- **Core hardening:** [#589](https://redirect.github.com/vercel-labs/json-render/pull/589) canonical RFC 6901/6902 pointer codec (escapes `/` and `~` in state-store keys); [#592](https://redirect.github.com/vercel-labs/json-render/pull/592) validates `repeat` shape before traversal; [#594](https://redirect.github.com/vercel-labs/json-render/pull/594) supports numeric strings in `gt/gte/lt/lte` visibility conditions; [#593](https://redirect.github.com/vercel-labs/json-render/pull/593) aligns `DynamicValueSchema` with `resolveActionParam`.
- **New features:** [#603](https://redirect.github.com/vercel-labs/json-render/pull/603) adds `between`/`lengthBetween` validators + missing-arg warnings; [#605](https://redirect.github.com/vercel-labs/json-render/pull/605) drives misplaced-prop validation and auto-repair from one `MISPLACED_ELEMENT_FIELDS` table.
- **Cross-renderer parity:** [#590](https://redirect.github.com/vercel-labs/json-render/pull/590) replaces hand-rolled state-path walking in 8 renderers (React, Ink, Solid, Vue, Svelte, React Native, React PDF, React Email) with `getByPath`.
- **Long-dormant community PR revived:** [#327](https://redirect.github.com/vercel-labs/json-render/pull/327) (malformed array path indexes, open since 2026-08-21) was touched today but still unmerged.

## 4. Community Hot Topics

- **[#258 — "How is anyone able to run this project?"](https://redirect.github.com/vercel-labs/json-render/issues/258)** (4 comments, open since 2026-04-02, most-discussed item). Re-activated today via fix PR [#600](https://redirect.github.com/vercel-labs/json-render/pull/600) ("Fixes #258"). *Underlying need:* reproducible builds and onboarding docs — the reporter's frustration ("This isn't a trick question") is a loud DX signal.
- **[#588 — catalog.prompt() default prompt induces hallucination](https://redirect.github.com/vercel-labs/json-render/issues/588)** (2 comments, filed 2026-12-14). *Underlying need:* guardrails ensuring models emit only catalog components and real data — a core quality requirement for an LLM-to-UI library, and the only open issue with no fix PR.
- **[#562 — tui peer range leaks `agent: "secret"` in snapshots](https://redirect.github.com/vercel-labs/json-render/issues/562)** (2 comments). *Underlying need:* dependency hygiene for agent TUIs that handle secret inputs.
- Notably, all 17 open PRs show **zero reactions and no comment threads** — discussion is not happening on the contribution side; review bandwidth is the bottleneck.

## 5. Bugs & Stability (ranked by severity)

| # | Severity | Bug | Fix PR |
|---|----------|-----|--------|
| 1 | **High — security (dependency)** | Vulnerable satori 0.19.3/0.25.0 (GHSA-wx4j-mvgx-mqwp / CVE-2026-94545) in root, `@json-render/image`, `examples/image` | [#598](https://redirect.github.com/vercel-labs/json-render/pull/598) (open) |
| 2 | **High — privacy/security** | [#562](https://redirect.github.com/vercel-labs/json-render/issues/562): peer range `tui ^0.2.1` pins users to a tui that leaks `agent: "secret"` text into `snapshot.screen` (masked only since tui 0.3.0) | [#599](https://redirect.github.com/vercel-labs/json-render/pull/599) (open; bumps peer to `>=0.5.0 <0.6.0`) |
| 3 | **High — onboarding blocker** | [#258](https://redirect.github.com/vercel-labs/json-render/issues/258): fresh clones fail to build (root `dev` hardcodes `--concurrency 50`, breaks under Turborepo) | [#600](https://redirect.github.com/vercel-labs/json-render/pull/600) (open) |
| 4 | Medium — compatibility | [#573](https://redirect.github.com/vercel-labs/json-render/issues/573): `@json-render/tui` won't build/run under scriptc 0.5.2 (`Promise.race` iterator typing in `src/machine.ts` ~L1043, dynamic `frame.theme` indexing, `Object.defineProperty` patch) | [#601](https://redirect.github.com/vercel-labs/json-render/pull/601) (open) |
| 5 | Medium — correctness, **no fix yet** | [#588](https://redirect.github.com/vercel-labs/json-render/issues/588): default prompt tells the model to invent data and name components outside the catalog | none |
| 6 | Medium — correctness | [#296](https://redirect.github.com/vercel-labs/json-render/issues/296): `DynamicValueSchema` false-positives vs. `resolveActionParam` runtime contract | [#593](https://redirect.github.com/vercel-labs/json-render/pull/593) (open) |

**Regressions surfaced inside PR descriptions:** date-only `$format` shifts a day in negative UTC offsets + `RangeError` on invalid dates ([#595](https://redirect.github.com/vercel-labs/json-render/pull/595), from #348); `$truncate` suffix exceeds the length budget ([#596](https://redirect.github.com/vercel-labs/json-render/pull/596), from #306); `repeat: null` crashes `validateSpec` ([#592](https://redirect.github.com/vercel-labs/json-render/pull/592)); MCP schema `$ref` cycles break Gemini/OpenAI ([#578](https://redirect.github.com/vercel-labs/json-render/pull/578)); JSON-stringified spec args rejected ([#576](https://redirect.github.com/vercel-labs/json-render/pull/576)); union errors collapse to "Invalid input" ([#577](https://redirect.github.com/vercel-labs/json-render/pull/577)).

**Takeaway:** every major bug has an open fix PR, but with 0 merges, users on 0.24.0 remain exposed to all of the above.

## 6. Feature Requests & Roadmap Signals

- **Agent interop as a strategic axis:** the 4-part MCP flat-tree tool schema stack ([#575–#578](https://redirect.github.com/vercel-labs/json-render/pull/578)) targets real-world agent tool-calling failures — the next version will likely materially improve MCP reliability.
- **Validator expansion:** [#603](https://redirect.github.com/vercel-labs/json-render/pull/603) (`between`, `lengthBetween`, missing-arg warnings) suggests a roadmap of richer declarative validation.
- **Self-healing specs:** [#605](https://redirect.github.com/vercel-labs/json-render/pull/605)'s single-table validation + repair points toward more auto-fix tooling.
- **Implicit feature request from [#588](https://redirect.github.com/vercel-labs/json-render/issues/588):** a catalog-constrained, anti-hallucination default prompt — a strong candidate for the next release given activity (2 comments in 2 days) and its centrality to the library's purpose.
- **Prediction for next version:** a robustness-focused 0.25.0 bundling the satori security bump, the tui peer tightening (effectively a **breaking dependency requirement** for users on tui 0.2.x), pointer codec canonicalization, and the core validation batch — contingent on maintainers reviewing the stack.

## 7. User Feedback Summary

- **Pain points:**
  - *First-run experience:* repeated failed build attempts from a fresh clone ([#258](https://redirect.github.com/vercel-labs/json-render/issues/258), 4 comments, ~8.5 months old) — the loudest complaint.
  - *LLM conformance:* the default prompt actively undermines spec validity ([#588](https://redirect.github.com/vercel-labs/json-render/issues/588)) — the library's core value proposition is at risk when models hallucinate components/data.
  - *Dependency hygiene:* users can be pinned to a leaky tui ([#562](https://redirect.github.com/vercel-labs/json-render/issues/562)) or a vulnerable satori ([#598](https://redirect.github.com/vercel-labs/json-render/pull/598)).
  - *Cross-environment compatibility:* scriptc 0.5.2 users cannot build `@json-render/tui` ([#573](https://redirect.github.com/vercel-labs/json-render/issues/573)).
  - *False positives* in schema validation block downstream tooling ([#296](https://redirect.github.com/vercel-labs/json-render/issues/296)).
- **Use cases visible in the data:** rendering agent-generated JSON UI specs across 8 renderer targets; MCP-driven UI generation for LLM agents; TUI agents handling secret inputs; satori-based image rendering.
- **Sentiment:** technically engaged but frustrated on onboarding; the flood of deeply-researched fix PRs from one external contributor signals strong perceived value, while zero 👍 reactions across all 22 items indicates thin broader engagement — value is high, community surface area is narrow, and maintainer throughput is the constraint.

## 8. Backlog Watch

- **[#258](https://redirect.github.com/vercel-labs/json-render/issues/258)** — open since 2026-04-02 (~8.5 months), 4 comments. Onboarding blocker; fix PR [#600](https://redirect.github.com/vercel-labs/json-render/pull/600) opened today — needs review/merge plus a docs follow-up.
- **[#296](https://redirect.github.com/vercel-labs/json-render/issues/296)** — open since 2026-05-23 (~7 months) with **0 comments ever**; fix PR [#593](https://redirect.github.com/vercel-labs/json-render/pull/593) arrived only today. Long silence on a schema-contract bug.
- **[PR #327](https://redirect.github.com/vercel-labs/json-render/pull/327)** (simonyang08, open since 2026-08-21, ~4 months unmerged) — overlaps with today's pointer/path work ([#589](https://redirect.github.com/vercel-labs/json-render/pull/589), [#590](https://redirect.github.com/vercel-labs/json-render/pull/590)). Maintainers should merge, fold in, or close with attribution to avoid divergent array-index semantics.
- **Aging items receiving fixes only now:** #306 (truncate), #348 (date formatting), #491 (dev concurrency) — evidence of a deep fix queue that has lagged reporting by months.
- **Triage next:** [#588](https://redirect.github.com/vercel-labs/json-render/issues/588) has no fix PR and is the most strategically important open bug (prompt-induced hallucination) — if agent UX quality is the project's direction, it should not wait months like its predecessors.

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit Project Digest — 2026-12-16

## 1. Today's Overview

CopilotKit shows strong, healthy velocity over the past 24 hours: 21 pull requests updated (16 open, 5 merged/closed) against 3 new open issues, with no release published. The standout dynamic is community responsiveness — issue [#8816](https://redirect.github.com/CopilotKit/CopilotKit/issues/8816), a JSON Schema integer-to-string conversion bug, was reported yesterday and attracted **two independent same-day fix PRs** ([#8817](https://redirect.github.com/CopilotKit/CopilotKit/pull/8817), [#8818](https://redirect.github.com/CopilotKit/CopilotKit/pull/8818)). Activity concentrates on three fronts: a large docs re-architecture stack, runtime/SDK correctness fixes, and major feature work (hostable Slack/Teams channels, a Compose-based generative UI tool). The long-open "2.0.0" WIP PR ([#8185](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185)) remains the clearest signal that a major version is being assembled. Engagement is contributor-heavy but light on reactions (0 👍 across all items), indicating an active contributor core rather than broad casual engagement.

## 2. Releases

No new releases in this period. Notable forward signal: PR [#8185](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185) ("2.0.0", open since 2026-11-03, marked WIP/do-not-merge) suggests a major version is in preparation.

## 3. Project Progress

**Closed/merged today (5 total; 4 visible in top-20):**
- [#7971](https://redirect.github.com/CopilotKit/CopilotKit/pull/7971) — `langgraph-fastapi-auth` integration starter (Next.js + CopilotKit v2 + LangGraph via FastAPI/AG-UI, user authentication before agent interaction). Closed after ~7.5 weeks open.
- [#8814](https://redirect.github.com/CopilotKit/CopilotKit/pull/8814) — Showcase eval-webhook hardened: Cloudflare origin lock with mode-based enforcement (`off`/`log`/`1`) and request body caps. Closed same day as creation.
- [#8813](https://redirect.github.com/CopilotKit/CopilotKit/pull/8813) — RFC 9116 `security.txt` served at `docs.copilotkit.ai/.well-known/security.txt`. Closed same day.
- [#8808](https://redirect.github.com/CopilotKit/CopilotKit/pull/8808) — Bing site verification meta tag for the A2UI playground. Closed same day.

**Features advancing:**
- [#8819](https://redirect.github.com/CopilotKit/CopilotKit/pull/8819) — `compose: { url }` option on the Intelligence runtime gives agents a `compose_ui` tool; results render as generative UI and are linked to chat for Learning. Fresh maintainer PR.
- [#8810](https://redirect.github.com/CopilotKit/CopilotKit/pull/8810) — Hostable Slack/Teams channel adapters: multi-workspace/tenant support, Socket Mode, outside-turn posting (all opt-in).
- [#8683](https://redirect.github.com/CopilotKit/CopilotKit/pull/8683) — Per-call `followUp` override in `respond()` for human-in-the-loop (implements #3206).
- [#8388](https://redirect.github.com/CopilotKit/CopilotKit/pull/8388) — A2UI playground served at open.bot/a2ui.

**Fixes advancing:** [#8794](https://redirect.github.com/CopilotKit/CopilotKit/pull/8794) (agent run serialization race), [#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811) (@​ag-ui/langgraph 0.0.49 bump for stream recovery), #8817/#8818 (integer schema fix).

**Docs in flight:** [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486), [#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456), [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483), [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309), [#8812](https://redirect.github.com/CopilotKit/CopilotKit/pull/8812) — per-framework quickstarts, Vue delegation-log examples, the full docs-stack preview, Python quickstart auth completion, and architecture doc corrections.

## 4. Community Hot Topics

- **[#8816](https://redirect.github.com/CopilotKit/CopilotKit/issues/8816) (3 comments — most active item):** `jsonSchemaToActionParameters` in `@copilotkit/shared` converts `integer` properties to `string` parameters and integer arrays to an invalid `integer[]` parameter type. Prompted two same-day community fix PRs: [#8817](https://redirect.github.com/CopilotKit/CopilotKit/pull/8817) (gentil93) and [#8818](https://redirect.github.com/CopilotKit/CopilotKit/pull/8818) (egg119). *Underlying need:* correctly typed action parameters are foundational for reliable LLM tool-calling — silent type coercion breaks downstream validation. Maintainers must now arbitrate between the two overlapping fixes.
- **[#8820](https://redirect.github.com/CopilotKit/CopilotKit/issues/8820) (1 comment):** React v2 should display thumbs-up/down selection state independently of Automatic Learning; v1 had this via #2545. *Underlying need:* v1→v2 feature parity in the stock chat UI — apps using custom `onThumbsUp`/`onThumbsDown` handlers currently give users no visual confirmation.
- **[#8815](https://redirect.github.com/CopilotKit/CopilotKit/issues/8815) (1 comment):** Pin replacement skill install commands and trim deprecated workflow guidance in the `chatgpt-app-builder` skill docs. *Underlying need:* documentation currency as showcase examples evolve; deprecated paths with stale commands confuse contributors.

*Note: PR comment counts are unavailable in this dataset, so PR activity ranking reflects update recency rather than discussion volume.*

## 5. Bugs & Stability

Ranked by severity — notably, **every reported bug already has at least one open fix PR**:

1. **High — [#8816](https://redirect.github.com/CopilotKit/CopilotKit/issues/8816):** Integer JSON Schema properties become string parameters; integer arrays become an invalid `Parameter["type"]`. Affects type correctness of all schema-derived actions. **Fixes exist:** #8817, #8818 (both open, same-day).
2. **High — [#8794](https://redirect.github.com/CopilotKit/CopilotKit/pull/8794):** Race in `@copilotkit/core` — during `@ag-ui/client`'s `await onInitialize(...)` window, `isRunning` is set synchronously but runs aren't serialized, permitting overlapping/duplicate agent runs. **Fix PR open, updated today.**
3. **Medium-High — [#8811](https://redirect.github.com/CopilotKit/CopilotKit/pull/8811):** With `@ag-ui/langgraph` 0.0.46, a closed stream can trigger `RUN_FINISHED` before the final state arrives — silent loss of final agent state. **Fix: pin 0.0.49.**
4. **Medium — [#8607](https://redirect.github.com/CopilotKit/CopilotKit/pull/8607):** Python middleware's `_properties_from_carrier` fallback treats any `context`/`configurable` dict with top-level `actions`/`context` keys as a CopilotKit payload, misfiring when other middleware (ag-ui-langgraph ≥ 0.0.42) forwards config. **Fix open since 2026-11-30 — aging.**
5. **Low — [#8812](https://redirect.github.com/CopilotKit/CopilotKit/pull/8812):** Stale `.claude/docs/architecture.md` (v1/v2 layout, agent class, debug). **Fix PR open.**

No crashes or regressions reported today; issues are correctness/concurrency bugs, and response latency is same-day.

## 6. Feature Requests & Roadmap Signals

**User requests:** [#8820](https://redirect.github.com/CopilotKit/CopilotKit/issues/8820) (visual rating state in React v2) — small, well-scoped, with v1 precedent (#2545); a strong candidate for the next release. [#8815](https://redirect.github.com/CopilotKit/CopilotKit/issues/8815) is a docs-only fix likely resolved quickly.

**Maintainer-side direction signals:**
- [#8185](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185) — "2.0.0" WIP: a major version is in preparation, likely consolidating v1 deprecation (see the `v1-deprecated/` layout documented in #8812) and the docs re-architecture.
- [#8819](https://redirect.github.com/CopilotKit/CopilotKit/pull/8819) — Compose integration via the Intelligence runtime signals external-composer generative UI as a strategic direction.
- [#8810](https://redirect.github.com/CopilotKit/CopilotKit/pull/8810) — Hostable multi-tenant Slack/Teams channels: expansion beyond web chat.
- [#8683](https://redirect.github.com/CopilotKit/CopilotKit/pull/8683) / [#8388](https://redirect.github.com/CopilotKit/CopilotKit/pull/8388) — HITL flexibility and the Google A2UI partnership play.

**Prediction for next release:** the integer schema fix (#8817/#8818), the @​ag-ui/langgraph 0.0.49 bump (#8811), and the run-serialization fix (#8794) are small, targeted, and ready — likely near-term merges feeding into the 2.0.0 cycle.

## 7. User Feedback Summary

- **Typed tool parameters silently wrong** (goul4rt, #8816): developers building schema-derived actions hit invalid parameter types — a foundational correctness pain, though the fast community fix response indicates a healthy ecosystem.
- **React v2 feature parity** (Meekohi, #8820): v2 dropped a v1 nicety; users wiring custom rating handlers want UI feedback decoupled from the Learning pipeline.
- **Docs drift** (Dimooyoyo, #8815): deprecated skill instructions with stale install commands create contributor friction.
- **Production-scale reliability** (implicit in #8811, #8794, #8607): LangGraph stream termination, agent run races, and Python config collisions reflect real-backend usage pain rather than toy apps.
- **Auth patterns in demand** (devbymak, #7971): a ~7.5-week community PR for FastAPI/LangGraph auth integration closed today — sustained interest in authenticating users before agent interaction.

**Sentiment:** constructive and technical. No architectural complaints; dissatisfaction clusters around edge-case correctness and v2 parity. Satisfaction signals: same-day fix PRs on #8816 and rapid turnaround on #8813/#8814/#8808.

## 8. Backlog Watch

Items needing maintainer attention, by age:

- **[#8185](https://redirect.github.com/CopilotKit/CopilotKit/pull/8185) "2.0.0"** (open 2026-11-03, ~6 weeks): explicitly WIP, but the community would benefit from visibility into scope and timing.
- **[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) Python quickstart fix** (2026-11-10, ~5 weeks): missing `azure-identity` install and auth scope guidance directly affects onboarding — should be prioritized.
- **[#8388](https://redirect.github.com/CopilotKit/CopilotKit/pull/8388) A2UI playground** (2026-11-13, ~4.5 weeks): A2UI launch traffic to open.bot remains unconverted.
- **[#8456](https://redirect.github.com/CopilotKit/CopilotKit/pull/8456) / [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) / [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) docs stack** (2026-11-17/19, ~4 weeks): stacked and interdependent; #8483 is preview-only — risk of stack rot the longer it sits.
- **[#8607](https://redirect.github.com/CopilotKit/CopilotKit/pull/8607) sdk-python carrier fix** (2026-11-30, ~2.5 weeks): correctness fix aging without merge, interacting with ag-ui-langgraph ≥ 0.0.42 behavior.
- **[#8683](https://redirect.github.com/CopilotKit/CopilotKit/pull/8683) per-call `followUp`** (2026-12-07, ~9 days): implements long-requested #3206.

**Process note:** #7971 sat ~7.5 weeks before closure, while today's smaller PRs closed same-day — triage latency for larger community contributions is the recurring pattern to watch.

---

**Project health assessment:** Good. High throughput (24 items touched in 24h), same-day bug-to-fix-PR turnaround, and multiple external contributors. Risks: zero 👍 reactions and modest issue volume suggest engagement concentrated in a contributor core; the interdependent docs stack and the opaque 2.0.0 mega-PR are the main coordination risks heading into the next release cycle.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/linqinghao/agents-radar).*