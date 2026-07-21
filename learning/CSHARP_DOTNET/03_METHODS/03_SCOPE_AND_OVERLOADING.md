# Scope, Overloading, and Recursion

## Variable Scope — Where Does a Variable Live?

**Scope** is the region of code where a variable exists and can be used. Think of it like a room in a house: a variable declared inside a room only exists in that room. It cannot be accessed from the hallway or another room.

---

## Real-World Analogy

Imagine a bank. Each teller has their own **local notepad** where they jot down temporary notes (local variables). Those notes are private — other tellers cannot see them. The bank also has a **shared whiteboard** (fields/global state) visible to everyone.

When the teller's shift ends, their notepad is discarded. The whiteboard stays.

---

## Local Variables

A variable declared inside a method (or any block `{ }`) is a **local variable**. It only exists within that block:

```csharp
static void CalculateDiscount()
{
    double price = 100.0;          // Local to this method
    double discount = 0.20;        // Local to this method
    double finalPrice = price * (1 - discount);

    Console.WriteLine($"Final price: ${finalPrice:F2}");
}

// Console.WriteLine(price);      // ERROR: 'price' does not exist here
```

### Block-Level Scope

Variables declared inside a `{ }` block (like an `if` or `for` loop) are local to that block:

```csharp
for (int i = 0; i < 3; i++)
{
    string message = $"Item {i}";   // 'message' exists only inside this for block
    Console.WriteLine(message);
}

// Console.WriteLine(message);     // ERROR: 'message' is out of scope
// Console.WriteLine(i);           // ERROR: 'i' is also out of scope
```

---

## Fields — Class-Level Variables

Variables declared at the class level (outside any method) are called **fields**. They are accessible to all methods in that class:

```csharp
class BankAccount
{
    // This is a FIELD — visible to all methods in the class
    private double balance = 0.0;

    public void Deposit(double amount)
    {
        balance += amount;          // 'balance' is accessible here
    }

    public void Withdraw(double amount)
    {
        if (amount <= balance)
        {
            balance -= amount;      // 'balance' is accessible here too
        }
    }

    public void PrintBalance()
    {
        Console.WriteLine($"Balance: ${balance:F2}");   // And here
    }
}
```

---

## Why Scope Matters

1. **Safety**: Local variables cannot accidentally be modified by other parts of the program.
2. **Memory**: Local variables are created when the method is called and destroyed when it returns — no waste.
3. **Clarity**: Code is easier to reason about when data cannot be changed from unexpected places.

---

## Method Overloading — Same Name, Different Signature

**Overloading** means defining multiple methods with the same name but different parameter lists. The compiler figures out which one to call based on the arguments you provide.

**Real-world analogy:** The word "cut" means different things in context:
- "Cut the bread" (with a knife)
- "Cut the movie" (in editing)
- "Cut the conversation" (end it)

Same word, different meaning based on context. Overloading is the same idea in code.

```csharp
static int Add(int a, int b)
{
    return a + b;
}

static double Add(double a, double b)
{
    return a + b;
}

static int Add(int a, int b, int c)
{
    return a + b + c;
}

// The compiler picks the right one:
Console.WriteLine(Add(2, 3));            // Calls int version → 5
Console.WriteLine(Add(2.5, 3.7));        // Calls double version → 6.2
Console.WriteLine(Add(1, 2, 3));         // Calls 3-parameter version → 6
```

---

## What Makes a Valid Overload?

The **signature** is the method name plus its parameter types. Each overload must have a **different signature**.

| Valid? | Why?                                        |
|--------|---------------------------------------------|
| `int Add(int a, int b)` and `double Add(int a, int b)` | **INVALID** — return type is not part of the signature |
| `void Print(int n)` and `void Print(string s)` | **VALID** — different parameter types |
| `void Print(int n)` and `void Print(int x)` | **INVALID** — same type, only name differs |
| `void Sort(int[] arr)` and `void Sort(string[] arr)` | **VALID** — different parameter types |

```csharp
// These are valid overloads
static void Print(int number)
{
    Console.WriteLine($"Integer: {number}");
}

static void Print(double number)
{
    Console.WriteLine($"Double: {number}");
}

static void Print(string text)
{
    Console.WriteLine($"String: {text}");
}

static void Print(int number, int times)
{
    for (int i = 0; i < times; i++) Console.WriteLine(number);
}
```

