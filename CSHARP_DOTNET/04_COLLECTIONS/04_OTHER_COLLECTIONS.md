# Other Collections — Stack, Queue, HashSet, and More

## Why So Many Collection Types?

`List<T>` and `Dictionary<TKey, TValue>` cover most everyday needs. But C# provides more specialised collections, each optimised for a specific pattern of use. Choosing the right collection makes your code both clearer (it communicates intent) and more efficient (the right data structure for the job).

Think of it like kitchen tools: a spatula, a whisk, and a ladle are all "cooking tools," but each is designed for a specific task. Using the wrong one works but feels awkward.

---

## Stack<T> — Last In, First Out (LIFO)

### Real-World Analogy: A Stack of Plates

Imagine washing up after a dinner party. You stack clean plates on top of each other. When you need a plate:
- You take from the **top** (the last one you put on).
- You cannot take from the middle or bottom without moving things.

**Last In, First Out** — the last plate placed is the first one taken.

### When to Use Stack

- Undo/redo history in a text editor
- Browser back button (pages visited)
- Call stack when a program executes
- Expression evaluation (calculators)
- Depth-first search algorithms

### Stack Operations

```csharp
var stack = new Stack<string>();

// Push — add to the TOP
stack.Push("Page 1");     // Stack: [Page 1]
stack.Push("Page 2");     // Stack: [Page 2, Page 1]
stack.Push("Page 3");     // Stack: [Page 3, Page 2, Page 1]

// Peek — look at the top WITHOUT removing it
Console.WriteLine(stack.Peek());     // Output: Page 3 (still in stack)
Console.WriteLine($"Count: {stack.Count}");     // Count: 3

// Pop — remove and return the TOP item
string page = stack.Pop();           // Returns "Page 3"
Console.WriteLine($"Popped: {page}");  // Output: Popped: Page 3
Console.WriteLine($"Count: {stack.Count}");     // Count: 2

// Pop again
Console.WriteLine(stack.Pop());    // Page 2
Console.WriteLine(stack.Pop());    // Page 1
```

### Stack Example: Undo History

```csharp
var undoStack = new Stack<string>();     // Each entry is a description of an action
var text = "Hello";

// User performs actions
undoStack.Push($"Typed: {text}");

text += " World";
undoStack.Push($"Typed: World");

text = text.ToUpper();
undoStack.Push($"Applied UPPERCASE");

Console.WriteLine($"Current text: {text}");      // HELLO WORLD
Console.WriteLine($"Undo history ({undoStack.Count} steps):");

// Undo: pop actions off in reverse order
while (undoStack.Count > 0)
{
    Console.WriteLine($"  Undoing: {undoStack.Pop()}");
}
```

### Stack Example: Bracket Matching

A classic use of stacks — check if brackets are balanced in code:

```csharp
static bool AreBracketsBalanced(string expression)
{
    var stack = new Stack<char>();

    foreach (char c in expression)
    {
        if (c == '(' || c == '[' || c == '{')
        {
            stack.Push(c);                    // Opening bracket — push it
        }
        else if (c == ')' || c == ']' || c == '}')
        {
            if (stack.Count == 0) return false;   // Closing with nothing open

            char top = stack.Pop();           // Get the last opened bracket

            // Does the closing bracket match the opening one?
            if ((c == ')' && top != '(') ||
                (c == ']' && top != '[') ||
                (c == '}' && top != '{'))
            {
                return false;
            }
        }
    }

    return stack.Count == 0;              // True if all brackets were closed
}

Console.WriteLine(AreBracketsBalanced("(a + [b * {c}])"));  // True
Console.WriteLine(AreBracketsBalanced("(a + [b)"));          // False
Console.WriteLine(AreBracketsBalanced("{unclosed"));          // False
```

---

## Queue<T> — First In, First Out (FIFO)

### Real-World Analogy: Queue at a Supermarket

