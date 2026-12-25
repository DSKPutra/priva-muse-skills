# Market Mechanics Detail — Dilution and Corporate Actions

Detail for `16-market-mechanics-and-tax.md` §§7–15. Open when building the dilution map or supply calendar, or when a QIP, preferential issue, warrant, convertible, rights issue, bonus/split, buyback, lock-in expiry, index event, open offer, delisting or scheme is live or authorised.

## 7. The dilution map: build it once, in shares

Before working through Sections 8–13 individually, build one table. Every row is a claim on your per-share economics.

| Instrument | Where to find it | Key parameters to record | Effect on share count |
|---|---|---|---|
| Enabling resolution (unused) | AGM/EGM/postal-ballot notice; board outcome filings | Amount authorised, date passed, validity (typically 1 year) | Contingent — price it as an overhang |
| QIP / follow-on / shelf | Exchange filing; **US:** S-3 shelf, ATM programme in 10-Q | Size, floor formula, discount, allottees | Immediate |
| Preferential allotment | Postal ballot / EGM notice | Allottee identity, relationship, price vs floor, lock-in | Immediate |
| Warrants | Same notice; balance-sheet note | Exercise price, 25% upfront, 18-month window, lapse history | Deferred, holder-optional |
| Convertibles (FCCB/CCD/OCD/CCPS) | Balance-sheet notes, annual report | Conversion price, ratio, reset/ratchet, maturity | Deferred, sometimes automatic |
| ESOPs | ESOP note, cash flow statement | Outstanding, vested, weighted exercise price, annual grant run-rate | Continuous drip |
| Rights issue | Letter of offer | Ratio, price, RE trading window | Immediate, but pro-rata |
| Bonus / split | Corporate action circular | Ratio, record date | None economically |

Then compute two numbers and use them consistently downstream: **fully diluted share count** (assume every in-the-money instrument converts) and **annual dilution rate** over the last 5–7 years (CAGR of diluted shares outstanding). Recompute EPS, P/E and market cap on the diluted base. If your valuation used basic shares while an in-the-money convertible sits in the notes, your valuation is simply wrong.


## 8. QIP, preferential allotment and warrants

**QIP (India).** Check for board/shareholder **enabling resolutions** — they frequently sit dormant for a year before use — the size sought, the SEBI floor-price formula (a two-week volume-weighted average of the relevant period), the actual discount to market, the allottee list, the stated use of proceeds, and resulting dilution. Note the 6-month lock-in on QIP shares and the minimum gap rule between successive QIPs.

The real signal is **who was allotted**. Marquee long-only institutions validate the story and price. Allotment to unknown entities, or to parties with a visible relationship to the promoter, at or near the floor price, is a governance flag that belongs in `08-governance.md` as well as here.

**Preferential allotment and warrants (India).** Read the postal-ballot/EGM notice: allottee identity and relationship to promoters, pricing versus the SEBI floor, lock-in (longer for promoter allottees; commonly 18 months for others, and up to three years for promoter minimum-contribution tranches — verify current SEBI ICDR provisions). Warrants carry 25% upfront with 18 months to pay the balance and exercise.

Track the **history of earlier warrants**, which is unusually informative:
- Promoters exercising warrants at a price far below market = a wealth transfer from minority shareholders, plus a known deferred dilution overhang.
- Promoters letting warrants **lapse and forfeiting the 25%** = they judged the stock above fair value with their own money at stake. That is one of the cleanest negative signals available.

**US analogue.** Shelf registrations (S-3) and at-the-market (ATM) programmes are the structural equivalent of an unused enabling resolution — an active ATM on a cash-burning company means continuous supply. PIPEs, and SPAC-era warrant overhangs with redemption triggers, are the equivalents of preferential allotments and warrants; read the warrant terms, not the headline share count.

**Why it matters.** An unused authorisation is not nothing — it is a written option the company holds to sell shares to someone else at a discount, and it caps the stock near the floor price until resolved. Price the overhang; do not wait for the announcement.

---

## 9. Convertibles and the honest diluted share count

