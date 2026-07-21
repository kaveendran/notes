# While and Do-While Loops

## The Problem With `for` Loops

A `for` loop is perfect when you know exactly how many repetitions you need: "print this 10 times" or "process each of these 50 items." But sometimes you simply do not know in advance how many times to loop.

**Examples where you do not know the count upfront:**
- Keep asking a user for input until they enter a valid number.
- Keep a game running until the player quits.
- Keep reading data until there is nothing left to read.
- Keep halving a number until it reaches 1.

For these situations, `while` and `do-while` loops are the right tools.

---

## The while Loop

### Real-World Analogy

Imagine you are eating chips while watching TV. You keep eating:

> **While** there are chips in the bowl, grab one and eat it.

You do not know how many chips are in the bowl at the start. You just keep going until the bowl is empty.

The code equivalent:

```
WHILE condition is true
    do something
    (condition might change here)
```

### Syntax

```csharp
while (condition)
{
    // Code that runs as long as condition is true
    // IMPORTANT: something here must eventually make the condition false
}
```

### Your First While Loop

```csharp
int count = 1;                          // Start at 1

while (count <= 5)                      // Keep going as long as count is 5 or less
{
    Console.WriteLine($"Count: {count}");
    count++;                            // Increase count (MUST do this or loop never ends!)
}

Console.WriteLine("Loop finished.");
```

**Output:**
```
Count: 1
Count: 2
Count: 3
Count: 4
Count: 5
Loop finished.
```

This is equivalent to a `for` loop. In practice, `while` shines when the loop logic is more complex.

---

## The Infinite Loop — and Why It Happens

If the condition never becomes `false`, the loop runs forever. This is called an **infinite loop** and will freeze your program.

```csharp
// DANGER: Infinite loop — do not run this
int count = 1;
while (count <= 5)
{
    Console.WriteLine(count);
    // count++ was forgotten! count stays at 1 forever.
}
```

**Rule:** Every `while` loop must have something inside it that can eventually make the condition `false`. Usually this is updating a variable, or getting user input that satisfies the exit condition.

---

## The Infinite Loop + break Pattern

Sometimes you deliberately write an infinite loop and use `break` to exit it. This is actually a clean, readable pattern for menu-driven programs:

```csharp
while (true)                           // Deliberately infinite
{
    Console.WriteLine("Enter a command (quit to exit): ");
    string input = Console.ReadLine()!;

    if (input == "quit")
    {
        Console.WriteLine("Goodbye!");
        break;                         // Exit the loop
    }

    Console.WriteLine($"You typed: {input}");
}
```

---

## Input Validation — The Most Common while Use Case

This pattern keeps asking the user for input until they provide a valid value:

```csharp
int age = -1;                          // Start with an invalid value

while (age < 0 || age > 150)          // Keep asking while age is invalid
{
    Console.Write("Enter your age (0-150): ");
    string input = Console.ReadLine()!;

    if (int.TryParse(input, out age))  // Did they type a valid integer?
    {
        if (age < 0 || age > 150)
        {
            Console.WriteLine("Age must be between 0 and 150.");
        }
    }
    else
    {
        Console.WriteLine("Please enter a number.");
        age = -1;                      // Reset to invalid so loop continues
    }
}

Console.WriteLine($"Your age is: {age}");
```

> **`int.TryParse`** tries to convert a string to an integer. It returns `true` if it succeeds and places the result in the `out` variable. It does not crash if the string is "abc" — unlike `int.Parse` which would throw an exception.

---

## for vs while — When to Use Each

| Use `for` when...                                  | Use `while` when...                             |
|----------------------------------------------------|--------------------------------------------------|
| You know the exact number of iterations            | You do not know how many iterations you need    |
| You are iterating over a sequence with an index    | You are waiting for a condition to become false |
| The loop variable increments regularly             | The exit condition is complex or event-driven   |

Technically, anything a `for` loop can do, a `while` loop can do too (they are interchangeable). But choosing the right one makes your code more readable.

---

## The do-while Loop

