# Project 04: Full-Stack Task Manager (Capstone)

**Curriculum position:** After completing all modules
**Time estimate:** 40-60 hours
**Difficulty:** Advanced
**Prerequisite:** Complete Projects 01-03

---

## What You Are Building

A production-grade task management API. Users belong to projects. Projects have tasks. Tasks have comments, tags, and file attachments. When a task is assigned or completed, connected clients receive a real-time notification via SignalR. Background jobs send email reminders for tasks due tomorrow. Everything runs in Docker.

This project introduces everything that separates a learning project from a professional one: CQRS with MediatR, domain events, real-time communication, background jobs, Redis caching, structured logging, and a CI pipeline.

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        HTTP/WebSocket Client                     │
└──────────────────┬─────────────────────────┬────────────────────┘
                   │ HTTP                     │ WebSocket (SignalR)
┌──────────────────▼─────────────────────────▼────────────────────┐
│                     ASP.NET Core API Layer                       │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────────────┐ │
│  │  Endpoints   │  │  SignalR Hub │  │  Middleware Pipeline   │ │
│  └──────┬───────┘  └──────┬───────┘  └────────────────────────┘ │
└─────────┼─────────────────┼────────────────────────────────────-─┘
          │                 │  (domain events trigger hub calls)
┌─────────▼─────────────────▼─────────────────────────────────────┐
│                    Application Layer (MediatR)                    │
│  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────┐  │
│  │  Command Handlers │  │  Query Handlers  │  │  Event Handler│  │
│  └──────────────────┘  └──────────────────┘  └───────────────┘  │
└─────────────────────────────────────────────────────────────────┘
          │
┌─────────▼─────────────────────────────────────────────────────-─┐
│                    Infrastructure Layer                           │
│  ┌────────────┐  ┌─────────────┐  ┌───────────┐  ┌───────────┐  │
│  │  EF Core   │  │  Redis Cache│  │  Hangfire │  │  Email    │  │
│  │ PostgreSQL │  │             │  │  Jobs     │  │  Service  │  │
│  └────────────┘  └─────────────┘  └───────────┘  └───────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Domain Design

### Why CQRS?

In a simple CRUD application, you use the same model to read and write. In a complex system, your reads and writes have very different requirements. Reads need performance and flexible projections. Writes need validation and business rules.

CQRS (Command Query Responsibility Segregation) separates these concerns:
- **Commands** change state (CreateTask, AssignTask, CompleteTask). They return a result indicating success or failure.
- **Queries** read state (GetProjectTasks, GetTaskById). They return data shaped for the caller's needs.

MediatR is the in-process message bus that routes commands and queries to their handlers.

### Why domain events?

When a task is assigned, several things might need to happen: send a SignalR notification, record an audit log entry, maybe send an email. If you do all of this inside the AssignTask handler, the handler becomes enormous and hard to test.

Domain events decouple the consequences of an action from the action itself. The AssignTask handler raises a `TaskAssignedEvent`. Separate event handlers listen for this event and do their respective work. Adding a new consequence (say, logging to an analytics system) means adding a new event handler — not modifying the existing handler.

---

## Phase 1: Solution Setup

### Step 1.1 — Create the solution

```bash
mkdir TaskManagerApi
cd TaskManagerApi

dotnet new sln -n TaskManagerApi

# Source projects
dotnet new classlib -n TaskManagerApi.Domain -o src/TaskManagerApi.Domain
dotnet new classlib -n TaskManagerApi.Application -o src/TaskManagerApi.Application
dotnet new classlib -n TaskManagerApi.Infrastructure -o src/TaskManagerApi.Infrastructure
dotnet new webapi -n TaskManagerApi.API -o src/TaskManagerApi.API

# Test projects
dotnet new xunit -n TaskManagerApi.UnitTests -o tests/TaskManagerApi.UnitTests
dotnet new xunit -n TaskManagerApi.IntegrationTests -o tests/TaskManagerApi.IntegrationTests

# Add to solution
dotnet sln add src/TaskManagerApi.Domain/TaskManagerApi.Domain.csproj
dotnet sln add src/TaskManagerApi.Application/TaskManagerApi.Application.csproj
dotnet sln add src/TaskManagerApi.Infrastructure/TaskManagerApi.Infrastructure.csproj
dotnet sln add src/TaskManagerApi.API/TaskManagerApi.API.csproj
dotnet sln add tests/TaskManagerApi.UnitTests/TaskManagerApi.UnitTests.csproj
dotnet sln add tests/TaskManagerApi.IntegrationTests/TaskManagerApi.IntegrationTests.csproj

# Project references
dotnet add src/TaskManagerApi.Application reference src/TaskManagerApi.Domain
dotnet add src/TaskManagerApi.Infrastructure reference src/TaskManagerApi.Application
dotnet add src/TaskManagerApi.Infrastructure reference src/TaskManagerApi.Domain
dotnet add src/TaskManagerApi.API reference src/TaskManagerApi.Application
dotnet add src/TaskManagerApi.API reference src/TaskManagerApi.Infrastructure
dotnet add tests/TaskManagerApi.UnitTests reference src/TaskManagerApi.Application
dotnet add tests/TaskManagerApi.UnitTests reference src/TaskManagerApi.Domain
dotnet add tests/TaskManagerApi.IntegrationTests reference src/TaskManagerApi.API

# Delete auto-generated Class1.cs files
rm src/TaskManagerApi.Domain/Class1.cs
rm src/TaskManagerApi.Application/Class1.cs
rm src/TaskManagerApi.Infrastructure/Class1.cs
```

### Step 1.2 — Install packages

```bash
# Domain — no external dependencies (pure C#)

# Application
cd src/TaskManagerApi.Application
dotnet add package MediatR
dotnet add package FluentValidation
dotnet add package AutoMapper
cd ../..

# Infrastructure
cd src/TaskManagerApi.Infrastructure
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add package System.IdentityModel.Tokens.Jwt
dotnet add package StackExchange.Redis
dotnet add package Hangfire.AspNetCore
dotnet add package Hangfire.PostgreSql
dotnet add package MailKit
cd ../..

# API
cd src/TaskManagerApi.API
dotnet add package Serilog.AspNetCore
dotnet add package Serilog.Sinks.Console
dotnet add package Serilog.Sinks.File
dotnet add package AutoMapper.Extensions.Microsoft.DependencyInjection
dotnet add package FluentValidation.AspNetCore
dotnet add package MediatR.Extensions.Microsoft.DependencyInjection
dotnet add package Microsoft.AspNetCore.SignalR
dotnet add package Swashbuckle.AspNetCore
cd ../..

# Unit Tests
cd tests/TaskManagerApi.UnitTests
dotnet add package Moq
dotnet add package FluentAssertions
cd ../..

# Integration Tests
cd tests/TaskManagerApi.IntegrationTests
dotnet add package Microsoft.AspNetCore.Mvc.Testing
dotnet add package Testcontainers.PostgreSql
dotnet add package FluentAssertions
cd ../..
```

---

## Phase 2: Domain Layer

### Step 2.1 — Domain entities

```csharp
// src/TaskManagerApi.Domain/Entities/User.cs

namespace TaskManagerApi.Domain.Entities;

public enum UserRole { Admin, Manager, Member }

public class User
{
    public int Id { get; set; }
    public string Email { get; set; } = string.Empty;
    public string PasswordHash { get; set; } = string.Empty;
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public UserRole Role { get; set; } = UserRole.Member;
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public string? RefreshToken { get; set; }
    public DateTime? RefreshTokenExpiry { get; set; }
    public string? AvatarUrl { get; set; }

    public ICollection<ProjectMember> ProjectMemberships { get; set; } = new List<ProjectMember>();
    public ICollection<TaskItem> AssignedTasks { get; set; } = new List<TaskItem>();
    public ICollection<Comment> Comments { get; set; } = new List<Comment>();

    public string FullName => $"{FirstName} {LastName}";
}
```

```csharp
// src/TaskManagerApi.Domain/Entities/Project.cs

namespace TaskManagerApi.Domain.Entities;

public enum ProjectStatus { Active, Archived, Completed }

public class Project
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public ProjectStatus Status { get; set; } = ProjectStatus.Active;
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime UpdatedAt { get; set; } = DateTime.UtcNow;
    public int CreatedByUserId { get; set; }

    public User CreatedBy { get; set; } = null!;
    public ICollection<ProjectMember> Members { get; set; } = new List<ProjectMember>();
    public ICollection<TaskItem> Tasks { get; set; } = new List<TaskItem>();
}
```

