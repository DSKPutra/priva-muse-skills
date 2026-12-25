# Restatements, periods, currency and tax — detail

Full detail behind main §§12–17 of `14-accounting-comparability.md`. Open from there when that difference is live for the peer set. Ranges indicative only; peer median and own history override absolute bands.

---

## 12. Restatements, prior-period errors and re-presentation

**How to detect one without being told.** Put last year's annual report next to this year's and compare the **comparative** column line by line. Any difference is a restatement, a reclassification, or a discontinued-operations re-presentation. This mechanical check finds restatements that were never announced as such.

**What to search for:** "restated", "reclassified", "prior period error", "Ind-AS 8" / "IAS 8", "revision to previously issued financial statements", and in the US, an **Item 4.02 8-K** (non-reliance on previously issued statements). In India, also check exchange filings for revised results, auditor qualifications carried into the next year, and any NFRA or SEBI action.

**Classify what you find** — the four types have very different meanings:

1. **Error correction / non-reliance** — a governance event. Among the strongest standalone predictors of further negative surprises. Treat as a hard flag, not a data-cleaning task.
2. **Voluntary accounting policy change** — read the justification; policy changes that raise reported profit deserve scepticism.
3. **Discontinued operations re-presentation** — benign, but it silently rebases historical revenue and margin; your prior-year series must be re-pulled.
4. **Business-combination measurement-period adjustment** — mechanical, but it moves goodwill and PPA amortisation retrospectively.

**Why it matters for data integrity.** Providers commonly store the **originally reported** figure for old years and the **restated** figure for recent ones. Multi-year growth rates and CAGRs computed across that seam are arithmetic nonsense, and the corruption is invisible in the output. When a restatement exists, rebuild the series from filings for the affected years.

---
---

## 13. Transition method and the adoption-year break

For every new standard adopted in your window (IFRS 16 / Ind-AS 116, IFRS 15 / Ind-AS 115, IFRS 9 / Ind-AS 109, ASC 842 / 606 / 326 CECL, IFRS 17), determine the transition method:

- **Full retrospective** — comparatives restated; the series is continuous.
- **Modified retrospective / cumulative catch-up** — comparatives **not** restated; a plug goes to opening retained earnings. The adoption year is a hard break, and growth, margin and leverage computed across it are meaningless.

Mark the transition year on every chart you build and in any table spanning it.

**India — the series breaks you will actually hit:**

| Break | Effect on the series |
|---|---|
| I-GAAP → Ind-AS (phased from FY2017 for larger companies, FY2018 for the rest) | Pre-transition years are a different framework. Long-run charts crossing this point mix two GAAPs. |
| GST / excise removal from revenue (FY2018) | Reported revenue steps down for manufacturers with no economic change (§7). |
| Ind-AS 115 for real estate (POC → completed contract) | Developer revenue and PAT series discontinuous and lumpy thereafter. |
| Ind-AS 116 leases (FY2020) | EBITDA and reported debt step up for lease-heavy sectors. |
| Section 115BAA tax election (from FY2020) | Statutory rate step-down plus one-off deferred-tax remeasurement (§17). |

**US/global equivalents:** ASC 606 (2018-19), ASC 842 (2019), CECL for lenders (2020-23 phased), IFRS 17 for insurers (2023) — IFRS 17 in particular broke the entire historical earnings series for insurers; do not chart through it.

---
---

## 14. Fiscal-year misalignment and TTM reconstruction

Record every company's fiscal year-end. Common patterns: **India and Japan 31 March**; many US retailers a **52/53-week year** ending late January/early February; Australia and several others 30 June; most of the rest 31 December.

**Rules:**

- If year-ends differ by **more than one quarter**, do not compare annual figures — rebuild a **trailing-twelve-month** series from quarterly data so every company covers the same calendar window, and state the window explicitly ("TTM to 30 June 2026").
- Beware the **label collision**: an Indian "FY25" means the year ended March 2025; a US "FY2025" often means calendar 2025. Comparing them offsets the economic period by nine to twelve months.
- Flag **53-week years** (an extra ~2% of trading in retail) and remove the extra week before computing growth.
- Flag **stub / transition periods** when a company changes its year-end — a 9-month or 15-month "year" destroys every ratio computed on it.
- **India:** quarterly results under SEBI LODR are limited-reviewed, not audited, and **Q4 is a balancing figure** (audited full year minus the three reviewed quarters). True-ups cluster there, so a TTM built through a Q4 inherits them. See `03-earnings-quality.md`.

