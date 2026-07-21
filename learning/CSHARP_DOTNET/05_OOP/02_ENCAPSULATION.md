# Encapsulation

## The Problem Without Encapsulation

Imagine a bank. You walk in and say: "I'd like to change my account balance to $10,000,000."

The bank says no. Why? Because if anyone could directly change balances, the entire banking system would collapse. Instead, the only ways to change your balance are:
- **Deposit** (add money via a controlled process)
- **Withdraw** (remove money via a controlled process, only if funds exist)

The bank's rules enforce that the balance can only be changed in valid, predictable ways.

This is exactly what **encapsulation** does in programming:

> **Encapsulation** = Hiding the internal data of an object and only allowing access through controlled methods and properties.

Think of encapsulation as a **vending machine**. You can see the items inside through the glass. You can press buttons (the public interface). But you cannot reach in and grab items directly. The internal mechanism is hidden — you interact with it only through the approved buttons.

---

## The Problem Without Encapsulation (In Code)

```csharp
// WITHOUT encapsulation — dangerous!
class BankAccount
{
    // 'public' means ANYONE can read or write this field directly
    public decimal Balance;
}

BankAccount account = new BankAccount();
account.Balance = 1000;      // Fine, opening balance

// But nothing stops this:
account.Balance = -999999;   // Illegal! But C# allows it
account.Balance = 9999999;   // Fraud! But C# allows it

// There's no control. The data can be corrupted easily.
```

This is a bug waiting to happen. The `Balance` field has no guards.

---

## Access Modifiers — The Four Locks

C# gives you **access modifiers** that control who can see and use each piece of code.

| Modifier | Who Can Access It |
|---|---|
| `public` | Anyone, anywhere |
| `private` | Only code INSIDE the same class |
| `protected` | Only code inside the same class OR in a subclass (covered in Inheritance) |
| `internal` | Only code inside the same project (assembly) |
| `protected internal` | Same project OR subclasses |
| `private protected` | Subclasses within the same project only |

As a beginner, focus on `public`, `private`, and `protected`.

**The general rule:** Make things as private as possible. Only expose what needs to be exposed.

```csharp
class Example
{
    public string PublicField = "Anyone can see and change me";    // Visible everywhere
    private string _privateField = "Only I can use this";          // Hidden from outside
    protected string _protectedField = "Me and my children";       // Covered in inheritance
    internal string InternalField = "Only within this project";    // Project-level
}
```

---

## Properties with Validation

The most important pattern in encapsulation: **private field + public property with validation**.

```csharp
class Person
{
    // Private backing field — the actual data lives here
    // Named with underscore by convention to mark it as private
    private string _name;
    private int _age;

    // Public property for Name — anyone can read, but set validates
    public string Name
    {
        get
        {
            return _name; // Return the stored value
        }
        set
        {
            // 'value' is the special keyword for what the caller is trying to set
            if (string.IsNullOrWhiteSpace(value))
            {
                // Reject empty or whitespace names
                throw new ArgumentException("Name cannot be empty.");
            }
            _name = value; // Valid — store it
        }
    }

    // Public property for Age — only accepts 0-150
    public int Age
    {
        get { return _age; }
        set
        {
            if (value < 0 || value > 150)
            {
                throw new ArgumentOutOfRangeException("Age must be between 0 and 150.");
            }
            _age = value;
        }
    }

    public Person(string name, int age)
    {
        // These go through the property setters — validation runs automatically!
        Name = name;
        Age = age;
    }
}
```

```csharp
Person alice = new Person("Alice", 30); // Fine
Console.WriteLine(alice.Name); // Alice
Console.WriteLine(alice.Age);  // 30

alice.Age = 25; // Fine — updates the age

// These will throw exceptions:
// alice.Name = "";       // ArgumentException: Name cannot be empty.
// alice.Age = -5;        // ArgumentOutOfRangeException: Age must be between 0 and 150.
// alice.Age = 999;       // ArgumentOutOfRangeException
```

