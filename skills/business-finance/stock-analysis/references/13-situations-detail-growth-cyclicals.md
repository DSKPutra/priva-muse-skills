# Loss-making growth and deep cyclicals — detail

Full metric tables, cycle-position checks, normalised-earnings method, trough anchors and survivorship tests behind main §§1–2. Open from `13-situations.md` when that situation is labelled. Every indicative range is indicative only: peer-set comparison and the company's own 5–10 year history override absolute bands, and jurisdiction rules must be verified as current before use.

## 1. Loss-making growth

**Recognise it.** Negative operating profit, revenue growth typically >20%, gross margin positive, opex dominated by sales/marketing and R&D, heavy share-based compensation, funding from equity rather than operating cash. Common in SaaS, consumer internet, D2C, quick-commerce, biotech, EV.

**What changes.** P/E, ROE and EV/EBITDA are undefined or meaningless. You are underwriting two separate questions that must be answered in order: (a) *are the unit economics positive?* and (b) *is there enough money to reach scale before the funding window closes?* A company losing money because it is spending ahead of a profitable unit is investable. One losing money on every unit sold is a subsidy, and growth makes it worse. Answer (a) first — if it fails, (b) is irrelevant.

**Primary metrics.**

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Contribution margin per unit | Revenue per order/customer − all direct delivery costs (COGS, fulfilment, payment gateway, support, hosting) | Positive and widening year on year | The single go/no-go test. Negative and static = the business scales its losses. |
| CAC payback | Fully-loaded S&M spend ÷ (new customers × monthly gross profit) | <12 months (SaaS <18) | Longer payback means growth must be funded externally for years; ties directly to dilution. |
| LTV/CAC | (ARPU × gross margin ÷ monthly churn) ÷ CAC | >3x on *gross* margin and realistic churn | Compute it yourself; management LTV usually uses revenue margin and optimistic churn. |
| Net revenue retention | Revenue from a cohort this year ÷ same cohort last year | >100% (SaaS >110%) | Above 100% the installed base grows without new sales spend — the strongest signal available. |
| Quarterly cash burn / runway | Burn = −(OCF − capex − lease payments) when negative; runway = (cash + undrawn committed lines) ÷ quarterly burn | >8 quarters, or clear path to breakeven inside runway | Under ~4 quarters, the next financing sets the price, not the fundamentals. |
| SBC as % of revenue | Share-based comp ÷ revenue | <10%; >20% is a material transfer to employees | SBC is a real cost paid in your ownership. |
| Fully-diluted future share count | Today's diluted count + shares implied by the capital still needed to reach breakeven | — | Value the company **per future share**, never per today's share. |

**Signals that invert.**
- **Revenue growth is a negative** if contribution margin is negative — every incremental sale enlarges the loss.
- **"Adjusted EBITDA" positive** is not profitability. Rebuild it to GAAP/Ind-AS operating profit and list every add-back. SBC, annually recurring "one-off" restructuring, capitalised software and marketing reclassified as "investment" are the four usual culprits.
- **Falling CAC** can mean brand strength — or that the company has stopped growing and is harvesting easy demand. Check volume, not just cost.
- **Rising capitalised R&D / content / development cost as a share of spend** flatters the P&L while cash burn is unchanged. Watch the ratio drift, not the level.

**The trap.** Modelling the business correctly and ignoring dilution. You can be right about the company and still lose most of your money because your claim on it shrank through successive down-rounds and rescue raises. The dominant risk for a pre-profit company is not competition — it is a closed funding window. Ask explicitly: at today's gross margin and a normalised opex base, at what revenue level does this break even, and does the cash on hand plus committed lines get there?

---

## 2. Deep cyclicals

**Recognise it.** Selling price is set by an external market, not by the company: steel, aluminium, copper, cement, sugar, paper, shipping rates, refining and petrochemical spreads, memory chips, PVC/soda ash, dry-bulk freight, hotels, airlines, real-estate developers, capital goods with long order cycles. Diagnostic test: pull 10–15 years of EBITDA margin — if the range spans a factor of three or more, and peaks/troughs line up across all peers simultaneously, it is a deep cyclical.

