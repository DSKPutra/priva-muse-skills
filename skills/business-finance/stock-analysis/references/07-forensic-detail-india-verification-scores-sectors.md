# Forensic Detail — India Disclosures, Independent Verification, Scores, Sectors (§12–§15)

Detail for `references/07-forensic-red-flags.md` §12–§15.

## §12 India: mandatory disclosures that do forensic work

Read before ratio work on an Indian issuer (summary in main §12).

| Disclosure | What it tells you |
|---|---|
| Ageing: receivables, payables, CWIP, intangibles under development | How old, disputed, overdue — working-capital story vs write-off queue |
| Loans/advances to promoters, directors, KMPs, related parties repayable on demand or without terms | Tunnelling route, quantified and named |
| Borrowings against current assets: quarterly bank returns agree with books? | Auditor-attested receivables/inventory vs what lenders were told |
| Wilful-defaulter declaration; repayment defaults | Credit distress already adjudicated |
| Relationship with struck-off companies | Balances with entities that legally no longer exist — shell tell |
| Title deeds not in company's name | Balance-sheet assets the company may not own |
| Revaluation of PP&E/intangibles; registered valuer? | Equity created by revaluation is not equity earned |
| Borrowed funds / share premium: ultimate beneficiaries and intermediaries | Targets round-tripping and diversion directly |
| Undisclosed income surrendered in tax assessments | Admitted to the tax authority, not to you |
| Layers-of-companies compliance; pending charge satisfactions | Structural opacity, measured |
| Schedule III ratios with explanation for change >25% | Management explaining its own deterioration in writing — often the weakest paragraphs in the report |
| CARO: cash losses current+preceding year; material uncertainty meeting liabilities within a year; outgoing-auditor issues; whistleblower complaints; fraud s.143(12) | Severe, auditor-attested, no computation needed |

US analogue (thinner): Item 9A internal controls, Item 3 legal proceedings, Exhibit 21 subsidiaries, Schedule II valuation/qualifying accounts (reserve additions/releases), 8-K Items 4.01/4.02, SEC comment-letter correspondence on EDGAR.

## §13 Independent verification — sources

| Claim | Independent source |
|---|---|
| Plants, stores, mines, hotels, data centres, warehouses exist and operate | Satellite/street imagery, building permits, environmental clearances, power/utility consumption, local news, site visits |
| Named top customers exist, buy at stated volumes | Customers' own filings (major suppliers/purchases), trade press, distributor/channel contact |
| Goods actually moved | Customs/shipping records, bills of lading, port/freight data; India DGFT export data, e-way bills |
| Subsidiary results match consolidation | India MCA/ROC subsidiary filings (AOC-4); UK Companies House, EU registries — frequently contradict group presentation |
| Auditor, bankers, key suppliers are real and capable at this scale | Firm registries, PCAOB/NFRA records, headcount, office footprint |
| Headcount and scale | LinkedIn trend, job postings, employee reviews/attrition; India EPFO monthly payroll additions, annual-report/BRSR employee disclosure |

**Alternative data:** web traffic, app downloads, app-store/marketplace review volumes, card/transaction panels, hiring velocity, freight volumes. The test is **divergence, not level** — reported growth accelerating while every external proxy flattens precedes disclosure. This is the short-seller's actual edge; a filings-only checklist detects only what the company chose to disclose.

**Scuttlebutt:** use the product; app-store/G2/Amazon/industry-forum reviews; talk to customers, distributors, suppliers, ex-employees where feasible and permissible. Ground level often leads statements by quarters.

Lacking access to satellite, expert-network or customs data is a data gap, not an absence of risk — say so (main §13).

**Information-integrity screen:** where did the idea come from? Paid promotion / pump-and-dump patterns — unsolicited tips, thin microcaps, reverse mergers, shell-to-operating transitions, newsletter/social promotion. Identify the recommender's incentives; verify against the audited filing, not a deck or forum post.

## §14 Composite scores and statistical tests

| Model | Threshold | Limits |
|---|---|---|
| Beneish M-Score — 8 ratios (DSRI, gross margin, asset quality, sales growth, depreciation, SG&A, leverage, total accruals) | Above −1.78 flags | US manufacturers; false positives for fast growers/acquirers; **undefined for banks, NBFCs, insurers, REITs**. Six of eight inputs are tests already run individually — aggregation, not new information |
| Dechow F-Score | Above 1.0 above-normal risk | Same caveats; needs years of clean, restatement-free data |
| Montier C-Score — 6 binary flags | Score /6 | Blunt; quick triage only |
| Altman Z-Score | >2.99 safe, <1.81 distress (manufacturing); Z″ for non-manufacturers/EM | Distress, not fraud; **meaningless for financials**; market-cap input moves with price |
| Piotroski F-Score | 8–9 strong, 0–2 weak | Quality screen, not fraud test |
| Benford's Law | First-digit deviation | Weak on dozens of statement line items; only large transaction-level data. Never present on annual-report figures as evidence |

An M-Score quoted without "undefined for this sector" is fabrication dressed as rigour.

## §15 Sector translation

Consult `references/sectors/`; substitute the right tests.

- **Banks/NBFCs.** DSO/DIO/DPO/CCC/accrual ratio meaningless; CFO negative for a healthy growing lender. Vector is **credit-loss recognition**: GNPA/NNPA, provision coverage, restructured and SMA-1/SMA-2 books, evergreening, write-offs and "advances under collection" flattering GNPA, stressed-loan sales to ARCs against security receipts, interest accrued not received, interest capitalised into restructured loans, rapid growth in one unseasoned product. India: RBI divergence disclosure (regulator's NPAs/provisions above the bank's) checked every year.
- **Insurers.** Reserve adequacy: development triangles (prior-year releases propping current earnings), life assumption changes (discount, lapse, mortality, expense), embedded-value movement composition. Margins/cash conversion do not apply.
- **REITs/InvITs/developers.** Depreciation makes accounting profit near-meaningless; FFO/AFFO and NAV. Fair-value gains through P&L (non-cash profit), capitalised interest, developer revenue timing.
- **Miners, oil & gas.** Depletion, reserve estimates, exploration capitalisation (successful-efforts vs full-cost). Reserve revisions move asset and depletion together. Judge mid-cycle.
- **Utilities/regulated infra.** Regulatory assets/deferrals can hold years of costs; check recovery mechanism and regulator's actual orders, not management expectation.
- **Project businesses (EPC, infra, defence, shipbuilding).** Percentage-of-completion, unbilled revenue, retention, claims as receivables *are* the earnings-quality question.
- **Early-stage/platform.** Statutory statements may say little; bespoke KPIs (§7) are the primary analysis.
