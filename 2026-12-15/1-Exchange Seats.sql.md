# SQL Practice” Task 01

- **Date:**  2026-12-15
- **Question Name:** Exchange Seats
- **Link:** https://leetcode.com/problems/exchange-seats/
- **Difficulty:** Medium

# Intuition


## Solution

```sql
select case when id % 2 =1 and id+1 in (select id from Seat) then id+1
            when id % 2 =0 then id-1
            else id
        end as id, student
        from Seat
        order by id;

```
