# Generative UI Ecosystem Digest 2026-12-06

> Issues: 28 | PRs: 45 | Projects covered: 4 | Generated: 2026-12-06 06:31 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## Cross-Ecosystem Comparison

# Generative UI Ecosystem — Cross-Project Comparison Report
**Date: 2026-12-06 | Scope: a2ui, OpenUI, json-render, CopilotKit**

---

## 1. Ecosystem Overview

The generative UI ecosystem is converging on a shared thesis — agent-generated interfaces delivered as portable data contracts — while diverging sharply in execution layer, from protocol specs to application frameworks. All four projects showed elevated activity today with **zero releases cut**, a synchronized pre-release accumulation pattern (OpenUI's 1.3.0 is staged via Changesets PR #1818; json-render has unreleased landed work). Rendering surfaces are expanding beyond the web into native mobile, desktop, and even the terminal. Meanwhile, the defect center of gravity is shifting from protocol/runtime correctness toward production UX ergonomics and the security of peripheral code (cloud templates, CLIs, data models).

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Release Status |
|---|---|---|---|
| **a2ui** | 8 updated, 0 closed | 3 open, 0 merged | None; no release pipeline signal |
| **OpenUI** | 8 updated, 2 closed | 17 updated, 4 merged / 2 closed | None; **1.3.0 staged** via Changesets PR #1818 |
| **json-render** | 2 updated, 1 closed | 11 updated, 1 merged / 2 superseded | None; **release overdue** after merged #523 |
| **CopilotKit** | 10 open, 0 closed | 14 updated, 2 closed* | None; "chat ergonomics" batch pending review |

\* *Merge vs. close status unconfirmed for CopilotKit's two closed PRs.*

**Driver composition is the differentiator:** OpenUI is core-team-driven; json-render's 8 open PRs all come from one external contributor; CopilotKit's burst came from an expert user (8 issues + 7 fix PRs in one day); a2ui's inflow is one systematic auditor plus ecosystem contributors.

---

## 3. Shared Feature Directions

| Direction | Projects | Specific Signals |
|---|---|---|
| **Beyond-web rendering** | a2ui, OpenUI, json-render | a2ui: Delphi/VCL renderer (#4624), .NET SDK (#4510); OpenUI: SwiftUI shipped (#1798), Kotlin/Compose in flight (#1799); json-render: `@json-render/tui` terminal package (#526–#533). CopilotKit is the lone web-only project. |
| **Protocol contracts & host interop** | all four | a2ui's 7-issue Express prompt-contract audit + dual A2A transports; OpenUI Lang adopted by third-party Nuxt framework (#1824); json-render's MCP Apps interop fix (#393/#525); CopilotKit renders A2UI surfaces (#8666). |
| **Long-lived session state** | a2ui, json-render, OpenUI | a2ui RendererState rebuild for reconnect/late-join (#4620); json-render session FSM, Events broker, requestState tokens (SEP-2322); OpenUI query-lifecycle correctness (#1821). |
| **Progressive/streaming rendering** | a2ui, CopilotKit, json-render | a2ui blank-surface-until-`root` (#4627) and streamable-shape prompt steering (#4622); CopilotKit streaming stick-to-bottom and scroll stability (#8669/#8670); json-render streaming TUI CLI. |
| **Error transparency & observability** | a2ui, OpenUI, json-render | a2ui truncation signaling and custom error codes (#4619/#4623); OpenUI Cloud Monitor/Autofix/Debug page (#1816); json-render silent validation failures in #393. |

---

## 4. Differentiation Analysis

The four projects occupy **distinct, largely complementary stack layers**:

- **a2ui — specification layer.** Core artifacts are the model-facing prompt contract and streaming message format; today's progress is prompt/docs/examples plus a *decentralized* renderer matrix (community-built Delphi, .NET, Swift). Target: protocol implementers and agent-framework authors.
- **json-render — rendering library + protocol reference implementation.** Declarative JSON with deepening expression semantics (directives in conditions, `$value`), extending into MCP protocol subpaths (Tasks/Elicitation/Events per SEP-3415) and terminal rendering. Target: power users doing programmatic composition and MCP-first builders.
- **OpenUI — full platform.** First-party unification of web renderers on a shared lang-core runtime, in-house native SDKs, and a cloud reliability product. Target: product teams wanting an end-to-end managed stack; react-lang feature parity is the reference bar.
- **CopilotKit — application/UX framework.** Today's work is exclusively React chat ergonomics (virtualization, scroll, layout); *zero* agent-runtime, AG-UI, or backend defects reported. Target: React developers shipping copilots with HITL workflows.

The layers already interconnect: CopilotKit renders A2UI surfaces, and Nuxt UI GenUI consumes OpenUI Lang as a neutral contract. The key axes of differentiation are **who writes the renderer** (third-party for a2ui vs. first-party for OpenUI) and **where the moat sits** (spec vs. library vs. platform vs. component UX).

---

## 5. Community Momentum & Maturity

- **OpenUI — fastest iteration.** Highest volume (17 PRs), closed an 8-month-old community request end-to-end, same-day security response (#1827 → fix #1826), release automation. Caveats: thin external engagement (reactions ≈ 0), a one-week-unreviewed data-loss fix (#1759), and stacked-PR sequencing risk for 1.3.0.
- **CopilotKit — strongest external expert engagement.** A single user invested a full day in diagnostic-grade issues *and* stacked fixes, benchmarking against Slack/Teams/Discord. Caveats: review backlog (#7971 open 43 days; security-relevant #8309 open 26 days), spam moderation needed.
- **json-render — accelerating but contributor-concentrated.** All 8 open PRs from one author within ~48 hours; power-user loyalty evidenced by #367's resolution after 66 days and three community PR attempts. Caveats: bus-factor and review-concentration risk; #393 at 57 days with zero maintainer response.
- **a2ui — highest-quality inflow, stalled throughput.** Best bug reports in the set (measurements, line references), but 0 closures, 100% `needs-triage`, and a P2 security issue open **101 days** (#2420) — the ecosystem's clearest governance liability.

**Maturity read:** OpenUI leads on engineering discipline, CopilotKit on runtime stability, json-render on spec alignment; a2ui lags on triage capacity despite an expert community.

---

## 6. Trend Signals

1. **Protocol convergence is real and cross-adopting.** Independent standardization (A2UI Express, OpenUI Lang, MCP Apps, AG-UI, A2A transports) plus cross-project consumption (Nuxt → OpenUI Lang; CopilotKit → A2UI) signals "UI as data contract" is becoming the default architecture. Builders should favor spec-agnostic rendering layers; interop will become a purchase criterion.
2. **Surface diversification.** Native (Swift, Kotlin, VCL) and terminal renderers landing in the same 24-hour window implies agents will target whatever surface the user occupies — including CLI-only environments.
3. **Long-lived agent sessions are reaching production.** Reconnect/late-join, state rebuild, event streams, and mid-flight task pausing only become requirements when deployments run long enough to care.
4. **The bottleneck has moved from runtime to UX polish.** Users now benchmark chat behavior against consumer IM at >50-message scale; front-end ergonomics, not agent correctness, is where production pain lives.
5. **Security debt accumulates at the edges.** Today's vulnerabilities sit in templates, CLI scaffolding, and unbounded data models — and aging items (a2ui #2420 at 101 days; CopilotKit #8309 at 26 days) show triage capacity lagging the expanded attack surface.
6. **Power-contractor dynamics.** Outsized value flows through few expert contributors (7-issue, 8-issue, 8-PR single-day batches); review latency is now the primary contributor-retention risk — visible in json-render superseding two community PRs and CopilotKit's stale 43-day PR.

**For developers choosing today:** match the layer to the need — spec/transport → a2ui; MCP-first rendering → json-render; managed platform with native reach → OpenUI; React copilot UX → CopilotKit. Time adoptions around the pending releases, validate MCP host interop before committing (json-render #393 is a live caution), and treat template/CLI code with production-grade security scrutiny.

---

## Per-Project Reports

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui Project Digest — 2026-12-06

## 1. Today's Overview

The a2ui repository saw a moderate-but-concentrated activity day: 8 open issues (0 closed) and 3 open PRs (0 merged) updated within the last 24 hours, with no releases published. Activity was dominated by a single-day burst of 7 high-quality feature/bug reports from contributor **mogera551** (2026-12-05) focused on the Express format's model-facing prompt contract and streaming ergonomics, alongside ecosystem-expansion PRs (Delphi/C++Builder VCL renderer, .NET SDK). Issue quality is notably strong — repros with measurements and file/line references — indicating an engaged expert community. The health concern is throughput: every item in today's set carries `needs-triage`, and a P2 security-relevant bug ([#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420)) has now been open ~101 days without resolution despite renewed activity today.

## 2. Releases

Omitted — no releases in the reporting window (no new versions published; latest release list is empty).

## 3. Project Progress

No PRs were merged and no issues closed today; all progress is in-flight:

- **[PR #4618](https://redirect.github.com/a2ui-project/a2ui/pull/4618)** `fix(swift): publish generated schemas with an atomic rename` — the only bug-fix PR in the set. Fixes a hang where Foundation stages atomic string writes through a protected temp file under the build-tool plugin sandbox, and eliminates partial-file reads by writing UTF-8 bytes to a unique temp file before rename. Small, self-contained, quick-win candidate.
- **[PR #4624](https://redirect.github.com/a2ui-project/a2ui/pull/4624)** `docs(ecosystem): add Delphi & C++Builder Windows VCL v1.0 renderer` (updated today) — adds a native Windows VCL renderer (Win64/Win32/Win64x) for RAD Studio (Delphi 13, C++Builder Clang 20), supporting A2UI v1.0 and dual A2A 1.0 & 0.3 transports.
- **[PR #4510](https://redirect.github.com/a2ui-project/a2ui/pull/4510)** `docs: list A2UI for .NET` — adds an MIT-licensed .NET 8+ SDK (`A2UI.Core`, v1.0 message validation and surface management) to the community directory; open since 2026-12-02.

The clearest area of forward motion is **ecosystem breadth** (renderers/SDKs in Delphi, C++Builder, .NET, Swift), not core protocol code.

## 4. Community Hot Topics

**[Issue #2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420)** (3 comments — most active of the day, updated 2026-12-06) — `web_core`'s `DataModel` accepts unbounded list indices (`/items/999999999`). Sparse JS arrays make the write cheap, but JSON serialization later amplifies the data model massively (measured against built `web_core`). This is a memory-amplification / potential client-DoS vector. The underlying need: **input bounds validation in the core data model**. Reopened discussion after ~3 months suggests renewed urgency.

**The Express prompt-contract cluster** (all by mogera551, 2026-12-05): [#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619), [#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620), [#4621](https://redirect.github.com/a2ui-project/a2ui/issues/4621), [#4622](https://redirect.github.com/a2ui-project/a2ui/issues/4622), [#4623](https://redirect.github.com/a2ui-project/a2ui/issues/4623), [#4626](https://redirect.github.com/a2ui-project/a2ui/issues/4626) (1 comment), [#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627). This reads as a systematic audit and reveals three underlying needs:
1. **Prompt completeness** — rules for statement order, updating already-shown surfaces, and steering models toward streamable message shapes.
2. **Error transparency** — named causes for compiler diagnostics, custom error codes instead of blanket `EXECUTION_ERROR`, and truncation detection.
3. **State replication** — rebuilding `RendererState` for reconnecting/late-joining renderers.

**[PR #4624](https://redirect.github.com/a2ui-project/a2ui/pull/4624)** (updated today) — signals demand for native Windows/desktop renderers beyond web and Swift.

## 5. Bugs & Stability

Ranked by severity:

| Rank | Issue | Severity | Summary | Fix PR? |
|---|---|---|---|---|
| 1 | [#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420) (P2) | **High** — resource amplification, potential DoS | `DataModel` accepts arbitrary list indices; serialization of the sparse array explodes the client data model. Measured with `/items/1000000...`. Open since 2026-08-27. | ❌ No fix PR observed |
| 2 | [#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619) | Medium — silent failure / parser inconsistency | `parseResponse` gives no signal when an Express block is cut off (e.g., model stopped at `max_tokens`), while the stream reader and Direct JSON raise `PARSE_ERROR` for the same text. | ❌ |
| 3 | [#4626](https://redirect.github.com/a2ui-project/a2ui/issues/4626) | Low–Medium — DX, misleading diagnostics | Express errors for check lists missing `?` point at `weight`, argument count, or `@checks.0` instead of naming the actual cause. | ❌ |
| 4 | [#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627) | Low–Medium — UX, blank surface | Express stream reader emits nothing until `root` is read; a streamed answer defining `root` last shows a blank surface until completion (spec/prompt gap). | ❌ |
| — | [PR #4618](https://redirect.github.com/a2ui-project/a2ui/pull/4618) | Swift build stability | Schema generator hang under build-plugin sandbox; partial-file reads. | ✅ Fix PR in flight (open) |

## 6. Feature Requests & Roadmap Signals

Open requests, all fresh (2026-12-05) and `needs-triage`:

- **[#4620](https://redirect.github.com/a2ui-project/a2ui/issues/4620)** — An API call returning the messages that rebuild what a `RendererState` holds, enabling reconnect/late-join for renderers. Architecturally significant for multi-renderer robustness.
- **[#4621](https://redirect.github.com/a2ui-project/a2ui/issues/4621)** — Express prompt rules for changing an already-shown surface (`update=true` or scope without `root`).
- **[#4622](https://redirect.github.com/a2ui-project/a2ui/issues/4622)** — Fix prompt/Basic Catalog examples that lead models to the non-streamed shape (inline `createSurface.components`).
- **[#4623](https://redirect.github.com/a2ui-project/a2ui/issues/4623)** — Let renderer-function implementations choose the `code` of `rendererFunctionResponse.error`.
- **[#4619](https://redirect.github.com/a2ui-project/a2ui/issues/4619)** / **[#4627](https://redirect.github.com/a2ui-project/a2ui/issues/4627)** — Truncation signaling and statement-order rules (see §5).

**Predictions:**
- **Next patch/minor (near-certain candidates):** the prompt/documentation fixes — #4621, #4622, #4627, #4626 — are low-cost, high-impact changes to generated prompts and examples, and #4619's consistent `PARSE_ERROR` is a small parser change. Together they form a coherent "Express reliability" batch.
- **Medium term:** #4623 (error-code API) and #4620 (state-rebuild API) change protocol/API surface and likely need design discussion — plausible next-minor-version headline features.
- **Ecosystem:** expect #4624 (Delphi/VCL) and #4510 (.NET) to merge soon, continuing the renderer-matrix expansion.

## 7. User Feedback Summary

**Pain points (recurring themes):**
- The **model-facing prompt is underspecified**, causing LLMs to emit non-streamed shapes or blank surfaces until generation ends (#4627, #4622) — this strikes at the core "agentic UI" reliability promise.
- **Error opacity**: generic `EXECUTION_ERROR` (#4623), no truncation signal (#4619), and misdirected compiler diagnostics (#4626) make agent-side debugging difficult.
- **No reconnect/late-join story** for renderers (#4620) — a gap for long-lived sessions and multi-device use.
- **Unbounded core data model** (#2420) — a security-relevant stability hole in `web_core`.

**Positive signals:**
- Ecosystem contributors are actively building renderers/SDKs across Delphi/C++Builder (#4624), .NET (#4510), and Swift (#4618), including dual A2A transport support — strong evidence the protocol's extensibility is valued and adoption is broadening beyond web/TypeScript.
- Bug reports include measurements, code links, and structured checklists — a technically sophisticated user base invested in the project's success.

## 8. Backlog Watch

- 🔴 **[#2420](https://redirect.github.com/a2ui-project/a2ui/issues/2420)** — P2 bug, open **~101 days** (2026-08-27 → 2026-12-06), still `needs-triage` despite 3 comments and activity today. The oldest and most severe unaddressed item; needs maintainer triage and a fix (bounds validation on list indices in `web_core`).
- 🟡 **[PR #4618](https://redirect.github.com/a2ui-project/a2ui/pull/4618)** — small, self-contained Swift fix awaiting triage; low-risk merge candidate.
- 🟡 **[PR #4510](https://redirect.github.com/a2ui-project/a2ui/pull/4510)** — open 4 days, docs-only, awaiting review.
- 🟡 **[PR #4624](https://redirect.github.com/a2ui-project/a2ui/pull/4624)** — updated today, awaiting triage/review for the ecosystem directory.
- 🟢 The seven 2026-12-05 issues (#4619–#4627) — awaiting first maintainer response; only [#4626](https://redirect.github.com/a2ui-project/a2ui/issues/4626) has a comment so far. Young, but the batch's coherence warrants a coordinated triage pass.

---
**Health snapshot:** Inflow ✅ strong and high-quality | Triage ⚠️ lagging (100% `needs-triage` in today's set) | Throughput ⚠️ zero closures today | Security 🔴 one aging P2 (#2420) | Ecosystem ✅ expanding multi-language renderer support.

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI Project Digest — 2026-12-06

**Repository:** [thesysdev/openui](https://github.com/thesysdev/openui)

---

## 1. Today's Overview

OpenUI is in a **high-throughput, maintainer-driven phase**, with 17 PRs and 8 issues updated in the last 24 hours — well above typical activity for a project of this scope. The core team (Aditya-thesys, ankit-thesys, zahlekhan, pd-builds) is executing a coordinated platform expansion: the SwiftUI renderer ([#1798](https://redirect.github.com/thesysdev/openui/pull/1798)) landed on `main`, a Kotlin/Jetpack Compose counterpart is in flight, and a major architectural refactor is underway to rebuild all web renderers (Svelte, Vue, Angular) on a shared `@openuidev/lang-core/runtime` ([#1800–#1803](https://redirect.github.com/thesysdev/openui/pull/1800)). A security contributor filed and patched a real vulnerability in the cloud template ([#1826](https://redirect.github.com/thesysdev/openui/pull/1826)) on the same day — an encouraging response signal. With the Changesets release PR ([#1818](https://redirect.github.com/thesysdev/openui/pull/1818)) now open, a versioned release appears imminent, though none was cut today.

---

## 2. Releases

No new releases were published in this window. However, the [Changesets release PR #1818](https://redirect.github.com/thesysdev/openui/pull/1818) ("chore: version packages") was opened on 2026-12-05 — merging it will auto-publish to npm. The docs PR [#1814](https://redirect.github.com/thesysdev/openui/pull/1814) explicitly references "the 1.3.0 web packages," strongly indicating the next release is **1.3.0**, bundling the renderer runtime, native SDKs, and web renderer rebuilds.

---

## 3. Project Progress

**Merged/closed today:**

- **[#1798 — feat(swift-lang): OpenUI renderer for SwiftUI](https://redirect.github.com/thesysdev/openui/pull/1798)** — The headline merge. Adds `packages/swift-lang` with SwiftPM support, reaching react-lang 1.3 feature parity (actions, state, forms, tool queries, errors). This also closed the 8-month-old community request [#393](https://redirect.github.com/thesysdev/openui/issues/393).
- **[#1811 — feat(intelligent-ui-swift): Intelligent UI library for SwiftUI](https://redirect.github.com/thesysdev/openui/pull/1811)** — Native SwiftUI drawing of the Intelligent UI component library, following the merged swift-lang runtime.
- **[#1816 — OpenUI Cloud reliability landing page](https://redirect.github.com/thesysdev/openui/pull/1816)** — New `/cloud/reliability` page covering Monitor, Autofix, and Debug, plus Cloud site navigation.
- **[#1792 — Remove Context7 instructions from docs](https://redirect.github.com/thesysdev/openui/pull/1792)** — Docs now point to the OpenUI agent skill and LLM-friendly docs instead.
- **[#1629](https://redirect.github.com/thesysdev/openui/pull/1629) / [#517](https://redirect.github.com/thesysdev/openui/pull/517)** — A stale bot template-update PR was closed out, and a troll "rewrite in Assembly" PR was rejected.

**Open pipeline (key items):**

- **[#1800 — lang-core renderer runtime](https://redirect.github.com/thesysdev/openui/pull/1800)** + stacked rebuilds: [svelte-lang #1801](https://redirect.github.com/thesysdev/openui/pull/1801) (closes #1465), [vue-lang #1802](https://redirect.github.com/thesysdev/openui/pull/1802), [angular-lang #1803](https://redirect.github.com/thesysdev/openui/pull/1803) — a framework-neutral runtime unifying all web renderers at react-lang feature parity.
- **[#1799 — kotlin-lang (Jetpack Compose renderer)](https://redirect.github.com/thesysdev/openui/pull/1799)** and **[#1825 — intelligent-ui-kotlin](https://redirect.github.com/thesysdev/openui/pull/1825)** — Android expansion, mirroring the Swift track.
- **[#1826 — security fix for the cloud template](https://redirect.github.com/thesysdev/openui/pull/1826)** and **[#1759 — CLI `.git` deletion fix](https://redirect.github.com/thesysdev/openui/pull/1759)** — both awaiting merge.
- **[#1814 — Platforms docs](https://redirect.github.com/thesysdev/openui/pull/1814)** — explicitly marked "merge last," documenting the 1.3.0 stack.

---

## 4. Community Hot Topics

Engagement counts are modest (0–2 comments per item), so "heat" is relative; the notable conversations:

- **[#393 — Native Swift Integration](https://redirect.github.com/thesysdev/openui/issues/393)** (2 comments, closed 2026-12-05) — Filed in March 2026 with `help wanted`, this was the longest-standing community request. Its closure alongside the swift-lang merge signals the backlog is being actively burned down. *Underlying need: native iOS/macOS teams want first-class OpenUI support without a JS runtime.*
- **[#1758 — CLI deletes `.git`](https://redirect.github.com/thesysdev/openui/issues/1758)** (1 comment) — Detailed, high-quality report with a root-cause analysis of `copyDir` in `packages/openui-cli`. *Underlying need: developer trust in the scaffolding CLI.*
- **[#1824 — Add Nuxt UI GenUI to ADOPTERS.md](https://redirect.github.com/thesysdev/openui/issues/1824)** — A third-party generative-UI framework for Nuxt 4 using OpenUI Lang as its rendering contract via `@openuidev/vue-lang`. *Underlying need: OpenUI Lang is being adopted as a neutral standard — a strong ecosystem-validation signal.*
- **[#1820](https://redirect.github.com/thesysdev/openui/issues/1820) / [#1821](https://redirect.github.com/thesysdev/openui/issues/1821)** — Both from the same reporter with minimal repros against lang-core 1.2.1, indicating a power user integrating deeply (see §5).

---

## 5. Bugs & Stability

Ranked by severity:

| # | Issue | Severity | Status / Fix |
|---|-------|----------|--------------|
| 1 | **[#1827](https://redirect.github.com/thesysdev/openui/issues/1827)** — Cloud template mints tokens for a shared global `DEMO_USER_ID` with no per-browser session isolation; `ownsThread` ignores `appId`; Eve overlay uses `auth: none()`; `@OpenUrl` not routed through `safeOpenUrl` | **High (security)** | Fix PR [#1826](https://redirect.github.com/thesysdev/openui/pull/1826) open, filed same day |
| 2 | **[#1758](https://redirect.github.com/thesysdev/openui/issues/1758)** — `openui create . --example` deletes `.git`, `.vscode`, `.claude` and other preflight-allowed entries (data loss) | **High (data loss)** | Fix PR [#1759](https://redirect.github.com/thesysdev/openui/pull/1759) open since 11-29, active today |
| 3 | **[#1821](https://redirect.github.com/thesysdev/openui/issues/1821)** — Query-manager drops a shared response when its initiating statement disappears (deduplication/lifecycle correctness) | **Medium** | No fix PR yet |
| 4 | **[#1820](https://redirect.github.com/thesysdev/openui/issues/1820)** — `jsonToOpenUI` corrupts quoted object keys on round-trip parsing (lang-core 1.2.1) | **Medium** | No fix PR yet |
| 5 | **[#1602](https://redirect.github.com/thesysdev/openui/issues/1602)** — Dashboard charts ignore theme palettes; categorical palettes distributed middle-out | **Low–Medium** | No fix PR yet |
| 6 | [#1822](https://redirect.github.com/thesysdev/openui/issues/1822) — "video" bug with an unfilled template | **Invalid** | Closed same day (noise) |

**Stability read:** No crash/regression storm; the two lang-core correctness bugs (#1820, #1821) landed against the current main commit and may warrant a patch release. The security issue is template-scoped (demo cloud template) rather than core-runtime, limiting blast radius.

---

## 6. Feature Requests & Roadmap Signals

- **Native expansion is clearly the roadmap priority.** Swift shipped this week; **Kotlin/Jetpack Compose** ([#1799](https://redirect.github.com/thesysdev/openui/pull/1799), [#1825](https://redirect.github.com/thesysdev/openui/pull/1825)) is the mirror-image next step and very likely lands in or right after 1.3.0.
- **Unified renderer runtime** (#1800–#1803) is explicitly the 1.3.0 web story — expect svelte/vue/angular rebuilds to ship together once #1800 merges and the stack retargets to `main`.
- **Predictions for the next version:** (1) 1.3.0 cuts once #1800–#1803 and #1814 are sequenced, triggered by merging [#1818](https://redirect.github.com/thesysdev/openui/pull/1818); (2) [#1824](https://redirect.github.com/thesysdev/openui/issues/1824) (ADOPTERS.md) merges quickly as a trivial docs change; (3) [#1826](https://redirect.github.com/thesysdev/openui/pull/1826) security fix likely expedited; (4) chart theming [#1602](https://redirect.github.com/thesysdev/openui/issues/1602) is a plausible dashboard-library improvement, though not yet scheduled; (5) a lang-core patch for #1820/#1821 is possible given both target 1.2.1.

---

## 7. User Feedback Summary

- **Pain points:** The CLI data-loss bug (#1758) is the scariest user-facing issue — losing `.git` on scaffold is a trust-killer, though a fix has been in review for a week. lang-core round-trip parsing (#1820) and query deduplication (#1821) pain points come from a sophisticated user doing deep programmatic integration, suggesting production-like usage of the core, not just the React layer.
- **Positive signals:** The 8-month Swift request (#393) being fulfilled end-to-end (runtime + component library + docs) demonstrates the team ships on long-standing asks. Nuxt UI GenUI's adoption of OpenUI Lang as a rendering contract (#1824) is external validation that the "Lang as neutral protocol" strategy is working.
- **Sentiment balance:** Generally positive and technical; contributor reports are detailed and constructive (Shinyaigeek, longint2, saltcoffee). One low-quality report (#1822) and one troll PR (#517) were dispatched quickly. Reaction counts (all 👍: 0) remain low across the board, indicating engagement is currently concentrated in a small, active contributor group rather than a broad user base.

---

## 8. Backlog Watch

- **[#1759](https://redirect.github.com/thesysdev/openui/pull/1759) (fix for #1758)** — open since 2026-11-29; a high-severity data-loss fix sitting unreviewed for a week deserves prioritization.
- **[#1602](https://redirect.github.com/thesysdev/openui/issues/1602)** — theming request open since 2026-11-10 (~26 days) with only 1 comment; dashboard-library users need brand-consistent palettes.
- **Merge-order coordination** — the stacked chains ([#1800](https://redirect.github.com/thesysdev/openui/pull/1800) → [#1801](https://redirect.github.com/thesysdev/openui/pull/1801)/[#1802](https://redirect.github.com/thesysdev/openui/pull/1802)/[#1803](https://redirect.github.com/thesysdev/openui/pull/1803); [#1799](https://redirect.github.com/thesysdev/openui/pull/1799) → [#1825](https://redirect.github.com/thesysdev/openui/pull/1825); docs [#1814](https://redirect.github.com/thesysdev/openui/pull/1814) "merge last") require disciplined sequencing — a review bottleneck here delays the entire 1.3.0 release.
- **[#1818](https://redirect.github.com/thesysdev/openui/pull/1818) (release PR)** — holds the npm publish; should be merged only after the stacks land to avoid shipping a partial 1.3.0.
- **[#1820](https://redirect.github.com/thesysdev/openui/issues/1820) / [#1821](https://redirect.github.com/thesysdev/openui/issues/1821)** — fresh (2026-12-05), zero comments so far; watch that they don't age into the backlog.

---

**Health verdict:** Strong. High maintainer velocity, modern release automation (Changesets + template bots), fast security response, and visible roadmap execution (web unification + native expansion). Watch items: review latency on the two open bug-fix PRs, and thin external engagement relative to the scale of internal activity.

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

# json-render Project Digest — 2026-12-06

## 1. Today's Overview

The last 24 hours show **high engineering velocity concentrated in pull requests**: 11 PRs updated (8 open, 3 closed) versus only 2 issues updated. Activity is dominated by a single contributor, **lahfir**, who authored all 8 currently-open PRs (#525–#533), spanning three new MCP protocol subpaths (Tasks, Elicitation, Events) and an entirely new terminal UI package (`@json-render/tui`). In parallel, the community-driven feature request [#367](https://redirect.github.com/vercel-labs/json-render/issues/367) reached resolution: the issue was closed alongside three related core PRs (#458, #471, #523), landing `$value` conditions and directive-resolution in comparison operands. No release was cut during the window despite the volume of landed and pending work, suggesting a version bump is imminent. Overall project health: **strong and accelerating**, with maintainer review bandwidth and responsiveness to aging issues as the primary watch items.

## 2. Releases

No new releases in the reporting window. Notably, the closure of #367/#523 and the pending #525 fix imply accumulated unreleased changes — a release is likely due.

## 3. Project Progress

**Closed today (Dec 5–6 window):**
- [PR #523](https://redirect.github.com/vercel-labs/json-render/pull/523) (Railly) — the consolidated implementation closing [#367](https://redirect.github.com/vercel-labs/json-render/issues/367): adds `$value` as a condition source (left-hand side), directive resolution for comparison operands (`eq`/`neq`/`gt`/`gte`/`lt`/`lte`, right-hand side), and fixes repeat-item scope detection (comparison operands, item-relative `$template`) plus `functions` binding in React repeat filters.
- [PR #458](https://redirect.github.com/vercel-labs/json-render/pull/458) and [PR #471](https://redirect.github.com/vercel-labs/json-render/pull/471) (harold18m) — earlier partial implementations of #367 (RHS directives; `$value` source), closed after ~4 weeks, apparently superseded by the more complete #523. Issue #367 closed as resolved.

**Advancing via open PRs (awaiting review):**
- [PR #525](https://redirect.github.com/vercel-labs/json-render/pull/525) — fix for `createMcpApp` schema/description problems reported in #393.
- [PRs #530](https://redirect.github.com/vercel-labs/json-render/pull/530), [#531](https://redirect.github.com/vercel-labs/json-render/pull/531), [#532](https://redirect.github.com/vercel-labs/json-render/pull/532) — new agnostic MCP subpaths: Tasks state machine, Elicitation helpers, Events broker.
- [PRs #533](https://redirect.github.com/vercel-labs/json-render/pull/533), [#526](https://redirect.github.com/vercel-labs/json-render/pull/526), [#527](https://redirect.github.com/vercel-labs/json-render/pull/527), [#528](https://redirect.github.com/vercel-labs/json-render/pull/528) — full `@json-render/tui` stack: schema/catalog/session FSM, immediate-mode layout + 16 widgets + `runTui`, CLI agent example, docs and agent skill.

## 4. Community Hot Topics

- [Issue #367](https://redirect.github.com/vercel-labs/json-render/issues/367) — **most discussed item (5 comments)**, now closed. Author eserdeiro asked for custom `defineDirective` directives to be resolved in conditions (`visible`, `$cond`), noting they already work in props and action params. Underlying need: **uniform expression semantics** — power users composing dynamic UIs shouldn't have to copy directive results into state as a workaround. Resolution took ~66 days end-to-end with three community PR attempts.
- [Issue #393](https://redirect.github.com/vercel-labs/json-render/issues/393) — open since Oct 10, **0 comments**. Detailed report that `createMcpApp` produces broken MCP Apps host integrations. Underlying need: reliable **MCP host interop** (see §5).
- The lahfir PR wave (#525–#533) is itself a signal: highly structured, spec-aware contributions referencing SEP-2322 (MRTR requestState tokens) and SEP-3415 (Events), indicating the project is being positioned as a **reference implementation for emerging MCP extensions**.

## 5. Bugs & Stability

Ranked by severity:
1. **High — [Issue #393](https://redirect.github.com/vercel-labs/json-render/issues/393):** `createMcpApp` passes `catalog.zodSchema()` as the tool input schema, **stripping `state`, `on`, and `watch`** on flat-tree catalogs, accepting unknown props, swallowing validation failures without `isError: true`, and using an over-long default description that hosts truncate — result: "most generated UIs arrive empty or inert in an MCP Apps host." **Fix exists:** [PR #525](https://redirect.github.com/vercel-labs/json-render/pull/525) is open but not yet merged; the issue itself remains open.
2. **Fixed — core condition/scope bugs** (folded into closed [PR #523](https://redirect.github.com/vercel-labs/json-render/pull/523)): repeat-item scope detection missed comparison operands and item-relative `$template` expressions; React repeat filters omitted the `functions` binding. Resolved with today's closures.

No crashes or regressions reported in the window.

## 6. Feature Requests & Roadmap Signals

- **Shipped/pending release:** directives in conditions and `$value` condition sources (#367 → #523).
- **MCP depth** ([#530](https://redirect.github.com/vercel-labs/json-render/pull/530), [#531](https://redirect.github.com/vercel-labs/json-render/pull/531), [#532](https://redirect.github.com/vercel-labs/json-render/pull/532)): long-running task state machines with cooperative cancellation and mid-flight `input_required` pauses; form/URL Elicitation with client capability checks and signed requestState tokens; cursor-indexed event `list`/`poll`/push streams — all as **host-agnostic subpaths**.
- **Terminal rendering** ([#533](https://redirect.github.com/vercel-labs/json-render/pull/533), [#526](https://redirect.github.com/vercel-labs/json-render/pull/526), [#527](https://redirect.github.com/vercel-labs/json-render/pull/527), [#528](https://redirect.github.com/vercel-labs/json-render/pull/528)): a new `@json-render/tui` package with a JSONL session FSM, 16 widgets, `runTui`/`createTestTui`, a streaming agent CLI, and an agent skill file.
- **Prediction for next version:** a core minor release carrying #523 (conditions) is nearly certain; a `@json-render/mcp` patch including #525 (resolving #393) is highly probable given the bug's severity. The TUI package and MCP subpaths are plausible in the same or a follow-up release **if review capacity keeps pace**.

## 7. User Feedback Summary

- **Positive:** eserdeiro explicitly praised the library ("directives have been really useful for us") and requested an extension rather than a fix — the profile of a satisfied power user.
- **Negative:** shteynu's #393 describes a painful real-world failure mode where MCP host integrations silently render empty/inert UIs, with the root cause requiring deep source analysis to diagnose. The lack of any maintainer response on that thread (~2 months, 0 comments) is a satisfaction risk.
- **Contributor dynamics:** harold18m iterated on #367 across two PRs over ~4 weeks; Railly delivered the consolidated landing; lahfir is operating at very high throughput. One caution: community PRs being closed in favor of a later consolidated PR (e.g., #458/#471 → #523) is healthy for code quality but can be a friction point for repeat external contributors.

## 8. Backlog Watch

- [Issue #393](https://redirect.github.com/vercel-labs/json-render/issues/393) — **~57 days open, zero maintainer engagement on the thread**, despite a matching fix PR (#525) now existing. Needs: maintainer confirmation, PR review, and issue closure. This is the clearest backlog liability.
- **Review queue concentration** — 8 open PRs, all from one author, all created within ~48 hours, adding a new package and three new public subpaths. The blast radius if merged hastily is large; sustaining review depth is critical.
- **Historical review latency** — PRs #458 and #471 waited ~4 weeks before closure, suggesting moderate but non-trivial review turnaround for non-core contributors.

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit Project Digest — 2026-12-06

## 1. Today's Overview

CopilotKit shows sustained, high-quality activity in the last 24 hours: **10 active issues (all open) and 14 updated PRs (12 open, 2 closed)**, with **no new releases** published. The day's dominant story is a systematic performance and UX overhaul of the `CopilotChat` component — contributor [gourangasatapathyvit](https://redirect.github.com/CopilotKit/CopilotKit/pull/8667) filed eight deeply-documented issues on virtualization, scroll stability, and input layout, then followed up within hours with a seven-PR stacked fix series (#8666–#8672). In parallel, maintainer-side work continues on a 7-PR documentation overhaul (tylerslaton), showcase/Dojo infrastructure hardening (contextablemark, chang-amy), and dependency-locking for the google-adk showcase. Project health is **good**, with two caveats: a review backlog is accumulating (a 43-day-old community PR, an unmerged docs stack, and a brand-new 7-PR react-core stack), and two off-topic spam issues (#8675, #8676) require moderation.

## 2. Project Progress

**Closed PRs today (2):**
- [#8558](https://redirect.github.com/CopilotKit/CopilotKit/pull/8558) — *fix(dojo): expose staging-only integration previews.* Adds `SHOWCASE_DOJO_PREVIEW_INTEGRATIONS` for listing extra registered integrations on the Railway staging Dojo, with preview entries hidden outside staging and when routing falls back to production.
- [#8646](https://redirect.github.com/CopilotKit/CopilotKit/pull/8646) — *fix(showcase): isolate shared D6 coverage validation.* Decouples the legacy nine-spec coverage check from the D6 harness so unrelated script import failures no longer block coverage gating.

Both advance showcase/Dojo QA infrastructure (data does not distinguish merge vs. close-without-merge, but both target internal quality tooling).

**Advancing (open PRs):**
- **Chat UX/performance stack (react-core):** [#8667](https://redirect.github.com/CopilotKit/CopilotKit/pull/8667) → [#8668](https://redirect.github.com/CopilotKit/CopilotKit/pull/8668) → [#8669](https://redirect.github.com/CopilotKit/CopilotKit/pull/8669) → [#8670](https://redirect.github.com/CopilotKit/CopilotKit/pull/8670) (strict dependency chain: same-frame row layout → resize/rewrap position keeping → streaming stick-to-bottom → light placeholders during scrollbar seek), plus standalone [#8666](https://redirect.github.com/CopilotKit/CopilotKit/pull/8666) (A2UI remount loader), [#8671](https://redirect.github.com/CopilotKit/CopilotKit/pull/8671) (`inputLayout` prop), [#8672](https://redirect.github.com/CopilotKit/CopilotKit/pull/8672) (Page Up/Down scrolling).
- **Docs stack:** [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) (search result ranking by page) remains the bottom of a 7-PR stack, with [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) as an explicit do-not-merge preview of the full stack; [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) (Python quickstart auth/security fix) still pending.
- **Infrastructure:** [#8673](https://redirect.github.com/CopilotKit/CopilotKit/pull/8673) locks google-adk 2.14.0 / google-genai 2.34.0 with hashes for reproducible showcase builds.
- **Community contribution:** [#7971](https://redirect.github.com/CopilotKit/CopilotKit/pull/7971) (langgraph-fastapi-auth starter) received an update but remains unmerged after 6+ weeks.

## 3. Community Hot Topics

Discussion volume is **low in comment count** (every issue has exactly 1 comment — no high-reaction threads), but issue *depth* is unusually high:

- **The gourangasatapathyvit series** ([#8659](https://redirect.github.com/CopilotKit/CopilotKit/issues/8659), [#8660](https://redirect.github.com/CopilotKit/CopilotKit/issues/8660), [#8661](https://redirect.github.com/CopilotKit/CopilotKit/issues/8661), [#8662](https://redirect.github.com/CopilotKit/CopilotKit/issues/8662), [#8663](https://redirect.github.com/CopilotKit/CopilotKit/issues/8663), [#8664](https://redirect.github.com/CopilotKit/CopilotKit/issues/8664), [#8665](https://redirect.github.com/CopilotKit/CopilotKit/issues/8665)) is effectively the hot topic of the day: 8 production-grade bug reports with reproduction steps, DevTools profiling guidance, and root-cause analysis of `CopilotChatMessageView`/TanStack Virtual behavior. **Underlying need:** IM-grade chat ergonomics for long conversations — the contributor explicitly benchmarks against Slack, Teams, and Discord behavior.
- **[#8674](https://redirect.github.com/CopilotKit/CopilotKit/issues/8674)** (v2 turn display folding answer text) indicates v2 adopters are hitting edge cases in `getTurnWork`/`tool-call-layout.ts` — the human-in-the-loop question card and draft renderers being misclassified as "work."
- **Spam pair** ([#8675](https://redirect.github.com/CopilotKit/CopilotKit/issues/8675), [#8676](https://redirect.github.com/CopilotKit/CopilotKit/issues/8676)): off-topic adb/Shizuku content cross-posted from RikkaApps/Shizuku — needs closure and, likely, author moderation.

## 4. Bugs & Stability

Ranked by severity (all reported 12-05/12-06; five of six have fix PRs already filed):

| Rank | Issue | Severity | Impact | Fix PR |
|---|---|---|---|---|
| 1 | [#8660](https://redirect.github.com/CopilotKit/CopilotKit/issues/8660) | **High** | Virtualized list lays rows out a frame late → overlaps/gaps; list's own scroll writes unlock stick-to-bottom. Core rendering correctness for chats >50 messages. | [#8667](https://redirect.github.com/CopilotKit/CopilotKit/pull/8667) |
| 2 | [#8662](https://redirect.github.com/CopilotKit/CopilotKit/issues/8662) | **High** | Bottom-pinned chat jumps/animates/flashes during streaming and on conversation open — visible in the default `autoScroll` path of every chat session. | [#8669](https://redirect.github.com/CopilotKit/CopilotKit/pull/8669) |
| 3 | [#8674](https://redirect.github.com/CopilotKit/CopilotKit/issues/8674) | **Medium-High** | v2 turn display folds/hides answer text written before a renderer-drawn tool call (question card, draft). Content-loss bug for v2 users. | **None yet** |
| 4 | [#8661](https://redirect.github.com/CopilotKit/CopilotKit/issues/8661) | Medium | Rows overlap and view jumps when chat is resized (window drag, dock, maximize) in virtualized conversations. | [#8668](https://redirect.github.com/CopilotKit/CopilotKit/pull/8668) |
| 5 | [#8663](https://redirect.github.com/CopilotKit/CopilotKit/issues/8663) | Medium (perf) | Scrollbar drag through long chats stutters — ~a dozen never-rendered messages mounted per step, at 200–300ms each. | [#8670](https://redirect.github.com/CopilotKit/CopilotKit/pull/8670) |
| 6 | [#8659](https://redirect.github.com/CopilotKit/CopilotKit/issues/8659) | Medium-Low | A2UI surface flashes its loader on every message remount (scroll-back, re-key). | [#8666](https://redirect.github.com/CopilotKit/CopilotKit/pull/8666) |

Notably, **no bugs were reported today against the agent runtime, AG-UI protocol, or backend integrations** — the defect concentration is entirely in the react-core chat UI layer. #8675/#8676 are spam, not defects.

## 5. Feature Requests & Roadmap Signals

Two feature requests, both filed with full checklists and **both already paired with implementation PRs by the same contributor**:

- [#8664](https://redirect.github.com/CopilotKit/CopilotKit/issues/8664) — `inputLayout` option to place chat input *below* the transcript instead of overlaid → PR [#8671](https://redirect.github.com/CopilotKit/CopilotKit/pull/8671).
- [#8665](https://redirect.github.com/CopilotKit/CopilotKit/issues/8665) — Page Up/Page Down in the chat input scrolls the conversation (Slack/Teams/Discord parity) → PR [#8672](https://redirect.github.com/CopilotKit/CopilotKit/pull/8672).

**Prediction:** the next react-core release will likely bundle the full "chat ergonomics" set — #8666–#8672 — as a coherent virtualization/scroll/layout improvement, assuming the stacked PRs survive review. Secondary candidates: the docs stack (#8432 + 6) improving search ranking, SEO, and Python quickstart security guidance; #7971 adding a LangGraph + FastAPI authenticated-agent starter if it gets reviewed; #8673's dependency pinning suggesting a google-adk showcase refresh is being prepared.

## 6. User Feedback Summary

- **Pain points cluster around heavy usage:** long conversations (>50 messages triggers virtualization; several hundred messages with markdown and tool cards makes it worse), streaming-time scroll instability, and resizable/docked chat panels. The 50-message virtualization threshold and TanStack Virtual behavior are a consistent root cause across 5 of 6 bugs.
- **Use cases surfacing:** production apps reading history while drafting replies; docked/maximized chat layouts; A2UI surfaces (cards/forms) in production; v2 chat with custom HITL renderers; Python/LangGraph/FastAPI agents needing user authentication before agent interaction (#7971).
- **Sentiment:** mixed but constructive. Chat UX polish for power users clearly lags the runtime capabilities (zero runtime bugs today is a positive signal), yet the response is notable — a user invested a full day writing diagnostic-grade issues *and* fixes rather than walking away, citing Slack/Teams/Discord as the expected standard. That combination of dissatisfaction and goodwill is a healthy engagement signal.

## 7. Backlog Watch

Items needing maintainer attention, ordered by urgency:

1. **[#7971](https://redirect.github.com/CopilotKit/CopilotKit/pull/7971)** — open **43 days** (since 2026-10-24) with no visible maintainer response; a complete community starter example. Risk of contributor churn.
2. **[#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309)** — open 26 days; includes a **security-relevant** fail-closed `authorization_scope_resolver` example and a missing `azure-identity` dependency for the Python quickstart. Should be prioritized on security grounds.
3. **The new react-core 7-PR stack (#8666–#8672)** — fresh, but stacked PRs bit-rot quickly on fast-moving branches; the explicit "review the last commit only" instructions show awareness of this risk.
4. **Docs stack sequencing** — [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) (19 days open) anchors a 7-PR chain that must merge in order; [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) is a do-not-merge preview that must eventually be closed, not landed.
5. **Spam triage** — [#8675](https://redirect.github.com/CopilotKit/CopilotKit/issues/8675) and [#8676](https://redirect.github.com/CopilotKit/CopilotKit/issues/8676) should be closed/locked promptly to keep the tracker clean.

---

*Data basis: 10 issues and 14 PRs updated within 24h of 2026-12-06; 0 releases. All items linked to github.com/CopilotKit/CopilotKit.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/linqinghao/agents-radar).*