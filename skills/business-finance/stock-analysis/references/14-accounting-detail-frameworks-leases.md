# Frameworks, inventory, R&D and leases — detail

Full detail behind main §§1–6 of `14-accounting-comparability.md`. Open from there when that difference is live for the peer set. Ranges indicative only; peer median and own history override absolute bands.

---

## 1. The comparability gate — record the framework before anything else

Open the basis-of-preparation note (first note to the accounts) and the audit report, and record the **exact** framework for every company in the set — not "IFRS-ish". The distinctions that matter:

| Framework | Where you meet it | What to remember |
|---|---|---|
| IFRS as issued by the IASB | Most non-US listings, many 20-F filers | The reference dialect |
| EU-endorsed IFRS | EU issuers | Endorsement lag and occasional carve-outs |
| US GAAP | 10-K/10-Q filers on EDGAR | LIFO allowed, R&D expensed, ASC 842 dual-model leases |
| **Ind-AS** (India) | Listed Indian companies, Schedule III Division II | IFRS-converged **with carve-outs** — a third dialect, not IFRS |
| Indian GAAP (I-GAAP) | Indian filings before the Ind-AS transition; small unlisted subsidiaries | Not comparable to Ind-AS; hard series break |
| J-GAAP / PRC GAAP / other local GAAP | Japan, China A-shares, several EMs | Goodwill amortisation, different consolidation practice |

Cross-checks worth two minutes each:

- **ADRs and 20-F filers:** a 20-F may be prepared under IFRS with **no** US GAAP reconciliation. Do not assume a US listing means US GAAP numbers.
- **India:** every listed Indian company publishes **standalone and consolidated** statements. Use consolidated unless you are explicitly analysing the parent; mixing the two across years is one of the most common silent errors in Indian data.
- **India — Ind-AS carve-outs that change numbers:** bargain-purchase gains go to capital reserve via OCI rather than the P&L; investment property is carried at **cost only** (fair value disclosed in a note); a first-time-adoption option allows continued capitalisation of exchange differences on long-term foreign-currency monetary items; foreign-currency convertible bonds may be equity-classified where IFRS would create a derivative liability.

**Why it matters:** EV/EBITDA, ROCE, net debt/EBITDA, gross margin and P/S are not defined identically across these dialects. If the framework column is missing from your comp sheet, every ranking downstream is partly a ranking of accounting policy.

---
---

## 2. The break-list: which differences actually move ratios

Not all GAAP differences are worth your time. These are the ones large enough to change a conclusion, ordered roughly by how often they do:

| Difference | IFRS / Ind-AS | US GAAP | Metrics it corrupts |
|---|---|---|---|
| Operating leases | On balance sheet; rent split into D&A + interest | Dual model; operating lease stays a single operating cost | EBITDA, EBIT, net debt, EV/EBITDA, ROCE, interest cover |
| Inventory costing | LIFO prohibited | LIFO permitted | Gross margin, inventory days, asset turnover, ROCE, cash tax |
| Development costs | Capitalised when IAS 38 criteria met | Mostly expensed (narrow software/cloud exceptions) | EBIT, EBITDA, CFO, capex, FCF, invested capital |
| Impairment reversal | Permitted (not goodwill) | Prohibited | Asset base, depreciation, later-year earnings |
| PPE revaluation | Revaluation model permitted | Cost only | Equity, D&A, ROE, ROCE, P/B |
| Defined-benefit pensions | Net interest on net liability; remeasurements to OCI | Expected return on plan assets in P&L | Operating and net margin, EPS |
| Interest/dividends in cash flow | Policy choice of section | Largely fixed | CFO, FCF, FCF yield |
| Goodwill | Impairment-only | Impairment-only (public); amortisation alternative elsewhere | EBIT, ROCE, book value |
| Bargain purchase gain | **Ind-AS:** capital reserve. IFRS: P&L | P&L | Reported PAT in acquisition years |
| Investment property | IAS 40 fair-value model permitted (**Ind-AS: cost only**) | Cost | Real-estate earnings, book value, P/B |

Use this as a triage list: identify the two or three rows that are live for the peer set in front of you and fix those. Do not attempt a full GAAP-to-GAAP conversion — it is not achievable from public data, and the residual noise is smaller than the errors you would introduce.

---
---

## 3. Inventory costing — LIFO vs FIFO/weighted average

**What to do.** For US filers, read the inventory note for the **LIFO reserve** (the FIFO-minus-LIFO difference) and for any **LIFO liquidation** disclosure. Restate to a FIFO basis before comparing to IFRS or Ind-AS peers:

- Inventory (FIFO) = reported inventory + LIFO reserve
- Equity (FIFO) = reported equity + LIFO reserve × (1 − tax rate)
- COGS (FIFO) = reported COGS − increase in LIFO reserve during the year
- Deferred tax liability increases by LIFO reserve × tax rate; net debt is unchanged

**Why.** In an inflationary period LIFO charges newer, higher costs to COGS. The US filer shows a lower gross margin, a smaller inventory balance and a lower cash tax bill than an economically identical IFRS peer — so it looks less profitable *and* more capital-efficient at the same time, and asset turnover, inventory days and ROCE comparisons are all meaningless. A **LIFO liquidation** (selling old, cheap layers) does the reverse: a non-repeatable gross-margin gain, to be stripped under §19.

**India:** LIFO is prohibited under Ind-AS 2, as under IFRS. The Indian check is different — confirm the cost formula (FIFO vs weighted average), overhead absorption at abnormal capacity, and the basis of net-realisable-value write-downs in the inventory note.

---
---

## 4. Development cost capitalisation vs expensing

