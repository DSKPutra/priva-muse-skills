# Cash Flow Detail — Accruals, FCF, Capex, SBC, Sources and Uses, Tax and Durability

Detail for `04-balance-sheet-and-cashflow.md` §§14–22. Open when bridging profit to cash, defining FCF, splitting maintenance capex, adjusting for SBC, building sources and uses, or normalising cash tax and mid-cycle FCF.

## 14. Does profit become cash? Accrual quality

The highest-yield single test in fundamental analysis. Earnings are an opinion; cash is a fact.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| CFO / net income | Cumulative over 3–5 years, never one year | ~1.0 or above cumulatively | A durable business converts essentially all accounting profit into cash over a cycle |
| CFO / EBITDA | Cash conversion before capex | 70–90%+ for asset-light; structurally lower where working capital is heavy | Isolates working-capital and cash-tax leakage from the capex question |
| Sloan accrual ratio | (Net income − CFO) ÷ average total assets | Low; above ~10% is a flag | High-accrual firms systematically underperform — one of the most robust anomalies in the literature |
| Balance-sheet accruals | Δ(non-cash working capital + net non-current operating assets) ÷ average total assets | Low and stable | Catches accruals that bypass the cash-flow-statement bridge |
| Non-cash add-back share | (D&A + SBC + impairments) ÷ the NI-to-CFO bridge | Understand the mix | A CFO held up entirely by add-backs is not the same as one held up by collections |

**How to run it.** Bridge net income to CFO line by line for each of the last five years and label every line as (a) genuinely non-cash and recurring, (b) non-cash and one-off, or (c) working capital. Then ask the diagnostic question: is the gap explained by depreciation on a real asset base, or by receivables and inventory? A company reporting record earnings while continually borrowing has already answered it.

Never conclude from a single year. Working-capital swings, one-off settlements and acquisition timing distort one year and wash out over three to five.

---

## 15. Free cash flow: define it before you use it

There is no single FCF. State the definition, apply it identically across the peer set, and show the bridge.

| Variant | Definition | Use it for |
|---|---|---|
| Simple FCF | CFO − capex | The default; comparable across most non-financials |
| Levered FCF (FCFE) | CFO − capex − mandatory debt amortisation (interest already inside CFO under US GAAP) | What is genuinely available to equity after the lenders are served |
| Unlevered FCF (FCFF) | NOPAT + D&A − capex − ΔWC | DCF inputs; independent of capital structure |
| FCF after leases | Subtract lease principal repayments, which IFRS 16 / Ind-AS 116 route to financing | Restoring comparability for retailers, airlines and hotels |
| SBC-adjusted FCF | FCF − stock-based compensation | Tech and growth names (§17) |
| Owner earnings | Net income + D&A − maintenance capex − required working-capital investment | The economic version; requires a maintenance-capex estimate (§16) |

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| FCF margin | FCF ÷ revenue | 5–10% solid for industrials; 20%+ for mature software; near zero or negative is normal mid-build for infra and miners | The clearest single measure of how much of a rupee of sales the owner keeps |
| FCF / net income | Cash conversion of earnings | ~0.8–1.0+ over a cycle | Combines accrual quality and capital intensity into one number |
| FCF / EBITDA | Conversion after capex, cash tax, interest and working capital | >50% for asset-light; structurally lower for asset-heavy | Exposes the gap between the EBITDA management guides on and the cash that arrives |
| FCF yield | FCF ÷ market cap (equity) or ÷ enterprise value (unlevered) | Compare to the risk-free rate and to peers | The bridge into valuation — see `06-valuation.md` |

Build the **EBITDA-to-FCF bridge** explicitly — cash interest, cash tax, ΔWC, capex, lease principal — each as a percentage of EBITDA. It tells you *where* the cash leaks and whether the leak is structural or fixable. Two firms with identical EBITDA can produce wildly different FCF, and the bridge is the entire explanation.

**Red flags:** FCF positive only after cutting essential capex; FCF reached with asset sales, tax refunds or insurance proceeds sitting inside the operating section; FCF margin falling while revenue grows (growth that never reaches the owner); positive trailing FCF with negative FCF across the preceding cycle.

