# Amazon India Sales Dashboard

Student: Sai Bhanu Tejita Manepalli

Tool used: Microsoft Excel

Period: 1 January 2024 to 30 August 2026

## Executive summary

- Total sales: ₹15.58 Cr from 10,000 orders, across all statuses.
- Net sales: ₹14.01 Cr, from completed orders only.
- Total profit: ₹3.32 Cr, already net of cancelled and returned orders.
- Profit margin: 21.3% overall, and 23.7% on completed orders. Lost sales carry no profit, which lowers the overall figure.
- Sales lost: ₹1.56 Cr, or 10.0% of sales value. Cancellations account for ₹0.77 Cr and returns for ₹0.80 Cr.
- Year-to-date sales growth: +8.1%, driven by more orders (+3.2%) and a higher average order value (+4.8%).

Four conclusions stand out. Electronics is the single largest exposure. Lost orders hurt twice, because they remove sales and carry no profit. Seller Flex cancellations are statistically clear but small in value. Halving all losses is a larger prize than any single fix.

## 1. Project overview

Manoj prepares this dashboard for his manager, Ravi, who does not come from a technical background. It is designed to answer four business questions in order: how the business is performing overall, which categories and products drive it, where orders are being lost, and which payment, fulfillment and state channels matter most. Every figure is a formula that traces back to the 10,000 raw orders.

## 2. Dataset

- Rows and columns: 10,000 orders, 13 columns
- Date range: 1 January 2024 to 30 August 2026. The year 2026 covers January to August only.
- Categories: 5 (Electronics & Mobiles, Home & Kitchen, Apparel & Fashion, Beauty & Personal Care, Pantry & Groceries)
- Products: 25
- States: 10
- Payment methods: 5
- Fulfillment routes: 3 (Amazon FBA, Seller Flex, Merchant FBM)
- Order statuses: Delivered, Shipped, Returned, Cancelled

## 3. Data preparation

### 3.1 Data-quality audit

- Missing values: none in any of the 13 columns.
- Duplicate orders: no duplicate Order_ID values and no fully duplicated rows.
- Arithmetic: Total_Sales_INR matches quantity, unit price and discount on all 10,000 rows, within ₹1.
- Profit sanity: no negative profit, and no profit higher than sales.
- Lost-order profit: profit is recorded as zero on all 985 cancelled and returned orders.
- Data types: text for identifiers, dates, categories, payment, fulfillment, status and state. Whole numbers for quantity. Decimals for prices, discount, sales and profit.

### 3.2 Transformations

- Order_Date was stored as text. It was converted to Excel dates with identical values. The original file in the data folder is unchanged.
- Year and Month (the first day of the order month) support the trend analysis.
- Net_Sales_INR equals sales with cancelled and returned orders set to zero.
- Visible is 1 when a row passes the slicer filters, and 0 otherwise. Every dashboard figure counts only rows where Visible is 1.

### 3.3 Treatment of cancelled and returned orders

Total sales and total profit include every order, because the brief asks for totals. Net sales removes cancelled and returned orders, so the revenue lost sits next to the totals. The dataset records zero profit on every cancelled and returned order, so total profit is already net of them. The gap between the overall margin (21.3%) and the margin on completed orders (23.7%) is the effect of those lost sales on the margin.

## 4. KPI definitions

Every figure covers the orders in view, meaning the orders that pass the slicer filters. Each KPI is a formula linked to the Data sheet, so it updates when a slicer is used.

- Total sales: sum of Total_Sales_INR, shown in ₹ crore (one crore is 10 million rupees)
- Total profit: sum of Profit_INR, as recorded
- Total orders: count of orders
- Total units sold: sum of Quantity
- Average order value: total sales divided by total orders
- Profit margin %: total profit divided by total sales
- Net sales: sum of Net_Sales_INR
- Sales lost: total sales minus net sales
- Return rate %: returned orders divided by total orders
- Cancellation rate %: cancelled orders divided by total orders
- Year-to-date change: sales, profit or orders from 1 January to 30 August of the latest year, divided by the same measure for the same calendar dates a year earlier, minus one
- Category concentration (HHI): the sum of each category's squared share of sales, scaled to 10,000

