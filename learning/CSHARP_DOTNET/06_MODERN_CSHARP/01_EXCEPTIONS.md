# Exceptions and Error Handling

## What Is an Exception?

Your program is running fine. Then something unexpected happens:
- You try to divide by zero
- You try to access index 10 of an array with 5 elements
- You try to read a file that doesn't exist
- You receive `null` where you expected an object

These are **exceptions** — runtime errors that interrupt the normal flow of your program.

The word "exception" is well-chosen: these situations are *exceptions* to the expected flow. Most of the time you don't divide by zero. Most of the time the file exists. But when the exceptional thing happens, C# needs to know what to do.

Without exception handling, your program simply **crashes**. Exception handling lets you catch these problems and respond intelligently.

---

## What Happens Without Handling

```csharp
int[] numbers = { 1, 2, 3, 4, 5 };

// This crashes the program immediately:
Console.WriteLine(numbers[10]); // Index out of range!

// This line never runs:
Console.WriteLine("This will not print.");
```

**Output (crash):**
```
Unhandled exception. System.IndexOutOfRangeException: Index was outside the bounds of the array.
```

---

## try-catch — Catching the Exception

Wrap risky code in a `try` block. If an exception occurs, execution jumps to the `catch` block.

```csharp
int[] numbers = { 1, 2, 3, 4, 5 };

try
{
    // This is the "risky" code
    // If anything here throws an exception, execution jumps to catch
    Console.WriteLine("About to access index 10...");
    Console.WriteLine(numbers[10]); // This throws!
    Console.WriteLine("You never see this line."); // Skipped
}
catch (IndexOutOfRangeException ex)
{
    // This runs when an IndexOutOfRangeException is thrown
    // 'ex' holds information about the exception
    Console.WriteLine("Oops! Index was out of range.");
    Console.WriteLine($"Details: {ex.Message}");
}

// This runs regardless — the exception was handled, program continues
Console.WriteLine("Program continues after the try-catch block.");
```

**Output:**
```
About to access index 10...
Oops! Index was out of range.
Details: Index was outside the bounds of the array.
Program continues after the try-catch block.
```

> **What do you think happens?** If the code in the `try` block does NOT throw an exception, does the `catch` block run?
>
> **Answer:** No. The `catch` block only runs when an exception is actually thrown. If the try block succeeds, catch is skipped entirely.

---

## The `finally` Block — Always Runs

The `finally` block runs **regardless** of whether an exception was thrown. Use it for cleanup that must always happen (closing files, releasing resources, etc.).

```csharp
// Analogy: a surgeon starts an operation (try). Something may go wrong (catch).
// But they ALWAYS have to close up the patient afterwards (finally).

StreamWriter? file = null;
try
{
    Console.WriteLine("Opening file...");
    // file = new StreamWriter("data.txt"); // Imagine this opens a file

    Console.WriteLine("Writing data...");
    // file.WriteLine("Hello World");

    // Simulate an error mid-way
    throw new Exception("Simulated failure");

    Console.WriteLine("Done writing."); // Unreachable
}
catch (Exception ex)
{
    Console.WriteLine($"Error: {ex.Message}");
}
finally
{
    // This ALWAYS runs — even if there was an exception
    // Even if there was a 'return' statement in the try block
    Console.WriteLine("Cleanup: closing file.");
    // file?.Close(); // Would close the file safely
}

Console.WriteLine("After try-catch-finally.");
```

**Output:**
```
Opening file...
Writing data...
Error: Simulated failure
Cleanup: closing file.
After try-catch-finally.
```

---

## Catching Specific vs General Exceptions

You can catch different exception types and handle them differently:

