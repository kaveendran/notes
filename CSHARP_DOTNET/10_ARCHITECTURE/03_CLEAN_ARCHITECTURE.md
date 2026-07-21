# Clean Architecture

## The Evolution of Layered Architecture

### Classic 3-Tier Architecture

The simplest approach: split the app into three horizontal layers.

```
UI Layer          (web pages, API controllers)
    ↓ depends on
Business Layer    (services, business logic)
    ↓ depends on
Data Layer        (database, file system)
```

This is better than no structure. The problem: the UI knows about the data layer, the business layer knows about the database, and everything depends on everything below. Changing the database requires changing the business layer, which may require changing the UI. The whole stack shifts.

### Onion Architecture

Onion architecture inverts the dependency. Inner layers know nothing about outer layers.

```
        +-----------+
        |   Domain  |  (no external dependencies)
      +-+-----------+-+
      | Application   |  (depends only on Domain)
    +-+---------------+-+
    |  Infrastructure   |  (depends on Domain + Application)
  +-+-------------------+-+
  |    Presentation       |  (depends on all inner layers)
  +-----------------------+
```

Inner rings define interfaces. Outer rings implement them. The database is a detail — it lives in the outermost ring, not at the core.

### Clean Architecture

Robert C. Martin ("Uncle Bob") formalised this into Clean Architecture. The key rule:

**Source code dependencies must point inward. Inner layers know nothing about outer layers.**

```
Domain          — entities, value objects, domain logic, domain events
Application     — use cases, DTOs, command/query handlers, interfaces
Infrastructure  — EF Core, HTTP clients, file system, external services
Presentation    — API controllers, middleware, program entry point
```

---

## The Dependency Rule

This is the most important rule. Read it until it is obvious.

```
Presentation  →  Application  →  Domain
Infrastructure  →  Application  →  Domain

NEVER: Domain → Application
NEVER: Application → Infrastructure
NEVER: Domain → Infrastructure
```

The domain layer contains your business rules. They must never depend on how data is stored, how emails are sent, or what framework you use. Business rules are pure C# — they should work even if you swap the database for flat files or the HTTP framework for gRPC.

The application layer defines interfaces (like `IOrderRepository`, `IEmailService`). The infrastructure layer implements them. This inversion means the application layer does not import EF Core — it only knows the interface.

---

## Project Structure

```
BookStore/
├── BookStore.Domain/           (class library — zero external dependencies)
│   ├── Entities/
│   │   ├── Book.cs
│   │   └── Author.cs
│   ├── ValueObjects/
│   │   ├── Money.cs
│   │   └── Isbn.cs
│   ├── DomainEvents/
│   │   └── BookPublishedEvent.cs
│   └── Exceptions/
│       └── DomainException.cs
│
├── BookStore.Application/      (class library — depends on Domain only)
│   ├── Books/
│   │   ├── Commands/
│   │   │   ├── CreateBookCommand.cs
│   │   │   └── CreateBookHandler.cs
│   │   └── Queries/
│   │       ├── GetBooksQuery.cs
│   │       └── GetBooksHandler.cs
│   ├── DTOs/
│   │   └── BookDto.cs
│   └── Interfaces/
│       ├── IBookRepository.cs
│       └── IEmailService.cs
│
├── BookStore.Infrastructure/   (class library — depends on Domain + Application)
│   ├── Persistence/
│   │   ├── BookStoreDbContext.cs
│   │   └── BookRepository.cs
│   ├── Email/
│   │   └── SmtpEmailService.cs
│   └── DependencyInjection.cs  (extension methods to register infrastructure services)
│
└── BookStore.Api/              (ASP.NET Core Web API — depends on all)
    ├── Controllers/
    │   └── BooksController.cs
    ├── Program.cs
    └── appsettings.json
```

---

## Setup

