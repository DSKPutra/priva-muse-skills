# Accounting Standards, Comparability and Data Integrity

Use when tabling 2+ companies, or charting one across a standard/currency/year-end/share-count change. Both sides rarely mean the same thing — framework, leases, gross-vs-net revenue, classification, consolidation, calendar and currency move ratios more than the business quality being detected. Establish comparability or state non-comparability and its size: uncorrected comps rank accounting policy, not businesses.

**Ranges indicative only**; peer median/own history override bands. Fix the 2–3 live differences (§2), not full GAAP conversion (unachievable publicly; adds error). Tables/formulas: detail files at end.

## 1. Comparability gate — record the framework first

Basis-of-preparation note + audit report, exact framework per company: IFRS (IASB); EU-endorsed IFRS (lag/carve-outs); US GAAP (LIFO, R&D expensed, ASC 842 dual-model); **Ind-AS** (listed India — IFRS-converged **with carve-outs**, third dialect); Indian GAAP (pre-transition — hard break); J-GAAP/PRC/local (goodwill amortisation, consolidation). 20-F may be IFRS with **no** US GAAP reconciliation — US listing ≠ US GAAP. India publishes **standalone and consolidated**; use consolidated unless analysing parent, never splice. Ind-AS carve-outs: bargain-purchase gains to capital reserve via OCI; investment property **cost only**; adoption option to keep capitalising FX differences on long-term monetary items; FX convertibles possibly equity vs IFRS derivative liability. No framework column ⇒ rankings partly rank policy.

## 2. Break-list — differences that move ratios

| Difference | IFRS/Ind-AS | US GAAP | Corrupts |
|---|---|---|---|
| Operating leases | On BS; D&A + interest | Dual model; one operating cost | EBITDA, EBIT, debt, EV/EBITDA, ROCE, cover |
| Inventory | LIFO prohibited | LIFO permitted | Gross margin, days, turnover, ROCE, cash tax |
| Development costs | Capitalised if IAS 38 met | Mostly expensed | EBIT, EBITDA, CFO, capex, FCF, invested capital |
| Impairment reversal | Permitted (not goodwill) | Prohibited | Asset base, depreciation, later earnings |
| PPE revaluation | Permitted | Cost only | Equity, D&A, ROE, ROCE, P/B |
| DB pensions | Net interest; remeasurements to OCI | Expected asset return in P&L | Margins, EPS |
| Interest/dividends in CF | Policy choice of section | Largely fixed | CFO, FCF, FCF yield |
| Goodwill | Impairment-only | Impairment-only public; amortisation alt. elsewhere | EBIT, ROCE, book value |
| Bargain purchase | **Ind-AS:** capital reserve; IFRS P&L | P&L | PAT in deal years |
| Investment property | IAS 40 fair value (**Ind-AS cost only**) | Cost | RE earnings, book, P/B |

## 3. Inventory — LIFO vs FIFO

US filers: read **LIFO reserve** (FIFO−LIFO) and any **liquidation** disclosure; restate to FIFO vs IFRS/Ind-AS peers — inventory +reserve; equity +reserve×(1−tax); COGS −increase in reserve; DTL +reserve×tax; net debt unchanged. In inflation LIFO charges newer costs: lower gross margin, smaller inventory, lower cash tax — looks less profitable *and* more capital-efficient; margin/turnover/days/ROCE meaningless unadjusted. Liquidation (old cheap layers sold) = non-repeatable margin gain, strip (§19). India: LIFO prohibited (Ind-AS 2); check FIFO vs weighted average, overhead absorption at abnormal capacity, NRV basis.

## 4. Development capitalisation vs expensing

Pull capitalised additions, their amortisation, assets under development, total R&D. **Capitalisation rate** (capitalised÷total R&D: low, *stable* — rising buys margin); **capitalised÷EBIT** (material >~10%); **amortisation÷additions** (→1.0 steady state; persistently <1 inflates balance, write-off risk). Comparable baseline: **expense everything, every peer** — EBIT/EBITDA −additions, +related amortisation, CFO −additions (they sit in investing), intangible out of invested capital; state it. Capitalisation inflates EBIT, EBITDA, CFO *and* invested capital — biggest gap in pharma/software/autos/engineering; classic lever (capitalise bad years, kitchen-sink write-off).

