# Polymorphism

## What Is Polymorphism?

The word "polymorphism" comes from Greek: *poly* (many) + *morphe* (forms). It means "many forms."

Here's the core idea:

You walk into a concert hall. The conductor raises the baton. Every musician in the orchestra responds — but differently. The violinist plays violin. The trumpeter plays trumpet. The drummer plays drums. One action ("play") produces many different forms of behavior depending on the type of musician.

In C#, polymorphism means: **one method call, different behavior depending on the actual type of the object.**

You don't need to know WHICH specific type you're dealing with. You just call the method. The object knows what to do.

---

## The Foundation: Virtual Methods and Override

We saw `virtual` and `override` in the Inheritance chapter. Those two keywords ARE the mechanism of polymorphism.

```csharp
class Shape
{
    public string Color { get; set; }
    public Shape(string color) { Color = color; }

    // virtual: derived classes are invited to provide their own version
    public virtual double GetArea()
    {
        return 0;
    }

    public virtual string GetName()
    {
        return "Shape";
    }
}

class Circle : Shape
{
    public double Radius { get; }
    public Circle(string color, double radius) : base(color) { Radius = radius; }

    public override double GetArea() => Math.PI * Radius * Radius;
    public override string GetName() => "Circle";
}

class Rectangle : Shape
{
    public double Width { get; }
    public double Height { get; }
    public Rectangle(string color, double w, double h) : base(color) { Width = w; Height = h; }

    public override double GetArea() => Width * Height;
    public override string GetName() => "Rectangle";
}

class Triangle : Shape
{
    public double Base { get; }
    public double Height { get; }
    public Triangle(string color, double b, double h) : base(color) { Base = b; Height = h; }

    public override double GetArea() => 0.5 * Base * Height;
    public override string GetName() => "Triangle";
}
```

Now the magic of polymorphism:

```csharp
// These are ALL stored as 'Shape' — we don't care about the specific type
Shape[] shapes = {
    new Circle("Red", 5),         // Circle stored as Shape
    new Rectangle("Blue", 4, 6),  // Rectangle stored as Shape
    new Triangle("Green", 3, 8),  // Triangle stored as Shape
    new Circle("Yellow", 2),
    new Rectangle("Purple", 10, 2)
};

// One loop handles ALL shapes
// C# figures out at RUNTIME which GetArea() to call
double totalArea = 0;
foreach (Shape shape in shapes)
{
    double area = shape.GetArea(); // Which GetArea? Depends on actual type at runtime!
    Console.WriteLine($"{shape.Color} {shape.GetName()}: area = {area:F2}");
    totalArea += area;
}

Console.WriteLine($"\nTotal Area: {totalArea:F2}");
```

**Output:**
```
Red Circle: area = 78.54
Blue Rectangle: area = 24.00
Green Triangle: area = 12.00
Yellow Circle: area = 12.57
Purple Rectangle: area = 20.00

Total Area: 147.11
```

Notice: the loop code is identical for every shape. You never check "is this a circle? is this a rectangle?" — the object knows what it is. That's polymorphism.

> **What do you think happens?** If you add a new class `Hexagon : Shape` that overrides `GetArea()`, and add a Hexagon to the array, what changes do you need to make to the loop?
>
> **Answer:** None. The loop works without any changes. That's the power of polymorphism — new types plug in automatically.

---

## Upcasting and Downcasting

**Upcasting** = treating a derived type as its base type. Always safe. Happens automatically.

```csharp
Circle c = new Circle("Red", 5); // c is a Circle
Shape s = c;                      // Upcast: treating Circle as a Shape — automatic, always safe

// Through 's', you can only access Shape's methods/properties
Console.WriteLine(s.GetArea()); // 78.54 — still calls Circle's override!
Console.WriteLine(s.Color);     // Red

// But you cannot access Circle-specific things through a Shape variable:
// Console.WriteLine(s.Radius); // Compile error! Shape doesn't have Radius
```

**Downcasting** = treating a base type variable as its specific derived type. This is potentially dangerous — might fail at runtime.

