# Lessons & Decision Scoreboard

Read every pre-market and market-open session. Active directives are
BINDING — each pre-market entry must confirm compliance per lesson.
Keep small: max ~7 active lessons, ~15 open scoreboard rows. Weekly
review retires/promotes/prunes (see weekly-review STEP 4.5).

## Active Lessons

### L-055 — Escalate repeated routine misses; reconcile fills at midday
- Date: 2026-12-04 | Source: WEEKLY-REVIEW 2026-12-04 (market-open
  routine missed 3/5 sessions: Dec 1 RIO add filled but never logged or
  committed — midday backfilled; Dec 3 and Dec 4 no run)
- Lesson: Same-session alerts fire per miss, but a recurring miss needs
  owner-side schedule repair; a run that trades without logging loses
  its reasoning.
- Directive: Each EOD logs the week-to-date missed-run tally per routine;
  on a 2nd miss of the same routine in a week, that EOD's ClickUp names
  it "owner action: schedule repair". Each midday reconciles `orders
  closed` (today's fills) vs TRADE-LOG before STEP 3 and backfills any
  gap. Process only.
- Status: active | Review-by: 2026-12-18

### L-054 — Prefer top-3 momentum-sector names at the gate
- Date: 2026-12-04 | Source: WEEKLY-REVIEW 2026-12-04 (5 of 6 holdings
  in sectors lagging SPY 5-sess: XLV -0.60%, XLP -0.66%, XLF +0.18%,
  XLB +1.97% vs SPY +3.11%; XLK +7.25% / XLI +5.78% / XLE +3.19% led)
- Lesson: Catalyst quality alone picked names in lagging sectors; core
  rule 9 (follow sector momentum) isn't applied at selection.
- Directive: Each pre-market logs every candidate's sector 5-sess
  momentum rank; when 2+ names clear the gate in one session, market-open
  takes the top-3-sector name first and logs the rank. Gate unchanged.
- Status: active | Review-by: 2026-12-18

### L-053 — Size entries to the deployment gap while under band
- Date: 2026-12-04 | Source: WEEKLY-REVIEW 2026-12-04 (3/wk cap hit Dec
  1 at ~9% sizing each — RIO 9.1%, GS 9.5%, RIO add ~8.9% — leaving
  deployment 66.5% idle Wed-Fri, below the 75-85% band)
- Lesson: Three ~9% trades a week cannot close a 30+ pt deployment gap.
- Directive: While deployment <75% at a gate check, size each new entry
  at 12-15% of equity, bounded by the 20% position / 40% sector / 25%
  theme caps, cash, and the gap to 80%; log the gap math. Caps unchanged.
- Status: active | Review-by: 2026-12-18

### L-052 — Pipeline weights the leading defensive sector in Bear/High-Vol
- Date: 2026-11-27 | Source: WEEKLY-REVIEW 2026-11-27 (Staples skips
  TSN +6.89% / ENR +14.98% / WMT +3.03% all missed while XLP led and
  SPY fell -2.9% to -4.2% over the same windows)
- Lesson: In a Bear/High-Vol tape, follow-through concentrated in the
  leading defensive sector; pipeline was spread thin across laggards.
- Directive: While HMM is Bear/High-Vol or VIX >= 25, every pre-market's
  L-045-rule pipeline includes >=1 name from the top 5-session-momentum
  sector, logged with that sector's 5-sess %. Process only — gate
  unchanged.
- Status: active | Review-by: 2026-12-11

### L-051 — Score throttle-blocked skips as their own subset
- Date: 2026-11-27 | Source: WEEKLY-REVIEW 2026-11-27 (Bear/High-Vol
  throttle blocked A and BBY Nov 24-25; interim A -2.44% / BBY +7.56%
  from skip px; S&P +5.6% week)
- Lesson: The throttle's cost in V-shaped rebounds is unmeasured.
- Directive: Tag every gate skip caused by the Bear/High-Vol/VIX>=25
  throttle "[throttle]" with skip px in the Decision cell; each weekly
  review reports the [throttle] subset's +5d % from skip px and its
  missed:avoided ratio. Measurement only — throttle unchanged.
- Status: active | Review-by: 2026-12-11

### L-050 — Don't drop a day-1 fade inside its 2-session window
- Date: 2026-11-27 | Source: WEEKLY-REVIEW 2026-11-27 (WMT dropped Nov
  20 after Nov 19 close $126.04 < base $127.305; Nov 20 close $128.04
  re-cleared base inside window; +5d +3.03% Ref / +5.63% from skip px)
- Lesson: The 2-session catalyst window lets a faded name re-qualify;
  dropping it after day 1 forfeits that.
- Directive: Keep every fade-skipped earnings/catalyst name on the
  watchlist through its full 2-session window; each market-open logs
  criterion (b) (prior close vs pre-catalyst close) pass/fail per such
  name before any drop. Process only — gate unchanged.
- Status: active | Review-by: 2026-12-11

Template:

### L-NNN — <short title>
- Date: YYYY-MM-DD | Source: <WEEKLY-REVIEW date / RESEARCH-LOG date / manual>
- Lesson: <what was observed>
- Directive: <one concrete, checkable instruction>
- Status: active | Review-by: YYYY-MM-DD

## Retired Lessons

- L-047, "One position per theme while regime is Bear/High-Vol",
  retired 2026-12-04, promoted to a permanent Buy-Side Gate rule after 2
  straight weeks of compliance (Nov 20-Dec 4; theme counts logged for
  HUM, RIO, GS). Tightening only.
- L-048, "Score skips vs SPY as well as absolute", retired 2026-12-04,
  promoted to a permanent Operational Rule (measurement) — reported in
  the Nov 27 and Dec 4 reviews (Dec 4: abs 11:2 vs rel 5:6).
- L-049, "Utilities blocked after 2 consecutive failures; defined
  re-entry", retired 2026-12-04, generalized into a permanent Sell-Side
  Rule (10-session block + momentum/two-source re-entry) after full
  compliance Nov 20-Dec 4 (zero Utilities entries).

- L-046, "Verify routine commits on main at EOD; alert same session",
  retired 2026-11-27, promoted to a permanent Operational Rule after 2
  straight weeks of compliance (Nov 13-27): every EOD checked; Nov 25
  midday off-main (dreamy-curie-d0k7wf) alerted same session.
- L-045, "Forward candidate pipeline while deployment <50%", retired
  2026-11-27, promoted to a permanent Buy-Side Gate rule (process only)
  after 2 straight weeks of compliance (Nov 16-27; 3-6 names / 2-4
  sectors every pre-market); produced the HUM entry Nov 27.

- L-044, "Execute a -7% breach the session it is found", retired
  2026-11-20, promoted to a permanent Sell-Side Rule after 2 straight
  weeks of compliance (Nov 6-20): NRG cut same session Nov 17 at -7.21%
  mark, slippage -0.45% vs cut line.
- L-043, "Throttle entries in a Bear/High-Vol regime", retired
  2026-11-20, promoted to a permanent Buy-Side Gate rule after 2 straight
  weeks of compliance (Nov 6-20): Nov 17 entries blocked, Nov 18 capped
  at 1 (TGT), Nov 20 checked; SPY -7.98% week.

- L-036, "Log gap-through slippage on every exit", retired 2026-11-13,
  promoted to a permanent Operational Rule (measurement only) — logged
  on all 6 exits Nov 3-6 (total -$388.70), reported in 2 reviews.
- L-041, "Keep a fully-specified next-slot candidate while 6/6",
  retired 2026-11-13 (hit review-by, not promoted): never fired since
  Nov 3 (book 2-4/6). Pipeline need moved to L-045.
- L-042, "Alert every missing or late routine run the same session",
  retired 2026-11-13, superseded by L-046: 4 incidents / 4 alerts over
  Oct 30-Nov 13, but Nov 5 and Nov 10 midday gaps alerted a session late.

- L-039, "Score chase/fade skips from the skip-time price", retired
  2026-11-06, promoted to a permanent Operational Rule after 2 straight
  weeks of compliance (Oct 23-Nov 6; CLF/IRON scored, IDXX logged).
- L-040, "Log slot-blocked candidates while the book is full", retired
  2026-11-06, promoted to a permanent Buy-Side Gate rule after 2 straight
  weeks of compliance (LLY, ABBV, IDXX logged; zero forced rotations).
- L-038, "Shadow-score the [no-cat] sector-momentum spec", retired
  2026-11-06 (hit review-by, not promoted): 1 trigger (LLY Oct 29) / 0
  hits (-0.45% +5d). Adoption bar (>=4 triggers, hits > losses) unmet.

- L-035, "Cap same-theme (sub-industry) exposure at 25% of equity",
  retired 2026-10-30, promoted to a permanent Buy-Side Gate rule after 2
  straight weeks of compliance (Oct 16-30; RTX sized, NOC/XOM blocked).
- L-031, "Renew expiring GTC trailing stops mechanically", retired
  2026-10-30, promoted to a permanent Operational Rule (fired once: ECL
  renewal Oct 20; all stops now exp Jan 2027).

- L-032, "Cap combined single-sector exposure at 40% of equity",
  retired 2026-10-23, promoted to a permanent Buy-Side Gate rule after 2
  straight weeks of compliance (Oct 9-23; CLF, RTX, HAL, DGX checks).
- L-034, "Track sector-momentum skips that lack a company catalyst",
  retired 2026-10-23, promoted to a permanent Operational Rule ([no-cat]
  tag) after 2 weeks of compliance; subset 2 missed : 0 avoided.
- L-033, "Monitor the tightened 2-session freshness window", retired
  2026-10-23 (hit review-by, not promoted). One [3-5s]-type case (NOC,
  +8.05% interim) — blocked by L-030/L-035 regardless. Window stays 2.
- L-037, "Draft a bounded [no-cat] sector-momentum entry path", retired
  2026-10-23 — draft written/scored (1/2 captured, 0 FP, n=2); no gate
  change. Shadow-tracked under L-038.

- L-029, "Dividend-adjust the pre-catalyst base around ex-div dates",
  retired 2026-10-16, promoted to a permanent Buy-Side Gate rule after 2
  straight weeks of compliance (Oct 2-16; BMY, MRVL, LMT checks).
- L-030, "Cap single-sector concentration at 2 positions", retired
  2026-10-16, promoted to a permanent Buy-Side Gate rule after 2 straight
  weeks of compliance; the 2 Tech names it allowed (AVGO, MRVL) both
  failed within 3 sessions — sub-industry follow-up under L-035.

- L-025, "Monitor the widened 5-session freshness window for false
  positives", retired 2026-10-09 — its own trigger fired: BMY (3-session
  extension entry) cut at -7.51% inside its 5-session window; NTRA (4
  sessions) -4.62%, AVGO add (3 sessions) -1.18%. Window tightened back
  5 -> 2 sessions in TRADING-STRATEGY.md; follow-up under L-033.
