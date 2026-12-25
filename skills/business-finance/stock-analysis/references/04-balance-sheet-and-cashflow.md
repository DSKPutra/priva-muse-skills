# Balance Sheet Strength, Solvency and Cash Generation

Use at Stage 4: can it survive what it owes, and does profit become cash owners keep? Permanent equity loss usually traces to unrefinanceable debt or earnings that never became cash, both visible here before price reacts.

**Every band is indicative only** (net debt/EBITDA 3x: prudent for a contracted utility, reckless for mid-cap capital goods with a 200-day cycle). Judge ratios against sector norm and own 5–10y record; peers/history override bands. Cite a band with the peer figure immediately after.

## 0. Sector gate

Run first. Here standard ratios are meaningless, not merely different: open the matching `references/sectors/` file, use this file only for cash quality, contingents, related-party exposure, promoter pledge, distress. Full table: detail-debt-liquidity §0.

- **Banks/NBFCs/HFCs:** debt is raw material (bank D/E 8–12x normal); current/CCC/WC/FCF undefined. CET1/CRAR, GNPA/NNPA, provision coverage, slippage/credit cost, CASA, LCR/NSFR, ALM gaps (NBFC ≤1y mismatch, borrowing mix, incremental cost of funds, Stage-3, liquidity buffer).
- **Insurers:** solvency (IRDAI floor 1.5x), VNB/margin, embedded value, persistency, combined ratio, reserves.
- **REITs/InvITs/developers:** structural leverage, non-economic depreciation, developer DIO in years. LTV (SEBI caps), FFO/AFFO, WALE; developers net debt vs pre-sales collections.
- **Miners/E&P/heavy capex:** FCF negative in builds, peak EBITDA understates leverage. Mid-cycle deck, reserve life, committed vs discretionary capex, cost curve, trough coverage.
- **Utilities:** FFO/net debt, regulated asset base/allowed return, tariff/true-up, ring-fencing. **Airlines/shipping/retail:** lease-adjusted net debt/EBITDAR, fixed-charge cover, liquidity months; negative WC is a feature.

## 1. Build economic debt first

Headline borrowings understate what leveraged companies owe. Compute **adjusted net debt**, use it in every ratio, show the bridge. Detail: detail-debt-liquidity §1.

Gross borrowings (short + long + current maturities) plus: leases (Ind-AS 116/IFRS 16/ASC 842; EBITDA on same basis — US operating-lease rent stays in opex, inflating IFRS/Ind-AS EBITDA vs US peers, `14-accounting-comparability.md`); net pension/OPEB deficit; India gratuity/leave (Ind-AS 19, often unfunded — DBO, plan assets, funded status, discount/salary/attrition assumptions); reverse factoring in payables (reclassify to debt, reverse CFO benefit; ASU 2022-04 / IAS 7–IFRS 7 disclosure, thin disclosure is a finding); recourse securitisation/factoring; guarantees to subsidiaries/JVs/associates/promoter entities (probability-weight, never zero); written NCI puts; preference/perpetual/hybrid/PIK/toggle by economics — mandatory redemption or non-deferrable coupon is debt. Customer advances/deferred revenue are not debt; note as strength.

Subtract only available cash — exclude restricted, margin/pledged deposits, trapped subsidiary cash, unreachable consolidated cash. **Do not net unproved cash (§2).** Note structural subordination: a thin holdco living on dividends from subsidiaries with their own lenders is riskier than consolidated ratios imply.

## 2. Prove the cash is real

Highest severity: fake/encumbered cash defines the largest frauds; ratios assume cash is true. **Interest-income reconciliation:** interest/investment income ÷ average cash and short-term investments vs deposit/money-market rates. A large pile earning implausibly little is fake, pledged, restricted, parked at a related-party bank, or absent. Explain large gross cash with large gross debt (legitimate: regulatory, seasonality, prefunded maturity, trapping); test negative carry arithmetically. Where held (obscure/offshore/related-party, single unrated bank = flag)? Pledged (India CARO, margin money, >12m deposit split, MCA/ROC charges; US ASU 2016-18 restricted-cash reconciliation)? Corroborate: India CARO 2020 (short-term→long-term funds, related-party loans, wilful defaulter, diversion), "Issuer Not Cooperating", default disclosures; US Item 9A cash material weakness, auditor change 8-K 4.01, going concern. Uncorroborated: lead with gross debt, say why.

