# C# and .NET: Complete Learning Curriculum
## From Absolute Zero to Professional Developer

---

## How to Use This Curriculum

This curriculum assumes you have never written a single line of code in your life. Every concept starts with a real-world analogy before showing you any code. Every file is self-contained — if you understand the analogy, you will understand the code.

Work through phases in order. Do not skip ahead. The exercises in each file are not optional — they are how the knowledge moves from your short-term memory into your long-term understanding.

Estimated time per file: 1–3 hours of focused study + exercise time.

---

## Visual Learning Arc

```
PHASE 1          PHASE 2          PHASE 3          PHASE 4          PHASE 5
Foundations      Control Flow     Data Structures  OOP              Real Projects
    |                |                |                |                |
    v                v                v                v                v
  Hello          if/else          Arrays           Classes          Console App
  World          switch           Lists            Interfaces       Web API
  Variables      for loops        Dictionaries     Inheritance      EF Core
  Types          while            LINQ             Polymorphism     Blazor
  Strings        methods          Generics         Records          Deployment
  Operators      recursion        Collections      Patterns
  Input
    |                |                |                |                |
    v                v                v                v                v
 "I can           "I can           "I can           "I can           "I built
 explain          make             organise         model the        something
 what code        decisions"       data"            world"           real"
 is"
```

---

## Phase 1 — Absolute Basics (Files 01–07)

> Goal: Understand what code is, set up your tools, and write programs that store and manipulate information.

| File | Topic | What You Will Be Able to Do |
|------|-------|---------------------------|
| `01_WHAT_IS_PROGRAMMING.md` | What is code? What is C#? What is .NET? | Explain what a program is to someone else |
| `02_SETUP_ENVIRONMENT.md` | Install .NET SDK, Visual Studio, first project | Run your first program on your own machine |
| `03_YOUR_FIRST_PROGRAM.md` | Hello World in extreme depth | Understand every character of a C# program |
| `04_VARIABLES_AND_TYPES.md` | Variables, types, constants, string formatting | Store and display any kind of data |
| `05_OPERATORS_AND_EXPRESSIONS.md` | Math, comparison, logic operators | Write expressions and understand precedence |
| `06_STRINGS_IN_DEPTH.md` | All string methods, StringBuilder | Manipulate text in every common way |
| `07_READING_USER_INPUT.md` | Console.ReadLine, type conversion, validation | Build programs that respond to the user |

**Mini-project at end of Phase 1:** A console calculator that asks the user for two numbers and an operation, then shows the result with formatted output.

---

## Phase 2 — Control Flow (Files 08–13)

> Goal: Make your programs make decisions and repeat actions.

| File | Topic | What You Will Be Able to Do |
|------|-------|---------------------------|
| `08_IF_ELSE.md` | Conditional logic, nested conditions | Write programs that branch based on input |
| `09_SWITCH_EXPRESSIONS.md` | switch statements, switch expressions, pattern matching | Handle many cases cleanly |
| `10_FOR_LOOPS.md` | for loop, loop variables, nested loops | Repeat actions a known number of times |
| `11_WHILE_FOREACH.md` | while, do-while, foreach | Repeat actions while a condition is true |
| `12_METHODS.md` | Defining methods, parameters, return values, overloading | Break code into reusable named chunks |
| `13_SCOPE_AND_DEBUGGING.md` | Variable scope, the debugger, breakpoints, watch window | Find and fix errors in your code |

**Mini-project at end of Phase 2:** A number guessing game with a score tracker — the program picks a random number, you guess, it tells you higher/lower, and tracks how many guesses you needed.

---

## Phase 3 — Data Structures (Files 14–20)

> Goal: Work with collections of data, not just single values.

| File | Topic | What You Will Be Able to Do |
|------|-------|---------------------------|
| `14_ARRAYS.md` | Arrays, multi-dimensional arrays, array methods | Store fixed-size collections |
| `15_LISTS.md` | List<T>, Add/Remove/Find, sorting | Store dynamic-size collections |
| `16_DICTIONARIES.md` | Dictionary<K,V>, lookup patterns | Store key-value paired data |
| `17_OTHER_COLLECTIONS.md` | Queue, Stack, HashSet | Use the right collection for the job |
| `18_LINQ_BASICS.md` | Where, Select, OrderBy, GroupBy, First, Count | Query collections like a database |
| `19_GENERICS.md` | Generic types and methods, constraints | Write code that works with any type |
| `20_NULLABILITY.md` | Null, nullable types, null-coalescing, null safety | Handle the absence of a value safely |

