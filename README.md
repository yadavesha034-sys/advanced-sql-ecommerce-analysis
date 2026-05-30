# 🛒 Advanced E-commerce Data Analysis using SQL

## Overview
This project demonstrates advanced SQL skills by analyzing an e-commerce dataset. It includes database design, data insertion, and complex queries to extract business insights.

## Objectives
- Analyze customer purchasing behavior
- Identify top customers and repeat buyers
- Evaluate product and category performance
- Track monthly revenue trends

## Tech Stack
- SQL (MySQL)
- GitHub

##  Dataset Tables
- customers
- categories
- products
- orders
- order_details

## SQL Concepts Used
- INNER JOIN, LEFT JOIN
- GROUP BY & HAVING
- Subqueries
- CTE (WITH clause)
- Window Functions (RANK, ROW_NUMBER)
- Aggregate Functions (SUM, COUNT)

## Key Insights
- Identified top customers based on total spending
- Electronics category generates highest revenue
- Repeat customers contribute significantly to sales
- Monthly revenue trends show consistent growth

## How to Run
1. Run `schema.sql`
2. Run `data.sql`
3. Run `advanced_queries.sql`

## 📌 Sample Query
```sql
SELECT c.name, SUM(p.price * od.quantity) AS total_spent
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_details od ON o.order_id = od.order_id
JOIN products p ON od.product_id = p.product_id
GROUP BY c.name;
