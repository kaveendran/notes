# Design Patterns for .NET Developers

## What are Design Patterns?

A design pattern is a reusable solution to a commonly occurring problem in software design. They are not code you copy and paste — they are templates or blueprints that you adapt to your context.

Think of architectural blueprints. An architect does not invent the concept of a "load-bearing wall" or "open-plan kitchen" from scratch for every house. These are named, proven solutions that architects recognise and apply. Similarly, a software developer who knows "that's a Decorator pattern" can read, discuss, and modify code much faster than someone who has never seen the pattern before.

Design patterns fall into three categories:
- **Creational** — how objects are created
- **Structural** — how objects are composed
- **Behavioral** — how objects communicate

---

## Creational Patterns

### Singleton

**Problem**: You need exactly one instance of a class throughout the application — for example, a database connection pool manager, a configuration reader, or a logging system.

**Analogy**: The Prime Minister of a country. There is exactly one at a time. Everyone who needs to contact the government contacts the same person.

```csharp
// BAD: manual singleton (fragile, hard to test)
public class ConfigurationManager
{
    private static ConfigurationManager? _instance;
    private static readonly object _lock = new();

    private ConfigurationManager() { }  // private constructor

    public static ConfigurationManager Instance
    {
        get
        {
            lock (_lock)
            {
                _instance ??= new ConfigurationManager();
                return _instance;
            }
        }
    }

    public string GetSetting(string key) => "some-value";
}

// Usage: ConfigurationManager.Instance.GetSetting("key")
// Problem: cannot be tested (no way to inject a fake), hidden dependency

// GOOD: use .NET DI container — it manages singleton lifetime for you
public class ConfigurationService
{
    private readonly Dictionary<string, string> _settings;

    public ConfigurationService()
    {
        _settings = new Dictionary<string, string>
        {
            ["MaxRetries"] = "3",
            ["Timeout"]    = "30"
        };
    }

    public string? GetSetting(string key) =>
        _settings.TryGetValue(key, out var value) ? value : null;
}

// In Program.cs — AddSingleton ensures only one instance for the app's lifetime
builder.Services.AddSingleton<ConfigurationService>();

// Injected wherever needed — testable, swappable, no global state
public class MyService
{
    private readonly ConfigurationService _config;
    public MyService(ConfigurationService config) { _config = config; }
}
```

**When to use**: shared, stateless, or expensive-to-create services (HTTP clients, configuration, caches).

**When NOT to use**: never use manual singleton for objects with mutable state — shared state causes race conditions. Let the DI container manage lifetime instead.

---

### Factory Method

**Problem**: You want to create objects but you do not know at compile time which concrete type to create — the decision depends on runtime data.

**Analogy**: A staffing agency. You tell the agency "I need a developer" or "I need a designer". The agency handles finding and vetting the right person — you just receive whoever fits the role.

```csharp
// Problem: creating the right notification sender based on user preference
// If you do this in every controller, it is duplicated and fragile
public class UserController
{
    public IActionResult Notify(string type, string message)
    {
        if (type == "email") { /* create email sender */ }
        else if (type == "sms") { /* create sms sender */ }
        // Every time a new type is added, every controller that creates senders changes
    }
}

// Factory Method — centralise creation logic
public interface INotificationSender
{
    Task SendAsync(string recipient, string message);
}

public class EmailSender : INotificationSender
{
    public Task SendAsync(string r, string m) { Console.WriteLine($"Email → {r}: {m}"); return Task.CompletedTask; }
}

public class SmsSender : INotificationSender
{
    public Task SendAsync(string r, string m) { Console.WriteLine($"SMS → {r}: {m}"); return Task.CompletedTask; }
}

public class PushSender : INotificationSender
{
    public Task SendAsync(string r, string m) { Console.WriteLine($"Push → {r}: {m}"); return Task.CompletedTask; }
}

// The Factory — one place that knows how to create senders
public interface INotificationSenderFactory
{
    INotificationSender Create(string type);
}

public class NotificationSenderFactory : INotificationSenderFactory
{
    public INotificationSender Create(string type) => type switch
    {
        "email" => new EmailSender(),
        "sms"   => new SmsSender(),
        "push"  => new PushSender(),
        _       => throw new ArgumentException($"Unknown notification type: {type}")
    };
}

// Usage — no new-ing up concrete types in business logic
public class UserService
{
    private readonly INotificationSenderFactory _factory;

    public UserService(INotificationSenderFactory factory) { _factory = factory; }

    public async Task NotifyUserAsync(string preferredChannel, string recipient, string message)
    {
        var sender = _factory.Create(preferredChannel);
        await sender.SendAsync(recipient, message);
    }
}
```

**When to use**: when the type of object to create is determined at runtime (user preference, configuration, feature flags).

**When NOT to use**: when there is only ever one type — a factory for one thing is just extra indirection.

---

### Builder

**Problem**: You have a complex object with many optional parameters. A constructor with 12 parameters is unusable.

**Analogy**: Ordering a custom sandwich at a deli. You tell the server each ingredient one at a time: "bread first, then turkey, then Swiss, skip the tomatoes, add mustard". The server (builder) assembles it step by step. You do not have to provide all ingredients upfront.

