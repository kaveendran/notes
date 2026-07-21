# 01 — Web Fundamentals: HTTP, REST, and the ASP.NET Core Pipeline

## What You Will Learn
- What a web server is and how it works
- The HTTP request/response cycle in detail
- HTTP verbs and when to use each
- Status codes and what they mean
- URL structure: scheme, host, path, query string
- Request and response headers
- What REST is and its constraints
- How a request flows through ASP.NET Core

---

## The Real-World Analogy: A Post Office

The internet is a massive postal system.

- **Your browser or app** is someone sending a letter (making a request)
- **The web server** is the post office receiving and processing letters
- **HTTP** is the rules of addressing letters (format, protocol)
- **The URL** is the address on the envelope
- **The request body** is the contents of the letter
- **Headers** are sticky notes on the outside of the envelope describing the letter
- **The response** is the reply letter you receive back
- **Status codes** are the delivery result: "200 Delivered," "404 Address Not Found," "500 Post Office on Fire"

Every time your browser loads a page or an app calls an API, this exchange happens — sometimes hundreds of times per second.

---

## What is a Web Server?

A web server is a program that listens for incoming HTTP requests on a network port and sends back HTTP responses.

```
Client (browser/app)              Web Server
       |                               |
       |  HTTP Request                 |
       |------------------------------>|
       |  GET /products/5 HTTP/1.1     |
       |  Host: api.mystore.com        |
       |  Accept: application/json     |
       |                               |
       |           HTTP Response       |
       |<------------------------------|
       |  HTTP/1.1 200 OK              |
       |  Content-Type: application/json
       |                               |
       |  {"id":5,"name":"Keyboard"}   |
```

In ASP.NET Core, the web server is **Kestrel** — a cross-platform web server built into .NET. You can also place it behind **IIS** (Windows), **Nginx**, or **Apache** as a reverse proxy.

---

## HTTP Methods (Verbs)

HTTP methods tell the server what operation you want to perform.

| Method | Meaning | Has Body | Safe? | Idempotent? |
|--------|---------|----------|-------|-------------|
| `GET` | Retrieve data | No | Yes | Yes |
| `POST` | Create new resource | Yes | No | No |
| `PUT` | Replace entire resource | Yes | No | Yes |
| `PATCH` | Partially update resource | Yes | No | No |
| `DELETE` | Remove resource | No | No | Yes |

**Safe** means the operation does not change server state (read-only).
**Idempotent** means calling the same operation multiple times has the same effect as calling it once. DELETE of a resource is idempotent: deleting it twice is the same as deleting it once (it is still deleted).

### When to Use Each

```
GET    /products          → List all products
GET    /products/42       → Get product #42
POST   /products          → Create a new product (ID assigned by server)
PUT    /products/42       → Replace product #42 entirely
PATCH  /products/42       → Update specific fields of product #42
DELETE /products/42       → Delete product #42
```

---

## HTTP Status Codes

Status codes are 3-digit numbers that tell you whether the request succeeded and why (or why not).

### 2xx — Success

| Code | Name | Meaning |
|------|------|---------|
| `200 OK` | Success | Request processed, response body contains the result |
| `201 Created` | Resource created | Used after POST creates a new resource |
| `204 No Content` | Success, no body | Used after DELETE or PUT when no body is returned |

### 3xx — Redirection

| Code | Name | Meaning |
|------|------|---------|
| `301 Moved Permanently` | New URL forever | Resource has a new permanent address |
| `302 Found` | Temporary redirect | Redirect, but address may change again |

### 4xx — Client Errors (your fault)

| Code | Name | Meaning |
|------|------|---------|
| `400 Bad Request` | Invalid input | The request body or parameters are malformed |
| `401 Unauthorized` | Not authenticated | You must log in first (despite the name, it means "not authenticated") |
| `403 Forbidden` | Not authorized | You are logged in but do not have permission |
| `404 Not Found` | Missing resource | The URL or resource does not exist |
| `409 Conflict` | State conflict | Creating a duplicate that already exists |
| `422 Unprocessable Entity` | Validation failed | Request is well-formed but fails business rules |
| `429 Too Many Requests` | Rate limited | You are sending too many requests |