### Real-World Analogy

A `while` loop checks the condition *before* running. A `do-while` loop runs *at least once*, then checks.

Think of sampling food at a grocery store:

> **Do** taste the sample, **then while** you enjoy it, take another.

You always taste at least once — there is no checking before the first taste.

### Syntax

```csharp
do
{
    // This code runs AT LEAST ONCE
}
while (condition);          // Notice the semicolon at the end!
```

### Example

```csharp
int number = 10;                       // Condition is already false

do
{
    Console.WriteLine($"Number: {number}");    // This still runs once
    number++;
}
while (number < 5);                    // 10 < 5 is false, but we already ran once

Console.WriteLine("Loop done.");
```

**Output:**
```
Number: 10
Loop done.
```

The body ran once even though the condition was false from the start.

---

## do-while for Menus — Perfect Fit

The canonical use for `do-while` is a menu that must show at least once:

```csharp
int choice;

do
{
    // Show the menu (always shown at least once)
    Console.WriteLine("\n=== ATM Menu ===");
    Console.WriteLine("1. Check Balance");
    Console.WriteLine("2. Deposit");
    Console.WriteLine("3. Withdraw");
    Console.WriteLine("4. Exit");
    Console.Write("Enter choice: ");

    string input = Console.ReadLine()!;
    int.TryParse(input, out choice);

    switch (choice)
    {
        case 1:
            Console.WriteLine("Your balance is $1,234.56");
            break;
        case 2:
            Console.WriteLine("Deposit processed.");
            break;
        case 3:
            Console.WriteLine("Withdrawal processed.");
            break;
        case 4:
            Console.WriteLine("Thank you. Goodbye!");
            break;
        default:
            Console.WriteLine("Invalid choice. Please try again.");
            break;
    }
}
while (choice != 4);          // Keep showing menu until user picks Exit
```

---

## Number Guessing Game

A classic while loop exercise — keep guessing until you get it right:

```csharp
int secretNumber = 42;           // In a real game, this would be random
int guess = 0;
int attempts = 0;

Console.WriteLine("Guess a number between 1 and 100.");

while (guess != secretNumber)
{
    Console.Write("Your guess: ");
    string input = Console.ReadLine()!;

    if (!int.TryParse(input, out guess))
    {
        Console.WriteLine("Please enter a valid number.");
        continue;                // Skip the hint and go back to the top
    }

    attempts++;                  // Count this as a valid attempt

    if (guess < secretNumber)
    {
        Console.WriteLine("Too low! Try higher.");
    }
    else if (guess > secretNumber)
    {
        Console.WriteLine("Too high! Try lower.");
    }
    else
    {
        Console.WriteLine($"Correct! You got it in {attempts} attempt(s).");
    }
}
```

---

## Digit Counter

How many digits does a number have?

```csharp
int number = 75849;
int digitCount = 0;
int temp = Math.Abs(number);     // Handle negative numbers too

if (temp == 0)
{
    digitCount = 1;              // Special case: 0 has 1 digit
}
else
{
    while (temp > 0)
    {
        temp /= 10;              // Remove the last digit (integer division)
        digitCount++;            // Count it
    }
}

Console.WriteLine($"{number} has {digitCount} digit(s).");
// Output: 75849 has 5 digit(s).
```

---

## The Collatz Sequence

A fun mathematical sequence. Start with any positive integer:
- If even, divide by 2.
- If odd, multiply by 3 and add 1.
- Repeat until you reach 1.

No matter what number you start with, it always reaches 1 (this is actually an unsolved mathematical conjecture!).

```csharp
int n = 27;
int steps = 0;

Console.Write($"{n} ");                // Print the starting number

while (n != 1)
{
    if (n % 2 == 0)
    {
        n /= 2;                        // Even: divide by 2
    }
    else
    {
        n = 3 * n + 1;                 // Odd: multiply by 3, add 1
    }

    Console.Write($"{n} ");
    steps++;
}

Console.WriteLine($"\nReached 1 in {steps} steps.");
```

