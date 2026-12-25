# Exchanges and payments — metric definitions and interpretation

Detail for `exchanges-payments.md`. Open when computing or judging the sector metrics, especially take rate, flow-through, clearing coverage, or sub-sector-specific measures. All ranges are indicative only: they vary by market, product, cycle and regulatory regime, and the company's own 5–10 year history and closest sub-sector peers override every band here.

## Why the generic ratio set fails

Apply the two normalisations in `exchanges-payments.md` first — net revenue, and client/clearing balances stripped out. Then:

- **Operating margin** is not wrong but non-comparable and easily gamed. A 60% margin is normal here and says nothing alone; its level is set by the gross-vs-net reporting choice and product mix (market data and index at 60–75%, merchant acquiring at a fraction of that). The incremental flow-through margin is the informative figure.
- **ROCE / ROE** are mechanically broken in both directions. Include clearing member margin and the SGF in capital employed and ROCE prints in low single digits for a business with no real capital needs; strip them out and returns are 40–100%+, because true invested capital is a data centre and some software. Mature global networks and rating agencies have often bought back so much stock that book equity is small or negative, making ROE undefined, infinite or negative. Conversely, processors built by large acquisitions carry goodwill and acquired intangibles that swamp capital employed and depress ROCE toward the cost of capital regardless of franchise quality. Use ROIC on tangible operating capital excluding client funds, and separately ask whether acquisition prices were ever earned back.
- **D/E, net debt and interest cover** have a denominator problem. Client margin, settlement obligations and default funds are not debt; a clearing corporation that "owes" a member their margin is not levered. Restricted regulatory capital, core SGF contributions and investor protection balances are not cash available to shareholders and must never be netted against borrowings. Where equity has been bought back to near zero, D/E is arithmetically meaningless. Assess leverage as net debt / EBITDA on genuinely unrestricted cash and genuine borrowings, and test regulatory net-worth headroom separately.
- **Current ratio and working capital** are undefined in substance. Settlement receivables and payables are near-identical in size and settle within a day or two, so the current ratio hovers around 1.0 whatever the health of the business. Debtor days measure clearing-cycle mechanics, not credit quality — except at rating agencies, which carry real issuer receivables whose debtor days do carry information.
- **Free cash flow** is high quality but contaminated by float. These businesses genuinely convert 85–105% of net income to FCF, with capex typically 4–10% of net revenue, but settlement timing across a period end can swing the working-capital line by thousands of crore as a pure calendar artefact. Compute FCF excluding movements in client, settlement and margin balances, and check it against net income over 3–5 years rather than one period.
- **EV/EBITDA** usually has a wrong EV before the multiple is computed: much of the cash is not the company's, equity may be negative, and restricted funds cannot be netted. Build EV as market cap + genuine borrowings − genuinely unrestricted own cash. EBITDA also ignores amortisation of acquired intangibles, precisely where roll-up processors' economics are buried.
- **P/E** is the least bad headline metric but is contaminated by treasury income on the company's own corpus and on float. In a high-rate period that can be a large share of PBT, it is not operating performance, and it de-rates when rates fall. Always compute core P/E on operating PAT excluding other/treasury income, and strip the associated investable corpus out of market cap before comparing.
- **Sales/asset turnover, inventory turns and the cash conversion cycle** are undefined or trivially meaningless. Do not report them.

## Volume

**Compute:** exchanges — average daily turnover and average daily contracts by product, plus **premium** turnover for options, not notional. Depositories — demat accounts, transactions, corporate actions. Networks and acquirers — purchase volume (PV/TPV) and transaction count. Rating agencies — rated debt issuance and number of instruments and bank-loan ratings.

**Judge:** growth should exceed underlying market or GDP growth over a cycle. Single-year swings of ±30–50% are normal for exchanges. Payment volume growth of 10–20% is a reasonable marker in a digitising market.

Volume is the numerator of everything, the most volatile input, and the one most exposed to a single regulatory decision. Track it monthly where possible: Indian exchanges, depositories and NPCI publish monthly data long before results.

## Take rate / net revenue capture

**Compute:** net transaction revenue ÷ volume, tracked quarterly. Express it as basis points of turnover for cash equities, rate per contract or per crore of premium for derivatives, basis points of payment volume for networks (net revenue ÷ PV), or fee per rated instrument for rating agencies.

