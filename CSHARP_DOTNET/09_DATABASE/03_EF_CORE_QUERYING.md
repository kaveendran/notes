# EF Core Querying

## LINQ with EF Core

Imagine you have a huge filing cabinet full of customer folders. You need to find all customers in London who spent more than £500 last year, sorted by surname. Without a system, you would open every drawer, read every folder, and manually filter. With an index system (like a well-run office), you go straight to the London drawer, check the spending tab, and extract the sorted list.

LINQ (Language Integrated Query) is your query language in C#. EF Core acts as the office manager: it takes your LINQ expression, translates it into SQL, sends it to the database (which uses its indexes), and brings back only the results you asked for. The key insight is that **the filtering happens in the database, not in C# memory**.

```csharp
// This looks like filtering in memory but it is NOT
// EF Core translates this to SQL and the database does the work
var result = await context.Students
    .Where(s => s.GPA > 3.5)         // WHERE GPA > 3.5
    .OrderBy(s => s.LastName)         // ORDER BY LastName
    .Select(s => new { s.FirstName, s.LastName, s.GPA })  // SELECT specific columns
    .ToListAsync();                   // Execute — materialise the results
```

---

## Project Setup

Continue with the School database from the previous file, or create a fresh project:

```bash
dotnet new console -n EFCoreQuerying
cd EFCoreQuerying
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet tool install --global dotnet-ef
```

Use the same `Student`, `Course`, `Enrolment` entities and `SchoolDbContext` from `02_EF_CORE_BASICS.md`.

---

## Core LINQ Operators

### Where — Filtering

```csharp
using var context = new SchoolDbContext(options);

// Single condition
var highGpa = await context.Students
    .Where(s => s.GPA > 3.5)
    .ToListAsync();

// Multiple conditions
var specificStudents = await context.Students
    .Where(s => s.GPA >= 3.0 && s.LastName.StartsWith("S"))
    .ToListAsync();

// Contains — translates to SQL IN or LIKE
var names = new[] { "Alice", "Carol" };
var namedStudents = await context.Students
    .Where(s => names.Contains(s.FirstName))  // WHERE FirstName IN ('Alice', 'Carol')
    .ToListAsync();
```

### Select — Projection

```csharp
// Select all columns (avoid in production — fetches more data than needed)
var allStudents = await context.Students.ToListAsync();

// Project to anonymous type (lightweight, good for one-off queries)
var names = await context.Students
    .Select(s => new { s.FirstName, s.LastName })  // SELECT FirstName, LastName
    .ToListAsync();

// Project to DTO (strongly typed — preferred in production code)
public record StudentSummaryDto(int Id, string FullName, double? GPA);

var summaries = await context.Students
    .Select(s => new StudentSummaryDto(
        s.StudentId,
        s.FirstName + " " + s.LastName,
        s.GPA
    ))
    .ToListAsync();
```

### OrderBy and ThenBy

```csharp
// Ascending (default)
var byLastName = await context.Students
    .OrderBy(s => s.LastName)
    .ToListAsync();

// Descending
var topStudents = await context.Students
    .OrderByDescending(s => s.GPA)
    .ToListAsync();

// Multiple sort keys
var sorted = await context.Students
    .OrderBy(s => s.LastName)        // primary sort
    .ThenBy(s => s.FirstName)        // secondary sort (when LastName ties)
    .ToListAsync();
```

---

## Include — Eager Loading (Preventing N+1)

### The N+1 Problem

Without `Include`, EF Core does NOT automatically load related entities. Consider this code:

```csharp
// BAD: N+1 query problem
var students = await context.Students.ToListAsync();  // 1 query

foreach (var student in students)
{
    // This fires a SEPARATE query for EACH student's enrolments!
    // 100 students = 101 queries (1 + 100)
    foreach (var enrolment in student.Enrolments)  // enrolments is null or empty here!
    {
        Console.WriteLine(enrolment.Grade);
    }
}
```

The enrolments collection is null (or empty) because EF Core did not load it. If you accidentally access it, you get empty results with no error message — a silent bug.

### The Fix: Include

