# Exchanges and payments — red flags, cycle, and India vs global

Detail for `exchanges-payments.md`. Open when screening for accounting, clearing, governance or regulatory problems; when modelling cycle and structural change; and for any Indian market infrastructure institution, payment company or rating agency. Verify current regulatory percentages, fees and product rules against the latest regulator circular before relying on them: they change.

## Red flags: volume and revenue quality

- **Notional turnover quoted instead of premium turnover** for options. Notional grows explosively as strikes proliferate and expiries shorten, while the economically relevant base — premium, or contract count — grows far less. Insist on the premium and contract-count series.
- **Volume concentrated in ultra-short-dated, retail-driven products.** High revenue per unit of underlying economic activity is precisely what attracts regulatory intervention. Treat it as high-quality cash flow with a low-quality life expectancy.
- **Take rate rising for reasons management cannot decompose.** A rise from a one-off fee-slab change, a tax pass-through or a mix shift is not pricing power.
- **Revenue growth with falling take rate and rising incentives** — the company is buying volume.
- **Treasury income rising as a share of PBT while core operating profit is flat.** Very common in Indian market infrastructure institutions during high-rate periods, and the most frequent way core stagnation is disguised.

## Red flags: clearing risk and capital

- **Default fund or margin model calibrated to a stale volatility regime.** Look for regulator-mandated top-ups, changes in stress scenarios, or an unusually low SGF relative to peak open interest.
- **Thin or falling skin-in-the-game** relative to the mutualised default fund: it misaligns the CCP's incentives on margin adequacy.
- **Rising concentration of open interest or margin in a single member or client group.** The historical CCP losses all began this way.
- **Procyclical margin models** that force large intra-crisis calls: they protect the CCP but generate member defaults, litigation and regulatory backlash.
- **Restricted funds presented as cash** in investor presentations, or netted in a "net cash" figure.

## Red flags: accounting and disclosure

- **Gross-vs-net revenue reclassification** in a payment company, or a change in the principal-vs-agent judgement. It resets the entire revenue and margin history; rebuild a like-for-like series before quoting any growth rate.
- **Aggressive capitalisation of internally developed software**, with capitalised development rising as a share of technology spend. In a business whose only real investment is technology, this directly manufactures EBIT.
- **Roll-up processors' "adjusted EBITDA"** excluding perpetual integration, restructuring and share-based costs; organic-growth definitions that change year to year; acquisition accounting that parks costs in purchase-price allocation.
- **Segment re-definition** that moves data, connectivity or listing revenue between buckets, obscuring the transaction-versus-recurring split.

## Red flags: governance and regulation

- **Conflicts of interest at the infrastructure institution:** a market-infrastructure entity competing with its own members, preferential access to data or infrastructure for some participants, or opaque colocation and tick-by-tick data allocation. This has been the source of the most damaging regulatory actions against exchanges globally and in India, with multi-year overhangs, disgorgement and blocked listings.
- **Repeated technical glitches** and the associated penalty framework — a leading indicator of underinvestment and of regulatory patience running out.
- **Rating-agency-specific:** rating shopping, unusually fast fee growth in one structured product class, high analyst attrition, ratings that lag market-implied spreads by long periods, or a large share of revenue from a small group of frequent issuers.
- **Regulatory consultation papers** on fee caps, product design, expiry structure, position limits, interchange or MDR. These are public and typically precede the earnings impact by 3–12 months. A model that has not read the live consultation papers is stale.

## Cycle: volatility-linked, not GDP-linked

The direction differs by sub-sector. Volatility spikes drive trading volumes, margin balances and clearing revenue **up**, while simultaneously shutting the IPO window (listing fees), freezing bond issuance (rating-agency revenue) and suppressing discretionary spending (card volumes). A single macro shock therefore moves the sub-sectors in opposite directions. Do not model "market infrastructure" as one cycle.

**Rates are a first-order earnings driver, twice over.** Higher rates raise float income on margin and settlement balances — a pure windfall to CCPs, depositories and acquirers — and simultaneously compress the multiple applied to fee streams. When rates fall, that float income disappears. Check how much of the last three years' earnings growth was rate-driven before extrapolating.

**Retail participation cycles.** Derivative and cash-equity volumes in emerging markets are heavily retail-driven and mean-revert after drawdowns, with a lag. A multi-year bull market that has doubled demat accounts and trebled option volumes is not a permanent base rate.

## Structural forces to price explicitly

- **Regulatory price-setting is the dominant risk.** Interchange caps (EU Interchange Fee Regulation, US debit-interchange regulation and routing mandates), mandated zero-MDR regimes, exchange transaction-fee caps and "true-to-label" pricing rules have each permanently reset take rates in their markets. A licence that bars entry usually comes with a regulator that sets price; the moat and the risk are the same object.
- **Account-to-account real-time payments** (UPI, Pix, FedNow, European instant payments) bypass card rails entirely and, where mandated free, remove the toll rather than shrink it. This is the single largest secular threat to card-network and acquirer economics, and it is furthest advanced in India.
- **Disintermediation of the venue.** Off-exchange internalisation, dark pools, systematic internalisers, payment for order flow, all-to-all bond platforms and direct listings each take a slice of the addressable pool without competing on the exchange's own terms.
- **Settlement compression** — T+1, moves toward T+0 and same-day settlement, and tokenised or DLT settlement experiments — reduces the margin and float balances that generate income for CCPs, and reduces the risk that justifies their existence. Positive for systemic safety, negative for float earnings.
- **Passive investing growth** is a durable tailwind for index franchises (AUM-linked royalties) and ETF-linked trading, and a headwind for high-turnover active flow.
- **Stablecoins and crypto rails** are a genuine medium-term threat to cross-border payment economics — the highest-margin line in the network P&L — and a source of new listed and traded products for exchanges.
- **Alternative credit assessment** — private credit not requiring public ratings, bank internal models, data-driven scoring — slowly erodes the rating-agency mandate at the margin, while regulatory requirements to be rated keep the floor in place.