```csharp
Shape s = new Circle("Red", 5); // s holds a Circle but is typed as Shape

// To access Circle-specific properties, we downcast
Circle c = (Circle)s; // Explicit cast — tells C# "I know this is actually a Circle"
Console.WriteLine(c.Radius); // 5 — works!

// But what if s doesn't hold a Circle?
Shape s2 = new Rectangle("Blue", 4, 6);
// Circle c2 = (Circle)s2; // Runtime exception! InvalidCastException
```

---

## The `is` Operator — Safe Type Checking

Before downcasting, use `is` to check if the cast is valid:

```csharp
Shape[] shapes = {
    new Circle("Red", 5),
    new Rectangle("Blue", 4, 6),
    new Circle("Green", 3),
    new Triangle("Yellow", 5, 4)
};

foreach (Shape shape in shapes)
{
    // 'is' checks the actual runtime type
    if (shape is Circle)
    {
        Console.WriteLine($"Found a circle!");
    }

    // Modern C# pattern: 'is Circle c' checks AND casts in one step
    // If shape is actually a Circle, 'c' holds it as a Circle variable
    if (shape is Circle circle)
    {
        Console.WriteLine($"Circle with radius {circle.Radius}");
    }
}
```

**Output:**
```
Found a circle!
Circle with radius 5
Found a circle!
Circle with radius 3
```

---

## The `as` Operator — Safe Cast That Returns Null

`as` attempts a cast. If it fails (wrong type), it returns `null` instead of throwing an exception.

```csharp
Shape s = new Rectangle("Blue", 4, 6);

// 'as' tries to cast — returns null if the type doesn't match
Circle? c = s as Circle; // s is a Rectangle, not a Circle → c will be null

if (c != null)
{
    Console.WriteLine($"Circle radius: {c.Radius}");
}
else
{
    Console.WriteLine("s is not a Circle"); // This prints
}

Rectangle? r = s as Rectangle; // s IS a Rectangle → r will hold it
if (r != null)
{
    Console.WriteLine($"Rectangle: {r.Width} x {r.Height}"); // Rectangle: 4 x 6
}
```

---

## Abstract Classes — Incomplete Blueprints

Sometimes a base class is too generic to provide a useful implementation. What does "get the area of a generic shape" even mean?

An **abstract class** is a class that is intentionally incomplete. It says "any class that inherits from me MUST provide these methods." You cannot create an instance of an abstract class — it is only meant to be inherited.

The analogy: an abstract painting instruction. "Paint a landscape" — this is abstract. You can't paint an abstract instruction. But "Paint a mountain landscape in oil paints on 24x36 canvas" — that's concrete enough to execute.

```csharp
// 'abstract' class — cannot be instantiated
abstract class Animal
{
    public string Name { get; }
    public Animal(string name) { Name = name; }

    // 'abstract' method — NO implementation here, not even { }
    // Every non-abstract subclass MUST override this
    public abstract void MakeSound();

    // Regular virtual method — subclasses can override if they want
    public virtual void Eat()
    {
        Console.WriteLine($"{Name} is eating.");
    }

    // Regular non-virtual method — subclasses inherit as-is
    public void Sleep()
    {
        Console.WriteLine($"{Name} is sleeping.");
    }
}

class Dog : Animal
{
    public Dog(string name) : base(name) { }

    // MUST implement MakeSound — it's abstract in the base
    public override void MakeSound()
    {
        Console.WriteLine($"{Name}: Woof!");
    }
}

class Cat : Animal
{
    public Cat(string name) : base(name) { }

    public override void MakeSound()
    {
        Console.WriteLine($"{Name}: Meow!");
    }
}

// This class does NOT implement MakeSound → it must also be abstract or it's a compile error
abstract class Bird : Animal
{
    public Bird(string name) : base(name) { }
    // Still abstract — leaving MakeSound for a concrete subclass
}

class Parrot : Bird
{
    public Parrot(string name) : base(name) { }
    public override void MakeSound() => Console.WriteLine($"{name}: Squawk!");
}
```

```csharp
// This would fail:
// Animal a = new Animal("Generic"); // Error: cannot create instance of abstract class

Dog rex = new Dog("Rex");
Cat whiskers = new Cat("Whiskers");

// Can store in Animal variable (polymorphism!)
Animal[] animals = { rex, whiskers, new Parrot("Polly") };

foreach (Animal a in animals)
{
    a.MakeSound(); // Each animal provides its own sound
    a.Sleep();     // Inherited from Animal
}
```