**Why.** A one-quarter offset is enough to place two companies on opposite sides of a commodity move, a rate cycle or a demand shock — making one look like a share-gainer when it is merely earlier in the calendar.

---
---

## 15. Currency — presentation, functional and translation

**What to identify:** the presentation currency, the functional currency of the major operating subsidiaries, the translation method (current-rate: assets/liabilities at closing rate, P&L at average rate, difference to OCI as the cumulative translation adjustment), and whether any subsidiary sits in a hyperinflationary economy requiring IAS 29 / Ind-AS 29 restatement. Check whether the company **changed** its presentation currency in the period — this silently rebases the entire history.

**Conversion rules when comparing across currencies (get these wrong and you inject percentage-point errors):**

- Income statement and cash flow items → **average rate** for the period.
- Balance sheet items → **closing rate** at the period end.
- Never apply today's spot rate to historical years — it destroys the growth series by re-denominating each year at a rate it never traded at.
- Ratios that are currency-on-currency (margins, turnover, leverage, ROCE) need **no** conversion. Convert only when comparing absolute size, EV, or per-share values.
- **India:** figures are in **₹ crore** (1 crore = 10 million) or **₹ lakh** (1 lakh = 0.1 million). Unit errors between crore, lakh, million and billion are the single most common arithmetic failure in cross-market work. Restate everything to one unit at the point of extraction and label the column.

**Where the FX distortion shows up:** read the CTA balance in equity (a large and growing CTA means a big translation exposure) and the FX gain/loss line in the P&L (transaction exposure, often on foreign-currency debt — this is a financing item, not operating performance, and must be normalised out under §19).

---
---

## 16. Constant-currency and organic-growth reconciliation

Find management's bridge from reported growth to organic/constant-currency growth: **FX · acquisitions · divestments · scope and accounting changes · extra trading week**. If it is not disclosed, rebuild it yourself from segment and acquisition disclosures.

**Verify, do not accept:**

- Acquisitions are excluded from "organic" for the full **12-month anniversary**, not just the stub period.
- Divestments are removed from the **base year** too, not only the current one.
- Constant currency uses prior-year average rates applied to current-year local results — not closing rates.
- The definition did not change between years (it often does, always in a flattering direction).

**Why.** "Organic" is an unaudited, company-defined term. Without a like-for-like bridge you cannot distinguish execution from a currency tailwind or from debt-funded bolt-on M&A — and those three deserve completely different multiples. A company whose entire growth premium is FX will de-rate the moment the currency turns, and one whose growth is acquisition-funded is buying its growth with the balance sheet you are also valuing.

---
---

## 17. Deferred tax, effective tax rate and tax-regime differences

**What to do.** Reconcile the effective tax rate to the statutory rate using the tax note, and identify the drivers: tax holidays and incentive regimes, geographic mix, unrecognised deferred tax assets, prior-year settlements, and one-off remeasurements. Then form a view on the **sustainable** rate and use it in normalised earnings.

| Check | How | Why it matters |
|---|---|---|
| ETR vs statutory rate | Tax note reconciliation, 5 years | A persistent gap must have a named, dated cause — holidays expire |
| Cash tax vs P&L tax | Tax paid in the cash flow statement ÷ PBT | A large persistent gap points to capitalisation, accelerated depreciation, or aggressive positions |
| Deferred tax asset recognition | DTA note; unrecognised losses | Recognising a DTA on carried-forward losses creates non-cash profit; US GAAP uses valuation allowances, IFRS a single probability model |
| Rate-change remeasurement | One-off tax line in the year of a statutory change | Non-repeatable; strip from normalised earnings both ways |

**Why it matters for comparability.** Cross-border comparisons on net margin, ROE and P/E are dominated by tax regime, not operating performance. Compare at **EBIT/EBITDA**, or normalise every peer to a sustainable tax rate, before drawing a bottom-line conclusion. Presentation also differs: IFRS/Ind-AS classify all deferred tax as non-current, and IFRS has no valuation-allowance mechanic.

**India:** the concessional regime under section 115BAA (from FY2020) produced both a permanent step down in the statutory rate and a **one-off deferred-tax and MAT-credit remeasurement** in the year of election. Any margin or EPS series crossing that point contains a policy step and a one-off; separate them. Also check SEZ / export-incentive holidays with known expiry dates — an IT or pharma peer enjoying a holiday that lapses next year has a structurally rising tax rate that the trailing P/E does not show.

---