> **What do you think happens?** If you set `alice.Age = 200`, what will C# do?
>
> **Answer:** C# will throw an `ArgumentOutOfRangeException`. The program will crash (unless you handle the exception with try-catch, which we cover in Chapter 6). The assignment will never happen.

---

## Private Setters — Read-Only from Outside

Sometimes you want a property that anyone can read, but only the class itself can write:

```csharp
class BankAccount
{
    // public get = anyone can READ the balance
    // private set = ONLY this class can CHANGE the balance
    public decimal Balance { get; private set; }

    public string AccountNumber { get; }  // No setter at all — truly read-only after construction

    public BankAccount(string accountNumber, decimal openingBalance)
    {
        AccountNumber = accountNumber; // Can only be set here — in the constructor
        Balance = openingBalance;
    }

    // The ONLY way to change Balance from outside is via these methods
    public void Deposit(decimal amount)
    {
        if (amount <= 0) throw new ArgumentException("Deposit must be positive.");
        Balance += amount; // 'private set' allows this from within the class
    }

    public bool Withdraw(decimal amount)
    {
        if (amount <= 0 || amount > Balance) return false;
        Balance -= amount;
        return true;
    }
}
```

```csharp
BankAccount acct = new BankAccount("ACC-001", 500m);

Console.WriteLine(acct.Balance); // 500 — reading works fine

acct.Deposit(100);               // OK — using the approved method
acct.Withdraw(50);               // OK — using the approved method

// These will NOT compile:
// acct.Balance = 9999;         // Error: property or indexer cannot be assigned to — it is read only
// acct.AccountNumber = "NEW";  // Error: no setter at all
```

---

## Computed Properties — Properties with Logic

A property does not need to store data. It can calculate its value from other fields.

Analogy: your car's speedometer does not store your speed — it calculates it from how fast the wheels are spinning. The displayed speed is computed, not stored.

```csharp
class Circle
{
    // This field stores the actual data
    private double _radius;

    public double Radius
    {
        get { return _radius; }
        set
        {
            if (value < 0) throw new ArgumentException("Radius cannot be negative.");
            _radius = value;
        }
    }

    // These properties COMPUTE their values — no backing field needed
    // They are recalculated every time they are read
    public double Diameter
    {
        get { return _radius * 2; } // Diameter is always twice the radius
    }

    public double Circumference
    {
        get { return 2 * Math.PI * _radius; } // C = 2πr
    }

    public double Area
    {
        get { return Math.PI * _radius * _radius; } // A = πr²
    }

    public Circle(double radius)
    {
        Radius = radius; // Goes through the setter — validates the value
    }
}
```

```csharp
Circle c = new Circle(5);

Console.WriteLine($"Radius:        {c.Radius}");           // 5
Console.WriteLine($"Diameter:      {c.Diameter}");         // 10
Console.WriteLine($"Circumference: {c.Circumference:F2}"); // 31.42
Console.WriteLine($"Area:          {c.Area:F2}");          // 78.54

c.Radius = 10; // Change radius
Console.WriteLine($"New Area:      {c.Area:F2}");          // 314.16 — auto-updated!
```

Notice: we changed only `Radius`, but `Diameter`, `Circumference`, and `Area` all updated automatically because they are computed from `Radius` each time they are read.

---

## Why Encapsulation Prevents Bugs

Let's look at a concrete example of a bug that encapsulation catches:

```csharp
// BAD — no encapsulation
class Product
{
    public string Name;
    public decimal Price;
    public int StockCount;
}

Product p = new Product();
p.Price = -50.00m;    // Negative price — nonsense but allowed
p.StockCount = -100;  // Negative stock — impossible but allowed
```