A line of shoppers at a checkout. The first person to join the queue is the first to be served. No cutting in line.

**First In, First Out** — the first item added is the first one removed.

### When to Use Queue

- Print job spooler (documents print in the order received)
- Task scheduling (process jobs as they arrive)
- Breadth-first search algorithms
- Message queues (process messages in order)
- Server request handling

### Queue Operations

```csharp
var printQueue = new Queue<string>();

// Enqueue — add to the BACK
printQueue.Enqueue("Document A");       // Queue: [A]
printQueue.Enqueue("Document B");       // Queue: [A, B]
printQueue.Enqueue("Document C");       // Queue: [A, B, C]

// Peek — look at the FRONT without removing
Console.WriteLine(printQueue.Peek());   // Output: Document A (still in queue)

// Dequeue — remove and return from the FRONT
string next = printQueue.Dequeue();
Console.WriteLine($"Printing: {next}");   // Output: Printing: Document A

Console.WriteLine(printQueue.Dequeue()); // Document B
Console.WriteLine(printQueue.Dequeue()); // Document C
```

### Queue Example: Simulating a Support Ticket System

```csharp
var ticketQueue = new Queue<string>();

// Customers arrive and are queued
ticketQueue.Enqueue("Ticket #001 - Alice: Cannot log in");
ticketQueue.Enqueue("Ticket #002 - Bob: Billing issue");
ticketQueue.Enqueue("Ticket #003 - Charlie: Feature request");
ticketQueue.Enqueue("Ticket #004 - Diana: System crash");

Console.WriteLine($"Tickets waiting: {ticketQueue.Count}");

// Support agent processes tickets one at a time
while (ticketQueue.Count > 0)
{
    string ticket = ticketQueue.Dequeue();     // Take the oldest ticket
    Console.WriteLine($"Processing: {ticket}");
}
```

---

## Stack vs Queue — Visual Comparison

```
STACK (plates)       QUEUE (line of people)
┌────────────┐      Front ──────────────── Back
│  [Top] C   │      [1st] A → B → C → D [Last]
│         B  │
│ [Bot] A    │      Dequeue removes A          Enqueue adds D
└────────────┘      
Pop removes C
Push adds D on top
```

---

## HashSet<T> — Unique Items, No Duplicates

### Real-World Analogy: A Guest List

When organising an event, you have a guest list. Each person can only be on the list once — no duplicate entries. You do not care about the order of the names; you just care whether someone is on the list or not.

A `HashSet<T>` is a collection that automatically:
- Ignores duplicates (adding the same item twice is silently ignored).
- Provides extremely fast "is this item in the set?" checks.
- Does not guarantee any order.

### When to Use HashSet

- Removing duplicates from a list
- Checking membership quickly
- Set operations: union, intersection, difference
- Tracking visited items in a search algorithm

### HashSet Operations

```csharp
var tags = new HashSet<string>();

// Add — duplicates are silently ignored (returns false if already present)
tags.Add("C#");
tags.Add("programming");
tags.Add("C#");         // Duplicate — ignored, no error
tags.Add(".NET");

Console.WriteLine($"Unique tags: {tags.Count}");  // 3, not 4

foreach (string tag in tags)
{
    Console.Write($"#{tag} ");    // Order is not guaranteed
}
Console.WriteLine();

// Contains — very fast lookup
Console.WriteLine(tags.Contains("C#"));          // True
Console.WriteLine(tags.Contains("JavaScript"));  // False

// Remove
tags.Remove("programming");
Console.WriteLine($"Count after remove: {tags.Count}");  // 2
```

### Set Operations

