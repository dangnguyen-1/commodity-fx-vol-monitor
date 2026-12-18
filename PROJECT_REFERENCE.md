# Commodity-FX Volatility Monitor — Full Project Reference

Written 6 September 2026 as source material for résumé bullets. Every number
here was read out of the code or out of git history, not recalled. Where a
figure is ambiguous or easy to misquote, it is flagged inline.

> **Status note, 18 December 2026.** The project was shut down on this date.
> The Hetzner VM was destroyed and `commodity-fx-vol-monitor.duckdns.org` is
> permanently offline, so every reference below to the monitor "still
> running" or to a live URL describes the system as it stood on 14 December
> 2026, its final day of data collection. The code, the measurements and the
> reasoning are unchanged and still accurate; only the deployment is gone.

Two things live in this project, and they are not the same thing:

1. **A systematic commodity-FX trading strategy** — researched on 16 years of
   daily data, frozen as v1.0.0, rebuilt as an intraday paper-trading engine,
   measured, and retired on 1 September 2026 when the evidence said the edge
   was not real. ~40,500 lines, removed in commit `0a468f5`.
2. **A live volatility monitor** — the public dashboard that survived, and the
   collectors, API and ops around it. Still running at
   `https://commodity-fx-vol-monitor.duckdns.org`.

The strategy is the more impressive engineering and research story. The
monitor is the thing that still exists and can be demoed.

---

# PART 1 — THE STRATEGY

## 1.1 The thesis

A commodity price move should transmit to the currency of the country that
exports it. Copper up should lift the Chilean peso; oil up should lift the
Norwegian krone; the same move should push an importer's currency the other
way. When the currency has **not** yet moved as far as the commodity move
implies, that gap — the **divergence** — is a prediction that the currency
catches up.

Formally, per relationship:

```
expected_fx_impulse = transmission_beta * (commodity_impulse + 0.75 * news_impulse)
observed_fx_impulse = normalized_fx_return_15m
divergence_score    = expected_fx_impulse - observed_fx_impulse
```

Trade the divergence back toward zero.

## 1.2 Phase one: daily research strategy, v1.0.0

Frozen 18 July 2026 as `commodity_fx_macro` v1.0.0. Signal frequency daily,
entry at next available FX open, `signal_volatility` position sizing.

**Three information layers**, each independently ablated:
- **Market** — price/return/volatility features
- **Fundamentals** — UN Comtrade net export positions per country per commodity
- **News sentiment** — LLM-classified headlines

The primary model was `market_fundamentals_news`; the benchmark was
`market_fundamentals`. Layer ablation existed to prove the news layer earned
its place rather than assuming it.

**Relationship selection** was rolling soft-weight, not a fixed universe:
2-year lookback, requires ≥20 trailing trades, trailing profit factor ≥1.0 and
trailing net return ≥0. Qualified relationships weight 1.0, weak ones 0.5.
Updated annually on a precomputed schedule
(`rolling_selection_schedule.csv`, 60,928 bytes).

**Reproducibility:** the freeze wrote a manifest pinning the SHA-256 of all
eight files that define the strategy — signals, divergence, trade rules,
sizing, backtest, and three experiment scripts. Any edit invalidates the
version.

### Backtest results (from `frozen_strategy_manifest.json`)

| | Validation | Research holdout |
|---|---|---|
| period | 2019-01-01 → 2022-12-30 | 2023-01-02 → 2026-07-13 |
| total return | **−0.076%** | **+0.274%** |
| Sharpe | −0.082 | **0.461** |
| profit factor | 0.983 | 1.093 |
| max drawdown | −0.517% | −0.267% |
| trades | 1,978 | 1,783 |

> ⚠️ **DO NOT WRITE "27% RETURN" ON A RÉSUMÉ.** `total_return_pct` is computed
> as `total_return * 100` at `run_backtest.py:1173`, so `0.274088` means
> **0.274 percent**, not 27%. The numbers are small because gross exposure was
> capped at 10% of equity with 2% per relationship. Quote the **Sharpe (0.46)**
> and **profit factor (1.09)**, or quote return alongside exposure. A hiring
> manager who checks will catch a 100× overstatement.

### Statistical validation (this is the strongest part of the work)

- **Block bootstrap, 2,000 replications:** P(positive return) = 0.805,
  P(positive Sharpe) = 0.805, P(profit factor > 1) = 0.81. The 95% CI on
  holdout return runs **−0.349% to +0.927%** — it crosses zero, and the freeze
  manifest says so out loud.
- **Timing placebo, 500 replications, minimum 63-observation shift:** return
  percentile 97.2 (p = 0.030), Sharpe percentile 96.8 (p = 0.034), profit
  factor percentile 97.8 (p = 0.024). The real signal beat ~97% of
  time-shifted placebos.
- **Execution stress:** one extra day of entry delay at 2 bps → −0.115%.
  Zero delay at 5 bps → −0.034%. The edge dies at 5 bps round-trip cost or at
  one day of delay.
