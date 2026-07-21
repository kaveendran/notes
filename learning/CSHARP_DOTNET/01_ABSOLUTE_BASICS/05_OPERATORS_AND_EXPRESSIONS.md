# Operators and Expressions
## Phase 1 — File 05 of 07

---

> **What this file covers:**
> Arithmetic operators (+, -, *, /, %), integer division trap, modulo uses, increment/decrement (++/--), compound assignment (+=, -=, etc), comparison operators (==, !=, <, >, <=, >=), logical operators (&&, ||, !), short-circuit evaluation, and operator precedence.
>
> **Time to complete:** 2–3 hours
>
> **Prerequisites:** Files 01–04 — you should be comfortable with variables and types.

---

## Part 1 — What Is an Expression?

### The Building Blocks of Computation

An **expression** is any piece of code that produces a value. Here are some examples:

```csharp
5 + 3          // Expression: produces the value 8
age > 18       // Expression: produces true or false
name + " Smith"// Expression: produces a combined string
42             // Expression: produces 42 (a literal value is also an expression)
```

An **operator** is the symbol that tells C# what to do: `+`, `-`, `*`, `/`, `>`, `==`, etc.

**Analogy:** Think of expressions like mathematical sentences. "5 plus 3" is a sentence with two nouns (5 and 3) and a verb (plus). In code, the numbers are **operands** and the action symbol is the **operator**.

---

## Part 2 — Arithmetic Operators

### The Five Basic Math Operations

| Operator | Name | Example | Result |
|----------|------|---------|--------|
| `+` | Addition | `10 + 3` | `13` |
| `-` | Subtraction | `10 - 3` | `7` |
| `*` | Multiplication | `10 * 3` | `30` |
| `/` | Division | `10 / 3` | `3` (see below!) |
| `%` | Modulo (remainder) | `10 % 3` | `1` |

```csharp
int a = 10;
int b = 3;

Console.WriteLine(a + b);   // Output: 13
Console.WriteLine(a - b);   // Output: 7
Console.WriteLine(a * b);   // Output: 30
Console.WriteLine(a / b);   // Output: 3   (NOT 3.333...)
Console.WriteLine(a % b);   // Output: 1
```

---

## Part 3 — The Integer Division Trap

### Division With Whole Numbers Drops the Decimal

This is one of the most common surprises for beginners. When you divide two `int` values in C#, **the result is also an `int`** — the decimal part is completely thrown away (not rounded — truncated).

```csharp
int result = 10 / 3;
Console.WriteLine(result); // Output: 3 (not 3.33!)

int result2 = 7 / 2;
Console.WriteLine(result2); // Output: 3 (not 3.5!)

int result3 = 1 / 2;
Console.WriteLine(result3); // Output: 0 (not 0.5!)
```

**Analogy:** Imagine you have 10 apples and want to share them equally among 3 people. Each person gets 3 apples. There is 1 apple left over. Integer division gives you the number each person gets (3). Modulo gives you the remainder (1).

### How to Get the Real Decimal Answer

To get the decimal result, make at least one of the numbers a `double` or `decimal`:

```csharp
// Integer division (drops decimal):
int intResult = 10 / 3;
Console.WriteLine(intResult); // Output: 3

// Decimal division (keeps decimal):
double doubleResult = 10.0 / 3;      // One number is double
Console.WriteLine(doubleResult);     // Output: 3.3333333333333335

double doubleResult2 = (double)10 / 3; // Cast to double
Console.WriteLine(doubleResult2);    // Output: 3.3333333333333335
```

The `(double)` before a value is called a **cast** — it tells C# to treat that value as a `double` for this operation.

```csharp
int apples = 7;
int people = 2;

// Integer division:
int wholeAppleEach = apples / people;
int leftOver = apples % people;

Console.WriteLine($"Each person gets {wholeAppleEach} whole apples.");
Console.WriteLine($"There is {leftOver} apple left over.");

// For exact result:
double exactEach = (double)apples / people;
Console.WriteLine($"Exact share: {exactEach:F2} apples each.");
```

Output:
```
Each person gets 3 whole apples.
There is 1 apple left over.
Exact share: 3.50 apples each.
```

---

## Part 4 — The Modulo Operator `%`

### What Is the Remainder?

Modulo (`%`) gives you the **remainder** after integer division.

