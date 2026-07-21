# EF Core Basics

## What is an ORM?

Imagine you are a British tourist in Japan. You want to order food at a restaurant, but you speak only English and the menu is in Japanese. You hire a translator. The translator listens to you in English, converts your request to Japanese, gets the answer from the waiter, and gives it back to you in English. You never have to learn Japanese.

Entity Framework Core is that translator between your C# code and the database. You work with normal C# objects. EF Core converts your C# operations into SQL, sends them to the database, and maps the results back into C# objects. This is called an **Object-Relational Mapper (ORM)**.

| Without ORM | With EF Core ORM |
|---|---|
| Write SQL strings manually | Write C# LINQ queries |
| Map DataReader columns to properties by hand | EF Core maps automatically |
| Manage database connections manually | EF Core handles connection lifecycle |
| Write migration scripts manually | `dotnet ef migrations add` generates SQL |
| Risk SQL injection if not careful | Parameterized queries built-in |

---

## Code-First Approach

There are two ways to use EF Core:

- **Database-First**: the database already exists, generate C# classes from it.
- **Code-First**: write C# classes first, EF Core creates the database from them.

This guide uses Code-First. You write your C# model, run a command, and EF Core generates and runs the SQL `CREATE TABLE` statements for you. Whenever your model changes, you create a new "migration" and EF Core updates the database structure.

Think of migrations like version control for your database schema. Each migration is a commit that describes how the database changed.

---

## Project Setup

```bash
# Create a new console project (or use an existing Web API project)
dotnet new console -n SchoolApp
cd SchoolApp

# Install EF Core with SQLite provider
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
dotnet add package Microsoft.EntityFrameworkCore.Design  # needed for migrations

# Install the EF Core CLI tools globally (only needed once per machine)
dotnet tool install --global dotnet-ef

# Verify the tool is installed
dotnet ef --version
```

---

## Defining Entities (C# Classes)

An entity is a C# class that maps to a database table. By convention, EF Core maps:
- Class name → table name
- Property name → column name
- Property named `Id` or `[ClassName]Id` → primary key

```csharp
// Models/Student.cs
// This class will become the "Students" table in the database
public class Student
{
    // EF Core sees "StudentId" and automatically makes it the primary key
    public int StudentId { get; set; }

    // [Required] means NOT NULL in SQL
    // EF Core also infers this from non-nullable string in C# nullable context
    public string FirstName { get; set; } = string.Empty;
    public string LastName  { get; set; } = string.Empty;
    public string Email     { get; set; } = string.Empty;

    public double? GPA { get; set; }          // nullable double = column can be NULL

    public DateTime EnrolledAt { get; set; } = DateTime.UtcNow;

    // Navigation property — not a column, tells EF Core about the relationship
    // One student can be enrolled in many courses
    public ICollection<Enrolment> Enrolments { get; set; } = new List<Enrolment>();
}
```

```csharp
// Models/Course.cs
public class Course
{
    public int    CourseId    { get; set; }
    public string Title       { get; set; } = string.Empty;
    public int    Credits     { get; set; } = 3;
    public int    MaxStudents { get; set; } = 30;

    public ICollection<Enrolment> Enrolments { get; set; } = new List<Enrolment>();
}
```

```csharp
// Models/Enrolment.cs
// The junction table for the many-to-many relationship
public class Enrolment
{
    public int  EnrolmentId { get; set; }
    public int  StudentId   { get; set; }  // foreign key column
    public int  CourseId    { get; set; }  // foreign key column
    public double? Grade    { get; set; }

    // Navigation properties — EF Core uses these to load related objects
    public Student Student { get; set; } = null!;  // null! = "trust me, this won't be null"
    public Course  Course  { get; set; } = null!;
}
```

---

## Data Annotations

Data Annotations are attributes you place on your entity classes to configure EF Core behaviour and validation. They come from `System.ComponentModel.DataAnnotations`.

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

// [Table] overrides the default table name (EF Core would use "Products" by default)
[Table("Products")]
public class Product
{
    // [Key] explicitly marks the primary key (useful if the property is not named Id or ProductId)
    [Key]
    public int ProductId { get; set; }

    // [Required] = NOT NULL constraint; also used for model validation in ASP.NET Core
    [Required]
    // [MaxLength] limits the column size in the database — important for performance
    [MaxLength(200)]
    public string Name { get; set; } = string.Empty;

