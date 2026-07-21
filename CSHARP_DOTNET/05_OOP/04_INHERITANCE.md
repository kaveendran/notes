# Inheritance

## What Is Inheritance?

Think about how living things are classified. A `Dog` IS-A `Animal`. A `Cat` IS-A `Animal`. Both dogs and cats:
- Have a name
- Have an age
- Can eat
- Can sleep

But a Dog can also bark. A Cat can also meow. They share common characteristics (defined in `Animal`) but each has unique behaviors of their own.

**Inheritance** lets you define shared characteristics in a parent class (also called a **base class** or **superclass**), and then create child classes (also called **derived classes** or **subclasses**) that inherit all of that and add more.

The benefit: you write the shared code once. All child classes automatically get it. No copying and pasting.

```
Animal (base class)
├── Dog (derived class — inherits from Animal)
├── Cat (derived class — inherits from Animal)
└── Bird (derived class — inherits from Animal)
```

---

## Your First Inheritance Example

```csharp
// BASE CLASS — defines shared characteristics
class Animal
{
    // Every animal has these properties
    public string Name { get; set; }
    public int Age { get; set; }

    // Constructor: set up basic animal info
    public Animal(string name, int age)
    {
        Name = name;
        Age = age;
    }

    // Every animal can eat
    public void Eat()
    {
        Console.WriteLine($"{Name} is eating.");
    }

    // Every animal can sleep
    public void Sleep()
    {
        Console.WriteLine($"{Name} is sleeping.");
    }

    // 'virtual' means child classes are ALLOWED to override this method
    // If they don't, this default version is used
    public virtual void MakeSound()
    {
        Console.WriteLine($"{Name} makes a generic animal sound.");
    }
}

// DERIVED CLASS — inherits everything from Animal
// Syntax: class ChildClass : BaseClass
class Dog : Animal
{
    public string Breed { get; set; }

    // When a derived class has a constructor, it must call the base constructor
    // ': base(name, age)' means "run Animal's constructor first with these values"
    public Dog(string name, int age, string breed)
        : base(name, age) // Run Animal(name, age) before Dog's constructor body
    {
        Breed = breed; // Then set Dog-specific properties
    }

    // 'override' replaces the base class's version of MakeSound
    public override void MakeSound()
    {
        Console.WriteLine($"{Name} says: Woof! Woof!");
    }

    // Dog-specific method — only Dogs can fetch
    public void Fetch()
    {
        Console.WriteLine($"{Name} fetches the ball!");
    }
}

class Cat : Animal
{
    public bool IsIndoor { get; set; }

    public Cat(string name, int age, bool isIndoor)
        : base(name, age)
    {
        IsIndoor = isIndoor;
    }

    // Override MakeSound with Cat's specific sound
    public override void MakeSound()
    {
        Console.WriteLine($"{Name} says: Meow!");
    }

    // Cat-specific method
    public void Purr()
    {
        Console.WriteLine($"{Name} purrs contentedly.");
    }
}
```

Now let's use these classes:

```csharp
Dog rex = new Dog("Rex", 3, "German Shepherd");
Cat whiskers = new Cat("Whiskers", 5, true);

// Both can do Animal things — inherited methods
rex.Eat();   // Rex is eating.
rex.Sleep(); // Rex is sleeping.

// Each has their own version of MakeSound
rex.MakeSound();      // Rex says: Woof! Woof!
whiskers.MakeSound(); // Whiskers says: Meow!

// Only Dogs have Fetch
rex.Fetch();          // Rex fetches the ball!
whiskers.Purr();      // Whiskers purrs contentedly.

// You cannot call Fetch on a Cat — it doesn't have that method
// whiskers.Fetch(); // Compile error!
```

> **What do you think happens?** If Dog does NOT override MakeSound, and you call `rex.MakeSound()`, what happens?
>
> **Answer:** The base class version runs: "Rex makes a generic animal sound." The `virtual` keyword in the base class means "use my version unless a child overrides it."

---

## The `base` Keyword

The `base` keyword lets you call the parent class's version of a method from within a child class. This is useful when you want to EXTEND the base behavior, not completely replace it.

