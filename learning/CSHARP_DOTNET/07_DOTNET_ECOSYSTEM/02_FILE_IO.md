# 02 — File I/O: Reading and Writing Files

## What You Will Learn
- The difference between `File`, `FileInfo`, `Directory`, and `DirectoryInfo`
- Reading entire files, line by line, and writing/appending content
- Streaming large files without running out of memory
- Working with file paths using the `Path` class
- Watching for file changes with `FileSystemWatcher`
- Doing file I/O asynchronously (the correct way in production code)
- Handling errors that file operations commonly throw

---

## The Real-World Analogy: Working with a Filing Cabinet

Think of your file system as a giant filing cabinet.

- **`File`** is like a set of quick-action tools: a stapler, scissors, and hole punch. You grab them, use them once, and put them back. One-shot operations.
- **`FileInfo`** is like a clipboard with a specific document's details attached. You hold onto it, check its properties (size, date modified), and operate on that same document repeatedly.
- **`Directory`** is like the quick-action tools for the cabinet drawers: open a drawer, list its contents, move it.
- **`DirectoryInfo`** is like a labeled tab on a specific drawer you plan to revisit.
- **`StreamReader`/`StreamWriter`** are like reading a scroll page by page rather than unrolling the whole thing at once — essential for very long scrolls that would cover the entire floor.

---

## Static vs Instance Classes

The most important concept before diving in:

```csharp
// File and Directory are STATIC classes — you call methods directly
File.ReadAllText("notes.txt");           // static method
Directory.GetFiles("C:\\temp");          // static method

// FileInfo and DirectoryInfo are INSTANCE classes — you create objects
var fileInfo = new FileInfo("notes.txt");
Console.WriteLine(fileInfo.Length);       // instance property
Console.WriteLine(fileInfo.LastWriteTime);

var dirInfo = new DirectoryInfo("C:\\temp");
foreach (var file in dirInfo.GetFiles("*.txt"))
{
    Console.WriteLine(file.Name);
}
```

**Rule of thumb:** Use the static `File`/`Directory` classes for one-off operations. Use the instance `FileInfo`/`DirectoryInfo` classes when you need multiple properties or methods on the same file or directory.

---

## Reading Files

### Read the Entire File at Once

```csharp
// File.ReadAllText — reads the ENTIRE file into one string
// Good for: small files (under ~10MB), config files, templates
string content = File.ReadAllText("story.txt");
Console.WriteLine(content);

// You can also specify the encoding (defaults to UTF-8)
string utf16Content = File.ReadAllText("unicode_story.txt", System.Text.Encoding.Unicode);
```

### Read All Lines into an Array

```csharp
// File.ReadAllLines — reads every line into a string array
// Each element of the array is one line (newline characters stripped)
string[] lines = File.ReadAllLines("employees.txt");

Console.WriteLine($"Total lines: {lines.Length}");

// Process each line
foreach (string line in lines)
{
    if (!string.IsNullOrWhiteSpace(line))  // skip blank lines
    {
        Console.WriteLine($"  Line: {line}");
    }
}
```

### Read Lines One at a Time (Memory Efficient)

```csharp
// File.ReadLines — returns IEnumerable<string>
// IMPORTANT: this does NOT load the whole file into memory
// It reads one line at a time — use this for large files
foreach (string line in File.ReadLines("huge_log.txt"))
{
    // Each line is read from disk only when the foreach asks for it
    if (line.Contains("ERROR"))
    {
        Console.WriteLine($"Found error: {line}");
    }
}
// The file is closed automatically when the foreach loop ends
```

**What do you think happens with `ReadAllLines` vs `ReadLines` on a 2GB log file?**

**Answer:** `ReadAllLines` loads all 2GB into a `string[]` in memory — you may get an `OutOfMemoryException`. `ReadLines` reads lazily, one line at a time, using only kilobytes of memory regardless of file size.

---

## Writing Files

### Write All Text (Overwrites)

```csharp
// File.WriteAllText — creates the file (or overwrites if it exists)
string report = "Daily Report\n============\nTotal sales: 1,234\nRefunds: 5";
File.WriteAllText("report.txt", report);

Console.WriteLine("Report written.");
```