```csharp
// GOOD: eager loading — one SQL query with a JOIN
var students = await context.Students
    .Include(s => s.Enrolments)     // also load each student's enrolments
    .ToListAsync();

// Now enrolments are populated
foreach (var student in students)
{
    Console.WriteLine($"{student.FirstName}: {student.Enrolments.Count} courses");
}

// The generated SQL uses a JOIN:
// SELECT s.*, e.*
// FROM Students s
// LEFT JOIN Enrolments e ON s.StudentId = e.StudentId
```

### ThenInclude — Nested Navigation

```csharp
// Load students → their enrolments → each enrolment's course
var students = await context.Students
    .Include(s => s.Enrolments)           // load enrolments
        .ThenInclude(e => e.Course)       // for each enrolment, also load the course
    .ToListAsync();

foreach (var student in students)
{
    foreach (var enrolment in student.Enrolments)
    {
        // Both enrolment AND enrolment.Course are now populated
        Console.WriteLine($"{student.FirstName} → {enrolment.Course.Title}: {enrolment.Grade}");
    }
}

// Multiple includes (different navigation paths)
var students2 = await context.Students
    .Include(s => s.Enrolments)
        .ThenInclude(e => e.Course)       // path 1: enrolments → courses
    .ToListAsync();
```

---

## AsNoTracking — Read-Only Queries

By default, EF Core tracks every entity it loads. Tracking means the change tracker watches for modifications so `SaveChanges` can detect what changed. This has a memory and CPU cost.

For read-only queries (reports, displaying data), disable tracking:

```csharp
// With tracking (default) — used when you intend to update entities
var student = await context.Students.FindAsync(1);
student.GPA = 4.0;
await context.SaveChangesAsync();  // change tracker detects GPA changed

// Without tracking — faster, less memory, cannot update
var students = await context.Students
    .AsNoTracking()
    .Where(s => s.GPA > 3.0)
    .ToListAsync();
// Modifying these entities and calling SaveChanges will do nothing

// Global: disable tracking for the entire context (for read-only services)
context.ChangeTracker.QueryTrackingBehavior = QueryTrackingBehavior.NoTracking;
```

**Rule of thumb:** Use `AsNoTracking()` whenever you are only reading data to display it (reports, API GET endpoints). Use tracking when you will modify and save the entity.

---

## FirstOrDefault vs SingleOrDefault

```csharp
// FirstOrDefault — returns the first matching row, or null if none
// Safe even if multiple rows match
var first = await context.Students
    .FirstOrDefaultAsync(s => s.GPA > 3.0);

// SingleOrDefault — returns the ONE matching row, or null if none
// THROWS an exception if more than one row matches
// Use when you know there should be exactly one result (e.g., by unique email)
var single = await context.Students
    .SingleOrDefaultAsync(s => s.Email == "alice@uni.edu");

// First — throws if NO match found (no "Default" fallback)
var mustExist = await context.Students.FirstAsync(s => s.StudentId == 1);

// Summary:
// FirstOrDefault  → 0 or more matches, return first or null — most common
// SingleOrDefault → exactly 0 or 1 match, throw if 2+ — use for unique columns
// First           → at least 1 match required, throw if 0 — use when absence is a bug
// Single          → exactly 1 match required, throw if 0 or 2+ — strict correctness
```

---

## Pagination with Skip and Take

```csharp
// Skip/Take implements pagination — maps to OFFSET/LIMIT in SQL
public async Task<List<StudentSummaryDto>> GetStudentsPageAsync(int page, int pageSize)
{
    // page is 1-based (page 1 = first page)
    var students = await context.Students
        .AsNoTracking()
        .OrderBy(s => s.LastName)                         // always ORDER BY when paginating
        .Skip((page - 1) * pageSize)                      // skip rows from previous pages
        .Take(pageSize)                                   // take only this page's rows
        .Select(s => new StudentSummaryDto(s.StudentId, s.FirstName + " " + s.LastName, s.GPA))
        .ToListAsync();

    return students;
}

// Get total count for "Page 2 of 5" display
public async Task<int> GetStudentCountAsync() =>
    await context.Students.CountAsync();

// Usage
var page1 = await GetStudentsPageAsync(page: 1, pageSize: 10);  // rows 1-10
var page2 = await GetStudentsPageAsync(page: 2, pageSize: 10);  // rows 11-20
```

