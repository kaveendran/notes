# Performance and Profiling

## Why Performance Matters

Imagine two restaurants. Restaurant A takes your order in 30 seconds and serves your food in 10 minutes. Restaurant B makes you wait 5 minutes just to take your order. Both have the same menu. Customers choose Restaurant A.

In software, performance affects user experience directly. A 100ms API response feels instant. A 3-second response feels broken. A 30-second response loses customers permanently.

More practically: performance problems compound. An API that handles 100 requests per second fine but breaks at 500 requests per second means your app falls over the moment it gets popular. Designing for performance from the start is far cheaper than emergency fixes in production.

---

## Where .NET Performance Actually Matters

Before optimising, understand where time goes in a typical web API:

| Operation | Typical cost |
|---|---|
| JSON serialisation/deserialisation | 1–5ms |
| Database query | 5–500ms (varies enormously) |
| HTTP client call | 50–2000ms (network dependent) |
| File I/O | 1–100ms |
| In-memory computation | 0.001–1ms |
| Memory allocation + GC | milliseconds per collection |

The biggest wins come from: reducing database queries, caching expensive computations, and using async correctly. Micro-optimisations (Span<T>, SIMD) matter for CPU-intensive code, not typical web APIs.

---

## BenchmarkDotNet — Micro-Benchmarking

BenchmarkDotNet is the standard tool for measuring performance of C# code precisely. It handles warmup, statistical analysis, and prevents common measurement mistakes.

```bash
dotnet new console -n Benchmarks
cd Benchmarks
dotnet add package BenchmarkDotNet
```

```csharp
// Benchmarks/StringConcatenationBenchmark.cs
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Running;
using System.Text;

// Run the benchmark:
// dotnet run -c Release  (MUST use Release mode — Debug is meaningless for benchmarks)
BenchmarkRunner.Run<StringConcatenationBenchmark>();

[MemoryDiagnoser]       // also measures memory allocations
[SimpleJob]             // default job configuration
public class StringConcatenationBenchmark
{
    private static readonly string[] _words = { "Hello", " ", "World", " from", " .NET" };

    // Method 1: string concatenation with + (creates a new string each time)
    [Benchmark]
    public string StringConcat()
    {
        string result = "";
        foreach (var word in _words)
            result += word;
        return result;
    }

    // Method 2: string.Concat (single allocation)
    [Benchmark]
    public string StringConcatMethod() => string.Concat(_words);

    // Method 3: StringBuilder (best for many concatenations)
    [Benchmark]
    public string StringBuilder()
    {
        var sb = new StringBuilder();
        foreach (var word in _words)
            sb.Append(word);
        return sb.ToString();
    }

    // Method 4: string.Join (clean and efficient for collections)
    [Benchmark(Baseline = true)]
    public string StringJoin() => string.Join("", _words);

    // Method 5: interpolated strings (compiler-optimised in recent .NET)
    [Benchmark]
    public string Interpolation() => $"{_words[0]}{_words[1]}{_words[2]}{_words[3]}{_words[4]}";
}
```

```
// Typical results (Release mode, approximate):
// Method              Mean      Gen0    Allocated
// StringConcat       120 ns    4 allocs  160 B
// StringConcatMethod  45 ns    1 alloc    72 B
// StringBuilder       80 ns    2 allocs  136 B
// StringJoin          40 ns    1 alloc    72 B  ← baseline
// Interpolation       42 ns    1 alloc    72 B
```

---

## Memory: Heap vs Stack

Understanding where memory lives helps you avoid unnecessary garbage collector (GC) pressure.

```
Stack                    Heap
─────                    ─────
Fast allocation          Slower allocation
Fixed size               Variable size
Automatic cleanup        GC manages cleanup
Value types (int, bool,  Reference types (classes,
  struct, enum)            arrays, strings, objects)
```

```csharp
// Stack allocation — no GC pressure
int x = 42;              // on the stack
bool flag = true;        // on the stack
double price = 9.99;     // on the stack

// Heap allocation — GC must eventually collect this
string name = "Alice";   // string is on the heap (reference to it is on the stack)
var list = new List<int>(); // on the heap
var order = new Order();    // on the heap

// Value types in collections get BOXED — moved to heap
object boxed = 42;       // 42 (int) is copied to heap as an object — allocates!
int unboxed = (int)boxed; // copies back to stack

// Avoid boxing:
// BAD: boxing in a non-generic collection
var numbers = new System.Collections.ArrayList();
numbers.Add(42);    // boxes int → allocates on heap

// GOOD: use generic collections (no boxing)
var numbers2 = new List<int>();
numbers2.Add(42);   // no boxing — int stays as int
```

