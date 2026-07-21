# Variables and Types
## Phase 1 — File 04 of 07

---

> **What this file covers:**
> What a variable is, all C# primitive types (int, double, float, decimal, bool, char, string, long, byte), when to use each type, type inference with `var`, constants with `const`, string formatting, and nullable types introduction.
>
> **Time to complete:** 2–3 hours
>
> **Prerequisites:** Files 01–03 — you should understand Console.WriteLine and be able to run programs.

---

## Part 1 — What Is a Variable?

### The Labelled Box Analogy

Imagine you have a set of cardboard boxes in a storage room. Each box:
- Has a label on it (the variable name)
- Has exactly one kind of content (the type)
- Holds one specific thing at a time (the value)
- Can be opened and the content replaced (reassignment)

In programming, a **variable** is a named piece of storage in your computer's memory. You give it a name, specify what kind of thing it holds, and then put a value in it.

```
Box label:  age          Box label:  name
Box type:   integer      Box type:   text
Content:    25           Content:    "Alice"

  +---------+              +---------+
  |   age   |              |  name   |
  |---------|              |---------|
  |   25    |              | "Alice" |
  +---------+              +---------+
```

### Why Are Variables Needed?

So far, everything you have displayed was text you literally typed in quotation marks. But programs need to work with data that changes:

- A user types in their name — you need to store it
- Your program calculates a result — you need to remember it for later
- A game tracks a score — the score changes constantly

Variables solve all of these problems.

### Declaring a Variable

In C#, you create (declare) a variable by writing the **type** first, then the **name**, then an optional starting value:

```csharp
int age = 25;
//  ^^^  ^  ^^
//   |   |   |
//   |   |   Starting value (called the initialiser)
//   |   Name of the variable
//   Type: this box holds whole numbers
```

Let us break this down:

1. `int` — the type. This tells C# what kind of data this variable will hold. `int` means "whole number" (no decimals).
2. `age` — the name. You choose this. It can be almost anything, but it must follow naming rules.
3. `=` — the assignment operator. It means "put this value in this variable." It is NOT the same as "equals" in math.
4. `25` — the value you are storing.
5. `;` — end of the statement.

---

## Part 2 — Variable Naming Rules

### What Makes a Valid Name

Variable names in C# must follow these rules:

- Must start with a letter or underscore (`_`)
- Can contain letters, digits, and underscores
- Cannot contain spaces
- Cannot be a reserved keyword (like `int`, `if`, `for`, etc.)
- Are case-sensitive (`age` and `Age` are two different variables)

```csharp
// Valid variable names:
int age = 25;
int totalScore = 100;
string firstName = "Alice";
double _pi = 3.14159;
int score2 = 50;

// Invalid variable names (these will cause compile errors):
int my age = 25;     // Spaces are not allowed
int 2score = 50;     // Cannot start with a digit
int int = 5;         // 'int' is a reserved keyword
```

### Naming Conventions

Beyond the rules, there are conventions (widely agreed-upon style guidelines):

- **Variable names** use `camelCase`: first word lowercase, subsequent words capitalised
  - `firstName`, `totalScore`, `numberOfStudents`
- **Method and class names** use `PascalCase`: every word capitalised
  - `WriteLine`, `Console`, `ReadLine`
- **Constants** use `PascalCase` or `ALL_CAPS`
  - `MaxSize` or `MAX_SIZE`

```csharp
// Good naming (camelCase for variables):
int playerScore = 0;
string userName = "Alice";
double accountBalance = 1500.00;

// Bad naming (compiles but violates conventions):
int PS = 0;          // Too abbreviated, unclear
string un = "Alice"; // What is 'un'?
double AB = 1500.00; // Not descriptive
```

**Names should be self-documenting.** Anyone reading your code should understand what a variable contains from its name alone, without needing comments.

---

## Part 3 — The Types of Data in C#

C# requires you to declare what kind of data each variable holds. This is called being **strongly typed**. Think of it like labelling boxes: a box labelled "books" should only contain books. If you tried to put a hammer in a box labelled "books," you would get a warning.

Here are the fundamental types:

### Integer Types (Whole Numbers — No Decimals)

| Type | Size | Range | When to Use |
|------|------|-------|-------------|
| `byte` | 1 byte | 0 to 255 | Very small positive numbers, data buffers |
| `int` | 4 bytes | -2.1 billion to 2.1 billion | Ages, counts, IDs, loop counters |
| `long` | 8 bytes | Very large whole numbers | File sizes, timestamps, large counts |

```csharp
int age = 25;                     // Age: no decimals needed, fits in int
int numberOfStudents = 1000;      // Counts: always whole numbers
long populationOfEarth = 8000000000L;  // 8 billion: needs long (note the L suffix)
byte percentage = 85;             // 0-100 fits in a byte
```

> **Note:** The `L` suffix on `8000000000L` tells C# this is a `long` literal. Without it, C# would try to fit it into an `int` and fail since it is too large.

### Floating Point Types (Numbers With Decimals)

| Type | Size | Precision | When to Use |
|------|------|-----------|-------------|
| `float` | 4 bytes | ~7 digits | Game physics, graphics (where precision is secondary to speed) |
| `double` | 8 bytes | ~15 digits | Scientific calculations, general decimal math |
| `decimal` | 16 bytes | 28–29 digits | Money, financial calculations (most precise) |

```csharp
double temperature = 98.6;        // Body temperature: double is fine
float rotationAngle = 45.5f;     // Game physics: float (note the 'f' suffix)
decimal price = 19.99m;          // Price: always use decimal for money (note the 'm' suffix)
decimal bankBalance = 10254.63m; // Bank balance: decimal for financial data
```

> **Critical Rule for Money:** Always use `decimal` for money. `double` and `float` cannot represent some decimal fractions exactly due to how they store numbers in binary. For example:
> ```csharp
> double d = 0.1 + 0.2;
> Console.WriteLine(d); // Outputs: 0.30000000000000004 (not exactly 0.3!)
>
> decimal m = 0.1m + 0.2m;
> Console.WriteLine(m); // Outputs: 0.3 (exactly correct)
> ```
> This is why banks use `decimal` — being off by fractions of a cent across millions of transactions adds up.

### Boolean Type (True or False)

| Type | Values | When to Use |
|------|--------|-------------|
| `bool` | `true` or `false` | Flags, conditions, on/off states |

```csharp
bool isLoggedIn = false;      // User is not logged in yet
bool hasCompletedCourse = true; // User has finished the course
bool isAdult = age >= 18;     // Calculated: is age 18 or more? (we cover >= in file 05)
```

**Analogy:** A bool is like a light switch — it is either on (`true`) or off (`false`). Nothing in between.

### Character Type (A Single Character)

| Type | What It Holds | When to Use |
|------|--------------|-------------|
| `char` | Exactly one character | Processing text character by character, grades |

```csharp
char grade = 'A';         // Single character uses SINGLE quotes
char firstLetter = 'H';  // Also single quotes
char dollarSign = '$';   // Any single character
```

> **Important:** Strings use double quotes `"`. Characters use single quotes `'`. They are different types!
> - `"A"` is a string (even though it has one character)
> - `'A'` is a char

### String Type (Text — Zero or More Characters)

| Type | What It Holds | When to Use |
|------|--------------|-------------|
| `string` | Any sequence of characters | Names, messages, any text |

```csharp
string firstName = "Alice";
string lastName = "Smith";
string message = "Hello, welcome to my program!";
string emptyText = "";           // An empty string is valid
string singleChar = "A";         // A string with one character (different from char)
```

---

## Part 4 — Displaying Variables

Once you have a variable, you can display it with `Console.WriteLine`:

```csharp
int age = 25;
string name = "Alice";
double height = 165.5;
bool isStudent = true;

Console.WriteLine(age);       // Output: 25
Console.WriteLine(name);      // Output: Alice
Console.WriteLine(height);    // Output: 165.5
Console.WriteLine(isStudent); // Output: True
```

Notice that when you display a variable, you do NOT put it in quotes. Quotes would make it display literally:

```csharp
int age = 25;
Console.WriteLine(age);     // Output: 25   (the value of the variable)
Console.WriteLine("age");   // Output: age  (the literal text "age")
```

---

## Part 5 — String Formatting

Often you want to display a mix of text and variable values in one line. C# offers three ways:

### Option 1: String Concatenation (the + operator)

You can join strings and values with the `+` operator:

```csharp
string name = "Alice";
int age = 25;

Console.WriteLine("My name is " + name + " and I am " + age + " years old.");
// Output: My name is Alice and I am 25 years old.
```

This works, but gets messy with many variables. The cleaner options are below.

### Option 2: String Interpolation (the $ prefix) — Recommended

Put a `$` before the opening quote, then wrap variable names in `{}`:

```csharp
string name = "Alice";
int age = 25;
double height = 165.5;

Console.WriteLine($"My name is {name} and I am {age} years old.");
// Output: My name is Alice and I am 25 years old.

Console.WriteLine($"{name} is {height} cm tall.");
// Output: Alice is 165.5 cm tall.
```

Inside the `{}`, you can put any valid C# expression:

```csharp
int a = 10;
int b = 5;
Console.WriteLine($"The sum of {a} and {b} is {a + b}.");
// Output: The sum of 10 and 5 is 15.

Console.WriteLine($"Is 10 > 5? {10 > 5}");
// Output: Is 10 > 5? True
```

### Option 3: String.Format

An older but still valid approach:

```csharp
string name = "Alice";
int age = 25;

string message = String.Format("My name is {0} and I am {1} years old.", name, age);
Console.WriteLine(message);
// Output: My name is Alice and I am 25 years old.
```

The `{0}` and `{1}` are placeholders. `{0}` is replaced by the first variable after the comma, `{1}` by the second, etc.

### Formatting Numbers

String interpolation lets you apply formatting to numbers:

```csharp
double price = 1234.5;
double pi = 3.14159265;
int score = 95;

// Currency formatting: C adds the $ symbol and 2 decimal places
Console.WriteLine($"Price: {price:C}");
// Output: Price: $1,234.50

// Fixed decimal places: F2 means 2 decimal places
Console.WriteLine($"Pi to 2 places: {pi:F2}");
// Output: Pi to 2 places: 3.14

// Percentage: P0 means percentage with 0 decimal places
double passRate = 0.95;
Console.WriteLine($"Pass rate: {passRate:P0}");
// Output: Pass rate: 95%
```

---

## Part 6 — Changing a Variable's Value

Variables can be changed (reassigned) after they are created:

```csharp
int score = 0;                    // Start with 0
Console.WriteLine($"Score: {score}");   // Output: Score: 0

score = 10;                       // Change the value to 10
Console.WriteLine($"Score: {score}");   // Output: Score: 10

score = 50;                       // Change it again
Console.WriteLine($"Score: {score}");   // Output: Score: 50
```

When you reassign a variable, the old value is gone. You are replacing the contents of the box.

```csharp
string colour = "red";
Console.WriteLine($"Colour is: {colour}"); // Output: Colour is: red

colour = "blue";                           // Replace the value
Console.WriteLine($"Colour is: {colour}"); // Output: Colour is: blue
```

---

## Part 7 — Type Inference with `var`

Writing the type name every time can be repetitive when it is obvious what type you mean. C# lets you use `var` and the compiler will figure out the type automatically:

```csharp
var age = 25;              // Compiler knows this is int (because 25 is a whole number)
var name = "Alice";        // Compiler knows this is string (because "Alice" is text)
var price = 9.99m;         // Compiler knows this is decimal (because of the 'm' suffix)
var isActive = true;       // Compiler knows this is bool
```

**Important:** `var` does NOT mean "any type." The type is fixed at the moment of declaration — you cannot assign a number to a `var` that was declared with a string:

```csharp
var message = "Hello"; // message is a string
message = 42;          // ERROR: cannot assign int to string variable
```

### When to Use `var`

Use `var` when the type is obvious from the right side of the assignment. Use explicit types when clarity helps:

```csharp
// Good use of var (type is obvious):
var name = "Alice";
var items = new List<string>();
var result = GetUserById(5); // Type is obvious from method name

// Explicit type is clearer here:
decimal price = 9.99m;       // 'decimal' communicates intent (money precision)
int maxRetries = 3;          // 'int' communicates this is a count
```

---

## Part 8 — Constants with `const`

Sometimes you want a variable whose value never changes — like pi, or the maximum score in a game. Use `const`:

```csharp
const double Pi = 3.14159265358979;
const int MaxScore = 100;
const string AppName = "My Calculator";
const decimal SalesTaxRate = 0.08m; // 8% sales tax
```

If you try to change a constant, you get a compile error:

```csharp
const int MaxScore = 100;
MaxScore = 200; // ERROR: Cannot assign to a constant
```

**Why Use Constants?**
1. Prevent accidental changes to important values
2. Make the code self-documenting (MaxScore is clearer than a magic number 100)
3. Change it in one place if it ever needs updating

```csharp
// Without constants — bad:
double circleArea = 3.14159 * radius * radius; // What is 3.14159? A reader must guess.

// With constants — good:
const double Pi = 3.14159265358979;
double circleArea = Pi * radius * radius; // Now it is obvious
```

---

## Part 9 — Complete Example Program

Here is a complete program that uses many different variable types:

```csharp
// --- Personal Profile Program ---
// This program stores and displays a person's information

// Declare and assign all variables
string firstName = "Alice";          // Name: text
string lastName = "Johnson";         // Last name: text
int age = 28;                        // Age: whole number
double heightCm = 168.5;             // Height: needs decimals
decimal monthlySalary = 4500.75m;   // Salary: always decimal for money
bool isEmployed = true;              // Employment status: true/false
char bloodType = 'O';               // Blood type: single character

// Display the profile using string interpolation
Console.WriteLine("=================================");
Console.WriteLine("       PERSONAL PROFILE          ");
Console.WriteLine("=================================");
Console.WriteLine($"Name:         {firstName} {lastName}");
Console.WriteLine($"Age:          {age} years");
Console.WriteLine($"Height:       {heightCm} cm");
Console.WriteLine($"Monthly Pay:  {monthlySalary:C}");     // :C formats as currency
Console.WriteLine($"Employed:     {isEmployed}");
Console.WriteLine($"Blood Type:   {bloodType}");
Console.WriteLine("=================================");

// Now update some values and show the change
Console.WriteLine();
Console.WriteLine("--- One Year Later ---");
Console.WriteLine();

age = age + 1;   // Birthday! Increment age by 1
monthlySalary = monthlySalary + 250m; // Got a raise

Console.WriteLine($"Age:          {age} years");      // Now 29
Console.WriteLine($"Monthly Pay:  {monthlySalary:C}"); // Now $4,750.75
```

Expected output:
```
=================================
       PERSONAL PROFILE          
=================================
Name:         Alice Johnson
Age:          28 years
Height:       168.5 cm
Monthly Pay:  $4,500.75
Employed:     True
Blood Type:   O
=================================

--- One Year Later ---

Age:          29 years
Monthly Pay:  $4,750.75
```

---

## Part 10 — Nullable Types (Introduction)

Sometimes a variable genuinely has no value. For example, in a form, someone might leave their middle name blank. C# has two ways to represent "no value":

For strings and objects, `null` means "this variable has no value at all" (not even an empty string):

```csharp
string middleName = null;  // No middle name provided
Console.WriteLine(middleName); // Outputs nothing (blank line)
```

For value types (int, double, bool, etc.), you normally cannot have null. But you can make them **nullable** with a `?`:

```csharp
int? optionalAge = null;    // This int has no value yet
double? optionalScore = null; // This double has no value yet

// Later, assign a value
optionalAge = 25;

// Check if it has a value before using it
if (optionalAge.HasValue)
{
    Console.WriteLine($"Age: {optionalAge.Value}");
}
```

> **Note:** Nullable types are covered in depth in Phase 3 (File 20). For now, just be aware they exist and that `?` after a type makes it nullable.

---

## Part 11 — What Do You Think Happens?

