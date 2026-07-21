# Integration Testing

## What Integration Tests Check

Unit tests verify individual components in isolation. Integration tests verify that those components work correctly together.

Imagine testing a car assembly line. Unit tests check that the engine starts, the brakes work, and the steering turns — each component alone. Integration tests put the engine, brakes, and steering together in a real car and verify they all work when connected.

In ASP.NET Core, integration tests:
- Spin up the full application (middleware pipeline, DI container, controllers)
- Use a real HTTP client to send requests
- Use a real (or in-memory) database for data persistence
- Check that HTTP responses have the correct status codes, headers, and body

The result: you test your actual app code from the outside, the same way a real client would use it.

---

## WebApplicationFactory

`WebApplicationFactory<T>` is ASP.NET Core's built-in test host. It boots your entire application in memory so you can send HTTP requests to it from tests without starting a real web server.

```bash
dotnet new sln -n IntegrationTestDemo

# Create the BookStore API (the app under test)
dotnet new webapi -n BookStore.Api
dotnet sln add BookStore.Api/BookStore.Api.csproj

# Create the test project
dotnet new xunit -n BookStore.Api.Tests
dotnet sln add BookStore.Api.Tests/BookStore.Api.Tests.csproj

# Test project dependencies
cd BookStore.Api.Tests
dotnet add reference ../BookStore.Api/BookStore.Api.csproj
dotnet add package Microsoft.AspNetCore.Mvc.Testing
dotnet add package Microsoft.EntityFrameworkCore.InMemory
dotnet add package FluentAssertions  # optional but makes assertions very readable
```

---

## The Application Being Tested

```csharp
// BookStore.Api/Models/Book.cs
public class Book
{
    public int     Id          { get; set; }
    public string  Title       { get; set; } = string.Empty;
    public string  Author      { get; set; } = string.Empty;
    public decimal Price       { get; set; }
    public bool    IsAvailable { get; set; } = true;
}

public record CreateBookRequest(string Title, string Author, decimal Price);
public record UpdateBookRequest(string Title, string Author, decimal Price, bool IsAvailable);
```

```csharp
// BookStore.Api/Data/BookStoreContext.cs
using Microsoft.EntityFrameworkCore;

public class BookStoreContext : DbContext
{
    public DbSet<Book> Books { get; set; }

    public BookStoreContext(DbContextOptions<BookStoreContext> options) : base(options) { }
}
```

```csharp
// BookStore.Api/Controllers/BooksController.cs
[ApiController]
[Route("api/[controller]")]
public class BooksController : ControllerBase
{
    private readonly BookStoreContext _context;

    public BooksController(BookStoreContext context) { _context = context; }

    [HttpGet]
    public async Task<IActionResult> GetAll()
    {
        var books = await _context.Books.ToListAsync();
        return Ok(books);
    }

    [HttpGet("{id:int}")]
    public async Task<IActionResult> GetById(int id)
    {
        var book = await _context.Books.FindAsync(id);
        return book is null ? NotFound() : Ok(book);
    }

    [HttpPost]
    public async Task<IActionResult> Create([FromBody] CreateBookRequest request)
    {
        if (string.IsNullOrWhiteSpace(request.Title))
            return BadRequest("Title is required");
        if (request.Price <= 0)
            return BadRequest("Price must be positive");

        var book = new Book
        {
            Title       = request.Title,
            Author      = request.Author,
            Price       = request.Price,
            IsAvailable = true
        };
        _context.Books.Add(book);
        await _context.SaveChangesAsync();

        return CreatedAtAction(nameof(GetById), new { id = book.Id }, book);
    }

    [HttpPut("{id:int}")]
    public async Task<IActionResult> Update(int id, [FromBody] UpdateBookRequest request)
    {
        var book = await _context.Books.FindAsync(id);
        if (book is null) return NotFound();

        book.Title       = request.Title;
        book.Author      = request.Author;
        book.Price       = request.Price;
        book.IsAvailable = request.IsAvailable;
        await _context.SaveChangesAsync();

        return Ok(book);
    }

    [HttpDelete("{id:int}")]
    public async Task<IActionResult> Delete(int id)
    {
        var book = await _context.Books.FindAsync(id);
        if (book is null) return NotFound();

        _context.Books.Remove(book);
        await _context.SaveChangesAsync();
        return NoContent();
    }
}
```