---

## Garbage Collector Basics

The GC periodically scans the heap and frees memory that is no longer reachable. GC pauses ("stop-the-world") are the enemy of low-latency applications.

```
Generation 0 (Gen0): most recently allocated objects
  → collected frequently, pauses < 1ms
Generation 1 (Gen1): objects that survived Gen0
  → collected less often
Generation 2 (Gen2): long-lived objects (static data, caches)
  → collected rarely, pauses can be 10s of ms
Large Object Heap (LOH): objects > 85KB
  → only collected in Gen2, not compacted by default — causes fragmentation
```

**Rule of thumb**: keep objects short-lived (Gen0) or very long-lived (static caches). Avoid mid-lived objects that promote to Gen2 and cause expensive collections.

---

## IDisposable and `using`

Some objects hold unmanaged resources (database connections, file handles, network sockets). The GC does not know about these — you must release them explicitly using `IDisposable`.

```csharp
// BAD: connection never released — connection pool exhausted!
public async Task<string> ReadDataBad()
{
    var connection = new SqliteConnection("Data Source=app.db");
    connection.Open();
    var cmd    = connection.CreateCommand();
    cmd.CommandText = "SELECT Name FROM Products LIMIT 1";
    return (string?)cmd.ExecuteScalar() ?? "none";
    // connection.Dispose() is never called — connection hangs open
}

// GOOD: 'using' calls Dispose() when the block exits (even if an exception is thrown)
public async Task<string> ReadDataGood()
{
    using var connection = new SqliteConnection("Data Source=app.db");
    connection.Open();
    using var cmd = connection.CreateCommand();
    cmd.CommandText = "SELECT Name FROM Products LIMIT 1";
    return (string?)cmd.ExecuteScalar() ?? "none";
    // Dispose() called automatically — connection returned to pool
}

// 'using' is equivalent to try/finally
// using var conn = new Connection();
// is the same as:
// var conn = new Connection();
// try { ... } finally { conn.Dispose(); }
```

---

## Avoiding Common Allocations

### String Allocation

```csharp
// BAD: creates a new string on every call — heap allocation
public string BuildKey(int userId, string action)
    => $"user:{userId}:action:{action}";   // allocates

// BETTER: for hot paths, use string.Intern or a dictionary
// For most cases, string interpolation is fine — don't over-optimise

// BAD: string.Format in a loop
for (int i = 0; i < 1000; i++)
{
    var key = string.Format("item:{0}", i);  // 1000 allocations
}

// BETTER: use StringBuilder for many concatenations in a loop
var sb = new StringBuilder();
for (int i = 0; i < 1000; i++)
{
    sb.Clear();
    sb.Append("item:");
    sb.Append(i);
    var key = sb.ToString();  // one allocation per iteration
}

// BEST for .NET 6+: stackalloc or interpolated string handlers
// Only needed for extremely hot paths
```

### LINQ Allocation

```csharp
// LINQ creates enumerators and intermediate lists — fine for most code
// Avoid in extremely hot paths (called millions of times per second)

// BAD: LINQ in a tight loop — creates many small allocations
for (int i = 0; i < 1_000_000; i++)
{
    var filtered = data.Where(x => x > 5).ToList();  // allocates IEnumerable + List every iteration
}

// BETTER: materialise once, use array/list in loop
var filtered = data.Where(x => x > 5).ToArray();  // allocate once
for (int i = 0; i < 1_000_000; i++)
{
    // use filtered array
}
```

---

## Span<T> — Zero-Copy Data Processing

`Span<T>` is a stack-allocated view over a contiguous block of memory. It lets you slice, parse, and process data without allocating new arrays.

