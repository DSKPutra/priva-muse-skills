# Income Statement Analysis and Earnings Quality

Use this at Stage 4 to establish whether reported profit is real, repeatable, and earned by the operating business. Management has most discretion here; take profit apart into what recurs, what is cash, and what is a loan from next year. Returns, valuation and scoring inherit every error missed here. Indicative ranges vary by market, cycle and period; own history and the peer median override any absolute band.

## 1. The OPM trap

**Margin level is sector-bound; trend and its reason carry the information.** A 4% distributor turning capital 10x may earn 40% on capital; a 30% software firm may earn less. Margin feeds return on capital (`05-returns-and-dupont.md`), never a standalone score — an OPM screen lists industries.

Use margin only for: pricing power (own GM through an input-cost cycle — stable/expanding through a raw-material spike is a moat footprint); position (vs sector median over 5–10 years — converging = eroding, diverging = compounding); management quality (GM vs OPM trend, §3); structural vs cyclical (vs utilisation, spreads, currency — extrapolating peak margin is the commonest cyclical valuation error).

Vocabulary traps:

- **India:** "OPM" is almost always **EBITDA margin**, excluding other income. US "operating margin" is **EBIT margin**, after depreciation. Always state which you mean; mixing them errs by several hundred basis points.
- **India:** Schedule III has **no gross profit line**. Construct it: revenue from operations − (materials consumed + purchases of stock-in-trade + inventory change in FG/WIP/stock-in-trade). Decide explicitly on power & fuel, freight and direct labour, and apply the identical definition to every peer.
- **Both:** Ind-AS 116 / IFRS 16 moved lease rent into depreciation and interest, inflating EBITDA margin with no economic change (retail, airlines, hotels, QSR most). Never compare pre/post-adoption or IFRS vs US GAAP operating-lease EBITDA unadjusted. See `14-accounting-comparability.md`.

## 2. Revenue growth decomposition

Decompose growth into organic volume · price/realisation · mix · currency · acquisitions/divestitures. Sources: MD&A / Item 7, revenue bridge, constant-currency and unit disclosures (tonnes, units, subscribers, room-nights, headcount, same-store). In India the concall transcript is often the only volume-vs-realisation split.

Checks: revenue CAGR (3/5/10y) above nominal GDP + sector inflation; organic (reported − acquired − FX) the majority; volume positive over a cycle; same-store positive, above inflation; book-to-bill >1.0x, backlog coverage stable/rising (EPC, capital goods, IT, defence).

Volume-led growth is demand; price-led growth in an inflation spike is a loan from the next deflation; roll-up growth can hide a shrinking organic business — test an M&A pause (`07-forensic-red-flags.md`). Red flags: price-only growth with falling volumes, growth vanishing ex-acquisitions, serial M&A masking deceleration, years below inflation, one contract/customer carrying growth, quarter-end surges.

**India:** Q4 is frequently a balancing figure (audited full year − three limited-review quarters); provisions, true-ups and rev-rec adjustments cluster there. Compare Q4 margin and other income with the 9M run-rate.

## 3. The margin ladder

Walk every rung; the differences between adjacent rungs carry the information.

| Rung | Isolates | Manipulation to check |
|---|---|---|
| Gross margin | Pricing power, cost position | Cost reclassification to SG&A, capitalised production costs, inventory absorption, channel stuffing |
| EBITDA margin | Cash-ish profitability before capital intensity | Adjusted add-backs, lease accounting, SBC added back — the most gamed metric |
| EBIT margin | Core profitability incl. asset-base cost | Understated depreciation, capitalised opex, dubious "other operating income" above the line |
| PBT margin | After financing and associates | Capitalised interest, associate income, forex reclassification |
| PAT margin | After tax and minorities | Tax holidays, deferred-tax reversals, minority structure |
| EPS | After dilution and buybacks | Share-count engineering, SBC excluded from adjusted EPS |

GM bands: ~15–25% distribution/EPC, ~25–40% auto components, ~50–70% branded consumer/pharma, ~70–90% software — stability through an input cycle matters, not level. Adjusted-vs-reported EBITDA gap <5% and shrinking; add-backs <10% of EBITDA. Track raw-material % of sales and SG&A/R&D/employee % of sales over 5 years.

**GM vs OPM trend is the key diagnostic.** GM stable/OPM falling → overhead bloat. GM falling/OPM held → cuts may starve R&D, advertising, maintenance (looks like efficiency for ~3 years). Both rising on flat revenue → capitalisation/reclassification. Unexplained GM jump = forensic trigger.

