# 04 — REST API: Complete Production-Ready API

## What You Will Learn
- Building a proper REST API with `ApiController`
- The DTO (Data Transfer Object) pattern
- A service layer for business logic
- Model validation with Data Annotations
- `IActionResult` and typed responses
- Pagination, filtering, and sorting via query parameters
- Global error handling with middleware
- API versioning
- Complete Swagger/OpenAPI documentation
- Building a full BookStore API from scratch

---

## The Real-World Analogy: A Bank Counter

At a bank, you do not walk into the vault yourself. You interact with a teller at the counter:

- **You** (client) ask for something using the bank's forms (DTO = Data Transfer Object)
- **The teller** (controller) validates your form, takes it to the back office
- **The back office staff** (service layer) retrieves your account, processes the transaction
- **The ledger** (repository/database) is the authoritative record
- **The teller** hands you a receipt or an explanation if something went wrong

The teller never shows you the internal ledger. You only see sanitized output. That is the DTO pattern.

---

## Project Setup

```bash
dotnet new webapi -n BookStoreApi
cd BookStoreApi
dotnet add package Microsoft.AspNetCore.OpenApi
dotnet run
```

The default template uses `ApiController` convention — that is what we are using throughout this file.

---

## ApiController vs Controller

```csharp
// ApiController is designed for JSON APIs, not web pages
// It automatically:
// 1. Returns 400 Bad Request when model validation fails (no if (!ModelState.IsValid) needed)
// 2. Reads complex types from the request body by default
// 3. Returns problem details (RFC 7807) format for errors

[ApiController]  // enables automatic model validation and problem details
[Route("api/[controller]")]  // [controller] resolves to "books" for BooksController
public class BooksController : ControllerBase  // ControllerBase, not Controller (no View() support)
{
    // Actions here
}
```

---

## The DTO Pattern

Never expose your internal domain models directly. Use DTOs — purpose-built classes for input/output.

```csharp
// Models/Book.cs — the internal domain entity (would map to database)
public class Book
{
    public int      Id          { get; set; }
    public string   Title       { get; set; } = "";
    public string   Author      { get; set; } = "";
    public string   ISBN        { get; set; } = "";
    public decimal  Price       { get; set; }
    public int      Year        { get; set; }
    public string   Genre       { get; set; } = "";
    public int      Stock       { get; set; }
    public DateTime CreatedAt   { get; set; }
    public string   InternalNotes { get; set; } = "";  // NOT for clients to see!
}

// DTOs/CreateBookDto.cs — what clients send when creating a book
public class CreateBookDto
{
    [Required(ErrorMessage = "Title is required")]
    [StringLength(200, MinimumLength = 1)]
    public string Title { get; set; } = "";

    [Required]
    [StringLength(100)]
    public string Author { get; set; } = "";

    [Required]
    [RegularExpression(@"^\d{3}-\d{10}$", ErrorMessage = "ISBN must be in format XXX-XXXXXXXXXX")]
    public string ISBN { get; set; } = "";

    [Required]
    [Range(0.01, 9999.99)]
    public decimal Price { get; set; }

    [Range(1450, 2100, ErrorMessage = "Year must be between 1450 and 2100")]
    public int Year { get; set; }

    [Required]
    [StringLength(50)]
    public string Genre { get; set; } = "";

    [Range(0, 10000)]
    public int Stock { get; set; }
}

// DTOs/UpdateBookDto.cs — what clients send when updating (same as create here)
public class UpdateBookDto : CreateBookDto { }

// DTOs/BookDto.cs — what clients receive (sanitized response)
public class BookDto
{
    public int     Id     { get; set; }
    public string  Title  { get; set; } = "";
    public string  Author { get; set; } = "";
    public string  ISBN   { get; set; } = "";
    public decimal Price  { get; set; }
    public int     Year   { get; set; }
    public string  Genre  { get; set; } = "";
    public int     Stock  { get; set; }

    // Note: InternalNotes is NOT here — it is hidden from clients
    // Note: CreatedAt is included (useful for clients)
    public DateTime CreatedAt { get; set; }
}

// DTOs/PagedResultDto.cs — generic pagination wrapper
public class PagedResultDto<T>
{
    public List<T> Data       { get; set; } = new();
    public int     Page       { get; set; }
    public int     PageSize   { get; set; }
    public int     TotalItems { get; set; }
    public int     TotalPages => (int)Math.Ceiling((double)TotalItems / PageSize);
    public bool    HasNextPage => Page < TotalPages;
    public bool    HasPrevPage => Page > 1;
}
```