- L-026, "Measure the 15% chase bar from the pre-catalyst close",
  retired 2026-10-09, promoted to a permanent Buy-Side Gate rule after 2
  straight weeks of compliance (Sep 25-Oct 9; NTRA, BMY, AVGO, MRVL).
- L-027, "Force a fully-specified candidate while under-deployed",
  retired 2026-10-09, promoted to a permanent Buy-Side Gate rule after 2
  straight weeks of compliance; produced NTRA (Sep 28) and the AVGO add
  (Oct 6, deployment 66.65% -> 78.9%).
- L-028, "Alert on missing routine commits", retired 2026-10-09,
  promoted to a permanent Operational Rule after 2 straight weeks of
  compliance; caught the missing Oct 8 midday run (alerted Oct 9).

- L-021, "Verify analyst PT/rating actions have a findable dated
  source", retired 2026-10-02, promoted to a permanent Buy-Side Gate
  rule (TRADING-STRATEGY.md) after 2+ straight weeks of compliance
  (Sept 18-Oct 2) — dateless PTs (CVX, ECL, META, INTC, MPC, AVGO)
  consistently excluded; only dated actions used as support.
- L-022, "Monitor the new 15% chase-risk threshold", retired 2026-10-02
  (hit review-by, not promoted). One entry admitted under the sub-15% bar
  (NTRA +11.15%) — no prompt reversal (-0.36% after 4 sessions). Rule
  stands; entry tracking continues under L-025/L-026.