---

## Projection to DTOs

Never return raw entity objects from your API. Use DTOs (Data Transfer Objects) to:
- Return only the data the caller needs
- Avoid exposing database IDs or sensitive fields
- Prevent infinite JSON serialisation loops (circular references)

```csharp
// DTOs (Data Transfer Objects)
public record StudentListDto(int Id, string FullName, double? GPA, int CourseCount);
public record CourseDetailDto(int Id, string Title, int Credits, List<string> StudentNames);

// Project to DTO in the query (efficient — SQL only fetches needed columns)
var students = await context.Students
    .AsNoTracking()
    .Select(s => new StudentListDto(
        s.StudentId,
        s.FirstName + " " + s.LastName,
        s.GPA,
        s.Enrolments.Count             // EF Core translates this to a subquery or JOIN
    ))
    .ToListAsync();

// Projection with nested data
var courses = await context.Courses
    .AsNoTracking()
    .Select(c => new CourseDetailDto(
        c.CourseId,
        c.Title,
        c.Credits,
        c.Enrolments
            .Select(e => e.Student.FirstName + " " + e.Student.LastName)
            .ToList()
    ))
    .ToListAsync();
```

---

## Raw SQL with FromSqlRaw

Sometimes you need to write SQL directly — for complex queries, stored procedures, or performance tuning. EF Core supports this while still mapping results to entities.

```csharp
// FromSqlRaw — write SQL, get entities back
// Parameters prevent SQL injection
var minGpa = 3.5;
var students = await context.Students
    .FromSqlRaw("SELECT * FROM Students WHERE GPA > {0}", minGpa)
    .AsNoTracking()
    .ToListAsync();

// Combine with LINQ — add further filtering and ordering in C#
var filtered = await context.Students
    .FromSqlRaw("SELECT * FROM Students WHERE GPA IS NOT NULL")
    .Where(s => s.GPA > 3.0)    // additional LINQ filter on top of SQL
    .OrderBy(s => s.LastName)
    .ToListAsync();

// ExecuteSqlRawAsync — for INSERT/UPDATE/DELETE that don't return entities
var rowsAffected = await context.Database.ExecuteSqlRawAsync(
    "UPDATE Students SET GPA = {0} WHERE StudentId = {1}",
    4.0, 1
);
Console.WriteLine($"{rowsAffected} rows updated");
```

---

## Transactions

By default, `SaveChanges` wraps all pending changes in a single transaction — either all succeed or all fail. For more complex scenarios (multiple `SaveChanges` calls), use explicit transactions.

```csharp
// Implicit transaction — all changes in one SaveChanges are atomic
context.Students.Add(new Student { ... });
context.Courses.Add(new Course { ... });
await context.SaveChangesAsync();  // both inserted or neither is

// Explicit transaction — group multiple SaveChanges calls
using var transaction = await context.Database.BeginTransactionAsync();
try
{
    var student = new Student { FirstName = "New", LastName = "Student", Email = "new@uni.edu" };
    context.Students.Add(student);
    await context.SaveChangesAsync();  // first save

    var enrolment = new Enrolment { StudentId = student.StudentId, CourseId = 1 };
    context.Enrolments.Add(enrolment);
    await context.SaveChangesAsync();  // second save

    await transaction.CommitAsync();  // commit both together
    Console.WriteLine("Transaction committed");
}
catch (Exception ex)
{
    await transaction.RollbackAsync();  // roll back both if anything fails
    Console.WriteLine($"Transaction rolled back: {ex.Message}");
    throw;
}
```

---

## Concurrency Tokens

Concurrency tokens prevent "last writer wins" bugs when two users edit the same record simultaneously.