---

## How the Compiler Chooses

The compiler looks at the arguments you pass and finds the best matching overload:

```csharp
Print(42);           // Matches Print(int number)
Print(3.14);         // Matches Print(double number)
Print("hello");      // Matches Print(string text)
Print(7, 3);         // Matches Print(int number, int times)
```

If no exact match exists, C# tries implicit conversions. If there is ambiguity, you get a compiler error.

---

## Recursion — A Method Calling Itself

A **recursive** method is one that calls itself. It sounds impossible, but it is a powerful technique.

**Real-world analogy — Russian Nesting Dolls (Matryoshka):** You have a large doll. Inside is a smaller doll. Inside that is an even smaller doll. Each doll contains the same thing as the outer one, just smaller. At some point, you reach the smallest doll that contains nothing. That is the **base case**.

Every recursive method needs two things:
1. **Base case**: The condition where the recursion stops.
2. **Recursive case**: The method calling itself with a *simpler* problem.

---

## The Call Stack Analogy — A Stack of Plates

When a method calls another method, the current method is paused and pushed onto the **call stack** (like adding a plate to a stack). When the called method finishes, it is removed from the stack and the previous method resumes.

With recursion, the method keeps pushing itself onto the stack until it hits the base case. Then it "unwinds" — each call finishes and hands its result back to the one below it.

---

## Factorial — Classic Recursion Example

The factorial of n (written n!) is: `n × (n-1) × (n-2) × ... × 1`

Mathematically: `5! = 5 × 4! = 5 × 4 × 3! = ...` — it is naturally recursive!

```csharp
static long Factorial(int n)
{
    // BASE CASE: factorial of 0 or 1 is 1
    if (n <= 1)
    {
        return 1;
    }

    // RECURSIVE CASE: n! = n × (n-1)!
    return n * Factorial(n - 1);    // Method calls ITSELF with a smaller problem
}

Console.WriteLine(Factorial(5));    // Output: 120
Console.WriteLine(Factorial(10));   // Output: 3628800
```

**Tracing `Factorial(4)`:**
```
Factorial(4)
  → 4 × Factorial(3)
         → 3 × Factorial(2)
                → 2 × Factorial(1)
                       → returns 1   ← base case
                returns 2 × 1 = 2
         returns 3 × 2 = 6
  returns 4 × 6 = 24
```

---

## Fibonacci — Another Classic

The Fibonacci sequence: `0, 1, 1, 2, 3, 5, 8, 13...`

Each number is the sum of the two before it:

```csharp
static int Fibonacci(int n)
{
    // BASE CASES
    if (n == 0) return 0;
    if (n == 1) return 1;

    // RECURSIVE CASE
    return Fibonacci(n - 1) + Fibonacci(n - 2);
}

for (int i = 0; i <= 10; i++)
{
    Console.Write($"{Fibonacci(i)} ");
}
// Output: 0 1 1 2 3 5 8 13 21 34 55
```

> **Important note:** This recursive Fibonacci is *clean but slow*. `Fibonacci(40)` recalculates the same values billions of times. In real code, you would use a loop (iterative) or **memoisation** (caching). It is still great for learning recursion.

---

## Stack Overflow — When Recursion Goes Wrong

If you forget the base case, or if the base case is never reached, recursion never stops. The call stack keeps growing until it runs out of memory:

```csharp
// DANGER: This will crash with a StackOverflowException
static int CountDown(int n)
{
    Console.WriteLine(n);
    return CountDown(n - 1);    // Never stops — no base case!
}
```

**StackOverflowException** is C#'s way of telling you: "The call stack is full. You have too many nested calls."

---

## Tail Recursion Concept

In some languages, the compiler can optimise a special form of recursion called **tail recursion** — where the recursive call is the very last operation. C# does not automatically optimise tail calls, but it is a useful concept to know.

A method is **tail recursive** if the recursive call is the final action and its return value is directly returned (no more work after it):

```csharp
// NOT tail recursive — multiplication happens AFTER the recursive call returns
static long Factorial(int n)
{
    if (n <= 1) return 1;
    return n * Factorial(n - 1);     // Still need to multiply after call returns
}

// TAIL recursive — the recursive call IS the final return value
static long FactorialTail(int n, long accumulator = 1)
{
    if (n <= 1) return accumulator;
    return FactorialTail(n - 1, n * accumulator);  // Accumulator carries the work
}
```