```csharp
// BAD: Substring allocates a new string for every slice
string csv = "Alice,30,London";
string name    = csv.Substring(0, 5);   // new string allocated
string ageStr  = csv.Substring(6, 2);   // new string allocated
int    age     = int.Parse(ageStr);

// GOOD: ReadOnlySpan<char> is a window into the original string — zero allocations
ReadOnlySpan<char> span = "Alice,30,London".AsSpan();
ReadOnlySpan<char> nameSpan = span[..5];   // slice — no allocation
ReadOnlySpan<char> ageSpan  = span[6..8];  // slice — no allocation
int age2 = int.Parse(ageSpan);             // int.Parse accepts Span<char> — no allocation

// Parsing bytes without allocating
byte[] buffer = System.Text.Encoding.UTF8.GetBytes("Hello World");
ReadOnlySpan<byte> bytes = buffer.AsSpan();
ReadOnlySpan<byte> hello = bytes[..5];   // "Hello" — no allocation

// When to use Span<T>:
// - Parsing large text files
// - Network protocol parsing
// - High-frequency path (called >100k/s)
// - Processing binary data

// Limitations:
// - Cannot be stored in a field (it's stack-only)
// - Cannot be used with async methods (async methods capture to heap)
// - For async contexts, use Memory<T> instead
```

---

## Caching: IMemoryCache

Caching stores the result of expensive operations (database queries, HTTP calls, computations) so subsequent requests get the answer instantly from memory.

```bash
# IMemoryCache is built into ASP.NET Core — no extra package needed
# Registration
builder.Services.AddMemoryCache();
```

```csharp
// BookStore.Api/Services/CachedBookService.cs
public class CachedBookService
{
    private readonly IBookRepository _repository;
    private readonly IMemoryCache    _cache;
    private static readonly TimeSpan CacheDuration = TimeSpan.FromMinutes(5);

    public CachedBookService(IBookRepository repository, IMemoryCache cache)
    {
        _repository = repository;
        _cache      = cache;
    }

    public async Task<Book?> GetByIdAsync(int bookId)
    {
        var cacheKey = $"book:{bookId}";

        // Try cache first — if hit, return without hitting database
        if (_cache.TryGetValue(cacheKey, out Book? cached))
        {
            return cached;  // cache hit — no database call
        }

        // Cache miss — query database
        var book = await _repository.GetByIdAsync(bookId);

        if (book is not null)
        {
            // Cache the result with expiry options
            var options = new MemoryCacheEntryOptions
            {
                AbsoluteExpirationRelativeToNow = CacheDuration,  // expires 5 min from now
                SlidingExpiration = TimeSpan.FromMinutes(2),       // resets timer on access
                Priority = CacheItemPriority.Normal                // eviction priority under memory pressure
            };
            _cache.Set(cacheKey, book, options);
        }

        return book;
    }

    public async Task<IReadOnlyList<Book>> GetAllAsync()
    {
        const string cacheKey = "books:all";

        if (_cache.TryGetValue(cacheKey, out IReadOnlyList<Book>? cached))
            return cached!;

        var books = await _repository.GetAllAsync();
        _cache.Set(cacheKey, books, TimeSpan.FromMinutes(5));
        return books;
    }

    // Invalidate cache when data changes
    public async Task UpdateBookAsync(Book book)
    {
        await _repository.UpdateAsync(book);

        // Remove stale cache entries
        _cache.Remove($"book:{book.Id}");
        _cache.Remove("books:all");
    }
}
```

---

## Caching: IDistributedCache (Redis)

`IMemoryCache` is in-process (lost on restart, not shared between instances). For multi-instance deployments, use a distributed cache like Redis.

```bash
dotnet add package Microsoft.Extensions.Caching.StackExchangeRedis
```

```csharp
// Program.cs
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration.GetConnectionString("Redis")
        ?? "localhost:6379";
    options.InstanceName  = "bookstore:";  // prefix all keys
});
```

