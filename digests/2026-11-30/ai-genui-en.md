# Generative UI Ecosystem Digest 2026-11-30

> Issues: 11 | PRs: 53 | Projects covered: 4 | Generated: 2026-11-30 07:01 UTC

- [a2ui](https://github.com/a2ui-project/a2ui)
- [OpenUI](https://github.com/thesysdev/openui)
- [json-render](https://github.com/vercel-labs/json-render)
- [CopilotKit](https://github.com/CopilotKit/CopilotKit)

---

## Cross-Ecosystem Comparison

# Generative UI Ecosystem Cross-Project Report — 2026-11-30

## 1. Ecosystem Overview

The generative UI ecosystem is stratifying into three distinct layers: **protocol specifications** (a2ui, now post-1.0 with third-party renderers tracking the spec), **application SDKs** (OpenUI, shipping at high velocity), and **commercial platforms** (CopilotKit, in a pre-launch hardening phase), with library-scale projects like json-render showing no daily activity. All three active projects are converging on the same battlegrounds: MCP as the integration substrate, streaming latency, and the elimination of silent failures in model-driven interfaces. The common constraint is not contribution volume but **maintainer review bandwidth**, and projects are beginning to answer it with AI-assisted review and automated replay testing. Overall, the ecosystem is maturing from "can we render model output" toward "can we guarantee correctness, latency, and honesty of state across heterogeneous hosts."

## 2. Activity Comparison

| Project | Issues (active today) | PRs (updated today) | Release status |
|---|---|---|---|
| **a2ui** | 3 open, 0 closed | 11 (10 open, 1 merged) | No release; next version signal read from PR queue |
| **OpenUI** | 7 open, 0 closed | 25 (10 open, 15 merged/closed) | **3 releases**: `server@0.6.0`, `react-ui@0.20.2`, `react-headless@0.20.2` |
| **json-render** | 0 | 0 | No activity in last 24 hours |
| **CopilotKit** | 1 active, 0 closed | 17 (16 open, 1 closed) | No release; large stacked docs/infra work in flight |

**Contributor signal:** a2ui saw 9+ distinct authors (unusually diverse); OpenUI blends 3 core maintainers at high merge velocity with high-quality external reports; CopilotKit's activity is almost entirely one maintainer's internal audit stack; json-render shows no observable signal.

## 3. Shared Feature Directions

| Direction | Projects | Specific evidence |
|---|---|---|
| **MCP interop as universal substrate** | a2ui, OpenUI, CopilotKit | a2ui fixing transport fragility via `structuredContent` (#4440/#4457); OpenUI shipping dashboard tools over MCP (#1736); CopilotKit building agent-consumable docs surfaces (MCP `get_page`, `llms-full.txt`, #8435) |
| **Eliminating silent failures / honest state** | OpenUI, a2ui | OpenUI: images silently dropped (#1768), false `loaded` state (#1769), query-error display fix (#1747); a2ui: protocol version-mismatch state corruption (#4451), placeholder text polluting agent-facing signatures (#4450) |
| **Streaming latency reduction** | a2ui, OpenUI | a2ui: partial component views for streaming (#4052), async/parallel macro expansion labeled `inference-latency` (#4455/#4456); OpenUI: streamed dashboard tools with `maxDuration=300` (#1716), Autofix self-healing in server 0.6.0 |
| **Testability & stable element identity** | a2ui, OpenUI, CopilotKit | a2ui: `data-a2ui-id` markers for e2e/devtools (#4445/#4449); OpenUI: jsdom testability crash (#1767); CopilotKit: 431 guide pages replayed via Playwright + mock LLM (#8468) |
| **Multi-framework / multi-host reach** | a2ui, OpenUI, CopilotKit | a2ui: React/Angular/TS/Python SDKs + external v1.0 renderer; OpenUI: Chat Completions/AI SDK/LangGraph matrix (+ Agno pending); CopilotKit: Vue/Angular/RN/Slack/Teams + iMessage/WhatsApp/SMS/RCS early access |
| **Schema correctness as the LLM-facing contract** | a2ui, OpenUI, CopilotKit | a2ui #4450 (schema text leakage); CopilotKit #8401 (`convertJsonSchemaToZodSchema` crash); OpenUI #1711 (validation severity semantics) |

## 4. Differentiation Analysis

| Project | Feature focus | Target users | Technical approach |
|---|---|---|---|
| **a2ui** | Protocol correctness, host compatibility, renderer ecosystem | SDK/renderer authors, agent builders needing host-agnostic delivery | Spec-first: version-mismatch enforcement in `web_core`, zero-dependency catalog model decoupling Zod/JSON Schema (#4431), Python agent SDK with async macros |
| **OpenUI** | Application-level velocity: server SDK, self-healing UIs, dashboards, conversations | Full-stack React developers building agentic apps | Server-centric: `openui.chat`/`conversations`/`langgraph` APIs, Autofix on `OpenUIClient`, dashboard tools as framework tools, stacked-PR engineering with Changesets release discipline |
| **CopilotKit** | Enterprise HITL workflows, multi-channel deployment, docs at scale | Enterprise/product teams across frameworks and channels | Platform play: human-in-the-loop as flagship, messaging-channel launch preparation (wait-list funnel #8602), systematic docs/SEO/security audit (1,028 pages, 2,704 code blocks verified) |
| **json-render** | Minimal declarative rendering | Library consumers | Vercel Labs library; no observable movement today |

**Key architectural split:** a2ui is betting on a *protocol* winning (external renderers like `material3-expressive-a2ui` tracking v1.0 are its ecosystem-maturity signal), while OpenUI and CopilotKit are betting on *framework ergonomics and product surface* respectively. a2ui fixes transport-layer fragility; OpenUI fixes in-app behavior; CopilotKit fixes go-to-market readiness.

## 5. Community Momentum & Maturity

- **Most rapidly iterating: OpenUI.** 15 merges and 3 releases in 24 hours, disciplined release hygiene, and a 4-report same-day cluster from an external contributor (synergiator) — the strongest raw throughput in the set.
- **Most contributor-diverse: a2ui.** 9+ authors in one day, with reporters converting directly into fix-PR authors (retz8: issue #4451 → PR #4452). Its bottleneck is review, not contribution — hence the AI-assisted review pilot (#4454).
- **Most introspective: CopilotKit.** One maintainer driving a 9-PR audit; community signal is quiet (1 issue), and the 292-day-old "help wanted" feature request (#3206) plus a 16-day-unreviewed community crash fix (#8401) indicate community bandwidth is being deprioritized vs. launch preparation.
- **Shared friction:** both a2ui (`needs-triage` backlog) and OpenUI (`[needs-linked-issue]` closures leaving well-diagnosed fixes unmerged, e.g., the silent image-loss bug #1768) show that *reviewer-side process*, not contributor supply, is gating throughput.
- **Maturity markers:** a2ui = post-1.0 spec with forming renderer ecosystem; OpenUI = 0.x API-churn phase with migration debt; CopilotKit = product-scale polish (security hardening of a public endpoint, #8434) preceding an apparent commercial push.

## 6. Trend Signals

1. **MCP is the default integration layer — and `structuredContent` is the reliable channel.** a2ui's Claude-for-Android breakage (#4440) is an ecosystem-wide lesson: embedded resources are fragile across heterogeneous clients. Build and test against real hosts, not just the reference client.
2. **Silent failure is the new crash.** The most severe open defects across projects are *degradations that lie* (OpenUI's dropped images and false `loaded` state; a2ui's version-mismatched state). Honest error surfacing is becoming a competitive differentiator, and users explicitly call it out.
3. **Review bandwidth is the ecosystem's limiting reagent — and AI is the emerging answer.** a2ui's AI review pilot and CopilotKit's Playwright + mock-LLM replay of 431 guide pages both scale maintainer attention. Expect triage latency, not feature velocity, to be the health metric to watch.
4. **Latency and self-healing are the UX frontier.** Partial streamed views (a2ui #4052), parallel macro expansion (#4456), and Autofix (OpenUI 0.6.0) all target time-to-first-content and error recovery without a full re-generation round-trip.
5. **Generative UI is leaving the web browser.** CopilotKit's iMessage/WhatsApp/SMS/RCS early-access pages signal cross-channel agent surfaces, while machine-consumable docs (`llms-full.txt`, MCP `get_page`) turn documentation into an API — a dual human/agent audience.
6. **Practical selection guidance:** choose **a2ui** for protocol-level, host-agnostic delivery with a growing renderer ecosystem; **OpenUI** for the fastest-moving application SDK (accepting 0.x churn and the current image-handling defects); **CopilotKit** for enterprise HITL and multi-channel deployment (pending the imminent release cycle the docs blitz implies); **json-render** for minimal declarative rendering, though today's data offers no momentum signal.

---

**Bottom line:** the generative UI space is consolidating around MCP, streaming-first UX, and verifiable correctness — with OpenUI leading on shipping velocity, a2ui leading on spec maturity and contributor health, and CopilotKit positioning for a commercial multi-channel launch. For all three, the next differentiator is maintainer-scale tooling: whoever solves review throughput first converts community enthusiasm into shipped capability fastest.

---

## Per-Project Reports

<details>
<summary><strong>a2ui</strong> — <a href="https://github.com/a2ui-project/a2ui">a2ui-project/a2ui</a></summary>

# a2ui Project Digest — 2026-11-30

## 1. Today's Overview
The last 24 hours saw **14 items updated** (3 issues, all still open; 11 PRs, 10 open and 1 closed/merged), with no new release cut. Activity is healthy and unusually contributor-diverse: at least nine distinct authors (jacobsimionato, gspencergoog, retz8, hualu00, ikymory, dante01yoon, contextablemark, romulloqueiroz, umb0o) touched the repo today. The day's dominant themes are **protocol hardening** (version-mismatch enforcement in `web_core`), **host compatibility** (Claude for Android transport breakage), and **developer ergonomics** (element markers, partial views, async macros). Notably, several bug reporters arrived with fix PRs in the same window — a strong contributor-conversion signal — while many items sit labeled `needs-triage`, suggesting review bandwidth, not contribution volume, is the current bottleneck.

## 2. Releases
No new releases today, and none are listed in the recent release history. Version-signal must therefore be read from the open PR queue, which is accumulating safety fixes and features (see §6).

## 3. Project Progress
- **Closed today:** [PR #4424](https://redirect.github.com/a2ui-project/a2ui/pull/4424) — docs update listing the third-party [`@language-lit/material3-expressive-a2ui`](https://github.com/Language-Lit/material3-expressive-a2ui) renderer as supporting **A2UI v1.0**. Small change, but a meaningful ecosystem-maturity signal: external renderers are tracking the 1.0 protocol.
- **Advancing in review:**
  - [PR #4431](https://redirect.github.com/a2ui-project/a2ui/pull/4431) — zero-dependency catalog model decoupling Zod/JSON Schema from the TypeScript/Web SDK core (`@a2ui/web_core`, `@a2ui/agent`, `@a2ui/react`, `@a2ui/angular`). The largest architectural item in flight.
  - [PR #4456](https://redirect.github.com/a2ui-project/a2ui/pull/4456) — async and parallel macro expansion in the Python agent SDK, implementing issue [#4455](https://redirect.github.com/a2ui-project/a2ui/issues/4455) filed the same day.
  - [PR #4457](https://redirect.github.com/a2ui-project/a2ui/pull/4457) — moves the `a2ui-in-mcpapps` sample to `structuredContent` + `appInfo`, fixing the Claude for Android breakage ([issue #4440](https://redirect.github.com/a2ui-project/a2ui/issues/4440)).
  - [PR #4454](https://redirect.github.com/a2ui-project/a2ui/pull/4454) — pilot workflow for AI-assisted PR code review (Antigravity Managed Agent API), an investment in scaling maintainer review capacity.
  - [PR #4052](https://redirect.github.com/a2ui-project/a2ui/pull/4052) — validated partial component views for streaming (updated today after ~3 weeks open; see §8).

## 4. Community Hot Topics
- **[Issue #4440](https://redirect.github.com/a2ui-project/a2ui/issues/4440) (3 comments — the most-discussed item):** A2UI content delivered as an `application/a2ui+json` *embedded resource* is flattened to plain text by Claude for Android (1.261124.19), leaving the view empty. **Underlying need:** the transport layer must survive heterogeneous MCP clients; relying on `EmbeddedResource` blocks in `CallToolResult.content` is fragile, and `structuredContent` appears to be the reliable channel. A root-cause fix is already proposed in [PR #4457](https://redirect.github.com/a2ui-project/a2ui/pull/4457) (which also corrects `clientInfo` → `appInfo` in `ui/initialize`).
- **[Issue #4451](https://redirect.github.com/a2ui-project/a2ui/issues/4451) (1 comment):** `web_core` applies messages to surfaces created at a different protocol version. Reporter retz8 filed the accompanying fix [PR #4452](https://redirect.github.com/a2ui-project/a2ui/pull/4452) — high-quality, self-contained community contribution.
- **[Issue #4455](https://redirect.github.com/a2ui-project/a2ui/issues/4455):** async `@macro` functions with parallel expansion (labeled `P2`, `inference-latency`). Core contributor jacobsimionato paired it with implementation [PR #4456](https://redirect.github.com/a2ui-project/a2ui/pull/4456) same-day.

**Pattern:** users are stress-testing A2UI against real hosts (Claude for Android, Angular MCP Apps, ADK agents) and contributing fixes rather than just reports — deep engagement, though discussion volume (comments/reactions) remains low; activity is expressed in code.

## 5. Bugs & Stability
| Rank | Issue | Severity | Description | Fix status |
|---|---|---|---|---|
| 1 | [#4451](https://redirect.github.com/a2ui-project/a2ui/issues/4451) | **High** (protocol correctness) | `updateComponents`/`updateDataModel`/`deleteSurface` applied to a surface created at another protocol version — a v0.9 message judged by v1.0 rules (or vice versa) risks mis-rendered or corrupted UI state | Fix PR exists: [#4452](https://redirect.github.com/a2ui-project/a2ui/pull/4452) |
| 2 | [#4440](https://redirect.github.com/a2ui-project/a2ui/issues/4440) | **Medium-high** (host compatibility) | Empty view in Claude for Android; embedded resource flattened to text | Fix PR exists: [#4457](https://redirect.github.com/a2ui-project/a2ui/pull/4457) (samples-level) |
| 3 | [#4450](https://redirect.github.com/a2ui-project/a2ui/pull/4450) | **Medium** (agent-facing quality) | Escaped `${...}` in schema helper template literals leaks literal `${description}` text into `Catalog.toJson()` signatures consumed by LLMs — degrades the agent-facing component contract | Self-contained fix PR |
| 4 | [#4453](https://redirect.github.com/a2ui-project/a2ui/pull/4453) | **Low** (samples only) | ADK SSE sample agents yield each response's text twice (partial + final full event) | Self-contained fix PR |

Additionally, [PR #4454](https://redirect.github.com/a2ui-project/a2ui/pull/4454) references a `v1beta` API-version regression disrupting a weekly CI compliance workflow — internal tooling impact only, no user-facing severity.

## 6. Feature Requests & Roadmap Signals
- **Async/parallel macro expansion** ([#4455](https://redirect.github.com/a2ui-project/a2ui/issues/4455) / [PR #4456](https://redirect.github.com/a2ui-project/a2ui/pull/4456)) — labeled `inference-latency`, already implemented. **High likelihood of inclusion in the next release.**
- **`data-a2ui-id` element markers** ([PR #4445](https://redirect.github.com/a2ui-project/a2ui/pull/4445) web_core/React, [PR #4449](https://redirect.github.com/a2ui-project/a2ui/pull/4449) Angular) — enables tests, devtools, and the A2UI Composer to target rendered elements; cross-cutting DX feature likely to land as a batch.
- **Zero-dependency catalog model** ([PR #4431](https://redirect.github.com/a2ui-project/a2ui/pull/4431)) — a foundational TS SDK refactor; if merged, plausibly a next minor/major version anchor.
- **Partial component views for streaming** ([PR #4052](https://redirect.github.com/a2ui-project/a2ui/pull/4052)) — reduces time-to-first-content in streamed responses.
- **Prediction:** the next version likely bundles the small safety/DX set — #4452, #4450, #4445/#4449, #4456 — with #4431 and #4052 as larger, review-gated items.

## 7. User Feedback Summary
**Pain points reported:** transport fragility across MCP clients (embedded resources flattened on mobile Claude, #4440); protocol-version safety gaps in the renderer core (#4451); streamed content withheld until completion (#4052); no stable element identity for testing/tooling (#4445/#4449); duplicated streaming text in ADK samples (#4453); placeholder text polluting agent-facing signatures (#4450).
**Use cases in evidence:** an Angular MCP Apps library author demonstrating A2UI to mobile users; ADK-based streaming agent builders; latency-sensitive agent-SDK users employing macros; e2e test and Composer tooling authors.
**Sentiment:** constructively positive — friction concentrates at protocol edges and host integration rather than core design, and most reporters convert directly into contributors. No dissatisfaction or churn signals in today's data.

## 8. Backlog Watch
- **[PR #4052](https://redirect.github.com/a2ui-project/a2ui/pull/4052)** (open since 2026-11-08, ~22 days) — validated partial component views; significant streaming UX improvement that received an update today but still awaits merge. Oldest active item; deserves prioritized review.
- **[PR #4431](https://redirect.github.com/a2ui-project/a2ui/pull/4431)** (open since 2026-11-27) — large architectural change to the TS SDK; high review cost, will block the queue if deferred.
- **Triage backlog:** issues [#4440](https://redirect.github.com/a2ui-project/a2ui/issues/4440) and [#4451](https://redirect.github.com/a2ui-project/a2ui/issues/4451) plus PRs [#4452](https://redirect.github.com/a2ui-project/a2ui/pull/4452), [#4453](https://redirect.github.com/a2ui-project/a2ui/pull/4453), [#4450](https://redirect.github.com/a2ui-project/a2ui/pull/4450), [#4449](https://redirect.github.com/a2ui-project/a2ui/pull/4449), and [#4445](https://redirect.github.com/a2ui-project/a2ui/pull/4445) all carry `needs-triage`. With 10 open PRs and low comment traffic, maintainer triage/review throughput is the project's primary constraint right now — a dynamic the proposed AI review pilot ([#4454](https://redirect.github.com/a2ui-project/a2ui/pull/4454)) appears designed to address.

</details>

<details>
<summary><strong>OpenUI</strong> — <a href="https://github.com/thesysdev/openui">thesysdev/openui</a></summary>

# OpenUI Project Digest — 2026-11-30

**Repository:** [thesysdev/openui](https://github.com/thesysdev/openui)

---

## 1. Today's Overview

OpenUI is experiencing a high-activity phase, with 25 PRs updated in the last 24 hours (15 merged/closed, 10 open), 7 open/active issues (0 closed), and 3 fresh package releases published via Changesets. The project's center of gravity today is the `@openuidev/server` SDK: the large refactor-and-features stack ([#1720](https://redirect.github.com/thesysdev/openui/pull/1720) → [#1745](https://redirect.github.com/thesysdev/openui/pull/1745) → [#1707](https://redirect.github.com/thesysdev/openui/pull/1707) → [#1750](https://redirect.github.com/thesysdev/openui/pull/1750)) has landed, culminating in server 0.6.0 with client-side Autofix. Meanwhile, community contributor *synergiator* filed four same-day, high-quality bug reports covering image fidelity, AG-UI protocol compliance, and jsdom testability — accompanied by same-day fix PRs, three of which were closed with a `[needs-linked-issue]` label, leaving those fixes unmerged. Overall project health is strong: core maintainers (AbhinRustagi, ankit-thesys, Aditya-thesys) are merging at high velocity, external contribution quality is high, and the open-issue load is low — though it includes one destructive CLI bug and a silent multimodal data-loss defect.

---

## 2. Releases

Three releases shipped (via the Changesets version PR [#1761](https://redirect.github.com/thesysdev/openui/pull/1761)):

| Package | Version | Type | Change |
|---|---|---|---|
| `@openuidev/server` | 0.6.0 | Minor | Autofix on `OpenUIClient` |
| `@openuidev/react-ui` | 0.20.2 | Patch | Query errors shown in Sources |
| `@openuidev/react-headless` | 0.20.2 | Patch | No code changes (version alignment) |

**`@openuidev/server@0.6.0`** ([#1720](https://redirect.github.com/thesysdev/openui/pull/1720), by AbhinRustagi)
- Adds **Autofix to `OpenUIClient`**: `openui.chat.createAutofix({ library ... })` — surfaced from the server package refactor (feature-folder organization, single build pipeline).
- No breaking changes flagged. Migration note: examples, cookbooks, and the `openui create` template are being migrated off deprecated helpers and hand-written history code onto the new APIs ([#1746](https://redirect.github.com/thesysdev/openui/pull/1746), open); existing code keeps working but should migrate.

**`@openuidev/react-ui@0.20.2`** ([#1747](https://redirect.github.com/thesysdev/openui/pull/1747), by ankit-thesys)
- When a card's query fails, **Sources now shows the query error** instead of the misleading "No rows returned · 0 rows · 0 fields" — the runtime returns a default empty result and records the failure separately; Sources previously read only the empty result.

> Note: [#1707](https://redirect.github.com/thesysdev/openui/pull/1707) (`openui.conversations`, `openui.chat`, `openui.langgraph`) merged 11-29 but does not appear in 0.6.0's changelog — expect it in the next server minor.

---

## 3. Project Progress

**Merged/closed today (15):**

- **Server SDK vertical** (AbhinRustagi) — the day's dominant storyline:
  - [#1720](https://redirect.github.com/thesysdev/openui/pull/1720) — refactor: feature folders, one build, Autofix on the client → **shipped in server 0.6.0**
  - [#1745](https://redirect.github.com/thesysdev/openui/pull/1745) — test coverage for the refactored server package
  - [#1707](https://redirect.github.com/thesysdev/openui/pull/1707) — `openui.conversations` + `openui.chat` + `openui.langgraph` (conversations readable and user-scoped)
  - [#1750](https://redirect.github.com/thesysdev/openui/pull/1750) — full server-stack docs and rewritten `api-reference/server.mdx`
  - [#1761](https://redirect.github.com/thesysdev/openui/pull/1761) — Changesets release PR → today's 3 releases
- **UI fix:** [#1747](https://redirect.github.com/thesysdev/openui/pull/1747) — query errors surfaced in Sources (released in react-ui 0.20.2)
- **Docs/CI hygiene:** [#1728](https://redirect.github.com/thesysdev/openui/pull/1728) — docs lint/format now pass and run in CI; [#1738](https://redirect.github.com/thesysdev/openui/pull/1738) (closed) — Sources docs for the dashboard renderer (split button, inspect mode, popover, All-sources menu), split from merged #1729
- **Examples:** [#1716](https://redirect.github.com/thesysdev/openui/pull/1716) — dashboard tools streamed in `assistant-ui-dashboards` (`maxDuration = 300`); [#1735](https://redirect.github.com/thesysdev/openui/pull/1735) — example bumped to react-ui 0.20.0, fixing a `build-examples` lockfile failure
- **Closed unmerged:** [#1764](https://redirect.github.com/thesysdev/openui/pull/1764), [#1765](https://redirect.github.com/thesysdev/openui/pull/1765), [#1766](https://redirect.github.com/thesysdev/openui/pull/1766) — community fix PRs closed with `[needs-linked-issue]`; their target issues (#1770, #1768, #1769) remain open.

**Open (10), highlights:**

- [#1763](https://redirect.github.com/thesysdev/openui/pull/1763) — LangGraph Autofix + AI SDK conversations; completes the Autofix × conversations matrix across Chat Completions / AI SDK / LangGraph, and fixes a streaming Autofix bug affecting all three SDKs
- [#1736](https://redirect.github.com/thesysdev/openui/pull/1736) — dashboard tools shipped as framework tools or over MCP (`create_dashboard` / `edit_dashboard` / `get_dashboard` owned by the library)
- [#1746](https://redirect.github.com/thesysdev/openui/pull/1746) — cookbooks, Autofix example, and `openui create` template moved onto the new server SDK
- [#1759](https://redirect.github.com/thesysdev/openui/pull/1759) — fixes [#1758](https://redirect.github.com/thesysdev/openui/issues/1758) (CLI folder deletion)
- [#1771](https://redirect.github.com/thesysdev/openui/pull/1771) — fixes [#1767](https://redirect.github.com/thesysdev/openui/issues/1767) (jsdom matchMedia guard)

---

## 4. Community Hot Topics

PR comment counts are unavailable in today's data; issue-level activity ranks as follows:

- [#1687](https://redirect.github.com/thesysdev/openui/issues/1687) (2 comments) — chart axis labels repeating for small decimal values; the longest-running open discussion (since 11-21)
- [#1711](https://redirect.github.com/thesysdev/openui/issues/1711) (1 comment, 1 👍) — `lang-core` excess-args severity semantics
- **The real hotspot is a cluster**: four same-day, unusually detailed reports from synergiator — [#1767](https://redirect.github.com/thesysdev/openui/issues/1767), [#1768](https://redirect.github.com/thesysdev/openui/issues/1768), [#1769](https://redirect.github.com/thesysdev/openui/issues/1769), [#1770](https://redirect.github.com/thesysdev/openui/issues/1770) — each with a matched fix PR filed within hours. The underlying needs:
  1. **Faithful multimodal round-trips** — image parts must survive the trip back to providers (AG-UI `InputContentSchema` compliance)
  2. **Consistent `src` policies across packages** — `react-ui`'s `Image` vs `intelligent-ui`'s `Photo` diverge silently
  3. **jsdom/vitest-testable components** — charts currently crash in standard test environments
  4. **More runnable cookbook examples** for the generative-UI "model-directed typed nodes" pattern
- [#1758](https://redirect.github.com/thesysdev/openui/issues/1758) / [#1759](https://redirect.github.com/thesysdev/openui/pull/1759) (Shinyaigeek) — reflects power users running `openui create .` inside existing repositories with `.git`, `.vscode`, `.claude` present.

---

## 5. Bugs & Stability

Ranked by severity (all 7 open issues are bugs or bug-adjacent; none closed today):

| Rank | Issue | Severity | Description | Fix status |
|---|---|---|---|---|
| 1 | [#1758](https://redirect.github.com/thesysdev/openui/issues/1758) | **Critical (data loss)** | `openui create . --example` deletes `.git`, `.vscode`, `.claude` and other preflight-allowed folders in the current directory | Fix PR [#1759](https://redirect.github.com/thesysdev/openui/pull/1759) **open** |
| 2 | [#1768](https://redirect.github.com/thesysdev/openui/issues/1768) | **High (silent data loss)** | `react-headless` outbound formats (openai, openai-conversation, langgraph) map AG-UI image parts to empty text — providers silently never receive images | Fix attempt [#1765](https://redirect.github.com/thesysdev/openui/pull/1765) closed unmerged; **no active fix** |
| 3 | [#1769](https://redirect.github.com/thesysdev/openui/issues/1769) | High (silent failure + dishonest state) | `intelligent-ui` `Photo` rejects `data:` URIs that `react-ui` `Image` renders, while reporting `data-state "loaded"` for rejected sources | Fix attempt [#1766](https://redirect.github.com/thesysdev/openui/pull/1766) closed unmerged; **no active fix** |
| 4 | [#1767](https://redirect.github.com/thesysdev/openui/issues/1767) | Medium (testing blocker, misleading error) | Charts crash in jsdom — `usePrintContext` calls `window.matchMedia` on every mount, masquerading as "Maximum update depth exceeded" | Fix PR [#1771](https://redirect.github.com/thesysdev/openui/pull/1771) **open** (joseimsss) |
| 5 | [#1711](https://redirect.github.com/thesysdev/openui/issues/1711) | Medium (validation semantics) | `lang-core` reports `excess-args` as a hard error although the element renders fully; per `ValidationError` docs it should be a warning, and it doesn't say what was dropped | No fix PR |
| 6 | [#1687](https://redirect.github.com/thesysdev/openui/issues/1687) | Low-medium (visual correctness) | Chart y-axis ticks print identical labels for small decimals (a 0.005 tick reads `0.01`) due to `numberTickFormatter` rounding | No fix PR |

**Stability read:** No regressions introduced by today's releases; the two most severe items (#1758, #1768) are destructive/silent rather than crash-type, and both predate today's releases. Positive: 2 of the top 4 have open fix PRs from the original reporters — fast community response.

---

## 6. Feature Requests & Roadmap Signals

- **[#1770](https://redirect.github.com/thesysdev/openui/issues/1770)** — illustration-assistant cookbook: model-directed images as typed nodes in composed answers. Signals strong community appetite for **multimodal generative-UI examples**. PR [#1764](https://redirect.github.com/thesysdev/openui/pull/1764) was closed pending issue linkage; a maintained version seems likely.
- **[#1736](https://redirect.github.com/thesysdev/openui/pull/1736)** — dashboard tools as first-class framework tools or over MCP: "apps stop hand-writing `create_dashboard`, `edit_dashboard`, `get_dashboard`." This is the top of the open server stack.
- **[#1763](https://redirect.github.com/thesysdev/openui/pull/1763)** — fills the last two gaps in the SDK capability matrix (Autofix × LangGraph, conversations × AI SDK).
- **[#1063](https://redirect.github.com/thesysdev/openui/pull/1063) / [#1064](https://redirect.github.com/thesysdev/openui/pull/1064)** — Agno AgentOS integration (long-running community contribution).

**Predictions for next releases:**
- **server 0.7.0**: conversations API (#1707, already merged), dashboard tools + MCP (#1736), LangGraph Autofix + AI SDK conversations (#1763)
- **Patches**: react-components for #1767 (if #1771 merges), CLI for #1758 (if #1759 merges), and a react-headless patch restoring image parts (#1768) once a fix is accepted
- 0.20.2's Sources-error fix suggests the "honest error surfaces" theme will continue into the image paths (#1769)

---

## 7. User Feedback Summary

**Pain points (recurring patterns):**
- **Silent failures / dishonest state**: Users explicitly call out "silently degrades" (#1768) and "reports `loaded` for rejected sources" (#1769). The team fixed one instance today (Sources error display, #1747), but the pattern persists in the image-handling paths.
- **Testability**: Unit-testing charts in jsdom requires manual browser-API stubbing and produces a misleading "Maximum update depth exceeded" error (#1767).
- **Validation ergonomics**: `excess-args` hard-fails where docs promise a warning (#1711); chart tick formatting breaks on small decimals (#1687).
- **Workspace safety**: The CLI destroys developer workspaces (`$`create . --example``, #1758) — the only data-loss bug in the tracker.

**Positive signals:**
- Contributors describe the "agent-message surface" and typed-node composed answers as the framework's strongest differentiator (#1770) — genuine enthusiasm for the core value proposition.
- The new server SDK eliminates deprecated helpers and hand-written history code (#1746), reducing boilerplate for downstream users.
- Maintenance velocity is high: examples were updated to released packages within days (#1716, #1735).

**Use cases surfacing:** dashboard agents with long-running tools (`maxDuration = 300`), multimodal assistants with images in composed answers, jsdom/vitest component testing, and scaffolding into pre-existing repositories.

---

## 8. Backlog Watch

Items needing maintainer attention:

- **[#1063](https://redirect.github.com/thesysdev/openui/pull/1063) / [#1064](https://redirect.github.com/thesysdev/openui/pull/1064)** — Agno AgentOS adapter + example, open since **2026-08-24 (~3 months)** yet still receiving updates (2026-11-29). The oldest pending community contribution; needs a review decision.
- **[#1711](https://redirect.github.com/thesysdev/openui/issues/1711)** (open since 11-23) and **[#1687](https://redirect.github.com/thesysdev/openui/issues/1687)** (open since 11-21) — both discussed, both lacking any linked fix PR.
- **[#1768](https://redirect.github.com/thesysdev/openui/issues/1768) / [#1769](https://redirect.github.com/thesysdev/openui/issues/1769) / [#1770](https://redirect.github.com/thesysdev/openui/issues/1770)** — well-diagnosed reports whose fix PRs (#1765, #1766, #1764) were closed unmerged under `[needs-linked-issue]`. With no active fix path, either the PRs should be re-opened/re-submitted or maintainers should commit to their own fixes — the silent image-loss bug (#1768) especially shouldn't linger.
- **Review queue**: [#1736](https://redirect.github.com/thesysdev/openui/pull/1736) (top of the server stack — blocks the vertical's completion), [#1763](https://redirect.github.com/thesysdev/openui/pull/1763), [#1746](https://redirect.github.com/thesysdev/openui/pull/1746), [#1759](https://redirect.github.com/thesysdev/openui/pull/1759), [#1771](https://redirect.github.com/thesysdev/openui/pull/1771).

---

**Health verdict:** 🟢 **Strong.** High merge velocity, disciplined release hygiene (Changesets, CI on docs), stacked-PR engineering culture, and high-quality community contributions. Watch items: the unmerged community fixes for image-part loss, the ~3-month-old Agno stack, and the destructive CLI bug pending merge of #1759.

</details>

<details>
<summary><strong>json-render</strong> — <a href="https://github.com/vercel-labs/json-render">vercel-labs/json-render</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>CopilotKit</strong> — <a href="https://github.com/CopilotKit/CopilotKit">CopilotKit/CopilotKit</a></summary>

# CopilotKit Project Digest — 2026-11-30

---

## 1. Today's Overview

CopilotKit's activity today is high-volume but sharply concentrated: 17 PRs saw updates in the last 24 hours (16 open, 1 closed) against just **1 active issue and 0 new releases**. The dominant thread is a massive, systematically stacked documentation overhaul led by maintainer `tylerslaton` — a 9+ PR audit covering all 1,028 docs pages, with code samples verified against installed packages, 431 guide pages replayed end-to-end via Playwright against a mock LLM, plus SEO and security hardening of the public Ask AI endpoint. Core-code movement is minimal (a single community-submitted JSON-schema crash fix in `packages/shared`), and no user-filed bugs arrived today. Overall health: the project is in an intensive, self-critical "quality/documentation" phase rather than feature delivery — impressive in rigor, but the sole long-running feature request (#3206, open since February) remains untouched, and the closed-out day produced no user-visible release.

---

## 2. Releases

No releases were published in this window, and the repository's release feed shows no recent entries. The scale of the in-flight docs work (stacked PRs, wait-list funnels, channel pages) reads like pre-launch preparation — worth watching for a coordinated release/marketing push once the stack merges.

---

## 3. Project Progress

**Closed in this window (1):**
- [#8591](https://redirect.github.com/CopilotKit/CopilotKit/pull/8591) — Rewrote and shortened the four early-access channel pages (iMessage/WhatsApp/SMS/RCS) that landed in #8580, removing narrative fluff and repetitive "early access" claims.

**Open and advancing (16):** The centerpiece is the docs mega-stack by `tylerslaton`:

| PR | Scope |
|---|---|
| [#8438](https://redirect.github.com/CopilotKit/CopilotKit/pull/8438) | Synced 194 API reference + 35 Intelligence pages against source; no hallucinated APIs found, but newer props were undocumented and one wrong default (`CopilotPopup.clickOutsideToClose`) |
| [#8432](https://redirect.github.com/CopilotKit/CopilotKit/pull/8432) | Site search re-ranking so named pages (e.g., "mastra", "human in the loop", "angular") surface correctly |
| [#8433](https://redirect.github.com/CopilotKit/CopilotKit/pull/8433) | SEO: crawl of 1,029 sitemap URLs found 24 pages all titled "Quickstart"; distinct titles added |
| [#8435](https://redirect.github.com/CopilotKit/CopilotKit/pull/8435) | Agent-facing surfaces (`.md` URLs, `llms-full.txt`, MCP `get_page`) — deploy pages were rendering as a single broken `<Content>` block |
| [#8436](https://redirect.github.com/CopilotKit/CopilotKit/pull/8436) / [#8437](https://redirect.github.com/CopilotKit/CopilotKit/pull/8437) | Content audit of quickstarts, framework landings, runtime pages, feature guides, and Vue/Angular/RN/Slack/Teams pages — several "start from scratch" paths failed at step 1 |
| [#8440](https://redirect.github.com/CopilotKit/CopilotKit/pull/8440) | Verified all 2,704 unique code blocks across 1,028 pages against what readers actually install |
| [#8451](https://redirect.github.com/CopilotKit/CopilotKit/pull/8451) | Site-wide prose unification via a shared style guide across 8 section writers |
| [#8468](https://redirect.github.com/CopilotKit/CopilotKit/pull/8468) | Followed every non-Intelligence guide as a reader (431 pages) with Playwright + mock LLM, fixed what broke |
| [#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486) | Real per-framework quickstarts (Vue/Angular/RN/React SPA × backend); retires misleading framework landings |
| [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) | Preview-only umbrella PR for the full stack (explicitly do-not-merge) |

Other advancing work: [#8602](https://redirect.github.com/CopilotKit/CopilotKit/pull/8602) (early-access wait-list funnel, `ataibarkai`), [#8598](https://redirect.github.com/CopilotKit/CopilotKit/pull/8598) (broken RN bottom-sheet links, community), [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) (Python quickstart + auth hardening), and [#8401](https://redirect.github.com/CopilotKit/CopilotKit/pull/8401) (shared-package bug fix, community).

**Net assessment:** Documentation, onboarding, SEO, and docs-site security advanced substantially; core runtime functionality did not move.

---

## 4. Community Hot Topics

- **[#3206 — Respond to tool call without followUp](https://redirect.github.com/CopilotKit/CopilotKit/issues/3206)** (feature request, "help wanted", **9 comments**, created 2026-02-12, still active today) — the only issue with activity in the window. The requester wants `respond` from `useHumanInTheLoop` to accept `AppendMessageOptions` / optional `followUp`, so they can control the message stream before the agent responds.
  - **Underlying need:** users building approval/rejection workflows want the human's tool response to be the *terminal* action of a turn — the current API forces an agent follow-up, which breaks HITL flows where the human's decision should end the exchange. Nine comments over ~10 months indicate a recurring, unresolved ergonomics gap in one of CopilotKit's flagship features.
- PR comment counts are unavailable in this dataset, but the volume of the docs stack itself (authored across 11-10 → 11-29, all updated today) indicates the maintainer team's internal focus.

---

## 5. Bugs & Stability

No new bugs were reported by users today. All bugs in the window surfaced via **internal audit** and already have fix PRs in flight:

| Rank | Item | Severity | Problem | Fix Status |
|---|---|---|---|---|
| 1 | [#8434](https://redirect.github.com/CopilotKit/CopilotKit/pull/8434) | **High (security)** | Ask AI guard bypass: in single-route mode the runtime accepts `body` as a JSON *string* and re-parses it after the guard checks `messages`/`context`/`tools` — public endpoint also had unbounded cost exposure | Fix PR open (part of docs stack) |
| 2 | [#8401](https://redirect.github.com/CopilotKit/CopilotKit/pull/8401) | **Medium (crash)** | `TypeError: Cannot read properties of undefined (reading '$ref')` in `convertJsonSchemaToZodSchema` on untyped arrays / omitted items in `packages/shared` | Community fix PR open since 11-14, **awaiting merge** |
| 3 | [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) | Medium | Python agent quickstart breaks: missing `azure-identity` import; local example not bound to loopback; shared-app authorization scope too permissive | Fix PR open since 11-10 |
| 4 | [#8468](https://redirect.github.com/CopilotKit/CopilotKit/pull/8468) / [#8436](https://redirect.github.com/CopilotKit/CopilotKit/pull/8436) | Medium (DX) | Multiple quickstart paths (e.g., A2A/AgentCore) fail at step 1; guides audited across 431 pages | Fix PRs in stack |
| 5 | [#8438](https://redirect.github.com/CopilotKit/CopilotKit/pull/8438) | Low | Documented wrong default for `CopilotPopup.clickOutsideToClose`; newer props undocumented | Fix PR in stack |
| 6 | [#8598](https://redirect.github.com/CopilotKit/CopilotKit/pull/8598) | Low | `@gorhom/bottom-sheet` links 404 on two React Native pages | Fix PR open (community) |

**Stability outlook:** good — no crashes/regressions reported by users, and the one runtime crash (#8401) has a fix pending. The security item (#8434) should be prioritized for merge given it affects a public endpoint.

---

## 6. Feature Requests & Roadmap Signals

**Explicit request (only one):**
- [#3206](https://redirect.github.com/CopilotKit/CopilotKit/issues/3206): finer message control on `useHumanInTheLoop`'s `respond()` — optional `followUp` / `AppendMessageOptions`. **Prediction:** with a "help wanted" label, 9+ months of age, and continued comment activity as recently as today, this is a plausible candidate for an API extension in a coming minor release — or at minimum, a maintainer accept/close decision. Moderate confidence.

**Inferred roadmap signals from PR activity:**
1. **Messaging-channel expansion** — early-access pages for iMessage/WhatsApp/SMS/RCS plus a sign-in-gated wait list ([#8602](https://redirect.github.com/CopilotKit/CopilotKit/pull/8602), #8580/#8591) strongly suggest a commercial launch of multi-channel agent deployment.
2. **Agent-consumable docs** — deliberate investment in `.md` URLs, `llms-full.txt`, and MCP `get_page` ([#8435](https://redirect.github.com/CopilotKit/CopilotKit/pull/8435)) signals alignment with the MCP/agent ecosystem.
3. **Framework breadth** — real per-framework quickstarts for Vue, Angular, React Native, and React SPA ([#8486](https://redirect.github.com/CopilotKit/CopilotKit/pull/8486)) signal a push beyond the React core audience.

---

## 7. User Feedback Summary

**Pain points (evidenced in this window):**
- **Docs drift is the #1 friction:** code samples not matching installed packages (2,704 blocks re-verified), quickstarts failing at step 1, site search unable to find named pages, and 24 identically-titled pages confusing search engines. The scale of #8468/#8440 implies real users have been hitting broken onboarding for a while.
- **HITL ergonomics:** users cannot cleanly terminate a tool-call turn without triggering an agent follow-up ([#3206](https://redirect.github.com/CopilotKit/CopilotKit/issues/3206)) — a blocker for approval-style workflows.
- **Smaller frictions:** broken third-party dependency links in React Native docs (#8598), missing Python deps (#8309).

**Use cases observed:** human-in-the-loop approval flows, LangGraph/Python agent stacks, multi-frontend deployments (Vue/Angular/RN/Slack/Teams), generative UI.

**Satisfaction signals:** mixed. Zero new complaints filed today (a quiet, healthy signal), and maintainer self-audits show responsiveness — but the near-10-month-old HITL request and 431 pages of discovered guide breakages suggest documentation quality has been a persistent drag on the onboarding experience.

---

## 8. Backlog Watch

| Item | Age | Concern |
|---|---|---|
| [#3206](https://redirect.github.com/CopilotKit/CopilotKit/issues/3206) | **~292 days** | Oldest active thread; 9 comments, "help wanted", updated today. Needs a maintainer decision — stale feature requests with this much longevity erode contributor trust. |
| [#8401](https://redirect.github.com/CopilotKit/CopilotKit/pull/8401) | 16 days | Community-submitted **crash fix** in `packages/shared` with no recorded review activity — should be triaged ahead of docs work. |
| [#8309](https://redirect.github.com/CopilotKit/CopilotKit/pull/8309) | 20 days | Contains security-relevant Python auth hardening (fail-closed `authorization_scope_resolver`); lingering open PRs on auth patterns are risk. |
| [#8483](https://redirect.github.com/CopilotKit/CopilotKit/pull/8483) + docs stack | 11+ days | A 9-PR stacked chain with a do-not-merge umbrella; every day unmerged increases conflict/staleness risk across the whole stack. Needs a sequential merge plan. |

**Watch item:** the complete absence of releases — if the docs blitz and wait-list funnels are pre-launch work, expect a notable release or announcement cycle once #8432–#8486 land.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/linqinghao/agents-radar).*