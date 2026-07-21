# Parameters and Return Values

## Parameters vs Arguments — The Distinction

People often use these words interchangeably, but they mean different things:

- **Parameter**: The variable listed in the method *definition*. It is a placeholder.
- **Argument**: The actual value passed to the method when *calling* it.

```csharp
//         Parameter ↓
static void Greet(string name)     // 'name' is the PARAMETER
{
    Console.WriteLine($"Hello, {name}!");
}

//          Argument ↓
Greet("Alice");    // "Alice" is the ARGUMENT — the real value
```

Think of it like a form at the doctor's office. The blank labelled "Patient Name" is the **parameter**. When you write "Alice" in that blank, "Alice" is the **argument**.

---

## Multiple Parameters

A method can take any number of parameters, separated by commas:

```csharp
static double CalculateBMI(double weightKg, double heightMetres)
{
    return weightKg / (heightMetres * heightMetres);    // BMI formula: weight / height²
}

double bmi = CalculateBMI(70.0, 1.75);
Console.WriteLine($"BMI: {bmi:F1}");    // Output: BMI: 22.9
```

---

## Value Types vs Reference Types in Parameters

This is one of the most important concepts in C#. The way a parameter is passed depends on whether it is a **value type** or a **reference type**.

### Value Types (Passed by Copy)

`int`, `double`, `bool`, `char`, `struct` — these are value types. When you pass them to a method, C# makes a **copy**. Changes inside the method do not affect the original.

```csharp
static void TryToDouble(int number)
{
    number = number * 2;              // Modifying the COPY
    Console.WriteLine($"Inside method: {number}");
}

int myNumber = 5;
TryToDouble(myNumber);
Console.WriteLine($"Outside method: {myNumber}");   // Still 5 — original unchanged
```

**Output:**
```
Inside method: 10
Outside method: 5
```

> **What do you think happens when `myNumber` is an `int` and we double it inside the method?**
> Answer: The original is unchanged because only a copy was passed. The method doubled its own private copy.

### Reference Types (Passed by Reference to the Object)

`string`, arrays, classes, lists — these are reference types. When you pass them, you pass a reference to the same data in memory. Changes to the object's content are visible outside.

```csharp
static void AddItem(List<string> items, string newItem)
{
    items.Add(newItem);    // Modifying the LIST that 'items' points to
}

var shoppingList = new List<string> { "Milk", "Bread" };
AddItem(shoppingList, "Eggs");
Console.WriteLine(string.Join(", ", shoppingList));    // Output: Milk, Bread, Eggs
```

The list was modified because we passed a reference to the same list object.

**However**, strings are immutable. Even though `string` is a reference type, you cannot change a string's content:

```csharp
static void TryToModify(string text)
{
    text = "modified";    // This creates a NEW string; the original is unchanged
}

string message = "original";
TryToModify(message);
Console.WriteLine(message);    // Still "original"
```

---

## The `ref` Keyword — Passing Value Types by Reference

If you want a method to actually modify a value-type variable in the caller, use `ref`:

```csharp
static void Double(ref int number)       // 'ref' here means: work with the original
{
    number = number * 2;
}

int value = 5;
Double(ref value);                       // 'ref' also required at call site
Console.WriteLine(value);               // Output: 10 — the original was changed!
```

You must write `ref` both in the method definition and at the call site. This makes it obvious to anyone reading the code that the variable will be modified.

---

## The `out` Keyword — Returning Multiple Values

`out` is like `ref`, but the parameter must be assigned inside the method. It is used when a method needs to return more than one value, or when you want to separate a success flag from a result.

```csharp
static bool TryDivide(int a, int b, out double result)
{
    if (b == 0)
    {
        result = 0;              // Must assign out parameter, even on failure
        return false;            // Signal failure
    }

    result = (double)a / b;      // Assign the result
    return true;                 // Signal success
}

// At the call site:
if (TryDivide(10, 2, out double quotient))
{
    Console.WriteLine($"Result: {quotient}");    // Output: Result: 5
}

if (!TryDivide(10, 0, out double failed))
{
    Console.WriteLine("Cannot divide by zero.");
}
```