---

## 16. Maintenance versus growth capex

Only growth capex is discretionary. Maintenance capex is a permanent claim on cash, and mislabelling it is the easiest way to inflate normalised FCF and return on capital simultaneously.

Estimate maintenance capex independently rather than accepting management's split:

- **D&A-anchored:** take current D&A and adjust upward for inflation since the assets were purchased and for unit growth. Crude, but hard to game.
- **Greenwald method:** compute the historical ratio of gross PP&E to sales, multiply by the current year's *increase* in sales to get growth capex, and treat the remainder of total capex as maintenance.
- **Physical cross-check:** if capex was mostly "growth", capacity or output should have risen. Indian filers routinely disclose installed capacity and utilisation; miners disclose tonnage; utilities disclose MW; telcos disclose sites. Spend that rose without capacity rising was not growth capex.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Capex / revenue | Capex ÷ revenue, 5-year average | 1–3% asset-light; 5–15% manufacturing; 20%+ telecom, utilities, miners | Sets the structural ceiling on FCF margin |
| Capex / D&A | 5-year average | ~1.0 sustaining | Below 1 for several years means the asset base is being harvested |
| Maintenance capex / total capex | From the estimate above | A falling share signals genuine expansion | Determines normalised FCF and owner earnings |
| Incremental capital efficiency | Growth capex ÷ incremental revenue (or incremental EBITDA) | Improving | Tests whether expansion earns its cost of capital before it shows up in ROIC |
| CWIP / gross block (India) | Capital work-in-progress ÷ gross block, read with the ageing schedule | Low and turning over | Large static CWIP is capital deployed but not earning — or an impairment in waiting |

**Red flags:** capex far below D&A for years while margins hold (deferred maintenance flattering today's FCF at tomorrow's expense); capex spiking with no capacity or revenue response; reclassification of maintenance as growth to promote an "adjusted FCF"; recurring operating costs capitalised as software, development, content or cloud migration — see §19 and `03-earnings-quality.md`.

---

## 17. SBC and the FCF shareholders actually keep

Stock-based compensation is a genuine economic cost borne by shareholders through dilution, yet it is added back as non-cash and inflates both CFO and FCF. For a growth-tech name it is frequently the difference between an attractive and an unattractive FCF yield.

Compute and report: SBC ÷ revenue; SBC ÷ CFO; SBC ÷ FCF; **FCF less SBC**; annual diluted share-count growth; and buybacks *net* of issuance. The decisive question is whether repurchases genuinely shrink the share count or merely mop up option and RSU issuance. If the count is flat while the company reports large buybacks, that "capital return" is deferred cash compensation and belongs as a deduction from FCF, not as a shareholder distribution.

India: ESOP pools are generally smaller outside IT services and recently listed new-age companies, but read the ESOP note, the discount to fair value at grant, and pool refreshes. For recent Indian tech listings, SBC and the associated share-count growth can be large enough to invert the FCF conclusion entirely.

**Red flags:** SBC a large and rising share of CFO; share count rising despite buybacks; management promoting an adjusted FCF that treats SBC as free; option repricing or accelerated grants after a price fall.

---

## 18. Sources and uses: who funded the growth, were the payouts earned

Build one cumulative five-year table. Sources: cumulative CFO, debt drawn, equity issued, asset sales. Uses: capex, acquisitions, dividends, buybacks, debt repaid, lease principal. Reconcile to the change in net debt and in share count. This single view answers more questions than any ratio in this file.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Self-funding ratio | Cumulative FCF ÷ cumulative (capex + M&A + distributions) | ≥1.0 | Self-funded growth compounds without dilution or balance-sheet risk |
| FCF payout ratio | (Dividends + gross buybacks) ÷ FCF | <70–80% sustained | Sustained above 100% erodes the balance sheet and ends in a cut |
| Cash dividend cover | FCF ÷ dividends paid | >1.5x | An accounting payout ratio can look safe while the dividend is being borrowed |
| Reinvestment rate | (Capex + M&A + ΔWC) ÷ CFO | Only as high as the return earned justifies | Heavy reinvestment is good only when the incremental return exceeds the cost of capital |
| Net financing flow | Debt drawn − repaid + equity issued − buybacks, over 5 years | Net outflow for a mature franchise | A chronic net *inflow* means the business is capital-markets dependent |
| Share count trend | Diluted shares over 7–10 years | Flat or falling | The per-share claim is the thing you actually own |

