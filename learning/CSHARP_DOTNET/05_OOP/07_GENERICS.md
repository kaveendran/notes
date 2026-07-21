# Generics

## The Problem That Generics Solve

Imagine you need a "stack" data structure — a container where items go in and come out last-in, first-out (like a stack of plates).

You could write a `Stack` class for integers:

```csharp
class IntStack
{
    private int[] _items = new int[100];
    private int _top = -1;

    public void Push(int item) { _items[++_top] = item; }
    public int  Pop()          { return _items[_top--]; }
    public int  Peek()         { return _items[_top]; }
    public bool IsEmpty        => _top == -1;
}
```

But then you need a stack for strings. So you copy-paste and change `int` to `string`:

```csharp
class StringStack
{
    private string[] _items = new string[100];
    // ... exact same code
}
```

And then a stack for `double`, for `DateTime`, for your custom `Product` class...

This is a maintenance nightmare. Bug in one version? Fix it in 10 places.

**Generics** solve this: write the code ONCE using a **type parameter** (like `<T>`). Then use it with any type.

```
"Write once, use with any type."
```

---

## Your First Generic Class

```csharp
// 'T' is a TYPE PARAMETER — a placeholder for the real type
// By convention: T (type), K (key), V (value), TKey, TValue, TItem
// When you use the class, you provide the actual type
class Stack<T>
{
    // The array stores T — whatever type the user specifies
    private T[] _items;
    private int _top;

    public Stack(int capacity = 100)
    {
        _items = new T[capacity]; // Create an array of T
        _top = -1;
    }

    // Push adds a T to the top
    public void Push(T item)
    {
        if (_top >= _items.Length - 1)
            throw new InvalidOperationException("Stack is full.");
        _items[++_top] = item;
    }

    // Pop removes and returns a T from the top
    public T Pop()
    {
        if (IsEmpty) throw new InvalidOperationException("Stack is empty.");
        return _items[_top--];
    }

    // Peek looks at the top without removing
    public T Peek()
    {
        if (IsEmpty) throw new InvalidOperationException("Stack is empty.");
        return _items[_top];
    }

    public bool IsEmpty => _top == -1;
    public int Count => _top + 1;
}
```

Now one class works with ANY type:

```csharp
// Use it with int — T becomes int
Stack<int> intStack = new Stack<int>();
intStack.Push(10);
intStack.Push(20);
intStack.Push(30);
Console.WriteLine(intStack.Pop()); // 30
Console.WriteLine(intStack.Pop()); // 20

// Use it with string — T becomes string
Stack<string> stringStack = new Stack<string>();
stringStack.Push("Hello");
stringStack.Push("World");
Console.WriteLine(stringStack.Pop()); // World
Console.WriteLine(stringStack.Pop()); // Hello

// Use it with a custom class — T becomes Product
class Product { public string Name; public decimal Price; }

Stack<Product> productStack = new Stack<Product>();
productStack.Push(new Product { Name = "Widget", Price = 9.99m });
productStack.Push(new Product { Name = "Gadget", Price = 19.99m });

Product top = productStack.Pop();
Console.WriteLine($"{top.Name}: {top.Price:C}"); // Gadget: $19.99
```

> **What do you think happens?** If you declare `Stack<int> s = new Stack<int>()` and then try `s.Push("hello")`, what happens?
>
> **Answer:** Compile error. The compiler knows `s` only accepts `int` values. You get type safety at compile time — one of generics' biggest advantages.

---

## Generic Methods

You can also make just a single method generic, even in a non-generic class:

```csharp
class Utilities
{
    // 'T' is the type parameter for this method only
    // The method works with any type T
    public static void Swap<T>(ref T a, ref T b)
    {
        T temp = a;
        a = b;
        b = temp;
    }

    // Returns the larger of two values (requires T to support comparison)
    public static T Max<T>(T a, T b) where T : IComparable<T>
    {
        return a.CompareTo(b) >= 0 ? a : b;
    }

    // Print any array
    public static void PrintArray<T>(T[] array)
    {
        Console.Write("[");
        for (int i = 0; i < array.Length; i++)
        {
            Console.Write(array[i]);
            if (i < array.Length - 1) Console.Write(", ");
        }
        Console.WriteLine("]");
    }
}
```

