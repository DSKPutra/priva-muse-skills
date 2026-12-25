# Balance Sheet Detail — Adjusted Debt, Cash Proof, Leverage, Maturity, Coverage, Covenants, Liquidity

Detail for `04-balance-sheet-and-cashflow.md` §§0–7. Open when running the sector gate, building adjusted net debt, proving cash, or computing leverage, maturity, coverage, covenant or liquidity metrics. Bands are indicative; peer set and own history override.

## 0. Sector gate — where this toolkit is undefined or inverted

Run this gate first. For several sectors the standard ratios below are not merely different, they are meaningless, and computing them produces confidently wrong conclusions.

| Sector | What breaks | Use instead |
|---|---|---|
| Banks (NSE/BSE and US) | Debt is raw material, not risk. Debt/equity of 8–12x is normal. Current ratio, CCC, working capital and FCF are undefined — deposits are funding, loans are assets | CET1 / CRAR, GNPA and NNPA, provision coverage, slippage and credit cost, CASA mix, LCR/NSFR, ALM bucket gaps, restructured book |
| NBFCs / HFCs (India) | Same as banks plus acute asset-liability risk; leverage *is* the business model | Tier-1 and CRAR, ALM mismatch in the ≤1-year bucket, borrowing mix (bank lines vs CP vs NCD vs securitisation), incremental cost of funds, Stage-3 assets, liquidity buffer |
| Insurers | No revenue-driven working capital; float is a liability that funds the asset book | Solvency ratio (IRDAI floor 1.5x), VNB and VNB margin, embedded value, persistency, combined ratio (general), reserve adequacy |
| REITs / InvITs / real-estate developers | High leverage is structural; depreciation is non-economic so EPS and FCF mislead; developer inventory is land and WIP, so DIO in the hundreds or thousands of days is by design | LTV against asset value (SEBI caps REIT/InvIT leverage), FFO and AFFO in place of FCF, WALE, interest cover; for developers net debt vs pre-sales collections and collections vs completion |
| Miners, E&P, heavy capex build-outs | FCF is negative by design during a build; net debt/EBITDA measured at a commodity peak understates leverage by a wide margin | Leverage at a mid-cycle price deck, reserve life and replacement, committed vs discretionary capex, cost-curve position, coverage at trough prices |
| Regulated utilities | High leverage is permitted and priced by the regulator | FFO/net debt, regulated asset base and allowed return, tariff and true-up mechanics, ring-fencing at the opco |
| Airlines, shipping, retail chains | Lease-adjusted debt dominates reported debt; negative working capital is a feature, not a warning | Lease-adjusted net debt/EBITDAR, fixed-charge cover, months of liquidity, fleet/vessel age, off-balance commitments |

If the company sits in one of these, stop, open the matching file in `references/sectors/`, and use this file only for the parts that survive: cash quality, contingent liabilities, related-party exposure, promoter pledge, distress signals.

---

## 1. Build the economic debt figure before computing any ratio

Headline "borrowings" understates what the company owes at almost every leveraged company. Compute an **adjusted net debt** first, then feed *that* into every leverage and coverage ratio below. Show the bridge in your output so a reader can disagree with one line rather than with the conclusion.

Start with gross borrowings (short-term + long-term + current maturities of long-term debt) and add:

- **Lease liabilities** (Ind-AS 116 / IFRS 16 / ASC 842). On balance sheet for lessees post-adoption, but confirm they are inside your debt figure and that EBITDA is on the same basis. US GAAP operating leases sit on the balance sheet yet keep rent inside operating expense, so an IFRS/Ind-AS retailer shows structurally higher EBITDA than a US GAAP peer with identical economics. See `14-accounting-comparability.md`.
- **Net pension / post-retirement deficit** (projected benefit obligation minus plan assets, plus OPEB). A senior, non-negotiable claim ranking ahead of equity.
- **India — gratuity and leave encashment (Ind-AS 19).** Frequently *unfunded*, or only partly funded through an LIC group policy. Read the employee-benefits note for the defined-benefit obligation, fair value of plan assets, funded status, discount rate (usually pegged to the G-sec curve), and the salary-escalation and attrition assumptions. An unfunded gratuity obligation in a labour-heavy business is real debt with no offsetting asset, and it grows with the wage bill.
- **Reverse factoring / supply-chain finance / channel financing** balances sitting inside trade payables. This is bank debt wearing a payables costume: reclassify it to debt and reverse the corresponding CFO benefit. US filers must disclose supplier-finance programme obligations and a rollforward (ASU 2022-04); IFRS and Ind-AS filers disclose carrying amounts and terms under the IAS 7 / IFRS 7 amendments. If the programme exists and the disclosure is thin, that is itself a finding.
- **Securitised or factored receivables sold with recourse.** Off the balance sheet, still your credit risk. India: "bills discounted with recourse" is normally disclosed under contingent liabilities rather than debt.
- **Financial guarantees given** — to subsidiaries, JVs, associates, and in India critically to promoter-group entities. Probability-weight them, but never at zero: a guarantee to a weaker group company is a call option written against your equity.
- **Written puts over minority interests (NCI puts).** Common in Indian group structures and in partially acquired subsidiaries — the parent has contracted to buy out a minority at a formula price or on a fixed date. It is a dated cash obligation with debt-like seniority, often disclosed only in the financial-instruments note.
- **Preference shares, perpetual and hybrid instruments, compulsorily convertible instruments, PIK and toggle notes.** Classify by economics, not label: anything with mandatory redemption or a cash coupon that cannot be deferred without consequence is debt. PIK and toggle notes flatter coverage while compounding principal.
- **Customer advances and deferred revenue are *not* debt** — they are interest-free funding and a sign of strength — but note them separately so the reader sees why net debt is low.