```csharp
class Vehicle
{
    public string Make { get; set; }
    public string Model { get; set; }

    public Vehicle(string make, string model)
    {
        Make = make;
        Model = model;
    }

    public virtual string GetDescription()
    {
        return $"{Make} {Model}";
    }
}

class ElectricCar : Vehicle
{
    public int BatteryCapacityKwh { get; set; }

    public ElectricCar(string make, string model, int batteryKwh)
        : base(make, model) // Call Vehicle's constructor
    {
        BatteryCapacityKwh = batteryKwh;
    }

    public override string GetDescription()
    {
        // base.GetDescription() calls Vehicle's version
        // Then we add Electric-specific info on top
        string baseDesc = base.GetDescription();
        return $"{baseDesc} (Electric, {BatteryCapacityKwh} kWh battery)";
    }
}
```

```csharp
var tesla = new ElectricCar("Tesla", "Model 3", 75);
Console.WriteLine(tesla.GetDescription());
// Tesla Model 3 (Electric, 75 kWh battery)
```

---

## `virtual` and `override` — The Two-Part Contract

These two keywords work together:
- `virtual` on the base class method = "I'm offering to be overridden"
- `override` on the derived class method = "I'm taking you up on that offer"

If you forget `virtual` on the base class, you cannot `override` in the child class.

```csharp
class Shape
{
    // 'virtual' — any derived class CAN override this
    public virtual double GetArea()
    {
        return 0; // Default: no area
    }

    // NOT virtual — derived classes cannot override this
    public void Describe()
    {
        Console.WriteLine($"This is a {GetType().Name} with area {GetArea():F2}");
    }
}

class Circle : Shape
{
    public double Radius { get; }
    public Circle(double radius) { Radius = radius; }

    // 'override' — replaces the base version
    public override double GetArea()
    {
        return Math.PI * Radius * Radius;
    }
}

class Rectangle : Shape
{
    public double Width { get; }
    public double Height { get; }
    public Rectangle(double w, double h) { Width = w; Height = h; }

    public override double GetArea()
    {
        return Width * Height;
    }
}
```

```csharp
Circle c = new Circle(5);
Rectangle r = new Rectangle(4, 6);

// Both use Describe() from Shape (not overridden)
// But GetArea() is called differently for each
c.Describe(); // This is a Circle with area 78.54
r.Describe(); // This is a Rectangle with area 24.00
```

---

## `sealed` — Preventing Further Inheritance

Sometimes you want to stop a class from being inherited further. Use `sealed`.

Think of it like saying "this design is final — no modifications allowed."

```csharp
// This class can be inherited
class Vehicle
{
    public string Make { get; set; }
    public Vehicle(string make) { Make = make; }
    public virtual void Describe() => Console.WriteLine($"Vehicle: {Make}");
}

// This class is 'sealed' — nothing can inherit from it
sealed class FinalCar : Vehicle
{
    public FinalCar(string make) : base(make) { }
    public override void Describe() => Console.WriteLine($"Final Car: {Make}");
}

// This would be a compile error:
// class SportsCar : FinalCar { } // Error: cannot derive from sealed type 'FinalCar'
```

You can also seal individual methods on a non-sealed class:

```csharp
class Animal
{
    public virtual void MakeSound() { Console.WriteLine("..."); }
}

class Dog : Animal
{
    // 'sealed override' — Dog overrides MakeSound, but no Dog subclass can override it again
    public sealed override void MakeSound()
    {
        Console.WriteLine("Woof!");
    }
}

class Poodle : Dog
{
    // This would be a compile error:
    // public override void MakeSound() { } // Error: cannot override sealed member
}
```

---

## Method Hiding with `new`

`override` properly replaces a virtual method. But what if the base method is NOT virtual and you still want a child class to have a method with the same name?

You can "hide" it with the `new` keyword. This is different from `override` — the behavior depends on which variable type you use to call it.

```csharp
class Animal
{
    // NOT virtual
    public void Speak()
    {
        Console.WriteLine("Animal speaks");
    }
}

class Parrot : Animal
{
    // 'new' hides the base class method (not override)
    // This is method HIDING, not overriding
    public new void Speak()
    {
        Console.WriteLine("Parrot says: Polly wants a cracker!");
    }
}
```

```csharp
Parrot polly = new Parrot();
polly.Speak();  // Parrot says: Polly wants a cracker!

// When you use the BASE type to reference the object:
Animal animal = polly; // Parrot stored in Animal variable (upcasting)
animal.Speak(); // Animal speaks — the Parrot's version is HIDDEN, not overridden
```