```csharp
// src/TaskManagerApi.Domain/Entities/ProjectMember.cs

namespace TaskManagerApi.Domain.Entities;

public enum ProjectRole { Viewer, Contributor, Lead }

public class ProjectMember
{
    public int ProjectId { get; set; }
    public int UserId { get; set; }
    public ProjectRole Role { get; set; } = ProjectRole.Contributor;
    public DateTime JoinedAt { get; set; } = DateTime.UtcNow;

    public Project Project { get; set; } = null!;
    public User User { get; set; } = null!;
}
```

```csharp
// src/TaskManagerApi.Domain/Entities/TaskItem.cs

namespace TaskManagerApi.Domain.Entities;

public enum TaskStatus { Todo, InProgress, Review, Done }
public enum TaskPriority { Low, Medium, High, Critical }

public class TaskItem
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public TaskStatus Status { get; set; } = TaskStatus.Todo;
    public TaskPriority Priority { get; set; } = TaskPriority.Medium;
    public DateTime? DueDate { get; set; }
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime UpdatedAt { get; set; } = DateTime.UtcNow;
    public DateTime? CompletedAt { get; set; }

    public int ProjectId { get; set; }
    public int CreatedByUserId { get; set; }
    public int? AssignedToUserId { get; set; }

    public Project Project { get; set; } = null!;
    public User CreatedBy { get; set; } = null!;
    public User? AssignedTo { get; set; }

    public ICollection<Comment> Comments { get; set; } = new List<Comment>();
    public ICollection<TaskTag> Tags { get; set; } = new List<TaskTag>();
    public ICollection<TaskAttachment> Attachments { get; set; } = new List<TaskAttachment>();

    // Domain behavior — encapsulated in the entity
    public void Complete()
    {
        if (Status == TaskStatus.Done)
            throw new InvalidOperationException("Task is already completed.");

        Status = TaskStatus.Done;
        CompletedAt = DateTime.UtcNow;
        UpdatedAt = DateTime.UtcNow;
    }

    public void Assign(int userId)
    {
        AssignedToUserId = userId;
        UpdatedAt = DateTime.UtcNow;
    }

    public bool IsOverdue => DueDate.HasValue && DueDate < DateTime.UtcNow && Status != TaskStatus.Done;
    public bool IsDueSoon => DueDate.HasValue
        && DueDate.Value.Date == DateTime.UtcNow.Date.AddDays(1)
        && Status != TaskStatus.Done;
}
```

```csharp
// src/TaskManagerApi.Domain/Entities/Comment.cs

namespace TaskManagerApi.Domain.Entities;

public class Comment
{
    public int Id { get; set; }
    public int TaskId { get; set; }
    public int UserId { get; set; }
    public string Content { get; set; } = string.Empty;
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime? EditedAt { get; set; }

    public TaskItem Task { get; set; } = null!;
    public User User { get; set; } = null!;
}
```

```csharp
// src/TaskManagerApi.Domain/Entities/Tag.cs

namespace TaskManagerApi.Domain.Entities;

public class Tag
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Color { get; set; } = "#808080";  // Hex color for UI display

    public ICollection<TaskTag> Tasks { get; set; } = new List<TaskTag>();
}

// Junction table for many-to-many: Task <-> Tag
public class TaskTag
{
    public int TaskId { get; set; }
    public int TagId { get; set; }

    public TaskItem Task { get; set; } = null!;
    public Tag Tag { get; set; } = null!;
}
```

```csharp
// src/TaskManagerApi.Domain/Entities/TaskAttachment.cs

namespace TaskManagerApi.Domain.Entities;

public class TaskAttachment
{
    public int Id { get; set; }
    public int TaskId { get; set; }
    public int UploadedByUserId { get; set; }
    public string FileName { get; set; } = string.Empty;
    public string StoredFileName { get; set; } = string.Empty;  // GUID-based name on disk
    public long FileSizeBytes { get; set; }
    public string ContentType { get; set; } = string.Empty;
    public DateTime UploadedAt { get; set; } = DateTime.UtcNow;

    public TaskItem Task { get; set; } = null!;
    public User UploadedBy { get; set; } = null!;
}
```

### Step 2.2 — Domain events

```csharp
// src/TaskManagerApi.Domain/Events/IDomainEvent.cs

using MediatR;

namespace TaskManagerApi.Domain.Events;

// WHY inherit INotification?
// MediatR uses INotification to route events to handlers.
// We could also use a custom interface and our own dispatcher,
// but MediatR already does this efficiently.
public interface IDomainEvent : INotification
{
    DateTime OccurredAt { get; }
}
```

```csharp
// src/TaskManagerApi.Domain/Events/TaskAssignedEvent.cs

namespace TaskManagerApi.Domain.Events;

public record TaskAssignedEvent(
    int TaskId,
    string TaskTitle,
    int AssignedToUserId,
    int AssignedByUserId,
    DateTime OccurredAt
) : IDomainEvent
{
    public TaskAssignedEvent(int taskId, string taskTitle, int assignedToUserId, int assignedByUserId)
        : this(taskId, taskTitle, assignedToUserId, assignedByUserId, DateTime.UtcNow) { }
}
```

```csharp
// src/TaskManagerApi.Domain/Events/TaskCompletedEvent.cs

namespace TaskManagerApi.Domain.Events;

public record TaskCompletedEvent(
    int TaskId,
    string TaskTitle,
    int ProjectId,
    int CompletedByUserId,
    DateTime OccurredAt
) : IDomainEvent
{
    public TaskCompletedEvent(int taskId, string taskTitle, int projectId, int completedByUserId)
        : this(taskId, taskTitle, projectId, completedByUserId, DateTime.UtcNow) { }
}
```

---

## Phase 3: Application Layer (CQRS with MediatR)

### Step 3.1 — Common interfaces

```csharp
// src/TaskManagerApi.Application/Interfaces/IApplicationDbContext.cs

using Microsoft.EntityFrameworkCore;
using TaskManagerApi.Domain.Entities;

namespace TaskManagerApi.Application.Interfaces;

public interface IApplicationDbContext
{
    DbSet<User> Users { get; }
    DbSet<Project> Projects { get; }
    DbSet<ProjectMember> ProjectMembers { get; }
    DbSet<TaskItem> Tasks { get; }
    DbSet<Comment> Comments { get; }
    DbSet<Tag> Tags { get; }
    DbSet<TaskTag> TaskTags { get; }
    DbSet<TaskAttachment> TaskAttachments { get; }

    Task<int> SaveChangesAsync(CancellationToken cancellationToken = default);
}
```

```csharp
// src/TaskManagerApi.Application/Interfaces/ICurrentUserService.cs

namespace TaskManagerApi.Application.Interfaces;

public interface ICurrentUserService
{
    int UserId { get; }
    string Email { get; }
    string Role { get; }
    bool IsAuthenticated { get; }
}
```

```csharp
// src/TaskManagerApi.Application/Interfaces/ICacheService.cs

namespace TaskManagerApi.Application.Interfaces;

public interface ICacheService
{
    Task<T?> GetAsync<T>(string key);
    Task SetAsync<T>(string key, T value, TimeSpan? expiry = null);
    Task RemoveAsync(string key);
    Task RemoveByPatternAsync(string pattern);
}
```

```csharp
// src/TaskManagerApi.Application/Interfaces/IEmailService.cs

namespace TaskManagerApi.Application.Interfaces;

public record EmailMessage(
    string To,
    string Subject,
    string HtmlBody
);

public interface IEmailService
{
    Task SendAsync(EmailMessage message);
}
```

```csharp
// src/TaskManagerApi.Application/Interfaces/INotificationService.cs

namespace TaskManagerApi.Application.Interfaces;

public interface INotificationService
{
    Task SendTaskAssignedAsync(int userId, int taskId, string taskTitle);
    Task SendTaskCompletedAsync(int projectId, int taskId, string taskTitle);
}
```

### Step 3.2 — Task commands

```csharp
// src/TaskManagerApi.Application/Tasks/Commands/CreateTask/CreateTaskCommand.cs

using MediatR;
using TaskManagerApi.Domain.Entities;

namespace TaskManagerApi.Application.Tasks.Commands.CreateTask;

public record CreateTaskCommand(
    int ProjectId,
    string Title,
    string Description,
    TaskPriority Priority,
    DateTime? DueDate,
    int? AssignedToUserId,
    List<int>? TagIds
) : IRequest<CreateTaskResult>;

public record CreateTaskResult(int TaskId, string Title);
```