### Append to a File

```csharp
// File.AppendAllText — adds to the END of the file without overwriting
// Creates the file if it does not exist
File.AppendAllText("log.txt", $"{DateTime.Now:yyyy-MM-dd HH:mm:ss} - Application started\n");
File.AppendAllText("log.txt", $"{DateTime.Now:yyyy-MM-dd HH:mm:ss} - User logged in\n");
File.AppendAllText("log.txt", $"{DateTime.Now:yyyy-MM-dd HH:mm:ss} - Data processed\n");

// Read it back
Console.WriteLine(File.ReadAllText("log.txt"));
```

### Write All Lines

```csharp
// File.WriteAllLines — writes an IEnumerable<string>, one element per line
var shoppingList = new List<string>
{
    "Apples",
    "Bread",
    "Milk",
    "Coffee"
};

File.WriteAllLines("shopping.txt", shoppingList);

// Append more lines
File.AppendAllLines("shopping.txt", new[] { "Eggs", "Butter" });

// Read them back
var items = File.ReadAllLines("shopping.txt");
Console.WriteLine($"Shopping list ({items.Length} items):");
foreach (var item in items)
    Console.WriteLine($"  - {item}");
```

---

## File Existence and Metadata

```csharp
string path = "report.txt";

// Always check before reading to avoid exceptions
if (File.Exists(path))
{
    var info = new FileInfo(path);

    Console.WriteLine($"File: {info.Name}");
    Console.WriteLine($"Full path: {info.FullName}");
    Console.WriteLine($"Size: {info.Length} bytes ({info.Length / 1024.0:F1} KB)");
    Console.WriteLine($"Created: {info.CreationTime:yyyy-MM-dd HH:mm:ss}");
    Console.WriteLine($"Modified: {info.LastWriteTime:yyyy-MM-dd HH:mm:ss}");
    Console.WriteLine($"Read-only: {info.IsReadOnly}");
    Console.WriteLine($"Extension: {info.Extension}");
}
else
{
    Console.WriteLine($"File not found: {path}");
}
```

---

## StreamReader and StreamWriter for Large Files

For files larger than a few megabytes, use streaming. A stream processes data in chunks rather than loading everything at once.

### StreamReader

```csharp
// StreamReader wraps a file and lets you read it piece by piece
// The 'using' statement ensures the file is CLOSED when done
// (even if an exception occurs)
using var reader = new StreamReader("large_dataset.txt");

int lineNumber = 0;
string? line;

// ReadLine() returns null when it reaches the end of the file
while ((line = reader.ReadLine()) != null)
{
    lineNumber++;
    // Process only the first 5 lines for this demo
    if (lineNumber <= 5)
    {
        Console.WriteLine($"Line {lineNumber}: {line}");
    }
}

Console.WriteLine($"Total lines processed: {lineNumber}");
// File is automatically closed here because of 'using'
```

### StreamWriter

```csharp
// StreamWriter writes to a file without loading it all into memory
// Second parameter: true = append mode, false = overwrite mode
using var writer = new StreamWriter("output.txt", append: false);

for (int i = 1; i <= 1000; i++)
{
    // WriteLine writes the text and adds a newline
    writer.WriteLine($"Record {i:D4}: {DateTime.Now:HH:mm:ss.fff}");

    // Flush every 100 lines — writes the buffer to disk
    // Without this, data stays in memory until the buffer fills or is closed
    if (i % 100 == 0)
    {
        writer.Flush();
        Console.WriteLine($"Written {i} records...");
    }
}
// File closes automatically here — final flush happens on Close/Dispose
Console.WriteLine("Done writing 1000 records.");
```

---

## FileStream for Binary Files

Text files contain characters. Binary files contain raw bytes (images, audio, PDFs, executables). Use `FileStream` for these.

