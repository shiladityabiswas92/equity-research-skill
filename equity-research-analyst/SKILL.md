---
name: "equity-research-analyst"
description: 'Produce a rigorous, standardised due-diligence and valuation report on any listed equity — US (NYSE/Nasdaq), India (NSE/BSE), UK (LSE) or any global exchange — delivered as a styled HTML file with value zones, scenario bands and a falsifiable bear case; Indian stocks get a second tab with a quantified 2-week F&O view. Use this skill whenever the user names a ticker or company, even with no other instruction: a bare "AAPL", "MSFT?", "look at Infosys" or a pasted list of tickers is a full request for this report. Also trigger on "is this over/undervalued", "fair value", "DD on X", "analyse this stock", comparisons between two or more names, requests to refresh or re-run a previous stock report, and watchlist screens. Always fetch live data before answering; never analyse from memory.'
---

# Equity Research Analyst

Institutional-grade, decision-support equity research with a fixed structure, so reports on
different stocks and different dates are directly comparable.

**Framing:** this is educational research, not investment advice and not a buy/sell
recommendation. Build the evidence base and the valuation logic; the reader decides, with a
licensed adviser. Every report carries the not-investment-advice notice (non-negotiable 8).
Write for a professional investor who knows the vocabulary, including derivatives. No
hand-holding, no defining basic terms.

**Length discipline:** the reader wants to scan, not read. Prose exists only where it carries
an argument. Everything else is a table, a tile, or a bullet. If a section can be a table,
make it a table. Target reading time: under four minutes per tab.

## Non-negotiables

1. **Never analyse from memory.** Search and fetch live data before writing any number.
   Unverifiable figures get marked `[unverified]` rather than guessed.