    // [Column] overrides the default column name
    [Column("UnitPrice")]
    public decimal Price { get; set; }

    // [Range] is a validation annotation (does NOT affect the database schema)
    [Range(0, 10000)]
    public decimal Price2 { get; set; }

    // [StringLength] works like MaxLength but also validates max length in input
    [StringLength(500)]
    public string? Description { get; set; }  // nullable = column allows NULL

    // [NotMapped] tells EF Core to ignore this property entirely
    [NotMapped]
    public string DisplayName => $"{Name} (${Price})";  // computed, not stored
}
```

---

## DbContext — The Gateway

DbContext is the central class in EF Core. It represents a session with the database. Think of it as the connection manager, change tracker, and query executor all in one.

Every DbContext has:
- `DbSet<T>` properties — one per entity, like a typed table accessor
- `OnConfiguring` — where you set the database provider and connection string
- `OnModelCreating` — where you can add configuration beyond what annotations provide

```csharp
// Data/SchoolDbContext.cs
using Microsoft.EntityFrameworkCore;

public class SchoolDbContext : DbContext
{
    // DbSet<T> exposes the Students table as a queryable C# collection
    public DbSet<Student>   Students   { get; set; }
    public DbSet<Course>    Courses    { get; set; }
    public DbSet<Enrolment> Enrolments { get; set; }

    // Constructor called when using dependency injection (covered later)
    public SchoolDbContext(DbContextOptions<SchoolDbContext> options)
        : base(options) { }

    // Fluent API configuration — more powerful than annotations, no coupling to EF Core
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Configure Student entity
        modelBuilder.Entity<Student>(entity =>
        {
            entity.HasIndex(s => s.Email).IsUnique();  // unique constraint on email

            entity.Property(s => s.FirstName).HasMaxLength(100).IsRequired();
            entity.Property(s => s.LastName ).HasMaxLength(100).IsRequired();
            entity.Property(s => s.Email    ).HasMaxLength(256).IsRequired();
        });

        // Configure the one-to-many relationship: Student -> Enrolments
        modelBuilder.Entity<Enrolment>(entity =>
        {
            entity.HasOne(e => e.Student)           // each enrolment has one student
                  .WithMany(s => s.Enrolments)       // each student has many enrolments
                  .HasForeignKey(e => e.StudentId)   // the FK column
                  .OnDelete(DeleteBehavior.Cascade); // delete enrolments when student is deleted

            entity.HasOne(e => e.Course)
                  .WithMany(c => c.Enrolments)
                  .HasForeignKey(e => e.CourseId)
                  .OnDelete(DeleteBehavior.Restrict); // prevent deleting a course with students
        });

        // Seed initial data (optional — embeds test data in migration)
        modelBuilder.Entity<Course>().HasData(
            new Course { CourseId = 1, Title = "Introduction to C#", Credits = 4, MaxStudents = 25 },
            new Course { CourseId = 2, Title = "Database Design",    Credits = 3, MaxStudents = 30 }
        );
    }
}
```

---

## Connection Strings

A connection string tells EF Core which database to use and how to connect to it.

```csharp
// appsettings.json (for ASP.NET Core apps)
// {
//   "ConnectionStrings": {
//     "DefaultConnection": "Data Source=school.db"
//   }
// }

// For a console app, configure directly:
// Program.cs
using Microsoft.EntityFrameworkCore;

var optionsBuilder = new DbContextOptionsBuilder<SchoolDbContext>();
optionsBuilder.UseSqlite("Data Source=school.db");  // creates school.db file in project folder

using var context = new SchoolDbContext(optionsBuilder.Build());
```

```csharp
// For ASP.NET Core, use Dependency Injection in Program.cs:
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<SchoolDbContext>(options =>
    options.UseSqlite(builder.Configuration.GetConnectionString("DefaultConnection"))
);
```

---

## Migrations

Migrations track changes to your database schema over time, like Git commits for your database structure.

```bash
# 1. Create your first migration (generates SQL from your entity classes)
dotnet ef migrations add InitialCreate

# This creates a Migrations/ folder with two files:
# - 20240401_InitialCreate.cs  (the migration code, up and down)
# - SchoolDbContextModelSnapshot.cs  (current model state)

# 2. Apply the migration to the database (runs the SQL CREATE TABLE statements)
dotnet ef database update

