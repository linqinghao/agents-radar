# Generative UI Ecosystem Digest 2026-12-07

> Issues: 29 | PRs: 72 | Projects covered: 4 | Generated: 2026-12-07 07:00 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## Cross-Ecosystem Comparison

# Generative UI Ecosystem Cross-Project Report — 2026-12-07

*Covering: a2ui, OpenUI (thesysdev), json-render (Vercel Labs), CopilotKit*

---

## 1. Ecosystem Overview

The generative UI space is in a high-velocity consolidation phase: all four major projects show substantial daily engineering throughput (21–38 active items each), yet **none shipped a release today** — three have release trains visibly queued or overdue. The center of gravity is shifting from "render model output as UI" toward **infrastructure-grade concerns**: MCP as a standardized transport, cross-framework and cross-platform parity, and state-consistency guarantees under streaming. Correctness work now dominates the bug backlog everywhere — atomic mutations, query deduplication, truncation signaling, thread restoration — signaling the category is moving from demos to production. Community structure diverges sharply: a2ui is community-driven with enterprise pressure, OpenUI and json-render are maintainer-driven, and CopilotKit has healthy inflow but a review-throughput bottleneck.

---

## 2. Activity Comparison

| Project | Issues (today) | PRs (today) | Release Status |
|---|---|---|---|
| **a2ui** | 16 active (15 open, 1 closed; ~10 in triage backlog) | 15 active (12 open, 3 closed) | No release; 0.x packages (`web_core` 0.17.0); v1.0 spec is the active center |
| **OpenUI** | 6 active (2 open, 4 closed; 3 spam closed) | 32 active (22 open, **10 merged** — highest merge count) | No release; Changesets version PR [#1818](https://redirect.github.com/thesysdev/openui/pull/1818) queued, publish imminent |
| **json-render** | 1 (closed — [#393](https://redirect.github.com/vercel-labs/json-render/issues/393), fixed after ~2 months) | 10 active (4 open, 6 merged) | No release; 6 merged PRs (incl. 4 new MCP subpaths + user-facing fix #525) await a version bump past 0.21.0 |
| **CopilotKit** | 6 open (3 new; 0 closed) | 15 open (2 new; **0 merged**) | No release; docs relaunch stack + queued fixes suggest one is being staged |

**Daily totals:** OpenUI 38 items > a2ui 31 > CopilotKit 21 > json-render 11. Merge throughput: OpenUI (10) > json-render (6) > a2ui (3) > CopilotKit (0).

---

## 3. Shared Feature Directions

| Direction | Projects | Specific Needs |
|---|---|---|
| **MCP as first-class transport** | a2ui, json-render, CopilotKit | Normative A2UI-over-MCP spec v1.0 (a2ui #4574); full MCP-Apps toolkit — tasks, elicitation (SEP-2322), events (SEP-3415), WebMCP (json-render #530–#536, #536); schema fidelity inside MCP hosts (json-render #393: `state`/`on`/`watch` stripped → inert UIs); optional MCP renderer packaging (CopilotKit #8115) |
| **Cross-framework / cross-platform parity** | All four | Thin view layers over one core runtime for vue/svelte/angular (OpenUI #1800–#1803; a Svelte user is blocked on lang-core 0.4, #1465); Angular/Svelte/Flutter catch-up fixes (CopilotKit #8681/#8685, #8636); multi-SDK consistency (a2ui Python/TS/Swift/Kotlin — cross-SDK bug #4628 drew coordinated twin PRs same-day); terminal as a new surface (json-render TUI) |
| **Streaming state correctness & diagnosable errors** | All four | Atomic `DataModel.set` (a2ui #4628, partial mutations); truncated-stream detection instead of silent UI truncation (a2ui #4619); query dedup integrity (OpenUI #1821, HIGH); thread restore showing placeholders not saved answers (CopilotKit #8075); RN Android streaming edge cases (CopilotKit #8110) |
| **HITL / elicitation & approval primitives** | a2ui, CopilotKit, json-render | Storyboard approval for generative video (a2ui Kling sample #4632); per-call `followUp` in `useHumanInTheLoop` (CopilotKit #8683); `elicitForm`/`confirmAction` signed request-state tokens (json-render #531) |
| **Lean dependencies / supply-chain hygiene** | a2ui, CopilotKit | Vulnerable `zod@^3` pin failing `pnpm audit` — blocking enterprise adoption for 25 days (a2ui #4192, P2); MCP SDKs pulled into every install regardless of use (CopilotKit #8115, most-commented issue) |
| **Agents as first-class operators** | a2ui, json-render | Agent skill files and agent-authored issues (a2ui #4613 was filed by an agent; json-render `skills/tui/SKILL.md`); eval-driven prompt/schema precision (a2ui #4609: ~19% model-output failure due to unencoded UAX #31 rule) |

---

## 4. Differentiation Analysis

| Project | Technical Approach | Primary Target User | Distinctive Bet |
|---|---|---|---|
| **a2ui** | Spec-first, protocol-level: normative Express format, JSON-Schema-compatible checks, parallel language SDKs | Enterprise adopters, spec implementers, power users porting existing JSON Schema forms | Protocol correctness and multi-language rigor; generative media (video) as flagship use case |
| **OpenUI** | Runtime unification: every framework port becomes a thin layer over `lang-core`'s renderer; component-registry allowlists | Frontend devs across React/Vue/Svelte/Angular + mobile (Kotlin/Compose, Swift) | "OpenUI Lang as a rendering contract" — already validated by third-party adoption (Nuxt UI GenUI, #1824); Cloud-centric monetization |
| **json-render** | Declarative JSON catalog → UI, aggressively extending MCP surface; new immediate-mode TUI package | MCP host users, CLI/terminal-native workflows, AI agents as operators | Terminal UI + agent ergonomics (structured JSON exit output, approval flows, skill files) |
| **CopilotKit** | Full application framework around the AG-UI protocol; HITL-centric; expanding to native runtimes (Go) and mobile | Product teams building production copilots (React-first, broadening) | End-to-end product completeness — docs relaunch, Flutter support, native runtimes |

**Key structural difference:** a2ui and json-render push *protocol/library* boundaries (spec text, MCP extensions, new surfaces), while OpenUI and CopilotKit push *platform/product* boundaries (runtime architecture parity, docs, cloud, runtimes). Notably, json-render is the only project expanding to a non-screen surface (terminal).

---

## 5. Community Momentum & Maturity

- **Broadest community participation: a2ui** — ~10 distinct authors, the only issue with substantive multi-party discussion (#4192, 6 comments, real enterprise stakes), and model community coordination (cross-SDK fix split across two contributors within hours of #4628). Weakness: human triage/review lagging intake (10+ untriaged items; PRs from Dec 2–3 unreviewed).
- **Highest engineering velocity: OpenUI** — 10 PRs merged today, a release train queued, and a spam wave absorbed with CI automation (#1835) rather than complaint. But engagement is contribution-driven with near-zero spectator reactions; nearly all momentum is core-team-driven.
- **Fastest community response: CopilotKit** — same-day issue→fix cycles (#8681→#8685) and polite, detailed, production-grade reports (Go runtime, RN streaming, cross-origin auth). The bottleneck is entirely review/merge throughput: 0 merges today, #7590 open 66 days, core fixes (#8075/#8076/#8110) aging ~39 days.
- **Thinnest community: json-render** — all of today's work (10 PRs, including a full TUI package) from a single contributor; a genuine bus-factor and review-capacity risk, despite the highest per-PR scope quality. #393 sat ~2 months before its fix.
- **Maturity ordering:** CopilotKit is the most product-mature (v2, docs relaunch, broadest framework matrix); OpenUI is architecturally consolidating at speed; a2ui is pre-1.0 and hardening spec correctness under enterprise load; json-render remains 0.x exploration with a strong MCP roadmap.

---

## 6. Trend Signals

1. **MCP is becoming the distribution channel for generative UI.** Three of four projects invested directly in MCP transport this week (spec, SEP extensions, host compatibility fixes). *For developers: MCP host compatibility and elicitation/task/event extension support are becoming table stakes — treat them as a distribution requirement, not an integration option.*
2. **Supply-chain compliance is now a hard adoption gate.** a2ui's unresolved zod advisory (25 days, P2, enterprise-blocked) and CopilotKit's dependency-bloat complaints show audits and install weight deciding procurement. *Reference value: dependency hygiene is a competitive feature.*
3. **Model-output validity is the new correctness frontier.** a2ui's eval showing ~19% failure from a rule that exists only in spec prose (#4609), plus agent-filed issues and agent skill files elsewhere, indicates teams are optimizing the LLM side of the contract, not just the renderer side. *Encode constraints in schemas and prompts, not documentation.*
4. **Streaming state consistency is the dominant bug class ecosystem-wide.** Atomicity, dedup, truncation signaling, and restore fidelity appear in all four backlogs. *For teams selecting a framework, audit these guarantees first — they define production reliability.*
5. **Framework lock-in refusal is structural.** Users across every project demand React-level parity in Vue/Svelte/Angular/Flutter/Swift/Kotlin, and OpenUI's thin-runtime-over-core architecture is the emerging structural answer. *Favor architectures where the core runtime is framework-agnostic.*
6. **Velocity ≠ shipping.** High activity everywhere, zero releases today, three release trains stalled on review bandwidth. *For decision-makers, track merge throughput and release cadence — not issue volume — as the leading indicator of project health.*

---

## Per-Project Reports

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui Project Digest — 2026-12-07

## 1. Today's Overview

Activity over the last 24 hours is high and community-driven: 31 items updated (16 issues, 15 PRs), with 15 issues open, 12 PRs in flight, and 3 PRs plus 1 issue closed. No new GitHub release was cut — packages remain on 0.x versions (e.g., `@a2ui/web_core` 0.17.0) while the v1.0 specification is the active center of gravity. Three threads dominated the day: the unresolved zod security advisory (GHSA-mrhx-c7xc-m3w5) that is blocking enterprise audit gates ([#4192](https://redirect.github.com/a2ui-project/a2ui/issues/4192)), a seven-issue deep review of the Express inference format from a power user ([#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619)–[#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627)), and a cross-SDK atomicity bug in `DataModel.set` that drew two coordinated fix PRs within hours ([#4628](https://redirect.github.com/a2ui-project/a2ui/issues/4628)). Contributor breadth is healthy (~10 distinct authors), the automated triage pipeline (`needs-triage` / `first-line-handled` labels) is keeping up with intake, but the human review queue for PRs opened Dec 2–3 is accumulating.

## 2. Project Progress

**Closed today (3 PRs, 1 issue):**
- [#4266](https://redirect.github.com/a2ui-project/a2ui/pull/4266) and [#4267](https://redirect.github.com/a2ui-project/a2ui/pull/4267) — both Kotlin PoCs (API skeleton mapped 1:1 to module blueprints; legacy Express upgrade at +19/−2 lines) were closed. Together with the earlier removal of the legacy v0.9 Kotlin SDK ([#4494](https://redirect.github.com/a2ui-project/a2ui/pull/4494)), this signals a consolidation of the Kotlin track around the standalone v1.0 Express module ([#4268](https://redirect.github.com/a2ui-project/a2ui/pull/4268), still open).
- [#4453](https://redirect.github.com/a2ui-project/a2ui/pull/4453) — fix for sample agents reading ADK SSE responses twice (partial events + final full event → duplicated text). Closed after sitting in review since Nov 30.
- [#4629](https://redirect.github.com/a2ui-project/a2ui/issues/4629) — "Support zod 4" closed with 0 comments, likely consolidated into the older stopgap request [#4192](https://redirect.github.com/a2ui-project/a2ui/issues/4192).

**Features advanced (open PRs updated today):**
- **Python macro pipeline** (jacobsimionato's 4-PR stack): [#4533](https://redirect.github.com/a2ui-project/a2ui/pull/4533) TransformerPipeline + macro-safe streaming (closes [#2865](https://redirect.github.com/a2ui-project/a2ui/issues/2865)), [#4534](https://redirect.github.com/a2ui-project/a2ui/pull/4534) hide base functions/compact prompts, [#4535](https://redirect.github.com/a2ui-project/a2ui/pull/4535) async macros in ADK toolset and A2A helpers, [#4551](https://redirect.github.com/a2ui-project/a2ui/pull/4551) optional `DefaultCatalogSimplifier` stage. A coherent server-side macro-expansion architecture for the Python agent SDK.
- [#4574](https://redirect.github.com/a2ui-project/a2ui/pull/4574) — normative **A2UI MCP extension spec v1.0**, formalizing the A2UI-over-MCP guide.
- [#4633](https://redirect.github.com/a2ui-project/a2ui/pull/4633) / [#4631](https://redirect.github.com/a2ui-project/a2ui/pull/4631) — Python and TypeScript fixes for the `DataModel.set` atomicity bug (same-day response to [#4628](https://redirect.github.com/a2ui-project/a2ui/issues/4628)).
- [#4635](https://redirect.github.com/a2ui-project/a2ui/pull/4635) — same-day fix for blueprint pin drift ([#4634](https://redirect.github.com/a2ui-project/a2ui/issues/4634)).
- [#4598](https://redirect.github.com/a2ui-project/a2ui/pull/4598) — web-core dynamic binding type exports (closes [#4571](https://redirect.github.com/a2ui-project/a2ui/issues/4571)); [#4569](https://redirect.github.com/a2ui-project/a2ui/pull/4569) — Swift static list validation perf; [#4575](https://redirect.github.com/a2ui-project/a2ui/pull/4575) — triage UI improvements.

## 3. Community Hot Topics

- **[#4192](https://redirect.github.com/a2ui-project/a2ui/issues/4192) — zod security advisory stopgap (6 comments, the only issue with real discussion).** An enterprise user (`@a2ui/react` / `@a2ui/web_core` in a shared company chat package) cannot clear `pnpm audit` because these packages pin `zod@^3.25.76` and the 3.x line has no fix for GHSA-mrhx-c7xc-m3w5 (unbounded array validation, fixed in zod 4.6.6). They propose depending on `zod ^4.6.6` with imports from `zod/v3` as a compatibility stopgap. Open since Nov 12, P2, unresolved after 25 days. Underlying need: **supply-chain compliance is now a hard gate for enterprise adoption**, not a nice-to-have.
- **mogera551's Express review wave** — seven detailed issues filed Dec 5 ([#4626](https://redirect.github.com/a2ui-project/a2ui/issues/4626), [#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627), [#4623](https://redirect.github.com/a2ui-project/a2ui/issues/4623), [#4622](https://redirect.github.com/a2ui-project/a2ui/issues/4622), [#4621](https://redirect.github.com/a2ui-project/a2ui/issues/4621), [#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620), [#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619)), all awaiting first maintainer response. The volume and precision (file/line references, spec cross-cites) indicate a production adopter stress-testing the Express streaming path.
- **Cross-SDK collaboration on [#4628](https://redirect.github.com/a2ui-project/a2ui/issues/4628)** — Aniurm took the Python fix ([#4633](https://redirect.github.com/a2ui-project/a2ui/pull/4633)) and hualu00 volunteered the TypeScript twin ([#4631](https://redirect.github.com/a2ui-project/a2ui/pull/4631)), explicitly splitting work per SDK. A model of healthy community coordination.
- **[#4609](https://redirect.github.com/a2ui-project/a2ui/issues/4609)** — eval finding that ~19% of LLM outputs fail validation on kebab-case component ids because the UAX #31 rule exists only in spec prose, not in `common_types.json` or the eval prompt.

## 4. Bugs & Stability

| Rank | Issue | Severity | Fix status |
|---|---|---|---|
| 1 | [#4628](https://redirect.github.com/a2ui-project/a2ui/issues/4628) — `DataModel.set` leaves partial mutations (created containers, `None` replacements, list padding) when a later segment fails (array index > 10000) | **High** (silent state corruption, Python + TS) | ✅ PRs open: [#4633](https://redirect.github.com/a2ui-project/a2ui/pull/4633) (Python), [#4631](https://redirect.github.com/a2ui-project/a2ui/pull/4631) (TS) |
| 2 | [#4609](https://redirect.github.com/a2ui-project/a2ui/issues/4609) — UAX #31 ComponentId rule missing from schema and eval prompt; ~19% model-output failure rate | **High** (degrades agent success rate at scale) | ❌ No fix PR |
| 3 | [#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619) — `parseResponse` silently accepts truncated Express blocks (stream/Direct JSON raise `PARSE_ERROR` for the same input) | Medium (inconsistent error semantics, invisible UI truncation) | ❌ No fix PR |
| 4 | [#4613](https://redirect.github.com/a2ui-project/a2ui/issues/4613) — `ChoicePicker` in a `Row` takes full row width and squeezes siblings (`@a2ui/lit` 0.17.0) | Medium (layout regression, found dogfooding) | ❌ No fix PR |
| 5 | [#4607](https://redirect.github.com/a2ui-project/a2ui/issues/4607) — `email` check rejects valid addresses like `o'brien@example.com` | Medium (validation correctness) | ❌ No fix PR |
| 6 | [#4606](https://redirect.github.com/a2ui-project/a2ui/issues/4606) — `length` check counts UTF-16 code units, diverging from JSON Schema's code-point semantics (emoji/CJK count as 2) | Medium (interop with JSON Schema forms) | ❌ No fix PR |
| 7 | [#4634](https://redirect.github.com/a2ui-project/a2ui/issues/4634) — blueprint pins one commit behind, compliance script fails | Low (docs/metadata) | ✅ [#4635](https://redirect.github.com/a2ui-project/a2ui/pull/4635) same day |

**Security-adjacent:** [#4192](https://redirect.github.com/a2ui-project/a2ui/issues/4192) tracks the known-vulnerable zod 3.x dependency in `@a2ui/web_core` 0.15.0–0.17.0 and `@a2ui/react` 0.17.0; no patched release exists yet.

## 5. Feature Requests & Roadmap Signals

- **zod 4 migration** ([#4192](https://redirect.github.com/a2ui-project/a2ui/issues/4192), P2): the only P2-labeled request, actively discussed, with the duplicate [#4629](https://redirect.github.com/a2ui-project/a2ui/issues/4629) now closed. **Prediction: the next package release bumps to `zod ^4.6.6` with `zod/v3` imports** — it is the single highest-leverage unblock for enterprise users.
- **MCP transport + generative media:** the MCP extension spec ([#4574](https://redirect.github.com/a2ui-project/a2ui/pull/4574)) plus [#4632](https://redirect.github.com/a2ui-project/a2ui/issues/4632) (Kling AI storyboard approval & async media-task sample) point to **MCP as a first-class transport** and generative video as a flagship use case. Expect the Kling sample to land shortly after the spec merges.
- **Express robustness batch** ([#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619)–[#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627)): prompt-rule additions (statement order, surface-update semantics, Direct JSON shape guidance) and small API refinements (selectable error codes, truncation signal, RendererState rebuild for late joiners). Likely next-minor material — most are prompt/spec text changes plus narrow API additions.
- **Python macros** ([#4533](https://redirect.github.com/a2ui-project/a2ui/pull/4533) stack): TransformerPipeline, catalog simplification, and prompt compaction look set to define the next Python agent SDK version.
- **Kotlin Express** ([#4268](https://redirect.github.com/a2ui-project/a2ui/pull/4268)): with both PoCs closed, this is the surviving track and needs a merge decision.

## 6. User Feedback Summary

- **Enterprise friction (security):** the Coolblue-affiliated reporter on [#4192](https://redirect.github.com/a2ui-project/a2ui/issues/4192) is blocked by audit gates — dependency hygiene is the top adoption pain point, and frustration is visible in a 25-day-old P2 with 6 comments and no resolution.
- **Production streaming users:** mogera551's reports describe real symptoms — a surface shows nothing until `root` is defined, a max_tokens cutoff renders silently truncated UI, every renderer failure collapses into `EXECUTION_ERROR`. The user clearly values Express but needs deterministic streaming and diagnosable errors.
- **Dogfooding:** [#4613](https://redirect.github.com/a2ui-project/a2ui/issues/4613) was *filed by an agent* from an internal chat UI built on `@a2ui/lit` + web_core, and [#4609](https://redirect.github.com/a2ui-project/a2ui/issues/4609) shows the team measuring model failure rates — strong signals of internal investment, with eval data surfacing spec-encoding gaps.
- **Schema-porting users:** jwcarman's issues ([#4606](https://redirect.github.com/a2ui-project/a2ui/issues/4606), [#4607](https://redirect.github.com/a2ui-project/a2ui/issues/4607)) reflect users bringing existing JSON Schema form definitions and real-world inputs into A2UI checks and expecting JSON-Semantic-Schema-compatible behavior.
- Overall tone is positive — "thanks for all the work on A2UI," "generative video is one of the highest-value cases for A2UI over plain chat" — with dissatisfaction concentrated on v1.0 edge cases, prompt precision, and dependency compliance.

## 7. Backlog Watch

- **[#4192](https://redirect.github.com/a2ui-project/a2ui/issues/4192) (open 25 days, P2, security-sensitive, 6 comments)** — the highest-priority item needing a maintainer decision; every day without a plan costs enterprise adopters.
- **[#4268](https://redirect.github.com/a2ui-project/a2ui/pull/4268) (open 20 days)** — large Kotlin feature; today's PoC closures make a review/merge call urgent.
- **Macro stack [#4533](https://redirect.github.com/a2ui-project/a2ui/pull/4533) / [#4534](https://redirect.github.com/a2ui-project/a2ui/pull/4534) / [#4535](https://redirect.github.com/a2ui-project/a2ui/pull/4535) / [#4551](https://redirect.github.com/a2ui-project/a2ui/pull/4551) (open 5 days)** — interdependent, needs sequential review to unblock.
- **[#4574](https://redirect.github.com/a2ui-project/a2ui/pull/4574) (MCP spec, 4 days)** and **[#4575](https://redirect.github.com/a2ui-project/a2ui/pull/4575) (triage UI, 4 days)** — awaiting review bandwidth.
- **Triage queue buildup:** 10+ issues from Dec 4–6 still carry `needs-triage` ([#4606](https://redirect.github.com/a2ui-project/a2ui/issues/4606), [#4607](https://redirect.github.com/a2ui-project/a2ui/issues/4607), [#4613](https://redirect.github.com/a2ui-project/a2ui/issues/4613), [#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619)–[#4628](https://redirect.github.com/a2ui-project/a2ui/issues/4628)); the first-line bot responds, but human triage is lagging behind inbound volume.
- **[#4571](https://redirect.github.com/a2ui-project/a2ui/issues/4571)** (binding type exports) — small unblock for framework adapters, fix [#4598](https://redirect.github.com/a2ui-project/a2ui/pull/4598) ready and waiting since Dec 4; a quick merge win.

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI Project Digest — 2026-12-07

---

## 1. Today's Overview

OpenUI shows **high, maintainer-driven velocity** today: 32 PR updates (22 open, 10 merged/closed) against only 6 issue updates (2 open, 4 closed), with no release published. The dominant workstream is a large stacked-PR effort to rebuild the **vue/svelte/angular framework ports as thin view layers over `@openuidev/lang-core`'s renderer runtime**, reaching full feature parity with react-lang (`$state`, queries, mutations), plus parallel expansion into mobile (Kotlin/Compose, Swift CI). A Changesets version PR ([#1818](https://redirect.github.com/thesysdev/openui/pull/1818)) is open and pending merge, signaling a release is queued. Notably, the tracker absorbed a small spam wave (3 invalid issues from a single account, all closed), which the community countered with CI automation ([#1835](https://redirect.github.com/thesysdev/openui/pull/1835)). Overall health is strong on engineering cadence, though visible community reactions (👍) remain near zero, indicating engagement is contribution-driven rather than spectator-driven.

---

## 2. Releases

No new releases today. However, the bot-opened version PR [#1818](https://redirect.github.com/thesysdev/openui/pull/1818) (Changesets) is awaiting merge — an npm publish is imminent, likely bundling recent lang-core fixes and template/example refreshes ([#1819](https://redirect.github.com/thesysdev/openui/pull/1819)).

---

## 3. Project Progress

**Merged/closed today (from visible data):**
- [#1839](https://redirect.github.com/thesysdev/openui/pull/1839) — docs: one standard button in three styles + one-shot page polish (same-day close; follow-up [#1848](https://redirect.github.com/thesysdev/openui/pull/1848) continues the work).
- [#1694](https://redirect.github.com/thesysdev/openui/pull/1694) — site: unified CTA button replacing per-section one-off styles.
- [#1696](https://redirect.github.com/thesysdev/openui/pull/1696) — site: Sales AI agent demo + OpenDashboards cards on `/dashboards`.
- [#891](https://redirect.github.com/thesysdev/openui/pull/891) — home: widened four-lane stack diagram rails (open since July, finally closed).
- [#1855](https://redirect.github.com/thesysdev/openui/pull/1855) — "Rename SECURITY.md to Deactivate licence" closed, consistent with the auto-close policy for outside PRs without a linked issue.
- Issue [#1824](https://redirect.github.com/thesysdev/openui/issues/1824) closed — Nuxt UI GenUI adoption listing.

**Active (open) advancing:**
- **Runtime unification stack:** [#1802](https://redirect.github.com/thesysdev/openui/pull/1802) (vue-lang) and [#1803](https://redirect.github.com/thesysdev/openui/pull/1803) (angular-lang) rebuild on lang-core's renderer runtime, stacked on the base PR; example refreshes [#1852](https://redirect.github.com/thesysdev/openui/pull/1852) (Svelte), [#1853](https://redirect.github.com/thesysdev/openui/pull/1853) (Vue), [#1854](https://redirect.github.com/thesysdev/openui/pull/1854) (Angular) bring TanStack AI chat + OpenUI Cloud backends (`THESYS_API_KEY`, `google/gemini-3.6-flash-free`, Chat Completions SSE).
- **Mobile:** [#1825](https://redirect.github.com/thesysdev/openui/pull/1825) adds `intelligent-ui-kotlin` for Jetpack Compose (stacked on #1799 kotlin-lang); [#1851](https://redirect.github.com/thesysdev/openui/pull/1851) scopes Swift CI to Swift-only changes.
- **Correctness/perf fixes:** [#1850](https://redirect.github.com/thesysdev/openui/pull/1850), [#1846](https://redirect.github.com/thesysdev/openui/pull/1846), [#1842](https://redirect.github.com/thesysdev/openui/pull/1842).
- **Docs:** [#1848](https://redirect.github.com/thesysdev/openui/pull/1848) rebuilds the Observability page (Sessions, Annotations, Traces, Fixes).

---

## 4. Community Hot Topics

Engagement metrics are modest (all items show 👍 0; comment counts sparse), so today's "heat" is concentrated in maintainer engineering rather than discussion:

- **Issue [#1824](https://redirect.github.com/thesysdev/openui/issues/1824)** (2 comments — most-discussed issue) — a request to list **Nuxt UI GenUI** in `ADOPTERS.md`. Underlying need: third-party frameworks are now treating **OpenUI Lang as a rendering contract** (streaming model output → `@openuidev/vue-lang` → allowlisted component registries), and adopters want visibility/recognition. This is a strong ecosystem-standardization signal.
- **Issue [#1821](https://redirect.github.com/thesysdev/openui/issues/1821)** (1 comment) — an actively-debugged correctness bug in query deduplication (see below).
- **The [#1800](https://redirect.github.com/thesysdev/openui/pull/1800)–#1803 PR stack** is the implicit hot topic: framework parity for non-React users is clearly the top priority.
- **Repo hygiene:** [#1835](https://redirect.github.com/thesysdev/openui/pull/1835) auto-labels and closes empty/templated-untouched issues as `invalid` — a direct response to today's spam flood.

---

## 5. Bugs & Stability

Ranked by severity:

1. **HIGH — [#1821](https://redirect.github.com/thesysdev/openui/issues/1821) (OPEN, no fix PR visible):** Query-manager drops a shared response when its initiating statement disappears — two identical QueryNodes (same tool/args/deps) dedupe onto a pending promise; losing the initiator loses the shared result. Detailed repro on lang-core 1.2.1, Node 24.6.0/macOS. Data-integrity risk for concurrent tool-call flows.
2. **MEDIUM-HIGH — fixed by [#1846](https://redirect.github.com/thesysdev/openui/pull/1846) (OPEN):** Passing a new `initialState` to a mounted renderer emits `onStateUpdate` with a *mixed snapshot* (new form values + old `$` bindings). The store is correct; the callback payload is not — apps that persist it save state that never existed.
3. **MEDIUM — fixed by [#1850](https://redirect.github.com/thesysdev/openui/pull/1850) (OPEN):** `jsonToOpenUI` serializer writes unsafe object keys verbatim; `{"first-name": "Ada"}` serializes to `{first-name: ...}` and corrupts on re-parse (parsed as subtraction or key loss).
4. **MEDIUM (performance regression) — fixed by [#1842](https://redirect.github.com/thesysdev/openui/pull/1842) (OPEN):** svelte-lang runs an error-clearing effect in *every element* on every store write; typing degrades as replies grow.
5. **Chronic — [#414] via [#594](https://redirect.github.com/thesysdev/openui/pull/594):** reasoning/`REASONING_*` events from AG-UI protocol are dropped, so chain-of-thought never reaches the UI. Fix PR has been open since June.

Invalid/spam issues [#1834](https://redirect.github.com/thesysdev/openui/issues/1834), [#1836](https://redirect.github.com/thesysdev/openui/issues/1836), [#1837](https://redirect.github.com/thesysdev/openui/issues/1837) were closed; mitigation in [#1835](https://redirect.github.com/thesysdev/openui/pull/1835).

---

## 6. Feature Requests & Roadmap Signals

- **[#1465](https://redirect.github.com/thesysdev/openui/issues/1465)** — svelte-lang migration to lang-core 1.0 (user volunteered the PR). Largely being fulfilled by the core team's #1801/#1852 (svelte-lang 1.3); **likely to land in the near term.**
- **[#594](https://redirect.github.com/thesysdev/openui/pull/594)** — streaming reasoning content: still active/updated today after 6 months; a candidate for an upcoming release if review completes.
- **Next version prediction:** with [#1818](https://redirect.github.com/thesysdev/openui/pull/1818) queued, the imminent release most plausibly ships lang-core fixes (#1846, #1850 if merged) and refreshed templates/examples ([#1819](https://redirect.github.com/thesysdev/openui/pull/1819)); vue/svelte/angular-lang 1.3 packages follow once the #1800 stack merges.
- **Strategic direction signals:** (a) runtime unification — every port becomes a thin layer over one core runtime; (b) mobile expansion — Kotlin Compose ([#1825](https://redirect.github.com/thesysdev/openui/pull/1825)) and Swift ([#1851](https://redirect.github.com/thesysdev/openui/pull/1851)); (c) Cloud-centric examples (OpenUI Cloud + prompt blocks as the default backend); (d) automated repo hygiene ([#1835](https://redirect.github.com/thesysdev/openui/pull/1835)).

---

## 7. User Feedback Summary

- **Positive:** Third-party adoption is compounding — Nuxt UI GenUI ([#1824](https://redirect.github.com/thesysdev/openui/issues/1824)) builds production tooling on `@openuidev/vue-lang`, validating the "OpenUI Lang as contract" strategy. Multiple users are willing to contribute code, not just file tickets.
- **Pain point — framework lag:** A Svelte 5 user ([#1465](https://redirect.github.com/thesysdev/openui/issues/1465)) is blocked on lang-core 0.4 in svelte-lang, needing 1.0 runtime features (forms) — static rendering works, interactive features don't. This directly validates the current parity push.
- **Pain point — transparency:** Reasoning output never reaching the UI ([#594](https://redirect.github.com/thesysdev/openui/pull/594)/#414) matters to users building agent interfaces who need visible chain-of-thought.
- **Pain point — tracker noise:** Spam issues degrade signal quality; community response was automation rather than complaint — a healthy sign.
- **Net sentiment:** constructive and engaged; dissatisfaction is specific and actionable rather than systemic.

---

## 8. Backlog Watch

- **[#594](https://redirect.github.com/thesysdev/openui/pull/594)** (open since 2026-06-03): streaming reasoning content — 6 months unmerged, still updated today. Needs a maintainer review/merge decision.
- **[#1465](https://redirect.github.com/thesysdev/openui/issues/1465)** (open since 2026-10-23, **0 comments**): the volunteer PR offer has received no official response; should be linked to #1801/#1852 and closed if superseded.
- **[#1821](https://redirect.github.com/thesysdev/openui/issues/1821)**: open bug with a quality repro but no linked fix PR — the top correctness item awaiting triage.
- **[#1818](https://redirect.github.com/thesysdev/openui/pull/1818)**: the release train is held pending merge; several fix PRs (#1846, #1850) would benefit from landing before it.
- **The #1800–#1803 stack**: large retargeting migration PRs — watch for merge order, as several downstream PRs (#1842, #1852–#1854) are blocked behind them.

---

*Coverage note: PR data reflects the top 20 items by comment count of 32 total; 5 of the 10 merged/closed PRs are itemized above. All reaction counts (👍) in today's data are 0.*

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render Project Digest — 2026-12-07

## 1. Today's Overview

json-render is in a high-velocity engineering phase: 10 PRs updated in the last 24 hours (6 merged/closed, 4 open) against minimal issue traffic (1 issue, closed). Work is concentrated in two coordinated pushes — a brand-new `@json-render/tui` terminal UI package (open PRs [#533](https://redirect.github.com/vercel-labs/json-render/pull/533), [#526](https://redirect.github.com/vercel-labs/json-render/pull/526), [#528](https://redirect.github.com/vercel-labs/json-render/pull/528), [#527](https://redirect.github.com/vercel-labs/json-render/pull/527)) and a merged suite of agnostic MCP extension subpaths for `@json-render/mcp` ([#530](https://redirect.github.com/vercel-labs/json-render/pull/530), [#531](https://redirect.github.com/vercel-labs/json-render/pull/531), [#532](https://redirect.github.com/vercel-labs/json-render/pull/532), [#536](https://redirect.github.com/vercel-labs/json-render/pull/536)). No releases were published, so the merged MCP work awaits a version bump. Notably, all PRs come from a single contributor (lahfir) — strong momentum, but a bus-factor/review-capacity concern.

## 2. Releases

No new releases in this window. The last user-referenced version is `@json-render/mcp` 0.21.0 (per [#393](https://redirect.github.com/vercel-labs/json-render/issues/393)); the [#525](https://redirect.github.com/vercel-labs/json-render/pull/525) fix and the four new MCP subpaths presumably ship in the next release.

## 3. Project Progress

**Merged/closed in this window:**
- **[#525](https://redirect.github.com/vercel-labs/json-render/pull/525)** — `createMcpApp` now builds its tool input schema from the catalog spec (preserving `state`/`on`/`watch`), rejects unknown props, returns validation failures with `isError: true`, and shortens the default tool description so the catalog isn't truncated by hosts. **Closes the 2-month-old [#393](https://redirect.github.com/vercel-labs/json-render/issues/393).**
- **[#536](https://redirect.github.com/vercel-labs/json-render/pull/536)** — new agnostic `@json-render/mcp/webmcp` subpath: browser-side helpers (`isWebMcpSupported`, `getModelContext`, `defineWebMcpTool`, `registerWebMcpTool(s)`) for registering client tools on `document.modelContext`, with Zod schema conversion.
- **[#532](https://redirect.github.com/vercel-labs/json-render/pull/532)** — new `@json-render/mcp/events` subpath implementing SEP-3415: `createEventHub`, `registerEventsExtension`, `events/list`, cursor-indexed `events/poll`, and push streams for server-side event subscription.
- **[#531](https://redirect.github.com/vercel-labs/json-render/pull/531)** — new `@json-render/mcp/elicitation` subpath: form-mode and URL-mode MCP Elicitation, client capability checks (`resolveClientElicitationSupport`), and signed SEP-2322 MRTR `requestState` tokens (`elicitForm`, `confirmAction`, `elicitUrl`).
- **[#530](https://redirect.github.com/vercel-labs/json-render/pull/530)** — new `@json-render/mcp/tasks` subpath: `createTaskStore`, `registerTaskTool` for long-running operations with cooperative cancellation and mid-flight `input_required` pauses.
- **[#524](https://redirect.github.com/vercel-labs/json-render/pull/524)** — fixed CI flakes: order-dependent StateStore adapter tests and a port race in docs route tests.

**Open (TUI package build-out):**
- **[#533](https://redirect.github.com/vercel-labs/json-render/pull/533)** — foundation: `@json-render/tui` spec schema (`state`, `on`, `visible`, `repeat`, `watch`), 16-component catalog, `./server` subpath, and an explicit session state machine for the JSONL protocol.
- **[#526](https://redirect.github.com/vercel-labs/json-render/pull/526)** — immediate-mode layout engine, focusable `Button` primitive, all 16 widget renderers, modal isolation with focus restoration, and `runTui`/`createTestTui` (headless runtime).
- **[#528](https://redirect.github.com/vercel-labs/json-render/pull/528)** — docs: package README, `skills/tui/SKILL.md` agent skill, `/docs/api/tui`, navigation, and docs baseline updates.
- **[#527](https://redirect.github.com/vercel-labs/json-render/pull/527)** — runnable `examples/tui-agent` CLI: live patch streaming, interactive modals, inline layout, cross-process MCP control, `--stream`/`--inline` flags, and structured JSON exit output.

## 4. Community Hot Topics

- **[#393](https://redirect.github.com/vercel-labs/json-render/issues/393) (closed)** — the only issue in today's data, and a substantive one: user **shteynu** reported (2026-10-10) that `createMcpApp`'s input schema strips `state`/`on`/`watch` and its tool description buries the catalog past host truncation, causing generated UIs to arrive "empty or inert" in MCP Apps hosts. Underlying need: **reliable schema-driven UI generation when the client is an MCP host** — the project's core value proposition. Fixed via [#525](https://redirect.github.com/vercel-labs/json-render/pull/525) and closed 2026-12-06.
- Most recently updated PRs (2026-12-07) are [#527](https://redirect.github.com/vercel-labs/json-render/pull/527) and [#528](https://redirect.github.com/vercel-labs/json-render/pull/528), both in the TUI series; comment data is unavailable and all items show 0 reactions — external discussion is sparse relative to engineering throughput, suggesting coordination happens off-GitHub or reviews are pending.

## 5. Bugs & Stability

1. **High severity (fixed):** [#393](https://redirect.github.com/vercel-labs/json-render/issues/393) — `createMcpApp` stripped `state`/`on`/`watch` on flat-tree catalogs, allowed unknown props, silently swallowed validation errors, and produced over-long tool descriptions truncated by MCP hosts → non-functional generated UIs. Fix merged in [#525](https://redirect.github.com/vercel-labs/json-render/pull/525); issue closed.
2. **Low severity (fixed):** [#524](https://redirect.github.com/vercel-labs/json-render/pull/524) — CI-only: order-dependent StateStore adapter tests and a docs-route port race causing test flakes.

No open bugs, crashes, or regressions as of 2026-12-07.

## 6. Feature Requests & Roadmap Signals

- **Terminal UI is the clear next frontier:** the four-PR stack (#533 → #526 → #528 → #527) targets a new `@json-render/tui` package built on Vercel Labs `tui`, with an immediate-mode layout, 16 widgets, a JSONL session state machine, headless testing (`createTestTui`), and even a dedicated **agent skill** file. An initial `@json-render/tui` 0.x release is likely once the stack merges.
- **`@json-render/mcp` is becoming a full MCP-Apps toolkit:** merged agnostic subpaths for Tasks (long-running ops), Elicitation (SEP-2322), Events (SEP-3415), and WebMCP imply the next `@json-render/mcp` release will bundle these plus the #525 fix.
- **Agent ergonomics focus:** the tui-agent example with approval flows, diff pickers, and structured JSON exit output signals the project is optimizing for AI agents as primary consumers/operators of generated UIs.

## 7. User Feedback Summary

- **Pain point (now resolved):** real users driving UIs through MCP Apps hosts got empty/inert results due to schema stripping in `createMcpApp` ([#393](https://redirect.github.com/vercel-labs/json-render/issues/393)) — a break in the core schema→UI pipeline. The ~2-month resolution time (2026-10-10 → 2026-12-06) suggests slower triage on MCP issues.
- **Adoption signal:** the issue references host-specific truncation behavior, confirming users are running json-render inside real MCP Apps hosts in production-like setups.
- **Examples gap:** PR #527 explicitly cites the absence of a runnable CLI demonstrating streaming, modals, and MCP control — a recurring pattern where docs/examples lag the feature surface.
- **Overall:** engineering output is strong and well-scoped, but today's items show near-zero external comments/reactions — community engagement is currently thin relative to velocity.

## 8. Backlog Watch

- **Open TUI PR stack** ([#533](https://redirect.github.com/vercel-labs/json-render/pull/533), [#526](https://redirect.github.com/vercel-labs/json-render/pull/526), [#528](https://redirect.github.com/vercel-labs/json-render/pull/528), [#527](https://redirect.github.com/vercel-labs/json-render/pull/527)): a large, interdependent chain (schema → layout/renderers → docs → example) all awaiting review. With all of today's work from a single contributor, maintainer review capacity is the main gate to the TUI release.
- **Release overdue:** 6 merged PRs including a user-facing bug fix and 4 new MCP subpaths with no version bump — watch for the next `@json-render/mcp` release to validate the changes land for users still on 0.21.0.
- **Issue triage:** #393 sat ~2 months before a fix; a sweep of older open MCP issues (none visible in today's window) would reduce repeat pain for MCP Apps users.

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit Project Digest — 2026-12-07

*Repository: [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit)*

---

## 1. Today's Overview

CopilotKit shows a **steady, community-driven inflow but zero merge/release activity today**: 6 open issues and 15 open PRs were active in the last 24 hours, with 0 closed issues, 0 merged PRs, and 0 new releases. Inflow remains healthy — 3 new issues (#8681, #8682, #8684) and 2 new PRs (#8683, #8685) were filed today, and notably a same-day fix PR (#8685) appeared for a same-day bug report (#8681). The open PR pipeline skews heavily toward documentation (a 7-PR docs stack from a core maintainer) plus a cluster of long-running core/runtime fixes from external contributors awaiting review. Overall project health signals are positive: diverse contributors, polite and detailed issue reports, and fast community response times — though the review/merge bottleneck and the absence of any tracked releases are the main watch items.

---

## 2. Releases

No new releases today, and no recent releases are recorded in the provided data. Release cadence cannot be assessed from this snapshot.

---

## 3. Project Progress

**No PRs were merged and no issues were closed in the last 24 hours.** However, active development continued in the open pipeline:

- **Same-day issue→fix cycle:** [#8685](https://redirect.github.com/CopilotKit/CopilotKit/pull/8685) (Angular drag-drop fix, filed today) directly addresses [#8681](https://redirect.github.com/CopilotKit/CopilotKit/issues/8681) (filed today) — extending the React/Vue `carriesFiles(dataTransfer)` guard from #8473 to Angular.
- **Fast follow-up fix:** [#8679](https://redirect.github.com/CopilotKit/CopilotKit/pull/8679) addresses yesterday's [#8674](https://redirect.github.com/CopilotKit/CopilotKit/issues/8674), keeping answer text visible before rendered tool-call cards in v2 turn display.
- **New feature PR:** [#8683](https://redirect.github.com/CopilotKit/CopilotKit/pull/8683) adds a per-call `followUp` override in `respond()` for `useHumanInTheLoop` (refs #3206).
- **Docs stack advancing:** tylerslaton's 7-PR documentation overhaul ([#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432), [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483), [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486), [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)) continued receiving updates, alongside [#8680](https://redirect.github.com/CopilotKit/CopilotKit/pull/8680) (AG-UI pin validation in CI) and [#8636](https://redirect.github.com/CopilotKit/CopilotKit/pull/8636) (Flutter quickstart).
- **Long-running core fixes still pending:** [#8075](https://redirect.github.com/CopilotKit/CopilotKit/pull/8075) (canonical tool results over placeholders), [#8076](https://redirect.github.com/CopilotKit/CopilotKit/pull/8076) (identity-based dedupe), [#8110](https://redirect.github.com/CopilotKit/CopilotKit/pull/8110) (React Native Android streaming), and [#7887](https://redirect.github.com/CopilotKit/CopilotKit/pull/7887) (chat mentions) all saw updates.

---

## 4. Community Hot Topics

**Most-discussed issues:**

1. [#8115 — Make `@copilotkit/mcp-apps-renderer` an optional peer dependency](https://redirect.github.com/CopilotKit/CopilotKit/issues/8115) (3 comments, open since Oct 30)
   Pulls `@modelcontextprotocol/ext-apps` + `@modelcontextprotocol/sdk` into every React/Vue/Angular install even when MCP Apps are unused. *Underlying need: leaner install trees and modular packaging for apps that don't use every CopilotKit subsystem.*
2. [#7590 — `emit_tool_calls` whitelisting silently ignored on the v2 path](https://redirect.github.com/CopilotKit/CopilotKit/issues/7590) (3 comments, open since Oct 2, `good first issue`)
   The `str | List[str]` form is documented but non-functional on AG-UI. *Underlying need: API contract honesty across the v1→v2 transition; silent no-ops erode trust.*
3. [#8682 — Go runtime never sends `Access-Control-Allow-Credentials`](https://redirect.github.com/CopilotKit/CopilotKit/issues/8682) (2 comments, filed today)
   Cross-origin `credentials="include"` breaks against the Go runtime. *Underlying need: feature parity across the native runtimes (#6967) — users are adopting them immediately and hitting gaps.*
4. [#8674 — v2 turn display folds answer text before rendered cards](https://redirect.github.com/CopilotKit/CopilotKit/issues/8674) (2 comments)
   Human-in-the-loop cards/drafts being miscounted as "work". *Underlying need: correct rendering semantics as custom tool renderers become central to HITL flows.*

**PR discussion centers** on the docs stack — search ranking ([#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)), per-framework quickstarts ([#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)) — and the preview PR [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) (explicitly "do not merge").

---

## 5. Bugs & Stability

Ranked by severity:

| Rank | Issue | Severity | Description | Fix status |
|---|---|---|---|---|
| 1 | [#8682](https://redirect.github.com/CopilotKit/CopilotKit/issues/8682) | **High** | Go runtime omits `Access-Control-Allow-Credentials`; cross-origin authenticated requests fail entirely — a production-blocking auth/CORS break | ⚠️ No fix PR visible yet |
| 2 | [#8674](https://redirect.github.com/CopilotKit/CopilotKit/issues/8674) | Medium | v2 chat folds away answer text preceding rendered tool cards (question card, draft), making replies appear lost | ✅ Fix PR open: [#8679](https://redirect.github.com/CopilotKit/CopilotKit/pull/8679) |
| 3 | [#8681](https://redirect.github.com/CopilotKit/CopilotKit/issues/8681) | Medium | Angular/Svelte chat opens the drop overlay and swallows plain text drags (React/Vue already fixed in #8473) | ✅ Fix PR open: [#8685](https://redirect.github.com/CopilotKit/CopilotKit/pull/8685) |
| 4 | [#7590](https://redirect.github.com/CopilotKit/CopilotKit/issues/7590) | Medium (correctness) | Documented tool-call whitelisting silently ignored on the AG-UI path | ❌ No fix PR; tagged `good first issue` |
| 5 | [#8684](https://redirect.github.com/CopilotKit/CopilotKit/issues/8684) | Low | React Native/Flutter docs sidebars link to browser-only pages (WebMCP, Inspector) | ❌ No fix PR yet |

Stability themes: **cross-runtime parity** (Go runtime CORS) and **cross-framework parity** (Angular/Svelte lag React/Vue). Related open stability PRs not yet merged: [#8110](https://redirect.github.com/CopilotKit/CopilotKit/pull/8110) (Android XHR streaming failure on `readyState 4`-only responses), [#8075](https://redirect.github.com/CopilotKit/CopilotKit/pull/8075) (thread-restore showing "Forwarded to client" placeholders instead of saved answers), [#8076](https://redirect.github.com/CopilotKit/CopilotKit/pull/8076) (message dedupe by identity).

---

## 6. Feature Requests & Roadmap Signals

- **Human-in-the-loop flexibility:** [#8683](https://redirect.github.com/CopilotKit/CopilotKit/pull/8683) — per-call `followUp` override in `respond()` (long-requested #3206). Strong candidate for the next release since it's a small, well-scoped core+react-core change.
- **Composer mentions:** [#7887](https://redirect.github.com/CopilotKit/CopilotKit/pull/7887) — opt-in `mentionItems` API with model-readable AG-UI text parts. Mature (48 days of iteration).
- **Multi-framework expansion:** [#8636](https://redirect.github.com/CopilotKit/CopilotKit/pull/8636) (Flutter quickstart) plus Angular/Svelte fixes signal a deliberate push beyond React — Flutter looks like the newest officially supported target.
- **Leaner packaging:** [#8115](https://redirect.github.com/CopilotKit/CopilotKit/issues/8115) — optional peer dependency for the MCP apps renderer; predictable next-step given recurring dependency-bloat complaints.
- **Docs overhaul:** the 7-PR stack + AG-UI pin CI validation ([#8680](https://redirect.github.com/CopilotKit/CopilotKit/pull/8680)) suggests a major documentation re-launch is imminent, likely alongside the next release.

---

## 7. User Feedback Summary

**Pain points:**
- **Dependency weight:** every install pulls MCP packages even when unused (#8115) — the most-commented open issue.
- **Framework inequality:** Angular and Svelte users repeatedly receive fixes after React/Vue (drag-drop #8681 follows #8473; docs picker previously missing Angular pages).
- **v2 API trust:** documented-but-silent behavior differences (#7590) and v2 turn-display regressions (#8674) frustrate users migrating from v1.
- **Native runtime gaps:** early adopters of the Go runtime hit a hard CORS wall (#8682); React Native/Android streaming has edge-case failures ([#8110](https://redirect.github.com/CopilotKit/CopilotKit/pull/8110)).
- **Thread restoration glitches:** restored conversations show placeholder tool results (#8034/#8075).

**Positive signals:** reporters are engaged and appreciative (e.g., #8682 thanks the team for the native runtimes before reporting the bug); community members proactively file fixes for each other's bugs within hours; use cases span HITL question cards, drafts, cross-origin deployments, and mobile apps — indicating real production usage, not just evaluation.

---

## 8. Backlog Watch

Items aging without resolution, needing maintainer attention:

- **[#7590](https://redirect.github.com/CopilotKit/CopilotKit/issues/7590)** — ~66 days open, 3 comments, `good first issue` but unclaimed. Oldest active item; a correctness/API-honesty issue.
- **[#7887](https://redirect.github.com/CopilotKit/CopilotKit/pull/7887)** — mentions feature PR open ~48 days, still iterating.
- **[#8075](https://redirect.github.com/CopilotKit/CopilotKit/pull/8075) / [#8076](https://redirect.github.com/CopilotKit/CopilotKit/pull/8076)** — core runtime fixes from the same contributor, ~39 days without merge; both touch thread-restore correctness.
- **[#8110](https://redirect.github.com/CopilotKit/CopilotKit/pull/8110)** — React Native streaming fix, ~38 days; blocks Android reliability.
- **[#8115](https://redirect.github.com/CopilotKit/CopilotKit/issues/8115)** — packaging request, ~38 days, highest community engagement among issues.
- **[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) / [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432)** — docs stack PRs open 3–4 weeks; the "do not merge" preview [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) suggests the stack is held for a coordinated landing.

**Key takeaway:** the project's bottleneck is not contribution volume — it's review and merge throughput. Thirteen-plus open PRs, several fixing user-facing bugs, have accumulated while zero merged in the last 24 hours; clearing the docs stack and the core/runtime fixes (especially #8075/#8110) would materially improve perceived responsiveness ahead of the next release.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/linqinghao/agents-radar).*