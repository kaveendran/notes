# What Is Programming?
## Phase 1 — File 01 of 07

---

> **What this file covers:**
> What is a computer program? What does "code" mean? What is C#? What is .NET? Why learn C#? What can you build with it? What is Visual Studio? What is a compiler? What actually happens when you run a program?
>
> **Time to complete:** 45–60 minutes of reading + reflection
>
> **Prerequisites:** None. This is the very beginning.

---

## Part 1 — What Is a Computer Program?

### The Plain English Answer

A computer program is a list of instructions written in a language the computer can eventually understand. That is it. Nothing more complicated than that.

Your computer is extremely fast and extremely obedient. It will do exactly what you tell it to do — nothing more, nothing less. The challenge is not making the computer smart. The challenge is learning how to write instructions clearly enough that the computer does exactly what you intend.

### The Recipe Analogy

Think about a recipe for making toast:

```
1. Take one slice of bread
2. Open the toaster
3. Put the slice of bread into the toaster slot
4. Push down the toaster lever
5. Wait until the toast pops up
6. Remove the toast from the toaster
7. Spread butter on the toast
8. Eat the toast
```

This is a program. Every step is an instruction. The instructions happen in order, one after another. The "computer" in this case is the person making toast — they follow each instruction precisely.

Now imagine your friend is making toast for the first time and they are very literal-minded. If step 4 said "push the lever" but the toaster has two levers, your friend would stop and wait for more information. They cannot guess what you mean. You have to be exact.

That is exactly how programming works. You write instructions so precise that even the most literal-minded imaginary person could follow them without any questions.

### A Program in Real Life

When you open a weather app on your phone and it shows you today's temperature, a program ran. Here is roughly what that program did:

```
1. Ask the phone's GPS for your current location
2. Send that location to a weather server on the internet
3. Wait for the server to send back weather data
4. Extract the temperature number from the data
5. Find the temperature display area on your screen
6. Display the number there with a degree symbol
```

Every single step was written by a programmer, in code, using a programming language. What you see on screen is the result of those instructions being followed precisely.

---

## Part 2 — What Does "Code" Mean?

### Code Is Text

Here is a surprising thing about programming: code is just text. It is words, numbers, and symbols typed into a file. That file is saved on your computer like any document.

When programmers talk about "writing code," they mean typing text into a file using a special editor. The text follows specific rules — those rules are the programming language.

This is what code looks like in C# (do not worry about understanding this yet — just notice it is text):

```csharp
Console.WriteLine("Hello, World!");
```

That line of code is an instruction that tells the computer to display the words `Hello, World!` on the screen.

### Why Not Just Use English?

You might wonder: why not just write instructions in plain English? Why do we need a special language?

The problem is that English is ambiguous. Consider the sentence: "I saw the man with the telescope." Did you use a telescope to see the man? Or did you see a man who was holding a telescope? English has two valid interpretations.

Programming languages have no ambiguity. Every symbol has exactly one meaning. `Console.WriteLine("Hello")` means one thing and one thing only: display the word Hello on the screen. There is no other interpretation possible.

### Code Tells a Story

Good code reads almost like instructions you could give to a person. Even without knowing C#, you might guess what this does:

```csharp
if (temperature > 30)
{
    Console.WriteLine("It is hot today.");
}
else
{
    Console.WriteLine("It is not too hot.");
}
```

The `if` and `else` work exactly like they do in English. "If the temperature is greater than 30, say it is hot. Otherwise, say it is not too hot."

---

## Part 3 — What Is C#?

### C# Is a Programming Language

C# (pronounced "C sharp," like the musical note) is a programming language. It was created by Microsoft and first released in the year 2000. It is one of the most popular programming languages in the world.

A programming language is a set of rules for writing instructions. Just like spoken languages (English, Spanish, French) have grammar rules and vocabulary, C# has its own grammar and vocabulary.

### Why Is It Called C Sharp?

The name comes from music. In music, a sharp symbol (♯) means "one step higher." C# is a step above the older language called C. It is also a play on words — C++ (another language) uses "++" to mean "one step higher than C," and C# is a bit like writing "C++++," which, if you stack the plus signs, kind of looks like a sharp symbol (♯).

### What Makes C# Special

C# was designed with several goals:

**Safety** — C# catches many mistakes before your program even runs. It is a "strongly typed" language, which means it checks that you are using data in sensible ways. (More on this in the Variables file.)

**Readability** — C# was designed to be readable by humans. The code reads relatively close to English, especially compared to lower-level languages.

**Power** — C# can build almost anything: mobile apps, web apps, desktop apps, games, cloud services, databases, and more.

**Modern evolution** — Microsoft continues to improve C# every year. As of 2024, C# is on version 13, and it keeps getting better.

### C# Is Not the Same as JavaScript

If you have heard of JavaScript (the language used in web browsers), C# is completely different. They share some similar looking symbols, but they are separate languages for different primary purposes. Do not mix them up.