This subtle difference is why `override` (with `virtual`) is almost always what you want, not `new`. Hiding leads to confusing behavior.

---

## Object — The Root of All

Every class in C# inherits from `object` (or `System.Object`) at the root of the inheritance chain. This is automatic — you don't write it.

Because of this, every class in C# automatically has these methods:

```csharp
class MyClass { }

MyClass obj = new MyClass();

// These exist on every object because of the Object base class:
Console.WriteLine(obj.ToString());             // MyClass (class name by default)
Console.WriteLine(obj.GetType().Name);         // MyClass
Console.WriteLine(obj.GetType().FullName);     // Namespace.MyClass
Console.WriteLine(obj.Equals(new MyClass())); // False (different instances)

int hash = obj.GetHashCode();
Console.WriteLine(hash); // Some integer hash
```

---

## Overriding `ToString()`

Since every class inherits `ToString()` from `object`, you can override it to make your class print nicely:

```csharp
class Person
{
    public string Name { get; set; }
    public int Age { get; set; }

    public Person(string name, int age)
    {
        Name = name;
        Age = age;
    }

    // 'override' means we're replacing the Object base class version
    public override string ToString()
    {
        return $"Person({Name}, age {Age})";
    }
}
```

```csharp
Person p = new Person("Alice", 30);
Console.WriteLine(p);           // Person(Alice, age 30) — calls ToString() automatically
Console.WriteLine(p.ToString()); // Same thing, explicit
```

---

## Complete Example: Employee Hierarchy

```csharp
// BASE CLASS
class Employee
{
    public string Name { get; set; }
    public string Department { get; set; }
    protected decimal _baseSalary; // 'protected' = accessible in this class AND derived classes

    public decimal BaseSalary
    {
        get { return _baseSalary; }
        set { _baseSalary = value >= 0 ? value : 0; }
    }

    public Employee(string name, string department, decimal baseSalary)
    {
        Name = name;
        Department = department;
        BaseSalary = baseSalary;
    }

    // Virtual — subclasses will override this to add bonuses etc.
    public virtual decimal CalculatePay()
    {
        return _baseSalary;
    }

    public virtual void PrintPaySlip()
    {
        Console.WriteLine($"--- Pay Slip: {Name} ({Department}) ---");
        Console.WriteLine($"  Base Salary: {_baseSalary:C}");
        Console.WriteLine($"  Total Pay:   {CalculatePay():C}");
    }
}

// DERIVED CLASS: Manager gets a bonus
class Manager : Employee
{
    public decimal BonusPercent { get; set; }

    public Manager(string name, string department, decimal baseSalary, decimal bonusPercent)
        : base(name, department, baseSalary) // Call Employee's constructor
    {
        BonusPercent = bonusPercent;
    }

    public override decimal CalculatePay()
    {
        decimal bonus = _baseSalary * (BonusPercent / 100m);
        return _baseSalary + bonus; // Base salary + bonus
    }

    public override void PrintPaySlip()
    {
        base.PrintPaySlip(); // Print the base pay slip first
        Console.WriteLine($"  Bonus ({BonusPercent}%): {(_baseSalary * BonusPercent / 100m):C}");
    }
}

// DERIVED CLASS: Contractor is paid per hour
class Contractor : Employee
{
    public decimal HourlyRate { get; set; }
    public int HoursWorked { get; set; }

    public Contractor(string name, string department, decimal hourlyRate, int hoursWorked)
        : base(name, department, 0) // No base salary for contractors
    {
        HourlyRate = hourlyRate;
        HoursWorked = hoursWorked;
    }

    // Contractors are paid hourly, not by salary
    public override decimal CalculatePay()
    {
        return HourlyRate * HoursWorked;
    }

    public override void PrintPaySlip()
    {
        Console.WriteLine($"--- Pay Slip: {Name} ({Department}) [Contractor] ---");
        Console.WriteLine($"  Hours: {HoursWorked} @ {HourlyRate:C}/hr");
        Console.WriteLine($"  Total Pay: {CalculatePay():C}");
    }
}
```

```csharp
var employees = new Employee[]
{
    new Employee("Alice", "Engineering", 70000m),
    new Manager("Bob", "Sales", 80000m, 15),         // 15% bonus
    new Contractor("Carol", "Design", 75m, 160)      // 160 hours
};

foreach (var emp in employees)
{
    emp.PrintPaySlip();
    Console.WriteLine();
}
```

