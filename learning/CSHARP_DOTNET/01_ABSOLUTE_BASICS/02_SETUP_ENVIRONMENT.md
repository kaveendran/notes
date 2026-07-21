# Setting Up Your Environment
## Phase 1 — File 02 of 07

---

> **What this file covers:**
> How to install the .NET SDK, how to install Visual Studio 2022 Community (free), how to create your first project, and how to understand what all the files in that project mean.
>
> **Time to complete:** 60–90 minutes (mostly waiting for installers)
>
> **Prerequisites:** File 01 — What Is Programming?

---

## Before You Start

You will be downloading and installing software in this file. Here is what you need:

- A computer running Windows 10 or 11, macOS, or Linux
- An internet connection
- About 10–15 GB of free disk space (Visual Studio is large)
- About 30–60 minutes of time (most of that is waiting for downloads)

> **Note:** This file focuses on Windows with Visual Studio. If you are on macOS or Linux, the .NET SDK instructions are the same, but you may want to use VS Code with the C# Dev Kit extension instead of Visual Studio. The code in this curriculum works identically on all platforms.

---

## Step 1 — Install the .NET SDK

### What Is the SDK (and Why Do You Need It)?

SDK stands for **Software Development Kit**. It is the set of tools that compiles your C# code and runs your programs. Without the SDK, you cannot build or run C# code.

Think of the SDK like a kitchen's set of essential tools: the oven, the pots, the utensils. Without them, you have a recipe (your code) but no way to actually cook anything.

### How to Install It

**1.** Open your web browser and go to: `https://dotnet.microsoft.com/download`

You will see a page with download options. The page will usually recommend the best version for your computer.

**2.** Click the button that says "Download .NET SDK x64" (for most Windows computers). As of 2024, the recommended version is **.NET 8.0 (LTS)**. LTS means Long-Term Support — Microsoft will support this version for years, making it safe to learn on.

**3.** Once the download finishes, you will have a file that ends in `.exe` (on Windows). Double-click it.

**4.** A setup wizard opens. Click through the installation steps — the defaults are fine. Accept the license agreement when asked.

**5.** Wait for the installation to complete. This usually takes 2–5 minutes.

### Verifying the Installation

After installation, you need to confirm it worked. Here is how:

**On Windows:**
1. Press the Windows key on your keyboard
2. Type `cmd` and press Enter — this opens the Command Prompt (a black window)
3. You should see a blinking cursor after a path like `C:\Users\YourName>`
4. Type exactly this and press Enter: `dotnet --version`

**You should see something like:** `8.0.100`

The exact numbers may differ, but you should see a version number — not an error message.

> **If you see an error:** The most common cause is that you need to restart your computer after installing. Close the Command Prompt, restart, then try again.

> **What is the Command Prompt?** The Command Prompt (also called the terminal or CLI — Command Line Interface) is a text-based way to talk to your computer. You type commands as text, press Enter, and the computer responds with text. It looks old-fashioned, but programmers use it daily because it is precise and fast. You will use it occasionally throughout this curriculum.

---

## Step 2 — Install Visual Studio 2022 Community

### What Is Visual Studio?

Visual Studio is the application you will spend most of your time in. It is where you write, run, and debug your C# code. The Community edition is completely free for individual learners and small teams.

### How to Install It

**1.** Go to: `https://visualstudio.microsoft.com/vs/community/`

**2.** Click the "Download Visual Studio" button. This downloads a small installer file (called `vs_community.exe`).

**3.** Double-click the installer file you downloaded.

**4.** A window called the Visual Studio Installer opens. This is not Visual Studio itself — it is a program that manages the installation.

**5.** After a brief loading period, you will see a screen that says "Workloads." Workloads are pre-packaged groups of tools for specific kinds of development.

**6.** Check the box for **".NET desktop development"** — this is the workload you need for the console apps and desktop apps in this curriculum.

**7.** Also check **"ASP.NET and web development"** — you will need this for Phase 5. Installing it now saves time later.

**8.** On the right side of the screen, you will see a summary of what will be installed and how much disk space it needs (typically 8–15 GB).

**9.** Click the "Install" button in the bottom right.

**10.** Wait. This download and installation takes 20–60 minutes depending on your internet connection and computer speed. This is normal.

**You should see:** A progress bar moving, then eventually a "Launch" button.

### First Launch of Visual Studio

**1.** Click the "Launch" button, or find Visual Studio in your Start menu.

**2.** Visual Studio may ask you to sign in with a Microsoft account. You can skip this by clicking "Not now, maybe later." Signing in is optional for the Community edition.

**3.** Visual Studio will ask for a "Development Settings" preference. Select "Visual C#" from the dropdown and click "Start Visual Studio."

**4.** After a few seconds of loading, you will see the Visual Studio Start Window. It has a list of recent projects (empty for now) and some options on the right side.