---

## Abstract Classes vs Virtual Methods Summary

| Feature | Virtual Method | Abstract Method |
|---|---|---|
| Has implementation | Yes | No (no body) |
| Must be overridden | No (optional) | Yes (required) |
| Class must be abstract | No | Yes |
| Can instantiate class | Yes | No |

```csharp
abstract class PaymentProcessor
{
    // Abstract: every payment type MUST define how to process
    public abstract bool ProcessPayment(decimal amount);

    // Abstract: every payment type MUST define how to refund
    public abstract bool ProcessRefund(decimal amount);

    // Virtual: subclasses CAN override if they need special logging
    public virtual void LogTransaction(string type, decimal amount)
    {
        Console.WriteLine($"[{DateTime.Now:HH:mm:ss}] {type}: {amount:C} via {GetType().Name}");
    }

    // Non-virtual: same for all — validate the amount
    public bool ValidateAmount(decimal amount)
    {
        return amount > 0;
    }
}

class CreditCardProcessor : PaymentProcessor
{
    private string _cardNumber;

    public CreditCardProcessor(string cardNumber)
    {
        _cardNumber = cardNumber;
    }

    public override bool ProcessPayment(decimal amount)
    {
        if (!ValidateAmount(amount)) return false;
        Console.WriteLine($"Charging {amount:C} to card ending in {_cardNumber[^4..]}");
        LogTransaction("Payment", amount);
        return true;
    }

    public override bool ProcessRefund(decimal amount)
    {
        if (!ValidateAmount(amount)) return false;
        Console.WriteLine($"Refunding {amount:C} to card ending in {_cardNumber[^4..]}");
        LogTransaction("Refund", amount);
        return true;
    }
}

class PayPalProcessor : PaymentProcessor
{
    private string _email;

    public PayPalProcessor(string email)
    {
        _email = email;
    }

    public override bool ProcessPayment(decimal amount)
    {
        if (!ValidateAmount(amount)) return false;
        Console.WriteLine($"Processing PayPal payment of {amount:C} for {_email}");
        LogTransaction("Payment", amount);
        return true;
    }

    public override bool ProcessRefund(decimal amount)
    {
        if (!ValidateAmount(amount)) return false;
        Console.WriteLine($"Sending PayPal refund of {amount:C} to {_email}");
        LogTransaction("Refund", amount);
        return true;
    }

    // Override the logging for PayPal — adds extra info
    public override void LogTransaction(string type, decimal amount)
    {
        base.LogTransaction(type, amount); // Call base log first
        Console.WriteLine($"  → PayPal confirmation sent to {_email}");
    }
}
```

```csharp
// Process a payment — doesn't matter which type of processor
PaymentProcessor processor = new CreditCardProcessor("1234-5678-9012-3456");
processor.ProcessPayment(99.99m);
processor.ProcessRefund(9.99m);

Console.WriteLine();

processor = new PayPalProcessor("user@example.com"); // Swap to PayPal!
processor.ProcessPayment(49.99m);                    // Same code, different behavior
```

---

## The Power of Polymorphism: Collections of Mixed Types

The most practical demonstration of polymorphism:

```csharp
abstract class Notification
{
    public string Message { get; }
    public DateTime CreatedAt { get; }

    public Notification(string message)
    {
        Message = message;
        CreatedAt = DateTime.Now;
    }

    public abstract void Send();

    public virtual string GetSummary()
    {
        return $"[{CreatedAt:HH:mm}] {GetType().Name}: {Message}";
    }
}

class EmailNotification : Notification
{
    public string ToAddress { get; }
    public EmailNotification(string to, string message) : base(message) { ToAddress = to; }
    public override void Send() => Console.WriteLine($"EMAIL to {ToAddress}: {Message}");
}

class SmsNotification : Notification
{
    public string PhoneNumber { get; }
    public SmsNotification(string phone, string message) : base(message) { PhoneNumber = phone; }
    public override void Send() => Console.WriteLine($"SMS to {PhoneNumber}: {Message}");
}

class PushNotification : Notification
{
    public string DeviceId { get; }
    public PushNotification(string device, string message) : base(message) { DeviceId = device; }
    public override void Send() => Console.WriteLine($"PUSH to device {DeviceId}: {Message}");
}
```

