# Price Layer Detail — Trend to Drawdowns (§§20–27)

Expanded §§20–27 of `17-process-and-epistemics.md`: purpose, chart hygiene, trend, relative strength, 52-week/momentum, volume/ownership, volatility/beta/capture, drawdowns/regimes. Open when computing those inputs.

## 20. What the price layer is for

This layer is **supplementary**. It does not tell you whether a business is good, what it is worth, or whether the accounts are honest — those are settled by Parts 01-16 of this skill. What it legitimately provides is four things: (i) a risk-control frame (volatility, drawdown history, liquidity) that determines whether a correct thesis is survivable; (ii) a timing/staging frame that removes single-point entry guesses; (iii) a *challenge* signal — persistent relative weakness against peers is evidence that someone knows something; and (iv) pre-committed invalidation levels that stop a losing thesis from being rewritten indefinitely.

The rule for the whole of Part B: **a technical signal never overrides a fundamental conclusion, and a fundamental conclusion never entitles you to ignore a persistent price divergence.** Price gets to force a re-examination. It does not get to make the decision.

Report these items in a clearly labelled section, separate from the fundamental verdict, so a reader can discard the whole layer without disturbing the analysis.

## 21. Chart data hygiene

Before reading anything from a price series, verify it. Almost every wrong technical conclusion is downstream of a corrupted series, and the analyst never discovers the error.

- Confirm the series is **split- and bonus-adjusted**, and know whether it is price-only or total-return — for a 6% yielder the two diverge enormously over a decade.
- Confirm you are on the **primary listing**, not a thin ADR/GDR or a secondary line, and that currency is consistent throughout.
- Use **log scale** for multi-year charts; linear only for short windows. A linear twenty-year chart makes early percentage moves invisible and late ones look parabolic.
- Check the vendor's handling of spin-offs, reverse splits, ticker changes, scheme-of-arrangement demergers and rights issues. Cross-check two historical points against the company's own filings or the exchange's own bhavcopy/historical data.
- **India:** NSE and BSE prices differ slightly; pick one and stay on it. Adjust for bonus issues, stock splits and rights entitlements; verify the adjustment around any demerger, where vendors frequently leave an artificial gap.

## 22. Trend and moving-average structure

Identify the dominant trend on both weekly and daily charts: is price above or below the 50-day and 200-day moving averages, and — more informative than the level — is the 200-day sloping up, flat, or down? Note the sequence of higher highs/higher lows versus lower highs/lower lows. Check whether short-, medium- and long-term timeframes agree; conflict between them is itself information (usually that a change of regime is in progress).

Treat crossover signals (golden/death cross) as descriptive context, never as triggers. They lag by construction and whipsaw in range-bound markets.

*Why:* trend is the single most robust thing a chart provides, and the slope of the long-term average is a rough proxy for whether the market's assessment of the business is improving or deteriorating. **The specific value to a fundamental analyst:** a statistically cheap stock in a confirmed downtrend is the classic value-trap setup — cheapness plus a falling 200-day usually means estimates have further to fall, and the multiple is low because the E is wrong.

## 23. Relative strength vs index and vs sector

Absolute price movement conflates the company with the market. Plot the **ratio line** — the stock divided by the relevant index — over one, three and five years, and note whether it is making new highs, new lows, or basing.

Then decompose it in two steps, which answers the question "what do I actually own?":

1. **Stock vs sector index** — is this a stock-specific story or a sector story?
2. **Sector vs broad index** — is the sector leading or lagging the market?

Also compare the stock against three to six *named direct competitors* on one normalised chart, using the peer set you built in `10-peer-set.md` — not a GICS bucket. A stock breaking down while its peers hold up is a company-specific problem and demands an explanation before you conclude mispricing. The whole group breaking is a sector or macro problem, and the fundamental work should shift accordingly.

**India:** use the appropriate Nifty sector or thematic index (Bank, IT, Auto, FMCG, Pharma, Metal, PSE, Realty) rather than Nifty 50 alone, and compare a mid- or small-cap against Nifty Midcap 150 / Smallcap 250, because the broad index is dominated by large caps and will misstate relative performance badly.

*Why:* a stock up 10% in a market up 25% is quietly losing; a stock flat in a market down 20% is quietly winning. Persistent relative weakness ahead of bad news is one of the more reliable warning patterns in equity markets, and it is exactly the signal a fundamental analyst is temperamentally inclined to dismiss.

## 24. 52-week positioning and momentum

| Metric | Definition / how to compute | Indicative reading | Why it matters |
|---|---|---|---|
| Distance from 52-week high | (52wk high − price) ÷ 52wk high; note the date the high was set | Within ~10% in a rising trend = leadership; >50% off = repair job | Proximity to highs is a well-documented momentum anchor; investors under-react to good news |
| Distance above 52-week low | (price − 52wk low) ÷ 52wk low | Context only | Distinguishes "basing after a fall" from "still falling" |
| Distance from all-time high | Same, vs the all-time high and its date | A high set 8 years ago changes the story entirely | A multi-year lower high is a business-quality question, not a chart question |
| 1 / 3 / 6 / 12-month total return | Total return including dividends, absolute and relative to index and sector | — | The raw momentum inputs |
| 12-1 momentum | Trailing 12-month return excluding the most recent month | Top/bottom decile of the universe is the meaningful read | The standard cross-sectional momentum measure; skipping the last month avoids short-term reversal |
| Momentum quality | Is momentum backed by rising earnings estimates and delivered results, or by multiple expansion alone? | Earnings-backed is durable; multiple-only is fragile | Tells you what regime will hurt you |

