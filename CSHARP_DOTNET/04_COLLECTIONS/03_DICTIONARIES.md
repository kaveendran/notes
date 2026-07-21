# Dictionary<TKey, TValue> — Key-Value Lookups

## The Problem: Finding Things Quickly

You have a list of 10,000 students and you want to look up a student by their ID number. With a `List<T>`, you would need to scan every student until you find the right one — potentially checking all 10,000 before finding yours at the end.

What if you could go directly to the student, like finding a word in a real dictionary? You do not read every page — you go straight to "S" and find "Student" in seconds.

That is what a `Dictionary<TKey, TValue>` does.

---

## Real-World Analogy

A physical dictionary maps each **word** to its **definition**:
- "Apple" → "A round fruit that grows on trees."
- "Banana" → "A long, yellow fruit."
- "Cherry" → "A small, round red or dark fruit."

A C# `Dictionary<TKey, TValue>` does the same thing with code:
- The **key** is the word (must be unique).
- The **value** is the definition (can be anything).

You look up a value by providing its key. The lookup is nearly instant regardless of how many entries the dictionary has.

---

## Creating a Dictionary

```csharp
// Empty dictionary
var capitals = new Dictionary<string, string>();

// With initial values
var capitals = new Dictionary<string, string>
{
    { "England", "London" },        // Key: "England", Value: "London"
    { "France", "Paris" },
    { "Japan", "Tokyo" },
    { "Australia", "Canberra" }
};
```

The type declaration `Dictionary<string, string>` means: "keys are strings, values are strings." You can mix types:

```csharp
var scores = new Dictionary<string, int>       // Key: name (string), Value: score (int)
{
    { "Alice", 92 },
    { "Bob", 78 },
    { "Charlie", 85 }
};
```

---

## Adding and Updating Entries

```csharp
var phonebook = new Dictionary<string, string>();

// Add new entries
phonebook["Alice"] = "555-1234";      // Square bracket syntax (also works for update)
phonebook["Bob"] = "555-5678";
phonebook.Add("Charlie", "555-9012"); // .Add() method — throws if key already exists

// Update an existing entry
phonebook["Alice"] = "555-9999";      // Overwrites Alice's old number

Console.WriteLine(phonebook["Alice"]);   // Output: 555-9999
```

**Difference between `Add()` and `[]` assignment:**
- `phonebook.Add("Alice", "123")` — throws `ArgumentException` if "Alice" already exists.
- `phonebook["Alice"] = "123"` — silently overwrites if exists, adds if not. Usually safer.

---

## Reading Entries

```csharp
var ages = new Dictionary<string, int>
{
    { "Alice", 30 },
    { "Bob", 25 },
    { "Charlie", 35 }
};

// Direct access — throws KeyNotFoundException if key does not exist
int aliceAge = ages["Alice"];
Console.WriteLine($"Alice is {aliceAge}");   // Output: Alice is 30

// DANGER: This throws!
// int unknownAge = ages["Diana"];            // KeyNotFoundException
```

---

## TryGetValue — Safe Lookup

Always use `TryGetValue` when you are not sure if the key exists:

```csharp
if (ages.TryGetValue("Diana", out int dianaAge))
{
    Console.WriteLine($"Diana is {dianaAge}");
}
else
{
    Console.WriteLine("Diana is not in the dictionary.");
}
```

`TryGetValue` returns `true` if found (and sets the `out` variable), or `false` if not. No exceptions, no crashing.

---

## ContainsKey and ContainsValue

```csharp
Console.WriteLine(ages.ContainsKey("Alice"));      // True
Console.WriteLine(ages.ContainsKey("Diana"));      // False

Console.WriteLine(ages.ContainsValue(25));         // True (Bob's age)
Console.WriteLine(ages.ContainsValue(99));         // False
```

`ContainsKey` is fast (O(1) — instant). `ContainsValue` is slow (O(n) — scans the whole dictionary). Prefer `ContainsKey` in performance-sensitive code.

---

## Removing Entries

```csharp
ages.Remove("Bob");                         // Remove by key
Console.WriteLine(ages.ContainsKey("Bob")); // False — Bob is gone

ages.Clear();                               // Remove all entries
Console.WriteLine(ages.Count);             // 0
```

