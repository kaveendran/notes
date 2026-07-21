# Interfaces

## What Is an Interface?

Think about a USB port. It doesn't matter if you plug in a phone, a keyboard, a mouse, a flash drive, or a camera. As long as the device has a USB connector (follows the USB specification), it can plug in. The USB port doesn't need to know what kind of device it is — it just needs to know it follows the contract.

An **interface** is exactly this: a **contract**. It says "any class that implements me must provide these methods and properties." The interface doesn't care HOW you implement them — it only cares that you DO implement them.

Key differences from inheritance:
- A class can inherit from only ONE base class (single inheritance)
- A class can implement MULTIPLE interfaces (multiple contracts)
- Interfaces contain NO implementation — only declarations

---

## Defining an Interface

```csharp
// Interface names conventionally start with 'I' (capital I)
// This is C# convention, not a rule, but everyone follows it
interface IShape
{
    // Interface MEMBERS — no implementation, no access modifiers (all public by default)

    // Properties (no backing field, no { get; set; implementation })
    double Area { get; }          // Read-only — implementers must provide a getter
    double Perimeter { get; }     // Read-only
    string Color { get; set; }    // Read-write

    // Methods (no body)
    void Draw();
    string GetDescription();
}
```

Now a class "implements" the interface:

```csharp
// 'class Circle : IShape' means Circle PROMISES to implement IShape's contract
class Circle : IShape
{
    // We must implement EVERY member listed in IShape

    public double Radius { get; }

    // IShape requires Area — we implement it
    public double Area => Math.PI * Radius * Radius;

    // IShape requires Perimeter — we implement it
    public double Perimeter => 2 * Math.PI * Radius;

    // IShape requires Color — we implement it
    public string Color { get; set; }

    public Circle(double radius, string color)
    {
        Radius = radius;
        Color = color;
    }

    // IShape requires Draw() — we implement it
    public void Draw()
    {
        Console.WriteLine($"Drawing {Color} circle with radius {Radius:F2}");
    }

    // IShape requires GetDescription() — we implement it
    public string GetDescription()
    {
        return $"Circle r={Radius:F2}, Area={Area:F2}";
    }
}

class Rectangle : IShape
{
    public double Width { get; }
    public double Height { get; }

    public double Area => Width * Height;
    public double Perimeter => 2 * (Width + Height);
    public string Color { get; set; }

    public Rectangle(double w, double h, string color)
    {
        Width = w; Height = h; Color = color;
    }

    public void Draw() => Console.WriteLine($"Drawing {Color} rectangle {Width}x{Height}");
    public string GetDescription() => $"Rectangle {Width}x{Height}, Area={Area:F2}";
}
```

```csharp
// An interface type can hold any implementing class
IShape shape1 = new Circle(5, "Red");
IShape shape2 = new Rectangle(4, 6, "Blue");

// Call methods through the interface — polymorphism!
shape1.Draw();                       // Drawing Red circle with radius 5.00
shape2.Draw();                       // Drawing Blue rectangle 4x6
Console.WriteLine(shape1.Area);      // 78.54
Console.WriteLine(shape2.Area);      // 24

// List of shapes
List<IShape> shapes = new List<IShape> { shape1, shape2 };
foreach (IShape s in shapes)
{
    Console.WriteLine(s.GetDescription());
}
```

> **What do you think happens?** If you define an interface `IPrintable` with a method `Print()`, and a class `Dog` implements `IPrintable`, can you store a `Dog` in a variable of type `IPrintable`?
>
> **Answer:** Yes! Exactly like polymorphism with base classes. `IPrintable dog = new Dog();` is perfectly valid.

---

## Implementing Multiple Interfaces

This is where interfaces shine over inheritance. A class can only have ONE parent, but it can implement MANY interfaces.

