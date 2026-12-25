# Holdcos, recent listings, small caps and asset intensity — detail

Full NAV, prospectus/lock-up, liquidity/governance and capital-intensity detail behind main §§7–10. Open from `13-situations.md` when that situation is labelled. Every indicative range is indicative only: peer-set comparison and the company's own 5–10 year history override absolute bands, and jurisdiction rules must be verified as current before use.

## 7. Holding companies

**Recognise it.** The principal assets are equity stakes in other companies (listed or unlisted); standalone revenue is largely dividend and interest income; the market cap sits far below the market value of the stakes. Common in Indian promoter group structures and in European/Asian family conglomerates. See also `references/sectors/holdco-assetmgr.md`.

**What changes.** **Consolidated financials are largely meaningless to a minority holder.** Consolidated revenue and EPS include subsidiaries whose cash you do not control and, in the case of associates, businesses you own a slice of but do not consolidate. You own a claim on cash that must travel *up* through dividend policy, tax and holdco operating costs. Valuation is sum-of-the-parts, full stop.

**Build the NAV, in this order.**
1. Market value of each listed stake (price × shares held, as of a stated date).
2. A defensible valuation for unlisted stakes — an earnings or book multiple against listed comparables, disclosed clearly as an estimate, with a haircut for illiquidity.
3. Plus net cash / minus net debt at the **holdco standalone** level (not consolidated).
4. Minus holdco operating costs capitalised (annual holdco opex ÷ discount rate) — these are a perpetual leakage.
5. Minus estimated tax leakage on an eventual sale of the stakes (capital-gains tax on the embedded gain; **India:** verify the current LTCG rate and surcharge applicable to listed and unlisted shares separately).

Then: **discount = 1 − (market cap ÷ NAV)**, plotted over 5–10 years to establish the company's *own* normal range.