## 3. Leverage

Adjusted net debt/EBITDA, mid-cycle EBITDA for cyclicals: **<2x comfortable, 2–3x manageable, >4–5x stretched** outside utilities/REITs/infra. Gross/EBITDA within ~0.5–1x of net, else cash masks leverage. D/E 0–1x most non-financials (India net worth, watch revaluation reserves); debt/total capital <50% typical, cleaner when equity is small/negative/buyback-depleted. Net debt/(EBITDA−capex) for capital-heavy names; net debt/FCF <4–5 years stable. Tangible net worth (equity−goodwill−intangibles) positive, else covenant risk (§12). Peak-cycle EBITDA is a trap; debt for capacity differs from debt for buybacks/dividends/M&A. Flags: ratio rising on flat/falling EBITDA; D/E far above peers unexplained; acceptable only netting unproved cash; management quoting credit-agreement adjusted EBITDA.

## 4. Maturity and refinancing

Solvent companies die on refinancing timing. Ladder: US debt footnote/credit-agreement exhibits (no Item 7 obligations table anymore); India borrowings note, repayment schedule, Ind-AS 107 maturity table. Near-term cover (cash + undrawn committed + 12m FCF) ÷ due 12–24m **>1.5x** (<1x market-dependent); short-term share <25–30%; weighted-average maturity >3–4y; largest single-year maturity <2–3x annual FCF — that year decides the equity; CP/revolver dependence low (CP shuts fastest); refinancing gap (average coupon vs new-issue yield) small. Split fixed/floating and hedging, currency vs FX revenue, secured/unsecured and encumbered share. India charge register, promoter guarantees, buyer's/packing-credit FX. Flags: wall > liquidity; CP funding long assets; unhedged floating into tightening; FX debt without FX revenue.

## 5. Coverage

Earnings-based and cash-based; the gap is the finding. EBIT/interest **>4x comfortable, 2–3x fragile, <1.5x distressed**; EBITDA/interest >4–6x; (EBITDA−capex)/interest >2x; CFO before interest ÷ cash interest >3x; fixed-charge (EBIT+lease)÷(interest+lease+preference dividends) >1.5–2x; DSCR (CFO−capex)÷(interest+mandatory principal) >1.2–1.5x (Indian bank/project test, Schedule III); FCF/total debt >15–20% strong. Stress: CFO −20–30% and floating repricing plus §4 refinancing gap. Peak-only coverage is not coverage. Watch capitalised interest and covenant adjusted EBITDA unrelated to cash.

## 6. Covenants

US credit agreements/indentures as EDGAR exhibits (waivers 8-K 1.01, acceleration 2.04); India borrowings-note/sanction terms, breach/default disclosures. **Headroom %** = (limit−current)÷limit, plus EBITDA decline to breach; <15–20% headroom or <20% EBITDA cushion = one weak quarter to lenders. Covenant EBITDA add-backs (synergies, exceptionals, pro-forma M&A) can show comfort while cash conversion is poor — not binding on reality. Springing covenants bite when the revolver is drawn; cross-default chains, change-of-control puts, MAC, rating triggers. Repeated waivers = lost negotiating position, higher pricing, new security, dividend/capex limits. Covenant-lite removes early warning, defers reckoning to the wall.

## 7. Liquidity and runway

Absolute accessible liquidity decides survival. Current >1.2–1.5 industrials (retail/QSR <1 legitimately; India Schedule III, explain >25% YoY); quick ~1; cash ratio 0.2–0.5. Available = unrestricted cash + undrawn **committed** facilities ≥12m fixed obligations + committed capex. Fully drawn revolver = backstop spent. Runway >18–24m or fully funded; defensive interval >90d. India cash-credit/overdraft is on-demand, annually reviewed, drawing power falls with its base — not committed. A revolver expiring before the bond it backstops is no backstop. Flags: current <1 where the business does not collect before paying; adequacy from slow inventory/doubtful receivables; restricted/trapped cash; runway <12m, markets closed; going-concern emphasis.