You have already seen `out` in `int.TryParse(input, out int number)` — that is exactly this pattern!

---

## The `params` Keyword — Variable Number of Arguments

Sometimes you do not know how many arguments a method will receive. `params` lets a method accept any number of arguments of the same type:

```csharp
static int Sum(params int[] numbers)       // 'numbers' receives all the extra arguments
{
    int total = 0;
    foreach (int n in numbers)
    {
        total += n;
    }
    return total;
}

Console.WriteLine(Sum(1, 2, 3));               // Output: 6
Console.WriteLine(Sum(10, 20, 30, 40));        // Output: 100
Console.WriteLine(Sum(5));                     // Output: 5
Console.WriteLine(Sum());                      // Output: 0

int[] myArray = { 1, 2, 3, 4, 5 };
Console.WriteLine(Sum(myArray));               // Can also pass an array
```

`params` must be the **last** parameter in the method signature, and there can only be one.

---

## Optional Parameters — Default Values

You can give parameters a default value, making them optional in the call:

```csharp
static void PrintMessage(string message, int times = 1, string separator = "---")
{
    for (int i = 0; i < times; i++)
    {
        Console.WriteLine(message);
    }
    Console.WriteLine(separator);
}

PrintMessage("Hello");                            // times=1, separator="---" (defaults)
PrintMessage("C# is fun", 3);                    // times=3, separator="---"
PrintMessage("Yo!", 2, "===");                    // All specified
```

**Output:**
```
Hello
---
C# is fun
C# is fun
C# is fun
---
Yo!
Yo!
===
```

**Rules for optional parameters:**
- They must come **after** all required parameters.
- Default values must be compile-time constants (numbers, strings, `null`, `true/false`).

---

## Named Arguments — Calling by Name

When calling a method, you can specify which parameter each argument goes to by name. This improves readability, especially with many optional parameters:

```csharp
static void CreateProfile(string firstName, string lastName,
                          int age = 0, string city = "Unknown", bool isActive = true)
{
    Console.WriteLine($"{firstName} {lastName}, Age: {age}, City: {city}, Active: {isActive}");
}

// Without named arguments (order matters):
CreateProfile("Alice", "Smith", 30, "London", true);

// With named arguments (order does not matter, very clear):
CreateProfile(firstName: "Bob", lastName: "Jones", city: "Paris", age: 25);

// Mix of positional and named (positional must come first):
CreateProfile("Charlie", "Brown", age: 22, isActive: false);
```

Named arguments are especially valuable when calling methods you did not write, where the parameter names carry important meaning.

---

## Returning Multiple Values With Tuples

A method can only have one `return` statement, but that value can be a **tuple** — a lightweight container of multiple values:

```csharp
static (double Min, double Max, double Average) Analyse(int[] numbers)
{
    double min = numbers[0];
    double max = numbers[0];
    double sum = 0;

    foreach (int n in numbers)
    {
        if (n < min) min = n;
        if (n > max) max = n;
        sum += n;
    }

    double average = sum / numbers.Length;

    return (min, max, average);    // Return a tuple with three values
}

int[] data = { 15, 3, 42, 8, 27, 11 };
var result = Analyse(data);

Console.WriteLine($"Min: {result.Min}");        // Access by name
Console.WriteLine($"Max: {result.Max}");
Console.WriteLine($"Average: {result.Average:F1}");
```

**Output:**
```
Min: 3
Max: 42
Average: 17.7
```

You can also **deconstruct** the tuple directly:

```csharp
var (min, max, avg) = Analyse(data);   // Unpack all three values at once
Console.WriteLine($"Min={min}, Max={max}, Avg={avg:F1}");
```

---

## Method Chaining — Using Return Values Directly

You can use the return value of a method directly in another expression:

```csharp
static double Square(double n) => n * n;    // Expression-bodied method (shorthand)
static double Cube(double n) => n * n * n;

// Chain the calls — Square(3) returns 9, then Cube(9) = 729
double result = Cube(Square(3));
Console.WriteLine(result);    // Output: 729

// More realistic: string methods chain naturally
string result2 = "  Hello, World!  ".Trim().ToLower().Replace("hello", "hi");
Console.WriteLine(result2);   // Output: hi, world!
```