```csharp
// Copy a binary file (like an image) byte by byte
// This is how File.Copy works internally
static void CopyBinaryFile(string sourcePath, string destinationPath)
{
    // FileMode.Open   = open existing file
    // FileMode.Create = create new file (overwrite if exists)
    // FileAccess.Read = we only want to read
    using var source = new FileStream(sourcePath, FileMode.Open, FileAccess.Read);
    using var dest   = new FileStream(destinationPath, FileMode.Create, FileAccess.Write);

    // Read and write in 4KB chunks instead of loading the entire file
    byte[] buffer = new byte[4096];  // 4096 bytes = 4KB buffer
    int bytesRead;

    // Read returns the number of bytes actually read (may be less than buffer size at end of file)
    while ((bytesRead = source.Read(buffer, 0, buffer.Length)) > 0)
    {
        dest.Write(buffer, 0, bytesRead);  // write exactly what we read
    }

    Console.WriteLine($"Copied {source.Length} bytes from {sourcePath} to {destinationPath}");
}

// Usage:
// CopyBinaryFile("photo.jpg", "photo_backup.jpg");
```

---

## The Path Class

`Path` is a static helper class for working with file path strings. It handles OS differences (Windows uses `\`, Linux uses `/`) automatically.

```csharp
// Always use Path.Combine instead of string concatenation for paths
// BAD: string path = folder + "\\" + filename;  -- breaks on Linux
// GOOD:
string folder = "C:\\Users\\Alice\\Documents";
string filename = "report.txt";
string fullPath = Path.Combine(folder, filename);
Console.WriteLine(fullPath);  // C:\Users\Alice\Documents\report.txt

// Works with multiple segments
string deepPath = Path.Combine("C:\\", "Users", "Alice", "Projects", "MyApp", "data.json");
Console.WriteLine(deepPath);  // C:\Users\Alice\Projects\MyApp\data.json

// Extract parts of a path
string filePath = "C:\\Users\\Alice\\Documents\\report_2024.pdf";
Console.WriteLine(Path.GetFileName(filePath));           // report_2024.pdf
Console.WriteLine(Path.GetFileNameWithoutExtension(filePath)); // report_2024
Console.WriteLine(Path.GetExtension(filePath));          // .pdf
Console.WriteLine(Path.GetDirectoryName(filePath));      // C:\Users\Alice\Documents
Console.WriteLine(Path.GetPathRoot(filePath));           // C:\

// Get a temporary file path (useful for intermediate work)
string tempFile = Path.GetTempFileName();  // creates an empty temp file
Console.WriteLine(tempFile);  // C:\Users\Alice\AppData\Local\Temp\tmp1A3B.tmp

// Build paths relative to the running application
string appDir = AppDomain.CurrentDomain.BaseDirectory;
string configPath = Path.Combine(appDir, "config", "settings.json");
Console.WriteLine(configPath);
```

---

## Environment.SpecialFolder

Do not hardcode paths like `C:\Users\Alice`. Different users have different home directories.

```csharp
// Get standard Windows/Linux/macOS directories in a cross-platform way

// The user's home directory: C:\Users\Alice on Windows, /home/alice on Linux
string home = Environment.GetFolderPath(Environment.SpecialFolder.UserProfile);
Console.WriteLine($"Home: {home}");

// My Documents: C:\Users\Alice\Documents
string docs = Environment.GetFolderPath(Environment.SpecialFolder.MyDocuments);
Console.WriteLine($"Documents: {docs}");

// AppData (user-specific app data): C:\Users\Alice\AppData\Roaming
string appData = Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData);
Console.WriteLine($"AppData: {appData}");

// Desktop
string desktop = Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
Console.WriteLine($"Desktop: {desktop}");

// Where your app should store its data:
string myAppData = Path.Combine(appData, "MyAppName");
Directory.CreateDirectory(myAppData);  // create if it doesn't exist
string settingsFile = Path.Combine(myAppData, "settings.json");
Console.WriteLine($"Settings: {settingsFile}");
```

---

## Directory Operations

```csharp
string tempDir = Path.Combine(Path.GetTempPath(), "MyAppDemo");

// Create a directory (does not throw if it already exists)
Directory.CreateDirectory(tempDir);

// Create some test files
File.WriteAllText(Path.Combine(tempDir, "alpha.txt"), "First file");
File.WriteAllText(Path.Combine(tempDir, "beta.txt"), "Second file");
File.WriteAllText(Path.Combine(tempDir, "gamma.log"), "Log file");
Directory.CreateDirectory(Path.Combine(tempDir, "subdir"));
File.WriteAllText(Path.Combine(tempDir, "subdir", "delta.txt"), "Nested file");

