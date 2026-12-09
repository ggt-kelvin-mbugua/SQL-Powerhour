# SQL Practice” Task 03

- **Date:**  2026-12-09
- **Question Name:** Find Customer Referee
- **Link:** https://leetcode.com/problems/find-customer-referee/description/?envType=problem-list-v2&envId=m8baczxh
- **Difficulty:** Easy

# Intuition


## Solution

```sql
SELECT name
FROM Customer
WHERE referee_id <>2
OR referee_id IS NULL

```