**Output:**
```
--- Pay Slip: Alice (Engineering) ---
  Base Salary: $70,000.00
  Total Pay:   $70,000.00

--- Pay Slip: Bob (Sales) ---
  Base Salary: $80,000.00
  Total Pay:   $92,000.00
  Bonus (15%): $12,000.00

--- Pay Slip: Carol (Design) [Contractor] ---
  Hours: 160 @ $75.00/hr
  Total Pay: $12,000.00
```

---

## When NOT to Use Inheritance

Inheritance is powerful but often overused. Use it only when there is a true "IS-A" relationship.

**Use inheritance when:** Dog IS-A Animal, Manager IS-A Employee

**Use composition instead when:** A Car HAS-A Engine, A House HAS-A Kitchen

Composition means having a reference to another object as a field, rather than inheriting from it.

```csharp
// BAD: Car inheriting from Engine doesn't make semantic sense
// A Car IS-A Engine? No! A Car HAS-A Engine.
class CarBad : Engine { } // Wrong approach

// GOOD: Car has an Engine as a field
class Engine
{
    public int HorsePower { get; set; }
    public void Start() { Console.WriteLine("Engine started."); }
}

class CarGood
{
    // Car HAS-A Engine — composition
    private Engine _engine = new Engine { HorsePower = 200 };

    public void StartCar()
    {
        _engine.Start(); // Delegate to the engine
        Console.WriteLine("Car is running.");
    }
}
```

**Rule of thumb:** Prefer composition over inheritance unless the IS-A relationship is obvious and stable.

---

## Try It — Exercises

---

### Exercise 1 — Shape Hierarchy

**Goal:** Create a `Shape` base class with properties `Color` and a virtual `GetArea()`. Create `Circle`, `Rectangle`, and `Triangle` subclasses. Each must override `GetArea()`. Print each shape's area.

**Expected Output:**
```
Red Circle — Area: 78.54
Blue Rectangle — Area: 24.00
Green Triangle — Area: 15.00
```

**Solution:**

```csharp
class Shape
{
    public string Color { get; set; }

    public Shape(string color)
    {
        Color = color;
    }

    public virtual double GetArea()
    {
        return 0;
    }

    public virtual void Describe()
    {
        Console.WriteLine($"{Color} {GetType().Name} — Area: {GetArea():F2}");
    }
}

class Circle : Shape
{
    public double Radius { get; }
    public Circle(string color, double radius) : base(color) { Radius = radius; }
    public override double GetArea() => Math.PI * Radius * Radius;
}

class Rectangle : Shape
{
    public double Width { get; }
    public double Height { get; }
    public Rectangle(string color, double w, double h) : base(color) { Width = w; Height = h; }
    public override double GetArea() => Width * Height;
}

class Triangle : Shape
{
    public double Base { get; }
    public double Height { get; }
    public Triangle(string color, double b, double h) : base(color) { Base = b; Height = h; }
    public override double GetArea() => 0.5 * Base * Height;
}

// Usage
Shape[] shapes = {
    new Circle("Red", 5),
    new Rectangle("Blue", 4, 6),
    new Triangle("Green", 5, 6)
};

foreach (var shape in shapes)
    shape.Describe();
```

---

### Exercise 2 — Animal Sounds

**Goal:** Create an `Animal` base class with a virtual `Speak()` method. Create `Dog`, `Cat`, `Cow`, `Duck` subclasses. Each overrides `Speak()`. Put all animals in an array and have them each speak.

**Solution:**

```csharp
class Animal
{
    public string Name { get; }
    public Animal(string name) { Name = name; }
    public virtual void Speak() => Console.WriteLine($"{Name} makes a sound.");
}

class Dog  : Animal { public Dog(string name)  : base(name) {} public override void Speak() => Console.WriteLine($"{Name}: Woof!"); }
class Cat  : Animal { public Cat(string name)  : base(name) {} public override void Speak() => Console.WriteLine($"{Name}: Meow!"); }
class Cow  : Animal { public Cow(string name)  : base(name) {} public override void Speak() => Console.WriteLine($"{Name}: Moo!"); }
class Duck : Animal { public Duck(string name) : base(name) {} public override void Speak() => Console.WriteLine($"{Name}: Quack!"); }

// Usage
Animal[] animals = {
    new Dog("Rex"),
    new Cat("Whiskers"),
    new Cow("Bessie"),
    new Duck("Donald")
};

foreach (var animal in animals)
    animal.Speak();
// Rex: Woof!
// Whiskers: Meow!
// Bessie: Moo!
// Donald: Quack!
```

