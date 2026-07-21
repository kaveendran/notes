# 06 — Authentication and Authorization

## What You Will Learn
- Authentication vs Authorization: the critical distinction
- How JWT tokens work (header, payload, signature)
- Generating JWT tokens in ASP.NET Core
- Validating JWT tokens on incoming requests
- Protecting endpoints with `[Authorize]`
- Role-based authorization: `[Authorize(Roles = "Admin")]`
- Policy-based authorization for complex rules
- Refresh tokens (concept and implementation)
- ASP.NET Core Identity overview
- Adding full JWT auth to the BookStore API

---

## The Real-World Analogy: A Concert Venue

**Authentication** is showing your ID at the door: "Who are you? Let me verify you are a real person with a valid ticket."

**Authorization** is checking your wristband after ID verification: "Your wristband says 'General Admission' — you cannot enter the VIP area."

- **JWT Token** = the wristband you receive after showing your ID
- **The wristband** contains your name, admission type, and an expiry (tonight only)
- **Each security checkpoint** (backstage, VIP lounge) reads the wristband without calling the box office again
- **Signing the wristband** prevents faking — you cannot alter it without the venue's secret stamp

---

## Authentication vs Authorization

```
Authentication:                       Authorization:
"Are you who you claim to be?"        "Are you allowed to do this?"

Process:                              Process:
  1. Client sends credentials         1. Server checks the authenticated
     (username + password)               user's claims/roles
  2. Server verifies credentials      2. Server allows or denies access
  3. Server issues a token            3. Returns 403 Forbidden if denied
  4. Client sends token on future
     requests

Status code on failure: 401           Status code on failure: 403
```

---

## What is a JWT Token?

A JWT (JSON Web Token) is a compact, self-contained token. It consists of three Base64URL-encoded parts separated by dots:

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkFsaWNlIiwicm9sZSI6IkFkbWluIiwiZXhwIjoxNzAwMDAwMDAwfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
         ^                                    ^                                                                                            ^
    HEADER                                PAYLOAD                                                                                    SIGNATURE
```

### Header

```json
{
  "alg": "HS256",  // signing algorithm (HMAC-SHA256)
  "typ": "JWT"     // token type
}
```

### Payload (Claims)

```json
{
  "sub":   "user-42",                  // subject (who this token is for)
  "name":  "Alice Johnson",            // user's name
  "email": "alice@example.com",
  "role":  "Admin",                    // role claim (used by [Authorize(Roles)])
  "iat":   1700000000,                 // issued at (Unix timestamp)
  "exp":   1700003600,                 // expiry (1 hour from issue)
  "jti":   "abc-123"                   // unique token ID
}
```

**Important:** The payload is Base64-encoded, NOT encrypted. Anyone can decode it and read the claims. Never put passwords or sensitive data in a JWT payload.

### Signature

```
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secretKey
)
```

The signature is a cryptographic hash of the header and payload using a secret key. If anyone tampers with the payload, the signature will not match and the server rejects the token.

---

## Project Setup

```bash
dotnet new webapi -n JwtAuthDemo
cd JwtAuthDemo
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add package System.IdentityModel.Tokens.Jwt
```

---

## Configuring JWT Authentication

```csharp
// appsettings.json — store JWT configuration
{
  "Jwt": {
    "Key":       "this-is-a-super-secret-key-at-least-32-chars-long",
    "Issuer":    "https://api.myapp.com",
    "Audience":  "https://myapp.com",
    "ExpiryHours": 1
  }
}
```

```csharp
// Program.cs
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;
using System.Text;

var builder = WebApplication.CreateBuilder(args);

// Read JWT settings from configuration
var jwtConfig = builder.Configuration.GetSection("Jwt");
var key       = Encoding.UTF8.GetBytes(jwtConfig["Key"]!);