```csharp
public class Student
{
    public int StudentId { get; set; }
    public string FirstName { get; set; } = string.Empty;
    public double? GPA { get; set; }

    // [Timestamp] is a row version — database updates it on every write
    // EF Core uses it to detect concurrent modifications
    [Timestamp]
    public byte[] RowVersion { get; set; } = null!;
}

// When two users update the same student:
// User A loads student (RowVersion = 1)
// User B loads student (RowVersion = 1)
// User A saves (RowVersion becomes 2)
// User B tries to save (their RowVersion = 1 no longer matches = conflict!)

try
{
    var student = await context.Students.FindAsync(1);
    student!.GPA = 4.0;
    await context.SaveChangesAsync();
}
catch (DbUpdateConcurrencyException ex)
{
    // Handle the conflict: reload and retry, or show error to user
    Console.WriteLine("This record was modified by someone else. Please reload and try again.");
    throw;
}
```

---

## Soft Delete Pattern

Instead of physically deleting rows, mark them as deleted. This preserves audit history and allows recovery.

```csharp
// Add to entities that support soft delete
public class Student
{
    public int    StudentId  { get; set; }
    public string FirstName  { get; set; } = string.Empty;
    public bool   IsDeleted  { get; set; } = false;  // soft delete flag
    public DateTime? DeletedAt { get; set; }
}

// Configure a global query filter — automatically applied to ALL queries
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // Every query on Students will automatically add WHERE IsDeleted = 0
    modelBuilder.Entity<Student>().HasQueryFilter(s => !s.IsDeleted);
}

// "Delete" by setting the flag (not a real database DELETE)
public async Task SoftDeleteStudentAsync(int studentId)
{
    var student = await context.Students.FindAsync(studentId);
    if (student is null) return;

    student.IsDeleted = true;
    student.DeletedAt = DateTime.UtcNow;
    await context.SaveChangesAsync();
    // Student is now invisible to all normal queries because of the global filter
}

// Access soft-deleted records by ignoring the global filter
var allIncludingDeleted = await context.Students
    .IgnoreQueryFilters()       // bypasses the HasQueryFilter
    .Where(s => s.IsDeleted)
    .ToListAsync();
```

---

## Reporting Queries

Complex aggregations and groupings — the kind of queries you would write in SQL reports.

```csharp
// Average GPA per enrolment year
var yearlyAverages = await context.Students
    .GroupBy(s => s.EnrolledAt.Year)
    .Select(g => new
    {
        Year       = g.Key,
        Count      = g.Count(),
        AverageGpa = g.Average(s => s.GPA ?? 0)
    })
    .OrderBy(r => r.Year)
    .ToListAsync();

// Students with their total course count and average grade
var studentReport = await context.Students
    .AsNoTracking()
    .Select(s => new
    {
        Name          = s.FirstName + " " + s.LastName,
        GPA           = s.GPA,
        CourseCount   = s.Enrolments.Count,
        AverageGrade  = s.Enrolments.Any()
                          ? s.Enrolments.Average(e => e.Grade ?? 0)
                          : (double?)null
    })
    .OrderByDescending(r => r.GPA)
    .ToListAsync();

foreach (var r in studentReport)
    Console.WriteLine($"{r.Name}: GPA {r.GPA}, {r.CourseCount} courses, avg grade {r.AverageGrade:F1}");
```

---

## Common Mistakes and How to Fix Them

### Mistake 1: Filtering after ToList (in-memory filtering)

```csharp
// BAD: loads ALL students into memory, then filters in C#
var students = await context.Students.ToListAsync();    // pulls 1 million rows
var filtered = students.Where(s => s.GPA > 3.5).ToList();  // filters in memory

// GOOD: filter in the database query — only matching rows come across the network
var filtered = await context.Students
    .Where(s => s.GPA > 3.5)
    .ToListAsync();
```

### Mistake 2: Forgetting to Include navigation properties

```csharp
// BAD: accessing navigation property that was not loaded
var student = await context.Students.FindAsync(1);
// student.Enrolments is empty (null in non-nullable context, empty list otherwise)
var count = student.Enrolments.Count;  // always 0 — silent bug

// GOOD: use Include
var student = await context.Students
    .Include(s => s.Enrolments)
    .FirstOrDefaultAsync(s => s.StudentId == 1);
var count = student!.Enrolments.Count;  // correct
```

### Mistake 3: Using Select with Include (the Include is ignored)

