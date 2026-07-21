# 05 — Dependency Injection

## What You Will Learn
- What dependency injection is and the problem it solves
- The difference between tight and loose coupling
- How to define and register services
- The three service lifetimes: Transient, Scoped, and Singleton
- How to use DI in a console application (without ASP.NET)
- What the service locator anti-pattern is and why to avoid it
- Constructor injection as the correct pattern

---

## The Problem Without DI: Tight Coupling

Before looking at the solution, you need to feel the pain of the problem.

```csharp
// BAD — tightly coupled code

public class OrderService
{
    // OrderService CREATES its own dependencies
    // It is tightly coupled to SqlOrderRepository — you cannot swap it out
    private readonly SqlOrderRepository _repo = new SqlOrderRepository();
    private readonly EmailService _email = new EmailService("smtp.gmail.com", 587);

    public void PlaceOrder(Order order)
    {
        _repo.Save(order);
        _email.Send(order.CustomerEmail, "Your order is confirmed!");
    }
}
```

Problems with this:
1. **Testing** is impossible — you cannot test `OrderService` without a real database and real email server
2. **Swapping implementations** is hard — to use a different repository, you must edit `OrderService` source code
3. **Reuse** is limited — every class creates its own copies, wasting resources
4. **Configuration** is scattered — connection strings and email settings are buried inside constructors

---

## The Real-World Analogy: The Restaurant Staff

Imagine a restaurant.

**Without DI:** The head chef personally buys groceries, washes dishes, and fixes the plumbing. When the dishwasher needs replacing, the chef has to personally hire a new one and know their entire work history.

**With DI:** The head chef is given their ingredients, plates, and dishwasher by the restaurant manager (the DI container). The chef just cooks. If the restaurant upgrades from plastic plates to ceramic ones, the chef does not change anything — they just receive the new plates.

The **DI container** (also called IoC container) is the manager who assembles the staff and hands them to whoever needs them.

---

## The Three Principles

1. **Depend on abstractions (interfaces), not implementations** — your code depends on `IEmailService`, not `SmtpEmailService`
2. **Do not create your own dependencies** — receive them via the constructor
3. **Let the container manage lifetimes** — you do not `new` your services; you ask for them

---

## Step 1: Define Abstractions (Interfaces)

```csharp
// The contracts — what services CAN DO, not HOW they do it

public interface IOrderRepository
{
    void Save(Order order);
    Order? GetById(int id);
    List<Order> GetAll();
}

public interface IEmailService
{
    void Send(string to, string subject, string body);
}

public interface ILogger
{
    void Log(string message);
}
```

---

## Step 2: Implement the Abstractions

```csharp
// Concrete implementation for production

public class SqlOrderRepository : IOrderRepository
{
    // In real code this would use Entity Framework or Dapper
    private static readonly List<Order> _orders = new();

    public void Save(Order order)
    {
        Console.WriteLine($"[SQL] Saving order #{order.Id} to database");
        _orders.Add(order);
    }

    public Order? GetById(int id) =>
        _orders.FirstOrDefault(o => o.Id == id);

    public List<Order> GetAll() => _orders.ToList();
}

// Concrete implementation for production
public class SmtpEmailService : IEmailService
{
    private readonly string _smtpHost;

    public SmtpEmailService(string smtpHost)
    {
        _smtpHost = smtpHost;
    }

    public void Send(string to, string subject, string body)
    {
        Console.WriteLine($"[SMTP:{_smtpHost}] Sending '{subject}' to {to}");
    }
}

// Fake implementation for testing
public class FakeEmailService : IEmailService
{
    public List<(string To, string Subject)> SentEmails { get; } = new();

    public void Send(string to, string subject, string body)
    {
        SentEmails.Add((to, subject));  // just record it, do not actually send
    }
}

public class ConsoleLogger : ILogger
{
    public void Log(string message) =>
        Console.WriteLine($"[LOG {DateTime.Now:HH:mm:ss}] {message}");
}
```