// Register JWT authentication
builder.Services
    .AddAuthentication(options =>
    {
        // JWT is the default authentication scheme
        options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
        options.DefaultChallengeScheme    = JwtBearerDefaults.AuthenticationScheme;
    })
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer           = true,
            ValidateAudience         = true,
            ValidateLifetime         = true,   // reject expired tokens
            ValidateIssuerSigningKey = true,   // verify the signature

            ValidIssuer      = jwtConfig["Issuer"],
            ValidAudience    = jwtConfig["Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(key),

            // Reduce clock skew tolerance (default is 5 minutes)
            ClockSkew = TimeSpan.Zero
        };

        // Optional: log token validation failures for debugging
        options.Events = new JwtBearerEvents
        {
            OnAuthenticationFailed = context =>
            {
                Console.WriteLine($"Auth failed: {context.Exception.Message}");
                return Task.CompletedTask;
            },
            OnTokenValidated = context =>
            {
                Console.WriteLine($"Token validated for: {context.Principal?.Identity?.Name}");
                return Task.CompletedTask;
            }
        };
    });

builder.Services.AddAuthorization();

var app = builder.Build();
app.UseAuthentication();  // MUST come before UseAuthorization
app.UseAuthorization();
app.MapControllers();
app.Run();
```

---

## Generating JWT Tokens

```csharp
// Services/TokenService.cs
using Microsoft.IdentityModel.Tokens;
using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;
using System.Text;

public interface ITokenService
{
    string GenerateToken(UserDto user);
}

public class TokenService : ITokenService
{
    private readonly IConfiguration _config;

    public TokenService(IConfiguration config) { _config = config; }

    public string GenerateToken(UserDto user)
    {
        var key         = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_config["Jwt:Key"]!));
        var credentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);
        var expiry      = DateTime.UtcNow.AddHours(double.Parse(_config["Jwt:ExpiryHours"] ?? "1"));

        // Claims are key-value pairs stored in the token
        var claims = new List<Claim>
        {
            // Standard claims
            new Claim(JwtRegisteredClaimNames.Sub,   user.Id.ToString()),  // subject
            new Claim(JwtRegisteredClaimNames.Email, user.Email),
            new Claim(JwtRegisteredClaimNames.Name,  user.Name),
            new Claim(JwtRegisteredClaimNames.Jti,   Guid.NewGuid().ToString()),  // unique token ID

            // Custom claims
            new Claim(ClaimTypes.NameIdentifier, user.Id.ToString()),
            new Claim(ClaimTypes.Email,          user.Email),

            // Roles — multiple claims with same type for multiple roles
            new Claim(ClaimTypes.Role, user.Role)  // "Admin", "Editor", "Viewer"
        };

        // Create the token
        var token = new JwtSecurityToken(
            issuer:             _config["Jwt:Issuer"],
            audience:           _config["Jwt:Audience"],
            claims:             claims,
            notBefore:          DateTime.UtcNow,  // token valid from now
            expires:            expiry,
            signingCredentials: credentials
        );

        // Serialize to string (the eyJhbGci... format)
        return new JwtSecurityTokenHandler().WriteToken(token);
    }
}
```

---

## Authentication Controller: Login Endpoint

```csharp
// Controllers/AuthController.cs
using Microsoft.AspNetCore.Mvc;

public record LoginRequest(string Email, string Password);
public record LoginResponse(string Token, DateTime ExpiresAt, string UserName);
public record UserDto(int Id, string Name, string Email, string Role);

[ApiController]
[Route("api/auth")]
public class AuthController : ControllerBase
{
    private readonly ITokenService _tokenService;

    // Hard-coded users for demo — use a database in production
    private static readonly List<(int Id, string Name, string Email, string Password, string Role)> Users = new()
    {
        (1, "Alice Johnson", "alice@example.com", "password123", "Admin"),
        (2, "Bob Smith",     "bob@example.com",   "password456", "Editor"),
        (3, "Carol White",   "carol@example.com", "password789", "Viewer")
    };

    public AuthController(ITokenService tokenService)
    {
        _tokenService = tokenService;
    }

