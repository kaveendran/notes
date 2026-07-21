# 05 — Middleware and the Request Pipeline

## What You Will Learn
- What middleware is and what the pipeline metaphor means
- All important built-in middleware and what each does
- How to write custom middleware (class-based and inline)
- Short-circuit middleware: stopping the pipeline early
- Request logging middleware from scratch
- Exception handling middleware
- Why middleware order matters (and what breaks when it is wrong)
- How to measure request duration with middleware

---

## The Real-World Analogy: An Airport Security Lane

Before you board a plane, you pass through a series of checkpoints:

1. **Ticket check** — do you have a valid ticket?
2. **Passport control** — who are you?
3. **Baggage X-ray** — what are you carrying?
4. **Body scanner** — secondary check
5. **Gate** — you finally board (reach your destination)

Each checkpoint:
- Can inspect you (read the request/response)
- Can let you through to the next checkpoint (call `next`)
- Can turn you back immediately (short-circuit — return early with a rejection)
- Can put a stamp on your documents (modify the request or response)

That is exactly how ASP.NET Core middleware works. Each piece of middleware sits in the pipeline, inspects the request, and either passes it along or stops it.

---

## The Pipeline Concept

```
                     ┌─────────────────────────────────────────────────────────┐
                     │                  ASP.NET Core Pipeline                   │
                     │                                                          │
HTTP Request         │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐  │
─────────────────────┼─>│Middleware│─>│Middleware│─>│Middleware│─>│Endpoint│  │
                     │  │    A     │  │    B     │  │    C     │  │ (your  │  │
HTTP Response        │  │          │<─│          │<─│          │<─│ code)  │  │
<────────────────────┼──└──────────┘  └──────────┘  └──────────┘  └────────┘  │
                     └─────────────────────────────────────────────────────────┘
```

The request flows inward through each middleware, reaches the endpoint, and the response flows back outward through each middleware in reverse. Each middleware can inspect and modify both the request (going in) and the response (going out).

---

## The Simplest Possible Middleware

```csharp
var builder = WebApplication.CreateBuilder(args);
var app     = builder.Build();

// app.Use adds middleware to the pipeline
// 'next' is the delegate that calls the NEXT middleware in the chain
app.Use(async (HttpContext context, RequestDelegate next) =>
{
    // CODE HERE runs BEFORE the next middleware (request going IN)
    Console.WriteLine($"[MW1] BEFORE: {context.Request.Method} {context.Request.Path}");

    // Call the next middleware
    await next(context);

    // CODE HERE runs AFTER the next middleware returns (response going OUT)
    Console.WriteLine($"[MW1] AFTER:  {context.Response.StatusCode}");
});

// Second middleware
app.Use(async (context, next) =>
{
    Console.WriteLine($"[MW2] BEFORE");
    await next(context);
    Console.WriteLine($"[MW2] AFTER");
});

// Terminal middleware — app.Run does NOT call next
app.Run(async context =>
{
    Console.WriteLine("[ENDPOINT] Processing...");
    await context.Response.WriteAsync("Hello!");
});

app.Run();
```

**Request to `/`:**
```
[MW1] BEFORE: GET /
[MW2] BEFORE
[ENDPOINT] Processing...
[MW2] AFTER
[MW1] AFTER:  200
```

This shows the request flowing IN through MW1 then MW2, reaching the endpoint, and the response flowing back OUT through MW2 then MW1.

---

## Short-Circuit Middleware

Short-circuiting means NOT calling `next` — you respond immediately and stop the pipeline.

```csharp
// API Key validation middleware that short-circuits if the key is missing/wrong
app.Use(async (context, next) =>
{
    // Only enforce API key on /api/ routes
    if (context.Request.Path.StartsWithSegments("/api"))
    {
        // Check for the API key in request headers
        if (!context.Request.Headers.TryGetValue("X-Api-Key", out var apiKey)
            || apiKey != "secret-key-123")
        {
            // SHORT-CIRCUIT: respond immediately, do NOT call next
            context.Response.StatusCode  = 401;
            context.Response.ContentType = "application/json";
            await context.Response.WriteAsync("""{"error": "Invalid or missing API key"}""");
            return;  // stop here — next middleware is NOT called
        }
    }

    await next(context);  // key is valid, continue
});
```

