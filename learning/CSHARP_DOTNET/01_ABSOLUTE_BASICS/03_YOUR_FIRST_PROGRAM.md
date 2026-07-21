# Your First Program — Hello World in Extreme Depth
## Phase 1 — File 03 of 07

---

> **What this file covers:**
> Every single character of a C# program explained from first principles. What is `Console.WriteLine`? What are parentheses for? What do quotes do? What is a semicolon? What is a namespace? What is a class? What is a method? All answered at the most basic level possible, with multiple variations and a debugging section.
>
> **Time to complete:** 90–120 minutes
>
> **Prerequisites:** Files 01 and 02 — you should have Visual Studio installed and have run Hello World at least once.

---

## The Full Program

Open your `HelloWorld` project in Visual Studio. Your `Program.cs` file should look like this:

```csharp
// See https://aka.ms/new-console-template for more information
Console.WriteLine("Hello, World!");
```

Two lines. An entire working program. We are going to take apart every single character.

---

## Part 1 — The Comment

### Line 1: `// See https://aka.ms/...`

This first line starts with two forward slashes: `//`

Those two slashes tell C# that everything after them on that line is a **comment**. A comment is text that C# completely ignores when running your program. It is a note left by the programmer for any human who reads the code.

**Analogy:** Imagine you are writing a recipe and in the margin you write "Grandma's original recipe from 1965." That note is for the cook reading the recipe — it is not an instruction for making the dish. The comment in code works the same way.

```csharp
// This is a comment - C# will completely ignore this line
// You can write anything here: notes, explanations, reminders
// The computer never sees this text

Console.WriteLine("This line IS executed"); // You can also put comments at the end of a line
```

**When should you use comments?**

Use comments to explain *why* you did something, not just *what* you did. The code shows what it does; a comment explains the reasoning.

```csharp
// Bad comment (just restates the code):
// Display Hello World
Console.WriteLine("Hello, World!");

// Good comment (explains why):
// Greet the user immediately so they know the program has started
Console.WriteLine("Hello, World!");
```

For now, you can delete the first comment line from your Program.cs. It is just a link to Microsoft documentation.

---

## Part 2 — Breaking Down `Console.WriteLine("Hello, World!");`

Here is that one line again:

```
Console.WriteLine("Hello, World!");
```

Let us identify every individual piece:

```
Console  .  WriteLine  (  "Hello, World!"  )  ;
   |     |      |      |         |         |  |
   |     |      |      |         |         |  Semicolon: end of instruction
   |     |      |      |         |         Close parenthesis
   |     |      |      |         The text to display (a string)
   |     |      |      Open parenthesis
   |     |      The action to perform (a method name)
   |     The dot: access something inside Console
   The thing we are talking to (a class)
```

Now let us understand each piece.

---

## Part 3 — What Is `Console`?

### The Plain English Answer

`Console` refers to the console window — the black text window where your program displays output and receives input. Think of it as the screen your program talks to.

### The Technical Answer

`Console` is a **class** provided by .NET. A class is a blueprint that contains related tools. The `Console` class contains all the tools your program needs to communicate with the console window.

**Analogy:** Think of `Console` as a TV remote control. The remote is one object, but it has many buttons (actions) you can press: power, volume up, channel change, etc. `Console` is the object, and things like `WriteLine` and `ReadLine` are the buttons.

You will create your own classes in Phase 4. For now, just know that `Console` is a pre-built class that .NET provides, and it represents the text window.

### Why Is It Capitalised?

In C#, class names start with a capital letter. This is a convention — a widely agreed-upon style rule. You will see this pattern throughout C#: classes start with uppercase letters.

---

## Part 4 — What Is the Dot (`.`)?

### The Access Operator

The dot `.` between `Console` and `WriteLine` is called the **member access operator**. It means "access something inside this object."

**Analogy:** Think of your address. If you want to send a letter to someone, you write:
- Country: USA
- State: California
- City: San Francisco
- Street: 123 Main Street

