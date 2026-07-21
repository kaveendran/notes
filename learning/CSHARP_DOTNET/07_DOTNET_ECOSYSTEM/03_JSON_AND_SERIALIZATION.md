# 03 — JSON and Serialization

## What You Will Learn
- What JSON is and why every developer needs to understand it
- How to serialize C# objects to JSON strings
- How to deserialize JSON strings back into C# objects
- How to customize JSON output (camelCase, indentation, null handling)
- How to handle dates, enums, and nested objects in JSON
- The difference between `System.Text.Json` and `Newtonsoft.Json`
- How to parse JSON with an unknown structure using `JsonDocument`

---

## The Real-World Analogy: Packing a Suitcase

Imagine you need to send your belongings from one city to another.

- **Serialization** is packing: you take your C# objects (clothes, shoes, books) and compress them into a suitcase (a JSON string) that can travel across the network or be saved to disk.
- **Deserialization** is unpacking: you receive the suitcase (JSON string) and extract the items back into usable C# objects.
- **JSON format** is the packing instructions — a universal standard both sender and receiver understand. Like a postal service that both cities use.

The critical point: the objects on the sender's side and the receiver's side do not have to be written in the same language. A C# app can send JSON that a Python, Java, or JavaScript app receives. That is why JSON became the universal data exchange format.

---

## What is JSON?

JSON (JavaScript Object Notation) is a text format for representing structured data. Despite the name, it is used everywhere — not just JavaScript.

```json
{
  "id": 1,
  "name": "Alice Johnson",
  "age": 29,
  "isActive": true,
  "email": null,
  "scores": [95, 87, 92, 78],
  "address": {
    "street": "123 Main St",
    "city": "New York",
    "zip": "10001"
  }
}
```

JSON data types:
- **String**: `"hello"` (always double quotes)
- **Number**: `42`, `3.14`, `-7` (no quotes)
- **Boolean**: `true` or `false` (lowercase, no quotes)
- **Null**: `null`
- **Array**: `[1, 2, 3]` or `["a", "b"]`
- **Object**: `{ "key": "value" }`

---

## System.Text.Json — The Built-In Library

Since .NET Core 3.0, `System.Text.Json` ships with .NET itself. No NuGet package needed.

### Basic Serialization

```csharp
using System.Text.Json;

// Define a model
public class Person
{
    public int    Id       { get; set; }
    public string Name     { get; set; } = "";
    public int    Age      { get; set; }
    public bool   IsActive { get; set; }
    public string? Email   { get; set; }  // nullable — can be null
}

// Create an object
var person = new Person
{
    Id       = 1,
    Name     = "Alice Johnson",
    Age      = 29,
    IsActive = true,
    Email    = null
};

// Serialize to JSON string
string json = JsonSerializer.Serialize(person);
Console.WriteLine(json);
// Output: {"Id":1,"Name":"Alice Johnson","Age":29,"IsActive":true,"Email":null}
```

**What do you think happens with null values?** By default they are included as `null`.

### Basic Deserialization

```csharp
string jsonInput = """
    {
        "Id": 2,
        "Name": "Bob Smith",
        "Age": 34,
        "IsActive": false,
        "Email": "bob@example.com"
    }
    """;

// Deserialize back to a Person object
Person? bob = JsonSerializer.Deserialize<Person>(jsonInput);

if (bob != null)
{
    Console.WriteLine($"Name: {bob.Name}");    // Bob Smith
    Console.WriteLine($"Age: {bob.Age}");      // 34
    Console.WriteLine($"Email: {bob.Email}");  // bob@example.com
}
```

---

## JsonSerializerOptions: Customizing Behavior

The default settings are fine for getting started, but production code almost always customizes them.

```csharp
// Create options ONCE and reuse them — creating options is expensive
var options = new JsonSerializerOptions
{
    // Use camelCase for property names (standard for APIs)
    // "MyProperty" becomes "myProperty" in JSON
    PropertyNamingPolicy = JsonNamingPolicy.CamelCase,

    // Pretty-print the JSON (adds newlines and indentation)
    WriteIndented = true,

    // When deserializing, "myProperty", "MyProperty", "MYPROPERTY" all work
    PropertyNameCaseInsensitive = true,

    // Ignore null properties when serializing (reduces JSON size)
    DefaultIgnoreCondition = System.Text.Json.Serialization.JsonIgnoreCondition.WhenWritingNull
};

var product = new Product
{
    Id          = 101,
    ProductName = "Mechanical Keyboard",
    Price       = 149.99m,
    Description = null  // this will be omitted from JSON with the option above
};

string prettyJson = JsonSerializer.Serialize(product, options);
Console.WriteLine(prettyJson);
```

