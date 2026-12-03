# SQL Practice” Task 01

- **Date:**  2026-12-03
- **Question Name:** Employees Earning More Than Their Managers
- **Link:** https://leetcode.com/problems/employees-earning-more-than-their-managers/description/
- **Difficulty:** Easy

# Intuition


## Solution

```sql
SELECT d.name AS employee
FROM Employee e
INNER JOIN Employee d
ON e.id=d.managerId
WHERE e.salary<d.salary

```