**What changes.** Nothing in the trailing P&L describes the business. Profits are set by the industry supply–demand balance, not company quality. Your entire job is to locate the company in the cycle, estimate mid-cycle earnings power, and determine whether the balance sheet survives the next trough.

### 2.1 The low-P/E-at-peak trap

**This is the single most expensive valuation error in equity analysis. Treat any cyclical trading at a low trailing P/E as a red flag until proven otherwise.**

The mechanics: at the cycle peak, realisations and margins are at decade highs, so **E** is inflated far above sustainable levels. The market, which can see this, correctly assigns a **low multiple** to an earnings number it knows is temporary. The resulting 4–6x P/E is not a mispricing — **it is the market's forecast of an earnings collapse.** The stock then de-rates on falling earnings *and* often a falling multiple, producing losses far larger than the apparent cheapness implied.

The inverse is equally important and equally counter-intuitive: at the trough, earnings are near zero or negative, so the P/E is enormous, meaningless or undefined. **A high or infinite P/E on trough earnings frequently marks the best entry point in the entire cycle.** Cyclical returns are made by buying at high/no P/E on depressed earnings and selling at low P/E on peak earnings — the exact opposite of what a screen instructs.

Confirm which end of the cycle you are at, using at least three independent checks:

| Check | Peak signature | Trough signature |
|---|---|---|
| EBITDA margin vs own 10-year band | At or above 90th percentile | Bottom decile, or negative |
| Trailing P/E | Low (4–8x) and falling | Very high, negative or undefined |
| P/B | Above 10-year median, often 2–4x | Near or below 1x |
| Capacity utilisation / occupancy / freight rate | >90%, spot above contract | Below cash-cost for marginal producers |
| Industry capex and new-project announcements | Booming; greenfield everywhere | Projects cancelled; consolidation, closures |
| Dividend yield and payout | High yield on peak EPS (looks attractive) | Cut or suspended |
| Balance sheets across the sector | Deleveraging fast, net cash appearing | Rights issues, covenant waivers, bankruptcies |

If margins are at a decade high and the P/E is 5x, **treat the stock as expensive**, and write that sentence explicitly in the report so the conclusion is not quietly reversed later by a screen output.

