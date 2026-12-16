# SQL Practice” Task 02

- **Date:**  2026-12-16
- **Question Name:** Customers Who Bought All Products
- **Link:** https://leetcode.com/problems/actors-and-directors-who-cooperated-at-least-three-times/
- **Difficulty:** Easy

# Intuition


## Solution

```sql
select actor_id,director_id
from ActorDirector 
group by actor_id,director_id
Having count(timestamp)>=3;

```
