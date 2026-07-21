# 04 — HttpClient: Calling External APIs

## What You Will Learn
- What HTTP is and how the request/response cycle works
- How to use `HttpClient` to make GET, POST, PUT, and DELETE requests
- Why you should never `new HttpClient()` inside a loop or method
- How to use `IHttpClientFactory` the correct way
- How to deserialize JSON responses into C# objects
- How to send JSON in a request body
- How to set headers and authentication tokens
- How to build a clean, reusable API client class

---

## The Real-World Analogy: Ordering from a Restaurant

Imagine calling a restaurant for a takeout order:

- **You** are your C# application
- **The restaurant** is the external API (e.g., a weather API, payment gateway, database service)
- **The phone call** is the HTTP request
- **What you say** (your order) is the request body
- **The restaurant's response** ("Your order will be ready in 20 minutes") is the HTTP response
- **The menu** defines what you can order — this is the API contract

When you hang up and call again, you open a new phone connection (TCP connection). Opening connections is expensive. `HttpClient` is designed to be reused so you keep the same "phone line" open — that is why you should not create a new `HttpClient` every time you make a request.

---

## What is HTTP?

HTTP (HyperText Transfer Protocol) is the language computers use to communicate over the web.

Every HTTP interaction has two parts:

**Request** (what you send):
```
GET /users/42 HTTP/1.1
Host: api.example.com
Accept: application/json
Authorization: Bearer eyJhbGci...
```

**Response** (what you get back):
```
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 127

{"id":42,"name":"Alice","email":"alice@example.com"}
```

The most common HTTP methods:
- `GET` — fetch data (read-only, no body)
- `POST` — create new data (has a body)
- `PUT` — replace entire resource (has a body)
- `PATCH` — update part of a resource (has a body)
- `DELETE` — remove a resource (no body)

---

## Your First HttpClient Request

```bash
dotnet new console -n HttpClientDemo
cd HttpClientDemo
```

