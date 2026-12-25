# Returns detail — cash conversion, goodwill, cycle durability, benchmarking, fade, segments

Detail for `05-returns-and-dupont.md` §§6–7. Open when testing whether ROIC is real, normalising it, benchmarking it, or splitting it by segment.

## Cash returns: is the ROIC real

```
CROIC = FCF ÷ invested capital (state the capex definition)
     or (CFO − maintenance capex) ÷ invested capital
FCF conversion = FCF ÷ NOPAT
Accrual ratio = (NOPAT − FCF) ÷ average invested capital
```

Accounting ROIC inflates via revenue recognised ahead of cash, capitalised operating costs, understated depreciation, or a working-capital build that never unwinds. Cash returns are the audit.

- Compare 5-year average CROIC with 5-year average ROIC; a persistent gap over a few points needs explanation, and "investing for growth" qualifies only if growth capex is separately identifiable.
- CFO ÷ net income above 1.0 on a rolling 3–5 year basis is the baseline; sustained below 0.8 is a serious signal (`03-earnings-quality.md`).
- Growing companies legitimately show depressed FCF conversion from growth capex and working capital; separate maintenance from growth capex first — depreciation is a crude floor for maintenance.
- A rising accrual ratio across several years means an increasing share of reported return exists only on paper.

Red flags: ROIC persistently and materially above CROIC; conversion deteriorating while reported margins improve; capitalised development costs or capitalised interest growing faster than revenue.

## Tangible versus total capital: the goodwill effect

For any acquirer compute both. Return on tangible invested capital (goodwill and acquired intangibles excluded) is the operating business; ROIC on total capital (goodwill included) is what shareholders paid, premiums and all. The gap measures capital-allocation quality directly: a serial acquirer can run 40% on tangible capital and 9% on total — businesses good, prices not. Roll-ups habitually headline the tangible figure.

Check goodwill + acquired intangibles as % of invested capital; the 5–10 year trend in the gap (widening = premiums rising or acquired performance falling); the goodwill-impairment history, each impairment documentary evidence of overpayment; and whether the company's own "return on capital" disclosure quietly uses the tangible base.

## Consistency across a full cycle

One year tells almost nothing. Pull 7–10 years minimum spanning a genuine downturn and compute: mean and median ROIC (prefer median where one year is extreme); standard deviation / coefficient of variation (volatility is the fingerprint of cyclicality or a fragile position); minimum trough ROIC — the honest floor and best single downside predictor, a worst year of 14% versus −3% is a different animal whatever the averages; years with ROIC > WACC out of 10 (value creation as habit, not event); peak-to-trough drawdown (cyclical rent versus franchise); trend line (improvement, stability, slow erosion).

Durable, high, low-volatility returns are the strongest quantitative moat evidence. Cross-check the qualitative moat view (`02-core-factors.md`): if the narrative claims a widening moat and ROIC has fallen six years, the numbers win.

Red flags: clearing WACC only at the cycle top; one exceptional year carrying the average; no history through a real downturn (recent IPO, post-restructuring, model younger than the last recession); each cycle peaking lower than the last — structural decline dressed as cyclicality.

## Normalisation: mid-cycle return

Capitalise sustainable earning power, not the snapshot. (1) Strip non-recurring items from NOPAT — restructuring, litigation, disposal gains/losses, impairments, insurance recoveries, translation effects, one-off incentives — listed, not silently deleted. (2) Normalise tax to a sustainable cash rate. (3) Mid-cycle the margin: multi-year average realised price or spread for cyclicals (average GRM for a refiner, mid-cycle steel spreads, through-cycle credit cost for a lender); spot economics on a cyclical gives the classic trap of lowest P/E and highest ROCE at the top. (4) Quantify reported versus normalised ROIC and explain the gap in one line. (5) Audit management's adjustments: a charge excluded every year for five years is a recurring operating cost; recompute without their adjustments and compare.

Red flags: returns dependent on a booming end-market or commodity price; "one-time" items recurring annually; normalised materially below reported; adjusted metrics excluding only unfavourable items; the definition of "adjusted" changing mid-period (`07-forensic-red-flags.md`).

## Benchmarking: peers and own history

Absolute levels mean nothing; benchmark twice. Against peers (set built with `10-peer-set.md`): same cycle window and aligned fiscal years; normalise accounting before ranking — lease presentation (IFRS vs US GAAP), R&D capitalisation, revaluation, goodwill history and consolidation scope each move ROIC several points, and ranking un-normalised figures is confident nonsense; report percentile rank on ROIC, margin and turnover separately, which shows immediately whether advantage is a margin or turnover story; watch trend in relative rank over level — third quartile to first is a different investment from drifting the other way at the same ROIC.

Against own history: spread versus 5- and 10-year average ROIC, and margin and turnover independently. Beating peers while decaying against itself is a sector in structural decline, which peer comparison alone misses.

Red flags: peer set with differently structured or regulated businesses; below-peer returns explained away by narrative; apparent outperformance vanishing once leverage and accounting policy are equalised.

## Fade rate and competitive advantage period

High returns attract capital and capital compresses returns toward WACC in most industries; the fade rate is a larger intrinsic-value driver than next year's growth rate, where almost all attention goes. Assess: the firm's own persistence (consecutive years ROIC > WACC, spread widening or narrowing — a long stable record is real evidence); industry fade pattern (network effects, regulated monopolies, entrenched distribution, high-switching-cost software and brands in low-innovation categories resist for decades; commodity manufacturing without cost advantage, hardware and undifferentiated services fade in about three years); reinvestment runway (25% ROIC on a base that cannot grow is worth less than 20% with a decade of reinvestment — runway × ROIIC is the engine); what breaks it — name the entrant, technology, regulation or input shift, and what would be observed first.

Make it explicit in valuation (`06-valuation.md`): state the competitive advantage period and fade ROIC toward WACC beyond it. A DCF holding today's ROIC into perpetuity assumes the company defeats competition forever, usually the largest source of overpayment. Red flags: permanently high returns assumed with no identifiable moat; excess returns already fading while narrative claims the opposite; well-capitalised entrants arriving; industry-wide compression across the peer set.

## Segment and divisional returns

Consolidated ROIC is an average and averages hide the decision. Compute segment EBIT ÷ segment capital employed (segment assets − segment operating liabilities). India: Ind AS 108 usually discloses segment assets and liabilities, so segment capital employed is directly computable — use it. US: ASC 280 requires segment assets only where regularly reviewed by the chief operating decision maker, so segment capital is often unavailable; fall back on segment margins plus disclosed capex by segment.

Identify segments above and below group WACC and where incremental capital went over five years. A high-return core funding chronic losses elsewhere is the commonest conglomerate value destruction and invisible in the consolidated ratio. Capital flowing consistently to the lowest-return segment is a verdict on management (`08-governance.md`). Segment work also reveals hidden value: a crown-jewel division dragged down in the consolidated number grounds a sum-of-the-parts, divestiture or demerger case.

Red flags: heavily aggregated or repeatedly redefined segments; one segment carrying group returns; loss-making units retained indefinitely with no credible turnaround; segment reporting changed right after a division started underperforming.
