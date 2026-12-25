# Mortgage REITs, BDCs, equipment lessors and specialty finance — sector playbook

Use this when: the company's economic engine is a **leveraged portfolio of financial assets or leased hardware**, not an operating business — US agency and hybrid mortgage REITs (mREITs), commercial mortgage REITs, business development companies (BDCs) and listed private-credit vehicles, listed credit funds and CLO equity vehicles, aircraft/container/railcar/energy-equipment lessors, and Indian equipment-rental, leasing and asset-financing companies outside the conventional NBFC lending frame.

These businesses are routinely mis-routed, and the mis-route is catastrophic. A mortgage REIT has "REIT" in its name and owns **no buildings** — occupancy, WALE, same-store NOI, AFFO, cap-rate spread and rent reversion are undefined, not less relevant. It is a levered agency/non-agency MBS book funded overnight in repo. A BDC looks like an asset manager but is a levered senior-loan portfolio with a mark-to-model NAV. An equipment lessor looks like an industrial but earns a spread between funding cost and lease yield, plus a residual-value bet.

Three facts govern everything below. **Borrowings are the raw material**, so every enterprise-value construct is meaningless. **Reported earnings are dominated by marks and hedges**, so P/E is noise and book value is the anchor. **The dividend is usually the reason the stock is owned**, so coverage by a properly defined economic earnings measure — not GAAP EPS — is the central question.

**Routing:** originates and holds whole loans as its main business (NBFC, HFC, gold-loan, MFI, consumer lender) → `references/sectors/nbfc.md`. Takes deposits → `references/sectors/banks.md`. Owns and leases **real property** for rent → `references/sectors/realestate-reit.md`. Manages third-party capital for fees → `references/sectors/holdco-assetmgr.md`.

## Why the generic ratio set fails here

Do not compute these; report screener values as inapplicable, not caveated — a printed number gets used.

- **Equity-REIT metrics for an mREIT — undefined:** occupancy, WALE/WAULT, same-store NOI, rent/sq ft, releasing spreads, cap rate, NAV/sq ft, pipeline, AFFO, even FFO (no building depreciation to add back; securities at fair value, so "AFFO" is fabricated). Commercial mREIT buildings are collateral in others' balance sheets; cap rates matter only via LTV/severity.
- **EV, EV/EBITDA, EV/Sales, net debt, Debt/EBITDA — undefined:** debt *buys the return-generating assets* (repo→MBS, facility→loans, ABS→fleet); subtracting net cash removes the survival buffer, adding debt double-counts assets. Lessor EV/EBITDA is most dangerous as it computes: EBITDA excludes depreciation and interest, most of the cost base; 80–90% "margin" is artefact, not moat.
- **D/E, gearing, interest coverage — mis-signed:** agency 6–9x by design (delevering to 4x may signal stress), hybrid/credit 1–4x, BDCs ~2:1 statutory cap, lessors 2–4x; "D/E>2 risky" rejects the healthiest, passes impaired. Interest is COGS — only contractual fixed/asset-coverage covenants bind; read those.
- **Margins, ROCE, asset turnover — meaningless:** no COGS/unit output, capital employed includes every repo line, turnover collapses to portfolio yield. BDC revenue = yield × assets; margin shows only fees/leverage.
- **FCF/FCF yield — inverted:** growing lessor deeply negative, liquidating lessor strongly positive as earning base vanishes; operating/financing inseparable, no FCFF/WACC.
- **P/E on GAAP EPS — noise, perverse:** securities and hedge marks move oppositely and swamp spread income (huge "EPS", book down); BDC EPS mixes NII with unrealised depreciation. Use spread/EAD/distributable (M), NII (B), cross-read book change.
- **Current/quick, working capital, inventory/receivable days, CCC — undefined:** portfolios, not classified balance sheets. Liquidity = unencumbered assets, undrawn facilities, margin-call days.
- **Yield as quality / portfolio growth as positive — inverted:** 15%+ yield forecasts a cut/book erosion; growth funded below book/NAV is per-share destruction. Convert to per-share.

