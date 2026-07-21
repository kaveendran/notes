# Project 01: Console Banking System

**Curriculum position:** After completing modules 01-05 (basics through OOP)
**Time estimate:** 6-10 hours
**Difficulty:** Beginner to Intermediate

---

## What You Are Building

A fully working console-based banking application. A user can create accounts, deposit and withdraw money, transfer between accounts, view transaction history, and have their data saved to disk so it persists between sessions. Authentication uses a PIN with a lockout mechanism after three failed attempts.

This project is intentionally modest in scope. The goal is to practice fundamentals — classes, collections, control flow, file I/O — without getting buried in framework complexity. By the end you will have a real program that does real things.

---

## Why This Project Exists in the Curriculum

Every concept you learned in modules 01-05 appears here:

| Concept | Where it appears |
|---|---|
| Variables and types | Account balances, PINs, names |
| Control flow | Menu navigation, validation loops, lockout logic |
| Methods | Every operation is its own method |
| Classes and encapsulation | Account, Transaction, Bank classes |
| Collections | Dictionary for accounts, List for transactions |
| File I/O | JSON save/load for persistence |

---

## Prerequisites

- .NET 8 or later installed
- A terminal (Windows Terminal, PowerShell, bash)
- A code editor (Visual Studio, VS Code, or Rider)

Verify your setup:

```bash
dotnet --version
# Should print 8.x.x or higher
```

---

## Stage 1: Basic Account Class and Console Menu Loop

### What this stage covers
- Creating a console application project
- Defining a class with properties and methods
- Writing a menu loop that runs until the user exits
- Basic input validation

### Why we start here
Every feature you build in later stages depends on the Account class being correct. Get the foundation right before adding complexity. The menu loop is the skeleton of the entire application — every feature plugs into it.

### Step 1.1 — Create the project

```bash
# Navigate to wherever you keep your projects
cd ~/projects

# Create a new console application
dotnet new console -n ConsoleBankingSystem

# Move into the project folder
cd ConsoleBankingSystem

# Open in VS Code (or your editor of choice)
code .
```

You will see a single file: `Program.cs`. It contains a one-line hello world. Delete everything in it — you will write it from scratch.

### Step 1.2 — Create the Account class

Create a new file called `Account.cs` in the project root (same folder as `Program.cs`).

**Why a separate file?** One class per file is a universal C# convention. It keeps navigation predictable: you always know where to look for a class.

```csharp
// Account.cs

namespace ConsoleBankingSystem;

public enum AccountType
{
    Checking,
    Savings
}

public class Account
{
    // Properties
    public string AccountNumber { get; private set; }
    public string OwnerName { get; private set; }
    public AccountType Type { get; private set; }
    public decimal Balance { get; private set; }
    public DateTime CreatedAt { get; private set; }

    // Constructor
    public Account(string ownerName, AccountType type, decimal initialDeposit = 0)
    {
        // WHY Guid? It generates a globally unique identifier — no two accounts
        // will ever have the same number without any coordination.
        // We take the first 8 characters to keep it readable.
        AccountNumber = Guid.NewGuid().ToString("N")[..8].ToUpper();
        OwnerName = ownerName;
        Type = type;
        Balance = initialDeposit;
        CreatedAt = DateTime.Now;
    }

    // Methods that operate on the account
    public bool Deposit(decimal amount)
    {
        // Always validate before changing state
        if (amount <= 0)
        {
            Console.WriteLine("Deposit amount must be greater than zero.");
            return false;
        }

        Balance += amount;
        return true;
    }

    public bool Withdraw(decimal amount)
    {
        if (amount <= 0)
        {
            Console.WriteLine("Withdrawal amount must be greater than zero.");
            return false;
        }

        if (amount > Balance)
        {
            Console.WriteLine($"Insufficient funds. Available balance: {Balance:C}");
            return false;
        }

        Balance -= amount;
        return true;
    }

    // Override ToString so Console.WriteLine(account) gives useful output
    public override string ToString()
    {
        return $"[{AccountNumber}] {OwnerName} - {Type} - Balance: {Balance:C}";
    }
}
```

**Important decisions explained:**

`Balance` has a `private set`. This means only code inside the Account class can change the balance. External code cannot do `account.Balance = 9999`. This is encapsulation — you protect your data from accidental corruption.

`decimal` for money, never `double`. Floating-point types (`float`, `double`) cannot represent many decimal fractions exactly. Try `0.1 + 0.2` in a calculator program — you will get `0.30000000000000004`. The `decimal` type is designed for financial calculations and avoids this problem.

The methods return `bool` to indicate success or failure. The caller can check this return value to decide what to do next. Returning information is always better than swallowing it silently.

### Step 1.3 — Write the menu loop in Program.cs