**Cross-check against the commodity itself.** Back out the realisation or spread implied by current earnings, and compare it to the long-run marginal cost of production (typically the 90th-percentile producer's all-in cost plus a return on capital). Prices persistently far above marginal cost are unsustainable by construction — high prices call forth the supply that destroys them.

### 2.2 Normalised earnings power

Build mid-cycle earnings before you value anything:

1. Pull 10–15 years (at minimum one full peak-to-peak cycle) of volume, realisation, EBITDA margin, EPS and ROCE.
2. Take the **median** (not mean — means are dragged by peak outliers) EBITDA margin across the cycle. Adjust upward only for structural, evidenced improvements: a new low-cost plant commissioned, captive power, backward integration, a permanent shift in the cost curve. Do not adjust for "management's efficiency programme".
3. Apply the mid-cycle margin to *current* capacity and a realistic utilisation, not to peak revenue. Volume growth is real and permanent; price is not.
4. Deduct maintenance capex-adjusted depreciation and a normalised tax rate to get mid-cycle EPS and mid-cycle ROCE.
5. Value on 10–14x mid-cycle EPS (indicative; varies widely by industry and rate regime), and cross-check with §2.4 anchors.

State clearly that mid-cycle EPS is an estimate, show the margin assumption, and show what the value is at ±200bps of margin.

### 2.3 The capacity cycle and cost-curve position

Cyclical profits are set by supply. Map it directly:

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Industry capacity pipeline | Announced capacity additions over next 3–5 years ÷ current industry capacity, vs expected demand CAGR | Additions below demand growth | Peer capex booms are the leading indicator of the next downturn, visible years before the P&L. |
| Cost-curve quartile | Company cash cost per tonne/unit vs industry cost curve | First quartile | A first-quartile producer survives the trough and buys distressed assets; a fourth-quartile one is a call option that can expire worthless. |
| Capacity utilisation | Output ÷ rated capacity | Compare to the 10-year band, not an absolute | Utilisation above ~90% precedes price spikes; below ~70% precedes closures. |
| Contract vs spot mix | Share of volume on long-term contracts | Higher = smoother, lower peak | Determines how violently earnings move; changes the correct multiple. |
| Channel inventory | Distributor/port/warehouse stocks in weeks of demand | Below historical average | Restocking and destocking amplify the apparent cycle by months. |
| Vertical integration | Share of key input self-supplied (ore, power, feedstock) | Higher in input-cost-driven cycles | Integration moves the company down the cost curve and stabilises the spread. |

Also track imports/exports, anti-dumping and safeguard duties (**India:** DGTR investigations and Finance Ministry notifications; **US:** Section 232/301 tariffs and ITC determinations). Trade protection is often the difference between a domestic producer's peak and trough, and it expires on a known date.

### 2.4 Valuation anchors that work at the trough

At the trough, earnings-based multiples break entirely. Switch to:

| Anchor | How to compute | Indicative use | Why it matters |
|---|---|---|---|
| P/B | Market cap ÷ tangible book | Compare to the company's own trough (often 0.5–0.8x) and peak (2–4x) | Book is a stable measuring stick when earnings are near zero. |
| EV per unit of capacity | EV ÷ tonnes, barrels/day, MW, rigs, rooms, TEU, wafer starts | Versus greenfield build cost per unit | Directly comparable across peers and against new supply economics. |
| EV / replacement cost (Tobin's Q) | EV ÷ estimated cost to rebuild the asset base today | <1 at trough; >1 invites new supply | This is *both* the valuation floor and the mechanism of recovery: below replacement cost, nobody builds, supply stops growing, and prices eventually recover. |
| Price / normalised earnings power | Market cap ÷ mid-cycle net profit (§2.2) | 10–14x indicative | Keeps you honest about what the business earns through a cycle. |
| EV / mid-cycle EBITDA | Use mid-cycle, never trailing | 5–8x indicative for heavy industry | The only EV/EBITDA formulation that is not cycle-contaminated. |

Sanity check every asset-based anchor: what would it cost, and how many years would it take, to build this asset base today — including land, environmental clearances and grid/port connectivity? An asset that cannot be replicated for regulatory reasons is worth more than its accounting value; an obsolete asset is worth less than book regardless of what the balance sheet says.

### 2.5 Surviving the trough

The cycle can be right and the equity still be wiped out if leverage was set against peak cash flow. Survivorship *is* the thesis: the surviving low-leverage operator captures the exiting competitor's volume and earns super-normal returns for years.

- Compute **net debt ÷ mid-cycle EBITDA**, never trailing peak EBITDA. Indicative comfort: below 2.5x for a deep cyclical; above 4x on mid-cycle numbers is a solvency question, not a leverage ratio.
- Stress-test at the **worst realisation of the last downcycle**: does EBITDA cover interest plus maintenance capex? If not, count the quarters of liquidity available.
- Line up the **debt maturity schedule against the expected trough years**. A refinancing due in the trough is the single most common route to permanent equity loss.
- Check covenant headroom (usually net debt/EBITDA and interest cover), fixed-vs-floating mix, and contractually committed capex that cannot be cancelled.
- Do the same for the two or three weakest peers. Their distress is your company's opportunity — or the trigger for a sector-wide price collapse as they dump inventory.

**The trap, restated.** Buying a cyclical because it screens cheap on trailing earnings, high ROE and a fat dividend yield — all three of which peak together, at exactly the wrong moment.
