# Governance Detail — Capital Allocation, Guidance and Ownership

Detail for `references/08-governance.md` §2–§4. Open when building the deployment ledger, computing RoIIC, scoring buybacks/acquisitions, tabulating guidance, or reading promoter/insider holding changes. Indicative ranges vary by market, cycle and period; peer and own-history comparison override every absolute band.

## 2. Capital allocation: build the deployment ledger

Over a decade, capital allocation is the largest single driver of per-share value, and it is the most persistent, most predictive management trait you can observe. Do not assess it with adjectives. Build a ledger.

**The method.** For the last 7–10 years, tabulate every source and use of capital, then attach a return to each use.

| Column | What goes in it |
|---|---|
| Year | Fiscal year of commitment |
| Source | Operating cash flow, debt raised, equity raised, asset sale |
| Use | Maintenance capex, growth capex, acquisition, buyback, dividend, debt repayment, cash build |
| Amount | In reporting currency (₹ crore for India; state units) |
| Promised return | What management said at announcement: IRR, payback, capacity, accretion, synergy — quote it with the date and source |
| Realised outcome | Incremental revenue/EBIT actually attributable, capacity actually commissioned, synergies actually visible in the segment numbers |
| Implied incremental ROIC | Incremental NOPAT ÷ capital deployed, once the asset is ramped |
| vs WACC | Spread in basis points |

**Incremental ROIC — compute it properly.** Aggregate ROIC is dominated by legacy assets and hides recent decisions. Use return on incremental invested capital, lagged for ramp:

- RoIIC = (NOPAT_t − NOPAT_{t−n}) ÷ (Invested capital_{t−1} − Invested capital_{t−n−1}), with n = 3 to 5 years, and invested capital lagged by at least a year because capital does not earn on the day it is spent.
- Compute it on a rolling basis and plot it. A business with 25% aggregate ROIC and 6% RoIIC is a good business being converted into a mediocre one; that fact is invisible in the headline ratio and is exactly the sort of single-metric error the skill's governing principle warns against.
- Sanity-check against the growth identity: sustainable growth ≈ reinvestment rate × incremental ROIC. If management guides to growth that this identity cannot produce at their historical incremental returns, either the returns must improve (why?) or the growth requires external capital (dilution — §9).
- Cross-check with the definitions and normalisation rules in `references/05-returns-and-dupont.md`; do not re-derive invested capital differently here.

**Acquisitions.** Track cumulative goodwill and acquired intangibles as a share of total assets, and every subsequent impairment. Impairment is the accounting system finally admitting that the price paid exceeded the value received — a recurring impairment pattern is a confession of serial overpayment, and you should read each one as a repayment of a prior year's reported earnings. For serial acquirers, also run the roll-up distortions in `references/07-forensic-red-flags.md`: acquired growth presented as organic, restructuring charges that never end, and purchase accounting that suppresses acquired-entity revenue then flatters subsequent growth.

**Buybacks.** A buyback is a capital allocation decision like any other and must be scored on price, not on existence. Compare the average repurchase price to your own intrinsic-value estimate for that year, or as a proxy to the multiple (P/E, EV/EBIT, P/B) at repurchase against the company's own 10-year range. Buying back stock in the top decile of the historical multiple, while simultaneously issuing cheap equity or options to insiders, is value transfer dressed as shareholder return. India-specific: buybacks may be by tender offer (with the mandated reservation for small shareholders) or open market, and the tax treatment changed materially in October 2024 — proceeds are now taxed in the shareholder's hands as deemed dividend rather than through the company-level buyback tax, which changed the buyback-versus-dividend calculus for Indian issuers. Do not apply pre-2024 payout logic to post-2024 decisions.

**Dividends and debt paydown** are the honest options and should be scored positively when the alternative uses earn below WACC. A company with sub-WACC incremental returns that keeps reinvesting is destroying value more surely than one that pays out.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| RoIIC (3–5y) | Δ NOPAT ÷ Δ invested capital, lagged | Above WACC, and not falling | The only measure of whether *recent* decisions created value |
| ROIC − WACC spread | Aggregate ROIC less WACC, 5-year trend | Positive and stable | Sub-WACC growth destroys value; see `references/06-valuation.md` for WACC derivation |
| Cumulative FCF vs cumulative capital raised | Σ FCF (10y) ÷ Σ (equity + net debt raised) | >1 for a self-funding business | Distinguishes a compounder from a capital sink |
| Goodwill + acquired intangibles / total assets | From balance sheet | Judge against acquisition strategy | High values make reported ROE flattering and impairment risk structural |
| Cumulative impairments / cumulative acquisition spend | Sum both over 10 years | Near zero | Direct measure of M&A overpayment |
| Buyback multiple percentile | Multiple paid at repurchase vs own 10-year range | Below median | Tests whether buybacks were opportunistic or price-insensitive |
| TSR vs sector over CEO tenure | Total return, CEO start to now, against sector index | Above sector | The bluntest available scorecard; use as a check, never alone |