```csharp
// BAD: constructor with too many parameters — easy to get wrong
var email = new Email(
    "alice@example.com",   // to
    "bob@example.com",     // from
    "Hello",               // subject
    "<h1>Hi</h1>",         // htmlBody
    "Hi",                  // plainTextBody
    true,                  // isHighPriority
    new[] { "attachment.pdf" }, // attachments
    new[] { "cc@example.com" }, // cc
    new[] { "bcc@example.com"}, // bcc
    DateTime.UtcNow.AddHours(1) // scheduledAt
);
// Which argument is which? Very easy to swap cc and bcc

// GOOD: Builder pattern
public class Email
{
    public string   To          { get; private set; } = string.Empty;
    public string   From        { get; private set; } = string.Empty;
    public string   Subject     { get; private set; } = string.Empty;
    public string   HtmlBody    { get; private set; } = string.Empty;
    public string   PlainBody   { get; private set; } = string.Empty;
    public bool     IsHighPriority { get; private set; }
    public List<string> Attachments { get; private set; } = new();
    public List<string> CC        { get; private set; } = new();
    public List<string> BCC       { get; private set; } = new();
    public DateTime?    ScheduledAt { get; private set; }

    private Email() { }

    // The Builder lives inside the class it builds (common pattern)
    public class Builder
    {
        private readonly Email _email = new();

        // Fluent API: each method returns this so calls can be chained
        public Builder To(string address)        { _email.To          = address;   return this; }
        public Builder From(string address)      { _email.From        = address;   return this; }
        public Builder Subject(string subject)   { _email.Subject     = subject;   return this; }
        public Builder HtmlBody(string html)     { _email.HtmlBody    = html;      return this; }
        public Builder PlainBody(string text)    { _email.PlainBody   = text;      return this; }
        public Builder HighPriority()            { _email.IsHighPriority = true;   return this; }
        public Builder Attach(string path)       { _email.Attachments.Add(path);  return this; }
        public Builder WithCC(string address)    { _email.CC.Add(address);        return this; }
        public Builder WithBCC(string address)   { _email.BCC.Add(address);       return this; }
        public Builder ScheduleFor(DateTime at)  { _email.ScheduledAt = at;       return this; }

        public Email Build()
        {
            // Validate required fields before building
            if (string.IsNullOrEmpty(_email.To))
                throw new InvalidOperationException("Email must have a recipient");
            if (string.IsNullOrEmpty(_email.Subject))
                throw new InvalidOperationException("Email must have a subject");

            return _email;
        }
    }
}

// Usage — readable, self-documenting, impossible to mix up parameters
var email = new Email.Builder()
    .To("alice@example.com")
    .From("bob@example.com")
    .Subject("Hello from Builder Pattern")
    .HtmlBody("<h1>Hi Alice!</h1>")
    .PlainBody("Hi Alice!")
    .WithCC("manager@example.com")
    .HighPriority()
    .Attach("report.pdf")
    .ScheduleFor(DateTime.UtcNow.AddHours(1))
    .Build();

Console.WriteLine($"Email to: {email.To}, Priority: {email.IsHighPriority}");
```

**When to use**: objects with many optional fields, especially when order of fields matters and using positional arguments is confusing.

**When NOT to use**: simple objects with 2–3 required properties — use a record type instead.

---

## Structural Patterns

### Decorator

**Problem**: You want to add behaviour to an existing class without modifying it. You want to compose behaviours at runtime.

**Analogy**: Coffee orders at a coffee shop. Start with a plain espresso. Add milk (Latte). Add caramel syrup (Caramel Latte). Add an extra shot (Double Caramel Latte). Each "add" wraps the previous coffee and extends it. The base espresso code never changes.

```csharp
// The base abstraction — both the real and decorator implement this
public interface ICoffee
{
    string Description { get; }
    decimal Cost { get; }
}

// The real thing
public class Espresso : ICoffee
{
    public string  Description => "Espresso";
    public decimal Cost        => 2.50m;
}

// Base decorator — holds a reference to the thing it wraps
public abstract class CoffeeDecorator : ICoffee
{
    protected readonly ICoffee _coffee;

    protected CoffeeDecorator(ICoffee coffee) { _coffee = coffee; }

    public virtual string  Description => _coffee.Description;
    public virtual decimal Cost        => _coffee.Cost;
}

// Each decorator adds one behaviour
public class Milk : CoffeeDecorator
{
    public Milk(ICoffee coffee) : base(coffee) { }
    public override string  Description => _coffee.Description + ", Milk";
    public override decimal Cost        => _coffee.Cost + 0.30m;
}

public class CaramelSyrup : CoffeeDecorator
{
    public CaramelSyrup(ICoffee coffee) : base(coffee) { }
    public override string  Description => _coffee.Description + ", Caramel";
    public override decimal Cost        => _coffee.Cost + 0.50m;
}

public class ExtraShot : CoffeeDecorator
{
    public ExtraShot(ICoffee coffee) : base(coffee) { }
    public override string  Description => _coffee.Description + ", Extra Shot";
    public override decimal Cost        => _coffee.Cost + 1.00m;
}

// Compose at runtime — any combination, any order
ICoffee order = new Espresso();
order = new Milk(order);           // Espresso + Milk
order = new CaramelSyrup(order);   // Espresso + Milk + Caramel
order = new ExtraShot(order);      // Espresso + Milk + Caramel + Extra Shot

Console.WriteLine($"{order.Description}: £{order.Cost}");
// Output: Espresso, Milk, Caramel, Extra Shot: £4.30

// Real-world .NET example: ASP.NET Core middleware IS the decorator pattern
// Each middleware wraps the next one in the pipeline
// app.UseAuthentication() wraps the next middleware
// app.UseAuthorization()  wraps the next middleware
// etc.
```

**Decorator in .NET: logging and caching wrappers**