```
Request to /api/data without key:
  [ApiKeyMiddleware] Key missing → STOP (return 401)
  [subsequent middleware]: never reached

Request to /api/data with valid key:
  [ApiKeyMiddleware] Key valid → continue
  [subsequent middleware]: runs normally
```

---

## Built-In Middleware Reference

```csharp
var app = builder.Build();

// 1. Exception Handling — catch unhandled exceptions and show error pages/JSON
app.UseExceptionHandler("/error");       // redirects to /error on exception
// OR for APIs:
app.UseExceptionHandler(exApp =>
{
    exApp.Run(async context =>
    {
        context.Response.StatusCode = 500;
        await context.Response.WriteAsJsonAsync(new { Error = "Server error" });
    });
});

// 2. HSTS — add HTTP Strict Transport Security header (only in production)
if (!app.Environment.IsDevelopment())
{
    app.UseHsts();
}

// 3. HTTPS Redirection — redirect http:// to https://
app.UseHttpsRedirection();

// 4. Static Files — serve files from wwwroot (HTML, CSS, JS, images)
// Short-circuits for matching files (no controller needed)
app.UseStaticFiles();

// 5. Routing — match URLs to endpoints (MUST come before Auth)
app.UseRouting();

// 6. CORS — Cross-Origin Resource Sharing (allow browser requests from other domains)
app.UseCors(policy => policy
    .WithOrigins("https://myapp.com", "http://localhost:3000")
    .AllowAnyMethod()
    .AllowAnyHeader());

// 7. Rate Limiting — limit request frequency
app.UseRateLimiter();

// 8. Authentication — identify who is making the request (JWT, Cookies, etc.)
// MUST come after UseRouting() but before UseAuthorization()
app.UseAuthentication();

// 9. Authorization — check if authenticated user has permission
// MUST come after UseAuthentication()
app.UseAuthorization();

// 10. Response Compression — compress large responses with gzip/brotli
app.UseResponseCompression();

// 11. Response Caching — cache responses and serve from cache on repeat requests
app.UseResponseCaching();

// Endpoints (controllers, minimal APIs)
app.MapControllers();
app.Run();
```

### Order Matters — Classic Bug

```csharp
// BUG: Authentication after Authorization
app.UseAuthorization();   // runs BEFORE authentication — user is never identified!
app.UseAuthentication();  // too late — authorization already checked an anonymous user

// CORRECT order:
app.UseAuthentication();  // identify the user first
app.UseAuthorization();   // then check what they can access
```

---

## Writing Custom Middleware: Class-Based (Recommended)

For reusable, testable middleware, use a class.

```csharp
// Middleware/RequestTimingMiddleware.cs
public class RequestTimingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestTimingMiddleware> _logger;

    // The constructor receives RequestDelegate (next middleware) via DI
    public RequestTimingMiddleware(RequestDelegate next, ILogger<RequestTimingMiddleware> logger)
    {
        _next   = next;
        _logger = logger;
    }

    // InvokeAsync is called for every request
    public async Task InvokeAsync(HttpContext context)
    {
        var stopwatch = System.Diagnostics.Stopwatch.StartNew();

        // Call the rest of the pipeline
        await _next(context);

        stopwatch.Stop();

        // Log the request duration after the response is fully written
        _logger.LogInformation(
            "{Method} {Path} responded {StatusCode} in {ElapsedMs}ms",
            context.Request.Method,
            context.Request.Path,
            context.Response.StatusCode,
            stopwatch.ElapsedMilliseconds);

        // Also add the duration as a response header (useful for debugging)
        context.Response.Headers.TryAdd("X-Response-Time", $"{stopwatch.ElapsedMilliseconds}ms");
    }
}

// Extension method for clean use in Program.cs
public static class RequestTimingMiddlewareExtensions
{
    public static IApplicationBuilder UseRequestTiming(this IApplicationBuilder app) =>
        app.UseMiddleware<RequestTimingMiddleware>();
}
```