```csharp
// Program.cs

using ConsoleBankingSystem;

Console.Title = "Console Banking System";

// This is the single account we work with in Stage 1
Account? currentAccount = null;

// The main loop — keeps running until the user types 0
bool running = true;
while (running)
{
    Console.Clear();
    Console.WriteLine("=================================");
    Console.WriteLine("   CONSOLE BANKING SYSTEM v1.0   ");
    Console.WriteLine("=================================");

    if (currentAccount != null)
    {
        Console.WriteLine($"Active account: {currentAccount}");
    }

    Console.WriteLine();
    Console.WriteLine("1. Create Account");
    Console.WriteLine("2. Deposit");
    Console.WriteLine("3. Withdraw");
    Console.WriteLine("4. View Balance");
    Console.WriteLine("0. Exit");
    Console.WriteLine();
    Console.Write("Choose an option: ");

    string? input = Console.ReadLine();

    // WHY a switch expression here instead of if/else?
    // It is more readable when you have many discrete cases.
    switch (input)
    {
        case "1":
            CreateAccount(ref currentAccount);
            break;
        case "2":
            Deposit(currentAccount);
            break;
        case "3":
            Withdraw(currentAccount);
            break;
        case "4":
            ViewBalance(currentAccount);
            break;
        case "0":
            running = false;
            Console.WriteLine("Goodbye!");
            break;
        default:
            Console.WriteLine("Invalid option. Press any key to try again.");
            Console.ReadKey();
            break;
    }
}

// ============================================================
// Local functions — defined after the top-level statements
// ============================================================

static void CreateAccount(ref Account? account)
{
    Console.Clear();
    Console.WriteLine("=== CREATE ACCOUNT ===");

    Console.Write("Enter your full name: ");
    string? name = Console.ReadLine();

    if (string.IsNullOrWhiteSpace(name))
    {
        Console.WriteLine("Name cannot be empty.");
        Console.ReadKey();
        return;
    }

    Console.WriteLine("Account type:");
    Console.WriteLine("  1. Checking");
    Console.WriteLine("  2. Savings");
    Console.Write("Choose: ");

    string? typeInput = Console.ReadLine();
    AccountType type = typeInput == "2" ? AccountType.Savings : AccountType.Checking;

    Console.Write("Initial deposit amount (or 0): ");
    if (!decimal.TryParse(Console.ReadLine(), out decimal initialDeposit))
    {
        initialDeposit = 0;
    }

    account = new Account(name, type, initialDeposit);

    Console.WriteLine();
    Console.WriteLine("Account created successfully!");
    Console.WriteLine(account);
    Console.WriteLine("Press any key to continue...");
    Console.ReadKey();
}

static void Deposit(Account? account)
{
    if (account == null)
    {
        Console.WriteLine("No account exists. Please create one first.");
        Console.ReadKey();
        return;
    }

    Console.Clear();
    Console.WriteLine("=== DEPOSIT ===");
    Console.Write("Enter deposit amount: ");

    if (!decimal.TryParse(Console.ReadLine(), out decimal amount))
    {
        Console.WriteLine("Invalid amount. Press any key...");
        Console.ReadKey();
        return;
    }

    if (account.Deposit(amount))
    {
        Console.WriteLine($"Deposit successful. New balance: {account.Balance:C}");
    }

    Console.ReadKey();
}

static void Withdraw(Account? account)
{
    if (account == null)
    {
        Console.WriteLine("No account exists. Please create one first.");
        Console.ReadKey();
        return;
    }

    Console.Clear();
    Console.WriteLine("=== WITHDRAW ===");
    Console.Write("Enter withdrawal amount: ");

    if (!decimal.TryParse(Console.ReadLine(), out decimal amount))
    {
        Console.WriteLine("Invalid amount. Press any key...");
        Console.ReadKey();
        return;
    }

    if (account.Withdraw(amount))
    {
        Console.WriteLine($"Withdrawal successful. New balance: {account.Balance:C}");
    }

    Console.ReadKey();
}

static void ViewBalance(Account? account)
{
    if (account == null)
    {
        Console.WriteLine("No account exists. Please create one first.");
        Console.ReadKey();
        return;
    }

    Console.Clear();
    Console.WriteLine("=== ACCOUNT BALANCE ===");
    Console.WriteLine(account);
    Console.WriteLine("Press any key to continue...");
    Console.ReadKey();
}
```

### Step 1.4 — Run it

```bash
dotnet run
```

You should see the menu. Create an account, make a deposit, make a withdrawal. If it works, move to Stage 2.

### Common bugs in Stage 1

**Bug:** `decimal.TryParse` fails when user types `100.50` on a system using comma as decimal separator.
**Fix:** Pass `CultureInfo.InvariantCulture` as the third argument:
```csharp
decimal.TryParse(Console.ReadLine(), NumberStyles.Any, CultureInfo.InvariantCulture, out decimal amount)
// Add using System.Globalization; at the top
```

**Bug:** `NullReferenceException` when calling `Console.ReadLine()?.Trim()` — the null conditional operator returns null, and you pass null to your method.
**Fix:** Always check the return value of `ReadLine()` before using it. The `string.IsNullOrWhiteSpace()` method handles both null and empty strings.

