# Project 03: BookStore REST API

**Curriculum position:** After completing modules 07-09 (ecosystem, ASP.NET Core, database)
**Time estimate:** 20-30 hours
**Difficulty:** Intermediate to Advanced
**Prerequisite:** Complete Projects 01-02

---

## What You Are Building

A production-quality REST API for a bookstore. This is the kind of project you would actually deploy to a server. It handles authentication, real data persistence, input validation, error handling, structured logging, and has a test suite.

---

## Why Every Technology Choice Was Made

| Technology | Why |
|---|---|
| ASP.NET Core Minimal APIs | Less boilerplate than controllers, same performance |
| EF Core + SQLite | No database server to install; SQLite is file-based |
| Repository + Unit of Work | Decouples business logic from EF Core |
| JWT authentication | Industry standard for stateless API authentication |
| FluentValidation | Declarative validation rules, cleaner than data annotations |
| AutoMapper | Prevents domain models from leaking into API responses |
| Serilog | Structured logging — logs as data, not just text |
| xUnit + Moq | Industry standard test framework for .NET |
| WebApplicationFactory | Integration tests that use your actual app configuration |

---

## Solution Structure

```
BookstoreApi/
├── BookstoreApi.sln
├── src/
│   ├── BookstoreApi.Domain/           (entities, value objects, domain events)
│   ├── BookstoreApi.Application/      (use cases, interfaces, DTOs, validators)
│   ├── BookstoreApi.Infrastructure/   (EF Core, JWT, external services)
│   └── BookstoreApi.API/              (minimal API endpoints, middleware, DI)
└── tests/
    ├── BookstoreApi.UnitTests/
    └── BookstoreApi.IntegrationTests/
```

---

## Phase 1: Solution Setup

### Step 1.1 — Create the solution

```bash
# Create root folder
mkdir BookstoreApi
cd BookstoreApi

# Create the solution file
dotnet new sln -n BookstoreApi

# Create source projects
dotnet new classlib -n BookstoreApi.Domain -o src/BookstoreApi.Domain
dotnet new classlib -n BookstoreApi.Application -o src/BookstoreApi.Application
dotnet new classlib -n BookstoreApi.Infrastructure -o src/BookstoreApi.Infrastructure
dotnet new webapi -n BookstoreApi.API -o src/BookstoreApi.API

# Create test projects
dotnet new xunit -n BookstoreApi.UnitTests -o tests/BookstoreApi.UnitTests
dotnet new xunit -n BookstoreApi.IntegrationTests -o tests/BookstoreApi.IntegrationTests

# Add all projects to the solution
dotnet sln add src/BookstoreApi.Domain/BookstoreApi.Domain.csproj
dotnet sln add src/BookstoreApi.Application/BookstoreApi.Application.csproj
dotnet sln add src/BookstoreApi.Infrastructure/BookstoreApi.Infrastructure.csproj
dotnet sln add src/BookstoreApi.API/BookstoreApi.API.csproj
dotnet sln add tests/BookstoreApi.UnitTests/BookstoreApi.UnitTests.csproj
dotnet sln add tests/BookstoreApi.IntegrationTests/BookstoreApi.IntegrationTests.csproj
```

### Step 1.2 — Set up project references

```bash
# Application depends on Domain
dotnet add src/BookstoreApi.Application/BookstoreApi.Application.csproj reference \
    src/BookstoreApi.Domain/BookstoreApi.Domain.csproj

# Infrastructure depends on Application (for interfaces) and Domain
dotnet add src/BookstoreApi.Infrastructure/BookstoreApi.Infrastructure.csproj reference \
    src/BookstoreApi.Application/BookstoreApi.Application.csproj

dotnet add src/BookstoreApi.Infrastructure/BookstoreApi.Infrastructure.csproj reference \
    src/BookstoreApi.Domain/BookstoreApi.Domain.csproj

# API depends on Application (for use cases) and Infrastructure (to register implementations)
dotnet add src/BookstoreApi.API/BookstoreApi.API.csproj reference \
    src/BookstoreApi.Application/BookstoreApi.Application.csproj

dotnet add src/BookstoreApi.API/BookstoreApi.API.csproj reference \
    src/BookstoreApi.Infrastructure/BookstoreApi.Infrastructure.csproj

# Test projects
dotnet add tests/BookstoreApi.UnitTests/BookstoreApi.UnitTests.csproj reference \
    src/BookstoreApi.Application/BookstoreApi.Application.csproj

dotnet add tests/BookstoreApi.IntegrationTests/BookstoreApi.IntegrationTests.csproj reference \
    src/BookstoreApi.API/BookstoreApi.API.csproj
```

### Step 1.3 — Install NuGet packages

```bash
# Infrastructure project
cd src/BookstoreApi.Infrastructure
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add package System.IdentityModel.Tokens.Jwt
cd ../..

# Application project
cd src/BookstoreApi.Application
dotnet add package AutoMapper
dotnet add package FluentValidation
cd ../..

# API project
cd src/BookstoreApi.API
dotnet add package Serilog.AspNetCore
dotnet add package Serilog.Sinks.Console
dotnet add package Serilog.Sinks.File
dotnet add package AutoMapper.Extensions.Microsoft.DependencyInjection
dotnet add package FluentValidation.AspNetCore
dotnet add package Microsoft.AspNetCore.OpenApi
dotnet add package Swashbuckle.AspNetCore
cd ../..

# Unit test project
cd tests/BookstoreApi.UnitTests
dotnet add package Moq
dotnet add package FluentAssertions
cd ../..

# Integration test project
cd tests/BookstoreApi.IntegrationTests
dotnet add package Microsoft.AspNetCore.Mvc.Testing
dotnet add package FluentAssertions
cd ../..
```

**Delete the auto-generated Class1.cs files** from Domain, Application, and Infrastructure:

```bash
rm src/BookstoreApi.Domain/Class1.cs
rm src/BookstoreApi.Application/Class1.cs
rm src/BookstoreApi.Infrastructure/Class1.cs
```

---

## Phase 2: Domain Layer

The Domain layer is pure C#. No frameworks. No NuGet packages (other than those needed for domain events, which we will not add here). This layer compiles and runs without any web infrastructure.

### Step 2.1 — Domain entities

```csharp
// src/BookstoreApi.Domain/Entities/Author.cs

namespace BookstoreApi.Domain.Entities;

public class Author
{
    public int Id { get; set; }
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public string Biography { get; set; } = string.Empty;
    public DateTime? BirthDate { get; set; }

    // Navigation property — EF Core uses this to know about the relationship
    public ICollection<Book> Books { get; set; } = new List<Book>();

    public string FullName => $"{FirstName} {LastName}";
}
```

```csharp
// src/BookstoreApi.Domain/Entities/Category.cs

namespace BookstoreApi.Domain.Entities;

public class Category
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;

    public ICollection<Book> Books { get; set; } = new List<Book>();
}
```

```csharp
// src/BookstoreApi.Domain/Entities/Book.cs

namespace BookstoreApi.Domain.Entities;

public class Book
{
    public int Id { get; set; }
    public string ISBN { get; set; } = string.Empty;
    public string Title { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int StockQuantity { get; set; }
    public int PublicationYear { get; set; }
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime UpdatedAt { get; set; } = DateTime.UtcNow;

    // Foreign keys
    public int AuthorId { get; set; }
    public int CategoryId { get; set; }

    // Navigation properties
    public Author Author { get; set; } = null!;
    public Category Category { get; set; } = null!;
    public ICollection<OrderItem> OrderItems { get; set; } = new List<OrderItem>();
}
```

```csharp
// src/BookstoreApi.Domain/Entities/User.cs

namespace BookstoreApi.Domain.Entities;

public enum UserRole { Customer, Admin }

public class User
{
    public int Id { get; set; }
    public string Email { get; set; } = string.Empty;
    public string PasswordHash { get; set; } = string.Empty;
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public UserRole Role { get; set; } = UserRole.Customer;
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public string? RefreshToken { get; set; }
    public DateTime? RefreshTokenExpiry { get; set; }

    public ICollection<Order> Orders { get; set; } = new List<Order>();

    public string FullName => $"{FirstName} {LastName}";
}
```

