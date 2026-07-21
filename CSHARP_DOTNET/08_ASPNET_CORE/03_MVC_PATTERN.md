# 03 — MVC: Model-View-Controller Pattern

## What You Will Learn
- What MVC is and why it exists
- Controllers, actions, and views (Razor)
- Routing: convention-based and attribute-based
- ViewBag, ViewData, and strongly-typed models
- Form handling and model binding
- Tag helpers in Razor views
- Layout pages and partial views
- Building a complete product catalog web application

---

## The Real-World Analogy: A Restaurant

The restaurant perfectly maps to MVC.

| Restaurant Role | MVC Component | Responsibility |
|-----------------|---------------|----------------|
| **Customer** (browser) | Browser/HTTP Client | Makes requests, receives responses |
| **Waiter** | Controller | Takes the order, coordinates the response |
| **Kitchen** | Model/Service | Prepares the actual data |
| **Menu/Plate presentation** | View (Razor) | How the data is displayed |

The waiter (controller) never cooks. The kitchen never talks to the customer directly. Each has a single, clear responsibility.

---

## Project Setup

```bash
dotnet new mvc -n ProductCatalog
cd ProductCatalog
dotnet run
```

This creates a project with:
```
ProductCatalog/
├── Controllers/           ← Controller classes
├── Models/                ← Data models
├── Views/                 ← Razor .cshtml files
│   ├── Home/              ← Views for HomeController
│   ├── Products/          ← Views for ProductsController
│   └── Shared/            ← Shared views (layout, partials)
│       ├── _Layout.cshtml ← Master page template
│       └── _ViewStart.cshtml
├── wwwroot/               ← Static files (CSS, JS, images)
└── Program.cs
```

---

## Controllers

A controller is a C# class that inherits from `Controller`. Public methods on a controller are **actions** — each action handles a specific HTTP request.

```csharp
// Controllers/HomeController.cs
using Microsoft.AspNetCore.Mvc;

// [Route("home")] — optional, shows the URL prefix this controller handles
public class HomeController : Controller
{
    // Action: GET /home/index (or just GET / with default routing)
    public IActionResult Index()
    {
        // Pass data to the view
        ViewBag.Message = "Welcome to the Product Catalog!";
        ViewBag.Year    = DateTime.Now.Year;
        return View();  // renders Views/Home/Index.cshtml
    }

    // Action: GET /home/about
    public IActionResult About()
    {
        return View();
    }

    // Action: GET /home/error
    public IActionResult Error()
    {
        return View("Error");  // explicit view name
    }
}
```

---

## Routing

### Convention-Based Routing (Default)

The default route pattern is `{controller}/{action}/{id?}`:

```
GET /products/index      → ProductsController.Index()
GET /products/details/5  → ProductsController.Details(5)
GET /home/about          → HomeController.About()
GET /                    → HomeController.Index()  (defaults)
```

This is configured in `Program.cs`:

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();

var app = builder.Build();
app.UseStaticFiles();
app.UseRouting();

// The default route pattern
app.MapControllerRoute(
    name:    "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");
//          ^ default controller  ^ default action  ^ optional id

app.Run();
```

### Attribute Routing

Attribute routing gives you explicit, readable control over URLs.

```csharp
[Route("products")]  // base URL prefix for this controller
public class ProductsController : Controller
{
    [HttpGet("")]           // GET /products
    public IActionResult Index() => View();

    [HttpGet("{id}")]       // GET /products/42
    public IActionResult Details(int id) => View();

    [HttpGet("category/{name}")]  // GET /products/category/electronics
    public IActionResult ByCategory(string name) => View();

    [HttpGet("search")]     // GET /products/search?q=keyboard
    public IActionResult Search(string q) => View();
}
```

---

## Models

Models are plain C# classes representing your data. They can include Data Annotation attributes for validation.

```csharp
// Models/Product.cs
using System.ComponentModel.DataAnnotations;

public class Product
{
    public int Id { get; set; }

    [Required(ErrorMessage = "Product name is required")]
    [StringLength(100, MinimumLength = 2)]
    [Display(Name = "Product Name")]  // label text in forms
    public string Name { get; set; } = "";

    [Required]
    [Range(0.01, 100000, ErrorMessage = "Price must be between $0.01 and $100,000")]
    [DataType(DataType.Currency)]
    public decimal Price { get; set; }