**Mini-project at end of Phase 3:** A contact book — add, remove, search, and display contacts stored in a List, with LINQ-powered search by name, phone, or email.

---

## Phase 4 — Object-Oriented Programming (Files 21–30)

> Goal: Model real-world concepts as code objects.

| File | Topic | What You Will Be Able to Do |
|------|-------|---------------------------|
| `21_CLASSES_BASICS.md` | Classes, fields, properties, constructors | Create your own data types |
| `22_METHODS_ON_CLASSES.md` | Instance methods, this keyword, method design | Give your objects behaviour |
| `23_ENCAPSULATION.md` | Access modifiers, properties vs fields | Protect data and expose only what's needed |
| `24_INHERITANCE.md` | Base/derived classes, override, base keyword | Reuse code through class hierarchies |
| `25_INTERFACES.md` | Interfaces, implementing multiple interfaces | Define contracts for behaviour |
| `26_ABSTRACT_CLASSES.md` | Abstract classes, abstract methods | Partially implement shared behaviour |
| `27_POLYMORPHISM.md` | Virtual methods, runtime dispatch | Write code that works on many shapes |
| `28_RECORDS.md` | record types, init-only, with expressions | Immutable data models in modern C# |
| `29_EXCEPTIONS.md` | try/catch/finally, custom exceptions, throw | Handle errors gracefully |
| `30_STATIC_MEMBERS.md` | static classes, methods, fields, singleton | Share state and utility across instances |

**Mini-project at end of Phase 4:** A library management system — Books, Members, Loans, with inheritance for different book types, interface for searchable items, exception handling for overdue/unavailable books.

---

## Phase 5 — Modern C# and .NET (Files 31–38)

> Goal: Write professional-quality, idiomatic C# using modern language features.

| File | Topic | What You Will Be Able to Do |
|------|-------|---------------------------|
| `31_ASYNC_AWAIT.md` | async/await, Task, ValueTask, cancellation | Write non-blocking code |
| `32_FILE_IO.md` | File, StreamReader, StreamWriter, Path | Read and write files |
| `33_JSON_SERIALIZATION.md` | System.Text.Json, attributes, options | Serialize and deserialize JSON |
| `34_DEPENDENCY_INJECTION.md` | DI container, IServiceCollection, lifetimes | Build loosely coupled applications |
| `35_CONFIGURATION.md` | appsettings.json, IConfiguration, Options pattern | Configure applications properly |
| `36_UNIT_TESTING.md` | xUnit, Arrange/Act/Assert, mocking with Moq | Verify your code works correctly |
| `37_ASPNET_CORE_INTRO.md` | Minimal API, routing, controllers, middleware | Build your first web API |
| `38_EF_CORE_INTRO.md` | DbContext, entities, migrations, queries | Persist data to a database |

**Capstone Project:** A task management REST API — Users can create projects, add tasks, mark tasks complete. Uses ASP.NET Core Minimal API, EF Core with SQLite, JSON serialization, async/await throughout, unit tested with xUnit.

---

## Tools to Install (Phase 1)

### Required — Install in This Order

**1. .NET 8 SDK**
- What it is: The toolchain that compiles and runs your C# code
- Download: https://dotnet.microsoft.com/download
- Verify install: open a terminal and type `dotnet --version`

**2. Visual Studio 2022 Community Edition**
- What it is: A free, professional-grade editor made specifically for C#/.NET
- Download: https://visualstudio.microsoft.com/vs/community/
- During install, select the workload: ".NET desktop development"
- Also select: "ASP.NET and web development" for later phases

**3. Git (optional but recommended from Phase 2)**
- What it is: A tool for saving versions of your code
- Download: https://git-scm.com/downloads

### Optional but Useful

**VS Code with C# Dev Kit extension**
- A lighter alternative to Visual Studio
- Good for quick edits and later, for web development

