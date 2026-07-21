# Repository Pattern

## Why Wrap EF Core in Repositories?

Imagine you are building a house. You need bricks. You could go directly to the quarry every time you need a brick — but that means your carpenters, plumbers, and electricians all know where the quarry is, how to operate the machinery, and the supplier's phone number. If you switch quarry suppliers, you have to retrain everyone.

Better approach: you hire a brickwork supplier who delivers bricks when asked. Your workers just say "I need 100 bricks" — they do not care where they come from. If you switch suppliers, only the supplier contract changes. Everyone else keeps working.

The Repository Pattern is that supplier contract. Your business logic asks the repository for data. It does not care whether the data comes from EF Core, a flat file, an in-memory list, or an external API. This separation gives you two major benefits:

1. **Testability**: in tests, swap the real repository for a fake one that returns controlled data. No database needed.
2. **Separation of concerns**: business logic lives in one place, data access logic lives in another.

---

## When Repository is Overkill

Before writing any code, an honest assessment:

**Good reasons to use a repository:**
- You want to write unit tests without a real database
- You have complex data access logic (multi-database, caching layer, audit logging)
- Multiple developers and you want a clear data access boundary
- You are building a large application that may switch databases

**Repository is probably overkill when:**
- Small application with one developer
- Mostly CRUD with no complex business logic
- You are already using EF Core's `DbContext` which is itself a unit of work
- You just want to "do things properly" without a concrete benefit — this often leads to over-engineering

Many experienced .NET developers inject `DbContext` directly into controllers or use cases without a repository layer for simple applications. The pattern adds value at scale.

---

## Project Setup

```bash
dotnet new webapi -n BlogApp
cd BlogApp
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet tool install --global dotnet-ef
```

---

## The Domain Entities

```csharp
// Models/Post.cs
public class Post
{
    public int      PostId      { get; set; }
    public string   Title       { get; set; } = string.Empty;
    public string   Content     { get; set; } = string.Empty;
    public string   AuthorEmail { get; set; } = string.Empty;
    public bool     IsPublished { get; set; } = false;
    public DateTime CreatedAt   { get; set; } = DateTime.UtcNow;
    public DateTime? PublishedAt { get; set; }

    public ICollection<Comment> Comments { get; set; } = new List<Comment>();
    public ICollection<Tag>     Tags     { get; set; } = new List<Tag>();
}

// Models/Comment.cs
public class Comment
{
    public int      CommentId   { get; set; }
    public int      PostId      { get; set; }
    public string   AuthorName  { get; set; } = string.Empty;
    public string   Body        { get; set; } = string.Empty;
    public DateTime CreatedAt   { get; set; } = DateTime.UtcNow;

    public Post Post { get; set; } = null!;
}

// Models/Tag.cs
public class Tag
{
    public int    TagId { get; set; }
    public string Name  { get; set; } = string.Empty;

    public ICollection<Post> Posts { get; set; } = new List<Post>();
}
```

---

## The Generic Repository Interface

A generic repository provides the common CRUD operations for any entity type. The `T` type parameter means you write the code once and it works for `Post`, `Comment`, `Tag`, or any future entity.

```csharp
// Repositories/IRepository.cs
public interface IRepository<T> where T : class
{
    // Read operations
    Task<T?>           GetByIdAsync(int id);
    Task<IReadOnlyList<T>> GetAllAsync();

    // Write operations
    Task AddAsync(T entity);
    void Update(T entity);       // sync — just marks entity, no I/O yet
    void Delete(T entity);       // sync — just marks entity, no I/O yet

    // Query support — returns IQueryable so callers can add more filters
    IQueryable<T> Query();
}
```

The `where T : class` constraint ensures `T` is a reference type — required because EF Core only works with reference types (classes, not structs).

---

## The Generic Repository Implementation

```csharp
// Repositories/Repository.cs
using Microsoft.EntityFrameworkCore;

public class Repository<T> : IRepository<T> where T : class
{
    protected readonly BlogDbContext _context;
    protected readonly DbSet<T>      _dbSet;

    public Repository(BlogDbContext context)
    {
        _context = context;
        _dbSet   = context.Set<T>();  // gets the DbSet for type T
    }

    public async Task<T?> GetByIdAsync(int id)
    {
        // FindAsync checks the change tracker cache first, then the database
        return await _dbSet.FindAsync(id);
    }

    public async Task<IReadOnlyList<T>> GetAllAsync()
    {
        return await _dbSet.AsNoTracking().ToListAsync();
    }

    public async Task AddAsync(T entity)
    {
        await _dbSet.AddAsync(entity);
    }

    public void Update(T entity)
    {
        // Attach marks as Modified if not already tracked
        _dbSet.Update(entity);
    }

    public void Delete(T entity)
    {
        _dbSet.Remove(entity);
    }

    public IQueryable<T> Query()
    {
        // Returns IQueryable — callers can chain Where, Include, OrderBy etc.
        return _dbSet.AsQueryable();
    }
}
```

