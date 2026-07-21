# If / Else — Making Decisions in Code

## What is a Decision?

Every day you make hundreds of decisions without thinking about it:

- **If** it is raining outside, **then** grab your umbrella, **otherwise** wear sunglasses.
- **If** you are hungry, **then** eat something, **otherwise** keep working.
- **If** the traffic light is red, **then** stop, **otherwise** go.

Programs work exactly the same way. Code runs line by line from top to bottom, but sometimes you need it to take a different path depending on a condition. That is what `if` / `else` gives you — the ability to branch.

---

## The Real-World Analogy

Imagine you are a nightclub bouncer with a single rule:

> "If the person is 18 or older, let them in. Otherwise, turn them away."

In plain English that looks like:

```
IF age >= 18
    say "Welcome in!"
ELSE
    say "Sorry, come back in a few years."
```

C# just writes that same idea with specific punctuation.

---

## Basic Syntax

```csharp
if (condition)
{
    // Code that runs when condition is TRUE
}
else
{
    // Code that runs when condition is FALSE
}
```

- The **condition** must be something that is either `true` or `false`.
- The curly braces `{ }` group the lines that belong to each branch.
- The `else` part is optional — you can have an `if` without an `else`.

### Your First Example

```csharp
int age = 20;                          // Store the age in a variable

if (age >= 18)                         // Is age greater than or equal to 18?
{
    Console.WriteLine("Welcome in!");  // This runs when the condition is true
}
else
{
    Console.WriteLine("Sorry, no entry."); // This runs when the condition is false
}
```

**Output:**
```
Welcome in!
```

Change `age` to `15` and the output becomes `Sorry, no entry.`

---

## Comparison Operators

These are the tools you use inside conditions:

| Operator | Meaning              | Example        | Result  |
|----------|----------------------|----------------|---------|
| `==`     | Equal to             | `5 == 5`       | `true`  |
| `!=`     | Not equal to         | `5 != 3`       | `true`  |
| `>`      | Greater than         | `10 > 3`       | `true`  |
| `<`      | Less than            | `2 < 8`        | `true`  |
| `>=`     | Greater or equal     | `5 >= 5`       | `true`  |
| `<=`     | Less or equal        | `4 <= 10`      | `true`  |

---

## The Critical Mistake: `=` vs `==`

This is the number one beginner mistake. Pay close attention.

- `=` is the **assignment** operator. It puts a value into a variable: `age = 20`
- `==` is the **comparison** operator. It asks "are these equal?": `age == 20`

```csharp
int score = 100;

// WRONG — this is trying to assign, not compare
// if (score = 100)  <-- This will not even compile in C#

// CORRECT — this compares score with 100
if (score == 100)
{
    Console.WriteLine("Perfect score!");
}
```

C# actually protects you here — using `=` inside an `if` condition causes a compiler error (unlike some other languages). Still, always be conscious of which one you are using.

---

## else if — Chaining Multiple Conditions

Sometimes there are more than two possibilities. You can chain conditions using `else if`:

```csharp
int score = 75;

if (score >= 90)          // Is score 90 or above?
{
    Console.WriteLine("Grade: A");
}
else if (score >= 80)     // No? Is it 80 or above?
{
    Console.WriteLine("Grade: B");
}
else if (score >= 70)     // No? Is it 70 or above?
{
    Console.WriteLine("Grade: C");
}
else if (score >= 60)     // No? Is it 60 or above?
{
    Console.WriteLine("Grade: D");
}
else                      // None of the above matched
{
    Console.WriteLine("Grade: F");
}
```

**Output:**
```
Grade: C
```

**How C# reads this:** It checks each condition in order, top to bottom. The moment one is `true`, it runs that block and skips all the rest. Only one branch ever runs.

> **What do you think happens if `score = 95`?**
> Answer: It hits the first condition `score >= 90` (true), prints `Grade: A`, and skips everything else.

---

## Nested if — if Inside an if

You can put an `if` statement inside another `if` statement. This is called **nesting**.

```csharp
bool hasTicket = true;
int age = 16;

if (hasTicket)                                  // Do they have a ticket?
{
    if (age >= 18)                              // Are they old enough?
    {
        Console.WriteLine("Enjoy the show!");
    }
    else
    {
        Console.WriteLine("Under 18 — parent must accompany you.");
    }
}
else
{
    Console.WriteLine("No ticket, no entry.");  // Does not matter about age
}
```

**Important:** Do not nest too deeply. Code that is 4 or 5 levels deep becomes very hard to read. There is a better pattern for that (guard clauses — see below).

---

## Combining Conditions: `&&` and `||`

Sometimes a decision depends on more than one thing at the same time.

### `&&` means AND — both conditions must be true