# 3. When you change your models, create another migration
dotnet ef migrations add AddGPAColumn

# 4. Apply it
dotnet ef database update

# 5. To roll back to a previous migration
dotnet ef database update InitialCreate

# 6. Remove the last migration (if you haven't applied it yet)
dotnet ef migrations remove

# 7. See what SQL a migration will run (without actually running it)
dotnet ef migrations script
```

### What a migration looks like

```csharp
// Migrations/20240401123456_InitialCreate.cs
// EF Core generates this — you rarely need to edit it
public partial class InitialCreate : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        // This runs when you apply the migration
        migrationBuilder.CreateTable(
            name: "Students",
            columns: table => new
            {
                StudentId  = table.Column<int>(nullable: false)
                                  .Annotation("Sqlite:Autoincrement", true),
                FirstName  = table.Column<string>(maxLength: 100, nullable: false),
                LastName   = table.Column<string>(maxLength: 100, nullable: false),
                Email      = table.Column<string>(maxLength: 256, nullable: false),
                GPA        = table.Column<double>(nullable: true),
                EnrolledAt = table.Column<DateTime>(nullable: false)
            },
            constraints: table =>
            {
                table.PrimaryKey("PK_Students", x => x.StudentId);
            });
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        // This runs when you roll back the migration
        migrationBuilder.DropTable(name: "Students");
    }
}
```

---

## Basic CRUD Operations

CRUD: Create, Read, Update, Delete — the four fundamental database operations.

### Create (INSERT)

```csharp
using var context = new SchoolDbContext(options);

// Create a new Student object
var student = new Student
{
    FirstName  = "Alice",
    LastName   = "Smith",
    Email      = "alice@uni.edu",
    GPA        = 3.8,
    EnrolledAt = DateTime.UtcNow
};

// Tell EF Core to track this object as "Added"
context.Students.Add(student);

// SaveChanges() sends the INSERT SQL to the database
// After this call, student.StudentId is populated with the auto-generated ID
await context.SaveChangesAsync();

Console.WriteLine($"Alice's new ID: {student.StudentId}");
// Output: Alice's new ID: 1
```

### Read (SELECT)

```csharp
// Find by primary key — most efficient, uses the primary key index
var student = await context.Students.FindAsync(1);
if (student is null)
{
    Console.WriteLine("Student not found");
    return;
}

// Get all students
var allStudents = await context.Students.ToListAsync();

// Filtered query — EF Core translates this to: SELECT * FROM Students WHERE GPA >= 3.5
var topStudents = await context.Students
    .Where(s => s.GPA >= 3.5)
    .OrderByDescending(s => s.GPA)
    .ToListAsync();

// First match (throws if none found)
var alice = await context.Students
    .FirstAsync(s => s.Email == "alice@uni.edu");

// First match or null (safe — returns null if not found)
var maybeAlice = await context.Students
    .FirstOrDefaultAsync(s => s.Email == "alice@uni.edu");
```

### Update (UPDATE)

```csharp
// Step 1: load the entity (EF Core starts tracking it)
var student = await context.Students.FindAsync(1);
if (student is null) return;

// Step 2: modify the property
// EF Core's change tracker notices the modification
student.GPA = 4.0;
student.FirstName = "Alicia";

// Step 3: SaveChanges sends only the changed columns to the database
// SQL generated: UPDATE Students SET GPA = 4.0, FirstName = 'Alicia' WHERE StudentId = 1
await context.SaveChangesAsync();
```

### Delete (DELETE)

```csharp
var student = await context.Students.FindAsync(1);
if (student is null) return;

// Mark entity for deletion
context.Students.Remove(student);

// SQL generated: DELETE FROM Students WHERE StudentId = 1
await context.SaveChangesAsync();
```

---

## Complete Console App Example

```csharp
// Program.cs — fully working example
using Microsoft.EntityFrameworkCore;

// Setup
var options = new DbContextOptionsBuilder<SchoolDbContext>()
    .UseSqlite("Data Source=school.db")
    .Options;

// Apply migrations programmatically (useful for development/testing)
using (var context = new SchoolDbContext(options))
{
    await context.Database.MigrateAsync();
}

