# Primary-Document Diligence

Use when past screener data and working actual filings — annual report, auditor's report, transcripts, rating rationales, exchange disclosures — as Stage 3 red-flag pass, Stage 4 deep dive, or whenever an aggregator number must be believed, not quoted. Everything else assumes inputs are real; this establishes it. A ratio from an untraced figure is a guess with decimal places; these documents also hold the non-quantitative evidence (fragile areas, old promises, promoter guarantees, unpaid-dues clauses).

Governing principle: a disclosure is meaningless without sector and own history. Large contingent liabilities are routine for EPC, alarming for branded consumer; loan-loss-provisioning KAM expected at banks, extraordinary at software firms; ranges below are indicative only.

## 0. Walk the whole annual report; report selectively

Almost every section carries something to weigh. **Read all, report selectively.** Boilerplate-vs-substance is judged *after* reading, never by skipping; genuinely empty sections recorded "read — nothing material". Full India (Companies Act 2013 + SEBI LODR) and US 10-K contents maps in annual-report-map detail file. Sector documents (§19) sit alongside, not instead.

### Anomaly scan

Ask "does pattern deviate from own history/peers?", not "is there a number?" Serious hits escalate to Stage 3 kill screen.

| Section | Abnormal tell |
|---|---|
| Litigation/contingent (§5) | Approaching/exceeding net worth; demand growing yearly, no provision; guarantees to non-consolidated entities; largest item also KAM |
| Related party (§6) | RPT sales/purchases rising share; interest-free/perpetually rolled promoter advances; new party, large first-year deal; year-end balances growing regardless of performance; deals just under approval thresholds |
| Shareholding/pledge (§15) | Promoter stake sliding consecutive quarters; pledge rising or >25% of promoter holding; pledge for promoter-entity borrowing; long-standing domestic funds exiting; retail surge + institutional exit |
| Auditor/CARO (§8) | Qualification/EOM/going-concern; CARO positives: fraud, unpaid statutory dues, default, evergreening, short-term funds for long-term use, bank-returns-vs-books divergence; mid-term auditor resignation |
| Policies/estimates (§4) | Life extension, capitalisation loosening, estimate change lifting profit, no cash effect — especially year flattered number turned down |
| YoY disclosure | Disclosure *disappears*: segment folded into "others", named large customer dropped, KPI/volume stops |

Calibration (`07-forensic-red-flags.md` §16): state innocent explanation beside flag; require cluster on same line item before calling finding; never assert fraud — describe disclosure and evidence that would resolve it.

## 1. Reading order when time is limited

| # | Read | Time |
|---|---|---|
| 1 | Auditor's report — opinion, KAMs, EOM, Other Matter | 15m |
| 2 | CARO (India) / Item 9A + 8-K 4.01/4.02 history (US) | 15m |
| 3 | Related-party + contingent-liability notes | 20m |
| 4 | Cash flow + segment note | 20m |
| 5 | Shareholding pattern 12 quarters incl. pledge | 10m |
| 6 | Latest 2 transcripts, Q&A only | 30m |
| 7 | MD&A last 3 years side by side | 30m |
| 8 | Latest credit rating rationale | 15m |
| 9 | Accounting policies + critical estimates | 30m |
| 10 | AGM voting + remuneration resolutions | 15m |
| 11 | Investor deck reconciled to audited numbers | 30m |
| 12 | DRHP/S-1, filing history, short-seller material, secretarial audit | 2h+ |

Front-loaded: qualified opinion invalidates numbers; CARO gives factual yes/no narrative cannot smooth (defaults, dues, fraud, resignation, non-reliance); RPT/contingent are commonest minority-value leaks, quantifiable in one sitting; segment ROCE usually biggest surprise; pledge/institutional exits show first in shareholding; then transcripts (credibility/refusals), MD&A drift, rating liquidity/covenants, policy-driven earnings, voting verdict, deck flattery. **Screen** stops at 5, **Standard** 1–9, **Deep dive** all. Unavailable document: say so ("FY23 annual report not retrievable; policy note not verified"), never substitute inference.

## 2. Liability gradient

Weight by legal consequence of being wrong.