```csharp
static void ProcessInput(string input)
{
    try
    {
        // Attempt to parse the string as a number
        int number = int.Parse(input); // Throws FormatException if not a number

        // Attempt division
        int result = 100 / number;     // Throws DivideByZeroException if number is 0

        Console.WriteLine($"100 / {number} = {result}");
    }
    catch (FormatException)
    {
        // Catch specific type: not a valid integer
        Console.WriteLine($"'{input}' is not a valid number.");
    }
    catch (DivideByZeroException)
    {
        // Catch specific type: division by zero
        Console.WriteLine("Cannot divide by zero!");
    }
    catch (Exception ex)
    {
        // Catch-all: any other exception
        // Always put this LAST — it catches everything
        Console.WriteLine($"Unexpected error: {ex.Message}");
    }
}

ProcessInput("5");      // 100 / 5 = 20
ProcessInput("0");      // Cannot divide by zero!
ProcessInput("hello");  // 'hello' is not a valid number.
ProcessInput("99999");  // 100 / 99999 = 0 (integer division)
```

**Important:** List catch blocks from MOST specific to LEAST specific. C# matches the first one that applies.

---

## Exception Hierarchy

All exceptions inherit from `System.Exception`. Here are the common ones:

```
System.Exception (base of all exceptions)
├── System.SystemException
│   ├── System.ArgumentException
│   │   ├── System.ArgumentNullException
│   │   └── System.ArgumentOutOfRangeException
│   ├── System.InvalidOperationException
│   ├── System.IndexOutOfRangeException
│   ├── System.NullReferenceException
│   ├── System.DivideByZeroException
│   ├── System.OverflowException
│   ├── System.FormatException
│   └── System.IO.IOException
│       ├── System.IO.FileNotFoundException
│       └── System.IO.DirectoryNotFoundException
└── System.ApplicationException (for your custom exceptions)
```

```csharp
// Common exceptions you'll encounter:

// NullReferenceException
string? s = null;
try { Console.WriteLine(s!.Length); }
catch (NullReferenceException) { Console.WriteLine("Null reference!"); }

// ArgumentNullException
try { Console.WriteLine(string.IsNullOrEmpty(null)); } // This is fine
// But many methods throw if you pass null:
try { int.Parse(null!); }
catch (ArgumentNullException) { Console.WriteLine("Argument was null!"); }

// FormatException
try { int.Parse("abc"); }
catch (FormatException) { Console.WriteLine("Not a valid format!"); }

// OverflowException
try { checked { int x = int.MaxValue + 1; } } // 'checked' enables overflow checking
catch (OverflowException) { Console.WriteLine("Integer overflow!"); }

// IndexOutOfRangeException
try { var arr = new int[3]; arr[5] = 1; }
catch (IndexOutOfRangeException) { Console.WriteLine("Index out of range!"); }
```

---

## Throwing Exceptions — `throw`

You don't just catch exceptions — you can also throw them yourself when your code detects an invalid state.

```csharp
class BankAccount
{
    private decimal _balance;

    public BankAccount(decimal initialBalance)
    {
        // Throw if initial balance is invalid
        if (initialBalance < 0)
        {
            throw new ArgumentException("Initial balance cannot be negative.", nameof(initialBalance));
        }
        _balance = initialBalance;
    }

    public void Withdraw(decimal amount)
    {
        if (amount <= 0)
        {
            // 'nameof(amount)' gives the parameter name as a string — good practice
            throw new ArgumentException("Withdrawal amount must be positive.", nameof(amount));
        }

        if (amount > _balance)
        {
            throw new InvalidOperationException(
                $"Insufficient funds. Balance: {_balance:C}, Requested: {amount:C}");
        }

        _balance -= amount;
        Console.WriteLine($"Withdrew {amount:C}. Balance: {_balance:C}");
    }
}
```

```csharp
try
{
    var account = new BankAccount(100m);
    account.Withdraw(50m);    // Withdrew $50.00. Balance: $50.00
    account.Withdraw(200m);   // Throws: Insufficient funds
}
catch (ArgumentException ex)
{
    Console.WriteLine($"Argument error: {ex.Message}");
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"Operation error: {ex.Message}");
    // Output: Operation error: Insufficient funds. Balance: $50.00, Requested: $200.00
}
```