```csharp
// src/BookstoreApi.Domain/Entities/Order.cs

namespace BookstoreApi.Domain.Entities;

public enum OrderStatus
{
    Pending,
    Confirmed,
    Shipped,
    Delivered,
    Cancelled
}

public class Order
{
    public int Id { get; set; }
    public int UserId { get; set; }
    public DateTime OrderDate { get; set; } = DateTime.UtcNow;
    public OrderStatus Status { get; set; } = OrderStatus.Pending;
    public decimal TotalAmount { get; set; }
    public string ShippingAddress { get; set; } = string.Empty;
    public DateTime UpdatedAt { get; set; } = DateTime.UtcNow;

    public User User { get; set; } = null!;
    public ICollection<OrderItem> Items { get; set; } = new List<OrderItem>();
}
```

```csharp
// src/BookstoreApi.Domain/Entities/OrderItem.cs

namespace BookstoreApi.Domain.Entities;

public class OrderItem
{
    public int Id { get; set; }
    public int OrderId { get; set; }
    public int BookId { get; set; }
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }  // Price at time of purchase — important!

    // WHY store UnitPrice? Book prices can change. The order should always
    // reflect what the customer actually paid, not the current price.

    public Order Order { get; set; } = null!;
    public Book Book { get; set; } = null!;

    public decimal LineTotal => UnitPrice * Quantity;
}
```

### Step 2.2 — Domain exceptions

```csharp
// src/BookstoreApi.Domain/Exceptions/DomainException.cs

namespace BookstoreApi.Domain.Exceptions;

public class DomainException : Exception
{
    public DomainException(string message) : base(message) { }
}

public class NotFoundException : DomainException
{
    public NotFoundException(string entityName, object id)
        : base($"{entityName} with id '{id}' was not found.") { }
}

public class ValidationException : DomainException
{
    public IReadOnlyDictionary<string, string[]> Errors { get; }

    public ValidationException(IDictionary<string, string[]> errors)
        : base("One or more validation errors occurred.")
    {
        Errors = errors.AsReadOnly();
    }
}

public class UnauthorizedException : DomainException
{
    public UnauthorizedException() : base("You are not authorized to perform this action.") { }
    public UnauthorizedException(string message) : base(message) { }
}
```

---

## Phase 3: Application Layer

The Application layer defines what the system can do. It contains interfaces that the Infrastructure layer implements. It also contains DTOs (Data Transfer Objects) and validators.

### Step 3.1 — Repository interfaces

```csharp
// src/BookstoreApi.Application/Interfaces/IBookRepository.cs

using BookstoreApi.Domain.Entities;

namespace BookstoreApi.Application.Interfaces;

public interface IBookRepository
{
    Task<Book?> GetByIdAsync(int id);
    Task<Book?> GetByISBNAsync(string isbn);
    Task<(IEnumerable<Book> Items, int TotalCount)> GetPagedAsync(
        int page, int pageSize, string? search = null,
        int? categoryId = null, int? authorId = null,
        decimal? minPrice = null, decimal? maxPrice = null);
    Task AddAsync(Book book);
    Task UpdateAsync(Book book);
    Task DeleteAsync(int id);
    Task<bool> ExistsAsync(int id);
}
```

```csharp
// src/BookstoreApi.Application/Interfaces/IAuthorRepository.cs

using BookstoreApi.Domain.Entities;

namespace BookstoreApi.Application.Interfaces;

public interface IAuthorRepository
{
    Task<Author?> GetByIdAsync(int id);
    Task<IEnumerable<Author>> GetAllAsync();
    Task AddAsync(Author author);
    Task UpdateAsync(Author author);
    Task DeleteAsync(int id);
    Task<bool> ExistsAsync(int id);
}
```

```csharp
// src/BookstoreApi.Application/Interfaces/IOrderRepository.cs

using BookstoreApi.Domain.Entities;

namespace BookstoreApi.Application.Interfaces;

public interface IOrderRepository
{
    Task<Order?> GetByIdAsync(int id);
    Task<IEnumerable<Order>> GetByUserIdAsync(int userId);
    Task<IEnumerable<Order>> GetAllAsync();
    Task AddAsync(Order order);
    Task UpdateAsync(Order order);
}
```

```csharp
// src/BookstoreApi.Application/Interfaces/IUserRepository.cs

using BookstoreApi.Domain.Entities;

namespace BookstoreApi.Application.Interfaces;

public interface IUserRepository
{
    Task<User?> GetByIdAsync(int id);
    Task<User?> GetByEmailAsync(string email);
    Task AddAsync(User user);
    Task UpdateAsync(User user);
}
```

```csharp
// src/BookstoreApi.Application/Interfaces/IUnitOfWork.cs

namespace BookstoreApi.Application.Interfaces;

public interface IUnitOfWork : IDisposable
{
    IBookRepository Books { get; }
    IAuthorRepository Authors { get; }
    IOrderRepository Orders { get; }
    IUserRepository Users { get; }
    Task<int> SaveChangesAsync(CancellationToken cancellationToken = default);
}
```

```csharp
// src/BookstoreApi.Application/Interfaces/ITokenService.cs

using BookstoreApi.Domain.Entities;

namespace BookstoreApi.Application.Interfaces;

public interface ITokenService
{
    string GenerateAccessToken(User user);
    string GenerateRefreshToken();
    int? GetUserIdFromExpiredToken(string token);
}
```

### Step 3.2 — DTOs

```csharp
// src/BookstoreApi.Application/DTOs/BookDtos.cs

namespace BookstoreApi.Application.DTOs;

public record BookDto(
    int Id,
    string ISBN,
    string Title,
    string Description,
    decimal Price,
    int StockQuantity,
    int PublicationYear,
    string AuthorName,
    string CategoryName
);

public record CreateBookRequest(
    string ISBN,
    string Title,
    string Description,
    decimal Price,
    int StockQuantity,
    int PublicationYear,
    int AuthorId,
    int CategoryId
);

public record UpdateBookRequest(
    string? Title,
    string? Description,
    decimal? Price,
    int? StockQuantity
);

public record PagedResult<T>(
    IEnumerable<T> Items,
    int Page,
    int PageSize,
    int TotalCount
)
{
    public int TotalPages => (int)Math.Ceiling((double)TotalCount / PageSize);
    public bool HasNextPage => Page < TotalPages;
    public bool HasPreviousPage => Page > 1;
}
```

```csharp
// src/BookstoreApi.Application/DTOs/AuthDtos.cs

namespace BookstoreApi.Application.DTOs;

public record RegisterRequest(
    string Email,
    string Password,
    string FirstName,
    string LastName
);

public record LoginRequest(
    string Email,
    string Password
);

public record AuthResponse(
    string AccessToken,
    string RefreshToken,
    DateTime ExpiresAt,
    string Email,
    string FullName,
    string Role
);

public record RefreshTokenRequest(
    string AccessToken,
    string RefreshToken
);
```

```csharp
// src/BookstoreApi.Application/DTOs/OrderDtos.cs

namespace BookstoreApi.Application.DTOs;

public record PlaceOrderRequest(
    string ShippingAddress,
    List<OrderItemRequest> Items
);

public record OrderItemRequest(
    int BookId,
    int Quantity
);

public record OrderDto(
    int Id,
    DateTime OrderDate,
    string Status,
    decimal TotalAmount,
    string ShippingAddress,
    List<OrderItemDto> Items
);

public record OrderItemDto(
    int BookId,
    string BookTitle,
    int Quantity,
    decimal UnitPrice,
    decimal LineTotal
);
```

### Step 3.3 — FluentValidation validators