- L-023, "Monitor loosened stall-breaker liquidity floor", retired
  2026-10-02 (hit review-by, not promoted). No loosened-floor name added
  across the window — no evidence either way. Rule stands.
- L-024, "Track deployment following LNG's Sept 16 exit", retired
  2026-10-02 (resolved). NTRA/BMY entries restored deployment 40.29% ->
  78.65%, in band 4 straight sessions (Sep 29-Oct 2).

- L-020, "Partial TRADE-LOG gap (EOD-only day)", retired 2026-09-25,
  promoted to a permanent Operational Rule (TRADING-STRATEGY.md) after 2
  straight weeks of compliance (Sept 11-25). Its prior-session check is
  what surfaced the full Sep 21-22 automation gap on Sep 23; the rule now
  covers partial and full-day gaps. Commit-level alerting continues under
  L-028.
- L-019, "Empty stall-breaker sector leg (any leg, not just Materials)",
  retired 2026-09-18, promoted/generalized to a permanent process rule
  (TRADING-STRATEGY.md Buy-Side Gate) ahead of its 2026-09-25 review-by —
  its own trigger (same leg empty 2 consecutive refresh cycles) fired
  this cycle: Materials came up empty on both the Sept 11 and Sept 16
  refreshes. The gate now loosens a leg's liquidity/market-cap floor
  automatically after 2 consecutive empty cycles, so standalone
  monitoring is no longer needed (see LESSONS.md L-023 for false-positive
  monitoring of the new rule itself).