## 5. Leases — IFRS 16/Ind-AS 116 vs ASC 842

Extract: ROU asset, lease liability (current+non-current), ROU depreciation, lease interest, maturities + discount rate. IFRS 16/Ind-AS 116 and ASC 842 finance: rent → depreciation+interest, **EBITDA/CFO inflated** (principal in financing). ASC 842 operating: **single straight-line operating cost**, cash all operating — no EBITDA/CFO effect. All put ROU+liability on BS; screeners usually exclude lease liabilities from "total debt". Lease-heavy retail/airlines/towers/hotels/QSR/hospitals/3PL: EBITDA moves tens of percent, debt multiples of pre-lease net debt — unadjusted screens rank IFRS lessee cheap on rent placement. Discount rate (management IBR) vs marginal cost/peers: well below bond curve inflates ROU/liability, soft red flag.

## 6. Lease-neutral EBITDA, lease-inclusive debt

Compute **both**, pick one, apply to all, state which; never mix. **A — cash rent** (operating/margin-trend): IFRS/Ind-AS EBITDA(A)=reported−cash lease payments; US operating=reported; net debt/capital employed exclude lease liabilities/ROU. **B — all leases debt** (leverage/EV): EBITDA(B) pre-lease (add back US rent); net debt(B)=net debt+lease liability (reported ASC 842, else PV maturities at marginal rate; 8× rent last resort); capital/EV include ROU/liabilities. B for EV/EBITDA, cover (÷interest+lease interest), ROCE; leverage B with A alongside (a turn = a notch); A for adoption-year margin trend.

## 7. Revenue — gross vs net

Revenue note (IFRS 15/ASC 606/Ind-AS 115): gross value or commission? Triangulate take rate×GMV; revenue/employee, receivable days, margin vs model. High-risk: marketplaces, travel, ticketing, distributors, telecom bundles, ad-tech resellers, EPC pass-through, CDMO customer materials, traders. Identical marketplaces differ 10× in revenue; P/S, growth, margin collapse gross-vs-net; **presentation change** manufactures growth. Search "principal versus agent", "gross versus net". **India:** GST (Jul 2017)+Ind-AS 115 removed excise — revenue fell high-single/low-double digits, margins rose, no economic change; flag FY2017–18 series, no unrestated CAGR.

## 8. Percentage-of-completion, contract assets

Construction/EPC/defence/capital goods/shipbuilding/long-cycle software: revenue is an estimate. **Unbilled (contract assets)÷revenue** stable — rising trend = revenue ahead of agreement to pay, optimistic cost-to-complete, write-backs coming. **Contract liabilities÷revenue** high/rising healthy if advance-funded; fall may precede order drought. **(Receivables+unbilled) days** = honest working capital. **Cost-to-complete revisions÷segment EBIT** small, two-sided; recurring favourable = smoothing. Read progress method (cost-to-cost vs milestone), variable-consideration constraint, onerous provisions, order-book conversion. Not comparable with delivery/milestone peers. **India:** developers POC→completed-contract on Ind-AS 115; series discontinuous, lumpy.

## 9. Cost classification

**Gross margin among least comparable metrics**: depreciation/freight/warehousing/labour in COGS vs SG&A shifts it many points between identical peers. **By nature** (materials/employee/other — IFRS/Schedule III) vs **by function** (COGS/SG&A/R&D — US), not convertible mechanically. Locate depreciation, freight, R&D, SBC, warranty, warehousing, royalty. Rebuild at **EBITDA/EBIT**; gross margin only identically defined, inclusions stated. Interrogate "other income" (treasury/scrap/incentives/forex vs operating — Indian filers park operating items there). **India:** no gross-profit line — construct operations revenue −(materials+stock-in-trade+inventory change) identically. "OPM"=**EBITDA margin ex other income**; US operating margin=EBIT. PLI/subsidies: operating revenue vs cost credit across peers. `03-earnings-quality.md` §1, §3.

## 10. Consolidation, minorities, associates

