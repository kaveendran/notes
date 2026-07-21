# 01 — The .NET Ecosystem: Architecture and Tooling

## What You Will Learn
- What .NET actually is and how its layers fit together
- The difference between SDK, Runtime, CLR, and BCL
- Why .NET 8, .NET Framework, and .NET Standard exist and which to use
- What assemblies and NuGet packages are
- How to read and modify `.csproj` and `.sln` files
- How to structure multi-project solutions

---

## The Real-World Analogy: A Restaurant Kitchen

Imagine you are opening a restaurant.

- The **building itself** — with electricity, plumbing, ventilation — is the **operating system**
- The **kitchen infrastructure** — ovens, fridge, counters — is the **.NET Runtime**
- The **head chef who organizes all cooking** is the **CLR (Common Language Runtime)**
- The **pantry of pre-stocked ingredients** (flour, salt, sugar) is the **BCL (Base Class Library)**
- The **recipe books your chefs use** are the **framework libraries** (ASP.NET Core, EF Core)
- The **toolbox with knives and peelers** is the **.NET SDK**
- The **health inspector's approval** that any restaurant in any city follows the same rules is **.NET Standard**

Your C# code is the chef. The chef cannot cook without the kitchen, the pantry, or the tools. That is .NET.

---

## Layer 1 — The CLR (Common Language Runtime)

The CLR is the engine that runs your compiled code. When you write C#, the compiler does not produce machine code directly. It produces **IL (Intermediate Language)** — a CPU-agnostic bytecode. The CLR then:

1. **JIT-compiles** that IL into native machine code at runtime
2. Manages **memory** via garbage collection (you do not manually free memory)
3. Enforces **type safety** (you cannot cast a string to an integer without explicit conversion)
4. Handles **exceptions** and provides a structured way to catch errors
5. Loads **assemblies** (your `.dll` files)

```
Your C# source code
        |
        v
   csc/Roslyn compiler
        |
        v
   IL bytecode (.dll)
        |
        v
   CLR loads and JIT-compiles
        |
        v
   Native machine code running on CPU
```

---

## Layer 2 — The BCL (Base Class Library)

The BCL is the massive standard library that ships with .NET. It provides:

- `System.String`, `System.Int32`, `System.DateTime` — the primitive types
- `System.Collections.Generic` — `List<T>`, `Dictionary<TKey, TValue>`, etc.
- `System.IO` — file system access
- `System.Net.Http` — HTTP communication
- `System.Text.Json` — JSON serialization
- `System.Threading.Tasks` — async/await support

When you write `var list = new List<string>();`, you are using the BCL. It ships as part of the runtime — you do not install it separately.

---

## Layer 3 — SDK vs Runtime

This distinction confuses most beginners.

| Component | What it contains | Who installs it |
|-----------|-----------------|-----------------|
| **.NET SDK** | Compiler, CLI tools (`dotnet`), build tools, templates, the runtime | **Developers** |
| **.NET Runtime** | Just enough to run an already-compiled app | **Servers / end users** |

Think of it this way: a carpenter needs both the workshop (SDK) and the house foundation (runtime) to build. The homeowner only needs the foundation (runtime) to live in the house.

```bash
# Check what you have installed
dotnet --list-sdks       # Shows all SDKs
dotnet --list-runtimes   # Shows all runtimes
dotnet --version         # Current default SDK version
```

---

## .NET 8 vs .NET Framework vs .NET Standard

This is the most frequently asked question when starting .NET. Here is the definitive answer.

### The History in One Paragraph

Microsoft originally built **.NET Framework** (Windows-only, 2002). When they wanted to go cross-platform, they built **.NET Core** (2016). To allow libraries to work on both, they invented **.NET Standard** as a common interface. Eventually, .NET Core evolved into modern **.NET** (5, 6, 7, 8, 9, 10...) and became the single unified platform.

### Comparison Table

| Feature | .NET Framework | .NET Standard | .NET 6/7/8/9/10 |
|---------|---------------|---------------|-----------------|
| Platform | Windows only | N/A (spec only) | Windows, Linux, macOS |
| Status | Legacy (maintenance) | Deprecated | **Active — use this** |
| Performance | Slower | N/A | Much faster |
| Open Source | No | N/A | Yes |
| Use Case | Old enterprise apps | Library compatibility | Everything new |
| Latest version | 4.8.1 | 2.1 | 10 (2025) |
| ASP.NET Core | No | No | Yes |
| Xamarin/MAUI | No | No | Yes |

### The Rule

> **If you are building anything new today, use .NET 8 or later. You will use .NET Framework only if you are maintaining an existing legacy application.**