    /// <summary>Login and receive a JWT token</summary>
    [HttpPost("login")]
    [ProducesResponseType(typeof(LoginResponse), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    public IActionResult Login([FromBody] LoginRequest request)
    {
        // Find user by email
        var user = Users.FirstOrDefault(u =>
            u.Email.Equals(request.Email, StringComparison.OrdinalIgnoreCase));

        // IMPORTANT: Always compare passwords using constant-time comparison
        // In production: use BCrypt, Argon2, or ASP.NET Core Identity
        if (user == default || user.Password != request.Password)
        {
            // Same error message for both "user not found" and "wrong password"
            // This prevents attackers from learning which emails exist
            return Unauthorized(new { Message = "Invalid email or password." });
        }

        var dto   = new UserDto(user.Id, user.Name, user.Email, user.Role);
        var token = _tokenService.GenerateToken(dto);
        var expiry = DateTime.UtcNow.AddHours(1);

        return Ok(new LoginResponse(token, expiry, user.Name));
    }

    /// <summary>Get the current user's profile (requires authentication)</summary>
    [HttpGet("me")]
    [Authorize]  // this endpoint requires a valid JWT
    [ProducesResponseType(typeof(object), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    public IActionResult GetCurrentUser()
    {
        // User.Claims are populated from the JWT token
        var userId = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        var email  = User.FindFirst(ClaimTypes.Email)?.Value;
        var name   = User.FindFirst(ClaimTypes.Name)?.Value ?? User.Identity?.Name;
        var role   = User.FindFirst(ClaimTypes.Role)?.Value;

        return Ok(new
        {
            Id    = userId,
            Name  = name,
            Email = email,
            Role  = role
        });
    }
}
```

---

## Protecting Endpoints with [Authorize]

```csharp
// Controllers/BooksController.cs (extended with authorization)

[ApiController]
[Route("api/books")]
[Authorize]  // ALL actions in this controller require authentication
public class BooksController : ControllerBase
{
    // GET /api/books — any authenticated user can list books
    [HttpGet]
    public IActionResult GetAll() => Ok("List of books (authenticated users only)");

    // GET /api/books/{id} — any authenticated user
    [HttpGet("{id}")]
    public IActionResult GetById(int id) => Ok($"Book {id}");

    // POST /api/books — only Admin or Editor roles
    [HttpPost]
    [Authorize(Roles = "Admin,Editor")]
    public IActionResult Create([FromBody] object dto) => Ok("Book created by admin/editor");

    // DELETE /api/books/{id} — only Admin role
    [HttpDelete("{id}")]
    [Authorize(Roles = "Admin")]
    public IActionResult Delete(int id) => NoContent();

    // GET /api/books/public — anyone, no auth needed (overrides the controller-level [Authorize])
    [HttpGet("public")]
    [AllowAnonymous]  // override the controller-level [Authorize]
    public IActionResult GetPublic() => Ok("Anyone can see this!");
}
```

---

## Policy-Based Authorization

Policies let you express complex authorization rules.

```csharp
// Program.cs — define policies
builder.Services.AddAuthorization(options =>
{
    // Policy: user must be authenticated
    options.AddPolicy("AuthenticatedUsers", policy =>
        policy.RequireAuthenticatedUser());

    // Policy: user must have Admin role
    options.AddPolicy("AdminOnly", policy =>
        policy.RequireRole("Admin"));

    // Policy: user must have specific claim
    options.AddPolicy("PremiumSubscriber", policy =>
        policy.RequireClaim("subscription", "premium"));

    // Policy: user must have one of these roles AND a specific claim
    options.AddPolicy("SeniorEditor", policy =>
    {
        policy.RequireRole("Admin", "Editor");
        policy.RequireClaim("experience", "senior");
    });

    // Policy with custom requirement
    options.AddPolicy("Over18", policy =>
        policy.Requirements.Add(new MinimumAgeRequirement(18)));
});
```

```csharp
// Custom authorization requirement
public class MinimumAgeRequirement : IAuthorizationRequirement
{
    public int MinimumAge { get; }
    public MinimumAgeRequirement(int minimumAge) { MinimumAge = minimumAge; }
}

// Handler for the requirement
public class MinimumAgeHandler : AuthorizationHandler<MinimumAgeRequirement>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        MinimumAgeRequirement requirement)
    {
        // Look for age claim in the JWT
        var ageClaim = context.User.FindFirst("age");

        if (ageClaim != null && int.TryParse(ageClaim.Value, out int age))
        {
            if (age >= requirement.MinimumAge)
            {
                context.Succeed(requirement);  // authorization passes
            }
        }

        return Task.CompletedTask;
    }
}

// Register the handler
builder.Services.AddSingleton<IAuthorizationHandler, MinimumAgeHandler>();
```

```csharp
// Using policies on endpoints:
[Authorize(Policy = "AdminOnly")]
[HttpDelete("{id}")]
public IActionResult Delete(int id) => NoContent();

// In Minimal APIs:
app.MapDelete("/api/books/{id}", (int id) => Results.NoContent())
   .RequireAuthorization("AdminOnly");
```

---

## Reading User Claims in Controllers

```csharp
[Authorize]
[HttpGet("my-orders")]
public IActionResult GetMyOrders()
{
    // User.Identity.Name = the "name" claim from the JWT
    string? name = User.Identity?.Name;

    // Find a specific claim by type
    string? userId = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
    string? email  = User.FindFirst(ClaimTypes.Email)?.Value;
    string? role   = User.FindFirst(ClaimTypes.Role)?.Value;

    // Check role
    bool isAdmin = User.IsInRole("Admin");

    // Get all claims (useful for debugging)
    var allClaims = User.Claims.Select(c => new { c.Type, c.Value });

    return Ok(new
    {
        UserId    = userId,
        Name      = name,
        Email     = email,
        Role      = role,
        IsAdmin   = isAdmin,
        AllClaims = allClaims
    });
}
```

---

## Refresh Tokens: The Concept

JWT tokens are short-lived (typically 15–60 minutes). Refresh tokens allow users to get a new JWT without logging in again.

```
Client                          Server
  |                               |
  |── POST /auth/login ──────────>|
  |                               | → validate credentials
  |<── { accessToken (15min),     |
  |     refreshToken (7 days) } ──|
  |                               |
  |── GET /api/data ─────────────>| (with accessToken in header)
  |<── 200 OK ────────────────────|
  |                               |
  |  ... 15 minutes pass ...      |
  |                               |
  |── GET /api/data ─────────────>| (expired accessToken)
  |<── 401 Unauthorized ──────────|
  |                               |
  |── POST /auth/refresh ────────>| (with refreshToken)
  |                               | → validate refresh token
  |<── { new accessToken (15min), |
  |     same or new refreshToken }|
  |                               |
  |── GET /api/data ─────────────>| (new accessToken)
  |<── 200 OK ────────────────────|
```

```csharp
// Simplified refresh token implementation
public class RefreshTokenService
{
    // In production: store in database
    private readonly Dictionary<string, (string UserId, DateTime Expiry)> _tokens = new();

    public string GenerateRefreshToken(string userId)
    {
        var token  = Convert.ToBase64String(System.Security.Cryptography.RandomNumberGenerator.GetBytes(64));
        var expiry = DateTime.UtcNow.AddDays(7);
        _tokens[token] = (userId, expiry);
        return token;
    }

    public (bool IsValid, string? UserId) ValidateRefreshToken(string token)
    {
        if (!_tokens.TryGetValue(token, out var data))
            return (false, null);

        if (data.Expiry < DateTime.UtcNow)
        {
            _tokens.Remove(token);  // expired, clean up
            return (false, null);
        }

        return (true, data.UserId);
    }

    public void RevokeRefreshToken(string token) => _tokens.Remove(token);
}

// Refresh endpoint in AuthController
[HttpPost("refresh")]
public IActionResult Refresh([FromBody] string refreshToken)
{
    var (isValid, userId) = _refreshTokenService.ValidateRefreshToken(refreshToken);

    if (!isValid || userId == null)
        return Unauthorized(new { Message = "Invalid or expired refresh token." });

    // Rotate: issue a new refresh token and revoke the old one
    _refreshTokenService.RevokeRefreshToken(refreshToken);
    var newRefreshToken = _refreshTokenService.GenerateRefreshToken(userId);

    // Find the user (from userId) and generate a new JWT
    var user         = GetUserById(int.Parse(userId));
    var newAccessToken = _tokenService.GenerateToken(user);

    return Ok(new
    {
        AccessToken  = newAccessToken,
        RefreshToken = newRefreshToken,
        ExpiresAt    = DateTime.UtcNow.AddHours(1)
    });
}
```

---

## ASP.NET Core Identity Overview

ASP.NET Core Identity is a full membership system. Use it when you need:

- User registration with email confirmation
- Password hashing (BCrypt-based)
- Password reset flows
- Two-factor authentication
- Social login (Google, Facebook)
- Role management UI

```bash
# Add Identity to an existing project
dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
```

```csharp
// When to use Identity vs custom JWT:
//
// Use ASP.NET Core Identity when:
//   - Building a traditional web app with user registration
//   - You need all the membership features out of the box
//   - You have a single-server/single-app scenario
//
// Use custom JWT (as in this file) when:
//   - Building a stateless API for mobile/SPA frontends
//   - Microservices that share tokens across services
//   - You want full control over the token content and lifetime
//   - You are learning how auth works (custom JWT teaches the fundamentals)
```

---

## Complete JWT Auth Integration: BookStore API

Adding JWT to the BookStore API from the previous file:

```bash
cd BookStoreApi
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add package System.IdentityModel.Tokens.Jwt
```

```csharp
// Add to Program.cs:
var jwtKey = builder.Configuration["Jwt:Key"]
    ?? throw new InvalidOperationException("JWT key not configured");

builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuerSigningKey = true,
            IssuerSigningKey         = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(jwtKey)),
            ValidateIssuer           = false,  // simplified for demo
            ValidateAudience         = false,
            ClockSkew                = TimeSpan.Zero
        };
    });