```csharp
// Service using IDistributedCache
public class DistributedCachedBookService
{
    private readonly IBookRepository   _repository;
    private readonly IDistributedCache _cache;
    private static readonly JsonSerializerOptions _jsonOptions = new() { PropertyNameCaseInsensitive = true };

    public DistributedCachedBookService(IBookRepository repository, IDistributedCache cache)
    {
        _repository = repository;
        _cache      = cache;
    }

    public async Task<Book?> GetByIdAsync(int bookId, CancellationToken ct = default)
    {
        var cacheKey = $"book:{bookId}";

        // Try Redis first
        var cached = await _cache.GetStringAsync(cacheKey, ct);
        if (cached is not null)
            return JsonSerializer.Deserialize<Book>(cached, _jsonOptions);

        // Cache miss — hit database
        var book = await _repository.GetByIdAsync(bookId);
        if (book is not null)
        {
            var options = new DistributedCacheEntryOptions
            {
                AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5)
            };
            await _cache.SetStringAsync(
                cacheKey,
                JsonSerializer.Serialize(book, _jsonOptions),
                options,
                ct
            );
        }

        return book;
    }

    public async Task InvalidateAsync(int bookId, CancellationToken ct = default)
    {
        await _cache.RemoveAsync($"book:{bookId}", ct);
    }
}
```

---

## Response Caching in ASP.NET Core

Response caching caches entire HTTP responses so identical requests return cached responses without executing the controller at all.

```csharp
// Program.cs
builder.Services.AddResponseCaching();

// ...

app.UseResponseCaching();  // MUST come before MapControllers/MapEndpoints
app.MapControllers();
```

```csharp
// Controller
[HttpGet("{id:int}")]
[ResponseCache(Duration = 300, VaryByQueryKeys = new[] { "id" })]  // cache 5 minutes
public async Task<IActionResult> GetBook(int id)
{
    var book = await _bookService.GetByIdAsync(id);
    return book is null ? NotFound() : Ok(book);
}

// Cache the list endpoint for 60 seconds
[HttpGet]
[ResponseCache(Duration = 60, VaryByQueryKeys = new[] { "*" })]
public async Task<IActionResult> GetAll([FromQuery] int page = 1)
{
    var books = await _bookService.GetAllAsync(page);
    return Ok(books);
}
```

---

## Output Caching (ASP.NET Core 7+)

Output caching is more powerful than response caching — it supports tagging, programmatic invalidation, and policies.

```csharp
// Program.cs
builder.Services.AddOutputCache(options =>
{
    // Default policy: cache for 60 seconds
    options.AddBasePolicy(builder => builder.Expire(TimeSpan.FromSeconds(60)));

    // Named policy for specific endpoints
    options.AddPolicy("BooksPolicy", builder =>
        builder.Expire(TimeSpan.FromMinutes(5))
               .Tag("books")              // tag for invalidation
               .SetVaryByQuery("page", "pageSize")
    );
});

app.UseOutputCache();
```

```csharp
// Endpoint with output cache
[HttpGet]
[OutputCache(PolicyName = "BooksPolicy")]
public async Task<IActionResult> GetAll([FromQuery] int page = 1)
{
    var books = await _bookService.GetAllAsync(page);
    return Ok(books);
}

// Invalidate all "books" tagged cache entries (e.g., after a write)
[HttpPost]
public async Task<IActionResult> Create(
    [FromBody] CreateBookRequest request,
    [FromServices] IOutputCacheStore cacheStore,
    CancellationToken ct)
{
    var book = await _bookService.CreateAsync(request);
    await cacheStore.EvictByTagAsync("books", ct);  // invalidate all book caches
    return CreatedAtAction(nameof(GetAll), book);
}
```

---

## Async Everywhere

Blocking synchronous calls in async code wastes threads. Each blocked thread consumes ~1MB of stack memory and cannot serve other requests.

```csharp
// BAD: synchronous calls block the thread
[HttpGet("{id}")]
public IActionResult GetBook(int id)
{
    var book = _context.Books.Find(id);  // blocks thread while database responds
    return book is null ? NotFound() : Ok(book);
}

// GOOD: async frees the thread while waiting for I/O
[HttpGet("{id}")]
public async Task<IActionResult> GetBookAsync(int id)
{
    var book = await _context.Books.FindAsync(id);  // thread released during I/O
    return book is null ? NotFound() : Ok(book);
}

// BAD: .Result and .Wait() block threads and can cause deadlocks
public Book GetBookSync(int id)
{
    return _context.Books.FindAsync(id).Result;   // blocks, can deadlock!
}

// GOOD: await all the way up
public async Task<Book?> GetBookAsync(int id)
{
    return await _context.Books.FindAsync(id);    // non-blocking
}

// BAD: fire-and-forget without handling exceptions
_ = ProcessOrderAsync(order);  // exceptions are silently swallowed

// GOOD: use background services for fire-and-forget
// IBackgroundJobClient.Enqueue(() => ProcessOrder(order));
// Or: Channel<T> with a hosted service consumer
```

