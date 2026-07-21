# Mocking with Moq

## Why Mock?

Imagine testing a smoke alarm. To verify it works, you do not set your house on fire. You use a smoke machine — a controlled, safe substitute that mimics real smoke without the consequences.

When unit testing code that depends on a database, an email server, an external API, or a payment gateway, you do not want to:
- Hit a real database (slow, requires setup, leaves test data)
- Send real emails (customers receive test messages)
- Charge real credit cards

You use a **mock** — a fake object that pretends to be the real dependency. You control exactly what it returns, and you can verify it was called correctly.

### Fakes, Stubs, and Mocks

These terms are related but distinct:

| Term | What it does | When to use |
|---|---|---|
| Fake | Full working implementation but simplified | In-memory repository for tests |
| Stub | Returns hard-coded values, does not verify calls | When you only need to control return values |
| Mock | Returns values AND tracks how it was called | When you need to verify method calls |

Moq creates mocks (and can behave as stubs). In practice, people use "mock" to mean all of the above.

---

## Project Setup

```bash
dotnet new sln -n MockingDemo
dotnet new classlib -n MockingDemo.Library
dotnet new xunit    -n MockingDemo.Tests

dotnet sln add MockingDemo.Library/MockingDemo.Library.csproj
dotnet sln add MockingDemo.Tests/MockingDemo.Tests.csproj

dotnet add MockingDemo.Tests/MockingDemo.Tests.csproj reference MockingDemo.Library/MockingDemo.Library.csproj

# Add Moq to the test project
cd MockingDemo.Tests
dotnet add package Moq
```

---

## The Code Under Test

```csharp
// MockingDemo.Library/Interfaces.cs
public interface IUserRepository
{
    Task<User?> GetByEmailAsync(string email);
    Task<User>  GetByIdAsync(int id);
    Task        SaveAsync(User user);
    Task        DeleteAsync(int userId);
    Task<bool>  ExistsAsync(string email);
    Task<int>   CountAsync();
}

public interface IEmailService
{
    Task SendWelcomeEmailAsync(string email, string name);
    Task SendPasswordResetEmailAsync(string email, string resetToken);
}

public interface IPasswordHasher
{
    string Hash(string plaintext);
    bool   Verify(string plaintext, string hash);
}

public record User(int Id, string Name, string Email, string HashedPassword, bool IsActive);
```

```csharp
// MockingDemo.Library/UserService.cs
// This is the class we are testing
public class UserService
{
    private readonly IUserRepository _repository;
    private readonly IEmailService   _emailService;
    private readonly IPasswordHasher _passwordHasher;

    public UserService(
        IUserRepository repository,
        IEmailService   emailService,
        IPasswordHasher passwordHasher)
    {
        _repository     = repository;
        _emailService   = emailService;
        _passwordHasher = passwordHasher;
    }

    public async Task<User> RegisterAsync(string name, string email, string password)
    {
        if (await _repository.ExistsAsync(email))
            throw new InvalidOperationException($"Email {email} is already registered");

        var hashedPassword = _passwordHasher.Hash(password);
        var user = new User(0, name, email, hashedPassword, IsActive: true);

        await _repository.SaveAsync(user);
        await _emailService.SendWelcomeEmailAsync(email, name);

        return user;
    }

    public async Task<bool> LoginAsync(string email, string password)
    {
        var user = await _repository.GetByEmailAsync(email);
        if (user is null) return false;
        if (!user.IsActive) return false;
        return _passwordHasher.Verify(password, user.HashedPassword);
    }

    public async Task RequestPasswordResetAsync(string email)
    {
        var user = await _repository.GetByEmailAsync(email);
        if (user is null) return;  // silently ignore — do not reveal if email exists

        var token = Guid.NewGuid().ToString();
        await _emailService.SendPasswordResetEmailAsync(email, token);
    }

    public async Task DeleteAccountAsync(int userId)
    {
        var user = await _repository.GetByIdAsync(userId);
        await _repository.DeleteAsync(user.Id);
    }
}
```

---

## Basic Moq Usage

