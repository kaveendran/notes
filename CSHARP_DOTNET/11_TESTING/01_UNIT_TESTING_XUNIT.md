# Unit Testing with xUnit

## What is Testing and Why Does it Matter?

Imagine you are a car manufacturer. You build a car and immediately sell it to customers without testing the brakes. Some customers are fine. Some crash. You never know which until it is too late.

Now imagine you have a testing rig in the factory. Before every car leaves, you test the brakes at 30mph, 60mph, and emergency stops. You test them after you change suppliers. You test them whenever someone modifies the braking system. If the brakes fail the test, the car does not leave the factory.

Software tests are that factory rig. They run automatically and tell you immediately when something breaks — before it reaches production.

### Types of Tests

| Type | What it tests | Speed | Reliability | Example |
|---|---|---|---|---|
| Unit | One class/method in isolation | Very fast (ms) | Very high | `CalculateDiscount(100) == 10` |
| Integration | Multiple components together | Medium (seconds) | High | API endpoint + database |
| End-to-End | Entire system, real browser/client | Slow (minutes) | Lower | User signs up and places order |

Start with a lot of unit tests, fewer integration tests, and very few E2E tests. This is the "testing pyramid".

---

## xUnit: The .NET Testing Framework

xUnit is the most popular .NET testing framework. It is used by the .NET team themselves to test ASP.NET Core and EF Core.

Key concepts:
- **`[Fact]`** — a test that always runs with the same fixed input
- **`[Theory]`** with `[InlineData]` — a parameterised test that runs multiple times with different inputs
- **Arrange–Act–Assert (AAA)** — the three-step structure every test follows

---

## Project Setup

```bash
# Create a solution
dotnet new sln -n TestingDemo
dotnet sln add TestingDemo

# Create the project to be tested
dotnet new classlib -n TestingDemo.Library
dotnet sln add TestingDemo.Library/TestingDemo.Library.csproj

# Create the test project
dotnet new xunit -n TestingDemo.Tests
dotnet sln add TestingDemo.Tests/TestingDemo.Tests.csproj

# Add a reference so tests can access the library under test
dotnet add TestingDemo.Tests/TestingDemo.Tests.csproj reference TestingDemo.Library/TestingDemo.Library.csproj

# Run tests
dotnet test
```

---

## Arrange–Act–Assert Pattern

Every test has three phases:

1. **Arrange** — set up the system under test and its inputs
2. **Act** — perform the action being tested
3. **Assert** — verify the result is what you expected

```csharp
[Fact]
public void Add_TwoPositiveNumbers_ReturnsCorrectSum()
{
    // Arrange — set up the inputs
    var calculator = new Calculator();
    int a = 5;
    int b = 3;

    // Act — call the method under test
    int result = calculator.Add(a, b);

    // Assert — verify the output
    Assert.Equal(8, result);  // expected, actual
}
```

---

## Test Naming Convention

Good test names read like documentation. Follow this pattern:

**`MethodUnderTest_Scenario_ExpectedResult`**

```
Add_TwoPositiveNumbers_ReturnsCorrectSum
Add_NegativeAndPositive_ReturnsCorrectDifference
Divide_ByZero_ThrowsDivideByZeroException
Discount_OrderOver100_AppliesTenPercentDiscount
Discount_OrderUnder100_AppliesNoDiscount
Register_DuplicateEmail_ThrowsInvalidOperationException
```

Reading just the test names should tell you exactly what the code does.

---

## The Code Under Test

```csharp
// TestingDemo.Library/Calculator.cs
public class Calculator
{
    public int Add(int a, int b) => a + b;
    public int Subtract(int a, int b) => a - b;
    public int Multiply(int a, int b) => a * b;

    public double Divide(int numerator, int denominator)
    {
        if (denominator == 0)
            throw new DivideByZeroException("Cannot divide by zero");
        return (double)numerator / denominator;
    }

    public double CalculateAverage(IEnumerable<int> numbers)
    {
        var list = numbers.ToList();
        if (list.Count == 0)
            throw new ArgumentException("Cannot calculate average of empty collection");
        return list.Average();
    }
}
```