---

## Database Query Optimisation

```csharp
// BAD: loading all data, filtering in memory
var allBooks    = await _context.Books.ToListAsync();       // 10,000 rows loaded
var cheapBooks  = allBooks.Where(b => b.Price < 20).ToList(); // filtered in memory

// GOOD: filter in the database
var cheapBooks = await _context.Books
    .Where(b => b.Price < 20)           // WHERE clause in SQL
    .ToListAsync();                     // only matching rows returned

// BAD: N+1 problem
var orders = await _context.Orders.ToListAsync();
foreach (var order in orders)
{
    var customer = await _context.Customers.FindAsync(order.CustomerId);  // N queries!
    Console.WriteLine($"{customer.Name}: {order.Total}");
}

// GOOD: eager loading with Include
var orders = await _context.Orders
    .Include(o => o.Customer)   // one SQL JOIN — no extra queries
    .ToListAsync();

foreach (var order in orders)
    Console.WriteLine($"{order.Customer.Name}: {order.Total}");

// BAD: loading full entity when you only need two columns
var names = await _context.Books.ToListAsync();  // loads all columns
var titles = names.Select(b => b.Title).ToList();

// GOOD: project to only needed columns
var titles = await _context.Books
    .Select(b => new { b.Title, b.Price })  // SELECT Title, Price — not SELECT *
    .ToListAsync();

// BAD: using Count() to check existence
if (await _context.Books.CountAsync() > 0) ...  // scans entire table

// GOOD: AnyAsync is much faster for existence check
if (await _context.Books.AnyAsync()) ...  // stops at first row found
```

---

## Complete Performance Example

```csharp
// BookStore.Api/Controllers/OptimisedBooksController.cs
[ApiController]
[Route("api/books-optimised")]
public class OptimisedBooksController : ControllerBase
{
    private readonly BookStoreContext _context;
    private readonly IMemoryCache     _cache;

    public OptimisedBooksController(BookStoreContext context, IMemoryCache cache)
    {
        _context = context;
        _cache   = cache;
    }

    // Optimised: AsNoTracking + Select projection + caching
    [HttpGet]
    [OutputCache(Duration = 60)]
    public async Task<IActionResult> GetPublished(
        [FromQuery] int page     = 1,
        [FromQuery] int pageSize = 20,
        CancellationToken ct = default)
    {
        var cacheKey = $"books:page:{page}:size:{pageSize}";
        if (_cache.TryGetValue(cacheKey, out object? cached))
            return Ok(cached);

        var books = await _context.Books
            .AsNoTracking()                          // no change tracking overhead
            .Where(b => b.IsAvailable)               // filter in DB
            .OrderBy(b => b.Title)                   // sort in DB
            .Skip((page - 1) * pageSize)             // pagination in DB
            .Take(pageSize)
            .Select(b => new                         // project to minimal DTO
            {
                b.Id,
                b.Title,
                b.Author,
                b.Price
            })
            .ToListAsync(ct);

        var totalCount = await _context.Books
            .AsNoTracking()
            .CountAsync(b => b.IsAvailable, ct);

        var result = new { Items = books, TotalCount = totalCount, Page = page };
        _cache.Set(cacheKey, result, TimeSpan.FromSeconds(60));

        return Ok(result);
    }

    // Optimised: check existence with AnyAsync, not CountAsync
    [HttpGet("exists/{id:int}")]
    public async Task<IActionResult> Exists(int id, CancellationToken ct)
    {
        var exists = await _context.Books.AnyAsync(b => b.Id == id, ct);
        return Ok(new { exists });
    }
}
```

---

## Common Mistakes and How to Fix Them

### Mistake 1: Synchronous blocking in async context

```csharp
// BAD: blocks the thread — kills throughput under load
public async Task<IActionResult> Get(int id)
{
    var book = _context.Books.Find(id);  // .Find() is sync — blocks
    return Ok(book);
}

// FIX
var book = await _context.Books.FindAsync(id);
```

### Mistake 2: Loading all rows to count them

```csharp
// BAD: loads every row into memory just to count
var count = (await _context.Books.ToListAsync()).Count;

// FIX: CountAsync goes directly to SQL COUNT(*)
var count = await _context.Books.CountAsync();
```

