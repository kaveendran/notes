# List<T> — The Resizable Collection

## The Problem With Arrays

Arrays are powerful, but they have one major limitation: **fixed size**. Once you create an array of length 5, it holds exactly 5 elements — no more, no less.

```csharp
int[] scores = new int[5];   // Exactly 5 slots. What if you need a 6th?
```

What happens in real applications?
- A shopping cart where users add and remove items freely.
- A to-do list where the number of tasks changes constantly.
- A chat application where messages arrive at any time.

For all of these, you need a collection that **grows and shrinks automatically**. That is `List<T>`.

---

## Real-World Analogy

An **array** is like a fixed-size parking garage with numbered spots. You book exactly 10 spots. You cannot park an 11th car.

A **List** is like a shopping bag. You throw items in, take items out, and the bag stretches to hold whatever you put in it. No need to decide the size upfront.

---

## What Is List<T>?

`List<T>` is a **generic class** in C#'s standard library. The `<T>` means you specify the type of items it holds:

```
List<int>     — a list of integers
List<string>  — a list of strings
List<double>  — a list of doubles
```

Internally, `List<T>` uses an array, but it manages the resizing automatically. When you add too many items, it silently creates a bigger internal array and copies everything over. You never need to worry about this.

---

## Creating a List

You need `using System.Collections.Generic;` at the top of your file (though in modern .NET projects this is already included by default via global usings):

**Empty list, then populate:**
```csharp
var fruits = new List<string>();   // Empty list of strings
```

**Initialise with values:**
```csharp
var fruits = new List<string> { "Apple", "Banana", "Cherry" };
```

---

## Core Operations

### Add — Append to the End

```csharp
var fruits = new List<string> { "Apple", "Banana" };
fruits.Add("Cherry");
fruits.Add("Date");

// List now: Apple, Banana, Cherry, Date
Console.WriteLine(fruits.Count);     // 4 (use Count, not Length, for lists)
```

### Remove — Remove by Value

```csharp
fruits.Remove("Banana");             // Removes the FIRST occurrence of "Banana"
// Returns true if found and removed, false otherwise
```

### RemoveAt — Remove by Index

```csharp
fruits.RemoveAt(0);                  // Removes the element at index 0
```

### Insert — Insert at a Specific Position

```csharp
fruits.Insert(1, "Mango");           // Insert "Mango" at index 1 (shifts everything right)
```

### Clear — Remove All Elements

```csharp
fruits.Clear();                      // Empty list; Count becomes 0
```

---

## Reading and Checking

```csharp
var colours = new List<string> { "Red", "Green", "Blue", "Red" };

// Access by index (just like arrays)
Console.WriteLine(colours[0]);       // Red
Console.WriteLine(colours[2]);       // Blue

// Count of elements
Console.WriteLine(colours.Count);    // 4

// Check if value exists
Console.WriteLine(colours.Contains("Green"));    // True
Console.WriteLine(colours.Contains("Yellow"));   // False

// Find the index of a value
Console.WriteLine(colours.IndexOf("Blue"));      // 2
Console.WriteLine(colours.IndexOf("Purple"));    // -1 (not found)

// Last index of a value (useful for duplicates)
Console.WriteLine(colours.LastIndexOf("Red"));   // 3
```

---

## Sorting a List

```csharp
var numbers = new List<int> { 5, 2, 8, 1, 9, 3 };

numbers.Sort();                                    // Sorts in place, ascending
Console.WriteLine(string.Join(", ", numbers));     // 1, 2, 3, 5, 8, 9

numbers.Reverse();                                 // Reverses in place
Console.WriteLine(string.Join(", ", numbers));     // 9, 8, 5, 3, 2, 1
```

---

## Iterating a List

`foreach` is the most natural way to iterate:

```csharp
var tasks = new List<string> { "Write code", "Run tests", "Deploy", "Review PR" };

foreach (string task in tasks)
{
    Console.WriteLine($"- {task}");
}
```

You can also use a `for` loop with index:

```csharp
for (int i = 0; i < tasks.Count; i++)
{
    Console.WriteLine($"{i + 1}. {tasks[i]}");
}
```

**Important:** Do not use `foreach` to add or remove items during iteration — it will throw an `InvalidOperationException`. If you need to modify while iterating, iterate backwards with a `for` loop or collect items to remove first.

---

## Converting Array ↔ List

```csharp
// Array to List
int[] array = { 1, 2, 3, 4, 5 };
List<int> list = new List<int>(array);         // Pass array to constructor
// OR:
List<int> list2 = array.ToList();              // Extension method (using System.Linq)

// List to Array
List<int> myList = new List<int> { 10, 20, 30 };
int[] myArray = myList.ToArray();
```

---

## List vs Array — When to Use Each

| Feature            | Array              | List<T>                     |
|--------------------|--------------------|-----------------------------|
| Size               | Fixed at creation  | Dynamic (grows/shrinks)     |
| Performance        | Slightly faster    | Negligible overhead         |
| When you know size | Preferred          | Possible but unnecessary    |
| Adding/removing    | Not supported      | First-class operations      |
| Memory             | Slightly less      | Has some overhead           |
| Indexing           | `arr[i]`           | `list[i]`                   |
| Length/Count       | `.Length`          | `.Count`                    |

