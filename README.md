# SQL Studies

This repository documents my SQL learning journey — from core fundamentals to advanced analytical patterns. Below is a breakdown of what I covered in each topic, along with a selection of queries I found particularly interesting during practice.

---

## Topics Covered

### Fundamentals
- SELECT and FROM — building basic queries, selecting columns
- WHERE — filtering with comparison operators (`=`, `!=`, `>`, `<`, `>=`, `<=`)
- Logical operators — AND, OR, NOT, LIKE, ILIKE, IN, BETWEEN, IS NULL
- ORDER BY — sorting results ASC/DESC, multi-column ordering
- LIMIT — restricting output row count
- Column aliases with AS, arithmetic between columns, single-line and block comments

### Aggregations & GROUP BY
- Aggregate functions: COUNT, SUM, AVG, MIN, MAX
- COUNT(*) vs COUNT(column) — handling NULLs in counts
- DISTINCT — deduplicating values before aggregation
- GROUP BY — grouping rows so aggregates run per group
- HAVING — filtering groups after aggregation (vs WHERE which filters before)
- CASE — conditional logic inside queries, used for pivoting and conditional counting
- Clause execution order: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY

### JOINs
- INNER JOIN — rows with matches in both tables
- LEFT JOIN — all rows from the left table, NULL where no match on the right
- RIGHT JOIN — equivalent to LEFT JOIN with tables swapped
- FULL OUTER JOIN — all rows from both tables, NULLs where no match
- UNION / UNION ALL — stacking result sets vertically
- Self Join — joining a table with itself to compare rows (hierarchies, consecutive values, start/end pairs)
- CROSS JOIN — cartesian product; combined with LEFT JOIN to generate all combinations and fill zeros

### Subqueries & CTEs
- Subquery in FROM — derived table, requires an alias
- Subquery in WHERE — scalar (single value) and multi-row with IN
- EXISTS / NOT EXISTS — stops at first match, more efficient than IN on large tables
- Correlated subqueries — reference the outer query, execute once per row
- CTEs with WITH — named, readable, chainable subqueries defined before the main query

### Window Functions
- OVER — turns an aggregate into a window function without collapsing rows
- PARTITION BY — resets the calculation for each group
- ORDER BY inside OVER — changes behavior (e.g. SUM becomes a running total)
- ROW_NUMBER, RANK, DENSE_RANK — numbering and ranking with different tie-breaking rules
- NTILE — dividing rows into N equal buckets (quartiles, percentiles)
- LAG / LEAD — accessing values from previous or next rows
- Aggregate functions with OVER (SUM, AVG) — running totals and moving averages
- Window frame: ROWS BETWEEN ... AND ...
- Window alias with WINDOW clause — reusing the same window spec across multiple functions

### String Functions
- LOWER / UPPER — case conversion
- LENGTH / CHAR_LENGTH — byte count vs character count (important for accented text)
- TRIM, LTRIM, RTRIM — removing whitespace or specific characters from string edges
- LEFT, RIGHT — extracting N characters from start or end
- SUBSTRING / SUBSTR — extracting a slice from any position
- REPLACE — substituting all occurrences of a substring
- CONCAT and `||` operator — joining strings; building composite keys
- POSITION / STRPOS — finding where a substring occurs
- REGEXP / REGEXP_LIKE — pattern matching with regular expressions

### Data Types & Dates
- Main types: VARCHAR, INTEGER, BIGINT, FLOAT, BOOLEAN, DATE, TIMESTAMP
- CAST and `::` operator (PostgreSQL shorthand) — explicit type conversion
- Common pitfall: numbers stored as strings sort lexicographically, not numerically
- NOW(), INTERVAL — current timestamp and date arithmetic
- EXTRACT — pulling year, month, day as numbers from a date
- DATE_TRUNC / DATE_FORMAT — truncating or formatting dates for grouping by month/year
- DATEDIFF (MySQL) vs date subtraction (PostgreSQL) — dialect differences

### Data Wrangling
- COALESCE — returns the first non-null value; main tool for replacing NULLs with defaults
- NULLIF — converts a specific value into NULL (useful for cleaning "N/A" strings)
- Deduplication with DISTINCT
- Standardizing inconsistent categories with CASE
- Filtering outliers using PERCENTILE_CONT subqueries

### Performance Tuning
- LIMIT inside subqueries — testing logic on a small sample without scanning the full table
- Pre-aggregating before JOIN — reduces row count before the expensive join step
- EXPLAIN — reading the query execution plan to compare optimization strategies

### Pivot
- Rows → columns: `CASE WHEN ... THEN value ELSE NULL END` inside COUNT/SUM
- Columns → rows: UNION ALL with a CROSS JOIN to generate a reference list

---

## Highlighted Queries

→ [Interesting queries from the LeetCode SQL 50](interesting-queries.md)