---

## Specialised Repository Interfaces

Generic repositories handle common cases. Specialised repositories add operations specific to an entity. This is the "Interface Segregation" principle in action.

```csharp
// Repositories/IPostRepository.cs
public interface IPostRepository : IRepository<Post>
{
    // Post-specific operations that generic CRUD does not cover
    Task<IReadOnlyList<Post>> GetPublishedPostsAsync(int page, int pageSize);
    Task<IReadOnlyList<Post>> GetPostsByTagAsync(string tagName);
    Task<Post?>               GetPostWithCommentsAsync(int postId);
    Task<Post?>               GetPostWithAllDetailsAsync(int postId);
    Task<int>                 GetPublishedCountAsync();
}
```

```csharp
// Repositories/PostRepository.cs
public class PostRepository : Repository<Post>, IPostRepository
{
    public PostRepository(BlogDbContext context) : base(context) { }

    public async Task<IReadOnlyList<Post>> GetPublishedPostsAsync(int page, int pageSize)
    {
        return await _context.Posts
            .AsNoTracking()
            .Where(p => p.IsPublished)
            .OrderByDescending(p => p.PublishedAt)
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .ToListAsync();
    }

    public async Task<IReadOnlyList<Post>> GetPostsByTagAsync(string tagName)
    {
        return await _context.Posts
            .AsNoTracking()
            .Where(p => p.IsPublished && p.Tags.Any(t => t.Name == tagName))
            .OrderByDescending(p => p.PublishedAt)
            .ToListAsync();
    }

    public async Task<Post?> GetPostWithCommentsAsync(int postId)
    {
        return await _context.Posts
            .Include(p => p.Comments)
            .FirstOrDefaultAsync(p => p.PostId == postId);
    }

    public async Task<Post?> GetPostWithAllDetailsAsync(int postId)
    {
        return await _context.Posts
            .Include(p => p.Comments)
            .Include(p => p.Tags)
            .FirstOrDefaultAsync(p => p.PostId == postId);
    }

    public async Task<int> GetPublishedCountAsync()
    {
        return await _context.Posts.CountAsync(p => p.IsPublished);
    }
}
```

---

## Unit of Work Pattern

The Unit of Work coordinates multiple repositories so they share one `DbContext` and one `SaveChanges` call. This ensures all changes across repositories are committed or rolled back atomically.

Think of it as a shopping basket: you put multiple items in (changes across repositories), then check out once (`SaveChanges`).

```csharp
// Repositories/IUnitOfWork.cs
public interface IUnitOfWork : IDisposable
{
    IPostRepository    Posts    { get; }
    IRepository<Comment> Comments { get; }
    IRepository<Tag>     Tags     { get; }

    // Persist all pending changes across all repositories
    Task<int> SaveChangesAsync();
}
```

```csharp
// Repositories/UnitOfWork.cs
public class UnitOfWork : IUnitOfWork
{
    private readonly BlogDbContext _context;

    // Lazy-initialize repositories (create on first access)
    private IPostRepository?      _posts;
    private IRepository<Comment>? _comments;
    private IRepository<Tag>?     _tags;

    public UnitOfWork(BlogDbContext context)
    {
        _context = context;
    }

    // Repositories share the same DbContext instance — critical for atomicity
    public IPostRepository      Posts    => _posts    ??= new PostRepository(_context);
    public IRepository<Comment> Comments => _comments ??= new Repository<Comment>(_context);
    public IRepository<Tag>     Tags     => _tags     ??= new Repository<Tag>(_context);

    public async Task<int> SaveChangesAsync()
    {
        return await _context.SaveChangesAsync();
    }

    public void Dispose()
    {
        _context.Dispose();
    }
}
```

---

## DbContext