Each `.` in programming is like going one level deeper in an address. `Console.WriteLine` means "inside the Console object, find the thing called WriteLine."

You will see dots used constantly in C#:

```csharp
Console.WriteLine       // Inside Console, access WriteLine
Console.ReadLine        // Inside Console, access ReadLine
"hello".ToUpper()       // Inside the text "hello", access ToUpper
DateTime.Now            // Inside DateTime, access Now
```

---

## Part 5 — What Is `WriteLine`?

### A Method: A Named Action

`WriteLine` is a **method**. A method is a named set of instructions that performs a specific action. When you use a method, you are asking it to carry out its instructions.

**Analogy:** Think of methods as the buttons on your TV remote. The "Volume Up" button has a specific action: increase the volume by one unit. When you press it, it does its thing. You do not need to know the electronics inside the remote — you just press the button and it works.

`WriteLine` is a button that says: "Display this text on the console, then move to the next line."

**Write vs WriteLine:**

There are actually two similar methods:

```csharp
Console.Write("Hello");       // Displays text, cursor stays on same line
Console.WriteLine("Hello");   // Displays text, then moves cursor to a new line
```

The difference is whether it moves to the next line after writing. `WriteLine` is more commonly used because each message usually gets its own line.

```csharp
// Using Write (cursor stays on same line):
Console.Write("First ");
Console.Write("Second ");
Console.Write("Third");
// Output: First Second Third  (all on one line)

// Using WriteLine (each on its own line):
Console.WriteLine("First");
Console.WriteLine("Second");
Console.WriteLine("Third");
// Output:
// First
// Second
// Third
```

### Why Is It Capitalised?

Method names in C# also start with capital letters. This is another convention. It helps distinguish methods from other things like variables (which we cover next file and typically use lowercase).

---

## Part 6 — What Are the Parentheses `()`?

### The Parentheses Carry Information

The opening parenthesis `(` and closing parenthesis `)` after a method name are always required when calling a method. They hold the information you are giving to the method.

**Analogy:** When you call a friend and say "Can you bring me a pizza?", the word "pizza" is what you are passing to your friend — the specific thing you want. In programming, the parentheses are where you place those specific values.

The things you put inside the parentheses are called **arguments** (or **parameters**). They are the specific data the method needs to do its job.

```csharp
Console.WriteLine("Hello, World!");
//                 ^              ^
//                 |              |
//         This is the argument: the text to display
```

Some methods take no arguments at all — the parentheses are empty but they are still required:

```csharp
Console.Clear();    // Clears the console screen — takes no arguments
Console.ReadLine(); // Reads a line of input — takes no arguments
```

If you forget the parentheses, C# will give an error because it does not know whether you want to call the method or just talk about it.

---

## Part 7 — What Are the Quotation Marks `""`?

### Quotation Marks Create a String

The double quotation marks `"` around `Hello, World!` tell C# that the contents are text — specifically, a **string** of characters.

In programming, a piece of text is called a **string**. The name comes from thinking of text as a string of individual characters, like beads on a necklace: H-e-l-l-o-,-W-o-r-l-d-!

**Analogy:** Think of quotation marks in writing. When you write: She said, "Hello." The quotation marks show that "Hello" is literal text that was spoken. In C#, quotation marks show that the contents are literal text, not an instruction.

```csharp
Console.WriteLine("Hello, World!"); // "Hello, World!" is a string - literal text
Console.WriteLine(42);              // 42 is a number - no quotes needed
Console.WriteLine(true);            // true is a boolean - no quotes needed
```

**The quotes are not part of the text.** They are delimiters that mark where the text starts and ends. The program displays `Hello, World!` not `"Hello, World!"`.

### What Characters Can Be Inside Quotes?

Almost anything:

```csharp
Console.WriteLine("Hello!");
Console.WriteLine("My name is Alice.");
Console.WriteLine("I am 25 years old.");
Console.WriteLine("I like C# (a lot).");
Console.WriteLine("The price is $9.99.");
Console.WriteLine("a b c 1 2 3 ! @ # $ % ^ & *");
```