---

## Step 3: Constructor Injection

The service receives its dependencies via the constructor. It does not know or care what specific implementations are provided.

```csharp
public record Order(int Id, string CustomerEmail, decimal Total);

public class OrderService
{
    // Dependencies declared as fields
    private readonly IOrderRepository _repo;
    private readonly IEmailService    _email;
    private readonly ILogger          _logger;

    // Constructor injection — the container will call this constructor
    // and supply the registered implementations
    public OrderService(
        IOrderRepository repo,
        IEmailService    email,
        ILogger          logger)
    {
        _repo   = repo;
        _email  = email;
        _logger = logger;
    }

    public void PlaceOrder(Order order)
    {
        _logger.Log($"Placing order #{order.Id} for {order.CustomerEmail}");

        _repo.Save(order);

        _email.Send(
            to:      order.CustomerEmail,
            subject: "Order Confirmed",
            body:    $"Your order #{order.Id} for ${order.Total} has been confirmed."
        );

        _logger.Log($"Order #{order.Id} placed successfully.");
    }

    public List<Order> GetAllOrders() => _repo.GetAll();
}
```

---

## The DI Container: IServiceCollection and IServiceProvider

The `IServiceCollection` is where you register services. The `IServiceProvider` is where you resolve them.

```bash
dotnet new console -n DI_Demo
cd DI_Demo
dotnet add package Microsoft.Extensions.DependencyInjection
```

```csharp
// Program.cs
using Microsoft.Extensions.DependencyInjection;

// Step 1: Build the service registry
var services = new ServiceCollection();

// Register each interface -> implementation mapping
services.AddTransient<ILogger,          ConsoleLogger>();
services.AddTransient<IOrderRepository, SqlOrderRepository>();
services.AddSingleton<IEmailService>(   new SmtpEmailService("smtp.gmail.com"));
services.AddTransient<OrderService>();   // no interface needed if concrete

// Step 2: Build the container (IServiceProvider)
ServiceProvider container = services.BuildServiceProvider();

// Step 3: Resolve the service — the container builds the entire dependency graph
OrderService orderService = container.GetRequiredService<OrderService>();

// Use it
var order1 = new Order(1, "alice@example.com", 299.99m);
var order2 = new Order(2, "bob@example.com",   149.50m);

orderService.PlaceOrder(order1);
orderService.PlaceOrder(order2);

Console.WriteLine($"\nAll orders: {orderService.GetAllOrders().Count}");
```

**What do you think happens when you call `GetRequiredService<OrderService>()`?**

The container:
1. Looks at `OrderService`'s constructor
2. Sees it needs `IOrderRepository`, `IEmailService`, and `ILogger`
3. Resolves each of those (creating them if needed)
4. Constructs `OrderService` with all dependencies injected

**Expected output:**
```
[LOG 14:23:45] Placing order #1 for alice@example.com
[SQL] Saving order #1 to database
[SMTP:smtp.gmail.com] Sending 'Order Confirmed' to alice@example.com
[LOG 14:23:45] Order #1 placed successfully.
[LOG 14:23:45] Placing order #2 for bob@example.com
[SQL] Saving order #2 to database
[SMTP:smtp.gmail.com] Sending 'Order Confirmed' to bob@example.com
[LOG 14:23:45] Order #2 placed successfully.

All orders: 2
```

---

## Service Lifetimes: The Most Important Concept

This is where many beginners get confused. The lifetime controls **how long an instance lives and whether it is shared**.

### The Restaurant Analogy

| Lifetime | Restaurant Equivalent | When Created | Shared? |
|----------|----------------------|--------------|---------|
| **Transient** | Disposable chopsticks | Every time you ask | Never — each request gets fresh ones |
| **Scoped** | The table you are assigned | Once per customer visit | Shared within one visit, new for next customer |
| **Singleton** | The restaurant building | Once, ever | Shared by everyone, always |

### Transient