```csharp
// A list of DIFFERENT notification types, all stored as Notification
List<Notification> notifications = new List<Notification>
{
    new EmailNotification("alice@example.com", "Your order shipped!"),
    new SmsNotification("555-1234", "Your code: 847291"),
    new PushNotification("device-abc123", "New message received"),
    new EmailNotification("bob@example.com", "Invoice ready"),
    new SmsNotification("555-5678", "Appointment reminder")
};

// One loop sends ALL notifications — each knows HOW to send itself
Console.WriteLine("Sending all notifications...");
foreach (Notification n in notifications)
{
    n.Send(); // Polymorphism: each type handles this differently
}

// Get summaries
Console.WriteLine("\nNotification Log:");
foreach (Notification n in notifications)
{
    Console.WriteLine(n.GetSummary());
}
```

---

## Try It — Exercises

---

### Exercise 1 — Shape Polymorphism

**Goal:** Create abstract class `Shape` with abstract `GetArea()` and `GetPerimeter()`. Create Circle, Rectangle, Square (inherits Rectangle). Put 6 shapes in a list and find the one with the largest area.

**Solution:**

```csharp
abstract class Shape
{
    public string Color { get; }
    public Shape(string color) { Color = color; }
    public abstract double GetArea();
    public abstract double GetPerimeter();
    public override string ToString() => $"{Color} {GetType().Name}: area={GetArea():F2}, perimeter={GetPerimeter():F2}";
}

class Circle : Shape
{
    public double Radius { get; }
    public Circle(string color, double r) : base(color) { Radius = r; }
    public override double GetArea() => Math.PI * Radius * Radius;
    public override double GetPerimeter() => 2 * Math.PI * Radius;
}

class Rectangle : Shape
{
    public double Width { get; }
    public double Height { get; }
    public Rectangle(string color, double w, double h) : base(color) { Width = w; Height = h; }
    public override double GetArea() => Width * Height;
    public override double GetPerimeter() => 2 * (Width + Height);
}

class Square : Rectangle
{
    public Square(string color, double side) : base(color, side, side) { }
    public override string ToString() => $"{Color} Square: area={GetArea():F2}, perimeter={GetPerimeter():F2}";
}

// Usage
List<Shape> shapes = new List<Shape> {
    new Circle("Red", 4),
    new Rectangle("Blue", 5, 8),
    new Square("Green", 6),
    new Circle("Yellow", 2),
    new Rectangle("Orange", 3, 3),
    new Square("Purple", 9)
};

foreach (var s in shapes) Console.WriteLine(s);

// Find largest
Shape largest = shapes[0];
foreach (var s in shapes)
    if (s.GetArea() > largest.GetArea()) largest = s;

Console.WriteLine($"\nLargest: {largest}");
```

---

### Exercise 2 — Polymorphic Animals

**Goal:** Abstract class `Animal` with `abstract void Speak()` and `virtual void Introduce()`. Create Dog, Cat, Fish, Bird. Fish and Bird override Introduce() too. Put all in an array and call both methods.

**Solution:**

```csharp
abstract class Animal
{
    public string Name { get; }
    public Animal(string name) { Name = name; }

    public abstract void Speak();

    public virtual void Introduce()
    {
        Console.WriteLine($"I am {Name}, a {GetType().Name}.");
        Speak();
    }
}

class Dog  : Animal { public Dog(string n)  : base(n) {} public override void Speak() => Console.WriteLine($"{Name}: Woof!"); }
class Cat  : Animal { public Cat(string n)  : base(n) {} public override void Speak() => Console.WriteLine($"{Name}: Meow!"); }
class Fish : Animal
{
    public Fish(string n) : base(n) {}
    public override void Speak() => Console.WriteLine($"{Name}: *blows bubbles*");
    public override void Introduce()
    {
        Console.WriteLine($"I am {Name}, a fish. I don't speak, but...");
        Speak();
    }
}
class Bird : Animal
{
    public string Song { get; }
    public Bird(string n, string song) : base(n) { Song = song; }
    public override void Speak() => Console.WriteLine($"{Name}: {Song}");
    public override void Introduce()
    {
        base.Introduce();
        Console.WriteLine($"My favorite song is: {Song}");
    }
}

// Usage
Animal[] animals = {
    new Dog("Rex"),
    new Cat("Mittens"),
    new Fish("Nemo"),
    new Bird("Tweety", "Tweet tweet!")
};

foreach (var a in animals) { a.Introduce(); Console.WriteLine(); }
```