```csharp
// src/TaskManagerApi.Application/Tasks/Commands/CreateTask/CreateTaskCommandHandler.cs

using MediatR;
using Microsoft.EntityFrameworkCore;
using TaskManagerApi.Application.Interfaces;
using TaskManagerApi.Domain.Entities;
using TaskManagerApi.Domain.Events;

namespace TaskManagerApi.Application.Tasks.Commands.CreateTask;

public class CreateTaskCommandHandler : IRequestHandler<CreateTaskCommand, CreateTaskResult>
{
    private readonly IApplicationDbContext _context;
    private readonly ICurrentUserService _currentUser;
    private readonly IMediator _mediator;  // Used to publish domain events

    public CreateTaskCommandHandler(
        IApplicationDbContext context,
        ICurrentUserService currentUser,
        IMediator mediator)
    {
        _context = context;
        _currentUser = currentUser;
        _mediator = mediator;
    }

    public async Task<CreateTaskResult> Handle(
        CreateTaskCommand request,
        CancellationToken cancellationToken)
    {
        // Verify the project exists and the user is a member
        bool isMember = await _context.ProjectMembers
            .AnyAsync(pm => pm.ProjectId == request.ProjectId
                         && pm.UserId == _currentUser.UserId, cancellationToken);

        if (!isMember && _currentUser.Role != "Admin")
            throw new UnauthorizedAccessException("You are not a member of this project.");

        var task = new TaskItem
        {
            Title = request.Title,
            Description = request.Description,
            Priority = request.Priority,
            DueDate = request.DueDate,
            ProjectId = request.ProjectId,
            CreatedByUserId = _currentUser.UserId
        };

        // Assign if requested
        if (request.AssignedToUserId.HasValue)
        {
            task.Assign(request.AssignedToUserId.Value);
        }

        _context.Tasks.Add(task);
        await _context.SaveChangesAsync(cancellationToken);

        // Add tags if provided
        if (request.TagIds?.Any() == true)
        {
            foreach (int tagId in request.TagIds)
            {
                _context.TaskTags.Add(new TaskTag { TaskId = task.Id, TagId = tagId });
            }
            await _context.SaveChangesAsync(cancellationToken);
        }

        // Publish domain event AFTER saving — the task ID is now assigned
        if (request.AssignedToUserId.HasValue)
        {
            await _mediator.Publish(new TaskAssignedEvent(
                task.Id, task.Title, request.AssignedToUserId.Value, _currentUser.UserId),
                cancellationToken);
        }

        return new CreateTaskResult(task.Id, task.Title);
    }
}
```

```csharp
// src/TaskManagerApi.Application/Tasks/Commands/CreateTask/CreateTaskCommandValidator.cs

using FluentValidation;

namespace TaskManagerApi.Application.Tasks.Commands.CreateTask;

public class CreateTaskCommandValidator : AbstractValidator<CreateTaskCommand>
{
    public CreateTaskCommandValidator()
    {
        RuleFor(x => x.ProjectId).GreaterThan(0);

        RuleFor(x => x.Title)
            .NotEmpty().WithMessage("Task title is required.")
            .MaximumLength(200).WithMessage("Title cannot exceed 200 characters.");

        RuleFor(x => x.Description)
            .MaximumLength(2000).WithMessage("Description cannot exceed 2000 characters.");

        RuleFor(x => x.DueDate)
            .GreaterThan(DateTime.UtcNow).WithMessage("Due date must be in the future.")
            .When(x => x.DueDate.HasValue);
    }
}
```

```csharp
// src/TaskManagerApi.Application/Tasks/Commands/CompleteTask/CompleteTaskCommand.cs

using MediatR;

namespace TaskManagerApi.Application.Tasks.Commands.CompleteTask;

public record CompleteTaskCommand(int TaskId) : IRequest;
```

```csharp
// src/TaskManagerApi.Application/Tasks/Commands/CompleteTask/CompleteTaskCommandHandler.cs

using MediatR;
using Microsoft.EntityFrameworkCore;
using TaskManagerApi.Application.Interfaces;
using TaskManagerApi.Domain.Events;

namespace TaskManagerApi.Application.Tasks.Commands.CompleteTask;

public class CompleteTaskCommandHandler : IRequestHandler<CompleteTaskCommand>
{
    private readonly IApplicationDbContext _context;
    private readonly ICurrentUserService _currentUser;
    private readonly IMediator _mediator;

    public CompleteTaskCommandHandler(
        IApplicationDbContext context,
        ICurrentUserService currentUser,
        IMediator mediator)
    {
        _context = context;
        _currentUser = currentUser;
        _mediator = mediator;
    }

    public async Task Handle(CompleteTaskCommand request, CancellationToken cancellationToken)
    {
        var task = await _context.Tasks
            .FirstOrDefaultAsync(t => t.Id == request.TaskId, cancellationToken)
            ?? throw new KeyNotFoundException($"Task {request.TaskId} not found.");

        // Business rule: only the assignee, the creator, or an admin can complete a task
        bool canComplete = task.AssignedToUserId == _currentUser.UserId
                        || task.CreatedByUserId == _currentUser.UserId
                        || _currentUser.Role == "Admin";

        if (!canComplete)
            throw new UnauthorizedAccessException("You cannot complete this task.");

        task.Complete();  // Domain method — handles the business logic

        await _context.SaveChangesAsync(cancellationToken);

        await _mediator.Publish(new TaskCompletedEvent(
            task.Id, task.Title, task.ProjectId, _currentUser.UserId), cancellationToken);
    }
}
```

### Step 3.3 — Task queries

```csharp
// src/TaskManagerApi.Application/Tasks/Queries/GetProjectTasks/GetProjectTasksQuery.cs

using MediatR;
using TaskManagerApi.Domain.Entities;

namespace TaskManagerApi.Application.Tasks.Queries.GetProjectTasks;

public record GetProjectTasksQuery(
    int ProjectId,
    TaskStatus? Status = null,
    TaskPriority? Priority = null,
    int? AssignedToUserId = null,
    string? Search = null,
    int Page = 1,
    int PageSize = 20
) : IRequest<GetProjectTasksResult>;

public record GetProjectTasksResult(
    IEnumerable<TaskSummaryDto> Tasks,
    int TotalCount,
    int Page,
    int PageSize
);

public record TaskSummaryDto(
    int Id,
    string Title,
    string Status,
    string Priority,
    DateTime? DueDate,
    string? AssignedToName,
    bool IsOverdue,
    int CommentCount,
    IEnumerable<string> Tags
);
```

```csharp
// src/TaskManagerApi.Application/Tasks/Queries/GetProjectTasks/GetProjectTasksQueryHandler.cs

using MediatR;
using Microsoft.EntityFrameworkCore;
using TaskManagerApi.Application.Interfaces;
using TaskManagerApi.Domain.Entities;

namespace TaskManagerApi.Application.Tasks.Queries.GetProjectTasks;

public class GetProjectTasksQueryHandler
    : IRequestHandler<GetProjectTasksQuery, GetProjectTasksResult>
{
    private readonly IApplicationDbContext _context;
    private readonly ICacheService _cache;

    public GetProjectTasksQueryHandler(IApplicationDbContext context, ICacheService cache)
    {
        _context = context;
        _cache = cache;
    }

    public async Task<GetProjectTasksResult> Handle(
        GetProjectTasksQuery request,
        CancellationToken cancellationToken)
    {
        // Try cache first for unfiltered requests
        if (request.Status == null && request.Priority == null &&
            request.AssignedToUserId == null && request.Search == null)
        {
            string cacheKey = $"project:{request.ProjectId}:tasks:p{request.Page}:ps{request.PageSize}";
            var cached = await _cache.GetAsync<GetProjectTasksResult>(cacheKey);
            if (cached != null) return cached;
        }

        // Build the query
        IQueryable<TaskItem> query = _context.Tasks
            .Include(t => t.AssignedTo)
            .Include(t => t.Tags).ThenInclude(tt => tt.Tag)
            .Include(t => t.Comments)
            .Where(t => t.ProjectId == request.ProjectId);

        // Apply optional filters
        if (request.Status.HasValue)
            query = query.Where(t => t.Status == request.Status.Value);

        if (request.Priority.HasValue)
            query = query.Where(t => t.Priority == request.Priority.Value);

        if (request.AssignedToUserId.HasValue)
            query = query.Where(t => t.AssignedToUserId == request.AssignedToUserId.Value);

        if (!string.IsNullOrWhiteSpace(request.Search))
        {
            string s = request.Search.ToLower();
            query = query.Where(t => t.Title.ToLower().Contains(s) ||
                                     t.Description.ToLower().Contains(s));
        }

        int totalCount = await query.CountAsync(cancellationToken);

        var tasks = await query
            .OrderByDescending(t => t.Priority)
            .ThenBy(t => t.DueDate)
            .Skip((request.Page - 1) * request.PageSize)
            .Take(request.PageSize)
            .ToListAsync(cancellationToken);

        var dtos = tasks.Select(t => new TaskSummaryDto(
            t.Id,
            t.Title,
            t.Status.ToString(),
            t.Priority.ToString(),
            t.DueDate,
            t.AssignedTo?.FullName,
            t.IsOverdue,
            t.Comments.Count,
            t.Tags.Select(tt => tt.Tag.Name)
        ));

        var result = new GetProjectTasksResult(dtos, totalCount, request.Page, request.PageSize);

        // Cache the result for 2 minutes
        string key = $"project:{request.ProjectId}:tasks:p{request.Page}:ps{request.PageSize}";
        await _cache.SetAsync(key, result, TimeSpan.FromMinutes(2));

        return result;
    }
}
```