// ---- CREATE ----
Console.WriteLine("=== Creating Students ===");
using (var context = new SchoolDbContext(options))
{
    var students = new[]
    {
        new Student { FirstName = "Alice", LastName = "Smith",  Email = "alice@uni.edu", GPA = 3.8 },
        new Student { FirstName = "Bob",   LastName = "Jones",  Email = "bob@uni.edu",   GPA = 3.2 },
        new Student { FirstName = "Carol", LastName = "White",  Email = "carol@uni.edu", GPA = 3.9 },
    };

    // AddRange adds multiple entities at once
    context.Students.AddRange(students);
    await context.SaveChangesAsync();
    Console.WriteLine($"Created {students.Length} students");
}

// ---- READ ----
Console.WriteLine("\n=== Reading Students ===");
using (var context = new SchoolDbContext(options))
{
    var topStudents = await context.Students
        .Where(s => s.GPA > 3.5)
        .OrderByDescending(s => s.GPA)
        .ToListAsync();

    foreach (var s in topStudents)
        Console.WriteLine($"  {s.FirstName} {s.LastName}: GPA {s.GPA}");
}

// ---- UPDATE ----
Console.WriteLine("\n=== Updating Carol's GPA ===");
using (var context = new SchoolDbContext(options))
{
    var carol = await context.Students
        .FirstOrDefaultAsync(s => s.Email == "carol@uni.edu");

    if (carol is not null)
    {
        carol.GPA = 4.0;
        await context.SaveChangesAsync();
        Console.WriteLine($"Carol's GPA updated to {carol.GPA}");
    }
}

// ---- DELETE ----
Console.WriteLine("\n=== Deleting Bob ===");
using (var context = new SchoolDbContext(options))
{
    var bob = await context.Students.FirstOrDefaultAsync(s => s.Email == "bob@uni.edu");
    if (bob is not null)
    {
        context.Students.Remove(bob);
        await context.SaveChangesAsync();
        Console.WriteLine("Bob removed");
    }
}

// ---- FINAL COUNT ----
using (var context = new SchoolDbContext(options))
{
    var count = await context.Students.CountAsync();
    Console.WriteLine($"\nTotal students remaining: {count}");
}
```

---

## Async vs Sync

Always prefer async methods in EF Core. The database call involves I/O (disk or network). Using async frees the thread while waiting for the database, allowing your app to handle other requests concurrently.

```csharp
// Synchronous — blocks the thread while waiting for the database
var students = context.Students.ToList();

// Asynchronous — releases the thread while waiting
var students = await context.Students.ToListAsync();

// Rule of thumb: if the method name ends in Async, use await
await context.SaveChangesAsync();          // not SaveChanges()
await context.Students.FirstOrDefaultAsync();  // not FirstOrDefault()
await context.Students.CountAsync();       // not Count()
await context.Database.MigrateAsync();     // not Migrate()
```

---

## Common Mistakes and How to Fix Them

### Mistake 1: Forgetting SaveChanges

```csharp
// Bug: changes are tracked but never sent to the database
context.Students.Add(new Student { FirstName = "Alice", ... });
// Missing: await context.SaveChangesAsync();
// The student is LOST when context is disposed

// Fix
context.Students.Add(new Student { FirstName = "Alice", ... });
await context.SaveChangesAsync();  // ALWAYS call this after mutations
```

### Mistake 2: Creating context without disposing

```csharp
// Bug: connection leak — context holds a database connection
var context = new SchoolDbContext(options);
var students = await context.Students.ToListAsync();
// context is never disposed — connection stays open

// Fix: always use 'using'
using var context = new SchoolDbContext(options);
var students = await context.Students.ToListAsync();
// context is automatically disposed at end of scope
```

### Mistake 3: Sharing a single DbContext across many operations

```csharp
// Bug: DbContext is not thread-safe. Sharing it causes race conditions.
// Also, the change tracker grows indefinitely.
public static SchoolDbContext SharedContext = new SchoolDbContext(options);  // BAD

// Fix: use a new (short-lived) context per operation
// In ASP.NET Core with DI, the context is scoped — a new instance per HTTP request
builder.Services.AddDbContext<SchoolDbContext>(...);  // Scoped by default — correct
```

### Mistake 4: Modifying an entity from a detached context

```csharp
Student student;
using (var context = new SchoolDbContext(options))
{
    student = await context.Students.FindAsync(1);
}
// Context is disposed here — student is now "detached"

