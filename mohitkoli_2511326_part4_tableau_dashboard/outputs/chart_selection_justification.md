# Chart Selection Justification

## Overview

The executive dashboard was designed to help retail leadership monitor sales performance, profitability, customer behavior, shipping efficiency, discount impact, and product returns. Each visualization was selected based on the business question it answers and follows good data visualization principles to ensure clarity, accuracy, and usability.

---

# 1. Sales Trend View

### Business Question

How are monthly sales changing over time?

### Chart Type

**Line Chart**

### Why This Chart?

A line chart is the most suitable choice for displaying trends over time. It clearly shows increases, decreases, and seasonal patterns in monthly sales.

### Fields Used

* **Columns:** Order Date (Month/Year)
* **Rows:** Sales
* **Filter:** Date, Region
* **Tooltip:** Sales value

### Design Principles Applied

* Time displayed in chronological order.
* Clear title and axis labels.
* Minimal visual clutter.
* Consistent color for the sales trend.

### Mistake Avoided

A bar chart was avoided because it is less effective for showing continuous trends over time.

---

# 2. Regional Performance View

### Business Question

Which regions contribute the most sales and profit?

### Chart Type

**Filled Map** (or **Horizontal Bar Chart**)

### Why This Chart?

A filled map highlights geographic performance, while a horizontal bar chart makes regional comparisons easy when mapping is not appropriate.

### Fields Used

* **Dimension:** Region or State
* **Measure:** Sales, Profit
* **Color:** Profit
* **Filter:** Category, Customer Segment

### Design Principles Applied

* Regions sorted logically.
* Consistent color scale.
* Clear legends and labels.

### Mistake Avoided

Avoided using a pie chart because comparing multiple geographic regions is difficult with pie slices.

---

# 3. Category Profitability View

### Business Question

Which product categories and sub-categories generate the highest profit?

### Chart Type

**Horizontal Bar Chart**

### Why This Chart?

A horizontal bar chart allows easy comparison of profitability across multiple categories and supports ranking from highest to lowest.

### Fields Used

* **Rows:** Category/Sub-Category
* **Columns:** Profit
* **Color:** Category
* **Label:** Profit

### Design Principles Applied

* Bars sorted by profit.
* Clear labels.
* Consistent category colors.

### Mistake Avoided

Treemaps were avoided because exact value comparisons are more difficult than with bars.

---

# 4. Customer Segment View

### Business Question

How do different customer segments contribute to sales?

### Chart Type

**Stacked Bar Chart**

### Why This Chart?

A stacked bar chart compares total sales across customer segments while also showing the contribution of different categories or regions.

### Fields Used

* **Columns:** Customer Segment
* **Rows:** Sales
* **Color:** Category

### Design Principles Applied

* Consistent color usage.
* Clear segment labels.
* Easy comparison between segments.

### Mistake Avoided

Avoided multiple pie charts because they make comparisons difficult.

---

# 5. Shipping Performance View

### Business Question

Which shipping modes experience longer delivery times?

### Chart Type

**Bar Chart**

### Why This Chart?

A bar chart clearly compares shipping performance across different shipping modes and delivery delay groups.

### Fields Used

* **Rows:** Ship Mode
* **Columns:** Delivery Days or Number of Orders
* **Color:** Shipping Delay Bucket

### Design Principles Applied

* Sorted bars.
* Meaningful color coding for delay categories.
* Simple layout.

### Mistake Avoided

Avoided unnecessary 3D charts, which can distort comparisons.

---

# 6. Discount vs Profit View

### Business Question

How does discount affect profit?

### Chart Type

**Scatter Plot**

### Why This Chart?

A scatter plot is the best choice for exploring the relationship between two numerical variables and identifying patterns or outliers.

### Fields Used

* **Columns:** Discount
* **Rows:** Profit
* **Color:** Category
* **Size:** Sales (optional)

### Design Principles Applied

* Clear axis labels.
* Consistent point colors.
* Appropriate scaling.

### Mistake Avoided

Avoided line charts because discount values are not sequential over time.

---

# 7. Return Analysis View

### Business Question

Which categories, customer segments, or regions have the highest return rates?

### Chart Type

**Bar Chart**

### Why This Chart?

A bar chart provides a clear comparison of return rates across categories, regions, or customer segments.

### Fields Used

* **Rows:** Category, Region, or Customer Segment
* **Columns:** Return Rate
* **Color:** Return Status

### Design Principles Applied

* Descending sort order.
* Clear labels.
* Consistent formatting.

### Mistake Avoided

Avoided pie charts because they make it difficult to compare return rates across many groups.

---

# Dashboard Design Principles

The executive dashboard follows several visualization best practices:

* Appropriate chart types selected for each business question.
* Logical layout with KPI cards at the top and detailed charts below.
* Consistent color palette throughout the dashboard.
* Clear titles, labels, and legends.
* Interactive filters for Region, Category, Customer Segment, Date, and Ship Mode.
* Dashboard actions allow users to explore data dynamically.
* Charts are sorted to improve readability.
* Default axis scales are maintained to avoid misleading comparisons.
* Minimal clutter ensures focus remains on business insights.

---