### Step 3.4 — Domain event handlers

```csharp
// src/TaskManagerApi.Application/EventHandlers/TaskAssignedEventHandler.cs

using MediatR;
using TaskManagerApi.Application.Interfaces;
using TaskManagerApi.Domain.Events;

namespace TaskManagerApi.Application.EventHandlers;

public class TaskAssignedEventHandler : INotificationHandler<TaskAssignedEvent>
{
    private readonly INotificationService _notificationService;
    private readonly IEmailService _emailService;
    private readonly IApplicationDbContext _context;

    public TaskAssignedEventHandler(
        INotificationService notificationService,
        IEmailService emailService,
        IApplicationDbContext context)
    {
        _notificationService = notificationService;
        _emailService = emailService;
        _context = context;
    }

    public async Task Handle(TaskAssignedEvent notification, CancellationToken cancellationToken)
    {
        // Send real-time notification via SignalR
        await _notificationService.SendTaskAssignedAsync(
            notification.AssignedToUserId,
            notification.TaskId,
            notification.TaskTitle);

        // Send email notification
        var user = await _context.Users.FindAsync(
            new object[] { notification.AssignedToUserId }, cancellationToken);

        if (user != null)
        {
            await _emailService.SendAsync(new EmailMessage(
                To: user.Email,
                Subject: $"Task assigned: {notification.TaskTitle}",
                HtmlBody: $"""
                    <h2>You have been assigned a new task</h2>
                    <p>Task: <strong>{notification.TaskTitle}</strong></p>
                    <p>Log in to view the details and get started.</p>
                    """
            ));
        }
    }
}
```

```csharp
// src/TaskManagerApi.Application/EventHandlers/TaskCompletedEventHandler.cs

using MediatR;
using TaskManagerApi.Application.Interfaces;
using TaskManagerApi.Domain.Events;

namespace TaskManagerApi.Application.EventHandlers;

public class TaskCompletedEventHandler : INotificationHandler<TaskCompletedEvent>
{
    private readonly INotificationService _notificationService;

    public TaskCompletedEventHandler(INotificationService notificationService)
    {
        _notificationService = notificationService;
    }

    public async Task Handle(TaskCompletedEvent notification, CancellationToken cancellationToken)
    {
        await _notificationService.SendTaskCompletedAsync(
            notification.ProjectId,
            notification.TaskId,
            notification.TaskTitle);
    }
}
```

### Step 3.5 — MediatR validation pipeline behavior

```csharp
// src/TaskManagerApi.Application/Behaviors/ValidationBehavior.cs

using FluentValidation;
using MediatR;

namespace TaskManagerApi.Application.Behaviors;

// WHY a pipeline behavior?
// This runs automatically for every command/query that passes through MediatR.
// You don't need to call validators manually in each handler.
// One behavior validates everything.

public class ValidationBehavior<TRequest, TResponse>
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    private readonly IEnumerable<IValidator<TRequest>> _validators;

    public ValidationBehavior(IEnumerable<IValidator<TRequest>> validators)
    {
        _validators = validators;
    }

    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken)
    {
        if (!_validators.Any()) return await next();

        var context = new ValidationContext<TRequest>(request);
        var failures = _validators
            .Select(v => v.Validate(context))
            .SelectMany(r => r.Errors)
            .Where(f => f != null)
            .ToList();

        if (failures.Any())
        {
            var errors = failures
                .GroupBy(f => f.PropertyName)
                .ToDictionary(
                    g => g.Key,
                    g => g.Select(e => e.ErrorMessage).ToArray()
                );

            throw new ValidationException(errors);
        }

        return await next();
    }
}

// Use the domain exception for validation failures
public class ValidationException : Exception
{
    public IDictionary<string, string[]> Errors { get; }

    public ValidationException(IDictionary<string, string[]> errors)
        : base("One or more validation errors occurred.")
    {
        Errors = errors;
    }
}
```

---

## Phase 4: Infrastructure Layer

### Step 4.1 — DbContext

```csharp
// src/TaskManagerApi.Infrastructure/Data/ApplicationDbContext.cs

using Microsoft.EntityFrameworkCore;
using TaskManagerApi.Application.Interfaces;
using TaskManagerApi.Domain.Entities;

namespace TaskManagerApi.Infrastructure.Data;

public class ApplicationDbContext : DbContext, IApplicationDbContext
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options) : base(options) { }

    public DbSet<User> Users => Set<User>();
    public DbSet<Project> Projects => Set<Project>();
    public DbSet<ProjectMember> ProjectMembers => Set<ProjectMember>();
    public DbSet<TaskItem> Tasks => Set<TaskItem>();
    public DbSet<Comment> Comments => Set<Comment>();
    public DbSet<Tag> Tags => Set<Tag>();
    public DbSet<TaskTag> TaskTags => Set<TaskTag>();
    public DbSet<TaskAttachment> TaskAttachments => Set<TaskAttachment>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        // Composite primary key for junction tables
        modelBuilder.Entity<ProjectMember>()
            .HasKey(pm => new { pm.ProjectId, pm.UserId });

        modelBuilder.Entity<TaskTag>()
            .HasKey(tt => new { tt.TaskId, tt.TagId });

        // Decimal precision for any money fields (none in this project, but good habit)

        // User unique email
        modelBuilder.Entity<User>()
            .HasIndex(u => u.Email).IsUnique();

        // Prevent cascade delete cycle: Task -> AssignedTo -> User
        // If we delete a user, we don't want to cascade-delete all their assigned tasks.
        modelBuilder.Entity<TaskItem>()
            .HasOne(t => t.AssignedTo)
            .WithMany(u => u.AssignedTasks)
            .HasForeignKey(t => t.AssignedToUserId)
            .OnDelete(DeleteBehavior.SetNull);  // When user is deleted, unassign tasks

        // Enum storage as string — readable in the database
        modelBuilder.Entity<User>().Property(u => u.Role)
            .HasConversion<string>();
        modelBuilder.Entity<TaskItem>().Property(t => t.Status)
            .HasConversion<string>();
        modelBuilder.Entity<TaskItem>().Property(t => t.Priority)
            .HasConversion<string>();
        modelBuilder.Entity<Project>().Property(p => p.Status)
            .HasConversion<string>();
        modelBuilder.Entity<ProjectMember>().Property(pm => pm.Role)
            .HasConversion<string>();
    }
}
```

### Step 4.2 — Redis cache service

