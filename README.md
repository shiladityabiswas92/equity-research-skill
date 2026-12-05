# Equity Research Skill

> [!WARNING]
> **Educational research only — not investment advice.** This project and every report it
> produces are for learning and research. Nothing here is a recommendation to buy, sell or
> hold any security or derivative. **Do not place trades or make investment decisions based on
> these reports.** Speak to a qualified, licensed investment adviser before acting.
> See [DISCLAIMER.md](DISCLAIMER.md).

**A Claude skill that turns any ticker into an institutional-style equity research note** —
verified live prices, valuation, value zones, scenario bands, catalysts, risks and a
falsifiable bear case, in a clean HTML report you can scan in a few minutes. Works for US,
Indian, UK and other listed stocks. Indian stocks get a second tab with a quantified
2-week derivatives (F&O) view.

![Sample report: verdict readout](docs/images/nvda-verdict.png)

## Sample output

A complete report produced by the skill from public data as of 4–5 Dec 2026:
[`sample-outputs/NVDA_NVIDIA_2026-12-05.html`](sample-outputs/NVDA_NVIDIA_2026-12-05.html) —
download it and open it in any browser (GitHub shows HTML as source code). It shows a US large
cap with a reverse DCF, a bimodal outcome with an implied probability, and the "What changed"
re-run format.

The sample illustrates the format and method only. It is **not** investment advice, is not
updated, and may already be out of date.

---

## What you get

Type a ticker — `AAPL`, `MSFT?`, `look at Infosys` — and the skill researches the stock live and
writes a report with a fixed structure, so notes on different stocks and dates are directly
comparable.

| Section | What it shows |
|---|---|
| **Verdict readout** | Undervalued / fairly valued / overvalued, confidence, five pillar scores (quality, growth, financial health, valuation, sentiment), current value zone, a three-line thesis and what would change the call |
| **What changed** | On re-runs: a delta table against the previous note |
| **Key metrics** | Eight tiles |
| **Value zones** | Fair value / Good value / Steal price bands from the note's own model, plus a timing gate (a zone is a valuation, not an entry signal) |
| **Business & financial health** | 120 words on the business; one table and the bullets that matter |
| **Charts** | EPS vs trailing P/E history (de-rating or earnings change?) and revenue history vs projected paths: company guidance, what the price requires, and a base-rate fade |
| **Valuation** | Reverse DCF with a WACC × margin grid, an inverted mature multiple for loss-makers, or an inverted sum of the parts for conglomerates |
| **Projections, catalysts, risks** | Bear/base/bull at 3 months, 18 months and 5 years; priced vs not-priced catalysts; risk table with leading indicators |
| **What would prove this wrong** | Pre-committed, falsifiable conditions with numbers and dates |
| **Positioning & flow** | Tape, street, narrative, options-implied move, and what could not be verified |
| **Not-investment-advice notice** | A short line under the header and a full notice at the end of every report |
| **Machine-readable record** | A JSON block with identical keys in every report, so notes can feed a dashboard |

![Value zones and timing gate](docs/images/nvda-value-zones.png)

![Charts](docs/images/nvda-charts.png)

### Indian stocks: two tabs

NSE/BSE reports add a second tab — **F&O desk · 2-week view** (or **Short-term · 2-week view**
for stocks outside the F&O segment):

- Alerts for **F&O ban / MWPL**, **results date** and **ex-dividend / corporate actions**
- Futures OI buildup, option-chain walls, max pain, PCR, IV and the straddle-implied move
- An open-interest-by-strike chart
- News from exchange filings and top outlets, plus a scan of the crowd on X
- A seven-signal scorecard → net bullish/bearish score → probability the stock is higher in two weeks
- Scenarios, illustrative defined-risk option structures, invalidation levels, and grading of the previous call on re-runs

Option structures in the F&O tab are **illustrations of how the method reads the option
chain, not trade ideas**.

## Principles built in

1. **Never from memory** — every number comes from a live search; anything unverifiable is marked.
2. **Price checked against two sources** — aggregators often serve stale quotes; market cap is computed, not copied.
3. **No point targets** — zones and scenario bands with the assumption behind each.
4. **Discount rate and beta stated up front** — so you can see when a call is really a rates call.
5. **A credible bear case, always** — plus conditions that would prove the verdict wrong.
6. **Never advice** — every report carries the not-investment-advice notice; nothing is phrased as an instruction to trade.

![Notice printed on every report](docs/images/notice.png)

## Install

The skill is the [`equity-research-analyst/`](equity-research-analyst) folder. It follows the open
[Agent Skills](https://agentskills.io/) format (a `SKILL.md` plus references and assets).

**Claude apps (web, desktop)**
1. Download [`dist/equity-research-analyst.zip`](dist/equity-research-analyst.zip).
2. In Claude, open **Customize → Skills → + → Create skill → Upload a skill** and choose the zip.
3. Turn the skill on. Make sure web search is enabled.

**Claude Code**
```bash
# from a clone of this repository
cp -r equity-research-analyst ~/.claude/skills/
```

**Other agents** that support Agent Skills: copy the `equity-research-analyst/` folder into
that tool's skills directory.

**Requirements:** web search (required). A browser tool is optional and improves the X scan;
a connected market-data source improves the F&O tab. Reports load Chart.js and IBM Plex fonts
from public CDNs when opened.

## Use

```
NVDA
Is Infosys overvalued?
Compare AAPL, MSFT and GOOGL
Re-run the NVDA note
```

## Repository layout

```
equity-research-analyst/
  SKILL.md                     instructions Claude follows
  assets/report-template.html  report shell (dark/light themes, print-to-PDF, tabs, notice)
  references/
    valuation-toolkit.md       reverse DCF, inverted multiples, earnings-quality screens
    charts.md                  chart data rules and scaffold
    us-markets.md              US-specific checks
    india-markets.md           India-specific checks
    india-fno.md               2-week F&O tab: method, scorecard, grading
sample-outputs/                a complete sample report (NVIDIA)
docs/images/                   screenshots used in this README
dist/                          zip for uploading to Claude
DISCLAIMER.md                  full disclaimer
```

## Disclaimer — not investment advice

**This is an educational research tool. It does not provide investment advice.**

- Reports are generated by an AI model from public sources. They can contain errors, omissions
  or stale data, and they are not updated after they are produced.
- Nothing in this repository or in any report is a recommendation, solicitation or offer to
  buy, sell or hold any security, derivative or other financial instrument, and none of it
  considers your objectives, financial situation or risk tolerance.
- **Do not trade or invest based on these reports.** Talk to a qualified, licensed investment
  adviser — in India a SEBI-registered investment adviser, elsewhere one regulated in your
  jurisdiction — before making any investment decision.
- Value zones, scenario values, price levels and option structures illustrate the method. They
  are not price targets or trade ideas. Derivatives can lose more than the premium or margin
  committed.
- The authors and contributors accept no liability for any loss or damage arising from use of
  this project or its outputs.

Full text: [DISCLAIMER.md](DISCLAIMER.md).

## License

[MIT](LICENSE). The license covers the code and instructions; it does not change the
disclaimer above.