```csharp
// MockingDemo.Tests/UserServiceTests.cs
using Moq;

public class UserServiceTests
{
    // Create mocks using Mock<T>
    private readonly Mock<IUserRepository> _mockRepo          = new();
    private readonly Mock<IEmailService>   _mockEmailService  = new();
    private readonly Mock<IPasswordHasher> _mockPasswordHasher = new();

    // The system under test receives the mock objects via .Object
    private UserService CreateSut() => new UserService(
        _mockRepo.Object,           // the mock pretends to be IUserRepository
        _mockEmailService.Object,
        _mockPasswordHasher.Object
    );

    [Fact]
    public async Task RegisterAsync_NewEmail_SavesUserAndSendsWelcomeEmail()
    {
        // Arrange
        var sut = CreateSut();

        // Setup: when ExistsAsync is called with "alice@test.com", return false
        _mockRepo
            .Setup(r => r.ExistsAsync("alice@test.com"))
            .ReturnsAsync(false);  // email does not exist — allow registration

        // Setup: password hasher returns a predictable hash
        _mockPasswordHasher
            .Setup(h => h.Hash("secret123"))
            .Returns("hashed-secret");

        // Setup: SaveAsync does nothing (default) — but we mark it as expected
        _mockRepo
            .Setup(r => r.SaveAsync(It.IsAny<User>()))
            .Returns(Task.CompletedTask);

        // Setup: email service does nothing
        _mockEmailService
            .Setup(e => e.SendWelcomeEmailAsync(It.IsAny<string>(), It.IsAny<string>()))
            .Returns(Task.CompletedTask);

        // Act
        var user = await sut.RegisterAsync("Alice", "alice@test.com", "secret123");

        // Assert: user has correct values
        Assert.Equal("Alice", user.Name);
        Assert.Equal("alice@test.com", user.Email);
        Assert.Equal("hashed-secret", user.HashedPassword);
        Assert.True(user.IsActive);

        // Verify: SaveAsync was called exactly once
        _mockRepo.Verify(r => r.SaveAsync(It.IsAny<User>()), Times.Once);

        // Verify: welcome email was sent exactly once
        _mockEmailService.Verify(e => e.SendWelcomeEmailAsync("alice@test.com", "Alice"), Times.Once);
    }

    [Fact]
    public async Task RegisterAsync_ExistingEmail_ThrowsInvalidOperationException()
    {
        // Arrange
        var sut = CreateSut();

        _mockRepo
            .Setup(r => r.ExistsAsync("existing@test.com"))
            .ReturnsAsync(true);  // email already exists

        // Act + Assert
        var exception = await Assert.ThrowsAsync<InvalidOperationException>(
            () => sut.RegisterAsync("Bob", "existing@test.com", "password")
        );

        Assert.Contains("already registered", exception.Message);

        // Verify: SaveAsync was NEVER called — no partial registration
        _mockRepo.Verify(r => r.SaveAsync(It.IsAny<User>()), Times.Never);

        // Verify: no welcome email was sent
        _mockEmailService.Verify(
            e => e.SendWelcomeEmailAsync(It.IsAny<string>(), It.IsAny<string>()),
            Times.Never
        );
    }
}
```

---

## Setup and Returns

```csharp
// Different ways to set up return values

var mockRepo = new Mock<IUserRepository>();

// Return a specific value
mockRepo
    .Setup(r => r.GetByIdAsync(1))
    .ReturnsAsync(new User(1, "Alice", "alice@test.com", "hash", true));

// Return null (for nullable returns)
mockRepo
    .Setup(r => r.GetByEmailAsync("unknown@test.com"))
    .ReturnsAsync((User?)null);

// Return different values for different inputs
mockRepo.Setup(r => r.GetByIdAsync(1)).ReturnsAsync(new User(1, "Alice", "alice@test.com", "hash", true));
mockRepo.Setup(r => r.GetByIdAsync(2)).ReturnsAsync(new User(2, "Bob",   "bob@test.com",   "hash", true));

// Throw an exception
mockRepo
    .Setup(r => r.GetByIdAsync(999))
    .ThrowsAsync(new KeyNotFoundException("User not found"));

// Return a Task (for void async methods)
mockRepo
    .Setup(r => r.SaveAsync(It.IsAny<User>()))
    .Returns(Task.CompletedTask);

// Return using a callback (capture arguments, compute return)
mockRepo
    .Setup(r => r.GetByIdAsync(It.IsAny<int>()))
    .ReturnsAsync((int id) => new User(id, $"User{id}", $"user{id}@test.com", "hash", true));
```

