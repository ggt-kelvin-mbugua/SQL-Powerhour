# SQL Practice” Task 02

- **Date:**  2026-12-03
- **Question Name:** Consecutive Numbers
- **Link:** https://leetcode.com/problems/consecutive-numbers/
- **Difficulty:** Easy

# Intuition


## Solution

```sql
with cte as (
    select num,
    lead(num,1) over() num1,
    lead(num,2) over() num2
    from logs

)

select distinct num ConsecutiveNums from cte where (num=num1) and (num=num2)
```