- **Concentration stress:** removing the BRL sleeve → −0.125%. Removing
  Coffee-BRL → −0.060%. Removing Corn-BRL → −0.046%. The holdout result
  depended materially on Brazilian real trades.

### Eight known limitations, written into the freeze manifest

The manifest carries its own `known_limitations` array. Verbatim highlights:
validation performance is negative after costs; the edge disappears near 5 bps;
it does not survive one extra day of delay; it is materially dependent on the
BRL sleeve; **"the research holdout has been inspected repeatedly and is not an
untouched test set"**; bootstrap CIs cross zero; historical results do not
constitute approval for live capital.

That last set is worth a résumé line on its own. Writing down why your own
result might be fake, at freeze time, before anyone challenges it, is the
behaviour buy-side research teams actually screen for.

## 1.3 Phase two: the intraday paper-trading engine, v0.3.2

Rebuilt at intraday frequency to generate live evidence. `paper_trading_only:
true`, `live_capital_approved: false`, $100,000 notional starting equity.

**Universe:** 30 relationships across 27 commodities.

### The pipeline, in data-flow order

**Feature engine.** Commodity returns at three horizons — 15m, 60m, 240m —
blended 0.50 / 0.30 / 0.20. Each return is volatility-normalised against *its
own* horizon by scaling 60-minute realised vol by `sqrt(window / 60)`.

> This normalisation was a **real bug found and fixed in v0.2.0**. Through
> v0.1.0 all three horizons were divided by the same 60-minute figure. The
> effect was not cosmetic: the stated 0.50/0.30/0.20 weighting was actually
> behaving as **1.00/0.30/0.10**, so the impulse leaned on the 240-minute term
> roughly twice as hard as the spec claimed. Divergence scores roughly doubled
> when it was fixed, and one relationship changed sign.

**News features.** Full weight for 30 minutes, 60-minute decay half-life,
expiry at 240 minutes. Score = `sentiment × confidence × time_decay`, then
weighted mean. Minimum relevance confidence 0.60.

**Signal engine.** Two entry modes:

| | Confirmed | Divergence |
|---|---|---|
| requires relevant news | yes | no |
| requires news/market direction agreement | yes | no |
| min abs expected FX impulse | 1.25 | — |
| min abs commodity impulse | — | 1.50 |
| min abs divergence score | 0.75 | 1.00 |

Plus: entry blocked when opposing news score > 0.25; signals expire after 10
minutes; one open position per relationship; no pyramiding.

**Execution engine.** Simulated market orders filling at the next completed
1-minute bar open. Signals revalidated before fill and cancelled after 10
minutes. Fill model uses bid/ask when available, else 2.0 bps round-trip
fallback and 0.5 bps slippage per side. Entry rejected outright when expected
round-trip cost exceeds 4.0 bps. Every fill records signal price, expected
fill, simulated fill, spread cost, slippage cost and total transaction cost
separately.

**Risk controls.** Max 5 simultaneous positions. Max 2% exposure per
relationship, 4% per currency, 10% gross. Daily loss pause at 0.50%, total
drawdown pause at 2.00%. Hard rejects on stale market data, incomplete feature
window, missing relationship metadata, or any strategy engine error.

**Exits.** Signal reversal at opposite strength ≥0.75; divergence convergence
below 0.25; maximum holding time 240 minutes; volatility stop at 1.50
volatility units; emergency exit on stale data, reconciliation failure, risk
breach, or manual kill switch. Fixed profit target deliberately disabled.

**Sessions.** Per-relationship exchange calendars, derived empirically from
observed bar coverage rather than from a holiday file. New entries blocked
within 30 minutes of a venue close. **`allow_overnight_positions: false`** —
enforced, not aspirational.

**Orchestrator.** Features and signals on a 5-minute cadence (evaluated on the
:00/:05/:10… grid), position monitoring on 1 minute. Execution deliberately
kept running when upstream stages failed, so open positions were still managed
during an outage.

**Spec pinning / change control.** The entire strategy lived in one YAML file
whose SHA-256 was written onto the run record. Any edit — including whitespace
— **ended the run** rather than silently changing the rules mid-flight.
Governance rules: bug fixes bump patch version, signal or risk rule changes
require a major candidate version, and a formal strategy review requires
**both** ≥8 calendar weeks and ≥200 closed trades.

**Monitoring.** 60-second heartbeat per stage, plus alerts on collector
offline, stale market data, sentiment API failure, rejected order, duplicate
order attempt, risk limit breach, position reconciliation failure and strategy
engine offline. Delivered to a Discord webhook.

### Engineering decisions worth quoting

