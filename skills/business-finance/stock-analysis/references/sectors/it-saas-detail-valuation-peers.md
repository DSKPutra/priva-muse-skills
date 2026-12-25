# IT services, software and SaaS — valuation and peer sets (detail)

Detail for `it-saas.md`. Open when choosing a multiple, building a DCF/cohort value, or constructing/defending a peer set.

## How to value companies in this sector

There is no single sector multiple. The right tool depends on where the company sits on the growth/profitability curve, and the sector splits into two genuinely different valuation regimes.

**1. High-growth SaaS (growth >20%, GAAP-unprofitable or thin-margin): EV/NTM revenue, growth-adjusted.** Earnings multiples are undefined or absurd, so the market prices forward revenue. Use EV (market cap + debt − cash; note that convertible-funded cash balances are common) over *next-twelve-month* revenue, not trailing. The multiple is not a number to compare naively — it is the output of a cross-sectional regression whose dominant explanatory variables are forward growth, NRR and Rule of 40. Practical method: fit EV/NTM revenue against Rule of 40 (or against growth, with NRR and gross margin as secondary terms) across the peer set and ask whether the stock sits above or below the line. A crude but useful normaliser is EV/NTM revenue ÷ NTM growth %. Absolute levels are regime-dependent — public SaaS median EV/NTM revenue has ranged from roughly 4x in the 2022-23 trough to above 12x at the 2021 peak, with high-growth/high-NRR names at 2-3x the median. Only *relative* positioning is stable across regimes; never anchor on a multiple level from a different regime.

**2. EV/gross profit — the better cross-sectional comparator.** Because subscription gross margins range from ~60% (infrastructure- or inference-heavy) to ~85% (pure application software), EV/revenue systematically overvalues low-margin businesses. EV/gross profit normalises this and is the right multiple when comparing an AI-native company carrying GPU cost of goods against a classic 80%-margin vendor. It is becoming the preferred metric as AI COGS reshapes the sector.

**3. EV/ARR and EV/cRPO — for the recurring core.** Where reported revenue blends subscription, professional services and pass-through hardware, value the recurring base on EV/ARR and treat services at a low multiple (1-2x revenue) or as a cost centre. EV/cRPO is the sharpest tool late in a cycle because contracted backlog is harder to manipulate than recognised revenue. EV/ARR is also the standard currency in private and M&A comps, which makes it the bridge for take-private scenarios.

**4. Mature software and Indian IT services: forward P/E, FCF yield, DCF.** Once growth falls below ~15% and margins normalise, the sector reverts to conventional earnings valuation. For Indian IT this is the primary framework from the start — these are structurally profitable, capital-light, negative-working-capital annuity businesses with 80-100% payout. Indian convention is forward P/E on 1-year-forward EPS: tier-1 has historically traded around 20-28x forward with the highest-quality names at a premium and laggards at a discount; quality mid-caps have commanded 30-45x forward on faster growth. Cross-check with PEG and with FCF yield plus buyback yield (Indian IT total shareholder yield typically 3-5%). Important mechanical point: EV/EBITDA looks artificially cheap for Indian IT because of the large net cash pile — always state whether you are on an EV or equity basis, and prefer valuing operations ex-cash and adding cash back at (or below) book, since idle cash earning treasury yields deserves no operating multiple.

**5. DCF and cohort valuation — unusually credible here.** Because revenue is contracted and retention is measurable, SaaS cash flows are more forecastable than in most sectors. Decompose: value the existing customer base as an annuity decaying at the GRR rate and growing at the expansion rate, then value future customer acquisition separately using CAC-payback economics. This tells you how much of the market cap is embedded in customers already won versus customers yet to be acquired — often 40-60% of a high-growth SaaS valuation is the latter, which is precisely where the risk sits. In any DCF or FCF-yield exercise, treat SBC as a cash cost (deduct it, or model share-count growth explicitly). The most common valuation error in this sector is discounting SBC-adjusted cash flows to an unadjusted share count.

**6. What not to use.** P/B — book value is cash plus goodwill and can be negative after buybacks. EV/EBITDA — capex is negligible so EBITDA ≈ EBIT and it adds nothing, while rewarding firms that capitalise software development. Replacement cost, NAV and asset-based methods do not apply. Dividend discount models apply only to mature Indian IT and legacy licence software. Trailing P/E on GAAP earnings for a growth SaaS name is not a conservative choice — it is a meaningless one.

**7. Cross-checks before you commit to a fair value.** Compare the implied terminal EBIT margin against a genuinely mature comparable (the 25-30% zone that scaled software and Indian tier-1 IT actually achieve) rather than an aspirational one. Sanity-check implied revenue against a realistic TAM and market share. Stress-test NRR: a 10-point NRR decline compounds through the model and typically justifies a 25-40% cut to fair value on its own — run it before you write the target. And check that the FX assumption embedded in an Indian IT model is not doing the work that operations should be doing.

## Peer set construction

A valid comparable here shares **revenue model, growth stage, gross-margin structure and end-market**, not merely the "technology" label. Mixing these produces conclusions that are artefacts of the peer set.

Splits that must not be mixed:

- **Product software vs IT services.** Different gross margins (75-85% vs 30-36%), different scaling laws (marginal cost near zero vs linear headcount), different valuation regimes. Never put a SaaS vendor and an outsourcing firm in the same multiple table.
- **Recurring subscription vs perpetual-licence-plus-maintenance vs consumption/usage-based.** Usage-based revenue is genuinely more volatile and re-rates faster in a downturn; licence revenue is lumpy and front-loaded. Their NRR figures are not comparable definitions.
- **Enterprise vs SMB vs PLG/self-serve.** GRR bands differ by 10+ points, CAC payback and sales-motion economics differ entirely, and SMB churn is macro-sensitive in a way enterprise churn is not.
- **Indian tier-1 vs Indian mid-cap vs global SI (Accenture-type) vs captive/GCC-exposed ER&D.** Different growth, margin, client-size and revenue-per-employee bands, and different currency exposure.
- **Vertical/domain concentration.** BFSI-heavy, healthcare-heavy, retail-heavy and hi-tech-heavy books behave differently across a cycle; a hi-tech-concentrated services firm in a client capex freeze is not comparable to a BFSI-led peer in a rate-driven spending cycle.
- **Growth stage.** A 35%-growth name and a 6%-growth name are in different regimes even with identical products. Bucket by growth first, then compare.
- **Organic vs roll-up.** Serial acquirers carry goodwill, purchase-accounting effects and perpetual "one-off" charges. Compare them to each other, and always on organic cc growth.
- **AI-native / inference-heavy vs classic application software.** Different COGS structure; use EV/gross profit, not EV/revenue, when they must sit in one table.

Also normalise before comparing: put every peer on the same currency basis (cc where possible), the same margin definition (EBIT or FCF, stated), the same Rule of 40 formulation, and the same fiscal-year alignment — Indian companies report April-March, many US software companies use January or June year-ends, and a raw calendar comparison in a fast-moving cycle mis-ranks them.

Aim for 5-8 tight comparables. If you cannot find them, say so and widen to a global set explicitly rather than silently comparing across sub-sectors.