---

## `throw` vs `throw ex` — CRITICAL Difference

When you re-throw an exception inside a catch block, there are two ways, and they behave very differently:

```csharp
try
{
    int.Parse("not a number");
}
catch (FormatException ex)
{
    // BAD — 'throw ex' RESETS the stack trace
    // You lose information about where the original exception came from
    // throw ex; // DON'T DO THIS

    // GOOD — just 'throw' re-throws the ORIGINAL exception with original stack trace
    // The catch block can do some logging, then re-throw
    Console.WriteLine("Logging the error...");
    throw; // Re-throws ex with original stack trace preserved
}
```

**Rule:** If you catch an exception and want to re-throw it, always use bare `throw`, never `throw ex`.

If you want to wrap it in a different exception type, pass the original as the "inner exception":

```csharp
catch (IOException ex)
{
    // Wrap in a more meaningful exception type
    // Pass the original as innerException — it's preserved for debugging
    throw new ApplicationException("Failed to load configuration file.", ex);
}
```

---

## Exception Filters with `when`

C# lets you add conditions to catch clauses:

```csharp
static void ProcessWebRequest(int statusCode)
{
    // Simulate different HTTP errors
    throw new Exception($"HTTP Error {statusCode}");
}

for (int code in new[] { 404, 500, 503, 403 })
{
    try
    {
        ProcessWebRequest(code);
    }
    catch (Exception ex) when (ex.Message.Contains("404"))
    {
        Console.WriteLine("Page not found — show custom 404 page");
    }
    catch (Exception ex) when (ex.Message.Contains("500") || ex.Message.Contains("503"))
    {
        Console.WriteLine("Server error — retry later");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Other error: {ex.Message}");
    }
}
```

---

## Custom Exceptions

When the built-in exception types don't describe your specific error well, create your own.

```csharp
// Custom exception — inherits from Exception (or a more specific type)
class InsufficientFundsException : Exception
{
    // Add extra properties that provide context about this specific error
    public decimal RequestedAmount { get; }
    public decimal AvailableBalance { get; }

    // Constructor: pass a message and extra data
    public InsufficientFundsException(decimal requested, decimal available)
        : base($"Insufficient funds. Requested: {requested:C}, Available: {available:C}")
    {
        RequestedAmount = requested;
        AvailableBalance = available;
    }

    // Constructor: also allows wrapping an inner exception
    public InsufficientFundsException(decimal requested, decimal available, Exception inner)
        : base($"Insufficient funds. Requested: {requested:C}, Available: {available:C}", inner)
    {
        RequestedAmount = requested;
        AvailableBalance = available;
    }
}

// Another custom exception
class AccountLockedException : Exception
{
    public string AccountId { get; }
    public DateTime LockedAt { get; }

    public AccountLockedException(string accountId, DateTime lockedAt)
        : base($"Account {accountId} is locked as of {lockedAt:yyyy-MM-dd HH:mm}")
    {
        AccountId = accountId;
        LockedAt = lockedAt;
    }
}
```

```csharp
class BankAccount
{
    public string AccountId { get; }
    private decimal _balance;
    private bool _isLocked;
    private DateTime _lockedAt;

    public BankAccount(string id, decimal balance)
    {
        AccountId = id;
        _balance = balance;
    }

    public void Lock()
    {
        _isLocked = true;
        _lockedAt = DateTime.Now;
    }

    public void Withdraw(decimal amount)
    {
        if (_isLocked)
            throw new AccountLockedException(AccountId, _lockedAt);

        if (amount > _balance)
            throw new InsufficientFundsException(amount, _balance);

        _balance -= amount;
        Console.WriteLine($"Withdrew {amount:C}. Balance: {_balance:C}");
    }
}

// Usage
var account = new BankAccount("ACC-001", 100m);

try
{
    account.Withdraw(150m);
}
catch (InsufficientFundsException ex)
{
    // We can access the custom properties!
    Console.WriteLine($"Cannot withdraw {ex.RequestedAmount:C}.");
    Console.WriteLine($"You only have {ex.AvailableBalance:C}.");
}

account.Lock();
try
{
    account.Withdraw(50m);
}
catch (AccountLockedException ex)
{
    Console.WriteLine($"Account {ex.AccountId} was locked at {ex.LockedAt:HH:mm}.");
}
```

