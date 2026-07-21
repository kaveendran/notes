# Strings in Depth
## Phase 1 — File 06 of 07

---

> **What this file covers:**
> Strings as sequences of characters, all essential string methods (Length, ToUpper, ToLower, Trim, Contains, StartsWith, EndsWith, IndexOf, Substring, Replace, Split, Join), string interpolation deep dive, verbatim strings, multi-line strings, string comparison, and StringBuilder for performance.
>
> **Time to complete:** 2–3 hours
>
> **Prerequisites:** Files 01–05 — variables, types, and operators.

---

## Part 1 — What Is a String, Really?

### The Necklace Analogy

A `string` is not just "text." Think of it as a necklace of individual character beads, one bead per character.

```
"Hello"  =  H  e  l  l  o
             ↑  ↑  ↑  ↑  ↑
index:       0  1  2  3  4
```

Every bead (character) in the necklace has a position number called an **index**. Crucially, C# counts from **zero**, not one. The first character is at index 0, the second at index 1, and so on.

This zero-based counting is one of the foundational conventions of most programming languages. It will feel odd at first but will become natural quickly.

### Accessing Individual Characters

You can access individual characters using square brackets and an index:

```csharp
string word = "Hello";

char firstChar = word[0];    // 'H' — index 0 is the first character
char secondChar = word[1];   // 'e' — index 1 is the second character
char lastChar = word[4];     // 'o' — index 4 is the fifth (last) character

Console.WriteLine(firstChar);   // Output: H
Console.WriteLine(lastChar);    // Output: o

// Access the last character without knowing the length:
char reallyLast = word[word.Length - 1];  // word.Length is 5, so index 4
Console.WriteLine(reallyLast);  // Output: o
```

---

## Part 2 — String Properties

### `.Length`

Returns how many characters are in the string:

```csharp
string name = "Alice";
string emptyString = "";
string sentence = "Hello, World!";

Console.WriteLine(name.Length);         // Output: 5
Console.WriteLine(emptyString.Length);  // Output: 0
Console.WriteLine(sentence.Length);     // Output: 13
```

**Important:** Length counts every character including spaces, punctuation, and symbols.

```csharp
string spaced = "A B C";
Console.WriteLine(spaced.Length); // Output: 5 (A, space, B, space, C)
```

---

## Part 3 — Case Conversion Methods

### `.ToUpper()` and `.ToLower()`

Convert all characters to uppercase or lowercase:

```csharp
string original = "Hello, World!";

string upper = original.ToUpper();
string lower = original.ToLower();

Console.WriteLine(original); // Output: Hello, World!
Console.WriteLine(upper);    // Output: HELLO, WORLD!
Console.WriteLine(lower);    // Output: hello, world!
```

**Important:** These methods do NOT modify the original string. They return a NEW string. This is because strings in C# are **immutable** — once created, a string's contents cannot be changed. Every string method that "modifies" a string actually creates and returns a new one.

```csharp
string name = "alice";
name.ToUpper();                         // This creates a new string but throws it away!
Console.WriteLine(name);               // Still: alice

name = name.ToUpper();                 // This works: assign the result back
Console.WriteLine(name);               // Now: ALICE
```

### Practical Use: Case-Insensitive Comparison

```csharp
string input = "YES";
string expected = "yes";

// Wrong way: case-sensitive (would be false!)
bool matchWrong = input == expected;
Console.WriteLine($"Wrong match: {matchWrong}"); // False

// Right way: convert both to same case first
bool matchRight = input.ToLower() == expected.ToLower();
Console.WriteLine($"Right match: {matchRight}"); // True
```

---

## Part 4 — Trimming Whitespace

### `.Trim()`, `.TrimStart()`, `.TrimEnd()`

Whitespace is spaces, tabs, and newlines. These methods remove whitespace from the edges of a string.

**Analogy:** Like trimming the crust off a piece of bread — you remove the edges, keep the middle.

