# SQL Basics for .NET Developers

## What is a Database?

Imagine you run a small bookshop. At first, you track everything in a notebook: customer names, book titles, prices, and orders. The notebook works fine for ten customers. At one hundred customers it becomes painful. At ten thousand customers it is impossible to search, sort, or avoid mistakes.

A database is a structured, organized place to store data so that you can find it fast, keep it accurate, and share it safely between many users at the same time. A **relational database** organises data into tables, just like spreadsheets, but with strict rules that keep the data consistent.

---

## The Spreadsheet Analogy

Think of a database as a collection of Excel spreadsheets, but with superpowers.

| Excel concept | Database concept |
|---|---|
| Workbook (.xlsx file) | Database |
| Sheet (tab) | Table |
| Column header | Column (Field) |
| Row of data | Row (Record) |
| Cell value | Value |

A `Books` table might look like this:

| BookId | Title | Author | Price | PublishedYear |
|---|---|---|---|---|
| 1 | Clean Code | Robert Martin | 35.99 | 2008 |
| 2 | The Pragmatic Programmer | Hunt & Thomas | 42.50 | 1999 |
| 3 | C# in Depth | Jon Skeet | 49.99 | 2019 |

Every row is one book. Every column is one piece of information about that book. Every cell holds one value.

---

## Why SQL?

SQL (Structured Query Language) is the language you use to talk to a relational database. It is declarative: you describe **what** you want, not **how** to get it. The database figures out the most efficient way to retrieve it.

```sql
-- English: "Give me all books that cost less than 40 dollars"
SELECT Title, Price
FROM Books
WHERE Price < 40.00;
```

The database reads this and returns only the matching rows. You never wrote a loop.

---

## SQLite for Practice

SQLite is a database stored in a single file — no server to install, no configuration. Perfect for learning.

### Setup

**Option 1: DB Browser for SQLite (recommended for beginners)**
1. Download from https://sqlitebrowser.org/dl/
2. Open it, click "New Database", save as `bookstore.db`
3. Go to "Execute SQL" tab and run the examples below

**Option 2: .NET Console App**
```bash
dotnet new console -n SqlPractice
cd SqlPractice
dotnet add package Microsoft.Data.Sqlite
```

```csharp
// Program.cs — run raw SQL against SQLite from C#
using Microsoft.Data.Sqlite;

var connection = new SqliteConnection("Data Source=bookstore.db");
connection.Open();

// Create table
var createCmd = connection.CreateCommand();
createCmd.CommandText = """
    CREATE TABLE IF NOT EXISTS Books (
        BookId    INTEGER PRIMARY KEY AUTOINCREMENT,
        Title     TEXT    NOT NULL,
        Author    TEXT    NOT NULL,
        Price     REAL    NOT NULL,
        PublishedYear INTEGER
    );
""";
createCmd.ExecuteNonQuery();

// Insert a row
var insertCmd = connection.CreateCommand();
insertCmd.CommandText = """
    INSERT INTO Books (Title, Author, Price, PublishedYear)
    VALUES ('Clean Code', 'Robert Martin', 35.99, 2008);
""";
insertCmd.ExecuteNonQuery();

// Read rows
var selectCmd = connection.CreateCommand();
selectCmd.CommandText = "SELECT BookId, Title, Price FROM Books;";
using var reader = selectCmd.ExecuteReader();
while (reader.Read())
{
    Console.WriteLine($"[{reader.GetInt32(0)}] {reader.GetString(1)} — ${reader.GetDouble(2)}");
}

connection.Close();
```

---

## Core SQL Statements

### CREATE TABLE

