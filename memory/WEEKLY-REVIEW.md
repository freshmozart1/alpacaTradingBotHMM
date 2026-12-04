# Weekly Review

Friday reviews appended here. Template for each entry:

## Week ending YYYY-MM-DD

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $X |
| Ending portfolio | $X |
| Week return | ±$X (±X%) |
| S&P 500 week | ±X% |
| Bot vs S&P | ±X% |
| Trades | N (W:X / L:Y / open:Z) |
| Win rate | X% |
| Best trade | SYM +X% |
| Worst trade | SYM -X% |
| Profit factor | X.XX |

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |

### What Worked

- ...

### What Didn't Work

- ...

### Key Lessons

- ...

### Adjustments for Next Week

- ...

### Overall Grade: X

## Week ending 2026-07-07 (partial — Day 2 of challenge)

Note: bot launched Mon 2026-07-06. This review fired 2 trading days into
the challenge, not a full week. Metrics below cover Mon-Tue only;
re-baseline against a full Mon-Fri week starting next Friday.

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $100,000.00 |
| Ending portfolio | $100,000.00 |
| Week return | $0 (0.00%) |
| S&P 500 week | ~-0.7% (Mon close ~7537 -> Tue ~7483) |
| Bot vs S&P | ~+0.7% (by default, zero deployment) |
| Trades | 0 (W:0 / L:0 / open:0) |
| Win rate | N/A (no closed trades) |
| Best trade | N/A |
| Worst trade | N/A |
| Profit factor | N/A |

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |
| — | — | — | — | No trades placed yet |

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |
| — | — | — | — | No open positions |

### What Worked

- Buy-side gate held firm on Day 1 — no catalyst met the bar, so no forced trade.
- Pre-market research pipeline (account snapshot, oil/VIX/futures, sector rotation) ran cleanly.
- Zero deployment meant zero drawdown while S&P dipped ~0.7% over the same two days.

### What Didn't Work

- Two days in and still fully in cash — sector watchlist (XLI, XLB, Energy) hasn't converted to a name-level idea yet.
- Too early to call this a failure, but patience needs to turn into action once a real catalyst appears.

### Key Lessons

- "Patience > activity" is working as designed on Day 1-2 — no false-positive trades.
- Need at least one full Mon-Fri week of data before the stats table (win rate, profit factor) is meaningful.

### Adjustments for Next Week

- No rule changes — sample size is zero trades, too early to tune anything.
- Keep scanning the leading-momentum sectors (XLI, XLB, Energy) for a name-level entry that clears the buy-side gate.

### Overall Grade: Incomplete (insufficient data — 2 days, 0 trades)

## Week ending 2026-07-10

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $100,000.00 |
| Ending portfolio | $100,000.00 |
| Week return | $0 (0.00%) |
| S&P 500 week | +1.02% |
| Bot vs S&P | -1.02% |
| Trades | 0 (W:0 / L:0 / open:0) |
| Win rate | N/A (no closed trades) |
| Best trade | N/A |
| Worst trade | N/A |
| Profit factor | N/A |

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |
| — | — | — | — | No trades placed this week |

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |
| — | — | — | — | No open positions |

### What Worked

- Buy-side gate held the line for a full 5-day week — zero forced or marginal trades despite an active US-Iran war/oil shock (Jul 8-9) that would tempt a chase entry.
- Watchlist discipline: dropped CENX same-day on a fresh Strong Sell downgrade instead of holding a stale idea.
- Correctly treated the live Hormuz/Iran oil spike as un-tradeable event risk rather than a momentum entry — avoided buying an Energy top right before the ceasefire-unwind reversal hit XLE technicals by Friday.
- Research pipeline (account, macro, sector rotation, HMM regime, named-catalyst scan) ran cleanly all 5 days with no gaps.

### What Didn't Work

- Zero trades in a full 5-day week — 0/3 weekly trade cap used. S&P gained +1.02% while the bot sat flat; patience produced a -1.02% relative drag with no offsetting risk avoided (no crash occurred this week).
- Same four watchlist names (KALU, GRC, CENX, FTAI) recycled all week with no dated catalyst — the gate's "catalyst documented today" bar is filtering out every name-level idea, and the sector-momentum names on it (XLI) never converted to an entry.
- Semiconductor rally (MU, Philly Semi +3%) on Jul 10 was flagged watch-only same-day; correct per the gate (needs multi-session confirmation) but highlights the gate structurally can't catch single-day breakouts even when real.
- No fallback process for "sector in momentum but no single name clears gate" — five days running the same scan without adapting the search (e.g., screening a wider name list within XLI/XLB, not just 4 fixed tickers).

### Key Lessons

- One full week of zero trades is not yet a strategy failure — the gate did its job of avoiding a bad entry into a volatile war/oil-driven tape — but a second consecutive flat week would be a signal the watchlist itself is the bottleneck, not market conditions.
- Watching only 4 fixed tickers per leading sector for 5 straight days produced 5 straight non-catalysts; the sample of names being screened may be too narrow rather than the market lacking opportunities.
- Geopolitical-shock weeks (Iran/Hormuz) are exactly when the buy-side gate is most valuable — several tempting entries (Energy breakout, oil spike) would have been immediately underwater by Friday's reversal.

### Adjustments for Next Week

- No rule changes yet — 0 trades means there's nothing in the stats to validate a rule change against.
- Widen the name-level scan within leading sectors (XLI, XLB, Energy) beyond the same 4 recycled tickers, to raise the odds of finding a fresh dated catalyst.
- If next week also closes with 0 trades, treat it as a signal to revisit the catalyst-sourcing process (not the gate criteria itself) at the following weekly review.

### Overall Grade: C (capital preservation intact, but 5/5 days flat while S&P ran +1.02% — full first week, no trades to show for it)

## Week ending 2026-07-24

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $100,000.00 |
| Ending portfolio | $98,809.91 |
| Week return | -$1,190.09 (-1.19%) |
| S&P 500 week | -0.59% (SPY 743.28 -> 738.90, Jul 17 close -> Jul 24 close via alpaca.sh bars; Perplexity's weekly-recap figures were internally inconsistent/stale this session, cross-checked against ground-truth market data instead) |
| Bot vs S&P | -0.60% |
| Trades | 1 (W:0 / L:1 / open:0) |
| Win rate | 0% (0 of 1 closed trades) |
| Best trade | KALU -6.01% (only trade) |
| Worst trade | KALU -6.01% |
| Profit factor | 0.00 (no winners; $0 / $1,190.08 losses) |

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |
|--------|-------|------|-----|-------|
| KALU | $176.79 (Jul 23, avg fill) | $166.16 (Jul 24, avg fill) | -$1,190.08 (-6.01%) | 10% GTC trailing stop (HWM $186.50, stop $167.85) triggered automatically, filled through the stop on a gap. Catalyst (record Q2 earnings + raised FY26 guidance) not invalidated — Wells Fargo downgrade to Underweight ($158 PT), same-day ex-dividend ($0.77), and post-earnings profit-taking cited as proximate causes. Stop mechanics functioned exactly as designed. |

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |
|--------|-------|-------|------------|------|
| — | — | — | — | Flat — 0 positions, 0 open orders |

### Skip Scoreboard

Rows >= 5 sessions old scored this week (Ref -> +5 trading-session close, via `alpaca.sh bars`):

| Ticker | Ref (date) | +5d close | +5d % | Verdict |
|--------|------------|-----------|-------|---------|
| KALU | 178.81 (Jul 6) | 157.92 (Jul 13) | -11.68% | avoided-loss |
| GRC | 84.84 (Jul 6) | 78.48 (Jul 13) | -7.50% | avoided-loss |
| FTAI | 241.45 (Jul 6) | 209.84 (Jul 13) | -13.09% | avoided-loss |
| MU | 979.36 (Jul 10) | 849.46 (Jul 17) | -13.26% | avoided-loss |

Verdict counts: missed 0, skip-right 0, avoided-loss 4. Total missed gains: 0.00%. Total avoided losses: -45.53% (sum of the four). Missed:avoided ratio: 0:4 — **gate calibration verdict: sound.** Every scored skip this week would have lost money if bought; zero evidence the buy-side gate is too tight. (LNG/FANG/VMC/FCX/XOM/CVX/ECL/GEV all still under the 5-session threshold, not yet scored.)

### What Worked

- Buy-side gate finally converted a name-level idea (KALU, Jul 23) after 14 consecutive no-trade days, ending the stall without forcing a marginal entry — the catalyst (record Q2 earnings, raised FY26 guidance) was genuine and independently confirmed.
- Trailing-stop mechanics worked exactly as designed: the 10% GTC stop ratcheted up with the high-water mark (never moved down) and triggered automatically pre-scan, with zero manual intervention needed.
- Skip-scoreboard evidence this week is unusually clean: all 4 scored rows (KALU/GRC/FTAI from Jul 6, MU from Jul 10) were avoided-loss verdicts, each down 7.5-13.3% at +5 sessions — strong evidence the catalyst-freshness bar is correctly calibrated, not too tight.
- Data-quality discipline (L-001/L-002) held up all week: repeated stale VIX/XLE/GRC/oil fabrications were caught and discounted every session without ever being acted on.

### What Didn't Work

- The one trade taken this week was a loss (-6.01%), leaving the bot -0.60% behind the S&P for the week.
- KALU's entry had almost no room to breathe: a Wells Fargo downgrade, a same-day ex-dividend, and post-earnings profit-taking all hit within 24 hours of the fill, well before the thesis itself broke.
- GRC's Jul 24 earnings print stayed data-quality-unconfirmed all session (Perplexity misattributed a 2025-dated print as today's result) — a gap in exactly the pipeline stage covering today's dated catalyst.
- Oil/WTI source dispersion blew out to an extreme this session ($70-71 vs. $86-90 logged two sessions prior) with no clean resolution — undermines the Energy/Materials momentum thesis behind several watchlist names (LNG, FANG, VMC, FCX, XOM, CVX) without a trustworthy read.

### Key Lessons

- A statistically clean gate (4/4 avoided-loss scored skips) can still coexist with a losing trade — the gate filters entries, not exit risk; the trailing stop is the actual loss-limiter, and it worked.
- A single-trade week isn't enough sample to trust win-rate/profit-factor as anything but directional.
- Perplexity's GRC earnings misattribution today mirrors the same failure mode already tracked for XLE/MU under L-001 (stale source presented as today's data) — the directive should cover any earnings-print claim, not just XLE/MU price claims.

### Adjustments for Next Week

- Extend L-001's second-source verification requirement to any earnings-print claim (not just XLE/MU), given GRC's Jul 24 misattribution matches the same failure pattern.
- When oil/WTI cross-source dispersion exceeds ~10% intraday, require an explicit `alpaca.sh bars`-based cross-check (e.g., USO/XLE) before using either cluster as the operative read.
- Flag same-week ex-dividend dates and pending/recent analyst actions explicitly at market-open re-validation for any new entry — not just the headline catalyst — given how quickly they compounded against KALU.

### Rule Change This Week

- L-003 ("widen watchlist beyond recycled tickers") hit its Jul 24 review-by date having been complied with every session for 2 straight weeks (Jul 10-24), directly sustaining the pipeline that surfaced KALU's catalyst. Promoted to a permanent process rule in TRADING-STRATEGY.md (Buy-Side Gate section) — see Rule Changelog. Retired from Active Lessons as promoted, not just complied-with.

### Overall Grade: B- (risk management worked exactly as designed — 10% trailing stop capped the loss at -6.01%/-1.19% of equity, and the skip-scoreboard evidence continues to validate the buy-side gate — but the week still nets a loss and lags the S&P by 0.60%)

## Week ending 2026-07-31

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $98,809.88 |
| Ending portfolio | $98,790.93 |
| Week return | -$18.95 (-0.02%) |
| S&P 500 week | +1.07% (SPY 738.90 -> 746.79, Jul 24 close -> Jul 31 close via `alpaca.sh bars`, ground-truth cross-check per established methodology) |
| Bot vs S&P | -1.09% |
| Trades | 2 (W:0 / L:0 / open:2) |
| Win rate | N/A (no closed trades this week) |
| Best trade | N/A (no closed trades; CVX unrealized +1.53%) |
| Worst trade | N/A (no closed trades; ECL unrealized -1.53%) |
| Profit factor | N/A (no closed trades) |

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |
|--------|-------|------|-----|-------|
| — | — | — | — | No trades closed this week |

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |
|--------|-------|-------|------------|------|
| CVX | $193.860947 (95 sh, Jul 31 blended fill) | $196.83 | +$282.06 (+1.53%) | Two 10% trailing GTC orders, 7f5acb83 (54 sh) + e328a200 (41 sh), stop $177.79725, HWM $197.5525 |
| ECL | $281.93 (70 sh, Jul 28 fill) | $277.63 | -$301.00 (-1.53%) | 10% trailing GTC, order 64b1066c, stop $257.112, HWM $285.68 |

### Skip Scoreboard

Rows >= 5 sessions old scored this week (Ref -> +5 trading-session close, via `alpaca.sh bars`):

| Ticker | Ref (date) | +5d close | +5d % | Verdict |
|--------|------------|-----------|-------|---------|
| LNG | 262.60 (Jul 20) | 255.98 (Jul 27) | -2.52% | skip-right |
| FANG | 195.55 (Jul 20) | 195.80 (Jul 27) | +0.13% | skip-right |
| VMC | 288.17 (Jul 20) | 284.41 (Jul 27) | -1.30% | skip-right |
| FCX | 58.37 (Jul 20) | 62.69 (Jul 27) | +7.40% | missed |
| XOM | 148.40 (Jul 21) | 153.20 (Jul 28) | +3.23% | missed |
| CVX | 189.25 (Jul 21) | 187.69 (Jul 28) | -0.82% | skip-right |
| ECL | 268.66 (Jul 21) | 282.95 (Jul 28) | +5.32% | missed (but bot independently bought ECL same-day Jul 28 at $281.93 once the earnings catalyst confirmed — gate delayed, did not forfeit, most of this move) |
| GEV | 1077.75 (Jul 22) | 899.81 (Jul 29) | -16.51% | avoided-loss |

Verdict counts (new rows this week): missed 3, skip-right 4, avoided-loss 1. Total missed gains: +15.95%. Total avoided losses: -16.51%. Missed:avoided ratio: 3:1 — a clear reversal from last week's 0:4 all-avoided-loss result. **Gate calibration verdict: watch, not yet act.** One week of a missed-skewed mix isn't a trend by itself (L-007 opened to track this), and the largest "miss" (ECL) was substantially recaptured by the bot's own later entry, so the net cost of the tight gate this week is smaller than the raw ratio suggests. GRC (Jul 30 row) not yet 5 sessions old — carried forward. KALU/GRC(Jul 6)/FTAI(Jul 6) rows pruned (verdicts >10 sessions old); MU (Jul 10, verdict exactly 10 sessions old) retained one more week per the "older than 10" threshold.

### What Worked

- Buy-side gate converted two genuine, bars-confirmed catalysts this week — ECL (Jul 28, Q2 earnings beat) and CVX (Jul 31, Q2 beat, highest quarterly profit in 6 years) — both entered only after live post-open confirmation, not on pre-market headline claims alone.
- Correctly held off XOM/CVX/FANG on Jul 28 despite a bars-confirmed oil-momentum pop, because the 2pm ET FOMC decision was a same-day event risk stacked on top; re-evaluated and entered CVX cleanly three sessions later once its own Q2 print (not the oil move) was the live catalyst.
- L-001/L-002/L-004/L-005/L-006 all held up under real triggers this week (stale VIX print flagged repeatedly, XOM/CVX earnings-print dating cross-checked via bars per L-004, no same-week ex-div/analyst-action risk found for either new entry per L-006).
- Neither open position needed a manual intervention — both trailing stops ratcheted mechanically and stayed clear of the -7% cut and +15%/+20% tighten thresholds all week.

### What Didn't Work

- Zero closed trades and a net -0.02% week left the bot -1.09% behind the S&P, which had a strong up week (+1.07%).
- Portfolio ended just 38.6% deployed ($38,132.95 of $98,790.93) versus the 75-85% target band — 2 of 3 weekly trade slots used but still well under-deployed, with room for 3-4 more positions before the 5-6 cap.
- Skip-scoreboard mix flipped to 3 missed / 1 avoided-loss this week (from 0 missed / 4 avoided-loss last week) — FCX (+7.40%) and XOM (+3.23%) were genuine misses with no offsetting entry; ECL's miss was largely recaptured by the bot's own later buy, but the raw scoreboard still counts it as missed at the +5d mark.
- CVX's stop-order mechanics recreated two separate trailing-stop legs (7f5acb83/e328a200) from the two-tranche fill, both correctly resting at the same stop/HWM — functional, but worth watching for any drift between the legs as HWM ratchets going forward.

### Key Lessons

- The buy-side gate's FOMC-driven delay on Jul 28 (skipping XOM/CVX/FANG same-day) and its clean Jul 31 CVX entry days later demonstrate the gate doing exactly what "patience > activity" intends: waiting out a stacked-event-risk day, then acting once the position-specific catalyst was live.
- A "missed" skip-scoreboard verdict doesn't always mean a forfeited move — ECL was scored missed but the bot captured most of the same move via its own later entry; verdicts should be read alongside the trade log, not in isolation.
- Two straight weeks of clean data-quality-lesson compliance (L-001, L-002) with no fresh incidents is enough evidence to promote both from active lessons to permanent process rules — see Rule Changelog.

### Adjustments for Next Week

- Track the skip-scoreboard verdict mix again next week (L-007): if it stays missed-skewed (missed > avoided-loss), escalate to a buy-side-gate calibration review per STEP 5 rather than waiting for a third week.
- With 2 of 3 weekly trade slots already used and the portfolio under-deployed (38.6% vs 75-85% target), keep actively scanning for 1-2 more name-level catalysts next week rather than letting the remaining slot go unused by default.
- Watch the two CVX trailing-stop legs (7f5acb83/e328a200) for any HWM/stop drift between them as the position moves; consolidate manually only if they diverge (never move a stop down).

### Rule Changes This Week

- L-001 ("XLE/MU Perplexity output unreliable") hit its Jul 31 review-by date having been complied with every session since 2026-07-15 (2+ weeks) with zero fresh incidents. Promoted to a permanent process rule in TRADING-STRATEGY.md (Buy-Side Gate section) — see Rule Changelog. Retired from Active Lessons as promoted.
- L-002 ("Verify suspect repeated macro prints") hit its Jul 31 review-by date having been complied with every session since 2026-07-17 (2+ weeks) — the stale VIX print recurred repeatedly and was correctly flagged/discounted each time. Promoted to a permanent process rule in TRADING-STRATEGY.md (Buy-Side Gate section) — see Rule Changelog. Retired from Active Lessons as promoted.
- New lesson L-007 opened to track the Jul 31 skip-scoreboard shift toward "missed" (see LESSONS.md).

### Overall Grade: C+ (two clean, well-reasoned entries following the gate's discipline and zero forced/marginal trades, but the week nets essentially flat, lags the S&P by 1.09%, and ends materially under-deployed against the 75-85% target)

## Week ending 2026-08-07

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $98,790.93 |
| Ending portfolio | $97,790.18 |
| Week return | -$1,000.75 (-1.01%) |
| S&P 500 week | +3.53% (SPY 746.79 -> 773.16, Jul 31 close -> Aug 7 close via `alpaca.sh bars`; Perplexity again returned dispersed/incomplete week-ending figures — cross-checked against ground-truth SPY bars per established methodology) |
| Bot vs S&P | -4.54% |
| Trades | 1 (W:0 / L:0 / open:1) |
| Win rate | N/A (no closed trades this week) |
| Best trade | N/A (no closed trades this week) |
| Worst trade | N/A (no closed trades this week; LNG, the only trade placed, unrealized -2.83% as of Aug 7) |
| Profit factor | N/A (no closed trades this week) |

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |
|--------|-------|------|-----|-------|
| — | — | — | — | No trades closed this week |

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |
|--------|-------|-------|------------|------|
| CVX | $193.860947 (95 sh) | $186.5589 | -$693.69 (-3.77%) | Two 10% trailing GTC orders, 7f5acb83 (54 sh) + e328a200 (41 sh), stop $177.79725, HWM $197.5525 |
| ECL | $281.93 (70 sh) | $285.17 | +$226.80 (+1.15%) | 10% trailing GTC, order 64b1066c, stop $259.6005, HWM $288.445 |
| LNG | $263.63 (74 sh) | $256.16 | -$552.78 (-2.83%) | 10% trailing GTC, order 974c3bfc, stop $239.283, HWM $265.87 |

### Skip Scoreboard

Rows >= 5 sessions old scored this week (Ref -> +5 trading-session close, via `alpaca.sh bars`):

| Ticker | Ref (date) | +5d close | +5d % | Verdict |
|--------|------------|-----------|-------|---------|
| GRC | 78.46 (Jul 30) | 84.61 (Aug 6) | +7.84% | missed |

Verdict counts (new rows this week): missed 1, skip-right 0, avoided-loss 0. Total missed gains: +7.84%. Total avoided losses: 0.00%. Missed:avoided ratio: 1:0 — **L-007 triggered**: missed count (1) > avoided-loss count (0) for the second consecutive scored week (3:1 last week, 1:0 this week). Per L-007's binding directive, escalated to a buy-side-gate calibration review this session — see Rule Change below. FANG (Aug 4 gate-fail row) and VMC (Aug 5 gate-fail row) are not yet 5 sessions old, carried forward. MU (Jul 10 row, verdict filled Jul 24) pruned — its scoring reference point (Jul 17 +5d close) is now 15 trading sessions old, past the 10-session retention threshold.

### What Worked

- LNG (Aug 6) was a clean, well-confirmed entry: Cheniere's Q2 beat was today-dated, and the bars-confirmed reaction held a sustained +3.3-3.5% through midday (vs a +5.14% opening high) rather than fading to flat like VMC's Aug 5 gate-fail — the gate correctly distinguished a genuine sustained reaction from a fade.
- L-004/L-005/L-006 all held up under real triggers again this week (GRC's earnings-print dating correctly stayed unconfirmed, oil dispersion cross-checked via XLE/USO bars on Aug 7, LNG's same-week ex-dividend flagged non-blocking at entry) — each has now run 2+ full weeks with zero fresh incidents, qualifying all three for promotion to permanent process rules (see Rule Changes).
- FANG (Aug 4) and VMC (Aug 5) gate-fails continue to hold correct as of today's re-check (-4.52% and -1.29% vs their gate-fail Ref prices) — the gate is correctly filtering fade/negative reactions, not just requiring a catalyst to exist.
- No risk-rule breaches all week: CVX's -3.77% unrealized drawdown (the week's largest) stayed well clear of the -7% cut, and no position hit the +15%/+20% tighten thresholds; all four resting GTC stops (2x CVX, 1x ECL, 1x LNG) confirmed unchanged/correctly ratcheted via `alpaca.sh orders`.