```bash
# Create solution and projects
dotnet new sln -n BookStore

dotnet new classlib -n BookStore.Domain
dotnet new classlib -n BookStore.Application
dotnet new classlib -n BookStore.Infrastructure
dotnet new webapi   -n BookStore.Api

dotnet sln add BookStore.Domain/BookStore.Domain.csproj
dotnet sln add BookStore.Application/BookStore.Application.csproj
dotnet sln add BookStore.Infrastructure/BookStore.Infrastructure.csproj
dotnet sln add BookStore.Api/BookStore.Api.csproj

# Set up project references (following the dependency rule)
dotnet add BookStore.Application/BookStore.Application.csproj     reference BookStore.Domain/BookStore.Domain.csproj
dotnet add BookStore.Infrastructure/BookStore.Infrastructure.csproj reference BookStore.Domain/BookStore.Domain.csproj
dotnet add BookStore.Infrastructure/BookStore.Infrastructure.csproj reference BookStore.Application/BookStore.Application.csproj
dotnet add BookStore.Api/BookStore.Api.csproj                     reference BookStore.Application/BookStore.Application.csproj
dotnet add BookStore.Api/BookStore.Api.csproj                     reference BookStore.Infrastructure/BookStore.Infrastructure.csproj

# Infrastructure packages
cd BookStore.Infrastructure
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
dotnet add package Microsoft.EntityFrameworkCore.Design

# Application packages (MediatR for CQRS)
cd ../BookStore.Application
dotnet add package MediatR

# API packages
cd ../BookStore.Api
dotnet add package MediatR.Extensions.Microsoft.DependencyInjection
dotnet tool install --global dotnet-ef
```

---

## Domain Layer

The domain layer contains the heart of your business. No EF Core. No ASP.NET Core. Pure C#.

```csharp
// BookStore.Domain/Entities/Book.cs
// Entities have identity (an Id) and can change state over time
public class Book
{
    // Private setters — only domain methods can change state
    public int     BookId    { get; private set; }
    public string  Title     { get; private set; }
    public string  AuthorId  { get; private set; }
    public Money   Price     { get; private set; }
    public Isbn    ISBN      { get; private set; }
    public bool    IsPublished { get; private set; }
    public DateTime CreatedAt { get; private set; }

    private readonly List<DomainEvent> _domainEvents = new();
    public IReadOnlyList<DomainEvent> DomainEvents => _domainEvents;

    // Private constructor — only factory methods create books
    private Book() { }

    // Factory method — validates invariants before creation
    public static Book Create(string title, string authorId, Money price, Isbn isbn)
    {
        if (string.IsNullOrWhiteSpace(title))
            throw new DomainException("Book title cannot be empty");
        if (price.Amount <= 0)
            throw new DomainException("Book price must be positive");

        return new Book
        {
            Title      = title,
            AuthorId   = authorId,
            Price      = price,
            ISBN       = isbn,
            IsPublished = false,
            CreatedAt  = DateTime.UtcNow
        };
    }

    // Domain method — contains business logic, raises domain events
    public void Publish()
    {
        if (IsPublished)
            throw new DomainException("Book is already published");

        IsPublished = true;
        _domainEvents.Add(new BookPublishedEvent(BookId, Title));
    }

    public void UpdatePrice(Money newPrice)
    {
        if (newPrice.Amount <= 0)
            throw new DomainException("Price must be positive");
        Price = newPrice;
    }

    public void ClearDomainEvents() => _domainEvents.Clear();
}
```

```csharp
// BookStore.Domain/ValueObjects/Money.cs
// Value objects: defined by their values, not identity. Two Money(10, "GBP") are equal.
public record Money
{
    public decimal  Amount   { get; init; }
    public string   Currency { get; init; }

    public Money(decimal amount, string currency)
    {
        if (amount < 0) throw new DomainException("Amount cannot be negative");
        if (string.IsNullOrEmpty(currency)) throw new DomainException("Currency required");

        Amount   = amount;
        Currency = currency.ToUpper();
    }

    public static Money GBP(decimal amount) => new(amount, "GBP");
    public static Money USD(decimal amount) => new(amount, "USD");

    public Money Add(Money other)
    {
        if (Currency != other.Currency)
            throw new DomainException($"Cannot add {Currency} and {other.Currency}");
        return new Money(Amount + other.Amount, Currency);
    }

    public override string ToString() => $"{Amount:F2} {Currency}";
}
```

