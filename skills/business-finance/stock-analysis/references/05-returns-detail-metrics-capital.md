# Returns detail — metric definitions, NOPAT and invested-capital adjustments

Detail for `05-returns-and-dupont.md` §2. Open when computing any return ratio, building NOPAT, or deciding an invested-capital adjustment. Ranges are indicative only; sector, accounting regime, rate cycle and local cost of capital move them, and the peer set plus the company's own 5–10 year record override every band.

## Metric definitions and indicative ranges

| Metric | Definition | Indicative healthy range | What it isolates |
|---|---|---|---|
| ROE | Net profit attributable to owners ÷ average shareholders' equity; exclude minority interest from both | India >15% good, >20% strong, sustained >25% rare without leverage; US >15% good; financials have own bands | Equity holder's return, contaminated by leverage, buybacks and one-offs. Never quote without the DuPont split |
| ROCE (pre-tax) | EBIT ÷ capital employed; capital employed = total assets − current liabilities ≈ net worth + total debt + lease liabilities | India >15% decent, >20% good, >25% strong | Default Indian convention (screener.in, most sell-side). Pre-tax, so not comparable to after-tax ROIC, but cleaner across tax-regime changes |
| ROIC (after-tax) | NOPAT ÷ average invested capital | Judge against WACC; broadly US >12%, India >14–15% clears typical hurdles | Correct economic measure; only return directly comparable to cost of capital |
| ROA | Net income ÷ average total assets | Industrials 5–10%; utilities/telecom 2–5%; banks 1.0–1.8% | Leverage-free asset productivity; ROE − ROA is the leverage contribution |
| ROTIC | NOPAT ÷ invested capital excluding goodwill and acquired intangibles | Structurally above ROIC; the gap is the signal | Operating economics stripped of what was paid to acquire them |
| ROTE | Net income ÷ average tangible equity | Banks 12–18% | Financials standard; goodwill is not loss-absorbing capital |
| CROIC / CFROI | FCF, or CFO − maintenance capex, ÷ invested capital | Within roughly 70–100% of ROIC on a 5-year average | Whether accounting returns convert to cash owners can have |
| Return on gross invested capital | NOPAT ÷ invested capital on gross (pre-accumulated-depreciation) fixed assets | Materially below net-book ROIC for old asset bases | Replacement-cost check; a fully depreciated plant flatters net-book return |
| ROIIC | ΔNOPAT ÷ Δinvested capital, 3- and 5-year windows | ≥ current ROIC and comfortably > WACC | Forward-looking: does reinvestment compound or dilute |
| Economic profit / EVA | (ROIC − WACC) × invested capital | Positive and growing in absolute currency | Money, not just percent; shrinking can raise ROIC while creating less value |
| RoRWA (financials) | Net profit ÷ average risk-weighted assets | Indian banks 1.5–2.5% is strong | Risk-adjusted; honest comparison across lenders with different books |

Use at least three: ROCE or ROIC for economics, ROE for the equity view, CROIC for the reality check. Where they diverge is where the analysis lives.

## Building NOPAT

NOPAT is profit with no debt — the numerator matching a denominator financed by debt and equity.

```
  EBIT (reported)
+ Operating-lease interest   IFRS 16 / Ind AS 116 already exclude it from EBIT;
                             US GAAP filers: add back imputed interest inside lease cost
+ R&D expensed this year     only if R&D is also capitalised in the denominator
− Amortisation of capitalised R&D
+ Impairments and non-recurring charges;  − non-recurring gains
+ Pension service-cost normalisation where the disclosed charge is distorted
= Adjusted EBIT × (1 − normalised cash tax rate) = NOPAT
```

