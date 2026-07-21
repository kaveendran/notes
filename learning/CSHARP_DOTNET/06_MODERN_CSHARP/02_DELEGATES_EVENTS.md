# Delegates and Events

## What Is a Delegate?

Normally, a variable holds data: a number, a string, an object. But what if a variable could hold a **method** — a piece of behavior?

That's a delegate.

Real-world analogy: Think of a delegate like a business card that says "call me when you need this specific service." You can hand the card to someone, they put it in their pocket, and they call that number later when they need it. They don't know who's on the other end — they just know the card represents "someone who can do this thing."

In programming terms: a delegate is a **type-safe reference to a method**. You can pass methods as arguments, store them in variables, and call them later.

---

## Why Is This Useful?

Without delegates, to customize behavior you'd need inheritance and overriding — which is heavy. Delegates let you say: "Here's a method. Do your thing, but when you get to step 3, call THIS method."

Example: sorting a list. The sort algorithm is fixed, but you want to control HOW items are compared. You pass a delegate (the comparison logic) to the sort method.

```csharp
List<int> numbers = new List<int> { 5, 2, 8, 1, 9, 3 };

// Sort ascending — pass a method that defines "less than"
numbers.Sort((a, b) => a - b);
// [1, 2, 3, 5, 8, 9]

// Sort descending — pass a different method
numbers.Sort((a, b) => b - a);
// [9, 8, 5, 3, 2, 1]
```

The sort algorithm doesn't change. Only the comparison behavior (the delegate) changes.

---

## Defining a Delegate Type

A delegate type declares the **signature** (return type and parameters) of the methods it can refer to.

```csharp
// Define a delegate type
// This delegate represents any method that:
// - Takes two ints
// - Returns an int
delegate int MathOperation(int a, int b);

// Now create methods that match this signature
static int Add(int a, int b)       { return a + b; }
static int Subtract(int a, int b)  { return a - b; }
static int Multiply(int a, int b)  { return a * b; }
```

```csharp
// Create a delegate variable and assign a method to it
MathOperation operation = Add; // 'operation' now holds a reference to Add()

int result = operation(10, 5); // Calls Add(10, 5)
Console.WriteLine(result);     // 15

// Swap to a different method
operation = Subtract;
result = operation(10, 5);     // Calls Subtract(10, 5)
Console.WriteLine(result);     // 5

operation = Multiply;
result = operation(10, 5);     // Calls Multiply(10, 5)
Console.WriteLine(result);     // 50
```

> **What do you think happens?** If you try to assign `operation = SomeMethodThatReturnsString`, what happens?
>
> **Answer:** Compile error. Delegates are type-safe. `MathOperation` only accepts methods that take two ints and return an int. Any other signature won't compile.

---

## Built-in Delegate Types: Func, Action, Predicate

Defining your own delegate types is rarely necessary. C# provides three versatile built-in delegate types:

### `Action<T>` — Methods that return void

```csharp
// Action — no parameters, no return value
Action greet = () => Console.WriteLine("Hello!");
greet(); // Hello!

// Action<T> — one parameter, no return value
Action<string> greetName = name => Console.WriteLine($"Hello, {name}!");
greetName("Alice"); // Hello, Alice!

// Action<T1, T2> — two parameters, no return value
Action<string, int> printRepeat = (text, times) =>
{
    for (int i = 0; i < times; i++) Console.WriteLine(text);
};
printRepeat("Hello", 3); // Hello Hello Hello (on separate lines)
```

### `Func<T, TResult>` — Methods that return a value

```csharp
// Func<TResult> — no parameters, returns TResult
Func<int> getRandom = () => new Random().Next(1, 100);
Console.WriteLine(getRandom()); // Some random number

// Func<T, TResult> — one parameter, returns TResult
Func<int, int> square = x => x * x;
Console.WriteLine(square(5)); // 25

// Func<T1, T2, TResult> — two parameters, returns TResult
Func<double, double, double> hypotenuse = (a, b) => Math.Sqrt(a * a + b * b);
Console.WriteLine(hypotenuse(3, 4)); // 5

// Func<string, bool> — takes a string, returns bool
Func<string, bool> isLong = s => s.Length > 10;
Console.WriteLine(isLong("Hello"));         // False
Console.WriteLine(isLong("Hello World!")); // True
```