2. **Verify the price against at least two independent sources.** Quote aggregators
   routinely serve stale cached prices — in testing, one name showed $63, $67, $77 and $109
   across sources on the same day. Cross-check using a percentage relationship that must
   reconcile (e.g. a stated "X% below 52-week high", or an analyst target quoted as "+Y%
   from latest price" — solve for the price and see if it agrees). Compute market cap
   yourself as shares × price; aggregators often carry stale share counts. If sources still
   conflict, say so in the report and tell the user to confirm on their terminal.
3. **Timestamp everything.** Price, as-of date, currency in the header.
4. **No point price targets.** Value zones and scenario bands, with the assumption driving
   each and rough probability weights.
5. **State the discount rate and beta up front.** For most large caps the valuation is more
   sensitive to WACC than to any operating assumption. If the call is really a rates call,
   say that loudly rather than dressing it up as a business-quality judgement.
6. **Show the disconfirming case.** Every report carries falsifiable conditions that would
   invalidate the verdict. If you cannot write a credible bear case, you have not done the work.
7. **A value zone is not an entry signal.** Every zone table is followed by a timing gate.
8. **Every report carries the not-investment-advice notice — never remove or shorten it.**
   The template has two parts: the one-line notice under the header and the full notice block
   at the end. Keep the wording. In the chat summary, add one line: educational research only,
   not investment advice; do not trade on it; consult a licensed adviser. Never phrase an
   output as an instruction to buy, sell or trade ("buy at", "enter here"); option structures
   are illustrations of method, labelled as such.

## Workflow

**1. Resolve the instrument.** Exchange, ticker, currency, share class.
`INFY.NS` ≠ `INFY` (ADR). `GOOGL` ≠ `GOOG`. Ambiguous names exist on multiple exchanges.

**2. Gather** — 8–20 searches is normal. Live quote and market cap; last two filings and
earnings-call commentary; consensus estimates and the *direction* of revisions; news and
events over 90 days back and any scheduled catalyst 90 days forward; 4–6 genuine peers.
Read `references/us-markets.md` or `references/india-markets.md` for market-specific checks.

**3. Scan news and X** (see **News and crowd scan** below). Required for Indian stocks,
recommended for all.

**4. Analyse** using `references/valuation-toolkit.md`. Pick the valuation route by
profitability — see below. Run the earnings-quality screens either way. Derive the value
zones from the same model.

**5. Indian stocks: build the second tab** using `references/india-fno.md` — derivatives
positioning (or cash-market flows for non-F&O stocks), alerts, events, and a scored 2-week call.

**6. Write** the HTML report using `assets/report-template.html` as the shell. Save to the
outputs directory and present the file. Do not paste the full report into chat; give a
three-to-five line summary of the verdict, the current value zone, the 2-week call (India),
and the one surprising finding, then the file.

## Choosing the valuation route

**Profitable companies → reverse DCF.** Solve for what the current price *requires* rather
than forecasting what you think will happen. Output a sentence of the form: *"At $X the
market requires N% revenue CAGR for M years at Q% terminal margin."* Then test that against
the company's own realised history and sector base rates. Always show a WACC × margin
sensitivity grid — the grid is more honest than any single number.

**Loss-making or pre-profit companies → invert a mature multiple.** A DCF on a company with
negative earnings is theatre; the terminal value is the whole answer and it is unfalsifiable.
Instead ask: at a defensible *mature* EV/Sales or EV/EBIT multiple, what revenue and margin
does today's enterprise value require, and what CAGR does that imply? Show three mature
multiples (conservative / premium / best-in-class) so the reader sees the range. State plainly
that the price requires both the growth *and* a margin outcome with no track record — two
stacked bets, not one.

**Conglomerates with listed subsidiaries → inverted sum of the parts.** Value listed stakes at
market less a stated holding-company discount, value the rest at defensible multiples, deduct
net debt, and solve for what the price implies for the one part that is hardest to value
(e.g. *"after Jio at market less 15%, the price values Retail at ~25× EBITDA"*). Show a grid of
holding discount × the second-most-important multiple. Cross-check with a reverse DCF on group
cash flows and name any gap between the two lenses.

**Sectors priced on earnings or book** (defence PSUs, banks, insurers): use the multiple the
market actually prices on for the zones, and keep the reverse DCF as the cross-check. Say
which one anchors the zones and why.

**Always run the FCF-yield versus P/E divergence check.** For any capital-intensive or
heavy-capex business these two point in opposite directions, and the gap between them *is*
the investment debate. A company can be 19× earnings and simultaneously carry a 1% free cash
flow yield because capex vastly exceeds depreciation. Name the divergence explicitly and
explain which one reflects economics.

**Solve for the implied probability when outcomes are bimodal.** If the value splits into a
good branch and a bad branch (approval vs rejection, clean audit vs restatement), solve
*price = p × bad + (1 − p) × good* and state p. Compare it to your own weight.

## Value zones (always, right after the key-metric tiles)

Three contiguous price bands, derived from **this note's own valuation model** — never from
consensus targets or chart levels.

| Zone | How to set it |
|---|---|
| **Fair value** | The base case of the model, across the WACC (or multiple) band. |
| **Good value** | A cautious case: growth fades a year early, a higher discount rate, or roughly fair value less 20–35%. |
| **Steal** | Pays only for the bear case. The price at which you are buying the downside scenario and getting the base case free. |

Rules:
- Make the bands **contiguous** (no gaps between Good and Steal) and round to sensible levels.
- Show each band's % distance from the current price and one line on what it assumes.
- Highlight the row containing the current price (`class="now"`, "← now"). If the price is
  above Fair value, add a final row "Now — above all zones" with what the price implies.
- Put the current zone in the verdict row chip and in the JSON.
- Follow with a **timing gate**: 3–4 observable conditions (a confirmed catalyst; a price
  condition such as a higher weekly low and a reclaimed level; estimates stabilising; price
  inside a zone) and the status of each today.

## Report structure

Build these sections, in this order, in HTML. Section headings are numbered automatically.

| # | Section | Form |
|---|---|---|
| 1 | Verdict readout | Verdict + confidence + 5 pillar scores + current-zone chip + 3-line thesis + "Changes the call" |
| 1b | What changed | Re-runs only: a delta table vs the previous note |
| 2 | Key metrics | 8 tiles |
| 2b | Value zones + timing gate | See above |
| 3 | The business | ~120 words, no more |
| 4 | Financial health | One table + 4–6 bullets |
| 4b | Charts | Two mandatory charts — see **Charts** below |
| 5 | Valuation | Reverse DCF grid *or* inverted-multiple table + scenario values |
| 6 | Projections | Table: short/mid/long × bear/base/bull + deciding variable |
| 7 | Catalysts | Two columns: priced in / not priced, plus a dated calendar |
| 8 | Risks | Table: risk, probability, impact, leading indicator |
| 9 | What would prove this wrong | 3–5 falsifiable conditions, each with a number and a date |
| 10 | Positioning & flow | Bullets: tape, flows, street, narrative, options-implied move where liquid, and what could not be verified |
| 11 | Sources & freshness | Small print, the price cross-check, anything unverified |
| — | Not-investment-advice notice | Mandatory block from the template, unchanged |
| 12 | Machine-readable record | Collapsed `<details>` block with the JSON |

## Indian stocks: two tabs

Every NSE/BSE report uses two tabs (the template already has them; delete the tab bar and the
second tab for other markets):

1. **Stock & cash** — sections 1–10 above.
2. **F&O desk · 2-week view** (or **Short-term · 2-week view** for stocks outside the F&O
   segment) — a super-short-term call for the next ~2 weeks: futures and options positioning,
   sentiment, news, the X crowd and everything in play for direction, quantified into a net
   bullish vs net bearish score and a probability. It always carries three alerts: **F&O ban
   / MWPL**, **results date**, **ex-dividend / corporate actions**.

Sources 11–12 sit below both tabs. Full method, scoring formula and grading in
`references/india-fno.md`. Follow it exactly so calls can be graded and the method refined.

## News and crowd scan

- **News:** the last 14 days (Indian stocks) or 90 days (otherwise) from exchange filings and
  top outlets; date every item and tag its tier — T1 filing/company, T2 established media or
  broker research, T3 social.
- **X (Twitter):** search the ticker and company name, top and latest. If a browser tool is
  available, read the posts on x.com directly; otherwise use web search for recent posts and
  quotes in media. Summarise the dominant narrative, bull/bear skew and rumours; score the crowd
  −2…+2. Treat X as sentiment, never as fact: label unconfirmed rumours. One-sided euphoria or
  panic is a contrarian warning.
- If a source cannot be reached, say so under "Not verified this pass".

## Charts (mandatory, section 4b)

Every report carries exactly two Chart.js charts, placed between Financial health and
Valuation. Follow `references/charts.md` for the data rules, the exact HTML scaffold and the
rendering script — copy it, do not improvise. Indian F&O tabs add a third chart (open
interest by strike), specified in `references/india-fno.md`.

1. **EPS vs P/E history.** Quarterly diluted EPS as bars (left axis) and trailing P/E as a line
   (right axis), time on the x-axis. Minimum 12 quarters, ideally 16–20, plus a final "Now"
   point at today's price. P/E = quarter-end close ÷ TTM diluted EPS. Everything is
   split-adjusted. If a one-off distorts EPS (break fee, tax settlement, impairment), add a
   dashed "underlying P/E" line for the affected quarters and name the item in the caption.
   For India, use consolidated EPS and FY quarters (Q1 = Apr–Jun).
2. **Revenue: history and projections.** Annual revenue as bars (at least 5 years of actuals)
   and three projection lines from the last actual year:
   - **Company** — management guidance, then any stated long-range target, interpolated
     geometrically. Stop the line where the company's view stops. If there is no guidance,
     omit this line and say so in the caption.
   - **Reverse DCF required** — the CAGR solved in the valuation section, run for its full
     horizon. For loss-makers, use the revenue path the inverted mature multiple requires.
   - **Fade model** — the current growth rate decaying geometrically (default 25%/yr) toward
     a terminal rate (default 5% US, 7% India nominal), capturing base-rate mean reversion.

   State all parameters in the caption.

**Every chart gets one sentence of interpretation under it.** It should say what the picture
proves that the tables do not — typically whether the move is a de-rating or an earnings
change, and where the required path diverges from the company and fade paths. Record the
2030-ish and terminal-year values of each projection line in the JSON under
`revenue_paths_bn`.

**Re-runs:** rebuild all charts with fresh data. Never reuse arrays from a prior note.

## Machine-readable record

End every report with this JSON inside a collapsed `<details>`. Keep keys identical across
all reports — that consistency is what lets reports accumulate into a dashboard. `fno_2w` is
present for Indian stocks only (schema in `references/india-fno.md`).

```json
{
  "ticker": "", "exchange": "", "currency": "",
  "report_date": "", "price": 0, "market_cap": 0,
  "verdict": "undervalued|fairly_valued|overvalued",
  "confidence": "high|medium|low",
  "scores": {"quality": 0, "growth": 0, "financial_health": 0,
             "valuation": 0, "sentiment": 0, "composite": 0},
  "implied_requirement": {"method": "reverse_dcf|inverted_ev_sales|multiple|sotp",
                          "detail": {}, "plausible": true},
  "value_zones": {"fair": [0, 0], "good": [0, 0], "steal": [0, 0],
                  "current_zone": "fair|good|steal|above|below",
                  "timing_gate": {}},
  "scenarios": {
    "short_3m": {"bear": 0, "base": 0, "bull": 0},
    "mid_18m":  {"bear": 0, "base": 0, "bull": 0},
    "long_5y":  {"bear": 0, "base": 0, "bull": 0}
  },
  "revenue_paths_bn": {"<year>": {"company": 0, "reverse_dcf": 0, "fade": 0}},
  "key_catalyst": "", "key_risk": "", "thesis_breaker": "",
  "next_review_trigger": "",
  "fno_2w": {}
}
```

## Scoring rubric

Score each pillar 1–5. Be willing to give 1s and 2s — a rubric where everything lands on
3–4 carries no information. Composite is the sum out of 25.

- **Quality** — ROIC vs WACC spread and its trend, pricing power, revenue durability,
  customer concentration, capital allocation record. Acquisition-heavy histories score lower.
- **Growth** — revenue and earnings CAGR, and whether growth is volume, price or acquisition
  driven. Acquisition-led growth scores lower than organic.
- **Financial health** — leverage, interest cover, maturity wall, FCF conversion, dilution,
  accounting conservatism and internal controls. Judge the *direction of travel*, not just the
  level: a fortress balance sheet deteriorating fast is worth less than a modest one improving.
- **Valuation** — the implied-requirement plausibility judgement, not the raw multiple. A 40×
  stock can score 5 and a 9× stock can score 1.
- **Sentiment & flow** — estimate revision direction, positioning, insider activity, relative
  strength. Weight it least for long horizons, most for short ones. Treat a large gap between
  consensus target and spot with *zero* sell ratings as a stale-consensus warning, not a
  bullish signal.

## Analysing an announced acquisition

When the company has a pending deal, do not accept "it adds recurring revenue" as a thesis.
Run the value-neutrality test, because it changes conclusions:

1. **What multiple is being paid?** EV/Sales, EV/EBITDA and EV/FCF on the target.
2. **Is the target growing?** A slow-growth target blended into a high-multiple acquirer
   lowers the blended multiple *and* the blended growth rate. That is optics, not value.
3. **Does the required CAGR on the core business actually fall?** Compute it standalone, then
   pro forma. If the acquirer pays fair value, the burden on the core is unchanged — buying an
   asset at its worth is value-neutral and does not subsidise an expensive valuation elsewhere.
   This is the single most common error in bull cases built on M&A.
4. **Does the target's cash flow survive the financing?** Compare acquisition debt interest
   against the target's free cash flow. Frequently most of it is consumed.
5. **What would make it genuinely accretive?** Name the specific synergy and what it would
   have to be worth in NPV terms, and point the user to the S-4/scheme document to check.

## Multi-stock and recurring use

**Several tickers:** comparison table first (ticker, verdict, composite, current zone, key
differentiator, main risk; for India add the 2-week bias), ranked, with the reason for the
ranking. Then individual reports.

**Re-running a covered name:** lead with **What changed** — price move, estimate revisions,
new events, and whether any score, zone or the verdict has shifted. For Indian stocks, grade
the previous 2-week call first. The delta is the most valuable part of a repeat look; never
silently reissue a fresh report.

**Feedback:** when the user says what a report got right or wrong, apply it as a standing
rule for later reports and say what changed in the method.
