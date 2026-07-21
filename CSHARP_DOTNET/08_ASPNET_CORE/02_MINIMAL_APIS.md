# 02 — Minimal APIs: Build APIs Fast in .NET

## What You Will Learn
- Why Minimal APIs exist and when to use them
- Mapping routes with `MapGet`, `MapPost`, `MapPut`, `MapDelete`
- Route parameters and query parameters
- Reading and binding request bodies
- Returning the right results: `Results.Ok`, `Results.Created`, `Results.NotFound`, etc.
- Grouping routes with `MapGroup`
- Input validation with Data Annotations
- Adding Swagger/OpenAPI documentation
- Building a complete CRUD Todo API

---

## The Real-World Analogy: A Concierge Desk

In a small boutique hotel, one concierge at a single desk handles everything: room bookings, restaurant reservations, taxi calls, and complaint forms. There is no bureaucracy — just a person and a desk.

Minimal APIs are that concierge desk. You define your routes and handlers in one place, with no controllers, no action filters, no attribute routing conventions to memorize. Ideal for microservices, small APIs, or learning how ASP.NET Core works before moving to MVC.

---

## Project Setup

```bash
dotnet new webapi -n TodoApi --use-minimal-apis
cd TodoApi
dotnet run
```

Open your browser at the URL shown (usually `https://localhost:5001`). You will see the Swagger UI.

---

## Basic Route Mapping

```csharp
var builder = WebApplication.CreateBuilder(args);
var app     = builder.Build();

// MapGet: handles HTTP GET requests to this path
app.MapGet("/", () => "Hello, world!");

// Return a typed object — ASP.NET Core serializes it to JSON automatically
app.MapGet("/version", () => new
{
    Version   = "1.0.0",
    Framework = "ASP.NET Core 8",
    Built     = DateTime.UtcNow
});

app.Run();
```

---

## Route Parameters

Route parameters are parts of the URL that vary. They are defined with `{paramName}` in the route template.

```csharp
// Route parameter {id} — captured as the parameter named 'id'
app.MapGet("/users/{id}", (int id) =>
    $"You requested user #{id}");

// Multiple route parameters
app.MapGet("/users/{userId}/orders/{orderId}", (int userId, int orderId) =>
    $"Order #{orderId} for user #{userId}");

// Route parameter with type constraint (won't match if not a Guid)
app.MapGet("/items/{id:guid}", (Guid id) =>
    $"Item ID: {id}");

// Optional parameter with a default value
app.MapGet("/greet/{name?}", (string? name) =>
    $"Hello, {name ?? "stranger"}!");
```

Test these:
```
GET /users/42                  → You requested user #42
GET /users/5/orders/17         → Order #17 for user #5
GET /greet/Alice               → Hello, Alice!
GET /greet                     → Hello, stranger!
```

---

## Query Parameters

Query parameters come after `?` in the URL. Minimal APIs bind them automatically by parameter name.

```csharp
// Query parameters: ?page=2&limit=10&search=laptop
app.MapGet("/products", (
    int    page   = 1,    // defaults to 1 if not provided
    int    limit  = 20,   // defaults to 20
    string? search = null  // null if not provided
) =>
{
    return Results.Ok(new
    {
        Page       = page,
        Limit      = limit,
        Search     = search,
        Message    = $"Returning page {page} of results"
    });
});
```

```
GET /products                          → page=1, limit=20, search=null
GET /products?page=3                   → page=3, limit=20, search=null
GET /products?page=2&limit=5&search=kb → page=2, limit=5, search="kb"
```

---

## Request Body Binding

For POST and PUT requests, bind the request body to a C# type.

