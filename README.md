# Customer Segmentation using RFM Analysis (Power BI)

Syntecxhub Data Analysis Internship – Task 1, Project 1

This project groups 18,484 online customers into 11 segments based on how recently they bought, how often they bought, and how much they spent (RFM). It then studies each segment and suggests a marketing action for each one. Everything is shown in a 3-page Power BI dashboard.

## Dashboard

**Page 1 – Overview**
![Overview](screenshots/1_Overview.png)

**Page 2 – Segment Behaviour**
![Segment Behaviour](screenshots/2_Segment_Behaviour.png)

**Page 3 – Recommendations**
![Recommendations](screenshots/3_Recommendations.png)

## Data

- **Source:** AdventureWorksDW sample data (Microsoft), Internet Sales table
- **Period:** July 2005 to July 2008
- **Size:** 60,398 order lines, 27,659 orders, 18,484 customers, total sales 29,358,677.22

## Files in this repository

| File | What it is |
|---|---|
| `RFM_Analysis_Task.pbix` | The Power BI dashboard |
| `RFM_Ready_Data.xlsx` | Cleaned data with RFM scores and segments (Customers, Sales, Products, Segments sheets) |
| `RFM_Lookup_and_Check.xlsx` | Corrected segment table, expected results used to check the dashboard, and notes |
| `RFM_Table.xlsx` | Original segment table (before fixes) |
| `screenshots/` | Images of the 3 dashboard pages |

## Steps followed

### 1. Data cleaning

- Kept only the columns needed for the analysis
- Checked for blank customer IDs, blank dates and zero or negative sales amounts – none found
- Checked for duplicate order lines (same order number and line number) – none found
- Checked that every sale links to a valid customer and product – all matched
- Joined customer details with city and country

### 2. RFM calculation

| Metric | Meaning | How it was calculated |
|---|---|---|
| Recency | Days since last order | Days from the customer's last order to **1 Aug 2008** |
| Frequency | Number of orders | Count of distinct order numbers (not order lines) |
| Monetary | Total spend | Sum of sales amount |

**Why 1 Aug 2008 and not today's date?** The data ends on 31 Jul 2008. Measuring from today would make every customer look inactive, so the day after the last order is used.

### 3. Scoring (1 to 5)

- **R Score:** customers split into 5 equal groups by Recency. Most recent = 5.
- **M Score:** customers split into 5 equal groups by Monetary. Highest spend = 5.
- **F Score:** fixed groups – 1 order = 1, 2 = 2, 3 = 3, 4 = 4, 5 or more = 5.

**Why fixed groups for Frequency?** 63% of customers placed only 1 order. Splitting into 5 equal groups would put identical customers into different scores, so fixed groups are more accurate here.

The three scores are combined into one RFM Score (for example R=4, F=5, M=5 gives 455), which is then matched to a segment.

### 4. Fixes made to the segment table

The original `RFM_Table.xlsx` had three problems:

1. Scores 231, 241 and 251 were listed under two segments (About To Sleep and Hibernating). Each score must point to only one segment, so they were kept only in About To Sleep.
2. "Hibernating customers" and "Lost customers" were spelled differently on the two sheets. Names were made the same.
3. Segment Order had two segments numbered 11 and none numbered 7. It was renumbered from 1 (Champions) to 11 (Lost Customers).

### 5. Power BI model and measures

- Relationships: Customers → Sales (CustomerKey), Products → Sales (ProductKey)
- Segment column sorted by Segment Order so charts run from best to worst segment
- Measures: Total Sales, Total Orders, Total Customers, Avg Order Value, Avg Recency, Avg Frequency, Avg Monetary, % of Customers, % of Revenue

## Results by segment

| Segment | Customers | % of Customers | % of Revenue | Avg Recency (days) | Avg Orders | Avg Spend |
|---|---|---|---|---|---|---|
| Champions | 63 | 0.3% | 1.8% | 62.5 | 7.98 | 8,258.48 |
| Loyal | 550 | 3.0% | 11.6% | 126.0 | 3.12 | 6,207.11 |
| Potential Loyalist | 611 | 3.3% | 0.4% | 99.4 | 3.30 | 191.29 |
| Promising | 4,605 | 24.9% | 29.5% | 89.3 | 1.44 | 1,880.48 |
| New Customers | 3,419 | 18.5% | 0.4% | 96.5 | 1.05 | 37.54 |
| Need Attention | 1,165 | 6.3% | 16.7% | 144.8 | 2.25 | 4,200.84 |
| About To Sleep | 1,142 | 6.2% | 1.2% | 209.6 | 1.02 | 302.21 |
| At Risk | 1,807 | 9.8% | 26.9% | 283.9 | 2.11 | 4,370.27 |
| Cannot Lose Them | 1,798 | 9.7% | 11.0% | 440.3 | 1.00 | 1,793.24 |
| Hibernating Customers | 1,884 | 10.2% | 0.3% | 243.4 | 1.25 | 53.54 |
| Lost Customers | 1,440 | 7.8% | 0.2% | 327.4 | 1.00 | 40.56 |

## Key findings and recommendations

1. **Champions and Loyal** are only 3.3% of customers but bring 13.5% of revenue. Keep them with loyalty rewards and early access to new products.
2. **At Risk** customers bring 26.9% of revenue but have not ordered for about 284 days. This is the top priority for win-back emails and offers.
3. **Cannot Lose Them** (11.0% of revenue) bought one expensive item over a year ago. Offer matching accessories and a VIP discount.
4. **Promising** is the largest group (24.9% of customers, 29.5% of revenue). Push a second purchase with bundles.
5. **New Customers** are 18.5% of customers but only 0.4% of revenue. Use welcome emails and step-up offers.
6. **Hibernating and Lost** (18% of customers, 0.5% of revenue) should get only low-cost automatic emails.

## How to open

1. Download or clone this repository.
2. Open `RFM_Analysis_Task.pbix` in Power BI Desktop.
3. If Power BI asks for the data file, go to **Transform data → Data source settings → Change Source** and point it to `RFM_Ready_Data.xlsx` on your computer.

## Tools used

Power BI Desktop, Power Query, DAX, Microsoft Excel