builder.Services.AddAuthorization();
builder.Services.AddSingleton<ITokenService, TokenService>();

// In the pipeline:
app.UseAuthentication();
app.UseAuthorization();
```

```csharp
// Updated BooksController:
[ApiController]
[Route("api/books")]
[Authorize]  // all endpoints require auth by default
public class BooksController : ControllerBase
{
    // GET: anyone authenticated
    [HttpGet]
    [AllowAnonymous]  // public catalog
    public IActionResult GetAll([FromQuery] BookQueryParams query) { /* ... */ }

    // POST: only Admin or Editor
    [HttpPost]
    [Authorize(Roles = "Admin,Editor")]
    public IActionResult Create([FromBody] CreateBookDto dto) { /* ... */ }

    // PUT: only Admin or Editor
    [HttpPut("{id}")]
    [Authorize(Roles = "Admin,Editor")]
    public IActionResult Update(int id, [FromBody] UpdateBookDto dto) { /* ... */ }

    // DELETE: only Admin
    [HttpDelete("{id}")]
    [Authorize(Roles = "Admin")]
    public IActionResult Delete(int id) { /* ... */ }
}
```

---

## Exercises

### Exercise 1 — Run the Full Login Flow

```bash
dotnet new webapi -n JwtDemo
cd JwtDemo
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add package System.IdentityModel.Tokens.Jwt
```

Implement the AuthController and TokenService from this file, then test:

```bash
# Step 1: Login as alice (Admin)
curl -s -X POST https://localhost:5001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","password":"password123"}' | jq .