---

### Exercise 3 — Vehicle Hierarchy

**Goal:** `Vehicle` base class (Make, Model, Year, virtual `GetFuelCost(double miles)`). Derive `GasCar` (mpg), `ElectricCar` (miles per kWh, cost per kWh), `Bicycle` (cost = 0). Calculate trip cost for 100 miles.

**Solution:**

```csharp
class Vehicle
{
    public string Make { get; }
    public string Model { get; }
    public int Year { get; }

    public Vehicle(string make, string model, int year)
    {
        Make = make; Model = model; Year = year;
    }

    public virtual double GetFuelCost(double miles) => 0;

    public void PrintTripCost(double miles)
    {
        Console.WriteLine($"{Year} {Make} {Model}: {miles}-mile trip costs ${GetFuelCost(miles):F2}");
    }
}

class GasCar : Vehicle
{
    private double _mpg;
    private double _gasPricePerGallon;

    public GasCar(string make, string model, int year, double mpg, double gasPrice)
        : base(make, model, year)
    {
        _mpg = mpg;
        _gasPricePerGallon = gasPrice;
    }

    public override double GetFuelCost(double miles)
    {
        double gallonsNeeded = miles / _mpg;
        return gallonsNeeded * _gasPricePerGallon;
    }
}

class ElectricCar : Vehicle
{
    private double _milesPerKwh;
    private double _costPerKwh;

    public ElectricCar(string make, string model, int year, double milesPerKwh, double costPerKwh)
        : base(make, model, year)
    {
        _milesPerKwh = milesPerKwh;
        _costPerKwh = costPerKwh;
    }

    public override double GetFuelCost(double miles)
    {
        double kwhNeeded = miles / _milesPerKwh;
        return kwhNeeded * _costPerKwh;
    }
}

class Bicycle : Vehicle
{
    public Bicycle(string make, string model, int year) : base(make, model, year) { }
    public override double GetFuelCost(double miles) => 0; // Pedal power is free!
}

// Usage
Vehicle[] vehicles = {
    new GasCar("Toyota", "Camry", 2022, 32, 3.50),        // 32 mpg, $3.50/gallon
    new ElectricCar("Tesla", "Model 3", 2023, 4.5, 0.12), // 4.5 mi/kWh, $0.12/kWh
    new Bicycle("Trek", "FX3", 2022)
};

foreach (var v in vehicles)
    v.PrintTripCost(100);
// 2022 Toyota Camry: 100-mile trip costs $10.94
// 2023 Tesla Model 3: 100-mile trip costs $2.67
// 2022 Trek FX3: 100-mile trip costs $0.00
```

---

### Exercise 4 — `base` Keyword Usage

**Goal:** Create a `Product` base class with a virtual `GetDescription()`. Create `DiscountedProduct` that overrides `GetDescription()` using `base.GetDescription()` and appends the discount info.

**Solution:**

```csharp
class Product
{
    public string Name { get; }
    public decimal Price { get; }

    public Product(string name, decimal price)
    {
        Name = name;
        Price = price;
    }

    public virtual string GetDescription()
    {
        return $"{Name} — {Price:C}";
    }
}

class DiscountedProduct : Product
{
    public decimal DiscountPercent { get; }

    public DiscountedProduct(string name, decimal price, decimal discountPercent)
        : base(name, price)
    {
        DiscountPercent = discountPercent;
    }

    public decimal DiscountedPrice => Price * (1 - DiscountPercent / 100m);

    public override string GetDescription()
    {
        string baseDesc = base.GetDescription(); // Get the base Product description
        return $"{baseDesc} — {DiscountPercent}% OFF → {DiscountedPrice:C}";
    }
}

// Usage
var normal = new Product("Widget", 19.99m);
var sale   = new DiscountedProduct("Gadget", 49.99m, 25);

Console.WriteLine(normal.GetDescription()); // Widget — $19.99
Console.WriteLine(sale.GetDescription());   // Gadget — $49.99 — 25% OFF → $37.49
```

---

### Exercise 5 — Multi-Level Inheritance