- **`evaluation_lag_minutes: 15`.** Features were failing to complete and
  nobody knew why. Rather than guessing, the actual feed delay was *measured*
  across three hours of receipts: CBOT 11.0 min, COMEX 10.9, NYMEX 10.9, ICEUS
  10.9, CME 10.8, FX 1.0 — almost no variance. That is not jitter, it is a
  delayed market-data entitlement. The lag was set to 15 to clear the worst
  observed delay with margin while staying on the 5-minute grid.
- **`minimum_window_coverage_pct: 90.0`, lowered from 95.** At 95%, sixteen of
  thirty relationships had *zero* tradeable hours, while the most tradeable
  relationship in the book (Crude/CAD, 21 hours a day) had an intraday R² of
  0.0016. The threshold was selecting the universe more forcefully than the
  research was, and selecting it badly.
- **A correlation-holding gate was proposed and explicitly rejected**, with
  the reasoning written into the spec: it duplicates the existing live-P&L
  derate with a worse proxy, it adds a threshold tuned across thirty
  relationships ("the standard way to acquire a filter that flatters the
  backtest and disappoints live"), and it misreads the evidence — for ~17 of 30
  relationships it would simply be permanently on, which is a universe problem,
  not a filter problem.
- **`transmission_beta` is static, not rolling**, and the spec says why: beta
  stability across non-overlapping windows tops out at 1.62 and reaches 2
  nowhere, so a rolling estimate would trade a badly-wrong constant for a noisy
  one *and* add a lookback window to tune.
- **A relationship with no measured beta produces no signal at all.** Falling
  back to 1.0 would have preserved the error precisely for the relationships
  nobody had measured.

## 1.4 What the research actually found

This is the strongest content in the entire project.

### Finding 1 — the divergence signal had negative edge everywhere

`sign(divergence) × forward return`, before costs, against a 4 bps round-trip
budget. From a replay of 9,541 complete feature snapshots, 13–17 July 2026,
5 relationships with |beta| ≥ 0.35:

| horizon | threshold | trades | mean bps | t | hit % |
|---|---|---|---|---|---|
| 15m | all | 1,581 | −0.15 | −1.47 | 50.4 |
| 15m | top 5% | 80 | −0.52 | −1.02 | 50.0 |
| 60m | all | 391 | −0.86 | −2.10 | 44.8 |
| **60m** | **top 10%** | **40** | **−4.37** | **−3.06** | **30.0** |
| 240m | all | 95 | −1.53 | −0.96 | 43.2 |

Not one cell positive, and **the tail is worse than the bulk** — the exact
population the strategy was built to trade. A real signal gets stronger in the
tail; this got weaker. Imposing a realistic 11-minute fill delay left it at
t = −2.73. Both escape routes were closed at once: not a horizon problem, and
not a tail problem.

Supporting: divergence had no forward predictive power (pooled beta +0.011,
R² 0.0001, t = +0.41). No return horizon predicted forward FX positively — 60m
was significantly *negative* at t = −3.49 — which closed the question of
re-weighting, since reweighting cannot fix a set of terms none of which point
the right way.

### Finding 2 — 90 to 99% of the measured transmission was the dollar factor

The suspicion was specific: gold transmits to EUR at 0.544 intraday, and
Europe exports no gold. Gold is priced in USD, so gold up is partly USD down,
which lifts every USD pair. Stripping the common cross-sectional dollar move:

| commodity | best instrument | R² | R² ex-dollar | survives |
|---|---|---|---|---|
| Silver | EURUSD | 0.7502 | 0.0100 | **1.3%** |
| Platinum | EURUSD | 0.7065 | 0.0064 | **0.9%** |
| Copper | EURUSD | 0.6690 | 0.0043 | **0.6%** |
| Gold | AUDUSD | 0.3537 | 0.0079 | **2.2%** |
| Heating Oil | EURUSD | 0.2296 | 0.0000 | **0%** |

The strategy had been trading **a dollar signal delayed 10 to 11 minutes by
the futures feed, against instruments that price the dollar instantly.** Not
commodity-currency transmission at all. The `transmission_beta` values were
largely dollar betas — they did not measure what they were introduced to
measure.

### Finding 3 — the universe was the root cause

All 30 relationships traded through just five instruments: **EURUSD, GBPUSD,
AUDUSD, USDCAD, BRLUSD.** Every one a USD pair, chosen because those are what
is tradeable intraday. So the strategy was structurally a lagged dollar view
expressed against instruments that price the dollar instantly, and the
effective sample size was far below 30.

### Finding 4 — the one exception, which reframed the project

| | R² | R² ex-dollar | survives |
|---|---|---|---|
| Crude Oil → NZDCAD | 0.0749 | 0.0425 | **57%** |
| Brent Oil → NZDCAD | 0.0691 | 0.0371 | **54%** |
| Crude Oil → USDCAD *(what it traded)* | 0.0018 | — | — |

A **cross**, not a USD pair: CAD carries a real oil relationship, NZD is
another commodity currency without one, so pairing them isolates oil exposure
and cancels the dollar. Sixteen years of daily data agreed on the mechanism —
the oil complex against CAD retains 92–97% of its relationship after the
dollar is stripped, the only group that does (Brent 97%, Heating Oil 97%,
Crude 95%, Gasoline 92%), while Gold→CAD retains **0.1%**.

**Oil to CAD is economically real but slow. Gold to AUD is fast but
mechanical.** The two frequencies disagreed about which relationships mattered
because they were measuring different things.

### Finding 5 — metals transmit better intraday than daily, against theory

This ran *against* the Epps effect, which predicts the opposite:

| relationship | intraday β | intraday R² | daily β |
|---|---|---|---|
| Gold / AUD | 0.664 | 0.229 | 0.312 |
| Gold / EUR | 0.544 | 0.154 | 0.267 |
| Copper / AUD | 0.533 | 0.189 | 0.423 |
| Silver / EUR | 0.427 | 0.103 | 0.252 |
| Brent / CAD | 0.065 | 0.0025 | 0.358 |
| Crude Oil / CAD | 0.054 | 0.0016 | 0.329 |

The CAD energy complex looked like four of the six best relationships on daily
evidence and is indistinguishable from noise at five minutes — R² of 0.0016
from 1,142 observations.

### Finding 6 — the spec's core constant was wrong for every relationship

`relationship_direction: ±1` asserted that a one-sigma commodity move produces
a one-sigma FX move. Measured at the trading horizon, the median transmission
coefficient is **0.244** and the maximum **0.664**. The `expected_fx_impulse`
term had been inflated roughly **4× typically**, and 1.5× even for the
strongest pair.

### Finding 7 — the gates were not gates

Against the measured divergence distribution (p50 0.727, p90 1.756, p95 2.104,
p99 2.886):

| gate | threshold | fires on |
|---|---|---|
| divergence entry | ≥ 1.00 | **34.7%** of evaluations |
| confirmed entry | ≥ 0.75 | **48.6%** |
| convergence exit | < 0.25 | 18.4% |

An entry gate firing on a third to a half of all evaluations is not a gate.
Top-5% selectivity would need ≈2.1, top-1% ≈2.9. Left unchanged **on purpose**
and documented as `threshold_calibration_status:
pending_rederivation_against_v0_3_0_features`, because they had to be
re-derived *after* the beta and universe decisions, not before, or the work
would be done twice.

### Finding 8 — roughly 17 of 30 relationships never held at all

R² under 0.001 with sign flips on half of all non-overlapping windows.
Wheat/EUR flipped sign 28 times out of 55 windows — a coin toss. From the
16-year daily screen: Cattle/AUD R² 0.0001, Coal/AUD 0.0002, Cocoa/GBP 0.0000,
Coffee/BRL 0.0000, Corn/BRL 0.0000, Soybeans/BRL 0.0001, Sugar/BRL 0.0002,
Wheat/EUR 0.0000.

## 1.5 Production bugs found by running it

Each is the same shape: **state that looked correct because a key or a
deadline omitted part of its own input.** These are good interview material.

- **`maximum_holding_time` had never once fired.** The deadline was computed
  from the current bar rather than from `opened_at`, so "now plus the limit"
  moved forward with every cycle and never arrived. Found in production on a
  position held **450 minutes against a 240-minute cap.**
- **Session-close enforcement had the identical defect.** Anchoring the
  deadline to "now" meant that once the market had closed, the next close was
  *tomorrow's* — so an overdue position stopped looking overdue and quietly
  survived the night, defeating the no-overnight rule.
- **The orchestrator wrote `status = "unhealthy"`**, which the schema's CHECK
  constraint rejected. The heartbeat was therefore lost **precisely when the
  system was in trouble.**
- **The signals stage crashed on unmeasured relationships**, calling
  `finite_number()` on a NULL expected impulse. It hid for a day because it
  needed a complete snapshot for a relationship with no beta, then failed every
  cycle for five hours once coverage improved.
- **pm2 silently stopped firing a cron timer.** `market-sync` ran fine for a
  day, then stopped, leaving the engine's SQLite copy three hours behind a
  perfectly healthy Postgres. The process stayed listed and the daemon stayed
  green. Both that job and the watchdog were moved to the system crontab — the
  watchdog for a stronger reason: *a monitor scheduled by the mechanism that
  just failed cannot report that it has stopped.*
- **A staleness alert blamed the wrong component.** It always pointed at the
  TradingView session, so when the *sync* stopped it sent someone to check
  credentials that were working. Alerts now compare upstream against downstream
  and name the side that actually stopped.
- **An inverted FX sign across seven relationships.** The registry stores each
  relationship's *source* quote, and seven trade its inverse (`FX:USDCAD`
  stored, `DERIVED:CADUSD` traded). The daily screen regressed against the
  stored symbol, so every CAD relationship came out with the opposite sign.
  Only visible because the intraday figures came from feature snapshots, which
  already used the traded symbol — the two disagreed by exactly a sign on
  exactly the seven inverse relationships.