---

## The Service Layer

Controllers should be thin. Business logic belongs in the service layer.

```csharp
// Services/IBookService.cs
public interface IBookService
{
    PagedResultDto<BookDto> GetAll(BookQueryParams query);
    BookDto? GetById(int id);
    BookDto Create(CreateBookDto dto);
    BookDto? Update(int id, UpdateBookDto dto);
    bool Delete(int id);
    bool IsbnExists(string isbn, int? excludeId = null);
}

// Services/BookQueryParams.cs
public class BookQueryParams
{
    public int     Page     { get; set; } = 1;
    public int     PageSize { get; set; } = 10;
    public string? Search   { get; set; }          // filter by title or author
    public string? Genre    { get; set; }
    public decimal? MinPrice { get; set; }
    public decimal? MaxPrice { get; set; }
    public string  SortBy   { get; set; } = "title";
    public bool    Desc     { get; set; } = false;
}

// Services/BookService.cs
public class BookService : IBookService
{
    // In-memory store — replace with EF Core DbContext in production
    private readonly List<Book> _books = new()
    {
        new() { Id=1, Title="Clean Code",             Author="Robert C. Martin", ISBN="978-0132350884", Price=35.99m, Year=2008, Genre="Programming", Stock=10, CreatedAt=DateTime.UtcNow.AddDays(-60), InternalNotes="Bestseller" },
        new() { Id=2, Title="The Pragmatic Programmer",Author="David Thomas",    ISBN="978-0135957059", Price=42.99m, Year=2019, Genre="Programming", Stock=7,  CreatedAt=DateTime.UtcNow.AddDays(-45), InternalNotes="Updated 2019" },
        new() { Id=3, Title="Design Patterns",        Author="Gang of Four",     ISBN="978-0201633610", Price=55.00m, Year=1994, Genre="Architecture", Stock=3,  CreatedAt=DateTime.UtcNow.AddDays(-30), InternalNotes="Classic" },
        new() { Id=4, Title="Domain-Driven Design",   Author="Eric Evans",       ISBN="978-0321125217", Price=59.99m, Year=2003, Genre="Architecture", Stock=5,  CreatedAt=DateTime.UtcNow.AddDays(-20), InternalNotes="" },
        new() { Id=5, Title="Refactoring",            Author="Martin Fowler",    ISBN="978-0134757599", Price=49.99m, Year=2018, Genre="Programming", Stock=8,  CreatedAt=DateTime.UtcNow.AddDays(-10), InternalNotes="" }
    };
    private int _nextId = 6;

    public PagedResultDto<BookDto> GetAll(BookQueryParams query)
    {
        // Start with all books
        IEnumerable<Book> result = _books;

        // Apply filters
        if (!string.IsNullOrWhiteSpace(query.Search))
            result = result.Where(b =>
                b.Title.Contains(query.Search,  StringComparison.OrdinalIgnoreCase) ||
                b.Author.Contains(query.Search, StringComparison.OrdinalIgnoreCase));

        if (!string.IsNullOrWhiteSpace(query.Genre))
            result = result.Where(b => b.Genre.Equals(query.Genre, StringComparison.OrdinalIgnoreCase));

        if (query.MinPrice.HasValue)
            result = result.Where(b => b.Price >= query.MinPrice.Value);

        if (query.MaxPrice.HasValue)
            result = result.Where(b => b.Price <= query.MaxPrice.Value);

        // Apply sorting
        result = query.SortBy.ToLower() switch
        {
            "author" => query.Desc ? result.OrderByDescending(b => b.Author) : result.OrderBy(b => b.Author),
            "price"  => query.Desc ? result.OrderByDescending(b => b.Price)  : result.OrderBy(b => b.Price),
            "year"   => query.Desc ? result.OrderByDescending(b => b.Year)   : result.OrderBy(b => b.Year),
            _        => query.Desc ? result.OrderByDescending(b => b.Title)  : result.OrderBy(b => b.Title)
        };

        int totalItems = result.Count();
        int pageSize   = Math.Clamp(query.PageSize, 1, 50);
        int page       = Math.Max(1, query.Page);

        // Apply pagination
        var items = result
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .Select(MapToDto)
            .ToList();

        return new PagedResultDto<BookDto>
        {
            Data       = items,
            Page       = page,
            PageSize   = pageSize,
            TotalItems = totalItems
        };
    }

    public BookDto? GetById(int id)
    {
        var book = _books.FirstOrDefault(b => b.Id == id);
        return book == null ? null : MapToDto(book);
    }

    public BookDto Create(CreateBookDto dto)
    {
        var book = new Book
        {
            Id            = _nextId++,
            Title         = dto.Title.Trim(),
            Author        = dto.Author.Trim(),
            ISBN          = dto.ISBN.Trim(),
            Price         = dto.Price,
            Year          = dto.Year,
            Genre         = dto.Genre.Trim(),
            Stock         = dto.Stock,
            InternalNotes = "",
            CreatedAt     = DateTime.UtcNow
        };
        _books.Add(book);
        return MapToDto(book);
    }

    public BookDto? Update(int id, UpdateBookDto dto)
    {
        var book = _books.FirstOrDefault(b => b.Id == id);
        if (book == null) return null;

        book.Title  = dto.Title.Trim();
        book.Author = dto.Author.Trim();
        book.ISBN   = dto.ISBN.Trim();
        book.Price  = dto.Price;
        book.Year   = dto.Year;
        book.Genre  = dto.Genre.Trim();
        book.Stock  = dto.Stock;

        return MapToDto(book);
    }

    public bool Delete(int id)
    {
        var book = _books.FirstOrDefault(b => b.Id == id);
        if (book == null) return false;
        _books.Remove(book);
        return true;
    }

    public bool IsbnExists(string isbn, int? excludeId = null) =>
        _books.Any(b => b.ISBN == isbn && (!excludeId.HasValue || b.Id != excludeId.Value));

    // Private mapping helper — converts domain model to DTO
    private static BookDto MapToDto(Book book) => new BookDto
    {
        Id        = book.Id,
        Title     = book.Title,
        Author    = book.Author,
        ISBN      = book.ISBN,
        Price     = book.Price,
        Year      = book.Year,
        Genre     = book.Genre,
        Stock     = book.Stock,
        CreatedAt = book.CreatedAt
        // InternalNotes is intentionally NOT mapped — never sent to clients
    };
}
```

