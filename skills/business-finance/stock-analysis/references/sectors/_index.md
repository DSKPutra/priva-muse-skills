# Sector Router — Pick the Right Playbook Before You Compute Anything

Use when the company is identified but its governing playbook is not — or it straddles sectors. Sector decides which numbers exist: a bank has no industrial "revenue", a REIT's net income is understated by non-cash depreciation, a miner's peak margin is its most dangerous moment. The wrong playbook inverts the analysis.

## Step 1 — Classify by profit driver, not by index label

Index labels (GICS, NIC, exchange tags) serve portfolio construction and mislabel drifted economics. Ask instead:

1. **Where does operating profit come from?** Rank segments by EBIT/segment result from the segment note (Ind-AS 108 / ASC 280), not revenue — a trading segment can be 60% of revenue and 5% of profit.
2. **What is the balance sheet for?** This separates the four families: balance sheet **is** the product (loans/investments/policies; leverage is the model) → **financials**; a **physical asset base** earning a spread, often regulated/contracted → **real-asset/regulated**; **plant converting commodity input to output**, price-taker both sides → **cyclical-commodity**; **small relative to earnings**, value in brands/code/licences/people/distribution → **asset-light**.
3. **Who sets the price?** Regulator, exchange/spot market, contract/tender, or the company itself. This decides whether margin expansion is skill or luck.
4. **What is the unit of production?** Loans disbursed, tonnes shipped, seats flown, sq ft leased, subscriptions renewed, prescriptions filled, wafers started. If you cannot state it, do not route yet.
5. **What kills this business?** Credit losses, commodity collapse, regulatory reset, obsolescence, refinancing wall, one customer leaving. The failure mode names the family more reliably than the product.

Examples: a brand owner outsourcing production is not an industrial — `fmcg-consumer`, or `retail-ecommerce` via its own channel. Per-transaction-fee "technology" is `exchanges-payments`, not `it-saas`. A car maker's finance arm is a lender — `nbfc` beside `auto`.

## Step 2 — The routing table

Match on profit driver; two rows applying → Step 3. Named industry label: check Step 2a traps first, then the complete mapping in Detail Files.

| Playbook | Route here when |
|---|---|
| `banks.md` | Net interest income on a deposit-funded loan book; regulator sets capital adequacy |
| `nbfc.md` | Lender **without** a retail deposit franchise, funded by borrowings/securitisation — housing/vehicle/gold/micro/SME/consumer, captive arms |
| `insurance.md` | Underwriting result + float income; actuarial liabilities (life EV/VNB, P&C combined ratio, health, reinsurance, managed care) |
| `insurance-brokers-services.md` | **Places/distributes/administers** insurance, underwrites none; commission/fees on others' premium (brokers, MGAs, TPAs, online platforms) |
| `mortgage-reit-specialty-finance.md` | **Leveraged portfolio of financial assets or leased hardware**, not an operating business (mREITs, BDCs, CLOs, aircraft/container lessors) |
| `it-saas.md` | Software licences, subscriptions or people-hours; near-zero physical capital (IT services, SaaS, ER&D, cybersecurity) |
| `pharma-healthcare.md` | Profit depends on approval, patent life or clinical throughput (generics, CDMO, API, hospitals, diagnostics, devices) |
| `biotech-clinical.md` | **No approved product, no product revenue**; market cap is a probability-weighted claim on a future approval |
| `people-businesses.md` | Asset is **human time/judgement/attention**; capital trivial, gross profit is the real top line (staffing, consulting, agencies, TIC, RE brokerage) |
| `fmcg-consumer.md` | Branded repeat-purchase products through distribution; gross margin × velocity (food, HPC, alcohol/tobacco, durables, QSR) |
| `auto.md` | Units × contribution margin on a fixed cost base; deep cycle, operating leverage (OEMs, ancillaries, tyres, EV, dealerships) |
| `metals-mining.md` | Price-taker on an exchange-quoted commodity; spread over cost per tonne (steel, aluminium, copper, coal, iron ore, gold) |
| `oil-gas.md` | Crude/gas price, refining crack spread or regulated marketing margin drives profit (E&P, refining, marketing, city gas, LNG) |
| `utilities-power.md` | Regulated/long-contracted returns on an asset base; near-inelastic volumes (generation, T&D, renewables IPPs, water) |
| `waste-environmental.md` | Route density + a **permitted disposal asset** competitors cannot replicate; closure cost outlives the asset by decades (hazardous/medical waste, landfills, waste-to-energy, EPR recycling, remediation) |
| `realestate-reit.md` | Property NAV and rental/development cash flow; depreciation largely non-economic (developers, landlords, REITs/InvITs, homebuilders) |
| `infra-capitalgoods.md` | Order book converts over multi-year contracts; working capital is the battleground (EPC, roads/BOT, defence, machinery, ports) |
| `telecom-media.md` | Subscribers × ARPU on a spectrum/content-funded fixed cost base (telcos, towers/fibre, broadcast, OTT) |
| `aviation-hotels.md` | Perishable seat-night inventory; yield × occupancy × fixed cost (airlines, airports, hotels, restaurants, cruise, gaming) |
| `retail-ecommerce.md` | Thin margin on high throughput; store/fulfilment economics decide (grocery, apparel, jewellery, pharmacy, marketplaces, D2C) |
| `chemicals-cement.md` | Process manufacturing; utilisation and input spreads set margin (chemicals, agrochem, fertilisers, paints, cement, packaging) |
| `holdco-assetmgr.md` | Dividends, fees or fair-value gains on assets others operate (holdcos, AMCs, PE/alternatives, wealth) |
| `shipping-logistics.md` | Freight rates or per-shipment economics; asset-heavy vs asset-light differ sharply (shipping, terminals, 3PL, express, trucking) |
| `rail-freight.md` | Freight over a **rail network** owned/run — network utility, duopoly geography, common-carrier obligation, real pricing power |
| `exchanges-payments.md` | Take rate on transaction volume, or network/venue fees (exchanges, depositories, brokers, card networks, PSPs, bureaus) |
| `semiconductors.md` | Node/design cycle, fab utilisation or design wins; brutal capital intensity or none (fabless, foundries, IDMs, memory, semicap, EDA/IP) |