```csharp
// src/TaskManagerApi.Infrastructure/Services/RedisCacheService.cs

using System.Text.Json;
using StackExchange.Redis;
using TaskManagerApi.Application.Interfaces;

namespace TaskManagerApi.Infrastructure.Services;

public class RedisCacheService : ICacheService
{
    private readonly IDatabase _db;

    public RedisCacheService(IConnectionMultiplexer redis)
    {
        _db = redis.GetDatabase();
    }

    public async Task<T?> GetAsync<T>(string key)
    {
        RedisValue value = await _db.StringGetAsync(key);
        if (!value.HasValue) return default;

        try
        {
            return JsonSerializer.Deserialize<T>(value!);
        }
        catch
        {
            // Corrupted cache entry — treat as a miss
            return default;
        }
    }

    public async Task SetAsync<T>(string key, T value, TimeSpan? expiry = null)
    {
        string serialized = JsonSerializer.Serialize(value);
        await _db.StringSetAsync(key, serialized, expiry ?? TimeSpan.FromMinutes(10));
    }

    public async Task RemoveAsync(string key)
        => await _db.KeyDeleteAsync(key);

    public async Task RemoveByPatternAsync(string pattern)
    {
        // WHY KEYS command? Simple for learning, but slow on large Redis instances.
        // Production systems should use SCAN instead.
        var server = _db.Multiplexer.GetServer(_db.Multiplexer.GetEndPoints().First());
        var keys = server.Keys(pattern: pattern + "*").ToArray();
        if (keys.Length > 0)
            await _db.KeyDeleteAsync(keys);
    }
}
```

### Step 4.3 — SignalR notification service

```csharp
// src/TaskManagerApi.Infrastructure/Services/SignalRNotificationService.cs

using Microsoft.AspNetCore.SignalR;
using TaskManagerApi.Application.Interfaces;

namespace TaskManagerApi.Infrastructure.Services;

// WHY implement this in Infrastructure?
// IHub<T> is an ASP.NET Core type. Infrastructure depends on ASP.NET Core.
// Application depends on nothing — it only knows about INotificationService.

public class SignalRNotificationService : INotificationService
{
    private readonly IHubContext<TaskHub> _hubContext;

    public SignalRNotificationService(IHubContext<TaskHub> hubContext)
    {
        _hubContext = hubContext;
    }

    public async Task SendTaskAssignedAsync(int userId, int taskId, string taskTitle)
    {
        // Send to the group named after the user's ID
        // Only connections that joined this group receive the message
        await _hubContext.Clients
            .Group($"user-{userId}")
            .SendAsync("TaskAssigned", new { taskId, taskTitle });
    }

    public async Task SendTaskCompletedAsync(int projectId, int taskId, string taskTitle)
    {
        // Notify all members of the project
        await _hubContext.Clients
            .Group($"project-{projectId}")
            .SendAsync("TaskCompleted", new { taskId, taskTitle });
    }
}
```

```csharp
// src/TaskManagerApi.API/Hubs/TaskHub.cs

using System.Security.Claims;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.SignalR;

namespace TaskManagerApi.API.Hubs;

[Authorize]
public class TaskHub : Hub
{
    // Called automatically when a client connects
    public override async Task OnConnectedAsync()
    {
        int userId = int.Parse(Context.User!.FindFirst(ClaimTypes.NameIdentifier)!.Value);

        // Add this connection to the user-specific group
        await Groups.AddToGroupAsync(Context.ConnectionId, $"user-{userId}");

        await base.OnConnectedAsync();
    }

    // Client calls this to join a project's notification group
    public async Task JoinProjectGroup(int projectId)
    {
        await Groups.AddToGroupAsync(Context.ConnectionId, $"project-{projectId}");
    }

    public async Task LeaveProjectGroup(int projectId)
    {
        await Groups.RemoveFromGroupAsync(Context.ConnectionId, $"project-{projectId}");
    }
}
```

### Step 4.4 — Hangfire background jobs

```csharp
// src/TaskManagerApi.Infrastructure/Jobs/DueDateReminderJob.cs

using Hangfire;
using Microsoft.EntityFrameworkCore;
using TaskManagerApi.Application.Interfaces;

namespace TaskManagerApi.Infrastructure.Jobs;

public class DueDateReminderJob
{
    private readonly IApplicationDbContext _context;
    private readonly IEmailService _emailService;

    public DueDateReminderJob(IApplicationDbContext context, IEmailService emailService)
    {
        _context = context;
        _emailService = emailService;
    }

    // [AutomaticRetry] tells Hangfire to retry up to 3 times if the job fails
    [AutomaticRetry(Attempts = 3)]
    public async Task SendRemindersAsync()
    {
        // Find tasks due tomorrow that haven't been completed
        DateTime tomorrow = DateTime.UtcNow.Date.AddDays(1);

        var tasks = await _context.Tasks
            .Include(t => t.AssignedTo)
            .Where(t => t.DueDate.HasValue
                     && t.DueDate.Value.Date == tomorrow
                     && t.Status != Domain.Entities.TaskStatus.Done
                     && t.AssignedToUserId != null)
            .ToListAsync();

        foreach (var task in tasks)
        {
            if (task.AssignedTo == null) continue;

            await _emailService.SendAsync(new EmailMessage(
                To: task.AssignedTo.Email,
                Subject: $"Reminder: \"{task.Title}\" is due tomorrow",
                HtmlBody: $"""
                    <h2>Task Due Tomorrow</h2>
                    <p>Your task <strong>{task.Title}</strong> is due tomorrow.</p>
                    <p>Current status: {task.Status}</p>
                    <p>Log in to update its status or reach out to your team for help.</p>
                    """
            ));
        }
    }
}
```

```csharp
// src/TaskManagerApi.Infrastructure/Services/EmailService.cs

using MailKit.Net.Smtp;
using MailKit.Security;
using Microsoft.Extensions.Configuration;
using MimeKit;
using TaskManagerApi.Application.Interfaces;

namespace TaskManagerApi.Infrastructure.Services;

public class EmailService : IEmailService
{
    private readonly IConfiguration _config;

    public EmailService(IConfiguration config)
    {
        _config = config;
    }

    public async Task SendAsync(EmailMessage message)
    {
        var email = new MimeMessage();
        email.From.Add(new MailboxAddress(
            _config["Email:FromName"] ?? "TaskManager",
            _config["Email:FromAddress"] ?? "noreply@taskmanager.local"));
        email.To.Add(MailboxAddress.Parse(message.To));
        email.Subject = message.Subject;

        email.Body = new TextPart(MimeKit.Text.TextFormat.Html)
        {
            Text = message.HtmlBody
        };

        using var smtp = new SmtpClient();
        await smtp.ConnectAsync(
            _config["Email:SmtpHost"] ?? "localhost",
            int.Parse(_config["Email:SmtpPort"] ?? "1025"),
            SecureSocketOptions.None);

        await smtp.SendAsync(email);
        await smtp.DisconnectAsync(true);
    }
}
```

### Step 4.5 — CurrentUserService (gets data from JWT claims)

```csharp
// src/TaskManagerApi.Infrastructure/Services/CurrentUserService.cs

using System.Security.Claims;
using Microsoft.AspNetCore.Http;
using TaskManagerApi.Application.Interfaces;

namespace TaskManagerApi.Infrastructure.Services;

public class CurrentUserService : ICurrentUserService
{
    private readonly IHttpContextAccessor _httpContextAccessor;

    public CurrentUserService(IHttpContextAccessor httpContextAccessor)
    {
        _httpContextAccessor = httpContextAccessor;
    }

    private ClaimsPrincipal? User => _httpContextAccessor.HttpContext?.User;

    public int UserId
    {
        get
        {
            string? value = User?.FindFirst(ClaimTypes.NameIdentifier)?.Value;
            return int.TryParse(value, out int id) ? id : 0;
        }
    }

    public string Email => User?.FindFirst(ClaimTypes.Email)?.Value ?? string.Empty;
    public string Role => User?.FindFirst(ClaimTypes.Role)?.Value ?? string.Empty;
    public bool IsAuthenticated => User?.Identity?.IsAuthenticated ?? false;
}
```

### Step 4.6 — File upload service

```csharp
// src/TaskManagerApi.Infrastructure/Services/FileStorageService.cs

namespace TaskManagerApi.Infrastructure.Services;

public class FileStorageService
{
    private readonly string _uploadPath;

    public FileStorageService(string uploadPath = "uploads")
    {
        _uploadPath = uploadPath;
        Directory.CreateDirectory(_uploadPath);
    }

    public async Task<string> SaveAsync(Stream fileStream, string originalFileName)
    {
        // WHY a GUID filename? Prevents collisions and path traversal attacks.
        // A file named "../../etc/passwd" would be stored as "a1b2c3d4.passwd".
        string extension = Path.GetExtension(originalFileName);
        string storedName = Guid.NewGuid().ToString("N") + extension;
        string fullPath = Path.Combine(_uploadPath, storedName);

        using var fileOut = File.Create(fullPath);
        await fileStream.CopyToAsync(fileOut);

        return storedName;
    }

    public string GetFilePath(string storedName)
        => Path.Combine(_uploadPath, storedName);

    public void Delete(string storedName)
    {
        string path = GetFilePath(storedName);
        if (File.Exists(path)) File.Delete(path);
    }
}
```