```csharp
string messy = "   Hello, World!   ";   // Leading and trailing spaces

string trimmed = messy.Trim();           // Remove both ends
string trimStart = messy.TrimStart();    // Remove left side only
string trimEnd = messy.TrimEnd();        // Remove right side only

Console.WriteLine($"[{trimmed}]");       // Output: [Hello, World!]
Console.WriteLine($"[{trimStart}]");     // Output: [Hello, World!   ]
Console.WriteLine($"[{trimEnd}]");       // Output: [   Hello, World!]
```

> **Why does this matter?** When users type input (their name, an email address, etc.), they often accidentally add spaces at the beginning or end. Always `Trim()` user input before processing it.

---

## Part 5 — Searching Within Strings

### `.Contains()`

Returns `true` if the string contains the specified text, `false` otherwise:

```csharp
string sentence = "The quick brown fox";

Console.WriteLine(sentence.Contains("fox"));    // True
Console.WriteLine(sentence.Contains("cat"));    // False
Console.WriteLine(sentence.Contains("quick"));  // True
Console.WriteLine(sentence.Contains("Quick"));  // False (case-sensitive!)
```

### `.StartsWith()` and `.EndsWith()`

Check if a string begins or ends with specific text:

```csharp
string email = "alice@example.com";
string fileName = "report_2024.pdf";

Console.WriteLine(email.EndsWith(".com"));       // True
Console.WriteLine(email.StartsWith("alice"));    // True
Console.WriteLine(fileName.EndsWith(".pdf"));    // True
Console.WriteLine(fileName.StartsWith("report")); // True
Console.WriteLine(fileName.EndsWith(".docx"));   // False
```

**Practical use:** Validating user input.

```csharp
string userEmail = "bob@gmail.com";
bool looksLikeEmail = userEmail.Contains("@") && userEmail.Contains(".");
Console.WriteLine($"Looks like an email: {looksLikeEmail}"); // True
```

### `.IndexOf()`

Returns the position (index) of the first occurrence of a character or string. Returns `-1` if not found.

```csharp
string sentence = "The quick brown fox";

int position = sentence.IndexOf("quick");
Console.WriteLine(position); // Output: 4 (starts at index 4)

int notFound = sentence.IndexOf("cat");
Console.WriteLine(notFound); // Output: -1 (not found)

// Find the @ in an email:
string email = "alice@example.com";
int atPosition = email.IndexOf('@');
Console.WriteLine($"@ is at position: {atPosition}"); // Output: 5
```

---

## Part 6 — Extracting Parts of Strings

### `.Substring()`

Extracts a portion of a string. Takes a starting index and optionally a length.

```csharp
string sentence = "Hello, World!";

// Start at index 7, take all remaining characters:
string world = sentence.Substring(7);
Console.WriteLine(world); // Output: World!

// Start at index 0, take 5 characters:
string hello = sentence.Substring(0, 5);
Console.WriteLine(hello); // Output: Hello

// Start at index 7, take 5 characters:
string world2 = sentence.Substring(7, 5);
Console.WriteLine(world2); // Output: World
```

### Combining `IndexOf` and `Substring`

This combination is powerful for extracting pieces of structured text:

```csharp
string email = "alice@example.com";

// Extract the username (everything before the @):
int atIndex = email.IndexOf('@');
string username = email.Substring(0, atIndex);
Console.WriteLine($"Username: {username}"); // Output: Username: alice

// Extract the domain (everything after the @):
string domain = email.Substring(atIndex + 1);
Console.WriteLine($"Domain: {domain}"); // Output: Domain: example.com
```

### String Ranges (Modern C# Syntax)

Modern C# (8+) has a cleaner syntax using ranges with `..`:

```csharp
string text = "Hello, World!";

// Get from index 7 to the end:
string end = text[7..];
Console.WriteLine(end); // Output: World!

// Get from start to index 5:
string start = text[..5];
Console.WriteLine(start); // Output: Hello

// Get from index 7 to index 12:
string middle = text[7..12];
Console.WriteLine(middle); // Output: World

// Get the last 6 characters using ^ (index from end):
string last6 = text[^6..];
Console.WriteLine(last6); // Output: World!
```