---

## 3. Guidance versus delivery: tabulate it, do not characterise it

Credibility is measurable. Build a table of every *quantified* forward statement management has made over the last 3–5 years and mark it to actual.

| Date | Source | Statement | Horizon | Target | Actual | Variance |
|---|---|---|---|---|---|---|
| e.g. Q2 concall | Transcript | "capacity commissioned by Q4" | 2 quarters | Commissioning date | Actual date | Slip in quarters |

Include: revenue growth, margin targets, capex budgets, capacity commissioning dates, order-book conversion, debt-reduction targets, acquisition synergies, product launch dates, store/branch openings, and stated payout policy. Then compute a hit rate and a mean *signed* error, because the sign matters: chronic over-promising is a credibility failure that should widen your discount rate; chronic sandbagging is a different behaviour with different implications for how to read current guidance.

**Where guidance lives.** US issuers typically give formal guidance in the earnings release furnished on Form 8-K, repeated in the 10-Q/10-K MD&A. Indian issuers frequently give no formal guidance in filings at all, and the commitments live only in the concall — which is why LODR Reg 46 transcript availability (audio/video within 24 hours, transcript within 5 working days) matters so much for this exercise. Read the transcripts, not the summaries.

**What to do with it.** A management team with a documented history of missing its own targets by wide margins has forfeited the right to have its forward statements used as an input in your model. State that explicitly and haircut the forecast, or model only what the existing asset base can produce. Conversely, a team that has hit dated, specific, falsifiable targets across a downturn has earned some forecast credibility — and note that the willingness to make *falsifiable* statements at all is itself a governance signal. Vague, unfalsifiable strategy language ("we will drive shareholder value") is an evasion, not a target.

---

## 4. Promoter / insider holding: level, trend and mechanism

The trend matters more than the level, and the mechanism matters more than the trend.

**Read the mechanism, not just the delta.** A rising promoter stake means very different things depending on how it rose: open-market purchases with personal cash (strong positive), creeping acquisition within the SAST 5%-per-financial-year limit (positive), a preferential allotment of shares or warrants to the promoter at a formula price during a depressed market (self-dealing dressed as commitment — see §9), or a fall in the denominator via buyback (mechanical, no signal). A falling stake can be an ordinary estate-planning sale, a pledge invocation (§5), a dilution because the promoter did not participate in a raise, or an inter-se transfer within the promoter group that is not a sale at all.

**India specifics.** Read the LODR Reg 31 shareholding pattern for at least 8–12 quarters, and read the *promoter group* table, not just "promoter" — stakes routinely migrate between family members, family trusts and promoter-group companies. Minimum public shareholding is 25%, so a promoter above 75% has a forced-sale overhang. The SAST open-offer trigger is 25%, and creeping acquisition beyond that is capped at 5% per financial year. Watch for promoter *reclassification* requests, which remove a person from the promoter group and with it certain disclosure and lock-in obligations — always ask why. For recently listed companies, map the IPO lock-in expiry calendar for promoter and pre-IPO investor shares, plus any anchor-investor lock-in; a known supply cliff is a price risk independent of fundamentals.

**US specifics.** The proxy beneficial-ownership table is a point-in-time snapshot with its own record date; use SC 13D/13G (and their amendments) plus Form 4 history to build the trend. 13D signals an activist or control intent, 13G a passive position; a conversion from 13G to 13D is a material event. Note that beneficial ownership includes shares acquirable within 60 days, so option-heavy insiders look larger than their economic exposure.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Promoter / insider holding % | Latest shareholding pattern or proxy table | Sector- and market-relative; stability matters more than level | Skin in the game aligns the controller with minorities |
| 8–12 quarter trend | Absolute change in percentage points | Flat or rising | Persistent decline means the best-informed holders are reducing |
| Mechanism split | % of stake change from open market vs allotment vs dilution vs inter-se transfer | Open-market purchases dominant | Distinguishes conviction from self-allotment |
| Free float and institutional share | 100 − promoter %; DII/FII split and trend | Adequate float for liquidity | Low float distorts price discovery and raises impact cost |
| Beneficial-ownership opacity | % of promoter stake held via trusts, offshore vehicles or layered entities | Low and explained | Opaque holding chains obscure who actually controls and who is pledging |
| Lock-in / lock-up expiry (recent IPOs) | Date and volume of each tranche unlocking | Mapped in advance | Predictable supply shock |

