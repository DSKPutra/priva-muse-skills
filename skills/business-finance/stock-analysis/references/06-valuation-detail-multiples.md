# Valuation detail — the multiple set and where each multiple breaks

Detail for `06-valuation.md`. Open when choosing or computing a multiple, quoting an indicative band, or checking whether a multiple is defined for this sector/cycle position. Ranges are indicative only — they move with market, sector, cycle, rate regime and accounting period, an Indian multiple is not directly comparable to a US one (currency, risk-free rate and nominal growth all differ), and the company's own 5–10 year band and true peer set override every number here. The sector playbook overrides this file too: suppress any multiple it declares undefined or inverted rather than printing it with a caveat.

## The multiple set

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| **Trailing P/E** | Price ÷ trailing-12m diluted EPS, after minority interest. | Depends entirely on ROIC and growth; 12–20x is unremarkable for a mature business in either market. | The most quoted and most distorted multiple. Only interpretable next to the normalised version. |
| **Forward P/E** | Price ÷ next-12m consensus or your own EPS. | Should sit below trailing P/E if earnings are growing. | Prices the year ahead, but inherits consensus optimism. Check estimate dispersion and revision direction. |
| **Normalised / mid-cycle P/E** | Price ÷ EPS at mid-cycle margins and a full tax rate, modelled across a complete cycle. | Compare to the company's own normalised history, not an absolute band. | The only P/E that survives a cyclical business. Prevents anchoring to peak or trough earnings. |
| **CAPE / Shiller P/E** | Price ÷ 10-yr average inflation-adjusted EPS. | Use versus its own history and the index's. | Cycle-proof at index level; at single-stock level it penalises genuine structural growth — use for mature cyclicals only. |
| **GAAP-vs-adjusted EPS gap** | (Adjusted EPS − reported EPS) ÷ reported EPS. | <10% and not widening. | A widening gap is an earnings-quality finding dressed up as a valuation input. |
| **Earnings yield (E/P)** | Inverse of P/E; better, FCF ÷ market cap. | Above the local 10-yr sovereign yield by a sensible premium. | Makes the equity directly comparable to bonds and to the company's own cost of debt. |
| **P/B** | Price ÷ book value per share. | Only meaningful with ROE alongside; justified P/B ≈ (ROE − g) ÷ (COE − g). | Anchors financials and asset-heavy businesses. Near-meaningless for asset-light compounders. |
| **P/TBV (P/ABV)** | Price ÷ (equity − goodwill − intangibles); for lenders also net of net NPAs (adjusted book). | With ROTCE/RoE above cost of equity, a premium is earned. | Strips acquisition accounting and, for banks, the reserves the market disbelieves. |
| **EV/EBITDA** | EV (from the bridge) ÷ EBITDA. | 6–12x common for mature industrials; capital intensity drives the band. | Capital-structure and tax neutral; the language of M&A. Blind to capex. |
| **EV/EBIT** | EV ÷ EBIT after real depreciation. | Roughly 10–16x for a decent mature business. | Harder to game than EBITDA because depreciation proxies the cost of keeping the asset base alive. Prefer it for anything capital-intensive. |
| **EV/(EBITDA − capex)** | EV ÷ (EBITDA − total capex), and ÷ (EBITDA − maintenance capex). | Compare against EV/EBITDA; a wide gap is the whole story. | Exposes the business whose EBITDA is consumed by the plant that produced it. |
| **EV/Sales** | EV ÷ revenue. Decompose: EV/Sales ÷ steady-state EBIT margin = implied EV/EBIT. | Only via the implied-margin decomposition. | The fallback when earnings are negative or unrepresentative — and worthless unless you state the margin it implies. |
| **P/S** | Market cap ÷ revenue. | As above; equity-level, so valid only for near-unlevered companies. | Sales are the hardest line to manipulate, so P/S survives trough margins. It does not survive a structurally low-margin business. |
| **PEG** | P/E ÷ expected EPS CAGR (%). | <1 classically cheap; treat 0.8–1.5 as a wide neutral band. | Links price to growth. Ignores growth's capital intensity and durability — always pair with incremental ROIC. |
| **EV/EBIT-to-growth** | EV/EBIT ÷ EBIT CAGR. | Use versus peers, not absolutely. | The capital-structure-neutral version of PEG; avoids PEG's leverage distortion. |
| **FCF yield** | FCF ÷ market cap, FCF = CFO − total capex, with SBC treated as a cost. | 4–8% for a mature business; a genuine high-reinvestment compounder can legitimately show 1–2%. | The truest "what an owner earns" measure and the hardest to manipulate. |
| **FCF/EV** | Unlevered FCF ÷ EV. | Compare directly to WACC. | Removes leverage distortion, making the yield comparable across capital structures. Below WACC, the business is not covering its capital cost. |
| **Owner-earnings yield** | (Net income + D&A − maintenance capex − working-capital needs − SBC) ÷ market cap. | Within a few points of FCF yield across 3–5 years. | Separates reported profit from distributable profit. The gap is the finding. |
| **FCF conversion** | FCF ÷ net income, cumulative over 3–5 years. | 70%+ for a mature business. | A valuation input, because it decides whether the E in P/E is spendable. |
| **Dividend yield** | DPS ÷ price. | Sector- and market-dependent; Indian large caps typically yield less than US peers. | A component of return and a discipline on capital allocation — and a trap when the market is pre-pricing a cut. |
| **Payout ratio** | DPS ÷ EPS, and dividends ÷ FCF. | Below ~70% of FCF for a sustainable dividend. | The FCF version is the one that matters; the EPS version misses the capex. |
| **Total shareholder yield** | Dividend yield + net buyback yield (net of SBC issuance) + net debt-paydown yield. | 4%+ for a mature cash generator. | Captures the whole return of capital, including the buyback that merely offsets dilution and therefore returns nothing. |
| **Multiple percentile vs own history** | Current multiple's percentile / z-score in its own 5–10 yr distribution. | Below the 50th percentile with unchanged fundamentals is the interesting case. | Own history is the cleanest comparable: same model, same accounting, same disclosure. |
| **Implied ERP (yield gap)** | Earnings or FCF yield − local 10-yr sovereign yield. | Judge against that same spread's own history, never against another country's. | Places the multiple inside the prevailing rate regime instead of in a vacuum. |
| **EV per physical unit** | EV ÷ tonne, bed, key, subscriber, MW, sq ft, MHz, dwt. | Versus greenfield replacement cost and recent transactions. | The cross-check that depends on no accounting at all. |
| **Price / intrinsic value** | Price ÷ conservatively estimated fair value. | ≤0.70 for average businesses; ≤0.80 for highly predictable ones. | The margin of safety, stated as a number rather than a feeling. |