Sub/JV: full, equity-accounted, or proportionate (older/JV-heavy)? PAT attributable vs total; minority share; structured entities, ESOP trusts, SPVs, off-BS JVs. 60%-owned sub: **100%** revenue/EBITDA, **60%** earnings — EV not grossed up ⇒ artificially cheap EV/EBITDA (Indian infra/hospitals/cement/towers; Korean/Japanese groups); equity-accounted twin ~no revenue. EV bridge identical: minorities at market/implied multiple, not book (say which); subtract associates **only if** earnings excluded from EBITDA, never both; holdco dominance ⇒ SOTP (`13-situations.md`); mid-year scope change breaks growth/margin till anniversary.

## 11. Goodwill, PPA, acquired-intangible amortisation

Amortised (some local GAAPs, US private alternative) or impairment-only (IFRS/Ind-AS/US public)? Recent deals: **PPA** split goodwill vs amortisable intangibles (relationships/brands/technology) + lives; PPA amortisation÷EBIT; ROIC ±goodwill. Unadjusted EBIT penalises acquirers (drag + goodwill-inflated capital); adding back all amortisation flatters them — relationships decay. Report **both ways**; add-back justifiable only if maintenance spend already in opex. Red flags: allocation overwhelmingly goodwill, lives ≫ peers, never impaired through downturn, single CGU sheltering failed acquisition. `07-forensic-red-flags.md`.

## 12. Restatements and re-presentation

Prior report beside current, **comparatives line by line** — any difference is restatement/reclassification/re-presentation, announced or not. Search "restated", "reclassified", "prior period error", "Ind-AS 8"/"IAS 8"; US **Item 4.02 8-K**; India revised results, qualifications, NFRA/SEBI. **Error/non-reliance** = governance event, predicts more surprises, hard flag; **policy change** sceptical if profit-raising; **discontinued-ops** benign, rebases history; **measurement-period** mechanical. Providers splice originally-reported old years to restated recent — CAGR across seam nonsense; rebuild from filings.

## 13. Transition method, adoption-year break

Each new standard in window (IFRS 16/Ind-AS 116, 15/115, 9/109, ASC 842/606/326 CECL, IFRS 17): **full retrospective** (comparatives restated, continuous) vs **modified retrospective** (not restated, plug to opening retained earnings — hard break; growth/margin/leverage across it meaningless). Mark transition years on charts/tables. India: **I-GAAP→Ind-AS** FY2017/18 phased; **GST/excise FY2018** (§7); **Ind-AS 115 real estate** (§8); **Ind-AS 116 FY2020** EBITDA/debt step-up; **§115BAA FY2020** rate step-down + one-off deferred-tax remeasurement (§17). US/global: ASC 606 2018–19, ASC 842 2019, CECL 2020–23, IFRS 17 insurers 2023 (series broken; do not chart through).

## 14. Fiscal misalignment, TTM

**India/Japan 31 Mar**; US retail **52/53-week** late Jan; Australia 30 Jun; most 31 Dec. Differ **>1 quarter**: rebuild **TTM**, same window, stated ("TTM to 30 June 2026"). **Label collision:** Indian FY25 ended Mar 2025 vs US FY2025 calendar (9–12m offset). Strip **53rd week** (~2% retail); flag **stub** years. India quarters limited-reviewed, **Q4 balancing figure** — true-ups cluster there (`03-earnings-quality.md`). One quarter = opposite sides of commodity/rate shocks.

## 15. Currency

Presentation vs functional (major subs), translation (BS closing, P&L average, diff. to OCI/CTA), hyperinflation IAS 29/Ind-AS 29, **presentation-currency change** (rebases history). Convert: P&L/CF **average rate**, BS **closing rate**, never today's spot on history (kills growth series); currency-on-currency ratios (margins, turnover, leverage, ROCE) need **no** conversion — only absolute size/EV/per-share. **India:** ₹ crore=10m, lakh=0.1m; unit confusion commonest cross-market error — standardise at extraction, label column. CTA balance = translation exposure; P&L FX line = transaction exposure, often FX debt — financing, normalise out (§19).

## 16. Constant-currency, organic growth

