# SQL Practice” Task 01

- **Date:**  2026-12-17
- **Question Name:**  Last Person to Fit in the Bus
- **Link:** https://leetcode.com/problems/last-person-to-fit-in-the-bus/
- **Difficulty:** Easy

# Intuition


## Solution

```sql
select person_name 
from (
  select *, sum(weight) over(order by turn) as total_weight
  from Queue
) q
where total_weight <= 1000
order by total_weight desc
limit 1
```
