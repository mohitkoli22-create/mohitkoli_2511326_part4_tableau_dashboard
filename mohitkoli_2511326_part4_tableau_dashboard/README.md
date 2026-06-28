# Tableau Executive Dashboard & Data Storytelling

## Business Problem Summary

This project develops an executive Tableau dashboard for a retail business to help leadership monitor key performance indicators and make informed business decisions. The dashboard brings together sales, profitability, customer segments, regional performance, discount impact, shipping performance, and return analysis into a single interactive view. The objective is to identify business strengths, operational risks, and opportunities for improvement through data visualization.

---

## Dataset Description

The dataset contains retail sales transactions with information related to orders, customers, products, sales, profit, discounts, shipping, and returns. It includes both numerical and categorical fields that support trend analysis, regional comparisons, profitability evaluation, customer segmentation, and operational performance monitoring.

The dataset was reviewed to ensure appropriate data types before building the dashboard.

---

## Tableau Workbook Description

The Tableau packaged workbook (**executive_dashboard.twbx**) contains an interactive executive dashboard with multiple visualizations designed for business decision-making. The workbook includes individual worksheets for sales trends, regional performance, category profitability, customer segments, shipping performance, discount analysis, and return analysis. Interactive filters and dashboard actions allow users to explore business performance across different dimensions.

---

## Calculated Fields Created

The following calculated fields were created in Tableau:

* **Profit Margin** – Calculates profit as a percentage of sales.
* **Cost** – Calculates estimated cost by subtracting profit from sales.
* **Average Order Value** – Calculates the average sales value per order.
* **Return Rate** – Measures the proportion of returned orders.
* **Shipping Delay Bucket** – Groups deliveries into Fast, Normal, and Delayed categories based on delivery time.

These calculated fields improve business analysis by providing additional performance metrics that are not directly available in the original dataset.

---

## Dashboard Components

The executive dashboard includes the following components:

* KPI Cards (Total Sales, Total Profit, Profit Margin)
* Sales Trend View
* Regional Performance View
* Category Profitability View
* Customer Segment View
* Shipping Performance View
* Discount vs Profit View
* Return Analysis View

Each component was selected to answer a specific business question and support executive decision-making.

---

## Filters and Interactions Used

The dashboard includes interactive filters that allow users to explore the data dynamically.

Filters used include:

* Region
* Category
* Customer Segment
* Order Date
* Ship Mode

Dashboard filter actions allow users to select values in one visualization and automatically update the remaining charts, enabling interactive analysis of business performance.

---

## Key Business Insights

The dashboard highlights several important business insights:

* Sales performance changes over time and reveals periods of stronger and weaker demand.
* Regional performance varies, with some regions contributing higher sales and profitability.
* Product categories differ in their contribution to profit.
* Customer segments show different purchasing behaviors and revenue contributions.
* Higher discount levels may reduce overall profitability.
* Shipping performance affects customer experience and operational efficiency.
* Product returns are concentrated in specific categories or customer segments.
* The dashboard identifies both business risks and opportunities that support strategic planning.

---

## Dashboard Story Summary

The dashboard provides leadership with a unified view of business performance by connecting sales, profitability, customer behavior, shipping efficiency, and return analysis. It highlights high-performing business areas while identifying operational challenges that require attention. The dashboard supports data-driven decision-making by enabling users to monitor key performance indicators and explore business performance through interactive filters.

---

## Assumptions and Limitations

### Assumptions

* The dataset accurately represents retail business performance.
* Data types were correctly identified before analysis.
* Calculated fields accurately represent the intended business metrics.
* Dashboard users apply filters appropriately when exploring data.

### Limitations

* The dashboard only reflects information available in the dataset.
* External factors such as market conditions, competitor activity, seasonality, and economic changes are not included.
* Dashboard insights identify trends and patterns but should not be interpreted as proof of cause-and-effect relationships.
* Business decisions should combine dashboard insights with operational expertise and additional analysis.

---

## Screenshots Included

The repository includes the following screenshots:

* **full_dashboard.png** – Complete executive dashboard
* **sales_trend_view.png** – Sales trend visualization
* **regional_performance_view.png** – Regional performance analysis
* **category_profitability_view.png** – Category and sub-category profitability
* **filter_interaction_view.png** – Dashboard filter interaction demonstrating interactivity

---