```csharp
// Define your request models as records (immutable, with validation later)
record CreateUserRequest(string Name, string Email, int Age);

// ASP.NET Core reads the JSON body and deserializes it into CreateUserRequest
app.MapPost("/users", (CreateUserRequest request) =>
{
    // 'request' is already a populated C# object — no manual JSON parsing needed
    Console.WriteLine($"Creating user: {request.Name}, {request.Email}");

    // In a real app: save to database, return the created user
    var createdUser = new User(1, request.Name, request.Email, request.Age);
    return Results.Created($"/users/{createdUser.Id}", createdUser);
});

record User(int Id, string Name, string Email, int Age);
```

---

## Returning Results

`Results` is a static class with factory methods for every common HTTP response.

```csharp
// Simulate a data store
var users = new Dictionary<int, User>
{
    [1] = new User(1, "Alice", "alice@example.com", 29),
    [2] = new User(2, "Bob",   "bob@example.com",   34)
};

// 200 OK — with a body
app.MapGet("/users", () =>
    Results.Ok(users.Values));

// 200 OK — specific user
app.MapGet("/users/{id}", (int id) =>
    users.TryGetValue(id, out var user)
        ? Results.Ok(user)                                                // 200
        : Results.NotFound(new { Message = $"User {id} not found" }));   // 404

// 201 Created — with Location header
app.MapPost("/users", (CreateUserRequest req) =>
{
    var user = new User(users.Count + 1, req.Name, req.Email, req.Age);
    users[user.Id] = user;
    return Results.Created($"/users/{user.Id}", user);  // 201
});

// 204 No Content — successful but no body to return
app.MapDelete("/users/{id}", (int id) =>
    users.Remove(id)
        ? Results.NoContent()                                             // 204
        : Results.NotFound());                                            // 404

// 400 Bad Request — invalid input
app.MapPost("/validate-age", (int age) =>
    age is >= 0 and <= 150
        ? Results.Ok(new { Message = $"Age {age} is valid" })
        : Results.BadRequest(new { Error = $"Age {age} is not realistic" }));
```

### Complete Results Reference

| Method | Status | Use Case |
|--------|--------|---------|
| `Results.Ok(obj)` | 200 | Successful GET or PUT |
| `Results.Created(uri, obj)` | 201 | Successful POST |
| `Results.NoContent()` | 204 | DELETE or PUT with no response body |
| `Results.BadRequest(obj)` | 400 | Validation failed |
| `Results.Unauthorized()` | 401 | Missing or invalid token |
| `Results.Forbid()` | 403 | Valid token but insufficient permissions |
| `Results.NotFound(obj)` | 404 | Resource does not exist |
| `Results.Conflict(obj)` | 409 | Duplicate or state conflict |
| `Results.UnprocessableEntity(obj)` | 422 | Business rule violation |
| `Results.Problem(...)` | 500 | Server error |

---

## Route Groups

Groups reduce repetition when you have many routes under the same prefix.

```csharp
// Without groups — repetitive:
app.MapGet("/api/products",       () => "list");
app.MapGet("/api/products/{id}",  (int id) => $"get {id}");
app.MapPost("/api/products",      () => "create");

// With groups — clean and DRY:
var products = app.MapGroup("/api/products");

products.MapGet("/",     () => "list all products");
products.MapGet("/{id}", (int id) => $"get product {id}");
products.MapPost("/",    () => "create product");
products.MapPut("/{id}", (int id) => $"update product {id}");
products.MapDelete("/{id}", (int id) => $"delete product {id}");

// Groups can be nested
var v1 = app.MapGroup("/api/v1");
var v1Products = v1.MapGroup("/products");
v1Products.MapGet("/", () => "v1 product list");

// Groups can apply middleware to all routes in the group
var secured = app.MapGroup("/api/secure").RequireAuthorization();
secured.MapGet("/data", () => "This requires authentication");
```

---

## Validation with Data Annotations

```bash
dotnet add package MinimalApis.Extensions
# OR use the built-in approach with IValidateOptions
```

The cleanest built-in approach uses `IValidatableObject` or endpoint filters.