### Mistake 3: Not evicting cache after writes

```csharp
// BAD: cache shows stale data after update
await _context.SaveChangesAsync();  // book updated
// cache still has old version — users see outdated data for up to 5 minutes

// FIX: remove the cache entry after mutation
await _context.SaveChangesAsync();
_cache.Remove($"book:{book.Id}");
_cache.Remove("books:all");
```

### Mistake 4: Caching too aggressively

```csharp
// BAD: caching user-specific data in a shared cache
_cache.Set("current-user", user, TimeSpan.FromMinutes(10));
// Next request might see a different user's data!

// FIX: include user identity in cache key
var userId   = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
var cacheKey = $"user:{userId}:profile";
_cache.Set(cacheKey, profile, TimeSpan.FromMinutes(10));
```

---

## Exercises

---

**Exercise 1 — Benchmark string concatenation**
Set up BenchmarkDotNet. Benchmark four approaches to building a comma-separated string from an array of 100 strings: `+` operator in loop, `StringBuilder`, `string.Join`, `string.Concat`. Which is fastest?

```csharp
// Solution
[MemoryDiagnoser]
public class StringBenchmarks
{
    private readonly string[] _items = Enumerable.Range(1, 100).Select(i => i.ToString()).ToArray();

    [Benchmark] public string PlusOperator() { string s = ""; foreach (var i in _items) s += i + ","; return s; }
    [Benchmark] public string StringBuilder() { var sb = new StringBuilder(); foreach (var i in _items) { sb.Append(i); sb.Append(','); } return sb.ToString(); }
    [Benchmark(Baseline = true)] public string StringJoin() => string.Join(",", _items);
    [Benchmark] public string StringConcat() => string.Concat(_items.Select(i => i + ","));
}
// Expected: StringJoin and StringBuilder are fastest, + operator is worst
```

---

**Exercise 2 — Benchmark LINQ vs for loop**
Benchmark summing integers in a `List<int>` (1,000 items) using: LINQ `.Sum()`, a `for` loop, a `foreach` loop, and `Span<int>`.

```csharp
// Solution
[MemoryDiagnoser]
public class SumBenchmarks
{
    private readonly List<int> _list = Enumerable.Range(1, 1000).ToList();
    private readonly int[]     _array = Enumerable.Range(1, 1000).ToArray();

    [Benchmark(Baseline = true)] public int LinqSum() => _list.Sum();
    [Benchmark] public int ForLoop() { int s = 0; for (int i = 0; i < _list.Count; i++) s += _list[i]; return s; }
    [Benchmark] public int ForeachLoop() { int s = 0; foreach (var v in _list) s += v; return s; }
    [Benchmark] public int SpanSum() { int s = 0; foreach (var v in _array.AsSpan()) s += v; return s; }
}
// SpanSum and raw for loop are fastest; LINQ has slight overhead from enumerator allocation
```

---

**Exercise 3 — Add IMemoryCache to an API endpoint**
Add in-memory caching to `GET /api/books/{id}`. Cache for 5 minutes. Verify via logs that the second request does not hit the database.

```csharp
// Solution
[HttpGet("{id:int}")]
public async Task<IActionResult> GetById(int id, CancellationToken ct)
{
    var key = $"book:{id}";
    if (_cache.TryGetValue(key, out Book? book))
    {
        _logger.LogInformation("Cache hit for book {Id}", id);
        return book is null ? NotFound() : Ok(book);
    }

    _logger.LogInformation("Cache miss for book {Id}, querying database", id);
    book = await _context.Books.AsNoTracking().FirstOrDefaultAsync(b => b.Id == id, ct);

    _cache.Set(key, book, TimeSpan.FromMinutes(5));
    return book is null ? NotFound() : Ok(book);
}
```

---

**Exercise 4 — Redis distributed cache**
Install StackExchange.Redis. Configure `IDistributedCache` with Redis in `docker-compose.yml`. Cache a book list response. Verify the second request returns the cached result.

```bash
# Solution — add to docker-compose.yml
redis:
  image: redis:7-alpine
  ports: ["6379:6379"]
```