// This won't work — the new context doesn't know about 'student'
using (var context = new SchoolDbContext(options))
{
    student.GPA = 4.0;
    await context.SaveChangesAsync();  // Nothing happens — change not detected
}

// Fix: attach the entity to the new context, or reload it
using (var context = new SchoolDbContext(options))
{
    var trackedStudent = await context.Students.FindAsync(student.StudentId);
    trackedStudent!.GPA = 4.0;
    await context.SaveChangesAsync();  // Works correctly
}
```

---

## Exercises

For each exercise, create a new `SchoolDbContext`, run the operation, then verify with a read query.

---

**Exercise 1 — Create the database**
Set up the entities (Student, Course, Enrolment) and DbContext from this file. Run migrations to create school.db.

Expected: no errors, school.db file created, three tables visible in DB Browser.

```bash
# Solution
dotnet ef migrations add InitialCreate
dotnet ef database update
```

---

**Exercise 2 — Add students**
Insert 5 students with varied GPAs. Use `AddRange` for efficiency.

```csharp
// Solution
using var context = new SchoolDbContext(options);
context.Students.AddRange(
    new Student { FirstName = "Alice", LastName = "Smith",  Email = "alice@uni.edu", GPA = 3.8 },
    new Student { FirstName = "Bob",   LastName = "Jones",  Email = "bob@uni.edu",   GPA = 3.2 },
    new Student { FirstName = "Carol", LastName = "White",  Email = "carol@uni.edu", GPA = 3.9 },
    new Student { FirstName = "David", LastName = "Brown",  Email = "david@uni.edu", GPA = 2.7 },
    new Student { FirstName = "Eve",   LastName = "Davis",  Email = "eve@uni.edu",   GPA = 3.5 }
);
await context.SaveChangesAsync();
```

---

**Exercise 3 — Find by primary key**
Retrieve the student with ID 1. Print their full name and GPA.

```csharp
// Solution
using var context = new SchoolDbContext(options);
var student = await context.Students.FindAsync(1);
if (student is not null)
    Console.WriteLine($"{student.FirstName} {student.LastName}: GPA {student.GPA}");
```

---

**Exercise 4 — Filter and sort**
Get all students with GPA between 3.0 and 3.9 (inclusive), sorted by GPA descending.

```csharp
// Solution
using var context = new SchoolDbContext(options);
var students = await context.Students
    .Where(s => s.GPA >= 3.0 && s.GPA <= 3.9)
    .OrderByDescending(s => s.GPA)
    .ToListAsync();

foreach (var s in students)
    Console.WriteLine($"{s.FirstName}: {s.GPA}");
```

---

**Exercise 5 — Add courses and enrolments**
Add 3 courses. Enrol Alice in all 3 courses, Bob in 2 courses, with grades.

```csharp
// Solution
using var context = new SchoolDbContext(options);

var courses = new[]
{
    new Course { Title = "C# Fundamentals", Credits = 4 },
    new Course { Title = "SQL Databases",   Credits = 3 },
    new Course { Title = "Web APIs",        Credits = 4 }
};
context.Courses.AddRange(courses);
await context.SaveChangesAsync();

var alice = await context.Students.FirstAsync(s => s.Email == "alice@uni.edu");
var bob   = await context.Students.FirstAsync(s => s.Email == "bob@uni.edu");

context.Enrolments.AddRange(
    new Enrolment { StudentId = alice.StudentId, CourseId = courses[0].CourseId, Grade = 92.0 },
    new Enrolment { StudentId = alice.StudentId, CourseId = courses[1].CourseId, Grade = 87.5 },
    new Enrolment { StudentId = alice.StudentId, CourseId = courses[2].CourseId, Grade = 95.0 },
    new Enrolment { StudentId = bob.StudentId,   CourseId = courses[0].CourseId, Grade = 78.0 },
    new Enrolment { StudentId = bob.StudentId,   CourseId = courses[2].CourseId, Grade = 82.0 }
);
await context.SaveChangesAsync();
Console.WriteLine("Enrolments added");
```

---

**Exercise 6 — Update a record**
Find Carol by email. Update her GPA to 4.0. Verify the change.

```csharp
// Solution
using var context = new SchoolDbContext(options);
var carol = await context.Students.FirstOrDefaultAsync(s => s.Email == "carol@uni.edu");
if (carol is null) { Console.WriteLine("Not found"); return; }

carol.GPA = 4.0;
await context.SaveChangesAsync();