Growth funded repeatedly by new debt or equity is fragile: it depends on open capital markets and reverses violently when they shut. That distinction — self-funded compounder versus capital-markets-dependent story — separates two businesses with identical reported growth rates. India: check whether QIPs and preferential allotments funded expansion or funded interest, who subscribed (public versus promoter and related parties), and at what discount.

Buyback quality matters too. Repurchases executed at depressed valuations that permanently reduce the count create value; repurchases at peak multiples funded with debt destroy it while flattering EPS. And a high, "safe-looking" dividend yield is usually the market's warning about coverage rather than a gift.

---

## 19. Classification games and off-statement financing

The section boundaries of the cash-flow statement are a favoured manipulation surface precisely because they attract less scrutiny than the P&L. Moving recurring outflows out of operating, or pulling one-off inflows in, makes cash generation look structurally stronger than it is.

Check for:

- **Receivables factoring or securitisation** inflating CFO in the year the programme starts. The step-up is one-time; the run-rate is not. Compare the change in factored balances year over year from the footnote.
- **Reverse factoring** turning a payables outflow into a financing outflow — or worse, staying inside payables and never appearing as debt at all (§10).
- **Capitalised costs** — software development, development-phase R&D (Ind-AS 38 permits capitalisation; US GAAP is stricter), content, cloud implementation — moving cash from operating to investing. Track capitalised spend as a share of total spend, and its trend.
- **Lease classification.** Under IFRS 16 / Ind-AS 116 the lease principal sits in financing, so CFO is structurally higher than under a US GAAP operating lease. Never compare CFO or CFO/EBITDA across the two regimes unadjusted.
- **Interest and dividend classification.** Under Ind-AS/IFRS, interest paid may be presented in operating *or* financing, and dividends received in operating or investing. Most Indian corporates place interest paid in financing, which makes Indian CFO a **pre-interest** number; US GAAP forces interest paid into operating. Comparing an Indian CFO/EBITDA with a US one without normalising flatters the Indian company, sometimes substantially.
- **One-offs dressed as operating cash:** asset-sale proceeds, litigation and insurance settlements, large tax refunds, government incentive receipts. Compute one-offs as a percentage of CFO.
- **Gross versus net capex** presentation, and disposal proceeds netted against capex to flatter FCF.
- **Opaque "other operating" lines** that are large, volatile and unexplained.
- **Year-end window dressing:** payables settled just after year-end, receivables collected just before, inventory shipped to distributors on quarter-end terms. Where quarterly balance-sheet data exists, compare the year-end balance to the average of the four quarter-ends.

---

## 20. Cash taxes versus book taxes

A low cash tax rate can lift current FCF materially — and most of the drivers expire.

Compute the **cash tax rate** = cash taxes paid ÷ pre-tax income, and set it against the effective book rate and the statutory rate. Explain every gap: accelerated depreciation, loss carryforwards, tax credits, jurisdiction mix, holidays and incentives. Then estimate the **sustainable** rate once timing differences reverse and carryforwards are exhausted, and use that rate in any forward FCF or DCF. Investors who capitalise an artificially low cash tax rate overpay by construction.

India specifics: the concessional 22% regime under s.115BAA (and 15% for qualifying new manufacturing under s.115BAB) versus the older rate; MAT credit utilisation and expiry; SEZ and unit-based deductions winding down; area-based incentives. A company still riding MAT credit or an expiring SEZ benefit has a cash-tax step-up coming that no historical ratio will reveal.

