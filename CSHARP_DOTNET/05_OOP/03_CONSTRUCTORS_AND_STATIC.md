# Constructors and Static Members

## Constructors — The Birth of an Object

When a baby is born, certain things happen automatically: they get a name, a birth certificate, and a set of initial characteristics. You don't have to manually "set up" the baby after it's born — it comes into existence fully initialized.

A **constructor** is the same idea for objects. It is a special method that runs **automatically** the moment you create an object with `new`. Its job: set the object up in a valid, ready-to-use state.

Rules of constructors:
1. Same name as the class
2. No return type (not even `void`)
3. Runs automatically on `new`
4. Can be overloaded (multiple constructors with different parameters)

---

## Default Constructor

If you write NO constructor, C# automatically provides an empty "default" constructor. But as soon as you write any constructor yourself, C# stops providing the default one.

```csharp
// This class has NO constructor defined
class SimpleClass
{
    public string Message;
}

// C# silently adds: public SimpleClass() { } — an empty constructor
SimpleClass obj = new SimpleClass(); // This works because of the hidden default constructor
obj.Message = "Hello";
```

```csharp
// As soon as you add YOUR OWN constructor:
class PersonWithConstructor
{
    public string Name;

    // Your constructor requires a name
    public PersonWithConstructor(string name)
    {
        Name = name;
    }
}

// This WORKS — calls your constructor
PersonWithConstructor p1 = new PersonWithConstructor("Alice");

// This FAILS — C# no longer provides a default constructor
// PersonWithConstructor p2 = new PersonWithConstructor(); // Error!
```

> **What do you think happens?** You have a class with only a parameterized constructor. What happens if you try to use `new MyClass()` with no arguments?
>
> **Answer:** Compile error. C# says there is no matching constructor that takes zero arguments.

---

## Parameterized Constructors

```csharp
class Book
{
    public string Title { get; }
    public string Author { get; }
    public int Year { get; }
    public decimal Price { get; set; }

    // Constructor with all the essential information
    public Book(string title, string author, int year, decimal price)
    {
        // 'this.Title = title' — the property on the left, parameter on the right
        Title = title;
        Author = author;
        Year = year;
        Price = price;
    }

    public void Print()
    {
        Console.WriteLine($"\"{Title}\" by {Author} ({Year}) - {Price:C}");
    }
}

// Every Book must be created with all four values
Book b1 = new Book("Dune", "Frank Herbert", 1965, 14.99m);
Book b2 = new Book("Foundation", "Isaac Asimov", 1951, 12.99m);

b1.Print(); // "Dune" by Frank Herbert (1965) - $14.99
b2.Print(); // "Foundation" by Isaac Asimov (1951) - $12.99
```

---

## Multiple Constructors (Constructor Overloading)

One class can have MULTIPLE constructors, each with different parameters. C# chooses which one to call based on the arguments you provide.

This is like ordering a pizza:
- "I want a pizza" (default — get whatever the chef recommends)
- "I want a large pepperoni pizza" (specify what you want)
- "I want a large pepperoni pizza with extra cheese on a thin crust" (specify everything)

```csharp
class Pizza
{
    public string Size { get; set; }
    public string Topping { get; set; }
    public string Crust { get; set; }

    // Constructor 1: No arguments — you get the default pizza
    public Pizza()
    {
        Size = "Medium";
        Topping = "Cheese";
        Crust = "Regular";
    }

    // Constructor 2: Specify size and topping
    public Pizza(string size, string topping)
    {
        Size = size;
        Topping = topping;
        Crust = "Regular"; // Default crust still
    }

    // Constructor 3: Specify everything
    public Pizza(string size, string topping, string crust)
    {
        Size = size;
        Topping = topping;
        Crust = crust;
    }

    public void Print()
    {
        Console.WriteLine($"{Size} {Topping} pizza on {Crust} crust");
    }
}
```

```csharp
Pizza p1 = new Pizza();                         // Calls constructor 1
Pizza p2 = new Pizza("Large", "Pepperoni");     // Calls constructor 2
Pizza p3 = new Pizza("Small", "Veggie", "Thin"); // Calls constructor 3

p1.Print(); // Medium Cheese pizza on Regular crust
p2.Print(); // Large Pepperoni pizza on Regular crust
p3.Print(); // Small Veggie pizza on Thin crust
```