## 1.6 Why it was retired rather than fixed

The strategy was not failing because of a bug. It was failing because the
premise, as implemented, was mostly a dollar trade on a 10-to-11-minute delayed
feed, and because the instruments that made it tradeable intraday were the ones
that destroyed the signal.

Fixing that means changing the frequency *and* the universe — which is not a
fix, it is a different strategy. Meanwhile the data could never have supported
a backtest: one-minute FX history amounted to about **10 days for the majors
and 4 for the crosses**, against 180 days of commodity minutes, and Confirmed
mode had **zero** news history to test against because news collection began
when the pipeline did. The replay window contained zero news articles, so
`news_impulse` was 0 for all 9,541 snapshots and Confirmed mode was never once
evaluated.

The research side, by contrast, had **16.7 years of daily history across 28
commodities and 40 FX pairs** sitting unused, including every cross the revised
thesis wanted.

So the project became a research project on daily data, and the engine was
removed rather than left rotting in the tree.

**The decision explicitly refused two tempting shortcuts:** it did not invert
the signal because the negative sign looked consistent (that would be fitting a
direction to five days of data), and it did not freeze a version and start the
8-week clock (that would have spent two months confirming a negative edge under
a no-rule-changes rule).

## 1.7 Scale and disposition

- **92 Python files, ~40,500 lines** — 14,793 in `paper_trading/`, 25,716 in
  `strategy/`. The removal commit `0a468f5` shows **44,458 deletions**.