```csharp
// TestingDemo.Library/ShoppingCart.cs
public class ShoppingCart
{
    private readonly List<CartItem> _items = new();

    public IReadOnlyList<CartItem> Items => _items;
    public int ItemCount => _items.Count;

    public void AddItem(string productName, decimal price, int quantity = 1)
    {
        if (string.IsNullOrWhiteSpace(productName))
            throw new ArgumentException("Product name cannot be empty");
        if (price <= 0)
            throw new ArgumentException("Price must be positive");
        if (quantity <= 0)
            throw new ArgumentException("Quantity must be positive");

        var existing = _items.FirstOrDefault(i => i.ProductName == productName);
        if (existing is not null)
        {
            // Update quantity instead of adding duplicate
            _items.Remove(existing);
            _items.Add(existing with { Quantity = existing.Quantity + quantity });
        }
        else
        {
            _items.Add(new CartItem(productName, price, quantity));
        }
    }

    public bool RemoveItem(string productName)
    {
        var item = _items.FirstOrDefault(i => i.ProductName == productName);
        if (item is null) return false;
        _items.Remove(item);
        return true;
    }

    public void Clear() => _items.Clear();

    public decimal GetSubtotal() => _items.Sum(i => i.Price * i.Quantity);

    public decimal GetTotal(decimal taxRate = 0.20m)
    {
        if (taxRate < 0 || taxRate > 1)
            throw new ArgumentException("Tax rate must be between 0 and 1");
        return GetSubtotal() * (1 + taxRate);
    }

    public decimal ApplyDiscount(decimal discountPercent)
    {
        if (discountPercent < 0 || discountPercent > 100)
            throw new ArgumentException("Discount must be between 0 and 100");
        return GetSubtotal() * (1 - discountPercent / 100);
    }
}

public record CartItem(string ProductName, decimal Price, int Quantity);
```

```csharp
// TestingDemo.Library/StringUtilities.cs
public static class StringUtilities
{
    public static string Reverse(string input)
    {
        if (input is null) throw new ArgumentNullException(nameof(input));
        return new string(input.Reverse().ToArray());
    }

    public static bool IsPalindrome(string input)
    {
        if (string.IsNullOrEmpty(input)) return true;
        var clean = input.ToLower().Where(char.IsLetterOrDigit).ToArray();
        return clean.SequenceEqual(clean.Reverse());
    }

    public static string TruncateWithEllipsis(string input, int maxLength)
    {
        if (maxLength < 3) throw new ArgumentException("maxLength must be at least 3");
        if (input.Length <= maxLength) return input;
        return input[..(maxLength - 3)] + "...";
    }

    public static IEnumerable<string> WordWrap(string text, int lineWidth)
    {
        var words = text.Split(' ');
        var currentLine = new System.Text.StringBuilder();

        foreach (var word in words)
        {
            if (currentLine.Length + word.Length + 1 > lineWidth && currentLine.Length > 0)
            {
                yield return currentLine.ToString().TrimEnd();
                currentLine.Clear();
            }
            currentLine.Append(word + " ");
        }

        if (currentLine.Length > 0)
            yield return currentLine.ToString().TrimEnd();
    }
}
```

---

## Writing Tests with [Fact]

```csharp
// TestingDemo.Tests/CalculatorTests.cs
public class CalculatorTests
{
    // Create a fresh Calculator for each test (no shared state)
    private readonly Calculator _sut = new Calculator();  // sut = System Under Test

    [Fact]
    public void Add_TwoPositiveIntegers_ReturnsSum()
    {
        // Arrange
        int a = 5, b = 3;

        // Act
        int result = _sut.Add(a, b);

        // Assert
        Assert.Equal(8, result);
    }

    [Fact]
    public void Add_NegativeAndPositiveNumber_ReturnsCorrectResult()
    {
        var result = _sut.Add(-5, 10);
        Assert.Equal(5, result);
    }

    [Fact]
    public void Divide_ByZero_ThrowsDivideByZeroException()
    {
        // Assert.Throws<T>() verifies an exception is thrown
        // If no exception is thrown, the test FAILS
        var exception = Assert.Throws<DivideByZeroException>(() => _sut.Divide(10, 0));
        Assert.Equal("Cannot divide by zero", exception.Message);
    }

    [Fact]
    public void Divide_TenByTwo_ReturnsFive()
    {
        double result = _sut.Divide(10, 2);
        Assert.Equal(5.0, result);
    }

    [Fact]
    public void CalculateAverage_EmptyList_ThrowsArgumentException()
    {
        Assert.Throws<ArgumentException>(() =>
            _sut.CalculateAverage(new List<int>())
        );
    }

    [Fact]
    public void CalculateAverage_ThreeNumbers_ReturnsCorrectAverage()
    {
        double result = _sut.CalculateAverage(new[] { 10, 20, 30 });
        Assert.Equal(20.0, result);
    }
}
```