```csharp
// Base service
public interface IProductRepository
{
    Task<Product?> GetByIdAsync(int id);
}

// Real implementation
public class EfProductRepository : IProductRepository
{
    private readonly AppDbContext _context;
    public EfProductRepository(AppDbContext ctx) { _context = ctx; }

    public async Task<Product?> GetByIdAsync(int id) =>
        await _context.Products.FindAsync(id);
}

// Caching decorator — wraps the real repository without modifying it
public class CachedProductRepository : IProductRepository
{
    private readonly IProductRepository _inner;
    private readonly IMemoryCache        _cache;

    public CachedProductRepository(IProductRepository inner, IMemoryCache cache)
    {
        _inner = inner;
        _cache = cache;
    }

    public async Task<Product?> GetByIdAsync(int id)
    {
        var cacheKey = $"product:{id}";
        if (_cache.TryGetValue(cacheKey, out Product? cached))
        {
            Console.WriteLine($"Cache hit for product {id}");
            return cached;
        }

        var product = await _inner.GetByIdAsync(id);
        if (product is not null)
            _cache.Set(cacheKey, product, TimeSpan.FromMinutes(5));

        return product;
    }
}

// Register in DI: the DI container wraps EfProductRepository with CachedProductRepository
builder.Services.AddMemoryCache();
builder.Services.AddScoped<EfProductRepository>();
builder.Services.AddScoped<IProductRepository>(sp =>
    new CachedProductRepository(
        sp.GetRequiredService<EfProductRepository>(),
        sp.GetRequiredService<IMemoryCache>()
    )
);

public record Product(int Id, string Name, decimal Price);
```

**When to use**: adding cross-cutting concerns (caching, logging, validation, retry) without modifying the original class.

**When NOT to use**: when inheritance is simpler and you only have one "layer" of added behaviour.

---

### Adapter

**Problem**: You have an existing class with an incompatible interface, and you want to use it without modifying it.

**Analogy**: A UK to EU power adapter. Your UK laptop plug has three pins. The EU socket takes two round pins. The adapter converts one format to the other. The laptop and the socket do not change — only the adapter sits between them.

```csharp
// You have an old logging library you cannot modify
public class LegacyLogger
{
    public void WriteInfo(string message)  => Console.WriteLine($"[INFO]  {message}");
    public void WriteError(string message) => Console.WriteLine($"[ERROR] {message}");
}

// Your new code expects ILogger<T> from .NET
// But LegacyLogger does not implement ILogger<T>

// The Adapter — wraps LegacyLogger and presents the ILogger interface
public class LegacyLoggerAdapter<T> : ILogger<T>
{
    private readonly LegacyLogger _legacy = new();

    public IDisposable? BeginScope<TState>(TState state) where TState : notnull => null;

    public bool IsEnabled(LogLevel logLevel) => true;

    public void Log<TState>(
        LogLevel logLevel,
        EventId eventId,
        TState state,
        Exception? exception,
        Func<TState, Exception?, string> formatter)
    {
        var message = formatter(state, exception);
        if (logLevel >= LogLevel.Error)
            _legacy.WriteError(message);
        else
            _legacy.WriteInfo(message);
    }
}

// Your new services use ILogger<T> — the adapter makes it work transparently
public class OrderService
{
    private readonly ILogger<OrderService> _logger;

    public OrderService(ILogger<OrderService> logger) { _logger = logger; }

    public void ProcessOrder()
    {
        _logger.LogInformation("Processing order...");
        _logger.LogError("Something went wrong");
    }
}
```

**When to use**: integrating third-party code, legacy systems, or APIs with incompatible interfaces.

**When NOT to use**: when you control both interfaces — refactor directly instead.

---

## Behavioral Patterns

### Strategy

Already covered in SOLID (Open/Closed Principle). The key practical use:

```csharp
// Strategy pattern for sorting algorithms
public interface ISortStrategy<T>
{
    IList<T> Sort(IList<T> items);
}

public class QuickSort<T> : ISortStrategy<T> where T : IComparable<T>
{
    public IList<T> Sort(IList<T> items)
    {
        // Quick sort implementation
        return items.OrderBy(x => x).ToList();  // simplified
    }
}

public class MergeSort<T> : ISortStrategy<T> where T : IComparable<T>
{
    public IList<T> Sort(IList<T> items) => items.OrderBy(x => x).ToList();  // simplified
}

public class DataProcessor<T> where T : IComparable<T>
{
    private ISortStrategy<T> _strategy;

    public DataProcessor(ISortStrategy<T> strategy) { _strategy = strategy; }

    // Swap strategy at runtime without changing this class
    public void SetStrategy(ISortStrategy<T> strategy) { _strategy = strategy; }

    public IList<T> Process(IList<T> data) => _strategy.Sort(data);
}
```

---

### Observer (Events)

**Problem**: One object changes state and many other objects need to know about it, but the source should not know about all the listeners.

**Analogy**: A YouTube channel. When the channel publishes a video, all subscribers get notified. The channel does not know who is subscribed — it just publishes. Subscribers can join or leave at any time.