---

## Constructor Chaining with `this()`

Repeating the same setup code in multiple constructors is messy. Constructor chaining lets one constructor call another using `this(...)`.

Think of it as delegation: "Hey, do what Constructor 3 does, THEN I'll do my extra bit."

```csharp
class Employee
{
    public string Name { get; }
    public string Department { get; }
    public decimal Salary { get; set; }

    // The "main" constructor — has ALL the logic
    public Employee(string name, string department, decimal salary)
    {
        Console.WriteLine("Main constructor running");
        Name = name;
        Department = department;
        Salary = salary;
    }

    // Convenience constructor: no salary specified — use a default
    // ': this(name, department, 50000m)' means "call the 3-parameter constructor first"
    public Employee(string name, string department)
        : this(name, department, 50000m) // Calls the main constructor above
    {
        Console.WriteLine("2-param constructor — extra setup here if needed");
    }

    // Minimal constructor: just a name, use defaults for everything else
    public Employee(string name)
        : this(name, "General", 40000m) // Calls the main constructor
    {
        Console.WriteLine("1-param constructor — extra setup here if needed");
    }

    public void Print()
    {
        Console.WriteLine($"{Name} | {Department} | {Salary:C}");
    }
}
```

```csharp
// Each creates a fully valid Employee
Employee e1 = new Employee("Alice", "Engineering", 90000m);
// Output: Main constructor running
e1.Print(); // Alice | Engineering | $90,000.00

Employee e2 = new Employee("Bob", "Marketing");
// Output: Main constructor running
//         2-param constructor — extra setup here if needed
e2.Print(); // Bob | Marketing | $50,000.00

Employee e3 = new Employee("Carol");
// Output: Main constructor running
//         1-param constructor — extra setup here if needed
e3.Print(); // Carol | General | $40,000.00
```

---

## Static Members — Shared Across All Objects

So far, every field and method we've created belongs to a **specific object**. Each `Dog` has its own `Name`. Each `BankAccount` has its own `Balance`.

But sometimes you want something that belongs to the **class itself**, shared by all objects.

Real-world analogy: A company has 500 employees. Each employee has their own name and salary (instance data). But the company has ONE shared printer, ONE shared coffee machine (class/static data). All employees share that one coffee machine.

In code, `static` means "this belongs to the CLASS, not to any specific object."

```csharp
class Counter
{
    // INSTANCE field — each Counter object has its own count
    public int Count { get; private set; }

    // STATIC field — ONE copy shared by ALL Counter objects
    // Tracks how many Counter objects have ever been created
    public static int TotalCreated { get; private set; }

    public Counter()
    {
        Count = 0;
        TotalCreated++; // Every time a Counter is born, increment the static counter
    }

    public void Increment() { Count++; }
}
```

```csharp
Counter c1 = new Counter();
Counter c2 = new Counter();
Counter c3 = new Counter();

c1.Increment();
c1.Increment();
c2.Increment();

Console.WriteLine($"c1.Count: {c1.Count}");          // 2 — c1's own count
Console.WriteLine($"c2.Count: {c2.Count}");          // 1 — c2's own count
Console.WriteLine($"c3.Count: {c3.Count}");          // 0 — c3's own count

// Access static member through the CLASS NAME, not an instance
Console.WriteLine($"TotalCreated: {Counter.TotalCreated}"); // 3 — shared!
```

> **What do you think happens?** After the code above, if you create a fourth Counter, what will `Counter.TotalCreated` be?
>
> **Answer:** 4. The static field increments every time a new Counter is created, regardless of which object you look at.

---

## Static Methods

Static methods also belong to the class, not to instances. You call them on the class name, not on an object.

You already use static methods constantly: `Console.WriteLine(...)` and `Math.Sqrt(...)` are static methods.

```csharp
class MathHelper
{
    // Static method — call as MathHelper.IsEven(4), not new MathHelper().IsEven(4)
    public static bool IsEven(int number)
    {
        return number % 2 == 0;
    }

    public static int Clamp(int value, int min, int max)
    {
        if (value < min) return min;
        if (value > max) return max;
        return value;
    }

    public static int Max(int a, int b)
    {
        return a > b ? a : b;
    }
}
```

