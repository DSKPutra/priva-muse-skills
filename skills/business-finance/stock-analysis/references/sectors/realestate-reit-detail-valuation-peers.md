# Real estate / REIT / InvIT — valuation and peer sets in full

Detail for `realestate-reit.md`: full developer NAV build, REIT cap-rate/yield framework, InvIT finite-life IRR, and peer-set splits. Open when building a valuation or defending a peer set.

There is no single multiple. Three sub-sectors, three frameworks, and P/E belongs to none of them.

### Developers — NAV / sum-of-the-parts is primary

Build bottom-up, project by project:

1. Forecast each **ongoing project's** remaining cash flows: remaining collections less remaining construction, approvals, marketing, tax and interest.
2. Do the same for the **planned pipeline** on assumed launch dates, haircut for approval risk.
3. Discount at a project-appropriate rate — India roughly 12–15% real; developed markets WACC or 8–12% depending on risk.
4. Value the **unlaunched land bank** at either a per-acre market rate or a heavily discounted NPV. Land under MOU/LOI or without approvals gets a severe haircut or zero.
5. Add the **capitalised value of annuity/rental assets** at an appropriate cap rate.
6. Subtract **net debt** and the **NPV of corporate overheads**.

That is NAV. Indian listed developers have historically traded between roughly 0.6x NAV at cycle troughs and 1.5–2.0x at peaks. The premium is justified by brand, execution speed and business-development capability — NAV assumes only one turn of the land, whereas a developer that reliably converts fresh land into 25%+ margin projects compounds. Judge the premium against evidence of that conversion, not against reputation.

**Secondary cross-checks:** EV / GDV of the pipeline; market cap / annual pre-sales (Indian large caps have traded roughly 2–5x); price per sq ft of embedded saleable area vs physical market prices; EV / embedded EBITDA; replacement cost and land value per acre for land-heavy legacy names.

**Do not use:** P/B (historic-cost land). P/E is defensible only where revenue recognition has stabilised and the mix is annuity-heavy, and even then cross-check against NAV.

### REITs — FFO/AFFO multiples, cap rates and NAV, in that order

The working multiples are **P/FFO and P/AFFO** (developed markets: office historically 12–18x FFO, industrial and data centres far higher, with wide dispersion by property type and cycle) and EV/EBITDA. Above both sits the **cap rate framework**: value = stabilised NOI ÷ cap rate, with the cap rate taken from actual private transactions in the same micro-market and asset grade.

Then compute the **implied cap rate** from the market price and compare it to the private-market cap rate. That gap is the entire public-versus-private arbitrage and the single best sanity check on whether the appraised NAV is credible. Finally, build NAV = (portfolio NOI capitalised + development at cost or risk-adjusted value + cash) − net debt, and assess the premium/discount.

**For Indian REITs the practical framework is yield-based.** Distribution yield versus the 10-year G-sec: Indian REITs have generally been underwritten to a spread of roughly 150–300 bps over the 10-year. Two refinements are essential. First, a large part of the distribution is tax-advantaged or tax-deferred (the capital-repayment component), so compare **post-tax** yields, not headline yields. Second, add expected DPU growth — contractual ~15%/3-year escalations, plus mark-to-market, plus committed development — to get an expected total return. The rigorous version is a discounted-NDCF or dividend-discount model over ten years with a terminal cap rate.

### InvITs — total-return DCF on a finite-life asset, never headline yield

Because road and many other InvIT assets have finite concession lives, discount the DPU stream over the residual concession life with little or no terminal value and solve for the **unitholder IRR**. A 12% headline yield on a road with nine years of residual life may be a 7% economic return once you recognise that part of the distribution is return of capital.

Compare that IRR to the G-sec plus an equity risk premium of roughly 400–600 bps for toll assets (volume risk) and 250–400 bps for annuity/HAM and transmission assets (availability-based, no volume risk). Perpetual-style InvITs with reinvestment mandates and acquisition pipelines can carry a partial terminal value — but only where the sponsor has a credible ROFO pipeline **and** a demonstrated record of per-unit-accretive acquisitions.

### Cross-cutting rules

- **Always value per unit / per share, never in aggregate.** Growth funded by unit issuance is the standard illusion in this sector.
- **Test every acquisition for DPU/AFFO-per-unit accretion after financing cost**, not for NOI accretion.
- **Compare the entity's own cap rate assumptions with observable transactions.** When rates move and stated cap rates do not, the NAV is stale and everything derived from it is wrong.
- **For developers, judge the cycle explicitly.** Returns are dominated by where you sit in the price/inventory cycle. Low overhang + low leverage + a replenishing pipeline at a low land-to-GDV ratio matters more than any single multiple.

## Peer set construction

A valid comparable shares the **cash-flow shape and the accounting regime**, not merely the SIC/NIC code. Never mix across these splits:

- **Sub-sector.** Developers, REITs and InvITs are three different businesses. A developer with a growing annuity portfolio is a hybrid — split it in the SOTP and compare each leg to its own peer set.
- **Asset class within REITs.** Office, retail malls, industrial/warehousing, data centres, hotels, healthcare, residential/multifamily, self-storage and net-lease trade at materially different cap rates, growth rates and capex intensity. A 12x FFO office REIT is not cheap relative to a 25x industrial REIT.
- **Residential vs commercial vs plotted development.** Plotted development has far higher margins, minimal construction risk and fast cash cycles; high-rise residential is the opposite. Commercial-for-lease is a capital-consuming annuity business masquerading as development.
- **Business model within developers.** Outright land purchase vs JDA/JV vs pure development management. Reported revenue and margin are not comparable across them — normalise to GDV, pre-sales and project cash margin.
- **Geography and micro-market.** Real estate is local. An MMR/NCR/Bengaluru/Hyderabad developer faces different absorption, approval regimes and price cycles. In the US, sunbelt vs coastal, and state-level rent regulation, dominate outcomes.
- **Accounting regime.** IAS 40 fair-value REITs are not comparable to US GAAP historic-cost REITs on any equity-side metric; compare on FFO/AFFO, NOI and cap rates instead. Ind-AS 115 completion-based developer revenue is not comparable to pre-FY19 percentage-of-completion figures — a developer's own history breaks at that transition.
- **Management structure.** Externally managed vehicles (fee on AUM or GAV) have structurally worse incentives than internally managed ones. Adjust the multiple, and never compare per-unit growth records across the two without noting it.
- **Concession type for InvITs.** Toll (volume risk), annuity (no volume risk), HAM (hybrid), and transmission (availability-linked) are different risk assets. Also split by weighted residual life — a 20-year portfolio and an 8-year portfolio at the same yield are not comparable at all.
- **Consolidation basis.** Some developers consolidate JV projects, others equity-account them. Restate to a consistent basis (usually economic-interest share of GDV, debt and surplus) before ranking.
- **Cycle position.** Comparing an Indian developer's current metrics to its FY13–FY19 downturn history is valid and useful; comparing it to a US homebuilder in a different rate cycle is not.

State the peer set and the exclusions explicitly in the output. If fewer than three genuine comparables exist, say so and lean harder on absolute NAV and cap-rate analysis.