// Verify
var updated = await context.Students.FindAsync(carol.StudentId);
Console.WriteLine($"Carol's GPA is now: {updated!.GPA}");  // 4.0
```

---

**Exercise 7 — Delete a record**
Delete David from the database. Print the student count before and after.

```csharp
// Solution
using var context = new SchoolDbContext(options);

var before = await context.Students.CountAsync();
Console.WriteLine($"Before: {before} students");

var david = await context.Students.FirstOrDefaultAsync(s => s.Email == "david@uni.edu");
if (david is not null)
{
    context.Students.Remove(david);
    await context.SaveChangesAsync();
}

var after = await context.Students.CountAsync();
Console.WriteLine($"After: {after} students");  // one fewer
```

---

**Exercise 8 — Count and average**
Print the total number of students and their average GPA.

```csharp
// Solution
using var context = new SchoolDbContext(options);
var count   = await context.Students.CountAsync();
var avgGpa  = await context.Students.AverageAsync(s => s.GPA ?? 0);
Console.WriteLine($"Students: {count}, Average GPA: {avgGpa:F2}");
```

---

**Exercise 9 — Add a new column via migration**
Add a `PhoneNumber` property (nullable string) to the Student entity. Create and apply a migration.

```csharp
// Solution — add to Student.cs
[MaxLength(20)]
public string? PhoneNumber { get; set; }
```

```bash
dotnet ef migrations add AddPhoneNumber
dotnet ef database update
```

---

**Exercise 10 — Seed data**
Add seed data in `OnModelCreating` to pre-populate 2 courses. Drop and recreate the database to see the seed data applied.

```csharp
// Solution — in OnModelCreating
modelBuilder.Entity<Course>().HasData(
    new Course { CourseId = 1, Title = "Intro to Programming", Credits = 3 },
    new Course { CourseId = 2, Title = "Advanced C#",          Credits = 4 }
);
```

```bash
dotnet ef migrations add SeedCourses
dotnet ef database update
```

---

**Exercise 11 — FirstOrDefault vs Find**
Explain the difference between `FindAsync(id)` and `FirstOrDefaultAsync(s => s.StudentId == id)`. When should you use each?

```csharp
// Solution — explanation:
// FindAsync checks the DbContext's change tracker first (in-memory cache),
// then queries the database only if not already loaded.
// It is the most efficient way to retrieve by primary key.

// FirstOrDefaultAsync always goes to the database.
// Use it when searching by a non-primary-key column.

// By primary key — use Find
var byKey = await context.Students.FindAsync(1);

// By email (not primary key) — use FirstOrDefault
var byEmail = await context.Students.FirstOrDefaultAsync(s => s.Email == "alice@uni.edu");
```

---

**Exercise 12 — Connection string from configuration**
Set up an ASP.NET Core Web API that reads the connection string from `appsettings.json`.

```json
// appsettings.json
{
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=school.db"
  }
}
```

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

// Solution
builder.Services.AddDbContext<SchoolDbContext>(options =>
    options.UseSqlite(
        builder.Configuration.GetConnectionString("DefaultConnection")
    )
);

var app = builder.Build();

// Apply migrations automatically on startup (useful for development)
using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<SchoolDbContext>();
    await db.Database.MigrateAsync();
}

app.Run();
```

---

## Key Takeaways

- EF Core is an ORM: it translates between C# objects and SQL, so you work in C# instead of writing SQL strings manually.
- Code-First means you write C# entity classes first and EF Core creates the database schema from them.
- `DbContext` is the central class: it holds `DbSet<T>` properties (one per table) and manages the connection and change tracking.
- Data Annotations (`[Required]`, `[MaxLength]`, `[Key]`) configure column constraints directly on entity properties.
- Migrations track schema changes over time: `dotnet ef migrations add` creates the migration, `dotnet ef database update` applies it.
- CRUD operations follow the same pattern: load entity → modify → call `SaveChangesAsync()`.
- Always use `async` methods (`ToListAsync`, `SaveChangesAsync`) to avoid blocking threads.
- Use `FindAsync` for primary key lookups (it checks the cache first), and `FirstOrDefaultAsync` for other searches.
- Always dispose `DbContext` with `using` or let the DI container manage its lifetime.
- In ASP.NET Core, register `DbContext` with `AddDbContext` — the DI container creates and disposes it per HTTP request automatically.