## The metrics that actually matter

Ranges **indicative only**; tight peers and own 5–10y history override. (M) mREIT, (B) BDC, (L) lessor. Full definitions/mechanisms: `mortgage-reit-specialty-finance-detail-metrics.md`.

| Metric | Range / test |
|---|---|
| **BVPS/NAV per share** (equity − preferred liquidation preference ÷ shares; B: board ASC 820 quarterly; L: + fleet market vs carrying) | Trajectory: flat-rising through cycle = well hedged; 30–50% multi-year fall = weak. Adjust issuance/buybacks; ATM issuance conceals BVPS decline |
| **Economic return on book** = (ΔBVPS + dividends) ÷ opening BVPS. Rank on this, never yield | Agency ~8–14% through cycle; negative without credit blow-up = hedge/leverage failed. 14% yield + book −18% = partial liquidation |
| **Spread/NIM (M)** asset yield − funds cost incl. swaps; NIM = NII ÷ avg earning assets | Agency spread ~1–2%; composition over level (cheap repo durable, longer low-coupon paper = duration bet); check swap costs inside/below spread |
| **Leverage/economic leverage** (M incl. TBA notional; B vs cap; L + off-BS leases) | Agency 6–9x, hybrid/credit 1–4x, BDC 0.9–1.25x vs 2.0x ceiling, lessors 2–4x. Compare economic not stated; BDC 1.5x+ risks mark-forced sales |
| **Repo profile (M)** % repo, tenor, counterparties, haircuts, unencumbered % equity | Haircuts agency 3–5%, credit 15–30%+; tenor 30–90d; top-3 well under half. Death is overnight: marks↓ haircuts↑ margin calls forced sales (Mar 2020) |
| **Duration gap/convexity (M)** asset − liability/hedge duration; ±100bp shock table | Gap ±1.0y; ±100bp moving book >8–12% = unhedged bet. Negative convexity: refi shortens when rates fall, extension lengthens when they rise |
| **Hedge ratio/composition (M)** hedge notional ÷ rate borrowings | 70–100% fully hedged agency; sudden moves = taking a view. Funding hedge ≠ spread hedge; confirm SOFR/basis |
| **CPR/extension (M)** vs coupon, age, premium/discount to par | Single-digit high-rate, 20–40%+ refi wave. Judge vs premium assumed: spikes amortise premium away, collapses defer discount pull-to-par; check specified-pool pay-up delivers |
| **Agency vs credit (M)**; commercial LTV, watchlist 4–5, CECL %, office | Agency = rate/spread/prepay only; credit needs loss estimates; watchlist <5% not rising. Never one peer scatter |
| **Dividend coverage** (M) EAD/distributable/core ÷ dividend, rebuilt; (B) NII/share ÷ dividend | ≥1.0x sustained, 0.9–1.0 warning, <0.9 2+q precedes cut. Scrutinise non-GAAP exclusions; return-of-capital from 1099-DIV |
| **Non-accruals (B)** at cost **and** fair value | <1–2% FV clean; >3–4% cost/widening gap = deterioration. 5% cost/2% FV ≈60% severity already marked |
| **PIK % investment income (B)**, structural vs amendment | <5–8% normal, >10–15% rising serious. Flatters NII/coverage, leads non-accruals 1–3 quarters |
| **Yield vs debt cost, first-lien (B)**, borrower EBITDA/coverage | Spread 400–700bp; first lien >70–80% conservative; borrower coverage <1.5x = stress. Yield from down-structure/smaller borrowers is rented |
| **Fees/external management (B,M)** base % gross assets, incentive/hurdle/lookback, waivers | Base 1–1.5% gross, incentive 15–20% over 6–8%; total >~3% net assets heavy. Gross-asset fees drive dilutive issuance; model waiver cliff |
| **Spillover (B,M)** undistributed taxable income/share | 1–2 quarters' dividends healthy; falling with flat dividend = buffer spent, early cut warning |
| **Fleet age/utilisation/lease yield (L)** time vs dollar utilisation, remaining term | Time 85–95% aircraft/containers, 65–80% general rental. High time + falling dollar = rate-cutting pre-downturn; ageing = deferred capex/residual risk |
| **Residual realisation (L)** disposal proceeds vs NBV 3–5y, gains % pre-tax, life/residual vs peers | Gains modest/stable; >20–25% of pre-tax persistently = selling the fleet. Gains = hidden reserve, losses = overstated book |
| **Funding mix/ladder (L,B)** cost, secured/ABS vs unsecured/revolver, fixed/float, encumbrance | Maturities matched to leases, large unencumbered pool. Borrow short/lease long = insolvency on funding closure; rising encumbrance = stress |
| **Lessee credit (L)** provision/receivables, ageing, top 5–10 concentration | Low tens of bps investment-grade books; top-10 well under half revenue. One lessee failure can be a capital event |