**You should see:** A dark or light themed screen with "Open recent" on the left and buttons like "Create a new project" on the right.

> **Dark vs Light theme:** Visual Studio defaults to a blue theme. Many programmers prefer dark themes because they are easier on the eyes during long sessions. You can change the theme at any time via Tools → Options → Environment → General → Color theme.

---

## Step 3 — Create Your First Project

### What Is a Project?

A project is a container for all the files that make up one program. When you write a C# application, all its code files, configuration files, and resources live together in a project folder.

Think of a project like a folder for a school assignment — it keeps all the related pieces together.

### Creating a Console Application

**1.** In the Visual Studio Start Window, click **"Create a new project"**.

**2.** You will see a template picker. Templates are starting points — they give you a pre-made project structure so you do not have to build it from scratch.

**3.** In the search box at the top, type `console`. You will see filtered results.

**4.** Find **"Console App"** with the description "A project for creating a command-line application that can run on .NET on Windows, Linux and macOS." Make sure it says **C#** (not Visual Basic or F#). Click on it to select it, then click **"Next"**.

**5.** You will see the "Configure your new project" screen:
   - **Project name:** Type `HelloWorld` (no spaces — we will explain naming rules later)
   - **Location:** Choose a folder where your projects will live. A good choice is `C:\Users\YourName\source\repos` (Visual Studio may suggest this automatically)
   - **Solution name:** Leave this as `HelloWorld` (same as project name for now)
   - Check "Place solution and project in the same directory" for simplicity at this stage

**6.** Click **"Next"**.

**7.** You will see "Additional information." Make sure the Framework dropdown shows **.NET 8.0** or the latest version. Leave everything else as is.

**8.** Click **"Create"**.

**You should see:** Visual Studio opens with a file called `Program.cs` on the right side, containing a few lines of code. On the left side (or right, depending on layout) is the Solution Explorer — a tree view of all the files in your project.

---

## Step 4 — Understanding the Project Structure

### What You See in Solution Explorer

The Solution Explorer shows the file structure of your project. Let us look at each piece.

```
Solution 'HelloWorld' (1 of 1 project)
└── HelloWorld
    ├── Dependencies
    │   └── Analyzers, Frameworks, etc.
    ├── Properties
    │   └── launchSettings.json
    └── Program.cs
```

### The Solution File (.sln)

You will not see this in the Solution Explorer tree directly, but if you open your project folder in File Explorer, you will find a file ending in `.sln`. This is the **solution file** — it is a master list that says "this solution contains these projects." For now, your solution has one project. Professional applications often have many projects in one solution (e.g., one project for the web API, one for the shared models, one for the tests).

### The Project File (.csproj)

Inside the HelloWorld folder, there is a file called `HelloWorld.csproj`. This is the **project file** — it is a configuration file that tells the compiler everything it needs to know about your project:

- Which version of .NET to use
- What packages (libraries) to include
- Project settings and options

If you open it, it looks like this:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