```csharp
// Swap integers
int x = 5, y = 10;
Utilities.Swap(ref x, ref y); // C# infers T = int from the arguments
Console.WriteLine($"x={x}, y={y}"); // x=10, y=5

// Swap strings
string a = "Hello", b = "World";
Utilities.Swap(ref a, ref b);
Console.WriteLine($"a={a}, b={b}"); // a=World, b=Hello

// Max works with any comparable type
Console.WriteLine(Utilities.Max(3, 7));       // 7
Console.WriteLine(Utilities.Max(3.14, 2.72)); // 3.14
Console.WriteLine(Utilities.Max("apple", "banana")); // banana (alphabetical)

// Print any array
int[] nums = { 1, 2, 3, 4, 5 };
Utilities.PrintArray(nums); // [1, 2, 3, 4, 5]

string[] words = { "cat", "dog", "fish" };
Utilities.PrintArray(words); // [cat, dog, fish]
```

---

## Type Constraints

By default, `T` can be ANY type. But sometimes you need to restrict what `T` can be. **Constraints** do this with the `where` keyword.

```csharp
// No constraint — T can be anything
class Box<T>
{
    public T Content { get; set; }
    public Box(T content) { Content = content; }
}

// Constraint: T must implement IComparable<T>
// This means we can call CompareTo() on T values
class SortedPair<T> where T : IComparable<T>
{
    public T Smaller { get; }
    public T Larger { get; }

    public SortedPair(T a, T b)
    {
        // We can call CompareTo because of the constraint
        if (a.CompareTo(b) <= 0)
        {
            Smaller = a; Larger = b;
        }
        else
        {
            Smaller = b; Larger = a;
        }
    }
}

// Constraint: T must be a class (reference type)
class Repository<T> where T : class
{
    private List<T> _items = new List<T>();
    public void Add(T item) { if (item != null) _items.Add(item); } // Can check for null
    public List<T> GetAll() => new List<T>(_items);
}

// Constraint: T must have a parameterless constructor
class Factory<T> where T : new()
{
    public T Create() => new T(); // Can use 'new T()' only with this constraint
}

// Multiple constraints
class SpecialCollection<T> where T : class, IComparable<T>, new()
{
    // T must be: a class AND implement IComparable<T> AND have a parameterless constructor
}
```

### Common Constraints Reference

| Constraint | Meaning |
|---|---|
| `where T : class` | T must be a reference type (class, interface, etc.) |
| `where T : struct` | T must be a value type (int, double, struct) |
| `where T : new()` | T must have a public parameterless constructor |
| `where T : BaseClass` | T must inherit from BaseClass |
| `where T : IInterface` | T must implement IInterface |
| `where T : IComparable<T>` | T must be comparable to itself |
| `where T : notnull` | T cannot be nullable |

---

## Built-In Generic Collections

You've already been using generics! `List<T>`, `Dictionary<K,V>`, etc. are all generic classes.

```csharp
// List<T> — an array that can grow
List<int>    numbers  = new List<int>();
List<string> names    = new List<string>();
List<double> prices   = new List<double>();

numbers.Add(1);
numbers.Add(2);
numbers.Add(3);
Console.WriteLine(numbers.Count); // 3
Console.WriteLine(numbers[1]);    // 2

// Dictionary<TKey, TValue> — key-value pairs
Dictionary<string, int> wordCounts = new Dictionary<string, int>();
wordCounts["hello"] = 5;
wordCounts["world"] = 3;
Console.WriteLine(wordCounts["hello"]); // 5

// Queue<T> — FIFO (first in, first out)
Queue<string> queue = new Queue<string>();
queue.Enqueue("First");
queue.Enqueue("Second");
queue.Enqueue("Third");
Console.WriteLine(queue.Dequeue()); // First
Console.WriteLine(queue.Dequeue()); // Second

// Stack<T> — LIFO (last in, first out) — built-in version
System.Collections.Generic.Stack<int> builtInStack = new System.Collections.Generic.Stack<int>();
builtInStack.Push(10);
builtInStack.Push(20);
Console.WriteLine(builtInStack.Pop()); // 20

// HashSet<T> — unique values, no duplicates
HashSet<string> unique = new HashSet<string>();
unique.Add("apple");
unique.Add("banana");
unique.Add("apple"); // Duplicate — ignored
Console.WriteLine(unique.Count); // 2
```