**Goal:** `LivingThing` → `Animal` → `Mammal` → `Dog`. Each level adds properties and methods. A `Dog` has access to everything from all levels.

**Solution:**

```csharp
class LivingThing
{
    public bool IsAlive { get; protected set; } = true;
    public void Breathe() => Console.WriteLine("Breathing...");
}

class Animal : LivingThing
{
    public string Name { get; }
    public Animal(string name) { Name = name; }
    public virtual void Eat() => Console.WriteLine($"{Name} eats.");
    public virtual void Move() => Console.WriteLine($"{Name} moves.");
}

class Mammal : Animal
{
    public string FurColor { get; }
    public Mammal(string name, string furColor) : base(name) { FurColor = furColor; }
    public void Nurse() => Console.WriteLine($"{Name} nurses young."); // Mammals nurse
}

class Dog : Mammal
{
    public string Breed { get; }
    public Dog(string name, string furColor, string breed) : base(name, furColor) { Breed = breed; }
    public void Fetch() => Console.WriteLine($"{Name} fetches!");
    public override void Move() => Console.WriteLine($"{Name} runs on four legs!");
}

// Usage
Dog rex = new Dog("Rex", "Brown", "Labrador");
rex.Breathe();   // LivingThing method
rex.Eat();       // Animal method
rex.Nurse();     // Mammal method
rex.Move();      // Overridden in Dog
rex.Fetch();     // Dog method
Console.WriteLine($"{rex.Name} — {rex.FurColor} {rex.Breed} — Alive: {rex.IsAlive}");
```

---

### Exercise 6 — Override `ToString()`

**Goal:** Create three classes (`Color`, `Point`, `Line`) that each override `ToString()` to provide meaningful output. Use inheritance: `Line` is composed of two `Point` objects (not inheritance — composition).

**Solution:**

```csharp
class Color
{
    public byte R { get; }
    public byte G { get; }
    public byte B { get; }
    public Color(byte r, byte g, byte b) { R = r; G = g; B = b; }
    public override string ToString() => $"#{R:X2}{G:X2}{B:X2}"; // Hex color
}

class Point
{
    public double X { get; }
    public double Y { get; }
    public Point(double x, double y) { X = x; Y = y; }
    public override string ToString() => $"({X:F1}, {Y:F1})";
    public double DistanceTo(Point other)
    {
        double dx = X - other.X;
        double dy = Y - other.Y;
        return Math.Sqrt(dx * dx + dy * dy);
    }
}

class Line
{
    public Point Start { get; }
    public Point End { get; }
    public Color LineColor { get; }
    public double Length => Start.DistanceTo(End);

    public Line(Point start, Point end, Color color)
    {
        Start = start;
        End = end;
        LineColor = color;
    }

    public override string ToString() => $"Line from {Start} to {End}, length={Length:F2}, color={LineColor}";
}

// Usage
var p1 = new Point(0, 0);
var p2 = new Point(3, 4);
var red = new Color(255, 0, 0);
var line = new Line(p1, p2, red);

Console.WriteLine(p1);   // (0.0, 0.0)
Console.WriteLine(p2);   // (3.0, 4.0)
Console.WriteLine(red);  // #FF0000
Console.WriteLine(line); // Line from (0.0, 0.0) to (3.0, 4.0), length=5.00, color=#FF0000
```

---

### Exercise 7 — Sealed Class

**Goal:** Create an `Account` class hierarchy: `Account` → `SavingsAccount` → (sealed stop here). Demonstrate that you cannot inherit from a sealed class.

**Solution:**

```csharp
class Account
{
    public string Owner { get; }
    public decimal Balance { get; protected set; }
    public Account(string owner, decimal balance) { Owner = owner; Balance = balance; }
    public virtual decimal GetInterestRate() => 0.01m;
}

class SavingsAccount : Account
{
    public SavingsAccount(string owner, decimal balance) : base(owner, balance) { }
    public override decimal GetInterestRate() => 0.035m;

    public void ApplyInterest()
    {
        decimal interest = Balance * GetInterestRate();
        Balance += interest;
        Console.WriteLine($"{Owner}'s savings: Applied {interest:C} interest. New balance: {Balance:C}");
    }
}

sealed class PremiumSavingsAccount : SavingsAccount
{
    public PremiumSavingsAccount(string owner, decimal balance) : base(owner, balance) { }
    public override decimal GetInterestRate() => 0.055m; // Higher rate for premium
}

// This would NOT compile:
// class SuperPremium : PremiumSavingsAccount { } // Error: sealed!

// Usage
var regular = new SavingsAccount("Alice", 10000m);
var premium = new PremiumSavingsAccount("Bob", 50000m);

regular.ApplyInterest(); // Interest at 3.5%
premium.ApplyInterest(); // Interest at 5.5%
```