```csharp
using System.ComponentModel.DataAnnotations;

// Apply Data Annotation attributes to your model
public class CreateProductRequest
{
    [Required(ErrorMessage = "Name is required")]
    [StringLength(100, MinimumLength = 2, ErrorMessage = "Name must be 2-100 characters")]
    public string Name { get; set; } = "";

    [Required]
    [Range(0.01, 100000, ErrorMessage = "Price must be between $0.01 and $100,000")]
    public decimal Price { get; set; }

    [StringLength(500, ErrorMessage = "Description cannot exceed 500 characters")]
    public string? Description { get; set; }

    [Range(0, 10000, ErrorMessage = "Stock must be 0-10,000")]
    public int Stock { get; set; }
}

// Validation helper — checks Data Annotations manually
static IResult ValidateModel<T>(T model) where T : class
{
    var context    = new ValidationContext(model);
    var results    = new List<ValidationResult>();
    bool isValid   = Validator.TryValidateObject(model, context, results, true);

    if (isValid) return Results.Ok();  // no errors

    var errors = results.ToDictionary(
        r  => r.MemberNames.FirstOrDefault() ?? "General",
        r  => r.ErrorMessage ?? "Invalid value"
    );
    return Results.BadRequest(new { Errors = errors });
}

// Use it in your endpoint
app.MapPost("/products", (CreateProductRequest req) =>
{
    var validationResult = ValidateModel(req);
    if (validationResult is not Microsoft.AspNetCore.Http.HttpResults.Ok<IResult>)
    {
        // Check if validation actually failed by testing the result type
    }

    // Simpler inline validation:
    var context = new ValidationContext(req);
    var errors  = new List<ValidationResult>();
    if (!Validator.TryValidateObject(req, context, errors, true))
    {
        return Results.BadRequest(new
        {
            Message = "Validation failed",
            Errors  = errors.Select(e => new
            {
                Field   = e.MemberNames.FirstOrDefault(),
                Message = e.ErrorMessage
            })
        });
    }

    return Results.Created("/products/1", req);
});
```

---

## OpenAPI/Swagger Documentation

Adding Swagger gives you a visual, interactive API explorer.

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddEndpointsApiExplorer();  // discovers endpoints for OpenAPI
builder.Services.AddSwaggerGen(options =>
{
    // Customize the Swagger UI
    options.SwaggerDoc("v1", new()
    {
        Title       = "My API",
        Version     = "v1",
        Description = "A sample Todo API built with ASP.NET Core Minimal APIs"
    });
});

var app = builder.Build();

// Serve Swagger JSON and UI in development
app.UseSwagger();
app.UseSwaggerUI(options =>
{
    options.SwaggerEndpoint("/swagger/v1/swagger.json", "My API v1");
    options.RoutePrefix = string.Empty;  // serve at root URL instead of /swagger
});

// Document each endpoint with metadata for better Swagger output
app.MapGet("/products/{id}", (int id) =>
    Results.Ok(new Product(id, "Sample", 9.99m)))
    .WithName("GetProductById")                  // operation ID
    .WithSummary("Get a product by ID")          // short description
    .WithDescription("Returns a single product by its unique identifier")
    .WithTags("Products")                        // groups endpoints in Swagger UI
    .Produces<Product>(200)                      // describes response types
    .Produces(404);

app.Run();
```

---

## Complete CRUD Todo API

```bash
dotnet new webapi -n TodoApi --use-minimal-apis
cd TodoApi
dotnet run
```

```csharp
// Program.cs — complete Todo CRUD API

using System.ComponentModel.DataAnnotations;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(o =>
{
    o.SwaggerDoc("v1", new() { Title = "Todo API", Version = "v1" });
});

var app = builder.Build();
app.UseSwagger();
app.UseSwaggerUI();

// ========== Data Models ==========

// The stored entity
record Todo(
    int      Id,
    string   Title,
    string?  Description,
    bool     IsCompleted,
    DateTime CreatedAt
);

// Request model for creating a todo
public class CreateTodoRequest
{
    [Required(ErrorMessage = "Title is required")]
    [StringLength(200, MinimumLength = 1)]
    public string Title { get; set; } = "";