---

## Count Property

```csharp
var inventory = new Dictionary<string, int>
{
    { "Apple", 50 },
    { "Banana", 30 },
    { "Cherry", 75 }
};

Console.WriteLine($"Number of items: {inventory.Count}");    // 3
```

---

## Iterating a Dictionary

### Iterating Key-Value Pairs (Most Common)

```csharp
foreach (KeyValuePair<string, int> entry in inventory)
{
    Console.WriteLine($"{entry.Key}: {entry.Value} units");
}
```

Using `var` for cleanliness:

```csharp
foreach (var entry in inventory)
{
    Console.WriteLine($"{entry.Key}: {entry.Value} units");
}
```

### Iterating Keys Only

```csharp
foreach (string key in inventory.Keys)
{
    Console.WriteLine(key);
}
```

### Iterating Values Only

```csharp
foreach (int value in inventory.Values)
{
    Console.WriteLine(value);
}
```

---

## Dictionary Keys Are Unique

A dictionary cannot have two entries with the same key. Attempting to add a duplicate key throws an exception:

```csharp
var dict = new Dictionary<string, int>();
dict.Add("A", 1);
// dict.Add("A", 2);    // THROWS: ArgumentException — key "A" already exists
dict["A"] = 2;           // OK — this OVERWRITES the value
```

---

## Common Use Case: Word Counter

Count how many times each word appears in a sentence:

```csharp
string sentence = "the quick brown fox jumps over the lazy dog the fox";
string[] words = sentence.Split(' ');               // Split into individual words

var wordCount = new Dictionary<string, int>();

foreach (string word in words)
{
    if (wordCount.ContainsKey(word))
    {
        wordCount[word]++;                           // Increment existing count
    }
    else
    {
        wordCount[word] = 1;                        // First occurrence
    }
}

// Print results sorted by count (descending)
var sorted = new List<KeyValuePair<string, int>>(wordCount);
sorted.Sort((a, b) => b.Value.CompareTo(a.Value));

foreach (var pair in sorted)
{
    Console.WriteLine($"{pair.Key}: {pair.Value}");
}
```

**Output:**
```
the: 3
fox: 2
quick: 1
brown: 1
jumps: 1
over: 1
lazy: 1
dog: 1
```

---

## Common Use Case: Simple Caching

Dictionaries are perfect for caching — storing expensive calculations so you do not repeat them:

```csharp
var cache = new Dictionary<int, long>();

long Fibonacci(int n)
{
    if (n <= 1) return n;

    if (cache.ContainsKey(n))         // Already calculated?
        return cache[n];              // Return cached value

    long result = Fibonacci(n - 1) + Fibonacci(n - 2);
    cache[n] = result;                // Store for next time
    return result;
}

Console.WriteLine(Fibonacci(50));     // Instant even for large n because of caching
```

---

## Nested Dictionaries

You can have dictionaries inside dictionaries for multi-level lookups:

```csharp
// Country → City → Population
var populations = new Dictionary<string, Dictionary<string, int>>
{
    {
        "UK", new Dictionary<string, int>
        {
            { "London", 9_000_000 },
            { "Birmingham", 1_100_000 }
        }
    },
    {
        "France", new Dictionary<string, int>
        {
            { "Paris", 2_200_000 },
            { "Lyon", 500_000 }
        }
    }
};

// Two-level lookup
int londonPop = populations["UK"]["London"];
Console.WriteLine($"London population: {londonPop:N0}");    // 9,000,000
```

---

## Try It Exercises

---

### Exercise 1 — Phone Book

Create a phonebook with 4 entries. Look up a name (use TryGetValue) and print the number or "Not found."

**Solution:**
```csharp
var phonebook = new Dictionary<string, string>
{
    { "Alice", "555-0101" },
    { "Bob", "555-0202" },
    { "Charlie", "555-0303" },
    { "Diana", "555-0404" }
};

string lookupName = "Charlie";

if (phonebook.TryGetValue(lookupName, out string? number))
{
    Console.WriteLine($"{lookupName}: {number}");
}
else
{
    Console.WriteLine($"{lookupName} not found.");
}
```