**Judge:** networks roughly **10–20 bps of PV** net of incentives; acquirers and PSPs **15–100 bps net** depending on mix; exchange cash equities low single-digit bps and structurally falling; derivative per-contract rates flat to falling. Stability matters more than level.

Take rate is where regulation, competition and mix change first show up, and it is the single most under-monitored line. A company growing volume 20% with take rate down 15% is barely growing. Always decompose revenue growth into volume, price and mix.

## Revenue mix: transaction vs recurring

**Compute:** split net revenue into (a) transaction and volume-linked revenue and (b) recurring annuity revenue — listing fees, annual issuer and custody charges, market data, colocation and connectivity, index licensing, ratings surveillance, KYC and e-voting, and SaaS or value-added services.

**Judge:** recurring revenue above **35–50% of net revenue** materially de-risks the equity. Global exchanges have deliberately pushed data, index and technology toward half of revenue. Pure transaction dependence deserves a lower multiple.

Recurring revenue is priced at roughly 1.5–2x the multiple of transaction revenue because it survives a volume collapse. This mix shift is the single biggest driver of exchange re-ratings over the last 15 years.

## Incremental (flow-through) margin

**Compute:** ΔEBIT ÷ Δnet revenue over the trailing 4–8 quarters, and separately over the last downturn.

**Judge:** **60–80% flow-through** in an up-cycle for exchanges, depositories and networks. Below 50% means costs are not actually fixed or price is being given away. Check downside flow-through too.

This is the entire investment case for operating leverage, and it is symmetric: a business that drops 70 paise of every incremental rupee to EBIT also loses 70 paise of every rupee lost. It tells you the shape of the earnings curve, which the margin level never does.

## Core opex growth vs volume growth

**Compute:** total operating expenses excluding variable and pass-through items, indexed against volume growth over 3–5 years. Watch technology and employee cost lines specifically.

**Judge:** core opex growing at **40–70% of volume growth** is healthy scale. Opex growing at or above volume growth means the fixed-cost story is false or the company is investing through a cycle — decide which.

The moat is a fixed cost base. If costs scale with volume — headcount-heavy servicing, per-transaction cloud or licence costs, rising regulatory compliance — the terminal margin is far lower than the current one.

## Core margin ex-treasury, and treasury share of PBT

**Compute:** EBIT excluding other and investment income ÷ net revenue. Separately, other income ÷ PBT and the corpus generating it.

**Judge:** treasury income below **15–20% of PBT** gives a clean read; Indian market infrastructure institutions in a high-rate period can run far above this. Indicative core EBIT margins: exchanges and depositories **50–70%**, networks **55–70%**, rating agencies **30–45%**, acquirers **20–40% on net revenue**.

Float income is a rate bet dressed as earnings. Capitalise it at a much lower multiple than fee income, or handle it as a separate balance-sheet item. It is the most common way a stagnating core is disguised.

## Market share and open interest

**Market share — compute** share of turnover, contracts or open interest by product; for payments, share of PV and of active credentials. Track over 8–12 quarters, not one. Vertically integrated derivative franchises commonly hold **80–100% share**, stable for years. In cash equities and unbundled markets, share erodes 1–3 points a year to competitors and off-exchange venues.

Liquidity is winner-take-most: order flow goes where the tightest spread is, which is where the flow already is. But the effect is **product-specific, not firm-specific**. Share stability, not share level, tells you whether the network effect is intact.

**Open interest (derivatives) — compute** open interest by product and the venue's share of it, average holding period, and concentration by member. Rising open interest alongside rising volume is a genuine franchise; rising volume with flat open interest is churn. Open interest is the real switching cost: positions carry margin offsets and cannot be moved to a rival venue without cost. That is why incumbent derivative exchanges have never been successfully attacked head-on, while cash-equity venues are attacked constantly.

## Product and expiry concentration

**Compute:** top product and top three products as a percentage of net revenue. For Indian exchanges, also index options as a percentage of turnover and revenue, and revenue concentrated on specific weekly expiry days.

**Judge:** a top product below **40–50% of revenue** is comfortable; above **70%** the company is a single-regulatory-decision business.

Regulators periodically decide that one product has grown socially undesirable. Contract-size increases, expiry-day rationalisation, position limits, margin hikes and transaction-tax changes have all cut volumes in a specific product by double digits within weeks. Model that scenario explicitly.

## Clearing risk

