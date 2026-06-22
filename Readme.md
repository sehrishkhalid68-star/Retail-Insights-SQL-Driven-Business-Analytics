# Retail Insights: SQL-Driven Business Analytics

## Project Overview

This project demonstrates SQL proficiency by extracting business insights from a retail dataset. I analyze sales performance, customer segments, and regional trends using complex joins, subqueries, and window functions. It showcases my ability to manipulate data and solve real-world problems using SQLite and VS Code.

## Project Analysis

### Q1: Which product category generates the highest total sales?

```sql
SELECT p.category, SUM(o.sales) AS total_sales
FROM orders o
JOIN products p ON o.product_id = p.product_id
GROUP BY p.category
ORDER BY total_sales DESC;
```
![Q1 Result](sales_by_category.png)

**Answer:** Technology is the product category which generated the highest sale followed by furniture and office supplies.

### Q2: Which customer segment is the most profitable on average?

```sql
SELECT c.segment, AVG(o.profit) AS avg_profit
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
GROUP BY c.segment
ORDER BY avg_profit DESC;
```

![Q1 Result](avg_profit_by_segment.png)

**Answer:** The segment is Home Office which created the most profit on average.

### Q3: Which region has the highest number of orders?

```sql
SELECT c.region, COUNT(o.row_id) AS total_orders
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
GROUP BY c.region
ORDER BY total_orders DESC;
```

![Q1 Result](orders_by_region.png)

**Answer:** West is the region with highest numbers of orders.

### Q4: Which orders performed above the average sales?

```sql
SELECT order_id, sales
FROM orders
WHERE sales > (SELECT AVG(sales) FROM orders);
```

![Q1 Result](subquery.png)

**Answer:** Order_id CA-2016-152156	performed sales 261.96 above the avg_sale.


### Q5: How do customers rank by total profit?

```sql
SELECT c.customer_name, SUM(o.profit) AS total_profit,
       RANK() OVER (ORDER BY SUM(o.profit) DESC) AS profit_rank
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
GROUP BY c.customer_id
ORDER BY profit_rank;
```

![Q1 Result](window_function.png)

**Answer:** Tamara Chand ranked on 1. Raymond Buch ranked on 2. Sanjit Chand ranked on 3.

 ## Reflection:
 **how is SQL different from doing this analysis in Pandas?**

Honestly, going into this assignment, I thought SQL and Pandas would feel pretty similar, just different syntax for the same thing. But once I started writing JOINs and GROUP BY queries, it felt more like asking the database a direct question rather than manually building up a result step by step like I would in Pandas, with merge() and groupby() chained together in Python. I also ran into a few errors along the way, like duplicate customer IDs breaking my INSERT, which taught me that SQL forces you to think about your data's structure upfront in a way Pandas is more forgiving about. Writing the RANK() window function was a new concept for me, and seeing it work felt rewarding. Overall, SQL felt faster and cleaner for pulling answers straight from a database, while I think Pandas would still win out if I needed deeper custom logic or wanted to visualize the results afterward.

 ## Tools Used
 
 **Database:** SQLite  
 
 **Development Environment:** Visual Studio Code (VS Code)  
 
 **Language:** SQL  
 
 **Version Control:** Git & GitHub