## Step 2a — DO NOT route on the label

Route on **who bears the risk and what the cash flow is a claim on**, never the noun in the label — these labels name what the company is *near*, not what it *is*.

| Label | Correct route (not the naive one) | Why / the test |
|---|---|---|
| REIT - Mortgage | `mortgage-reit-specialty-finance.md` (not `realestate-reit`) | Owns no buildings/tenants/leases; occupancy, WALE, NOI, FFO/AFFO undefined. Levered MBS book in repo: book value/share, economic return on book, duration gap, hedge ratio, prepayment, repo tenor/haircuts |
| Insurance Brokers | `insurance-brokers-services.md` (not `insurance`) | No underwriting risk or float: combined/loss ratio, solvency, EV/VNB don't exist; book value is a deal-price residue, often negative tangible. Organic growth, EBITDAC, compensation ratio, retention, net debt/EBITDAC |
| Rental & Leasing Services | `mortgage-reit-specialty-finance.md` lessor section (not industrial) | Earns funding-to-lease spread + residual bet. EV/EBITDA excludes depreciation (asset consumption) and interest (raw material), so 80–90% "EBITDA margin" is an artefact. Fleet age, utilisation, lease yield, residual realisation, maturity ladder |
| Healthcare Plans | `insurance.md`, **managed-care set only** | No P&C combined ratio, no life EV/VNB. Medical loss ratio vs statutory minimums, membership by line, premium/member/month, star ratings, risk adjustment, SG&A ratio |
| Shell Companies | `references/13-situations.md` §15, not a sector playbook | No business yet. Trust value/share, sponsor promote, warrants, PIPE/earn-outs on fully diluted count, redemption deadline. Sector playbook only after a merger closes (then also §1/§8) |
| Biotechnology | `biotech-clinical.md` pre-revenue; `pharma-healthcare.md` with marketed products | **Test: sells an approved product for its own account?** Collaboration/milestone/grant/licence income only = pre-revenue. Pharma margins divide by a licensing calendar, and ROE/OCF/FCF *improve* when R&D is halved. Use runway vs catalysts, stage advancement, risk-adjusted value per cash burned |
| Railroads | `rail-freight.md` (not `shipping-logistics`) | Network utility with pricing power; operating ratio is inverted (lower better) and moves with fuel surcharge. Central question: is FCF efficiency or a maintenance-capex holiday? |
| Solar / Utilities - Renewable | By activity, not as one industry | **Test: selling electrons or hardware?** Power under PPA/tariff/merchant → `utilities-power`; cells/wafers/modules/inverters/trackers → `semiconductors`; polysilicon/glass/encapsulants → `chemicals-cement`. Module margins collapse exactly when IPP returns improve |
| Conglomerates / Financial Conglomerates | `holdco-assetmgr.md` + SOTP, each subsidiary its own playbook | One consolidated multiple blends lender/manufacturer/landlord balance sheets; minorities may own much of reported profit. Listed stakes at market, unlisted on own multiples, deduct holdco debt/capitalised costs, discount vs own history |
| Real Estate Services | `people-businesses.md` (not `realestate-reit`) | Brokerage/agency/valuation/management own no property; cap rate/NAV/FFO/occupancy undefined. Commission on transaction volume vs semi-fixed producers who can resign; P/E lowest at peak. Use `realestate-reit` only for property actually held |
| Medical Distribution / Pharmaceutical Retailers | `retail-ecommerce.md` (not `pharma-healthcare`) | No molecule/patent/approval. Distributor: fractions of a percent on huge revenue, working capital and buy-side scale. Pharmacy: footfall, throughput, front-of-store mix. Low margin is the model, not weakness |
| Health Information Services | `it-saas.md` | Healthcare customer, software economics: recurring revenue, NRR, gross margin, CAC payback, capitalisation policy, switching costs |
| Advertising Agencies | `people-businesses.md` (not `telecom-media`) | Billings are client media money passing through; agent-vs-principal (Ind-AS 115/IFRS 15/ASC 606) moves "revenue" by a multiple with no economic change. Net revenue/gross profit, conversion ratio (EBITA ÷ gross profit), *average* net debt (year-end cash is media payables in transit) |
| Pollution & Treatment Controls | `infra-capitalgoods.md` (not `waste-environmental`) | Scrubbers/ESPs/membranes/ZLD are capital goods sold on customer capex: order book, execution, milestone billing, working capital |
| Trucking | `shipping-logistics.md` (not `rail-freight`) | Rents right-of-way from taxpayers; no network moat or common-carrier pricing power; asset turnover several times a railroad's |
| Communication Equipment | `infra-capitalgoods.md` (not `telecom-media`) | Sells *to* operators. Driver is their capex/tenders/product cycle, not ARPU/churn/spectrum. Cross-read `semiconductors` where value is silicon/optics/IP |
| Insurance - Specialty (MGA/MGU/coverholder) | `insurance-brokers-services.md` | Binds on others' paper: no reserves or risk capital; carrier loss ratio matters only as binder-renewal risk. Genuine specialty underwriters (title/mortgage/credit/warranty) stay in `insurance.md` |
| Credit Services | Split by risk | **Test: who carries the receivable?** Issuers/lenders → `nbfc`; networks/acquirers/processors/bureaus with no credit risk → `exchanges-payments`. Opposite failure modes: interchange caps vs credit cycle |
| Information Technology Services | `it-saas.md` or `people-businesses.md` | **Test: does the contract transfer delivery responsibility?** Markup on a head with no delivery obligation = staffing: gross profit/consultant, bill-pay spread, conversion ratio; margin on gross revenue *falls* as volume grows |
| REIT - Specialty | `realestate-reit.md` wrapper, then by what tenant pays for | Residual bucket: towers/fibre → `telecom-media` tenancy economics; power-backed data centres → `utilities-power`; timberland = land NAV; net-lease gaming = single-operator rent coverage |
| REIT - Hotel & Motel | `realestate-reit.md` structure + `aviation-hotels.md` earnings | Takes operating result via taxable subsidiary, not contractual rent; WALE/lease-expiry undefined. ADR, occupancy, RevPAR, hotel EBITDA margin, management agreement |
| Farm & Heavy Machinery / Auto with captive finance | Industrial playbook + `nbfc.md`, then SOTP | Consolidated debt/equity, asset turnover, ROCE describe neither: lender borrowings are raw material, manufacturer's are leverage. Separate book, funding, credit costs first |

