# NBFCs, housing finance and non-bank lenders — sector playbook

Use this when: the company earns most of its income by lending its own balance sheet — NBFCs, HFCs, gold-loan and microfinance lenders, vehicle and CV financiers, LAP/SME lenders, consumer and fintech lenders, US/EU specialty finance, consumer and mortgage originators, BDCs and thrifts.

A lender's balance sheet *is* its product line: money is raw material, interest expense is cost of goods, and the loan book is inventory that can rot silently for 12–24 months before any ratio shows it. Funding and credit — the two things that kill lenders — are largely invisible in the P&L until terminal. Analyse as: NIM minus credit cost, on a funding base that must not run, on capital that must fund growth.

Ranges are **indicative only** (rate cycle, mix, regime, country); the lender's own 5–10 year history and closest peers override every band.

## Why the generic ratio set fails here

Do not compute the following for a lender. If a screener or data provider hands them to you, discard them explicitly and say why. Full reasoning: `nbfc-detail-metrics.md`.

- **OPM / EBITDA margin / EV-EBITDA / EV-Sales — undefined.** Interest expense is cost of raw material, not a charge to add back; debt is operating float, so EV and net debt are undefined. Gross-margin analogue is **Net Interest Margin**; operating-margin analogue is **pre-provision operating profit / assets**.
- **Debt/Equity — a regulatory input, often inverted.** NBFCs run 4–7x, HFCs 7–11x. 9x on a well-provisioned prime mortgage book can be safer than 3x unsecured at 100% LGD. Use **CRAR, Tier 1, CET1**, plus any regulatory leverage backstop.
- **FCF / DCF-on-FCFF — sign-inverted.** Disbursements sit in operating cash flow (Ind AS 109/IFRS 9): healthy fast growers report hugely negative FCF, shrinking dying lenders strongly positive. Value from **FCFE, dividend discount, or residual income**; "investment" is regulatory capital consumed by growth.
- **ROCE — a trap.** EBIT/(equity+borrowings) collapses to roughly the gross yield on assets, ranking the highest-risk lenders highest. Use **ROA and DuPont-decomposed ROE** only.
- **Working-capital metrics — no counterparties.** Current ratio, cash conversion cycle, inventory/debtor days, asset turnover, capex/sales and interest coverage have no meaning here. The **ALM maturity bucket table** replaces working capital entirely.
- **"Sales" growth — the wrong top line.** Gross interest income rises with book size *and* portfolio risk (9% prime home loans → 24% unsecured personal loans can double revenue while destroying value). Use **NII, NIM, and risk-adjusted NIM (NIM minus credit cost)**.
- **P/E — defined, but pro-cyclical and dangerous.** PAT is what remains after a discretionary provisioning decision; credit cost nears zero at the cycle top, so trailing P/E looks cheapest just before losses turn. Anchor on **book value and sustainable ROE**.
- **Depreciation, capex, gross block — irrelevant.** Asset-light but capital-*consuming*: true "capex" is regulatory capital absorbed per unit of AUM growth.

## The metrics that actually matter

Full definitions/ranges: `nbfc-detail-metrics.md`. Judge intra-segment and vs own history.