</Project>
```

You do not need to edit this file manually very often. Visual Studio manages most of it for you. But here is what those settings mean in plain English:

| Setting | Plain English Meaning |
|---------|----------------------|
| `OutputType>Exe` | Build this as a runnable program (not a library) |
| `TargetFramework>net8.0` | Use .NET version 8 |
| `Nullable>enable` | Turn on null safety checking (we cover this later) |
| `ImplicitUsings>enable` | Automatically include the most common built-in namespaces |

### Program.cs — Your Code File

`Program.cs` is where your code lives. The `.cs` extension stands for C Sharp. This is the only file you need to edit right now.

When Visual Studio creates a new Console App project, `Program.cs` contains this starter code:

```csharp
// See https://aka.ms/new-console-template for more information
Console.WriteLine("Hello, World!");
```

You are looking at a complete, working C# program. Those two lines are all you need to display text on the screen. We will dissect every character of this in the next file.

### Properties / launchSettings.json

This file tells Visual Studio how to start your program when you press Run. It sets things like whether to open a console window, what environment variables to set, etc. You rarely need to change this.

### Dependencies

This section in Solution Explorer lists all the libraries your project uses. For a simple console app, this includes the .NET SDK itself and any analyzers (tools that check your code quality). As you add external packages in later phases, they will appear here.

---

## Step 5 — Running Your First Program

### The Run Button

At the top of Visual Studio, you will see a green play button (triangle) with your project name next to it. This is the Run button.

**1.** Click that green play button (or press `F5`).

**2.** Visual Studio will:
   - Compile your code (translate it to something runnable)
   - Start the .NET runtime
   - Run your program

**3.** A black console window (or a terminal panel inside Visual Studio) will appear and show:

```
Hello, World!
```

Then the program will exit and the window may close automatically, or it may say "Press any key to continue..." depending on your Visual Studio version.

**You should see:** `Hello, World!` displayed on a black background in a console window.

> **If the window closes too fast to read:** This is common. You can either:
> - Press `Ctrl+F5` instead of `F5` to run without the debugger (which keeps the window open)
> - Or add `Console.ReadLine();` as the last line of your Program.cs before the window shows, which pauses the program until you press Enter

### Congratulations

You have just compiled and run your first C# program. The computer followed your instruction (`Console.WriteLine("Hello, World!")`) and displayed text on screen.

---

## Step 6 — Understanding the Terminal / CLI Basics

### Running Programs from the Command Line

You can also run C# programs from the terminal without Visual Studio. This is useful to know, and you will use it occasionally.

**1.** Open the Command Prompt (Windows key → type `cmd` → Enter)

**2.** Navigate to your project folder. Navigation uses the `cd` command (which stands for "change directory"):

```
cd C:\Users\YourName\source\repos\HelloWorld
```

**3.** Run this command to build and run your program:

```
dotnet run
```

**You should see:** `Hello, World!`

### Key Terminal Commands to Know

| Command | What It Does | Example |
|---------|-------------|---------|
| `cd FolderName` | Go into a folder | `cd source` |
| `cd ..` | Go up one folder level | `cd ..` |
| `dir` (Windows) / `ls` (Mac/Linux) | List files in current folder | `dir` |
| `dotnet run` | Build and run your project | `dotnet run` |
| `dotnet build` | Build your project without running it | `dotnet build` |
| `dotnet new console -n MyApp` | Create a new console app project | (explained below) |
| `cls` (Windows) / `clear` (Mac/Linux) | Clear the terminal screen | `cls` |

### Creating a New Project from the Terminal

You can also create projects from the terminal instead of Visual Studio's GUI:

```
dotnet new console -n MySecondApp
cd MySecondApp
dotnet run
```

This creates a new console project called `MySecondApp`, navigates into it, and runs it. You will see `Hello, World!` again — the template starts with the same code.

---

## Step 7 — Customising Your Visual Studio Setup

### Useful Settings to Change

These are optional but make Visual Studio more pleasant to use for learning:

**Show line numbers:**
1. Go to Tools → Options
2. Expand Text Editor → All Languages
3. Check "Line numbers"
4. Click OK

Line numbers appear on the left of your code file. When an error message says "error on line 14," you will be able to find it instantly.

**Change the font size:**
1. Go to Tools → Options
2. Expand Environment → Fonts and Colors
3. In the "Show settings for" dropdown, choose "Text Editor"
4. Increase the font size to 14 or 16 if the default is too small

**Keep the console window open:**
When you press F5, the console window might close before you can read it. To keep it open:
1. Go to Tools → Options
2. Expand Debugging → General
3. Uncheck "Automatically close the console when debugging stops" if it exists
4. Alternatively, use `Ctrl+F5` to run without debugging — this always keeps the window open

---

## Troubleshooting Common Problems

### "dotnet is not recognized as a command"

This means the .NET SDK was installed but your terminal does not know where to find it.

**Solution:** Restart your computer. The installer adds .NET to your system's PATH (a list of locations where the terminal looks for programs), but the terminal needs to restart to see the new entry.

### Visual Studio is very slow to start

This is normal. Visual Studio is a large program. On first launch, it does a lot of background indexing. Give it 2–3 minutes. Subsequent launches are faster.

### "The project could not be built"

This usually means there is a syntax error in your code. Look in the Error List panel at the bottom of Visual Studio (View → Error List if it is not visible). The errors will show you what went wrong and which line number.

### "Hello, World!" appears then disappears immediately

Press `Ctrl+F5` instead of `F5`. This runs the program without the debugger attached, and Visual Studio will prompt "Press any key to continue..." after your program finishes, keeping the window visible.

---

## Checkpoint: Are You Ready to Continue?

Before moving to the next file, confirm each of these:

- [ ] You ran `dotnet --version` in the terminal and saw a version number
- [ ] Visual Studio 2022 Community opens without errors
- [ ] You created a HelloWorld project
- [ ] You pressed Run (or F5) and saw "Hello, World!" on your screen
- [ ] You can identify `Program.cs` in the Solution Explorer

If any of these are not checked, revisit the relevant step above before continuing. The next file assumes you have a working Visual Studio setup.

---

## Key Takeaways

- The .NET SDK is the toolchain that compiles and runs C# code; Visual Studio is the editor
- A solution (.sln) is a container for projects; a project (.csproj) is a container for code files
- `Program.cs` is where your C# code lives
- `dotnet run` in the terminal does the same thing as pressing the Run button in Visual Studio
- The compiler translates your code before running it; errors at this stage are shown as red squiggly lines
- Line numbers in Visual Studio make finding errors much easier — turn them on now

---

## What Is Next

In the next file (`03_YOUR_FIRST_PROGRAM.md`), you will examine every single character of `Console.WriteLine("Hello, World!")` and understand exactly what each piece means. You will then write multiple variations and encounter your first debugging challenge.
