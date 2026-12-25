# Earnings Quality — Detail: Margin and Growth Metric Definitions

Supplementary definitions for §§1–5 of `03-earnings-quality.md`. The main file carries the thresholds and interpretation; this file carries computation detail and points not repeated there.

## Margin context

The software firm in the §1 comparison may be spending three years of gross profit to acquire each customer. EBITDA margin also drives multiples and covenants, which is why it is manipulated; EBIT margin is the cleanest measure of scalable core profitability. A persistent double-digit adjusted-vs-reported EBITDA gap means the "clean" number overstates earning power. Multi-year gross-margin erosion is commoditisation working down every line.

## Growth metrics (§2)

| Metric | Computation |
|---|---|
| Revenue CAGR (3/5/10y) | (End/Start)^(1/n) − 1, consolidated |
| Organic growth % | Reported growth − acquired revenue contribution − FX; isolates the franchise from deal-making |
| Volume vs realisation | Units/tonnes/subscribers YoY vs revenue-per-unit YoY |
| Same-store / like-for-like | Revenue from outlets/contracts open the full comparable period; strips out the store-opening treadmill in retail, QSR, hotels |
| Book-to-bill | New orders ÷ revenue |
| Backlog coverage | Backlog ÷ trailing revenue, in months |
| Constant-currency growth | Reported growth excluding translation; FX tailwinds are not performance |

Roll-up growth resets the baseline every year. Pair an M&A-pause test with the serial-acquirer checks in `07-forensic-red-flags.md`. A Q4 that looks nothing like the 9M run-rate shows where discretion was exercised.

## Margin-ladder metrics (§3)

| Metric | Computation / note |
|---|---|
| Gross margin % | Gross profit ÷ revenue; construct manually for Ind-AS filers |
| GM delta | Change in GM in basis points, YoY and 5y trend; healthy trend flat-to-up |
| Raw material % of sales | Cost of materials ÷ revenue; sizes the input-cost exposure underwritten |
| EBITDA margin % | EBITDA ÷ revenue; state pre- or post-IFRS 16 |
| Adjusted-vs-reported EBITDA gap | (Adjusted EBITDA − reported) ÷ reported |
| Add-backs as % of EBITDA | Sum of all adjustments ÷ EBITDA |
| EBIT margin % | EBIT ÷ revenue |
| SG&A / R&D / employee cost % | Each line ÷ revenue, 5-year trend; reveals whether growth is bought or earned |

GM flat with OPM falling also signals negative operating leverage — ask what SG&A is buying. Restructuring in five consecutive years is the recurrence test for add-backs. US reconciliation sits in the 10-K or 8-K Item 2.02.

## Operating leverage (§4)

Estimate the fixed/variable cost split first. Operating leverage determines earnings volatility and therefore the multiple deserved.

| Metric | Computation |
|---|---|
| Contribution margin % | (Revenue − variable costs) ÷ revenue; needed for breakeven |
| Decremental margin | Δ EBIT ÷ Δ revenue on a decline; e.g. what a 20% volume drop does to EBIT |
| Capacity utilisation | Volume ÷ rated capacity |

## EBIT-to-PAT bridge metrics (§5)

| Metric | Computation |
|---|---|
| PBT margin % | PBT ÷ revenue; where financing structure shows up |
| PAT margin % | PAT attributable to owners ÷ revenue; what equity holders actually own |
| PAT vs EBIT growth | 3–5 year CAGR of each |
| Minority interest % | NCI share ÷ consolidated PAT |
| Associate/JV share % | Share of profit of associates ÷ PAT |
