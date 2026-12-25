# Exchanges, depositories, clearing houses, rating agencies and payment networks — sector playbook

Use this when the company sits between two sets of counterparties and charges a toll on every transaction: stock, commodity and derivative exchanges; depositories and registrars; central counterparties and clearing corporations; credit rating agencies; index and market-data providers; card networks; and merchant acquirers, payment aggregators and processors.

These are **volume × take rate** businesses on an almost entirely fixed cost base: once the matching engine, settlement rails or scoring methodology exist, the marginal cost of the next transaction is near zero, so nearly every incremental rupee of net revenue drops to EBIT — in both directions. Hence 50–70% margins, balance sheets stuffed with client margin, settlement float and default funds that are neither the company's assets nor its debts, gross-or-net revenue reporting for the same payment economics, and licences that both bar entry and cap price.

Analyse the sector as **volumes × net take rate, flow-through margin on a fixed cost base, and two tail risks: a regulator that resets the price, and a clearing member that defaults.** All ranges below are indicative only — they vary by market, product, cycle and regime, and the company's own 5–10 year history and closest sub-sector peers override every band.

## Two normalisations before any ratio

**1. Get to net revenue.** Reported revenue routinely contains money the company never keeps:

- Acquirers, aggregators and processors may report **gross** revenue including interchange and scheme fees they pass through, depending on the principal-vs-agent judgement (Ind AS 115 / ASC 606). The same business shows roughly 15–25% EBITDA margin on gross revenue and 40–55% on net, and one revenue figure can be four to six times the other. Never compare gross and net reporters on margin, EV/Sales or growth without restating.
- Card networks report gross revenue less **client incentives and rebates**, commonly 30%+ of gross. Incentives are the real pricing mechanism; only net revenue is analysable.
- US equity exchanges report transaction revenue gross of **liquidity rebates and routing costs** (maker-taker); gross can be several times the net capture. Use disclosed net revenue.
- Indian exchanges collect SEBI turnover fees and, as agent, STT/CTT and stamp duty. Confirm what is inside revenue; regulatory pass-throughs are not earnings.

**2. Strip client and clearing balances off the balance sheet.** Client margin, settlement obligations, core Settlement Guarantee Funds (SGF), investor protection funds and in-transit merchant balances appear as both an asset and an equal liability. They are custodial; leave them in and every capital-based ratio is fiction.

The generic set still misleads after that (full treatment in the metrics detail file). In short: judge flow-through, not margin level; use ROIC on tangible operating capital excluding client funds, not ROCE/ROE; client balances are not debt and restricted funds are not shareholder cash, so net debt/EBITDA uses unrestricted cash and genuine borrowings only; the current ratio (~1.0) and debtor days measure clearing mechanics, not credit quality (rating agencies excepted); FCF excludes client/settlement/margin movements over 3–5 years; EV is market cap + genuine borrowings − unrestricted own cash; and P/E must be **core P/E excluding treasury income**, corpus stripped from market cap. Do not report asset turnover, inventory turns or the cash conversion cycle.

## The metrics that actually matter

The decisive checks (definitions in the metrics detail file):

