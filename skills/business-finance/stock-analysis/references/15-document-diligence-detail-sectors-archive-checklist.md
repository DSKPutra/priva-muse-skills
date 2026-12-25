# Primary-Document Diligence — Sector Documents, Archive Hygiene, Full Checklist (detail)

Full §§19–20 and the unabridged checklist for `references/15-document-diligence.md`; section numbers (§) refer to that document unless the section is in this file. Open for sector-specific primary documents (banks, insurers, REITs, miners, utilities, pharma), archive/provenance work, or the complete sign-off checklist.

---

## 19. Sector translation: which documents replace the standard set

The governing principle applies to documents, not just ratios. For several sectors, the documents above are secondary and the real disclosure lives elsewhere. Read the sector playbook before deciding what to prioritise.

| Sector | Read instead of / in addition to the standard set | What to extract |
|---|---|---|
| **Banks** | Basel **Pillar 3 disclosures**; notes on asset quality; RBI risk-assessment **divergence disclosure**; restructuring and resolution-framework notes; annual report "Notes on accounts" schedules | GNPA/NNPA reconciliation and slippages, provision coverage, sector and borrower concentration, restructured and SMA book, divergence between RBI-assessed and reported NPAs (an auditor-adjacent disclosure with no equivalent elsewhere), capital adequacy and its components |
| **NBFCs / HFCs** | ALM (asset-liability maturity) statement, borrowing mix disclosure, RBI scale-based-regulation disclosures, securitisation/direct-assignment notes, co-lending arrangements | Maturity mismatch by bucket, dependence on short-term funding, off-book AUM, credit-enhancement obligations retained on securitised pools |
| **Insurers** | Public disclosures forms (India: L-series for life, NL-series for general); **embedded value report and its actuarial assumptions**; appointed actuary's certificate; solvency statement | EV movement analysis, VNB margin and its assumption sensitivity, persistency, solvency ratio, reserving assumptions. Standard ratios like EBITDA and ROCE are undefined here |
| **REITs / InvITs** | Independent **valuation report** (half-yearly in India), distribution statement, manager fee structure, related-party leases | Valuer identity and independence, cap rate assumptions, NAV movement, NDCF computation, manager fees as % of AUM, sponsor-related leases |
| **Miners / E&P** | **Reserve and resource statements** under JORC / NI 43-101 / SEC S-K 1300 / SPE-PRMS; technical reports; independent qualified person's sign-off | Proven vs probable split, reserve life, grade trend, the commodity price deck used, who certified it and their independence. Reserves are the balance sheet for these companies and are *not* audited by the financial auditor |
| **Utilities / regulated** | Tariff orders, regulatory-asset notes, PPA terms, regulator filings | Regulated return allowed vs earned, regulatory assets/deferrals recoverable, true-up timing |
| **Pharma** | Regulatory inspection outcomes (US FDA Form 483s, warning letters, import alerts), ANDA/patent litigation dockets | Facility-level compliance status, remediation timelines, exclusivity expiries |

For all of these, standard EBITDA/ROCE/working-capital analysis is either undefined or misleading. Read the matching `references/sectors/*.md` before computing anything.

---

## 20. Archive and data-provenance hygiene

**Build your own archive.** Companies remove old documents from their websites, and they do it most often when the old documents are inconvenient. Download and retain: 7–10 years of annual reports, all quarterly results and transcripts, the DRHP, credit rating rationales, investor decks and material exchange filings. India: BSE/NSE announcement archives and SEBI's filings retain much of it independently; US: EDGAR retains everything permanently and is the canonical source.

**Compute key figures yourself from primary filings.** Aggregators are useful for screening and unreliable for conclusions.
- Verify at least the top five metrics (revenue, EBITDA, PAT, total debt, cash) against the source document before building any thesis on them.
- Establish whether the aggregator is showing **standalone or consolidated** — many silently mix the two across years or across companies within the same peer table.
- Establish how it treats **exceptional items, lease accounting (Ind-AS 116/IFRS 16), and minority interest**. Different treatments make peer comparisons meaningless.
- Check its **fiscal-year alignment** convention when comparing companies with different year ends.

