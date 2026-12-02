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