```csharp
// BookStore.Api/Program.cs
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<BookStoreContext>(options =>
    options.UseSqlite(builder.Configuration.GetConnectionString("DefaultConnection")
        ?? "Data Source=bookstore.db")
);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();
app.UseSwagger();
app.UseSwaggerUI();
app.MapControllers();
app.Run();

// This allows the test project to discover the entry point
// Required for WebApplicationFactory
public partial class Program { }
```

---

## Basic Integration Test Setup

```csharp
// BookStore.Api.Tests/BooksControllerTests.cs
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using System.Net;
using System.Net.Http.Json;

public class BooksControllerTests
    : IClassFixture<WebApplicationFactory<Program>>,  // Program from BookStore.Api
      IDisposable
{
    private readonly WebApplicationFactory<Program> _factory;
    private readonly HttpClient _client;

    public BooksControllerTests(WebApplicationFactory<Program> factory)
    {
        // Customise the factory: swap SQLite for an in-memory database
        _factory = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                // Remove the SQLite DbContext registration
                var descriptor = services.SingleOrDefault(
                    d => d.ServiceType == typeof(DbContextOptions<BookStoreContext>)
                );
                if (descriptor is not null)
                    services.Remove(descriptor);

                // Replace with in-memory database — unique name per test run
                services.AddDbContext<BookStoreContext>(options =>
                    options.UseInMemoryDatabase("TestDb-" + Guid.NewGuid())
                );
            });
        });

        _client = _factory.CreateClient();
    }

    public void Dispose()
    {
        _client.Dispose();
        _factory.Dispose();
    }
}
```

---

## Test Database Seeding

Each test should start with a known state. Use a helper to seed the in-memory database before each test.

```csharp
// BookStore.Api.Tests/TestExtensions.cs
public static class TestExtensions
{
    public static async Task<BookStoreContext> GetDbContextAsync(this WebApplicationFactory<Program> factory)
    {
        var scope   = factory.Services.CreateScope();
        var context = scope.ServiceProvider.GetRequiredService<BookStoreContext>();
        await context.Database.EnsureCreatedAsync();
        return context;
    }

    public static async Task SeedBooksAsync(this WebApplicationFactory<Program> factory, params Book[] books)
    {
        using var scope   = factory.Services.CreateScope();
        var context = scope.ServiceProvider.GetRequiredService<BookStoreContext>();
        await context.Database.EnsureCreatedAsync();
        context.Books.AddRange(books);
        await context.SaveChangesAsync();
    }
}
```

---

## Writing Integration Tests