## How to value

Value **equity against the asset base it owns**; EV methods inapplicable, multiples on mark-driven profit noise. Full framework: `mortgage-reit-specialty-finance-detail-valuation-peers.md`.

- **Primary (mREIT/BDC): P/B or P/NAV vs sustainable ROE** — book near fair value is what equity owns. **Justified P/B = (ROE − g) ÷ (COE − g)**. Scatter vs economic ROE (M) / NII return on NAV net of fees (B); explain residuals by hedge discipline, funding, non-accruals, fees, track record. Persistent discount prices future erosion, fee drag, or disbelieved marks — decide which.
- **Adjusted book:** haircut level-3 to observable proxies, own severity on non-accruals/watchlist, deduct capitalised waiver subsidy, preferred at liquidation preference. 0.85x reported can be 0.80x vs 1.05x adjusted.
- **Mark observability is an input:** agency level 1/2 screen-quoted (book ≈ fact) vs non-agency/whole/bridge/BDC level 3 model/manager-engaged marks. Report split, widen range for level-3; marks flat while spreads widened 100bp = stale, not resilient.
- **DDM fits** pass-through REITs/RICs, on *sustainable* dividend (coverage-adjusted, waiver removed, PIK excluded), not trailing.
- **Lessors: fleet NAV/replacement value** — appraised value by type/vintage − net debt − lease/maintenance obligations + contracted book; cross-check P/tangible book, private sale-leaseback prices. New-build cost ceilings lease rates. Services businesses valued separately (SOTP).
- **Cross-checks:** economic return 3/5/10y vs sector; EAD/NII coverage; implied cumulative loss vs worst history; lessor implied residual in price.
- **Do not use:** EV multiples, net debt, Debt/EBITDA, FCF yield, WACC enterprise DCF, GAAP P/E, PEG; mREIT FFO/AFFO/cap rate/NOI/per-sq-ft.

## Peer set construction

Peers share **asset class, funding model, leverage regime, management structure** — "REIT"/"credit fund"/"leasing" is not a set. Rationales in valuation-peers detail file.

Never mix: mortgage vs equity REITs (only tax regime shared); agency vs credit/hybrid vs commercial mREITs; BDCs vs managers vs banks; internal vs external management (fee gap is not cheapness); upper- vs lower-middle-market BDCs (borrower EBITDA → severity/covenants/yield); first-lien vs junior/mezz/CLO-equity; long-lived lessors (10–25y contracted, residual bets) vs short-cycle rental (3–8y, utilisation/rate); operating vs finance lessors (residual risk vs loan-like, `references/sectors/nbfc.md`; Ind-AS 116/IFRS 16/ASC 842); listed vs non-traded/perpetual BDCs.