## Where each multiple breaks

Every multiple has a situation in which it reliably lies. Establish which one you are in before quoting it.

| Multiple | Fails when | What it does to you | Use instead |
|---|---|---|---|
| **P/E** | Earnings sit at a cyclical peak, contain one-offs, or are negative. | Prints its lowest reading at the top of a commodity cycle — P/E is *inverted* for cyclicals. A miner or commodity chemical maker at 5x is usually a sell; at 30x, often a buy. | Mid-cycle normalised EPS; P/B against mid-cycle ROE; EV per tonne. |
| **P/E** | Capital structure differs across the peer set. | Leverage flatters EPS and compresses P/E, so the most fragile company screens cheapest. | EV/EBIT. |
| **P/E** | EPS growth is buyback-driven. | Mistakes share-count shrinkage for business growth. | Net income growth and FCF per share, with the buyback price checked against your own value range. |
| **P/B** | The business is asset-light, equity is negative after buybacks, or book carries goodwill from overpriced deals. | Meaningless or undefined; a serial acquirer looks "cheap on book" precisely because it overpaid. | P/TBV with ROTCE; for asset-light names ignore book entirely and use FCF yield. |
| **P/B (financials)** | Asset marks are stale or reserves inadequate. | A bank below book is cheap only if the book is real. The market usually prices a credit event before the auditor recognises it. | P/ABV net of net NPAs, stressed-book scenarios. `sectors/banks.md` |
| **EV/EBITDA** | Capital intensity is high, EV omits leases/pensions/minorities, or "adjusted EBITDA" carries recurring add-backs. | Understates the true purchase price and overstates the cash. SBC and annual "restructuring" added back is the classic. | EV/EBIT, EV/(EBITDA − capex), and a rebuilt EV bridge. |
| **EV/anything (banks, NBFCs, insurers)** | Debt is raw material, not financing. | Enterprise value has no meaning; net debt is not a claim to add back. | P/B, P/ABV, RoE vs COE, P/EV. Suppress every EV multiple. |
| **EV/Sales, P/S** | The implied steady-state margin is never stated. | Any price can be justified by assuming a margin the industry has never achieved. | Always decompose: EV/Sales ÷ target margin = implied EV/EBIT, then ask whether that margin is attainable. |
| **PEG** | Growth is a one-year spike, or the company is a no-growth cash cow. | Rewards a peak-growth year; penalises a genuinely cheap steady compounder. | FCF yield + growth; EV/EBIT-to-growth alongside incremental ROIC. |
| **FCF yield** | The year contains a working-capital release, an asset sale, or deferred capex. | A single year of "free cash" that is really underinvestment or stretched payables. | 3–5 year average FCF; split maintenance from growth capex; check payable days. |
| **Dividend yield** | The yield rose because the price fell. | The classic yield trap; the market pre-prices the cut months before the board announces it. | Payout as % of FCF, coverage, and balance-sheet capacity to sustain it. |
| **P/E on REITs, InvITs** | Depreciation is charged on appreciating property. | Earnings are structurally understated; P/E is nonsense. | AFFO yield, NOI cap-rate spread, NAV. `sectors/realestate-reit.md` |
| **Any multiple straddling FY20 (India) / 2019 (IFRS, US)** | Ind AS 116 / IFRS 16 / ASC 842 capitalised leases; India's s.115BAA cut the tax rate. | EBITDA, EPS and EV all stepped up for non-operating reasons. The 10-year multiple band is broken at that seam. | Restate the pre-transition years before plotting any historical multiple range. |
