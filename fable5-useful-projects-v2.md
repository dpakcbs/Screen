# Fable 5 — What's Actually Useful for Ledger (v2 research)

Research date: 2026-07-05. All GitHub metrics observed that date. This replaces the v1
"top personal projects" list, which optimized for the wrong thing (traction + purity rules →
Three.js demos). This version optimizes for one question: **what helps a one-person
public-markets research system (EDGAR/Yahoo connectors, mandate-driven diligence, provenance-
hardened numerics) get better, cheaper, or more autonomous with Fable 5.**

Two sections: **found** (verified, with sources — nothing fabricated) and **designed**
(original concepts I'm proposing for Ledger — clearly labeled, they don't exist yet).

---

## Part 1 — FOUND: verified projects worth studying or adopting

### Tier 1: Fable 5 in investing workflows (all verified in source/README, all runtime users of `claude-fable-5`)

**1. fadacai-portfolio (PatrickSUDO)** — 95★ · Python · [repo](https://github.com/PatrickSUDO/fadacai-portfolio)
The closest existing analog to Ledger: Claude-Code-based equities+options research and portfolio
management with 7 MCP servers (`sec-edgar-mcp`, `yfinance-advanced`, a live `firstrade-server`),
mandatory falsifiable-thesis documentation, and EV calculations. **The steal:** its skill
frontmatter pins the model per workflow — `skills/portfolio-review/SKILL.md` is literally
`model: claude-fable-5` — and its AGENTS.md defines a cost ladder: Fable 5 ($10/$50, 1M ctx)
reserved for portfolio-review / ev-check / deep briefings; Haiku/Sonnet for mechanical steps;
Opus 4.8 only as fallback when Fable refuses. Your `skills/` directory can adopt exactly this.

**2. dexter (virattt)** — 27.3k★ · TypeScript/Bun · [repo](https://github.com/virattt/dexter)
The big open-source autonomous financial research agent (task planning, self-reflection,
self-validation loops, Financial Datasets API — the same provider you already have an adapter
for). Fable 5 confirmed in `src/utils/model.ts` (`{ id: 'claude-fable-5', displayName: 'Fable 5' }`).
**The steal:** its self-validation loop architecture and tool design for filings research; it's
TypeScript like Ledger, and by the author of ai-hedge-fund.

**3. pyfinagent (pederbkoppang-bit)** — 2★, 1,684 commits · Python/TS · [repo](https://github.com/pederbkoppang-bit/pyfinagent)
Autonomous screening/paper-trading loop. Ignore the star count — its CLAUDE.md contains the most
rigorous Fable 5 adoption writeup found anywhere: *"adopted on QUALITY-FIRST RARE-EVENT roles only:
Layer-3 Researcher + Q/A (`model: fable`, `effort: max`)… PER-TICKER/METERED ROLES STAY OFF FABLE…
Fable 5 silently falls back to Opus 4.8 on cyber/bio prompts (finance unaffected)."* Also a real
trap they hit: if your client's `EFFORT_SUPPORTED_MODELS` map lacks `claude-fable-5`, the effort
param is **silently dropped**. **The steal:** the cost-tiering doctrine — Fable only on rare,
high-stakes verdicts (your `diligence` memo), never on per-ticker fan-out (your `ideas` screener).

**4. swolkov/trading** — 0★, 602 commits · Next.js/TS, IBKR · [repo](https://github.com/swolkov/trading)
Systematic-trading platform whose `scripts/fable5-backtest-audit.ts` streams
`model: "claude-fable-5", max_tokens: 32000` with the framing *"does the edge survive a CORRECTED
backtest?"* before any go-live decision. **The steal:** Fable 5 as an adversarial **auditor** of
your own analysis rather than a signal generator — precisely your HARDENING.md philosophy, applied
at the reasoning layer.

**5. dexter-jp (edinetdb)** — 281★ · [repo](https://github.com/edinetdb/dexter-jp)
Dexter forked onto EDINET (Japan's EDGAR): ~3,800 companies, `get_financials`/`read_filings`/
`company_screener` (100+ indicators). Runs Fable 5 via Claude Agent SDK auth (no API key). **The
steal:** its filings-tool and screener-tool designs are a working blueprint for a filings-native
agent over a regulatory database — the same shape as an EDGAR-native Ledger agent.

**6. ThetaDesk-Agent (vup903)** — 0★, hackathon · Python/FastAPI/ClickHouse · [repo](https://github.com/vup903/ThetaDesk-Agent)
Cash-secured-put screening where factor math lives in ClickHouse and **the LLM never touches raw
market numbers**; `claude-fable-5` writes risk briefs grounded against a 12-document knowledge base
with **schema-required citations** and deterministic fallback templates on API failure. **The
steal:** schema-required citations for your `synthesize` output — a stronger contract than
post-hoc number auditing alone.

**7. ArjunDivecha/News** — 0★ · Python · [repo](https://github.com/ArjunDivecha/News)
Daily report: live Schwab + IBKR holdings, ~800 ETF prices from Yahoo, deterministic analytics,
then `"model": os.getenv("REPORT_MODEL", "claude-fable-5")` synthesizes a PDF. **The steal:** the
shape of your future daily Telegram brief — code computes, Fable narrates, one call a day.

**8. financee (AsherVo)** — 0★ · TS, Claude Agent SDK · [repo](https://github.com/AsherVo/financee)
Paper-trading bot with code-enforced risk: large buys require **independent model sign-off**;
honest backtest caveat ("Claude's training data extends past most backtest windows"). Fable 5
first in its MODELS list, labeled "advanced + expensive". **The steal:** the independent-sign-off
gate — a second fresh-context model approving high-stakes actions.

**9. Trader_IA (nicolaslhote88)** — live IBKR orders behind Telegram human-approval; Fable 5 is one
voter in a GPT-5.5/Grok/Fable consensus, DuckDB as sole P&L source of truth.
[repo](https://github.com/nicolaslhote88/Trader_IA) · **The steal:** multi-model consensus as a
disagreement detector on verdicts, not as an oracle.

*Adjacent:* [cmdrvl/edgar-change-interpreter](https://github.com/cmdrvl/edgar-change-interpreter)
(6★) — a Claude skill for material-change detection in 10-K/10-Q/8-K. Model-agnostic (does NOT
name Fable 5) but topically the closest thing to your `/filing-diff` gap that exists today.

### Tier 2: Harness / cost / verification tooling proven on Fable 5

**architect-loop (DanMcInerney)** — 583★ · MIT · [repo](https://github.com/DanMcInerney/architect-loop)
(v1 mislabeled this "not load-bearing" — corrected: default config is `orchestrator = claude/best`,
documented in-line as "Fable at high effort", with `builders = codex/best:xhigh`.) The
expensive-model-designs / cheap-model-builds loop with **adversarial spec review before any code**,
frozen deterministic acceptance checks, and **fresh-context review** ("same-session review misses"
defects). Claims ~80% Fable-token savings. Directly usable for building Ledger features.

**pxpipe (teamchong)** — 2.8k★ · MIT · v0.7.1 (2026-07-03) · [repo](https://github.com/teamchong/pxpipe)
Local proxy that renders bulky context as compressed PNGs (a dense 1928×1928 image ≈ 92k chars for
~4,761 vision tokens); self-reported 59–70% bill reduction at Fable pricing. **Caveat from their own
README:** lossy — hex-string recall 13/15 on Fable 5, 0/15 on Opus. For Ledger: **never** image
content with tickers-to-quote-back, CIKs, or figures; possibly fine for long qualitative filing prose.
Trial carefully or skip.

**why-was-fable-banned (SihyeonJeon)** — 45★ · MIT · [repo](https://github.com/SihyeonJeon/why-was-fable-banned)
Model-agnostic hard gate: a `PreToolUse` hook blocks all edits until the agent writes a validated
spec (goal, non-goals, ≥2 rejected alternatives, runnable acceptance criteria); "no 'done' without
live acceptance output." The cleanest standalone spec-gate for agentic work on a codebase you
describe as your sole critical system.

**claude-code-eco (sup3x)** — 13★ · [repo](https://github.com/sup3x/claude-code-eco) — output-token
diet with published raw benchmarks: −52% to −73% output tokens, "measured hardest on Fable 5."
Worth stealing the tactics even without installing.

**kpab/claude-fable-5-skills** — 6★ · [repo](https://github.com/kpab/claude-fable-5-skills) — 10
skills operationalizing the official guidance that **prior-model skills are too prescriptive for
Fable 5 and degrade output**. Use as the template when migrating your `skills/*/SKILL.md` files.

**Braffolk's self-QA method** ([fable5-world-demo](https://github.com/Braffolk/fable5-world-demo), 513★) —
domain is 3D graphics, but the verification recipe transfers to Ledger wholesale: deterministic CLI
probes whose outputs gate phase closure · pinned determinism so diffs mean something · **one
regression probe per discovered bug, kept forever** (15+ `tools/probe-*.ts`) · `STATUS.md` as a
rehydration protocol + append-only gotchas journal · `DEVIATIONS.md` for spec-infeasible items ·
human feedback only on what can't be measured. This is your 10-pass HARDENING audit turned into a
permanent, machine-run practice.

### Operational Fable 5 facts (verified from official docs — apply to your skills today)

Source: [prompting Claude Fable 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5), [effort](https://platform.claude.com/docs/en/build-with-claude/effort), [intro page](https://platform.claude.com/docs/en/about-claude/models/introducing-claude-fable-5-and-claude-mythos-5).

1. `output_config: {"effort": "low|medium|high|xhigh|max"}` — default `high`; effort governs ALL
   tokens including tool calls. Official guidance: **`low` for subagents** — i.e., your fan-out
   per-ticker steps, if they ever touch Fable at all.
2. `max_tokens` caps thinking+text combined — set it large (64k) at high effort or you'll truncate.
3. **Refusals are HTTP 200 with `stop_reason: "refusal"`** — not billed if refused before output;
   a server-side `fallbacks` param (beta) can auto-retry on Opus 4.8. Your connector error-envelope
   should treat this as a distinct state, not an error.
4. **Audit your prompts for "explain your reasoning step by step"** — on Fable 5 this can trigger
   the `reasoning_extraction` refusal category. Your `synthesize` prompt scaffold likely contains
   4.x-era phrasing like this; read structured thinking blocks instead.
5. Anti-fabrication line Anthropic reports "nearly eliminated fabricated status reports":
   *"Before reporting progress, audit each claim against a tool result from this session."* Add it
   to every Ledger skill — it composes perfectly with your number-audit layer.
6. **Fresh-context verifier subagents outperform self-critique** (official) — matches
   architect-loop's design and justifies a separate audit pass on diligence memos.
7. Skills written for prior models degrade Fable 5 output — migrate from micromanagement to
   intent + boundaries + verification hooks.
8. Practical 1M-context budget in Claude Code is ~800k tokens after compaction buffer; batch API
   (50% off) + prompt caching (90% off inputs) is the configuration where whole-corpus passes
   become routine. (Snippet-sourced, UNVERIFIED page: developersdigest.tech.)
9. Prices: $10/$50 per M tokens; 1M context; 128k max output. Covered Model: 30-day retention,
   no zero-data-retention.

### Commercial signals (unverified — primary pages fetch-blocked)
Hebbia reports Fable 5 as the top-scoring model on its Financial Services Benchmark (600+ real
IB/PE/credit workflows); IMC Trading's evaluation reportedly had Fable 5 "acing" trading-analysis
evals; NexusTrade published "Fable 5 built me a live options strategy… then got banned" (June 14,
interrupted by the suspension). Consistent across secondary sources; treat as directional only.

---

## Part 2 — DESIGNED: original project concepts for Ledger
**These are my proposals, not found projects.** Each targets a gap you explicitly flagged in
NEEDS-YOUR-INPUT.md, uses a Fable 5 strength no cheaper model has, and respects your provenance
rules. Ordered by leverage.

### D1. `/filing-diff` — the 10-K/10-Q redline agent (your #1 flagged gap)
Fable 5's 1M window is the first context that fits **current 10-K + prior-year 10-K + interim
8-Ks in a single call** (two 10-Ks ≈ 300–600k tokens; budget ~800k practical). EDGAR full text is
free and you already have the connector. Pipeline: deterministic fetch + section-split (Item 1A,
7, 8, footnotes) → one Fable call with schema-required output: `{section, change_type:
added|removed|reworded|renumbered, materiality: ink|amber|faint, before_quote, after_quote,
edgar_url}` → your existing audit layer verifies every quote is a verbatim substring of the source
(same trick as your number audit — fabricated diffs become mechanically impossible). Pin
`model: claude-fable-5` in the SKILL.md frontmatter (fadacai pattern). Cost: ~$3–6/filing-pair at
list, ~half with caching, ~quarter overnight via batch — a rare-event role per the pyfinagent
doctrine, triggered by your monitor's 10-K/10-Q signal.

### D2. `/mgmt-scorecard` — guidance-vs-delivery across 8 quarters (your #2 gap)
You already link each earnings 8-K (Item 2.02). Feed 8 quarters of press releases (~150–300k
tokens) into one Fable call: extract every forward-looking statement with its quote, match against
next-quarter actuals **computed by your engine, not the model**, and score delivery. Output feeds
the management-quality line your diligence memo currently proxies with beat-rate. The model only
pairs quotes with numbers your code supplies — it never computes.

### D3. `discover` mode — full-market EDGAR XBRL screen, built BY Fable 5 under the Braffolk method
You deferred this because XBRL frames are noisy real work. That's exactly the long-horizon agentic
build Fable 5 is differentially good at. The build spec: joins revenue/FCF/margin frames across all
filers, CIK→ticker mapping, mixed fiscal-period normalization — **with the Braffolk discipline**:
a `STATUS.md` rehydration file, deterministic probe scripts as phase gates (`probe-frames-units.ts`,
`probe-fiscal-alignment.ts`, golden-ticker fixtures like AAPL/BRK where you know the right answer),
one regression probe per data gotcha discovered, `DEVIATIONS.md` for infeasible corners. You get
the whole-market screener you wanted plus a permanent regression harness — your 10-pass audit
philosophy running continuously instead of once.

### D4. Diligence red-team — Fable 5 as adversarial auditor on Actionable verdicts only
The swolkov pattern applied to you: whenever `diligence` outputs **Actionable**, a fresh-context
Fable call gets the memo + underlying fact sheet with one job — *"does this thesis survive a
corrected read? Attack the checklist scoring, the valuation assumptions, and the kill-criteria
misses; cite which source number falsifies which claim."* Fresh-context verification is officially
documented as beating self-critique, and Actionable verdicts are rare — so cost is trivially
bounded. Output lands in your research project (`rp`) as timestamped falsifier evidence.

### D5. Customer-concentration extractor (your #3 gap)
Concentration disclosures hide in 10-K footnotes and Item 1A in inconsistent language. Full-text
10-K in one call, schema-required output (`{customer_or_segment, pct_revenue, quote, section}`),
substring-verified quotes, "not disclosed" as a first-class answer. Slots into the fact sheet as
a kill-criteria input.

### D6. Peer read-through memos
Your monitor already tags peer events (`peer of X`, demoted severity). When a peer files an 8-K,
one Fable call: the peer's 8-K + your holding's latest 10-K risk factors → "which specific
disclosed risks does this event activate?" — turning your event feed from awareness into read-
through analysis. Amber-and-above events only, to stay in rare-event cost territory.

### D7. Skill migration pass (cheapest, do first)
Mechanical, high-yield: (a) add the anti-fabrication audit line to every SKILL.md; (b) strip
4.x-era "explain step by step" phrasing (refusal hazard); (c) handle `stop_reason: "refusal"` in
your LLM client with an Opus 4.8 fallback so a diligence run never dies silently; (d) pin models
per skill — `claude-fable-5` on `diligence`/`valuation`/`filing-diff`, cheap models on `screen`/
`comps`/`earnings-delta`; (e) make sure your client's effort-support map includes `claude-fable-5`
or the param silently drops (pyfinagent's trap).

**Cost doctrine for all of the above** (synthesized from pyfinagent + official docs): Fable 5 is a
$10/$50 rare-event instrument. Per-ticker fan-out stays on deterministic code and cheap models
(or your local Qwen). Fable gets: filing-pair diffs, Actionable-verdict red-teams, mgmt scorecards,
and the discover-mode *build* — each individually triggered, cached, and batchable. A realistic
month of D1+D2+D4 on a 10-name portfolio is tens of dollars, not hundreds.

---

## What was wrong with v1, for the record
v1 answered the literal brief (personal-only, traction-ranked, model-string-verified) and produced
demos. The verification work wasn't wasted — the spam map (fake "free desktop app" installers,
the MuAPI affiliate list with a fabricated attribution, README-only "context packer" lures) still
stands and two of those turned up again in this pass. But usefulness-ranked, the real list was the
one above: finance builders quietly pinning `claude-fable-5` to their highest-stakes reasoning
steps, and harness authors turning verification into infrastructure. Nothing in this report is
invented; everything found carries a live link, and everything proposed is labeled as a proposal.