*All indicative readings vary by market, cycle and period, and mean nothing without comparison to the stock's own history and its sector cohort.*

Two traps. First, **"down 60% so it must be cheap"** is pure anchoring: percentage decline says nothing about value, and a stock down 60% can fall another 60% (a further 60% decline from there leaves 16% of the original price). Second, momentum is prone to violent reversals at market inflection points — momentum crashes cluster at bear-market bottoms when beaten-down names rip hardest. Know whether your thesis is implicitly a momentum bet.

## 25. Volume, delivery and the institutional footprint

Compare volume on up days versus down days over the last four to thirteen weeks. Look for advances on volume above the 50-day average and pullbacks on declining volume; flag the opposite pattern — rallies on thinning volume, declines on expanding volume. Examine volume specifically around earnings, guidance and investor-day dates.

Technical accumulation/distribution indicators (OBV, A/D line) are noisy proxies. **Ownership filings are the real evidence**, so cross-reference:

- **US:** 13F quarter-over-quarter changes, number of institutional holders, active vs passive split, Form 4 insider transactions — separating genuine open-market purchases from option exercises and pre-scheduled 10b5-1 sales — and buyback execution disclosed in the 10-Q.
- **India:** the quarterly **shareholding pattern** (promoter, FII/FPI, DII, mutual fund, public — and critically, changes in promoter holding and pledge), **bulk and block deal** disclosures on NSE/BSE, SEBI insider-trading (PIT) disclosures by designated persons, and buyback/open-offer filings. Promoter pledge invocation is a distinctive Indian source of sustained mechanical selling.
- **India-specific volume quality:** the **delivery percentage** (deliverable quantity ÷ traded quantity), published daily by the exchanges. High volume with low delivery is intraday churn and says little; a rising delivery percentage on rising price is a genuinely different signal. There is no direct US equivalent.

*Why:* volume is the closest thing a chart has to a conviction measure — it shows how much capital was willing to transact at those prices. A breakout on no volume is often a liquidity artifact that fails. Heavy-volume down days indicate a motivated seller, often an institution unwinding a full position, which can cap a stock for months regardless of fundamentals — and knowing that changes entry pacing entirely.

## 26. Volatility, beta and capture

| Metric | Definition / how to compute | Indicative range | Why it matters |
|---|---|---|---|
| Realised volatility | Annualised stdev of daily log returns over 30 / 90 / 250 days | Large-cap staples ~15-25%; broad market ~15-20%; small/mid caps and cyclicals 35-60%+ | The primary input to any sizing decision |
| ATR % | Average true range ÷ price | 1-3% daily for liquid large caps; much higher for small caps | Sets how wide any stop must be to avoid noise-triggered exits |
| Implied vol / IV percentile | Option-implied vol vs its own 1-year history | IV percentile >80 = options expensive | Tells you whether the market expects an event, and whether hedging is cheap |
| Beta | Regression of stock returns on index returns, 1 / 3 / 5-year windows | Stability across windows matters more than the level | An unstable beta means the single number is meaningless |
| Up-capture / down-capture | Average stock return in up-index months ÷ index; same for down months | Up-capture > down-capture is the desirable asymmetry | Many stocks capture 80% of downside and 60% of upside — structurally a bad deal that a single beta hides |
| Factor exposures | Sensitivity to market, size, value, quality, momentum; plus rates, oil, FX where relevant | — | Exposes hidden concentration: ten "different" long-duration rate-sensitive growth names are one position |

*Indicative ranges vary enormously by market, market-cap band, cycle and measurement window; Indian small caps are structurally more volatile than developed-market large caps. Always compare against the stock's own history and its sector cohort first.*

Sizing a 60%-volatility name like a 15%-volatility name is how a correct thesis still produces an unacceptable outcome.

## 27. Drawdown history and regime behaviour

Chart the full drawdown series: maximum peak-to-trough decline, the depth of a typical annual drawdown, and the time to recover each one. Look specifically at behaviour in 2008, 2011, 2013 (India: taper tantrum and the rupee), 2015-16, Q4 2018 (India: the NBFC/IL&FS credit event), March 2020, 2022, and any sector-specific shock. For each decline, ask **what fundamentally caused it and whether that vulnerability still exists** — that question is what converts a chart into analysis.

Then test regime sensitivity: rising versus falling rates, steepening versus flattening curves, inflation up versus down, risk-on versus risk-off, dollar strength versus weakness, expansion versus recession. For India, add crude oil direction, USD/INR, monsoon and rural demand, and the government capex cycle. Note whether the sensitivity comes from the *business model* or only from the *multiple* — the distinction determines whether it is a permanent or a temporary problem.

*Why:* the relevant question is not what the stock returns but what you must survive to collect it. A name with a history of 45% drawdowns will produce another one; if that would force a sale for psychological, mandate or leverage reasons, the expected return is not actually available. Correlations also converge in stress, so diversification measured in calm markets is largely illusory.