// List all files in the directory
Console.WriteLine("All files:");
foreach (string file in Directory.GetFiles(tempDir))
{
    Console.WriteLine($"  {Path.GetFileName(file)}");
}

// List only .txt files
Console.WriteLine("\nOnly .txt files:");
foreach (string file in Directory.GetFiles(tempDir, "*.txt"))
{
    Console.WriteLine($"  {Path.GetFileName(file)}");
}

// List files recursively (all subdirectories too)
Console.WriteLine("\nAll files (recursive):");
foreach (string file in Directory.GetFiles(tempDir, "*", SearchOption.AllDirectories))
{
    // Get path relative to tempDir for cleaner output
    string relative = Path.GetRelativePath(tempDir, file);
    Console.WriteLine($"  {relative}");
}

// List subdirectories
Console.WriteLine("\nSubdirectories:");
foreach (string dir in Directory.GetDirectories(tempDir))
{
    Console.WriteLine($"  {Path.GetFileName(dir)}/");
}

// Move and delete
File.Move(
    Path.Combine(tempDir, "alpha.txt"),
    Path.Combine(tempDir, "alpha_renamed.txt")
);
File.Delete(Path.Combine(tempDir, "gamma.log"));

// Delete entire directory and all its contents
Directory.Delete(tempDir, recursive: true);
Console.WriteLine("Cleanup complete.");
```

---

## Asynchronous File I/O

In production apps (especially web servers), always use async file I/O. Synchronous operations block the thread — with async, the thread is freed to handle other work while waiting for the disk.

```csharp
// The async equivalent of every File method has the 'Async' suffix

// Async read
string content = await File.ReadAllTextAsync("config.json");

// Async write
await File.WriteAllTextAsync("output.txt", "Hello from async!");

// Async read all lines
string[] lines = await File.ReadAllLinesAsync("data.txt");

// Async append
await File.AppendAllTextAsync("log.txt", $"{DateTime.Now}: Event occurred\n");
```

```csharp
// Async StreamReader for large files
async Task ProcessLargeFileAsync(string path)
{
    using var reader = new StreamReader(path);
    int lineCount = 0;
    string? line;

    // ReadLineAsync returns null at end of file
    while ((line = await reader.ReadLineAsync()) != null)
    {
        lineCount++;
        // Process the line without blocking the thread
        await ProcessLineAsync(line);
    }

    Console.WriteLine($"Processed {lineCount} lines");
}

async Task ProcessLineAsync(string line)
{
    // Simulated async work (in real code: database insert, HTTP call, etc.)
    await Task.Delay(0);  // placeholder
}
```

---

## FileSystemWatcher: React to File Changes

`FileSystemWatcher` monitors a directory and raises events when files are created, modified, deleted, or renamed.

```csharp
using var watcher = new FileSystemWatcher();

// Watch a specific directory
watcher.Path = Path.GetTempPath();

// Only watch .txt files
watcher.Filter = "*.txt";

// Watch for subdirectories too
watcher.IncludeSubdirectories = false;

// Subscribe to events
watcher.Created += (sender, e) =>
    Console.WriteLine($"[CREATED]  {e.Name}");

watcher.Changed += (sender, e) =>
    Console.WriteLine($"[CHANGED]  {e.Name}");

watcher.Deleted += (sender, e) =>
    Console.WriteLine($"[DELETED]  {e.Name}");

watcher.Renamed += (sender, e) =>
    Console.WriteLine($"[RENAMED]  {e.OldName} -> {e.Name}");

// Start watching
watcher.EnableRaisingEvents = true;

Console.WriteLine($"Watching {watcher.Path} for .txt changes. Press Enter to stop.");

// Create a test file to trigger the event
string testFile = Path.Combine(Path.GetTempPath(), "watcher_test.txt");
File.WriteAllText(testFile, "initial content");     // triggers Created
File.AppendAllText(testFile, "\nmore content");      // triggers Changed
File.Delete(testFile);                               // triggers Deleted