```csharp
// BookStore.Api.Tests/BooksControllerTests.cs (continued)

public class BooksControllerTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly WebApplicationFactory<Program> _factory;

    public BooksControllerTests(WebApplicationFactory<Program> factory)
    {
        _factory = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                // Remove real DB, add in-memory
                var descriptor = services.SingleOrDefault(
                    d => d.ServiceType == typeof(DbContextOptions<BookStoreContext>));
                if (descriptor is not null) services.Remove(descriptor);

                services.AddDbContext<BookStoreContext>(options =>
                    options.UseInMemoryDatabase("IntegrationTests-" + Guid.NewGuid()));
            });
        });
    }

    private HttpClient CreateClient() => _factory.CreateClient();

    // ---- GET ALL ----

    [Fact]
    public async Task GetAll_EmptyDatabase_ReturnsEmptyList()
    {
        // Arrange
        var client = CreateClient();

        // Act
        var response = await client.GetAsync("/api/books");

        // Assert
        response.EnsureSuccessStatusCode();
        var books = await response.Content.ReadFromJsonAsync<List<Book>>();
        Assert.NotNull(books);
        Assert.Empty(books);
    }

    [Fact]
    public async Task GetAll_WithBooks_ReturnsAllBooks()
    {
        // Arrange: seed database with books
        await _factory.SeedBooksAsync(
            new Book { Title = "Clean Code",  Author = "Robert Martin", Price = 35.99m },
            new Book { Title = "C# in Depth", Author = "Jon Skeet",     Price = 49.99m }
        );
        var client = CreateClient();

        // Act
        var response = await client.GetAsync("/api/books");

        // Assert
        response.EnsureSuccessStatusCode();
        var books = await response.Content.ReadFromJsonAsync<List<Book>>();
        Assert.NotNull(books);
        Assert.Equal(2, books!.Count);
    }

    // ---- GET BY ID ----

    [Fact]
    public async Task GetById_ExistingBook_Returns200WithBook()
    {
        // Arrange
        var book = new Book { Title = "Pragmatic Programmer", Author = "Hunt & Thomas", Price = 42.50m };
        await _factory.SeedBooksAsync(book);
        var client = CreateClient();

        // Act — use the seeded book's actual ID
        var response = await client.GetAsync($"/api/books/{book.Id}");

        // Assert
        Assert.Equal(HttpStatusCode.OK, response.StatusCode);
        var returnedBook = await response.Content.ReadFromJsonAsync<Book>();
        Assert.NotNull(returnedBook);
        Assert.Equal("Pragmatic Programmer", returnedBook!.Title);
        Assert.Equal(42.50m, returnedBook.Price);
    }

    [Fact]
    public async Task GetById_NonExistentId_Returns404()
    {
        // Arrange
        var client = CreateClient();

        // Act
        var response = await client.GetAsync("/api/books/999999");

        // Assert
        Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
    }

    // ---- POST (CREATE) ----

    [Fact]
    public async Task Create_ValidBook_Returns201WithBook()
    {
        // Arrange
        var client = CreateClient();
        var request = new CreateBookRequest("New Book", "Test Author", 19.99m);

        // Act
        var response = await client.PostAsJsonAsync("/api/books", request);

        // Assert
        Assert.Equal(HttpStatusCode.Created, response.StatusCode);

        var created = await response.Content.ReadFromJsonAsync<Book>();
        Assert.NotNull(created);
        Assert.Equal("New Book", created!.Title);
        Assert.Equal("Test Author", created.Author);
        Assert.Equal(19.99m, created.Price);
        Assert.True(created.Id > 0);  // ID was assigned

        // Verify Location header points to the new resource
        Assert.NotNull(response.Headers.Location);
        Assert.Contains($"/api/books/{created.Id}", response.Headers.Location.ToString());
    }

    [Fact]
    public async Task Create_EmptyTitle_Returns400()
    {
        // Arrange
        var client  = CreateClient();
        var request = new CreateBookRequest("", "Author", 10.00m);

        // Act
        var response = await client.PostAsJsonAsync("/api/books", request);

        // Assert
        Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);
    }

    [Theory]
    [InlineData(0)]
    [InlineData(-1)]
    [InlineData(-100)]
    public async Task Create_NonPositivePrice_Returns400(decimal price)
    {
        var client   = CreateClient();
        var request  = new CreateBookRequest("Title", "Author", price);
        var response = await client.PostAsJsonAsync("/api/books", request);
        Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);
    }

    // ---- PUT (UPDATE) ----

    [Fact]
    public async Task Update_ExistingBook_Returns200WithUpdatedValues()
    {
        // Arrange
        var book = new Book { Title = "Original Title", Author = "Author", Price = 10.00m };
        await _factory.SeedBooksAsync(book);
        var client  = CreateClient();
        var request = new UpdateBookRequest("Updated Title", "New Author", 20.00m, IsAvailable: false);

        // Act
        var response = await client.PutAsJsonAsync($"/api/books/{book.Id}", request);

        // Assert
        Assert.Equal(HttpStatusCode.OK, response.StatusCode);

        var updated = await response.Content.ReadFromJsonAsync<Book>();
        Assert.NotNull(updated);
        Assert.Equal("Updated Title", updated!.Title);
        Assert.Equal(20.00m, updated.Price);
        Assert.False(updated.IsAvailable);
    }

    [Fact]
    public async Task Update_NonExistentBook_Returns404()
    {
        var client   = CreateClient();
        var request  = new UpdateBookRequest("Title", "Author", 10.00m, true);
        var response = await client.PutAsJsonAsync("/api/books/999999", request);
        Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
    }

    // ---- DELETE ----

    [Fact]
    public async Task Delete_ExistingBook_Returns204AndBookGone()
    {
        // Arrange
        var book = new Book { Title = "Book to Delete", Author = "Author", Price = 10.00m };
        await _factory.SeedBooksAsync(book);
        var client = CreateClient();

        // Act
        var deleteResponse = await client.DeleteAsync($"/api/books/{book.Id}");

        // Assert: 204 No Content
        Assert.Equal(HttpStatusCode.NoContent, deleteResponse.StatusCode);

        // Verify: the book is actually gone
        var getResponse = await client.GetAsync($"/api/books/{book.Id}");
        Assert.Equal(HttpStatusCode.NotFound, getResponse.StatusCode);
    }

    [Fact]
    public async Task Delete_NonExistentBook_Returns404()
    {
        var client   = CreateClient();
        var response = await client.DeleteAsync("/api/books/999999");
        Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
    }
}
```

