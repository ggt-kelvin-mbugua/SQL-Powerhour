# SQL Practice” Task 01

- **Date:**  2026-12-09
- **Question Name:** Big Countries
- **Link:** https://leetcode.com/problems/big-countries/?envType=problem-list-v2&envId=m8baczxh
- **Difficulty:** Easy

# Intuition


## Solution

```sql
SELECT name, population, area
FROM World
WHERE area >= 3000000
OR population >= 25000000;

```