```csharp
// Program.cs — use it
app.UseRequestTiming();  // clean, readable
```

---

## Request Logging Middleware

```csharp
// Middleware/RequestLoggingMiddleware.cs
public class RequestLoggingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestLoggingMiddleware> _logger;

    public RequestLoggingMiddleware(RequestDelegate next, ILogger<RequestLoggingMiddleware> logger)
    {
        _next   = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        // Capture request details
        var request = context.Request;
        var method  = request.Method;
        var path    = request.Path;
        var query   = request.QueryString;
        var ip      = context.Connection.RemoteIpAddress?.ToString() ?? "unknown";
        var start   = DateTime.UtcNow;

        // Log the incoming request
        _logger.LogInformation(
            "→ {Method} {Path}{Query} from {IP} at {Time}",
            method, path, query, ip, start.ToString("HH:mm:ss.fff"));

        // Continue the pipeline
        await _next(context);

        // Log the response
        var duration = (DateTime.UtcNow - start).TotalMilliseconds;
        var status   = context.Response.StatusCode;

        // Choose log level based on status code
        if (status >= 500)
            _logger.LogError("← {Method} {Path} → {Status} in {Duration:F1}ms [ERROR]", method, path, status, duration);
        else if (status >= 400)
            _logger.LogWarning("← {Method} {Path} → {Status} in {Duration:F1}ms [CLIENT ERROR]", method, path, status, duration);
        else
            _logger.LogInformation("← {Method} {Path} → {Status} in {Duration:F1}ms", method, path, status, duration);
    }
}
```

---

## Exception Handling Middleware

```csharp
// Middleware/ExceptionHandlingMiddleware.cs
using System.Text.Json;

public class ExceptionHandlingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<ExceptionHandlingMiddleware> _logger;
    private readonly IHostEnvironment _env;

    public ExceptionHandlingMiddleware(
        RequestDelegate next,
        ILogger<ExceptionHandlingMiddleware> logger,
        IHostEnvironment env)
    {
        _next   = next;
        _logger = logger;
        _env    = env;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex,
                "Unhandled exception processing {Method} {Path}",
                context.Request.Method,
                context.Request.Path);

            await WriteErrorResponse(context, ex);
        }
    }

    private async Task WriteErrorResponse(HttpContext context, Exception ex)
    {
        // Reset the response in case partial writing already happened
        if (!context.Response.HasStarted)
        {
            context.Response.Clear();
        }

        context.Response.StatusCode  = 500;
        context.Response.ContentType = "application/problem+json";

        var response = new
        {
            type     = "https://tools.ietf.org/html/rfc7231#section-6.6.1",
            title    = "Internal Server Error",
            status   = 500,
            detail   = _env.IsDevelopment() ? ex.Message : "An unexpected error occurred.",
            traceId  = context.TraceIdentifier,
            // Only include stack trace in development
            stackTrace = _env.IsDevelopment() ? ex.StackTrace : null
        };

        var json = JsonSerializer.Serialize(response, new JsonSerializerOptions
        {
            PropertyNamingPolicy      = JsonNamingPolicy.CamelCase,
            DefaultIgnoreCondition    = System.Text.Json.Serialization.JsonIgnoreCondition.WhenWritingNull
        });

        await context.Response.WriteAsync(json);
    }
}
```

---

## Middleware That Reads the Request Body

Reading the request body in middleware requires care — the body is a stream that can only be read once.

```csharp
// Middleware that reads the body (e.g., for logging or validation)
app.Use(async (context, next) =>
{
    // Enable buffering so the body can be read multiple times
    context.Request.EnableBuffering();

    // Read the body
    using var reader = new StreamReader(
        context.Request.Body,
        leaveOpen: true  // important: do not close the stream
    );
    string body = await reader.ReadToEndAsync();

    // Reset the stream position so the actual handler can read it again
    context.Request.Body.Position = 0;

    if (!string.IsNullOrEmpty(body))
    {
        Console.WriteLine($"Request body: {body[..Math.Min(200, body.Length)]}...");
    }

    await next(context);
});
```

