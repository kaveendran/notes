# C# and .NET Quick Reference

The ultimate cheat sheet. Everything in one place.

---

## C# Syntax Quick Reference

### Access Modifiers

| Modifier | Accessible from |
|---|---|
| `public` | Anywhere |
| `private` | This class only |
| `protected` | This class + derived classes |
| `internal` | This assembly only |
| `protected internal` | This assembly + derived classes |
| `private protected` | This class + derived classes in this assembly |

### Type Modifiers

| Modifier | Meaning |
|---|---|
| `static` | Belongs to the type, not an instance |
| `abstract` | Class cannot be instantiated; method has no body |
| `sealed` | Class cannot be inherited |
| `partial` | Type split across multiple files |
| `readonly` | Field can only be assigned in constructor |
| `const` | Compile-time constant |
| `virtual` | Method can be overridden in derived classes |
| `override` | Overrides a virtual or abstract method |
| `new` | Hides a base class member (use sparingly) |

### Member Modifiers

| Modifier | Meaning |
|---|---|
| `async` | Method returns a Task and can use `await` |
| `extern` | Method implemented in external code (P/Invoke) |
| `unsafe` | Block uses raw pointer operations |
| `volatile` | Field may be modified by OS, hardware, or concurrent thread |

### Operators

**Arithmetic**
```csharp
+ - * / %           // add, subtract, multiply, divide, remainder
++x  x++            // pre-increment, post-increment
--x  x--            // pre-decrement, post-decrement
```

**Comparison**
```csharp
== != < > <= >=
```

**Logical**
```csharp
&&   // AND (short-circuits: stops if left is false)
||   // OR  (short-circuits: stops if left is true)
!    // NOT
&    // AND (always evaluates both sides)
|    // OR  (always evaluates both sides)
^    // XOR
```

**Null handling**
```csharp
x ?? y              // x if x is not null, else y
x ??= y             // assign y to x if x is null
x?.Property         // access Property only if x is not null (returns null otherwise)
x?.Method()         // call Method() only if x is not null
x!.Property         // null-forgiving operator: tells compiler you know x is not null
```

**Type checking and casting**
```csharp
x is Type           // true if x is of Type
x is Type t         // true and assigns x to t if x is of Type (pattern matching)
x as Type           // cast to Type, returns null on failure (only reference types)
(Type)x             // explicit cast — throws InvalidCastException on failure
typeof(Type)        // gets the Type object for Type
x.GetType()         // gets the runtime type of x
```

**Bitwise**
```csharp
&   |   ^   ~       // AND, OR, XOR, NOT
<<  >>              // left shift, right shift
```

**Assignment**
```csharp
= += -= *= /= %=    // assign, add-assign, etc.
&= |= ^= <<= >>=    // bitwise assign
```

