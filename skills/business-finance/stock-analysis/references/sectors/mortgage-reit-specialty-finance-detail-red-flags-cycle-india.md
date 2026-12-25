# Mortgage REITs, BDCs, equipment lessors and specialty finance — detail: red flags, cycle, India and checklist

Detail for `mortgage-reit-specialty-finance.md` — full red flags, cycle/structural context, India vs global table and checklist.

## Sector-specific red flags

- **Dividend maintained while book value per share erodes.** The defining pathology of the sector. A stable dividend and a falling BVPS means capital is being returned and called income. Compute economic return on book: if it is below the dividend yield, the payout is partially a liquidation.
- **Equity issued below book value or NAV.** Immediately and permanently dilutive to BVPS, and the standard behaviour of externally managed vehicles paid on gross assets. Check every ATM programme and follow-on against the prevailing P/B. US BDCs generally require shareholder approval to issue below NAV — watch for that proposal appearing on the proxy, it is a statement about management's intent.
- **Rising PIK share of investment income (BDC).** Booked but uncollected. Separate amendment PIK from structural PIK; a jump in amendment PIK is borrowers being restructured quietly. It flatters NII and dividend coverage precisely while credit deteriorates.
- **Non-accruals disclosed only at fair value, or the definition changing.** Demand both cost and fair-value measures. A widening gap is severity already taken; a narrowing gap with rising cost-basis non-accruals is marks that have not caught up.
- **Restructurings that reset the clock.** Amend-and-extend, covenant holidays, converting cash interest to PIK, or moving a loan into a joint venture or unconsolidated vehicle so it leaves the non-accrual line. The private-credit analogue of bank evergreening.
- **Non-GAAP earnings definitions that change, or that exclude recurring items.** "Distributable earnings", "core EPS" and "earnings available for distribution" are company-defined. If the definition changed in the period where coverage would otherwise have broken, that is the finding. Rebuild it yourself from the income statement every time.
- **Falling hedge ratio, lengthening duration gap, or a hedge book concentrated in short-dated instruments rolled quarterly.** Management taking an undisclosed rate view with shareholder book value. The disclosed rate-shock table is the check.
- **Repo concentration, shortening tenor, or rising haircuts.** Fewer counterparties, more overnight funding, more encumbered assets, shrinking unrestricted cash. This is the pre-margin-call configuration; it develops over weeks, not years.
- **Leverage rising into a spread-widening environment.** Buying more of an asset whose price is falling, funded by borrowings whose haircuts are rising, is how forced sellers are created.
- **Level-3 marks that do not move when observable markets do.** Compare the reported mark trajectory against public credit indices or agency MBS spreads. Stale marks are a solvency question, not a presentation quibble.
- **Third-party valuation coverage narrowed.** BDCs disclose what proportion of the portfolio was reviewed by an independent valuation firm. A falling proportion, or a change of valuation provider, deserves an explanation.
- **Fee waivers supporting dividend coverage, with a stated expiry.** Model the post-waiver quarter explicitly. Also watch incentive fees accrued on unrealised gains that later reverse without clawback.
- **Realised losses persistently exceeding unrealised write-ups (BDC).** The marks were optimistic and are being validated downward at exit. Track cumulative realised vs unrealised over 5 years — this is the single best test of whether a manager's NAV is honest.
- **Lessor: depreciation policy changes, extended useful lives, raised residual assumptions.** Boosts current profit and defers a loss to disposal. Also watch for impairments concentrated in one "clean-up" year.
- **Lessor: disposal gains carrying an outsized share of pre-tax profit,** or a fleet being sold faster than it is replaced. Earnings from shrinking the earning base.
- **Lessor: high time utilisation with falling dollar utilisation,** or lease renewals repeatedly at rates below expiring ones. Volume held by price concession.
- **Concentration.** Top-5 lessee, top-5 borrower or top-3 repo counterparty concentration. In this sector one counterparty failure is a capital event, not a bad quarter.
- **Related-party and affiliate transactions.** Assets bought from or sold to an affiliate of the external manager, co-investments alongside manager-affiliated funds, or servicing paid to a related entity. Read the related-party note in full, every year.
- **A structurally wide discount to book that never closes.** Often correct: the market is saying it does not believe the NAV, or that the fee load consumes the return. Do not treat persistent 0.6–0.7x P/B as automatic upside without identifying what would change.

## Cycle and structural context

**Rates drive mREITs; credit drives BDCs; capex and asset prices drive lessors.** Get the dominant driver right before scoring anything else.

**The rate cycle.** Rising short rates lift repo cost immediately while asset yields reprice slowly, compressing spread; the hedge book is what determines whether book value survives. Curve shape matters directly — an inverted curve is structurally hostile to a borrow-short-lend-long model, and steepening is the sector's classic recovery trade. Falling rates trigger refinancing waves: premium MBS prepay away and reinvestment happens at lower yields, so a rate cut is not unambiguously good news. Spread widening independent of rates (2020, 2022) hits book value even in a fully rate-hedged agency book, which is why spread duration must be tracked separately from rate duration.