```
10 ÷ 3 = 3 remainder 1    →    10 % 3 = 1
15 ÷ 4 = 3 remainder 3    →    15 % 4 = 3
20 ÷ 5 = 4 remainder 0    →    20 % 5 = 0  (divides evenly)
```

### Real-World Uses of Modulo

**Checking if a number is even or odd:**
```csharp
int number = 14;
int remainder = number % 2;

// If remainder is 0, the number is even. If 1, it is odd.
Console.WriteLine($"{number} is even: {remainder == 0}"); // True (14 is even)

int oddNumber = 7;
Console.WriteLine($"{oddNumber} is odd: {oddNumber % 2 != 0}"); // True
```

**Converting seconds to minutes and seconds:**
```csharp
int totalSeconds = 137;
int minutes = totalSeconds / 60;    // Integer division gives minutes
int seconds = totalSeconds % 60;    // Modulo gives leftover seconds

Console.WriteLine($"{totalSeconds} seconds = {minutes} minutes and {seconds} seconds");
// Output: 137 seconds = 2 minutes and 17 seconds
```

**Cycling through a list (wrapping around):**
```csharp
// Imagine 7 days of the week (0–6). What day is it 10 days from day 3 (Wednesday)?
int today = 3;         // Wednesday
int daysAhead = 10;
int futureDay = (today + daysAhead) % 7;  // Wraps around 0–6
Console.WriteLine($"10 days from Wednesday is day {futureDay}"); // Day 6 (Saturday)
```

---

## Part 5 — Increment and Decrement

### Counting Up and Down by One

In programming, increasing a variable by 1 is extremely common (counting items, moving to next step, etc.). C# has shortcuts:

```csharp
int count = 5;

count++;    // Same as: count = count + 1
Console.WriteLine(count); // Output: 6

count--;    // Same as: count = count - 1
Console.WriteLine(count); // Output: 5
```

### Pre-increment vs Post-increment

There is a subtle but important difference between `++count` (pre-increment) and `count++` (post-increment):

```csharp
int a = 5;
int b = a++;    // POST-increment: b gets the value BEFORE the increment
Console.WriteLine($"a = {a}, b = {b}"); // Output: a = 6, b = 5

int c = 5;
int d = ++c;    // PRE-increment: d gets the value AFTER the increment
Console.WriteLine($"c = {c}, d = {d}"); // Output: c = 6, d = 6
```

**Analogy:** Imagine a ticket number machine. With post-increment, you take the current ticket and THEN the machine advances. With pre-increment, the machine advances THEN you take the new ticket.

> **Note for beginners:** Use `count++` or `count--` on their own line (not inside other expressions) until you are comfortable with the difference. When they are on their own line, the difference does not matter.

---

## Part 6 — Compound Assignment Operators

### Shortcuts for Common Operations

Instead of writing `score = score + 10`, you can write `score += 10`. These are called compound assignment operators:

| Operator | Meaning | Example | Same As |
|----------|---------|---------|---------|
| `+=` | Add and assign | `x += 5` | `x = x + 5` |
| `-=` | Subtract and assign | `x -= 3` | `x = x - 3` |
| `*=` | Multiply and assign | `x *= 2` | `x = x * 2` |
| `/=` | Divide and assign | `x /= 4` | `x = x / 4` |
| `%=` | Modulo and assign | `x %= 3` | `x = x % 3` |

```csharp
int score = 0;

score += 10;    // Player scored 10 points
Console.WriteLine($"After +10: {score}");  // Output: 10

score += 25;    // Player scored 25 more
Console.WriteLine($"After +25: {score}");  // Output: 35

score -= 5;     // Penalty: lose 5 points
Console.WriteLine($"After -5: {score}");   // Output: 30

score *= 2;     // Double your score!
Console.WriteLine($"After *2: {score}");   // Output: 60
```

---

## Part 7 — Comparison Operators

### Making Comparisons That Return True or False

Comparison operators compare two values and always return a `bool` (`true` or `false`):

| Operator | Meaning | Example | Result |
|----------|---------|---------|--------|
| `==` | Equal to | `5 == 5` | `true` |
| `!=` | Not equal to | `5 != 3` | `true` |
| `<` | Less than | `3 < 5` | `true` |
| `>` | Greater than | `5 > 3` | `true` |
| `<=` | Less than or equal | `5 <= 5` | `true` |
| `>=` | Greater than or equal | `6 >= 5` | `true` |