**Question 1:**
```csharp
int x = 5;
int y = 10;
Console.WriteLine(x + y);
```
What is the output?

> **Answer:** `15` — The `+` with numbers adds them mathematically, giving 15.

---

**Question 2:**
```csharp
string a = "5";
string b = "10";
Console.WriteLine(a + b);
```
What is the output?

> **Answer:** `510` — The `+` with strings **concatenates** (joins) them as text. "5" joined to "10" is "510". This is a common source of confusion for beginners. The `+` operator does different things depending on the types.

---

**Question 3:**
```csharp
var x = 3.14;
Console.WriteLine(x.GetType());
```
What is the output?

> **Answer:** `System.Double` — When you write `3.14` without a suffix, C# defaults to `double`. The `.GetType()` method tells you what type a variable actually is.

---

**Question 4:**
```csharp
int score = 0;
score = 100;
score = 50;
Console.WriteLine(score);
```
What is the output?

> **Answer:** `50` — The variable is reassigned twice. The last assignment wins. The previous values (0, then 100) are gone.

---

## Part 12 — Try It Exercises

### Exercise 1: The Bookshop

Declare variables for a book: title (string), author (string), price (decimal), numberOfPages (int), isInStock (bool). Assign values to them. Display all of them in a formatted receipt.

Expected output format:
```
=== Book Details ===
Title:    The Great Gatsby
Author:   F. Scott Fitzgerald
Price:    $14.99
Pages:    180
In Stock: True
```

**Solution:**
```csharp
string title = "The Great Gatsby";
string author = "F. Scott Fitzgerald";
decimal price = 14.99m;
int numberOfPages = 180;
bool isInStock = true;

Console.WriteLine("=== Book Details ===");
Console.WriteLine($"Title:    {title}");
Console.WriteLine($"Author:   {author}");
Console.WriteLine($"Price:    {price:C}");
Console.WriteLine($"Pages:    {numberOfPages}");
Console.WriteLine($"In Stock: {isInStock}");
```

---

### Exercise 2: Temperature Conversion

Declare a `double` variable `celsius` and set it to `100`. Calculate the Fahrenheit value using the formula: `fahrenheit = celsius * 9 / 5 + 32`. Display both values.

Expected output:
```
100 degrees Celsius = 212 degrees Fahrenheit
```

**Solution:**
```csharp
double celsius = 100;
double fahrenheit = celsius * 9 / 5 + 32;   // Formula for conversion

Console.WriteLine($"{celsius} degrees Celsius = {fahrenheit} degrees Fahrenheit");
```

---

### Exercise 3: Your Age in Days

Declare an `int` variable `ageInYears` and set it to your age. Calculate the approximate age in days (multiply by 365). Display both.

Expected output (using age 25):
```
Age: 25 years
That is approximately 9125 days!
```

**Solution:**
```csharp
int ageInYears = 25;
int ageInDays = ageInYears * 365;  // Approximate (ignores leap years)

Console.WriteLine($"Age: {ageInYears} years");
Console.WriteLine($"That is approximately {ageInDays} days!");
```

---

### Exercise 4: The Constant Pi

Use a `const` to store Pi. Then calculate the area of a circle with radius 5, using the formula: `area = Pi * radius * radius`.

Expected output:
```
Circle with radius 5:
Area = 78.54 square units
```

**Solution:**
```csharp
const double Pi = 3.14159265358979;
double radius = 5;
double area = Pi * radius * radius;

Console.WriteLine($"Circle with radius {radius}:");
Console.WriteLine($"Area = {area:F2} square units");  // F2 = 2 decimal places
```

---

### Exercise 5: Shopping Cart

Store three items in a shopping cart (name and price for each). Calculate the total. Display an itemised receipt with a total.

Expected output:
```
=== Shopping Cart ===
Apple Juice      $2.49
Whole Grain Bread $3.99
Organic Butter   $4.50
--------------------
TOTAL:           $10.98
```

