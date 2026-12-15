# SQL Practice” Task 02

- **Date:**  2026-12-15
- **Question Name:** Employee Bonus
- **Link:** https://leetcode.com/problems/employee-bonus/
- **Difficulty:** Easy

# Intuition


## Solution

```sql
Select e.name,b.bonus
FROM employee e
LEFT JOIN bonus b 
ON e.empId=b.empId
WHERE b.bonus < 1000
OR b.bonus IS NULL

```