```csharp
// Transient: a NEW instance every single time it is requested
services.AddTransient<IEmailService, SmtpEmailService>();

// Demonstration:
services.AddTransient<GuidService>();  // creates a new Guid each time

public class GuidService
{
    // Each instance gets a unique ID — proves a new one is created each time
    public Guid InstanceId { get; } = Guid.NewGuid();
}

// Resolve twice
var g1 = container.GetRequiredService<GuidService>();
var g2 = container.GetRequiredService<GuidService>();
Console.WriteLine(g1.InstanceId == g2.InstanceId);  // False — different instances
```

**Use Transient for:** Stateless, lightweight services. Services that should not retain state between uses.

### Scoped

```csharp
// Scoped: same instance WITHIN a scope, new instance for each new scope
// In ASP.NET Core, a scope = one HTTP request

services.AddScoped<IOrderRepository, SqlOrderRepository>();

// Demonstration with manual scopes:
using var scope1 = container.CreateScope();
var repo1a = scope1.ServiceProvider.GetRequiredService<IOrderRepository>();
var repo1b = scope1.ServiceProvider.GetRequiredService<IOrderRepository>();
Console.WriteLine(ReferenceEquals(repo1a, repo1b));  // True — same instance in scope

using var scope2 = container.CreateScope();
var repo2 = scope2.ServiceProvider.GetRequiredService<IOrderRepository>();
Console.WriteLine(ReferenceEquals(repo1a, repo2));  // False — different scope, different instance
```

**Use Scoped for:** Database contexts (`DbContext`), unit-of-work patterns, anything that should be consistent within a single operation but reset between operations.

### Singleton

```csharp
// Singleton: the SAME instance for the entire lifetime of the application
services.AddSingleton<IEmailService>(new SmtpEmailService("smtp.gmail.com"));

// Or let the container construct it:
services.AddSingleton<CacheService>();

// Demonstration:
var cache1 = container.GetRequiredService<CacheService>();
var cache2 = container.GetRequiredService<CacheService>();
Console.WriteLine(ReferenceEquals(cache1, cache2));  // True — always the exact same object
```

**Use Singleton for:** Configuration readers, in-memory caches, HTTP clients, logger factories — anything expensive to create or that manages shared state.

---

## The Captive Dependency Problem

**Warning:** Never inject a Scoped or Transient service into a Singleton.

```csharp
// DANGER: Singleton holding a Scoped dependency
public class MySingleton
{
    private readonly IScopedService _scoped;  // WRONG!

    // The scoped instance from the FIRST scope is captured forever
    // All subsequent requests share the FIRST scope's instance
    // This breaks the scoped lifetime guarantee
    public MySingleton(IScopedService scoped)
    {
        _scoped = scoped;
    }
}
```

**Rule:** The lifetime of a dependency must be greater than or equal to the lifetime of the consumer.

| Consumer Lifetime | Can Inject |
|------------------|------------|
| Transient | Transient, Scoped, Singleton |
| Scoped | Scoped, Singleton |
| Singleton | **Singleton only** |

---

## The Service Locator Anti-Pattern

Do NOT use the service provider directly to fetch dependencies inside your services.

```csharp
// BAD — Service Locator (anti-pattern)
public class BadOrderService
{
    private readonly IServiceProvider _provider;  // don't do this

    public BadOrderService(IServiceProvider provider)
    {
        _provider = provider;
    }

    public void PlaceOrder(Order order)
    {
        // Manually resolving — hides dependencies, makes testing hard
        var repo  = _provider.GetRequiredService<IOrderRepository>();
        var email = _provider.GetRequiredService<IEmailService>();
        repo.Save(order);
        email.Send(order.CustomerEmail, "Confirmed", "...");
    }
}

// GOOD — Constructor Injection (correct pattern)
public class GoodOrderService
{
    // Dependencies are explicit and declared upfront
    private readonly IOrderRepository _repo;
    private readonly IEmailService    _email;

    public GoodOrderService(IOrderRepository repo, IEmailService email)
    {
        _repo  = repo;
        _email = email;
    }

    public void PlaceOrder(Order order)
    {
        _repo.Save(order);
        _email.Send(order.CustomerEmail, "Confirmed", "...");
    }
}
```

