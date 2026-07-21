# SOLID Principles

## What is SOLID?

Imagine a team of surgeons, nurses, and anaesthesiologists. Each one has a specific role and a specific set of tools. The surgeon does not also manage billing. The billing department does not also administer anaesthesia. Each person does one thing well, and the hospital works because these well-defined responsibilities fit together cleanly.

SOLID is a set of five design principles that guide how you structure classes and their relationships. Code that follows SOLID is easier to understand, easier to change, and easier to test.

SOLID is an acronym:
- **S** — Single Responsibility Principle
- **O** — Open/Closed Principle
- **L** — Liskov Substitution Principle
- **I** — Interface Segregation Principle
- **D** — Dependency Inversion Principle

---

## S — Single Responsibility Principle

**A class should have only one reason to change.**

### The Analogy

A Swiss Army knife is a bad design for a professional kitchen. The chef wants a proper chef's knife, a proper peeler, and a proper can opener — each designed for its purpose, maintained independently, and replaceable without affecting the others.

A class that handles user registration, sends emails, AND writes to a log file is a Swiss Army knife. When the email provider changes, you have to modify the registration class. When the log format changes, you have to modify the same class. Every change is a risk.

### Bad Example

```csharp
// BAD: this class has at least four reasons to change:
// 1. User business logic changes
// 2. Email provider changes (e.g., SendGrid → Mailchimp)
// 3. Log format changes
// 4. Password hashing algorithm changes
public class UserService
{
    public void RegisterUser(string email, string password)
    {
        // Responsibility 1: business validation
        if (string.IsNullOrWhiteSpace(email) || !email.Contains('@'))
            throw new ArgumentException("Invalid email");

        // Responsibility 2: password hashing (should be its own class)
        var hashedPassword = Convert.ToBase64String(
            System.Security.Cryptography.SHA256.HashData(
                System.Text.Encoding.UTF8.GetBytes(password)
            )
        );

        // Responsibility 3: database access (should be a repository)
        var connection = new Microsoft.Data.Sqlite.SqliteConnection("Data Source=app.db");
        connection.Open();
        var cmd = connection.CreateCommand();
        cmd.CommandText = $"INSERT INTO Users (Email, Password) VALUES ('{email}', '{hashedPassword}')";
        cmd.ExecuteNonQuery();

        // Responsibility 4: sending email (should be an email service)
        var smtpClient = new System.Net.Mail.SmtpClient("smtp.example.com");
        smtpClient.Send("noreply@app.com", email, "Welcome!", "Thanks for signing up!");

        // Responsibility 5: logging (should be ILogger)
        File.AppendAllText("app.log", $"{DateTime.UtcNow}: User {email} registered\n");
    }
}
```

### Good Example

```csharp
// GOOD: each class has one responsibility

// Responsible for hashing passwords only
public interface IPasswordHasher
{
    string Hash(string plaintext);
    bool Verify(string plaintext, string hash);
}

public class Sha256PasswordHasher : IPasswordHasher
{
    public string Hash(string plaintext) =>
        Convert.ToBase64String(
            System.Security.Cryptography.SHA256.HashData(
                System.Text.Encoding.UTF8.GetBytes(plaintext)
            )
        );

    public bool Verify(string plaintext, string hash) =>
        Hash(plaintext) == hash;
}

// Responsible for sending emails only
public interface IEmailService
{
    Task SendWelcomeEmailAsync(string toEmail);
}

public class SmtpEmailService : IEmailService
{
    public async Task SendWelcomeEmailAsync(string toEmail)
    {
        // Email sending logic — isolated here, easy to swap for a mock in tests
        await Task.CompletedTask;  // simplified
        Console.WriteLine($"[Email] Welcome email sent to {toEmail}");
    }
}

// Responsible for user persistence only
public interface IUserRepository
{
    Task<bool> ExistsAsync(string email);
    Task SaveAsync(string email, string hashedPassword);
}

// Responsible for user registration orchestration only
public class UserRegistrationService
{
    private readonly IUserRepository  _userRepository;
    private readonly IPasswordHasher  _passwordHasher;
    private readonly IEmailService    _emailService;
    private readonly ILogger<UserRegistrationService> _logger;

    public UserRegistrationService(
        IUserRepository  userRepository,
        IPasswordHasher  passwordHasher,
        IEmailService    emailService,
        ILogger<UserRegistrationService> logger)
    {
        _userRepository = userRepository;
        _passwordHasher = passwordHasher;
        _emailService   = emailService;
        _logger         = logger;
    }

    // ONE reason to change: the registration process itself
    public async Task RegisterAsync(string email, string password)
    {
        if (string.IsNullOrWhiteSpace(email) || !email.Contains('@'))
            throw new ArgumentException("Invalid email");

        if (await _userRepository.ExistsAsync(email))
            throw new InvalidOperationException("Email already registered");

        var hashedPassword = _passwordHasher.Hash(password);
        await _userRepository.SaveAsync(email, hashedPassword);
        await _emailService.SendWelcomeEmailAsync(email);

        _logger.LogInformation("User {Email} registered", email);
    }
}
```

