# Non-GAAP, normalisation, share count, data and cash-flow integrity — detail

Full detail behind main §§18–24 and the full checklist of `14-accounting-comparability.md`. Open from there when that difference is live for the peer set. Ranges indicative only; peer median and own history override absolute bands.

---

## 18. Non-GAAP figures and the quality of the adjustments

**Reconcile every "adjusted" number back to the statutory number**, then tabulate the add-backs by type and by year.

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Adjusted-to-statutory gap | (Adjusted PAT − reported PAT) ÷ reported PAT | Small and non-recurring | A persistent gap is a measurable governance signal |
| Cumulative add-backs ÷ cumulative reported profit | Sum over 5–10 years | Well under a fifth of profit | Sizes how much of "earnings power" is a management assertion |
| Recurrence count | Consecutive years each "one-off" item appears | 1, occasionally 2 | Restructuring in five straight years is an operating cost with a euphemism |
| SBC ÷ revenue and SBC ÷ EBITDA | From the cash flow statement or the SBC note | Compare to sector, not absolute | SBC is a real cost of labour; adding it back overstates margin and, with buybacks, hides dilution |

*Indicative ranges vary by market, cycle and period; peer and own-history comparison overrides any absolute band.*

**Rules of thumb worth defending:** never accept an add-back for share-based compensation; treat recurring restructuring as operating cost; treat acquired-intangible amortisation as an adjustment you report **both ways** (§11); treat "one-off" litigation as recurring if the company is structurally litigious.

**India:** the equivalent is the **exceptional items** line under Schedule III (which sits between "profit before exceptional items and tax" and PBT) — there is no direct US analogue. Read the note behind it every year and track how often it is populated. Companies also present "adjusted EBITDA" in investor presentations that reconciles to nothing in the audited statements; use the statutory figures and rebuild adjustments yourself.

---
---

## 19. Symmetric normalisation of one-offs and cycle

Build a normalised earnings series by removing, **with identical rigour in both directions**:

- Gains: asset and stake sale gains, insurance recoveries, tax settlements in the company's favour, write-backs of provisions, bargain purchase gains, fair-value gains on investments, LIFO liquidation benefits.
- Losses: impairments, restructuring, litigation charges, forex losses on debt, business-interruption effects, one-time regulatory penalties.

Then, for cyclical sectors, use **mid-cycle margins over a full cycle** rather than the trailing year — commodities, autos, shipping, chemicals, cement and lenders are almost never representative in any single year.

**Why.** The habitual bias is to strip losses and keep gains, which mechanically inflates normalised earnings and makes a "normalised P/E" a marketing number. Symmetric normalisation is what makes mid-cycle P/E and EV/EBIT usable. **Document every adjustment with its note reference** — an undocumented normalisation cannot be audited by the next reader (including you, next quarter).

---
---

## 20. Share count, dilution and per-share integrity

**What to use.** **Diluted weighted-average shares from the EPS note**, not the current outstanding count from a data feed. Then:

- Adjust the entire historical per-share series for splits, bonus issues, share consolidations, and rights issues (via the **theoretical ex-rights price factor** — a rights issue is part capital raise, part bonus, and ignoring the factor creates a fake per-share drop).
- Add outstanding options, RSUs, warrants and convertibles — and check the anti-dilution mechanics of convertibles and any reset clauses.
- Include **all** share classes in market cap: dual-class, DVR lines (India), preference shares that are economically equity, and unlisted classes. Providers routinely capitalise only the primary listed line.
- Check shares held by an **ESOP/ESOS trust** and treasury shares — conventions differ on whether they are netted out.
- **India:** confirm the count against the shareholding pattern filed with the exchanges (promoter, public, DII/FII), and check for warrants issued to promoters on a preferential basis, which convert at a pre-set price and dilute on a known schedule.

**Why.** Unadjusted or partially adjusted per-share history creates fake growth and fake collapses. Multi-class and multi-line issuers — common in India, Brazil, Korea and Europe — are systematically mis-capitalised, which understates EV and makes the stock look far cheaper than it is. This is the most frequent single cause of a screener showing an implausibly low P/E.

---
---

## 21. Data-provider field definitions and error patterns

**Before you screen on a field, read its definition.** For every metric, answer:

- Does "**debt**" include lease liabilities, preference shares, acceptances/bill discounting, and perpetual instruments?
- Is "**EBITDA**" EBIT + D&A from the filing, or a vendor-standardised model? Does it include other income?
- Is "**EPS**" basic or diluted, reported or adjusted, continuing operations or total?
- Is the multiple on **trailing, forward-consensus, or last-fiscal-year** data — and if forward, how many contributors?
- Is the series **consolidated or standalone**? (India — providers sometimes splice.)
- Is the currency tag correct, and are units crore/lakh/million consistent?