---

## Part 7 — Modifying Strings

### `.Replace()`

Returns a new string with all occurrences of one text replaced by another:

```csharp
string original = "I love cats. Cats are great. My cat is fluffy.";

// Replace all "cat"/"cats" — note: case-sensitive, does not catch "Cats"
string replaced = original.Replace("cats", "dogs");
Console.WriteLine(replaced);
// Output: I love dogs. Cats are great. My cat is fluffy.

// For case-insensitive replace, you would need to use StringComparison (covered later)
// Simple workaround: replace both cases
string replaced2 = original.Replace("cats", "dogs").Replace("Cats", "Dogs").Replace("cat", "dog");
Console.WriteLine(replaced2);
// Output: I love dogs. Dogs are great. My dog is fluffy.
```

### `.ToCharArray()`

Converts a string to an array of characters:

```csharp
string word = "Hello";
char[] letters = word.ToCharArray();

foreach (char letter in letters) // We cover foreach in Phase 2
{
    Console.Write(letter + " ");
}
// Output: H e l l o
```

---

## Part 8 — Splitting and Joining

### `.Split()`

Splits a string into an array of strings based on a separator:

**Analogy:** Imagine you have a sentence written on a rope, with pins separating the words. `.Split()` cuts at every pin, giving you individual word pieces.

```csharp
string sentence = "apple,banana,cherry,date";
string[] fruits = sentence.Split(',');   // Split on commas

Console.WriteLine(fruits[0]); // Output: apple
Console.WriteLine(fruits[1]); // Output: banana
Console.WriteLine(fruits[2]); // Output: cherry
Console.WriteLine(fruits[3]); // Output: date
Console.WriteLine(fruits.Length); // Output: 4

// Split on a space:
string words = "The quick brown fox";
string[] wordArray = words.Split(' ');
Console.WriteLine(wordArray.Length); // Output: 4
```

You can split on a string (not just a character):

```csharp
string data = "Alice||Bob||Charlie";
string[] names = data.Split("||");  // Split on double pipe
Console.WriteLine(names[0]); // Output: Alice
Console.WriteLine(names[1]); // Output: Bob
```

### `String.Join()`

Joins an array of strings into one string, with a separator:

```csharp
string[] fruits = { "apple", "banana", "cherry" };

string joined = String.Join(", ", fruits);
Console.WriteLine(joined); // Output: apple, banana, cherry

string joined2 = String.Join(" | ", fruits);
Console.WriteLine(joined2); // Output: apple | banana | cherry

string joined3 = String.Join("", fruits);
Console.WriteLine(joined3); // Output: applebananacherry
```

---

## Part 9 — Verbatim Strings and Multi-Line Strings

### Verbatim Strings `@""`

A verbatim string (prefixed with `@`) treats all characters literally — no escape sequences:

```csharp
// Normal string (needs \\ for backslash):
string path1 = "C:\\Users\\Alice\\Documents";
Console.WriteLine(path1); // Output: C:\Users\Alice\Documents

// Verbatim string (backslash is literal):
string path2 = @"C:\Users\Alice\Documents";
Console.WriteLine(path2); // Output: C:\Users\Alice\Documents
```

Verbatim strings are especially useful for file paths on Windows.

To include a double quote in a verbatim string, you double it (`""`):

```csharp
string quote = @"She said, ""Hello!""";
Console.WriteLine(quote); // Output: She said, "Hello!"
```

### Multi-Line Strings

Verbatim strings can also span multiple lines:

```csharp
string multiLine = @"Line 1
Line 2
Line 3";

Console.WriteLine(multiLine);
// Output:
// Line 1
// Line 2
// Line 3
```

### Raw String Literals (C# 11+)

Modern C# supports raw string literals with triple quotes `"""`. These are great for JSON, HTML, or SQL inside C# code:

```csharp
string json = """
{
    "name": "Alice",
    "age": 25,
    "city": "London"
}
""";

Console.WriteLine(json);
```