### What Cannot Be Inside Quotes?

You cannot put a regular double quote inside a string because C# thinks it ends the string. To include a quote mark inside a string, you have two options:

```csharp
// Option 1: Escape the quote with a backslash
Console.WriteLine("She said, \"Hello!\"");
// Output: She said, "Hello!"

// Option 2: Use a verbatim string (covered in file 06)
Console.WriteLine(@"She said, ""Hello!""");
// Output: She said, "Hello!"
```

The backslash `\` before a character is called an **escape sequence** — it says "treat the next character as a literal character, not as a C# symbol."

Common escape sequences:

| Escape Sequence | What It Means | Example Output |
|----------------|---------------|----------------|
| `\"` | A double quote | She said, "Hi" |
| `\\` | A backslash | C:\Users\Alice |
| `\n` | A new line | (moves to next line) |
| `\t` | A tab character | (adds a tab indent) |

```csharp
Console.WriteLine("Line one\nLine two");
// Output:
// Line one
// Line two

Console.WriteLine("Name:\tAlice");
// Output:
// Name:    Alice
```

---

## Part 8 — What Is the Semicolon `;`?

### The End of an Instruction

The semicolon `;` at the end of the line marks the end of one complete instruction.

**Analogy:** In English, a sentence ends with a period. In C#, a statement (instruction) ends with a semicolon. Just as leaving out a period in formal writing looks wrong, leaving out a semicolon in C# is an error.

```csharp
Console.WriteLine("Hello");    // Complete instruction - ends with semicolon
Console.WriteLine("World");    // Another complete instruction
```

**What if you forget the semicolon?** C# will give you a compile error. This is one of the most common mistakes beginners make. Visual Studio shows a red squiggly line under the problem, and the Error List shows a message like:

```
CS1002  ; expected
```

We will practise this intentionally in the debugging section at the bottom of this file.

### Not Every Line Has a Semicolon

Some lines in C# do NOT end with semicolons — specifically, lines that begin a block of code (like if statements, loops, and method definitions). You will learn when to use them and when not to as we go.

---

## Part 9 — What Are Namespaces and Classes?

### You Skipped Something

If you came from an older C# tutorial, you might have seen code that looks like this:

```csharp
using System;

namespace HelloWorld
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello, World!");
        }
    }
}
```

This is the older way of writing a C# program. Modern C# (version 9 and later, which is what you are using with .NET 6+) lets you skip most of that and just write:

```csharp
Console.WriteLine("Hello, World!");
```

The older structure is still valid, and you will encounter it in older code, job interviews, and older tutorials. Let us understand what it all meant.

### What Is a Namespace?

A **namespace** is a way of organising code into named groups, similar to how folders organise files on your computer. You can have thousands of classes in a program, and namespaces prevent name collisions — two classes with the same name in different namespaces do not conflict.

`System` is the main namespace provided by .NET. It contains `Console`, `Math`, `DateTime`, and hundreds of other classes.

In modern C#, the project file (`.csproj`) has `<ImplicitUsings>enable</ImplicitUsings>`, which automatically makes the most common namespaces — including `System` — available without you having to type `using System;` at the top.

### What Is a Class?

A **class** is a blueprint for creating objects. In the old code structure, `class Program` defines the class that contains the program's instructions. In modern top-level programs, C# creates this class behind the scenes so you do not have to write it.

You will create your own classes in Phase 4. For now, understand that `Console` itself is a class, and your program is implicitly wrapped in a class that C# creates for you.

### What Is Main?

In the older structure, `static void Main(string[] args)` is the **entry point** — the method the program starts from. In modern top-level programs, the top of Program.cs is automatically the entry point.

**Key point:** When you see `static void Main` in older code or in tutorials, just know it is the starting point. In modern C# (which we use), the top of Program.cs is the starting point automatically.

---

## Part 10 — Writing Multiple Output Lines

Let us now write some actual code. Open your `Program.cs` and replace everything with these examples, running each one.

### Example 1 — Multiple Lines of Text