```csharp
int age = 20;

Console.WriteLine(age == 20);    // Output: True  (age equals 20)
Console.WriteLine(age == 18);    // Output: False (age does not equal 18)
Console.WriteLine(age != 18);    // Output: True  (age is not 18)
Console.WriteLine(age > 18);     // Output: True  (20 is greater than 18)
Console.WriteLine(age < 18);     // Output: False (20 is not less than 18)
Console.WriteLine(age >= 20);    // Output: True  (20 is greater than or equal to 20)
Console.WriteLine(age <= 19);    // Output: False (20 is not less than or equal to 19)
```

### The Critical Difference: `=` vs `==`

This is one of the most common beginner errors:

- `=` is the **assignment operator**: "put this value in this variable"
- `==` is the **equality operator**: "are these two values equal?"

```csharp
int x = 5;   // Assignment: x now holds 5
x == 5;      // Comparison: is x equal to 5? (produces true, but we are not using the result)

// Common error:
if (x = 5)   // ERROR in C#: you cannot use assignment in a condition
if (x == 5)  // CORRECT: comparing x to 5
```

> **Memory trick:** The assignment `=` says "becomes" (x becomes 5). The comparison `==` says "equals" (x equals 5?). Read `==` as a question.

---

## Part 8 — Logical Operators

### Combining Conditions

Sometimes one condition is not enough. Logical operators combine multiple comparisons:

| Operator | Name | Meaning | Example |
|----------|------|---------|---------|
| `&&` | AND | Both must be true | `age > 18 && hasID` |
| `\|\|` | OR | At least one must be true | `isAdmin \|\| isOwner` |
| `!` | NOT | Flips true to false | `!isLoggedIn` |

### AND (`&&`) — Both Must Be True

**Analogy:** To get on a roller coaster, you must be BOTH tall enough AND old enough. Both conditions must pass.

```csharp
int age = 20;
bool hasTicket = true;

bool canEnter = age >= 18 && hasTicket;
Console.WriteLine($"Can enter: {canEnter}"); // True (both conditions are true)

int age2 = 16;
bool canEnter2 = age2 >= 18 && hasTicket;
Console.WriteLine($"Can enter: {canEnter2}"); // False (age condition fails)
```

Truth table for AND:

| A | B | A && B |
|---|---|--------|
| true | true | true |
| true | false | false |
| false | true | false |
| false | false | false |

### OR (`||`) — At Least One Must Be True

**Analogy:** To get into a VIP section, you need to be EITHER a celebrity OR a paid VIP member. Only one needs to be true.

```csharp
bool isCelebrity = false;
bool isPaidVip = true;

bool canEnterVip = isCelebrity || isPaidVip;
Console.WriteLine($"Can enter VIP: {canEnterVip}"); // True (one condition is true)

bool canEnterVip2 = false || false;
Console.WriteLine($"Can enter VIP: {canEnterVip2}"); // False (neither is true)
```

Truth table for OR:

| A | B | A \|\| B |
|---|---|---------|
| true | true | true |
| true | false | true |
| false | true | true |
| false | false | false |

### NOT (`!`) — Flips the Result

```csharp
bool isRaining = false;
bool isNotRaining = !isRaining;
Console.WriteLine(isNotRaining); // Output: True

bool isLoggedIn = true;
bool isLoggedOut = !isLoggedIn;
Console.WriteLine(isLoggedOut);  // Output: False
```

### Combining Multiple Logical Operators

```csharp
int age = 22;
bool hasLicense = true;
bool hasCar = false;

// Can drive to work: must be old enough, have a license, AND have a car
bool canDriveToWork = age >= 18 && hasLicense && hasCar;
Console.WriteLine($"Can drive to work: {canDriveToWork}"); // False (no car)

// Can get there: either has a car OR can take a bus (free bus if under 25)
bool canTakeBus = age < 25;
bool canGetToWork = hasCar || canTakeBus;
Console.WriteLine($"Can get to work: {canGetToWork}"); // True (can take bus)
```

---

## Part 9 — Short-Circuit Evaluation

### C# Is Lazy (in a Smart Way)

When C# evaluates `&&` and `||`, it stops as soon as it knows the answer:

**For `&&`:** If the first condition is `false`, the whole expression is `false`. C# does not check the second condition.

**For `||`:** If the first condition is `true`, the whole expression is `true`. C# does not check the second condition.

This is called **short-circuit evaluation**.

```csharp
int x = 0;

// Without short-circuit, dividing by x (which is 0) would crash the program.
// But because x != 0 is false, C# never evaluates 10 / x.
bool result = (x != 0) && (10 / x > 2);
Console.WriteLine(result); // False (safe — second part never runs)
```

This behaviour is useful for safety checks. You check the "is it safe?" condition first, and only if that passes does C# evaluate the potentially dangerous second condition.

---

## Part 10 — Operator Precedence

### Which Operator Goes First?

Just like in math (multiply before add), C# has rules about which operators are evaluated first when multiple operators appear in one expression.

**Common precedence order (highest to lowest):**

```
()          Parentheses (always highest)
++ --       Increment/decrement
!           Logical NOT
* / %       Multiplication, division, modulo
+ -         Addition, subtraction
< > <= >=   Comparison
== !=       Equality
&&          Logical AND
||          Logical OR
=           Assignment (lowest)
```

```csharp
// Without parentheses, * and / happen before + and -:
int result = 2 + 3 * 4;
Console.WriteLine(result); // Output: 14 (3*4=12, then 2+12=14)

// With parentheses, the parenthesised part goes first:
int result2 = (2 + 3) * 4;
Console.WriteLine(result2); // Output: 20 (2+3=5, then 5*4=20)
```

**Practical advice:** When in doubt, use parentheses. They make the intent clear and prevent bugs from subtle precedence issues.

```csharp
// Confusing (relies on precedence knowledge):
bool check = age >= 18 && score > 50 || isAdmin;

// Clear (explicit with parentheses):
bool check2 = (age >= 18 && score > 50) || isAdmin;
```

---

## Part 11 — What Do You Think Happens?

**Question 1:**
```csharp
int a = 10;
int b = 4;
Console.WriteLine(a / b);
Console.WriteLine(a % b);
```
What is the output?

> **Answer:**
> ```
> 2
> 2
> ```
> 10 ÷ 4 = 2 remainder 2. Integer division drops the .5, giving 2. The remainder is also 2.

---

**Question 2:**
```csharp
int x = 5;
x += 3;
x *= 2;
Console.WriteLine(x);
```
What is the output?

> **Answer:** `16`
> 5 + 3 = 8, then 8 * 2 = 16.

---

**Question 3:**
```csharp
bool result = true && false || true;
Console.WriteLine(result);
```
What is the output?

> **Answer:** `True`
> `&&` has higher precedence than `||`, so: `(true && false) || true` = `false || true` = `true`.

---

**Question 4:**
```csharp
int n = 17;
Console.WriteLine(n % 2 == 0);
```
What is the output?

> **Answer:** `False`
> 17 % 2 = 1 (17 is odd). 1 == 0 is false. So the output is `False`.

---

**Question 5:**
```csharp
bool a = true;
bool b = !a;
bool c = a || b;
bool d = a && b;
Console.WriteLine(c);
Console.WriteLine(d);
```
What is the output?

> **Answer:**
> ```
> True
> False
> ```
> a = true, b = !true = false. `true || false` = true. `true && false` = false.

---

## Part 12 — Complete Example: A Grade Calculator

```csharp
// --- Grade Calculator ---
// Calculates a student's grade from test scores

// Student data
string studentName = "Bob";
int test1 = 78;
int test2 = 85;
int test3 = 92;
int numberOfTests = 3;

// Calculate the average (use double to get decimal result)
double average = (double)(test1 + test2 + test3) / numberOfTests;

// Calculate what percentage of tests they passed (score >= 60 to pass)
bool test1Passed = test1 >= 60;
bool test2Passed = test2 >= 60;
bool test3Passed = test3 >= 60;
bool allPassed = test1Passed && test2Passed && test3Passed;

// Display results
Console.WriteLine($"=== Grade Report: {studentName} ===");
Console.WriteLine($"Test 1:  {test1}/100  Passed: {test1Passed}");
Console.WriteLine($"Test 2:  {test2}/100  Passed: {test2Passed}");
Console.WriteLine($"Test 3:  {test3}/100  Passed: {test3Passed}");
Console.WriteLine($"Average: {average:F1}/100");
Console.WriteLine($"All tests passed: {allPassed}");

// Determine letter grade
bool isA = average >= 90;
bool isB = average >= 80 && average < 90;
bool isC = average >= 70 && average < 80;
bool isD = average >= 60 && average < 70;

Console.WriteLine();
Console.WriteLine($"Letter grade: {(isA ? "A" : isB ? "B" : isC ? "C" : isD ? "D" : "F")}");
```