```csharp
// BAD: Include is ignored when you project with Select
var students = await context.Students
    .Include(s => s.Enrolments)       // this Include is IGNORED because of the Select below
    .Select(s => new { s.FirstName, EnrolmentCount = s.Enrolments.Count })
    .ToListAsync();

// GOOD: reference navigation properties directly in the Select — no Include needed
var students = await context.Students
    .Select(s => new { s.FirstName, EnrolmentCount = s.Enrolments.Count })
    .ToListAsync();
```

### Mistake 4: Not ordering before pagination

```csharp
// BAD: without OrderBy, pagination can return random/inconsistent pages
var page1 = await context.Students
    .Skip(0).Take(10).ToListAsync();  // undefined order — results may change each call

// GOOD: always OrderBy before Skip/Take
var page1 = await context.Students
    .OrderBy(s => s.StudentId)    // consistent, stable ordering
    .Skip(0).Take(10).ToListAsync();
```

---

## Exercises

---

**Exercise 1 — Basic projection**
Query all courses. Return only the title and credits as a list of anonymous objects. Print them.

```csharp
// Solution
using var context = new SchoolDbContext(options);
var courses = await context.Courses
    .AsNoTracking()
    .Select(c => new { c.Title, c.Credits })
    .OrderBy(c => c.Title)
    .ToListAsync();

foreach (var c in courses)
    Console.WriteLine($"{c.Title} — {c.Credits} credits");
```

---

**Exercise 2 — Include and ThenInclude**
Load all students with their enrolments and the course for each enrolment. Print each student's name and their enrolled course titles.

```csharp
// Solution
using var context = new SchoolDbContext(options);
var students = await context.Students
    .AsNoTracking()
    .Include(s => s.Enrolments)
        .ThenInclude(e => e.Course)
    .ToListAsync();

foreach (var s in students)
{
    var courseList = string.Join(", ", s.Enrolments.Select(e => e.Course.Title));
    Console.WriteLine($"{s.FirstName}: {(courseList.Length > 0 ? courseList : "no courses")}");
}
```

---

**Exercise 3 — DTO projection**
Define a `StudentReportDto` record. Query all students projecting into this DTO, including a count of their enrolments.

```csharp
// Solution
public record StudentReportDto(string FullName, double? GPA, int EnrolmentCount);

using var context = new SchoolDbContext(options);
var report = await context.Students
    .AsNoTracking()
    .Select(s => new StudentReportDto(
        s.FirstName + " " + s.LastName,
        s.GPA,
        s.Enrolments.Count
    ))
    .OrderByDescending(r => r.GPA)
    .ToListAsync();

foreach (var r in report)
    Console.WriteLine($"{r.FullName}: GPA={r.GPA}, Courses={r.EnrolmentCount}");
```

---

**Exercise 4 — Pagination**
Implement `GetStudentPageAsync(int page, int pageSize)` that returns paginated students sorted by last name. Test with page=1, pageSize=2 and page=2, pageSize=2.

```csharp
// Solution
async Task<List<Student>> GetStudentPageAsync(SchoolDbContext ctx, int page, int pageSize)
{
    return await ctx.Students
        .AsNoTracking()
        .OrderBy(s => s.LastName)
        .Skip((page - 1) * pageSize)
        .Take(pageSize)
        .ToListAsync();
}

using var context = new SchoolDbContext(options);
var page1 = await GetStudentPageAsync(context, 1, 2);
var page2 = await GetStudentPageAsync(context, 2, 2);
Console.WriteLine("Page 1: " + string.Join(", ", page1.Select(s => s.LastName)));
Console.WriteLine("Page 2: " + string.Join(", ", page2.Select(s => s.LastName)));
```

---

**Exercise 5 — AsNoTracking comparison**
Load 100 students twice: once with tracking and once with `AsNoTracking`. Use `Stopwatch` to measure which is faster.