---

## Conditional Middleware

Apply middleware only under certain conditions.

```csharp
// Only run this middleware if we are in development
if (app.Environment.IsDevelopment())
{
    app.Use(async (context, next) =>
    {
        Console.WriteLine($"[DEV] Request: {context.Request.Method} {context.Request.Path}");
        await next(context);
    });
}

// Only apply to specific routes
app.UseWhen(
    context => context.Request.Path.StartsWithSegments("/api"),
    apiApp  =>
    {
        apiApp.Use(async (context, next) =>
        {
            Console.WriteLine("[API middleware] Running only for /api routes");
            await next(context);
        });
    }
);

// Branch the pipeline (one branch never rejoins the main pipeline)
app.Map("/admin", adminApp =>
{
    adminApp.Use(async (context, next) =>
    {
        Console.WriteLine("[Admin check] Verifying admin access");
        await next(context);
    });
    adminApp.Run(async context =>
    {
        await context.Response.WriteAsync("Admin panel");
    });
});
```

---

## Exercises

### Exercise 1 — Middleware Execution Order Demo

**Task:** Create a console that shows the exact order middleware runs.

```bash
dotnet new webapi -n MiddlewareDemo --use-minimal-apis
cd MiddlewareDemo
```

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
var app     = builder.Build();

// Middleware A
app.Use(async (context, next) =>
{
    Console.WriteLine("[A] → Entering");
    await next(context);
    Console.WriteLine("[A] ← Exiting");
});

// Middleware B
app.Use(async (context, next) =>
{
    Console.WriteLine("[B] → Entering");
    await next(context);
    Console.WriteLine("[B] ← Exiting");
});

// Middleware C
app.Use(async (context, next) =>
{
    Console.WriteLine("[C] → Entering");
    await next(context);
    Console.WriteLine("[C] ← Exiting");
});

// Terminal endpoint
app.MapGet("/", () =>
{
    Console.WriteLine("[ENDPOINT] Handling request");
    return "Response from endpoint";
});

app.Run();
```

Run and visit `/` — predict the output before looking:

**What do you think will print?**

**Answer:**
```
[A] → Entering
[B] → Entering
[C] → Entering
[ENDPOINT] Handling request
[C] ← Exiting
[B] ← Exiting
[A] ← Exiting
```

---

### Exercise 2 — Request Duration Header

**Task:** Build middleware that adds an `X-Response-Time-Ms` header to every response.

```csharp
// Add to Program.cs before all other middleware
app.Use(async (context, next) =>
{
    var sw = System.Diagnostics.Stopwatch.StartNew();

    // Attach a callback that runs just before headers are sent
    context.Response.OnStarting(() =>
    {
        sw.Stop();
        // Add the header (must be done before response is finalized)
        context.Response.Headers["X-Response-Time-Ms"] = sw.ElapsedMilliseconds.ToString();
        return Task.CompletedTask;
    });

    await next(context);
});
```

Test: the response headers should include `X-Response-Time-Ms: 5` (or similar).

---

### Exercise 3 — Maintenance Mode Middleware

**Task:** Build middleware that returns 503 Service Unavailable when a flag is set.

```csharp
// A simple in-memory flag (in production this would come from config)
var maintenanceMode = false;

app.Use(async (context, next) =>
{
    if (maintenanceMode)
    {
        context.Response.StatusCode  = 503;
        context.Response.ContentType = "application/json";
        context.Response.Headers["Retry-After"] = "3600";  // come back in 1 hour

        await context.Response.WriteAsJsonAsync(new
        {
            Status  = 503,
            Message = "The API is currently down for maintenance. Please try again later.",
            RetryAfter = "1 hour"
        });
        return;  // short-circuit — do not call next
    }

    await next(context);
});

// Admin endpoint to toggle maintenance mode
app.MapPost("/admin/maintenance/{on}", (bool on) =>
{
    maintenanceMode = on;
    return Results.Ok(new { MaintenanceMode = maintenanceMode });
});