---

## Part 10 — String Comparison

### `==` for Simple Comparison

For most cases, `==` works correctly for string comparison:

```csharp
string a = "Hello";
string b = "Hello";
string c = "hello";

Console.WriteLine(a == b); // True  (same content)
Console.WriteLine(a == c); // False (different case)
```

### `.Equals()` with String Comparison Options

For case-insensitive or culture-aware comparison, use `.Equals()` or `string.Compare`:

```csharp
string input = "HELLO";
string target = "hello";

// Case-insensitive comparison:
bool match = input.Equals(target, StringComparison.OrdinalIgnoreCase);
Console.WriteLine(match); // True

// Equivalent using string.Compare:
int result = string.Compare(input, target, StringComparison.OrdinalIgnoreCase);
Console.WriteLine(result); // 0 means equal
```

| Result of `string.Compare` | Meaning |
|--------------------------|---------|
| Negative number | First string comes before second |
| 0 | Strings are equal |
| Positive number | First string comes after second |

> **Which comparison to use?**
> - Use `==` for simple equality checks
> - Use `.Equals(s, StringComparison.OrdinalIgnoreCase)` when ignoring case
> - Use `string.Compare` when you need ordering (sorting, less-than, greater-than)

---

## Part 11 — String Interpolation Deep Dive

You have already used string interpolation (`$"..."`). Here are more features:

### Alignment and Format Specifiers

Inside `{}`, you can add alignment and format specifiers after a colon:

```csharp
string name = "Alice";
decimal salary = 95000m;
double score = 0.8756;
DateTime date = DateTime.Now;

// Right-align in 15 characters:
Console.WriteLine($"|{name,15}|");         // Output: |          Alice|

// Left-align in 15 characters (negative means left):
Console.WriteLine($"|{name,-15}|");        // Output: |Alice          |

// Currency with 2 decimal places:
Console.WriteLine($"Salary: {salary:C}");  // Output: Salary: $95,000.00

// Fixed decimal places:
Console.WriteLine($"Score: {score:F2}");   // Output: Score: 0.88

// Percentage:
Console.WriteLine($"Score: {score:P1}");   // Output: Score: 87.6%

// Date format:
Console.WriteLine($"Date: {date:dd/MM/yyyy}"); // Output: Date: 05/04/2026
```

### Expressions Inside Interpolation

```csharp
int a = 10;
int b = 3;

Console.WriteLine($"Sum: {a + b}");           // Output: Sum: 13
Console.WriteLine($"Quotient: {(double)a / b:F2}"); // Output: Quotient: 3.33
Console.WriteLine($"Is even: {a % 2 == 0}");  // Output: Is even: True
Console.WriteLine($"Uppercase: {"hello".ToUpper()}"); // Output: Uppercase: HELLO
```

---

## Part 12 — StringBuilder for Performance

### Why Regular String Concatenation Can Be Slow

Every time you use `+` to join strings, C# creates a brand new string in memory. If you are building a string in a loop (thousands of iterations), this creates thousands of temporary string objects.

**Analogy:** Imagine you are writing a report. Instead of writing on paper and adding sentences, you rewrite the entire report from scratch every time you add a sentence. For a 10-sentence report, that means rewriting 55 total sentences. Wasteful!

`StringBuilder` is a mutable string builder — you can append to it without creating new strings each time.

```csharp
using System.Text; // Need this for StringBuilder

// SLOW way (creates a new string each time):
string result = "";
for (int i = 0; i < 1000; i++)
{
    result += $"Item {i}, ";  // Creates a new string 1000 times
}

// FAST way with StringBuilder:
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 1000; i++)
{
    sb.Append($"Item {i}, ");  // Adds to existing buffer
}
string fastResult = sb.ToString();  // Convert to string at the end
```

### StringBuilder Methods

