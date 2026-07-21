# Project 02: Library Management System

**Curriculum position:** After completing modules 04-06 (collections, OOP, modern C#)
**Time estimate:** 10-15 hours
**Difficulty:** Intermediate
**Prerequisite:** Complete Project 01

---

## What You Are Building

A complete library management system with books, members, borrowing, and reporting. This project introduces proper software architecture — the kind of structure you will see in professional codebases. The domain logic lives in service classes. The data access lives in repository classes. The console UI knows nothing about how data is stored.

---

## Architecture Overview

```
ConsoleBankingSystem/           <-- Project 01 (flat structure, everything in root)
LibrarySystem/
├── Domain/                     <-- What the system IS (pure C#, no frameworks)
│   ├── Book.cs
│   ├── Member.cs
│   └── BorrowRecord.cs
├── Services/                   <-- What the system DOES (business rules)
│   ├── BookService.cs
│   ├── MemberService.cs
│   └── BorrowingService.cs
├── Repositories/               <-- How data is stored (abstractions + implementations)
│   ├── IBookRepository.cs
│   ├── IMemberRepository.cs
│   ├── IBorrowRecordRepository.cs
│   └── JsonRepository.cs       <-- Implements all three
├── UI/                         <-- How the user interacts
│   ├── ConsoleUI.cs
│   ├── BookMenu.cs
│   ├── MemberMenu.cs
│   └── BorrowingMenu.cs
└── Program.cs
```

**Why this structure instead of everything in one folder?**

When your project has 5 files, it does not matter. When it has 50, you need to be able to find things. This structure answers the question "where does this code go?" for every piece of functionality. New developers on the team can navigate without asking.

More importantly, it enforces a dependency rule: Domain knows nothing about Services. Services know nothing about UI. If you find yourself writing `Console.WriteLine` inside a Service class, something is wrong.

---

## Domain Models

### What is a domain model?

A domain model represents a concept from the real world that your system tracks. It contains data and behavior that belongs to that concept. It has NO knowledge of databases, files, HTTP, or the console.

### Step 1.1 — Create the project

```bash
dotnet new console -n LibrarySystem
cd LibrarySystem
mkdir Domain Services Repositories UI
```

### Step 1.2 — Book.cs

```csharp
// Domain/Book.cs

namespace LibrarySystem.Domain;

public class Book
{
    public string Id { get; init; }
    public string ISBN { get; init; }
    public string Title { get; set; }
    public string Author { get; set; }
    public string Genre { get; set; }
    public int PublicationYear { get; set; }
    public int TotalCopies { get; set; }
    public int AvailableCopies { get; private set; }
    public DateTime AddedAt { get; init; }

    // WHY init? These properties can only be set during object construction.
    // After that, they are read-only. This prevents accidental mutation.
    // 'set' properties can be changed at any time.

    public Book(string isbn, string title, string author, string genre, int year, int copies = 1)
    {
        Id = Guid.NewGuid().ToString("N")[..8].ToUpper();
        ISBN = isbn.Trim();
        Title = title.Trim();
        Author = author.Trim();
        Genre = genre.Trim();
        PublicationYear = year;
        TotalCopies = copies;
        AvailableCopies = copies;
        AddedAt = DateTime.Now;
    }

    // Parameterless constructor needed for JSON deserialization
    public Book()
    {
        Id = "";
        ISBN = "";
        Title = "";
        Author = "";
        Genre = "";
    }

    public bool IsAvailable => AvailableCopies > 0;

    public bool CheckOut()
    {
        if (!IsAvailable) return false;
        AvailableCopies--;
        return true;
    }

    public void Return()
    {
        if (AvailableCopies < TotalCopies)
            AvailableCopies++;
    }

    public override string ToString()
        => $"[{Id}] \"{Title}\" by {Author} ({PublicationYear}) - {Genre} - {AvailableCopies}/{TotalCopies} available";
}
```

### Step 1.3 — Member.cs

```csharp
// Domain/Member.cs

namespace LibrarySystem.Domain;

public class Member
{
    public string Id { get; init; }
    public string Name { get; set; }
    public string Email { get; set; }
    public string Phone { get; set; }
    public DateTime JoinedAt { get; init; }
    public bool IsActive { get; set; }

    // Maximum books a member can borrow at once
    public const int MaxBooksAllowed = 5;

    public Member(string name, string email, string phone)
    {
        Id = Guid.NewGuid().ToString("N")[..8].ToUpper();
        Name = name.Trim();
        Email = email.Trim().ToLower();
        Phone = phone.Trim();
        JoinedAt = DateTime.Now;
        IsActive = true;
    }

    public Member()
    {
        Id = "";
        Name = "";
        Email = "";
        Phone = "";
    }

    public override string ToString()
        => $"[{Id}] {Name} - {Email} - Joined: {JoinedAt:yyyy-MM-dd} - {(IsActive ? "Active" : "Inactive")}";
}
```

### Step 1.4 — BorrowRecord.cs

```csharp
// Domain/BorrowRecord.cs

namespace LibrarySystem.Domain;

public enum BorrowStatus
{
    Active,
    Returned,
    Overdue
}

public class BorrowRecord
{
    public string Id { get; init; }
    public string MemberId { get; init; }
    public string BookId { get; init; }
    public DateTime BorrowedAt { get; init; }
    public DateTime DueDate { get; init; }
    public DateTime? ReturnedAt { get; private set; }  // Nullable — null means not yet returned

    // WHY nullable DateTime? The book has not been returned yet.
    // Using a magic value like DateTime.MinValue is unclear and bug-prone.
    // Nullable types make intent explicit: null = no value.

    public const int LoanPeriodDays = 14;
    public const decimal FinePerDay = 0.50m;  // 50 cents per day overdue

    public BorrowRecord(string memberId, string bookId)
    {
        Id = Guid.NewGuid().ToString("N")[..8].ToUpper();
        MemberId = memberId;
        BookId = bookId;
        BorrowedAt = DateTime.Now;
        DueDate = DateTime.Now.AddDays(LoanPeriodDays);
    }

    public BorrowRecord()
    {
        Id = "";
        MemberId = "";
        BookId = "";
    }

    public BorrowStatus Status
    {
        get
        {
            if (ReturnedAt.HasValue) return BorrowStatus.Returned;
            if (DateTime.Now > DueDate) return BorrowStatus.Overdue;
            return BorrowStatus.Active;
        }
    }

    public bool IsOverdue => Status == BorrowStatus.Overdue;

    public int DaysOverdue
    {
        get
        {
            if (!IsOverdue) return 0;
            DateTime endDate = ReturnedAt ?? DateTime.Now;
            return (int)(endDate - DueDate).TotalDays;
        }
    }

    public decimal FineAmount => DaysOverdue * FinePerDay;

    public int DaysRemaining
    {
        get
        {
            if (ReturnedAt.HasValue) return 0;
            int days = (int)(DueDate - DateTime.Now).TotalDays;
            return Math.Max(0, days);
        }
    }

    public void MarkReturned()
    {
        ReturnedAt = DateTime.Now;
    }

    public override string ToString()
        => $"[{Id}] Member: {MemberId} | Book: {BookId} | Due: {DueDate:yyyy-MM-dd} | Status: {Status}";
}
```

---

## Repository Layer

### What is a repository?

A repository is an abstraction over your data store. Your services do not know whether data is stored in JSON files, a SQL database, or memory. They talk to an interface. The concrete implementation handles the details.

**Why does this matter?** Later in the course you will replace `JsonBookRepository` with `EfCoreBookRepository`. Every service that depends on `IBookRepository` will continue to work without a single line change.

### Step 2.1 — Repository interfaces

```csharp
// Repositories/IBookRepository.cs

namespace LibrarySystem.Repositories;
using LibrarySystem.Domain;

public interface IBookRepository
{
    void Add(Book book);
    Book? GetById(string id);
    Book? GetByISBN(string isbn);
    IEnumerable<Book> GetAll();
    IEnumerable<Book> Search(string query);  // Searches title, author, genre
    void Update(Book book);
    void Remove(string id);
    void Save();
}
```

```csharp
// Repositories/IMemberRepository.cs

namespace LibrarySystem.Repositories;
using LibrarySystem.Domain;

public interface IMemberRepository
{
    void Add(Member member);
    Member? GetById(string id);
    Member? GetByEmail(string email);
    IEnumerable<Member> GetAll();
    void Update(Member member);
    void Save();
}
```

```csharp
// Repositories/IBorrowRecordRepository.cs

namespace LibrarySystem.Repositories;
using LibrarySystem.Domain;

public interface IBorrowRecordRepository
{
    void Add(BorrowRecord record);
    BorrowRecord? GetById(string id);
    IEnumerable<BorrowRecord> GetByMemberId(string memberId);
    IEnumerable<BorrowRecord> GetByBookId(string bookId);
    IEnumerable<BorrowRecord> GetActive();
    IEnumerable<BorrowRecord> GetOverdue();
    void Update(BorrowRecord record);
    void Save();
}
```

### Step 2.2 — JsonRepository (implements all three interfaces)

```csharp
// Repositories/JsonRepository.cs

using System.Text.Json;
using LibrarySystem.Domain;

namespace LibrarySystem.Repositories;

// WHY implement all three interfaces in one class?
// All data is stored in a single JSON file. Splitting into three classes
// would require three file reads/writes on every operation.
// This is a pragmatic choice for a single-file store.
// With a real database you would have three separate repository classes.

public class JsonRepository : IBookRepository, IMemberRepository, IBorrowRecordRepository
{
    private readonly string _filePath;
    private LibraryData _data;

    private static readonly JsonSerializerOptions JsonOptions = new()
    {
        WriteIndented = true,
        PropertyNameCaseInsensitive = true  // Handles inconsistent casing in saved files
    };

    public JsonRepository(string filePath = "library_data.json")
    {
        _filePath = filePath;
        _data = LoadFromFile() ?? new LibraryData();
    }

    // =========================================================
    // IBookRepository implementation
    // =========================================================

    public void Add(Book book) => _data.Books.Add(book);

    public Book? GetById(string id)
        => _data.Books.FirstOrDefault(b => b.Id == id);

    public Book? GetByISBN(string isbn)
        => _data.Books.FirstOrDefault(b => b.ISBN == isbn.Trim());

    public IEnumerable<Book> GetAll() => _data.Books.AsReadOnly();

    public IEnumerable<Book> Search(string query)
    {
        // WHY ToLower() on both sides?
        // "Clean Code" and "clean code" should match.
        // Case-insensitive search is almost always what users expect.
        string q = query.ToLower();
        return _data.Books.Where(b =>
            b.Title.ToLower().Contains(q) ||
            b.Author.ToLower().Contains(q) ||
            b.Genre.ToLower().Contains(q) ||
            b.ISBN.Contains(q));
    }

    public void Update(Book book)
    {
        int index = _data.Books.FindIndex(b => b.Id == book.Id);
        if (index >= 0) _data.Books[index] = book;
    }

    public void Remove(string id)
        => _data.Books.RemoveAll(b => b.Id == id);

    // =========================================================
    // IMemberRepository implementation
    // =========================================================

    public void Add(Member member) => _data.Members.Add(member);

    public Member? GetById(string id)
        => _data.Members.FirstOrDefault(m => m.Id == id);

    public Member? GetByEmail(string email)
        => _data.Members.FirstOrDefault(m => m.Email == email.ToLower());

    public IEnumerable<Member> GetAll() => _data.Members.AsReadOnly();

    public void Update(Member member)
    {
        int index = _data.Members.FindIndex(m => m.Id == member.Id);
        if (index >= 0) _data.Members[index] = member;
    }

    // =========================================================
    // IBorrowRecordRepository implementation
    // =========================================================

    public void Add(BorrowRecord record) => _data.BorrowRecords.Add(record);

    public BorrowRecord? GetById(string id)
        => _data.BorrowRecords.FirstOrDefault(r => r.Id == id);

    public IEnumerable<BorrowRecord> GetByMemberId(string memberId)
        => _data.BorrowRecords.Where(r => r.MemberId == memberId);

    public IEnumerable<BorrowRecord> GetByBookId(string bookId)
        => _data.BorrowRecords.Where(r => r.BookId == bookId);

    public IEnumerable<BorrowRecord> GetActive()
        => _data.BorrowRecords.Where(r => r.Status == BorrowStatus.Active);

    public IEnumerable<BorrowRecord> GetOverdue()
        => _data.BorrowRecords.Where(r => r.Status == BorrowStatus.Overdue);

    // =========================================================
    // Persistence
    // =========================================================

    public void Save()
    {
        try
        {
            string json = JsonSerializer.Serialize(_data, JsonOptions);
            File.WriteAllText(_filePath, json);
        }
        catch (IOException ex)
        {
            Console.WriteLine($"[ERROR] Could not save data: {ex.Message}");
        }
    }

    private LibraryData? LoadFromFile()
    {
        if (!File.Exists(_filePath)) return null;

        try
        {
            string json = File.ReadAllText(_filePath);
            return JsonSerializer.Deserialize<LibraryData>(json, JsonOptions);
        }
        catch (Exception ex)
        {
            Console.WriteLine($"[WARNING] Could not load saved data: {ex.Message}");
            return null;
        }
    }
}

// Internal data container for JSON serialization
internal class LibraryData
{
    public List<Book> Books { get; set; } = new();
    public List<Member> Members { get; set; } = new();
    public List<BorrowRecord> BorrowRecords { get; set; } = new();
}
```

---

## Service Layer

Services contain business rules. They orchestrate domain objects and repositories. They do not know about the console or JSON files.

### Step 3.1 — BookService.cs

```csharp
// Services/BookService.cs

using LibrarySystem.Domain;
using LibrarySystem.Repositories;

namespace LibrarySystem.Services;

public class BookService
{
    private readonly IBookRepository _bookRepo;
    private readonly IBorrowRecordRepository _borrowRepo;

    // WHY inject repositories through the constructor?
    // This is called Dependency Injection. The service declares what it needs;
    // the caller provides it. This makes the service testable — in tests you
    // can pass in a fake repository instead of a real file.

    public BookService(IBookRepository bookRepo, IBorrowRecordRepository borrowRepo)
    {
        _bookRepo = bookRepo;
        _borrowRepo = borrowRepo;
    }

    public Result<Book> AddBook(string isbn, string title, string author, string genre, int year, int copies)
    {
        // Business rule: no duplicate ISBNs
        if (_bookRepo.GetByISBN(isbn) != null)
            return Result<Book>.Fail($"A book with ISBN {isbn} already exists.");

        if (string.IsNullOrWhiteSpace(title))
            return Result<Book>.Fail("Title is required.");

        if (string.IsNullOrWhiteSpace(author))
            return Result<Book>.Fail("Author is required.");

        if (copies < 1)
            return Result<Book>.Fail("Must have at least one copy.");

        var book = new Book(isbn, title, author, genre, year, copies);
        _bookRepo.Add(book);
        _bookRepo.Save();

        return Result<Book>.Ok(book);
    }

    public Result RemoveBook(string bookId)
    {
        Book? book = _bookRepo.GetById(bookId);
        if (book == null)
            return Result.Fail($"Book {bookId} not found.");

        // Business rule: cannot remove a book that is currently borrowed
        bool hasBorrows = _borrowRepo.GetByBookId(bookId)
                                     .Any(r => r.Status == BorrowStatus.Active);

        if (hasBorrows)
            return Result.Fail("Cannot remove a book that is currently borrowed.");

        _bookRepo.Remove(bookId);
        _bookRepo.Save();

        return Result.Ok();
    }

    public IEnumerable<Book> SearchBooks(string query)
    {
        if (string.IsNullOrWhiteSpace(query))
            return _bookRepo.GetAll();

        return _bookRepo.Search(query);
    }

    public IEnumerable<Book> GetAllBooks() => _bookRepo.GetAll();

    public IEnumerable<Book> GetAvailableBooks()
        => _bookRepo.GetAll().Where(b => b.IsAvailable);

    // Reports

    public IEnumerable<(Book Book, int TimesCheckedOut)> GetMostBorrowedBooks(int top = 10)
    {
        // For each book, count how many borrow records reference it
        // WHY GroupBy? It groups all borrow records by BookId, then we count per group.
        return _borrowRepo.GetByBookId("") // We need all records — refactor below
                         .GroupBy(r => r.BookId)
                         .Select(g => new
                         {
                             BookId = g.Key,
                             Count = g.Count()
                         })
                         .OrderByDescending(x => x.Count)
                         .Take(top)
                         .Select(x => (
                             Book: _bookRepo.GetById(x.BookId)!,
                             TimesCheckedOut: x.Count
                         ))
                         .Where(x => x.Book != null);
    }
}
```

**Wait — `GetByBookId("")` returns nothing, not all records.** We need to add a `GetAll()` method to `IBorrowRecordRepository`. Update the interface and the implementation:

```csharp
// Add to IBorrowRecordRepository:
IEnumerable<BorrowRecord> GetAll();

// Add to JsonRepository:
public IEnumerable<BorrowRecord> GetAll() => _data.BorrowRecords.AsReadOnly();
```

Now fix `GetMostBorrowedBooks`:

```csharp
public IEnumerable<(Book Book, int TimesCheckedOut)> GetMostBorrowedBooks(int top = 10)
{
    return _borrowRepo.GetAll()
                      .GroupBy(r => r.BookId)
                      .Select(g => (
                          Book: _bookRepo.GetById(g.Key)!,
                          TimesCheckedOut: g.Count()
                      ))
                      .Where(x => x.Book != null)
                      .OrderByDescending(x => x.TimesCheckedOut)
                      .Take(top);
}
```

### Step 3.2 — The Result type

Many service methods need to return either success (with data) or failure (with an error message). Using exceptions for expected failures is poor practice — exceptions are for unexpected situations. A `Result` type makes success/failure explicit.

```csharp
// Services/Result.cs

namespace LibrarySystem.Services;

// Non-generic result — for operations that succeed or fail with a message
public class Result
{
    public bool IsSuccess { get; }
    public string ErrorMessage { get; }

    protected Result(bool isSuccess, string errorMessage)
    {
        IsSuccess = isSuccess;
        ErrorMessage = errorMessage;
    }

    public static Result Ok() => new(true, "");
    public static Result Fail(string message) => new(false, message);
}

// Generic result — for operations that return data on success
public class Result<T> : Result
{
    public T? Value { get; }

    private Result(bool isSuccess, T? value, string errorMessage)
        : base(isSuccess, errorMessage)
    {
        Value = value;
    }

    public static Result<T> Ok(T value) => new(true, value, "");
    public static new Result<T> Fail(string message) => new(false, default, message);
}
```

### Step 3.3 — MemberService.cs

```csharp
// Services/MemberService.cs

using LibrarySystem.Domain;
using LibrarySystem.Repositories;

namespace LibrarySystem.Services;

public class MemberService
{
    private readonly IMemberRepository _memberRepo;
    private readonly IBorrowRecordRepository _borrowRepo;

    public MemberService(IMemberRepository memberRepo, IBorrowRecordRepository borrowRepo)
    {
        _memberRepo = memberRepo;
        _borrowRepo = borrowRepo;
    }

    public Result<Member> RegisterMember(string name, string email, string phone)
    {
        if (string.IsNullOrWhiteSpace(name))
            return Result<Member>.Fail("Name is required.");

        if (string.IsNullOrWhiteSpace(email) || !email.Contains('@'))
            return Result<Member>.Fail("Valid email is required.");

        if (_memberRepo.GetByEmail(email) != null)
            return Result<Member>.Fail($"A member with email {email} already exists.");

        var member = new Member(name, email, phone);
        _memberRepo.Add(member);
        _memberRepo.Save();

        return Result<Member>.Ok(member);
    }

    public Member? FindMember(string idOrEmail)
    {
        // Try by ID first, then by email
        return _memberRepo.GetById(idOrEmail)
               ?? _memberRepo.GetByEmail(idOrEmail);
    }

    public IEnumerable<Member> GetAllMembers() => _memberRepo.GetAll();

    public IEnumerable<BorrowRecord> GetMemberHistory(string memberId)
        => _borrowRepo.GetByMemberId(memberId);

    public int GetActiveLoansCount(string memberId)
        => _borrowRepo.GetByMemberId(memberId).Count(r => r.Status == BorrowStatus.Active);

    public decimal GetTotalFines(string memberId)
        => _borrowRepo.GetByMemberId(memberId).Sum(r => r.FineAmount);

    public IEnumerable<(Member Member, decimal Fines)> GetOverdueMembers()
    {
        return _borrowRepo.GetOverdue()
                          .Select(r => r.MemberId)
                          .Distinct()
                          .Select(id => _memberRepo.GetById(id))
                          .Where(m => m != null)
                          .Select(m => (
                              Member: m!,
                              Fines: GetTotalFines(m!.Id)
                          ))
                          .OrderByDescending(x => x.Fines);
    }
}
```

### Step 3.4 — BorrowingService.cs

```csharp
// Services/BorrowingService.cs

using LibrarySystem.Domain;
using LibrarySystem.Repositories;

namespace LibrarySystem.Services;

public class BorrowingService
{
    private readonly IBookRepository _bookRepo;
    private readonly IMemberRepository _memberRepo;
    private readonly IBorrowRecordRepository _borrowRepo;
    private readonly MemberService _memberService;

    public BorrowingService(
        IBookRepository bookRepo,
        IMemberRepository memberRepo,
        IBorrowRecordRepository borrowRepo,
        MemberService memberService)
    {
        _bookRepo = bookRepo;
        _memberRepo = memberRepo;
        _borrowRepo = borrowRepo;
        _memberService = memberService;
    }

    public Result<BorrowRecord> BorrowBook(string memberId, string bookId)
    {
        Member? member = _memberRepo.GetById(memberId);
        if (member == null)
            return Result<BorrowRecord>.Fail($"Member {memberId} not found.");

        if (!member.IsActive)
            return Result<BorrowRecord>.Fail("Member account is inactive.");

        Book? book = _bookRepo.GetById(bookId);
        if (book == null)
            return Result<BorrowRecord>.Fail($"Book {bookId} not found.");

        if (!book.IsAvailable)
            return Result<BorrowRecord>.Fail($"\"{book.Title}\" is not available.");

        // Business rule: member cannot have more than MaxBooksAllowed active loans
        int activeLoans = _memberService.GetActiveLoansCount(memberId);
        if (activeLoans >= Member.MaxBooksAllowed)
            return Result<BorrowRecord>.Fail(
                $"Member has reached the maximum of {Member.MaxBooksAllowed} borrowed books.");

        // Business rule: member cannot borrow the same book twice simultaneously
        bool alreadyBorrowed = _borrowRepo.GetByMemberId(memberId)
                                          .Any(r => r.BookId == bookId && r.Status == BorrowStatus.Active);

        if (alreadyBorrowed)
            return Result<BorrowRecord>.Fail("Member already has this book checked out.");

        // All checks passed — perform the operation
        book.CheckOut();
        _bookRepo.Update(book);

        var record = new BorrowRecord(memberId, bookId);
        _borrowRepo.Add(record);
        _borrowRepo.Save();
        _bookRepo.Save();

        return Result<BorrowRecord>.Ok(record);
    }

    public Result<BorrowRecord> ReturnBook(string borrowRecordId)
    {
        BorrowRecord? record = _borrowRepo.GetById(borrowRecordId);
        if (record == null)
            return Result<BorrowRecord>.Fail($"Borrow record {borrowRecordId} not found.");

        if (record.Status == BorrowStatus.Returned)
            return Result<BorrowRecord>.Fail("This book has already been returned.");

        Book? book = _bookRepo.GetById(record.BookId);
        if (book == null)
            return Result<BorrowRecord>.Fail($"Book data is missing for record {borrowRecordId}.");

        record.MarkReturned();
        book.Return();

        _borrowRepo.Update(record);
        _bookRepo.Update(book);
        _borrowRepo.Save();
        _bookRepo.Save();

        if (record.FineAmount > 0)
        {
            Console.WriteLine($"  [FINE] Book was overdue by {record.DaysOverdue} day(s). Fine: {record.FineAmount:C}");
        }

        return Result<BorrowRecord>.Ok(record);
    }

    public IEnumerable<BorrowRecord> GetOverdueRecords()
        => _borrowRepo.GetOverdue();

    public IEnumerable<BorrowRecord> GetActiveLoansByMember(string memberId)
        => _borrowRepo.GetByMemberId(memberId).Where(r => r.Status == BorrowStatus.Active);
}
```

---

## UI Layer

### Step 4.1 — ConsoleUI helper

```csharp
// UI/ConsoleUI.cs

namespace LibrarySystem.UI;

public static class ConsoleUI
{
    public static void PrintHeader(string title)
    {
        Console.Clear();
        int width = 60;
        Console.WriteLine(new string('=', width));
        Console.WriteLine(title.ToUpper().PadLeft((width + title.Length) / 2).PadRight(width));
        Console.WriteLine(new string('=', width));
        Console.WriteLine();
    }

    public static void PrintSuccess(string message)
    {
        Console.ForegroundColor = ConsoleColor.Green;
        Console.WriteLine($"[OK] {message}");
        Console.ResetColor();
    }

    public static void PrintError(string message)
    {
        Console.ForegroundColor = ConsoleColor.Red;
        Console.WriteLine($"[ERROR] {message}");
        Console.ResetColor();
    }

    public static void PrintInfo(string message)
    {
        Console.ForegroundColor = ConsoleColor.Cyan;
        Console.WriteLine($"[INFO] {message}");
        Console.ResetColor();
    }

    public static void PrintWarning(string message)
    {
        Console.ForegroundColor = ConsoleColor.Yellow;
        Console.WriteLine($"[WARNING] {message}");
        Console.ResetColor();
    }

    public static string PromptRequired(string label)
    {
        string? input;
        do
        {
            Console.Write($"{label}: ");
            input = Console.ReadLine()?.Trim();
            if (string.IsNullOrWhiteSpace(input))
                PrintError("This field is required.");
        }
        while (string.IsNullOrWhiteSpace(input));

        return input;
    }

    public static string PromptOptional(string label, string defaultValue = "")
    {
        Console.Write($"{label} [{defaultValue}]: ");
        string? input = Console.ReadLine()?.Trim();
        return string.IsNullOrWhiteSpace(input) ? defaultValue : input;
    }

    public static int PromptInt(string label, int min = int.MinValue, int max = int.MaxValue)
    {
        while (true)
        {
            Console.Write($"{label}: ");
            if (int.TryParse(Console.ReadLine(), out int value) && value >= min && value <= max)
                return value;
            PrintError($"Please enter a number between {min} and {max}.");
        }
    }

    public static void Pause(string message = "Press any key to continue...")
    {
        Console.WriteLine();
        Console.WriteLine(message);
        Console.ReadKey();
    }

    public static string ShowMenu(string title, params string[] options)
    {
        PrintHeader(title);
        for (int i = 0; i < options.Length; i++)
            Console.WriteLine($"  {i + 1}. {options[i]}");
        Console.WriteLine("  0. Back / Exit");
        Console.WriteLine();
        Console.Write("Choose: ");
        return Console.ReadLine() ?? "0";
    }

    public static void PrintTable<T>(IEnumerable<T> items, string emptyMessage = "No items found.")
    {
        var list = items.ToList();
        if (!list.Any())
        {
            PrintInfo(emptyMessage);
            return;
        }

        foreach (var item in list)
            Console.WriteLine($"  {item}");

        Console.WriteLine($"\n  ({list.Count} item(s))");
    }
}
```

### Step 4.2 — BookMenu.cs

```csharp
// UI/BookMenu.cs

using LibrarySystem.Domain;
using LibrarySystem.Services;

namespace LibrarySystem.UI;

public class BookMenu
{
    private readonly BookService _bookService;

    public BookMenu(BookService bookService)
    {
        _bookService = bookService;
    }

    public void Show()
    {
        bool running = true;
        while (running)
        {
            string choice = ConsoleUI.ShowMenu("Book Management",
                "Add Book",
                "Search Books",
                "View All Books",
                "View Available Books",
                "Remove Book",
                "Most Borrowed Books");

            switch (choice)
            {
                case "1": AddBook(); break;
                case "2": SearchBooks(); break;
                case "3": ViewAllBooks(); break;
                case "4": ViewAvailableBooks(); break;
                case "5": RemoveBook(); break;
                case "6": MostBorrowedBooks(); break;
                case "0": running = false; break;
                default:
                    ConsoleUI.PrintError("Invalid option.");
                    ConsoleUI.Pause();
                    break;
            }
        }
    }

    private void AddBook()
    {
        ConsoleUI.PrintHeader("Add Book");

        string isbn = ConsoleUI.PromptRequired("ISBN");
        string title = ConsoleUI.PromptRequired("Title");
        string author = ConsoleUI.PromptRequired("Author");
        string genre = ConsoleUI.PromptOptional("Genre", "General");
        int year = ConsoleUI.PromptInt("Publication Year", 1000, DateTime.Now.Year);
        int copies = ConsoleUI.PromptInt("Number of Copies", 1, 100);

        var result = _bookService.AddBook(isbn, title, author, genre, year, copies);

        if (result.IsSuccess)
            ConsoleUI.PrintSuccess($"Added: {result.Value}");
        else
            ConsoleUI.PrintError(result.ErrorMessage);

        ConsoleUI.Pause();
    }

    private void SearchBooks()
    {
        ConsoleUI.PrintHeader("Search Books");
        Console.Write("Search query (title, author, genre, or ISBN): ");
        string query = Console.ReadLine() ?? "";

        var books = _bookService.SearchBooks(query).ToList();

        Console.WriteLine();
        ConsoleUI.PrintTable(books, "No books found matching your search.");
        ConsoleUI.Pause();
    }

    private void ViewAllBooks()
    {
        ConsoleUI.PrintHeader("All Books");
        ConsoleUI.PrintTable(_bookService.GetAllBooks(), "No books in the library.");
        ConsoleUI.Pause();
    }

    private void ViewAvailableBooks()
    {
        ConsoleUI.PrintHeader("Available Books");
        ConsoleUI.PrintTable(_bookService.GetAvailableBooks(), "No books currently available.");
        ConsoleUI.Pause();
    }

    private void RemoveBook()
    {
        ConsoleUI.PrintHeader("Remove Book");
        string bookId = ConsoleUI.PromptRequired("Book ID");

        var result = _bookService.RemoveBook(bookId);

        if (result.IsSuccess)
            ConsoleUI.PrintSuccess("Book removed.");
        else
            ConsoleUI.PrintError(result.ErrorMessage);

        ConsoleUI.Pause();
    }

    private void MostBorrowedBooks()
    {
        ConsoleUI.PrintHeader("Most Borrowed Books");

        var results = _bookService.GetMostBorrowedBooks(10).ToList();

        if (!results.Any())
        {
            ConsoleUI.PrintInfo("No borrowing data available.");
        }
        else
        {
            Console.WriteLine($"{"Rank",-6} {"Title",-40} {"Author",-25} {"Times Borrowed",-15}");
            Console.WriteLine(new string('-', 90));
            int rank = 1;
            foreach (var (book, count) in results)
            {
                string title = book.Title.Length > 38 ? book.Title[..38] + ".." : book.Title;
                string author = book.Author.Length > 23 ? book.Author[..23] + ".." : book.Author;
                Console.WriteLine($"{rank,-6} {title,-40} {author,-25} {count,-15}");
                rank++;
            }
        }

        ConsoleUI.Pause();
    }
}
```

### Step 4.3 — MemberMenu.cs

```csharp
// UI/MemberMenu.cs

using LibrarySystem.Domain;
using LibrarySystem.Services;

namespace LibrarySystem.UI;

public class MemberMenu
{
    private readonly MemberService _memberService;

    public MemberMenu(MemberService memberService)
    {
        _memberService = memberService;
    }

    public void Show()
    {
        bool running = true;
        while (running)
        {
            string choice = ConsoleUI.ShowMenu("Member Management",
                "Register Member",
                "View All Members",
                "Member Borrowing History",
                "Overdue Members (with fines)");

            switch (choice)
            {
                case "1": RegisterMember(); break;
                case "2": ViewAllMembers(); break;
                case "3": ViewMemberHistory(); break;
                case "4": ViewOverdueMembers(); break;
                case "0": running = false; break;
            }
        }
    }

    private void RegisterMember()
    {
        ConsoleUI.PrintHeader("Register Member");

        string name = ConsoleUI.PromptRequired("Full Name");
        string email = ConsoleUI.PromptRequired("Email");
        string phone = ConsoleUI.PromptOptional("Phone", "Not provided");

        var result = _memberService.RegisterMember(name, email, phone);

        if (result.IsSuccess)
            ConsoleUI.PrintSuccess($"Registered: {result.Value}");
        else
            ConsoleUI.PrintError(result.ErrorMessage);

        ConsoleUI.Pause();
    }

    private void ViewAllMembers()
    {
        ConsoleUI.PrintHeader("All Members");
        ConsoleUI.PrintTable(_memberService.GetAllMembers(), "No members registered.");
        ConsoleUI.Pause();
    }

    private void ViewMemberHistory()
    {
        ConsoleUI.PrintHeader("Member Borrowing History");
        string id = ConsoleUI.PromptRequired("Member ID or Email");

        var member = _memberService.FindMember(id);
        if (member == null)
        {
            ConsoleUI.PrintError("Member not found.");
            ConsoleUI.Pause();
            return;
        }

        Console.WriteLine($"\nHistory for: {member}");
        Console.WriteLine();

        var history = _memberService.GetMemberHistory(member.Id).ToList();

        if (!history.Any())
        {
            ConsoleUI.PrintInfo("No borrowing history.");
        }
        else
        {
            foreach (var record in history.OrderByDescending(r => r.BorrowedAt))
                Console.WriteLine($"  {record}");

            decimal totalFines = _memberService.GetTotalFines(member.Id);
            if (totalFines > 0)
                ConsoleUI.PrintWarning($"Total outstanding fines: {totalFines:C}");
        }

        ConsoleUI.Pause();
    }

    private void ViewOverdueMembers()
    {
        ConsoleUI.PrintHeader("Overdue Members");

        var overdue = _memberService.GetOverdueMembers().ToList();

        if (!overdue.Any())
        {
            ConsoleUI.PrintSuccess("No overdue members!");
        }
        else
        {
            Console.WriteLine($"{"Name",-30} {"Email",-35} {"Fines",-10}");
            Console.WriteLine(new string('-', 80));
            foreach (var (member, fines) in overdue)
                Console.WriteLine($"{member.Name,-30} {member.Email,-35} {fines,-10:C}");
        }

        ConsoleUI.Pause();
    }
}
```

### Step 4.4 — BorrowingMenu.cs

```csharp
// UI/BorrowingMenu.cs

using LibrarySystem.Domain;
using LibrarySystem.Services;

namespace LibrarySystem.UI;

public class BorrowingMenu
{
    private readonly BorrowingService _borrowingService;

    public BorrowingMenu(BorrowingService borrowingService)
    {
        _borrowingService = borrowingService;
    }

    public void Show()
    {
        bool running = true;
        while (running)
        {
            string choice = ConsoleUI.ShowMenu("Borrowing",
                "Borrow a Book",
                "Return a Book",
                "View Overdue Loans",
                "View Active Loans for Member");

            switch (choice)
            {
                case "1": BorrowBook(); break;
                case "2": ReturnBook(); break;
                case "3": ViewOverdue(); break;
                case "4": ViewMemberLoans(); break;
                case "0": running = false; break;
            }
        }
    }

    private void BorrowBook()
    {
        ConsoleUI.PrintHeader("Borrow a Book");

        string memberId = ConsoleUI.PromptRequired("Member ID");
        string bookId = ConsoleUI.PromptRequired("Book ID");

        var result = _borrowingService.BorrowBook(memberId, bookId);

        if (result.IsSuccess)
        {
            ConsoleUI.PrintSuccess("Book checked out successfully.");
            Console.WriteLine($"  Borrow Record ID: {result.Value!.Id}");
            Console.WriteLine($"  Due Date:         {result.Value.DueDate:yyyy-MM-dd}");
        }
        else
        {
            ConsoleUI.PrintError(result.ErrorMessage);
        }

        ConsoleUI.Pause();
    }

    private void ReturnBook()
    {
        ConsoleUI.PrintHeader("Return a Book");
        string recordId = ConsoleUI.PromptRequired("Borrow Record ID");

        var result = _borrowingService.ReturnBook(recordId);

        if (result.IsSuccess)
            ConsoleUI.PrintSuccess($"Book returned successfully. Record: {result.Value}");
        else
            ConsoleUI.PrintError(result.ErrorMessage);

        ConsoleUI.Pause();
    }

    private void ViewOverdue()
    {
        ConsoleUI.PrintHeader("Overdue Loans");
        var overdue = _borrowingService.GetOverdueRecords().ToList();

        if (!overdue.Any())
        {
            ConsoleUI.PrintSuccess("No overdue loans.");
        }
        else
        {
            ConsoleUI.PrintWarning($"{overdue.Count} overdue loan(s):");
            foreach (var record in overdue.OrderByDescending(r => r.DaysOverdue))
            {
                Console.WriteLine($"  {record}");
                Console.WriteLine($"    Overdue by {record.DaysOverdue} day(s). Fine: {record.FineAmount:C}");
            }
        }

        ConsoleUI.Pause();
    }

    private void ViewMemberLoans()
    {
        ConsoleUI.PrintHeader("Active Loans for Member");
        string memberId = ConsoleUI.PromptRequired("Member ID");

        var loans = _borrowingService.GetActiveLoansByMember(memberId).ToList();
        ConsoleUI.PrintTable(loans, "No active loans for this member.");

        ConsoleUI.Pause();
    }
}
```

---

## Step 5: CSV Export

```csharp
// Services/CsvExportService.cs

using LibrarySystem.Domain;
using LibrarySystem.Repositories;

namespace LibrarySystem.Services;

public class CsvExportService
{
    private readonly IBookRepository _bookRepo;
    private readonly IMemberRepository _memberRepo;
    private readonly IBorrowRecordRepository _borrowRepo;

    public CsvExportService(
        IBookRepository bookRepo,
        IMemberRepository memberRepo,
        IBorrowRecordRepository borrowRepo)
    {
        _bookRepo = bookRepo;
        _memberRepo = memberRepo;
        _borrowRepo = borrowRepo;
    }

    public void ExportBooks(string filePath = "books_export.csv")
    {
        var lines = new List<string>
        {
            "ID,ISBN,Title,Author,Genre,Year,TotalCopies,AvailableCopies"
        };

        foreach (var book in _bookRepo.GetAll())
        {
            // WHY wrap fields in quotes? CSV fields with commas need quoting.
            // A book title like "C#, The Complete Reference" would break parsing otherwise.
            lines.Add($"{book.Id},{book.ISBN},\"{EscapeCsv(book.Title)}\",\"{EscapeCsv(book.Author)}\",{book.Genre},{book.PublicationYear},{book.TotalCopies},{book.AvailableCopies}");
        }

        File.WriteAllLines(filePath, lines);
        Console.WriteLine($"Exported {lines.Count - 1} books to {filePath}");
    }

    public void ExportOverdueReport(string filePath = "overdue_report.csv")
    {
        var lines = new List<string>
        {
            "RecordId,MemberId,MemberName,BookId,BookTitle,DueDate,DaysOverdue,Fine"
        };

        foreach (var record in _borrowRepo.GetOverdue())
        {
            var member = _memberRepo.GetById(record.MemberId);
            var book = _bookRepo.GetById(record.BookId);

            lines.Add($"{record.Id},{record.MemberId},\"{member?.Name}\",{record.BookId},\"{EscapeCsv(book?.Title ?? "")}\",{record.DueDate:yyyy-MM-dd},{record.DaysOverdue},{record.FineAmount:F2}");
        }

        File.WriteAllLines(filePath, lines);
        Console.WriteLine($"Exported overdue report to {filePath}");
    }

    private static string EscapeCsv(string value)
        => value.Replace("\"", "\"\"");  // Escape quotes inside quoted fields
}
```

---

## Step 6: Program.cs — Wiring It All Together

```csharp
// Program.cs

using LibrarySystem.Repositories;
using LibrarySystem.Services;
using LibrarySystem.UI;

Console.Title = "Library Management System";

// ============================================================
// Composition root — this is where all dependencies are wired.
// WHY do this here? Program.cs is the only place that knows about
// concrete implementations. Everything else depends on interfaces.
// ============================================================

var repository = new JsonRepository("library_data.json");

var memberService = new MemberService(repository, repository);
var bookService = new BookService(repository, repository);
var borrowingService = new BorrowingService(repository, repository, repository, memberService);
var csvService = new CsvExportService(repository, repository, repository);

var bookMenu = new BookMenu(bookService);
var memberMenu = new MemberMenu(memberService);
var borrowingMenu = new BorrowingMenu(borrowingService);

bool running = true;
while (running)
{
    string choice = ConsoleUI.ShowMenu("Library Management System",
        "Books",
        "Members",
        "Borrowing",
        "Export CSV Reports");

    switch (choice)
    {
        case "1": bookMenu.Show(); break;
        case "2": memberMenu.Show(); break;
        case "3": borrowingMenu.Show(); break;
        case "4":
            ConsoleUI.PrintHeader("CSV Export");
            csvService.ExportBooks();
            csvService.ExportOverdueReport();
            ConsoleUI.PrintSuccess("Reports exported.");
            ConsoleUI.Pause();
            break;
        case "0":
            running = false;
            Console.WriteLine("Goodbye!");
            break;
    }
}
```

---

## LINQ Explained: Every Query in This Project

### `Where` — filtering

```csharp
// Keep only books that are available
_data.Books.Where(b => b.IsAvailable)
// b => b.IsAvailable is a lambda: "for each b, return b.IsAvailable"
// Where returns an IEnumerable<Book> containing only the matching items
```

### `FirstOrDefault` — find one item

```csharp
// Find the first book with this ISBN, or null if none exists
_data.Books.FirstOrDefault(b => b.ISBN == isbn)
// Never use First() unless you are CERTAIN an item exists. FirstOrDefault returns null.
```

### `Any` — check existence

```csharp
// Does any active borrow record reference this book?
_borrowRepo.GetByBookId(bookId).Any(r => r.Status == BorrowStatus.Active)
// Any() stops as soon as it finds one match — it does not scan the whole collection.
```

### `Select` — transform

```csharp
// Turn a list of accounts into a list of their data objects
bank.GetAllAccounts().Select(a => a.ToData())
// Each Account becomes an AccountData. The result type changes.
```

### `GroupBy` — aggregate by key

```csharp
_borrowRepo.GetAll()
    .GroupBy(r => r.BookId)         // Groups records by BookId
    .Select(g => (
        BookId: g.Key,              // g.Key is the BookId
        Count: g.Count()            // How many records in this group
    ))
```

### `OrderBy` / `OrderByDescending` — sorting

```csharp
history.OrderByDescending(r => r.BorrowedAt)  // Most recent first
       .ThenBy(r => r.BookId)                  // Break ties by BookId
```

### `Take` — limit results

```csharp
.OrderByDescending(x => x.Count)
.Take(10)       // Keep only the first 10 results
```

### `Sum` — aggregate a total

```csharp
_borrowRepo.GetByMemberId(memberId).Sum(r => r.FineAmount)
// Total fines across all records for this member
```

### `Distinct` — remove duplicates

```csharp
.Select(r => r.MemberId)  // Get all member IDs from overdue records
.Distinct()                // Remove duplicates — each member appears once
```

---

## Common Bugs in This Project

**Bug:** `NullReferenceException` when accessing `result.Value` after a failed result.
**Cause:** Calling `result.Value!.Id` when `result.IsSuccess` is false. Value is null.
**Fix:** Always check `result.IsSuccess` before accessing `result.Value`.

**Bug:** LINQ query returns stale data because you cached a list reference.
**Cause:** You stored `var books = _bookRepo.GetAll()` once, then added a book. The query was already materialized.
**Fix:** Always execute the query fresh. `_bookRepo.GetAll()` returns `IEnumerable` — it queries each time you iterate. If you call `.ToList()`, you get a snapshot.

**Bug:** JSON deserialization creates objects with null properties.
**Cause:** The JSON property names do not match the C# property names, and `PropertyNameCaseInsensitive` is not set.
**Fix:** Either add `PropertyNameCaseInsensitive = true` to `JsonSerializerOptions` (done above) or use `[JsonPropertyName("...")]` attributes to explicitly map names.

**Bug:** `AvailableCopies` goes negative after returning a book.
**Cause:** `Return()` increments without checking the cap.
**Fix:** The `Return()` method above checks `AvailableCopies < TotalCopies` before incrementing.

---

## Extension Challenges

**Challenge 1 — Reservation system**
Members can reserve a book that is currently checked out. When the book is returned, the system notifies the first member in the reservation queue.

**Challenge 2 — Search refinement**
Add advanced search: `SearchBooks(string? title, string? author, string? genre, int? yearFrom, int? yearTo)`. Use LINQ method chaining where each filter is applied only if the parameter is not null.

**Challenge 3 — Unit tests**
Create `LibrarySystem.Tests` with xUnit. Test BorrowingService edge cases:
- Member cannot borrow more than 5 books
- Member cannot borrow an unavailable book
- Returning a book increments available copies
- Overdue fine calculates correctly

**Challenge 4 — Pagination**
Add `IEnumerable<Book> GetAllPaged(int page, int pageSize)` to the book repository. Use LINQ `.Skip((page - 1) * pageSize).Take(pageSize)`.
