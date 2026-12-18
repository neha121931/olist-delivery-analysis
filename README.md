# Olist E-Commerce Delivery Performance & Customer Experience Analysis

## 1. Project Overview

This project analyzes the Brazilian Olist E-Commerce dataset to investigate the relationship between delivery performance and customer satisfaction.

**Main Business Question:**

Does late delivery have an association with lower customer review scores?

The project examines whether orders delivered after their estimated delivery dates tend to receive lower customer review scores.

## 2. Tools & Technologies

- **Excel:** Data inspection and cleaning.
- **SQL Server (SSMS):** Data exploration, cleaning, joins and analysis.
- **Python (Google Colab):** Data analysis, validation and visualization.
- **Power BI:** Interactive dashboard development.

## 3. Dataset Information

**Dataset Source:** Brazilian E-Commerce Public Dataset by Olist.

| Dataset | Records |
|---|---:|
| Orders | 99,441 |
| Order Reviews | 99,224 |
| Order Items | 112,650 |
| Products | 32,951 |

The datasets contain information about customer orders, reviews, products and delivery dates.

## 4. Business Problem

Late deliveries can negatively affect customer experience and satisfaction.

This analysis investigates whether late deliveries are associated with lower customer review scores.

The main objectives were:

- Identify late and on-time deliveries.
- Calculate the late delivery rate.
- Compare average review scores between delivery groups.
- Understand the relationship between delivery performance and customer satisfaction.

## 5. Data Cleaning & Preparation

The following steps were performed:

- Inspected datasets and their structures.
- Examined missing values.
- Checked delivery date columns.
- Identified delivered orders with valid estimated and actual delivery dates.
- Classified deliveries as Late or On-time/Early.
- Joined Orders and Order Reviews using `order_id`.
- Prepared the data for analysis and visualization.

**Late Delivery Definition:**

An order is classified as late when its actual delivery date is later than its estimated delivery date.

Orders without valid delivery dates were excluded from the late delivery rate calculation.

## 6. SQL Analysis

SQL Server Management Studio (SSMS) was used for:

- Data exploration and validation.
- Joining Orders and Order Reviews.
- Calculating late delivery rates.
- Comparing average review scores.
- Analyzing delivery status.
- Preparing summarized results for visualization.

## 7. Python Analysis

Python in Google Colab was used for:

- Loading and inspecting datasets.
- Data cleaning and preparation.
- Comparing review scores across delivery groups.
- Validating analytical results.
- Creating visualizations.

## 8. Key Findings

| Metric | Result |
|---|---:|
| Delivered orders with valid delivery dates | 96,470 |
| Late deliveries | 7,826 |
| Late delivery rate | 8.11% |
| Late orders with reviews | 7,700 |
| Average review score for late orders | 2.57 |
| On-time/Early orders with reviews | 88,653 |
| Average review score for on-time/early orders | 4.29 |

### Key Insights

1. Approximately 8.11% of delivered orders with valid delivery dates were delivered late.
2. Late orders received an average review score of 2.57.
3. On-time or early orders received an average review score of 4.29.
4. The results indicate an association between late delivery and lower customer review scores.

## 9. Power BI Dashboard

The Power BI dashboard presents delivery performance and customer experience insights through visualizations.

### Delivery Performance Dashboard

[Olist Delivery Performance Dashboard](olist/delivery-performance.png)

### Customer Experience Dashboard

[Olist Customer Experience Dashboard](olist/customer-Experience.png)
The dashboards focus on:

- Delivery performance overview.
- Late delivery rate.
- Delivery status distribution.
- Average review score comparison.
- Product category analysis.

## 10. Important Limitations

- This analysis identifies an association, not a causal relationship.
- Other factors, such as seller performance, product category and customer location, may influence review scores.
- Only delivered orders with valid estimated and actual delivery dates were included in the late delivery rate calculation.
- Review analysis includes orders with available review scores.
- Differences in order and review counts are due to missing or unavailable review records.

## 11. Conclusion

The analysis found that late deliveries were associated with lower average customer review scores in the Olist dataset.

On-time or early deliveries had a higher average review score than late deliveries.

These findings highlight the importance of delivery performance when evaluating customer experience in e-commerce.

## 12. Skills Demonstrated

- Data cleaning and preparation
- SQL joins and aggregations
- SQL Server
- Python data analysis
- Exploratory Data Analysis (EDA)
- Power BI dashboard development
- Data visualization
- Business problem-solving
- Data interpretation and communication