```csharp
// BookStore.Domain/ValueObjects/Isbn.cs
public record Isbn
{
    public string Value { get; init; }

    public Isbn(string value)
    {
        // Simplified ISBN validation
        var digits = value.Replace("-", "").Replace(" ", "");
        if (digits.Length != 10 && digits.Length != 13)
            throw new DomainException($"Invalid ISBN: {value}");

        Value = value;
    }

    public override string ToString() => Value;
}
```

```csharp
// BookStore.Domain/DomainEvents/DomainEvent.cs
public abstract record DomainEvent(DateTime OccurredAt)
{
    protected DomainEvent() : this(DateTime.UtcNow) { }
}

// BookStore.Domain/DomainEvents/BookPublishedEvent.cs
public record BookPublishedEvent(int BookId, string Title) : DomainEvent;
```

```csharp
// BookStore.Domain/Exceptions/DomainException.cs
public class DomainException : Exception
{
    public DomainException(string message) : base(message) { }
}
```

---

## Application Layer

The application layer orchestrates use cases. It depends on the Domain layer and defines interfaces that the Infrastructure layer implements.

```csharp
// BookStore.Application/Interfaces/IBookRepository.cs
// This interface lives in Application, not Infrastructure
// Application says WHAT it needs; Infrastructure says HOW to provide it
public interface IBookRepository
{
    Task<Book?> GetByIdAsync(int id, CancellationToken ct = default);
    Task<IReadOnlyList<Book>> GetAllAsync(CancellationToken ct = default);
    Task<IReadOnlyList<Book>> GetPublishedAsync(int page, int pageSize, CancellationToken ct = default);
    Task AddAsync(Book book, CancellationToken ct = default);
    void Update(Book book);
    Task<int> SaveChangesAsync(CancellationToken ct = default);
}
```

```csharp
// BookStore.Application/DTOs/BookDto.cs
// DTOs are plain data carriers — no business logic
public record BookDto(
    int     BookId,
    string  Title,
    string  AuthorId,
    decimal Price,
    string  Currency,
    string  ISBN,
    bool    IsPublished
);

public record CreateBookDto(string Title, string AuthorId, decimal Price, string Currency, string ISBN);
```

```csharp
// BookStore.Application/Books/Commands/CreateBookCommand.cs
// A Command changes state — follows CQRS (Command Query Responsibility Segregation)
public record CreateBookCommand(
    string  Title,
    string  AuthorId,
    decimal Price,
    string  Currency,
    string  ISBN
) : IRequest<BookDto>;  // returns a BookDto after creation

// BookStore.Application/Books/Commands/CreateBookHandler.cs
public class CreateBookHandler : IRequestHandler<CreateBookCommand, BookDto>
{
    private readonly IBookRepository _repository;

    public CreateBookHandler(IBookRepository repository)
    {
        _repository = repository;
    }

    public async Task<BookDto> Handle(CreateBookCommand request, CancellationToken ct)
    {
        // Use domain factory method — domain validates all invariants
        var book = Book.Create(
            title:    request.Title,
            authorId: request.AuthorId,
            price:    new Money(request.Price, request.Currency),
            isbn:     new Isbn(request.ISBN)
        );

        await _repository.AddAsync(book, ct);
        await _repository.SaveChangesAsync(ct);

        // Map to DTO — never return the raw entity from a use case
        return new BookDto(
            book.BookId,
            book.Title,
            book.AuthorId,
            book.Price.Amount,
            book.Price.Currency,
            book.ISBN.Value,
            book.IsPublished
        );
    }
}
```

```csharp
// BookStore.Application/Books/Queries/GetBooksQuery.cs
// A Query reads state — never modifies
public record GetBooksQuery(int Page = 1, int PageSize = 10) : IRequest<IReadOnlyList<BookDto>>;

// BookStore.Application/Books/Queries/GetBooksHandler.cs
public class GetBooksHandler : IRequestHandler<GetBooksQuery, IReadOnlyList<BookDto>>
{
    private readonly IBookRepository _repository;

    public GetBooksHandler(IBookRepository repository)
    {
        _repository = repository;
    }

    public async Task<IReadOnlyList<BookDto>> Handle(GetBooksQuery request, CancellationToken ct)
    {
        var books = await _repository.GetPublishedAsync(request.Page, request.PageSize, ct);

        return books.Select(b => new BookDto(
            b.BookId,
            b.Title,
            b.AuthorId,
            b.Price.Amount,
            b.Price.Currency,
            b.ISBN.Value,
            b.IsPublished
        )).ToList();
    }
}
```