    [StringLength(1000)]
    public string? Description { get; set; }
}

// Request model for updating
public class UpdateTodoRequest
{
    [Required]
    [StringLength(200, MinimumLength = 1)]
    public string Title { get; set; } = "";

    [StringLength(1000)]
    public string? Description { get; set; }

    public bool IsCompleted { get; set; }
}

// ========== In-Memory Data Store ==========
var todos = new Dictionary<int, Todo>();
int nextId = 1;

// Seed some data
todos[nextId] = new Todo(nextId++, "Buy groceries",  "Milk, bread, eggs",    false, DateTime.UtcNow.AddHours(-5));
todos[nextId] = new Todo(nextId++, "Write tests",     "Unit tests for API",  false, DateTime.UtcNow.AddHours(-3));
todos[nextId] = new Todo(nextId++, "Read .NET docs",  null,                  true,  DateTime.UtcNow.AddDays(-1));

// ========== Endpoints ==========
var todosGroup = app.MapGroup("/api/todos").WithTags("Todos");

// GET /api/todos — list all, with optional filtering
todosGroup.MapGet("/", (bool? completed = null) =>
{
    var result = todos.Values.AsEnumerable();

    // Optional filter: ?completed=true or ?completed=false
    if (completed.HasValue)
        result = result.Where(t => t.IsCompleted == completed.Value);

    return Results.Ok(result.OrderByDescending(t => t.CreatedAt));
})
.WithSummary("Get all todos")
.WithDescription("Returns all todos. Use ?completed=true/false to filter.")
.Produces<IEnumerable<Todo>>(200);

// GET /api/todos/{id} — get one
todosGroup.MapGet("/{id}", (int id) =>
    todos.TryGetValue(id, out var todo)
        ? Results.Ok(todo)
        : Results.NotFound(new { Message = $"Todo #{id} not found" }))
.WithSummary("Get a todo by ID")
.Produces<Todo>(200)
.Produces(404);

// POST /api/todos — create new
todosGroup.MapPost("/", (CreateTodoRequest req) =>
{
    // Validate input
    var context = new ValidationContext(req);
    var errors  = new List<ValidationResult>();
    if (!Validator.TryValidateObject(req, context, errors, true))
    {
        return Results.BadRequest(new
        {
            Message = "Validation failed",
            Errors  = errors.Select(e => new { Field = e.MemberNames.First(), e.ErrorMessage })
        });
    }

    var todo = new Todo(
        Id:          nextId++,
        Title:       req.Title.Trim(),
        Description: req.Description?.Trim(),
        IsCompleted: false,
        CreatedAt:   DateTime.UtcNow
    );

    todos[todo.Id] = todo;

    return Results.Created($"/api/todos/{todo.Id}", todo);
})
.WithSummary("Create a new todo")
.Produces<Todo>(201)
.Produces(400);

// PUT /api/todos/{id} — replace a todo
todosGroup.MapPut("/{id}", (int id, UpdateTodoRequest req) =>
{
    if (!todos.ContainsKey(id))
        return Results.NotFound(new { Message = $"Todo #{id} not found" });

    var context = new ValidationContext(req);
    var errors  = new List<ValidationResult>();
    if (!Validator.TryValidateObject(req, context, errors, true))
        return Results.BadRequest(new { Errors = errors.Select(e => e.ErrorMessage) });

    var updated = new Todo(
        Id:          id,
        Title:       req.Title.Trim(),
        Description: req.Description?.Trim(),
        IsCompleted: req.IsCompleted,
        CreatedAt:   todos[id].CreatedAt  // preserve original creation time
    );

    todos[id] = updated;
    return Results.Ok(updated);
})
.WithSummary("Replace a todo")
.Produces<Todo>(200)
.Produces(400)
.Produces(404);