```csharp
interface ISaveable
{
    string Serialize();           // Convert to a string for saving
    void Deserialize(string data); // Load from a saved string
}

interface IPrintable
{
    void Print();
    void PrintToFile(string filename);
}

interface IValidatable
{
    bool IsValid();
    List<string> GetValidationErrors();
}

// This class implements THREE interfaces at once
// It must fulfill ALL of their contracts
class CustomerRecord : ISaveable, IPrintable, IValidatable
{
    public string Name { get; set; }
    public string Email { get; set; }
    public int Age { get; set; }

    public CustomerRecord(string name, string email, int age)
    {
        Name = name;
        Email = email;
        Age = age;
    }

    // --- ISaveable implementation ---
    public string Serialize()
    {
        return $"{Name}|{Email}|{Age}"; // Simple pipe-separated format
    }

    public void Deserialize(string data)
    {
        string[] parts = data.Split('|');
        Name  = parts[0];
        Email = parts[1];
        Age   = int.Parse(parts[2]);
    }

    // --- IPrintable implementation ---
    public void Print()
    {
        Console.WriteLine($"Customer: {Name} | {Email} | Age {Age}");
    }

    public void PrintToFile(string filename)
    {
        Console.WriteLine($"[Saving to {filename}] {Serialize()}");
    }

    // --- IValidatable implementation ---
    public bool IsValid()
    {
        return GetValidationErrors().Count == 0;
    }

    public List<string> GetValidationErrors()
    {
        var errors = new List<string>();
        if (string.IsNullOrWhiteSpace(Name))  errors.Add("Name is required");
        if (!Email.Contains('@'))             errors.Add("Invalid email");
        if (Age < 0 || Age > 150)             errors.Add("Invalid age");
        return errors;
    }
}
```

```csharp
var customer = new CustomerRecord("Alice", "alice@example.com", 30);

// Use as ISaveable
ISaveable saveable = customer;
string saved = saveable.Serialize();
Console.WriteLine(saved); // Alice|alice@example.com|30

// Use as IPrintable
IPrintable printable = customer;
printable.Print();         // Customer: Alice | alice@example.com | Age 30

// Use as IValidatable
IValidatable validatable = customer;
Console.WriteLine(validatable.IsValid()); // True

// Bad customer
var bad = new CustomerRecord("", "not-an-email", 200);
bad.IsValid(); // false
foreach (string error in bad.GetValidationErrors())
    Console.WriteLine(error);
// Name is required
// Invalid email
// Invalid age
```

---

## Interface vs Abstract Class — When to Use Which

