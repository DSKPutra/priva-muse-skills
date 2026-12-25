# Retail / e-commerce — valuation framework and peer construction

Detail for `retail-ecommerce.md`. Open when choosing a multiple/DCF/SOTP, running opco/propco, or constructing/defending a peer set.

## How to value companies in this sector

No single multiple works across this sector. Pick the method from the sub-model, and state the basis explicitly every time.

### A) Mature physical retail (grocery, value apparel, department stores, jewellery, electronics)

**Primary: EV/EBITDA, with absolute basis consistency.** Either (i) post-IFRS 16 — EV includes lease liabilities in net debt and EBITDA is post-IFRS 16 (typically 8–14x in developed markets, 25–45x for premium Indian compounders); or (ii) lease-adjusted — EV = market cap + net debt + 8× annual rent, over EBITDAR. **Never mix the two.** Secondary: EV/Sales as a sanity check (0.3–1.0x developed grocery, 2–5x high-growth Indian retail) and P/E for genuinely mature, low-growth names. Indian sell-side convention is to present "EV/EBITDA pre-Ind AS 116" alongside reported specifically to preserve comparability with pre-FY20 history — replicate that.

**DCF is the honest workhorse for Indian retail**, because headline P/Es of 60–130x are pricing a decade-long rollout runway that no static multiple expresses. Build it bottom-up: store additions × sales density × mature store EBITDA margin × incremental capex per store, with an explicit **terminal store count**. Then invert: at today's price, what store count and density are implied, and are they physically plausible given catchment arithmetic and competitor estates?

**Property adjustment (opco/propco).** Where the retailer owns its real estate — some Indian large-format grocers own the large majority of their stores, as do several US big-box chains — split it: value the operating business on EV/EBITDAR with a **market rent charged**, then add the property at a cap rate. Without this, owned-store retailers look permanently and misleadingly capital-inefficient against leased peers.

### B) Marketplaces and platforms (3P e-commerce, food delivery, horizontals, social commerce)

Because reported revenue is a net number and near-term EBITDA is small or negative, climb the ladder: **EV/GMV (or EV/GOV) → EV/Net Revenue → EV/Gross Profit → EV/Contribution Profit → EV/EBITDA once real.** EV/GMV benchmarks: 0.3–0.8x for low-take-rate horizontals, 1.5–3.0x for high-take-rate, high-frequency platforms — but EV/GMV is only interpretable **paired with the take rate**, since EV/GMV = EV/Revenue × take rate. **EV/Gross Profit or EV/Contribution Profit is the most defensible near-term multiple**, because it normalises away the 1P-versus-3P revenue-recognition distortion entirely; this is the single most useful comparability fix in the sector.

The primary method remains a **steady-state-margin DCF** structured as: GMV growth → take rate → contribution margin → mature EBITDA margin → reinvestment. Every metric in `retail-ecommerce-detail-metrics.md` feeds one link of that chain. Terminal margins you must be able to defend: 15–25% of net revenue for a scaled marketplace, 4–8% of GMV for food delivery, 2–5% of GMV for quick commerce.

**Cohort/LTV valuation** is the rigorous alternative for high-frequency models: value = NPV of existing cohorts (observed retention × contribution per cohort) + option value on future cohorts. It is the only method that makes an unprofitable, fast-growing platform valuable for a defensible reason rather than a narrative one.

### C) Indian new-age platforms — SOTP is the market convention

Listed Indian internet/retail platforms are almost universally valued **sum-of-the-parts**, because segments have wildly different economics and maturity: a food-delivery segment on DCF or EV/EBITDA, a quick-commerce segment on EV/GOV, a B2B supplies arm on EV/Sales, a going-out/ticketing arm on EV/Revenue — less a holding-company discount, **plus net cash added separately**. Post-IPO cash piles are large; never let them dilute the operating multiple, and never let treasury "other income" flatter consolidated PAT. Beauty/fashion platforms split naturally into a high-margin near-profitable vertical (EV/EBITDA) and a loss-making one (EV/GMV). Do the segment split yourself even where the company reports consolidated.

**Critical Indian adjustment:** restate "Adjusted EBITDA" to **include ESOP cost** before applying any multiple, and model option-pool dilution separately in the per-share bridge.

### D) 1P inventory-led e-commerce

EV/Sales and EV/Gross Profit near term; EV/EBITDA at maturity. These are economically retailers with a distribution overlay — benchmark their gross margin, inventory turns and contribution margin against **physical retail** peers, not against asset-light marketplaces.

### What not to use

- **P/B** — brand, cohorts and network are unbooked and accumulated losses distort equity. Exception: property-heavy retailers, where book at least anchors to land.
- **Trailing P/E through the loss-to-profit crossover** — mathematically unstable and economically uninformative.
- **EV/Sales compared across 1P and 3P** — the denominators are different quantities.
- **Any multiple applied to GMV as if GMV were revenue.**
- **Post-IFRS 16 EV against pre-IFRS 16 EBITDA**, in either direction.

Always close by inverting the valuation: what mature EBITDA margin, terminal store count, or terminal GMV share does today's price require — and has any comparable company anywhere ever achieved it?

---

## Peer set construction

The defining rule: **peers must share a revenue-recognition model, a lease posture and a maturity stage.** Violating any one of the three makes the comparison arithmetic, not analysis.

Split on these axes, and never blend across them:

- **Principal (1P) vs agent (3P)** — the hard boundary. A 1P grocer and a 3P marketplace cannot be compared on margin, EV/Sales or revenue growth. If you must span them, convert both to EV/Gross Profit or EV/GMV.
- **Format and basket** — grocery/food (high frequency, low ticket, low GM), value apparel (low ticket, high GM, high turns), department stores and premium fashion (high ticket, high GM, low turns), jewellery (very high ticket, gold-price-linked, hallmarking and making-charge economics), electronics (low GM, financing-driven). Sales density, occupancy ratio and inventory turns differ by multiples across these.
- **Owned vs leased property** — until you have run the opco/propco adjustment and charged market rent, an owner and a lessee are not comparable on ROCE, EBITDA margin or D/E.
- **Franchise/FOFO vs company-owned (COCO)** — franchised chains book wholesale revenue at lower margin on almost no capital; company-owned chains book retail revenue at higher margin on real capital. ROCE and OPM are non-comparable; compare **system-wide sales** and store-level economics instead.
- **Delivery model** — food delivery, quick commerce (10–30 min, dark stores, owned inventory), scheduled e-grocery, and horizontal e-commerce have entirely different cost curves, frequencies and AOVs. Quick commerce is *inventory-led* even when the parent is a marketplace; treat it as 1P.
- **Maturity stage** — a chain with 40% of its estate under two years old will always show worse consolidated margins than an identical mature chain. Compare mature-cohort economics, or explicitly adjust for the maturity mix.
- **Geography and density** — delivery economics are set by population density and labour cost. Indian quick commerce, US same-day and European e-grocery are not the same industry. Also split by urban tier: metro-only formats and tier-2/3 formats have different rent, wage and basket structures.

Practical construction rules: use **TTM** figures, never annualised quarters, because of festive/holiday concentration. Restate every peer onto a single lease basis and a single COGS definition before tabling anything. Where an Indian conglomerate houses retail inside a larger listed entity, use the **segment disclosure** and compare segment-level EBIT and capital employed, never the consolidated entity. For diversified platforms, build peer sets segment-by-segment, matching each segment to its own comparables.