    [StringLength(500)]
    [Display(Name = "Product Description")]
    public string? Description { get; set; }

    [Required]
    [Display(Name = "Category")]
    public string Category { get; set; } = "";

    public bool IsAvailable { get; set; } = true;

    [Display(Name = "Created")]
    [DataType(DataType.Date)]
    public DateTime CreatedAt { get; set; } = DateTime.Now;
}
```

---

## Passing Data from Controller to View

You have three options. Use strongly-typed models (option 3) for production code.

### Option 1: ViewBag (dynamic, weakly typed)

```csharp
// Controller
public IActionResult Index()
{
    ViewBag.Title    = "All Products";    // set any property
    ViewBag.Count    = 42;
    ViewBag.Products = GetProducts();     // set a list
    return View();
}
```

```html
<!-- View -->
<h1>@ViewBag.Title</h1>
<p>Total: @ViewBag.Count</p>

@foreach (var p in ViewBag.Products)
{
    <p>@p.Name</p>
}
```

**Problem:** No IntelliSense, no compile-time type checking — typos cause runtime errors.

### Option 2: ViewData (dictionary, weakly typed)

```csharp
// Controller
ViewData["Title"] = "Products";
ViewData["Count"] = 42;
```

Same problem as ViewBag — avoid in production.

### Option 3: Strongly Typed Model (recommended)

```csharp
// Controller — passes the model to the view
public IActionResult Index()
{
    var products = _productService.GetAll();
    return View(products);  // pass the model as argument to View()
}

public IActionResult Details(int id)
{
    var product = _productService.GetById(id);
    if (product == null) return NotFound();
    return View(product);  // pass a single product
}
```

```html
<!-- Views/Products/Index.cshtml -->
<!-- @model declares the type — enables IntelliSense and type checking -->
@model IEnumerable<Product>

<h1>Products (@Model.Count())</h1>

@foreach (var product in Model)
{
    <div>
        <h3>@product.Name</h3>         <!-- IntelliSense knows product.Name exists -->
        <p>$@product.Price.ToString("N2")</p>
    </div>
}
```

---

## Razor Syntax

Razor is a templating language that mixes C# with HTML. The `@` symbol switches between HTML and C#.

```html
<!-- Views/Products/Details.cshtml -->
@model Product  <!-- declare the model type -->

<!-- @{ } block: multiple C# statements -->
@{
    ViewData["Title"] = Model.Name;           <!-- set the page title -->
    string badgeClass = Model.IsAvailable
        ? "badge-success" : "badge-danger";   <!-- ternary in Razor -->
}

<h1>@Model.Name</h1>   <!-- @ followed by expression = outputs the value -->

<!-- Conditionals -->
@if (Model.IsAvailable)
{
    <span class="badge @badgeClass">In Stock</span>
}
else
{
    <span class="badge badge-danger">Out of Stock</span>
}

<!-- Loops -->
<ul>
@for (int i = 0; i < 3; i++)
{
    <li>Item @i</li>
}
</ul>

<!-- Null conditional operator -->
<p>@(Model.Description ?? "No description available.")</p>

<!-- HTML encoding: @ always encodes HTML entities to prevent XSS -->
<!-- If Model.Name = "<script>alert('hack')</script>" -->
<p>@Model.Name</p>  <!-- renders safely as text, not executable script -->

<!-- Raw HTML (only if you trust the content!) -->
@Html.Raw("<strong>Bold</strong>")
```

---

## Tag Helpers

Tag helpers are the modern way to generate HTML in Razor views. They look like regular HTML attributes but are processed by ASP.NET Core.

```html
@model Product

<!-- asp-controller / asp-action: generates the correct URL automatically -->
<a asp-controller="Products" asp-action="Index">Back to list</a>
<a asp-controller="Products" asp-action="Details" asp-route-id="@Model.Id">View</a>