// PATCH /api/todos/{id}/complete — mark as complete
todosGroup.MapPatch("/{id}/complete", (int id) =>
{
    if (!todos.TryGetValue(id, out var todo))
        return Results.NotFound();

    if (todo.IsCompleted)
        return Results.Conflict(new { Message = "Todo is already completed" });

    todos[id] = todo with { IsCompleted = true };  // record 'with' expression
    return Results.Ok(todos[id]);
})
.WithSummary("Mark a todo as complete");

// DELETE /api/todos/{id} — delete
todosGroup.MapDelete("/{id}", (int id) =>
    todos.Remove(id)
        ? Results.NoContent()
        : Results.NotFound(new { Message = $"Todo #{id} not found" }))
.WithSummary("Delete a todo")
.Produces(204)
.Produces(404);

// GET /api/todos/stats — summary statistics
todosGroup.MapGet("/stats", () =>
{
    return Results.Ok(new
    {
        Total     = todos.Count,
        Completed = todos.Values.Count(t => t.IsCompleted),
        Pending   = todos.Values.Count(t => !t.IsCompleted),
        OldestPending = todos.Values
            .Where(t => !t.IsCompleted)
            .OrderBy(t => t.CreatedAt)
            .FirstOrDefault()?.Title
    });
})
.WithSummary("Get todo statistics");

app.Run();
```

---

## Exercises

### Exercise 1 — Simple Products API

**Task:** Build an in-memory Products CRUD API.

```bash
dotnet new webapi -n ProductsApi --use-minimal-apis
cd ProductsApi
```

```csharp
// Implement these endpoints:
// GET    /api/products             → list all products
// GET    /api/products/{id}        → get one, 404 if not found
// GET    /api/products?minPrice=50 → filter by minimum price
// POST   /api/products             → create, validate Name and Price > 0
// PUT    /api/products/{id}        → full update
// DELETE /api/products/{id}        → delete, 204 on success

record Product(int Id, string Name, decimal Price, string Category);

public class CreateProductRequest
{
    [Required] [StringLength(100)] public string   Name     { get; set; } = "";
    [Required] [Range(0.01, double.MaxValue)] public decimal Price { get; set; }
    [Required] public string Category { get; set; } = "";
}

// Seed data:
// 1. Laptop,   Electronics, $999.99
// 2. Desk,     Furniture,   $349.00
// 3. Notebook, Stationery,  $3.99
```

**Expected output for GET /api/products?minPrice=100:**
```json
[
  {"id": 1, "name": "Laptop",   "price": 999.99, "category": "Electronics"},
  {"id": 2, "name": "Desk",     "price": 349.00, "category": "Furniture"}
]
```

---

### Exercise 2 — Add Pagination

**Task:** Add pagination support to the GET /api/products endpoint.

```csharp
// Add these query parameters:
// ?page=1 (default 1)
// ?pageSize=10 (default 10, max 50)

app.MapGet("/api/products", (int page = 1, int pageSize = 10) =>
{
    // Clamp page size between 1 and 50
    pageSize = Math.Clamp(pageSize, 1, 50);
    page     = Math.Max(1, page);

    var total   = products.Count;
    var items   = products.Values
        .Skip((page - 1) * pageSize)  // skip pages before this one
        .Take(pageSize)               // take only this page's items
        .ToList();

    return Results.Ok(new
    {
        Data        = items,
        Page        = page,
        PageSize    = pageSize,
        TotalItems  = total,
        TotalPages  = (int)Math.Ceiling((double)total / pageSize),
        HasNextPage = page * pageSize < total,
        HasPrevPage = page > 1
    });
});
```

**Expected output for GET /api/products?page=1&pageSize=2:**
```json
{
  "data": [...2 items...],
  "page": 1,
  "pageSize": 2,
  "totalItems": 3,
  "totalPages": 2,
  "hasNextPage": true,
  "hasPrevPage": false
}
```

---

### Exercise 3 — Route Parameter Types

**Task:** Create endpoints with different parameter types.

```csharp
// Each of these should work:
app.MapGet("/items/{id:int}",    (int id)    => $"Integer ID: {id}");
app.MapGet("/items/{id:guid}",   (Guid id)   => $"GUID: {id}");
app.MapGet("/files/{*path}",     (string path) => $"File path: {path}");
app.MapGet("/date/{year:int}/{month:int:range(1,12)}", (int year, int month) =>
    $"Year: {year}, Month: {month}");