---

## Generic Pair Class

```csharp
// A Pair holds two values that can be different types
class Pair<TFirst, TSecond>
{
    public TFirst First { get; }
    public TSecond Second { get; }

    public Pair(TFirst first, TSecond second)
    {
        First = first;
        Second = second;
    }

    public override string ToString() => $"({First}, {Second})";

    // Swap returns a new Pair with the items reversed
    // Note: the returned type has the type parameters reversed too!
    public Pair<TSecond, TFirst> Swap()
    {
        return new Pair<TSecond, TFirst>(Second, First);
    }
}
```

```csharp
var pair1 = new Pair<string, int>("Age", 30);
Console.WriteLine(pair1); // (Age, 30)

var pair2 = pair1.Swap(); // Returns Pair<int, string>
Console.WriteLine(pair2); // (30, Age)

var pair3 = new Pair<double, bool>(3.14, true);
Console.WriteLine(pair3); // (3.14, True)

// Pair of pairs
var nested = new Pair<Pair<int, int>, string>(new Pair<int, int>(1, 2), "coordinates");
Console.WriteLine(nested.First); // (1, 2)
```

---

## Generic Interfaces

Interfaces can be generic too:

```csharp
// A generic repository interface — defines what a "repository" can do for any entity type
interface IRepository<T>
{
    void Add(T item);
    T? GetById(int id);
    IEnumerable<T> GetAll();
    void Update(T item);
    bool Delete(int id);
    int Count { get; }
}
```

Now implement it for a specific type:

```csharp
class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }

    public Product(int id, string name, decimal price)
    {
        Id = id; Name = name; Price = price;
    }

    public override string ToString() => $"[{Id}] {Name} ({Price:C})";
}

// In-memory implementation for Product
class ProductRepository : IRepository<Product>
{
    private List<Product> _products = new List<Product>();

    public void Add(Product item)
    {
        _products.Add(item);
        Console.WriteLine($"Added: {item}");
    }

    public Product? GetById(int id)
    {
        return _products.Find(p => p.Id == id);
    }

    public IEnumerable<Product> GetAll()
    {
        return _products.AsReadOnly(); // Return read-only view
    }

    public void Update(Product item)
    {
        int index = _products.FindIndex(p => p.Id == item.Id);
        if (index >= 0)
        {
            _products[index] = item;
            Console.WriteLine($"Updated: {item}");
        }
    }

    public bool Delete(int id)
    {
        var product = GetById(id);
        if (product == null) return false;
        _products.Remove(product);
        Console.WriteLine($"Deleted: {product}");
        return true;
    }

    public int Count => _products.Count;
}
```

```csharp
var repo = new ProductRepository();
repo.Add(new Product(1, "Widget", 9.99m));
repo.Add(new Product(2, "Gadget", 19.99m));
repo.Add(new Product(3, "Doohickey", 4.99m));

Console.WriteLine($"Total products: {repo.Count}"); // 3

Product? found = repo.GetById(2);
Console.WriteLine(found); // [2] Gadget ($19.99)

repo.Update(new Product(2, "Gadget Pro", 29.99m));

foreach (var p in repo.GetAll())
    Console.WriteLine(p);

repo.Delete(1);
Console.WriteLine($"After delete: {repo.Count}"); // 2
```

---

## Complete Example: Generic Cache