<!-- asp-for: generates input with correct name, id, and validation -->
<form asp-controller="Products" asp-action="Create" method="post">
    <div class="form-group">
        <label asp-for="Name"></label>              <!-- renders: <label for="Name">Product Name</label> -->
        <input asp-for="Name" class="form-control"> <!-- renders: <input id="Name" name="Name" type="text"> -->
        <span asp-validation-for="Name" class="text-danger"></span>  <!-- validation error message -->
    </div>

    <div class="form-group">
        <label asp-for="Price"></label>
        <input asp-for="Price" class="form-control">
        <span asp-validation-for="Price" class="text-danger"></span>
    </div>

    <div class="form-group">
        <label asp-for="Category"></label>
        <!-- asp-items creates <option> elements from a SelectList -->
        <select asp-for="Category" asp-items="@ViewBag.Categories" class="form-control">
            <option value="">-- Select Category --</option>
        </select>
    </div>

    <button type="submit" class="btn btn-primary">Save</button>
</form>
```

---

## Layout Pages

The layout page is the master template shared by all pages (navigation, footer, `<head>`).

```html
<!-- Views/Shared/_Layout.cshtml -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <title>@ViewData["Title"] - Product Catalog</title>
    <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.min.css" />
</head>
<body>
    <nav class="navbar navbar-expand-sm navbar-dark bg-dark">
        <a class="navbar-brand" asp-controller="Home" asp-action="Index">
            Product Catalog
        </a>
        <div class="navbar-nav">
            <a class="nav-link" asp-controller="Products" asp-action="Index">Products</a>
            <a class="nav-link" asp-controller="Home" asp-action="About">About</a>
        </div>
    </nav>

    <div class="container mt-4">
        <!-- RenderBody() outputs the content of the child view -->
        @RenderBody()
    </div>

    <footer class="bg-light py-3 mt-5">
        <div class="container text-center">
            &copy; @DateTime.Now.Year — Product Catalog
        </div>
    </footer>

    <script src="~/lib/jquery/dist/jquery.min.js"></script>
    <!-- RenderSection allows child views to inject scripts into the layout -->
    @await RenderSectionAsync("Scripts", required: false)
</body>
</html>
```

```html
<!-- Views/Products/Index.cshtml -->
@model IEnumerable<Product>

<!-- @{ ViewData["Title"] = "..."; } sets the page title in the <title> tag -->
@{
    ViewData["Title"] = "Products";
    Layout = "_Layout";  // specify the layout (or set it in _ViewStart.cshtml)
}

<h1>Products</h1>
<!-- Your page content here — it gets injected into @RenderBody() in the layout -->
```

---

## Form Handling with Model Binding

When a user submits a form, ASP.NET Core automatically binds the POST data to your model.

```csharp
// ProductsController.cs
public class ProductsController : Controller
{
    // GET /products/create — show empty form
    [HttpGet]
    public IActionResult Create()
    {
        // Populate dropdowns for the view
        ViewBag.Categories = new SelectList(new[] { "Electronics", "Clothing", "Books", "Furniture" });
        return View(new Product());  // pass empty model so form fields have defaults
    }

    // POST /products/create — handle form submission
    [HttpPost]
    [ValidateAntiForgeryToken]  // CSRF protection — always include this for forms
    public IActionResult Create(Product model)
    {
        // ModelState.IsValid checks all [Required], [Range], etc. annotations
        if (!ModelState.IsValid)
        {
            // Re-populate dropdowns (they are not in the form data)
            ViewBag.Categories = new SelectList(new[] { "Electronics", "Clothing", "Books" });
            // Return the same view with validation errors displayed
            return View(model);
        }

        // Save the product (database, etc.)
        _productService.Add(model);

        // Redirect after successful POST (PRG pattern — prevents double-submit on refresh)
        TempData["SuccessMessage"] = $"Product '{model.Name}' created successfully!";
        return RedirectToAction("Index");
    }
}
```

```html
<!-- Views/Products/Create.cshtml -->
@model Product

@{
    ViewData["Title"] = "Create Product";
}

<h1>Create Product</h1>

<!-- Display TempData success/error message if present -->
@if (TempData["SuccessMessage"] != null)
{
    <div class="alert alert-success">@TempData["SuccessMessage"]</div>
}

<!-- asp-validation-summary shows all validation errors at once -->
<div asp-validation-summary="ModelOnly" class="text-danger"></div>

