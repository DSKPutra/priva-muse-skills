# Insurance brokers, TPAs and distribution — valuation and peer detail

Detail for `insurance-brokers-services.md`. Open when building multiples/DCF/SOTP or constructing and defending a peer set.

## How to value companies in this sector

This is an asset-light, cash-generative, low-capex services business. Cash-flow-based and earnings-based methods work; balance-sheet methods do not.

**Primary — EV/EBITDAC (and EV/adjusted EBITDA).** The sector's own currency, and the multiple at which the businesses actually change hands in private M&A, which gives it an external validation the public multiple alone does not have. Build both sides properly: EV = market cap + gross debt + deferred and contingent consideration + finance leases − **own** cash, with fiduciary cash excluded from the cash offset. If the company reports both EBITDAC and adjusted EBITDAC, value on the less-adjusted figure and show the difference. Indicative ranges: global large-cap brokers have historically commanded high-teens to low-twenties EV/EBITDA in strong markets, mid-cap consolidators low-to-mid teens, TPAs and administration businesses high single digits to low teens — but these are cycle- and rate-dependent and must be re-anchored to the current peer set.

**Primary — P/E on a defined earnings figure, computed twice.** Compute GAAP P/E and adjusted/cash P/E (adding back acquisition-intangible amortisation and earnout remeasurement) and present both. Then take a view on the add-back: amortisation of customer relationships is non-cash, but if acquired books shrink and must be replaced with more acquisitions, the amortisation is proxying for a real, recurring cost of maintaining revenue. The test is empirical — check whether acquired books grow organically at 24–36 months. If they do, the add-back is fair; if they run off, cash EPS is overstating durable earnings.

**Primary — free cash flow yield and a DCF.** Because capex is trivial and working capital is largely pass-through, this is one of the few financial-sector-adjacent businesses where a straightforward FCFF or FCFE DCF is legitimate and informative. Model it explicitly with organic growth and acquisition spend separated: forecast organic revenue growth, EBITDAC margin, cash tax, cash interest and maintenance capex, then treat acquisition consideration (including earnout payments) as a **separate, explicit investing line** with its own return assumption. Never fold acquisitions into a single blended growth rate — that assumes free, infinite, constant-multiple deal supply, which is the sector's standard forecasting error.

**Sum-of-the-parts where the mix is genuinely mixed.** Retail broking, wholesale/MGA, reinsurance broking and TPA/administration deserve different multiples because they have different margins, different cycle sensitivity and different customer-concentration risk. A group that is 70% retail and 30% administration should not be valued on one blended multiple.

**Cross-checks.** EV/revenue is a useful sanity check *only within a tight sub-sector* given the high and fairly narrow margin band. Private-market transaction multiples for comparable books (widely reported in broker M&A commentary) anchor whether the public multiple is stretched. A reverse-valuation test is particularly powerful here: solve for the organic growth rate and the annual acquired-revenue run rate implied by today's price, then ask whether the deal pipeline and balance-sheet capacity can actually supply it.

**Do not use:**
- **Price-to-book and price-to-tangible-book.** No reserves, no investment portfolio, no regulatory capital base; book value is a residue of deal prices and is frequently negative on a tangible basis. This is the exact inverse of the underwriter case in `insurance.md`, where book value *is* the valuation anchor — and the single most common analytical error made with these companies.
- Any insurer metric: embedded value, P/EV, VNB multiple, price-to-GWP, combined ratio, solvency ratio.
- ROCE-based valuation screens — capital employed is goodwill for acquirers and near-zero/negative for organic brokers (see `insurance-brokers-services.md`).
- A blended growth-based PEG on total (organic + acquired) growth.

## Peer set construction

A valid comparable shares the **revenue model, cycle exposure and regulatory regime** — not merely the label "insurance". Mixing across these lines produces confidently wrong conclusions.

**Splits that must never be mixed:**

- **Brokers/intermediaries vs insurers.** Non-negotiable, and the reason this playbook exists. An intermediary and a carrier share a customer and nothing else — no risk, no reserves, no capital regime, opposite balance-sheet logic, opposite valuation anchor.
- **Retail broking vs wholesale / MGA / MGU.** Different margin structure (wholesale is materially higher), different customer (the retail broker is the wholesaler's client), different risk (carrier capacity withdrawal vs client attrition), different cyclicality (E&S flow is counter-cyclical to standard-market capacity).
- **Commercial P&C broking vs employee benefits vs personal lines vs reinsurance broking.** Fee/commission mix, retention, cycle sensitivity and regulatory exposure all differ. Reinsurance broking is a small-client-count, very high revenue-per-head, relationship-concentrated business that behaves nothing like retail.
- **Brokers vs TPAs and claims/benefit administrators.** Fee-per-life or fee-per-claim contract services with 10–20% margins, in-sourcing risk and client concentration — not a commission business. Never blend the two into a single margin comparison.
- **Serial acquirers vs organic-only operators.** Their reported growth, margin, EPS, capital returns and balance sheets are constructed differently. Compare them only on **organic growth, EBITDAC margin and FCF conversion**, never on GAAP EBIT margin, ROCE, P/B or reported EPS growth.
- **Listed intermediaries vs PE-owned consolidators.** PE-owned platforms run 5.5–7.5x leverage with aggressive covenant add-backs and often disclose only under bond documentation. Their EBITDA definitions are usually not comparable to a listed peer's.
- **India: IRDAI-licensed brokers vs corporate agents vs web aggregators vs insurance marketing firms vs PoSP-led platforms.** These are separate licence categories with different permitted activities, different tie-up limits and different commission economics (see the India table in `insurance-brokers-services-detail-red-flags-cycle-india.md`).
- **Digital-first distribution platforms vs traditional brokers.** A platform carrying heavy customer-acquisition marketing spend, negative EBITDA in growth phase and a take rate on low-ticket retail policies is closer to a consumer-internet business than to a commercial broker; consider whether `exchanges-payments.md` or `it-saas.md` unit-economics logic (CAC payback, cohort retention, contribution margin) should be run alongside this playbook.

**Also align:** market and pricing cycle (a US broker and an Indian broker are at different points of a different P&C cycle); accounting regime (Ind-AS vs IFRS vs US GAAP, and whether revenue is reported gross or net); fiscal year (India April–March); interest-rate environment, because fiduciary income is a large and non-comparable margin component across rate regimes; and size band, since scale drives comp ratio, carrier leverage and access to national accounts.

Aim for 5–8 peers. State the basis explicitly, and benchmark every metric twice — against peers *and* against the company's own multi-year record.