.NET Standard is relevant only if you are writing a library that must work on both old .NET Framework apps and new .NET apps simultaneously. Otherwise, ignore it.

---

## What is an Assembly?

When you build a .NET project, the compiler produces a `.dll` file (or `.exe` on Windows). This file is called an **assembly**.

An assembly contains:
- Your compiled IL code
- **Metadata** — a manifest describing what types the assembly contains
- **Resources** — embedded images, strings, etc.

```bash
# Build your project and see what gets produced
dotnet build

# You will see something like:
# bin/Debug/net8.0/MyApp.dll
# bin/Debug/net8.0/MyApp.pdb       <- debug symbols
# bin/Debug/net8.0/MyApp.runtimeconfig.json
```

The `.pdb` file contains debug symbols (line numbers, variable names). It is only needed for debugging, not for running the app.

---

## What is NuGet?

NuGet is .NET's **package manager** — the equivalent of npm for JavaScript or pip for Python.

Analogy: NuGet is the App Store for .NET code. Instead of writing an email library from scratch, you install one that thousands of developers already tested.

A NuGet package is a `.nupkg` file containing:
- Pre-compiled `.dll` assemblies
- A `.nuspec` manifest with metadata (version, author, dependencies)

The main package registry is **nuget.org** — it hosts over 300,000 packages.

### Installing Packages

```bash
# Create a new console project
dotnet new console -n MyProject
cd MyProject

# Add a package (this modifies your .csproj and downloads the package)
dotnet add package Newtonsoft.Json

# Add a specific version
dotnet add package Serilog --version 3.1.1

# Remove a package
dotnet remove package Newtonsoft.Json

# List installed packages
dotnet list package

# Restore packages (after cloning a repo)
dotnet restore
```

When you run `dotnet add package`, the package is downloaded to a global cache:
- Windows: `%USERPROFILE%\.nuget\packages`
- Linux/macOS: `~/.nuget/packages`

This means the package is only downloaded once per machine, even across multiple projects.

---

## The Project File: .csproj Anatomy

The `.csproj` file is the heart of your project. It is XML that tells the build system everything about your project.

```xml
<!-- MyApp/MyApp.csproj — a minimal console app -->
<Project Sdk="Microsoft.NET.Sdk">           <!-- Which SDK to use -->

  <PropertyGroup>
    <!-- The target framework — which .NET version to build for -->
    <TargetFramework>net8.0</TargetFramework>

    <!-- Enable C# nullable reference types -->
    <Nullable>enable</Nullable>

    <!-- Treat warnings as errors in Release builds -->
    <ImplicitUsings>enable</ImplicitUsings>

    <!-- The output type: Exe for runnable app, Library for .dll -->
    <OutputType>Exe</OutputType>

    <!-- Optional: set the assembly name (defaults to project folder name) -->
    <AssemblyName>MyApp</AssemblyName>

    <!-- Optional: the root namespace for new files -->
    <RootNamespace>MyApp</RootNamespace>
  </PropertyGroup>

  <!-- NuGet packages you have installed -->
  <ItemGroup>
    <PackageReference Include="Newtonsoft.Json" Version="13.0.3" />
    <PackageReference Include="Serilog" Version="3.1.1" />
  </ItemGroup>

  <!-- Reference another project in your solution -->
  <ItemGroup>
    <ProjectReference Include="..\MyApp.Core\MyApp.Core.csproj" />
  </ItemGroup>

</Project>
```

### Target Framework Monikers

| Moniker | Means |
|---------|-------|
| `net8.0` | .NET 8 (any OS) |
| `net8.0-windows` | .NET 8, Windows-specific APIs |
| `net8.0-android` | .NET 8, Android (MAUI) |
| `net481` | .NET Framework 4.8.1 |

### Multi-targeting (building for multiple frameworks)

```xml
<!-- Build for both .NET 8 and .NET Framework 4.8 — useful for libraries -->
<TargetFrameworks>net8.0;net481</TargetFrameworks>
```

---

## Implicit Usings and Global Usings

### The Problem They Solve

