# Valuation detail — EV bridge, discount rate and DCF mechanics

Detail for `06-valuation.md`. Open when building the enterprise-value bridge, deriving WACC/Ke, or building and sensitising a DCF. The main file holds the order of operations and the reverse-DCF discipline; this file holds the line-item hunts and input choices that decide whether the arithmetic is right.

## Building the enterprise value bridge

Most "cheap on EV/EBITDA" findings are arithmetic errors in EV. Build the bridge explicitly, present it as a table in the report, and reuse the same bridge everywhere.

```
  Fully diluted market cap
+ Total debt (short-term + long-term + current maturities)
+ Capitalised lease liability
+ Preference shares / CCPS at redemption or conversion value
+ Non-controlling (minority) interest
+ Net underfunded pension / OPEB / gratuity, net of deferred tax
+ Contingent consideration, earn-outs, put options over NCI
+ Other debt-like items
− Surplus cash and equivalents
− Marketable securities and liquid investments
− Market or fair value of non-consolidated stakes (associates, JVs, listed holdings)
= Enterprise value
```

**Fully diluted share count.** Treasury-stock method for options and RSUs; if-converted for convertibles (either add the converted shares *or* add the bond to debt and interest back to earnings — never both, never neither); warrants; unvested and unexercised ESOP pools from the share-capital note. *India:* compulsorily convertible preference shares and debentures are common in recently listed new-age and PE-funded companies — convert them. *US:* SBC-driven dilution in technology can run 2–4% a year, so a count lifted from the 10-K cover understates the claim on the business.

**Cash: surplus, not total.** Only cash the business could actually distribute is deductible. Carve out (a) operating cash, roughly 2–5% of sales, (b) cash trapped where repatriation triggers tax, (c) regulatory, margin, escrow and customer-float balances (exchanges, brokers, payment companies — see `sectors/exchanges-payments.md`), (d) cash earmarked for an announced acquisition or declared dividend. *India:* surplus treasury usually sits in "current investments" as liquid mutual funds rather than in "cash and cash equivalents" — read both lines. If you deduct the investments, remove their yield from EBIT as well, or you double-count the treasury.

**Leases.** Post-IFRS 16 / Ind AS 116 / ASC 842 the liability is on the balance sheet: add it. For pre-transition years, capitalise at the present value of committed rentals, or 8x annual rent as a rough proxy, so the historical EV series is continuous. Retail, QSR, aviation, hospitality and logistics are where omitting this changes the conclusion, not the decimal.

**Minorities and associates are two halves of one discipline.** If consolidated EBITDA includes 100% of a 60%-owned subsidiary, add the minority interest to EV — ideally at market value or at the multiple you are applying, not at book. Conversely, associates and JVs are equity-accounted, contributing profit but no EBITDA: deduct their value from EV *and* strip the share of associate profit out of your earnings figure. Doing one without the other is the most common silent error in Indian conglomerate and holdco analysis.

**Pensions and gratuity.** Add the defined-benefit obligation net of plan assets, tax-effected. Material in older US and European industrials; in India the gratuity and leave-encashment provisions are usually smaller but must still be read in the employee-benefits note. A pension deficit approaching the market cap makes the equity a residual claim on an insurance liability, not on the operating business.

**Other debt-like items to hunt for:** reverse factoring and supply-chain finance hidden in trade payables, receivables securitised with recourse, asset-retirement and mine-closure obligations, litigation and tax provisions with a probable outflow, deferred acquisition consideration, promoter and related-party loans, perpetual instruments (AT1 for banks), and take-or-pay or capacity commitments in the contingent-liabilities note.

**The pairing rule.** An equity claim belongs in a numerator only with an equity metric; an enterprise claim only with an enterprise metric. P/EBITDA and EV/net-income are meaningless. If minority interest sits in EV, the earnings figure must be pre-minority.

## Deriving the discount rate

Never take a WACC from a screener. Derive it, state every input, and date it — a discount rate is a statement about a specific market on a specific day.

```
Ke   = Rf + β × ERP + CRP  (+ any size / illiquidity premium)
WACC = Ke × E/(D+E) + Kd × (1 − t) × D/(D+E)
```

