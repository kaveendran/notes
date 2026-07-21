# Reading User Input
## Phase 1 — File 07 of 07

---

> **What this file covers:**
> `Console.ReadLine()`, converting string input to numbers (`int.Parse`, `Convert.ToInt32`, `int.TryParse`), reading doubles, reading booleans, input validation patterns, and building a complete interactive calculator.
>
> **Time to complete:** 2–3 hours
>
> **Prerequisites:** Files 01–06 — variables, types, operators, and strings.

---

## Part 1 — Why User Input Matters

Until now, all the data in your programs has been data you typed directly into the code — a name, a number, a price. But real programs respond to the person using them.

When you open a calculator app and type `23 + 7`, the app does not know those numbers in advance. It waits for you to type them, reads what you typed, processes it, and shows you `30`. That process of waiting and reading is exactly what you will learn in this file.

**Analogy:** Everything you have built so far is like a printed poster — it says the same thing every time, no matter who looks at it. User input turns your program into a conversation — the program asks a question, listens to your answer, and responds based on what you said.

---

## Part 2 — `Console.ReadLine()`

### Reading a Line of Text

`Console.ReadLine()` pauses your program, waits for the user to type something and press Enter, then returns whatever they typed as a `string`.

```csharp
Console.Write("What is your name? "); // Write (not WriteLine) so cursor stays on same line
string name = Console.ReadLine();     // Wait for user input, store it in 'name'
Console.WriteLine($"Hello, {name}!"); // Use what they typed
```

When you run this, the program will:
1. Print `What is your name? ` and wait
2. You type (e.g.) `Alice` and press Enter
3. The program stores `Alice` in the variable `name`
4. The program prints `Hello, Alice!`

> **Note:** `Console.ReadLine()` always returns a `string`, even if the user types a number. To use the input as a number, you must convert it — which is the main topic of this file.

### The Difference Between `Write` and `WriteLine` for Prompts

Use `Console.Write` for prompts (so the cursor stays on the same line as the prompt):

```csharp
// Good: cursor on same line as prompt
Console.Write("Enter your age: ");
string input = Console.ReadLine();
// Looks like: Enter your age: |
//                              ^ cursor here

// Less ideal: cursor on next line
Console.WriteLine("Enter your age:");
string input2 = Console.ReadLine();
// Looks like: Enter your age:
//             |
//             ^ cursor here
```

Both work, but `Write` for prompts looks more professional.

---

## Part 3 — Converting Input to Numbers

### The Problem: Everything is a String

`Console.ReadLine()` always gives you a `string`. But if you ask the user for their age, you need a number — not a piece of text.

```csharp
Console.Write("Enter your age: ");
string ageText = Console.ReadLine();   // User types "25" — but this is the text "25", not the number 25
int age = ageText;                     // ERROR: cannot assign string to int
```

You have to convert the string to a number. C# provides several ways to do this.

---

### Method 1: `int.Parse()`

`int.Parse()` converts a string to an `int`. It works when you are confident the input is valid.

```csharp
Console.Write("Enter your age: ");
string ageText = Console.ReadLine();
int age = int.Parse(ageText);          // Convert string "25" to int 25
Console.WriteLine($"Next year you will be {age + 1}.");
```

**What if the user types something that is not a number?**

```csharp
string badInput = "hello";
int result = int.Parse(badInput); // CRASHES with a FormatException!
```

This is the danger of `int.Parse()`. If the input is not a valid number, it throws an exception and your program crashes. We will handle this properly with `TryParse` shortly.

### Method 2: `Convert.ToInt32()`

`Convert.ToInt32()` is another way to convert. It behaves very similarly to `int.Parse()`:

```csharp
Console.Write("Enter a number: ");
string input = Console.ReadLine();
int number = Convert.ToInt32(input);  // Same as int.Parse for most cases
```

The main difference: `Convert.ToInt32(null)` returns `0` (does not crash on null), while `int.Parse(null)` throws an exception.

For learning purposes, `int.Parse()` and `Convert.ToInt32()` are interchangeable for non-null input. Pick one style and stick to it.

---

### Method 3: `int.TryParse()` — The Safe Version

**This is the method you should use in real programs.** `TryParse` tries to convert the string. If it succeeds, it puts the result in a variable and returns `true`. If it fails (the text is not a valid number), it returns `false` and puts `0` in the variable — no crash.