Now when the email provider changes, only `SmtpEmailService` changes. When the password algorithm changes, only `Sha256PasswordHasher` changes. `UserRegistrationService` stays untouched.

---

## O — Open/Closed Principle

**A class should be open for extension but closed for modification.**

### The Analogy

A power strip has a fixed design but open slots. You plug in new devices (extension) without rewiring the strip (modification). If you had to cut the strip open and solder every new device in, it would be fragile and dangerous.

In code, this means: when you need new behaviour, add new classes rather than modifying existing ones. Existing code is "closed" — it works and is tested. New code is "open" — you extend without risk.

### Bad Example

```csharp
// BAD: every new discount type requires modifying this class
// Risk: you could accidentally break existing discount logic
public class OrderCalculator
{
    public decimal CalculateDiscount(Order order, string discountType)
    {
        if (discountType == "percentage")
            return order.Total * 0.1m;       // 10% off
        else if (discountType == "fixed")
            return 5.00m;                     // £5 off
        else if (discountType == "bogo")      // Added later — modifies existing class
            return order.Total / 2;           // buy one get one half price
        // Every new discount type means touching this if-else chain...
        return 0;
    }
}
```

### Good Example — Strategy Pattern

```csharp
// GOOD: each discount is its own class; adding a new discount never touches existing code

// The abstraction — all discount strategies implement this
public interface IDiscountStrategy
{
    decimal CalculateDiscount(Order order);
    string  Name { get; }
}

// Strategy 1 — closed for modification once deployed and tested
public class PercentageDiscount : IDiscountStrategy
{
    private readonly decimal _percent;
    public string Name => $"{_percent * 100}% Discount";

    public PercentageDiscount(decimal percent) { _percent = percent; }

    public decimal CalculateDiscount(Order order) => order.Total * _percent;
}

// Strategy 2 — independent, can be changed without touching PercentageDiscount
public class FixedDiscount : IDiscountStrategy
{
    private readonly decimal _amount;
    public string Name => $"£{_amount} Off";

    public FixedDiscount(decimal amount) { _amount = amount; }

    public decimal CalculateDiscount(Order order) => Math.Min(_amount, order.Total);
}

// Strategy 3 — ADDED later without touching the two above
public class BogoDiscount : IDiscountStrategy
{
    public string Name => "Buy One Get One Half Price";
    public decimal CalculateDiscount(Order order) => order.Total * 0.25m;
}

// The calculator is closed — it never changes regardless of how many strategies are added
public class OrderCalculator
{
    private readonly IDiscountStrategy _strategy;

    public OrderCalculator(IDiscountStrategy strategy) { _strategy = strategy; }

    public decimal CalculateFinalPrice(Order order)
    {
        var discount = _strategy.CalculateDiscount(order);
        return order.Total - discount;
    }
}

// Usage
public record Order(decimal Total);

var order      = new Order(100m);
var calculator = new OrderCalculator(new PercentageDiscount(0.1m));
Console.WriteLine($"Final: {calculator.CalculateFinalPrice(order)}");  // £90

// Adding a new discount: no existing code touched
var bogoCalc = new OrderCalculator(new BogoDiscount());
Console.WriteLine($"Bogo final: {bogoCalc.CalculateFinalPrice(order)}");  // £75
```