---

## It.IsAny and Argument Matchers

```csharp
var mock = new Mock<IEmailService>();

// Match any string argument
mock.Setup(e => e.SendWelcomeEmailAsync(It.IsAny<string>(), It.IsAny<string>()))
    .Returns(Task.CompletedTask);

// Match only specific value
mock.Setup(e => e.SendWelcomeEmailAsync("alice@test.com", It.IsAny<string>()))
    .Returns(Task.CompletedTask);

// Match using a predicate
mock.Setup(e => e.SendWelcomeEmailAsync(
    It.Is<string>(email => email.Contains("@")),  // any valid-looking email
    It.IsAny<string>()))
    .Returns(Task.CompletedTask);

// It.IsNotNull — match any non-null value
mock.Setup(e => e.SendWelcomeEmailAsync(It.IsNotNull<string>(), It.IsNotNull<string>()))
    .Returns(Task.CompletedTask);
```

---

## Verify — Asserting Calls Were Made

```csharp
var mockEmail = new Mock<IEmailService>();
mockEmail.Setup(e => e.SendWelcomeEmailAsync(It.IsAny<string>(), It.IsAny<string>()))
         .Returns(Task.CompletedTask);

var sut = new UserService(mockRepo.Object, mockEmail.Object, mockHasher.Object);
// ... act ...

// Verify method was called exactly once
mockEmail.Verify(e => e.SendWelcomeEmailAsync("alice@test.com", "Alice"), Times.Once());

// Verify method was never called
mockEmail.Verify(e => e.SendWelcomeEmailAsync(It.IsAny<string>(), It.IsAny<string>()), Times.Never());

// Verify method was called at least once
mockEmail.Verify(e => e.SendWelcomeEmailAsync(It.IsAny<string>(), It.IsAny<string>()), Times.AtLeastOnce());

// Verify method was called a specific number of times
mockEmail.Verify(e => e.SendWelcomeEmailAsync(It.IsAny<string>(), It.IsAny<string>()), Times.Exactly(3));

// VerifyAll: ensure all Setup calls were actually invoked
// Useful to check nothing was set up and then forgotten
mockEmail.VerifyAll();

// VerifyNoOtherCalls: ensure ONLY the verified methods were called
mockEmail.VerifyNoOtherCalls();
```

---

## Mocking Async Methods

```csharp
// Async methods return Task or Task<T>
var mockRepo = new Mock<IUserRepository>();

// Task<T> — use ReturnsAsync
mockRepo
    .Setup(r => r.GetByEmailAsync("alice@test.com"))
    .ReturnsAsync(new User(1, "Alice", "alice@test.com", "hash", true));

// Task (void async) — use Returns(Task.CompletedTask)
mockRepo
    .Setup(r => r.SaveAsync(It.IsAny<User>()))
    .Returns(Task.CompletedTask);

// Task<bool>
mockRepo
    .Setup(r => r.ExistsAsync(It.IsAny<string>()))
    .ReturnsAsync(false);

// Async that throws
mockRepo
    .Setup(r => r.GetByIdAsync(99))
    .ThrowsAsync(new InvalidOperationException("User not found"));
```

---

## Callbacks — Capturing Arguments

```csharp
// Capture what was passed to the mock to assert on it
var mockRepo = new Mock<IUserRepository>();
User? savedUser = null;

mockRepo
    .Setup(r => r.SaveAsync(It.IsAny<User>()))
    .Callback<User>(user =>
    {
        savedUser = user;  // capture the argument
    })
    .Returns(Task.CompletedTask);

// ... act ...

// Assert on the captured argument
Assert.NotNull(savedUser);
Assert.Equal("Alice", savedUser.Name);
Assert.True(savedUser.IsActive);
```

---

## Mocking HttpClient

HttpClient is notoriously difficult to mock directly. The correct approach is to mock `HttpMessageHandler`.

