# Switch and Pattern Matching

## What Problem Does Switch Solve?

Imagine you need to handle 7 different days of the week. With `if/else` it looks like this:

```csharp
if (day == 1) { ... }
else if (day == 2) { ... }
else if (day == 3) { ... }
else if (day == 4) { ... }
else if (day == 5) { ... }
else if (day == 6) { ... }
else if (day == 7) { ... }
```

That is repetitive and hard to scan. The `switch` statement was designed for exactly this situation: when you have **one variable** and want to do **different things based on its specific value**.

---

## Real-World Analogy

Think of a **hotel room keycard machine**. You insert your card (one input) and the machine checks which room number is encoded on it, then routes you to the right floor. There is one input, many possible outcomes, and each outcome is clearly labelled.

A `switch` is that routing machine.

---

## Classic Switch Statement

```csharp
int dayNumber = 3;

switch (dayNumber)          // Put the variable you are checking in here
{
    case 1:                 // If dayNumber equals 1...
        Console.WriteLine("Monday");
        break;              // Stop here — exit the switch

    case 2:                 // If dayNumber equals 2...
        Console.WriteLine("Tuesday");
        break;

    case 3:                 // If dayNumber equals 3...
        Console.WriteLine("Wednesday");
        break;

    case 4:
        Console.WriteLine("Thursday");
        break;

    case 5:
        Console.WriteLine("Friday");
        break;

    case 6:
        Console.WriteLine("Saturday");
        break;

    case 7:
        Console.WriteLine("Sunday");
        break;

    default:                // None of the cases matched
        Console.WriteLine("Invalid day number.");
        break;
}
```

**Output:**
```
Wednesday
```

---

## The `break` Statement

Every `case` block **must** end with `break` (or `return`, or `throw`). This tells C# to exit the `switch` statement.

In some older languages (like C or JavaScript), forgetting `break` causes the code to "fall through" into the next case. C# intentionally makes this a compiler error — it forces you to be explicit. This prevents a very common class of bugs.

```csharp
// This will NOT compile in C# — missing break
switch (x)
{
    case 1:
        Console.WriteLine("One");
        // ERROR: Control cannot fall through from one case label to another
    case 2:
        Console.WriteLine("Two");
        break;
}
```

---

## Grouping Cases Together (Intentional Fall-Through)

If you want multiple cases to do the same thing, you can stack them:

```csharp
int month = 4;

switch (month)
{
    case 3:
    case 4:
    case 5:
        Console.WriteLine("Spring");   // Runs for month 3, 4, OR 5
        break;

    case 6:
    case 7:
    case 8:
        Console.WriteLine("Summer");   // Runs for month 6, 7, OR 8
        break;

    case 9:
    case 10:
    case 11:
        Console.WriteLine("Autumn");
        break;

    case 12:
    case 1:
    case 2:
        Console.WriteLine("Winter");
        break;

    default:
        Console.WriteLine("Invalid month.");
        break;
}
```

**Output:**
```
Spring
```

This is the **only** allowed form of fall-through in C# — stacking empty cases.

---

## Switch With Strings

Switch works with strings too, not just numbers:

```csharp
string command = "start";

switch (command)
{
    case "start":
        Console.WriteLine("Starting the engine...");
        break;

    case "stop":
        Console.WriteLine("Stopping the engine...");
        break;

    case "pause":
        Console.WriteLine("Engine paused.");
        break;

    default:
        Console.WriteLine($"Unknown command: {command}");
        break;
}
```

**Output:**
```
Starting the engine...
```

> **Note:** String comparison in switch is case-sensitive. `"Start"` and `"start"` are different cases.

---

## Modern C# — Switch Expressions

C# 8 introduced a cleaner, more compact syntax called a **switch expression**. Instead of a statement that does something, it **evaluates to a value** that you can assign.

Think of the old switch like an if/else block, and the new switch expression like a lookup table.

**Classic switch statement (old way):**
```csharp
string season;
switch (month)
{
    case 3: case 4: case 5:
        season = "Spring";
        break;
    case 6: case 7: case 8:
        season = "Summer";
        break;
    default:
        season = "Unknown";
        break;
}
```