EBITDA excludes capex, working capital and SBC. Treat each add-back as a claim needing evidence; recurring restructuring is a cost of business. Reconcile adjusted EBITDA to statutory operating profit *and* OCF — if it grows and cash flow does not, the adjustments are the growth. Read the US Reg G / Item 10(e) reconciliation, not the press headline.

## 4. Operating leverage

Degree of operating leverage (%Δ EBIT ÷ %Δ revenue, several periods): 1.5–3x for most industrials, >4x is a cyclical warning. Incremental margin (Δ EBIT ÷ Δ revenue) at or above current EBIT margin; falling means new revenue is worth less than old. Decremental margin on a decline sizes the downside. Breakeven revenue (fixed costs ÷ contribution margin %) comfortably below trough-cycle revenue; breakeven creeping toward current sales means a mild downturn produces losses.

Volume-driven expansion reverses on the way down; rising-utilisation expansion is not structural. Split any margin gain into utilisation, input deflation, price, and durable cost-out. Stress EBIT at trough revenue; value cyclicals on that (`13-situations.md`).

## 5. Below the line: EBIT-to-PAT bridge

Build it explicitly: EBIT → finance costs → interest/other income → associates/JVs → exceptionals → tax → non-controlling interests → PAT attributable to owners. PAT growth should track EBIT growth within a few points over 3–5 years; persistent divergence means the profit engine sits below the operating line. Interest coverage (EBIT ÷ finance cost) >4x generally, >6x for cyclicals (`04-balance-sheet-and-cashflow.md`). Watch NCI as % of PAT (headline consolidated PAT overstates what owners get) and associate share as % of PAT (non-cash until dividended up; small unless it is the business model).

Net margin can rise while operations decay (falling rates, associates, tax break) — lower-quality growth that should not earn an operating multiple. Red flags: net up/operating down; deleveraging- or tax-led growth; partly-owned subsidiary flattering consolidated PAT (use "attributable to owners"); interest capitalised into CWIP. **India:** standalone vs consolidated divergence means subsidiaries/associates are the story.

## 6. Other income reliance

Split other income into recurring (interest on surplus cash, investment dividends) and lumpy (asset-sale gains, treasury/mark-to-market, forex, grants and export incentives, insurance recoveries, provision write-backs). Other income <10% of PBT; investigate above ~15–20%. Majority should be recurring; forex should be small and two-directional over time — one-directional "gains" suggest policy, not luck.

Other income overstates sustainable power, is the easiest target lever, and collapses when cash is deployed — a P/E capitalising treasury income de-rates the year the company invests. **India:** screeners rightly exclude it from operating profit; read the note — export incentives, PLI and forex are often material and dressed as operating.

## 7. One-offs and the adjusted-earnings gap

Catalogue every exceptional, restructuring, impairment, litigation, write-off and disposal item for 5–7 years in one table; the pattern is the analysis. Healthy: exceptionals genuinely rare (≤2 of 7 years), cumulative restructuring/impairment a small fraction of cumulative PAT, adjusted-vs-statutory PAT gap <10% and non-directional. Frequency, not size, is the tell — charges in 5 of 7 years are operating costs mislabelled.

Discretion runs one way: charges leave "underlying" profit, gains stay in, so normalised earnings are overstated and multiples too low. Red flags: asymmetry; new-CEO big bath; goodwill impairment on a recent acquisition (admitted overpayment, `07-forensic-red-flags.md`); serial restructuring. **India:** cross-check the exceptional line against CARO, Key Audit Matters and contingent liabilities — provision write-backs are a cookie jar.

## 8. Tax normalcy

Compare effective tax rate (tax expense ÷ PBT) with statutory — India ~25.17% under 115BAA (22% + surcharge + cess), US ~21% federal plus state — and read the rate reconciliation. Cash tax rate (taxes paid ÷ PBT) should sit close to the book rate over 3–5 years; book profit with negligible cash tax is profit the tax authority is not recognising either. Δ net DTA/DTL should be small vs PAT; a large DTA recognition can single-handedly create a profitable year. Know the remaining life of incentives: expiry steps EPS down with no operational change, so model post-expiry EPS before applying a multiple.

India: SEZ/10AA sunset, 80-IA, MAT/AMT credits, 115BAA forfeiting incentives permanently. US: GILTI/FDII, R&D credits, Section 174 capitalisation (since 2022), valuation allowances, FIN 48 positions. Red flag: PAT growth mainly from a falling tax rate — strip it out.

## 9. Accruals versus cash — the highest-yield test

If only one test runs, run this; accrual-heavy earnings reliably revert.

