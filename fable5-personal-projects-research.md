# Top Personal Projects Built with Claude Fable 5 — Ranked Research Report

## 1. Methodology

| | |
|---|---|
| **Research date** | 2026-07-05 (all metrics observed this date unless noted) |
| **Model researched** | Claude Fable 5 (`claude-fable-5`), Anthropic's Mythos-class model. GA 2026-06-09 → suspended ~2026-06-12 (US export-control directive) → redeployed ~2026-07-01 |
| **Sources searched** | GitHub (topics, repo pages, README/code verification); Hacker News via Algolia + Firebase APIs (**blocked** by network egress — HN data limited to search-index snippets); Reddit (**blocked**); X/Twitter (primary posts 403; snippets + one full post text recovered via search); Product Hunt (403); Devpost; dev.to / Substack / newsletters; YouTube (403); two curated "awesome" lists (both found to be affiliate/spam); tech press (TechCrunch, Notebookcheck, MMOHuts, digg) |
| **Total candidates examined** | ~60 |
| **Total verified personal projects** | **12** (+1 with verified Fable 5 usage but excluded as commercial) |

**The verified count is 12, not 50.** Reasons: (1) the model has had only ~1.5 weeks of cumulative public availability (launch week + post-redeploy days); (2) the "Fable 5" keyword is heavily polluted by SEO/scam repos — fake "free desktop app" installers piping remote PowerShell scripts, affiliate "awesome" lists, and at least one **fabricated attribution** (an affiliate list credited Fable 5 with `termcraft-3d`, which is actually an unrelated, non-AI, 2-D project by another author); (3) HN, Reddit, X, and Product Hunt block direct fetching from this environment, leaving ~12 plausible candidates unverifiable rather than falsely "verified"; (4) strict criteria (load-bearing Fable 5 + personal, no commercial entity) excluded the single highest-traction candidate.

**Pattern worth knowing:** at this stage of the model's life, almost every verifiable personal project uses Fable 5 as the **build-time coding agent** (the repo was written *by* the model), not as a runtime API dependency. Only Vilvona-AI (runtime default model), t3router (routes the model string in code), and the Prompt Optimizer (targets the `claude-fable-5` API) are runtime/API-level.

## 2. Ranked table (verified projects only)

Rubric: Traction 30% · Novelty of Fable 5 usage 25% · Usefulness 20% · Docs & reproducibility 15% · Recency & momentum 10%. Sub-scores 1–5. No ties.