## 5. Dashboard preview

![Amazon India Sales Dashboard](screenshots/dashboard.png)

The full dashboard is on the Executive sheet, which prints on four pages, and the Detail sheet, which prints on six pages. A single-page PDF is in screenshots/dashboard.pdf.

## 6. Key findings

### Finding 1: Electronics is a concentrated bet

Electronics & Mobiles brings in ₹12.36 Cr, or 79.3% of sales. The five Electronics products (Laptop Backpack, Power Bank 20000mAh, 5G Smartphone, Wireless Earbuds and Smartwatch) account for the same 79.3%. Category concentration is high, with an HHI of 6,469. The standard reading treats anything above 2,500 as highly concentrated. Product-level and state-level concentration is much lower, with HHI values of 1,297 and 1,227.

Sensitivity: a 10% fall in Electronics sales would cut total sales by 7.9% and total profit by ₹0.26 Cr, also 7.9%. Electronics margins (21.3%) are close to the company average, so the profit impact follows the sales impact.

What it means: the business depends on one category far more than on any single product or state. A supply or pricing problem there would be felt across the whole company.

### Finding 2: Sales growth in 2026 came from more orders and bigger baskets

On the same calendar dates, 2026 sales reached ₹4.14 Cr against ₹3.83 Cr in 2025, up 8.1%. That growth splits into 3.2% more orders (2,551 against 2,473) and a 4.8% higher average order value (₹16,209 against ₹15,468). The two effects compound to the total: a 3.2% rise in orders and a 4.8% rise in basket size together give the 8.1% growth.

In 2025, the same window fell 1.2% against 2024 (₹3.87 Cr). Orders and average order value each fell about 0.6%. July 2026, at ₹0.64 Cr, was the strongest month in the dataset. Monthly sales are stable, with a coefficient of variation of 0.11, so the data shows no strong seasonal pattern.

What it means: 2026 is the first year-on-year increase in the data, and it came from both volume and basket size. One year is not yet a trend, so the gain should be confirmed over the next few months.

### Finding 3: Losses are large, and they dilute the margin

Cancelled orders account for ₹0.77 Cr and returned orders for ₹0.80 Cr, together ₹1.56 Cr, or 10.0% of sales value. Cancellations are 5.0% of orders and returns are 4.9%.

Lost orders carry no profit. As a result, the overall margin of 21.3% sits below the 23.7% earned on completed orders. If the lost orders had been completed at the completed-order margin, about ₹0.37 Cr more profit would have been earned. That estimate assumes lost orders would have matched completed orders in margin.

What it means: losses cost the business in two ways, through the sales themselves and through the margin they drag down.

### Finding 4: Fulfillment route and payment method show statistically clear differences in losses

Cancellation rates differ by fulfillment route (chi-square test, p = 0.004). Seller Flex cancels 6.3% of its 1,966 orders, Merchant FBM cancels 5.6% and Amazon FBA cancels 4.6%. The sales at stake are small. Seller Flex's excess cancellations against the FBA rate amount to about 35 orders, or ₹0.05 Cr.

Return rates differ by payment method (chi-square test, p = 0.015). Net Banking has a return rate of 6.1%, against 4.9% overall. Its excess returns amount to about 12 orders, or ₹0.02 Cr.

Electronics has the most returns by count, at 164 orders. However, its return rate of 5.4% is not statistically different from the other categories (p = 0.41). Apparel & Fashion has the highest cancellation rate by category, at 5.7%.

What it means: the Seller Flex and Net Banking patterns are real, but each is small in rupees. The bigger financial opportunity lies across all categories, rather than in any one fulfillment route or payment method.

### Finding 5: Three states make up half of sales, and no single state exceeds 19%