**Switch expression (modern way):**
```csharp
int month = 7;

string season = month switch              // The variable comes BEFORE the word 'switch'
{
    3 or 4 or 5   => "Spring",            // 'or' combines multiple values
    6 or 7 or 8   => "Summer",            // '=>' means "maps to"
    9 or 10 or 11 => "Autumn",
    12 or 1 or 2  => "Winter",
    _             => "Invalid month"      // '_' is the default (discard pattern)
};

Console.WriteLine(season);               // Output: Summer
```

The switch expression is cleaner because:
- No `case` or `break` keywords cluttering things up.
- It produces a value directly.
- The `_` (underscore) is the default arm.

---

## Pattern Matching

Pattern matching is where C# becomes very powerful. Instead of only matching exact values, you can match by **type**, by **condition**, and by **structure**.

---

### Type Patterns

Check what *type* an object is:

```csharp
object mystery = 42;          // 'object' can hold anything

string description = mystery switch
{
    int i    => $"It's an integer: {i}",      // Match if it's an int, capture it as 'i'
    string s => $"It's a string: {s}",        // Match if it's a string
    bool b   => $"It's a boolean: {b}",       // Match if it's a bool
    _        => "It's something else"
};

Console.WriteLine(description);  // Output: It's an integer: 42
```

> **What do you think happens if `mystery = "hello"`?**
> Answer: The second arm matches, and it prints: `It's a string: hello`

---

### When Guards — Adding Extra Conditions

Sometimes matching a type is not enough. You want to match AND check a condition. Use `when`:

```csharp
int temperature = 95;

string advice = temperature switch
{
    < 0           => "Freezing! Stay inside.",        // Less than 0
    >= 0 and < 10 => "Very cold. Wear a coat.",       // Between 0 and 9
    >= 10 and < 20 => "Cool. Light jacket.",
    >= 20 and < 30 => "Comfortable.",
    >= 30 and < 40 => "Hot! Drink water.",
    _             => "Extreme heat warning!"          // 40+
};

Console.WriteLine(advice);  // Output: Extreme heat warning!
```

---

### Property Patterns

You can match based on the **properties** of an object:

```csharp
// Define a simple record (a simple data type)
record Person(string Name, int Age);

Person person = new Person("Alice", 17);

string category = person switch
{
    { Age: < 13 }            => "Child",       // Property pattern: check Age property
    { Age: < 18 }            => "Teenager",
    { Age: < 65 }            => "Adult",
    { Age: >= 65 }           => "Senior"
};

Console.WriteLine(category);  // Output: Teenager
```

You can even combine property patterns:

```csharp
string message = person switch
{
    { Name: "Alice", Age: < 18 }  => "Alice is a minor.",    // Name AND Age
    { Name: "Alice" }             => "Alice is an adult.",
    _                             => $"{person.Name} is someone else."
};
```

---

## Worked Example: Shape Area Calculator

A great demonstration of pattern matching — calculating areas for different shapes without a big if/else chain:

```csharp
// Define records for each shape
record Circle(double Radius);
record Rectangle(double Width, double Height);
record Triangle(double Base, double Height);

// Calculate area using pattern matching
object shape = new Circle(5.0);     // Can be any of the three shapes

double area = shape switch
{
    Circle c        => Math.PI * c.Radius * c.Radius,           // π × r²
    Rectangle r     => r.Width * r.Height,                      // w × h
    Triangle t      => 0.5 * t.Base * t.Height,                 // ½ × b × h
    _               => throw new InvalidOperationException("Unknown shape")
};

Console.WriteLine($"Area: {area:F2}");  // Output: Area: 78.54
```

This is far cleaner than checking `shape is Circle` repeatedly with if statements.

---

## When to Use Switch vs If/Else

| Use `switch` when...                                    | Use `if/else` when...                          |
|---------------------------------------------------------|------------------------------------------------|
| You are checking one variable against many exact values | You have complex, unrelated conditions         |
| You need type-based or property-based routing           | Conditions involve multiple different variables|
| Readability benefits from a table-like structure        | You have only 2-3 conditions                   |
| Using modern pattern matching features                  | Ranges are complex and overlapping             |

---

## Try It Exercises

