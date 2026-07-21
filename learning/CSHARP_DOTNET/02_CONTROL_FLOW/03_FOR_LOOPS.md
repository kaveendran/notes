# For Loops — Repeating Things a Known Number of Times

## What Is a Loop?

Imagine your boss asks you to write your name on 100 sticky notes. You do not write a program with 100 separate `Console.WriteLine` lines. You repeat the same action 100 times.

A **loop** is the programming equivalent of saying:

> "Do this thing repeatedly until a condition is no longer true."

There are several kinds of loops in C#. The `for` loop is the most common when you know **exactly how many times** you want to repeat something.

---

## Real-World Analogy

Think of a **factory assembly line counter**. The supervisor says:

> "Start the counter at 1. Every time a widget passes, count up by 1. Stop when you reach 100."

That is a `for` loop:
- Start at 1 (initializer)
- Check if you have reached 100 yet (condition)
- Count up by 1 each time (iterator)

---

## The for Loop — Anatomy

```csharp
for (initializer; condition; iterator)
{
    // Code that runs on each repetition (called an "iteration")
}
```

Each part has a job:
- **Initializer**: Runs once at the very start. Sets up the loop variable.
- **Condition**: Checked before each iteration. If `false`, the loop stops.
- **Iterator**: Runs after each iteration. Usually increments the counter.

### Your First Loop

```csharp
for (int i = 0; i < 5; i++)   // Start at 0, stop before 5, add 1 each time
{
    Console.WriteLine($"Iteration number: {i}");
}
```

**Output:**
```
Iteration number: 0
Iteration number: 1
Iteration number: 2
Iteration number: 3
Iteration number: 4
```

Let us trace through this step by step:

| Step | `i` | Condition `i < 5` | Action                    |
|------|-----|--------------------|---------------------------|
| 1    | 0   | 0 < 5 = true       | Print "Iteration number: 0" |
| 2    | 1   | 1 < 5 = true       | Print "Iteration number: 1" |
| 3    | 2   | 2 < 5 = true       | Print "Iteration number: 2" |
| 4    | 3   | 3 < 5 = true       | Print "Iteration number: 3" |
| 5    | 4   | 4 < 5 = true       | Print "Iteration number: 4" |
| 6    | 5   | 5 < 5 = false      | Loop ends                 |

> **Notice:** The loop runs 5 times but `i` goes from 0 to 4, not 1 to 5. This is the "zero-based" counting style. It looks odd at first but becomes natural very quickly, especially for arrays.

---

## Counting From 1 to N

If counting from 1 feels more natural for a specific task, use `i = 1` and `i <= n`:

```csharp
int n = 10;

for (int i = 1; i <= n; i++)      // Start at 1, go up to and including n
{
    Console.Write($"{i} ");        // Write without newline
}
Console.WriteLine();               // New line at the end
```

**Output:**
```
1 2 3 4 5 6 7 8 9 10
```

---

## Counting Down

Change `i++` to `i--` and flip the condition:

```csharp
for (int i = 10; i >= 1; i--)    // Start at 10, stop when below 1, subtract 1
{
    Console.Write($"{i} ");
}
Console.WriteLine("Blast off!");
```

**Output:**
```
10 9 8 7 6 5 4 3 2 1 Blast off!
```

---

## Stepping By More Than 1

You are not limited to adding 1 each time. Change `i++` to add any amount:

```csharp
// Count by 2 (even numbers)
for (int i = 0; i <= 20; i += 2)  // i += 2 means i = i + 2
{
    Console.Write($"{i} ");
}
```

**Output:**
```
0 2 4 6 8 10 12 14 16 18 20
```

```csharp
// Count by 5
for (int i = 5; i <= 50; i += 5)
{
    Console.Write($"{i} ");
}
```

**Output:**
```
5 10 15 20 25 30 35 40 45 50
```

---

## Loop Variable Scope

The variable `i` declared inside the `for` loop only exists *inside* that loop. This is called **scope**.

```csharp
for (int i = 0; i < 3; i++)
{
    Console.WriteLine(i);   // i is accessible here
}

// Console.WriteLine(i);   // ERROR: 'i' does not exist outside the loop
```

If you need the final value of `i` after the loop, declare it before:

```csharp
int i;                        // Declared outside the loop

for (i = 0; i < 3; i++)
{
    Console.WriteLine(i);
}

Console.WriteLine($"Loop ended at i = {i}");  // Now accessible: prints 3
```

---

## break — Stopping a Loop Early

`break` immediately exits the loop, no matter what the condition says.

```csharp
// Find the first number divisible by 7 between 1 and 100
for (int i = 1; i <= 100; i++)
{
    if (i % 7 == 0)               // Is i divisible by 7?
    {
        Console.WriteLine($"First number divisible by 7: {i}");
        break;                    // Stop the loop immediately
    }
}
```

**Output:**
```
First number divisible by 7: 7
```

Without `break`, the loop would continue to 100. `break` is like pulling the emergency stop cord.

---

## continue — Skipping an Iteration

`continue` skips the rest of the current iteration and jumps straight to the next one.