```csharp
// C# has built-in observer support: events and EventHandler

// Publisher: raises events when something important happens
public class OrderService
{
    // Declare the event — anyone can subscribe
    public event EventHandler<OrderPlacedEventArgs>? OrderPlaced;

    public async Task<Order> PlaceOrderAsync(int productId, int quantity, string customerId)
    {
        var order = new Order(Guid.NewGuid(), productId, quantity, customerId, DateTime.UtcNow);

        // ... save to database ...

        // Notify all subscribers — they decide what to do
        OrderPlaced?.Invoke(this, new OrderPlacedEventArgs(order));

        return order;
    }
}

// Event data
public class OrderPlacedEventArgs : EventArgs
{
    public Order Order { get; }
    public OrderPlacedEventArgs(Order order) { Order = order; }
}

// Subscribers — each handles the event independently
public class EmailNotificationHandler
{
    public void OnOrderPlaced(object? sender, OrderPlacedEventArgs e)
    {
        Console.WriteLine($"Sending confirmation email for order {e.Order.Id}");
    }
}

public class InventoryHandler
{
    public void OnOrderPlaced(object? sender, OrderPlacedEventArgs e)
    {
        Console.WriteLine($"Reserving {e.Order.Quantity} units for order {e.Order.Id}");
    }
}

public class AuditHandler
{
    public void OnOrderPlaced(object? sender, OrderPlacedEventArgs e)
    {
        Console.WriteLine($"Audit log: Order {e.Order.Id} placed at {e.Order.PlacedAt}");
    }
}

// Wiring up — subscribe the handlers to the event
var orderService = new OrderService();
var emailHandler    = new EmailNotificationHandler();
var inventoryHandler = new InventoryHandler();
var auditHandler    = new AuditHandler();

orderService.OrderPlaced += emailHandler.OnOrderPlaced;
orderService.OrderPlaced += inventoryHandler.OnOrderPlaced;
orderService.OrderPlaced += auditHandler.OnOrderPlaced;

// Place an order — all three handlers fire automatically
await orderService.PlaceOrderAsync(42, 2, "customer-123");
// Output:
// Sending confirmation email for order [guid]
// Reserving 2 units for order [guid]
// Audit log: Order [guid] placed at [datetime]

public record Order(Guid Id, int ProductId, int Quantity, string CustomerId, DateTime PlacedAt);
```

**When to use**: decoupling publishers from subscribers, event-driven architectures, UI notifications.

**When NOT to use**: simple sequential operations where the call order must be guaranteed — events fire in subscription order but this is an implementation detail.

---

### Command

**Problem**: You want to encapsulate a request as an object — to queue it, log it, undo it, or retry it.

**Analogy**: A waiter taking your order. You tell the waiter what you want (the command). The waiter writes it down (the command object). The kitchen executes it later. The waiter can read out your order, the manager can audit all orders, and if you change your mind, the waiter can "undo" the order before it reaches the kitchen.

```csharp
// The command interface — every command has an Execute method
public interface ICommand
{
    Task ExecuteAsync();
}

// A concrete command — encapsulates "transfer money" as an object
public class TransferMoneyCommand : ICommand
{
    private readonly BankAccount _from;
    private readonly BankAccount _to;
    private readonly decimal     _amount;

    public TransferMoneyCommand(BankAccount from, BankAccount to, decimal amount)
    {
        _from   = from;
        _to     = to;
        _amount = amount;
    }

    public async Task ExecuteAsync()
    {
        if (_from.Balance < _amount)
            throw new InvalidOperationException("Insufficient funds");

        _from.Balance -= _amount;
        _to.Balance   += _amount;

        Console.WriteLine($"Transferred £{_amount} from {_from.Name} to {_to.Name}");
        await Task.CompletedTask;
    }
}

// Command with Undo support
public interface IUndoableCommand : ICommand
{
    Task UndoAsync();
}

public class TransferMoneyUndoableCommand : IUndoableCommand
{
    private readonly BankAccount _from;
    private readonly BankAccount _to;
    private readonly decimal     _amount;
    private bool _executed;

    public TransferMoneyUndoableCommand(BankAccount from, BankAccount to, decimal amount)
    { _from = from; _to = to; _amount = amount; }

    public async Task ExecuteAsync()
    {
        _from.Balance -= _amount;
        _to.Balance   += _amount;
        _executed = true;
        await Task.CompletedTask;
    }

    public async Task UndoAsync()
    {
        if (!_executed)
            throw new InvalidOperationException("Command not yet executed");

        // Reverse the transfer
        _to.Balance   -= _amount;
        _from.Balance += _amount;
        _executed = false;
        Console.WriteLine($"Undid transfer of £{_amount}");
        await Task.CompletedTask;
    }
}

// Command invoker — manages a queue of commands (could also be an undo stack)
public class CommandInvoker
{
    private readonly Stack<IUndoableCommand> _history = new();

    public async Task ExecuteAsync(IUndoableCommand command)
    {
        await command.ExecuteAsync();
        _history.Push(command);
    }

    public async Task UndoLastAsync()
    {
        if (_history.Count == 0) return;
        var lastCommand = _history.Pop();
        await lastCommand.UndoAsync();
    }
}

public class BankAccount
{
    public string  Name    { get; }
    public decimal Balance { get; set; }
    public BankAccount(string name, decimal balance) { Name = name; Balance = balance; }
}

// Usage
var alice   = new BankAccount("Alice", 1000m);
var bob     = new BankAccount("Bob",   500m);
var invoker = new CommandInvoker();

Console.WriteLine($"Before: Alice={alice.Balance}, Bob={bob.Balance}");

var transfer = new TransferMoneyUndoableCommand(alice, bob, 200m);
await invoker.ExecuteAsync(transfer);
Console.WriteLine($"After transfer: Alice={alice.Balance}, Bob={bob.Balance}");

await invoker.UndoLastAsync();
Console.WriteLine($"After undo: Alice={alice.Balance}, Bob={bob.Balance}");
```

**In .NET, MediatR implements the Command pattern** for CQRS (covered in the Clean Architecture file).

**When to use**: undo/redo, queuing operations, audit logging, transactional batches.

**When NOT to use**: simple method calls that do not need to be queued, audited, or undone.

---

### Pipeline / Chain of Responsibility

**Problem**: A request needs to pass through a series of handlers. Each handler decides whether to process the request, pass it on, or stop it.

**Analogy**: Airport security. Your bag goes through X-ray (handler 1), then explosive trace detection (handler 2), then a manual search if flagged (handler 3). Each handler processes what it can and passes the rest along. If any handler flags the bag, the chain stops.

This is exactly how ASP.NET Core middleware works.