**Output:**
```json
{
  "id": 101,
  "productName": "Mechanical Keyboard",
  "price": 149.99
}
```

Note: `id` not `Id`, and `description` is gone because it was null.

---

## JsonPropertyName: Controlling Individual Property Names

```csharp
using System.Text.Json.Serialization;

public class ApiResponse
{
    // The C# name is Pascal case, but the JSON uses snake_case (common in APIs)
    [JsonPropertyName("user_id")]
    public int UserId { get; set; }

    [JsonPropertyName("full_name")]
    public string FullName { get; set; } = "";

    [JsonPropertyName("created_at")]
    public DateTime CreatedAt { get; set; }

    // This property will be excluded from JSON entirely
    [JsonIgnore]
    public string InternalToken { get; set; } = "";
}

var response = new ApiResponse
{
    UserId        = 42,
    FullName      = "Carol White",
    CreatedAt     = DateTime.Now,
    InternalToken = "secret-abc-123"
};

string json = JsonSerializer.Serialize(response);
Console.WriteLine(json);
// Output: {"user_id":42,"full_name":"Carol White","created_at":"2024-01-15T14:23:45.123"}
// Note: InternalToken is NOT in the JSON because of [JsonIgnore]
```

---

## Handling Dates

```csharp
public class Event
{
    public string Name      { get; set; } = "";
    public DateTime StartDate { get; set; }
    public DateOnly Date    { get; set; }     // .NET 6+ date-only type
    public TimeOnly Time    { get; set; }     // .NET 6+ time-only type
}

var concert = new Event
{
    Name      = "Rock Concert",
    StartDate = new DateTime(2024, 7, 15, 20, 30, 0),
    Date      = new DateOnly(2024, 7, 15),
    Time      = new TimeOnly(20, 30)
};

var options = new JsonSerializerOptions { WriteIndented = true };
string json = JsonSerializer.Serialize(concert, options);
Console.WriteLine(json);
```

**Output:**
```json
{
  "Name": "Rock Concert",
  "StartDate": "2024-07-15T20:30:00",
  "Date": "2024-07-15",
  "Time": "20:30:00"
}
```

---

## Handling Enums

By default, enums serialize as integers. Use `JsonStringEnumConverter` to serialize as strings.

```csharp
using System.Text.Json.Serialization;

public enum OrderStatus { Pending, Processing, Shipped, Delivered, Cancelled }

public class Order
{
    public int         Id      { get; set; }
    public OrderStatus Status  { get; set; }
    public decimal     Total   { get; set; }
}

// WITHOUT string enum converter (default behavior)
var order = new Order { Id = 1, Status = OrderStatus.Shipped, Total = 99.99m };
string defaultJson = JsonSerializer.Serialize(order);
Console.WriteLine(defaultJson);
// {"Id":1,"Status":2,"Total":99.99}  <-- Status is the integer 2 (index of Shipped)

// WITH string enum converter
var options = new JsonSerializerOptions
{
    Converters = { new JsonStringEnumConverter() }  // converts enum to/from string
};

string namedJson = JsonSerializer.Serialize(order, options);
Console.WriteLine(namedJson);
// {"Id":1,"Status":"Shipped","Total":99.99}  <-- much more readable

// Deserialize from string enum
string incomingJson = """{"Id":2,"Status":"Cancelled","Total":45.00}""";
Order? received = JsonSerializer.Deserialize<Order>(incomingJson, options);
Console.WriteLine($"Order {received?.Id} is {received?.Status}");  // Order 2 is Cancelled
```

---

## Nested Objects and Collections

```csharp
public record Address(string Street, string City, string Country);

public class Customer
{
    public int            Id       { get; set; }
    public string         Name     { get; set; } = "";
    public Address?       Address  { get; set; }
    public List<string>   Tags     { get; set; } = new();
    public List<Order>    Orders   { get; set; } = new();
}

var customer = new Customer
{
    Id   = 1,
    Name = "Alice Johnson",
    Address = new Address("123 Main St", "New York", "USA"),
    Tags    = new List<string> { "vip", "premium", "newsletter" },
    Orders  = new List<Order>
    {
        new Order { Id = 101, Status = OrderStatus.Delivered, Total = 250.00m },
        new Order { Id = 102, Status = OrderStatus.Processing, Total = 89.99m }
    }
};

var options = new JsonSerializerOptions
{
    WriteIndented = true,
    Converters    = { new JsonStringEnumConverter() }
};

string json = JsonSerializer.Serialize(customer, options);
Console.WriteLine(json);
```

