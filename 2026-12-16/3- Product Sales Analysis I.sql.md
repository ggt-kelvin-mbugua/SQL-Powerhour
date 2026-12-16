# SQL Practice” Task 03

- **Date:**  2026-12-16
- **Question Name:**  Product Sales Analysis I
- **Link:** https://leetcode.com/problems/product-sales-analysis-i/description/
- **Difficulty:** Easy

# Intuition


## Solution

```sql
SELECT p.product_name, s.year, s.price
FROM Sales s
JOIN Product p ON s.product_id = p.product_id
```