```csharp
// A cache stores items by key and can expire them
class Cache<TKey, TValue> where TKey : notnull
{
    private class CacheEntry
    {
        public TValue Value { get; }
        public DateTime ExpiresAt { get; }
        public bool IsExpired => DateTime.Now > ExpiresAt;

        public CacheEntry(TValue value, TimeSpan duration)
        {
            Value = value;
            ExpiresAt = DateTime.Now.Add(duration);
        }
    }

    private Dictionary<TKey, CacheEntry> _entries = new Dictionary<TKey, CacheEntry>();
    private TimeSpan _defaultDuration;

    public Cache(TimeSpan defaultDuration)
    {
        _defaultDuration = defaultDuration;
    }

    public void Set(TKey key, TValue value)
    {
        _entries[key] = new CacheEntry(value, _defaultDuration);
    }

    public void Set(TKey key, TValue value, TimeSpan duration)
    {
        _entries[key] = new CacheEntry(value, duration);
    }

    public bool TryGet(TKey key, out TValue? value)
    {
        if (_entries.TryGetValue(key, out CacheEntry? entry) && !entry.IsExpired)
        {
            value = entry.Value;
            return true;
        }

        // Remove expired entry
        _entries.Remove(key);
        value = default;
        return false;
    }

    public void Remove(TKey key) => _entries.Remove(key);

    public void Clear() => _entries.Clear();

    // Remove all expired entries
    public int CleanExpired()
    {
        var expiredKeys = _entries.Where(kv => kv.Value.IsExpired)
                                   .Select(kv => kv.Key)
                                   .ToList();
        foreach (var key in expiredKeys)
            _entries.Remove(key);
        return expiredKeys.Count;
    }
}
```

```csharp
// Cache for string keys, string values — like a web response cache
var responseCache = new Cache<string, string>(TimeSpan.FromMinutes(5));
responseCache.Set("/home", "<html>Home Page</html>");
responseCache.Set("/about", "<html>About Page</html>");

if (responseCache.TryGet("/home", out string? response))
    Console.WriteLine($"Cache hit: {response}");
else
    Console.WriteLine("Cache miss — fetch from server");

// Cache for int keys, complex object values
class UserProfile { public string Name; public int LoginCount; }
var userCache = new Cache<int, UserProfile>(TimeSpan.FromHours(1));
userCache.Set(42, new UserProfile { Name = "Alice", LoginCount = 15 });

if (userCache.TryGet(42, out UserProfile? profile))
    Console.WriteLine($"User 42: {profile?.Name}");
```

---

## Try It — Exercises

---

### Exercise 1 — Generic Box

**Goal:** Create a `Box<T>` class that holds one item. Add `Open()` which prints the item, `IsEmpty`, and `Empty()` which clears it.

**Solution:**

```csharp
class Box<T>
{
    private T? _content;
    private bool _hasContent;

    public bool IsEmpty => !_hasContent;

    public void Put(T item)
    {
        _content = item;
        _hasContent = true;
        Console.WriteLine($"Box filled with: {item}");
    }

    public T Open()
    {
        if (IsEmpty) throw new InvalidOperationException("Box is empty.");
        Console.WriteLine($"Opening box... contains: {_content}");
        return _content!;
    }

    public void Empty()
    {
        _content = default;
        _hasContent = false;
        Console.WriteLine("Box emptied.");
    }
}

// Usage
var intBox = new Box<int>();
intBox.Put(42);
intBox.Open();
intBox.Empty();

var stringBox = new Box<string>();
stringBox.Put("Hello World");
int result = intBox.Open(); // Exception: Box is empty
```

Wait — we emptied intBox. Let me fix the usage:

```csharp
var strBox = new Box<string>();
strBox.Put("Secret Message");
string msg = strBox.Open();
Console.WriteLine($"Got: {msg}");
strBox.Empty();
Console.WriteLine($"Empty: {strBox.IsEmpty}"); // True
```

---

### Exercise 2 — Generic MinMax

**Goal:** Create a generic `MinMaxTracker<T>` class (where T implements IComparable<T>). Track the minimum and maximum values as items are added.

**Solution:**