```csharp
// GOOD — with encapsulation
class Product
{
    public string Name { get; set; }

    private decimal _price;
    public decimal Price
    {
        get { return _price; }
        set
        {
            if (value < 0) throw new ArgumentException("Price cannot be negative.");
            _price = value;
        }
    }

    private int _stockCount;
    public int StockCount
    {
        get { return _stockCount; }
        set
        {
            if (value < 0) throw new ArgumentException("Stock count cannot be negative.");
            _stockCount = value;
        }
    }

    public Product(string name, decimal price, int stockCount)
    {
        Name = name;
        Price = price;
        StockCount = stockCount;
    }
}

// Now these will throw exceptions at the point of the bad data:
// Product p = new Product("Widget", -50m, 10);  // Throws immediately
// Product p = new Product("Widget", 5m, -100);  // Throws immediately
```

The bug is caught immediately at the point where bad data was introduced, not later when you're trying to calculate a total and wonder why it's negative.

---

## Complete Example: Temperature Class

This class stores temperature, prevents impossible values, and provides conversions.

```csharp
class Temperature
{
    // The coldest possible temperature in the universe (absolute zero)
    private const double AbsoluteZeroCelsius = -273.15;

    // Backing field
    private double _celsius;

    // Celsius property with validation
    public double Celsius
    {
        get { return _celsius; }
        set
        {
            if (value < AbsoluteZeroCelsius)
            {
                throw new ArgumentException($"Temperature cannot be below absolute zero ({AbsoluteZeroCelsius}°C).");
            }
            _celsius = value;
        }
    }

    // Fahrenheit: computed from Celsius, setter converts and stores as Celsius
    public double Fahrenheit
    {
        get { return (_celsius * 9.0 / 5.0) + 32.0; }
        set { Celsius = (value - 32.0) * 5.0 / 9.0; } // Converts then calls Celsius setter (with validation)
    }

    // Kelvin: computed from Celsius
    public double Kelvin
    {
        get { return _celsius - AbsoluteZeroCelsius; } // K = C + 273.15
        set { Celsius = value + AbsoluteZeroCelsius; }
    }

    // Read-only computed property — describe the temperature in words
    public string Description
    {
        get
        {
            if (_celsius < 0) return "Freezing";
            if (_celsius < 10) return "Very Cold";
            if (_celsius < 20) return "Cold";
            if (_celsius < 25) return "Comfortable";
            if (_celsius < 35) return "Warm";
            return "Hot";
        }
    }

    public Temperature(double celsius)
    {
        Celsius = celsius; // Goes through the setter — validates immediately
    }

    // Static factory methods — convenient ways to create Temperature objects
    public static Temperature FromFahrenheit(double fahrenheit)
    {
        return new Temperature((fahrenheit - 32.0) * 5.0 / 9.0);
    }

    public static Temperature FromKelvin(double kelvin)
    {
        return new Temperature(kelvin + AbsoluteZeroCelsius);
    }

    public override string ToString()
    {
        return $"{_celsius:F1}°C / {Fahrenheit:F1}°F / {Kelvin:F1}K ({Description})";
    }
}
```

```csharp
Temperature t1 = new Temperature(100);
Console.WriteLine(t1); // 100.0°C / 212.0°F / 373.2K (Hot)

Temperature t2 = new Temperature(0);
Console.WriteLine(t2); // 0.0°C / 32.0°F / 273.2K (Freezing)

Temperature t3 = Temperature.FromFahrenheit(72);
Console.WriteLine(t3); // 22.2°C / 72.0°F / 295.4K (Comfortable)

// This throws an exception — below absolute zero
// Temperature t4 = new Temperature(-300); // ArgumentException!
```

---

## Try It — Exercises

---

### Exercise 1 — Safe Integer Storage

**Goal:** Create a `SafeInteger` class that stores a number between a min and max value. If you try to set it outside the range, clamp it to the nearest boundary and print a warning.

**Expected Output:**
```
Value: 50
Value set to max: 100
Value: 100
Value set to min: 0
Value: 0
```

**Solution:**