```csharp
// Pipeline pattern for processing orders
public class OrderContext
{
    public Order Order         { get; }
    public bool  IsApproved    { get; set; } = false;
    public List<string> Errors { get; }       = new();

    public OrderContext(Order order) { Order = order; }
}

public abstract class OrderHandler
{
    private OrderHandler? _next;

    // Fluent API to chain handlers
    public OrderHandler SetNext(OrderHandler next)
    {
        _next = next;
        return next;
    }

    public virtual async Task HandleAsync(OrderContext context)
    {
        // Pass to next handler in the chain (if there is one)
        if (_next is not null)
            await _next.HandleAsync(context);
    }
}

// Handler 1: validate the order
public class OrderValidationHandler : OrderHandler
{
    public override async Task HandleAsync(OrderContext context)
    {
        if (context.Order.Quantity <= 0)
        {
            context.Errors.Add("Quantity must be positive");
            return;  // stop the chain — do not call base
        }

        Console.WriteLine("Validation passed");
        await base.HandleAsync(context);  // pass to next handler
    }
}

// Handler 2: check stock availability
public class StockCheckHandler : OrderHandler
{
    private readonly int _availableStock;

    public StockCheckHandler(int availableStock) { _availableStock = availableStock; }

    public override async Task HandleAsync(OrderContext context)
    {
        if (context.Order.Quantity > _availableStock)
        {
            context.Errors.Add($"Only {_availableStock} units in stock");
            return;
        }

        Console.WriteLine("Stock available");
        await base.HandleAsync(context);
    }
}

// Handler 3: credit check for large orders
public class CreditCheckHandler : OrderHandler
{
    public override async Task HandleAsync(OrderContext context)
    {
        if (context.Order.Total > 10000m)
        {
            // Simulate credit check
            Console.WriteLine("Running credit check for large order...");
        }

        context.IsApproved = true;  // all handlers passed — approve
        Console.WriteLine("Order approved");
        await base.HandleAsync(context);
    }
}

// Build and use the pipeline
var validation  = new OrderValidationHandler();
var stockCheck  = new StockCheckHandler(availableStock: 50);
var creditCheck = new CreditCheckHandler();

// Chain: validation → stock check → credit check
validation.SetNext(stockCheck).SetNext(creditCheck);

var context = new OrderContext(new Order(Guid.NewGuid(), 5, 5, "customer1", DateTime.UtcNow));
await validation.HandleAsync(context);

if (context.IsApproved)
    Console.WriteLine("Order processed successfully");
else
    Console.WriteLine($"Order rejected: {string.Join(", ", context.Errors)}");
```

---

## Pattern Summary Table

| Pattern | Category | Problem Solved | .NET Example |
|---|---|---|---|
| Singleton | Creational | One instance needed | `AddSingleton<T>()` |
| Factory | Creational | Type decided at runtime | `IServiceProvider.GetService<T>()` |
| Builder | Creational | Complex object construction | `WebApplication.CreateBuilder()` |
| Decorator | Structural | Add behaviour without modifying | ASP.NET Core middleware, `ILogger` pipeline |
| Adapter | Structural | Incompatible interfaces | `HttpMessageHandler` adapters |
| Strategy | Behavioral | Swap algorithms | `IPasswordHasher<T>` implementations |
| Observer | Behavioral | Event broadcasting | `event`, `INotificationHandler` (MediatR) |
| Command | Behavioral | Encapsulate request as object | MediatR `IRequest` / `IRequestHandler` |
| Pipeline | Behavioral | Chain of processing steps | ASP.NET Core middleware, MediatR pipeline behaviours |

---

## Common Mistakes and How to Fix Them

### Mistake 1: Singleton with mutable state

```csharp
// BAD: Singleton with mutable shared state causes race conditions
public class RequestCounter
{
    private static int _count = 0;  // shared across all threads
    public void Increment() => _count++;  // not thread-safe!
}

// Fix: use Interlocked for thread-safe increments
public class RequestCounter
{
    private static int _count = 0;
    public void Increment()    => Interlocked.Increment(ref _count);
    public int  GetCount()     => Volatile.Read(ref _count);
}
// Or better: use a dedicated thread-safe counter like System.Collections.Concurrent.ConcurrentDictionary
```

### Mistake 2: Factory that creates objects with too many dependencies

```csharp
// BAD: factory manually creates objects with many dependencies
public class ServiceFactory
{
    public OrderService Create()
    {
        var repo    = new SqlOrderRepository(/* connection string */);
        var logger  = new FileLogger(/* path */);
        var emailer = new SmtpEmailSender(/* smtp settings */);
        return new OrderService(repo, logger, emailer);
    }
}

// GOOD: let the DI container act as a factory
// Register all dependencies, and just resolve OrderService
var orderService = serviceProvider.GetRequiredService<OrderService>();
// DI container creates and injects all dependencies automatically
```

### Mistake 3: Forgetting to unsubscribe from events (memory leak)

```csharp
// BAD: event handler is never removed — the publisher holds a reference to the subscriber
// Subscriber cannot be garbage collected as long as publisher exists
orderService.OrderPlaced += handler.OnOrderPlaced;

// Fix: unsubscribe when done (especially in scoped/transient services)
orderService.OrderPlaced += handler.OnOrderPlaced;
// ... later ...
orderService.OrderPlaced -= handler.OnOrderPlaced;

// In .NET, prefer IObservable<T>/Rx or MediatR for event broadcasting
// — they handle subscription lifetime automatically
```

---

## Exercises

---

**Exercise 1 — Factory for report types**
Create a factory that produces different report formatters (CSV, JSON, HTML) based on a string input.