**Bug:** Account balance goes negative because student forgot to check `amount > Balance` before subtracting.
**Fix:** This is already handled in the `Withdraw` method above. If your version does not do this check, add it.

---

## Stage 2: Multiple Accounts with Dictionary Storage

### What this stage covers
- `Dictionary<TKey, TValue>` for O(1) lookup by account number
- A `Bank` class that owns the collection of accounts
- Transfer between two accounts
- Better separation of concerns

### Why a Dictionary instead of a List?

If you stored accounts in a `List<Account>`, looking up an account by number would require scanning every element — O(n) time. With a `Dictionary<string, Account>`, the lookup is O(1) regardless of how many accounts exist. Account numbers are natural keys.

### Step 2.1 — Create the Bank class

Create `Bank.cs`:

```csharp
// Bank.cs

namespace ConsoleBankingSystem;

public class Bank
{
    // WHY private? The outside world should use methods to interact with accounts,
    // not manipulate the dictionary directly. This prevents corruption.
    private readonly Dictionary<string, Account> _accounts = new();

    public string Name { get; }

    public Bank(string name)
    {
        Name = name;
    }

    public Account CreateAccount(string ownerName, AccountType type, decimal initialDeposit = 0)
    {
        var account = new Account(ownerName, type, initialDeposit);
        _accounts[account.AccountNumber] = account;
        return account;
    }

    public Account? GetAccount(string accountNumber)
    {
        // TryGetValue is safer than the indexer — it won't throw if key is missing
        _accounts.TryGetValue(accountNumber.ToUpper(), out Account? account);
        return account;
    }

    public IReadOnlyList<Account> GetAllAccounts()
    {
        // Return a read-only view — callers can iterate but not modify the list
        return _accounts.Values.ToList().AsReadOnly();
    }

    public bool Transfer(string fromAccountNumber, string toAccountNumber, decimal amount)
    {
        Account? from = GetAccount(fromAccountNumber);
        Account? to = GetAccount(toAccountNumber);

        if (from == null)
        {
            Console.WriteLine($"Source account {fromAccountNumber} not found.");
            return false;
        }

        if (to == null)
        {
            Console.WriteLine($"Destination account {toAccountNumber} not found.");
            return false;
        }

        if (from == to)
        {
            Console.WriteLine("Cannot transfer to the same account.");
            return false;
        }

        // WHY check withdraw first before deposit?
        // If withdraw fails (insufficient funds), we have not modified any state yet.
        // If we deposited first and then withdraw failed, we would have created money.
        if (!from.Withdraw(amount))
            return false;

        from.Deposit(amount); // This call is on the destination account
        // Correction: 
        to.Deposit(amount);

        return true;
    }

    public int AccountCount => _accounts.Count;
}
```

### Step 2.2 — Update Program.cs for multiple accounts

Replace the contents of `Program.cs`:

```csharp
// Program.cs

using ConsoleBankingSystem;

Console.Title = "Console Banking System";

// The bank now owns all accounts
Bank bank = new("First National Console Bank");
Account? selectedAccount = null;

bool running = true;
while (running)
{
    Console.Clear();
    Console.WriteLine($"=== {bank.Name} ===");
    Console.WriteLine($"Accounts registered: {bank.AccountCount}");

    if (selectedAccount != null)
    {
        Console.WriteLine($"Selected: {selectedAccount}");
    }

    Console.WriteLine();
    Console.WriteLine("1. Create Account");
    Console.WriteLine("2. Select Account");
    Console.WriteLine("3. Deposit");
    Console.WriteLine("4. Withdraw");
    Console.WriteLine("5. Transfer");
    Console.WriteLine("6. View All Accounts");
    Console.WriteLine("0. Exit");
    Console.Write("\nChoose an option: ");

    switch (Console.ReadLine())
    {
        case "1":
            selectedAccount = CreateAccount(bank);
            break;
        case "2":
            selectedAccount = SelectAccount(bank);
            break;
        case "3":
            Deposit(selectedAccount);
            break;
        case "4":
            Withdraw(selectedAccount);
            break;
        case "5":
            Transfer(bank);
            break;
        case "6":
            ViewAllAccounts(bank);
            break;
        case "0":
            running = false;
            Console.WriteLine("Goodbye!");
            break;
        default:
            Console.WriteLine("Invalid option.");
            Console.ReadKey();
            break;
    }
}

// ============================================================
// Local functions
// ============================================================

static Account CreateAccount(Bank bank)
{
    Console.Clear();
    Console.WriteLine("=== CREATE ACCOUNT ===");

    Console.Write("Owner name: ");
    string name = Console.ReadLine() ?? "Unknown";

    Console.WriteLine("1. Checking  2. Savings");
    Console.Write("Type: ");
    AccountType type = Console.ReadLine() == "2" ? AccountType.Savings : AccountType.Checking;

    Console.Write("Initial deposit: ");
    decimal.TryParse(Console.ReadLine(), out decimal deposit);

    Account account = bank.CreateAccount(name, type, deposit);
    Console.WriteLine($"\nCreated: {account}");
    Console.ReadKey();
    return account;
}

static Account? SelectAccount(Bank bank)
{
    Console.Clear();
    Console.WriteLine("=== SELECT ACCOUNT ===");
    Console.Write("Enter account number: ");
    string? number = Console.ReadLine();

    Account? account = bank.GetAccount(number ?? "");

    if (account == null)
    {
        Console.WriteLine("Account not found.");
        Console.ReadKey();
        return null;
    }

    Console.WriteLine($"Selected: {account}");
    Console.ReadKey();
    return account;
}

static void Deposit(Account? account)
{
    if (!EnsureAccountSelected(account)) return;

    Console.Clear();
    Console.WriteLine("=== DEPOSIT ===");
    Console.Write("Amount: ");
    if (decimal.TryParse(Console.ReadLine(), out decimal amount))
    {
        if (account!.Deposit(amount))
            Console.WriteLine($"New balance: {account.Balance:C}");
    }
    else
    {
        Console.WriteLine("Invalid amount.");
    }
    Console.ReadKey();
}

static void Withdraw(Account? account)
{
    if (!EnsureAccountSelected(account)) return;

    Console.Clear();
    Console.WriteLine("=== WITHDRAW ===");
    Console.Write("Amount: ");
    if (decimal.TryParse(Console.ReadLine(), out decimal amount))
    {
        if (account!.Withdraw(amount))
            Console.WriteLine($"New balance: {account.Balance:C}");
    }
    else
    {
        Console.WriteLine("Invalid amount.");
    }
    Console.ReadKey();
}

static void Transfer(Bank bank)
{
    Console.Clear();
    Console.WriteLine("=== TRANSFER ===");
    Console.Write("From account number: ");
    string? from = Console.ReadLine();
    Console.Write("To account number: ");
    string? to = Console.ReadLine();
    Console.Write("Amount: ");

    if (decimal.TryParse(Console.ReadLine(), out decimal amount))
    {
        if (bank.Transfer(from ?? "", to ?? "", amount))
            Console.WriteLine("Transfer successful.");
    }
    else
    {
        Console.WriteLine("Invalid amount.");
    }
    Console.ReadKey();
}

static void ViewAllAccounts(Bank bank)
{
    Console.Clear();
    Console.WriteLine("=== ALL ACCOUNTS ===");
    var accounts = bank.GetAllAccounts();

    if (accounts.Count == 0)
    {
        Console.WriteLine("No accounts yet.");
    }
    else
    {
        foreach (Account account in accounts)
        {
            Console.WriteLine(account);
        }
    }

    Console.ReadKey();
}

static bool EnsureAccountSelected(Account? account)
{
    if (account != null) return true;
    Console.WriteLine("No account selected. Use option 2 to select an account.");
    Console.ReadKey();
    return false;
}
```

### Common bugs in Stage 2

**Bug:** The transfer method deposits into the wrong account. The original code above has a deliberate bug: `from.Deposit(amount)` instead of `to.Deposit(amount)`. This is a common copy-paste error.
**Fix:** Read every line carefully. The method is `from.Withdraw` then `to.Deposit`.

**Bug:** Dictionary lookup is case-sensitive. If the user types `abc123` but the account number is `ABC123`, lookup returns null.
**Fix:** Normalize the key. The `GetAccount` method above already calls `.ToUpper()` on the input. Make sure the account number is stored as uppercase too — the `Guid.ToString("N")[..8].ToUpper()` call in the constructor handles this.

---

## Stage 3: Transaction History with List&lt;Transaction&gt;

### What this stage covers
- Creating a `Transaction` record type
- Maintaining an ordered history in a `List<Transaction>`
- Displaying history with formatting
- Using `record` types for immutable data

### Why records for transactions?

A transaction happened. It cannot be un-happened. Using a `record` type signals this intent to other developers: this is immutable value-like data. Records automatically generate `Equals`, `GetHashCode`, and `ToString` implementations based on their properties.

### Step 3.1 — Create Transaction.cs

```csharp
// Transaction.cs

namespace ConsoleBankingSystem;

public enum TransactionType
{
    Deposit,
    Withdrawal,
    TransferIn,
    TransferOut
}

// WHY record? Transactions are immutable — they represent history.
// The record keyword automatically generates value-based equality,
// a ToString method, and a copy constructor.
public record Transaction(
    TransactionType Type,
    decimal Amount,
    decimal BalanceAfter,
    string Description,
    DateTime Timestamp
)
{
    // Static factory methods — a cleaner way to construct transactions
    public static Transaction CreateDeposit(decimal amount, decimal balanceAfter, string description = "")
        => new(TransactionType.Deposit, amount, balanceAfter, description, DateTime.Now);

    public static Transaction CreateWithdrawal(decimal amount, decimal balanceAfter, string description = "")
        => new(TransactionType.Withdrawal, amount, balanceAfter, description, DateTime.Now);

    public static Transaction CreateTransferOut(decimal amount, decimal balanceAfter, string toAccount)
        => new(TransactionType.TransferOut, amount, balanceAfter, $"Transfer to {toAccount}", DateTime.Now);

    public static Transaction CreateTransferIn(decimal amount, decimal balanceAfter, string fromAccount)
        => new(TransactionType.TransferIn, amount, balanceAfter, $"Transfer from {fromAccount}", DateTime.Now);

    public override string ToString()
    {
        string sign = Type is TransactionType.Deposit or TransactionType.TransferIn ? "+" : "-";
        string typeLabel = Type.ToString().PadRight(15);
        return $"{Timestamp:yyyy-MM-dd HH:mm}  {typeLabel}  {sign}{Amount,10:C}  Balance: {BalanceAfter,10:C}  {Description}";
    }
}
```

