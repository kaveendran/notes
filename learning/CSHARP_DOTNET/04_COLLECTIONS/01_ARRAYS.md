# Arrays — Storing Multiple Values in Order

## The Problem: Storing Multiple Related Values

Imagine you need to store the scores of 5 students. Without arrays, you would write:

```csharp
int score1 = 88;
int score2 = 92;
int score3 = 75;
int score4 = 98;
int score5 = 84;
```

Now imagine 500 students. Or imagine trying to loop through these variables — you cannot loop through separate variables. You need a way to store many values together, in one container, accessible by position.

That is exactly what an **array** provides.

---

## Real-World Analogy

An array is like a **row of numbered post boxes** at an apartment building:

```
Box 0    Box 1    Box 2    Box 3    Box 4
┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐
│ 88  │  │ 92  │  │ 75  │  │ 98  │  │ 84  │
└─────┘  └─────┘  └─────┘  └─────┘  └─────┘
```

Each box:
- Has a fixed position (number).
- Can hold exactly one value.
- Can be read from or written to.

The row of boxes is the **array**. The box number is the **index**.

---

## Why Does Indexing Start at 0?

This surprises beginners, but computers count from 0 because of how memory works. The index represents **how far from the start** an element is. The first element is 0 steps from the start.

It also means that for an array of length N, the valid indices are `0` through `N-1`. This trips up beginners who try to access index N — that is one past the last element, and it will throw an `IndexOutOfRangeException`.

---

## Declaring and Initialising Arrays

**Method 1: Declare and initialise with values**

```csharp
int[] scores = { 88, 92, 75, 98, 84 };    // Type, brackets, name, values
```

**Method 2: Declare size first, fill later**

```csharp
int[] scores = new int[5];      // Creates array with 5 elements, all initialised to 0
scores[0] = 88;                 // Set each element individually
scores[1] = 92;
scores[2] = 75;
scores[3] = 98;
scores[4] = 84;
```

**Method 3: new keyword with values**

```csharp
int[] scores = new int[] { 88, 92, 75, 98, 84 };   // Explicit new — same result
```

**Default values:** When you create an array with `new int[5]`, all elements start at their type's default:
- `int`, `double`, `long`: `0`
- `bool`: `false`
- `string`: `null`
- `char`: `'\0'` (null character)

---

## Reading and Writing Elements

Use square brackets `[]` with the index:

```csharp
string[] days = { "Monday", "Tuesday", "Wednesday", "Thursday", "Friday" };

Console.WriteLine(days[0]);    // Monday
Console.WriteLine(days[2]);    // Wednesday
Console.WriteLine(days[4]);    // Friday

days[1] = "TUESDAY";           // Overwrite Tuesday
Console.WriteLine(days[1]);    // TUESDAY
```

> **What do you think happens if you write `days[5]`?**
> Answer: `IndexOutOfRangeException` — there is no element at index 5 (valid range is 0-4).

---

## Array.Length

Every array has a `Length` property that tells you how many elements it contains:

```csharp
int[] primes = { 2, 3, 5, 7, 11, 13, 17 };
Console.WriteLine($"Number of primes: {primes.Length}");   // 7

// Safe iteration — use Length to avoid going out of bounds
for (int i = 0; i < primes.Length; i++)     // i < Length (not <=)
{
    Console.Write($"{primes[i]} ");
}
```

---

## Iterating With for and foreach

```csharp
string[] colours = { "Red", "Green", "Blue", "Yellow" };

// With for — you have access to the index
Console.WriteLine("Using for:");
for (int i = 0; i < colours.Length; i++)
{
    Console.WriteLine($"  [{i}] {colours[i]}");
}

// With foreach — cleaner when you only need the value
Console.WriteLine("Using foreach:");
foreach (string colour in colours)
{
    Console.WriteLine($"  {colour}");
}
```

**Output:**
```
Using for:
  [0] Red
  [1] Green
  [2] Blue
  [3] Yellow
Using foreach:
  Red
  Green
  Blue
  Yellow
```

---

## Multi-Dimensional Arrays

A **2D array** is like a grid or table — rows and columns.

```csharp
// A 3-row, 4-column grid
int[,] grid = new int[3, 4];       // 3 rows, 4 columns

// Set a value: row 1, column 2
grid[1, 2] = 42;

// Initialise with values
int[,] matrix = {
    { 1, 2, 3 },                   // Row 0
    { 4, 5, 6 },                   // Row 1
    { 7, 8, 9 }                    // Row 2
};

Console.WriteLine(matrix[1, 2]);   // Row 1, Column 2 → Output: 6

// Iterate a 2D array
int rows = matrix.GetLength(0);    // Number of rows
int cols = matrix.GetLength(1);    // Number of columns

for (int r = 0; r < rows; r++)
{
    for (int c = 0; c < cols; c++)
    {
        Console.Write($"{matrix[r, c],3}");    // ,3 = right-aligned in 3 chars
    }
    Console.WriteLine();
}
```