---

## L — Liskov Substitution Principle

**Objects of a subclass should be substitutable for objects of the base class without breaking the program.**

### The Analogy

A hire car company promises you a car. If they give you a bicycle, it "technically has wheels" but it cannot go on the motorway, carry luggage, or park in the car park. Substituting a bicycle for a car breaks your expectations.

If you have code that works with a `Bird` and you substitute a `Penguin`, the `Fly()` method should not throw an exception just because penguins cannot fly. Either redesign the hierarchy or exclude `Fly()` from what `Penguin` promises.

### Bad Example

```csharp
// BAD: LSP violation — Square breaks the contract of Rectangle

public class Rectangle
{
    public virtual int Width  { get; set; }
    public virtual int Height { get; set; }

    public int Area() => Width * Height;
}

public class Square : Rectangle
{
    // Square overrides setters to enforce equal sides
    // But this BREAKS callers that set Width and Height independently
    public override int Width
    {
        set { base.Width = value; base.Height = value; }  // changes Height too!
    }
    public override int Height
    {
        set { base.Height = value; base.Width = value; }  // changes Width too!
    }
}

// Caller assumes Rectangle contract: setting Width doesn't change Height
static void ResizeWidth(Rectangle rect, int newWidth)
{
    rect.Width = newWidth;
    // SURPRISE: if rect is actually a Square, Height changed too
    Console.WriteLine($"Expected height to stay, got: {rect.Height}");  // wrong for Square
}

var rect   = new Rectangle { Width = 10, Height = 5 };
var square = new Square    { Width = 10 };

ResizeWidth(rect, 20);    // Works correctly: width=20, height=5
ResizeWidth(square, 20);  // BROKEN: width=20, height=20 (not what caller expected)
```

### Good Example

```csharp
// GOOD: don't inherit Square from Rectangle; use a shared abstraction

public abstract class Shape
{
    public abstract int Area();
}

public class Rectangle : Shape
{
    public int Width  { get; init; }
    public int Height { get; init; }
    public override int Area() => Width * Height;
}

public class Square : Shape
{
    public int Side { get; init; }
    public override int Area() => Side * Side;
}

// Now any caller that works with Shape can substitute either freely
static void PrintArea(Shape shape)
{
    Console.WriteLine($"Area: {shape.Area()}");
}

PrintArea(new Rectangle { Width = 10, Height = 5 });  // Area: 50
PrintArea(new Square    { Side = 7 });                 // Area: 49
```

### Common LSP Violations in .NET

```csharp
// Warning sign: throwing NotImplementedException from an inherited method
public class ReadOnlyList<T> : List<T>
{
    public override void Add(T item)
    {
        throw new NotSupportedException("This list is read-only");
        // Violates LSP: callers of List<T> expect Add() to work
    }
}

// Better: implement IReadOnlyList<T> instead of inheriting List<T>
// Or use ReadOnlyCollection<T> from the BCL
```

---

## I — Interface Segregation Principle

**Clients should not be forced to depend on methods they do not use.**

### The Analogy

Imagine a job posting that requires the candidate to be a surgeon, taxi driver, chef, and electrician simultaneously. A taxi driver should not need a medical licence. Forcing unrelated requirements on someone creates complexity and waste.

A fat interface forces classes to implement methods they do not need, often resulting in empty or exception-throwing implementations — a sign that the interface is doing too much.

### Bad Example