---

## IDisposable and the `using` Statement

Some objects hold resources that must be released (file handles, database connections, network sockets). The `IDisposable` interface provides a standard way to do this.

Without `using`, you might forget to call `Dispose()`:

```csharp
// Without using — risky if an exception occurs
StreamWriter writer = new StreamWriter("file.txt");
writer.WriteLine("Hello");
writer.Dispose(); // What if an exception happened before this? File handle leaks!
```

With `using` — guaranteed cleanup:

```csharp
// 'using' statement: Dispose() is ALWAYS called when the block ends
// Even if an exception is thrown inside the block

// Old syntax (block):
using (StreamWriter writer = new StreamWriter("file.txt"))
{
    writer.WriteLine("Hello");
    writer.WriteLine("World");
} // writer.Dispose() called here automatically

// Modern syntax (declaration — no nested block needed):
using StreamReader reader = new StreamReader("file.txt");
string line = reader.ReadLine() ?? "";
Console.WriteLine(line);
// reader.Dispose() called when 'reader' goes out of scope
```

If you write your own class with resources, implement `IDisposable`:

```csharp
class DatabaseConnection : IDisposable
{
    private bool _disposed = false;

    public DatabaseConnection(string connectionString)
    {
        Console.WriteLine($"Connected to: {connectionString}");
    }

    public void ExecuteQuery(string sql)
    {
        if (_disposed) throw new ObjectDisposedException(nameof(DatabaseConnection));
        Console.WriteLine($"Executing: {sql}");
    }

    public void Dispose()
    {
        if (!_disposed)
        {
            Console.WriteLine("Connection closed.");
            _disposed = true;
            GC.SuppressFinalize(this); // Tell GC no need to finalize
        }
    }
}

// Usage
using (var db = new DatabaseConnection("Server=localhost;DB=mydb"))
{
    db.ExecuteQuery("SELECT * FROM Users");
    db.ExecuteQuery("INSERT INTO Log VALUES ('test')");
} // Connection closed. automatically

Console.WriteLine("Done.");
```

---

## Global Exception Handling Pattern

In larger programs, you want to catch unhandled exceptions at the top level so the app doesn't crash with an ugly message:

```csharp
class Program
{
    static int Main(string[] args)
    {
        // Wrap everything in the application's top-level try-catch
        try
        {
            RunApplication(args);
            return 0; // Success exit code
        }
        catch (Exception ex)
        {
            Console.Error.WriteLine("Fatal error:");
            Console.Error.WriteLine(ex.Message);
            Console.Error.WriteLine(ex.StackTrace);

            // Log to file, send alert, etc.
            LogFatalError(ex);

            return 1; // Non-zero = failure
        }
    }

    static void RunApplication(string[] args)
    {
        // Your actual program logic here
        Console.WriteLine("Application running...");
    }

    static void LogFatalError(Exception ex)
    {
        // In real apps: write to log file, notify ops team, etc.
        Console.Error.WriteLine($"[{DateTime.Now}] FATAL: {ex.GetType().Name}: {ex.Message}");
    }
}
```

---

## Try It — Exercises

---

### Exercise 1 — Basic try-catch

**Goal:** Write a method `SafeDivide(int a, int b)` that returns the result or prints an error if dividing by zero. Test with b=5, b=0, b=-3.

**Solution:**