```csharp
// Solution
using var context = new SchoolDbContext(options);

// Seed 100 students first
if (!await context.Students.AnyAsync())
{
    context.Students.AddRange(
        Enumerable.Range(1, 100).Select(i => new Student
        {
            FirstName = $"Student{i}",
            LastName  = $"Last{i}",
            Email     = $"student{i}@uni.edu",
            GPA       = 2.0 + (i % 20) * 0.1
        })
    );
    await context.SaveChangesAsync();
}

var sw = System.Diagnostics.Stopwatch.StartNew();
var tracked = await context.Students.ToListAsync();
sw.Stop();
Console.WriteLine($"With tracking: {sw.ElapsedMilliseconds}ms");

context.ChangeTracker.Clear();  // clear tracker between tests

sw.Restart();
var untracked = await context.Students.AsNoTracking().ToListAsync();
sw.Stop();
Console.WriteLine($"Without tracking: {sw.ElapsedMilliseconds}ms");
// AsNoTracking is typically faster, especially for large result sets
```

---

**Exercise 6 — Average grade per course (GroupBy)**
Group enrolments by course, calculate the average grade per course, return course title and average grade sorted descending.

```csharp
// Solution
using var context = new SchoolDbContext(options);
var averages = await context.Enrolments
    .AsNoTracking()
    .GroupBy(e => e.Course.Title)
    .Select(g => new
    {
        CourseName   = g.Key,
        AverageGrade = g.Average(e => e.Grade ?? 0)
    })
    .OrderByDescending(r => r.AverageGrade)
    .ToListAsync();

foreach (var a in averages)
    Console.WriteLine($"{a.CourseName}: {a.AverageGrade:F1}");
```

---

**Exercise 7 — Soft delete**
Add `IsDeleted` to the `Student` entity. Configure a global query filter. Soft-delete one student. Verify they no longer appear in normal queries, then use `IgnoreQueryFilters` to confirm they still exist in the database.

```csharp
// Solution (entity already has IsDeleted from earlier in this file)
// In SchoolDbContext.OnModelCreating:
// modelBuilder.Entity<Student>().HasQueryFilter(s => !s.IsDeleted);

using var context = new SchoolDbContext(options);

// Normal query — deleted students hidden
var visible = await context.Students.CountAsync();
Console.WriteLine($"Visible students: {visible}");

// Soft-delete one
var student = await context.Students.FirstAsync();
student.IsDeleted = true;
await context.SaveChangesAsync();

var afterDelete = await context.Students.CountAsync();
Console.WriteLine($"After soft-delete: {afterDelete}");  // one less

// IgnoreQueryFilters reveals the "deleted" student
var total = await context.Students.IgnoreQueryFilters().CountAsync();
Console.WriteLine($"Total including deleted: {total}");  // original count
```

---

**Exercise 8 — Raw SQL**
Use `FromSqlRaw` to query students with a GPA above a threshold passed as a parameter. Verify the parameter prevents SQL injection by using a `{0}` placeholder.

```csharp
// Solution
using var context = new SchoolDbContext(options);
double threshold = 3.5;

var students = await context.Students
    .FromSqlRaw("SELECT * FROM Students WHERE GPA > {0}", threshold)
    .AsNoTracking()
    .OrderByDescending(s => s.GPA)
    .ToListAsync();

Console.WriteLine($"Students with GPA > {threshold}:");
foreach (var s in students)
    Console.WriteLine($"  {s.FirstName}: {s.GPA}");
```

---

**Exercise 9 — Transaction**
Use an explicit transaction to enrol a new student in two courses atomically. If either insertion fails, roll back both.

```csharp
// Solution
using var context = new SchoolDbContext(options);
using var transaction = await context.Database.BeginTransactionAsync();
try
{
    var student = new Student
    {
        FirstName = "Frank", LastName = "Green", Email = "frank@uni.edu", GPA = 3.1
    };
    context.Students.Add(student);
    await context.SaveChangesAsync();

    // Get two courses to enrol in
    var courseIds = await context.Courses.Select(c => c.CourseId).Take(2).ToListAsync();

    context.Enrolments.AddRange(courseIds.Select(cId => new Enrolment
    {
        StudentId = student.StudentId,
        CourseId  = cId
    }));
    await context.SaveChangesAsync();

    await transaction.CommitAsync();
    Console.WriteLine($"Frank enrolled in {courseIds.Count} courses");
}
catch (Exception ex)
{
    await transaction.RollbackAsync();
    Console.WriteLine($"Rolled back: {ex.Message}");
}
```

---

**Exercise 10 — FirstOrDefault vs SingleOrDefault**
Demonstrate the difference: use `SingleOrDefaultAsync` on a unique email (should succeed), then on a non-unique column (should throw). Catch the exception.