```sql
-- Define the structure of a table
-- Later in EF Core, migrations will generate this SQL automatically
CREATE TABLE Students (
    StudentId   INTEGER PRIMARY KEY AUTOINCREMENT,  -- unique identifier, auto-numbered
    FirstName   TEXT    NOT NULL,                   -- cannot be empty
    LastName    TEXT    NOT NULL,
    Email       TEXT    UNIQUE NOT NULL,            -- no two students can share email
    EnrolledAt  TEXT    DEFAULT (date('now')),      -- defaults to today's date
    GPA         REAL                                -- can be NULL (not yet calculated)
);

CREATE TABLE Courses (
    CourseId    INTEGER PRIMARY KEY AUTOINCREMENT,
    Title       TEXT    NOT NULL,
    Credits     INTEGER NOT NULL DEFAULT 3,
    MaxStudents INTEGER NOT NULL DEFAULT 30
);

-- Junction table — one student can take many courses, one course has many students
CREATE TABLE Enrolments (
    EnrolmentId INTEGER PRIMARY KEY AUTOINCREMENT,
    StudentId   INTEGER NOT NULL,
    CourseId    INTEGER NOT NULL,
    Grade       REAL,                              -- NULL until graded
    FOREIGN KEY (StudentId) REFERENCES Students(StudentId),
    FOREIGN KEY (CourseId)  REFERENCES Courses(CourseId)
);
```

### INSERT

```sql
-- Insert one row
INSERT INTO Students (FirstName, LastName, Email, GPA)
VALUES ('Alice', 'Smith', 'alice@uni.edu', 3.8);

-- Insert multiple rows at once
INSERT INTO Students (FirstName, LastName, Email, GPA)
VALUES
    ('Bob',   'Jones',   'bob@uni.edu',   3.2),
    ('Carol', 'White',   'carol@uni.edu', 3.9),
    ('David', 'Brown',   'david@uni.edu', 2.7),
    ('Eve',   'Davis',   'eve@uni.edu',   3.5);

INSERT INTO Courses (Title, Credits, MaxStudents)
VALUES
    ('Introduction to C#', 4, 25),
    ('Database Design',    3, 30),
    ('Web Development',    4, 20),
    ('Algorithms',         3, 25);

INSERT INTO Enrolments (StudentId, CourseId, Grade)
VALUES
    (1, 1, 92.5),   -- Alice in C#, grade 92.5
    (1, 2, 87.0),   -- Alice in Databases
    (2, 1, 78.5),   -- Bob in C#
    (2, 3, 85.0),   -- Bob in Web Dev
    (3, 2, 95.0),   -- Carol in Databases
    (3, 4, 91.0),   -- Carol in Algorithms
    (4, 3, 62.0),   -- David in Web Dev
    (5, 1, 88.0),   -- Eve in C#
    (5, 4, 79.5);   -- Eve in Algorithms
```

### SELECT and FROM

```sql
-- Get every column from every row
SELECT * FROM Students;

-- Get specific columns only (prefer this — only fetch what you need)
SELECT FirstName, LastName, Email FROM Students;

-- Rename columns in the result using aliases
SELECT
    FirstName AS "First Name",
    LastName  AS "Last Name",
    GPA       AS "Grade Point Average"
FROM Students;
```

### WHERE — Filtering Rows

```sql
-- Simple equality
SELECT * FROM Students WHERE LastName = 'Smith';

-- Numeric comparison
SELECT * FROM Students WHERE GPA >= 3.5;

-- Range with BETWEEN (inclusive on both ends)
SELECT * FROM Students WHERE GPA BETWEEN 3.0 AND 3.9;

-- Multiple conditions with AND / OR
SELECT * FROM Students
WHERE GPA >= 3.5 AND FirstName LIKE 'A%';  -- GPA >= 3.5 AND first name starts with A

-- IN — match any value in a list
SELECT * FROM Courses WHERE Credits IN (3, 4);

-- LIKE — pattern matching
-- % means "any number of characters"
-- _ means "exactly one character"
SELECT * FROM Students WHERE Email LIKE '%@uni.edu';
SELECT * FROM Students WHERE FirstName LIKE 'C_rol';  -- matches Carol
```

### ORDER BY — Sorting

```sql
-- Sort ascending (default)
SELECT FirstName, GPA FROM Students ORDER BY GPA;

-- Sort descending
SELECT FirstName, GPA FROM Students ORDER BY GPA DESC;

-- Sort by multiple columns
SELECT FirstName, LastName, GPA
FROM Students
ORDER BY GPA DESC, LastName ASC;  -- highest GPA first, then alphabetical by last name
```

### LIMIT — Restrict Row Count

```sql
-- Get top 3 students by GPA
SELECT FirstName, GPA
FROM Students
ORDER BY GPA DESC
LIMIT 3;

-- Pagination: skip first 10 rows, get next 10
-- EF Core generates this automatically with .Skip(10).Take(10)
SELECT * FROM Students
ORDER BY StudentId
LIMIT 10 OFFSET 10;
```