For `n = 27`, this produces 111 steps — a surprisingly long sequence for such a small starting number.

---

## Try It Exercises

---

### Exercise 1 — Countdown

Print a countdown from 10 to 1, then "Blast off!" using a while loop.

**Solution:**
```csharp
int count = 10;

while (count >= 1)
{
    Console.WriteLine(count);
    count--;
}

Console.WriteLine("Blast off!");
```

---

### Exercise 2 — Sum Until Zero

Keep reading numbers from the user (simulate with an array here) and sum them. Stop when a 0 is entered.

**Solution:**
```csharp
// Simulating user input with an array for demonstration
int[] simulatedInput = { 5, 12, 8, 0, 3 };    // 0 is the stop signal
int index = 0;
int sum = 0;
int current = simulatedInput[index];

while (current != 0)
{
    sum += current;
    index++;
    current = simulatedInput[index];
}

Console.WriteLine($"Total sum: {sum}");        // Output: Total sum: 25
```

---

### Exercise 3 — Password Retry

Keep asking for a password until the correct one is entered. After 3 failed attempts, lock the account. (Simulate input with a variable.)

**Solution:**
```csharp
string correctPassword = "OpenSesame";
string[] attempts = { "wrong1", "wrong2", "OpenSesame" };    // Simulated input
int attemptIndex = 0;
int maxAttempts = 3;
bool locked = false;

while (attemptIndex < maxAttempts)
{
    string input = attempts[attemptIndex];
    attemptIndex++;

    if (input == correctPassword)
    {
        Console.WriteLine("Access granted!");
        break;
    }
    else
    {
        int remaining = maxAttempts - attemptIndex;
        Console.WriteLine($"Wrong password. {remaining} attempt(s) remaining.");

        if (remaining == 0)
        {
            locked = true;
        }
    }
}

if (locked)
{
    Console.WriteLine("Account locked. Contact support.");
}
```

---

### Exercise 4 — Number Guessing Game (Simplified)

Simulate the guessing game with pre-set guesses, counting attempts until correct.

**Solution:**
```csharp
int secret = 42;
int[] guesses = { 20, 60, 35, 45, 42 };    // Simulated guesses
int index = 0;
int guess = 0;

while (guess != secret)
{
    guess = guesses[index++];

    if (guess < secret)
        Console.WriteLine($"Guess {guess}: Too low.");
    else if (guess > secret)
        Console.WriteLine($"Guess {guess}: Too high.");
    else
        Console.WriteLine($"Guess {guess}: Correct! Found in {index} attempts.");
}
```

---

### Exercise 5 — Powers of 2

Print all powers of 2 that are less than 1000.

**Expected output:**
```
1 2 4 8 16 32 64 128 256 512
```

**Solution:**
```csharp
int power = 1;

while (power < 1000)
{
    Console.Write($"{power} ");
    power *= 2;                // Double it each time
}
Console.WriteLine();
```

---

### Exercise 6 — ATM Simulator (do-while)

Build a simple ATM with a starting balance of $500. Menu: Check Balance, Deposit, Withdraw, Exit.

**Solution:**
```csharp
double balance = 500.00;
int choice;

do
{
    Console.WriteLine("\n--- ATM ---");
    Console.WriteLine("1. Check Balance");
    Console.WriteLine("2. Deposit");
    Console.WriteLine("3. Withdraw");
    Console.WriteLine("4. Exit");
    Console.Write("Choice: ");

    // For demonstration, hard-code a series of inputs
    // In real usage: choice = int.Parse(Console.ReadLine()!);
    choice = 2;    // Simulate choosing Deposit for this example

    switch (choice)
    {
        case 1:
            Console.WriteLine($"Balance: ${balance:F2}");
            break;
        case 2:
            double deposit = 100.00;    // Simulate depositing $100
            balance += deposit;
            Console.WriteLine($"Deposited ${deposit:F2}. New balance: ${balance:F2}");
            break;
        case 3:
            double withdraw = 50.00;    // Simulate withdrawing $50
            if (withdraw <= balance)
            {
                balance -= withdraw;
                Console.WriteLine($"Withdrew ${withdraw:F2}. New balance: ${balance:F2}");
            }
            else
            {
                Console.WriteLine("Insufficient funds.");
            }
            break;
        case 4:
            Console.WriteLine("Goodbye!");
            break;
        default:
            Console.WriteLine("Invalid choice.");
            break;
    }

    break;    // Remove this in real interactive version
}
while (choice != 4);
```