---

## The Controller

```csharp
// Controllers/BooksController.cs
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/[controller]")]
[Produces("application/json")]
public class BooksController : ControllerBase
{
    private readonly IBookService _service;

    public BooksController(IBookService service)
    {
        _service = service;
    }

    /// <summary>Get all books with pagination, filtering, and sorting</summary>
    [HttpGet]
    [ProducesResponseType(typeof(PagedResultDto<BookDto>), StatusCodes.Status200OK)]
    public IActionResult GetAll([FromQuery] BookQueryParams query)
    {
        var result = _service.GetAll(query);
        return Ok(result);
    }

    /// <summary>Get a single book by ID</summary>
    [HttpGet("{id}")]
    [ProducesResponseType(typeof(BookDto), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public IActionResult GetById(int id)
    {
        var book = _service.GetById(id);
        if (book == null)
            return NotFound(new ProblemDetails
            {
                Title  = "Book not found",
                Detail = $"No book with ID {id} exists.",
                Status = StatusCodes.Status404NotFound
            });

        return Ok(book);
    }

    /// <summary>Create a new book</summary>
    [HttpPost]
    [ProducesResponseType(typeof(BookDto), StatusCodes.Status201Created)]
    [ProducesResponseType(typeof(ValidationProblemDetails), StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status409Conflict)]
    public IActionResult Create([FromBody] CreateBookDto dto)
    {
        // ModelState is validated automatically by [ApiController]
        // This block only runs if validation passed

        // Business rule: ISBN must be unique
        if (_service.IsbnExists(dto.ISBN))
            return Conflict(new ProblemDetails
            {
                Title  = "Duplicate ISBN",
                Detail = $"A book with ISBN '{dto.ISBN}' already exists.",
                Status = StatusCodes.Status409Conflict
            });

        var created = _service.Create(dto);

        // 201 Created with Location header pointing to the new resource
        return CreatedAtAction(
            actionName: nameof(GetById),
            routeValues: new { id = created.Id },
            value: created
        );
    }

    /// <summary>Replace an entire book</summary>
    [HttpPut("{id}")]
    [ProducesResponseType(typeof(BookDto), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status409Conflict)]
    public IActionResult Update(int id, [FromBody] UpdateBookDto dto)
    {
        // Check ISBN uniqueness, excluding the current book
        if (_service.IsbnExists(dto.ISBN, excludeId: id))
            return Conflict(new ProblemDetails
            {
                Title  = "Duplicate ISBN",
                Detail = $"Another book with ISBN '{dto.ISBN}' already exists.",
                Status = StatusCodes.Status409Conflict
            });

        var updated = _service.Update(id, dto);
        if (updated == null) return NotFound();

        return Ok(updated);
    }

    /// <summary>Delete a book</summary>
    [HttpDelete("{id}")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public IActionResult Delete(int id)
    {
        if (!_service.Delete(id))
            return NotFound(new ProblemDetails
            {
                Title  = "Book not found",
                Detail = $"No book with ID {id} exists.",
                Status = StatusCodes.Status404NotFound
            });

        return NoContent();
    }
}
```