---

### Exercise 3 — Type Checking with `is`

**Goal:** Create a list of mixed shapes. Write a method that counts how many of each type there are. Use the `is` operator.

**Solution:**

```csharp
void CountShapes(List<Shape> shapes)
{
    int circles = 0, rectangles = 0, triangles = 0, other = 0;

    foreach (Shape s in shapes)
    {
        if (s is Circle)    circles++;
        else if (s is Rectangle) rectangles++;
        else if (s is Triangle) triangles++;
        else other++;
    }

    Console.WriteLine($"Circles: {circles}");
    Console.WriteLine($"Rectangles: {rectangles}");
    Console.WriteLine($"Triangles: {triangles}");
    Console.WriteLine($"Other: {other}");
}

// (Reuse Circle, Rectangle, Triangle from earlier)
class Triangle : Shape
{
    public double Base { get; }
    public double Height { get; }
    public Triangle(string c, double b, double h) : base(c) { Base = b; Height = h; }
    public override double GetArea() => 0.5 * Base * Height;
    public override double GetPerimeter() => 0; // Simplified
}

var mixed = new List<Shape> {
    new Circle("R", 1), new Rectangle("B", 2, 3), new Circle("G", 4),
    new Triangle("Y", 3, 5), new Circle("P", 2), new Rectangle("O", 6, 7)
};

CountShapes(mixed);
// Circles: 3
// Rectangles: 2
// Triangles: 1
// Other: 0
```

---

### Exercise 4 — Safe Downcasting with `as`

**Goal:** Create a list of Animals. Write code that goes through the list, and for each Dog calls Fetch(), for each Cat calls Purr(). Use `as` for safe downcasting.

**Solution:**

```csharp
// Using Dog and Cat from earlier (with Fetch and Purr methods)
List<Animal> animals = new List<Animal>
{
    new Dog("Rex"),
    new Cat("Mittens"),
    new Dog("Buddy"),
    new Cat("Luna"),
    new Dog("Max")
};

foreach (Animal a in animals)
{
    Dog? dog = a as Dog; // Returns Dog if it's a dog, null if not
    if (dog != null)
    {
        dog.Fetch(); // Only called for dogs
        continue;
    }

    Cat? cat = a as Cat; // Returns Cat if it's a cat, null if not
    if (cat != null)
    {
        cat.Purr(); // Only called for cats
    }
}
// Rex fetches the ball!
// Mittens purrs contentedly.
// Buddy fetches the ball!
// Luna purrs contentedly.
// Max fetches the ball!
```

---

### Exercise 5 — Abstract Payment System

**Goal:** Abstract class `PaymentMethod` with abstract `Pay(decimal amount)`, `Refund(decimal amount)`, and a virtual `GetName()`. Create CreditCard, DebitCard, CashPayment. Process a list of mixed payments.

**Solution:**