**Output:**
```json
{
  "Id": 1,
  "Name": "Alice Johnson",
  "Address": {
    "Street": "123 Main St",
    "City": "New York",
    "Country": "USA"
  },
  "Tags": [
    "vip",
    "premium",
    "newsletter"
  ],
  "Orders": [
    {
      "Id": 101,
      "Status": "Delivered",
      "Total": 250.00
    },
    {
      "Id": 102,
      "Status": "Processing",
      "Total": 89.99
    }
  ]
}
```

---

## Deserializing a Collection

```csharp
// Often APIs return arrays of objects
string jsonArray = """
    [
        {"id": 1, "name": "Alice", "age": 29},
        {"id": 2, "name": "Bob", "age": 34},
        {"id": 3, "name": "Carol", "age": 41}
    ]
    """;

// Deserialize into a list
var options = new JsonSerializerOptions { PropertyNameCaseInsensitive = true };
List<Person>? people = JsonSerializer.Deserialize<List<Person>>(jsonArray, options);

if (people != null)
{
    Console.WriteLine($"Received {people.Count} people:");
    foreach (var p in people)
    {
        Console.WriteLine($"  {p.Id}: {p.Name} (age {p.Age})");
    }
}
```

**Expected output:**
```
Received 3 people:
  1: Alice (age 29)
  2: Bob (age 34)
  3: Carol (age 41)
```

---

## JsonDocument: Parsing Unknown JSON Structure

Sometimes you receive JSON and do not know its structure in advance. `JsonDocument` lets you navigate the JSON without a typed class.

```csharp
string unknownJson = """
    {
        "status": "success",
        "data": {
            "userId": 123,
            "username": "alice",
            "roles": ["admin", "editor"],
            "metadata": {
                "lastLogin": "2024-01-10",
                "loginCount": 47
            }
        }
    }
    """;

// JsonDocument.Parse creates a tree you can traverse
using JsonDocument doc = JsonDocument.Parse(unknownJson);

// Navigate the tree using .RootElement
JsonElement root = doc.RootElement;

// Read a top-level string property
string status = root.GetProperty("status").GetString()!;
Console.WriteLine($"Status: {status}");

// Navigate into nested objects
JsonElement data = root.GetProperty("data");
int userId   = data.GetProperty("userId").GetInt32();
string uname = data.GetProperty("username").GetString()!;
Console.WriteLine($"User: {userId} / {uname}");

// Iterate an array
JsonElement roles = data.GetProperty("roles");
Console.Write("Roles: ");
foreach (JsonElement role in roles.EnumerateArray())
{
    Console.Write($"{role.GetString()} ");
}
Console.WriteLine();

// Nested nested
int loginCount = data.GetProperty("metadata").GetProperty("loginCount").GetInt32();
Console.WriteLine($"Login count: {loginCount}");

// Check if a property exists before reading it
if (data.TryGetProperty("email", out JsonElement emailElement))
{
    Console.WriteLine($"Email: {emailElement.GetString()}");
}
else
{
    Console.WriteLine("Email property not present.");
}
```

**Expected output:**
```
Status: success
User: 123 / alice
Roles: admin editor 
Login count: 47
Email property not present.
```

---

## System.Text.Json vs Newtonsoft.Json

| Feature | System.Text.Json | Newtonsoft.Json |
|---------|-----------------|-----------------|
| Package | Built-in (no install) | `Newtonsoft.Json` NuGet |
| Performance | ~2x faster | Slower |
| Memory | Less allocations | More allocations |
| AOT support | Yes | Limited |
| API maturity | Newer (some edge cases) | Very mature |
| Configuration | Options object | Settings object |
| Dynamic JSON | JsonDocument | JObject / JToken |
| Complex scenarios | Requires custom converters | More built-in support |
| When to use | All new .NET projects | Legacy code, complex needs |

```bash
# Install Newtonsoft if you need it
dotnet add package Newtonsoft.Json
```

