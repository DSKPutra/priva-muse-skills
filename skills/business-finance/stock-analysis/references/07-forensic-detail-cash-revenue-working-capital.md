# Forensic Detail — Cash, Revenue, Working Capital, Capitalisation (§1–§5)

Detail for `references/07-forensic-red-flags.md` §1–§5: the metric tables, classification traps, manipulation mechanisms and India cross-checks. Indicative ranges vary by market, cycle and period; peer and own-history comparison overrides any absolute band.

## §1 Accruals metrics

| Metric | Definition | Indicative healthy range | Why it matters |
|---|---|---|---|
| Cash conversion | CFO ÷ net profit, per year **and cumulative 3–5 years** | Cumulative ≥0.8–1.0 mature; ≥1.0 asset-light | Cash is harder to fabricate; a persistent gap means profit sits in receivables, inventory or capitalised costs |
| Cumulative gap | ΣCFO (5y) − ΣPAT (5y), absolute | Small vs cumulative PAT | One year is noise; five years is structural |
| Sloan accrual (balance-sheet) | ΔNOA ÷ average NOA; NOA = (total assets − cash & investments) − (total liabilities − total debt) | Below ~10%; sustained >15–20% flags | Growth funded by non-cash assets predicts weaker returns, higher restatement risk |
| Sloan accrual (cash-flow) | (PAT − CFO − CFI) ÷ average NOA | As above | Less vulnerable to acquisition/restatement noise |
| FCF conversion | (CFO − capex) ÷ PAT, cumulative 5y | Positive, rising if mature | Capex is where deferred costs surface |
| EBITDA-to-FCF gap | EBITDA − (CFO − capex), % of EBITDA, trend | Stable | Widening = costs migrating P&L → investing |

**Cash-flow-statement integrity.** Tie CFS working-capital movements to year-on-year balance-sheet deltas. Acquisitions, disposals, FX and reclassifications legitimately break the tie, but the bridge should be explainable. Receivables up 40% on the balance sheet with a small CFS outflow means something was securitised, reclassified to "other assets", or acquired — find which.

**Classification traps — resolve before comparing CFO.**
- Ind-AS/IFRS: interest paid may be operating **or** financing; interest/dividends received operating or investing. US GAAP is fixed. Re-derive CFO on a common basis (interest paid in financing, interest received in investing) and state the convention.
- Receivables securitisation/factoring turns borrowing into operating inflow. Add the disclosed factored amount back to receivables for DSO.
- Supply-chain finance / reverse factoring keeps supplier debt in trade payables, flattering CFO and leverage (Carillion, Abengoa). Disclosure is often thin — check the payables note, liquidity discussion, rating commentary.
- "Investments" that are economically operating assets; leases structured so outflows fall below CFO.

**Quarterly integrity.** Sum four quarters vs audited annual revenue/EBITDA/PAT. India: quarters are limited-review, Q4 is a balancing figure (audited year minus 9M), so provisions and true-ups cluster in Q4 — compare Q4 margin, other income and tax rate to the 9M run-rate. US: 10-K vs sum of 10-Qs; read the Q4 adjustment disclosure.

## §2 Proof of cash — tests beyond the interest reconciliation

False-positive caveats on implied yield (Ind-AS 109 fair-value gains, late raises, float, netting, capital-controlled subsidiaries): main §2.

| Test | Compute / read | Why |
|---|---|---|
| Gross cash alongside gross debt | Cost of carry = (avg debt cost − implied cash yield) × overlapping balance | Paying 9% to borrow while earning 4% on an equal pile destroys value for no stated reason — cash is encumbered, absent, or constrained. Management should have a specific answer |
| Restricted / pledged cash | Balance-sheet split, notes, charge registry (India MCA charges; US debt-note security disclosures) | Pledged cash is not shareholder cash; exclude from net debt |
| Where cash is banked | Bank names, jurisdiction in deposits note | Small, obscure, offshore or promoter-linked banks are a severe flag; large groups bank with large banks |
| Repatriability | Subsidiary cash, tax cost of upstreaming, capital controls | Consolidated cash may be legally unavailable to the listed parent |
| Audit evidence | Is cash existence a KAM? Direct bank confirmations? | If the auditor flagged it, so should you |
| Dividend reality | Dividends + buybacks ÷ PAT, 5 years | Cash leaving to shareholders is the hardest proof it existed. A decade of profits, no payout, no deleveraging, repeated capital raises = asserted cash it cannot demonstrate |

## §3 Revenue metrics and mechanisms

Read the revenue policy in full (Ind-AS 115 / IFRS 15 / ASC 606) and the critical-estimates note.