```csharp
// BAD: one giant interface — not all workers do all these things
public interface IWorker
{
    void Work();
    void Eat();
    void Sleep();
    void ManageSubordinates();  // only managers do this
    void WriteCode();           // only developers do this
    void PresentToBoard();      // only executives do this
}

public class Developer : IWorker
{
    public void Work()          => Console.WriteLine("Writing code");
    public void Eat()           => Console.WriteLine("Eating lunch");
    public void Sleep()         => Console.WriteLine("Sleeping");
    public void WriteCode()     => Console.WriteLine("Writing C#");
    public void ManageSubordinates() => throw new NotImplementedException();  // violation!
    public void PresentToBoard()     => throw new NotImplementedException();  // violation!
}
```

### Good Example

```csharp
// GOOD: small, focused interfaces — each class implements only what it needs

public interface IWorkable
{
    void Work();
}

public interface IEatable
{
    void Eat();
}

public interface ISleepable
{
    void Sleep();
}

public interface IManageable
{
    void ManageSubordinates();
}

public interface ICoder
{
    void WriteCode();
}

// Developer only implements what it needs
public class Developer : IWorkable, IEatable, ISleepable, ICoder
{
    public void Work()      => Console.WriteLine("Writing code");
    public void Eat()       => Console.WriteLine("Eating");
    public void Sleep()     => Console.WriteLine("Sleeping");
    public void WriteCode() => Console.WriteLine("Writing C# 14");
}

// Manager gets management capabilities
public class Manager : IWorkable, IEatable, ISleepable, IManageable
{
    public void Work()               => Console.WriteLine("Managing projects");
    public void Eat()                => Console.WriteLine("Eating");
    public void Sleep()              => Console.WriteLine("Sleeping");
    public void ManageSubordinates() => Console.WriteLine("Running 1-on-1s");
}

// Caller depends only on the interface it needs
public class Payroll
{
    // Payroll only needs to know that people work — nothing else
    public void ProcessPayment(IWorkable worker)
    {
        worker.Work();  // pay them for their work
    }
}
```

### Real-World .NET Example

```csharp
// GOOD: ASP.NET Core splits large concerns into focused interfaces
// Instead of one IController interface with everything, you have:
// IActionFilter, IAuthorizationFilter, IResultFilter, IExceptionFilter

// In your own code, apply ISP to repository interfaces:
// BAD: one huge repository
public interface IBigRepository<T>
{
    Task<T?> GetByIdAsync(int id);
    Task<IList<T>> GetAllAsync();
    Task AddAsync(T entity);
    void Update(T entity);
    void Delete(T entity);
    Task<IList<T>> SearchAsync(string query);
    Task<int> CountAsync();
    Task<IList<T>> GetPageAsync(int page, int size);
    Task BulkInsertAsync(IEnumerable<T> entities);
    Task<bool> ExistsAsync(int id);
}

// GOOD: split by concern — classes depend only on what they need
public interface IReadRepository<T>
{
    Task<T?> GetByIdAsync(int id);
    Task<IList<T>> GetAllAsync();
    Task<bool> ExistsAsync(int id);
}

public interface IWriteRepository<T>
{
    Task AddAsync(T entity);
    void Update(T entity);
    void Delete(T entity);
}

public interface ISearchRepository<T>
{
    Task<IList<T>> SearchAsync(string query);
    Task<IList<T>> GetPageAsync(int page, int size);
    Task<int> CountAsync();
}
```

---

## D — Dependency Inversion Principle

**High-level modules should not depend on low-level modules. Both should depend on abstractions.**

### The Analogy

Your laptop uses a USB port. It does not care whether you plug in a mouse, keyboard, USB drive, or charging cable. The USB standard is the abstraction. Your laptop (high-level) and your devices (low-level) both depend on that standard. If you needed to hard-solder every device directly into the motherboard, changing your mouse would require a new laptop.

In code, your `OrderService` (high-level) should not depend directly on `SqlServerDatabase` (low-level). Both should depend on `IOrderRepository` (abstraction). If you switch from SQL Server to PostgreSQL, only the implementation changes — the service never knows.

### Bad Example