## 8. Working capital and CCC

Largest profit–cash divergence, cheapest early warning. DSO sector-bound (FMCG 10–30d, IT 60–80d, EPC 120d+; rising = stuffing/weakening customers/aggressive recognition); DIO years by design for developers/distillers/jewellery, build ahead of demand precedes write-downs; sharply rising DPO = supplier borrowing flattering CFO. CCC = DSO+DIO−DPO; negative is a genuine advantage. ΔWC/Δrevenue <15–20% capital-light grower; WC/sales flat/falling. Average balances, seasonality-corrected, same revenue basis across peers. DPO-jump or factoring improvement is financed, not real; both reverse. India Schedule III ageing: growing >6m/>3y buckets contradict headline DSO.

## 9. Receivables and inventory quality

Most optimistic estimates, inflating liquidity ratios. Receivables vs revenue growth 8–12 quarters: persistent divergence = recognised faster than collected (§14, `07-forensic-red-flags.md`). Allowance/gross trend: shrinking into weakness is a quiet earnings source (Ind-AS 109 ECL vs ageing; US CECL). Concentration changes the asset; Indian government/PSU dues collect over years — model timing, not just loss. Related-party receivables growing, never settling = tunnelling. Quarter-end spikes reversing next quarter = pull-forward. Finished goods outgrowing sales = sell-through failing; obsolescence reserves; US LIFO vs FIFO adjust. Lending to/guaranteeing/long credit for customers manufactures growth as credit risk (telecom, solar, EV precedents).

## 10. Off-balance-sheet and quasi-debt

Notes, not the face. Beyond §1 items (where-to-find table: detail-offbs-distress §10): take-or-pay/purchase/capex commitments are quasi-debt in downside; pension sensitivity to 1% discount-rate move and expected-return assumption; litigation/tax/environmental/warranty — India contingents often dominated by disputed tax (GST/excise/service/income) disclosed gross: assess stage and win rate, never add gross; VIEs/SPEs: what moved off, why. Promoter pledge is not a company liability but forced-selling overhang and tunnelling motive; >25–50% of promoter stake or rising into a falling price is serious. Show reported vs quasi-debt-adjusted net debt/EBITDA; the difference is often the conclusion.

## 11. Toxic financing, chronic dilution

Small/micro-cap; can guarantee a falling price regardless of operations. Reset-conversion ("death-spiral") notes: price falls → more shares → more selling. Continuous ATM funding losses: shares issuable at current price and −50%. PIPE warrant coverage, repriceable warrants, PIK/toggle deferring cost into principal. India preferential/warrants to promoters/related parties near SEBI floor, repeated QIPs funding interest, group convertibles; 7–10y share-count history exposes chronic dilution under a growth narrative. Compute dilution at a stressed price, restate per share.

## 12. Goodwill, tangible book, asset productivity

(Goodwill+intangibles)/assets and goodwill/equity (<50% preferred outside roll-ups; >100% = negative tangible book, one impairment erases net worth/trips covenants). Tangible book = equity−goodwill−intangibles (−revaluation reserves). Capex/D&A 5y ~1.0 sustaining, >1 expanding, sustained <1 harvesting (§16). Accumulated depreciation/gross PP&E <60–70%, else replacement cycle coming. Asset turnover stable/rising vs peers (`05-returns-and-dupont.md`). Impairment assumptions (terminal growth, discount rate, headroom): optimism defers write-downs; unimpaired goodwill over weak acquired segments is a deferred loss; impairment itself is a dated capital-allocation record. India static CWIP/intangibles-under-development ageing = impairment waiting.

## 13. Trajectory, distress, credit signals

Trajectory beats level: 5y leverage/cover attributed — paydown, EBITDA recovery, debt-funded buybacks/M&A, WC release, asset sales (selling the best assets is not deleveraging). Altman Z <~1.8 distress (Z″ non-manufacturers/EM; undefined financials), Piotroski F, Beneish M: triage, never verdicts. Ratings, junk crossover; India rating rationales free and franker than annual reports. Bonds/CDS anticipate equity trouble by quarters; distressed bonds plus growth-priced equity — rarely is the bond market wrong. India tells: Issuer Not Cooperating, default disclosure, NCLT petitions, auditor/CFO resignation amid squeeze, rising pledge.