**Then hand-verify the top three and bottom three hits of any screen against the primary filings before acting on it.** This is not optional diligence; it is the highest-yield twenty minutes in the whole process.

**Why.** Provider errors cluster precisely where screens are most extreme: misparsed exceptional items, a missing quarter in a TTM, a stale or unsplit share count, a mis-tagged currency, standalone spliced onto consolidated. The outliers a screen surfaces are disproportionately data artefacts rather than opportunities — which is exactly why the screen surfaced them. Source hierarchy and provider-specific quirks are in `01-data-sourcing.md`; the primary sources to fall back to are EDGAR (10-K/20-F/8-K, XBRL company facts) and, in India, the BSE/NSE announcement filings, the annual report PDF and MCA filings.

---
---

## 22. The cash-flow reconciliation integrity check

Run this on every company before you trust any income-statement-derived ratio.

| Check | How to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Cumulative CFO ÷ cumulative PAT | Sum both over 5–10 years | Around 1.0 or above for most non-financials | Persistent divergence is the single most reliable flag for revenue-recognition or capitalisation aggression |
| CFO − capex vs reported FCF | Rebuild from the statement | Should tie exactly | If it does not, the company's FCF definition excludes something — find out what |
| Cumulative FCF vs cumulative reported profit | Sum over a full cycle | Directionally consistent | Profit that never becomes cash over a decade is not profit |
| Interest/dividend classification | Read the cash flow statement sections | Restate to one convention across peers | IFRS permits choices; US GAAP largely fixes them |

*Indicative ranges vary by market, cycle and period; peer and own-history comparison overrides any absolute band.*

**The classification trap in detail.** Under IFRS/Ind-AS, interest paid may sit in operating **or** financing, and dividends received in operating **or** investing. Common IFRS practice puts interest paid in financing; US GAAP puts it in operating. For a levered company this means the IFRS filer's CFO is **higher** than an identical US filer's by the entire interest bill — and so is its FCF and FCF yield. Restate every peer to one convention (put interest paid in operating for all, or below CFO for all) and say which.

**Also watch:** supply-chain finance / reverse factoring (a borrowing that presents as trade payables and flatters CFO — disclosure is now required under both frameworks, so its absence is itself informative), receivables securitisation and factoring, capitalised interest, and capex reclassified between operating and investing. Cross-reference `04-balance-sheet-and-cashflow.md` and `07-forensic-red-flags.md`.

---
---

## 23. Sector gate — where comparability is a different language

Before applying any generic template, confirm the metric set is even defined for the industry. Establish comparability **inside the sector's own accounting language** first.

| Sector | The accounting fault line | Consequence |
|---|---|---|
| Banks / NBFCs | IFRS 9 / Ind-AS 109 expected credit loss vs US CECL vs legacy incurred-loss; IRAC norms in India | EBITDA and EV are meaningless; compare NII, NIM, provisioning coverage, GNPA/NNPA, capital adequacy |
| Insurers | IFRS 17 vs prior embedded-value regimes; Indian insurers on Ind-AS 104-era practice | The historical series is broken at the IFRS 17 boundary; use VNB, EV, combined ratio |
| Real estate / REITs | IAS 40 fair-value gains flow through the IFRS P&L (**Ind-AS: cost model only**); US GAAP cost | An IFRS developer's "profit" may be unrealised revaluation; use NAV, FFO/AFFO |
| Utilities / regulated | Regulatory deferral accounts and regulatory assets | Reported earnings reflect a regulatory compact, not free-market margin |
| Oil & gas E&P | Successful-efforts vs full-cost capitalisation | Asset base, DD&A and EBIT differ materially between identical wells |
| Miners | Stripping-cost capitalisation, reserve-based depreciation, rehabilitation provisions | Unit-cost and ROCE comparisons need identical policies |
| Shipping / airlines | Charter/lease structures, residual value and useful-life assumptions | Lease convention (§5-6) dominates every leverage metric |

Route to `references/sectors/_index.md` for the sector-specific metric set. The governing principle applies with full force here: for banks, insurers, REITs and miners the standard ratios are undefined or inverted, and forcing them produces confident nonsense.

**Audit reliability is a precondition, not a section.** If the auditor resigned mid-cycle, a material subsidiary is audited by a different small firm, there is a going-concern emphasis, an adverse ICFR opinion, or a recurring key audit matter on revenue recognition, then none of the above matters — the inputs are unreliable. Handle this before comparability work; see `08-governance.md` and `15-document-diligence.md`.

---
---

## 24. The comparability worksheet you must produce

Keep one row per company and carry it into the report. This is the artefact that makes a comp table auditable and stops someone (including you) from silently sorting a column and reintroducing the single-metric ranking error.

