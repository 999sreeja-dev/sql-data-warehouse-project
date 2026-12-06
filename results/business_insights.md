# Business Analytics and Insights

## 1. Business Objective

The objective of this analysis is to transform integrated sales, customer and product data into actionable business intelligence.

The analytical framework supports decision-making across sales management, customer relationship management, product strategy and business performance monitoring.

## 2. Exploratory Data Analysis

The exploratory analysis establishes an understanding of the available data, its dimensions and overall business performance.

### Database Exploration

- Explore database tables and column definitions.
- Identify available customer countries.
- Explore product categories and subcategories.
- Identify the sales transaction date range.
- Examine customer birthdate ranges.

### Key Performance Indicators

| KPI | Business Purpose |
|---|---|
| Total Sales | Measure overall revenue performance |
| Total Quantity Sold | Understand sales volume |
| Average Selling Price | Evaluate average recorded unit price |
| Total Orders | Measure purchasing activity |
| Total Products | Understand product portfolio size |
| Total Customers | Measure customer base |
| Purchasing Customers | Identify customers who have placed orders |

## 3. Magnitude Analysis

Magnitude analysis evaluates how business measures are distributed across different dimensions.

| Analysis | Business Application |
|---|---|
| Customers by country | Identify geographical customer concentration |
| Customers by gender | Understand customer demographics |
| Products by category | Evaluate product portfolio distribution |
| Average cost by category | Understand product cost differences |
| Revenue by category | Identify revenue-generating categories |
| Revenue by customer | Understand customer contribution |
| Quantity sold by country | Evaluate geographical product demand |

## 4. Ranking Analysis

Ranking analysis identifies high-performing and low-performing business entities.

The SQL queries evaluate:

- Top 5 products by revenue.
- Bottom 5 products by revenue.
- Top 10 customers by revenue.
- Bottom 3 purchasing customers by number of orders.

### Business Applications

- Prioritise high-performing products.
- Investigate low-performing products.
- Identify valuable customers for retention initiatives.
- Evaluate customer engagement opportunities.

## 5. Change Over Time Analysis

Monthly sales performance is analysed using:

- Total sales.
- Number of distinct purchasing customers.
- Total quantity sold.

SQL date functions are used to aggregate transactions into monthly reporting periods.

### Business Applications

- Identify sales growth and decline.
- Detect potential seasonal patterns.
- Monitor changes in customer purchasing activity.
- Support demand and resource planning.

## 6. Cumulative Analysis

Cumulative analysis evaluates business performance across successive reporting periods.

The analysis includes:

- Annual sales totals.
- Running total of sales.
- Expanding average of annual average selling prices.

Window functions are used to calculate cumulative measures without losing the original reporting granularity.

### Business Applications

- Monitor long-term revenue development.
- Understand cumulative business performance.
- Evaluate changes in recorded selling prices.

## 7. Product Performance Analysis

Yearly product sales are compared against:

- The product's average annual sales.
- The product's previous available year's sales.

Products are classified according to whether their annual sales are:

- Above average.
- Below average.
- Equal to average.

Changes between reporting years are classified as:

- Increase.
- Decrease.
- No change.

### Business Applications

- Identify products with improving sales performance.
- Detect declining product performance.
- Support product portfolio reviews.
- Evaluate opportunities for promotional activities.

## 8. Product Cost Segmentation

Products are grouped into cost-based segments.

| Segment | Cost Range |
|---|---|
| Below 100 | Less than 100 |
| 100-500 | 100 to 500 |
| 500-1000 | Greater than 500 to 1000 |
| Above 1000 | Greater than 1000 |

The number of products within each segment is calculated to understand the distribution of product costs.

### Business Applications

- Evaluate product portfolio composition.
- Understand cost-based product positioning.
- Support product assortment decisions.

## 9. Customer Segmentation

Customers are segmented according to purchasing history and total spending.

| Segment | Classification Criteria |
|---|---|
| VIP | Purchasing lifespan of at least 12 months and spending above 5,000 |
| Regular | Purchasing lifespan of at least 12 months and spending of 5,000 or less |
| New | Purchasing lifespan below 12 months |