```csharp
// Newtonsoft.Json example (for comparison)
using Newtonsoft.Json;

var settings = new JsonSerializerSettings
{
    Formatting            = Formatting.Indented,          // pretty print
    NullValueHandling     = NullValueHandling.Ignore,     // skip nulls
    ContractResolver      = new Newtonsoft.Json.Serialization
                                .CamelCasePropertyNamesContractResolver()
};

string json = JsonConvert.SerializeObject(person, settings);
Person? p   = JsonConvert.DeserializeObject<Person>(json);

// Newtonsoft dynamic access (with JObject)
var jObj = JObject.Parse(json);
string name = jObj["name"]?.ToString() ?? "";

// In System.Text.Json, the equivalent is:
// JsonDocument doc = JsonDocument.Parse(json);
// string name = doc.RootElement.GetProperty("name").GetString() ?? "";
```

**Recommendation:** Use `System.Text.Json` for all new code. Only add Newtonsoft if you are maintaining existing code that uses it.

---

## Exercises

### Exercise 1 — Serialize and Deserialize a Person

**Task:** Create a `Person` record, serialize it, modify the JSON manually, and deserialize.

```csharp
using System.Text.Json;

record Person(int Id, string FirstName, string LastName, int Age, string Email);

var options = new JsonSerializerOptions
{
    WriteIndented             = true,
    PropertyNamingPolicy      = JsonNamingPolicy.CamelCase,
    PropertyNameCaseInsensitive = true
};

// Serialize
var alice = new Person(1, "Alice", "Johnson", 29, "alice@example.com");
string json = JsonSerializer.Serialize(alice, options);
Console.WriteLine("Serialized:");
Console.WriteLine(json);

// Modify the JSON (simulating an API response)
string modifiedJson = json.Replace("alice@example.com", "alice.j@company.com");

// Deserialize
Person? back = JsonSerializer.Deserialize<Person>(modifiedJson, options);
Console.WriteLine($"\nDeserialized: {back?.FirstName} {back?.LastName}, Email: {back?.Email}");
```

**Expected output:**
```json
Serialized:
{
  "id": 1,
  "firstName": "Alice",
  "lastName": "Johnson",
  "age": 29,
  "email": "alice@example.com"
}

Deserialized: Alice Johnson, Email: alice.j@company.com
```

---

### Exercise 2 — Load Config from JSON File

**Task:** Write a JSON config file to disk, then read and parse it.

```csharp
using System.Text.Json;

public class AppConfig
{
    public string    AppName        { get; set; } = "";
    public string    Version        { get; set; } = "";
    public string    DatabaseUrl    { get; set; } = "";
    public int       Port           { get; set; }
    public bool      EnableLogging  { get; set; }
    public string[]  AllowedOrigins { get; set; } = Array.Empty<string>();
}

var options = new JsonSerializerOptions { WriteIndented = true };

// Write config to file
var defaultConfig = new AppConfig
{
    AppName        = "MyWebApp",
    Version        = "1.0.0",
    DatabaseUrl    = "Server=localhost;Database=mydb",
    Port           = 5000,
    EnableLogging  = true,
    AllowedOrigins = new[] { "http://localhost:3000", "https://myapp.com" }
};

string configJson = JsonSerializer.Serialize(defaultConfig, options);
await File.WriteAllTextAsync("appsettings.json", configJson);
Console.WriteLine("Config file written.");

// Read it back
string json = await File.ReadAllTextAsync("appsettings.json");
AppConfig? config = JsonSerializer.Deserialize<AppConfig>(json, new JsonSerializerOptions
{
    PropertyNameCaseInsensitive = true
});

Console.WriteLine($"\nLoaded config:");
Console.WriteLine($"  App:     {config?.AppName} v{config?.Version}");
Console.WriteLine($"  DB:      {config?.DatabaseUrl}");
Console.WriteLine($"  Port:    {config?.Port}");
Console.WriteLine($"  Logging: {config?.EnableLogging}");
Console.WriteLine($"  Origins: {string.Join(", ", config?.AllowedOrigins ?? [])}");

File.Delete("appsettings.json");
```

**Expected output:**
```
Config file written.

Loaded config:
  App:     MyWebApp v1.0.0
  DB:      Server=localhost;Database=mydb
  Port:    5000
  Logging: True
  Origins: http://localhost:3000, https://myapp.com
```

---

### Exercise 3 — Parse a Mock API Response

**Task:** Simulate receiving a JSON response from an API and extract specific data.

