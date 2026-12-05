# India: the second tab (F&O desk · 2-week view)

Every Indian stock report has two tabs. Tab 1, **Stock & cash**, is the standard report.
Tab 2 is a super-short-term view: where the stock is likely to go over the **next ~2 weeks**,
built from derivatives positioning, news and crowd sentiment, and condensed into one
quantified net bullish / net bearish call. The scaffold is in `assets/report-template.html`
(`#tab-fno`). Keep the section order fixed so tabs are comparable across stocks and dates.

- **Stock in the F&O segment** → tab label `F&O desk · 2-week view`, full method below.
- **Cash-only stock** → tab label `Short-term · 2-week view`. Same skeleton, but replace
  futures/options sections with delivery %, bulk and block deals, promoter/insider trades,
  circuit band and ASM/GSM status. Drop the option-chain chart. Scorecard signals 1–3 become
  *Delivery & volume*, *Deals & insiders*, *Surveillance & liquidity*.

## Data sources (in order)

| Need | Primary | Fallback |
|---|---|---|
| Option chain, OI, OI change, IV | NSE option chain; a broker API if one is connected | Sensibull, Opstra, Trendlyne, Moneycontrol |
| Futures OI history and buildup | NSE F&O bhavcopy / participant OI; Sensibull futures OI chart | Trendlyne, Moneycontrol |
| MWPL % and ban list | NSE "Securities in ban period" and MWPL file (published each evening) | Broker ban lists, news |
| Results date, ex-dividend / record date, corporate actions | NSE/BSE corporate announcements and board-meeting intimations | Moneycontrol, Trendlyne |
| News | Exchange filings (T1); Economic Times, Business Standard, Mint, Moneycontrol, CNBC-TV18, Reuters, broker notes (T2) | — |
| Crowd | X (Twitter) — see the scan below (T3) | StockTwits-style forums, Telegram reposts quoted in media |

**Source tiers** appear in the news table: **T1** = exchange filing or company release,
**T2** = established media or broker research, **T3** = social. Never base a trigger on an
unconfirmed T3 item without labelling it unconfirmed.

## Always-on alerts (F2 strip)

Check all three every time, and colour them (red / amber / green):

1. **F&O ban / MWPL.** Current % of market-wide position limit and the day change. ≥ 95% = in
   ban (only position-reducing trades allowed). 85–95% = red warning. 60–85% = amber. Name
   crowded sector peers too: a peer entering ban often pushes speculative money into the next name.
2. **Results.** Board-meeting date if announced; otherwise the expected window. Inside the
   2-week window = red, with the last four results-day moves.
3. **Ex-dividend / corporate action.** Record date and amount; bonus, split, buyback, rights,
   demerger. A large dividend inside the window mechanically lowers futures and call values.

## Method

**Futures positioning (F4).** Build a 10–15 session table of close and total futures OI (all
series). Classify each day: price ↑ + OI ↑ = long buildup; price ↓ + OI ↑ = short buildup;
price ↑ + OI ↓ = short covering; price ↓ + OI ↓ = long unwinding. Note the basis vs fair
carry (annualised) and roll spread near expiry. A position reset (large OI drop clearing both
sides) followed by fresh longs is a cleaner base than a short-covering rally.

**Option chain (F5).** Chart call and put OI by strike with the day's change (the template's
`chartOI`, data in `OI_DATA`, lakh shares). Read: the call wall (largest call OI) as ceiling,
the put base as floor, max pain, PCR (OI), ATM IV and IV percentile, skew (OTM call vs put IV),
and the ATM straddle as the market's implied move. Rising OTM call IV with heavy retail call
buying is speculation, not writing.

**News, flows and crowd (F6).** Last 14 days, dated, with the effect on the 2-week view and the
source tier. Include sector flows and FII/DII direction where they matter.

**X scan (required).** Search X for the stock using the ticker and name, e.g.
`RELIANCE OR "Reliance Industries"`, sorted by top and by latest. If a browser tool is available,
open `https://x.com/search?q=<query>&src=typed_query&f=top`, read the post texts (scroll once),
then `f=live` for the last few hours. If not, use web search for recent X posts and quotes in
media. Summarise the dominant narrative, the bull/bear skew, notable accounts and any rumours,
and score the crowd −2…+2. **One-sided euphoria or panic is a contrarian warning** — score it
against the crowd, and say so.

**Event calendar (F7).** Today to the 2-week horizon: daily MWPL, results, ex-dates, monthly
expiry and max pain, RBI policy, FOMC, index rebalances, sector policy events, and any undated
binary (order award, regulatory approval).

## Scorecard and probability (F8)

Score seven signals from −2 (strongly bearish) to +2 (strongly bullish), in 0.5 steps:

| Signal | What it weighs |
|---|---|
| Futures positioning | Buildup type, OI trend, basis vs carry |
| Option positioning | Wall vs floor, where writers moved, PCR, max pain vs spot |
| Volatility | IVP, skew, straddle vs realised move |
| Price and technicals | Trend, higher lows/highs, key levels reclaimed or lost |
| News and fundamentals | 14-day news flow and what is still pending |
| Crowd (X) | Mood, scored contrarian when one-sided |
| Macro, events, ban risk | Index/sector tape, scheduled events, MWPL |

Total score ranges −14…+14 but is reported on a ±10 display scale (cap at ±10).

- **P(higher at the horizon) = 0.50 + 0.03 × score**, clamped to 0.25–0.75.
- **Bias label:** ≥ 0.55 net bullish; ≤ 0.45 net bearish; 0.52–0.54 neutral-to-slightly-bullish;
  0.46–0.48 neutral-to-slightly-bearish; otherwise neutral.
- **Confidence:** High when |score| ≥ 5 and ≥ 5 of 7 signals share its sign; Low when |score|
  < 2 or a dated binary event sits inside the window; otherwise Medium.
- **Range:** spot ± 1σ, where σ = ATM IV × √(sessions to horizon / 252). State it in ₹.
- Name any binary event the model cannot score ("sits outside the model").

## Two-week map, structures, invalidation (F9–F10)

- Three scenarios to the horizon (probabilities sum to 100%), each with a range and a trigger.
- Up to three **defined-risk** option structures on the current expiry (spreads, condors), with
  net premium, max gain and loss per lot, breakeven and when each fits. Use last traded prices,
  warn about slippage on thin strikes, and label them illustrations of method — not trade ideas or recommendations. Never write them as instructions ("buy", "enter").
  If the user has stated position rules (max loss, allowed structures), apply them.
- **Invalidation:** a price-plus-OI condition that flips the call bullish, one that flips it
  bearish, and when to re-score (e.g. daily while MWPL > 85%).

## Grading (the feedback loop)

Record `fno_2w` in the JSON (below). On any re-run of the same stock, **grade the previous
2-week call first**: direction right or wrong (no call if p was 0.46–0.54), close inside or
outside the range, and the Brier score (p − outcome)². When the user says what went right or
wrong, note which signal misled and adjust its weight in the next call; say what you changed.

```json
"fno_2w": {
  "horizon_date": "", "spot": 0, "score": 0, "p_up": 0.5, "bias": "", "confidence": "",
  "range": [0, 0], "signals": {"futures": 0, "options": 0, "volatility": 0, "technicals": 0,
  "news": 0, "crowd": 0, "macro_events_ban": 0},
  "mwpl_pct": 0, "results_date": "", "ex_date": "", "call_wall": 0, "put_base": 0, "max_pain": 0,
  "graded": false, "outcome": null
}
```