```csharp
// Data/BlogDbContext.cs
using Microsoft.EntityFrameworkCore;

public class BlogDbContext : DbContext
{
    public DbSet<Post>    Posts    { get; set; }
    public DbSet<Comment> Comments { get; set; }
    public DbSet<Tag>     Tags     { get; set; }

    public BlogDbContext(DbContextOptions<BlogDbContext> options) : base(options) { }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Post>(e =>
        {
            e.Property(p => p.Title).HasMaxLength(500).IsRequired();
            e.HasMany(p => p.Tags)
             .WithMany(t => t.Posts)
             .UsingEntity("PostTags");  // EF Core creates the junction table automatically
        });

        modelBuilder.Entity<Comment>(e =>
        {
            e.Property(c => c.AuthorName).HasMaxLength(100).IsRequired();
            e.HasOne(c => c.Post)
             .WithMany(p => p.Comments)
             .HasForeignKey(c => c.PostId)
             .OnDelete(DeleteBehavior.Cascade);
        });
    }
}
```

---

## Wiring Everything Together with DI

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<BlogDbContext>(options =>
    options.UseSqlite(builder.Configuration.GetConnectionString("DefaultConnection"))
);

// Register Unit of Work (scoped = new instance per HTTP request)
builder.Services.AddScoped<IUnitOfWork, UnitOfWork>();

// Or register individual repositories if not using Unit of Work
// builder.Services.AddScoped<IPostRepository, PostRepository>();

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();
app.UseSwagger();
app.UseSwaggerUI();
app.MapControllers();
app.Run();
```

---

## Service Layer Using the Repository

```csharp
// Services/PostService.cs
public class PostService
{
    private readonly IUnitOfWork _unitOfWork;

    public PostService(IUnitOfWork unitOfWork)
    {
        _unitOfWork = unitOfWork;
    }

    public async Task<Post> CreatePostAsync(string title, string content, string authorEmail)
    {
        var post = new Post
        {
            Title       = title,
            Content     = content,
            AuthorEmail = authorEmail,
            CreatedAt   = DateTime.UtcNow
        };

        await _unitOfWork.Posts.AddAsync(post);
        await _unitOfWork.SaveChangesAsync();
        return post;
    }

    public async Task<Post> PublishPostAsync(int postId)
    {
        var post = await _unitOfWork.Posts.GetByIdAsync(postId)
            ?? throw new KeyNotFoundException($"Post {postId} not found");

        post.IsPublished = true;
        post.PublishedAt = DateTime.UtcNow;

        _unitOfWork.Posts.Update(post);
        await _unitOfWork.SaveChangesAsync();
        return post;
    }

    public async Task AddCommentAsync(int postId, string authorName, string body)
    {
        // Verify post exists
        var post = await _unitOfWork.Posts.GetByIdAsync(postId)
            ?? throw new KeyNotFoundException($"Post {postId} not found");

        var comment = new Comment
        {
            PostId     = postId,
            AuthorName = authorName,
            Body       = body,
            CreatedAt  = DateTime.UtcNow
        };

        // Both operations share the same context — committed together
        await _unitOfWork.Comments.AddAsync(comment);
        await _unitOfWork.SaveChangesAsync();
    }
}
```

---

## Controller Using the Service

```csharp
// Controllers/PostsController.cs
[ApiController]
[Route("api/[controller]")]
public class PostsController : ControllerBase
{
    private readonly PostService _postService;
    private readonly IUnitOfWork _unitOfWork;

    public PostsController(PostService postService, IUnitOfWork unitOfWork)
    {
        _postService = postService;
        _unitOfWork  = unitOfWork;
    }

    [HttpGet]
    public async Task<IActionResult> GetPublished([FromQuery] int page = 1, [FromQuery] int pageSize = 10)
    {
        var posts = await _unitOfWork.Posts.GetPublishedPostsAsync(page, pageSize);
        return Ok(posts);
    }

    [HttpGet("{id}")]
    public async Task<IActionResult> GetById(int id)
    {
        var post = await _unitOfWork.Posts.GetPostWithAllDetailsAsync(id);
        return post is null ? NotFound() : Ok(post);
    }

    [HttpPost]
    public async Task<IActionResult> Create([FromBody] CreatePostRequest request)
    {
        var post = await _postService.CreatePostAsync(
            request.Title, request.Content, request.AuthorEmail
        );
        return CreatedAtAction(nameof(GetById), new { id = post.PostId }, post);
    }

