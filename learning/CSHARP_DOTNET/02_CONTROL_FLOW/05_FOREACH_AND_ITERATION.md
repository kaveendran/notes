# foreach and Iteration

## The Problem With Index-Based Loops

When you use a `for` loop to go through a list of items, you write code like:

```csharp
string[] fruits = { "Apple", "Banana", "Cherry" };

for (int i = 0; i < fruits.Length; i++)    // You manage i yourself
{
    Console.WriteLine(fruits[i]);           // You use i to access each element
}
```

This works perfectly, but there is a small cognitive burden:
- You have to declare `i`.
- You have to write the right condition (`< fruits.Length` not `<= fruits.Length`).
- You have to access elements with `fruits[i]` every time.

When all you want to do is visit each element once — in order — there is a much simpler way.

---

## Real-World Analogy

Imagine you have a box of chocolates. With a `for` loop, you are counting: "Take chocolate number 0, then number 1, then number 2..." You are managing the counting yourself.

With `foreach`, you just say: "For each chocolate in the box, eat it." You do not care about the number — you just want each item, one at a time, until the box is empty.

---

## foreach Syntax

```csharp
foreach (type variableName in collection)
{
    // variableName holds the current element each iteration
    // The loop automatically moves to the next element
}
```

- **`type`**: The type of each element (or use `var` to let C# figure it out).
- **`variableName`**: A name you choose for the current element.
- **`collection`**: Anything that can be iterated: arrays, lists, strings, and more.

### Your First foreach

```csharp
string[] fruits = { "Apple", "Banana", "Cherry", "Date" };

foreach (string fruit in fruits)     // For each string in the array...
{
    Console.WriteLine(fruit);        // 'fruit' holds the current element
}
```

**Output:**
```
Apple
Banana
Cherry
Date
```

No index management. No off-by-one error risk. Clean and readable.

---

## foreach vs for — The Key Difference

```csharp
int[] numbers = { 10, 20, 30, 40, 50 };

// With for — you need the index:
for (int i = 0; i < numbers.Length; i++)
{
    Console.WriteLine($"Index {i}: {numbers[i]}");
}

// With foreach — no index:
foreach (int number in numbers)
{
    Console.WriteLine(number);
}
```

**Use `for` when you need the index** (e.g., to compare adjacent elements, update elements, or access by position).

**Use `foreach` when you just need each element** (e.g., printing, summing, searching).

---

## foreach Does Not Let You Modify the Collection

This is an important rule: you **cannot** change the element variable inside `foreach`, and you **cannot** add or remove items from the collection while iterating it.

```csharp
int[] numbers = { 1, 2, 3, 4, 5 };

foreach (int n in numbers)
{
    // n = n * 2;   // ERROR: Cannot assign to 'n' — it is read-only
    Console.WriteLine(n);
}
```

If you need to modify elements, use a `for` loop with index access.

---

## Iterating Strings — Characters

A `string` is a sequence of characters. `foreach` works on strings directly:

```csharp
string message = "Hello";

foreach (char c in message)       // Each 'c' is one character
{
    Console.Write($"[{c}] ");
}
```

**Output:**
```
[H] [e] [l] [l] [o]
```

This is the simplest way to process a string character by character.

---

## Using var with foreach

You can use `var` instead of the explicit type, and C# will infer it:

```csharp
double[] prices = { 9.99, 14.50, 3.25, 22.00 };

foreach (var price in prices)         // C# knows 'price' is a double
{
    Console.WriteLine($"${price:F2}");
}
```

`var` is especially useful when the type name is long or complex.

---

## How foreach Works Internally — IEnumerable

Every collection that works with `foreach` implements an interface called `IEnumerable<T>`. An interface is like a contract — it says "I promise you can get my items one by one."

When the compiler sees `foreach (int n in myCollection)`, it translates it to something like:

```csharp
// What the compiler generates behind the scenes
IEnumerator<int> enumerator = myCollection.GetEnumerator();  // Get a cursor

while (enumerator.MoveNext())       // Move to the next item; returns false when done
{
    int n = enumerator.Current;     // Get the current item
    // ... your loop body ...
}
```

You never need to write this yourself — `foreach` does it for you. But understanding it helps you know:
- Why you cannot modify the collection during iteration (the enumerator would break).
- Why `foreach` works on any collection type, not just arrays.

---

## foreach with Lists

`foreach` works identically with `List<T>`:

```csharp
using System.Collections.Generic;

var cities = new List<string> { "London", "Paris", "Tokyo", "New York" };

foreach (string city in cities)
{
    Console.WriteLine($"City: {city}");
}
```

---

## Calculating a Sum with foreach

```csharp
int[] scores = { 88, 92, 75, 98, 84, 67 };
int total = 0;

foreach (int score in scores)
{
    total += score;                  // Add each score to the running total
}

double average = (double)total / scores.Length;   // Cast to double for decimal result
Console.WriteLine($"Total: {total}, Average: {average:F1}");
// Output: Total: 504, Average: 84.0
```

---

## Searching with foreach

```csharp
string[] names = { "Alice", "Bob", "Charlie", "Diana", "Eve" };
string target = "Charlie";
bool found = false;

foreach (string name in names)
{
    if (name == target)
    {
        found = true;
        break;                       // Stop searching, we found it
    }
}

Console.WriteLine(found ? $"{target} is in the list." : $"{target} not found.");
```

---

## Nested foreach — Iterating 2D Structures

```csharp
// A jagged array: each row has different lengths
int[][] triangle = {
    new int[] { 1 },
    new int[] { 1, 2 },
    new int[] { 1, 2, 3 },
    new int[] { 1, 2, 3, 4 }
};

foreach (int[] row in triangle)          // Each 'row' is an array of ints
{
    foreach (int value in row)           // Each 'value' is one int in that row
    {
        Console.Write($"{value} ");
    }
    Console.WriteLine();
}
```

**Output:**
```
1
1 2
1 2 3
1 2 3 4
```

---

## Try It Exercises

---

### Exercise 1 — Print All Elements

Given the array `{ "red", "green", "blue", "yellow" }`, print each colour on its own line.

**Solution:**
```csharp
string[] colours = { "red", "green", "blue", "yellow" };

foreach (string colour in colours)
{
    Console.WriteLine(colour);
}
```

---

### Exercise 2 — Sum and Average

Given `{ 15, 28, 9, 42, 7, 33 }`, calculate and print the sum and average.

**Expected output:**
```
Sum: 134
Average: 22.3
```

**Solution:**
```csharp
int[] numbers = { 15, 28, 9, 42, 7, 33 };
int sum = 0;

foreach (int n in numbers)
{
    sum += n;
}

double average = (double)sum / numbers.Length;
Console.WriteLine($"Sum: {sum}");
Console.WriteLine($"Average: {average:F1}");
```

---

### Exercise 3 — Count Vowels

Count the number of vowels in a string.

**Expected output for `"Hello World"`:**
```
Number of vowels: 3
```

**Solution:**
```csharp
string text = "Hello World";
int vowelCount = 0;
string vowels = "aeiouAEIOU";

foreach (char c in text)
{
    if (vowels.Contains(c))      // Is this character a vowel?
    {
        vowelCount++;
    }
}

Console.WriteLine($"Number of vowels: {vowelCount}");
```

---

### Exercise 4 — Find Maximum

Find the largest number in an array using foreach.

**Expected output for `{ 34, 7, 23, 32, 5, 62 }`:**
```
Maximum: 62
```

**Solution:**
```csharp
int[] numbers = { 34, 7, 23, 32, 5, 62 };
int max = numbers[0];             // Start with the first element

foreach (int n in numbers)
{
    if (n > max)
    {
        max = n;
    }
}

Console.WriteLine($"Maximum: {max}");
```

---

### Exercise 5 — Word Lengths

Given a list of words, print each word and its length.

**Expected output:**
```
Hello → 5 characters
World → 5 characters
C# → 2 characters
Programming → 11 characters
```

**Solution:**
```csharp
string[] words = { "Hello", "World", "C#", "Programming" };

foreach (string word in words)
{
    Console.WriteLine($"{word} → {word.Length} characters");
}
```

---

### Exercise 6 — Print Even Numbers Only

From an array, print only the even numbers.

**Expected output for `{ 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 }`:**
```
2 4 6 8 10
```

**Solution:**
```csharp
int[] numbers = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

foreach (int n in numbers)
{
    if (n % 2 == 0)                    // Is n even?
    {
        Console.Write($"{n} ");
    }
}
Console.WriteLine();
```

---

### Exercise 7 — Reverse String Using foreach

Reverse a string by iterating it and building a new string character by character.

**Expected output for `"CSharp"`:**
```
Reversed: prahSC
```

**Solution:**
```csharp
string original = "CSharp";
string reversed = "";              // Start with empty string

foreach (char c in original)
{
    reversed = c + reversed;       // Prepend each character (adds to front)
}

Console.WriteLine($"Reversed: {reversed}");
```

---

### Exercise 8 — Check All Positive

Check whether all numbers in an array are positive.

**Expected output for `{ 3, 7, 2, 9, 1 }`:**
```
All numbers are positive: True
```

**Solution:**
```csharp
int[] numbers = { 3, 7, 2, 9, 1 };
bool allPositive = true;           // Assume true until proven otherwise

foreach (int n in numbers)
{
    if (n <= 0)
    {
        allPositive = false;
        break;                     // No need to check further
    }
}

Console.WriteLine($"All numbers are positive: {allPositive}");
```

---

## Challenge Section

**Challenge 1:** Given a list of student names and a separate list of their scores (same order), use two arrays and a `for` loop (not `foreach`) to print each student's name and score. Then refactor to combine them into a single structure using a `List` of tuples `(string Name, int Score)` and use `foreach`.

**Challenge 2:** Given a sentence as a string, count the frequency of each letter (case-insensitive). Use a dictionary to store letter → count. Iterate with foreach.

**Challenge 3:** Given two arrays of integers, find all numbers that appear in both arrays. Print the common elements. Use nested foreach loops.

---

## Key Takeaways

- `foreach` iterates every element in a collection without needing an index variable.
- The loop variable is read-only — you cannot modify it or add/remove items from the collection during iteration.
- `foreach` works on anything that implements `IEnumerable<T>`: arrays, lists, strings, dictionaries, and more.
- Strings can be iterated character by character with `foreach (char c in myString)`.
- Use `foreach` when you need every element in order and do not need the index.
- Use `for` when you need the index, need to skip elements non-linearly, or need to modify elements.
- Internally, `foreach` uses an enumerator (cursor) that moves through the collection one item at a time.
- Nested `foreach` loops work naturally for multi-dimensional or jagged collections.
