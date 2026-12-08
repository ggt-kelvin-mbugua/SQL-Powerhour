# SQL Practice” Task 01

- **Date:**  2026-12-08
- **Question Name:** Interviews
- **Link:** https://www.hackerrank.com/challenges/interviews/problem?isFullScreen=true
- **Difficulty:** Hard

# Intuition


## Solution

```sql
WITH Viewstats AS (
    SELECT
        challenge_id,
        SUM(total_views) AS total_views,
        SUM(total_unique_views) AS total_unique_views
    FROM View_Stats
    GROUP BY challenge_id
),
Submissionstats AS (
    SELECT
        challenge_id,
        SUM(total_submissions) AS total_submissions,
        SUM(total_accepted_submissions) AS total_accepted_submissions
    FROM Submission_Stats
    GROUP BY challenge_id
)
SELECT
    c.contest_id,
    c.hacker_id,
    c.name,
    SUM(COALESCE(ss.total_submissions, 0)) AS total_submissions,
    SUM(COALESCE(ss.total_accepted_submissions, 0)) AS total_accepted_submissions,
    SUM(COALESCE(vs.total_views, 0)) AS total_views,
    SUM(COALESCE(vs.total_unique_views, 0)) AS total_unique_views
FROM Contests c
JOIN Colleges co
    ON c.contest_id = co.contest_id
JOIN Challenges ch
    ON co.college_id = ch.college_id
LEFT JOIN ViewStatsCTE vs
    ON ch.challenge_id = vs.challenge_id
LEFT JOIN SubmissionStatsCTE ss
    ON ch.challenge_id = ss.challenge_id
GROUP BY
    c.contest_id,
    c.hacker_id,
    c.name
HAVING
    SUM(COALESCE(ss.total_submissions, 0)) +
    SUM(COALESCE(ss.total_accepted_submissions, 0)) +
    SUM(COALESCE(vs.total_views, 0)) +
    SUM(COALESCE(vs.total_unique_views, 0)) > 0
ORDER BY c.contest_id;

```