```csharp
// Call on the CLASS NAME — no need to create an object
bool result = MathHelper.IsEven(4);        // true
int clamped = MathHelper.Clamp(150, 0, 100); // 100
int max = MathHelper.Max(7, 12);           // 12

Console.WriteLine(result);  // True
Console.WriteLine(clamped); // 100
Console.WriteLine(max);     // 12
```

---

## Static Classes

If a class contains ONLY static members (like `Math` or `Console`), you can declare the whole class as `static`. This prevents anyone from creating an instance of it with `new`.

```csharp
// 'static class' — cannot be instantiated, all members must be static
static class Conversions
{
    // Convert kilometers to miles
    public static double KmToMiles(double km) => km * 0.621371;

    // Convert Celsius to Fahrenheit
    public static double CelsiusToFahrenheit(double c) => c * 9.0 / 5.0 + 32;

    // Convert kilograms to pounds
    public static double KgToLbs(double kg) => kg * 2.20462;
}
```

```csharp
// Use without creating an instance
Console.WriteLine(Conversions.KmToMiles(100));        // 62.1371
Console.WriteLine(Conversions.CelsiusToFahrenheit(0)); // 32
Console.WriteLine(Conversions.KgToLbs(70));           // 154.3234

// This will NOT compile:
// var c = new Conversions(); // Error: cannot create instance of static class
```

---

## Static Factory Methods Pattern

Sometimes you want to give different "modes" of creating an object more descriptive names than constructors allow. Static factory methods solve this.

The idea: instead of `new MyClass(someValue)`, you write `MyClass.CreateFromSomething(someValue)`.

```csharp
class Color
{
    // Private fields — only accessible within the class
    public byte R { get; }
    public byte G { get; }
    public byte B { get; }

    // Private constructor — forces use of the factory methods
    private Color(byte r, byte g, byte b)
    {
        R = r;
        G = g;
        B = b;
    }

    // Factory method 1: create from RGB values (0-255 each)
    public static Color FromRgb(byte r, byte g, byte b)
    {
        return new Color(r, g, b);
    }

    // Factory method 2: create from a hex string like "#FF5733"
    public static Color FromHex(string hex)
    {
        hex = hex.TrimStart('#'); // Remove the # if present
        byte r = Convert.ToByte(hex.Substring(0, 2), 16); // Parse first 2 hex digits
        byte g = Convert.ToByte(hex.Substring(2, 2), 16);
        byte b = Convert.ToByte(hex.Substring(4, 2), 16);
        return new Color(r, g, b);
    }

    // Factory method 3: named colors
    public static Color Red()   => new Color(255, 0, 0);
    public static Color Green() => new Color(0, 255, 0);
    public static Color Blue()  => new Color(0, 0, 255);
    public static Color White() => new Color(255, 255, 255);
    public static Color Black() => new Color(0, 0, 0);

    public override string ToString() => $"rgb({R}, {G}, {B})";
}
```

```csharp
// The intent is clear from the method name
var red    = Color.Red();
var blue   = Color.Blue();
var custom = Color.FromRgb(100, 150, 200);
var orange = Color.FromHex("#FF5733");

Console.WriteLine(red);    // rgb(255, 0, 0)
Console.WriteLine(blue);   // rgb(0, 0, 255)
Console.WriteLine(custom); // rgb(100, 150, 200)
Console.WriteLine(orange); // rgb(255, 87, 51)
```

---

## Constants vs Static Readonly

Two ways to define values that never change:

```csharp
class MathConstants
{
    // 'const' — must be set at compile time, baked into every place that uses it
    // Only for simple types: numbers, strings, bool
    public const double Pi = 3.14159265358979;
    public const int MaxRetries = 3;

    // 'static readonly' — can be set at runtime (e.g., read from config)
    // More flexible than const
    public static readonly DateTime AppStartTime = DateTime.Now; // Set when app starts
    public static readonly string Version = "2.1.0";
}
```