```csharp
// src/BookstoreApi.Application/Validators/BookValidators.cs

using BookstoreApi.Application.DTOs;
using FluentValidation;

namespace BookstoreApi.Application.Validators;

public class CreateBookRequestValidator : AbstractValidator<CreateBookRequest>
{
    public CreateBookRequestValidator()
    {
        RuleFor(x => x.ISBN)
            .NotEmpty().WithMessage("ISBN is required.")
            .Length(10, 17).WithMessage("ISBN must be between 10 and 17 characters.");

        RuleFor(x => x.Title)
            .NotEmpty().WithMessage("Title is required.")
            .MaximumLength(500).WithMessage("Title cannot exceed 500 characters.");

        RuleFor(x => x.Price)
            .GreaterThan(0).WithMessage("Price must be greater than zero.")
            .LessThan(10000).WithMessage("Price cannot exceed $10,000.");

        RuleFor(x => x.StockQuantity)
            .GreaterThanOrEqualTo(0).WithMessage("Stock quantity cannot be negative.");

        RuleFor(x => x.PublicationYear)
            .InclusiveBetween(1000, DateTime.Now.Year)
            .WithMessage($"Publication year must be between 1000 and {DateTime.Now.Year}.");

        RuleFor(x => x.AuthorId)
            .GreaterThan(0).WithMessage("Valid author ID is required.");

        RuleFor(x => x.CategoryId)
            .GreaterThan(0).WithMessage("Valid category ID is required.");
    }
}

public class UpdateBookRequestValidator : AbstractValidator<UpdateBookRequest>
{
    public UpdateBookRequestValidator()
    {
        When(x => x.Title != null, () =>
            RuleFor(x => x.Title!).MaximumLength(500));

        When(x => x.Price.HasValue, () =>
            RuleFor(x => x.Price!.Value).GreaterThan(0).LessThan(10000));

        When(x => x.StockQuantity.HasValue, () =>
            RuleFor(x => x.StockQuantity!.Value).GreaterThanOrEqualTo(0));
    }
}
```

```csharp
// src/BookstoreApi.Application/Validators/AuthValidators.cs

using BookstoreApi.Application.DTOs;
using FluentValidation;

namespace BookstoreApi.Application.Validators;

public class RegisterRequestValidator : AbstractValidator<RegisterRequest>
{
    public RegisterRequestValidator()
    {
        RuleFor(x => x.Email)
            .NotEmpty()
            .EmailAddress().WithMessage("A valid email address is required.");

        RuleFor(x => x.Password)
            .NotEmpty()
            .MinimumLength(8).WithMessage("Password must be at least 8 characters.")
            .Matches("[A-Z]").WithMessage("Password must contain at least one uppercase letter.")
            .Matches("[0-9]").WithMessage("Password must contain at least one number.");

        RuleFor(x => x.FirstName).NotEmpty().MaximumLength(100);
        RuleFor(x => x.LastName).NotEmpty().MaximumLength(100);
    }
}
```

### Step 3.4 — AutoMapper profile

```csharp
// src/BookstoreApi.Application/Mappings/MappingProfile.cs

using AutoMapper;
using BookstoreApi.Application.DTOs;
using BookstoreApi.Domain.Entities;

namespace BookstoreApi.Application.Mappings;

public class MappingProfile : Profile
{
    public MappingProfile()
    {
        // Book mappings
        CreateMap<Book, BookDto>()
            .ForMember(dest => dest.AuthorName, opt => opt.MapFrom(src => src.Author.FullName))
            .ForMember(dest => dest.CategoryName, opt => opt.MapFrom(src => src.Category.Name));

        // Order mappings
        CreateMap<Order, OrderDto>()
            .ForMember(dest => dest.Status, opt => opt.MapFrom(src => src.Status.ToString()))
            .ForMember(dest => dest.Items, opt => opt.MapFrom(src => src.Items));

        CreateMap<OrderItem, OrderItemDto>()
            .ForMember(dest => dest.BookTitle, opt => opt.MapFrom(src => src.Book.Title))
            .ForMember(dest => dest.LineTotal, opt => opt.MapFrom(src => src.LineTotal));
    }
}
```

### Step 3.5 — Service classes

```csharp
// src/BookstoreApi.Application/Services/BookService.cs

using AutoMapper;
using BookstoreApi.Application.DTOs;
using BookstoreApi.Application.Interfaces;
using BookstoreApi.Domain.Entities;
using BookstoreApi.Domain.Exceptions;

namespace BookstoreApi.Application.Services;

public class BookService
{
    private readonly IUnitOfWork _uow;
    private readonly IMapper _mapper;

    public BookService(IUnitOfWork uow, IMapper mapper)
    {
        _uow = uow;
        _mapper = mapper;
    }

    public async Task<BookDto> GetByIdAsync(int id)
    {
        Book? book = await _uow.Books.GetByIdAsync(id);
        if (book == null) throw new NotFoundException(nameof(Book), id);
        return _mapper.Map<BookDto>(book);
    }

    public async Task<PagedResult<BookDto>> GetPagedAsync(
        int page, int pageSize,
        string? search = null, int? categoryId = null,
        int? authorId = null, decimal? minPrice = null, decimal? maxPrice = null)
    {
        var (items, totalCount) = await _uow.Books.GetPagedAsync(
            page, pageSize, search, categoryId, authorId, minPrice, maxPrice);

        return new PagedResult<BookDto>(
            _mapper.Map<IEnumerable<BookDto>>(items),
            page, pageSize, totalCount);
    }

    public async Task<BookDto> CreateAsync(CreateBookRequest request)
    {
        // Check for duplicate ISBN
        if (await _uow.Books.GetByISBNAsync(request.ISBN) != null)
            throw new DomainException($"Book with ISBN {request.ISBN} already exists.");

        if (!await _uow.Authors.ExistsAsync(request.AuthorId))
            throw new NotFoundException(nameof(Author), request.AuthorId);

        var book = new Book
        {
            ISBN = request.ISBN,
            Title = request.Title,
            Description = request.Description,
            Price = request.Price,
            StockQuantity = request.StockQuantity,
            PublicationYear = request.PublicationYear,
            AuthorId = request.AuthorId,
            CategoryId = request.CategoryId
        };

        await _uow.Books.AddAsync(book);
        await _uow.SaveChangesAsync();

        Book? saved = await _uow.Books.GetByIdAsync(book.Id);
        return _mapper.Map<BookDto>(saved!);
    }

    public async Task<BookDto> UpdateAsync(int id, UpdateBookRequest request)
    {
        Book? book = await _uow.Books.GetByIdAsync(id);
        if (book == null) throw new NotFoundException(nameof(Book), id);

        if (request.Title != null) book.Title = request.Title;
        if (request.Description != null) book.Description = request.Description;
        if (request.Price.HasValue) book.Price = request.Price.Value;
        if (request.StockQuantity.HasValue) book.StockQuantity = request.StockQuantity.Value;
        book.UpdatedAt = DateTime.UtcNow;

        await _uow.Books.UpdateAsync(book);
        await _uow.SaveChangesAsync();

        return _mapper.Map<BookDto>(book);
    }

    public async Task DeleteAsync(int id)
    {
        if (!await _uow.Books.ExistsAsync(id))
            throw new NotFoundException(nameof(Book), id);

        await _uow.Books.DeleteAsync(id);
        await _uow.SaveChangesAsync();
    }
}
```