**The credit cycle.** Private credit deteriorates with a long lag and in a specific sequence: borrower interest coverage falls, then amendment PIK rises, then watchlist ratings migrate, then non-accruals appear, then realised losses print. By the time non-accruals are visible the underwriting decision was made two to four years earlier. Floating-rate BDC books gain yield when rates rise but simultaneously squeeze borrower coverage — the yield benefit and the credit damage arrive from the same event, and analysts routinely score only the first.

**The equipment cycle.** Utilisation and lease rates are pro-cyclical and track construction, freight, air traffic or industrial capex. New-build supply is the swing variable and has long lead times, so gluts persist. Residual values are correlated with new equipment prices, so an inflationary period lifts used values and flatters disposal gains — a transient benefit that reverses. Sale-leaseback volume is a useful read on how tight financing conditions are for the lessee industry.

**Funding-market access is the survival variable in all three.** These vehicles cannot function without continuous access to repo, ABS, revolvers or unsecured bonds. Every crisis in this sector — 2008, March 2020, the 2022 UK LDI episode's second-order effects — was a funding event that became a solvency event through forced selling. Score unencumbered liquidity, undrawn committed facilities and the maturity ladder as risk metrics of first order.

**Structural shifts to weigh explicitly.** Private credit's decade-long expansion has compressed spreads and loosened documentation (covenant-lite is now the norm in the upper middle market), so today's yields are being earned on weaker structures than a decade ago — the loss experience of the last cycle is not a good guide. Non-traded perpetual BDCs have absorbed enormous retail inflows, changing both competition for deals and redemption dynamics. Bank retrenchment under Basel III endgame keeps pushing assets toward non-bank balance sheets. For mREITs, the Fed's balance-sheet trajectory sets agency MBS spreads directly. For lessors, fleet electrification and emissions rules create a new class of technological obsolescence risk in residual values.

## India vs global notes

The mortgage-REIT and BDC structures are essentially **absent from India**; the lessor and specialty-finance families are present but sit inside a different regulatory frame. Do not assume an Indian analogue exists — check the actual structure first.

| Dimension | India | US / global |
|---|---|---|
| Mortgage REIT equivalent | No listed mREIT structure. Indian REIT regulations (SEBI REIT Regulations, 2014) require at least 80% of value in **completed, rent-generating property** — a mortgage-securities vehicle cannot qualify. The closest analogues are HFCs, NBFC-MFIs and securitisation vehicles under RBI rules, which route to `references/sectors/nbfc.md`. RMBS is nascent; NHB refinance and direct assignment / PTC pools dominate | US mREITs elect REIT status under the Internal Revenue Code, distribute ≥90% of taxable income, file 10-K/10-Q with the SEC, and disclose repo, haircuts, duration gap and CPR in quantitative detail |
| BDC equivalent | No BDC regime. Private credit reaches borrowers through Category II AIFs, NBFC-ICCs, ARCs and special-situation funds — mostly unlisted, so NAV, non-accruals and PIK disclosure are far thinner. Where a listed vehicle exists, treat it as an NBFC with a concentrated book | BDCs are regulated under the Investment Company Act of 1940, taxed as RICs, statutorily capped near 2:1 leverage (150% asset coverage after the 2018 change), must value the portfolio at fair value quarterly under board oversight, and file detailed schedules of investments naming every position |
| Lessor / rental regime | Equipment financing largely through NBFC-AFCs (asset finance companies) under RBI scale-based regulation; growing construction-equipment and industrial rental, and a large aircraft-leasing push through **GIFT City IFSC** with IFSCA as regulator and tax incentives. Ind-AS 116 governs lease accounting | Aircraft, container, railcar and general-equipment lessors under IFRS 16 / ASC 842; Ireland and Singapore are the traditional aircraft-leasing hubs; appraised fleet values from recognised appraisers are a market standard |
| Accounting | Ind-AS (IFRS-converged): Ind-AS 109 for ECL on financial assets, Ind-AS 116 for leases, Ind-AS 113 fair-value hierarchy. RBI provisioning norms run alongside Ind-AS for NBFCs, and the higher of the two applies via an impairment reserve | US GAAP with CECL for loans; ASC 820 fair-value hierarchy; fair-value option common in mREITs; IFRS 9 ECL elsewhere |
| Regulators | RBI (NBFCs, securitisation, ARC), SEBI (REITs/InvITs, AIFs, listing and disclosure), IFSCA (GIFT City leasing and finance) | SEC (registration, 10-K, proxy, closed-end fund rules), Fed/FHFA (agency MBS market structure), FINRA for distribution |
| Units and reporting | ₹ crore and lakh; fiscal year April–March; quarterly results plus investor presentation and concall — the concall is often the only source for utilisation, lease-rate and residual commentary | $ millions; calendar year common; 10-K/10-Q plus supplemental packages containing CPR, duration, haircuts, schedule of investments, non-accrual and PIK detail |
| Ownership | Promoter holding, pledged-share disclosure and group-company exposure are central governance checks; related-party lending within a promoter group is a recurring failure mode | Widely held; the external manager relationship (and its ownership) is the equivalent governance focus |
| Distribution rules | InvITs/REITs must distribute ≥90% of net distributable cash flows (SEBI); NBFCs have no such mandate and dividends are subject to RBI's dividend-payout criteria linked to CRAR and NPA levels | US REITs ≥90% of taxable income; RICs (including BDCs) ≥90% to avoid entity-level tax, with a separate 4% excise-tax calculation that drives spillover management |