- **Normalised cash tax rate**, not statutory and not one year's effective rate: cash taxes paid ÷ pre-tax profit over 3–5 years, sanity-checked against statutory. India: Section 115BAA ≈25.2% effective including surcharge and cess (≈17.2% for qualifying new manufacturing under 115BAB) is not comparable with pre-FY20 history at ≈34.9%. US: the 2018 federal cut 35% → 21% breaks a 10-year after-tax series the same way. Cross-cycle, hold the tax rate constant or use pre-tax ROCE.
- **Do not add back stock-based compensation.** SBC transfers value from existing owners and creates no invested capital, which is why heavy-SBC firms show flattered ROIC; note the distortion instead of removing the cost (`03-earnings-quality.md`).
- **Match non-operating income to non-operating assets.** Treasury income on surplus cash, rent from non-operating property and share of associates' profit stay with their assets in the denominator or leave both sides. Indian companies with large treasury books routinely get this wrong in their own decks.
- **Minority interests:** consolidated NOPAT with capital including minority interest, or strip both. Never mix — consolidated EBIT includes 100% of a partly owned subsidiary.

## Invested capital: two routes, reconcile both

```
Operating:  Net working capital (excl. excess cash, excl. debt in current liabilities)
          + Net PP&E + CWIP + right-of-use lease assets
          + Goodwill and acquired intangibles   [total-capital version only]
          + Capitalised R&D / brand investment  [where applicable]
          − Non-interest-bearing operating liabilities

Financing:  Total debt + lease liabilities + shareholders' equity + minority interest
          − Excess cash and non-operating investments
```

A gap between routes means something is misclassified. Apply the chosen definition identically to peers and every year of history, and state it in the report; an ROIC on a different basis from its comparison set is worse than none.

| Adjustment | Treatment | Why it can change the conclusion |
|---|---|---|
| Operating leases | IFRS 16 / Ind AS 116 (Indian listed entities from FY2020) already capitalise. US GAAP ASC 842 capitalises the balance sheet but keeps the whole lease cost in operating expense, depressing US EBIT versus an IFRS filer on identical economics. Pre-FY2020 Indian and pre-2019 US data: capitalise at ~8× annual rent or PV of disclosed commitments | Retail, QSR, airlines, hotels, logistics and hospitals look asset-light through lease accounting; unadjusted ROIC can be double the true figure, and 10-year ROCE series break silently at transition |
| Goodwill / acquired intangibles | Compute ROIC with and without. Not amortised under Ind AS or US GAAP; sits in capital until impaired | Excluding measures operations, including measures capital allocation; both needed |
| Cumulative impairments / write-offs | Add back cumulative goodwill impairments, restructuring write-offs and discontinued-operation losses to the denominator | Otherwise destroying capital shrinks the denominator and permanently lifts ROIC — the company is rewarded for the write-off |
| Excess cash | Subtract cash above operating need (roughly 2–5% of revenue, sector-dependent); state the assumption | Net-cash Indian IT/pharma can show ~25% ROE but 40%+ ROIC ex-idle cash; that gap is the capital-allocation problem, report it as such |
| Non-operating investments | Remove associates, listed holdings, group-company loans, surplus real estate, and the matching income. India: Section 186 loans, guarantees and group investments belong here | Endemic in Indian promoter groups; leaving them in understates operating return and hides where capital went |
| CWIP / construction in progress | Report ROCE including and excluding CWIP. India: Schedule III requires CWIP ageing and disclosure of overdue/over-budget projects — read before assuming it will earn | Mid-expansion cement/capital-goods earn nothing on CWIP but carry it; excluding shows return on working assets, including shows what shareholders get today |
| R&D and brand spend | For software, pharma, branded consumer: capitalise and amortise over economic life (3–5 years software, 5–10 pharma), add to capital | Expensing omits the principal asset from the denominator; largest single source of overstated ROIC in US technology and pharma |
| Revaluation reserves (India) | PPE at revalued amounts under Ind AS 16: flag it, consider historic-cost restatement for peers | Revaluation inflates equity and capital employed, depressing ROE/ROCE with no economic change |
| Average vs point-in-time | Average of opening and closing capital; beginning-of-period for ROIIC and acquisition years | Year-end capital after a December acquisition pairs old NOPAT with new capital and understates return; the reverse flatters |
| Gross vs net fixed assets | Cross-check with gross-invested-capital ROIC | An old, fully depreciated base earns a return nobody could earn rebuilding today, including the company at replacement |
| JVs and associates | Keep equity-method income and the investment, strip both, or proportionately consolidate | Much of the economics in Indian infrastructure, cement and towers sits outside consolidated operating lines |