**Analogy:** `int.Parse()` is like blindly picking up a box and assuming it is heavy enough to carry. If it is too heavy, you drop it (crash). `int.TryParse()` is like checking the weight first — "can I carry this?" If yes, you pick it up; if no, you ask for help.

```csharp
Console.Write("Enter a number: ");
string input = Console.ReadLine();

// TryParse: safe conversion
bool success = int.TryParse(input, out int number);

if (success)
{
    Console.WriteLine($"You entered the number: {number}");
    Console.WriteLine($"Doubled: {number * 2}");
}
else
{
    Console.WriteLine($"'{input}' is not a valid number. Please try again.");
}
```

> **What is `out int number`?** The `out` keyword means TryParse will put the converted number into the variable `number`. We will cover `out` parameters in depth in Phase 2. For now, just write it exactly as shown — `out int variableName`.

**Test cases to try:**
- Type `25` → prints "You entered the number: 25"
- Type `hello` → prints "'hello' is not a valid number"
- Type `3.5` → prints "'3.5' is not a valid number" (TryParse is for integers — no decimals)
- Type (nothing, just Enter) → prints "'' is not a valid number"

---

## Part 4 — Converting to Other Types

### Reading a `double`

```csharp
Console.Write("Enter your height in meters: ");
string input = Console.ReadLine();

if (double.TryParse(input, out double height))
{
    Console.WriteLine($"Your height: {height} m");
    Console.WriteLine($"Your height in cm: {height * 100} cm");
}
else
{
    Console.WriteLine("That does not look like a valid height.");
}
```

> **Important:** Depending on your computer's region settings, decimals might use a period (`.`) or a comma (`,`) as the decimal separator. On a computer set to a European locale, `3,14` is valid but `3.14` might not be. For this curriculum, we will use period as the decimal separator.

### Reading a `decimal` (for money)

```csharp
Console.Write("Enter the price: ");
string input = Console.ReadLine();

if (decimal.TryParse(input, out decimal price))
{
    decimal taxRate = 0.10m;       // 10% tax
    decimal tax = price * taxRate;
    decimal total = price + tax;

    Console.WriteLine($"Price:  {price:C}");
    Console.WriteLine($"Tax:    {tax:C}");
    Console.WriteLine($"Total:  {total:C}");
}
else
{
    Console.WriteLine("Please enter a valid price.");
}
```

### Reading a `bool`

`bool.TryParse()` accepts "True" or "False" (case-insensitive):

```csharp
Console.Write("Do you accept the terms? (True/False): ");
string input = Console.ReadLine();

if (bool.TryParse(input, out bool accepted))
{
    if (accepted)
        Console.WriteLine("Thank you for accepting!");
    else
        Console.WriteLine("You declined. Goodbye.");
}
else
{
    Console.WriteLine("Please type True or False.");
}
```

---

## Part 5 — Input Validation Pattern

### The "Keep Asking Until Valid" Pattern

In real programs, you do not crash when the user enters bad data — you politely ask again. Here is the standard pattern:

```csharp
// Pattern: ask for a number, keep asking if invalid
int number;
bool validInput = false;

while (!validInput)   // Keep looping while the input is not valid
{
    Console.Write("Enter a whole number: ");
    string input = Console.ReadLine();

    if (int.TryParse(input, out number))
    {
        validInput = true;  // Input is valid, exit the loop
    }
    else
    {
        Console.WriteLine($"'{input}' is not a valid whole number. Please try again.");
    }
}

Console.WriteLine($"Great! You entered: {number}");
```

> **Note:** `while` loops are covered in depth in Phase 2 (File 11). For now, know that `while (condition)` repeats the block inside `{}` as long as the condition is true.

A more concise version using a `do-while` loop:

```csharp
int number;
do
{
    Console.Write("Enter a positive number: ");
}
while (!int.TryParse(Console.ReadLine(), out number) || number <= 0);

Console.WriteLine($"You entered: {number}");
```

This loops until `TryParse` succeeds AND the number is positive.

### Validating a Range

```csharp
int age;
bool valid;

do
{
    Console.Write("Enter your age (1-120): ");
    string input = Console.ReadLine();
    valid = int.TryParse(input, out age) && age >= 1 && age <= 120;

    if (!valid)
        Console.WriteLine("Please enter an age between 1 and 120.");
}
while (!valid);

Console.WriteLine($"Your age: {age}");
```