Console.ReadLine();
```

---

## Error Handling for File Operations

File I/O can fail for many reasons: file not found, no permissions, disk full, file locked by another process.

```csharp
static string SafeReadFile(string path)
{
    try
    {
        return File.ReadAllText(path);
    }
    catch (FileNotFoundException)
    {
        // The file does not exist — this is expected in many scenarios
        Console.WriteLine($"File not found: {path}");
        return string.Empty;
    }
    catch (DirectoryNotFoundException)
    {
        // A folder in the path does not exist
        Console.WriteLine($"Directory not found in path: {path}");
        return string.Empty;
    }
    catch (UnauthorizedAccessException)
    {
        // The current user does not have permission to read this file
        Console.WriteLine($"Access denied: {path}");
        return string.Empty;
    }
    catch (IOException ex)
    {
        // General I/O error: disk full, file locked, network error, etc.
        Console.WriteLine($"I/O error reading {path}: {ex.Message}");
        return string.Empty;
    }
}

static bool SafeWriteFile(string path, string content)
{
    try
    {
        // Ensure the directory exists before writing
        string? directory = Path.GetDirectoryName(path);
        if (!string.IsNullOrEmpty(directory))
        {
            Directory.CreateDirectory(directory);  // safe even if already exists
        }

        File.WriteAllText(path, content);
        return true;
    }
    catch (UnauthorizedAccessException)
    {
        Console.WriteLine($"No write permission for: {path}");
        return false;
    }
    catch (IOException ex) when (ex.Message.Contains("disk"))
    {
        Console.WriteLine("Disk is full — cannot write file.");
        return false;
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Unexpected error: {ex.Message}");
        return false;
    }
}
```

---

## Exercises

### Exercise 1 — Simple Log File Writer

**Task:** Write a program that appends a timestamped log entry to `app.log` every time it runs.

```csharp
// LogWriter/Program.cs
static void AppendLog(string message, string logPath = "app.log")
{
    // Format: [2024-01-15 14:23:45] INFO: User message here
    string entry = $"[{DateTime.Now:yyyy-MM-dd HH:mm:ss}] INFO: {message}";

    // AppendAllText creates the file if it doesn't exist
    File.AppendAllText(logPath, entry + Environment.NewLine);
}

static void ShowLog(string logPath = "app.log")
{
    if (!File.Exists(logPath))
    {
        Console.WriteLine("No log file found.");
        return;
    }

    Console.WriteLine($"=== Log ({logPath}) ===");
    foreach (string line in File.ReadLines(logPath))
    {
        Console.WriteLine(line);
    }
}

// Main program
AppendLog("Application started");
AppendLog("Processing data...");
AppendLog("Processing complete — 500 records handled");

ShowLog();
```

**Expected output:**
```
=== Log (app.log) ===
[2024-01-15 14:23:45] INFO: Application started
[2024-01-15 14:23:45] INFO: Processing data...
[2024-01-15 14:23:45] INFO: Processing complete — 500 records handled
```

---

### Exercise 2 — CSV Reader

**Task:** Read a CSV file and parse it into a list of structured objects.

```csharp
// Create a sample CSV file first
string csvContent = """
Name,Age,City,Salary
Alice Johnson,29,New York,85000
Bob Smith,34,Chicago,72000
Carol White,41,San Francisco,110000
David Brown,26,Austin,65000
""";

File.WriteAllText("employees.csv", csvContent);

// CSV reading logic
record Employee(string Name, int Age, string City, decimal Salary);

static List<Employee> ReadEmployeeCsv(string path)
{
    var employees = new List<Employee>();

    // Skip the first line (header row)
    bool isFirstLine = true;

    foreach (string line in File.ReadLines(path))
    {
        if (isFirstLine)
        {
            isFirstLine = false;  // skip the header
            continue;
        }

        if (string.IsNullOrWhiteSpace(line)) continue;

        // Split on comma — for production use a proper CSV library
        string[] parts = line.Split(',');

        if (parts.Length != 4) continue;  // skip malformed lines

        employees.Add(new Employee(
            Name:   parts[0].Trim(),
            Age:    int.Parse(parts[1].Trim()),
            City:   parts[2].Trim(),
            Salary: decimal.Parse(parts[3].Trim())
        ));
    }

    return employees;
}

