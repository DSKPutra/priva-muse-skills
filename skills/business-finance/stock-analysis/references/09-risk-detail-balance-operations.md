# Risk Detail: Balance Sheet and Operations (§§1–4)

Detail for `references/09-risk-and-macro.md`. Open with `muse.read` when leverage/liquidity, operating leverage, concentration, or supply-chain continuity needs the full metric tables.

## 1. Balance-sheet risk: leverage, liquidity, refinancing

Full treatment is in `04-balance-sheet-and-cashflow.md`; here you are asking only one question — **can this company be forced into a transaction it does not want?** Forced asset sales, rescue rights issues and covenant renegotiations are where permanent equity loss happens.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Net debt/EBITDA | (Debt + leases − cash & liquid investments) ÷ EBITDA, on **trough** EBITDA not peak | <2x for cyclicals; <3x general industry; 4–7x normal for utilities/infra with contracted cash flows; undefined for banks and NBFCs | The peak-EBITDA denominator is the most common leverage error; a cyclical at 2.5x on peak earnings is at 5x mid-cycle |
| EBIT interest coverage | EBIT ÷ gross interest expense | >4–5x comfortable; <2–3x fragile | Coverage fails before leverage ratios do, and coverage covenants trip first |
| Covenant headroom | Distance to the tightest covenant, in % of the tested metric | >20–25% | Under ~15% management starts managing to the covenant instead of the business |
| Near-term maturity cover | (Cash + undrawn **committed** facilities) ÷ debt maturing in 12–24 months | >1.5x | Solvent companies fail from illiquidity; uncommitted lines vanish when needed |
| Weighted-average maturity | Debt-weighted years to maturity | Longer than the asset payback | Funding long-life assets with short paper (commercial paper, working-capital lines) is the classic ALM failure |
| Structural subordination | Where the debt sits: parent vs operating subsidiary | — | Cash at a subsidiary behind subsidiary-level debt is not available to the parent's creditors, let alone shareholders |

Hunt for hidden debt: leases (IFRS 16 / Ind-AS 116 / ASC 842), receivables factoring and securitisation, supply-chain finance / reverse factoring parked in trade payables, PIK/toggle notes deferring cash interest, guarantees to associates and JVs, put options over minority stakes.

**India-specific.** Check promoter share pledging (shareholding pattern, quarterly). A pledged promoter block plus falling price creates a margin-call feedback loop that destroys the equity independently of operating performance. Also check inter-corporate deposits and guarantees to group entities in the related-party note — the leakage channel is loans out, not just sales.

---

## 2. Operating leverage and cost-structure rigidity

Financial leverage magnifies whatever operating leverage delivers; the two multiply. Estimate the degree of operating leverage (DOL) as %ΔEBIT ÷ %ΔRevenue over the last downturn, and sanity-check it against a fixed/variable cost split.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| DOL | %Δ EBIT ÷ %Δ revenue, measured across a real downturn | <2x flexible; >3–4x fragile | Tells you how far revenue can fall before profit disappears |
| Fixed costs % of total | Employee cost + depreciation + rent + other fixed opex ÷ total cost | Sector-dependent; compare to peers only | Airlines, hotels, semiconductors, steel are structurally high; distribution and services are low |
| Contribution margin | (Revenue − variable cost) ÷ revenue | — | High contribution margin plus high fixed cost = violent operating leverage both ways |
| Breakeven utilisation | Utilisation/occupancy/load factor at which EBIT = 0 | Well below current | For hotels, airlines, cement, steel, this single number is the risk |

Run a −10% and −20% revenue scenario explicitly and report EBIT, interest cover and covenant headroom at each. That one table does more work than a page of prose. Note where costs genuinely cannot flex: unionised labour, take-or-pay input contracts, long leases, minimum-offtake obligations, committed capex already under contract.

---

## 3. Concentration: customers, suppliers, geography

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Top-customer revenue share | % of revenue from largest customer | <10% comfortable; >20% material; >30% is a single-point-of-failure | Loss or renegotiation by one buyer can reset earnings power overnight |
| Top-5 / top-10 share | Cumulative | <40% / <60% typical | Also proxies bargaining power over price and payment terms |
| Customer HHI | Σ (customer revenue share)² | — | Better than a top-1 number when the tail matters |
| Net revenue retention (subscription) | (Starting ARR + expansion − churn − downgrade) ÷ starting ARR | >100% healthy; >110–120% strong | Concentration is tolerable if retention is proven; concentration plus churn is not |
| Revenue/EBIT/assets by geography | Segment note | — | Demand concentration and asset concentration are different risks; separate them |

**Disclosure.** US 10-K requires naming any customer >10% of revenue (ASC 280). India: Ind-AS 108 requires disclosure of revenue from customers exceeding 10%, though the customer is usually unnamed — the concall and the receivables ageing are your cross-checks.

Escalating concerns, in order: a large customer that is itself in distress; a large customer that is vertically integrating or in-sourcing; concentration that is *rising*; dependence on a single platform, app store, distributor or channel that controls access to the customer; and — for India — dependence on government or PSU orders where payment cycles stretch and receivables become an unfunded working-capital loan (state power distribution companies are the canonical case).

---

## 4. Supply-chain single-source dependency and business continuity

Balance-sheet strength cannot offset a plant that cannot run. This is a physical, not financial, risk and requires a physical map.

**Build a dependency map.** For each critical input: number of qualified suppliers, whether the sole source is contractual or technical (a qualified-vendor lock is much harder to break than a commercial one), lead time, days of inventory held against that lead time, geographic location of the supplier's *own* production, and the availability of a second source and how long qualification would take. Semiconductor, pharma API, specialty chemical and aerospace supply chains routinely have sole-source nodes three tiers upstream that tier-1 disclosure never reveals.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Sole-sourced % of COGS | Value of inputs with no qualified alternative ÷ COGS | As low as possible; >15–20% is a live risk | The size of the production you cannot protect |
| Inventory cover vs lead time | Days of inventory ÷ supplier lead time in days | >1.5–2x for critical parts | Thin buffers against long lead times mean any disruption stops the line |
| Supplier geographic HHI | Concentration of sourcing by country | — | One country + one hazard (earthquake, export ban, conflict) = correlated failure |
| Single-site revenue exposure | % of revenue produced at the largest single plant/site/data centre | <30–40% | Insurance pays for the asset, not for the lost customer relationship |

**Business continuity.** Ask what the recovery time would be, not just whether a plan exists: alternate site capacity, qualification time for a replacement supplier, insurance including **business-interruption and contingent business-interruption** cover, and the deductible/sub-limits. Note that BI insurance replaces gross profit for a capped period; it does not replace a customer that qualified a competitor in the meantime.

**India-specific.** Add pharma API and key-starting-material dependence on China, monsoon and water-availability risk for agri-linked and thermal/hydro assets, land acquisition and environmental-clearance delays for greenfield capacity, and freight/port chokepoints for exporters.