---

## Test Isolation — Resetting Database Between Tests

The problem: tests in the same class share the same `WebApplicationFactory`. If Test1 creates a book and Test2 calls `GetAll`, Test2 sees Test1's data.

### Solution 1: Unique database per test (easiest)

```csharp
// Give each test its own isolated database
public class IsolatedBookTests
{
    // Each test creates its own factory with a unique DB name
    private WebApplicationFactory<Program> CreateFactory(string dbName) =>
        new WebApplicationFactory<Program>().WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                var d = services.SingleOrDefault(s => s.ServiceType == typeof(DbContextOptions<BookStoreContext>));
                if (d is not null) services.Remove(d);
                services.AddDbContext<BookStoreContext>(o => o.UseInMemoryDatabase(dbName));
            });
        });

    [Fact]
    public async Task Test_IsCompletelyIsolated()
    {
        // Each test call creates a fresh, empty database
        using var factory = CreateFactory("test-" + Guid.NewGuid());
        var client = factory.CreateClient();
        // ...
    }
}
```

### Solution 2: Custom fixture with cleanup

```csharp
// BookStore.Api.Tests/BookStoreFixture.cs
public class BookStoreFixture : IAsyncLifetime
{
    public WebApplicationFactory<Program> Factory { get; private set; } = null!;
    public HttpClient Client { get; private set; } = null!;

    // Runs before each test class that uses this fixture
    public async Task InitializeAsync()
    {
        var dbName = "TestDb-" + Guid.NewGuid();

        Factory = new WebApplicationFactory<Program>().WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                var d = services.SingleOrDefault(s => s.ServiceType == typeof(DbContextOptions<BookStoreContext>));
                if (d is not null) services.Remove(d);
                services.AddDbContext<BookStoreContext>(o => o.UseInMemoryDatabase(dbName));
            });
        });

        Client = Factory.CreateClient();

        // Create the database schema
        using var scope   = Factory.Services.CreateScope();
        var context = scope.ServiceProvider.GetRequiredService<BookStoreContext>();
        await context.Database.EnsureCreatedAsync();
    }

    // Clear data between tests (keep schema, remove rows)
    public async Task ResetAsync()
    {
        using var scope   = Factory.Services.CreateScope();
        var context = scope.ServiceProvider.GetRequiredService<BookStoreContext>();
        context.Books.RemoveRange(context.Books);
        await context.SaveChangesAsync();
    }

    public Task DisposeAsync()
    {
        Client.Dispose();
        Factory.Dispose();
        return Task.CompletedTask;
    }
}

// Tests that use the fixture and reset between each test
public class IsolatedTests : IClassFixture<BookStoreFixture>, IAsyncLifetime
{
    private readonly BookStoreFixture _fixture;

    public IsolatedTests(BookStoreFixture fixture) { _fixture = fixture; }

    public Task InitializeAsync() => _fixture.ResetAsync();   // reset before each test
    public Task DisposeAsync()    => Task.CompletedTask;

    [Fact]
    public async Task GetAll_AlwaysStartsEmpty()
    {
        var response = await _fixture.Client.GetAsync("/api/books");
        var books    = await response.Content.ReadFromJsonAsync<List<Book>>();
        Assert.Empty(books!);
    }
}
```

---

## Testing with Authentication

```csharp
// In your app, add JWT authentication:
// builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
//     .AddJwtBearer(options => { ... });

// In tests, bypass authentication with a fake scheme
public class AuthenticatedTestFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureServices(services =>
        {
            // Replace authentication with a test scheme that always authenticates
            services.AddAuthentication("Test")
                    .AddScheme<AuthenticationSchemeOptions, TestAuthHandler>("Test", _ => { });
        });
    }
}

// A test authentication handler that sets a known identity
public class TestAuthHandler : AuthenticationHandler<AuthenticationSchemeOptions>
{
    public TestAuthHandler(
        IOptionsMonitor<AuthenticationSchemeOptions> options,
        ILoggerFactory logger,
        UrlEncoder encoder)
        : base(options, logger, encoder) { }

    protected override Task<AuthenticateResult> HandleAuthenticateAsync()
    {
        var claims = new[]
        {
            new Claim(ClaimTypes.Name,       "TestUser"),
            new Claim(ClaimTypes.NameIdentifier, "user-123"),
            new Claim(ClaimTypes.Role,       "Admin")
        };
        var identity  = new ClaimsIdentity(claims, "Test");
        var principal = new ClaimsPrincipal(identity);
        var ticket    = new AuthenticationTicket(principal, "Test");

        return Task.FromResult(AuthenticateResult.Success(ticket));
    }
}

// Usage in test: creates client with the test auth scheme active
[Fact]
public async Task ProtectedEndpoint_AuthenticatedUser_Returns200()
{
    using var factory = new AuthenticatedTestFactory();
    var client = factory.CreateClient();

    var response = await client.GetAsync("/api/protected");
    Assert.Equal(HttpStatusCode.OK, response.StatusCode);
}
```