| Metric | Indicative range / test | What to check |
|---|---|---|
| **NIM & spread** (NII/avg earning assets; yield − cost of funds) | Prime housing 2.5–3.5%; affordable housing/LAP/SME 5–7%; vehicle & CV 6–8%; gold 11–14%; microfinance 11–13%; unsecured consumer 12–18%. Spread ≥3% (HFC) / ≥5% (diversified NBFC). DM specialty consumer 8–10% net yield. | Use **risk-adjusted NIM = NIM − credit cost**. At 5–10x leverage 50bp NIM compression can wipe out a third of ROE. Rising NIM as rates fall usually means migration down the credit curve. Decompose yield vs cost of funds. |
| **Cost of funds & funding mix** | CP under 10–15% of borrowings (India, post-IL&FS); no single source above ~50–60%; AA+/AAA is the practical threshold for cheap wholesale funding, a slide to A adds ~150–300bps. Deposit-takers: retail deposits >30–40%, renewal >70%. | Largest expense, primary advantage, and contagion channel — downgrade/peer default raises marginal cost and shuts rollover together. Compare **incremental** vs blended cost. |
| **ALM gap & liquidity buffer** | No negative cumulative gap in any bucket up to one year is the gold standard (regulatory tolerance roughly −10% to −20% in short buckets); LCR ≥100% for RBI middle/upper-layer NBFCs; liquid assets + undrawn committed lines covering 3–6 months of debt servicing with zero new borrowing. | Failures are liquidity failures before solvency failures (IL&FS, DHFL, Northern Rock, Greensill reported adequate capital when they died). |
| **CRAR / Tier 1 & growth runway** | India minimum 15% CRAR, 10% Tier 1 (NBFC-ICC, HFCs); comfortable Tier 1 18–22%+ for a fast grower. DM CET1 11–15%; US BDC leverage capped ~2:1. Tier 1 below ~13–14% while growing 25%+ implies a raise within 12–18 months. | Growth above ROE × (1 − payout) must issue equity; below-book issuance destroys per-share value. Breach triggers lending restrictions and forced deleveraging. |
| **ROA & DuPont ROE** | ROA: diversified NBFC 2.5–4%; prime HFC 1.6–2.2%; gold/MFI 4–6% in good years; vehicle 2–3%; DM prime mortgage 0.8–1.5%. ROE 15–18% respectable, 20%+ franchise-quality; DM ROTE 10–14%. | ROA is leverage-neutral; ROE can be manufactured by gearing. Bridge: NII + fees − opex − credit cost − tax, all /assets. Sub-12% ROE vs 12–14% Indian COE destroys value. |
| **Credit cost** ((ECL charge + net write-offs)/avg loans) | Prime housing 10–40bps; LAP/SME 60–120; vehicle/CV 150–250; used-vehicle/consumer durables 200–350; MFI 150–300 normalised, 600–1200 in a state crisis; gold 20–80; US subprime auto/near-prime consumer 500–900 net charge-offs. | Most manipulable, most decisive line. Show reported *and* through-cycle (spanning a downturn); compare cumulative provisions to gross write-offs over 3–5 years. |
| **GNPA / NNPA / Stage 3 & PCR** | Secured retail GNPA <3%, NNPA <1.5%, PCR 40–60%; unsecured/consumer PCR 70–100%; prime housing GNPA <1.5%. NNPA/net worth >15–20% warns; >30% means book is materially overstated. | Low GNPA with low PCR merely defers the loss. Track **Stage 2** (30–89 DPD) separately — the feeder pipeline and earliest audited sign the cycle is turning. |
| **True loss rate** | Reconstructed stressed book = GNPA + 2–3 years' write-offs + ARC sales net of cash (security receipts on book) + restructured/OTR + deferrals. Write-offs >30–40% of opening GNPA, or stressed pool >2x reported GNPA, warrants forensic work; recoveries <10–15% mean write-offs were real losses. | Management controls GNPA's outflow. Falling GNPA alongside rising write-offs is capital destruction, not improvement. |
| **Vintage curves & early delinquency** | Collection efficiency (current-month billing only) >98% secured retail, >97–98% MFI. Bounce rate up 300–500bp leads GNPA by 2–3 quarters. Roll-forward 30-60 → 60-90 under 30–40%. | Fast growth suppresses GNPA by denominator inflation while cohorts deteriorate. Cohort losses at 6/12/24 months are the real-time underwriting view. |
| **AUM growth, mix, on- vs off-book** | Sustainable ≈1.5–2x nominal system credit growth (India ~20–30%). Above 40–50% for multiple years in a new product/geography is the pre-blowup signature. Off-book (securitisation, direct assignment, co-lending) above 25–30% of total: establish who holds first loss. | Growth is bought by lowering standards; cost arrives 12–24 months later. Mix shift changes risk while headline growth looks steady; FLDG/DLG leaves risk off balance sheet. |
| **Cost-to-income & opex/AUM** | C/I: prime HFC 15–25%; diversified retail NBFC 30–40%; gold 35–45%; MFI 40–55%. Opex/AUM 1.5–2.5% secured retail, 5–8% MFI. | Second durable advantage after cost of funds. Flat C/I in expansion = branches not maturing. Check AUM/branch and employee, branch vintage, DSA commission capitalisation. |
| **Underwriting: LTV, FOIR, ticket, borrower mix** | Housing LTV 65–75% at origination (risk weights step up above 75–80%); gold capped 75% LTV by RBI; retail FOIR under 50–55%. | Only forward-looking inputs before losses; collateral sets LGD (~0 at 60% LTV mortgage, ~100% unsecured). Rising ticket/self-employed/new-to-credit/tenor/top-up share = quiet risk migration. |
| **Fee income quality** | 10–20% of total income from recurring fees is healthy. Upfront direct-assignment/derecognition gains above 10–15% of PBT, or rising as a share, is a quality-of-earnings problem. | Assignment books future excess spread upfront, sustained only by ever-larger assignments. Strip these/fair-value gains; recompute ROA before peer comparison. |
| **Concentration** | Top state under 25–30% of AUM; top-20 borrowers under 15–20% of net worth (wholesale); no funding counterparty above 15–20%; retail granularity (no borrower >~1% of net worth) is the strongest structural protection. | Losses cluster by geography/product (MFI: AP 2010, demonetisation 2016, Assam 2019, Karnataka 2025). Wholesale books are equity-like bets dressed as loans. |
| **BVPS growth & dilution** | BVPS compounding close to sustainable ROE, modest share-count growth, raises above book. | The true compounding measure; it nets out dilution that AUM/PAT growth hides. Growing AUM 30% by issuing at 0.8x book shrinks per-share value. |
| **Restructured / forbearance stock** | Ideally negligible in a normal year; post-crisis, 20–30%+ re-default from the restructured pool is normal and should already be provided for. | Restructuring is loss deferral with regulatory blessing; re-default rate shows whether stress was liquidity or solvency, and flows into adjusted book. |