---

## Global Error Handling Middleware

Without this, any unhandled exception returns a 500 with a raw stack trace. Never expose stack traces in production.

```csharp
// Middleware/GlobalExceptionMiddleware.cs
using System.Net;
using System.Text.Json;

public class GlobalExceptionMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<GlobalExceptionMiddleware> _logger;

    public GlobalExceptionMiddleware(RequestDelegate next, ILogger<GlobalExceptionMiddleware> logger)
    {
        _next   = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            // Call the next middleware in the pipeline
            await _next(context);
        }
        catch (Exception ex)
        {
            // Log the full error (with stack trace) for internal monitoring
            _logger.LogError(ex, "Unhandled exception for {Method} {Path}",
                context.Request.Method, context.Request.Path);

            // Return a safe, generic error to the client — no stack trace exposed
            await HandleExceptionAsync(context, ex);
        }
    }

    private static async Task HandleExceptionAsync(HttpContext context, Exception ex)
    {
        context.Response.ContentType = "application/problem+json";

        // Map exception types to HTTP status codes
        var (statusCode, title) = ex switch
        {
            ArgumentNullException      => (400, "Bad Request"),
            ArgumentException          => (400, "Bad Request"),
            UnauthorizedAccessException => (401, "Unauthorized"),
            KeyNotFoundException        => (404, "Not Found"),
            InvalidOperationException   => (422, "Unprocessable Entity"),
            _                          => (500, "Internal Server Error")
        };

        context.Response.StatusCode = statusCode;

        var problem = new
        {
            type    = $"https://tools.ietf.org/html/rfc7231#section-6.{statusCode / 100}.{statusCode % 100}",
            title,
            status  = statusCode,
            // In development, include the message; in production, use a generic message
            detail  = statusCode == 500
                ? "An unexpected error occurred. Please try again later."
                : ex.Message,
            traceId = context.TraceIdentifier  // useful for correlating logs
        };

        await context.Response.WriteAsync(JsonSerializer.Serialize(problem));
    }
}

// Extension method for clean registration
public static class MiddlewareExtensions
{
    public static IApplicationBuilder UseGlobalExceptionHandling(this IApplicationBuilder app) =>
        app.UseMiddleware<GlobalExceptionMiddleware>();
}
```

---

## API Versioning

```bash
dotnet add package Asp.Versioning.Mvc
dotnet add package Asp.Versioning.Mvc.ApiExplorer
```

```csharp
// Program.cs — add versioning
builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion              = new ApiVersion(1, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ReportApiVersions              = true;  // adds Api-Supported-Versions header to responses
})
.AddApiExplorer(options =>
{
    options.GroupNameFormat           = "'v'VVV";  // v1, v2, etc.
    options.SubstituteApiVersionInUrl = true;
});
```