---

## Part 6 — Reading Multiple Inputs

### A Full User Profile

```csharp
// Read multiple pieces of information from the user

Console.WriteLine("=== User Profile Setup ===");
Console.WriteLine();

// Read name
Console.Write("First name: ");
string firstName = Console.ReadLine().Trim();  // Trim in case of accidental spaces

// Read age
int age;
while (true)  // Loop forever until we break out
{
    Console.Write("Age: ");
    if (int.TryParse(Console.ReadLine(), out age) && age > 0 && age < 150)
        break;  // Break exits the loop - we cover this in Phase 2
    Console.WriteLine("Please enter a valid age.");
}

// Read city
Console.Write("City: ");
string city = Console.ReadLine().Trim();

// Display the profile
Console.WriteLine();
Console.WriteLine("=== Profile Saved ===");
Console.WriteLine($"Name: {firstName}");
Console.WriteLine($"Age:  {age}");
Console.WriteLine($"City: {city}");
```

---

## Part 7 — Building a Complete Calculator

This brings together everything from Phase 1: variables, types, operators, strings, and user input.

```csharp
// =============================================
// INTERACTIVE CALCULATOR
// Phase 1 Mini-Project
// =============================================

Console.WriteLine("=============================");
Console.WriteLine("     SIMPLE CALCULATOR       ");
Console.WriteLine("=============================");
Console.WriteLine();

// --- Step 1: Get the first number ---
double num1;
while (true)
{
    Console.Write("Enter the first number: ");
    if (double.TryParse(Console.ReadLine(), out num1))
        break;
    Console.WriteLine("Invalid number. Please try again.");
}

// --- Step 2: Get the operator ---
string op;
while (true)
{
    Console.Write("Enter an operator (+, -, *, /): ");
    op = Console.ReadLine().Trim();

    if (op == "+" || op == "-" || op == "*" || op == "/")
        break;
    Console.WriteLine("Invalid operator. Please enter +, -, *, or /");
}

// --- Step 3: Get the second number ---
double num2;
while (true)
{
    Console.Write("Enter the second number: ");
    if (double.TryParse(Console.ReadLine(), out num2))
        break;
    Console.WriteLine("Invalid number. Please try again.");
}

// --- Step 4: Calculate the result ---
double result;
string errorMessage = "";
bool hasError = false;

if (op == "+")
    result = num1 + num2;
else if (op == "-")
    result = num1 - num2;
else if (op == "*")
    result = num1 * num2;
else if (op == "/" && num2 != 0)
    result = num1 / num2;
else if (op == "/" && num2 == 0)
{
    result = 0;
    errorMessage = "Error: Cannot divide by zero!";
    hasError = true;
}
else
{
    result = 0;
    hasError = true;
}

// --- Step 5: Display the result ---
Console.WriteLine();
Console.WriteLine("=============================");

if (hasError)
{
    Console.WriteLine(errorMessage);
}
else
{
    Console.WriteLine($"{num1} {op} {num2} = {result}");
}

Console.WriteLine("=============================");
```

**Sample interaction:**
```
=============================
     SIMPLE CALCULATOR       
=============================

Enter the first number: 25
Enter an operator (+, -, *, /): *
Enter the second number: 4

=============================
25 * 4 = 100
=============================
```

**Another sample (division by zero):**
```
Enter the first number: 10
Enter an operator (+, -, *, /): /
Enter the second number: 0

=============================
Error: Cannot divide by zero!
=============================
```

---

## Part 8 — A More Polished Calculator

Here is an upgraded version with additional features and better formatting:

```csharp
// =============================================
// UPGRADED CALCULATOR
// Handles more cases, displays more info
// =============================================

const string AppName = "Advanced Calculator v1.0";  // Constant for app name

Console.WriteLine(new string('=', 40));              // Print 40 '=' characters
Console.WriteLine($"  {AppName,-36}");               // Left-aligned in 36 chars
Console.WriteLine(new string('=', 40));
Console.WriteLine();

// Helper: get a valid double from user
static double GetNumber(string prompt)
{
    double value;
    while (true)
    {
        Console.Write(prompt);
        string raw = Console.ReadLine()?.Trim() ?? "";  // Handle null safely
        if (double.TryParse(raw, out value))
            return value;
        Console.WriteLine("  Please enter a valid number.\n");
    }
}

// Helper: get a valid operator
static string GetOperator()
{
    string[] validOps = { "+", "-", "*", "/", "%", "^" };
    while (true)
    {
        Console.Write("Operator (+, -, *, /, %, ^): ");
        string op = Console.ReadLine()?.Trim() ?? "";
        foreach (string valid in validOps)
            if (op == valid) return op;
        Console.WriteLine("  Invalid operator. Try again.\n");
    }
}

// Get input
double a = GetNumber("First number:  ");
string operation = GetOperator();
double b = GetNumber("Second number: ");

// Calculate
double result;
bool isError = false;
string errorMsg = "";

switch (operation)
{
    case "+": result = a + b; break;
    case "-": result = a - b; break;
    case "*": result = a * b; break;
    case "/":
        if (b == 0) { result = 0; isError = true; errorMsg = "Division by zero is undefined."; }
        else result = a / b;
        break;
    case "%":
        if (b == 0) { result = 0; isError = true; errorMsg = "Modulo by zero is undefined."; }
        else result = a % b;
        break;
    case "^": result = Math.Pow(a, b); break;
    default: result = 0; break;
}

// Display
Console.WriteLine();
Console.WriteLine(new string('-', 40));
if (isError)
{
    Console.WriteLine($"  ERROR: {errorMsg}");
}
else
{
    Console.WriteLine($"  {a} {operation} {b} = {result:G}");  // G format removes trailing zeros
    if (operation == "/")
        Console.WriteLine($"  (Integer part: {(int)result}, Remainder: {a % b})");
}
Console.WriteLine(new string('=', 40));
```

> **Note:** This uses `switch` statements (Phase 2) and static local methods. Do not worry if you do not fully understand these yet — focus on the `Console.ReadLine`, `TryParse`, and logic parts. Come back to this program after Phase 2 and it will all make sense.

---

## Part 9 — What Do You Think Happens?

**Question 1:**

If the user types `42abc` and you call `int.TryParse("42abc", out int n)`, what is the result?

> **Answer:** Returns `false` and `n` is set to `0`. TryParse cannot convert partial numbers — the entire input must be a valid number.

---

**Question 2:**

```csharp
Console.Write("Enter a number: ");
string input = Console.ReadLine();
int n = int.Parse(input);
Console.WriteLine(n * 2);
```

User types `hello`. What happens?

> **Answer:** The program crashes with an exception: `System.FormatException: Input string was not in a correct format`. This is why `TryParse` is safer for user input.

---

**Question 3:**

```csharp
Console.Write("Enter your name: ");
string name = Console.ReadLine();
Console.WriteLine(name.Length);
```

User presses Enter without typing anything. What is the output?

> **Answer:** `0` — An empty input gives an empty string `""`. `"".Length` is 0. The program does not crash.

---

**Question 4:**

```csharp
Console.Write("Enter a number: ");
string input = Console.ReadLine();
int.TryParse(input, out int value);
Console.WriteLine(value);
```

User types `fifty`. What is the output?

> **Answer:** `0` — When TryParse fails, it sets the output variable to the default value, which is 0 for int.

---

## Part 10 — Try It Exercises

### Exercise 1: Greeting Program

Write a program that asks for the user's name and age, then displays a personalised greeting.

Expected interaction:
```
What is your name? Alice
How old are you? 25
Nice to meet you, Alice! You were born around 2001.
```

**Solution:**
```csharp
Console.Write("What is your name? ");
string name = Console.ReadLine().Trim();

int age;
while (true)
{
    Console.Write("How old are you? ");
    if (int.TryParse(Console.ReadLine(), out age) && age > 0)
        break;
    Console.WriteLine("Please enter a valid age.");
}

int birthYear = 2026 - age;  // Approximate birth year

Console.WriteLine($"Nice to meet you, {name}! You were born around {birthYear}.");
```

---

### Exercise 2: Temperature Converter

Ask the user whether they want to convert from Celsius to Fahrenheit or vice versa. Ask for the temperature. Display the converted result.

Formula: `F = C × 9/5 + 32`, `C = (F - 32) × 5/9`

Expected interaction:
```
Convert from:
  1. Celsius to Fahrenheit
  2. Fahrenheit to Celsius
Choice (1 or 2): 1
Enter temperature in Celsius: 100
100°C = 212°F
```

