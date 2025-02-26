# Technical Documentation
This document provides a comprehensive technical overview of KuramaCart, including the project's architecture, data models, component structure, and key implementation details.

## Project Architecture
KuramaCart is built on the Blazor framework with .NET 9.0, using a component-based architecture that separates concerns between UI components, data services, and models.

## Directory Structure

```
OnlineStore/
├── Components/
│   ├── Layout/
│   │   ├── MainLayout.razor
│   │   ├── NavBar.razor
│   │   └── PageNotFound.razor
│   ├── Pages/
│   │   ├── Beauty.razor
│   │   ├── Cart.razor
│   │   ├── Cloths.razor
│   │   ├── Home.razor
│   │   ├── Kitchen.razor
│   │   └── LoginPage.razor
│   └── Routes.razor
├── Data/
│   ├── CartData.cs
│   └── ProductData.cs
├── Models/
│   ├── Product.cs
│   └── User.cs
└── wwwroot/
    └── images/

```
# Core Components
## Pages
### [Beauty.razor](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)
```
// Main Functionality:
// - Displays beauty products from ProductData
// - Implements add-to-cart functionality
// - Shows product details with images and prices
// - Provides modal confirmation for cart additions

// Key Methods:
private void passToCart(Product product) // Selects a product for potential cart addition
private void AddToCart() // Adds the selected product to cart with notification
private void Clear() // Clears the selected product state

```

### [Kitchen.razor](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)
```
// Main Functionality:
// - Displays kitchen items in a waterfall layout
// - Implements a toast notification system
// - Provides visual product cards with details

// Key Features:
// - Glassmorphism UI with semi-transparent elements
// - Bootstrap Icons integration
// - Interactive buttons with visual feedback
```

### [Cart.razor](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)

```
// Main Functionality:
// - Displays products added to cart across categories
// - Implements remove functionality with confirmation
// - Shows totals and quantities for products

// Key Methods:
private void PassTORemoveFromCart(Product product) // Selects a product for removal
public async Task RemoveFromCart() // Removes selected product from cart
private void Clear() // Resets the UI state after operations
```

## Layout Components

### [NavBar.razor](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)

```
// Main Functionality:
// - Provides navigation to different sections of the app
// - Implements search functionality across all products
// - Displays site branding and cart link

// Key Methods:
private void HandleSearch(ChangeEventArgs e) // Processes search input with debouncing
private void HideResults() // Manages search results visibility
private void NavigateToProduct(Product product) // Handles product selection from search
```

## Data Services
### [CartData.cs](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)

```
public class CartData
{
    // Events for state changes
    public event Action? OnChange;
    
    // Static property for cart operation details
    public static string cartDataDEtail = string.Empty;
    
    // In-memory storage for kitchen products cart
    private List<UserCart> _carts = [
        // Initial cart items...
    ];
    
    // In-memory storage for beauty products cart
    private static readonly List<Product> BeautyCarts = [];

    // Methods for cart operations
    public void AddToBeautyCart(Product product)
    {
        BeautyCarts.Add(product);
        NotifyStateChanged();
        // Logging
    }
    
    public void RemoveFromBeautyCart(Product product)
    {
        BeautyCarts.Remove(product);
        NotifyStateChanged();
        // Logging and update detail message
        cartDataDEtail = $"{product.ProductName} Has Been removed from cart on {DateTime.Now}";
    }
    
    // Read-only access to cart contents
    public IReadOnlyList<Product> GetBeautyCart() => BeautyCarts;
    public IReadOnlyList<UserCart> Carts => _carts;
    
    // State change notification
    private void NotifyStateChanged() => OnChange?.Invoke();
}
```

### [ProductData.cs](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)

```
public class ProductData
{
    // In-memory product catalog
    private readonly List<Product> products = [
        // Kitchen and general products...
    ];

    // Beauty product catalog (exposed for UI binding)
    public List<Product> beautyPublic = [
        // Beauty products with images...
    ];

    // Methods to access product data
    public Product[] GetProduct() => [.. products];
}
```

## Data Models
### [Product.cs](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)

```
public class Product
{
    public required int ProductId { get; set; }
    public required string ProductName { get; set; }
    public required decimal Price { get; set; }
    public DateOnly? Date { get; set; }
    public int HowManyProduct { get; set; } = 1;
    public string ImagePath { get; set; } = string.Empty;
}
```

## UserCart.cs (Referenced in CartData.cs)

```
// This class represents a kitchen product in the cart
public class UserCart
{
    public string ItemName { get; set; } = string.Empty;
    public decimal ItemCost { get; set; }
    public int ItemInCart { get; set; }
}
```
## State Management

### KuramaCart uses a combination of techniques for state management:

- Service-based State: [CartData](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) maintains the cart state and provides notification when it changes
- Event Callbacks: Components subscribe to state changes via the [OnChange](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) event
- Component Disposal: Components implement [IDisposable](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) to clean up event subscriptions
- Page Parameters: State is passed between components via parameters

### Example state flow:

```
User clicks "Add to Cart" in Beauty.razor
→ passToCart() sets the selectedProduct
→ Modal confirmation shown
→ User confirms with "Yes, Add to Cart"
→ AddToCart() calls cartData.AddToBeautyCart()
→ CartData.AddToBeautyCart() updates BeautyCarts collection
→ CartData.NotifyStateChanged() invokes OnChange event
→ Cart.razor (which subscribed to OnChange) calls StateHasChanged
→ UI updates to show the new product

```

# UI Implementation
## Glassmorphism Design
### KuramaCart uses CSS features to create a glassmorphism effect:

```
.glass-card {
    background: rgba(255, 255, 255, 0.2);
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255, 255, 255, 0.18);
    border-radius: 15px;
    box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.15);
}
```
## Notifications
- Toast Notifications: Used in [Kitchen.razor](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) for cart additions
```
const toastBootstrap = bootstrap.Toast.getOrCreateInstance(toastLiveExample)
toastTrigger.addEventListener('click', () => {
    toastBootstrap.show()
})
```

- Modal Confirmations: Used in [Beauty.razor](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) for cart addition confirmation

## Implementation
### The search functionality in [NavBar.razor](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) uses debouncing to prevent excessive API calls:
```
private void HandleSearch(ChangeEventArgs e)
{
    searchQuery = e.Value?.ToString() ?? "";
    
    // Reset the timer on each keystroke
    searchDebounceTimer?.Dispose();
    
    // Use debounce to avoid excessive searches while typing
    searchDebounceTimer = new Timer(_ => {
        // Search logic...
        InvokeAsync(StateHasChanged);
    }, null, DEBOUNCE_DELAY, Timeout.Infinite);
}
```

# Known Limitations
- Data Persistence: Currently, all data is stored in memory and resets when the application restarts.
- Authentication: User authentication is not yet implemented.
- Product Categories: The product categories are hardcoded rather than dynamically generated.
- Cart Persistence: Cart data is not saved between sessions.

## Future Technical Enhancements
- Database Integration: Replace in-memory data with a proper database (SQL Server or PostgreSQL)
- Authentication: Implement ASP.NET Core Identity for user management
- API Layer: Separate backend API for better scalability
- State Management: Consider more robust state management options (Fluxor, Redux.NET)
- Testing: Add unit and integration tests

------------------

This documentation is intended for developers working on or contributing to the KuramaCart project.