```csharp
// MockingDemo.Library/IWeatherApiClient.cs
public interface IWeatherApiClient
{
    Task<string> GetWeatherAsync(string city);
}

// MockingDemo.Library/WeatherApiClient.cs
public class WeatherApiClient : IWeatherApiClient
{
    private readonly HttpClient _httpClient;

    public WeatherApiClient(HttpClient httpClient) { _httpClient = httpClient; }

    public async Task<string> GetWeatherAsync(string city)
    {
        var response = await _httpClient.GetAsync($"https://weather.api/current?city={city}");
        response.EnsureSuccessStatusCode();
        return await response.Content.ReadAsStringAsync();
    }
}
```

```csharp
// Option 1: mock the interface (easiest — recommended when you own the interface)
var mockWeatherClient = new Mock<IWeatherApiClient>();
mockWeatherClient
    .Setup(c => c.GetWeatherAsync("London"))
    .ReturnsAsync("Cloudy, 15°C");

// Option 2: mock HttpMessageHandler directly (when you need to test the real HttpClient)
using System.Net;
using System.Net.Http;

var mockHandler = new Mock<HttpMessageHandler>();
mockHandler
    .Protected()                                           // access protected members
    .Setup<Task<HttpResponseMessage>>(
        "SendAsync",
        ItExpr.IsAny<HttpRequestMessage>(),
        ItExpr.IsAny<CancellationToken>())
    .ReturnsAsync(new HttpResponseMessage
    {
        StatusCode = HttpStatusCode.OK,
        Content    = new StringContent("Cloudy, 15°C")
    });

// Create a real HttpClient backed by the mock handler
var httpClient = new HttpClient(mockHandler.Object);
var apiClient  = new WeatherApiClient(httpClient);

var weather = await apiClient.GetWeatherAsync("London");
Assert.Equal("Cloudy, 15°C", weather);
```

---

## Complete Test Class Example