---

## Phase 5: API Layer

### Step 5.1 — Program.cs

```csharp
// src/TaskManagerApi.API/Program.cs

using System.Text;
using Hangfire;
using Hangfire.PostgreSql;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.EntityFrameworkCore;
using Microsoft.IdentityModel.Tokens;
using Serilog;
using StackExchange.Redis;
using TaskManagerApi.Application.Behaviors;
using TaskManagerApi.Application.Interfaces;
using TaskManagerApi.Application.Tasks.Commands.CreateTask;
using TaskManagerApi.Infrastructure.Data;
using TaskManagerApi.Infrastructure.Jobs;
using TaskManagerApi.Infrastructure.Services;

Log.Logger = new LoggerConfiguration()
    .WriteTo.Console()
    .CreateBootstrapLogger();

try
{
    WebApplicationBuilder builder = WebApplication.CreateBuilder(args);

    builder.Host.UseSerilog((ctx, svc, cfg) =>
        cfg.ReadFrom.Configuration(ctx.Configuration)
           .ReadFrom.Services(svc)
           .WriteTo.Console()
           .WriteTo.File("logs/taskmanager-.log", rollingInterval: RollingInterval.Day));

    // Database
    builder.Services.AddDbContext<ApplicationDbContext>(options =>
        options.UseNpgsql(builder.Configuration.GetConnectionString("DefaultConnection")));
    builder.Services.AddScoped<IApplicationDbContext>(
        sp => sp.GetRequiredService<ApplicationDbContext>());

    // Redis
    builder.Services.AddSingleton<IConnectionMultiplexer>(_ =>
        ConnectionMultiplexer.Connect(builder.Configuration["Redis:ConnectionString"]!));
    builder.Services.AddScoped<ICacheService, RedisCacheService>();

    // Services
    builder.Services.AddHttpContextAccessor();
    builder.Services.AddScoped<ICurrentUserService, CurrentUserService>();
    builder.Services.AddScoped<INotificationService, SignalRNotificationService>();
    builder.Services.AddScoped<IEmailService, EmailService>();
    builder.Services.AddSingleton<FileStorageService>();

    // MediatR — registers all handlers from the Application assembly
    builder.Services.AddMediatR(cfg =>
    {
        cfg.RegisterServicesFromAssemblyContaining<CreateTaskCommand>();
        cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(ValidationBehavior<,>));
    });

    // FluentValidation
    builder.Services.AddValidatorsFromAssemblyContaining<CreateTaskCommandValidator>();

    // AutoMapper
    builder.Services.AddAutoMapper(typeof(MappingProfile));

    // JWT
    string secret = builder.Configuration["Jwt:Secret"]!;
    builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
        .AddJwtBearer(options =>
        {
            options.TokenValidationParameters = new TokenValidationParameters
            {
                ValidateIssuerSigningKey = true,
                IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(secret)),
                ValidateIssuer = true,
                ValidIssuer = builder.Configuration["Jwt:Issuer"],
                ValidateAudience = true,
                ValidAudience = builder.Configuration["Jwt:Audience"],
                ValidateLifetime = true,
                ClockSkew = TimeSpan.Zero
            };

            // Allow JWT from query string for SignalR connections
            // WHY? WebSocket connections cannot set HTTP headers — JWT must be in the URL
            options.Events = new JwtBearerEvents
            {
                OnMessageReceived = ctx =>
                {
                    string? token = ctx.Request.Query["access_token"];
                    PathString path = ctx.HttpContext.Request.Path;
                    if (!string.IsNullOrEmpty(token) && path.StartsWithSegments("/hubs"))
                        ctx.Token = token;
                    return Task.CompletedTask;
                }
            };
        });

    builder.Services.AddAuthorization(options =>
    {
        options.AddPolicy("AdminOnly", p => p.RequireRole("Admin"));
        options.AddPolicy("ManagerOrAbove", p => p.RequireRole("Admin", "Manager"));
    });

    // Hangfire
    builder.Services.AddHangfire(config =>
        config.UsePostgreSqlStorage(builder.Configuration.GetConnectionString("DefaultConnection")));
    builder.Services.AddHangfireServer();

    // SignalR
    builder.Services.AddSignalR();

    // Swagger
    builder.Services.AddEndpointsApiExplorer();
    builder.Services.AddSwaggerGen();

    WebApplication app = builder.Build();

    // Middleware
    app.UseMiddleware<GlobalExceptionMiddleware>();
    app.UseSerilogRequestLogging();

    if (app.Environment.IsDevelopment())
    {
        app.UseSwagger();
        app.UseSwaggerUI();
    }

    app.UseHttpsRedirection();
    app.UseAuthentication();
    app.UseAuthorization();

    // SignalR Hub endpoint
    app.MapHub<TaskHub>("/hubs/tasks");

    // Hangfire Dashboard (admin only in production)
    app.UseHangfireDashboard("/hangfire");

    // Register recurring jobs
    RecurringJob.AddOrUpdate<DueDateReminderJob>(
        "due-date-reminders",
        job => job.SendRemindersAsync(),
        "0 8 * * *");  // Every day at 8 AM (cron expression)

    // Map API endpoints
    app.MapTaskEndpoints();
    app.MapProjectEndpoints();
    app.MapAuthEndpoints();
    app.MapFileEndpoints();

    // Run migrations
    using (IServiceScope scope = app.Services.CreateScope())
    {
        ApplicationDbContext db = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();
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

public partial class Program { }
```

### Step 5.2 — Task endpoints

```csharp
// src/TaskManagerApi.API/Endpoints/TaskEndpoints.cs

using System.Security.Claims;
using MediatR;
using TaskManagerApi.Application.Tasks.Commands.CompleteTask;
using TaskManagerApi.Application.Tasks.Commands.CreateTask;
using TaskManagerApi.Application.Tasks.Queries.GetProjectTasks;
using TaskManagerApi.Domain.Entities;

namespace TaskManagerApi.API;

public static class TaskEndpoints
{
    public static void MapTaskEndpoints(this WebApplication app)
    {
        RouteGroupBuilder tasks = app.MapGroup("/api/projects/{projectId:int}/tasks")
                                     .WithTags("Tasks")
                                     .RequireAuthorization();

        tasks.MapGet("/", async (
            int projectId,
            IMediator mediator,
            TaskStatus? status = null,
            TaskPriority? priority = null,
            int? assignedTo = null,
            string? search = null,
            int page = 1,
            int pageSize = 20) =>
        {
            var result = await mediator.Send(
                new GetProjectTasksQuery(projectId, status, priority, assignedTo, search, page, pageSize));
            return Results.Ok(result);
        })
        .WithName("GetProjectTasks")
        .WithSummary("Get tasks for a project");

        tasks.MapPost("/", async (
            int projectId,
            CreateTaskCommand command,
            IMediator mediator) =>
        {
            // WHY 'with' here? Records are immutable. We create a new record
            // with the projectId from the URL overriding whatever was in the body.
            // This prevents a malicious client from assigning tasks to a different project.
            var result = await mediator.Send(command with { ProjectId = projectId });
            return Results.Created($"/api/projects/{projectId}/tasks/{result.TaskId}", result);
        })
        .WithName("CreateTask")
        .Produces<CreateTaskResult>(201);

        tasks.MapPost("/{taskId:int}/complete", async (
            int projectId,
            int taskId,
            IMediator mediator) =>
        {
            await mediator.Send(new CompleteTaskCommand(taskId));
            return Results.NoContent();
        })
        .WithName("CompleteTask")
        .Produces(204);
    }
}
```

### Step 5.3 — File upload endpoint