We will use [JSONPlaceholder](https://jsonplaceholder.typicode.com) — a free fake REST API for testing.

```csharp
// Program.cs
using System.Net.Http;
using System.Text.Json;

// Create HttpClient — for simple scripts this is fine
// For production apps, use IHttpClientFactory (covered later)
using var client = new HttpClient();

// Set the base URL so you only write relative paths in requests
client.BaseAddress = new Uri("https://jsonplaceholder.typicode.com/");

// Make a GET request
// GetAsync returns a Task<HttpResponseMessage>
HttpResponseMessage response = await client.GetAsync("posts/1");

// Always check the status code
Console.WriteLine($"Status: {response.StatusCode}");  // OK

// Read the response body as a string
string body = await response.Content.ReadAsStringAsync();
Console.WriteLine(body);
```

**Expected output:**
```
Status: OK
{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat provident...",
  "body": "quia et suscipit..."
}
```

---

## Deserializing JSON Responses

Instead of working with raw JSON strings, deserialize into typed C# objects.

```csharp
using System.Net.Http;
using System.Net.Http.Json;  // extension methods: GetFromJsonAsync, PostAsJsonAsync, etc.
using System.Text.Json;

// Model matching the JSONPlaceholder /posts endpoint
public record Post(
    int    UserId,
    int    Id,
    string Title,
    string Body
);

using var client = new HttpClient
{
    BaseAddress = new Uri("https://jsonplaceholder.typicode.com/")
};

var options = new JsonSerializerOptions { PropertyNameCaseInsensitive = true };

// GetFromJsonAsync deserializes the response body automatically
// This is the preferred approach — fewer lines, same result
Post? post = await client.GetFromJsonAsync<Post>("posts/1", options);

if (post != null)
{
    Console.WriteLine($"Post #{post.Id} by User #{post.UserId}");
    Console.WriteLine($"Title: {post.Title}");
    Console.WriteLine($"Body:  {post.Body[..50]}...");  // first 50 chars
}

// Fetch all posts (returns an array)
List<Post>? allPosts = await client.GetFromJsonAsync<List<Post>>("posts", options);
Console.WriteLine($"\nTotal posts: {allPosts?.Count}");

// Filter locally
var userOnePosts = allPosts?.Where(p => p.UserId == 1).ToList();
Console.WriteLine($"Posts by user 1: {userOnePosts?.Count}");
```

**Expected output:**
```
Post #1 by User #1
Title: sunt aut facere repellat provident occaecati excepturi optio reprehenderit
Body:  quia et suscipit\nsuscipit recusandae consequuntur...

Total posts: 100
Posts by user 1: 10
```

---

## POST: Sending Data to an API

```csharp
using System.Net.Http;
using System.Net.Http.Json;

public record CreatePostRequest(int UserId, string Title, string Body);
public record CreatedPost(int Id, int UserId, string Title, string Body);

using var client = new HttpClient
{
    BaseAddress = new Uri("https://jsonplaceholder.typicode.com/")
};

// Build the request body
var newPost = new CreatePostRequest(
    UserId: 1,
    Title:  "My First Post",
    Body:   "This is the content of my post."
);

// PostAsJsonAsync serializes the object to JSON and sends it
// The response contains the created resource (with its new ID)
HttpResponseMessage response = await client.PostAsJsonAsync("posts", newPost);

// 201 Created is the expected success status for POST
response.EnsureSuccessStatusCode();  // throws if not 2xx

Console.WriteLine($"Status: {response.StatusCode}");  // Created

CreatedPost? created = await response.Content.ReadFromJsonAsync<CreatedPost>();
Console.WriteLine($"Created post with ID: {created?.Id}");
Console.WriteLine($"Title: {created?.Title}");
```

**Expected output:**
```
Status: Created
Created post with ID: 101
Title: My First Post
```

---

## PUT: Replacing a Resource

```csharp
var updatedPost = new CreatePostRequest(
    UserId: 1,
    Title:  "Updated Title",
    Body:   "This content has been updated."
);

// PutAsJsonAsync sends a PUT request with JSON body
HttpResponseMessage putResponse = await client.PutAsJsonAsync("posts/1", updatedPost);
putResponse.EnsureSuccessStatusCode();

var result = await putResponse.Content.ReadFromJsonAsync<CreatedPost>();
Console.WriteLine($"Updated: {result?.Title}");
```

---

## DELETE: Removing a Resource

```csharp
// DELETE is simple — no request body needed
HttpResponseMessage deleteResponse = await client.DeleteAsync("posts/1");

if (deleteResponse.IsSuccessStatusCode)
{
    Console.WriteLine("Post deleted successfully.");
}
else
{
    Console.WriteLine($"Delete failed: {deleteResponse.StatusCode}");
}
```

---

## Reading Response Headers and Status Codes

```csharp
using var client = new HttpClient { BaseAddress = new Uri("https://jsonplaceholder.typicode.com/") };

HttpResponseMessage response = await client.GetAsync("posts/1");

// Status code as integer
int statusCode = (int)response.StatusCode;
Console.WriteLine($"Status: {statusCode} {response.StatusCode}");  // 200 OK

// Check specific status conditions
if (response.IsSuccessStatusCode)         // 200-299
    Console.WriteLine("Request succeeded");

if (response.StatusCode == System.Net.HttpStatusCode.NotFound)  // 404
    Console.WriteLine("Resource not found");

// Read response headers
Console.WriteLine($"Content-Type: {response.Content.Headers.ContentType}");
Console.WriteLine($"Content-Length: {response.Content.Headers.ContentLength ?? -1}");

foreach (var header in response.Headers)
{
    Console.WriteLine($"Header: {header.Key} = {string.Join(", ", header.Value)}");
}
```

---

## Setting Request Headers

Headers carry metadata about the request — authentication tokens, content type expectations, custom identifiers.

```csharp
using var client = new HttpClient();

// DefaultRequestHeaders apply to EVERY request this client makes
client.DefaultRequestHeaders.Add("X-Api-Key", "your-api-key-here");
client.DefaultRequestHeaders.Add("User-Agent", "MyApp/1.0");

// For bearer token auth (JWT):
string token = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...";
client.DefaultRequestHeaders.Authorization =
    new System.Net.Http.Headers.AuthenticationHeaderValue("Bearer", token);

// Make a request — all default headers are sent automatically
var response = await client.GetAsync("https://api.example.com/protected-data");
```

```csharp
// For a one-time header on a specific request, use HttpRequestMessage
var request = new HttpRequestMessage(HttpMethod.Get, "https://api.example.com/data");
request.Headers.Add("X-Request-Id", Guid.NewGuid().ToString());
request.Headers.Add("Accept", "application/json");

using var client = new HttpClient();
var response = await client.SendAsync(request);
```

---

## The HttpClient Lifetime Problem

**This is one of the most important things to understand about HttpClient.**

```csharp
// BAD — DO NOT DO THIS in loops or web request handlers
for (int i = 0; i < 100; i++)
{
    using var client = new HttpClient();  // creates + disposes 100 TCP connections
    await client.GetAsync("https://api.example.com/data");
}
// This exhausts socket connections and can cause "Only one usage of each socket address
// is normally permitted" errors (socket exhaustion)
```

**Why this happens:** Even after `HttpClient` is disposed, the underlying TCP socket stays in `TIME_WAIT` state for ~4 minutes (an OS-level safety feature). Creating thousands of these quickly runs out of available sockets.

### Solution 1: Static or Singleton HttpClient

```csharp
// BETTER — share one HttpClient across the application
// This is safe because HttpClient is thread-safe for concurrent requests
public class WeatherService
{
    // Static: created once, shared across all instances
    private static readonly HttpClient _client = new HttpClient
    {
        BaseAddress = new Uri("https://api.weather.com/"),
        Timeout     = TimeSpan.FromSeconds(30)
    };

    public async Task<string> GetTemperatureAsync(string city)
    {
        return await _client.GetStringAsync($"temperature?city={city}");
    }
}
```

### Solution 2: IHttpClientFactory (Best Practice for ASP.NET Core)

`IHttpClientFactory` manages a pool of `HttpMessageHandler` objects. It creates new `HttpClient` instances on request but reuses the underlying connections.

```bash
dotnet new webapi -n HttpClientFactoryDemo
cd HttpClientFactoryDemo
```

```csharp
// Program.cs — register the factory
var builder = WebApplication.CreateBuilder(args);

// Register a named client
builder.Services.AddHttpClient("JsonPlaceholder", client =>
{
    client.BaseAddress = new Uri("https://jsonplaceholder.typicode.com/");
    client.Timeout     = TimeSpan.FromSeconds(30);
    client.DefaultRequestHeaders.Add("Accept", "application/json");
});

// Register a typed client (cleaner approach)
builder.Services.AddHttpClient<PostService>(client =>
{
    client.BaseAddress = new Uri("https://jsonplaceholder.typicode.com/");
    client.Timeout     = TimeSpan.FromSeconds(30);
});

var app = builder.Build();
app.MapGet("/posts/{id}", async (int id, PostService service) =>
    await service.GetPostAsync(id));

app.Run();
```

```csharp
// PostService.cs — the typed client
public class PostService
{
    private readonly HttpClient _client;

    // The factory injects a pre-configured HttpClient
    public PostService(HttpClient client)
    {
        _client = client;
    }

    public async Task<Post?> GetPostAsync(int id)
    {
        return await _client.GetFromJsonAsync<Post>($"posts/{id}",
            new JsonSerializerOptions { PropertyNameCaseInsensitive = true });
    }

    public async Task<List<Post>?> GetAllPostsAsync()
    {
        return await _client.GetFromJsonAsync<List<Post>>("posts",
            new JsonSerializerOptions { PropertyNameCaseInsensitive = true });
    }

    public async Task<Post?> CreatePostAsync(CreatePostRequest request)
    {
        var response = await _client.PostAsJsonAsync("posts", request);
        response.EnsureSuccessStatusCode();
        return await response.Content.ReadFromJsonAsync<Post>();
    }
}
```

---

## Handling Errors Gracefully

```csharp
static async Task<T?> SafeGetAsync<T>(HttpClient client, string url)
    where T : class
{
    try
    {
        HttpResponseMessage response = await client.GetAsync(url);

        return response.StatusCode switch
        {
            // 200 OK — read and return the body
            System.Net.HttpStatusCode.OK =>
                await response.Content.ReadFromJsonAsync<T>(),

            // 404 Not Found — the resource does not exist
            System.Net.HttpStatusCode.NotFound => null,

            // 429 Too Many Requests — we are being rate-limited
            System.Net.HttpStatusCode.TooManyRequests =>
                throw new Exception("Rate limit hit. Try again later."),

            // 401 Unauthorized
            System.Net.HttpStatusCode.Unauthorized =>
                throw new UnauthorizedAccessException("Invalid or missing token."),

            // Anything else unexpected
            _ => throw new HttpRequestException(
                $"Unexpected status: {(int)response.StatusCode} {response.StatusCode}")
        };
    }
    catch (HttpRequestException ex)
    {
        Console.WriteLine($"Network error: {ex.Message}");
        return null;
    }
    catch (TaskCanceledException)
    {
        Console.WriteLine("Request timed out.");
        return null;
    }
}
```

---

## Exercises

### Exercise 1 — Fetch a Single Post and Display It

**Task:** Use JSONPlaceholder to fetch post #5 and display it nicely.

```bash
dotnet new console -n HttpDemo
cd HttpDemo
```

```csharp
using System.Net.Http;
using System.Net.Http.Json;
using System.Text.Json;

record Post(int UserId, int Id, string Title, string Body);

using var client = new HttpClient
{
    BaseAddress = new Uri("https://jsonplaceholder.typicode.com/"),
    Timeout     = TimeSpan.FromSeconds(15)
};

var options = new JsonSerializerOptions { PropertyNameCaseInsensitive = true };

Post? post = await client.GetFromJsonAsync<Post>("posts/5", options);

if (post != null)
{
    Console.WriteLine($"Post #{post.Id}");
    Console.WriteLine($"Author (UserId): {post.UserId}");
    Console.WriteLine($"Title: {post.Title}");
    Console.WriteLine($"Body:");
    Console.WriteLine(post.Body);
}
```

**Expected output:**
```
Post #5
Author (UserId): 1
Title: nesciunt quas odio
Body:
repudiandae veniam quaerat sunt sed
alias aut fugiat sit autem sed est
voluptatem omnis possimus esse voluptatibus quis
est aut tenetur dolor neque
```

---

### Exercise 2 — Fetch All Users and Their Posts

**Task:** Fetch all users, then for each user fetch their posts and display a summary.

```csharp
record User(int Id, string Name, string Email, string Username);
record Post(int UserId, int Id, string Title, string Body);

using var client = new HttpClient { BaseAddress = new Uri("https://jsonplaceholder.typicode.com/") };
var options = new JsonSerializerOptions { PropertyNameCaseInsensitive = true };

// Fetch users and all posts in parallel (faster than sequential)
var usersTask = client.GetFromJsonAsync<List<User>>("users", options);
var postsTask = client.GetFromJsonAsync<List<Post>>("posts", options);

await Task.WhenAll(usersTask, postsTask);  // wait for both to complete

List<User>? users = await usersTask;
List<Post>? posts = await postsTask;

if (users == null || posts == null) return;

Console.WriteLine($"{"User",-25} {"Email",-30} {"Posts",5}");
Console.WriteLine(new string('-', 65));

foreach (User user in users.OrderBy(u => u.Name))
{
    int postCount = posts.Count(p => p.UserId == user.Id);
    Console.WriteLine($"{user.Name,-25} {user.Email,-30} {postCount,5}");
}
```

**Expected output:**
```
User                      Email                          Posts
-----------------------------------------------------------------
Chelsey Dietrich          Lucio_Hettinger@annie.ca           10
Clementine Bauch          Nathan@yesenia.net                 10
...
```

---

### Exercise 3 — Build a Reusable API Client Class

**Task:** Build a `JsonPlaceholderClient` class that encapsulates all HTTP operations.

```csharp
// JsonPlaceholderClient.cs
public class JsonPlaceholderClient : IDisposable
{
    private readonly HttpClient                _client;
    private readonly JsonSerializerOptions     _options;

    public JsonPlaceholderClient()
    {
        _client = new HttpClient
        {
            BaseAddress = new Uri("https://jsonplaceholder.typicode.com/"),
            Timeout     = TimeSpan.FromSeconds(30)
        };

        _options = new JsonSerializerOptions
        {
            PropertyNameCaseInsensitive = true,
            WriteIndented               = false
        };
    }

    // GET /posts
    public async Task<List<Post>> GetPostsAsync()
        => await _client.GetFromJsonAsync<List<Post>>("posts", _options)
           ?? new List<Post>();

    // GET /posts/{id}
    public async Task<Post?> GetPostAsync(int id)
        => await _client.GetFromJsonAsync<Post>($"posts/{id}", _options);

    // GET /posts?userId={userId}
    public async Task<List<Post>> GetPostsByUserAsync(int userId)
        => await _client.GetFromJsonAsync<List<Post>>($"posts?userId={userId}", _options)
           ?? new List<Post>();

    // POST /posts
    public async Task<Post?> CreatePostAsync(int userId, string title, string body)
    {
        var request  = new { userId, title, body };
        var response = await _client.PostAsJsonAsync("posts", request);
        response.EnsureSuccessStatusCode();
        return await response.Content.ReadFromJsonAsync<Post>(_options);
    }

    // DELETE /posts/{id}
    public async Task<bool> DeletePostAsync(int id)
    {
        var response = await _client.DeleteAsync($"posts/{id}");
        return response.IsSuccessStatusCode;
    }

    public void Dispose() => _client.Dispose();
}

// Program.cs
using var api = new JsonPlaceholderClient();

// Get posts for user 3
var userPosts = await api.GetPostsByUserAsync(3);
Console.WriteLine($"User 3 has {userPosts.Count} posts:");
foreach (var post in userPosts.Take(3))
{
    Console.WriteLine($"  [{post.Id}] {post.Title[..40]}...");
}

// Create a new post
var created = await api.CreatePostAsync(1, "Hello World", "My first API post!");
Console.WriteLine($"\nCreated post ID: {created?.Id}");

// Delete it
bool deleted = await api.DeletePostAsync(created?.Id ?? 1);
Console.WriteLine($"Deleted: {deleted}");
```

**Expected output:**
```
User 3 has 10 posts:
  [21] asperiores ea ipsam voluptatibus modi min...
  [22] dolor sint quo a velit explicabo quia nam...
  [23] maxime id vitae nihil numquam quasi...

Created post ID: 101
Deleted: True
```

---

### Exercise 4 — POST with Custom Headers

**Task:** Make a POST request with a custom header and read the request back.

```csharp
using var client = new HttpClient
{
    BaseAddress = new Uri("https://httpbin.org/")  // httpbin echoes back your request
};

// Add a custom header
var requestMessage = new HttpRequestMessage(HttpMethod.Post, "post");
requestMessage.Headers.Add("X-Custom-Header", "MyValue-12345");
requestMessage.Headers.Add("X-Request-Source", "DotNetLearning");

var payload = new { message = "Hello from C#", timestamp = DateTime.UtcNow };
requestMessage.Content = JsonContent.Create(payload);

var response = await client.SendAsync(requestMessage);
string body = await response.Content.ReadAsStringAsync();

// httpbin returns a JSON that shows what headers it received
Console.WriteLine(body);
```

---

### Exercise 5 — Parallel API Calls

**Task:** Fetch 5 posts simultaneously and measure the time difference vs sequential.

```csharp
using var client = new HttpClient { BaseAddress = new Uri("https://jsonplaceholder.typicode.com/") };
var options = new JsonSerializerOptions { PropertyNameCaseInsensitive = true };

var sw = System.Diagnostics.Stopwatch.StartNew();

// SEQUENTIAL — each request waits for the previous to finish
var sequentialPosts = new List<Post?>();
for (int i = 1; i <= 5; i++)
{
    sequentialPosts.Add(await client.GetFromJsonAsync<Post>($"posts/{i}", options));
}
Console.WriteLine($"Sequential: {sw.ElapsedMilliseconds}ms");

sw.Restart();

// PARALLEL — all 5 requests fire at the same time
var tasks = Enumerable.Range(1, 5)
    .Select(i => client.GetFromJsonAsync<Post>($"posts/{i}", options));

Post?[] parallelPosts = await Task.WhenAll(tasks);
Console.WriteLine($"Parallel:   {sw.ElapsedMilliseconds}ms");

Console.WriteLine($"\nFetched {parallelPosts.Length} posts in parallel:");
foreach (var post in parallelPosts)
{
    Console.WriteLine($"  [{post?.Id}] {post?.Title[..30]}...");
}
```

**Expected output:**
```
Sequential: 680ms   (approximately)
Parallel:   180ms   (approximately — much faster)

Fetched 5 posts in parallel:
  [1] sunt aut facere repellat provi...
  [2] qui est esse...
  [3] ea molestias quasi exercitatio...
  [4] eum et est occaecati...
  [5] nesciunt quas odio...
```

---

## Key Takeaways

- `HttpClient` sends HTTP requests and receives responses — it is the standard way to call external APIs
- **Never** create a `new HttpClient()` inside a method or loop — it causes socket exhaustion
- For simple scripts: create one `static readonly HttpClient` and reuse it
- For ASP.NET Core: use `IHttpClientFactory` with typed clients (`AddHttpClient<TService>`)
- `GetFromJsonAsync<T>` and `PostAsJsonAsync` are the cleanest way to work with JSON APIs
- `EnsureSuccessStatusCode()` throws `HttpRequestException` if the response is not 2xx
- Set `DefaultRequestHeaders` for headers that go on every request (auth tokens, API keys)
- Use `HttpRequestMessage` when you need different headers on a specific request
- `Task.WhenAll` fires multiple requests in parallel — much faster than sequential `await` in a loop
- Always set a `Timeout` on `HttpClient` so network hangs do not freeze your application