var employees = ReadEmployeeCsv("employees.csv");

Console.WriteLine($"Loaded {employees.Count} employees:\n");
foreach (var emp in employees.OrderByDescending(e => e.Salary))
{
    Console.WriteLine($"  {emp.Name,-20} | Age: {emp.Age} | {emp.City,-15} | ${emp.Salary:N0}");
}

decimal avgSalary = employees.Average(e => e.Salary);
Console.WriteLine($"\nAverage salary: ${avgSalary:N0}");
```

**Expected output:**
```
Loaded 4 employees:

  Carol White          | Age: 41 | San Francisco   | $110,000
  Alice Johnson        | Age: 29 | New York        | $85,000
  Bob Smith            | Age: 34 | Chicago         | $72,000
  David Brown          | Age: 26 | Austin          | $65,000

Average salary: $83,000
```

---

### Exercise 3 — File Backup Utility

**Task:** Build a utility that backs up files from a source directory by copying them to a backup directory with a timestamp suffix.

```csharp
static int BackupDirectory(string sourceDir, string backupDir)
{
    if (!Directory.Exists(sourceDir))
    {
        Console.WriteLine($"Source directory not found: {sourceDir}");
        return 0;
    }

    // Create the backup directory
    Directory.CreateDirectory(backupDir);

    string timestamp = DateTime.Now.ToString("yyyyMMdd_HHmmss");
    int filesCopied = 0;

    foreach (string sourcePath in Directory.GetFiles(sourceDir, "*", SearchOption.AllDirectories))
    {
        // Calculate relative path so we can recreate the folder structure
        string relativePath = Path.GetRelativePath(sourceDir, sourcePath);

        // Build the backup path, inserting the timestamp before the extension
        string nameWithoutExt = Path.GetFileNameWithoutExtension(sourcePath);
        string extension = Path.GetExtension(sourcePath);
        string backupFileName = $"{nameWithoutExt}_{timestamp}{extension}";

        // Preserve directory structure in the backup
        string relativeDir = Path.GetDirectoryName(relativePath) ?? "";
        string destDir = Path.Combine(backupDir, relativeDir);
        Directory.CreateDirectory(destDir);  // ensure destination folder exists

        string destPath = Path.Combine(destDir, backupFileName);

        File.Copy(sourcePath, destPath, overwrite: true);
        Console.WriteLine($"  Backed up: {relativePath} -> {backupFileName}");
        filesCopied++;
    }

    return filesCopied;
}

// Create some test files to back up
string source = Path.Combine(Path.GetTempPath(), "SourceFiles");
string backup = Path.Combine(Path.GetTempPath(), "BackupFiles");
Directory.CreateDirectory(source);
Directory.CreateDirectory(Path.Combine(source, "reports"));

File.WriteAllText(Path.Combine(source, "config.json"), "{\"version\": 1}");
File.WriteAllText(Path.Combine(source, "data.txt"), "Important data");
File.WriteAllText(Path.Combine(source, "reports", "monthly.pdf"), "PDF content");

Console.WriteLine("Starting backup...");
int count = BackupDirectory(source, backup);
Console.WriteLine($"\nBackup complete: {count} files backed up to {backup}");

// Cleanup
Directory.Delete(source, recursive: true);
Directory.Delete(backup, recursive: true);
```

**Expected output:**
```
Starting backup...
  Backed up: config.json -> config_20240115_142345.json
  Backed up: data.txt -> data_20240115_142345.txt
  Backed up: reports\monthly.pdf -> monthly_20240115_142345.pdf

Backup complete: 3 files backed up to C:\...\BackupFiles
```

---

### Exercise 4 — Config File Reader

**Task:** Write and read a simple key=value configuration file.

```csharp
// A simple key=value config reader (like a basic .env file)

