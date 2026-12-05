# US Markets (NYSE / Nasdaq) — and UK / other developed markets

## Data sources, in order of reliability
1. **SEC EDGAR filings** — the primary source. Everything else is derivative.
2. **Company IR site** — earnings releases, supplemental data packs, transcripts.
3. **Exchange and index data** for float, membership, short interest.
4. **Aggregators** (finance portals, data vendors) for assembled history and
   consensus — verify anything that drives the verdict against the filing.

## The filings and what each is for

| Filing | Use it for |
|---|---|
| **10-K** | Full year. Risk factors, segment detail, footnotes, MD&A, accounting policies |
| **10-Q** | Quarterly detail beyond the press release — the release is marketing, the 10-Q is the record |
| **8-K** | Material events: management change, guidance revision, acquisition, covenant breach |
| **DEF 14A (proxy)** | Executive compensation structure — what management is actually paid to do |
| **Form 4** | Insider transactions, filed within two business days |
| **13F** | Institutional holdings, quarterly, 45-day lag — directionally useful, never timely |
| **13D/13G** | Activist (13D) vs passive (13G) 5%+ stakes. A 13D is a catalyst |
| **S-1 / S-3** | IPO and secondary issuance — dilution incoming |

**UK equivalents:** RNS announcements, annual report and accounts, and the
remuneration report. Holdings above 3% are disclosable. **Other markets:** find
the local continuous-disclosure regime before relying on aggregator data.

## Non-negotiable US-specific checks

**GAAP vs non-GAAP bridge.** Read the reconciliation table. The question is not
whether adjustments exist but whether they recur. An "one-time" restructuring
charge taken every year for five years is an operating expense.

**Stock-based compensation.** Treat it as a real cost. Compute FCF after SBC,
and track diluted share count over 5 years. For high-growth tech this single
adjustment often changes the verdict.

**Share count and buyback quality.** Net share count reduction is what counts.
Also check *at what price* buybacks were executed — companies systematically
buy back at peaks.

**Segment reporting.** Where the actual economics hide. Look for a segment whose
margin is deteriorating while consolidated margin holds up.

**Short interest and days-to-cover.** Published bi-monthly by exchanges. Extremes
matter in both directions.

**Concentration risk.** Customer concentration is disclosed in the 10-K when a
customer exceeds 10% of revenue. Supplier and geographic concentration too.

**Debt maturity wall and covenants.** In a higher-rate environment, refinancing
risk is a live issue. Check the maturity schedule in the footnotes, the fixed vs
floating mix, and covenant headroom.

**Pension and lease obligations.** Off the headline balance sheet in effect, but
economically debt.

## Sector-specific overlays

- **Software/SaaS**: net revenue retention, rule of 40, CAC payback, RPO/backlog
  growth vs revenue growth, gross margin trend as scale increases.
- **Semis**: inventory days across the channel, capex cycle position, design-win
  pipeline, customer concentration, and whether growth is units or ASP.
- **Banks**: NIM, efficiency ratio, credit provisioning trend, deposit beta,
  CET1, unrealised losses in held-to-maturity portfolios.
- **Biotech/pharma**: patent cliff calendar, trial readouts, pipeline NPV,
  cash runway in quarters.
- **Energy**: reserve replacement, breakeven price, hedge book, decline rates.
- **Retail/consumer**: same-store sales, inventory turns, gross margin vs
  promotional intensity, traffic vs ticket.
- **Industrials/cyclicals**: book-to-bill, backlog, and where in the cycle.

## Macro overlay
For US large caps the discount rate matters as much as the business. Note the
10-year Treasury level and direction, Fed policy expectations, and — for
long-duration growth names — say explicitly how much of the valuation is a rates
call rather than a fundamentals call. For companies with substantial overseas
revenue, quantify FX translation impact on reported growth.

## Events and catalysts specific to the US
Earnings dates and pre-announcement windows, investor days, FOMC meetings, CPI
prints for rate-sensitive names, index rebalances (S&P, Russell — Russell's June
reconstitution creates real flow), IPO lock-up expiries, options expiry
concentration, regulatory decisions (FDA, FTC, DOJ), and tariff or export-control
changes for supply-chain-exposed names.
