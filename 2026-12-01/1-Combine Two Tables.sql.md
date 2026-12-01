# SQL Practice” Task 01

- **Date:**  2026-12-01
- **Question Name:** Combine Two Tables
- **Link:** https://leetcode.com/problems/combine-two-tables/isFullScreen=true
- **Difficulty:** Easy

# Intuition


## Solution

```sql
SELECT p.firstName,p.lastName,a.city,a.state
FROM Person p
LEFT JOIN Address a
ON p.personId=a.personId

```