```csharp
abstract class PaymentMethod
{
    public abstract bool Pay(decimal amount);
    public abstract bool Refund(decimal amount);
    public virtual string GetName() => GetType().Name;

    protected void PrintSuccess(string operation, decimal amount)
    {
        Console.WriteLine($"[OK] {GetName()}: {operation} {amount:C} succeeded.");
    }

    protected void PrintFail(string operation, decimal amount, string reason)
    {
        Console.WriteLine($"[FAIL] {GetName()}: {operation} {amount:C} failed — {reason}");
    }
}

class CreditCard : PaymentMethod
{
    private string _last4;
    private decimal _limit;
    private decimal _spent;

    public CreditCard(string last4, decimal limit) { _last4 = last4; _limit = limit; }
    public override string GetName() => $"CreditCard ****{_last4}";

    public override bool Pay(decimal amount)
    {
        if (_spent + amount > _limit) { PrintFail("Pay", amount, "credit limit exceeded"); return false; }
        _spent += amount;
        PrintSuccess("Pay", amount);
        return true;
    }

    public override bool Refund(decimal amount)
    {
        _spent -= amount;
        PrintSuccess("Refund", amount);
        return true;
    }
}

class CashPayment : PaymentMethod
{
    private decimal _cashOnHand;
    public CashPayment(decimal cash) { _cashOnHand = cash; }
    public override string GetName() => "Cash";

    public override bool Pay(decimal amount)
    {
        if (amount > _cashOnHand) { PrintFail("Pay", amount, "insufficient cash"); return false; }
        _cashOnHand -= amount;
        PrintSuccess("Pay", amount);
        return true;
    }

    public override bool Refund(decimal amount)
    {
        _cashOnHand += amount;
        PrintSuccess("Refund", amount);
        return true;
    }
}

// Usage
List<PaymentMethod> payments = new List<PaymentMethod>
{
    new CreditCard("1234", 500m),
    new CashPayment(100m),
    new CreditCard("5678", 1000m)
};

decimal[] charges = { 49.99m, 75.00m, 500.01m, 29.99m };

foreach (var amount in charges)
{
    Console.WriteLine($"\nProcessing {amount:C}:");
    foreach (var method in payments)
    {
        if (method.Pay(amount)) break; // Use first that works
    }
}
```

---

### Exercise 6 — Calculate Total Area

**Goal:** Create 10 shapes of various types, store in a `Shape[]`, write a `CalculateTotalArea(Shape[] shapes)` method, and print the result.

**Solution:**

```csharp
static double CalculateTotalArea(Shape[] shapes)
{
    double total = 0;
    foreach (Shape s in shapes)
    {
        total += s.GetArea(); // Polymorphism: each shape knows its area
    }
    return total;
}

Shape[] shapes = {
    new Circle("Red", 3),
    new Circle("Blue", 5),
    new Rectangle("Green", 4, 6),
    new Rectangle("Yellow", 2, 8),
    new Triangle("Orange", 5, 10),
    new Square("Purple", 4),
    new Circle("Pink", 1),
    new Rectangle("Gray", 7, 3),
    new Triangle("Brown", 4, 6),
    new Square("Teal", 5)
};

Console.WriteLine("All shapes:");
foreach (var s in shapes) Console.WriteLine($"  {s}");
Console.WriteLine($"\nTotal Area: {CalculateTotalArea(shapes):F2}");
```

---

### Exercise 7 — Polymorphic Sorting

**Goal:** Create a list of employees (with virtual `CalculatePay()`). Find the highest-paid, lowest-paid, and average pay. Works regardless of employee type.

**Solution:**

```csharp
abstract class Employee
{
    public string Name { get; }
    public Employee(string name) { Name = name; }
    public abstract decimal CalculatePay();
}

class Salaried : Employee
{
    private decimal _monthly;
    public Salaried(string n, decimal monthly) : base(n) { _monthly = monthly; }
    public override decimal CalculatePay() => _monthly;
}

class Hourly : Employee
{
    private decimal _rate;
    private int _hours;
    public Hourly(string n, decimal rate, int hours) : base(n) { _rate = rate; _hours = hours; }
    public override decimal CalculatePay() => _rate * _hours;
}

// Usage
Employee[] staff = {
    new Salaried("Alice", 5000m),
    new Hourly("Bob", 25m, 160),
    new Salaried("Carol", 7500m),
    new Hourly("Dave", 30m, 180),
    new Salaried("Eve", 4500m)
};

Employee highest = staff[0];
Employee lowest  = staff[0];
decimal total = 0;

foreach (var e in staff)
{
    decimal pay = e.CalculatePay();
    total += pay;
    if (pay > highest.CalculatePay()) highest = e;
    if (pay < lowest.CalculatePay())  lowest  = e;
}

Console.WriteLine($"Highest paid: {highest.Name} ({highest.CalculatePay():C})");
Console.WriteLine($"Lowest paid:  {lowest.Name} ({lowest.CalculatePay():C})");
Console.WriteLine($"Average pay:  {total / staff.Length:C}");
```

---

### Exercise 8 — Abstract Logger