Why the locator is bad: it hides what a class needs, making it impossible to know its dependencies by reading the constructor alone. Testing requires a full container setup instead of just passing mock objects.

---

## DI in a Console Application: Full Example

```bash
dotnet new console -n ConsoleDI
cd ConsoleDI
dotnet add package Microsoft.Extensions.DependencyInjection
dotnet add package Microsoft.Extensions.Hosting   # includes IHostedService, generic host
```

```csharp
// Program.cs — using the Generic Host (recommended for console apps)
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

// The Generic Host sets up DI, logging, configuration, and app lifetime
var host = Host.CreateDefaultBuilder(args)
    .ConfigureServices(services =>
    {
        // Register services
        services.AddSingleton<IEmailService, SmtpEmailService>(provider =>
            new SmtpEmailService("smtp.gmail.com"));

        services.AddTransient<ILogger,          ConsoleLogger>();
        services.AddScoped<IOrderRepository,    SqlOrderRepository>();
        services.AddTransient<OrderService>();

        // Register the main application entry point as a hosted service
        services.AddHostedService<AppRunner>();
    })
    .Build();

await host.RunAsync();
```

```csharp
// AppRunner.cs — the main application logic
using Microsoft.Extensions.Hosting;

public class AppRunner : IHostedService
{
    private readonly OrderService   _orderService;
    private readonly IHostApplicationLifetime _lifetime;

    public AppRunner(OrderService orderService, IHostApplicationLifetime lifetime)
    {
        _orderService = orderService;
        _lifetime     = lifetime;
    }

    public Task StartAsync(CancellationToken cancellationToken)
    {
        RunApp();
        _lifetime.StopApplication();  // signal the host to exit when we are done
        return Task.CompletedTask;
    }

    public Task StopAsync(CancellationToken cancellationToken) => Task.CompletedTask;

    private void RunApp()
    {
        var orders = new[]
        {
            new Order(1, "alice@example.com", 299.99m),
            new Order(2, "bob@example.com",   149.50m),
            new Order(3, "carol@example.com",  79.00m)
        };

        foreach (var order in orders)
        {
            _orderService.PlaceOrder(order);
        }

        Console.WriteLine($"\nTotal orders: {_orderService.GetAllOrders().Count}");
    }
}
```

---

## Exercises

### Exercise 1 — Basic DI Setup

**Task:** Create a simple DI setup with a `IGreetingService` and two implementations.

```csharp
using Microsoft.Extensions.DependencyInjection;

// Define the interface
public interface IGreetingService
{
    string Greet(string name);
}

// Two implementations
public class EnglishGreeter : IGreetingService
{
    public string Greet(string name) => $"Hello, {name}! Welcome.";
}

public class SpanishGreeter : IGreetingService
{
    public string Greet(string name) => $"Hola, {name}! Bienvenido.";
}

// A consumer that uses the greeting service
public class WelcomeScreen
{
    private readonly IGreetingService _greeter;

    public WelcomeScreen(IGreetingService greeter) { _greeter = greeter; }

    public void ShowWelcome(string name) => Console.WriteLine(_greeter.Greet(name));
}

// Register and run
var services = new ServiceCollection();
services.AddTransient<IGreetingService, EnglishGreeter>();  // swap to SpanishGreeter to change behavior
services.AddTransient<WelcomeScreen>();

var container = services.BuildServiceProvider();
var screen    = container.GetRequiredService<WelcomeScreen>();

screen.ShowWelcome("Alice");
screen.ShowWelcome("Bob");
```

**Expected output:**
```
Hello, Alice! Welcome.
Hello, Bob! Welcome.
```

Change `EnglishGreeter` to `SpanishGreeter` in the registration and rerun:
```
Hola, Alice! Bienvenido.
Hola, Bob! Bienvenido.
```