```csharp
using System.Text;

StringBuilder sb = new StringBuilder();

sb.Append("Hello");           // Add text without newline
sb.AppendLine(", World!");    // Add text with newline
sb.Append("This is ");
sb.AppendLine("C#.");
sb.Insert(0, ">>> ");         // Insert at position 0 (beginning)
sb.Replace("C#", "awesome"); // Replace all occurrences

Console.WriteLine(sb.ToString());
Console.WriteLine($"Length: {sb.Length}");

sb.Clear();                   // Empty the StringBuilder for reuse
Console.WriteLine($"After clear, length: {sb.Length}");
```

> **When to use StringBuilder:** When you are building a string in a loop or concatenating more than about 5 strings. For simple one-line concatenations, `+` or `$""` is perfectly fine.

---

## Part 13 — What Do You Think Happens?

**Question 1:**
```csharp
string s = "Hello";
s.ToUpper();
Console.WriteLine(s);
```
What is the output?

> **Answer:** `Hello` — `ToUpper()` returns a new string. The original `s` is unchanged because strings are immutable. You would need `s = s.ToUpper()` to update it.

---

**Question 2:**
```csharp
string text = "Hello";
Console.WriteLine(text.Length);
Console.WriteLine(text[0]);
Console.WriteLine(text[text.Length - 1]);
```
What is the output?

> **Answer:**
> ```
> 5
> H
> o
> ```
> Length is 5. Index 0 is 'H'. Last index is Length-1 = 4, which is 'o'.

---

**Question 3:**
```csharp
string csv = "red,green,blue";
string[] colours = csv.Split(',');
Console.WriteLine(colours.Length);
Console.WriteLine(colours[1]);
```
What is the output?

> **Answer:**
> ```
> 3
> green
> ```
> Split creates 3 items. Index 1 is "green" (remember: index starts at 0, so 0=red, 1=green, 2=blue).

---

**Question 4:**
```csharp
string text = "   spaces   ";
Console.WriteLine(text.Length);
Console.WriteLine(text.Trim().Length);
```
What is the output?

> **Answer:**
> ```
> 12
> 6
> ```
> "   spaces   " has 3 spaces + 6 letters + 3 spaces = 12 characters. After Trim(), only "spaces" remains = 6 characters.

---

## Part 14 — Try It Exercises

### Exercise 1: String Inspector

Declare a string. Display its length, the first character, the last character, and whether it contains the letter 'e'.

```csharp
string word = "programming";

Console.WriteLine($"Word: {word}");
Console.WriteLine($"Length: {word.Length}");
Console.WriteLine($"First character: {word[0]}");
Console.WriteLine($"Last character: {word[word.Length - 1]}");
Console.WriteLine($"Contains 'e': {word.Contains('e')}");
```

---

### Exercise 2: Name Formatter

Given a string `fullName = "  alice johnson  "` (with extra spaces and wrong case), clean it up and format it as "JOHNSON, Alice".

Expected output:
```
Formatted: JOHNSON, Alice
```

**Solution:**
```csharp
string fullName = "  alice johnson  ";

// Clean and split
string cleaned = fullName.Trim();                          // Remove spaces
string[] parts = cleaned.Split(' ');                       // Split into first/last
string firstName = parts[0];
string lastName = parts[1];

// Format: LASTNAME, Firstname
string firstUpper = char.ToUpper(firstName[0]) + firstName.Substring(1).ToLower();
string formatted = $"{lastName.ToUpper()}, {firstUpper}";

Console.WriteLine($"Formatted: {formatted}");
```

---

### Exercise 3: Email Validator

Given an email string, check:
1. Does it contain exactly one `@`?
2. Does it contain a `.` after the `@`?
3. Is it longer than 5 characters?

Display whether each check passes.

**Solution:**
```csharp
string email = "user@example.com";

int atCount = 0;
foreach (char c in email)
    if (c == '@') atCount++;

bool hasOneAt = atCount == 1;
bool hasDotAfterAt = email.Contains('.');
bool longEnough = email.Length > 5;
bool looksValid = hasOneAt && hasDotAfterAt && longEnough;

Console.WriteLine($"Email: {email}");
Console.WriteLine($"Has one @: {hasOneAt}");
Console.WriteLine($"Has dot: {hasDotAfterAt}");
Console.WriteLine($"Long enough: {longEnough}");
Console.WriteLine($"Looks valid: {looksValid}");
```