- **Risk-free rate.** Use the long government bond yield *in the currency of the cash flows*, roughly duration-matched. India: the 10-yr G-Sec. US: the 10-yr Treasury. For a sovereign carrying real default risk, subtract the country's default spread from its local bond yield to get a true risk-free rate, then add the country risk premium back explicitly at the equity level — otherwise the same risk is counted twice.
- **Equity risk premium.** Use a consistently sourced mature-market ERP; 4.5–5.5% is the usual working range. Prefer an implied (forward-looking) ERP over a long historical average when rates have moved sharply, and use the *same* ERP for every company in a comparison.
- **Country risk premium.** For emerging markets, CRP ≈ sovereign default spread (from rating or CDS) × the ratio of equity to bond volatility, typically 1.0–1.5x. For India this has historically added roughly 2–3 percentage points. Apply CRP by **revenue exposure, not listing venue**: an Indian-listed IT exporter earning 80% of revenue in the US carries far less India risk than a domestic cement maker listed alongside it.
- **Beta.** Prefer a bottom-up beta — unlever peer betas, average, relever at the target capital structure: `βL = βU × (1 + (1 − t) × D/E)`. Regression betas for Indian mid- and small-caps are dominated by illiquidity and index composition and are close to noise; if you must use one, apply the Blume adjustment (`0.67 × raw + 0.33 × 1.0`) and disclose the window and index. A sub-1.0 beta on a highly operationally leveraged cyclical is a data artefact, not a finding.
- **Cost of debt.** Use the yield to maturity on traded bonds, or build it synthetically: risk-free + a default spread implied by interest coverage or credit rating. Do **not** use the historical average interest cost from the P&L — it reflects debt raised in a different rate regime and understates the marginal cost of new borrowing. Tax-effect at the marginal, not the effective, rate, and only to the extent interest is actually deductible.
- **Weights at market value**, using the target or sustainable capital structure rather than a temporarily distressed or temporarily cash-rich one.
- **Size and illiquidity premia** are contested. Adding 200bps to WACC to express "this is a risky small-cap" is crude and buries the judgement inside a compounding exponent. Prefer conservative cash flows plus a wider margin of safety.

**The currency-consistency rule.** Discount nominal INR cash flows at a nominal INR rate; nominal USD cash flows at a nominal USD rate; real cash flows at a real rate. Never mix. An INR WACC is structurally several points above a USD WACC purely because of the inflation differential — and therefore an INR terminal growth rate of 4% is *deeply* conservative where a USD 4% would be aggressive. To value a cross-border business, either (a) model in the functional currency and translate the resulting value at spot, or (b) translate the cash flows year by year at forward rates built from the inflation differential, `FX_t = FX_0 × ((1+i_local)/(1+i_foreign))^t`, and discount at the foreign rate. Both are correct; half of each is not. Where the company's revenue and its debt sit in different currencies, that mismatch is a risk to model in the scenarios, not a rate to average.

**Do not double-count risk.** If the bear scenario already models the asset being expropriated, do not also add a political-risk premium to WACC. Risk belongs either in the cash flows or in the rate — choose one and say which.

## Building the DCF

```
FCFF = EBIT × (1 − cash tax rate) + D&A − capex − ΔNWC   →  discount at WACC  →  EV
FCFE = FCFF − interest × (1 − t) + net borrowing          →  discount at Ke    →  equity value
```

- **Set the forecast horizon equal to the competitive advantage period**, typically 5–10 years, and only as long as you can name a mechanism that keeps ROIC above WACC. Beyond it, fade incremental ROIC toward the cost of capital. A model in which excess returns never fade has assumed its own conclusion.
- **Terminal value, done properly:** `TV = NOPAT_{n+1} × (1 − g/ROIC_terminal) ÷ (WACC − g)`. The `g/ROIC` term is the reinvestment that growth must be paid for; a terminal value growing at 5% forever with no reinvestment is free money and is wrong. Cap `g` at long-run **nominal** GDP in the same currency.
- **Cross-check the terminal value against an exit multiple** and report the implied exit EV/EBIT. If perpetuity growth implies an exit multiple above today's or above the historical median, the model is smuggling in a re-rating.
- **Report the terminal-value share of present value.** Above 75–80% means the DCF is a terminal-value assertion with a spreadsheet attached. Say so rather than hiding it.
- **Treat SBC as a cash cost** (or model the resulting dilution). Adding it back and calling the result FCF overstates owner returns by exactly the amount transferred to employees.
- **Use mid-year discounting** where cash flows arrive evenly; it typically lifts value 3–5% and is the honest convention.
- **Bridge EV back to equity value** with the same bridge in reverse — EV − debt − leases − minorities − pension deficit + surplus cash + non-consolidated stakes — then divide by the *diluted* count.
- **Sensitivity is not optional.** Produce a two-way table of WACC (±150bps in 50bp steps) against terminal growth (±100bps), and a second on steady-state EBIT margin. Report the spread of outcomes, not the centre cell. If a 50bp WACC change moves value 30%, the DCF is a weak instrument for this company and the multiple and asset cross-checks must carry more weight — say that explicitly.
- **Reconcile to reality.** Compute implied terminal-year revenue, market share, reinvestment rate and ROIC, and check them against history, addressable-market size and base rates. A model that quietly has the company taking 60% of its market has an unstated assumption.