In older C# code, every single file started with a wall of `using` statements:

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
```

This was repetitive boilerplate. .NET 6+ introduced two solutions.

### Implicit Usings

When `<ImplicitUsings>enable</ImplicitUsings>` is set in your `.csproj`, the SDK automatically adds the most common `using` directives based on your project type.

For a console app, you automatically get:
```csharp
// These are added for you — you never see them but they are there
global using System;
global using System.Collections.Generic;
global using System.IO;
global using System.Linq;
global using System.Net.Http;
global using System.Text;
global using System.Threading;
global using System.Threading.Tasks;
```

### Global Usings (your own)

You can add your own global usings in any `.cs` file (conventionally `GlobalUsings.cs`):

```csharp
// GlobalUsings.cs
// This using applies to EVERY file in the project — no need to repeat it
global using System.Text.Json;
global using MyApp.Models;
global using MyApp.Services;
```

```csharp
// Now any file in the project can use JsonSerializer without a using statement
// Program.cs
var json = JsonSerializer.Serialize(new { Name = "Alice" }); // works!
```

---

## Solution Files (.sln)

A `.sln` file groups multiple related projects together. Think of a solution as a folder containing related projects.

```
MyEcommerceApp.sln               <- Solution file
├── src/
│   ├── MyEcommerceApp.Api/      <- Web API project
│   │   └── MyEcommerceApp.Api.csproj
│   ├── MyEcommerceApp.Core/     <- Domain logic project
│   │   └── MyEcommerceApp.Core.csproj
│   └── MyEcommerceApp.Data/     <- Database project
│       └── MyEcommerceApp.Data.csproj
└── tests/
    └── MyEcommerceApp.Tests/    <- Test project
        └── MyEcommerceApp.Tests.csproj
```

### Creating a Multi-Project Solution

```bash
# Step 1: Create the solution
dotnet new sln -n MyEcommerceApp

# Step 2: Create the projects
dotnet new classlib -n MyEcommerceApp.Core -o src/MyEcommerceApp.Core
dotnet new classlib -n MyEcommerceApp.Data -o src/MyEcommerceApp.Data
dotnet new webapi   -n MyEcommerceApp.Api  -o src/MyEcommerceApp.Api
dotnet new xunit    -n MyEcommerceApp.Tests -o tests/MyEcommerceApp.Tests

# Step 3: Add projects to the solution
dotnet sln add src/MyEcommerceApp.Core/MyEcommerceApp.Core.csproj
dotnet sln add src/MyEcommerceApp.Data/MyEcommerceApp.Data.csproj
dotnet sln add src/MyEcommerceApp.Api/MyEcommerceApp.Api.csproj
dotnet sln add tests/MyEcommerceApp.Tests/MyEcommerceApp.Tests.csproj

# Step 4: Add project references
# The API depends on Core and Data
dotnet add src/MyEcommerceApp.Api/MyEcommerceApp.Api.csproj reference \
    src/MyEcommerceApp.Core/MyEcommerceApp.Core.csproj

dotnet add src/MyEcommerceApp.Api/MyEcommerceApp.Api.csproj reference \
    src/MyEcommerceApp.Data/MyEcommerceApp.Data.csproj

# Data depends on Core
dotnet add src/MyEcommerceApp.Data/MyEcommerceApp.Data.csproj reference \
    src/MyEcommerceApp.Core/MyEcommerceApp.Core.csproj

# Tests depend on the API project
dotnet add tests/MyEcommerceApp.Tests/MyEcommerceApp.Tests.csproj reference \
    src/MyEcommerceApp.Api/MyEcommerceApp.Api.csproj

# Step 5: Build everything at once from the solution root
dotnet build MyEcommerceApp.sln
```

---

## Build Configurations: Debug vs Release

Every .NET project has two default build configurations.

| Aspect | Debug | Release |
|--------|-------|---------|
| Optimization | None — easier to debug | Full — faster execution |
| Symbols (.pdb) | Full debug symbols | Minimal or none |
| `DEBUG` constant | Defined | Not defined |
| File size | Larger | Smaller |
| Use case | Development | Production deployment |

```bash
# Build in Debug mode (default)
dotnet build

# Build in Release mode (for deployment)
dotnet build --configuration Release

# Run in Release mode
dotnet run --configuration Release

# Publish a self-contained Release build
dotnet publish --configuration Release --runtime linux-x64 --self-contained
```

```csharp
// You can write code that only runs in Debug builds
#if DEBUG
Console.WriteLine("Debug mode — extra logging enabled");
ValidateAllInternalState(); // expensive check, only in dev
#endif
```

---

## Exercises

### Exercise 1 — Inspect Your SDK

**Task:** Run the following commands and write down what you observe.

```bash
dotnet --version
dotnet --list-sdks
dotnet --list-runtimes
dotnet --info
```

**What to look for:** The difference between SDK version and runtime version numbers.

**Expected output (example — yours will differ):**
```
8.0.404
8.0.404 [C:\Program Files\dotnet\sdk]
Microsoft.NETCore.App 8.0.11 [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]
```

---

### Exercise 2 — Create Your First Project and Inspect the .csproj

**Task:** Create a console project and understand its structure.

```bash
dotnet new console -n HelloDotNet
cd HelloDotNet
```

Open `HelloDotNet.csproj` and answer:
1. What is the `TargetFramework`?
2. Is `Nullable` enabled?
3. Is `ImplicitUsings` enabled?

Then run it:
```bash
dotnet run
```

**Expected output:**
```
Hello, World!
```

---

### Exercise 3 — Add and Use a NuGet Package

**Task:** Add the `Humanizer.Core` package and use it to make numbers human-readable.

```bash
dotnet add package Humanizer.Core
```

```csharp
// Program.cs
using Humanizer;                    // Humanizer gives English descriptions of numbers