### 5xx — Server Errors (server's fault)

| Code | Name | Meaning |
|------|------|---------|
| `500 Internal Server Error` | Crash | Unhandled exception on the server |
| `502 Bad Gateway` | Upstream failure | Reverse proxy got a bad response from upstream |
| `503 Service Unavailable` | Down | Server is overloaded or in maintenance |
| `504 Gateway Timeout` | Timeout | Upstream server did not respond in time |

---

## URL Structure

A URL (Uniform Resource Locator) has several distinct parts.

```
https://api.mystore.com:443/products/electronics?page=2&limit=20#results
  ^         ^           ^        ^        ^         ^                ^
scheme     host        port     path   segment   query string     fragment
```

```
https://api.mystore.com/products/electronics?page=2&limit=20
  |           |              |         |         |      |
  |           |              |         |         |      value of "limit"
  |           |              |         |         query parameter name
  |           |              |         path segment (category filter)
  |           |              resource path
  |           hostname (server address)
  protocol (secure HTTP)
```

- **Scheme**: `http://` (plain) or `https://` (encrypted)
- **Host**: the server's domain name or IP address
- **Port**: optional; defaults to 80 for HTTP, 443 for HTTPS
- **Path**: the resource identifier (what you want)
- **Query string**: starts with `?`, contains key=value pairs separated by `&`
- **Fragment**: starts with `#`, processed by the browser only, never sent to the server

---

## HTTP Headers

Headers are key-value pairs that provide metadata about the request or response.

### Common Request Headers

| Header | Example | Purpose |
|--------|---------|---------|
| `Content-Type` | `application/json` | The format of the request body |
| `Accept` | `application/json` | What formats the client can handle |
| `Authorization` | `Bearer eyJhbGci...` | Authentication token |
| `User-Agent` | `Mozilla/5.0 (Chrome)` | What client is making the request |
| `Cookie` | `session=abc123` | Session data |
| `Content-Length` | `245` | Length of the request body in bytes |

### Common Response Headers

| Header | Example | Purpose |
|--------|---------|---------|
| `Content-Type` | `application/json; charset=utf-8` | Format of the response body |
| `Content-Length` | `512` | Length of the response body |
| `Location` | `/products/101` | Where to find a newly created resource |
| `Cache-Control` | `max-age=3600` | How long to cache the response |
| `Set-Cookie` | `session=abc123; HttpOnly` | Sets a cookie on the client |

---

## What is REST?

REST (Representational State Transfer) is an architectural style for designing web APIs. It is a set of constraints (guidelines), not a protocol or standard.

### The 6 REST Constraints

1. **Client-Server Separation**: the client and server are independent; either can be replaced without affecting the other
2. **Stateless**: each request must contain all the information needed to process it; the server stores no session state between requests
3. **Cacheable**: responses should indicate whether they can be cached
4. **Uniform Interface**: use consistent, standard HTTP methods and URL conventions
5. **Layered System**: clients do not need to know if they are talking directly to the server or through a proxy
6. **Code on Demand** (optional): servers can send executable code to clients

### REST URL Design Conventions

```
# Resources are NOUNS, not verbs
GOOD: GET    /users
BAD:  GET    /getUsers

GOOD: POST   /orders
BAD:  POST   /createOrder

# Nested resources show relationships
GET    /users/42/orders           → orders belonging to user 42
GET    /users/42/orders/17        → order 17 belonging to user 42
POST   /users/42/orders           → create an order for user 42

# Use query strings for filtering and sorting, not URL segments
GET    /products?category=electronics&maxPrice=500
GET    /orders?status=pending&sortBy=createdAt&order=desc

# Versioning prefix
GET    /api/v1/products
GET    /api/v2/products           → new version with different schema
```

---

## A Concrete HTTP Conversation

Here is the complete raw HTTP exchange when you call `GET /products/42`:

**Request:**
```http
GET /api/products/42 HTTP/1.1
Host: api.mystore.com
Accept: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
User-Agent: MyApp/1.0
```

**Response (success):**
```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
Content-Length: 89
Cache-Control: public, max-age=60

{
  "id": 42,
  "name": "Mechanical Keyboard",
  "price": 149.99,
  "inStock": true
}
```

