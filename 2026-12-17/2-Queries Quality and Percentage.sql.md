# SQL Practice” Task 02

- **Date:**  2026-12-17
- **Question Name:**  Queries Quality and Percentage
- **Link:** https://leetcode.com/problems/queries-quality-and-percentage/description/
- **Difficulty:** Easy

# Intuition


## Solution

```sql
select
query_name,
round(avg(cast(rating as decimal) / position), 2) as quality,
round(sum(case when rating < 3 then 1 else 0 end) * 100 / count(*), 2) as poor_query_percentage
from
queries
group by
query_name
```