```csharp
static double SafeDivide(int a, int b)
{
    try
    {
        if (b == 0) throw new DivideByZeroException("Cannot divide by zero.");
        return (double)a / b;
    }
    catch (DivideByZeroException ex)
    {
        Console.WriteLine($"Error: {ex.Message}");
        return double.NaN; // "Not a Number" — signals failure
    }
}

Console.WriteLine(SafeDivide(10, 5));   // 2
Console.WriteLine(SafeDivide(10, 0));   // Error: Cannot divide by zero. → NaN
Console.WriteLine(SafeDivide(10, -3));  // -3.333...
```

---

### Exercise 2 — Multiple Catch Blocks

**Goal:** Write a method `ParseAndProcess(string input)` that parses to int, then accesses an array at that index. Handle FormatException, IndexOutOfRangeException, and a generic Exception.

**Solution:**

```csharp
static void ParseAndProcess(string input)
{
    string[] data = { "apple", "banana", "cherry", "date", "elderberry" };

    try
    {
        int index = int.Parse(input);            // May throw FormatException
        string item = data[index];               // May throw IndexOutOfRangeException
        Console.WriteLine($"Item at [{index}]: {item}");
    }
    catch (FormatException)
    {
        Console.WriteLine($"'{input}' is not a valid integer.");
    }
    catch (IndexOutOfRangeException)
    {
        Console.WriteLine($"Index out of bounds. Valid range: 0-{data.Length - 1}");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Unexpected error: {ex.Message}");
    }
}

ParseAndProcess("2");    // Item at [2]: cherry
ParseAndProcess("10");   // Index out of bounds. Valid range: 0-4
ParseAndProcess("abc");  // 'abc' is not a valid integer.
ParseAndProcess("0");    // Item at [0]: apple
```

---

### Exercise 3 — try-catch-finally

**Goal:** Simulate opening a file, doing operations, and closing it. Use finally to always print "File closed." Even when an exception occurs mid-way.

**Solution:**

```csharp
static void SimulateFileOperation(bool shouldFail)
{
    Console.WriteLine("Opening file...");
    bool fileOpen = true;

    try
    {
        Console.WriteLine("Reading data...");

        if (shouldFail)
        {
            throw new IOException("Disk read error.");
        }

        Console.WriteLine("Processing data...");
        Console.WriteLine("Writing results...");
    }
    catch (IOException ex)
    {
        Console.WriteLine($"File error: {ex.Message}");
    }
    finally
    {
        if (fileOpen)
        {
            Console.WriteLine("File closed.");
            fileOpen = false;
        }
    }
}

Console.WriteLine("--- Success case ---");
SimulateFileOperation(false);
Console.WriteLine();
Console.WriteLine("--- Failure case ---");
SimulateFileOperation(true);
```

**Output:**
```
--- Success case ---
Opening file...
Reading data...
Processing data...
Writing results...
File closed.

--- Failure case ---
Opening file...
Reading data...
File error: Disk read error.
File closed.
```

---

### Exercise 4 — Custom Exception

**Goal:** Create a `ValidationException` with a list of error messages as a property. Create a `UserValidator` that throws this exception if the user data is invalid.

**Solution:**

```csharp
class ValidationException : Exception
{
    public List<string> Errors { get; }

    public ValidationException(List<string> errors)
        : base($"Validation failed with {errors.Count} error(s).")
    {
        Errors = errors;
    }
}

class User
{
    public string Username { get; set; }
    public string Email { get; set; }
    public int Age { get; set; }
}

static class UserValidator
{
    public static void Validate(User user)
    {
        var errors = new List<string>();

        if (string.IsNullOrWhiteSpace(user.Username))
            errors.Add("Username is required.");
        else if (user.Username.Length < 3)
            errors.Add("Username must be at least 3 characters.");

        if (string.IsNullOrWhiteSpace(user.Email))
            errors.Add("Email is required.");
        else if (!user.Email.Contains('@'))
            errors.Add("Email must contain @.");

        if (user.Age < 0 || user.Age > 150)
            errors.Add("Age must be between 0 and 150.");

        if (errors.Count > 0)
            throw new ValidationException(errors);
    }
}

// Usage
var badUser = new User { Username = "AB", Email = "invalid-email", Age = -5 };

try
{
    UserValidator.Validate(badUser);
    Console.WriteLine("User is valid.");
}
catch (ValidationException ex)
{
    Console.WriteLine($"Validation failed:");
    foreach (string error in ex.Errors)
        Console.WriteLine($"  - {error}");
}
```

