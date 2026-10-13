# MVC, MVP und MVVM (C#) – Kurzüberblick (CH-Schreibweise)

> **Label:** Ausblick / Vertiefung  
> Design Patterns sind freiwilliger Ausblick. Wichtig ist zuerst, die Grundidee zu verstehen.

> **Ausblick:** Diese Seite geht über den Short-Kurs hinaus. Wichtig ist nur die Grundidee: UI, Logik und Daten sollten
> getrennt werden.

Dieses Dokument erklärt drei verbreitete UI-Architektur-Patterns: **MVC**, **MVP** und **MVVM**. Ziel: Du verstehst *
*wer was macht**, **wie der Datenfluss läuft** und **wann welches Pattern sinnvoll ist**.

---

## 1) Warum überhaupt Patterns?

UIs werden schnell unübersichtlich, wenn:

- Logik, Datenzugriff und Darstellung in derselben Klasse landen,
- Änderungen an der Oberfläche plötzlich Businesslogik kaputt machen,
- Tests praktisch unmöglich werden.

UI-Patterns trennen Zuständigkeiten, damit die App wartbarer und testbarer bleibt.

---

## 2) MVC – Model / View / Controller

### Idee

Der **Controller** nimmt Eingaben/Requests entgegen, holt Daten aus dem **Model** und gibt eine **View** zurück, die die
Daten darstellt.

### Rollen

- **Model**
    - Daten + (je nach Architektur) Fachlogik/Validierung
    - Beispiel: `Customer`, `Order`, Services/Repositories
- **View**
    - Darstellung (z.B. WinFroms/HTML/Razor), möglichst wenig Logik
- **Controller**
    - Ablaufsteuerung: Request → Model/Service → View

### Datenfluss (typisch Web)

```
User -> Controller -> Model/Service -> Controller -> View -> User
```

### Mini-Beispiel (ASP.NET Core MVC)

**Model (DTO/Entity)**

```csharp
public record CustomerDto(int Id, string Name);
```

**Controller**

```csharp
public class CustomersController : Controller
{
    private readonly ICustomerRepository _repo;

    public CustomersController(ICustomerRepository repo) => _repo = repo;

    public IActionResult Details(int id)
    {
        var customer = _repo.GetById(id);
        if (customer is null)
        {
            return NotFound();
        }

        return View(customer); // View bekommt das Model
    }
}
```

**View (Razor, stark vereinfacht)**

```cshtml
@model CustomerDto
<h1>@Model.Name</h1>
```

### Vorteile

- Sehr gut für **Request/Response** (Web)
- Klare Trennung von Steuerung und Darstellung
- Etabliert, gut dokumentiert

### Nachteile

- Controller kann „zu fett“ werden (zu viel Logik)
- In stark interaktiven UIs weniger natürlich als state-basierte Ansätze

### Typische Verwendung

- Web-Anwendungen (klassisch): ASP.NET MVC / ASP.NET Core MVC

---

## 3) MVP – Model / View / Presenter

### Idee

Die **View** ist möglichst „dumm“. Der **Presenter** übernimmt die Logik und spricht mit der View über ein Interface.
Das ist super für klassische Desktop-UIs (z.B. WinForms), wo Data Binding oft eingeschränkt ist.

### Rollen

- **Model**
    - Daten + Fachlogik/Services
- **View**
    - UI-Elemente + Events (Button-Klick etc.)
    - Exponiert ein Interface (z.B. `ICustomerView`)
- **Presenter**
    - Reagiert auf View-Events
    - Ruft Model/Service auf
    - Setzt View-Zustand (Labels, Listen, Fehlermeldungen)

### Datenfluss

```
User -> View (Event) -> Presenter -> Model/Service -> Presenter -> View (Update) -> User
```

### Mini-Beispiel (WinForms-Stil, vereinfacht)

**View-Interface**

```csharp
public interface ICustomerView
{
    string CustomerIdText { get; }
    void ShowCustomerName(string name);
    void ShowError(string message);

    event EventHandler LoadCustomerClicked;
}
```

**Presenter**

```csharp
public class CustomerPresenter
{
    private readonly ICustomerView _view;
    private readonly ICustomerRepository _repo;

    public CustomerPresenter(ICustomerView view, ICustomerRepository repo)
    {
        _view = view;
        _repo = repo;

        _view.LoadCustomerClicked += OnLoadCustomerClicked;
    }

    private void OnLoadCustomerClicked(object? sender, EventArgs e)
    {
        if (!int.TryParse(_view.CustomerIdText, out var id))
        {
            _view.ShowError("Bitte eine gültige ID eingeben.");
            return;
        }

        var customer = _repo.GetById(id);
        if (customer is null)
        {
            _view.ShowError("Kunde nicht gefunden.");
            return;
        }

        _view.ShowCustomerName(customer.Name);
    }
}
```

### Vorteile

- Sehr **testbar**, weil Presenter ohne echte UI getestet werden kann
- Passt gut zu UIs ohne gutes Data Binding (z.B. WinForms)
- View bleibt schlank

### Nachteile

- Mehr Boilerplate (Interfaces, Presenter-Klassen)
- Presenter kann gross werden, wenn man keine klare Struktur hat

### Typische Verwendung

- WinForms, klassische Desktop-UIs
- Auch in Web möglich, aber seltener

---

## 4) MVVM – Model / View / ViewModel

### Idee

Die View bindet an ein **ViewModel** (Data Binding). Das ViewModel stellt **Properties** (State) und **Commands** (
Aktionen) bereit. Besonders stark in Frameworks mit gutem Binding (WPF, MAUI).

### Rollen