---

## Expression-Bodied Methods (Shorthand)

For methods that consist of a single expression, C# offers a concise syntax with `=>`:

```csharp
// Full syntax:
static int Add(int a, int b)
{
    return a + b;
}

// Expression body syntax (identical behaviour):
static int Add(int a, int b) => a + b;

// Works for void too:
static void PrintLine(string text) => Console.WriteLine(text);
```

Expression bodies make simple methods very readable. They do not add new functionality — just reduce boilerplate.

---

## Try It Exercises

---

### Exercise 1 — Swap Two Variables Using ref

Write `Swap(ref int a, ref int b)` that swaps two integers.

**Expected output:**
```
Before: a=5, b=10
After:  a=10, b=5
```

**Solution:**
```csharp
int a = 5, b = 10;
Console.WriteLine($"Before: a={a}, b={b}");

Swap(ref a, ref b);
Console.WriteLine($"After:  a={a}, b={b}");

static void Swap(ref int x, ref int y)
{
    int temp = x;    // Store x temporarily
    x = y;           // x gets y's value
    y = temp;        // y gets x's old value
}
```

---

### Exercise 2 — Safe Square Root With out

Write `TrySqrt(double number, out double result)` that returns false and sets result to 0 if the number is negative.

**Solution:**
```csharp
if (TrySqrt(25.0, out double sqrt1))
    Console.WriteLine($"√25 = {sqrt1}");         // Output: √25 = 5

if (!TrySqrt(-4.0, out double sqrt2))
    Console.WriteLine("Cannot take square root of a negative number.");

static bool TrySqrt(double number, out double result)
{
    if (number < 0)
    {
        result = 0;
        return false;
    }

    result = Math.Sqrt(number);
    return true;
}
```

---

### Exercise 3 — Sum with params

Write `Sum(params double[] values)` and test it with different numbers of arguments.

**Solution:**
```csharp
Console.WriteLine(Sum(1.0, 2.0, 3.0));          // 6
Console.WriteLine(Sum(10.5, 20.5, 30.5, 40.5)); // 102
Console.WriteLine(Sum());                        // 0

static double Sum(params double[] values)
{
    double total = 0;
    foreach (double v in values)
    {
        total += v;
    }
    return total;
}
```

---

### Exercise 4 — Named Arguments for Order Details

Define `PrintOrder(string item, int quantity = 1, double price = 0.0, bool gift = false)` and call it using named arguments.

**Solution:**
```csharp
PrintOrder("Book");
PrintOrder("Laptop", quantity: 2, price: 999.99);
PrintOrder(item: "Chocolates", gift: true, price: 15.00);

static void PrintOrder(string item, int quantity = 1, double price = 0.0, bool gift = false)
{
    Console.Write($"Order: {quantity}x {item} at ${price:F2}");
    if (gift) Console.Write(" (gift wrapped)");
    Console.WriteLine();
}
```

---

### Exercise 5 — MinMax Tuple

Write `GetMinMax(int[] numbers)` that returns a tuple `(int Min, int Max)`.

**Solution:**
```csharp
int[] data = { 45, 12, 78, 3, 56, 29 };
var (min, max) = GetMinMax(data);
Console.WriteLine($"Min: {min}, Max: {max}");    // Output: Min: 3, Max: 78

static (int Min, int Max) GetMinMax(int[] numbers)
{
    int min = numbers[0];
    int max = numbers[0];

    foreach (int n in numbers)
    {
        if (n < min) min = n;
        if (n > max) max = n;
    }

    return (min, max);
}
```

---

### Exercise 6 — Demonstrate ref Does Not Work Without ref

Show the difference between passing an int normally and passing with `ref`.