Search the balance-sheet notes and annual report for every convertible: FCCBs, compulsorily and optionally convertible debentures, convertible preference shares. Record conversion price, conversion ratio, reset clauses, maturity, coupon, and whether conversion is compulsory or at the holder's option.

Three specific things to hunt for:

1. **Anti-dilution / ratchet clauses** that reprice the conversion downward if the stock falls. These create a death-spiral: a falling price increases shares issued, which increases dilution, which pushes the price lower. Any structure with a floating conversion price tied to a trailing market price should be treated as a solvency issue, not a capital-structure detail.
2. **Unconverted instruments near maturity**, especially FCCBs. Out-of-the-money convertibles do not convert — they become a hard cash redemption liability, often in foreign currency, on a fixed date. That belongs in the debt-maturity ladder in `04-balance-sheet-and-cashflow.md`, not in the equity story.
3. **The EPS gap.** Reported basic EPS can overstate per-share earning power materially when convertibles are outstanding. Always restate.

---

## 10. Rights issues

Record the entitlement ratio, issue price versus market, record date, and — India-specific — the **Rights Entitlement (RE)** window: REs are credited to demat and trade on the exchange for a limited period, then **lapse worthless**.

Compute the theoretical ex-rights price (TERP):

> TERP = (existing shares × cum-price + new shares × issue price) ÷ total shares after issue

**Why it matters.** A rights issue is not dilutive to a participant — it is dilutive only to someone who neither subscribes nor sells their REs. Retail holders let REs lapse routinely, which is a pure, avoidable, 100% loss on the entitlement value. Two analytical reads matter more than the arithmetic: **is the promoter taking up their full entitlement or renouncing** (non-participation is a strong statement about their view of the price, or about their own liquidity), and **what are the proceeds for** — growth capital versus repairing a balance sheet the last raise was also meant to repair. Deeply discounted rights also mechanically reset the price chart, so verify that price history and moving averages used anywhere in the analysis are adjusted.

---

## 11. Bonus, splits and consolidations

Confirm record date, ex-date and adjustment factor, and verify that **price history, moving averages, per-share metrics and any screen output have been adjusted**. Unadjusted data is a silent generator of false signals in every backtest and screener.

Check how a bonus is funded (free reserves versus securities premium) and whether the company has a pattern of announcing bonuses into price strength. For a **reverse split / consolidation**, find the reason — it is very often cosmetic, undertaken to escape a minimum-price rule, a surveillance category or an exchange listing standard, on a business that is genuinely impaired.

**Why it matters.** Bonuses and splits create exactly zero economic value; they change the share count and nothing else. Yet they reliably trigger retail buying, which makes them a convenient distribution window for insiders. Treat the announcement as an event to examine for *who is selling into it*, never as a positive fundamental datapoint.

---

## 12. Buybacks: tender vs open market

Determine the route first — the two are economically different instruments.

| | Tender offer | Open market |
|---|---|---|
| Commitment | Binding for the stated size at the stated price | Non-binding authorisation; a ceiling, not a promise |
| Price | Fixed premium to market | Market price up to a maximum |
| Small-shareholder edge (**India**) | 15% of the buyback reserved for holders with ≤Rs 2 lakh at record date, often producing very high acceptance ratios | None |
| Analytical treatment | Estimate acceptance ratio from the shareholding pattern; a real, computable arbitrage | Assume partial completion; check actual spend versus authorised |

Always check: is the buyback funded by surplus cash or by **debt**, or by cash the operating business actually needed? Are promoters/insiders tendering (participation changes the acceptance ratio and the signal)? And how does the buyback price compare to the company's own historical multiple range — buying back stock at a peak multiple destroys value exactly as reliably as issuing at a trough (see `08-governance.md` on capital allocation scoring).

**Tax, and it inverts the conclusion.** **India:** for buybacks after the October 2024 change, proceeds are taxed **in the shareholder's hands as dividend income** at slab rate, with the cost of the tendered shares treated as a capital loss — this reversed the economics that made buybacks tax-efficient under the earlier company-level buyback-tax regime. **US:** a 1% corporate excise tax applies to net repurchases, and the shareholder's receipt is a capital-gains event, not dividend income. Verify current provisions before modelling any tender arbitrage; the after-tax answer, not the premium, is the answer.

