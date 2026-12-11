# Retail Sales Insights with MySQL

**Level:** Beginner  
**Database:** `retail_insights_db`  
**Tools:** MySQL 8.0+ and MySQL Workbench

A hands-on SQL project that walks through the full analyst workflow on a retail dataset: build the database, load and clean the data, explore it, and answer business questions with queries.

> Adapted from a public retail sales SQL project and rewritten for MySQL. Original credit: _Zero Analyst_ (add the link to the original repository here).

---

## What You Will Practice

1. Creating a database and table in MySQL
2. Finding and removing incomplete records
3. Basic exploration (row counts, distinct values)
4. Business questions using filtering, aggregation, window functions and `CASE`

---

## 1. Database Setup

```sql
CREATE DATABASE IF NOT EXISTS retail_insights_db;
USE retail_insights_db;

CREATE TABLE retail_sales (
    transactions_id INT PRIMARY KEY,
    sale_date       DATE,
    sale_time       TIME,
    customer_id     INT,
    gender          VARCHAR(10),
    age             INT,
    category        VARCHAR(35),
    quantity        INT,
    price_per_unit  DECIMAL(10, 2),
    cogs            DECIMAL(10, 2),
    total_sale      DECIMAL(10, 2)
);
```

**Loading the data:** in MySQL Workbench, right-click the `retail_sales` table, choose **Table Data Import Wizard**, and select your CSV file.

> Window functions (`RANK() OVER`) and CTEs (`WITH`) need **MySQL 8.0 or later**.

---

## 2. Exploration and Cleaning

**Basic checks**

```sql
-- Total rows
SELECT COUNT(*) AS total_rows FROM retail_sales;

-- Number of distinct customers
SELECT COUNT(DISTINCT customer_id) AS unique_customers FROM retail_sales;

-- Product categories present
SELECT DISTINCT category FROM retail_sales;
```

**Find rows with missing values**

```sql
SELECT *
FROM retail_sales
WHERE sale_date IS NULL
   OR sale_time IS NULL
   OR customer_id IS NULL
   OR gender IS NULL
   OR age IS NULL
   OR category IS NULL
   OR quantity IS NULL
   OR price_per_unit IS NULL
   OR cogs IS NULL
   OR total_sale IS NULL;
```

**Remove them**

```sql
SET SQL_SAFE_UPDATES = 0;   -- Workbench blocks this DELETE in safe mode

DELETE FROM retail_sales
WHERE sale_date IS NULL
   OR sale_time IS NULL
   OR customer_id IS NULL
   OR gender IS NULL
   OR age IS NULL
   OR category IS NULL
   OR quantity IS NULL
   OR price_per_unit IS NULL
   OR cogs IS NULL
   OR total_sale IS NULL;

SET SQL_SAFE_UPDATES = 1;
```

Tip: run the `SELECT` first and confirm it returns the rows you expect before you delete anything.

---

## 3. Business Questions and Queries

**Q1. Show every sale made on 5 November 2022.**

```sql
SELECT *
FROM retail_sales
WHERE sale_date = '2022-11-05';
```

**Q2. List Clothing transactions in November 2022 where the quantity sold was 4 or more.**

```sql
SELECT *
FROM retail_sales
WHERE category = 'Clothing'
  AND DATE_FORMAT(sale_date, '%Y-%m') = '2022-11'
  AND quantity >= 4;
```

**Q3. Find total sales and number of orders for each category.**

```sql
SELECT category,
       SUM(total_sale) AS net_sales,
       COUNT(*)        AS total_orders
FROM retail_sales
GROUP BY category;
```

**Q4. What is the average age of customers who bought Beauty products?**

```sql
SELECT ROUND(AVG(age), 2) AS avg_age
FROM retail_sales
WHERE category = 'Beauty';
```

**Q5. Find all high-value transactions (total sale above 1000).**

```sql
SELECT *
FROM retail_sales
WHERE total_sale > 1000;
```

**Q6. Count the transactions for each gender within each category.**

```sql
SELECT category,
       gender,
       COUNT(*) AS total_transactions
FROM retail_sales
GROUP BY category, gender
ORDER BY category, gender;
```

**Q7. Calculate the average sale per month, and find the best month of each year.**

```sql
SELECT sale_year, sale_month, avg_sale
FROM (
    SELECT YEAR(sale_date)  AS sale_year,
           MONTH(sale_date) AS sale_month,
           AVG(total_sale)  AS avg_sale,
           RANK() OVER (
               PARTITION BY YEAR(sale_date)
               ORDER BY AVG(total_sale) DESC
           ) AS sales_rank
    FROM retail_sales
    GROUP BY YEAR(sale_date), MONTH(sale_date)
) AS monthly_stats
WHERE sales_rank = 1;
```

**Q8. Who are the top 5 customers by total spending?**

```sql
SELECT customer_id,
       SUM(total_sale) AS total_spent
FROM retail_sales
GROUP BY customer_id
ORDER BY total_spent DESC
LIMIT 5;
```

**Q9. How many unique customers bought from each category?**

```sql
SELECT category,
       COUNT(DISTINCT customer_id) AS unique_customers
FROM retail_sales
GROUP BY category;
```

**Q10. Group orders into shifts (Morning before 12, Afternoon 12 to 17, Evening after 17) and count orders per shift.**

```sql
WITH sales_with_shift AS (
    SELECT *,
           CASE
               WHEN HOUR(sale_time) < 12 THEN 'Morning'
               WHEN HOUR(sale_time) BETWEEN 12 AND 17 THEN 'Afternoon'
               ELSE 'Evening'
           END AS shift
    FROM retail_sales
)
SELECT shift,
       COUNT(*) AS total_orders
FROM sales_with_shift
GROUP BY shift;
```

---

## PostgreSQL to MySQL: What Changed

| Task | PostgreSQL | MySQL (used here) |
|---|---|---|
| Format a date as year-month | `TO_CHAR(sale_date, 'YYYY-MM')` | `DATE_FORMAT(sale_date, '%Y-%m')` |
| Get the year / month / hour | `EXTRACT(YEAR FROM sale_date)` | `YEAR(sale_date)`, `MONTH(...)`, `HOUR(...)` |
| Numeric type for money | `FLOAT` | `DECIMAL(10, 2)` |
| Rank column alias | `rank` | `sales_rank` (`rank` is reserved in MySQL 8) |
| Group by column position | `GROUP BY 1` | Column names used for clarity |

---

## Key Takeaways

- Sales are spread across several categories, with a clear split by gender and age group.
- Some transactions exceed 1000, which marks them as premium purchases.
- Monthly averages show which months perform best in each year.
- Top customers and per-category customer counts show where revenue comes from.
- Grouping orders by shift shows which part of the day is busiest.

---

## How to Run This Project

1. Run the setup script in Section 1 in MySQL Workbench.
2. Import your CSV with the Table Data Import Wizard.
3. Run the cleaning queries in Section 2.
4. Run the analysis queries in Section 3 one at a time and review the results.
5. Modify the queries to ask your own questions about the data.

---

## Author

Add your name, LinkedIn and GitHub links here.