---

## Part 4 — What Is .NET?

### The Platform That Runs Your Code

When you write C# code, you write it for the .NET platform. .NET (pronounced "dot net") is the environment that actually runs your programs. Think of it this way:

- **C#** is the language you write instructions in
- **.NET** is the environment that carries out those instructions

**Analogy:** Think of a recipe (C#) and a kitchen (NET). The recipe tells you what to do. The kitchen provides the oven, the pots, the utensils, the heat source — everything needed to actually execute the recipe. The recipe alone does nothing; you need the kitchen.

### What .NET Provides

.NET gives you an enormous library of pre-built functionality. When you write `Console.WriteLine`, you are using something that .NET provides. You did not have to write the code that puts characters on a screen — Microsoft wrote it for you, and .NET makes it available to your program.

This pre-built library is called the **Base Class Library (BCL)**. It contains thousands of ready-made tools for:
- Displaying text on screen
- Reading and writing files
- Connecting to the internet
- Working with dates and times
- Performing mathematical operations
- Working with databases
- And much, much more

### A Brief History of .NET

| Year | Version | What Happened |
|------|---------|---------------|
| 2002 | .NET Framework 1.0 | Microsoft released the first .NET — Windows only |
| 2014 | .NET Core 1.0 | Microsoft rebuilt .NET to run on Mac and Linux too |
| 2020 | .NET 5 | Microsoft merged everything into one unified .NET |
| 2021 | .NET 6 | Long-term support version |
| 2022 | .NET 7 | Performance improvements |
| 2023 | .NET 8 | Current long-term support version |
| 2024 | .NET 9 | Latest release |

> **Note:** You will see references to ".NET Framework" (old, Windows-only) and ".NET Core" or just ".NET" (modern, cross-platform). We are using modern .NET (version 8 or 9). When you see ".NET" in this curriculum, it always means the modern version.

### Cross-Platform

Modern .NET runs on Windows, macOS, and Linux. You can write a C# program on a Mac and run it on a Windows server. This was a huge change from the old Windows-only .NET Framework.

---

## Part 5 — Why Learn C#?

### The Practical Reasons

**Job market:** C# developers are consistently among the highest-paid programmers. The language is heavily used in enterprise companies, banking, healthcare, and government sectors.

**Versatility:** One language builds:
- Desktop apps (Windows/Mac) with WPF or .NET MAUI
- Web applications with ASP.NET Core
- Web frontends with Blazor (C# in the browser)
- Mobile apps (iOS and Android) with .NET MAUI
- Games with Unity (one of the world's most popular game engines uses C#)
- Cloud services on Azure
- APIs and microservices

**Microsoft ecosystem:** If you ever work with Windows, Azure, Office 365, or Microsoft tools, C# is the native language of that world.

**Easy to learn next language:** Once you know C#, learning Java, Kotlin, Swift, or TypeScript is dramatically easier because they share similar concepts.

### What You Can Build Starting Today (Phase 1)

Even after Phase 1 of this curriculum, you will be able to build:
- Programs that ask the user questions and respond to answers
- Simple calculators
- Unit converters (miles to kilometers, etc.)
- Text-based games

By the end of this curriculum, you will be able to build:
- Web APIs that mobile apps connect to
- Web applications with login systems
- Desktop apps with real interfaces
- Automated tools that process data from files

---

## Part 6 — What Is Visual Studio?

### Your Coding Workspace

A text editor like Notepad or Microsoft Word is where you write regular documents. When you write code, you use a special editor called an **IDE** (Integrated Development Environment). Think of it as a very sophisticated word processor for code.

Visual Studio is Microsoft's IDE for C#. It is one of the most powerful developer tools in the world, and the Community edition is completely free.

### What Visual Studio Does for You

**Code highlighting:** Different parts of your code appear in different colours. This makes the code easier to read.

**IntelliSense:** As you type, Visual Studio suggests what you might want to type next. It is like autocomplete on your phone, but for code, and it knows the entire C# language.

**Error detection:** Before you even run your code, Visual Studio puts a red squiggly line under mistakes, similar to spell-check in Word.

**The debugger:** This lets you run your program one instruction at a time, watching what each instruction does. It is like slowing down the recipe and watching each step happen in real time.

**Project management:** Visual Studio keeps track of all the files in your program and how they relate to each other.

### Visual Studio vs VS Code

You might have heard of VS Code (Visual Studio Code). Despite the similar name, they are different tools:

| | Visual Studio 2022 | VS Code |
|--|-------------------|---------| 
| Best for | C# and .NET (our focus) | Many languages |
| Size | Large (several GB) | Small (under 100 MB) |
| Built-in C# support | Excellent, built-in | Requires extensions |
| Debugger | Built-in, powerful | Works with extensions |
| Free? | Community edition is free | Yes, fully free |

For this curriculum, use **Visual Studio 2022 Community**. It is the right tool for learning C#.

---

## Part 7 — What Is a Compiler?

### The Translator

You write C# code in English-like text. The computer's processor does not understand English-like text. It understands only binary — patterns of 0s and 1s.

A **compiler** is a program that translates your C# text into something the computer can run. This happens automatically when you press the run button in Visual Studio.

### The Compilation Process (Step by Step)

```
Your C# code (text file)
        |
        | Step 1: C# Compiler checks for errors
        |         "Is the grammar correct?"
        v
   Intermediate Language (IL)
   (a halfway point — not quite machine code)
        |
        | Step 2: .NET Runtime translates IL
        |         to instructions for your specific CPU
        v
   Machine instructions
   (actual 0s and 1s your CPU understands)
        |
        v
   Your program runs
```

### What Happens When You Press Run

1. Visual Studio saves your code file
2. The C# compiler reads your code and checks for grammar errors
3. If there are errors, the compiler stops and shows you the problems
4. If there are no errors, the compiler produces a file called an assembly (`.dll` or `.exe`)
5. The .NET runtime loads that assembly
6. The runtime translates and executes your instructions
7. You see the output on screen

### Compile Errors vs Runtime Errors

A **compile error** is caught before your program runs. Example: you spelled a word wrong, or forgot a semicolon. Visual Studio shows these as red squiggly lines.

A **runtime error** happens while your program is running. Example: the user types their name when your program expected a number. These are called **exceptions**.

> **Note:** Compile errors are actually good news — they mean the problem was caught early, before you shipped the software to someone who uses it. Runtime errors are harder because they only appear when the program is actually being used.

---

## Part 8 — What Happens When You Run a Program?

### Memory and the CPU

Your computer has two kinds of memory that matter for running programs:

**RAM (Random Access Memory):** Temporary storage while a program runs. Think of it as your desk while you are working — you pull things out of storage and put them on the desk to work with them. When you close a program, its RAM is cleared, like clearing your desk when you finish.

**Storage (Hard Drive / SSD):** Permanent storage. This is like a filing cabinet. Your code files live here. When you run a program, the code is loaded from storage into RAM.

**CPU (Central Processing Unit):** The chip that actually executes instructions. It reads instructions from RAM and carries them out, one by one, incredibly fast. A modern CPU can execute billions of simple instructions per second.

### A Program Running Step by Step

Here is what happens when you double-click a program or press Run in Visual Studio:

```
1. Operating system loads the .exe/.dll from storage into RAM
2. .NET runtime starts up
3. Runtime finds the entry point — the first instruction to run
   (in C#, this is the top of your Program.cs file)
4. CPU begins executing instructions top to bottom, one at a time
5. Variables are created in RAM as needed
6. When Console.WriteLine runs, the operating system is asked
   to display text in the console window
7. When the program finishes its last instruction, it exits
8. RAM is freed, the console window closes
```

### The Entry Point

Every program has to start somewhere. In C#, the program starts from the top of your `Program.cs` file (in modern C#) or from a method called `Main` (in older C#). You will see this in the next file when you write your first program.

---

## Part 9 — Summary: The Full Picture

Let's connect everything:

```
You write        C# code        (text, using Visual Studio)
                     |
          Compiler translates it
                     |
               .NET Runtime
          carries out instructions
                     |
              Your program runs
         (reading input, doing math,
          showing output, etc.)
```

- **C#** is the language you write in
- **.NET** is the platform/runtime that executes it
- **Visual Studio** is the editor you use to write it
- **The compiler** translates your text into runnable code
- **The CPU and RAM** are the hardware that ultimately do the work

---

## Key Takeaways

- A program is a list of precise instructions the computer follows in order
- Code is just text that follows the rules of a programming language
- C# is a modern, powerful, versatile programming language created by Microsoft
- .NET is the platform/runtime that runs C# programs
- Visual Studio is the free IDE you will use to write and run C# code
- The compiler translates your C# text into something the computer can execute
- Compile errors are caught before running; runtime errors happen while running
- Every C# program starts from the top and executes instructions in order

---

## Reflection Questions

Before moving to the next file, think about these questions. There are no wrong answers — they are just for building understanding.

1. In your own words, what is the difference between C# and .NET?
2. Can you think of three apps you use daily that were probably built by programmers following the process described in this file?
3. What do you think might happen if you make a mistake in your code — say, spell a word wrong? (Hint: reread the section on compile errors.)
4. Why do you think programming languages exist instead of just letting programmers write instructions in plain English?

---

## What Is Next

In the next file (`02_SETUP_ENVIRONMENT.md`), you will install the tools you need and run your very first C# program. By the end of that file, your computer will be set up and you will have made something appear on your screen that you created.

> **Before you continue:** You do not need to memorise everything in this file. The important thing is that you can answer the question: "What is programming?" in your own words. If you can do that, move on.