- Cash conversion CFO ÷ net income, 3–5y average: >0.9x, >1.0x strong; a five-year average below 0.8x is a finding (one year is noise).
- FCF conversion (CFO − capex) ÷ net profit >0.6x for a maturing business.
- OCF ÷ EBITDA >0.7x (isolates working-capital absorption).
- Sloan accrual ratio (net income − CFO) ÷ average total assets: <5%; >10% red flag.
- Balance-sheet accruals Δ net operating assets ÷ average NOA: low, non-trending; catches accruals routed through investing.
- Receivables and inventory growth at or below revenue growth; both faster is the pulled-forward-revenue signature.

Growth legitimately absorbs working capital — compare with own history and equally fast peers. Cash below profit warns; cash above is usually good (negative WC, deferred revenue) but check underinvestment/payables stretch. See `04-balance-sheet-and-cashflow.md`, `07-forensic-red-flags.md`.

## 10. Revenue recognition

Read the policy and critical-estimates note: how much judgement sits between order and revenue? Timing (point vs over time; percentage-of-completion vs milestone — most judgement-laden in EPC/infra/defence/long-cycle IT). Gross vs net principal/agent (GMV vs commission breaks scale and margin comparability). Multi-element allocation to day one. Bill-and-hold, channel financing, sell-in vs sell-through. Returns/rebate/warranty under-provisioning.

Signals: DSO stable (rising with revenue = pulled forward); contract assets/unbilled growth ≤ revenue (revenue ahead of the right to bill is the softest there is); deferred revenue growing with revenue in subscription models (falling = backlog consumed); returns/rebate provision % of sales stable. Red flags: contract assets compounding ahead of revenue, DSO up several quarters, policy change lifting growth, quarter-end/Q4 spikes, unjustified gross basis, growth in the least-verifiable geography/newest line. Ind-AS 115 / IFRS 15 / ASC 606 are converged; use the disaggregation table.

## 11. Vendor and customer financing

Check whether the company funds its own customers: captive finance arms, seller notes, extended distributor credit, channel financing, guarantees of customer/dealer debt, buy-back or residual-value commitments, vendor loans. Look at notes and long-dated receivables, related-party and contingent-liability notes, guarantees, the finance subsidiary's accounts, and revenue growth vs cash collections. In India, CARO reporting on loans/guarantees and the Ind-AS 24 note are the practical route.

Seller-funded revenue is a loan booked as a sale: clean growth until receivables sour, then revenue and balance sheet reverse together (telecom equipment, solar, EV, capital goods — visible in receivable maturities first). Compute exposure (on/off balance sheet) as % of revenue, financed share of growth, ageing. If material, treat the company as partly a lender (`sectors/nbfc.md`).

## 12. Per-employee productivity

Revenue/gross profit per employee vs peers and 5+ years; headcount growth vs revenue growth. Headcount is hard to fabricate and disclosed independently (annual report, ESG/BRSR), so it sanity-checks scale; deteriorating revenue/employee under a growth story, or a hiring freeze contradicting guidance, is an early tell. IT services: with utilisation/offshore mix it drives margin. Manufacturing: automation/mix. Software/platforms: should rise steeply with scale. **India:** headcount in Board's Report/BRSR; usually computable for NSE/BSE.

## 13. Segment profitability and mix

Break out segment/geography revenue mix, segment EBIT and margin (5y trend), growth, capital employed, and unallocated corporate costs. Top segment <60% of profit for a diversified claim; unallocated costs small and stable as % of EBIT (rising unallocated is where inconvenient items go); segment ROCE where disclosed is the only way to see if a segment earns its capital.

Consolidation hides cross-subsidy (core funding a loss-maker) and mix shift to lower-return segments lowers the deserved multiple even as EPS rises. Check whether growth story and profit source are the same business. Red flags: segment redefinition burying a unit, one "others" bucket, no capital employed. Ind-AS 108 / ASC 280 segments follow internal reporting — compare metrics, not labels. US ASU 2023-07 improves 10-K segment expenses; Indian quarterly segment data is the highest-frequency mix view.

## 14. Share-based comp, dilution, per-share quality

SBC <5% of revenue (>10% severe) and <20% of CFO — SBC is added back in the cash flow statement, so CFO is flattered by exactly that amount. Diluted share count growth ≤1–2% p.a.; diluted EPS CAGR at or above net income CAGR over 5 years, else dilution eats the growth. Buyback contribution (EPS growth − net income growth) should be a minority of EPS growth; buybacks that only mop up option issuance are compensation, not capital return.

SBC added back to adjusted earnings, EBITDA *and* CFO flatters margins and cash flow at once; debt-funded buybacks can lift EPS while revenue/EBIT stall. Decompose EPS growth into operating, margin and share count. Dilution: treasury-stock method plus convertibles if-converted (ASU 2020-06). **India:** ESOP in employee expense, detail in Board's Report/SEBI SBEB; levels far below US tech — no US benchmark. Check promoter warrants/preferential allotments too.