Then subtract cash, but only cash genuinely available. Deduct restricted cash, margin money and deposits pledged against letters of credit or guarantees, cash trapped in subsidiaries that cannot upstream it (minority-held or capital-controlled), and cash at consolidated entities the parent cannot reach. **Do not net cash you have not proved (§2).**

Finally, note **structural subordination**: where does the debt sit? A thin listed holdco servicing debt out of dividends from operating subsidiaries that have their own lenders is far riskier than the consolidated ratio implies. This applies to Indian promoter holdcos and US parent/opco structures alike — see `references/sectors/holdco-assetmgr.md`.

---

## 2. Prove the cash is real

Every leverage ratio that nets cash is only as good as the cash. This is the highest-severity test in the file, because fake or encumbered cash is the defining feature of the largest accounting frauds of the last three decades — and the standard ratio toolkit quietly assumes the cash line is true.

Run the **interest-income reconciliation**: implied yield = interest and investment income ÷ average cash and short-term investments. Compare it against prevailing deposit and money-market rates for that currency and period (India: bank FD and liquid-fund yields; US: T-bill and money-market yields). A large cash pile earning implausibly little is cash that is fake, pledged, restricted, parked non-interest-bearing at a related-party bank, or simply not there.

Then ask the structural questions:

- **Why does it carry large gross cash and large gross debt at the same time?** There are legitimate answers — regulatory requirements, working-capital seasonality, prefunding a maturity, jurisdictional trapping. There is also one very common illegitimate answer. Make management's explanation explicit and test it against the arithmetic: if the company pays 9% on debt while earning 3% on cash, the negative carry must appear in the P&L and must be justified by something.
- **Where is it held?** Small, obscure, offshore or related-party banks are a flag; so is concentration in a single unrated institution.
- **Is it pledged?** India: check CARO, the margin-money and "deposits with maturity over 12 months" split in the cash note, and charges filed with the MCA/ROC. US: the debt footnote and the restricted-cash reconciliation required under ASU 2016-18.
- **India-specific corroboration.** CARO 2020 requires the auditor to report on short-term funds applied to long-term purposes, loans and advances to related parties, whether the company is a declared wilful defaulter, and diversion of funds. It is the cheapest forensic evidence available on an Indian filer. Also check rating actions — a CRISIL/ICRA/CARE rating moved to "Issuer Not Cooperating" is a serious signal, as is any SEBI-mandated disclosure of default to the exchanges.
- **US-specific corroboration.** Item 9A internal-control conclusions and any disclosed material weakness in treasury or cash; auditor changes and dismissals (8-K Item 4.01); going-concern language under ASC 205-40.

If the cash cannot be corroborated, run every ratio on **gross** debt as well as net, and lead with the gross figure. State that you did and why.

---

