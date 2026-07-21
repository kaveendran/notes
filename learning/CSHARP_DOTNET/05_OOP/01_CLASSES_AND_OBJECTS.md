# Classes and Objects

## What Is Object-Oriented Programming?

Before writing a single line of code, let's understand what we're building toward.

Imagine you are an architect. You design a blueprint for a house. That blueprint describes:
- How many rooms the house has
- What color the walls are
- What actions can happen in the house (cooking, sleeping, opening the door)

The blueprint itself is NOT a house. You cannot live in a blueprint. But from that one blueprint, you can build many houses. Each house is a real, physical thing that exists in the world. Each house can have different wall colors even though they all came from the same blueprint.

In C#:
- The **blueprint** is called a **class**
- The **actual house** built from that blueprint is called an **object** (also called an **instance**)

This idea — organizing code around objects that have data and behavior — is called **Object-Oriented Programming (OOP)**.

---

## What Is a Class?

A class is a template that defines:

1. **Fields / Properties** — the DATA the object holds (like a house's color, number of rooms)
2. **Methods** — the ACTIONS the object can perform (like opening a door, turning on lights)
3. **Constructors** — the instructions for BUILDING the object

Think of a class like a cookie cutter. The cookie cutter is the class. Every cookie you stamp out is an object. Each cookie is separate — you can frost one differently from another — but they all came from the same cutter.

---

## Your First Class

```csharp
// The 'class' keyword tells C# we are defining a blueprint
// 'Person' is the name we give this blueprint
class Person
{
    // --- FIELDS ---
    // Fields are variables that belong to the class
    // They store the data each Person object will have

    public string Name;   // Every person has a name
    public int Age;       // Every person has an age

    // --- METHOD ---
    // A method is an action the Person can perform
    // 'void' means this method does not return a value
    // 'SayHello' is the name we chose for this action

    public void SayHello()
    {
        // 'Name' here refers to THIS object's name field
        Console.WriteLine("Hello, my name is " + Name);
    }
}
```

Now let's actually CREATE a Person object and use it:

```csharp
class Program
{
    static void Main(string[] args)
    {
        // 'new Person()' creates a brand-new Person object in memory
        // We store it in a variable called 'person1'
        // The type of this variable is 'Person' (our class)
        Person person1 = new Person();

        // We set the Name field using the dot (.) operator
        // The dot means "access something inside this object"
        person1.Name = "Alice";
        person1.Age = 30;

        // Now we call the SayHello method on person1
        // Output: Hello, my name is Alice
        person1.SayHello();

        // We can create a SECOND Person object — completely separate from person1
        Person person2 = new Person();
        person2.Name = "Bob";
        person2.Age = 25;

        // This Person says their own name
        // Output: Hello, my name is Bob
        person2.SayHello();

        // Changing person1 does NOT affect person2
        person1.Name = "Alice Updated";
        person1.SayHello(); // Output: Hello, my name is Alice Updated
        person2.SayHello(); // Output: Hello, my name is Bob (unchanged)
    }
}
```

**Output:**
```
Hello, my name is Alice
Hello, my name is Bob
Hello, my name is Alice Updated
Hello, my name is Bob
```

> **What do you think happens?** If you create 100 Person objects, how many `Name` fields exist in memory?
>
> **Answer:** 100. Each object has its own copy of each field. That's the whole point — each object is independent.

---

## Constructors — The Birth of an Object

Right now, when we create a Person, we have to set the name and age separately after creating them. That's like building an empty house and then deciding it needs rooms later.

A **constructor** is a special method that runs automatically when an object is created. It "sets up" the object at birth.

```csharp
class Person
{
    public string Name;
    public int Age;

    // This is a CONSTRUCTOR
    // It has the SAME NAME as the class
    // It has NO return type (not even void)
    // It runs automatically when you write 'new Person(...)'
    public Person(string name, int age)
    {
        // 'this.Name' refers to the field belonging to THIS object
        // 'name' (lowercase) is the parameter passed in
        // We copy the parameter value INTO the field
        this.Name = name;
        this.Age = age;
    }

    public void SayHello()
    {
        Console.WriteLine($"Hello, I am {Name} and I am {Age} years old.");
    }
}
```

Now creating a Person requires you to supply a name and age immediately:

```csharp
// You MUST provide name and age — the constructor requires them
// This is like saying "you cannot build this house without specifying the address"
Person alice = new Person("Alice", 30);
Person bob = new Person("Bob", 25);

alice.SayHello(); // Output: Hello, I am Alice and I am 30 years old.
bob.SayHello();   // Output: Hello, I am Bob and I am 25 years old.
```

---

## Properties — Smarter Fields

Fields (like `public string Name`) are raw data. Anyone can change them freely. That can lead to bugs — what if someone sets `Age = -500`?

**Properties** are like fields with built-in logic. They look like fields from the outside but act like methods on the inside.

The real-world analogy: a car's speedometer. You can READ the speed, but you cannot directly write a number on the speedometer. The speed changes only when you press the accelerator or brake.

```csharp
class Person
{
    // This is a BACKING FIELD — where the actual data lives
    // 'private' means ONLY code inside this class can use it directly
    private int _age;

    // This is a PROPERTY
    // It controls HOW the _age field is read and written
    public int Age
    {
        get
        {
            // 'get' runs when someone READS the Age property
            // We simply return the backing field's value
            return _age;
        }
        set
        {
            // 'set' runs when someone WRITES to the Age property
            // 'value' is the special keyword holding what they tried to set
            if (value < 0)
            {
                // We REJECT invalid data — no negative ages
                Console.WriteLine("Age cannot be negative!");
            }
            else
            {
                // The data is valid, so we store it
                _age = value;
            }
        }
    }
}
```

```csharp
Person p = new Person();

p.Age = 25;      // Calls the 'set' — stores 25 in _age
Console.WriteLine(p.Age); // Calls the 'get' — returns 25. Output: 25

p.Age = -10;     // Calls the 'set' — rejects it. Output: Age cannot be negative!
Console.WriteLine(p.Age); // Still 25! Output: 25
```

---

## Auto-Properties — The Shortcut

Writing a backing field + get + set for every property is a lot of typing. When you don't need special logic, C# gives you a shortcut:

```csharp
class Car
{
    // Auto-property: C# creates the backing field for you automatically
    // Looks simple but internally works just like a full property
    public string Make { get; set; }
    public string Model { get; set; }
    public int Year { get; set; }

    // Read-only auto-property: can only be set in constructor or declaration
    public string Vin { get; }

    public Car(string make, string model, int year, string vin)
    {
        Make = make;
        Model = model;
        Year = year;
        Vin = vin; // Can set read-only property here in constructor
    }

    public void DisplayInfo()
    {
        // String interpolation: {variable} inside $"..." gets replaced with the value
        Console.WriteLine($"{Year} {Make} {Model} - VIN: {Vin}");
    }
}
```

---

## Object Initializer Syntax

There is a convenient way to set multiple properties right when you create an object, without a special constructor:

```csharp
class Book
{
    public string Title { get; set; }
    public string Author { get; set; }
    public int Pages { get; set; }
    public double Price { get; set; }
}
```

```csharp
// Object initializer syntax: use { } to set properties right after 'new Book()'
// This is equivalent to calling the default constructor then setting each property
Book book1 = new Book
{
    Title = "The Hobbit",
    Author = "J.R.R. Tolkien",
    Pages = 310,
    Price = 12.99
};

// You can also use 'var' — C# figures out the type from the right side
var book2 = new Book
{
    Title = "1984",
    Author = "George Orwell",
    Pages = 328,
    Price = 9.99
};

Console.WriteLine($"{book1.Title} by {book1.Author}"); // The Hobbit by J.R.R. Tolkien
Console.WriteLine($"{book2.Title} by {book2.Author}"); // 1984 by George Orwell
```

---

## The `this` Keyword

`this` refers to the current object — the specific instance that a method is running on.

```csharp
class Rectangle
{
    public double Width { get; set; }
    public double Height { get; set; }

    // When 'width' (parameter) and 'Width' (property) have similar names,
    // 'this.Width' makes it clear we mean the property on THIS object
    public Rectangle(double width, double height)
    {
        this.Width = width;   // 'this.Width' = the property; 'width' = the parameter
        this.Height = height;
    }

    public double GetArea()
    {
        return this.Width * this.Height; // 'this' is optional here but makes it clear
    }

    // 'this' can also be used to pass the current object to another method
    public void PrintInfo()
    {
        Console.WriteLine($"Rectangle: {this.Width} x {this.Height}");
        Console.WriteLine($"Area: {this.GetArea()}");
    }
}
```

---

## Complete Example: BankAccount Class

Let's build something real. A bank account has:
- A balance (data)
- The ability to deposit (action)
- The ability to withdraw (action, with validation)
- An account number (data, read-only)

```csharp
class BankAccount
{
    // Read-only: account number never changes after creation
    public string AccountNumber { get; }

    // Owner's name
    public string OwnerName { get; set; }

    // Private backing field for balance
    // 'private' = only THIS class can touch it directly
    private decimal _balance;

    // Public property: anyone can READ balance, but no one can SET it directly
    // They must go through Deposit() or Withdraw()
    public decimal Balance
    {
        get { return _balance; }
        // No 'set' here = read-only from outside the class
    }

    // Constructor: when you open a bank account, you must provide a name and opening deposit
    public BankAccount(string accountNumber, string ownerName, decimal openingBalance)
    {
        AccountNumber = accountNumber;
        OwnerName = ownerName;

        // We use the private field directly here (we are inside the class)
        if (openingBalance < 0)
        {
            throw new ArgumentException("Opening balance cannot be negative.");
        }
        _balance = openingBalance;
    }

    // Method: add money to the account
    public void Deposit(decimal amount)
    {
        if (amount <= 0)
        {
            Console.WriteLine("Deposit amount must be positive.");
            return; // Stop the method early
        }

        _balance += amount; // Add to balance
        Console.WriteLine($"Deposited {amount:C}. New balance: {_balance:C}");
    }

    // Method: take money out — but only if enough exists
    public bool Withdraw(decimal amount)
    {
        if (amount <= 0)
        {
            Console.WriteLine("Withdrawal amount must be positive.");
            return false; // Return false = failed
        }

        if (amount > _balance)
        {
            Console.WriteLine($"Insufficient funds. Balance: {_balance:C}, Requested: {amount:C}");
            return false;
        }

        _balance -= amount; // Subtract from balance
        Console.WriteLine($"Withdrew {amount:C}. New balance: {_balance:C}");
        return true; // Return true = success
    }

    // Method: print a summary of this account
    public void PrintStatement()
    {
        Console.WriteLine("--- Account Statement ---");
        Console.WriteLine($"Account: {AccountNumber}");
        Console.WriteLine($"Owner:   {OwnerName}");
        Console.WriteLine($"Balance: {_balance:C}");
        Console.WriteLine("-------------------------");
    }
}
```

Let's use it:

```csharp
// Create two bank accounts
BankAccount alice = new BankAccount("ACC-001", "Alice Smith", 500.00m);
BankAccount bob = new BankAccount("ACC-002", "Bob Jones", 1000.00m);

// Alice deposits some money
alice.Deposit(250.00m);   // Deposited $250.00. New balance: $750.00

// Alice tries to withdraw too much
alice.Withdraw(1000.00m); // Insufficient funds. Balance: $750.00, Requested: $1,000.00

// Alice successfully withdraws
alice.Withdraw(100.00m);  // Withdrew $100.00. New balance: $650.00

// Print statements
alice.PrintStatement();
bob.PrintStatement();

// Try to set balance directly — this will NOT compile!
// alice.Balance = 9999; // ERROR: Balance has no setter
```

**Output:**
```
Deposited $250.00. New balance: $750.00
Insufficient funds. Balance: $750.00, Requested: $1,000.00
Withdrew $100.00. New balance: $650.00
--- Account Statement ---
Account: ACC-001
Owner:   Alice Smith
Balance: $650.00
-------------------------
--- Account Statement ---
Account: ACC-002
Owner:   Bob Jones
Balance: $1,000.00
-------------------------
```

---

## Complete Example: Car Class

```csharp
class Car
{
    // Properties with auto-implementation
    public string Make { get; set; }
    public string Model { get; set; }
    public int Year { get; set; }
    public string Color { get; set; }

    // Private field — tracked internally, exposed via property
    private int _mileage;

    public int Mileage
    {
        get { return _mileage; }
    }

    // Is the engine currently running?
    private bool _isRunning;

    public bool IsRunning
    {
        get { return _isRunning; }
    }

    // Constructor
    public Car(string make, string model, int year, string color)
    {
        Make = make;
        Model = model;
        Year = year;
        Color = color;
        _mileage = 0;
        _isRunning = false;
    }

    // Start the engine
    public void Start()
    {
        if (_isRunning)
        {
            Console.WriteLine($"{Make} {Model} is already running.");
            return;
        }
        _isRunning = true;
        Console.WriteLine($"{Make} {Model} engine started. Vroom!");
    }

    // Stop the engine
    public void Stop()
    {
        if (!_isRunning)
        {
            Console.WriteLine($"{Make} {Model} is not running.");
            return;
        }
        _isRunning = false;
        Console.WriteLine($"{Make} {Model} engine stopped.");
    }

    // Drive the car — only works if running
    public void Drive(int miles)
    {
        if (!_isRunning)
        {
            Console.WriteLine("You need to start the car first!");
            return;
        }
        if (miles <= 0)
        {
            Console.WriteLine("Miles must be positive.");
            return;
        }
        _mileage += miles;
        Console.WriteLine($"Drove {miles} miles. Total mileage: {_mileage}");
    }

    public void DisplayInfo()
    {
        Console.WriteLine($"{Year} {Color} {Make} {Model} | Mileage: {_mileage} | Running: {_isRunning}");
    }
}
```

```csharp
Car myCar = new Car("Toyota", "Camry", 2022, "Blue");
myCar.DisplayInfo();  // 2022 Blue Toyota Camry | Mileage: 0 | Running: False

myCar.Drive(10);      // You need to start the car first!
myCar.Start();        // Toyota Camry engine started. Vroom!
myCar.Drive(50);      // Drove 50 miles. Total mileage: 50
myCar.Drive(30);      // Drove 30 miles. Total mileage: 80
myCar.Stop();         // Toyota Camry engine stopped.
myCar.DisplayInfo();  // 2022 Blue Toyota Camry | Mileage: 80 | Running: False
```

---

## Try It — Exercises

Work through each exercise. Try to write the solution yourself before looking at the answer.

---

### Exercise 1 — Create a Simple Dog Class

**Goal:** Create a `Dog` class with properties Name, Breed, Age, and a method `Bark()` that prints "{Name} says: Woof!"

**Expected Output:**
```
Rex says: Woof!
Bella says: Woof!
```

**Solution:**

```csharp
class Dog
{
    // Auto-properties for each piece of data
    public string Name { get; set; }
    public string Breed { get; set; }
    public int Age { get; set; }

    // Constructor to set up the dog at creation
    public Dog(string name, string breed, int age)
    {
        Name = name;
        Breed = breed;
        Age = age;
    }

    // Bark method — uses the dog's own Name
    public void Bark()
    {
        Console.WriteLine($"{Name} says: Woof!");
    }
}

// Usage
Dog rex = new Dog("Rex", "German Shepherd", 3);
Dog bella = new Dog("Bella", "Labrador", 5);

rex.Bark();   // Rex says: Woof!
bella.Bark(); // Bella says: Woof!
```

---

### Exercise 2 — Calculator Class

**Goal:** Create a `Calculator` class with methods `Add`, `Subtract`, `Multiply`, `Divide`. Each takes two doubles and returns a double. Divide should handle division by zero.

**Expected Output:**
```
10 + 5 = 15
10 - 5 = 5
10 * 5 = 50
10 / 5 = 2
10 / 0 = Cannot divide by zero
```

**Solution:**

```csharp
class Calculator
{
    // Each method takes two numbers and returns their result
    public double Add(double a, double b)
    {
        return a + b;
    }

    public double Subtract(double a, double b)
    {
        return a - b;
    }

    public double Multiply(double a, double b)
    {
        return a * b;
    }

    // Divide is special — we must handle division by zero
    public string Divide(double a, double b)
    {
        if (b == 0)
        {
            return "Cannot divide by zero"; // Return an error message
        }
        return (a / b).ToString(); // Convert result to string to match return type
    }
}

// Usage
Calculator calc = new Calculator();
Console.WriteLine($"10 + 5 = {calc.Add(10, 5)}");
Console.WriteLine($"10 - 5 = {calc.Subtract(10, 5)}");
Console.WriteLine($"10 * 5 = {calc.Multiply(10, 5)}");
Console.WriteLine($"10 / 5 = {calc.Divide(10, 5)}");
Console.WriteLine($"10 / 0 = {calc.Divide(10, 0)}");
```

---

### Exercise 3 — Student Class with Grade Average

**Goal:** Create a `Student` class. Store the student's name and up to 5 test scores. Add a method `GetAverage()` that returns the average score. Add `PrintReport()` that shows name and average.

**Expected Output:**
```
Student: Emma
Scores: 85, 92, 78, 90, 88
Average: 86.6
Grade: B
```

**Solution:**

```csharp
class Student
{
    public string Name { get; set; }

    // An array stores multiple values of the same type
    // double[] is an array of doubles
    private double[] _scores;
    private int _scoreCount; // How many scores have been added

    public Student(string name)
    {
        Name = name;
        _scores = new double[5]; // Room for 5 scores
        _scoreCount = 0;
    }

    // Add a score to the array
    public void AddScore(double score)
    {
        if (_scoreCount >= 5)
        {
            Console.WriteLine("Cannot add more than 5 scores.");
            return;
        }
        _scores[_scoreCount] = score; // Store at current position
        _scoreCount++;                // Move to next position
    }

    // Calculate average of all added scores
    public double GetAverage()
    {
        if (_scoreCount == 0) return 0;

        double total = 0;
        for (int i = 0; i < _scoreCount; i++)
        {
            total += _scores[i]; // Add each score to total
        }
        return total / _scoreCount; // Divide by number of scores
    }

    // Get letter grade based on average
    public string GetGrade()
    {
        double avg = GetAverage();
        if (avg >= 90) return "A";
        if (avg >= 80) return "B";
        if (avg >= 70) return "C";
        if (avg >= 60) return "D";
        return "F";
    }

    public void PrintReport()
    {
        Console.WriteLine($"Student: {Name}");
        Console.Write("Scores: ");
        for (int i = 0; i < _scoreCount; i++)
        {
            Console.Write(_scores[i]);
            if (i < _scoreCount - 1) Console.Write(", "); // Comma between scores
        }
        Console.WriteLine();
        Console.WriteLine($"Average: {GetAverage():F1}"); // F1 = 1 decimal place
        Console.WriteLine($"Grade: {GetGrade()}");
    }
}

// Usage
Student emma = new Student("Emma");
emma.AddScore(85);
emma.AddScore(92);
emma.AddScore(78);
emma.AddScore(90);
emma.AddScore(88);
emma.PrintReport();
```

---

### Exercise 4 — Multiple Objects from One Class

**Goal:** Create a `Rectangle` class with Width and Height properties. Add methods `GetArea()`, `GetPerimeter()`, and `IsSquare()`. Create 3 different rectangles and display their info.

**Expected Output:**
```
Rectangle 1: 4 x 6 | Area: 24 | Perimeter: 20 | Square: False
Rectangle 2: 5 x 5 | Area: 25 | Perimeter: 20 | Square: True
Rectangle 3: 3 x 9 | Area: 27 | Perimeter: 24 | Square: False
```

**Solution:**

```csharp
class Rectangle
{
    public double Width { get; set; }
    public double Height { get; set; }

    public Rectangle(double width, double height)
    {
        Width = width;
        Height = height;
    }

    public double GetArea()
    {
        return Width * Height;
    }

    public double GetPerimeter()
    {
        return 2 * (Width + Height);
    }

    // A rectangle is a square if width equals height
    public bool IsSquare()
    {
        return Width == Height;
    }

    public void PrintInfo(string label)
    {
        Console.WriteLine($"{label}: {Width} x {Height} | Area: {GetArea()} | Perimeter: {GetPerimeter()} | Square: {IsSquare()}");
    }
}

// Usage — three separate objects
Rectangle r1 = new Rectangle(4, 6);
Rectangle r2 = new Rectangle(5, 5);
Rectangle r3 = new Rectangle(3, 9);

r1.PrintInfo("Rectangle 1");
r2.PrintInfo("Rectangle 2");
r3.PrintInfo("Rectangle 3");
```

---

### Exercise 5 — Library Book Tracker

**Goal:** Create a `LibraryBook` class with Title, Author, IsAvailable. Add `CheckOut()` and `Return()` methods that change availability and print a message.

**Expected Output:**
```
"Dune" checked out successfully.
"Dune" is not available.
"Dune" returned successfully.
"Dune" checked out successfully.
```

**Solution:**

```csharp
class LibraryBook
{
    public string Title { get; set; }
    public string Author { get; set; }
    public bool IsAvailable { get; private set; } // Only THIS class can set it

    public LibraryBook(string title, string author)
    {
        Title = title;
        Author = author;
        IsAvailable = true; // Books start as available
    }

    public void CheckOut()
    {
        if (!IsAvailable)
        {
            Console.WriteLine($"\"{Title}\" is not available.");
            return;
        }
        IsAvailable = false;
        Console.WriteLine($"\"{Title}\" checked out successfully.");
    }

    public void Return()
    {
        if (IsAvailable)
        {
            Console.WriteLine($"\"{Title}\" was not checked out.");
            return;
        }
        IsAvailable = true;
        Console.WriteLine($"\"{Title}\" returned successfully.");
    }
}

// Usage
LibraryBook dune = new LibraryBook("Dune", "Frank Herbert");
dune.CheckOut(); // "Dune" checked out successfully.
dune.CheckOut(); // "Dune" is not available.
dune.Return();   // "Dune" returned successfully.
dune.CheckOut(); // "Dune" checked out successfully.
```

---

### Exercise 6 — Counter Class

**Goal:** Create a `Counter` class with a Count property. Methods: `Increment()`, `Decrement()`, `Reset()`, `IncrementBy(int amount)`. Count cannot go below 0.

**Solution:**

```csharp
class Counter
{
    // Read-only from outside; only this class can change it
    public int Count { get; private set; }

    public Counter()
    {
        Count = 0; // Start at zero
    }

    public void Increment()
    {
        Count++;
        Console.WriteLine($"Count: {Count}");
    }

    public void Decrement()
    {
        if (Count == 0)
        {
            Console.WriteLine("Count cannot go below 0.");
            return;
        }
        Count--;
        Console.WriteLine($"Count: {Count}");
    }

    public void Reset()
    {
        Count = 0;
        Console.WriteLine("Counter reset to 0.");
    }

    public void IncrementBy(int amount)
    {
        if (amount <= 0)
        {
            Console.WriteLine("Amount must be positive.");
            return;
        }
        Count += amount;
        Console.WriteLine($"Count: {Count}");
    }
}

// Usage
Counter c = new Counter();
c.Increment();       // Count: 1
c.Increment();       // Count: 2
c.IncrementBy(5);    // Count: 7
c.Decrement();       // Count: 6
c.Reset();           // Counter reset to 0
c.Decrement();       // Count cannot go below 0.
```

---

### Exercise 7 — Object Initializer Practice

**Goal:** Create a `Movie` class with Title, Director, Year, Rating (0.0 to 10.0). Use object initializer syntax to create 3 movies. Print each movie's details.

**Solution:**

```csharp
class Movie
{
    public string Title { get; set; }
    public string Director { get; set; }
    public int Year { get; set; }
    public double Rating { get; set; }

    public void PrintDetails()
    {
        Console.WriteLine($"{Title} ({Year}) - Dir: {Director} - Rating: {Rating}/10");
    }
}

// Usage — object initializer syntax
var movie1 = new Movie
{
    Title = "Inception",
    Director = "Christopher Nolan",
    Year = 2010,
    Rating = 8.8
};

var movie2 = new Movie
{
    Title = "The Matrix",
    Director = "The Wachowskis",
    Year = 1999,
    Rating = 8.7
};

var movie3 = new Movie
{
    Title = "Interstellar",
    Director = "Christopher Nolan",
    Year = 2014,
    Rating = 8.6
};

movie1.PrintDetails();
movie2.PrintDetails();
movie3.PrintDetails();
```

**Output:**
```
Inception (2010) - Dir: Christopher Nolan - Rating: 8.8/10
The Matrix (1999) - Dir: The Wachowskis - Rating: 8.7/10
Interstellar (2014) - Dir: Christopher Nolan - Rating: 8.6/10
```

---

### Exercise 8 — Inventory Item

**Goal:** Create an `InventoryItem` class. Properties: Name, Quantity, Price. Methods: `AddStock(int qty)`, `RemoveStock(int qty)` (cannot go negative), `GetTotalValue()` (Quantity * Price).

**Solution:**

```csharp
class InventoryItem
{
    public string Name { get; set; }
    public int Quantity { get; private set; }
    public decimal Price { get; set; }

    public InventoryItem(string name, int quantity, decimal price)
    {
        Name = name;
        Quantity = quantity;
        Price = price;
    }

    public void AddStock(int qty)
    {
        if (qty <= 0)
        {
            Console.WriteLine("Quantity to add must be positive.");
            return;
        }
        Quantity += qty;
        Console.WriteLine($"Added {qty} units of {Name}. Stock: {Quantity}");
    }

    public void RemoveStock(int qty)
    {
        if (qty <= 0)
        {
            Console.WriteLine("Quantity to remove must be positive.");
            return;
        }
        if (qty > Quantity)
        {
            Console.WriteLine($"Not enough stock. Available: {Quantity}, Requested: {qty}");
            return;
        }
        Quantity -= qty;
        Console.WriteLine($"Removed {qty} units of {Name}. Stock: {Quantity}");
    }

    public decimal GetTotalValue()
    {
        return Quantity * Price;
    }

    public void PrintInfo()
    {
        Console.WriteLine($"{Name}: {Quantity} units @ {Price:C} each = {GetTotalValue():C} total value");
    }
}

// Usage
var item = new InventoryItem("Widget", 100, 2.50m);
item.PrintInfo();       // Widget: 100 units @ $2.50 each = $250.00 total value
item.AddStock(50);      // Added 50 units of Widget. Stock: 150
item.RemoveStock(200);  // Not enough stock. Available: 150, Requested: 200
item.RemoveStock(30);   // Removed 30 units of Widget. Stock: 120
item.PrintInfo();       // Widget: 120 units @ $2.50 each = $300.00 total value
```

---

### Exercise 9 — Build a Simple Contact

**Goal:** Using object initializer syntax ONLY (no constructor with parameters), create a `Contact` class with FirstName, LastName, Phone, Email. Add a `GetFullName()` method and a `Print()` method.

**Solution:**

```csharp
class Contact
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string Phone { get; set; }
    public string Email { get; set; }

    public string GetFullName()
    {
        return $"{FirstName} {LastName}";
    }

    public void Print()
    {
        Console.WriteLine($"Name:  {GetFullName()}");
        Console.WriteLine($"Phone: {Phone}");
        Console.WriteLine($"Email: {Email}");
        Console.WriteLine();
    }
}

// Usage — no constructor parameters, using object initializer
var contact1 = new Contact
{
    FirstName = "Sarah",
    LastName = "Connor",
    Phone = "555-1234",
    Email = "sarah@example.com"
};

var contact2 = new Contact
{
    FirstName = "John",
    LastName = "Doe",
    Phone = "555-5678",
    Email = "john@example.com"
};

contact1.Print();
contact2.Print();
```

---

### Exercise 10 — Temperature Converter

**Goal:** Create a `Temperature` class. Store temperature internally as Celsius. Add a property `Fahrenheit` that converts on the fly when read. Formula: F = C * 9/5 + 32.

**Solution:**

```csharp
class Temperature
{
    // Store internally as Celsius
    public double Celsius { get; set; }

    // Fahrenheit is a COMPUTED property — calculated from Celsius
    public double Fahrenheit
    {
        get
        {
            // Convert Celsius to Fahrenheit when someone reads this property
            return (Celsius * 9.0 / 5.0) + 32.0;
        }
        set
        {
            // Convert Fahrenheit to Celsius when someone sets this property
            Celsius = (value - 32.0) * 5.0 / 9.0;
        }
    }

    public Temperature(double celsius)
    {
        Celsius = celsius;
    }

    public void Print()
    {
        Console.WriteLine($"{Celsius:F1}°C = {Fahrenheit:F1}°F");
    }
}

// Usage
Temperature boiling = new Temperature(100);
boiling.Print(); // 100.0°C = 212.0°F

Temperature freezing = new Temperature(0);
freezing.Print(); // 0.0°C = 32.0°F

Temperature body = new Temperature(37);
body.Print(); // 37.0°C = 98.6°F

// Set via Fahrenheit
Temperature room = new Temperature(0);
room.Fahrenheit = 72;
room.Print(); // 22.2°C = 72.0°F
```

---

### Exercise 11 — Alarm Clock

**Goal:** Create an `AlarmClock` class. Properties: Hour (0-23), Minute (0-59), IsSet. Methods: `SetAlarm(int hour, int minute)`, `TurnOff()`, `CheckAlarm(int currentHour, int currentMinute)` that prints "ALARM!" if time matches and alarm is set.

**Solution:**

```csharp
class AlarmClock
{
    private int _hour;
    private int _minute;

    public int Hour
    {
        get { return _hour; }
        private set
        {
            if (value < 0 || value > 23)
                throw new ArgumentException("Hour must be 0-23.");
            _hour = value;
        }
    }

    public int Minute
    {
        get { return _minute; }
        private set
        {
            if (value < 0 || value > 59)
                throw new ArgumentException("Minute must be 0-59.");
            _minute = value;
        }
    }

    public bool IsSet { get; private set; }

    public void SetAlarm(int hour, int minute)
    {
        Hour = hour;
        Minute = minute;
        IsSet = true;
        Console.WriteLine($"Alarm set for {Hour:D2}:{Minute:D2}");
    }

    public void TurnOff()
    {
        IsSet = false;
        Console.WriteLine("Alarm turned off.");
    }

    public void CheckAlarm(int currentHour, int currentMinute)
    {
        if (IsSet && currentHour == Hour && currentMinute == Minute)
        {
            Console.WriteLine($"ALARM! It is {currentHour:D2}:{currentMinute:D2}!");
        }
    }
}

// Usage
AlarmClock clock = new AlarmClock();
clock.SetAlarm(7, 30);       // Alarm set for 07:30
clock.CheckAlarm(7, 0);      // Nothing — not 7:30 yet
clock.CheckAlarm(7, 30);     // ALARM! It is 07:30!
clock.TurnOff();             // Alarm turned off.
clock.CheckAlarm(7, 30);     // Nothing — alarm is off
```

---

### Exercise 12 — Putting It All Together: Mini Store

**Goal:** Create a `Product` class and a `ShoppingCart` class. ShoppingCart holds up to 10 products. Add methods `AddProduct(Product p)`, `GetTotal()`, `PrintCart()`.

**Solution:**

```csharp
class Product
{
    public string Name { get; set; }
    public decimal Price { get; set; }
    public int Quantity { get; set; }

    public Product(string name, decimal price, int quantity)
    {
        Name = name;
        Price = price;
        Quantity = quantity;
    }

    public decimal GetLineTotal()
    {
        return Price * Quantity;
    }
}

class ShoppingCart
{
    private Product[] _items;
    private int _itemCount;

    public ShoppingCart()
    {
        _items = new Product[10]; // Max 10 items
        _itemCount = 0;
    }

    public void AddProduct(Product product)
    {
        if (_itemCount >= 10)
        {
            Console.WriteLine("Cart is full.");
            return;
        }
        _items[_itemCount] = product;
        _itemCount++;
        Console.WriteLine($"Added: {product.Name}");
    }

    public decimal GetTotal()
    {
        decimal total = 0;
        for (int i = 0; i < _itemCount; i++)
        {
            total += _items[i].GetLineTotal();
        }
        return total;
    }

    public void PrintCart()
    {
        Console.WriteLine("=== Shopping Cart ===");
        for (int i = 0; i < _itemCount; i++)
        {
            var item = _items[i];
            Console.WriteLine($"  {item.Name} x{item.Quantity} @ {item.Price:C} = {item.GetLineTotal():C}");
        }
        Console.WriteLine($"  TOTAL: {GetTotal():C}");
        Console.WriteLine("=====================");
    }
}

// Usage
var cart = new ShoppingCart();
cart.AddProduct(new Product("Apple", 0.99m, 4));
cart.AddProduct(new Product("Bread", 2.49m, 1));
cart.AddProduct(new Product("Milk", 3.99m, 2));
cart.PrintCart();
```

**Output:**
```
Added: Apple
Added: Bread
Added: Milk
=== Shopping Cart ===
  Apple x4 @ $0.99 = $3.96
  Bread x1 @ $2.49 = $2.49
  Milk x2 @ $3.99 = $7.98
  TOTAL: $14.43
=====================
```

---

## Challenge Section

These exercises combine multiple concepts. Try them without looking at solutions first.

**Challenge 1:** Create a `DiceGame` class. It has two players (names stored as strings). A method `Roll()` generates a random number 1-6 for each player. The player with the higher number wins (or it's a tie). Track each player's wins. Print the current score after each roll.

**Challenge 2:** Create a `Playlist` class that holds up to 20 song titles. Methods: `AddSong(string title)`, `RemoveSong(string title)`, `Shuffle()` (randomize the order), `PlayNext()` (returns and removes the first song), `PrintPlaylist()`.

**Challenge 3:** Design a `ParkingLot` class. It has 10 spaces. Cars can enter (provide a license plate) and exit (provide a license plate). The class tracks which space each car is in. Methods: `ParkCar(string plate)`, `RemoveCar(string plate)`, `PrintStatus()`.

---

## Key Takeaways

| Concept | What It Means | Example |
|---|---|---|
| Class | A blueprint / template | `class Dog { }` |
| Object | A real instance created from the class | `Dog rex = new Dog();` |
| Field | Raw variable stored in the object | `public string Name;` |
| Property | Smart field with get/set logic | `public int Age { get; set; }` |
| Constructor | Method that runs when object is created | `public Dog(string name) { }` |
| `this` | Refers to the current object | `this.Name = name;` |
| `new` | Creates an object from a class | `new Dog("Rex", 3)` |
| Auto-property | Property with no custom logic | `public string Name { get; set; }` |
| Object initializer | Set properties at creation time | `new Dog { Name = "Rex" }` |

**The most important idea:** A class is a template. Every time you use `new`, you create a brand-new, independent copy of that template as a real object in memory. Objects do not share data with each other (unless you explicitly design them to).