- L-018, "Recurring full-day TRADE-LOG gap", retired 2026-09-18 (hit
  review-by, not promoted). Zero 3rd full-day gap occurred across the
  full monitoring window (Sept 4-18) — every session logged all three
  expected entries or was individually flagged (Sept 10's partial gap,
  covered separately by L-020). Its conditional directive ("if a 3rd gap
  occurs...") never fired; ongoing gap-checking is already covered by
  L-020's partial-gap directive. No TRADING-STRATEGY.md change.
- L-017, "Verify company/project ownership before adding a
  shared-coverage catalyst name", retired 2026-09-18, promoted to a
  permanent process rule (TRADING-STRATEGY.md Buy-Side Gate) after 2+
  straight weeks of compliance (Sept 4-18) with zero fresh misattribution
  incidents since the original Sept 1 WMB->ET correction.

- L-015, "Track whether chase-risk/deployment cap is the binding
  constraint on deployment", retired 2026-09-11 (hit review-by, not
  promoted). Resolved by evidence, not a rule change: CRWD's Aug 28 skip
  scored avoided-loss (-6.55%, confirmed Sep 4) and IONQ's Sep 8 skip has
  fallen -6.71% (Sep 10 close vs Ref) — two-for-two, both cap-blocked
  names would have lost money if forced through. The 75-85% deployment
  cap is validated as a genuine risk control; hold it as-is with no
  further monitoring needed unless a future cap-blocked, thesis-intact
  setup scores a wide "missed" verdict. No TRADING-STRATEGY.md change —
  the standing deployment band already covers this.
- L-016, "Materials leg empty on stall-breaker refresh", retired
  2026-09-11 (hit review-by, not promoted). Its literal trigger (the
  *same* leg empty on 2 consecutive refresh cycles) was never met —
  Materials recovered by Sep 1 (CRH added), and Sep 11's empty leg was
  Technology instead, a different sector several cycles later. Superseded
  by new lesson L-019, which generalizes the same tracking logic to any
  leg. No TRADING-STRATEGY.md change.
- L-014, "Re-evaluate CRM/CRWD for a pullback entry", retired 2026-09-08
  (hit review-by, directive fully executed, not promoted). Neither name
  set up the called-for clean pullback/consolidation entry across the
  full 5-session window (Sep 1, 2, 3, 4, 8): CRM extended further above
  its $250-253 zone with no pullback, and CRWD fell below its $225-230
  zone on continued chop (Sept 2-4 range $203.405-$218.295) rather than
  tightening into it. Per the lesson's own directive, both were dropped
  from the watchlist at the Sept 8 stall-breaker refresh. No
  TRADING-STRATEGY.md change — this was a one-off name-specific watch,
  not a process rule candidate.