- Included 9 test files: paper-execution lifecycle, session calendar, session
  enforcement, failure recovery, maximum-holding exit, unmeasured relationship,
  API smoke, dashboard smoke.
- 11 research scripts and 14 experiment scripts (statistical robustness 1,805
  lines; parameter neighbourhood 1,578; rolling relationship selection 1,340).
- **Code preserved** at commit `5394d6f`:
  `git checkout 5394d6f -- paper_trading/ strategy/`
- **Data preserved**: the engine's SQLite (5 runs, 15,510 feature snapshots) at
  `backups/paper_trading_final_20260902.db.gz`, 7.1 MB compressed, WAL
  checkpointed so the file is self-contained.
- **Postmortem**: `git show 1f1998a:docs/PAPER_TRADING_HISTORY.md` (158 lines).

---

# PART 2 — THE LIVE MONITOR

Still running. `https://commodity-fx-vol-monitor.duckdns.org`

## 2.1 Scope

**18 commodities × 20 currencies in 78 curated pairs**, daily price history
from January 2010.

Pairs come from **measured net exports in UN Comtrade, not from correlation** —
a currency appears against a commodity because its country genuinely leads in
trading it. This is the design decision worth a bullet: correlation-picked
pairs surface noise (Copper pairing with the Ukrainian Hryvnia over the Chilean
Peso), and the relationship is genuinely many-to-many, not one pick per
commodity.

**Commodities (18):** WTI Crude, Brent Crude, Natural Gas, Coal | Gold, Silver,
Platinum, Palladium, Copper, Aluminium, Iron Ore | Wheat, Corn, Soybeans,
Coffee, Sugar, Cotton, Live Cattle.

**Currencies (20)** — exactly 20, not "20+":
- *Energy exporters (5):* CAD, NOK, RUB, MXN, COP
- *Metals exporters (7):* AUD, ZAR, GHS, CLP, PEN, CDF, ZMW
- *Agriculture exporters (5):* BRL, ARS, PYG, UAH, KZT
- *Importers / clearing centres (3):* GBP, EUR, JPY

The importers are in deliberately: everything else is exporter-side, so without
them the terms-of-trade sign could only ever be tested in one direction. An
importer's currency should move *opposite* to the same commodity.

## 2.2 Data sources

| source | provides |
|---|---|
| TradingView | daily and 1-minute bars for every instrument, via a persistent WebSocket |
| UN Comtrade | monthly exports and imports, **39 reporters, 26 commodities**, 2010–present |
| Reuters, Bloomberg, Investing.com | news headlines over RSS |
| OpenAI (`gpt-5.4-mini`) | classifies each headline into affected assets + direction |
| World Bank | GDP and governance indicators |

## 2.3 Architecture

```
data_collector/   TradingView prices, UN Comtrade flows, news
api/              read-only FastAPI over Postgres, bound to localhost
dashboard/        Dash application, ten tabs
monitoring/       health checks and usage report
scripts/          service entry points and operational tasks
ecosystem.config.js   pm2 process definitions
```

**Data flows one way:** collectors write to Postgres, the API reads it, the
dashboard calls the API server-side. The dashboard never touches the database
directly, and the API is never exposed publicly. That separation is the
architectural point worth stating.

**API surface** — reduced from 17 routes to 5 when the engine was removed:
`/` (root), `/health` (per-dataset freshness), `/market-data` (OHLCV bars),
`/trade-data` (per-country monthly export/import/net USD), `/news/latest`
(classified headlines per asset).