- **Model**
    - Daten/Fachlogik/Services
- **View**
    - UI (XAML) mit Bindings
- **ViewModel**
    - UI-State als Properties
    - Aktionen als Commands
    - Benachrichtigt die View über Änderungen (`INotifyPropertyChanged`)

### Datenfluss (typisch)

```
User -> View (Binding/Command) -> ViewModel -> Model/Service -> ViewModel (State) -> View (Binding)
```

### Mini-Beispiel (WPF/MAUI-Stil, vereinfacht)

**ViewModel**

```csharp
using System.ComponentModel;
using System.Runtime.CompilerServices;
using System.Windows.Input;

public class CustomerViewModel : INotifyPropertyChanged
{
    private readonly ICustomerRepository _repo;

    private string _customerIdText = "";
    private string _customerName = "";
    private string _error = "";

    public string CustomerIdText
    {
        get => _customerIdText;
        set { _customerIdText = value; OnPropertyChanged(); }
    }

    public string CustomerName
    {
        get => _customerName;
        private set { _customerName = value; OnPropertyChanged(); }
    }

    public string Error
    {
        get => _error;
        private set { _error = value; OnPropertyChanged(); }
    }

    public ICommand LoadCustomerCommand { get; }

    public CustomerViewModel(ICustomerRepository repo)
    {
        _repo = repo;
        LoadCustomerCommand = new RelayCommand(LoadCustomer);
    }

    private void LoadCustomer()
    {
        Error = "";

        if (!int.TryParse(CustomerIdText, out var id))
        {
            Error = "Bitte eine gültige ID eingeben.";
            CustomerName = "";
            return;
        }

        var customer = _repo.GetById(id);
        if (customer is null)
        {
            Error = "Kunde nicht gefunden.";
            CustomerName = "";
            return;
        }

        CustomerName = customer.Name;
    }

    public event PropertyChangedEventHandler? PropertyChanged;
    private void OnPropertyChanged([CallerMemberName] string? name = null)
        => PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(name));
}
```

**RelayCommand (minimal)**

```csharp
public class RelayCommand : ICommand
{
    private readonly Action _execute;
    private readonly Func<bool>? _canExecute;

    public RelayCommand(Action execute, Func<bool>? canExecute = null)
    {
        _execute = execute;
        _canExecute = canExecute;
    }

    public bool CanExecute(object? parameter) => _canExecute?.Invoke() ?? true;
    public void Execute(object? parameter) => _execute();

    public event EventHandler? CanExecuteChanged;
    public void RaiseCanExecuteChanged() => CanExecuteChanged?.Invoke(this, EventArgs.Empty);
}
```

**View (XAML, stark vereinfacht)**

```xml
<TextBox Text="{Binding CustomerIdText, UpdateSourceTrigger=PropertyChanged}" />
<Button Content="Laden" Command="{Binding LoadCustomerCommand}" />
<TextBlock Text="{Binding CustomerName}" />
<TextBlock Text="{Binding Error}" />
```

### Vorteile

- Sehr gut für **binding-lastige** UIs
- View bleibt schlank, Logik im ViewModel gut testbar
- Klarer UI-State

### Nachteile

- Data Binding kann verwirrend werden, wenn man es übertreibt
- Debugging von Bindings ist manchmal mühsam
- Zu viele Properties/Commands können das ViewModel aufblasen

### Typische Verwendung

- WPF, MAUI, Avalonia, Xamarin (historisch), generell XAML-Stacks

---

## 5) Vergleich (Kurzfassung)

| Kriterium              | MVC                       | MVP                        | MVVM                 |
|------------------------|---------------------------|----------------------------|----------------------|
| Fokus                  | Request/Response          | Event-getriebene UI        | Data Binding + State |
| „Steuernde“ Komponente | Controller                | Presenter                  | ViewModel            |
| View ist…              | Darstellungs-Schicht      | Sehr „dumm“, via Interface | Bindet an ViewModel  |
| Testbarkeit            | gut (Controller/Services) | sehr gut (Presenter)       | sehr gut (ViewModel) |
| Typische Plattform     | Web                       | WinForms/Desktop           | WPF/MAUI/XAML        |
| Binding                | nicht zentral             | optional                   | zentral/essentiell   |

---

## 6) Wann nehme ich was?

### MVC passt, wenn…

- du eine klassische Web-App hast (HTTP Requests, Pages, Controllers)
- du Server-seitig Views renderst (Razor etc.)

### MVP passt, wenn…

- du eine Desktop-UI ohne starkes Binding hast (z.B. WinForms)
- du extrem gut testbare UI-Logik willst, ohne Binding-Magie

### MVVM passt, wenn…

- du XAML + Data Binding nutzt (WPF/MAUI/Avalonia)
- du UI-State sauber über Properties/Commands modellieren willst

---

## 7) Häufige Fehler (und wie man sie vermeidet)

- **Fachlogik in die View packen**
    - View soll anzeigen, nicht entscheiden.
- **„God Controller“ / „God Presenter“ / „God ViewModel“**
    - Teile Logik in Services/Use-Cases, arbeite mit kleinen Klassen.
- **Validierung nur in der UI**
    - Wichtige Regeln gehören ins Model/Domain (oder zumindest in Services).
- **Zu viel Binding-Zauberei in MVVM**
    - State klar halten, lieber wenige, klare Properties als 200 Bindings.

---

## 8) Merksätze (prüfungsfest)

- **MVC:** Controller steuert, View zeigt, Model liefert Daten/Logik.
- **MVP:** Presenter macht Logik, View ist Interface und UI.
- **MVVM:** View bindet an ViewModel, Commands statt Button-Click-Code-Behind.