**Output:**
```
Validation failed:
  - Username must be at least 3 characters.
  - Email must contain @.
  - Age must be between 0 and 150.
```

---

### Exercise 5 — Exception Filters with `when`

**Goal:** Simulate network requests that return different status codes. Use `when` filters to handle 4xx and 5xx errors differently.

**Solution:**

```csharp
class HttpException : Exception
{
    public int StatusCode { get; }
    public HttpException(int code) : base($"HTTP {code}") { StatusCode = code; }
}

static void SimulateRequest(string url, int statusCode)
{
    Console.Write($"GET {url}: ");
    if (statusCode >= 400)
        throw new HttpException(statusCode);
    Console.WriteLine($"{statusCode} OK");
}

string[] urls = { "/home", "/about", "/api/data", "/missing", "/admin", "/api/broken" };
int[] codes =   { 200,     200,     200,          404,        403,      500 };

for (int i = 0; i < urls.Length; i++)
{
    try
    {
        SimulateRequest(urls[i], codes[i]);
    }
    catch (HttpException ex) when (ex.StatusCode == 404)
    {
        Console.WriteLine("Not Found — redirect to 404 page");
    }
    catch (HttpException ex) when (ex.StatusCode == 403)
    {
        Console.WriteLine("Forbidden — redirect to login");
    }
    catch (HttpException ex) when (ex.StatusCode >= 500)
    {
        Console.WriteLine("Server error — show error page, alert devs");
    }
    catch (HttpException ex)
    {
        Console.WriteLine($"Client error: {ex.StatusCode}");
    }
}
```

---

### Exercise 6 — IDisposable Practice

**Goal:** Create a `Timer` class that implements `IDisposable`. When created, it records the start time. When Dispose is called, it prints how long it ran. Use it with `using`.

**Solution:**

```csharp
class ExecutionTimer : IDisposable
{
    private DateTime _startTime;
    private string _label;
    private bool _disposed;

    public ExecutionTimer(string label = "Operation")
    {
        _label = label;
        _startTime = DateTime.Now;
        Console.WriteLine($"[{_label}] Starting...");
    }

    public void Dispose()
    {
        if (!_disposed)
        {
            TimeSpan elapsed = DateTime.Now - _startTime;
            Console.WriteLine($"[{_label}] Completed in {elapsed.TotalMilliseconds:F1}ms");
            _disposed = true;
        }
    }
}

// Usage
using (var timer = new ExecutionTimer("Database query"))
{
    // Simulate work
    System.Threading.Thread.Sleep(150);
    Console.WriteLine("  Running query...");
    System.Threading.Thread.Sleep(50);
}
// Output:
// [Database query] Starting...
//   Running query...
// [Database query] Completed in ~200ms

// Even with exceptions:
try
{
    using var timer = new ExecutionTimer("Failed operation");
    System.Threading.Thread.Sleep(30);
    throw new Exception("Something went wrong");
}
catch (Exception ex)
{
    Console.WriteLine($"Caught: {ex.Message}");
}
// Timer still reports the elapsed time!
```

---

### Exercise 7 — Safe Integer Parser

**Goal:** Write a `TryParseInt(string input, out int result)` method that returns true if parsing succeeds, false otherwise. Never throws an exception.

**Solution:**