```csharp
class MinMaxTracker<T> where T : IComparable<T>
{
    private T? _min;
    private T? _max;
    private int _count;

    public T Min => _count == 0 ? throw new InvalidOperationException("No items") : _min!;
    public T Max => _count == 0 ? throw new InvalidOperationException("No items") : _max!;
    public int Count => _count;

    public void Add(T item)
    {
        if (_count == 0)
        {
            _min = item;
            _max = item;
        }
        else
        {
            if (item.CompareTo(_min) < 0) _min = item;
            if (item.CompareTo(_max) > 0) _max = item;
        }
        _count++;
    }
}

// Usage with different types
var intTracker = new MinMaxTracker<int>();
int[] nums = { 5, 3, 9, 1, 7, 4, 8, 2, 6 };
foreach (int n in nums) intTracker.Add(n);
Console.WriteLine($"Min: {intTracker.Min}, Max: {intTracker.Max}"); // Min: 1, Max: 9

var strTracker = new MinMaxTracker<string>();
string[] words = { "banana", "apple", "cherry", "date" };
foreach (string w in words) strTracker.Add(w);
Console.WriteLine($"Min: {strTracker.Min}, Max: {strTracker.Max}"); // Min: apple, Max: date
```

---

### Exercise 3 — Generic Stack

**Goal:** Implement a full `Stack<T>` class with Push, Pop, Peek, IsEmpty, Count, and `ToArray()`.

**Solution:**

```csharp
class Stack<T>
{
    private List<T> _items = new List<T>();

    public int Count => _items.Count;
    public bool IsEmpty => _items.Count == 0;

    public void Push(T item)
    {
        _items.Add(item);
    }

    public T Pop()
    {
        if (IsEmpty) throw new InvalidOperationException("Stack is empty.");
        T top = _items[_items.Count - 1];
        _items.RemoveAt(_items.Count - 1);
        return top;
    }

    public T Peek()
    {
        if (IsEmpty) throw new InvalidOperationException("Stack is empty.");
        return _items[_items.Count - 1];
    }

    public T[] ToArray()
    {
        // Return items in LIFO order (top first)
        T[] result = new T[_items.Count];
        for (int i = 0; i < _items.Count; i++)
            result[i] = _items[_items.Count - 1 - i];
        return result;
    }

    public void Print()
    {
        Console.Write("Stack (top→bottom): ");
        Console.WriteLine(string.Join(", ", ToArray()));
    }
}

// Usage
var stack = new Stack<string>();
stack.Push("first");
stack.Push("second");
stack.Push("third");
stack.Print(); // Stack (top→bottom): third, second, first
Console.WriteLine(stack.Pop()); // third
Console.WriteLine(stack.Peek()); // second (not removed)
Console.WriteLine(stack.Count);  // 2
```

---

### Exercise 4 — Generic Queue

**Goal:** Implement `Queue<T>` with Enqueue, Dequeue, Peek, IsEmpty, Count.

**Solution:**

```csharp
class MyQueue<T>
{
    private LinkedList<T> _items = new LinkedList<T>();

    public int Count => _items.Count;
    public bool IsEmpty => _items.Count == 0;

    public void Enqueue(T item) => _items.AddLast(item); // Add to back

    public T Dequeue()
    {
        if (IsEmpty) throw new InvalidOperationException("Queue is empty.");
        T front = _items.First!.Value;
        _items.RemoveFirst();
        return front;
    }

    public T Peek()
    {
        if (IsEmpty) throw new InvalidOperationException("Queue is empty.");
        return _items.First!.Value;
    }
}

// Usage
var printQueue = new MyQueue<string>();
printQueue.Enqueue("Document1.pdf");
printQueue.Enqueue("Spreadsheet.xlsx");
printQueue.Enqueue("Photo.jpg");

Console.WriteLine("Processing print queue:");
while (!printQueue.IsEmpty)
{
    Console.WriteLine($"  Printing: {printQueue.Dequeue()}");
}
// Printing: Document1.pdf
// Printing: Spreadsheet.xlsx
// Printing: Photo.jpg
```

---

### Exercise 5 — Generic Pair with Constraint

**Goal:** Create `SortedPair<T>` where T : IComparable<T>. Constructor takes two values and always stores them as (smaller, larger) regardless of order.

**Solution:**