```csharp
// MockingDemo.Tests/UserServiceTests.cs
public class UserServiceTests
{
    private readonly Mock<IUserRepository> _mockRepo          = new();
    private readonly Mock<IEmailService>   _mockEmailService  = new();
    private readonly Mock<IPasswordHasher> _mockPasswordHasher = new();

    private UserService CreateSut() => new UserService(
        _mockRepo.Object,
        _mockEmailService.Object,
        _mockPasswordHasher.Object
    );

    // Shared setup for common scenarios
    private void SetupDefaultPasswordHasher()
    {
        _mockPasswordHasher
            .Setup(h => h.Hash(It.IsAny<string>()))
            .Returns((string s) => $"hashed-{s}");

        _mockPasswordHasher
            .Setup(h => h.Verify(It.IsAny<string>(), It.IsAny<string>()))
            .Returns((string plain, string hash) => $"hashed-{plain}" == hash);
    }

    [Fact]
    public async Task LoginAsync_CorrectPassword_ReturnsTrue()
    {
        // Arrange
        SetupDefaultPasswordHasher();

        var user = new User(1, "Alice", "alice@test.com", "hashed-secret123", IsActive: true);
        _mockRepo
            .Setup(r => r.GetByEmailAsync("alice@test.com"))
            .ReturnsAsync(user);

        var sut = CreateSut();

        // Act
        bool result = await sut.LoginAsync("alice@test.com", "secret123");

        // Assert
        Assert.True(result);
    }

    [Fact]
    public async Task LoginAsync_WrongPassword_ReturnsFalse()
    {
        // Arrange
        SetupDefaultPasswordHasher();

        var user = new User(1, "Alice", "alice@test.com", "hashed-correct", IsActive: true);
        _mockRepo
            .Setup(r => r.GetByEmailAsync("alice@test.com"))
            .ReturnsAsync(user);

        var sut = CreateSut();

        // Act
        bool result = await sut.LoginAsync("alice@test.com", "wrong-password");

        // Assert
        Assert.False(result);
    }

    [Fact]
    public async Task LoginAsync_UserNotFound_ReturnsFalse()
    {
        // Arrange
        _mockRepo
            .Setup(r => r.GetByEmailAsync(It.IsAny<string>()))
            .ReturnsAsync((User?)null);

        var sut = CreateSut();

        // Act
        bool result = await sut.LoginAsync("nobody@test.com", "password");

        // Assert
        Assert.False(result);

        // Verify: password hasher was NEVER called (no user to check against)
        _mockPasswordHasher.Verify(
            h => h.Verify(It.IsAny<string>(), It.IsAny<string>()),
            Times.Never
        );
    }

    [Fact]
    public async Task LoginAsync_InactiveUser_ReturnsFalse()
    {
        // Arrange
        var inactiveUser = new User(1, "Alice", "alice@test.com", "hash", IsActive: false);
        _mockRepo
            .Setup(r => r.GetByEmailAsync("alice@test.com"))
            .ReturnsAsync(inactiveUser);

        var sut = CreateSut();

        // Act
        bool result = await sut.LoginAsync("alice@test.com", "password");

        // Assert — inactive users cannot login
        Assert.False(result);

        // Verify: password was never even checked for inactive users
        _mockPasswordHasher.Verify(h => h.Verify(It.IsAny<string>(), It.IsAny<string>()), Times.Never);
    }

    [Fact]
    public async Task RequestPasswordReset_UnknownEmail_DoesNotSendEmail()
    {
        // Arrange
        _mockRepo
            .Setup(r => r.GetByEmailAsync(It.IsAny<string>()))
            .ReturnsAsync((User?)null);

        var sut = CreateSut();

        // Act — should complete silently, not reveal if email exists
        await sut.RequestPasswordResetAsync("unknown@test.com");

        // Assert: no email was sent (security — do not reveal email existence)
        _mockEmailService.Verify(
            e => e.SendPasswordResetEmailAsync(It.IsAny<string>(), It.IsAny<string>()),
            Times.Never
        );
    }

    [Fact]
    public async Task RequestPasswordReset_KnownEmail_SendsResetEmail()
    {
        // Arrange
        var user = new User(1, "Alice", "alice@test.com", "hash", IsActive: true);
        _mockRepo
            .Setup(r => r.GetByEmailAsync("alice@test.com"))
            .ReturnsAsync(user);

        _mockEmailService
            .Setup(e => e.SendPasswordResetEmailAsync(It.IsAny<string>(), It.IsAny<string>()))
            .Returns(Task.CompletedTask);

        var sut = CreateSut();

        // Act
        await sut.RequestPasswordResetAsync("alice@test.com");

        // Assert: email was sent once to alice
        _mockEmailService.Verify(
            e => e.SendPasswordResetEmailAsync(
                "alice@test.com",
                It.Is<string>(token => !string.IsNullOrEmpty(token))  // any non-empty token
            ),
            Times.Once
        );
    }

    [Fact]
    public async Task DeleteAccount_ValidUser_CallsDeleteOnRepository()
    {
        // Arrange
        var user = new User(42, "Alice", "alice@test.com", "hash", IsActive: true);
        _mockRepo.Setup(r => r.GetByIdAsync(42)).ReturnsAsync(user);
        _mockRepo.Setup(r => r.DeleteAsync(42)).Returns(Task.CompletedTask);

        var sut = CreateSut();

        // Act
        await sut.DeleteAccountAsync(42);

        // Assert: DeleteAsync was called with the correct user ID
        _mockRepo.Verify(r => r.DeleteAsync(42), Times.Once);
    }
}
```

---

## Common Mistakes and How to Fix Them

### Mistake 1: Not setting up a method that is called

```csharp
// BAD: forgot to setup ExistsAsync — Moq returns default (false) silently
// This passes for the wrong reason — you did not intentionally configure it
var mockRepo = new Mock<IUserRepository>();
// Missing: mockRepo.Setup(r => r.ExistsAsync(...)).ReturnsAsync(false);

// FIX: always explicitly setup every method your test relies on
// Use MockBehavior.Strict to throw an error if an un-configured method is called
var mockRepo = new Mock<IUserRepository>(MockBehavior.Strict);
// Now any un-configured call throws MockException — forces you to be explicit
```

### Mistake 2: Verifying too strictly

```csharp
// BAD: testing that a specific internal implementation detail was called
// If the implementation changes to call SendEmailBatch instead, this test breaks
// even if the behaviour (user gets an email) is still correct
mockEmail.Verify(e => e.SendWelcomeEmailAsync(email, name), Times.Once);
// Better: also assert the observable outcome (the user object returned) rather than just the call

// BAD: verifying argument values that do not matter for the test
mockRepo.Verify(r => r.SaveAsync(It.Is<User>(u => u.HashedPassword == "hashed-secret-123")));
// If the hash changes (e.g., different algorithm), the test breaks for unrelated reasons
// Unless verifying the hash IS the test, use It.IsAny<User>() for less coupling
```