---

## TestContainers — Real Database in Docker

For tests that must run against a real database (to catch SQL-specific behaviour), TestContainers starts a Docker container during the test run.

```bash
dotnet add package Testcontainers
dotnet add package Testcontainers.PostgreSql
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
```

```csharp
// BookStore.Api.Tests/PostgresIntegrationTests.cs
using Testcontainers.PostgreSql;

// IAsyncLifetime: start container before tests, stop after
public class PostgresIntegrationTests : IAsyncLifetime
{
    // Define the PostgreSQL container
    private readonly PostgreSqlContainer _postgres = new PostgreSqlBuilder()
        .WithImage("postgres:15-alpine")           // use specific image version
        .WithDatabase("bookstore_test")
        .WithUsername("testuser")
        .WithPassword("testpassword")
        .Build();

    private WebApplicationFactory<Program> _factory = null!;
    private HttpClient _client = null!;

    public async Task InitializeAsync()
    {
        // Start the Docker container (downloads image if needed)
        await _postgres.StartAsync();

        // Create the factory pointing at the real PostgreSQL
        _factory = new WebApplicationFactory<Program>().WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                var d = services.SingleOrDefault(
                    s => s.ServiceType == typeof(DbContextOptions<BookStoreContext>));
                if (d is not null) services.Remove(d);

                // Point at the actual PostgreSQL container
                services.AddDbContext<BookStoreContext>(options =>
                    options.UseNpgsql(_postgres.GetConnectionString())
                );
            });
        });

        _client = _factory.CreateClient();

        // Run EF Core migrations against the real database
        using var scope   = _factory.Services.CreateScope();
        var context = scope.ServiceProvider.GetRequiredService<BookStoreContext>();
        await context.Database.MigrateAsync();
    }

    public async Task DisposeAsync()
    {
        _client.Dispose();
        _factory.Dispose();
        await _postgres.StopAsync();  // stop and remove the container
    }

    [Fact]
    public async Task Create_ValidBook_PersistedToRealPostgres()
    {
        var request  = new CreateBookRequest("PostgreSQL Test Book", "Author", 29.99m);
        var response = await _client.PostAsJsonAsync("/api/books", request);

        Assert.Equal(HttpStatusCode.Created, response.StatusCode);

        var book = await response.Content.ReadFromJsonAsync<Book>();
        Assert.NotNull(book);
        Assert.True(book!.Id > 0);

        // Verify data persisted — read it back
        var getResponse = await _client.GetAsync($"/api/books/{book.Id}");
        Assert.Equal(HttpStatusCode.OK, getResponse.StatusCode);
    }
}
```

---

## Common Mistakes and How to Fix Them

### Mistake 1: Not isolating tests

```csharp
// BAD: tests share the same in-memory database — they interfere with each other
public class BookTests : IClassFixture<WebApplicationFactory<Program>>
{
    // All tests in this class share the same factory — the database is not reset
    // Test order matters — a bug could be hidden if tests always run in the same order
}

// FIX: give each test its own unique database name (simplest)
private readonly string _dbName = "TestDb-" + Guid.NewGuid();
// Or: implement IAsyncLifetime to clear data before each test
```

### Mistake 2: Testing implementation details

```csharp
// BAD: checking internal EF Core state in integration tests
using var scope   = factory.Services.CreateScope();
var context = scope.ServiceProvider.GetRequiredService<BookStoreContext>();
Assert.Equal(1, context.Books.Count());  // bypasses the HTTP API — not a real integration test

// GOOD: test the HTTP API as a black box — exactly as a client would
var response = await client.GetAsync("/api/books");
var books    = await response.Content.ReadFromJsonAsync<List<Book>>();
Assert.Single(books!);
```