---

## Parameterised Tests with [Theory] and [InlineData]

When the same test logic should run with multiple inputs, use `[Theory]` instead of writing separate tests for each case.

```csharp
// TestingDemo.Tests/CalculatorTheoryTests.cs
public class CalculatorTheoryTests
{
    private readonly Calculator _sut = new Calculator();

    // [InlineData] provides one set of parameters per test run
    [Theory]
    [InlineData(2, 3, 5)]
    [InlineData(-1, 1, 0)]
    [InlineData(0, 0, 0)]
    [InlineData(100, -50, 50)]
    [InlineData(int.MaxValue, 0, int.MaxValue)]
    public void Add_VariousInputs_ReturnsCorrectSum(int a, int b, int expected)
    {
        int result = _sut.Add(a, b);
        Assert.Equal(expected, result);
        // This single test method runs 5 times with different values
    }

    [Theory]
    [InlineData(10, 2, 5.0)]
    [InlineData(9, 3, 3.0)]
    [InlineData(1, 4, 0.25)]
    [InlineData(-10, 2, -5.0)]
    public void Divide_ValidInputs_ReturnsCorrectQuotient(int numerator, int denominator, double expected)
    {
        double result = _sut.Divide(numerator, denominator);
        Assert.Equal(expected, result, precision: 10);
    }

    // MemberData: use a static method or property to provide complex test data
    public static IEnumerable<object[]> AverageTestData()
    {
        yield return new object[] { new[] { 1, 2, 3 }, 2.0 };
        yield return new object[] { new[] { 10 }, 10.0 };
        yield return new object[] { new[] { -5, 5 }, 0.0 };
        yield return new object[] { new[] { 1, 1, 1, 1 }, 1.0 };
    }

    [Theory]
    [MemberData(nameof(AverageTestData))]
    public void CalculateAverage_VariousInputs_ReturnsCorrectAverage(int[] numbers, double expected)
    {
        double result = _sut.CalculateAverage(numbers);
        Assert.Equal(expected, result);
    }
}
```

---

## xUnit Assert Methods

```csharp
// Common assertion methods
Assert.Equal(expected, actual);                    // value equality
Assert.NotEqual(unexpected, actual);
Assert.True(condition);                             // condition is true
Assert.False(condition);
Assert.Null(value);
Assert.NotNull(value);
Assert.Empty(collection);                          // collection has no elements
Assert.NotEmpty(collection);
Assert.Contains(expected, collection);             // collection contains item
Assert.DoesNotContain(unexpected, collection);
Assert.Single(collection);                         // collection has exactly 1 element
Assert.Equal(expectedCount, collection.Count());
Assert.IsType<ExpectedType>(value);                // value is exactly ExpectedType
Assert.IsAssignableFrom<BaseType>(value);          // value is BaseType or derived
Assert.Throws<ExceptionType>(action);              // action throws this exception type
Assert.ThrowsAsync<ExceptionType>(asyncAction);    // async version
Assert.StartsWith("prefix", str);
Assert.EndsWith("suffix", str);
Assert.Matches("pattern", str);                    // regex match
Assert.InRange(value, low, high);                  // low <= value <= high
```

---

## Shopping Cart Tests

