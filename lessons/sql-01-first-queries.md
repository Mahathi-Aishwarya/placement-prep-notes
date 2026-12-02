# SQL Lesson 1: First queries (SELECT, WHERE, ORDER BY, aggregates, GROUP BY)

SQL is the standard way to ask questions of data. It is named as a core skill (with Excel and a dashboard tool such as Power BI) for analyst, business analyst and product analyst roles, and it appears in many technical interviews and support roles.

## 1. The ideas

| Term | Meaning |
|---|---|
| **Database** | An organised collection of data. |
| **Table** | Data in rows and columns, like a spreadsheet with strict rules. |
| **Row (record)** | One item: one employee, one order. |
| **Column (field)** | One property: name, salary. Every value in a column has the same type. |
| **SQL** | Structured Query Language. You describe **what** you want, and the database works out how. |
| **RDBMS** | A relational database system: MySQL, PostgreSQL, SQL Server, Oracle, SQLite. The basics are the same in all; small details differ. |
| **Primary key** | A column whose value is unique in every row (such as `id`). It identifies a row. |
| **NULL** | "No value / unknown". It is not zero and not an empty string. |

## 2. Set up (5 minutes, using Python, which is already in your Ubuntu)

Save this as `sqlpractice.py` (or type it in `python3`). It makes a small database in memory and gives you a helper `q()` to run any query:

```python
import sqlite3
con = sqlite3.connect(":memory:")
con.executescript("""
CREATE TABLE employees (
  id INTEGER PRIMARY KEY, name TEXT, dept TEXT, city TEXT, salary INTEGER);
INSERT INTO employees VALUES
 (1,'Asha','IT','Hyderabad',60000),
 (2,'Ravi','IT','Pune',45000),
 (3,'Meena','HR','Hyderabad',40000),
 (4,'Karan','Sales','Mumbai',50000),
 (5,'Nisha','IT','Hyderabad',75000),
 (6,'Sunil','Sales','Pune',35000),
 (7,'Divya','HR','Mumbai',NULL),
 (8,'Arjun','IT','Pune',52000);
""")

def q(sql):
    cur = con.execute(sql)
    print([d[0] for d in cur.description])
    for row in cur.fetchall():
        print(row)

q("SELECT * FROM employees")
```

`NULL` shows up as `None` in Python. You can also practise in a browser tool such as SQLBolt, and the same queries work with small changes.

The table you will query (8 rows):

| id | name | dept | city | salary |
|---|---|---|---|---|
| 1 | Asha | IT | Hyderabad | 60000 |
| 2 | Ravi | IT | Pune | 45000 |
| 3 | Meena | HR | Hyderabad | 40000 |
| 4 | Karan | Sales | Mumbai | 50000 |
| 5 | Nisha | IT | Hyderabad | 75000 |
| 6 | Sunil | Sales | Pune | 35000 |
| 7 | Divya | HR | Mumbai | NULL |
| 8 | Arjun | IT | Pune | 52000 |

## 3. SELECT: choose columns

```sql
SELECT * FROM employees;                  -- all columns, all rows
SELECT name, salary FROM employees;       -- only these two columns
```
`*` means "every column". In real work, name the columns you need. SQL keywords are not case-sensitive, but writing them in capitals makes queries easier to read. Text values use single quotes: `'IT'`.

## 4. WHERE: choose rows

```sql
SELECT name FROM employees WHERE dept = 'IT';
```
Result: Asha, Ravi, Nisha, Arjun.

Operators: `=`, `<>` (not equal; many databases also accept `!=`), `<`, `>`, `<=`, `>=`, `AND`, `OR`, `NOT`.

```sql
SELECT name, salary FROM employees WHERE salary > 45000 AND city = 'Pune';
```
Result: Arjun 52000. (Ravi earns exactly 45000, which is not greater than 45000.)

```sql
SELECT name, salary FROM employees WHERE dept = 'HR' OR dept = 'Sales';
```
Result: Meena 40000, Karan 50000, Sunil 35000, Divya None.

**Careful:** `AND` is evaluated before `OR`. When you mix them, use brackets: `WHERE (a OR b) AND c`.