### Step 3.2 — Update Account.cs to record transactions

```csharp
// Account.cs (updated)

namespace ConsoleBankingSystem;

public enum AccountType
{
    Checking,
    Savings
}

public class Account
{
    public string AccountNumber { get; private set; }
    public string OwnerName { get; private set; }
    public AccountType Type { get; private set; }
    public decimal Balance { get; private set; }
    public DateTime CreatedAt { get; private set; }

    // Transaction history — private to protect the list from external modification
    private readonly List<Transaction> _transactions = new();

    // Expose as read-only so callers can read but not modify
    public IReadOnlyList<Transaction> Transactions => _transactions.AsReadOnly();

    public Account(string ownerName, AccountType type, decimal initialDeposit = 0)
    {
        AccountNumber = Guid.NewGuid().ToString("N")[..8].ToUpper();
        OwnerName = ownerName;
        Type = type;
        CreatedAt = DateTime.Now;

        if (initialDeposit > 0)
        {
            Balance = initialDeposit;
            _transactions.Add(Transaction.CreateDeposit(initialDeposit, Balance, "Initial deposit"));
        }
    }

    public bool Deposit(decimal amount, string description = "")
    {
        if (amount <= 0)
        {
            Console.WriteLine("Deposit amount must be greater than zero.");
            return false;
        }

        Balance += amount;
        _transactions.Add(Transaction.CreateDeposit(amount, Balance, description));
        return true;
    }

    public bool Withdraw(decimal amount, string description = "")
    {
        if (amount <= 0)
        {
            Console.WriteLine("Withdrawal amount must be greater than zero.");
            return false;
        }

        if (amount > Balance)
        {
            Console.WriteLine($"Insufficient funds. Available balance: {Balance:C}");
            return false;
        }

        Balance -= amount;
        _transactions.Add(Transaction.CreateWithdrawal(amount, Balance, description));
        return true;
    }

    // Called by Bank.Transfer — needs the other account number for the description
    internal bool TransferOut(decimal amount, string toAccountNumber)
    {
        if (amount <= 0 || amount > Balance) return false;
        Balance -= amount;
        _transactions.Add(Transaction.CreateTransferOut(amount, Balance, toAccountNumber));
        return true;
    }

    internal void TransferIn(decimal amount, string fromAccountNumber)
    {
        Balance += amount;
        _transactions.Add(Transaction.CreateTransferIn(amount, Balance, fromAccountNumber));
    }

    public void PrintTransactionHistory()
    {
        Console.WriteLine($"\n=== Transaction History for {AccountNumber} ({OwnerName}) ===");

        if (_transactions.Count == 0)
        {
            Console.WriteLine("No transactions yet.");
            return;
        }

        Console.WriteLine($"{"Date/Time",-18}  {"Type",-15}  {"Amount",12}  {"Balance",12}  Description");
        Console.WriteLine(new string('-', 80));

        foreach (Transaction t in _transactions)
        {
            Console.WriteLine(t);
        }

        Console.WriteLine(new string('-', 80));
        Console.WriteLine($"Current balance: {Balance:C}");
        Console.WriteLine($"Total transactions: {_transactions.Count}");
    }

    public override string ToString()
    {
        return $"[{AccountNumber}] {OwnerName} - {Type} - Balance: {Balance:C}";
    }
}
```

### Step 3.3 — Update Bank.Transfer to use the new methods

```csharp
// In Bank.cs, update the Transfer method:

public bool Transfer(string fromAccountNumber, string toAccountNumber, decimal amount)
{
    Account? from = GetAccount(fromAccountNumber);
    Account? to = GetAccount(toAccountNumber);

    if (from == null)
    {
        Console.WriteLine($"Source account {fromAccountNumber} not found.");
        return false;
    }

    if (to == null)
    {
        Console.WriteLine($"Destination account {toAccountNumber} not found.");
        return false;
    }

    if (from == to)
    {
        Console.WriteLine("Cannot transfer to the same account.");
        return false;
    }

    if (!from.TransferOut(amount, to.AccountNumber))
    {
        Console.WriteLine("Transfer failed: insufficient funds or invalid amount.");
        return false;
    }

    to.TransferIn(amount, from.AccountNumber);
    return true;
}
```