### `Predicate<T>` — A special case: takes T, returns bool

```csharp
// Predicate<T> is essentially Func<T, bool> — returns true/false based on condition
Predicate<int> isEven = n => n % 2 == 0;
Console.WriteLine(isEven(4)); // True
Console.WriteLine(isEven(7)); // False

Predicate<string> isShort = s => s.Length <= 5;
Console.WriteLine(isShort("Hi"));     // True
Console.WriteLine(isShort("Hello World")); // False
```

---

## Passing Delegates as Parameters

This is the big payoff — passing behavior as arguments:

```csharp
static void Transform(int[] numbers, Func<int, int> transform)
{
    for (int i = 0; i < numbers.Length; i++)
    {
        numbers[i] = transform(numbers[i]); // Apply whatever function was passed in
    }
}

static void FilterAndPrint(int[] numbers, Predicate<int> filter)
{
    foreach (int n in numbers)
    {
        if (filter(n)) // Only print if the predicate returns true
            Console.Write($"{n} ");
    }
    Console.WriteLine();
}
```

```csharp
int[] nums = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

// Double every number
Transform(nums, x => x * 2);
FilterAndPrint(nums, n => true); // Print all: 2 4 6 8 10 12 14 16 18 20

// Filter: only numbers > 10
FilterAndPrint(nums, n => n > 10); // 12 14 16 18 20

// Filter: only even numbers
FilterAndPrint(nums, n => n % 2 == 0); // 2 4 6 8 10 12 14 16 18 20
```

---

## Multicast Delegates — One Variable, Many Methods

A delegate variable can hold references to **multiple methods**. When called, it calls them all in order.

```csharp
Action<string> logger;

// += adds a method to the delegate's invocation list
logger = message => Console.WriteLine($"[Console] {message}");
logger += message => Console.WriteLine($"[File]    Writing to file: {message}");
logger += message => Console.WriteLine($"[Email]   Sending alert: {message}");

// Calling logger calls ALL three methods
logger("System started"); // Calls all three!

// -= removes a method
Action<string> fileLogger = message => Console.WriteLine($"[File] {message}");
logger -= fileLogger; // Note: this only removes if it's the EXACT same instance
```

```csharp
// Practical example: notification system
Action<string> notify = null;

notify += msg => Console.WriteLine($"SMS: {msg}");
notify += msg => Console.WriteLine($"Email: {msg}");
notify += msg => Console.WriteLine($"Push: {msg}");

notify?.Invoke("Your order has shipped!"); // '?.' prevents null reference if no handlers
// SMS: Your order has shipped!
// Email: Your order has shipped!
// Push: Your order has shipped!
```

---

## Events — The Publisher-Subscriber Pattern

**Events** are built on top of delegates. They implement a specific design pattern called Publisher-Subscriber (or Pub-Sub):

- The **publisher** (a class) says "something happened — I'm announcing it"
- The **subscribers** (other classes) say "I want to be notified when that happens"

Real-world analogy: A newsletter subscription.
- The newsletter company (publisher) sends emails when they have news
- You (subscriber) sign up: "Send me emails when there's news"
- Multiple people can subscribe independently
- When there's news, ALL subscribers get notified
- You can unsubscribe at any time

Events are like multicast delegates but with restrictions:
- Only the class that defines the event can **fire** (invoke) it
- Anyone can **subscribe** or **unsubscribe**

```csharp
class Button
{
    // Declare an event — uses EventHandler delegate by convention
    // 'event' keyword restricts invocation to within this class
    public event EventHandler? Clicked;

    // Method that fires the event
    public void Click()
    {
        Console.WriteLine("Button was clicked.");

        // Invoke the event — notify all subscribers
        // '?' prevents null reference if no one subscribed
        Clicked?.Invoke(this, EventArgs.Empty);
    }
}
```

```csharp
var button = new Button();

// Subscribe to the event — += adds a handler
button.Clicked += (sender, args) => Console.WriteLine("Handler 1: Button clicked!");
button.Clicked += (sender, args) => Console.WriteLine("Handler 2: Doing something else!");

button.Click();
// Button was clicked.
// Handler 1: Button clicked!
// Handler 2: Doing something else!
```

---

## The EventHandler Convention

C# has a standard pattern for events:

1. Use `EventHandler` or `EventHandler<TEventArgs>` as the delegate type
2. The method signature must be: `void Handler(object sender, EventArgs e)`
3. `sender` = the object that raised the event
4. `e` = data about the event (use `EventArgs.Empty` if no data)
5. Create custom event args by inheriting from `EventArgs`

```csharp
// Custom event arguments — data sent with the event
class TemperatureChangedEventArgs : EventArgs
{
    public double OldTemperature { get; }
    public double NewTemperature { get; }
    public bool IsWarning => NewTemperature > 30 || NewTemperature < 5;

    public TemperatureChangedEventArgs(double oldTemp, double newTemp)
    {
        OldTemperature = oldTemp;
        NewTemperature = newTemp;
    }
}

// Publisher class
class Thermostat
{
    private double _temperature;

    // Event using EventHandler<T> with custom args
    public event EventHandler<TemperatureChangedEventArgs>? TemperatureChanged;

    public double Temperature
    {
        get => _temperature;
        set
        {
            if (value == _temperature) return; // No change

            double oldTemp = _temperature;
            _temperature = value;

            // Fire the event with the old and new temperatures
            OnTemperatureChanged(oldTemp, value);
        }
    }

    // 'protected virtual' = good practice; allows subclasses to override event firing
    protected virtual void OnTemperatureChanged(double oldTemp, double newTemp)
    {
        TemperatureChanged?.Invoke(
            this,
            new TemperatureChangedEventArgs(oldTemp, newTemp));
    }
}
```

```csharp
var thermostat = new Thermostat();

// Subscribe
thermostat.TemperatureChanged += (sender, e) =>
{
    Console.WriteLine($"Temp changed: {e.OldTemperature}°C → {e.NewTemperature}°C");
    if (e.IsWarning) Console.WriteLine("  ⚠ WARNING: Temperature is outside safe range!");
};

thermostat.TemperatureChanged += (sender, e) =>
{
    if (e.NewTemperature > 25)
        Console.WriteLine("  AC: Turning on cooling.");
    else
        Console.WriteLine("  AC: Temperature is fine.");
};

// Change temperatures — events fire automatically
thermostat.Temperature = 20; // Normal
thermostat.Temperature = 35; // Too hot!
thermostat.Temperature = 18; // Back to normal
```

**Output:**
```
Temp changed: 0°C → 20°C
  AC: Temperature is fine.
Temp changed: 20°C → 35°C
  ⚠ WARNING: Temperature is outside safe range!
  AC: Turning on cooling.
Temp changed: 35°C → 18°C
  AC: Temperature is fine.
```

---

## Complete Example: Strategy Pattern with Delegates

The Strategy pattern uses delegates to swap algorithms at runtime:

```csharp
class OrderProcessor
{
    // Delegates for each step — can be swapped independently
    public Func<decimal, decimal>? PricingStrategy { get; set; }
    public Func<decimal, decimal>? TaxStrategy { get; set; }
    public Action<string>? ShippingHandler { get; set; }

    public void ProcessOrder(string item, decimal basePrice, string address)
    {
        Console.WriteLine($"\nProcessing order: {item}");

        // Apply pricing strategy (discount, member pricing, etc.)
        decimal price = PricingStrategy != null
            ? PricingStrategy(basePrice)
            : basePrice;

        // Apply tax strategy
        decimal total = TaxStrategy != null
            ? TaxStrategy(price)
            : price;

        Console.WriteLine($"  Base: {basePrice:C}, After discount: {price:C}, Total with tax: {total:C}");

        // Handle shipping
        ShippingHandler?.Invoke(address);
    }
}
```

```csharp
var processor = new OrderProcessor();

// Regular customer
processor.PricingStrategy = price => price;                    // No discount
processor.TaxStrategy     = price => price * 1.08m;            // 8% tax
processor.ShippingHandler = addr => Console.WriteLine($"  Shipping to {addr} via Standard");
processor.ProcessOrder("Widget", 19.99m, "123 Main St");

// VIP member with discounts
processor.PricingStrategy = price => price * 0.85m;            // 15% member discount
processor.TaxStrategy     = price => price * 1.05m;            // 5% tax (lower rate)
processor.ShippingHandler = addr => Console.WriteLine($"  EXPRESS shipping to {addr}. FREE!");
processor.ProcessOrder("Gadget", 49.99m, "456 Elm St");
```

---