```csharp
// Solution
public interface IReportFormatter { string Format(IEnumerable<string[]> rows); }
public class CsvFormatter  : IReportFormatter { public string Format(IEnumerable<string[]> rows) => string.Join("\n", rows.Select(r => string.Join(",", r))); }
public class JsonFormatter : IReportFormatter { public string Format(IEnumerable<string[]> rows) => System.Text.Json.JsonSerializer.Serialize(rows); }
public class HtmlFormatter : IReportFormatter
{
    public string Format(IEnumerable<string[]> rows)
    {
        var sb = new System.Text.StringBuilder("<table>");
        foreach (var row in rows) sb.Append("<tr>" + string.Join("", row.Select(c => $"<td>{c}</td>")) + "</tr>");
        return sb.Append("</table>").ToString();
    }
}

public class ReportFormatterFactory
{
    public IReportFormatter Create(string format) => format.ToLower() switch
    {
        "csv"  => new CsvFormatter(),
        "json" => new JsonFormatter(),
        "html" => new HtmlFormatter(),
        _      => throw new ArgumentException($"Unknown format: {format}")
    };
}

// Test
var factory   = new ReportFormatterFactory();
var formatter = factory.Create("csv");
Console.WriteLine(formatter.Format(new[] { new[] { "Alice", "3.8" }, new[] { "Bob", "3.2" } }));
```

---

**Exercise 2 — Builder for HTTP requests**
Build a `HttpRequestBuilder` that constructs an `HttpRequestMessage` with a fluent API: `.WithUrl(url).WithMethod(method).WithHeader(key, value).WithJsonBody(obj).Build()`.

```csharp
// Solution
public class HttpRequestBuilder
{
    private string _url     = string.Empty;
    private HttpMethod _method = HttpMethod.Get;
    private readonly Dictionary<string, string> _headers = new();
    private string? _body;

    public HttpRequestBuilder WithUrl(string url)            { _url    = url;    return this; }
    public HttpRequestBuilder WithMethod(HttpMethod method)  { _method = method; return this; }
    public HttpRequestBuilder WithHeader(string k, string v) { _headers[k] = v; return this; }
    public HttpRequestBuilder WithJsonBody<T>(T obj)
    {
        _body = System.Text.Json.JsonSerializer.Serialize(obj);
        _headers["Content-Type"] = "application/json";
        return this;
    }

    public HttpRequestMessage Build()
    {
        var request = new HttpRequestMessage(_method, _url);
        foreach (var (key, val) in _headers)
            request.Headers.TryAddWithoutValidation(key, val);
        if (_body is not null)
            request.Content = new StringContent(_body);
        return request;
    }
}

var request = new HttpRequestBuilder()
    .WithUrl("https://api.example.com/orders")
    .WithMethod(HttpMethod.Post)
    .WithHeader("Authorization", "Bearer token123")
    .WithJsonBody(new { ProductId = 42, Quantity = 2 })
    .Build();

Console.WriteLine($"Method: {request.Method}, URL: {request.RequestUri}");
```

---

**Exercise 3 — Decorator for logging**
Wrap an `IOrderRepository` with a `LoggingOrderRepository` decorator that logs every method call.

```csharp
// Solution
public class LoggingOrderRepository : IOrderRepository
{
    private readonly IOrderRepository _inner;
    private readonly ILogger<LoggingOrderRepository> _logger;

    public LoggingOrderRepository(IOrderRepository inner, ILogger<LoggingOrderRepository> logger)
    { _inner = inner; _logger = logger; }

    public async Task SaveAsync(Order order)
    {
        _logger.LogInformation("Saving order {OrderId}", order.Id);
        await _inner.SaveAsync(order);
        _logger.LogInformation("Order {OrderId} saved", order.Id);
    }

    public async Task<Order?> GetByIdAsync(int id)
    {
        _logger.LogInformation("Fetching order {OrderId}", id);
        var result = await _inner.GetByIdAsync(id);
        _logger.LogInformation("Order {OrderId} {Found}", id, result is null ? "not found" : "found");
        return result;
    }
}
```

---

**Exercise 4 — Observer for domain events**
Create a `UserRegistered` domain event. Two handlers: one sends a welcome email, one logs the registration. Wire them up without the publisher knowing about either handler.

```csharp
// Solution
public class UserRegisteredEvent
{
    public string Email     { get; }
    public DateTime OccurredAt { get; }
    public UserRegisteredEvent(string email) { Email = email; OccurredAt = DateTime.UtcNow; }
}

public class UserService
{
    public event EventHandler<UserRegisteredEvent>? UserRegistered;

    public async Task RegisterAsync(string email)
    {
        // ... create user ...
        UserRegistered?.Invoke(this, new UserRegisteredEvent(email));
        await Task.CompletedTask;
    }
}

var svc = new UserService();
svc.UserRegistered += (_, e) => Console.WriteLine($"Welcome email sent to {e.Email}");
svc.UserRegistered += (_, e) => Console.WriteLine($"Audit: user {e.Email} registered at {e.OccurredAt}");

await svc.RegisterAsync("alice@example.com");
```

---

**Exercise 5 — Command with undo**
Implement a `TextEditor` with `TypeTextCommand` and `DeleteTextCommand`. Use the `CommandInvoker` to execute and undo edits.

```csharp
// Solution
public class TextDocument
{
    public System.Text.StringBuilder Content { get; } = new();
    public override string ToString() => Content.ToString();
}

public class TypeTextCommand : IUndoableCommand
{
    private readonly TextDocument _doc;
    private readonly string       _text;

    public TypeTextCommand(TextDocument doc, string text) { _doc = doc; _text = text; }

    public Task ExecuteAsync() { _doc.Content.Append(_text); return Task.CompletedTask; }
    public Task UndoAsync()    { _doc.Content.Remove(_doc.Content.Length - _text.Length, _text.Length); return Task.CompletedTask; }
}

var doc     = new TextDocument();
var invoker = new CommandInvoker();

await invoker.ExecuteAsync(new TypeTextCommand(doc, "Hello"));
await invoker.ExecuteAsync(new TypeTextCommand(doc, " World"));
Console.WriteLine($"After typing: {doc}");  // Hello World

await invoker.UndoLastAsync();
Console.WriteLine($"After undo: {doc}");    // Hello

await invoker.UndoLastAsync();
Console.WriteLine($"After undo: {doc}");    // (empty)
```