| # | Project | Builder | Description | What Fable 5 does | Stack | Link | Traction (obs. 2026-07-05) | First seen | Score | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | **LAAS (fable5-world-demo)** | Braffolk | Fully procedural 4×4 km open-world 3D environment in-browser on WebGPU — terrain erosion, ~190k procedural trees, atmosphere, water, zero asset files | Wrote ~99% of the codebase across long autonomous sessions — architecture, all engine/world systems, verification tooling, debugging, docs; runs its own QA (headless runs, screenshot pixel-sampling, GPU profiling, regression tests) | TypeScript, three.js WebGPU, TSL/WGSL, Vite, Playwright | [github.com/Braffolk/fable5-world-demo](https://github.com/Braffolk/fable5-world-demo) | 501★ / 80 forks | 2026-06-12 | **4.60** | Verified |
| 2 | **claude-directory** | pulkitxm | Open-source gallery of 200+ AI-generated UI experiments, each shipping its originating prompt | Generated every project in the gallery ("this whole repo is vibe coded"); `prompt.md` published beside each output | React, TS, Vite, Tailwind, Three.js, GSAP | [github.com/pulkitxm/claude-directory](https://github.com/pulkitxm/claude-directory) | 326★ / 77 forks | 2026-06-10 | **4.25** | Verified |
| 3 | **Rilable** | Riley Brown (@rileybrown) | Open-source iPhone app that builds apps — prompt → live web + iOS apps via cloud sandboxes; own keys, no waitlist | Authored the entire app: "I built it with Fable 5 in 10 prompts (~$210 in tokens)" — builder's own X post. (Runtime "Fable 5" picker option is an Opus 4.8 easter egg) | SwiftUI, Convex, Claude API, Daytona, Chorus | [github.com/rbrown101010/rilable](https://github.com/rbrown101010/rilable) · [X post](https://x.com/rileybrown/status/2064931283403178354) | 149★ / 48 forks | 2026-06-11 | **3.70** | Verified |
| 4 | **Vilvona-AI** | vignesh2027 (student, Chennai) | Self-hosted AI assistant PWA with Tamil & Hindi UI | **Runtime load-bearing**: default model is `anthropic/claude-fable-5` via the user's own API key; leans on the 1M-token context | TypeScript, Swift, Kotlin, PWA | [github.com/vignesh2027/Vilvona-AI](https://github.com/vignesh2027/Vilvona-AI) | 14★ / 1 fork | ≤2026-06-12 | **3.40** | Verified |
| 5 | **Claude Fable 5 Prompt Optimizer** | CheswickDEV | claude.ai Project that rewrites prompts for Fable 5 — 43 source-backed rules, S/M/L/XL complexity routing, API parameter recommendations | Entirely Fable-5-specific: targets `model='claude-fable-5'` with concrete params; documents model-specific behavior (4.x-era CoT phrasing now triggers refusals) | Markdown knowledge files, claude.ai Project | [github.com/CheswickDEV/claude-fable-5-prompt-optimizer](https://github.com/CheswickDEV/claude-fable-5-prompt-optimizer) | 11★ / 0 forks | ~2026-06-09 | **3.20** | Verified |
| 6 | **t3router** | vibheksoni | Rust client for t3.chat exposing 50+ models programmatically | Routes `claude-fable-5` in real code (`send_with_credits("claude-fable-5", ...)`) — one of many models, via t3.chat not the Anthropic API | Rust | [github.com/vibheksoni/t3router](https://github.com/vibheksoni/t3router) | 64★ / 10 forks | 2026-06 (n/c) | **3.00** | Verified |
| 7 | **VibeSDFGIForUnity** | unitycoder | SDF-based global illumination attempt for Unity | Authored the SDFGI implementation — graphics-research-grade codegen | Unity, C# | [github.com/unitycoder/VibeSDFGIForUnity](https://github.com/unitycoder/VibeSDFGIForUnity) | 15★ | 2026-06 (n/c) | **2.90** | Verified |
| 8 | **packet-highway** | shakeebshaan | Live network traffic rendered as 3D vehicles driving behind Windows desktop icons | Built with Fable 5 as coding agent ("built with Anthropic's Claude Fable 5") | JS, C#, PowerShell | [github.com/shakeebshaan/packet-highway](https://github.com/shakeebshaan/packet-highway) | 11★ / 1 fork | 2026-06 (n/c) | **2.85** | Verified |
| 9 | **MechLab** | thebuggeddev | Interactive 3D mechanical-engine learning playground | Codebase "developed using claude fable 5" (README) — build-time agent | Three.js | [github.com/thebuggeddev/mechlab](https://github.com/thebuggeddev/mechlab) | 19★ / 7 forks | 2026-06-12 | **2.65** | Verified |
| 10 | **Cube Basher** | Matt Wolfe (mreflow) | 3D roguelite bullet-hell browser game | "Originally Vibecoded By Matt Wolfe and Claude Fable" (README) | JS, Three.js | [github.com/mreflow/cube-basher](https://github.com/mreflow/cube-basher) | 14★ / 14 forks | 2026-06-11 | **2.60** | Verified |
| 11 | **Backroom-Escape** | StarKnightt | Browser first-person horror game, procedural assets | Built "using three js and claude fable 5" (repo description) — day-1 GA build | Three.js | [github.com/StarKnightt/Backroom-Escape](https://github.com/StarKnightt/Backroom-Escape) | 19★ / 4 forks | 2026-06-10 | **2.45** | Verified |
| 12 | **Fable5_GTA** | Octavious | GTA-style driving game from a single prompt | One-shot generation demo ("single prompt game by fable 5") | JS | [github.com/Octavious/Fable5_GTA](https://github.com/Octavious/Fable5_GTA) | 3★ | 2026-06 (n/c) | **1.80** | Verified |

*(n/c = repo creation date not confirmed; all these were first observed in the June 2026 wave.)*

### Notable exclusion (verified usage, fails "personal")

**World of ClaudeCraft** — 1,461★ / 456 forks (obs. 2026-07-05), the highest traction of any candidate. A browser WoW-Classic-style micro-MMO (9 classes, 3 zones, ~60 quests, 5-player dungeons) vibe-coded with Fable 5 in ~2 days for ~$200; Fable 5 usage confirmed by the creator's own HN comment ("I built this with Fable over a couple of days", [item 48509710](https://news.ycombinator.com/item?id=48509710)) and press coverage. **Excluded** because it's built under Levy Street, a New Zealand AI studio, with a Solana token ($WOC) attached — a commercial entity per the brief. If that rule were relaxed, it would rank #1 on traction. [Repo](https://github.com/levy-street/world-of-claudecraft) · [worldofclaudecraft.com](https://worldofclaudecraft.com)

## 3. Promising but unverified

| Candidate | Link | Why unverified | Follow-up |
|---|---|---|---|
| **CarbonEye** (Gabriel) — photo a product → climate impact in relatable units | [carboneye.app](https://carboneye.app) | Builder's Fable 5 statement only relayed secondhand via a Substack roundup; site 403 to fetcher; no primary post located | Find Gabriel's original post; confirm runtime vs build-time role |
| **architect-loop** (DanMcInerney) — 579★/52f obs. 2026-07-05 | [repo](https://github.com/DanMcInerney/architect-loop) | Fable 5 is inspiration only ("Fable-era process instructions"); tool is model-agnostic — not load-bearing | Check default config |
| **ClaudeCode_GodMode-On** (cubetribe) — 38★ | [repo](https://github.com/cubetribe/ClaudeCode_GodMode-On) | Says "Optimized for Claude Fable 5" but actually runs `/model best` → Opus 4.8 | Re-check next release |
| **fable-mode** (HalalifyMusic 11★; mrtooher 589★) | [repo](https://github.com/HalalifyMusic/fable-mode) | Explicitly does **not** use Fable 5 — recreates its behavior as a system prompt on Opus 4.8 | Out of scope; noted as a common false positive |
| **Show HN: 80 mini-games built with Fable before shutdown** | [HN 48522555](https://news.ycombinator.com/item?id=48522555) | HN blocked (403); title-only evidence; no repo found | Fetch from unblocked network |
| **Show HN: Pacman AI – Generated with Claude Fable 5** | [HN 48484627](https://news.ycombinator.com/item?id=48484627) | HN blocked (403); title-only | Fetch item; locate demo |
| **FablePool** — pool money behind a prompt, Fable builds in public | [HN 48496539](https://news.ycombinator.com/item?id=48496539) | HN blocked; personal-vs-commercial and Fable role unconfirmed | Fetch thread |
| **Spawn 5.0 / "Mantle" physics engine** (@jsnnsa) | via affiliate list only | Sole source is a marketing list whose one testable claim proved **fabricated**; no repo exists | Treat as likely fabricated unless a repo surfaces |
| **Soft-body character rig** (Jason Kneen) | — | Listicle mention only; no primary source | Search builder's X/GitHub |
| **YouTube: "I Built My Entire Design System with Claude Fable 5"** | [video](https://www.youtube.com/watch?v=SrI1XTC7CNc) | YouTube 403; creator and views unconfirmed | Verify creator identity |
| **Fable5-mc / claudecraft clones** (Angais 74★ et al.) | [repo](https://github.com/Angais/Fable5-mc) | No Fable-5 attestation in README/code — possibly riding the naming wave | Read commit history |

## 4. Honest bottom line

**True verified count: 12 of a requested 50.** The gap is structural, not a search failure: Fable 5 had ~3 days of launch-week availability plus ~4 days post-redeploy before this research date, an ecosystem already saturated with SEO spam and at least one outright fabricated attribution, and four major community platforms (HN, Reddit, X, Product Hunt) unreachable for primary-source verification from this environment. Twelve projects with live, quoted, load-bearing evidence beats fifty with invented stars. Re-running this research in 4–6 weeks should meaningfully grow the verified pool, especially on the runtime-API side, which today has exactly one true personal example (Vilvona-AI).