```csharp
// Access both the same way — through the class name
Console.WriteLine(MathConstants.Pi);           // 3.14159265358979
Console.WriteLine(MathConstants.MaxRetries);   // 3
Console.WriteLine(MathConstants.AppStartTime); // Current time when app started
Console.WriteLine(MathConstants.Version);      // 2.1.0

// These will NOT compile:
// MathConstants.Pi = 3.14;          // Error: cannot assign to const
// MathConstants.Version = "3.0.0";  // Error: cannot assign to static readonly
```

| Feature | `const` | `static readonly` |
|---|---|---|
| When evaluated | Compile time | Runtime (once, at class load) |
| Can use complex types | No (primitives only) | Yes (any type) |
| Can call methods | No | Yes |
| Performance | Faster (inlined) | Slightly slower |

---

## Introduction to the Singleton Pattern

Sometimes you want exactly ONE instance of a class to exist in your entire program. This is called the **Singleton** pattern.

Real-world analogy: A country has exactly one President. There cannot be two Presidents simultaneously. Everyone refers to the same President.

```csharp
class AppConfig
{
    // THE one and only instance — stored in a static field
    private static AppConfig? _instance;

    // The configuration data
    public string DatabaseUrl { get; private set; }
    public int MaxConnections { get; private set; }

    // Private constructor — prevents 'new AppConfig()' from outside
    private AppConfig()
    {
        // In a real app, this would read from a config file
        DatabaseUrl = "Server=localhost;Database=myapp";
        MaxConnections = 10;
    }

    // Static property that returns the one instance
    // Creates it the first time it's accessed, then returns the same one every time
    public static AppConfig Instance
    {
        get
        {
            if (_instance == null)
            {
                _instance = new AppConfig(); // First time only
            }
            return _instance; // Always return the same instance
        }
    }
}
```

```csharp
// Everyone uses the same AppConfig object
AppConfig config1 = AppConfig.Instance;
AppConfig config2 = AppConfig.Instance;

// Both variables point to the SAME object
Console.WriteLine(config1 == config2);        // True — same reference!
Console.WriteLine(config1.DatabaseUrl);       // Server=localhost;Database=myapp
Console.WriteLine(config2.MaxConnections);    // 10

// This will NOT compile:
// AppConfig myConfig = new AppConfig(); // Error: constructor is private
```

---

## Try It — Exercises

---

### Exercise 1 — Constructor Basics

**Goal:** Create a `Point3D` class representing a point in 3D space (x, y, z coordinates). Create three constructors: one that takes all three values, one that takes x and y (z defaults to 0), and one that takes no values (everything defaults to 0). Print each point.

**Expected Output:**
```
Point: (1, 2, 3)
Point: (4, 5, 0)
Point: (0, 0, 0)
```

**Solution:**

```csharp
class Point3D
{
    public double X { get; }
    public double Y { get; }
    public double Z { get; }

    // Full constructor
    public Point3D(double x, double y, double z)
    {
        X = x;
        Y = y;
        Z = z;
    }

    // 2D constructor — chains to the 3D one with Z=0
    public Point3D(double x, double y) : this(x, y, 0) { }

    // Origin constructor — chains to the 3D one with all zeros
    public Point3D() : this(0, 0, 0) { }

    public override string ToString() => $"Point: ({X}, {Y}, {Z})";
}

// Usage
var p1 = new Point3D(1, 2, 3);
var p2 = new Point3D(4, 5);
var p3 = new Point3D();

Console.WriteLine(p1); // Point: (1, 2, 3)
Console.WriteLine(p2); // Point: (4, 5, 0)
Console.WriteLine(p3); // Point: (0, 0, 0)
```

---

### Exercise 2 — Static Counter

**Goal:** Create a `Ticket` class. Each ticket gets a unique ID, automatically assigned and incrementing. The current highest ID should be tracked as a static field. Create 5 tickets and print their IDs.

**Expected Output:**
```
Ticket #1
Ticket #2
Ticket #3
Ticket #4
Ticket #5
```

**Solution:**