# Copy the token from the response

# Step 2: Access protected endpoint with the token
curl -s https://localhost:5001/api/auth/me \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" | jq .

# Step 3: Try without the token — should get 401
curl -s https://localhost:5001/api/auth/me | jq .

# Step 4: Login as bob (Editor) and try Admin-only endpoint
curl -s -X POST https://localhost:5001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"bob@example.com","password":"password456"}' | jq .

# Bob's token cannot delete books (requires Admin)
curl -s -X DELETE https://localhost:5001/api/books/1 \
  -H "Authorization: Bearer BOB_TOKEN" | jq .  # expect 403
```

**Expected login response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresAt": "2024-01-15T15:23:45Z",
  "userName": "Alice Johnson"
}
```

---

### Exercise 2 — Decode a JWT Manually

**Task:** Decode the JWT from Exercise 1 without the secret key.

```csharp
// The payload is Base64URL encoded — decode it to read the claims
string token   = "eyJhbGci..."; // paste your token here
string payload = token.Split('.')[1];

// Base64URL uses - instead of + and _ instead of / with no padding
int padding = payload.Length % 4;
if (padding != 0) payload += new string('=', 4 - padding);
payload = payload.Replace('-', '+').Replace('_', '/');

string decoded = System.Text.Encoding.UTF8.GetString(Convert.FromBase64String(payload));
Console.WriteLine(decoded);
```