**Response (not found):**
```http
HTTP/1.1 404 Not Found
Content-Type: application/problem+json

{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.4",
  "title": "Not Found",
  "status": 404,
  "detail": "Product with ID 42 was not found."
}
```

---

## The ASP.NET Core Request Pipeline

When a request arrives at ASP.NET Core, it passes through a chain of **middleware** before reaching your code. Each middleware can:
- Process the request and pass it to the next middleware
- Short-circuit and return a response immediately (e.g., authentication fails)
- Modify the request or response

```
Incoming HTTP Request
       |
       v
┌─────────────────────────────────────┐
│   Exception Handling Middleware      │ ← catches unhandled exceptions
├─────────────────────────────────────┤
│   HTTPS Redirection Middleware       │ ← redirects http:// to https://
├─────────────────────────────────────┤
│   Static Files Middleware            │ ← serves .html, .css, .js files
├─────────────────────────────────────┤
│   Routing Middleware                 │ ← matches URL to an endpoint
├─────────────────────────────────────┤
│   Authentication Middleware          │ ← identifies who is making the request
├─────────────────────────────────────┤
│   Authorization Middleware           │ ← checks if they have permission
├─────────────────────────────────────┤
│   Your Endpoint (controller/handler) │ ← your code runs here
└─────────────────────────────────────┘
       |
       v
HTTP Response sent back to client
```

Order matters — authentication must run before authorization, and routing must run before authorization (so authorization knows which endpoint was matched).

---

## Your First ASP.NET Core App

```bash
dotnet new webapi -n WebFundamentals --use-minimal-apis
cd WebFundamentals
dotnet run
```

```csharp
// Program.cs — the entire minimal API in one file
var builder = WebApplication.CreateBuilder(args);

// Add services
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

// Configure the pipeline (middleware order matters!)
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();       // serve the OpenAPI spec at /swagger/v1/swagger.json
    app.UseSwaggerUI();     // serve the Swagger UI at /swagger
}

app.UseHttpsRedirection();  // redirect http to https

// Define endpoints
app.MapGet("/", () => "Hello from ASP.NET Core!");

app.MapGet("/health", () => Results.Ok(new
{
    Status    = "Healthy",
    Timestamp = DateTime.UtcNow,
    Version   = "1.0.0"
}));

app.MapGet("/about", () => Results.Ok(new
{
    Framework   = System.Runtime.InteropServices.RuntimeInformation.FrameworkDescription,
    OS          = System.Runtime.InteropServices.RuntimeInformation.OSDescription,
    Environment = app.Environment.EnvironmentName
}));

app.Run();
```

Visit `https://localhost:5001/health` in your browser.

**Expected JSON response:**
```json
{
  "status": "Healthy",
  "timestamp": "2024-01-15T14:23:45.123Z",
  "version": "1.0.0"
}
```

---

## Exercises

### Exercise 1 — Identify the Correct HTTP Verb

For each operation, identify the correct HTTP verb and URL:

| Operation | Verb | URL |
|-----------|------|-----|
| Get all blog posts | GET | /posts |
| Get post #7 | GET | /posts/7 |
| Create a new post | POST | /posts |
| Update the title of post #7 | PATCH | /posts/7 |
| Replace post #7 entirely | PUT | /posts/7 |
| Delete post #7 | DELETE | /posts/7 |
| Get all comments for post #7 | GET | /posts/7/comments |
| Add a comment to post #7 | POST | /posts/7/comments |

---

### Exercise 2 — Match Status Codes to Scenarios

Match each scenario to the correct HTTP status code:

| Scenario | Status Code |
|----------|-------------|
| Successfully retrieved a user | 200 OK |
| Created a new order | 201 Created |
| Deleted a resource successfully (no body) | 204 No Content |
| A field in the request body is missing | 400 Bad Request |
| Requesting a protected endpoint without a token | 401 Unauthorized |
| Trying to access admin data with a user token | 403 Forbidden |
| Looking up product #999 which does not exist | 404 Not Found |
| Creating a user with an email that already exists | 409 Conflict |
| Unhandled null reference exception on the server | 500 Internal Server Error |

---

### Exercise 3 — Parse a URL