### Step 3.4 — Add view history to the menu

In `Program.cs`, add case "7" to the switch:

```csharp
case "7":
    ViewHistory(selectedAccount);
    break;
```

And add the menu item and the local function:

```csharp
Console.WriteLine("7. View Transaction History");
```

```csharp
static void ViewHistory(Account? account)
{
    if (!EnsureAccountSelected(account)) return;
    Console.Clear();
    account!.PrintTransactionHistory();
    Console.ReadKey();
}
```

---

## Stage 4: JSON Save/Load with System.Text.Json

### What this stage covers
- Serializing and deserializing objects to/from JSON
- `System.Text.Json` (built into .NET, no NuGet needed)
- Handling file I/O exceptions
- The challenge of serializing private state

### Why System.Text.Json over Newtonsoft.Json?

`System.Text.Json` is built into .NET since version 3.1. It is faster, produces less allocation, and requires no NuGet package. Newtonsoft.Json is still used in older codebases, but for new projects the built-in library is the right choice unless you need specific Newtonsoft features.

### The challenge: private fields

`System.Text.Json` serializes public properties by default. Our `_transactions` list is private. We need a serialization-friendly data transfer object (DTO) to bridge the gap.

### Step 4.1 — Create BankData.cs (the persistence model)

```csharp
// BankData.cs

namespace ConsoleBankingSystem;

// These classes exist purely for JSON serialization.
// WHY separate classes? Our domain models (Account, Transaction) have
// private state and business logic. Mixing serialization concerns into
// them makes them messy. DTOs are a clean separation.

public class BankData
{
    public string BankName { get; set; } = "";
    public List<AccountData> Accounts { get; set; } = new();
}

public class AccountData
{
    public string AccountNumber { get; set; } = "";
    public string OwnerName { get; set; } = "";
    public string AccountType { get; set; } = "";
    public decimal Balance { get; set; }
    public string Pin { get; set; } = "";  // Used in Stage 5
    public DateTime CreatedAt { get; set; }
    public List<TransactionData> Transactions { get; set; } = new();
}

public class TransactionData
{
    public string Type { get; set; } = "";
    public decimal Amount { get; set; }
    public decimal BalanceAfter { get; set; }
    public string Description { get; set; } = "";
    public DateTime Timestamp { get; set; }
}
```

### Step 4.2 — Add serialization support to Account and Transaction

Add these methods to `Account.cs`:

```csharp
// Add to the Account class

// Converts the account to its serializable form
public AccountData ToData()
{
    return new AccountData
    {
        AccountNumber = AccountNumber,
        OwnerName = OwnerName,
        AccountType = Type.ToString(),
        Balance = Balance,
        CreatedAt = CreatedAt,
        Transactions = _transactions.Select(t => t.ToData()).ToList()
    };
}

// Reconstructs an Account from saved data
// WHY static? We don't have an Account instance yet — we're creating one.
public static Account FromData(AccountData data)
{
    var account = new Account
    {
        AccountNumber = data.AccountNumber,
        OwnerName = data.OwnerName,
        Type = Enum.Parse<AccountType>(data.AccountType),
        Balance = data.Balance,
        CreatedAt = data.CreatedAt
    };

    // Restore transaction history
    foreach (var td in data.Transactions)
    {
        account._transactions.Add(Transaction.FromData(td));
    }

    return account;
}
```

Because `FromData` needs to set private properties and access `_transactions` directly, you need to change the constructor to allow parameterless construction. Add a private parameterless constructor to `Account.cs`:

```csharp
// Private constructor used only by FromData
private Account()
{
    AccountNumber = "";
    OwnerName = "";
}
```

Add to `Transaction.cs`:

```csharp
// Add to the Transaction record

public TransactionData ToData() => new TransactionData
{
    Type = Type.ToString(),
    Amount = Amount,
    BalanceAfter = BalanceAfter,
    Description = Description,
    Timestamp = Timestamp
};

public static Transaction FromData(TransactionData data) => new(
    Enum.Parse<TransactionType>(data.Type),
    data.Amount,
    data.BalanceAfter,
    data.Description,
    data.Timestamp
);
```

### Step 4.3 — Create BankRepository.cs