## 3. Leverage and capital structure

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Net debt / EBITDA | Adjusted net debt (§1) ÷ trailing EBITDA; use mid-cycle EBITDA for cyclicals | <2x comfortable; 2–3x manageable; >4–5x stretched outside utilities, REITs and infra | The single most-watched gauge by lenders and rating agencies; it sets refinancing terms |
| Gross debt / EBITDA | Same, without netting cash | Within ~0.5–1x of net for a normally financed firm | Exposes leverage masked by cash that is restricted, trapped or unproven |
| Debt / equity | Adjusted debt ÷ shareholders' funds (India: net worth — watch revaluation reserves) | 0–1x for most non-financials; sector-bound | Shows how much of the asset base creditors funded; the classic Indian screening ratio |
| Debt / total capital | Debt ÷ (debt + equity) | <50% typical for non-financials | Less distorted than D/E when equity is small, negative or buyback-depleted |
| Net debt / (EBITDA − capex) | Uses the cash left after sustaining spend | Materially higher than net debt/EBITDA in capital-heavy names | Capital-intensive firms cannot service debt out of EBITDA they are obliged to reinvest |
| Net debt / FCF (years) | Adjusted net debt ÷ FCF | <4–5 years comfortable for a stable business | Answers "how long to repay out of real cash" without EBITDA's fictions |
| Tangible net worth test | Equity − goodwill − intangibles | Positive | Negative tangible net worth, whether from goodwill or buybacks, can trip net-worth covenants |

**How to read it.** Leverage magnifies both outcomes: a moderately geared firm survives a downturn, an over-geared one is forced into distressed asset sales, dilutive rescue equity or restructuring exactly when conditions are worst. Two refinements change conclusions more often than the level does. First, compute leverage on **mid-cycle** EBITDA for anything cyclical — leverage measured at a commodity, property or freight-rate peak is a trap. Second, ask *why* leverage moved: debt raised to fund capacity that will earn a return is a different signal from debt raised to fund buybacks, dividends or acquisitions, even at an identical ratio.

**Red flags:** net debt/EBITDA rising while EBITDA is flat or falling; D/E far above the peer set with no structural reason; leverage that only looks acceptable after netting unproven cash; management quoting leverage on credit-agreement "adjusted EBITDA" rather than reported EBITDA.

---

## 4. Maturity profile and refinancing risk

A solvent company can still fail if it cannot refinance. This is a *timing* risk independent of profitability, and it is where otherwise healthy businesses die.

Pull the maturity ladder. **US:** the long-term debt footnote and the credit agreements filed as exhibits — the old contractual-obligations table was dropped from Item 7, so do not look for it there. **India:** the borrowings note, the repayment-terms schedule, and the Ind-AS 107 liquidity-risk maturity table in the financial-instruments note.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Near-term maturity cover | (Cash + undrawn committed facilities + 12m projected FCF) ÷ debt due within 12–24 months | >1.5x | Below 1x the company must access markets to survive, on the market's terms |
| Short-term debt share | (Current borrowings + current maturities) ÷ total debt | <25–30% for a non-financial | Short-dated funding of long-dated assets is the classic liability mismatch |
| Weighted-average maturity | Σ(principal × years to maturity) ÷ total principal | >3–4 years for an investment-grade-type profile | Longer tenor buys time through a closed funding window |
| Maturity-wall test | Largest single-year maturity ÷ annual FCF | <2–3x | Identifies the specific year that decides the equity |
| CP / revolver dependence | Commercial paper + revolver drawings ÷ total debt | Low and stable | CP markets shut fastest and with no warning; rollover is not a right |
| Refinancing gap | Weighted-average existing coupon vs current new-issue yield for that rating and tenor | Small | A wide gap is an interest-cost step-up that today's P&L does not show |

**Structure matters as much as size.** Split the book by fixed vs floating (and how much floating is hedged), by currency (is FX debt matched by FX revenue or a natural hedge, or would a currency move be a solvency event?), and by secured vs unsecured/subordinated (how much of the asset base is already pledged — if most assets are encumbered there is no collateral left to raise against, and unsecured creditors and equity are structurally subordinated). India: check the charge register, promoter guarantees on company debt, and short-tenor FX exposure via buyer's credit and packing credit.

**Red flags:** a maturity wall inside 12–24 months exceeding available liquidity; continuous CP rollover funding long-life assets; unhedged floating exposure into a tightening cycle; FX debt at a business with no FX revenue; an average coupon far below current market.

---

## 5. Coverage: can it service what it owes

Leverage sizes the obligation; coverage tells you whether the business generates enough to carry it. Compute both earnings-based and cash-based coverage — the gap between them is itself the finding.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Interest coverage (TIE) | EBIT ÷ interest expense | >4x comfortable; 2–3x fragile; <1.5x distressed | The standard first screen; below ~2x a modest earnings dip breaches covenants |
| EBITDA / interest | EBITDA ÷ interest expense | >4–6x | Useful for capital-heavy firms, but ignores the capex they are obliged to fund |
| (EBITDA − capex) / interest | Strips sustaining investment before testing coverage | >2x | The honest version for asset-heavy businesses |
| Cash interest coverage | CFO before interest ÷ cash interest paid | >3x | Cash pays interest; accounting EBIT does not |
| Fixed-charge coverage | (EBIT + lease expense) ÷ (interest + lease expense + preference dividends) | >1.5–2x | The only fair measure where leases and preferreds are large — retail, airlines, shipping |
| DSCR | (CFO − capex) ÷ (interest + mandatory principal amortisation) | >1.2–1.5x | What project lenders and Indian banks actually test; India: Schedule III requires DSCR in the ratios note |
| FCF / total debt | FCF ÷ adjusted gross debt | >15–20% is strong | The deleveraging speed the equity story is implicitly relying on |

