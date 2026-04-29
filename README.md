# Pharmaceutical Procurement Pricing Analysis
### Consulting Engagement — Nairobi, Kenya

**Type:** Consulting engagement — data analysis and procurement audit  
**Client:** Nairobi-based healthcare facility (anonymised)  
**Scope:** Procurement pricing audit across two periods — June to August 2025, and September to October 2025  
**Tools:** Python · pandas · NumPy · matplotlib · seaborn · Jupyter notebooks · Excel

---

## Background

A Nairobi-based healthcare facility had a formal procurement arrangement with a pharmaceutical supplier — referred to here as Supplier A — who held pre-qualified vendor status. Pre-qualified status means the facility had made a deliberate institutional decision to treat Supplier A as their primary, trusted source for medication purchases. This arrangement carries an implicit promise: in exchange for preferred vendor status and the predictable, high-volume business that comes with it, the supplier is expected to deliver pricing stability and competitive rates.

The facility had doubts about whether this promise was being honoured. Two specific questions were on the table. First: was Supplier A actually selling at better prices than other suppliers — was the pre-qualified arrangement commercially justified? Second: how often was the unit price for the same medication changing within a given procurement period? A pre-qualified supplier relationship is typically structured around price stability — the same medication should cost the same per unit throughout the agreement window. If prices were fluctuating within the period, the facility was effectively carrying spot-market risk despite having an arrangement designed to eliminate it.

I was brought in to answer both questions from the facility's raw transaction data. The analytical approach, methodology, framing, and all outputs were designed and executed independently.

---

## The Data

The primary data source was a single Excel file containing two sheets of pharmaceutical procurement records spanning June to October 2025 — 5,931 transaction rows in total, covering 1,418 unique medication codes across eleven suppliers. Each row represented a single purchase line: transaction date, invoice number, medication code, description, quantity, unit price, and supplier name.

The dataset was broadly clean. Two rows had missing medication codes, which were assigned a placeholder and tracked separately. Unit prices were rounded to the nearest whole shilling before analysis — a deliberate choice to avoid flagging decimal-level rounding differences as meaningful price changes when none existed.

---

## Objective 1 — Price Stability Audit

| | |
|---|---|
| **Goal** | Determine whether Supplier A was pricing consistently within the procurement period — and if not, quantify the financial consequence of that instability to the facility. |
| **What Was Achieved** | Of the high-priority medication codes supplied by Supplier A, **80.49% had been purchased at more than one price within the analysis period.** Only 19.51% had a single consistent price across all transactions. The average number of distinct prices per unstable code was 3.44 — one code had been purchased at 9 different prices. Across all purchase instances in the focus catalogue, approximately 60% were priced above Supplier A's own cheapest demonstrated price for that medication. The total overpayment against Supplier A's own baseline amounted to **6.09% of actual spend** on multi-price codes over the four-month period — rising to **7.94%** when measured against the full focus catalogue. There was a modest improvement between the two periods: the share of unstable codes fell from 38.71% to 29.89%, and the overpayment rate dropped from 7.71% to 4.46%. Whether this reflected better controls or natural variation was not determinable from the data alone. |
| **How I Did It** | Before any pricing analysis, I had to decide which slice of the 1,418-code catalogue was worth examining. Auditing all codes with equal weight would produce conclusions averaged across high-turnover chronic disease medications and specialist drugs ordered once in four months — not the same kind of procurement risk. I applied a two-dimensional Pareto analysis (the principle that a small subset of inputs typically drives the majority of outcomes), sorting all codes by both purchase frequency and total spend, and computing cumulative percentages in each dimension. The 80/20 pattern held in both: 80% of transaction volume was driven by 41% of codes, and 80% of total spend was concentrated in 27% of codes. I then placed every code into a two-by-two matrix — high vs low frequency against high vs low cost — producing four groups. Groups 1 through 3 (high frequency, high cost, or both) contained 373 codes representing 26% of the catalogue but approximately 77% of total spend. These became the exclusive focus of all subsequent analysis. Group 4 — low frequency and low cost — was set aside: the analytical effort required to audit it would not produce proportionate insight. With the scope defined, I isolated all Supplier A transactions within the 373-code dataset and counted the number of distinct unit prices per medication code. To measure financial impact, I established a baseline price for each code — defined as the cheapest price Supplier A had ever charged for it — and calculated percentage deviations from that baseline across every purchase instance. This framing was a deliberate analytical choice: comparing Supplier A's prices to their own cheapest demonstrated price, not to a market rate. This means the supplier cannot argue that market conditions explain the variation — the baseline is their own behaviour. A targeted output file was produced listing all medication codes where actual spend exceeded Supplier A's own baseline by more than 10%, designed as a ready-to-use negotiation reference document. |
| **Tools Used** | Python · pandas · NumPy · matplotlib · seaborn · Excel |

---

## Objective 2 — Cross-Supplier Competitiveness

| | |
|---|---|
| **Goal** | Determine whether Supplier A was genuinely delivering better prices than alternative suppliers — and whether the concentration of purchasing through a single vendor was commercially justified. |
| **What Was Achieved** | By the second period, Supplier A was fulfilling **91.69% of all orders and 97.58% of total spend** — the facility had concentrated purchasing to a degree that made meaningful comparison with alternatives nearly impossible from that period's data alone. Using the full four-month dataset to maximise the comparison sample, 119 medication codes were identified that had been purchased from both Supplier A and at least one alternative supplier. These 119 codes represented 36.28% of the focus catalogue and accounted for 50.41% of the spend analysed in this layer. The outcome of the comparison: Supplier A was cheaper in **54.62% of cases**, tied in **22.69%**, and more expensive in **22.69%**. Supplier A's pre-qualified status was not unjustified on price competitiveness grounds — they were the cheaper option in the majority of comparable cases. However, in cases where alternative suppliers were cheaper, the magnitude was often significant: 51.85% of those cases showed a price gap of more than 11%, and 11.11% showed a gap of more than 100%. |
| **How I Did It** | The cross-supplier comparison required careful framing given the data sparsity problem — by the second period, so little purchasing was happening outside Supplier A that a period-specific comparison would have been statistically thin. I used the full four-month combined dataset to build the largest defensible comparison set. For each of the 119 overlap codes, I compared the cheapest price available from Supplier A against the cheapest price available from any alternative supplier. Where the price difference was less than 1% in either direction, I classified the result as a tie — a deliberate threshold to avoid treating negligible differences as meaningful. The structural finding that framed the final recommendations was not just about individual code comparisons: the facility had concentrated 97.58% of spend through a single supplier without the locked pricing that should accompany such concentration. They had reduced their optionality without extracting the price certainty that is the commercial logic of a pre-qualified arrangement. The analysis concluded with two formal recommendations to the facility: first, a demand for locked pricing mechanisms — defined-period rate cards that eliminate intra-period price fluctuation — as a condition of continuing pre-qualified status; and second, a demand for most-favoured-customer pricing guarantees or a formal benchmarking process to ensure that the concentration of business was being rewarded with genuinely competitive rates. |
| **Tools Used** | Python · pandas · Excel |

---

*Every figure in this engagement was validated against the source data. Where two analytical approaches were possible — for example, cumulative versus count-based Pareto thresholds — both were run and the conclusions confirmed to hold regardless of method. The analysis reported findings in both directions: Supplier A's competitiveness on price was acknowledged fully alongside the evidence of pricing instability. An audit that only looks for evidence of overcharging is advocacy, not analysis.*