Bridge reported→organic: **FX · acquisitions · divestments · scope/accounting · extra week**; rebuild from disclosures if undisclosed. Verify: acquisitions excluded full **12-month anniversary** not stub; divestments out of **base year** too; constant currency = prior-year average rates on current local results, not closing; definition unchanged (it changes, flatteringly). "Organic" unaudited, company-defined — without bridge, execution vs FX tailwind vs debt-funded bolt-ons indistinguishable, and they deserve different multiples.

## 17. Tax — ETR, deferred tax, regimes

Reconcile ETR to statutory (tax note, 5y): holidays, mix, unrecognised DTAs, settlements, remeasurements; derive **sustainable rate**. Persistent gap needs named, dated cause (holidays expire). **Cash tax÷PBT** vs P&L tax gap → capitalisation/accelerated depreciation/aggressive positions. DTA on losses = non-cash profit (US valuation allowance vs IFRS probability model). Rate-change remeasurement one-off, strip both ways. Cross-border net margin/ROE/P/E dominated by regime — compare **EBIT/EBITDA** or normalise all. IFRS/Ind-AS deferred tax non-current; IFRS no valuation allowance. **India:** §115BAA FY2020 step-down **plus** one-off deferred-tax/MAT remeasurement — separate; SEZ holiday expiry ⇒ rising rate trailing P/E hides.

## 18. Non-GAAP adjustment quality

Reconcile every "adjusted" to statutory; add-backs by type/year. **Adjusted−reported PAT ÷ reported PAT** small/non-recurring (persistent = governance signal); **cumulative add-backs÷cumulative profit** 5–10y well under a fifth; **recurrence** per "one-off" 1, occasionally 2 (restructuring 5 straight years = opex); **SBC÷revenue, ÷EBITDA** vs sector. Never add back SBC (real labour cost; with buybacks hides dilution); recurring restructuring = operating; PPA amortisation both ways (§11); litigation recurring if structurally litigious. **India:** Schedule III **exceptional items** line, no US analogue — read note yearly, count frequency; deck "adjusted EBITDA" often reconciles to nothing audited — rebuild from statutory.

## 19. Symmetric normalisation, cycle

Remove with **identical rigour both directions** — gains: asset/stake sales, insurance, favourable tax settlements, provision write-backs, bargain purchases, fair-value gains, LIFO liquidation; losses: impairments, restructuring, litigation, FX-on-debt, interruption, penalties. Cyclicals (commodities, autos, shipping, chemicals, cement, lenders): **mid-cycle margins, full cycle**, not trailing year. Stripping losses, keeping gains inflates "normalised P/E" into marketing. **Document each adjustment, note reference** — undocumented cannot be audited later.

## 20. Share count, per-share integrity

**Diluted weighted-average shares from EPS note**, not feed outstanding. Adjust history: splits, bonuses, consolidations, rights via **TERP factor** (rights = part raise, part bonus; ignoring fakes per-share drop). Options/RSUs/warrants/convertibles (anti-dilution, resets). Capitalise **all classes** — dual-class, India DVR, equity-like prefs, unlisted; providers capitalising only primary line understate EV, fake low P/E (commonest cause; India/Brazil/Korea/Europe). ESOP-trust/treasury netting conventions differ. **India:** confirm vs exchange shareholding pattern; promoter preferential warrants convert pre-set price, known schedule.

## 21. Provider definitions, error patterns

Read definitions pre-screen: "**debt**" incl. leases/prefs/acceptances/perpetuals? "**EBITDA**" filing or vendor model, incl. other income? "**EPS**" basic/diluted, reported/adjusted, continuing/total? Multiple trailing/forward (contributors?)/last FY? **Consolidated/standalone**? Currency/unit tags? **Hand-verify top/bottom three hits vs filings** — highest-yield 20 minutes. Errors cluster at extremes (misparsed exceptional items, missing TTM quarter, stale shares, mis-tagged currency, spliced standalone): outliers disproportionately artefacts. `01-data-sourcing.md`; EDGAR, BSE/NSE, annual report, MCA.

## 22. Cash-flow integrity check