**Red flags:** a large unexplained cash-versus-book gap; FCF flattered by carryforwards about to run out; a growing deferred tax liability that will reverse into cash outflows; guidance that projects today's cash tax rate indefinitely.

---

## 21. Full-cycle durability and cash return on capital

Two companies with identical trailing FCF can carry entirely different risk. Assess durability before you capitalise anything.

- Pull CFO and FCF through the **last downturn** for that sector — 2008–09, 2013 (India: taper and current-account stress), 2015–16 (commodities), 2020, plus any industry-specific bust. If the history does not go back that far, say so and treat durability as unproven rather than assuming it.
- Compute **FCF margin volatility** (standard deviation across the cycle) and the trough-to-peak FCF ratio.
- Establish the **recurring share** of cash flow: contracted, subscription or annuity revenue versus transactional and project-based; customer and end-market concentration; commodity linkage. Recurring cash flow deserves a higher multiple because it is more predictable and more self-funding.
- Set a **mid-cycle normalised FCF** and use that in valuation. Capitalising peak-cycle FCF is the most common valuation error in cyclicals, and it is usually compounded by the fact that leverage also looks fine at the peak.

Then close the loop from cash to value creation:

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| CROIC | FCF ÷ invested capital | Above WACC, consistently | Cash generation creates value only if reinvested above its cost |
| CFROI vs WACC | Inflation-adjusted cash return versus cost of capital | Positive spread | The cash analogue of the ROIC–WACC spread in `05-returns-and-dupont.md` |
| Incremental return on reinvested cash | Δ FCF ÷ cumulative reinvestment, lagged 2–3 years | Above WACC | Averages hide a deteriorating margin on new investment |
| Intrinsic growth rate | Reinvestment rate × cash return on capital | Compare to the growth the market is pricing | The compounding arithmetic a DCF is implicitly asserting |

**Red flags:** heavy reinvestment at cash returns below the cost of capital (busy value destruction); declining cash returns on rising invested capital; acquisitions absorbing all the FCF with no improvement in returns; leverage and dividends both calibrated to peak-cycle cash generation.

---

## 22. India versus US: conventions that break comparability

- **Reporting frequency.** Indian listed companies file quarterly *results* but a balance sheet and cash-flow statement only **half-yearly** under SEBI LODR. You cannot compute a quarterly CCC or CFO for an Indian filer the way you can from a 10-Q. State that limitation rather than interpolating silently.
- **Standalone versus consolidated.** Always analyse **consolidated** statements for leverage, cash and contingent liabilities; standalone hides subsidiary debt and guarantees. Where the listed entity is a holdco, examine both and say where the cash sits versus where the debt sits.
- **Units.** ₹1 crore = 10 million; ₹1 lakh = 100,000. Convert once, label every table, and never mix crore and million within one table.
- **Interest inside CFO.** Ind-AS/IFRS optionality versus US GAAP's mandatory operating classification (§19). Normalise before any cross-border CFO comparison.
- **CARO 2020** (India) has no US analogue and is a free forensic read: short-term funds applied to long-term purposes, loans and advances to related parties, wilful-defaulter status, undisclosed income surrendered in tax proceedings, whistle-blower complaints, and the auditor's view on fund diversion.
- **Schedule III ratio and ageing disclosures** (India): current ratio, debt-equity, DSCR, return ratios, inventory and receivable turnover and more must be disclosed with an explanation for any change above 25% year on year — plus ageing schedules for receivables, payables, CWIP and intangibles under development. Read management's own explanation first, then test it.
- **Contingent liabilities** (India) are typically dominated by disputed tax demands and disclosed gross. Do not add them to debt at face value, but do assess litigation stage, precedent and the company's track record.
- **Concall transcripts** (India) are a primary source and frequently the only place working-capital, collection and covenant questions are answered. US equivalents: Item 7 liquidity and capital resources, the earnings call, and EDGAR full-text search across exhibits.
- **Credit information.** India: rating rationales from CRISIL, ICRA, CARE and India Ratings are detailed, free and often more candid than the annual report. US: agency reports are gated, but bond prices, spreads and 8-K covenant events are public.
