🍕 Pizza Sales Data Analysis Using SQL

📌 Project Overview

This project analyzes a pizza sales dataset using SQL to extract useful business insights.

The analysis includes total orders, total revenue, highest-priced pizza, most popular pizza size, top-selling pizza types, category-wise sales, hourly order distribution, cumulative revenue, and advanced ranking using window functions.

This project helped me improve my SQL, database querying, data analysis, and problem-solving skills.

---

🎯 Project Objectives

- Analyze pizza sales data using SQL
- Calculate total orders and total revenue
- Identify the most popular pizza sizes and pizza types
- Analyze sales performance by category
- Determine peak ordering hours
- Calculate average pizzas ordered per day
- Analyze cumulative revenue over time
- Rank the top revenue-generating pizzas in each category

---

🛠️ Tools and Technologies

- MySQL
- MySQL Workbench
- SQL
- GitHub

---

🗂️ Dataset Tables

The project contains four main tables:

1. Orders

Stores information about each order.

Column| Description
order_id| Unique order ID
order_date| Date of the order
order_time| Time of the order

2. Order Details

Stores information about pizzas included in each order.

Column| Description
order_details_id| Unique order detail ID
order_id| Order ID
pizza_id| Pizza ID
quantity| Number of pizzas ordered

3. Pizzas

Stores pizza size and price information.

Column| Description
pizza_id| Unique pizza ID
pizza_type_id| Pizza type ID
size| Pizza size
price| Pizza price

4. Pizza Types

Stores pizza names, categories, and ingredients.

Column| Description
pizza_type_id| Unique pizza type ID
name| Pizza name
category| Pizza category
ingredients| Pizza ingredients

---

🔗 Database Relationships

- "orders.order_id" → "order_details.order_id"
- "order_details.pizza_id" → "pizzas.pizza_id"
- "pizzas.pizza_type_id" → "pizza_types.pizza_type_id"

---

📊 Business Questions

Basic Analysis

1. Retrieve the total number of orders placed.
2. Calculate the total revenue generated from pizza sales.
3. Identify the highest-priced pizza.
4. Identify the most commonly ordered pizza size.
5. List the top five most ordered pizza types with their quantities.

Intermediate Analysis

1. Find the total quantity ordered for each pizza category.
2. Determine the distribution of orders by hour of the day.
3. Find the category-wise distribution of pizzas.
4. Calculate the average number of pizzas ordered per day.
5. Determine the top three pizza types based on revenue.

Advanced Analysis

1. Calculate the percentage contribution of each pizza type to total revenue.
2. Analyze cumulative revenue generated over time.
3. Determine the top three revenue-generating pizza types within each category.

---

💻 Sample SQL Queries

Total Number of Orders

SELECT COUNT(order_id) AS total_orders
FROM orders;

Total Revenue

SELECT
    ROUND(SUM(od.quantity * p.price), 2) AS total_revenue
FROM order_details od
JOIN pizzas p
    ON od.pizza_id = p.pizza_id;

Most Common Pizza Size

SELECT
    p.size,
    SUM(od.quantity) AS total_quantity
FROM order_details od
JOIN pizzas p
    ON od.pizza_id = p.pizza_id
GROUP BY p.size
ORDER BY total_quantity DESC
LIMIT 1;

Top Five Most Ordered Pizza Types

SELECT
    pt.name AS pizza_name,
    SUM(od.quantity) AS total_quantity
FROM order_details od
JOIN pizzas p
    ON od.pizza_id = p.pizza_id
JOIN pizza_types pt
    ON p.pizza_type_id = pt.pizza_type_id
GROUP BY pt.name
ORDER BY total_quantity DESC
LIMIT 5;

Cumulative Revenue Over Time

SELECT
    order_date,
    daily_revenue,
    SUM(daily_revenue) OVER (
        ORDER BY order_date
    ) AS cumulative_revenue
FROM (
    SELECT
        o.order_date,
        ROUND(SUM(od.quantity * p.price), 2) AS daily_revenue
    FROM orders o
    JOIN order_details od
        ON o.order_id = od.order_id
    JOIN pizzas p
        ON od.pizza_id = p.pizza_id
    GROUP BY o.order_date
) AS daily_sales
ORDER BY order_date;

---

🔍 SQL Concepts Used

- SELECT statements
- INNER JOIN
- GROUP BY
- ORDER BY
- Aggregate functions
- SUM()
- COUNT()
- AVG()
- ROUND()
- Subqueries
- Window functions
- DENSE_RANK()
- PARTITION BY
- LIMIT

---

📈 Key Insights

- Large pizzas were among the most frequently ordered sizes.
- Some pizza categories generated higher sales than others.
- Customer orders were concentrated during peak lunch and evening hours.
- A small number of pizza types contributed significantly to total revenue.
- Cumulative revenue increased steadily over time.
- Window functions helped identify the top-performing pizzas within each category.

---

📁 Project Structure

Pizza-Sales-SQL-Analysis/
│
├── dataset/
│   ├── orders.csv
│   ├── order_details.csv
│   ├── pizzas.csv
│   └── pizza_types.csv
│
├── sql/
│   ├── database_setup.sql
│   └── pizza_sales_analysis.sql
│
├── screenshots/
│   └── query_outputs.png
│
├── presentation/
│   └── Pizza_Sales_Data_Analysis_SQL_Presentation.pptx
│
└── README.md

---

▶️ How to Run the Project

1. Install MySQL and MySQL Workbench.
2. Create a new database.

CREATE DATABASE pizza_sales;

3. Select the database.

USE pizza_sales;

4. Create the required tables.
5. Import the CSV files into MySQL.
6. Open the SQL analysis file.
7. Execute the queries one by one.
8. Review and analyze the output.

---

✅ Conclusion

This project demonstrates how SQL can be used to analyze sales data and generate valuable business insights.

It strengthened my understanding of joins, aggregate functions, subqueries, grouping, sorting, and window functions.

---

👨‍💻 Author

Abhishek Patel

B.Tech in Information Science and Engineering

- GitHub: [Add your GitHub profile link]
- LinkedIn: [Add your LinkedIn profile link]

---

⭐ Support

If you find this project useful, please give the repository a star.