## Try It — Exercises

---

### Exercise 1 — Basic Delegate Usage

**Goal:** Define a `Transformer` delegate that takes a string and returns a string. Create methods: `ToUpper`, `ToLower`, `Reverse`. Store each in a delegate variable and call it.

**Solution:**

```csharp
delegate string Transformer(string input);

static string ToUpper(string s)  => s.ToUpper();
static string ToLower(string s)  => s.ToLower();
static string Reverse(string s)
{
    char[] chars = s.ToCharArray();
    Array.Reverse(chars);
    return new string(chars);
}

// Usage
Transformer transform;

transform = ToUpper;
Console.WriteLine(transform("Hello World")); // HELLO WORLD

transform = ToLower;
Console.WriteLine(transform("Hello World")); // hello world

transform = Reverse;
Console.WriteLine(transform("Hello World")); // dlroW olleH

// Array of transforms
Transformer[] transforms = { ToUpper, ToLower, Reverse };
foreach (var t in transforms)
    Console.WriteLine(t("C# Rocks"));
```

---

### Exercise 2 — Func and Action Practice

**Goal:** Use `Func<double, double>` for math transforms. Create: double, square root, reciprocal. Use `Action<double>` for printing in different formats.

**Solution:**

```csharp
// Func transformations
Func<double, double> doubleIt   = x => x * 2;
Func<double, double> squareRoot = x => Math.Sqrt(x);
Func<double, double> reciprocal = x => 1.0 / x;

double[] values = { 4, 9, 16, 25, 100 };

Console.WriteLine("Doubled:");
foreach (double v in values) Console.Write($"{doubleIt(v):F0} "); // 8 18 32 50 200
Console.WriteLine();

Console.WriteLine("Square roots:");
foreach (double v in values) Console.Write($"{squareRoot(v):F1} "); // 2.0 3.0 4.0 5.0 10.0
Console.WriteLine();

// Action printers
Action<double> printNormal     = x => Console.Write($"{x:F2} ");
Action<double> printScientific = x => Console.Write($"{x:E2} ");
Action<double> printPercent    = x => Console.Write($"{x:P0} ");

Console.WriteLine("\nNormal:     ");
foreach (double v in values) printNormal(v);
Console.WriteLine("\nScientific: ");
foreach (double v in values) printScientific(v);
```

---

### Exercise 3 — Passing Func as Parameter

**Goal:** Write a `ApplyToAll<T, TResult>(T[] items, Func<T, TResult> func)` method. Test it with: converting ints to strings, squaring ints, getting string lengths.

**Solution:**

```csharp
static TResult[] ApplyToAll<T, TResult>(T[] items, Func<T, TResult> func)
{
    TResult[] results = new TResult[items.Length];
    for (int i = 0; i < items.Length; i++)
        results[i] = func(items[i]);
    return results;
}

// Usage
int[] numbers = { 1, 2, 3, 4, 5 };

// Convert ints to strings
string[] asStrings = ApplyToAll(numbers, n => $"#{n}");
Console.WriteLine(string.Join(", ", asStrings)); // #1, #2, #3, #4, #5

// Square them
int[] squared = ApplyToAll(numbers, n => n * n);
Console.WriteLine(string.Join(", ", squared)); // 1, 4, 9, 16, 25

// String lengths
string[] words = { "Hello", "World", "C#", "Programming" };
int[] lengths = ApplyToAll(words, s => s.Length);
Console.WriteLine(string.Join(", ", lengths)); // 5, 5, 2, 11
```

---

### Exercise 4 — Multicast Delegate Logging

**Goal:** Create a multicast `Action<string>` logger that writes to "console", "file", and "database" (simulated). Demonstrate adding, using, and removing handlers.

**Solution:**

```csharp
// Individual loggers
Action<string> consoleLogger = msg => Console.WriteLine($"[CONSOLE] {msg}");
Action<string> fileLogger    = msg => Console.WriteLine($"[FILE]    Writing: {msg}");
Action<string> dbLogger      = msg => Console.WriteLine($"[DB]      Storing: {msg}");

// Build multicast delegate
Action<string> allLoggers = consoleLogger;
allLoggers += fileLogger;
allLoggers += dbLogger;

Console.WriteLine("--- All 3 loggers active ---");
allLoggers("System started");

// Remove file logger
allLoggers -= fileLogger;
Console.WriteLine("\n--- File logger removed ---");
allLoggers("User logged in");

// Invoke safely if might be null
Action<string>? emptyLogger = null;
emptyLogger?.Invoke("Test"); // No error — nothing happens
```