```csharp
// src/BookstoreApi.Application/Services/AuthService.cs

using BookstoreApi.Application.DTOs;
using BookstoreApi.Application.Interfaces;
using BookstoreApi.Domain.Entities;
using BookstoreApi.Domain.Exceptions;
using Microsoft.AspNetCore.Identity;

namespace BookstoreApi.Application.Services;

public class AuthService
{
    private readonly IUnitOfWork _uow;
    private readonly ITokenService _tokenService;
    private readonly IPasswordHasher<User> _passwordHasher;

    public AuthService(IUnitOfWork uow, ITokenService tokenService, IPasswordHasher<User> passwordHasher)
    {
        _uow = uow;
        _tokenService = tokenService;
        _passwordHasher = passwordHasher;
    }

    public async Task<AuthResponse> RegisterAsync(RegisterRequest request)
    {
        if (await _uow.Users.GetByEmailAsync(request.Email) != null)
            throw new DomainException($"Email {request.Email} is already registered.");

        var user = new User
        {
            Email = request.Email.ToLower(),
            FirstName = request.FirstName,
            LastName = request.LastName,
            Role = UserRole.Customer
        };

        // WHY hash the password? Never store plain text passwords.
        // IPasswordHasher handles the salt internally.
        user.PasswordHash = _passwordHasher.HashPassword(user, request.Password);

        await _uow.Users.AddAsync(user);
        await _uow.SaveChangesAsync();

        return GenerateAuthResponse(user);
    }

    public async Task<AuthResponse> LoginAsync(LoginRequest request)
    {
        User? user = await _uow.Users.GetByEmailAsync(request.Email.ToLower());

        if (user == null)
            throw new UnauthorizedException("Invalid email or password.");

        // WHY not reveal which part is wrong? Telling attackers "wrong password"
        // confirms the email exists and makes brute-force easier.
        var verificationResult = _passwordHasher.VerifyHashedPassword(
            user, user.PasswordHash, request.Password);

        if (verificationResult == PasswordVerificationResult.Failed)
            throw new UnauthorizedException("Invalid email or password.");

        return GenerateAuthResponse(user);
    }

    public async Task<AuthResponse> RefreshAsync(RefreshTokenRequest request)
    {
        int? userId = _tokenService.GetUserIdFromExpiredToken(request.AccessToken);
        if (userId == null) throw new UnauthorizedException("Invalid access token.");

        User? user = await _uow.Users.GetByIdAsync(userId.Value);

        if (user == null ||
            user.RefreshToken != request.RefreshToken ||
            user.RefreshTokenExpiry < DateTime.UtcNow)
        {
            throw new UnauthorizedException("Invalid or expired refresh token.");
        }

        return GenerateAuthResponse(user);
    }

    private AuthResponse GenerateAuthResponse(User user)
    {
        string accessToken = _tokenService.GenerateAccessToken(user);
        string refreshToken = _tokenService.GenerateRefreshToken();

        // Save refresh token — fire and forget here (no await) is acceptable
        // because this is not a critical failure path
        user.RefreshToken = refreshToken;
        user.RefreshTokenExpiry = DateTime.UtcNow.AddDays(7);

        return new AuthResponse(
            accessToken,
            refreshToken,
            DateTime.UtcNow.AddHours(1),
            user.Email,
            user.FullName,
            user.Role.ToString()
        );
    }
}
```

```csharp
// src/BookstoreApi.Application/Services/OrderService.cs

using AutoMapper;
using BookstoreApi.Application.DTOs;
using BookstoreApi.Application.Interfaces;
using BookstoreApi.Domain.Entities;
using BookstoreApi.Domain.Exceptions;

namespace BookstoreApi.Application.Services;

public class OrderService
{
    private readonly IUnitOfWork _uow;
    private readonly IMapper _mapper;

    public OrderService(IUnitOfWork uow, IMapper mapper)
    {
        _uow = uow;
        _mapper = mapper;
    }

    public async Task<OrderDto> PlaceOrderAsync(int userId, PlaceOrderRequest request)
    {
        if (!request.Items.Any())
            throw new DomainException("Order must contain at least one item.");

        var order = new Order
        {
            UserId = userId,
            ShippingAddress = request.ShippingAddress,
            Status = OrderStatus.Pending
        };

        decimal total = 0;

        foreach (var item in request.Items)
        {
            Book? book = await _uow.Books.GetByIdAsync(item.BookId);
            if (book == null) throw new NotFoundException(nameof(Book), item.BookId);

            if (book.StockQuantity < item.Quantity)
                throw new DomainException(
                    $"Insufficient stock for '{book.Title}'. Available: {book.StockQuantity}");

            // Capture the price at time of purchase
            order.Items.Add(new OrderItem
            {
                BookId = book.Id,
                Quantity = item.Quantity,
                UnitPrice = book.Price
            });

            book.StockQuantity -= item.Quantity;
            await _uow.Books.UpdateAsync(book);

            total += book.Price * item.Quantity;
        }

        order.TotalAmount = total;

        await _uow.Orders.AddAsync(order);
        await _uow.SaveChangesAsync();

        Order? saved = await _uow.Orders.GetByIdAsync(order.Id);
        return _mapper.Map<OrderDto>(saved!);
    }

    public async Task<IEnumerable<OrderDto>> GetMyOrdersAsync(int userId)
    {
        var orders = await _uow.Orders.GetByUserIdAsync(userId);
        return _mapper.Map<IEnumerable<OrderDto>>(orders);
    }

    public async Task<OrderDto> GetOrderAsync(int orderId, int userId, bool isAdmin)
    {
        Order? order = await _uow.Orders.GetByIdAsync(orderId);
        if (order == null) throw new NotFoundException(nameof(Order), orderId);

        // Customers can only see their own orders
        if (!isAdmin && order.UserId != userId)
            throw new UnauthorizedException();

        return _mapper.Map<OrderDto>(order);
    }

    public async Task<OrderDto> UpdateStatusAsync(int orderId, OrderStatus newStatus)
    {
        Order? order = await _uow.Orders.GetByIdAsync(orderId);
        if (order == null) throw new NotFoundException(nameof(Order), orderId);

        order.Status = newStatus;
        order.UpdatedAt = DateTime.UtcNow;

        await _uow.Orders.UpdateAsync(order);
        await _uow.SaveChangesAsync();

        return _mapper.Map<OrderDto>(order);
    }
}
```

---

## Phase 4: Infrastructure Layer

### Step 4.1 — DbContext

```csharp
// src/BookstoreApi.Infrastructure/Data/BookstoreDbContext.cs

using BookstoreApi.Domain.Entities;
using Microsoft.EntityFrameworkCore;

namespace BookstoreApi.Infrastructure.Data;

public class BookstoreDbContext : DbContext
{
    public BookstoreDbContext(DbContextOptions<BookstoreDbContext> options) : base(options) { }

    public DbSet<Book> Books => Set<Book>();
    public DbSet<Author> Authors => Set<Author>();
    public DbSet<Category> Categories => Set<Category>();
    public DbSet<User> Users => Set<User>();
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<OrderItem> OrderItems => Set<OrderItem>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        // Book configuration
        modelBuilder.Entity<Book>(entity =>
        {
            entity.HasIndex(b => b.ISBN).IsUnique();
            entity.Property(b => b.Price).HasColumnType("decimal(18,2)");
            entity.Property(b => b.Title).HasMaxLength(500).IsRequired();
            entity.Property(b => b.ISBN).HasMaxLength(17).IsRequired();

            entity.HasOne(b => b.Author)
                  .WithMany(a => a.Books)
                  .HasForeignKey(b => b.AuthorId)
                  .OnDelete(DeleteBehavior.Restrict);  // Don't delete author if they have books

            entity.HasOne(b => b.Category)
                  .WithMany(c => c.Books)
                  .HasForeignKey(b => b.CategoryId)
                  .OnDelete(DeleteBehavior.Restrict);
        });

        // Order configuration
        modelBuilder.Entity<Order>(entity =>
        {
            entity.Property(o => o.TotalAmount).HasColumnType("decimal(18,2)");
            entity.HasOne(o => o.User)
                  .WithMany(u => u.Orders)
                  .HasForeignKey(o => o.UserId)
                  .OnDelete(DeleteBehavior.Cascade);
        });

        // OrderItem configuration
        modelBuilder.Entity<OrderItem>(entity =>
        {
            entity.Property(oi => oi.UnitPrice).HasColumnType("decimal(18,2)");
            entity.HasOne(oi => oi.Order)
                  .WithMany(o => o.Items)
                  .HasForeignKey(oi => oi.OrderId)
                  .OnDelete(DeleteBehavior.Cascade);
        });

        // User — unique email
        modelBuilder.Entity<User>(entity =>
        {
            entity.HasIndex(u => u.Email).IsUnique();
            entity.Property(u => u.Email).HasMaxLength(256).IsRequired();
        });

        // Seed data
        SeedData(modelBuilder);
    }

    private static void SeedData(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Category>().HasData(
            new Category { Id = 1, Name = "Fiction", Description = "Fictional works" },
            new Category { Id = 2, Name = "Non-Fiction", Description = "Factual works" },
            new Category { Id = 3, Name = "Technology", Description = "Technology and programming" },
            new Category { Id = 4, Name = "Science", Description = "Scientific works" }
        );

        modelBuilder.Entity<Author>().HasData(
            new Author { Id = 1, FirstName = "George", LastName = "Orwell", Biography = "English novelist" },
            new Author { Id = 2, FirstName = "J.K.", LastName = "Rowling", Biography = "British author" },
            new Author { Id = 3, FirstName = "Andrew", LastName = "Hunt", Biography = "Software engineer and author" }
        );

        modelBuilder.Entity<Book>().HasData(
            new Book
            {
                Id = 1, ISBN = "9780451524935", Title = "1984",
                Description = "Dystopian social science fiction", Price = 12.99m,
                StockQuantity = 50, PublicationYear = 1949, AuthorId = 1, CategoryId = 1
            },
            new Book
            {
                Id = 2, ISBN = "9780439708180", Title = "Harry Potter and the Sorcerer's Stone",
                Description = "The first book in the Harry Potter series", Price = 15.99m,
                StockQuantity = 100, PublicationYear = 1997, AuthorId = 2, CategoryId = 1
            }
        );
    }
}
```