```csharp
using System.Text.Json;
using System.Text.Json.Serialization;

// This is what a typical REST API returns
string apiResponse = """
    {
        "status": 200,
        "message": "OK",
        "data": {
            "users": [
                { "id": 1, "username": "alice",  "role": "Admin",  "active": true  },
                { "id": 2, "username": "bob",    "role": "Editor", "active": true  },
                { "id": 3, "username": "carol",  "role": "Viewer", "active": false },
                { "id": 4, "username": "david",  "role": "Editor", "active": true  }
            ],
            "total": 4,
            "page": 1
        }
    }
    """;

public enum UserRole { Admin, Editor, Viewer }

public class User
{
    public int      Id       { get; set; }
    public string   Username { get; set; } = "";

    [JsonConverter(typeof(JsonStringEnumConverter))]
    public UserRole Role     { get; set; }

    public bool     Active   { get; set; }
}

public class UserListData
{
    public List<User> Users { get; set; } = new();
    public int        Total { get; set; }
    public int        Page  { get; set; }
}

public class ApiWrapper
{
    public int          Status  { get; set; }
    public string       Message { get; set; } = "";
    public UserListData Data    { get; set; } = new();
}

var options = new JsonSerializerOptions { PropertyNameCaseInsensitive = true };
ApiWrapper? response = JsonSerializer.Deserialize<ApiWrapper>(apiResponse, options);

Console.WriteLine($"API responded: {response?.Status} {response?.Message}");
Console.WriteLine($"Total users: {response?.Data.Total}");
Console.WriteLine("\nActive users:");

var activeUsers = response?.Data.Users.Where(u => u.Active) ?? [];
foreach (var user in activeUsers)
{
    Console.WriteLine($"  [{user.Role,-6}] {user.Username}");
}
```

**Expected output:**
```
API responded: 200 OK
Total users: 4

Active users:
  [Admin ] alice
  [Editor] bob
  [Editor] david
```

---

### Exercise 4 — JsonDocument Deep Dive

**Task:** Use `JsonDocument` to navigate a complex JSON response with unknown structure depth.

```csharp
string complexJson = """
{
    "company": "Tech Corp",
    "departments": [
        {
            "name": "Engineering",
            "headcount": 120,
            "teams": [
                { "name": "Backend",  "size": 40 },
                { "name": "Frontend", "size": 35 },
                { "name": "DevOps",   "size": 20 }
            ]
        },
        {
            "name": "Marketing",
            "headcount": 45,
            "teams": [
                { "name": "Digital",  "size": 25 },
                { "name": "Brand",    "size": 20 }
            ]
        }
    ],
    "totalEmployees": 165
}
""";

using JsonDocument doc = JsonDocument.Parse(complexJson);
var root = doc.RootElement;

string company = root.GetProperty("company").GetString()!;
int total      = root.GetProperty("totalEmployees").GetInt32();
Console.WriteLine($"Company: {company}, Total employees: {total}\n");

foreach (JsonElement dept in root.GetProperty("departments").EnumerateArray())
{
    string deptName = dept.GetProperty("name").GetString()!;
    int headcount   = dept.GetProperty("headcount").GetInt32();
    Console.WriteLine($"Department: {deptName} ({headcount} people)");

    foreach (JsonElement team in dept.GetProperty("teams").EnumerateArray())
    {
        string teamName = team.GetProperty("name").GetString()!;
        int teamSize    = team.GetProperty("size").GetInt32();
        Console.WriteLine($"  - Team {teamName,-10}: {teamSize} members");
    }
}
```

**Expected output:**
```
Company: Tech Corp, Total employees: 165

Department: Engineering (120 people)
  - Team Backend   : 40 members
  - Team Frontend  : 35 members
  - Team DevOps    : 20 members
Department: Marketing (45 people)
  - Team Digital   : 25 members
  - Team Brand     : 20 members
```

---

## Key Takeaways

- **JSON** is a universal text format for data exchange — every language and platform understands it
- **Serialization** converts a C# object into JSON text; **deserialization** does the reverse
- `System.Text.Json` is built into .NET — use it for all new code
- Always create `JsonSerializerOptions` once and reuse the instance (creating it is expensive)
- `PropertyNamingPolicy = JsonNamingPolicy.CamelCase` makes JSON lowercase-first, matching most API conventions
- `[JsonPropertyName("snake_case")]` maps individual C# properties to different JSON key names
- `[JsonIgnore]` excludes a property from JSON entirely — useful for passwords, tokens
- `JsonIgnoreCondition.WhenWritingNull` shrinks JSON output by omitting null values
- `JsonStringEnumConverter` serializes enums as readable strings instead of opaque integers
- `JsonDocument` is for parsing JSON when you do not know its structure ahead of time
- Use `Newtonsoft.Json` only for legacy code or genuinely complex scenarios — `System.Text.Json` is faster