    [HttpPost("{id}/publish")]
    public async Task<IActionResult> Publish(int id)
    {
        try
        {
            var post = await _postService.PublishPostAsync(id);
            return Ok(post);
        }
        catch (KeyNotFoundException ex)
        {
            return NotFound(ex.Message);
        }
    }

    [HttpPost("{id}/comments")]
    public async Task<IActionResult> AddComment(int id, [FromBody] AddCommentRequest request)
    {
        try
        {
            await _postService.AddCommentAsync(id, request.AuthorName, request.Body);
            return Ok();
        }
        catch (KeyNotFoundException ex)
        {
            return NotFound(ex.Message);
        }
    }
}

// Request DTOs (records are ideal — immutable, concise)
public record CreatePostRequest(string Title, string Content, string AuthorEmail);
public record AddCommentRequest(string AuthorName, string Body);
```

---

## Common Mistakes and How to Fix Them

### Mistake 1: Repository that leaks the DbContext

```csharp
// BAD: exposing the DbContext breaks the abstraction
public interface IPostRepository
{
    BlogDbContext GetContext();  // caller can do anything with the context — defeats the purpose
}

// GOOD: only expose methods that make semantic sense for the domain
public interface IPostRepository
{
    Task<Post?> GetByIdAsync(int id);
    Task<IReadOnlyList<Post>> GetPublishedAsync();
}
```

### Mistake 2: Multiple SaveChanges calls without a transaction

```csharp
// BAD: if the second save fails, the first change is already committed
await _unitOfWork.Posts.AddAsync(post);
await _unitOfWork.SaveChangesAsync();  // committed

await _unitOfWork.Comments.AddAsync(comment);
await _unitOfWork.SaveChangesAsync();  // if this fails, post exists but comment doesn't

// GOOD: batch changes and save once
await _unitOfWork.Posts.AddAsync(post);
await _unitOfWork.Comments.AddAsync(comment);
await _unitOfWork.SaveChangesAsync();  // both committed together
```

### Mistake 3: Returning IQueryable from public repository methods

```csharp
// BAD: IQueryable leaks EF Core details outside the data layer
// Callers can chain arbitrary LINQ — the repository loses control
public interface IPostRepository
{
    IQueryable<Post> GetAll();  // caller can add .Include(), .Where() — bypasses the abstraction
}

// GOOD: return concrete collections
public interface IPostRepository
{
    Task<IReadOnlyList<Post>> GetAllAsync();                           // for lists
    Task<Post?> GetByIdAsync(int id);                                 // for single items
    Task<IReadOnlyList<Post>> SearchAsync(string keyword, int page);  // specific queries
}
```

### Mistake 4: Forgetting to register repositories in DI

```csharp
// Bug: repository not registered — DI throws at runtime
public class PostsController
{
    public PostsController(IPostRepository repo) { ... }
}
// Error: Unable to resolve service for type 'IPostRepository'

// Fix: register in Program.cs
builder.Services.AddScoped<IPostRepository, PostRepository>();
// Or via Unit of Work registration if using UoW pattern
builder.Services.AddScoped<IUnitOfWork, UnitOfWork>();
```

---

## Exercises

---

**Exercise 1 — Implement the generic repository**
Implement `Repository<T>` from this file. Create a console app that uses it to add and retrieve `Post` objects.

```csharp
// Solution: use Repository<Post> directly without specialised interface
var post = new Post { Title = "Hello World", Content = "My first post", AuthorEmail = "me@blog.com" };

using var uow = new UnitOfWork(context);
await uow.Posts.AddAsync(post);
await uow.SaveChangesAsync();

var posts = await uow.Posts.GetAllAsync();
Console.WriteLine($"Post count: {posts.Count}");
```

---

**Exercise 2 — Specialised repository method**
Add a `GetDraftPostsAsync()` method to `IPostRepository` that returns all unpublished posts, ordered by creation date descending.

```csharp
// Solution — in IPostRepository:
Task<IReadOnlyList<Post>> GetDraftPostsAsync();

// In PostRepository:
public async Task<IReadOnlyList<Post>> GetDraftPostsAsync()
{
    return await _context.Posts
        .AsNoTracking()
        .Where(p => !p.IsPublished)
        .OrderByDescending(p => p.CreatedAt)
        .ToListAsync();
}
```

---

**Exercise 3 — Unit of Work atomic operation**
Use the Unit of Work to create a new post and tag it with "dotnet" in a single `SaveChanges` call.

```csharp
// Solution
using var uow = new UnitOfWork(context);