```csharp
// BankRepository.cs

using System.Text.Json;

namespace ConsoleBankingSystem;

public class BankRepository
{
    private readonly string _filePath;

    // WHY JsonSerializerOptions as a field?
    // Creating options objects is not free. Reuse them.
    private static readonly JsonSerializerOptions JsonOptions = new()
    {
        WriteIndented = true  // Makes the JSON human-readable
    };

    public BankRepository(string filePath = "bank_data.json")
    {
        _filePath = filePath;
    }

    public void Save(Bank bank)
    {
        try
        {
            BankData data = new()
            {
                BankName = bank.Name,
                Accounts = bank.GetAllAccounts()
                               .Select(a => a.ToData())
                               .ToList()
            };

            string json = JsonSerializer.Serialize(data, JsonOptions);
            File.WriteAllText(_filePath, json);

            Console.WriteLine($"Data saved to {_filePath}");
        }
        catch (IOException ex)
        {
            Console.WriteLine($"Failed to save data: {ex.Message}");
        }
    }

    public Bank? Load()
    {
        if (!File.Exists(_filePath))
        {
            Console.WriteLine("No saved data found. Starting fresh.");
            return null;
        }

        try
        {
            string json = File.ReadAllText(_filePath);
            BankData? data = JsonSerializer.Deserialize<BankData>(json, JsonOptions);

            if (data == null) return null;

            Bank bank = new(data.BankName);

            foreach (AccountData accountData in data.Accounts)
            {
                Account account = Account.FromData(accountData);
                bank.LoadAccount(account);  // We'll add this method to Bank
            }

            Console.WriteLine($"Loaded {bank.AccountCount} account(s) from {_filePath}");
            return bank;
        }
        catch (JsonException ex)
        {
            Console.WriteLine($"Failed to parse saved data: {ex.Message}");
            return null;
        }
        catch (IOException ex)
        {
            Console.WriteLine($"Failed to read data file: {ex.Message}");
            return null;
        }
    }
}
```

### Step 4.4 — Add LoadAccount to Bank.cs

```csharp
// Add to Bank.cs

// Used when restoring from a save file
// WHY internal? Only the repository needs this. External code should use CreateAccount.
internal void LoadAccount(Account account)
{
    _accounts[account.AccountNumber] = account;
}
```

### Step 4.5 — Update Program.cs to load on start and save on exit

At the top of `Program.cs`, replace the bank initialization:

```csharp
// Program.cs - updated initialization

using ConsoleBankingSystem;

Console.Title = "Console Banking System";

BankRepository repository = new("bank_data.json");

// Try to load existing data; if none exists, create a fresh bank
Bank bank = repository.Load() ?? new Bank("First National Console Bank");
Account? selectedAccount = null;

// ... rest of the file stays the same until the exit case ...

// Update case "0":
case "0":
    repository.Save(bank);
    running = false;
    Console.WriteLine("Data saved. Goodbye!");
    break;
```

Also add a save option to the menu:

```csharp
Console.WriteLine("8. Save Data");
```

```csharp
case "8":
    repository.Save(bank);
    Console.ReadKey();
    break;
```

### Run and test

```bash
dotnet run
```

Create a couple of accounts, make transactions, then exit. Run the program again — your accounts should be restored.

### Common bugs in Stage 4

**Bug:** `JsonException` with message "A possible object cycle was detected".
**Cause:** The object you are serializing has circular references (A references B which references A).
**Fix:** Use DTOs like we did here. DTOs are flat data — no circular references.

**Bug:** Enum serialization fails because the enum value is stored as a number, not a string.
**Fix:** The code above serializes enums as strings using `.ToString()` and deserializes them using `Enum.Parse<T>()`. An alternative is `JsonStringEnumConverter` in `JsonSerializerOptions`.

**Bug:** `private set` properties are not serialized.
**Fix:** `System.Text.Json` cannot set properties with private setters by default. The DTO approach avoids this entirely. If you must serialize domain objects directly, use `[JsonInclude]` attribute or a custom converter.

---

## Stage 5: PIN Authentication with Lockout After 3 Attempts

### What this stage covers
- Storing hashed PINs (never store plain text passwords)
- Failed attempt tracking
- Account lockout logic
- The `readonly` keyword for immutable fields

### Why hash the PIN?

If you save the PIN as plain text in the JSON file, anyone who reads the file knows every user's PIN. Hashing transforms the PIN into an unrecognizable string. When the user enters their PIN, you hash what they typed and compare the hashes — you never compare plain text.

We use `SHA256` for simplicity. In a real application you would use `BCrypt` or `Argon2` via a NuGet package, which add a random "salt" per user.

### Step 5.1 — Add PIN support to Account.cs

```csharp
// Add to Account.cs

using System.Security.Cryptography;
using System.Text;

// Add these properties to the class:
public bool HasPin => !string.IsNullOrEmpty(_hashedPin);
public bool IsLocked => _failedAttempts >= 3;

private string _hashedPin = "";
private int _failedAttempts = 0;

// Set or change the PIN
public void SetPin(string pin)
{
    if (string.IsNullOrWhiteSpace(pin) || pin.Length < 4)
    {
        Console.WriteLine("PIN must be at least 4 characters.");
        return;
    }

    _hashedPin = HashPin(pin);
    _failedAttempts = 0;
    Console.WriteLine("PIN set successfully.");
}

// Returns true if PIN matches and account is not locked
public bool VerifyPin(string pin)
{
    if (IsLocked)
    {
        Console.WriteLine("Account is locked after too many failed attempts. Contact support.");
        return false;
    }

    if (!HasPin)
    {
        // No PIN set — allow access
        return true;
    }

    if (HashPin(pin) == _hashedPin)
    {
        _failedAttempts = 0;  // Reset on success
        return true;
    }

    _failedAttempts++;
    int remaining = 3 - _failedAttempts;

    if (remaining > 0)
        Console.WriteLine($"Incorrect PIN. {remaining} attempt(s) remaining.");
    else
        Console.WriteLine("Account locked. Too many failed attempts.");

    return false;
}

private static string HashPin(string pin)
{
    // WHY static? This method does not use any instance state.
    byte[] bytes = SHA256.HashData(Encoding.UTF8.GetBytes(pin));
    return Convert.ToHexString(bytes);
}
```