```csharp
// BookStore.Application/Books/Commands/PublishBookCommand.cs
public record PublishBookCommand(int BookId) : IRequest<BookDto>;

public class PublishBookHandler : IRequestHandler<PublishBookCommand, BookDto>
{
    private readonly IBookRepository _repository;

    public PublishBookHandler(IBookRepository repository) { _repository = repository; }

    public async Task<BookDto> Handle(PublishBookCommand request, CancellationToken ct)
    {
        var book = await _repository.GetByIdAsync(request.BookId, ct)
            ?? throw new KeyNotFoundException($"Book {request.BookId} not found");

        book.Publish();  // domain method — contains business logic, raises domain event

        _repository.Update(book);
        await _repository.SaveChangesAsync(ct);

        return new BookDto(book.BookId, book.Title, book.AuthorId, book.Price.Amount,
                           book.Price.Currency, book.ISBN.Value, book.IsPublished);
    }
}
```

---

## Infrastructure Layer

Infrastructure implements the interfaces defined in the Application layer. This is where EF Core, HTTP clients, and external services live.

```csharp
// BookStore.Infrastructure/Persistence/BookStoreDbContext.cs
using Microsoft.EntityFrameworkCore;

public class BookStoreDbContext : DbContext
{
    public DbSet<Book> Books { get; set; }

    public BookStoreDbContext(DbContextOptions<BookStoreDbContext> options) : base(options) { }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Book>(entity =>
        {
            entity.HasKey(b => b.BookId);

            // Map Value Object Money to two columns
            entity.OwnsOne(b => b.Price, price =>
            {
                price.Property(m => m.Amount).HasColumnName("Price");
                price.Property(m => m.Currency).HasMaxLength(3).HasColumnName("Currency");
            });

            // Map Value Object ISBN to a single column
            entity.OwnsOne(b => b.ISBN, isbn =>
            {
                isbn.Property(i => i.Value).HasColumnName("ISBN").HasMaxLength(20);
            });

            entity.Property(b => b.Title).HasMaxLength(500).IsRequired();
            entity.Property(b => b.AuthorId).HasMaxLength(100).IsRequired();

            // Ignore domain events — they are not stored
            entity.Ignore(b => b.DomainEvents);
        });
    }
}
```

```csharp
// BookStore.Infrastructure/Persistence/BookRepository.cs
public class BookRepository : IBookRepository
{
    private readonly BookStoreDbContext _context;

    public BookRepository(BookStoreDbContext context) { _context = context; }

    public async Task<Book?> GetByIdAsync(int id, CancellationToken ct = default) =>
        await _context.Books.FindAsync(new object[] { id }, ct);

    public async Task<IReadOnlyList<Book>> GetAllAsync(CancellationToken ct = default) =>
        await _context.Books.AsNoTracking().ToListAsync(ct);

    public async Task<IReadOnlyList<Book>> GetPublishedAsync(int page, int pageSize, CancellationToken ct = default) =>
        await _context.Books
            .AsNoTracking()
            .Where(b => b.IsPublished)
            .OrderBy(b => b.Title)
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .ToListAsync(ct);

    public async Task AddAsync(Book book, CancellationToken ct = default) =>
        await _context.Books.AddAsync(book, ct);

    public void Update(Book book) =>
        _context.Books.Update(book);

    public async Task<int> SaveChangesAsync(CancellationToken ct = default) =>
        await _context.SaveChangesAsync(ct);
}
```

```csharp
// BookStore.Infrastructure/DependencyInjection.cs
// Extension method to wire up all infrastructure services in one call
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;

public static class InfrastructureDependencyInjection
{
    public static IServiceCollection AddInfrastructure(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        services.AddDbContext<BookStoreDbContext>(options =>
            options.UseSqlite(configuration.GetConnectionString("DefaultConnection"))
        );

        services.AddScoped<IBookRepository, BookRepository>();

        return services;
    }
}
```

---

## Presentation Layer (API)