Maharashtra (19.0%), Karnataka (15.7%) and Delhi (14.4%) together account for 49.0% of sales. Kerala and Rajasthan each contribute 4.2%. The state-level HHI of 1,227 shows sales spread across states rather than concentrated in one.

What it means: the business is broadly spread across states but leans on the top three. The data cannot show whether demand in the smaller states is limited or simply not yet developed.

## 7. Recommendations

### Recommendation 1: Protect Electronics supply and pricing

Why: Finding 1. Each 10% fall in Electronics sales removes about ₹0.26 Cr of profit.

Action: review stock cover for the five Electronics products every month. Check each planned price change against stock levels before it goes live.

### Recommendation 2: Set a company-wide target to reduce losses, starting with Seller Flex and Apparel

Why: Findings 3 and 4. Halving the ₹1.56 Cr lost would add about ₹0.78 Cr of sales and about ₹0.19 Cr of profit, which is roughly 5.6% of current profit. This is a larger prize than any single fix.

Action: carry out a root-cause review of cancelled orders, beginning with Seller Flex (6.3%, the statistically clearest gap) and Apparel & Fashion (5.7%, the highest cancellation rate by category). Look at stock accuracy and dispatch timing first.

### Recommendation 3: Run a low-cost check on Net Banking returns

Why: Finding 4. Net Banking returns are 6.1%, against 4.9% overall. The rupee value is small, about ₹0.02 Cr, but this is the cheapest check to run.

Action: compare the return reasons for Net Banking with those for other payment methods. If the cause sits in the checkout flow, fix it. If not, close the question.

## 8. How to use the dashboard

### 8.1 Repository structure

    amazon-india-sales-dashboard
        README.md
        data
            Amazon_Sales_Data_India.xlsx
        dashboard
            Amazon_India_Dashboard.xlsx
        screenshots
            dashboard.png
            dashboard.pdf

### 8.2 Workbook sheets

- Executive: the four brief sections on four printed pages. It includes the KPI cards, the monthly trend with a 3-month average, the year-to-date panel, key points, category and product charts, order status and revenue loss, and payment, fulfillment and state charts.
- Detail: the category scorecard, the top 10 products, the order status table with the loss heat map, payment and fulfillment, the state scorecard, and the year-to-date reconciliation.
- Data: the 10,000 orders as an Excel table named SalesData, with the helper columns.
- Calc: every calculation behind the dashboards, including the live ranking blocks.
- Notes: KPI definitions, data checks and the model structure.

### 8.3 Using the filters

1. Open dashboard/Amazon_India_Dashboard.xlsx in Excel. It opens on the Executive sheet.
2. Use the Year and Category slicers at the top of either sheet. Both sheets respond to the same filter.
3. Click a button to filter. Press Ctrl and click to choose several. The status line under the slicers shows whether a filter is active and how many orders it excludes.
4. A blank cell means the selection has no orders for that measure. It does not mean zero.
5. The monthly trend responds to the slicers. A month with no orders in view appears as a gap.
6. The ranked tables and charts re-sort as the selection changes.

## 9. Limitations and next steps

### Limitations

- The dataset has no cost data, so profit cannot be rebuilt from costs and is taken as recorded.
- The chi-square tests show association, not cause. They do not explain why Seller Flex or Net Banking differ.
- The year-to-date comparison covers 1 January to 30 August only, so it does not show a full 2026 year.
- There are no customer identifiers, so repeat purchase and customer lifetime value cannot be analysed.
- The dataset gives no reasons for cancellations or returns, so the recommendations are hypotheses to test.
- The slicers are Excel table slicers, which need Excel 2010 or later. Other spreadsheet applications show the slicer panels as plain boxes and do not filter the figures.

### Next steps

- Add cost data, so that profit can be rebuilt and the margin can be broken down by product.
- Add return and cancellation reason codes, so that Recommendations 2 and 3 can be tested rather than assumed.
- Add customer identifiers, so that retention and repeat purchase can be measured.