---

## Aggregate Functions

Aggregate functions collapse many rows into a single result — like Excel formulas.

```sql
-- COUNT: how many rows?
SELECT COUNT(*) AS TotalStudents FROM Students;

-- COUNT with condition: how many students have a GPA above 3.5?
SELECT COUNT(*) AS HighAchievers
FROM Students
WHERE GPA > 3.5;

-- SUM: total of a numeric column
SELECT SUM(Credits) AS TotalCredits FROM Courses;

-- AVG: average value
SELECT AVG(GPA) AS AverageGPA FROM Students;

-- MAX / MIN: highest / lowest value
SELECT MAX(GPA) AS TopGPA, MIN(GPA) AS LowestGPA FROM Students;

-- All together
SELECT
    COUNT(*)    AS TotalStudents,
    AVG(GPA)    AS AverageGPA,
    MAX(GPA)    AS HighestGPA,
    MIN(GPA)    AS LowestGPA
FROM Students;
```

### GROUP BY — Aggregate Per Group

GROUP BY is like a pivot table. "Give me the average grade per course."

```sql
-- Average grade per course
SELECT
    CourseId,
    COUNT(*)    AS EnrolledStudents,
    AVG(Grade)  AS AverageGrade,
    MAX(Grade)  AS HighestGrade
FROM Enrolments
GROUP BY CourseId;

-- HAVING filters groups (like WHERE but for aggregated results)
-- "Only show courses where average grade is above 85"
SELECT
    CourseId,
    AVG(Grade) AS AverageGrade
FROM Enrolments
GROUP BY CourseId
HAVING AVG(Grade) > 85;
```

**Common confusion: WHERE vs HAVING**
- `WHERE` filters individual rows before grouping
- `HAVING` filters groups after grouping

---

## JOINs — Combining Tables

A JOIN links rows from two tables based on a matching column (usually a foreign key).

Think of it like a VLOOKUP in Excel, but much more powerful.

### INNER JOIN

Returns only rows where there is a match in **both** tables.

```sql
-- Show student names alongside their enrolments
-- Without JOIN, you only see StudentId numbers in Enrolments
SELECT
    s.FirstName,
    s.LastName,
    e.CourseId,
    e.Grade
FROM Enrolments e
INNER JOIN Students s ON e.StudentId = s.StudentId;

-- Three-table JOIN: show full names, course titles, and grades
SELECT
    s.FirstName || ' ' || s.LastName AS StudentName,  -- concatenate strings
    c.Title                           AS CourseName,
    e.Grade
FROM Enrolments e
INNER JOIN Students s ON e.StudentId = s.StudentId
INNER JOIN Courses  c ON e.CourseId  = c.CourseId
ORDER BY s.LastName, c.Title;
```

### LEFT JOIN

Returns all rows from the left table, and matching rows from the right. If no match, right side columns are NULL.

Use LEFT JOIN when you want to include rows even if there is no related data.

```sql
-- Show ALL students, including those with no enrolments
-- (An inner join would hide un-enrolled students)
SELECT
    s.FirstName,
    s.LastName,
    COUNT(e.EnrolmentId) AS CoursesEnrolled
FROM Students s
LEFT JOIN Enrolments e ON s.StudentId = e.StudentId
GROUP BY s.StudentId, s.FirstName, s.LastName;
```

---

## Primary Keys and Foreign Keys

### Primary Key

A primary key uniquely identifies each row. Like a passport number — no two people share the same one.

```sql
-- Single column primary key (most common)
CREATE TABLE Products (
    ProductId INTEGER PRIMARY KEY AUTOINCREMENT,  -- database assigns the number
    Name      TEXT NOT NULL
);

-- Composite primary key (two columns together are unique)
CREATE TABLE OrderItems (
    OrderId   INTEGER,
    ProductId INTEGER,
    Quantity  INTEGER NOT NULL,
    PRIMARY KEY (OrderId, ProductId)  -- one product per order line
);
```

### Foreign Key

A foreign key is a column in one table that points to the primary key in another table. It enforces the relationship — you cannot add an enrolment for a student that does not exist.