**Goal:** Abstract `Logger` class with abstract `WriteLog(string message)`. Concrete: `ConsoleLogger` (prints to console), `FileLogger` (simulates writing to file — actually prints with "FILE:" prefix), `MemoryLogger` (stores logs in a list). Test all three.

**Solution:**

```csharp
abstract class Logger
{
    public string Prefix { get; }
    protected List<string> _history = new List<string>();

    public Logger(string prefix) { Prefix = prefix; }

    // Abstract — each logger must implement this
    public abstract void WriteLog(string message);

    // Template: format the message (same for all loggers)
    protected string Format(string message)
    {
        return $"[{DateTime.Now:HH:mm:ss}] [{Prefix}] {message}";
    }

    // Can see how many logs were written
    public int Count => _history.Count;
}

class ConsoleLogger : Logger
{
    public ConsoleLogger() : base("CONSOLE") { }

    public override void WriteLog(string message)
    {
        string formatted = Format(message);
        _history.Add(formatted);
        Console.WriteLine(formatted); // Write to console immediately
    }
}

class FileLogger : Logger
{
    private string _filename;
    public FileLogger(string filename) : base("FILE") { _filename = filename; }

    public override void WriteLog(string message)
    {
        string formatted = Format(message);
        _history.Add(formatted);
        // In a real app: File.AppendAllText(_filename, formatted + "\n");
        Console.WriteLine($"[Written to {_filename}] {formatted}");
    }
}

class MemoryLogger : Logger
{
    public MemoryLogger() : base("MEMORY") { }

    public override void WriteLog(string message)
    {
        _history.Add(Format(message)); // Only stored in memory
    }

    // Extra: print all stored logs
    public void DumpLogs()
    {
        Console.WriteLine($"=== Memory Log Dump ({Count} entries) ===");
        foreach (string entry in _history)
            Console.WriteLine(entry);
    }
}

// Usage — all three used polymorphically
Logger[] loggers = {
    new ConsoleLogger(),
    new FileLogger("app.log"),
    new MemoryLogger()
};

string[] events = { "App started", "User logged in", "Data loaded" };

foreach (string evt in events)
    foreach (Logger logger in loggers)
        logger.WriteLog(evt);

// Special: dump memory log
((MemoryLogger)loggers[2]).DumpLogs();
```

---

### Exercise 9 — Notification System

**Goal:** Abstract `Notification` with abstract `Send()`. Create Email, SMS, InApp notifications. Add a `NotificationService` class that holds a list of notifications and has a `SendAll()` method.

**Solution:**

```csharp
abstract class Notification
{
    public string RecipientId { get; }
    public string Message { get; }
    public DateTime SentAt { get; private set; }
    public bool IsSent { get; private set; }

    public Notification(string recipientId, string message)
    {
        RecipientId = recipientId;
        Message = message;
    }

    public abstract void Send();

    // Template method — marks as sent after delivery
    public void Deliver()
    {
        Send();
        SentAt = DateTime.Now;
        IsSent = true;
    }
}

class EmailNotification : Notification
{
    public string EmailAddress { get; }
    public EmailNotification(string email, string message) : base(email, message) { EmailAddress = email; }
    public override void Send() => Console.WriteLine($"EMAIL → {EmailAddress}: {Message}");
}

class SmsNotification : Notification
{
    public SmsNotification(string phone, string msg) : base(phone, msg) {}
    public override void Send() => Console.WriteLine($"SMS → {RecipientId}: {Message}");
}

class InAppNotification : Notification
{
    public string UserId { get; }
    public InAppNotification(string userId, string msg) : base(userId, msg) { UserId = userId; }
    public override void Send() => Console.WriteLine($"IN-APP [{UserId}]: {Message}");
}

class NotificationService
{
    private List<Notification> _queue = new List<Notification>();

    public void Add(Notification n) { _queue.Add(n); }

    public void SendAll()
    {
        Console.WriteLine($"Sending {_queue.Count} notifications...");
        foreach (var n in _queue)
            n.Deliver();
        Console.WriteLine("All sent.");
    }

    public int PendingCount => _queue.Count(n => !n.IsSent);
}

// Usage
var service = new NotificationService();
service.Add(new EmailNotification("alice@example.com", "Welcome!"));
service.Add(new SmsNotification("555-1234", "Your code: 1234"));
service.Add(new InAppNotification("user_42", "New message"));
service.Add(new EmailNotification("bob@example.com", "Order shipped"));
service.SendAll();
```

