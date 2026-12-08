
# Sales Performance & Business Intelligence Dashboard

## Live Dashboard

[View Interactive Sales Dashboard](https://ahmedasfour-create.github.io/sales-performance-business-intelligence/Sales_Performance_Dashboard.html)

## Project Overview

This project analyzes retail sales data to evaluate business performance,
identify profitability trends, and support data-driven management decisions.

The project uses the Sample Superstore practice dataset covering the period
2014–2017.

## Business Objectives

- Analyze total revenue and profitability.
- Evaluate sales performance across product categories.
- Compare regional business performance.
- Identify the most and least profitable products.
- Examine the relationship between discounts and profitability.
- Present findings through an interactive dashboard.

## Tools & Technologies

- Python
- Pandas
- Plotly
- Matplotlib
- Seaborn
- Google Colab
- Excel
- HTML

## Dataset

**Dataset:** Sample Superstore

**Records:** 9,994

**Unique Orders:** 5,009

**Unique Customers:** 793

**Period:** 2014–2017

The dataset is used for educational and portfolio purposes.

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Revenue | $2,297,200.86 |
| Total Profit | $286,397.02 |
| Unique Orders | 5,009 |
| Unique Customers | 793 |
| Profit Margin | 12.47% |
| Records Analyzed | 9,994 |

## Category Performance

| Category        |   Revenue |   Profit |
|:----------------|----------:|---------:|
| Technology      |    836154 | 145455   |
| Office Supplies |    719047 | 122491   |
| Furniture       |    742000 |  18451.3 |

The most profitable product category was **Technology**.

## Regional Performance

| Region   |   Revenue |   Profit |
|:---------|----------:|---------:|
| West     |    725458 | 108418   |
| East     |    678781 |  91522.8 |
| South    |    391722 |  46749.4 |
| Central  |    501240 |  39706.4 |

The strongest region by total profit was **West**.
The weakest region by total profit was **Central**.

## Top 5 Products by Profit

| Product Name                                                                |   Revenue |   Profit |
|:----------------------------------------------------------------------------|----------:|---------:|
| Canon imageCLASS 2200 Advanced Copier                                       |   61599.8 | 25199.9  |
| Fellowes PB500 Electric Punch Plastic Comb Binding Machine with Manual Bind |   27453.4 |  7753.04 |
| Hewlett Packard LaserJet 3310 Copier                                        |   18839.7 |  6983.88 |
| Canon PC1060 Personal Laser Copier                                          |   11619.8 |  4570.93 |
| HP Designjet T520 Inkjet Large Format Printer - 24" Color                   |   18374.9 |  4094.98 |

## Loss-Making Subcategories

| Sub-Category   |   Revenue |    Profit |
|:---------------|----------:|----------:|
| Tables         |  206966   | -17725.5  |
| Bookcases      |  114880   |  -3472.56 |
| Supplies       |   46673.5 |  -1189.1  |

## Monthly Sales Performance

The highest-revenue month in the analyzed dataset was **2017-11**,
with revenue of **$118,447.82**.

## Analytical Process

1. Imported the retail dataset using Pandas.
2. Inspected the dataset structure and data types.
3. Checked missing values and duplicate records.
4. Converted date columns into datetime format.
5. Created additional analytical fields.
6. Calculated business KPIs.
7. Analyzed category, regional, product, and discount performance.
8. Built interactive visualizations using Plotly.
9. Exported analytical results to Excel.

## Dashboard Features

- Revenue and profit KPI cards.
- Monthly revenue trend.
- Revenue by product category.
- Regional sales performance.
- Top 10 products by profit.
- Interactive charts and hover details.

## Management Recommendations

The analysis can support management in:

- Reviewing product categories based on profitability, not revenue alone.
- Investigating regions with relatively weak profit performance.
- Reviewing products and subcategories generating losses.
- Evaluating discount policies against their profitability impact.
- Monitoring monthly sales trends to support planning.

These recommendations should be interpreted in the context of the
dataset and its limitations.

## Project Files

- `Sales_Performance_Dashboard.html` – Interactive dashboard.
- `Sales_Analysis_Results.xlsx` – Detailed analytical tables.
- `README.md` – Project documentation.

## Limitations

This is an educational analysis based on a public practice dataset.
The dataset does not represent confidential company records or
a real company's verified financial performance.

## Author

Ahmed Mohamed Ahmed Saad Asfour

Business Administration – Accounting

Data Analytics | Business Intelligence | Financial Analysis

---

*Developed as an academic and professional portfolio project.*