```csharp
class Ticket
{
    // Static field — ONE copy, shared by ALL Ticket objects
    private static int _nextId = 1;

    // Each ticket has its own unique ID
    public int Id { get; }
    public string Description { get; }

    public Ticket(string description)
    {
        Id = _nextId;  // Assign current next ID
        _nextId++;     // Increment for the next ticket
        Description = description;
    }

    public void Print()
    {
        Console.WriteLine($"Ticket #{Id}: {Description}");
    }
}

// Usage
var t1 = new Ticket("Login issue");
var t2 = new Ticket("Page not loading");
var t3 = new Ticket("Error 500");
var t4 = new Ticket("Performance problem");
var t5 = new Ticket("Feature request");

t1.Print(); // Ticket #1: Login issue
t2.Print(); // Ticket #2: Page not loading
t3.Print(); // Ticket #3: Error 500
t4.Print(); // Ticket #4: Performance problem
t5.Print(); // Ticket #5: Feature request
```

---

### Exercise 3 — Static Utility Class

**Goal:** Create a `StringUtils` static class with these static methods:
- `IsPalindrome(string s)` — returns true if the string reads the same forwards and backwards
- `CountVowels(string s)` — counts a, e, i, o, u
- `Capitalize(string s)` — capitalizes the first letter of each word

**Solution:**

```csharp
static class StringUtils
{
    public static bool IsPalindrome(string s)
    {
        if (string.IsNullOrEmpty(s)) return true;

        // Normalize: lowercase, no spaces
        string clean = s.ToLower().Replace(" ", "");

        // Compare character by character from both ends
        int left = 0;
        int right = clean.Length - 1;

        while (left < right)
        {
            if (clean[left] != clean[right]) return false;
            left++;
            right--;
        }
        return true;
    }

    public static int CountVowels(string s)
    {
        if (string.IsNullOrEmpty(s)) return 0;

        int count = 0;
        string vowels = "aeiouAEIOU";

        foreach (char c in s)
        {
            if (vowels.Contains(c)) count++;
        }
        return count;
    }

    public static string Capitalize(string s)
    {
        if (string.IsNullOrEmpty(s)) return s;

        string[] words = s.Split(' '); // Split on spaces

        for (int i = 0; i < words.Length; i++)
        {
            if (words[i].Length > 0)
            {
                // Uppercase first char, lowercase rest
                words[i] = char.ToUpper(words[i][0]) + words[i].Substring(1).ToLower();
            }
        }

        return string.Join(" ", words); // Rejoin with spaces
    }
}

// Usage
Console.WriteLine(StringUtils.IsPalindrome("racecar"));  // True
Console.WriteLine(StringUtils.IsPalindrome("hello"));    // False
Console.WriteLine(StringUtils.IsPalindrome("A man a plan a canal Panama".Replace(" ", "")));  // True
Console.WriteLine(StringUtils.CountVowels("Hello World")); // 3
Console.WriteLine(StringUtils.Capitalize("the quick brown fox")); // The Quick Brown Fox
```

---

### Exercise 4 — Static Factory Methods

**Goal:** Create a `Fraction` class representing a/b. Add factory methods: `FromIntegers(int a, int b)`, `FromDouble(double value)` (approximates as numerator/1000), and named ones: `Half()`, `Third()`, `Quarter()`. Add a `Simplify()` method.

**Solution:**

```csharp
class Fraction
{
    public int Numerator { get; }
    public int Denominator { get; }

    // Private constructor — forces use of factory methods
    private Fraction(int numerator, int denominator)
    {
        if (denominator == 0) throw new ArgumentException("Denominator cannot be zero.");
        Numerator = numerator;
        Denominator = denominator;
    }

    // Factory methods
    public static Fraction FromIntegers(int numerator, int denominator)
        => new Fraction(numerator, denominator);

    public static Fraction Half()    => new Fraction(1, 2);
    public static Fraction Third()   => new Fraction(1, 3);
    public static Fraction Quarter() => new Fraction(1, 4);

    // Greatest common divisor (for simplification)
    private static int Gcd(int a, int b)
    {
        a = Math.Abs(a);
        b = Math.Abs(b);
        while (b != 0)
        {
            int temp = b;
            b = a % b;
            a = temp;
        }
        return a;
    }

    public Fraction Simplify()
    {
        int gcd = Gcd(Numerator, Denominator);
        return new Fraction(Numerator / gcd, Denominator / gcd);
    }

    public double ToDouble() => (double)Numerator / Denominator;

    public override string ToString() => $"{Numerator}/{Denominator}";
}

// Usage
var half    = Fraction.Half();
var third   = Fraction.Third();
var quarter = Fraction.Quarter();
var custom  = Fraction.FromIntegers(6, 9);

Console.WriteLine(half);             // 1/2
Console.WriteLine(third);            // 1/3
Console.WriteLine(quarter);          // 1/4
Console.WriteLine(custom);           // 6/9
Console.WriteLine(custom.Simplify()); // 2/3
Console.WriteLine(half.ToDouble());   // 0.5
```