On any of these lines, state in the output the label, the route rejected, and the route taken.

## Step 3 — Multi-segment companies

1. Rank segments by EBIT/segment result (India: Ind-AS 108 standalone + consolidated; US: ASC 280 note + MD&A). Note unallocated costs/eliminations; don't let them decide.
2. One segment >60% of EBIT → its playbook governs; the rest are adjustments.
3. Name secondary segments and their distortion in one line each (finance arm inflates debt and breaks debt/equity; property at historical cost hides value; trading inflates revenue, deflates margin).
4. Segments in different families → **SOTP**: each on its own multiple (lender P/B or P/adjusted book, brand EV/EBITDA or P/E, property NAV), net holdco debt/costs, holding discount if not separately monetisable. Never one consolidated P/E across a mixed group.
5. No segment >~40% of profit → de facto conglomerate, Step 4.
6. Score mechanically: `scripts/score.py` `segments` array scores each segment on its own benchmarks, blends by EBIT (fallback capital employed/revenue if a segment loses money), prints concentration/mixed-family/SOTP warnings. Copy `--example-segments`; see `references/11-scoring-rubric.md` §10.
7. Watch drift: compare profit mix with 3 and 5 years ago. A "specialty/SaaS" re-rating with unmoved mix is narrative; a genuine shift justifies changing the governing playbook — say so and date it.

## Step 4 — Conglomerates and holding companies

Route to `holdco-assetmgr.md` when parent operations are small and earnings are dividends/fees/equity-accounted subsidiary share — and **in addition** to operating playbooks when the group has several material, different businesses.