```csharp
bool hasTicket = true;
int age = 20;

if (hasTicket && age >= 18)    // Has ticket AND is 18 or older
{
    Console.WriteLine("Welcome to the show!");
}
```

### `||` means OR — at least one condition must be true

```csharp
bool isStudent = false;
bool isSenior = true;

if (isStudent || isSenior)     // Is student OR is senior citizen
{
    Console.WriteLine("Discount applied!");
}
```

### `!` means NOT — flips true to false and vice versa

```csharp
bool isRaining = false;

if (!isRaining)               // If it is NOT raining
{
    Console.WriteLine("Great day for a walk!");
}
```

### Combining Multiple

```csharp
int temperature = 22;
bool isSunny = true;
bool isWeekend = true;

if (temperature > 20 && isSunny && isWeekend)
{
    Console.WriteLine("Perfect day for the beach!");
}
```

---

## The Ternary Operator `?:`

The ternary operator is a compact shorthand for simple `if/else` that returns a value.

**Syntax:**
```
condition ? value_if_true : value_if_false
```

Think of it as: "Is this true? If yes give me X, if no give me Y."

```csharp
int age = 20;

// Long way using if/else:
string message;
if (age >= 18)
{
    message = "Adult";
}
else
{
    message = "Minor";
}

// Short way using ternary:
string message2 = age >= 18 ? "Adult" : "Minor";

Console.WriteLine(message2); // Output: Adult
```

Another example:

```csharp
int temperature = 15;
string clothing = temperature > 20 ? "T-shirt" : "Jacket";
Console.WriteLine($"Wear a {clothing}"); // Output: Wear a Jacket
```

**Rule:** Only use the ternary when it makes the code *clearer*. If the logic is complex, stick with `if/else`.

---

## Guard Clauses — The Early Return Pattern

Nested `if` statements create what developers call "arrow code" — code that keeps indenting to the right, making it hard to read.

**Arrow code (hard to read):**

```csharp
void ProcessOrder(bool isLoggedIn, bool hasItems, bool hasPayment)
{
    if (isLoggedIn)
    {
        if (hasItems)
        {
            if (hasPayment)
            {
                Console.WriteLine("Order placed successfully!");
            }
            else
            {
                Console.WriteLine("No payment method.");
            }
        }
        else
        {
            Console.WriteLine("Your cart is empty.");
        }
    }
    else
    {
        Console.WriteLine("Please log in first.");
    }
}
```

**Guard clauses (much easier to read):**

```csharp
void ProcessOrder(bool isLoggedIn, bool hasItems, bool hasPayment)
{
    // Check for problems first and return early
    if (!isLoggedIn)
    {
        Console.WriteLine("Please log in first.");
        return;                                    // Exit the method immediately
    }

    if (!hasItems)
    {
        Console.WriteLine("Your cart is empty.");
        return;                                    // Exit the method immediately
    }

    if (!hasPayment)
    {
        Console.WriteLine("No payment method.");
        return;                                    // Exit the method immediately
    }

    // If we reached here, all checks passed
    Console.WriteLine("Order placed successfully!");
}
```

The guard clause pattern says: "Handle the failure cases first and get them out of the way." The happy path (the main thing the method should do) stays at the bottom with no nesting.

---

## Complete Worked Example: Ticket Pricing System

```csharp
// Ticket pricing for a cinema
// Children under 12: $8
// Students (13-17): $10
// Adults (18-64): $15
// Seniors 65+: $10

int age = 45;

double ticketPrice;

if (age < 12)                        // Is the person under 12?
{
    ticketPrice = 8.00;
}
else if (age <= 17)                  // Between 12 and 17?
{
    ticketPrice = 10.00;
}
else if (age <= 64)                  // Between 18 and 64?
{
    ticketPrice = 15.00;
}
else                                 // 65 or older
{
    ticketPrice = 10.00;
}

Console.WriteLine($"Your ticket costs: ${ticketPrice:F2}");
```

**Output:**
```
Your ticket costs: $15.00
```

---

## Try It Exercises

Work through each exercise yourself before looking at the solution.

---

### Exercise 1 — Positive, Negative, or Zero

Write a program that takes a number and prints whether it is positive, negative, or zero.

**Expected output for `number = -5`:**
```
The number is negative.
```

**Solution:**
```csharp
int number = -5;

if (number > 0)
{
    Console.WriteLine("The number is positive.");
}
else if (number < 0)
{
    Console.WriteLine("The number is negative.");
}
else
{
    Console.WriteLine("The number is zero.");
}
```

---

### Exercise 2 — Grade Calculator

Convert a numeric score (0-100) to a letter grade.
- 90-100: A
- 80-89: B
- 70-79: C
- 60-69: D
- Below 60: F

**Expected output for `score = 83`:**
```
Grade: B
```