---

### Exercise 2 — Demonstrate Lifetime Differences

**Task:** Create a service that tracks how many times it has been called. Show how lifetime affects behavior.

```csharp
using Microsoft.Extensions.DependencyInjection;

public interface ICallCounter
{
    int Count { get; }
    void Increment();
}

public class CallCounter : ICallCounter
{
    public int Count { get; private set; }
    public void Increment() => Count++;
}

public class ServiceA
{
    private readonly ICallCounter _counter;
    public ServiceA(ICallCounter counter) { _counter = counter; }
    public void DoWork() { _counter.Increment(); Console.WriteLine($"ServiceA counter: {_counter.Count}"); }
}

public class ServiceB
{
    private readonly ICallCounter _counter;
    public ServiceB(ICallCounter counter) { _counter = counter; }
    public void DoWork() { _counter.Increment(); Console.WriteLine($"ServiceB counter: {_counter.Count}"); }
}

// Test TRANSIENT behavior
Console.WriteLine("=== TRANSIENT ===");
var transientServices = new ServiceCollection();
transientServices.AddTransient<ICallCounter, CallCounter>();  // new instance every time
transientServices.AddTransient<ServiceA>();
transientServices.AddTransient<ServiceB>();
var transientContainer = transientServices.BuildServiceProvider();

transientContainer.GetRequiredService<ServiceA>().DoWork();  // counter: 1
transientContainer.GetRequiredService<ServiceB>().DoWork();  // counter: 1 (different instance!)
transientContainer.GetRequiredService<ServiceA>().DoWork();  // counter: 1 (yet another instance!)

// Test SINGLETON behavior
Console.WriteLine("\n=== SINGLETON ===");
var singletonServices = new ServiceCollection();
singletonServices.AddSingleton<ICallCounter, CallCounter>();  // same instance always
singletonServices.AddTransient<ServiceA>();
singletonServices.AddTransient<ServiceB>();
var singletonContainer = singletonServices.BuildServiceProvider();

singletonContainer.GetRequiredService<ServiceA>().DoWork();  // counter: 1
singletonContainer.GetRequiredService<ServiceB>().DoWork();  // counter: 2 (shared!)
singletonContainer.GetRequiredService<ServiceA>().DoWork();  // counter: 3 (still shared!)
```

**Expected output:**
```
=== TRANSIENT ===
ServiceA counter: 1
ServiceB counter: 1
ServiceA counter: 1

=== SINGLETON ===
ServiceA counter: 1
ServiceB counter: 2
ServiceA counter: 3
```

---

### Exercise 3 — Testing with Fake Implementations

**Task:** Show how DI enables unit testing by swapping real services for fakes.

```csharp
using Microsoft.Extensions.DependencyInjection;

// Fake email service for testing (no real emails sent)
public class FakeEmailService : IEmailService
{
    public List<string> SentTo { get; } = new();
    public void Send(string to, string subject, string body)
    {
        SentTo.Add(to);
        Console.WriteLine($"[FAKE EMAIL] Would send to {to}: {subject}");
    }
}

// Fake repository (in-memory)
public class InMemoryOrderRepository : IOrderRepository
{
    private readonly List<Order> _store = new();
    public void Save(Order order) { _store.Add(order); }
    public Order? GetById(int id) => _store.FirstOrDefault(o => o.Id == id);
    public List<Order> GetAll() => _store.ToList();
}

// Set up DI with test doubles
var testServices = new ServiceCollection();
testServices.AddTransient<IEmailService,    FakeEmailService>();
testServices.AddTransient<IOrderRepository, InMemoryOrderRepository>();
testServices.AddTransient<ILogger,          ConsoleLogger>();
testServices.AddTransient<OrderService>();

var testContainer = testServices.BuildServiceProvider();
var orderService  = testContainer.GetRequiredService<OrderService>();
var emailService  = testContainer.GetRequiredService<IEmailService>() as FakeEmailService;

// Place an order
orderService.PlaceOrder(new Order(1, "alice@test.com", 99.99m));

// Verify the email was "sent"
Console.WriteLine($"\nEmails sent: {emailService?.SentTo.Count}");
Console.WriteLine($"Sent to: {emailService?.SentTo.FirstOrDefault()}");
Console.WriteLine($"Orders saved: {orderService.GetAllOrders().Count}");
```