```csharp
// This program displays several lines of text

Console.WriteLine("Hello, World!");        // Displays: Hello, World!
Console.WriteLine("My name is Alice.");    // Displays: My name is Alice.
Console.WriteLine("I am learning C#.");   // Displays: I am learning C#.
Console.WriteLine("This is exciting!");   // Displays: This is exciting!
```

Expected output:
```
Hello, World!
My name is Alice.
I am learning C#.
This is exciting!
```

### Example 2 — Displaying Numbers

You can display numbers without quotes:

```csharp
Console.WriteLine("My favourite number is:");  // Displays text
Console.WriteLine(42);                          // Displays the number 42
Console.WriteLine("The year is:");             // Displays text
Console.WriteLine(2024);                        // Displays the number 2024
```

Expected output:
```
My favourite number is:
42
The year is:
2024
```

### Example 3 — Blank Lines

An empty `Console.WriteLine()` with nothing inside it outputs a blank line:

```csharp
Console.WriteLine("First paragraph, first line.");
Console.WriteLine("First paragraph, second line.");
Console.WriteLine();                              // Empty line as spacer
Console.WriteLine("Second paragraph, first line.");
Console.WriteLine("Second paragraph, second line.");
```

Expected output:
```
First paragraph, first line.
First paragraph, second line.

Second paragraph, first line.
Second paragraph, second line.
```

### Example 4 — Using Escape Sequences

```csharp
// \n creates a new line inside a single string
Console.WriteLine("Line 1\nLine 2\nLine 3");

// \t creates a tab (useful for simple tables)
Console.WriteLine("Name:\t\tAge:");
Console.WriteLine("Alice:\t\t25");
Console.WriteLine("Bob:\t\t30");

// \" puts a literal quote inside the string
Console.WriteLine("He said, \"C# is great!\"");
```

Expected output:
```
Line 1
Line 2
Line 3
Name:       Age:
Alice:      25
Bob:        30
He said, "C# is great!"
```

### Example 5 — Drawing with Characters

You can use WriteLine to draw simple ASCII art or borders:

```csharp
Console.WriteLine("================================");
Console.WriteLine("   Welcome to My C# Program!   ");
Console.WriteLine("================================");
Console.WriteLine();
Console.WriteLine("Today is a great day to learn.");
Console.WriteLine();
Console.WriteLine("================================");
```

Expected output:
```
================================
   Welcome to My C# Program!   
================================

Today is a great day to learn.

================================
```

---

## Part 11 — What Do You Think Happens?

These are thinking questions. Read each code block, decide what the output will be, then check your answer.

**Question 1:**
```csharp
Console.WriteLine("First");
Console.WriteLine("Second");
Console.WriteLine("Third");
```

What is the output?

> **Answer:**
> ```
> First
> Second
> Third
> ```
> Each WriteLine puts text on its own line.

---

**Question 2:**
```csharp
Console.Write("A");
Console.Write("B");
Console.Write("C");
Console.WriteLine();
Console.Write("D");
```

What is the output?

> **Answer:**
> ```
> ABC
> D
> ```
> Write does not add a new line. The empty `WriteLine()` creates the line break. "D" is on the next line but has no line break after it, so the cursor ends on the same line as D.

---

**Question 3:**
```csharp
Console.WriteLine("Hello\nWorld");
```

What is the output?

> **Answer:**
> ```
> Hello
> World
> ```
> The `\n` escape sequence creates a new line in the middle of the string.

---

**Question 4:**
```csharp
Console.WriteLine("1 + 1 = 2");
Console.WriteLine(1 + 1);
```

What is the output?

> **Answer:**
> ```
> 1 + 1 = 2
> 2
> ```
> The first line is text (in quotes), so it is displayed literally. The second line has no quotes, so C# actually performs the calculation and displays the result. Numbers without quotes are evaluated as actual numbers.

---

## Part 12 — The Debugging Section: What Happens When Things Go Wrong?

Making mistakes is part of programming. Let us intentionally break things to understand the error messages you will see.