**Solution:**
```csharp
int score = 83;

if (score >= 90)
{
    Console.WriteLine("Grade: A");
}
else if (score >= 80)
{
    Console.WriteLine("Grade: B");
}
else if (score >= 70)
{
    Console.WriteLine("Grade: C");
}
else if (score >= 60)
{
    Console.WriteLine("Grade: D");
}
else
{
    Console.WriteLine("Grade: F");
}
```

---

### Exercise 3 — BMI Classifier

Given a BMI value, classify it:
- Below 18.5: Underweight
- 18.5 to 24.9: Normal weight
- 25 to 29.9: Overweight
- 30 and above: Obese

**Expected output for `bmi = 22.4`:**
```
BMI Category: Normal weight
```

**Solution:**
```csharp
double bmi = 22.4;

if (bmi < 18.5)
{
    Console.WriteLine("BMI Category: Underweight");
}
else if (bmi < 25.0)
{
    Console.WriteLine("BMI Category: Normal weight");
}
else if (bmi < 30.0)
{
    Console.WriteLine("BMI Category: Overweight");
}
else
{
    Console.WriteLine("BMI Category: Obese");
}
```

---

### Exercise 4 — Leap Year Checker

A year is a leap year if:
- It is divisible by 4, AND
- It is NOT divisible by 100, UNLESS it is also divisible by 400.

**Expected output for `year = 2000`:**
```
2000 is a leap year.
```

**Expected output for `year = 1900`:**
```
1900 is NOT a leap year.
```

**Solution:**
```csharp
int year = 2000;

bool isLeapYear;

if (year % 400 == 0)           // Divisible by 400? Always a leap year
{
    isLeapYear = true;
}
else if (year % 100 == 0)      // Divisible by 100 but not 400? Not a leap year
{
    isLeapYear = false;
}
else if (year % 4 == 0)        // Divisible by 4 but not 100? Leap year
{
    isLeapYear = true;
}
else
{
    isLeapYear = false;         // None of the above, not a leap year
}

if (isLeapYear)
{
    Console.WriteLine($"{year} is a leap year.");
}
else
{
    Console.WriteLine($"{year} is NOT a leap year.");
}
```

---

### Exercise 5 — Season Detector

Given a month number (1-12), print the season:
- December, January, February: Winter
- March, April, May: Spring
- June, July, August: Summer
- September, October, November: Autumn

**Expected output for `month = 7`:**
```
Summer
```

**Solution:**
```csharp
int month = 7;

if (month == 12 || month == 1 || month == 2)    // Dec, Jan, Feb
{
    Console.WriteLine("Winter");
}
else if (month >= 3 && month <= 5)               // Mar, Apr, May
{
    Console.WriteLine("Spring");
}
else if (month >= 6 && month <= 8)               // Jun, Jul, Aug
{
    Console.WriteLine("Summer");
}
else if (month >= 9 && month <= 11)              // Sep, Oct, Nov
{
    Console.WriteLine("Autumn");
}
else
{
    Console.WriteLine("Invalid month number.");   // Less than 1 or more than 12
}
```

---

### Exercise 6 — Cinema Ticket Pricing (With Discount)

A cinema charges:
- Under 5: Free
- 5-12: $6
- 13-17: $9
- 18-64: $12
- 65+: $7
- Extra $2 discount if it is a Tuesday (`bool isTuesday`)

**Expected output for `age = 30, isTuesday = true`:**
```
Ticket price: $10.00
```

**Solution:**
```csharp
int age = 30;
bool isTuesday = true;

double price;

if (age < 5)
{
    price = 0.00;
}
else if (age <= 12)
{
    price = 6.00;
}
else if (age <= 17)
{
    price = 9.00;
}
else if (age <= 64)
{
    price = 12.00;
}
else
{
    price = 7.00;
}

if (isTuesday && price > 0)    // Apply Tuesday discount (but not to free tickets)
{
    price -= 2.00;
}

Console.WriteLine($"Ticket price: ${price:F2}");
```

---

### Exercise 7 — Temperature Advice

Given a temperature in Celsius, give clothing advice:
- Below 0: "Freezing! Heavy coat and gloves."
- 0-9: "Very cold. Wear a coat."
- 10-19: "Cool. A jacket will do."
- 20-29: "Comfortable. Light clothing."
- 30+: "Hot! Stay hydrated."

**Solution:**
```csharp
double temp = 14.5;

if (temp < 0)
{
    Console.WriteLine("Freezing! Heavy coat and gloves.");
}
else if (temp < 10)
{
    Console.WriteLine("Very cold. Wear a coat.");
}
else if (temp < 20)
{
    Console.WriteLine("Cool. A jacket will do.");
}
else if (temp < 30)
{
    Console.WriteLine("Comfortable. Light clothing.");
}
else
{
    Console.WriteLine("Hot! Stay hydrated.");
}
```