<form asp-action="Create" method="post">
    <!-- Anti-forgery token hidden input — required with [ValidateAntiForgeryToken] -->
    @Html.AntiForgeryToken()

    <div class="mb-3">
        <label asp-for="Name" class="form-label"></label>
        <input asp-for="Name" class="form-control" />
        <span asp-validation-for="Name" class="text-danger"></span>
    </div>

    <div class="mb-3">
        <label asp-for="Price" class="form-label"></label>
        <input asp-for="Price" class="form-control" />
        <span asp-validation-for="Price" class="text-danger"></span>
    </div>

    <div class="mb-3">
        <label asp-for="Description" class="form-label"></label>
        <textarea asp-for="Description" class="form-control" rows="3"></textarea>
        <span asp-validation-for="Description" class="text-danger"></span>
    </div>

    <div class="mb-3">
        <label asp-for="Category" class="form-label"></label>
        <select asp-for="Category" asp-items="@ViewBag.Categories" class="form-select">
            <option value="">-- Select Category --</option>
        </select>
        <span asp-validation-for="Category" class="text-danger"></span>
    </div>

    <div class="mb-3 form-check">
        <input asp-for="IsAvailable" class="form-check-input" type="checkbox" />
        <label asp-for="IsAvailable" class="form-check-label">Available for sale</label>
    </div>

    <button type="submit" class="btn btn-primary">Create Product</button>
    <a asp-action="Index" class="btn btn-secondary">Cancel</a>
</form>

@section Scripts {
    <!-- Client-side validation — requires jQuery Validate Unobtrusive -->
    <partial name="_ValidationScriptsPartial" />
}
```

---

## Partial Views

Partial views are reusable view fragments — like components.

```html
<!-- Views/Shared/_ProductCard.cshtml -->
@model Product

<!-- Reusable card component for a product -->
<div class="card mb-3">
    <div class="card-body">
        <h5 class="card-title">@Model.Name</h5>
        <p class="card-text text-muted">@Model.Category</p>
        <p class="card-text fw-bold">$@Model.Price.ToString("N2")</p>
        @if (!Model.IsAvailable)
        {
            <span class="badge bg-danger">Out of Stock</span>
        }
        <a asp-action="Details" asp-route-id="@Model.Id" class="btn btn-sm btn-outline-primary">
            View Details
        </a>
    </div>
</div>
```

```html
<!-- Use the partial in any view -->
@model IEnumerable<Product>

<div class="row row-cols-1 row-cols-md-3 g-4">
@foreach (var product in Model)
{
    <div class="col">
        <!-- Render the partial and pass the product as its model -->
        <partial name="_ProductCard" model="product" />
    </div>
}
</div>
```

---

## Complete Product Catalog Application

```bash
dotnet new mvc -n ProductCatalog
cd ProductCatalog
```

```csharp
// Models/Product.cs
using System.ComponentModel.DataAnnotations;

public class Product
{
    public int Id { get; set; }

    [Required][StringLength(100, MinimumLength = 2)]
    [Display(Name = "Product Name")]
    public string Name { get; set; } = "";

    [Required][Range(0.01, 100000)]
    [DataType(DataType.Currency)]
    public decimal Price { get; set; }

    [StringLength(500)]
    public string? Description { get; set; }

    [Required]
    public string Category { get; set; } = "";

    [Display(Name = "In Stock")]
    public bool IsAvailable { get; set; } = true;

    [Display(Name = "Added")]
    public DateTime CreatedAt { get; set; } = DateTime.Now;
}
```

```csharp
// Services/IProductService.cs
public interface IProductService
{
    List<Product> GetAll(string? category = null, string? search = null);
    Product? GetById(int id);
    Product Add(Product product);
    Product? Update(Product product);
    bool Delete(int id);
    IEnumerable<string> GetCategories();
}
```

```csharp
// Services/ProductService.cs
public class ProductService : IProductService
{
    private readonly List<Product> _products = new()
    {
        new() { Id=1, Name="Laptop Pro",      Price=1299.99m, Category="Electronics", Description="15-inch ultrabook",          IsAvailable=true,  CreatedAt=DateTime.Now.AddDays(-30) },
        new() { Id=2, Name="Wireless Mouse",  Price=  49.99m, Category="Electronics", Description="Ergonomic wireless mouse",   IsAvailable=true,  CreatedAt=DateTime.Now.AddDays(-25) },
        new() { Id=3, Name="Standing Desk",   Price= 599.00m, Category="Furniture",   Description="Height-adjustable desk",     IsAvailable=false, CreatedAt=DateTime.Now.AddDays(-20) },
        new() { Id=4, Name="Office Chair",    Price= 299.00m, Category="Furniture",   Description="Lumbar support chair",       IsAvailable=true,  CreatedAt=DateTime.Now.AddDays(-15) },
        new() { Id=5, Name="C# in Depth",     Price=  39.99m, Category="Books",       Description="Advanced C# programming",   IsAvailable=true,  CreatedAt=DateTime.Now.AddDays(-10) },
        new() { Id=6, Name="Mechanical KB",   Price= 149.99m, Category="Electronics", Description="Tactile mechanical keyboard",IsAvailable=true,  CreatedAt=DateTime.Now.AddDays(-5)  }
    };
    private int _nextId = 7;