```csharp
class SafeInteger
{
    private int _value;
    private int _min;
    private int _max;

    public int Min { get { return _min; } }
    public int Max { get { return _max; } }

    public int Value
    {
        get { return _value; }
        set
        {
            if (value > _max)
            {
                Console.WriteLine($"Value set to max: {_max}");
                _value = _max; // Clamp to max
            }
            else if (value < _min)
            {
                Console.WriteLine($"Value set to min: {_min}");
                _value = _min; // Clamp to min
            }
            else
            {
                _value = value; // Within range — store normally
            }
        }
    }

    public SafeInteger(int min, int max, int initialValue)
    {
        _min = min;
        _max = max;
        Value = initialValue; // Goes through the setter
    }

    public void Print()
    {
        Console.WriteLine($"Value: {_value}");
    }
}

// Usage
var si = new SafeInteger(0, 100, 50);
si.Print();    // Value: 50

si.Value = 200; // Value set to max: 100
si.Print();    // Value: 100

si.Value = -10; // Value set to min: 0
si.Print();    // Value: 0
```

---

### Exercise 2 — Password Class

**Goal:** Create a `Password` class. The actual password string is private. Expose a method `Set(string newPassword)` that validates length (min 8 chars) and `Verify(string attempt)` that returns true/false. Never expose the raw password.

**Solution:**

```csharp
class Password
{
    private string _hashedPassword; // In real apps, passwords are hashed — simplified here

    public bool IsSet { get; private set; }

    // We do NOT expose a 'get' for the raw password — ever
    public void Set(string newPassword)
    {
        if (newPassword == null || newPassword.Length < 8)
        {
            Console.WriteLine("Password must be at least 8 characters.");
            return;
        }
        _hashedPassword = newPassword; // In real code: BCrypt.Hash(newPassword)
        IsSet = true;
        Console.WriteLine("Password set successfully.");
    }

    public bool Verify(string attempt)
    {
        if (!IsSet)
        {
            Console.WriteLine("No password has been set.");
            return false;
        }
        return _hashedPassword == attempt; // In real code: BCrypt.Verify(attempt, _hashedPassword)
    }
}

// Usage
var pwd = new Password();
pwd.Set("short");               // Password must be at least 8 characters.
pwd.Set("SecurePassword123");   // Password set successfully.

Console.WriteLine(pwd.Verify("wrongpass"));          // False
Console.WriteLine(pwd.Verify("SecurePassword123"));  // True

// Cannot read the password directly:
// Console.WriteLine(pwd._hashedPassword); // Error: _hashedPassword is private
```

---

### Exercise 3 — Circle Class

**Goal:** Create a `Circle` class with a private `_radius` field. The `Radius` property rejects negative values. Add computed properties for Diameter, Circumference, and Area. Add a `Scale(double factor)` method that multiplies the radius by a positive factor.

**Solution:**

```csharp
class Circle
{
    private double _radius;

    public double Radius
    {
        get { return _radius; }
        set
        {
            if (value < 0) throw new ArgumentException("Radius cannot be negative.");
            _radius = value;
        }
    }

    // Computed — no backing fields needed
    public double Diameter => _radius * 2;
    public double Circumference => 2 * Math.PI * _radius;
    public double Area => Math.PI * _radius * _radius;

    public Circle(double radius)
    {
        Radius = radius; // Validates via setter
    }

    public void Scale(double factor)
    {
        if (factor <= 0) throw new ArgumentException("Scale factor must be positive.");
        Radius *= factor; // Grows or shrinks the circle
    }

    public void Print()
    {
        Console.WriteLine($"r={Radius:F2}, d={Diameter:F2}, C={Circumference:F2}, A={Area:F2}");
    }
}

// Usage
var c = new Circle(5);
c.Print(); // r=5.00, d=10.00, C=31.42, A=78.54

c.Scale(2);
c.Print(); // r=10.00, d=20.00, C=62.83, A=314.16

c.Scale(0.5);
c.Print(); // r=5.00, d=10.00, C=31.42, A=78.54
```

---