---

### Exercise 5 — Simple Event System

**Goal:** Create a `Button` class with `Clicked` event. Create a `Form` that subscribes to the button. When the button is clicked, the form responds.

**Solution:**

```csharp
class Button
{
    public string Label { get; }
    public event EventHandler? Clicked;

    public Button(string label) { Label = label; }

    public void Click()
    {
        Console.WriteLine($"[Button] '{Label}' was clicked.");
        Clicked?.Invoke(this, EventArgs.Empty);
    }
}

class Form
{
    private string _name;
    private List<Button> _buttons = new List<Button>();

    public Form(string name) { _name = name; }

    public void AddButton(Button btn)
    {
        _buttons.Add(btn);
        btn.Clicked += OnButtonClicked; // Subscribe to each button's click event
    }

    private void OnButtonClicked(object? sender, EventArgs e)
    {
        if (sender is Button btn)
            Console.WriteLine($"[Form:{_name}] Responding to click on '{btn.Label}'.");
    }
}

// Usage
var form = new Form("MainWindow");
var okBtn     = new Button("OK");
var cancelBtn = new Button("Cancel");
var saveBtn   = new Button("Save");

form.AddButton(okBtn);
form.AddButton(cancelBtn);
form.AddButton(saveBtn);

okBtn.Click();
saveBtn.Click();
cancelBtn.Click();
```

---

### Exercise 6 — EventArgs with Data

**Goal:** Create a `StockPriceMonitor` that fires a `PriceChanged` event. The event args should include the stock symbol, old price, new price, and whether it's a gain or loss.

**Solution:**

```csharp
class PriceChangedEventArgs : EventArgs
{
    public string Symbol { get; }
    public decimal OldPrice { get; }
    public decimal NewPrice { get; }
    public decimal Change => NewPrice - OldPrice;
    public decimal ChangePercent => OldPrice == 0 ? 0 : (Change / OldPrice) * 100;
    public bool IsGain => Change > 0;

    public PriceChangedEventArgs(string symbol, decimal old, decimal newPrice)
    {
        Symbol = symbol; OldPrice = old; NewPrice = newPrice;
    }
}

class StockPriceMonitor
{
    private Dictionary<string, decimal> _prices = new Dictionary<string, decimal>();

    public event EventHandler<PriceChangedEventArgs>? PriceChanged;

    public void UpdatePrice(string symbol, decimal newPrice)
    {
        decimal oldPrice = _prices.TryGetValue(symbol, out decimal p) ? p : 0m;
        _prices[symbol] = newPrice;

        if (oldPrice != newPrice)
        {
            PriceChanged?.Invoke(this, new PriceChangedEventArgs(symbol, oldPrice, newPrice));
        }
    }
}

// Usage
var monitor = new StockPriceMonitor();

monitor.PriceChanged += (s, e) =>
{
    string direction = e.IsGain ? "▲" : "▼";
    Console.WriteLine($"{e.Symbol}: {e.OldPrice:C} → {e.NewPrice:C} {direction} {e.Change:C} ({e.ChangePercent:F2}%)");
};

monitor.UpdatePrice("AAPL", 150.00m);
monitor.UpdatePrice("AAPL", 155.50m);  // ▲ gain
monitor.UpdatePrice("AAPL", 148.25m);  // ▼ loss
monitor.UpdatePrice("TSLA", 250.00m);
monitor.UpdatePrice("TSLA", 242.00m);  // ▼ loss
```

---

### Exercise 7 — Calculator with Strategy Pattern

**Goal:** Create a `Calculator` class that holds a `Func<double, double, double>` operation. You can swap operations at runtime.

**Solution:**