## 15. Depreciation and capitalisation

Understated depreciation and aggressive capitalisation defer a real cost — the two quietest ways to inflate current profit. D&A as % of sales stable (sector-bound); a falling ratio on a growing asset base needs explanation. D&A ÷ capex ~0.8–1.2x on 5-year averages for a steady-state business; persistently far below capex means depreciation is not reflecting replacement needs. Implied rate (depreciation ÷ average gross block) consistent with disclosed useful lives; falling means lives lengthened or mix shifted. Capitalised development/software low vs peers who expense; watch amortisation of acquired intangibles that serial acquirers "adjust out" while still buying them.

Capitalising defers cost to future depreciation and flatters asset-lightness; peer comparison exposes it — normalise first (`14-accounting-comparability.md`). Red flags: lives extended when earnings needed help, method change, capitalised development/software outgrowing revenue, capitalised interest large vs PBT, low charge vs large gross block, capitalised acquisition costs. **India:** Schedule II indicative lives; longer needs technical justification; check componentisation and stale CWIP. **US/IFRS:** IAS 38 capitalisation vs US GAAP expensing R&D is structural — adjust, don't score as quality.

## 16. Where this does not apply

- **Banks/NBFCs** — no revenue, COGS or gross margin; use NII, NIM, fee income, cost-to-income, credit cost, provision coverage. Interest expense is cost of goods. `sectors/banks.md`, `sectors/nbfc.md`.
- **Insurers** — premium is not revenue; combined ratio (general/health) or VNB margin and embedded-value movement (life). `sectors/insurance.md`.
- **REITs/InvITs** — net income meaningless under depreciation on appreciating property; FFO/AFFO and NDCF. `sectors/realestate-reit.md`.
- **Miners/commodity producers** — margin is a price artefact; cost-curve position (C1/AISC), reserve life, mid-cycle realisations. `sectors/metals-mining.md`.
- **Loss-making growth** — ladder applies but level is uninformative; gross margin, contribution after customer-acquisition cost, cohort economics, path to breakeven. `13-situations.md`.

## 17. Writing the verdict

Compress to a judgement, not fifteen paragraphs:

1. **Quality of growth** — last three years split into volume, price, mix, FX, M&A, in numbers.
2. **Quality of margin** — 5–10y direction and its reason, structural or cyclical, peer median as anchor, level alone explicitly not the finding.
3. **Quality of profit** — operating share of PAT and multi-year cash conversion.
4. **Adjustment gap** — statutory vs company-adjusted PAT, and whether one-directional.
5. **Three things that would change this verdict** — specific, observable, checkable next quarter.

Carry the *normalised* earnings figure into valuation, not the reported one, and state every normalisation.

## Checklist

- [ ] OPM defined; GM constructed identically for Ind-AS peers; IFRS 16 comparability checked.
- [ ] Growth decomposed (source for each driver) and benchmarked against nominal GDP + sector inflation and industry volume; margin ladder 5–10y with GM/OPM divergence explained; add-backs recurrence-tested.
- [ ] Operating leverage estimated, EBIT stress-tested at trough; EBIT→PAT bridge, other income and exceptionals (5–7y) quantified.
- [ ] Tax vs statutory and cash vs book compared; incentive expiries noted.
- [ ] Cash conversion, FCF/PAT, Sloan ratio computed; receivables/inventory/contract assets vs revenue.
- [ ] Rev-rec policy, DSO, customer financing/guarantees checked; per-employee and segment mix cross-checked.
- [ ] SBC/dilution and depreciation/capitalisation tested; consolidated vs standalone basis, currency and units confirmed on every figure (India: crore/lakh); sector playbook used if §16 applies.
- [ ] Normalised earnings carried into valuation, normalisations disclosed.

## Detail Files

- `~/workspace/custom-skills/stock-analysis/references/03-earnings-quality-detail-margins.md` — metric definitions for §§1–5. Open with `muse.read` when computing growth, margin-ladder, operating-leverage or bridge metrics.
- `~/workspace/custom-skills/stock-analysis/references/03-earnings-quality-detail-profit-quality.md` — metric definitions for §§6–11. Open with `muse.read` when other income, exceptionals, tax, accruals, rev-rec or customer financing drives the verdict.
- `~/workspace/custom-skills/stock-analysis/references/03-earnings-quality-detail-segments-capitalisation.md` — metric definitions for §§12–15. Open with `muse.read` for segment, dilution or capitalisation computations.
