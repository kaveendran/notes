# Modern C# Features

## Overview

C# has evolved rapidly. This chapter covers features from C# 7 through C# 12 that make code more expressive, concise, and safe. Each feature solves a real problem.

---

## Records — Immutable Data Objects

**The problem:** You often need simple objects that hold data and should never change. Classes require lots of boilerplate for equality, copying, and printing. `struct` has limitations.

**The solution: `record` types** (C# 9+)

Records are immutable by default and automatically provide:
- Structural equality (two records are equal if all their properties match)
- Nice `ToString()` output
- `with` expressions for creating modified copies
- Deconstruction

```csharp
// Classic class (lots of boilerplate for just data)
class PointClass
{
    public double X { get; init; }
    public double Y { get; init; }

    public override bool Equals(object? obj) =>
        obj is PointClass p && X == p.X && Y == p.Y;
    public override int GetHashCode() => HashCode.Combine(X, Y);
    public override string ToString() => $"PointClass {{ X = {X}, Y = {Y} }}";
}

// Record — all of the above for FREE
record Point(double X, double Y);
// That's it! One line. Records automatically have:
// - Properties X and Y (init-only)
// - Equals() that compares X and Y
// - GetHashCode() based on X and Y
// - ToString() that shows Point { X = 1, Y = 2 }
```

```csharp
var p1 = new Point(3, 4);
var p2 = new Point(3, 4);
var p3 = new Point(1, 2);

Console.WriteLine(p1);           // Point { X = 3, Y = 4 }
Console.WriteLine(p1 == p2);     // True — structural equality!
Console.WriteLine(p1 == p3);     // False
Console.WriteLine(p1.Equals(p2)); // True

// 'with' expression: create a copy with some values changed
var p4 = p1 with { Y = 10 }; // New Point with X=3, Y=10
Console.WriteLine(p4);        // Point { X = 3, Y = 10 }
Console.WriteLine(p1);        // Point { X = 3, Y = 4 } — unchanged!

// p1.X = 99; // Compile error — records are immutable (init-only)
```

Records are perfect for: value objects, DTOs (Data Transfer Objects), event data, configuration.

```csharp
// More complex records
record Person(string FirstName, string LastName, DateTime DateOfBirth)
{
    // You can add computed properties
    public string FullName => $"{FirstName} {LastName}";
    public int Age => DateTime.Now.Year - DateOfBirth.Year;

    // And regular methods
    public string Greet() => $"Hello, I'm {FullName}!";
}

var alice = new Person("Alice", "Smith", new DateTime(1990, 5, 15));
Console.WriteLine(alice.FullName); // Alice Smith
Console.WriteLine(alice.Greet());  // Hello, I'm Alice Smith!

var older = alice with { DateOfBirth = new DateTime(1985, 5, 15) };
Console.WriteLine(older.Age);      // 40 (in 2025)
```

---

## Pattern Matching

Pattern matching lets you test a value's type and shape in a concise, readable way. Think of it as a supercharged `if`/`switch`.

### `is` Pattern

```csharp
object obj = "Hello";

// Classic way
if (obj is string)
{
    string s = (string)obj;
    Console.WriteLine(s.Length);
}

// Modern pattern matching — check AND declare variable in one shot
if (obj is string s2)
{
    Console.WriteLine(s2.Length); // 5
}

// Property patterns — check specific property values
if (obj is string { Length: > 3 } longString)
{
    Console.WriteLine($"Long string: {longString}"); // Long string: Hello
}
```

### Switch Expressions (C# 8+)

```csharp
// Old switch: statement with many 'case' and 'break'
string GetDayType(DayOfWeek day)
{
    switch (day)
    {
        case DayOfWeek.Saturday:
        case DayOfWeek.Sunday:
            return "Weekend";
        default:
            return "Weekday";
    }
}

// New switch: expression (returns a value)
string GetDayTypeModern(DayOfWeek day) => day switch
{
    DayOfWeek.Saturday or DayOfWeek.Sunday => "Weekend",
    _ => "Weekday" // '_' is the default case
};
```

### Type Patterns in Switch

```csharp
abstract class Shape { }
class Circle    : Shape { public double Radius   { get; init; } }
class Rectangle : Shape { public double W { get; init; } public double H { get; init; } }
class Triangle  : Shape { public double Base { get; init; } public double Height { get; init; } }

double GetArea(Shape shape) => shape switch
{
    Circle    c => Math.PI * c.Radius * c.Radius,
    Rectangle r => r.W * r.H,
    Triangle  t => 0.5 * t.Base * t.Height,
    null          => throw new ArgumentNullException(nameof(shape)),
    _             => throw new ArgumentException($"Unknown shape: {shape.GetType().Name}")
};

Shape s1 = new Circle    { Radius = 5 };
Shape s2 = new Rectangle { W = 4, H = 6 };
Shape s3 = new Triangle  { Base = 3, Height = 8 };

Console.WriteLine(GetArea(s1)); // 78.54
Console.WriteLine(GetArea(s2)); // 24
Console.WriteLine(GetArea(s3)); // 12
```

### Property Patterns

```csharp
// Check properties without declaring a variable
record Order(string Status, decimal Amount, bool IsPriority);

string GetOrderMessage(Order order) => order switch
{
    { Status: "Cancelled" } => "Order was cancelled.",
    { Status: "Delivered" } => "Order has been delivered.",
    { IsPriority: true, Amount: > 100 } => "High-value priority order!",
    { IsPriority: true }                => "Priority order.",
    { Amount: > 500 }                   => "Large order.",
    _                                   => "Standard order."
};

Console.WriteLine(GetOrderMessage(new Order("Pending", 150m, true)));   // High-value priority order!
Console.WriteLine(GetOrderMessage(new Order("Delivered", 50m, false))); // Order has been delivered.
Console.WriteLine(GetOrderMessage(new Order("Pending", 600m, false)));  // Large order.
```

### Positional Patterns

```csharp
// Deconstruct record in switch
record Point2D(int X, int Y);

string ClassifyPoint(Point2D p) => p switch
{
    (0, 0)  => "Origin",
    (0, _)  => "On Y-axis",
    (_, 0)  => "On X-axis",
    (> 0, > 0) => "Quadrant I",
    (< 0, > 0) => "Quadrant II",
    (< 0, < 0) => "Quadrant III",
    (> 0, < 0) => "Quadrant IV",
    _           => "Unknown"
};

Console.WriteLine(ClassifyPoint(new Point2D(0, 0)));    // Origin
Console.WriteLine(ClassifyPoint(new Point2D(3, 4)));    // Quadrant I
Console.WriteLine(ClassifyPoint(new Point2D(-1, 2)));   // Quadrant II
Console.WriteLine(ClassifyPoint(new Point2D(0, -5)));   // On Y-axis
```

---

## Null-Safety Operators

### `??` — Null-Coalescing

```csharp
// Without ??
string name = null;
string display = name != null ? name : "Anonymous";

// With ?? — "if left is null, use right"
string display2 = name ?? "Anonymous";
Console.WriteLine(display2); // Anonymous

// Chaining ??
string a = null, b = null, c = "Found it!";
string result = a ?? b ?? c;
Console.WriteLine(result); // Found it!

// Practical use: default values
int? nullableInt = null;
int value = nullableInt ?? 0; // Use 0 if null
Console.WriteLine(value); // 0
```

### `??=` — Null-Coalescing Assignment

```csharp
// Without ??=
string name = null;
if (name == null) name = "Default";

// With ??= — assign only if currently null
string name2 = null;
name2 ??= "Default"; // Sets to "Default" because it was null
Console.WriteLine(name2); // Default

name2 ??= "Other"; // Does NOT change — name2 is already "Default"
Console.WriteLine(name2); // Default

// Very useful for lazy initialization
private List<string>? _items;
public List<string> Items => _items ??= new List<string>(); // Create on first access
```

### `?.` — Null-Conditional Access

```csharp
// Without ?.
class Person { public Address? HomeAddress { get; set; } }
class Address { public string City { get; set; } }

Person? person = null;

// Classic null check (verbose)
string? city1 = person != null && person.HomeAddress != null
    ? person.HomeAddress.City
    : null;

// With ?. — short-circuits to null if any part is null
string? city2 = person?.HomeAddress?.City;
Console.WriteLine(city2); // null — person was null, no exception

// Chain with ??
string display = person?.HomeAddress?.City ?? "City Unknown";
Console.WriteLine(display); // City Unknown

// Works with methods too
int? length = person?.HomeAddress?.City?.Length;
Console.WriteLine(length); // null
```

### `?[]` — Null-Conditional Indexer

```csharp
int[]? arr = null;
int? first = arr?[0];   // null — arr is null, no IndexOutOfRangeException
Console.WriteLine(first); // null

string[]? names = { "Alice", "Bob" };
string? second = names?[1];
Console.WriteLine(second); // Bob
```

---

## Tuples and Deconstruction

### Tuples — Lightweight Multi-Value Returns

```csharp
// Return multiple values without creating a class
static (double Min, double Max, double Average) GetStats(int[] numbers)
{
    return (
        numbers.Min(),
        numbers.Max(),
        numbers.Average()
    );
}

// Use the named fields
var stats = GetStats(new[] { 3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5 });
Console.WriteLine($"Min: {stats.Min}, Max: {stats.Max}, Avg: {stats.Average:F2}");
// Min: 1, Max: 9, Avg: 3.91

// Deconstruction: unpack tuple into separate variables
var (min, max, avg) = GetStats(new[] { 10, 20, 30 });
Console.WriteLine($"{min}, {max}, {avg:F2}"); // 10, 30, 20.00

// Discard values you don't need with '_'
var (_, maximum, _) = GetStats(new[] { 5, 8, 3 });
Console.WriteLine($"Max only: {maximum}"); // Max only: 8
```

```csharp
// Tuples as dictionary keys
var visits = new Dictionary<(int Year, int Month), int>
{
    { (2025, 1), 1542 },
    { (2025, 2), 1830 },
    { (2025, 3), 2100 }
};

Console.WriteLine(visits[(2025, 2)]); // 1830
```

### Deconstruction in Classes

```csharp
class Point
{
    public double X { get; }
    public double Y { get; }
    public Point(double x, double y) { X = x; Y = y; }

    // Allows deconstruction: var (x, y) = myPoint;
    public void Deconstruct(out double x, out double y)
    {
        x = X;
        y = Y;
    }
}

var point = new Point(3.5, 7.2);
var (x, y) = point; // Uses Deconstruct
Console.WriteLine($"x={x}, y={y}"); // x=3.5, y=7.2

// In loops
var points = new[] { new Point(1, 2), new Point(3, 4), new Point(5, 6) };
foreach (var (px, py) in points)
    Console.WriteLine($"({px}, {py})");
```

---

## Local Functions

A function defined inside another function. Useful for helper logic that's only relevant to that one method.

```csharp
static int Fibonacci(int n)
{
    // Local function — only visible inside Fibonacci
    // Can access outer variables without passing them as parameters
    int FibHelper(int num)
    {
        if (num <= 1) return num;
        return FibHelper(num - 1) + FibHelper(num - 2);
    }

    if (n < 0) throw new ArgumentException("n must be non-negative.");
    return FibHelper(n);
}

Console.WriteLine(Fibonacci(10)); // 55
// FibHelper(10); // Error: FibHelper doesn't exist outside Fibonacci
```

```csharp
// Local functions with validation pattern
static double CalculateCompoundInterest(decimal principal, decimal rate, int years)
{
    // Validate parameters in local function
    void ValidatePositive(decimal value, string paramName)
    {
        if (value <= 0) throw new ArgumentException($"{paramName} must be positive.");
    }

    ValidatePositive(principal, nameof(principal));
    ValidatePositive(rate, nameof(rate));
    if (years <= 0) throw new ArgumentException("Years must be positive.");

    return (double)(principal * (decimal)Math.Pow(1 + (double)rate, years));
}
```

---

## Expression-Bodied Members

Shorthand syntax for simple methods and properties that consist of a single expression:

```csharp
class Circle
{
    public double Radius { get; }
    public Circle(double r) => Radius = r; // Constructor

    // Expression-bodied property
    public double Diameter    => Radius * 2;
    public double Area        => Math.PI * Radius * Radius;
    public double Circumference => 2 * Math.PI * Radius;

    // Expression-bodied method
    public double Scale(double factor) => new Circle(Radius * factor).Area;

    // Expression-bodied override
    public override string ToString() => $"Circle(r={Radius:F2})";
}

// Equivalent verbose version of Area:
// public double Area { get { return Math.PI * Radius * Radius; } }
```

---

## String Interpolation Advanced

```csharp
string name = "Alice";
decimal price = 1234.56m;
DateTime date = DateTime.Now;

// Basic interpolation
Console.WriteLine($"Hello, {name}!");

// Format specifiers
Console.WriteLine($"Price: {price:C}");       // $1,234.56
Console.WriteLine($"Price: {price:F2}");      // 1234.56
Console.WriteLine($"Price: {price:N0}");      // 1,235
Console.WriteLine($"Date: {date:yyyy-MM-dd}"); // 2025-04-05
Console.WriteLine($"Date: {date:dddd, MMMM d, yyyy}"); // Saturday, April 5, 2025

// Expressions inside {}
Console.WriteLine($"2 + 2 = {2 + 2}");           // 2 + 2 = 4
Console.WriteLine($"Upper: {name.ToUpper()}");    // Upper: ALICE
Console.WriteLine($"Reversed: {new string(name.Reverse().ToArray())}"); // Reversed: ecilA

// Conditional expression
bool isVip = true;
Console.WriteLine($"Status: {(isVip ? "VIP Member" : "Regular Member")}");

// Verbatim + interpolation (@$)
string filePath = @$"C:\Users\{name}\Documents\{date:yyyy}";
Console.WriteLine(filePath); // C:\Users\Alice\Documents\2025

// Raw string literals (C# 11+)
string json = """
    {
        "name": "Alice",
        "age": 30
    }
    """;
Console.WriteLine(json); // Proper formatted JSON

// Interpolated raw strings (C# 11+)
var personJson = $"""
    {{
        "name": "{name}",
        "date": "{date:yyyy-MM-dd}"
    }}
    """;
```

---

## `using` Declarations (C# 8+)

```csharp
// Old: using statement requires a block
static string ReadFileOld(string path)
{
    using (var reader = new StreamReader(path))
    {
        return reader.ReadToEnd();
    } // Dispose() called here
}

// New: using declaration — no extra block needed
// Dispose() is called when the variable goes out of scope
static string ReadFileNew(string path)
{
    using var reader = new StreamReader(path); // Simpler!
    return reader.ReadToEnd();
} // Dispose() called when method returns

// Multiple using declarations
static void ProcessFile(string input, string output)
{
    using var reader = new StreamReader(input);
    using var writer = new StreamWriter(output);

    string? line;
    while ((line = reader.ReadLine()) != null)
    {
        writer.WriteLine(line.ToUpper());
    }
    // Both reader and writer Disposed here automatically
}
```

---

## Range and Index Operators

C# 8 introduced `^` (index from end) and `..` (range):

```csharp
int[] nums = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };

// Index from end with '^'
Console.WriteLine(nums[^1]); // 9 (last element)
Console.WriteLine(nums[^2]); // 8 (second to last)
Console.WriteLine(nums[^3]); // 7

// Range with '..'
int[] first3 = nums[0..3]; // [0, 1, 2] — indices 0, 1, 2 (not including 3)
int[] last3  = nums[^3..]; // [7, 8, 9] — last 3 elements
int[] middle = nums[2..7]; // [2, 3, 4, 5, 6]
int[] all    = nums[..];   // [0, 1, 2, ..., 9] — everything
int[] copy   = nums[0..^0]; // Also everything

Console.WriteLine(string.Join(", ", first3)); // 0, 1, 2
Console.WriteLine(string.Join(", ", last3));  // 7, 8, 9
Console.WriteLine(string.Join(", ", middle)); // 2, 3, 4, 5, 6

// Works on strings!
string hello = "Hello, World!";
Console.WriteLine(hello[7..]);   // World!
Console.WriteLine(hello[..5]);   // Hello
Console.WriteLine(hello[7..12]); // World
Console.WriteLine(hello[^6..]);  // orld! — last 6

// Store ranges in variables
Range r = 2..5;
int[] sub = nums[r]; // [2, 3, 4]
```

---

## `init`-only Setters (C# 9+)

Properties with `init` can be set at object creation but never changed after:

```csharp
class Config
{
    // 'init' = settable in constructor or object initializer ONLY
    public string ServerUrl { get; init; }
    public int Port { get; init; }
    public int MaxConnections { get; init; } = 10; // Default value

    // 'set' = settable anytime
    public bool IsEnabled { get; set; } = true;
}

// Can be set at creation:
var config = new Config
{
    ServerUrl = "https://api.example.com",
    Port = 443
};

// Or via constructor (with init properties)
// Can change regular setter:
config.IsEnabled = false; // OK — has regular 'set'

// Cannot change init-only after construction:
// config.ServerUrl = "other.com"; // Compile error: property is init only
// config.Port = 80;               // Compile error
```

---

## Required Members (C# 11+)

Mark properties as required — the compiler enforces that they're set during construction:

```csharp
class Customer
{
    // 'required' means object initializer MUST include this
    public required string Name { get; set; }
    public required string Email { get; set; }
    public int Age { get; set; } // Optional
}

// This compiles fine:
var customer = new Customer { Name = "Alice", Email = "alice@example.com" };

// This will NOT compile:
// var bad = new Customer { Name = "Bob" }; // Error: required member 'Email' must be set
// var bad2 = new Customer(); // Error: required members 'Name' and 'Email' must be set
```

---

## Complete Example: Modern C# Design

Combining multiple modern features:

```csharp
// Record for immutable data
record ProductId(string Category, int Number)
{
    public override string ToString() => $"{Category}-{Number:D6}";
}

// Record with init properties and computed members
record Product
{
    public required ProductId Id { get; init; }
    public required string Name { get; init; }
    public required decimal Price { get; init; }
    public int StockCount { get; init; } = 0;
    public string[] Tags { get; init; } = Array.Empty<string>();

    public bool IsAvailable => StockCount > 0;
    public string PriceDisplay => Price.ToString("C");

    // Pattern matching in method
    public string GetStockStatus() => StockCount switch
    {
        0          => "Out of Stock",
        < 5        => "Low Stock",
        < 20       => "In Stock",
        _          => "Abundant Stock"
    };
}

// Usage
var products = new List<Product>
{
    new Product { Id = new ProductId("ELEC", 1), Name = "Laptop",  Price = 999m,  StockCount = 15, Tags = new[] { "computer", "portable" } },
    new Product { Id = new ProductId("ELEC", 2), Name = "Mouse",   Price = 25m,   StockCount = 0,  Tags = new[] { "peripheral" } },
    new Product { Id = new ProductId("FURN", 1), Name = "Desk",    Price = 299m,  StockCount = 3,  Tags = new[] { "furniture", "office" } },
    new Product { Id = new ProductId("ELEC", 3), Name = "Monitor", Price = 399m,  StockCount = 8,  Tags = new[] { "display", "computer" } },
};

// Modern LINQ + pattern matching
var report = products
    .Where(p => p.IsAvailable)
    .OrderBy(p => p.Price)
    .Select(p => $"{p.Id}: {p.Name} {p.PriceDisplay} — {p.GetStockStatus()}");

foreach (var line in report) Console.WriteLine(line);

// Tuple deconstruction in foreach
var stockStats = products.Select(p => (p.Name, p.StockCount, p.IsAvailable));
foreach (var (name, stock, available) in stockStats)
    Console.WriteLine($"{name}: {stock} units ({(available ? "available" : "unavailable")})");

// Null-safety chain
Product? maybeProduct = products.FirstOrDefault(p => p.Name == "Keyboard");
string? productInfo = maybeProduct?.Id?.ToString() ?? "Not found";
Console.WriteLine(productInfo); // Not found

// Range on the list
var first2 = products.ToArray()[..2];
foreach (var p in first2) Console.WriteLine(p.Name);
```

---

## Try It — Exercises

---

### Exercise 1 — Records

**Goal:** Create a `Temperature` record with Celsius property. Add a `Fahrenheit` computed property. Test equality and `with` expressions.

**Solution:**

```csharp
record Temperature(double Celsius)
{
    public double Fahrenheit => Celsius * 9.0 / 5.0 + 32;
    public double Kelvin => Celsius + 273.15;

    public override string ToString() => $"{Celsius}°C / {Fahrenheit:F1}°F";
}

var boiling  = new Temperature(100);
var freezing = new Temperature(0);
var body     = new Temperature(37);

Console.WriteLine(boiling);  // 100°C / 212.0°F
Console.WriteLine(freezing); // 0°C / 32.0°F
Console.WriteLine(body);     // 37°C / 98.6°F

// Equality
var alsoBoiling = new Temperature(100);
Console.WriteLine(boiling == alsoBoiling); // True — structural equality

// with expression
var warm = boiling with { Celsius = 25 };
Console.WriteLine(warm);     // 25°C / 77.0°F
Console.WriteLine(boiling);  // 100°C / 212.0°F — unchanged
```

---

### Exercise 2 — Switch Expression Pattern Matching

**Goal:** Write a `GetShippingCost(decimal orderTotal, string memberType)` method using a switch expression with multiple patterns.

**Solution:**

```csharp
static decimal GetShippingCost(decimal orderTotal, string memberType) =>
    (memberType, orderTotal) switch
    {
        ("Gold",   >= 50m)  => 0m,      // Gold members: free if $50+
        ("Gold",   _)       => 2.99m,   // Gold members: $2.99 below $50
        ("Silver", >= 100m) => 0m,      // Silver: free if $100+
        ("Silver", >= 50m)  => 4.99m,   // Silver: $4.99 between $50-$100
        ("Silver", _)       => 7.99m,   // Silver: $7.99 below $50
        (_,        >= 150m) => 0m,      // Anyone: free if $150+
        (_,        >= 75m)  => 5.99m,   // Anyone: $5.99 between $75-$150
        (_,        _)       => 9.99m    // Default
    };

Console.WriteLine(GetShippingCost(25m, "Gold"));    // 2.99
Console.WriteLine(GetShippingCost(75m, "Gold"));    // 0
Console.WriteLine(GetShippingCost(125m, "Silver")); // 0
Console.WriteLine(GetShippingCost(30m, "Regular")); // 9.99
Console.WriteLine(GetShippingCost(200m, "Regular")); // 0
```

---

### Exercise 3 — Null-Safety Chain

**Goal:** Create a nested class structure (Company → Department → Manager → Contact). Write queries using `?.` and `??` that safely traverse the chain.

**Solution:**

```csharp
class Contact  { public string? Phone { get; set; } public string? Email { get; set; } }
class Manager  { public string Name { get; set; } public Contact? Contact { get; set; } }
class Department { public string Name { get; set; } public Manager? Manager { get; set; } }
class Company  { public string Name { get; set; } public Department? HRDept { get; set; } }

var companies = new List<Company?>
{
    new Company
    {
        Name = "Acme Corp",
        HRDept = new Department
        {
            Name = "HR",
            Manager = new Manager
            {
                Name = "Alice",
                Contact = new Contact { Phone = "555-1234", Email = "alice@acme.com" }
            }
        }
    },
    new Company { Name = "Beta Inc", HRDept = null },  // No HR dept
    null // No company at all
};

foreach (Company? company in companies)
{
    // Safe traversal — no exceptions even if anything is null
    string companyName    = company?.Name ?? "Unknown Company";
    string managerName    = company?.HRDept?.Manager?.Name ?? "No Manager";
    string managerEmail   = company?.HRDept?.Manager?.Contact?.Email ?? "No Email";
    int?   phoneLength    = company?.HRDept?.Manager?.Contact?.Phone?.Length;
    string phoneInfo      = phoneLength != null ? $"{phoneLength} chars" : "No Phone";

    Console.WriteLine($"{companyName}: Manager={managerName}, Email={managerEmail}, Phone={phoneInfo}");
}
// Acme Corp: Manager=Alice, Email=alice@acme.com, Phone=8 chars
// Beta Inc: Manager=No Manager, Email=No Email, Phone=No Phone
// Unknown Company: Manager=No Manager, Email=No Email, Phone=No Phone
```

---

### Exercise 4 — Tuple Returns

**Goal:** Write a method `AnalyzeText(string text)` that returns a tuple with word count, sentence count, unique word count, and most common word.

**Solution:**

```csharp
static (int Words, int Sentences, int UniqueWords, string MostCommon) AnalyzeText(string text)
{
    // Count words
    string[] words = text.Split(new char[] { ' ', ',', ';', '!', '?', '.' },
                                StringSplitOptions.RemoveEmptyEntries);

    // Count sentences (by punctuation)
    int sentences = text.Count(c => c == '.' || c == '!' || c == '?');

    // Unique words (case-insensitive)
    var lowerWords = words.Select(w => w.ToLower()).ToArray();
    int uniqueWords = lowerWords.Distinct().Count();

    // Most common word
    string mostCommon = lowerWords
        .GroupBy(w => w)
        .OrderByDescending(g => g.Count())
        .First().Key;

    return (words.Length, sentences, uniqueWords, mostCommon);
}

string text = "The cat sat on the mat. The cat was happy. The happy cat sat.";
var (words, sentences, unique, common) = AnalyzeText(text);

Console.WriteLine($"Words:       {words}");     // 15
Console.WriteLine($"Sentences:   {sentences}"); // 3
Console.WriteLine($"Unique words:{unique}");    // 7
Console.WriteLine($"Most common: '{common}'");  // 'the'
```

---

### Exercise 5 — Local Functions

**Goal:** Implement `ParseCsv(string csv)` using local functions for splitting, trimming, and validating each row.

**Solution:**

```csharp
static List<(string Name, int Age, string Email)> ParseCsv(string csv)
{
    var results = new List<(string, int, string)>();

    // Local functions — only visible inside ParseCsv
    string TrimCell(string cell) => cell.Trim().Trim('"');

    bool IsValidEmail(string email) => email.Contains('@') && email.Contains('.');

    bool TryParseLine(string line, out (string Name, int Age, string Email) record)
    {
        string[] parts = line.Split(',');
        record = default;

        if (parts.Length != 3) return false;

        string name  = TrimCell(parts[0]);
        string ageStr = TrimCell(parts[1]);
        string email  = TrimCell(parts[2]);

        if (string.IsNullOrWhiteSpace(name)) return false;
        if (!int.TryParse(ageStr, out int age)) return false;
        if (!IsValidEmail(email)) return false;

        record = (name, age, email);
        return true;
    }

    // Process each line
    string[] lines = csv.Split('\n', StringSplitOptions.RemoveEmptyEntries);
    foreach (string line in lines.Skip(1)) // Skip header
    {
        if (TryParseLine(line, out var record))
            results.Add(record);
        else
            Console.WriteLine($"  Skipping invalid line: {line}");
    }

    return results;
}

string csvData = """
    Name,Age,Email
    Alice Smith,30,alice@example.com
    Bob Jones,invalid_age,bob@example.com
    Carol Brown,25,not-an-email
    Dave Wilson,28,dave@example.com
    """;

var records = ParseCsv(csvData);
foreach (var (name, age, email) in records)
    Console.WriteLine($"{name} (age {age}): {email}");
```

---

### Exercise 6 — Pattern Matching with Records

**Goal:** Create a `Shape` discriminated union using records. Use switch expressions to calculate area and describe each shape.

**Solution:**

```csharp
// Use records as discriminated union cases
abstract record Shape;
record Circle2D(double Radius)    : Shape;
record Rect2D(double W, double H) : Shape;
record Triangle2D(double A, double B, double C) : Shape; // Three sides

static double Area(Shape shape) => shape switch
{
    Circle2D c   => Math.PI * c.Radius * c.Radius,
    Rect2D r     => r.W * r.H,
    Triangle2D t => // Heron's formula
    {
        double s = (t.A + t.B + t.C) / 2;
        return Math.Sqrt(s * (s - t.A) * (s - t.B) * (s - t.C));
    },
    _ => throw new ArgumentException("Unknown shape")
};

static string Describe(Shape shape) => shape switch
{
    Circle2D { Radius: > 10 } c     => $"Large circle (r={c.Radius:F1})",
    Circle2D c                      => $"Small circle (r={c.Radius:F1})",
    Rect2D { W: var w, H: var h }
        when w == h                 => $"Square (side={w:F1})",
    Rect2D r                        => $"Rectangle ({r.W:F1}x{r.H:F1})",
    Triangle2D t                    => $"Triangle ({t.A},{t.B},{t.C})",
    _                               => "Unknown"
};

Shape[] shapes = {
    new Circle2D(15),
    new Circle2D(3),
    new Rect2D(5, 5),
    new Rect2D(4, 6),
    new Triangle2D(3, 4, 5)
};

foreach (var s in shapes)
    Console.WriteLine($"{Describe(s)}: area = {Area(s):F2}");
```

---

### Exercise 7 — Range and Index

**Goal:** Given a string of words, use range/index operators to: get first word, last word, all but first, all but last, middle words.

**Solution:**

```csharp
string sentence = "The quick brown fox jumps over the lazy dog";
string[] words = sentence.Split(' ');

// Range and index operations
Console.WriteLine($"First word:    {words[0]}");         // The
Console.WriteLine($"Last word:     {words[^1]}");        // dog
Console.WriteLine($"Second to last:{words[^2]}");        // lazy
Console.WriteLine($"First 3:       {string.Join(" ", words[..3])}");    // The quick brown
Console.WriteLine($"Last 3:        {string.Join(" ", words[^3..])}");   // the lazy dog
Console.WriteLine($"All but first: {string.Join(" ", words[1..])}");    // quick brown fox...
Console.WriteLine($"All but last:  {string.Join(" ", words[..^1])}");   // The quick brown...
Console.WriteLine($"Middle:        {string.Join(" ", words[2..^2])}");  // brown fox jumps over the

// With strings directly
string code = "prefix_content_suffix";
Console.WriteLine(code[7..^7]); // content (skip prefix_ and _suffix)
```

---

### Exercise 8 — `init` Properties and Required Members

**Goal:** Create an `ApiConfig` record using `init` and `required` to enforce configuration is always valid when created.

**Solution:**

```csharp
record ApiConfig
{
    public required string BaseUrl { get; init; }
    public required string ApiKey { get; init; }
    public int TimeoutSeconds { get; init; } = 30;
    public int MaxRetries { get; init; } = 3;
    public bool EnableLogging { get; init; } = true;

    // Computed
    public Uri BaseUri => new Uri(BaseUrl);
    public TimeSpan Timeout => TimeSpan.FromSeconds(TimeoutSeconds);
}

// Must provide required fields
var config = new ApiConfig
{
    BaseUrl = "https://api.example.com",
    ApiKey = "sk-abc123"
    // TimeoutSeconds uses default: 30
    // MaxRetries uses default: 3
};

Console.WriteLine(config.BaseUrl);         // https://api.example.com
Console.WriteLine(config.TimeoutSeconds);   // 30
Console.WriteLine(config.Timeout);         // 00:00:30

// Create a modified copy
var fasterConfig = config with { TimeoutSeconds = 5, MaxRetries = 1 };
Console.WriteLine(fasterConfig.TimeoutSeconds); // 5
Console.WriteLine(config.TimeoutSeconds);        // 30 — original unchanged

// This won't compile:
// var bad = new ApiConfig { BaseUrl = "https://example.com" }; // Error: ApiKey required
```

---

### Exercise 9 — `??=` Lazy Initialization

**Goal:** Create a `Cache` class that lazily initializes expensive collections using `??=`. Show that initialization only happens once.

**Solution:**

```csharp
class ExpensiveCache
{
    private List<string>? _cachedData;
    private Dictionary<string, int>? _wordCounts;

    private int _dataLoadCount = 0;
    private int _wordCountLoadCount = 0;

    // Loads data lazily — only on first access
    public List<string> Data
    {
        get
        {
            if (_cachedData == null)
            {
                _dataLoadCount++;
                Console.WriteLine($"Loading data... (load #{_dataLoadCount})");
                // Simulate expensive operation
                _cachedData = new List<string> { "apple", "banana", "cherry" };
            }
            return _cachedData;
        }
    }

    // Shorter with ??=
    public Dictionary<string, int> WordCounts
    {
        get
        {
            _wordCountLoadCount++;
            // Only builds the dictionary if it's null
            _wordCounts ??= BuildWordCounts();
            return _wordCounts;
        }
    }

    private Dictionary<string, int> BuildWordCounts()
    {
        Console.WriteLine("Building word counts...");
        return Data.GroupBy(w => w[0]).ToDictionary(g => g.Key.ToString(), g => g.Count());
    }
}

var cache = new ExpensiveCache();

// First access — loads data
Console.WriteLine(cache.Data.Count);     // Loading data... → 3
// Second access — uses cache
Console.WriteLine(cache.Data.Count);     // 3 (no "Loading" message)
// Third access
Console.WriteLine(cache.Data[0]);        // apple (no "Loading" message)

// Word counts
Console.WriteLine(cache.WordCounts.Count);  // Building word counts... → 3
Console.WriteLine(cache.WordCounts.Count);  // 3 (no rebuild)
```

---

### Exercise 10 — Combining All Modern Features

**Goal:** Create a mini inventory system using records, pattern matching, null-safety, tuples, and LINQ together.

**Solution:**

```csharp
record ProductId2(string Category, int Number)
{
    public override string ToString() => $"{Category[..3].ToUpper()}-{Number:D4}";
}

record InventoryItem(
    ProductId2 Id,
    string Name,
    decimal Price,
    int Quantity,
    string[] Tags)
{
    public bool IsAvailable => Quantity > 0;
    public decimal TotalValue => Price * Quantity;

    public string StockLevel => Quantity switch
    {
        0    => "OUT",
        < 5  => "LOW",
        < 20 => "OK",
        _    => "HIGH"
    };
}

var inventory = new List<InventoryItem>
{
    new(new ProductId2("Electronics", 1), "Laptop",  999m, 5,  new[] { "computer", "portable" }),
    new(new ProductId2("Electronics", 2), "Mouse",    25m, 0,  new[] { "peripheral" }),
    new(new ProductId2("Furniture",   1), "Desk",    299m, 2,  new[] { "office" }),
    new(new ProductId2("Electronics", 3), "Monitor", 399m, 15, new[] { "display" }),
    new(new ProductId2("Furniture",   2), "Chair",   199m, 8,  new[] { "office", "ergonomic" }),
};

// Pattern matching query
var (available, total, lowStockItems) = (
    inventory.Count(i => i.IsAvailable),
    inventory.Sum(i => i.TotalValue),
    inventory.Where(i => i.StockLevel == "LOW" || i.StockLevel == "OUT")
             .Select(i => $"{i.Id}: {i.Name} ({i.StockLevel})")
             .ToList()
);

Console.WriteLine($"Available: {available}/{inventory.Count}");
Console.WriteLine($"Total value: {total:C}");
Console.WriteLine("Attention needed:");
lowStockItems.ForEach(i => Console.WriteLine($"  {i}"));

// Null-safety with range
var topItems = inventory
    .Where(i => i.IsAvailable)
    .OrderByDescending(i => i.TotalValue)
    .ToArray();

Console.WriteLine("\nTop 2 by value:");
foreach (var item in topItems[..Math.Min(2, topItems.Length)])
    Console.WriteLine($"  {item.Id}: {item.Name} — {item.TotalValue:C}");
```

---

## Challenge Section

**Challenge 1:** Build a `Result<T, TError>` type using records:
- `record Success<T>(T Value) : Result<T, TError>`
- `record Failure<TError>(TError Error) : Result<T, TError>`
- Methods: `Map<TNew>(Func<T, TNew>)`, `FlatMap<TNew>(Func<T, Result<TNew, TError>>)`, `Match(Func<T, R>, Func<TError, R>)`
- Test with a parsing pipeline

**Challenge 2:** Use pattern matching to build a simple expression evaluator:
- Records for: `Number(double Value)`, `Add(Expr Left, Expr Right)`, `Multiply(Expr Left, Expr Right)`, `Negate(Expr Operand)`
- Recursive switch expression to evaluate
- Pretty-print the expression

**Challenge 3:** Create a configuration system using modern features:
- `init`-only properties throughout
- Validated via `required` members
- Use `??` and `??=` for optional overrides
- Support `with` expressions for environment-specific overrides (dev, staging, prod)

---

## Key Takeaways

| Feature | Introduced | What It Does |
|---|---|---|
| `record` | C# 9 | Immutable data type with structural equality |
| Switch expression | C# 8 | Concise pattern-based value returns |
| `is` pattern | C# 7 | Type check + variable declaration |
| Property patterns | C# 8 | Match on specific property values |
| `??` | C# 2 | Return right side if left is null |
| `??=` | C# 8 | Assign only if currently null |
| `?.` | C# 6 | Access member; return null if left is null |
| Tuples | C# 7 | Lightweight multi-value returns |
| Deconstruction | C# 7 | Unpack tuples/objects into variables |
| Local functions | C# 7 | Functions inside functions |
| Expression-bodied | C# 6 | Concise `=>` syntax for simple members |
| `using` declaration | C# 8 | Dispose without extra block |
| Range `..` | C# 8 | Array/string slicing |
| Index `^` | C# 8 | Index from end |
| `init` setter | C# 9 | Settable only at construction |
| `required` | C# 11 | Object initializer must include this |

**The throughline:** All these modern features share a philosophy: make correct code easy to write and incorrect code hard to write. Records prevent accidental mutation. Null-safety operators prevent null reference exceptions. Pattern matching replaces fragile type-casting chains.