```sql
-- Enable foreign key enforcement in SQLite (must be done per connection)
PRAGMA foreign_keys = ON;

-- This will FAIL if StudentId = 999 does not exist in Students
INSERT INTO Enrolments (StudentId, CourseId)
VALUES (999, 1);
-- Error: FOREIGN KEY constraint failed
```

---

## NULL Handling

NULL means "no value" or "unknown". It is not zero, not empty string — it is the absence of a value.

```sql
-- Find students with no GPA recorded yet
SELECT * FROM Students WHERE GPA IS NULL;

-- Find students who DO have a GPA
SELECT * FROM Students WHERE GPA IS NOT NULL;

-- COALESCE: return first non-NULL value (like C#'s ?? operator)
SELECT
    FirstName,
    COALESCE(GPA, 0.0) AS GPA  -- show 0.0 if GPA is NULL
FROM Students;

-- NULL in arithmetic: any calculation with NULL gives NULL
SELECT 100 + NULL;   -- returns NULL, not 100
SELECT NULL = NULL;  -- returns NULL, not true! Use IS NULL instead
```

---

## Indexes

An index is like the index at the back of a textbook. Without it, the database reads every single row to find matching records (a "table scan"). With an index on a frequently searched column, it jumps straight to the right rows.

```sql
-- Create an index on Email (we search by email often)
CREATE INDEX IX_Students_Email ON Students(Email);

-- Create a compound index (searches by LastName then FirstName)
CREATE INDEX IX_Students_Name ON Students(LastName, FirstName);

-- Unique index: enforces uniqueness AND speeds up lookups
CREATE UNIQUE INDEX UX_Students_Email ON Students(Email);

-- Drop an index if you no longer need it
DROP INDEX IF EXISTS IX_Students_Email;
```

**When to add an index:**
- Columns used in WHERE clauses frequently
- Columns used in JOIN conditions
- Columns used in ORDER BY

**When NOT to add an index:**
- Tables with very few rows
- Columns that change very frequently (updates are slower with indexes)
- Columns with very few distinct values (e.g., a boolean column)

---

## Subqueries

A subquery is a SELECT inside another SELECT. Use them when you need to filter based on a computed result.

```sql
-- Find students with a GPA above the average
SELECT FirstName, LastName, GPA
FROM Students
WHERE GPA > (
    SELECT AVG(GPA) FROM Students  -- inner query runs first
);

-- Find courses that have more than 2 enrolments
SELECT Title
FROM Courses
WHERE CourseId IN (
    SELECT CourseId
    FROM Enrolments
    GROUP BY CourseId
    HAVING COUNT(*) > 2
);

-- EXISTS: does at least one matching row exist?
-- Find students who are enrolled in at least one course
SELECT FirstName, LastName
FROM Students s
WHERE EXISTS (
    SELECT 1
    FROM Enrolments e
    WHERE e.StudentId = s.StudentId
);
```

---

## UPDATE and DELETE

```sql
-- Update one student's GPA
UPDATE Students
SET GPA = 3.95
WHERE StudentId = 3;

-- Update multiple columns at once
UPDATE Courses
SET Credits = 5, MaxStudents = 35
WHERE Title = 'Introduction to C#';

-- Delete a specific row
DELETE FROM Enrolments
WHERE StudentId = 4 AND CourseId = 3;

-- DANGER: DELETE without WHERE deletes ALL rows
-- DELETE FROM Students;  -- deletes everyone! Always double-check your WHERE clause.

-- Safer: check with SELECT first, then DELETE
SELECT * FROM Students WHERE GPA < 2.0;  -- verify you have the right rows
DELETE FROM Students WHERE GPA < 2.0;    -- then delete
```

---

## The EF Core Connection

Every SQL concept in this file maps directly to something in EF Core:

| SQL | EF Core C# |
|---|---|
| `CREATE TABLE Books` | `DbSet<Book> Books` + migration |
| `SELECT * FROM Books` | `context.Books.ToList()` |
| `WHERE Price < 40` | `.Where(b => b.Price < 40)` |
| `ORDER BY Price DESC` | `.OrderByDescending(b => b.Price)` |
| `JOIN Books ON ...` | `.Include(b => b.Author)` |
| `INSERT INTO Books ...` | `context.Books.Add(book); context.SaveChanges()` |
| `UPDATE Books SET ...` | modify entity property + `context.SaveChanges()` |
| `DELETE FROM Books ...` | `context.Books.Remove(book); context.SaveChanges()` |
| `LIMIT 10 OFFSET 20` | `.Skip(20).Take(10)` |
| `SELECT COUNT(*)` | `.Count()` |
| `SELECT AVG(Price)` | `.Average(b => b.Price)` |