| Feature | Interface | Abstract Class |
|---|---|---|
| Can have implementation | No (C# 8+ has default implementations, but rarely used) | Yes |
| Can have fields | No | Yes |
| Can have constructors | No | Yes |
| Multiple inheritance | Yes — implement many interfaces | No — inherit from one class only |
| IS-A relationship | "Can do" relationship | IS-A relationship |
| When to use | Define a capability/behavior any class can add | Share code among related classes |

**Use an interface when:** You want to define a CAPABILITY that unrelated classes might have.
- `IComparable` — many unrelated types can be compared
- `IDisposable` — many unrelated types need cleanup
- `ISerializable` — many types can be serialized

**Use an abstract class when:** You have a hierarchy of related classes and want to share actual code.
- `Animal` with `Eat()`, `Sleep()` implementations
- `Shape` with common properties and utility methods

```csharp
// These two classes are completely unrelated — but both can fly
class Airplane { }
class Bird { }
class Superman { }

// An interface lets all three implement "flying" without forcing inheritance
interface IFlyable
{
    void TakeOff();
    void Land();
    double MaxAltitude { get; }
}

// Airplane, Bird, Superman can all implement IFlyable
// Even though they're in completely different inheritance hierarchies
```

---

## Common Built-in Interfaces

### IComparable\<T\> — For Sorting

```csharp
// IComparable<T> requires one method: CompareTo(T other)
// Returns: negative if this < other, 0 if equal, positive if this > other

class Temperature : IComparable<Temperature>
{
    public double Celsius { get; }
    public Temperature(double celsius) { Celsius = celsius; }

    // Implement CompareTo — tells sorting algorithms how to order temperatures
    public int CompareTo(Temperature? other)
    {
        if (other == null) return 1; // This > null
        return Celsius.CompareTo(other.Celsius);
    }

    public override string ToString() => $"{Celsius}°C";
}

// Because Temperature implements IComparable<Temperature>, List.Sort() works!
var temps = new List<Temperature>
{
    new Temperature(25),
    new Temperature(10),
    new Temperature(35),
    new Temperature(-5),
    new Temperature(20)
};

temps.Sort(); // Uses CompareTo internally
foreach (var t in temps)
    Console.Write($"{t} "); // -5°C 10°C 20°C 25°C 35°C
```

### IEquatable\<T\> — For Equality

```csharp
class Point : IEquatable<Point>
{
    public double X { get; }
    public double Y { get; }
    public Point(double x, double y) { X = x; Y = y; }

    // IEquatable<Point> requires Equals(Point? other)
    public bool Equals(Point? other)
    {
        if (other == null) return false;
        return X == other.X && Y == other.Y;
    }

    // Override object.Equals too for consistency
    public override bool Equals(object? obj) => Equals(obj as Point);

    // Always override GetHashCode when you override Equals
    public override int GetHashCode() => HashCode.Combine(X, Y);

    public override string ToString() => $"({X}, {Y})";
}

var p1 = new Point(3, 4);
var p2 = new Point(3, 4);
var p3 = new Point(1, 2);

Console.WriteLine(p1.Equals(p2)); // True — same coordinates
Console.WriteLine(p1.Equals(p3)); // False
Console.WriteLine(p1 == p2);      // False — == compares references by default
```

### IDisposable — For Resource Cleanup

```csharp
// IDisposable requires one method: Dispose()
// Use it for classes that hold external resources (files, connections, etc.)

class DatabaseConnection : IDisposable
{
    private bool _isOpen;
    private bool _disposed;

    public DatabaseConnection(string connectionString)
    {
        Console.WriteLine("Opening database connection...");
        _isOpen = true;
    }

    public void ExecuteQuery(string sql)
    {
        if (_disposed) throw new ObjectDisposedException(nameof(DatabaseConnection));
        Console.WriteLine($"Executing: {sql}");
    }

    // IDisposable implementation — clean up resources
    public void Dispose()
    {
        if (!_disposed)
        {
            Console.WriteLine("Closing database connection.");
            _isOpen = false;
            _disposed = true;
        }
    }
}

// 'using' statement automatically calls Dispose() when the block ends
// Even if an exception is thrown inside the block!
using (var conn = new DatabaseConnection("Server=localhost"))
{
    conn.ExecuteQuery("SELECT * FROM Users");
    conn.ExecuteQuery("UPDATE Products SET Price = 10");
} // Dispose() is called here automatically

// Modern syntax: using declaration (no block needed)
using var conn2 = new DatabaseConnection("Server=localhost");
conn2.ExecuteQuery("DELETE FROM Logs WHERE Date < '2020'");
// conn2.Dispose() called when it goes out of scope
```

---

## Complete Example: IPayable Interface

```csharp
interface IPayable
{
    decimal GetPaymentAmount();
    string GetPaymentDescription();
}

// Different entities that can receive payment — unrelated in inheritance
class Employee : IPayable
{
    public string Name { get; }
    public decimal WeeklySalary { get; }

    public Employee(string name, decimal weeklySalary)
    {
        Name = name;
        WeeklySalary = weeklySalary;
    }

    public decimal GetPaymentAmount() => WeeklySalary;
    public string GetPaymentDescription() => $"Employee: {Name} — Weekly Salary";
}

class Invoice : IPayable
{
    public string Description { get; }
    public int Quantity { get; }
    public decimal PricePerItem { get; }

    public Invoice(string description, int qty, decimal price)
    {
        Description = description;
        Quantity = qty;
        PricePerItem = price;
    }

    public decimal GetPaymentAmount() => Quantity * PricePerItem;
    public string GetPaymentDescription() => $"Invoice: {Description} x{Quantity} @ {PricePerItem:C}";
}

class FreelanceContract : IPayable
{
    public string ContractorName { get; }
    public decimal HourlyRate { get; }
    public int HoursWorked { get; }

    public FreelanceContract(string name, decimal rate, int hours)
    {
        ContractorName = name;
        HourlyRate = rate;
        HoursWorked = hours;
    }

    public decimal GetPaymentAmount() => HourlyRate * HoursWorked;
    public string GetPaymentDescription() => $"Freelance: {ContractorName} {HoursWorked}h @ {HourlyRate:C}/h";
}
```

```csharp
// A list of completely different things — all linked by IPayable
List<IPayable> payables = new List<IPayable>
{
    new Employee("Alice Smith", 1200m),
    new Invoice("Office Supplies", 50, 2.99m),
    new FreelanceContract("Bob Designer", 75m, 40),
    new Employee("Carol Jones", 950m),
    new Invoice("Server Hosting", 1, 299m)
};

Console.WriteLine("=== Payment Run ===");
decimal totalPaid = 0;
foreach (IPayable item in payables)
{
    decimal amount = item.GetPaymentAmount();
    totalPaid += amount;
    Console.WriteLine($"  {item.GetPaymentDescription()} → {amount:C}");
}
Console.WriteLine($"  TOTAL: {totalPaid:C}");
```

**Output:**
```
=== Payment Run ===
  Employee: Alice Smith — Weekly Salary → $1,200.00
  Invoice: Office Supplies x50 @ $2.99 → $149.50
  Freelance: Bob Designer 40h @ $75.00/h → $3,000.00
  Employee: Carol Jones — Weekly Salary → $950.00
  Invoice: Server Hosting x1 @ $299.00 → $299.00
  TOTAL: $5,598.50
```

---

## Teaser: Dependency Inversion

Interfaces enable a powerful design principle: your code should depend on abstractions (interfaces), not concrete classes.

```csharp
// Instead of this (depends on concrete EmailSender):
class OrderService
{
    private EmailSender _emailer = new EmailSender(); // Tightly coupled!
    public void PlaceOrder() { _emailer.Send("Order placed"); }
}

// Do this (depends on the IMessageSender interface):
interface IMessageSender
{
    void Send(string message);
}

class EmailSender : IMessageSender
{
    public void Send(string message) => Console.WriteLine($"Email: {message}");
}

class SmsSender : IMessageSender
{
    public void Send(string message) => Console.WriteLine($"SMS: {message}");
}

class OrderService
{
    private IMessageSender _sender; // Depends on interface!

    // The concrete implementation is "injected" in
    public OrderService(IMessageSender sender)
    {
        _sender = sender;
    }

    public void PlaceOrder()
    {
        _sender.Send("Order placed!"); // Doesn't care if it's email, SMS, or anything else
    }
}

// Now we can easily swap out the sender type:
var service1 = new OrderService(new EmailSender());
service1.PlaceOrder(); // Sends email

var service2 = new OrderService(new SmsSender());
service2.PlaceOrder(); // Sends SMS — same code, different behavior!
```

This is the foundation of testable, maintainable software.

---

## Try It — Exercises

---

### Exercise 1 — IShape Interface

**Goal:** Define an `IShape` interface with `Area`, `Perimeter`, and `Describe()`. Implement it in `Circle`, `Rectangle`, `Triangle`. Create a mixed list, print each shape's info, and calculate total area.

**Solution:**

```csharp
interface IShape
{
    double Area { get; }
    double Perimeter { get; }
    void Describe();
}

class Circle : IShape
{
    public double Radius { get; }
    public Circle(double r) { Radius = r; }
    public double Area => Math.PI * Radius * Radius;
    public double Perimeter => 2 * Math.PI * Radius;
    public void Describe() => Console.WriteLine($"Circle r={Radius:F2}: Area={Area:F2}, Perim={Perimeter:F2}");
}

class Rectangle : IShape
{
    public double W { get; }
    public double H { get; }
    public Rectangle(double w, double h) { W = w; H = h; }
    public double Area => W * H;
    public double Perimeter => 2 * (W + H);
    public void Describe() => Console.WriteLine($"Rectangle {W}x{H}: Area={Area:F2}, Perim={Perimeter:F2}");
}

class Triangle : IShape
{
    public double A { get; }
    public double B { get; }
    public double C { get; }
    public Triangle(double a, double b, double c) { A = a; B = b; C = c; }
    public double Area
    {
        get
        {
            double s = (A + B + C) / 2;
            return Math.Sqrt(s * (s - A) * (s - B) * (s - C));
        }
    }
    public double Perimeter => A + B + C;
    public void Describe() => Console.WriteLine($"Triangle {A},{B},{C}: Area={Area:F2}, Perim={Perimeter:F2}");
}

// Usage
List<IShape> shapes = new List<IShape>
{
    new Circle(5), new Rectangle(4, 6), new Triangle(3, 4, 5),
    new Circle(3), new Rectangle(10, 2)
};

foreach (var s in shapes) s.Describe();
double total = 0;
foreach (var s in shapes) total += s.Area;
Console.WriteLine($"Total area: {total:F2}");
```

---

### Exercise 2 — IComparable Sorting

**Goal:** Create a `Student` class that implements `IComparable<Student>`, sorted by GPA descending. Create 6 students, sort them, and print in order.

**Solution:**

```csharp
class Student : IComparable<Student>
{
    public string Name { get; }
    public double GPA { get; }

    public Student(string name, double gpa) { Name = name; GPA = gpa; }

    // Sort by GPA DESCENDING (highest first)
    // Negate the comparison: if GPA is higher, this should sort first
    public int CompareTo(Student? other)
    {
        if (other == null) return 1;
        return other.GPA.CompareTo(GPA); // Note: other first = descending
    }

    public override string ToString() => $"{Name} ({GPA:F2})";
}

// Usage
var students = new List<Student>
{
    new Student("Alice", 3.8),
    new Student("Bob", 2.9),
    new Student("Carol", 3.5),
    new Student("Dave", 4.0),
    new Student("Eve", 3.2),
    new Student("Frank", 3.8)
};

students.Sort(); // Uses CompareTo — sorts by GPA descending

Console.WriteLine("Students ranked by GPA:");
for (int i = 0; i < students.Count; i++)
    Console.WriteLine($"  {i + 1}. {students[i]}");
// 1. Dave (4.00)
// 2. Alice (3.80)
// 3. Frank (3.80)
// 4. Carol (3.50)
// 5. Eve (3.20)
// 6. Bob (2.90)
```

---

### Exercise 3 — Multiple Interface Implementation

**Goal:** Create interfaces `ISwimmable`, `IFlyable`, `IRunnable`. Create Duck (swims, flies, runs), Penguin (swims, runs), Eagle (flies). Call each animal's abilities.

**Solution:**

```csharp
interface ISwimmable { void Swim(); }
interface IFlyable   { void Fly();  }
interface IRunnable  { void Run();  }

class Duck : ISwimmable, IFlyable, IRunnable
{
    public string Name { get; }
    public Duck(string name) { Name = name; }
    public void Swim() => Console.WriteLine($"{Name} is swimming.");
    public void Fly()  => Console.WriteLine($"{Name} is flying.");
    public void Run()  => Console.WriteLine($"{Name} is running (waddling).");
}

class Penguin : ISwimmable, IRunnable
{
    public string Name { get; }
    public Penguin(string name) { Name = name; }
    public void Swim() => Console.WriteLine($"{Name} is swimming gracefully.");
    public void Run()  => Console.WriteLine($"{Name} is running (sliding on belly).");
}

class Eagle : IFlyable
{
    public string Name { get; }
    public Eagle(string name) { Name = name; }
    public void Fly() => Console.WriteLine($"{Name} is soaring high.");
}

// Usage
var donald = new Duck("Donald");
var tux    = new Penguin("Tux");
var sam    = new Eagle("Sam");

donald.Swim(); donald.Fly(); donald.Run();
tux.Swim(); tux.Run();
sam.Fly();

// Polymorphism through interfaces
var swimmers = new List<ISwimmable> { donald, tux };
Console.WriteLine("\nAll swimmers:");
foreach (var s in swimmers) s.Swim();

var flyers = new List<IFlyable> { donald, sam };
Console.WriteLine("\nAll flyers:");
foreach (var f in flyers) f.Fly();
```

---

### Exercise 4 — IStorable Interface

**Goal:** Create `IStorable` with `Save(string filename)` and `Load(string filename)`. Implement in `UserPreferences` and `GameSave` classes. Demonstrate saving and loading.

**Solution:**

```csharp
interface IStorable
{
    void Save(string filename);
    void Load(string filename);
}

class UserPreferences : IStorable
{
    public string Theme { get; set; } = "Light";
    public int FontSize { get; set; } = 14;
    public bool NotificationsOn { get; set; } = true;

    public void Save(string filename)
    {
        string data = $"Theme={Theme};FontSize={FontSize};Notifications={NotificationsOn}";
        Console.WriteLine($"[Saving to {filename}]: {data}");
        // In real code: File.WriteAllText(filename, data);
    }

    public void Load(string filename)
    {
        // In real code: string data = File.ReadAllText(filename);
        string data = "Theme=Dark;FontSize=16;Notifications=False"; // Simulated
        Console.WriteLine($"[Loading from {filename}]: {data}");

        foreach (string part in data.Split(';'))
        {
            string[] kv = part.Split('=');
            switch (kv[0])
            {
                case "Theme":         Theme = kv[1]; break;
                case "FontSize":      FontSize = int.Parse(kv[1]); break;
                case "Notifications": NotificationsOn = bool.Parse(kv[1]); break;
            }
        }
    }

    public void Print() => Console.WriteLine($"Theme={Theme}, Font={FontSize}, Notifs={NotificationsOn}");
}

class GameSave : IStorable
{
    public int Level { get; set; }
    public int Score { get; set; }
    public string PlayerName { get; set; }

    public GameSave(string playerName) { PlayerName = playerName; }

    public void Save(string filename)
    {
        Console.WriteLine($"[Saving game to {filename}]: {PlayerName} Lv{Level} Score:{Score}");
    }

    public void Load(string filename)
    {
        Console.WriteLine($"[Loading game from {filename}]");
        Level = 5; Score = 12450; // Simulated load
    }

    public void Print() => Console.WriteLine($"{PlayerName}: Level {Level}, Score {Score}");
}

// Usage
var prefs = new UserPreferences();
prefs.Print();          // Theme=Light, Font=14, Notifs=True
prefs.Save("prefs.cfg");
prefs.Load("prefs.cfg");
prefs.Print();          // Theme=Dark, Font=16, Notifs=False

var game = new GameSave("HeroPlayer");
game.Level = 3;
game.Score = 5000;
game.Save("save.dat");
game.Load("save.dat");
game.Print();           // HeroPlayer: Level 5, Score 12450
```

---

### Exercise 5 — Interface as Parameter

**Goal:** Write a method `PrintAll(IEnumerable<IPrintable> items)` that calls `Print()` on each item. Create `Report`, `Invoice`, `Receipt` each implementing `IPrintable`. Call `PrintAll` with a mixed list.

**Solution:**

```csharp
interface IPrintable
{
    void Print();
    string GetTitle();
}

class Report : IPrintable
{
    public string Title { get; }
    public string Content { get; }
    public Report(string title, string content) { Title = title; Content = content; }
    public string GetTitle() => $"REPORT: {Title}";
    public void Print()
    {
        Console.WriteLine($"=== {GetTitle()} ===");
        Console.WriteLine(Content);
    }
}

class Invoice : IPrintable
{
    public int Number { get; }
    public decimal Amount { get; }
    public Invoice(int number, decimal amount) { Number = number; Amount = amount; }
    public string GetTitle() => $"INVOICE #{Number}";
    public void Print() => Console.WriteLine($"{GetTitle()}: {Amount:C}");
}

class Receipt : IPrintable
{
    public string Store { get; }
    public decimal Total { get; }
    public Receipt(string store, decimal total) { Store = store; Total = total; }
    public string GetTitle() => $"RECEIPT: {Store}";
    public void Print() => Console.WriteLine($"{GetTitle()} — Total: {Total:C}");
}

static void PrintAll(IEnumerable<IPrintable> items)
{
    foreach (var item in items)
    {
        item.Print();
        Console.WriteLine("---");
    }
}

// Usage
var documents = new List<IPrintable>
{
    new Report("Q4 Sales", "Sales increased by 15% in Q4."),
    new Invoice(1042, 499.99m),
    new Receipt("Coffee Shop", 4.75m),
    new Invoice(1043, 129.00m),
    new Report("Risk Assessment", "Low risk detected in all areas.")
};

PrintAll(documents);
```

---

### Exercise 6 — IDisposable Resource Cleanup

**Goal:** Create a `LogFile` class that implements `IDisposable`. When opened, it prints "Log opened." When Dispose is called, it prints "Log closed." Show the `using` statement working.

**Solution:**

```csharp
class LogFile : IDisposable
{
    private string _filename;
    private bool _disposed = false;
    private int _entryCount = 0;

    public LogFile(string filename)
    {
        _filename = filename;
        Console.WriteLine($"Log '{filename}' opened.");
    }

    public void Write(string entry)
    {
        if (_disposed) throw new ObjectDisposedException(nameof(LogFile));
        _entryCount++;
        Console.WriteLine($"  [{_entryCount:D3}] {entry}");
    }

    public void Dispose()
    {
        if (!_disposed)
        {
            Console.WriteLine($"Log '{_filename}' closed ({_entryCount} entries written).");
            _disposed = true;
        }
    }
}

// Usage — using statement guarantees Dispose is called
Console.WriteLine("--- Using statement example ---");
using (var log = new LogFile("app.log"))
{
    log.Write("Application started");
    log.Write("User logged in");
    log.Write("Processing complete");
} // Dispose() called here automatically!

Console.WriteLine("\n--- Modern using declaration ---");
using var log2 = new LogFile("error.log");
log2.Write("Error occurred");
log2.Write("Retry succeeded");
// log2.Dispose() called when log2 goes out of scope
```

---

### Exercise 7 — IComparable + IEquatable

**Goal:** Create a `Temperature` class implementing both `IComparable<Temperature>` and `IEquatable<Temperature>`. Sort a list and find duplicates.

**Solution:**

```csharp
class Temperature : IComparable<Temperature>, IEquatable<Temperature>
{
    public double Value { get; }
    public string Scale { get; }

    public Temperature(double value, string scale = "C")
    {
        Value = value;
        Scale = scale.ToUpper();
    }

    // Get value in Celsius for comparison
    private double ToCelsius()
    {
        return Scale switch
        {
            "F" => (Value - 32) * 5 / 9,
            "K" => Value - 273.15,
            _   => Value  // Already Celsius
        };
    }

    public int CompareTo(Temperature? other)
    {
        if (other == null) return 1;
        return ToCelsius().CompareTo(other.ToCelsius());
    }

    public bool Equals(Temperature? other)
    {
        if (other == null) return false;
        return Math.Abs(ToCelsius() - other.ToCelsius()) < 0.001;
    }

    public override bool Equals(object? obj) => Equals(obj as Temperature);
    public override int GetHashCode() => Math.Round(ToCelsius(), 3).GetHashCode();

    public override string ToString() => $"{Value}°{Scale}";
}

// Usage
var temps = new List<Temperature>
{
    new Temperature(100, "C"),   // Boiling
    new Temperature(212, "F"),   // Also boiling!
    new Temperature(0, "C"),     // Freezing
    new Temperature(373.15, "K"), // Also boiling!
    new Temperature(37, "C"),    // Body temp
    new Temperature(-10, "C")   // Cold
};

temps.Sort();
Console.WriteLine("Sorted temperatures:");
foreach (var t in temps) Console.WriteLine($"  {t}");

// Check equality
Console.WriteLine($"\n100°C == 212°F? {new Temperature(100).Equals(new Temperature(212, "F"))}"); // True
Console.WriteLine($"0°C == 0°F? {new Temperature(0).Equals(new Temperature(0, "F"))}");           // False
```

---

### Exercise 8 — Dependency Injection with Interface

**Goal:** Create `ILogger` interface with `Log(string message)`. Create `ConsoleLogger` and `NullLogger` (does nothing). Create `UserService` that takes `ILogger` in constructor. Show how the service works with both loggers.

**Solution:**

```csharp
interface ILogger
{
    void Log(string message);
}

class ConsoleLogger : ILogger
{
    public void Log(string message) => Console.WriteLine($"[LOG] {message}");
}

class NullLogger : ILogger
{
    public void Log(string message) { } // Does nothing — used in tests or when logging disabled
}

class FileLogger : ILogger
{
    private string _logFile;
    public FileLogger(string file) { _logFile = file; }
    public void Log(string message) => Console.WriteLine($"[FILE:{_logFile}] {message}");
}

class UserService
{
    private ILogger _logger;
    private List<string> _users = new List<string>();

    // Logger is injected — UserService doesn't care WHICH logger
    public UserService(ILogger logger)
    {
        _logger = logger;
    }

    public void CreateUser(string name)
    {
        _users.Add(name);
        _logger.Log($"User created: {name}");
    }

    public void DeleteUser(string name)
    {
        if (_users.Remove(name))
            _logger.Log($"User deleted: {name}");
        else
            _logger.Log($"User not found: {name}");
    }
}

// Usage
Console.WriteLine("--- With Console Logger ---");
var service1 = new UserService(new ConsoleLogger());
service1.CreateUser("Alice");
service1.CreateUser("Bob");
service1.DeleteUser("Alice");

Console.WriteLine("\n--- With File Logger ---");
var service2 = new UserService(new FileLogger("users.log"));
service2.CreateUser("Carol");
service2.DeleteUser("Dave"); // Not found

Console.WriteLine("\n--- With Null Logger (silent) ---");
var service3 = new UserService(new NullLogger());
service3.CreateUser("Eve"); // No output
```

---

### Exercise 9 — IPayable System

**Goal:** Create `IPayable` with `GetAmount()` and `GetDescription()`. Create `SalaryPayment`, `CommissionPayment`, `ReimbursementPayment`. Process all in a batch and print total.

**Solution:**

```csharp
interface IPayable
{
    decimal GetAmount();
    string GetDescription();
}

class SalaryPayment : IPayable
{
    private string _employee;
    private decimal _amount;
    public SalaryPayment(string employee, decimal amount) { _employee = employee; _amount = amount; }
    public decimal GetAmount() => _amount;
    public string GetDescription() => $"Salary — {_employee}";
}

class CommissionPayment : IPayable
{
    private string _salesperson;
    private decimal _sales;
    private decimal _rate;

    public CommissionPayment(string name, decimal sales, decimal rate)
    {
        _salesperson = name; _sales = sales; _rate = rate;
    }

    public decimal GetAmount() => _sales * _rate;
    public string GetDescription() => $"Commission — {_salesperson} ({_rate:P0} of {_sales:C})";
}

class ReimbursementPayment : IPayable
{
    private string _employee;
    private string _reason;
    private decimal _amount;

    public ReimbursementPayment(string emp, string reason, decimal amount)
    {
        _employee = emp; _reason = reason; _amount = amount;
    }

    public decimal GetAmount() => _amount;
    public string GetDescription() => $"Reimbursement — {_employee} ({_reason})";
}

// Usage
var payments = new List<IPayable>
{
    new SalaryPayment("Alice", 3500m),
    new CommissionPayment("Bob", 25000m, 0.05m),
    new ReimbursementPayment("Carol", "Travel", 342.50m),
    new SalaryPayment("Dave", 4200m),
    new ReimbursementPayment("Eve", "Equipment", 599.99m)
};

decimal total = 0;
Console.WriteLine("=== Payment Batch ===");
foreach (var p in payments)
{
    decimal amt = p.GetAmount();
    total += amt;
    Console.WriteLine($"  {p.GetDescription()}: {amt:C}");
}
Console.WriteLine($"  TOTAL: {total:C}");
```

---

### Exercise 10 — Interface Checking with `is`

**Goal:** Mix objects implementing different interfaces in one list. Write code to call interface-specific methods only on objects that implement the relevant interface.

**Solution:**

```csharp
interface IPrintable { void Print(); }
interface ISaveable  { void Save();  }
interface IShareable { void Share(); }

class Document : IPrintable, ISaveable
{
    public string Name { get; }
    public Document(string name) { Name = name; }
    public void Print() => Console.WriteLine($"Printing document: {Name}");
    public void Save() => Console.WriteLine($"Saving document: {Name}");
}

class Photo : IPrintable, IShareable
{
    public string Name { get; }
    public Photo(string name) { Name = name; }
    public void Print() => Console.WriteLine($"Printing photo: {Name}");
    public void Share() => Console.WriteLine($"Sharing photo: {Name} online");
}

class Video : ISaveable, IShareable
{
    public string Name { get; }
    public Video(string name) { Name = name; }
    public void Save() => Console.WriteLine($"Saving video: {Name}");
    public void Share() => Console.WriteLine($"Uploading video: {Name}");
}

// Usage
object[] items = {
    new Document("Resume"),
    new Photo("Vacation.jpg"),
    new Video("Birthday.mp4"),
    new Document("Contract"),
    new Photo("Profile.png")
};

Console.WriteLine("--- Printing everything printable ---");
foreach (var item in items)
    if (item is IPrintable printable) printable.Print();

Console.WriteLine("\n--- Saving everything saveable ---");
foreach (var item in items)
    if (item is ISaveable saveable) saveable.Save();

Console.WriteLine("\n--- Sharing everything shareable ---");
foreach (var item in items)
    if (item is IShareable shareable) shareable.Share();
```

---

## Challenge Section

**Challenge 1:** Build a plugin system using interfaces:
- `IPlugin` interface with `Name`, `Version`, `Initialize()`, `Execute()`, `Shutdown()`
- Create `EncryptionPlugin`, `CompressionPlugin`, `LoggingPlugin`
- Write a `PluginManager` that loads plugins, runs them all, and shuts them down

**Challenge 2:** Create a full `IRepository<T>` interface pattern:
- Methods: `Add(T item)`, `Remove(int id)`, `GetById(int id)`, `GetAll()`, `Update(T item)`
- Implement `InMemoryRepository<T>` using a list
- Test with a `Product` entity

**Challenge 3:** Build a media player interface hierarchy:
- `IPlayable`: `Play()`, `Pause()`, `Stop()`, `Duration`
- `ISeekable`: `SeekTo(TimeSpan position)`
- `IVolumeControllable`: `SetVolume(int percent)`, `Mute()`, `Unmute()`
- `MP3Player` implements all three
- `VideoPlayer` implements all three plus adds `SetSubtitles(string language)`

---

## Key Takeaways

| Concept | What It Means |
|---|---|
| Interface | A contract: "I promise to have these methods/properties" |
| `interface IName` | Defines the contract |
| `class Foo : IBar` | Foo implements the IBar contract |
| Multiple interfaces | A class can implement many interfaces |
| Interface type variable | Holds any object implementing that interface |
| `IComparable<T>` | Enables sorting |
| `IEquatable<T>` | Enables equality comparison |
| `IDisposable` | Enables resource cleanup via `using` |

**The USB analogy revisited:** Interfaces are like USB ports. You can plug in any device that has a USB connector (implements the interface). The code that uses the interface doesn't need to know what specific device is plugged in — it just knows it can use the USB protocol (the interface methods). You can swap devices (implementations) without changing the socket (the calling code).
