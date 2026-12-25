# Market Mechanics Detail — Tradeability, Liquidity and Float

Detail for `16-market-mechanics-and-tax.md` §§1–6. Open when running the tradeability gate on a sub-largecap, sizing against liquidity, or interpreting surveillance, circuits, delivery volume, halts or free float. Surveillance stages and their consequences are revised repeatedly — verify the current exchange framework.

## 1. Exchange surveillance status (India: ASM / GSM / ESM)

**India-specific.** Before anything else on an Indian smallcap or microcap, pull the current NSE/BSE lists: **ASM** (Additional Surveillance Measure — short-term and long-term stages), **GSM** (Graded Surveillance Measure, Stages I–VI), and **ESM** (Enhanced Surveillance Measure, aimed at SME and microcap counters). These are published as exchange files and revised on a fixed review cycle.

Record four things: the stage, the date applied, the consequences, and the next review date on which it can escalate or exit.

Typical consequences by escalation (verify the current framework — stages and their exact effects have been revised repeatedly):

| Escalation | Typical consequence | What it does to you |
|---|---|---|
| ASM short-term | 50–100% margin, sometimes reduced price band | Leverage gone; position cost rises |
| Trade-for-trade (T2T / BE series) | 100% delivery, no intraday netting | Cannot scale in and out; every trade settles |
| Price band cut to 5% or 2% | Daily move capped | A −50% repricing takes many sessions you cannot sell into |
| Periodic call auction | Trading collapses to one price-discovery window (weekly in the worst stages) | Effectively no continuous market; exit at whatever single price clears |
| No pledging, no derivatives | Collateral value zero; no hedge or short route | Cannot hedge the position you are stuck in |

**Why it matters.** Surveillance placement is the single biggest silent liquidity killer, and almost no screener surfaces it — so a "cheap" screen hit can be untradeable. It is also an exchange-generated signal that price and volume behaviour looks abnormal relative to fundamentals, which historically precedes regulatory action or collapse more often than it precedes recovery. A GSM Stage IV name is not a cheap stock; it is a stock you may be unable to sell for months.

**US/global analogue.** There is no direct equivalent, but check: SEC trading suspensions, "caveat emptor" flags on OTC Markets, exchange deficiency notices (Nasdaq/NYSE listing-standard non-compliance letters, minimum bid price and market-value tests), and Reg SHO threshold-list membership. For any OTC/pink-sheet name, treat absence of current information tier as an automatic fail.


## 2. Circuit limits, price bands and trade-to-trade

Identify the applicable band and the last 3–6 months of circuit history.

- **India:** daily bands of 20% / 10% / 5% / 2% on cash-segment stocks. Stocks in the F&O segment have no fixed daily band but operate under a dynamic price band (commonly 10%) that flexes in steps after a cooling-off period. T2T/BE-series stocks prohibit intraday.
- **US:** Limit Up–Limit Down (LULD) bands trigger 5-minute trading pauses rather than day-long locks; the Short Sale Restriction (alternative uptick rule) engages after a 10% intraday decline and persists into the next session.

Distinguish two very different events: a circuit **touched with volume** (genuine repricing, exit possible) versus a **locked circuit with no counterparty** (no exit at all). Count locked days separately.

**Why it matters.** Circuit structure, not historical volatility, defines your realistic worst case. A 5% lower circuit with no bids means a −50% move takes roughly fourteen sessions during which you cannot sell a single share — the drawdown is not a paper drawdown, it is a trap. Conversely, repeated *locked upper* circuits on a small float usually indicate operator-driven price movement rather than demand, and should pull the stock toward the surveillance and delivery checks rather than into the portfolio. Size positions against the band, not the beta.

---

## 3. Delivery volume vs traded volume (India)

**India-specific**, and one of the most useful free datasets the Indian market provides. NSE and BSE publish security-wise delivery quantity alongside traded quantity in the daily bhavcopy.

| Metric | Definition / how to compute | Indicative range | Why it matters |
|---|---|---|---|
| Delivery % | Delivery qty ÷ total traded qty, averaged over 30 / 90 / 250 days | Broadly 25–50% for liquid mid/large caps; higher for illiquid quality compounders; <20% signals churn | Separates ownership from speculation |
| Delivery-weighted volume trend | Delivery qty (not turnover) trend over 12 months | Rising with price = accumulation | Confirms whether a rally has real buyers |
| Divergence flag | Traded volume spiking while delivery % collapses | Any sharp fall below the stock's own 250-day norm | Classic churn / operator signature |