**Ten dashboard tabs:** Volatility, Returns & Trends, Alerts, Currencies,
Correlation, Trade Flows, Country Exposure, Risk & News, Opportunities, About.

**Three data-source modes** via `DATA_SOURCE`: `pipeline` (the API, default,
falls back to Yahoo per-instrument for anything the pipeline lacks), `yahoo`,
and `mock` — the last runs the whole dashboard with no database and no network,
which is what makes UI work possible offline.

## 2.4 The confluence screener (Opportunities tab)

The tab the board exists for. For every (commodity, currency) pair drawn from
the curated economic linkages, flag a signal **only when three independent
conditions agree**:

1. **Volatility elevated** — HV30 ÷ the commodity's alert threshold ≥ **0.85**
2. **Relationship holding** — |correlation| ≥ **0.30**, and the currency's 5-day
   move matches `sign(correlation) × commodity direction`
3. **Sentiment aligned** — mean LLM sentiment score agrees in sign with the
   5-day commodity move (|score| ≥ 0.5 to count as directional)

Any one alone is not a signal. A ±0.1% move is treated as non-directional.

**Alert thresholds** are set at roughly **1.25× full-sample annualised
volatility** measured from the daily bars, rounded to 5 — e.g. Natural Gas
70%, WTI 50%, Coal/Brent/Palladium 45%, Iron Ore 40%, Gold 25%, Live Cattle
22%.

**Volatility maths:** annualised rolling HV over 30/60/90-day windows,
`std(log returns) × sqrt(252) × 100`. Rolling correlation on log returns over a
60-day window. Trend signal is +1 when price > MA20 > MA50, −1 when inverted.

**One shared definition of "breaching."** `is_breaching()` is the single
function used by the banner, the board tiles, the Alerts table and its count —
and it compares the *rounded, displayed* value, so an alert never fires on two
numbers that read as equal on screen. This was a real fix: four surfaces had
been disagreeing about what counted as a breach.

**Data-quality honesty:** two currencies (Congolese Franc, Ghanaian Cedi) have
no TradingView symbol and thin Yahoo data — checked directly, CDF repeats ~53%
of daily closes and GHS ~13%, which looks like an occasionally-refreshed fixing
rather than a live market. They are **marked in the table** rather than
presented at face value.

## 2.5 Other analytical surfaces

- **Country Exposure** — commodity dependence per country from World Bank GDP
  and merchandise-export indicators, cached to disk for 24 hours.
- **Trade Flows** — bilateral export/import partners from Comtrade, batched.
- **Risk & News** — political risk scored 1–10 per country, combining the World
  Bank Political Stability indicator with a maintained conflict/sanctions
  penalty table (sourced from UCDP and OFAC): e.g. PRK +5.0, RUS +4.0, SYR
  +4.0, AFG +4.0, UKR +3.5, IRN +3.5. Plus the 12 latest classified headlines.
- **Correlation** — rolling commodity↔commodity and commodity↔FX matrices.

## 2.6 Production infrastructure

**Nine pm2-supervised processes:**

| process | shape |
|---|---|
| `tv-stream` | persistent TradingView WebSocket, autorestart |
| `news-stream` | RSS collection loop, autorestart |
| `news-sentiment-stream` | LLM classification loop, autorestart |
| `fx-inverse-refresh` | every 5 min — rebuilds `DERIVED:xxxUSD` from raw `USDxxx` quotes |
| `daily-bars-refresh` | 06:00 daily — rebuilds pre-aggregated 1D bars |
| `comtrade-refresh` | 06:00 daily — checkpointed, fetches only new months |
| `db-backup` | 03:30 daily — verified `pg_dump` with rotation |
| `pipeline-api` | the read-only API, localhost-bound |
| `dashboard` | the Dash app |

**Deliberately on the system crontab instead of pm2:** the health watchdog and
(formerly) market-sync. The comment in `ecosystem.config.js` explains it: pm2's
`cron_restart` silently stopped firing after a day, and *a monitor scheduled by
the same mechanism that just failed cannot report that it has stopped.*

**Health watchdog**, every 5 minutes, alerting to a webhook. Checks database
**freshness rather than process liveness** — "the failure worth catching is a
collector that keeps running and quietly stops writing." It checks:
- market data, with **FX and commodities separated**, because they fail
  separately and the futures feed runs on a delayed entitlement that a single
  threshold cannot express
- FX-market-open awareness, so weekends don't page anyone
- trade data freshness
- news classification: calls today, recent failures, unclassified backlog
- disk
- and it maintains `watchdog_state.json` so a known problem is reported once,
  not every five minutes, and **closes the alert when the stage recovers**

**Cost control on the LLM classifier:**
- capped at **1,000 API calls per UTC day**
- released **evenly across the day** rather than all at once, so the news tab
  stays current through the session instead of updating in one overnight batch