### Exercise: Cause These Errors Yourself

In Visual Studio, edit your `Program.cs` to match each example below. Observe the error, read the message, then fix it.

---

**Mistake 1: Missing Semicolon**

```csharp
Console.WriteLine("Hello, World!")
// Missing the semicolon at the end!
```

What you will see: A red squiggly line under the end of line 1. In the Error List (bottom of screen):
```
CS1002  ; expected
```

Visual Studio is telling you: "I expected a semicolon here but did not find one."

**Fix:** Add the semicolon.

---

**Mistake 2: Missing Closing Parenthesis**

```csharp
Console.WriteLine("Hello, World!";
// Has a semicolon but is missing the closing parenthesis )
```

What you will see: Error CS1026 — `) expected`

The error message tells you exactly what was expected: a closing parenthesis.

**Fix:** Add the `)` before the semicolon.

---

**Mistake 3: Missing Closing Quote**

```csharp
Console.WriteLine("Hello, World!);
// The closing quote " is missing
```

What you will see: Red squiggly lines possibly spreading to multiple lines. The error might say: `CS1010 — Newline in constant` or `CS1514 — { expected`. Missing quotes confuse the compiler because it thinks the string continues onto the next lines.

**Fix:** Add the closing `"`.

---

**Mistake 4: Wrong Case**

```csharp
console.WriteLine("Hello, World!"); // lowercase 'c' in console
```

What you will see: `CS0103 — The name 'console' does not exist in the current context`

C# is case-sensitive. `Console` and `console` are completely different things. `Console` (capital C) is the pre-built class. `console` (lowercase) is nothing — it does not exist.

**Fix:** Capitalise the C.

---

**Mistake 5: Wrong Method Name**

```csharp
Console.Writeline("Hello, World!"); // lowercase 'l' in WriteLine
```

What you will see: `CS0117 — 'Console' does not contain a definition for 'Writeline'`

Again, C# is case-sensitive. `WriteLine` and `Writeline` are different. The method is named `WriteLine` (capital W, capital L).

**Fix:** Capitalise the L.

---

**Mistake 6: Missing Dot**

```csharp
ConsoleWriteLine("Hello, World!"); // Missing the dot
```

What you will see: `CS0103 — The name 'ConsoleWriteLine' does not exist`

Without the dot, C# sees this as one long name `ConsoleWriteLine` which does not exist. The dot is what separates the class name from the method name.

**Fix:** Add the dot.

---

### Reading Error Messages

Error messages follow this pattern:
```
CSxxxx  Error description    file.cs  line:column
```