## 5. ORDER BY and LIMIT

```sql
SELECT name, salary FROM employees ORDER BY salary DESC;
```
Result: Nisha 75000, Asha 60000, Arjun 52000, Karan 50000, Ravi 45000, Meena 40000, Sunil 35000, **Divya None** (last).

- `ASC` (smallest first) is the default, `DESC` is largest first.
- Sort by two columns: `ORDER BY dept ASC, salary DESC` sorts by department, then by salary highest first within each department.
- **NULLs:** in SQLite they come first when you sort ascending and last when you sort descending. Other databases (for example PostgreSQL) may place them differently, so do not depend on it.

```sql
SELECT name, salary FROM employees ORDER BY salary DESC LIMIT 3;
```
Result: Nisha 75000, Asha 60000, Arjun 52000. This is the "top 3" pattern. (SQL Server writes it as `SELECT TOP 3 ...`, and Oracle uses `FETCH FIRST 3 ROWS ONLY`.)

## 6. DISTINCT: remove duplicates

```sql
SELECT DISTINCT dept FROM employees;
```
Result: IT, HR, Sales (each once). The order of the rows is not guaranteed unless you use `ORDER BY`.

## 7. Pattern and set tests

**LIKE** (patterns): `%` matches any number of characters, `_` matches exactly one.
```sql
SELECT name FROM employees WHERE name LIKE 'A%';     -- Asha, Arjun
SELECT name FROM employees WHERE name LIKE '%a';     -- Asha, Meena, Nisha, Divya
SELECT name FROM employees WHERE name LIKE '_a%';    -- Ravi, Karan (second letter is a)
```
Whether `LIKE` ignores upper/lower case depends on the database (SQLite and MySQL usually ignore it, PostgreSQL does not).

**IN** (a list of values):
```sql
SELECT name, city FROM employees WHERE city IN ('Pune', 'Mumbai');
```
Result: Ravi, Karan, Sunil, Divya, Arjun. It is a short way to write several `OR` tests.

**BETWEEN** (a range, **both ends included**):
```sql
SELECT name, salary FROM employees WHERE salary BETWEEN 40000 AND 52000;
```
Result: Ravi 45000, Meena 40000, Karan 50000, Arjun 52000.

## 8. NULL: the classic trap

```sql
SELECT name FROM employees WHERE salary IS NULL;      -- Divya
SELECT name FROM employees WHERE salary = NULL;       -- no rows at all
SELECT name FROM employees WHERE salary IS NOT NULL;  -- the other 7 people
```
Anything compared with NULL using `=` gives "unknown", never true. **Always use `IS NULL` or `IS NOT NULL`.**

## 9. Aliases and calculations

```sql
SELECT name, salary * 12 AS yearly_salary FROM employees WHERE dept = 'IT';
```
Result: Asha 720000, Ravi 540000, Nisha 900000, Arjun 624000. `AS` gives the result column a readable name.

## 10. Aggregate functions: one answer from many rows

```sql
SELECT COUNT(*) FROM employees;        -- 8  (counts rows)
SELECT COUNT(salary) FROM employees;   -- 7  (counts non-NULL values only)
SELECT SUM(salary), AVG(salary), MIN(salary), MAX(salary) FROM employees;
```
Result of the last one: 357000, 51000.0, 35000, 75000.

- `COUNT(*)` counts all rows. `COUNT(column)` skips NULLs.
- `AVG` ignores NULLs: 357000 divided by **7**, not 8, which is 51000.

## 11. GROUP BY: one answer per group

```sql
SELECT dept, COUNT(*) AS people FROM employees GROUP BY dept;
```
Result: HR 2, IT 4, Sales 2.

```sql
SELECT dept, AVG(salary) AS avg_salary FROM employees GROUP BY dept;
```
Result: HR 40000.0, IT 58000.0, Sales 42500.0. (HR's average ignores Divya's NULL.)

**Rule:** every column in `SELECT` must either be in `GROUP BY` or inside an aggregate function. SQLite lets you break this rule, but most databases give an error, so follow the rule.

