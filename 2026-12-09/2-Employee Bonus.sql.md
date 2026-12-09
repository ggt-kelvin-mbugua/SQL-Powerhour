# SQL Practice” Task 02

- **Date:**  2026-12-09
- **Question Name:** Employee Bonus
- **Link:** https://leetcode.com/problems/employee-bonus/description/?envType=problem-list-v2&envId=m8baczxh
- **Difficulty:** Easy

# Intuition


## Solution

```sql
SELECT e.name,b.bonus
FROM Employee e
LEFT JOIN Bonus b
ON e.empID=b.empID
WHERE b.bonus < 1000
OR b.bonus IS NULL


```