## 14. Profit to cash: accrual quality

Highest-yield test. Cumulative CFO/net income 3–5y **~≥1.0**, never one year; CFO/EBITDA 70–90%+ asset-light, lower if WC-heavy; Sloan (NI−CFO)÷average assets, >~10% flag (high-accrual firms underperform robustly); balance-sheet accruals Δ(non-cash WC + net non-current operating assets)÷average assets; add-back share (D&A+SBC+impairments) of the NI→CFO bridge — add-back-held CFO is not collections-held CFO. Bridge NI to CFO 5y line by line: recurring non-cash, one-off non-cash, or working capital. Gap from depreciation on a real base, or receivables/inventory? Record earnings plus continual borrowing answers it.

## 15. Free cash flow: define it

State definition, apply identically to peers, show bridge. Simple CFO−capex; levered less mandatory amortisation; unlevered NOPAT+D&A−capex−ΔWC; after leases; SBC-adjusted (§17); owner earnings (§16). Margin 5–10% industrials, 20%+ mature software, ~0/negative mid-build; FCF/NI ~0.8–1.0+ per cycle; FCF/EBITDA >50% asset-light; yield vs risk-free/peers (`06-valuation.md`). **EBITDA-to-FCF bridge** (interest, tax, ΔWC, capex, lease principal as % EBITDA) locates the leak. Flags: FCF only after cutting essential capex; one-offs in operating; margin falling as revenue grows; positive trailing, negative prior cycle.

## 16. Maintenance vs growth capex

Maintenance is a permanent claim; mislabelling inflates normalised FCF and returns together. Estimate independently: D&A adjusted for inflation/unit growth; Greenwald (gross PP&E/sales × sales increase = growth, remainder maintenance); physical check — growth capex raises capacity/output (India capacity/utilisation, tonnage, MW, sites). Capex/revenue 5y: 1–3% asset-light, 5–15% manufacturing, 20%+ telecom/utilities/miners. Maintenance share falling = genuine expansion; growth capex per incremental revenue/EBITDA improving; India CWIP/gross block low and turning. Flags: capex << D&A for years, margins holding (deferred maintenance); spike without capacity/revenue; maintenance relabelled growth; recurring costs capitalised as software/development/content/cloud (§19).

## 17. SBC

Real cost via dilution, added back inflating CFO/FCF; often flips growth-tech FCF yield. Report SBC/revenue, /CFO, /FCF, **FCF−SBC**, diluted count growth, buybacks net of issuance. Flat count plus large buybacks = deferred cash compensation, deduct from FCF. India ESOP smaller outside IT/new-age listings; read note, grant discount, pool refreshes — recent Indian tech listings can invert the conclusion. Flags: rising SBC share of CFO; count rising despite buybacks; adjusted FCF treating SBC as free; repricing after price falls.

## 18. Sources and uses

Cumulative 5y sources (CFO, debt, equity, asset sales) vs uses (capex, M&A, dividends, buybacks, debt repaid, leases), reconciled to Δnet debt/share count — answers more than any ratio. Self-funding FCF÷(capex+M&A+distributions) ≥1.0; payout (dividends+buybacks)÷FCF <70–80% sustained; dividend cover FCF/dividends >1.5x; reinvestment (capex+M&A+ΔWC)÷CFO only as returns justify; chronic net financing inflow = capital-markets dependence; shares flat/falling 7–10y. India: QIP/preferential proceeds to expansion or interest, subscribers, discount. Depressed buybacks shrinking count create value; peak debt-funded buybacks destroy it; high "safe" yield warns on coverage.

## 19. Classification games

