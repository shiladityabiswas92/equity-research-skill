# Charts — data rules and scaffold

Two charts, rendered with Chart.js 4.4.1 (UMD build from cdnjs; it is the only script host
the published page allows). The template already contains the CSS, the section scaffold and
the render script. Your only job is to fill `CHART_DATA` and write the captions and
interpretation lines.

## Data sourcing

| Series | Source, in order | Checks |
|---|---|---|
| Quarterly diluted EPS | 10-Q / shareholder letters (US); BSE/NSE results filings, consolidated (India) | Split-adjust. The last four quarters must sum to the TTM EPS an aggregator quotes — if not, find the missing quarter |
| Quarter-end close | Macrotrends / Fullratio / exchange bhavcopy | Split-adjusted; use the last trading day of the quarter |
| TTM EPS for early quarters | Aggregator TTM tables (e.g. Macrotrends) | Spot-check one against summed quarters |
| Annual revenue | 10-K / annual report | Same fiscal-year convention throughout |
| Company guidance | Latest letter / call; long-range targets only if management stated them or did not dispute a report | Label leaked or aspirational targets as such in the caption |

Never fill a gap from memory. If a point cannot be sourced, use `null` (Chart.js leaves a gap)
and note it in the caption.

## Computing the lines (Python)

```python
ttm = [sum(eps[i-3:i+1]) for i in range(3, len(eps))]
pe  = [round(px/t, 1) for px, t in zip(prices[3:], ttm)]       # align labels accordingly
pe_underlying = [round(px/(t - one_off), 1) ...]                # only for affected quarters; None elsewhere
company  = [last_actual] + geometric interpolation guide -> target ; None beyond target year
required = [last_actual] + [rev0*(1+cagr)**i for i in range(horizon)]
fade: g_t = terminal + (g0 - terminal) * decay**(t-1)          # decay default 0.75
```

Every projection line starts at the last actual year's value, so the lines visually leave
the final bar.

## CHART_DATA shape

```json
{
  "pe_eps":  {"labels": ["Q1'22", "...", "Now"], "eps": [0.35, "...", null],
              "pe": [34.0, "...", 22.5], "pe_underlying": [null, "...", 27.0]},
  "revenue": {"labels": ["2019", "...", "2035"], "actual": [20.2, "...", null],
              "company": [null, "...", 45.2, 51.2, "...", null],
              "model_required": [null, "...", 45.2, 51.2, "..."],
              "model_fade": [null, "...", 45.2, 51.2, "..."],
              "required_label": "Reverse DCF required (11.0%)"}
}
```

All arrays are the same length as their `labels`. The `eps` value for "Now" is `null`.
`pe_underlying` may be all `null`; the legend entry is hidden automatically. If there is no
company guidance, set `company` to all `null`.

## Verification before publishing

Render once with Playwright, using a locally installed `chart.js@4.4.1` from npm substituted
for the CDN tag, because the sandbox cannot reach cdnjs. Screenshot both charts and check the
following:
- Neither axis is clipped.
- The P/E line uses the right axis.
- The projection lines join the last bar.

Do not ship the local path: the published file must keep the cdnjs tag.