---

### Exercise 7 — Reverse a Number

Using a while loop, reverse the digits of a number.

**Expected output for `number = 12345`:**
```
Reversed: 54321
```

**Solution:**
```csharp
int number = 12345;
int reversed = 0;
int temp = number;

while (temp > 0)
{
    int lastDigit = temp % 10;       // Get the last digit
    reversed = reversed * 10 + lastDigit;  // Shift reversed left and add digit
    temp /= 10;                      // Remove the last digit
}

Console.WriteLine($"Reversed: {reversed}");
```

---

### Exercise 8 — Collatz Sequence

Implement the Collatz sequence and count steps.

**Expected output for `n = 6`:**
```
6 → 3 → 10 → 5 → 16 → 8 → 4 → 2 → 1 (8 steps)
```

**Solution:**
```csharp
int n = 6;
int steps = 0;

Console.Write($"{n}");

while (n != 1)
{
    n = n % 2 == 0 ? n / 2 : 3 * n + 1;    // Ternary: even → halve, odd → 3n+1
    Console.Write($" → {n}");
    steps++;
}

Console.WriteLine($" ({steps} steps)");
```

---

### Exercise 9 — Is a Number a Palindrome?

A palindrome number reads the same forwards and backwards (e.g., 121, 1331).

**Solution:**
```csharp
int number = 1331;
int original = number;
int reversed = 0;
int temp = number;

while (temp > 0)
{
    reversed = reversed * 10 + temp % 10;
    temp /= 10;
}

if (reversed == original)
    Console.WriteLine($"{original} is a palindrome.");
else
    Console.WriteLine($"{original} is NOT a palindrome.");
```

---

### Exercise 10 — Validate Input (do-while)

Keep asking for a positive number until the user provides one (simulated here with an array).

**Solution:**
```csharp
int[] simulatedInputs = { -5, 0, -1, 7 };    // First three are invalid
int index = 0;
int validNumber;

do
{
    validNumber = simulatedInputs[index++];
    if (validNumber <= 0)
        Console.WriteLine($"{validNumber} is not positive. Try again.");
}
while (validNumber <= 0);

Console.WriteLine($"Valid number received: {validNumber}");
```

---

## Challenge Section

**Challenge 1:** Write a while loop that plays the number guessing game and tracks the best score across multiple rounds. After each win, ask if the player wants to play again. Keep a running total of the fewest guesses.

**Challenge 2:** Implement a simple Caesar cipher using a while loop. Shift each character of a string by a given number of positions in the alphabet. `a` becomes `d` with a shift of 3, `z` wraps to `c`.

**Challenge 3:** The Babylonian method for calculating square roots: start with a guess `g = n / 2`. Repeatedly update: `g = (g + n/g) / 2`. Stop when the difference between iterations is less than `0.0001`. Compare your result with `Math.Sqrt(n)`.

---

## Key Takeaways

- `while` loops repeat as long as a condition is true. Use them when you do not know how many iterations are needed.
- Always ensure something inside the loop can eventually make the condition false, otherwise you have an infinite loop.
- `do-while` runs the body at least once before checking the condition. Use it for menus, or when the first execution is always required.
- The `do-while` syntax ends with a semicolon: `while (condition);`
- `int.TryParse` is the safe way to convert user input to a number.
- `while (true)` combined with `break` is a clean pattern for loop-until-done logic.
- `for` loops are better when you know the iteration count; `while` loops are better when you are waiting for something to happen or change.
- Common patterns: input validation, menu-driven programs, sequence generation, digit manipulation.