```csharp
// Print numbers 1 to 10, but skip multiples of 3
for (int i = 1; i <= 10; i++)
{
    if (i % 3 == 0)           // If divisible by 3...
    {
        continue;             // Skip this iteration, go to next i
    }
    Console.Write($"{i} ");   // Only reaches here if i is NOT divisible by 3
}
```

**Output:**
```
1 2 4 5 7 8 10
```

> **What do you think happens when `i = 6`?**
> Answer: `6 % 3 == 0` is true, so `continue` runs. The `Console.Write` is skipped, and the loop moves to `i = 7`.

---

## Nested Loops — A Loop Inside a Loop

You can put a loop inside another loop. The inner loop completes all its iterations for each single iteration of the outer loop.

The best way to visualise this is a **multiplication table**:

```csharp
// Print a 5x5 multiplication table
for (int row = 1; row <= 5; row++)           // Outer loop: rows
{
    for (int col = 1; col <= 5; col++)       // Inner loop: columns
    {
        int product = row * col;
        Console.Write($"{product,4}");       // ,4 means right-aligned in 4 spaces
    }
    Console.WriteLine();                     // New line after each row
}
```

**Output:**
```
   1   2   3   4   5
   2   4   6   8  10
   3   6   9  12  15
   4   8  12  16  20
   5  10  15  20  25
```

For `row = 1`: the inner loop runs `col` from 1 to 5, printing `1, 2, 3, 4, 5`.
For `row = 2`: the inner loop runs again, printing `2, 4, 6, 8, 10`.
And so on.

---

## Common Loop Patterns

### Sum of Numbers

```csharp
int sum = 0;                           // Start with zero

for (int i = 1; i <= 100; i++)
{
    sum += i;                          // Add i to sum each time (sum = sum + i)
}

Console.WriteLine($"Sum of 1 to 100: {sum}");  // Output: Sum of 1 to 100: 5050
```

### Find Maximum

```csharp
int[] numbers = { 42, 7, 99, 23, 56, 11 };     // An array of numbers
int max = numbers[0];                            // Assume first is largest

for (int i = 1; i < numbers.Length; i++)        // Start at 1, already have index 0
{
    if (numbers[i] > max)                        // Is this number bigger?
    {
        max = numbers[i];                        // Update max
    }
}

Console.WriteLine($"Largest number: {max}");    // Output: Largest number: 99
```

### Count Occurrences

```csharp
int[] scores = { 85, 90, 72, 90, 61, 90, 78 };
int target = 90;
int count = 0;                                   // Start counter at 0

for (int i = 0; i < scores.Length; i++)
{
    if (scores[i] == target)                     // Does this element match?
    {
        count++;                                 // Increment counter
    }
}

Console.WriteLine($"Score {target} appears {count} times.");  // Output: 3 times
```

---

## Try It Exercises

---

### Exercise 1 — Print 1 to 50

Print numbers 1 to 50, each on its own line.

**Solution:**
```csharp
for (int i = 1; i <= 50; i++)
{
    Console.WriteLine(i);
}
```

---

### Exercise 2 — Sum of Even Numbers

Print the sum of all even numbers from 1 to 100.

**Expected output:**
```
Sum of even numbers from 1 to 100: 2550
```

**Solution:**
```csharp
int sum = 0;

for (int i = 2; i <= 100; i += 2)    // Start at 2, step by 2 to get only even numbers
{
    sum += i;
}

Console.WriteLine($"Sum of even numbers from 1 to 100: {sum}");
```

---

### Exercise 3 — Times Table

Print the 7 times table from 1 to 12.

**Expected output:**
```
7 x 1 = 7
7 x 2 = 14
...
7 x 12 = 84
```

**Solution:**
```csharp
int number = 7;

for (int i = 1; i <= 12; i++)
{
    Console.WriteLine($"{number} x {i} = {number * i}");
}
```

---

### Exercise 4 — Factorial

Calculate n! (n factorial). For example, 5! = 5 × 4 × 3 × 2 × 1 = 120.

**Expected output for `n = 6`:**
```
6! = 720
```

**Solution:**
```csharp
int n = 6;
long factorial = 1;               // Use long for large numbers; start at 1 (not 0!)

for (int i = 1; i <= n; i++)
{
    factorial *= i;               // factorial = factorial * i
}

Console.WriteLine($"{n}! = {factorial}");
```

---

### Exercise 5 — Reverse a Number String

Using a for loop, print each character of a string in reverse order.

**Expected output for `"Hello"`:**
```
o l l e H
```

**Solution:**
```csharp
string word = "Hello";

for (int i = word.Length - 1; i >= 0; i--)    // Start at last index, count down
{
    Console.Write($"{word[i]} ");              // word[i] gets the character at position i
}
Console.WriteLine();
```

---

### Exercise 6 — Find Minimum and Maximum

Given an array, find and print both the minimum and maximum values.

**Expected output for `{ 34, 7, 23, 32, 5, 62 }`:**
```
Min: 5
Max: 62
```