var tag = new Tag { Name = "dotnet" };
await uow.Tags.AddAsync(tag);

var post = new Post
{
    Title       = "Intro to .NET",
    Content     = "...",
    AuthorEmail = "author@blog.com",
    Tags        = new List<Tag> { tag }
};
await uow.Posts.AddAsync(post);

await uow.SaveChangesAsync();  // one transaction — both post and tag created
Console.WriteLine($"Post created with ID {post.PostId}, Tag ID {tag.TagId}");
```

---

**Exercise 4 — Fake repository for testing**
Write a `FakePostRepository` that implements `IPostRepository` using an in-memory `List<Post>`. No database required.

```csharp
// Solution
public class FakePostRepository : IPostRepository
{
    private readonly List<Post> _store = new();
    private int _nextId = 1;

    public Task<Post?> GetByIdAsync(int id)
        => Task.FromResult(_store.FirstOrDefault(p => p.PostId == id));

    public Task<IReadOnlyList<Post>> GetAllAsync()
        => Task.FromResult<IReadOnlyList<Post>>(_store.ToList());

    public Task AddAsync(Post entity)
    {
        entity.PostId = _nextId++;
        _store.Add(entity);
        return Task.CompletedTask;
    }

    public void Update(Post entity) { /* already in-memory, no action needed */ }

    public void Delete(Post entity) => _store.Remove(entity);

    public IQueryable<Post> Query() => _store.AsQueryable();

    public Task<IReadOnlyList<Post>> GetPublishedPostsAsync(int page, int pageSize)
        => Task.FromResult<IReadOnlyList<Post>>(
            _store.Where(p => p.IsPublished)
                  .Skip((page - 1) * pageSize)
                  .Take(pageSize)
                  .ToList()
        );

    public Task<IReadOnlyList<Post>> GetPostsByTagAsync(string tagName)
        => Task.FromResult<IReadOnlyList<Post>>(
            _store.Where(p => p.Tags.Any(t => t.Name == tagName)).ToList()
        );

    public Task<Post?> GetPostWithCommentsAsync(int postId)
        => GetByIdAsync(postId);

    public Task<Post?> GetPostWithAllDetailsAsync(int postId)
        => GetByIdAsync(postId);

    public Task<int> GetPublishedCountAsync()
        => Task.FromResult(_store.Count(p => p.IsPublished));
}
```

---

**Exercise 5 — Service test using fake repository**
Write a test for `PostService.PublishPostAsync` using the fake repository. Verify that after publishing, `IsPublished == true` and `PublishedAt != null`.

```csharp
// Solution (plain C# test, no framework needed for this exercise)
var fakeRepo  = new FakePostRepository();
var fakeUoW   = new FakeUnitOfWork(fakeRepo);  // also write a simple fake UoW
var service   = new PostService(fakeUoW);

// Setup
var post = new Post { Title = "Test", Content = "...", AuthorEmail = "a@b.com" };
await fakeRepo.AddAsync(post);

// Act
var published = await service.PublishPostAsync(post.PostId);

// Assert
Console.WriteLine($"IsPublished: {published.IsPublished}");  // true
Console.WriteLine($"PublishedAt: {published.PublishedAt}");  // not null
```

---

**Exercise 6 — Search method with IQueryable**
Add a `SearchAsync(string keyword)` method that uses the `Query()` method internally to filter posts by title or content containing the keyword. Demonstrate building a query from IQueryable.

```csharp
// Solution — in PostRepository
public async Task<IReadOnlyList<Post>> SearchAsync(string keyword)
{
    return await Query()
        .AsNoTracking()
        .Where(p => p.IsPublished &&
                   (p.Title.Contains(keyword) || p.Content.Contains(keyword)))
        .OrderByDescending(p => p.PublishedAt)
        .ToListAsync();
}
```

---

**Exercise 7 — Pagination with total count**
Add a method to `IPostRepository` that returns both the page of results and the total count together (a common pattern for paginated UIs).

```csharp
// Solution
public record PagedResult<T>(IReadOnlyList<T> Items, int TotalCount, int Page, int PageSize)
{
    public int TotalPages => (int)Math.Ceiling((double)TotalCount / PageSize);
}

// In IPostRepository:
Task<PagedResult<Post>> GetPublishedPagedAsync(int page, int pageSize);