- **CSxxxx** is the error code (all C# errors start with CS)
- The description says what went wrong
- The file and line number tell you exactly where the problem is

Get in the habit of reading the description before Googling. The description is often specific enough to tell you exactly what is wrong.

---

## Part 13 — Try It Exercises

Do these in Visual Studio. Write the code from scratch — do not copy-paste.

### Exercise 1: Your Introduction

Write a program that introduces you. Display four lines:
1. Your name
2. Your age
3. Your city or country
4. One thing you want to build with C#

Expected output (using placeholder info):
```
My name is Alice.
I am 25 years old.
I live in London.
I want to build a web app with C#.
```

**Solution:**
```csharp
Console.WriteLine("My name is Alice.");
Console.WriteLine("I am 25 years old.");
Console.WriteLine("I live in London.");
Console.WriteLine("I want to build a web app with C#.");
```

---

### Exercise 2: A Simple Receipt

Write a program that displays a store receipt. Use tab (`\t`) to align the prices.

Expected output:
```
====================
    SHOP RECEIPT    
====================
Coffee          $3.50
Sandwich        $6.00
Water           $1.50
--------------------
Total           $11.00
====================
```

**Solution:**
```csharp
Console.WriteLine("====================");
Console.WriteLine("    SHOP RECEIPT    ");
Console.WriteLine("====================");
Console.WriteLine("Coffee\t\t$3.50");
Console.WriteLine("Sandwich\t$6.00");
Console.WriteLine("Water\t\t$1.50");
Console.WriteLine("--------------------");
Console.WriteLine("Total\t\t$11.00");
Console.WriteLine("====================");
```

---

### Exercise 3: A Conversation

Write a program that displays a short two-person conversation, with each line of dialogue on its own line.

Expected output:
```
Alice: "Good morning!"
Bob: "Good morning! How are you?"
Alice: "I'm doing great, thanks. Learning C# today."
Bob: "That's awesome! It's a great language."
```

**Solution:**
```csharp
Console.WriteLine("Alice: \"Good morning!\"");
Console.WriteLine("Bob: \"Good morning! How are you?\"");
Console.WriteLine("Alice: \"I'm doing great, thanks. Learning C# today.\"");
Console.WriteLine("Bob: \"That's awesome! It's a great language.\"");
```

---

### Exercise 4: A Pattern

Using only `Console.Write` and `Console.WriteLine`, produce this output exactly:

```
*
**
***
****
*****
```

**Solution:**
```csharp
Console.WriteLine("*");
Console.WriteLine("**");
Console.WriteLine("***");
Console.WriteLine("****");
Console.WriteLine("*****");
```

---

### Exercise 5: A Box

Draw a box made of characters with text inside it:

```
+---------------------------+
|                           |
|   Hello from inside the   |
|          box!             |
|                           |
+---------------------------+
```

**Solution:**
```csharp
Console.WriteLine("+---------------------------+");
Console.WriteLine("|                           |");
Console.WriteLine("|   Hello from inside the   |");
Console.WriteLine("|          box!             |");
Console.WriteLine("|                           |");
Console.WriteLine("+---------------------------+");
```

---

## Challenge Exercise

Write a program that displays a simple calendar-style layout for one week.

Expected output:
```
============================================
           WEEKLY SCHEDULE                  
============================================
Day         Task                    Done?
--------------------------------------------
Monday      Morning run             Yes
Tuesday     Study C# for 1 hour     Yes
Wednesday   Read a book             No
Thursday    Study C# for 1 hour     No
Friday      Weekly review           No
============================================
```

**Solution:**
```csharp
Console.WriteLine("============================================");
Console.WriteLine("           WEEKLY SCHEDULE                  ");
Console.WriteLine("============================================");
Console.WriteLine("Day\t\tTask\t\t\tDone?");
Console.WriteLine("--------------------------------------------");
Console.WriteLine("Monday\t\tMorning run\t\tYes");
Console.WriteLine("Tuesday\t\tStudy C# for 1 hour\tYes");
Console.WriteLine("Wednesday\tRead a book\t\tNo");
Console.WriteLine("Thursday\tStudy C# for 1 hour\tNo");
Console.WriteLine("Friday\t\tWeekly review\t\tNo");
Console.WriteLine("============================================");
```

> **Note:** Tab alignment with `\t` depends on the tab stop settings of the console. The exact spacing may differ slightly from the expected output — this is normal. You will learn better ways to format output when we cover string formatting with variables.

---

## Key Takeaways

- `Console` is a class (blueprint) provided by .NET that represents the console window
- The dot `.` accesses things inside an object: `Console.WriteLine`
- `WriteLine` is a method (named action) that displays text then moves to a new line
- `Write` is similar but does not move to a new line
- Parentheses `()` hold the arguments (inputs) you give to a method
- Double quotes `""` create a string (piece of text)
- The semicolon `;` marks the end of a statement (instruction) — never forget it
- C# is case-sensitive: `Console` and `console` are completely different
- `\n` creates a new line, `\t` creates a tab, `\"` creates a literal quote inside a string
- Comments start with `//` and are completely ignored by the compiler
- Modern C# (top-level programs) does not require the `class Program` / `static void Main` wrapper

---

## What Is Next

In the next file (`04_VARIABLES_AND_TYPES.md`), you will learn how to store information in your programs. Right now you can only display text you literally typed — but what if you want to store someone's name, calculate an age, or remember a score? Variables are the answer.