**Reconcile restated comparatives.** Take last year's annual report and this year's, and compare the prior-year column in each. Silent restatements — prior-period figures quietly changed with no note explaining why — are a specific, detectable form of manipulation, and only a self-maintained multi-year archive will reveal them. Legitimate restatements (a genuine error corrected under Ind-AS 8 / IAS 8, a discontinued operation reclassified, a segment redefinition) carry a note explaining the change; the absence of that note is the flag.

**Record provenance for every number you use**: document, page or note number, period, consolidated/standalone, currency and units, and the date you retrieved it. This feeds directly into the data-quality note required by the output contract in `SKILL.md`.

---

## Checklist

- [ ] **Entire annual report walked section by section against the §0 contents map**; every section either mined for material content or recorded as "read — nothing material" — none left unopened.
- [ ] Auditor's report read in full for **both standalone and consolidated**; opinion type recorded for 5 years.
- [ ] Any modification quantified and the financials restated before any ratio was computed.
- [ ] Going-concern paragraph checked; every KAM/CAM extracted, mapped to its note, and tracked across years.
- [ ] Emphasis of Matter and Other Matter read; **% of consolidated assets/revenue/profit not audited by the principal auditor, or unaudited, quantified**.
- [ ] India: CARO annexure read clause by clause — statutory dues, defaults, short-term funds for long-term use, evergreening, bank-return divergence, fraud reporting, auditor resignation, one-year liquidity uncertainty.
- [ ] IFC/ICFR opinion checked for material weakness and for repeat weaknesses; US: noted whether a 404(b) auditor attestation exists at all.
- [ ] Auditor tenure, rotation, audit vs non-audit fees checked; any resignation letter or 8-K Item 4.01/4.02 read.
- [ ] MD&A read for 3–5 years side by side; promise-vs-delivery table built; risk-factor changes diffed.
- [ ] Accounting policies and critical estimates read; every change quantified and peer-compared; affected years restated.
- [ ] Contingent liabilities tabulated 5 years, expressed as % of net worth and market cap; group guarantees isolated; capital commitments sized.
- [ ] RPT note fully extracted, including **year-end balances**; RPT sales/purchase shares computed; approvals and voting dissent verified.
- [ ] Segment revenue, EBIT, capital employed and ROCE computed per segment for 5 years; any segment redefinition explained.
- [ ] Consolidated vs standalone reconciled for revenue, EBITDA, PAT, **debt and cash**; trapped cash identified; NCI stripped out before valuation.
- [ ] AOC-1 / Exhibit 21.1 read; loss-making, negative-net-worth, newly acquired and newly deconsolidated entities listed; equity-method associate debt added back to group leverage.
- [ ] 8–12 transcripts read; guidance-vs-delivery log built; refused questions and analyst-access patterns recorded.
- [ ] Investor-deck metrics reconciled to audited figures; every add-back tested for recurrence; net-debt definition decomposed.
- [ ] DRHP/S-1 checked for litigation history, OFS share, pre-IPO pricing, restatement adjustments and lock-in expiry.
- [ ] Full rating rationales pulled from all agencies; liquidity grade, rating sensitivities and any INC/watch/downgrade recorded.
- [ ] Exchange filing history scanned for KMP resignations, insider trades, pledge changes, regulatory orders and Friday-evening disclosures.
- [ ] Shareholding pattern tracked 12+ quarters; pledge as % of promoter holding **and** of total equity computed.
- [ ] AGM notice and **scrutiniser's voting results** read; institutional against-votes per resolution recorded.
- [ ] Short-seller/forensic material located; allegations, rebuttal and your own verification tabulated.
- [ ] Secretarial audit (MR-3) qualifications, board composition and attendance checked.
- [ ] Sector-specific primary documents (Pillar 3, EV report, valuation report, reserve statement) read where the standard set does not apply.
- [ ] Top five metrics verified against primary filings; prior-year comparatives reconciled across two annual reports for silent restatements; provenance recorded for every figure used.