**India-specific checks:** for an Indian leasing or asset-finance company, confirm whether it is an NBFC-AFC under RBI scale-based regulation (and therefore subject to RBI provisioning norms, CRAR requirements and dividend-payout eligibility criteria), or a pure operating-lease company outside it — the constraint set differs entirely. Check the Ind-AS 109 impairment reserve reconciliation. For GIFT City aircraft-leasing entities, understand which tax exemption is being relied on and its sunset date, because a large part of the reported return may be a time-limited fiscal benefit rather than operating economics.

## Checklist

- [ ] Confirm the family: mortgage REIT, BDC/private credit, or lessor — and confirm it is *not* an equity REIT, a deposit-taker or a fee-based asset manager. Route away if so.
- [ ] For any mortgage REIT, state explicitly in the report that occupancy, WALE, same-store NOI, cap rates, FFO and AFFO are inapplicable, and why.
- [ ] Delete EV/EBITDA, net debt, D/E-as-risk-score, ROCE, FCF yield, current ratio and reported P/E from the analysis; say why.
- [ ] Compute economic return on book: (change in BVPS + dividends per share) ÷ opening BVPS, for each of the last 5–10 years.
- [ ] Track BVPS/NAV per share, not aggregate equity; check every equity issuance against the prevailing P/B or P/NAV.
- [ ] Rebuild dividend coverage yourself: EAD or core EPS (mREIT) / NII per share (BDC) ÷ dividend per share. Compare to the company's own non-GAAP definition and note any change to that definition.
- [ ] Check the tax character of distributions — how much is return of capital?
- [ ] mREIT: measure stated *and* economic leverage (include TBA notional); read the disclosed ±100 bp rate-shock table; compute the duration gap and hedge ratio.
- [ ] mREIT: map repo tenor, counterparty concentration, haircuts by collateral type, and unencumbered assets as % of equity.
- [ ] mREIT: check CPR against the portfolio's carrying premium/discount; assess extension risk and prepayment protection actually delivered.
- [ ] mREIT: split agency vs credit exposure and never compare across that line.
- [ ] BDC: take non-accruals at **both** cost and fair value; track the gap and the trend.
- [ ] BDC: compute PIK as % of total investment income; split structural from amendment PIK.
- [ ] BDC: check first-lien share, borrower EBITDA size, borrower interest coverage, portfolio yield vs cost of debt, and leverage against the statutory cap.
- [ ] BDC: compare cumulative realised losses against cumulative unrealised write-ups over 5 years.
- [ ] BDC/mREIT: quantify the fee load as % of net assets; identify any fee waiver and model its expiry; check internal vs external management.
- [ ] Check spillover / undistributed taxable income and whether it is being depleted.
- [ ] Report the level-1/2/3 fair-value split and test whether level-3 marks moved with observable markets.
- [ ] Lessor: fleet size, age vs economic life, time utilisation *and* dollar utilisation, lease yield, average remaining lease term.
- [ ] Lessor: 3–5 year history of disposal proceeds vs net book value; disposal gains as % of pre-tax profit; any change to useful life or residual assumptions.
- [ ] Lessor: split maintenance capex from growth capex; confirm the fleet is being replaced, not run down.
- [ ] Lessor: operating vs finance lease mix and the accounting treatment; lessee concentration and credit loss experience.
- [ ] All: map the debt maturity ladder against asset cash flows; check encumbrance, undrawn committed facilities and unsecured market access.
- [ ] Value on P/B vs sustainable ROE (mREIT, BDC) or fleet NAV / replacement value (lessor); re-strike an adjusted book with your own marks.
- [ ] Run a DDM on a *sustainable* dividend, and a reverse test: what loss rate or residual value does today's price imply?
- [ ] State where in the rate, credit and equipment cycle this sits, and what funding-market conditions are assumed.
- [ ] Peer set: same asset family, leverage regime, capital-structure seniority, management structure and accounting regime — stated explicitly.
- [ ] India: confirm the regulatory wrapper (NBFC-AFC under RBI, AIF under SEBI, IFSC entity under IFSCA) and whether any reported return is a time-limited tax benefit.
