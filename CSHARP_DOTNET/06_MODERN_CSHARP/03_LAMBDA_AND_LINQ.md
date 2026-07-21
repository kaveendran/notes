# Lambda Expressions and LINQ

## Lambda Expressions

### The Evolution of Passing Behavior

Let's watch how code evolved over time for the simple task of "pass a method that doubles a number."

**Step 1: Named method (classic approach)**

```csharp
// A full named method
static int Double(int x)
{
    return x * 2;
}

// Use it by name
Func<int, int> transform = Double;
Console.WriteLine(transform(5)); // 10
```

**Step 2: Anonymous method (C# 2.0)**

```csharp
// Create a method inline without giving it a name
Func<int, int> transform = delegate(int x)
{
    return x * 2;
};
Console.WriteLine(transform(5)); // 10
```

**Step 3: Lambda expression (C# 3.0 — modern)**

```csharp
// The cleanest form — parameters => expression
Func<int, int> transform = x => x * 2;
Console.WriteLine(transform(5)); // 10
```

The lambda is the modern, preferred approach. Everything before it still works, but you'll write lambdas constantly.

---

## Lambda Syntax

```csharp
// Syntax: (parameters) => expression or { statements }

// No parameters
Action greet = () => Console.WriteLine("Hello!");

// One parameter (parentheses optional for single param)
Func<int, int> square = x => x * x;
Func<string, int> getLength = s => s.Length;

// One parameter with explicit type
Func<int, bool> isPositive = (int n) => n > 0;

// Multiple parameters (parentheses required)
Func<int, int, int> add = (a, b) => a + b;
Func<string, string, bool> startsWith = (s, prefix) => s.StartsWith(prefix);

// Block body (when you need multiple statements)
Func<int, string> classify = n =>
{
    if (n < 0) return "negative";
    if (n == 0) return "zero";
    return "positive";
};

Console.WriteLine(classify(-5));  // negative
Console.WriteLine(classify(0));   // zero
Console.WriteLine(classify(3));   // positive
```

> **What do you think happens?** Can a lambda access variables from the surrounding scope?
>
> **Answer:** Yes! Lambdas can "capture" variables from their enclosing scope. This is called a **closure**.

```csharp
int multiplier = 3; // Outer variable

Func<int, int> multiplyBy = x => x * multiplier; // 'multiplier' is captured

Console.WriteLine(multiplyBy(4));  // 12
Console.WriteLine(multiplyBy(10)); // 30

multiplier = 5; // Change the outer variable
Console.WriteLine(multiplyBy(4));  // 20 — lambda sees the new value!
```

---

## LINQ — Language Integrated Query

LINQ (Language Integrated Query) is one of the most powerful features in C#. It lets you query and transform collections with a clean, readable syntax.

Without LINQ, processing a list looked like this:

```csharp
// WITHOUT LINQ — filter and transform manually
List<int> numbers = new List<int> { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

List<int> evens = new List<int>();
foreach (int n in numbers)
{
    if (n % 2 == 0)
        evens.Add(n);
}

List<int> doubled = new List<int>();
foreach (int n in evens)
{
    doubled.Add(n * 2);
}
// doubled = [4, 8, 12, 16, 20]
```

With LINQ:

```csharp
// WITH LINQ — clean, readable, chainable
var result = numbers
    .Where(n => n % 2 == 0)  // Filter: evens only
    .Select(n => n * 2);     // Transform: double each

// [4, 8, 12, 16, 20]
```

LINQ works on ANY collection that implements `IEnumerable<T>` — lists, arrays, dictionaries, strings, files lines, database results, and more.

---

## Two Syntax Styles

LINQ has two equivalent syntaxes. They produce the same result.

**Method syntax** (preferred by most C# developers):

```csharp
var result = numbers
    .Where(n => n > 5)
    .OrderBy(n => n)
    .Select(n => n * 10);
```

**Query syntax** (looks more like SQL):

```csharp
var result = from n in numbers
             where n > 5
             orderby n
             select n * 10;
```

Both produce the same result. We'll focus on **method syntax** as it's more commonly used and more powerful (all LINQ methods are available, not just the SQL-like ones).

---

## Core LINQ Methods

Let's learn each method with clear examples. We'll use this dataset:

```csharp
// Sample data we'll use throughout
var numbers = new List<int> { 5, 3, 8, 1, 9, 2, 7, 4, 6, 10 };

class Student
{
    public string Name { get; set; }
    public double GPA { get; set; }
    public string Major { get; set; }
    public int Year { get; set; }
}

var students = new List<Student>
{
    new Student { Name = "Alice",  GPA = 3.9, Major = "CS",      Year = 3 },
    new Student { Name = "Bob",    GPA = 2.8, Major = "Math",    Year = 2 },
    new Student { Name = "Carol",  GPA = 3.5, Major = "CS",      Year = 4 },
    new Student { Name = "Dave",   GPA = 3.1, Major = "Physics", Year = 1 },
    new Student { Name = "Eve",    GPA = 3.7, Major = "CS",      Year = 2 },
    new Student { Name = "Frank",  GPA = 2.5, Major = "Math",    Year = 3 },
    new Student { Name = "Grace",  GPA = 4.0, Major = "CS",      Year = 4 },
    new Student { Name = "Henry",  GPA = 3.3, Major = "Physics", Year = 1 },
};
```

### `Where` — Filter

```csharp
// Keep only elements that match the condition
var highGPA = students.Where(s => s.GPA >= 3.5);
// Alice(3.9), Carol(3.5), Eve(3.7), Grace(4.0)

var csStudents = students.Where(s => s.Major == "CS");
// Alice, Carol, Eve, Grace

var numbersOver5 = numbers.Where(n => n > 5);
// 8, 9, 7, 6, 10
```

### `Select` — Transform

```csharp
// Project each element to a new form
var names = students.Select(s => s.Name);
// Alice, Bob, Carol, Dave, Eve, Frank, Grace, Henry

var gpas = students.Select(s => s.GPA);
// 3.9, 2.8, 3.5, ...

// Select to an anonymous type (creates a new object with chosen fields)
var summary = students.Select(s => new { s.Name, s.GPA, s.Major });
foreach (var item in summary)
    Console.WriteLine($"{item.Name}: {item.GPA} ({item.Major})");

// Select with transformation
var doubled = numbers.Select(n => n * 2);
// 10, 6, 16, 2, 18, 4, 14, 8, 12, 20
```

### `OrderBy` and `OrderByDescending` — Sort

```csharp
// Sort ascending by GPA
var byGPA = students.OrderBy(s => s.GPA);
// Frank(2.5), Bob(2.8), Dave(3.1), Henry(3.3), Carol(3.5), Eve(3.7), Alice(3.9), Grace(4.0)

// Sort descending
var topFirst = students.OrderByDescending(s => s.GPA);
// Grace(4.0), Alice(3.9), Eve(3.7), ...

// Sort by name alphabetically
var byName = students.OrderBy(s => s.Name);
// Alice, Bob, Carol, Dave, ...

// Multi-level sort: primary and secondary
var sorted = students
    .OrderBy(s => s.Major)      // First: by major alphabetically
    .ThenByDescending(s => s.GPA); // Then: by GPA descending within each major
```

### `First`, `FirstOrDefault`, `Single`, `SingleOrDefault`

```csharp
// First: returns first matching element. Throws if none found.
var topStudent = students.First(s => s.GPA == 4.0);
Console.WriteLine(topStudent.Name); // Grace

// FirstOrDefault: returns first matching or null/default if none
Student? unknown = students.FirstOrDefault(s => s.Name == "Unknown");
Console.WriteLine(unknown == null); // True — no such student, no exception

// Single: returns the ONE matching element. Throws if 0 or 2+ found.
var grace = students.Single(s => s.Name == "Grace");

// SingleOrDefault: returns one match or null/default. Throws if 2+ found.
var maybeGrace = students.SingleOrDefault(s => s.Name == "Grace");
```

### `Count`, `Sum`, `Average`, `Min`, `Max`

```csharp
int totalStudents = students.Count();                         // 8
int csCount = students.Count(s => s.Major == "CS");          // 4
double sumGPA = students.Sum(s => s.GPA);                    // 27.8
double avgGPA = students.Average(s => s.GPA);                // 3.475
double minGPA = students.Min(s => s.GPA);                    // 2.5
double maxGPA = students.Max(s => s.GPA);                    // 4.0

// On number collections
int sum = numbers.Sum();      // 55
double avg = numbers.Average(); // 5.5
int max = numbers.Max();        // 10
int min = numbers.Min();        // 1
```

### `Any` and `All`

```csharp
// Any: is there at least one element that matches?
bool hasHonors = students.Any(s => s.GPA >= 3.9); // True (Alice and Grace)
bool isEmpty = students.Any(); // True — the list is not empty

// All: do ALL elements match?
bool allPassingGPA = students.All(s => s.GPA >= 2.0);  // True
bool allHighGPA = students.All(s => s.GPA >= 3.5);     // False (Bob and Frank fail)
```

### `Take` and `Skip`

```csharp
var sorted = students.OrderByDescending(s => s.GPA);

// Take: get the first N elements
var top3 = sorted.Take(3); // Top 3 students by GPA

// Skip: skip the first N elements
var allButTop3 = sorted.Skip(3); // Everyone after the top 3

// Pagination: page 2 of 3-per-page results
int pageSize = 3;
int pageNumber = 2;
var page2 = sorted.Skip((pageNumber - 1) * pageSize).Take(pageSize);

// TakeLast and SkipLast (.NET 6+)
var bottom2 = sorted.TakeLast(2); // 2 students with lowest GPA
```

### `GroupBy` — Group Elements

```csharp
// Group students by their major
var byMajor = students.GroupBy(s => s.Major);

foreach (var group in byMajor)
{
    // group.Key = the major name
    // group = the students in this major
    Console.WriteLine($"\n{group.Key} ({group.Count()} students):");
    foreach (var student in group.OrderByDescending(s => s.GPA))
        Console.WriteLine($"  {student.Name}: GPA {student.GPA}");
}

// Useful: group then aggregate
var majorStats = students
    .GroupBy(s => s.Major)
    .Select(g => new
    {
        Major = g.Key,
        Count = g.Count(),
        AverageGPA = g.Average(s => s.GPA),
        TopStudent = g.OrderByDescending(s => s.GPA).First().Name
    });

foreach (var stat in majorStats.OrderBy(s => s.Major))
    Console.WriteLine($"{stat.Major}: {stat.Count} students, avg GPA {stat.AverageGPA:F2}, top: {stat.TopStudent}");
```

### `ToList`, `ToArray`, `ToDictionary`

```csharp
// LINQ chains are lazy (not evaluated until you iterate)
// ToList/ToArray forces evaluation and stores results

// ToList
List<string> namesList = students
    .Where(s => s.GPA >= 3.5)
    .Select(s => s.Name)
    .OrderBy(s => s)
    .ToList();

// ToArray
string[] namesArray = students
    .Select(s => s.Name)
    .ToArray();

// ToDictionary — create a dictionary from a sequence
// Key selector and value selector
Dictionary<string, double> gpaLookup = students
    .ToDictionary(s => s.Name, s => s.GPA);

Console.WriteLine(gpaLookup["Alice"]); // 3.9
Console.WriteLine(gpaLookup["Frank"]); // 2.5
```

### `Distinct`, `Union`, `Intersect`, `Except`

```csharp
// Distinct: remove duplicates
int[] withDups = { 1, 2, 2, 3, 3, 3, 4 };
var unique = withDups.Distinct(); // 1, 2, 3, 4

// Get unique majors
var uniqueMajors = students.Select(s => s.Major).Distinct().OrderBy(m => m);
// CS, Math, Physics

// Set operations
int[] setA = { 1, 2, 3, 4, 5 };
int[] setB = { 3, 4, 5, 6, 7 };

var union     = setA.Union(setB);      // 1,2,3,4,5,6,7 — all unique elements
var intersect = setA.Intersect(setB);  // 3,4,5 — common elements
var except    = setA.Except(setB);     // 1,2 — in A but not B
```

### `SelectMany` — Flatten Nested Collections

```csharp
// When each item contains a collection, SelectMany flattens it
class Course { public string Name; public List<string> Students; }

var courses = new List<Course>
{
    new Course { Name = "Math", Students = new List<string> { "Alice", "Bob" } },
    new Course { Name = "CS",   Students = new List<string> { "Bob", "Carol", "Dave" } },
};

// SelectMany: get ALL student names across all courses
var allStudents = courses.SelectMany(c => c.Students);
// Alice, Bob, Bob, Carol, Dave (with duplicates)

var uniqueStudents = courses.SelectMany(c => c.Students).Distinct();
// Alice, Bob, Carol, Dave
```

---

## Chaining LINQ — The Real Power

The real power comes from chaining operations:

```csharp
// "Find the top 3 CS students by GPA, return their names in a formatted string"
var result = students
    .Where(s => s.Major == "CS")                    // Filter: CS only
    .OrderByDescending(s => s.GPA)                  // Sort: highest GPA first
    .Take(3)                                         // Take: just top 3
    .Select(s => $"{s.Name} ({s.GPA:F1})")          // Transform: format as string
    .ToList();                                       // Materialize

Console.WriteLine(string.Join(", ", result));
// Grace (4.0), Alice (3.9), Eve (3.7)
```

---

## LINQ on Complex Objects

```csharp
class Product
{
    public string Name { get; set; }
    public string Category { get; set; }
    public decimal Price { get; set; }
    public int StockCount { get; set; }
    public bool IsAvailable { get; set; }
}

var products = new List<Product>
{
    new Product { Name = "Laptop",    Category = "Electronics", Price = 999m,  StockCount = 15, IsAvailable = true  },
    new Product { Name = "Mouse",     Category = "Electronics", Price = 25m,   StockCount = 100, IsAvailable = true  },
    new Product { Name = "Desk",      Category = "Furniture",   Price = 299m,  StockCount = 5,  IsAvailable = true  },
    new Product { Name = "Chair",     Category = "Furniture",   Price = 199m,  StockCount = 8,  IsAvailable = true  },
    new Product { Name = "Headphones",Category = "Electronics", Price = 79m,   StockCount = 0,  IsAvailable = false },
    new Product { Name = "Bookshelf", Category = "Furniture",   Price = 149m,  StockCount = 3,  IsAvailable = true  },
    new Product { Name = "Webcam",    Category = "Electronics", Price = 49m,   StockCount = 25, IsAvailable = true  },
};

// Available electronics under $100, sorted by price
var affordableElectronics = products
    .Where(p => p.Category == "Electronics" && p.IsAvailable && p.Price < 100)
    .OrderBy(p => p.Price)
    .Select(p => $"{p.Name}: {p.Price:C}");

foreach (var item in affordableElectronics)
    Console.WriteLine(item);
// Webcam: $49.00
// Mouse: $25.00 — wait, should be sorted ascending so: Mouse, Webcam

// Total inventory value by category
var inventoryValue = products
    .Where(p => p.IsAvailable)
    .GroupBy(p => p.Category)
    .Select(g => new
    {
        Category = g.Key,
        TotalValue = g.Sum(p => p.Price * p.StockCount),
        ItemCount = g.Count()
    })
    .OrderByDescending(x => x.TotalValue);

foreach (var cat in inventoryValue)
    Console.WriteLine($"{cat.Category}: {cat.TotalValue:C} ({cat.ItemCount} products)");
```

---

## Try It — Exercises

---

### Exercise 1 — LINQ on Numbers

**Goal:** Given `int[] nums = {15, 3, 9, 22, 7, 18, 1, 14, 6, 25}`, use LINQ to find: (a) numbers > 10, (b) even numbers sorted descending, (c) sum of odd numbers, (d) count of numbers divisible by 3.

**Solution:**

```csharp
int[] nums = { 15, 3, 9, 22, 7, 18, 1, 14, 6, 25 };

// a) Numbers > 10
var over10 = nums.Where(n => n > 10).ToList();
Console.WriteLine($"Over 10: {string.Join(", ", over10)}");
// 15, 22, 18, 14, 25

// b) Even numbers sorted descending
var evensDesc = nums.Where(n => n % 2 == 0).OrderByDescending(n => n).ToList();
Console.WriteLine($"Evens desc: {string.Join(", ", evensDesc)}");
// 22, 18, 14, 6

// c) Sum of odd numbers
int oddSum = nums.Where(n => n % 2 != 0).Sum();
Console.WriteLine($"Sum of odds: {oddSum}"); // 15+3+9+7+1+25 = 60

// d) Count divisible by 3
int divisibleBy3 = nums.Count(n => n % 3 == 0);
Console.WriteLine($"Divisible by 3: {divisibleBy3}"); // 15, 3, 9, 18, 6 = 5
```

---

### Exercise 2 — Student Grade Analysis

**Goal:** Given a list of students with names and scores (0-100), find: top scorer, average score, students who passed (>=60), students grouped by grade (A/B/C/D/F).

**Solution:**

```csharp
var students = new List<(string Name, int Score)>
{
    ("Alice", 92), ("Bob", 58), ("Carol", 75), ("Dave", 83),
    ("Eve", 67), ("Frank", 45), ("Grace", 95), ("Henry", 71),
    ("Ivan", 88), ("Julia", 62)
};

// Top scorer
var top = students.OrderByDescending(s => s.Score).First();
Console.WriteLine($"Top scorer: {top.Name} ({top.Score})"); // Grace (95)

// Average
double avg = students.Average(s => s.Score);
Console.WriteLine($"Average: {avg:F1}"); // 73.6

// Passed
var passed = students.Where(s => s.Score >= 60).Select(s => s.Name).ToList();
Console.WriteLine($"Passed: {string.Join(", ", passed)}");

// Group by grade
string GetGrade(int score) => score switch
{
    >= 90 => "A",
    >= 80 => "B",
    >= 70 => "C",
    >= 60 => "D",
    _ => "F"
};

var byGrade = students
    .GroupBy(s => GetGrade(s.Score))
    .OrderBy(g => g.Key);

foreach (var group in byGrade)
{
    var names = string.Join(", ", group.Select(s => s.Name));
    Console.WriteLine($"  {group.Key}: {names}");
}
```

---

### Exercise 3 — Product Inventory Queries

**Goal:** Create a product list with Name, Category, Price, Stock. Answer: most expensive in each category, products out of stock, total inventory value, cheapest available product.

**Solution:**

```csharp
var products = new List<(string Name, string Cat, decimal Price, int Stock)>
{
    ("Widget",  "Tools",       9.99m,  50),
    ("Gadget",  "Electronics", 49.99m, 0),
    ("Doohickey","Tools",      3.49m,  100),
    ("Thingamajig","Electronics", 99.99m, 12),
    ("Whatchamacallit","Misc", 14.99m, 5),
    ("Gizmo",   "Electronics", 29.99m, 30),
    ("Thingy",  "Tools",       6.99m,  0),
    ("Doodad",  "Misc",        19.99m, 20),
};

// Most expensive in each category
var mostExpensive = products
    .GroupBy(p => p.Cat)
    .Select(g => new {
        Category = g.Key,
        Product = g.OrderByDescending(p => p.Price).First()
    });

Console.WriteLine("Most expensive per category:");
foreach (var item in mostExpensive.OrderBy(x => x.Category))
    Console.WriteLine($"  {item.Category}: {item.Product.Name} ({item.Product.Price:C})");

// Out of stock
var outOfStock = products.Where(p => p.Stock == 0).Select(p => p.Name);
Console.WriteLine($"\nOut of stock: {string.Join(", ", outOfStock)}");

// Total inventory value
decimal totalValue = products.Sum(p => p.Price * p.Stock);
Console.WriteLine($"\nTotal inventory value: {totalValue:C}");

// Cheapest available
var cheapest = products
    .Where(p => p.Stock > 0)
    .OrderBy(p => p.Price)
    .First();
Console.WriteLine($"\nCheapest available: {cheapest.Name} ({cheapest.Price:C})");
```

---

### Exercise 4 — Text Statistics with LINQ

**Goal:** Given a paragraph of text, use LINQ to find: word count, unique words, most common word, words longer than 5 chars, average word length.

**Solution:**

```csharp
string text = "the quick brown fox jumps over the lazy dog the fox was very quick and the dog was very lazy";

// Split into words
string[] words = text.Split(' ');

// Word count
int wordCount = words.Length;
Console.WriteLine($"Word count: {wordCount}"); // 20

// Unique words
var unique = words.Distinct().OrderBy(w => w).ToList();
Console.WriteLine($"Unique words: {unique.Count}"); // 11

// Most common word
var mostCommon = words
    .GroupBy(w => w)
    .OrderByDescending(g => g.Count())
    .First();
Console.WriteLine($"Most common: '{mostCommon.Key}' ({mostCommon.Count()} times)"); // 'the' (4)

// Words longer than 5 chars
var longWords = words.Where(w => w.Length > 5).Distinct().OrderBy(w => w);
Console.WriteLine($"Long words: {string.Join(", ", longWords)}"); // 'jumps', 'quick'

// Average word length
double avgLen = words.Average(w => w.Length);
Console.WriteLine($"Avg word length: {avgLen:F1}"); // ~3.7
```

---

### Exercise 5 — Chained LINQ Pipeline

**Goal:** Create a list of 20 random integers (1-100). Using a single LINQ chain, find the sum of the squares of the top 5 even numbers.

**Solution:**

```csharp
var random = new Random(42); // Seed for reproducibility
int[] nums = Enumerable.Range(1, 20).Select(_ => random.Next(1, 101)).ToArray();

Console.WriteLine($"Numbers: {string.Join(", ", nums)}");

int result = nums
    .Where(n => n % 2 == 0)         // Filter: even only
    .OrderByDescending(n => n)       // Sort: largest first
    .Take(5)                         // Take: top 5
    .Select(n => n * n)              // Transform: square each
    .Sum();                          // Aggregate: sum all

Console.WriteLine($"Sum of squares of top 5 evens: {result}");
```

---

### Exercise 6 — GroupBy Analysis

**Goal:** Create an order list with CustomerName, Product, Amount. Group by customer and show each customer's total, number of orders, and their largest single order.

**Solution:**

```csharp
var orders = new List<(string Customer, string Product, decimal Amount)>
{
    ("Alice", "Widget",    25.00m),
    ("Bob",   "Gadget",   149.99m),
    ("Alice", "Doohickey",  8.50m),
    ("Carol", "Widget",    25.00m),
    ("Bob",   "Widget",    25.00m),
    ("Alice", "Gadget",   149.99m),
    ("Carol", "Gizmo",    59.99m),
    ("Bob",   "Gizmo",    59.99m),
    ("Carol", "Doohickey",  8.50m),
    ("Alice", "Widget",    25.00m),
};

var summary = orders
    .GroupBy(o => o.Customer)
    .Select(g => new
    {
        Customer = g.Key,
        OrderCount = g.Count(),
        Total = g.Sum(o => o.Amount),
        LargestOrder = g.Max(o => o.Amount),
        MostBought = g.GroupBy(o => o.Product)
                      .OrderByDescending(pg => pg.Count())
                      .First().Key
    })
    .OrderByDescending(s => s.Total);

Console.WriteLine($"{"Customer",-10} {"Orders",-8} {"Total",-12} {"Largest",-12} {"Fav Product"}");
Console.WriteLine(new string('-', 60));
foreach (var s in summary)
    Console.WriteLine($"{s.Customer,-10} {s.OrderCount,-8} {s.Total,-12:C} {s.LargestOrder,-12:C} {s.MostBought}");
```

---

### Exercise 7 — ToDictionary and Lookups

**Goal:** Create a list of city/country pairs. Use LINQ to build: a dictionary of city→country, a lookup of country→list of cities.

**Solution:**

```csharp
var cities = new List<(string City, string Country, int Population)>
{
    ("New York",    "USA",     8336817),
    ("Los Angeles", "USA",     3979576),
    ("London",      "UK",      8982000),
    ("Manchester",  "UK",      553230),
    ("Paris",       "France",  2161000),
    ("Lyon",        "France",  516092),
    ("Tokyo",       "Japan",   13960000),
    ("Osaka",       "Japan",   2691185),
};

// City to country lookup
Dictionary<string, string> cityToCountry = cities.ToDictionary(c => c.City, c => c.Country);
Console.WriteLine($"London is in: {cityToCountry["London"]}"); // UK

// Country to cities (ILookup allows multiple values per key)
ILookup<string, string> countryCities = cities.ToLookup(c => c.Country, c => c.City);

foreach (var group in countryCities.OrderBy(g => g.Key))
{
    Console.WriteLine($"{group.Key}: {string.Join(", ", group)}");
}
// France: Paris, Lyon
// Japan: Tokyo, Osaka
// UK: London, Manchester
// USA: New York, Los Angeles

// Largest city per country
var largest = cities
    .GroupBy(c => c.Country)
    .ToDictionary(
        g => g.Key,
        g => g.OrderByDescending(c => c.Population).First().City
    );

foreach (var kv in largest.OrderBy(kv => kv.Key))
    Console.WriteLine($"Largest in {kv.Key}: {kv.Value}");
```

---

### Exercise 8 — SelectMany Flattening

**Goal:** Create a list of departments, each with a list of employees. Flatten to find all employees in the company. Find employees who work in multiple departments.

**Solution:**

```csharp
class Department
{
    public string Name { get; set; }
    public List<string> Employees { get; set; } = new List<string>();
}

var departments = new List<Department>
{
    new Department { Name = "Engineering", Employees = new List<string> { "Alice", "Bob", "Carol", "Dave" } },
    new Department { Name = "Marketing",   Employees = new List<string> { "Eve", "Frank", "Alice" } },  // Alice is in two!
    new Department { Name = "Finance",     Employees = new List<string> { "Grace", "Henry", "Bob" } },  // Bob too!
};

// All employees (with duplicates)
var allEmployees = departments.SelectMany(d => d.Employees);
Console.WriteLine($"Total roles: {allEmployees.Count()}"); // 10 (counting duplicates)

// Unique employees
var uniqueEmployees = allEmployees.Distinct().OrderBy(e => e);
Console.WriteLine($"Unique employees: {uniqueEmployees.Count()}"); // 8

// Which employees are in multiple departments?
var multiDept = allEmployees
    .GroupBy(e => e)
    .Where(g => g.Count() > 1)
    .Select(g => $"{g.Key} ({g.Count()} depts)");

Console.WriteLine($"In multiple departments: {string.Join(", ", multiDept)}");
// Alice (2 depts), Bob (2 depts)

// Department + employee pairs
var pairs = departments.SelectMany(d => d.Employees, (dept, emp) => new { dept.Name, Employee = emp });
foreach (var p in pairs.OrderBy(p => p.Employee).ThenBy(p => p.Name))
    Console.WriteLine($"  {p.Employee} → {p.Name}");
```

---

### Exercise 9 — Complex Aggregation

**Goal:** Given a list of sales transactions, calculate by month: total sales, number of transactions, average transaction size, and the top-selling product.

**Solution:**

```csharp
class Sale
{
    public DateTime Date { get; set; }
    public string Product { get; set; }
    public decimal Amount { get; set; }
    public string SalesPerson { get; set; }
}

var sales = new List<Sale>
{
    new Sale { Date = new DateTime(2025, 1, 5),  Product = "Widget",  Amount = 500m,  SalesPerson = "Alice" },
    new Sale { Date = new DateTime(2025, 1, 12), Product = "Gadget",  Amount = 1200m, SalesPerson = "Bob"   },
    new Sale { Date = new DateTime(2025, 1, 20), Product = "Widget",  Amount = 300m,  SalesPerson = "Alice" },
    new Sale { Date = new DateTime(2025, 2, 3),  Product = "Gadget",  Amount = 800m,  SalesPerson = "Carol" },
    new Sale { Date = new DateTime(2025, 2, 15), Product = "Gizmo",   Amount = 450m,  SalesPerson = "Bob"   },
    new Sale { Date = new DateTime(2025, 2, 28), Product = "Widget",  Amount = 650m,  SalesPerson = "Alice" },
    new Sale { Date = new DateTime(2025, 3, 10), Product = "Gizmo",   Amount = 900m,  SalesPerson = "Carol" },
    new Sale { Date = new DateTime(2025, 3, 22), Product = "Gadget",  Amount = 1500m, SalesPerson = "Dave"  },
};

var monthlyStats = sales
    .GroupBy(s => new { s.Date.Year, s.Date.Month })
    .Select(g => new
    {
        Period = $"{g.Key.Year}-{g.Key.Month:D2}",
        Total = g.Sum(s => s.Amount),
        Count = g.Count(),
        Average = g.Average(s => s.Amount),
        TopProduct = g.GroupBy(s => s.Product)
                      .OrderByDescending(pg => pg.Sum(s => s.Amount))
                      .First().Key
    })
    .OrderBy(x => x.Period);

Console.WriteLine($"{"Period",-10} {"Total",-12} {"Count",-8} {"Average",-12} {"Top Product"}");
Console.WriteLine(new string('-', 55));
foreach (var m in monthlyStats)
    Console.WriteLine($"{m.Period,-10} {m.Total,-12:C} {m.Count,-8} {m.Average,-12:C} {m.TopProduct}");
```

---

### Exercise 10 — Lambda Closures

**Goal:** Create a list of multiplier functions using closures in a loop. Demonstrate how closures capture variables. Create functions: double, triple, quadruple, quintuple.

**Solution:**

```csharp
// IMPORTANT: closure capture issue — loop variable must be captured correctly
var multipliers = new List<Func<int, int>>();

for (int i = 1; i <= 5; i++)
{
    int factor = i; // Capture 'i' into a new variable 'factor' — CRITICAL!
    // Without this, all lambdas would capture the SAME 'i' variable
    // After the loop, i=6, so all would return x * 6 — wrong!
    multipliers.Add(x => x * factor);
}

Console.WriteLine("Multiplier functions:");
for (int i = 0; i < multipliers.Count; i++)
{
    // multipliers[0] = x => x * 1 (identity)
    // multipliers[1] = x => x * 2 (double)
    // etc.
    Console.WriteLine($"multipliers[{i}](10) = {multipliers[i](10)}");
}
// multipliers[0](10) = 10
// multipliers[1](10) = 20
// multipliers[2](10) = 30
// multipliers[3](10) = 40
// multipliers[4](10) = 50

// Named versions for clarity
Func<int, int> @double    = multipliers[1];
Func<int, int> triple     = multipliers[2];
Func<int, int> quadruple  = multipliers[3];
Func<int, int> quintuple  = multipliers[4];

Console.WriteLine($"\ndouble(7)    = {@double(7)}");    // 14
Console.WriteLine($"triple(7)    = {triple(7)}");       // 21
Console.WriteLine($"quadruple(7) = {quadruple(7)}");    // 28
Console.WriteLine($"quintuple(7) = {quintuple(7)}");    // 35
```

---

### Exercises 11-15 — Advanced Challenges

---

### Exercise 11 — Custom LINQ Extension Method

**Goal:** Write an extension method `Median<T>` for `IEnumerable<T>` that calculates the median value of a numeric collection.

**Solution:**

```csharp
static class LinqExtensions
{
    public static double Median(this IEnumerable<double> source)
    {
        var sorted = source.OrderBy(x => x).ToList();
        int count = sorted.Count;
        if (count == 0) throw new InvalidOperationException("Sequence contains no elements.");

        if (count % 2 == 1)
            return sorted[count / 2]; // Odd: return middle element
        else
            return (sorted[count / 2 - 1] + sorted[count / 2]) / 2.0; // Even: average of two middles
    }

    public static double Median(this IEnumerable<int> source)
        => source.Select(x => (double)x).Median();
}

// Usage
int[]    nums1 = { 3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5 };
double[] nums2 = { 1.5, 2.5, 3.5, 4.5, 5.5 };

Console.WriteLine($"Median: {nums1.Median()}"); // 4
Console.WriteLine($"Median: {nums2.Median()}"); // 3.5
```

---

### Exercise 12 — LINQ with Joins

**Goal:** Create two lists: Products and Categories. Join them to show each product with its category description.

**Solution:**

```csharp
var categories = new List<(int Id, string Name, string Description)>
{
    (1, "Electronics", "Tech products"),
    (2, "Clothing",    "Apparel"),
    (3, "Food",        "Consumables"),
};

var products = new List<(string Name, decimal Price, int CategoryId)>
{
    ("Laptop",  999m, 1),
    ("T-Shirt",  19m, 2),
    ("Apple",   0.5m, 3),
    ("Phone",   699m, 1),
    ("Jeans",    59m, 2),
};

// Join products with categories
var joined = products.Join(
    categories,
    product  => product.CategoryId,     // Key from products
    category => category.Id,             // Key from categories
    (product, category) => new           // Result selector
    {
        product.Name,
        product.Price,
        CategoryName = category.Name,
        category.Description
    }
);

foreach (var item in joined.OrderBy(x => x.CategoryName).ThenBy(x => x.Name))
    Console.WriteLine($"{item.Name,-12} {item.Price,-8:C} [{item.CategoryName}] {item.Description}");
```

---

## Challenge Section

**Challenge 1:** Build a complete LINQ-based report generator for a fictional online store:
- Products with categories, prices, stock
- Orders with customer info, date, list of products
- Generate: total revenue, revenue by month, top 5 customers by spend, out-of-stock report, average order value by category

**Challenge 2:** Implement a simple in-memory search engine:
- Documents have title, content, tags
- Search by keyword (in title OR content OR tags)
- Rank results by number of matches
- Return paginated results

**Challenge 3:** Analyze a "log file" (a List<string>):
- Parse each line: `[LEVEL] HH:mm:ss: Message`
- Use LINQ to: count by level, find errors in last hour, find most frequent error message, group errors by hour

---

## Key Takeaways

### Lambda Syntax Summary

| What | Syntax |
|---|---|
| No params | `() => expression` |
| One param | `x => expression` |
| Multiple params | `(a, b) => expression` |
| Block body | `x => { statements; return value; }` |

### Key LINQ Methods

| Method | Purpose |
|---|---|
| `Where(pred)` | Filter: keep matching elements |
| `Select(func)` | Transform: project to new form |
| `OrderBy(key)` | Sort ascending |
| `OrderByDescending(key)` | Sort descending |
| `ThenBy(key)` | Secondary sort |
| `First(pred?)` | First match; throws if none |
| `FirstOrDefault(pred?)` | First match or default; never throws |
| `Count(pred?)` | Count matching elements |
| `Sum(selector)` | Sum of values |
| `Average(selector)` | Average |
| `Min(selector)` | Minimum |
| `Max(selector)` | Maximum |
| `Any(pred?)` | True if any match |
| `All(pred)` | True if ALL match |
| `Take(n)` | First N elements |
| `Skip(n)` | Skip first N |
| `GroupBy(key)` | Group into subsets |
| `Distinct()` | Remove duplicates |
| `SelectMany(selector)` | Flatten nested collections |
| `ToList()` | Force evaluation, return list |
| `ToArray()` | Force evaluation, return array |
| `ToDictionary(k, v)` | Build a dictionary |

**The golden rule:** LINQ queries are LAZY — they don't run until you iterate over them or call `.ToList()`. Chain as many operations as you want; they're all compiled into one efficient pass.