**Primary metrics.** Discount to NAV vs its own 5–10 year percentile; look-through earnings (your share of each investee's net profit); **cash dividends actually received** at the holdco (the only money that can ever reach you); holdco opex as % of NAV; share count trend.

**Signals that invert.**
- **A low consolidated P/E** on a holdco is meaningless and frequently the reason a screen surfaces it. Switch it off explicitly.
- **A very wide discount is not automatically an opportunity.** Indian holdcos commonly sustain 50–70% discounts for a decade or more. The money is made only when the discount is wide *against its own history* **and** there is a mechanism to close it: buyback, demerger, listing of a subsidiary, dividend policy change, holdco merger, activist pressure. Without a mechanism, a 60% discount can simply stay a 60% discount forever, and your return is only the underlying's return.
- **A holdco continually issuing shares to buy more stakes** widens the discount rather than narrowing it, and dilutes look-through earnings per share.

**The trap.** Treating NAV as a target price. Also: ignoring voting-vs-economic rights and cross-holdings — a circular structure where A owns B owns A inflates apparent NAV by double-counting; net it out.

---

## 8. Recent IPOs

**Recognise it.** Listed within roughly 24 months. No public reporting track record; only restated financials in the prospectus; analyst coverage originating mostly from the bookrunners.

**What changes.** You lack the one thing the rest of this skill depends on — the company's own history under public scrutiny. **The information asymmetry is at its maximum**, and it runs entirely against you: IPOs are sold, not bought, and are timed by informed sellers into favourable markets.

**Read the prospectus for:**
- **Fresh issue vs offer-for-sale split.** Fresh issue money goes into the company; OFS money goes to exiting shareholders. A 100% OFS means no capital is being raised for the business at all.
- **Selling shareholders' cost basis** and the valuation of the last pre-IPO round. A PE holder exiting at 8x their entry price two years later tells you what they think the business is worth.
- **Use-of-proceeds specificity.** "General corporate purposes" and "repayment of promoter loans" are far weaker than a named plant with a named capacity.
- **Lock-up expiry calendar.** **India (SEBI ICDR):** anchor investors — 50% of allotted shares locked for 30 days, remainder for 90 days; minimum promoter contribution locked for 18 months; other pre-issue capital typically 6 months. **US:** typically a 180-day underwriter lock-up, with earlier release triggers. Each expiry is a scheduled supply event.
- **3–5 years of restated financials**, looking specifically for a suspicious margin ramp into the IPO year, a working-capital squeeze (channel stuffing, stretched payables), related-party clean-ups executed just before filing, and one-off revenue booked in the final year.
- **Free float and index inclusion timeline** — small float plus future index addition creates mechanical demand that has nothing to do with value.

**Signals that invert.**
- **A beautiful three-year margin ramp is a warning, not a strength.** Pre-IPO financial dressing is common and reverts within 4–8 quarters of listing. Check whether the trend continues in the first post-listing results.
- **Grey-market premium and listing-day pop** carry zero information about business value.
- **Heavy anchor/institutional subscription** reflects allocation dynamics and momentum, not diligence you can rely on.

**The trap.** Valuing on prospectus-year margins. Wait for two to four quarters of *public* reporting and, where possible, past the first major lock-up expiry, before treating any margin as the base rate. In India, note that **SME-platform IPOs** (NSE Emerge, BSE SME) have materially lighter disclosure and post-listing scrutiny than main-board issues — apply §9 in full.

---

## 9. Micro and small caps

**Recognise it.** Market cap below roughly ₹5,000 crore or $2bn (indicative; adjust to the market), thin volume, few or no analysts, promoter/insider concentration.

**What changes.** Two things simultaneously: the inefficiency is real (institutions structurally cannot participate), and the safeguards are absent (no analyst scrutiny, weaker audit, weaker disclosure). Fraud and governance-failure base rates are far higher here than in large caps, so **verification effort must go up, not down**, exactly where information is scarcest.

**Primary metrics.**

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Median daily traded value | Median of (volume × price) over 6 months | Enough to exit in <10 trading days at ≤25% of daily volume | A "cheap" stock you cannot sell without moving the price 15% is not cheap. |
| Days to exit | Intended position size ÷ (25% × median daily value) | <10 days | Determines position size before any valuation work. |
| Bid–ask spread | (Ask − bid) ÷ mid | <1% | Wide spreads are a permanent tax on entry and exit. |
| Free float | 1 − (promoter + strategic + locked holdings) | >25% | Low float exaggerates both rallies and collapses. |
| Auditor quality and tenure | Identity of the statutory auditor; any resignation or qualified opinion | No resignations; recognised firm | **Auditor resignation is one of the highest-signal red flags available in this segment.** |

**Governance and existence checks — do these before valuation, not after.** Auditor/CFO turnover; qualified opinions and emphasis-of-matter paragraphs; board independence in substance; related-party transactions; contingent liabilities; regulatory action history. Then verify the business physically exists as described: plant visits or satellite imagery, customer and distributor references, employee headcount vs revenue, GST/tax filings, channel checks. **India:** CARO 2020 clauses (especially on statutory dues, undisclosed income, and diversion of funds), SEBI's ASM/GSM surveillance lists, trade-to-trade segment placement, and circuit filters — a stock locked at upper circuit cannot be sold, which converts a paper gain into a trapped position. **US:** SEC comment letters on EDGAR, Form 8-K Item 4.01 (auditor change) and Item 4.02 (non-reliance on prior financials), and PCAOB inspection status of the auditor.

**Signals that invert.**
- **A strong price move on low volume** is not confirmation of anything; it may be one buyer or a coordinated operation.
- **Very high reported ROE with poor cash conversion** in an unaudited-by-a-major-firm small cap is a fraud pattern, not a quality signal.
- **Concentrated promoter holding**, normally alignment, becomes control risk when combined with thin float and heavy related-party flow (§11).

**The trap.** Sizing a position by conviction rather than by liquidity. Do the days-to-exit calculation first; it caps the position regardless of how good the analysis is.

---

## 10. Asset-heavy vs asset-light

**Recognise it.** Asset-heavy: capex/sales persistently above ~10%, fixed assets several times revenue, high depreciation, long build cycles — utilities, cement, telecom, hotels, shipping, refining. Asset-light: capex/sales below ~2–3%, negative working capital, returns on a tiny capital base — software, franchising, asset-managers, brand licensors, platform businesses.

**What changes.** Capital intensity determines whether growth *creates or destroys* value. Two companies with identical earnings growth can have opposite owner outcomes if one must reinvest 120% of its profit to achieve it.

**Primary metrics.**

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Capex / depreciation | Full-cycle average | ~1.0–1.3x for a steady business; >2x = heavy expansion | Persistently below 1.0x means the asset base is being run down and reported profit is overstated. |
| Maintenance capex | Floor estimate = depreciation grossed up for asset-price inflation; better = management disclosure or a per-unit engineering estimate | — | Growth capex is optional; maintenance capex is a cost of staying in business. Owner earnings = CFO − maintenance capex. |
| Incremental ROIC | Δ NOPAT over 5 years ÷ Δ invested capital over 5 years | Above WACC, ideally >15% | The only number that says whether *new* money earns a return. Averages hide it. |
| Fixed-cost share | Fixed costs ÷ total costs; test EBIT at −20% volume | — | Quantifies operating leverage in both directions. |
| FCF conversion | FCF ÷ net profit, full cycle | >70% | Asset-heavy companies can report rising profits while consuming every rupee in capex. |

**Signals that invert.**
- **Asset-heavy:** strong EPS growth with FCF persistently negative is value destruction, not compounding. Ask where the cash went and what return it earns.
- **Asset-light:** a spectacular ROIC of 60%+ can signal a **reinvestment ceiling** — high returns on a base you cannot grow — which caps the compounding rate no matter how good the margin. Test whether the moat is real (brand, network effect, IP, switching costs, regulation) or merely an absence of assets, which is not a barrier to entry.
- **Asset-light with off-balance-sheet dependency** (outsourced manufacturing, leased everything, a single cloud provider) has real capital intensity sitting on someone else's balance sheet, with the associated fragility. Capitalise the leases and recompute ROIC before comparing to an asset-heavy peer.

**The trap.** Comparing ROIC across the two models without adjusting for leases and off-balance-sheet capital, and concluding the asset-light business is a better *compounder* when it may simply be a better *cash cow*.
