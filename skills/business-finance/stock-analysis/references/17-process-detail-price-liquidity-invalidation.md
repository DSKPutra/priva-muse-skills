# Price Layer Detail — Liquidity to Limits (§§28–33)

Expanded §§28–33 of `17-process-and-epistemics.md`: liquidity/India tradability, short interest/crowding, events/non-fundamental flow, staged accumulation/invalidation, price–fundamental divergence, where technicals help/mislead. Open when assessing executability, staging, or divergence.

## 28. Liquidity, float and tradability

| Metric | Definition / how to compute | Indicative reading | Why it matters |
|---|---|---|---|
| Average daily traded value | Mean of (price × volume) over 20 and 60 days, in ₹ crore or $m | Judge against intended position size, not an absolute band | Liquidity is the constraint that turns a good idea into an unexecutable one |
| Bid-ask spread | Typical quoted spread as % of price | <0.1% liquid large cap; >1% is a warning | A wide spread is a permanent tax on every entry and exit |
| Free float | Shares outstanding less promoter/insider, government and strategic stakes | India: promoter holding is disclosed quarterly, so float is precisely knowable | Low float amplifies both squeezes and collapses and makes the chart less informative |
| Position as multiple of ADV | Intended position ÷ average daily value | Days-to-exit matters far more than days-to-build | If exiting takes 15 days at 20% of volume, the stop-loss does not exist |
| Passive / index ownership | Index membership and share held by index funds | — | Determines rebalance-driven flow and how the name behaves in an index event |

**India-specific tradability constraints** — these have no US equivalent and can dominate everything above:

- **Circuit filters / price bands** (2%, 5%, 10%, 20% depending on the scrip): a locked upper or lower circuit means no exit at any price that day. Serial lower circuits are a genuine liquidity failure, not a technical pattern.
- **Trade-to-trade (T2T) segment**: no intraday netting; every trade must be settled by delivery. Sharply reduces liquidity.
- **ASM / GSM surveillance** (Additional / Graded Surveillance Measure): additional margins, periodic call auctions and trading restrictions. A name under GSM has impaired price formation — treat its chart as uninformative and consider the name too hard.
- **F&O eligibility and ban periods**: when market-wide position limit utilisation exceeds the threshold, the stock enters an F&O ban where only position reduction is allowed, distorting cash-market price.

## 29. Short interest, crowding and positioning mechanics

**US/global:** track short interest as a percentage of float and of shares outstanding, its trend, days-to-cover (short interest ÷ ADV), borrow cost and availability, and hedge-fund crowding measures. Distinguish genuine directional shorts from convertible-arb, merger-arb and index-hedge shorting — the latter carry no view on the business. Cross-check against unusual option open interest and skew.

**India:** there is no equivalent retail-visible short-interest disclosure and the SLB market is thin, so use substitutes — stock futures open interest and its direction relative to price (rising OI with falling price suggests short build-up; falling OI with rising price suggests short covering), the cost of carry / futures basis, options open interest concentration at strikes, FII derivative statistics, and the F&O ban list. Promoter pledge levels are the closest Indian analogue to a forced-selling overhang.

*Why:* heavy short interest cuts both ways. It can be informed scepticism worth investigating — shorts do real forensic work and are often early — or it can set up violent squeezes that make price completely uninformative about fundamentals for weeks. Either way, crowding tells you the price on the screen may reflect positioning mechanics rather than any view of the business, which is exactly when a fundamental analyst should stop reading the tape as evidence.

## 30. Event behaviour and non-fundamental flow

Catalogue the stock's reaction to the last eight to twelve results: average absolute move, direction, whether gaps filled or held, and whether the stock continued to drift in the same direction for the following weeks (post-earnings-announcement drift). Note reactions to guidance changes, investor days and regulatory rulings, and how far ahead of results the stock typically moves. This is the empirical distribution for the single largest recurring risk event you will face while holding — and gaps that *hold* indicate genuine repricing, while gaps that consistently *fill* indicate an overreactive shareholder base.

Then identify **non-fundamental flow drivers**, because a meaningful share of short-horizon price movement has nothing to do with value:

- Index additions/deletions and rebalance dates (S&P/MSCI/FTSE; India: Nifty and Sensex reconstitution, MSCI free-float factor changes, which move Indian mid-caps hard).
- Lock-up expiries and offer supply. **India:** IPO anchor-investor lock-ins (staggered 30/90 days) and promoter lock-in, plus minimum-public-shareholding-driven promoter sell-downs and OFS.
- Follow-on offerings, shelf registrations, QIPs, convertible and FCCB issuance, preferential allotments to promoters.
- Buyback blackout windows; December tax-loss selling (US) and March fiscal-year-end effects (India); dividend and bonus record dates.
- Business seasonality — festive season and monsoon in India, holiday quarter in US retail — which must be compared year-on-year, never sequentially.