```csharp
// BAD: OrderService directly creates SqlServerOrderRepository
// It is coupled to the SQL Server implementation
public class OrderService
{
    // Hard dependency on a concrete class — cannot be tested without a database
    private readonly SqlServerOrderRepository _repository = new SqlServerOrderRepository();

    public async Task PlaceOrderAsync(Order order)
    {
        await _repository.SaveAsync(order);
    }
}

public class SqlServerOrderRepository
{
    public async Task SaveAsync(Order order)
    {
        // SQL Server specific code
        await Task.CompletedTask;
    }
}
```

### Good Example

```csharp
// GOOD: depend on the abstraction, not the implementation

// The abstraction — lives in the Application or Domain layer
public interface IOrderRepository
{
    Task SaveAsync(Order order);
    Task<Order?> GetByIdAsync(int id);
}

// The concrete SQL Server implementation — lives in the Infrastructure layer
public class SqlServerOrderRepository : IOrderRepository
{
    public async Task SaveAsync(Order order) { /* SQL Server specific */ await Task.CompletedTask; }
    public async Task<Order?> GetByIdAsync(int id) { /* SQL Server specific */ return null; }
}

// Swap out without touching OrderService — same interface, different implementation
public class PostgreSqlOrderRepository : IOrderRepository
{
    public async Task SaveAsync(Order order) { /* PostgreSQL specific */ await Task.CompletedTask; }
    public async Task<Order?> GetByIdAsync(int id) { /* PostgreSQL specific */ return null; }
}

// In-memory for tests — no database at all
public class InMemoryOrderRepository : IOrderRepository
{
    private readonly List<Order> _orders = new();
    public Task SaveAsync(Order order) { _orders.Add(order); return Task.CompletedTask; }
    public Task<Order?> GetByIdAsync(int id) => Task.FromResult(_orders.FirstOrDefault(o => o.Id == id));
}

// OrderService depends ONLY on the interface — never on a specific database
public class OrderService
{
    private readonly IOrderRepository _repository;

    // Constructor injection: DI container provides the concrete implementation
    public OrderService(IOrderRepository repository)
    {
        _repository = repository;
    }

    public async Task PlaceOrderAsync(Order order)
    {
        await _repository.SaveAsync(order);
    }
}

// In Program.cs — DI wires the abstraction to the implementation
// Change this ONE line to switch databases
builder.Services.AddScoped<IOrderRepository, SqlServerOrderRepository>();
// Or for tests:
builder.Services.AddScoped<IOrderRepository, InMemoryOrderRepository>();
```

```csharp
// Supporting type for the examples above
public record Order(int Id, decimal Total);
```

---

## Common Mistakes and How to Fix Them

### Mistake 1: Confusing SRP with "one method per class"

```csharp
// Not a SRP violation: multiple methods are fine if they serve the same responsibility
public class EmailValidator
{
    public bool IsValidFormat(string email)  => email.Contains('@');
    public bool IsDisposable(string email)   => email.EndsWith("@temp.com");
    public bool IsCorporate(string email)    => !IsDisposable(email) && IsValidFormat(email);
    // All three methods are about email validation — one responsibility
}
```

### Mistake 2: Over-applying ISP (creating too many tiny interfaces)

```csharp
// Over-engineered — three one-method interfaces is overkill for a simple CRUD repo
public interface ICanAdd<T>    { Task AddAsync(T entity); }
public interface ICanDelete<T> { void Delete(T entity); }
public interface ICanGet<T>    { Task<T?> GetByIdAsync(int id); }

// Pragmatic: split when callers genuinely use different subsets
// A reporting service that never writes only needs IReadRepository
// A write-heavy service can use the full IRepository
```

### Mistake 3: Applying OCP too early

```csharp
// Over-engineered for a requirement that only has one implementation
// Do not add Strategy pattern until you actually have two strategies
public interface IGreetingStrategy { string Greet(string name); }
public class FormalGreeting : IGreetingStrategy { ... }
// Added complexity with no current benefit

// Simpler and fine until you need a second greeting style
public string Greet(string name) => $"Hello, {name}!";
```