```csharp
class SortedPair<T> where T : IComparable<T>
{
    public T Smaller { get; }
    public T Larger { get; }

    public SortedPair(T a, T b)
    {
        if (a.CompareTo(b) <= 0)
        {
            Smaller = a;
            Larger = b;
        }
        else
        {
            Smaller = b;
            Larger = a;
        }
    }

    public T Range
    {
        get
        {
            // Only works when T supports arithmetic — not all types do
            // For demo purposes, use with numeric types
            return (dynamic)Larger - (dynamic)Smaller;
        }
    }

    public override string ToString() => $"({Smaller}, {Larger})";
}

// Usage
var pair1 = new SortedPair<int>(8, 3);
Console.WriteLine(pair1); // (3, 8) — sorted!

var pair2 = new SortedPair<double>(1.5, 0.5);
Console.WriteLine(pair2); // (0.5, 1.5)

var pair3 = new SortedPair<string>("zebra", "apple");
Console.WriteLine(pair3); // (apple, zebra)

var pair4 = new SortedPair<DateTime>(
    new DateTime(2025, 6, 1),
    new DateTime(2025, 1, 1));
Console.WriteLine(pair4); // (1/1/2025 ..., 6/1/2025 ...)
```

---

### Exercise 6 — Generic Repository

**Goal:** Implement `InMemoryRepository<T>` that implements `IRepository<T>`. T must have an `Id` property. Use a `Dictionary<int, T>` internally.

**Solution:**

```csharp
interface IHasId { int Id { get; } }

interface IRepository<T> where T : IHasId
{
    void Add(T item);
    T? GetById(int id);
    IEnumerable<T> GetAll();
    void Update(T item);
    bool Delete(int id);
    int Count { get; }
}

class InMemoryRepository<T> : IRepository<T> where T : IHasId
{
    private Dictionary<int, T> _store = new Dictionary<int, T>();

    public int Count => _store.Count;

    public void Add(T item)
    {
        if (_store.ContainsKey(item.Id))
            throw new InvalidOperationException($"Item with ID {item.Id} already exists.");
        _store[item.Id] = item;
    }

    public T? GetById(int id) => _store.TryGetValue(id, out T? item) ? item : default;

    public IEnumerable<T> GetAll() => _store.Values;

    public void Update(T item)
    {
        if (!_store.ContainsKey(item.Id))
            throw new InvalidOperationException($"Item with ID {item.Id} not found.");
        _store[item.Id] = item;
    }

    public bool Delete(int id) => _store.Remove(id);
}

// Test with Product
class Product : IHasId
{
    public int Id { get; }
    public string Name { get; set; }
    public decimal Price { get; set; }
    public Product(int id, string name, decimal price) { Id = id; Name = name; Price = price; }
    public override string ToString() => $"[{Id}] {Name} ({Price:C})";
}

// Usage
var repo = new InMemoryRepository<Product>();
repo.Add(new Product(1, "Widget", 9.99m));
repo.Add(new Product(2, "Gadget", 14.99m));
repo.Add(new Product(3, "Doohickey", 4.99m));

Console.WriteLine($"Count: {repo.Count}");

var item = repo.GetById(2);
Console.WriteLine($"Found: {item}"); // [2] Gadget ($14.99)

repo.Update(new Product(2, "Super Gadget", 24.99m));
Console.WriteLine($"Updated: {repo.GetById(2)}");

foreach (var p in repo.GetAll())
    Console.WriteLine(p);
```

---

### Exercise 7 — Generic Event Log

**Goal:** Create `EventLog<T>` that stores a history of events. Add `Record(T event)`, `GetLast(int n)` (last n events), `GetAll()`. Use with both string events and custom `SystemEvent` objects.

**Solution:**

