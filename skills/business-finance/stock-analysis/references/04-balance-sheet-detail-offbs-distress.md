# Balance Sheet Detail — Off-Balance-Sheet, Toxic Financing, Goodwill and Distress Signals

Detail for `04-balance-sheet-and-cashflow.md` §§10–13. Open when sweeping notes for quasi-debt, screening dilution instruments, testing tangible book, or corroborating trajectory with scores, ratings and credit markets.

## 10. Off-balance-sheet, contingent and quasi-debt obligations

Everything here is a real economic obligation that can convert into cash and lift true leverage well above the reported figure. Go to the notes; the face of the balance sheet will not tell you.

| Item | Where to find it | What it does to your numbers |
|---|---|---|
| Reverse factoring / supply-chain finance / channel financing | US: ASU 2022-04 supplier-finance disclosure and rollforward. IFRS/Ind-AS: IAS 7 and IFRS 7 amendments; also the payables note and concall Q&A | Reclassify to debt and reverse the CFO benefit. Debt disguised as trade payables has preceded sudden collapses in construction and supply-chain-finance-dependent names |
| Receivables securitisation, factoring or bill discounting **with recourse** | Financial-instruments note; India — contingent-liabilities note | Gross up receivables and debt; the credit risk never left the company |
| Financial guarantees (subsidiaries, JVs, associates, promoter entities) | Contingent-liabilities note; related-party schedule | Add probability-weighted. A guarantee to a weaker group entity is equity risk written for free |
| Written puts over NCI / minority buyout obligations | Financial-instruments note; shareholder agreements | A dated cash obligation with debt-like seniority, usually invisible in the headline leverage ratio |
| Take-or-pay, purchase and capex commitments | Commitments note | Fixed future outflows; treat as quasi-debt in any downside scenario |
| Pension and OPEB deficit; India — gratuity and leave encashment | Employee-benefits note (Ind-AS 19 / ASC 715) | Add the net deficit to debt; test sensitivity to a 1% discount-rate move and check the expected-return assumption is not flattering the funded status |
| Litigation, tax, environmental and warranty exposures | Contingent liabilities; US Item 3 and the loss-contingency note | India — "contingent liabilities not provided for" is often dominated by **disputed tax demands** (GST, excise, service tax, income tax). Assess litigation stage and the company's historical win rate rather than adding the gross number |
| VIEs, SPEs and structured entities | Consolidation note | Ask what was moved off balance sheet, and why |
| India — promoter share pledge | Quarterly shareholding pattern; encumbrance disclosures | Not a company liability, but a forced-selling overhang and a tunnelling motive. Pledge above ~25–50% of the promoter stake, or rising into a falling price, is a serious governance-plus-liquidity flag — see `07-forensic-red-flags.md` |

Present the material items as a sensitivity: reported net debt/EBITDA, then the same ratio with quasi-debt included. Where the two tell different stories, that difference *is* your conclusion.

---

## 11. Toxic and structured financing, chronic dilution

Mostly a small- and micro-cap issue, and it deserves a separate check because it can guarantee a falling share price *regardless of operating performance*.

Look for:

- **Variable- or reset-conversion convertibles** ("death-spiral" notes) where the conversion price floats down with the market price. Falling price produces more shares, which produces more selling, which produces a falling price. The instrument is a machine for transferring value away from existing holders.
- **At-the-market (ATM) equity programmes** used continuously to fund operating losses. Quantify the shares issuable under the live shelf at the current price and at a price 50% lower.
- **PIPEs with warrant coverage**, repriceable warrants, and toggle/PIK notes that defer cash cost into principal.
- **India:** preferential allotments and warrants to promoters or related parties priced near the SEBI floor, repeated QIPs whose proceeds fund interest rather than growth, and convertibles issued to group entities. Build the 7–10 year share-count history: chronic dilution while the narrative is "growth" is the tell.

Compute **potential dilution at a stressed price**, not merely today's diluted count, and restate the thesis per share. A company can triple revenue and still halve the value of your claim.

---

## 12. Goodwill, tangible book and asset productivity

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| (Goodwill + intangibles) / total assets | Balance sheet | Low for organic compounders; high for serial acquirers by construction | Sizes how much of the asset base is a price paid rather than a thing owned |
| Goodwill / equity | Above 100% means negative tangible book | <50% preferred outside roll-ups | A single impairment can erase reported net worth and trip net-worth covenants |
| Tangible book value | Equity − goodwill − intangibles (− revaluation reserves) | Positive | The creditor's view of what actually backs the debt |
| Capex / depreciation | Capex ÷ D&A, 5-year average | ~1.0 sustaining; >1 expanding | Sustained below 1 is harvesting the asset base — borrowing FCF from the future |
| Accumulated depreciation / gross PP&E | Fixed-asset schedule | <60–70% | Asset-age proxy; a near-fully-depreciated base means a replacement cycle is coming |
| Asset turnover and fixed-asset turnover | Revenue ÷ total (or net fixed) assets | Stable or rising vs peers | Links the balance sheet to the earnings that repay creditors; feeds DuPont in `05-returns-and-dupont.md` |

Read the impairment-test assumptions — terminal growth rate, discount rate, disclosed headroom. Optimistic assumptions defer inevitable write-downs. A serial acquirer carrying unimpaired goodwill over underperforming acquired segments is running a deferred loss. Impairments are non-cash, but they are an admission, and more usefully a dated record of capital-allocation quality. India: watch **CWIP** and "intangible assets under development" sitting unmoved for years in the Schedule III ageing table — a project that never gets commissioned is an impairment waiting to be taken.

---

## 13. Direction of travel, distress scores and credit-market signals

Trajectory usually matters more than level. Plot five years of adjusted net debt/EBITDA, D/E and interest cover on one view, then *attribute* the change: organic paydown, EBITDA recovery, debt-funded buybacks, debt-funded M&A, working-capital release, or asset sales. Deleveraging by selling the best assets is not deleveraging.

Corroborate with composites and with markets:

- **Altman Z-score** (below ~1.8 is the distress zone for manufacturers; use the Z" variant for non-manufacturers and emerging markets; undefined for financials), **Piotroski F-score** (0–9 fundamental momentum), **Beneish M-score** (manipulation likelihood). These are triage that directs attention, never verdicts — say so when you report them.
- **Credit ratings and outlook** — investment grade vs high yield, negative watch, and especially the crossover to junk, which forces index selling. India: CRISIL, ICRA, CARE and India Ratings rationales are detailed, free, and frequently more candid than the annual report.
- **Bond prices vs par, yield-to-maturity vs the sovereign curve, CDS spreads.** Credit markets aggregate professional lenders' real-time judgement and routinely anticipate equity trouble by quarters. When the bonds trade at distressed levels while the equity is priced for growth, one of the two markets is wrong, and it is rarely the bond market.
- **India-specific stress tells:** rating moved to "Issuer Not Cooperating", disclosure of payment default to the exchanges, insolvency petitions filed at the NCLT by operational creditors, auditor or CFO resignation coinciding with a funding squeeze, and a rising promoter pledge into a falling price.