// In PostRepository:
public async Task<PagedResult<Post>> GetPublishedPagedAsync(int page, int pageSize)
{
    var query = _context.Posts
        .AsNoTracking()
        .Where(p => p.IsPublished);

    var total = await query.CountAsync();
    var items = await query
        .OrderByDescending(p => p.PublishedAt)
        .Skip((page - 1) * pageSize)
        .Take(pageSize)
        .ToListAsync();

    return new PagedResult<Post>(items, total, page, pageSize);
}
```

---

**Exercise 8 — Soft delete via repository**
Add soft-delete support to the repository. Add `IsDeleted` to `Post`. Override `Delete` in `PostRepository` to soft-delete instead of hard-delete. Add a global query filter.

```csharp
// Add to Post entity:
// public bool IsDeleted { get; set; } = false;
// public DateTime? DeletedAt { get; set; }

// In BlogDbContext.OnModelCreating:
// modelBuilder.Entity<Post>().HasQueryFilter(p => !p.IsDeleted);

// In PostRepository:
public new void Delete(Post entity)
{
    entity.IsDeleted  = true;
    entity.DeletedAt  = DateTime.UtcNow;
    _context.Entry(entity).State = EntityState.Modified;
}
```

---

**Exercise 9 — Repository with caching layer**
Add a simple in-memory cache to `PostRepository.GetByIdAsync`: check a `Dictionary<int, Post>` before querying the database.

```csharp
// Solution
public class CachedPostRepository : PostRepository
{
    private readonly Dictionary<int, Post> _cache = new();

    public CachedPostRepository(BlogDbContext context) : base(context) { }

    public override async Task<Post?> GetByIdAsync(int id)
    {
        if (_cache.TryGetValue(id, out var cached))
        {
            Console.WriteLine($"Cache hit for Post {id}");
            return cached;
        }

        var post = await base.GetByIdAsync(id);
        if (post is not null)
            _cache[id] = post;

        return post;
    }
}
// Note: in production, use IMemoryCache or IDistributedCache — see 12_DEPLOYMENT/03_PERFORMANCE.md
```

---

**Exercise 10 — Complete end-to-end**
Build and run the full BlogApp: create 3 posts, publish 2 of them, add a comment to one published post. Retrieve published posts and display them with comment counts.

```csharp
// Solution
using var uow = new UnitOfWork(context);

// Create posts
var post1 = new Post { Title = "First Post",  Content = "Hello!", AuthorEmail = "a@blog.com" };
var post2 = new Post { Title = "Second Post", Content = "World!",  AuthorEmail = "a@blog.com" };
var post3 = new Post { Title = "Draft Post",  Content = "WIP...",  AuthorEmail = "a@blog.com" };

await uow.Posts.AddAsync(post1);
await uow.Posts.AddAsync(post2);
await uow.Posts.AddAsync(post3);
await uow.SaveChangesAsync();

// Publish two
var service = new PostService(uow);
await service.PublishPostAsync(post1.PostId);
await service.PublishPostAsync(post2.PostId);

// Add comment
await service.AddCommentAsync(post1.PostId, "Reader", "Great post!");

// Display
var published = await uow.Posts.GetPublishedPostsAsync(1, 10);
foreach (var p in published)
{
    var full = await uow.Posts.GetPostWithCommentsAsync(p.PostId);
    Console.WriteLine($"{full!.Title} — {full.Comments.Count} comment(s)");
}
```

---

## Key Takeaways

- The Repository Pattern hides data access details behind an interface, making business logic testable without a real database.
- A generic `IRepository<T>` handles common CRUD, while specialised repositories (like `IPostRepository`) add entity-specific queries.
- The Unit of Work coordinates multiple repositories to share one `DbContext` and one `SaveChanges` call, ensuring atomicity.
- Register repositories with `AddScoped` in ASP.NET Core's DI container — one instance per HTTP request.
- For unit tests, create a fake (in-memory) repository implementing the same interface — no EF Core or database required.
- Do not expose `IQueryable<T>` publicly from repositories — it leaks EF Core implementation details.
- Do not use a repository just because it "sounds professional" — for small apps, injecting `DbContext` directly is fine.
- Batch all changes within a request and call `SaveChanges` once at the end — this is more efficient and ensures consistency.
- The Unit of Work owns the `DbContext` lifetime and disposes it — do not dispose it manually elsewhere.