```csharp
// BookStore.Api/Program.cs
using MediatR;

var builder = WebApplication.CreateBuilder(args);

// Infrastructure (DI wiring from Infrastructure project)
builder.Services.AddInfrastructure(builder.Configuration);

// Application (MediatR — discovers all handlers in the Application assembly)
builder.Services.AddMediatR(cfg =>
    cfg.RegisterServicesFromAssemblyContaining<CreateBookCommand>()
);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

// Apply migrations on startup
using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<BookStoreDbContext>();
    await db.Database.MigrateAsync();
}

app.UseSwagger();
app.UseSwaggerUI();
app.MapControllers();

app.Run();
```

```csharp
// BookStore.Api/Controllers/BooksController.cs
[ApiController]
[Route("api/[controller]")]
public class BooksController : ControllerBase
{
    private readonly IMediator _mediator;

    // The controller knows nothing about repositories or EF Core
    // It only knows MediatR commands and queries
    public BooksController(IMediator mediator) { _mediator = mediator; }

    [HttpGet]
    public async Task<IActionResult> GetBooks([FromQuery] int page = 1, [FromQuery] int pageSize = 10)
    {
        var books = await _mediator.Send(new GetBooksQuery(page, pageSize));
        return Ok(books);
    }

    [HttpGet("{id:int}")]
    public async Task<IActionResult> GetBook(int id)
    {
        // Could add a GetBookByIdQuery here
        return Ok();
    }

    [HttpPost]
    public async Task<IActionResult> CreateBook([FromBody] CreateBookDto dto)
    {
        try
        {
            var book = await _mediator.Send(new CreateBookCommand(
                dto.Title, dto.AuthorId, dto.Price, dto.Currency, dto.ISBN
            ));
            return CreatedAtAction(nameof(GetBook), new { id = book.BookId }, book);
        }
        catch (DomainException ex)
        {
            return BadRequest(new { error = ex.Message });
        }
    }

    [HttpPost("{id:int}/publish")]
    public async Task<IActionResult> PublishBook(int id)
    {
        try
        {
            var book = await _mediator.Send(new PublishBookCommand(id));
            return Ok(book);
        }
        catch (KeyNotFoundException ex)
        {
            return NotFound(new { error = ex.Message });
        }
        catch (DomainException ex)
        {
            return BadRequest(new { error = ex.Message });
        }
    }
}
```

---

## Cross-Cutting Concerns with MediatR Pipeline Behaviours

MediatR supports pipeline behaviours — middleware for your commands and queries. This keeps cross-cutting concerns (logging, validation, performance) out of handlers.

```csharp
// BookStore.Application/Behaviours/LoggingBehaviour.cs
public class LoggingBehaviour<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
    where TRequest : notnull
{
    private readonly ILogger<LoggingBehaviour<TRequest, TResponse>> _logger;

    public LoggingBehaviour(ILogger<LoggingBehaviour<TRequest, TResponse>> logger)
    {
        _logger = logger;
    }

    public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken ct)
    {
        var requestName = typeof(TRequest).Name;

        _logger.LogInformation("Handling {RequestName}: {@Request}", requestName, request);

        var sw = System.Diagnostics.Stopwatch.StartNew();
        var response = await next();  // call the next behaviour or the actual handler
        sw.Stop();

        _logger.LogInformation("Handled {RequestName} in {Elapsed}ms", requestName, sw.ElapsedMilliseconds);

        return response;
    }
}
```

```csharp
// BookStore.Application/Behaviours/ValidationBehaviour.cs
// Requires FluentValidation: dotnet add package FluentValidation
using FluentValidation;

public class ValidationBehaviour<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
    where TRequest : notnull
{
    private readonly IEnumerable<IValidator<TRequest>> _validators;

    public ValidationBehaviour(IEnumerable<IValidator<TRequest>> validators)
    {
        _validators = validators;
    }

    public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken ct)
    {
        if (!_validators.Any())
            return await next();

        var context = new ValidationContext<TRequest>(request);
        var failures = _validators
            .Select(v => v.Validate(context))
            .SelectMany(r => r.Errors)
            .Where(f => f is not null)
            .ToList();

        if (failures.Count != 0)
            throw new ValidationException(failures);

        return await next();
    }
}

// Validator for CreateBookCommand
public class CreateBookCommandValidator : AbstractValidator<CreateBookCommand>
{
    public CreateBookCommandValidator()
    {
        RuleFor(x => x.Title).NotEmpty().MaximumLength(500);
        RuleFor(x => x.Price).GreaterThan(0);
        RuleFor(x => x.Currency).NotEmpty().Length(3);
        RuleFor(x => x.ISBN).NotEmpty();
    }
}
```