```csharp
class EventLog<T>
{
    private List<(T Event, DateTime Time)> _log = new List<(T, DateTime)>();

    public int Count => _log.Count;

    public void Record(T evt)
    {
        _log.Add((evt, DateTime.Now));
    }

    public IEnumerable<(T Event, DateTime Time)> GetAll()
    {
        return _log.AsReadOnly();
    }

    public IEnumerable<(T Event, DateTime Time)> GetLast(int n)
    {
        int start = Math.Max(0, _log.Count - n);
        return _log.Skip(start);
    }

    public void Print()
    {
        foreach (var (evt, time) in _log)
            Console.WriteLine($"  [{time:HH:mm:ss.fff}] {evt}");
    }
}

class SystemEvent
{
    public string Source { get; }
    public string Message { get; }
    public int Level { get; } // 1=Info, 2=Warn, 3=Error

    public SystemEvent(string source, string message, int level)
    {
        Source = source; Message = message; Level = level;
    }

    public override string ToString() => $"[L{Level}] {Source}: {Message}";
}

// Usage
var stringLog = new EventLog<string>();
stringLog.Record("App started");
stringLog.Record("User logged in");
stringLog.Record("File uploaded");
stringLog.Record("Report generated");
stringLog.Record("User logged out");

Console.WriteLine("Last 3 events:");
foreach (var (evt, time) in stringLog.GetLast(3))
    Console.WriteLine($"  {evt}");

var systemLog = new EventLog<SystemEvent>();
systemLog.Record(new SystemEvent("Auth", "Login successful", 1));
systemLog.Record(new SystemEvent("DB", "Slow query detected", 2));
systemLog.Record(new SystemEvent("API", "Endpoint not found", 3));

Console.WriteLine("\nSystem events:");
systemLog.Print();
```

---

### Exercise 8 — Generic Filter Method

**Goal:** Write a static generic method `Filter<T>(List<T> items, Func<T, bool> predicate)` that returns a new list containing only items that match the predicate. Test with numbers, strings, and custom objects.

**Solution:**

```csharp
static class ListUtils
{
    // Generic Filter — works with any list, any predicate
    public static List<T> Filter<T>(List<T> items, Func<T, bool> predicate)
    {
        List<T> result = new List<T>();
        foreach (T item in items)
        {
            if (predicate(item)) // Call the predicate function
                result.Add(item);
        }
        return result;
    }

    // Generic Transform — applies a function to each element
    public static List<TOutput> Transform<TInput, TOutput>(
        List<TInput> items,
        Func<TInput, TOutput> transform)
    {
        List<TOutput> result = new List<TOutput>();
        foreach (TInput item in items)
            result.Add(transform(item));
        return result;
    }
}

// Usage
var numbers = new List<int> { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

// Filter even numbers
var evens = ListUtils.Filter(numbers, n => n % 2 == 0);
Console.WriteLine("Even: " + string.Join(", ", evens)); // 2, 4, 6, 8, 10

// Filter numbers > 5
var big = ListUtils.Filter(numbers, n => n > 5);
Console.WriteLine("Big: " + string.Join(", ", big)); // 6, 7, 8, 9, 10

// Transform numbers to strings
var strings = ListUtils.Transform(numbers, n => $"Item-{n}");
Console.WriteLine(strings[0]); // Item-1

// With custom objects
class Person { public string Name; public int Age; }
var people = new List<Person>
{
    new Person { Name = "Alice", Age = 30 },
    new Person { Name = "Bob", Age = 17 },
    new Person { Name = "Carol", Age = 25 },
    new Person { Name = "Dave", Age = 15 }
};

var adults = ListUtils.Filter(people, p => p.Age >= 18);
var names = ListUtils.Transform(adults, p => p.Name);
Console.WriteLine("Adults: " + string.Join(", ", names)); // Alice, Carol
```

---

### Exercise 9 — Generic Result Type

**Goal:** Create a `Result<T>` class representing success (with a value) or failure (with an error message). This is a common pattern in modern C#.

**Solution:**

