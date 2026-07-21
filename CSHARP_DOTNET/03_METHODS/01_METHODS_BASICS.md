# Methods — Reusable Blocks of Code

## What Is a Method?

Imagine you love baking chocolate chip cookies. Every time you bake, you follow the exact same recipe:

1. Preheat oven to 180°C
2. Mix flour, butter, sugar, eggs
3. Add chocolate chips
4. Bake for 12 minutes

You do not re-invent the recipe each time. You just say "make chocolate chip cookies." The recipe is a **named, reusable set of instructions**.

In programming, a **method** is exactly that: a named block of code you can call (execute) whenever you need it, from anywhere in your program, as many times as you want.

---

## Why Do We Need Methods? The DRY Principle

**DRY** stands for **Don't Repeat Yourself**. Consider this problem without methods:

```csharp
// Calculate area of first room
double length1 = 5.0;
double width1 = 4.0;
double area1 = length1 * width1;
Console.WriteLine($"Room 1 area: {area1} m²");

// Calculate area of second room (copied and pasted!)
double length2 = 3.0;
double width2 = 6.5;
double area2 = length2 * width2;
Console.WriteLine($"Room 2 area: {area2} m²");

// Calculate area of third room (copied again!)
double length3 = 7.2;
double width3 = 3.8;
double area3 = length3 * width3;
Console.WriteLine($"Room 3 area: {area3} m²");
```

This is three copies of nearly identical code. If you spot a mistake in the logic, you have to fix it in three places. And what about room 4 and room 5?

**With a method:**

```csharp
// Define the method ONCE
double CalculateArea(double length, double width)
{
    return length * width;
}

// Call it as many times as needed
Console.WriteLine($"Room 1 area: {CalculateArea(5.0, 4.0)} m²");
Console.WriteLine($"Room 2 area: {CalculateArea(3.0, 6.5)} m²");
Console.WriteLine($"Room 3 area: {CalculateArea(7.2, 3.8)} m²");
```

Define once. Use many times. Fix in one place. This is the power of methods.

---

## Anatomy of a Method

```csharp
//  [1]     [2]        [3]       [4]
static void SayHello(string name)
{                                          // [5] Opening brace
    Console.WriteLine($"Hello, {name}!");  // [6] Method body
}                                          // [7] Closing brace
```

1. **`static`** — For now, all your methods will be static. This means they belong to the program itself, not to a specific object. You will learn about non-static methods when you study classes.
2. **Return type** — What does the method give back? `void` means "nothing." `int` means it gives back a number.
3. **Method name** — What you call the method. Use PascalCase (e.g., `CalculateArea`, `GetName`).
4. **Parameters** — The inputs the method needs. They go inside the parentheses.
5-7. **Body** — The actual code, enclosed in curly braces.

---

## Naming Conventions

Methods in C# use **PascalCase** — every word starts with a capital letter:

```
PrintMessage
CalculateTotal
GetUserAge
IsValidEmail
ConvertToFahrenheit
```