**Where the moat actually is.** Not the technology; matching engines are commodities. It is (a) the licence, (b) pooled liquidity and open interest with their margin offsets, (c) the network's two-sided installed base of issuers and acceptance points, and (d) contractual, embedded recurring revenue in data and index licensing. Rank any company here by which of those four it actually owns.

## India: regulatory architecture

SEBI regulates exchanges, clearing corporations and depositories as **Market Infrastructure Institutions** under the SECC and Depositories regulations. The RBI regulates payment systems, payment aggregators and card networks' domestic operations. NPCI operates UPI, RuPay, IMPS and NACH as a not-for-profit. Distinctive features to check for any Indian market infrastructure institution:

- **Ownership caps and governance:** shareholding is capped for most holders — a low single-digit percentage for the general category, with a higher ceiling for specified financial institutions — so there is **no promoter** in the conventional sense. Do not run promoter-holding or pledge analysis. Instead read board composition, the Public Interest Directors, and the SEBI-approved appointment of key management. Governance risk here is regulatory-relationship risk, not promoter risk.
- **Mandated profit transfers:** exchanges and clearing corporations must contribute a prescribed share of profits to the clearing corporation's **Core Settlement Guarantee Fund**, and exchanges maintain Investor Protection Funds. Verify the current prescribed percentages from the latest SEBI circular — they change — and treat those transfers as a permanent reduction in distributable earnings and the balances as restricted.
- **Price regulation:** SEBI's "true-to-label" charges framework requires uniform, non-slab transaction charges, which removed the volume-rebate structure exchanges previously used. SEBI's regulatory turnover fee on options is levied on premium rather than notional. Both are regulatory pricing decisions with immediate revenue impact.
- **Product intervention:** SEBI has periodically tightened index-derivative rules — larger contract sizes, fewer weekly expiries per exchange, upfront premium collection, removal of calendar-spread benefits on expiry day, higher expiry-day margins. These measures reduced retail derivative turnover materially and quickly. Any Indian exchange model must carry an explicit product-intervention scenario.
- **Technical glitch framework:** SEBI prescribes uptime, disaster-recovery switchover timelines and financial disincentives for outages at market infrastructure institutions. There is no direct global equivalent of comparable specificity.

## India: payments, depositories, rating agencies

**Payments.** MDR on UPI person-to-merchant and on RuPay debit is effectively zero by statute for most merchant categories, so the domestic debit and account-to-account rails are **not monetisable at the network layer**: value accrues to banks, to the merchant, and to whoever monetises the customer relationship, not to a toll collector. Card economics in India are therefore essentially a credit-card story. Payment aggregators require RBI authorisation with prescribed net-worth thresholds; card-on-file tokenisation is mandated; cross-border payment-aggregator activity has its own licence. Contrast the US and EU, where interchange — capped in the EU, partially regulated for debit in the US — remains a large monetised pool. **Never apply developed-market card take rates to India.**

**Depositories and demat.** A duopoly whose volume is driven by new demat account additions, transaction debits, corporate actions, e-voting and KYC infrastructure: an annuity profile that behaves quite differently from exchange turnover. Monthly account and transaction data are public.

**Rating agencies.** SEBI-registered agencies earn a large share of revenue from **bank-loan ratings** driven by Basel capital rules, in addition to bond issuance — a revenue pool with no direct US analogue. Several Indian agencies earn a majority of consolidated revenue from **non-ratings research, analytics and global delivery centres**. Value those segments separately: they are outsourced-services businesses with different margins, currency exposure and competitive dynamics.

## Filings and data sources

**India:** Ind AS, standalone and consolidated; crore and lakh — normalise before cross-border comparison. Clearing corporations and depositories are usually **subsidiaries**, so read the subsidiary financials in the annual report, not just the consolidated statements, to see margin balances, the SGF and restricted funds. CARO reporting, the related-party note and the contingent-liability note (regulatory penalties, disgorgement, litigation with members) carry most of the risk signal. Earnings calls and monthly turnover releases are the highest-frequency data source.

**Global:** 10-K and 10-Q on EDGAR under US GAAP or IFRS. Exchanges disclose net revenue after transaction-based expenses — use that line, not gross. Networks disclose gross revenue, incentives and net revenue plus purchase volume, cross-border volume and processed transactions in the same tables. CCPs publish **CPMI-IOSCO PFMI quantitative disclosures quarterly** — margin, default fund, stress-test coverage and member concentration — the single best public source for clearing risk, with no equally structured Indian equivalent.

**Market data and colocation.** In the US and EU, market-data and connectivity fees are a large, high-margin and politically contested revenue line, subject to regulatory fee reviews, consolidated-tape initiatives and litigation by users. In India, data and colocation revenue is a smaller share, and colocation has itself been the subject of significant regulatory action. Do not assume the developed-market data-revenue mix is available to an Indian exchange.