## How to value companies in this sector

Full framework: `nbfc-detail-valuation-peers.md`.

**Primary: Price to Adjusted Book vs sustainable ROE.** **P/B = (ROE − g) / (COE − g)** — book is the productive asset base. 12% ROE vs 13% COE should trade below 1x however fast it grows; a 22% ROE funding-moat franchise can sustain 4–6x. Adjust book: deduct uncovered net NPAs, uncovered restructured/ARC exposure (incl. inflated security receipts), goodwill/intangibles, profit-dependent DTAs, capitalised sourcing costs. DM: **Price/Tangible Book with ROTE**.

Indicative 1-year-forward P/ABV (India): top franchises 3.5–6x; solid secured retail 2–3x; average diversified NBFCs 1.5–2.5x; prime HFCs 1.5–3x; gold 2–3x; sub-scale/high-credit-cost/governance-impaired below 1x. DM specialty consumer/near-prime auto 0.8–1.6x TBV; prime mortgage originators often below book (ROTE near COE — rational, not a bargain).

**Secondary:** P/E only on **normalised credit cost**, never trailing (India 12–18x average, 25–40x compounders); **residual income** (book + PV of (ROE−COE)×book, explicit capital consumption); **FCFE/DDM** (FCFE = earnings − equity absorbed by RWA growth); **P/AUM** M&A cross-check only (~1.5–3.5x book or 20–45% of AUM in India; never standalone); **SOTP** for AMC/insurance/broking/housing stakes less 20–50% holdco discount.

**Do not use** FCFF DCF or any EV multiple. **Sensitivity:** at 6–10x leverage, 25bp NIM or 50bp credit cost swings ROE 200–400bps and justified P/B by a full turn — present a **NIM × credit-cost grid**, never a point estimate, and state the COE (India 12–14%; DM 9–11%).

## Peer set construction

A valid comparable shares **asset class, funding profile and regulatory regime**, not just the "NBFC" label — yield, credit cost, opex and leverage differ 3–5x across sub-sectors. Full rationales: `nbfc-detail-valuation-peers.md`.