**Solution:**
```csharp
Console.WriteLine("Convert from:");
Console.WriteLine("  1. Celsius to Fahrenheit");
Console.WriteLine("  2. Fahrenheit to Celsius");
Console.Write("Choice (1 or 2): ");
string choice = Console.ReadLine().Trim();

double temperature;
while (true)
{
    if (choice == "1")
        Console.Write("Enter temperature in Celsius: ");
    else
        Console.Write("Enter temperature in Fahrenheit: ");

    if (double.TryParse(Console.ReadLine(), out temperature))
        break;
    Console.WriteLine("Please enter a valid temperature.");
}

if (choice == "1")
{
    double fahrenheit = temperature * 9.0 / 5.0 + 32;
    Console.WriteLine($"{temperature}°C = {fahrenheit:F1}°F");
}
else if (choice == "2")
{
    double celsius = (temperature - 32) * 5.0 / 9.0;
    Console.WriteLine($"{temperature}°F = {celsius:F1}°C");
}
else
{
    Console.WriteLine("Invalid choice.");
}
```

---

### Exercise 3: The Number Doubler

Ask the user for a number. Display it, doubled, and tripled.

Expected interaction:
```
Enter a number: 7
7 doubled is 14
7 tripled is 21
```

**Solution:**
```csharp
int number;
while (true)
{
    Console.Write("Enter a number: ");
    if (int.TryParse(Console.ReadLine(), out number))
        break;
    Console.WriteLine("Please enter a valid whole number.");
}

Console.WriteLine($"{number} doubled is {number * 2}");
Console.WriteLine($"{number} tripled is {number * 3}");
```

---

### Exercise 4: Tip Calculator

Ask the user for a bill amount and desired tip percentage. Calculate and display the tip amount and the total.

Expected interaction:
```
Enter bill amount: 45.50
Enter tip percentage (e.g. 15 for 15%): 20
Bill:  $45.50
Tip:   $9.10
Total: $54.60
```

**Solution:**
```csharp
decimal billAmount;
while (true)
{
    Console.Write("Enter bill amount: ");
    if (decimal.TryParse(Console.ReadLine(), out billAmount) && billAmount > 0)
        break;
    Console.WriteLine("Please enter a valid bill amount.");
}

decimal tipPercent;
while (true)
{
    Console.Write("Enter tip percentage (e.g. 15 for 15%): ");
    if (decimal.TryParse(Console.ReadLine(), out tipPercent) && tipPercent >= 0)
        break;
    Console.WriteLine("Please enter a valid tip percentage.");
}

decimal tipAmount = billAmount * (tipPercent / 100m);
decimal total = billAmount + tipAmount;

Console.WriteLine($"Bill:  {billAmount:C}");
Console.WriteLine($"Tip:   {tipAmount:C}");
Console.WriteLine($"Total: {total:C}");
```

---

### Exercise 5: Madlib Story Generator

Ask the user for several words (a noun, an adjective, a verb, a place). Use them to fill in a template story.

**Solution:**
```csharp
Console.WriteLine("=== Madlib Story Generator ===");
Console.WriteLine();

Console.Write("Enter a noun (a thing): ");
string noun = Console.ReadLine().Trim();

Console.Write("Enter an adjective (describes something): ");
string adjective = Console.ReadLine().Trim();

Console.Write("Enter a verb (an action, past tense): ");
string verb = Console.ReadLine().Trim();

Console.Write("Enter a place: ");
string place = Console.ReadLine().Trim();

Console.Write("Enter a number: ");
int number;
int.TryParse(Console.ReadLine(), out number);

Console.WriteLine();
Console.WriteLine("=== Your Story ===");
Console.WriteLine();
Console.WriteLine($"Once upon a time, a {adjective} {noun} {verb} all the way to {place}.");
Console.WriteLine($"It took exactly {number} days, and everyone was amazed.");
Console.WriteLine($"The {noun} was never seen in {place} again.");
```

---

## Challenge Exercise — Phase 1 Mini-Project: Full Calculator

Build a complete calculator that:
1. Shows a welcome header
2. Asks for two numbers with validation (must be valid numbers)
3. Asks for an operation (+, -, *, /)
4. Handles division by zero gracefully
5. Shows the result formatted nicely
6. Asks if the user wants to calculate again (y/n)
7. Repeats until the user says no

**Solution:**

