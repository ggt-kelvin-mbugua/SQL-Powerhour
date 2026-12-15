# SQL Practice” Task 02

- **Date:**  2026-12-15
- **Question Name:** Find Customer Referee
- **Link:** https://leetcode.com/problems/find-customer-referee/description/
- **Difficulty:** Easy

# Intuition


## Solution

```sql
SELECT name
FROM Customer
WHERE referee_id <> 2
OR referee_id IS NULL

```