**Rule of thumb:** Use `List<T>` by default for collections that might change. Use arrays when the size is fixed and performance is critical.

---

## AddRange — Adding Multiple Items at Once

```csharp
var list = new List<int> { 1, 2, 3 };
int[] extra = { 4, 5, 6 };

list.AddRange(extra);                            // Adds all elements from extra

Console.WriteLine(string.Join(", ", list));      // 1, 2, 3, 4, 5, 6
```

---

## List of Custom Objects

Lists work with any type, including your own objects:

```csharp
record Student(string Name, int Grade);

var students = new List<Student>
{
    new Student("Alice", 92),
    new Student("Bob", 78),
    new Student("Charlie", 85),
    new Student("Diana", 96)
};

foreach (Student student in students)
{
    Console.WriteLine($"{student.Name}: {student.Grade}");
}

// Find student by name
Student? found = null;
foreach (Student s in students)
{
    if (s.Name == "Charlie")
    {
        found = s;
        break;
    }
}

Console.WriteLine(found != null ? $"Found: {found.Name}, {found.Grade}" : "Not found.");
```

---

## Worked Example: Simple Todo List

```csharp
var todos = new List<string>();
bool running = true;

// Simulate user actions
string[] commands = { "add Buy milk", "add Learn C#", "add Exercise", "list",
                      "done 0", "list", "quit" };
int cmdIndex = 0;

while (running && cmdIndex < commands.Length)
{
    string command = commands[cmdIndex++];
    string[] parts = command.Split(' ', 2);  // Split into max 2 parts
    string action = parts[0];
    string argument = parts.Length > 1 ? parts[1] : "";

    switch (action)
    {
        case "add":
            todos.Add(argument);
            Console.WriteLine($"Added: {argument}");
            break;

        case "list":
            if (todos.Count == 0)
            {
                Console.WriteLine("No tasks.");
            }
            else
            {
                for (int i = 0; i < todos.Count; i++)
                    Console.WriteLine($"  {i}. {todos[i]}");
            }
            break;

        case "done":
            if (int.TryParse(argument, out int index) && index >= 0 && index < todos.Count)
            {
                Console.WriteLine($"Completed: {todos[index]}");
                todos.RemoveAt(index);
            }
            break;

        case "quit":
            running = false;
            break;
    }
}
```

---

## Try It Exercises

---

### Exercise 1 — Build and Display

Create a list of 5 city names. Print them numbered from 1.

**Solution:**
```csharp
var cities = new List<string> { "London", "Paris", "Tokyo", "Sydney", "New York" };

for (int i = 0; i < cities.Count; i++)
{
    Console.WriteLine($"{i + 1}. {cities[i]}");
}
```

---

### Exercise 2 — Dynamic Shopping Cart

Start with an empty cart. Add 3 items, remove 1, then print the final cart.

**Solution:**
```csharp
var cart = new List<string>();

cart.Add("Bread");
cart.Add("Milk");
cart.Add("Eggs");

Console.WriteLine($"Cart has {cart.Count} items.");

cart.Remove("Milk");

Console.WriteLine("Final cart:");
foreach (string item in cart)
{
    Console.WriteLine($"  - {item}");
}
```

---

### Exercise 3 — Sum a List

Sum all integers in a list.

**Solution:**
```csharp
var numbers = new List<int> { 10, 25, 5, 40, 15, 30 };
int sum = 0;

foreach (int n in numbers)
{
    sum += n;
}

Console.WriteLine($"Sum: {sum}");     // Output: Sum: 125
```

---

### Exercise 4 — Remove Duplicates

Given a list with duplicates, create a new list with only unique values.

**Expected output for `{ 1, 2, 2, 3, 4, 3, 5 }`:**
```
Unique: 1, 2, 3, 4, 5
```

**Solution:**
```csharp
var withDuplicates = new List<int> { 1, 2, 2, 3, 4, 3, 5 };
var unique = new List<int>();

foreach (int n in withDuplicates)
{
    if (!unique.Contains(n))         // Only add if not already in the unique list
    {
        unique.Add(n);
    }
}

Console.WriteLine("Unique: " + string.Join(", ", unique));
```

---

### Exercise 5 — Sort Names

Sort a list of names alphabetically and print them.

**Solution:**
```csharp
var names = new List<string> { "Charlie", "Alice", "Eve", "Bob", "Diana" };
names.Sort();

foreach (string name in names)
{
    Console.WriteLine(name);
}
```

---

### Exercise 6 — Grade Tracker

Store grades for a student. Calculate their average.

**Solution:**
```csharp
var grades = new List<int> { 85, 92, 78, 95, 88, 76, 91 };

int total = 0;
foreach (int grade in grades) total += grade;

double average = (double)total / grades.Count;
Console.WriteLine($"Grades: {string.Join(", ", grades)}");
Console.WriteLine($"Average: {average:F1}");
Console.WriteLine($"Highest: {grades.Max()}");    // List has LINQ extensions
Console.WriteLine($"Lowest:  {grades.Min()}");
```