---

### Exercise 10 — Polymorphism with Interface Hint

**Goal:** Create an abstract `Discount` class with an abstract `Apply(decimal originalPrice)`. Create: `PercentDiscount`, `FixedDiscount`, `BuyOneGetOneFree`, `NoDiscount`. Test with various prices.

**Solution:**

```csharp
abstract class Discount
{
    public string Name { get; }
    public Discount(string name) { Name = name; }
    public abstract decimal Apply(decimal originalPrice);

    public void ShowDiscount(decimal originalPrice)
    {
        decimal newPrice = Apply(originalPrice);
        decimal saved = originalPrice - newPrice;
        Console.WriteLine($"{Name}: {originalPrice:C} → {newPrice:C} (saved {saved:C})");
    }
}

class NoDiscount : Discount
{
    public NoDiscount() : base("No Discount") {}
    public override decimal Apply(decimal price) => price;
}

class PercentDiscount : Discount
{
    private decimal _percent;
    public PercentDiscount(decimal percent) : base($"{percent}% Off") { _percent = percent; }
    public override decimal Apply(decimal price) => price * (1 - _percent / 100m);
}

class FixedDiscount : Discount
{
    private decimal _amount;
    public FixedDiscount(decimal amount) : base($"${amount} Off") { _amount = amount; }
    public override decimal Apply(decimal price) => Math.Max(0, price - _amount);
}

class BuyOneGetOneFree : Discount
{
    public BuyOneGetOneFree() : base("Buy One Get One Free") {}
    public override decimal Apply(decimal price) => price / 2m; // Pay for one, get two
}

// Usage
decimal price = 59.99m;

Discount[] discounts = {
    new NoDiscount(),
    new PercentDiscount(20),
    new FixedDiscount(10),
    new BuyOneGetOneFree()
};

foreach (var d in discounts)
    d.ShowDiscount(price);
```

**Output:**
```
No Discount: $59.99 → $59.99 (saved $0.00)
20% Off: $59.99 → $47.99 (saved $12.00)
$10 Off: $59.99 → $49.99 (saved $10.00)
Buy One Get One Free: $59.99 → $30.00 (saved $30.00)
```

---

## Challenge Section

**Challenge 1:** Create a game with character types:
- Abstract `GameCharacter`: Name, HP, abstract `Attack(GameCharacter target)`, virtual `Defend(int damage)`
- `Warrior`: high HP, melee attack
- `Mage`: low HP, powerful magic attack
- `Archer`: medium HP, ranged attack with accuracy chance
- Simulate a round-robin tournament between 4 characters

**Challenge 2:** Build an abstract `DataExporter` that exports data to different formats:
- Abstract methods: `WriteHeader(string[] columns)`, `WriteRow(string[] values)`, `WriteFooter()`
- `CsvExporter`: comma-separated
- `HtmlExporter`: HTML table
- `MarkdownExporter`: Markdown table
- Call all three on the same data

**Challenge 3:** Abstract `Compression` class with abstract `Compress(string data)` and `Decompress(string data)`. Create `RunLengthEncoding`, `Base64Compression`, `NoCompression`. Test that `Decompress(Compress(data)) == data` for all.

---

## Key Takeaways

| Concept | What It Means |
|---|---|
| Polymorphism | Same method call, different behavior based on actual type |
| `virtual` | Method in base class that CAN be overridden |
| `override` | Method in derived class that REPLACES the virtual one |
| `abstract class` | Cannot be instantiated; may have abstract methods |
| `abstract` method | Has NO body; derived classes MUST implement it |
| Upcasting | Treating derived type as base type (automatic, safe) |
| Downcasting | Treating base type as derived type (risky — use `is`/`as`) |
| `is` operator | Check if object is a specific type |
| `as` operator | Try to cast; returns null if it fails |

**The ultimate payoff:** With polymorphism, you can write code that works with the base type (e.g., `Animal`, `Shape`, `Employee`), and it automatically handles all current AND FUTURE derived types without any changes. This is what makes large codebases maintainable.