---

### Exercise 8 — Composition over Inheritance

**Goal:** Show a case where composition is better. Create an `Engine` class and a `Car` class. `Car` should HAVE an engine, not BE an engine.

**Solution:**

```csharp
// Engine is its own class — self-contained
class Engine
{
    public int Horsepower { get; }
    public string FuelType { get; }
    private bool _isRunning;

    public Engine(int horsepower, string fuelType)
    {
        Horsepower = horsepower;
        FuelType = fuelType;
    }

    public void Start()
    {
        _isRunning = true;
        Console.WriteLine($"Engine ({Horsepower}hp {FuelType}) started.");
    }

    public void Stop()
    {
        _isRunning = false;
        Console.WriteLine("Engine stopped.");
    }

    public bool IsRunning => _isRunning;
}

// Car HAS-A Engine (composition, not inheritance)
class Car
{
    public string Make { get; }
    public string Model { get; }

    // The engine is a FIELD inside Car
    private Engine _engine;

    public Car(string make, string model, int horsepower, string fuelType)
    {
        Make = make;
        Model = model;
        _engine = new Engine(horsepower, fuelType); // Car creates its engine
    }

    public void Start()
    {
        Console.WriteLine($"{Make} {Model}:");
        _engine.Start(); // Delegate to the engine
    }

    public void Stop()
    {
        _engine.Stop();
    }

    public void PrintStatus()
    {
        Console.WriteLine($"{Make} {Model} — Running: {_engine.IsRunning}, Power: {_engine.Horsepower}hp");
    }
}

// Usage
var car = new Car("Toyota", "Camry", 203, "Gasoline");
car.PrintStatus(); // Toyota Camry — Running: False, Power: 203hp
car.Start();
car.PrintStatus(); // Toyota Camry — Running: True, Power: 203hp
car.Stop();
```

---

### Exercises 9-12 are in the Challenge Section

---

## Challenge Section

**Challenge 1:** Build a complete Animal hierarchy:
- `Animal`: Name, Age, virtual `Speak()`, `Eat()`, `Describe()`
- `Pet`: inherits Animal, adds `Owner` property, overrides `Describe()`
- `Dog`: inherits Pet, adds `Breed`, overrides `Speak()`, adds `Fetch()`
- `Cat`: inherits Pet, adds `IsIndoor`, overrides `Speak()`, adds `Purr()`
- `WildAnimal`: inherits Animal, adds `Habitat`, overrides `Describe()`
- Create 5 animals, put them in an `Animal[]` array, call `Describe()` on each

**Challenge 2:** Build an Employee hierarchy:
- `Employee`: Name, base salary, virtual `CalculatePay()`, virtual `PrintPaySlip()`
- `FullTimeEmployee`: fixed monthly salary
- `PartTimeEmployee`: hourly rate × hours worked
- `SalesEmployee`: base + commission (percent × sales amount)
- `Manager`: base + bonus percent
- Create one of each, print all pay slips

**Challenge 3:** Build a Shape hierarchy with 5 shapes (Circle, Rectangle, Triangle, Square, Ellipse). Add a static method `GetTotalArea(Shape[] shapes)` that sums all areas. Put 10 shapes in an array and calculate the total.

---

## Key Takeaways

| Keyword | Purpose |
|---|---|
| `class Child : Parent` | Child inherits from Parent |
| `virtual` | Base method can be overridden |
| `override` | Derived method replaces base method |
| `base()` | Call base class constructor |
| `base.Method()` | Call base class version of a method |
| `sealed class` | Cannot be inherited from |
| `sealed override` | Override that cannot be overridden again |
| `new` (method) | Hide base method (not override) |
| `protected` | Accessible in class and subclasses |
| `object` | Root of all classes in C# |

**The IS-A test:** Only use inheritance if you can truthfully say "Child IS-A Parent." Dog IS-A Animal? Yes — use inheritance. Car IS-A Engine? No — use composition instead.