```csharp
var setA = new HashSet<int> { 1, 2, 3, 4, 5 };
var setB = new HashSet<int> { 3, 4, 5, 6, 7 };

// Union — all elements from both (no duplicates)
var union = new HashSet<int>(setA);
union.UnionWith(setB);
Console.WriteLine("Union: " + string.Join(", ", union));           // 1, 2, 3, 4, 5, 6, 7

// Intersection — only elements in BOTH
var intersection = new HashSet<int>(setA);
intersection.IntersectWith(setB);
Console.WriteLine("Intersection: " + string.Join(", ", intersection));   // 3, 4, 5

// Difference — elements in A but NOT in B
var difference = new HashSet<int>(setA);
difference.ExceptWith(setB);
Console.WriteLine("Difference A-B: " + string.Join(", ", difference));  // 1, 2
```

### HashSet Example: Remove Duplicates

```csharp
var wordsWithDuplicates = new List<string>
{
    "apple", "banana", "apple", "cherry", "banana", "date"
};

var uniqueWords = new HashSet<string>(wordsWithDuplicates);   // Deduplicated automatically

Console.WriteLine($"Original count: {wordsWithDuplicates.Count}");  // 6
Console.WriteLine($"Unique count:   {uniqueWords.Count}");           // 4
```

---

## SortedDictionary<TKey, TValue> — Always Ordered

A `SortedDictionary` is like a `Dictionary`, but its keys are always sorted in ascending order. Useful when you need to iterate over entries in a predictable sequence.

```csharp
var sortedScores = new SortedDictionary<string, int>
{
    { "Charlie", 85 },
    { "Alice", 92 },          // Added in random order...
    { "Eve", 78 },
    { "Bob", 88 },
    { "Diana", 91 }
};

// Iteration is always alphabetical by key
foreach (var entry in sortedScores)
{
    Console.WriteLine($"{entry.Key}: {entry.Value}");
}
```

**Output (always sorted by name):**
```
Alice: 92
Bob: 88
Charlie: 85
Diana: 91
Eve: 78
```

**When to use it vs Dictionary:**
- Use `Dictionary` when insertion and lookup speed are the priority and order does not matter.
- Use `SortedDictionary` when you need entries in a consistent order and can afford a small performance cost.

---

## LinkedList<T> — Concept Only

A `LinkedList` stores elements in a chain. Each element (called a **node**) knows only about the one before and after it. Unlike arrays and lists, elements are not stored in a contiguous block of memory.

Think of a **chain of paper clips**: each clip connects to the next and previous clip. To add a clip anywhere in the middle, you just unhook two adjacent clips and hook in the new one. Very fast insertion/deletion anywhere, but slow random access (you must walk the chain from one end to find a specific clip).

```csharp
var chain = new LinkedList<string>();

chain.AddLast("A");
chain.AddLast("C");
chain.AddFirst("Z");                    // Add to the beginning

// Add "B" before "C"
LinkedListNode<string>? nodeC = chain.Find("C");
if (nodeC != null) chain.AddBefore(nodeC, "B");

foreach (string item in chain)
{
    Console.Write($"{item} → ");
}
// Output: Z → A → B → C →
```

In practice, `LinkedList<T>` is rarely used in everyday C# code. `List<T>` handles most scenarios better. LinkedList shines in very specific scenarios requiring many insertions at the beginning or middle of a large sequence.

---

## Understanding the Interfaces

These collection types all implement common interfaces, which is why they all work with `foreach`:

### IEnumerable<T>

The most basic: "you can iterate me." All collections in C# implement this. It is the only requirement for `foreach` to work.

```csharp
// This works on ANY collection because they all implement IEnumerable<T>
static void PrintAll<T>(IEnumerable<T> collection)
{
    foreach (T item in collection)
    {
        Console.Write($"{item} ");
    }
    Console.WriteLine();
}

PrintAll(new int[] { 1, 2, 3 });                            // Array
PrintAll(new List<string> { "a", "b", "c" });               // List
PrintAll(new HashSet<double> { 1.1, 2.2, 3.3 });            // HashSet
PrintAll(new Queue<bool> { true, false, true });             // Queue
```

### ICollection<T>