**Range and index (C# 8+)**
```csharp
^1                  // index from end (last element)
1..4                // range [1, 4) — elements at index 1, 2, 3
..4                 // range from start to 4
2..                 // range from 2 to end
array[^1]           // last element
array[1..3]         // elements at index 1 and 2
```

### Keywords Reference

**Declaration keywords**
```csharp
class record struct interface enum delegate
namespace using global using
```

**Access keywords**
```csharp
this base
```

**Control flow**
```csharp
if else switch case default
for foreach while do
break continue return goto
throw try catch finally
yield return yield break
```

**Type keywords**
```csharp
void bool byte sbyte short ushort int uint long ulong
float double decimal char string object dynamic
```

**Special**
```csharp
new   default   sizeof   typeof   nameof   stackalloc
checked unchecked   fixed   lock   ref out in params
var   when   with   init   required   file
```

### C# 12/13/14 Features

```csharp
// Primary constructors (C# 12)
public class Service(IRepository repo, ILogger logger)
{
    // repo and logger are available throughout the class
    public void DoWork() => repo.Save(logger.Log("working"));
}

// Collection expressions (C# 12)
int[] nums = [1, 2, 3, 4, 5];
List<string> names = ["Alice", "Bob"];
int[] combined = [..nums, 6, 7];   // spread operator

// Default lambda parameters (C# 12)
var greet = (string name, string greeting = "Hello") => $"{greeting}, {name}!";

// Interceptors (C# 12, advanced/experimental)
// Allows compile-time redirection of method calls

// Required members (C# 11)
public class Config
{
    public required string ConnectionString { get; init; }
    // Must be provided in object initializer — compiler error if missing
}
var cfg = new Config { ConnectionString = "..." };  // OK
var bad = new Config();  // COMPILER ERROR

// File-scoped types (C# 11)
// A type only visible within the file it's declared in
file class InternalHelper { }

// Raw string literals (C# 11)
string sql = """
    SELECT *
    FROM users
    WHERE id = 1
    """;

// List patterns (C# 11)
int[] data = [1, 2, 3];
if (data is [1, .., 3]) Console.WriteLine("Starts with 1, ends with 3");
if (data is [var first, ..]) Console.WriteLine($"First: {first}");
```

---

## String Methods Table

| Method | Description | Example |
|---|---|---|
| `Length` | Number of characters | `"hello".Length` → `5` |
| `ToUpper()` | Uppercase | `"hello".ToUpper()` → `"HELLO"` |
| `ToLower()` | Lowercase | `"HELLO".ToLower()` → `"hello"` |
| `Trim()` | Remove leading/trailing whitespace | `"  hi  ".Trim()` → `"hi"` |
| `TrimStart()` | Remove leading whitespace | |
| `TrimEnd()` | Remove trailing whitespace | |
| `Contains(s)` | Check if contains substring | `"hello".Contains("ell")` → `true` |
| `StartsWith(s)` | Check prefix | `"hello".StartsWith("he")` → `true` |
| `EndsWith(s)` | Check suffix | `"hello".EndsWith("lo")` → `true` |
| `IndexOf(s)` | First occurrence index (-1 if not found) | `"hello".IndexOf("l")` → `2` |
| `LastIndexOf(s)` | Last occurrence index | |
| `Substring(start)` | Substring from index | `"hello".Substring(2)` → `"llo"` |
| `Substring(start, len)` | Substring with length | `"hello".Substring(1, 3)` → `"ell"` |
| `[1..3]` | Range operator (modern) | `"hello"[1..3]` → `"el"` |
| `Replace(old, new)` | Replace all occurrences | `"hello".Replace("l", "r")` → `"herro"` |
| `Split(sep)` | Split into array | `"a,b,c".Split(',')` → `["a","b","c"]` |
| `Join(sep, arr)` | Join array into string | `string.Join(",", new[]{"a","b"})` → `"a,b"` |
| `IsNullOrEmpty(s)` | Null or empty check | `string.IsNullOrEmpty("")` → `true` |
| `IsNullOrWhiteSpace(s)` | Null, empty, or whitespace | `string.IsNullOrWhiteSpace(" ")` → `true` |
| `PadLeft(n)` | Pad with spaces on left | `"5".PadLeft(3)` → `"  5"` |
| `PadRight(n)` | Pad with spaces on right | |
| `PadLeft(n, ch)` | Pad with specific char | `"5".PadLeft(3, '0')` → `"005"` |
| `Format(fmt, args)` | Format string | `string.Format("{0:C}", 9.99m)` |
| `Concat(a, b)` | Concatenate strings | |
| `Equals(s, comparison)` | Compare with option | `"A".Equals("a", StringComparison.OrdinalIgnoreCase)` |
| `CompareTo(s)` | Lexicographic comparison | |
| `ToCharArray()` | To char array | |

**Interpolation and formatting**
```csharp
$"Hello, {name}!"                    // Basic interpolation
$"Price: {price:C}"                  // Currency: $9.99
$"Rate: {rate:P}"                    // Percent: 15.00%
$"Pi: {Math.PI:F2}"                  // Fixed 2 decimals: 3.14
$"Date: {DateTime.Now:yyyy-MM-dd}"   // Date format
$"Hex: {255:X}"                      // Hexadecimal: FF
$"Padded: {value,10}"                // Right-align in 10 chars
$"Left: {value,-10}"                 // Left-align in 10 chars
```

---

## LINQ Methods Table

| Method | What it does | Example |
|---|---|---|
| `Where(pred)` | Filter: keep items matching predicate | `nums.Where(n => n > 5)` |
| `Select(func)` | Transform: map each item to something new | `names.Select(n => n.ToUpper())` |
| `SelectMany(func)` | Flatten: one-to-many projection | `orders.SelectMany(o => o.Items)` |
| `First()` | First element; throws if empty | `list.First()` |
| `First(pred)` | First matching; throws if none | `list.First(x => x.Id == 1)` |
| `FirstOrDefault()` | First element or default (null) | `list.FirstOrDefault()` |
| `FirstOrDefault(pred)` | First matching or default | `list.FirstOrDefault(x => x.Active)` |
| `Single()` | Exactly one element; throws otherwise | `list.Single()` |
| `SingleOrDefault()` | Exactly one or default | |
| `Last()` | Last element | |
| `LastOrDefault()` | Last or default | |
| `Any()` | True if any elements exist | `list.Any()` |
| `Any(pred)` | True if any match | `list.Any(x => x.Active)` |
| `All(pred)` | True if all match | `list.All(x => x.IsValid)` |
| `Count()` | Number of elements | `list.Count()` |
| `Count(pred)` | Count matching | `list.Count(x => x.Active)` |
| `Sum(func)` | Sum of values | `orders.Sum(o => o.Total)` |
| `Average(func)` | Average | `scores.Average()` |
| `Min()` / `Max()` | Minimum / Maximum | `prices.Min()` |
| `MinBy(func)` / `MaxBy(func)` | Element with min/max property | `people.MinBy(p => p.Age)` |
| `OrderBy(func)` | Sort ascending | `list.OrderBy(x => x.Name)` |
| `OrderByDescending(func)` | Sort descending | |
| `ThenBy(func)` | Secondary sort | `.OrderBy(x => x.Last).ThenBy(x => x.First)` |
| `GroupBy(func)` | Group by key | `list.GroupBy(x => x.Category)` |
| `Take(n)` | First n elements | `list.Take(10)` |
| `TakeLast(n)` | Last n elements | |
| `TakeWhile(pred)` | Take while condition is true | |
| `Skip(n)` | Skip first n | `list.Skip(10)` |
| `SkipLast(n)` | Skip last n | |
| `SkipWhile(pred)` | Skip while condition is true | |
| `Distinct()` | Remove duplicates | `list.Distinct()` |
| `DistinctBy(func)` | Distinct by property | `list.DistinctBy(x => x.Id)` |
| `Union(other)` | Unique elements from both | |
| `Intersect(other)` | Common elements | |
| `Except(other)` | Elements not in other | |
| `Concat(other)` | Combine two sequences | |
| `Zip(other, func)` | Pair elements from two sequences | |
| `Aggregate(func)` | Reduce to single value | `list.Aggregate((a, b) => a + b)` |
| `ToList()` | Materialize to List<T> | |
| `ToArray()` | Materialize to T[] | |
| `ToDictionary(key, val)` | Materialize to Dictionary | `list.ToDictionary(x => x.Id, x => x.Name)` |
| `ToHashSet()` | Materialize to HashSet | |
| `ToLookup(key)` | Group into ILookup | |
| `AsEnumerable()` | Force client-side evaluation | |
| `AsQueryable()` | Force IQueryable (for EF Core) | |
| `Chunk(size)` | Split into chunks | `list.Chunk(3)` — groups of 3 |

**LINQ patterns**
```csharp
// Pagination
var page = source.Skip((pageNumber - 1) * pageSize).Take(pageSize);

// Group and project
var grouped = source
    .GroupBy(x => x.Category)
    .Select(g => new { Category = g.Key, Count = g.Count(), Items = g.ToList() });

// Flatten nested collections
var allTags = projects.SelectMany(p => p.Tasks.SelectMany(t => t.Tags));

// Left join equivalent
var result = from a in listA
             join b in listB on a.Id equals b.AId into joined
             from b in joined.DefaultIfEmpty()
             select new { a.Name, BValue = b?.Value ?? "none" };
```

---

## Collections Comparison Table

| Collection | Ordered | Duplicates | Key Lookup | Add | Remove | Use When |
|---|---|---|---|---|---|---|
| `List<T>` | Yes (insertion) | Yes | O(n) | O(1) amortized | O(n) | Default general-purpose list |
| `T[]` | Yes | Yes | O(n) | Fixed size | Fixed size | Fixed-size, performance-critical |
| `LinkedList<T>` | Yes (insertion) | Yes | O(n) | O(1) | O(1) | Frequent inserts/removes in middle |
| `Stack<T>` | LIFO | Yes | — | O(1) | O(1) | Undo, depth-first search |
| `Queue<T>` | FIFO | Yes | — | O(1) | O(1) | Processing in order, BFS |
| `Dictionary<K,V>` | No | Keys: No | O(1) avg | O(1) avg | O(1) avg | Fast lookup by key |
| `SortedDictionary<K,V>` | Yes (key order) | Keys: No | O(log n) | O(log n) | O(log n) | Sorted key lookup |
| `HashSet<T>` | No | No | O(1) avg | O(1) avg | O(1) avg | Fast existence check, set operations |
| `SortedSet<T>` | Yes | No | O(log n) | O(log n) | O(log n) | Sorted unique values |
| `ConcurrentDictionary<K,V>` | No | Keys: No | O(1) avg | Thread-safe | Thread-safe | Thread-safe dictionary |
| `ImmutableList<T>` | Yes | Yes | O(n) | Returns new list | Returns new list | Immutable data sharing |

**When to use what**
```csharp
// I need to look up by a unique key → Dictionary
var users = new Dictionary<int, User>();
users[user.Id] = user;
User? found = users.TryGetValue(id, out var u) ? u : null;

// I need to track unique items and check membership → HashSet
var visitedIds = new HashSet<int>();
if (visitedIds.Add(id))  // Add returns false if already present
    Process(id);

// I need items in a specific order → List
var results = new List<string>();
results.Add("first");
results.Insert(0, "actually first");

// I need FIFO processing → Queue
var workQueue = new Queue<WorkItem>();
workQueue.Enqueue(item);
WorkItem next = workQueue.Dequeue();

// I need LIFO (last in, first out) → Stack
var history = new Stack<string>();
history.Push("page1");
string last = history.Pop();
```

---

## async/await Patterns

### The basics
```csharp
// WHY async/await? It frees the thread while waiting for I/O.
// The thread returns to the thread pool and handles other requests.
// On completion, execution resumes — possibly on a different thread.

public async Task<string> GetDataAsync()
{
    // await suspends this method until the HTTP call completes
    // The thread is NOT blocked — it handles other work
    string data = await httpClient.GetStringAsync("https://api.example.com/data");
    return data.ToUpper();
}

// Always propagate async all the way up.
// Don't call .Result or .Wait() — it blocks the thread and can deadlock.
```

### Return types
```csharp
async Task         // No return value
async Task<T>      // Returns T
async ValueTask<T> // Like Task<T> but cheaper when result is often available synchronously
async IAsyncEnumerable<T>  // Async streaming

// Example of each:
async Task LogAsync(string msg) { await Task.Delay(10); Console.WriteLine(msg); }
async Task<int> GetCountAsync() { return await _repo.CountAsync(); }

// ValueTask — use when the result is often available synchronously
async ValueTask<bool> TryCacheAsync(string key)
{
    if (_cache.ContainsKey(key)) return true;  // Synchronous return — no allocation
    return await _cache.LoadAsync(key);
}
```

### Common patterns
```csharp
// Run multiple operations in parallel
Task<User> userTask = GetUserAsync(id);
Task<Order[]> ordersTask = GetOrdersAsync(id);
await Task.WhenAll(userTask, ordersTask);
User user = userTask.Result;    // Safe to use .Result after WhenAll
Order[] orders = ordersTask.Result;

// Run with timeout
using CancellationTokenSource cts = new(TimeSpan.FromSeconds(5));
try
{
    string result = await SlowOperationAsync(cts.Token);
}
catch (OperationCanceledException)
{
    Console.WriteLine("Operation timed out.");
}

// Fire and forget — with explicit exception handling
// WHY _ = ? Avoids compiler warning about discarded Task
_ = Task.Run(async () =>
{
    try { await BackgroundWorkAsync(); }
    catch (Exception ex) { _logger.LogError(ex, "Background work failed"); }
});

// ConfigureAwait(false) — in library code, don't capture sync context
// In application code (ASP.NET Core), the default (ConfigureAwait(true)) is fine
string data = await httpClient.GetStringAsync(url).ConfigureAwait(false);
```

### Async gotchas
```csharp
// WRONG: sync over async (blocks thread, can deadlock in some contexts)
string result = GetDataAsync().Result;

// WRONG: async void — exceptions are unobservable
async void DoWork() { await Task.Delay(1); throw new Exception("Lost!"); }

// WRONG: not awaiting inside a loop (all run concurrently, may overwhelm the API)
foreach (var id in ids)
{
    await ProcessAsync(id);  // This is CORRECT — sequential
}

// For true parallel processing with bounded concurrency:
var semaphore = new SemaphoreSlim(10);  // Max 10 concurrent
var tasks = ids.Select(async id =>
{
    await semaphore.WaitAsync();
    try { await ProcessAsync(id); }
    finally { semaphore.Release(); }
});
await Task.WhenAll(tasks);
```

---

## EF Core Common Operations

### Setup
```csharp
// DbContext registration
services.AddDbContext<AppDbContext>(options =>
    options.UseSqlite("Data Source=app.db"));
// or
    options.UseNpgsql(connectionString));
// or
    options.UseSqlServer(connectionString));

// DbContext with interface (for testability)
services.AddDbContext<AppDbContext>(...);
services.AddScoped<IAppDbContext>(sp => sp.GetRequiredService<AppDbContext>());
```

### Querying
```csharp
// Basic query — executed when iterated
var users = await _context.Users.ToListAsync();

// With filter
var active = await _context.Users
    .Where(u => u.IsActive)
    .ToListAsync();

// With include (eager loading)
var order = await _context.Orders
    .Include(o => o.Items)
        .ThenInclude(i => i.Book)
    .Include(o => o.User)
    .FirstOrDefaultAsync(o => o.Id == id);

// Projection — only fetch needed columns (better performance)
var names = await _context.Users
    .Select(u => new { u.Id, u.FullName, u.Email })
    .ToListAsync();

// Pagination
var page = await _context.Books
    .OrderBy(b => b.Title)
    .Skip((pageNum - 1) * pageSize)
    .Take(pageSize)
    .ToListAsync();

// Tracking vs. no tracking
// Default: tracked (EF Core watches for changes)
var tracked = await _context.Users.FirstOrDefaultAsync(u => u.Id == id);

// AsNoTracking: faster for read-only queries
var readOnly = await _context.Users
    .AsNoTracking()
    .FirstOrDefaultAsync(u => u.Id == id);

// Count and Any — don't fetch all rows
int count = await _context.Orders.CountAsync(o => o.Status == OrderStatus.Pending);
bool exists = await _context.Users.AnyAsync(u => u.Email == email);

// Raw SQL when LINQ is not enough
var results = await _context.Books
    .FromSqlRaw("SELECT * FROM Books WHERE MATCH(Title) AGAINST({0})", searchTerm)
    .ToListAsync();
```

### Saving data
```csharp
// Add
var user = new User { Name = "Alice", Email = "alice@example.com" };
_context.Users.Add(user);
await _context.SaveChangesAsync();
// user.Id is now set (generated by database)

// Update (tracked entity)
user.Name = "Alice Smith";
await _context.SaveChangesAsync();  // EF Core detects the change automatically

// Update (untracked entity)
_context.Users.Update(user);  // Marks all properties as modified
await _context.SaveChangesAsync();

// Delete
_context.Users.Remove(user);
await _context.SaveChangesAsync();

// Bulk operations (EF Core 7+)
await _context.Books
    .Where(b => b.Price < 1)
    .ExecuteUpdateAsync(b => b.SetProperty(x => x.Price, x => 1.00m));

await _context.Books
    .Where(b => b.StockQuantity == 0)
    .ExecuteDeleteAsync();
```

### Migrations
```bash
# Install tools (once)
dotnet tool install --global dotnet-ef

# Create migration
dotnet ef migrations add MigrationName \
    --project Infrastructure \
    --startup-project API

# Apply to database
dotnet ef database update

# Revert last migration
dotnet ef migrations remove

# Generate SQL script (for production deployments)
dotnet ef migrations script --output migration.sql

# List applied migrations
dotnet ef migrations list
```

---

## ASP.NET Core Routing Patterns

### Minimal API routing
```csharp
// Basic routes
app.MapGet("/", () => "Hello World");
app.MapPost("/items", (Item item) => Results.Created($"/items/{item.Id}", item));
app.MapPut("/items/{id}", (int id, Item item) => Results.Ok(item));
app.MapDelete("/items/{id}", (int id) => Results.NoContent());
app.MapPatch("/items/{id}", (int id) => Results.Ok());

// Route groups — apply common config to multiple routes
RouteGroupBuilder api = app.MapGroup("/api/v1")
    .WithTags("V1")
    .RequireAuthorization();

api.MapGet("/items", () => ...);
api.MapPost("/items", () => ...);

// Route constraints
app.MapGet("/users/{id:int}", (int id) => ...);    // Must be int
app.MapGet("/files/{name:alpha}", (string name) => ...); // Must be letters only
app.MapGet("/items/{id:int:min(1)}", (int id) => ...);   // int >= 1
app.MapGet("/items/{id:guid}", (Guid id) => ...);
app.MapGet("/items/{slug:regex(^[a-z-]+$)}", (string slug) => ...);

// Optional parameters
app.MapGet("/items/{id?}", (int? id) => ...);

// Catch-all
app.MapGet("/files/{**path}", (string path) => ...);

// Query parameters (bound automatically from query string)
app.MapGet("/search", (string? query, int page = 1, int pageSize = 10) => ...);
// GET /search?query=dotnet&page=2&pageSize=20

// Request body binding
app.MapPost("/items", (CreateItemRequest request) => ...);  // Binds from JSON body

// Mixed binding (route + body + services)
app.MapPost("/projects/{projectId}/tasks",
    (int projectId,           // From route
     CreateTaskRequest body,   // From JSON body
     IMediator mediator,       // From DI
     ClaimsPrincipal user) =>  // From auth context
    ...);
```

### Results factory methods
```csharp
Results.Ok(value)                        // 200 OK with body
Results.Created(uri, value)              // 201 Created
Results.CreatedAtRoute(routeName, params, value)  // 201 with Location header
Results.NoContent()                      // 204 No Content
Results.BadRequest(message)              // 400 Bad Request
Results.Unauthorized()                   // 401 Unauthorized
Results.Forbid()                         // 403 Forbidden
Results.NotFound()                       // 404 Not Found
Results.NotFound(message)                // 404 with message
Results.Conflict()                       // 409 Conflict
Results.UnprocessableEntity()            // 422 Unprocessable Entity
Results.ValidationProblem(errors)        // 422 with RFC 7807 problem details
Results.Problem(title, detail, status)   // RFC 7807 problem details
Results.File(path, contentType, name)    // File download
Results.Stream(stream, contentType)      // Stream response
Results.Redirect(url)                    // 302 redirect
Results.RedirectPermanent(url)           // 301 redirect
Results.Json(object, options)            // JSON with custom options
Results.Text(text, contentType)          // Plain text
```

---

## HTTP Status Codes Reference

### 2xx Success
| Code | Name | When to use |
|---|---|---|
| 200 | OK | Successful GET, PUT, PATCH |
| 201 | Created | Successful POST that creates a resource |
| 202 | Accepted | Request accepted but not yet processed (async operations) |
| 204 | No Content | Successful DELETE or update with no response body |

### 3xx Redirection
| Code | Name | When to use |
|---|---|---|
| 301 | Moved Permanently | Resource has a new permanent URL |
| 302 | Found | Temporary redirect |
| 304 | Not Modified | Client cache is still valid |

### 4xx Client Errors
| Code | Name | When to use |
|---|---|---|
| 400 | Bad Request | Invalid request syntax, invalid parameters |
| 401 | Unauthorized | Authentication required or token invalid |
| 403 | Forbidden | Authenticated but not authorized for this resource |
| 404 | Not Found | Resource does not exist |
| 405 | Method Not Allowed | HTTP method not supported for this endpoint |
| 409 | Conflict | State conflict (e.g., duplicate unique key) |
| 410 | Gone | Resource permanently deleted |
| 422 | Unprocessable Entity | Valid syntax but failed business validation |
| 429 | Too Many Requests | Rate limit exceeded |

### 5xx Server Errors
| Code | Name | When to use |
|---|---|---|
| 500 | Internal Server Error | Unhandled exception |
| 502 | Bad Gateway | Upstream service failure |
| 503 | Service Unavailable | Server overloaded or in maintenance |
| 504 | Gateway Timeout | Upstream service timed out |

**Rule of thumb:** 4xx = client did something wrong. 5xx = server did something wrong.

---

## Common NuGet Packages

### Data access
| Package | What it does | When to use |
|---|---|---|
| `Microsoft.EntityFrameworkCore` | ORM for .NET | Any project with a relational database |
| `Npgsql.EntityFrameworkCore.PostgreSQL` | PostgreSQL provider for EF Core | PostgreSQL databases |
| `Microsoft.EntityFrameworkCore.Sqlite` | SQLite provider | Development, testing, small apps |
| `Microsoft.EntityFrameworkCore.SqlServer` | SQL Server provider | SQL Server databases |
| `Dapper` | Micro-ORM | Complex raw SQL queries, maximum performance |

### Authentication and security
| Package | What it does | When to use |
|---|---|---|
| `Microsoft.AspNetCore.Authentication.JwtBearer` | Validate JWT tokens | API authentication |
| `System.IdentityModel.Tokens.Jwt` | Create and read JWT tokens | Generating tokens in auth service |
| `BCrypt.Net-Next` | BCrypt password hashing | Password storage (better than SHA256) |
| `Microsoft.AspNetCore.Identity` | Full identity system | Apps needing user management UI |

### Validation and mapping
| Package | What it does | When to use |
|---|---|---|
| `FluentValidation` | Declarative validation rules | Any validation beyond simple attributes |
| `FluentValidation.AspNetCore` | ASP.NET Core integration | Integrating FluentValidation with DI |
| `AutoMapper` | Object-to-object mapping | Mapping domain models to DTOs |
| `AutoMapper.Extensions.Microsoft.DependencyInjection` | DI registration | Registering AutoMapper profiles |
| `Mapster` | Alternative to AutoMapper (faster) | High-throughput mapping |

### Messaging and CQRS
| Package | What it does | When to use |
|---|---|---|
| `MediatR` | In-process message bus | CQRS, decoupling handlers |
| `MassTransit` | Distributed messaging | Service-to-service async messaging |
| `MassTransit.RabbitMQ` | RabbitMQ transport | RabbitMQ as message broker |

### Caching
| Package | What it does | When to use |
|---|---|---|
| `StackExchange.Redis` | Redis client | Distributed caching, session store |
| `Microsoft.Extensions.Caching.StackExchangeRedis` | IDistributedCache for Redis | Simpler Redis integration |

### Background jobs
| Package | What it does | When to use |
|---|---|---|
| `Hangfire.AspNetCore` | Background job framework | Recurring jobs, delayed jobs, retries |
| `Hangfire.PostgreSql` | Hangfire PostgreSQL storage | Persistent jobs with PostgreSQL |
| `Quartz.NET` | Alternative job scheduler | Complex schedules, distributed jobs |

### Logging
| Package | What it does | When to use |
|---|---|---|
| `Serilog.AspNetCore` | Structured logging | Production logging |
| `Serilog.Sinks.Console` | Log to console | Development and containers |
| `Serilog.Sinks.File` | Log to file | File-based logging |
| `Serilog.Sinks.Seq` | Log to Seq server | Centralized log management |
| `Serilog.Sinks.Elasticsearch` | Log to Elasticsearch | ELK stack integration |

### HTTP and API
| Package | What it does | When to use |
|---|---|---|
| `Swashbuckle.AspNetCore` | Swagger / OpenAPI | API documentation and testing UI |
| `Microsoft.AspNetCore.OpenApi` | Built-in OpenAPI support (.NET 9+) | Newer projects |
| `Polly` | Resilience and retry policies | External HTTP calls |
| `Refit` | Type-safe HTTP clients | Calling external REST APIs |

### Testing
| Package | What it does | When to use |
|---|---|---|
| `xunit` | Test framework | Unit and integration tests |
| `Moq` | Mocking library | Creating fake dependencies in tests |
| `NSubstitute` | Alternative mocking library | Simpler syntax than Moq |
| `FluentAssertions` | Readable assertion library | Cleaner test assertions |
| `Microsoft.AspNetCore.Mvc.Testing` | WebApplicationFactory | Integration testing |
| `Testcontainers.PostgreSql` | Docker containers in tests | Real database integration tests |
| `Bogus` | Fake data generator | Test data generation |

### Other essentials
| Package | What it does | When to use |
|---|---|---|
| `Microsoft.Extensions.Http` | `IHttpClientFactory` | Managing HttpClient lifetimes |
| `MailKit` | Email sending | Sending emails via SMTP |
| `ImageSharp` | Image processing | Resizing, converting images |
| `CsvHelper` | CSV read/write | CSV file processing |
| `Newtonsoft.Json` | JSON serialization | Legacy or feature-rich JSON needs |
| `Microsoft.Extensions.Options` | Strongly-typed configuration | Binding config sections to classes |

---

## dotnet CLI Commands Reference

### Project management
```bash
dotnet new console -n MyApp           # New console app
dotnet new webapi -n MyApi            # New Web API
dotnet new classlib -n MyLib          # New class library
dotnet new xunit -n MyTests           # New xUnit test project
dotnet new sln -n MySolution          # New solution file
dotnet sln add path/to/project.csproj # Add project to solution
dotnet sln list                       # List projects in solution

dotnet add package PackageName        # Add NuGet package
dotnet add package PackageName --version 1.2.3  # Specific version
dotnet remove package PackageName     # Remove package
dotnet list package                   # List all packages
dotnet list package --outdated        # Show available updates

dotnet add reference ../Other/Other.csproj  # Add project reference
```

### Build and run
```bash
dotnet build                          # Build (debug)
dotnet build -c Release               # Build (release)
dotnet run                            # Run the project
dotnet run --project src/MyApi        # Run specific project
dotnet run --configuration Release    # Run release build
dotnet watch run                      # Run with hot reload
dotnet publish -c Release -o ./publish  # Publish for deployment
dotnet publish -c Release --self-contained  # Single-file executable
```

### Testing
```bash
dotnet test                           # Run all tests
dotnet test --filter "Category=Unit"  # Run tests matching filter
dotnet test --collect:"XPlat Code Coverage"  # With coverage
dotnet test --verbosity detailed      # Verbose output
dotnet test -l "console;verbosity=detailed"  # Logger format
```

### Entity Framework Core
```bash
dotnet ef migrations add InitialCreate     # Create migration
dotnet ef migrations add Name -p Infra -s API  # With project flags
dotnet ef migrations remove               # Remove last migration
dotnet ef migrations list                 # List migrations
dotnet ef database update                 # Apply migrations
dotnet ef database update MigrationName  # Apply up to specific migration
dotnet ef database drop                   # Drop database
dotnet ef migrations script               # Generate SQL script
dotnet ef dbcontext info                  # Show DbContext info
dotnet ef dbcontext scaffold "..." Npgsql  # Scaffold from existing DB
```

### Tools
```bash
dotnet tool install --global dotnet-ef    # Install EF Core tools globally
dotnet tool install --global dotnet-reportgenerator-globaltool  # Coverage reports
dotnet tool list --global                 # List installed global tools
dotnet tool update --global dotnet-ef     # Update tool
dotnet format                             # Format code (respects .editorconfig)
dotnet clean                              # Delete build artifacts
dotnet restore                            # Restore NuGet packages
```

### Publishing
```bash
# Self-contained: includes .NET runtime
dotnet publish -c Release --self-contained -r linux-x64 -o ./publish

# Framework-dependent: requires .NET installed on target
dotnet publish -c Release -o ./publish

# Single file (experimental, check compatibility)
dotnet publish -c Release -p:PublishSingleFile=true -r linux-x64

# Native AOT (requires compatible code)
dotnet publish -c Release -p:PublishAot=true
```

---

## Visual Studio Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+.` | Quick actions (fix suggestions, implement interface) |
| `Ctrl+Shift+P` (VS Code) | Command palette |
| `F12` | Go to definition |
| `Alt+F12` | Peek definition |
| `Shift+F12` | Find all references |
| `Ctrl+K, Ctrl+D` | Format document |
| `Ctrl+R, R` | Rename symbol |
| `Ctrl+M, O` | Collapse all regions |
| `Ctrl+M, L` | Toggle all regions |
| `Ctrl+/` | Comment/uncomment line |
| `Ctrl+Shift+/` | Block comment |
| `Alt+Up/Down` | Move line up/down |
| `Ctrl+D` (VS Code) | Duplicate line |
| `Ctrl+Shift+K` (VS Code) | Delete line |
| `Ctrl+Shift+B` | Build solution |
| `F5` | Start debugging |
| `Ctrl+F5` | Start without debugging |
| `F9` | Toggle breakpoint |
| `F10` | Step over |
| `F11` | Step into |
| `Shift+F11` | Step out |
| `Ctrl+Shift+F` | Find in files |
| `Ctrl+T` | Go to type/file |
| `Ctrl+Q` | Search everything (Visual Studio) |
| `Ctrl+\, E` | Open error list |
| `Ctrl+W, S` | Open Solution Explorer |

---

## Debugging Tips

**Breakpoints**
```csharp
// Conditional breakpoint: right-click breakpoint -> Conditions
// Hit count: break only on the Nth hit
// Trace point: log message without breaking

// In code:
if (Debugger.IsAttached)
    Debugger.Break();  // Programmatic breakpoint

// Quick debug output
Debug.WriteLine($"Value: {myVar}");  // System.Diagnostics.Debug
```

**Watch expressions in debugger**
```
myList.Count           // Property access
myDict["key"]          // Dictionary lookup
myList.Where(x => x.IsActive).Count()  // LINQ in watch window
((MyType)myObject).MyProp              // Cast then access
```

**Common investigation steps**
1. Read the exception type and message carefully — it usually tells you exactly what went wrong
2. Look at the innermost exception (scroll down in the stack trace)
3. Check that variables are not null before accessing them
4. Verify collection counts match expectations before indexing
5. Check that async code is awaited (missing await is a very common bug)

---

## Common Runtime Exceptions and Their Causes

| Exception | Common Cause | Fix |
|---|---|---|
| `NullReferenceException` | Accessing a member of a null object | Check for null before use; use `?.` operator |
| `ArgumentNullException` | Passing null to a method that doesn't accept it | Validate parameters; use nullable reference types |
| `ArgumentException` | Invalid argument value | Validate input; check method contract |
| `ArgumentOutOfRangeException` | Index or value out of valid range | Check bounds before indexing |
| `IndexOutOfRangeException` | Array index too high | `if (index >= 0 && index < array.Length)` |
| `InvalidCastException` | Cast to incompatible type | Use `is` to check before casting; use `as` for safe cast |
| `InvalidOperationException` | Object in wrong state for the operation | Check state conditions; see message for details |
| `NotImplementedException` | Method body not yet written | Implement the method or remove the placeholder |
| `StackOverflowException` | Infinite recursion | Check for missing base case in recursive method |
| `OutOfMemoryException` | Heap exhausted | Reduce allocations; check for memory leaks |
| `DivideByZeroException` | Division by zero | Check divisor before dividing |
| `FormatException` | String could not be parsed | Use `TryParse` instead of `Parse` |
| `OverflowException` | Arithmetic overflow | Use `checked` block or wider type |
| `TimeoutException` | Operation exceeded time limit | Increase timeout; check for hangs |
| `TaskCanceledException` | CancellationToken was cancelled | Propagate cancellation or handle gracefully |
| `ObjectDisposedException` | Using a disposed object | Check lifecycle; do not use after `Dispose()` |
| `DbUpdateConcurrencyException` | Concurrent EF Core update conflict | Implement optimistic concurrency handling |
| `KeyNotFoundException` | Dictionary key not found | Use `TryGetValue` instead of indexer |
| `IOException` | File or network I/O failure | Wrap in try/catch; check file exists |
| `UnauthorizedAccessException` | No permission to access file or resource | Check permissions; run as appropriate user |

---

## Performance Dos and Don'ts

### String operations
```csharp
// DON'T: string concatenation in a loop creates many allocations
string result = "";
foreach (var item in items)
    result += item.ToString();  // Creates a new string every iteration

// DO: use StringBuilder for many concatenations
var sb = new StringBuilder();
foreach (var item in items)
    sb.Append(item);
string result = sb.ToString();

// DO: use string.Join for simple cases
string result = string.Join(", ", items);

// DO: use interpolation for single expressions
string msg = $"Hello, {name}!";  // Compiler optimizes this
```

### Collections
```csharp
// DON'T: use List.Count in a loop condition if the list changes
for (int i = 0; i < list.Count; i++) { ... }  // list.Count evaluated every iteration

// DO: capture count if list doesn't change
int count = list.Count;
for (int i = 0; i < count; i++) { ... }

// DO: initialize collections with expected capacity to avoid resizing
var list = new List<string>(1000);  // Pre-allocate for 1000 items
var dict = new Dictionary<int, string>(capacity: 500);
```

### LINQ
```csharp
// DON'T: call Count() to check emptiness
if (list.Count() > 0) { ... }   // Enumerates all items

// DO: use Any()
if (list.Any()) { ... }          // Stops at first item

// DON'T: materialize then filter
var all = _context.Books.ToList();    // Loads everything from DB!
var cheap = all.Where(b => b.Price < 10);

// DO: filter in the query
var cheap = _context.Books.Where(b => b.Price < 10).ToList();

// DON'T: LINQ in a tight loop
for (int i = 0; i < 1000000; i++)
    var item = items.FirstOrDefault(x => x.Id == i);  // O(n) lookup each time

// DO: use a dictionary for O(1) lookup
var itemsById = items.ToDictionary(x => x.Id);
for (int i = 0; i < 1000000; i++)
    itemsById.TryGetValue(i, out var item);
```

### Async
```csharp
// DON'T: block on async code
string result = GetDataAsync().Result;   // Deadlock risk
string result = GetDataAsync().GetAwaiter().GetResult();   // Also blocks

// DO: await all the way up
string result = await GetDataAsync();

// DON'T: use Task.Run for I/O-bound work
await Task.Run(() => File.ReadAllText(path));   // Wastes a thread

// DO: use async I/O methods directly
await File.ReadAllTextAsync(path);

// DO: use Task.Run only for CPU-bound work that would block the thread
int result = await Task.Run(() => ExpensiveCpuComputation());
```

### Memory
```csharp
// DO: use Span<T> and Memory<T> to avoid allocations when slicing
ReadOnlySpan<char> span = "hello world".AsSpan();
ReadOnlySpan<char> word = span[0..5];   // No allocation

// DO: use ArrayPool for temporary large arrays
byte[] buffer = ArrayPool<byte>.Shared.Rent(4096);
try { /* use buffer */ }
finally { ArrayPool<byte>.Shared.Return(buffer); }

// DO: dispose IDisposable objects
using var connection = new SqlConnection(connectionString);
using var stream = File.OpenRead(path);
// Both disposed automatically at end of scope

// DON'T: store large objects in static fields — they live forever
static List<byte[]> _cache = new();  // Memory leak if unbounded

// DO: use WeakReference or a bounded cache with eviction
```

### EF Core
```csharp
// DON'T: use tracking for read-only queries
var books = await _context.Books.ToListAsync();  // EF tracks all 10,000 books

// DO: use AsNoTracking for reads
var books = await _context.Books.AsNoTracking().ToListAsync();

// DON'T: N+1 query problem
var orders = await _context.Orders.ToListAsync();
foreach (var order in orders)
{
    Console.WriteLine(order.User.Name);  // Separate query for EACH order's user!
}

// DO: include related data upfront
var orders = await _context.Orders
    .Include(o => o.User)
    .ToListAsync();

// DON'T: load then count
int count = (await _context.Books.ToListAsync()).Count;  // Loads everything

// DO: count in the database
int count = await _context.Books.CountAsync();
```