Do not mix: prime with affordable housing; secured with unsecured/digital (LGD differs by an order of magnitude); retail granular with wholesale/developer/infra; microfinance with anything; gold with other secured; deposit-taking with wholesale-funded; captive with independent; balance-sheet lenders with originate-to-distribute/fee platforms (value latter on earnings/revenue; watch FLDG-retaining hybrids). Also align growth stage, country/rate cycle, accounting (ECL vs incurred-loss vs CECL), and in India listed/unlisted and bank-promoted/standalone.

## Sector-specific red flags

Full list with tell-tales: `nbfc-detail-red-flags-cycle-india.md`.

- **Growth far above system** (40–50%+ AUM, new product/geography) suppressing GNPA by denominator inflation; check vintage curves.
- **Evergreening**: top-ups near delinquency, refinancing to clear arrears, interest capitalised on developer loans; watch "interest accrued but not due", non-cash income share, bullet/balloon structures.
- **Related-party/promoter/shell lending** — the IL&FS and DHFL mechanism. Read the related-party note and largest exposures, not the press release.
- **Aggressive write-offs / ARC sales for security receipts** masking asset quality; add back three years of write-offs.
- **Upfront direct-assignment gains** above 10–15% of PBT; restate earnings without them.
- **ECL discretion**: PD/LGD cuts, overlay releases into profit, unexplained Stage 2 → Stage 1 migration, PCR falling while Stage 2 rises. In the ECL note, not the deck.
- **Funding fragility**: CP above ~15%, negative sub-one-year ALM gaps, single-bank/instrument dependence; the company's own NCD spread vs rated peers prices distress before equity does.
- **Downgrade/negative outlook/promoter pledge**: here a downgrade is causal — it raises funding cost and can shut market access.
- **Governance**: auditor resignation/qualification, CFO/CRO exits, delayed/restated results, whistle-blowers, standalone-vs-consolidated gap — governance and credit failure are the same event.
- **Concentration and off-balance-sheet first loss** (FLDG/DLG — RBI caps DLG at 5% in digital-lending arrangements; junior securitisation tranches).
- **Collection-efficiency games** (prior-period recoveries in the numerator printing >100%); insist on current-month billing, cross-check bounce rates and 30+ DPD.
- **Risk migration inside stable ratios**: ticket size, LTV, tenor, self-employed/new-to-credit, top-up/balance-transfer share all rising.
- **Borrowing/deposit rates materially above peers** — the market pricing risk, or funding an unsustainable asset yield.
- **Regulatory overhang**: scale-based reclassification, risk-weight hikes (November 2023: 125% on unsecured consumer credit and bank lending to NBFCs), gold LTV/auction norms, digital-lending rules, entity-specific restrictions. Regulation changes unit economics overnight.
- **Low tax rate / building DTAs** — deduct profit-dependent DTAs from adjusted book.

## Cycle and structural context

Full treatment: `nbfc-detail-red-flags-cycle-india.md`.

**Credit-cycle position dominates.** Cheap funding → growth competition → looser underwriting → yield compression/riskier migration → shock → funding spikes, rollover tightens → losses surface 12–24 months after origination → forced deleveraging. Earnings look best just before the turn. Ask: is the book seasoned, has management run it through a downturn? Best entries follow forced deleveraging; locate yourself by credit cost vs through-cycle norms, not P/E.

**Rates:** asset repricing lags liabilities in most Indian NBFCs (fixed-rate loans, floating/short borrowings): rising rates compress NIM first, falling rates flatter it 2–3 quarters. Repo-linked mortgages transmit faster. Model the repricing gap.

**Liquidity kills** — 2018 IL&FS froze wholesale funding and killed institutions reporting healthy capital days earlier (Northern Rock, Greensill in DM). Dependence on continuous wholesale access is a tail option absent from cost of funds.

**Structural threats:** banks take prime customers; balance transfers erode mortgage yield; digital origination speeds adverse selection; aggregators/bureaus/UPI commoditise the information edge. Name the durable advantage (funding, distribution, collections, underwriting data) and whether it survives digitisation. **Regulation converges toward banks** (scale-based layers), lowering large players' steady-state ROE; assume depended-on regulatory gaps narrow.