**Output:**
```
  1  2  3
  4  5  6
  7  8  9
```

---

## Jagged Arrays — Arrays of Arrays

A jagged array is an array where each element is itself an array, and rows can have different lengths:

```csharp
// Each row has a different number of columns
int[][] jagged = new int[3][];          // 3 rows, length of each TBD
jagged[0] = new int[] { 1 };
jagged[1] = new int[] { 2, 3 };
jagged[2] = new int[] { 4, 5, 6 };

foreach (int[] row in jagged)
{
    foreach (int val in row)
    {
        Console.Write($"{val} ");
    }
    Console.WriteLine();
}
```

**Output:**
```
1
2 3
4 5 6
```

---

## Built-in Array Methods

The `Array` class provides many useful static methods:

```csharp
int[] numbers = { 5, 2, 8, 1, 9, 3, 7, 4, 6 };

// Sort — rearranges in ascending order
Array.Sort(numbers);
Console.WriteLine(string.Join(", ", numbers));     // 1, 2, 3, 4, 5, 6, 7, 8, 9

// Reverse — flips the order
Array.Reverse(numbers);
Console.WriteLine(string.Join(", ", numbers));     // 9, 8, 7, 6, 5, 4, 3, 2, 1

// IndexOf — returns the position of a value (-1 if not found)
int[] fresh = { 5, 2, 8, 1, 9 };
int pos = Array.IndexOf(fresh, 8);
Console.WriteLine($"8 is at index: {pos}");        // 8 is at index: 2

// Copy — copies elements to another array
int[] copy = new int[fresh.Length];
Array.Copy(fresh, copy, fresh.Length);             // Source, destination, count

// Fill — fills all elements with a value
int[] zeros = new int[5];
Array.Fill(zeros, 99);
Console.WriteLine(string.Join(", ", zeros));       // 99, 99, 99, 99, 99
```

---

## Common Array Patterns

### Find the Sum

```csharp
static int Sum(int[] arr)
{
    int total = 0;
    foreach (int n in arr) total += n;
    return total;
}
```

### Find the Average

```csharp
static double Average(int[] arr)
{
    return (double)Sum(arr) / arr.Length;   // Cast to double for decimal division
}
```

### Find Maximum

```csharp
static int Max(int[] arr)
{
    int max = arr[0];
    for (int i = 1; i < arr.Length; i++)
        if (arr[i] > max) max = arr[i];
    return max;
}
```

### Linear Search

```csharp
static int LinearSearch(int[] arr, int target)
{
    for (int i = 0; i < arr.Length; i++)
        if (arr[i] == target) return i;  // Return index if found
    return -1;                           // -1 means not found (convention)
}
```

---

## Try It Exercises

---

### Exercise 1 — Print All Elements

Declare an array of 6 favourite foods and print them all.

**Solution:**
```csharp
string[] foods = { "Pizza", "Sushi", "Tacos", "Pasta", "Curry", "Ramen" };

for (int i = 0; i < foods.Length; i++)
{
    Console.WriteLine($"{i + 1}. {foods[i]}");    // +1 so numbering starts at 1
}
```

---

### Exercise 2 — Sum and Average

Given `{ 45, 72, 31, 88, 63, 55, 90, 27 }`, find the sum and average.

**Solution:**
```csharp
int[] scores = { 45, 72, 31, 88, 63, 55, 90, 27 };
int sum = 0;

foreach (int score in scores)
{
    sum += score;
}

double average = (double)sum / scores.Length;
Console.WriteLine($"Sum: {sum}");
Console.WriteLine($"Average: {average:F2}");
```

---

### Exercise 3 — Find Maximum and Its Index

Find the highest score and which position it was in (1-indexed for display).

**Solution:**
```csharp
int[] scores = { 45, 72, 31, 88, 63, 55, 90, 27 };
int maxIndex = 0;

for (int i = 1; i < scores.Length; i++)
{
    if (scores[i] > scores[maxIndex])
    {
        maxIndex = i;                  // Update the index of the max
    }
}

Console.WriteLine($"Highest score: {scores[maxIndex]} at position {maxIndex + 1}");
```

---

### Exercise 4 — Count Above Average

Find the average, then count how many scores are above it.

**Solution:**
```csharp
int[] scores = { 45, 72, 31, 88, 63, 55, 90, 27 };
int sum = 0;
foreach (int s in scores) sum += s;
double average = (double)sum / scores.Length;

int aboveAverage = 0;
foreach (int s in scores)
{
    if (s > average) aboveAverage++;
}

Console.WriteLine($"Average: {average:F1}");
Console.WriteLine($"Scores above average: {aboveAverage}");
```

---

### Exercise 5 — Reverse Print

Print the array in reverse order without modifying it.

**Solution:**
```csharp
int[] numbers = { 1, 2, 3, 4, 5, 6, 7 };

for (int i = numbers.Length - 1; i >= 0; i--)  // Start at last index
{
    Console.Write($"{numbers[i]} ");
}
// Output: 7 6 5 4 3 2 1
```