Extends `IEnumerable<T>` with: `Count`, `Add`, `Remove`, `Contains`, `Clear`. Almost all collections implement this.

### IList<T>

Extends `ICollection<T>` with: index access `[i]`, `Insert`, `RemoveAt`, `IndexOf`. Implemented by `List<T>` and arrays (partially).

```
IEnumerable<T>
     └── ICollection<T>
               └── IList<T>
                        └── List<T>, T[]
```

**Why does this matter?** When writing methods that accept collections, use the most general interface that meets your needs:

```csharp
// Bad — forces caller to use exactly List<string>
static void PrintNames(List<string> names) { ... }

// Good — accepts any collection (array, list, hashset, etc.)
static void PrintNames(IEnumerable<string> names) { ... }
```

---

## Choosing the Right Collection — Quick Reference

| Collection          | Ordered? | Unique? | Best For                               |
|---------------------|----------|---------|----------------------------------------|
| `Array`             | Yes      | No      | Fixed-size, performance-critical code  |
| `List<T>`           | Yes      | No      | General purpose, dynamic sizing        |
| `Stack<T>`          | LIFO     | No      | Undo, depth-first search, parsing      |
| `Queue<T>`          | FIFO     | No      | Task scheduling, breadth-first search  |
| `HashSet<T>`        | No       | Yes     | Uniqueness enforcement, set operations |
| `Dictionary<K,V>`   | No       | Keys    | Key-value lookup, counting, grouping   |
| `SortedDictionary`  | By key   | Keys    | Ordered key-value pairs                |
| `LinkedList<T>`     | By link  | No      | Frequent mid-collection insertions     |

---

## Try It Exercises

---

### Exercise 1 — Stack: Reverse a String

Use a stack to reverse a string.

**Expected output for `"Hello"`:**
```
Reversed: olleH
```

**Solution:**
```csharp
string input = "Hello";
var stack = new Stack<char>();

foreach (char c in input)
{
    stack.Push(c);                     // Push each character
}

string reversed = "";
while (stack.Count > 0)
{
    reversed += stack.Pop();           // Pop in reverse order
}

Console.WriteLine($"Reversed: {reversed}");
```

---

### Exercise 2 — Queue: Print Queue Simulator

Simulate a printer that processes 5 documents in order.

**Solution:**
```csharp
var printQueue = new Queue<string>();

for (int i = 1; i <= 5; i++)
{
    string doc = $"Document_{i:D2}.pdf";
    printQueue.Enqueue(doc);
    Console.WriteLine($"Queued: {doc}");
}

Console.WriteLine("\nPrinting...");
while (printQueue.Count > 0)
{
    Console.WriteLine($"Printed: {printQueue.Dequeue()}");
}
```

---

### Exercise 3 — HashSet: Find Unique Words

Count unique words in a sentence.

**Solution:**
```csharp
string sentence = "to be or not to be that is the question to be";
string[] words = sentence.Split(' ');

var uniqueWords = new HashSet<string>(words);   // HashSet removes duplicates

Console.WriteLine($"Total words: {words.Length}");
Console.WriteLine($"Unique words: {uniqueWords.Count}");
Console.WriteLine("Unique: " + string.Join(", ", uniqueWords));
```

---

### Exercise 4 — HashSet: Common Elements

Find elements present in both arrays.

**Solution:**
```csharp
var setA = new HashSet<int> { 1, 2, 3, 4, 5, 6 };
var setB = new HashSet<int> { 4, 5, 6, 7, 8, 9 };

var common = new HashSet<int>(setA);
common.IntersectWith(setB);

Console.WriteLine("Common elements: " + string.Join(", ", common));   // 4, 5, 6
```

---

### Exercise 5 — SortedDictionary: Alphabetical Phone Book

Create a phone book and print it alphabetically.

