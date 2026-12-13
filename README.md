CHAINPULSE: Global E-Commerce 360° Sales & Profitability Dashboard

An interactive Power BI report that turns a flat supply-chain order file into a 360° view of sales, profitability, customers and delivery performance, built as the graduation project of the DEPI Round 5 – Professional Data Analyst track (in collaboration with ITC).

From data to decisions, from insights to impact.

Table of Contents
Business Problem
Report Pages
Data Source
Data Preparation (Power Query)
Data Model
DAX Measures
Calendar Table
Repository Structure
How to Open the Report
Known Limitations
Tools
Team
Business Problem

Management had order-level data but no single, unified view of performance. Sales, shipping, customer and payment information sat in one flat file covering several global markets, which made it hard to answer two core questions:

Are we meeting delivery promises?
Which transactions are eating our profitability, and why?

The report is built to answer these across three lenses: operations, finance and customers.

Report Pages

The report has 5 pages (1920 × 1080), each with a page navigator and its own slicers.

#	Page	Question it answers	Main visuals
1	Home_dashboard	How is the company performing overall?	KPI cards (Total Sales, Total Profit, Profit Margin, Total Orders, Total Customers), Azure Map of sales by state, Top 10 sales regions (pie), Top 10 products (bar), Total Profit by Product Name (line), Sales per year, Orders status, Year slicer
2	Shipping Performance	Do we deliver on time?	Late Orders, Late Delivery Rate %, Completed / Pending / On-hold / Canceled order cards, late orders by Shipping Mode, late-delivery rate by Year (donut), late orders by Order State (line), orders by region, Delivery Status matrix, Order Status slicer
3	Profitability	Where do we make and lose money?	Total Profit, Profit Margin %, Total Discounts, Loss-making Orders, Total Loss Amount, Profit Margin % by Discount Rate, Profit by Department, Profit by Payment Type (donut), monthly profit by year (line), Category Breakdown matrix, Year and Market slicers
4	Customers	Who are our customers and how valuable are they?	Sales by Customer Segment (donut), Customers by Segment, Sales by Year and Segment, Customers by State, Top Customers matrix (sorted by sales), Order Items, Market / Segment / Year slicers
5	Sales Trend	How do sales and margins move over time?	Sales and Profit by Year, Quarterly Sales Seasonality (one line per year), Sales by Order Region, Sales by Market, Orders by Order Status, Net Sales, Profit Margin %, Market / Segment / Department slicers
Data Source
File: sampled_supply_chain_data.xlsx (sheet sampled_supply_chain_data)
Grain: one row per order item (≈ 10,000 order items, ≈ 9,291 orders, ≈ 6,759 customers)
Markets: 5 (Order Region / Market columns)
Period: 2015 – early 2018

Key column groups: order and shipping dates, shipping mode and delivery status, order status, sales / discount / profit values, customer attributes, product and category attributes, order geography (state, city, country, latitude, longitude) and payment type.

Data Preparation (Power Query)

Transformations applied to the fact_table query:

Promoted headers and set explicit data types for all 53 source columns
Standardised text with Trim and Capitalize Each Word on Type, Delivery Status, Category Name and Order Status
Split order date (DateOrders) into a date column (order date) and a time column (order_time)
Removed columns that were unusable or empty: Product Status, Order Zipcode, Product Description

Dimension tables are derived from fact_table by keeping the relevant columns and removing duplicates:

Query	Built from	Deduplicated on
dim_customer	Customer City, Country, Id, Segment, State, Street, Zipcode	Customer Id
dim_products	Category Id / Name, Product Card Id, Product Category Id, Product Name, Product Price	Product Category Id
dim_payment	Type only	distinct values (the value Payment is relabelled to BNPL)
Data Model

A star schema: one central fact table surrounded by dimension tables.

Table	Role	Key
fact_table	Fact: order items, sales, discounts, profit, shipping and status fields	Order Item Id
dim_customer	Dimension: customer attributes and segment	Customer Id
dim_products	Dimension: product and category attributes	Product Card Id / Product Category Id
dim_payment	Dimension: payment type	Type
dim_calendar	Dimension: date attributes (see below)	Date

Relationships are many-to-one with single-direction filtering, from the fact table to each dimension.

DAX Measures
Measure	Table	Definition
total_sales	fact_table	SUM(fact_table[Sales])
Net Sales	fact_table	SUM(fact_table[Order Item Total]) (sales after discount)
Total_Profit	fact_table	SUM(fact_table[Order Profit Per Order])
Profit_Margin_%	fact_table	DIVIDE([Total_Profit], [Net Sales], 0)
total_orders	dim_customer	DISTINCTCOUNT(fact_table[Order Id])
total_orders_items	dim_customer	DISTINCTCOUNT(fact_table[Order Item Id])
Total_Customers	dim_customer	DISTINCTCOUNT(fact_table[Customer Id])
Total_Discounts	dim_customer	SUM(fact_table[Order Item Discount])
Delivered Orders	fact_table	distinct orders where Order Status = "COMPLETE"
completed_orders	fact_table	[total_orders] where Order Status = "Complete"
Canceled Orders	fact_table	[total_orders] where Order Status = "CANCELED"
On Hold Orders	fact_table	[total_orders] where Order Status = "ON_HOLD"
Pending Orders	fact_table	[total_orders] where Order Status = "PENDING"
Suspected Fraud Orders	fact_table	[total_orders] where Order Status = "SUSPECTED_FRAUD"
Late Orders	dim_customer	[total_orders] where Delivery Status = "Late delivery"
Late Delivery Rate %	dim_customer	DIVIDE([Late Orders], [total_orders], 0)
Delivery Rate %	dim_customer	DIVIDE([Delivered Orders], [total_orders])
Average Shipping Days	dim_customer	AVERAGE(fact_table[Days for shipping (real)])
Calendar Table

dim_calendar is a calculated table covering 1 Jan 2015 to 31 Dec 2018:

dax
dim_calendar =
ADDCOLUMNS(
    CALENDAR(DATE(2015,1,1), DATE(2018,12,31)),
    "Year", YEAR([Date]),
    "MonthNo", MONTH([Date]),
    "Month", FORMAT([Date], "MMMM"),
    "Quarter", "Q" & QUARTER([Date]),
    "Day", DAY([Date])
)

Tip: sort Month by MonthNo so months appear in calendar order rather than alphabetically.

Repository Structure
.
├── depi_graduation_project2_updated3.pbix   # Power BI report (data model + 5 pages)
├── README.md
└── images/                                  # report screenshots (add yours here)
How to Open the Report
Install the latest Power BI Desktop (Windows).
Open depi_graduation_project2_updated3.pbix.
The report was built against a local Excel path. If refresh fails, go to Home → Transform data → Data source settings → Change Source and point fact_table to your copy of sampled_supply_chain_data.xlsx.
Click Refresh to reload all tables.
Known Limitations
Sample data: the dataset is a sample (about 10,000 order items), so conclusions describe the sample, not the whole business.
Incomplete tail: the final months of the data are partial, which can show a false drop at the end of trend lines. Exclude them when reading trends.
Uneven market coverage over time: not every market appears in every year, so compare each market against itself over time.
Missing fields: the data has no unit cost and no customer-satisfaction measure.
Personal data in the model: fact_table still contains customer names, email, password and street columns. Remove or mask these before sharing or publishing the report.
Calendar range: dim_calendar is hard-coded to 2015–2018. Dates outside this range will not appear in date visuals.
Tools

Power BI Desktop · Power Query (M) · DAX · Microsoft Excel