### Step 4.2 — Repository implementations

```csharp
// src/BookstoreApi.Infrastructure/Repositories/BookRepository.cs

using BookstoreApi.Application.Interfaces;
using BookstoreApi.Domain.Entities;
using BookstoreApi.Infrastructure.Data;
using Microsoft.EntityFrameworkCore;

namespace BookstoreApi.Infrastructure.Repositories;

public class BookRepository : IBookRepository
{
    private readonly BookstoreDbContext _context;

    public BookRepository(BookstoreDbContext context)
    {
        _context = context;
    }

    public async Task<Book?> GetByIdAsync(int id)
        => await _context.Books
                         .Include(b => b.Author)
                         .Include(b => b.Category)
                         .FirstOrDefaultAsync(b => b.Id == id);

    public async Task<Book?> GetByISBNAsync(string isbn)
        => await _context.Books.FirstOrDefaultAsync(b => b.ISBN == isbn);

    public async Task<(IEnumerable<Book> Items, int TotalCount)> GetPagedAsync(
        int page, int pageSize, string? search = null,
        int? categoryId = null, int? authorId = null,
        decimal? minPrice = null, decimal? maxPrice = null)
    {
        // Start with the full queryable — nothing is executed yet
        IQueryable<Book> query = _context.Books
                                         .Include(b => b.Author)
                                         .Include(b => b.Category);

        // Apply filters — each adds a WHERE clause
        if (!string.IsNullOrWhiteSpace(search))
        {
            string s = search.ToLower();
            query = query.Where(b =>
                b.Title.ToLower().Contains(s) ||
                b.Author.FirstName.ToLower().Contains(s) ||
                b.Author.LastName.ToLower().Contains(s) ||
                b.ISBN.Contains(s));
        }

        if (categoryId.HasValue)
            query = query.Where(b => b.CategoryId == categoryId.Value);

        if (authorId.HasValue)
            query = query.Where(b => b.AuthorId == authorId.Value);

        if (minPrice.HasValue)
            query = query.Where(b => b.Price >= minPrice.Value);

        if (maxPrice.HasValue)
            query = query.Where(b => b.Price <= maxPrice.Value);

        // Count before pagination — for the TotalCount in PagedResult
        // WHY CountAsync separately? We need the total to calculate TotalPages.
        int totalCount = await query.CountAsync();

        // Apply pagination — SKIP n items, TAKE next pageSize items
        var items = await query
                         .OrderBy(b => b.Title)
                         .Skip((page - 1) * pageSize)
                         .Take(pageSize)
                         .ToListAsync();

        return (items, totalCount);
    }

    public async Task AddAsync(Book book) => await _context.Books.AddAsync(book);
    public Task UpdateAsync(Book book)
    {
        _context.Books.Update(book);
        return Task.CompletedTask;
    }
    public async Task DeleteAsync(int id)
    {
        Book? book = await _context.Books.FindAsync(id);
        if (book != null) _context.Books.Remove(book);
    }
    public async Task<bool> ExistsAsync(int id)
        => await _context.Books.AnyAsync(b => b.Id == id);
}
```

```csharp
// src/BookstoreApi.Infrastructure/Repositories/UserRepository.cs

using BookstoreApi.Application.Interfaces;
using BookstoreApi.Domain.Entities;
using BookstoreApi.Infrastructure.Data;
using Microsoft.EntityFrameworkCore;

namespace BookstoreApi.Infrastructure.Repositories;

public class UserRepository : IUserRepository
{
    private readonly BookstoreDbContext _context;
    public UserRepository(BookstoreDbContext context) => _context = context;

    public async Task<User?> GetByIdAsync(int id)
        => await _context.Users.FindAsync(id);

    public async Task<User?> GetByEmailAsync(string email)
        => await _context.Users.FirstOrDefaultAsync(u => u.Email == email.ToLower());

    public async Task AddAsync(User user) => await _context.Users.AddAsync(user);

    public Task UpdateAsync(User user)
    {
        _context.Users.Update(user);
        return Task.CompletedTask;
    }
}
```

### Step 4.3 — Unit of Work

```csharp
// src/BookstoreApi.Infrastructure/Data/UnitOfWork.cs

using BookstoreApi.Application.Interfaces;
using BookstoreApi.Infrastructure.Repositories;

namespace BookstoreApi.Infrastructure.Data;

public class UnitOfWork : IUnitOfWork
{
    private readonly BookstoreDbContext _context;

    // WHY Lazy initialization? We don't create repositories until they're needed.
    private IBookRepository? _books;
    private IAuthorRepository? _authors;
    private IOrderRepository? _orders;
    private IUserRepository? _users;

    public UnitOfWork(BookstoreDbContext context)
    {
        _context = context;
    }

    public IBookRepository Books => _books ??= new BookRepository(_context);
    public IAuthorRepository Authors => _authors ??= new AuthorRepository(_context);
    public IOrderRepository Orders => _orders ??= new OrderRepository(_context);
    public IUserRepository Users => _users ??= new UserRepository(_context);

    public async Task<int> SaveChangesAsync(CancellationToken cancellationToken = default)
        => await _context.SaveChangesAsync(cancellationToken);

    public void Dispose() => _context.Dispose();
}
```

### Step 4.4 — JWT Token Service

```csharp
// src/BookstoreApi.Infrastructure/Services/JwtTokenService.cs

using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;
using System.Security.Cryptography;
using System.Text;
using BookstoreApi.Application.Interfaces;
using BookstoreApi.Domain.Entities;
using Microsoft.Extensions.Configuration;
using Microsoft.IdentityModel.Tokens;

namespace BookstoreApi.Infrastructure.Services;

public class JwtTokenService : ITokenService
{
    private readonly IConfiguration _config;

    public JwtTokenService(IConfiguration config)
    {
        _config = config;
    }

    public string GenerateAccessToken(User user)
    {
        string secret = _config["Jwt:Secret"] ?? throw new InvalidOperationException("JWT secret not configured.");
        SymmetricSecurityKey key = new(Encoding.UTF8.GetBytes(secret));
        SigningCredentials creds = new(key, SecurityAlgorithms.HmacSha256);

        // Claims are the payload of the JWT — key/value pairs embedded in the token
        var claims = new[]
        {
            new Claim(ClaimTypes.NameIdentifier, user.Id.ToString()),
            new Claim(ClaimTypes.Email, user.Email),
            new Claim(ClaimTypes.Role, user.Role.ToString()),
            new Claim(ClaimTypes.Name, user.FullName)
        };

        var token = new JwtSecurityToken(
            issuer: _config["Jwt:Issuer"],
            audience: _config["Jwt:Audience"],
            claims: claims,
            expires: DateTime.UtcNow.AddHours(1),
            signingCredentials: creds
        );

        return new JwtSecurityTokenHandler().WriteToken(token);
    }

    public string GenerateRefreshToken()
    {
        // WHY random bytes? Refresh tokens don't need to carry data.
        // They just need to be random and unguessable.
        byte[] bytes = RandomNumberGenerator.GetBytes(64);
        return Convert.ToBase64String(bytes);
    }

    public int? GetUserIdFromExpiredToken(string token)
    {
        try
        {
            string secret = _config["Jwt:Secret"]!;
            var tokenValidationParameters = new TokenValidationParameters
            {
                ValidateIssuerSigningKey = true,
                IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(secret)),
                ValidateIssuer = false,
                ValidateAudience = false,
                ValidateLifetime = false  // We explicitly allow expired tokens here
            };

            var principal = new JwtSecurityTokenHandler()
                .ValidateToken(token, tokenValidationParameters, out _);

            string? userIdStr = principal.FindFirst(ClaimTypes.NameIdentifier)?.Value;
            return int.TryParse(userIdStr, out int id) ? id : null;
        }
        catch
        {
            return null;
        }
    }
}
```