Align rate/credit regime, accounting (CECL/IFRS 9/Ind-AS), year end, stated leverage policy, hedging philosophy, size (repo/bond access, funding cost). 5–8 peers, basis stated, vs peers *and* own full-cycle record.

## Sector-specific red flags

Full mechanisms: `mortgage-reit-specialty-finance-detail-red-flags-cycle-india.md`.

- **Dividend maintained while BVPS erodes** — defining pathology; economic return below yield = payout partly liquidation.
- **Equity issued below book/NAV** — permanently dilutive, standard for gross-asset-fee external managers; check ATM/follow-ons vs P/B, BDC below-NAV proxy proposals.
- **Rising/amendment PIK; non-accruals FV-only or definition changed; amend-extend, covenant holidays, cash-to-PIK, JV transfers** — credit restructured quietly, evergreening.
- **Non-GAAP definition changed/excludes recurring items** when coverage would have broken — that is the finding; rebuild every time.
- **Falling hedge ratio, lengthening gap, short-dated rolled hedges** — undisclosed rate view; check shock table.
- **Repo concentration, shortening tenor, rising haircuts, shrinking cash; leverage rising into spread widening** — pre-margin-call, forced-seller configuration.
- **Level-3 marks static as markets move; valuation coverage narrowed/provider changed** — stale marks are a solvency question.
- **Fee waivers supporting coverage; incentive on unrealised gains without clawback; realised losses > unrealised write-ups (5y cumulative)** — best NAV-honesty test.
- **Lessor:** life/residual/depreciation changes, "clean-up" impairments, disposal gains carrying profit, fleet sold > replaced, time utilisation high/dollar falling, renewals below expiring.
- **Concentration** (top-5 lessee/borrower, top-3 repo) and **related-party** asset transfers/co-investment/servicing — read the note yearly.
- **Persistent 0.6–0.7x P/B** — often correct (disbelieved NAV, fee load); name what would change before calling upside.

## Cycle and structural context

**Rates drive mREITs; credit drives BDCs; capex/asset prices drive lessors.** Detail in red-flags detail file.

- **Rates:** short rates up → repo cost immediate, asset yields slow, spread compresses; hedge decides book survival. Inverted curve hostile to borrow-short/lend-long, steepening the recovery trade. Falling rates → refinancing, premium prepay, lower reinvestment: cuts not unambiguously good. Spread widening (2020, 2022) hits fully rate-hedged books — track spread duration separately.
- **Credit** lags in sequence: borrower coverage → amendment PIK → watchlist → non-accruals → realised losses; underwriting was 2–4 years earlier. Floating-rate yield gains and borrower squeeze come from the same rate rise — score both.
- **Equipment:** utilisation/rates pro-cyclical; long-lead new-build supply makes gluts persist; residuals track new prices, so inflation flatters disposal gains transiently; sale-leaseback volume reads lessee financing tightness.
- **Funding access is survival** (repo/ABS/revolvers/bonds): 2008, March 2020, 2022 UK LDI second-order effects were funding events turned solvency via forced selling. Score unencumbered liquidity, undrawn facilities, ladder first-order.
- **Structural:** private-credit spread compression and covenant-lite upper-middle-market docs make last cycle's losses a poor guide; non-traded perpetual BDC retail inflows change deal competition/redemptions; Basel III endgame pushes assets non-bank; Fed balance sheet sets agency spreads; electrification/emissions add residual obsolescence risk.

## India vs global notes

mREIT/BDC structures are essentially **absent from India**; lessors sit in a different frame — check the structure, assume no analogue. Full table in red-flags detail file.