---

### Exercise 7 — Remove Negatives

From a list of numbers, remove all negative values.

**Solution:**
```csharp
var numbers = new List<int> { 5, -3, 8, -1, 0, -7, 12, 4 };

// Collect indices to remove first (cannot modify while iterating forward)
var toRemove = new List<int>();
for (int i = 0; i < numbers.Count; i++)
{
    if (numbers[i] < 0)
    {
        toRemove.Add(i);
    }
}

// Remove in reverse order so indices do not shift
for (int i = toRemove.Count - 1; i >= 0; i--)
{
    numbers.RemoveAt(toRemove[i]);
}

Console.WriteLine(string.Join(", ", numbers));    // 5, 8, 0, 12, 4
```

---

### Exercise 8 — Inventory Manager

A warehouse tracks items by name and quantity. Add items, print inventory.

**Solution:**
```csharp
record Item(string Name, int Quantity);

var inventory = new List<Item>
{
    new Item("Widget A", 50),
    new Item("Widget B", 30),
    new Item("Widget C", 75)
};

inventory.Add(new Item("Widget D", 20));

Console.WriteLine("=== Inventory ===");
int totalItems = 0;

foreach (Item item in inventory)
{
    Console.WriteLine($"{item.Name}: {item.Quantity} units");
    totalItems += item.Quantity;
}

Console.WriteLine($"\nTotal items: {totalItems}");
```

---

### Exercise 9 — Find All Passing Scores

Filter a list of scores, keeping only those 60 and above.

**Solution:**
```csharp
var allScores = new List<int> { 55, 72, 48, 90, 63, 38, 81, 59, 77 };
var passing = new List<int>();

foreach (int score in allScores)
{
    if (score >= 60)
    {
        passing.Add(score);
    }
}

Console.WriteLine($"Passing scores: {string.Join(", ", passing)}");
Console.WriteLine($"Pass rate: {(double)passing.Count / allScores.Count:P0}");
```

---

### Exercise 10 — Convert Array to List, Process, Back to Array

Start with an array, convert to list, add items, convert back.

**Solution:**
```csharp
int[] original = { 10, 20, 30 };
List<int> list = new List<int>(original);

list.Add(40);
list.Add(50);
list.Insert(0, 5);                // Insert at beginning

int[] result = list.ToArray();
Console.WriteLine(string.Join(", ", result));     // 5, 10, 20, 30, 40, 50
```

---

### Exercise 11 — Student Leaderboard

Store students (name + score), sort by score descending, print top 3.

**Solution:**
```csharp
record Student(string Name, int Score);

var students = new List<Student>
{
    new Student("Alice", 88),
    new Student("Bob", 95),
    new Student("Charlie", 72),
    new Student("Diana", 91),
    new Student("Eve", 85)
};

// Sort by score descending
students.Sort((a, b) => b.Score.CompareTo(a.Score));  // Lambda comparator

Console.WriteLine("=== Top 3 Leaderboard ===");
for (int i = 0; i < Math.Min(3, students.Count); i++)
{
    Console.WriteLine($"{i + 1}. {students[i].Name}: {students[i].Score}");
}
```

---

### Exercise 12 — List Statistics

Given a list of numbers, print min, max, sum, average, and count.

**Solution:**
```csharp
var data = new List<double> { 3.5, 7.2, 1.1, 8.9, 4.6, 6.3, 2.8 };

double min = data[0], max = data[0], sum = 0;

foreach (double d in data)
{
    if (d < min) min = d;
    if (d > max) max = d;
    sum += d;
}

Console.WriteLine($"Count:   {data.Count}");
Console.WriteLine($"Sum:     {sum:F2}");
Console.WriteLine($"Average: {sum / data.Count:F2}");
Console.WriteLine($"Min:     {min:F2}");
Console.WriteLine($"Max:     {max:F2}");
```

---

## Challenge Section

**Challenge 1:** Implement a simple stack using `List<T>`. Write `Push`, `Pop`, and `Peek` methods. Push adds to the end; Pop removes from the end; Peek looks at the end without removing.

**Challenge 2:** Write a method that takes two `List<int>` collections and returns a new list containing only the elements that appear in both (the intersection). Do not use LINQ.

**Challenge 3:** Build a simple in-memory contact book. Each contact has a name and phone number (a record). Support: add contact, remove by name, search by name, list all contacts.

---

## Key Takeaways

- `List<T>` is a dynamically resizable collection — you do not need to specify size at creation.
- Use `Count` (not `Length`) to get the number of elements.
- `Add` appends to the end; `Insert` places at a specific index; `Remove` removes by value; `RemoveAt` removes by index.
- `Contains` checks if a value is present; `IndexOf` returns its position.
- `Sort` and `Reverse` modify the list in place.
- Do not add or remove items with `foreach` — use a backwards `for` loop or collect items to remove first.
- `AddRange` adds all items from another collection at once.
- Convert array to list with `new List<T>(array)` or `.ToList()`. Convert back with `.ToArray()`.
- Lists work with any type, including custom classes and records.
- Lists have a small overhead vs arrays, but for most applications the flexibility is worth it.