### What Didn't Work

- The bot lost -1.01% in a week the S&P gained +3.53% (its best week since mid-April per WSJ/CNBC) — a -4.54% relative gap, the largest of the challenge so far. Only 1 of 3 weekly trade slots was used, and being ~58% deployed for most of the week meant the bot captured little of a broad, strong up-move.
- GRC's Jul 30 gate-fail is now confirmed "missed" (+7.84% by Aug 6) — the root cause was not catalyst staleness but thin liquidity: `alpaca.sh bars` returned zero prints for ~17 minutes post-open on a low-volume name (~5-10k shares/day), so L-004's bars-confirmation clause couldn't be satisfied even though the underlying Q2 beat catalyst was real and today-dated.
- CVX continued to drift lower (-3.77% unrealized, its worst mark since entry) on the ongoing Hormuz de-escalation narrative pressuring oil — not a thesis break and nowhere near the -7% cut, but the largest single-position drag on the week's return.
- Second consecutive week where the skip-scoreboard mix skewed missed > avoided-loss (3:1 last week, 1:0 this week), triggering L-007's escalation directive — see Rule Change.

### Key Lessons

- A "missed" skip-scoreboard verdict can stem from a confirmation-mechanism limitation (thin liquidity producing no bars prints) rather than the catalyst-freshness window itself being miscalibrated — GRC's Q2 beat was genuine and today-dated; the gate correctly required bars confirmation per L-004, but the standard confirmation window wasn't built for illiquid names. Fixing the actual mechanism (confirmation window for thin-liquidity names) is more precise than loosening the freshness bar broadly, which risked admitting stale/unconfirmed catalysts more generally.
- A strong, broad up-week (S&P's best in ~4 months) is exactly when being under-deployed costs the most in relative terms — the -4.54% gap this week is a direct function of ~58% deployment plus only 1 trade, not any single bad decision.
- Two full weeks (Jul 24 - Aug 7) of clean L-004/L-005/L-006 compliance with zero fresh incidents is enough evidence to promote all three to permanent process rules, following the same bar used for L-001/L-002/L-003.

### Adjustments for Next Week

- Track whether the new thin-liquidity bars-confirmation window (60 min for sub-~50k-volume names, added to TRADING-STRATEGY.md this week) changes gate outcomes on future low-volume watchlist names, without producing false-positive entries on names whose "reaction" only appears after a long delay.
- With 1 of 3 weekly trade slots used and the portfolio still under the 75-85% deployment target after a week the S&P ran +3.53%, keep actively widening the name-level scan next week — current watchlist (GRC/FANG/VMC/FCX/XOM/GEV) is entirely stale or already-actioned.

### Rule Changes This Week

- L-004 ("widen earnings-print verification beyond XLE/MU") hit its Aug 7 review-by date having been complied with every session since 2026-07-24 (2+ weeks) with zero fresh incidents. Promoted to a permanent process rule in TRADING-STRATEGY.md (Buy-Side Gate section) — see Rule Changelog. Retired from Active Lessons as promoted.
- L-005 ("cross-check extreme oil/WTI source dispersion") hit its Aug 7 review-by date having been complied with every session since 2026-07-24 (2+ weeks), correctly resolving oil-price dispersion via XLE/USO bars each time it triggered. Promoted to a permanent process rule in TRADING-STRATEGY.md (Buy-Side Gate section) — see Rule Changelog. Retired from Active Lessons as promoted.
- L-006 ("flag same-week ex-div/analyst-action risk at entry") hit its Aug 7 review-by date having been complied with every session since 2026-07-24 (2+ weeks), checked at every new entry (ECL, CVX, LNG) with zero misses. Promoted to a permanent process rule in TRADING-STRATEGY.md (Buy-Side Gate section) — see Rule Changelog. Retired from Active Lessons as promoted.
- New Buy-Side Gate calibration rule added per L-007's escalation directive (2nd consecutive missed-skewed skip-scoreboard week): for watchlist names with average daily volume under ~50,000 shares, the market-open bars-confirmation window extends to up to 60 minutes post-open (from the standard ~15-20 minutes) before ruling a catalyst reaction unconfirmed. Evidence: GRC (Jul 30, Ref $78.46) gate-failed on zero bars prints ~17 minutes post-open despite a genuine, today-dated Q2 beat, and was confirmed "missed" at +7.84% by Aug 6. Trailing stops, the -7% cut, position sizing caps, the 3-trades/week cap, and no-options remain untouched. Review-by 2026-08-21 (2 weekly reviews out) to check for false-positive entries introduced by the wider window.
- New lesson L-008 opened to monitor the new thin-liquidity confirmation window's effect on gate outcomes; L-009 opened to track continued under-deployment against the 75-85% target (see LESSONS.md).

### Overall Grade: C- (risk management held — no rule breaches, one clean well-confirmed entry (LNG) — but the bot lagged the S&P by 4.54% in the index's best week since mid-April, driven mainly by persistent under-deployment rather than any bad decision)

## Week ending 2026-08-14

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $97,790.18 |
| Ending portfolio | $99,587.90 |
| Week return | +$1,797.72 (+1.84%) |
| S&P 500 week | +0.41% (SPY 773.16 -> 776.30, Aug 7 close -> Aug 14 close via `alpaca.sh bars`; Perplexity again returned internally inconsistent figures — CNBC "+0.4%" vs WSJ's own Thursday "+0.65%"/Friday "-0.17%" reads, SPX close cited as both 7,798.99 and 7,785.76 — cross-checked against SPY ground-truth bars per established methodology) |
| Bot vs S&P | +1.43% |
| Trades | 0 (W:0 / L:0 / open:0) |
| Win rate | N/A (no closed trades this week) |
| Best trade | N/A (no closed trades this week; CVX unrealized +3.22% strongest mover) |
| Worst trade | N/A (no closed trades this week; ECL unrealized -2.06% weakest mover) |
| Profit factor | N/A (no closed trades this week) |

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |
|--------|-------|------|-----|-------|
| — | — | — | — | No trades closed this week |

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |
|--------|-------|-------|------------|------|
| CVX | $193.860947 (95 sh) | $200.10 | +$592.71 (+3.22%) | Two 10% trailing GTC orders, 7f5acb83 (54 sh) + e328a200 (41 sh), stop $181.467, HWM $201.63 |
| ECL | $281.93 (70 sh) | $276.11 | -$407.40 (-2.06%) | 10% trailing GTC, order 64b1066c, stop $259.6005, HWM $288.445 |
| LNG | $263.63 (74 sh) | $271.64 | +$592.74 (+3.04%) | 10% trailing GTC, order 974c3bfc, stop $245.259, HWM $272.51 |

### Skip Scoreboard

Rows >= 5 sessions old scored this week (Ref -> +5 trading-session close, via `alpaca.sh bars`):

| Ticker | Ref (date) | +5d close | +5d % | Verdict |
|--------|------------|-----------|-------|---------|
| FANG | 198.53 (Aug 4) | 200.55 (Aug 11) | +1.02% | skip-right |
| VMC | 285.08 (Aug 5) | 279.86 (Aug 12) | -1.83% | skip-right |

Verdict counts (new rows this week): missed 0, skip-right 2, avoided-loss 0. Total missed gains: 0.00%. Total avoided losses: 0.00%. Missed:avoided ratio: 0:0 — the first non-missed-skewed read since the Aug 7 escalation (1:0 that week, 3:1 the week before). L-007's escalation threshold (missed count > avoided-loss count) is not met (0 = 0), so no further gate-calibration escalation this week — see Rule Change note below on L-007's disposition. GRC (Jul 30 row, scored "missed" +7.84% at the Aug 7 review) is 6 sessions past its scoring point, not yet past the 10-session retention threshold — retained one more review. MPC/COP/NEM/NUE (Aug 14 stall-breaker refresh rows) not yet 5 sessions old — carried forward. Pruned this review: LNG/FANG/VMC/FCX (Jul 20 rows) and XOM/CVX/ECL (Jul 21 rows) and GEV (Jul 22 row) — all verdicts scored at the Jul 31 review, whose scoring reference points are now 12-14 trading sessions old, past the 10-session retention threshold (this pruning was overdue by one review; the Jul 31 batch should have been pruned Aug 7 using the scoring-reference-point convention established by the MU precedent, not the verdict-fill date — corrected here).

### What Worked

- The bot beat the S&P this week (+1.84% vs +0.41%, +1.43% relative) with zero new trades — pure mark-to-market gains on CVX and LNG, both riding continued post-earnings strength, show the hold/trail discipline on existing positions can outperform the index even with the buy-side gate fully closed to new entries.
- Skip-scoreboard mix flipped back to non-missed-skewed this week — FANG and VMC (the Aug 4/Aug 5 gate-fails) both scored skip-right (+1.02%/-1.83%, 0 missed, 0 avoided-loss), reversing the two-review missed-skewed trend that triggered the Aug 7 thin-liquidity rule change. No further gate-tightening evidence needed right now.
- The stall-breaker correctly fired on Day 5 (today) and refreshed a genuinely stale watchlist — dropped GRC/FANG/VMC/FCX/XOM/GEV (all >=7 sessions stale with zero fresh catalysts), added MPC/COP/NEM/NUE from the two leading YTD sectors (Energy, Materials).
- Risk mechanics held clean all week: trailing stops on CVX and LNG mechanically ratcheted up multiple times with zero manual intervention, no position came within range of the -7% cut or the +15%/+20% tighten thresholds, and L-004/L-005/L-006 were checked every session with zero triggers or incidents.

### What Didn't Work

- Zero trades placed this week — the 3rd consecutive weekly-review close under the 75-85% deployment target (38.60% Jul 31, ~58% Aug 7, 58.68% Aug 14), with 0/3 weekly trade slots used. (Note: daily pre-market entries this week referred to this as the "5th/6th consecutive week/session" under-deployed — that count does not reconcile against the weekly-review record itself; flagged for correction, see Rule Change note.)
- The stall-breaker's fixed 5-consecutive-no-trade-day trigger meant today's watchlist refresh (MPC/COP/NEM/NUE) landed on the week's last session — zero trading days remained to act on it before this review, so the refresh structurally could not help this week's deployment.
- A third distinct EOD-snapshot data-integrity incident in two weeks: Aug 7's EOD entry was never logged, Aug 13's EOD entry was mislabeled with Aug 12's data (self-flagged same day), and Aug 10/13/14 all noted a logged-vs-Alpaca `last_equity` mismatch for the same `balance_asof` date — a recurring pattern, not isolated noise.
- ECL remains the week's laggard (-2.06% unrealized), the only position showing meaningful drawdown, though nowhere near the -7% cut.

### Key Lessons

- A zero-trade week is not automatically a losing week — this week's +1.43% relative outperformance came entirely from letting winning positions (CVX, LNG) run under their trailing stops, not from new activity.
- The stall-breaker's trigger timing is structurally mistimed: firing at exactly 5 no-trade days puts the refresh on a Thursday/Friday most weeks, leaving no runway in the same week to convert it into a trade.
- Three EOD-logging incidents in two weeks (missing, mislabeled, and value-mismatched entries) share one root cause — the routine reading account state before Alpaca's `balance_asof` has settled to the current session — and need an explicit guard rather than a fresh flag-and-continue each time.

### Adjustments for Next Week

- Lower the stall-breaker's watchlist-refresh trigger from 5 to 3 consecutive no-trade sessions, so a broadened screen has more of the week left to convert into an entry (L-010).
- Before logging any EOD snapshot, check the account's `balance_asof` field against today's date; if it lags, label the entry as provisional/live-pulled rather than committing it as the day's settled EOD close (L-011).
- Continue L-008's 2-review thin-liquidity-window check and L-009's deployment tracking (both already active, not yet due) — no new entries needed for these.

### Rule Change This Week

- L-007 ("monitor skip-scoreboard shift toward missed") hit its Aug 14 review-by date. Retired rather than extended: it already delivered its one intended escalation (Aug 7, leading to the thin-liquidity bars-confirmation-window rule change), and this week's newly-scored rows (FANG, VMC) came back skip-right/skip-right with zero missed verdicts — no continuation of the trend it was tracking. Its monitoring function is subsumed by the weekly review's standing skip-scoreboard computation (STEP 3) and rule-change escalation path (STEP 5), so no standalone lesson is needed going forward. No TRADING-STRATEGY.md change — this is a LESSONS.md-only retirement, not a promoted rule.
- No TRADING-STRATEGY.md rule changes this week. Trailing stops, the -7% cut, position sizing caps, the 3-trades/week cap, and no-options remain untouched.

## Week ending 2026-08-21

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $99,748.44 (Aug 17 Market-Open equity) |
| Ending portfolio | $100,920.73 (live pull; `balance_asof` 2026-08-20, one session lagged per L-011 — provisional) |
| Week return | +$1,172.29 (+1.18%) |
| S&P 500 week | -1.37% (SPY 776.30 -> 765.64, Aug 14 close -> Aug 21 close via `alpaca.sh bars`; Perplexity again returned dispersed reads — FRED -1.9%, ChartRow -1.1% for a "week ending Aug 18" row, Morningstar/WSJ tables inconsistent — cross-checked against SPY ground-truth bars per established methodology) |
| Bot vs S&P | +2.55% |
| Trades | 0 (W:0 / L:0 / open:0) |
| Win rate | N/A (no closed trades this week) |
| Best trade | N/A (no closed trades this week; CVX unrealized +6.00% strongest mover) |
| Worst trade | N/A (no closed trades this week; ECL unrealized -0.11% weakest mover) |
| Profit factor | N/A (no closed trades this week) |

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |
|--------|-------|------|-----|-------|
| — | — | — | — | No trades closed this week |

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |
|--------|-------|-------|------------|------|
| CVX | $193.860947 (95 sh) | $205.49 | +$1,104.76 (+6.00%) | Two 10% trailing GTC orders, 7f5acb83 (54 sh) + e328a200 (41 sh), stop $188.082, HWM $208.98 |
| ECL | $281.93 (70 sh) | $281.63 | -$21.00 (-0.11%) | 10% trailing GTC, order 64b1066c, stop $259.6005, HWM $288.445 |
| LNG | $263.63 (74 sh) | $277.51 | +$1,027.12 (+5.27%) | 10% trailing GTC, order 974c3bfc, stop $253.56591, HWM $281.7399 |

### Skip Scoreboard

Rows >= 5 sessions old scored this week (Ref -> +5 trading-session close, via `alpaca.sh bars`):

| Ticker | Ref (date) | +5d close | +5d % | Verdict |
|--------|------------|-----------|-------|---------|
| MPC | 356.67 (Aug 13) | 360.595 (Aug 21) | +1.10% | skip-right |
| COP | 124.72 (Aug 13) | 134.92 (Aug 21) | +8.18% | missed |
| NEM | 114.18 (Aug 13) | 131.57 (Aug 21) | +15.23% | missed |
| NUE | 272.49 (Aug 13) | 243.61 (Aug 21) | -10.60% | avoided-loss |

Verdict counts (new rows this week): missed 2, skip-right 1, avoided-loss 1. Total missed gains: 23.41%. Total avoided losses: 10.60%. Missed:avoided ratio: 2:1 — the most missed-skewed read of the challenge so far, driven by COP (Q2 beat/CEO-transition thesis kept running) and especially NEM (Nevada Gold Mines settlement + gold-price rally, +15.23%), both skipped solely for lacking a same-day-dated catalyst. One-line judgment: the buy-side gate's catalyst-freshness requirement is now demonstrably too tight — half of this week's scored rows were missed gains more than double the one avoided loss — see Rule Change below. GRC (Jul 30 row, scored "missed" +7.84% at the Aug 7 review) is now 10 sessions past its scoring point — pruned this review per the 10-session retention threshold. FANG/VMC (Aug 4/Aug 5 rows, scored skip-right/skip-right at the Aug 14 review) are 5 sessions past their scoring point, not yet past the 10-session threshold — retained. XOM/PSX/STLD/MLM (Aug 19 refresh rows) are only 2 sessions old — not yet 5, carried forward.

### What Worked

- The bot beat the S&P this week (+1.18% vs -1.37%, +2.55% relative) with zero new trades — pure mark-to-market gains on CVX (+6.00% unrealized) and LNG (+5.27% unrealized) carried the week, echoing the Aug 14 review's pattern: hold/trail discipline on existing winners outperforming a down index even with the buy-side gate fully closed to new entries.
- Risk mechanics held clean all week: CVX and LNG trailing stops mechanically ratcheted up multiple times (stop-only-up, zero manual intervention), no position came within range of the -7% cut or the +15%/+20% tighten thresholds (max unrealized gain CVX +7.42% intraday Thursday, closed the week at +6.00%), and L-004/L-005/L-006 equivalents (now permanent Buy-Side Gate rules) plus L-008/L-009/L-010/L-011 were checked every session with zero fresh incidents.
- The Aug 18 full-day gap (no pre-market/market-open/midday/EOD entries logged at all) was correctly root-caused at the Aug 19 pre-market session — a Claude Code weekly usage-limit exhaustion, not a missed risk event or a commit/push failure — and confirmed benign against live account state (positions/stops unchanged, `balance_asof` advanced normally). No further action needed beyond the record noted here.

### What Didn't Work

- Zero trades placed this week — the 2nd consecutive zero-trade week (Week 6 Aug 10-14, Week 7 Aug 17-21) and the 6th consecutive weekly-review close under the 75-85% deployment target (~58.6% Aug 14, ~59.3% Aug 21), with 0/3 weekly trade slots used both weeks.
- The skip-scoreboard flipped hard missed-skewed this week (2 missed / 1 avoided-loss / 1 skip-right, vs 0/0/0 the prior review) — COP and NEM both cleared +3% within 5 sessions of being passed over, with NEM's +15.23% the single largest missed-gain read of the challenge so far. This is the concrete cost of the catalyst-freshness gate finally showing up in the numbers, not just a deployment-percentage abstraction.
- The Aug 18 full-day logging gap (pre-market/market-open/midday/EOD all missing) is a fourth distinct data-integrity incident of the challenge (after the Aug 7 gap and the two Aug-13-area EOD mislabeling/mismatch incidents) — this one has a confirmed benign external cause (usage-limit exhaustion), but the pattern of gaps in the persisted record continues.
- ECL remains the week's laggard (-0.11% unrealized, essentially flat), with a CEO insider sale (Aug 20) noted as informational-only but worth continued monitoring.

### Key Lessons

- A zero-trade week can still beat the index on pure hold/trail discipline (+2.55% relative this week), but that is not evidence the buy-side gate is correctly calibrated — this week's skip-scoreboard scoring shows the gate is leaving real money on the table (23.41% combined missed gains vs 10.60% avoided losses) by requiring same-day-dated catalysts on names whose theses (Q2 beats, a legal-overhang settlement) were genuine and still live 5+ sessions later.
- Two consecutive zero-trade weeks plus a 6th consecutive week under the deployment band plus a 2:1 missed-skewed skip-scoreboard is a convergence of three independent signals pointing at the same root cause — the catalyst-freshness window, not watchlist breadth or position sizing, is now the binding constraint on deployment.
- An external infrastructure gap (Claude Code usage-limit exhaustion) can silently take an entire trading day offline with zero risk-management exposure if positions/stops are already GTC and self-managing — the resilience of GTC trailing stops is what made the Aug 18 gap a non-event rather than an incident.

### Adjustments for Next Week

- Widen the buy-side gate's catalyst-freshness requirement from "must be dated today" to "dated today OR dated within the prior 2 trading sessions if confirmed by a second independent source" (L-012) — applied to TRADING-STRATEGY.md this week, see Rule Change below. Monitor at the next 2 weekly reviews for false-positive entries (a catalyst admitted under the wider window that reverses shortly after fill).
- Broaden the stall-breaker's sector screen beyond the current top-2 YTD sectors (Energy/Materials have now supplied 8 of the last 8 watchlist names across two refresh cycles) to include a 3rd sector when a refreshed watchlist goes through its first full re-arm cycle without producing a gate-clearing catalyst, so repeated refreshes stop recycling within the same two sectors (L-013).
- L-009 (track persistent under-deployment): extended rather than closed out — this week's 6-consecutive-week checkpoint was the trigger for this week's gate-calibration change (L-012); keep tracking consecutive under-deployed weeks post-change to see whether the wider catalyst-freshness window actually moves the deployment number.

### Rule Change This Week

- L-008 ("monitor thin-liquidity bars-confirmation window") hit its Aug 21 review-by date. Retired: zero new entries were made under the extended 60-minute window since the original Jul 30 GRC case across the full 2-review monitoring cycle, so there was nothing further to report and no false-positive evidence either way. No TRADING-STRATEGY.md change — the underlying rule (added Aug 7) stands; this is a LESSONS.md-only retirement of the monitoring lesson.
- New Buy-Side Gate calibration rule: catalyst-freshness requirement widened from "dated today" to "dated today OR dated within the prior 2 trading sessions if confirmed by a second independent source" — promoted from this week's LESSONS.md L-009 escalation (6th consecutive week under the 75-85% deployment target) and this week's skip-scoreboard evidence: COP (+8.18%) and NEM (+15.23%) both scored "missed" this review, passed over solely for lacking a same-day-dated catalyst despite genuine, still-live multi-session catalysts (Q2 beat/CEO transition; Nevada Gold Mines settlement + gold rally) — missed:avoided ratio 2:1, total missed gains 23.41% vs avoided losses 10.60%, the most missed-skewed read of the challenge. Also satisfies STEP 5's second-consecutive-zero-trade-week requirement (Week 6 Aug 10-14, Week 7 Aug 17-21). Process/gate calibration only — trailing stops, the -7% cut, position sizing caps, the 3-trades/week cap, and no-options all remain untouched. Review-by 2026-09-04 (LESSONS.md L-012) to check for false-positive entries introduced by the wider window.

### Overall Grade: B- (beat the S&P by 2.55% this week purely on existing-position mark-to-market gains and kept risk management perfectly clean, but a 2nd consecutive zero-trade week and a hard missed-skewed skip-scoreboard (23.41% missed vs 10.60% avoided) quantified, for the first time, a real cost to the catalyst-freshness gate's tightness — addressed this week with a bounded calibration change, not yet proven out)

### Overall Grade: B (beat the S&P by 1.43% and kept risk management clean with zero rule breaches, but zero trading activity for the third straight under-deployed week and a recurring EOD-logging data-integrity gap keep this from a higher grade)

## Week ending 2026-08-28

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $100,920.73 (Aug 21 close) |
| Ending portfolio | $101,290.96 |
| Week return | +$370.23 (+0.37%) |
| S&P 500 week | +0.48% (SPY 765.64 -> 769.28, Aug 21 close -> Aug 28 close via `alpaca.sh bars`; Perplexity again returned a higher, dispersed read (+0.7% per FRED) — cross-checked against SPY ground-truth bars per established methodology) |
| Bot vs S&P | -0.11% |
| Trades | 0 (W:0 / L:0 / open:0) |
| Win rate | N/A (no closed trades this week) |
| Best trade | N/A (no closed trades this week; LNG unrealized +7.09% strongest mover) |
| Worst trade | N/A (no closed trades this week; ECL unrealized +1.71% weakest mover, still positive) |
| Profit factor | N/A (no closed trades this week) |

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |
|--------|-------|------|-----|-------|
| — | — | — | — | No trades closed this week |

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |
|--------|-------|-------|------------|------|
| CVX | $193.860947 (95 sh) | $201.86 | +$759.91 (+4.13%) | Two 10% trailing GTC orders, 7f5acb83 (54 sh) + e328a200 (41 sh), stop $188.082, HWM $208.98 |
| ECL | $281.93 (70 sh) | $286.75 | +$337.40 (+1.71%) | 10% trailing GTC, order 64b1066c, stop $265.797, HWM $295.33 |
| LNG | $263.63 (74 sh) | $282.33 | +$1,383.80 (+7.09%) | 10% trailing GTC, order 974c3bfc, stop $256.068, HWM $284.52 |

### Skip Scoreboard

Rows >= 5 sessions old scored this week (Ref -> latest close as of this review, via `alpaca.sh bars`):

| Ticker | Ref (date) | +5d close | +5d % | Verdict |
|--------|------------|-----------|-------|---------|
| XOM | 165.61 (Aug 19) | 156.695 (Aug 28) | -5.38% | avoided-loss |
| PSX | 243.475 (Aug 19) | 244.095 (Aug 28) | +0.25% | skip-right |
| STLD | 249.85 (Aug 19) | 234.745 (Aug 28) | -6.05% | avoided-loss |
| MLM | 522.88 (Aug 19) | 530.91 (Aug 28) | +1.54% | skip-right |
| VST | 136.21 (Aug 21) | 137.10 (Aug 28) | +0.65% | skip-right |
| CEG | 272.83 (Aug 21) | 276.84 (Aug 28) | +1.47% | skip-right |
| MP | 60.02 (Aug 21) | 56.12 (Aug 28) | -6.50% | avoided-loss |
| AMAT | 492.12 (Aug 21) | 461.50 (Aug 28) | -6.22% | avoided-loss |

Verdict counts (new rows this week): missed 0, skip-right 4, avoided-loss 4. Total missed gains: 0.00%. Total avoided losses: -24.15% (sum of the four). Missed:avoided ratio: 0:4 — the most gate-favorable read since the Aug 21 catalyst-freshness widening (2:1 that week, 0:0 the week before), and a sharp reversal from the missed-skewed evidence that drove L-012. **Gate calibration verdict: sound this week — zero evidence the gate is too tight; if anything, every scored skip this week would have lost money or gone nowhere if bought.** ET/FCX/MRVL (Aug 26 refresh rows) are only 3 sessions old — not yet 5, carried forward. WMB/CRM/CRWD (Aug 28 refresh rows) are 1 session old — carried forward. Pruned this review: FANG (Aug 4 row, scored skip-right at the Aug 14 review, now 13 sessions past its scoring reference) and VMC (Aug 5 row, scored skip-right at the Aug 14 review, now 12 sessions past its scoring reference) — both past the 10-session retention threshold.

### What Worked

- The buy-side gate's discipline was fully vindicated this week: 0 missed / 4 skip-right / 4 avoided-loss on the newly-scored rows (XOM, PSX, STLD, MLM, VST, CEG, MP, AMAT) — a sharp reversal from the Aug 21 review's missed-skewed read that triggered the L-012 catalyst-freshness widening, with no evidence the gate is too tight this cycle.
- CRM and CRWD (Aug 28) were correctly identified as having genuine, well-confirmed, gate-clearing catalysts (Q2 beats, raised guidance, both independently confirmed by 4+ outlets) — and correctly NOT chased after already-realized +22.6%/+20.3% single-session moves, avoiding a same-day entry with real stop-out/give-back risk into a weekend gap. Flagged for a Tuesday Sept 1 pullback re-check (L-014) rather than abandoned.
- L-010's lowered stall-breaker trigger (5 -> 3 sessions) ran a full 2-week validation cycle cleanly: it correctly re-armed and refreshed the watchlist three separate times this week alone (Aug 24, 26, 28), giving each cycle more of the week's runway to convert, with zero fresh incidents — promoted to a permanent rule (see Rule Changes).
- Risk mechanics held clean all week: CVX/ECL/LNG all stayed positive (+4.13%/+1.71%/+7.09% unrealized at week end), no position came within range of the -7% cut or the +15%/+20% tighten thresholds (LNG's +7.09% is the closest, still well below +15%), and every L-011 EOD balance_asof check this week correctly flagged provisional snapshots with zero mislabeling incidents — promoted to a permanent Operational Rule (see Rule Changes).

### What Didn't Work

- Zero trades placed this week — the 3rd consecutive zero-trade week (Aug 10-14, Aug 17-21, Aug 24-28) and the 9th straight weekly-review close under the 75-85% deployment target (~59.37% today), despite the Aug 21 L-012 gate-widening intended to address exactly this.
- Unlike the Aug 21 review, this week's inaction wasn't a gate-calibration failure — CRM/CRWD cleared the widened L-012 window on catalyst grounds but were skipped on chase-risk/extension grounds instead, a distinct problem the gate was never designed to solve (opened as L-015 to track going forward).
- The Aug 28 stall-breaker refresh's Materials leg came up empty (recycled MP coverage, an illiquid micro-cap, a stale Aug 10 settlement) — the first time one of L-013's three sector legs has failed to produce a usable name, worth watching for recurrence (L-016).
- The bot finished the week -0.11% behind the S&P (+0.37% vs +0.48%) — essentially flat, tracking the index closely on existing-position mark-to-market gains alone, in a week the index itself was only modestly positive.

### Key Lessons

- A fully vindicated skip-scoreboard (0 missed, 4 avoided-loss) in the same week the bot also correctly passed on two genuinely gate-clearing catalysts (CRM/CRWD, on chase-risk grounds) shows two different mechanisms can both be working correctly at once while the deployment number still doesn't move — the binding constraint has shifted from "no catalyst" toward "catalyst confirmed but the move already happened," which needs a different fix (a pullback-entry process, not further gate widening).
- Two full weeks (Aug 14 - Aug 28) of clean L-010/L-011 compliance with zero fresh incidents is enough evidence to promote both to permanent rules, following the same bar used for L-001 through L-006.
- A single empty sector leg in an otherwise-working 3-sector screen (L-013) is not yet a pattern — worth tracking for a second consecutive occurrence before treating it as a screen-design problem.

### Adjustments for Next Week

- Re-check CRM (would-be entry ~$250-253, stop ~$232-235) and CRWD (would-be entry ~$225-230, stop ~$207-209) at the next session (Tue Sep 1, after the Labor Day close) and through the following 2-3 sessions for a clean pullback/consolidation entry; take it if the range tightens and the gate still clears (L-014).
- Track at the Sept 4 and Sept 11 reviews whether zero-trade weeks are being driven by "no catalyst" (would support further gate widening) or "catalyst confirmed but already realized" (would support building a bounded pullback-entry rule instead) (L-015).
- Watch whether the Materials leg of the L-013 3-sector screen comes up empty again on the next refresh cycle; if so on 2 consecutive cycles, propose a 4th sector or a loosened liquidity/market-cap floor for that leg (L-016).
- Continue L-009's deployment tracking (9th straight under-deployed week, checkpoint due 2026-09-04) and L-012's false-positive monitoring (review-by 2026-09-04) — both already active, not yet due for a decision.

### Rule Changes This Week

- L-010 ("lower stall-breaker re-arm trigger to 3 consecutive no-trade sessions") hit its Aug 28 review-by date having been complied with every session since 2026-08-14 (2 straight weeks) with zero fresh incidents — correctly re-armed and refreshed the watchlist 3 times this week alone (Aug 24, 26, 28). Promoted to a permanent process rule in TRADING-STRATEGY.md (Buy-Side Gate, re-arm trigger 5+ -> 3+ sessions) — see Rule Changelog. Retired from Active Lessons as promoted.
- L-011 ("check EOD balance_asof before logging a snapshot") hit its Aug 28 review-by date having been complied with every EOD session since 2026-08-14 (2 straight weeks) with zero fresh mislabeling/mismatch incidents. Promoted to a permanent process rule in TRADING-STRATEGY.md (new Operational Rules section) — see Rule Changelog. Retired from Active Lessons as promoted.
- New lessons opened: L-014 (re-evaluate CRM/CRWD for a pullback entry), L-015 (track whether chase-risk has replaced catalyst-freshness as the binding deployment constraint), L-016 (watch for a 2nd consecutive empty Materials leg in the L-013 screen) — see LESSONS.md. No risk-rule changes — trailing stops, the -7% cut, position sizing caps, the 3-trades/week cap, and no-options remain untouched.

### Overall Grade: B- (buy-side gate discipline fully vindicated this week — 0 missed / 4 avoided-loss on the skip-scoreboard, and CRM/CRWD correctly not chased after already-realized 20%+ moves — but the 3rd consecutive zero-trade week and 9th straight under-deployed week, in a week the S&P edged higher, show the Aug 21 gate-widening hasn't yet moved deployment, with the evidence now pointing at chase-risk/entry-timing rather than catalyst-freshness as the real constraint)

## Week ending 2026-09-04

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $101,290.96 (Aug 28 close) |
| Ending portfolio | $102,030.13 (live pull; `balance_asof` 2026-09-03, one session lagged — provisional per Operational Rules) |
| Week return | +$739.17 (+0.73%) |
| S&P 500 week | +0.12% (SPY 769.28 -> 770.18, Aug 28 close -> Sep 4 close via `alpaca.sh bars`; Perplexity again returned partial/dispersed reads — FRED's weekly series had no Sep 4 print yet, ChartRow showed a Sep 3-dated "+0.5%" row — cross-checked against SPY ground-truth bars per established methodology) |
| Bot vs S&P | +0.61% |
| Trades | 1 (W:0 / L:0 / open:1 — ET) |
| Win rate | N/A (no closed trades this week) |
| Best trade | N/A (no closed trades this week; LNG unrealized +11.07% strongest mover) |
| Worst trade | N/A (no closed trades this week; ECL unrealized -0.94% weakest mover) |
| Profit factor | N/A (no closed trades this week) |

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |
|--------|-------|------|-----|-------|
| — | — | — | — | No trades closed this week |

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |
|--------|-------|-------|------------|------|
| CVX | $193.860947 (95 sh) | $208.60 | +$1,400.21 (+7.60%) | Two 10% trailing GTC orders, 7f5acb83 (54 sh) + e328a200 (41 sh), stop $191.87964, HWM $213.1996 |
| ECL | $281.93 (70 sh) | $279.28 | -$185.50 (-0.94%) | 10% trailing GTC, order 64b1066c, stop $265.797, HWM $295.33 |
| ET | $21.68 (900 sh) | $21.51 | -$153.00 (-0.78%) | 10% trailing GTC, order f900c3f3, stop $19.539, HWM $21.71 |
| LNG | $263.63 (74 sh) | $292.80 | +$2,158.58 (+11.07%) | 10% trailing GTC, order 974c3bfc, stop $269.253, HWM $299.17 |

### Skip Scoreboard

Rows >= 5 sessions old scored this week (Ref -> +5 trading-session close, via `alpaca.sh bars`):

| Ticker | Ref (date) | +5d close | +5d % | Verdict |
|--------|------------|-----------|-------|---------|
| ET | 21.03 (Aug 26) | 21.525 (Sep 2) | +2.35% | skip-right (moot — bot independently bought ET Sep 1 once the correctly-attributed Hugh Brinson catalyst confirmed) |
| FCX | 79.895 (Aug 26) | 73.945 (Sep 2) | -7.45% | avoided-loss |
| MRVL | 240.38 (Aug 26) | 206.57 (Sep 2) | -14.06% | avoided-loss |
| WMB | 74.19 (Aug 28) | 74.17 (Sep 4) | -0.03% | skip-right |
| CRM | 252.19 (Aug 28) | 259.30 (Sep 4) | +2.82% | skip-right |
| CRWD | 227.99 (Aug 28) | 213.045 (Sep 4) | -6.55% | avoided-loss |

Verdict counts (new rows this week): missed 0, skip-right 3, avoided-loss 3. Total missed gains: 0.00%. Total avoided losses: -28.06% (sum of FCX/MRVL/CRWD). Missed:avoided ratio: 0:3 — the 2nd straight gate-favorable read (0:4 last week, 0:3 this week), zero evidence the gate is too tight. **Notably, CRWD's Aug 28 skip scored avoided-loss (-6.55%)** — this is the same name whose Sept 2-4 pullback setup was independently blocked from a *new* entry purely by the 75-85% deployment cap (see What Worked); the cap's caution on CRWD this week is now doubly vindicated by both the original Aug 28 skip and the Sept 2-4 re-entry hold. MPC/COP/NEM/NUE (Aug 14 rows) are exactly 10 sessions past their Aug 21 scoring reference point — retained one more review per the "older than 10" threshold (MU precedent). XOM/PSX/STLD/MLM and VST/CEG/MP/AMAT (both scored at the Aug 28 review) are 5 sessions past their scoring reference point, not yet past 10 — retained. TRGP/AAPL/CRH (Sept 1 rows) are only 3 sessions old — carried forward.

### What Worked

- The 17-day no-trade streak (Aug 7-31) ended cleanly Sept 1 with ET: a hard-dated, multi-source-confirmed operational milestone (Hugh Brinson Pipeline Phase 1 full capacity), after the desk caught and corrected its own 3-session catalyst misattribution (the milestone had been wrongly credited to WMB, Aug 28-Sept 1) *before* placing the order — self-caught data-quality discipline working as intended, with zero capital ever at risk on the wrong premise.
- Deployment reached the 75-85% target band for the first time in the challenge and held there for all 5 sessions this week (78.75%-78.94%, Sept 1-4) — directly resolves L-009's multi-week tracking question, achieved via one clean trade (ET) plus existing-position appreciation, not by forcing extra entries.
- The skip-scoreboard came back gate-favorable for the 2nd straight review (0 missed / 3 skip-right / 3 avoided-loss this week, following 0/4/4 last week) — continued strong evidence against further gate-loosening.
- CRWD's deployment-cap-blocked non-entry (3 consecutive sessions, Sept 2-4 — thesis-intact, catalyst-cleared, but a standard-sized 5th position would have pushed deployment to ~97-99%) scored avoided-loss on its original Aug 28 skip (-6.55% by Sept 4) — the first direct evidence this challenge that the 75-85% cap itself, not just the catalyst gate, is correctly filtering risk rather than only costing missed gains.
- Risk mechanics held clean all week: no position came within range of the -7% cut or the +15%/+20% tighten thresholds (LNG's +12.45% Sept 3 high was the closest, pulling back to +11.07% by week end); CVX and LNG stops ratcheted mechanically, stop-only-up, with zero manual intervention.

### What Didn't Work

- Only 1 of 3 weekly trade slots used despite reaching the deployment band — the CRWD setup (thesis-intact, catalyst-cleared pullback) sat unexecuted for 3 straight sessions purely on the 75-85% deployment cap, an unresolved policy question (L-015) that now has real evidence on both sides of the ledger (this week's Sept 2-4 hold scored favorably; earlier "missed" reads like COP/NEM in August argued the opposite direction on the catalyst-freshness side specifically, a related but distinct constraint).
- An operational gap recurred: no TRADE-LOG.md entries exist for Sept 2 (Market-Open/Midday/EOD all missing) — a repeat of the Aug 18/Aug 25 gap pattern; held-position quantities confirmed unchanged the next session, so no trade was missed, but this is now the 5th distinct data-integrity incident of the challenge and the 2nd full-day logging gap specifically (after Aug 18).
- ECL and ET both closed the week modestly negative (-0.94%/-0.78% unrealized) — no thesis break in either, but neither position added value this week; ET's first week held was flat-to-down consolidation after its Sept 1 entry.
- The Sept 1 WMB->ET catalyst misattribution (a 3-session error, Aug 28-Sept 1) is a new failure mode distinct from L-001/L-002's numeric-print issues — a company/project-ownership attribution error on a real, dated project, not previously covered by any lesson or gate check.

### Key Lessons

- The 75-85% deployment cap, carried since inception purely as a hard risk constraint, showed its first real cost-benefit trade-off this week: it blocked a genuinely gate-clearing CRWD entry for 3 straight sessions, and that blocked entry would have gone on to lose money (Aug 28 Ref -6.55% by Sept 4) — direct evidence the cap is not simply leaving free money on the table right now, whatever the deployment-percentage optics suggested at the Aug 21/Aug 28 reviews when the book was under-deployed.
- Reaching and holding the 75-85% band for 5 straight sessions (Sept 1-4) resolves L-009's core tracking question: deployment did move into the target band within days of the Aug 21 gate-widening, though the mechanism was one clean same-day-catalyst trade (ET, which didn't actually need the widened window) plus mark-to-market appreciation on existing winners, not a wave of newly-admitted catalysts.
- A catalyst-attribution error (crediting a real, dated project milestone to the wrong ticker in a shared-pipeline/JV-style situation) is a distinct data-quality failure mode from anything L-001/L-002 cover — it was self-caught before any capital was risked this time, but the underlying research process should explicitly verify company/project ownership, not just catalyst date and independent confirmation, before adding a name to the watchlist under this kind of coverage.

### Adjustments for Next Week

- Track the L-015 deployment-cap question with this week's new evidence in hand (CRWD's cap-block scored avoided-loss): continue holding the cap as-is (no loosening) unless a future cap-blocked, thesis-intact setup scores "missed" by a wide margin — reconvene at the Sept 11 review per L-015's existing schedule (L-015 stays active).
- New process check: before adding a name to the watchlist under a shared pipeline/JV/multi-company-coverage catalyst, explicitly verify which company owns the project (not just that a catalyst is dated and independently confirmed), given the WMB->ET 3-session misattribution (L-017).
- Watch for a repeat of the Sept 2-style full-day TRADE-LOG gap — this is the 2nd full-day gap of the challenge (after Aug 18); if it recurs a 3rd time, treat it as a process problem needing a structural fix (e.g., an explicit end-of-day gap-check step) rather than another one-off flag (L-018).

### Rule Change This Week

- L-013 ("broaden stall-breaker sector screen beyond Energy/Materials") hit its Sept 4 review-by date having been complied with every refresh cycle since 2026-08-21 (2+ straight weeks: Aug 24, 26, 28, Sept 1 refreshes all screened a 3rd sector alongside Energy/Materials, surfacing AMAT, MRVL, and CRH) with zero fresh incidents. Promoted to a permanent process rule in TRADING-STRATEGY.md (Buy-Side Gate section) — see Rule Changelog. Retired from Active Lessons as promoted.
- L-009 ("track persistent under-deployment") and L-012 ("monitor widened catalyst-freshness window for false positives") both hit their Sept 4 review-by dates and are retired (not promoted) — see LESSONS.md for reasoning. No TRADING-STRATEGY.md changes from either; the underlying Aug 21 catalyst-freshness rule and the 75-85% deployment band both stand unchanged. No risk-rule changes this week — trailing stops, the -7% cut, position sizing caps, the 3-trades/week cap, and no-options remain untouched.

### Overall Grade: B+ (the 17-day no-trade streak ended on a clean, self-corrected catalyst; deployment reached the 75-85% target band for the first time this challenge and held all week; the skip-scoreboard came back gate-favorable for a 2nd straight review, with the CRWD case now directly vindicating the deployment cap itself — held back only by a recurring TRADE-LOG logging gap and a self-caught but real catalyst-attribution near-miss)

## Week ending 2026-09-11

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $102,030.13 (Sep 4 close) |
| Ending portfolio | $101,232.42 (live pull; `balance_asof` 2026-09-10, one session lagged per Operational Rules — provisional) |
| Week return | -$797.71 (-0.78%) |
| S&P 500 week | -0.78% (SPY 770.18 -> 764.14, Sep 4 close -> Sep 11 close via `alpaca.sh bars`; Perplexity again returned internally dispersed reads — a "-1.6%" weekly-total-return table row, a "-2.01%" 5-day change, and a same-day "+0.87%" intraday quote all in one response — cross-checked against SPY ground-truth bars per established methodology) |
| Bot vs S&P | +0.00% (essentially tied — both the bot and the index were flat-to-slightly-down this week) |
| Trades | 0 (W:0 / L:0 / open:0) |
| Win rate | N/A (no closed trades this week) |
| Best trade | N/A (no closed trades this week; CVX unrealized +10.29% strongest mover) |
| Worst trade | N/A (no closed trades this week; ECL unrealized -2.04% weakest mover) |
| Profit factor | N/A (no closed trades this week) |

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |
|--------|-------|------|-----|-------|
| — | — | — | — | No trades closed this week |

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |
|--------|-------|-------|------------|------|
| CVX | $193.860947 (95 sh) | $213.8162 | +$1,895.75 (+10.29%) | Two 10% trailing GTC orders, 7f5acb83 (54 sh) + e328a200 (41 sh), stop $195.66, HWM $217.40 |
| ECL | $281.93 (70 sh) | $276.18 | -$402.50 (-2.04%) | 10% trailing GTC, order 64b1066c, stop $265.797, HWM $295.33 |
| ET | $21.68 (900 sh) | $21.5031 | -$159.21 (-0.82%) | 10% trailing GTC, order f900c3f3, stop $19.64601, HWM $21.8289 |
| LNG | $263.63 (74 sh) | $278.34 | +$1,088.54 (+5.58%) | 10% trailing GTC, order 974c3bfc, stop $269.253, HWM $299.17 |

### Skip Scoreboard

Rows >= 5 sessions old scored this week (Ref -> +5 trading-session close, via `alpaca.sh bars`):

| Ticker | Ref (date) | +5d close | +5d % | Verdict |
|--------|------------|-----------|-------|---------|
| TRGP | 294.22 (Sep 1) | 291.50 (Sep 9) | -0.92% | skip-right |
| AAPL | 317.14 (Sep 1) | 315.42 (Sep 9) | -0.54% | skip-right |
| CRH | 94.33 (Sep 1) | 89.34 (Sep 9) | -5.29% | avoided-loss |

Verdict counts (new rows this week): missed 0, skip-right 2, avoided-loss 1. Total missed gains: 0.00%. Total avoided losses: -5.29%. Missed:avoided ratio: 0:1 — the 3rd straight gate-favorable read (0:4 Aug 28, 0:3 Sep 4, 0:1 this week), zero evidence the catalyst-freshness gate is too tight. **Note on AAPL's mechanical scoring**: the Sep 1 Ref row's +5-session window closes exactly on Sep 9 — the same day as AAPL's product-launch event, but *before* the market's actual reaction, which didn't show up until Sep 10 (+3.53%) and Sep 11 (further strength). This is a scoring-window artifact, not evidence the Sep 1 skip was wrong: AAPL was added Sep 1 on an unrelated, correctly-judged-non-directional CEO-transition catalyst, not the Sep 9 event, so the mechanical -0.54% verdict is legitimate for what was actually being scored. IONQ/NEE/UEC (Sep 8 refresh rows) are 3 sessions old — not yet 5, carried forward (IONQ's interim read, -6.71% as of Sep 10 close vs its Sep 8 Ref, is tracked under L-015 below, not yet formally scored). COP/VLO/PARR (Sep 11 refresh rows) are new today. **Pruned this review**: MPC/COP/NEM/NUE (Aug 14 rows, scored at the Aug 21 review) — retained one extra review per the "older than 10" threshold at the Sep 4 review, now 14 sessions past their Aug 21 scoring reference point, past due for pruning.

### What Worked

- The buy-side gate stayed vindicated for a 3rd straight review: 0 missed / 2 skip-right / 1 avoided-loss on the newly-scored rows (TRGP, AAPL, CRH), continuing the gate-favorable streak that began Aug 28 — no evidence the catalyst-freshness bar needs further widening.
- L-015's deployment-cap question is now conclusively resolved with real evidence on both cap-blocked names: CRWD's Aug 28 skip scored avoided-loss (-6.55%, confirmed at the Sep 4 review) and IONQ's Sep 8 skip has fallen to -6.71% (Sep 10 close vs Sep 8 Ref) — two-for-two, both cap-blocked, gate-clearing setups would have lost money if a standard-sized entry had been forced through. The 75-85% hard deployment cap is validated as a genuine risk control, not merely a source of missed gains — see Rule Change/Lessons disposition below.
- Risk mechanics held clean all week: no position came within range of the -7% cut or the +15%/+20% tighten thresholds (CVX's +10.29% is the closest, well below +15%); all 5 resting GTC stops (2x CVX, 1x ECL, 1x ET, 1x LNG) ratcheted mechanically stop-only-up with zero manual intervention, confirmed via `alpaca.sh orders` at every scan.
- The self-caught Sep 1 ET catalyst-attribution correction (L-017, opened last review) had nothing further to report this week — no new shared-pipeline/JV catalyst surfaced to test the directive, and it remains active with no incidents.

### What Didn't Work

- Zero trades placed this week — the 1st zero-trade week since the Sep 1 ET buy ended the prior 17-day drought, though not yet a 2nd consecutive one (last week logged 1 trade). Deployment held at 78.47-78.62% all week, inside the target band but with the gate never producing a name both catalyst-clean and unblocked by the cap.
- The stall-breaker's broadened sector screen came up empty on the Technology leg this cycle (Sep 11) — ORCL, ADBE, and AVGO all showed negative/declining price action rather than a fresh bullish catalyst, so no Technology name was added. This is the same failure pattern L-016 first documented on the Materials leg (Aug 28), now recurring on a different sector three refresh cycles later.
- A partial TRADE-LOG gap recurred: Sep 10 has only an EOD Snapshot entry, with no Market-Open Check or Midday Scan logged — distinct from L-018's "full-day, zero-entries" criterion (which has fired twice, Aug 18 and Sep 2) but the same underlying failure family. Held-position quantities were confirmed unchanged the next session, so no trade was missed, but the logging gap itself is a 3rd distinct incident in this family.
- ECL remains the week's laggard (-2.04% unrealized), with no thesis break but no recovery either; ET slipped to -0.82% unrealized after a flat first two weeks held.

### Key Lessons

- Two consecutive reviews of real evidence (CRWD -6.55%, IONQ -6.71%) settle the L-015 question definitively: the 75-85% deployment cap is currently a net-protective constraint, not a source of forfeited gains — hold it as-is, with no further monitoring needed unless a future cap-blocked, thesis-intact setup scores a wide "missed" verdict.
- An empty stall-breaker sector leg is not a single-sector problem — it has now happened once each on Materials (Aug 28) and Technology (Sep 11), several successful cycles apart. L-016's literal "same leg twice" trigger was never met, so no rule change is warranted yet, but the underlying pattern (a sector running dry of fresh, un-realized catalysts) is worth tracking across all legs, not just Materials.
- A partial TRADE-LOG gap (EOD-only, no Market-Open/Midday) is a distinct enough pattern from L-018's full-day-gap criterion that it needs its own lightweight check, rather than waiting for a 3rd full-day gap to trigger a fix that wouldn't have caught this one anyway.

### Adjustments for Next Week

- Broaden the empty-sector-leg check beyond Materials-only to any leg in the stall-breaker's sector screen: track whether the *same* leg comes up empty on 2 consecutive refresh cycles (regardless of which sector), and if so, propose a 4th sector or a loosened liquidity/market-cap floor for that leg specifically (L-019, generalizes and replaces L-016).
- Before logging the day's first TRADE-LOG entry, verify the previous trading session's log has all three expected entries (Market-Open, Midday, EOD); if any are missing, log a one-line retroactive gap note rather than letting it pass silently (L-020).
- No further action needed on the deployment cap (L-015 resolved) — continue applying it as a hard constraint with no monitoring lesson required going forward.

### Rule Changes This Week

- L-015 ("track chase-risk vs. deployment cap as binding constraint") hit its Sep 11 review-by date. Retired, not promoted: its question is answered by evidence, not by a rule change — the existing 75-85% cap is validated as-is (CRWD -6.55%, IONQ -6.71%, both cap-blocked names would have lost money). No TRADING-STRATEGY.md change; the standing deployment band already covers this.
- L-016 ("Materials leg empty on stall-breaker refresh") hit its Sep 11 review-by date. Retired, not promoted: its specific trigger (the *same* leg empty on 2 consecutive cycles) was never met — Materials was fine again by Sep 1 (CRH added), and this week's empty leg was Technology instead, a different sector. Superseded by new lesson L-019, which generalizes the same tracking logic to any leg. No TRADING-STRATEGY.md change.
- No risk-rule changes — trailing stops, the -7% cut, position sizing caps, the 3-trades/week cap, and no-options remain untouched.

### Overall Grade: B+ (zero trades in a week the S&P itself was flat-to-down, so no relative cost to patience this time; the buy-side gate stayed vindicated for a 3rd straight review and the deployment-cap question was conclusively settled with real avoided-loss evidence on two separate names — held back only by a recurring, still-unresolved logging-gap pattern and an empty Technology screening leg)

## Week ending 2026-09-18

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $101,232.42 (Sep 11 close) |
| Ending portfolio | $99,237.39 (live pull; `balance_asof` 2026-09-17, one session lagged per Operational Rules — provisional) |
| Week return | -$1,995.03 (-1.97%) |
| S&P 500 week | -0.08% (SPY 762.25 -> 761.62, Sep 11 close -> Sep 18 close via `alpaca.sh bars`, adjustment=all; Perplexity again returned confused/stale reads — its lead "-0.80%" figure, sourced to Morningstar, was actually for the week ending Sep 11, not Sep 18, and other snippets showed SPX raw closes ranging inconsistently from 7,551 to 7,660 across sources — cross-checked against SPY ground-truth bars per established methodology) |
| Bot vs S&P | -1.89% |
| Trades | 1 closed (W:1 / L:0 / open:0 — LNG mechanical stop-out); 0 new entries placed (0/3 weekly cap used) |
| Win rate | 100% (1 of 1 closed trades this week) |
| Best trade | LNG +1.77% (only closed trade) |
| Worst trade | LNG +1.77% (only closed trade) |
| Profit factor | N/A (only a winner this week, no losers to divide by) |

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |
|--------|-------|------|-----|-------|
| LNG | $263.63 (74 sh, Aug 6 fill) | $268.291351 (Sep 16, avg fill) | +$344.94 (+1.77%) | 10% GTC trailing stop (order 974c3bfc) triggered automatically ~2 minutes post-open (13:32:53 UTC); HWM $299.17, stop $269.253. Corpus Christi Stage 3 thesis not invalidated — ordinary pullback off the high-water mark, not a thesis-break cut. |

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |
|--------|-------|-------|------------|------|
| CVX | $193.860947 (95 sh) | $208.94 | +$1,432.51 (+7.78%) | Two 10% trailing GTC orders, 7f5acb83 (54 sh) + e328a200 (41 sh), stop $196.002, HWM $217.78 |
| ECL | $281.93 (70 sh) | $269.46 | -$872.90 (-4.42%) | 10% trailing GTC, order 64b1066c, stop $265.797, HWM $295.33 |
| ET | $21.68 (900 sh) | $21.15 | -$477.00 (-2.45%) | 10% trailing GTC, order f900c3f3, stop $19.64601, HWM $21.8289 |

### Skip Scoreboard

Rows >= 5 sessions old scored this week (Ref -> +5 trading-session close, via `alpaca.sh bars`):

| Ticker | Ref (date) | +5d close | +5d % | Verdict |
|--------|------------|-----------|-------|---------|
| IONQ | 39.52 (Sep 8) | 37.05 (Sep 15) | -6.25% | avoided-loss |
| NEE | 83.42 (Sep 8) | 81.09 (Sep 15) | -2.79% | skip-right |
| UEC | 11.515 (Sep 8) | 10.19 (Sep 15) | -11.51% | avoided-loss |
| COP | 137.07 (Sep 11) | 131.84 (Sep 18) | -3.81% | avoided-loss |
| VLO | 385.37 (Sep 11) | 413.02 (Sep 18) | +7.18% | missed |
| PARR | 83.63 (Sep 11) | 84.375 (Sep 18) | +0.89% | skip-right |

Verdict counts (new rows this week): missed 1, skip-right 2, avoided-loss 3. Total missed gains: +7.18%. Total avoided losses: -21.57% (sum of IONQ/UEC/COP). Missed:avoided ratio: 1:3 — the 4th straight gate-favorable-leaning read (0:4 Aug 28, 0:3 Sep 4, 0:1 Sep 11, 1:3 this week), but the first of the four to include a genuine "missed" verdict since Aug 21. **Gate calibration verdict: still sound overall, not an escalation trigger** (missed 1 < avoided-loss 3) — but VLO's clean +7.18% miss and PARR's borderline drift toward missed are consistent with this week's other finding (see What Didn't Work/Key Lessons) that chase-risk judgment, not catalyst freshness, is now the layer most often costing real opportunities. GEV/BE/MU (Sept 16 refresh rows) are only 2 sessions old — not yet 5, carried forward. **Pruned this review** (overdue by roughly one review cycle, the same lagging-prune pattern self-corrected at the Sep 11 review): XOM/PSX/STLD/MLM (Aug 19 rows, scored at the Aug 28 review, 13 sessions past their scoring reference point) and VST/CEG/MP/AMAT (Aug 24 rows, also scored at the Aug 28 review, 13 sessions past) and ET/FCX/MRVL (Aug 26 rows, scored at the Sep 4 review using the Sep 2 close, 11 sessions past). WMB/CRM/CRWD (Aug 28 rows, scored at the Sep 4 review using the Sep 4 close, 9 sessions past) and TRGP/AAPL/CRH (Sep 1 rows, scored at the Sep 11 review using the Sep 9 close, 7 sessions past) are retained one more review, not yet past 10.

### What Worked

- LNG's 10% mechanical trailing stop functioned exactly as designed — triggered automatically ~2 minutes post-open on Sep 16, locking in a +1.77% gain on a position that had run as high as +12.45% unrealized (Sep 3), with zero manual intervention and the Corpus Christi Stage 3 thesis never broken.
- A genuine data-quality near-miss was caught before it could cost anything: VLO's apparent "Sept 16 $2.5B buyback" headline traced back to the recycled Feb/July 2026 authorizations and was correctly excluded, extending L-002's clean track record.
- L-017 (shared-coverage catalyst ownership) ran a full 2-week compliance cycle with zero fresh incidents since the Sept 1 WMB->ET correction and was promoted to a permanent Buy-Side Gate rule; L-018 (full-day TRADE-LOG gap) also hit its review-by date clean, with zero 3rd-gap occurrence across the monitoring window.
- The desk self-identified and corrected a real calibration gap this week rather than repeating it indefinitely: GEV's Sept 16 catalyst was excluded citing "the same chase-risk pattern that sidelined CRM/CRWD" despite only a +4.90% realized reaction — a fraction of CRM/CRWD's actual +20-22% blowout pops — leading to a bounded, evidence-based gate fix (see Rule Changes).
- Risk mechanics held clean across all three remaining positions all week — none came within range of the -7% cut or the +15%/+20% tighten thresholds, and every stop ratcheted mechanically stop-only-up.

### What Didn't Work

- Zero new trades for the 2nd consecutive week (Sep 8-11, Sep 14-18) — triggering STEP 5's mandatory gate-calibration review this session.
- LNG's Sep 16 stop-out cut deployment from ~78.5% to ~58% with no same-week replacement entry, leaving the book under the 75-85% target band for 3 straight sessions (Sep 16-18) with ample headroom sitting idle.
- The bot lost -1.97% in a week the S&P was essentially flat (-0.08%), a -1.89% relative gap — driven mainly by ECL (-4.42% unrealized) and ET (-2.45% unrealized) drifting further into the red during FOMC-week volatility, not by any rule breach.
- NEE's Sept 14-dated, multi-source-confirmed catalyst technically cleared the freshness gate on Sept 15 but was skipped for having only ~6.5% of deployment headroom remaining at the time (pre-LNG-exit) — a real, if modest, missed opportunity the skip-scoreboard doesn't fully capture since NEE ultimately drifted down, not up.
- VLO (+7.18%) scored a genuine "missed" verdict this week and PARR is trending the same way — the clearest evidence yet that an over-tight chase-risk judgment, not catalyst freshness, is now the layer costing real opportunities.

### Key Lessons

- A "chase risk" judgment without a numeric bar can quietly become over-tight: GEV's +4.9% realized reaction was treated the same as CRM/CRWD's +20-22% blowout pops, when the two situations are not comparable — formalizing a threshold (this week's fix) keeps the gate consistent instead of relying on session-to-session pattern-matching.
- An empty stall-breaker leg recurring on the same sector (Materials, Sept 11 and Sept 16) two cycles running is a screen-design problem, not noise — L-019's own directive correctly called for a fix as soon as its trigger condition was met, ahead of its formal review-by date.
- A mechanically clean stop-out (LNG) can still leave a real cost on the table if the deployment gap it opens goes unaddressed for days — the buy-side gate's job isn't done once a position exits; refilling the resulting headroom needs the same urgency as finding the original entry.

### Adjustments for Next Week

- Before counting or excluding an analyst price-target/rating action as a catalyst, explicitly find its own dated source; label it "dateless, excluded" if no explicit date turns up within 2 search attempts (L-021).
- Monitor the new 15%-realized-reaction chase-risk threshold for false positives — a catalyst admitted under it that promptly reverses (L-022).
- Monitor the loosened Materials-leg (or any leg's) liquidity/market-cap floor for false positives or execution issues on any newly-admitted thin-liquidity name (L-023).
- Track deployment now that headroom is wide open (58% vs. the 75-85% band) following LNG's exit — flag if it stays under-deployed for 2 more sessions/reviews without a clear catalyst-driven explanation (L-024).

### Rule Changes This Week

- L-017 ("verify company/project ownership before adding a shared-coverage catalyst name") hit its Sep 18 review-by date having been complied with every session since 2026-09-04 (2+ straight weeks) with zero fresh misattribution incidents. Promoted to a permanent process rule in TRADING-STRATEGY.md (Buy-Side Gate section) — see Rule Changelog. Retired from Active Lessons as promoted.
- L-018 ("recurring full-day TRADE-LOG gap") hit its Sep 18 review-by date. Retired, not promoted: zero 3rd full-day gap occurred across the full monitoring window (Sept 4-18); its conditional directive never fired, and ongoing gap-checking is already covered by L-020's partial-gap directive. No TRADING-STRATEGY.md change.
- L-019 ("empty stall-breaker sector leg, any leg") triggered ahead of its Sep 25 review-by date: Materials came up empty on both the Sept 11 and Sept 16 refresh cycles (2 consecutive), meeting its own escalation trigger. Promoted/generalized to a permanent process rule in TRADING-STRATEGY.md (Buy-Side Gate section) — a leg empty 2 consecutive cycles now gets its liquidity/market-cap floor loosened on the next refresh. Retired from Active Lessons as promoted; new lesson L-023 opened to monitor the new rule for false positives.
- New Buy-Side Gate calibration rule per STEP 5 (2nd consecutive zero-new-trade week: Sept 8-11, Sept 14-18): chase-risk exclusion is now defined numerically — a catalyst's already-realized price reaction of >=15% is chase risk and excluded; a reaction below 15% does not by itself disqualify an otherwise-clearing catalyst. Evidence: GEV's Sept 16-dated Vineyard Wind/Nantucket settlement was excluded citing the same chase-risk pattern as CRM/CRWD despite only a +4.90% reaction (Sept 17 close) vs. CRM/CRWD's +20.3%/+22.6% reactions that legitimately justified the Aug 28 exclusion. Process/gate calibration only — trailing stops, the -7% cut, position sizing caps, the 3-trades/week cap, and no-options all remain untouched. Review-by 2026-10-02 (LESSONS.md L-022) to check for false-positive entries admitted under the new bar.
- STEP 5's zero-trade-week process-only requirement satisfied via new lesson L-021 (verify analyst PT/rating actions have a findable dated source before counting/excluding them) — LESSONS.md only, no TRADING-STRATEGY.md change.

### Overall Grade: C+ (risk management stayed clean — LNG's mechanical stop worked exactly as designed and no position came near a rule breach — but a 2nd consecutive zero-new-trade week, a -1.89% relative gap to a flat S&P, and a genuine "missed" verdict on VLO pinpointed a real, fixable over-tightness in the gate's chase-risk judgment, which this review corrected with a bounded, evidenced numeric threshold)

## Week ending 2026-09-25

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $99,269.19 (Sep 18 EOD) |
| Ending portfolio | $96,758.94 (live pull; `balance_asof` 2026-09-24, one session lagged per Operational Rules — provisional) |
| Week return | -$2,510.25 (-2.53%) |
| S&P 500 week | +1.28% (SPY 761.62 -> 771.35, Sep 18 close -> Sep 25 close via `alpaca.sh bars`, adjustment=all; Perplexity read "+0.7%" was measured through Thursday's close only — cross-checked against SPY ground-truth bars per established methodology) |
| Bot vs S&P | -3.81% |
| Trades | 1 closed (W:0 / L:1 / open:0 — ET -7% manual cut); 0 new entries placed (0/3 weekly cap used) |
| Win rate | 0% (0 of 1 closed trades this week) |
| Best trade | ET -7.29% (only closed trade) |
| Worst trade | ET -7.29% (only closed trade) |
| Profit factor | 0.00 (no winners; losers -$1,422.00) |

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |
|--------|-------|------|-----|-------|
| ET | $21.68 (900 sh, Sep 1 fill) | $20.10 (Sep 25, avg fill, market sell 84125a7b) | -$1,422.00 (-7.29%) | Cut at -7% per rule at the midday scan (unrealized_plpc -7.24% vs $20.1624 trigger); GTC trail f900c3f3 canceled first to free shares. Gradual multi-session grind (-2.40% Sep 18 -> -5.30% Sep 23 -> -6.09% Sep 24 -> cut), macro/oil/yield pressure, no company-specific thesis break. Energy's 1st failed trade in sequence (LNG Sep 16 was a win) — 2-failure sector exit NOT triggered. |

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |
|--------|-------|-------|------------|------|
| CVX | $193.860947 (95 sh) | $204.45 | +$1,005.96 (+5.46%) | Two 10% trailing GTC orders, 7f5acb83 (54 sh) + e328a200 (41 sh), stop $196.002, HWM $217.78 |
| ECL | $281.93 (70 sh) | $279.49 | -$170.80 (-0.87%) | 10% trailing GTC, order 64b1066c, stop $265.797, HWM $295.33 |

Deployment 40.29% / cash 59.71% — far below the 75-85% band (9th+ consecutive session below band since LNG's Sep 16 exit).

### Skip Scoreboard

Rows >= 5 sessions old scored this week (Ref -> +5 trading-session close, via `alpaca.sh bars`):

| Ticker | Ref (date) | +5d close | +5d % | Verdict |
|--------|------------|-----------|-------|---------|
| GEV | 882.43 (Sep 16) | 951.655 (Sep 23) | +7.84% | missed |
| BE | 259.21 (Sep 16) | 275.115 (Sep 23) | +6.14% | missed |
| MU | 927.30 (Sep 16) | 1072.18 (Sep 23) | +15.62% | missed |

Verdict counts (new rows this week): missed 3, skip-right 0, avoided-loss 0. Total missed gains: +29.60%. Total avoided losses: 0.00%. Missed:avoided ratio: 3:0 — the most missed-skewed read of the challenge (prior peak 2:1 on Aug 21), following 1:3 last week. **Gate calibration verdict: too tight — escalation trigger** (see Rule Changes). GEV is the cleanest evidence: its Sep 16-dated Vineyard Wind settlement was two-source confirmed with a modest +4.9% reaction, yet aged out of the 2-session freshness window and was dropped Sep 23 as "stale" while the stock kept grinding higher (+8.47% by Sep 25). META/TXN/XOM/LNG (Sep 23 rows) are 2 sessions old — carried forward (Sep 25 marks: META +1.99%, TXN +2.42%, XOM +1.18%, LNG -1.65%). **Pruned this review** (verdicts >10 sessions old): WMB/CRM/CRWD (Aug 28 rows, scored at Sep 4 close, 15 sessions past), TRGP/AAPL/CRH (Sep 1 rows, scored at Sep 9 close, 12 sessions past), and the Sep 1 ET "TRADE FLAGGED" row (executed as a trade Sep 1, not a skip; now closed). IONQ/NEE/UEC (scored at Sep 15 close, 8 sessions) and COP/VLO/PARR (scored at Sep 18 close, 5 sessions) retained.

### What Worked

- The -7% manual cut executed exactly per rule on ET: trigger identified in advance (EOD Sep 24 flagged the $20.16 level), market-open correctly held at -6.48%, midday cut at -7.24% with stop-cancel -> close -> `orders closed`/`positions` verification all logged. Loss capped at -7.29%, no hesitation, no averaging down.
- Sector-exit rule applied correctly: ET logged as energy's 1st failed trade in sequence (LNG was a win), so CVX was properly held rather than dumped on a misread of the 2-failure rule.
- Data-quality discipline held: Perplexity's exact-repeat WTI/Brent print (Sep 24) and implausible VIX timestamps (Sep 24, 25) were flagged suspect and cross-checked via bars/WebSearch; Perplexity's Thursday-only S&P weekly figure was caught again today.
- L-021 ran clean all week — dateless PT actions (VLO, CVX, ECL, MU, several META) consistently labeled "dateless, excluded"; only the two-outlet Sep 23-dated KeyBanc/Cantor META raises were counted.
- The Sep 21-22 automation gap was detected and flagged on the first session back (Sep 23), with live Alpaca state confirming no missed fills or stop events during the gap.

### What Didn't Work

- 3rd consecutive zero-new-trade week (Sep 8-11, Sep 14-18, Sep 21-25; 18 straight no-trade sessions since the Sep 1 ET buy) — STEP 5 gate-calibration change mandatory again.
- Bot -2.53% vs S&P +1.28% (-3.81% relative), the worst relative week of the challenge: ET's realized -$1,422 cut plus CVX giving back oil-driven gains, while the idle ~42-60% cash sat out a rising tape.
- Deployment fell from ~58% to 40.29% after the ET cut — L-024's escalation trigger was met Sep 23 and nothing redeployed; half the book is cash in a Bull-regime (HMM 97.9%) market.
- Skip scoreboard 3:0 missed (GEV +7.84%, BE +6.14%, MU +15.62%) — the freshness window aged out a still-working, two-source-confirmed catalyst (GEV) rather than admitting it.
- The 15% chase-risk bar was misapplied to META on Sep 25: the rule measures the reaction "since its own date", but the desk measured from the Sep 18 pre-event close (+16.97%) rather than the Sep 22 close before the Sep 23-dated catalyst (+5.58%). The exclusion happened to avoid a -3.4% Sep 25 dip, but it was the wrong base.
- Full 2-trading-day automation gap (Sep 21-22: zero pre-market/market-open/midday/EOD runs persisted) plus the Sep 24 pre-market entry not landing before market-open (market-open ran pre-market STEPS 1-3 inline) — two scheduling failures in one week.

### Key Lessons

- A 2-session freshness window is too short for multi-week catalysts (settlements, contract wins) that keep working after the reaction day: GEV was two-source confirmed with a modest reaction, then disqualified purely by the calendar while its trend continued.
- A numeric rule is only as good as its measurement base — the 15% chase bar must be measured from the close before the catalyst's own date, or pre-event drift gets double-counted as reaction.
- Mechanical exits without mechanical re-entry process compound: two stop/cut exits (LNG, ET) took deployment from ~78% to ~40% in 8 sessions while the gate produced zero entries — refilling headroom needs a forced, fully-specified candidate each session, not just a watchlist.
- Scheduler failures are silent unless something checks for them: the only reason the Sep 21-22 gap surfaced was L-020's log check — it should be a permanent rule and extend to the commit history.

### Adjustments for Next Week

- Apply the widened catalyst-freshness window (up to 5 sessions if two-source confirmed AND bars show positive follow-through above the pre-catalyst close AND realized reaction <15%) and log every entry admitted under it for false-positive review (L-025).
- Measure the 15% chase-risk bar from the close immediately before the catalyst's own date; log both the base date/close and the % in every chase-risk evaluation (L-026).
- While deployment is below 75%, every pre-market must hand market-open at least one fully-specified trade idea (entry/stop/target/size) for hard-check, or log an explicit per-name reason why none of the watchlist qualifies (L-027).
- At every pre-market, check `git log` for the prior session's four routine commits (pre-market, market-open, midday, EOD); if any is missing, send one ClickUp alert naming the missing run(s) that session (L-028).

### Rule Changes This Week

- L-020 ("partial TRADE-LOG gap") hit its Sep 25 review-by having been complied with every session since 2026-09-11 (2 straight weeks); it caught both a partial gap (Sep 10) and was the mechanism that surfaced the full Sep 21-22 gap on Sep 23. Promoted to a permanent Operational Rule in TRADING-STRATEGY.md (gap check before the day's first TRADE-LOG entry, covering partial and full-day gaps). Retired from Active Lessons as promoted.
- New Buy-Side Gate calibration per STEP 5 (3rd consecutive zero-new-trade week): catalyst freshness window "dated today OR within the prior 2 trading sessions if two-source confirmed" -> "dated today OR within the prior 5 trading sessions if two-source confirmed AND bars show the stock closed above its pre-catalyst close on the prior session AND the realized reaction is <15%". Evidence: this week's 3:0 missed skip scoreboard (+29.60% missed vs 0% avoided), GEV (+7.84%) dropped Sep 23 as stale despite a two-source-confirmed Sep 16 catalyst with only +4.9% initial reaction; L-024 deployment escalation (40.29% deployed). Process/gate calibration only — trailing stops, -7% cut, position sizing caps, 3-trades/week cap, and no-options untouched. Review-by 2026-10-09 (LESSONS.md L-025).
- Clarification (not a loosening, removes ambiguity): the 15% chase-risk bar is measured from the close immediately before the catalyst's own date. Evidence: META Sep 25 exclusion used the Sep 18 base (+16.97%) instead of the Sep 22 pre-catalyst close (+5.58%). Monitored under L-022/L-026.
- L-021/L-022/L-023/L-024 not yet at review-by (2026-10-02) — carried. L-024's escalation is resolved by the freshness-window change above plus new process lesson L-027.
- STEP 5 zero-trade-week process adjustment satisfied via L-027 (forced fully-specified candidate while under-deployed) and L-028 (routine-commit gap alerting).

### Overall Grade: D+ (rules executed cleanly — the ET -7% cut, stop verification, and data-quality checks were textbook — but a 3rd straight zero-entry week, a -3.81% relative gap to a rising S&P, deployment collapsing to ~40%, a 3:0 missed skip scoreboard, a misapplied chase-bar base, and a 2-day automation gap made this the weakest week of the challenge)

## Week ending 2026-10-02

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $96,758.94 (Sep 25 EOD; matched Alpaca last_equity on Sep 28) |
| Ending portfolio | $95,742.61 (live pull; `balance_asof` 2026-10-01, one session lagged per Operational Rules — provisional; matches Oct 2 logged EOD) |
| Week return | -$1,016.33 (-1.05%) |
| S&P 500 week | -0.22% (SPY 771.35 -> 769.65, Sep 25 close -> Oct 2 close via `alpaca.sh bars`, adjustment=all; Perplexity read "+0.19%" with no reconstructable Mon-Fri base — discarded per established SPY ground-truth methodology) |
| Bot vs S&P | -0.83% |
| Trades | 2 new entries (NTRA Sep 28, BMY Sep 29 — both open); 0 closed (W:0 / L:0 / open:2); 2/3 weekly cap used |
| Win rate | n/a (0 closed trades this week) |
| Best trade | CVX +6.62% unrealized (open; no closed trades) |
| Worst trade | BMY -4.02% unrealized (open; ex-div $0.63 Oct 2 — div-adjusted ~-3.0%) |
| Profit factor | n/a (no closed trades) |

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |
|--------|-------|------|-----|-------|
| — | — | — | — | No closed trades this week. All 5 GTC trailing stops rested untriggered; no -7% cuts. |

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |
|--------|-------|-------|------------|------|
| BMY | $63.713797 (295 sh, Sep 29) | $61.15 | -$756.32 (-4.02%) | 10% trailing GTC, order 72cc2eb8, stop $57.717, HWM $64.13; manual cut ~$59.25 |
| CVX | $193.860947 (95 sh) | $206.69 | +$1,218.76 (+6.62%) | Two 10% trailing GTC orders, 7f5acb83 (54 sh) + e328a200 (41 sh), stop $196.002, HWM $217.78 |
| ECL | $281.93 (70 sh) | $273.70 | -$576.10 (-2.92%) | 10% trailing GTC, order 64b1066c, stop $265.797, HWM $295.33 |
| NTRA | $411.85 (45 sh, Sep 28) | $410.35 | -$67.50 (-0.36%) | 10% trailing GTC, order 6416eac5, stop $384.72075, HWM $427.4675 |

Deployment 78.65% / cash 21.35% — back inside the 75-85% band since Sep 29 (4 straight sessions), up from 40.29% at last review. Sector mix: Health Care 2 (NTRA, BMY), Energy 1 (CVX), Materials 1 (ECL). Stop expiries: ECL Oct 26, CVX Oct 29.

### Skip Scoreboard

Rows >= 5 sessions old scored this week (Ref -> +5 trading-session close, via `alpaca.sh bars`):

| Ticker | Ref (date) | +5d close | +5d % | Verdict |
|--------|------------|-----------|-------|---------|
| META | 736.595 (Sep 23) | 725.235 (Sep 30) | -1.54% | skip-right |
| TXN | 271.405 (Sep 23) | 280.07 (Sep 30) | +3.19% | missed |
| XOM | 158.68 (Sep 23) | 162.92 (Sep 30) | +2.67% | skip-right |
| LNG | 273.02 (Sep 23) | 269.005 (Sep 30) | -1.47% | skip-right |

Verdict counts (new rows this week): missed 1, skip-right 3, avoided-loss 0. Total missed gains: +3.19%. Total avoided losses: 0.00%. Missed:avoided ratio: 1:0 (vs 3:0 last week). **Gate calibration verdict: roughly calibrated** — the widened 5-session window admitted 2 entries (NTRA, BMY) and the only miss (TXN) barely cleared the +3% line with no dated catalyst (dividend-hike date unconfirmed). META's Sep 28 live-revalidation skip was correct (Sep 23 reaction fully erased; -1.54% at +5d). No escalation. Sep 28 rows (INTC/AVGO/MPC/NTRA/BMY) and Oct 1 UEC row carried (<5 sessions). **Pruned this review** (verdicts >10 sessions old): IONQ/NEE/UEC (Sep 8 rows, scored at Sep 15 close, 13 sessions past). COP/VLO/PARR (scored Sep 18, 10 sessions) and GEV/BE/MU (scored Sep 23, 7 sessions) retained.

### What Worked

- Streak broken at 18 sessions: the L-025 freshness widening + L-027 forced fully-specified candidate produced two gate-clearing entries in two sessions (NTRA Sep 28, BMY Sep 29), each with documented two-source catalyst, follow-through vs pre-catalyst base, and chase-bar % (L-026).
- Deployment restored 40.29% -> 78.65% in 2 sessions and held in band 4 straight sessions — L-024 resolved.
- Live re-validation caught META at open Sep 28 (catalyst reaction erased below the $736.595 base) — scored skip-right (-1.54%).
- Capacity discipline: MU/UEC conditional replacements correctly held (would have pushed deployment ~97-98%); unused 3rd slot allowed to expire rather than force.
- Process compliance clean every session: L-021 dateless-PT labeling, L-028 commit checks (all four routine commits present Sep 25-Oct 1), Operational Rule TRADE-LOG gap check — zero gaps, zero automation failures.

### What Didn't Work

- Bot -1.05% vs S&P -0.22% (-0.83% relative); phase P&L -4.26%, 11th straight negative reading.
- Both new entries underwater at week end: BMY -4.02% (entered 3 sessions before a known Oct 2 ex-div; ex-div pushed it nominally below its $61.18 pre-catalyst base), NTRA -0.36% after a +3.79% peak (HWM $427.47).
- Both entries came from the 3rd-sector (Health Care) leg — 2 of 4 positions now in one non-top-2 sector, a concentration the gate doesn't track.
- ECL -2.92% and drifting (weakest pre-existing holding, ~3% above its stop); CVX gave back to +6.62% on softer oil, no tighten trigger reached.
- Perplexity's S&P weekly figure again unusable (+0.19% vs SPY bars -0.22%).

### Key Lessons

- The process fixes from last review worked mechanically: a forced, fully-specified candidate plus a wider (bounded) freshness window converts a stalled watchlist into entries within one session.
- Known ex-div dates inside the follow-through window distort the pre-catalyst-base test; the base comparison must be dividend-adjusted or the thesis check misfires.
- The stall-breaker's 3rd-sector leg can end up supplying the whole refill — sector concentration needs an explicit check at entry, since "follow sector momentum" favors the top-2 legs.
- GTC trailing stops expire (ECL Oct 26, CVX Oct 29); expiry needs a mechanical renewal check, not an EOD heads-up line.

### Adjustments for Next Week

- When a held or candidate name has an ex-div date inside its L-025 follow-through/thesis window, compare price to the dividend-adjusted pre-catalyst base and log both figures (L-029).
- At every new-entry gate check, log the post-fill sector count; if the entry would put a 3rd position in one sector, skip and log it as a concentration skip (L-030).
- At every EOD, list GTC stop expiries within 5 trading sessions; renew (cancel + re-place at the same/higher stop, never lower) at the next market-open and verify via `alpaca.sh orders` (L-031).

### Rule Changes This Week

- L-021 ("Verify analyst PT/rating actions have a findable dated source") hit its Oct 2 review-by with compliance every session Sep 18-Oct 2 (2+ weeks), correctly excluding dateless PTs (CVX, ECL, META, INTC, MPC, AVGO) while admitting only dated ones (RBC NTRA $460 Sep 25, Piper BMY $82 Sep 16) as support. Promoted to a permanent Buy-Side Gate rule in TRADING-STRATEGY.md. Retired as promoted.
- L-022 (15% chase-bar monitoring) retired at review-by, not promoted: one entry admitted under the sub-15% bar (NTRA, +11.15%) — no prompt reversal (-0.36% after 4 sessions, peak +3.79%). Rule stands; ongoing entry tracking continues under L-025/L-026.
- L-023 (loosened liquidity floor monitoring) retired at review-by, not promoted: no loosened-floor name was added across the full window — no evidence either way. Rule stands.
- L-024 (deployment tracking) retired at review-by, resolved: deployment back in band (78.65%) since Sep 29.
- L-025 report (entries admitted under the 3-5-session extension): NTRA (4 sessions back) -0.36%, BMY (3 sessions back) -4.02% (div-adjusted ~-3.0%). Neither hit the -7% cut; both still inside their 5-session check window. No false positive yet — carried to Oct 9.
- No zero-trade week — STEP 5 escalation not triggered. No risk rules touched.

### Overall Grade: C+ (process repaired and executed cleanly — streak broken, two fully-documented gate-clearing entries, deployment 40% -> 79%, correct META and capacity skips, zero automation gaps — but a -0.83% relative week, both new entries underwater, Health Care concentration, and phase P&L at -4.26% keep it average)

## Week ending 2026-10-09

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $95,742.61 (Oct 2 EOD; matched Alpaca last_equity on Oct 5) |
| Ending portfolio | $94,967.34 (Oct 9 logged EOD; live pull $94,972.53, `balance_asof` 2026-10-08 — one session lagged per Operational Rules, provisional) |
| Week return | -$775.27 (-0.81%) |
| S&P 500 week | +1.15% (SPY 769.65 -> 778.51, Oct 2 close -> Oct 9 close via `alpaca.sh bars`, adjustment=all; Perplexity +1.09% — consistent) |
| Bot vs S&P | -1.96% |
| Trades | 3 new entries (AVGO Oct 5, AVGO add Oct 6, MRVL Oct 7 — all open); 2 closed (BMY, NTRA — prior-week entries) (W:0 / L:2 / open:4 positions); 3/3 weekly cap used |
| Win rate | 0% (0/2 closed) |
| Best trade | NTRA -4.62% (best closed; trail stop); CVX +9.31% unrealized (open) |
| Worst trade | BMY -7.51% (-$1,411.22, -7% cut) |
| Profit factor | 0.00 ($0 winners / $2,267.57 losers) |

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |
|--------|-------|------|-----|-------|
| BMY | $63.713797 (295 sh, Sep 29) | $58.93 (Oct 5) | -$1,411.22 (-7.51%) | Manual -7% cut at midday; trail 72cc2eb8 canceled first. L-025 3-session extension entry — false positive. Div-adj ~-2.68% below base. |
| NTRA | $411.85 (45 sh, Sep 28) | $392.82 (Oct 7) | -$856.35 (-4.62%) | 10% trail 6416eac5 filled at open after Oct 6 reversal from $437.41 HWM (profit-taking, no adverse dated news). 2nd consecutive Health Care failure -> HC sector exit. |

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |
|--------|-------|-------|------------|------|
| AVGO | $363.239583 (48 sh: 16 Oct 5 + 32 Oct 6) | $361.871 | -$65.69 (-0.38%) | 10% trailing GTC e5e85854 (16) / fe866c18 (32), stop $342.756, HWM $380.84 |
| CVX | $193.860947 (95 sh) | $211.90 | +$1,713.71 (+9.31%) | Two 10% trailing GTC 7f5acb83 (54) + e328a200 (41), stop $196.002, HWM $217.78 |
| ECL | $281.93 (70 sh) | $281.83 | -$7.00 (-0.04%) | 10% trailing GTC 64b1066c, stop $265.797, HWM $295.33 |
| MRVL | $280.482 (60 sh, Oct 7) | $274.9967 | -$329.12 (-1.96%) | 10% trailing GTC 330c8e57, stop $258.327, HWM $287.03 |

Deployment 77.64% / cash 22.36% — in band all week except Oct 5 midday-EOD (66.65% after BMY cut), refilled next session. Sector mix: Technology 2 (AVGO, MRVL ~35.7% of equity), Energy 1 (CVX), Materials 1 (ECL); Health Care exited. Stop expiries: ECL Oct 26, CVX Oct 29 (L-031).

### Skip Scoreboard

Rows >= 5 sessions old scored this week (row date -> +5 trading-session close, via `alpaca.sh bars`):

| Ticker | Ref (date) | +5d close | +5d % | Verdict |
|--------|------------|-----------|-------|---------|
| INTC | 122.98 (Sep 28 row) | 116.27 (Oct 5) | -5.46% | avoided-loss |
| AVGO | 352.72 (Sep 28 row) | 362.52 (Oct 5) | +2.78% | skip-right (entered Oct 5 on new Oct 1 catalyst) |
| MPC | 393.26 (Sep 28 row) | 433.525 (Oct 5) | +10.24% | missed |
| NTRA | 412.35 (Sep 28 row) | 425.605 (Oct 5) | +3.21% | n/a — entered (closed -4.62%) |
| BMY | 62.89 (Sep 28 row) | 58.80 (Oct 5) | -6.50% | n/a — entered (cut -7.51%) |
| UEC | 9.43 (Oct 1 row) | 9.15 (Oct 8) | -2.97% | skip-right |

Verdict counts (true skips): missed 1, skip-right 2, avoided-loss 1. Total missed gains: +10.24%. Total avoided losses: 5.46%. Missed:avoided ratio: 1:1 (vs 1:0 last week). **Gate calibration verdict: calibrated** — the lone miss (MPC) had no company-specific dated catalyst (sector-wide refining move; VLO doing the same, +9.48% vs Ref by Oct 8) — not a freshness-window problem; tracked under new L-034. Meanwhile the entries admitted by the widened window all lost. Oct 5 rows (MRVL/VLO/LMT) carried (4 sessions). **Pruned this review:** COP/VLO/PARR (Sep 11 rows) and GEV/BE/MU (Sep 16 rows) — verdicts >10 sessions old. META/TXN/XOM/LNG retained (7 sessions).

### What Worked

- Risk rules fired mechanically: BMY -7% cut same session it crossed (-7.51%, quote tight), NTRA trail took it out at -4.62% before the -7% line; HC sector exit applied on the 2nd failure.
- Deployment refilled within one session after the BMY cut (66.65% -> 78.9% via AVGO add), in band at every EOD otherwise.
- MRVL entry was a clean same-window gate case: Oct 6-dated Investor Day target raise, two-source, follow-through, +3.42% from base; L-029 ex-div and L-030 sector count logged.
- Process: L-028 caught the missing Oct 8 midday run and alerted next pre-market; L-026/L-029/L-030/L-031 logged at every applicable check.
- Skips held up: INTC (-5.46%) avoided, UEC/AVGO-Sep 28 correctly passed.

### What Didn't Work

- Bot -0.81% vs S&P +1.15% (-1.96% relative) — worst relative week since late Sep; phase P&L -5.03%, 16th straight negative reading.
- 0/2 closed trades won; both were extension-window entries (BMY 3 sessions, NTRA 4) — L-025's false-positive trigger fired.
- AI-semis concentration (AVGO+MRVL ~36% of equity) cost -$1,336.81 on Oct 8 alone (OpenAI revenue-miss selloff); L-030 count cap (2) didn't limit dollar exposure.
- Energy refiners (MPC +10.24%, VLO +9.48%) ran without us — gate can't see sector-level drivers.
- Oct 8 midday routine never ran (automation gap; no position at risk that day).

### Key Lessons

- The 5-session freshness widening converted a stall into entries but the admitted names had already spent their move — 3 extension entries, 0 winners, -$2.3k realized. Freshness matters more than deployment once in band.
- Position-count caps don't bound thematic risk; two names in one hot theme can be a third of the book.
- Misses now cluster in top-sector names with no company catalyst, not in stale-catalyst names.
- Trail stops on fast runners (NTRA +6% peak -> stop ~2% below mark after auto-ratchet) exit on ordinary profit-taking; that's the rule working, not a reason to touch it.

### Adjustments for Next Week

- At every new-entry/add gate check, log post-fill sector exposure as % of equity; if >40%, size down to fit or skip as a concentration skip (L-032).
- Freshness window reverted to 2 sessions; log 3-5-session-old two-source catalysts as "[3-5s]" HOLD scoreboard rows and report their verdicts at review (L-033).
- Tag every new scoreboard row lacking a company-specific dated catalyst "[no-cat]"; report the subset's missed:avoided at each review (L-034).

### Rule Changes This Week

- **Buy-Side Gate — catalyst freshness tightened back: 5 -> 2 sessions** (two-source, bars follow-through, <15% reaction conditions all kept). Per L-025's own directive: BMY (3-session extension entry) cut at -7.51% inside its window = false positive; NTRA -4.62%, AVGO add -1.18%. Changelog row added. Review-by 2026-10-23 (L-033).
- L-026 (chase-bar base logging) promoted to permanent Buy-Side Gate rule — 2 weeks' compliance.
- L-027 (fully-specified idea while <75%) promoted to permanent Buy-Side Gate rule — produced NTRA and the AVGO add.
- L-028 (missing-commit alert) promoted to permanent Operational Rule — caught Oct 8 midday gap.
- L-025 retired (trigger fired, acted on). L-029/L-030/L-031 carried to Oct 16 review-by.
- Not a zero-trade week — no STEP 5 escalation. No risk rules touched (stops, -7% cut, sizing caps, 3/week cap, no-options).

### Overall Grade: D+ (rules executed cleanly — -7% cut, trail exit, HC sector exit, one-session refill, MRVL clean entry, gap alerted — but -1.96% relative, 0/2 closed winners, profit factor 0.00, extension-window entries all lost, AI-semis concentration unbounded, phase P&L to -5.03%)

## Week ending 2026-10-16

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $94,967.34 (Oct 9 EOD) |
| Ending portfolio | $95,247.46 (Oct 16 logged EOD; live pull $95,245.35, `balance_asof` 2026-10-15 — one session lagged per Operational Rules, provisional) |
| Week return | +$280.12 (+0.29%) |
| S&P 500 week | -1.95% (SPY 778.51 -> 763.335, Oct 9 close -> Oct 16 close via `alpaca.sh bars`, adjustment=all; Perplexity -0.9% — inconsistent, discarded) |
| Bot vs S&P | +2.24% |
| Trades | 2 new entries (LMT Oct 12, LMT add Oct 13 — both open); 2 closed (MRVL cut, AVGO trail — prior-week entries) (W:0 / L:2 / open:3 positions); 2/3 weekly cap used |
| Win rate | 0% (0/2 closed) |
| Best trade | AVGO -7.19% (best closed; trail stop); CVX +16.06% unrealized (open) |
| Worst trade | MRVL -10.14% (-$1,707.12, -7% cut gapped through) |
| Profit factor | 0.00 ($0 winners / $2,960.22 losers) |

### Skip Scoreboard

Rows >= 5 sessions old scored this week (Ref -> +5 trading-session close, via `alpaca.sh bars`):

| Ticker | Ref (date) | +5d close | +5d % | Verdict |
|--------|------------|-----------|-------|---------|
| MRVL | 272.33 (Oct 5 row) | 265.85 (Oct 12) | -2.38% | n/a — entered Oct 7 (cut -10.14%) |
| VLO | 405.66 (Oct 5 row) | 436.205 (Oct 12) | +7.53% | missed [no-cat] |
| LMT | 506.25 (Oct 5 row) | 512.12 (Oct 12) | +1.16% | n/a — entered Oct 12 (open +7.97%) |

Verdict counts (true skips): missed 1, skip-right 0, avoided-loss 0. Total missed gains: +7.53%. Total avoided losses: 0.00%. Missed:avoided ratio: 1:0 (vs 1:1 last week). **L-034 [no-cat] subset:** this week 1:0 (VLO +7.53%, peaked +13.37% Oct 14); since tracking began 2:0 (MPC +10.24%, VLO +7.53% = +17.77% missed, 0 avoided). L-033 [3-5s]: no rows logged — no data. **Gate calibration verdict: calibrated for company-catalyst names, blind to #1-sector moves** — every miss in 2 weeks is a [no-cat] refiner; VLO's Citi/Wells $485 PT wave correctly failed second-source (latest found WF $389 Sep 1). No gate change now (L-034 review-by Oct 23); draft a bounded path under L-037. **Pruned this review:** META/TXN/XOM/LNG (Sep 23 rows, scored Sep 30, 12 sessions). Sep 28 rows (9 sessions) and UEC retained. No new scoreboard rows this week.

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |
|--------|-------|------|-----|-------|
| MRVL | $280.482 (60 sh, Oct 7) | $252.03 (Oct 13) | -$1,707.12 (-10.14%) | Manual -7% cut at open; gapped from -5.40% (Oct 12 close) through cut on AI-semis selloff (CXMT DRAM, Kospi -5.5%). Trail 330c8e57 canceled first. Tech failure #1. |
| AVGO | $363.239583 (48 sh: Oct 5 + Oct 6 add) | ~$337.13 avg (Oct 15) | ~-$1,253.10 (-7.19%) | 10% trails e5e85854/fe866c18 filled at open, gapped through $342.756 stop. Tech failure #2 -> Tech sector exit. |

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |
|--------|-------|-------|------------|------|
| CVX | $193.860947 (95 sh) | $224.99 | +$2,957.26 (+16.06%) | Two 10% trailing GTC 7f5acb83 (54) + e328a200 (41), stop $202.779, HWM $225.31 — **+15% crossed; tighten to 7% Mon open (~$209.54)** |
| ECL | $281.93 (70 sh) | $288.89 | +$487.20 (+2.47%) | 10% trailing GTC 64b1066c, stop $266.355, HWM $295.95 |
| LMT | $510.37 (26 sh: 13 Oct 12 + 13 Oct 13) | $551.038 | +$1,057.37 (+7.97%) | 10% trailing GTC 949bf0ce (13) + 39388294 (13), stop $497.826, HWM $553.14 |

Deployment 58.71% / cash 41.29% — **below 75-85% band** (2 sessions, since AVGO stop-out Oct 15). Sector mix: Energy 1 (CVX ~22.4% via appreciation), Industrials 1 (LMT ~15.0%), Materials 1 (ECL ~21.2%); Technology exited. Stall-breaker armed Mon Oct 19 (3 no-trade sessions). Stop expiries: ECL Oct 26, CVX Oct 29 (L-031). LMT Q3 earnings Oct 22 (gap risk).

### What Worked

- Beat the S&P by +2.24% in a -1.95% tape — first outperforming week since mid-Sep; phase P&L improved -5.03% -> -4.75%.
- LMT (Industrials diversifier) entered same-window on a two-source Oct 9 catalyst, +0.70%/+0.26% chase realized; now +7.97% with stops ratcheted to $497.83 — clean gate case.
- CVX ran to +16.06% (HWM $225.31); trail ratcheted 4 times this week, locking ~+4.6% minimum.
- Risk rules fired mechanically: MRVL cut at the open the session it crossed, AVGO trail exited, Tech sector exit applied on failure #2.
- Gate held on VLO: Citi/Wells $485 PT wave failed second-source search twice — no single-source entry forced. Zero automation gaps (all 15 routine entries present).

### What Didn't Work

- 0/2 closed again; both AI-semis exits gapped overnight past their lines (MRVL -10.14% vs -7%, AVGO -7.19% vs ~-5.6% stop) — -$2,960.22 realized.
- AVGO+MRVL (~35% of equity, one theme) passed L-030 (count 2) and L-032 (<40%) yet failed together inside 3 sessions.
- Deployment fell to 58.71% after the AVGO stop-out; refill screen found no gate-eligible name and the 3rd weekly slot lapsed unused.
- VLO ([no-cat]) ran +13.37% at peak without us — second straight week a top-sector refiner was missed.
- Profit factor 0.00 for the 2nd straight week; challenge still has zero closed winners since early Sep.

### Key Lessons

- Sector-count and sector-% caps don't capture sub-industry correlation; one macro theme took both Tech names through their stops.
- Overnight gaps, not intraday drift, did the damage: the -7% rule is executed correctly but realized losses run 2-3 points worse in correlated selloffs.
- The outperformance came from diversification (Energy, Industrials, Materials) while Tech bled — the L-030/L-032 direction is right but needs a theme-level check.
- The gate's misses are now exclusively [no-cat] #1-sector names; company-catalyst skips have been calibrated for 2 weeks.

### Adjustments for Next Week

- At every new-entry/add gate check, log combined same-theme/sub-industry exposure post-fill; if >25% of equity, size down or skip as a concentration skip (L-035).
- For every exit, log fill vs. cut/stop level as % slippage; report the total at review (L-036, measurement only).
- Before the Oct 23 review, draft a bounded [no-cat] sector-momentum entry spec (top-2 sector, bars RS vs sector ETF, half-size, all risk rules unchanged) and score it against every [no-cat] scoreboard row (L-037, draft only).

### Rule Changes This Week

- L-029 (dividend-adjusted pre-catalyst base) promoted to a permanent Buy-Side Gate rule — 2 weeks' compliance (BMY, MRVL, LMT checks). Changelog row added.
- L-030 (max 2 positions per sector) promoted to a permanent Buy-Side Gate rule — 2 weeks' compliance; tightening only. Changelog row added.
- L-031 (GTC expiry renewal) extended to Oct 30 — directive not yet triggered (ECL Oct 26 / CVX Oct 29 enter the 5-session window next week).
- L-032/L-033/L-034 carried to Oct 23 review-by. New L-035/L-036/L-037.
- Not a zero-trade week — no STEP 5 escalation. No risk rules touched (stops, -7% cut, sizing caps, 3/week cap, no-options).

### Overall Grade: C+ (+2.24% vs S&P in a down week, clean LMT entry now +7.97%, CVX +16%, risk rules and Tech sector exit executed mechanically, zero automation gaps — but 0/2 closed, -$2.96k realized from one correlated theme with gap-through slippage, profit factor 0.00, and deployment down to 58.7%)

## Week ending 2026-10-23

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $95,247.46 (Oct 16 EOD) |
| Ending portfolio | $97,550.97 (Oct 23 logged EOD = live pull; `balance_asof` 2026-10-22 — one session lagged per Operational Rules, provisional) |
| Week return | +$2,303.51 (+2.42%) |
| S&P 500 week | -0.46% (SPY 763.335 -> 759.83, Oct 16 close -> Oct 23 close via `alpaca.sh bars`, adjustment=all; Perplexity -1.43% — inconsistent, discarded) |
| Bot vs S&P | +2.88% |
| Trades | 3 new entries (RTX Oct 20, HAL Oct 20, DGX Oct 23 — all open); 0 closed (W:0 / L:0 / open:6 positions); 3/3 weekly cap used |
| Win rate | n/a (0 closed) |
| Best trade | CVX +20.30% unrealized (open); best new entry HAL +4.59% |
| Worst trade | RTX -1.21% unrealized (open) |
| Profit factor | n/a ($0 winners / $0 losers — no exits) |

### Skip Scoreboard

No rows reached 5 sessions this week (oldest open rows: Oct 19, 4 sessions) — no new verdicts. Interim reads (Ref -> Oct 23 close, bars; provisional, scored next review):

| Ticker | Ref (date) | Oct 23 close | Interim % | Note |
|--------|------------|--------------|-----------|------|
| CLF | 12.145 (Oct 19 row) | 13.89 | +14.37% | chase-skip at open ~$14.27 (+17.5%) -> -2.66% from skip price |
| IRON | 56.94 (Oct 19 row) | 74.665 | +31.13% | chase-excluded premarket; -5.53% from Oct 19 close $79.04 |
| STLD | 240.35 (Oct 19 row) | 241.67 | +0.55% | no catalyst cleared |
| TMO | 690.125 (Oct 19 row) | 673.84 | -2.36% | fade-rule skips Oct 21/22 — right so far |
| XOM | 179.01 (Oct 19 row) | 183.21 | +2.35% | [no-cat], theme-blocked (L-035) |
| NOC | 510.53 (Oct 20 row) | 551.625 | +8.05% | [3-5s]-type by Oct 23; concentration-blocked (L-030/L-035) |
| RTX / HAL / DGX | — | — | — | entered Oct 20 / Oct 20 / Oct 23 |

Verdict counts (true skips): none this week. Missed:avoided ratio: n/a (cumulative since Oct 9: missed 2, skip-right 2, avoided 1). **L-034 [no-cat] subset:** no new verdicts; since tracking 2:0 (MPC +10.24%, VLO +7.53%); VLO since its scored window reversed (Oct 16 $444.70 -> Oct 23 $419.35, -5.70%). **L-033 [3-5s]:** NOC only (+8.05% interim, but blocked by concentration caps regardless) — window question moot. **Gate calibration verdict: calibrated** — 3 gate-clean entries, 2 fade-rule skips (TMO, DGX Oct 22) both right on the day, DGX then entered on next-session follow-through. Ref-based scoring overstates chase skips (CLF/IRON interim gains are mostly pre-skip moves) -> L-039. **Pruned this review:** INTC/AVGO/MPC/NTRA/BMY (Sep 28 rows) and UEC (Oct 1) — verdicts >10 sessions old. Oct 5 rows (MRVL/VLO/LMT, 9 sessions) retained.

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |
|--------|-------|------|-----|-------|
| — | — | — | — | No exits this week. L-036 slippage: 0 exits, total slippage n/a. |

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |
|--------|-------|-------|------------|------|
| CVX | $193.860947 (95 sh) | $233.21 | +$3,738.16 (+20.30%) | 5% trailing GTC 491ac150, stop $222.053, HWM $233.74 (tightened 10->7% Oct 19, 7->5% Oct 23) |
| DGX | $242.87 (35 sh, Oct 23) | $241.89 | -$34.30 (-0.40%) | 10% trailing GTC 30c44a67, stop $219.897, HWM $244.33 |
| ECL | $281.93 (70 sh) | $288.58 | +$465.50 (+2.36%) | $20.50 trailing GTC 922d840e (renewed Oct 20, L-031), stop $272.08, HWM $292.58 |
| HAL | $33.3878 (200 sh, Oct 20) | $34.92 | +$306.44 (+4.59%) | 10% trailing GTC 25307bc7, stop $31.743, HWM $35.27 |
| LMT | $510.37 (26 sh) | $604.18 | +$2,439.06 (+18.38%) | 7% trailing GTC bb2d2742 (tightened Oct 23), stop $566.6676, HWM $609.32 |
| RTX | $193.34 (47 sh, Oct 20) | $191.01 | -$109.51 (-1.21%) | 10% trailing GTC 313ded6c, stop $177.30, HWM $197.00 |

Deployment 84.56% / cash 15.44% — back in band from Oct 20 (58.57% -> 75.29%), near top. 6/6 positions (max). Sector mix: Energy 29.87% (CVX, HAL), Industrials/A&D 25.31% (LMT, RTX), Materials 20.71% (ECL), Health Care 8.68% (DGX) — Energy/A&D over L-035's 25% and CVX ~22.7% (>20%) via appreciation only; no adds. All stops exp Jan 2027. ECL Q3 Oct 27 (gap risk, cushion ~5.7%).

### What Worked

- +2.88% vs S&P in a down week (2nd straight outperforming week); phase P&L -4.75% -> -2.45%, best since the negative streak began.
- Gate produced 3 clean same-window entries (RTX +0.65%, HAL +1.18%, DGX +1.70% vs base) — all two-source, all well under the chase bar; stall-breaker refresh (Oct 19) fed all three.
- Fade rule worked: TMO skipped twice (now -2.36% vs Ref), DGX skipped Oct 22 on -5.15% open, then entered Oct 23 after follow-through.
- Winners managed by the book: CVX tightened 10->7->5% (stop $222.05, locks ~+14.5%), LMT 10->7% after Q3 beat (stop $566.67, locks ~+11%); LMT open-time deferral (3% floor margin) was correct — tightened at a higher stop at midday.
- L-031 fired for the first time: ECL renewal via $-trail kept the stop from moving down. L-035 sized RTX to 24.70% and blocked NOC/XOM. Zero automation gaps.

### What Didn't Work

- Still zero closed winners since early Sep; gains are all unrealized and rest on CVX/LMT trail stops.
- Book is concentrated by appreciation: Energy 29.9%, A&D 25.3%, CVX 22.7% of equity — caps only bind at entry.
- Deployment sat below band Oct 15-19 (4 sessions) before the refill.
- CLF/IRON ran +14%/+31% vs Ref but the scoreboard can't tell pre-skip move from post-skip move.
- L-037 [no-cat] draft: 1/2 historical misses captured, zero triggers in 5 daily re-scores — sample too thin to act on.

### Key Lessons

- Same-day/next-day earnings beat + raise with a fade guard is the gate's best setup so far — 3 entries, none faded through the base.
- Letting winners ride under the tighten schedule beats trimming: CVX/LMT are the whole week's P&L.
- Chase exclusions should be judged from the price available at the skip, not the pre-catalyst Ref.
- The [no-cat] refiner trend reversed (VLO -5.7% this week) — a sector-momentum path would have bought near the top; evidence still insufficient.

### Adjustments for Next Week

- Shadow-score the L-037 [no-cat] spec at every pre-market (log trigger/no-trigger per [no-cat] row, +5d outcome from trigger close); no live entries (L-038).
- For every chase/fade skip, log the skip-time price and score +5d from it alongside Ref (L-039).
- With the book at 6/6, log any new gate-clearing candidate as a "slot-blocked" HOLD row; no rotation out of a held name unless it hits a sell-side rule (L-040).

### Rule Changes This Week

- L-032 (40% single-sector exposure cap at entry/add) promoted to a permanent Buy-Side Gate rule — 2 weeks' compliance (RTX/HAL/DGX/CLF checks); tightening only. Changelog row added.
- L-034 ([no-cat] scoreboard tag) promoted to a permanent Operational Rule — 2 weeks' compliance. Changelog row added.
- L-033 retired (not promoted) — 2-session window stays; only one [3-5s]-type case (NOC), blocked by concentration caps anyway.
- L-037 retired — draft delivered and scored; no gate change (n=2, 0 triggers in 5 re-scores, refiners reversed). Shadow tracking under L-038.
- L-031/L-035/L-036 carried to Oct 30 review-by. New L-038/L-039/L-040.
- Not a zero-trade week — no STEP 5 escalation. No risk rules touched (stops, -7% cut, sizing caps, 3/week cap, no-options).

### Overall Grade: B+ (+2.88% vs S&P in a down week, 3 clean gate entries, deployment back to 84.6%, CVX/LMT trails tightened on schedule, fade rule and L-031/L-035 worked, zero automation gaps — but still no closed winner, and appreciation has pushed Energy/A&D/CVX past entry caps)

## Week ending 2026-10-30

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $97,550.97 (Oct 23 EOD) |
| Ending portfolio | $100,637.23 (Oct 30 logged EOD; live pull $100,633.01, `balance_asof` 2026-10-29 — provisional) |
| Week return | +$3,086.26 (+3.16%) |
| S&P 500 week | -0.54% (SPY 759.83 -> 755.72, Oct 23 -> Oct 30 close via `alpaca.sh bars`; Perplexity -0.55% — consistent) |
| Bot vs S&P | +3.70% |
| Trades | 0 new entries; 0 closed (W:0 / L:0 / open:6 positions); 0/3 weekly cap used — book full 6/6 all week |
| Win rate | n/a (0 closed) |
| Best trade | LMT +24.80% unrealized (week +5.42%) |
| Worst trade | RTX +3.44% unrealized; weakest week mover CVX +0.93% |
| Profit factor | n/a ($0 winners / $0 losers — no exits) |

### Skip Scoreboard

| Ticker | Ref | +5d close | +5d % (Ref) | +5d % (skip px, L-039) | Verdict |
|--------|-----|-----------|-------------|------------------------|---------|
| CLF | 12.145 | 13.37 (Oct 26) | +10.09% | -6.31% (open ~$14.27) | missed / avoided-loss |
| IRON | 56.94 | 77.785 (Oct 26) | +36.61% | -1.59% (Oct 19 $79.04) | missed / skip-right |
| STLD | 240.35 | 237.58 (Oct 26) | -1.15% | — | skip-right |
| TMO | 690.125 | 684.84 (Oct 26) | -0.77% | — | skip-right |
| XOM | 179.01 | 184.54 (Oct 26) | +3.09% | — | missed [no-cat] (theme-blocked) |
| NOC | 510.53 | 551.13 (Oct 27) | +7.95% | — | missed (concentration-blocked) |
| HCA | 467.02 | 473.21 (Oct 30) | +1.33% | — | skip-right |
| RTX / HAL / DGX | — | — | +1.25% / +7.94% / +3.30% | — | n/a — entered |

Verdicts by Ref: missed 4 (+57.74%) / skip-right 3 / avoided 0. **By skip-time price (L-039): missed 2 (+11.04%) / skip-right 4 / avoided 1 (-6.31%)** — chase exclusions (CLF, IRON) were right from the price actually available. Both remaining misses (XOM, NOC) were blocked by concentration caps (L-030/L-035) — risk rules, not the catalyst gate. **[no-cat] subset:** XOM +3.09% missed; cumulative 3:0 (MPC, VLO, XOM), but VLO reversed post-window. **L-038 shadow:** 1 trigger in 5 re-scores (LLY Oct 29, trigger close $1,373.46, score Nov 5). **Gate calibration verdict: calibrated** — no catalyst-gate miss; zero trades were a slot constraint (6/6), not a gate stall. **Pruned:** Oct 5 rows (MRVL/VLO/LMT) — verdicts >10 sessions old.

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |
|--------|-------|------|-----|-------|
| — | — | — | — | No exits this week. L-036 slippage: 0 exits, total slippage n/a. |

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |
|--------|-------|-------|------------|------|
| CVX | $193.860947 (95 sh) | $235.3844 | +$3,944.73 (+21.42%) | 5% trailing GTC 491ac150, stop $224.656, HWM $236.48 |
| DGX | $242.87 (35 sh) | $251.82 | +$313.25 (+3.69%) | 10% trailing GTC 30c44a67, stop $230.832, HWM $256.48 |
| ECL | $281.93 (70 sh) | $302.98 | +$1,473.50 (+7.47%) | $20.50 trailing GTC 922d840e, stop $285.21, HWM $305.71 |
| HAL | $33.3878 (200 sh) | $36.15 | +$552.44 (+8.27%) | 10% trailing GTC 25307bc7, stop $32.8815, HWM $36.535 |
| LMT | $510.37 (26 sh) | $636.95 | +$3,291.08 (+24.80%) | 5% trailing GTC e4e5aedf (tightened 7->5% Oct 26), stop $624.15, HWM $657 |
| RTX | $193.34 (47 sh) | $200.00 | +$313.02 (+3.44%) | 10% trailing GTC 313ded6c, stop $183.789, HWM $204.21 |

Deployment 85.03% / cash 14.97% — top edge of band via appreciation. 6/6 positions. Sector: Energy 29.40%, Industrials/A&D 25.80%, Materials 21.07%, Health Care 8.76%; CVX 22.22% of equity — all over-cap via appreciation only, no adds. All 6 stops exp Jan 2027; every stop ratcheted up this week, none lowered. LMT cushion ~2.1% — stop-out Mon possible (locks ~+22%).

### What Worked

- +3.70% vs S&P in a down week (3rd straight outperforming week); phase P&L flipped positive Oct 29 (+0.64% at week end), ending a 29-reading negative streak.
- All 6 positions green; all 6 trails ratcheted to new HWMs — LMT 5% at +20% (Oct 26), CVX held 5% through Q3 beat.
- Last week's 3 entries working: RTX/HAL/DGX all green, scored +1.25% / +7.94% / +3.30% at +5d.
- L-039 paid off immediately: CLF/IRON "misses" are -6.31% / -1.59% from the skip-time price.
- L-040 discipline: LLY/ABBV logged slot-blocked; no forced rotation.

### What Didn't Work

- Zero new trades — book full all week; LLY (slot-blocked) ran +9.79% in 2 sessions.
- Still zero closed winners since early Sep; all gains rely on trail stops.
- Routine reliability: Oct 26 midday missing with no ClickUp alert (Operational Rule breach), Oct 27 pre-market late, Oct 30 pre-market committed after market-open.
- Concentration-cap misses: NOC +7.95%, XOM +3.09% — the cost of L-030/L-035.

### Key Lessons

- With the book full, the bottleneck shifts from finding ideas to refilling fast when a stop fires — needs a pre-vetted candidate.
- Skip-price scoring shows the 15% chase bar is working; Ref-based "misses" overstated by pre-skip gaps.
- Concentration caps cost two +5d misses but protect against the AVGO/MRVL correlated-failure pattern — keep.
- Missing-run alerts must not be waived as "already gap-noted".

### Adjustments for Next Week

- While 6/6, name one fully-specified next-slot candidate at every pre-market (L-041).
- Send a same-session ClickUp alert for every missing or out-of-order routine run and log "alerted" (L-042).

### Rule Changes This Week

- L-035 (25% sub-industry/theme cap at entry/add) promoted to a permanent Buy-Side Gate rule — 2 weeks' compliance; tightening only. Changelog row added.
- L-031 (mechanical GTC stop renewal) promoted to a permanent Operational Rule — fired once (ECL), all stops now Jan 2027. Changelog row added.
- L-036 extended to 2026-11-13 (zero exits — no slippage data). New L-041/L-042. L-038/L-039/L-040 carry to Nov 6.
- Zero-trade week (1st consecutive — prior week 3 trades): STEP 5 process adjustment = L-041. No buy-side-gate calibration required (not 2nd consecutive). No risk rules touched.

### Overall Grade: B+ (+3.70% vs S&P, phase P&L back positive, every trail ratcheted up, skip scoring confirms gate calibration — but zero trades by slot constraint, no closed winner, a missed alert, and LMT's stop sits ~2% under price)

## Week ending 2026-11-06

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $100,637.23 (Oct 30 EOD) |
| Ending portfolio | $96,397.24 (Nov 6 logged EOD, 20:14 UTC marks; live pull $96,384.39, `balance_asof` 2026-11-05 — provisional) |
| Week return | -$4,239.99 (-4.21%) |
| S&P 500 week | -2.33% (SPY 755.72 -> 738.09, Oct 30 close -> Nov 6 20:16 UTC pre-close via `alpaca.sh bars`); Perplexity ~-3.0% (close ~7,403, Thu -4.4%) |
| Bot vs S&P | -1.88% (bars) / ~-1.2% (Perplexity) |
| Trades | 2 new entries (NVO, MLM); 6 closed (W:3 / L:3) — CVX, LMT, ECL trails; HAL trail; MLM, NVO -7% cuts; open: 2 (DGX, RTX); 2/3 weekly cap used |
| Win rate | 50% (3/6 closed) |
| Best trade | LMT +20.25% (+$2,687.10); largest $ CVX +16.71% (+$3,077.91) |
| Worst trade | MLM -8.66% (-$830.45) |
| Profit factor | 4.18 ($6,834.61 winners / $1,634.94 losers); realized net +$5,199.67 |

### Skip Scoreboard

| Ticker | Ref | +5d close | +5d % (Ref) | Verdict |
|--------|-----|-----------|-------------|---------|
| LLY | 1290.67 | 1367.27 (Nov 5) | +5.93% (vs L-038 trigger close $1,373.46: -0.45%) | missed (slot-blocked) |
| MRK | 141.09 | 146.89 (Nov 5) | +4.11% | missed (single-source) |
| FTI | 71.46 | 61.60 (Nov 5) | -13.80% | avoided-loss |
| ABBV | 290.75 | 289.79 (Nov 6) | -0.33% | skip-right |
| LNG | 318.90 | 279.135 (Nov 6) | -12.47% | avoided-loss |
| OKE | 95.79 (adj 94.73) | 85.67 (Nov 6) | -9.56% adj (-10.56% nominal) | avoided-loss |

Verdicts: missed 2 (+10.04%) / skip-right 1 / avoided-loss 3 (-35.83%) — missed:avoided 2:3 (0.28 by %). No new chase/fade skips scored (L-039 n/a; IDXX skip-px row scores next week). **[no-cat] subset:** no rows this week; cumulative 3:0 unchanged. **L-038 shadow final:** 1 trigger (LLY Oct 29) / 0 hits (-0.45%) — adoption bar (>=4 triggers, hits > losses) not met. **Gate calibration verdict: calibrated-to-tight is correct** — every Energy concentration/follow-through block avoided a -10%+ drop; the two misses were single-source or slot-blocked. Nov 2-4 rows score next week. **Pruned:** Oct 19-20 rows (verdicts reported 2026-10-30).

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |
|--------|-------|------|-----|-------|
| CVX | $193.860947 (95 sh) | $226.26 (Nov 3) | +$3,077.91 (+16.71%) | 5% trail filled; slippage +0.71% favorable vs $224.656 |
| LMT | $510.37 (26 sh) | $613.72 (Nov 4) | +$2,687.10 (+20.25%) | 5% trail gap-through on Dem-sweep defense selloff; slippage -1.67% |
| HAL | $33.3878 (200 sh) | $32.85585 (Nov 4) | -$106.39 (-1.59%) | 10% trail; slippage -0.08%; failed Energy #1 |
| ECL | $281.93 (70 sh) | $297.21 (Nov 6) | +$1,069.60 (+5.42%) | $20.50 trail at open; slippage -0.41% |
| MLM | $564.21 (17 sh) | $515.36 (Nov 6) | -$830.45 (-8.66%) | -7% cut, 1 day after entry; slippage -1.78% vs $524.72 line (crossed Nov 5; midday missing, EOD deferred); failed Materials #1 |
| NVO | $42.9927 (225 sh) | $39.89 (Nov 6) | -$698.10 (-7.22%) | -7% cut, 2 days after entry; slippage -0.23%; failed Health Care #1 |

L-036 slippage total: -$388.70 across 6 exits (CVX +$152.38; LMT -$271.18, MLM -$159.12, ECL -$85.40, NVO -$20.25, HAL -$5.13). Gap-throughs (LMT, MLM) = 83% of the cost. No sector at 2 consecutive failures (Energy 1, Materials 1, HC 1).

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |
|--------|-------|-------|------------|------|
| DGX | $242.87 (35 sh) | $257.01 | +$494.90 (+5.82%) | 10% trailing GTC 30c44a67, stop $233.10, HWM $259.00 |
| RTX | $193.34 (47 sh) | $192.37 | -$45.59 (-0.50%) | 10% trailing GTC 313ded6c, stop $185.0535, HWM $205.615 |

Deployment 18.71% / cash 81.29% — far below 75-85% band (3 trail fills + 2 cuts). 2/6 positions. Sector: HC 9.33%, A&D 9.38%. RTX cushion ~3.8%, ex-div Nov 20. HMM regime flipped Bear/High-Vol (100%) Nov 6; VIX ~26.

### What Worked

- Trailing stops did their job: CVX +16.71%, LMT +20.25%, ECL +5.42% locked before the Nov 5 -4.4% S&P day — realized +$6,834.61; PF 4.18.
- -7% cut executed mechanically on MLM/NVO at the open — no hoping, no stop lowered.
- Skip gate: 3 avoided losses (FTI -13.80%, LNG -12.47%, OKE -9.56%) vs 2 modest misses; Energy concentration cap (L-030) paid off directly.
- L-041 worked as designed: NVO/MLM were pre-vetted, fully specified, and filled within minutes of slots opening.
- Operational: both missing/late runs (Nov 2 pre-market, Nov 5 midday) were alerted.

### What Didn't Work

- Both new entries (NVO Nov 4, MLM Nov 5) cut at -7% within 1-2 sessions (-$1,528.55) — bought into a post-midterm event-vol week as the HMM read was decaying (93% -> 72% Bull Nov 2) right before a -4.4% day.
- -4.21% week, -1.88% vs S&P; phase P&L -3.60%. Most of the drawdown was given-back unrealized gains on 5% trails + gaps.
- MLM crossed -7% on Nov 5 with no midday run; EOD deferred the cut ("EOD = no trades") and it filled -8.66% next open.
- Deployment collapsed 85% -> 18.7% in 4 sessions; one weekly trade slot left unused, 4 position slots open.
- Nov 5 midday missing alert came next pre-market, not the same session (L-042 partial breach).

### Key Lessons

- Trails capture trend gains; fresh earnings entries in a decaying regime get stopped before the thesis can work.
- A -7% breach found at any session while the market is open must be executed then — deferral cost ~$143 on MLM.
- In a risk-off flip, refill slowly: deployment band is a target, not a reason to buy into a Bear/High-Vol tape.
- Avoided-loss evidence (3 rows, -35.83%) confirms concentration/follow-through gates; don't loosen.

### Adjustments for Next Week

- While HMM regime is Bear/High-Vol or VIX >= 25: max 1 new entry per session, only after SPY's first 30 min trades above its prior close; log regime/VIX/SPY at every gate (L-043).
- Any -7% breach found by any routine while the market is open (including EOD before the 21:00 UTC close) is cut that session; same-session ClickUp alert (L-044).

### Rule Changes This Week

- L-039 (skip-time-price scoring for chase/fade skips) promoted to a permanent Operational Rule — 2 weeks' compliance (CLF/IRON, IDXX). Measurement only. Changelog row added.
- L-040 (slot-blocked logging; no rotation without a sell-side rule) promoted to a permanent Buy-Side Gate rule — 2 weeks' compliance (LLY, ABBV, IDXX logged; zero forced rotations). Changelog row added.
- L-038 retired (not promoted): 1 trigger / 0 hits. No [no-cat] entry path.
- New L-043/L-044. L-036/L-041/L-042 carry to Nov 13. Not a zero-trade week — no STEP 5 escalation. No risk rules touched.

### Overall Grade: C (trails banked +$6.8k and the gate dodged three -10% names, but both new entries were stopped within 2 sessions, -1.88% vs S&P, phase P&L -3.60%, a -7% cut deferred overnight, and deployment at 18.7%)

## Week ending 2026-11-13

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $96,397.24 (Nov 6 logged EOD) |
| Ending portfolio | $97,093.94 (Nov 13 logged EOD, 20:14 UTC marks; live pull $97,105.29, `balance_asof` 2026-11-12 — provisional) |
| Week return | +$696.70 (+0.72%) |
| S&P 500 week | +2.47% (SPY 735.40 -> 753.57, Nov 6 close -> Nov 13 20:16 UTC pre-close via `alpaca.sh bars`); Perplexity -0.39% (measured from Nov 9, not Nov 6 — wrong base, discarded) |
| Bot vs S&P | -1.75% |
| Trades | 2 new entries (CEG Nov 9, NRG Nov 11); 0 closed; open: 4 (CEG, DGX, NRG, RTX); 2/3 weekly cap used |
| Win rate | n/a (0 closed) |
| Best trade | CEG +6.91% open (+$630.04) |
| Worst trade | NRG -3.22% open (-$282.43) |
| Profit factor | n/a (no closed trades); realized $0 |

### Skip Scoreboard

| Ticker | Ref | +5d close | +5d % (Ref) | Verdict |
|--------|-----|-----------|-------------|---------|
| IDXX | 551.48 | 707.235 (Nov 9) | +28.24% (vs skip px $672.06: +5.23%) | missed (slot-blocked, then chase) |
| ET | 20.92 | 19.13 (Nov 9) | -8.56% | avoided-loss |
| PFE | 30.71 | 29.36 (Nov 10) | -4.40% | avoided-loss |
| AMGN | 465.45 | 465.03 (Nov 10) | -0.09% | skip-right |
| MPC | 430.48 | 389.67 (Nov 10) | -9.48% | avoided-loss |
| CVS | 91.45 | 89.47 (Nov 11) | -2.17% | skip-right |
| CVE | 30.72 | 28.41 (Nov 11) | -7.52% | avoided-loss |
| WLK | 68.50 | 63.84 (Nov 11) | -6.80% | avoided-loss |
| APD | 318.885 | 316.155 (Nov 12) | -0.86% | skip-right |
| MLM / NVO | — | — | -1.78% / +2.21% | n/a — entered (both -7% cut) |

Verdicts: missed 1 (+28.24% Ref / +5.23% skip px) / skip-right 3 / avoided-loss 5 (-36.76%) — missed:avoided 1:5. **[no-cat] subset:** no rows; cumulative 3:0 unchanged. **Gate calibration verdict: calibrated** — 2nd straight avoided-heavy week (8 avoided vs 3 missed over 2 weeks); Energy 3rd-in-sector blocks (ET, MPC, CVE) all fell 7-10%. Under-deployment is candidate supply, not gate tightness. Nov 9-12 rows (CEG/NRG entered, B, TDG, BN) score next week. **Pruned:** Oct 23-30 rows (HCA, LLY, MRK, FTI, ABBV, LNG, OKE) — verdicts reported 2026-10-30/11-06.

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |
|--------|-------|------|-----|-------|
| — | — | — | — | No exits this week. L-036 slippage: 0 exits, n/a. |

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |
|--------|-------|-------|------------|------|
| CEG | $260.42 (35 sh) | $278.42 | +$630.04 (+6.91%) | 10% trailing GTC f45ae140, stop $256.473, HWM $284.97 |
| DGX | $242.87 (35 sh) | $258.87 | +$560.00 (+6.59%) | 10% trailing GTC 30c44a67, stop $235.755, HWM $261.95 |
| NRG | $99.72 (88 sh) | $96.51 | -$282.43 (-3.22%) | 10% trailing GTC 83039f29, stop $89.937, HWM $99.93; -7% cut $92.74 |
| RTX | $193.34 (47 sh) | $198.43 | +$239.23 (+2.63%) | 10% trailing GTC 313ded6c, stop $185.0535, HWM $205.615 |

Deployment 37.72% / cash 62.28% — **below 75-85% band** all week. 4/6 positions. Sector: Utilities 18.8% (CEG+NRG, AI-power theme <25%), HC 9.3%, A&D 9.6%. CEG stop now above entry (locks ~-1.5% worst case). CEG ex-div Nov 16, RTX ex-div Nov 20. HMM Bull 87% (Nov 13), VIX ~18.

### What Worked

- CEG: clean two-source Q3 beat/raise entry, +6.91%, trail ratcheted above the -7% line within a day.
- Skip gate: 5 avoided losses (-36.76%) vs 1 miss; Energy concentration blocks again dodged 7-10% drops.
- L-043 applied mechanically (Nov 10 NRG skip on SPY < prior close + XLU red); L-044 never needed — no position near -7%.
- No stop lowered, no rule breaches; all 4 stops verified every session.

### What Didn't Work

- -1.75% vs S&P; phase P&L still -2.91%. 62% cash in a +2.5% SPY week is the main drag.
- Thin pipeline: only 5 names reached a gate all week (CEG, NRG, TDG, BN, B); 1 weekly slot and 2 position slots unused.
- NRG bought on last eligible day at +12.77% vs base, $2.41 above the prior day's L-043 skip px — -3.22% now, correlated with CEG on the AI-power/NVDA selloff.
- Routine reliability: Nov 10 midday never reached main (alerted next pre-market, not same session); Nov 13 pre-market missing at open, market-open fired ~2h late.

### Key Lessons

- With deployment <50%, the bottleneck is candidate supply — need a forward earnings-calendar pipeline, not a looser gate.
- Avoided-loss evidence keeps stacking (2 weeks, 8:3) — don't loosen.
- Same-theme pair (CEG+NRG) moves as one; cap held at 18.8%, keep it there.
- Off-main / late runs are surfaced a session late when EOD doesn't alert.

### Adjustments for Next Week

- While deployment <50%, every pre-market lists >=3 forward candidates from >=2 sectors with hard-dated catalysts in the next 2 sessions; market-open logs pass/fail for each (L-045).
- EOD verifies the day's 4 routine commits are on main and alerts any missing/off-main/late run same session (L-046, supersedes L-042).

### Rule Changes This Week

- L-036 (exit slippage logging) promoted to a permanent Operational Rule — complied on all 6 exits (Nov 3-6) and 2 weeks' reviews. Measurement only. Changelog row added.
- L-041 retired (not promoted): never fired — book below 6/6 since Nov 3. L-042 retired, superseded by L-046 (2 weeks: 4 incidents / 4 alerts, 2 one session late).
- New L-045/L-046. L-043/L-044 carry to Nov 20. Not a zero-trade week — no STEP 5 escalation. No risk rules touched.

### Overall Grade: C+ (2 clean entries, CEG working, gate dodged five 4-10% losers, zero rule breaches — but -1.75% vs S&P with 62% cash, thin pipeline left a weekly slot unused, and two routine-reliability slips)

## Week ending 2026-11-20

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $97,093.94 (Nov 13 logged EOD) |
| Ending portfolio | $95,604.80 (Nov 20 logged EOD, 20:14 UTC marks; live pull $95,611.05, `balance_asof` 2026-11-19 — provisional) |
| Week return | -$1,489.14 (-1.53%) |
| S&P 500 week | -7.98% (SPY 754.27 -> 694.05, Nov 13 close -> Nov 20 20:16 UTC pre-close via `alpaca.sh bars`); Perplexity -5.0% (preliminary; its own 7,023.40 close implies ~-7.1% — inconsistent, discarded) |
| Bot vs S&P | +6.45% |
| Trades | 1 new entry (TGT Nov 18); 2 closed (NRG -7% cut Nov 17, CEG trail stop Nov 19); open: 3 (DGX, RTX, TGT); 1/3 weekly cap used |
| Win rate | 0% (0/2 closed) |
| Best trade | DGX +7.23% open (+$614.25); best closed CEG -1.55% (-$141.05) |
| Worst trade | NRG -7.42% (-$651.15) |
| Profit factor | 0.00 ($0 / $792.20); realized -$792.20. Exit slippage: NRG -0.45% vs $92.74 cut (-$36.96), CEG -0.03% vs $256.473 stop (-$2.91) — total -$39.87 |

### Skip Scoreboard

| Ticker | Ref | +5d close | +5d % (Ref) | Verdict |
|--------|-----|-----------|-------------|---------|
| B | 40.56 | 36.49 (Nov 16) | -10.03% | avoided-loss |
| TDG | 1221.06 | 1187.135 (Nov 17) | -2.78% | skip-right |
| BN | 42.05 | 38.95 (Nov 19) | -7.37% | avoided-loss |
| CEG / NRG | 249.77 / 88.42 | 277.75 / 93.99 (Nov 16) | +11.20% / +6.30% | n/a — entered (CEG trail -1.55%, NRG -7% cut) |

Verdicts: missed 0 / skip-right 1 / avoided-loss 2 (-17.40%) — missed:avoided 0:2. **[no-cat] subset:** no rows; cumulative 3:0 unchanged. **Chase skip (L-039 rule):** ACM interim +12.42% by Ref but -1.85% from skip px $80.785 (Nov 20) — chase bar right. **Gate calibration verdict: calibrated** — 3rd straight avoided-heavy week (10 avoided vs 3 missed over 3 weeks). This week 5 of 6 earnings candidates (ARMK, GLNG, WMT, WSM, BJ) sold the news; bars-confirmation filter kept all out. Nov 16-20 rows score next week. **Pruned:** Nov 2-5 rows (IDXX, ET, MLM, PFE, AMGN, MPC, NVO, CVS, CVE, WLK, APD) — verdicts reported 2026-11-13.

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |
|--------|-------|------|-----|-------|
| NRG | $99.72 (88 sh, Nov 11) | $92.32 (Nov 17, mkt sell 8b7b20ef) | -$651.15 (-7.42%) | -7% cut same session per L-044 (midday -7.21%); slippage -0.45% vs cut line. Failed Utilities #1 |
| CEG | $260.42 (35 sh, Nov 9) | $256.39 (Nov 19, trail f45ae140) | -$141.05 (-1.55%) | 10% trail fill after HWM $284.97 (+9.4% peak); slippage -0.03%. Failed Utilities #2 → sector exit, Utilities blocked |

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |
|--------|-------|-------|------------|------|
| DGX | $242.87 (35 sh) | $260.42 | +$614.25 (+7.23%) | 10% trailing GTC 30c44a67, stop $236.844, HWM $263.16 |
| RTX | $193.34 (47 sh) | $191.9547 | -$65.11 (-0.72%) | 10% trailing GTC 313ded6c, stop $185.0535, HWM $205.615; -7% cut $179.81 |
| TGT | $168.678 (55 sh) | $166.88 | -$98.89 (-1.07%) | 10% trailing GTC 7d9b79c5, stop $154.719, HWM $171.91; -7% cut $156.87 |

Deployment 28.57% / cash 71.43% — **well below 75-85% band**. 3/6 positions. Sector: HC 9.53%, A&D 9.44%, Staples 9.60%; Utilities blocked (2 consecutive failures). HMM Bear/High-Vol 94%, VIX 28.44, SPY 6-session losing streak. All stops GTC, verified each session.

### What Worked

- Cash cushion: -1.53% vs SPY -7.98% (+6.45% relative) in the worst S&P week since Apr 2025.
- L-044 executed cleanly: NRG cut same session at -7.21% mark, slippage only -0.45% (vs 83% gap-throughs Nov 3-6).
- Bars-confirmation filter: 5 beat/raise prints (ARMK, GLNG, WMT, WSM, BJ) sold the news — none bought.
- L-043 throttle: blocked Nov 17 entries (SPY never above prior close), allowed one (TGT) Nov 18; ACM chase skip right from skip px.
- Skip scoreboard 0:2 avoided (B -10.03%, BN -7.37%); zero rule breaches, no stop lowered.

### What Didn't Work

- 0/2 closed; realized -$792.20. Phase P&L -4.40%.
- CEG+NRG AI-power pair moved as one: both failed within 3 sessions → forced Utilities sector exit. 18.8% same-theme cap was legal but not diversifying.
- CEG ran to +9.4% (HWM $284.97) then round-tripped to the 10% trail — no profit locked below the +15% tighten trigger.
- Deployment 28-38% all week; L-045 pipeline produced 6 gated names but only 1 entry.

### Key Lessons

- In a Bear/High-Vol tape, "beat + raise" prints are sold — bars confirmation is the binding filter; keep it.
- Two names in one theme = one bet; the second failure triggers a sector exit, so a pair doubles exit risk.
- Absolute skip verdicts in a -8% week are mostly beta; need SPY-relative scoring to judge selection.
- Utilities exit has no stated re-entry condition — define it.

### Adjustments for Next Week

- While HMM is Bear/High-Vol or VIX >= 25, max 1 held position per sub-industry/theme (tightens the 25% theme cap) (L-047).
- Weekly review scores every skip row's +5d % vs SPY over the same window and reports a relative verdict alongside the absolute one (L-048).
- Utilities stays blocked for new entries until a 2026-12-04 review; re-entry only with XLU 5-session momentum positive and a two-source dated catalyst (L-049).

### Rule Changes This Week

- L-044 (execute -7% breach same session) promoted to Sell-Side Rules — complied Nov 6-20; fired once (NRG Nov 17, -0.45% slippage). Tightening/clarification only. Changelog row added.
- L-043 (Bear/High-Vol throttle) promoted to Buy-Side Gate — complied every gate check Nov 6-20 (Nov 17 block, Nov 18 1-entry, Nov 20 check). Tightening only. Changelog row added.
- New L-047/L-048/L-049. L-045/L-046 carry to Nov 27. Not a zero-trade week (TGT) — no STEP 5 escalation. No risk rules loosened.

### Overall Grade: B- (+6.45% vs S&P via disciplined cash and filters, clean same-session -7% cut, zero rule breaches — but 0/2 closed, correlated Utilities pair forced a sector exit, CEG +9% gain round-tripped, deployment 29%)

## Week ending 2026-11-27

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $95,604.80 (Nov 20 logged EOD) |
| Ending portfolio | $96,081.79 (Nov 27 half-day close, live pull; `balance_asof` 2026-11-25 — provisional) |
| Week return | +$476.99 (+0.50%) |
| S&P 500 week | +5.60% (Perplexity/AP: 7,297.49, +387.10 pts, best week since Apr 2025); SPY 690.68 -> 728.86 (+5.53%, Nov 20 -> Nov 27 close via `alpaca.sh bars`) — consistent |
| Bot vs S&P | -5.10% |
| Trades | 1 new entry (HUM Nov 27); 0 closed; open: 4 (DGX, RTX, TGT, HUM); 1/3 weekly cap used |
| Win rate | n/a (0 closed) |
| Best trade | DGX +6.16% open (+$523.50; peak +10.5% at HWM $268.37) |
| Worst trade | HUM -0.09% open (-$8.14) |
| Profit factor | n/a (no closed trades); realized $0. Exit slippage: none (0 exits) |

### Skip Scoreboard

| Ticker | Ref | +5d close | +5d % (Ref) | SPY +5d | Rel | Skip px -> +5d % | Verdict (abs / rel) |
|--------|-----|-----------|-------------|---------|-----|------------------|---------------------|
| ARMK | 53.89 | 56.73 (Nov 23) | +5.27% | -4.20% | +9.47 | fade, no bars | missed / missed |
| ACM | 70.53 | 80.725 (Nov 23) | +14.45% | -4.20% | +18.66 | chase $80.785 -> -0.07% | missed / missed (skip-right from skip px) |
| WWD | 329.82 | 348.89 (Nov 23) | +5.78% | -4.20% | +9.99 | — | missed / missed |
| TSN | 58.86 | 62.915 (Nov 23) | +6.89% | -4.20% | +11.09 | — | missed / missed |
| ENR | 24.365 | 28.015 (Nov 24) | +14.98% | -2.86% | +17.84 | — | missed / missed |
| WMT | 128.44 | 132.33 (Nov 24) | +3.03% | -2.86% | +5.88 | fade $125.28 -> +5.63% | missed / missed |
| CVI | 39.14 | 31.50 (Nov 24) | -19.52% | -2.86% | -16.66 | — | avoided-loss / avoided |
| GLNG | 41.39 | 39.595 (Nov 24) | -4.34% | -2.86% | -1.48 | fade $41.00 -> -3.43% | avoided-loss / neutral |
| PANW | 339.68 | 366.81 (Nov 27) | +7.99% | -0.20% | +8.19 | chase $362.00 -> +1.33% | missed / missed (skip-right from skip px) |
| WSM | 259.94 | 212.745 (Nov 27) | -18.16% | -0.20% | -17.95 | fade $244.135 -> -12.86% | avoided-loss / avoided |
| ROST | 227.61 | 223.99 (Nov 27) | -1.59% | -0.20% | -1.39 | — | skip-right / neutral |
| BJ | 110.90 | 100.445 (Nov 27) | -9.43% | -0.20% | -9.23 | fade $106.20 -> -5.42% | avoided-loss / avoided |
| TGT | 161.44 | 168.18 (Nov 23) | +4.17% | -4.20% | +8.38 | — | n/a — entered Nov 18 (open +2.03%) |

Verdicts (abs, by Ref): missed 7 (+58.39%) / skip-right 1 / avoided-loss 4 (-51.45%) — missed:avoided 7:4. Relative (L-048): missed 7 / neutral 2 / avoided 3. From skip px: chase bar right 2/2 (ACM -0.07%, PANW +1.33%); fade filter right 3/4 (GLNG, WSM, BJ; WMT missed +5.63%). Adjusted (chase rows by skip px): 5 missed : 4 avoided. **[no-cat] subset:** no scored rows; cumulative 3:0 unchanged. **[throttle] interim (unscored):** A skip px $184.78 (Nov 24) -> $180.28 Nov 27 (-2.44%); BBY $96.765 (Nov 24) -> $104.08 (+7.56%). **Gate calibration verdict: calibrated, watch** — first missed-heavy week after 3 avoided-heavy (4-wk cumulative 10 missed : 14 avoided). Misses cluster in (a) Staples defensive rotation (TSN/ENR/WMT all missed while XLP led) and (b) WMT dropped after a day-1 fade though Nov 20 close $128.04 > base $127.305 re-qualified it inside the 2-session window — process, not gate tightness. **Pruned:** Nov 9-12 rows (CEG, NRG, B, TDG, BN) — verdicts reported 2026-11-20.

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |
|--------|-------|------|-----|-------|
| — | — | — | — | No exits this week |

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |
|--------|-------|-------|------------|------|
| DGX | $242.87 (35 sh) | $257.83 | +$523.50 (+6.16%) | 10% trailing GTC 30c44a67, stop $241.533, HWM $268.37 |
| RTX | $193.34 (47 sh) | $198.10 | +$223.72 (+2.46%) | 10% trailing GTC 313ded6c, stop $185.0535, HWM $205.615 |
| TGT | $168.678 (55 sh) | $172.10 | +$188.16 (+2.03%) | 10% trailing GTC 7d9b79c5, stop $159.057, HWM $176.73 |
| HUM | $405.83 (22 sh) | $405.46 | -$8.14 (-0.09%) | 10% trailing GTC a28fe058, stop $366.84, HWM $407.60; -7% cut $377.42 |

Deployment 38.22% / cash 61.78% — **below 75-85% band**. 4/6 positions, 2 open slots. Sector: HC 18.67% (DGX+HUM), A&D 9.69%, Staples 9.85%; Utilities blocked to Dec 4 (L-049). VIX 25.44 (Nov 27) — throttle still live. All stops GTC, verified each session. Phase P&L -3.92%.

### What Worked

- Zero rule breaches; no stop lowered; all 4 stops GTC and verified every session.
- Chase bar right on both chase skips by skip px (ACM -0.07%, PANW +1.33%).
- Fade filter right 3/4 (WSM -12.86%, BJ -5.42%, GLNG -3.43% from skip px); CVI -19.52% avoided.
- UNH skip (Nov 23) — CMS Medicare Advantage proposal erased the upgrade; thesis-break call clean.
- HUM entry Nov 27 executed per throttle (SPY 30-min above prior close), two-source dated catalyst, 9.3% size.

### What Didn't Work

- -5.10% vs S&P in its best week since Apr 2025 — 62-71% cash all week.
- Bear/High-Vol throttle blocked entries Nov 24 and Nov 25 (A, BBY twice); BBY then ran +7.56% from skip px.
- Scoreboard 7:4 missed by Ref; Staples skips (TSN, ENR, WMT) all missed during defensive rotation.
- WMT dropped from watchlist Nov 20 on a day-1 fade; Nov 20 close re-cleared its base inside the 2-session window — never re-checked.
- DGX gave back from +10.5% peak to +6.16% (2nd straight sub-+15% round-trip after CEG).

### Key Lessons

- Day-1 fade ≠ dead catalyst: the 2-session window exists so a name can re-qualify; dropping it on day 1 forfeits that.
- In a Bear/High-Vol regime, the leading defensive sector's prints are where follow-through lives — pipeline should weight it.
- The throttle has a cost in V-shaped rebounds; measure it before judging it (n=2 so far, 1 miss / 1 skip-right interim).
- L-045/L-046 complied 2 straight weeks — promoted.

### Adjustments for Next Week

- Keep every fade-skipped earnings name on watch through its full 2-session catalyst window; each market-open logs criterion (b) (prior close vs pre-catalyst close) pass/fail per name before any drop (L-050).
- Tag every throttle-blocked gate skip "[throttle]" with skip px; weekly review reports the [throttle] subset's +5d from skip px and missed:avoided ratio. Measurement only (L-051).
- While HMM is Bear/High-Vol or VIX >= 25, at least 1 of the L-045 pipeline names must come from the top 5-session-momentum sector (logged with its 5-sess %) (L-052).

### Rule Changes This Week

- L-046 (EOD verifies today's routine commits on main; same-session alert) promoted to Operational Rules — complied every EOD Nov 13-27; caught Nov 25 midday off-main (dreamy-curie-d0k7wf) and alerted same session. Process only. Changelog row added.
- L-045 (forward pipeline >=3 names / >=2 sectors while deployment <50%) promoted to Buy-Side Gate — complied every pre-market Nov 16-27 (3-6 names, 2-4 sectors each); produced HUM entry. Process only, gate unchanged. Changelog row added.
- New L-050/L-051/L-052. L-047/L-048/L-049 carry to Dec 4. Not a zero-trade week (HUM) — no STEP 5 escalation. No risk rules loosened.

### Overall Grade: C (zero breaches, chase/fade filters mostly right, HUM entered cleanly — but -5.10% vs S&P on 62-71% cash in a +5.6% week, 7:4 missed skips, WMT re-qualification missed, DGX gain partially round-tripped)

## Week ending 2026-12-04

### Stats

| Metric | Value |
|--------|-------|
| Starting portfolio | $96,081.79 (Nov 27 logged EOD) |
| Ending portfolio | $98,149.66 (Dec 4 live pull 20:16 UTC, pre-close; `balance_asof` 2026-12-03 — provisional) |
| Week return | +$2,067.87 (+2.15%) |
| S&P 500 week | -0.22% (SPY 728.86 -> 727.29, Nov 27 -> Dec 4 20:16 UTC via `alpaca.sh bars`; Perplexity HTTP 401 — no second source, provisional) |
| Bot vs S&P | +2.37% |
| Trades | 3 new (RIO Nov 30, GS Nov 30, RIO add Dec 1); 0 closed; open: 6 (DGX, GS, HUM, RIO, RTX, TGT); 3/3 weekly cap used (hit Tue) |
| Win rate | n/a (0 closed) |
| Best trade | DGX +11.02% open (+$936.78); this week's entries: RIO +3.55% (+$616.86) |
| Worst trade | GS -1.79% open (-$164.18) |
| Profit factor | n/a (no closed trades); realized $0. Exit slippage: none (0 exits) |

### Skip Scoreboard

| Ticker | Ref | +5d close | +5d % (Ref) | SPY +5d | Rel | Skip px -> +5d % | Verdict (abs / rel) |
|--------|-----|-----------|-------------|---------|-----|------------------|---------------------|
| DLTR | 140.285 | 148.455 (Nov 27) | +5.82% | +1.82% | +4.01 | — | missed / missed |
| MDT | 100.63 | 95.44 (Nov 27) | -5.16% | +1.82% | -6.98 | — | avoided-loss / avoided |
| A | 175.415 | 180.28 (Nov 27) | +2.77% | +1.82% | +0.95 | [throttle] $184.78 -> -0.44% | skip-right / neutral |
| SJM | 133.68 | 130.51 (Nov 30) | -2.37% | +6.00% | -8.37 | — | skip-right / avoided |
| UNH | 340.03 | 355.01 (Nov 30) | +4.41% | +6.00% | -1.60 | — | missed / neutral |
| BURL | 245.43 | 240.67 (Nov 30) | -1.94% | +6.00% | -7.94 | — | skip-right / avoided |
| BBY | 97.01 | 103.58 (Dec 1) | +6.77% | +2.30% | +4.48 | [throttle] $96.765 -> +7.27% | missed / missed |
| DELL | 335.46 | 352.99 (Dec 1) | +5.23% | +2.30% | +2.93 | — | missed / neutral |
| DE | 633.255 | 653.26 (Dec 1) | +3.16% | +2.30% | +0.86 | — | missed / neutral |
| DKS | 133.58 | 149.95 (Dec 1) | +12.25% | +2.30% | +9.96 | chase $155.49 -> -4.95% | missed / missed (avoided from skip px) |
| ANF | 168.165 | 187.30 (Dec 2) | +11.38% | +2.77% | +8.61 | chase = Ref -> +11.38% | missed / missed |
| KSS | 25.35 | 26.63 (Dec 2) | +5.05% | +2.77% | +2.28 | chase = Ref -> +5.05% | missed / neutral |
| EMBC | 8.07 | 8.034 (Dec 2) | -0.45% | +2.77% | -3.22 | chase = Ref -> -0.45% | skip-right / avoided |
| SNY | 54.36 | 54.13 (Dec 3) | -0.42% | +3.11% | -3.53 | chase = Ref -> -0.42% | skip-right / avoided |
| ECL | 308.81 | 312.39 (Dec 3) | +1.16% | +3.11% | -1.95 | — | skip-right / neutral |
| DD | 153.60 | 160.25 (Dec 3) | +4.33% | +3.11% | +1.22 | — | missed / neutral |
| RBRK | 107.945 | 118.745 (Dec 3) | +10.01% | +3.11% | +6.89 | — (earnings -13.72% Dec 1; L-050 fail, dropped) | missed / missed |
| LIN | 524.54 | 528.10 (Dec 3) | +0.68% | +3.11% | -2.43 | [no-cat] | skip-right / neutral |
| NUE | 248.125 | 262.93 (Dec 3) | +5.97% | +3.11% | +2.86 | — | missed / neutral |
| VLGEA | 39.61 | 33.15 (Dec 3) | -16.31% | +3.11% | -19.42 | — | avoided-loss / avoided |
| HUM | 406.43 | 431.56 (Dec 3) | +6.18% | +3.11% | +3.07 | — | n/a — entered Nov 27 (open +6.02%) |
| RIO / GS | 76.55 / 813.10 | 80.235 / 818.52 (Dec 4, intraday) | +4.81% / +0.67% | -0.22% | +5.03 / +0.88 | — | n/a — entered Nov 30 |

Verdicts (abs, by Ref): missed 11 (+74.37%) / skip-right 7 / avoided-loss 2 (-21.47%) — missed:avoided 11:2. **Relative (L-048): missed 5 / neutral 9 / avoided 6 — 5:6.** Absolute skew is beta: SPY +1.8% to +6.0% over the scored windows; 6 of 11 abs misses are rel-neutral. **Chase skips from skip px:** DKS -4.95% right; ANF +11.38% / KSS +5.05% missed; EMBC/SNY right — this week 3/5 right, cumulative 5/7. **[throttle] subset (L-051):** A -0.44% skip-right, BBY +7.27% missed — 1:0 missed:avoided (n=2; throttle off since Nov 30, HMM Bull). **[no-cat] subset:** LIN skip-right; cumulative 3:0 unchanged. **RBRK:** L-050 drop correct per rule (Dec 1 close -13.72% vs base) — then +19.2% Dec 1 -> Dec 4; one data point, no change. **Gate calibration verdict: calibrated** — rel 5:6 balanced; 4-wk rel trend avoided-leaning. Binding constraint this week was the 3/wk cap (hit Tue) + 6/6 slots, not the gate. **Pruned:** Nov 16-19 rows (ARMK, ACM, TGT, WWD, TSN, ENR, WMT, CVI, GLNG, PANW, WSM, ROST, BJ) — verdicts reported 2026-11-27.

### Closed Trades

| Ticker | Entry | Exit | P&L | Notes |
|--------|-------|------|-----|-------|
| — | — | — | — | No exits this week |

### Open Positions at Week End

| Ticker | Entry | Close | Unrealized | Stop |
|--------|-------|-------|------------|------|
| DGX | $242.87 (35 sh) | $269.635 | +$936.78 (+11.02%) | 10% trailing GTC 30c44a67, stop $244.242, HWM $271.38 |
| GS | $833.45 (11 sh) | $818.525 | -$164.18 (-1.79%) | 10% trailing GTC 263e2db5, stop $773.262, HWM $859.18; -7% cut $775.11 |
| HUM | $405.83 (22 sh) | $430.25 | +$537.24 (+6.02%) | 10% trailing GTC a28fe058, stop $397.089, HWM $441.21 |
| RIO | $77.4812 (224 sh) | $80.235 | +$616.86 (+3.55%) | 10% trailing GTC df290163 (114) + 6588c09a (110), stop $72.72, HWM $80.80 |
| RTX | $193.34 (47 sh) | $206.03 | +$596.43 (+6.56%) | 10% trailing GTC 313ded6c, stop $188.793, HWM $209.77 |
| TGT | $168.678 (55 sh) | $177.26 | +$472.01 (+5.09%) | 10% trailing GTC 7d9b79c5, stop $162.774, HWM $180.86 |

Deployment 66.5% / cash 33.5% — **below 75-85% band** (up from 38%). 6/6 positions, 0 open slots. Sector: HC 19.3% (DGX+HUM), Materials 18.3% (RIO), Staples 9.9%, A&D 9.9%, Financials 9.2%; Utilities block lapsed Dec 4 (L-049). HMM Bull 97.2%, throttle off. 5 of 6 holdings in sectors lagging SPY 5-sess (XLV -0.60%, XLP -0.66%, XLF +0.18%, XLB +1.97% vs SPY +3.11%; XLK +7.25% leads). All 7 stops GTC, verified. Phase P&L -1.85% (from -3.92%).

### What Worked

- +2.37% vs S&P; phase P&L -3.92% -> -1.85%; 5 of 6 positions green.
- RIO + GS entered same-day on dated UBS upgrades, chase +0.68% / +2.39% — clean gate execution; deployment 38% -> 66%.
- Trails ratcheted every session (all 6 HWMs raised); no stop lowered; zero rule breaches.
- Midday backfilled Dec 1's unlogged RIO add from live Alpaca state and alerted same session.
- Chase bar avoided DKS (-4.95% from skip px); relative skip ledger balanced 5:6.

### What Didn't Work

- Market-open routine failed 3/5 sessions: Dec 1 traded but never logged/committed; Dec 3 and Dec 4 no run.
- Perplexity down (402 Dec 4 pre-market, 401 this review) — catalysts/VIX unverified; S&P week single-sourced.
- 3/wk cap consumed by Tuesday at ~9% sizing each → idle Wed-Fri at 66.5%, below band.
- Book concentrated in lagging sectors (HC/Staples/Financials/Materials) while XLK/XLI/XLE led.
- RIO add split stops into 2 GTC orders instead of a single 224-sh trail (full coverage, but messier).

### Key Lessons

- With 3 trades/week, ~9% sizing cannot close a 37-pt deployment gap — size per entry must scale to the gap (within the 20% cap).
- Rule 9 (follow sector momentum) isn't enforced at the gate — catalyst quality picked names in lagging sectors.
- A routine that trades without committing is the worst failure mode — the log lost the reasoning; owner-side schedule repair needed.
- L-047/L-048/L-049 complied 2 straight weeks — promoted.

### Adjustments for Next Week

- While deployment <75%, size each new entry at 12-15% of equity (capped by the 20% position, 40% sector, 25% theme caps and the gap to 80%), log the gap math at the gate (L-053).
- Each pre-market ranks every candidate by its sector's 5-session momentum rank; when 2+ names clear the gate, market-open takes the top-3-sector name first and logs the rank (L-054).
- Each EOD tallies week-to-date missed routine runs; a 2nd miss of the same routine in a week escalates via ClickUp as "owner action: schedule repair"; midday reconciles `orders closed` vs TRADE-LOG before its own steps (L-055).

### Rule Changes This Week

- L-047 (1 position per theme while Bear/High-Vol or VIX >= 25) promoted to Buy-Side Gate — complied every gate check Nov 20-Dec 4 (theme counts logged for HUM, RIO, GS). Tightening only. Changelog row added.
- L-049 generalized to Sell-Side Rules: after a 2-failure sector exit, sector blocked 10 sessions; re-entry needs sector ETF 5-sess momentum positive AND two-source dated catalyst. Complied Nov 20-Dec 4 (zero Utilities entries). Tightening/clarification only. Changelog row added.
- L-048 (skips scored vs SPY) promoted to Operational Rules — reported in 2 straight reviews (Nov 27, Dec 4). Measurement only. Changelog row added.
- New L-053/L-054/L-055. L-050/L-051/L-052 carry to Dec 11. Not a zero-trade week — no STEP 5 escalation. No risk rules loosened.

### Overall Grade: B (+2.37% vs S&P, phase drawdown halved, clean RIO/GS entries, zero breaches — but market-open routine failed 3/5 sessions, research degraded by Perplexity outage, 66.5% deployed in lagging sectors)
