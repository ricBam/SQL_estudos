# LeetCode SQL 50 — Solutions

Completed all 50 problems from the [LeetCode SQL 50](https://leetcode.com/studyplan/top-sql-50/) study plan in June 2026. Problems are grouped by the LeetCode SQL 50 sections, each with the solution and an explanation of the reasoning behind it.

---

## Index

| Problem | Section |
|---|---|
| [1757. Recyclable and Low Fat Products](#1757-recyclable-and-low-fat-products) | Select |
| [584. Find Customer Referee](#584-find-customer-referee) | Select |
| [595. Big Countries](#595-big-countries) | Select |
| [1148. Article Views I](#1148-article-views-i) | Select |
| [1683. Invalid Tweets](#1683-invalid-tweets) | Select |
| [1378. Replace Employee ID With The Unique Identifier](#1378-replace-employee-id-with-the-unique-identifier) | Basic Joins |
| [1068. Product Sales Analysis I](#1068-product-sales-analysis-i) | Basic Joins |
| [1581. Customer Who Visited but Did Not Make Any Transactions](#1581-customer-who-visited-but-did-not-make-any-transactions) | Basic Joins |
| [197. Rising Temperature](#197-rising-temperature) | Basic Joins |
| [1661. Average Time of Process per Machine](#1661-average-time-of-process-per-machine) | Basic Joins |
| [577. Employee Bonus](#577-employee-bonus) | Basic Joins |
| [1280. Students and Examinations](#1280-students-and-examinations) | Basic Joins |
| [570. Managers with at Least 5 Direct Reports](#570-managers-with-at-least-5-direct-reports) | Basic Joins |
| [1934. Confirmation Rate](#1934-confirmation-rate) | Basic Joins |
| [1965. Employees With Missing Information](#1965-employees-with-missing-information) | Basic Joins |
| [620. Not Boring Movies](#620-not-boring-movies) | Basic Aggregate Functions |
| [1251. Average Selling Price](#1251-average-selling-price) | Basic Aggregate Functions |
| [1075. Project Employees I](#1075-project-employees-i) | Basic Aggregate Functions |
| [1633. Percentage of Users Attended a Contest](#1633-percentage-of-users-attended-a-contest) | Basic Aggregate Functions |
| [1211. Queries Quality and Percentage](#1211-queries-quality-and-percentage) | Basic Aggregate Functions |
| [1193. Monthly Transactions I](#1193-monthly-transactions-i) | Basic Aggregate Functions |
| [1174. Immediate Food Delivery II](#1174-immediate-food-delivery-ii) | Basic Aggregate Functions |
| [550. Game Play Analysis IV](#550-game-play-analysis-iv) | Basic Aggregate Functions |
| [2356. Number of Unique Subjects Taught by Each Teacher](#2356-number-of-unique-subjects-taught-by-each-teacher) | Sorting and Grouping |
| [596. Classes More Than 5 Students](#596-classes-more-than-5-students) | Sorting and Grouping |
| [1141. User Activity for the Past 30 Days I](#1141-user-activity-for-the-past-30-days-i) | Sorting and Grouping |
| [1070. Product Sales Analysis III](#1070-product-sales-analysis-iii) | Sorting and Grouping |
| [619. Biggest Single Number](#619-biggest-single-number) | Sorting and Grouping |
| [1045. Customers Who Bought All Products](#1045-customers-who-bought-all-products) | Sorting and Grouping |
| [1731. The Number of Employees Which Report to Each Employee](#1731-the-number-of-employees-which-report-to-each-employee) | Advanced Select and Joins |
| [1789. Primary Department for Each Employee](#1789-primary-department-for-each-employee) | Advanced Select and Joins |
| [610. Triangle Judgement](#610-triangle-judgement) | Advanced Select and Joins |
| [180. Consecutive Numbers](#180-consecutive-numbers) | Advanced Select and Joins |
| [1164. Product Price at a Given Date](#1164-product-price-at-a-given-date) | Advanced Select and Joins |
| [1204. Last Person to Fit in the Bus](#1204-last-person-to-fit-in-the-bus) | Advanced Select and Joins |
| [1978. Employees Whose Manager Left the Company](#1978-employees-whose-manager-left-the-company) | Subqueries |
| [626. Exchange Seats](#626-exchange-seats) | Subqueries |
| [1341. Movie Rating](#1341-movie-rating) | Subqueries |
| [1321. Restaurant Growth](#1321-restaurant-growth) | Subqueries |
| [602. Friend Requests II: Who Has the Most Friends](#602-friend-requests-ii-who-has-the-most-friends) | Subqueries |
| [585. Investments in 2016](#585-investments-in-2016) | Subqueries |
| [185. Department Top Three Salaries](#185-department-top-three-salaries) | Subqueries |
| [1667. Fix Names in a Table](#1667-fix-names-in-a-table) | Advanced String Functions |
| [1527. Patients With a Condition](#1527-patients-with-a-condition) | Advanced String Functions |
| [196. Delete Duplicate Emails](#196-delete-duplicate-emails) | Advanced String Functions |
| [176. Second Highest Salary](#176-second-highest-salary) | Advanced String Functions |
| [1484. Group Sold Products By The Date](#1484-group-sold-products-by-the-date) | Advanced String Functions |
| [1517. Find Users With Valid E-Mails](#1517-find-users-with-valid-e-mails) | Advanced String Functions |
| [1327. List the Products Ordered in a Period](#1327-list-the-products-ordered-in-a-period) | Advanced String Functions |
| [1907. Count Salary Categories](#1907-count-salary-categories) | Advanced String Functions |

---

## Select

### 1757. Recyclable and Low Fat Products

```sql
SELECT product_id
  FROM Products
 WHERE low_fats = 'Y'
   AND recyclable = 'Y'
```

**Explanation:** The simplest type of SQL problem — just filter rows that meet two conditions at the same time. Both columns use 'Y'/'N' flags, so we check both with AND. No joins, no aggregations, just a straightforward WHERE clause.

---

### 584. Find Customer Referee

```sql
SELECT name
  FROM Customer
 WHERE referee_id != 2
    OR referee_id IS NULL
```

**Explanation:** The key insight here is how NULL behaves in SQL. A direct `WHERE referee_id != 2` would silently exclude rows where referee_id is NULL, because any comparison with NULL evaluates to NULL (not TRUE or FALSE), which means those rows get filtered out. We need the explicit `OR referee_id IS NULL` to include customers who were not referred by anyone.

---

### 595. Big Countries

```sql
SELECT name, population, area
  FROM World
 WHERE area >= 3000000
    OR population >= 25000000
```

**Explanation:** A country is "big" if it meets at least one of the two criteria — large area OR large population. Using OR means a country only needs to satisfy one threshold to be included in the result.

---

### 1148. Article Views I

```sql
SELECT DISTINCT author_id AS id
  FROM Views
 WHERE author_id = viewer_id
 ORDER BY id ASC
```

**Explanation:** When an author views their own article, the author_id and viewer_id columns hold the same value. We filter for those rows and use DISTINCT to return each author only once, since the same author might have viewed their own work multiple times across different dates.

---

### 1683. Invalid Tweets

```sql
SELECT tweet_id
  FROM Tweets
 WHERE CHAR_LENGTH(content) > 15
```

**Explanation:** We need to find tweets longer than 15 characters. CHAR_LENGTH counts the number of characters (not bytes), which is the correct function when content may include multi-byte characters like accented letters or emojis. Any tweet where the character count exceeds 15 is invalid.

---

## Basic Joins

### 1378. Replace Employee ID With The Unique Identifier

```sql
SELECT eu.unique_id, e.name
  FROM Employees e
  LEFT JOIN EmployeeUNI eu ON e.id = eu.id
```

**Explanation:** The LEFT JOIN ensures every employee appears in the result, even those who don't have a unique identifier yet. For employees without a match in EmployeeUNI, the unique_id column simply shows NULL — which is exactly what the problem expects.

---

### 1068. Product Sales Analysis I

```sql
SELECT p.product_name, s.year, s.price
  FROM Sales s
  JOIN Product p ON s.product_id = p.product_id
```

**Explanation:** We need to bring the product name together with the sales data. Since every sale has a valid product, a simple INNER JOIN is enough — there are no unmatched rows to preserve, so LEFT JOIN would be unnecessary.

---

### 1581. Customer Who Visited but Did Not Make Any Transactions

```sql
SELECT v.customer_id,
       COUNT(v.visit_id) AS count_no_trans
  FROM Visits v
  LEFT JOIN Transactions t ON v.visit_id = t.visit_id
 WHERE t.transaction_id IS NULL
 GROUP BY v.customer_id
```

**Explanation:** We want customers who visited but didn't buy anything. The LEFT JOIN keeps all visits, and where there's no matching transaction the transaction columns come back as NULL. Filtering for NULL transaction_id isolates the "browse-only" visits. Grouping by customer and counting tells us how many times each person visited without purchasing.

---

### 197. Rising Temperature

```sql
SELECT w1.id
  FROM Weather w1
  JOIN Weather w2
    ON w2.recordDate = w1.recordDate - INTERVAL 1 DAY
 WHERE w1.temperature > w2.temperature
```

**Explanation:** This is a Self Join — we join the Weather table with itself, connecting each row (w1) to the row from the previous day (w2) using `recordDate - INTERVAL 1 DAY`. The WHERE clause then keeps only the days where today's temperature exceeded yesterday's. Days with no previous day record simply find no match and disappear from the result.

---

### 1661. Average Time of Process per Machine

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

**Explanation:** Another Self Join — we pair each 'start' row (a) with its corresponding 'end' row (b) for the same machine and process. Subtracting the timestamps gives the duration of each individual process. AVG then computes the average across all processes for each machine, and ROUND formats the result to 3 decimal places. A common mistake here is solving this with a separate CTE per machine and merging with UNION — it works but the code becomes hardcoded and breaks when new machines appear.

---

### 577. Employee Bonus

```sql
SELECT e.name, b.bonus
  FROM Employee e
  LEFT JOIN Bonus b ON e.empId = b.empId
 WHERE b.bonus < 1000
    OR b.bonus IS NULL
```

**Explanation:** We need employees with a bonus under 1000 OR no bonus at all. The LEFT JOIN ensures employees without any bonus record still appear (with NULL bonus). The `OR IS NULL` condition is crucial — without it, employees with no bonus entry would be silently excluded because `NULL < 1000` evaluates to NULL, not TRUE.

---

### 1280. Students and Examinations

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

**Explanation:** The problem requires showing every student-subject combination, including zeros for exams never taken. The CROSS JOIN between Students and Subjects generates the complete grid of all possible pairs. The LEFT JOIN on Examinations then fills in real attendance records — where none exists, the columns are NULL. COUNT(e.student_id) counts only non-null values, so it returns 0 for combinations where the student never showed up. Whenever a problem asks for "all possible combinations, including empty ones," CROSS JOIN + LEFT JOIN is the go-to pattern.

---

### 570. Managers with at Least 5 Direct Reports

```sql
SELECT name
  FROM Employee
 WHERE id IN (
         SELECT managerId
           FROM Employee
          GROUP BY managerId
         HAVING COUNT(*) >= 5
       )
```

**Explanation:** First, we identify which manager IDs have 5 or more direct reports by grouping the Employee table by managerId and filtering with HAVING. Then, we use that result as a subquery in the WHERE clause to fetch the names of those managers. This two-step logic — find the qualifying IDs, then look up their names — is cleaner than trying to handle both in a single query.

---

### 1934. Confirmation Rate

```sql
SELECT s.user_id,
       ROUND(AVG(IF(c.action = 'confirmed', 1, 0)), 2) AS confirmation_rate
  FROM Signups s
  LEFT JOIN Confirmations c ON s.user_id = c.user_id
 GROUP BY s.user_id
```

**Explanation:** The LEFT JOIN ensures users who never sent a confirmation message still appear (with NULL action). The trick is converting the confirmation check into a binary: IF turns each row into 1 (confirmed) or 0 (timeout or NULL). The average of 1s and 0s equals the proportion of confirmed messages — no need for a SUM/COUNT with division-by-zero handling. This AVG-of-binary pattern is reusable any time you need a percentage from a conditional column.

---

### 1965. Employees With Missing Information

```sql
SELECT employee_id
  FROM Employees
 WHERE employee_id NOT IN (SELECT employee_id FROM Salaries)
UNION
SELECT employee_id
  FROM Salaries
 WHERE employee_id NOT IN (SELECT employee_id FROM Employees)
 ORDER BY employee_id
```

**Explanation:** An employee has missing information if they appear in Employees but not in Salaries (missing salary), OR if they appear in Salaries but not in Employees (missing name). We write two separate queries for each case and combine them with UNION. UNION (without ALL) automatically removes duplicates, though in this case an ID can only be missing in one direction, so there would be none.

---

## Basic Aggregate Functions

### 620. Not Boring Movies

```sql
SELECT id, movie, description, rating
  FROM Cinema
 WHERE id % 2 = 1
   AND description != 'boring'
 ORDER BY rating DESC
```

**Explanation:** Two conditions must both be true: the ID must be odd and the description must not be 'boring'. The modulo operator (%) gives the remainder after division — for odd numbers, dividing by 2 always leaves a remainder of 1. We sort by rating descending to show the best movies first.

---

### 1251. Average Selling Price

```sql
SELECT p.product_id,
       ROUND(IFNULL(SUM(p.price * u.units) / SUM(u.units), 0), 2) AS average_price
  FROM Prices p
  LEFT JOIN UnitsSold u
    ON p.product_id    = u.product_id
   AND u.purchase_date BETWEEN p.start_date AND p.end_date
 GROUP BY p.product_id
```

**Explanation:** The price of a product changes over time, so we need to match each sale with the price that was valid on that day. This is done with BETWEEN in the JOIN condition — each sale row is matched to the price row whose date range includes the purchase date. The average price is a weighted average: SUM(price × units) / SUM(units), so products sold in larger quantities weigh more. IFNULL handles products with no sales (the division would produce NULL) by returning 0.00.

---

### 1075. Project Employees I

```sql
SELECT p.project_id,
       ROUND(AVG(e.experience_years), 2) AS average_years
  FROM Project p
  JOIN Employee e ON p.employee_id = e.employee_id
 GROUP BY p.project_id
```

**Explanation:** We join Project with Employee to access experience_years, then group by project to calculate the average experience per project. ROUND(..., 2) formats the result to exactly two decimal places as required.

---

### 1633. Percentage of Users Attended a Contest

```sql
SELECT r.contest_id,
       ROUND((COUNT(r.user_id) * 100 / (SELECT COUNT(user_id) FROM Users)), 2) AS percentage
  FROM Users u
  JOIN Register r ON u.user_id = r.user_id
 GROUP BY r.contest_id
 ORDER BY 2 DESC, r.contest_id
```

**Explanation:** We join Users with Register and group by contest to count registrations per contest. The total number of users comes from a scalar subquery in the denominator — it runs once and returns a single number reused in every row. Multiplying by 100 before dividing avoids integer truncation. The double ORDER BY sorts by percentage descending first, then by contest_id ascending as a tiebreaker.

---

### 1211. Queries Quality and Percentage

```sql
SELECT query_name,
       ROUND(AVG(rating / position), 2) AS quality,
       ROUND(AVG(IF(rating < 3, 1, 0)) * 100, 2) AS poor_query_percentage
  FROM Queries
 WHERE query_name IS NOT NULL
 GROUP BY query_name
```

**Explanation:** Quality is simply the average of (rating / position), computed directly inside AVG with no subquery needed. For the poor query percentage, we use the same AVG-of-binary technique: IF converts each row to 1 (poor, rating < 3) or 0 (good), and the average of those gives the proportion, which we multiply by 100. The WHERE filters out NULL query_name values that exist in the dataset.

---

### 1193. Monthly Transactions I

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

**Explanation:** DATE_FORMAT with '%Y-%m' groups all transactions from the same month regardless of the exact day. For the conditional counts and sums, we use CASE inside COUNT and SUM: COUNT ignores NULL, so `CASE WHEN approved THEN 1 ELSE NULL END` only counts approved rows; SUM uses `ELSE 0` so rejected transactions contribute zero to the approved total. These two patterns — ELSE NULL for COUNT, ELSE 0 for SUM — are the standard building blocks for conditional aggregation.

---

### 1174. Immediate Food Delivery II

```sql
WITH first_orders AS (
    SELECT customer_id,
           MIN(order_date) AS first_order_date
      FROM Delivery
     GROUP BY customer_id
)
SELECT ROUND(
         AVG(IF(d.order_date = d.customer_pref_delivery_date, 1, 0)) * 100,
         2
       ) AS immediate_percentage
  FROM Delivery d
  JOIN first_orders fo
    ON d.customer_id   = fo.customer_id
   AND d.order_date    = fo.first_order_date
```

**Explanation:** First, we isolate each customer's earliest order using a CTE. Then we join back to Delivery to keep only those first-order rows. Among them, we check whether the order date matches the preferred delivery date (immediate order) using the AVG-of-binary technique: IF returns 1 for immediate, 0 otherwise, and AVG gives the proportion multiplied by 100.

---

### 550. Game Play Analysis IV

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

**Explanation:** We want the fraction of players who logged in on the day immediately after their first login. The subquery computes first_login + 1 day for each player. The tuple IN — checking (player_id, event_date) as a pair — finds players who actually have a record on that next day. The denominator is the total number of distinct players from a scalar subquery, which is unaffected by the WHERE filter on the outer query.

---

## Sorting and Grouping

### 2356. Number of Unique Subjects Taught by Each Teacher

```sql
SELECT teacher_id,
       COUNT(DISTINCT subject_id) AS cnt
  FROM Teacher
 GROUP BY teacher_id
```

**Explanation:** A teacher can teach the same subject in multiple departments, so we use COUNT(DISTINCT subject_id) to count each subject only once per teacher. Grouping by teacher_id gives us one row per teacher with their unique subject count.

---

### 596. Classes More Than 5 Students

```sql
SELECT class
  FROM Courses
 GROUP BY class
HAVING COUNT(student) >= 5
```

**Explanation:** We group by class and count students per class. The HAVING clause filters groups after the aggregation is complete — only classes with 5 or more students make it through. This is the textbook use case for HAVING: you can't use WHERE here because the count doesn't exist until after the grouping.

---

### 1141. User Activity for the Past 30 Days I

```sql
SELECT activity_date AS day,
       COUNT(DISTINCT user_id) AS active_users
  FROM Activity
 WHERE activity_date > '2019-06-27'
   AND activity_date <= '2019-07-27'
 GROUP BY activity_date
```

**Explanation:** We filter to the 30-day window ending on 2019-07-27 (inclusive). The strict greater-than on the start date gives exactly 30 days. COUNT(DISTINCT user_id) counts each user only once per day, even if they had multiple sessions.

---

### 1070. Product Sales Analysis III

```sql
SELECT product_id, year AS first_year, quantity, price
  FROM Sales
 WHERE (product_id, year) IN (
         SELECT product_id, MIN(year)
           FROM Sales
          GROUP BY product_id
       )
```

**Explanation:** We need the full row for each product's first sale year. The subquery finds the minimum year per product. The tuple IN — checking (product_id, year) together — correctly handles cases where a product had multiple sales in its first year, returning all of them.

---

### 619. Biggest Single Number

```sql
SELECT MAX(num) AS num
  FROM MyNumbers
 WHERE num IN (
         SELECT num
           FROM MyNumbers
          GROUP BY num
         HAVING COUNT(*) = 1
       )
```

**Explanation:** A "single number" is one that appears exactly once. The subquery finds all such numbers using HAVING COUNT = 1. We then take the MAX of those to find the largest single number. If no single numbers exist, MAX of an empty set returns NULL — which is exactly the expected output for that edge case.

---

### 1045. Customers Who Bought All Products

```sql
SELECT customer_id
  FROM Customer
 GROUP BY customer_id
HAVING COUNT(DISTINCT product_key) = (SELECT COUNT(*) FROM Product)
```

**Explanation:** We group purchases by customer and count how many distinct products each one bought. If that count equals the total number of products in the Product table (from the subquery), that customer bought everything. This works because we only need each product to appear at least once per customer, so DISTINCT handles duplicates cleanly.

---

## Advanced Select and Joins

### 1731. The Number of Employees Which Report to Each Employee

```sql
SELECT e.employee_id,
       e.name,
       COUNT(r.employee_id) AS reports_count,
       ROUND(AVG(r.age))    AS average_age
  FROM Employees e
  JOIN Employees r ON r.reports_to = e.employee_id
 GROUP BY e.employee_id, e.name
 ORDER BY e.employee_id
```

**Explanation:** This is a Self Join — we join the Employees table with itself to connect each manager (e) with their direct reports (r). Rows where reports_to matches the manager's employee_id are the reports. We count them and average their ages per manager. Using INNER JOIN means only employees with at least one direct report appear — which matches the problem's requirements.

---

### 1789. Primary Department for Each Employee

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

**Explanation:** The problem has two mutually exclusive cases: employees in just one department (that department is automatically the primary one) and employees in multiple departments (we use the primary_flag). UNION is the natural tool here — we write a separate SELECT for each case and merge the results. UNION without ALL removes duplicates, so an employee who has exactly one department AND primary_flag 'Y' won't appear twice.

---

### 610. Triangle Judgement

```sql
SELECT x, y, z,
       CASE WHEN x + y > z AND x + z > y AND y + z > x THEN 'Yes'
            ELSE 'No' END AS triangle
  FROM Triangle
```

**Explanation:** Three sides form a valid triangle when the sum of any two sides is greater than the third. We check all three triangle inequality conditions at once in a single CASE expression. If all three hold simultaneously, the answer is 'Yes'; otherwise 'No'.

---

### 180. Consecutive Numbers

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

**Explanation:** We use LAG and LEAD in a CTE to pull in the previous and next values for each row. A number appears at least three times consecutively when the middle row has the same value as both its neighbor above and neighbor below. Capturing it at the middle position makes the logic straightforward: `prev = num = next`. DISTINCT prevents duplicates when a number runs for more than three rows in a row.

---

### 1164. Product Price at a Given Date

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

**Explanation:** Two cases handled with UNION: products that had at least one price change before the target date, and products that never changed price (default 10). For the first case, ROW_NUMBER ordered by change_date DESC labels the most recent change as rn = 1 — filtering for that row gives the price in effect on the target date. This pattern (ROW_NUMBER + WHERE rn = 1) is the standard approach for "most recent record per group."

---

### 1204. Last Person to Fit in the Bus

```sql
WITH cumulative AS (
    SELECT person_name,
           SUM(weight) OVER (ORDER BY turn) AS total_weight
      FROM Queue
)
SELECT person_name
  FROM cumulative
 WHERE total_weight <= 1000
 ORDER BY total_weight DESC
 LIMIT 1
```

**Explanation:** We use a window function to compute the running total of weight as people board in turn order. Each row shows the cumulative weight up to and including that person. We keep only people whose cumulative weight stays within the 1000 kg limit, then take the last one — the one with the highest total_weight still within limit. That's the last person who can board.

---

## Subqueries

### 1978. Employees Whose Manager Left the Company

```sql
SELECT employee_id
  FROM Employees
 WHERE salary < 30000
   AND manager_id NOT IN (SELECT employee_id FROM Employees)
 ORDER BY employee_id
```

**Explanation:** We're looking for low-salary employees whose manager no longer exists in the company. "No longer exists" means the manager_id doesn't appear in any employee_id in the same table. The NOT IN subquery checks exactly this: any manager_id that can't be found as an employee_id identifies a departed manager.

---

### 626. Exchange Seats

```sql
SELECT CASE WHEN id % 2 = 1 AND id + 1 <= (SELECT MAX(id) FROM Seat) THEN id + 1
            WHEN id % 2 = 1 AND id + 1 >  (SELECT MAX(id) FROM Seat) THEN id
            ELSE id - 1
       END AS id,
       student
  FROM Seat
 ORDER BY id
```

**Explanation:** The goal is to swap adjacent students — seat 1 swaps with seat 2, seat 3 with seat 4, and so on. Odd-numbered seats move to id+1 (except the very last seat when the total count is odd, which stays put). Even-numbered seats move to id-1. The CASE handles all three scenarios cleanly. ORDER BY ensures the output shows seats in order after the swap.

---

### 1341. Movie Rating

```sql
(SELECT u.name AS results
   FROM Users u
   JOIN MovieRating mr ON u.user_id = mr.user_id
  GROUP BY u.user_id, u.name
  ORDER BY COUNT(*) DESC, u.name ASC
  LIMIT 1)
UNION ALL
(SELECT m.title AS results
   FROM Movies m
   JOIN MovieRating mr ON m.movie_id = mr.movie_id
  WHERE mr.created_at BETWEEN '2020-02-01' AND '2020-02-29'
  GROUP BY m.movie_id, m.title
  ORDER BY AVG(mr.rating) DESC, m.title ASC
  LIMIT 1)
```

**Explanation:** This problem asks two completely different questions in one — the most prolific reviewer and the highest-rated February movie — both returning a single name. UNION ALL joins them into a two-row result. Each sub-query independently finds its winner with ORDER BY and LIMIT 1, using alphabetical order as a tiebreaker. UNION ALL (not UNION) is important here to preserve both rows even if they happen to have the same value.

---

### 1321. Restaurant Growth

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

**Explanation:** There are two layers of aggregation here. The inner SUM(amount) collapses multiple customers from the same day into a single daily total (via GROUP BY). The outer SUM(SUM(...)) and AVG(SUM(...)) are window functions that operate over those daily totals, computing the rolling 7-day sum and average using a frame of 6 preceding rows + current row. OFFSET 6 skips the first 6 days which don't yet have a full 7-day window — cleaner than computing a date filter dynamically.

---

### 602. Friend Requests II: Who Has the Most Friends

```sql
WITH all_friends AS (
    SELECT requester_id AS id FROM RequestAccepted
    UNION ALL
    SELECT accepter_id  AS id FROM RequestAccepted
)
SELECT id, COUNT(*) AS num
  FROM all_friends
 GROUP BY id
 ORDER BY num DESC
 LIMIT 1
```

**Explanation:** A friendship is mutual — when a request is accepted, both the requester and the accepter gain one friend. UNION ALL combines both columns into a single list of "who gained a friend" events. Grouping and counting gives each person's total friend count. LIMIT 1 returns only the person with the most friends.

---

### 585. Investments in 2016

```sql
SELECT ROUND(SUM(tiv_2016), 2) AS tiv_2016
  FROM Insurance
 WHERE tiv_2015 IN (
         SELECT tiv_2015
           FROM Insurance
          GROUP BY tiv_2015
         HAVING COUNT(*) > 1
       )
   AND (lat, lon) NOT IN (
         SELECT lat, lon
           FROM Insurance
          GROUP BY lat, lon
         HAVING COUNT(*) > 1
       )
```

**Explanation:** Two conditions must both hold: the 2015 value must be shared by at least one other policyholder (qualifying via the IN subquery), and the location must be unique among all policyholders (excluded if it appears in the NOT IN subquery). The tuple (lat, lon) in the NOT IN checks both coordinates together — this is the right approach because a location is only a duplicate when both lat and lon match simultaneously.

---

### 185. Department Top Three Salaries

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

**Explanation:** We use DENSE_RANK partitioned by department and ordered by salary descending to assign a rank to each employee within their department. Filtering WHERE rnk <= 3 keeps only the top three salary ranks per department. DENSE_RANK (not RANK) is essential here — with RANK, two employees tied at rank 2 would make the next rank 4, skipping the third-highest salary entirely. DENSE_RANK never skips, so the third distinct salary always gets rank 3.

---

## Advanced String Functions

### 1667. Fix Names in a Table

```sql
SELECT user_id,
       CONCAT(UPPER(SUBSTRING(name, 1, 1)),
              LOWER(SUBSTRING(name, 2))) AS name
  FROM Users
 ORDER BY user_id ASC
```

**Explanation:** We split the name into two parts: the first character and everything after it. UPPER capitalizes the first character, LOWER lowercases the rest, and CONCAT joins them back together. This "head + tail" pattern using two SUBSTRING calls is the standard approach for title-casing a string in MySQL.

---

### 1527. Patients With a Condition

```sql
SELECT *
  FROM Patients
 WHERE conditions LIKE 'DIAB1%'
    OR conditions LIKE '% DIAB1%'
```

**Explanation:** The conditions field can hold multiple codes separated by spaces. A Type I Diabetes code (DIAB1) can appear either at the very start of the string or after a space. Two LIKE patterns cover both cases: one anchored to the beginning of the string, and one that requires a preceding space. Without the second pattern, patients whose condition list starts with a different code would be missed.

---

### 196. Delete Duplicate Emails

```sql
DELETE p1
  FROM Person p1
  JOIN Person p2 ON p1.email = p2.email
 WHERE p1.id > p2.id
```

**Explanation:** We use a Self Join to pair up every row that shares an email. The WHERE condition keeps only the pair where p1 has the higher id — meaning p1 is the duplicate to be removed. The DELETE p1 syntax in MySQL specifies which side of the join to delete from. A good mental model: write the SELECT version of this query first to see exactly which rows are returned, then replace SELECT with DELETE p1.

---

### 176. Second Highest Salary

```sql
SELECT MAX(salary) AS SecondHighestSalary
  FROM Employee
 WHERE salary < (SELECT MAX(salary) FROM Employee)
```

**Explanation:** The subquery finds the single highest salary. The outer query then finds the MAX of all salaries strictly below that — which is the second highest. If the table has only one distinct salary value, or only one employee at all, the outer MAX operates on an empty set and returns NULL, which is the correct output for those edge cases.

---

### 1484. Group Sold Products By The Date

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

**Explanation:** GROUP_CONCAT is MySQL's function for aggregating strings into a comma-separated list. DISTINCT inside it deduplicates products sold multiple times on the same day. ORDER BY inside GROUP_CONCAT controls the alphabetical order of the output list independently from the outer ORDER BY. This function is the MySQL equivalent of STRING_AGG in PostgreSQL or SQL Server.

---

### 1517. Find Users With Valid E-Mails

```sql
SELECT *
  FROM Users
 WHERE REGEXP_LIKE(mail, '^[A-Za-z]+[A-Za-z0-9_.-]*@leetcode[.]com$', 'c')
```

**Explanation:** The regex breaks down into parts: `^[A-Za-z]+` requires the prefix to start with at least one letter; `[A-Za-z0-9_.-]*` allows zero or more letters, digits, underscores, dots, or hyphens after that; `@leetcode` is a literal match; `[.]` matches a literal dot (inside brackets, a dot loses its "any character" meaning); `com$` anchors the end. The 'c' flag makes the match case-sensitive, so uppercase variants of the domain are rejected.

---

### 1327. List the Products Ordered in a Period

```sql
SELECT p.product_name,
       SUM(o.unit) AS unit
  FROM Products p
  JOIN Orders o ON p.product_id = o.product_id
 WHERE o.order_date BETWEEN '2020-02-01' AND '2020-02-29'
 GROUP BY p.product_id, p.product_name
HAVING SUM(o.unit) >= 100
```

**Explanation:** We filter orders to February 2020 in the WHERE clause, then join with Products to get the product name. Grouping by product and summing units gives the total ordered per product during that month. The HAVING clause filters to only products that reached at least 100 units — it must be HAVING (not WHERE) because the total is a result of the aggregation, not a raw column value.

---

### 1907. Count Salary Categories

```sql
SELECT 'Low Salary'     AS category, COUNT(*) AS accounts_count FROM Accounts WHERE income < 20000
UNION ALL
SELECT 'Average Salary' AS category, COUNT(*) AS accounts_count FROM Accounts WHERE income BETWEEN 20000 AND 50000
UNION ALL
SELECT 'High Salary'    AS category, COUNT(*) AS accounts_count FROM Accounts WHERE income > 50000
```

**Explanation:** Each salary category needs its own independent COUNT, so we write three separate SELECT statements and combine them with UNION ALL. Using UNION ALL (not UNION) is important because UNION would try to deduplicate rows — if two categories happened to have the same count, one would disappear. UNION ALL always preserves all rows, ensuring the result always has exactly three lines, one per category.