- **Highest:** offer documents (DRHP/RHP, S-1, prospectus); audited statements/auditor's report — director/auditor civil/criminal liability; restatement adjustments disclosed.
- **High:** notes, CARO, secretarial audit, statutory annexures; exchange material-event filings; scrutiniser voting results — statutory format, prescribed content, auditable.
- **Medium:** MD&A, Directors' Report, quarterly results (limited review, not audit), rating rationales, proxies — management narrative or third-party opinion, unaudited.
- **Low:** investor decks, press releases, scripted call remarks, guidance — marketing, usually safe-harboured.
- **Contextual:** media, short-seller reports, forums, sell-side — hypothesis generators; verify checkable claims against higher tiers.

Higher tier wins; discrepancy itself is finding (deck "net debt" far below borrowings = definitional choice to decompose, §11). **Triangulate** same fact across tiers: large receivable should agree across balance sheet, KAM, MD&A, concall, rating liquidity comment; disagreement is the find.

## 3. MD&A

India LODR Schedule V; US 10-K Item 7 + 1A/Item 3; 20-F Item 5. **3–5 years side by side** (one = press release, five = track record). Extract volume/price/mix vs segment note, capacity/capex/funding, order book/book-to-bill, outlook + risk list verbatim by year, India ratios >25% change explained. Flags: recycled promises (table *promised N | delivered N+1*), narrative vs segment divergence, risk dropped while exposure stays, specifics→adjectives, quiet US risk additions. Unaudited optimism in audited document; drift measures it.

## 4. Notes: policies and estimates

Policies + critical estimates define "profit"; peer-compare (2–3), never absolute (25y life: cement kiln normal, server absurd). `14-accounting-comparability.md`. Revenue over-time/milestones, principal-vs-agent gross-up, rebates; inventory provisioning vs days; depreciation lives (extension = profit, no cash, quantify); capitalised borrowing/development, CWIP >2–3y; ECL coverage vs ageing; impairment discount/terminal growth/headroom numbers; lease discount rate; DTA on losses at loss-maker. List changes, quantify P&L impact, **restate years yourself**; unquantified ⇒ trend not comparable. Commonest legal earnings manufacture.

## 5. Contingent liabilities

5y by category: disputed tax, guarantees split subsidiary/JV/promoter-group/third-party, unacknowledged claims, LC/bills, litigation. /net worth (<25–30% consumer/services; 50%+ normal EPC guarantees), /market cap (crystallisation survivable?), CAGR vs net-worth CAGR, group guarantees/net worth (off-BS leverage, risk retained), capital commitments vs funding. Flags: >net worth, growing demand no provision, non-consolidated guarantees, boilerplate rationale, largest item also KAM. Cross-check KAM/DRHP/exchange orders; India forum stage. Solvency, not footnote, when dwarfing net worth.

## 6. Related-party transactions

All parties/types + **year-end balances**: sales, purchases, loans/advances, guarantees, rent, royalty/brand/technical fees, remuneration. RPT sales/revenue, purchases/COGS (margin-routing route), royalty/revenue (outgrowing revenue = minority tax), promoter pay/PAT (s.197 11%; 5%/10% MD/WTD; rising pay/falling profit = unconstrained), RP receivables/net worth + ageing (never-repaid interest-free = promoter-only dividend). Flags: rolled loans, balances growing regardless, RP margin ≠ third-party, new party large first-year, s.186 > RPT note. Verify audit-committee approval, Reg 23 material deals (₹1,000cr/10% turnover) special resolution related parties abstaining, AGM dissent; US Item 404.

## 7. Segment note

5y revenue/inter-segment/EBIT/assets/liabilities/capital employed/capex; compute **margin + ROCE**. Cash cow subsidising loss-making capex-hungry segment (commonest surprise); redefinition hiding deterioration (reconstruct priors or trend broken); swelling unallocated; concall five businesses vs note two; geography FX/tax/political. Management-approach standards (Ind-AS 108/IFRS 8/ASC 280) make changes informative. >10% customer disclosure.

## 8. Auditor's report — in full, every year