static Dictionary<string, string> ReadConfig(string path)
{
    var config = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase);

    if (!File.Exists(path)) return config;

    foreach (string line in File.ReadLines(path))
    {
        // Skip blank lines and comment lines starting with #
        if (string.IsNullOrWhiteSpace(line) || line.TrimStart().StartsWith('#'))
            continue;

        int equalsIndex = line.IndexOf('=');
        if (equalsIndex <= 0) continue;  // skip lines without =

        string key   = line[..equalsIndex].Trim();   // everything before =
        string value = line[(equalsIndex + 1)..].Trim(); // everything after =

        config[key] = value;
    }

    return config;
}

static void WriteConfig(string path, Dictionary<string, string> config)
{
    var lines = new List<string>
    {
        $"# Configuration file — generated {DateTime.Now:yyyy-MM-dd HH:mm:ss}",
        $"# Do not edit manually",
        ""
    };

    foreach (var (key, value) in config)
    {
        lines.Add($"{key}={value}");
    }

    File.WriteAllLines(path, lines);
}

// Write a config
var settings = new Dictionary<string, string>
{
    ["AppName"]       = "MyApplication",
    ["Version"]       = "2.1.0",
    ["MaxConnections"] = "100",
    ["LogLevel"]      = "Information",
    ["DatabaseUrl"]   = "localhost:5432",
    ["EnableCache"]   = "true"
};

WriteConfig("app.config", settings);
Console.WriteLine("Config written.");

// Read it back
var loaded = ReadConfig("app.config");
Console.WriteLine($"\nLoaded {loaded.Count} settings:");
foreach (var (key, value) in loaded)
{
    Console.WriteLine($"  {key,-20} = {value}");
}

// Access a specific value with a default fallback
string appName  = loaded.GetValueOrDefault("AppName", "Unknown");
int maxConns    = int.Parse(loaded.GetValueOrDefault("MaxConnections", "50"));
bool cacheOn    = bool.Parse(loaded.GetValueOrDefault("EnableCache", "false"));

Console.WriteLine($"\nApp: {appName}, MaxConnections: {maxConns}, Cache: {cacheOn}");

// Cleanup
File.Delete("app.config");
```

**Expected output:**
```
Config written.

Loaded 6 settings:
  AppName              = MyApplication
  Version              = 2.1.0
  MaxConnections       = 100
  LogLevel             = Information
  DatabaseUrl          = localhost:5432
  EnableCache          = true

App: MyApplication, MaxConnections: 100, Cache: True
```

---

### Exercise 5 — Async File Processing Pipeline

**Task:** Process a large file asynchronously, transforming each line.

```csharp
// Generate a test file with 10,000 lines
async Task GenerateTestFileAsync(string path, int lineCount)
{
    using var writer = new StreamWriter(path);
    for (int i = 1; i <= lineCount; i++)
    {
        await writer.WriteLineAsync($"{i},{i * i},{Math.Sqrt(i):F4}");
    }
}

// Process the file: read it, transform each line, write results
async Task ProcessFileAsync(string inputPath, string outputPath)
{
    using var reader = new StreamReader(inputPath);
    using var writer = new StreamWriter(outputPath);

    await writer.WriteLineAsync("Number,Square,SquareRoot,IsEven");

    string? line;
    int processed = 0;

    while ((line = await reader.ReadLineAsync()) != null)
    {
        string[] parts = line.Split(',');
        int num        = int.Parse(parts[0]);
        int square     = int.Parse(parts[1]);
        double sqrt    = double.Parse(parts[2]);
        string isEven  = num % 2 == 0 ? "Yes" : "No";

        await writer.WriteLineAsync($"{num},{square},{sqrt:F4},{isEven}");
        processed++;
    }

    Console.WriteLine($"Processed {processed} lines.");
}

string input  = "numbers_input.txt";
string output = "numbers_output.txt";

Console.WriteLine("Generating test file...");
await GenerateTestFileAsync(input, 10_000);

Console.WriteLine("Processing file asynchronously...");
await ProcessFileAsync(input, output);

// Show first 5 lines of output
Console.WriteLine("\nFirst 5 lines of output:");
int shown = 0;
await foreach (string line in ReadLinesAsync(output))
{
    Console.WriteLine($"  {line}");
    if (++shown >= 5) break;
}