---

## Exercises

---

**Exercise 1 — Spot the SRP violation**
The following class violates SRP. List all its responsibilities and refactor.

```csharp
public class ReportGenerator
{
    public string GenerateSalesReport(List<Sale> sales)
    {
        var total = sales.Sum(s => s.Amount);
        var report = $"Total Sales: {total}";
        File.WriteAllText("report.txt", report);     // file writing
        Console.WriteLine("Report generated");        // console output
        return report;
    }
}
```

```csharp
// Solution — three responsibilities: data calculation, file writing, logging
public interface IReportWriter { void Write(string content, string destination); }
public class FileReportWriter : IReportWriter
{
    public void Write(string content, string destination) => File.WriteAllText(destination, content);
}

public class SalesReportGenerator
{
    private readonly IReportWriter _writer;
    private readonly ILogger<SalesReportGenerator> _logger;

    public SalesReportGenerator(IReportWriter writer, ILogger<SalesReportGenerator> logger)
    { _writer = writer; _logger = logger; }

    public string GenerateSalesReport(List<Sale> sales)
    {
        var total  = sales.Sum(s => s.Amount);
        var report = $"Total Sales: {total}";
        _writer.Write(report, "report.txt");
        _logger.LogInformation("Report generated");
        return report;
    }
}
public record Sale(decimal Amount);
```

---

**Exercise 2 — Add a new notification type (OCP)**
You have an `INotificationSender` interface with `Email` and `Sms` implementations. Add a `PushNotification` sender without modifying any existing classes.

```csharp
// Setup
public interface INotificationSender { Task SendAsync(string message, string recipient); }
public class EmailSender : INotificationSender
{
    public Task SendAsync(string m, string r) { Console.WriteLine($"Email to {r}: {m}"); return Task.CompletedTask; }
}
public class SmsSender : INotificationSender
{
    public Task SendAsync(string m, string r) { Console.WriteLine($"SMS to {r}: {m}"); return Task.CompletedTask; }
}

// Solution — add without touching Email or Sms
public class PushNotificationSender : INotificationSender
{
    public Task SendAsync(string m, string r) { Console.WriteLine($"Push to {r}: {m}"); return Task.CompletedTask; }
}
```

---

**Exercise 3 — Fix the LSP violation**
The `ReadOnlyRepository` below throws `NotSupportedException`. Fix the design.

```csharp
// Problem
public class ReadOnlyRepository<T> : Repository<T>
{
    public override void Delete(T entity) => throw new NotSupportedException();
    public override void Update(T entity) => throw new NotSupportedException();
}

// Solution: use separate interfaces
public interface IReadRepository<T>  { Task<T?> GetByIdAsync(int id); Task<IList<T>> GetAllAsync(); }
public interface IWriteRepository<T> { Task AddAsync(T entity); void Update(T entity); void Delete(T entity); }
public interface IRepository<T> : IReadRepository<T>, IWriteRepository<T> { }

public class ReadOnlyRepo<T> : IReadRepository<T>
{
    // Only implements read operations — no NotSupportedException needed
    public Task<T?>       GetByIdAsync(int id)   => Task.FromResult<T?>(default);
    public Task<IList<T>> GetAllAsync()           => Task.FromResult<IList<T>>(new List<T>());
}
```

---

**Exercise 4 — ISP: split a fat interface**
Split this interface so each implementation only implements what it needs.

```csharp
// Problem
public interface IDataStore
{
    void Save(string key, string value);
    string Load(string key);
    void Delete(string key);
    IEnumerable<string> ListKeys();
    void Clear();
    bool ContainsKey(string key);
}

// Solution
public interface IReadableStore  { string Load(string key); bool ContainsKey(string key); IEnumerable<string> ListKeys(); }
public interface IWritableStore  { void Save(string key, string value); void Delete(string key); void Clear(); }
public interface IDataStore : IReadableStore, IWritableStore { }

// A cache that only reads can depend on IReadableStore
// A config writer only needs IWritableStore
```