## India vs global notes

Full notes: `nbfc-detail-red-flags-cycle-india.md`.

- **India:** RBI regulates NBFCs and (since 2019) HFCs; NHB retains housing supervision/refinance; NBFC-D tighter than NBFC-ND. Check scale-based layer (Base/Middle/Upper/Top) — it sets the regulatory trajectory. **November 2021 daily stamping** makes GNPA non-comparable across that boundary. Read the **Ind AS 109 ECL vs IRACP** reconciliation (shortfall to impairment reserve checks ECL aggressiveness). Confirm AUM basis (on-book, on+off, co-lending share); crore/lakh. Promoter pledge/parentage first-order. Read **CARO** and key audit matters (ECL almost always a KAM). Concalls/decks carry collection efficiency, bounce, Stage 2, product AUM, cost of funds. Priority-sector rules make banks structural buyers of MFI/small-housing/agri portfolios — hence prevalent assignment income. Rating rationales often have the best ALM/liquidity commentary.
- **US/global:** **CECL** vs IFRS 9 three-stage — do not compare coverage unadjusted. Map: GNPA → non-performing/non-accrual; credit cost → provision for credit losses; write-offs → net charge-offs; restructured → TDRs/modified; PCR → allowance coverage; ROE → ROTE; P/ABV → P/TBV. US delinquency/NCO/vintage disclosure is richer (ASU 2016-13). Warehouse/ABS funding: watch advance rates/covenants — breach can be as fatal as an Indian downgrade. Basel III CET1; BDC 2:1 asset coverage; mortgage REITs on book/dividend. CFPB/FCA rules can change unit economics as abruptly as RBI action.

## Checklist

- [ ] EV/EBITDA, EV/Sales, ROCE, FCF, current ratio, D/E rejected outright, with reasons stated.
- [ ] NIM/spread/risk-adjusted NIM computed and decomposed; DuPont ROA → ROE bridge built, driver judged durable or not.
- [ ] Incremental vs blended cost of funds, CP share, concentration, rating/outlook; ALM gaps inside one year; buffer vs 3–6 months' debt servicing.
- [ ] CRAR/Tier 1 (or CET1) vs minimum; runway to next raise; P/B of prior raises.
- [ ] True loss rate (GNPA + 3-year write-offs + ARC/SR + restructured) vs headline; PCR, NNPA/net worth; Stage 2, bounce, collection efficiency, roll rates.
- [ ] Vintage curves by cohort; fast-growing book never judged on headline GNPA.
- [ ] On/off-book AUM and first-loss holder (FLDG/DLG, junior tranches); assignment/fair-value gains stripped, ROA/ROE recomputed.
- [ ] Risk migration (ticket, LTV, tenor, self-employed/new-to-credit, top-up/balance-transfer) and concentration (state, product, top-20, funding) checked.
- [ ] Related-party note, ECL note, CARO/KAM (India) or credit-quality/vintage tables (10-K) read — not just the deck.
- [ ] P/adjusted book vs sustainable ROE; residual-income and normalised P/E cross-checks; P/AUM sanity only; NIM × credit-cost grid; COE stated.
- [ ] Credit-cycle position located; management downturn-tested, or not.
- [ ] Peer set shares asset class, funding profile, regulatory regime, accounting basis; HFC/MFI/gold/wholesale/unsecured never blended in one table.

## Detail Files

Open with `muse.read` when needed:

- `references/sectors/nbfc-detail-metrics.md` — why generic ratios fail in full, plus full metric definitions, indicative ranges and why each matters; open when computing or interpreting any metric above.
- `references/sectors/nbfc-detail-valuation-peers.md` — full valuation framework (adjusted book, secondary methods, sensitivity) and peer-split rationales; open when valuing a lender or constructing/defending a peer set.
- `references/sectors/nbfc-detail-red-flags-cycle-india.md` — full red-flag list with tell-tales, cycle/structural context, India vs global notes, and the full checklist; open for forensic checks, cycle positioning, or disclosure/convention detail.