app.MapGet("/api/data", () => Results.Ok(new { Data = "Normal response" }));
```

Test sequence:
```bash
curl http://localhost:5000/api/data                  # 200 normal
curl -X POST http://localhost:5000/admin/maintenance/true  # enable maintenance
curl http://localhost:5000/api/data                  # 503 Service Unavailable
curl -X POST http://localhost:5000/admin/maintenance/false # disable
curl http://localhost:5000/api/data                  # 200 normal again
```

---

### Exercise 4 — IP Allowlist Middleware

**Task:** Build middleware that only allows requests from specific IP addresses to /admin routes.

```csharp
public class IpAllowlistMiddleware
{
    private readonly RequestDelegate _next;
    private readonly HashSet<string> _allowedIps;

    public IpAllowlistMiddleware(RequestDelegate next, IEnumerable<string> allowedIps)
    {
        _next       = next;
        _allowedIps = new HashSet<string>(allowedIps);
    }

    public async Task InvokeAsync(HttpContext context)
    {
        // Only enforce on /admin routes
        if (context.Request.Path.StartsWithSegments("/admin"))
        {
            var remoteIp = context.Connection.RemoteIpAddress?.ToString() ?? "";

            if (!_allowedIps.Contains(remoteIp))
            {
                context.Response.StatusCode = 403;
                await context.Response.WriteAsJsonAsync(new
                {
                    Error = $"Access denied from IP: {remoteIp}"
                });
                return;
            }
        }

        await _next(context);
    }
}

// Register in Program.cs
app.UseMiddleware<IpAllowlistMiddleware>(
    new[] { "127.0.0.1", "::1", "192.168.1.100" }
);

app.MapGet("/admin/dashboard", () => "Admin only!");
app.MapGet("/api/public",      () => "Anyone can access!");
```

---

### Exercise 5 — Correlation ID Middleware

**Task:** Ensure every request gets a unique correlation ID for tracing across logs.

```csharp
public class CorrelationIdMiddleware
{
    private const string CorrelationIdHeader = "X-Correlation-Id";
    private readonly RequestDelegate _next;

    public CorrelationIdMiddleware(RequestDelegate next) { _next = next; }

    public async Task InvokeAsync(HttpContext context)
    {
        // Use the ID from the incoming header, or generate a new one
        string correlationId = context.Request.Headers.TryGetValue(CorrelationIdHeader, out var id)
            ? id.ToString()
            : Guid.NewGuid().ToString("N");

        // Store it so controllers/services can access it
        context.Items["CorrelationId"] = correlationId;

        // Echo it back in the response header so clients can track it
        context.Response.OnStarting(() =>
        {
            context.Response.Headers[CorrelationIdHeader] = correlationId;
            return Task.CompletedTask;
        });

        await _next(context);
    }
}

// Usage in Program.cs:
app.UseMiddleware<CorrelationIdMiddleware>();

app.MapGet("/api/test", (HttpContext ctx) =>
{
    var correlationId = ctx.Items["CorrelationId"]?.ToString();
    return Results.Ok(new { CorrelationId = correlationId, Message = "Request tracked!" });
});
```

---

## Key Takeaways

- Middleware is the request/response processing pipeline in ASP.NET Core — it is not optional
- Each middleware receives the `HttpContext` and a `next` delegate — call `next` to continue, skip it to short-circuit
- **Order is critical**: Exception -> HTTPS -> StaticFiles -> Routing -> CORS -> Authentication -> Authorization -> Endpoints
- `app.Use` adds middleware that calls `next`; `app.Run` adds terminal middleware that never calls `next`
- Class-based middleware is preferred for reusable, testable code; inline lambdas are fine for simple cases
- Use `context.Request.EnableBuffering()` before reading the body in middleware — the body stream can only be read once otherwise
- `context.Response.OnStarting()` is the correct place to add response headers (must be done before headers are sent)
- `app.UseWhen` applies middleware conditionally without breaking the main pipeline
- `app.Map` branches the pipeline for a specific path prefix — the branch does not rejoin
- Built-in middleware like `UseAuthentication`, `UseAuthorization`, and `UseRouting` must be added in the correct order or your app will not work as expected