---

## Phase 5: API Layer

### Step 5.1 — appsettings.json

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=bookstore.db"
  },
  "Jwt": {
    "Secret": "CHANGE-THIS-SECRET-AT-LEAST-32-CHARACTERS-LONG",
    "Issuer": "BookstoreApi",
    "Audience": "BookstoreApiClients"
  },
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft.AspNetCore": "Warning",
        "Microsoft.EntityFrameworkCore": "Warning"
      }
    }
  },
  "RateLimit": {
    "PermitLimit": 100,
    "WindowSeconds": 60
  }
}
```

### Step 5.2 — Program.cs

```csharp
// src/BookstoreApi.API/Program.cs

using System.Text;
using System.Threading.RateLimiting;
using BookstoreApi.Application.Interfaces;
using BookstoreApi.Application.Mappings;
using BookstoreApi.Application.Services;
using BookstoreApi.Application.Validators;
using BookstoreApi.Domain.Entities;
using BookstoreApi.Infrastructure.Data;
using BookstoreApi.Infrastructure.Services;
using FluentValidation;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.AspNetCore.Identity;
using Microsoft.EntityFrameworkCore;
using Microsoft.IdentityModel.Tokens;
using Microsoft.OpenApi.Models;
using Serilog;

// Bootstrap Serilog before anything else — so startup errors are logged
Log.Logger = new LoggerConfiguration()
    .WriteTo.Console()
    .WriteTo.File("logs/bookstore-.log", rollingInterval: RollingInterval.Day)
    .CreateBootstrapLogger();

try
{
    WebApplicationBuilder builder = WebApplication.CreateBuilder(args);

    // Replace default logging with Serilog
    builder.Host.UseSerilog((context, services, config) =>
        config.ReadFrom.Configuration(context.Configuration)
              .ReadFrom.Services(services)
              .WriteTo.Console()
              .WriteTo.File("logs/bookstore-.log", rollingInterval: RollingInterval.Day));

    // ===== Services =====

    // Database
    builder.Services.AddDbContext<BookstoreDbContext>(options =>
        options.UseSqlite(builder.Configuration.GetConnectionString("DefaultConnection")));

    // Unit of Work + Repositories
    builder.Services.AddScoped<IUnitOfWork, UnitOfWork>();

    // Token Service
    builder.Services.AddScoped<ITokenService, JwtTokenService>();

    // Password Hasher
    builder.Services.AddScoped<IPasswordHasher<User>, PasswordHasher<User>>();

    // Application Services
    builder.Services.AddScoped<BookService>();
    builder.Services.AddScoped<AuthService>();
    builder.Services.AddScoped<OrderService>();

    // AutoMapper
    builder.Services.AddAutoMapper(typeof(MappingProfile));

    // FluentValidation
    builder.Services.AddValidatorsFromAssemblyContaining<CreateBookRequestValidator>();

    // JWT Authentication
    string jwtSecret = builder.Configuration["Jwt:Secret"]
        ?? throw new InvalidOperationException("JWT:Secret not configured.");

    builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
        .AddJwtBearer(options =>
        {
            options.TokenValidationParameters = new TokenValidationParameters
            {
                ValidateIssuerSigningKey = true,
                IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(jwtSecret)),
                ValidateIssuer = true,
                ValidIssuer = builder.Configuration["Jwt:Issuer"],
                ValidateAudience = true,
                ValidAudience = builder.Configuration["Jwt:Audience"],
                ValidateLifetime = true,
                ClockSkew = TimeSpan.Zero  // No tolerance for expired tokens
            };
        });

    builder.Services.AddAuthorization(options =>
    {
        options.AddPolicy("AdminOnly", policy => policy.RequireRole("Admin"));
    });

    // Rate Limiting
    builder.Services.AddRateLimiter(options =>
    {
        options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(context =>
            RateLimitPartition.GetFixedWindowLimiter(
                partitionKey: context.User?.Identity?.Name ?? context.Request.Headers.Host.ToString(),
                factory: partition => new FixedWindowRateLimiterOptions
                {
                    AutoReplenishment = true,
                    PermitLimit = builder.Configuration.GetValue<int>("RateLimit:PermitLimit"),
                    Window = TimeSpan.FromSeconds(builder.Configuration.GetValue<int>("RateLimit:WindowSeconds"))
                }));

        options.OnRejected = async (context, _) =>
        {
            context.HttpContext.Response.StatusCode = StatusCodes.Status429TooManyRequests;
            await context.HttpContext.Response.WriteAsync("Too many requests. Please try again later.");
        };
    });

    // Swagger
    builder.Services.AddEndpointsApiExplorer();
    builder.Services.AddSwaggerGen(options =>
    {
        options.SwaggerDoc("v1", new OpenApiInfo
        {
            Title = "Bookstore API",
            Version = "v1",
            Description = "A REST API for managing a bookstore"
        });

        // Allow JWT tokens to be sent from Swagger UI
        options.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
        {
            Name = "Authorization",
            Type = SecuritySchemeType.ApiKey,
            Scheme = "Bearer",
            BearerFormat = "JWT",
            In = ParameterLocation.Header,
            Description = "Enter: Bearer {your token}"
        });

        options.AddSecurityRequirement(new OpenApiSecurityRequirement
        {
            {
                new OpenApiSecurityScheme
                {
                    Reference = new OpenApiReference { Type = ReferenceType.SecurityScheme, Id = "Bearer" }
                },
                Array.Empty<string>()
            }
        });
    });

    WebApplication app = builder.Build();

    // ===== Middleware pipeline =====

    // WHY this order? Each middleware must be in the right place.
    // Error handling must be first so it catches all downstream exceptions.
    // Authentication must run before Authorization.
    // Rate limiting should run early to reject excess requests cheaply.

    app.UseMiddleware<GlobalExceptionMiddleware>();
    app.UseSerilogRequestLogging();  // Logs every request with timing
    app.UseRateLimiter();

    if (app.Environment.IsDevelopment())
    {
        app.UseSwagger();
        app.UseSwaggerUI(c => c.SwaggerEndpoint("/swagger/v1/swagger.json", "Bookstore API v1"));
    }

    app.UseHttpsRedirection();
    app.UseAuthentication();
    app.UseAuthorization();

    // ===== Endpoints =====
    app.MapAuthEndpoints();
    app.MapBookEndpoints();
    app.MapOrderEndpoints();

    // Apply migrations and seed data on startup
    using (IServiceScope scope = app.Services.CreateScope())
    {
        BookstoreDbContext db = scope.ServiceProvider.GetRequiredService<BookstoreDbContext>();
        await db.Database.MigrateAsync();
    }

    await app.RunAsync();
}
catch (Exception ex)
{
    Log.Fatal(ex, "Application startup failed.");
}
finally
{
    await Log.CloseAndFlushAsync();
}

// WHY this partial class declaration?
// WebApplicationFactory in integration tests needs access to the Program class.
public partial class Program { }
```

### Step 5.3 — Global Exception Middleware

```csharp
// src/BookstoreApi.API/Middleware/GlobalExceptionMiddleware.cs

using BookstoreApi.Domain.Exceptions;
using System.Text.Json;

namespace BookstoreApi.API;