---

### Exercise 5 — Constructor Chaining Practice

**Goal:** Create a `DatabaseConnection` class. Fields: Host, Port, DatabaseName, Username, Password. Create 4 constructors using chaining: minimal (just host), host+port, host+port+database, and full (all five).

**Solution:**

```csharp
class DatabaseConnection
{
    public string Host { get; }
    public int Port { get; }
    public string DatabaseName { get; }
    public string Username { get; }
    public string Password { get; }

    // Full constructor — all logic lives here
    public DatabaseConnection(string host, int port, string dbName, string user, string pass)
    {
        Host = host;
        Port = port;
        DatabaseName = dbName;
        Username = user;
        Password = pass;
    }

    // 4 params — uses defaults for password
    public DatabaseConnection(string host, int port, string dbName, string user)
        : this(host, port, dbName, user, "") { }

    // 3 params — uses defaults for user and password
    public DatabaseConnection(string host, int port, string dbName)
        : this(host, port, dbName, "admin", "") { }

    // 2 params — uses default database name, user, password
    public DatabaseConnection(string host, int port)
        : this(host, port, "default_db") { }

    // 1 param — uses default port 5432 (PostgreSQL default)
    public DatabaseConnection(string host)
        : this(host, 5432) { }

    public void PrintConnectionString()
    {
        Console.WriteLine($"Host={Host};Port={Port};Database={DatabaseName};User={Username}");
    }
}

// Usage
var conn1 = new DatabaseConnection("localhost");
var conn2 = new DatabaseConnection("db.example.com", 3306);
var conn3 = new DatabaseConnection("prod.server.com", 5432, "myapp_db");
var conn4 = new DatabaseConnection("192.168.1.1", 5432, "sales", "salesuser", "s3cr3t");

conn1.PrintConnectionString();
conn2.PrintConnectionString();
conn3.PrintConnectionString();
conn4.PrintConnectionString();
```

---

### Exercise 6 — Static vs Instance

**Goal:** Create a `BankAccount` class with a static `TotalAccounts` counter and a static `TotalDeposits` that tracks all deposits across all accounts. Then create 3 accounts, make various deposits, and print the global stats.

**Solution:**

```csharp
class BankAccount
{
    public static int TotalAccounts { get; private set; }
    public static decimal TotalDepositsAllAccounts { get; private set; }

    public string Owner { get; }
    public decimal Balance { get; private set; }
    public int TransactionCount { get; private set; }

    public BankAccount(string owner, decimal openingDeposit)
    {
        Owner = owner;
        Balance = openingDeposit;
        TotalAccounts++;                          // Increment static counter
        TotalDepositsAllAccounts += openingDeposit; // Track global deposits
        TransactionCount = 1;
    }

    public void Deposit(decimal amount)
    {
        Balance += amount;
        TotalDepositsAllAccounts += amount; // Update static total
        TransactionCount++;
        Console.WriteLine($"{Owner}: deposited {amount:C}. Balance: {Balance:C}");
    }
}

// Usage
var alice = new BankAccount("Alice", 500m);
var bob   = new BankAccount("Bob", 1000m);
var carol = new BankAccount("Carol", 250m);

alice.Deposit(200m);
bob.Deposit(500m);
alice.Deposit(100m);
carol.Deposit(750m);

Console.WriteLine($"\n--- Global Stats ---");
Console.WriteLine($"Total Accounts: {BankAccount.TotalAccounts}"); // 3
Console.WriteLine($"Total Deposits: {BankAccount.TotalDepositsAllAccounts:C}");
Console.WriteLine($"\nAlice Balance: {alice.Balance:C}");
Console.WriteLine($"Bob Balance:   {bob.Balance:C}");
Console.WriteLine($"Carol Balance: {carol.Balance:C}");
```

---

### Exercise 7 — Const vs Static Readonly