| Column | What it records |
|---|---|
| Framework | IFRS / US GAAP / Ind-AS / local GAAP; ADR reconciliation yes/no |
| Fiscal year-end and period used | e.g. "31 Mar; TTM to Jun-2026" |
| Currency and unit | Reporting currency; conversion rate convention used (avg for P&L, closing for BS) |
| Basis | Consolidated / standalone; minority share of PAT |
| Lease convention | A (pre-IFRS 16) or B (fully capitalised); lease liability added to net debt (yes/no) |
| Revenue basis | Gross or net; take rate if applicable |
| Inventory | LIFO restated to FIFO? LIFO reserve value |
| R&D | Expensed / capitalised; capitalisation rate; adjustment applied |
| Normalisations | List of items removed, with note references and sign |
| Breaks | Transition years, restatements, currency changes, stub periods flagged |
| Data source | Filing vs provider, and which fields were hand-verified |

Also record the peers you **excluded** and why. Peer-set construction itself is in `10-peer-set.md`; this worksheet is the comparability layer that sits under it.

State in the report, in one sentence: *"Peers are compared on [lease convention], [currency convention], [period], with [named adjustments] applied identically to all members; residual non-comparability is [X]."* If you cannot write that sentence, the comparison is not ready.

---
---

## Checklist

- [ ] Record the exact reporting framework for every company in a column; note Ind-AS carve-outs and whether an ADR has a GAAP reconciliation.
- [ ] India: use consolidated statements throughout; never splice standalone and consolidated across years.
- [ ] Identify the two or three GAAP differences that are actually live for this peer set; fix those, not all of them.
- [ ] Restate US LIFO filers to FIFO (inventory, equity, COGS, deferred tax) before any margin or turnover comparison.
- [ ] Compute the R&D capitalisation rate; build a full-expensing baseline across the whole set and say you did.
- [ ] Pull ROU assets, lease liabilities, ROU depreciation, lease interest, maturity table and discount rate for every company.
- [ ] Build both lease conventions (A: pre-IFRS 16; B: fully capitalised); apply one to all peers, state which, and under B put lease liabilities in EV and ROU assets in capital employed.
- [ ] Confirm gross vs net revenue recognition and reconcile take rate to revenue; flag any presentation change between years.
- [ ] India: flag the FY2018 excise/GST revenue step-down before computing any revenue CAGR across it.
- [ ] Track unbilled revenue ÷ revenue and (receivables + unbilled) days for POC businesses.
- [ ] Rebuild margins at EBITDA/EBIT where classification differs; define gross margin identically for all peers or do not use it.
- [ ] Reconcile PAT attributable to owners vs total; gross EV up for minority interest; handle associates consistently on both sides.
- [ ] Pull the PPA for recent deals; report ROIC with and without goodwill and quantify PPA amortisation as a share of EBIT.
- [ ] Compare last year's comparatives to this year's line by line to detect unannounced restatements; classify what you find.
- [ ] Identify the transition method for every new standard; mark adoption years on every chart.
- [ ] India: flag the I-GAAP→Ind-AS break, Ind-AS 115 for real estate, Ind-AS 116, and the 115BAA tax election.
- [ ] Align fiscal periods; rebuild TTM from quarterly data where year-ends differ by more than a quarter; strip 53rd weeks and stub periods.
- [ ] Use average rates for P&L, closing rates for balance sheet; never re-denominate history at today's spot; standardise crore/lakh/million at extraction.
- [ ] Rebuild the reported-to-organic growth bridge (FX, M&A, divestments, extra week) and verify the 12-month anniversary rule.
- [ ] Reconcile ETR to the statutory rate and to cash tax; normalise to a sustainable rate; identify expiring holidays.
- [ ] Reconcile every adjusted figure to statutory; count how many years each "one-off" recurs; never add back share-based compensation.
- [ ] Normalise gains and losses symmetrically, with a note reference for each adjustment; use mid-cycle margins in cyclicals.
- [ ] Use diluted weighted-average shares from the EPS note; adjust history for splits, bonuses and rights (TERP); capitalise all share classes.
- [ ] Read the provider's definition of every field you screen on; hand-verify the top and bottom three hits against primary filings.
- [ ] Run cumulative CFO ÷ cumulative PAT over 5–10 years; restate interest/dividend classification to one convention; check for reverse factoring, securitisation and capex reclassification.
- [ ] Apply the sector gate — confirm the metric set exists for banks, insurers, REITs, utilities, E&P and miners before comparing.
- [ ] Confirm audit reliability first; unreliable inputs void every adjustment above.
- [ ] Produce the comparability worksheet, list excluded peers with reasons, and write the one-sentence comparability statement in the report.