**Expected output:**
```
[LOG 14:23:45] Placing order #1 for alice@test.com
[FAKE EMAIL] Would send to alice@test.com: Order Confirmed
[LOG 14:23:45] Order #1 placed successfully.

Emails sent: 1
Sent to: alice@test.com
Orders saved: 1
```

---

### Exercise 4 — Multiple Registrations and Named Services

**Task:** Register multiple implementations and choose between them at runtime.

```csharp
using Microsoft.Extensions.DependencyInjection;

public interface IPaymentProcessor
{
    string Name { get; }
    bool ProcessPayment(decimal amount);
}

public class StripeProcessor : IPaymentProcessor
{
    public string Name => "Stripe";
    public bool ProcessPayment(decimal amount)
    {
        Console.WriteLine($"[Stripe] Processing ${amount}...");
        return amount <= 10000;  // reject amounts over $10,000 for demo
    }
}

public class PayPalProcessor : IPaymentProcessor
{
    public string Name => "PayPal";
    public bool ProcessPayment(decimal amount)
    {
        Console.WriteLine($"[PayPal] Processing ${amount}...");
        return true;  // always accepts
    }
}

var services = new ServiceCollection();
// Register multiple implementations — GetRequiredService returns the LAST one registered
services.AddTransient<IPaymentProcessor, StripeProcessor>();
services.AddTransient<IPaymentProcessor, PayPalProcessor>();

// To get ALL implementations, use IEnumerable<T>
services.AddTransient<PaymentRouter>();
var container = services.BuildServiceProvider();

public class PaymentRouter
{
    private readonly IEnumerable<IPaymentProcessor> _processors;

    public PaymentRouter(IEnumerable<IPaymentProcessor> processors)
    {
        _processors = processors;
    }

    public bool Route(decimal amount)
    {
        foreach (var processor in _processors)
        {
            Console.Write($"Trying {processor.Name}: ");
            if (processor.ProcessPayment(amount))
            {
                Console.WriteLine("SUCCESS");
                return true;
            }
            Console.WriteLine("FAILED — trying next...");
        }
        return false;
    }
}

var router = container.GetRequiredService<PaymentRouter>();
Console.WriteLine("=== $500 payment ===");
router.Route(500m);

Console.WriteLine("\n=== $15,000 payment ===");
router.Route(15_000m);
```

**Expected output:**
```
=== $500 payment ===
Trying Stripe: [Stripe] Processing $500...
SUCCESS

=== $15,000 payment ===
Trying Stripe: [Stripe] Processing $15000...
FAILED — trying next...
Trying PayPal: [PayPal] Processing $15000...
SUCCESS
```

---

## Key Takeaways

- **Dependency injection** solves tight coupling by providing dependencies to a class instead of having the class create them
- **Constructor injection** is the correct pattern — list all dependencies as constructor parameters
- `IServiceCollection` is where you register services; `IServiceProvider` (the container) resolves them
- **Transient**: new instance every time — use for stateless, lightweight services
- **Scoped**: one instance per scope (one HTTP request in ASP.NET) — use for database contexts
- **Singleton**: one instance for the entire app lifetime — use for caches, HTTP clients, configuration
- **Never inject Scoped or Transient into a Singleton** — this is the captive dependency problem
- **Service locator** (`provider.GetRequiredService<T>()` inside a service) is an anti-pattern — hides dependencies
- DI enables testing by allowing fake/mock implementations to be swapped in without changing production code
- ASP.NET Core has DI built in — you register services in `builder.Services` and inject them via constructors everywhere