public class GlobalExceptionMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<GlobalExceptionMiddleware> _logger;

    public GlobalExceptionMiddleware(RequestDelegate next, ILogger<GlobalExceptionMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (Exception ex)
        {
            await HandleExceptionAsync(context, ex);
        }
    }

    private async Task HandleExceptionAsync(HttpContext context, Exception exception)
    {
        int statusCode;
        object response;

        switch (exception)
        {
            case NotFoundException nfe:
                statusCode = StatusCodes.Status404NotFound;
                response = new { error = nfe.Message };
                _logger.LogWarning("Not found: {Message}", nfe.Message);
                break;

            case UnauthorizedException ue:
                statusCode = StatusCodes.Status401Unauthorized;
                response = new { error = ue.Message };
                _logger.LogWarning("Unauthorized: {Message}", ue.Message);
                break;

            case DomainException de:
                statusCode = StatusCodes.Status400BadRequest;
                response = new { error = de.Message };
                _logger.LogWarning("Domain error: {Message}", de.Message);
                break;

            default:
                // Log the full exception for unexpected errors
                _logger.LogError(exception, "Unhandled exception");
                statusCode = StatusCodes.Status500InternalServerError;
                response = new { error = "An unexpected error occurred." };
                break;
        }

        context.Response.StatusCode = statusCode;
        context.Response.ContentType = "application/json";
        await context.Response.WriteAsync(JsonSerializer.Serialize(response));
    }
}
```

### Step 5.4 — Endpoint definitions

```csharp
// src/BookstoreApi.API/Endpoints/AuthEndpoints.cs

using BookstoreApi.Application.DTOs;
using BookstoreApi.Application.Services;
using BookstoreApi.Application.Validators;
using FluentValidation;

namespace BookstoreApi.API;

public static class AuthEndpoints
{
    public static void MapAuthEndpoints(this WebApplication app)
    {
        RouteGroupBuilder auth = app.MapGroup("/api/auth").WithTags("Authentication");

        auth.MapPost("/register", async (
            RegisterRequest request,
            AuthService authService,
            IValidator<RegisterRequest> validator) =>
        {
            var validation = await validator.ValidateAsync(request);
            if (!validation.IsValid)
                return Results.ValidationProblem(validation.ToDictionary());

            AuthResponse response = await authService.RegisterAsync(request);
            return Results.Ok(response);
        })
        .WithName("Register")
        .WithSummary("Register a new user")
        .Produces<AuthResponse>(201)
        .ProducesValidationProblem();

        auth.MapPost("/login", async (
            LoginRequest request,
            AuthService authService) =>
        {
            AuthResponse response = await authService.LoginAsync(request);
            return Results.Ok(response);
        })
        .WithName("Login")
        .WithSummary("Login and receive JWT token")
        .Produces<AuthResponse>()
        .Produces(401);

        auth.MapPost("/refresh", async (
            RefreshTokenRequest request,
            AuthService authService) =>
        {
            AuthResponse response = await authService.RefreshAsync(request);
            return Results.Ok(response);
        })
        .WithName("RefreshToken")
        .WithSummary("Refresh an expired access token");
    }
}
```

```csharp
// src/BookstoreApi.API/Endpoints/BookEndpoints.cs

using System.Security.Claims;
using BookstoreApi.Application.DTOs;
using BookstoreApi.Application.Services;
using BookstoreApi.Application.Validators;
using FluentValidation;

namespace BookstoreApi.API;

public static class BookEndpoints
{
    public static void MapBookEndpoints(this WebApplication app)
    {
        RouteGroupBuilder books = app.MapGroup("/api/books").WithTags("Books");

        // GET /api/books?page=1&pageSize=10&search=orwell&categoryId=1&minPrice=5
        books.MapGet("/", async (
            BookService bookService,
            int page = 1, int pageSize = 10,
            string? search = null,
            int? categoryId = null,
            int? authorId = null,
            decimal? minPrice = null,
            decimal? maxPrice = null) =>
        {
            var result = await bookService.GetPagedAsync(
                page, pageSize, search, categoryId, authorId, minPrice, maxPrice);
            return Results.Ok(result);
        })
        .WithName("GetBooks")
        .WithSummary("Get paginated list of books with optional filtering")
        .Produces<PagedResult<BookDto>>();

        books.MapGet("/{id:int}", async (int id, BookService bookService) =>
        {
            BookDto book = await bookService.GetByIdAsync(id);
            return Results.Ok(book);
        })
        .WithName("GetBookById")
        .Produces<BookDto>()
        .Produces(404);

        books.MapPost("/", async (
            CreateBookRequest request,
            BookService bookService,
            IValidator<CreateBookRequest> validator) =>
        {
            var validation = await validator.ValidateAsync(request);
            if (!validation.IsValid)
                return Results.ValidationProblem(validation.ToDictionary());

            BookDto book = await bookService.CreateAsync(request);
            return Results.CreatedAtRoute("GetBookById", new { id = book.Id }, book);
        })
        .WithName("CreateBook")
        .RequireAuthorization("AdminOnly")
        .Produces<BookDto>(201)
        .ProducesValidationProblem();

        books.MapPut("/{id:int}", async (
            int id,
            UpdateBookRequest request,
            BookService bookService,
            IValidator<UpdateBookRequest> validator) =>
        {
            var validation = await validator.ValidateAsync(request);
            if (!validation.IsValid)
                return Results.ValidationProblem(validation.ToDictionary());

            BookDto book = await bookService.UpdateAsync(id, request);
            return Results.Ok(book);
        })
        .WithName("UpdateBook")
        .RequireAuthorization("AdminOnly")
        .Produces<BookDto>()
        .Produces(404);

        books.MapDelete("/{id:int}", async (int id, BookService bookService) =>
        {
            await bookService.DeleteAsync(id);
            return Results.NoContent();
        })
        .WithName("DeleteBook")
        .RequireAuthorization("AdminOnly")
        .Produces(204)
        .Produces(404);
    }
}
```

```csharp
// src/BookstoreApi.API/Endpoints/OrderEndpoints.cs

using System.Security.Claims;
using BookstoreApi.Application.DTOs;
using BookstoreApi.Application.Services;
using BookstoreApi.Domain.Entities;

namespace BookstoreApi.API;

public static class OrderEndpoints
{
    public static void MapOrderEndpoints(this WebApplication app)
    {
        RouteGroupBuilder orders = app.MapGroup("/api/orders")
                                      .WithTags("Orders")
                                      .RequireAuthorization();

        orders.MapPost("/", async (
            PlaceOrderRequest request,
            OrderService orderService,
            ClaimsPrincipal user) =>
        {
            int userId = int.Parse(user.FindFirst(ClaimTypes.NameIdentifier)!.Value);
            OrderDto order = await orderService.PlaceOrderAsync(userId, request);
            return Results.Created($"/api/orders/{order.Id}", order);
        })
        .WithName("PlaceOrder")
        .Produces<OrderDto>(201);

        orders.MapGet("/my", async (
            OrderService orderService,
            ClaimsPrincipal user) =>
        {
            int userId = int.Parse(user.FindFirst(ClaimTypes.NameIdentifier)!.Value);
            IEnumerable<OrderDto> myOrders = await orderService.GetMyOrdersAsync(userId);
            return Results.Ok(myOrders);
        })
        .WithName("GetMyOrders");

        orders.MapGet("/{id:int}", async (
            int id,
            OrderService orderService,
            ClaimsPrincipal user) =>
        {
            int userId = int.Parse(user.FindFirst(ClaimTypes.NameIdentifier)!.Value);
            bool isAdmin = user.IsInRole("Admin");
            OrderDto order = await orderService.GetOrderAsync(id, userId, isAdmin);
            return Results.Ok(order);
        })
        .WithName("GetOrder");

        // Admin-only: update order status
        orders.MapPatch("/{id:int}/status", async (
            int id,
            UpdateOrderStatusRequest request,
            OrderService orderService) =>
        {
            OrderDto order = await orderService.UpdateStatusAsync(id, request.Status);
            return Results.Ok(order);
        })
        .WithName("UpdateOrderStatus")
        .RequireAuthorization("AdminOnly");
    }
}

public record UpdateOrderStatusRequest(OrderStatus Status);
```

### Step 5.5 — Run migrations

```bash
# Navigate to the API project (the startup project)
cd src/BookstoreApi.API