```csharp
// Register behaviours in Program.cs (or in a DependencyInjection extension method)
builder.Services.AddMediatR(cfg =>
{
    cfg.RegisterServicesFromAssemblyContaining<CreateBookCommand>();
    cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(LoggingBehaviour<,>));
    cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(ValidationBehaviour<,>));
});
```

---

## Common Mistakes and How to Fix Them

### Mistake 1: Domain layer depends on EF Core

```csharp
// BAD: Book entity imports EF Core — breaks the dependency rule
using Microsoft.EntityFrameworkCore;  // in BookStore.Domain

public class Book
{
    [Key]  // EF Core attribute in the domain layer — wrong!
    public int BookId { get; set; }
}

// FIX: configure EF Core mapping in the Infrastructure layer using Fluent API
// In BookStoreDbContext.OnModelCreating:
modelBuilder.Entity<Book>().HasKey(b => b.BookId);
// The Book entity remains free of EF Core references
```

### Mistake 2: Business logic in handlers instead of domain entities

```csharp
// BAD: business logic (publishing rules) lives in the handler, not the domain
public class PublishBookHandler : IRequestHandler<PublishBookCommand, BookDto>
{
    public async Task<BookDto> Handle(PublishBookCommand request, CancellationToken ct)
    {
        var book = await _repository.GetByIdAsync(request.BookId, ct);

        // Business logic should be in Book.Publish(), not here
        if (book.IsPublished)
            throw new InvalidOperationException("Already published");
        book.IsPublished  = true;
        book.PublishedAt  = DateTime.UtcNow;
        // ... the "what does it mean to publish a book?" knowledge is scattered
    }
}

// FIX: encapsulate in the domain entity
public class Book
{
    public void Publish()
    {
        if (IsPublished) throw new DomainException("Already published");
        IsPublished = true;
        // All publish logic in one place
    }
}

// Handler just orchestrates: load → call domain method → save
book.Publish();
_repository.Update(book);
await _repository.SaveChangesAsync(ct);
```

### Mistake 3: Returning entities from handlers instead of DTOs

```csharp
// BAD: returning EF Core entity from handler — causes circular serialisation, exposes internals
public class GetBooksHandler : IRequestHandler<GetBooksQuery, IReadOnlyList<Book>>
{
    // Returns Book entity — has navigation properties that cause JSON loops
    // Also, caller now depends on Domain entity directly
}

// FIX: always map to DTO before returning from Application layer
public class GetBooksHandler : IRequestHandler<GetBooksQuery, IReadOnlyList<BookDto>>
{
    public async Task<IReadOnlyList<BookDto>> Handle(...)
    {
        var books = await _repository.GetPublishedAsync(...);
        return books.Select(b => new BookDto(b.BookId, b.Title, ...)).ToList();
    }
}
```

---

## Exercises

---

**Exercise 1 — Create the solution structure**
Set up the four-project solution from this file. Verify the dependency references are correct by confirming that `BookStore.Domain.csproj` has no `<ProjectReference>` elements (it depends on nothing).

```bash
# Solution — run all commands from this file, then verify
cat BookStore.Domain/BookStore.Domain.csproj
# Should show no <ProjectReference> elements
```

---

**Exercise 2 — Add a value object**
Create a `Rating` value object in the Domain layer. Rating is an integer between 1 and 5. Throw a `DomainException` if the value is out of range.

```csharp
// Solution
// BookStore.Domain/ValueObjects/Rating.cs
public record Rating
{
    public int Value { get; init; }

    public Rating(int value)
    {
        if (value < 1 || value > 5)
            throw new DomainException($"Rating must be between 1 and 5, got {value}");
        Value = value;
    }

    public static Rating From(int value) => new(value);
    public override string ToString() => $"{Value}/5";
}
```

---