---

**Exercise 5 — DI wiring**
Register a `SqliteOrderRepository` (implementing `IOrderRepository`) in an ASP.NET Core app. Show how to swap it for `InMemoryOrderRepository` in the test environment.

```csharp
// Solution — Program.cs
var environment = builder.Environment.EnvironmentName;

if (environment == "Testing")
    builder.Services.AddScoped<IOrderRepository, InMemoryOrderRepository>();
else
    builder.Services.AddScoped<IOrderRepository, SqliteOrderRepository>();
```

---

**Exercise 6 — All five principles together**
Design a `NotificationService` that: sends emails OR SMS based on user preference (O — strategy), uses an interface for each sender (D — abstraction), has a read-only notification log interface (I — segregation), and validates messages in a separate class (S — single responsibility).

```csharp
// Solution skeleton
public interface INotificationChannel { Task SendAsync(Notification notification); }
public interface INotificationLog     { Task<IReadOnlyList<Notification>> GetSentAsync(); }
public interface IMessageValidator    { void Validate(string message); }

public class EmailChannel      : INotificationChannel { /* ... */ }
public class SmsChannel        : INotificationChannel { /* ... */ }
public class DbNotificationLog : INotificationLog     { /* ... */ }
public class MessageValidator  : IMessageValidator    { /* ... */ }

public class NotificationService
{
    private readonly INotificationChannel _channel;
    private readonly IMessageValidator    _validator;

    public NotificationService(INotificationChannel channel, IMessageValidator validator)
    { _channel = channel; _validator = validator; }

    public async Task SendAsync(Notification notification)
    {
        _validator.Validate(notification.Message);
        await _channel.SendAsync(notification);
    }
}

public record Notification(string Recipient, string Message);
```

---

**Exercise 7 — Identify violations**
For each snippet, name the principle violated and explain why.

```csharp
// Snippet A
public class UserManager
{
    public void SaveToDb(User user) { /* db code */ }
    public void SendActivationEmail(User user) { /* email code */ }
    public void LogUserAction(string action) { /* log code */ }
}
// Violation: SRP — three distinct reasons to change

// Snippet B
public abstract class Animal { public abstract void Fly(); }
public class Dog : Animal    { public override void Fly() => throw new NotImplementedException(); }
// Violation: LSP — Dog cannot honour the Fly() contract

// Snippet C
public interface IPrinter { void Print(); void Scan(); void Fax(); void Staple(); }
public class BasicPrinter : IPrinter
{
    public void Print()   => Console.WriteLine("Printing");
    public void Scan()    => throw new NotImplementedException();
    public void Fax()     => throw new NotImplementedException();
    public void Staple()  => throw new NotImplementedException();
}
// Violation: ISP — BasicPrinter is forced to implement Scan, Fax, Staple

// Snippet D
public class ReportService
{
    private readonly SqlReportRepository _repo = new SqlReportRepository(); // direct instantiation
}
// Violation: DIP — depends on concrete class, not interface
```

---

**Exercise 8 — Refactor a God class**
Identify all violations in this class and produce a refactored version.

```csharp
// The "God class" — does everything
public class ECommerceSystem
{
    public void AddProduct(string name, decimal price) { /* adds to DB */ }
    public void ProcessPayment(decimal amount, string cardNumber) { /* calls payment API */ }
    public void SendOrderConfirmation(string email) { /* sends email */ }
    public void GenerateInvoice(int orderId) { /* creates PDF */ }
    public void UpdateInventory(int productId, int quantity) { /* updates stock */ }
    public void LogTransaction(string details) { /* writes log */ }
}
```

