# 🍕 Domino’s Pizza Sales Analysis – SQL Project

## 📘 Project Overview
**Project Title**: Domino’s Pizza Sales Analysis
**Level**: Beginner to Intermediate
**Database Used**: dominos_db

This project focuses on SQL-based data analysis to explore and understand pizza sales, customer behavior, and order patterns. The goal is to extract meaningful insights that can help optimize menu performance, marketing strategies, and operational efficiency for a pizza store.

---

## 🎯 Objectives
1. Database Setup – Create and populate Domino’s Pizza-related tables for analysis.
2. Data Cleaning – Identify and remove duplicate, null, or inconsistent records.
3. Exploratory Data Analysis (EDA) – Study order frequency, customer habits, and pizza preferences.
4. Business Insights – Answer real-world analytical questions to support data-driven decision-making.

---

## 🧱 Database Structure
The project is built around a relational SQL database designed to track pizza orders, customers, and menu details.  
The schema establishes clear relationships between orders, pizza types, and customer information — enabling efficient querying and business analysis.

### 🗂️ Database Schema Diagram

![Database Schema](./assets/dominos_schema.png)

> *The diagram above visualizes the relationships between the main entities — Orders, Order Details, Pizzas, Pizza Types, and Customers.*

---

### 📋 Tables Overview

| Table Name | Description |
|-------------|--------------|
| **orders** | Contains order-level information such as `order_id`, `custId`, `order_date`, and `order_time`. |
| **order_details** | Stores each item in an order, including `order_detail_id`, `order_id`, `pizza_id`, and `quantity`. |
| **pizzas** | Contains pizza-specific data such as `pizza_id`, `pizza_type_id`, `size`, and `price`. |
| **pizza_types** | Defines each pizza type, including `pizza_type_id`, `name`, and `category`. |
| **customers** | Holds customer information like `custId`, `first_name`, and `last_name`. |

---

### ⚙️ Relationships Summary

- **1 : Many** → `orders` → `order_details`  
- **1 : Many** → `pizza_types` → `pizzas`  
- **1 : Many** → `customers` → `orders`  
- **Many : Many** → `orders` ↔ `pizzas` (via `order_details`)  

---

---

## 🧹 Data Cleaning & Preparation
- Checked for null values and removed incomplete rows.
- Ensured referential integrity between orders and order_details.
- Verified consistent price and size mapping for pizzas.
- Confirmed no duplicate entries across tables.

---

## 📊 Analysis & SQL Queries

### 1. Orders and Volume Analysis
- Total number of orders
- Monthly and weekly order trends
- Repeat vs. new customers
- Average orders per customer

### 2. Revenue Analysis
- Total revenue from pizza sales
- Monthly and cumulative revenue trends
- Revenue share by pizza category and size

### 3. Pizza Performance
- Most expensive pizza
- Top 5 most ordered pizzas
- Most common pizza size
- Top 3 pizzas by revenue

### 4. Customer Insights
- Top 10 customers by total spend
- High-value vs. regular customers
- Repeat customer rate

### 5. Operational Insights
- Orders by hour and weekday (to identify peak demand times)
- Average number of pizzas per order
- Seasonal trends in orders and revenue

---

## 📈 Key Insights
- Order Patterns: Peak ordering occurs during weekends and evenings.
- Customer Loyalty: A significant portion of revenue comes from repeat customers.
- Menu Optimization: Medium-sized pizzas dominate sales volume; premium pizzas contribute the most revenue.
- Revenue Trends: Steady month-over-month growth with noticeable seasonal spikes.
- Business Recommendations: Optimize staffing during peak hours and promote high-margin pizza categories.


---

## 💡 Tech Stack
- Database: MySQL / PostgreSQL
- Tools: SQL Workbench / DBeaver / VS Code
- Concepts Covered:
  - Data Cleaning
  - Joins and Subqueries
  - Aggregation and Grouping
  - Window Functions
  - CTEs
  - Analytical SQL Queries

---

## 🧠 Learning Outcomes
By completing this project, I strengthened my understanding of:
- Writing complex SQL queries for real-world analytics.  
- Performing data cleaning and transformation directly in SQL.  
- Interpreting business KPIs through structured queries.
- Building insightful reports from transactional datasets.

---

## 👤 Author
**Developed by:** Ramavath Devender  
**Role:** Data Analyst / Data Science Enthusiast

If you found this project helpful, feel free to ⭐ star the repository and connect with me:
- 💼 [LinkedIn](https://www.linkedin.com/in/ramavath-devender-19a9b936a)
- 🐙 [GitHub](https://github.com/DevenderRamavath)

---

## 📁 Folder Structure

Dominos-SQL-Analysis/
│
├── database_setup.sql        # Database creation & data insertion script
├── analysis_queries.sql      # SQL queries for analysis
├── README.md                 # Project documentation
└── data/                     # Optional folder for CSVs or backups


