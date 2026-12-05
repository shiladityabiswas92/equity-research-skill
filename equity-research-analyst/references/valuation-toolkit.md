# Valuation & Quality Toolkit

Contents: 1. Reverse DCF · 2. Base rates · 3. Earnings quality screens ·
4. Quality scores · 5. Multiples discipline · 6. Options-implied information ·
7. Sentiment and revision signals · 8. Documents most analysts skip ·
9. Common failure modes · 10. Valuing loss-making companies ·
11. The FCF-yield vs P/E divergence · 12. Testing an announced acquisition

---

## 1. The reverse DCF — do this every time

A forward DCF is an opinion dressed as arithmetic: change growth by two points
and terminal margin by three and you can justify any price. A reverse DCF
inverts the problem and asks the only question that has a falsifiable answer:

> **What does the current price require the business to do?**

Method:
1. Take the current enterprise value.
2. Fix a defensible discount rate (WACC — build it, don't assume 10%).
3. Fix a terminal growth rate at or below long-run nominal GDP for the market.
4. Solve for the revenue growth and margin path that reconciles EV to today's price.
5. Compare that required path against three benchmarks: the company's own realised
   10-year history, the sector base rate, and management's stated guidance.

The output is a sentence like: *"At ₹3,240 the market requires 18% revenue CAGR
for nine years at a 24% terminal EBIT margin. The company has compounded at 11%
over the last decade and peak margin was 19%. That is a demanding bar."*

That sentence is worth more than any target price, because it is checkable.

**Sensitivity:** always show how the implied growth changes if WACC moves ±100bps.
For long-duration growth stocks the valuation is mostly a rates bet, and saying so
is more honest than pretending it's a business-quality call.

## 2. Base rates — the antidote to narrative

Before accepting any growth forecast, ask how often companies of this size, in
this sector, have actually delivered it. The empirical literature on growth
persistence (Mauboussin's work on base rates is the standard reference) is
consistently discouraging: high growth rates decay towards the mean quickly,
mean reversion in ROIC is strong, and the proportion of firms sustaining
20%+ growth over a full decade is small and shrinks with market cap.

Look up current base-rate data rather than asserting remembered figures. The
discipline that matters is the habit: *forecast → check against the historical
distribution → adjust.* Analysts who skip this systematically over-extrapolate.

Also check the **law of large numbers problem**: a company at $400bn revenue
growing 20% must add $80bn — name the customers and the products that produce it,
or discount the forecast.

## 3. Earnings quality screens

Run these before trusting any reported number. Cheap to compute, high hit rate.

**Accruals ratio** — (Net income − Cash flow from operations) / Total assets.
Persistently large positive accruals mean profit is being reported ahead of cash.
The accrual anomaly (Sloan) is one of the more durable findings in the literature.

**Cash conversion** — FCF / Net income over 5 years. Below ~0.7 sustained,
with no capex-cycle explanation, deserves investigation.

**Divergence checks** — receivables, inventory or "other assets" growing
materially faster than revenue for consecutive periods. Also: revenue growing
while cash tax paid does not.

**Beneish M-score** — 8-variable manipulation screen. Not proof of fraud;
a prompt to look harder.

**Altman Z-score** — distress probability. Use the appropriate variant
(manufacturing vs non-manufacturing vs emerging market).

**Disclosure archaeology** — when a company *stops* reporting a metric it used to
highlight (subscriber count, same-store sales, segment margin, backlog), the
metric has almost always deteriorated. This is one of the highest-yield checks
available and requires nothing but reading two annual reports side by side.

**Auditor and CFO turnover** — unexplained departures, especially in India, are
among the strongest single red flags in the entire toolkit.

## 4. Quality scores

**Piotroski F-Score** (0–9): profitability, leverage/liquidity, and operating
efficiency signals. Most useful on statistically cheap stocks, where it separates
value from value traps.

**ROIC vs WACC** — the only real test of whether the business creates value.
Track the *spread* and its *trend*, not the level. A company earning 25% ROIC
declining towards 15% is often a worse investment than one grinding from 8% to 12%.

**Reinvestment rate × ROIC = intrinsic growth.** If a company claims growth it
cannot fund from this identity, it is coming from leverage, acquisition or
dilution — all of which are lower quality.

## 5. Multiples — used properly

- Compare against the company's **own history** first, peers second. Sector
  averages are usually meaningless composites.
- Use **EV/EBIT or EV/FCF** over P/E when capital structures differ. Use
  EV/Sales only for genuinely pre-profit businesses, and then state what margin
  the implied valuation requires.
- **Treat stock-based compensation as a real expense.** For US tech this is the
  single most common valuation error. Adjusted-EBITDA that adds back SBC while
  the share count climbs is fiction.
- **Check the share count trend**, not just buyback announcements. Gross buybacks
  offset by issuance are not returns to shareholders.
- For cyclicals, use **mid-cycle or normalised earnings**. Cyclicals look cheapest
  at peak earnings and dearest at trough — the P/E is inverted to reality.
- For financials, use **P/B against ROE**, and check provisioning and NPA trends,
  not just headline profit.
- Holding companies and conglomerates need **sum-of-the-parts** with an explicit,
  justified holdco discount.

## 6. Options-implied information

Where liquid options exist (most US large caps; NSE index and large-cap F&O in
India), the options market is a free, continuously-updated consensus:

- **Implied move into earnings**: the ATM straddle price divided by spot gives
  the market's expected move for that expiry. Compare it to the stock's realised
  post-earnings moves over the last 8 quarters. A persistent gap between implied
  and realised is tradeable information and, at minimum, tells you how much
  surprise is already expected.
- **Skew** tells you where the market thinks the tail is. Steep put skew into a
  binary event says the risk is understood, not ignored.
- **Term structure** — a kink at a specific expiry marks the date the market
  thinks matters. That date belongs in the catalyst calendar.
- **Open interest concentration** at strikes can pin price into expiry,
  particularly in single-stock India F&O and around large US monthly expiries.

This is genuine edge and most fundamental research ignores it entirely.

## 7. Sentiment and revision signals

- **Estimate revision direction beats estimate level.** The trend of consensus EPS
  over the past 3–6 months is more informative than whether the stock is above or
  below consensus target price.
- **Insider buying is signal; insider selling is mostly noise** (diversification,
  tax, scheduled 10b5-1 plans). Cluster buying by multiple insiders at market
  price is the version worth noting.
- **Short interest** matters at extremes — both as a crowded-short squeeze setup
  and as informed scepticism. Pair it with days-to-cover and borrow cost.
- **Relative strength versus the sector** filters out beta and often identifies
  fundamental divergence before it shows up in the numbers.

## 8. Documents most analysts skip

- **Proxy statement / DEF 14A (US) and remuneration report (India/UK)**:
  management is paid to optimise something specific. If the incentive is revenue
  growth, expect acquisitions and margin dilution. If it is EPS, expect buybacks.
  If it is TSR, expect leverage. This predicts behaviour better than strategy slides.
- **Footnotes on revenue recognition, leases, and contingent liabilities.**
- **The risk factors that changed** year over year — new additions are where legal
  has been told something.
- **Related-party transaction disclosures** — the most important page in many
  Indian annual reports.
- **Earnings call Q&A, not the prepared remarks.** Which analysts asked what,
  and which questions were deflected.

## 9. Common failure modes to avoid

- Anchoring the verdict on the 52-week range. Where a price has been says nothing
  about where it should be.
- Confusing a good company with a good investment. Price is half the equation.
- Extrapolating a cyclical peak. Check where in the cycle the sector sits.
- Treating consensus as truth. It is a lagging, herding, career-risk-managed number.
- Ignoring dilution. Compare per-share metrics, always.
- Building a bull case from company IR materials and calling it research.
- Overweighting recent news. Most news is noise; the question is whether it changes
  the cash flows or the discount rate. If neither, it is not a catalyst.

---

## 10. Valuing loss-making companies

A DCF on a company with negative earnings is theatre. Nearly all the value sits in the
terminal assumption, which means the model outputs whatever you fed it. Invert instead.

**Method.** Take enterprise value. Pick a *mature* multiple the business could plausibly
deserve once it stops growing fast — EV/Sales or EV/EBIT, grounded in what comparable mature
businesses in that industry actually trade at. Solve for the revenue that multiple requires,
then for the CAGR needed to reach it from today's base.

Show three multiples rather than one, because the honest answer is a range:

| Multiple | Typically implies |
|---|---|
| 3–4× sales | Solid industrial or established defence supplier |
| 6× sales | Premium technology-differentiated business with durable margins |
| 8×+ sales | Best-in-class, rare, usually software-like economics |

**The point to make explicit:** every one of those multiples assumes a mature *profitable*
business. If the company is currently loss-making with margins flat or falling, the price
requires the growth **and** a margin outcome with no track record behind it. Two stacked
bets. State it that way — it is the clearest way to convey why a high-growth story can be
executing perfectly and still be overvalued.

**Also check:** is the growth organic or acquired? Is the share count rising to fund it?
Revenue growth bought with equity issuance is worth materially less per share than the
headline rate suggests, and the headline rate is what promoters quote.

## 11. The FCF-yield vs P/E divergence

Run this on any capital-intensive business, and always where capex is rising fast.

When capex substantially exceeds depreciation, accounting earnings are flattered relative to
economics — the cash has gone out of the door but the P&L has not yet recognised it. The
stock can therefore look cheap on P/E and expensive on free cash flow at the same time.
That gap is not a paradox to resolve; **it is the investment debate itself.**

What to do:
1. Compute both: forward P/E and FCF yield (operating cash flow less capex, over market cap).
2. If they diverge materially, say so in the verdict, not in a footnote.
3. Quantify the depreciation catch-up. Annual capex divided by the asset life gives the
   incremental depreciation arriving at full run-rate. Express it as points of margin against
   revenue, and name the years it lands.
4. Ask whether consensus models embed it. Frequently they do not, which is where mispricing
   lives.

The same logic in reverse applies to businesses harvesting an old asset base: depreciation
exceeds capex, earnings understate cash, and the stock looks expensive on P/E while
generating far more cash than it appears to.

## 12. Testing an announced acquisition

Bull cases built on M&A are usually built on a category error. Work through this in order.

**Step 1 — What is being paid?** EV/Sales, EV/EBITDA and EV/FCF on the target, against the
target's *actual growth rate*, not the acquirer's. A high multiple for a fast-growing asset
can be fine; the same multiple for a flat one is not.

**Step 2 — What happens to blended growth?** Weight the two revenue bases by growth rate. A
slow-growth target blended into a fast-growing acquirer reduces the blended multiple and the
blended growth rate together. Lower multiple on lower growth is not an improvement — it is
the same valuation described differently.

**Step 3 — The value-neutrality test.** This is the one that changes conclusions. Compute the
CAGR the core business must deliver to justify enterprise value, standalone. Then recompute
pro forma, adding the deal EV to the numerator and the target's grown-forward revenue to the
denominator. If the acquirer paid roughly fair value, **the required CAGR on the core barely
moves** — because buying an asset at its worth adds equal value and equal cost. An
acquisition only makes an expensive valuation more defensible if the asset was bought
*cheaply* or if synergies are real and quantified.

**Step 4 — Does the cash flow survive the financing?** Acquisition debt × interest rate,
against the target's free cash flow. It is common for most or all of the target's cash
generation to be consumed by the interest on the debt used to buy it. If so, the "it adds
cash flow" argument is wrong as stated.

**Step 5 — What would make it genuinely accretive?** Name the specific synergy, estimate what
it would need to be worth in NPV terms to change the answer, and tell the user which document
will disclose it — the S-4 or merger proxy in the US, the scheme document or Rule 2.7
announcement in the UK, the scheme of arrangement filings in India. Then say plainly that
the analysis is incomplete until that document exists.

**What deals genuinely improve, and should be credited:** earnings *quality* and durability
(recurring revenue replacing lumpy contracts), scarce licensed assets like spectrum, vertical
integration that de-risks an existing binary programme, and captive demand for a product that
previously had none. Credit these in the Quality pillar. Just do not confuse them with the
valuation question — a deal can make a company materially better without making the stock
cheaper, and keeping those two judgements separate is the whole discipline.