---

### Exercise 2 — Word Frequency Counter

Count the frequency of each character in a word.

**Expected output for `"mississippi"`:**
```
m: 1
i: 4
s: 4
p: 2
```

**Solution:**
```csharp
string word = "mississippi";
var freq = new Dictionary<char, int>();

foreach (char c in word)
{
    if (freq.ContainsKey(c))
        freq[c]++;
    else
        freq[c] = 1;
}

foreach (var pair in freq)
{
    Console.WriteLine($"{pair.Key}: {pair.Value}");
}
```

---

### Exercise 3 — Score Tracker

Track scores for multiple players. Update a score if the player already exists.

**Solution:**
```csharp
var scores = new Dictionary<string, int>();

void AddScore(string player, int points)
{
    if (scores.ContainsKey(player))
        scores[player] += points;
    else
        scores[player] = points;
}

AddScore("Alice", 100);
AddScore("Bob", 150);
AddScore("Alice", 75);      // Alice plays again
AddScore("Charlie", 200);
AddScore("Bob", 50);        // Bob plays again

foreach (var entry in scores)
{
    Console.WriteLine($"{entry.Key}: {entry.Value} points");
}
```

---

### Exercise 4 — Country Capitals

Build a capitals dictionary. Ask for a country (simulate with a variable) and print its capital or "Unknown country."

**Solution:**
```csharp
var capitals = new Dictionary<string, string>
{
    { "England", "London" },
    { "France", "Paris" },
    { "Germany", "Berlin" },
    { "Japan", "Tokyo" },
    { "Brazil", "Brasília" }
};

string country = "Germany";

if (capitals.TryGetValue(country, out string? capital))
    Console.WriteLine($"Capital of {country}: {capital}");
else
    Console.WriteLine($"Unknown country: {country}");
```

---

### Exercise 5 — Inventory

Track a product inventory. Support adding stock and deducting stock.

**Solution:**
```csharp
var inventory = new Dictionary<string, int>
{
    { "Apples", 100 },
    { "Bananas", 60 },
    { "Oranges", 80 }
};

void AddStock(string product, int amount)
{
    if (inventory.ContainsKey(product))
        inventory[product] += amount;
    else
        inventory[product] = amount;
    Console.WriteLine($"Added {amount} {product}. Total: {inventory[product]}");
}

void SellStock(string product, int amount)
{
    if (!inventory.TryGetValue(product, out int stock))
    {
        Console.WriteLine($"{product} not found.");
        return;
    }
    if (stock < amount)
    {
        Console.WriteLine($"Insufficient stock for {product}. Only {stock} available.");
        return;
    }
    inventory[product] -= amount;
    Console.WriteLine($"Sold {amount} {product}. Remaining: {inventory[product]}");
}

AddStock("Apples", 50);
SellStock("Bananas", 20);
SellStock("Bananas", 100);  // Should fail
```

---

### Exercise 6 — Most Frequent Element

Find the most frequently occurring element in an array.

**Solution:**
```csharp
int[] data = { 3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5 };
var frequency = new Dictionary<int, int>();

foreach (int n in data)
{
    if (frequency.ContainsKey(n))
        frequency[n]++;
    else
        frequency[n] = 1;
}

int maxCount = 0;
int mostFrequent = 0;

foreach (var pair in frequency)
{
    if (pair.Value > maxCount)
    {
        maxCount = pair.Value;
        mostFrequent = pair.Key;
    }
}

Console.WriteLine($"Most frequent: {mostFrequent} (appears {maxCount} times)");
```

---

### Exercise 7 — Group Numbers by Remainder

Divide numbers 1-20 into groups based on their remainder when divided by 3.

**Solution:**
```csharp
var groups = new Dictionary<int, List<int>>();

for (int i = 1; i <= 20; i++)
{
    int remainder = i % 3;               // Remainder: 0, 1, or 2

    if (!groups.ContainsKey(remainder))
        groups[remainder] = new List<int>();

    groups[remainder].Add(i);
}

foreach (var group in groups)
{
    Console.WriteLine($"Remainder {group.Key}: {string.Join(", ", group.Value)}");
}
```

---

### Exercise 8 — Anagram Detector