```csharp
// TestingDemo.Tests/ShoppingCartTests.cs
public class ShoppingCartTests
{
    // Create a fresh cart for every test — each test is independent
    private readonly ShoppingCart _cart = new ShoppingCart();

    [Fact]
    public void AddItem_NewProduct_IncreasesItemCount()
    {
        _cart.AddItem("Widget", 9.99m);
        Assert.Equal(1, _cart.ItemCount);
    }

    [Fact]
    public void AddItem_SameProductTwice_CombinesQuantity()
    {
        _cart.AddItem("Widget", 9.99m, 2);
        _cart.AddItem("Widget", 9.99m, 3);

        // Still one distinct item, but quantity is 5
        Assert.Equal(1, _cart.ItemCount);
        Assert.Equal(5, _cart.Items[0].Quantity);
    }

    [Fact]
    public void AddItem_EmptyProductName_ThrowsArgumentException()
    {
        Assert.Throws<ArgumentException>(() => _cart.AddItem("", 9.99m));
    }

    [Fact]
    public void AddItem_NegativePrice_ThrowsArgumentException()
    {
        Assert.Throws<ArgumentException>(() => _cart.AddItem("Widget", -1m));
    }

    [Fact]
    public void AddItem_ZeroPrice_ThrowsArgumentException()
    {
        Assert.Throws<ArgumentException>(() => _cart.AddItem("Widget", 0m));
    }

    [Fact]
    public void RemoveItem_ExistingItem_ReturnsTrueAndRemovesItem()
    {
        _cart.AddItem("Widget", 9.99m);

        bool removed = _cart.RemoveItem("Widget");

        Assert.True(removed);
        Assert.Equal(0, _cart.ItemCount);
    }

    [Fact]
    public void RemoveItem_NonExistentItem_ReturnsFalse()
    {
        bool removed = _cart.RemoveItem("NonExistent");
        Assert.False(removed);
    }

    [Fact]
    public void GetSubtotal_TwoItems_ReturnsCorrectSum()
    {
        _cart.AddItem("Widget",  10.00m, 2);  // 2 × 10 = 20
        _cart.AddItem("Gadget",  5.00m,  3);  // 3 ×  5 = 15
        // Total = 35

        decimal subtotal = _cart.GetSubtotal();

        Assert.Equal(35.00m, subtotal);
    }

    [Fact]
    public void GetTotal_WithDefaultTax_IncludesTwentyPercent()
    {
        _cart.AddItem("Widget", 100.00m);  // subtotal = 100

        decimal total = _cart.GetTotal();  // 100 * 1.20 = 120

        Assert.Equal(120.00m, total);
    }

    [Fact]
    public void GetTotal_InvalidTaxRate_ThrowsArgumentException()
    {
        _cart.AddItem("Widget", 100.00m);
        Assert.Throws<ArgumentException>(() => _cart.GetTotal(taxRate: 1.5m));
    }

    [Theory]
    [InlineData(10, 90.00)]   // 10% off £100 = £90
    [InlineData(25, 75.00)]   // 25% off £100 = £75
    [InlineData(50, 50.00)]   // 50% off £100 = £50
    [InlineData(0,  100.00)]  // 0% off = no change
    public void ApplyDiscount_VariousRates_ReturnsCorrectTotal(decimal discount, decimal expected)
    {
        _cart.AddItem("Widget", 100.00m);

        decimal result = _cart.ApplyDiscount(discount);

        Assert.Equal(expected, result);
    }

    [Fact]
    public void Clear_CartWithItems_RemovesAllItems()
    {
        _cart.AddItem("Widget", 10.00m);
        _cart.AddItem("Gadget", 20.00m);

        _cart.Clear();

        Assert.Equal(0, _cart.ItemCount);
        Assert.Empty(_cart.Items);
    }
}
```

---

## Test Fixtures: Sharing Setup Between Tests

```csharp
// When creating the system under test is expensive (database connection, file setup),
// use a fixture to create it once and share across tests in a class

// A fixture class — created once per test class
public class DatabaseFixture : IDisposable
{
    public string DatabasePath { get; }

    public DatabaseFixture()
    {
        DatabasePath = Path.GetTempFileName() + ".db";
        // Expensive setup: create and seed a database
        Console.WriteLine($"Setting up test database: {DatabasePath}");
    }

    public void Dispose()
    {
        // Clean up: delete the test database file
        if (File.Exists(DatabasePath))
            File.Delete(DatabasePath);
        Console.WriteLine("Test database cleaned up");
    }
}

// Test class that shares the fixture
public class DatabaseTests : IClassFixture<DatabaseFixture>
{
    private readonly DatabaseFixture _fixture;

    // xUnit injects the fixture via constructor — same instance for all tests in this class
    public DatabaseTests(DatabaseFixture fixture)
    {
        _fixture = fixture;
    }

    [Fact]
    public void Test_UsesDatabasePath()
    {
        Assert.NotNull(_fixture.DatabasePath);
        Assert.True(_fixture.DatabasePath.EndsWith(".db"));
    }
}
```

---

## What Makes Code Testable?

Some code is easy to test. Some code is nearly impossible. The difference comes down to design.

### Hard to test (avoid these patterns)