- **SOTP is the default**, not a supplement: listed stakes at market (state date; any illiquidity/lock-in discount), unlisted on own sector multiples, treasury/real estate separately; deduct holdco net debt, capitalise recurring holdco costs.
- **Holding discount is real and persistent** (monetisation tax, unsellable minorities, allocation doubt). Compare with its own five-year range, not zero.
- Consolidated statements are usually least useful: check profit attributable to owners vs total profit, and non-controlling interests.
- **Related-party transactions are the central governance risk**: India — RPT note, CARO, auditor qualifications, promoter pledge, inter-corporate deposits/guarantees; US — related-party disclosures, Item 13 of 10-K/proxy. Cross-subsidy changes who minorities finance.
- Capital allocation is the real asset: incremental capital by segment over five years vs incremental EBIT.

## Step 5 — When nothing fits

Rare, and almost never a missing playbook — economics drifted from the label, or two businesses are combined. Re-run Step 1; do not force a fit.

1. Decompose into the two or three sub-businesses it actually is; route each.
2. Route by economics: satellite operator ~ tower company (`telecom-media`); ship-leasing ~ equipment lessor, not shipping; data-centre owner is landlord, utility or SaaS analogue by contract.
3. Fall back to the family lens: cash conversion, ROIC vs cost of capital, own-history trajectory.
4. Check for a situation overlay instead: shell/SPAC, de-SPAC, pre-revenue developer, liquidation, treasury vehicle → `references/13-situations.md`; sector playbook only for the operating business that emerges.
5. State it: "Classified as X in the source data; routed to Y rather than the mapped Z because profit is driven by W."
6. Never substitute a peer set you do not believe in; use own full-cycle history and say peer comparison was unavailable.

## Sector families — metrics that break

Stop-rules (full table in Detail Files):

- **Financials:** revenue, debt/equity, net debt/EBITDA, EBITDA/EV-EBITDA, standard ROCE, standard FCF and inventory days are undefined — debt is raw material, interest is revenue. Use NII + fees or premium, CAR/CRAR/solvency, P/B on *adjusted* book (primary for lenders), NIM/cost-to-income/credit cost, ROE only beside ROA and capital adequacy.
- **Real-asset/regulated:** leverage is often normal — compare with peers and contracted cash-flow cover, not a generic 1x. EBITDA must pair with maintenance capex; P/E is distorted by depreciation/revaluation (REITs: P/FFO, P/AFFO); ROE may be capped by allowed return — earning it is correct performance; mandated REIT/InvIT payout is structural; separate growth from maintenance capex in FCF; developer inventory (unsold units) matters enormously.
- **Cyclical-commodity:** decompose revenue into price × volume; P/E inverts at extremes (low at peak = top, high at trough can = bottom); use mid/through-cycle margins, ROE and ROCE, never peak; P/B is a trough floor on replacement cost; leverage at peak is how these die; working-capital release in a downturn is not improvement; rising inventory into a price fall is the classic warning; peak payout often precedes a cut.
- **Asset-light:** standard metrics mostly work; P/B is largely meaningless (book omits brands/code/IP); check ROE is not manufactured by buybacks, FCF should track net profit, capitalised software/R&D policy, and falling asset turnover as an early warning; sustained high leverage is a red flag.

Playbook ranges are **indicative only** (market, cycle, accounting regime, period); peers and own multi-year history override any printed band.

## Checklist

- [ ] Segments ranked by EBIT/segment result, not revenue; five Step 1 questions answered (profit source, balance-sheet role, price setter, unit, failure mode)
- [ ] Label checked against Step 2a traps **before** accepting the industry mapping; conditional rows (Biotechnology, Solar, Credit Services, IT Services, Insurance - Specialty, Gambling, REIT - Specialty, Utilities - Renewable) decided by their stated test, side recorded
- [ ] Exactly one primary playbook; secondary playbooks named with the distortion each creates; captive finance / franchisor royalty / on-balance-sheet property separated, not blended
- [ ] SOTP where families mix; no blended P/E. Conglomerates: parts valued separately, holdco debt/costs deducted, discount vs own history, RPT and minority interests checked
- [ ] Undefined/inverted metrics for the family struck out; cycle position stated
- [ ] Peer set like-for-like (sector, size, model, market); otherwise own full-cycle history, stated
- [ ] India: standalone vs consolidated split, latest concall segment framing, promoter holding/pledge, CARO flags. US/global: 10-K segment note/MD&A, non-GAAP reconciliation (recurring SBC), risk factors
- [ ] Any override of the label/mapping stated in the output with the rejected route; indicative ranges anchored to peers and own history

## Detail Files

- `references/sectors/_index-industry-mapping.md` — every Yahoo Finance / Morningstar industry mapped to one playbook, with notes where the mapping is non-obvious or conditional. Open with `muse.read` when routing from a stated industry label.
- `references/sectors/_index-metric-families.md` — full table of which standard metrics are undefined, inverted or distorted in each of the four families. Open with `muse.read` before computing a standard metric across families.