**Cumulative CFO÷cumulative PAT** 5–10y ~≥1.0 most non-financials (persistent divergence = most reliable revenue/capitalisation flag); **CFO−capex vs reported FCF** ties exactly or find exclusion; **cumulative FCF vs profit** over cycle; classification unified. Trap: IFRS/Ind-AS interest paid operating **or** financing, dividends received operating **or** investing; US GAAP interest operating — levered IFRS CFO/FCF exceed identical US peer by whole interest bill. Restate all one way, state it. Watch reverse factoring (borrowing as payables; disclosure required — absence informative), securitisation, capitalised interest, capex reclassification. `04-balance-sheet-and-cashflow.md`, `07-forensic-red-flags.md`.

## 23. Sector gate

Confirm metrics defined for industry (`references/sectors/_index.md`). **Banks/NBFCs:** ECL (IFRS 9/Ind-AS 109) vs CECL vs incurred-loss, IRAC — EBITDA/EV meaningless; NII, NIM, coverage, GNPA/NNPA, capital. **Insurers:** IFRS 17 vs embedded value, Ind-AS 104-era — broken series; VNB, EV, combined ratio. **RE/REITs:** IAS 40 fair-value in IFRS P&L (**Ind-AS cost only**) — profit may be unrealised; NAV, FFO/AFFO. **Utilities:** regulatory deferrals. **E&P:** successful-efforts vs full-cost. **Miners:** stripping, reserve depreciation, rehabilitation. **Shipping/airlines:** leases/residuals/lives dominate (§§5–6). **Audit precondition:** resignation, small-firm sub-audit, going-concern, adverse ICFR, recurring revenue KAM ⇒ inputs unreliable; handle first (`08-governance.md`, `15-document-diligence.md`).

## 24. Comparability worksheet — must produce

One row/company in report — stops silent column-sorts reintroducing single-metric ranking. Columns: framework (ADR recon?); year-end/period; currency/unit, avg/closing; consolidated/standalone, minority share; lease A/B in net debt?; gross/net + take rate; LIFO→FIFO reserve; R&D rate/adjustment; normalisations + refs + sign; breaks; source + hand-verified fields. Peers **excluded** + why (`10-peer-set.md`). Report sentence: *"Peers compared on [lease], [currency], [period], [adjustments] applied identically; residual non-comparability [X]."* Cannot write it ⇒ not ready.

## Checklist

- [ ] Framework exact; carve-outs; ADR recon; India consolidated. Audit + sector gate first; 2–3 live differences fixed.
- [ ] LIFO→FIFO; R&D rate + full-expensing baseline all peers.
- [ ] Lease five items pulled; convention A/B all peers, stated; B: leases in EV, ROU in capital.
- [ ] Gross/net confirmed, take rate reconciled; India FY2018 excise step flagged pre-CAGR; POC unbilled/days tracked.
- [ ] Margins at EBITDA/EBIT; minority/EV/associates consistent; PPA, ROIC ±goodwill.
- [ ] Comparatives line-by-line, restatements classified; transitions marked; India breaks flagged.
- [ ] TTM aligned (>1Q), 53rd week/stubs stripped; avg/closing FX, units standardised; organic bridge rebuilt.
- [ ] ETR vs statutory/cash tax, sustainable rate; adjusted reconciled, recurrence counted, SBC never added back.
- [ ] Normalisation symmetric, note-referenced, mid-cycle cyclicals; diluted WA shares, TERP, all classes.
- [ ] Provider definitions; top/bottom three verified; CFO÷PAT; CF classification unified; reverse factoring.
- [ ] Worksheet + excluded peers + one-sentence statement produced.

## Detail Files

Open with `muse.read` when that difference is live:

- `references/14-accounting-detail-frameworks-leases.md` — §§1–6 full: framework/carve-out and break-list tables, LIFO formulas, capitalisation metrics, lease conventions.
- `references/14-accounting-detail-revenue-consolidation.md` — §§7–11 full: gross/net, POC metrics, classification, consolidation/EV, goodwill/PPA.
- `references/14-accounting-detail-restatements-currency-tax.md` — §§12–17 full: restatements, transitions/India breaks, TTM, currency, organic bridge, tax.
- `references/14-accounting-detail-nongaap-data-integrity.md` — §§18–24 full + unabridged checklist: non-GAAP, normalisation, shares, provider fields, cash-flow integrity, sector gate, worksheet.