Factoring: programme-start CFO step-up is one-time; track Δfactored balances. Reverse factoring hides debt in payables (§§1, 10). Capitalised software/development/content/cloud moves operating→investing. Lease principal in financing (IFRS 16/Ind-AS 116) inflates CFO vs US leases — never compare unadjusted. Interest: most Indian firms present in financing, so CFO is **pre-interest**; US GAAP forces operating — normalise. One-offs in operating as % CFO; disposals netted in capex; opaque "other operating"; year-end window dressing vs four-quarter average.

## 20. Cash vs book tax

Low cash tax lifts FCF; drivers expire. Cash tax rate (paid ÷ pre-tax income) vs book effective and statutory; explain accelerated depreciation, carryforwards, credits, jurisdiction mix, holidays; use the **sustainable** rate after reversals/exhaustion in forward FCF/DCF. India 22% s.115BAA (15% s.115BAB new manufacturing), MAT credit expiry, SEZ/unit deductions winding down — a step-up no historical ratio shows. Flags: unexplained gap; carryforwards ending; growing deferred tax liability; guidance projecting today's rate forever.

## 21. Durability and cash return

CFO/FCF through last downturn (2008–09, 2013 India, 2015–16 commodities, 2020, industry bust); short history = unproven, say so. Margin volatility, trough/peak, recurring vs transactional share, concentration, commodity linkage. **Mid-cycle normalised FCF** for valuation — capitalising peak FCF is the commonest cyclical error. CROIC (FCF/invested capital) >WACC consistently; CFROI spread; incremental ΔFCF÷reinvestment (lag 2–3y) >WACC; intrinsic growth vs market-priced. Flags: reinvestment below cost of capital; falling returns on rising capital; leverage/dividends set at peak.

## 22. India vs US comparability

India balance sheet/cash flow **half-yearly** (SEBI LODR) — no quarterly CCC/CFO; state it, don't interpolate. Always **consolidated**; holdco examine both, cash vs debt location. ₹1 crore = 10m, lakh = 100k; never mix units. Normalise interest-in-CFO (§19). CARO 2020: no US analogue. Schedule III ratios/ageing: read management's >25%-change explanation, then test it. Disputed-tax contingents: stage/track record, not face. Concalls often the only Indian WC/covenant source; US Item 7/EDGAR. India rating rationales free; US gated, bond/8-K signals public.

## Checklist

- [ ] Sector gate; adjusted net debt bridge; cash proved or gross led with.
- [ ] Leverage mid-cycle gross/net, movement attributed; maturity vs 24m liquidity, wall year, debt splits.
- [ ] Coverage stressed (−25% CFO, refinancing rates); covenants/headroom/waivers; absolute liquidity/runway, committed facilities.
- [ ] CCC on average balances, financed-improvement/ageing checks; receivables/inventory quality.
- [ ] Off-balance-sheet sweep, adjusted vs reported leverage, pledge; toxic dilution at stressed price.
- [ ] Tangible book/goodwill/capex-D&A/impairment; 5y trajectory, distress scores, ratings, bond spreads.
- [ ] Cumulative CFO/NI, Sloan, NI→CFO bridge; FCF defined with EBITDA bridge; maintenance capex independent; FCF−SBC.
- [ ] 5y sources-and-uses reconciled; classification games; sustainable cash tax; downturn/mid-cycle FCF, CROIC vs WACC.
- [ ] India/US normalised; bands indicative with peer/history figures.

## Detail Files

- `~/workspace/custom-skills/stock-analysis/references/04-balance-sheet-detail-debt-liquidity.md` — §§0–7 full tables/checks. Open with `muse.read` for adjusted debt, cash proof, solvency/liquidity metrics.
- `~/workspace/custom-skills/stock-analysis/references/04-balance-sheet-detail-working-capital.md` — §§8–9. Open with `muse.read` for CCC days, receivable/inventory quality.
- `~/workspace/custom-skills/stock-analysis/references/04-balance-sheet-detail-offbs-distress.md` — §§10–13. Open with `muse.read` for quasi-debt sweep, toxic financing, goodwill, distress.
- `~/workspace/custom-skills/stock-analysis/references/04-balance-sheet-detail-cashflow-fcf.md` — §§14–22. Open with `muse.read` for accruals, FCF definition/normalisation, capex/SBC/tax/durability.