```csharp
// BAD: static dependencies — cannot be substituted in tests
public class OrderProcessor
{
    public void ProcessOrder(Order order)
    {
        // Direct static call — impossible to intercept in tests
        EmailSender.SendEmail(order.CustomerEmail, "Order confirmed");
        DatabaseHelper.SaveOrder(order);
        Logger.Log($"Order {order.Id} processed");
    }
}

// BAD: new-ing up dependencies inside the class
public class OrderService
{
    private readonly EmailService _emailService = new EmailService();  // hard-coded

    // In tests, you cannot swap _emailService for a fake — it is baked in
}
```

### Easy to test (follow these patterns)

```csharp
// GOOD: dependencies injected via constructor
// Tests inject fake implementations
public class OrderService
{
    private readonly IEmailService  _emailService;
    private readonly IOrderRepository _repository;

    public OrderService(IEmailService emailService, IOrderRepository repository)
    {
        _emailService = emailService;
        _repository   = repository;
    }

    public async Task ProcessOrderAsync(Order order)
    {
        await _repository.SaveAsync(order);
        await _emailService.SendConfirmationAsync(order.CustomerEmail);
    }
}

// In tests: inject a fake email service that does not actually send emails
// In production: inject the real SMTP email service
```

---

## Testing Async Methods

```csharp
// TestingDemo.Library/AsyncCalculator.cs
public class AsyncCalculator
{
    public async Task<int> AddAsync(int a, int b)
    {
        await Task.Delay(1);  // simulates async I/O
        return a + b;
    }

    public async Task<double> DivideAsync(int numerator, int denominator)
    {
        await Task.Delay(1);
        if (denominator == 0) throw new DivideByZeroException();
        return (double)numerator / denominator;
    }
}

// Test async methods with async Task tests
public class AsyncCalculatorTests
{
    private readonly AsyncCalculator _sut = new AsyncCalculator();

    [Fact]
    public async Task AddAsync_TwoNumbers_ReturnsSum()
    {
        // xUnit supports async tests natively — just make the test method async Task
        int result = await _sut.AddAsync(5, 3);
        Assert.Equal(8, result);
    }

    [Fact]
    public async Task DivideAsync_ByZero_ThrowsDivideByZeroException()
    {
        // Use Assert.ThrowsAsync for async methods
        await Assert.ThrowsAsync<DivideByZeroException>(
            () => _sut.DivideAsync(10, 0)
        );
    }
}
```

---

## Test Coverage

Code coverage measures what percentage of your code is executed during tests. 80% coverage is a common goal.

```bash
# Install the coverage tool
dotnet add package coverlet.collector

# Run tests and collect coverage
dotnet test --collect:"XPlat Code Coverage"

# Generate a readable HTML report (install reportgenerator first)
dotnet tool install -g dotnet-reportgenerator-globaltool
reportgenerator -reports:"**/coverage.cobertura.xml" -targetdir:"coveragereport" -reporttypes:Html

# Open coveragereport/index.htm to see which lines are not tested
```

**Coverage is a useful indicator but not the goal.** 100% coverage with tests that do not assert anything meaningful is worthless. Focus on testing behaviour, not lines.

---

## Common Mistakes and How to Fix Them

### Mistake 1: Shared state between tests

```csharp
// BAD: tests depend on each other — order matters, state leaks
public class CartTests
{
    private static ShoppingCart _cart = new ShoppingCart();  // static — shared!

    [Fact]
    public void Test1_AddItem() { _cart.AddItem("Widget", 10); }  // adds item

    [Fact]
    public void Test2_CheckEmpty()
    {
        Assert.Equal(0, _cart.ItemCount);  // FAILS if Test1 ran first!
    }
}

// Fix: create a new instance per test
public class CartTests
{
    private readonly ShoppingCart _cart = new ShoppingCart();  // fresh per test
}
```

### Mistake 2: Testing implementation details

```csharp
// BAD: testing how the code works internally
[Fact]
public void Add_UsesPlusOperator()
{
    // This tests nothing useful — it is testing the implementation, not the behaviour
    var calc = new Calculator();
    // Cannot even write this — there is nothing to assert about "using +"
}

// GOOD: test the observable behaviour
[Fact]
public void Add_TwoNumbers_ReturnsTheirSum()
{
    Assert.Equal(8, new Calculator().Add(5, 3));
}
```

