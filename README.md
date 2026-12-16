# Retail Sales Performance & Profit Analytics — Power BI Dashboard

A 6-page Power BI analysis of the Superstore dataset (9,994 transactions, 2014–2017), 
covering Executive Summary, Product, Region, Customer Segment, Discount Analysis, 
and Recommendations.

## At a Glance

- **Business question:** Where is the business losing profit, and what can be done?
- **Headline result:** $286K profit on $2.30M sales (12.5% margin), with losses concentrated in discounts above 20%.
- **Suggested action:** Require approval for discounts above 20% and audit the 80% discounts in Texas and Illinois.

## Key Findings
- Estimated up to about $67K in additional profit (about 23% uplift) from a discount cap (about $45K) and pricing or cost fixes (about $22K)
- Found that discounts above 20% are loss-making overall, although Technology stays
  profitable in the 21-30% band
- Isolated an 80% discount override in Texas/Illinois affecting only 2 sub-categories — 
  not a company-wide issue
- Discovered Central-Furniture as the only loss-making Region×Category combination company-wide

## Skills Demonstrated
- **Data Modeling:** Built a star schema (Fact + 5 Dim tables) from a flat source file; 
  diagnosed relationship, cardinality, and floating-point precision issues
- **DAX:** Wrote 25+ measures including ranking logic (ADDCOLUMNS/TOPN), multi-dimension 
  analysis (SUMMARIZE), time intelligence, and a manually built Pearson correlation
- **Analysis:** Multivariate (2–3 variable) analysis to surface findings hidden in 
  single-dimension views; root-cause quantification over surface-level metrics
- **Dashboard Design:** 6-page executive report with conditional formatting, Matrix, 
  Decomposition Tree, and combo visuals matched to each analytical question
- **QA & Debugging:** Cross-validated every figure against source data independently; 
  systematic isolation testing to trace discrepancies to their root cause

## Limitations & Assumptions

- The analysis uses historical Superstore transactional data.
- The two recovery levers may overlap, so the combined figure is an upper bound.
- A discount cap assumes sales volume holds, which has not been tested.
- Profit recovery estimates are directional and assume that identified discounting patterns can be influenced operationally.
- Customer lifetime value and inventory constraints are not included.
- Findings should therefore be validated against current business conditions before implementation.

## Pages
1. Executive Summary
2. Product Analysis
3. Region Analysis
4. Customer Segment Analysis
5. Discount Analysis
6. Recommendations

### Executive Summary
![Executive Summary](Summary.png)

### Product Analysis
![Product Analysis](Product.png)

### Region Analysis
![Region Analysis](Regional.png)

### Customer Segment Analysis
![Customer Segment Analysis](CustomerSegment.png)

### Discount Analysis
![Discount Analysis](Discount.png)

### Recommendations
![Recommendations](Recommendations.png)

### Data Model View
![Data Model View](ModelView.png)
## Tools Used
Power BI Desktop, DAX, Power Query

## Download
[Download the .pbix file](https://github.com/zcthinn/retail-sales-powerbi-dashboard/blob/main/Retail%20Sales%20Performance%20%26%20Profitability%20Analytics%20Project.pbix)
to explore interactively.

---

© 2026 Zar Chi Thinn. Please do not present this work as your own.