Recognising mechanical flow prevents two errors: reading forced buying as validation, and reading forced selling as deterioration. Occasionally it creates the opportunity, when mechanical selling temporarily overwhelms fundamentals.

## 31. Staged accumulation and invalidation levels

Before any entry is contemplated, write down: the full intended position size, the number of tranches, and **what specifically triggers each subsequent tranche** — a price level, a time interval, a valuation threshold, or a fundamental milestone such as a confirmed inflection in the metric the thesis depends on. Also write down the conditions under which you will **not** add, and cap the maximum size regardless of how attractive the name looks after a decline.

Then define **invalidation in fundamental terms first**: "gross margin fails to recover above X by FY27", "net debt/EBITDA exceeds Y", "the top customer is not renewed", "receivable days do not normalise within two quarters". Only after that, translate it into a price or drawdown level if you use one. Size so that hitting the invalidation level costs a pre-defined, acceptable share of capital, using volatility (ATR or realised vol) rather than a fixed percentage — an identical percentage stop is far tighter on a 15%-vol name than on a 55%-vol one.

Decide in advance whether stops are hard, mental, or **time-based** (a thesis that has not progressed by a stated date is a failed thesis, even if the price has not moved). Be explicit that stops in gapping or illiquid names may fill far away, and in Indian names locked at a lower circuit may not fill at all.

*Why:* staging converts entry timing from one high-stakes guess into a process, because nobody times bottoms. And a *pre-written* rule is the only thing that distinguishes disciplined averaging from averaging down into a broken thesis — the latter is the most common way a survivable loss becomes a portfolio-damaging one. Without a pre-committed invalidation level, sizing is arbitrary and losing positions get rationalised indefinitely, because the mind reliably rewrites the thesis to fit the price.

## 32. Price-fundamental divergence: the tape as evidence

When price disagrees sharply and persistently with the fundamental view — the stock falls steadily while your model and consensus estimates hold — do not resolve it by asserting that the market is wrong. Hunt for what the market might be discounting:

- credit signals: bond prices, CDS, rating agency outlook changes, commercial paper rollover, and in India the rating rationale and any covenant breach disclosure;
- supplier, customer and competitor results and commentary — the read-across usually arrives before the company's own numbers;
- insider and promoter behaviour, including pledge changes and creeping sell-downs;
- channel checks, hiring/attrition data, app and web traffic, customs and import-export data;
- short reports and litigation dockets;
- whether the divergence is stock-specific or shared by the whole peer group (Section 23).

Set an explicit rule for how much unexplained relative weakness triggers a formal thesis re-review, and record the outcome of that review either way.

*Why:* price aggregates many participants' information, some of it better than yours. Dismissing persistent divergence as "the market being wrong" is comfortable and occasionally correct, but it is also the standard prelude to a large permanent loss. The discipline is not to obey the tape — it is to let it force a genuine re-examination with a documented conclusion.

## 33. Where technicals add value and where they mislead

Be explicit about the boundary, and state it in the report so no reader over-weights this layer.

| Use | Verdict | Why |
|---|---|---|
| Trend direction and 200-day slope | **Useful** | Robust, simple, and the single best guard against value traps |
| Cross-sectional momentum (12-1) and relative strength | **Useful** | Among the most persistent documented empirical effects, though prone to crashes at inflections |
| Volatility and drawdown history for sizing | **Useful** | The honest input to how much risk a position actually carries |
| Liquidity, float, days-to-exit, circuit/surveillance status | **Useful** | Hard constraints; they determine whether the idea is executable at all |
| Pre-committed invalidation levels | **Useful** | Enforces a bounded loss and imposes a decision date |
| Volume confirmation and delivery percentage | **Moderately useful** | Directional evidence about conviction; noisy on any single day |
| Support/resistance and base structure | **Moderately useful, partly self-fulfilling** | Levels matter mainly because many holders sit near break-even there, and because many participants act on them |
| Named chart patterns, Fibonacci retracements, Elliott wave counts | **Not useful** | Pattern-matching on noise; the human eye finds structure in random walks |
| Multi-indicator "confluence", short-horizon oscillator signals | **Actively harmful** | Add enough indicators and one always confirms the view you already held |

Two enforcement rules. **Pre-commit to a small, fixed indicator set before looking at the chart** — adding indicators until one agrees with you is the characteristic failure of this entire discipline. And **score your own technical calls** the same way you score fundamental ones (Section 10); if they show no calibration, delete the layer rather than keep it as decoration.