---

## Recursion vs Iteration

Almost everything that can be done recursively can also be done with a loop. For beginners, loops are usually easier to understand. Recursion shines for problems that are naturally recursive (trees, directories, fractals, certain algorithms).

| Recursion                         | Iteration (loops)                     |
|-----------------------------------|---------------------------------------|
| Elegant for naturally recursive problems | Better performance (no call stack overhead) |
| Can overflow stack on deep recursion | Uses constant memory for the loop variable |
| Closer to mathematical definitions | Usually faster in practice            |
| Harder to debug                   | Easier to step through mentally       |

---

## Try It Exercises

---

### Exercise 1 — Overload Print for Multiple Types

Create three overloads of `Describe` that handle `int`, `double`, and `bool` inputs differently.

**Solution:**
```csharp
Describe(42);
Describe(3.14159);
Describe(true);

static void Describe(int n) =>
    Console.WriteLine($"Integer {n}: {(n % 2 == 0 ? "even" : "odd")}");

static void Describe(double d) =>
    Console.WriteLine($"Double {d}: {(d < 0 ? "negative" : "non-negative")}");

static void Describe(bool b) =>
    Console.WriteLine($"Boolean: {(b ? "true (yes/on)" : "false (no/off)")}");
```

---

### Exercise 2 — Recursive Sum

Write a recursive method `RecursiveSum(int n)` that returns the sum of all integers from 1 to n.

**Expected output for `RecursiveSum(5)`:**
```
15
```

**Solution:**
```csharp
Console.WriteLine(RecursiveSum(5));     // Output: 15 (1+2+3+4+5)
Console.WriteLine(RecursiveSum(10));    // Output: 55

static int RecursiveSum(int n)
{
    if (n <= 0) return 0;               // Base case
    return n + RecursiveSum(n - 1);     // Recursive case
}
```

---

### Exercise 3 — Recursive Power

Write `Power(double base, int exp)` recursively.

**Solution:**
```csharp
Console.WriteLine(Power(2, 8));         // 256
Console.WriteLine(Power(3, 5));         // 243

static double Power(double baseNum, int exp)
{
    if (exp == 0) return 1;             // Base case: anything^0 = 1
    return baseNum * Power(baseNum, exp - 1);   // Recursive case
}
```

---

### Exercise 4 — Scope Demonstration

Show that a variable inside a loop block cannot be accessed outside it.

**Solution:**
```csharp
int total = 0;                          // Declared in outer scope

for (int i = 0; i < 5; i++)
{
    int square = i * i;                 // 'square' is local to the loop body
    total += square;                    // Can access 'total' from outer scope
}

Console.WriteLine($"Sum of squares: {total}");  // OK: total is in scope
// Console.WriteLine(square);           // ERROR: square doesn't exist here
// Console.WriteLine(i);                // ERROR: i doesn't exist here
```

---

### Exercise 5 — Overloaded Area

Create overloads `Area(double radius)` for circles, `Area(double width, double height)` for rectangles, and `Area(double base, double height, bool isTriangle)` for triangles.

**Solution:**
```csharp
Console.WriteLine($"Circle area:    {Area(5.0):F2}");          // 78.54
Console.WriteLine($"Rectangle area: {Area(4.0, 6.0):F2}");     // 24.00
Console.WriteLine($"Triangle area:  {Area(8.0, 5.0, true):F2}"); // 20.00

static double Area(double radius) =>
    Math.PI * radius * radius;

static double Area(double width, double height) =>
    width * height;

static double Area(double baseLen, double height, bool isTriangle) =>
    0.5 * baseLen * height;
```

---

### Exercise 6 — Recursive Fibonacci With Memoisation Hint

Write Fibonacci recursively, but also write it iteratively to show the performance difference.