var number = 1234567;
Console.WriteLine(number.ToWords());           // one million two hundred and thirty-four thousand five hundred and sixty-seven
Console.WriteLine(number.ToOrdinalWords());    // one million two hundred and thirty-four thousand five hundred and sixty-seventh
Console.WriteLine(42.ToWords());               // forty-two

var date = DateTime.Now.AddHours(-3);
Console.WriteLine(date.Humanize());            // 3 hours ago

var bytes = 1536000L;
Console.WriteLine(bytes.Bytes().Humanize());   // 1.46 MB
```

**Expected output:**
```
one million two hundred and thirty-four thousand five hundred and sixty-seven
one million two hundred and thirty-four thousand five hundred and sixty-seventh
forty-two
3 hours ago
1.46 MB
```

---

### Exercise 4 — Global Usings

**Task:** Create a project with a `GlobalUsings.cs` file so that `Console.WriteLine` from `System` and a custom model are available everywhere without per-file using statements.

```bash
dotnet new console -n GlobalUsingsDemo
cd GlobalUsingsDemo
```

```csharp
// GlobalUsings.cs  (create this file)
global using System.Text.Json;
global using GlobalUsingsDemo.Models;

// Models/Product.cs  (create this file)
namespace GlobalUsingsDemo.Models;

public record Product(int Id, string Name, decimal Price);

// Program.cs
// Notice: no 'using' statements at the top — they are all global

var product = new Product(1, "Laptop", 999.99m);

// JsonSerializer is available because of the global using System.Text.Json
var json = JsonSerializer.Serialize(product);
Console.WriteLine(json);

var deserialized = JsonSerializer.Deserialize<Product>(json);
Console.WriteLine($"Deserialized: {deserialized?.Name} costs ${deserialized?.Price}");
```

**Expected output:**
```json
{"Id":1,"Name":"Laptop","Price":999.99}
Deserialized: Laptop costs $999.99
```

---

### Exercise 5 — Multi-Project Solution

**Task:** Build a two-project solution: a class library with a `Calculator` class, and a console app that uses it.

```bash
# Create the solution
dotnet new sln -n MathSolution

# Create the library
dotnet new classlib -n MathLibrary -o MathLibrary

# Create the console app
dotnet new console -n MathApp -o MathApp

# Add both to the solution
dotnet sln add MathLibrary/MathLibrary.csproj
dotnet sln add MathApp/MathApp.csproj

# Make the console app reference the library
dotnet add MathApp/MathApp.csproj reference MathLibrary/MathLibrary.csproj
```

```csharp
// MathLibrary/Calculator.cs
namespace MathLibrary;

public class Calculator
{
    // Adds two numbers and returns the result
    public int Add(int a, int b) => a + b;

    // Subtracts b from a
    public int Subtract(int a, int b) => a - b;

    // Returns the factorial of n (n! = n * (n-1) * ... * 1)
    public long Factorial(int n)
    {
        if (n < 0) throw new ArgumentOutOfRangeException(nameof(n), "Must be non-negative");
        if (n == 0) return 1;
        return n * Factorial(n - 1);  // recursive call
    }
}
```

```csharp
// MathApp/Program.cs
using MathLibrary;  // reference to the other project

var calc = new Calculator();

Console.WriteLine($"5 + 3 = {calc.Add(5, 3)}");
Console.WriteLine($"10 - 4 = {calc.Subtract(10, 4)}");
Console.WriteLine($"5! = {calc.Factorial(5)}");
Console.WriteLine($"10! = {calc.Factorial(10)}");
```

```bash
# Build the entire solution at once
dotnet build MathSolution.sln