**Always stress-test.** Recompute coverage under (a) a 20–30% fall in CFO and (b) the floating book repricing to current market plus the refinancing gap from §4. Coverage that survives only in a peak year is not coverage. Watch for capitalised interest flattering reported interest expense, and for covenants written on an adjusted EBITDA that bears little relation to cash.

---

## 6. Covenants and headroom

Covenants are the tripwires between distress and default. A company can be paying every bill on time and still lose control of its own restructuring.

Where to read them. **US:** credit agreements and indentures filed as exhibits on EDGAR; amendments and waivers appear as 8-K Item 1.01, acceleration as Item 2.04. EDGAR full-text search for phrases like "Consolidated Leverage Ratio" or "Fixed Charge Coverage Ratio" inside the filer's exhibits works well. **India:** the borrowings note and terms-and-conditions disclosure, the sanction terms summarised in the annual report, any disclosure of breach or waiver, and the mandatory disclosure of payment default to the exchanges.

What to compute and watch:

- **Headroom %** on each maintenance covenant: (limit − current metric) ÷ limit, plus the EBITDA decline that would breach it. Headroom under ~15–20%, or an EBITDA cushion under ~20%, means one weak quarter hands the keys to lenders.
- **Which EBITDA definition the covenant uses.** Credit-agreement EBITDA typically permits add-backs — run-rate synergies, "exceptional" items, pro-forma acquisition contributions — that reported EBITDA does not. Comfortable covenant headroom alongside poor reported cash conversion tells you the covenant is not binding on reality.
- **Springing covenants** that apply only above a revolver-utilisation threshold. They bite precisely when the revolver is being drawn, i.e. in stress.
- **Cross-default and cross-acceleration chains**, change-of-control puts, material-adverse-change clauses, and rating-linked triggers (coupon step-ups, collateral posting).
- **Waiver and amendment history.** Repeated waivers are not a technicality — they are a disclosed loss of negotiating position, and they usually arrive with higher pricing, new security, and restrictions on dividends and capex.
- **Covenant-lite is not safety.** It removes the early warning and defers the reckoning to the maturity wall.

---

## 7. Liquidity ratios, facilities and runway

Ratios are a screen; **absolute accessible liquidity** decides whether a shock is survived.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Current ratio | Current assets ÷ current liabilities | >1.2–1.5 for industrials; retailers and QSR legitimately run below 1 | First-order near-term payment risk; India: Schedule III requires disclosure with an explanation of any >25% YoY change |
| Quick (acid-test) ratio | (Current assets − inventory − prepaids) ÷ current liabilities | ~1 | Strips the least liquid and most over-stated current asset |
| Cash ratio | (Cash + marketable securities) ÷ current liabilities | 0.2–0.5 typical, sector-bound | The worst-case view; immune to receivable and inventory optimism |
| Total available liquidity | Unrestricted cash + undrawn **committed** facilities | ≥12 months of fixed obligations plus committed capex | Absolute rupees or dollars, not ratios, determine survival |
| Revolver utilisation | Drawn ÷ total facility | Low; a fully drawn revolver means the backstop is spent | Heavy drawing is a late-stage distress signal |
| Cash runway (loss-makers) | Unrestricted cash ÷ average quarterly burn | >18–24 months, or a fully funded plan | Runway dictates the timing and price of the next dilution |
| Defensive interval | Liquid assets ÷ daily operating cash expenses | >90 days | Days of survival assuming zero receipts |

Check whether facilities are **committed** (a genuine backstop) or **uncommitted / repayable on demand**. India: most working-capital cash-credit and overdraft limits are repayable on demand and reviewed annually — do not count them as committed liquidity, and watch the drawing power fall when the receivable and inventory base securing them deteriorates. Check facility expiry against the maturity ladder: a revolver expiring before the bond it is meant to backstop is not a backstop.

**Red flags:** current ratio below 1 in a business that does not collect before it pays; liquidity ratios that look adequate only because of slow-moving inventory or doubtful receivables; a large share of "cash" restricted, pledged or trapped; runway under ~12 months with equity markets closed; going-concern emphasis in the audit report.