```csharp
class Calculator
{
    private Func<double, double, double> _operation;
    private string _operationName;

    public Calculator(Func<double, double, double> operation, string name)
    {
        _operation = operation;
        _operationName = name;
    }

    public void SetOperation(Func<double, double, double> operation, string name)
    {
        _operation = operation;
        _operationName = name;
        Console.WriteLine($"Operation changed to: {name}");
    }

    public double Calculate(double a, double b)
    {
        double result = _operation(a, b);
        Console.WriteLine($"{a} {_operationName} {b} = {result}");
        return result;
    }
}

// Usage
var calc = new Calculator((a, b) => a + b, "+");
calc.Calculate(10, 5);   // 10 + 5 = 15
calc.Calculate(7, 3);    // 7 + 3 = 10

calc.SetOperation((a, b) => a * b, "*");
calc.Calculate(10, 5);   // 10 * 5 = 50

calc.SetOperation((a, b) => Math.Pow(a, b), "^");
calc.Calculate(2, 10);   // 2 ^ 10 = 1024
```

---

### Exercise 8 — Event-Driven Alarm Clock

**Goal:** Create an `AlarmClock` that fires an `AlarmRang` event. Multiple parts of the app subscribe: one plays a sound (simulated), one shows a notification, one logs the alarm.

**Solution:**

```csharp
class AlarmRangEventArgs : EventArgs
{
    public string AlarmName { get; }
    public DateTime TimeRang { get; }
    public AlarmRangEventArgs(string name) { AlarmName = name; TimeRang = DateTime.Now; }
}

class AlarmClock
{
    public string AlarmName { get; }
    public event EventHandler<AlarmRangEventArgs>? AlarmRang;

    public AlarmClock(string name) { AlarmName = name; }

    public void Ring()
    {
        Console.WriteLine($"[ALARM CLOCK] {AlarmName} is ringing!");
        AlarmRang?.Invoke(this, new AlarmRangEventArgs(AlarmName));
    }
}

// Different systems that respond to the alarm
static void PlaySound(object? s, AlarmRangEventArgs e)
    => Console.WriteLine($"  [Speaker] BEEP BEEP BEEP! ({e.AlarmName})");

static void ShowNotification(object? s, AlarmRangEventArgs e)
    => Console.WriteLine($"  [Screen] Pop-up: '{e.AlarmName}' at {e.TimeRang:HH:mm:ss}");

static void LogAlarm(object? s, AlarmRangEventArgs e)
    => Console.WriteLine($"  [Log] Alarm rang: {e.AlarmName} at {e.TimeRang:HH:mm:ss.fff}");

// Usage
var morningAlarm = new AlarmClock("Wake Up");
morningAlarm.AlarmRang += PlaySound;
morningAlarm.AlarmRang += ShowNotification;
morningAlarm.AlarmRang += LogAlarm;

morningAlarm.Ring();

// Unsubscribe
morningAlarm.AlarmRang -= PlaySound;
Console.WriteLine("\n(After unsubscribing sound):");
morningAlarm.Ring();
```

---

## Challenge Section

**Challenge 1:** Build an event-driven `ShoppingCart`:
- `ItemAdded` event (fires when item is added, includes item info)
- `ItemRemoved` event (fires when item is removed)
- `TotalChanged` event (fires whenever the total changes)
- Subscribe to all three in a "UI display" class that prints updates

**Challenge 2:** Create a `Pipeline<T>` class that uses delegates:
- `Add(Func<T, T> step)` — add a processing step
- `Execute(T input)` — run all steps in sequence
- Events: `StepCompleted` (fires after each step), `PipelineCompleted` (fires at end)

**Challenge 3:** Implement an event aggregator:
- Classes can publish events of any type: `Publish<T>(T evt)`
- Classes can subscribe: `Subscribe<T>(Action<T> handler)`
- All matching subscribers are called when an event is published

---

## Key Takeaways

| Concept | What It Is |
|---|---|
| Delegate | A type-safe reference to one or more methods |
| `Action` | Delegate for void methods |
| `Func<TResult>` | Delegate for methods that return a value |
| `Predicate<T>` | Delegate for methods returning bool |
| Multicast delegate | Delegate holding multiple methods; calls all |
| Event | A restricted delegate — only the owning class can invoke |
| `+=` | Subscribe to event / add to multicast |
| `-=` | Unsubscribe from event / remove from multicast |
| `?.Invoke()` | Call delegate safely when it might be null |
| `EventArgs` | Base class for event data; inherit to add custom data |

**The core insight:** Delegates let you treat methods as first-class values — store them in variables, pass them to other methods, and call them later. Events use this power to enable loose coupling between parts of your program: the publisher doesn't know who's listening; the subscribers don't know who's publishing.