Understanding the SQL underneath makes EF Core far less mysterious. When a query is slow, you can look at the generated SQL and know exactly why.

---

## Common Mistakes and How to Fix Them

### Mistake 1: SELECT * in production code

```sql
-- Bad: pulls every column, wastes bandwidth, breaks if columns are added/reordered
SELECT * FROM Students;

-- Good: list only what you need
SELECT StudentId, FirstName, LastName FROM Students;
```

### Mistake 2: Forgetting WHERE on UPDATE/DELETE

```sql
-- CATASTROPHIC: updates every single student's GPA
UPDATE Students SET GPA = 0.0;

-- Correct
UPDATE Students SET GPA = 0.0 WHERE StudentId = 42;
```

### Mistake 3: NULL comparisons with =

```sql
-- Wrong: this returns no rows even if GPA is NULL
SELECT * FROM Students WHERE GPA = NULL;

-- Correct
SELECT * FROM Students WHERE GPA IS NULL;
```

### Mistake 4: Misunderstanding LEFT JOIN with WHERE

```sql
-- This accidentally turns a LEFT JOIN into an INNER JOIN
-- because WHERE filters out NULL rows from the right side
SELECT s.FirstName, e.Grade
FROM Students s
LEFT JOIN Enrolments e ON s.StudentId = e.StudentId
WHERE e.Grade > 80;  -- removes students with no enrolments (their grade is NULL)

-- Fix: use COALESCE or put the condition in the JOIN clause
SELECT s.FirstName, e.Grade
FROM Students s
LEFT JOIN Enrolments e ON s.StudentId = e.StudentId AND e.Grade > 80;
```

---

## Exercises

Run these in DB Browser for SQLite. First, run all the CREATE TABLE and INSERT statements from earlier in this file to populate your database.

---

**Exercise 1 — Basic SELECT**
List all students. Show only their first name, last name, and GPA. Sort by last name alphabetically.

Expected: 5 rows, sorted A-Z by last name.

```sql
-- Solution
SELECT FirstName, LastName, GPA
FROM Students
ORDER BY LastName ASC;
```

---

**Exercise 2 — WHERE filter**
Find all students with a GPA of 3.5 or higher.

Expected: Alice (3.8), Carol (3.9), Eve (3.5) — 3 rows.

```sql
-- Solution
SELECT FirstName, LastName, GPA
FROM Students
WHERE GPA >= 3.5
ORDER BY GPA DESC;
```

---

**Exercise 3 — COUNT and GROUP BY**
Count how many enrolments exist per course. Show the CourseId and the count.

Expected: 4 rows (one per course with at least one enrolment), with varying counts.

```sql
-- Solution
SELECT
    CourseId,
    COUNT(*) AS TotalEnrolments
FROM Enrolments
GROUP BY CourseId
ORDER BY CourseId;
```

---

**Exercise 4 — INNER JOIN**
Show each enrolment with the student's full name and the course title (not just IDs).

Expected: 9 rows showing names and course titles.

```sql
-- Solution
SELECT
    s.FirstName || ' ' || s.LastName AS StudentName,
    c.Title AS CourseName,
    e.Grade
FROM Enrolments e
INNER JOIN Students s ON e.StudentId = s.StudentId
INNER JOIN Courses  c ON e.CourseId  = c.CourseId
ORDER BY s.LastName, c.Title;
```

---

**Exercise 5 — AVG per group**
Find the average grade for each course. Show the course title and average grade, rounded to 1 decimal place. Sort by average grade descending.

```sql
-- Solution
SELECT
    c.Title,
    ROUND(AVG(e.Grade), 1) AS AverageGrade
FROM Enrolments e
INNER JOIN Courses c ON e.CourseId = c.CourseId
GROUP BY c.CourseId, c.Title
ORDER BY AverageGrade DESC;
```

---

**Exercise 6 — LEFT JOIN**
Show all students and how many courses each one is enrolled in. Include students with zero enrolments.

