# Earnings Quality — Detail: Profit-Quality Metric Definitions

Supplementary definitions for §§6–11 of `03-earnings-quality.md`. The main file carries the thresholds and interpretation; this file carries computation detail and points not repeated there.

## Other income (§6)

| Metric | Computation / note |
|---|---|
| Other income % of PBT | Other income ÷ PBT |
| Recurring vs non-recurring split | From the other-income note; disposal gains do not repeat |
| Treasury income vs core EBIT | Investment income ÷ EBIT; interest on a cash pile is not operating skill |
| Forex % of PBT | Net FX ÷ PBT |

## One-offs (§7)

| Metric | Computation |
|---|---|
| Exceptional items % of PBT | Absolute exceptional item ÷ PBT, per year |
| Cumulative restructuring/impairment | Sum over 5–7 years vs cumulative reported PAT; shows how much "profit" was written back off |
| Adjusted vs statutory PAT gap | (Adjusted PAT − statutory) ÷ statutory |

Catalogue special items and litigation provisions alongside exceptionals, restructuring, impairments, write-offs and disposals. Ind-AS 1 discourages the "extraordinary items" label.

## Tax (§8)

| Metric | Computation / note |
|---|---|
| Statutory-to-effective gap | Rate-reconciliation line items; should be explained and stable — unexplained gaps are the warning |
| Cash tax rate | Taxes paid from the cash flow statement ÷ PBT |
| Remaining incentive life | From the tax note / MD&A; holidays expire on a published date |

A below-statutory rate needs a durable, named reason. India: check whether the company has opted into 115BAA. US: valuation allowances sit on deferred tax assets; uncertain tax positions (FIN 48) are in the footnote.

## Accruals versus cash (§9)

The accrual gap typically widens for several periods before reported numbers break, which is what makes it an early warning. Working-capital mechanics: `04-balance-sheet-and-cashflow.md`. Fraud framing (Beneish-style ratios, channel stuffing): `07-forensic-red-flags.md`.

## Revenue recognition (§10)

Gross-basis reporting can overstate apparent scale by an order of magnitude. Multi-element arrangements: how a bundle of hardware, licence and support is allocated across performance obligations determines how much revenue lands on day one. Channel financing and distributor sell-in are not sell-through.

| Metric | Computation / note |
|---|---|
| DSO | (Receivables ÷ revenue) × 365 |
| Contract assets / unbilled growth | YoY growth vs revenue growth |
| Deferred revenue / contract liabilities | YoY trend vs revenue |
| Returns/rebate provision % | Provision ÷ sales, from the provisions note |

Ind-AS 115 / IFRS 15 / ASC 606 share the five-step model, so disaggregation disclosures are comparable across markets.

## Vendor and customer financing (§11)

Also check unusually long distributor credit and guarantees given, beyond the forms listed in the main file. The pattern is visible in receivable maturities before the P&L. Lender tests in `sectors/nbfc.md` can apply even to an industrial.