**Not** `printMessage` (that is camelCase, used for variables) or `print_message` (that is snake_case, not idiomatic in C#).

---

## void Methods — No Return Value

A `void` method does something (a side effect like printing) but does not give anything back:

```csharp
static void PrintDivider()                     // No parameters, returns nothing
{
    Console.WriteLine("---------------------");
}

static void Greet(string name)                 // One parameter, returns nothing
{
    Console.WriteLine($"Welcome, {name}!");
}

// Calling the methods:
PrintDivider();              // Just call it — no value to capture
Greet("Alice");
Greet("Bob");
PrintDivider();
```

**Output:**
```
---------------------
Welcome, Alice!
Welcome, Bob!
---------------------
```

---

## Return Methods — Giving Back a Value

A method can calculate something and hand the result back to the caller using `return`:

```csharp
static double CelsiusToFahrenheit(double celsius)   // Takes a celsius value
{
    double fahrenheit = celsius * 9.0 / 5.0 + 32.0; // Calculate the result
    return fahrenheit;                               // Send it back
}

// The caller receives the returned value
double boiling = CelsiusToFahrenheit(100.0);
Console.WriteLine($"100°C = {boiling}°F");          // Output: 100°C = 212°F

// You can use the return value directly
Console.WriteLine($"Body temperature: {CelsiusToFahrenheit(37.0)}°F");
```

**The `return` statement does two things:**
1. Sends the value back to whoever called the method.
2. Exits the method immediately (nothing after `return` in the same path runs).

---

## Return Type Must Match

Whatever type you declare after `static`, the `return` statement must provide that type:

```csharp
static int Add(int a, int b)        // Declared to return int
{
    return a + b;                   // OK — returning an int
    // return "hello";              // ERROR: Cannot return string from int method
}

static string GetGreeting(string name)   // Declared to return string
{
    return $"Hello, {name}!";            // OK — returning a string
}
```

---

## Multiple return Statements

A method can have more than one `return`, but only one will ever execute. This is common when you have conditions:

```csharp
static string ClassifyNumber(int n)
{
    if (n > 0)
    {
        return "positive";     // Exits here if n > 0
    }
    else if (n < 0)
    {
        return "negative";     // Exits here if n < 0
    }
    else
    {
        return "zero";         // Exits here if n == 0
    }
}

Console.WriteLine(ClassifyNumber(42));    // positive
Console.WriteLine(ClassifyNumber(-8));   // negative
Console.WriteLine(ClassifyNumber(0));    // zero
```

---

## Top-Level Statements vs Class-Based Programs

You may have seen two different styles of C# programs. Here is why:

**Top-level statements (modern, simple — great for beginners):**

```csharp
// No class, no Main method — just write code directly
// Methods can be defined at the bottom

Greet("Alice");

static void Greet(string name)
{
    Console.WriteLine($"Hello, {name}!");
}
```

**Class-based (traditional, what you see in larger programs):**

```csharp
class Program
{
    static void Main(string[] args)     // Entry point: where the program starts
    {
        Greet("Alice");
    }

    static void Greet(string name)
    {
        Console.WriteLine($"Hello, {name}!");
    }
}
```

Both work. Top-level statements (introduced in C# 9) reduce boilerplate for small programs. Class-based is what you will use in real projects. In these exercises, both styles work.

---

## Calling Methods Before They Are Defined

With top-level statements, you can call a method before it is defined in the file:

```csharp
// This works — C# compiles the whole file before running
SayHi();

static void SayHi()
{
    Console.WriteLine("Hi!");
}
```

---

## Complete Example: Temperature Converter

```csharp
// A complete temperature conversion utility

// --- Conversion methods ---

static double CelsiusToFahrenheit(double c)
{
    return c * 9.0 / 5.0 + 32.0;    // Standard formula
}

static double FahrenheitToCelsius(double f)
{
    return (f - 32.0) * 5.0 / 9.0;  // Reverse formula
}

static double CelsiusToKelvin(double c)
{
    return c + 273.15;               // Add 273.15 to Celsius to get Kelvin
}

static void PrintTemperatureReport(double celsius)
{
    Console.WriteLine($"Temperature Report for {celsius}°C:");
    Console.WriteLine($"  Fahrenheit: {CelsiusToFahrenheit(celsius):F2}°F");
    Console.WriteLine($"  Kelvin:     {CelsiusToKelvin(celsius):F2}K");
}

// --- Main program ---
PrintTemperatureReport(0);        // Freezing point of water
Console.WriteLine();
PrintTemperatureReport(100);      // Boiling point of water
Console.WriteLine();
PrintTemperatureReport(37);       // Normal body temperature
```

**Output:**
```
Temperature Report for 0°C:
  Fahrenheit: 32.00°F
  Kelvin:     273.15K

Temperature Report for 100°C:
  Fahrenheit: 212.00°F
  Kelvin:     373.15K

Temperature Report for 37°C:
  Fahrenheit: 98.60°F
  Kelvin:     310.15K
```

---

## Try It Exercises

---

### Exercise 1 — Simple Greeter

Write a method `Greet(string name)` that prints "Hello, [name]! Welcome to C#."

**Expected output for `Greet("Sam")`:**
```
Hello, Sam! Welcome to C#.
```

**Solution:**
```csharp
Greet("Sam");
Greet("Maria");
Greet("John");

static void Greet(string name)
{
    Console.WriteLine($"Hello, {name}! Welcome to C#.");
}
```

---

### Exercise 2 — Rectangle Area

Write `CalculateRectangleArea(double width, double height)` that returns the area.

**Solution:**
```csharp
double area1 = CalculateRectangleArea(5.0, 3.0);
double area2 = CalculateRectangleArea(12.5, 4.2);
Console.WriteLine($"Area 1: {area1}");     // Output: Area 1: 15
Console.WriteLine($"Area 2: {area2}");    // Output: Area 2: 52.5

static double CalculateRectangleArea(double width, double height)
{
    return width * height;
}
```

---

### Exercise 3 — Is Even

Write `IsEven(int number)` that returns a `bool` indicating whether the number is even.

**Solution:**
```csharp
Console.WriteLine(IsEven(4));    // True
Console.WriteLine(IsEven(7));    // False
Console.WriteLine(IsEven(0));    // True

static bool IsEven(int number)
{
    return number % 2 == 0;      // Returns true if remainder is 0
}
```

---

### Exercise 4 — Maximum of Two

Write `Max(int a, int b)` that returns the larger of two numbers.

**Solution:**
```csharp
Console.WriteLine(Max(10, 25));   // 25
Console.WriteLine(Max(99, 7));    // 99
Console.WriteLine(Max(5, 5));     // 5

static int Max(int a, int b)
{
    return a >= b ? a : b;        // Ternary: return a if it's bigger or equal, else b
}
```

---

### Exercise 5 — Print Box

Write `PrintBox(int width, int height)` that prints a box of asterisks.

**Expected output for `PrintBox(5, 3)`:**
```
*****
*   *
*****
```

**Solution:**
```csharp
PrintBox(5, 3);
Console.WriteLine();
PrintBox(8, 4);

static void PrintBox(int width, int height)
{
    for (int row = 0; row < height; row++)
    {
        for (int col = 0; col < width; col++)
        {
            // Top row, bottom row, or first/last column → print *
            if (row == 0 || row == height - 1 || col == 0 || col == width - 1)
                Console.Write("*");
            else
                Console.Write(" ");
        }
        Console.WriteLine();
    }
}
```

---

### Exercise 6 — Power (Without Math.Pow)

Write `Power(double base, int exponent)` that calculates base^exponent using a loop.

**Expected output for `Power(2, 10)`:**
```
1024
```

**Solution:**
```csharp
Console.WriteLine(Power(2, 10));     // 1024
Console.WriteLine(Power(3, 4));      // 81
Console.WriteLine(Power(5, 0));      // 1 (anything to the power 0 is 1)

static double Power(double baseNum, int exponent)
{
    double result = 1.0;             // Start at 1 (multiplicative identity)

    for (int i = 0; i < exponent; i++)
    {
        result *= baseNum;           // Multiply by base, exponent times
    }

    return result;
}
```

---

### Exercise 7 — Is Palindrome

Write `IsPalindrome(string text)` that returns true if the text reads the same forwards and backwards.

**Solution:**
```csharp
Console.WriteLine(IsPalindrome("racecar"));    // True
Console.WriteLine(IsPalindrome("hello"));      // False
Console.WriteLine(IsPalindrome("level"));      // True

static bool IsPalindrome(string text)
{
    string lower = text.ToLower();              // Ignore case
    string reversed = "";

    foreach (char c in lower)
    {
        reversed = c + reversed;               // Build reversed string
    }

    return lower == reversed;                  // Are they the same?
}
```

---

### Exercise 8 — Print Greeting Card

Write `PrintGreetingCard(string name, string occasion)` that prints a formatted greeting.

**Expected output for `PrintGreetingCard("Alice", "Birthday")`:**
```
*****************************
*                           *
*   Happy Birthday, Alice!  *
*                           *
*****************************
```

**Solution:**
```csharp
PrintGreetingCard("Alice", "Birthday");
Console.WriteLine();
PrintGreetingCard("Bob", "New Year");

static void PrintGreetingCard(string name, string occasion)
{
    string message = $"   Happy {occasion}, {name}!  ";
    int width = message.Length + 2;              // +2 for the border asterisks
    string border = new string('*', width);      // Creates a string of '*' repeated

    Console.WriteLine(border);
    Console.WriteLine($"*{new string(' ', width - 2)}*");
    Console.WriteLine($"*{message}*");
    Console.WriteLine($"*{new string(' ', width - 2)}*");
    Console.WriteLine(border);
}
```

---

### Exercise 9 — Count Occurrences in String

Write `CountOccurrences(string text, char target)` that counts how many times `target` appears.

**Expected output for `CountOccurrences("mississippi", 's')`:**
```
's' appears 4 times in "mississippi".
```

**Solution:**
```csharp
int count = CountOccurrences("mississippi", 's');
Console.WriteLine($"'s' appears {count} times in \"mississippi\".");

static int CountOccurrences(string text, char target)
{
    int count = 0;

    foreach (char c in text)
    {
        if (c == target)
        {
            count++;
        }
    }

    return count;
}
```

---

### Exercise 10 — Celsius Range Converter

Write `PrintConversionTable(int start, int end, int step)` that prints a Celsius → Fahrenheit table.

**Expected output for `PrintConversionTable(0, 30, 10)`:**
```
Celsius | Fahrenheit
--------|----------
0°C     | 32.00°F
10°C    | 50.00°F
20°C    | 68.00°F
30°C    | 86.00°F
```

**Solution:**
```csharp
PrintConversionTable(0, 30, 10);

static double CelsiusToFahrenheit(double c) => c * 9.0 / 5.0 + 32.0;  // Expression body method

static void PrintConversionTable(int start, int end, int step)
{
    Console.WriteLine("Celsius | Fahrenheit");
    Console.WriteLine("--------|----------");

    for (int c = start; c <= end; c += step)
    {
        double f = CelsiusToFahrenheit(c);
        Console.WriteLine($"{c}°C     | {f:F2}°F");
    }
}
```

---

## Challenge Section

**Challenge 1:** Write a method `IsPrime(int n)` that returns true if n is a prime number. Then write a method `PrintPrimesUpTo(int limit)` that uses `IsPrime` to print all prime numbers up to the limit.

**Challenge 2:** Write a method `CaesarCipher(string text, int shift)` that encrypts the text by shifting each letter by the given amount (wrapping from z back to a). Only shift letters; leave other characters unchanged.

**Challenge 3:** Write a method `FizzBuzz(int from, int to)` that takes a range and returns a formatted string of FizzBuzz results separated by commas.

---

## Key Takeaways

- A method is a named, reusable block of code that you can call multiple times.
- Methods follow the DRY principle: define logic once, use it everywhere.
- `void` methods perform actions but do not return a value.
- Return methods use `return` to send a value back to the caller.
- The declared return type must match what `return` actually provides.
- `return` also exits the method immediately.
- Method names use PascalCase by convention.
- Parameters are the inputs listed in the method definition; arguments are the actual values passed when calling.
- Methods can be defined in top-level programs (below the main code) or inside classes.
- Methods can call other methods, including themselves (recursion — covered in a later file).