Benchmark **against the sector and against the stock's own history**, never against an absolute number: an index-heavyweight with heavy derivative and algorithmic activity will structurally show lower delivery than an illiquid quality smallcap, and neither reading means what the raw figure suggests.

**Why it matters.** A price move on huge volume at 15% delivery is rotation that typically reverses; the same move at 60–70% delivery suggests genuine accumulation that has to be sold before the price falls back. Persistently low delivery plus rising price plus a small free float is the standard fingerprint of price manipulation, and it pairs directly with Sections 1 and 6. **US analogue:** no delivery data exists; substitute short interest and days-to-cover, off-exchange (dark) volume share, and 13F/13D-G ownership changes.

---

## 4. Liquidity, impact cost and realistic exit size

Compute in **value, not shares** — share counts are meaningless across prices.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Median daily traded value (ADV) | Median (not mean — spikes distort) of daily turnover over 6 months | Depends entirely on your AUM; the ratio below is what matters | Base unit for every supply and sizing calculation |
| Days to exit | Position value ÷ (ADV × 10–20% participation) | ≤5 days for a core position; >20 days is a research-only name | The only honest definition of position capacity |
| Impact cost | Exchange-published cost of a standard order (India: NSE publishes impact cost for a Rs 1 lakh order); or model half-spread + depth | Low single-digit basis points for liquid names; >1% is a red flag | Also the exchange's own gating metric for index and F&O eligibility, so it forecasts inclusion |
| Bid–ask spread | Time-weighted spread ÷ mid | A few bps liquid, tens of bps smallcap | Direct round-trip cost, charged twice |
| Derivatives availability | Is the stock in NSE F&O / has listed US options? | — | Determines whether you have any hedge or short route at all |

**Why it matters.** Position size is set by exit liquidity, not conviction. A stock trading Rs 2 crore a day cannot absorb a Rs 5 crore position without moving the price double digits — the exit cost eats the alpha you did the analysis to find. Liquidity is also reflexive: it evaporates precisely in the drawdown when you want to sell, so stress the calculation at 30–50% of normal ADV before deciding the position is exitable.

---

## 5. Halts, suspensions and market-wide circuit breakers

Check the stock's own history of exchange **suspensions** — non-compliance with listing regulations (India: SEBI LODR; US: exchange listing standards), delayed results, auditor resignation, scheme-of-arrangement freezes — and any compulsory-delisting watchlist entry. A suspension freezes capital for an indefinite period, and compulsory delisting can leave you holding an unlisted security with no realistic market.

Separately understand **market-wide circuit breakers**: index moves of 10 / 15 / 20% trigger halts ranging from 45 minutes to the rest of the session, with the duration depending on the time of day the trigger is hit. Know your market's pre-open, post-close and any block/bulk-deal windows.

**Why it matters.** Stop-losses do not execute during a halt, and the gap on resumption routinely prints through them. Anyone running leverage must size for a scenario in which they cannot act for a full session and then reopen 15% lower. This is a mechanical risk, independent of the company.

---

## 6. Free float and float-adjusted supply

From the quarterly shareholding pattern (India: mandatory under LODR, filed on the exchanges; US: proxy statement, 13F/13D/13G, and the cover page of the 10-K), compute **true free float**:

> Shares outstanding − promoter/insider holding − locked-in shares − strategic, parent and government holdings − pledged/encumbered shares

Track quarter-on-quarter movement in promoter, FII/DII (India), institutional (US), and small-retail buckets, plus the total number of shareholders. **India:** also check FPI sectoral and aggregate ceilings and the resulting "foreign room", because MSCI and FTSE apply a foreign-inclusion factor that can halve an index weight regardless of size.

**Why it matters.** Float is the denominator for every supply event in §§7–14 (`16-market-detail-dilution-corporate-actions.md`). A 12% float means an index inclusion or a 5% promoter sale is an enormous event; a 70% float absorbs the identical flow invisibly. Two composition signals to read directly: a **rising retail shareholder count against falling institutional holding** is usually distribution into weak hands, and a shrinking float with rising price and low delivery is a manipulation signature, not a scarcity story.