```csharp
class Result<T>
{
    public bool IsSuccess { get; }
    public T? Value { get; }
    public string? ErrorMessage { get; }

    // Private constructors — use factory methods
    private Result(T value)
    {
        IsSuccess = true;
        Value = value;
    }

    private Result(string error)
    {
        IsSuccess = false;
        ErrorMessage = error;
    }

    public static Result<T> Success(T value) => new Result<T>(value);
    public static Result<T> Failure(string error) => new Result<T>(error);

    public override string ToString()
    {
        return IsSuccess ? $"Success({Value})" : $"Failure({ErrorMessage})";
    }
}

// Usage
static Result<int> Divide(int a, int b)
{
    if (b == 0) return Result<int>.Failure("Cannot divide by zero.");
    return Result<int>.Success(a / b);
}

static Result<string> FindUser(int id)
{
    var users = new Dictionary<int, string> { { 1, "Alice" }, { 2, "Bob" } };
    if (users.ContainsKey(id)) return Result<string>.Success(users[id]);
    return Result<string>.Failure($"User {id} not found.");
}

var r1 = Divide(10, 2);
Console.WriteLine(r1); // Success(5)
if (r1.IsSuccess) Console.WriteLine($"Result: {r1.Value}");

var r2 = Divide(10, 0);
Console.WriteLine(r2); // Failure(Cannot divide by zero.)
if (!r2.IsSuccess) Console.WriteLine($"Error: {r2.ErrorMessage}");

var r3 = FindUser(1);
var r4 = FindUser(99);
Console.WriteLine(r3); // Success(Alice)
Console.WriteLine(r4); // Failure(User 99 not found.)
```

---

### Exercise 10 — Generic Observable Collection

**Goal:** Create `ObservableList<T>` that wraps a `List<T>` but fires callbacks when items are added or removed. Use Action<T> for callbacks.

**Solution:**

```csharp
class ObservableList<T>
{
    private List<T> _items = new List<T>();

    // Callbacks — called when items change
    public Action<T>? OnItemAdded { get; set; }
    public Action<T>? OnItemRemoved { get; set; }

    public int Count => _items.Count;

    public void Add(T item)
    {
        _items.Add(item);
        OnItemAdded?.Invoke(item); // Call the callback if one is set
    }

    public bool Remove(T item)
    {
        bool removed = _items.Remove(item);
        if (removed) OnItemRemoved?.Invoke(item);
        return removed;
    }

    public T this[int index] => _items[index]; // Indexer

    public IEnumerable<T> GetAll() => _items;
}

// Usage
var list = new ObservableList<string>();

// Set up callbacks
list.OnItemAdded   = item => Console.WriteLine($"  [ADDED]   {item}");
list.OnItemRemoved = item => Console.WriteLine($"  [REMOVED] {item}");

Console.WriteLine("Adding items:");
list.Add("Apple");   //   [ADDED]   Apple
list.Add("Banana");  //   [ADDED]   Banana
list.Add("Cherry");  //   [ADDED]   Cherry

Console.WriteLine("\nRemoving an item:");
list.Remove("Banana"); //   [REMOVED] Banana

Console.WriteLine($"\nRemaining: {string.Join(", ", list.GetAll())}");
// Remaining: Apple, Cherry
```

---

## Challenge Section

**Challenge 1:** Create a generic `BinarySearchTree<T>` where T : IComparable<T>:
- Insert(T value)
- Contains(T value)
- InOrderTraversal() — returns values in sorted order
- Min, Max properties

**Challenge 2:** Create a generic `ObservableCache<TKey, TValue>` that:
- Stores key-value pairs
- Fires events when items are added, updated, or evicted
- Has a max capacity and evicts the oldest entry when full (LRU simplified)

**Challenge 3:** Build a generic `Pipeline<T>` that applies a sequence of transformations:
- `AddStep(Func<T, T> step)` — add a transformation step
- `Execute(T input)` — run all steps in order, returning the final result
- Test with a string pipeline (trim → lowercase → replace spaces) and a number pipeline (double → add 10 → mod 100)

---

## Key Takeaways

| Concept | Syntax | Meaning |
|---|---|---|
| Generic class | `class MyClass<T>` | Class with type parameter T |
| Generic method | `void Method<T>(T item)` | Method with type parameter T |
| Two type params | `class Pair<T1, T2>` | Multiple type parameters |
| Type constraint | `where T : IComparable<T>` | T must implement IComparable<T> |
| Class constraint | `where T : class` | T must be a reference type |
| New constraint | `where T : new()` | T must have parameterless constructor |
| Using generic | `new Stack<int>()` | Replace T with actual type |
| Built-in generics | `List<T>`, `Dictionary<K,V>` | Already in .NET |

**The core idea:** Instead of duplicating code for each type, use a type parameter `<T>` as a placeholder. The compiler replaces `T` with the real type when you use the class, giving you both flexibility (works with any type) and safety (type checked at compile time).