**Solution:**
```csharp
var phonebook = new SortedDictionary<string, string>
{
    { "Zara", "555-0001" },
    { "Alice", "555-0002" },
    { "Mike", "555-0003" },
    { "Bob", "555-0004" }
};

foreach (var entry in phonebook)     // Always alphabetical
{
    Console.WriteLine($"{entry.Key,-10} {entry.Value}");   // -10 = left-aligned, 10 wide
}
```

---

### Exercise 6 — Stack: Check Palindrome

Use a stack to check if a word is a palindrome.

**Solution:**
```csharp
Console.WriteLine(IsPalindrome("racecar"));    // True
Console.WriteLine(IsPalindrome("hello"));      // False

static bool IsPalindrome(string word)
{
    var stack = new Stack<char>();

    foreach (char c in word)
        stack.Push(c);

    foreach (char c in word)
    {
        if (stack.Pop() != c)
            return false;
    }
    return true;
}
```

---

### Exercise 7 — Queue: Round-Robin Task Scheduler

Simulate a round-robin scheduler: dequeue a task, do some work, then re-enqueue if not done.

**Solution:**
```csharp
var tasks = new Queue<(string Name, int RoundsLeft)>();
tasks.Enqueue(("Task A", 3));
tasks.Enqueue(("Task B", 1));
tasks.Enqueue(("Task C", 2));

int round = 0;
while (tasks.Count > 0)
{
    round++;
    var (name, roundsLeft) = tasks.Dequeue();
    Console.WriteLine($"Round {round}: Running {name} ({roundsLeft} round(s) left)");

    if (roundsLeft > 1)
        tasks.Enqueue((name, roundsLeft - 1));  // Re-queue with one less round
    else
        Console.WriteLine($"  {name} completed.");
}
```

---

### Exercise 8 — IEnumerable Method

Write a method `PrintAll` that accepts `IEnumerable<int>` and works with any collection type.

**Solution:**
```csharp
PrintAll(new int[] { 1, 2, 3 });
PrintAll(new List<int> { 4, 5, 6 });
PrintAll(new HashSet<int> { 7, 8, 9 });
PrintAll(new Stack<int>(new[] { 10, 11, 12 }));

static void PrintAll(IEnumerable<int> collection)
{
    Console.Write("[ ");
    foreach (int item in collection)
    {
        Console.Write($"{item} ");
    }
    Console.WriteLine("]");
}
```

---

## Challenge Section

**Challenge 1:** Implement a simple undo/redo system using two stacks. Actions are pushed onto the undo stack when performed. When undone, they move to the redo stack. When redone, they move back. Print the document state after each operation.

**Challenge 2:** Write a method that finds the first non-repeating character in a string. For `"aabbcdef"`, the answer is `'c'`. Use a `Dictionary` to count and a `Queue` to maintain order.

**Challenge 3:** Given a list of integers, use a `HashSet` to find all pairs `(a, b)` where `a + b` equals a target value. Each pair should be reported only once (i.e., `(3,7)` and `(7,3)` are the same pair).

---

## Key Takeaways

- `Stack<T>` is LIFO: the last item pushed is the first item popped. Use `Push`, `Pop`, `Peek`.
- `Queue<T>` is FIFO: the first item enqueued is the first item dequeued. Use `Enqueue`, `Dequeue`, `Peek`.
- `HashSet<T>` enforces uniqueness and provides fast membership checks. Supports set operations: `UnionWith`, `IntersectWith`, `ExceptWith`.
- `SortedDictionary<TKey, TValue>` keeps entries sorted by key — iteration is always ordered.
- `LinkedList<T>` allows efficient insertions anywhere in the chain, but random access is slow.
- All collections implement `IEnumerable<T>`, which is why `foreach` works universally.
- `ICollection<T>` adds `Count`, `Add`, `Remove`; `IList<T>` adds index access.
- Write methods accepting `IEnumerable<T>` (not `List<T>`) to make them work with any collection type.
- Choose the right collection for the job: it communicates intent and can significantly improve performance.