### Mistake 3: Reusing mocks between tests

```csharp
// BAD: shared mocks accumulate state across tests
public class UserServiceTests
{
    private static readonly Mock<IUserRepository> _mockRepo = new();  // static — shared!
    // Setup from Test1 bleeds into Test2 unexpectedly

    // FIX: create new mocks per test class or per test
    private readonly Mock<IUserRepository> _mockRepo = new();  // new instance per test class
}
```

### Mistake 4: Not using async Returns correctly

```csharp
// BAD: returns a Task<Task<User>> instead of Task<User>
mockRepo.Setup(r => r.GetByIdAsync(1))
        .Returns(Task.FromResult(new User(1, "Alice", ...)));  // works but verbose

// GOOD: ReturnsAsync is cleaner and idiomatic for async setups
mockRepo.Setup(r => r.GetByIdAsync(1))
        .ReturnsAsync(new User(1, "Alice", ...));

// BAD: for void async methods, Returns(null) does not work
mockRepo.Setup(r => r.DeleteAsync(1)).Returns(null!);  // throws at runtime

// GOOD
mockRepo.Setup(r => r.DeleteAsync(1)).Returns(Task.CompletedTask);
```

---

## Exercises

---

**Exercise 1 — Mock repository for basic registration**
Test `UserService.RegisterAsync` with a fresh email. Verify `SaveAsync` is called once and `SendWelcomeEmailAsync` is called with the correct email.

```csharp
// Solution (matches the example above — key points)
_mockRepo.Setup(r => r.ExistsAsync(email)).ReturnsAsync(false);
_mockPasswordHasher.Setup(h => h.Hash(It.IsAny<string>())).Returns("hashed");
_mockRepo.Setup(r => r.SaveAsync(It.IsAny<User>())).Returns(Task.CompletedTask);
_mockEmailService.Setup(e => e.SendWelcomeEmailAsync(It.IsAny<string>(), It.IsAny<string>()))
                 .Returns(Task.CompletedTask);

var user = await sut.RegisterAsync("Alice", email, "password");

_mockRepo.Verify(r => r.SaveAsync(It.IsAny<User>()), Times.Once);
_mockEmailService.Verify(e => e.SendWelcomeEmailAsync(email, "Alice"), Times.Once);
```

---

**Exercise 2 — Mock that throws**
Setup `GetByIdAsync(999)` to throw `KeyNotFoundException`. Write a test that calls a service method using ID 999 and asserts the exception propagates.

```csharp
// Solution
_mockRepo
    .Setup(r => r.GetByIdAsync(999))
    .ThrowsAsync(new KeyNotFoundException("User 999 not found"));

await Assert.ThrowsAsync<KeyNotFoundException>(() => sut.DeleteAccountAsync(999));
```

---

**Exercise 3 — Callback to capture arguments**
Use a Callback to capture the `User` object passed to `SaveAsync`. Verify the hashed password field is not the same as the plain password.

```csharp
// Solution
User? captured = null;
_mockRepo
    .Setup(r => r.SaveAsync(It.IsAny<User>()))
    .Callback<User>(u => captured = u)
    .Returns(Task.CompletedTask);

_mockRepo.Setup(r => r.ExistsAsync(It.IsAny<string>())).ReturnsAsync(false);
_mockPasswordHasher.Setup(h => h.Hash("mypassword")).Returns("$2b$hash");
_mockEmailService.Setup(e => e.SendWelcomeEmailAsync(It.IsAny<string>(), It.IsAny<string>())).Returns(Task.CompletedTask);

await sut.RegisterAsync("Alice", "alice@test.com", "mypassword");

Assert.NotNull(captured);
Assert.NotEqual("mypassword", captured!.HashedPassword);  // password is hashed
Assert.Equal("$2b$hash", captured.HashedPassword);
```

---

**Exercise 4 — Verify with It.Is predicate**
Write a test that verifies `SaveAsync` is called with a user whose email is lowercase, regardless of what casing was used in the input.