### WHERE versus HAVING (a very common question)

| | `WHERE` | `HAVING` |
|---|---|---|
| Filters | individual **rows**, before grouping | whole **groups**, after grouping |
| Can use aggregates? | No | Yes |

```sql
SELECT dept, COUNT(*) AS people FROM employees WHERE city = 'Pune' GROUP BY dept;
```
Result: IT 2, Sales 1. It keeps only the Pune rows, then groups them.

```sql
SELECT dept, COUNT(*) AS people FROM employees GROUP BY dept HAVING COUNT(*) > 2;
```
Result: IT 4. It groups first, then keeps only the groups bigger than 2.

```sql
SELECT city, COUNT(*) AS people, MAX(salary) AS top_salary
FROM employees GROUP BY city ORDER BY people DESC, city ASC;
```
Result: Hyderabad 3 75000, Pune 3 52000, Mumbai 2 50000.

```sql
SELECT dept, SUM(salary) AS total FROM employees GROUP BY dept HAVING SUM(salary) > 100000;
```
Result: IT 232000.

## 12. The order you write versus the order the database thinks

**You write:** `SELECT` ... `FROM` ... `WHERE` ... `GROUP BY` ... `HAVING` ... `ORDER BY` ... `LIMIT`

**The database works in this order:** `FROM` (find the table) -> `WHERE` (filter rows) -> `GROUP BY` (make groups) -> `HAVING` (filter groups) -> `SELECT` (pick columns) -> `ORDER BY` (sort) -> `LIMIT` (cut).

This explains why `WHERE` cannot use an aggregate and why `HAVING` can.

## 13. Common errors

| Mistake | What happens | Fix |
|---|---|---|
| `WHERE salary = NULL` | Returns nothing | `WHERE salary IS NULL` |
| Using double quotes for text | Error, or treated as a column name | Use single quotes: `'IT'` |
| `WHERE COUNT(*) > 2` | Error | Use `HAVING COUNT(*) > 2` |
| Selecting a column that is not grouped | Error in most databases | Add it to `GROUP BY` or aggregate it |
| Missing comma between columns | Syntax error | `SELECT name, salary` |
| Forgetting that `BETWEEN` includes both ends | Off-by-one answers | Test with the boundary values |

## 14. Questions that repeat in interviews (and short answers)

> Honest note: patterns reported by candidates, not any company's list.

1. **WHERE vs HAVING?** `WHERE` filters rows before grouping; `HAVING` filters groups after, and can use aggregates.
2. **COUNT(*) vs COUNT(column)?** `COUNT(*)` counts all rows; `COUNT(column)` counts only non-NULL values.
3. **What is NULL? How do you test for it?** Unknown or missing, not zero. Use `IS NULL` or `IS NOT NULL`.
4. **What is a primary key?** A column (or set of columns) that is unique and not NULL for each row.
5. **DISTINCT vs GROUP BY?** Both can remove duplicates. `GROUP BY` also lets you compute aggregates for each group.
6. **What is the order of execution?** FROM, WHERE, GROUP BY, HAVING, SELECT, ORDER BY, LIMIT.
7. **How do you get the top 3 salaries?** `ORDER BY salary DESC LIMIT 3` (the syntax differs by database).
8. **Next lessons (do not worry yet):** JOINs, subqueries, "second highest salary", duplicates, `DELETE` vs `TRUNCATE` vs `DROP`, window functions.

## 15. Practice (use the table above; predict first, then run)

1. List the names of everyone in Hyderabad.
2. List name and salary of everyone who earns 50000 or more, highest first.
3. How many people work in IT?
4. What is the average salary in Sales?
5. List the names that contain the letter `n`.
6. For each department, show the highest salary.
7. Which cities have 3 or more employees?
8. List IT employees who earn more than 50000, sorted by name.
9. Show the name and salary of the highest-paid person.
10. How many employees have no salary recorded?

**Then make it yours:** create a second table in your own words (for example `orders` with a customer, an item, a price and a city) and write 5 queries of your own.

Answers are saved privately and will be explained after you attempt them.