---

**Exercise 6 — Pipeline for data validation**
Build a validation pipeline for a `CreateUserRequest`. Chain three handlers: email format check, password strength check, username availability check.

```csharp
// Solution
public class UserContext
{
    public string Email    { get; init; } = string.Empty;
    public string Password { get; init; } = string.Empty;
    public string Username { get; init; } = string.Empty;
    public List<string> Errors { get; } = new();
    public bool IsValid => Errors.Count == 0;
}

public abstract class UserValidationHandler
{
    private UserValidationHandler? _next;
    public UserValidationHandler SetNext(UserValidationHandler next) { _next = next; return next; }
    public virtual async Task HandleAsync(UserContext ctx)
    {
        if (_next is not null) await _next.HandleAsync(ctx);
    }
}

public class EmailFormatValidator : UserValidationHandler
{
    public override async Task HandleAsync(UserContext ctx)
    {
        if (!ctx.Email.Contains('@')) ctx.Errors.Add("Invalid email format");
        else await base.HandleAsync(ctx);
    }
}

public class PasswordStrengthValidator : UserValidationHandler
{
    public override async Task HandleAsync(UserContext ctx)
    {
        if (ctx.Password.Length < 8) ctx.Errors.Add("Password must be at least 8 characters");
        else await base.HandleAsync(ctx);
    }
}

public class UsernameAvailabilityValidator : UserValidationHandler
{
    private static readonly HashSet<string> _taken = new() { "admin", "root", "system" };

    public override async Task HandleAsync(UserContext ctx)
    {
        if (_taken.Contains(ctx.Username.ToLower())) ctx.Errors.Add("Username is taken");
        else await base.HandleAsync(ctx);
    }
}

// Wire and test
var emailVal    = new EmailFormatValidator();
var passwordVal = new PasswordStrengthValidator();
var usernameVal = new UsernameAvailabilityValidator();

emailVal.SetNext(passwordVal).SetNext(usernameVal);

var ctx = new UserContext { Email = "alice@example.com", Password = "secure123", Username = "alice" };
await emailVal.HandleAsync(ctx);
Console.WriteLine(ctx.IsValid ? "Valid user" : string.Join(", ", ctx.Errors));
```

---

**Exercise 7 — Strategy for payment**
Create a payment processing system with `CreditCard`, `PayPal`, and `Crypto` strategies. Swap strategy at runtime.

```csharp
// Solution
public interface IPaymentStrategy { Task<bool> PayAsync(decimal amount, string reference); }

public class CreditCardPayment : IPaymentStrategy
{
    public Task<bool> PayAsync(decimal amount, string reference)
    { Console.WriteLine($"Charged £{amount} to card ref {reference}"); return Task.FromResult(true); }
}

public class PayPalPayment : IPaymentStrategy
{
    public Task<bool> PayAsync(decimal amount, string reference)
    { Console.WriteLine($"PayPal payment of £{amount} for {reference}"); return Task.FromResult(true); }
}

public class CryptoPayment : IPaymentStrategy
{
    public Task<bool> PayAsync(decimal amount, string reference)
    { Console.WriteLine($"Crypto transfer of £{amount} for {reference}"); return Task.FromResult(true); }
}

public class PaymentProcessor
{
    private IPaymentStrategy _strategy;
    public PaymentProcessor(IPaymentStrategy strategy) { _strategy = strategy; }
    public void SetStrategy(IPaymentStrategy strategy) { _strategy = strategy; }
    public Task<bool> ProcessAsync(decimal amount, string reference) => _strategy.PayAsync(amount, reference);
}

var processor = new PaymentProcessor(new CreditCardPayment());
await processor.ProcessAsync(99.99m, "ORDER-001");

processor.SetStrategy(new PayPalPayment());
await processor.ProcessAsync(149.00m, "ORDER-002");
```

---

**Exercise 8 — Adapter for third-party API**
You have a `WeatherApiClient` with method `GetForecast(string city)`. Your app uses `IWeatherProvider` with method `GetWeatherAsync(string location)`. Write an adapter.

```csharp
// Solution
// Third-party client (cannot modify)
public class WeatherApiClient
{
    public string GetForecast(string city) => $"Sunny in {city}";
}

// Your interface
public interface IWeatherProvider
{
    Task<string> GetWeatherAsync(string location);
}

// Adapter
public class WeatherApiAdapter : IWeatherProvider
{
    private readonly WeatherApiClient _client = new();

    public Task<string> GetWeatherAsync(string location)
    {
        var result = _client.GetForecast(location);  // call the old API
        return Task.FromResult(result);              // wrap in Task for async interface
    }
}

// Register in DI
builder.Services.AddScoped<IWeatherProvider, WeatherApiAdapter>();
```

---

**Exercise 9 — Builder for query objects**
Create a `QueryBuilder` for the School database that builds a parameterised SQL query: `.ForTable("Students").WithCondition("GPA > 3.0").WithOrder("LastName").WithPagination(1, 10).Build()`.

