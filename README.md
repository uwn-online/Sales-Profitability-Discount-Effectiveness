
# Sales Profitability & Discount Effectiveness

A Power BI analysis examining whether retail sales and promotional activities translate into profitable growth, how discounting relates to contribution margins, and where businesses can reduce financial leakage through better campaign planning, pricing and cost management.

## Dataset

The synthetic dataset, provided for FP20 Analytics & ZoomCharts Challenge 43, covers three holiday seasons (2023/24, 2024/25 and 2025/26), eight European markets, 5,406 orders, 9,659 units sold and four product categories.

## Live Dashboard

[View the Interactive Power BI Report](https://app.powerbi.com/view?r=eyJrIjoiMmNiZjRhNmQtMTRmYS00MjJhLTk2ZTEtZWQ5ZmNjNTEwOTBlIiwidCI6IjQ2NTRiNmYxLTBlNDctNDU3OS1hOGExLTAyZmU5ZDk0M2M3YiIsImMiOjl9)

## Business Question

**How can retail leaders improve profitability, optimise promotional spending and discount strategies, and reduce financial leakage without undermining sales performance?**

The analysis is structured around three management questions:

**How well is the business performing? → Are campaigns and discounts delivering profitable sales? → Where is financial value being lost?**

## Key Findings

- **Strong sales do not always translate into profitability:** The business generated €1.22 million in net sales and €197,519 in contribution profit, achieving a 16.1% contribution margin.

- **Promotional trading delivers a disproportionately small share of profit:** Campaigns accounted for 57.0% of net sales but only 10.7% of contribution profit, achieving a 3.0% contribution margin. Black Friday and Cyber Monday recorded contribution losses of €28.81k and €2.38k respectively.

- **Higher discount bands are associated with weaker profitability:** Discount bands of 20% and above generated a combined contribution loss of approximately €40.28k during promotional trading. The effective campaign discount rate reached 24.5%, with 91.6% of promotional units sold at a discount.

- **Product revenue and profitability are misaligned:** Electronics generated approximately €649k in net sales but only €7.42k in contribution profit, a margin of approximately 1.1%. Beauty generated €97k in sales and €45.81k in contribution profit.

- **Customer segments differ significantly in profitability:** During campaigns, premium shoppers generated €22.64 in contribution profit per order, while deal seekers recorded a loss of €5.54 per order.

- **Product costs and returns are major sources of financial pressure:** Net product costs accounted for 72.7% of net sales. Returns resulted in €162,833 in refunds, with 1,198 units returned and a 12.4% return rate.

- **Payment costs differ across sales channels:** Online payment fees averaged €6.54 per order, compared with €2.55 for in-store orders, warranting further investigation alongside channel sales value and payment fee ratios.

## Dashboard

### 1. Executive Performance Overview

**How well is the business performing across seasons, markets and products?**

Provides management with an overview of net sales, contribution profit, order volumes, discount intensity and returns.

The report compares holiday season performance, campaign profitability, geographic sales performance and product categories, highlighting differences between revenue generation and profitability.

![Executive Performance Overview](assets/Overview.png)

### 2. Campaign & Discount Effectiveness

**Are promotional campaigns and discounts generating profitable sales?**

Examines campaign profitability, promotional expenditure and the relationship between discount intensity and contribution margins.

The analysis compares discount bands, product profitability, campaign spending and contribution profit per order across customer segments.

![Campaign and Discount Effectiveness](assets/Campaign-effectiveness.png)

### 3. Profitability & Value Leakage

**Where is financial value being lost, and which costs warrant further investigation?**

Reconciles gross sales to contribution profit, showing how discounts, refunds, product costs and selling expenses affect profitability.

The analysis examines refund exposure across campaigns, product cost recovery following returns and payment processing costs across sales channels.

![Profitability and Value Leakage](assets/Value-leakage.png)

## Data Modelling

The Power BI semantic model follows a **star-schema structure**, consisting of one central Sales fact table and seven dimension tables: Date, Product, Location, Campaign, Customer Segment, Sales Channel and Discount Band.

The model uses one-to-many relationships with single-direction filtering from dimensions to the fact table.

Power Query was used to prepare the data, create supporting dimensions and merge surrogate keys into the Sales table. Reusable DAX measures support financial calculations, KPI reference labels and context-sensitive reporting.

A disconnected Waterfall Steps table supports the sales-to-profit reconciliation, while Core Measures and Dynamic Measures tables organise calculations.

ZoomCharts visuals provide interactive cross-filtering and hierarchical drill-down. Holiday season and city slicers support focused analysis on the campaign and value leakage pages.

![Power BI Semantic Model](assets/star%20schema.png)

## Key DAX Measures

Reusable DAX measures support financial reconciliation, profitability analysis, discount effectiveness, returns and operational cost efficiency.

The calculations demonstrate measure branching, filter context management, variables, safe division and dynamic KPI reference labels.

[View Key DAX Measures](dax/key-measures.md)

## Business Recommendations

1. **Optimise campaign expenditure.** Review loss-making campaigns, establish minimum profitability thresholds and redirect promotional investment towards commercially viable activities.

2. **Introduce profitability-based discount controls.** Establish product-specific discount limits and test revised promotional offers, taking customer segment profitability and demand into account.

3. **Reduce preventable product returns.** Investigate high-return products and campaigns, address underlying return drivers and improve product cost recovery while protecting customer experience.

4. **Improve procurement and operational cost efficiency.** Review supplier agreements, product sourcing costs, fulfilment expenses and channel-level payment fees to identify savings without compromising quality or availability.

5. **Rebalance the product portfolio towards profitable growth.** Review low-margin Electronics products and consider contribution margins alongside demand when allocating inventory, marketing and merchandising resources.

Illustrative scenarios in the full case study estimate approximately €30.1k in potential direct cost savings from campaign and product cost optimisation, alongside €29.2k in potential revenue leakage avoided through discount and refund reduction. These are conditional estimates across the combined trading periods, not realised savings or equivalent profit increases.

## Tools & Skills

**Power BI · DAX · Power Query · Star Schema · Data Modelling · ZoomCharts · Data Visualisation · KPI Development · Commercial Analysis · Profitability Analysis · Financial Reconciliation · Scenario Analysis · Interactive Drill-Down · Data Storytelling**

## Full Case Study

[Read the Full Sales Profitability & Discount Effectiveness Case Study (PDF)](documentations/Sales_Profitability_Discount_Effectiveness_Case_Study.pdf)

---