- L-001, "XLE/MU Perplexity output unreliable", retired 2026-07-31,
  promoted to a permanent process rule (TRADING-STRATEGY.md Buy-Side Gate)
  after 2+ straight weeks of compliance (2026-07-15 to 2026-07-31) with
  zero fresh incidents.
- L-002, "Verify suspect repeated macro prints", retired 2026-07-31,
  promoted to a permanent process rule (TRADING-STRATEGY.md Buy-Side Gate)
  after 2+ straight weeks of compliance (2026-07-17 to 2026-07-31), with
  the stale VIX print recurring and being correctly flagged every time.
- L-003, "Widen watchlist beyond recycled tickers", retired 2026-07-24,
  promoted to a permanent process rule (TRADING-STRATEGY.md Buy-Side Gate)
  after 2 straight weeks of compliance sustaining the pipeline that
  surfaced KALU's catalyst.
- L-004, "Widen earnings-print verification beyond XLE/MU", retired
  2026-08-07, promoted to a permanent process rule (TRADING-STRATEGY.md
  Buy-Side Gate) after 2+ straight weeks of compliance (2026-07-24 to
  2026-08-07) with zero fresh incidents.
- L-005, "Cross-check extreme oil/WTI source dispersion", retired
  2026-08-07, promoted to a permanent process rule (TRADING-STRATEGY.md
  Buy-Side Gate) after 2+ straight weeks of compliance (2026-07-24 to
  2026-08-07), correctly resolving oil dispersion via XLE/USO bars each
  time it triggered.
- L-006, "Flag same-week ex-div/analyst-action risk at entry", retired
  2026-08-07, promoted to a permanent process rule (TRADING-STRATEGY.md
  Buy-Side Gate) after 2+ straight weeks of compliance (2026-07-24 to
  2026-08-07), checked at every new entry (ECL, CVX, LNG) with zero
  misses.
- L-007, "Monitor skip-scoreboard shift toward missed", retired
  2026-08-14 (hit review-by, not promoted). Already delivered its one
  intended escalation (2026-08-07, leading to the thin-liquidity
  bars-confirmation-window rule), and the 2026-08-14 review's newly-scored
  rows (FANG, VMC) came back skip-right/skip-right with zero missed
  verdicts — no continuation of the trend it tracked. Its monitoring
  function is subsumed by the weekly review's standing skip-scoreboard
  computation (STEP 3) and rule-change escalation path (STEP 5).
- L-008, "Monitor thin-liquidity bars-confirmation window", retired
  2026-08-21 (hit review-by, not promoted). Zero new entries were made
  under the extended 60-minute thin-liquidity window since the original
  Jul 30 GRC case across the full 2-review monitoring cycle — nothing
  further to report, no false-positive evidence either way. The
  underlying TRADING-STRATEGY.md rule (added 2026-08-07) stands
  unchanged; only the monitoring lesson is retired.
- L-010, "Stall-breaker refresh timing too late in the week", retired
  2026-08-28, promoted to a permanent process rule (TRADING-STRATEGY.md
  Buy-Side Gate, re-arm trigger 5+ -> 3+ sessions) after 2 straight weeks
  of compliance (2026-08-14 to 2026-08-28) with zero fresh incidents —
  correctly re-armed and refreshed the watchlist 3 times this cycle
  (Aug 24, 26, 28).
- L-011, "EOD snapshot balance_asof/settlement mismatches", retired
  2026-08-28, promoted to a permanent process rule (TRADING-STRATEGY.md,
  new Operational Rules section) after 2 straight weeks of compliance
  (2026-08-14 to 2026-08-28) with zero fresh mislabeling/mismatch
  incidents.