```csharp
static bool TryParseInt(string input, out int result)
{
    // This is actually what int.TryParse does — but let's build it manually
    try
    {
        result = int.Parse(input);
        return true;
    }
    catch
    {
        // Swallow ALL exceptions — just report failure
        result = 0;
        return false;
    }
}

string[] inputs = { "42", "  15  ", "-7", "3.14", "abc", "", "2147483648" };

foreach (string input in inputs)
{
    if (TryParseInt(input.Trim(), out int value))
        Console.WriteLine($"'{input}' → {value}");
    else
        Console.WriteLine($"'{input}' → INVALID");
}

// Note: int.TryParse is the built-in version — use that in real code:
// int.TryParse("42", out int x); // Returns true, x = 42
```

---

### Exercise 8 — Exception Chain (Inner Exception)

**Goal:** Create a `DataLoader` that reads from a dictionary (simulating a database). If the key doesn't exist, throw a `DataNotFoundException` wrapping the original `KeyNotFoundException`.

**Solution:**

```csharp
class DataNotFoundException : Exception
{
    public string ResourceId { get; }

    public DataNotFoundException(string resourceId, Exception inner)
        : base($"Could not load resource '{resourceId}'.", inner)
    {
        ResourceId = resourceId;
    }
}

class DataLoader
{
    private Dictionary<string, string> _db = new Dictionary<string, string>
    {
        { "user:1", "Alice" },
        { "user:2", "Bob" },
        { "config:app", "v2.1.0" }
    };

    public string Load(string key)
    {
        try
        {
            return _db[key]; // Throws KeyNotFoundException if key doesn't exist
        }
        catch (KeyNotFoundException ex)
        {
            // Wrap in a more meaningful exception, preserving the original
            throw new DataNotFoundException(key, ex);
        }
    }
}

var loader = new DataLoader();

// Success
Console.WriteLine(loader.Load("user:1")); // Alice

// Failure — catch custom exception, examine inner exception too
try
{
    loader.Load("user:99");
}
catch (DataNotFoundException ex)
{
    Console.WriteLine($"Error: {ex.Message}");
    Console.WriteLine($"Resource ID: {ex.ResourceId}");
    Console.WriteLine($"Inner exception: {ex.InnerException?.Message}");
}
```

**Output:**
```
Alice
Error: Could not load resource 'user:99'.
Resource ID: user:99
Inner exception: The given key 'user:99' was not present in the dictionary.
```

---

### Exercise 9 — Retry Logic

**Goal:** Write a `Retry(Action operation, int maxAttempts)` method that retries an operation up to N times if it throws. Print each attempt.

**Solution:**

```csharp
static void Retry(Action operation, int maxAttempts, int delayMs = 0)
{
    int attempt = 0;

    while (attempt < maxAttempts)
    {
        attempt++;
        try
        {
            Console.WriteLine($"  Attempt {attempt}/{maxAttempts}...");
            operation(); // Try the operation
            Console.WriteLine("  Success!");
            return; // If we get here, it worked — exit the loop
        }
        catch (Exception ex)
        {
            Console.WriteLine($"  Failed: {ex.Message}");
            if (attempt >= maxAttempts)
            {
                Console.WriteLine("  Max attempts reached.");
                throw; // Re-throw the last exception
            }
            if (delayMs > 0) System.Threading.Thread.Sleep(delayMs);
        }
    }
}

// Simulate an operation that fails the first 2 times, then succeeds
int callCount = 0;
void FlakyOperation()
{
    callCount++;
    if (callCount <= 2) throw new Exception($"Service unavailable (call #{callCount})");
    Console.WriteLine("  Service responded successfully.");
}

Console.WriteLine("Calling flaky service (succeeds on 3rd try):");
try
{
    Retry(FlakyOperation, maxAttempts: 5);
}
catch (Exception ex)
{
    Console.WriteLine($"Gave up: {ex.Message}");
}

Console.WriteLine("\nCalling always-failing service (5 attempts):");
callCount = 0;
try
{
    Retry(() => throw new Exception("Permanent failure"), maxAttempts: 3);
}
catch (Exception ex)
{
    Console.WriteLine($"Gave up: {ex.Message}");
}
```