Standalone + consolidated separately. **Opinion:** clean = floor; qualified ⇒ quantify, **restate pre-ratios**; adverse unusable; disclaimer = no audit. Track 5y; India SEBI Impact of Audit Qualifications. **Going-concern** Material Uncertainty: dependency + date (US ASC 205-40). **KAM/CAM** (SA/ISA 701, 2–6; PCAOB AS 3101, 1–2): judgement, why risky, procedures actually addressing it; track new/persistent; map to notes; peer-common = sector trait. High-signal: receivables/ECL, over-time revenue, goodwill/subsidiary impairment, RP loans, capitalisation, litigation/tax, third-party inventory. **EOM:** schemes overriding standards (reserves not P&L), forbearance, investigations — follow to note. **Other Matter:** quantify % assets/revenue/profit component-audited and unaudited; state in data-quality note.

**CARO** (India 2020) clause-by-clause, full table in detail: 3(ii)(b) bank returns vs books (WC >₹5cr, extremely high signal), 3(iii) evergreening, 3(vii) statutory dues unpaid >6m (pre-ratio liquidity), 3(viii) unrecorded tax-surrendered transactions (full stop), 3(ix) default/wilful defaulter/short-term-for-long-term, 3(xi) fraud/whistle-blower, 3(xviii) resignation, 3(xix) 1y-liability uncertainty; plus title/revaluation/benami, inventory >10%, s.185/186/177/188, proceeds end-use, internal audit, NBFC/CIC, cash losses, CSR, subsidiary CARO. US: Item 9A/3, ICFR, 8-K 4.01/4.02, PCAOB.

**IFC/ICFR:** India s.143(3)(i); US 404(a), 404(b) only accelerated/large (gap for smaller/recent IPO — note it), 302 certs. Material weakness undermines all ratios; repeated unremediated worse. **Auditor:** tenure/partner, s.139(2) rotation (5/10y, 5y cooling; same-partner "new" firm), non-audit ≥ audit fees (s.144), implausibly low fee. **Mid-term resignation strongest single negative signal**; "pre-occupation" under stress = euphemism (India detailed reasons; US 4.01/Ex-16; 4.02 non-reliance, late filings, PCAOB/NFRA). Auditor/CFO exits cluster (`07` §9).

## 9. Consolidated vs standalone, AOC-1