| Metric | Check |
| --- | --- |
| **Volume** — ADV/contracts by product (options **premium**, never notional); demat accounts/transactions; purchase volume and transaction count; rated issuance | Growth above market/GDP over a cycle; exchange swings of ±30–50% a year are normal, payment volume +10–20% fits a digitising market. Track monthly where published (Indian exchanges, depositories, NPCI). |
| **Take rate** — net transaction revenue ÷ volume, quarterly | Networks ~10–20 bps of purchase volume net of incentives; acquirers/PSPs 15–100 bps net; cash equities low single-digit bps and falling; derivative per-contract flat to falling. Stability beats level; decompose growth into volume, price and mix. |
| **Recurring share of net revenue** — listing, annual issuer/custody, data, colocation/connectivity, index, surveillance, KYC/e-voting, SaaS/VAS | Above 35–50% materially de-risks the equity, at roughly 1.5–2x the transaction-revenue multiple. |
| **Flow-through margin** — ΔEBIT ÷ Δnet revenue, 4–8 quarters and through the last downturn | 60–80% in an up-cycle for exchanges, depositories and networks; below 50%, costs are not fixed or price is being given away. Symmetric on the way down. |
| **Core opex growth vs volume growth**, 3–5 years ex pass-throughs | Opex at 40–70% of volume growth is healthy; at or above it, the fixed-cost story is false or the company is investing through a cycle. |
| **Core EBIT margin ex-treasury; treasury share of PBT** | Treasury below 15–20% of PBT for a clean read. Core EBIT: exchanges/depositories 50–70%, networks 55–70%, rating agencies 30–45%, acquirers 20–40% on net revenue. |
| **Market share by product**, 8–12 quarters; **open interest** for derivatives | Integrated derivatives hold 80–100% stably; cash/unbundled share erodes 1–3 points a year. Liquidity is winner-take-most but product-specific; volume with flat open interest is churn. |
| **Product and expiry concentration** | Top product below 40–50% of net revenue is comfortable; above 70% is a single-regulatory-decision business. In India, check index options and weekly-expiry concentration. |
| **Clearing coverage** (CCPs) — margin, default fund/core SGF vs minimum, skin-in-the-game and waterfall position, assessment powers, largest member | Cover-2 (two largest members' default under extreme-but-plausible stress) is the systemic standard, Cover-1 the minimum; largest member below ~10–15% of exposure. Read quarterly PFMI disclosures. |
| **Regulatory capital headroom** | Net worth comfortably above each licence minimum; mandated SGF/investor-protection transfers are permanent cuts to distributable earnings; restricted balances stay out of net cash and EV. |
| **Incentives as % of gross revenue; cross-border mix** (networks/acquirers) | Incentives stable or rising slowly with mix; a persistent climb is bought volume. Cross-border carries several times the domestic take rate — track its profit share quarterly. |
| **Member, client and issuer concentration** | Top-5 clients below 20–25% of net revenue; no member above ~10–15% of clearing exposure. One lost bank mandate can remove a fifth of a processor's revenue. |
| **Rating agencies: surveillance share, rating quality** | Surveillance at 35–50% of ratings revenue; default/transition rates by grade at or better than peers. A visible accuracy failure is existential. |
| **Operational resilience**, five years | Zero material outages; a multi-hour halt brings penalties, compensation, accountability and possible permanent flow migration. |
| **FCF conversion excluding float** | 85–105% of PAT; capex 4–10% of net revenue. Sustained conversion below 80% suggests capitalised software or stretching receivables. |

## Valuation

**Default: core P/E and DCF, with a mix-aware sum-of-the-parts. Do not lead with EV/EBITDA and never with P/B.** Full method and bands: valuation detail file.

- **Core earnings first:** core PAT excludes other/treasury income at the effective tax rate; value the investable corpus separately at or slightly below carrying value, excluding restricted SGF, investor-protection and regulatory capital entirely. Headline P/E on total PAT makes an Indian market infrastructure institution with a large corpus look far cheaper than it is.
- **DCF as volume × take rate × flow-through margin.** Decisive assumptions: terminal take rate (assume compression absent a specific reason not to), mix shift to recurring revenue, and adverse regulatory pricing as an explicit probability-weighted branch, not a discount-rate bump.
- **Sum-of-the-parts where mixes differ:** index/data highest multiple, clearing and depository annuities next, cash-equity transaction revenue lowest; split rating-agency analytics from ratings the same way.
- **Indicative bands:** global integrated exchanges and index/data-heavy groups high-teens to low-30s P/E, 12–22x EV/EBITDA; card networks 25–35x (the question is whether the take rate survives, not whether they are expensive); acquirers/processors low-to-mid-teens P/E and single-digit to low-teens EV/EBITDA on net-revenue multiples only; rating agencies 25–35x. Indian market infrastructure institutions often command a premium to global peers — defensible only after stress-testing derivative intervention.
- **Cross-checks:** market cap ÷ net revenue; EV ÷ contracts or payment volume, like-for-like only; the terminal take rate implied by the price, and whether a regulator would tolerate it.
- **Never use:** P/B, EV/Sales on a gross reporter, ROE on a bought-back balance sheet, ROCE including client funds/SGF, EV netting restricted cash, EV/EBITDA across gross and net reporters, or peer averages across different recurring shares.

## Peer sets

Never one table — pricing power, regulators and failure modes differ:

1. **Vertically integrated derivative exchanges with captive clearing** — open interest and margin offsets locked in; near-monopoly, highest multiples.
2. **Cash-equity and competitive-venue exchanges** — unbundled/interoperable clearing and best-execution rules (US Reg NMS, EU MiFID/MiFIR) make flow contestable; internalisation, dark venues and payment for order flow take share. Never benchmark against group 1.
3. **Depositories, registrars, custody-adjacent** — annuity fees, account-growth-sensitive, regulator-priced.
4. **Clearing corporations and CCPs** — margin-float, rate-sensitive earnings plus unique tail default risk.
5. **Index, market-data and analytics** — recurring licences and AUM-linked royalties; compare with information services, not venues.
6. **Credit rating agencies** — issuance-cyclical, regulated, oligopolistic, issuer-pays; split out non-ratings analytics first.
7. **Card networks** — four-party schemes earning no interchange (it goes to the issuer) and taking no credit risk.
8. **Issuers, acquirers, PSPs, aggregators, gateways** — credit risk, merchant/chargeback risk, or thin gateway economics. **Never put a network and an acquirer in one table**; restate gross vs net first.

Respect four splits in every set: price-regulated vs price-free markets (capped interchange or zero MDR is a different business); licence monopoly/duopoly vs contestable markets, which decides whether take-rate compression is a certainty or an option; gross vs net reporting; and currency/transaction-tax regimes (India's STT/CTT, US Section 31 fees, European transaction taxes).

## Red flags

The thesis-changers (full screen in the red-flags detail file):

- **Notional options turnover instead of premium/contract count**, and volume concentrated in ultra-short-dated retail products — good cash flow, poor life expectancy, exactly what attracts intervention.
- **Take rate rising without decomposition** (fee-slab change, tax pass-through or mix is not pricing power); growth with falling take and rising incentives is bought volume; **treasury share of PBT rising while core profit is flat**.
- **Clearing:** margin/default-fund models calibrated to a stale volatility regime, SGF low against peak open interest, thin or falling skin-in-the-game, concentration in one member or client group, procyclical margin models. Restricted funds shown as cash or netted into "net cash" anywhere.
- **Accounting:** gross-vs-net reclassification (rebuild like-for-like history before quoting growth); capitalised internal software rising as a share of technology spend; roll-up "adjusted EBITDA" excluding perpetual integration, restructuring and share-based costs, with shifting organic-growth definitions; segment redefinitions obscuring the transaction/recurring split.
- **Governance/regulation:** competing with members, preferential data/infrastructure access, opaque colocation or tick-data allocation — behind the most damaging exchange actions, including disgorgement and blocked listings. Repeated glitches signal underinvestment. At rating agencies: rating shopping, fast structured-fee growth, analyst attrition, ratings lagging spreads.
- **Unread consultation papers** on fees, product design, expiry structure, position limits, interchange or MDR — public, and typically 3–12 months ahead of the earnings impact.

## Cycle and structural context

**Cyclicality is volatility-linked, not GDP-linked, and sub-sectors move in opposite directions:** volatility lifts trading, margin balances and clearing revenue while shutting IPOs, freezing bond issuance and suppressing card spending. **Rates hit twice** — float income up, fee multiples down — so check how much of the last three years' growth was rate-driven before extrapolating. Emerging-market retail volumes mean-revert after drawdowns with a lag; a bull market that doubled demat accounts and trebled option volumes is not a base rate.

Price explicitly (detail in the red-flags file): **regulatory price-setting**, the dominant risk — interchange caps, zero-MDR mandates, fee caps and "true-to-label" pricing permanently reset take rates; **account-to-account real-time payments** (UPI, Pix, FedNow, European instant) bypassing card rails and, where mandated free, removing the toll — the largest secular threat to networks/acquirers, furthest advanced in India; **venue disintermediation** (internalisation, dark pools, payment for order flow, all-to-all platforms, direct listings); **settlement compression** (T+1 toward T+0, tokenised/DLT) cutting CCP float; **passive growth** helping index royalties, hurting active flow; **stablecoins** threatening cross-border economics; **alternative credit assessment** eroding the rating mandate at the margin.

The moat is not technology — matching engines are commodities. It is the licence, pooled liquidity and open interest with their margin offsets, the two-sided issuer and acceptance base, and embedded data/index contracts. Rank each company by which it actually owns.

## India vs global

SEBI regulates exchanges, clearing corporations and depositories as **Market Infrastructure Institutions**; the RBI regulates payment systems, aggregators and networks' domestic operations; NPCI runs UPI, RuPay, IMPS and NACH as a not-for-profit. Verify current percentages, fees and product rules against the latest circular.

- **No promoter:** shareholding caps (low single digits for most holders, higher for specified financial institutions) make promoter and pledge analysis inapplicable. Read board composition, Public Interest Directors and SEBI-approved key-management appointments; governance risk is regulatory-relationship risk.
- **Mandated transfers** of a prescribed profit share to the core SGF, plus investor protection funds, permanently cut distributable earnings; balances are restricted.
- **Regulated price and product:** "true-to-label" uniform non-slab charges removed volume rebates; SEBI's options turnover fee is on premium, not notional. Repeated index-derivative tightening — larger contract sizes, fewer weekly expiries per exchange, upfront premium, no calendar-spread benefit on expiry day, higher expiry-day margins — has cut retail turnover materially and quickly, so every Indian exchange model needs an intervention scenario. SEBI's glitch framework has no global equivalent of comparable specificity.
- **Payments are not monetisable at the network layer:** MDR on UPI person-to-merchant and RuPay debit is effectively zero by statute for most categories; value accrues to banks, merchants and whoever owns the customer relationship. Cards are a credit-card story. **Never apply developed-market card take rates to India.**
- **Depositories** are a duopoly on new demat accounts, debits, corporate actions, e-voting and KYC — an annuity profile unlike exchange turnover, with monthly public data.
- **Rating agencies** earn heavily from Basel-driven **bank-loan ratings**, a pool with no US analogue, and several earn most revenue from non-ratings research, analytics and global delivery centres — value separately.
- **Filings and data:** Ind AS standalone and consolidated, crore/lakh (normalise cross-border); clearing corporations and depositories are usually subsidiaries, so read subsidiary financials for margin, SGF and restricted funds, and CARO, related-party and contingent-liability notes for risk. Globally, use exchanges' net-revenue line, networks' gross/incentives/net and volume disclosure, and CCPs' quarterly PFMI disclosures. Market data and colocation are large and contested in the US/EU but a smaller share in India, where colocation has drawn significant regulatory action — do not assume the developed-market mix.

## Checklist

- [ ] Restate revenue to net before any growth rate or margin; strip client margin, settlement balances, core SGF, investor protection funds and restricted capital from assets, liabilities, cash, EV and capital employed.
- [ ] Decompose net revenue growth into volume, take rate and mix by product over 8+ quarters; options on premium/contract count, never notional.
- [ ] Recurring share of net revenue and its trend; flow-through margin up-cycle and downturn; core opex growth vs volume growth over 3–5 years.
- [ ] Treasury/float income separated from core profit; core P/E ex-treasury with corpus out of market cap; earnings re-run at a normalised rate.
- [ ] Product concentration measured; explicit regulatory-intervention scenario for the top product.
- [ ] CCPs: PFMI Cover-1/Cover-2, skin-in-the-game, assessment powers, largest-member concentration; net-worth headroom and mandated SGF transfers checked.
- [ ] Networks/acquirers: incentives as a share of gross revenue, cross-border share of net revenue. Member, client and issuer concentration on revenue and risk sides.
- [ ] Five years of outages, glitch penalties, regulatory orders, disgorgement and member litigation reviewed; live consultation papers read.
- [ ] Capitalised software share of technology spend and roll-up adjusted-EBITDA add-backs tested.
- [ ] FCF excluding client/settlement/margin movements; conversion checked against PAT over 3–5 years.
- [ ] Sum-of-the-parts where transaction, data/index and technology revenue coexist; peers matched on vertical integration, price regulation, contestability and gross-vs-net reporting, not market cap or index membership.
- [ ] Terminal take rate implied by the current price stated, and whether a regulator would allow it.

## Detail Files

Open with `muse.read` when needed:

- `references/sectors/exchanges-payments-detail-metrics.md` — why generic ratios fail; definitions, computation, ranges and interpretation for every metric. Open when computing or judging a metric.
- `references/sectors/exchanges-payments-detail-valuation-peers.md` — valuation method, multiple bands, cross-checks, and the eight peer groups with cross-cutting splits. Open when setting multiples or building a peer table.
- `references/sectors/exchanges-payments-detail-red-flags-cycle-india.md` — full red-flag screen, cycle mechanics, structural threats, and India-vs-global regulation and filings. Open when screening for problems or analysing an Indian company.