```

Test:
```
GET /items/42         → Integer ID: 42
GET /items/not-an-int → 404 (type constraint fails)
GET /date/2024/13     → 404 (range constraint fails)
GET /date/2024/6      → Year: 2024, Month: 6
```

---

### Exercise 4 — Full Todo API with Async Service Layer

**Task:** Refactor the Todo API to use a service class injected via DI.

```csharp
// ITodoService.cs
public interface ITodoService
{
    IEnumerable<Todo> GetAll(bool? completed = null);
    Todo? GetById(int id);
    Todo Create(CreateTodoRequest request);
    Todo? Update(int id, UpdateTodoRequest request);
    bool Delete(int id);
    bool MarkComplete(int id);
}

// TodoService.cs
public class TodoService : ITodoService
{
    private readonly Dictionary<int, Todo> _todos = new();
    private int _nextId = 1;

    public TodoService()
    {
        // Seed
        Create(new CreateTodoRequest { Title = "Learn ASP.NET Core" });
        Create(new CreateTodoRequest { Title = "Build first API", Description = "Use Minimal APIs" });
    }

    public IEnumerable<Todo> GetAll(bool? completed = null)
    {
        var todos = _todos.Values.AsEnumerable();
        return completed.HasValue ? todos.Where(t => t.IsCompleted == completed.Value) : todos;
    }

    public Todo? GetById(int id) =>
        _todos.TryGetValue(id, out var t) ? t : null;

    public Todo Create(CreateTodoRequest req)
    {
        var todo = new Todo(_nextId++, req.Title.Trim(), req.Description?.Trim(), false, DateTime.UtcNow);
        _todos[todo.Id] = todo;
        return todo;
    }

    public Todo? Update(int id, UpdateTodoRequest req)
    {
        if (!_todos.TryGetValue(id, out var existing)) return null;
        var updated = existing with { Title = req.Title, Description = req.Description, IsCompleted = req.IsCompleted };
        _todos[id] = updated;
        return updated;
    }

    public bool Delete(int id) => _todos.Remove(id);

    public bool MarkComplete(int id)
    {
        if (!_todos.TryGetValue(id, out var todo)) return false;
        _todos[id] = todo with { IsCompleted = true };
        return true;
    }
}

// In Program.cs:
builder.Services.AddSingleton<ITodoService, TodoService>();

// Inject into endpoints:
todosGroup.MapGet("/", (ITodoService svc, bool? completed = null) =>
    Results.Ok(svc.GetAll(completed)));

todosGroup.MapGet("/{id}", (int id, ITodoService svc) =>
    svc.GetById(id) is { } todo
        ? Results.Ok(todo)
        : Results.NotFound());
```

---

## Key Takeaways

- Minimal APIs are the fastest way to build APIs in .NET — no controllers, no attributes, no boilerplate
- `MapGet`, `MapPost`, `MapPut`, `MapDelete`, `MapPatch` define endpoints on the `WebApplication`
- Route parameters use `{name}` in the path and are bound by parameter name automatically
- Query parameters are bound by matching the method parameter name to the query string key
- ASP.NET Core deserializes the JSON body into your method parameter automatically
- `Results.*` factory methods produce correctly typed HTTP responses with the right status codes
- `MapGroup` reduces repetition when multiple routes share a common prefix
- Add `WithName`, `WithSummary`, `WithTags`, `.Produces<T>()` for rich Swagger documentation
- Always validate input with Data Annotations and return `Results.BadRequest` with error details
- Inject services via constructor or as method parameters — the DI container provides them automatically