**Exercise 3 — Add GetBookByIdQuery**
Create a `GetBookByIdQuery` and handler in the Application layer. Return a `BookDto`. Throw `KeyNotFoundException` if not found.

```csharp
// Solution
// BookStore.Application/Books/Queries/GetBookByIdQuery.cs
public record GetBookByIdQuery(int BookId) : IRequest<BookDto>;

public class GetBookByIdHandler : IRequestHandler<GetBookByIdQuery, BookDto>
{
    private readonly IBookRepository _repository;
    public GetBookByIdHandler(IBookRepository repo) { _repository = repo; }

    public async Task<BookDto> Handle(GetBookByIdQuery request, CancellationToken ct)
    {
        var book = await _repository.GetByIdAsync(request.BookId, ct)
            ?? throw new KeyNotFoundException($"Book {request.BookId} not found");

        return new BookDto(book.BookId, book.Title, book.AuthorId,
                           book.Price.Amount, book.Price.Currency, book.ISBN.Value, book.IsPublished);
    }
}
```

---

**Exercise 4 — Add UpdatePriceCommand**
Create a `UpdatePriceCommand` that changes a book's price. Use the domain entity's `UpdatePrice` method.

```csharp
// Solution
public record UpdatePriceCommand(int BookId, decimal NewPrice, string Currency) : IRequest<BookDto>;

public class UpdatePriceHandler : IRequestHandler<UpdatePriceCommand, BookDto>
{
    private readonly IBookRepository _repo;
    public UpdatePriceHandler(IBookRepository repo) { _repo = repo; }

    public async Task<BookDto> Handle(UpdatePriceCommand request, CancellationToken ct)
    {
        var book = await _repo.GetByIdAsync(request.BookId, ct)
            ?? throw new KeyNotFoundException($"Book {request.BookId} not found");

        book.UpdatePrice(new Money(request.NewPrice, request.Currency));
        _repo.Update(book);
        await _repo.SaveChangesAsync(ct);

        return new BookDto(book.BookId, book.Title, book.AuthorId,
                           book.Price.Amount, book.Price.Currency, book.ISBN.Value, book.IsPublished);
    }
}
```

---

**Exercise 5 — Wire the MediatR pipeline**
Add the `LoggingBehaviour` from this file. Send a `GetBooksQuery` and observe the log output showing the request name and elapsed time.

```csharp
// Solution — in Program.cs
builder.Services.AddMediatR(cfg =>
{
    cfg.RegisterServicesFromAssemblyContaining<CreateBookCommand>();
    cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(LoggingBehaviour<,>));
});

// When GetBooksQuery is handled, you will see:
// INFO: Handling GetBooksQuery: {"Page":1,"PageSize":10}
// INFO: Handled GetBooksQuery in 12ms
```

---

**Exercise 6 — Add FluentValidation**
Add a validator for `UpdatePriceCommand`: price must be between 0.01 and 9999.99, currency must be exactly 3 uppercase letters.

```csharp
// Solution
public class UpdatePriceCommandValidator : AbstractValidator<UpdatePriceCommand>
{
    public UpdatePriceCommandValidator()
    {
        RuleFor(x => x.NewPrice)
            .GreaterThan(0.01m).WithMessage("Price must be greater than 0.01")
            .LessThan(9999.99m).WithMessage("Price cannot exceed 9999.99");

        RuleFor(x => x.Currency)
            .NotEmpty()
            .Length(3).WithMessage("Currency must be exactly 3 characters")
            .Matches(@"^[A-Z]{3}$").WithMessage("Currency must be uppercase letters");
    }
}
```

---

**Exercise 7 — Global exception handler**
Add a global exception handler middleware in the API layer that catches `DomainException` and returns 400, `KeyNotFoundException` and returns 404, and anything else returns 500.

```csharp
// Solution — in Program.cs or a dedicated middleware
app.UseExceptionHandler(errorApp =>
{
    errorApp.Run(async context =>
    {
        var exception = context.Features.Get<Microsoft.AspNetCore.Diagnostics.IExceptionHandlerFeature>()?.Error;

        context.Response.ContentType = "application/json";
        context.Response.StatusCode = exception switch
        {
            DomainException          => 400,
            KeyNotFoundException     => 404,
            ValidationException      => 422,
            _                        => 500
        };

        var error = new { error = exception?.Message ?? "An error occurred" };
        await context.Response.WriteAsJsonAsync(error);
    });
});
```