```csharp
// Program.cs
builder.Services.AddStackExchangeRedisCache(o =>
    o.Configuration = "localhost:6379");

// Service
public async Task<List<Book>> GetBooksAsync()
{
    const string key = "books:all";
    var cached = await _cache.GetStringAsync(key);
    if (cached is not null) return JsonSerializer.Deserialize<List<Book>>(cached)!;

    var books = await _context.Books.AsNoTracking().ToListAsync();
    await _cache.SetStringAsync(key, JsonSerializer.Serialize(books),
        new DistributedCacheEntryOptions { AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5) });
    return books;
}
```

---

**Exercise 5 — Output caching**
Add output caching to the books list endpoint with a 60-second expiry and a tag "books". Add a cache invalidation call in the POST endpoint.

```csharp
// Solution — in Program.cs
builder.Services.AddOutputCache(opts =>
    opts.AddPolicy("books", b => b.Expire(TimeSpan.FromSeconds(60)).Tag("books")));
app.UseOutputCache();

// Controller
[HttpGet]
[OutputCache(PolicyName = "books")]
public async Task<IActionResult> GetAll() { ... }

[HttpPost]
public async Task<IActionResult> Create(
    [FromBody] CreateBookRequest req,
    [FromServices] IOutputCacheStore store,
    CancellationToken ct)
{
    var book = await CreateBookAsync(req);
    await store.EvictByTagAsync("books", ct);
    return CreatedAtAction(nameof(GetAll), book);
}
```

---

**Exercise 6 — Span<T> parsing**
Write a method that parses a CSV line `"Alice,30,London"` using `ReadOnlySpan<char>` without allocating any intermediate strings. Return a record `PersonInfo(string Name, int Age, string City)`.

```csharp
// Solution
public record PersonInfo(string Name, int Age, string City);

public static PersonInfo ParseCsvLine(ReadOnlySpan<char> line)
{
    int first  = line.IndexOf(',');
    int second = line[(first + 1)..].IndexOf(',') + first + 1;

    var name = line[..first].ToString();         // allocate only for final output
    var age  = int.Parse(line[(first + 1)..second]);
    var city = line[(second + 1)..].ToString();

    return new PersonInfo(name, age, city);
}

// Usage — no intermediate string allocations during parsing
var info = ParseCsvLine("Alice,30,London".AsSpan());
Console.WriteLine($"{info.Name} is {info.Age} from {info.City}");
```

---

**Exercise 7 — IDisposable pattern**
Create a `DatabaseConnection` class that implements `IDisposable`. Use it in a method with `using`. Verify that `Dispose` is called even when an exception is thrown.

```csharp
// Solution
public class DatabaseConnection : IDisposable
{
    private bool _disposed = false;
    public DatabaseConnection() => Console.WriteLine("Connection opened");

    public void Execute(string sql) => Console.WriteLine($"Executing: {sql}");

    public void Dispose()
    {
        if (!_disposed)
        {
            Console.WriteLine("Connection closed");
            _disposed = true;
        }
    }
}

public void RunQuery()
{
    try
    {
        using var conn = new DatabaseConnection();
        conn.Execute("SELECT 1");
        throw new Exception("Something went wrong");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Caught: {ex.Message}");
    }
    // Output:
    // Connection opened
    // Executing: SELECT 1
    // Connection closed   ← Dispose called even after exception
    // Caught: Something went wrong
}
```

---

**Exercise 8 — Async correctness audit**
Review the following methods. Identify which are incorrectly using `.Result` or `.Wait()` and fix them.

```csharp
// Exercise code
public Book? GetBook1(int id) => _context.Books.FindAsync(id).Result;           // BAD
public async Task<Book?> GetBook2(int id) => _context.Books.Find(id);           // BAD - sync Find
public void SaveBook(Book b) { _context.Books.Add(b); _context.SaveChanges(); } // BAD - sync save
public async Task<int> CountBooks() => await _context.Books.CountAsync();       // GOOD

// Solutions
public async Task<Book?>  GetBook1Fixed(int id)  => await _context.Books.FindAsync(id);
public async Task<Book?>  GetBook2Fixed(int id)  => await _context.Books.FindAsync(id);
public async Task         SaveBookFixed(Book b)  { _context.Books.Add(b); await _context.SaveChangesAsync(); }
```

---