Customer lifespan is measured as the number of month boundaries between the first and last recorded order.

### Potential Business Strategies

| Segment | Recommended Strategy |
|---|---|
| VIP | Loyalty programmes and personalised retention initiatives |
| Regular | Cross-selling and repeat purchase incentives |
| New | Onboarding campaigns and engagement initiatives |

These segments are rule-based classifications rather than predictive machine learning models.

## 10. Part-to-Whole Analysis

Category-level sales are compared against total business sales.

Revenue Contribution (%) =
(Category Sales / Overall Sales) x 100

### Business Applications

- Identify major revenue-generating categories.
- Evaluate revenue concentration.
- Understand category-level business dependency.
- Support product portfolio diversification decisions.

## 11. Customer Performance Report

SQL View: gold.report_customers

The customer reporting view consolidates purchasing behaviour and customer-level business metrics.

### Customer Attributes

- Customer identifier.
- Customer name.
- Age and age group.
- Customer segment.

### Performance Metrics

- Total orders.
- Total sales.
- Total quantity purchased.
- Number of distinct products purchased.
- Customer lifespan.
- Last order date.
- Customer recency.
- Average order value.
- Average monthly spending.

### Business Applications

- Customer profiling.
- Customer retention analysis.
- Targeted marketing.
- Customer spending evaluation.
- Customer relationship management.

## 12. Product Performance Report

SQL View: gold.report_products

The product reporting view consolidates product-level sales performance and purchasing activity.

### Product Attributes

- Product identifier.
- Product name.
- Category and subcategory.
- Product cost.
- Product performance segment.

### Performance Metrics

- Total sales.
- Total orders.
- Total quantity sold.
- Number of distinct customers.
- Product lifespan.
- Latest sales date.
- Product recency.
- Average selling price.
- Average order revenue.
- Average monthly revenue.

### Product Performance Segmentation

| Segment | Total Sales |
|---|---|
| High Performer | Greater than 50,000 |
| Mid-Range | 10,000 to 50,000 |
| Low Performer | Below 10,000 |

### Business Applications

- Product performance monitoring.
- Product portfolio optimisation.
- Sales strategy development.
- Product demand evaluation.
- Promotional planning.

## 13. Business Recommendations

Based on the analytical framework, the following actions can be considered after reviewing the query results:

- Develop targeted retention strategies for high-value customers.
- Encourage repeat purchases among regular and new customers.
- Investigate the causes of declining product sales.
- Prioritise products with strong revenue contributions.
- Monitor geographical differences in customer demand.
- Evaluate revenue concentration across product categories.
- Establish recurring sales and customer performance reporting.

These are potential business actions supported by the analytical framework, rather than confirmed findings from executed query results.

## 14. Analytical Limitations

- Historical sales analysis does not predict future demand.
- Customer segmentation uses predefined spending and lifespan thresholds.
- Product segmentation uses predefined revenue thresholds.
- Revenue performance does not necessarily represent profitability.
- Customer and product recency depend on the query execution date.
- Previous-year comparisons use the previous available observation.
- Integer division may reduce precision in some calculated averages.
- Customer age calculations may differ from completed years of age.
- The customer reporting view requires alignment with the main customer segmentation rule at the 5,000 spending boundary.

## 15. Future Enhancements

- Interactive Power BI dashboards.
- RFM customer segmentation.
- Customer lifetime value estimation.
- Customer churn analysis.
- Sales forecasting.
- Profitability and margin analysis.
- Automated business performance reporting.
- More comprehensive data quality validation.

## 16. SQL Techniques Demonstrated

- Aggregate functions
- GROUP BY
- ORDER BY
- DISTINCT
- TOP
- UNION ALL
- Common Table Expressions (CTEs)
- Subqueries
- LEFT JOIN
- CASE expressions
- Window functions
- ROW_NUMBER()
- LAG()
- DATETRUNC()
- DATEDIFF()
- SQL reporting views