---

### Exercise 1 — Day Name

Write a switch that takes a day number (1-7) and prints the full day name.

**Expected output for `day = 5`:**
```
Friday
```

**Solution:**
```csharp
int day = 5;

string dayName = day switch
{
    1 => "Monday",
    2 => "Tuesday",
    3 => "Wednesday",
    4 => "Thursday",
    5 => "Friday",
    6 => "Saturday",
    7 => "Sunday",
    _ => "Invalid day number"
};

Console.WriteLine(dayName);
```

---

### Exercise 2 — Month Days

Given a month number, print how many days are in that month (ignore leap years for now).

**Expected output for `month = 2`:**
```
February has 28 days.
```

**Solution:**
```csharp
int month = 2;

int days = month switch
{
    1 or 3 or 5 or 7 or 8 or 10 or 12 => 31,  // Months with 31 days
    4 or 6 or 9 or 11                  => 30,  // Months with 30 days
    2                                  => 28,  // February
    _                                  => -1   // Invalid
};

string[] monthNames = { "", "January", "February", "March", "April", "May", "June",
                         "July", "August", "September", "October", "November", "December" };

if (days == -1)
{
    Console.WriteLine("Invalid month.");
}
else
{
    Console.WriteLine($"{monthNames[month]} has {days} days.");
}
```

---

### Exercise 3 — Traffic Light

Given a traffic light colour string, print what a driver should do.
- Red: Stop
- Yellow/Amber: Prepare to stop
- Green: Go

**Solution:**
```csharp
string light = "yellow";

string action = light.ToLower() switch          // ToLower() makes it case-insensitive
{
    "red"          => "Stop!",
    "yellow" or "amber" => "Prepare to stop.",
    "green"        => "Go!",
    _              => "Unknown signal — proceed with caution."
};

Console.WriteLine(action);  // Output: Prepare to stop.
```

---

### Exercise 4 — Calculator

Using a switch on the operator character, perform the correct arithmetic operation.

**Expected output for `a=10, b=3, op='*'`:**
```
10 * 3 = 30
```

**Solution:**
```csharp
double a = 10;
double b = 3;
char op = '*';

double result = op switch
{
    '+' => a + b,
    '-' => a - b,
    '*' => a * b,
    '/' when b != 0 => a / b,                // Guard: cannot divide by zero
    '/' => throw new DivideByZeroException(), // b was zero
    _   => throw new InvalidOperationException($"Unknown operator: {op}")
};

Console.WriteLine($"{a} {op} {b} = {result}");
```

---

### Exercise 5 — Planet Weight

Given a planet name, calculate your weight on that planet. (Weight = earthWeight × gravityFactor)

| Planet  | Gravity Factor |
|---------|---------------|
| Mercury | 0.38          |
| Venus   | 0.91          |
| Earth   | 1.00          |
| Mars    | 0.38          |
| Jupiter | 2.34          |

**Expected output for `planet="Mars", earthWeight=70`:**
```
On Mars you would weigh 26.6 kg.
```

**Solution:**
```csharp
string planet = "Mars";
double earthWeight = 70.0;

double gravityFactor = planet switch
{
    "Mercury" => 0.38,
    "Venus"   => 0.91,
    "Earth"   => 1.00,
    "Mars"    => 0.38,
    "Jupiter" => 2.34,
    _         => throw new ArgumentException($"Unknown planet: {planet}")
};

double weightOnPlanet = earthWeight * gravityFactor;
Console.WriteLine($"On {planet} you would weigh {weightOnPlanet:F1} kg.");
```

---

### Exercise 6 — HTTP Status Message

Map an HTTP status code to its message:
- 200: OK
- 201: Created
- 400: Bad Request
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found
- 500: Internal Server Error

**Solution:**
```csharp
int statusCode = 404;

string message = statusCode switch
{
    200 => "OK",
    201 => "Created",
    400 => "Bad Request",
    401 => "Unauthorized",
    403 => "Forbidden",
    404 => "Not Found",
    500 => "Internal Server Error",
    _   => "Unknown Status Code"
};

Console.WriteLine($"{statusCode}: {message}");  // Output: 404: Not Found
```

---