| Metric | Definition | Healthy | Why |
|---|---|---|---|
| DSO | (Receivables ÷ revenue) × 365, 5y trend and vs peers | Flat/falling; level sector-bound | Rising DSO = booked faster than collected; leads channel stuffing and fabricated customers |
| Receivables growth ÷ revenue growth | %, same consolidation basis | ≈1.0 | Persistently >1.3–1.5 = growth bought with credit, or invented |
| Unbilled revenue / contract assets ÷ revenue | 115/606 disaggregation note | Stable; low outside projects | No invoice behind it — the softest revenue |
| ECL allowance ÷ gross receivables | Receivables note | Stable/rising as book grows and ages | Shrinking allowance on an ageing book is under-reserving |
| Receivables >6m / >1y (India) | Schedule III ageing | Small, stable, disputed minimal | Unprovided old receivables are tomorrow's write-off, disclosed today |
| "Other receivables" / "other current assets" ÷ current assets | Balance sheet, notes | Small, stable | Standard hiding place |
| Deferred revenue growth vs revenue growth | % | Similar for subscriptions | Revenue up, deferred down = future consumed today |
| Revenue and gross profit per employee | ÷ headcount, 5y and vs peers | Stable/rising | Hard to fabricate; validates claimed scale |

**Mechanisms by name.**
- **Channel stuffing** — period-end shipments to distributors with generous returns. Tells: Q4/quarter-end spikes beyond seasonality, final-quarter DSO jump, distributor inventory rising, returns/rebate provisions moving oddly.
- **Bill-and-hold** — revenue on unshipped goods; specific disclosure required; if disclosed, quantify.
- **Gross vs net (principal vs agent)** — GMV instead of commission inflates revenue ~10x with no extra profit (marketplaces, travel, energy trading, distribution, payments). Test revenue ÷ gross profit; a net→gross switch manufactures growth and must be restated before any multiple.
- **Percentage-of-completion** (EPC, infra, defence, capital goods, shipbuilding) — revenue follows a cost-to-complete estimate management controls. Watch revisions, unbilled revenue, retention money, claims as receivables, margin recognised early.
- **Round-tripping** — sales to entities funded by the company/promoters. Cross-check related-party note vs customer concentration.
- **Vendor/customer financing** — lending to or guaranteeing customers, long-dated seller notes (telecom equipment, solar, EV, capital goods). Track notes/long-dated receivables and off-balance-sheet guarantees vs revenue growth; clean growth until credit sours.
- **Policy/estimate change** — recognition timing, standalone-selling-price allocation, warranty/returns estimates raising current revenue. Quantify; usually disclosed.

**India cross-checks.** Reported revenue vs GST turnover (GSTR-1/3B where available), e-way bill volumes (goods), DGFT/customs export data (exporters). A persistent accounting-vs-tax gap with no reconciliation is serious — the two filings have opposing incentives. Standalone vs consolidated: revenue only in unlisted/offshore subsidiaries deserves specific scrutiny.

## §4 Working capital and window dressing

| Metric | Definition | Healthy | Why |
|---|---|---|---|
| DIO | (Inventory ÷ COGS) × 365 | Flat vs history; level sector-bound | Rising = weakening demand or costs parked on balance sheet |
| Finished goods ÷ total inventory | Inventory note | Stable | FG rising faster than raw materials = not selling |
| Inventory provision ÷ gross inventory | Inventory note | Stable/rising with age | Under-reserving inflates margin now, write-down later |
| DPO | (Payables ÷ COGS) × 365 | Stable | A spike manufactures one year of CFO |
| Cash conversion cycle | DSO + DIO − DPO | Stable/improving vs peers | Divergence needs a business reason |
| Period-end vs average balances | Quarter-end cash/receivables/payables/borrowings vs intra-period averages | Similar | Period-end-only moves are window dressing, esp. borrowings and cash |
| Implied average debt | Interest expense ÷ average rate vs reported year-end debt | Similar | Interest implying far more debt than year-end = year-end unrepresentative (leverage analogue of §2) |

Patterns: gross margin expanding while DIO expands (costs absorbed into inventory); payables stretching in the year CFO needed help, reversing next; receivables factored days before period end; borrowings repaid last day, redrawn first day.

India CARO inventory-verification and bank-statements-vs-books tests: main §4.

## §5 Capitalisation metrics

| Metric | Definition | Healthy | Why |
|---|---|---|---|
| Capex ÷ depreciation | Cash capex ÷ D&A, 5y average and trend | ≈1.0–1.5 steady; higher only with capacity/revenue growth | Capex far above depreciation without volume growth = spend not producing output, or not capex |
| Implied useful life | Avg gross block ÷ annual depreciation | Stable; in line with peers | Lengthening raises profit permanently, no cash effect, no announcement |
| Capitalised development/software ÷ revenue | Intangibles note | Low, stable; zero for many | IFRS/Ind-AS may capitalise where US GAAP is stricter — policy signal and comparability problem |
| CWIP ÷ gross block + ageing (India) | Schedule III ageing (<1y, 1–2y, 2–3y, >3y), overdue/over-budget projects | Little >2 years; capitalised on schedule | CWIP that never converts hides impairments; ageing table makes it checkable |
| Useful-life / amortisation changes | Policy note YoY | None without operational reason | Cheapest profit raise |
| Intangibles + "other assets" growth vs revenue | Balance sheet vs P&L | In line | Residual dumping ground for deferred costs |

Also: **capitalised borrowing costs** (recompute coverage on total interest *incurred*, not expensed); capitalised customer-acquisition/contract-fulfilment costs (115/606); capitalised labour; **capital advances to suppliers** — in India a recurring route for funds to related parties without appearing as a related-party loan.
