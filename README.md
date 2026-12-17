# Olist E-Commerce Business — Probability and Statistics

Individual semester project applying probability and descriptive statistics to real Brazilian e-commerce transactions.

**Student:** Abdul Qadeer (233614) | **Instructor:** Dr. Zubair Akbar  
**Subject:** Probability and Statistics | **Institution:** Air University, Multan Campus

The statistical interpretation builds upon the existing Excel and Power BI work by Aleeza Habib ([original project](https://github.com/aleezahabib33/Olist_Ecommerce_Project)). The analytical artifacts are retained unchanged; this semester submission focuses on statistical calculations and interpretation.

## Research questions and method

What is the empirical probability of delivery and delay? How frequent are repeat customers? How are review scores distributed, and how do averages differ by delivery outcome?

The [Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) contains orders, customers, items, payments, products, sellers, reviews, geolocation and category translations. Excel/Power Query supports data preparation; Power BI provides relational modeling, DAX, frequency charts and interactive filtering. Customer counts use distinct customer_unique_id; review distributions use distinct review_id. Delivery timeliness compares calendar dates; missing dates form a separate category.

## Verified statistical results

Calculated directly from the supplied CSVs:

| Statistic | Result |
|---|---:|
| Orders | 99,441 |
| Delivered status | 96,478 (97.02%) |
| On time / early | 89,941 |
| Late | 6,535 |
| Missing delivery dates | 2,965 |
| P(late given known delivery dates) | 6,535 / 96,476 = 6.77% |
| Unique customers | 96,096 |
| Repeat customers | 2,997 (3.12%) |
| One-time customers | 93,099 (96.88%) |
| Distinct review IDs | 98,410 |
| Mean distinct review score | 4.089 / 5 |
| Population variance of distinct review scores | 1.811 |
| Positive review probability (4 or 5) | 77.14% |
| Order-item records | 112,650 |
| Sum of item prices | R$ 13,591,643.70 |

Review frequency (scores 1–5): 11,282; 3,114; 8,097; 19,007; 56,910.

For a random historical customer, the repeat-purchase indicator is Bernoulli with p = 0.03119 and variance p(1-p). For ten independent draws with replacement from orders with known delivery dates, X ~ Binomial(10, 0.067737), E[X] = 0.6774, and P(X ≥ 1) = 1 − (1 − p)^10 ≈ 50.41%. This is a model illustration, not a forecast.

Mean review scores by delivery category (review rows joined to orders): on time/early 4.29, late 2.27, missing 1.76. This is descriptive association, not causation.

## Repository contents

- `01_Dataset/` — nine original CSV files
- `02_Excel_Analysis/Olist_Excel_Analysis.xlsx` — Excel workbook
- `03_PowerBi_Dashboard/Olist_ECommerce_Analytics.pbix` — Power BI Desktop report

Open the workbook in Microsoft Excel and the PBIX in Power BI Desktop. If refresh fails, update local source paths in Power Query to the dataset folder.

## Limitations

Historical observational data are not a random sample of future transactions. There are 99,224 review rows but 98,410 distinct IDs; repeated IDs agree on score. Delivery status and known-date counts differ by two orders. Existing dashboard measures, geographic mapping, currency formatting and category filters may require correction before relying on them. Sales are in Brazilian reais, not USD; profit cannot be calculated without costs. Original documentation and screenshots are intentionally omitted; the semester report and demo video are submitted separately.

## References

- [Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).
- [Original Excel and Power BI project, pinned source commit](https://github.com/aleezahabib33/Olist_Ecommerce_Project/tree/723adb0a5a8191db3278d22b0e8241cd3f7e5c5c).
- [Microsoft Power BI documentation](https://learn.microsoft.com/power-bi/).