- results keyed `(article_id, asset, model)` so the same headline is never paid
  for twice
- newest-first ordering, so a binding cap spends the budget on current news
- a model change does **not** silently re-spend the budget on history
  (reclassification is off by default)
- tracks **call volume**, not estimated cost, because the estimate was fiction
- the watchdog does not page when classification silence is simply the budget
  being spent

**Other ops:** minute bars pruned to a rolling 7-day window; nightly verified
`pg_dump` with rotation (the market data is not reproducible — TradingView only
serves a week or two of 1-minute history, so anything older lives in this
database and nowhere else); `scripts/pull_backups.sh` copies dumps down from
the VM on a schedule; `setup_cloud_vm.sh` provisions a host from scratch
(system packages, Postgres, schema, firewall, pm2); Caddy terminates TLS.

## 2.7 Design system

Documented in `dashboard/DESIGN.md`. A "departures board": warm-neutral
near-black surface, off-white flap characters, **one** amber accent reserved
for chrome and alerts, semantic green/red for direction only, blue for
informational data, monospace for every figure. Tooltips styled once via a
Plotly template rather than per-chart. Commodities and currencies are ordered
so neighbours share a driver — gold beside silver, the two PGMs together, crude
before the thermal fuels — because a reader compares whatever sits side by side.

---

# PART 2.5 — TOOLS AND LIBRARIES

Read from the four dependency manifests, `package.json`, and every import in
both the live tree and the removed strategy code.

## Languages

- **Python** — ~6,300 lines live, ~40,500 more in the removed strategy
- **JavaScript / Node.js** — the market-data collector
- **SQL** — raw parameterised SQL throughout, **no ORM**
- **Bash** — service entry points, VM provisioning, cron tasks

## Data and numerics

| library | version | used for |
|---|---|---|
| **pandas** | 2.3.3 | every price frame, rolling windows, returns, correlation matrices |
| **numpy** | 2.4.6 / 2.5.2 | vectorised maths, log returns, sign logic |
| `math`, `statistics` | stdlib | **the regressions themselves** |

> **There is no scipy, scikit-learn or statsmodels in this project.** Verified
> across `strategy/` and `paper_trading/` at `5394d6f` — zero matches.
> `cross_transmission.py:62` defines `ols()` by hand: beta from `sxy/sxx`,
> R² from `(sxy²)/(sxx·syy)`, residual variance, standard error, and
> `t = beta/se`. The block bootstrap (2,000 replications), the timing placebo
> (500 replications) and z-score standardisation are all built on that.
> The econometrics were written, not imported. Worth saying out loud in an
> interview.

## Web and application

- **Dash** 4.4.1 + **dash-bootstrap-components** 2.0.4 — the ten-tab dashboard
- **Plotly** 6.9.0 — every chart, with a shared template so tooltips are
  styled once rather than per-figure
- **FastAPI** 0.141.1 + **uvicorn[standard]** 0.52.4 — the read-only API
- **Streamlit** 1.62.0 — the original Step 6 monitor, since merged into Dash

## Databases

- **PostgreSQL** — the system of record; **psycopg2-binary** 2.9.12 from
  Python, **pg** 8.20 from Node
- **SQLite** — the paper-trading engine's local store (31 imports across the
  removed code)

## Data acquisition

- **ws** 8.20 — a **custom TradingView WebSocket client**, built from the wire
  protocol rather than a vendor SDK: `tv_protocol.js`, `chart_session.js`,
  `tv_client.js`, `misc_requests.js`. Probably the most impressive integration
  in the project.
- **requests** 2.34.2 / **httpx** 0.28.1 / **axios** 1.16 — UN Comtrade,
  World Bank, REST
- **feedparser** 6.0.14 — RSS ingestion
- **beautifulsoup4** 4.15.0 — HTML parsing
- **googlenewsdecoder** 0.1.7 — resolving Google News redirect URLs
- **yfinance** 1.7.0 — per-instrument fallback for symbols the pipeline lacks
- **jszip** — collector archive handling

## AI

- **OpenAI Python SDK** 3.6.0, model `gpt-5.4-mini` (env-overridable)
- Structured JSON output: `relevant`, `commodities`, `sentiment`,
  `confidence`, `event_type`
- Plus the cost-control layer built around it: daily call cap, even release
  across the day, `(article_id, asset, model)` dedup keys, newest-first
  ordering, no silent re-spend on model change

## Infrastructure and ops

- **pm2** — 9 supervised processes
- **Caddy** — TLS termination
- **system cron** — the watchdog, deliberately not pm2
- **Discord webhooks** — alert delivery
- **pg_dump** — nightly verified backups with rotation
- **python-dotenv** 1.2.3 — configuration
- **PyYAML** 6.0.3 — the SHA-256-pinned strategy spec
- **eval_type_backport** — Python version compatibility for FastAPI models

## Dependency hygiene worth quoting