### Exercise 4 — Student GPA Guard

**Goal:** Create a `Student` class. GPA must be between 0.0 and 4.0. Name cannot be empty. Year must be 1-4. Provide all validations in property setters.

**Solution:**

```csharp
class Student
{
    private string _name;
    private double _gpa;
    private int _year;

    public string Name
    {
        get { return _name; }
        set
        {
            if (string.IsNullOrWhiteSpace(value))
                throw new ArgumentException("Student name cannot be empty.");
            _name = value.Trim(); // Remove leading/trailing whitespace
        }
    }

    public double GPA
    {
        get { return _gpa; }
        set
        {
            if (value < 0.0 || value > 4.0)
                throw new ArgumentOutOfRangeException("GPA must be between 0.0 and 4.0.");
            _gpa = value;
        }
    }

    public int Year
    {
        get { return _year; }
        set
        {
            if (value < 1 || value > 4)
                throw new ArgumentOutOfRangeException("Year must be between 1 and 4.");
            _year = value;
        }
    }

    public string YearName
    {
        get
        {
            // Computed: turn the year number into a name
            return _year switch
            {
                1 => "Freshman",
                2 => "Sophomore",
                3 => "Junior",
                4 => "Senior",
                _ => "Unknown"
            };
        }
    }

    public Student(string name, double gpa, int year)
    {
        Name = name;
        GPA = gpa;
        Year = year;
    }

    public void Print()
    {
        Console.WriteLine($"{Name} | GPA: {GPA:F2} | {YearName}");
    }
}

// Usage
var s = new Student("Alex Kim", 3.5, 2);
s.Print(); // Alex Kim | GPA: 3.50 | Sophomore

// Validation in action:
try { s.GPA = 5.0; } catch (Exception e) { Console.WriteLine(e.Message); }
// GPA must be between 0.0 and 4.0.

try { s.Name = "   "; } catch (Exception e) { Console.WriteLine(e.Message); }
// Student name cannot be empty.
```

---

### Exercise 5 — Shopping Cart with Encapsulation

**Goal:** Create a `ShoppingCart` class. Items are stored in a private list. Expose a read-only `ItemCount` and `Total` property. Methods: `AddItem(string name, decimal price, int qty)`, `RemoveItem(string name)`, `PrintCart()`. The internal list cannot be modified from outside.

**Solution:**

```csharp
class CartItem
{
    public string Name { get; }
    public decimal Price { get; }
    public int Quantity { get; }

    public CartItem(string name, decimal price, int quantity)
    {
        Name = name;
        Price = price;
        Quantity = quantity;
    }

    public decimal LineTotal => Price * Quantity;
}

class ShoppingCart
{
    // Private list — outside code cannot access this directly
    private List<CartItem> _items = new List<CartItem>();

    // Read-only properties expose summary info without revealing internals
    public int ItemCount => _items.Count;

    public decimal Total
    {
        get
        {
            decimal sum = 0;
            foreach (var item in _items)
                sum += item.LineTotal;
            return sum;
        }
    }

    public void AddItem(string name, decimal price, int qty)
    {
        if (string.IsNullOrWhiteSpace(name)) throw new ArgumentException("Item name required.");
        if (price < 0) throw new ArgumentException("Price cannot be negative.");
        if (qty <= 0) throw new ArgumentException("Quantity must be positive.");

        _items.Add(new CartItem(name, price, qty));
        Console.WriteLine($"Added: {name}");
    }

    public bool RemoveItem(string name)
    {
        var item = _items.Find(i => i.Name == name); // Find by name
        if (item == null)
        {
            Console.WriteLine($"{name} not found in cart.");
            return false;
        }
        _items.Remove(item);
        Console.WriteLine($"Removed: {name}");
        return true;
    }

    public void PrintCart()
    {
        Console.WriteLine("--- Cart ---");
        foreach (var item in _items)
        {
            Console.WriteLine($"  {item.Name} x{item.Quantity} @ {item.Price:C} = {item.LineTotal:C}");
        }
        Console.WriteLine($"  Total: {Total:C} ({ItemCount} items)");
        Console.WriteLine("------------");
    }
}

// Usage
var cart = new ShoppingCart();
cart.AddItem("Laptop", 999.99m, 1);
cart.AddItem("Mouse", 29.99m, 2);
cart.AddItem("USB Hub", 19.99m, 1);
cart.PrintCart();
cart.RemoveItem("Mouse");
cart.PrintCart();
```

