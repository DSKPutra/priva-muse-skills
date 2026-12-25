# Balance Sheet Detail — Working Capital, Receivables and Inventory

Detail for `04-balance-sheet-and-cashflow.md` §§8–9. Open when computing DSO/DIO/DPO/CCC or testing receivable and inventory quality.

## 8. Working capital and the cash conversion cycle

Working capital is usually the single largest reason profit and cash diverge, and the cheapest place to detect deterioration early.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| DSO | Trade receivables ÷ revenue × 365, on average balances | Sector-bound: FMCG 10–30d, IT services 60–80d, EPC and infra 120d+ | Rising DSO is the earliest sign of channel stuffing, weakening customers or aggressive recognition |
| DIO | Inventory ÷ COGS × 365 | Sector-bound; developers, distillers and jewellery run in years by design | Inventory built ahead of demand precedes write-downs |
| DPO | Trade payables ÷ COGS × 365 | Stable is good; sharply rising is not | Rising DPO flatters CFO by borrowing from suppliers |
| Cash conversion cycle | DSO + DIO − DPO | Negative is a genuine advantage (retail, marketplaces, subscriptions) | How many days of sales must be funded before cash comes back |
| ΔWorking capital / ΔRevenue | Change in net working capital ÷ change in revenue | <15–20% for a capital-light grower | Tells you whether growth consumes or releases cash |
| Working capital / sales | Net working capital ÷ revenue | Flat or falling | The scaling law of the business model |

**Method discipline.** Use average balances, not year-end snapshots, and correct for seasonality — a March-year-end Indian manufacturer and a December-year-end US peer are not measured at the same point in their cycle. Put peers on the same revenue basis (gross vs net of indirect taxes) before comparing days.

**Distinguish a real improvement from a financed one.** A CCC that improves because DPO jumped is supplier financing. A CCC that improves because receivables were factored or securitised is a balance-sheet transaction, not an operating gain. Both reverse, and both strain the counterparty who is funding them. India: Schedule III now mandates **ageing schedules for trade receivables and trade payables** (and for CWIP and intangibles under development) — read them, because a growing over-6-month or over-3-year receivable bucket contradicts a clean-looking headline DSO.

---

## 9. Receivables and inventory quality

These two assets carry the balance sheet's most optimistic estimates, and they inflate the current and quick ratios while doing it.

Checks that change conclusions:

- **Receivables growth vs revenue growth** over 8–12 quarters. Persistent divergence means sales are being recognised faster than they are collected. Cross-reference §14 and `07-forensic-red-flags.md`.
- **Allowance for doubtful accounts ÷ gross receivables, and its trend.** A shrinking allowance into a weakening economy is a quiet earnings source. India: read the Ind-AS 109 expected-credit-loss provision matrix against the ageing buckets. US: the CECL disclosure and the valuation-allowance rollforward.
- **Concentration.** A large receivable from one customer, one government body or a related party is a different asset from a diversified book. In Indian EPC, defence and infrastructure, dues from government and PSU customers are often collectible but with multi-year timing — model the *timing*, not just the loss.
- **Related-party and subsidiary receivables that keep growing and never settle.** A classic tunnelling route; treat a rising, unexplained related-party advance as capital leaving the company.
- **Quarter-end receivable spikes** that reverse in the following quarter — pull-forward of sales into the reporting period.
- **Inventory mix and reserves:** finished goods building faster than sales means sell-through is failing rather than purchasing being early; check the obsolescence-reserve trend and write-down history. For US filers, the LIFO reserve understates carrying value and raises cost of sales relative to FIFO peers — adjust before comparing.
- **Vendor and customer financing.** If the company lends to, guarantees the debt of, or grants unusually long credit to its own customers or distributors to enable purchases, reported growth is partly manufactured credit risk. Track notes receivable, long-dated receivables and customer guarantees against revenue growth. Historically this pattern has ended violently in telecom equipment, solar and EV supply chains — it reads as clean organic growth right up until the receivables sour.