> **Note:** The `? :` at the end is a "ternary operator" — a compact form of if/else. We cover it in Phase 2 when we learn about conditions. For now, just read it as: "if isA then A, else if isB then B, etc."

---

## Part 13 — Try It Exercises

### Exercise 1: Even or Odd Checker

Declare an `int` variable called `number`. Use modulo to determine and display whether it is even or odd.

Expected output (for 17):
```
17 is odd: True
17 is even: False
```

**Solution:**
```csharp
int number = 17;
bool isOdd = number % 2 != 0;   // Odd if remainder is not 0
bool isEven = number % 2 == 0;  // Even if remainder is 0

Console.WriteLine($"{number} is odd: {isOdd}");
Console.WriteLine($"{number} is even: {isEven}");
```

---

### Exercise 2: Time Converter

Declare `int totalMinutes = 137`. Calculate hours and remaining minutes using `/` and `%`. Display the result.

Expected output:
```
137 minutes = 2 hours and 17 minutes
```

**Solution:**
```csharp
int totalMinutes = 137;
int hours = totalMinutes / 60;       // Integer division gives hours
int minutes = totalMinutes % 60;     // Modulo gives remaining minutes

Console.WriteLine($"{totalMinutes} minutes = {hours} hours and {minutes} minutes");
```

---

### Exercise 3: Compound Assignment Chain

Start with `int balance = 1000`. Apply these in order using compound operators:
1. Add 500 (deposit)
2. Subtract 200 (withdrawal)
3. Multiply by 1 (this should be: add 5% interest, so `balance += balance * 0.05`... but since balance is int, use: `balance = (int)(balance * 1.05)`)
4. Display after each operation

**Solution:**
```csharp
int balance = 1000;
Console.WriteLine($"Starting balance: {balance}");

balance += 500;
Console.WriteLine($"After deposit: {balance}");

balance -= 200;
Console.WriteLine($"After withdrawal: {balance}");

balance = (int)(balance * 1.05); // 5% interest, cast back to int
Console.WriteLine($"After 5% interest: {balance}");
```

---

### Exercise 4: Voting Eligibility

A person can vote if they are 18 or older AND are a citizen. Display whether a person can vote.

```csharp
int age = 20;
bool isCitizen = true;

bool canVote = age >= 18 && isCitizen;

Console.WriteLine($"Age: {age}");
Console.WriteLine($"Citizen: {isCitizen}");
Console.WriteLine($"Can vote: {canVote}");
```

Test it with different values (age = 16, isCitizen = true) and (age = 20, isCitizen = false).

---

### Exercise 5: Ticket Price Calculator

A cinema charges:
- Adults (18+): $15.00
- Children (under 12): $8.00
- Seniors (65+): $10.00
- If it is Tuesday, subtract $3.00 from all prices

Declare variables for age and isTuesday. Calculate and display the ticket price.

**Solution:**
```csharp
int age = 25;
bool isTuesday = true;

decimal basePrice;

bool isAdult = age >= 18 && age < 65;
bool isChild = age < 12;
bool isSenior = age >= 65;

// Assign base price based on age
if (isChild)
    basePrice = 8.00m;
else if (isSenior)
    basePrice = 10.00m;
else
    basePrice = 15.00m;

// Apply Tuesday discount
if (isTuesday)
    basePrice -= 3.00m;

Console.WriteLine($"Age: {age}");
Console.WriteLine($"Tuesday: {isTuesday}");
Console.WriteLine($"Ticket price: {basePrice:C}");
```

> **Note:** This uses `if/else` which we cover in depth in Phase 2. Refer back to this exercise after completing File 08.

---

### Exercise 6: Body Mass Index

BMI formula: `bmi = weight (kg) / (height (m) * height (m))`

Declare `double weight = 70` and `double height = 1.75`. Calculate BMI. Display it formatted to 1 decimal place.