---

### Exercise 6 — Speedometer

**Goal:** Create a `Speedometer` class. Speed is in km/h and cannot be negative. Add a read-only `SpeedMph` computed property. Add `Accelerate(double kmh)` and `Brake(double kmh)` methods. Speed cannot go below 0.

**Solution:**

```csharp
class Speedometer
{
    private double _speedKmh;

    public double SpeedKmh
    {
        get { return _speedKmh; }
        private set
        {
            // Speed is clamped to minimum 0 — cannot go negative
            _speedKmh = value < 0 ? 0 : value;
        }
    }

    // Computed: convert km/h to mph
    public double SpeedMph => SpeedKmh * 0.621371;

    public string SpeedZone
    {
        get
        {
            if (_speedKmh == 0) return "Stopped";
            if (_speedKmh <= 30) return "Residential Zone";
            if (_speedKmh <= 60) return "City Driving";
            if (_speedKmh <= 100) return "Highway";
            return "Speeding!";
        }
    }

    public Speedometer()
    {
        SpeedKmh = 0;
    }

    public void Accelerate(double kmh)
    {
        if (kmh <= 0) { Console.WriteLine("Must accelerate by positive amount."); return; }
        SpeedKmh += kmh;
        Console.WriteLine($"Accelerated to {SpeedKmh:F1} km/h ({SpeedZone})");
    }

    public void Brake(double kmh)
    {
        if (kmh <= 0) { Console.WriteLine("Must brake by positive amount."); return; }
        SpeedKmh -= kmh; // The setter clamps to 0 if result is negative
        Console.WriteLine($"Slowed to {SpeedKmh:F1} km/h ({SpeedZone})");
    }
}

// Usage
var speedo = new Speedometer();
speedo.Accelerate(40);   // Accelerated to 40.0 km/h (City Driving)
speedo.Accelerate(70);   // Accelerated to 110.0 km/h (Speeding!)
speedo.Brake(50);        // Slowed to 60.0 km/h (City Driving)
speedo.Brake(100);       // Slowed to 0.0 km/h (Stopped) — not negative
Console.WriteLine($"{speedo.SpeedKmh} km/h = {speedo.SpeedMph:F2} mph");
```

---

### Exercise 7 — Fuel Tank

**Goal:** `FuelTank` with capacity and current level. Level cannot exceed capacity or go below 0. Methods: `Fill(double liters)`, `Consume(double liters)`. Read-only: `IsEmpty`, `IsFull`, `PercentFull`.

**Solution:**