### Mistake 3: Missing `public partial class Program`

```csharp
// BAD: WebApplicationFactory cannot find the entry point
// Error: The type or namespace name 'Program' could not be found

// FIX: add to the end of Program.cs in the API project
public partial class Program { }
// This makes the auto-generated Program class accessible from the test project
```

### Mistake 4: Forgetting to await async seeding

```csharp
// BAD: seed runs asynchronously but test runs before it finishes
_factory.SeedBooksAsync(book);  // missing await — test runs on empty database

// FIX
await _factory.SeedBooksAsync(book);
```

---

## Exercises

---

**Exercise 1 — Basic test factory setup**
Create the `BookStore.Api` and `BookStore.Api.Tests` projects from this file. Set up `WebApplicationFactory` with an in-memory database. Write one test that calls `GET /api/books` on an empty database and asserts 200 OK with an empty array.

```csharp
// Solution (see BooksControllerTests.GetAll_EmptyDatabase_ReturnsEmptyList above)
[Fact]
public async Task GetAll_EmptyDb_Returns200EmptyArray()
{
    var factory = CreateFactory("test-empty-" + Guid.NewGuid());
    var client  = factory.CreateClient();

    var response = await client.GetAsync("/api/books");

    Assert.Equal(HttpStatusCode.OK, response.StatusCode);
    var books = await response.Content.ReadFromJsonAsync<List<Book>>();
    Assert.Empty(books!);
}
```

---

**Exercise 2 — Create and read back**
Test the full round-trip: POST a book, then GET it by the ID from the Location header. Assert the returned book matches what was sent.

```csharp
// Solution
[Fact]
public async Task CreateAndRead_BookRoundTrip_MatchesOriginal()
{
    var factory  = CreateFactory("test-roundtrip-" + Guid.NewGuid());
    var client   = factory.CreateClient();
    var request  = new CreateBookRequest("Round Trip Book", "Author", 24.99m);

    var postResponse = await client.PostAsJsonAsync("/api/books", request);
    Assert.Equal(HttpStatusCode.Created, postResponse.StatusCode);

    var location     = postResponse.Headers.Location!.ToString();
    var getResponse  = await client.GetAsync(location);

    Assert.Equal(HttpStatusCode.OK, getResponse.StatusCode);
    var book = await getResponse.Content.ReadFromJsonAsync<Book>();

    Assert.Equal("Round Trip Book", book!.Title);
    Assert.Equal(24.99m, book.Price);
}
```

---

**Exercise 3 — Delete and verify gone**
Create a book, delete it, verify 204 status, then verify `GET /api/books/{id}` returns 404.

```csharp
// Solution
[Fact]
public async Task Delete_CreatedBook_IsNoLongerFound()
{
    var factory  = CreateFactory("test-delete-" + Guid.NewGuid());
    var client   = factory.CreateClient();

    // Create
    var post    = await client.PostAsJsonAsync("/api/books",
        new CreateBookRequest("To Delete", "Author", 10.00m));
    var created = await post.Content.ReadFromJsonAsync<Book>();

    // Delete
    var delete = await client.DeleteAsync($"/api/books/{created!.Id}");
    Assert.Equal(HttpStatusCode.NoContent, delete.StatusCode);

    // Verify gone
    var get = await client.GetAsync($"/api/books/{created.Id}");
    Assert.Equal(HttpStatusCode.NotFound, get.StatusCode);
}
```

---

**Exercise 4 — Validation tests**
Write tests for all validation rules in `BooksController.Create`: missing title, empty title, zero price, negative price.

```csharp
// Solution
[Theory]
[InlineData("",     "Author", 10.00, 400)]  // empty title
[InlineData(null,   "Author", 10.00, 400)]  // null title
[InlineData("Title","Author",  0.00, 400)]  // zero price
[InlineData("Title","Author", -5.00, 400)]  // negative price
[InlineData("Title","Author", 10.00, 201)]  // valid
public async Task Create_ValidationScenarios_ReturnsExpectedStatusCode(
    string? title, string author, decimal price, int expectedStatus)
{
    var factory  = CreateFactory("test-validation-" + Guid.NewGuid());
    var client   = factory.CreateClient();
    var request  = new CreateBookRequest(title ?? "", author, price);

    var response = await client.PostAsJsonAsync("/api/books", request);

    Assert.Equal((HttpStatusCode)expectedStatus, response.StatusCode);
}
```