```sql
-- Solution
SELECT
    s.FirstName || ' ' || s.LastName AS StudentName,
    COUNT(e.EnrolmentId) AS CoursesEnrolled
FROM Students s
LEFT JOIN Enrolments e ON s.StudentId = e.StudentId
GROUP BY s.StudentId, s.FirstName, s.LastName
ORDER BY CoursesEnrolled DESC;
```

---

**Exercise 7 — Subquery**
Find all students whose GPA is above the class average. Show name and GPA.

```sql
-- Solution
SELECT FirstName, LastName, GPA
FROM Students
WHERE GPA > (SELECT AVG(GPA) FROM Students)
ORDER BY GPA DESC;
```

---

**Exercise 8 — UPDATE**
Carol received an award. Update her GPA to 4.0.

Then verify the change with a SELECT.

```sql
-- Solution
UPDATE Students
SET GPA = 4.0
WHERE Email = 'carol@uni.edu';

-- Verify
SELECT FirstName, GPA FROM Students WHERE Email = 'carol@uni.edu';
```

---

**Exercise 9 — HAVING**
Find courses where the average grade is below 85. Show course title and average grade.

```sql
-- Solution
SELECT
    c.Title,
    ROUND(AVG(e.Grade), 1) AS AverageGrade
FROM Enrolments e
INNER JOIN Courses c ON e.CourseId = c.CourseId
GROUP BY c.CourseId, c.Title
HAVING AVG(e.Grade) < 85;
```

---

**Exercise 10 — NULL handling**
Add a new student with no GPA yet (NULL). Then write a query to show all students, replacing NULL GPA with the text "Not yet assessed".

```sql
-- Setup
INSERT INTO Students (FirstName, LastName, Email)
VALUES ('Frank', 'Green', 'frank@uni.edu');  -- GPA omitted, defaults to NULL

-- Solution
SELECT
    FirstName,
    LastName,
    COALESCE(CAST(GPA AS TEXT), 'Not yet assessed') AS GPA
FROM Students;
```

---

**Exercise 11 — Top performers per course**
Find the highest-scoring student in each course. Show course title, student name, and their grade.

```sql
-- Solution (using subquery)
SELECT
    c.Title AS CourseName,
    s.FirstName || ' ' || s.LastName AS TopStudent,
    e.Grade AS TopGrade
FROM Enrolments e
INNER JOIN Courses  c ON e.CourseId  = c.CourseId
INNER JOIN Students s ON e.StudentId = s.StudentId
WHERE e.Grade = (
    SELECT MAX(e2.Grade)
    FROM Enrolments e2
    WHERE e2.CourseId = e.CourseId
)
ORDER BY c.Title;
```

---

**Exercise 12 — Pagination**
List all enrolments ordered by grade descending. Show page 2 (rows 4–6, zero-indexed = skip 3, take 3).

```sql
-- Solution
SELECT
    s.FirstName || ' ' || s.LastName AS StudentName,
    c.Title,
    e.Grade
FROM Enrolments e
INNER JOIN Students s ON e.StudentId = s.StudentId
INNER JOIN Courses  c ON e.CourseId  = c.CourseId
ORDER BY e.Grade DESC
LIMIT 3 OFFSET 3;
```

---

## Key Takeaways

- A relational database organises data into tables (rows and columns), just like a spreadsheet but with enforced rules.
- SQL is declarative: you say what you want and the database decides how to get it.
- `SELECT`, `FROM`, `WHERE`, `ORDER BY` are the building blocks of every query.
- `JOIN` links related tables together. `INNER JOIN` requires a match; `LEFT JOIN` keeps all rows from the left table.
- Aggregate functions (`COUNT`, `AVG`, `SUM`, `MAX`, `MIN`) collapse many rows into one. Use `GROUP BY` to aggregate per group, `HAVING` to filter those groups.
- Primary keys uniquely identify rows. Foreign keys enforce relationships between tables.
- `NULL` means "no value" — always use `IS NULL` and `IS NOT NULL`, never `= NULL`.
- Indexes speed up reads on frequently searched columns, at the cost of slightly slower writes.
- Every EF Core LINQ query compiles down to SQL. Understanding SQL helps you write better LINQ and debug slow queries.
- SQLite is a great practice tool: one file, no server, works on every platform.