- L-013, "Broaden stall-breaker sector screen beyond Energy/Materials",
  retired 2026-09-04, promoted to a permanent process rule
  (TRADING-STRATEGY.md Buy-Side Gate) after 2+ straight weeks of
  compliance (2026-08-21 to 2026-09-04) — every refresh cycle (Aug 24,
  26, 28, Sept 1) screened a 3rd sector alongside Energy/Materials,
  surfacing AMAT, MRVL, and CRH, with zero fresh incidents.
- L-009, "Track persistent under-deployment against 75-85% target",
  retired 2026-09-04 (hit review-by, not promoted). Deployment reached
  and held the 75-85% band for 5 straight sessions (Sept 1-4,
  78.75%-78.94%), resolving the tracking question well inside the
  2026-09-11 deadline. No TRADING-STRATEGY.md change — the 75-85% band
  is already a standing rule; only the monitoring lesson retires.
- L-012, "Monitor widened catalyst-freshness window for false
  positives", retired 2026-09-04 (hit review-by, not promoted). Zero new
  entries were made under the widened 2-session/two-source window across
  the full 2-review monitoring cycle (Sept 1's ET was same-day-dated and
  didn't need the widening) — nothing to report, no false-positive
  evidence either way. The underlying TRADING-STRATEGY.md rule (added
  2026-08-21) stands unchanged; only the monitoring lesson retires.

## Decision Scoreboard

One row per skipped opportunity: a NEW watchlist name (Ref = prior-session
close when added), a trade idea with entry/stop/target that ended HOLD, or
a market-open gate rejection. One row per ticker per watchlist streak, not
per day. Rows are append-once; never rewrite a Ref close. Ref prices from
./scripts/alpaca.sh bars ONLY — never Perplexity. "+5d %" and Verdict are
filled by the weekly review: missed (>= +3% within 5 sessions) /
skip-right (between) / avoided-loss (<= -3%). Rows with verdicts older
than 10 sessions are pruned.

| Date | Ticker | Decision | Ref close | +5d % | Verdict |
|------|--------|----------|-----------|-------|---------|
| 2026-11-20 | DLTR | HOLD — new watchlist add (Staples/Disc), Q3 BMO Nov 24 hard-dated, no catalyst yet (L-045 pipeline) | 140.285 | +5.82% | missed (rel +4.01 missed) |
| 2026-11-20 | MDT | HOLD — new watchlist add (Health Care), FQ2 BMO Nov 24 hard-dated, no catalyst yet (L-045 pipeline) | 100.63 | -5.16% | avoided-loss (rel -6.98 avoided) |
| 2026-11-20 | A | HOLD — new watchlist add (Health Care), FQ4 AMC Nov 23 hard-dated, no catalyst yet (L-045 pipeline) | 175.415 | +2.77% | skip-right (rel +0.95 neutral); [throttle] skip px $184.78 -> -0.44% |
| 2026-11-23 | SJM | HOLD — stall-breaker refresh add (Staples/packaged foods), FQ2 BMO Nov 24 hard-dated, no catalyst yet | 133.68 | -2.37% | skip-right (rel -8.37 avoided) |
| 2026-11-23 | UNH | HOLD pre-market — stall-breaker refresh add (HC/managed care), TD Cowen Hold→Buy PT $455 dated Nov 20, single-source (WebSearch unconfirmed); market-open hard-check, entry ≤$355 / -7% cut / target ~$398 | 340.03 | +4.41% | missed (rel -1.60 neutral) |
| 2026-11-23 | BURL | HOLD — stall-breaker refresh add (Disc/off-price), Q3 BMO Nov 24 hard-dated, no catalyst yet | 245.43 | -1.94% | skip-right (rel -7.94 avoided) |
| 2026-11-24 | BBY | HOLD pre-market — stall-breaker refresh add (Disc, leader), Q3 FY27 beat + FY27 guide raise today (two-source: Perplexity + CNBC/8-K); alternate market-open hard-check, entry ≤$106 / -7% cut / target +15% | 97.01 | +6.77% | missed (rel +4.48 missed); [throttle] skip px $96.765 -> +7.27% |
| 2026-11-24 | DELL | HOLD — stall-breaker refresh add (Tech), FQ3 AMC today hard-dated, no catalyst yet; Nov 25 hard-check | 335.46 | +5.23% | missed (rel +2.93 neutral) |
| 2026-11-24 | DE | HOLD — stall-breaker refresh add (Industrials), FQ4 BMO Nov 25 hard-dated, no catalyst yet | 633.255 | +3.16% | missed (rel +0.86 neutral) |
| 2026-11-24 | DKS | HOLD — chase skip (Disc), Q3 beat + FY EPS raise Nov 24 (Perplexity), pre-mkt +16.40% vs Nov 23 base $133.58 ≥15% bar; skip px $155.49 | 133.58 | +12.25% | missed by Ref (rel +9.96 missed); skip px $155.49 -> -4.95% avoided |
| 2026-11-25 | ANF | HOLD — chase skip (Disc), Q3 beat + FY raise Nov 24 (Perplexity), Nov 24 close +19.88% vs Nov 23 base $140.28 ≥15% bar; skip px $168.165 (Nov 24 close, no pre-mkt print) | 168.165 | +11.38% | missed (rel +8.61 missed); Ref = skip px |
| 2026-11-25 | KSS | HOLD — chase skip (Disc), Q3 beat + FY raise Nov 24 (one-off-heavy EPS, Perplexity), Nov 24 close +19.52% vs Nov 23 base $21.21 ≥15% bar; skip px $25.35 (Nov 24 close) | 25.35 | +5.05% | missed (rel +2.28 neutral); Ref = skip px |
| 2026-11-25 | EMBC | HOLD — chase skip (HC), FQ4 beat Nov 24 BMO (Perplexity), Nov 24 close +40.35% vs Nov 23 base $5.75 ≥15% bar; skip px $8.07 (Nov 24 close) | 8.07 | -0.45% | skip-right (rel -3.22 avoided) |
| 2026-11-26 | SNY | HOLD — chase skip (HC/pharma), Insmed $41B acquisition Nov 24 (Perplexity, bars-confirmed), Nov 25 close +16.23% vs Nov 23 base $46.77 ≥15% bar; skip px $54.36 (Nov 25 close) | 54.36 | -0.42% | skip-right (rel -3.53 avoided) |
| 2026-11-26 | ECL | HOLD — stall-breaker refresh add (Materials, leader), PT raises/Investor Day Nov 13-19 stale (>2 sessions), no fresh catalyst | 308.81 | +1.16% | skip-right (rel -1.95 neutral) |
| 2026-11-26 | DD | HOLD — stall-breaker refresh add (Materials, leader), BMO top pick Nov 19 stale (>2 sessions), no fresh catalyst | 153.60 | +4.33% | missed (rel +1.22 neutral) |
| 2026-11-26 | RBRK | HOLD — new watchlist add (Tech), FQ3 AMC Nov 30 hard-dated, no catalyst yet (L-045 pipeline); XLK weakest | 107.945 | +10.01% | missed (rel +6.89 missed); L-050 drop Dec 2 per rule |
| 2026-11-27 | HUM | HOLD pre-market — stall-breaker refresh add (HC/managed care), KeyBanc Overweight PT $500 Nov 24 + TD Cowen Buy Nov 20 (two-source: gngresearch + fintel); primary market-open hard-check, entry ≤$420 / -7% cut / target ~$483 | 406.43 | +6.18% | n/a — entered Nov 27 |
| 2026-11-27 | LIN | HOLD — stall-breaker refresh add (Materials, leader) [no-cat], Q3 beat + Barclays PT raise dateless | 524.54 | +0.68% | skip-right (rel -2.43 neutral) [no-cat] |
| 2026-11-27 | NUE | HOLD — stall-breaker refresh add (Materials, leader), UBS Neutral→Buy PT $307 Nov 16 stale (>2 sessions) | 248.125 | +5.97% | missed (rel +2.86 neutral) |
| 2026-11-27 | VLGEA | HOLD — stall-breaker refresh add (Staples, loosened floor, ADV ~2.1k), FQ1 BMO ~Dec 1 hard-dated (unconfirmed), no catalyst yet | 39.61 | -16.31% | avoided-loss (rel -19.42 avoided) |
| 2026-11-30 | RIO | HOLD pre-market — new watchlist add (Materials, leader XLB +5.53% 5-sess), UBS Neutral→Buy Nov 30 (PT cut £73→£70; multi-source); primary market-open hard-check, entry ≤$80 / -7% cut / target ~$92 | 76.55 | +4.81% | n/a — entered Nov 30 |
| 2026-11-30 | GS | HOLD pre-market — new watchlist add (Financials), UBS Neutral→Buy PT $1,010 Nov 30 (multi-source); secondary market-open hard-check, entry ≤$845 / -7% cut / target ~$972 | 813.10 | +0.67% | n/a — entered Nov 30 |
| 2026-12-07 | PSX | HOLD — stall-breaker refresh add (Energy, 5-sess #2 XLE +1.99%), Goldman Buy upgrade Dec 2 stale (>2 sessions; base Dec 1 $250.84 → +0.39%); slot-blocked (6/6) | 251.81 | | |
| 2026-12-07 | MSM | HOLD — stall-breaker refresh add (Industrials, 5-sess #1 XLI +3.11%), William Blair upgrade Dec 1 stale (>2 sessions; base Nov 30 $112.99 → +7.36%); slot-blocked (6/6) | 121.31 | | |
| 2026-12-07 | SUNB | HOLD — stall-breaker refresh add (Industrials, #1), FQ2 BMO Dec 8 hard-dated (single source), no catalyst yet; slot-blocked (6/6) | 82.00 | | |
| 2026-12-07 | RTX | HOLD — gate-fail: catalyst (conditional add, #1 sector XLI; no today/2-session-dated catalyst) [no-cat]; skip px $206.11 (Dec 4 close) | 206.11 | | |
| 2026-12-08 | TSN | HOLD — stall-breaker refresh add (Staples, 5-sess #2 XLP +1.35%), StoneX initiated Buy Dec 8 (single source); slot-blocked (6/6) | 63.99 | | |
| 2026-12-08 | ELAN | HOLD — stall-breaker refresh add (HC, #4 XLV +1.12%), Morgan Stanley EW→OW Dec 8 (single source); slot-blocked (6/6) | 28.02 | | |
| 2026-12-08 | EW | HOLD — stall-breaker refresh add (HC, #4), Canaccord Hold→Buy Dec 7 (single source; base Dec 4 $107.67 → +0.18%); 3rd-HC concentration + slot-blocked | 107.86 | | |
| 2026-12-09 | COO | HOLD — stall-breaker refresh add (HC, 5-sess #1 XLV +2.36%), Citi Neutral→Buy Dec 9 (single source, unconfirmed); 3rd-HC concentration + slot-blocked (6/6) | 59.925 | | |
| 2026-12-09 | CLX | HOLD — stall-breaker refresh add (Staples, #2 XLP +1.63%), Barclays UW→EW Dec 9 (single source; non-bullish de-rating removal); slot-blocked (6/6) | 113.44 | | |
| 2026-12-09 | CPB | HOLD — stall-breaker refresh add (Staples, #2) [no-cat], FQ1 BMO Dec 9 hard-dated (unconfirmed), no catalyst yet; slot-blocked (6/6) | 22.80 | | |
| 2026-12-10 | VMRK | HOLD — stall-breaker refresh add (Real Estate, 5-sess #1 XLRE +0.91%), Deutsche Bank Hold→Buy Dec 10 (single source); slot-blocked (6/6) unless TGT exit frees slot; entry ≤$69 / -7% cut / target ~$79 | 65.51 | | |
| 2026-12-10 | VSNT | HOLD — stall-breaker refresh add (Comm Svcs, #2 XLC +0.72%), StoneX initiated Buy Dec 10 (single source); slot-blocked (6/6) | 35.79 | | |
| 2026-12-10 | AA | HOLD — stall-breaker refresh add (Materials, #3 XLB +0.45%), Morgan Stanley EW→OW Dec 10; metals theme cap w/ RIO → max ~6.3%; slot-blocked (6/6) unless TGT exit frees slot | 36.50 | | |