    public List<Product> GetAll(string? category = null, string? search = null)
    {
        var result = _products.AsEnumerable();
        if (!string.IsNullOrWhiteSpace(category))
            result = result.Where(p => p.Category.Equals(category, StringComparison.OrdinalIgnoreCase));
        if (!string.IsNullOrWhiteSpace(search))
            result = result.Where(p => p.Name.Contains(search, StringComparison.OrdinalIgnoreCase));
        return result.OrderBy(p => p.Name).ToList();
    }

    public Product? GetById(int id)           => _products.FirstOrDefault(p => p.Id == id);
    public IEnumerable<string> GetCategories() => _products.Select(p => p.Category).Distinct().OrderBy(c => c);

    public Product Add(Product product)
    {
        product.Id        = _nextId++;
        product.CreatedAt = DateTime.Now;
        _products.Add(product);
        return product;
    }

    public Product? Update(Product product)
    {
        int index = _products.FindIndex(p => p.Id == product.Id);
        if (index == -1) return null;
        _products[index] = product;
        return product;
    }

    public bool Delete(int id)
    {
        var product = _products.FirstOrDefault(p => p.Id == id);
        if (product == null) return false;
        _products.Remove(product);
        return true;
    }
}
```

```csharp
// Controllers/ProductsController.cs
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Rendering;

public class ProductsController : Controller
{
    private readonly IProductService _service;

    public ProductsController(IProductService service)
    {
        _service = service;
    }

    // GET /products
    public IActionResult Index(string? category, string? search)
    {
        var products = _service.GetAll(category, search);
        ViewBag.Categories    = new SelectList(_service.GetCategories());
        ViewBag.SelectedCategory = category;
        ViewBag.Search        = search;
        return View(products);
    }

    // GET /products/details/5
    public IActionResult Details(int id)
    {
        var product = _service.GetById(id);
        if (product == null) return NotFound();
        return View(product);
    }

    // GET /products/create
    [HttpGet]
    public IActionResult Create()
    {
        PopulateCategories();
        return View(new Product());
    }

    // POST /products/create
    [HttpPost][ValidateAntiForgeryToken]
    public IActionResult Create(Product model)
    {
        if (!ModelState.IsValid)
        {
            PopulateCategories();
            return View(model);
        }
        _service.Add(model);
        TempData["Message"] = $"'{model.Name}' was added successfully.";
        return RedirectToAction(nameof(Index));
    }

    // GET /products/edit/5
    [HttpGet]
    public IActionResult Edit(int id)
    {
        var product = _service.GetById(id);
        if (product == null) return NotFound();
        PopulateCategories(product.Category);
        return View(product);
    }

    // POST /products/edit/5
    [HttpPost][ValidateAntiForgeryToken]
    public IActionResult Edit(int id, Product model)
    {
        if (id != model.Id) return BadRequest();

        if (!ModelState.IsValid)
        {
            PopulateCategories(model.Category);
            return View(model);
        }
        var updated = _service.Update(model);
        if (updated == null) return NotFound();
        TempData["Message"] = $"'{model.Name}' was updated.";
        return RedirectToAction(nameof(Index));
    }

    // GET /products/delete/5
    [HttpGet]
    public IActionResult Delete(int id)
    {
        var product = _service.GetById(id);
        if (product == null) return NotFound();
        return View(product);
    }