**Solution:**
```csharp
int[] numbers = { 34, 7, 23, 32, 5, 62 };
int min = numbers[0];               // Assume first element is both min and max
int max = numbers[0];

for (int i = 1; i < numbers.Length; i++)
{
    if (numbers[i] < min)           // Found a smaller value?
    {
        min = numbers[i];
    }
    if (numbers[i] > max)           // Found a larger value?
    {
        max = numbers[i];
    }
}

Console.WriteLine($"Min: {min}");
Console.WriteLine($"Max: {max}");
```

---

### Exercise 7 — Star Triangle

Print a right-angle triangle of stars with a given height.

**Expected output for `height = 5`:**
```
*
**
***
****
*****
```

**Solution:**
```csharp
int height = 5;

for (int row = 1; row <= height; row++)      // Each row
{
    for (int star = 1; star <= row; star++)  // Print 'row' number of stars
    {
        Console.Write("*");
    }
    Console.WriteLine();                     // Move to next line
}
```

---

### Exercise 8 — Average Calculator

Calculate the average of numbers from 1 to N.

**Expected output for `n = 10`:**
```
Average of 1 to 10: 5.5
```

**Solution:**
```csharp
int n = 10;
double sum = 0;

for (int i = 1; i <= n; i++)
{
    sum += i;
}

double average = sum / n;
Console.WriteLine($"Average of 1 to {n}: {average}");
```

---

### Exercise 9 — Prime Number Checker

Check whether a number is prime. A prime is only divisible by 1 and itself.

**Expected output for `number = 17`:**
```
17 is a prime number.
```

**Solution:**
```csharp
int number = 17;
bool isPrime = number > 1;          // Numbers <= 1 are not prime

for (int i = 2; i <= Math.Sqrt(number); i++)   // Only need to check up to √number
{
    if (number % i == 0)            // Divisible by something other than 1 and itself?
    {
        isPrime = false;
        break;                      // No need to check further
    }
}

if (isPrime)
    Console.WriteLine($"{number} is a prime number.");
else
    Console.WriteLine($"{number} is NOT a prime number.");
```

---

### Exercise 10 — Sum of Digits

Find the sum of digits of a number.

**Expected output for `number = 4327`:**
```
Sum of digits of 4327 = 16
```

**Solution:**
```csharp
int number = 4327;
int sum = 0;
int temp = number;                   // Work with a copy so we preserve original

while (temp > 0)                     // We use a while loop here (preview of next topic)
{
    sum += temp % 10;                // Get the last digit using remainder by 10
    temp /= 10;                      // Remove the last digit by dividing by 10
}

Console.WriteLine($"Sum of digits of {number} = {sum}");
```

---

### Exercise 11 — Multiplication Table (Full Grid)

Print a 10x10 multiplication table.

**Solution:**
```csharp
// Print header row
Console.Write("    |");
for (int col = 1; col <= 10; col++)
{
    Console.Write($"{col,4}");
}
Console.WriteLine();
Console.WriteLine(new string('-', 45));   // Separator line

// Print each row
for (int row = 1; row <= 10; row++)
{
    Console.Write($"{row,4}|");           // Row label
    for (int col = 1; col <= 10; col++)
    {
        Console.Write($"{row * col,4}");  // ,4 = right-aligned in 4 characters
    }
    Console.WriteLine();
}
```

---

### Exercise 12 — FizzBuzz with Loop

Print FizzBuzz for numbers 1 to 30:
- Divisible by 3: "Fizz"
- Divisible by 5: "Buzz"
- Divisible by both: "FizzBuzz"
- Otherwise: the number

**Solution:**
```csharp
for (int i = 1; i <= 30; i++)
{
    if (i % 3 == 0 && i % 5 == 0)
        Console.WriteLine("FizzBuzz");
    else if (i % 3 == 0)
        Console.WriteLine("Fizz");
    else if (i % 5 == 0)
        Console.WriteLine("Buzz");
    else
        Console.WriteLine(i);
}
```

---

## Challenge Section

**Challenge 1:** Print a hollow rectangle made of `*` characters. For example, a 5×3 rectangle should look like:
```
*****
*   *
*****
```

**Challenge 2:** The Fibonacci sequence starts: 0, 1, 1, 2, 3, 5, 8, 13... Each number is the sum of the two before it. Print the first 20 Fibonacci numbers.

**Challenge 3:** Given an array of integers, write a loop that counts how many are positive, how many are negative, and how many are zero. Print a summary.

**Challenge 4:** Write nested loops to print this pattern:
```
1
1 2
1 2 3
1 2 3 4
1 2 3 4 5
```

---

## Key Takeaways

- A `for` loop is used when you know how many times you want to repeat something.
- The three parts are: `initializer` (run once), `condition` (checked before each loop), `iterator` (run after each loop).
- Loop variables declared inside the loop cannot be used outside it (scope).
- `break` exits the loop immediately; `continue` skips to the next iteration.
- Nested loops create two-dimensional patterns (like grids or tables).
- Counting often starts from 0 in C# because arrays use 0-based indexing.
- Use a running variable (like `sum` or `count`) that you update each iteration to accumulate results.
- `Math.Sqrt()` is useful for prime checking — you only need to test divisors up to the square root.