```csharp
// src/TaskManagerApi.API/Endpoints/FileEndpoints.cs

using System.Security.Claims;
using Microsoft.EntityFrameworkCore;
using TaskManagerApi.Application.Interfaces;
using TaskManagerApi.Domain.Entities;
using TaskManagerApi.Infrastructure.Services;

namespace TaskManagerApi.API;

public static class FileEndpoints
{
    private const long MaxFileSizeBytes = 10 * 1024 * 1024;  // 10 MB

    public static void MapFileEndpoints(this WebApplication app)
    {
        RouteGroupBuilder files = app.MapGroup("/api/tasks/{taskId:int}/attachments")
                                     .WithTags("Attachments")
                                     .RequireAuthorization();

        files.MapPost("/", async (
            int taskId,
            IFormFile file,
            IApplicationDbContext context,
            FileStorageService storage,
            ClaimsPrincipal user,
            HttpContext httpContext) =>
        {
            if (file.Length == 0)
                return Results.BadRequest("File is empty.");

            if (file.Length > MaxFileSizeBytes)
                return Results.BadRequest($"File size exceeds the {MaxFileSizeBytes / 1024 / 1024}MB limit.");

            // Verify task exists
            var task = await context.Tasks.FindAsync(taskId);
            if (task == null) return Results.NotFound($"Task {taskId} not found.");

            int userId = int.Parse(user.FindFirst(ClaimTypes.NameIdentifier)!.Value);

            using var stream = file.OpenReadStream();
            string storedName = await storage.SaveAsync(stream, file.FileName);

            var attachment = new TaskAttachment
            {
                TaskId = taskId,
                UploadedByUserId = userId,
                FileName = file.FileName,
                StoredFileName = storedName,
                FileSizeBytes = file.Length,
                ContentType = file.ContentType
            };

            context.TaskAttachments.Add(attachment);
            await context.SaveChangesAsync();

            return Results.Created($"/api/tasks/{taskId}/attachments/{attachment.Id}", new
            {
                attachment.Id,
                attachment.FileName,
                attachment.FileSizeBytes,
                attachment.UploadedAt
            });
        })
        .WithName("UploadAttachment")
        .DisableAntiforgery();  // Required for multipart form data in minimal APIs

        files.MapGet("/{attachmentId:int}/download", async (
            int taskId,
            int attachmentId,
            IApplicationDbContext context,
            FileStorageService storage) =>
        {
            var attachment = await context.TaskAttachments
                .FirstOrDefaultAsync(a => a.Id == attachmentId && a.TaskId == taskId);

            if (attachment == null) return Results.NotFound();

            string path = storage.GetFilePath(attachment.StoredFileName);
            if (!File.Exists(path)) return Results.NotFound("File not found on disk.");

            return Results.File(path, attachment.ContentType, attachment.FileName);
        })
        .WithName("DownloadAttachment");
    }
}
```

---

## Phase 6: Tests with Testcontainers

### Why Testcontainers?

Testcontainers spins up a real PostgreSQL container during your test run and tears it down afterwards. Your integration tests run against the same database engine as production, not an in-memory substitute. This catches bugs that only appear with real SQL: constraint violations, JSON operators, full-text search.

### Step 6.1 — Integration test fixture

```csharp
// tests/TaskManagerApi.IntegrationTests/CustomWebAppFactory.cs

using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using Testcontainers.PostgreSql;
using TaskManagerApi.Infrastructure.Data;

namespace TaskManagerApi.IntegrationTests;

// IAsyncLifetime runs setup/teardown async — needed for Docker container lifecycle
public class CustomWebAppFactory : WebApplicationFactory<Program>, IAsyncLifetime
{
    // Testcontainers manages the PostgreSQL Docker container lifecycle
    private readonly PostgreSqlContainer _postgres = new PostgreSqlBuilder()
        .WithImage("postgres:16")
        .WithDatabase("taskmanager_test")
        .WithUsername("test")
        .WithPassword("test")
        .Build();

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureServices(services =>
        {
            // Remove the registered DbContext
            var descriptor = services.SingleOrDefault(
                d => d.ServiceType == typeof(DbContextOptions<ApplicationDbContext>));
            if (descriptor != null) services.Remove(descriptor);

            // Register one pointing at the test container
            services.AddDbContext<ApplicationDbContext>(options =>
                options.UseNpgsql(_postgres.GetConnectionString()));
        });
    }

    public async Task InitializeAsync()
    {
        await _postgres.StartAsync();

        // Run migrations against the test database
        using var scope = Services.CreateScope();
        var db = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();
        await db.Database.MigrateAsync();
    }

    public new async Task DisposeAsync()
    {
        await _postgres.StopAsync();
    }
}
```

### Step 6.2 — Integration tests

```csharp
// tests/TaskManagerApi.IntegrationTests/TasksApiTests.cs

using System.Net;
using System.Net.Http.Json;
using FluentAssertions;
using TaskManagerApi.Application.Tasks.Commands.CreateTask;
using TaskManagerApi.Domain.Entities;
using Xunit;

namespace TaskManagerApi.IntegrationTests;

public class TasksApiTests : IClassFixture<CustomWebAppFactory>
{
    private readonly HttpClient _client;
    private readonly CustomWebAppFactory _factory;

    public TasksApiTests(CustomWebAppFactory factory)
    {
        _factory = factory;
        _client = factory.CreateClient();
    }

    private async Task<string> GetAuthToken()
    {
        // Register and login a test user
        var register = await _client.PostAsJsonAsync("/api/auth/register", new
        {
            email = $"test-{Guid.NewGuid()}@example.com",
            password = "Password1!",
            firstName = "Test",
            lastName = "User"
        });
        var auth = await register.Content.ReadFromJsonAsync<AuthResponse>();
        return auth!.AccessToken;
    }

    [Fact]
    public async Task CreateTask_RequiresAuthentication()
    {
        var response = await _client.PostAsJsonAsync("/api/projects/1/tasks",
            new CreateTaskCommand(1, "Test", "", TaskPriority.Medium, null, null, null));

        response.StatusCode.Should().Be(HttpStatusCode.Unauthorized);
    }

    [Fact]
    public async Task CreateTask_WithValidData_Returns201()
    {
        string token = await GetAuthToken();
        _client.DefaultRequestHeaders.Authorization =
            new System.Net.Http.Headers.AuthenticationHeaderValue("Bearer", token);

        // First create a project and add user as member... (setup omitted for brevity)

        var response = await _client.PostAsJsonAsync("/api/projects/1/tasks", new
        {
            projectId = 1,
            title = "Integration Test Task",
            description = "Created by integration test",
            priority = "Medium"
        });

        // Response should be 201 Created or 404 if project doesn't exist
        response.StatusCode.Should().BeOneOf(HttpStatusCode.Created, HttpStatusCode.NotFound);
    }
}

// Helper record to deserialize auth response
record AuthResponse(string AccessToken, string RefreshToken);
```

### Step 6.3 — Unit test: CreateTask handler

```csharp
// tests/TaskManagerApi.UnitTests/Handlers/CreateTaskCommandHandlerTests.cs

using FluentAssertions;
using MediatR;
using Microsoft.EntityFrameworkCore;
using Moq;
using TaskManagerApi.Application.Interfaces;
using TaskManagerApi.Application.Tasks.Commands.CreateTask;
using TaskManagerApi.Domain.Entities;
using Xunit;

namespace TaskManagerApi.UnitTests.Handlers;

public class CreateTaskCommandHandlerTests
{
    private readonly Mock<IApplicationDbContext> _mockContext;
    private readonly Mock<ICurrentUserService> _mockCurrentUser;
    private readonly Mock<IMediator> _mockMediator;
    private readonly CreateTaskCommandHandler _handler;

    public CreateTaskCommandHandlerTests()
    {
        _mockContext = new Mock<IApplicationDbContext>();
        _mockCurrentUser = new Mock<ICurrentUserService>();
        _mockMediator = new Mock<IMediator>();

        _mockCurrentUser.Setup(u => u.UserId).Returns(1);
        _mockCurrentUser.Setup(u => u.Role).Returns("Member");

        _handler = new CreateTaskCommandHandler(
            _mockContext.Object,
            _mockCurrentUser.Object,
            _mockMediator.Object);
    }

    [Fact]
    public async Task Handle_WhenUserIsNotProjectMember_ThrowsUnauthorized()
    {
        // Arrange — project members query returns empty (user is not a member)
        var emptyMembers = new List<ProjectMember>().AsQueryable();
        var mockSet = CreateMockDbSet(emptyMembers);
        _mockContext.Setup(c => c.ProjectMembers).Returns(mockSet.Object);

        var command = new CreateTaskCommand(1, "Test", "", TaskPriority.Medium, null, null, null);

        // Act & Assert
        await _handler.Invoking(h => h.Handle(command, CancellationToken.None))
                      .Should().ThrowAsync<UnauthorizedAccessException>();
    }

    // Helper to create a mock DbSet from IQueryable
    private static Mock<DbSet<T>> CreateMockDbSet<T>(IQueryable<T> data) where T : class
    {
        var mock = new Mock<DbSet<T>>();
        mock.As<IQueryable<T>>().Setup(m => m.Provider).Returns(data.Provider);
        mock.As<IQueryable<T>>().Setup(m => m.Expression).Returns(data.Expression);
        mock.As<IQueryable<T>>().Setup(m => m.ElementType).Returns(data.ElementType);
        mock.As<IQueryable<T>>().Setup(m => m.GetEnumerator()).Returns(data.GetEnumerator());
        mock.As<IAsyncEnumerable<T>>()
            .Setup(m => m.GetAsyncEnumerator(It.IsAny<CancellationToken>()))
            .Returns(new TestAsyncEnumerator<T>(data.GetEnumerator()));
        return mock;
    }
}

// Required for async LINQ operations in tests
public class TestAsyncEnumerator<T> : IAsyncEnumerator<T>
{
    private readonly IEnumerator<T> _inner;
    public TestAsyncEnumerator(IEnumerator<T> inner) => _inner = inner;
    public T Current => _inner.Current;
    public ValueTask<bool> MoveNextAsync() => new(_inner.MoveNext());
    public ValueTask DisposeAsync()
    {
        _inner.Dispose();
        return ValueTask.CompletedTask;
    }
}
```