**Exercise 9 — Benchmark EF Core: tracked vs untracked**
Benchmark querying 100 books from a seeded in-memory database with and without `AsNoTracking()`. Measure both time and allocations.

```csharp
// Solution
[MemoryDiagnoser]
public class EFCoreBenchmarks
{
    private DbContextOptions<BookStoreContext> _options;

    [GlobalSetup]
    public void Setup()
    {
        _options = new DbContextOptionsBuilder<BookStoreContext>()
            .UseInMemoryDatabase("bench-db")
            .Options;
        using var ctx = new BookStoreContext(_options);
        ctx.Books.AddRange(Enumerable.Range(1, 100).Select(i => new Book { Title = $"Book{i}", Author = "A", Price = i }));
        ctx.SaveChanges();
    }

    [Benchmark(Baseline = true)]
    public async Task<List<Book>> WithTracking()
    {
        using var ctx = new BookStoreContext(_options);
        return await ctx.Books.ToListAsync();
    }

    [Benchmark]
    public async Task<List<Book>> WithoutTracking()
    {
        using var ctx = new BookStoreContext(_options);
        return await ctx.Books.AsNoTracking().ToListAsync();
    }
}
// AsNoTracking is typically ~20-30% faster and allocates less
```

---

**Exercise 10 — Cache invalidation strategy**
Implement a `BookCacheService` with methods `GetAsync(int id)`, `SetAsync(Book book)`, and `InvalidateAsync(int id)`. Use `IMemoryCache`. Test that after `InvalidateAsync`, the next `GetAsync` calls the underlying repository.

```csharp
// Solution
public class BookCacheService
{
    private readonly IBookRepository _repo;
    private readonly IMemoryCache    _cache;

    public BookCacheService(IBookRepository repo, IMemoryCache cache)
    { _repo = repo; _cache = cache; }

    public async Task<Book?> GetAsync(int id)
    {
        var key = $"book:{id}";
        if (_cache.TryGetValue(key, out Book? cached)) return cached;
        var book = await _repo.GetByIdAsync(id);
        if (book is not null) _cache.Set(key, book, TimeSpan.FromMinutes(5));
        return book;
    }

    public void SetAsync(Book book) => _cache.Set($"book:{book.Id}", book, TimeSpan.FromMinutes(5));

    public void InvalidateAsync(int id) => _cache.Remove($"book:{id}");
}

// Test (using Moq)
var mockRepo  = new Mock<IBookRepository>();
var memCache  = new MemoryCache(new MemoryCacheOptions());
var svc       = new BookCacheService(mockRepo.Object, memCache);

mockRepo.Setup(r => r.GetByIdAsync(1)).ReturnsAsync(new Book { Id = 1, Title = "Test" });

var b1 = await svc.GetAsync(1);   // hits repo
var b2 = await svc.GetAsync(1);   // hits cache
svc.InvalidateAsync(1);
var b3 = await svc.GetAsync(1);   // hits repo again

mockRepo.Verify(r => r.GetByIdAsync(1), Times.Exactly(2));  // called twice: first and after invalidation
```

---

## Key Takeaways

- Measure before optimising: use BenchmarkDotNet for micro-benchmarks and profiling tools for real app bottlenecks. Do not guess.
- The biggest performance wins in web APIs come from: avoiding N+1 queries (use `Include`), filtering in SQL not in C# memory, and caching expensive results.
- Use `AsNoTracking()` for all read-only EF Core queries — reduces memory use and CPU time.
- `IDisposable` and `using` are mandatory for any object that holds a database connection, file handle, or network socket.
- `Span<T>` eliminates allocations in parsing-heavy code, but cannot be used with `async` methods (use `Memory<T>` instead).
- `IMemoryCache` caches data in the current process — fast but lost on restart and not shared between instances. Use `IDistributedCache` (Redis) for multi-instance deployments.
- Output caching caches entire HTTP responses; tag-based invalidation allows precise cache clearing after writes.
- Always `await` I/O operations — never use `.Result` or `.Wait()` in async code. They block threads and can cause deadlocks.
- GC pauses hurt latency. Keep objects short-lived (Gen0) or long-lived (static caches). Avoid mid-lifecycle objects that promote to Gen2.
- Boxing (value types in object containers, non-generic collections) causes hidden heap allocations. Use generic types (`List<int>` not `ArrayList`).