**Solution:**
```csharp
// Recursive (slow for large n)
Console.WriteLine($"Fibonacci(10) recursive: {FibRecursive(10)}");

// Iterative (fast for any n)
Console.WriteLine($"Fibonacci(10) iterative: {FibIterative(10)}");

static long FibRecursive(int n)
{
    if (n <= 0) return 0;
    if (n == 1) return 1;
    return FibRecursive(n - 1) + FibRecursive(n - 2);
}

static long FibIterative(int n)
{
    if (n <= 0) return 0;
    if (n == 1) return 1;

    long prev = 0;
    long curr = 1;

    for (int i = 2; i <= n; i++)
    {
        long next = prev + curr;    // Calculate next number
        prev = curr;                // Shift: prev becomes what was current
        curr = next;                // Shift: current becomes what was next
    }

    return curr;
}
```

---

### Exercise 7 — Count Digits Recursively

Write `CountDigits(int n)` recursively.

**Solution:**
```csharp
Console.WriteLine(CountDigits(12345));   // 5
Console.WriteLine(CountDigits(7));       // 1
Console.WriteLine(CountDigits(1000000)); // 7

static int CountDigits(int n)
{
    n = Math.Abs(n);                     // Handle negative numbers
    if (n < 10) return 1;               // Base case: single digit
    return 1 + CountDigits(n / 10);     // Recursive: count one digit, then the rest
}
```

---

### Exercise 8 — Is Palindrome Recursively

Write `IsPalindromeRecursive(string s, int left, int right)`.

**Solution:**
```csharp
Console.WriteLine(IsPalindrome("racecar"));   // True
Console.WriteLine(IsPalindrome("hello"));     // False

static bool IsPalindrome(string s) =>
    IsPalindromeRecursive(s.ToLower(), 0, s.Length - 1);

static bool IsPalindromeRecursive(string s, int left, int right)
{
    if (left >= right) return true;                      // Base case: pointers met or crossed
    if (s[left] != s[right]) return false;               // Mismatch found
    return IsPalindromeRecursive(s, left + 1, right - 1); // Check next pair
}
```

---

### Exercise 9 — Overloaded Max

Create overloads of `Max` for 2 ints, 3 ints, and an array.

**Solution:**
```csharp
Console.WriteLine(Max(3, 7));              // 7
Console.WriteLine(Max(3, 7, 5));           // 7
Console.WriteLine(Max(new[] { 3, 7, 5, 9, 1 }));  // 9

static int Max(int a, int b) => a >= b ? a : b;

static int Max(int a, int b, int c) => Max(Max(a, b), c);  // Reuse the 2-param overload!

static int Max(int[] numbers)
{
    int max = numbers[0];
    foreach (int n in numbers)
        if (n > max) max = n;
    return max;
}
```

---

### Exercise 10 — Sum of Digits Recursively

**Expected output for `DigitSum(1234)`:**
```
10
```

**Solution:**
```csharp
Console.WriteLine(DigitSum(1234));    // 1+2+3+4 = 10
Console.WriteLine(DigitSum(9875));    // 9+8+7+5 = 29

static int DigitSum(int n)
{
    n = Math.Abs(n);
    if (n < 10) return n;            // Base case: single digit
    return n % 10 + DigitSum(n / 10); // Last digit + sum of remaining digits
}
```

---

## Challenge Section

**Challenge 1:** Write a recursive method `Flatten(int[][])` that converts a jagged array (array of arrays) into a single flat array.

**Challenge 2:** Write three overloads of `FormatDate` — one taking `(int day, int month, int year)`, one taking a `DateTime`, and one taking a `string` in `"yyyy-MM-dd"` format. All should print the date as "15 April 2025".

**Challenge 3:** Implement the Tower of Hanoi puzzle recursively. The puzzle: move `n` disks from peg A to peg C, using peg B as temporary storage, never placing a larger disk on a smaller one. Print each move.

---

## Key Takeaways

- **Scope**: A variable only exists within the block `{ }` where it was declared. It cannot be used outside that block.
- Local variables are created when a block executes and destroyed when the block ends.
- **Overloading**: Multiple methods can share the same name if their parameter types or counts differ.
- Return type alone is not enough to differentiate overloads — the parameter list must differ.
- The compiler selects the best matching overload based on the arguments at the call site.
- **Recursion**: A method calling itself to solve a smaller version of the same problem.
- Every recursive method needs a **base case** (to stop) and a **recursive case** (to reduce the problem).
- Without a base case, recursion never stops and causes a `StackOverflowException`.
- Recursion uses the call stack — deeply recursive calls can overflow the stack.
- Iterative solutions are usually more efficient; use recursion when it makes the solution dramatically clearer.