```csharp
// Solution
public class QueryBuilder
{
    private string _table  = string.Empty;
    private readonly List<string> _conditions = new();
    private string? _orderBy;
    private int _skip = 0;
    private int _take = int.MaxValue;

    public QueryBuilder ForTable(string table) { _table = table; return this; }
    public QueryBuilder WithCondition(string condition) { _conditions.Add(condition); return this; }
    public QueryBuilder WithOrder(string column) { _orderBy = column; return this; }
    public QueryBuilder WithPagination(int page, int pageSize) { _skip = (page - 1) * pageSize; _take = pageSize; return this; }

    public string Build()
    {
        var sql = $"SELECT * FROM {_table}";
        if (_conditions.Any()) sql += " WHERE " + string.Join(" AND ", _conditions);
        if (_orderBy is not null) sql += $" ORDER BY {_orderBy}";
        if (_take != int.MaxValue) sql += $" LIMIT {_take} OFFSET {_skip}";
        return sql;
    }
}

var query = new QueryBuilder()
    .ForTable("Students")
    .WithCondition("GPA > 3.0")
    .WithCondition("IsDeleted = 0")
    .WithOrder("LastName")
    .WithPagination(1, 10)
    .Build();

Console.WriteLine(query);
// SELECT * FROM Students WHERE GPA > 3.0 AND IsDeleted = 0 ORDER BY LastName LIMIT 10 OFFSET 0
```

---

**Exercise 10 — MediatR Command pattern**
Install MediatR. Create a `PlaceOrderCommand` and `PlaceOrderHandler`. Dispatch the command from a controller without the controller knowing anything about the handler.

```bash
dotnet add package MediatR
dotnet add package MediatR.Extensions.Microsoft.DependencyInjection
```

```csharp
// Solution
// Command (the request)
public record PlaceOrderCommand(int ProductId, int Quantity, string CustomerId)
    : IRequest<OrderResult>;

public record OrderResult(Guid OrderId, bool Success, string Message);

// Handler (the processor)
public class PlaceOrderHandler : IRequestHandler<PlaceOrderCommand, OrderResult>
{
    private readonly ILogger<PlaceOrderHandler> _logger;

    public PlaceOrderHandler(ILogger<PlaceOrderHandler> logger) { _logger = logger; }

    public async Task<OrderResult> Handle(PlaceOrderCommand request, CancellationToken ct)
    {
        _logger.LogInformation("Processing order for {CustomerId}", request.CustomerId);
        // ... actual business logic ...
        var orderId = Guid.NewGuid();
        return new OrderResult(orderId, true, "Order placed successfully");
    }
}

// Registration in Program.cs
builder.Services.AddMediatR(cfg => cfg.RegisterServicesFromAssemblyContaining<Program>());

// Controller — depends only on IMediator, not on the handler
[ApiController]
[Route("api/orders")]
public class OrdersController : ControllerBase
{
    private readonly IMediator _mediator;
    public OrdersController(IMediator mediator) { _mediator = mediator; }

    [HttpPost]
    public async Task<IActionResult> PlaceOrder([FromBody] PlaceOrderCommand command)
    {
        var result = await _mediator.Send(command);
        return result.Success ? Ok(result) : BadRequest(result.Message);
    }
}
```

---

**Exercise 11 — Decorator with DI**
Register two decorators on `IProductRepository`: `CachedProductRepository` wraps `EfProductRepository`, and `LoggingProductRepository` wraps `CachedProductRepository`.

```csharp
// Solution — manual wiring in Program.cs
builder.Services.AddMemoryCache();
builder.Services.AddScoped<EfProductRepository>();

builder.Services.AddScoped<IProductRepository>(sp =>
{
    var ef      = sp.GetRequiredService<EfProductRepository>();
    var cache   = sp.GetRequiredService<IMemoryCache>();
    var logger  = sp.GetRequiredService<ILogger<LoggingProductRepository>>();

    var cached  = new CachedProductRepository(ef, cache);
    return new LoggingProductRepository(cached, logger);
});
// Resolving IProductRepository: Logging → Caching → EF Core
```

---

**Exercise 12 — Identify the pattern**
For each code snippet, identify the design pattern used.

```csharp
// A — what pattern is this?
public class RetryHttpHandler : DelegatingHandler
{
    protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken ct)
    {
        for (int i = 0; i < 3; i++)
        {
            var response = await base.SendAsync(request, ct);
            if (response.IsSuccessStatusCode) return response;
        }
        throw new HttpRequestException("Failed after 3 retries");
    }
}
// Answer: Decorator (DelegatingHandler decorates the inner handler)

// B — what pattern?
public class NotificationRouter
{
    private readonly Dictionary<string, INotificationSender> _senders;
    public INotificationSender GetSender(string channel) => _senders[channel];
}
// Answer: Factory (retrieves the correct implementation at runtime)

// C — what pattern?
builder.Services.AddSingleton<IAppConfiguration, AppConfiguration>();
// Answer: Singleton (one instance for the app lifetime)
```

---

## Key Takeaways

- **Creational patterns** control object creation: Singleton (one instance), Factory (decide type at runtime), Builder (complex construction step by step).
- **Structural patterns** compose objects: Decorator (add behaviour without modifying), Adapter (convert incompatible interfaces).
- **Behavioral patterns** define communication: Strategy (swap algorithms), Observer (broadcast events), Command (encapsulate requests), Pipeline (chain handlers).
- In .NET, many patterns are baked in: ASP.NET Core middleware is Decorator + Pipeline; events are Observer; DI container is Factory + Singleton.
- Never implement manual Singleton — use `AddSingleton<T>()` in the DI container.
- Decorator is one of the most useful patterns for cross-cutting concerns: wrap `IRepository` with a logging or caching decorator transparently.
- MediatR brings Command and Mediator patterns to .NET: controllers send commands/queries through MediatR without knowing which handler handles them.
- Always ask "would I actually use two strategies?" before adding a Strategy pattern. If the answer is not for a long time, a simple switch statement is fine.