---

### Exercise 4: CSV to Display

Given a CSV string `"Alice,25,London,Engineer"`, split it and display each field on its own line with a label.

Expected output:
```
Name:       Alice
Age:        25
City:       London
Occupation: Engineer
```

**Solution:**
```csharp
string csvLine = "Alice,25,London,Engineer";
string[] fields = csvLine.Split(',');

Console.WriteLine($"{"Name:",-12}{fields[0]}");
Console.WriteLine($"{"Age:",-12}{fields[1]}");
Console.WriteLine($"{"City:",-12}{fields[2]}");
Console.WriteLine($"{"Occupation:",-12}{fields[3]}");
```

---

### Exercise 5: Word Counter

Given a sentence, display how many words it contains (hint: split on spaces), and display the sentence in reverse word order.

**Solution:**
```csharp
string sentence = "The quick brown fox jumps over the lazy dog";
string[] words = sentence.Split(' ');
int wordCount = words.Length;

// Reverse the array
string[] reversed = new string[wordCount];
for (int i = 0; i < wordCount; i++)
    reversed[i] = words[wordCount - 1 - i];

string reversedSentence = String.Join(" ", reversed);

Console.WriteLine($"Original:  {sentence}");
Console.WriteLine($"Word count: {wordCount}");
Console.WriteLine($"Reversed:  {reversedSentence}");
```

---

## Challenge Exercise

**A Simple Template Engine**

You have a template string with placeholders like `{NAME}`, `{CITY}`, `{DATE}`. Replace the placeholders with actual values.

```
Template: "Dear {NAME}, thank you for registering from {CITY} on {DATE}."
Name: Alice
City: London
Date: 2026-04-05
```

Expected output:
```
Dear Alice, thank you for registering from London on 2026-04-05.
```

**Solution:**
```csharp
string template = "Dear {NAME}, thank you for registering from {CITY} on {DATE}.";

string name = "Alice";
string city = "London";
string date = "2026-04-05";

string result = template
    .Replace("{NAME}", name)
    .Replace("{CITY}", city)
    .Replace("{DATE}", date);

Console.WriteLine(result);
```

**Harder version:** Build the same result using StringBuilder, appending each piece:

```csharp
using System.Text;

string name = "Alice";
string city = "London";
string date = "2026-04-05";

StringBuilder sb = new StringBuilder();
sb.Append("Dear ");
sb.Append(name);
sb.Append(", thank you for registering from ");
sb.Append(city);
sb.Append(" on ");
sb.Append(date);
sb.Append(".");

Console.WriteLine(sb.ToString());
```

---

## Key Takeaways

- A string is an immutable sequence of characters; each character has a zero-based index
- `string.Length` returns the number of characters
- `ToUpper()` and `ToLower()` return new strings — they do not modify the original
- Always `Trim()` user input to remove accidental whitespace
- `Contains()`, `StartsWith()`, `EndsWith()` check if a string has specific content
- `IndexOf()` returns the position of text, or -1 if not found
- `Substring(start, length)` extracts a portion of a string
- `Replace(old, new)` returns a new string with substitutions
- `Split(separator)` breaks a string into an array; `String.Join(separator, array)` does the reverse
- Strings are immutable — every "modifying" method returns a new string
- `@""` is a verbatim string (no escape sequences, can span lines)
- `$""` is string interpolation — embed variables and expressions with `{}`
- `StringBuilder` is more efficient than `+` when building strings in loops
- Use `StringComparison.OrdinalIgnoreCase` for case-insensitive comparison

---

## What Is Next

In the next file (`07_READING_USER_INPUT.md`), you will make your programs interactive — reading data from the user and responding to it. Combined with variables, types, operators, and strings, this lets you build real programs that have a conversation with the user.