**Goal:** Create a `Physics` class with physical constants as `const` (speed of light, Planck's constant) and a `static readonly` for the timestamp when the class was first used. Add static methods to use them.

**Solution:**

```csharp
static class Physics
{
    // Constants — never change, ever
    public const double SpeedOfLight = 299_792_458;   // meters per second
    public const double PlanckConstant = 6.626e-34;   // joule-seconds
    public const double GravitationalConstant = 6.674e-11;

    // Static readonly — set at runtime when the class first loads
    public static readonly DateTime LibraryLoadedAt = DateTime.Now;

    // E = mc²: Energy = mass * speed of light squared
    public static double MassToEnergy(double massKg)
    {
        return massKg * SpeedOfLight * SpeedOfLight;
    }

    // v = √(2gh): velocity after falling height h
    public static double FreeFallVelocity(double heightMeters)
    {
        return Math.Sqrt(2 * 9.81 * heightMeters);
    }
}

// Usage
Console.WriteLine($"Speed of light: {Physics.SpeedOfLight:N0} m/s");
Console.WriteLine($"E=mc² for 1kg: {Physics.MassToEnergy(1):E2} joules");
Console.WriteLine($"Free fall from 10m: {Physics.FreeFallVelocity(10):F2} m/s");
Console.WriteLine($"Library loaded: {Physics.LibraryLoadedAt:HH:mm:ss}");
```

---

### Exercise 8 — Simple Singleton

**Goal:** Create a `GameSettings` singleton. It stores difficulty (1-3), volume (0-100), and playerName. Create it from two different places in the code and verify they're the same object.

**Solution:**

```csharp
class GameSettings
{
    private static GameSettings? _instance;

    public int Difficulty { get; set; } = 2;       // Default medium
    public int Volume { get; set; } = 75;           // Default 75%
    public string PlayerName { get; set; } = "Player1";

    // Private constructor prevents 'new GameSettings()'
    private GameSettings() { }

    public static GameSettings Instance
    {
        get
        {
            if (_instance == null)
            {
                _instance = new GameSettings();
                Console.WriteLine("GameSettings created for the first time.");
            }
            return _instance;
        }
    }

    public void Print()
    {
        Console.WriteLine($"Player: {PlayerName} | Difficulty: {Difficulty} | Volume: {Volume}%");
    }
}

// Simulate two different parts of the code accessing settings
var settingsFromMenu = GameSettings.Instance;    // Created first time
settingsFromMenu.PlayerName = "HeroPlayer";
settingsFromMenu.Difficulty = 3;

var settingsFromGame = GameSettings.Instance;    // Returns THE SAME object
Console.WriteLine($"Same object? {object.ReferenceEquals(settingsFromMenu, settingsFromGame)}"); // True

settingsFromGame.Print(); // Shows "HeroPlayer" — it IS the same object
```

---

### Exercise 9 — Constructor with Validation

**Goal:** Create a `DateRange` class that holds a start and end date. The constructor must validate that start is not after end. Add properties for `DurationDays`, `IsInRange(DateTime date)`.

**Solution:**

```csharp
class DateRange
{
    public DateTime Start { get; }
    public DateTime End { get; }

    public DateRange(DateTime start, DateTime end)
    {
        if (start > end)
            throw new ArgumentException("Start date must be before or equal to end date.");

        Start = start;
        End = end;
    }

    // Computed: how many days does this range span?
    public int DurationDays => (End - Start).Days + 1;

    public bool IsInRange(DateTime date)
    {
        return date >= Start && date <= End;
    }

    public override string ToString()
    {
        return $"{Start:yyyy-MM-dd} to {End:yyyy-MM-dd} ({DurationDays} days)";
    }
}

// Usage
var summer = new DateRange(new DateTime(2025, 6, 1), new DateTime(2025, 8, 31));
Console.WriteLine(summer);                                         // 2025-06-01 to 2025-08-31 (92 days)
Console.WriteLine(summer.IsInRange(new DateTime(2025, 7, 15))); // True
Console.WriteLine(summer.IsInRange(new DateTime(2025, 9, 1)));  // False

// This will throw:
try
{
    var invalid = new DateRange(new DateTime(2025, 12, 31), new DateTime(2025, 1, 1));
}
catch (ArgumentException e)
{
    Console.WriteLine($"Error: {e.Message}"); // Start date must be before or equal to end date.
}
```

---

### Exercise 10 — Complete Class Design

**Goal:** Create a `LogEntry` class used in a logging system:
- Static: log level names ("INFO", "WARN", "ERROR"), auto-incrementing ID
- Instance: ID, level (1=INFO, 2=WARN, 3=ERROR), message, timestamp (set automatically in constructor)
- Constructor takes level and message
- Static factory methods: `Info(string msg)`, `Warning(string msg)`, `Error(string msg)`

**Solution:**

```csharp
class LogEntry
{
    // Static — shared across all instances
    private static int _nextId = 1;
    public static readonly string[] LevelNames = { "", "INFO", "WARN", "ERROR" };

    // Instance data
    public int Id { get; }
    public int Level { get; }
    public string Message { get; }
    public DateTime Timestamp { get; }

    // Computed property using static data
    public string LevelName => Level >= 1 && Level <= 3 ? LevelNames[Level] : "UNKNOWN";

    // Private constructor — use factory methods
    private LogEntry(int level, string message)
    {
        if (level < 1 || level > 3) throw new ArgumentException("Level must be 1, 2, or 3.");
        if (string.IsNullOrWhiteSpace(message)) throw new ArgumentException("Message required.");

        Id = _nextId++;
        Level = level;
        Message = message;
        Timestamp = DateTime.Now;
    }

    // Factory methods for clarity
    public static LogEntry Info(string message)    => new LogEntry(1, message);
    public static LogEntry Warning(string message) => new LogEntry(2, message);
    public static LogEntry Error(string message)   => new LogEntry(3, message);

    public override string ToString()
    {
        return $"[{Id:D4}] {Timestamp:HH:mm:ss} [{LevelName}] {Message}";
    }
}

// Usage
var log1 = LogEntry.Info("Application started");
var log2 = LogEntry.Warning("Low memory detected");
var log3 = LogEntry.Error("Database connection failed");
var log4 = LogEntry.Info("User logged in");

Console.WriteLine(log1);
Console.WriteLine(log2);
Console.WriteLine(log3);
Console.WriteLine(log4);
// Output example:
// [0001] 14:32:01 [INFO] Application started
// [0002] 14:32:01 [WARN] Low memory detected
// [0003] 14:32:01 [ERROR] Database connection failed
// [0004] 14:32:01 [INFO] User logged in
```

---

## Challenge Section

**Challenge 1:** Create a `Stopwatch` class (not using `System.Diagnostics.Stopwatch`). Static field tracks how many stopwatches are running. Methods: `Start()`, `Stop()`, `Reset()`, `GetElapsedSeconds()`. Use `DateTime.Now` to track start time.

**Challenge 2:** Design a `RomanNumeral` class. Constructor takes a regular int (1-3999). Computed property `Roman` returns the Roman numeral string. Static method `Parse(string roman)` converts Roman numeral string back to int.

**Challenge 3:** Build a `Matrix2x2` class representing a 2x2 matrix. Constructor takes 4 values. Static factory methods: `Identity()` (1001 matrix), `Zero()`. Instance methods: `Multiply(Matrix2x2 other)` and `Determinant()`. Override `ToString()`.

---

## Key Takeaways

| Concept | Purpose | Syntax |
|---|---|---|
| Constructor | Initialize object at creation | `public ClassName(params) { }` |
| Default constructor | Created by C# if none defined | `new MyClass()` |
| Constructor chaining | Reuse setup code | `: this(args)` |
| `static` field | One copy, shared by all instances | `static int Count` |
| `static` method | Call on class, not instance | `MyClass.MyMethod()` |
| `static` class | Only static members, no instances | `static class Utils { }` |
| `const` | Compile-time constant | `const double Pi = 3.14` |
| `static readonly` | Runtime constant | `static readonly DateTime Now` |
| Factory method | Named alternative to constructor | `MyClass.CreateFrom(...)` |
| Singleton | Exactly one instance | Private constructor + static `Instance` |

**The key distinction:** Instance members (`public string Name`) exist per object. Static members (`public static int Count`) exist once per class, shared by all.
