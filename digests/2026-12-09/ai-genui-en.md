# Generative UI Ecosystem Digest 2026-12-09

> Issues: 37 | PRs: 126 | Projects covered: 4 | Generated: 2026-12-09 10:22 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report: Generative UI Ecosystem
**Date: 2026-12-09 · Projects: a2ui, OpenUI, json-render, CopilotKit**

---

## 1. Ecosystem Overview

Generative UI has decisively entered its **production-hardening phase**: within a single 24-hour window, all four tracked projects shipped or advanced security and spec-compliance work (breaking CORS fix in CopilotKit v1.92.0, template-expansion DoS bounds and a Satori CVE bump in json-render, URL-policy hardening and cross-SDK conformance fixes in a2ui, dependency-advisory migration in OpenUI). Integration is converging on **agent protocols as the substrate** — MCP SDK v2 (json-render), AG-UI/Cloudflare Agents (CopilotKit), Agent SDK extensibility (a2ui), Gateway-mediated tools (OpenUI). Meanwhile, all four are racing to diversify render surfaces beyond their primary stacks (terminal/TUI, Svelte/Angular/React Native, Swift/Kotlin native, four-language SDKs). Aggregate volume: **126 PRs, 37 issue updates, and 6 releases in one day**, with same-day issue→fix loops visible in three of four projects.

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Releases (24h) | Headline |
|---|---|---|---|---|
| **CopilotKit** | 4 (2 closed, 2 new) | 47 (30 open / 17 merged) | 1 — **v1.92.0** (security, breaking CORS) | Docs overhaul (1,028 pages); Svelte port fix wave |
| **a2ui** | 18 (16 open, 2 closed) | 41 (34 open / 7 merged) | 0 | Spec-first cross-SDK stack (#4677–#4689); CI red on main (#4675) |
| **OpenUI** | 12 updated | 26 (8 open / 18 merged) | **4** — server 0.8.0, iui 0.0.5/0.0.6, cli 0.6.4 | `openui.search` launch; Buildathon (Dec 9–20) |
| **json-render** | 3 (all → fix PRs) | 12 (5 open / 7 merged) | 1 — **v0.24.0** (TUI renderer) | MCP v2 migration; 3-month backlog cleared |

*Note: PR comment data unavailable for OpenUI/json-render, so review-latency comparisons rely on issue-to-fix timing only.*

---

## 3. Shared Feature Directions

| Direction | Projects | Specific Needs |
|---|---|---|
| **Multi-surface parity** | All four | Identical behavior across render targets: Svelte/Angular/RN (CopilotKit #8728–#8731), TS/Python/Dart/Swift (a2ui #4677–#4682), Swift/Kotlin spec 1.0 (OpenUI #1880–#1884), terminal (json-render TUI). Universal failure mode: secondary surfaces lag the primary. |
| **Agent-protocol integration** | All four | json-render completed MCP SDK v2 (SEP-2663 tasks, elicitation); CopilotKit deepens AG-UI/Cloudflare Agents (#8588); a2ui's Agent SDK extensibility (RendererState.commit, surfaceCatalogs) is its strongest next-version signal; OpenUI shipped Gateway-backed web/image search. UI as a first-class agent tool surface. |
| **Security & input-validation hardening** | All four | Credentialed CORS + Ask AI guard bypass (CopilotKit); template-expansion bounds + Satori CVE (json-render); URL security policy (a2ui #4113/#4117); 17 examples off vulnerable Next.js lines (OpenUI). |
| **Streaming state & late-joining clients** | a2ui, json-render, OpenUI | State rebuild for reconnecting renderers (a2ui #4620), pending state for async values (#4670); JSONL patch-stream session machine (json-render TUI); steering models toward streamed JSON shapes (OpenUI #4622). |
| **Form validation correctness** | a2ui, OpenUI | Both saw same-day bug→fix pairs: email regex + UTF-16 vs. code-point length for emoji/CJK (a2ui #4606/#4607); slider validation + `formState` scope leak (OpenUI #1896/#1898). |
| **Model-free testability** | All four | YAML conformance suites + decision kernel (a2ui); mock-LLM + Playwright on 431 guides (CopilotKit); skill audits with eval baselines (json-render); spec 1.0 conformance fixtures (OpenUI). Deterministic QA decoupled from LLM cost/flakiness. |

---

## 4. Differentiation Analysis

| Project | Technical Approach | Target Users | Distinctive Bet |
|---|---|---|---|
| **a2ui** | Spec-first blueprints + conformance-driven development; 4-language SDK parity; experimental model-free "decision kernel" | Teams shipping multi-language agents needing cross-SDK behavioral guarantees | Correctness discipline over velocity — willing to ship breaking changes (#4395) to match spec |
| **OpenUI** | Vendor-driven (Thesys) Gateway (hosted models/search, free quotas); OpenUI Lang + intelligent UI library; native Swift/Kotlin targets | App builders wanting managed full-stack model/tool access | Ecosystem events (Buildathon) and hosted commercial infrastructure |
| **json-render** | JSON + RFC 6901/6902 patch streaming; renderer-agnostic (shadcn web → TUI terminal); MCP-first | Agent/CLI builders and MCP app developers consuming via LLM tooling | Terminal-first rendering; `skills/` treated as a product surface; lean 2-core-contributor execution |
| **CopilotKit** | React-component-centric framework + runtime; ports to Svelte/Vue/Angular/RN; AG-UI protocol | Product teams embedding copilots/HITL into existing applications | Most mature semver (v1.92); industrial-scale docs QA; emergent community fixer pipeline |

---

## 5. Community Momentum & Maturity

- **Volume leader — CopilotKit** (47 PRs): a functioning "community reporter → community fixer" pipeline is forming around the framework ports (three same-day PRs crediting reporters), the strongest contributor-ecosystem signal in the cohort.
- **Release velocity leader — OpenUI** (4 releases/24h via Changesets): hackathon submissions (RedlineBench's non-chat drag/redline paradigm, PaperButterfly's BYO-model mobile app) show adoption stretching beyond chat threads.
- **a2ui**: highest engineering throughput, but concentrated in a single maintainer's stacked series — community PRs queue 11–29 days behind it. Offsetting strengths: automated triage and same-day fix pairing (#4688/#4689).
- **json-render**: smallest volume, best backlog hygiene — two 3+ month-old issues received fix PRs within 24 hours. Low discussion, high issue→PR conversion.
- **Maturity ladder**: CopilotKit (v1.92, production semver, security releases) > OpenUI (0.x, commercial backing) > json-render (v0.24, labs-stage) ≈ a2ui (pre-tagged, breaking changes pending).
- **Risk flags**: CopilotKit's Renovate outage (all dependency updates halted); a2ui's red main + 34-day-old P2 #3998; OpenUI's five untriaded native conformance bugs; json-render's unmerged Satori security bump (#547).

---

## 6. Trend Signals

1. **The category is exiting demo territory.** Security releases, DoS bounds, and spec-strictness fixes across all four projects mean adopters should now weigh patch cadence and conformance posture, not just feature surface.
2. **Agent protocols are the integration substrate.** MCP v2 / AG-UI / Agent SDK / Gateway alignment now matters more than renderer choice when selecting a stack.
3. **Terminal is a first-class UI target.** json-render's TUI (16 components, JSONL patch streaming) signals competition for CLI/agent surfaces, not just browsers.
4. **Model-free determinism is becoming the QA standard** — conformance suites, mock-LLM e2e testing, and skill audits reduce dependence on costly, flaky LLM-in-the-loop verification.
5. **Non-React surfaces generate the fastest community energy** (Svelte, Swift/Kotlin, Dart, TUI) — parity is both the top adoption lever and the top debt source.
6. **Ownership of generated output is an unmet demand.** OpenUI's `toJSX` (#1817) is the single strongest community signal in the cohort; a2ui's stable DOM markers (#4445) point the same direction. Escape hatches from generated-UI lock-in will differentiate future winners.
7. **Operational hygiene is a leading health indicator.** Same-day issue→fix loops (three of four projects) set the benchmark; watch CI-red and automation-outage incidents (a2ui #4675, CopilotKit #8724) as early risk signals.

**Developer guidance in brief:** React-first product teams → CopilotKit; managed model/tool access with mobile ambitions → OpenUI; MCP/terminal agent builders → json-render; multi-language cross-SDK correctness requirements → a2ui.

---

## Per-Project Reports

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui Project Digest — 2026-12-09

## 1. Today's Overview

a2ui is in a high-throughput engineering phase: 41 PRs and 18 issues saw activity in the last 24 hours (34 PRs still open, 7 merged/closed, 16 issues open), with no new release published. The day's dominant stream is a large **spec-first, conformance-driven, cross-SDK push** by gspencergoog — a stacked series covering blueprints, model-free YAML conformance suites, TypeScript and Dart ports of an experimental "decision kernel," Decision Playground sample servers, and docs. In parallel, community fixes for three basic-catalog correctness bugs (catalog parity, email regex, Unicode length semantics) entered review. Health signals are positive overall — automated first-line triage is consistently applied, and one issue filed today (#4688) already has a same-day fix PR (#4689) — but an evals failure on main ([#4675](https://redirect.github.com/a2ui-project/a2ui/issues/4675)) and a cluster of seven untriaged feature requests around the Express compiler/agent SDK ergonomics deserve attention.

## 2. Releases

No new releases in the reporting window (none listed at all). All changes are currently landing via open/closed PRs; note that the closed [#4395](https://redirect.github.com/a2ui-project/a2ui/pull/4395) is a **breaking change** (`fix(core)!:`), so the next tagged version will need migration notes.

## 3. Project Progress

**Closed today (3 of 7 merged/closed PRs visible):**
- [#4395](https://redirect.github.com/a2ui-project/a2ui/pull/4395) `fix(core)!:` — checks whose condition resolves to a non-boolean `valid` now fail in TypeScript/Python, matching Dart/Swift and the spec. Its target issue [#3175](https://redirect.github.com/a2ui-project/a2ui/issues/3175) (open since Oct 13) closed in tandem, indicating resolution.
- [#4652](https://redirect.github.com/a2ui-project/a2ui/pull/4652) `fix(ci)` — API-surface advisory check now handles stacked PRs, TS worktrees, and Python.
- [#4685](https://redirect.github.com/a2ui-project/a2ui/pull/4685) `docs(site)` — cross-SDK Agent SDK extensibility docs (closed, likely re-stacked onto the still-open implementation PRs).
- Issues closed: [#3175](https://redirect.github.com/a2ui-project/a2ui/issues/3175) (resolved), [#4500](https://redirect.github.com/a2ui-project/a2ui/issues/4500) (Solid renderer request — closed and split into [#4670](https://redirect.github.com/a2ui-project/a2ui/issues/4670)).

**In flight (open, ~83% of updated PRs):**
- **Agent SDK extensibility stack:** [#4677](https://redirect.github.com/a2ui-project/a2ui/pull/4677) (conformance/blueprint spec for `RendererState.commit`, `RendererState.surfaceCatalogs`, `CatalogSchemaInspector`) → [#4678](https://redirect.github.com/a2ui-project/a2ui/pull/4678) (TypeScript `@a2ui/agent`) → [#4679](https://redirect.github.com/a2ui-project/a2ui/pull/4679) (Dart `a2ui_agent`).
- **Experimental decision kernel:** [#4680](https://redirect.github.com/a2ui-project/a2ui/pull/4680) (model-free conformance suites + Python runner) → [#4681](https://redirect.github.com/a2ui-project/a2ui/pull/4681) (TS) → [#4682](https://redirect.github.com/a2ui-project/a2ui/pull/4682) (Dart), with sample servers [#4683](https://redirect.github.com/a2ui-project/a2ui/pull/4683) (Node) and [#4684](https://redirect.github.com/a2ui-project/a2ui/pull/4684) (Dart).
- **Basic catalog correctness (needs review):** [#4662](https://redirect.github.com/a2ui-project/a2ui/pull/4662) (fixes #4415), [#4667](https://redirect.github.com/a2ui-project/a2ui/pull/4667) (fixes #4606), [#4668](https://redirect.github.com/a2ui-project/a2ui/pull/4668) (fixes #4607), plus same-day [#4689](https://redirect.github.com/a2ui-project/a2ui/pull/4689) (fixes #4688).
- Older community PRs still pending review: [#4399](https://redirect.github.com/a2ui-project/a2ui/pull/4399), [#4445](https://redirect.github.com/a2ui-project/a2ui/pull/4445), [#4113](https://redirect.github.com/a2ui-project/a2ui/pull/4113)/[#4117](https://redirect.github.com/a2ui-project/a2ui/pull/4117), [#4610](https://redirect.github.com/a2ui-project/a2ui/pull/4610).

## 4. Community Hot Topics

- **[#4415](https://redirect.github.com/a2ui-project/a2ui/issues/4415)** (5 comments, most-active issue): the v0.9.1 basic catalog reuses v0.9's `catalogId` but has drifted (e.g., missing `listStyle`). Underlying need: **catalog versioning governance** — a shared id implies interchangeability, and drift silently breaks that contract. Fix [#4662](https://redirect.github.com/a2ui-project/a2ui/pull/4662) restores byte-for-byte parity.
- **[#4500](https://redirect.github.com/a2ui-project/a2ui/issues/4500)** (4 comments, closed): request for a Solid 2 renderer (`@a2ui/solid`). Discussion surfaced that the real blocker is **web_core capability gaps** (no pending state for async values, no fallbacks inside containers), so it was split into [#4670](https://redirect.github.com/a2ui-project/a2ui/issues/4670). Renderer ecosystem growth is gated on core, not bindings.
- **[#4675](https://redirect.github.com/a2ui-project/a2ui/issues/4675)** (3 comments): evals failed on main for commit baf1801 — CI reliability concern with active maintainer engagement.
- **[#4607](https://redirect.github.com/a2ui-project/a2ui/issues/4607) / [#4606](https://redirect.github.com/a2ui-project/a2ui/issues/4606)** (3 comments each, jwcarman): real-world i18n failures — the email check rejects valid addresses like `o'brien@example.com`; the length check counts UTF-16 code units, double-charging emoji/CJK extension characters vs. JSON Schema semantics. Both have cross-SDK fixes in review.

## 5. Bugs & Stability

Ranked by severity (all visible bugs are P2; no P0/P1):

1. **[#4675](https://redirect.github.com/a2ui-project/a2ui/issues/4675)** — evals failed on main. Highest operational severity: main may currently be red; no fix PR linked yet.
2. **[#3998](https://redirect.github.com/a2ui-project/a2ui/issues/3998)** (open 34 days) — web_core's JSON Schema→Zod conversion drops/mishandles keywords, so TypeScript validates function arguments differently from Python/Dart. Cross-SDK correctness and potentially security-relevant; **no fix PR visible** — top backlog risk.
3. **[#4188](https://redirect.github.com/a2ui-project/a2ui/issues/4188)** (open 27 days) — `json_schema_builder` throws on properties named `$id`/`$anchor`, blocking catalog validation against `catalog_definition.json`; no fix PR visible.
4. **[#4415](https://redirect.github.com/a2ui-project/a2ui/issues/4415)** — catalog drift; fix PR [#4662](https://redirect.github.com/a2ui-project/a2ui/pull/4662) open.
5. **[#4606](https://redirect.github.com/a2ui-project/a2ui/issues/4606) / [#4607](https://redirect.github.com/a2ui-project/a2ui/issues/4607)** — Unicode length and email syntax; fix PRs [#4667](https://redirect.github.com/a2ui-project/a2ui/pull/4667) / [#4668](https://redirect.github.com/a2ui-project/a2ui/pull/4668) awaiting review.
6. **[#4688](https://redirect.github.com/a2ui-project/a2ui/issues/4688)** (filed today) — Dart `MessageProcessor` ignores per-call `ValidationConfig` in the fallback wire version, `updateDataModel`, and `callRendererFunction`; fix PR [#4689](https://redirect.github.com/a2ui-project/a2ui/pull/4689) opened the same day.
7. **Resolved today:** [#3175](https://redirect.github.com/a2ui-project/a2ui/issues/3175) closed via breaking fix [#4395](https://redirect.github.com/a2ui-project/a2ui/pull/4395).

## 6. Feature Requests & Roadmap Signals

- **Agent SDK extensibility** (`RendererState.commit` atomic commits, `surfaceCatalogs`, `CatalogSchemaInspector`) — spec, TS, and Dart PRs (#4677/#4678/#4679) are all in review simultaneously. **Strongest "next version" signal.**
- **Experimental decision kernel with five tracks** (`cascade`, `binder`, `rpc`, `gated`, `prose`) — #4680–#4682 plus Decision Playground samples; likely to land behind an `@experimental` flag.
- **Express/Direct JSON ergonomics cluster** (mogera551, 7 requests on Dec 5): truncated-block detection ([#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619)), state rebuild for late/reconnecting renderers ([#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620)), prompt guidance for updating existing surfaces ([#4621](https://redirect.github.com/a2ui-project/a2ui/issues/4621)) and statement order ([#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627)), steering models to the streamed JSON shape ([#4622](https://redirect.github.com/a2ui-project/a2ui/issues/4622)), granular renderer-function error codes ([#4623](https://redirect.github.com/a2ui-project/a2ui/issues/4623)), better check diagnostics ([#4626](https://redirect.github.com/a2ui-project/a2ui/issues/4626)). Maps to a probable "prompt/streaming hardening" theme.
- **[#4670](https://redirect.github.com/a2ui-project/a2ui/issues/4670)** — pending state for async values + in-container fallbacks; a prerequisite for more renderers (Solid).
- **[#4445](https://redirect.github.com/a2ui-project/a2ui/pull/4445)** — `data-a2ui-id` stable DOM markers for tests/devtools; **[#4547](https://redirect.github.com/a2ui-project/a2ui/issues/4547)** — Swift value-semantics refactor.
- **URL security policy** ([#4113](https://redirect.github.com/a2ui-project/a2ui/pull/4113), [#4117](https://redirect.github.com/a2ui-project/a2ui/pull/4117)) — a hardening theme in progress for ~1 month.

**Prediction:** the next tagged version likely bundles the basic-catalog correctness fixes (#4662/#4667/#4668) plus the breaking #4395 behavior change, followed by Agent SDK extensibility parity; the decision kernel is likely gated behind `@experimental`.

## 7. User Feedback Summary

**Pain points (concrete, from filed issues):**
- *Internationalization:* valid emails with apostrophes rejected; emoji/CJK counted twice against length limits — friction for multilingual form use cases (#4606/#4607).
- *Streaming ergonomics:* responses cut off at `max_tokens` fail silently (#4619); prompts steer models toward non-streamed shapes, so users wait for complete responses (#4622, #4627); check errors point at the wrong construct (#4626).
- *Renderer lifecycle:* late-joining/reconnecting renderers cannot rebuild state (#4620); no pending UI for async props (#4670).
- *Error handling:* all renderer-function failures collapse into `EXECUTION_ERROR`, preventing error-class discrimination (#4623).
- *Cross-SDK consistency:* behavioral divergence between TS/Python and Dart/Swift (#3175, now fixed; #3998, still open) — a pain for teams shipping multi-language agents.

**Use cases observed:** canvas agents with per-conversation `RendererState`, MCP apps with CSP domain allowlists, Vega chart embedding, e2e test shells needing stable component selectors.

**Satisfaction signals:** highly responsive maintainership — same-day issue→fix pairing (#4688/#4689), 5-comment engagement on #4415, systematic automated triage. Dissatisfaction is overwhelmingly about *capability gaps* rather than broken commitments or support quality.

## 8. Backlog Watch

| Item | Age | Why it needs attention |
|---|---|---|
| [#3998](https://redirect.github.com/a2ui-project/a2ui/issues/3998) (P2) | ~34 days | Oldest open P2; cross-SDK schema-validation divergence; no fix PR. Needs an owner. |
| [#4188](https://redirect.github.com/a2ui-project/a2ui/issues/4188) (P2) | ~27 days | `json_schema_builder` crash on `$id`; blocks catalog self-validation. |
| [#4113](https://redirect.github.com/a2ui-project/a2ui/pull/4113) / [#4117](https://redirect.github.com/a2ui-project/a2ui/pull/4117) | ~29 days | URL-security stack; verify whether base #4104 is blocking merge. |
| [#4399](https://redirect.github.com/a2ui-project/a2ui/pull/4399) | 15 days | Perf fix (maxItems short-circuit); needs review. |
| [#4445](https://redirect.github.com/a2ui-project/a2ui/pull/4445) | 11 days | `data-a2ui-id`; needs review + assigned-for-triage. |
| mogera551's 7 requests (#4619–#4627) | 4 days | A coherent, high-quality UX batch, all needs-triage with 1–2 comments — deserves a themed maintainer response. |
| [#4547](https://redirect.github.com/a2ui-project/a2ui/issues/4547) | 7 days | Swift immutability refactor awaiting a maintainer stance. |

**Overall assessment:** a2ui is healthy and building fast, with disciplined spec-first processes and strong fix velocity on correctness bugs. The main risks are CI stability on main (#4675), the aging cross-SDK validation bug #3998, and a growing queue of unreviewed community PRs as the large internal stacks occupy review bandwidth.

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI Project Digest — 2026-12-09

**Repo:** [thesysdev/openui](https://github.com/thesysdev/openui) · **Analyst window:** last 24h

---

## 1. Today's Overview

OpenUI posted a high-velocity day: 26 PRs saw activity with 18 merged/closed, 12 issues updated, and 4 package releases shipped through the Changesets automation pipeline. The headline is **@​openuidev/server@0.8.0**, adding Gateway-backed web and image search (`openui.search`) to both the Node and Python server SDKs. A notable same-day fix loop signals strong engineering health: contributor **azelcs** filed two form-validation bugs ([#1898](https://redirect.github.com/thesysdev/openui/issues/1898), [#1896](https://redirect.github.com/thesysdev/openui/issues/1896)) today and opened fixes for both ([#1899](https://redirect.github.com/thesysdev/openui/pull/1899), [#1897](https://redirect.github.com/thesysdev/openui/pull/1897)) within hours. Ecosystem momentum is visible around the **Burn The Chat Buildathon (Dec 9–20)** — announced via [#1902](https://redirect.github.com/thesysdev/openui/pull/1902) — with two new community project submissions arriving ([#1878](https://redirect.github.com/thesysdev/openui/issues/1878), [#1879](https://redirect.github.com/thesysdev/openui/issues/1879)). The main watch item: **five unanswered Swift/Kotlin spec-compliance bugs** filed by andreiverdes remain untriaged.

---

## 2. Releases

Four releases today, **no breaking changes** — all drop-in upgrades:

| Package | Version | Type | Change |
|---|---|---|---|
| `@openuidev/server` | **0.8.0** | minor | New `openui.search` — web and image search through the Gateway ([PR #1894](https://redirect.github.com/thesysdev/openui/pull/1894)) |
| `@openuidev/intelligent-ui-library` | **0.0.6** | patch | High-severity rendering fixes from visual + responsive audits (underscores-in-words, etc.) ([PR #1887](https://redirect.github.com/thesysdev/openui/pull/1887)) |
| `@openuidev/intelligent-ui-library` | **0.0.5** | patch | Flashcard: only the face turned toward the viewer renders ([PR #1875](https://redirect.github.com/thesysdev/openui/pull/1875); fixes [#1782](https://redirect.github.com/thesysdev/openui/issues/1782)) |
| `@openuidev/cli` | **0.6.4** | patch | `openui create` stays alive while retrying; improved local diagnostics ([PR #1868](https://redirect.github.com/thesysdev/openui/pull/1868)) |

**Migration notes:** none required. Recommended actions: upgrade server SDKs to 0.8.0 if you want search (note the free quota — 200 web + 200 image searches/month per org, documented in [PR #1892](https://redirect.github.com/thesysdev/openui/pull/1892)); upgrade intelligent-ui-library to 0.0.6 if you render markdown-ish content or Flashcards.

---

## 3. Project Progress

**Merged/closed today (18 total; highlights from the 12 visible):**

- **Server SDK search** — [#1894](https://redirect.github.com/thesysdev/openui/pull/1894): `openui.search.web()` / `.images()` / `.tools()` in `@openuidev/server` and `openui-server` (Python); released as 0.8.0. Docs for the free monthly quota in [#1892](https://redirect.github.com/thesysdev/openui/pull/1892).
- **Rendering quality pass** — [#1887](https://redirect.github.com/thesysdev/openui/pull/1887): fixed worst bugs from a visual audit of every component at 11 widths (320–1440px), including the underscore-italics bug (`max_tokens`, `OPENAI_API_KEY`, URLs).
- **Security/dependency hygiene** — [#1895](https://redirect.github.com/thesysdev/openui/pull/1895): moved 17 examples off unpatched Next.js lines with open advisories (→ 16.4.6) and react-native/backend to 15.5.29. Also [#1819](https://redirect.github.com/thesysdev/openui/pull/1819) (template/example dependency refresh) and [#1874](https://redirect.github.com/thesysdev/openui/pull/1874) (cloud template model menu synced to Gateway models page).
- **Docs & onboarding** — [#1891](https://redirect.github.com/thesysdev/openui/pull/1891) (copy-prompt agents now told to run and verify the app), [#1886](https://redirect.github.com/thesysdev/openui/pull/1886) (CLI explains what the API key is for), [#1885](https://redirect.github.com/thesysdev/openui/pull/1885) (Python `openui-server` listed on Integrations), [#1902](https://redirect.github.com/thesysdev/openui/pull/1902) (Buildathon banner), plus version PRs [#1901](https://redirect.github.com/thesysdev/openui/pull/1901) / [#1876](https://redirect.github.com/thesysdev/openui/pull/1876).

**Open work in flight (8 open PRs):**
- [#1889](https://redirect.github.com/thesysdev/openui/pull/1889) — onboarding overhaul: new starter prompts, Gemini 4 Hydrogen (free) as default model, low-reasoning agent calls.
- [#1890](https://redirect.github.com/thesysdev/openui/pull/1890) — CLI: coding agents can run `generate-api-key` without a TTY.
- [#1893](https://redirect.github.com/thesysdev/openui/pull/1893) — native 1.3.1: prompt options in the exported Swift/Kotlin spec.
- [#1863](https://redirect.github.com/thesysdev/openui/pull/1863) / [#1864](https://redirect.github.com/thesysdev/openui/pull/1864) — Jetpack Compose and SwiftUI reference apps on Intelligent UI with Next.js backends.
- [#1897](https://redirect.github.com/thesysdev/openui/pull/1897) / [#1899](https://redirect.github.com/thesysdev/openui/pull/1899) / [#1900](https://redirect.github.com/thesysdev/openui/pull/1900) — form semantics/validation fixes (see §5).

---

## 4. Community Hot Topics

Comment counts are low across the board (PR comment data unavailable), so activity ranking is modest, but the signal is clear:

- **[#1817 — Export OpenUI Lang as React JSX (`toJSX`)](https://redirect.github.com/thesysdev/openui/issues/1817)** (2 comments, open since Dec 5) — the most-discussed issue. Users love model-generated screens but can't own them: output lives only as OpenUI Lang re-rendered at runtime, forcing manual retyping. Underlying need: a **graduation path from AI-generated UI to editable component code**.
- **[#1898 — Button in empty form sends the whole store](https://redirect.github.com/thesysdev/openui/issues/1898)** (1 comment) — spec §6.3 conformance question about `formState` scope; already has fix PR [#1899](https://redirect.github.com/thesysdev/openui/pull/1899).
- **[#1878 — List RedlineBench in community projects](https://redirect.github.com/thesysdev/openui/issues/1878)** (1 comment) — a hackathon-built direct-manipulation contract redline workbench using `@openuidev/react-lang` + `lang-core` + Gateway. Shows OpenUI being used **beyond chat threads** (click/drag interaction model).
- **[#1879 — PaperButterfly community integration](https://redirect.github.com/thesysdev/openui/issues/1879)** — an open-source BYO-model mobile chat app (iOS/Android) built on Lang Core with inline charts and forms.

**Pattern:** community contributions skew toward *detailed, spec-referenced bug reports* and *integration requests* rather than design discussions — typical of a vendor-driven OSS project with an actively developing upstream.

---

## 5. Bugs & Stability

Ranked by severity:

| # | Issue | Severity | Notes |
|---|---|---|---|
| 1 | [#1898](https://redirect.github.com/thesysdev/openui/issues/1898) — empty form's button submits **the whole store** (all other forms' fields + page `$variables`) as `formState` | **High** (data-scope leak, multi-form pages) | Fix PR open: [#1899](https://redirect.github.com/thesysdev/openui/pull/1899) |
| 2 | [#1896](https://redirect.github.com/thesysdev/openui/issues/1896) — Slider rules validate the wrong value: `numeric` rejects any slider with a value; `max` ignores range upper bound | **High** (validation broken for a core input) | Fix PR open: [#1897](https://redirect.github.com/thesysdev/openui/pull/1897) |
| 3 | [#1883](https://redirect.github.com/thesysdev/openui/issues/1883) — swift-lang silently drops a component in an `any` field of a list item | **Medium** (silent data loss) | No fix PR yet |
| 4 | [#1881](https://redirect.github.com/thesysdev/openui/issues/1881) — swift/kotlin: object with a `steps` array coerced into an ActionPlan, losing other fields | **Medium** (data corruption) | No fix PR yet |
| 5 | [#1880](https://redirect.github.com/thesysdev/openui/issues/1880) — plain list of actions flagged `type-mismatch` in swift/kotlin (spec 1.0 `actions/011`) | **Medium** (spec violation) | No fix PR yet |
| 6 | [#1882](https://redirect.github.com/thesysdev/openui/issues/1882) — `action().describe()` prints the expanded action union in the prompt while JSON Schema `$ref`s `ActionExpression` | **Medium** (prompt/schema drift → degraded model output) | No fix PR yet |
| 7 | [#1782](https://redirect.github.com/thesysdev/openui/issues/1782) — Flashcard mirrored text after flip | Low | **Closed — fixed** in intelligent-ui 0.0.5 |
| — | [#1888](https://redirect.github.com/thesysdev/openui/issues/1888) — invalid/spam content | n/a | Closed as invalid |

**Stability assessment:** the web/React stack is *stabilizing through systematic audits* (visual, responsive, spec fixtures). The **native Swift/Kotlin bindings lag on spec 1.0 conformance** — five bugs from one contributor, zero triage so far. Triage-to-fix latency for the React stack is excellent (same-day).

---

## 6. Feature Requests & Roadmap Signals

- **[#1817 `toJSX`](https://redirect.github.com/thesysdev/openui/issues/1817)** (enhancement, `package: lang-core`) — the strongest community signal. Prediction: **likely candidate for the next lang-core minor** given the label, 2-comment discussion, and its fit with the "own your generated UI" theme running through CLI/onboarding work.
- **[#1884 anyOf child slots in swift-lang](https://redirect.github.com/thesysdev/openui/issues/1884)** — pairs naturally with in-flight [#1893](https://redirect.github.com/thesysdev/openui/pull/1893) (native 1.3.1 spec export); likely addressed in the 1.3.x line.
- **[#1878](https://redirect.github.com/thesysdev/openui/issues/1878) / [#1879](https://redirect.github.com/thesysdev/openui/issues/1879)** — integration listings; low-effort, expect quick docs merges.

**Predicted next releases** based on open PRs:
- `react-ui` / `react-lang` / `lang-core` **patches** landing the form-fix trio ([#1897](https://redirect.github.com/thesysdev/openui/pull/1897), [#1899](https://redirect.github.com/thesysdev/openui/pull/1899), [#1900](https://redirect.github.com/thesysdev/openui/pull/1900) — default values finally submitted, untouched inputs stop failing `required`).
- `@openuidev/cli` **0.6.5** with the coding-agent-friendly `generate-api-key` ([#1890](https://redirect.github.com/thesysdev/openui/pull/1890), which carries the merged [#1886](https://redirect.github.com/thesysdev/openui/pull/1886)).
- Native **1.3.1** ([#1893](https://redirect.github.com/thesysdev/openui/pull/1893)).

---

## 7. User Feedback Summary

**Pain points (technical, precise, not trust-eroding):**
- **No code ownership** of model-generated screens — users manually retype output they like ([#1817](https://redirect.github.com/thesysdev/openui/issues/1817)).
- **Form semantics surprises** — `formState` scope leaks across forms ([#1898](https://redirect.github.com/thesysdev/openui/issues/1898)).
- **Slider validation feels broken** out of the box ([#1896](https://redirect.github.com/thesysdev/openui/issues/1896)).
- **Native bindings trail React** on spec 1.0 conformance ([#1880–#1884](https://redirect.github.com/thesysdev/openui/issues/1880) cluster) — the reporter cites spec section numbers and conformance test IDs, indicating a sophisticated, spec-literate user base.
- **New-user confusion about the API key** (what it's for, whether they can keep their own OpenAI/Anthropic/Google account) — addressed in [#1886](https://redirect.github.com/thesysdev/openui/pull/1886).

**Use cases observed:** generated dashboards, forms, and onboarding cards ([#1817](https://redirect.github.com/thesysdev/openui/issues/1817)); multi-form pages with shared stores; non-chat interaction paradigms ([RedlineBench](https://redirect.github.com/thesysdev/openui/issues/1878) — click/drag contract redlining); BYO-model mobile chat apps ([PaperButterfly](https://redirect.github.com/thesysdev/openui/issues/1879)); native iPhone/Mac and Android apps rendering OpenUI Lang ([#1864](https://redirect.github.com/thesysdev/openui/pull/1864), [#1863](https://redirect.github.com/thesysdev/openui/pull/1863)).

**Sentiment: constructive and engaged.** Bug reports are high-quality and spec-referenced; hackathon-driven submissions and the mobile ecosystem indicate genuine adoption enthusiasm. Dissatisfaction is confined to parity and ownership gaps, not reliability or trust.

---

## 8. Backlog Watch

- **The andreiverdes spec-compliance cluster** ([#1880](https://redirect.github.com/thesysdev/openui/issues/1880), [#1881](https://redirect.github.com/thesysdev/openui/issues/1881), [#1882](https://redirect.github.com/thesysdev/openui/issues/1882), [#1883](https://redirect.github.com/thesysdev/openui/issues/1883), [#1884](https://redirect.github.com/thesysdev/openui/issues/1884)) — **zero comments, no triage, no fix PRs**. These reference spec 1.0 conformance fixtures and may be systematic rather than isolated; they also intersect with the pending native 1.3.1 release ([#1893](https://redirect.github.com/thesysdev/openui/pull/1893)). **Highest-priority maintainer attention needed.**
- **[#1817 `toJSX`](https://redirect.github.com/thesysdev/openui/issues/1817)** — 4 days open, 2 comments, no visible maintainer response; keep it on the roadmap radar.
- **[#1863](https://redirect.github.com/thesysdev/openui/pull/1863) / [#1864](https://redirect.github.com/thesysdev/openui/pull/1864)** — native example apps open since Dec 7. Landing these would strengthen the native story while the spec fixes are worked.
- **Substantial open PRs awaiting review:** [#1889](https://redirect.github.com/thesysdev/openui/pull/1889) (onboarding/default-model change), [#1890](https://redirect.github.com/thesysdev/openui/pull/1890) (CLI agent flow). Note: PR comment data was unavailable in this dataset, so review latency can't be measured directly.

---

**Health verdict:** 🟢 **Strong.** High release cadence (4 releases/24h) with automated versioning, same-day bug-to-fix loops, systematic audit-driven QA, and proactive dependency security hygiene. The one accumulating debt is **native-language spec conformance**, which is arriving as a bug cluster faster than it's being triaged.

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render Project Digest — 2026-12-09

**Repository:** [vercel-labs/json-render](https://github.com/vercel-labs/json-render)

---

## 1. Today's Overview

json-render had an exceptionally active day: **12 PRs updated, 7 merged/closed, and a new release (v0.24.0) shipped**, headlined by a new terminal renderer (`@json-render/tui`). The day's work was dominated by two major threads: a complete **MCP SDK v1→v2 migration** across the `@json-render/mcp` package (5 PRs) and the release of hardening fixes for template expansion. Notably, all 3 currently open issues — two of which had sat unanswered since August/September — received corresponding fix PRs today, signaling the maintainers are actively clearing backlog. Activity is concentrated in two core contributors (lahfir, Railly) with two external contributions pending review. Overall project health: **strong velocity, high release cadence, responsive issue-to-PR turnaround**.

---

## 2. Releases

### [v0.24.0](https://github.com/vercel-labs/json-render/releases) — released 2026-12-09 via [PR #549](https://redirect.github.com/vercel-labs/json-render/pull/549)

**New features:**
- **TUI renderer (`@json-render/tui`)**: A native-compilable terminal renderer built on Vercel Labs `tui`, including a 16-component catalog, immediate-mode layout and focus handling, `runTui` and `createTestTui` APIs, and a session state machine for JSONL patch streaming.

**Also included (based on merged PRs):**
- **Bounded template expansion** ([PR #548](https://redirect.github.com/vercel-labs/json-render/pull/548)): per-string and cumulative character budgets on `$template` interpolation in `core` and TUI — a resource-exhaustion hardening fix.
- **MCP SDK v2 migration** ([PRs #550–#553](https://redirect.github.com/vercel-labs/json-render/pull/550)): all `@json-render/mcp` subpaths now run on `@modelcontextprotocol/server` v2.

**Breaking changes / migration notes:**
- Every `@json-render/*` package was bumped to 0.24.0; docs baseline hashes updated.
- **`@json-render/mcp` drops MCP SDK v1** — users must move to `@modelcontextprotocol/server@^2.4.0`; hand-wired `StdioServerTransport` setups per the old README are obsolete (new docs in [PR #554](https://redirect.github.com/vercel-labs/json-render/pull/554)).
- MCP protocol support now targets revision `2026-07-28` (including SEP-2663 tasks) rather than `2025-11-25`.
- ⚠️ Note: the shadcn responsiveness fix ([PR #558](https://redirect.github.com/vercel-labs/json-render/pull/558)) and RFC 6902 strictness fix ([PR #557](https://redirect.github.com/vercel-labs/json-render/pull/557)) are **still open and NOT in v0.24.0**.

*(Release notes text was truncated in source data; above reflects the combined merged-PR picture.)*

---

## 3. Project Progress

**Merged/closed today (7 PRs):**

| PR | Scope | Outcome |
|---|---|---|
| [#549](https://redirect.github.com/vercel-labs/json-render/pull/549) | Release prep | v0.24.0 published |
| [#548](https://redirect.github.com/vercel-labs/json-render/pull/548) | core/tui | Template expansion bounds (DoS hardening) |
| [#550](https://redirect.github.com/vercel-labs/json-render/pull/550) | mcp | MCP Apps server + `useJsonRenderApp` state machine → SDK v2 |
| [#551](https://redirect.github.com/vercel-labs/json-render/pull/551) | mcp/tasks | Rewrite on SDK v2 with `2026-07-28` SEP-2663 tasks |
| [#552](https://redirect.github.com/vercel-labs/json-render/pull/552) | mcp/elicitation | Native `inputRequired`, per-request capability resolution |
| [#553](https://redirect.github.com/vercel-labs/json-render/pull/553) | mcp/events | Removed v1 transport/monkeypatching, dropped v1 SDK |
| [#554](https://redirect.github.com/vercel-labs/json-render/pull/554) | docs | README, API reference, skill, fixtures updated for v2 |

**Key advancement:** The MCP integration is now fully on SDK v2 across all four subpaths (server, tasks, elicitation, events) with coordinated docs/skill updates — a coherent, well-sequenced migration executed in a single day.

---

## 4. Community Hot Topics

Discussion volume is **low** (all 3 open issues have 0 comments, 0 👍 — no comment data available for PRs), but today's signal is about **issue-to-PR conversion**, not discussion:

- [#355 — shadcn Grid/Stack not responsive](https://redirect.github.com/vercel-labs/json-render/issues/355) → fix in [PR #558](https://redirect.github.com/vercel-labs/json-render/pull/558)
- [#326 — Malformed RFC 6902 array indexes](https://redirect.github.com/vercel-labs/json-render/issues/326) → fix in [PR #557](https://redirect.github.com/vercel-labs/json-render/pull/557)
- [#508 — Skill authoring audit](https://redirect.github.com/vercel-labs/json-render/issues/508) → fix in [PR #556](https://redirect.github.com/vercel-labs/json-render/pull/556)

**Underlying needs analysis:** The community themes are (1) **mobile usability** of the shadcn renderer (fixed `grid-cols-N` crushes cards at ~390px), (2) **spec compliance** (RFC 6902/6901 correctness in core path helpers), and (3) **AI-agent ergonomics** — users are auditing the project's own agent skills against Anthropic's best practices, indicating json-render's audience increasingly includes agent/assistant builders who consume it via LLM tooling.

---

## 5. Bugs & Stability

Ranked by severity:

| Severity | Issue | Status / Fix PR |
|---|---|---|
| **High** | Unbounded `$template` text expansion → resource exhaustion via chained `setState` / shared-element templates | ✅ **Fixed in v0.24.0** ([PR #548](https://redirect.github.com/vercel-labs/json-render/pull/548)) |
| **High** | **Satori CVE (SVG injection)** in dependency — crafted values interpreted as SVG markup; fix requires bump to ≥0.33.5 | 🔶 Fix PR open, unmerged ([PR #547](https://redirect.github.com/vercel-labs/json-render/pull/547)) |
| **Medium** | RFC 6902 malformed indexes (`"1foo"`, `"01"`, `"-1"`) silently read/write wrong array positions — data-corruption risk ([#326](https://redirect.github.com/vercel-labs/json-render/issues/326)) | 🔶 Fix PR open ([#557](https://redirect.github.com/vercel-labs/json-render/pull/557)) |
| **Medium** | RFC 6901 pointer tokens not escaped in `flattenToPointers` — key collisions/corruption when keys contain `~` or `/` | 🔶 Fix PR open ([#546](https://redirect.github.com/vercel-labs/json-render/pull/546)) |
| **Low** | shadcn Grid/Stack non-responsive on mobile, horizontal overflow with wide children ([#355](https://redirect.github.com/vercel-labs/json-render/issues/355)) | 🔶 Fix PR open ([#558](https://redirect.github.com/vercel-labs/json-render/pull/558)) |

**Notable pattern:** Three of five items are **input-validation/spec-compliance bugs in the core path engine** — a cluster suggesting the codebase's loose JSON Pointer/patch parsing is a systemic weak spot now being systematically tightened.

---

## 6. Feature Requests & Roadmap Signals

- **Terminal-first rendering**: The `@json-render/tui` launch (16 components, immediate-mode layout, JSONL patch streaming session machine) signals a deliberate push beyond the browser into CLI/agent-terminal surfaces.
- **Agent-platform depth**: MCP SDK v2 with SEP-2663 tasks, native elicitation, and per-request capability negotiation positions json-render as a UI layer for agentic MCP apps — the clearest strategic direction.
- **Predictions for the next release (likely v0.24.1 / v0.25.0):** merging of #557, #558, #556 (all opened today by a core contributor, clearly release-ready), plus the security bump in #547. Expect the Satori CVE bump to be prioritized given the release cadence.
- **Skill infrastructure maturation**: the audit-driven docs work (#556) hints at treating `skills/` as a first-class product surface with eval baselines.

---

## 7. User Feedback Summary

- **Pain points:** Mobile users report layouts breaking at ~390px with overflowing tables ([#355](https://redirect.github.com/vercel-labs/json-render/issues/355)); silent mis-addressing of array paths worries correctness-sensitive users ([#326](https://redirect.github.com/vercel-labs/json-render/issues/326) — e.g., `"/items/1foo"` returning `"b"` with no error).
- **Use cases observed:** users building data-driven UIs from JSON schemas (shadcn renderer), programmatic state manipulation (path helpers), and AI agents consuming the project's skills.
- **Sentiment:** No explicit praise/complaints with reactions today, but the *quality of feedback* is high — users filing spec-compliance reports and conducting structured skill audits suggests a technically sophisticated, invested user base rather than casual consumers. Zero duplicate reports on the new v0.24.0 features (too early).

---

## 8. Backlog Watch

| Item | Age | Status |
|---|---|---|
| [#326](https://redirect.github.com/vercel-labs/json-render/issues/326) (RFC 6902 indexes) | ~110 days, 0 maintainer comments | ✅ Fix PR [#557](https://redirect.github.com/vercel-labs/json-render/pull/557) opened today — review recommended |
| [#355](https://redirect.github.com/vercel-labs/json-render/issues/355) (shadcn responsiveness) | ~77 days, 0 comments | ✅ Fix PR [#558](https://redirect.github.com/vercel-labs/json-render/pull/558) opened today |
| [#508](https://redirect.github.com/vercel-labs/json-render/issues/508) (skill audit) | 14 days | ✅ Fix PR [#556](https://redirect.github.com/vercel-labs/json-render/pull/556) opened today |
| [PR #547](https://redirect.github.com/vercel-labs/json-render/pull/547) (Satori security bump) | 1 day | ⚠️ Awaiting review — **security-relevant**, should not linger |
| [PR #546](https://redirect.github.com/vercel-labs/json-render/pull/546) (RFC 6901 escaping) | 1 day | ⚠️ External contributor (CJstate), awaiting review |

**Assessment:** The long-standing backlog is being cleared effectively — both 3+ month-old issues received fixes within 24 hours of this digest. The items genuinely needing maintainer attention are the **unreviewed security dependency bump (#547)** and the **external RFC 6901 escaping PR (#546)**, which overlaps thematically with #557 and may warrant coordinated review.

---

*Data basis: 3 issues and 12 PRs updated within 24h of 2026-12-09; 1 release (v0.24.0). PR comment counts unavailable in source data.*

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit Project Digest — 2026-12-09

## 1. Today's Overview

CopilotKit shows high momentum today with 47 PRs updated (30 open, 17 merged/closed) and 4 issues touched (2 closed, 2 new open), alongside one security-focused release. The dominant workstream is a massive, multi-part documentation overhaul (a stack of 9+ PRs by tylerslaton auditing all 1,028 docs pages), which appears to be landing in waves. Meanwhile, the newly released Svelte port (`@copilotkit/svelte` 0.1.x) is generating rapid community bug reports *and* same-day community fix PRs — a strong signal of adoption. One operational concern: Renovate configuration is broken, halting automated dependency updates until a maintainer intervenes.

## 2. Releases

### v1.92.0 ([release notes](https://github.com/CopilotKit/CopilotKit/releases))
- **Security fix:** Credentialed CORS handling patched — **breaking change**: an explicit origin is now required (#8493). Previously, credentialed requests could proceed without one, a misconfiguration risk.
- **Reliability and layout fixes** across the `runtime` and `react` packages.
- **Migration note:** If your deployment serves credentialed cross-origin requests (e.g., cookie-based auth on the CopilotKit runtime), you must now configure an explicit allowed origin. Wildcard/implicit origin handling will be rejected. Upgrading is recommended for all users due to the security implications.

## 3. Project Progress

**17 PRs merged/closed today.** Notable advances:

- **Documentation overhaul (the "docs stack")** — the flagship effort. [PR #8587](https://redirect.github.com/CopilotKit/CopilotKit/pull/8587) (Cloudflare Agents docs published) closed, and the broader stack is actively updating:
  - [#8438](https://redirect.github.com/CopilotKit/CopilotKit/pull/8438) — API reference (194 pages) + Intelligence (35 pages) synced against source; fixed wrong prop defaults and undocumented props
  - [#8440](https://redirect.github.com/CopilotKit/CopilotKit/pull/8440) — verified all 2,704 unique code blocks compile against what users actually install
  - [#8468](https://redirect.github.com/CopilotKit/CopilotKit/pull/8468) — 431 guides tested end-to-end with a mock LLM + Playwright
  - [#8433](https://redirect.github.com/CopilotKit/CopilotKit/pull/8433) — SEO fixes: 24 pages titled just "Quickstart" now have distinct titles
  - [#8434](https://redirect.github.com/CopilotKit/CopilotKit/pull/8434) — closed Ask AI guard bypasses (single-route mode accepted string-parsed bodies, skipping validation)
- **.NET Agent Framework compatibility restored:** [#8711](https://redirect.github.com/CopilotKit/CopilotKit/issues/8711) closed, fixed by [#8712](https://redirect.github.com/CopilotKit/CopilotKit/pull/8712) (latest Agent Framework lane on .NET 10 now compiles and passes).
- **v2 chat turn display fixed:** [#8674](https://redirect.github.com/CopilotKit/CopilotKit/issues/8674) closed — human-in-the-loop question cards no longer fold away answer text written before them.
- **Svelte port stabilization in flight:** community PRs [#8731](https://redirect.github.com/CopilotKit/CopilotKit/pull/8731) and [#8729](https://redirect.github.com/CopilotKit/CopilotKit/pull/8729) filed today.

## 4. Community Hot Topics

The most active items today cluster around the **new Svelte port** and **multi-framework parity**:

- [Issue #8728](https://redirect.github.com/CopilotKit/CopilotKit/issues/8728) (1 comment, opened today) — Svelte chat goes blank on duplicate message ids. The reporter explicitly thanks the team for shipping `@copilotkit/svelte`, and a community fix ([#8731](https://redirect.github.com/CopilotKit/CopilotKit/pull/8731)) landed within hours.
- [PR #8729](https://redirect.github.com/CopilotKit/CopilotKit/pull/8729) — a contributor fixing the Svelte half of cross-framework drag-and-drop issue #8681, coordinating with the Angular fix (#8685) and crediting the original reporter.
- [PR #8730](https://redirect.github.com/CopilotKit/CopilotKit/pull/8730) — React Native sidebar showing browser-only pages (WebMCP, Inspector), fixing #8684, again crediting the reporter's analysis.

**Underlying need analysis:** The community is signaling strong demand for *first-class non-React support*. Bug reports arrive with cause analysis and same-day fix PRs from different contributors — the Svelte/Angular/Vue/React Native surface is where energy is concentrated right now. There's also an emergent pattern of a "community reporter → community fixer" pipeline, indicating a healthy contributor ecosystem forming around the framework ports.

## 5. Bugs & Stability

Ranked by severity:

| Severity | Issue | Status | Fix Available |
|---|---|---|---|
| **High** | [#8728](https://redirect.github.com/CopilotKit/CopilotKit/issues/8728) — Svelte chat **completely stops rendering** (blank screen) when two messages share an id; React/Vue silently dedupe instead | Open | ✅ [#8731](https://redirect.github.com/CopilotKit/CopilotKit/pull/8731) (open, filed same day) |
| **Medium** | [#8724](https://redirect.github.com/CopilotKit/CopilotKit/issues/8724) — Renovate config invalid (`renovate.json`, invalid `matchManagers` in packageRules[0]); **all dependency-update PRs halted** until fixed | Open | ❌ None yet |
| **Medium (closed)** | [#8711](https://redirect.github.com/CopilotKit/CopilotKit/issues/8711) — CI broken on `main` for .NET Agent Framework latest lane (System.Text.Json 11 / Microsoft.Extensions.AI tool schema failure) | Closed | ✅ [#8712](https://redirect.github.com/CopilotKit/CopilotKit/pull/8712) |
| **Low (closed)** | [#8674](https://redirect.github.com/CopilotKit/CopilotKit/issues/8674) — v2 turn display: rendered tool call (HITL question card/draft) counted as "work," folding preceding answer text | Closed | Presumed fixed in runtime/react fixes |
| **Low** | [#8729](https://redirect.github.com/CopilotKit/CopilotKit/pull/8729) — Svelte drop-zone overlay opens for text drags, discarding dragged text | Fix PR open | ✅ #8729 itself |

Also security-relevant: the Ask AI guard bypass documented in [#8434](https://redirect.github.com/CopilotKit/CopilotKit/pull/8434) (string-parsed request bodies bypassed validation guards) — closed within the docs stack.

## 6. Feature Requests & Roadmap Signals

Signals extracted from today's activity:

- **Svelte parity with React/Vue** — the clearest roadmap signal. Expect the dedupe fix (#8731) and drag-and-drop fix (#8729) in the next `@copilotkit/svelte` patch release, likely 0.1.x+.
- **Cross-framework drag-and-drop** — Svelte (#8729) and Angular (#8685) halves both in flight; full attachment UX parity across frameworks is imminent.
- **Cloudflare Agents integration** — [#8587](https://redirect.github.com/CopilotKit/CopilotKit/pull/8587) (docs published) and [#8588](https://redirect.github.com/CopilotKit/CopilotKit/pull/8588) (interrupt approval via `approvalValues`, built on `@ag-ui/cloudflare-agents` 0.2.0) show deepening AG-UI-protocol-based integration.
- **.NET Agent Framework "latest" support** — now continuously tested ( [#8712](https://redirect.github.com/CopilotKit/CopilotKit/pull/8712) ), suggesting .NET is a supported first-class target going forward.
- **Prediction for next release:** Svelte stability patches + the remainder of the docs stack (SEO, search ranking, quickstarts) + possibly a follow-up hardening release on CORS/Ask AI given the security posture this cycle.

## 7. User Feedback Summary

**Positive signals:**
- Genuine enthusiasm for framework ports: *"First, thanks for the Svelte port. It's been really nice to see it land as `@copilotkit/svelte` 0.1.x"* ([#8728](https://redirect.github.com/CopilotKit/CopilotKit/issues/8728)).
- Reporters are praised for actionable, cause-level analyses (see [#8730](https://redirect.github.com/CopilotKit/CopilotKit/pull/8730) and [#8729](https://redirect.github.com/CopilotKit/CopilotKit/pull/8729) acknowledgments) — indicating a technically sophisticated user base.

**Pain points:**
- **Documentation quality was materially broken**: quickstarts failed "at step 1," 24 pages shared the title "Quickstart," search ranked the wrong pages, and code samples didn't match installed package versions ([#8436](https://redirect.github.com/CopilotKit/CopilotKit/pull/8436), [#8433](https://redirect.github.com/CopilotKit/CopilotKit/pull/8433), [#8440](https://redirect.github.com/CopilotKit/CopilotKit/pull/8440)). The scale of the fix effort implies months of user friction for newcomers.
- **Framework-specific edge cases** (duplicate ids, drag-and-drop semantics) hit users migrating from React to Svelte.
- **Typical use cases observed:** HITL question cards, LangGraph/Vue combos, Cloudflare Agents deployments, React Native chat apps.

## 8. Backlog Watch

Items needing maintainer attention, ranked:

1. **[Issue #8724](https://redirect.github.com/CopilotKit/CopilotKit/issues/8724) — Renovate config broken (opened today).** *Urgent*: all automated dependency updates are stopped. A one-line fix in `renovate.json` (`matchManagers` validation error), but only maintainers can merge it. Every day unfixed delays security/version bumps across ~100+ packages.
2. **The docs stack has been open ~3 weeks** — [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432), [#8433](https://redirect.github.com/CopilotKit/CopilotKit/pull/8433)–[#8438](https://redirect.github.com/CopilotKit/CopilotKit/pull/8438), [#8440](https://github.com/CopilotKit/CopilotKit/CopilotKit/pull/8440), [#8451](https://github.com/CopilotKit/CopilotKit/CopilotKit/pull/8451), [#8468](https://github.com/CopilotKit/CopilotKit/CopilotKit/pull/8468), [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) (all opened Nov 17–19, still open as of today). Given 17 PRs closed today, progress is happening, but the stack is large and review bandwidth may be the bottleneck.
3. **[PR #8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) — Python quickstart fixes, open since Nov 10 (~1 month).** Contains auth-hardening improvements (`single_user=True`, fail-closed `authorization_scope_resolver`) that shouldn't linger; Python users are reading a broken quickstart in the meantime.
4. **[PR #8703](https://redirect.github.com/CopilotKit/CopilotKit/pull/8703) — Omnara staging probe gates (PNI-771), open since Dec 8.** Integration-boundary authentication fix, waiting on review.

**Health verdict:** Active and trending positively — same-day issue-to-fix turnaround on the Svelte port, a proactive security release, and a systematic (almost industrial-scale) docs quality campaign. The two watch items are the Renovate outage and docs-stack review latency, both operational rather than structural risks.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/linqinghao/agents-radar).*