```csharp
// =============================================
// PHASE 1 MINI-PROJECT: CONSOLE CALCULATOR
// =============================================

bool continueCalculating = true;

while (continueCalculating)
{
    // Header
    Console.Clear();  // Clear the screen for each calculation
    Console.WriteLine("╔══════════════════════════════╗");
    Console.WriteLine("║     C# CONSOLE CALCULATOR    ║");
    Console.WriteLine("╚══════════════════════════════╝");
    Console.WriteLine();

    // Get first number
    double firstNumber;
    while (true)
    {
        Console.Write("  Enter first number:  ");
        if (double.TryParse(Console.ReadLine(), out firstNumber))
            break;
        Console.WriteLine("  Please enter a valid number.");
    }

    // Get operator
    string op;
    while (true)
    {
        Console.Write("  Enter operator (+/-/*/÷): ");
        op = Console.ReadLine().Trim();
        if (op == "+" || op == "-" || op == "*" || op == "/" || op == "÷")
            break;
        Console.WriteLine("  Please enter +, -, *, or /");
    }
    if (op == "÷") op = "/";  // Accept ÷ as well as /

    // Get second number
    double secondNumber;
    while (true)
    {
        Console.Write("  Enter second number:  ");
        if (double.TryParse(Console.ReadLine(), out secondNumber))
            break;
        Console.WriteLine("  Please enter a valid number.");
    }

    // Calculate
    Console.WriteLine();
    Console.WriteLine("  ──────────────────────────────");

    if (op == "/" && secondNumber == 0)
    {
        Console.WriteLine("  ERROR: Cannot divide by zero!");
    }
    else
    {
        double result = op switch
        {
            "+" => firstNumber + secondNumber,
            "-" => firstNumber - secondNumber,
            "*" => firstNumber * secondNumber,
            "/" => firstNumber / secondNumber,
            _ => 0
        };

        // Format numbers nicely (remove .0 if whole number)
        string fmtFirst = firstNumber == (int)firstNumber ? $"{(int)firstNumber}" : $"{firstNumber}";
        string fmtSecond = secondNumber == (int)secondNumber ? $"{(int)secondNumber}" : $"{secondNumber}";
        string fmtResult = result == (int)result ? $"{(int)result}" : $"{result:F4}";

        Console.WriteLine($"  {fmtFirst} {op} {fmtSecond} = {fmtResult}");
    }

    Console.WriteLine("  ──────────────────────────────");
    Console.WriteLine();

    // Ask to continue
    Console.Write("  Calculate again? (y/n): ");
    string again = Console.ReadLine().Trim().ToLower();
    continueCalculating = (again == "y" || again == "yes");
    Console.WriteLine();
}

Console.WriteLine("Thank you for using the C# Calculator!");
Console.WriteLine("Press any key to exit...");
Console.ReadKey();
```

---

## Key Takeaways

- `Console.ReadLine()` reads a line of user input as a `string`
- Use `Console.Write()` (not `WriteLine`) for prompts so the cursor stays on the same line
- `Console.ReadLine()` always returns a `string` — convert to int/double/etc. before using as a number
- `int.Parse()` crashes on invalid input; use it only when you are certain input is valid
- `Convert.ToInt32()` is similar to `int.Parse()` but handles null gracefully
- `int.TryParse(input, out int result)` is the safe choice for user input: returns `false` instead of crashing
- `double.TryParse`, `decimal.TryParse`, `bool.TryParse` work the same way
- Always `Trim()` user input to remove accidental whitespace
- Validate input in a loop — keep asking until valid input is provided
- The `out` keyword in `TryParse` puts the converted value into the named variable

---

## Phase 1 Complete!

You have finished Phase 1 of the C# curriculum. Here is what you can now do:

- Explain what programming, C#, and .NET are
- Set up and run C# programs in Visual Studio
- Use `Console.WriteLine` and `Console.Write` to display output
- Declare variables with the correct type
- Perform arithmetic, comparison, and logical operations
- Manipulate strings (search, split, format, join)
- Read user input and convert it to the right type safely
- Build interactive console programs

**Phase 1 Mini-Project:** Build the full console calculator from scratch, without looking at the solution. It should accept two numbers and an operator, handle division by zero, and ask if the user wants to continue.

---

## What Is Next

Phase 2 begins with `08_IF_ELSE.md`. With user input, you now need to make decisions based on what the user types. If/else is how programs make choices — it is the foundation of all program logic.