### Mistake 3: Multiple Act/Assert in one test

```csharp
// BAD: when this test fails, which assertion caused it?
[Fact]
public void Cart_MultipleOperations()
{
    var cart = new ShoppingCart();
    cart.AddItem("Widget", 10);
    Assert.Equal(1, cart.ItemCount);     // assertion 1
    cart.RemoveItem("Widget");
    Assert.Equal(0, cart.ItemCount);     // assertion 2
    cart.AddItem("Gadget", 20);
    Assert.Equal(20, cart.GetSubtotal()); // assertion 3
    // Which step failed?
}

// GOOD: one logical concept per test
[Fact]
public void AddItem_SingleItem_CountIsOne() { ... }
[Fact]
public void RemoveItem_AfterAdd_CountIsZero() { ... }
[Fact]
public void GetSubtotal_SingleItem_ReturnsItemPrice() { ... }
```

### Mistake 4: Not testing edge cases

```csharp
// Always test: happy path AND edge cases AND error cases
[Fact] public void Divide_PositiveNumbers_ReturnsQuotient() { ... }    // happy path
[Fact] public void Divide_ByZero_ThrowsException() { ... }             // error case
[Fact] public void Divide_NegativeNumerator_ReturnsNegativeResult() { ... } // edge case
[Fact] public void Divide_BothNegative_ReturnsPositiveResult() { ... }     // edge case
```

---

## Exercises

---

**Exercise 1 — Calculator tests**
Write all tests for `Calculator.Multiply`. Include normal cases, zero, negatives, and overflow.

```csharp
// Solution
public class CalculatorMultiplyTests
{
    private readonly Calculator _sut = new Calculator();

    [Theory]
    [InlineData(3, 4, 12)]
    [InlineData(-3, 4, -12)]
    [InlineData(-3, -4, 12)]
    [InlineData(0, 999, 0)]
    [InlineData(1, 42, 42)]
    public void Multiply_VariousInputs_ReturnsCorrectProduct(int a, int b, int expected)
        => Assert.Equal(expected, _sut.Multiply(a, b));
}
```

---

**Exercise 2 — String utility tests**
Write all tests for `StringUtilities.IsPalindrome`. Test: normal palindrome, case-insensitive, with spaces, non-palindrome, empty string, single character.

```csharp
// Solution
public class StringUtilitiesTests
{
    [Theory]
    [InlineData("racecar",  true)]
    [InlineData("Racecar",  true)]   // case-insensitive
    [InlineData("A man a plan a canal Panama", true)]  // with spaces
    [InlineData("hello",    false)]
    [InlineData("",         true)]   // empty is technically palindrome
    [InlineData("a",        true)]   // single char
    [InlineData("ab",       false)]
    public void IsPalindrome_VariousInputs_ReturnsExpected(string input, bool expected)
        => Assert.Equal(expected, StringUtilities.IsPalindrome(input));
}
```

---

**Exercise 3 — Exception testing**
Test `StringUtilities.Reverse(null)` throws `ArgumentNullException`. Test `TruncateWithEllipsis` with maxLength < 3 throws `ArgumentException`.

```csharp
// Solution
[Fact]
public void Reverse_NullInput_ThrowsArgumentNullException()
    => Assert.Throws<ArgumentNullException>(() => StringUtilities.Reverse(null!));

[Fact]
public void TruncateWithEllipsis_MaxLengthLessThan3_ThrowsArgumentException()
    => Assert.Throws<ArgumentException>(() => StringUtilities.TruncateWithEllipsis("hello", 2));
```

---

**Exercise 4 — Theory with InlineData**
Write a Theory test for `TruncateWithEllipsis` with at least 5 cases: short string unchanged, exact length unchanged, one over max length gets truncated.

```csharp
// Solution
[Theory]
[InlineData("Hello",     10, "Hello")]      // shorter than max — unchanged
[InlineData("Hello",      5, "Hello")]      // equal to max — unchanged
[InlineData("Hello!",     5, "He...")]      // one over — truncated
[InlineData("Hello World", 8, "Hello...")]  // well over max
[InlineData("Hi",         3, "Hi")]         // very short — unchanged
public void TruncateWithEllipsis_VariousLengths_TruncatesCorrectly(string input, int max, string expected)
    => Assert.Equal(expected, StringUtilities.TruncateWithEllipsis(input, max));
```

