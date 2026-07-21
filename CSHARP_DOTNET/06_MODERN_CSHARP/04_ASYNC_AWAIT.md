# Async/Await and Asynchronous Programming

## Why Does Async Programming Exist?

Imagine you're at a restaurant. You sit down and order food. Now, two possible scenarios:

**Synchronous (blocking):**
You walk to the kitchen counter and stand there, staring at the chef, waiting until your food is ready. You cannot do anything else — no talking to friends, no looking at your phone — you just wait. When the food is done (10 minutes later), you take it and sit down.

**Asynchronous (non-blocking):**
You give your order to a waiter. You go back to your table. You chat, check your phone, eat some bread. When the food is ready, the waiter brings it to you. You were free to do other things while the kitchen worked.

Programs face this exact problem. Operations like:
- Reading a file from disk
- Making a web request
- Querying a database
- Waiting for user input

...can take a long time. Without async, your program stands at the counter staring. Everything else freezes. In a desktop app, the window stops responding. In a web server, no other requests can be handled.

**Async programming** means "start this long operation, but don't freeze — come back when it's done."

---

## Thread vs Task

Before async, the traditional approach was to use **threads** — run slow code on a separate thread so the main thread stays free.

```csharp
// OLD WAY: Threads — complex, error-prone
Thread thread = new Thread(() =>
{
    // Run this on another thread
    string data = File.ReadAllText("bigfile.txt"); // Blocks THAT thread, not the main one
    Console.WriteLine("File loaded");
});
thread.Start();
// Continuing on main thread while the file loads
```

Threads are low-level and hard to manage. **Tasks** and **async/await** are the modern, high-level replacement.

A `Task` represents "a unit of work that will complete in the future." It may or may not use a thread internally — C# manages the details.

---

## The `async` and `await` Keywords

```csharp
// A method marked 'async' can use 'await' inside it
// 'async' alone does nothing — it's just permission to use 'await'
async Task DoSomethingAsync()
{
    Console.WriteLine("Starting...");

    // 'await' means: "start this, but don't block — come back when done"
    // While waiting, the calling code can continue other work
    await Task.Delay(1000); // Wait 1 second (simulates a slow operation)

    Console.WriteLine("Done after 1 second!");
}
```

### Return Types

| If the method returns... | Use this async return type |
|---|---|
| Nothing (`void`) | `Task` |
| A value (e.g., `int`) | `Task<int>` |
| Nothing, in an event handler | `async void` (special case — avoid otherwise) |

```csharp
// Async method returning nothing
async Task PrintDelayedAsync(string message, int delayMs)
{
    await Task.Delay(delayMs);
    Console.WriteLine(message);
}

// Async method returning a value
async Task<int> GetDataAsync()
{
    await Task.Delay(500); // Simulate fetching data
    return 42;             // Return the "fetched" value
}

// Calling them
await PrintDelayedAsync("Hello!", 1000); // Wait for this to finish

int value = await GetDataAsync();        // Wait for the task AND get its result
Console.WriteLine($"Got: {value}");      // Got: 42
```

---

## How `await` Actually Works

When you write `await someTask`:

1. The method checks if the task is already done. If yes, continue immediately.
2. If not done, the method **suspends** at this point (like bookmarking the page).
3. The calling code gets control back (it's no longer blocked).
4. When the task completes, the method **resumes** from where it left off.

```csharp
async Task DemoAsync()
{
    Console.WriteLine("A — before await");   // Runs immediately

    await Task.Delay(2000);                  // Method suspends here for 2 seconds
                                             // The caller gets control during this wait

    Console.WriteLine("B — after await");    // Runs when the 2 seconds are up
}

async Task MainAsync()
{
    Task demo = DemoAsync(); // Starts DemoAsync, which prints "A" then suspends

    Console.WriteLine("C — in main, while demo is waiting"); // Runs while demo waits

    await demo; // Wait for demo to finish

    Console.WriteLine("D — after demo finished"); // Runs last
}
```

**Output:**
```
A — before await
C — in main, while demo is waiting
B — after await
D — after demo finished
```

> **What do you think happens?** If you call `DemoAsync()` WITHOUT `await`, does your code wait for it?
>
> **Answer:** No! Without `await`, the method starts but your code moves on immediately. The task runs independently in the background. This is usually a bug — you miss exceptions and can't get the return value.

---

## Simulating Real Async Operations

In real apps, async operations come from I/O: files, HTTP, databases. Let's simulate them:

```csharp
// Simulate reading from a database (takes 500ms)
static async Task<string> ReadFromDatabaseAsync(int userId)
{
    Console.WriteLine($"[DB] Starting query for user {userId}...");
    await Task.Delay(500); // Simulate network/disk latency
    Console.WriteLine($"[DB] Query complete for user {userId}.");
    return $"User_{userId}_Data";
}

// Simulate calling a web API (takes 300ms)
static async Task<string> CallApiAsync(string endpoint)
{
    Console.WriteLine($"[API] Calling {endpoint}...");
    await Task.Delay(300);
    Console.WriteLine($"[API] Response received from {endpoint}.");
    return $"{{\"data\": \"response from {endpoint}\"}}";
}

// Simulate writing to a file (takes 200ms)
static async Task WriteToFileAsync(string filename, string content)
{
    Console.WriteLine($"[File] Writing {filename}...");
    await Task.Delay(200);
    Console.WriteLine($"[File] {filename} written.");
}
```

Using them one-at-a-time (sequential):

```csharp
static async Task SequentialAsync()
{
    var start = DateTime.Now;

    string userData = await ReadFromDatabaseAsync(1);  // 500ms
    string apiData  = await CallApiAsync("/users");    // 300ms
    await WriteToFileAsync("output.txt", userData);    // 200ms

    Console.WriteLine($"Sequential time: {(DateTime.Now - start).TotalMilliseconds:F0}ms");
    // ~1000ms total (500 + 300 + 200)
}
```

---

## Task.WhenAll — Run Multiple Tasks in Parallel

Why wait for each one to finish before starting the next, if they're independent?

```csharp
static async Task ParallelAsync()
{
    var start = DateTime.Now;

    // Start ALL three at once — don't await yet
    Task<string> dbTask   = ReadFromDatabaseAsync(1);
    Task<string> apiTask  = CallApiAsync("/users");
    Task writeTask        = WriteToFileAsync("output.txt", "data");

    // Now wait for ALL of them to complete
    // Task.WhenAll waits until the LAST one finishes
    await Task.WhenAll(dbTask, apiTask, writeTask);

    string userData = dbTask.Result;  // Already done — just get the value
    string apiData  = apiTask.Result;

    Console.WriteLine($"Parallel time: {(DateTime.Now - start).TotalMilliseconds:F0}ms");
    // ~500ms total (limited by the slowest: DB at 500ms, all run concurrently)
}
```

**Output comparison:**
```
Sequential time: ~1000ms
Parallel time:   ~500ms
```

The parallel version is twice as fast because all three operations ran simultaneously.

---

## Task.WhenAny — First One to Finish

```csharp
// Use WhenAny when you want to react to whichever task finishes first
static async Task<string> GetFastestDataAsync()
{
    // Try multiple data sources — use whichever responds first
    Task<string> source1 = SimulateServerAsync("Server1", 800);
    Task<string> source2 = SimulateServerAsync("Server2", 400);
    Task<string> source3 = SimulateServerAsync("Server3", 600);

    // Wait for the FIRST one to complete
    Task<string> winner = await Task.WhenAny(source1, source2, source3);

    return await winner; // Get the result of the winner
}

static async Task<string> SimulateServerAsync(string name, int delayMs)
{
    await Task.Delay(delayMs);
    return $"Response from {name}";
}

// Usage
string fastest = await GetFastestDataAsync();
Console.WriteLine($"First response: {fastest}"); // Response from Server2 (400ms)
```

---

## CancellationToken — Cancelling Long Operations

What if the user clicks "Cancel" while an operation is in progress? CancellationToken handles this.

```csharp
static async Task<string> LoadDataWithCancellationAsync(CancellationToken cancellationToken)
{
    Console.WriteLine("Starting data load...");

    for (int i = 0; i < 10; i++)
    {
        // Check if cancellation was requested
        cancellationToken.ThrowIfCancellationRequested();

        Console.WriteLine($"  Loading chunk {i + 1}/10...");
        await Task.Delay(200, cancellationToken); // Also cancellable
    }

    return "All data loaded!";
}
```

```csharp
// Create a cancellation token source — you use this to trigger cancellation
var cts = new CancellationTokenSource();

// Set a timeout: automatically cancel after 1 second
cts.CancelAfter(TimeSpan.FromSeconds(1));

try
{
    string result = await LoadDataWithCancellationAsync(cts.Token);
    Console.WriteLine(result);
}
catch (OperationCanceledException)
{
    Console.WriteLine("Operation was cancelled!");
}

// Or cancel manually (e.g., user presses Cancel button)
var cts2 = new CancellationTokenSource();

// Start the operation
var task = LoadDataWithCancellationAsync(cts2.Token);

// After 500ms, cancel it (simulating user clicking Cancel)
await Task.Delay(500);
cts2.Cancel();

try
{
    await task;
}
catch (OperationCanceledException)
{
    Console.WriteLine("User cancelled the operation.");
}
```

---

## ConfigureAwait — A Note for Library Writers

By default, after an `await`, execution resumes on the same context (important for UI apps). In library code that doesn't need the UI context, add `.ConfigureAwait(false)` for performance:

```csharp
// In library/service code (not UI code):
static async Task<string> LibraryMethodAsync()
{
    string result = await SomeIoOperationAsync().ConfigureAwait(false);
    // ^^^ Don't resume on UI thread — we don't need it
    // This avoids deadlocks in some scenarios and is slightly faster
    return result.ToUpper();
}

// In UI/application code: don't use ConfigureAwait(false)
// because you usually need to update the UI from the original context
async void Button_Click(object sender, EventArgs e)
{
    string data = await GetDataAsync(); // No ConfigureAwait — need to update UI
    textBox.Text = data;                // Must run on UI thread
}
```

**Rule of thumb:** Use `ConfigureAwait(false)` in library code. Omit it in application/UI code.

---

## Common Mistakes to Avoid

### Mistake 1: `async void` (except event handlers)

```csharp
// WRONG — async void (not event handler)
async void DoSomethingBadAsync()
{
    await Task.Delay(100);
    throw new Exception("Something went wrong");
    // This exception cannot be caught by the caller — it crashes the app!
}

// RIGHT — return Task
async Task DoSomethingGoodAsync()
{
    await Task.Delay(100);
    throw new Exception("Something went wrong");
    // Caller can catch this with try/catch around the await
}

// OK — async void for event handlers only
async void Button_Clicked(object sender, EventArgs e)
{
    await DoSomethingGoodAsync(); // This is fine in event handlers
}
```

### Mistake 2: `.Result` or `.Wait()` — Blocking on Async Code

```csharp
// WRONG — can cause deadlocks, especially in UI apps or ASP.NET
string result = GetDataAsync().Result; // BLOCKS the thread!
GetDataAsync().Wait();                  // Also blocks!

// RIGHT — always await
string result = await GetDataAsync();
```

### Mistake 3: Not Awaiting a Task

```csharp
// WRONG — fire and forget without understanding consequences
public void ProcessData()
{
    SaveDataAsync(); // Not awaited! Exceptions are silently swallowed!
    Console.WriteLine("Saved"); // This might run BEFORE the save completes!
}

// RIGHT — await it
public async Task ProcessDataAsync()
{
    await SaveDataAsync(); // Now you know when it's done and exceptions propagate
    Console.WriteLine("Saved"); // Runs AFTER save completes
}
```

### Mistake 4: Not Making Async Methods All the Way Up

```csharp
// WRONG — mixing sync and async creates awkward code
public string GetUserName(int id)
{
    return GetUserAsync(id).Result; // Deadlock risk!
}

// RIGHT — async all the way up
public async Task<string> GetUserNameAsync(int id)
{
    return await GetUserAsync(id);
}
```

---

## Complete Example: Async File Reader

```csharp
using System.IO;

class AsyncFileProcessor
{
    // Reads a file asynchronously, processes each line
    public static async Task<List<string>> ReadAndFilterAsync(
        string filePath,
        Func<string, bool> lineFilter,
        CancellationToken cancellationToken = default)
    {
        var results = new List<string>();

        // StreamReader provides async reading
        using var reader = new StreamReader(filePath);

        string? line;
        int lineNumber = 0;

        while ((line = await reader.ReadLineAsync()) != null)
        {
            cancellationToken.ThrowIfCancellationRequested();

            lineNumber++;
            if (lineFilter(line))
            {
                results.Add($"[Line {lineNumber}] {line}");
            }
        }

        return results;
    }

    // Write results to a file asynchronously
    public static async Task WriteResultsAsync(string filePath, IEnumerable<string> lines)
    {
        using var writer = new StreamWriter(filePath, append: false);
        foreach (string line in lines)
        {
            await writer.WriteLineAsync(line);
        }
    }
}

// Usage (in a real app — using File.WriteAllText to create a test file first)
async Task RunFileProcessorAsync()
{
    // Create a test file
    string inputPath  = "input.txt";
    string outputPath = "output.txt";

    await File.WriteAllTextAsync(inputPath,
        "Hello World\nerror: something failed\nAll is good\nerror: another failure\nDone");

    // Read and filter for error lines
    var errors = await AsyncFileProcessor.ReadAndFilterAsync(
        inputPath,
        line => line.StartsWith("error:") // Only keep error lines
    );

    Console.WriteLine($"Found {errors.Count} errors:");
    foreach (var error in errors) Console.WriteLine($"  {error}");

    // Write results
    await AsyncFileProcessor.WriteResultsAsync(outputPath, errors);
    Console.WriteLine($"Results written to {outputPath}");
}
```

---

## Try It — Exercises

---

### Exercise 1 — Basic async/await

**Goal:** Write an async method `GreetAfterDelayAsync(string name, int delayMs)` that waits the specified delay then prints a greeting. Call it for three names with different delays.

**Solution:**

```csharp
static async Task GreetAfterDelayAsync(string name, int delayMs)
{
    await Task.Delay(delayMs);
    Console.WriteLine($"Hello, {name}! (waited {delayMs}ms)");
}

// Sequential: total ~600ms
static async Task SequentialGreets()
{
    var sw = System.Diagnostics.Stopwatch.StartNew();
    await GreetAfterDelayAsync("Alice", 100);
    await GreetAfterDelayAsync("Bob", 200);
    await GreetAfterDelayAsync("Carol", 300);
    Console.WriteLine($"Sequential: {sw.ElapsedMilliseconds}ms");
}

// Parallel: total ~300ms
static async Task ParallelGreets()
{
    var sw = System.Diagnostics.Stopwatch.StartNew();
    await Task.WhenAll(
        GreetAfterDelayAsync("Alice", 100),
        GreetAfterDelayAsync("Bob", 200),
        GreetAfterDelayAsync("Carol", 300)
    );
    Console.WriteLine($"Parallel: {sw.ElapsedMilliseconds}ms");
}

await SequentialGreets();
await ParallelGreets();
```

---

### Exercise 2 — Async with Return Value

**Goal:** Write `async Task<int> CountWordsAsync(string text)` that simulates processing delay (100ms) then returns the word count. Call it for 3 texts and print results.

**Solution:**

```csharp
static async Task<int> CountWordsAsync(string text)
{
    await Task.Delay(100); // Simulate processing
    return text.Split(' ', StringSplitOptions.RemoveEmptyEntries).Length;
}

static async Task CountWordsDemo()
{
    string[] texts = {
        "The quick brown fox",
        "Hello World",
        "C# is a powerful modern programming language with many features"
    };

    // Start all tasks
    var tasks = texts.Select(t => CountWordsAsync(t)).ToArray();

    // Wait for all
    int[] counts = await Task.WhenAll(tasks);

    for (int i = 0; i < texts.Length; i++)
        Console.WriteLine($"'{texts[i]}' → {counts[i]} words");
}

await CountWordsDemo();
```

---

### Exercise 3 — Task.WhenAll

**Goal:** Simulate fetching data from 5 "servers" with different response times. Use `Task.WhenAll` and report when each responds and the total time.

**Solution:**

```csharp
static async Task<string> FetchFromServerAsync(string serverName, int responseTimeMs)
{
    var sw = System.Diagnostics.Stopwatch.StartNew();
    await Task.Delay(responseTimeMs);
    Console.WriteLine($"  {serverName} responded in {sw.ElapsedMilliseconds}ms");
    return $"Data from {serverName}";
}

static async Task WhenAllDemo()
{
    var overallSw = System.Diagnostics.Stopwatch.StartNew();
    Console.WriteLine("Fetching from all servers simultaneously...");

    var tasks = new[]
    {
        FetchFromServerAsync("ServerA", 300),
        FetchFromServerAsync("ServerB", 100),
        FetchFromServerAsync("ServerC", 500),
        FetchFromServerAsync("ServerD", 200),
        FetchFromServerAsync("ServerE", 400),
    };

    string[] results = await Task.WhenAll(tasks);

    Console.WriteLine($"\nAll done in {overallSw.ElapsedMilliseconds}ms");
    Console.WriteLine($"Results received: {results.Length}");
    // All 5 complete in ~500ms (limited by slowest: ServerC)
    // Instead of 100+200+300+400+500 = 1500ms sequentially
}

await WhenAllDemo();
```

---

### Exercise 4 — Task.WhenAny (Race)

**Goal:** Simulate a "primary" and "fallback" data source. Use `Task.WhenAny` to get data from whichever responds first.

**Solution:**

```csharp
static async Task<(string Source, string Data)> FetchAsync(string source, int delay, string data)
{
    await Task.Delay(delay);
    return (source, data);
}

static async Task WhenAnyDemo()
{
    Console.WriteLine("Racing primary vs fallback...");

    var primaryTask  = FetchAsync("Primary",  600, "Fresh data");
    var fallbackTask = FetchAsync("Fallback",  200, "Cached data");

    var winnerTask = await Task.WhenAny(primaryTask, fallbackTask);
    var (source, data) = await winnerTask;

    Console.WriteLine($"Winner: {source} — '{data}'");
    // Fallback wins at 200ms vs Primary at 600ms
}

await WhenAnyDemo();
```

---

### Exercise 5 — CancellationToken

**Goal:** Write a long-running async method that checks for cancellation every step. Test with: no cancellation, cancellation after 300ms, cancellation after timeout.

**Solution:**

```csharp
static async Task<int> LongOperationAsync(int steps, CancellationToken ct)
{
    int completed = 0;
    for (int i = 0; i < steps; i++)
    {
        ct.ThrowIfCancellationRequested();
        await Task.Delay(100, ct);
        completed++;
        Console.WriteLine($"  Step {completed}/{steps} complete");
    }
    return completed;
}

static async Task CancellationDemo()
{
    // No cancellation
    Console.WriteLine("Test 1: No cancellation");
    int steps = await LongOperationAsync(5, CancellationToken.None);
    Console.WriteLine($"Completed {steps} steps.\n");

    // Manual cancellation after 350ms
    Console.WriteLine("Test 2: Cancel after 350ms");
    using var cts = new CancellationTokenSource();
    var task = LongOperationAsync(10, cts.Token);
    await Task.Delay(350);
    cts.Cancel();
    try
    {
        steps = await task;
        Console.WriteLine($"Completed {steps} steps.");
    }
    catch (OperationCanceledException)
    {
        Console.WriteLine("Cancelled!\n");
    }

    // Timeout
    Console.WriteLine("Test 3: Timeout after 250ms");
    using var cts2 = new CancellationTokenSource(250); // Auto-cancel after 250ms
    try
    {
        steps = await LongOperationAsync(10, cts2.Token);
    }
    catch (OperationCanceledException)
    {
        Console.WriteLine("Timed out!");
    }
}

await CancellationDemo();
```

---

### Exercise 6 — Sequential vs Parallel Comparison

**Goal:** Download 5 "web pages" (simulated). Show the time difference between sequential and parallel approaches.

**Solution:**

```csharp
static async Task<string> DownloadPageAsync(string url)
{
    // Simulate variable network latency
    int delay = new Random().Next(200, 800);
    await Task.Delay(delay);
    return $"<html>Content of {url} (loaded in {delay}ms)</html>";
}

static async Task CompareApproaches()
{
    string[] urls = { "/page1", "/page2", "/page3", "/page4", "/page5" };

    // Sequential
    var sw = System.Diagnostics.Stopwatch.StartNew();
    var results1 = new List<string>();
    foreach (var url in urls)
    {
        results1.Add(await DownloadPageAsync(url));
    }
    Console.WriteLine($"Sequential: {sw.ElapsedMilliseconds}ms ({results1.Count} pages)");

    // Parallel with WhenAll
    sw.Restart();
    string[] results2 = await Task.WhenAll(urls.Select(url => DownloadPageAsync(url)));
    Console.WriteLine($"Parallel:   {sw.ElapsedMilliseconds}ms ({results2.Length} pages)");
}

await CompareApproaches();
// Sequential: ~2500ms (sum of all delays)
// Parallel:   ~800ms (longest single delay)
```

---

### Exercise 7 — Async Error Handling

**Goal:** Write an async method that may fail. Wrap it in try/catch. Also show how `Task.WhenAll` aggregates exceptions.

**Solution:**

```csharp
static async Task<string> MayFailAsync(string name, bool shouldFail)
{
    await Task.Delay(100);
    if (shouldFail) throw new Exception($"{name} failed!");
    return $"{name} succeeded";
}

static async Task AsyncErrorHandlingDemo()
{
    // Single task failure
    Console.WriteLine("Test 1: Single failure");
    try
    {
        string result = await MayFailAsync("Task1", shouldFail: true);
        Console.WriteLine(result);
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Caught: {ex.Message}");
    }

    // WhenAll with some failures
    Console.WriteLine("\nTest 2: WhenAll with failures");
    var tasks = new[]
    {
        MayFailAsync("A", false),
        MayFailAsync("B", true),   // Will fail
        MayFailAsync("C", false),
        MayFailAsync("D", true),   // Will fail
    };

    try
    {
        string[] results = await Task.WhenAll(tasks);
        // Never reached if any fail
    }
    catch (Exception ex)
    {
        Console.WriteLine($"At least one failed: {ex.Message}");

        // To see ALL failures from WhenAll, use the AggregateException
        var aggregated = tasks
            .Where(t => t.IsFaulted)
            .Select(t => t.Exception?.InnerException?.Message ?? "Unknown");

        foreach (var err in aggregated)
            Console.WriteLine($"  Failed: {err}");
    }
}

await AsyncErrorHandlingDemo();
```

---

### Exercise 8 — Async Progress Reporting

**Goal:** Write an async method that reports progress (0-100%) using `IProgress<T>`.

**Solution:**

```csharp
static async Task<string> ProcessWithProgressAsync(
    int totalItems,
    IProgress<int>? progress = null,
    CancellationToken ct = default)
{
    int processed = 0;
    for (int i = 0; i < totalItems; i++)
    {
        ct.ThrowIfCancellationRequested();
        await Task.Delay(50); // Simulate processing each item
        processed++;

        // Report progress as percentage
        int percent = (processed * 100) / totalItems;
        progress?.Report(percent); // '?.' = only if a progress reporter was provided
    }
    return $"Processed {processed} items";
}

static async Task ProgressDemo()
{
    Console.WriteLine("Processing with progress reporting:");

    // IProgress<T> marshals the callback to the calling context safely
    var progress = new Progress<int>(percent =>
    {
        // Draw a simple progress bar
        int bars = percent / 5; // 20 chars for 100%
        string bar = new string('#', bars).PadRight(20);
        Console.Write($"\r  [{bar}] {percent}%");
    });

    string result = await ProcessWithProgressAsync(20, progress);
    Console.WriteLine($"\n  Done: {result}");
}

await ProgressDemo();
```

---

### Exercise 9 — Async Pattern with Retry

**Goal:** Write `RetryAsync<T>(Func<Task<T>> operation, int maxRetries, int delayMs)` that retries an async operation if it fails.

**Solution:**

```csharp
static async Task<T> RetryAsync<T>(
    Func<Task<T>> operation,
    int maxRetries,
    int delayBetweenRetriesMs = 100)
{
    int attempt = 0;
    while (true)
    {
        attempt++;
        try
        {
            return await operation(); // Try the operation
        }
        catch (Exception ex)
        {
            Console.WriteLine($"  Attempt {attempt} failed: {ex.Message}");

            if (attempt >= maxRetries)
            {
                throw; // Give up — re-throw the last exception
            }

            Console.WriteLine($"  Retrying in {delayBetweenRetriesMs}ms...");
            await Task.Delay(delayBetweenRetriesMs);
        }
    }
}

// Usage
static int _callCount = 0;
static async Task<string> UnreliableServiceAsync()
{
    _callCount++;
    await Task.Delay(50);
    if (_callCount < 3) throw new Exception("Service unavailable");
    return "Service responded successfully!";
}

static async Task RetryDemo()
{
    _callCount = 0;
    try
    {
        string result = await RetryAsync(UnreliableServiceAsync, maxRetries: 5, delayBetweenRetriesMs: 100);
        Console.WriteLine($"Success: {result}");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Gave up: {ex.Message}");
    }
}

await RetryDemo();
// Attempt 1 failed: Service unavailable
// Retrying in 100ms...
// Attempt 2 failed: Service unavailable
// Retrying in 100ms...
// Success: Service responded successfully!
```

---

### Exercise 10 — Async LINQ Pipeline

**Goal:** Simulate fetching a list of user IDs, then fetching each user's details asynchronously. Use `Task.WhenAll` to parallelize the individual fetches.

**Solution:**

```csharp
class UserDetails
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Email { get; set; }
}

static async Task<int[]> GetUserIdsAsync()
{
    await Task.Delay(100); // Simulate DB query
    return new[] { 1, 2, 3, 4, 5 };
}

static async Task<UserDetails> GetUserDetailsAsync(int id)
{
    await Task.Delay(new Random().Next(50, 200)); // Variable delay per user
    return new UserDetails
    {
        Id = id,
        Name = $"User_{id}",
        Email = $"user{id}@example.com"
    };
}

static async Task AsyncLinqPipelineDemo()
{
    var sw = System.Diagnostics.Stopwatch.StartNew();

    // Step 1: Get all user IDs
    int[] ids = await GetUserIdsAsync();
    Console.WriteLine($"Got {ids.Length} user IDs");

    // Step 2: Fetch all user details IN PARALLEL
    UserDetails[] users = await Task.WhenAll(ids.Select(id => GetUserDetailsAsync(id)));

    // Step 3: Use regular LINQ on the results (they're all loaded now)
    var sortedUsers = users
        .OrderBy(u => u.Name)
        .Select(u => $"{u.Name} ({u.Email})");

    Console.WriteLine($"\nUsers (loaded in {sw.ElapsedMilliseconds}ms):");
    foreach (var user in sortedUsers)
        Console.WriteLine($"  {user}");
}

await AsyncLinqPipelineDemo();
```

---

## Challenge Section

**Challenge 1:** Build an async download manager:
- Accepts a list of URLs (simulated with delay + size)
- Downloads at most N files concurrently (use `SemaphoreSlim` to limit parallelism)
- Reports progress as each file completes
- Handles failures gracefully

**Challenge 2:** Implement async caching:
- `AsyncCache<TKey, TValue>` class
- `GetOrAddAsync(TKey key, Func<TKey, Task<TValue>> factory)` — if key exists, return cached; else call factory and cache
- Handle concurrent requests for the same key (don't call factory twice)

**Challenge 3:** Build a "pipeline" processor:
- Data flows through stages: Fetch → Parse → Validate → Transform → Save
- Each stage is async
- If a stage fails, skip that item and log the error
- Process batches of items, showing progress

---

## Key Takeaways

| Concept | What It Means |
|---|---|
| `async` | Marks a method as asynchronous — enables `await` usage |
| `await` | Pause and resume without blocking the thread |
| `Task` | Represents async work that returns nothing |
| `Task<T>` | Represents async work that returns T |
| `async void` | Avoid! Only for event handlers |
| `Task.WhenAll` | Wait for multiple tasks simultaneously |
| `Task.WhenAny` | Continue when first task completes |
| `CancellationToken` | Enable cooperative cancellation |
| `ConfigureAwait(false)` | In library code: skip context capture |
| `.Result` / `.Wait()` | Avoid! Can deadlock. Always use `await` |

**The restaurant rule:** Async is like a good restaurant — you don't stand at the counter waiting for your order. You go sit down, do other things, and the waiter brings your food when it's ready. Your program does more work in the same time, stays responsive, and handles multiple requests efficiently.
