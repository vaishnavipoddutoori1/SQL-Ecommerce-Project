# 🛒 SQL E-Commerce Project

## 📌 Overview
This project demonstrates SQL skills by building an E-commerce database system.

## 🧱 Database Structure
- Customers
- Products
- Orders
- Order_Items

## 🔥 Key Features
- Created relational tables using primary and foreign keys
- Performed JOIN operations across multiple tables
- Used aggregation functions (SUM, COUNT)
- Implemented subqueries
- Analyzed top customers based on spending

## 📊 Sample Queries

### 1. Customer Orders
SELECT C.NAME, P.PRODUCT_NAME, OI.QUANTITY, O.ORDER_DATE
FROM CUSTOMERS C
JOIN ORDERS O ON C.CUSTOMER_ID = O.CUSTOMER_ID
JOIN ORDER_ITEMS OI ON O.ORDER_ID = OI.ORDER_ID
JOIN PRODUCTS P ON OI.PRODUCT_ID = P.PRODUCT_ID;

### 2. Top Customer
SELECT *
FROM (
    SELECT C.NAME, SUM(P.PRICE * OI.QUANTITY) AS TOTAL_SPENT
    FROM CUSTOMERS C
    JOIN ORDERS O ON C.CUSTOMER_ID = O.CUSTOMER_ID
    JOIN ORDER_ITEMS OI ON O.ORDER_ID = OI.ORDER_ID
    JOIN PRODUCTS P ON OI.PRODUCT_ID = P.PRODUCT_ID
    GROUP BY C.NAME
    ORDER BY TOTAL_SPENT DESC
)
WHERE ROWNUM = 1;