```csharp
// Solution: identify six responsibilities, create six classes/interfaces
public interface IProductRepository  { Task AddAsync(string name, decimal price); }
public interface IPaymentGateway     { Task<bool> ChargeAsync(decimal amount, string token); }
public interface IOrderEmailService  { Task SendConfirmationAsync(string email, int orderId); }
public interface IInvoiceGenerator   { Task<byte[]> GenerateAsync(int orderId); }
public interface IInventoryService   { Task AdjustStockAsync(int productId, int delta); }
// Logging via ILogger<T> — already in .NET, no new interface needed

// Orchestrator follows SRP — coordinates but does none of the above work itself
public class OrderFulfillmentService
{
    private readonly IPaymentGateway    _payment;
    private readonly IOrderEmailService _email;
    private readonly IInventoryService  _inventory;

    public OrderFulfillmentService(
        IPaymentGateway    payment,
        IOrderEmailService email,
        IInventoryService  inventory)
    {
        _payment   = payment;
        _email     = email;
        _inventory = inventory;
    }

    public async Task FulfillAsync(Order order, string paymentToken)
    {
        await _payment.ChargeAsync(order.Total, paymentToken);
        await _inventory.AdjustStockAsync(order.ProductId, -order.Quantity);
        await _email.SendConfirmationAsync(order.CustomerEmail, order.Id);
    }
}

public record Order(int Id, int ProductId, int Quantity, decimal Total, string CustomerEmail);
```

---

**Exercise 9 — Liskov with collections**
Explain why `Stack<T>` in .NET inherits from nothing and implements only `IEnumerable<T>`, rather than inheriting from `List<T>`. Connect this to LSP.

**Solution**: A `Stack<T>` only allows push and pop (LIFO access). If it inherited `List<T>`, callers could call `Insert(0, item)` — which would bypass the stack constraint. LSP would be violated because the subtype (Stack) cannot honour all of the supertype's (List) contracts without breaking stack semantics. The BCL designers chose composition over inheritance to avoid this violation.

---

**Exercise 10 — Interface segregation in repositories**
You have a read-heavy reporting service and a write-heavy order service. Show how ISP reduces their coupling by using separate read and write repository interfaces.

```csharp
// Solution
public interface IOrderReadRepository
{
    Task<Order?> GetByIdAsync(int id);
    Task<IList<Order>> GetByCustomerAsync(int customerId);
    Task<decimal> GetTotalRevenueAsync(DateRange range);
}

public interface IOrderWriteRepository
{
    Task AddAsync(Order order);
    Task UpdateStatusAsync(int orderId, OrderStatus status);
}

// ReportingService depends only on reads — no risk of accidental writes
public class OrderReportingService
{
    private readonly IOrderReadRepository _orders;
    public OrderReportingService(IOrderReadRepository orders) { _orders = orders; }
    // ...
}

// OrderProcessingService needs writes — does not even know about reporting methods
public class OrderProcessingService
{
    private readonly IOrderWriteRepository _orders;
    public OrderProcessingService(IOrderWriteRepository orders) { _orders = orders; }
    // ...
}

public record DateRange(DateTime From, DateTime To);
public enum OrderStatus { Pending, Processing, Shipped, Delivered }
```

---

## Key Takeaways

- **S — Single Responsibility**: one reason to change per class. Split classes when you find multiple concerns (database, email, logging, validation) in one place.
- **O — Open/Closed**: use the Strategy pattern to add new behaviours via new classes, not by modifying existing ones. Existing tested code stays untouched.
- **L — Liskov Substitution**: a subclass must honour all the contracts of its base class. Never throw `NotImplementedException` from an inherited method — redesign the hierarchy.
- **I — Interface Segregation**: create small, focused interfaces. Callers should depend only on the methods they actually use. Do not create one massive interface.
- **D — Dependency Inversion**: inject dependencies via constructor, depending on interfaces (abstractions) not concrete classes. The DI container in ASP.NET Core makes this the natural default.
- SOLID principles are guidelines, not laws. Small applications can bend them. Apply them where they reduce real pain, not as ceremonial overhead.
- The biggest practical payoff from SOLID is testability: when your code follows these principles, writing unit tests becomes natural because dependencies are injectable interfaces.
