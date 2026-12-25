# Mortgage REITs, BDCs, equipment lessors and specialty finance — detail: valuation and peers

Detail for `mortgage-reit-specialty-finance.md` — full valuation framework and peer-split rationales.

## How to value companies in this sector

Value the **equity directly, against the asset base it owns**. Every enterprise-value method is structurally inapplicable, and every earnings multiple applied to mark-driven profit is noise.

**Primary for mREITs and BDCs — price-to-book / price-to-NAV, regressed against sustainable ROE.** These are portfolios of financial assets carried close to fair value, so book value is a genuine estimate of what the equity owns, not a historic-cost relic. The multiple is not a free parameter — it follows the same warranted-multiple logic used for banks:

> **Justified P/B = (sustainable ROE − g) ÷ (COE − g)**

In practice, run a cross-sectional scatter of P/B against economic return on equity (mREITs) or against NII return on NAV net of fees (BDCs) across a tight peer set, and explain the residual with hedge discipline, funding quality, non-accrual history, fee load and management track record. A persistent discount to book is usually the market pricing (a) future book erosion, (b) the fee drag of external management, or (c) disbelief in the marks — decide which before calling it cheap.

**Adjusted book value.** For credit mREITs and BDCs, reported book contains marks you may not accept. Re-strike NAV by: haircutting level-3 assets to observable proxies where they exist; applying your own severity to non-accruals and watchlist loans; deducting the capitalised value of any fee-waiver subsidy; and deducting preferred stock at liquidation preference, not carrying value. Two vehicles at 0.85x reported NAV can be at 0.80x and 1.05x adjusted.

**Mark observability is a valuation input, not a footnote.** Agency MBS are level 1/2 with deep, screen-quoted markets — the book value is close to a fact. Non-agency, whole loans, bridge loans and BDC private credit are level 3, valued by model or by a third-party valuation firm engaged by the manager. Report the level-1/2/3 split explicitly and apply a wider valuation range to level-3-heavy books. A vehicle whose marks barely moved through a quarter when public credit spreads widened 100 bps is telling you the marks are stale, not that the portfolio is resilient.

**Dividend discount models — appropriate here, with care.** These are pass-through vehicles by construction (US REITs and RICs must distribute the large majority of taxable income), so a DDM is one of the few cash-flow models that genuinely fits. Use a *sustainable* dividend — coverage-adjusted, with the fee waiver removed and PIK income excluded — not the trailing declared one.

**Lessors — NAV / replacement-value based.** Build a fleet NAV: independent appraised or market value of the equipment by type and vintage, less net debt, less lease-liability and maintenance obligations, plus the value of the contracted lease book. Cross-check against price-to-tangible book, and against the private-market transaction values for comparable assets (aircraft and container sale-leaseback pricing is observable). Replacement cost matters because new-build cost sets the ceiling on lease rates: when equipment prices rise, an existing fleet is worth more and lease rates follow. For lessors with a genuine operating-services business bolted on, value that separately on operating metrics and sum the parts.

**Cross-checks.** Economic return on book over 3, 5 and 10 years versus the sector — the cleanest management scorecard available. Dividend coverage by EAD or NII. Implied credit loss: solve for the cumulative portfolio loss rate the current price implies and test it against the vehicle's own worst historical experience. For lessors, implied residual value: solve for the disposal proceeds assumption embedded in today's price.

**Do not use:** EV/EBITDA, EV/Sales, EV/EBIT, net debt or Debt/EBITDA, FCF yield, any WACC-discounted enterprise cash-flow model, P/E on reported GAAP EPS, PEG, and — for mortgage REITs — FFO, AFFO, cap rates, NOI multiples or any per-square-foot measure.

## Peer set construction

A valid comparable shares the **asset class, funding model, leverage regime and management structure**. The label "REIT", "credit fund" or "leasing company" is not a peer set.

**Splits that must never be mixed:**

- **Mortgage REITs vs equity REITs.** Different assets, different risks, different metrics, different multiples. This is the primary mis-route this playbook exists to prevent. They share only a tax regime.
- **Agency mREITs vs credit/hybrid mREITs vs commercial mREITs.** Agency: 6–9x leverage, no credit risk, rate and prepayment risk. Credit/hybrid: 1–4x, real default risk, wider haircuts. Commercial: originating balance-sheet loans against buildings, CECL reserving, office and construction concentration. Three distinct businesses; a common P/B scatter across them is meaningless.
- **BDCs vs equity/venture asset managers vs banks.** A BDC deploys its own balance sheet; a manager earns fees on other people's capital and belongs in `holdco-assetmgr.md`.
- **Internally vs externally managed vehicles.** The fee drag is worth a large and persistent multiple gap. Never explain that gap away as "cheapness".
- **Upper-middle-market vs lower-middle-market BDCs.** Borrower EBITDA size drives loss severity, covenant quality and yield; a $100m-EBITDA-borrower book and a $15m one have different loss distributions at the same stated yield.
- **First-lien senior-secured BDCs vs junior/mezzanine/CLO-equity vehicles.** Same wrapper, opposite position in the waterfall.
- **Long-lived asset lessors (aircraft, rail, containers, marine) vs short-cycle rental (general equipment, construction, industrial tools).** Long-lived: 10–25 year assets, contracted lease terms, residual bets over decades, capital-markets funded. Short-cycle: 3–8 year assets, day/week rate exposure, utilisation-driven, priced off construction activity. Different volatility, different multiples.
- **Operating lessors vs finance lessors.** An operating lessor holds residual risk on its balance sheet; a finance lessor has effectively made a loan and belongs closer to `references/sectors/nbfc.md`. The accounting differs (Ind-AS 116 / IFRS 16 / ASC 842) and so does the risk.
- **Listed BDC vs non-traded/perpetual private BDC.** Non-traded vehicles have different fee structures, redemption gates and NAV-striking processes; their marks are not disciplined by a traded price.

**Also align:** rate and credit regime (a 2021 comparison against a 2024 one compares different worlds); accounting regime (US GAAP with CECL vs IFRS 9 vs Ind-AS); fiscal year end; leverage policy as *stated by management*, not just as observed; hedging philosophy; and size, since scale drives repo access, unsecured bond market access and funding cost directly.

Aim for 5–8 peers. State the basis explicitly, and benchmark every metric twice — against peers *and* against the company's own record through at least one full rate or credit cycle.