**Solution:**
```csharp
int x = 10;

IncrementNormal(x);
Console.WriteLine($"After normal call: {x}");       // Still 10

IncrementRef(ref x);
Console.WriteLine($"After ref call: {x}");          // Now 11

static void IncrementNormal(int n)
{
    n++;    // Modifies the copy only
}

static void IncrementRef(ref int n)
{
    n++;    // Modifies the original
}
```

---

### Exercise 7 — Calculate Statistics

Write `Stats(double[] data, out double mean, out double variance)` using out parameters.

**Solution:**
```csharp
double[] values = { 2, 4, 4, 4, 5, 5, 7, 9 };
Stats(values, out double mean, out double variance);
Console.WriteLine($"Mean: {mean:F2}");
Console.WriteLine($"Variance: {variance:F2}");

static void Stats(double[] data, out double mean, out double variance)
{
    double sum = 0;
    foreach (double d in data) sum += d;
    mean = sum / data.Length;

    double sumSquaredDiff = 0;
    foreach (double d in data)
    {
        double diff = d - mean;
        sumSquaredDiff += diff * diff;
    }
    variance = sumSquaredDiff / data.Length;
}
```

---

### Exercise 8 — Optional Greeting

Write `BuildGreeting(string name, string prefix = "Hello", string suffix = "!")` that builds a greeting string.

**Solution:**
```csharp
Console.WriteLine(BuildGreeting("Alice"));
Console.WriteLine(BuildGreeting("Bob", "Hi"));
Console.WriteLine(BuildGreeting("Charlie", "Good morning", " How are you?"));

static string BuildGreeting(string name, string prefix = "Hello", string suffix = "!")
{
    return $"{prefix}, {name}{suffix}";
}
```

**Output:**
```
Hello, Alice!
Hi, Bob!
Good morning, Charlie How are you?
```

---

### Exercise 9 — Flexible Logger With params

Write `Log(string level, params string[] messages)` that prints all messages with their level.

**Solution:**
```csharp
Log("INFO", "Application started");
Log("WARNING", "Memory low", "Swap usage high");
Log("ERROR", "Database connection failed", "Retrying...", "Retry failed");

static void Log(string level, params string[] messages)
{
    foreach (string message in messages)
    {
        Console.WriteLine($"[{level}] {message}");
    }
}
```

---

### Exercise 10 — Decompose Tuple

Write `DivideWithRemainder(int a, int b)` returning a tuple `(int Quotient, int Remainder)`.

**Solution:**
```csharp
var (q, r) = DivideWithRemainder(17, 5);
Console.WriteLine($"17 ÷ 5 = {q} remainder {r}");    // 17 ÷ 5 = 3 remainder 2

static (int Quotient, int Remainder) DivideWithRemainder(int a, int b)
{
    return (a / b, a % b);    // Integer division and remainder
}
```

---

## Challenge Section

**Challenge 1:** Write `Fibonacci(int n, out long result, out int stepCount)` that computes the nth Fibonacci number iteratively, also tracking how many addition operations were performed.

**Challenge 2:** Write a method `FormatCurrency(decimal amount, string currencyCode = "USD", bool includeSymbol = true, int decimalPlaces = 2)` that formats a number as currency. Call it with various named argument combinations.

**Challenge 3:** Write `Clamp(double value, double min, double max)` that returns the value if it is within bounds, or the nearest boundary if not. Then write `Normalize(double[] data)` that uses `Clamp` and scales each element to the 0-1 range.

---

## Key Takeaways

- A **parameter** is the placeholder in the method definition; an **argument** is the actual value passed.
- Value types (`int`, `double`, etc.) are passed by copy — the original is unchanged.
- Reference types (arrays, lists) are passed by reference to the object — modifications are visible outside.
- `ref` passes a value type by reference — changes inside the method affect the original.
- `out` is like `ref` but the parameter must be assigned inside the method; used for multiple return values.
- `params` lets a method accept any number of arguments of the same type as an array.
- Optional parameters have default values and do not need to be specified at the call site.
- Named arguments let you specify which parameter each argument maps to, improving clarity.
- Tuples let a single `return` statement return multiple named values.
- Expression-bodied methods (`=>`) are a shorthand for single-expression methods.