    // POST /products/delete/5
    [HttpPost, ActionName("Delete")][ValidateAntiForgeryToken]
    public IActionResult DeleteConfirmed(int id)
    {
        _service.Delete(id);
        TempData["Message"] = "Product deleted.";
        return RedirectToAction(nameof(Index));
    }

    private void PopulateCategories(string? selected = null)
    {
        ViewBag.Categories = new SelectList(_service.GetCategories(), selected);
    }
}
```

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();
builder.Services.AddSingleton<IProductService, ProductService>();

var app = builder.Build();
app.UseStaticFiles();
app.UseRouting();
app.MapControllerRoute(
    name:    "default",
    pattern: "{controller=Products}/{action=Index}/{id?}");

app.Run();
```

---

## Exercises

### Exercise 1 — Add a Search Form

**Task:** Add a search form to the Products Index view that filters by name.

```html
<!-- Views/Products/Index.cshtml -->
@model IEnumerable<Product>

<h1>Products (@Model.Count())</h1>

<form method="get" asp-action="Index" class="row g-2 mb-4">
    <div class="col-md-4">
        <input type="text" name="search" value="@ViewBag.Search"
               class="form-control" placeholder="Search products..." />
    </div>
    <div class="col-md-3">
        <select name="category" class="form-select">
            <option value="">All Categories</option>
            @foreach (var cat in ViewBag.Categories as SelectList ?? new SelectList(new string[0]))
            {
                <option value="@cat.Value" selected="@(cat.Value == ViewBag.SelectedCategory ? "selected" : null)">
                    @cat.Text
                </option>
            }
        </select>
    </div>
    <div class="col-md-2">
        <button type="submit" class="btn btn-primary">Search</button>
        <a asp-action="Index" class="btn btn-secondary">Clear</a>
    </div>
</form>

<div class="row row-cols-1 row-cols-md-3 g-4">
@foreach (var product in Model)
{
    <div class="col">
        <partial name="_ProductCard" model="product" />
    </div>
}
</div>
```

---

### Exercise 2 — Add Sorting

**Task:** Add sort controls to the Index action.

```csharp
// Add to ProductsController.Index:
public IActionResult Index(string? category, string? search, string sortBy = "name", bool desc = false)
{
    var products = _service.GetAll(category, search);

    products = sortBy switch
    {
        "price"  => desc ? products.OrderByDescending(p => p.Price).ToList()
                         : products.OrderBy(p => p.Price).ToList(),
        "date"   => desc ? products.OrderByDescending(p => p.CreatedAt).ToList()
                         : products.OrderBy(p => p.CreatedAt).ToList(),
        _        => desc ? products.OrderByDescending(p => p.Name).ToList()
                         : products.OrderBy(p => p.Name).ToList()
    };

    ViewBag.SortBy = sortBy;
    ViewBag.Desc   = desc;
    // ... rest of action
    return View(products);
}
```

---

### Exercise 3 — Display Validation Errors

Test form validation by submitting invalid data:

1. Submit the Create form with an empty Name — you should see "Product Name is required"
2. Submit with Price = -5 — you should see "Price must be between $0.01 and $100,000"
3. Check that valid data redirects to Index with a success message

---

## Key Takeaways

- **MVC** separates concerns: Model (data), View (display), Controller (coordination)
- **Controllers** inherit from `Controller` — public methods are **actions** that handle HTTP requests
- **Actions** return `IActionResult`: `View()`, `RedirectToAction()`, `NotFound()`, `BadRequest()`
- **Convention routing** maps `/controller/action/id` automatically; **attribute routing** gives explicit control
- **Strongly typed models** (`@model Product`) are the correct way to pass data to views — they give IntelliSense and type safety
- **Tag helpers** (`asp-for`, `asp-action`, `asp-controller`) generate HTML forms and links correctly
- **ModelState.IsValid** checks all Data Annotations on your model — always validate before saving
- **[ValidateAntiForgeryToken]** prevents CSRF attacks on forms — always include it on POST actions
- After a successful POST, **redirect** (`return RedirectToAction(...)`) to prevent double-submit on browser refresh (PRG pattern)
- **Layout pages** provide the shared HTML shell; `@RenderBody()` injects the child page's content
- **Partial views** are reusable view fragments — use them for cards, lists, nav items, etc.