---

### Exercise 8 — Login Validator

Check username and password. Both must match exactly.
- Username: `"admin"`
- Password: `"secret123"`

**Expected output for correct credentials:**
```
Login successful. Welcome, admin!
```

**Expected output for wrong password:**
```
Wrong password. Try again.
```

**Solution:**
```csharp
string username = "admin";
string password = "secret123";

string inputUser = "admin";
string inputPass = "wrong";

if (inputUser == username && inputPass == password)  // Both must match
{
    Console.WriteLine($"Login successful. Welcome, {inputUser}!");
}
else if (inputUser != username)                      // Username was wrong
{
    Console.WriteLine("Username not found.");
}
else                                                 // Username was right, password wrong
{
    Console.WriteLine("Wrong password. Try again.");
}
```

---

### Exercise 9 — Number Comparison

Given three numbers, print which one is the largest.

**Expected output for `a=10, b=25, c=18`:**
```
The largest number is 25.
```

**Solution:**
```csharp
int a = 10;
int b = 25;
int c = 18;

if (a >= b && a >= c)          // Is a the largest?
{
    Console.WriteLine($"The largest number is {a}.");
}
else if (b >= a && b >= c)     // Is b the largest?
{
    Console.WriteLine($"The largest number is {b}.");
}
else                           // c must be the largest
{
    Console.WriteLine($"The largest number is {c}.");
}
```

---

### Exercise 10 — Even or Odd

Using the ternary operator, print whether a number is even or odd.

**Expected output for `number = 7`:**
```
7 is odd.
```

**Solution:**
```csharp
int number = 7;

string result = number % 2 == 0 ? "even" : "odd";  // % is the remainder operator
Console.WriteLine($"{number} is {result}.");
```

---

### Exercise 11 — Driving Eligibility

A person can drive if:
- They are 17 or older, AND
- They have a valid licence (`bool hasLicence`)

But if they are under supervision (`bool hasSupervision`), they can drive from age 16.

**Expected output for `age=16, hasLicence=true, hasSupervision=true`:**
```
You may drive with supervision.
```

**Solution:**
```csharp
int age = 16;
bool hasLicence = true;
bool hasSupervision = true;

if (age >= 17 && hasLicence)
{
    Console.WriteLine("You may drive independently.");
}
else if (age >= 16 && hasLicence && hasSupervision)
{
    Console.WriteLine("You may drive with supervision.");
}
else if (!hasLicence)
{
    Console.WriteLine("You need a valid licence to drive.");
}
else
{
    Console.WriteLine("You are not old enough to drive.");
}
```

---

### Exercise 12 — Fizz Buzz

A classic programming challenge:
- If a number is divisible by 3, print "Fizz"
- If divisible by 5, print "Buzz"
- If divisible by both 3 and 5, print "FizzBuzz"
- Otherwise, print the number

**Expected output for `number = 15`:**
```
FizzBuzz
```

**Solution:**
```csharp
int number = 15;

if (number % 3 == 0 && number % 5 == 0)  // Check both FIRST (order matters!)
{
    Console.WriteLine("FizzBuzz");
}
else if (number % 3 == 0)
{
    Console.WriteLine("Fizz");
}
else if (number % 5 == 0)
{
    Console.WriteLine("Buzz");
}
else
{
    Console.WriteLine(number);
}
```

> **Why check both conditions first?** If we checked `% 3` first for 15, we would print "Fizz" and never reach "FizzBuzz".

---

## Challenge Section

These exercises are harder. Try them on your own.

**Challenge 1:** Write a program that determines if a triangle is valid, and if so whether it is equilateral (all sides equal), isosceles (two sides equal), or scalene (no sides equal). A triangle is valid only if the sum of any two sides is greater than the third side.

**Challenge 2:** A bank charges overdraft fees. If the balance goes below $0, charge $35. If it goes below -$100, charge $35 plus an additional $10 for each $100 below -$100 (rounded down). Write the logic.

**Challenge 3:** Write a simplified tax calculator. Income up to $10,000: 0% tax. $10,001-$40,000: 20% on the amount above $10,000. Over $40,000: 20% on $30,000 plus 40% on the amount above $40,000.

---

## Key Takeaways

- `if` / `else if` / `else` lets code take different paths based on conditions.
- Conditions evaluate to either `true` or `false`.
- `=` assigns a value; `==` compares values — never mix them up.
- `&&` (AND) requires both sides to be true; `||` (OR) requires at least one.
- `!` negates a boolean: `!true` is `false`.
- The ternary operator `? :` is a compact `if/else` for simple value choices.
- Guard clauses (early returns) prevent deeply nested code and improve readability.
- Conditions are checked top to bottom; only the first matching branch runs.
- You can nest `if` inside `if`, but keep nesting shallow for readability.
