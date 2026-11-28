![Provident Foundations banner](PFBanner.png)

# Provident Foundations WPF Controls

Reusable WPF controls, MVVM helpers, and application infrastructure for modern .NET desktop applications.

The library provides parameterized async commands, disposable window and view-model base classes, an error-list control, a solution-explorer-style control, file and solution dialogs, and a mouse double-click behavior.

## Requirements

- .NET 11 SDK
- Windows
- WPF enabled (`net11.0-windows`)
- A project targeting x64 or AnyCPU

The NuGet package also uses CommunityToolkit.Mvvm and the Provident Foundations core packages.

## Installation

```powershell
dotnet add package Provident.Foundations.Wpf.Controls
```

For project-reference development:

```powershell
dotnet add reference ..\Provident-Foundations-Wpf-Controls\Provident.Foundations.Wpf.Controls.csproj
```

The primary namespace is `Provident.Foundations.Wpf.Controls`. Controls and helpers in the Error List and Solution Explorer modules are also exposed through their own subnamespaces.

## Library features

| Type | Purpose |
| --- | --- |
| `ProvidentWindowBase` | WPF window base class with lifecycle, display-state, security-state, cursor, event-handler, disposal, and `Disposed` support. |
| `ProvidentUserControlBase` | WPF user-control base class with lifecycle, display-state, security-state, cursor, event-handler, and disposal support. |
| `ViewModelBase` | Disposable CommunityToolkit.Mvvm `ObservableObject` base with an optional parent `FrameworkElement`. |
| `AsyncRelayParameterizedCommand` | Asynchronous `IAsyncRelayCommand` implementation that accepts a command parameter and exposes execution state. |
| `DialogService` | Window-owned open-file dialogs for `.sln`, `.slnx`, `.csproj`, and `.vbproj` selections. |
| `ErrorListControl` | Bindable diagnostic table with severity filtering, summary counts, and double-click file-open events. |
| `SolutionExplorerControl` | Tree control for displaying solution, folder, project, package, reference, code, and XAML nodes. |
| `MouseDoubleClickBehavior` | Attached behavior that turns a double-click on a WPF element into an `ICommand` invocation. |

## Async commands

`AsyncRelayParameterizedCommand` forwards the command parameter to an asynchronous delegate and tracks the resulting task through `ExecutionTask` and `IsRunning`.

```csharp
using CommunityToolkit.Mvvm.Input;
using Provident.Foundations.Wpf.Controls;

public sealed class OrdersViewModel : IDisposable
{
    public IAsyncRelayCommand OpenOrderCommand { get; }

    public OrdersViewModel()
    {
        OpenOrderCommand = new AsyncRelayParameterizedCommand(
            async parameter =>
            {
                if (parameter is not int orderId)
                    return;

                await LoadOrderAsync(orderId);
            });
    }

    private Task LoadOrderAsync(int orderId) =>
        Task.CompletedTask;

    public void Dispose() { }
}
```

Bind it in XAML with:

```xml
<Button
    Command="{Binding OpenOrderCommand}"
    CommandParameter="42"
    Content="Open Order" />
```

## Error List control

Use `ErrorEntry` as the item model and set `Results` to an enumerable collection. The control filters entries by severity and raises `OpenFileRequest` when a row with a file name is double-clicked.

```xml
<errorList:ErrorListControl
    xmlns:errorList="clr-namespace:Provident.Foundations.Wpf.Controls.ErrorList;assembly=Provident.Foundations.Wpf.Controls"
    Results="{Binding Diagnostics}" />
```

```csharp
using Provident.Foundations.Wpf.Controls.ErrorList;

Diagnostics =
[
    new ErrorEntry(
        ErrorSeverity.Error,
        "The type name could not be resolved.",
        @"C:\src\OrdersView.xaml.cs",
        42,
        "Orders.Client",
        DateTime.Now)
];
```

The available values are `None`, `Error`, `Warning`, `Information`, `Log`, and `Other`.

## Dialog service

Create the service with the owner window and use it to select a solution or project file.

```csharp
using Provident.Foundations.Wpf.Controls;

using DialogService dialogs = new(this);

string? solutionPath = dialogs.ShowOpenSolutionDialog();
string? projectPath = dialogs.ShowOpenProjectDialog();
```

`ShowOpenSolutionDialog` and `ShowOpenProjectDialog` return `null` when the user cancels.

## Base classes

Derive custom controls and windows from the Provident base classes when you want consistent lifecycle hooks:

```csharp
using Provident.Foundations.Wpf.Controls;

public sealed class MainWindowView : ProvidentWindowBase
{
    protected override void SetDisplayState()
    {
        // Update UI state here.
    }
}

public sealed class CustomerView : ProvidentUserControlBase
{
    protected override void AssignEventHandlers()
    {
        // Subscribe to events here.
    }

    protected override void RemoveEventHandlers()
    {
        // Unsubscribe from events here.
    }
}
```

Derive view models from `Provident.Foundations.Wpf.Controls.Mvvm.ViewModelBase` to add CommunityToolkit property and command support with a disposal lifecycle.

## Double-click behavior

Attach `MouseDoubleClickBehavior` to an element and provide an `ICommand`:

```xml
<Border
    xmlns:behaviors="clr-namespace:Provident.Foundations.Wpf.Controls.Behaviors;assembly=Provident.Foundations.Wpf.Controls"
    behaviors:MouseDoubleClickBehavior.Command="{Binding OpenCommand}"
    behaviors:MouseDoubleClickBehavior.CommandParameter="{Binding SelectedItem}" />
```

## Building the library

Open `Provident.Foundations.Wpf.Controls.slnx` in Visual Studio or build it from PowerShell:

```powershell
dotnet build Provident.Foundations.Wpf.Controls.csproj
```

## License

Provident Foundations WPF Controls is released under the MIT License. See [License.txt](License.txt).
