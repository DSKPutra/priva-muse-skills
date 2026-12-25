# Returns detail — DuPont terms, turnover, leverage and worked illustrations

Detail for `05-returns-and-dupont.md` §§1, 4. Open when decomposing ROE, judging capital efficiency, or sizing how much of a return is leverage. Illustrations are generic.

## Why margin alone misleads: three illustrations

Same return, opposite margins: a distributor at 4% NOPAT margin turning capital 5.0× and a branded manufacturer at 20% turning 1.0× both earn 20% ROIC. Ranking them on margin teaches nothing.

The inversion: a capital-light distributor at 6% EBIT margin × 4.0× turnover earns 24% pre-tax, 18% after 25% tax; a capital-heavy specialty producer at 25% × 0.5× earns 12.5% pre-tax, 9.4% after tax. Against an illustrative 12% Indian WACC the low-margin business has +6 points of spread and compounds, while the high-margin one is −2.6 points and destroys value while growing. Margin is a ratio to sales; shareholders own capital, not sales.

Identical 18% ROE, different risk: quality operator (12% net margin × 1.2× turnover × 1.25× multiplier), efficiency operator (3% × 2.4× × 2.5×), leveraged asset owner (9% × 0.5× × 4.0×). The first is self-funding through a downturn; the third needs continuous credit access and a 25% operating-profit fall destroys its interest cover. Never compare headline ROEs undecomposed. Margin position within its sector also matters more than margin level: 20% in distribution is an outlier, 30% in enterprise software unremarkable — establish the sector distribution first (`10-peer-set.md`).

## DuPont: 3-step and 5-step

```
3-step: ROE = (Net income/Sales) × (Sales/Total assets) × (Total assets/Equity)
            = Net margin × Asset turnover × Equity multiplier     — what kind of business?

5-step: ROE = (NI/EBT) × (EBT/EBIT) × (EBIT/Sales) × (Sales/Assets) × (Assets/Equity)
            = Tax burden × Interest burden × Operating margin × Asset turnover × Leverage
                                                                    — where is ROE coming from?
```

Worked: 0.75 × 0.85 × 14% × 1.2 × 1.5 = 16.1% ROE. If next year ROE is 18.5% with margin and turnover unchanged but interest burden up to 0.92 (cheaper refinancing) and leverage to 1.7, the business did not improve — the balance sheet and rate cycle did. That is invisible in the headline.

How to run it: (1) all five terms for each of the last 5–10 years, one row per year; (2) which term moved most, in percentage-point contribution to the ROE change; (3) classify operations-driven (margin × turnover) versus financing-driven (tax burden, interest burden, leverage); (4) same table for 2–3 peers — same ROE, different decomposition, not comparable investments; (5) financials use the lender form: ROE = ROA × equity multiplier, ROA broken into NIM + fee income − opex − credit cost, each as % of average assets.

| Term rising | Good when | Warning when |
|---|---|---|
| Tax burden (NI/EBT) | Permanent regime change (India 115BAA election) or structural mix shift | One-off credits, MAT credit use, expiring holiday about to reverse, aggressive positions under dispute |
| Interest burden (EBT/EBIT) | Debt genuinely repaid | Refinancing at temporarily low rates, or interest capitalised into CWIP instead of expensed |
| Operating margin | Pricing power, mix, persistent operating leverage | Input-cost trough, one-off, capitalised costs, under-spend on maintenance and marketing |
| Asset turnover | Genuine utilisation gains | Shrinking asset base from write-offs, or leasing moving assets off balance sheet |
| Equity multiplier | Almost never good in isolation | Always: cheapest way to manufacture ROE, fastest way to lose the company |

Red flags: ROE rising while ROIC flat or falling (whole gain is financing); declining turnover masked by leverage; margin expansion later shown non-recurring; ROE improving while book value per share stalls.

## Asset turnover and capital efficiency

Turnover is the forgotten half of ROIC and usually explains why a low-margin business is excellent. Judge every level against sector only.

| Metric | Definition | Indicative range / use |
|---|---|---|
| Total asset turnover | Sales ÷ average total assets | Distribution/retail 2–4×; manufacturing 0.8–1.5×; utilities/telecom 0.3–0.5× |
| Sales / invested capital | Sales ÷ average invested capital | Cleaner than asset turnover — excludes idle cash and non-operating assets; the term multiplying NOPAT margin into ROIC |
| Fixed-asset turnover | Sales ÷ average net PP&E | Track trend, not level; falling alongside rising capex is building into demand that did not arrive |
| Working capital turnover | Sales ÷ average net working capital | Sector-dependent; negative working capital is a feature in retail, QSR, subscription. Usually the largest controllable ROIC lever in Indian manufacturing and trading |
| Capital intensity | Capex ÷ sales; total assets ÷ sales | Compare capex/sales with depreciation/sales to separate maintenance from growth; rising intensity without margin benefit means returns fall regardless of this year |
| Physical productivity | Revenue per employee, store, tonne, bed, seat-km, MW | Sector-specific, from the sector playbook; the check that survives accounting choices |

Cross-check the cash conversion cycle (`04-balance-sheet-and-cashflow.md`): an inventory or receivables build flatters reported profit and depresses turnover, hitting both sides of the ROIC identity. Red flags: asset base growing faster than sales for more than two consecutive years; turnover far below peers with no structural explanation; turnover improving only because assets were written off or moved into leases.

## How much of the return is leverage

```
Leverage contribution ≈ ROE − ROA (percentage points)
Financial leverage index = ROE / ROA  (>1 means leverage is adding)
```

Leverage adds to ROE only while ROIC exceeds the after-tax cost of debt; when that spread inverts in a downturn or on refinancing at higher rates, it subtracts at the same multiple. The asymmetry is the risk.

- The ROIC minus after-tax cost-of-debt spread must survive a cyclical ROIC decline: 11% ROIC funded at 9% pre-tax borrowing has almost no cushion, whatever ROE says.
- Stress against the trough: worst ROIC year of the last decade, interest cover recomputed at today's debt — does the structure survive it?
- Negative or near-zero tangible equity makes ROE arithmetically meaningless (explodes approaching zero from above, inverts below). Several large US consumer and aerospace names have run negative book equity after debt-funded buybacks; drop ROE there, use ROIC and ROTIC.
- India: promoter share pledging is hidden leverage on the equity itself; high pledging plus high financial leverage compounds in a way no return ratio captures (`08-governance.md`).

Red flags: ROE far above ROIC with the gap widening; rising leverage the sole driver of ROE growth; debt-funded buybacks lifting leverage and ROE together while ROIC is flat.