**Solution:**
```csharp
string item1Name = "Apple Juice";
decimal item1Price = 2.49m;

string item2Name = "Whole Grain Bread";
decimal item2Price = 3.99m;

string item3Name = "Organic Butter";
decimal item3Price = 4.50m;

decimal total = item1Price + item2Price + item3Price;

Console.WriteLine("=== Shopping Cart ===");
Console.WriteLine($"{item1Name,-20} {item1Price:C}");  // -20 left-aligns in 20 chars
Console.WriteLine($"{item2Name,-20} {item2Price:C}");
Console.WriteLine($"{item3Name,-20} {item3Price:C}");
Console.WriteLine("--------------------");
Console.WriteLine($"{"TOTAL:",-20} {total:C}");
```

> **Note:** `{item1Name,-20}` pads the text to 20 characters, left-aligned. This is an alignment format specifier — the `-` means left-align, `20` is the width.

---

## Challenge Exercise

**A Bank Account Statement**

Create a program that models a simple bank account statement. 

Declare:
- Account holder's name
- Account number (use a `long` — bank account numbers can be large)
- Opening balance (`decimal`)
- Three transaction amounts (two deposits as positive numbers, one withdrawal as negative)
- Calculate the closing balance

Display a formatted bank statement showing:
- Account holder name and number
- Opening balance
- Each transaction
- Closing balance
- Whether the account is in the positive (bool)

**Solution:**
```csharp
string accountHolder = "Alice Johnson";
long accountNumber = 10293847560L;        // Long for large number
decimal openingBalance = 2500.00m;

decimal transaction1 = 750.00m;           // Deposit: salary
decimal transaction2 = -200.00m;          // Withdrawal: rent
decimal transaction3 = 125.50m;           // Deposit: freelance

decimal closingBalance = openingBalance + transaction1 + transaction2 + transaction3;
bool isPositive = closingBalance > 0;     // Is the account in credit?

// Display the statement
Console.WriteLine("============================================");
Console.WriteLine("              BANK STATEMENT               ");
Console.WriteLine("============================================");
Console.WriteLine($"Account Holder: {accountHolder}");
Console.WriteLine($"Account Number: {accountNumber}");
Console.WriteLine("--------------------------------------------");
Console.WriteLine($"Opening Balance:           {openingBalance,10:C}");
Console.WriteLine($"Transaction 1 (Salary):    {transaction1,10:C}");
Console.WriteLine($"Transaction 2 (Rent):      {transaction2,10:C}");
Console.WriteLine($"Transaction 3 (Freelance): {transaction3,10:C}");
Console.WriteLine("--------------------------------------------");
Console.WriteLine($"Closing Balance:           {closingBalance,10:C}");
Console.WriteLine($"Account in credit:         {isPositive}");
Console.WriteLine("============================================");
```

Expected output:
```
============================================
              BANK STATEMENT               
============================================
Account Holder: Alice Johnson
Account Number: 10293847560
--------------------------------------------
Opening Balance:              $2,500.00
Transaction 1 (Salary):        $750.00
Transaction 2 (Rent):         -$200.00
Transaction 3 (Freelance):     $125.50
--------------------------------------------
Closing Balance:              $3,175.50
Account in credit:         True
============================================
```

---

## Key Takeaways

- A variable is a named box in memory that holds a value of a specific type
- Variable names use `camelCase`, start with a letter, contain no spaces
- `int` holds whole numbers; use for ages, counts, IDs
- `double` holds decimals; use for general-purpose decimal math
- `decimal` holds precise decimals; always use for money
- `bool` holds `true` or `false`; use for on/off states
- `char` holds a single character (single quotes); `string` holds text (double quotes)
- `long` holds very large whole numbers (add `L` suffix to literals)
- `float` holds less precise decimals (add `f` suffix to literals)
- `var` lets the compiler infer the type — useful but the type is still fixed
- `const` declares a value that can never be changed
- String interpolation `$"Hello {name}"` is the cleanest way to mix text and variables
- Format specifiers: `:C` for currency, `:F2` for 2 decimal places, `:P0` for percentage

---

## What Is Next

In the next file (`05_OPERATORS_AND_EXPRESSIONS.md`), you will learn how to perform calculations, make comparisons, and combine conditions. This unlocks the ability to make your programs do real math and begin making decisions.
