# BELRAETHA-LTD-SALES-AND-PROFIT-DATA-ANALYSIS-PROJECT-REPORT-BY-ONDOPINAMO-IYORE-JAMES-

# Belraetha Ltd Sales and Profit Analysis

A data analytics project that uses **SQL** to answer a simple question: **where is the business making money, and where is it losing money?**

**Author:** Ondopinamo Iyore James


## Table of Contents

1. [Project Overview](#project-overview)
2. [Key Results at a Glance](#key-results-at-a-glance)
3. [Business Questions](#business-questions)
4. [About the Data](#about-the-data)
5. [Tools Used](#tools-used)
6. [How to Run This Project](#how-to-run-this-project)
7. [Data Quality Checks](#data-quality-checks)
8. [Analysis and Findings](#analysis-and-findings)
9. [What the Findings Mean](#what-the-findings-mean)
10. [Recommendations](#recommendations)
11. [Limitations](#limitations)
12. [Skills Shown](#skills-shown)

---

## Project Overview

This project studies the sales and profit records of Belraethra Ltd. It looks at:

- which **regions** sell the most
- which **product categories** and **sub-categories** make or lose money
- how different **types of customers** buy
- how **discounts** affect profit on furniture

The goal is to help managers make better decisions using facts from the data.

## Key Results at a Glance

| Measure | Result |
|---|---|
| Total sales | $2,297,201.07 |
| Total profit | $286,397.79 |
| Profit margin | 12.47% (about 12 cents of profit from every $1 sold) |
| Top region by sales | West ($725,457.93) |
| Top category by sales and profit | Technology |
| Weakest category by margin | Furniture (2.49%) |
| Loss-making sub-categories | Tables, Bookcases, Supplies |

**The main lesson:** high sales do not always mean high profit. Furniture sells well but keeps very little of that money as profit.

## Business Questions

1. Which region has the highest sales?
2. What are the total sales and profit for each product category?
3. Which product sub-categories make the most profit?
4. Which categories made more than $10,000 in profit?
5. What is the average sale for each customer segment?
6. Which sales are greater than $1,000?
7. How is the company performing overall?
8. What can the company do to improve?

## About the Data

The project uses one table called **Orders**.

| Group | Columns | What it tells us |
|---|---|---|
| Order and shipping | Row ID, Order ID, Order Date, Ship Date, Ship Mode | When an order was made and how it was sent |
| Customer | Customer ID, Customer Name, Segment | Who bought |
| Location | Country, City, State, Postal Code, Region | Where they are |
| Product | Product ID, Category, Sub-Category, Product Name | What they bought |
| Measures | Sales, Quantity, Discount, Profit | The numbers we analyse |

**Simple meanings of some words used here:**

- **Sales:** money received from selling products.
- **Profit:** money left after costs. A negative profit is a loss.
- **Profit margin:** profit divided by sales, shown as a percentage.
- **Discount:** a price reduction. In the data, 0.2 means 20% off.
- **Segment:** the type of customer (Consumer, Corporate or Home Office).
- **Order line:** one row in the table. One order can have several order lines.

## Tools Used

- **Microsoft SQL Server:** to store and analyse the data
- **Microsoft Excel:** optional, to double-check results

## How to Run This Project

1. Install Microsoft SQL Server and SQL Server Management Studio (SSMS).
2. Create a new database.
3. Import the Orders dataset into a table named `Orders`.
4. Check that the sub-category column is named `Sub_Category`, and the order and product ID columns are named `Order_ID` and `Product_ID`. Rename them if needed.
5. Check that dates are stored as dates, and that Sales, Discount and Profit are stored as numbers.
6. Copy the queries below into a new query window and run them one at a time.

## Data Quality Checks

Run these checks before trusting the results.

**Missing values**

```sql
SELECT COUNT(*) - COUNT(Sales)    AS Missing_Sales,
       COUNT(*) - COUNT(Profit)   AS Missing_Profit,
       COUNT(*) - COUNT(Order_ID) AS Missing_Order_ID,
       COUNT(*) - COUNT(Category) AS Missing_Category
FROM Orders;
```

**Possible duplicate rows** (these could make totals too high)

```sql
SELECT Order_ID, Product_ID, Sales, Quantity, COUNT(*) AS Copies
FROM Orders
GROUP BY Order_ID, Product_ID, Sales, Quantity
HAVING COUNT(*) > 1;
```

**Data types**

```sql
SELECT COLUMN_NAME, DATA_TYPE
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_NAME = 'Orders';
```

**Unusual values**

```sql
SELECT MIN(Sales) AS Min_Sales, MAX(Sales) AS Max_Sales,
       MIN(Profit) AS Min_Profit, MAX(Profit) AS Max_Profit
FROM Orders;
```

## Analysis and Findings

### 1. Preview the data

```sql
SELECT TOP 10 *
FROM Orders;
```

This shows the first 10 rows so we can understand how the table looks.

### 2. Total sales and profit

```sql
SELECT SUM(Sales) AS Total_Sales FROM Orders;
SELECT SUM(Profit) AS Total_Profit FROM Orders;
```

The company sold **$2,297,201.07** and made **$286,397.79** in profit.

### 3. Sales by region

```sql
SELECT Region, SUM(Sales) AS Total_Sales
FROM Orders
GROUP BY Region
ORDER BY Total_Sales DESC;
```

| Region | Sales | Share of total |
|---|---|---|
| West | $725,457.93 | 31.6% |
| East | $678,781.36 | 29.5% |
| Central | $501,239.88 | 21.8% |
| South | $391,721.90 | 17.1% |

The West and East bring in about 61% of all sales.

### 4. Sales and profit by category

```sql
SELECT Category, SUM(Sales) AS Total_Sales, SUM(Profit) AS Total_Profit
FROM Orders
GROUP BY Category
ORDER BY Total_Sales DESC;
```

| Category | Sales | Profit | Profit margin |
|---|---|---|---|
| Technology | $836,154.10 | $145,455.66 | 17.40% |
| Furniture | $741,999.98 | $18,451.25 | 2.49% |
| Office Supplies | $719,046.99 | $122,490.88 | 17.04% |

Furniture is second in sales but last in profit.

### 5. Average sales by customer segment

```sql
SELECT Segment, ROUND(AVG(Sales), 2) AS Average_Sales
FROM Orders
GROUP BY Segment
ORDER BY Average_Sales DESC;
```

| Segment | Average sales per order line |
|---|---|
| Home Office | $240.97 |
| Corporate | $233.82 |
| Consumer | $223.73 |

The three segments spend similar amounts on each order line.

### 6. Sales above $1,000

```sql
SELECT *
FROM Orders
WHERE Sales > 1000
ORDER BY Sales DESC;
```

**468 order lines** are above $1,000. These show the biggest purchases, and the customers and products behind them.

### 7. Profit by sub-category

```sql
SELECT Sub_Category, SUM(Profit) AS Total_Profit
FROM Orders
GROUP BY Sub_Category
ORDER BY Total_Profit DESC;
```

**Top five:** Copiers, Phones, Accessories, Paper and Binders.

**Making losses:**

| Sub-category | Loss |
|---|---|
| Tables | -$17,725.59 |
| Bookcases | -$3,472.56 |
| Supplies | -$1,188.99 |

### 8. How discounts affect Furniture profit

```sql
SELECT Sub_Category, Discount,
       SUM(Sales) AS Total_Sales,
       SUM(Profit) AS Total_Profit
FROM Orders
WHERE Category = 'Furniture'
GROUP BY Sub_Category, Discount
ORDER BY Sub_Category, Discount;
```

- Every Furniture sub-category **loses money at discounts of 30% or more**.
- Those sales add up to $195,150.89 and lose **$54,477.90**.
- Tables already lose a little at a 20% discount (-$303.58).
- Tables sold with **no discount** make $13,276.27 in profit.

### 9. Categories with more than $10,000 profit

```sql
SELECT Category, SUM(Profit) AS Total_Profit
FROM Orders
GROUP BY Category
HAVING SUM(Profit) > 10000
ORDER BY Total_Profit DESC;
```

All three categories pass $10,000: Technology, Office Supplies and Furniture.

## What the Findings Mean

1. **Technology drives the business.** It brings about 51% of total profit. This is a strength, but it also means a drop in Technology demand would hurt.
2. **Furniture is the biggest problem.** Its margin is 2.49%, while the other two categories are about 17%.
3. **Big discounts are strongly linked to Furniture losses.** Without the sales discounted 30% or more, the rest of Furniture earns $72,929.15.
4. **Tables and Bookcases are hit hardest.** Together they lose $21,198.15. Chairs and Furnishings still make a profit overall.
5. **Everyday products matter.** Office Supplies has a strong margin, and Paper and Binders are among the top profit makers.
6. **Sales are strongest in the West and East.** Profit by region was not measured.
7. **Customer segments behave similarly.** Segment alone may not be a good reason for very different sales plans.

## Recommendations

Start by controlling Furniture discounts. Test changes on a small scale first, because smaller discounts may reduce sales.

| What to do | Why | How to measure success |
|---|---|---|
| Limit Furniture discounts to 20%, with approval needed for more | Discounts of 30% or more lose $54,477.90 | Furniture profit margin |
| Test discounts below 20% on Tables, and review price and cost | Tables lose money at every discount level in the data | Tables profit |
| Find out why Supplies loses money | Loss of $1,188.99 | Supplies profit margin |
| Keep Copiers, Phones and Accessories well stocked and visible | Technology gives about 51% of profit | Technology sales and profit |
| Offer Paper and Binders as add-ons | Both are top five for profit | Profit per order |
| Study why South and Central sell less, then trial improvements | They have lower sales shares | Sales and profit by region |
| Offer follow-up or loyalty deals to high-value customers | 468 order lines are above $1,000 | Repeat purchase rate |

## Limitations

- The analysis shows a **link** between high discounts and losses. It does not prove that discounts are the only cause.
- Profit by region was not analysed.
- Changes over time (by month or year) were not analysed.
- Averages are per order line, not per full order.

## Skills Shown

- Writing SQL queries: `SELECT`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, `SUM`, `AVG`, `COUNT`
- Planning data quality checks
- Turning numbers into business insights
- Making practical recommendations