```csharp
class FuelTank
{
    public double Capacity { get; }

    private double _level;
    public double Level
    {
        get { return _level; }
        private set { _level = Math.Clamp(value, 0, Capacity); }
    }

    public bool IsEmpty => Level == 0;
    public bool IsFull => Level >= Capacity;
    public double PercentFull => (Level / Capacity) * 100;

    public FuelTank(double capacity, double initialLevel = 0)
    {
        if (capacity <= 0) throw new ArgumentException("Capacity must be positive.");
        Capacity = capacity;
        Level = initialLevel;
    }

    public void Fill(double liters)
    {
        if (liters <= 0) { Console.WriteLine("Must fill positive amount."); return; }
        double before = Level;
        Level += liters;
        double added = Level - before; // May be less than requested if tank is nearly full
        Console.WriteLine($"Added {added:F1}L. Tank: {Level:F1}/{Capacity:F1}L ({PercentFull:F0}% full)");
    }

    public bool Consume(double liters)
    {
        if (liters <= 0) { Console.WriteLine("Must consume positive amount."); return false; }
        if (liters > Level)
        {
            Console.WriteLine($"Not enough fuel. Need {liters:F1}L, have {Level:F1}L.");
            return false;
        }
        Level -= liters;
        Console.WriteLine($"Consumed {liters:F1}L. Remaining: {Level:F1}L ({PercentFull:F0}% full)");
        return true;
    }
}

// Usage
var tank = new FuelTank(50, 10);
tank.Fill(30);          // Added 30.0L. Tank: 40.0/50.0L (80% full)
tank.Fill(20);          // Added 10.0L. Tank: 50.0/50.0L (100% full) — capped at capacity
tank.Consume(15);       // Consumed 15.0L. Remaining: 35.0L (70% full)
tank.Consume(40);       // Not enough fuel.
Console.WriteLine($"Empty: {tank.IsEmpty}, Full: {tank.IsFull}");
```

---

### Exercise 8 — Read-Only After Construction

**Goal:** Create an `ImmutablePoint` class with X and Y coordinates. Once set in the constructor, they cannot be changed. Demonstrate that direct assignment after construction fails.

**Solution:**

```csharp
class ImmutablePoint
{
    // 'get' only — no setter, not even private
    // These can only be set in the constructor or at declaration
    public double X { get; }
    public double Y { get; }

    public ImmutablePoint(double x, double y)
    {
        X = x; // Only the constructor can set these
        Y = y;
    }

    public double DistanceTo(ImmutablePoint other)
    {
        // Pythagorean theorem: √((x2-x1)² + (y2-y1)²)
        double dx = X - other.X;
        double dy = Y - other.Y;
        return Math.Sqrt(dx * dx + dy * dy);
    }

    // Create a new point moved by dx, dy — we cannot modify THIS point
    public ImmutablePoint Translate(double dx, double dy)
    {
        return new ImmutablePoint(X + dx, Y + dy); // Returns a NEW point
    }

    public override string ToString() => $"({X}, {Y})";
}

// Usage
var p1 = new ImmutablePoint(0, 0);
var p2 = new ImmutablePoint(3, 4);

Console.WriteLine($"p1: {p1}");                     // (0, 0)
Console.WriteLine($"p2: {p2}");                     // (3, 4)
Console.WriteLine($"Distance: {p1.DistanceTo(p2)}"); // 5

var p3 = p1.Translate(1, 1);
Console.WriteLine($"p3: {p3}");  // (1, 1)
Console.WriteLine($"p1 unchanged: {p1}"); // (0, 0) — p1 was not modified

// This will NOT compile:
// p1.X = 10; // Error: property or indexer cannot be assigned to — it is read only
```

---

### Exercise 9 — Inventory with Access Control

**Goal:** Create a `Warehouse` class. It has a `stock` dictionary (private). `AddStock(string item, int qty)` and `RemoveStock(string item, int qty)` are `public`. `GetStockLevel(string item)` is `public`. The dictionary itself is never accessible from outside.

**Solution:**