Both pinning comments are small credibility signals:

- `requirements.txt` explains *why* versions are pinned — unpinned deps drift
  and surface "as an unexplained behaviour change long after the fact rather
  than as an obvious failure" — and honestly flags that transitive deps are
  not locked: *"a real gap, not an oversight."*
- `dashboard/requirements.txt` carries a **split numpy pin with environment
  markers**, because 2.5.x drops Python 3.11 (local) while the deployment VM
  runs 3.14. Both environments stay exactly reproducible rather than one being
  forced onto an untested version.
- `blpapi` is deliberately *excluded* from the manifest with the reasoning
  written down: it is not on public PyPI and it requires a Bloomberg Terminal
  on the same host, so listing it would break the build on any cloud platform.

---

# PART 3 — VERIFIED NUMBERS

Safe to quote. Everything below was read from source today.

| claim | value | where |
|---|---|---|
| commodities tracked | **18** | `dashboard/config.py:26` |
| currencies tracked | **20** | `dashboard/data/fx.py:25` |
| curated commodity-FX pairs | **78** | `README.md` |
| daily price history | **from Jan 2010** (16.7 yrs) | `README.md` |
| Comtrade reporters × commodities | **39 × 26** | `data_collector/fundamental_data/config/` |
| dashboard tabs | **10** | `dashboard/app.py:228` |
| API routes | **5** (from 17) | `api/app.py` |
| pm2 processes | **9** | `ecosystem.config.js` |
| LLM classification cap | **1,000 calls/UTC day** | `README.md` |
| futures feed delay | **10–11 min**, FX real time | measured, `README.md` |
| strategy code removed | **~40,500 lines, 92 files** | `0a468f5` |
| paper-trading universe | **30 relationships, 27 commodities** | spec |
| feature snapshots collected | **15,510** across 5 runs | archived DB |
| edge measurement sample | **9,541 snapshots** | `edge_analysis_20260831` |
| worst measured edge | **−4.37 bps, t = −3.06** | 60m top decile |
| dollar-factor share | **90–99%** of transmission | `cross_transmission_20260831` |
| oil→NZDCAD ex-dollar | **57% survives** | same |
| oil→CAD daily ex-dollar | **92–97% survives** | same |
| research-holdout Sharpe | **0.461** | freeze manifest |
| research-holdout profit factor | **1.093** | freeze manifest |
| placebo test | beat **97%** of 500 shifted placebos | freeze manifest |
| bootstrap | **80.5%** P(positive Sharpe), 2,000 reps | freeze manifest |
| backtest trades | 1,783 holdout / 1,978 validation | freeze manifest |

## Numbers to avoid

- ❌ **"27% return"** — it is 0.274%. See §1.2.
- ❌ **"9 commodities"** — that was an older count; it is 18 now.
- ❌ **"20+ currencies"** — it is exactly 20. A precise number reads stronger.
- ❌ **"paper-traded and forward tested"** — the engine was removed on
  1 September 2026 after measuring negative edge. Claiming live paper trading
  invites "so how did it perform?", and the honest answer is "it didn't."
- ⚠️ **"backtested"** for the *intraday* strategy — it never was, and could not
  be (10 days of 1-minute FX history). The *daily* v1.0.0 strategy genuinely
  was, across 2019–2026.

---

# PART 4 — WHAT TO EMPHASISE

Ranked by what actually differentiates this work.

1. **You killed your own strategy on evidence.** Measured negative edge at
   every horizon and threshold, traced the cause to the dollar factor,
   documented it, and removed 40,500 lines rather than let it rot. You
   explicitly refused to invert the signal on five days of data. For any
   research role this is the strongest thing here — most candidates can only
   show strategies that "worked."
2. **The dollar-factor decomposition.** Stripping the common cross-sectional
   dollar move and finding 90–99% of measured transmission vanish is real
   quantitative work with a clean, explainable mechanism.
3. **Statistical rigour on the daily strategy.** Block bootstrap (2,000 reps),
   timing placebo (500 reps), execution stress, concentration stress, layer
   ablation, walk-forward — and eight self-authored limitations in the freeze
   manifest, including admitting the holdout was no longer untouched.
4. **Change control.** SHA-256-pinned strategy spec that ends the run on any
   edit; versioning policy separating bug fixes from rule changes; formal
   review gated on both 8 weeks and 200 closed trades.
5. **Production engineering.** Full-stack pipeline — Node WebSocket collector,
   Postgres, FastAPI, Dash — with freshness-based monitoring, cost-capped LLM
   usage, verified backups, and one-command VM provisioning.
6. **Economically-grounded pair construction.** Comtrade net exports rather
   than correlation, with importers included so the sign can be tested both
   ways.
7. **Debugging depth.** The maximum-holding-time and session-close bugs are
   excellent interview stories: both were deadlines anchored to "now" instead
   of to the event, both looked correct in every log, and both were only caught
   by comparing against reality.