// Helper: async enumerable for reading lines
async IAsyncEnumerable<string> ReadLinesAsync(string path)
{
    using var reader = new StreamReader(path);
    string? line;
    while ((line = await reader.ReadLineAsync()) != null)
    {
        yield return line;
    }
}

// Cleanup
File.Delete(input);
File.Delete(output);
```

**Expected output:**
```
Generating test file...
Processing file asynchronously...
Processed 10000 lines.

First 5 lines of output:
  Number,Square,SquareRoot,IsEven
  1,1,1.0000,No
  2,4,1.4142,Yes
  3,9,1.7321,No
  4,16,2.0000,Yes
```

---

### Exercise 6 — Word Frequency Counter

**Task:** Read a text file and count how often each word appears, then write a report.

```csharp
static async Task<Dictionary<string, int>> CountWordFrequencyAsync(string path)
{
    var frequency = new Dictionary<string, int>(StringComparer.OrdinalIgnoreCase);

    await foreach (string line in ReadLinesAsync(path))
    {
        // Split on whitespace and punctuation, keep only alphabetic words
        var words = line.Split(new[] {' ', '\t', ',', '.', '!', '?', ';', ':', '"', '\''},
                               StringSplitOptions.RemoveEmptyEntries);

        foreach (string word in words)
        {
            string clean = word.Trim().ToLowerInvariant();
            if (clean.Length > 0)
            {
                frequency[clean] = frequency.GetValueOrDefault(clean, 0) + 1;
            }
        }
    }

    return frequency;
}

// Create a sample text
string text = """
    To be or not to be that is the question
    Whether tis nobler in the mind to suffer
    The slings and arrows of outrageous fortune
    Or to take arms against a sea of troubles
    And by opposing end them to die to sleep
    """;

await File.WriteAllTextAsync("hamlet.txt", text);

var wordCounts = await CountWordFrequencyAsync("hamlet.txt");

// Get top 10 words
var top10 = wordCounts
    .OrderByDescending(kv => kv.Value)
    .Take(10);

Console.WriteLine("Top 10 words:");
Console.WriteLine($"{"Word",-15} {"Count",5}");
Console.WriteLine(new string('-', 22));
foreach (var (word, count) in top10)
{
    Console.WriteLine($"{word,-15} {count,5}");
}

// Write report
var reportLines = new List<string> { "Word Frequency Report", "====================", "" };
foreach (var (word, count) in wordCounts.OrderByDescending(kv => kv.Value))
{
    reportLines.Add($"{word}: {count}");
}
await File.WriteAllLinesAsync("word_report.txt", reportLines);
Console.WriteLine($"\nFull report written to word_report.txt");

File.Delete("hamlet.txt");
File.Delete("word_report.txt");

async IAsyncEnumerable<string> ReadLinesAsync(string filePath)
{
    using var r = new StreamReader(filePath);
    string? l;
    while ((l = await r.ReadLineAsync()) != null) yield return l;
}
```

**Expected output:**
```
Top 10 words:
Word            Count
----------------------
to              7
the             4
or              3
be              2
...
```

---

## Key Takeaways

- Use `File` and `Directory` (static) for simple one-shot operations; use `FileInfo`/`DirectoryInfo` (instance) when you need multiple properties on the same path
- `File.ReadAllText` and `File.ReadAllLines` load the entire file into memory — avoid on files larger than a few MB
- `File.ReadLines` and `StreamReader` read lazily/streaming — use for large files
- `File.WriteAllText` overwrites; `File.AppendAllText` appends — do not confuse them
- Always use `Path.Combine` to build file paths — never string concatenation with `\` or `/`
- Use `Environment.GetFolderPath` to find user directories in a cross-platform way
- **Always use async I/O** (`ReadAllTextAsync`, `StreamReader.ReadLineAsync`) in web apps and services
- Wrap file operations in `try/catch` blocks handling `FileNotFoundException`, `UnauthorizedAccessException`, and `IOException`
- `using var` ensures file handles are closed even when exceptions occur — always use it with `StreamReader`/`StreamWriter`/`FileStream`
- `FileSystemWatcher` is useful for hot-reload scenarios (watching config files, processing uploaded files, etc.)
