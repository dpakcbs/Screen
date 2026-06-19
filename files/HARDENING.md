# HARDENING.md — the 10-pass edge-case audit

You asked for ten passes to cover edge cases because this is your sole, critical
public-markets system. This is an honest record of that audit: each pass had a theme,
I read the relevant code looking for ways it could mislead a decision or break, and I
fixed real issues. These were structured passes, not theater — concrete findings below.

**The north star:** no software can guarantee investment outcomes, and data feeds can be
wrong or stale. So the goal of hardening isn't to make the tool "right" — it's to make sure
a *fabricated or mis-scaled number can never silently reach a decision*, that provenance is
always visible, and that the tool fails loudly and safely rather than quietly and wrongly.
Verify anything material against the primary source before you trade on it.

---

## Pass 1 — Input validation, NaN, and divide-by-zero
**Risk:** a malformed value becomes `NaN`/`Infinity` and propagates into a verdict.
**Findings & fixes:**
- New `src/core/num.ts#toNum` — a single robust parser. Rejects `N/A`, `—`, empty, and
  unparseable strings to `null` (→ rule "unknown", never a crash).
- `safeDiv()` returns `null` instead of `Infinity`/`NaN` on a zero/invalid denominator;
  used for FCF yield and elsewhere.
- Every ratio/metric flows through `toNum`, so a stray `null` can't become `0` and silently
  pass a "≥ 0" check.

## Pass 2 — Network resilience & rate limits
**Risk:** a hung or rude fetch storms an upstream API (or SEC) or blocks the UI.
**Findings & fixes:**
- `BaseConnector` already had per-request timeout + one retry; confirmed EDGAR/Yahoo go
  through it (or their own `AbortController` timeout in the Yahoo crumb flow).
- New `mapLimit()` bounds screener concurrency to 5 in-flight requests — protects upstream
  APIs and respects SEC EDGAR's ~10 req/s guidance even when the universe is large.
- Request body cap (1 MB) added to the server to refuse oversized POSTs.

## Pass 3 — Data quality, provenance & unit normalization
**Risk (the big one):** a number is scaled wrong — `"28.4B"` read as 28.4 — and wrecks a valuation.
**Findings & fixes:**
- `toNum` now handles **magnitude suffixes** (K/M/B/T, bn/mn) and **accounting-negative
  parentheses** (`(1,234)` → −1234), plus `$`, commas, `%`, and scientific notation.
- `frac(n, kind)` distinguishes margins (anything >1.5 ⇒ a percent) from ROE/ROIC
  (threshold 2.5, so a legitimate 150%-fraction ROE like Apple's isn't wrongly divided).
- Provenance is preserved end-to-end; the screener/diligence/earnings all show which source
  produced each number, and the LLM layer only restates source-linked figures (Pass 7).

## Pass 4 — Numeric correctness (the math itself)
**Risk:** correct inputs, wrong formula or ordering.
**Findings & fixes:**
- **CAGR ordering bug** — `cagr()` assumed the income series was oldest-first. Sources vary;
  some return newest-first, which **flips the growth sign**. Added `sortChrono()` to order
  statements by any date field before computing growth.
- Valuation clamps in `scenario.ts`: growth is clamped to [−0.95, 5] (so `(1+g)^H` can't go
  complex/NaN when g ≤ −1), and target multiples can't go negative (expand ≥ 0, compress ≤ 0.95).
- CAGR still returns `null` on non-positive endpoints (no imaginary roots).

## Pass 5 — Security & safety
**Risk:** secrets leak, paths escape, or the server is exposed.
**Findings & fixes:**
- **Localhost by default.** The server binds to `127.0.0.1` unless `HOST` is set, so it isn't
  exposed out of the box. For phone access, reach the NUC over Tailscale/VPN.
- **Optional shared secret.** Set `LEDGER_TOKEN` and every page/API request must carry it
  (`?token=` or `X-Ledger-Token`). The dashboard reads it from the URL and keeps it in memory
  only (no localStorage). The server warns loudly if bound to a non-local interface without a token.
- **Path-traversal-safe project IDs** — research-project IDs are sanitised to `[a-z0-9-_]`
  and length-capped, so a crafted id can't escape `data/research-projects/`.
- No secrets are logged or placed in URLs; API keys live only in `.env`.

## Pass 6 — Concurrency & state integrity
**Risk:** a crash mid-write corrupts a saved research project or the watchlist.
**Findings & fixes:**
- **Atomic writes** for research projects: write to a temp file, then `rename()` (atomic on
  the same filesystem). A crash can't leave a half-written JSON.
- Input length caps + array caps on every project field (notes, questions, falsifiers) to
  prevent unbounded growth or abuse.
- No hard deletes — projects are archived, never destroyed.

## Pass 7 — Local-model grounding safety
**Risk:** the LLM hallucinates a number and it looks authoritative.
**Findings & fixes:**
- The model is given a FACTS block and a system prompt requiring it to use only those numbers
  and cite the fact key after each; "(not in data)" when a figure is absent; no price prediction.
- **Output is audited**: `auditNumbers()` extracts every financial-magnitude number ($, %, ×,
  B/M/T) from the model's text and checks it against the allowed structured values (with
  tolerance). Anything untraceable is surfaced as an `unverified` warning in the CLI, the API,
  and the dashboard. Plain integers/years are ignored to avoid false alarms.
- The client never throws — if the model is offline it returns `offline:true` and the UI says so.

## Pass 8 — Mobile / responsive
**Risk:** unusable on the phone you'll actually check it from.
**Findings & fixes:**
- New Screener and Research views use the existing responsive view container; the screener
  table is wrapped in a horizontal-scroll container so it reflows on a ~380px screen.
- Touch targets on strategy chips, forms, and buttons are ≥ 34–40px.
- All modals already scroll; verified the two new views and the synthesize output render in a
  headless 380px-style pass with zero console errors.

## Pass 9 — Error handling & observability
**Risk:** a route throws and the client gets a blank 500.
**Findings & fixes:**
- The server wraps every request; errors return a JSON envelope (`{error}`), never a bare crash.
- Per-name screener failures are caught individually — one bad ticker can't sink the whole screen.
- Sample-mode is now decided by *whether any source returned data*, not just by config, so the
  dashboard always shows either real data or clearly-labelled sample data — never an empty void.

## Pass 10 — End-to-end & regression
**Risk:** the pieces work alone but not together.
**Verification performed:**
- `tsc --noEmit` (strict) clean across the whole project.
- Dashboard `<script>` extracted and `node --check`ed.
- CLI smoke across `catalog/health/ideas/llm-status/synthesize/rp …` (graceful failure on
  blocked network + offline model, as expected in a sandbox).
- Server smoke across `/api/ideas`, `/api/llm-status`, `/api/synthesize`, `/api/research-project`
  (GET + POST create) — all return JSON.
- Two headless jsdom passes: **live mode** (stubbed APIs → screener table, research list +
  project detail, synthesize buttons all render) and **offline mode** (graceful sample
  fallbacks) — both with **zero console errors**. NVDA still reads **Avoid** (insider-dump kill).

---

### What hardening does *not* buy you
- It doesn't make the data correct — verify material figures against the primary source.
- It doesn't make the valuation right — it's a transparent multiple model, not truth.
- It doesn't remove single-system risk — keep a second read on anything that moves real money.
- The local model can summarise grounded facts; it cannot judge. The verdict is your mandate's.