# Run just the console app
dotnet run --project MathApp/MathApp.csproj
```

**Expected output:**
```
5 + 3 = 8
10 - 4 = 6
5! = 120
10! = 3628800
```

---

### Exercise 6 — Debug vs Release Build

**Task:** Use conditional compilation to show different behavior in Debug vs Release.

```csharp
// Program.cs
using System.Diagnostics;  // for Stopwatch

Console.WriteLine($"Build mode: {GetBuildMode()}");

// Measure performance of a simple loop
var stopwatch = Stopwatch.StartNew();

long sum = 0;
for (int i = 0; i < 10_000_000; i++)  // ten million iterations
{
    sum += i;
}

stopwatch.Stop();

Console.WriteLine($"Sum: {sum}");
Console.WriteLine($"Time taken: {stopwatch.ElapsedMilliseconds}ms");

// This method returns different values depending on build config
static string GetBuildMode()
{
#if DEBUG
    return "DEBUG (unoptimized — good for development)";
#else
    return "RELEASE (optimized — good for production)";
#endif
}
```

```bash
dotnet run                           # Debug mode
dotnet run --configuration Release  # Release mode
```

**What do you think happens?** Will the Release build be faster?

**Answer:** Yes. Release builds run the loop noticeably faster because the JIT compiler applies more aggressive optimizations (loop unrolling, inlining, etc.) that are disabled in Debug mode to make stepping through code easier.

**Expected output (Debug):**
```
Build mode: DEBUG (unoptimized — good for development)
Sum: 49999995000000
Time taken: 45ms  (approximately)
```

**Expected output (Release):**
```
Build mode: RELEASE (optimized — good for production)
Sum: 49999995000000
Time taken: 12ms  (approximately — much faster)
```

---

### Exercise 7 — List Package Dependencies

**Task:** Add three packages to a project and use `dotnet list package` to inspect them. Then check what packages they depend on.

```bash
dotnet new console -n PackageInspector
cd PackageInspector

dotnet add package Serilog
dotnet add package Serilog.Sinks.Console
dotnet add package FluentValidation
```

```bash
# List top-level packages
dotnet list package

# List ALL packages including transitive dependencies
dotnet list package --include-transitive

# Check for outdated packages
dotnet list package --outdated
```

**Expected output (excerpt):**
```
Project 'PackageInspector' has the following package references
   [net8.0]:
   Top-level Package            Requested   Resolved
   > FluentValidation           11.9.0      11.9.0
   > Serilog                    3.1.1       3.1.1
   > Serilog.Sinks.Console      5.0.1       5.0.1
```

---

### Exercise 8 — Modify .csproj Directly

**Task:** Open a project's `.csproj` file and add properties manually, then verify the build works.

```bash
dotnet new console -n CsprojDemo
cd CsprojDemo
```

Open `CsprojDemo.csproj` and change it to:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>

    <!-- Set the application version — accessible at runtime -->
    <Version>1.2.3</Version>

    <!-- Treat all compiler warnings as errors -->
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>

    <!-- Enable deterministic builds (same input = same output always) -->
    <Deterministic>true</Deterministic>
  </PropertyGroup>

</Project>
```

```csharp
// Program.cs — read the version at runtime
// The version you set in .csproj is baked into the assembly metadata
var version = System.Reflection.Assembly
    .GetExecutingAssembly()
    .GetName()
    .Version;

Console.WriteLine($"App version: {version}");
Console.WriteLine($".NET runtime: {System.Runtime.InteropServices.RuntimeInformation.FrameworkDescription}");
Console.WriteLine($"OS: {System.Runtime.InteropServices.RuntimeInformation.OSDescription}");
```

**Expected output:**
```
App version: 1.2.3.0
.NET runtime: .NET 8.0.11
OS: Microsoft Windows 10.0.26200
```

---

## Key Takeaways

- **.NET** is a layered platform: OS -> CLR (engine) -> BCL (standard library) -> your code
- The **CLR** compiles IL to native code at runtime and manages memory via GC
- **.NET SDK** is for developers (includes the compiler); **.NET Runtime** is for servers (runs the app)
- **Always use .NET 8+** for new projects. .NET Framework is legacy. .NET Standard is only for cross-targeting libraries
- An **assembly** is the compiled output (`.dll`). It contains IL code and metadata
- **NuGet** is the package manager. `dotnet add package` downloads and wires up a package
- **`.csproj`** is the project file — it controls the target framework, packages, and build settings
- **`.sln`** groups multiple projects; you build the whole solution with `dotnet build MySolution.sln`
- **Implicit usings** auto-add the most common namespaces based on project type
- **Global usings** let you declare a `using` once for the entire project
- **Debug** builds are unoptimized (easier debugging); **Release** builds are optimized (faster, for production)