**What do you think you will see?**

**Answer:** The entire payload JSON including user ID, name, email, role, and expiry — readable by anyone who has the token. This is why you must never put secrets (passwords, credit card numbers) in JWT claims.

---

### Exercise 3 — Add a Policy for Editors and Above

**Task:** Create an "EditorOrAbove" policy that allows Editor and Admin roles.

```csharp
// Program.cs
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("EditorOrAbove", policy =>
        policy.RequireRole("Admin", "Editor"));

    options.AddPolicy("ViewerOrAbove", policy =>
        policy.RequireRole("Admin", "Editor", "Viewer"));
});

// Controller
[Authorize(Policy = "EditorOrAbove")]
[HttpPost]
public IActionResult Create([FromBody] object dto)
{
    var role = User.FindFirst(ClaimTypes.Role)?.Value;
    return Ok(new { Message = $"Created by {role}" });
}
```

Test with alice (Admin) — should succeed.
Test with carol (Viewer) — should fail with 403.

---

### Exercise 4 — Token Expiry Test

**Task:** Generate a token that expires in 10 seconds and observe the 401 response.

```csharp
// In TokenService.GenerateToken, change the expiry for testing:
var expiry = DateTime.UtcNow.AddSeconds(10);  // 10 second token

// In Program.cs, set ClockSkew to zero:
ClockSkew = TimeSpan.Zero  // important: no tolerance
```

```bash
# Login and get token
TOKEN=$(curl -s -X POST https://localhost:5001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","password":"password123"}' | jq -r .token)

# Immediately access — should succeed
curl -s https://localhost:5001/api/auth/me \
  -H "Authorization: Bearer $TOKEN" | jq .message

# Wait 15 seconds
sleep 15

# Try again — token is now expired, should get 401
curl -s https://localhost:5001/api/auth/me \
  -H "Authorization: Bearer $TOKEN" | jq .
```

**Expected second response:**
```json
{
  "status": 401,
  "title": "Unauthorized",
  "detail": "The token has expired."
}
```

---

### Exercise 5 — Add Claims to the Token

**Task:** Add a custom `department` claim and create a policy that requires it.

```csharp
// In GenerateToken, add:
new Claim("department", user.Department ?? "general"),

// Policy:
options.AddPolicy("EngineeringOnly", policy =>
    policy.RequireClaim("department", "engineering"));

// Endpoint:
[Authorize(Policy = "EngineeringOnly")]
[HttpGet("engineering/secret")]
public IActionResult EngineeringSecret() =>
    Ok(new { Secret = "The answer is 42" });
```

---

## Key Takeaways

- **Authentication** (401) answers "who are you?"; **authorization** (403) answers "what can you do?"
- A **JWT** has three parts: header (algorithm), payload (claims), signature (tamper-proof hash)
- The **payload is readable by anyone** — never store passwords or sensitive data in JWT claims
- The **signature** verifies the token was not tampered with — it requires the secret key to verify
- Add `UseAuthentication()` before `UseAuthorization()` in the pipeline — order is mandatory
- `[Authorize]` on a controller protects all actions; `[AllowAnonymous]` overrides it for specific actions
- `[Authorize(Roles = "Admin")]` restricts to a role; `[Authorize(Policy = "PolicyName")]` uses a named policy
- `User.FindFirst(ClaimTypes.NameIdentifier)` reads claims from the current user's token inside a controller
- **Refresh tokens** are long-lived opaque tokens that exchange for new JWT access tokens when they expire
- Use **ASP.NET Core Identity** for full membership systems; use custom JWT for stateless APIs and microservices
- Always use constant-time password comparison and hash passwords (BCrypt/Argon2) — never compare plain text passwords