---

**Exercise 8 — Add Author entity with domain logic**
Create an `Author` entity in the Domain layer with `Name` and `Email`. The email must contain '@'. Add a factory method. Add a method `AddBook(Book book)` that only allows an author to have 20 books maximum.

```csharp
// Solution
public class Author
{
    public int    AuthorId { get; private set; }
    public string Name     { get; private set; }
    public string Email    { get; private set; }

    private readonly List<Book> _books = new();
    public IReadOnlyList<Book> Books => _books;

    private Author() { }

    public static Author Create(string name, string email)
    {
        if (string.IsNullOrWhiteSpace(name)) throw new DomainException("Author name required");
        if (!email.Contains('@')) throw new DomainException("Invalid email");
        return new Author { Name = name, Email = email };
    }

    public void AddBook(Book book)
    {
        if (_books.Count >= 20)
            throw new DomainException("Author cannot have more than 20 books");
        _books.Add(book);
    }
}
```

---

**Exercise 9 — Integration test using WebApplicationFactory**
Write an integration test (covered more in `11_TESTING`) that creates a `CreateBookCommand` via the HTTP API and asserts the response is 201 Created with the book in the body.

```csharp
// Solution (preview — full setup in 11_TESTING/03_INTEGRATION_TESTING.md)
public class BooksControllerTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public BooksControllerTests(WebApplicationFactory<Program> factory)
    {
        _client = factory.CreateClient();
    }

    [Fact]
    public async Task CreateBook_ValidRequest_Returns201()
    {
        var dto = new CreateBookDto("Test Book", "author-1", 19.99m, "GBP", "978-0-123456-47-2");
        var response = await _client.PostAsJsonAsync("/api/books", dto);
        Assert.Equal(System.Net.HttpStatusCode.Created, response.StatusCode);
    }
}
```

---

**Exercise 10 — Explain the dependency rule**
Draw the dependency arrows for the BookStore project. Which project is allowed to reference which? Why can `BookStore.Domain` not reference `BookStore.Infrastructure`?

**Solution:**

```
BookStore.Domain        ←  BookStore.Application  ←  BookStore.Infrastructure
                                                   ←  BookStore.Api
BookStore.Domain        ←  (directly from)        ←  BookStore.Infrastructure
BookStore.Application   ←  (directly from)        ←  BookStore.Api
BookStore.Infrastructure ← (directly from)        ←  BookStore.Api
```

`BookStore.Domain` must not reference `BookStore.Infrastructure` because the domain layer contains business rules. Business rules (what a Book is, how it is published) should not depend on database implementation details (EF Core, SQLite). If the domain knew about EF Core, you could not reuse the domain with a different database, a REST API, or in unit tests without a real database.

The dependency inversion: `IBookRepository` interface is in Application, `BookRepository` implementation is in Infrastructure. The domain does not know about either.

---

## Key Takeaways

- Clean Architecture enforces one rule: dependencies point inward. Domain knows nothing about the outside world.
- The Domain layer is the most important: it contains your business rules, entities, and value objects. It must have zero external dependencies.
- Value Objects (Money, ISBN, Rating) express domain concepts precisely and enforce invariants in their constructors.
- The Application layer defines interfaces (what it needs from outside) and contains use cases (commands and queries). It never imports EF Core.
- Infrastructure implements the interfaces with concrete technology (EF Core, SMTP, HTTP). Swap Infrastructure without touching Domain or Application.
- Presentation (the API) wires everything together via DI. Controllers are thin: they receive requests, dispatch to MediatR, return responses.
- MediatR decouples controllers from handlers. Controllers know only about commands/queries, not specific handler classes.
- Pipeline behaviours in MediatR provide AOP-style cross-cutting concerns (logging, validation, performance monitoring) without cluttering handlers.
- Always map entities to DTOs before returning from the Application layer — this protects against circular references and prevents leaking domain details.
- The effort of setting up Clean Architecture pays back on medium-to-large applications. For a ten-endpoint CRUD API, a simpler structure may be more appropriate.