- **No mREIT:** SEBI REIT Regulations 2014 require ≥80% completed rent-generating property. Analogues (HFCs, NBFC-MFIs, securitisation) route to `nbfc.md`; RMBS nascent, NHB refinance/direct assignment/PTC dominate. US mREITs distribute ≥90% taxable income, disclose repo/haircuts/duration/CPR in 10-K/10-Q.
- **No BDC:** private credit via Category II AIFs, NBFC-ICCs, ARCs, special-situation funds, mostly unlisted/thin disclosure; listed = concentrated NBFC. US BDCs: Investment Company Act 1940, RIC tax, 150% asset coverage post-2018 (~2:1), quarterly board fair value, full schedules of investments.
- **Lessors:** NBFC-AFCs under RBI scale-based regulation, growing rental, **GIFT City IFSC** aircraft leasing (IFSCA, tax incentives), Ind-AS 116; globally IFRS 16/ASC 842, Ireland/Singapore hubs, appraised fleet values.
- **Accounting/oversight:** Ind-AS 109/116/113 plus RBI provisioning, higher-of via impairment reserve; RBI/SEBI/IFSCA vs SEC/Fed/FHFA/FINRA. ₹ crore/lakh, April–March, concall often sole utilisation/rate/residual source vs $m, calendar year, supplements.
- **Governance/distribution:** promoter/pledge/group exposure vs external-manager relationship. InvIT/REIT ≥90% net distributable cash flow; NBFC dividends per RBI CRAR/NPA criteria; US REIT/RIC ≥90% taxable plus 4% excise driving spillover.
- **Checks:** NBFC-AFC vs pure operating-lease constraint set; Ind-AS 109 reserve reconciliation; GIFT City exemption relied on and sunset — reported return may be time-limited fiscal benefit.

## Checklist

- [ ] Family confirmed (mREIT/BDC/lessor), not equity REIT/deposit-taker/fee manager; mREIT report states occupancy/WALE/NOI/cap rate/FFO/AFFO inapplicable and why.
- [ ] EV/EBITDA, net debt, D/E-as-risk, ROCE, FCF yield, current ratio, GAAP P/E deleted with reasons.
- [ ] Economic return on book each of last 5–10y; BVPS/NAV per share (not aggregate), issuance vs prevailing P/B/P-NAV.
- [ ] Coverage rebuilt (EAD/core or NII ÷ dividend) vs company definition/changes; return-of-capital share.
- [ ] mREIT: economic leverage incl. TBAs, ±100bp shock, duration gap, hedge ratio; repo tenor/concentration/haircuts/unencumbered; CPR vs premium, extension, protection delivered; agency/credit split.
- [ ] BDC: non-accruals cost and FV, PIK split; first-lien, borrower EBITDA/coverage, yield vs debt cost, leverage vs cap; 5y realised vs unrealised.
- [ ] Fees % net assets, waiver expiry, internal/external; spillover depletion; level-1/2/3 split vs market moves.
- [ ] Lessor: age/life, time and dollar utilisation, lease yield/term; 3–5y disposal vs NBV, gains % profit, assumption changes; maintenance vs growth capex; lease mix/accounting; lessee concentration/losses.
- [ ] Maturity ladder vs asset cash flows, encumbrance, undrawn facilities, unsecured access.
- [ ] P/B vs sustainable ROE or fleet NAV, adjusted book, sustainable-dividend DDM, reverse loss/residual test; cycle position and funding assumptions; peer basis explicit.
- [ ] India: wrapper (NBFC-AFC/RBI, AIF/SEBI, IFSC/IFSCA) and time-limited tax benefit identified.

## Detail Files

Open with `muse.read` when needed:

- `references/sectors/mortgage-reit-specialty-finance-detail-metrics.md` — full metric definitions, indicative ranges and why each matters; open when computing or interpreting any metric in the table above.
- `references/sectors/mortgage-reit-specialty-finance-detail-valuation-peers.md` — full valuation framework (justified P/B, adjusted book, mark observability, DDM, fleet NAV) and peer-split rationales; open when valuing or constructing/defending a peer set.
- `references/sectors/mortgage-reit-specialty-finance-detail-red-flags-cycle-india.md` — full red-flag list, cycle/structural context, India vs global table and the full checklist; open for forensic checks, cycle positioning, or India/global regulatory and disclosure detail.