---

**Exercise 5 — Update and verify**
Create a book. Update all its fields. Retrieve it and verify all fields were updated.

```csharp
// Solution
[Fact]
public async Task Update_AllFields_ChangedCorrectly()
{
    var factory = CreateFactory("test-update-" + Guid.NewGuid());
    var client  = factory.CreateClient();

    var post    = await client.PostAsJsonAsync("/api/books",
        new CreateBookRequest("Original", "Old Author", 10.00m));
    var created = await post.Content.ReadFromJsonAsync<Book>();

    var update   = new UpdateBookRequest("Updated", "New Author", 25.00m, IsAvailable: false);
    var putResp  = await client.PutAsJsonAsync($"/api/books/{created!.Id}", update);
    Assert.Equal(HttpStatusCode.OK, putResp.StatusCode);

    var getResp  = await client.GetAsync($"/api/books/{created.Id}");
    var updated  = await getResp.Content.ReadFromJsonAsync<Book>();

    Assert.Equal("Updated", updated!.Title);
    Assert.Equal("New Author", updated.Author);
    Assert.Equal(25.00m, updated.Price);
    Assert.False(updated.IsAvailable);
}
```

---

**Exercise 6 — Seed data test**
Seed 5 books using the `SeedBooksAsync` helper. Call `GET /api/books` and assert exactly 5 books are returned with the correct titles.

```csharp
// Solution
[Fact]
public async Task GetAll_WithSeededBooks_ReturnsAll()
{
    var factory = CreateFactory("test-seed-" + Guid.NewGuid());

    var books = Enumerable.Range(1, 5)
        .Select(i => new Book { Title = $"Book {i}", Author = "Author", Price = 10m * i })
        .ToArray();
    await factory.SeedBooksAsync(books);

    var client   = factory.CreateClient();
    var response = await client.GetAsync("/api/books");
    var returned = await response.Content.ReadFromJsonAsync<List<Book>>();

    Assert.Equal(5, returned!.Count);
    Assert.All(returned, b => Assert.StartsWith("Book", b.Title));
}
```

---

**Exercise 7 — Test isolation with IAsyncLifetime**
Use `IAsyncLifetime` to implement `InitializeAsync` (reset the database) and `DisposeAsync` (nothing). Run two tests in the same class and verify that data from the first does not appear in the second.

```csharp
// Solution
public class IsolatedTests : IClassFixture<BookStoreFixture>, IAsyncLifetime
{
    private readonly BookStoreFixture _fixture;
    public IsolatedTests(BookStoreFixture fixture) { _fixture = fixture; }

    public Task InitializeAsync() => _fixture.ResetAsync();
    public Task DisposeAsync()    => Task.CompletedTask;

    [Fact]
    public async Task TestA_AddsBook()
    {
        await _fixture.Client.PostAsJsonAsync("/api/books",
            new CreateBookRequest("Test A Book", "Author", 10m));
        var resp  = await _fixture.Client.GetAsync("/api/books");
        var books = await resp.Content.ReadFromJsonAsync<List<Book>>();
        Assert.Single(books!);
    }

    [Fact]
    public async Task TestB_StartsEmpty()
    {
        // If isolation is working, this test starts with an empty DB
        // even if TestA ran first
        var resp  = await _fixture.Client.GetAsync("/api/books");
        var books = await resp.Content.ReadFromJsonAsync<List<Book>>();
        Assert.Empty(books!);
    }
}
```

---

**Exercise 8 — TestContainers with SQLite**
Install `Testcontainers.Sqlite` (or use `Microsoft.Data.Sqlite` in a temp file). Write one integration test that creates a book and verifies it is retrievable, using a real SQLite file instead of in-memory.