### Exercise 7 — Drink Size

A coffee shop sells drinks in sizes with different prices:
- Small (S): $3.50
- Medium (M): $4.50
- Large (L): $5.50
- Extra Large (XL): $6.50

**Solution:**
```csharp
string size = "L";

double price = size.ToUpper() switch
{
    "S"  => 3.50,
    "M"  => 4.50,
    "L"  => 5.50,
    "XL" => 6.50,
    _    => -1
};

if (price == -1)
    Console.WriteLine("Invalid size.");
else
    Console.WriteLine($"Size {size} costs ${price:F2}");
```

---

### Exercise 8 — Type Inspector Using Pattern Matching

Given a variable of type `object`, print a description of its type and value.

**Solution:**
```csharp
object[] values = { 42, 3.14, "hello", true, null! };

foreach (object val in values)
{
    string description = val switch
    {
        int i when i > 0    => $"Positive integer: {i}",
        int i               => $"Non-positive integer: {i}",
        double d            => $"Decimal number: {d}",
        string s            => $"String of length {s.Length}: \"{s}\"",
        bool b              => $"Boolean: {b}",
        null                => "Null value",
        _                   => $"Unknown type: {val.GetType().Name}"
    };

    Console.WriteLine(description);
}
```

**Output:**
```
Positive integer: 42
Decimal number: 3.14
String of length 5: "hello"
Boolean: True
Null value
```

---

### Exercise 9 — Grade With Comment

Extend the grade calculator to use a switch expression AND include a comment:

| Grade | Comment          |
|-------|------------------|
| A     | Excellent         |
| B     | Good              |
| C     | Satisfactory      |
| D     | Needs improvement |
| F     | Failed            |

**Solution:**
```csharp
int score = 78;

char grade = score switch
{
    >= 90 => 'A',
    >= 80 => 'B',
    >= 70 => 'C',
    >= 60 => 'D',
    _     => 'F'
};

string comment = grade switch
{
    'A' => "Excellent",
    'B' => "Good",
    'C' => "Satisfactory",
    'D' => "Needs improvement",
    'F' => "Failed",
    _   => "Unknown"
};

Console.WriteLine($"Score: {score} | Grade: {grade} | {comment}");
```

**Output:**
```
Score: 78 | Grade: C | Satisfactory
```

---

### Exercise 10 — Coin Value

Given a coin name ("penny", "nickel", "dime", "quarter"), print its value in cents.

**Solution:**
```csharp
string coin = "dime";

int cents = coin.ToLower() switch
{
    "penny"   => 1,
    "nickel"  => 5,
    "dime"    => 10,
    "quarter" => 25,
    _         => 0
};

if (cents == 0)
    Console.WriteLine($"Unknown coin: {coin}");
else
    Console.WriteLine($"A {coin} is worth {cents} cent(s).");
```

---

## Challenge Section

**Challenge 1:** Write a switch expression that determines the quadrant (I, II, III, or IV) of a point given its `x` and `y` coordinates. Points on axes return "On axis".

Hint: You will need a tuple pattern: `(x, y) switch { (> 0, > 0) => "Quadrant I", ... }`

**Challenge 2:** Build a simple vending machine. Items have a code (A1, A2, B1, B2) and a price. The machine accepts an amount, then dispenses the item and gives change if sufficient, or says "Insufficient funds." Use a switch expression.

**Challenge 3:** Write a type-based switch that handles `Circle`, `Rectangle`, `Triangle`, and `Pentagon` records, calculating the perimeter (not area) of each.

---

## Key Takeaways

- `switch` is cleaner than `if/else` when checking one variable against many specific values.
- Every `case` in a classic switch must end with `break` — C# does not allow accidental fall-through.
- Stack empty cases (`case 1: case 2:`) to share behaviour between multiple values.
- Switch expressions (`variable switch { pattern => result }`) are the modern, concise form.
- `_` is the default arm in switch expressions.
- `or` combines values: `1 or 2 or 3 => "Low"`.
- Pattern matching lets you match by type, add `when` guards, and inspect properties.
- Property patterns check object fields: `{ Age: < 18 } => "Minor"`.
- Switch expressions are great for mapping one value to another without mutation.