---

**Exercise 5 — Shopping cart full test suite**
Write tests covering: adding items, removing items, getting subtotal with multiple items, getting total with tax, applying discounts, clearing cart.

```csharp
// Solution (key tests — combine with tests from the ShoppingCartTests class above)
[Fact]
public void GetSubtotal_EmptyCart_ReturnsZero()
{
    var cart = new ShoppingCart();
    Assert.Equal(0m, cart.GetSubtotal());
}

[Theory]
[InlineData(0.10, 110.00)]   // 10% tax
[InlineData(0.20, 120.00)]   // 20% tax
[InlineData(0.00, 100.00)]   // no tax
public void GetTotal_WithTax_ReturnsSubtotalPlusTax(decimal taxRate, decimal expected)
{
    var cart = new ShoppingCart();
    cart.AddItem("Widget", 100.00m);
    Assert.Equal(expected, cart.GetTotal(taxRate));
}
```

---

**Exercise 6 — Async test**
Write an async test class for `AsyncCalculator`. Test `AddAsync` with three different input pairs using Theory. Test `DivideAsync` by zero.

```csharp
// Solution
public class AsyncCalculatorTests
{
    private readonly AsyncCalculator _sut = new AsyncCalculator();

    [Theory]
    [InlineData(1, 2, 3)]
    [InlineData(0, 0, 0)]
    [InlineData(-5, 10, 5)]
    public async Task AddAsync_VariousInputs_ReturnsSum(int a, int b, int expected)
    {
        int result = await _sut.AddAsync(a, b);
        Assert.Equal(expected, result);
    }

    [Fact]
    public async Task DivideAsync_ByZero_ThrowsDivideByZeroException()
        => await Assert.ThrowsAsync<DivideByZeroException>(() => _sut.DivideAsync(10, 0));
}
```

---

**Exercise 7 — Test IsPalindrome with MemberData**
Add a `MemberData` source with 8 test cases for palindromes including non-ASCII characters.

```csharp
// Solution
public static IEnumerable<object[]> PalindromeTestCases()
{
    yield return new object[] { "madam",      true  };
    yield return new object[] { "level",      true  };
    yield return new object[] { "world",      false };
    yield return new object[] { "12321",      true  };
    yield return new object[] { "12345",      false };
    yield return new object[] { "Was it a car or a cat I saw", true };
    yield return new object[] { "   ",        true  };  // only spaces — no letters
    yield return new object[] { "Never odd or even", true };
}

[Theory]
[MemberData(nameof(PalindromeTestCases))]
public void IsPalindrome_MemberData_ReturnsExpected(string input, bool expected)
    => Assert.Equal(expected, StringUtilities.IsPalindrome(input));
```

---

**Exercise 8 — Test a domain entity**
Write tests for the `Money` value object from the Clean Architecture file. Test: creation with valid values, creation with negative amount throws DomainException, adding two same-currency Money values, adding different currencies throws.

```csharp
// Solution
public class MoneyTests
{
    [Fact]
    public void Money_ValidAmount_CreatesSuccessfully()
    {
        var money = new Money(100m, "GBP");
        Assert.Equal(100m, money.Amount);
        Assert.Equal("GBP", money.Currency);
    }

    [Fact]
    public void Money_NegativeAmount_ThrowsDomainException()
        => Assert.Throws<DomainException>(() => new Money(-1m, "GBP"));

    [Fact]
    public void Add_SameCurrency_ReturnsSumWithSameCurrency()
    {
        var a = new Money(50m, "GBP");
        var b = new Money(30m, "GBP");
        var result = a.Add(b);
        Assert.Equal(80m, result.Amount);
        Assert.Equal("GBP", result.Currency);
    }

    [Fact]
    public void Add_DifferentCurrencies_ThrowsDomainException()
    {
        var gbp = new Money(50m, "GBP");
        var usd = new Money(30m, "USD");
        Assert.Throws<DomainException>(() => gbp.Add(usd));
    }
}
```

---

**Exercise 9 — Coverage goal**
Run `dotnet test --collect:"XPlat Code Coverage"` on your test project. Aim to understand what percentage of Calculator and ShoppingCart is covered. List two methods that are not yet covered and write tests for them.