**What to do.** Pull, from the intangibles note and the investing section of the cash flow statement: additions to internally generated intangibles, the amortisation charged on them, the carrying value of assets under development, and total R&D spend from the expense note or MD&A. Compute:

| Metric | Definition / how to compute | Indicative healthy range | Why it matters |
|---|---|---|---|
| Capitalisation rate | Capitalised development ÷ total R&D spend | Low and *stable*; a rising trend is the signal | A rate drifting upward converts current cost into a future asset — the cheapest way to buy margin |
| Capitalised dev ÷ EBIT | Annual capitalised additions ÷ EBIT | Material above ~10% | Sizes the EBIT overstatement versus a full-expensing peer |
| Amortisation ÷ capitalised additions | Yearly amortisation ÷ additions | Approaching 1.0 in steady state | Persistently below 1.0 means the asset balance is inflating; write-off risk builds |

*Indicative ranges vary by market, cycle and period; the company's own history and the peer median override any absolute band.*

**The common baseline.** The only reliably comparable treatment across an IFRS/Ind-AS and US GAAP peer set is to **expense everything**: reduce EBIT/EBITDA by capitalised additions, add back the related amortisation, reduce CFO by the same additions (they sit in investing), and remove the intangible from invested capital. Do it for every member of the set, including the ones that already expense (where the adjustment is zero), and state that you did.

**Why.** Capitalisation simultaneously inflates EBIT, EBITDA, CFO *and* invested capital, and deflates capex-adjusted FCF. It is the single largest comparability gap in pharma, software, autos and engineering peer sets, and a well-worn earnings-management lever — capitalising in bad years, writing off in a "kitchen sink" year.

---
---

## 5. Leases — IFRS 16 / Ind-AS 116 vs ASC 842

Confirm the convention for each company, then extract the same five items from every one: right-of-use asset, lease liability (current + non-current), ROU depreciation, lease interest, and the undiscounted maturity table with the discount rate.

| | IFRS 16 / Ind-AS 116 | ASC 842 operating lease | ASC 842 finance lease |
|---|---|---|---|
| Balance sheet | ROU asset + lease liability | ROU asset + lease liability | ROU asset + lease liability |
| Income statement | Depreciation + interest | **Single operating lease cost** (straight-line) | Depreciation + interest |
| EBITDA effect | **Inflated** (rent removed) | None | Inflated |
| Reported debt in most screeners | Often excluded from "total debt" despite being a liability | Excluded | Sometimes included |
| Cash flow classification | Principal in financing → **CFO inflated** | Entirely in operating → CFO unaffected | Principal in financing |

**Why.** For a lease-heavy business the difference is not cosmetic: retail, airlines, telecom towers, hotels, QSR, hospitals, diagnostics and 3PL logistics can see EBITDA move by tens of percent and reported debt by a multiple of pre-lease net debt. An unadjusted EV/EBITDA screen ranks the IFRS lessee as cheap and the US operating lessee as expensive, purely because of where rent sits. IFRS 16 also inflates CFO because only the interest portion stays in operating — so FCF-based screens are corrupted in the same direction.

**Watch the discount rate.** The incremental borrowing rate is management's estimate. A low rate inflates the ROU asset and liability and back-loads interest; compare the disclosed rate to the company's own marginal borrowing cost and to peers. A rate materially below the bond curve is a soft red flag and distorts the liability you are about to add to net debt.

---
---

## 6. Building lease-neutral EBITDA and lease-inclusive debt

Compute **both** conventions across the *entire* peer set, then pick one, apply it to everyone, and say which you used. Never mix.

**Convention A — pre-IFRS 16, "everyone pays cash rent" (EBITDAR-style, then deduct rent).** Best for operating comparisons and margin trends across the transition year.

- For IFRS/Ind-AS filers: EBITDA(A) = reported EBITDA − cash lease payments (principal + interest from the cash flow statement), i.e. remove the rent benefit.
- For US operating-lease filers: EBITDA(A) = reported EBITDA (already after rent).
- Net debt(A) = interest-bearing debt only; exclude all lease liabilities from both sides.
- Capital employed(A) excludes ROU assets.

**Convention B — fully capitalised, "all leases are debt".** Best for leverage, credit and EV work.

- EBITDA(B) = EBITDA before all lease costs (add back rent for US operating lessees; IFRS filers already exclude it).
- Net debt(B) = interest-bearing net debt + lease liability. For US operating leases, use the reported ASC 842 operating lease liability where available; if you must estimate, use the present value of the disclosed maturity table at the company's marginal borrowing rate. A crude 8× rent multiple is a last resort — say so if you use it.
- Capital employed(B) includes ROU assets; EV includes lease liabilities.

| Ratio | Restate under | Why |
|---|---|---|
| EV/EBITDA | B (EV and EBITDA both lease-inclusive) | The only internally consistent lease treatment for a multiple |
| Net debt/EBITDA | B, and report A alongside | Rating agencies and covenants differ; a turn of leverage is a rating notch |
| Interest cover | B: EBITDA(B) ÷ (interest + lease interest) | Rent is a fixed charge whether or not GAAP calls it interest |
| ROCE | Include ROU assets in capital employed when using B | Omitting them flatters a lease-heavy retailer's ROCE |
| EBITDA margin trend across the transition year | A | Otherwise the adoption year shows a fake margin expansion |

**Why this matters more than it looks.** Leverage screens, covenant headroom and "cheapness" all shift by turns of EBITDA depending on convention. Most screeners exclude lease liabilities from "total debt" — meaning a lease-heavy IFRS retailer can appear both high-EBITDA and low-debt in the same row. That is not an opportunity; it is a definition.

---
