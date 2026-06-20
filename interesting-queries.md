# Interesting Queries

A selection of queries from the [LeetCode SQL 50](https://leetcode.com/studyplan/top-sql-50/) challenge that I found particularly interesting — either because they introduced a new pattern, had a non-obvious approach, or taught me something I hadn't seen before.

---

## Index

| Problem | Topic |
|---|---|
| [197. Rising Temperature](#197-rising-temperature) | Self Join |
| [1661. Average Time of Process per Machine](#1661-average-time-of-process-per-machine) | Self Join |
| [1280. Students and Examinations](#1280-students-and-examinations) | CROSS JOIN + LEFT JOIN |
| [1934. Confirmation Rate](#1934-confirmation-rate) | AVG of Binary |
| [1251. Average Selling Price](#1251-average-selling-price) | JOIN with BETWEEN |
| [1633. Percentage of Users Attended a Contest](#1633-percentage-of-users-attended-a-contest) | Scalar Subquery |
| [1193. Monthly Transactions I](#1193-monthly-transactions-i) | Conditional Aggregation |
| [550. Game Play Analysis IV](#550-game-play-analysis-iv) | Tuple IN |
| [1789. Primary Department for Each Employee](#1789-primary-department-for-each-employee) | UNION for split logic |
| [180. Consecutive Numbers](#180-consecutive-numbers) | LAG + LEAD |
| [1164. Product Price at a Given Date](#1164-product-price-at-a-given-date) | ROW_NUMBER for latest record |
| [1321. Restaurant Growth](#1321-restaurant-growth) | Nested Aggregation + Window |
| [1667. Fix Names in a Table](#1667-fix-names-in-a-table) | String manipulation |
| [1527. Patients With a Condition](#1527-patients-with-a-condition) | LIKE with multi-value field |
| [196. Delete Duplicate Emails](#196-delete-duplicate-emails) | DELETE with Self Join |
| [1484. Group Sold Products By The Date](#1484-group-sold-products-by-the-date) | GROUP_CONCAT |
| [1517. Find Users With Valid E-Mails](#1517-find-users-with-valid-e-mails) | REGEXP_LIKE |
| [185. Department Top Three Salaries](#185-department-top-three-salaries) | DENSE_RANK |

---

### 197. Rising Temperature

Find the IDs of days where the temperature was higher than the previous day.

```sql
SELECT w1.id
  FROM Weather w1
  JOIN Weather w2
    ON w2.recordDate = w1.recordDate - INTERVAL 1 DAY
 WHERE w1.temperature > w2.temperature
```

**Explanation:** This is a Self Join — we join the Weather table with itself, pairing each row (w1) with the row from the previous day (w2) via `recordDate - INTERVAL 1 DAY`. The WHERE then keeps only days where today's temperature exceeded yesterday's. Days with no previous record simply find no match and disappear from the result. `INTERVAL 1 DAY` is MySQL syntax — in PostgreSQL it would be `INTERVAL '1 day'`.

---

### 1661. Average Time of Process per Machine

Calculate the average processing time per machine, given a table with one row per process start and one row per process end.

```sql
SELECT a.machine_id,
       ROUND(AVG(b.timestamp - a.timestamp), 3) AS processing_time
  FROM Activity a
  JOIN Activity b
    ON a.machine_id    = b.machine_id
   AND a.process_id    = b.process_id
   AND a.activity_type = 'start'
   AND b.activity_type = 'end'
 GROUP BY a.machine_id
```

**Explanation:** Another Self Join — we pair each 'start' row (a) with its corresponding 'end' row (b) for the same machine and process. Subtracting the timestamps gives the duration of each individual process. AVG then computes the average across all processes for that machine. A common mistake is writing a separate CTE per machine and merging with UNION — the logic works but the code is hardcoded and breaks when new machines appear. Whenever you find yourself copying the same block and changing only one value, that's a sign a GROUP BY is missing.

---

### 1280. Students and Examinations

List how many times each student attended each exam, including zero when they never showed up.

```sql
SELECT s.student_id,
       s.student_name,
       sub.subject_name,
       COUNT(e.student_id) AS attended_exams
  FROM Students s
 CROSS JOIN Subjects sub
  LEFT JOIN Examinations e
    ON s.student_id    = e.student_id
   AND sub.subject_name = e.subject_name
 GROUP BY s.student_id, s.student_name, sub.subject_name
 ORDER BY s.student_id, sub.subject_name
```

**Explanation:** The problem requires showing every student-subject combination, including zeros. The CROSS JOIN between Students and Subjects generates the full grid of all possible pairs. The LEFT JOIN on Examinations fills in real attendance records — where none exists, the columns are NULL. COUNT(e.student_id) counts only non-null values, returning 0 for combinations where the student never appeared. Whenever a problem says "show all possible combinations, even the empty ones," CROSS JOIN + LEFT JOIN is the pattern to reach for.

---

### 1934. Confirmation Rate

Calculate the confirmation rate per user: confirmed messages divided by total messages sent. Users with no messages should return 0.00.

```sql
SELECT s.user_id,
       ROUND(AVG(IF(c.action = 'confirmed', 1, 0)), 2) AS confirmation_rate
  FROM Signups s
  LEFT JOIN Confirmations c ON s.user_id = c.user_id
 GROUP BY s.user_id
```

**Explanation:** The LEFT JOIN keeps users who never sent a confirmation message (with NULL action). The key insight is converting the condition into a binary: IF turns each row into 1 (confirmed) or 0 (timeout or NULL). The average of 1s and 0s equals the proportion of confirmed messages — no SUM/COUNT division needed, and division-by-zero is automatically avoided. This AVG-of-binary pattern comes up any time you need a percentage from a conditional column.

---

### 1251. Average Selling Price

Calculate the weighted average price per product, knowing that prices change over time periods.

```sql
SELECT p.product_id,
       ROUND(IFNULL(SUM(p.price * u.units) / SUM(u.units), 0), 2) AS average_price
  FROM Prices p
  LEFT JOIN UnitsSold u
    ON p.product_id    = u.product_id
   AND u.purchase_date BETWEEN p.start_date AND p.end_date
 GROUP BY p.product_id
```

**Explanation:** Each sale needs to be matched with the price that was valid on that specific day. The BETWEEN in the JOIN condition does exactly this — each sale row is paired with the price row whose date range covers the purchase date. The average price is weighted: SUM(price × units) / SUM(units), so high-volume sales weigh more than low-volume ones. IFNULL handles products with zero sales, where the division would produce NULL.

---

### 1633. Percentage of Users Attended a Contest

Calculate the percentage of all users registered for each contest, ordered by percentage descending.

```sql
SELECT r.contest_id,
       ROUND((COUNT(r.user_id) * 100 / (SELECT COUNT(user_id) FROM Users)), 2) AS percentage
  FROM Users u
  JOIN Register r ON u.user_id = r.user_id
 GROUP BY r.contest_id
 ORDER BY 2 DESC, r.contest_id
```

**Explanation:** The total number of users is a fixed number used as the denominator in every row — a scalar subquery in the division computes it once and reuses it across all groups. This is cleaner than a JOIN or CTE when the denominator doesn't change per row. `ORDER BY 2` is a shorthand for ordering by the second column in the SELECT, avoiding the need to repeat the full expression.

---

### 1193. Monthly Transactions I

For each month and country, report total transactions, approved transactions, total amount, and approved amount.

```sql
SELECT DATE_FORMAT(trans_date, '%Y-%m') AS month,
       country,
       COUNT(id)                                                    AS trans_count,
       COUNT(CASE WHEN state = 'approved' THEN 1 ELSE NULL END)    AS approved_count,
       SUM(amount)                                                  AS trans_total_amount,
       SUM(CASE WHEN state = 'approved' THEN amount ELSE 0 END)    AS approved_total_amount
  FROM Transactions
 GROUP BY 1, 2
```

**Explanation:** DATE_FORMAT with `%Y-%m` groups all transactions from the same month regardless of the day. The conditional aggregations use two different CASE patterns: for COUNT, `ELSE NULL` makes non-approved rows invisible to the count (COUNT ignores NULLs); for SUM, `ELSE 0` makes non-approved rows contribute zero. These two patterns — ELSE NULL for conditional COUNT, ELSE 0 for conditional SUM — are the standard building blocks for any summary report that needs both totals and conditional subtotals.

---

### 550. Game Play Analysis IV

Calculate the fraction of players who logged in on the day immediately after their first login.

```sql
SELECT ROUND(
         COUNT(player_id) / (SELECT COUNT(DISTINCT player_id) FROM Activity),
         2
       ) AS fraction
  FROM Activity
 WHERE (player_id, event_date) IN (
         SELECT player_id, MIN(event_date) + INTERVAL 1 DAY
           FROM Activity
          GROUP BY player_id
       )
```

**Explanation:** The subquery computes first_login + 1 day for each player. The tuple IN — checking both (player_id, event_date) together — finds only players who have an actual record on that next day. The denominator is a scalar subquery for the total number of distinct players — and it's independent from the WHERE filter, so it always counts everyone, not just the returning players.

---

### 1789. Primary Department for Each Employee

Return each employee's primary department. If an employee belongs to only one department, that one is primary regardless of the flag.

```sql
SELECT employee_id, department_id
  FROM Employee
 GROUP BY employee_id
HAVING COUNT(DISTINCT department_id) = 1
UNION
SELECT employee_id, department_id
  FROM Employee
 WHERE primary_flag = 'Y'
 ORDER BY employee_id
```

**Explanation:** The problem has two mutually exclusive cases with different logic — UNION is the natural tool. The first SELECT handles employees in exactly one department (the count check guarantees that department is unambiguous). The second handles employees in multiple departments by filtering on the flag. UNION (without ALL) deduplicates automatically, so an employee with one department AND flag 'Y' won't appear twice. When a problem has two distinct business cases, separate SELECTs with UNION are often cleaner than trying to cover everything in one CASE expression.

---

### 180. Consecutive Numbers

Find all numbers that appear at least three times consecutively.

```sql
WITH Seq AS (
    SELECT id,
           num,
           LEAD(num) OVER (ORDER BY id) AS next_num,
           LAG(num)  OVER (ORDER BY id) AS prev_num
      FROM Logs
)
SELECT DISTINCT num AS ConsecutiveNums
  FROM Seq
 WHERE num = next_num
   AND num = prev_num
```

**Explanation:** LAG and LEAD pull in the values from the previous and next rows into the current row. A number is at the center of a run of three when its value equals both its neighbor above and below. Capturing it at the middle row makes the logic clean: `prev = num = next`. DISTINCT handles the case where a number runs for more than three consecutive rows. This is more readable than the alternative approach of a triple Self Join on consecutive IDs.

---

### 1164. Product Price at a Given Date

Return the price of each product as of 2019-08-16. Products with no price history before that date default to 10.

```sql
WITH rn AS (
    SELECT product_id,
           ROW_NUMBER() OVER (PARTITION BY product_id ORDER BY change_date DESC) AS rn,
           new_price AS price
      FROM Products
     WHERE change_date <= '2019-08-16'
)
SELECT product_id, price
  FROM rn
 WHERE rn = 1
UNION
SELECT product_id, 10 AS price
  FROM Products
 WHERE product_id NOT IN (
         SELECT product_id FROM Products WHERE change_date <= '2019-08-16'
       )
```

**Explanation:** Two cases handled with UNION: products with at least one price change before the date, and products with none. For the first case, ROW_NUMBER ordered by change_date DESC labels the most recent change as rn = 1 — filtering for that row gives the current price. `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY date DESC)` + `WHERE rn = 1` is the standard pattern for "most recent record per group." Using MAX(date) and then joining back to find the price would also work but requires an extra step.

---

### 1321. Restaurant Growth

For each day, calculate the 7-day moving total and average of revenue. Only show days with a full 7-day window.

```sql
SELECT visited_on,
       ROUND(SUM(SUM(amount)) OVER (ORDER BY visited_on
             ROWS BETWEEN 6 PRECEDING AND CURRENT ROW), 2) AS amount,
       ROUND(AVG(SUM(amount)) OVER (ORDER BY visited_on
             ROWS BETWEEN 6 PRECEDING AND CURRENT ROW), 2) AS average_amount
  FROM Customer
 GROUP BY visited_on
 LIMIT 10000 OFFSET 6
```

**Explanation:** There are two layers of aggregation. The inner SUM(amount) collapses multiple customers from the same day into a single daily total via GROUP BY. The outer SUM(SUM(...)) and AVG(SUM(...)) are window functions that operate over those daily totals — not raw rows — using a 7-row frame (current row + 6 preceding). OFFSET 6 skips the first 6 days that don't yet have a full window, which is cleaner than computing a dynamic date filter.

---

### 1667. Fix Names in a Table

Correct name formatting: only the first character uppercase, the rest lowercase.

```sql
SELECT user_id,
       CONCAT(UPPER(SUBSTRING(name, 1, 1)),
              LOWER(SUBSTRING(name, 2))) AS name
  FROM Users
 ORDER BY user_id ASC
```

**Explanation:** We split the name into two parts using SUBSTRING: the first character (position 1, length 1) and everything from position 2 onward. UPPER and LOWER are applied to each part independently, then CONCAT joins them back. This "head + tail" split is the standard MySQL approach for title-casing a string, and it shows up in any problem involving partial string transformation.

---

### 1527. Patients With a Condition

Find patients who have Type I Diabetes — codes starting with `DIAB1`, which may appear at the start of the conditions field or after a space.

```sql
SELECT *
  FROM Patients
 WHERE conditions LIKE 'DIAB1%'
    OR conditions LIKE '% DIAB1%'
```

**Explanation:** The conditions field stores multiple codes separated by spaces. A single `LIKE '%DIAB1%'` would also match codes like 'NOTDIAB1', so we need to anchor the pattern: either at the start of the string, or immediately after a space. Two LIKE conditions cover both placements cleanly. The alternative using REGEXP (`'^DIAB1| DIAB1'`) expresses both cases in one pattern but requires knowing the regex syntax.

---

### 196. Delete Duplicate Emails

Delete duplicate emails from the Person table, keeping only the row with the lowest ID.

```sql
DELETE p1
  FROM Person p1
  JOIN Person p2 ON p1.email = p2.email
 WHERE p1.id > p2.id
```

**Explanation:** The Self Join pairs every row with every other row that shares the same email. The WHERE condition isolates the pair where p1 has the higher ID — meaning p1 is the one to delete. `DELETE p1` in MySQL specifies which side of the join gets deleted. The best way to build this query is to write the equivalent SELECT first to see exactly which rows are matched, then replace SELECT with DELETE p1.

---

### 1484. Group Sold Products By The Date

For each sale date, count distinct products sold and list their names alphabetically, separated by a comma.

```sql
WITH sell_day AS (
    SELECT sell_date,
           COUNT(DISTINCT product) AS num_sold,
           GROUP_CONCAT(DISTINCT product ORDER BY product ASC SEPARATOR ',') AS products
      FROM Activities
     GROUP BY sell_date
)
SELECT sell_date, num_sold, products
  FROM sell_day
 ORDER BY sell_date
```

**Explanation:** GROUP_CONCAT is MySQL's aggregate function for combining string values into a delimited list. DISTINCT inside it deduplicates products sold multiple times on the same day. ORDER BY inside GROUP_CONCAT controls the order of items in the output list — independently from the outer ORDER BY. The equivalent in PostgreSQL or SQL Server would be STRING_AGG.

---

### 1517. Find Users With Valid E-Mails

Find users whose email address follows a specific format: starts with a letter, followed by allowed characters, ending exactly with `@leetcode.com`.

```sql
SELECT *
  FROM Users
 WHERE REGEXP_LIKE(mail, '^[A-Za-z]+[A-Za-z0-9_.-]*@leetcode[.]com$', 'c')
```

**Explanation:** The regex anchors both ends: `^[A-Za-z]+` requires the prefix to start with at least one letter, `[A-Za-z0-9_.-]*` allows letters, digits, underscores, dots, and hyphens after that, then `@leetcode` is a literal, `[.]` matches a literal dot (inside brackets, a dot loses its wildcard meaning), and `com$` anchors the end. The `'c'` flag makes the match case-sensitive, so `@LEETCODE.COM` would fail. `[.]` is preferred over `\\.` because it avoids the double-escaping that SQL requires for backslashes.

---

### 185. Department Top Three Salaries

Find employees with the top 3 distinct salaries in each department.

```sql
WITH rnk AS (
    SELECT d.name AS Department,
           e.name AS Employee,
           e.salary,
           DENSE_RANK() OVER (PARTITION BY d.name ORDER BY e.salary DESC) AS rnk
      FROM Employee e
      JOIN Department d ON e.departmentId = d.id
)
SELECT Department, Employee, salary
  FROM rnk
 WHERE rnk <= 3
```

**Explanation:** DENSE_RANK partitioned by department and ordered by salary descending assigns each employee a rank within their department. Filtering WHERE rnk <= 3 keeps the top three salary levels per department. DENSE_RANK is essential here — RANK would skip numbers after ties (1, 2, 2, 4), potentially excluding the third-highest salary if two employees are tied at rank 2. DENSE_RANK never skips (1, 2, 2, 3), so the third distinct salary always gets rank 3. `DENSE_RANK() OVER (PARTITION BY group ORDER BY value DESC)` + `WHERE rnk <= N` is the standard pattern for top-N per group problems.