Two words are anagrams if they contain the same characters the same number of times.

**Solution:**
```csharp
Console.WriteLine(AreAnagrams("listen", "silent"));   // True
Console.WriteLine(AreAnagrams("hello", "world"));     // False

static bool AreAnagrams(string word1, string word2)
{
    if (word1.Length != word2.Length) return false;   // Quick check

    var freq = new Dictionary<char, int>();

    // Count each character in word1
    foreach (char c in word1)
    {
        if (freq.ContainsKey(c)) freq[c]++;
        else freq[c] = 1;
    }

    // Subtract counts for word2
    foreach (char c in word2)
    {
        if (!freq.ContainsKey(c)) return false;      // Character not in word1
        freq[c]--;
        if (freq[c] < 0) return false;               // More occurrences than in word1
    }

    // All counts should be zero
    foreach (int count in freq.Values)
        if (count != 0) return false;

    return true;
}
```

---

### Exercise 9 — Two Sum Problem

Given an array of integers and a target, find two numbers that add up to the target. Return their indices.

**Solution:**
```csharp
int[] nums = { 2, 7, 11, 15 };
int target = 9;
var (i, j) = TwoSum(nums, target);
Console.WriteLine($"Indices: {i} and {j}");    // Output: Indices: 0 and 1

static (int, int) TwoSum(int[] nums, int target)
{
    var seen = new Dictionary<int, int>();    // Value → Index

    for (int i = 0; i < nums.Length; i++)
    {
        int complement = target - nums[i];    // What number do we need?

        if (seen.TryGetValue(complement, out int j))
            return (j, i);                    // Found it!

        seen[nums[i]] = i;                    // Remember this value and its index
    }

    return (-1, -1);                          // Not found
}
```

---

### Exercise 10 — Grade Summary

Given a list of student names and grades, use a dictionary to count how many students received each letter grade.

**Solution:**
```csharp
var studentGrades = new Dictionary<string, int>
{
    { "Alice", 92 }, { "Bob", 74 }, { "Charlie", 85 },
    { "Diana", 91 }, { "Eve", 63 }, { "Frank", 78 }
};

var gradeCounts = new Dictionary<string, int>
{
    { "A", 0 }, { "B", 0 }, { "C", 0 }, { "D", 0 }, { "F", 0 }
};

foreach (var student in studentGrades)
{
    string grade = student.Value switch
    {
        >= 90 => "A",
        >= 80 => "B",
        >= 70 => "C",
        >= 60 => "D",
        _     => "F"
    };

    gradeCounts[grade]++;
}

foreach (var grade in gradeCounts)
{
    Console.WriteLine($"{grade.Key}: {grade.Value} student(s)");
}
```

---

## Challenge Section

**Challenge 1:** Implement a simple in-memory cache with an expiry concept. Entries are stored in a `Dictionary<string, (string Value, DateTime Expiry)>`. Write `Set(key, value, expirySeconds)` and `Get(key)` methods that return null if expired.

**Challenge 2:** Write a program that reads a sentence and finds the top 3 most common words. Ignore punctuation and case. Use a dictionary to count words.

**Challenge 3:** Implement a simple symbol table for a calculator. Variables can be defined (`x = 5`) and used in expressions (`x + 3`). Use a dictionary to store variable names and their values. Parse simple expressions like `"x + y"` and evaluate them.

---

## Key Takeaways

- A `Dictionary<TKey, TValue>` maps unique keys to values, like a real dictionary maps words to definitions.
- Key lookup (`dict[key]`) is nearly instant regardless of dictionary size.
- Keys must be unique; adding a duplicate key with `.Add()` throws an exception.
- Use `dict[key] = value` to add or overwrite an entry safely.
- Always use `TryGetValue` to safely look up values when you are unsure the key exists.
- `ContainsKey` checks for a key's existence without retrieving the value.
- `ContainsValue` scans the whole dictionary — use it sparingly.
- Iterate with `foreach (var entry in dict)` where `entry.Key` and `entry.Value` give you access.
- Dictionaries are ideal for counting, grouping, caching, and phone-book-style lookups.
- Keys must be types that support equality comparison — `string`, `int`, `enum` all work well.