---

### Exercise 6 — Count Occurrences

Count how many times a target value appears in the array.

**Expected output for target=3 in `{ 1, 3, 2, 3, 4, 3, 1 }`:**
```
3 appears 3 time(s).
```

**Solution:**
```csharp
int[] arr = { 1, 3, 2, 3, 4, 3, 1 };
int target = 3;
int count = 0;

foreach (int n in arr)
{
    if (n == target) count++;
}

Console.WriteLine($"{target} appears {count} time(s).");
```

---

### Exercise 7 — Sort and Display

Sort the array and display it before and after.

**Solution:**
```csharp
int[] numbers = { 64, 25, 12, 22, 11 };
Console.WriteLine("Before: " + string.Join(", ", numbers));

Array.Sort(numbers);
Console.WriteLine("After:  " + string.Join(", ", numbers));
```

---

### Exercise 8 — 2D Grid Display

Create a 3x3 multiplication table stored in a 2D array, then print it.

**Solution:**
```csharp
int[,] table = new int[3, 3];

for (int r = 0; r < 3; r++)
{
    for (int c = 0; c < 3; c++)
    {
        table[r, c] = (r + 1) * (c + 1);    // Fill with multiplication values
    }
}

for (int r = 0; r < 3; r++)
{
    for (int c = 0; c < 3; c++)
    {
        Console.Write($"{table[r, c],4}");
    }
    Console.WriteLine();
}
```

---

### Exercise 9 — Check if Sorted

Write a method that checks if an array is already sorted in ascending order.

**Solution:**
```csharp
Console.WriteLine(IsSorted(new[] { 1, 2, 3, 4, 5 }));     // True
Console.WriteLine(IsSorted(new[] { 1, 3, 2, 4, 5 }));     // False

static bool IsSorted(int[] arr)
{
    for (int i = 0; i < arr.Length - 1; i++)
    {
        if (arr[i] > arr[i + 1])   // If any element is larger than the next...
        {
            return false;           // Not sorted
        }
    }
    return true;                    // Never found an out-of-order pair
}
```

---

### Exercise 10 — Linear Search

Find the index of a target, or -1 if not present.

**Solution:**
```csharp
int[] arr = { 20, 40, 10, 50, 30 };
Console.WriteLine(Search(arr, 50));    // Output: 3
Console.WriteLine(Search(arr, 99));    // Output: -1

static int Search(int[] arr, int target)
{
    for (int i = 0; i < arr.Length; i++)
    {
        if (arr[i] == target) return i;
    }
    return -1;
}
```

---

### Exercise 11 — Copy and Double

Copy an array into a new array where each element is doubled.

**Solution:**
```csharp
int[] original = { 1, 2, 3, 4, 5 };
int[] doubled = new int[original.Length];

for (int i = 0; i < original.Length; i++)
{
    doubled[i] = original[i] * 2;
}

Console.WriteLine("Original: " + string.Join(", ", original));   // 1, 2, 3, 4, 5
Console.WriteLine("Doubled:  " + string.Join(", ", doubled));    // 2, 4, 6, 8, 10
```

---

### Exercise 12 — Rotate Array

Move every element one position to the right, with the last element wrapping to the front.

**Expected output for `{ 1, 2, 3, 4, 5 }`:**
```
{ 5, 1, 2, 3, 4 }
```

**Solution:**
```csharp
int[] arr = { 1, 2, 3, 4, 5 };
int last = arr[arr.Length - 1];        // Save the last element

for (int i = arr.Length - 1; i > 0; i--)
{
    arr[i] = arr[i - 1];               // Shift each element right
}

arr[0] = last;                         // Put saved element at the front

Console.WriteLine("{ " + string.Join(", ", arr) + " }");
```

---

## Challenge Section

**Challenge 1:** Implement **Bubble Sort** from scratch. Compare adjacent elements and swap them if they are in the wrong order. Repeat until no swaps occur.

**Challenge 2:** Write a method that takes a 2D array and transposes it (rows become columns and vice versa). A 2×3 matrix becomes a 3×2 matrix.

**Challenge 3:** Given an array of integers, write a method that returns the second largest element without sorting the array.

---

## Key Takeaways

- An array is a fixed-size, ordered collection of elements of the same type.
- Indices start at 0. For an array of length N, valid indices are 0 to N-1.
- Accessing an index outside this range throws `IndexOutOfRangeException`.
- `array.Length` gives the number of elements.
- Use `for` loops when you need the index; use `foreach` when you just need each value.
- 2D arrays use `[row, col]` syntax and `GetLength(0)` / `GetLength(1)` for dimensions.
- Jagged arrays (`int[][]`) allow rows of different lengths.
- `Array.Sort()` sorts in place; `Array.Reverse()` reverses in place; `Array.IndexOf()` searches.
- Arrays are reference types — passing an array to a method lets the method modify its contents.
- Arrays have a fixed size once created. If you need a resizable collection, use `List<T>`.