Break down the following URL into its components:

```
https://api.bookstore.com:443/api/v2/books?genre=scifi&page=3&sortBy=rating#top
```

**Answer:**
```
Scheme:       https
Host:         api.bookstore.com
Port:         443 (default for HTTPS, so it is optional here)
Path:         /api/v2/books
Query string: genre=scifi&page=3&sortBy=rating
  - genre   = scifi
  - page    = 3
  - sortBy  = rating
Fragment:     top (browser-only, not sent to server)
```

---

### Exercise 4 — Build a Request/Response Flow in ASP.NET Core

**Task:** Create an ASP.NET Core app that demonstrates correct status code usage.

```bash
dotnet new webapi -n StatusCodeDemo --use-minimal-apis
cd StatusCodeDemo
```

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();
app.UseSwagger();
app.UseSwaggerUI();

// Fake in-memory data store
var products = new Dictionary<int, Product>
{
    [1] = new Product(1, "Laptop",   999.99m),
    [2] = new Product(2, "Mouse",     29.99m),
    [3] = new Product(3, "Keyboard", 149.99m)
};
int nextId = 4;

// GET /products → 200 OK with list
app.MapGet("/products", () =>
    Results.Ok(products.Values));

// GET /products/{id} → 200 OK or 404 Not Found
app.MapGet("/products/{id}", (int id) =>
    products.TryGetValue(id, out var product)
        ? Results.Ok(product)
        : Results.NotFound(new { Message = $"Product {id} not found" }));

// POST /products → 201 Created
app.MapPost("/products", (CreateProductRequest req) =>
{
    var product = new Product(nextId++, req.Name, req.Price);
    products[product.Id] = product;
    // 201 Created with Location header pointing to the new resource
    return Results.Created($"/products/{product.Id}", product);
});

// DELETE /products/{id} → 204 No Content or 404
app.MapDelete("/products/{id}", (int id) =>
{
    if (!products.Remove(id))
        return Results.NotFound(new { Message = $"Product {id} not found" });

    return Results.NoContent();  // 204
});

app.Run();

record Product(int Id, string Name, decimal Price);
record CreateProductRequest(string Name, decimal Price);
```

Test with curl (or Swagger UI):
```bash
# GET all
curl https://localhost:5001/products

# GET one
curl https://localhost:5001/products/1

# GET non-existent (404)
curl https://localhost:5001/products/999

# POST new
curl -X POST https://localhost:5001/products \
  -H "Content-Type: application/json" \
  -d '{"name": "Monitor", "price": 399.99}'

# DELETE
curl -X DELETE https://localhost:5001/products/1
```

---

### Exercise 5 — Header Inspection

**Task:** Build an endpoint that reads and returns the headers from the incoming request.

```csharp
// Add to Program.cs
app.MapGet("/headers", (HttpRequest request) =>
{
    // Read all headers from the incoming request
    var headers = request.Headers
        .Select(h => new { Key = h.Key, Value = h.Value.ToString() })
        .OrderBy(h => h.Key)
        .ToList();

    return Results.Ok(new
    {
        Method      = request.Method,
        Path        = request.Path.Value,
        QueryString = request.QueryString.Value,
        Headers     = headers
    });
});
```

Visit `https://localhost:5001/headers` and see the headers your browser sends.

---

## Key Takeaways

- **HTTP** is the protocol browsers and apps use to communicate with servers — it is request/response based
- **HTTP methods** describe the operation: GET (read), POST (create), PUT (replace), PATCH (update), DELETE (remove)
- **Status codes** communicate the outcome: 2xx success, 4xx client error, 5xx server error
- **401** means "you are not authenticated"; **403** means "you are authenticated but not authorized"
- **URLs** have scheme, host, port, path, and query string — use query strings for filtering, not path segments
- **REST** is a set of architectural guidelines: stateless, uniform interface, resource-based URLs
- The **ASP.NET Core pipeline** is a chain of middleware — each can process the request, pass it along, or short-circuit
- Always use `Results.Created("/resource/{id}", body)` for POST success and `Results.NoContent()` for DELETE success
- **Order of middleware matters**: Exception -> HTTPS -> Routing -> Authentication -> Authorization -> Endpoint