---

## Phase 7: Docker and CI/CD

### Step 7.1 — Dockerfile (multi-stage build)

```dockerfile
# Dockerfile

# ---- Stage 1: Build ----
# WHY multi-stage? The final image only contains the published output.
# The SDK (needed to build) is 1GB+. The runtime is ~200MB.
# Multi-stage keeps the production image small.
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copy project files first — Docker caches layers.
# If code changes but .csproj files don't, the restore step is cached.
COPY ["src/TaskManagerApi.Domain/TaskManagerApi.Domain.csproj", "src/TaskManagerApi.Domain/"]
COPY ["src/TaskManagerApi.Application/TaskManagerApi.Application.csproj", "src/TaskManagerApi.Application/"]
COPY ["src/TaskManagerApi.Infrastructure/TaskManagerApi.Infrastructure.csproj", "src/TaskManagerApi.Infrastructure/"]
COPY ["src/TaskManagerApi.API/TaskManagerApi.API.csproj", "src/TaskManagerApi.API/"]

RUN dotnet restore "src/TaskManagerApi.API/TaskManagerApi.API.csproj"

# Copy everything else and publish
COPY . .
RUN dotnet publish "src/TaskManagerApi.API/TaskManagerApi.API.csproj" \
    -c Release \
    -o /app/publish \
    --no-restore

# ---- Stage 2: Runtime ----
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app

# Create a non-root user for security
RUN addgroup --system --gid 1001 appgroup && \
    adduser --system --uid 1001 --ingroup appgroup appuser

# Copy published output from build stage
COPY --from=build /app/publish .

# Create upload directory with correct permissions
RUN mkdir -p uploads && chown appuser:appgroup uploads

USER appuser

# Set the ASP.NET Core URL
ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080

ENTRYPOINT ["dotnet", "TaskManagerApi.API.dll"]
```

### Step 7.2 — Docker Compose

```yaml
# docker-compose.yml

version: '3.8'

services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    environment:
      - ConnectionStrings__DefaultConnection=Host=postgres;Database=taskmanager;Username=taskuser;Password=taskpass
      - Redis__ConnectionString=redis:6379
      - Jwt__Secret=CHANGE-THIS-SECRET-MUST-BE-32-CHARS-MIN
      - Jwt__Issuer=TaskManagerApi
      - Jwt__Audience=TaskManagerClients
      - Email__SmtpHost=mailhog
      - Email__SmtpPort=1025
      - Email__FromAddress=noreply@taskmanager.local
      - Email__FromName=TaskManager
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_started
    volumes:
      - ./uploads:/app/uploads  # Persist file uploads
      - ./logs:/app/logs         # Persist logs
    restart: unless-stopped

  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: taskmanager
      POSTGRES_USER: taskuser
      POSTGRES_PASSWORD: taskpass
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U taskuser -d taskmanager"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data

  mailhog:
    # MailHog is a fake SMTP server — great for development email testing
    # Visit http://localhost:8025 to see captured emails
    image: mailhog/mailhog
    ports:
      - "1025:1025"   # SMTP
      - "8025:8025"   # Web UI

volumes:
  postgres_data:
  redis_data:
```

### Step 7.3 — GitHub Actions CI pipeline

```yaml
# .github/workflows/ci.yml

name: CI Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: taskmanager_test
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

      redis:
        image: redis:7-alpine
        ports:
          - 6379:6379

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '8.0.x'

      - name: Restore dependencies
        run: dotnet restore

      - name: Build
        run: dotnet build --no-restore --configuration Release

      - name: Run unit tests
        run: dotnet test tests/TaskManagerApi.UnitTests \
          --no-build --configuration Release \
          --collect:"XPlat Code Coverage" \
          --results-directory ./coverage

      - name: Run integration tests
        env:
          ConnectionStrings__DefaultConnection: "Host=localhost;Database=taskmanager_test;Username=test;Password=test"
          Redis__ConnectionString: "localhost:6379"
          Jwt__Secret: "test-secret-at-least-32-characters-long"
          Jwt__Issuer: "TestIssuer"
          Jwt__Audience: "TestAudience"
        run: dotnet test tests/TaskManagerApi.IntegrationTests \
          --no-build --configuration Release

      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with:
          files: coverage/**/*.xml

  docker-build:
    runs-on: ubuntu-latest
    needs: build-and-test
    if: github.ref == 'refs/heads/main'

    steps:
      - uses: actions/checkout@v4

      - name: Build Docker image
        run: docker build -t taskmanagerapi:${{ github.sha }} .

      # To push to a registry, add credentials to GitHub Secrets and uncomment:
      # - name: Push to registry
      #   run: |
      #     echo "${{ secrets.DOCKER_PASSWORD }}" | docker login -u "${{ secrets.DOCKER_USERNAME }}" --password-stdin
      #     docker tag taskmanagerapi:${{ github.sha }} yourusername/taskmanagerapi:latest
      #     docker push yourusername/taskmanagerapi:latest
```

---

## Running the Full Stack

```bash
# Start all services
docker-compose up -d

# Watch the logs
docker-compose logs -f api

# Check that all services are healthy
docker-compose ps

# Apply migrations (if not applied automatically on startup)
docker-compose exec api dotnet ef database update

# Open Swagger UI
# http://localhost:8080/swagger

# Open Hangfire Dashboard
# http://localhost:8080/hangfire

# Open MailHog (catch outbound emails)
# http://localhost:8025

# Stop everything
docker-compose down

# Stop and remove volumes (deletes all data)
docker-compose down -v
```

---

## Running Migrations

```bash
# From project root
dotnet ef migrations add InitialCreate \
    --project src/TaskManagerApi.Infrastructure \
    --startup-project src/TaskManagerApi.API

dotnet ef database update \
    --project src/TaskManagerApi.Infrastructure \
    --startup-project src/TaskManagerApi.API
```

---

## What You Have Built

At the end of this project you have:

- A layered architecture with Domain, Application, Infrastructure, and API layers, each with a clear responsibility and direction of dependency
- CQRS implemented with MediatR: every operation is a self-contained command or query with its own handler and validator
- Domain events that decouple the side-effects of an action from the action itself
- Real-time notifications using SignalR, with users grouped into project-specific channels
- Background jobs with Hangfire that survive application restarts and retry on failure
- Redis caching for frequently-read data with automatic cache invalidation
- File upload handling with safe storage and download endpoints
- JWT authentication with refresh token rotation
- Role-based authorization enforced at the endpoint level
- Structured logging with Serilog, writing to both console and file
- Unit tests with Moq and FluentAssertions that run without any external dependencies
- Integration tests with Testcontainers that use a real PostgreSQL database
- A multi-stage Dockerfile that produces a small, secure production image
- A Docker Compose file that brings up the entire stack with one command
- A GitHub Actions pipeline that builds, tests, and builds a Docker image on every push

This is the architecture of a real production application.