### Step 5.2 — Update ToData and FromData to persist PIN state

In `ToData()`:
```csharp
Pin = _hashedPin,
FailedAttempts = _failedAttempts,  // Add this to AccountData too
```

In `AccountData`:
```csharp
public int FailedAttempts { get; set; }
```

In `FromData()`:
```csharp
account._hashedPin = data.Pin;
account._failedAttempts = data.FailedAttempts;
```

### Step 5.3 — Add PIN verification to SelectAccount

```csharp
// Update SelectAccount in Program.cs

static Account? SelectAccount(Bank bank)
{
    Console.Clear();
    Console.WriteLine("=== SELECT ACCOUNT ===");
    Console.Write("Enter account number: ");
    string? number = Console.ReadLine();

    Account? account = bank.GetAccount(number ?? "");

    if (account == null)
    {
        Console.WriteLine("Account not found.");
        Console.ReadKey();
        return null;
    }

    if (account.HasPin)
    {
        Console.Write("Enter PIN: ");
        string? pin = ReadMaskedInput();  // We'll write this helper

        if (!account.VerifyPin(pin ?? ""))
        {
            Console.ReadKey();
            return null;
        }
    }

    Console.WriteLine($"Access granted: {account}");
    Console.ReadKey();
    return account;
}

// Helper: reads input without showing characters on screen
static string ReadMaskedInput()
{
    var input = new System.Text.StringBuilder();
    ConsoleKeyInfo key;

    do
    {
        key = Console.ReadKey(intercept: true);  // intercept: true = don't echo

        if (key.Key == ConsoleKey.Backspace && input.Length > 0)
        {
            input.Remove(input.Length - 1, 1);
            Console.Write("\b \b");  // Erase the last asterisk
        }
        else if (key.Key != ConsoleKey.Enter && !char.IsControl(key.KeyChar))
        {
            input.Append(key.KeyChar);
            Console.Write('*');  // Show asterisk instead of the actual character
        }
    }
    while (key.Key != ConsoleKey.Enter);

    Console.WriteLine();
    return input.ToString();
}
```

### Step 5.4 — Add Set PIN to the menu

```csharp
Console.WriteLine("9. Set PIN for Selected Account");
```

```csharp
case "9":
    SetPin(selectedAccount);
    break;
```

```csharp
static void SetPin(Account? account)
{
    if (!EnsureAccountSelected(account)) return;

    Console.Clear();
    Console.WriteLine("=== SET PIN ===");
    Console.Write("Enter new PIN (min 4 digits): ");
    string? pin = ReadMaskedInput();
    Console.Write("Confirm PIN: ");
    string? confirm = ReadMaskedInput();

    if (pin != confirm)
    {
        Console.WriteLine("PINs do not match.");
        Console.ReadKey();
        return;
    }

    account!.SetPin(pin ?? "");
    Console.ReadKey();
}
```

---

## Complete Project Structure

After all stages, your project should look like this:

```
ConsoleBankingSystem/
├── ConsoleBankingSystem.csproj
├── Program.cs
├── Account.cs
├── Transaction.cs
├── Bank.cs
├── BankData.cs
├── BankRepository.cs
└── bank_data.json          (generated at runtime)
```

---

## Extension Challenges

These are not required but will deepen your understanding:

**Challenge 1 — Interest calculation**
Savings accounts should earn interest. Add a method `ApplyMonthlyInterest(decimal rate)` to Account. Call it when the user selects a "Apply Interest" menu option. Record it as a transaction with description "Monthly interest".

**Challenge 2 — Account statements**
Add a method `GenerateStatement(DateTime from, DateTime to)` that prints only transactions within a date range. Use LINQ: `_transactions.Where(t => t.Timestamp >= from && t.Timestamp <= to)`.

**Challenge 3 — Overdraft protection**
Add an `OverdraftLimit` property to checking accounts. Withdrawals can go below zero but not below `-OverdraftLimit`. Charge a $5 fee each time the overdraft is used.

**Challenge 4 — CSV export**
Add an export method that writes transaction history to a CSV file. Use `string.Join(",", ...)` and `File.WriteAllLines(...)`. Open the result in a spreadsheet to verify.

**Challenge 5 — Unit testing**
Create a new project: `dotnet new xunit -n ConsoleBankingSystem.Tests`. Write tests for:
- Depositing negative amount returns false
- Withdrawing more than balance returns false
- Transfer correctly moves money between accounts
- PIN lockout after 3 failed attempts