Consolidated primary, reconcile standalone, never mix ratio bases, label figures. Revenue/EBITDA/PAT, **debt/cash location** (minority/overseas cash trapped), dividend capacity vs standalone reserves, owners vs NCI (**value owners, ROE owners' equity**). **AOC-1** (US Ex-21.1, 4-08(g), 3-09): every subsidiary/associate/JV holding/turnover/PAT/net worth — loss years, parent funding, negative net worth, pass-through turnover, **deconsolidated** entities, purposeless overseas. Associates/JVs equity-method: **debt invisible**, add share (Ind-AS 112/IFRS 12). SPV control assessment. Consolidated = economic group; standalone = controlled/payable.

## 10. Transcripts

**Read, don't listen**, 8–12 quarters (India ≤5 working days; US 8-K 2.02). Scripted = press release, Q&A = evidence. Guidance log met/missed/dropped; miss acknowledgement; numeric Q→numeric A (refusals clustering maps problem); analyst access; externalised misses vs execution beats; CFO presence/competence; format degradation precedes bad news; recycled openings; unanswered list (silence after refusals ≠ resolution). No calls (Indian small/mid) = data point.

## 11. Decks vs audited

Reconcile adjusted/cash EBITDA, pre-exceptional PAT, normalised margin, net debt, order book, ARR, pre-116 EBITDA. Exceptional 4/5 years = operating cost (5y exceptionals vs PAT); SBC real cost; pre-116 only if leases deducted. **Net-debt exclusions:** acceptances/channel financing, recourse bills, factoring, leases, preference/compound, deferred consideration, restricted/subsidiary cash; state gap (`06` EV bridge). Unaudited metrics (TAM, stores, GMV, customers) verified by nobody: definition changes, conversion rates. Widening gap/new metric when old falls = flattery measure.

## 12. DRHP/RHP/S-1

Maximum liability/detail, best pre-listing history. Litigation/regulatory company/group/promoters/directors with amounts; fresh vs **offer-for-sale**, debt repayment, GCP cap; pre-IPO prices vs IPO; restatement adjustments (discipline); lawyer risk factors never repeated; promoter-group RPT map; lock-in expiries; pre-IPO RPT/restructuring. US S-1/F-1/424B/SPAC S-4 (projections almost never met).

## 13. Credit ratings

Full rationale + history, **every agency** (India CRISIL/ICRA/CARE/India Ratings/Acuité/Brickwork; Moody's/S&P/Fitch + indentures). **Liquidity grade** Superior→Poor most useful line; sensitivities = thesis covenants, check own numbers; facilities structure; WC utilisation avg/peak (~100% sustained warns). Events: Negative outlook, Watch, downgrade, **Issuer Not Cooperating** (refusal to be examined), withdrawal, group default/D incl. unlisted (contagion). India Reg 30 timeline. Agencies flag stress 1–4 quarters early.

## 14. Exchange filings

Entire history, not just results. **India:** Reg 30 events (Para A automatic; Para B ~2% turnover/net worth, 5% avg PAT), 30(11) rumours, Reg 31 pledge/SAST 29, PIT 7 insider >₹10 lakh/qtr, Reg 23 RPT half-yearly, Reg 32 proceeds, Reg 33 limited-review qualifications, NCLT/IBC, regulator orders. **US:** 8-K 1.01/1.03/2.02/2.04/**4.01/4.02**/5.02/5.07, S-8, Form 144, NT late, SEC comment letters. Patterns: **serial CFO/CS/ID resignations** ("personal reasons" = euphemism, precedes trouble), insider trades, bad-news timing Friday/pre-holiday/close, repeated delays.

## 15. Shareholding and pledge

India Reg 31, 12+ quarters: promoter trend (≥25% public float; reclassification = exit route), **pledge ÷ promoter holding and ÷ total** (zero comfortable, >25% explain, >50% live margin-call/control risk), named FII/DII exits, retail surge + institutional exit = distribution, >1% unknown holders/concert, invocation, creeping acquisition, trust transfers, pledge for promoter-entity vs company debt (invisible debt, no benefit). US: 13D/G, Form 4, 13F, DEF 14A, dual-class, executive pledging.

## 16. Proxy/AGM voting

India s.102 + scrutiniser ≤2 working days; US DEF 14A + 5.07. Remuneration vs PAT/peers/trajectory (s.197/Schedule V; CD&A/pay ratio/pay-vs-performance), director independence/tenure/attendance, RPT abstention, issuance/warrants/ESOP dilution+price (promoter warrants at lows = transfer), auditor fee. Votes: **% institutional and % non-promoter against** per resolution; promoter-only pass vs 60–90% institutional opposition = no-confidence finding; rising dissent = unresponsive board; advisers IiAS/SES/InGovern, ISS/Glass Lewis; say-on-pay <70% rebuke.

## 17. Short-seller/forensic material

Company + group. Allegation | response | own verification. Engagement with documents/confirmations/registries = answer; adjectives, motive attacks, nationalism, defamation suits = non-response (systematic = high-grade evidence). Verify registries (MCA21/Companies House), subsidiary accounts, customs, land, dockets, headcount, imagery. Author incentive = selection bias, hypothesis only. Accounting claims filing-checkable; shell/circular need outside records; intent/future discount. `07` §13.

## 18. Secretarial audit and annexures

MR-3 (s.204) + Reg 24A qualifications: late filings, invalid appointments, RPT/committee procedure; material unlisted subsidiaries. Governance: chair independence, committee frequency, **individual attendance**, short-notice meetings. ID resignation reasons. ESOP dilution, s.186 vs RPT, CSR unspent, BRSR Core assured (rest narrative), cost audit. US DEF 14A/charters.

## 19. Sector translation

Playbook first; EBITDA/ROCE/WC undefined/misleading (`references/sectors/*.md`). **Banks:** Pillar 3, RBI divergence, GNPA/slippages/coverage/capital. **NBFC/HFC:** ALM, funding mix, securitisation/co-lending, off-book AUM. **Insurers:** L/NL forms, EV/VNB assumptions, actuary, solvency, persistency. **REIT/InvIT:** valuation report, cap rates/NAV/NDCF, manager fees, RP leases. **Miners/E&P:** JORC/43-101/S-K 1300 reserves (not financially audited), life/grade/price deck. **Utilities:** tariff/regulatory assets/PPA, allowed vs earned. **Pharma:** FDA 483/warning/import alerts, ANDA/patent.

## 20. Archive and provenance

Own archive (companies delete inconvenient documents): 7–10y reports, results/transcripts, DRHP, ratings, decks, filings; EDGAR canonical. Compute yourself; verify revenue/EBITDA/PAT/debt/cash primary; basis, exceptional/lease/NCI treatment, fiscal alignment (aggregators mix). Reconcile comparatives across annual reports — silent change, no note = manipulation (legitimate Ind-AS 8/discontinued/segment changes carry notes). Provenance: document, page/note, period, basis, currency/units, retrieval date.

## Checklist

- [ ] Whole report vs §0 map; mined or "read — nothing material"; anomaly scan.
- [ ] Auditor full, both bases; opinion 5y; modifications quantified/restated pre-ratios; going concern; KAMs mapped/tracked; EOM/Other Matter; % not principal-audited/unaudited.
- [ ] CARO clause-by-clause; IFC/ICFR weakness/repeats, US 404(b) noted; tenure/rotation/fees; resignation/4.01/4.02.
- [ ] MD&A 3–5y, promise-vs-delivery, risk diffs; policies peer-compared, changes quantified/restated.
- [ ] Contingent 5y % net worth/market cap, group guarantees, commitments.
- [ ] RPT incl. balances, sales/purchase shares, approvals/dissent.
- [ ] Segment margin/ROCE 5y; redefinition explained or trend broken.
- [ ] Consol vs standalone revenue/EBITDA/PAT/debt/cash; trapped cash; NCI stripped; AOC-1/Ex-21; loss/negative/deconsolidated listed; associate debt added.
- [ ] 8–12 transcripts, guidance log, refused questions/access.
- [ ] Deck reconciled audited; add-back recurrence; net-debt decomposed.
- [ ] DRHP/S-1 litigation, OFS, pre-IPO price, restatements, lock-ins.
- [ ] All ratings; liquidity, sensitivities, INC/watch/downgrade.
- [ ] Filings: KMP resignations, insider, pledge, orders, Friday disclosures.
- [ ] Shareholding 12+q; pledge % promoter and total.
- [ ] AGM/scrutiniser/5.07; institutional against per resolution.
- [ ] Short-seller allegation/rebuttal/verification table.
- [ ] Secretarial qualifications, board/attendance.
- [ ] Sector primary documents where standard set inapplicable.
- [ ] Top-5 verified primary; comparatives silent-restatement check; provenance.

## Detail Files

- `references/15-document-diligence-detail-annual-report-map.md` — §0 full India/US contents maps, anomaly scan. Open with `muse.read` walking a report or judging disclosure patterns.
- `references/15-document-diligence-detail-notes-rpt-segments.md` — §§3–7 full: MD&A, policy table, contingent/RPT metrics, segments. Open with `muse.read` extracting notes/contingencies/RPTs/segments.
- `references/15-document-diligence-detail-auditor-consolidation.md` — §§8–9 full incl. clause-by-clause CARO, KAM/ICFR/auditor change, AOC-1/consolidation. Open with `muse.read` for auditor/group questions.
- `references/15-document-diligence-detail-calls-decks-offer-ratings.md` — §§10–13 full: transcript signals, deck reconciliation, DRHP/S-1, ratings. Open with `muse.read` for calls/decks/offer/ratings.
- `references/15-document-diligence-detail-filings-ownership-governance.md` — §§14–18 full: filing inventories, pledge metrics, proxy voting, short sellers, secretarial audit. Open with `muse.read` for filings/ownership/voting/annexures.
- `references/15-document-diligence-detail-sectors-archive-checklist.md` — §§19–20 full, unabridged checklist. Open with `muse.read` for sector documents, archive/provenance, complete sign-off.