```csharp
// First: update UserService.RegisterAsync to lowercase the email
// var user = new User(0, name, email.ToLower(), hashedPassword, IsActive: true);

// Solution
_mockRepo.Setup(r => r.ExistsAsync(It.IsAny<string>())).ReturnsAsync(false);
_mockPasswordHasher.Setup(h => h.Hash(It.IsAny<string>())).Returns("hash");
_mockRepo.Setup(r => r.SaveAsync(It.IsAny<User>())).Returns(Task.CompletedTask);
_mockEmailService.Setup(e => e.SendWelcomeEmailAsync(It.IsAny<string>(), It.IsAny<string>())).Returns(Task.CompletedTask);

await sut.RegisterAsync("Alice", "Alice@Test.COM", "password");

_mockRepo.Verify(r => r.SaveAsync(
    It.Is<User>(u => u.Email == u.Email.ToLower())),
    Times.Once
);
```

---

**Exercise 5 — Times.Never verification**
Test that when login fails (wrong password), `DeleteAsync` is never called (unrelated but verifying no side effects).

```csharp
// Solution
_mockRepo.Setup(r => r.GetByEmailAsync(It.IsAny<string>()))
         .ReturnsAsync(new User(1, "Alice", "alice@test.com", "hashed-correct", true));
_mockPasswordHasher.Setup(h => h.Verify("wrong", "hashed-correct")).Returns(false);

await sut.LoginAsync("alice@test.com", "wrong");

_mockRepo.Verify(r => r.DeleteAsync(It.IsAny<int>()), Times.Never);
```

---

**Exercise 6 — Mock HTTP client**
Create a `ProductApiClient` that calls `GET /products/{id}` via `HttpClient`. Mock the `HttpMessageHandler` to return a JSON response. Test that the client deserializes the response correctly.

```csharp
// Solution
public class ProductApiClient
{
    private readonly HttpClient _client;
    public ProductApiClient(HttpClient client) { _client = client; }

    public async Task<ProductDto?> GetProductAsync(int id)
    {
        var response = await _client.GetAsync($"/products/{id}");
        if (!response.IsSuccessStatusCode) return null;
        var json = await response.Content.ReadAsStringAsync();
        return System.Text.Json.JsonSerializer.Deserialize<ProductDto>(json,
            new System.Text.Json.JsonSerializerOptions { PropertyNameCaseInsensitive = true });
    }
}

public record ProductDto(int Id, string Name, decimal Price);

// Test
var expectedProduct = new ProductDto(1, "Widget", 9.99m);
var json = System.Text.Json.JsonSerializer.Serialize(expectedProduct);

var mockHandler = new Mock<HttpMessageHandler>();
mockHandler.Protected()
    .Setup<Task<HttpResponseMessage>>("SendAsync",
        ItExpr.IsAny<HttpRequestMessage>(), ItExpr.IsAny<CancellationToken>())
    .ReturnsAsync(new HttpResponseMessage
    {
        StatusCode = System.Net.HttpStatusCode.OK,
        Content    = new StringContent(json, System.Text.Encoding.UTF8, "application/json")
    });

var client     = new HttpClient(mockHandler.Object) { BaseAddress = new Uri("https://api.example.com") };
var apiClient  = new ProductApiClient(client);
var product    = await apiClient.GetProductAsync(1);

Assert.NotNull(product);
Assert.Equal("Widget", product!.Name);
Assert.Equal(9.99m, product.Price);
```

---

**Exercise 7 — Count service test**
Write a test for a `UserStatisticsService.GetUserCountAsync()` method that calls `IUserRepository.CountAsync()`. Mock the repository to return 42. Verify `CountAsync` was called once.

```csharp
// First, create the service
public class UserStatisticsService
{
    private readonly IUserRepository _repo;
    public UserStatisticsService(IUserRepository repo) { _repo = repo; }
    public async Task<int> GetUserCountAsync() => await _repo.CountAsync();
}

// Solution
var mockRepo = new Mock<IUserRepository>();
mockRepo.Setup(r => r.CountAsync()).ReturnsAsync(42);

var statsService = new UserStatisticsService(mockRepo.Object);
var count = await statsService.GetUserCountAsync();

Assert.Equal(42, count);
mockRepo.Verify(r => r.CountAsync(), Times.Once);
```

---