```csharp
// v1 controller
[ApiController]
[ApiVersion("1.0")]
[Route("api/v{version:apiVersion}/books")]
public class BooksV1Controller : ControllerBase
{
    [HttpGet]
    public IActionResult GetAll() => Ok(new { Version = "1.0", Message = "v1 response" });
}

// v2 controller (extended response)
[ApiController]
[ApiVersion("2.0")]
[Route("api/v{version:apiVersion}/books")]
public class BooksV2Controller : ControllerBase
{
    [HttpGet]
    public IActionResult GetAll() => Ok(new { Version = "2.0", Message = "v2 response with extra fields" });
}
```

---

## Complete Program.cs

```csharp
// Program.cs
using Microsoft.OpenApi.Models;

var builder = WebApplication.CreateBuilder(args);

// Services
builder.Services.AddControllers();
builder.Services.AddSingleton<IBookService, BookService>();

// Swagger with XML comments support
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(c =>
{
    c.SwaggerDoc("v1", new OpenApiInfo
    {
        Title       = "BookStore API",
        Version     = "v1",
        Description = "A complete REST API for managing a bookstore inventory",
        Contact     = new OpenApiContact
        {
            Name  = "API Team",
            Email = "api@bookstore.com"
        }
    });

    // Enable XML documentation (requires <GenerateDocumentationFile>true</GenerateDocumentationFile> in .csproj)
    var xmlFile = $"{System.Reflection.Assembly.GetExecutingAssembly().GetName().Name}.xml";
    var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
    if (File.Exists(xmlPath)) c.IncludeXmlComments(xmlPath);
});

// Configure JSON serialization
builder.Services.ConfigureHttpJsonOptions(options =>
{
    options.SerializerOptions.PropertyNamingPolicy = System.Text.Json.JsonNamingPolicy.CamelCase;
});

var app = builder.Build();

// Middleware pipeline (order matters!)
app.UseGlobalExceptionHandling();  // must be first to catch all exceptions

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI(c =>
    {
        c.SwaggerEndpoint("/swagger/v1/swagger.json", "BookStore API v1");
        c.RoutePrefix = "swagger";
    });
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

---

## Exercises

### Exercise 1 — Add a Search Endpoint

**Task:** Add `GET /api/books/search?q=clean` that searches title and author.

```csharp
[HttpGet("search")]
[ProducesResponseType(typeof(List<BookDto>), StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
public IActionResult Search([FromQuery] string q, [FromQuery] int limit = 10)
{
    if (string.IsNullOrWhiteSpace(q) || q.Length < 2)
        return BadRequest(new ProblemDetails
        {
            Title  = "Search query too short",
            Detail = "Search query must be at least 2 characters.",
            Status = 400
        });

    limit = Math.Clamp(limit, 1, 50);

    var result = _service.GetAll(new BookQueryParams
    {
        Search   = q,
        PageSize = limit,
        Page     = 1
    });

    return Ok(new
    {
        Query   = q,
        Count   = result.Data.Count,
        Results = result.Data
    });
}
```

**Expected output for GET /api/books/search?q=clean:**
```json
{
  "query": "clean",
  "count": 1,
  "results": [
    {
      "id": 1,
      "title": "Clean Code",
      "author": "Robert C. Martin",
      ...
    }
  ]
}
```

---

### Exercise 2 — Add a Genre Stats Endpoint

**Task:** Add `GET /api/books/stats` that returns totals per genre.

```csharp
[HttpGet("stats")]
public IActionResult GetStats()
{
    var allBooks = _service.GetAll(new BookQueryParams { PageSize = 1000 }).Data;

    var stats = new
    {
        TotalBooks  = allBooks.Count,
        TotalValue  = allBooks.Sum(b => b.Price * b.Stock),
        ByGenre     = allBooks
            .GroupBy(b => b.Genre)
            .Select(g => new
            {
                Genre      = g.Key,
                Count      = g.Count(),
                AvgPrice   = g.Average(b => b.Price),
                TotalStock = g.Sum(b => b.Stock)
            })
            .OrderByDescending(g => g.Count)
    };

    return Ok(stats);
}
```

**Expected output:**
```json
{
  "totalBooks": 5,
  "totalValue": 1234.50,
  "byGenre": [
    { "genre": "Programming", "count": 3, "avgPrice": 42.66, "totalStock": 25 },
    { "genre": "Architecture", "count": 2, "avgPrice": 57.50, "totalStock": 8 }
  ]
}
```

---

### Exercise 3 — Add Bulk Create

**Task:** Add `POST /api/books/bulk` that accepts an array and creates multiple books.

```csharp
[HttpPost("bulk")]
[ProducesResponseType(typeof(object), StatusCodes.Status201Created)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
public IActionResult CreateBulk([FromBody] List<CreateBookDto> dtos)
{
    if (dtos == null || dtos.Count == 0)
        return BadRequest(new { Error = "Request body must contain at least one book." });

    if (dtos.Count > 100)
        return BadRequest(new { Error = "Cannot create more than 100 books at once." });

    var results   = new List<BookDto>();
    var conflicts = new List<string>();

    foreach (var dto in dtos)
    {
        if (_service.IsbnExists(dto.ISBN))
        {
            conflicts.Add(dto.ISBN);
            continue;  // skip duplicates
        }
        results.Add(_service.Create(dto));
    }

    return Created("/api/books", new
    {
        Created   = results.Count,
        Skipped   = conflicts.Count,
        Conflicts = conflicts,
        Books     = results
    });
}
```

---

### Exercise 4 — Implement PATCH for Partial Update

**Task:** Add `PATCH /api/books/{id}` that only updates the provided fields.

```csharp
// PatchBookDto.cs — all fields nullable so client only sends what changes
public class PatchBookDto
{
    [StringLength(200, MinimumLength = 1)]
    public string? Title  { get; set; }

    [StringLength(100)]
    public string? Author { get; set; }

    [Range(0.01, 9999.99)]
    public decimal? Price { get; set; }

    [Range(0, 10000)]
    public int? Stock { get; set; }
}

[HttpPatch("{id}")]
public IActionResult Patch(int id, [FromBody] PatchBookDto dto)
{
    // Get existing book
    // Apply only the fields that were provided (not null)
    // Save and return
    // (Implementation left as exercise)
    return Ok();
}
```

---

### Exercise 5 — Test With curl

Test the complete API using curl commands:

```bash
# Get all books
curl -s https://localhost:5001/api/books | jq .

# Get book #1
curl -s https://localhost:5001/api/books/1 | jq .

# Get books filtered and sorted
curl -s "https://localhost:5001/api/books?genre=Programming&sortBy=price&desc=true" | jq .

# Create a book
curl -s -X POST https://localhost:5001/api/books \
  -H "Content-Type: application/json" \
  -d '{
    "title": "ASP.NET Core in Action",
    "author": "Andrew Lock",
    "isbn": "978-1617298301",
    "price": 49.99,
    "year": 2023,
    "genre": "Programming",
    "stock": 15
  }' | jq .

# Try to create the same ISBN again — should get 409
curl -s -X POST https://localhost:5001/api/books \
  -H "Content-Type: application/json" \
  -d '{"title":"Duplicate","author":"Author","isbn":"978-1617298301","price":10,"year":2020,"genre":"X","stock":1}' | jq .

# Delete a book
curl -s -X DELETE https://localhost:5001/api/books/1

# Invalid data — should get 400
curl -s -X POST https://localhost:5001/api/books \
  -H "Content-Type: application/json" \
  -d '{"title":"","price":-5,"isbn":"bad-isbn"}' | jq .
```

---

## Key Takeaways

- `[ApiController]` enables automatic model validation — no need to check `ModelState.IsValid` manually
- **DTOs** (Data Transfer Objects) decouple your API surface from your internal domain model
- The **service layer** contains business logic — controllers should only validate, delegate, and respond
- `CreatedAtAction` returns 201 with a correct `Location` header pointing to the new resource
- `ProblemDetails` is the RFC 7807 standard for structured error responses — use it instead of plain strings
- `[ProducesResponseType]` attributes document what each action returns — essential for good Swagger docs
- **Global exception middleware** catches all unhandled exceptions and returns safe 500 responses
- Use `[FromQuery]` for query parameters, `[FromBody]` for request bodies, `[FromRoute]` for path parameters
- **Pagination** should always be applied before returning lists — never return unbounded collections
- Test every endpoint: success case, not found, duplicate (409), invalid input (400), server error (500)
