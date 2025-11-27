# Zepto-SQL-Data-Analysis

📊 Zepto SQL Data Analysis Project

This project showcases end-to-end SQL data analysis performed on a sample dataset representing Zepto product inventory.
The goal is to explore data, clean inconsistencies, and generate meaningful business insights using SQL.

This project demonstrates:

Data Cleaning

Data Exploration

Business Insights

Writing Optimized SQL Queries

Use of CASE, GROUP BY, HAVING, DISTINCT, ORDER BY, LIMIT, etc.

🚀 Project Overview

The dataset consists of product-level information from Zepto, including:

Product category

MRP

Discount %

Selling price

Stock availability

Weight in grams

SKU quantity

The aim is to clean the data and perform detailed analysis to answer real-world business questions.

🛠️ Tech Stack

MySQL / PostgreSQL

SQL functionalities used:

GROUP BY, HAVING, ORDER BY

DISTINCT, LIMIT

UPDATE, DELETE

CASE

Aggregate functions (SUM, COUNT, AVG, etc.)

📁 Dataset Structure (Table: zepto)
Column Name	Description
sku_id	Product ID (Primary Key)
category	Type of product
name	Product name
mrp	Maximum Retail Price
discountPercent	Discount applied
availableQuantity	Units available
discountedSellingPrice	Price after discount
weightInGms	Product weight (grams)
outOfStock	Stock availability
quantity	Quantity per SKU
📈 Data Analysis & Business Insights
✅ Q1. Top 10 Best-Value Products (Highest Discount%)

Helps identify products offering the highest savings.

✅ Q2. High-MRP Products That Are Out of Stock

Useful for understanding demand for premium products.

✅ Q3. Estimated Revenue Per Category

Formula: SUM(discountedSellingPrice × availableQuantity)
Shows which category contributes the most revenue.

✅ Q4. Products With MRP > ₹500 & Discount < 10%

Shows premium products where discounts are low.

✅ Q5. Top 5 Categories With Highest Average Discount

Highlights categories offering the best average deals.

✅ Q6. Best Value Based on Price per Gram

Calculated using price/weight — useful for grocery items.

✅ Q7. Classification Into Weight Categories Using CASE

Categories: Low, Medium, Bulk — based on product weight.

✅ Q8. Total Inventory Weight Per Category

Useful for warehouse and logistics planning.