**Exercise 8 — Strict mock mode**
Convert the test mocks in Exercise 1 to use `MockBehavior.Strict`. Observe that un-configured calls throw immediately. This is useful to catch missing setups.

```csharp
// Solution — replace
private readonly Mock<IUserRepository> _mockRepo = new Mock<IUserRepository>(MockBehavior.Strict);
private readonly Mock<IEmailService>   _mockEmailService  = new Mock<IEmailService>(MockBehavior.Strict);
private readonly Mock<IPasswordHasher> _mockPasswordHasher = new Mock<IPasswordHasher>(MockBehavior.Strict);

// Now every call to the mock must have a Setup, or Moq throws:
// MockException: IUserRepository.ExistsAsync("alice@test.com") invocation failed with mock behavior Strict.
// This forces you to explicitly configure every dependency your service calls.
```

---

**Exercise 9 — Mock email service: verify body content**
Extend the `SendWelcomeEmailAsync` signature to accept a subject and body. Use `It.Is<string>(s => s.Contains("Welcome"))` in the Verify call to check the email body contains the word "Welcome".

```csharp
// Extended interface
public interface IEmailService
{
    Task SendWelcomeEmailAsync(string email, string name, string subject, string body);
}

// Solution
mockEmailService.Setup(e => e.SendWelcomeEmailAsync(
    It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()))
    .Returns(Task.CompletedTask);

// After act
mockEmailService.Verify(e => e.SendWelcomeEmailAsync(
    It.IsAny<string>(),
    It.IsAny<string>(),
    It.IsAny<string>(),
    It.Is<string>(body => body.Contains("Welcome"))),  // body must contain "Welcome"
    Times.Once
);
```

---

**Exercise 10 — AutoMocker (bonus)**
Install `Moq.AutoMock`. Use `AutoMocker` to automatically create all mocks for `UserService`. Compare the setup code with the manual mock approach.

```bash
dotnet add package Moq.AutoMock
```

```csharp
// Solution
using Moq.AutoMock;

[Fact]
public async Task RegisterAsync_WithAutoMocker_SavesUser()
{
    var mocker = new AutoMocker();

    // Configure specific behaviours
    mocker.GetMock<IUserRepository>()
          .Setup(r => r.ExistsAsync(It.IsAny<string>()))
          .ReturnsAsync(false);
    mocker.GetMock<IUserRepository>()
          .Setup(r => r.SaveAsync(It.IsAny<User>()))
          .Returns(Task.CompletedTask);
    mocker.GetMock<IPasswordHasher>()
          .Setup(h => h.Hash(It.IsAny<string>()))
          .Returns("hash");
    mocker.GetMock<IEmailService>()
          .Setup(e => e.SendWelcomeEmailAsync(It.IsAny<string>(), It.IsAny<string>()))
          .Returns(Task.CompletedTask);

    // AutoMocker creates UserService and injects all mocks automatically
    var sut = mocker.CreateInstance<UserService>();

    var user = await sut.RegisterAsync("Alice", "alice@test.com", "password");

    Assert.Equal("Alice", user.Name);
    mocker.GetMock<IUserRepository>()
          .Verify(r => r.SaveAsync(It.IsAny<User>()), Times.Once);
}
// AutoMocker removes the boilerplate of manually creating and passing each mock
```

---

## Key Takeaways

- A mock is a fake object you control: you configure what it returns and verify how it was called.
- Use `new Mock<T>()` to create a mock, `.Object` to get the usable instance.
- `Setup(...).ReturnsAsync(value)` configures return values for async methods.
- `Verify(...)` asserts that a method was called with specific arguments a specific number of times (`Times.Once`, `Times.Never`, `Times.AtLeastOnce`).
- `It.IsAny<T>()` matches any argument; `It.Is<T>(predicate)` matches arguments satisfying a condition.
- Use `Callback<T>()` to capture arguments passed to a mock method, useful when you need to assert on what was saved or sent.
- For `void async` methods: use `.Returns(Task.CompletedTask)` not `.ReturnsAsync()`.
- `MockBehavior.Strict` causes un-configured calls to throw immediately — useful for finding missing setups.
- Create new mocks per test class, not static mocks — static mocks accumulate state between tests.
- Mock external dependencies (database, email, HTTP) — never mock the class you are testing (the system under test).