```csharp
// Solution — using a temp SQLite file (no Docker needed for SQLite)
public class SqliteIntegrationTests : IAsyncLifetime
{
    private readonly string _dbPath = Path.GetTempFileName() + ".db";
    private WebApplicationFactory<Program> _factory = null!;
    private HttpClient _client = null!;

    public async Task InitializeAsync()
    {
        _factory = new WebApplicationFactory<Program>().WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                var d = services.SingleOrDefault(s => s.ServiceType == typeof(DbContextOptions<BookStoreContext>));
                if (d is not null) services.Remove(d);
                services.AddDbContext<BookStoreContext>(o =>
                    o.UseSqlite($"Data Source={_dbPath}"));
            });
        });
        _client = _factory.CreateClient();
        using var scope   = _factory.Services.CreateScope();
        var ctx   = scope.ServiceProvider.GetRequiredService<BookStoreContext>();
        await ctx.Database.EnsureCreatedAsync();
    }

    public Task DisposeAsync()
    {
        _client.Dispose();
        _factory.Dispose();
        if (File.Exists(_dbPath)) File.Delete(_dbPath);
        return Task.CompletedTask;
    }

    [Fact]
    public async Task Create_AndRetrieve_FromRealSqlite()
    {
        var post     = await _client.PostAsJsonAsync("/api/books",
            new CreateBookRequest("SQLite Book", "Author", 15.99m));
        Assert.Equal(HttpStatusCode.Created, post.StatusCode);

        var created  = await post.Content.ReadFromJsonAsync<Book>();
        var getResp  = await _client.GetAsync($"/api/books/{created!.Id}");
        Assert.Equal(HttpStatusCode.OK, getResp.StatusCode);
    }
}
```

---

**Exercise 9 — Error response body**
Test that `POST /api/books` with an empty title returns `400 Bad Request` and the response body contains an error message with the word "required".

```csharp
// Solution
[Fact]
public async Task Create_EmptyTitle_ErrorBodyContainsRequired()
{
    var factory  = CreateFactory("test-error-" + Guid.NewGuid());
    var client   = factory.CreateClient();

    var response = await client.PostAsJsonAsync("/api/books",
        new CreateBookRequest("", "Author", 10.00m));

    Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);

    var body = await response.Content.ReadAsStringAsync();
    Assert.Contains("required", body, StringComparison.OrdinalIgnoreCase);
}
```

---

**Exercise 10 — Full CRUD flow**
Write one test that performs all CRUD operations in sequence: create → read → update → delete → verify deleted.

```csharp
// Solution
[Fact]
public async Task FullCrudFlow_AllOperationsSucceed()
{
    var factory = CreateFactory("test-crud-" + Guid.NewGuid());
    var client  = factory.CreateClient();

    // CREATE
    var post    = await client.PostAsJsonAsync("/api/books",
        new CreateBookRequest("CRUD Test", "Author", 10.00m));
    Assert.Equal(HttpStatusCode.Created, post.StatusCode);
    var book = await post.Content.ReadFromJsonAsync<Book>();
    var id   = book!.Id;

    // READ
    var get = await client.GetAsync($"/api/books/{id}");
    Assert.Equal(HttpStatusCode.OK, get.StatusCode);

    // UPDATE
    var put = await client.PutAsJsonAsync($"/api/books/{id}",
        new UpdateBookRequest("Updated CRUD", "New Author", 20.00m, false));
    Assert.Equal(HttpStatusCode.OK, put.StatusCode);
    var updated = await put.Content.ReadFromJsonAsync<Book>();
    Assert.Equal("Updated CRUD", updated!.Title);

    // DELETE
    var delete = await client.DeleteAsync($"/api/books/{id}");
    Assert.Equal(HttpStatusCode.NoContent, delete.StatusCode);

    // VERIFY DELETED
    var verify = await client.GetAsync($"/api/books/{id}");
    Assert.Equal(HttpStatusCode.NotFound, verify.StatusCode);
}
```

---

## Key Takeaways

- Integration tests verify that the full stack (HTTP layer, business logic, database) works together correctly.
- `WebApplicationFactory<Program>` boots your full ASP.NET Core app in memory without a network socket — you get a real HTTP client talking to a real test server.
- Replace real databases with `UseInMemoryDatabase` for fast, isolated tests. Use TestContainers for tests that require real database behaviour (constraints, transactions, SQL dialects).
- Always isolate tests: use unique database names per test or reset data in `IAsyncLifetime.InitializeAsync`. Shared mutable state between tests leads to flaky tests.
- Test through the HTTP API as a black box. Do not reach into the DbContext directly to assert — use the API endpoints, just as a real client would.
- Seed test data before each test so the initial state is always known.
- Add `public partial class Program { }` to `Program.cs` so `WebApplicationFactory<Program>` can discover the entry point from the test project.
- Integration tests are slower than unit tests — run them in CI but do not run them on every keystroke. Keep the unit test suite fast for development feedback.
- FluentAssertions (`response.StatusCode.Should().Be(HttpStatusCode.OK)`) makes assertions more readable but is optional.