Expected output:
```
Weight: 70 kg
Height: 1.75 m
BMI: 22.9
```

**Solution:**
```csharp
double weight = 70;       // kg
double height = 1.75;     // metres

double bmi = weight / (height * height); // BMI formula

Console.WriteLine($"Weight: {weight} kg");
Console.WriteLine($"Height: {height} m");
Console.WriteLine($"BMI: {bmi:F1}");
```

---

## Challenge Exercise

**A Full Salary Calculator**

Declare:
- `decimal hourlyRate = 22.50m`
- `int hoursWorked = 45`
- `decimal taxRate = 0.20m` (20% tax)
- Overtime rule: hours over 40 are paid at 1.5x the hourly rate

Calculate:
1. Regular pay (first 40 hours)
2. Overtime hours (hours over 40)
3. Overtime pay (overtime hours * hourlyRate * 1.5)
4. Gross pay (regular + overtime)
5. Tax amount (gross * taxRate)
6. Net pay (gross - tax)

Display a formatted payslip.

**Solution:**
```csharp
decimal hourlyRate = 22.50m;
int hoursWorked = 45;
decimal taxRate = 0.20m;

// Calculate hours
int regularHours = hoursWorked <= 40 ? hoursWorked : 40;       // Max 40 regular hours
int overtimeHours = hoursWorked > 40 ? hoursWorked - 40 : 0;  // Hours over 40

// Calculate pay
decimal regularPay = regularHours * hourlyRate;
decimal overtimePay = overtimeHours * hourlyRate * 1.5m;
decimal grossPay = regularPay + overtimePay;
decimal taxAmount = grossPay * taxRate;
decimal netPay = grossPay - taxAmount;

// Display payslip
Console.WriteLine("================================");
Console.WriteLine("           PAYSLIP              ");
Console.WriteLine("================================");
Console.WriteLine($"Hours Worked:  {hoursWorked}");
Console.WriteLine($"Hourly Rate:   {hourlyRate:C}");
Console.WriteLine("--------------------------------");
Console.WriteLine($"Regular Hours: {regularHours} @ {hourlyRate:C}");
Console.WriteLine($"Regular Pay:   {regularPay:C}");
Console.WriteLine($"Overtime Hours:{overtimeHours} @ {hourlyRate * 1.5m:C}");
Console.WriteLine($"Overtime Pay:  {overtimePay:C}");
Console.WriteLine("--------------------------------");
Console.WriteLine($"Gross Pay:     {grossPay:C}");
Console.WriteLine($"Tax ({taxRate:P0}):     {taxAmount:C}");
Console.WriteLine("--------------------------------");
Console.WriteLine($"NET PAY:       {netPay:C}");
Console.WriteLine("================================");
```

Expected output:
```
================================
           PAYSLIP              
================================
Hours Worked:  45
Hourly Rate:   $22.50
--------------------------------
Regular Hours: 40 @ $22.50
Regular Pay:   $900.00
Overtime Hours:5 @ $33.75
Overtime Pay:  $168.75
--------------------------------
Gross Pay:     $1,068.75
Tax (20%):     $213.75
--------------------------------
NET PAY:       $855.00
================================
```

---

## Key Takeaways

- Arithmetic operators: `+`, `-`, `*`, `/`, `%` — all work as expected except integer division drops decimals
- Integer division trap: `7 / 2 = 3` not `3.5` — cast to `double` when you need the decimal
- Modulo `%` gives the remainder: used for even/odd checks, time conversion, wrapping
- `++` and `--` increment/decrement by 1; use them on their own line to avoid pre/post confusion
- Compound operators: `+=`, `-=`, `*=`, `/=`, `%=` — shortcuts for updating a variable
- Comparison operators always return `bool`: `==`, `!=`, `<`, `>`, `<=`, `>=`
- `=` is assignment (put value in box); `==` is comparison (are these equal?)
- Logical operators: `&&` (both true), `||` (at least one true), `!` (flips the bool)
- Short-circuit evaluation: `&&` stops at first false; `||` stops at first true
- Operator precedence: `*` and `/` before `+` and `-`; use parentheses when in doubt

---

## What Is Next

In the next file (`06_STRINGS_IN_DEPTH.md`), you will master string manipulation — the most common programming task in real applications. You will learn to search, split, replace, and format text, and you will understand why string handling is more powerful than it first appears.