---

### Exercise 10 — Complete Exception Hierarchy

**Goal:** Build a custom exception hierarchy for a banking system. `BankException` (base) → `TransactionException`, `AccountException`. Throw and catch each appropriately.

**Solution:**

```csharp
// Base exception for all banking errors
class BankException : Exception
{
    public string ErrorCode { get; }
    public BankException(string message, string errorCode) : base(message)
    {
        ErrorCode = errorCode;
    }
}

// Exceptions about transactions
class TransactionException : BankException
{
    public decimal Amount { get; }
    public TransactionException(string message, decimal amount)
        : base(message, "TXN_ERR") { Amount = amount; }
}

class InsufficientFundsException : TransactionException
{
    public decimal Balance { get; }
    public InsufficientFundsException(decimal requested, decimal balance)
        : base($"Insufficient funds: need {requested:C}, have {balance:C}", requested)
    {
        Balance = balance;
    }
}

// Exceptions about accounts
class AccountException : BankException
{
    public string AccountId { get; }
    public AccountException(string message, string accountId)
        : base(message, "ACCT_ERR") { AccountId = accountId; }
}

class AccountNotFoundException : AccountException
{
    public AccountNotFoundException(string accountId)
        : base($"Account {accountId} not found.", accountId) {}
}

// Usage
static BankAccount GetAccount(string id)
{
    var accounts = new Dictionary<string, BankAccount>
    {
        { "ACC-001", new BankAccount("ACC-001", 500m) }
    };

    if (!accounts.TryGetValue(id, out BankAccount? acct))
        throw new AccountNotFoundException(id);

    return acct;
}

// Test the hierarchy
string[] accountIds = { "ACC-001", "ACC-999" };
decimal[] amounts    = { 100m, 600m, 50m };

foreach (string id in accountIds)
{
    try
    {
        var account = GetAccount(id);
        Console.WriteLine($"Found account {account.AccountId}");
    }
    catch (AccountNotFoundException ex)
    {
        Console.WriteLine($"[{ex.ErrorCode}] {ex.Message}");
    }
}
```

---

## Challenge Section

**Challenge 1:** Build a `JsonParser` simulator that throws custom exceptions:
- `JsonSyntaxException` when the input isn't valid JSON-like syntax
- `JsonKeyNotFoundException` when a requested key doesn't exist
- `JsonTypeException` when the value type doesn't match what was requested

**Challenge 2:** Create a `FileProcessor` class:
- Reads lines from a "file" (a string[] for simulation)
- Each line is processed (parse as CSV, transform values)
- Collect ALL errors (don't stop on first) and throw them as a bulk `AggregateException` at the end

**Challenge 3:** Implement an `ExceptionPolicy` system:
- `RetryPolicy(int maxRetries, IEnumerable<Type> retryableExceptions)` — only retries specific exception types
- `CircuitBreaker(int failureThreshold)` — after N failures, stops attempting (circuit "opens") and throws `CircuitOpenException`

---

## Key Takeaways

| Keyword/Concept | Purpose |
|---|---|
| `try` | Wraps code that might throw |
| `catch (ExType ex)` | Handles a specific exception type |
| `finally` | Always runs (cleanup code) |
| `throw` | Throws a new exception or re-throws current |
| `throw ex` | Re-throws but LOSES stack trace — avoid! |
| `throw;` | Re-throws with original stack trace — use this |
| `when` filter | Adds conditions to catch blocks |
| `using` | Automatically calls `Dispose()` on scope exit |
| Custom exceptions | Inherit from `Exception`, add domain-specific data |
| Inner exception | Wrap original exception to add context |

**The golden rules:**
1. Catch the most specific exception type you can
2. Don't catch `Exception` unless it's a top-level handler
3. Don't swallow exceptions silently — at minimum, log them
4. Always use bare `throw` (not `throw ex`) when re-throwing
5. Use `finally` (or `using`) for cleanup that must always happen