```csharp
// Example: if Cart.Clear() is uncovered, write:
[Fact]
public void Clear_PopulatedCart_IsEmpty()
{
    var cart = new ShoppingCart();
    cart.AddItem("Widget", 9.99m);
    cart.AddItem("Gadget", 14.99m);

    cart.Clear();

    Assert.Equal(0, cart.ItemCount);
    Assert.Equal(0m, cart.GetSubtotal());
}
```

---

**Exercise 10 — WordWrap tests**
Write at least 4 tests for `StringUtilities.WordWrap`. Include: text that fits on one line, text that wraps to exactly two lines, very long single word.

```csharp
// Solution
public class WordWrapTests
{
    [Fact]
    public void WordWrap_ShortText_SingleLine()
    {
        var result = StringUtilities.WordWrap("Hello World", 20).ToList();
        Assert.Single(result);
        Assert.Equal("Hello World", result[0]);
    }

    [Fact]
    public void WordWrap_LongText_WrapsToMultipleLines()
    {
        var result = StringUtilities.WordWrap("Hello World foo bar", 12).ToList();
        Assert.Equal(2, result.Count);
        Assert.Equal("Hello World", result[0]);
        Assert.Equal("foo bar", result[1]);
    }

    [Fact]
    public void WordWrap_EmptyString_ReturnsNoLines()
    {
        var result = StringUtilities.WordWrap("", 10).ToList();
        Assert.Empty(result);
    }

    [Fact]
    public void WordWrap_SingleWord_ReturnsSingleLine()
    {
        var result = StringUtilities.WordWrap("Supercalifragilistic", 10).ToList();
        Assert.Single(result);  // can't split mid-word
    }
}
```

---

**Exercise 11 — Test naming exercise**
The following test names are bad. Rewrite them following the `MethodName_Scenario_ExpectedResult` convention.

```
Test1() → Add_TwoPositiveIntegers_ReturnsCorrectSum
TestException() → Divide_ByZero_ThrowsDivideByZeroException
CartTest() → AddItem_ValidProduct_IncreasesItemCount
DiscountTest() → ApplyDiscount_FiftyPercent_HalvesSubtotal
NullTest() → Reverse_NullInput_ThrowsArgumentNullException
```

---

**Exercise 12 — Fixture usage**
Create a `StringUtilitiesFixture` that pre-computes a list of 100 test palindromes. Use `IClassFixture<StringUtilitiesFixture>` so the list is built only once for all tests in the class.

```csharp
// Solution
public class StringUtilitiesFixture
{
    public IReadOnlyList<string> KnownPalindromes { get; }

    public StringUtilitiesFixture()
    {
        // Expensive computation — only done once
        KnownPalindromes = Enumerable.Range(1, 100)
            .Select(i => BuildPalindrome(i))
            .ToList();
    }

    private static string BuildPalindrome(int seed)
    {
        var half = seed.ToString();
        return half + new string(half.Reverse().ToArray());
    }
}

public class PalindromeFixtureTests : IClassFixture<StringUtilitiesFixture>
{
    private readonly StringUtilitiesFixture _fixture;
    public PalindromeFixtureTests(StringUtilitiesFixture fixture) { _fixture = fixture; }

    [Fact]
    public void AllKnownPalindromes_ReturnTrue()
    {
        foreach (var palindrome in _fixture.KnownPalindromes)
            Assert.True(StringUtilities.IsPalindrome(palindrome), $"Expected '{palindrome}' to be palindrome");
    }
}
```

---

## Key Takeaways

- Tests are executable documentation: the test names describe what the code does, and the tests prove it.
- Follow Arrange–Act–Assert: set up, run, check. Every test has these three phases.
- Name tests as `MethodName_Scenario_ExpectedResult` — reading the test name should tell you what it verifies.
- `[Fact]` for single test cases. `[Theory]` with `[InlineData]` or `[MemberData]` for multiple input combinations.
- Each test should be independent: create a fresh object for each test, never share mutable state between tests.
- Test behaviour, not implementation: assert on outputs and side effects, not on how internal methods are called.
- Async tests are fully supported: make the test method `async Task` and use `await` naturally.
- Code is testable when dependencies are injected (DI) rather than created inside the class. Static calls and `new` inside methods make testing painful.
- `Assert.Throws<T>` and `Assert.ThrowsAsync<T>` verify that exceptions are thrown as expected.
- Aim for 80%+ coverage, but coverage is a means not an end. Bad tests with 100% coverage are worse than good tests with 80%.