# Install EF Core tools if not already installed
dotnet tool install --global dotnet-ef

# Create the first migration
dotnet ef migrations add InitialCreate --project ../BookstoreApi.Infrastructure --startup-project .

# Apply the migration
dotnet ef database update --project ../BookstoreApi.Infrastructure --startup-project .
```

### Step 5.6 — Run the application

```bash
dotnet run --project src/BookstoreApi.API
```

Open your browser to `https://localhost:PORT/swagger` to see the Swagger UI.

---

## Phase 6: Tests

### Step 6.1 — Unit test: BookService

```csharp
// tests/BookstoreApi.UnitTests/Services/BookServiceTests.cs

using AutoMapper;
using BookstoreApi.Application.DTOs;
using BookstoreApi.Application.Interfaces;
using BookstoreApi.Application.Mappings;
using BookstoreApi.Application.Services;
using BookstoreApi.Domain.Entities;
using BookstoreApi.Domain.Exceptions;
using FluentAssertions;
using Moq;
using Xunit;

namespace BookstoreApi.UnitTests.Services;

public class BookServiceTests
{
    private readonly Mock<IUnitOfWork> _mockUow;
    private readonly Mock<IBookRepository> _mockBookRepo;
    private readonly Mock<IAuthorRepository> _mockAuthorRepo;
    private readonly IMapper _mapper;
    private readonly BookService _sut;  // SUT = System Under Test

    public BookServiceTests()
    {
        _mockUow = new Mock<IUnitOfWork>();
        _mockBookRepo = new Mock<IBookRepository>();
        _mockAuthorRepo = new Mock<IAuthorRepository>();

        _mockUow.Setup(u => u.Books).Returns(_mockBookRepo.Object);
        _mockUow.Setup(u => u.Authors).Returns(_mockAuthorRepo.Object);

        // Use the real AutoMapper with production profiles
        var config = new MapperConfiguration(cfg => cfg.AddProfile<MappingProfile>());
        _mapper = config.CreateMapper();

        _sut = new BookService(_mockUow.Object, _mapper);
    }

    [Fact]
    public async Task GetByIdAsync_WhenBookExists_ReturnsBookDto()
    {
        // Arrange
        var book = new Book
        {
            Id = 1, Title = "Test Book", ISBN = "1234567890",
            Author = new Author { FirstName = "Test", LastName = "Author" },
            Category = new Category { Name = "Fiction" }
        };
        _mockBookRepo.Setup(r => r.GetByIdAsync(1)).ReturnsAsync(book);

        // Act
        BookDto result = await _sut.GetByIdAsync(1);

        // Assert — using FluentAssertions for readable assertions
        result.Should().NotBeNull();
        result.Id.Should().Be(1);
        result.Title.Should().Be("Test Book");
        result.AuthorName.Should().Be("Test Author");
    }

    [Fact]
    public async Task GetByIdAsync_WhenBookNotFound_ThrowsNotFoundException()
    {
        // Arrange
        _mockBookRepo.Setup(r => r.GetByIdAsync(999)).ReturnsAsync((Book?)null);

        // Act & Assert
        await _sut.Invoking(s => s.GetByIdAsync(999))
                  .Should().ThrowAsync<NotFoundException>();
    }

    [Fact]
    public async Task CreateAsync_WhenISBNExists_ThrowsDomainException()
    {
        // Arrange
        var existingBook = new Book { ISBN = "1234567890" };
        _mockBookRepo.Setup(r => r.GetByISBNAsync("1234567890")).ReturnsAsync(existingBook);

        var request = new CreateBookRequest("1234567890", "New Book", "", 10m, 5, 2020, 1, 1);

        // Act & Assert
        await _sut.Invoking(s => s.CreateAsync(request))
                  .Should().ThrowAsync<DomainException>()
                  .WithMessage("*ISBN*");
    }

    [Fact]
    public async Task CreateAsync_WhenValid_CallsSaveChanges()
    {
        // Arrange
        _mockBookRepo.Setup(r => r.GetByISBNAsync(It.IsAny<string>())).ReturnsAsync((Book?)null);
        _mockAuthorRepo.Setup(r => r.ExistsAsync(1)).ReturnsAsync(true);

        var savedBook = new Book
        {
            Id = 1, Title = "New Book", ISBN = "1234567890", Price = 10m,
            Author = new Author { FirstName = "A", LastName = "B" },
            Category = new Category { Name = "Tech" }
        };
        _mockBookRepo.Setup(r => r.GetByIdAsync(0)).ReturnsAsync(savedBook);
        _mockBookRepo.Setup(r => r.GetByIdAsync(1)).ReturnsAsync(savedBook);

        var request = new CreateBookRequest("1234567890", "New Book", "", 10m, 5, 2020, 1, 1);

        // Act
        await _sut.CreateAsync(request);

        // Assert — verify SaveChanges was called exactly once
        _mockUow.Verify(u => u.SaveChangesAsync(It.IsAny<CancellationToken>()), Times.Once);
    }
}
```

### Step 6.2 — Integration test

```csharp
// tests/BookstoreApi.IntegrationTests/BooksApiTests.cs

using System.Net;
using System.Net.Http.Json;
using BookstoreApi.Application.DTOs;
using FluentAssertions;
using Microsoft.AspNetCore.Mvc.Testing;
using Xunit;

namespace BookstoreApi.IntegrationTests;

// IClassFixture ensures a single WebApplicationFactory instance is shared across all tests
public class BooksApiTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public BooksApiTests(WebApplicationFactory<Program> factory)
    {
        // WHY override the database? We don't want tests modifying production data.
        // InMemory is fast; SQLite in-memory is also an option for EF Core tests.
        _client = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                // Remove real DbContext and replace with in-memory
                var descriptor = services.SingleOrDefault(
                    d => d.ServiceType == typeof(Microsoft.EntityFrameworkCore.DbContextOptions<
                         BookstoreApi.Infrastructure.Data.BookstoreDbContext>));
                if (descriptor != null) services.Remove(descriptor);

                services.AddDbContext<BookstoreApi.Infrastructure.Data.BookstoreDbContext>(options =>
                    options.UseInMemoryDatabase("TestDb_" + Guid.NewGuid()));
            });
        }).CreateClient();
    }

    [Fact]
    public async Task GetBooks_ReturnsOk()
    {
        HttpResponseMessage response = await _client.GetAsync("/api/books");
        response.StatusCode.Should().Be(HttpStatusCode.OK);
    }

    [Fact]
    public async Task GetBook_WithInvalidId_ReturnsNotFound()
    {
        HttpResponseMessage response = await _client.GetAsync("/api/books/99999");
        response.StatusCode.Should().Be(HttpStatusCode.NotFound);
    }

    [Fact]
    public async Task CreateBook_WithoutAuth_ReturnsUnauthorized()
    {
        var request = new CreateBookRequest("1234567890", "Test", "", 10m, 5, 2020, 1, 1);
        HttpResponseMessage response = await _client.PostAsJsonAsync("/api/books", request);
        response.StatusCode.Should().Be(HttpStatusCode.Unauthorized);
    }
}
```

### Step 6.3 — Run tests

```bash
# Run all tests
dotnet test

# Run with coverage report (requires reportgenerator tool)
dotnet tool install --global dotnet-reportgenerator-globaltool
dotnet test --collect:"XPlat Code Coverage"
reportgenerator -reports:**/coverage.cobertura.xml -targetdir:coverage-report -reporttypes:Html

# Open coverage-report/index.html in a browser
```

---

## Testing with curl

```bash
# Register a user
curl -X POST https://localhost:PORT/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"Password1","firstName":"Test","lastName":"User"}'

# Login
curl -X POST https://localhost:PORT/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"Password1"}'

# Store the access token from the response
TOKEN="your-access-token-here"

# Get books (public endpoint)
curl https://localhost:PORT/api/books

# Search books
curl "https://localhost:PORT/api/books?search=orwell&minPrice=5&maxPrice=20"

# Place an order (requires auth)
curl -X POST https://localhost:PORT/api/orders \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"shippingAddress":"123 Main St","items":[{"bookId":1,"quantity":2}]}'
```