**Compute:** initial margin held; default fund or core Settlement Guarantee Fund (SGF) size versus the regulator-required minimum; the CCP's own **skin-in-the-game** tranche and its position in the default waterfall; Cover-1 and Cover-2 stress coverage; assessment (top-up) powers over surviving members; and the largest single member's share of margin and open interest.

**Judge:** a default fund able to withstand the default of the two largest members under extreme-but-plausible stress (**Cover-2**) is the international standard for systemically important CCPs; **Cover-1** is the minimum. The largest member should be below roughly **10–15% of exposure**. Any regulator-mandated SGF top-up is a direct hit to distributable earnings.

This is the only genuine solvency risk in an otherwise capital-light sector, and it is fat-tailed and low-frequency. Known global cases — a single member's positions blowing through margin and eating the mutualised default fund — show losses can exceed years of profit and destroy the franchise's regulatory standing. Read the CPMI-IOSCO PFMI quantitative disclosures, published quarterly.

## Regulatory capital and restricted funds

**Compute:** net worth versus the prescribed minimum for each licence (exchange, clearing corporation, depository, payment aggregator, rating agency); mandated transfers to the core SGF and investor protection funds; and the percentage of reported "cash" that is actually restricted.

**Judge:** look for meaningful headroom over minimum net worth, with restricted funds clearly disclosed and excluded from any net-cash or enterprise-value calculation. Restricted capital is not shareholder capital. Mandated profit transfers to the SGF reduce distributable earnings without appearing as a cost, and a regulator can raise the requirement at will.

## Networks and acquirers: incentives and cross-border mix

**Client incentives — compute** incentives, rebates and revenue share paid to issuers, acquirers and large merchants as a percentage of gross revenue, plus the trend in net revenue yield. The ratio should be stable or rise slowly with mix. A step-up on a large portfolio renewal is normal; a persistent multi-year climb is price erosion. This is where competitive pressure between networks is actually expressed: volume "won" by giving back more than it earns is negative-value growth, invisible if you look only at gross revenue or PV.

**Cross-border mix — compute** cross-border transaction volume growth and its share of net revenue; for exchanges, the share from higher-take-rate products and international members. Cross-border commonly carries several times the domestic take rate and a disproportionate share of profit, so track it separately every quarter. It is also the most cyclical, shock-sensitive line in the P&L: travel-linked volume collapsed hardest in the pandemic and rebounded hardest.

## Concentration: members, customers, issuers

**Compute:** top-10 trading members as a percentage of turnover; top-5 clients as a percentage of net revenue (acute for processors with a large bank or merchant contract); for rating agencies, revenue from repeat large issuers and from any single instrument class.

**Judge:** top-5 client concentration below **20–25% of net revenue**; no single member above roughly **10–15% of clearing exposure**. Concentration cuts twice: contract renegotiation risk on the revenue side and default risk on the clearing side. In processing, a single lost bank mandate can remove a fifth of revenue with 18 months' notice.

## Rating agencies: surveillance and rating quality

**Compute:** surveillance and annual fees as a share of total ratings revenue; default and transition rates by rating category versus peers; and the revenue split across bank-loan ratings, bond issuance and structured products.

**Judge:** surveillance at **35–50% of ratings revenue** provides a floor under an otherwise issuance-cyclical business. Default rates should be in line with or better than peers by grade. Ratings revenue is a call option on issuance volumes; only the surveillance annuity is defensive. Rating accuracy is the licence to operate — a visible accuracy failure in a large asset class is existential, not cyclical.

## Operational resilience

**Compute:** outages, trading halts, settlement failures and glitch-framework penalties over five years; system uptime; capacity headroom versus peak load; and disaster-recovery switchover performance.

**Judge:** zero material outages. Any multi-hour halt is a serious event. Uptime is the product: a major outage triggers regulatory penalties, compensation, senior-management accountability action and, in competitive markets, permanent order-flow migration. It is also a leading indicator of underinvestment in a business whose only real capex is technology.

## Free-cash-flow conversion excluding float

**Compute:** (cash flow from operations − capex) ÷ profit after tax, with movements in client, settlement, margin and SGF balances removed from operating cash flow. Also capex as a percentage of net revenue.

**Judge:** conversion of **85–105%**; capex of **4–10% of net revenue** for exchanges and networks, higher for processors building platforms. Sustained conversion below 80% in a capital-light business means capitalised software is flattering EBIT or receivables are stretching.