---

## 13. Lock-in expiries and pre-IPO supply cliffs

Build an explicit calendar. **Size every tranche in shares, in percent of float, and in days of ADV** — the third number is the one that predicts the price impact.

Typical Indian tranches (verify against the offer document and current SEBI ICDR rules):

| Tranche | Typical lock-in | Seller behaviour |
|---|---|---|
| IPO anchor investors | 50% released at ~30 days, remainder at ~90 days | Mixed; the 90-day tranche is the larger event |
| Pre-IPO / PE-VC holders | ~6 months | Price-insensitive; 10x cost bases mean any price works |
| Promoter minimum contribution | 18 months to 3 years | Watch the date; often the last cliff |
| QIP shares | 6 months | Institutional, usually orderly |
| Preferential allotment | 6–18 months depending on allottee | Related-party allottees often sell immediately on release |
| ESOP vesting cliffs | Per scheme | Recurring, not a one-off |

**US analogue:** IPO lock-ups (commonly 180 days, with early-release triggers tied to price or earnings dates), Rule 144 volume limits for affiliates, and Form 144 filings.

**Why it matters.** This is the most predictable, calendar-driven source of downside in recently listed companies, and it is routinely ignored by fundamental analysis. A release of 40% of shares into a stock that trades a fraction of a percent of its float daily is an unavoidable supply shock, and the market typically front-runs the date rather than waiting for it. Early PE/VC investors are not valuation-sensitive sellers — they are return-crystallising sellers, and they will accept any price above their cost basis.

---

## 14. Index inclusion, exclusion and rebalance flows

Track eligibility and review calendars, not just current membership.

- **India:** Nifty 50 / Next 50 / Midcap / Smallcap, Sensex, and the **AMFI semi-annual large/mid/small-cap reclassification**, which forces actively managed mid- and small-cap funds to adjust holdings, not just passive funds. Also watch F&O inclusion/exclusion, which changes hedgeability and margin.
- **Global:** MSCI quarterly/semi-annual reviews and FTSE reviews — pay attention to their float factors and **foreign-room adjustments**, which can produce a weight far below what market cap implies. **US:** S&P index committee additions (discretionary, announced with a short lead) and the annual Russell reconstitution (rules-based, heavily front-run).

Estimate passive demand as **(index weight × tracking AUM) expressed in days of ADV**, and note the **announcement date versus the effective date** separately.

**Why it matters.** Passive funds must trade at the close on the effective date regardless of price, so an inclusion creates mechanical buying and an exclusion mechanical selling that can be many multiples of daily volume. But the move mostly happens *between* announcement and effective date and then partially reverses — buying an inclusion after the announcement is usually buying the top. Treat index flow as a timing and execution consideration, never as a thesis. Impact cost (§4, `16-market-detail-tradeability-float.md`) is the exchange's own eligibility gate, so improving impact cost is a leading indicator of future inclusion.

---

## 15. Open offers, delisting and schemes of arrangement

These events override your thesis entirely — the exit price becomes a formula, not your valuation.

- **India — SEBI Takeover Code (SAST):** an acquisition crossing the 25% threshold, or creeping acquisition beyond the permitted annual limit above it, mandates an open offer for a further 26%. Check the offer price formula and estimate the acceptance ratio.
- **Voluntary delisting (India):** reverse book building, the discovered price, the 90% threshold, and the limited post-delisting exit window. **US:** going-private transactions under Rule 13e-3 with a SC 13E-3 filing.
- **Demergers, mergers and schemes:** record the swap ratio, record date, when the resulting entity lists (there is often a gap during which you hold an untradeable entitlement), and — critically — the **cost-basis apportionment** between the original and resulting entities for tax.

**Why it matters.** You can be forced to exit at a price you did not choose, or be left holding an unlisted share because you failed to tender by a deadline. Delisting arbitrage and open-offer acceptance ratios materially change expected return and should be modelled explicitly when live. Demerger cost-basis apportionment is a routine source of tax error because brokers frequently show the new entity at zero cost, overstating the gain by the entire sale value.