```csharp
// Solution
using var context = new SchoolDbContext(options);

// SingleOrDefault on unique email — works correctly
var alice = await context.Students.SingleOrDefaultAsync(s => s.Email == "alice@uni.edu");
Console.WriteLine($"Found: {alice?.FirstName}");

// SingleOrDefault where multiple rows match — throws InvalidOperationException
try
{
    // Assume multiple students have GPA > 2.0
    var student = await context.Students.SingleOrDefaultAsync(s => s.GPA > 2.0);
    Console.WriteLine($"Found: {student?.FirstName}");
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"Error: {ex.Message}");
    // "Sequence contains more than one element"
    // Use FirstOrDefaultAsync when multiple matches are expected
}
```

---

**Exercise 11 — Complex reporting query**
Build a full report: for each course, show the title, number of enrolled students, and the name of the top-performing student.

```csharp
// Solution
using var context = new SchoolDbContext(options);
var report = await context.Courses
    .AsNoTracking()
    .Select(c => new
    {
        CourseName     = c.Title,
        StudentCount   = c.Enrolments.Count,
        TopStudent     = c.Enrolments
            .OrderByDescending(e => e.Grade)
            .Select(e => e.Student.FirstName + " " + e.Student.LastName)
            .FirstOrDefault() ?? "N/A",
        TopGrade       = c.Enrolments
            .OrderByDescending(e => e.Grade)
            .Select(e => e.Grade)
            .FirstOrDefault()
    })
    .OrderByDescending(r => r.StudentCount)
    .ToListAsync();

foreach (var r in report)
    Console.WriteLine($"{r.CourseName}: {r.StudentCount} students, top: {r.TopStudent} ({r.TopGrade:F1})");
```

---

**Exercise 12 — Concurrency token**
Add a `[Timestamp]` property to `Student`. Simulate a concurrency conflict by loading the same student in two contexts, updating both, and saving. Handle the `DbUpdateConcurrencyException`.

```csharp
// Solution
// First add to Student entity: [Timestamp] public byte[] RowVersion { get; set; } = null!;
// Create a new migration: dotnet ef migrations add AddRowVersion && dotnet ef database update

var options = /* your options */;

// Simulate two users loading the same student
using var ctx1 = new SchoolDbContext(options);
using var ctx2 = new SchoolDbContext(options);

var student1 = await ctx1.Students.FirstAsync();
var student2 = await ctx2.Students.FirstAsync(s => s.StudentId == student1.StudentId);

// User 1 saves first
student1.GPA = 3.0;
await ctx1.SaveChangesAsync();
Console.WriteLine("User 1 saved successfully");

// User 2 tries to save (their RowVersion is stale)
student2.GPA = 2.5;
try
{
    await ctx2.SaveChangesAsync();
}
catch (DbUpdateConcurrencyException ex)
{
    Console.WriteLine("Concurrency conflict detected!");
    Console.WriteLine("Reload and retry, or merge the changes.");
    // In a real app: reload current values, show both to user, let them decide
}
```

---

## Key Takeaways

- EF Core translates LINQ queries to SQL: the filtering, sorting, and projection happens in the database, not in C# memory. Never call `ToList()` before filtering.
- Always use `Include` to load related navigation properties. Forgetting it causes empty collections (the N+1 problem waiting to happen).
- Use `AsNoTracking()` for read-only queries: faster, less memory, no side effects.
- Project to DTOs with `Select`: fetch only the columns you need and avoid circular reference problems.
- `FirstOrDefault` is safe for zero-or-many matches. `SingleOrDefault` enforces uniqueness and throws if multiple rows match.
- Always `OrderBy` before `Skip`/`Take` for consistent pagination.
- Global query filters (`HasQueryFilter`) automate soft-delete and multi-tenancy filtering across all queries.
- Use explicit transactions when you need multiple `SaveChanges` calls to be atomic.
- Concurrency tokens (`[Timestamp]`) catch "last writer wins" bugs when multiple users edit the same data.
- `FromSqlRaw` lets you drop to raw SQL when LINQ is insufficient, while still getting type-safe entity results.