```csharp
class Warehouse
{
    // Dictionary maps item names to quantities
    // private — no code outside this class can access the dictionary directly
    private Dictionary<string, int> _stock = new Dictionary<string, int>();

    public void AddStock(string item, int qty)
    {
        if (string.IsNullOrWhiteSpace(item)) throw new ArgumentException("Item name required.");
        if (qty <= 0) throw new ArgumentException("Quantity must be positive.");

        if (_stock.ContainsKey(item))
            _stock[item] += qty; // Already exists — add to existing quantity
        else
            _stock[item] = qty;  // New item — create entry

        Console.WriteLine($"Added {qty} x {item}. Total: {_stock[item]}");
    }

    public bool RemoveStock(string item, int qty)
    {
        if (!_stock.ContainsKey(item) || _stock[item] < qty)
        {
            Console.WriteLine($"Insufficient stock of {item}.");
            return false;
        }

        _stock[item] -= qty;
        if (_stock[item] == 0) _stock.Remove(item); // Clean up zero-stock items
        Console.WriteLine($"Removed {qty} x {item}.");
        return true;
    }

    public int GetStockLevel(string item)
    {
        return _stock.ContainsKey(item) ? _stock[item] : 0;
    }

    public void PrintInventory()
    {
        Console.WriteLine("--- Warehouse Inventory ---");
        foreach (var kvp in _stock)
        {
            Console.WriteLine($"  {kvp.Key}: {kvp.Value} units");
        }
        Console.WriteLine("---------------------------");
    }
}

// Usage
var wh = new Warehouse();
wh.AddStock("Widget", 100);
wh.AddStock("Gadget", 50);
wh.AddStock("Widget", 25);   // Adds to existing
wh.RemoveStock("Widget", 30);
Console.WriteLine($"Widgets: {wh.GetStockLevel("Widget")}"); // 95
wh.PrintInventory();
```

---

### Exercise 10 — Access Modifier Visibility Demo

**Goal:** Create classes that demonstrate what each access modifier allows. Show that `private` prevents access from outside the class.

**Solution:**

```csharp
class AccessDemo
{
    public string PublicData = "Anyone can read/write me";
    private string _privateData = "Only AccessDemo methods can touch me";
    internal string InternalData = "Accessible within this project";

    public void PublicMethod()
    {
        Console.WriteLine("Public method — callable from anywhere");
        PrivateMethod(); // Fine — inside the class
    }

    private void PrivateMethod()
    {
        Console.WriteLine($"Private method — using private data: {_privateData}");
    }

    public string GetPrivateData()
    {
        return _privateData; // Controlled access via a public method
    }
}

// Usage
var demo = new AccessDemo();

// These work fine:
Console.WriteLine(demo.PublicData);       // Anyone can read/write me
demo.PublicData = "Changed!";             // Writing too — it's public
demo.PublicMethod();                      // Public method — callable from anywhere
Console.WriteLine(demo.GetPrivateData()); // Private method — using private data: Only AccessDemo methods can touch me

// These will NOT compile:
// Console.WriteLine(demo._privateData); // Error: inaccessible due to protection level
// demo.PrivateMethod();                 // Error: inaccessible due to protection level
```

---

## Challenge Section

**Challenge 1:** Create a `BankAccount` class with:
- Private balance field
- Deposit/Withdraw methods
- A `TransactionHistory` property that returns a copy (not reference) of the internal transaction list, so callers cannot modify the history directly
- Each transaction records the date, type (Deposit/Withdrawal), and amount

**Challenge 2:** Build a `GameCharacter` class for an RPG:
- Health: 0-100 (character "dies" at 0)
- Mana: 0-50
- Level: 1-99
- Experience: when it reaches 100, level increases and resets to 0
- Methods: `TakeDamage(int dmg)`, `Heal(int hp)`, `GainExperience(int xp)`, `CastSpell(int manaCost)`

**Challenge 3:** Design a `VendingMachine` class:
- Private inventory dictionary (item name → stock count)
- Private balance (amount inserted by user)
- `InsertMoney(decimal amount)`, `SelectItem(string item, decimal price)`, `GetChange()` methods
- Validates stock exists, money is sufficient, balance is updated correctly

---

## Key Takeaways

| Concept | Why It Matters |
|---|---|
| `private` fields | Prevent external code from corrupting data |
| Property with validation | Bad data is rejected at the source |
| `private set` | Anyone can read, only the class can write |
| No setter at all | Truly read-only after construction |
| Computed properties | Derived data always stays in sync with source data |
| Access modifiers | Control the surface area of your object |

**The golden rule of encapsulation:** Data should be `private` by default. Only expose data through `public` properties or methods that enforce the rules of your domain. If a value is impossible in the real world (negative age, negative price), make it impossible in code too.
