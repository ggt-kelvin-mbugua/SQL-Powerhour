# SQL Practice” Task 01

- **Date:**  2026-12-01
- **Question Name:** Rank Scores
- **Link:** https://leetcode.com/problems/rank-scores/description/
- **Difficulty:** Easy

# Intuition


## Solution

```sql
SELECT score,DENSE_RANK()OVER(ORDER BY score DESC ) AS 'rank'
FROM Scores
ORDER BY score DESC
```
