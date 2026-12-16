# SQL Practice” Task 01

- **Date:**  2026-12-16
- **Question Name:** Customers Who Bought All Products
- **Link:** https://leetcode.com/problems/customers-who-bought-all-products/description/
- **Difficulty:** Medium

# Intuition


## Solution

```sql
SELECT customer_id
FROM customer c
INNER JOIN product p
    ON c.product_key = p.product_key
GROUP BY c.customer_id
HAVING COUNT(DISTINCT c.product_key) = (
    SELECT COUNT(product_key)
    FROM product
);

```