**SQL Server Express / SQLite Browser**
- Needed for Phase 5 database work
- SQLite requires no setup — it is a file on your computer

---

## How the Files are Structured

Every file in this curriculum follows the same pattern:

```
1. Overview box — what this file teaches and why it matters
2. The Concept — explained in plain English
3. The Analogy — a real-world comparison before any code
4. The Syntax — the actual C# code, introduced slowly
5. Examples — multiple working programs with line-by-line comments
6. "What do you think happens?" — questions to test understanding
7. Try It Exercises — hands-on tasks with expected output shown
8. Challenge — a harder task that combines multiple concepts
9. Key Takeaways — bullet summary to review later
```

---

## Progression Checkpoints

Use these to confirm you are ready to move forward.

**After Phase 1, you should be able to:**
- [ ] Explain what a variable is without looking at notes
- [ ] Name five C# data types and when you would use each
- [ ] Write a program that reads two numbers from the user and prints their sum
- [ ] Fix a program that has a missing semicolon or wrong type

**After Phase 2, you should be able to:**
- [ ] Write a program with if/else, switch, for loop, while loop
- [ ] Break a program into multiple named methods
- [ ] Use the Visual Studio debugger to step through code line by line
- [ ] Write the number guessing game from scratch without help

**After Phase 3, you should be able to:**
- [ ] Choose between an array, List, or Dictionary for a given problem
- [ ] Write a LINQ query to filter and sort a collection
- [ ] Explain what null means and how to handle it safely
- [ ] Build the contact book project from scratch

**After Phase 4, you should be able to:**
- [ ] Design a class hierarchy for a real-world problem
- [ ] Explain the difference between an interface and an abstract class
- [ ] Use try/catch to handle errors without crashing your program
- [ ] Build the library management system from scratch

**After Phase 5, you should be able to:**
- [ ] Write async methods and explain why they matter
- [ ] Build a simple REST API with ASP.NET Core
- [ ] Persist and retrieve data using Entity Framework Core
- [ ] Write unit tests that verify your code works

---

## Recommended Daily Study Schedule

For someone studying 1–2 hours per day:

| Week | Files | Focus |
|------|-------|-------|
| Week 1 | 01–03 | Setup, Hello World, understanding every symbol |
| Week 2 | 04–05 | Variables, types, operators |
| Week 3 | 06–07 | Strings, user input, Phase 1 mini-project |
| Week 4 | 08–10 | if/else, switch, for loops |
| Week 5 | 11–13 | while loops, methods, debugging |
| Week 6 | Phase 2 project | Number guessing game |
| Week 7 | 14–16 | Arrays, Lists, Dictionaries |
| Week 8 | 17–20 | Other collections, LINQ, nullability |
| Week 9 | Phase 3 project | Contact book |
| Week 10–13 | 21–30 | OOP — one concept per day |
| Week 14 | Phase 4 project | Library system |
| Week 15–18 | 31–38 | Modern C# and .NET |
| Week 19–20 | Capstone | Task management API |

---

## Key Terms Glossary (Plain English)

| Term | Plain English |
|------|---------------|
| Program | A list of instructions the computer follows |
| Code | The text you write that becomes a program |
| C# | The language you write instructions in |
| .NET | The platform/runtime that runs your C# instructions |
| Compiler | A translator that converts your C# into machine instructions |
| Variable | A named box that holds a piece of data |
| Type | What kind of data a variable holds (number, text, true/false) |
| Method | A named group of instructions you can call by name |
| Class | A blueprint for creating objects |
| Object | An instance created from a class blueprint |
| Interface | A contract specifying what methods an object must have |
| Namespace | A folder-like grouping for related code |
| IDE | The software you use to write and run code (Visual Studio) |
| SDK | Software Development Kit — the tools needed to build software |
| Runtime | The environment that actually executes your compiled program |
| Null | The absence of any value |
| Exception | An error that occurs while a program is running |
| Async | Code that can wait for something without blocking everything else |
| API | A set of rules for how programs talk to each other |

---

> **Starting Point:** Open `01_ABSOLUTE_BASICS/01_WHAT_IS_PROGRAMMING.md` and begin reading. Do not open Visual Studio yet — understand the concepts first, then follow the setup guide.
