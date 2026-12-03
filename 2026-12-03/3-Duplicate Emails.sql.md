# SQL Practice” Task 03

- **Date:**  2026-12-03
- **Question Name:** Duplicate Emails
- **Link:** https://leetcode.com/problems/duplicate-emails/
- **Difficulty:** Easy

# Intuition


## Solution

```sql
WITH CTE AS(
    SELECT id,email,DENSE_rank() OVER(ORDER BY email) AS "rnk"
FROM Person)
Select DISTINCT email
FROM CTE
WHERE rnk =1
```
